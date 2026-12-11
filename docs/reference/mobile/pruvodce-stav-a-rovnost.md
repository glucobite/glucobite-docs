# Stav průvodce: data, kopie a rovnost

[Reference implementace](../README.md) · [Tok stavu a ukládání](../../technika/pruvodce-stav-a-rovnost.md) · [Sdílený Cubit](pruvodce-sdileny-cubit.md) · [Navigace V2](../../technika/pruvodce-navigace.md)

`WizardState` je hodnotový objekt v paměti. Uchovává volby a pracovní LLU stav pro společnou datovou vrstvu V1/V2. Sám neukládá nastavení, nepřihlašuje uživatele, nepřevádí jednotky a nezaručuje správnost uloženého profilu. V2 používá stejný Cubit pro data, ale má jiný objekt pro postup mezi kroky.

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_state.dart`, celý aktuální soubor 145 řádků. Níže je všech devět vlastních deklarací, 14 polí, 11 konstant a čtyři členové jednoho enumu. Čtení zdroje proběhlo 5. listopadu 2026; aplikace ani příklady nebyly spuštěny. Starší přezkum celého Cubitu, navigace, cílů a převodů tím není obnoven.

## Čtrnáct hodnot a jejich počátky

Všechna pole jsou nenulová a `final`. Konstruktor jim poskytuje následující defaulty, ale jejich hodnoty nekontroluje. Defaulty nejsou načtená konfigurace ani medicínské doporučení.

| Pole a typ | Výchozí hodnota | Význam a hranice |
|---|---|---|
| `int currentStep` | `0` | Index alternativního V1. Neřídí aktuální postup V2 a není sám omezen na 0–5. |
| `String language` | `'cs'` | Kód jazyka, bez ověření podpory či změny globální lokalizace. |
| `String glucoseUnit` | `'mmol/L'` | Zobrazovací jednotka cílů. Pouhá změna pole sama nepřevádí číselná pole. |
| `double glucoseTargetLow` | `3.8` | Dolní cíl ve zobrazovací jednotce tohoto stavu; konstruktorový počátek není obnovený doporučený cíl. |
| `double glucoseTargetHigh` | `7.8` | Horní cíl ve zobrazovací jednotce; bez vlastní kontroly pořadí vůči dolnímu. |
| `String penType` | `'none'` | Kód volby pera. Nejde o enum ani doklad připojeného zařízení. |
| `String sensorType` | `'none'` | Kód zvoleného zdroje CGM, nikoli automatický důkaz funkčního senzoru. |
| `double alertRisingThreshold` | `6.5` | Prahová hodnota trendové větve držená callery kanonicky v mmol/L i při zobrazení mg/dL. |
| `double alertFallingThreshold` | `4.5` | Druhá trendová prahová hodnota, rovněž kanonicky mmol/L; stav sám nic nevyhodnocuje. |
| `bool isSaving` | `false` | Stavový příznak předávaný callerem. Není zámkem, transakcí ani potvrzením uložení. |
| `String lluEmail` | `''` | Pracovní text přihlášení LLU, včetně možnosti prázdného řetězce. Nejsou zde skutečné údaje. |
| `String lluPassword` | `''` | Pracovní heslový text v paměti. Kopie jej bez explicitní změny ponechá; neprobíhá šifrování ani vymazání paměti. |
| `LluLoginStatus lluStatus` | `LluLoginStatus.notLoggedIn` | Jedna ze čtyř deklarovaných variant pro UI; není sama ověřenou relací. |
| `String lluError` | `''` | Strojový kód či text pro caller/UI. Nemění se automaticky spolu se statusem. |

Cíle `glucoseTargetLow` a `glucoseTargetHigh` používají v běžných callerech zobrazovací jednotku ze `glucoseUnit`. Prahy `alertRisingThreshold` a `alertFallingThreshold` zůstávají v těchto callerech kanonicky v mmol/L. Samotný objekt tuto vazbu nijak nevynucuje; změna řetězce jednotky v `copyWith` není převod čísel. Heslové pole v tabulce je pouze definice rozhraní, nikoli skutečné heslo.

## Jedenáct konstant

Konstanty jsou deklarované údaje, nikoli další funkce nebo automaticky platná klinická pravidla.

| Konstanta a odvozený typ | Hodnota | Použití a omezení |
|---|---|---|
| `int totalSteps` | `6` | Počet stránek alternativního V1; používá jej isLastStep a V1 indikátor. V2 počítá kroky jinde. |
| `double glucoseLowMin` | `2.0` | Statická mez pro UI dolního cíle v mmol/L; constructor/copy ji nevynucují. |
| `double glucoseLowMax` | `5.0` | Horní UI mez dolního cíle, bez vlastní validace. |
| `double glucoseHighMin` | `6.0` | Dolní UI mez horního cíle, bez vlastní validace. |
| `double glucoseHighMax` | `15.0` | Horní UI mez horního cíle, bez vlastní validace. |
| `double defaultLowMgDl` | `68.0` | Historicky pojmenovaný číselný protějšek počátečního dolního stavu. Není hodnotou tlačítka obnovy doporučených cílů. |
| `double defaultHighMgDl` | `140.0` | Protějšek počátečního horního stavu, nikoli současný reset doporučených cílů. |
| `double mgDlLowMin` | `36.0` | UI mez dolního cíle při mg/dL, stav ji sám nevynucuje. |
| `double mgDlLowMax` | `90.0` | UI mez dolního cíle při mg/dL. |
| `double mgDlHighMin` | `108.0` | UI mez horního cíle při mg/dL. |
| `double mgDlHighMax` | `270.0` | UI mez horního cíle při mg/dL. |

Výchozí konstruktorová dvojice 3,8/7,8 a konstanty 68/140 se nesmějí zaměnit za současnou obnovu doporučených cílů. Existující `WizardCubit.restoreRecommendedTargets` čte `UserSettingsService.defaultGlucoseTargetLow/High`, tedy 3,9/10,0, a převod deleguje existující službě. Tato reference nepřidává ani neověřuje klinické doporučení.

<a id="symbol-790f9c03e8eae578"></a>

## 1. WizardState

ID: `SYMBOL-790f9c03e8eae578`. Zdroj `mobile/lib/presentation/pages/wizard/wizard_state.dart:4`, konec jednotky na řádku 142.

```dart
class WizardState
```

**Účel.** Představuje jeden hodnotový stav společné datové vrstvy průvodce V1/V2.

**Vstupy a výchozí hodnoty.** Čtrnáct nenulových final polí a jedenáct statických konstant jsou rozepsány v přehledu. Třída sama nepřijímá služby ani kontext obrazovky.

**Výstup.** Objekt s čitelnými poli, třemi indexovými predikáty, kopírováním a hodnotovou rovností. Enum přihlašování je samostatná deklarace.

**Postup a větve.** Annotation @immutable a final pole vyjadřují neměnný stav. Vlastní třída nemá kolekci, odběr, síť, načítání z disku, serializaci ani metodu reset. Každý stav může být nahrazen novou instancí přes caller Cubit.

**Vedlejší účinky.** Samotná deklarace nemá I/O ani vedlejší účinek. Předání dat jinam nebo jejich uložení jsou odpovědností volající služby.

**Chyby a omezení.** Konstruktor ani kopie nevalidují rozsahy, jednotky, pořadí cílů nebo soulad statusu a chybového textu. Obsah včetně heslového textu je stav v paměti, nikoli automaticky bezpečně redigovaný výstup.

**Životnost a souběh.** Žádný timer, timestamp, account generation, cancellation ani dispose. Neměnný objekt sám neřeší závody při sestavování/emitování stavů z asynchronních callerů.

**Volající a návaznosti.** WizardCubit začíná `const WizardState()`. WizardV2Page vytváří stejný Cubit pro data; jeho progres řeší vlastní WizardController. Alternativní WizardPage používá i indexové predikáty tohoto stavu.

**Ruční příklad `STATE9-01` — neprovedený.** V2 vytvoří sdílený Cubit s výchozím stavem, ale pořadí jeho viditelných kroků neurčuje currentStep ani totalSteps tohoto objektu.

<a id="symbol-fe2f7ce7e1f3447f"></a>

## 2. WizardState.new

ID: `SYMBOL-fe2f7ce7e1f3447f`. Zdroj `mobile/lib/presentation/pages/wizard/wizard_state.dart:5`, konec jednotky na řádku 20.

```dart
const WizardState({
  int currentStep = 0,
  String language = 'cs',
  String glucoseUnit = 'mmol/L',
  double glucoseTargetLow = 3.8,
  double glucoseTargetHigh = 7.8,
  String penType = 'none',
  String sensorType = 'none',
  double alertRisingThreshold = 6.5,
  double alertFallingThreshold = 4.5,
  bool isSaving = false,
  String lluEmail = '',
  String lluPassword = '',
  LluLoginStatus lluStatus = LluLoginStatus.notLoggedIn,
  String lluError = '',
})
```

**Účel.** Vytvoří stav s explicitně předanými hodnotami nebo se všemi čtrnácti výchozími hodnotami.

**Vstupy a výchozí hodnoty.** Všech čtrnáct named parametrů je volitelných a nenulových. Rozvinuté typy a defaulty jsou v signatuře; zdroj je zapisuje jako this-parametry.

**Výstup.** Nová WizardState, případně konstantní instance při konstantním použití. Počáteční cíle jsou 3.8/7.8 v mmol/L; texty LLU jsou prázdné.

**Postup a větve.** Hodnoty se přímo přiřadí do polí. Není zde převod mg/dL, načtení už uložených nastavení, reset služeb, kontrola jazyka ani pokus o přihlášení.

**Vedlejší účinky.** Pouze vytvoření datového objektu. Žádná persistence, šifrování či volání služby.

**Chyby a omezení.** Lze předat záporný currentStep, neznámé kódy nebo obrácené/neplatné číselné cíle. Defaulty nejsou medicínské doporučení ani důkaz nakonfigurovaného profilu.

**Životnost a souběh.** Konstrukce je synchronní; isSaving=false není záruka, že jiný caller nic neukládá.

**Volající a návaznosti.** WizardCubit.new pro počáteční stav a copyWith pro každou kopii. Tlačítko obnovy cílů používá jinou existující služební dvojici 3.9/10.0, nikoli konstruktorové defaulty nebo konstanty 68/140.

**Ruční příklad `STATE9-02` — neprovedený.** Symbolický stav s currentStep=-1, glucoseUnit neznámého kódu a dolním cílem vyšším než horní se vytvoří bez vlastní validační výjimky. Jde o ilustraci chybějícího guardu, nikoli návod nastavení.

<a id="symbol-1c687e48d29ee537"></a>

## 3. WizardState.isFirstStep

ID: `SYMBOL-1c687e48d29ee537`. Zdroj `mobile/lib/presentation/pages/wizard/wizard_state.dart:67`, konec jednotky na řádku 67.

```dart
bool get isFirstStep
```

**Účel.** Odpoví, zda je index přesně první pozicí V1.

**Vstupy a výchozí hodnoty.** Bez argumentů; čte int currentStep.

**Výstup.** Bool odpovídající pouze currentStep == 0.

**Postup a větve.** Jediné přesné porovnání. Nekontroluje, zda index patří do platného intervalu.

**Vedlejší účinky.** Žádné.

**Chyby a omezení.** Záporný index není rozpoznán jako první. Výsledek není obecnou validací či normalizací indexu.

**Životnost a souběh.** Synchronní getter nad neměnným objektem. Nemění navigaci ani stránku.

**Volající a návaznosti.** V1 tlačítko zpět a WizardCubit.v1PreviousStep. Navigaci V2 tato vlastnost neřídí.

**Ruční příklad `STATE9-03` — neprovedený.** Při `currentStep = 0` je true; při −1 i 1 je false. Není to podmínka `currentStep <= 0`.

<a id="symbol-8d175dd89eeccdfc"></a>

## 4. WizardState.isLastStep

ID: `SYMBOL-8d175dd89eeccdfc`. Zdroj `mobile/lib/presentation/pages/wizard/wizard_state.dart:68`, konec jednotky na řádku 68.

```dart
bool get isLastStep
```

**Účel.** Odpoví, zda je index přesně poslední pozicí šestikrokového V1.

**Vstupy a výchozí hodnoty.** Bez argumentů; čte currentStep a static const `totalSteps = 6`.

**Výstup.** Bool odpovídající currentStep == totalSteps - 1, tedy přesně 5.

**Postup a větve.** Jediné přesné porovnání, bez vazby na registr kroků V2 či dynamický počet viditelných kroků.

**Vedlejší účinky.** Žádné, neukládá completed a nespouští dokončení.

**Chyby a omezení.** Při indexu 6 je false, ne true. Nelze jej chápat jako >=poslední nebo jako potvrzení vyplněných povinných údajů.

**Životnost a souběh.** Synchronní getter, bez vlastního dokončovacího procesu.

**Volající a návaznosti.** V1 volba Další/Dokončit, podmínka Přeskočit a WizardCubit.v1NextStep. V2 používá WizardController.isLast/canFinishHere ve svém flow.

**Ruční příklad `STATE9-04` — neprovedený.** `currentStep = 5` dává true, `currentStep = 6` false; dosažení5 samo nic neuloží ani neověří účet či profil.

<a id="symbol-9f8431fbfb090403"></a>

## 5. WizardState.canSkip

ID: `SYMBOL-9f8431fbfb090403`. Zdroj `mobile/lib/presentation/pages/wizard/wizard_state.dart:69`, konec jednotky na řádku 69.

```dart
bool get canSkip
```

**Účel.** Vyjádří jednoduchou indexovou podmínku pro nabídku přeskočení ve V1.

**Vstupy a výchozí hodnoty.** Bez argumentů; čte currentStep.

**Výstup.** Bool pro currentStep >= 1.

**Postup a větve.** Nevylučuje poslední krok ani neplatně vysoký index. Caller V1 při kreslení tlačítka přidává také !state.isLastStep.

**Vedlejší účinky.** Žádné, sám nic nepřeskočí a nemění completed.

**Chyby a omezení.** Není úplnou autorizační či validační branou. Neposuzuje povinnost kroků, profil, síť ani stav ukládání.

**Životnost a souběh.** Pouze synchronní výpočet nad jedním objektem.

**Volající a návaznosti.** V1 dolní lišta kombinuje tuto vlastnost s další podmínkou. V2 předčasné dokončení má vlastní controllerové pravidlo; toto pole jej nenahrazuje.

**Ruční příklad `STATE9-05` — neprovedený.** Při indexech 1, 5 i 6 je getter true. Na indexu5 přesto V1 skryje tlačítko přes svou druhou podmínku `!isLastStep`.

<a id="symbol-ad53685294b1ae22"></a>

## 6. WizardState.copyWith

ID: `SYMBOL-ad53685294b1ae22`. Zdroj `mobile/lib/presentation/pages/wizard/wizard_state.dart:71`, konec jednotky na řádku 103.

```dart
WizardState copyWith({
  int? currentStep,
  String? language,
  String? glucoseUnit,
  double? glucoseTargetLow,
  double? glucoseTargetHigh,
  String? penType,
  String? sensorType,
  double? alertRisingThreshold,
  double? alertFallingThreshold,
  bool? isSaving,
  String? lluEmail,
  String? lluPassword,
  LluLoginStatus? lluStatus,
  String? lluError,
})
```

**Účel.** Vytvoří novou instanci a nahradí jen nenulové argumenty.

**Vstupy a výchozí hodnoty.** Všech čtrnáct named parametrů je nullable, s implicitním `null`. Null znamená zachovat odpovídající původní pole.

**Výstup.** WizardState, u níž každé pole vzniká výrazem parametr ?? this.pole. Nevrací this ani při volání bez argumentů.

**Postup a větve.** Všech čtrnáct polí explicitně předá do konstruktoru. Prázdný String, číselná nula, `false` či kterýkoli člen enumu jsou platné nahrazující hodnoty. Konstruktorové defaulty se na ponechaná pole znovu nepoužijí.

**Vedlejší účinky.** Pouze vytvoří kopii. Nic neukládá, nevysílá do Cubitu, nemění původní objekt a nečistí texty automaticky.

**Chyby a omezení.** Null nelze použít jako vymazání pole, protože všechna cílová pole jsou nenulová. Chceme-li vyprázdnit text, musíme předat prázdný řetězec. Změna samotného glucoseUnit nepřevede cíle; status a error mohou zůstat nekonzistentní.

**Životnost a souběh.** Synchronní kopie konkrétního receiveru, nikoli sloučení souběžných aktualizací. Caller musí rozhodnout, ze kterého aktuálního stavu kopíruje.

**Volající a návaznosti.** Cubit při načtení, setterech, LLU a příznaku ukládání vytváří kopii a samostatně ji emituje či ukládá. Jeho algoritmy se tím znovu nepřejímají.

**Ruční příklad `STATE9-06` — neprovedený.** Z dřívějšího symbolického stavu voláme copyWith(currentStep:0,isSaving:false,lluError:''). Tyto tři hodnoty se nahradí, parametr `lluPassword: null` zachová původní heslový text. Ani prázdné volání není reset na defaulty.

<a id="symbol-5d411065167264e0"></a>

## 7. WizardState.==

ID: `SYMBOL-5d411065167264e0`. Zdroj `mobile/lib/presentation/pages/wizard/wizard_state.dart:106`, konec jednotky na řádku 123.

```dart
bool operator ==(Object other)
```

**Účel.** Porovná dva stavy podle přesných hodnot všech čtrnácti polí se zachováním konkrétního runtime typu.

**Vstupy a výchozí hodnoty.** Object other; zdrojový typ je nenulový Object. Porovnávání s libovolným jiným objektem se zde neprovádí převodem.

**Výstup.** True pro identical(this,other), jinak jen pro druhý WizardState se stejným runtimeType a se všemi čtrnácti rovnými poli.

**Postup a větve.** Po zkratce identity ověří typ a runtimeType, potom pomocí && porovná currentStep až lluError v pořadí deklarovaném zdrojem. Double se srovnávají běžnou rovností, bez tolerance nebo převodu jednotek.

**Vedlejší účinky.** Žádné vlastní I/O, logování ani redakce. Zahrnutí hesla do rovnosti neznamená jeho zveřejnění; příklady zde používají pouze symbolické texty.

**Chyby a omezení.** Jediná odlišnost v isSaving, heslu, chybě nebo jiném poli znamená nerovnost. Numericky či klinicky podobné hodnoty se neslučují; rovnost sama nepotvrzuje platné údaje.

**Životnost a souběh.** Synchronní srovnání neměnných dat. Žádné informace o pořadí asynchronních úloh, účtu, době vzniku či přihlášené generaci.

**Volající a návaznosti.** Hodnotový kontrakt stavu pro porovnání dalších vrstev včetně Cubit/Bloc. Tato karta netvrdí nový průchod interním emit algoritmem knihovny.

**Ruční příklad `STATE9-07` — neprovedený.** Dva symbolické stavy se stejnými ostatními poli, ale odlišným heslovým textem, jsou nerovné. Stejně rozhoduje samotná změna isSaving; nezávisí to jen na indexu či cílech.

<a id="symbol-2a404391ddc400dc"></a>

## 8. WizardState.hashCode

ID: `SYMBOL-2a404391ddc400dc`. Zdroj `mobile/lib/presentation/pages/wizard/wizard_state.dart:126`, konec jednotky na řádku 141.

```dart
int get hashCode
```

**Účel.** Sestaví standardní hash datových polí pro hodnotové použití objektu.

**Vstupy a výchozí hodnoty.** Bez argumentů; čte všech čtrnáct polí, včetně heslového a chybového textu.

**Výstup.** Int z Object.hash(currentStep, language, glucoseUnit, glucoseTargetLow, glucoseTargetHigh, penType, sensorType, alertRisingThreshold, alertFallingThreshold, isSaving, lluEmail, lluPassword, lluStatus, lluError).

**Postup a větve.** Pořadí argumentů odpovídá čtrnácti polím rovnosti. runtimeType se do Object.hash samostatně nepředává, ačkoli jej == kontroluje.

**Vedlejší účinky.** Žádné vlastní ukládání či logování. Není zde výpočet heslového bezpečnostního hashe ani redakce textů.

**Chyby a omezení.** Stejný hash není důkaz rovnosti; různé stavy či typy mohou kolidovat. Výsledek nelze v této dokumentaci prohlašovat za trvalý jedinečný identifikátor, bezpečný token nebo anonymizovanou verzi hesla.

**Životnost a souběh.** Synchronní getter bez vlastního cache pole. Žádná životnost tokenu ani account scope.

**Volající a návaznosti.** Standardní hodnotové použití objektů v hash kolekcích a jazykových knihovnách; nový konkrétní produkční caller hashCode zde není odvozován jen z existence přepisu.

**Ruční příklad `STATE9-08` — neprovedený.** Pro dvě hodnotově rovné instance očekáváme shodný hash kontrakt, ale žádné konkrétní číslo jsme nepočítali. Shodné číslo samo nestačí k rozhodnutí, že jde o stejný stav.

<a id="symbol-eec19fe6b17e2411"></a>

## 9. LluLoginStatus

ID: `SYMBOL-eec19fe6b17e2411`. Zdroj `mobile/lib/presentation/pages/wizard/wizard_state.dart:145`, konec jednotky na řádku 145.

```dart
enum LluLoginStatus { notLoggedIn, loggingIn, loggedIn, error }
```

**Účel.** Vyjmenuje čtyři UI stavy pokusu o přihlášení LibreLinkUp v průvodci.

**Vstupy a výchozí hodnoty.** Žádné vlastní konstruktory ani pole; členové mají přesná jména notLoggedIn, loggingIn, loggedIn a error v tomto pořadí.

**Výstup.** Hodnota typu LluLoginStatus. Každý člen patří do jedné deklarace, nejde o čtyři nové vlastní funkce.

**Postup a větve.** Enum pouze poskytuje varianty. Přechody volí Cubit a jejich zobrazení UI; deklarace sama nespouští síť, neověřuje účet ani neupravuje lluError.

**Vedlejší účinky.** Žádné.

**Chyby a omezení.** loggedIn samo nezaručuje platnou session nebo shodu účtu, loggingIn samo nevytváří běžící úlohu a error samo nenaplní chybový text. Synteticky lze vytvořit nekonzistentní state.

**Životnost a souběh.** Žádný čas, retry, cancel ani výchozí přechod. Implicitní ordinal nelze vydávat za zde definovanou stabilní serializaci, protože vlastní serializace neexistuje.

**Volající a návaznosti.** Konstruktor má `notLoggedIn`. Cubit volí varianty při LLU pokusu; `cgm_connect_step` ve V2 čte status a zvlášť mapuje chybový text do UI.

**Ruční příklad `STATE9-09` — neprovedený.** Zkonstruujeme symbolický state s `lluStatus: LluLoginStatus.loggedIn` a prázdnými přihlašovacími texty. Enum nic nezamítne a žádné přihlášení neprovede.

## Členové stavu přihlášení

| Člen | Co předává UI | Co sám nedokládá |
|---|---|---|
| `notLoggedIn` | Nepřihlášený stav formuláře | Neprovádí odhlášení jiné služby ani mazání údajů. |
| `loggingIn` | Caller hlásí probíhající pokus | Nezajišťuje běžící úlohu, zámek ani zrušení. |
| `loggedIn` | Caller označil přihlášení za úspěšné | Neověřuje aktuální účet, platnost relace či dostupnost dat. |
| `error` | Caller označil chybový stav | Sám nenaplní `lluError` ani nepřeloží hlášku. |

## Co zde není

Soubor nemá vlastní `toJson`, `fromJson`, reset, ukládání, načítání, časovou značku, generační kontrolu účtu ani `dispose`. Kopie dat není snímek databázové transakce a `isSaving` je pouze pole. Změnu i její trvalé uložení musí zajistit skutečný caller. Hash a rovnost nejsou diagnostický export a nemají sloužit jako redakce přihlašovacích textů.
