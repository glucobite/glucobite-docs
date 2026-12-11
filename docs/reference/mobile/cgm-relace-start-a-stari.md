# CGM: relace, opětovný start a stáří údaje

[Jak spolu souvisejí vrstvy](../../technika/cgm-relace-start-a-stari.md) · [Reference](../README.md) · [CGM kontrakty a zdroje](cgm-kontrakty-zdroje-registr.md)

Těchto pět malých modulů řeší různé otázky: zda odpověď ještě patří stejné relaci, co po asynchronním přihlášení udělat se startem a zda má obrazovka ukázat velké číslo nebo vysvětlení stáří. Čítač relace, generace účtu a stáří měření nejsou zaměnitelné.

Výklad všech 22 jednotek odpovídá zdrojům přečteným 5. listopadu 2026. Příklady jsou **NOT_EXECUTED**. Neběžela aplikace, cloudové přihlášení, alarmy ani zařízení. Zobrazovací interval je vlastní politika aplikace; neprokazuje klinickou vhodnost údaje ani doručení upozornění.

## Pole, konstanty a hodnoty enumů

| Vlastník a pole | Typ | Výchozí hodnota / povinnost |
| --- | --- | --- |
| `EpochaRelaceCgm._hodnota` | `int` | `0`; měnitelné pole jedné instance. |
| `CgmValueTooOldPanel.lastTimestamp` | `DateTime?` | Povinné, `final`; `null` je přípustné. |
| `CgmValueTooOldPanel.sourceLabel` | `String?` | Výchozí `null`; `final`. |
| `CgmValueTooOldPanel.showAlarmsNote` | `bool` | Výchozí `true`; `final`; ovlivní pouze text. |
| `CgmValueTooOldPanel.now` | `DateTime?` | Výchozí `null`; `final`. |
| `DataSourcesLinkTile.route` | `String` | `static const`; hodnota `'/health-hub'`. |
| `glucose_display_freshness.dart.kGlucoseDisplayMaxAge` | `Duration` | `const Duration(minutes: 60)`. |
| `glucose_display_freshness.dart.kGlucoseDisplayFutureTolerance` | `Duration` | `const Duration(minutes: 5)`. |

`lastTimestamp` je povinný argument nullable typu: volající jej musí uvést, ale může předat null. `showAlarmsNote` mění pouze přítomnost textového odstavce. `now` dodá okamžik výpočtu, nepřestavuje systémové hodiny. Statická routa a dvě konstanty jsou zde popsány jako data; nepřidávají další funkční identity.

| Enum | Hodnoty a význam |
| --- | --- |
| `VysledekPrihlaseniCgm` | `ok` úspěch; `selhalo` selhání; `zahozeno` zastaralý výsledek. |
| `StavUlozenychUdajuCgm` | `stejne`, `zmizely`, `jine` — klasifikace předaných argumentů. |
| `RozhodnutiStartuCgm` | `pokracovat`, `zahodit`, `nechat` — instrukce pro caller, ne provedený efekt. |

## Přehled jednotek

