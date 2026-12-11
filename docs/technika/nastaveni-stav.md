# Řídicí stav Nastavení a připojení LibreLinkUp

[Technická příručka](README.md) · [Úplná reference](../reference/mobile/nastaveni-stav.md) · [Návod nastavení](../uzivatel/nastaveni.md) · [Úložiště](mistni-nastaveni.md) · [Senzory](../uzivatel/senzory.md)

`SettingsCubit` propojuje obrazovky s UserSettingsService, AppSettingsNotifier, AuthRepository, ProfileRepository a LibreLinkUpService. Drží SettingsState a dočasné LLU přihlašovací údaje čekající na výběr sledovaného člověka. Tyto údaje nejsou totéž co token backendového účtu.

## Načtení a uložení

Počáteční SettingsState je stav načítání. Jeho konstruktor má cíle 3,8/7,8, theme system a notifications=true; nejde o potvrzené preference. LoadSettings sekvenčně přečte místní úložiště a nahradí je aktuálními hodnotami služby, u čistého úložiště například cíli 3,9/10 mmol/L, theme dark a notifications=false. Návody proto vycházejí z načteného nastavení, nikoli defaultů konstruktoru.

LoadSettings nemá vlastní catch/finally, ochranu souběhu, generaci účtu nebo závěrečnou kontrolu isClosed. Neočekávaná výjimka závislosti může ponechat loading. Tolerantní gettery však řadu chyb úložiště převedou na defaulty ještě před ním; dokončené načtení tak samo neprokazuje čitelnost všech původních hodnot.

| Druh změny | Pořadí |
|---|---|
| Běžný přepínač, enum nebo číslo | emit nového stavu → await místního setteru |
| Jazyk / starší volba režimu | emit → await AppSettingsNotifier |
| Vyhlazení grafu | emit → místní zápis → ping posluchačům |
| Přidání, úprava a odebrání pera | místní zápis → opětovné čtení seznamu → emit |
| Kompatibilní setter cíle | emit vstupního čísla → převod při mg/dL → místní zápis → nečekané dokončení profilového PUT |

Běžné změny nemají rollback při selhání persistence. Uživatelsky zobrazený nový stav může zůstat, i když se zápis nepodařil. Stejná další hodnota může podle rovnosti stavu vynechat nové oznámení onChange, přesto se samotný setter úložiště znovu zavolá.

## Záloha a aplikační log

OnChange přeskočí pouze nextState.isLoading=true. Jinak vyhledá AppSettingsSyncService a zavolá pushDebounced. Zálohu tedy naplánuje také konec načítání obrazovky, nikoli jen uživatelská změna. Emit probíhá před většinou místních zápisů; plánování není potvrzení, že disk už obsahuje novou hodnotu. Samotná [zálohovací služba](obnova-nastaveni.md) řeší odklad, spojování požadavků a další brány.

Settings_changed se explicitně loguje po úspěšném uložení hypo/hyper enabled, globálního notifications_enabled a connection_mode. Ostatní settery této třídy tento helper nevolají. Helper spouští Future logu bez čekání; jeho catch chrání synchronní vyhledání/spuštění, nikoli libovolnou pozdější výjimku. Skutečný AppEventLogger.log má kolem vložení události vlastní try/catch; test s vyhazujícím nosičem není důkaz pádu produkčního loggeru.

## Jednotky a dostupnost starších setterů

Změna glucoseUnit nepřevádí čísla cílů nebo uložených měření. Kompatibilní setGlucoseTargetLow/High předpokládají vstup ve zobrazovací jednotce: při přesném mg/dL převedou hodnotu na mmol/L do úložiště a profilu, ale v SettingsState ponechají původní vstup. Po novém loadSettings se cíle načítají v kanonických mmol/L.

Současná SettingsPage přesunula číselnou úpravu cílů do Profilu. Tyto starší veřejné metody nejsou důkazem dalšího dostupného slideru na dnešní stránce. Podobně setThemeMode zůstává rozhraním, zatímco současné UI nabízí [akcent](vzhled-aplikace.md) a účinný režim je tmavý.

Profilový PUT cíle není awaitován. Lokální setter může skončit, zatímco server ještě neodpověděl. Chyba Future se zachytí diagnostikou a prázdnou mapou; nedojde k rollbacku, uživatelské chybě nebo nové čekající profilové značce v této metodě.

## LibreLinkUp: výběr člověka

