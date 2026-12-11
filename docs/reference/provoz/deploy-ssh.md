# Reference nasazení backendu a společné SSH vrstvy

[Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-backendu.md) · [Plná testovací brána](plna-brana.md) · [Kontrola zdraví](kontrola-zdravi.md)

Původní přezkoumaný rozsah těchto dvou modulů měl 22 pojmenovaných funkcí, devět callbacků a sedm řídicích/vložených částí. Tato historická stránka obsahovala 36 karet a dvě související [Get-Sekce](kontrola-zdravi.md#symbol-fd4919932d477a42) a [G5 dispatch](plna-brana.md#symbol-10f35af3d8817a5d). Nový samostatně přezkoumaný helper `Over-TracebackVLogu` je doplněný níže. Jeho ruční revize a omezené doplnění volajícího nepředstavují novou úplnou inventuru, parser ani vykonání celých dnešních souborů. Doplněné jsou i čtyři funkce odpojeného nasazení (K-R2Z-1): `Invoke-DocteniNasazeni`, `New-OdpojitelnySkript`, `New-DocteniSkript` a `Read-DoctenyVysledek`. Popisují je karty z ručního čtení zdroje na HEAD `2706aad73`, bez parseru a bez spuštění.

Funkce v těchto souborech jsou na nejvyšší úrovni; řádek je orientace a callback má pojmenovanou roli podle události. Anonymní blok uvnitř komentáře nebo doslovné Bash šablony není další PowerShell callback. Rozsah vychází ze skutečného PowerShell parseru a jednotlivě přečtených vazeb.

Rodičovský scénář je **správce → místní brány → případný commit/push → SSH → serverové brány/build → měření → doklad**. Společný modul vlastní text šablony, klasifikaci změn, způsob komunikace a parser sekcí. Nemá vlastní plánovač; funkce používají nasazovací a kontrolní skripty. Hodnoty jako RepoRoot, ErrorActionPreference, hostitelský výstup a LASTEXITCODE tvoří důležité skryté vazby popsané u jednotlivých položek.

## Modul `scripts/deploy-backend.ps1`

<a id="symbol-408b49e2c93a152d"></a>
### `Over-TracebackVLogu`

**ID:** `SYMBOL-408b49e2c93a152d` · **Umístění:** `scripts/deploy-backend.ps1:129–186` · **Role:** místní provozní kontrola po vzdáleném nasazovacím kroku, před místním vyhodnocením zachycených výsledků kontrol a zápisem evidence.

```powershell
function Over-TracebackVLogu ([string]$Log, $Vyjimky)
```

Určí, zda mezi zachycenými řádky s Traceback zůstává nevysvětlený řádek, a samostatně vypíše počty jmenovitě vyloučených hlášek. Nový guard patří současnému zdroji run7; jeho přítomnost neprokazuje nové nasazení. Nemění historický výsledek run6, kdy původní skript po startu kontejneru skončil kódem 1.

**Vstupy a výstup:** `Log` je již zachycený text sekce, nikoli cesta k souboru. `Vyjimky` je objekt `Pravidla` / `Chyba` ze společného `Get-JmenoviteVyjimky`, který nyní sídlí v `scripts/_ssh-common.ps1`. Při chybě loaderu se nepoužije žádné pravidlo. Bez řádků s Traceback je návrat tichý; při všech známých řádcích následují hostitelské výpisy `Ok` a `Say`; při neznámém se přes `Die` ukončí celý proces s kódem 1. Nejde o návrat booleanu ani o důkaz úspěchu celého nasazení.

**Přesný postup a meze shody:** Funkce odstraní CR, rozdělí LF a ponechá řádky odpovídající `-match 'Traceback'` kdekoli v textu. PowerShell `-match` je zde bez rozlišení velikosti písmen. Logger z pravidla se escapuje do regexu `(?<![\w.])…(?![\w.])`; před a za tokenem nesmí být znak `\w` nebo tečka. Jde stále o hledání v celém syrovém řádku, nikoli parsování skutečného JSON pole logger. Jméno podloggeru s tečkou navíc neodpoví, ale stejný oddělený token v jiném textovém poli může odpovědět. Druhá podmínka je `.Contains(Vzor)`: **podřetězec kdekoli na řádku, s rozlišením velikosti písmen**, nikoli začátek zprávy. První vyhovující pravidlo vyhrává; jeho počet se zvýší a další pravidla se pro tento řádek nezkoušejí.

**Účinky, chyby a zotavení:** Počty známých se uchovají v pořadí prvního nalezení pravidla, neznámé řádky v pořadí vstupu. Pokud některý zůstane, diagnostika obsahuje případnou chybu loaderu, známé počty a první neznámý řádek po `Trim`; nad 300 znaků z něj ponechá prvních 300 a připojí doslovné ` ...`. Zkrácení není redakcí citlivých údajů; i výřez může obsahovat tajemství nebo osobní údaje. Potom vypíše radu s příkazem SSH jako text a zavolá `Die`. Příkaz sama nevykoná, logy nemaže, nic nerestartuje a nezajišťuje rollback. Parametry pro diagnostickou větu `Server`, `SRV_REPO` a `SERVICE` jsou implicitním okolím. Všechna pravidla musí mít tvar z loaderu; libovolně poškozený ručně předaný objekt funkce všeobecně nezachytává.

**Čas a souběh:** Jde o synchronní průchod textem bez vlastní cache, zámku, plánování nebo trvalého počítadla. Počty platí pouze pro toto volání a pro zachycené okno od volajícího. Žádný Traceback znamená tichý návrat i při chybě loaderu; samotný helper potom chybu pravidel neohlásí. Řádek CRITICAL bez textu Traceback do této kontroly nevstoupí.

**Tři různé kontrakty nad společnými pravidly:** Backend `_noise_filter_rule` vyžaduje strukturované přesné `logger_name == wanted_logger` a `event.startswith(prefix)`, obojí s rozlišením velikosti písmen. Health-check v příslušném logovém součtu vybírá `traceback|critical` a používá `grep -vF` podle message podřetězce bez kontroly loggeru. Deploy přidává token loggeru, ale stále používá podřetězec zprávy a jinou velikostní citlivost. Společný datový soubor tedy nezajišťuje stejný výsledek všech měřidel. Jde o zdrojový rozdíl; žádný skutečný chybný incident ani klinický dopad nebyl tímto rozborem zjištěn.

**Současný kód** (HEAD `b035f4456`): Počet jmenovitě vyloučených řádků uloží i do `$script:TracebackVyloucene`, takže se dostane do evidence nasazení (K7-28). Rada s celým logem používá `docker compose --env-file ../.env logs`.

**Volající a návaznosti:** `main.verification` předává sekci `LOG` a výsledek loaderu na řádku 1079. Vzdálená šablona už před návratem na PC shromažďuje také Alembic/live/health/souhlasy; helper tedy předchází jejich místnímu vyhodnocení, nikoli nutně samotným dotazům. Sekce LOG je omezený výběr: z posledních 3 000 řádků podle vybraných markerů nejvýše posledních 30 shod, nikoli celý log. Vnořené role filtru `Where-Object` a sestavení počtů `ForEach-Object` jsou součástí této karty. Použité `Ok`, `Say` a `Die` jsou místní funkce nasazovacího skriptu. Loader a konzumenti čtou data `backend/utils/log_noise_rules.json`; tento rozbor neobnovuje celý význam všech jejich funkcí a nenahrazuje další kontroly schématu, dostupnosti nebo souhlasů.

**Příklady, pravidla a ověření:** Ručně odvozené případy zahrnují tichý návrat, neznámý řádek, chybu loaderu, první vyhrávající pravidlo, počty při STOP, velikost písmen, podlogger, text mimo pole logger a zkrácení diagnostiky. Všechny jsou **NOT_EXECUTED**; původní skript, parser ani testy se nespouštěly. Žádný výpočet dávky, IOB ani klinické pravidlo se zde netvoří. Aktuálnost je vázaná na piny a úplné ruční čtení pouze tohoto helperu, nikoli celých zdrojových souborů. Podrobné důkazy a nález drží pracovní evidence.

**Souvislosti:** [Provozní výklad jmenovitých výjimek](../../provoz/nasazeni-backendu.md#jmenovite-vyjimky-logu) · [Kontrola zdraví](kontrola-zdravi.md) · [Logy a sběr chyb](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-fe8764af464f85d8"></a>
### `Say`

**ID:** `SYMBOL-fe8764af464f85d8` · **Umístění:** `scripts/deploy-backend.ps1:115`

```powershell
function Say ($t)
```

Vypíše běžný informační řádek pro správce.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vstup t vloží za pět mezer a předá Write-Host. Vrací pouze výpis do hostitele, nikoli stav operace nebo datový výsledek. Používají jej místní brány, komentování výstupu commitu, interpretace serveru a závěrečné rady. Neupravuje předaný obsah ani nekontroluje jeho bezpečnost; výpis není důkaz dokončení příkazu.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-4bcc57e90744e198"></a>
### `Head`

**ID:** `SYMBOL-4bcc57e90744e198` · **Umístění:** `scripts/deploy-backend.ps1:116`

```powershell
function Head ($t)
```

Oddělí další etapu nasazení viditelným nadpisem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejprve vypíše prázdný řádek, potom text t mezi značkami === azurovou barvou. Volá řídicí tělo před branami, pushem, spojením, ověřením a evidencí. Nemění stav nasazení a nevrací úspěch etapy. Barva je pomocné označení textového nadpisu.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-05c0f5b2ec0daaf4"></a>
### `Ok`

**ID:** `SYMBOL-05c0f5b2ec0daaf4` · **Umístění:** `scripts/deploy-backend.ps1:117`

```powershell
function Ok ($t)
```

Označí konkrétní kladnou zprávu zeleným OK.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přidá prefix OK a barvu Green do Write-Host. Nerozhoduje pravdivost zprávy, podmínku musí vyhodnotit volající. Používají ji jednotlivé kontrolované větve i callback zobrazující poslední commit. Jedno OK není celkovým výsledkem nasazení; ten určuje konec podle live, schématu, health a G7.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-7a7b874c08154e0d"></a>
### `Warn`

**ID:** `SYMBOL-7a7b874c08154e0d` · **Umístění:** `scripts/deploy-backend.ps1:118`

```powershell
function Warn ($t)
```

Označí upozornění žlutým prefixem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Předá text t do Write-Host s prefixem !! a barvou Yellow. Samo nezastavuje skript a neposkytuje návratový kód. Některá varování dovolují pokračovat, jiná předcházejí Die nebo pozdějšímu nenulovému konci. Čtenář musí sledovat konkrétní řídicí větev, nikoli jen barvu.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-45833e520f0f5dd0"></a>
### `Die`

**ID:** `SYMBOL-45833e520f0f5dd0` · **Umístění:** `scripts/deploy-backend.ps1:120`

```powershell
function Die ([string]$Text, [string[]]$Jak)
```

Vypíše důvod zastavení a ukončí skript kódem 1.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Parametry Text a nepovinné pole Jak tvoří červenou zprávu STOP a jednotlivé žlutě uvedené kroky nápravy. Volá místní brána, chybný push a interpretace vzdálené chyby. Exit 1 ukončuje aktuální skript; funkce nevrací provedené zápisy, commit nebo spuštěný server do předchozího stavu. V novém ověření byla místo ní výslovná RAM náhrada, původní exit se nevykonal.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-db519fca57561551"></a>
### `Kod-Gitu`

**ID:** `SYMBOL-db519fca57561551` · **Umístění:** `scripts/deploy-backend.ps1:188`

```powershell
function Kod-Gitu ([object[]]$Vystup)
```

Oddělí skutečný celočíselný návratový kód od textového výstupu Gitu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Z Vystup vytvoří pole, vezme poslední položku a přijme ji jen při typu Int32. Prázdné pole, text i řetězec 0 vracejí -1, tedy neznámý výsledek. Volají add, commit a push přes Git-Bez-Otazek, který může do pipeline pustit řádky a nakonec kód. Nezjišťuje stav pracovního stromu nebo vzdáleného refu; následné brány jej měří zvlášť.

**Druh ověření:** Přesné původní tělo vybrané funkce vykonané nad syntetickým vstupem; Git je výslovný RAM provider. Žádný skutečný repozitář nebo nasazení.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-b84e031d55148013"></a>
### `Git-Hlava`

**ID:** `SYMBOL-b84e031d55148013` · **Umístění:** `scripts/deploy-backend.ps1:202`

```powershell
function Git-Hlava ()
```

Přečte plný místní HEAD pro porovnání před a po commitu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Použije uzavřený RepoRoot a git rev-parse HEAD, spojí výstup a ořízne okraje; stderr přesměruje do null. Během volání nastaví ErrorActionPreference Continue a ve finally obnoví původní hodnotu. Vrací text nebo prázdno, ale samostatně neověřuje formát SHA ani LASTEXITCODE. Volající po commitu vyžaduje neprázdný výsledek a známý stav repa. Skutečný Git zde nebyl spuštěn.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-5ee4ae5eb6d0fa4f"></a>
### `Zapis-Evidenci`

**ID:** `SYMBOL-5ee4ae5eb6d0fa4f` · **Umístění:** `scripts/deploy-backend.ps1:210`

```powershell
function Zapis-Evidenci ([string]$Path, [string[]]$Hlavicka, [string]$Radek)
```

Pokusí se zapsat jeden řádek dokladu nasazení.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Path je cílová evidence, Hlavicka pole úvodních řádků a Radek aktuální doklad. Existující soubor doplní AppendAllText, nový vytvoří jediným WriteAllText s hlavičkou i řádkem, UTF-8 bez BOM a CRLF. Výjimku zachytí a provede až pět pokusů, po každém neúspěchu čeká 400×i ms včetně posledního; po úspěchu true, po pěti false. Nemá transakci, zámek, kontrolu duplicity nebo rollback částečného zápisu. Volající při false vytiskne řádek pro ruční uložení, ale samotné selhání evidence nemění konečný zdravotní verdikt. Tento helper nebyl vykonán.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-f58192e8f9589b10"></a>
### `Otisk-Z-Textu`

**ID:** `SYMBOL-f58192e8f9589b10` · **Umístění:** `scripts/deploy-backend.ps1:226`

```powershell
function Otisk-Z-Textu ([string]$Text)
```

Vytvoří krátký otisk textu pro rozlišení nasazovaného obsahu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Text převede na UTF-8, spočítá SHA-256, objekt Dispose a z hexadecimálního řetězce bez pomlček vrátí prvních osm znaků. Výsledek má 32 bitů prefixu, nejde o celý SHA-256. Volá Otisk-Stromu pro pevné řádky stromů backend a docker. Neověřuje Git, server ani identitu binárního artefaktu; samotný otisk vzniká z předaného textu. Zde zdrojový rozbor bez nového výpočtového běhu.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-f1d5486c940e2e99"></a>
### `Otisk-Stromu`

**ID:** `SYMBOL-f1d5486c940e2e99` · **Umístění:** `scripts/deploy-backend.ps1:237`

```powershell
function Otisk-Stromu ([string]$RepoRoot, [string[]]$Cesty)
```

Odvodí otisk nasazovaného HEAD z vybraných Git stromů.

**Vstupy, výsledek, účinky, chyby a návaznosti:** RepoRoot a uspořádané Cesty určují dotazy git rev-parse HEAD:cesta. Každý výsledek musí odpovídat přesně 40 malým hex znakům, jinak prázdno; výjimka také vrací prázdno. Ukládá řádky cesta+mezera+treeSHA v pořadí Cesty a jejich spojení LF předá Otisk-Z-Textu. Původní ErrorActionPreference obnoví. G4 předává backend a docker po případném pushi; nečte pracovní obsah a nic nestahuje ze serveru. Nezahrnuje jiné cesty v repu a není plnou identitou celé instalace.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-79d7653cd7cec528"></a>
### `Evidence-PosledniRadek`

**ID:** `SYMBOL-79d7653cd7cec528` · **Umístění:** `scripts/deploy-backend.ps1:271`

```powershell
function Evidence-PosledniRadek ([string]$Path, [string]$Verze)
```

Najde poslední zapsaný doklad stejné verze.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Path čte jen pokud existuje. Verze je regexově escapovaná a porovnává se jako tučná hodnota v markdownovém sloupci. Průchod Get-Content přepisuje posledni při každé shodě; vrací poslední ve fyzickém pořadí souboru, nikoli nejnovější podle parsovaného data. Bez souboru či shody prázdno. G4 z řádku získá předchozí otisk. Souborový vstup se zde nevykonal.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-ea368959c02d5a16"></a>
### `Otisk-Z-Radku`

**ID:** `SYMBOL-ea368959c02d5a16` · **Umístění:** `scripts/deploy-backend.ps1:283`

```powershell
function Otisk-Z-Radku ([string]$Radek)
```

Vytáhne krátký otisk z textu dokladu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Neprázdný Radek prohledá regexem otisk následovaným bílým znakem a osmi hex znaky; vrátí poslední zachycenou hodnotu velkými písmeny (DD-2: po G4 nese řádek starý i nový otisk), jinak prázdno. Hledá `[regex]::Matches` bez přepínače, tedy slovo `otisk` s rozlišením velikosti písmen. Neparsuje celou tabulku, datum nebo verzi a za osmým znakem nevyžaduje konec tokenu. Používá jej Rozhodni-StejneCislo, skutečný obsah serveru se tím neověřuje.

**Druh ověření:** Přesné původní tělo vybrané funkce vykonané nad syntetickým vstupem; Git je výslovný RAM provider. Žádný skutečný repozitář nebo nasazení.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-b3a790c23357c610"></a>
### `Rozhodni-StejneCislo`

**ID:** `SYMBOL-b3a790c23357c610` · **Umístění:** `scripts/deploy-backend.ps1:294`

```powershell
function Rozhodni-StejneCislo ([string]$RadekMin, [string]$OtiskTed)
```

Rozliší nové nasazení, stejný obsah, změnu a neznámý otisk.

**Vstupy, výsledek, účinky, chyby a návaznosti:** RadekMin a OtiskTed jsou synteticky porovnávatelné texty. Přes Otisk-Z-Radku získá OtiskMin. Bez řádku vrátí Stav=ticho; dva známé shodné otisky dávají shoda; dva známé odlišné zmena; zbývající případy nevime. Vrací objekt Stav/OtiskMin/OtiskTed, nic neprovádí. Volající G4 pro zmena či nevime vyžaduje StejneCislo nebo Die; Force to neobchází. Funkce sama nevaliduje formát současného otisku ani nepovoluje nasazení.

**Druh ověření:** Přesné původní tělo vybrané funkce vykonané nad syntetickým vstupem; Git je výslovný RAM provider. Žádný skutečný repozitář nebo nasazení.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-9ca1d4e2f0b8fd99"></a>
### `Invoke-DocteniNasazeni`

**ID:** `SYMBOL-9ca1d4e2f0b8fd99` · **Umístění:** `scripts/deploy-backend.ps1:605–645`

```powershell
function Invoke-DocteniNasazeni ([string]$Server, [string]$Id, [hashtable]$Puvodni)
```

Po pádu ssh během odpojeného nasazení dočte výsledek z logu na serveru.

**Vstupy, výsledek, účinky, chyby a návaznosti:** `Server` je cíl ssh, `Id` identifikátor běhu z `$deployId` a `Puvodni` dosavadní hashtable `Vystup`/`Exit` s kódem 255. Volá ji jen [vzdálené nasazení](#symbol-cc01ca5dee43820f), když ssh skončí kódem 255 a výstup už obsahuje značku `@@DEPLOYLOG@@` s tímtéž `Id`. Vypíše varování a nejvýše pětkrát zavolá `Invoke-SshSkript` se skriptem z `New-DocteniSkript` (čekání až 2700 s, `-Zive`, `Timeout` 20). Další pokus následuje jen po novém kódu 255, a to po 30 s. Výstup posledního pokusu rozebere `Read-DoctenyVysledek`. Je-li kód skriptu číselný, vypíše OK, nastaví `$script:Docteno` a vrátí `Vystup` = celý log a `Exit` = kód; nasazení pak pokračuje stejnou větví jako bez pádu a evidence dostane poznámku o dočtení. Stav `NENI` (log na serveru chybí) vrátí `Puvodni`; volající potom zastaví s hláškou, že výsledek nasazení nezná. Ve všech ostatních případech (`BEZI`, opakovaný pád, výstup bez značky) zastaví přes `Die` s pokynem nespouštět nasazení znovu, s ručním příkazem pro čtení `.log` a `.rc` a s upozorněním, že evidence se nezapsala. Kódy vzdáleného skriptu nemění. Funkce sama na serveru nic nespouští kromě čtecího skriptu.

**Druh ověření:** Ruční čtení celého těla a volajícího na HEAD `2706aad73`; funkce, ssh ani nasazení se při dokumentaci nevykonaly. Projekt tuto cestu hlídá testem [`scripts/tests/test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py`](../testy/skripty-odpojene-nasazeni-zamek-umask-a-otisk-v-evidenci.md), který se zde nespouštěl.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md).

<a id="symbol-33cf051dd70914f3"></a>
### `callback.push.message.echo_line`

**ID:** `SYMBOL-33cf051dd70914f3` · **Umístění:** `scripts/deploy-backend.ps1:385`

```powershell
{ Write-Host "     | $_" }
```

Zobrazí jeden řádek dodané zprávy commitu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** ForEach-Object čte aktuální $_ z rozdělení zprávy na LF a předá jej Write-Host s prefixem. Patří jen do větve Push s dodaným Message. Zprávu nevaliduje a nic necommituje.

**Stabilní role:** `push.message.echo_line`.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-5c3a38361ac95c1d"></a>
### `callback.push.commit.echo_output`

**ID:** `SYMBOL-5c3a38361ac95c1d` · **Umístění:** `scripts/deploy-backend.ps1:454`

```powershell
{ Say "| $_" }
```

Zobrazí řádek výstupu commitu před jeho závěrečným kódem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Předchozí řez pole vynechá poslední položku obsahující návratový kód; callback zbytek předá Say s oddělovačem. Sám nerozhoduje úspěch, o něm vypovídá HEAD a následný stav repa.

**Stabilní role:** `push.commit.echo_output`.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-48e390ff90f4d2b6"></a>
### `callback.push.postcommit.nonblank_status`

**ID:** `SYMBOL-48e390ff90f4d2b6` · **Umístění:** `scripts/deploy-backend.ps1:459`

```powershell
{ "$_".Trim() -and -not (Test-JeDokumentaceV1 "$_") }
```

Vyřadí prázdné řádky a výjimku dokumentace z následné kontroly repozitáře.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Where-Object převádí $_ na řetězec, vyžaduje neprázdný Trim a záporný Test-JeDokumentaceV1. Díky -and se druhá část pro prázdný řádek nepoužije. Zbytek dokumentace tedy sám tuto kontrolu neblokuje; klasifikace není kontrola celého obsahu indexu nebo obou konců přejmenování. Stabilní role zůstává stejná. Nové tělo je ověřené čtením zdroje, starší vykonaný RAM řez obsahoval pouze Trim.

**Stabilní role:** `push.postcommit.nonblank_status`.

**Druh ověření:** Současná změna byla přezkoumaná staticky. Dřívější dva úzké RAM řezy patří předchozímu zdroji; současný filtr, skutečný commit, push ani celá větev se zde nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-218d18403168d09c"></a>
### `callback.push.verified_head.echo_line`

**ID:** `SYMBOL-218d18403168d09c` · **Umístění:** `scripts/deploy-backend.ps1:518`

```powershell
{ Ok "Pushnuto a overeno: $_" }
```

Zobrazí řádek posledního commitu jako kladnou zprávu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Výstup git log -1 --oneline předá Ok s textem Pushnuto a overeno. Neprovádí vlastní síťovou kontrolu; spoléhá na předchozí větev porovnání místního HEAD a upstream refu.

**Stabilní role:** `push.verified_head.echo_line`.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-25668f9889baa736"></a>
### `callback.verification.migration.destination`

**ID:** `SYMBOL-25668f9889baa736` · **Umístění:** `scripts/deploy-backend.ps1:1192`

```powershell
{ $_.Groups[1].Value }
```

Vybere cílovou revizi z jednoho regexového nálezu migrace.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Z Match v $_ vrátí Groups[1].Value. Volající již vytvořil kolekci výrazem Running upgrade a hodnoty spojí čárkami pouze pro výpis. Jde o stopu v logu, nikoli rozhodující aktuální schéma databáze.

**Stabilní role:** `verification.migration.destination`.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-88114daf50cbfd7a"></a>
### `callback.verification.consents.echo_line`

**ID:** `SYMBOL-88114daf50cbfd7a` · **Umístění:** `scripts/deploy-backend.ps1:1250`

```powershell
{ Say "| $_" }
```

Zobrazí konec diagnostiky kontroly textů souhlasů.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Volá se jen při nekladném G7 a neprázdném výstupu, po omezení na posledních 12 řádků. Každý řádek předá Say. Kontrolu ani seed neprovádí, chybu jen vysvětluje.

**Stabilní role:** `verification.consents.echo_line`.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-3eb48d20c4720bc2"></a>
### `main.pc_gates`

**ID:** `SYMBOL-3eb48d20c4720bc2` · **Umístění:** `scripts/deploy-backend.ps1:313`

```powershell
main.pc_gates [top-level control-flow unit, not callable function]
```

Zkontroluje místní předpoklady a rozdělí změny před spojením.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Ověří přítomnost ssh, soubor verze, odpovídající nadpis changelogu a poslední lexikograficky seřazenou migraci 0*.py. G3 volá společné rozdělení: evidence a dokumentace jen varují, Kod bez Force/Push zastaví. Počet nalezených řádků není počet jednotlivých souborů u untracked adresářů. Kontrola neprovádí nasazení ani sama nezaručuje skutečný Alembic head všech větví.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-8389eada9811a24b"></a>
### `main.push`

**ID:** `SYMBOL-8389eada9811a24b` · **Umístění:** `scripts/deploy-backend.ps1:380`

```powershell
main.push [top-level control-flow unit, not callable function]
```

Připraví commit a push a ověří místní stav před SSH.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Volitelná větev vyžádá zprávu, pokud chybí. Nový nesledovaný soubor mimo `docs/dokumentace-v1/` nejdřív zastaví (výpis nejvýš 10 řádků, přidat jmenovitě `git add`; K7-28). Add `-u` (jen změny sledovaných souborů) má pathspec . a výjimku :!docs/dokumentace-v1, potom následuje commit bez omezení cest a kontrola HEAD/statusu. Následný callback odstraní prázdné řádky a řádky rozpoznané Test-JeDokumentaceV1; ostatní zbylé změny zastaví. Výjimka při add sama neodebere obsah dokumentace, který byl v indexu už před vstupem. Podmíněný důsledek je popsán v provozním návodu. Stav musí jít přečíst; nezměněný HEAD s nenulovým commit kódem a bez zbylých změn znamená nebylo co commitovat, úspěšný commit bez posunu HEAD je chyba. Push má jeden opakovaný pokus a porovnání s lokálně známým upstream refem. Tok může měnit Git i server; zde se nevykonal. Dřívější RAM řezy se nezapočítávají jako vykonání nynějšího filtru.

**Druh ověření:** Současná změna byla přezkoumaná staticky. Dřívější dva úzké RAM řezy patří předchozímu zdroji; současný filtr, skutečný commit, push ani celá větev se zde nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-9192837d272e331b"></a>
### `main.g4`

**ID:** `SYMBOL-9192837d272e331b` · **Umístění:** `scripts/deploy-backend.ps1:521`

```powershell
main.g4 [top-level control-flow unit, not callable function]
```

Porovná verzi a krátký otisk předchozího nasazení.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Po případném pushi vezme místní krátký HEAD, otisk stromů backend/docker a poslední řádek stejné verze. Bez předchozího řádku G4 mlčí, shodný otisk dovolí nové spuštění téhož. Změněný nebo chybějící otisk zastaví, pokud správce vědomě nedal StejneCislo; Force tuto větev neobchází. Zaznamenává příznak vědomého opakování verze pro pozdější evidenci. Tato fáze není dotazem na právě běžící kontejner.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Současný kód** (HEAD `b035f4456`): Hned po krátkém HEAD čte i plný hash (`$LocalHeadPlny`, 40 znaků); nejde-li přečíst, zastaví. Plný hash dostane server k porovnání, krátký slouží jen výpisu a evidenci (STOP A3, 28. 10. 2026). Za blokem G4 je definována funkce `Invoke-DocteniNasazeni` (K-R2Z-1), kterou volá až vzdálené nasazení.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-cc01ca5dee43820f"></a>
### `main.remote_deployment`

**ID:** `SYMBOL-cc01ca5dee43820f` · **Umístění:** `scripts/deploy-backend.ps1:648`

```powershell
main.remote_deployment [top-level control-flow unit, not callable function]
```

Sestaví a provede jediný vzdálený postup a přeloží jeho chybu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** New-VzdalenySkript dosadí pevnou serverovou cestu, službu glucobite, očekávaný commit, G5 a zálohu. SSH s připojovacím Timeout20 provede git reset indexu, checkout vybraných skriptů a git pull, G0, G5, zálohu, vendor assets, opravu práv/potvrzenek, build/up, čekání 30s a sběr označených sekcí. Značky chyby a nenulový exit se překládají na konkrétní zprávy; neznámý neúspěch ukáže poslední krok. Tato cesta skutečně mění server/repo/kontejnery, není rollback. Předčasná G5/G0 chyba znamená neprovedený nový build, nikoli nedotčený celý server: git pull a příprava testů již mohly proběhnout. Sada, skutečné šablony, SSH nebo Docker se zde nespustily.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Současný kód** (HEAD `b035f4456`): Vzdálený skript běží odpojeně od ssh (K-R2Z-1, 5. 11. 2026) s logem `~/.local/state/glucobite/nasazeni/deploy-<id>.log`. Spadne-li ssh (kód 255) až po značce `@@DEPLOYLOG@@`, `Invoke-DocteniNasazeni` se až pětkrát připojí znovu a výsledek dočte z logu; běží-li nasazení dál, zastaví s pokynem neopakovat deploy. Souběžné nasazení odmítne zámek na serveru (kód 96, R8-A2) a Ctrl+C na PC nasazení na serveru nezastaví. Server porovnává plný hash commitu. Kolem `git pull` platí `umask 022` a sledované soubory dostanou `go+r`, hned potom zase `umask 077` (RUN9-UMASK, R9-2). Každé volání `docker compose` má `--env-file ../.env` (B7/K-ENV-2).

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-cecc9d6779261da8"></a>
### `main.verification`

**ID:** `SYMBOL-cecc9d6779261da8` · **Umístění:** `scripts/deploy-backend.ps1:1187`

```powershell
main.verification [top-level control-flow unit, not callable function]
```

Vyhodnotí nasbírané logy, schéma, live, health a texty souhlasů.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Parser sekcí získá LOG/ALEMBIC/LIVE/HEALTH/SOUHLASY/SOUHLASYKOD. Nově v místě kontroly logu volá `Over-TracebackVLogu` s výsledkem společného loaderu; neznámé Traceback řádky mohou ukončit proces před místním vyhodnocením již zachyceného výsledku Alembic a zápisem místní evidence, známé jsou započtené a bez vybraných řádků je návrat tichý. Toto omezené doplnění volajícího nemění historický důkaz ostatních větví. Odlišné známé schéma má vlastní okamžitý STOP; chybějící schéma jen označí neznámý stav. Live 503 zastaví, jiná ne 200 hodnota se promítne do pozdější evidence. Health přijímá textový regex status ok, degraded není konečný úspěch. G7 kód 0=ok,1=nesoulad,jiný=nevime; neseeduje databázi. Jde o interpretaci zachyceného výstupu a konkrétních sekcí, ne o zkoušku všech endpointů, telefonu nebo alarmů.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-59af422c4db409ad"></a>
### `main.evidence_exit`

**ID:** `SYMBOL-59af422c4db409ad` · **Umístění:** `scripts/deploy-backend.ps1:1261`

```powershell
main.evidence_exit [top-level control-flow unit, not callable function]
```

Uloží doklad a ukončí provedené nasazení pravdivým výsledkem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Připraví datovaný řádek s verzí, serverovým commitem, schématem, délkou a přeskočenými kroky. Krátký otisk připojí jen při známé shodě krátkých commitů PC/serveru; Force může tuto shodu vyřadit. Stav CHYBA při live ne 200, OK pouze se známým schématem a health ok, ostatní OVERIT. G7 nesoulad či neznámý stav přidá poznámku. Po pokusu o zápis zobrazí případnou radu k samostatnému seedu souhlasů a exit 0 jen pro ověřený stav/G7ok, exit 1 pro live chybu či G7nesoulad, exit2 pro neověřené podmínky. To nenahrazuje dřívější okamžité Die větve. Nenulový konec po build/up automaticky nevrací starý backend. Další pořadí dohled/APK/widget se vypíše jako instrukce, nespouští se.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Současný kód** (HEAD `b035f4456`): Poznámky evidence nově obsahují „dočteno z logu serveru po pádu ssh (K-R2Z-1)“ a počet jmenovitě vyloučených Tracebacků; poznámka G4 už nenese slovo `otisk`, aby poslední otisk v řádku byl ten platný (DD-2).

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

## Modul `scripts/_ssh-common.ps1`

<a id="symbol-b1f962c0392085cf"></a>
### `New-VzdalenySkript`

**ID:** `SYMBOL-b1f962c0392085cf` · **Umístění:** `scripts/_ssh-common.ps1:41`

```powershell
function New-VzdalenySkript ([Parameter(Mandatory = $true)][string]$Sablona, [hashtable]$Hodnoty = @{})
```

Dosadí hodnoty do doslovné šablony vzdáleného Bash postupu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Sablona je povinný řetězec a Hodnoty hashtable. Každý klíč nahradí přesným String.Replace tvaru %%KLIC%% za řetězcovou hodnotu. Nakonec hledá zbylý marker pouze regexem %%[A-Z_]+%% a při nálezu throw; malá písmena a číslice v názvu tato pojistka nepokrývá. Prázdná dodaná hodnota je platná. Neprovádí shellové escapování ani validaci významu vložené hodnoty a nevyhodnocuje doslovné $(). Volá sestavení remote v backendu i další skripty stejné vrstvy; vlastní spuštění provádí až Invoke-SshSkript.

**Druh ověření:** Přesné původní tělo vybrané funkce vykonané nad syntetickým vstupem; Git je výslovný RAM provider. Žádný skutečný repozitář nebo nasazení.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-26ddd1b63ed67779"></a>
### `Get-NecistaPrace`

**ID:** `SYMBOL-26ddd1b63ed67779` · **Umístění:** `scripts/_ssh-common.ps1:83`

```powershell
function Get-NecistaPrace ([string]$RepoRoot)
```

Rozdělí místní změny na kód, evidenci a rozpracovanou dokumentaci.

**Vstupy, výsledek, účinky, chyby a návaznosti:** RepoRoot předá git status --porcelain se sloučeným stderr; jen při volání dočasně přepne ErrorActionPreference Continue a obnoví jej. Prázdné řádky zahodí. Regex od začátku řádku vynechá dva znaky stavu a třídí prefix docs/changelog/ do Evidence, docs/dokumentace-v1/ do Dokumentace, ostatní do Kod. Regex je bez rozlišení velikosti a povoluje úvodní uvozovku cesty. Výsledkem jsou tři pole původních řádků, ne normalizované cesty. Git exitcode nekontroluje. U přejmenování čte začátek původní cesty, ne oba konce: přesun z výjimky do backendu proto zůstane Dokumentace. Backend i dohled v úvodní G3 nad Dokumentace jen varují. Následný callback po commitu používá stejný Test-JeDokumentaceV1 pro výjimku dokumentace, ale nesestavuje celé toto rozdělení do tří polí.

**Druh ověření:** Přesné původní tělo vybrané funkce vykonané nad syntetickým vstupem; Git je výslovný RAM provider. Žádný skutečný repozitář nebo nasazení.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-664ed682174d5d9f"></a>
### `Write-ZkracenySeznam`

**ID:** `SYMBOL-664ed682174d5d9f` · **Umístění:** `scripts/_ssh-common.ps1:173`

```powershell
function Write-ZkracenySeznam ([string[]]$Radky, [int]$Limit = 15, [string]$Odsazeni = '     | ', [string]$Jednotka = 'souboru', [string]$JednotkaJedn = 'soubor')
```

Vypíše omezený počet řádků a přizná celkový rozsah.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Radky zbaví jen null pomocí vlastního callbacku; prázdný řetězec zůstává položkou. Při nule se vrací. Prvních Limit (výchozí 15) vytiskne s Odsazeni, poté při zbytku žluté shrnutí, zvlášť pro jediný soubor a pro více položek. Jednotka/JednotkaJedn dovolují vlastní podstatná jména. Nevytváří zkrácený datový seznam do pipeline a není kontrolou čistoty. Limit nemá vlastní validační rozsah; neplatnou hodnotu řeší použitý cmdlet. Nově jen zdrojový rozbor, nikoli hostitelský výpis.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-4acca09bf022d21e"></a>
### `Git-Bez-Otazek`

**ID:** `SYMBOL-4acca09bf022d21e` · **Umístění:** `scripts/_ssh-common.ps1:222`

```powershell
function Git-Bez-Otazek ([Parameter(ValueFromRemainingArguments = $true)][string[]]$Argy)
```

Spustí požadovaný Git s rourou na stdin a vrátí jeho kód vedle výstupu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Argy přijme zbývající argumenty a zavolá git s -c gc.auto=0 a -c maintenance.auto=false; prázdný řetězec na stdin mění interaktivní vstup. ErrorActionPreference Continue obnoví ve finally. Výstup procesu může téct do pipeline před následným LASTEXITCODE, proto jej volající musí předat Kod-Gitu. Podle argumentů může skutečně zapisovat add/commit/push, není to čtecí univerzální helper ani ochrana před všemi Git dotazy nebo hooky. Tato funkce nebyla spuštěná.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-d93463283225b071"></a>
### `Test-SshHotovost`

**ID:** `SYMBOL-d93463283225b071` · **Umístění:** `scripts/_ssh-common.ps1:265`

```powershell
function Test-SshHotovost ()
```

Zjistí přítomnost příkazu ssh v místním prostředí.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Get-Command ssh s potlačením chyby buď vrátí Ok=false, Text a pole Jak s návodem k instalaci klienta, nebo Ok=true a nalezený Source. Neověřuje spojení, DNS, heslo, identitu hostitele, práva ani cílový server. Volá se před místními branami. Při tvorbě dokumentace zdrojový rozbor bez spouštění SSH nebo změny volitelných součástí Windows.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-b99556b1a2c34a57"></a>
### `Invoke-SshSkript`

**ID:** `SYMBOL-b99556b1a2c34a57` · **Umístění:** `scripts/_ssh-common.ps1:286`

```powershell
function Invoke-SshSkript ([Parameter(Mandatory = $true)][string]$Server, [Parameter(Mandatory = $true)][string]$Skript, [switch]$Zive, [int]$Timeout = 15)
```

Přenese připravený text jedním SSH voláním a zachytí výstup i exitcode.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Povinné Server/Skript doplňují Zive a Timeout=15. CRLF změní na LF, UTF-8 zakóduje Base64 a sestaví ssh s BatchMode=no, ConnectTimeout, StrictHostKeyChecking=accept-new a příkazem echo/base64 -d/bash. Base64 řeší průchod textu, není šifrováním nebo escapováním libovolného vnějšího příkazu. Timeout je předaný limit připojení, nikoli pevný limit celého vzdáleného deploye; backend nastavuje 20. V Zive větvi vytvoří dočasný soubor, převede stderr/stdout na řádky, Tee uloží kopii a callback zobrazí řádky; po procesu přečte a zkusí smazat soubor. Druhá větev jen spojí výstup LF. Vrací hashtable Vystup/Exit, původní preference obnoví. Umí provést změny na serveru; zde nebyl zavolán, žádný skutečný dočasný SSH výstup nevznikl.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-914a090b0d34842c"></a>
### `Test-SshChyba`

**ID:** `SYMBOL-914a090b0d34842c` · **Umístění:** `scripts/_ssh-common.ps1:365`

```powershell
function Test-SshChyba ([string]$Vystup)
```

Převede známou textovou chybu SSH na konkrétní radu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vystup porovnává postupně s Permission denied, timeouty, Connection refused, Could not resolve hostname a změnou identity hostitele. Vrací první odpovídající pole řádků, jinak null. Při více frázích rozhoduje toto pořadí a běžné -match nerozlišuje velikost písmen. Neověřuje skutečnou příčinu a chybu neopravuje; některé doslovné rady obsahují adresu původní instance, v přenositelné příručce je nahrazuje zástupný cíl. Volající při neznámém výstupu použije poslední značku kroku nebo obecnou zprávu.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-7889cd3670efad9f"></a>
### `New-OdpojitelnySkript`

**ID:** `SYMBOL-7889cd3670efad9f` · **Umístění:** `scripts/_ssh-common.ps1:477–547`

```powershell
function New-OdpojitelnySkript ([Parameter(Mandatory = $true)][string]$Skript, [Parameter(Mandatory = $true)][string]$Id)
```

Zabalí text vzdáleného skriptu do Bash obalu, který ho na serveru spustí odpojeně od ssh.

**Vstupy, výsledek, účinky, chyby a návaznosti:** `Id` musí mít 1–64 znaků `A-Z`, `a-z`, `0-9`, `_` nebo `-`, jinak funkce vyhodí výjimku (jde do jmen souborů na serveru). Tělo převede z CRLF na LF a doplní koncový LF. Obsahuje-li samostatný řádek s oddělovačem `GB_KONEC_SKRIPTU_<Id>` (pomlčky nahrazené podtržítkem), vyhodí výjimku. Vrátí text obalu: `set -e`, `umask 077`, složka logů `${XDG_STATE_HOME:-$HOME/.local/state}/glucobite/nasazeni` (když ji nejde založit, dočasná složka a značka `@@POZOR@@`) a zámek `flock -w 15` nad `nasazeni.lock`. Nedostane-li zámek, vypíše `@@ZAMEK-NASAZENI@@` a skončí kódem 96. Bez příkazu `flock` zámek vynechá. Skript uloží doslova (heredoc v apostrofech) do `deploy-<Id>.sh`, vyprázdní `.log`, smaže starší běhy nad posledních 30 a spustí ho přes `setsid` (je-li k dispozici) a `nohup` na pozadí. Kód zapíše do `.rc` přes dočasný soubor a `mv`. Pak vypíše `@@DEPLOYLOG@@<Id>` a cestu k logu, každou sekundu posílá nově přibyté bajty logu a po vzniku `.rc` skončí jeho kódem. Tělo dosazuje až po značkách obalu, takže značky uvnitř skriptu se nenahrazují. Funkce sama nic nespouští; používá ji `deploy-backend.ps1` před `Invoke-SshSkript`.

**Druh ověření:** Ruční čtení celého těla na HEAD `2706aad73`; funkce ani vygenerovaný Bash obal se nevykonaly. Projektové testy [`test_k_r2z_1_nasazeni_log_na_serveru_2026_11_05.py`](../testy/skripty-odpojene-nasazeni-zamek-umask-a-otisk-v-evidenci.md), [`test_r8_a2_zamek_nasazeni_2026_11_06.py`](../testy/skripty-odpojene-nasazeni-zamek-umask-a-otisk-v-evidenci.md) a [`test_run9_umask_prava_po_git_pull_2026_11_09.py`](../testy/skripty-odpojene-nasazeni-zamek-umask-a-otisk-v-evidenci.md) se zde nespouštěly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md).

<a id="symbol-a9b1f88980417547"></a>
### `New-DocteniSkript`

**ID:** `SYMBOL-a9b1f88980417547` · **Umístění:** `scripts/_ssh-common.ps1:549–580`

```powershell
function New-DocteniSkript ([Parameter(Mandatory = $true)][string]$Id, [int]$CekejSekund = 2700)
```

Sestaví čtecí Bash skript pro druhé spojení po pádu ssh.

**Vstupy, výsledek, účinky, chyby a návaznosti:** `Id` kontroluje stejným vzorem jako `New-OdpojitelnySkript`, při neshodě vyhodí výjimku. `CekejSekund` (výchozí 2700 s, tedy 45 min) se převede na celé číslo. Vrácený skript nejdřív ověří, že `deploy-<Id>.log` existuje; jinak vypíše `@@DEPLOYRC@@NENI` a skončí 0. Pak po 5 s čeká na `.rc`, nejdéle zadaný počet sekund, a každých 60 s vypíše průběžnou hlášku. Potom vypíše `@@DOCTENO@@`, celý log, prázdný řádek a `@@DEPLOYRC@@` s kódem, nebo `@@DEPLOYRC@@BEZI`, když `.rc` stále chybí. Skript na serveru jen čte a čeká. Volá ho `Invoke-DocteniNasazeni`.

**Druh ověření:** Ruční čtení celého těla na HEAD `2706aad73`; funkce ani vygenerovaný skript se nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md).

