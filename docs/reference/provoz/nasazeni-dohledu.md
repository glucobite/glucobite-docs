# Nasazovací obal dohledového centra

[Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md)

Admin-dashboard/deploy-dashboard.ps1 má na HEAD `069fd592f` dvanáct vlastních funkcí. Všech dvanáct má níže vlastní kartu: šest obecných pomocníků (Say, Head, Ok, Warn, Die, Zapis-Evidenci) a od 13. 11. 2026 i šest pomocníků brány stejného čísla a otisku (Otisk-Z-Textu, Otisk-Stromu, Evidence-PosledniRadek, Otisk-Z-Radku, Poznamka-Otisk, Rozhodni-StejneCislo), jejichž zapojení popisují také karty řídicích částí. Skript nemá anonymní ScriptBlockExpressionAst callback a má čtyři individuálně popsané řídicí části. Funkce jsou vlastní místní kopie, společné připojení a parser sekcí se načítají z _ssh-common. Nepoužívá backendový Compose deploy. Skutečný PowerShell parser pokryl přesné staré i nové texty; šest funkcí má shodné tokeny, v řídicím těle přibylo oznámení dokumentace. Ani původní funkce nebo celé nasazení se zde nevykonaly.

<a id="symbol-82a6d9602e1c5941"></a>
### `Say`

**ID:** `SYMBOL-82a6d9602e1c5941` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:63`

```powershell
function Say ($t)
```

Vypíše informační řádek nasazení dohledu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Parametr t předá Write-Host s odsazením. Používají jej příprava jediného SSH postupu, interpretace ready/sítě a závěrečné pokyny. Nevrací datový výsledek a neprokazuje úspěch operace. Jde o vlastní kopii helperu dohledu, nikoli volání stejnojmenné funkce v backendovém skriptu.

**Druh ověření:** Skutečný PowerShell AST a zdrojový výklad bez vykonání funkce, SSH, vzdálené šablony nebo provozní operace. [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-7c37fef13bd32dba"></a>
### `Head`

**ID:** `SYMBOL-7c37fef13bd32dba` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:64`

```powershell
function Head ($t)
```

Oddělí etapu nasazení dohledu viditelným nadpisem.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Nejprve prázdný řádek a potom azurové === t. Řídicí tělo jej volá před místními branami, serverem, ověřením a evidencí. Nemění stav serveru a neposkytuje výsledek brány.