- [`VysledekPrihlaseniCgm`](#symbol-7b1be74bd1f93f06)
- [`EpochaRelaceCgm`](#symbol-fcfc142ad711d205)
- [`EpochaRelaceCgm.hodnota`](#symbol-e03563d239c7f4ea)
- [`EpochaRelaceCgm.nova`](#symbol-01fc9ad1b542bbfe)
- [`EpochaRelaceCgm.plati`](#symbol-5fc0329cb5ea4084)
- [`StavUlozenychUdajuCgm`](#symbol-3e536072a6964b7e)
- [`RozhodnutiStartuCgm`](#symbol-5bc0bc333cf86fcc)
- [`stavUlozenychUdajuLlu`](#symbol-f68795767f3da72a)
- [`stavUlozenychUdajuDexcom`](#symbol-9573e42ac466098f)
- [`rozhodnoutStartCgm`](#symbol-00dfe7c75bc9f32e)
- [`GlucoseDisplayGate`](#symbol-75d3ff316ac0c828)
- [`GlucoseDisplayGate._`](#symbol-47e64e015ca9c9b3)
- [`GlucoseDisplayGate.isDisplayable`](#symbol-d399cf8f9c2c9834)
- [`GlucoseDisplayGate.age`](#symbol-c572cc0246008cd1)
- [`formatCgmAge`](#symbol-e06cad0f89fa3de3)
- [`CgmValueTooOldPanel`](#symbol-222584ca3d38289a)
- [`CgmValueTooOldPanel.new`](#symbol-0938a616105bf3c9)
- [`CgmValueTooOldPanel.build`](#symbol-2c86ff9b0460e2a9)
- [`DataSourcesLinkTile`](#symbol-3ab2e4ce280205f7)
- [`DataSourcesLinkTile.new`](#symbol-9ced42bb8e9f19ee)
- [`DataSourcesLinkTile.build`](#symbol-8b972a8878e21608)
- [`DataSourcesLinkTile.build.@onTap:1`](#symbol-fb73046dc6ed3806)

<a id="symbol-7b1be74bd1f93f06"></a>

## `VysledekPrihlaseniCgm`

Rozlišuje úspěch, selhání a zahození zastaralého přihlášení.

Umístění: `mobile/lib/core/services/epocha_relace_cgm.dart`, řádky 27–37.

```dart
enum VysledekPrihlaseniCgm
```

**Vstupy a typy:** Bez vstupních parametrů; tři hodnoty enumu: ok, selhalo, zahozeno.

**Postup a větve:** ok/selhalo/zahozeno nejsou stav účtu ani měření. Enum nic nevykonává.

**Výstup:** Hodnota `VysledekPrihlaseniCgm`, ne `bool`.

**Vedlejší účinky:** Pouhá deklarace nic nemění.

**Chyby a meze:** zahozeno není diagnóza chybného hesla; starý `bool` login převádí oba neúspěšné výsledky na false.

**Čas, stav a souběh:** Nenese request ani token, neodvolává zahájené I/O.

**Volající a návaznosti:** LibreLinkUpService.prihlasit a DexcomShareService.prihlasit vracejí enum; login adaptery kontrolují pouze ok.

**Konkrétní příklad — NOT_EXECUTED (CGM22-01):** Volající přijme zahozeno: nepovažuje jej za ok; `bool` login adapter vrací false.

<a id="symbol-fcfc142ad711d205"></a>

## `EpochaRelaceCgm`

Drží lokální pořadové číslo relace od nuly.

Umístění: `mobile/lib/core/services/epocha_relace_cgm.dart`, řádky 40–51.

```dart
class EpochaRelaceCgm
```

**Vstupy a typy:** Implicitní bezparametrové vytvoření instance; soukromý `int` _hodnota začíná 0.

**Postup a větve:** nova změní `int`; hodnota jej čte; plati porovná rovnost. Nezruší běžící `Future` a samo nehlídá zápisy.

**Výstup:** Objekt se čtením hodnota, mutací nova a predikátem plati.

**Vedlejší účinky:** nova mění pouze `int` jedné instance; konstrukce nedělá I/O.

**Chyby a meze:** Bez vazby na přihlašovací údaje či server. Nelze z rovnosti čítače prokázat úspěšné přihlášení.

**Čas, stav a souběh:** Dvě cloudové služby mají samostatné instance. Zastaralý `Future` se nezruší; o ignorování výsledku rozhodne caller.

**Volající a návaznosti:** Obě cloudové služby vytvářejí vlastní _epocha. Ostatní komponenty používají jejich rozhraní.

**Konkrétní příklad — NOT_EXECUTED (CGM22-02):** Dvě různé instance začnou na nule a nesdílejí čítač.

<a id="symbol-e03563d239c7f4ea"></a>

## `EpochaRelaceCgm.hodnota`

Čte aktuální epochu bez vedlejších účinků.

Umístění: `mobile/lib/core/services/epocha_relace_cgm.dart`, řádky 44–44.

```dart
int get hodnota => _hodnota;
```

**Vstupy a typy:** Bez argumentů; čte soukromou _hodnota:`int`.

**Postup a větve:** `int` je lokální snapshot, nikoli odběr změn.

**Výstup:** Aktuální `int`, zkopírovaný do proměnné volajícího.

**Vedlejší účinky:** Žádná mutace, I/O nebo registrace posluchače.

**Chyby a meze:** Není to účetní identita ani datum.

**Čas, stav a souběh:** Snapshot je třeba zachytit před await; pozdější nova dříve uložený `int` nezmění.

**Volající a návaznosti:** Cloudová přihlášení zachycují hodnotu; Dexcom getter epochaRelace ji zpřístupní startup calleru.

**Konkrétní příklad — NOT_EXECUTED (CGM22-03):** Po nova přečte hodnota další číslo; předtím zachycený `int` se nezmění.

<a id="symbol-01fc9ad1b542bbfe"></a>

## `EpochaRelaceCgm.nova`

Zvýší epochu a vrátí novou hodnotu.

Umístění: `mobile/lib/core/services/epocha_relace_cgm.dart`, řádky 47–47.

```dart
int nova() => ++_hodnota;
```

**Vstupy a typy:** Bez argumentů; pracuje nad _hodnota:`int`.

**Postup a větve:** Synchronní mutace jedné instance; žádné I/O, storage ani automatické zrušení requestu.

**Výstup:** Nové pořadové číslo `int` po prefixovém ++.

**Vedlejší účinky:** Synchronně přepíše _hodnota.

**Chyby a meze:** Neprovádí logout, storage cleanup, cancel ani síťovou operaci.

**Čas, stav a souběh:** Volat při nové explicitní akci je odpovědnost služby. Samotný čítač není zámek více kroků.

**Volající a návaznosti:** LLU connect/logout a Dexcom _pripojit/zahoditRelaciVPameti/disconnect/clearCredentials; staré úplné algoritmy zůstávají mimo revizi.

**Konkrétní příklad — NOT_EXECUTED (CGM22-04):** Z počáteční nuly první nova vrátí 1, další 2.

<a id="symbol-5fc0329cb5ea4084"></a>

## `EpochaRelaceCgm.plati`

Porovná zachycenou epochu s aktuální.

Umístění: `mobile/lib/core/services/epocha_relace_cgm.dart`, řádky 50–50.

```dart
bool plati(int zachycena) => zachycena == _hodnota;
```

**Vstupy a typy:** Povinný poziční `int` zachycena.

**Postup a větve:** Čistá rovnost; nezjišťuje server, přihlášení, token ani glukózu. Caller musí znovu kontrolovat po await.

**Výstup:** `bool`: zachycena == _hodnota.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádný parse nebo ověření identity; libovolné `int` se pouze porovná.

**Čas, stav a souběh:** Kontrola musí být opakována na příslušné hranici. True před await nezaručuje true po něm.

**Volající a návaznosti:** Lokální plati helper v obou prihlasit; další bounded epoch guardy pollingu/připojení a Dexcom epochaPlati.

**Konkrétní příklad — NOT_EXECUTED (CGM22-05):** Zachyť 0, zavolej nova: plati(0) je false a plati(1) true.

<a id="symbol-3e536072a6964b7e"></a>

## `StavUlozenychUdajuCgm`

Klasifikuje předané údaje jako stejne, zmizely nebo jine.

Umístění: `mobile/lib/core/services/cgm_start_po_prihlaseni.dart`, řádky 14–24.

```dart
enum StavUlozenychUdajuCgm
```

**Vstupy a typy:** Bez parametrů; hodnoty stejne, zmizely, jine.

**Postup a větve:** zmizely může znamenat chybějící hodnotu i převzatý výsledek chyby čtení; enum sám storage nečte.

**Výstup:** `StavUlozenychUdajuCgm` jako výsledek classifieru.

**Vedlejší účinky:** Samotný enum storage nečte.

**Chyby a meze:** Jméno zmizely nerozlišuje smazání a callerem předané null/false po chybě čtení.

**Čas, stav a souběh:** Představuje snímek už přečtených argumentů, nikoli transakčně zajištěný stav úložiště.

**Volající a návaznosti:** Oba klasifikační helpery a rozhodnoutStartCgm; injection sestavuje nynější argumenty po await.

**Konkrétní příklad — NOT_EXECUTED (CGM22-06):** Prázdný nynější údaj dostane zmizely, nikoli automatické odhlášení.

<a id="symbol-5bc0bc333cf86fcc"></a>

## `RozhodnutiStartuCgm`

Pojmenovává pokracovat, zahodit a nechat při startu.

Umístění: `mobile/lib/core/services/cgm_start_po_prihlaseni.dart`, řádky 27–36.

```dart
enum RozhodnutiStartuCgm
```

**Vstupy a typy:** Bez parametrů; pokracovat, zahodit, nechat.

**Postup a větve:** Je to instrukce pro caller, sama poller nespouští a relaci nemaže. nechat je odlišné od pokračování starého loginu.

**Výstup:** Instrukce `RozhodnutiStartuCgm` pro startup callback.

**Vedlejší účinky:** Žádné automatické vykonání instrukce.

**Chyby a meze:** nechat není potvrzení připojení ani pokyn smazat novější údaje.

**Čas, stav a souběh:** Caller provede odlišné efekty; enum nemá mutex ani čekání.

**Volající a návaznosti:** rozhodnoutStartCgm a .then callbacky cloudového startu v injection.

**Konkrétní příklad — NOT_EXECUTED (CGM22-07):** jine vede k nechat: návrat calleru bez přepisování novější relace.

<a id="symbol-f68795767f3da72a"></a>

## `stavUlozenychUdajuLlu`

Porovná nynější a původně zachycené LLU údaje.

Umístění: `mobile/lib/core/services/cgm_start_po_prihlaseni.dart`, řádky 40–52.

```dart
StavUlozenychUdajuCgm stavUlozenychUdajuLlu({required String? email, required String? heslo, required String ocekavanyEmail, required String ocekavaneHeslo})
```

**Vstupy a typy:** Povinné pojmenované email:`String?`, heslo:`String?`, ocekavanyEmail:`String` a ocekavaneHeslo:`String`.

**Postup a větve:** Null či empty kteréhokoli nynějšího řetězce má přednost jako zmizely. Jinak přesná rovnost obou => stejne, ostatní jine. Bez trim/case normalizace a bez I/O.

**Výstup:** `StavUlozenychUdajuCgm`: nejprve zmizely pro null/empty nynější údaj; jinak stejne jen při shodě obou řetězců, jinak jine.

**Vedlejší účinky:** Čisté porovnání předaných hodnot, bez čtení/ukládání či logování hesla.

**Chyby a meze:** Žádné trim, case folding, formátová validace ani vlastní catch. Whitespace není empty. Očekávané řetězce nemají vlastní neprázdný guard.

**Čas, stav a souběh:** Argumenty jsou hotový snímek; helper neřeší časové okno mezi dvěma asynchronními čteními calleru.

**Volající a návaznosti:** injection.lluRozhodnuti po startovním loginu a po fetchConnections; následně rozhodnoutStartCgm.

**Konkrétní příklad — NOT_EXECUTED (CGM22-08):** Symbolické řetězce E/P oproti E/P => stejne; E/prázdno => zmizely; E/Q => jine.

<a id="symbol-9573e42ac466098f"></a>

## `stavUlozenychUdajuDexcom`

Klasifikuje příznak připojení a nynější Dexcom jméno.

Umístění: `mobile/lib/core/services/cgm_start_po_prihlaseni.dart`, řádky 56–67.

```dart
StavUlozenychUdajuCgm stavUlozenychUdajuDexcom({required bool pripojen, required String? uzivatel, required String ocekavanyUzivatel})
```

**Vstupy a typy:** Povinné pojmenované pripojen:`bool`, uzivatel:`String?` a ocekavanyUzivatel:`String`.

**Postup a větve:** !pripojen nebo null/empty jméno => zmizely; jinak přesné jméno => stejne/jine. Heslo ani region zde nejsou vstupy.

**Výstup:** `StavUlozenychUdajuCgm`; false příznak nebo null/empty jméno má přednost jako zmizely, pak přesná rovnost stejne/jine.

**Vedlejší účinky:** Žádné I/O ani změna připojení.

**Chyby a meze:** Heslo a region nejsou vstupy, proto shoda jména sama nedokládá jejich shodu. Žádné trim/case normalization.

**Čas, stav a souběh:** Příznak a jméno dodává caller po samostatných await; helper z nich netvoří atomickou storage transakci.

**Volající a návaznosti:** Startup Dexcom callback v injection po úspěšném loginu; následně rozhodnoutStartCgm.

**Konkrétní příklad — NOT_EXECUTED (CGM22-09):** pripojen false i při shodném jménu => zmizely; true a jiné neprázdné jméno => jine.

<a id="symbol-00dfe7c75bc9f32e"></a>

## `rozhodnoutStartCgm`

Spojí klasifikaci údajů s informací o změně generace účtu.

Umístění: `mobile/lib/core/services/cgm_start_po_prihlaseni.dart`, řádky 81–90.

```dart
RozhodnutiStartuCgm rozhodnoutStartCgm({required StavUlozenychUdajuCgm stav, required bool ucetSeZmenil})
```

**Vstupy a typy:** Povinné pojmenované stav:`StavUlozenychUdajuCgm` a ucetSeZmenil:`bool`.

**Postup a větve:** jine má první prioritu => nechat; zmizely && ucetSeZmenil => zahodit; vše ostatní => pokracovat. Sám stav nemění.

**Výstup:** `RozhodnutiStartuCgm` podle dvou podmínek v pořadí; tabulka v technické kapitole obsahuje všech šest kombinací.

**Vedlejší účinky:** Žádné; nemaže session, nespouští poller a nečte AccountScope.

**Chyby a meze:** Hodnota ucetSeZmenil je pouze dodané tvrzení calleru; null po čtení samo nevede k zahodit.

**Čas, stav a souběh:** Není to epochový guard. i stejne+true vrací pokracovat; jine+true vrací nechat.

**Volající a návaznosti:** injection předává negaci AccountScope.isCurrent dříve zachycené generace; obě cloudové startup větve provádějí výslednou akci.

**Konkrétní příklad — NOT_EXECUTED (CGM22-10):** stejne + true => pokracovat; zmizely + false => pokracovat; zmizely + true => zahodit; jine v obou případech => nechat.

<a id="symbol-75d3ff316ac0c828"></a>

## `GlucoseDisplayGate`

Sdružuje dvě synchronní časové pomůcky pro zobrazení.

Umístění: `mobile/lib/core/constants/glucose_display_freshness.dart`, řádky 73–99.

```dart
class GlucoseDisplayGate
```

**Vstupy a typy:** Statické metody přijímají `DateTime?` timestamp a `DateTime?` now; utility třída nemá instanční pole.

**Postup a větve:** Statické metody nejsou alarmová ani klinická validace; věk se spočítá při volání. Žádný timer.

**Výstup:** `bool` pro zobrazení a `Duration?` pro popis stáří.

**Vedlejší účinky:** Čtení aktuálního času pouze při null now; žádný timer, DB nebo stream.

**Chyby a meze:** Brána neověřuje hodnotu glukózy, senzor, zdroj, kalibraci ani doručení upozornění.

**Čas, stav a souběh:** Každé volání používá svůj čas. Bez nového buildu/volání se samo zobrazení nepřepne.

**Volající a návaznosti:** Dashboard a detaily Libre/Dexcom volají isDisplayable; panel volá age.

**Konkrétní příklad — NOT_EXECUTED (CGM22-11):** Starší známé razítko může mít age nenull, ale isDisplayable false.

<a id="symbol-47e64e015ca9c9b3"></a>

## `GlucoseDisplayGate._`

Soukromý const konstruktor pomocné třídy.

Umístění: `mobile/lib/core/constants/glucose_display_freshness.dart`, řádky 74–74.

```dart
const GlucoseDisplayGate._();
```

**Vstupy a typy:** Bez argumentů; const soukromý konstruktor.

**Postup a větve:** Žádná pole ani I/O, veřejné použití je statické. Privátnost platí v Dart knihovně.

**Výstup:** Instance `GlucoseDisplayGate` dostupná konstrukcí jen uvnitř stejné knihovny.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Soukromé jméno není veřejný inicializační krok služby.

**Čas, stav a souběh:** Bez stavu, inicializace či dispose.

**Volající a návaznosti:** Vlastní implementace používá statické metody; žádný vnější caller tohoto konstruktoru nebyl doložen.

**Konkrétní příklad — NOT_EXECUTED (CGM22-12):** Vnější knihovna volá statickou metodu, nikoli tento private konstruktor.

<a id="symbol-d399cf8f9c2c9834"></a>

## `GlucoseDisplayGate.isDisplayable`

Povolí číselný readout jen v časovém okně.

Umístění: `mobile/lib/core/constants/glucose_display_freshness.dart`, řádky 81–88.

```dart
static bool isDisplayable(DateTime? timestamp, {DateTime? now})
```

**Vstupy a typy:** `DateTime?` timestamp; volitelné pojmenované `DateTime?` now, výchozí null.

**Postup a větve:** Null => false; age=(now??`DateTime`.now()).difference(timestamp); age < -5 min => false; jinak age <=60 min. Obě hranice včetně; bez inMinutes a bez zkoumání hodnoty/zdroje.

**Výstup:** `bool`: false pro chybějící čas a více než 5 minut napřed; jinak true do stáří 60 minut včetně.

**Vedlejší účinky:** Při nedodaném now se načte `DateTime`.now(). Žádný další efekt.

**Chyby a meze:** Neparsuje text času a nekontroluje číslo glukózy. Je to vlastní politika UI, ne klinický práh použitelnosti pro léčbu.

**Čas, stav a souběh:** Přesná `Duration`, nikoli inMinutes. Chování se při dalším volání může změnit s hodinami; volitelný now dodá pevný okamžik.

**Volající a návaznosti:** Dashboard chrání velký/duální readout a předanou číselnou hodnotu RescueButton; Libre/Dexcom detaily volí panel jen při přítomné hodnotě.

**Konkrétní příklad — NOT_EXECUTED (CGM22-13):** Přesně +60 min staré => true, +60 min a 1 mikrosekunda => false; razítko přesně 5 min napřed => true, více => false.

<a id="symbol-c572cc0246008cd1"></a>

## `GlucoseDisplayGate.age`

Vrátí známé stáří pro vysvětlení.

Umístění: `mobile/lib/core/constants/glucose_display_freshness.dart`, řádky 92–98.

```dart
static Duration? age(DateTime? timestamp, {DateTime? now})
```

**Vstupy a typy:** `DateTime?` timestamp; volitelné `DateTime?` now, výchozí null.

**Postup a větve:** Null a budoucnost nad 5 min => null. Záporné stáří v toleranci => `Duration`.zero. Staré nad 60 min se neodmítá.

**Výstup:** `Duration?`; null pro neznámé nebo nadtolerančně budoucí razítko, `Duration`.zero pro tolerovanou budoucnost, jinak skutečná `Duration`.

**Vedlejší účinky:** Případné čtení `DateTime`.now(), žádná mutace.

**Chyby a meze:** Nepoužívá horní limit 60 minut a neznámé stáří nezaměňuje s nulou.

**Čas, stav a souběh:** Samostatné volání se samostatným now; bez timeru.

**Volající a návaznosti:** `CgmValueTooOldPanel`.build, dále formatCgmAge.

**Konkrétní příklad — NOT_EXECUTED (CGM22-14):** Razítko 2 min napřed => `Duration`.zero; 2 hodiny zpět => `Duration`(hours:2), i když gate číslo nepovolí.

<a id="symbol-e06cad0f89fa3de3"></a>

## `formatCgmAge`

Vybere lokalizované minuty, hodiny, dny nebo neznámé stáří.

Umístění: `mobile/lib/presentation/widgets/cgm_value_too_old.dart`, řádky 46–52.

```dart
String formatCgmAge(AppLocalizations l10n, Duration? age)
```

**Vstupy a typy:** `AppLocalizations` l10n a nullable `Duration?` age, oba poziční.

**Postup a větve:** Null => unknown; inMinutes <60 => minutes; <1440 => hours; jinak days. Celé jednotky truncují; záporný přímý vstup sám neclampuje.

**Výstup:** `String` z cgmTooOldUnknownAge, cgmAgeMinutes, cgmAgeHours nebo cgmAgeDays.

**Vedlejší účinky:** Volání lokalizačního formatteru, bez I/O a změn stavu.

**Chyby a meze:** Přímou zápornou `Duration` neopravuje. V panelu přichází age z helperu, který tolerovanou budoucnost clampuje.

**Čas, stav a souběh:** inMinutes/inHours/inDays jsou celé jednotky; 59:59 zůstane minutový text, 60:00 hodinový.

**Volající a návaznosti:** `CgmValueTooOldPanel`.build; neprovádí výběr aktuálního senzoru.

**Konkrétní příklad — NOT_EXECUTED (CGM22-15):** 59 min => minuty; 60 => hodiny; 1439 => 23 hodin; 1440 => 1 den; null => neznámé stáří.

<a id="symbol-222584ca3d38289a"></a>

## `CgmValueTooOldPanel`

Vykreslí vysvětlující prázdný stav místo číselného readoutu.

Umístění: `mobile/lib/presentation/widgets/cgm_value_too_old.dart`, řádky 56–173.

```dart
class CgmValueTooOldPanel extends StatelessWidget
```

**Vstupy a typy:** Čtyři final vlastní pole: `DateTime?` lastTimestamp required, `String?` sourceLabel, `bool` showAlarmsNote=true a `DateTime?` now.

**Postup a větve:** Čtyři final parametry, bez vlastního timeru či streamu. O tom, zda se panel má použít, rozhoduje caller, nikoli isDisplayable uvnitř panelu.

**Výstup:** `StatelessWidget` s vysvětlujícím obsahem; veřejná konstrukce přes const constructor.

**Vedlejší účinky:** Konstrukce ani třída sama nic nenačítá.

**Chyby a meze:** Vlastní třída není gate; lze ji sestavit i pro fresh timestamp a vždy vykreslí vysvětlující panel.

**Čas, stav a souběh:** Bez timeru/streamu/dispose. Vstupy a případné další buildy zajišťuje rodič.

**Volající a návaznosti:** Dashboard Cgm readout větev a oba senzorové detaily; detaily dávají showAlarmsNote:false.

**Konkrétní příklad — NOT_EXECUTED (CGM22-16):** Přímo vytvořený panel s čerstvým časem stále zobrazí panel; caller musí předem vybrat větev.

<a id="symbol-0938a616105bf3c9"></a>

## `CgmValueTooOldPanel.new`

Přijme nullable required razítko a volitelné zobrazení kontextu.

Umístění: `mobile/lib/presentation/widgets/cgm_value_too_old.dart`, řádky 57–63.

```dart
const CgmValueTooOldPanel({super.key, required this.lastTimestamp, this.sourceLabel, this.showAlarmsNote = true, this.now})
```

**Vstupy a typy:** `Key?` key volitelný; required `DateTime?` lastTimestamp; `String?` sourceLabel=null; `bool` showAlarmsNote=true; `DateTime?` now=null.

**Postup a větve:** `Key?` key; `DateTime?` lastTimestamp required; `String?` sourceLabel defaultnull; `bool` showAlarmsNote defaulttrue; `DateTime?` now defaultnull. Konstrukce neověřuje stáří ani nenačítá data.

**Výstup:** `CgmValueTooOldPanel` s přímo uloženými final hodnotami.

**Vedlejší účinky:** Žádné čtení senzoru ani určení stáří při konstrukci.

**Chyby a meze:** required nullable znamená povinně uvést argument, ale null je dovolené. Bez validace sourceLabel či času.

**Čas, stav a souběh:** now lze předat jako pevný okamžik; nijak nenastavuje systémové hodiny.

**Volající a návaznosti:** Všechny tři caller větve dodají lastTimestamp/sourceLabel, senzorové detaily navíc false pro poznámku.

**Konkrétní příklad — NOT_EXECUTED (CGM22-17):** lastTimestamp:null je dovolené a pozdější build vysvětlí neznámé stáří; showAlarmsNote:false vypne jen text.

<a id="symbol-2c86ff9b0460e2a9"></a>

## `CgmValueTooOldPanel.build`

Složí pomlčku, nadpis, stáří, vysvětlení a další krok.

Umístění: `mobile/lib/presentation/widgets/cgm_value_too_old.dart`, řádky 87–172.

```dart
Widget build(BuildContext context)
```

**Vstupy a typy:** `BuildContext` context a dříve dodaná pole instance.

**Postup a větve:** Vynutí l10n pomocí !; použije age a formatter; sourceLabel trim; null age má pouze unknown text, jinak doplní neprázdný zdroj. showAlarmsNote podmiňuje text, ne skutečné alarmy. Akce je Text, ne tlačítko.

**Výstup:** `Widget`: plocha `gb.surface2` s okrajem `gb.border2`, pomlčkou, nadpisem, posledním stářím a texty.

**Vedlejší účinky:** Použije lokalizaci, téma a časový helper; nevykonává text doporučené akce.

**Chyby a meze:** `AppLocalizations`.of(context)! vyžaduje platnou lokalizaci. Unknown age nepřipojuje zdroj. showAlarmsNote mění jen odstavec, nedokládá ani nezapíná alert delivery.

**Čas, stav a souběh:** Při build se znovu spočítá stáří; vlastní hodinový ticker ani subscriptions zde nejsou.

**Volající a návaznosti:** Rodič si zvolí prázdný stav; build volá age a formatCgmAge. Text akce nemá onTap/onPressed.

**Konkrétní příklad — NOT_EXECUTED (CGM22-18):** Známé staré razítko a sourceLabel s mezerami zobrazí ořezaný zdroj; chybějící čas vynechá zdroj; false note odstavec nezobrazí.

<a id="symbol-3ab2e4ce280205f7"></a>

## `DataSourcesLinkTile`

Představuje navigační dlaždici Zdroje dat v nastavení upozornění.

Umístění: `mobile/lib/presentation/widgets/data_sources_link_tile.dart`, řádky 20–40.

```dart
class DataSourcesLinkTile extends StatelessWidget
```

**Vstupy a typy:** `StatelessWidget` bez vlastních instančních dat; statická route:`String`=/health-hub.

**Postup a větve:** Bez stavu a bez přepínače. Sdílený route /health-hub ukazuje na `HealthHubPage`.

**Výstup:** Dlaždice Zdroje dat navazující na `HealthHubPage`.

**Vedlejší účinky:** Sama třída nemění zdrojové nastavení.

**Chyby a meze:** Nenese aktuální seznam hlídaných zdrojů, přepínač ani potvrzení účinného alarmového stavu.

**Čas, stav a souběh:** Bez loading/state/subscription.

**Volající a návaznosti:** NotificationsPage ji vkládá do seznamu; stávající GoRoute staví `HealthHubPage`.

**Konkrétní příklad — NOT_EXECUTED (CGM22-19):** Kliknutí nesepne žádný zdroj ani alarm; otevře existující hub.

<a id="symbol-9ced42bb8e9f19ee"></a>

## `DataSourcesLinkTile.new`

Vytvoří dlaždici s volitelným Key? key.

Umístění: `mobile/lib/presentation/widgets/data_sources_link_tile.dart`, řádky 21–21.

```dart
const DataSourcesLinkTile({super.key});
```

**Vstupy a typy:** Volitelný `Key?` key předaný přes super.key; žádné další argumenty.

**Postup a větve:** Žádné další vstupy, stav či vedlejší účinky.

**Výstup:** const `DataSourcesLinkTile`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Konstrukce neověřuje dostupnost routeru; ta je relevantní až v callbacku.

**Čas, stav a souběh:** Bez asynchronní práce nebo dispose.

**Volající a návaznosti:** const `DataSourcesLinkTile`() v NotificationsPage.

**Konkrétní příklad — NOT_EXECUTED (CGM22-20):** const `DataSourcesLinkTile`() v Notifications vytvoří navigaci bez přenosu nastavení.

<a id="symbol-8b972a8878e21608"></a>

## `DataSourcesLinkTile.build`

Vykreslí lokalizovaný ListTile se šipkou a senzory.

Umístění: `mobile/lib/presentation/widgets/data_sources_link_tile.dart`, řádky 27–39.

```dart
Widget build(BuildContext context)
```

**Vstupy a typy:** `BuildContext` context s lokalizací, tématem a routerem pro pozdější tap.

**Postup a větve:** Vyžaduje l10n! a Theme; onTap volá context.push(route). Nečte CGM stav, neukládá data a neobsahuje error/loading větev.

**Výstup:** `ListTile` se senzory, lokalizovaným titulkem/podtitulkem, chevron a onTap.

**Vedlejší účinky:** Sestavení widgetu bez storage/API nebo změn alertů.

**Chyby a meze:** Lokalizace se dereferencuje pomocí !; neobsahuje vlastní error UI.

**Čas, stav a souběh:** Čisté sestavení; skutečnou navigaci zahájí až callback.

**Volající a návaznosti:** NotificationsPage; lokální české klíče notifSourcesTitle/notifSourcesSubtitle.

**Konkrétní příklad — NOT_EXECUTED (CGM22-21):** S lokalizací se objeví titulek Zdroje dat a podtitulek odkazující do Menu → Zdraví & wearables.

<a id="symbol-fb73046dc6ed3806"></a>

## `DataSourcesLinkTile.build.@onTap:1`

Zahájí navigaci na /health-hub po tapu.

Umístění: `mobile/lib/presentation/widgets/data_sources_link_tile.dart`, řádky 37–37.

```dart
() => context.push(route)
```

**Vstupy a typy:** Žádné parametry; typed target `VoidCallback` = void Function(). Uzavřený `BuildContext` a static route.

**Postup a větve:** Cílové rozhraní je `VoidCallback` / void Function(); navrácená navigační `Future` se neawaituje ani nezachytí. Je nutný router v contextu.

**Výstup:** Ignorovaný výsledek context.push(route); cílový onTap kontrakt je void.

**Vedlejší účinky:** Zahájí navigaci na /health-hub.

**Chyby a meze:** Žádné await, catch, fallback ani potvrzení otevření/připojení. Chybějící router řeší framework, nikoli callback.

**Čas, stav a souběh:** Nevlastní busy flag nebo ochranu opakovaného tapu; callback nečeká na návrat ze stránky.

**Volající a návaznosti:** `ListTile`.onTap ve vlastní build; GoRoute /health-hub vytváří `HealthHubPage`.

**Konkrétní příklad — NOT_EXECUTED (CGM22-22):** Tap vyvolá push existující `HealthHubPage`; žádný úspěch spojení či zapnutí alarmu se z návratu nedokládá.