<a id="symbol-903fde6ce5ce2265"></a>
### `Read-DoctenyVysledek`

**ID:** `SYMBOL-903fde6ce5ce2265` · **Umístění:** `scripts/_ssh-common.ps1:582–603`

```powershell
function Read-DoctenyVysledek ([string]$Vystup)
```

Rozebere výstup čtecího skriptu na stav, kód a text logu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Výstup převede z CRLF na LF. `Stav` je text za prvním výskytem `@@DEPLOYRC@@` (bez mezer), bez značky prázdný řetězec. Log je text mezi `@@DOCTENO@@` a posledním `@@DEPLOYRC@@`, oříznutý o krajní LF; bez `@@DOCTENO@@` zůstane prázdný. `Exit` je celé číslo jen pro stav z jedné až tří číslic, tedy pro dokončený běh včetně neúspěšného; jinak je `$null`. Hodnota `$null` tak znamená jen, že kód není známý: běh dosud trvá, log na serveru chybí, nebo výstup značku nemá. Tyto případy podle `Stav` rozliší až `Invoke-DocteniNasazeni`. Vrací hashtable `Stav`, `Exit`, `Vystup`. Nemá vedlejší účinky ani vlastní ošetření chyb. Kdyby samotný log obsahoval text `@@DEPLOYRC@@`, vzal by se stav z něj, protože se hledá první výskyt.