**Druh ověření:** Skutečný PowerShell AST a zdrojový výklad bez vykonání funkce, SSH, vzdálené šablony nebo provozní operace. [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-8463056144831b1a"></a>
### `Ok`

**ID:** `SYMBOL-8463056144831b1a` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:65`

```powershell
function Ok ($t)
```

Označí kladnou zprávu, jejíž podmínku vyhodnotil volající.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Parametr t vypíše s prefixem OK zelenou barvou. Tato funkce sama nekontroluje verzi, připravenost nebo doručení upozornění. Například ready a armed jsou různé předchozí podmínky a jeden jejich kladný řádek není důkaz celé cesty.

**Druh ověření:** Skutečný PowerShell AST a zdrojový výklad bez vykonání funkce, SSH, vzdálené šablony nebo provozní operace. [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-ea88a43d06ef25db"></a>
### `Warn`

**ID:** `SYMBOL-ea88a43d06ef25db` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:66`

```powershell
function Warn ($t)
```

Vypíše upozornění nasazení dohledu bez vlastního zastavení.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Přidá !! a barvu Yellow, nevrací návratový kód. Řídicí tělo tak oznamuje mimo jiné dokumentaci, vypnutý či chybně nastavený alerting, síť a neúspěšný zápis dokladu. Některá tato varování dovolí závěrečné HOTOVO, proto je nelze vyvozovat jen z finální zelené zprávy.

**Druh ověření:** Skutečný PowerShell AST a zdrojový výklad bez vykonání funkce, SSH, vzdálené šablony nebo provozní operace. [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-d3d58338cc0d1ed8"></a>
### `Die`

**ID:** `SYMBOL-d3d58338cc0d1ed8` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:68`

```powershell
function Die ([string]$Text, [string[]]$Jak)
```

Vypíše důvod a ukončí nasazovací skript dohledu kódem 1.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Parametry Text/Jak tvoří červené STOP a případné řádky nápravy. Volá místní brána, nenulový vzdálený výsledek nebo nečitelný ready status. Exit nevrací už provedený pull/redeploy do předchozího stavu. Funkce ani skutečný deploy se zde nevykonaly.

**Druh ověření:** Skutečný PowerShell AST a zdrojový výklad bez vykonání funkce, SSH, vzdálené šablony nebo provozní operace. [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-46441542e78c76d8"></a>
### `Zapis-Evidenci`

**ID:** `SYMBOL-46441542e78c76d8` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:77`

```powershell
function Zapis-Evidenci ([string]$Path, [string[]]$Hlavicka, [string]$Radek)
```

Pokusí se uložit řádek dokladu nasazení dohledu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Path/Hlavicka/Radek tvoří existující doplnění nebo nové záhlaví s prvním řádkem, UTF-8 bez BOM a CRLF. Až pět pokusů zachytí výjimky, po neúspěchu čeká 400×i ms, pak vrací false; úspěch true. Nevytváří transakci ani kontrolu duplicity. Volající při false pouze vytiskne řádek pro ruční uchování a pokračuje k HOTOVO. Je to vlastní kopie, není zde vykonaná a nevznikl skutečný serverový doklad.

**Druh ověření:** Skutečný PowerShell AST a zdrojový výklad bez vykonání funkce, SSH, vzdálené šablony nebo provozní operace. [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-098ba097d2120551"></a>
### `Otisk-Z-Textu`

**ID:** `SYMBOL-098ba097d2120551` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:104`

```powershell
function Otisk-Z-Textu ([string]$Text)
```

Zkrátí SHA-256 textu na osm hexadecimálních znaků otisku.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Text převede na bajty UTF-8, spočítá SHA-256 přes `SHA256Managed`, objekt uvolní a z hexadecimálního zápisu bez pomlček vrátí prvních osm znaků (velkými písmeny, jak je vrací `BitConverter`). Výsledek je 32bitová předpona, ne celý otisk; podle komentáře má stejný tvar jako otisky backendu, APK a widgetu. Volá ji jen [`Otisk-Stromu`](#symbol-c127cf40529a2853). Neověřuje Git, server ani obsah obrazu; otisk vzniká jen z předaného textu.

**Druh ověření:** Ruční čtení zdroje na HEAD bez PowerShell parseru a bez vykonání funkce, SSH nebo nasazení (identita doplněna 13. 11. 2026). [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md).

<a id="symbol-c127cf40529a2853"></a>
### `Otisk-Stromu`

**ID:** `SYMBOL-c127cf40529a2853` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:114`

```powershell
function Otisk-Stromu ([string]$RepoRoot, [string[]]$Cesty)
```

Spočítá otisk obsahu dohledu z git hashů zadaných cest v HEAD.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Pro každou cestu z `Cesty` v daném pořadí zavolá `git -C RepoRoot rev-parse HEAD:<cesta>`. Výsledek, který není přesně 40 hexadecimálních znaků (`-notmatch` nerozlišuje velikost písmen), vrátí prázdný řetězec („nevíme“); prázdno vrátí i výjimka. Platné hodnoty skládá do řádků „cesta hash“, spojí je znakem LF a předá [`Otisk-Z-Textu`](#symbol-098ba097d2120551). Po dobu dotazů nastaví `ErrorActionPreference` na `Continue` a v `finally` vrátí původní hodnotu. Řídicí část místních bran ji volá s `$OtiskCesty` (`admin-dashboard/app`, `Dockerfile`, `requirements-runtime.lock`, `deploy`). Otisk popisuje commitnutý strom HEAD, ne pracovní kopii: necommitnutá změna se do něj nepromítne. Nic nestahuje ze serveru a není plnou identitou celé instalace.

**Druh ověření:** Ruční čtení zdroje na HEAD bez PowerShell parseru a bez vykonání funkce, SSH nebo nasazení (identita doplněna 13. 11. 2026). [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md).

<a id="symbol-2cf75407366d66c6"></a>
### `Evidence-PosledniRadek`

**ID:** `SYMBOL-2cf75407366d66c6` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:132`

```powershell
function Evidence-PosledniRadek ([string]$Path, [string]$Verze)
```

Najde v evidenci nasazení dohledu poslední řádek dané verze.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Neexistující `Path` vrátí prázdný řetězec. Jinak číslo verze escapuje pro regulární výraz, projde všechny řádky souboru a zapamatuje si poslední, který obsahuje buňku tabulky `| **<verze>** |` (mezery kolem jsou volitelné). Vrátí ten řádek, případně prázdno. Řídicí část místních bran ji volá s cestou k EVIDENCE-NASAZENI-DOHLED.md a verzí `DASHBOARD_VERSION`; prázdný výsledek znamená, že verze na serveru ještě neběžela. Ostatní sloupce ani datum nečte a soubor nemění.

**Druh ověření:** Ruční čtení zdroje na HEAD bez PowerShell parseru a bez vykonání funkce, SSH nebo nasazení (identita doplněna 13. 11. 2026). [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md).

<a id="symbol-44723c4b398684e1"></a>
### `Otisk-Z-Radku`

**ID:** `SYMBOL-44723c4b398684e1` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:144`

```powershell
function Otisk-Z-Radku ([string]$Radek)
```

Vytáhne z řádku evidence poslední zapsaný otisk.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Prázdný `Radek` vrátí prázdno. Jinak hledá `[regex]::Matches` vzor slova `otisk`, bílého znaku a osmi hexadecimálních znaků a vrátí hodnotu posledního výskytu velkými písmeny; bez výskytu vrátí prázdno (také u zápisu `otisk ?`). Poslední výskyt je podle komentáře DD-2 nutný proto, že starší řádky po `-StejneCislo` nesou starý i nový otisk. Slovo `otisk` se hledá s rozlišením velikosti písmen. Používá ji [`Rozhodni-StejneCislo`](#symbol-3511e0ec4f7815a4); projektový test [`scripts/tests/test_dd2_dd3_otisk_evidence_2026_11_05.py`](../testy/skripty-odpojene-nasazeni-zamek-umask-a-otisk-v-evidenci.md) tuto funkci čte i z tohoto skriptu (zde nespuštěn).

**Druh ověření:** Ruční čtení zdroje na HEAD bez PowerShell parseru a bez vykonání funkce, SSH nebo nasazení (identita doplněna 13. 11. 2026). [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md).

<a id="symbol-ee128186880aaeab"></a>
### `Poznamka-Otisk`

**ID:** `SYMBOL-ee128186880aaeab` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:154`

```powershell
function Poznamka-Otisk ([string]$OtiskTed, [string]$SrvHead, [string]$LocalHead)
```

Rozhodne, jaký otisk se zapíše do evidence nasazení.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Server a PC „sedí“, když `SrvHead` není prázdný ani `?`, `LocalHead` není prázdný a jeden hash začíná druhým (krátký a plný tvar). Je-li navíc `OtiskTed` neprázdný, vrátí `otisk <OtiskTed>`, jinak `otisk ?`. Podle komentáře DD-3 to brání tomu, aby se k nasazení s `-Force` na jiný commit zapsal otisk místního HEAD, který by popisoval jiný obsah, než co běží. Volá ji závěrečná evidence; při `otisk ?` řídicí část varuje, že se otisk nezapisuje, a další nasazení téže verze pak brána stejného čísla zastaví jako „nevíme“. Funkce sama nic nezapisuje.

**Druh ověření:** Ruční čtení zdroje na HEAD bez PowerShell parseru a bez vykonání funkce, SSH nebo nasazení (identita doplněna 13. 11. 2026). [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md).

<a id="symbol-3511e0ec4f7815a4"></a>
### `Rozhodni-StejneCislo`

**ID:** `SYMBOL-3511e0ec4f7815a4` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:164`

```powershell
function Rozhodni-StejneCislo ([string]$RadekMin, [string]$OtiskTed)
```

Porovná otisk posledního nasazení téže verze s otiskem právě nasazovaného obsahu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Přes [`Otisk-Z-Radku`](#symbol-44723c4b398684e1) získá z `RadekMin` dřívější otisk. Bez řádku vrátí stav `ticho`, dva známé shodné otisky `shoda`, dva známé odlišné `zmena` a vše ostatní (chybí jeden z otisků) `nevime`. Vrátí objekt se členy `Stav`, `OtiskMin` a `OtiskTed`; nic neprovádí ani nezastavuje. Řídicí část místních bran ji volá jen při nalezeném řádku: `shoda` dovolí znovunasazení, `zmena` i `nevime` vedou k zastavení, pokud správce nedal `-StejneCislo` (`-Force` bránu neobchází). Formát současného otisku funkce neověřuje.

**Druh ověření:** Ruční čtení zdroje na HEAD bez PowerShell parseru a bez vykonání funkce, SSH nebo nasazení (identita doplněna 13. 11. 2026). [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md).

<a id="symbol-b9fd68decf2d5d12"></a>
### `main.local_gates`

**ID:** `SYMBOL-b9fd68decf2d5d12` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:179`

```text
main.local_gates [top-level control-flow unit, not callable function]
```

Ověří místní předpoklady, verzi dohledu, změny v repozitáři a bránu stejného čísla před spojením.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Nejprve Test-SshHotovost (z _ssh-common); neúspěch zastaví. Kontroluje existenci versions.py, literál DASHBOARD_VERSION a jeho nadpis `## [x.y.z]` v changelogu. BACKEND_VERSION_EXPECTED jen přečte do pozdějších pokynů; nepoužije jej jako číselnou bránu kompatibility. Get-NecistaPrace rozliší evidenci, dokumentaci a Kod: první dvě skupiny jen upozorní, Kod bez Force vypíše nejvýš 10 souborů a zastaví. Potom čte krátký i plný místní HEAD; plný hash, který nemá 40 hexadecimálních znaků, zastaví (bez něj by se porovnání „server = PC“ tiše vynechalo). Brána stejného čísla (K7-2): Otisk-Stromu spočítá otisk (prvních 8 hex SHA-256) z git hashů `admin-dashboard/app`, `Dockerfile`, `requirements-runtime.lock` a `deploy` v HEAD a Evidence-PosledniRadek najde poslední řádek téže verze v EVIDENCE-NASAZENI-DOHLED.md. Bez řádku brána mlčí, shodný otisk dovolí znovunasazení; změněný nebo chybějící otisk zastaví, pokud správce nedal `-StejneCislo` (Force tuto bránu neobchází). Tento skript add/commit/push nedělá. Nejde o měření právě běžícího backendu.

**Druh ověření:** Skutečný PowerShell AST a zdrojový výklad bez vykonání funkce, SSH, vzdálené šablony nebo provozní operace. [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-b3faa113d98b653b"></a>
### `main.remote_deployment`

**ID:** `SYMBOL-b3faa113d98b653b` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:281`

```text
main.remote_deployment [top-level control-flow unit, not callable function]
```

Sestaví a předá jediný vzdálený redeploy dohledu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Force vyprázdní očekávaný commit a místo live brány vloží true; jinak se očekává plný místní hash. AlertingOff přidá prefix ALERTING_ENABLED=false. Doslovná šablona nastaví v ssh relaci `umask 022` (RUN9-UMASK: soubory zapsané serverovým `git pull` mají být čitelné pro kontejner dohledu), resetuje index, vrátí `scripts/` a `admin-dashboard/deploy/redeploy.sh`, pullne a porovná plný serverový HEAD s očekávaným (jinak STOP, exit 90). Potom jedním curl změří backend live (exit 91 při neúspěchu brány) a zavolá samostatný admin-dashboard/deploy/redeploy.sh; ten před buildem sám kontroluje čitelnost souborů `admin-dashboard/app` a při právech typu 600 zastaví se starým dohledem v běhu. Nejde o backendový Compose deploy. Po redeploy sbírá READY/SIT/IMAGE sekce; SSH je Zive s připojovacím Timeout20. Nenulový exit nebo @@CHYBA@@ se přeloží na konkrétní STOP. Může skutečně měnit repo/kontejner a starý stav automaticky nevrací; tady nebyl spuštěn.

**Druh ověření:** Skutečný PowerShell AST a zdrojový výklad bez vykonání funkce, SSH, vzdálené šablony nebo provozní operace. [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-8265da7b74730f19"></a>
### `main.ready_network`

**ID:** `SYMBOL-8265da7b74730f19` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:374`

```text
main.ready_network [top-level control-flow unit, not callable function]
```

Oddělí připravenost dohledu, stav alertingu a síť kontejneru.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Get-Sekce vybere READY; bez regexu status ready následuje Die. Armed/off/misconfigured se vyhodnotí zvlášť, neočekávané off nebo misconfigured jen varuje a postup pokračuje. SIT musí textově obsahovat glucobite pro kladnou zprávu, jinak varování; nejde o přesné ověření konkrétní Docker sítě ani průchod reverzním proxy. IMAGE se při přítomnosti vypíše. Ready neprokazuje doručení poplachu nebo všechny stránky prohlížeče.

**Druh ověření:** Skutečný PowerShell AST a zdrojový výklad bez vykonání funkce, SSH, vzdálené šablony nebo provozní operace. [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-c523ac8226e9dbb1"></a>
### `main.evidence`

**ID:** `SYMBOL-c523ac8226e9dbb1` · **Umístění:** `admin-dashboard/deploy-dashboard.ps1:413`

```text
main.evidence [top-level control-flow unit, not callable function]
```

Sestaví doklad a vypíše následné kontroly dohledu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Z místního času a začátku spočítá minuty, přečte textový alerting stav a poznámky AlertingOff/Force; po vědomém `-StejneCislo` přidá i dřívější otisk. Poznamka-Otisk zapíše `otisk XXXXXXXX` jen tehdy, když server skončil na commitu PC; jinak `otisk ?` s varováním (další nasazení téže verze pak brána stejného čísla zastaví). Pokusí se zapsat verzi/serverový commit/alerting/poznámky do samostatné evidence dohledu; selhání jen varuje a ukáže řádek. Následuje zelené HOTOVO a pokyn zkontrolovat /system, tok zdrojů a /patients v prohlížeči. Neprovádí tyto následné průchody ani samostatný test alertu. Nemá závěrečný vyhodnocený exit 1/2 jako backendový skript; po některých varováních se tedy normálně dokončí.

**Druh ověření:** Skutečný PowerShell AST a zdrojový výklad bez vykonání funkce, SSH, vzdálené šablony nebo provozní operace. [Celý postup](../../provoz/nasazeni-dohledu.md).

**Souvislosti:** [Reference](../README.md) · [Provozní postup](../../provoz/nasazeni-dohledu.md) · [Backend a společné SSH](deploy-ssh.md) · [Připravenost dohledu](../../provoz/dohled-pristup-a-pripravenost.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).
