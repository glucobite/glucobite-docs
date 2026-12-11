# Jak průvodce drží stav a proč kopie není uložení

[Technická příručka](README.md) · [Všech devět kontraktů](../reference/mobile/pruvodce-stav-a-rovnost.md) · [Sdílená datová vrstva](pruvodce-v1-a-sdilena-data.md) · [Navigace V2](pruvodce-navigace.md)

Průvodce má oddělené **hodnoty formuláře**, **ukládání** a **postup mezi kroky**. `WizardState` obsahuje hodnoty a pracovní stav. `WizardCubit` nové stavy vytváří, emituje a podle konkrétní metody volá ukládací služby. Ve V2 řeší navigaci samostatný `WizardController`. Výchozí počet šesti kroků ve stavu patří alternativnímu V1 a není počtem současného seznamu V2.

## Vznik a načtení

Cubit začne s `const WizardState()`. To je pouze počáteční hodnota v paměti: jazyk `cs`, jednotka `mmol/L`, cíle 3,8/7,8, žádné zvolené pero či senzor, dva trendové prahy 6,5/4,5 a prázdné LLU texty se statusem `notLoggedIn`. Konstruktor nečte disk ani server. Neznamená to, že uživatel právě tato nastavení má, ani že jde o doporučené léčebné cíle.

Při načítání může Cubit vytvořit nový stav podle nastavení a služeb. V omezeném přečteném calleru jsou cíle převedené do zvolené zobrazovací jednotky, zatímco trendové prahy zůstávají kanonicky v mmol/L. Závěrečné shrnutí tuto odlišnost respektuje. State ale neobsahuje vlastní převod ani kontrolu; samotné nastavení `glucoseUnit` nestačí.

Tlačítko pro obnovení doporučených cílů má odlišnou cestu. Existující Cubit bere dvojici 3,9/10,0 ze `UserSettingsService.defaultGlucoseTargetLow/High`. Počáteční hodnoty 3,8/7,8 ani konstanty `defaultLowMgDl=68.0` a `defaultHighMgDl=140.0` nejsou tímto resetem. Převod, serverový profil a klinické podklady jsou samostatně posouzený kontext; tento modul je znovu nepřejímá.

## Kopie a explicitní vyprázdnění

`copyWith` přijímá 14 nullable named parametrů. Každé pole vybírá výrazem `parametr ?? this.pole`. Nemá zvláštní režim resetu a všechny vybrané hodnoty předá konstruktoru explicitně. Nová instance vznikne i bez argumentů.

| Symbolické volání nebo podmínka | Ruční očekávání; scénář nebyl spuštěn |
|---|---|
| `copyWith()` | Nový objekt se stejnými hodnotami. Žádný návrat na defaulty, emit či zápis. |
| `copyWith(lluError: null)` | Původní chybový text zůstane. |
| `copyWith(lluError: '')` | Text bude explicitně prázdný. |
| `copyWith(currentStep: 0, isSaving: false)` | Použije nulu i `false`; nejsou zaměněny za chybějící argument. |
| `copyWith(glucoseUnit: 'mg/dL')` bez změny cílů | Řetězec se změní, číselné cíle se zde nepřepočtou. |
| `copyWith(lluStatus: LluLoginStatus.error)` | `lluError` se automaticky nemění. |

Původní objekt zůstane stejný. Nový objekt není automaticky aktuálním stavem Cubitu a nic se nepersistuje, dokud to neudělá caller. Dvě asynchronní úlohy mohou vycházet z různých dřívějších objektů; state nemá vlastní verzi, account epochu ani sloučení. `isSaving` není mutex ani potvrzení commitnuté změny.

## Přesný význam indexových getterů

| `currentStep` | `isFirstStep` | `isLastStep` | `canSkip` |
|---|---|---|---|
| −1 | `false` | `false` | `false` |
| 0 | `true` | `false` | `false` |
| 1 | `false` | `false` | `true` |
| 5 | `false` | `true` | `true` |
| 6 | `false` | `false` | `true` |

Tabulka je ruční rozpis tří výrazů, nikoli běh aplikace. Getter první pozice je přesná rovnost s nulou, poslední je přesná rovnost s pětkou, přeskočení je pouze index alespoň jedna. Nejde o obecnou validaci rozsahu. V1 tlačítko přeskočení navíc vyžaduje `!state.isLastStep`, takže samotné `canSkip=true` na pětce nezaručuje jeho nabídku. Žádný z getterů sám nenastaví dokončení nebo neověří povinný profil.

Výchozí router volí V2 pomocí flagu s defaultem `true`; nastavení konkrétního sestavení tím není doloženo. V2 skutečně vytváří stejný datový Cubit, ale naviguje svým controllerem. Název staršího souboru proto neznamená, že celý stav je archivní; zároveň jeho v1 index není indexem viditelného kroku V2.

## Rovnost a hash

Operátor nejprve přijme identický objekt. U dvou různých instancí vyžaduje `WizardState`, shodný `runtimeType` a přesnou rovnost všech 14 polí. Zahrnuje i `isSaving`, `lluEmail`, `lluPassword`, `lluStatus` a `lluError`; nerozhodují pouze viditelné cíle nebo index. Čísla nejsou porovnávána s tolerancí ani po převodu jednotek.

`hashCode` předá stejných 14 hodnot ve stejném pořadí do `Object.hash`. Samostatný `runtimeType` v argumentech není. Hash umožňuje kolize a jeho shoda nedokládá rovnost. Není zde definován bezpečnostní hash hesla, redakce přihlašovacích údajů nebo trvalý identifikátor stavu. V této práci se žádné skutečné přihlašovací texty ani jejich hash nečetly či nepočítaly.

## LLU je popisek stavu, nikoli samostatné přihlášení

Enum obsahuje jen `notLoggedIn`, `loggingIn`, `loggedIn` a `error`. Přechody volí Cubit; v2 formulář zvlášť čte status a chybový text. Samotný enum neodesílá požadavek, nevytváří relaci, neověřuje účet a nemaže heslo. I nekonzistentní kombinaci lze přímo zkonstruovat, například `loggedIn` s prázdnými texty nebo `error` bez hlášky.

## Hranice ověření

Celý malý stavový soubor byl přečten 5. listopadu 2026. Callery V1/V2, Cubit a dvě služební defaultní hodnoty byly čteny jen v potřebném omezeném rozsahu. Starší posudky jejich úplných algoritmů, ukládání, převodů a klinických cílů se tím neobnovují.

Devět individuálních a dvanáct doplňkových příkladů je ručních a **neprovedených**. Aplikace, parser/AST, import, test, databáze, síť, zařízení ani vykreslení widgetu nebyly spuštěny. Výklad popisuje chování kódu, nepředstavuje klinické schválení.