```mermaid
flowchart TD
  A[LLU email a heslo] --> B[connectWithResult]
  B --> G{Stejná generace účtu?}
  G -->|ne / accountChanged| X[Zahodit pending, vrátit změnu účtu]
  G -->|ano| C{Je třeba vybrat člověka?}
  C -->|ano| M[Dvojice pouze v paměti, připojení false]
  M --> P[Výslovné patientId]
  P --> B
  C -->|ne| S[Uložit email a heslo do trezoru]
  S --> O{Výsledek ok?}
  O -->|ano| T[Emit připojeno a await historie]
  O -->|ne| F[Emit nepřipojeno]
```

1. Před connectWithResult se zachytí AccountScope.currentGeneration.
2. Pokud služba vrátí accountChanged nebo generace již nesouhlasí, pending se smaže a vrátí se výsledek změny účtu. Emit false je v této větvi chráněný isClosed.
3. SelectionRequired i patientNotFound ponechají dvojici pouze v pending paměti a vrátí možnosti výběru.
4. V ostatních případech se email a heslo uloží do trezoru, i když výsledek připojení není úspěšný. Při neúspěchu se email ve SettingsState neaktualizuje, a může se proto lišit od uloženého.
5. Při úspěchu se emituje email a lluLoggedIn=true, teprve potom se čeká na fetchAndSaveHistory. Cubit sám případnou výjimku historie nezachytí, což prokázal vyhazující nosič. Skutečná fetchAndSaveHistory ale chyby své síťové/databázové fáze zachytí a vrátí 0. Návratový počet Cubit nepoužívá: připojeno proto neznamená, že přibyly historické body.

LluChoosePatient používá pending dvojici, jinak dříve uloženou. Chybějící/prázdné údaje vracejí loginFailed; výslovné patientId je předáno dalšímu lluLogin. LluCancelPatientChoice maže pouze pending, nikoli starší přihlášení v trezoru nebo existující relaci služby.

Kontrola generace proběhne po připojení, ale neopakuje se mezi dvěma await zápisy přihlášení ani před historií. Řízená změna generace při prvním zápisu v RAM nosiči proto nezabránila druhému zápisu. Jde o mez této řídicí vrstvy; skutečná LLU služba má vlastní ochrany a nebyl proveden žádný přenos skutečných údajů mezi účty.

Ostatní dokončovací větve nemají obecnou isClosed ochranu. Pokud během čekání zanikne Cubit, obyčejné dokončení se stále pokusí emitovat stav. Test použil výslovný nosič, který emit po uzavření odmítá; skutečný Flutter lifecycle nebyl spuštěn. Dva souběžné přihlašovací pokusy tato třída sama neserializuje.

## Odpojení, průvodce a odhlášení

LluLogout nejprve zahodí pending, awaituje service.disconnect, smaže místní LLU dvojici a emituje prázdný email/nepřipojeno. False výsledku disconnect nebrání lokálnímu úklidu: znamená neúspěšné serverové odpojení, které lze samostatně zkusit přes lluRetryServerDisconnect. Výjimka služby nebo trezoru může přerušit další kroky; nelze z ní odvodit dokončený úklid.

ResetWizard jen deleguje odstranění značek průvodce. Nenaviguje, nemaže zdravotní záznamy a sám nemění SettingsState. Navigaci obstará UI.

Logout nastaví was_logged_in=true, pak awaituje AuthRepository.logout. Chyba prvního zápisu zabrání odhlášení, pozdější chyba příznak nevrátí. Skutečný širší úklid určuje [repository přihlášení](prihlaseni-mobilu.md); komentář Cubitu není zárukou zachování biometrických údajů.

## Rovnost stavu a ověření

SettingsState má final pole, ale penConfigs může být měnitelný předaný List. CopyWith jej bez náhrady sdílí. Rovnost porovnává seznam obsahově listEquals, hashCode však vloží celý List jako objekt do Object.hashAll. Dva obsahově rovné stavy proto mohou mít různé hashe; původní implementace tento rozpor prokázala v izolovaném scénáři.

Všech 47 symbolů má významové karty. 35/35 scénářů vykonalo původní SettingsCubit/State a původní místní závislosti. Cubit/GetIt, LLU/Auth/Profile, logování, plánování zálohy a úložiště byly výslovné náhrady. Žádný skutečný Flutter render, účet, heslo, pacient, HTTP, serverové odpojení nebo telefonní průchod nebyl proveden.
