# Provozní skripty webu: vlastní funkce a callbacky

[Reference](../README.md)

Vlastník oblasti: správce webu. Řídicí toky obou PowerShell souborů popisuje také provozní kapitola. Současný `s-pauzou.ps1` pouze předává příkaz; OneDrive neovládá. Odstraněné callbacky mají níže výslovný stav a zachované kotvy. Dřívější izolované případy původního switch doložily tehdejší zdroj s náhradami vnějších příkazů; tato revize je ruční čtení současného zdroje bez Git operací, sestavení či nasazení. [Rozsah důkazů](../../vyvoj/overeni-dokumentace.md#overeni-web-tri-zmeny-20261023).

## `Web-GlucoBite/scripts/web.ps1` — celý modul

**Dokumentovaný stav:** zdroj repozitáře webu na revizi `8d61f7d` (25. 11. 2026, 193 řádků). Přibyla akce `www` s parametrem `-Tag` (VS-W1): posune větev `www`, ze které se staví veřejný web, dopředu na commit tagu webu `web-sestava-X.Y.Z`. Do větve nic necommituje a `main` nemění. Postup: kontrola tvaru tagu, `git fetch` větví `main`, `www` a tagů z originu přes `S-Pauzou`, tag musí existovat lokálně i na originu se stejným commitem a být předkem `origin/main`, `www` musí na originu existovat a posun musí být jen dopředu (fast-forward). Pak vypíše commity, které půjdou na `www`, čeká na ručně napsané „ano“ a provede `git push` commitu tagu do `refs/heads/www` bez `--force`; nakonec porovná stav větve na originu. Každá neshoda skončí přes `Konec` bez změny (kód 2, chyba fetch nebo push kód 1, zrušení kód 1); když `www` už na commitu tagu je, skončí kódem 0 bez změny. Anonymní bloky `Where-Object` a `ForEach-Object` v této větvi (výběr commitu tagu z výpisu `ls-remote`, výpis commitů) nemají vlastní identitu a popisuje je tento odstavec. Skript se nespouštěl.

<a id="symbol-a2231ef362079efc"></a>

### `Konec`

Identita `SYMBOL-a2231ef362079efc`.

```powershell
function Konec([string]$text, [int]$kod) {
```

Přijme text a celočíselný návratový kód. Vypíše ohraničený souhrn se zvolenou akcí a ukončí celý skript daným kódem; nejde jen o návrat z funkce.

**Účinky, chyby a čas:** Vypisuje na hostitelskou konzoli. Úspěšná zpráva je tvrzením dané větve obalu, nikoli nezávislou kontrolou nasazení.

**Návaznosti a ověření:** Volají jej kontroly repozitáře a všechny větve příkazu včetně `www`. Posouzeno staticky; ukončení ani Git nebyly vykonány.

<a id="symbol-c251bb7506b86a04"></a>

### `Over-Repo`

Identita `SYMBOL-c251bb7506b86a04`.

```powershell
function Over-Repo {
```

Dočasně přejde do kořene odvozeného od umístění skriptu. Vyžaduje nenulový git toplevel, přesnou shodu vyřešené cesty, origin končící glucobite-web nebo glucobite-web.git a větev main.

**Účinky, chyby a čas:** Neshoda volá Konec s kódem 2. finally vrací původní pracovní adresář. Kontrola koncového názvu repa nerozlišuje vlastníka a hostitele origin. Git příkazy zde běží přímo, bez podřízeného helperu.

**Návaznosti a ověření:** Spouští se před kteroukoli akcí včetně stav. Brání náhodnému použití rodičovského repozitáře, nenahrazuje kontrolu důvěryhodnosti vzdáleného cíle.

<a id="symbol-6cd5cce090a76a80"></a>

### `S-Pauzou`

Identita `SYMBOL-6cd5cce090a76a80`.

```powershell
function S-Pauzou([string[]]$prikaz) {
```

Pole příkazu předá novému PowerShell procesu se skriptem s-pauzou.ps1. Jeho výstup odešle do Out-Host a vrátí pouze celočíselný LASTEXITCODE.

**Účinky, chyby a čas:** Out-Host zabraňuje přimíchání řádků výstupu do hodnoty, s níž volající porovnává nulu. Podřízený helper nastaví `GIT_ASK_YESNO=false`, vyvolá zadaný příkaz a vrátí `LASTEXITCODE`; OneDrive neovládá. Nenulový výsledek zpracují příslušné větve obalu. Návrat 0 sám neprokazuje nasazení webu ani správnost každého možného selhání vyvolání.

**Návaznosti a ověření:** Používá se pro build, commit a push a ve větvi `www` pro `git fetch` a `git push`. Příkazy test/status/stage nejsou tímto helperem obalené. V dokumentační revizi nebyl spouštěn.

<a id="symbol-dca4fcacb36a5e7e"></a>
**Starší inventární ID:** `SYMBOL-dca4fcacb36a5e7e` je dřívější lexikální inventární ID téže funkce `S-Pauzou`, zmrazené pod názvem `Over-Repo.S-Pauzou` s rozsahem 59–132. Předpona byla jen jménem předchozí funkce; na revizi webu `8d61f7d` je `S-Pauzou` samostatná funkce na ř. 67–72. Význam je stejný jako výše a kanonickou identitou zůstává `SYMBOL-6cd5cce090a76a80`; nový kanonický alias nevzniká.

<a id="symbol-47630ab23981ecbc"></a>

### `callback::Where-Object#1`

Identita `SYMBOL-47630ab23981ecbc`.

```powershell
{ $_ -match '(^|/)(node_modules|dist|\.wrangler)/|\.env|\.dev\.vars|\.key$|\.pem$|\.csv$' }
```

Pro každý staged název vrátí výsledek PowerShell -match nad vzorem zakázaných cest a přípon: node_modules, dist, .wrangler, .env, .dev.vars, .key, .pem a .csv.

**Účinky, chyby a čas:** Jde o filtr názvů, nikoli obsahu. Podřetězec .env není omezen jen na celý název. Při kterémkoli výsledku vnější větev resetuje celý index a končí 2; tím může změnit i předchozí staging.

**Návaznosti a ověření:** Volá se až po git add -A a úspěšném buildu. Nenahrazuje povolený publikační výběr ani kontrolu obrázků či osobních údajů.

<a id="symbol-9b564bf44b4fd8f0"></a>

### `callback::ForEach-Object#1`

Identita `SYMBOL-9b564bf44b4fd8f0`.

```powershell
{ Write-Host "  $_" }
```

Vypíše každý schválený staged název s odsazením na hostitelskou konzoli. Nevrací položky do dalšího datového zpracování.

**Účinky, chyby a čas:** Sám obsah souborů nečte ani nemění. Následný commit provede jiný příkaz; tento výpis není potvrzovací otázka a nečeká na reakci správce.

**Návaznosti a ověření:** Běží ve větvi push po kontrole zakázaných názvů, před git commit. Staticky ověřeno v celém řídicím toku.

<a id="symbol-b4f532c03fc33a6d"></a>
### `publish.git_add.callback::ForEach-Object#1`

**ID:** `SYMBOL-b4f532c03fc33a6d` · **Umístění:** `Web-GlucoBite/scripts/web.ps1:120`

```powershell
{ Write-Host "  git: $_" }
```

Vypíše každý řádek sloučeného výstupu git add s označením git.

**Vstupy, výsledek, účinky a meze:** Přijímá položku pipeline po přesměrování stderr do stdout a předá ji Write-Host. Nevrací datový výsledek, nevyhodnocuje chybu a sama nestaguje soubory. Okolní větev dočasně nastaví ErrorActionPreference=Continue, uloží LASTEXITCODE a vrátí předchozí preferenci; nenulový kód pak ukončí postup před diff/commitem. Obnova preference není obalená samostatným finally pro neočekávanou výjimku. Pozorování náhradního Write-Error ověřuje předání pod Continue, nikoli skutečné nativní stderr Windows PowerShell5.1.

**Souvislosti:** Stabilní událost WEB-PUBLISH-GIT-ADD-OUTPUT; původní callback výpisu schválených staged názvů zůstal samostatnou identitou, i když je ve zdroji nově druhý ForEach-Object.

## `Web-GlucoBite/scripts/s-pauzou.ps1` — celý modul

<a id="symbol-5b20fe3c7271c9d9"></a>

### `callback::ForEach-Object#1`

Identita `SYMBOL-5b20fe3c7271c9d9`.

**Stav:** Odstraněná jednotka. Současný `s-pauzou.ps1` neobsahuje sběr příkazových řádků OneDrive ani tento callback. Identita a kotva zůstávají pro dohledání existujících odkazů; nepředstavují dostupnou operaci.

Současný tok tvoří povinné pole `Prikaz`, rozdělení executable/argumentů, nastavení `GIT_ASK_YESNO=false`, přímé vyvolání příkazu a ukončení jeho `LASTEXITCODE`. Helper se při tomto přezkumu nespouštěl.

<a id="symbol-618d36dbdcc2e2b0"></a>

### `callback::Where-Object#1`

Identita `SYMBOL-618d36dbdcc2e2b0`.

**Stav:** Odstraněná jednotka. Filtrace zachycených příkazových řádků OneDrive není součástí současného helperu; nemá už volající ani obnovovací smyčku. Identita a kotva zůstávají pro dohledání existujících odkazů.

Návratový kód helperu patří předanému příkazu a nevyjadřuje stav synchronizace. Nejde o vykonaný správní postup; současný zdroj byl pouze přečten.