**Druh ověření:** Ruční čtení celého těla na HEAD `2706aad73`; funkce se nevykonala.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md).

<a id="symbol-c34571db857aa6d1"></a>
### `callback.short_list.keep_nonnull`

**ID:** `SYMBOL-c34571db857aa6d1` · **Umístění:** `scripts/_ssh-common.ps1:204`

```powershell
{ $null -ne $_ }
```

Odstraní null před počítáním zkráceného seznamu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Predikát $null -ne $_ ponechá prázdný řetězec a ostatní položky. Počet se proto týká skutečně ponechaných položek, ne počtu neprázdných lidských řádků. Používá jej Write-ZkracenySeznam.

**Stabilní role:** `short_list.keep_nonnull`.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-23e920ac2452781a"></a>
### `callback.short_list.echo_visible_line`

**ID:** `SYMBOL-23e920ac2452781a` · **Umístění:** `scripts/_ssh-common.ps1:206`

```powershell
{ Write-Host "$Odsazeni$_" }
```

Vypíše jednu z povoleného počtu položek seznamu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** ForEach-Object přijímá prvních Limit položek a používá uzavřené Odsazeni a aktuální $_ ve Write-Host. Souhrn zbývajících položek tvoří rodič až po této pipeline.

**Stabilní role:** `short_list.echo_visible_line`.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-46b409fc774750d1"></a>
### `callback.ssh.live.echo_output_line`

