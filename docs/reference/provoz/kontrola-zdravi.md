# Reference provozní kontroly zdraví

[Reference](../README.md) · [Provozní postup a meze](../../provoz/kontrola-zdravi.md)

36 karet: osm vlastních funkcí, sedmnáct callbacků a jedna nová logická jednotka toku health-check, společný parser Get-Sekce a devět funkcí původního testového modulu. Samostatné logické oblasti řídicího těla popisuje provozní kapitola. [Rozsah nového i dřívějšího ověření](../../vyvoj/overeni-dokumentace.md#overeni-provozni-delta-20261023) rozlišuje vykonané místní části a kontrolu zdroje. Celý síťový skript se nespouštěl.

## Modul `scripts/health-check.ps1`

Úplný zdroj má v revizi `e1cd233a8` 831 řádků a SHA-256 (po převodu konců řádků na LF) `262a8e0ff2a51d9c8f20335b4cf9734607740abc68137fb6656a663cdb1e23a9`. Commit `2de86dc6b` (19. 11. 2026) přidal parametry `Repo`, `ComposeDir`, `ZalohyDir`, `KontejnerBackend`, `KontejnerDb`, `KontejnerNginx` a `KontejnerDohled` (výchozí hodnoty serveru autora), kontrolu, že tyto hodnoty mají jen bezpečné znaky, zástupné značky `%%COMPOSE_DIR%%` a `%%ZALOHY_DIR%%` ve vzdálené šabloně a hodnotu `unreachable` pole `backend_auth`. Blok parametrů a vyhodnocení pole `backend_auth` nemají vlastní identitu; popisuje je [provozní kapitola](../../provoz/kontrola-zdravi.md). Starší významy zůstávají zachované; jejich řádková metadata se posunula podle owned operace, nikoli novou AST regenerací.

<a id="symbol-0a84cf6ef1570c65"></a>
### `Get-ShodaCommitu`

**ID:** `SYMBOL-0a84cf6ef1570c65` · **Umístění:** `scripts/health-check.ps1:143–161`

Funkce ořízne a zmenší písmena obou vstupů. Každý musí odpovídat přesně `\\A[0-9a-f]{40}\\z`. Neplatný vstup vrátí `Stav=nevime`; dva různé platné hashe také vrátí `nevime`; pouze shoda vrátí `ok`. Nemá vlastní vedlejší účinky. Shoda neprokazuje čistý pracovní strom, obraz kontejneru ani dokončený deploy.

<a id="symbol-96069ff69274a5f4"></a>
### Tok plného porovnání commitu

**ID:** `SYMBOL-96069ff69274a5f4` · **Umístění:** vzdálená šablona 436–443 a místní vyhodnocení 754–770 (revize `e1cd233a8`).

Vzdálená šablona ponechá krátký `git log --oneline -1` pro zobrazení a pod markerem `COMMITPLNY` přidá `git rev-parse HEAD`. Místní část získá stejné dvě hodnoty a plné hashe předá funkci výše. Git volání jsou čtecí.

Důležitá mez: srovnání se vyvolá jen při pravdivém krátkém serverovém i místním výpisu. Chybí-li jeden krátký výpis, řádek „shoda PC x server“ nevznikne ani tehdy, když by plné hodnoty byly dostupné. Stav `nevime` sám nezpůsobuje závěrečný exit 1.

<a id="symbol-aa33ed36bf00df2e"></a>
### `Head`

**ID:** `SYMBOL-aa33ed36bf00df2e` · **Umístění:** `scripts/health-check.ps1:102`

```powershell
function Head ($t) { Write-Host ''; Write-Host "=== $t" -ForegroundColor Cyan }
```

Vypíše vizuální nadpis jedné kontrolované oblasti.

**Vstupy, výsledek, účinky a meze:** Parametr t je text. Vypíše prázdný řádek a nadpis přes Write-Host s barvou Cyan. Nevytváří nález, neprovádí kontrolu a nemění návratový kód. Používá řídicí tělo před každou oblastí.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-b521d13ffe047a41"></a>
### `Say`

**ID:** `SYMBOL-b521d13ffe047a41` · **Umístění:** `scripts/health-check.ps1:103`

```powershell
function Say  ($t) { if (-not $Kratce -and $t) { Write-Host "     $t" } }
```

Vypíše doplňující detail, pokud není zapnutý stručný režim.

**Vstupy, výsledek, účinky a meze:** Text t se vypíše jen při pravdivém t a vypnutém Kratce. Potlačuje pouze zobrazení, nikoli sběr dat nebo vyhodnocení nálezů. Při prázdném textu neprovede nic.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-df869bf39c0b74bc"></a>
### `Vysledek`

**ID:** `SYMBOL-df869bf39c0b74bc` · **Umístění:** `scripts/health-check.ps1:105`

```powershell
function Vysledek {
```

Uloží výsledek oblasti a vytiskne odpovídající označení.

**Vstupy, výsledek, účinky a meze:** Oblast/Stav/Text jsou string parametry. Do script:Nalezy přidá PSCustomObject a vypíše OK, problém, WARN nebo výchozí otazníky. Stav nevaliduje; neznámý řetězec zůstane uložený a pozdější souhrn čtyř známých stavů jej nemusí zahrnout. Sama neukončuje proces.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-0ea4cccb9119182d"></a>
### `Get-StavGithub`

**ID:** `SYMBOL-0ea4cccb9119182d` · **Umístění:** `scripts/health-check.ps1:118`

```powershell
function Get-StavGithub {
```

Vyhodnotí omezený výstup kontroly přístupu serveru ke GitHubu.

**Vstupy, výsledek, účinky a meze:** Sekce obsahuje řádky RC a HASH. Odstraní CR, po řádcích hledá číselný RC a právě osm hexadecimálních znaků. PowerShell match je zde bez ohledu na velikost písmen. Poslední platná hodnota každého pole vítězí; neplatný pozdější řádek předchozí hodnotu nemaže. RC=0 a hash vrátí ok, jinak varovani s rozlišením 124 timeout, jiného kódu či absence. Příliš velké RC může selhat při int bez catch. Funkce nevolá Git ani síť a neověřuje souvislost obou polí s jedním skutečným procesem.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-7c19f74a198ecfd0"></a>
### `Get-JmenoviteVyjimky`

**ID:** `SYMBOL-7c19f74a198ecfd0` · **Umístění:** `scripts/_ssh-common.ps1:399–461` (HEAD `b035f4456`; společná funkce pro `health-check.ps1` i `deploy-backend.ps1`, do `_ssh-common.ps1` přesunutá commitem `fce226d2f`)

```powershell
function Get-JmenoviteVyjimky {
```

Načte a zkontroluje místní seznam známých logových zpráv pro řádkový filtr.

**Vstupy, výsledek, účinky a meze:** Čte cestu Cesta a JSON rules. Chybějící soubor, chyba čtení/JSON, chybějící rules nebo neplatné pravidlo vrátí prázdné Pravidla a Chyba. Každé id musí odpovídat písmenům/číslicím/podtržítku; PowerShell kontrola i hashtable jsou bez ohledu na velikost písmen. Duplicitní id se odmítne. Každé pravidlo nese i Logger, tedy přesné jméno loggeru. Prázdný logger nebo logger s mezerou, apostrofem či uvozovkou odmítne celý seznam. Prefix má alespoň deset znaků, bez apostrofu, LF, CR a ne-ASCII. Celý seznam se publikuje až po průchodu; vadné pozdější pravidlo zahodí i dřívější validní. Prázdné pole rules je platné. Porovnává prefix řádku odlišně než backendový logger filtr; nečte skutečné logy.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-d8abd30984b95b30"></a>
### `Get-JmenoviteVyjimky.callback::Where-Object#1`

**ID:** `SYMBOL-d8abd30984b95b30` · **Umístění:** `scripts/_ssh-common.ps1:452` (HEAD `b035f4456`)

```powershell
{ [int]$_ -gt 127 }
```

Najde ne-ASCII znaky v jednom prefixu výjimky.

**Vstupy, výsledek, účinky a meze:** Převádí každý znak na int a propustí hodnoty nad 127. Nenulový počet vede k odmítnutí celého seznamu; cílem je předvídatelné předání do vzdáleného shellu.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-ad43d15593930c4a"></a>
### `module.callback::ForEach-Object#1`

**ID:** `SYMBOL-ad43d15593930c4a` · **Umístění:** `scripts/health-check.ps1:292`

```powershell
{ " -e '$($_.Vzor)'" }
```

Připraví jeden bezpečně omezený argument řádkového vyloučení.

**Vstupy, výsledek, účinky a meze:** Z již validovaného Vzor vytvoří text -e v jednoduchých uvozovkách pro grep -vF. Samotný callback nic nevykonává. Bez předchozí validace by apostrof nebo nový řádek porušil předpoklad této konstrukce.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-5719d8009bf3efab"></a>
### `module.callback::ForEach-Object#2`

**ID:** `SYMBOL-5719d8009bf3efab` · **Umístění:** `scripts/health-check.ps1:293`

```powershell
{
        # Skladane z kusu, aby PowerShell nic neinterpoloval: `$(...)` je tu
        # bashovy podvyraz a musi na server dojit doslova (past z 8. 9. 2026).
        'echo "' + $_.Id + '|$(cd ' + $SRV_REPO + '/' + $COMPOSE_DIR + ' 2>/dev/null && docker compose --env-file ../.env logs --since 24h --tail 2000 glucobite 2>/dev/null | grep -iE ' + "'traceback|critical' | grep -cF -e '" + $_.Vzor + "')" + '"'
    }
```

Vytvoří vzdálený text pro samostatné spočítání jedné známé zprávy.

**Vstupy, výsledek, účinky a meze:** Složí echo id|pocet s příkazem `docker compose --env-file ../.env logs` nad logy 24 h a posledních 2000 řádků (B7/K-ENV-2). Podvýraz zůstává doslova pro vzdálený bash. Vstupy Id/Vzor jsou z validovaného seznamu; SRV_REPO a COMPOSE_DIR jsou od commitu `2de86dc6b` (19. 11. 2026) z parametrů Repo a ComposeDir, které skript předem omezí na bezpečné znaky (dřív konstanta a pevná složka docker). Zde jde jen o sestavení textu, nikoli spuštění.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-c8ca5c06e04cdfed"></a>
### `module.callback::ForEach-Object#3`

**ID:** `SYMBOL-c8ca5c06e04cdfed` · **Umístění:** `scripts/health-check.ps1:305`

```powershell
{ Write-Host "    $_" }
```

Vypíše jednotlivý pokyn při neúspěšné přípravě SSH.

**Vstupy, výsledek, účinky a meze:** Položky sshOk.Jak se odsazeně tisknou před exit 1. Nepokouší se problém automaticky opravit.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-ed3842ae1dd2baf1"></a>
### `module.callback::ForEach-Object#4`

**ID:** `SYMBOL-ed3842ae1dd2baf1` · **Umístění:** `scripts/health-check.ps1:478`

```powershell
{ Write-Host "    $_" -ForegroundColor Yellow }
```

Vypíše rozpoznaný pokyn k chybě SSH žlutě.

**Vstupy, výsledek, účinky a meze:** Položky Test-SshChyba se tisknou v chybové větvi. Pokud helper žádný pokyn nevrátí, řídicí tělo použije jiný zkrácený výpis. Callback sám nečte tajemství ani nespouští SSH.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-71a4af1610adde65"></a>
### `module.callback::Where-Object#1`

**ID:** `SYMBOL-71a4af1610adde65` · **Umístění:** `scripts/health-check.ps1:520`

```powershell
{ $_ -like "$jmeno|*" }
```

Vybere řádek jednoho očekávaného kontejneru.

**Vstupy, výsledek, účinky a meze:** Filtruje vzorem jmeno|* na začátku řetězce; následující Select-Object bere první shodu. Oddělovač zabrání záměně glucobite za pouhý prefix dalších názvů. Porovnání je PowerShellem bez ohledu na velikost písmen.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-e2722db83b08293a"></a>
### `module.callback::ForEach-Object#5`

**ID:** `SYMBOL-e2722db83b08293a` · **Umístění:** `scripts/health-check.ps1:653`

```powershell
{ $_.Trim() }
```

Ořízne mezery řádků značky úplné záložní sady.

**Vstupy, výsledek, účinky a meze:** Každý řádek sekce SADA převádí Trim. První neprázdný řádek má být jméno značky, další názvy součástí. Callback neověřuje soubory ani jejich obsah.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-85e5e797eabdb8d4"></a>
### `module.callback::Where-Object#2`

**ID:** `SYMBOL-85e5e797eabdb8d4` · **Umístění:** `scripts/health-check.ps1:653`

```powershell
{ $_ }
```

Vyřadí prázdné řádky popisu záložní sady.

**Vstupy, výsledek, účinky a meze:** Pravdivost aktuálního řetězce po Trim; nepřidává žádné chybějící položky a nezaručuje úplnost výčtu.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-0853c3db9f94b3c8"></a>
### `module.callback::Where-Object#3`

**ID:** `SYMBOL-0853c3db9f94b3c8` · **Umístění:** `scripts/health-check.ps1:673`

```powershell
{ $_ -match '^erasure_ledger_' }
```

Vyhledá název deníku odvolání v deklarovaném seznamu sady.

**Vstupy, výsledek, účinky a meze:** Regex začátku erasure_ledger_ nad řádky značky. Počet shod určí vSade. Neotevírá archiv ani neporovnává jeho hash; důkaz je pouze přítomnost názvu.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-f7d5a1a0270d0b00"></a>
### `module.callback::Where-Object#4`

**ID:** `SYMBOL-f7d5a1a0270d0b00` · **Umístění:** `scripts/health-check.ps1:691`

```powershell
{ $_ -notmatch '^\s*\{' }
```

V chybové diagnostice souhlasů potlačí řádky začínající složenou závorkou.

**Vstupy, výsledek, účinky a meze:** Negativní regex ^\s*\{. Následuje posledních deset řádků. Není to JSON parser ani univerzální odstranění citlivých údajů; ostatní text se může vypsat přes Say.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-1de9de9472ee7c9e"></a>
### `module.callback::ForEach-Object#6`

**ID:** `SYMBOL-1de9de9472ee7c9e` · **Umístění:** `scripts/health-check.ps1:691`

```powershell
{ Say $_ }
```

Předá vybraný řádek chybové diagnostiky souhlasů detailnímu výpisu.

**Vstupy, výsledek, účinky a meze:** Volá Say nad současnou položkou. Při Kratce nic nevypíše; nezmění nález ani návratový kód původní kontroly.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-4b6b17be28749b68"></a>
### `module.callback::Where-Object#5`

**ID:** `SYMBOL-4b6b17be28749b68` · **Umístění:** `scripts/health-check.ps1:798`

```powershell
{ $_.Stav -eq 'problem' }
```

Vybere problémové nálezy pro souhrn a neúspěšný konec.

**Vstupy, výsledek, účinky a meze:** Stav přesně problem podle PowerShell porovnání bez rozlišení velikosti písmen. Pouze tento seznam v závěru vyvolá exit 1; varování a neznámo se sem nepřidávají.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-7b32c3b0e739da07"></a>
### `module.callback::Where-Object#6`

**ID:** `SYMBOL-7b32c3b0e739da07` · **Umístění:** `scripts/health-check.ps1:799`

```powershell
{ $_.Stav -eq 'nevime' }
```

Vybere nálezy nevime pro samostatný souhrn.

**Vstupy, výsledek, účinky a meze:** Filtr Stav=nevime. Tyto řádky se vypíšou odděleně, ale samy nezvýší exit kód na 1.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-ece06b9ebe6b3dc3"></a>
### `module.callback::Where-Object#7`

**ID:** `SYMBOL-ece06b9ebe6b3dc3` · **Umístění:** `scripts/health-check.ps1:800`

```powershell
{ $_.Stav -eq 'ok' }
```

Vybere nálezy ok pro počet úspěšných řádků.

**Vstupy, výsledek, účinky a meze:** Filtr Stav=ok, bez dalšího posouzení podkladů. Počet nemění neznámé nebo chybějící části na ověřené.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-0d509f81dbd62c43"></a>
### `module.callback::Where-Object#8`

**ID:** `SYMBOL-0d509f81dbd62c43` · **Umístění:** `scripts/health-check.ps1:801`

```powershell
{ $_.Stav -eq 'varovani' }
```

Vybere varování pro samostatný souhrn.

**Vstupy, výsledek, účinky a meze:** Filtr Stav=varovani. Dnes sem patří zejména kontrola GitHubu. Varování se vypisují, ale závěrečný exit kód nemění.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).


<a id="symbol-92a3ddbe85145ff2"></a>
### `Get-StavNocniSady`

**ID:** `SYMBOL-92a3ddbe85145ff2` · **Umístění:** `scripts/health-check.ps1:210`

```powershell
function Get-StavNocniSady {
```

Vyhodnotí dostupnost a výsledek poslední celé noční backendové sady podle vymezeného textu potvrzenky.

**Vstupy, výsledek, účinky a meze:** Vstup Sekce je řetězec ze značky NOCNISADA: celé stáří v hodinách, svislítko a začátek obsahu. Odstraní CR a vezme první řádek obsahující svislítko. Chybějící řádek, NENI, nečíselné či záporné stáří a nerozpoznané zelena vracejí hashtable Stav=nevime a Text. Číselné stáří převádí na int bez catch. Rozpoznané zelena:false má přednost před true a je problem při libovolném stáří. True při h<=26 je ok, nad 26 varovani. Text může obsahovat prvních nejvýše 8 znaků commit a počty padlo/chyb/proslo. Používá regulární výrazy bez ohledu na velikost písmen, ne JSON parser; i neúplný text obsahující hledaný prefix může projít. Nemá I/O, nespouští testy ani cron. Volá místní část 6c a výsledek předá Vysledek.

**Souvislosti:** [Potvrzenky a jejich interpretace](../../provoz/kontrola-zdravi.md#nocni-sada-a-hlidani-certifikatu), [význam čtyř stavů](../../provoz/kontrola-zdravi.md#jak-cist-stav-a-navratovy-kod).


<a id="symbol-f2c2153f38dc6d77"></a>
### `Get-StavHlidaniCert`

**ID:** `SYMBOL-f2c2153f38dc6d77` · **Umístění:** `scripts/health-check.ps1:253`

```powershell
function Get-StavHlidaniCert {
```

Rozhodne, zda má přehled dostatečně čerstvou potvrzenku měření certifikátu.

**Vstupy, výsledek, účinky a meze:** Sekce má podobu stáří v celých hodinách a svislítka. Vybírá první takový řádek po odstranění CR; obsah za svislítkem nečte. Vrací hashtable Stav, Text a Hlida. Chybějící/neplatná/NENI či starší než 30h => nevime a Hlida=false; číslo0až30 včetně => ok a Hlida=true. Převod nepřiměřeně velkého čísla na int může vyhodit výjimku. Hlida je závěr podle stáří mtime potvrzenky, nikoli ověření doručeného alarmu, běžícího cronu, platnosti jejího JSON nebo certifikátu. Volá oddíl 7; samostatné přímé datum notAfter se vyhodnocuje dále a může vrátit problem i při Hlida=true.

**Souvislosti:** [Potvrzenky a jejich interpretace](../../provoz/kontrola-zdravi.md#nocni-sada-a-hlidani-certifikatu), [význam čtyř stavů](../../provoz/kontrola-zdravi.md#jak-cist-stav-a-navratovy-kod).


<a id="symbol-e62634416e9149b3"></a>
### `Get-StavNocniSady.callback::Where-Object#1`

**ID:** `SYMBOL-e62634416e9149b3` · **Umístění:** `scripts/health-check.ps1:223`

```powershell
{ $_ -match '\|' }
```

Vybere kandidátní řádky pro parser potvrzenky nočních testů.

**Vstupy, výsledek, účinky a meze:** Přijímá jednotlivý textový řádek po rozdělení Sekce a vrací boolean, zda obsahuje znak svislítka. Následný Select-Object -First1 vezme první shodu; callback neověřuje stáří ani JSON a pozdější platnější řádek nemůže opravit dřívější shodu. Stabilní událost HEALTH-NIGHTLY-RECEIPT-LINE je výběr vstupního řádku; volá pipeline uvnitř Get-StavNocniSady, bez zápisu či sítě.

**Souvislosti:** [Potvrzenky a jejich interpretace](../../provoz/kontrola-zdravi.md#nocni-sada-a-hlidani-certifikatu), [význam čtyř stavů](../../provoz/kontrola-zdravi.md#jak-cist-stav-a-navratovy-kod).


<a id="symbol-f82c08de83d17648"></a>
### `Get-StavHlidaniCert.callback::Where-Object#1`

**ID:** `SYMBOL-f82c08de83d17648` · **Umístění:** `scripts/health-check.ps1:263`

```powershell
{ $_ -match '\|' }
```

Vybere kandidátní řádky pro parser stáří hlídání certifikátu.

**Vstupy, výsledek, účinky a meze:** Z každého vstupního řádku vrací boolean přítomnosti svislítka; první shodu ponechá Select-Object -First1. Nejde o validaci obsahu potvrzenky nebo měření certifikátu. Stabilní událost HEALTH-CERT-RECEIPT-LINE je výběr vstupního řádku pro Get-StavHlidaniCert. Nevytváří nález ani síťový požadavek.

**Souvislosti:** [Potvrzenky a jejich interpretace](../../provoz/kontrola-zdravi.md#nocni-sada-a-hlidani-certifikatu), [význam čtyř stavů](../../provoz/kontrola-zdravi.md#jak-cist-stav-a-navratovy-kod).

## Modul `scripts/_ssh-common.ps1`

<a id="symbol-fd4919932d477a42"></a>
### `Get-Sekce`

**ID:** `SYMBOL-fd4919932d477a42` · **Umístění:** `scripts/_ssh-common.ps1:350`

```powershell
function Get-Sekce ([string]$Vystup, [string]$Klic)
```

Vybere jednu označenou část společného výstupu vzdáleného skriptu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vystup a Klic hledá přes regex @@KLIC@@, nepovinný konec řádku a nejkratší obsah po další marker @@[A-Z0-9_]+@@ nebo konec. Singleline dovoluje více řádků; výsledek ořízne, při nenalezení null. Klic není regexově escapovaný, běžní volající však používají vlastní pevné názvy. Nevyhodnocuje zdraví služby a nerozpoznává JSON. Vlastní jej společná SSH vrstva a používají backend, dohled a health-check. Původní významová karta a starší RAM test zůstávají v referenci kontroly zdraví; současné tokeny jsou stejné, nový běh se neopakoval.

**Druh ověření:** Současný původní kód je shodný se starším doloženým úsekem podle uloženého porovnání. Starší izolovaný běh zachovává původní rozsah; nový běh se neopakoval.

**Souvislosti:** [Postup a role nasazení](../../provoz/nasazeni-backendu.md) · [Celý modul a další funkce](deploy-ssh.md) · [Přesná evidence](../../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023).


## Modul `scripts/tests/test_u9_f1_health_github_2026_10_16.py`

<a id="symbol-608aa4bf316b04cc"></a>
### `_kod`

**ID:** `SYMBOL-608aa4bf316b04cc` · **Umístění:** `scripts/tests/test_u9_f1_health_github_2026_10_16.py:39`

```python
_kod() -> str
```

Načte původní health-check jako text pro testy.

**Vstupy, výsledek, účinky a meze:** Bez parametrů čte _HC odvozenou z umístění testového souboru, UTF-8. Nevytváří proces; FileNotFoundError a další chyby čtení propouští.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-88de23b24f61cf22"></a>
### `_vzdaleny_skript`

**ID:** `SYMBOL-88de23b24f61cf22` · **Umístění:** `scripts/tests/test_u9_f1_health_github_2026_10_16.py:43`

```python
_vzdaleny_skript() -> str
```

Vyřízne zdroj vzdálené šablony podle doslovných značek here-stringu.

**Vstupy, výsledek, účinky a meze:** Používá index začátku $sablona a prvního odpovídajícího konce. Chybějící značka vyvolá ValueError. Výřez zahrnuje úvodní deklaraci, nikoli spuštění shellu.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-7a5bd6dc70f12960"></a>
### `_sekce_github`

**ID:** `SYMBOL-7a5bd6dc70f12960` · **Umístění:** `scripts/tests/test_u9_f1_health_github_2026_10_16.py:50`

```python
_sekce_github() -> str
```

Vybere konec vzdálené šablony začínající značkou GITHUB.

**Vstupy, výsledek, účinky a meze:** Nejprve assert existence echo značky, potom substring až do konce šablony. Proto následné zakázané slovo po této sekci může ovlivnit test i mimo samotný příkaz.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-44838bd9b6b76990"></a>
### `_funkce`

**ID:** `SYMBOL-44838bd9b6b76990` · **Umístění:** `scripts/tests/test_u9_f1_health_github_2026_10_16.py:56`

```python
_funkce(jmeno: str) -> str
```

Vyřízne tělo pojmenované funkce z původního PowerShellu.

**Vstupy, výsledek, účinky a meze:** Regex od function jmeno do prvního řádku zavírací závorky s multiline/dotall. Vyžaduje shodu assertem. Není to obecný parser vnořených funkcí; současná forma Get-StavGithub tomuto vzoru odpovídá.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-f27268321ea25baa"></a>
### `test_vzdaleny_prikaz_jen_cte_a_nic_neprozradi_2026_10_16`

**ID:** `SYMBOL-f27268321ea25baa` · **Umístění:** `scripts/tests/test_u9_f1_health_github_2026_10_16.py:63`

```python
test_vzdaleny_prikaz_jen_cte_a_nic_neprozradi_2026_10_16()
```

Staticky hlídá omezený vzdálený Git příkaz a podobu výstupu.

**Vstupy, výsledek, účinky a meze:** Požaduje přesný ls-remote origin refs/heads/main, vypnutý prompt, timeout 20, stdin z /dev/null, potlačený stderr a cut -c1-8. Odmítá slova get-url, remote -v, .ssh, fetch a pull ve výřezu. Test není skutečný síťový průchod ani všeobecný důkaz nevynesení tajemství; původní asserty vykonány.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-973a3e634ec329c6"></a>
### `test_vyhodnoceni_je_warn_ne_problem_2026_10_16`

**ID:** `SYMBOL-973a3e634ec329c6` · **Umístění:** `scripts/tests/test_u9_f1_health_github_2026_10_16.py:73`

```python
test_vyhodnoceni_je_warn_ne_problem_2026_10_16()
```

Kontroluje, že zdroj klasifikuje GitHub jako varování a zachovává exit pravidlo.

**Vstupy, výsledek, účinky a meze:** Textové asserty nad Get-StavGithub a celým skriptem hledají varovani, absenci problem uvnitř funkce, zapojení do Vysledek, exit 1 jen pro problem a odkazy na diagnózu/runbook. Nevykonává závěrečný procesní exit; původní test vykonán.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-edc0c9b3f7767f0c"></a>
### `test_ps1_je_ascii_2026_10_16`

**ID:** `SYMBOL-edc0c9b3f7767f0c` · **Umístění:** `scripts/tests/test_u9_f1_health_github_2026_10_16.py:84`

```python
test_ps1_je_ascii_2026_10_16()
```

Hlídá čistě ASCII obsah provozního PowerShell souboru.

**Vstupy, výsledek, účinky a meze:** Všechny znaky _kod převede ord a požaduje absenci hodnot nad 127. Při chybě ukáže prvních pět pozic. Neověřuje skutečné kódování výstupu SSH; původní test vykonán.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-baa631910b68c3c6"></a>
### `_powershell`

**ID:** `SYMBOL-baa631910b68c3c6` · **Umístění:** `scripts/tests/test_u9_f1_health_github_2026_10_16.py:89`

```python
_powershell() -> str | None
```

Vyhledá dostupný PowerShell pro parametrizovanou zkoušku.

**Vstupy, výsledek, účinky a meze:** Přes shutil.which dává přednost powershell před pwsh, jinak None. Používá jej skipif i samotné spuštění. Samotná nalezená cesta nedokazuje úspěšný běh.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).

<a id="symbol-aadc399cd08ec755"></a>
### `test_get_stav_github_ok_a_warn_2026_10_16`

**ID:** `SYMBOL-aadc399cd08ec755` · **Umístění:** `scripts/tests/test_u9_f1_health_github_2026_10_16.py:106`

```python
test_get_stav_github_ok_a_warn_2026_10_16(sekce, stav, kus, tmp_path)
```

Vykoná vyříznutý původní parser GitHubu v PowerShellu.

**Vstupy, výsledek, účinky a meze:** Parametry sekce/stav/kus a tmp_path: zapíše ASCII vstup a pomocný skript, spustí PowerShell bez profilu/interakce s timeout 60, z posledního stdout řádku čte JSON a porovná stav/text. Šest případů zahrnuje LF/CRLF úspěch, timeout 124, chybu 128, chybějící hash a sekci. Bez dostupného shellu by pytest případ přeskočil; při tomto ověření všech šest skutečně proběhlo. Test zapisuje fixtures, takže byl tmp_path výslovně umístěn do dokumentace.

**Souvislosti:** [Příprava, interpretace oblastí, meze a návratové kódy](../../provoz/kontrola-zdravi.md); [logy a výjimky](../../provoz/logy-a-sber-chyb.md), [verze dohledu](../../technika/dohled-verze.md).