**ID:** `SYMBOL-46b409fc774750d1` · **Umístění:** `scripts/_ssh-common.ps1:335`

```powershell
{ Write-Host "     | $_" }
```

Ukáže jeden již zachycený řádek živého SSH výstupu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Po Out-String -Stream a Tee-Object přidá pouze prefix pro čtenáře. Uložení zajišťuje Tee a exitcode rodič, callback neparsuje chybu a nespouští další příkaz. Při tvorbě dokumentace se SSH ani tato pipeline nevykonaly.

**Stabilní role:** `ssh.live.echo_output_line`.

**Druh ověření:** Vlastní zdrojový výklad a skutečný parser; tato funkce, callback či celá řídicí část se v novém dokumentačním ověření nevykonaly.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).

<a id="symbol-dc050e2e514d0ae5"></a>
## Test-JeDokumentaceV1

`SYMBOL-dc050e2e514d0ae5` · `scripts/_ssh-common.ps1:153`

```powershell
function Test-JeDokumentaceV1 { param([string]$Radek) }
```

**Účel:** Rozpozná výjimku dokumentace V1 ve stavovém řádku Gitu.

**Vstupy:** String Radek ve formátu porcelain, nikoli samotná normalizovaná cesta.

**Výstup:** Bool z PowerShell -match.

**Postup:** Po dvou stavových znacích a whitespace připustí úvodní uvozovku a prefix docs/dokumentace-v1/.

**Účinky:** Pouze porovnání textu; žádný Git příkaz ani práce s indexem.

**Chyby a meze:** Regex je bez rozlišení velikosti, nezpracovává oba konce rename ani libovolný escapovaný název. Neprokazuje, že již připravené změny nejsou v indexu.

**Skutečné vazby:** Get-NecistaPrace a callback kontroly po commitu v deploy-backend.ps1 -Push.

**Čas a souběh:** Synchronní sdílená klasifikace pro dvě místa; sama nic neodstaginguje ani nevyloučí z commitu.
