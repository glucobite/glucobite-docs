# Sestavovací skript Android APK

Referenční popis vlastních jednotek skriptu. Nejde o doklad nově provedeného sestavení, podpisu, testů ani instalace. Původní raw jména zůstávají u svých ID; odstraněné jednotky mají výslovný stav a jejich identita není příslibem dostupné funkce.

Zdroj `mobile/build-apk.ps1`. Aktuální rozhraní má šest přepínačů `Clean`, `Arm64`, `Force`, `StejneCislo`, `BezKompatibility`, `Tise` a `MinFreeGb=6`. OneDrive nespravuje a `SkipOneDrive` nepřijímá. Ručně vymezené identity logických bran nejsou další deklarované PowerShell funkce.

[Společné kontrakty a provozní meze](../../technika/klientske-sestavovaci-skripty.md).

> Starší řádkové pozice a dílčí přezkumy bran níže nezastupují nový úplný přezkum současného souboru. Karty dorovnané 12. 11. 2026 uvádějí řádky na HEAD `b035f4456`. Předchozí revize aktualizovala parametry, prostředí, `Die` a odstraněné OneDrive jednotky. Samostatný [doplněk G7](#g7-opravneni) nyní popisuje pouze nové permission helpery, jejich callbacky a řídicí větev; ostatní části zachovávají vymezené dřívější důkazy. Nová AST regenerace neproběhla.

<a id="g7-opravneni"></a>
## G7: oprávnění hotového APK

Revize ze 4. listopadu doplňuje šest funkcí, sedm vlastních pipeline rolí a jednu logickou bránu. Jde o 14 ručně vymezených jednotek; nová AST regenerace ani úplný přezkum ostatních bran neproběhly. Původní ID a jejich historické otisky zůstávají zachované. Uses-feature a úplný manifest G7 nekontroluje.

<a id="symbol-1485828044613b0e"></a>
### `Najdi-Aapt2`

Identita `SYMBOL-1485828044613b0e`; function. Zdrojové regiony: 498–518 (HEAD `b035f4456`).

**Rozhraní (schematický zápis parametrů, nikoli spustitelný příkaz):**

```text
Najdi-Aapt2([string[]]$SdkKoreny)
```

**Účel.** Najde lokální aapt2 pro následné ověření oprávnění APK.

**Vstupy a jednotky.** Seznam SDK kořenů v pořadí od calleru: ANDROID_HOME, ANDROID_SDK_ROOT, sdk.dir z mobile\android\local.properties (přes Sdk-Z-LocalProperties) a případně LOCALAPPDATA/Android/Sdk. Prázdné položky přeskočí.

**Výsledek.** String cesty nejvyšší parsovatelné build-tools verze uvnitř prvního použitelného SDK, jinak prázdný String.

**Postup.** Přeskočí prázdné/neexistující build-tools. Callback vytvoří kandidáty s existujícím aapt2.exe a parsovatelnou verzí názvu složky po odříznutí suffixu od prvního znaku mimo číslice/tečky. Seřadí Verze a vrátí poslední v prvním neprázdném SDK.

**Vedlejší účinky.** Čte adresáře a existenci souborů; aapt2 sama nespouští.

**Chyby a meze.** Sama nečte PATH ani soubor local.properties; sdk.dir dodává caller. Nevybírá globálně nejvyšší nástroj ze všech SDK. Chyby seznamu adresářů se tlumí přes SilentlyContinue, jiné chyby vlastní catch nemají.

**Volající.** G7 příprava při nalezeném předchozím APK; prázdný výsledek pak caller vyhodnotí jako STOP.

**Čas a souběh.** Synchronní průzkum souborového systému bez snapshotu či zámku; vybraná cesta není potvrzení, že nástroj později půjde spustit.

**Příklad a kontrola (NOT_EXECUTED):** Je-li v prvním použitelném SDK verze 35 a v dalším verze 37, výsledek zůstává z prvního SDK. Vyšší verze v druhém kořeni se již neprohledává.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

<a id="symbol-f7a8d1f83c92bcc7"></a>
### `Najdi-Aapt2.@ForEach-Object:selectSdkTools`

Identita `SYMBOL-f7a8d1f83c92bcc7`; callback. Zdrojové regiony: 506–512 (HEAD `b035f4456`).

```powershell
$kandidati = @(Get-ChildItem -LiteralPath $bt -Directory -ErrorAction SilentlyContinue | ForEach-Object {
            $exe = Join-Path $_.FullName 'aapt2.exe'
            $v = $null
            if ((Test-Path -LiteralPath $exe) -and [version]::TryParse(($_.Name -replace '[^0-9.].*$', ''), [ref]$v)) {
                [pscustomobject]@{ Verze = $v; Cesta = $exe }
            }
        })
```

**Účel.** Z jedné build-tools podsložky vytvoří kandidáta aapt2.

**Vstupy a jednotky.** Pipeline $_ adresář, $_.Name a FullName; lokální proměnná v.

**Výsledek.** Object s Verze a Cesta nebo žádný pipeline objekt.

**Postup.** Složí cestu aapt2.exe a vyžaduje Test-Path i version.TryParse upraveného názvu adresáře.

**Vedlejší účinky.** Kontroluje existenci souboru; nepřekládá ani nespouští executable.

**Chyby a meze.** Neparsovatelná verze nebo chybějící exe kandidáta vynechá. Není validace podpisu aapt2.

**Volající.** Pouze Najdi-Aapt2 uvnitř aktuálního SDK kořene.

**Čas a souběh.** Synchronní callback čtení; existence se může mezi průzkumem a pozdějším použitím změnit.

**Příklad a kontrola (NOT_EXECUTED):** Podsložka bez aapt2.exe nebo bez parsovatelné číselné části verze nedá kandidáta; samotný nález jiné podsložky se tím nezruší.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

<a id="symbol-5a8f061a55776a62"></a>
### `Opravneni-Z-Vypisu`

Identita `SYMBOL-5a8f061a55776a62`; function. Zdrojové regiony: 520–534 (HEAD `b035f4456`).

**Rozhraní (schematický zápis parametrů, nikoli spustitelný příkaz):**

```text
Opravneni-Z-Vypisu([string[]]$Radky)
```

**Účel.** Normalizuje rozpoznané řádky oprávnění z textového výstupu aapt2.

**Vstupy a jednotky.** String[] Radky; řádky výstupu nebo jeden allowlist řádek.

**Výsledek.** Seřazené řetězce uses-permission, uses-permission-sdk-23 nebo permission včetně zbývajících atributů.

**Postup.** Převede řádek na String, whitespace stlačí na jednu mezeru a trimuje. Case-insensitive -match uzná jen tři prefixy; za dvojtečkou sjednotí mezeru. List.Contains vyřadí přesně case-sensitive totožné řetězce, pak Sort-Object seřadí.

**Vedlejší účinky.** Jen paměťové kolekce; bez nástroje, APK či souborového zápisu.

**Chyby a meze.** Package a uses-feature ignoruje. Neparsuje XML nebo atributy, nemění jejich pořadí a whitespace mění i uvnitř textu. Prázdný výstup sám neoznačuje úspěch/neúspěch dumpu.

**Volající.** Dump-Opravneni a Schvalene-Zmeny-Opravneni.

**Čas a souběh.** Synchronní normalizace dodaných řádků, bez času nebo znalosti stáří APK.

**Příklad a kontrola (NOT_EXECUTED):** Řádek uses-feature s camera.any se do výsledku nedostane ani při změně jeho required; rozpoznané permission řádky přitom mohou zůstat shodné.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

<a id="symbol-c4b8f3f4d5cde7ce"></a>
### `Posledni-Apk-Historie`

Identita `SYMBOL-c4b8f3f4d5cde7ce`; function. Zdrojové regiony: 536–551 (HEAD `b035f4456`).

**Rozhraní (schematický zápis parametrů, nikoli spustitelný příkaz):**

```text
Posledni-Apk-Historie([string]$Koren)
```

**Účel.** Vybere historickou APK cestu jako základ G7 před buildem.

**Vstupy a jednotky.** Kořen historie, obvykle repo/APK - history.

**Výsledek.** Cesta APK s nejvyšším číselným +N a při shodě nejnovějším LastWriteTimeUtc; prázdný String pokud nenajde.

**Postup.** Projít jen přímé podsložky s názvem začínajícím x.y.z+číslo. Pro každou seber přímé *.apk soubory. Seřaď N a Cas vzestupně a vezmi poslední.

**Vedlejší účinky.** Čtení adresářů a metadat; APK obsah ani hash metoda nečte.

**Chyby a meze.** Neověřuje semver pořadí, architekturu, jméno APK, podpis, instalaci ani přijetí vydání. Regex dovolí suffix složky; složka bez APK se vynechá. Převod příliš velkého build čísla na int může selhat.

**Volající.** G7 příprava zachytí výsledek před novým buildem a archivací.

**Čas a souběh.** Cas je LastWriteTimeUtc souboru, nikoli čas přijetí/verze. Cesta ani soubor nejsou během dlouhého buildu zamčené.

**Příklad a kontrola (NOT_EXECUTED):** Složka s build číslem 58 může předběhnout semver novější složku s číslem 57, protože řazení dává přednost N.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

<a id="symbol-21a069af291e4afb"></a>
### `Posledni-Apk-Historie.@ForEach-Object:scanVersionDirectories`

Identita `SYMBOL-21a069af291e4afb`; callback. Zdrojové regiony: 541–548 (HEAD `b035f4456`).

```powershell
$kandidati = @(Get-ChildItem -LiteralPath $Koren -Directory -ErrorAction SilentlyContinue | ForEach-Object {
        if ($_.Name -match '^\d+\.\d+\.\d+\+(\d+)') {
            $n = [int]$Matches[1]
            Get-ChildItem -LiteralPath $_.FullName -Filter '*.apk' -File -ErrorAction SilentlyContinue | ForEach-Object {
                [pscustomobject]@{ N = $n; Cas = $_.LastWriteTimeUtc; Cesta = $_.FullName }
            }
        }
    })
```

**Účel.** Vybere podsložky historie s rozpoznatelným build prefixem.

**Vstupy a jednotky.** $_ adresář a jeho název; prefix regex x.y.z+N.

**Výsledek.** Pipeline kandidátů APK z vnořeného callbacku nebo žádný.

**Postup.** Case-insensitive -match přečte číselný N, přetypuje jej na int a vyjmenuje přímé *.apk soubory.

**Vedlejší účinky.** Čtení seznamu souborů se SilentlyContinue; APK se neotevírá.

**Chyby a meze.** Název není ukončený regexem, takže suffix není překážkou. Overflow int není zachycen.

**Volající.** Posledni-Apk-Historie, outer ForEach-Object nad přímými složkami.

**Čas a souběh.** Metadata se čtou při průchodu, bez rezervace vybrané historie.

**Příklad a kontrola (NOT_EXECUTED):** Název složky s platným začátkem x.y.z+N a doplněným suffixem může dodat kandidáty; regex nevyžaduje konec jména.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

<a id="symbol-477380ae5f10d9e9"></a>
### `Posledni-Apk-Historie.@ForEach-Object:scanVersionDirectories.@ForEach-Object:collectApkCandidates`

Identita `SYMBOL-477380ae5f10d9e9`; callback. Zdrojové regiony: 544–546 (HEAD `b035f4456`).

```powershell
Get-ChildItem -LiteralPath $_.FullName -Filter '*.apk' -File -ErrorAction SilentlyContinue | ForEach-Object {
                [pscustomobject]@{ N = $n; Cas = $_.LastWriteTimeUtc; Cesta = $_.FullName }
            }
```

**Účel.** Z jednoho historického APK vytvoří záznam pro řazení.

**Vstupy a jednotky.** $_ soubor, N z vnější closure, LastWriteTimeUtc a FullName.

**Výsledek.** Object s N, Cas, Cesta.

**Postup.** Přímé přiřazení tří hodnot, bez kontroly jména/verze v samotném souboru.

**Vedlejší účinky.** Čte metadata objektu; bez čtení binárního obsahu.

**Chyby a meze.** Stejné N může zahrnovat jinou architekturu či opakovaný build; callback jejich stav neověřuje.

**Volající.** Vnitřní ForEach-Object v Posledni-Apk-Historie.

**Čas a souběh.** Zachycený čas modifikace rozhoduje shodu N; není to důkaz pořadí nasazení.

**Příklad a kontrola (NOT_EXECUTED):** Dvě varianty APK se stejným N porovnává čas změny souboru; novější mtime může vybrat jinou architekturu, nikoli poslední schválené vydání.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

<a id="symbol-de666f3b143ae044"></a>
### `Schvalene-Zmeny-Opravneni`

Identita `SYMBOL-de666f3b143ae044`; function. Zdrojové regiony: 553–570 (HEAD `b035f4456`).

**Rozhraní (schematický zápis parametrů, nikoli spustitelný příkaz):**

```text
Schvalene-Zmeny-Opravneni([string[]]$Radky, [string]$Verze)
```

**Účel.** Vybere textové povolené rozdíly oprávnění pro jedno číslo verze.

**Vstupy a jednotky.** String[] Radky a String Verze, caller dodává FullVer; soubor může být nepřítomný.

**Výsledek.** Seznam textů + normalizovanýŘádek nebo - normalizovanýŘádek jen pro shodnou verzi.

**Postup.** Prázdné a komentářové řádky vynechá. Regex vyžaduje verzi, znaménko a text do #; komentář je volitelný. -eq porovná verzi default case-insensitive. Text projde normalizací a jen přesně jedna rozpoznaná položka se přidá se znaménkem.

**Vedlejší účinky.** Samotná funkce má jen paměťové účinky; soubor čte caller.

**Chyby a meze.** Neověřuje autora, datum ani skutečný souhlas majitele. Řádek bez komentáře je syntakticky přijatelný; souhlas je procesní pravidlo. Malformované a cizí verze tiše ignoruje, seznam nededuplikuje.

**Volající.** G7 po úspěšném dumpu, pokud existuje mobile/opravneni-schvalene-zmeny.txt.

**Čas a souběh.** Verze je textový scope, nikoli časová platnost nebo podpis. Zdrojový soubor schválení se čte až po buildu.

**Příklad a kontrola (NOT_EXECUTED):** Řádek správné FullVer se znaménkem a oprávněním lze syntakticky přijmout i bez komentáře. Samotný parser tím nepotvrzuje skutečný souhlas vlastníka.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

<a id="symbol-21ecd45d0a90f141"></a>
### `Rozhodni-Opravneni`

Identita `SYMBOL-21ecd45d0a90f141`; function. Zdrojové regiony: 572–592 (HEAD `b035f4456`).

**Rozhraní (schematický zápis parametrů, nikoli spustitelný příkaz):**

```text
Rozhodni-Opravneni([string[]]$Pred, [string[]]$Ted, [string[]]$Schvalene)
```

**Účel.** Rozhodne mezi shodou, plně povolenou změnou a změnou bez povolení.

**Vstupy a jednotky.** Předchozí a současné řádky plus schválené texty se znaménkem; sám neočekává soubor ani APK.

**Výsledek.** Object Stav=shoda/schvaleno/zmena, Pridana, Odebrana a Neschvalene.

**Postup.** Vynechá PowerShell falsey položky. Přidané a odebrané najde přes -notcontains, seřadí. Pro každý rozdíl hledá stejný text se znaménkem v Schvalene. Žádný rozdíl→shoda, všechny rozdíly povolené→schvaleno, jinak zmena.

**Vedlejší účinky.** Čisté paměťové porovnání; sám nezastaví build ani nezapisuje evidence.

**Chyby a meze.** -notcontains je default case-insensitive; nejde o byteový diff nebo XML sémantiku. Prázdné oba vstupy dávají shoda; validitu skutečných dumpů musí předem ověřit caller.

**Volající.** G7 postbuild; jeho zmena vede přes Die k exit1 před novou evidencí.

**Čas a souběh.** Synchronní rozhodnutí nad předanými seznamy, bez souborového zámku nebo pozdějšího ověření změny APK.

**Příklad a kontrola (NOT_EXECUTED):** Nově rozpoznaná položka bez odpovídající + řádky znamená zmena; přepínač Force na chybějícím povolení nic nemění.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

<a id="symbol-0ff7e0a08f542462"></a>
### `Rozhodni-Opravneni.@Where-Object:nonemptyPrevious`

Identita `SYMBOL-0ff7e0a08f542462`; callback. Zdrojové regiony: 581–581 (HEAD `b035f4456`).

```powershell
$p = @($Pred | Where-Object { $_ })
```

**Účel.** Vynechá falsey položky předchozího seznamu.

**Vstupy a jednotky.** Pipeline $_ z Pred.

**Výsledek.** Hodnota podmínky Where-Object; true propustí původní položku.

**Postup.** Vrátí pravdivost $_; Whitespace String zůstane pravdivý.

**Vedlejší účinky.** Žádné I/O; pouze filtr v paměti vlastníka.

**Chyby a meze.** Samostatně neověřuje úspěch aapt2, formát manifestu ani oprávnění majitele.

**Volající.** Jen odpovídající Where-Object uvnitř Rozhodni-Opravneni.

**Čas a souběh.** Synchronní per-item callback nad zachycenými seznamy, bez hodin, čekání či změny souboru.

**Příklad a kontrola (NOT_EXECUTED):** Prázdná položka předchozího seznamu se nepropustí; řetězec obsahující mezery tento callback sám netrimuje. Validitu dumpu z toho nelze vyvodit.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

<a id="symbol-f0a4900c197b4f09"></a>
### `Rozhodni-Opravneni.@Where-Object:nonemptyCurrent`

Identita `SYMBOL-f0a4900c197b4f09`; callback. Zdrojové regiony: 582–582 (HEAD `b035f4456`).

```powershell
$t = @($Ted | Where-Object { $_ })
```

**Účel.** Vynechá falsey položky současného seznamu.

**Vstupy a jednotky.** Pipeline $_ z Ted.

**Výsledek.** Hodnota podmínky Where-Object; true propustí původní položku.

**Postup.** Vrátí pravdivost $_, bez trim nebo normalizace.

**Vedlejší účinky.** Žádné I/O; pouze filtr v paměti vlastníka.

**Chyby a meze.** Samostatně neověřuje úspěch aapt2, formát manifestu ani oprávnění majitele.

**Volající.** Jen odpovídající Where-Object uvnitř Rozhodni-Opravneni.

**Čas a souběh.** Synchronní per-item callback nad zachycenými seznamy, bez hodin, čekání či změny souboru.

**Příklad a kontrola (NOT_EXECUTED):** Stejně jako u předchozího seznamu se prázdná položka současného seznamu vyřadí. Oba prázdné vstupy čistého rozhodovacího helperu pak mohou dát shoda, zatímco caller zvlášť kontroluje nový dump.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

<a id="symbol-7737f4e13c66bf15"></a>
### `Rozhodni-Opravneni.@Where-Object:addedPermission`

Identita `SYMBOL-7737f4e13c66bf15`; callback. Zdrojové regiony: 583–583 (HEAD `b035f4456`).

```powershell
$pridana = @($t | Where-Object { $p -notcontains $_ } | Sort-Object)
```

**Účel.** Určí, zda současný řádek v předchozím seznamu chybí.

**Vstupy a jednotky.** Pipeline $_ ze současného t a uzavřený předchozí p.

**Výsledek.** Hodnota podmínky Where-Object; true propustí původní položku.

**Postup.** p -notcontains $_, default case-insensitive.

**Vedlejší účinky.** Žádné I/O; pouze filtr v paměti vlastníka.

**Chyby a meze.** Samostatně neověřuje úspěch aapt2, formát manifestu ani oprávnění majitele.

**Volající.** Jen odpovídající Where-Object uvnitř Rozhodni-Opravneni.

**Čas a souběh.** Synchronní per-item callback nad zachycenými seznamy, bez hodin, čekání či změny souboru.

**Příklad a kontrola (NOT_EXECUTED):** Současný permission řádek, který v předchozím p chybí, se propustí jako přidaný; porovnání nerozlišuje velikost písmen.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

<a id="symbol-f2741c0aed20e415"></a>
### `Rozhodni-Opravneni.@Where-Object:removedPermission`

Identita `SYMBOL-f2741c0aed20e415`; callback. Zdrojové regiony: 584–584 (HEAD `b035f4456`).

```powershell
$odebrana = @($p | Where-Object { $t -notcontains $_ } | Sort-Object)
```

**Účel.** Určí, zda předchozí řádek v současném seznamu chybí.

**Vstupy a jednotky.** Pipeline $_ z předchozího p a uzavřený současný t.

**Výsledek.** Hodnota podmínky Where-Object; true propustí původní položku.

**Postup.** t -notcontains $_, default case-insensitive.

**Vedlejší účinky.** Žádné I/O; pouze filtr v paměti vlastníka.

**Chyby a meze.** Samostatně neověřuje úspěch aapt2, formát manifestu ani oprávnění majitele.

**Volající.** Jen odpovídající Where-Object uvnitř Rozhodni-Opravneni.

**Čas a souběh.** Synchronní per-item callback nad zachycenými seznamy, bez hodin, čekání či změny souboru.

**Příklad a kontrola (NOT_EXECUTED):** Předchozí permission řádek, který v současném t chybí, se propustí jako odebraný a vyžaduje samostatný řádek allowlistu se znaménkem `-`.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

<a id="symbol-cce1ae2bca025de9"></a>
### `Dump-Opravneni`

Identita `SYMBOL-cce1ae2bca025de9`; function. Zdrojové regiony: 594–607 (HEAD `b035f4456`).

**Rozhraní (schematický zápis parametrů, nikoli spustitelný příkaz):**

```text
Dump-Opravneni([string]$Aapt2, [string]$Apk)
```

**Účel.** Spustí aapt2 dump permissions a odliší chybu nástroje od rozpoznaných řádků.

**Vstupy a jednotky.** Cesta Aapt2 a cesta Apk jako String; může být neplatná/neexistující.

**Výsledek.** Object Ok=false s prázdnými Radky při výjimce nebo nenulovém LASTEXITCODE; jinak Ok=true a normalizované Radky.

**Postup.** Uchová ErrorActionPreference, dočasně nastaví Continue. Zachytí stdout externího aapt2 dump permissions, stderr potlačí. Po exit0 normalizuje výstup, v catch vrátí neúspěch a ve finally obnoví preference.

**Vedlejší účinky.** Při skutečném volání spouští externí čtení binárního APK; zde se nic z toho neprovedlo. Raw výpis sama trvale neukládá.

**Chyby a meze.** Ok=true může mít 0 rozpoznaných řádků; nejde o potvrzení kompletního manifestu. Chybové stderr se ztrácí. Nemá timeout ani ověření verze/podpisu aapt2.

**Volající.** G7 provede nový a předchozí dump; chybu kteréhokoli nebo prázdný nový seznam vyhodnotí jako STOP.

**Čas a souběh.** Synchronní externí proces bez časové meze; předaný APK není zamčený proti následné změně. finally obnoví jen ErrorActionPreference.

**Příklad a kontrola (NOT_EXECUTED):** Exit 0 bez rozpoznaného permission řádku vrací Ok=true a Radky=[]; teprve hlavní gate nový prázdný seznam odmítne.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

<a id="symbol-de237be47dda4407"></a>
### `build-apk.ps1::<gate-g7-permissions>`

Identita `SYMBOL-de237be47dda4407`; logical_gate. Zdrojové regiony: 1342–1372, 1737–1779, 1830–1832 (HEAD `b035f4456`).

**Logická jednotka:** tři oddělené úseky předběžné kontroly, porovnání po sestavení a poznámky evidence; nejde o deklarovanou funkci.

**Účel.** Hlídá neohlášené změny rozpoznaných oprávnění hotového APK proti vybrané historii.

**Vstupy a jednotky.** Historie APK, SDK kořeny, FullVer, hotový ApkPath, volitelný soubor schválení a výsledky obou dumpů.

**Výsledek.** Pokračování se shodou/povolenou změnou, varování bez baseline, nebo exit1 přes Die. Nevrací samostatný bool.

**Postup.** Před buildem vybere baseline. Bez ní varuje a označí NEOVERENA; jinak vyžaduje nalezené aapt2. Po build/receipt krocích dumpne obě APK; chyba nebo nový prázdný seznam zastaví. Rozhodnutí zmena zastaví, schvaleno uloží poznámku a vypíše rozdíly, shoda vypíše počet. Před zápisem build evidence přidá neověřený či schválený stav do poznámek.

**Vedlejší účinky.** Čte historii/schválení a spouští aapt2; mění skriptové flagy a konzoli. Nový APK i dřívější origin/appId receipt už mohou existovat před STOP. Surový seznam se nearchivuje.

**Chyby a meze.** Force bránu neobchází. Bez baseline build záměrně pokračuje i bez aapt2, nikoli zelené ověření. Jen nový prázdný seznam je vlastní STOP; starý Oktrue/empty se porovnává. Uses-feature, podpis a přijetí historie se neověřují; allowlist není technické ověření autorství souhlasu. Načtení existujícího allowlist souboru přes ReadAllLines nemá v této větvi vlastní catch; jeho chybu nelze obecně vydávat za zachycený a formátovaný G7 STOP.

**Současný kód** (HEAD `b035f4456`): Kořeny SDK pro hledání `aapt2` doplňuje i `sdk.dir` z `mobile\android\local.properties` (K6-8, funkce `Sdk-Z-LocalProperties`; soubor s podpisovým klíčem se nečte). Hláška při nenalezeném `aapt2` vyjmenovává i tento zdroj.

**Volající.** Top-level build-apk.ps1; před přípravou prostředí, po Flutter build před novou evidencí, a ve sběru poznámek evidence.

**Čas a souběh.** Tři nesouvislé ručně čtené regiony, nikoli celý bounding rozsah. Baseline path je zachycena před buildem, raw data až po něm; dump, pozdější hash a evidence nejsou jeden atomický snapshot.

**Příklad a kontrola (NOT_EXECUTED):** Nenalezený historický kandidát vede k varování a poznámce NEOVERENA, nikoli ke spuštění aapt2 nebo k zelenému srovnání prázdných sad.

[Technická návaznost a doklady](../../technika/klientske-sestavovaci-skripty.md#g7-opravneni). Tento popis je statický; nástroj ani APK se zde nespouštěly.

## Run2b: nové logické brány

### K-A7-1 — Git klon a dvě úrovně rozdílu

Identita `SYMBOL-7164f99e3431ca28`. Aktuální řádky 1508–1573.

**Účel.** Po `flutter gen-l10n` pustí build dál jen v Git pracovním stromu s byte-shodným `mobile/lib/l10n`.

**Postup.** Vyžádá nalezený Git a přesný výsledek `true` z read-only `rev-parse --is-inside-work-tree`. Potom provede `diff --quiet`. Jen při rozdílu spustí ještě `diff --quiet -w`: shoda v této druhé kontrole znamená formátovací rozdíl a vlastní STOP, neshoda obsahový rozdíl a původní STOP K-A7-1. Chybějící Git, ZIP bez klonu a jiné návratové kódy mají vlastní STOP.

**Účinky a meze.** Všechna tři Git volání používají `--no-optional-locks` a jsou čtecí. `-w` není bypass. Brána neověřuje jazykovou správnost překladu.

**Současný kód** (HEAD `b035f4456`): Hláška formátového rozdílu už netvrdí, že je obsah překladu stejný: `git diff -w` ignoruje bílé znaky všude, tedy i uvnitř textu překladu (R2-20); STOP zůstává.

### BU-7 — přesný konec adresy

Identita `SYMBOL-7c7887c4ea93fdc6`. Aktuální řádky 1615–1630.

**Účel a postup.** Regex `\\Ahttps://[A-Za-z0-9.-]+(:[0-9]{1,5})?\\z` odmítá koncový LF, cestu, lomítko i `http`; navazující větev odmítá vyjmenované lokální adresy.

**Meze.** Jde o syntaktickou bránu, ne úplný DNS/URI validátor, TLS kontrolu ani důkaz dosažitelnosti serveru.

**Současný kód** (HEAD `b035f4456`): Porovnání používá `-cnotmatch`, tedy rozlišuje velikost písmen jako regex v `build.gradle.kts` (R3-11): adresa `HTTPS://…` neprojde.

### BU-1 — applicationId před buildem a receipt po buildu

Identita `SYMBOL-5bbd8545c7381324`. Aktuální rozsahy 1646–1693, 1717–1721 a 1730–1735 (HEAD `c23642ff8`).

**Vstupy.** `GB_APPLICATION_ID`, lokální `logs\\apk-application-id.txt`, starší `apk-otisk-originu.txt` a přesný bypass `GB_POVOLIT_ZMENU_APPID=1`. Výstupem do Gradlu je proměnná prostředí `GB_MAJITEL_APP_ID`.

**Postup.** Hodnota se ořízne `Trim`. Prázdná už neznamená `com.glucobite.mobile` (RUN9-APP-ID, 9. 11. 2026): skript místo ID použije značku `app.glucobite.k-odvozene-z-podpisoveho-klice` a vypíše varování. Skutečné ID odvodí Gradle z otisku klíče, viz [ID aplikace z otisku klíče](../mobile/id-aplikace-a-otisk.md). Existující receipt se čte a ořízne; chybí-li, ale existuje starší otisk originu, předpokládá se tehdejší výchozí ID autora `com.glucobite.mobile`. Neprázdný case-sensitive rozdíl zastaví před buildem bez bypassu. První build bez obou evidencí vlastní ID dovolí. Je-li v konfiguraci výslovně `com.glucobite.mobile` nebo ID začínající `com.glucobite.mobile.`, nastaví skript `GB_MAJITEL_APP_ID=1` (výjimka pro stráž v Gradlu), jinak tuto proměnnou odstraní. Úsek od výběru ID po release build běží v `try`; `finally` proměnnou odstraní vždy, i po STOP nebo chybě (VR-10, commit `2ebbbc084`).

**Účinky a meze.** Teprve po úspěšném externím build kroku se skript pokusí zapsat ASCII receipt. Zapisuje použitou hodnotu, při prázdné konfiguraci tedy značku, ne skutečné ID; změnu podpisového klíče proto BU-1 nezachytí. Chyba zápisu jen varuje. Rozdílné ID vytváří oddělenou Android aplikaci s odděleným lokálním úložištěm; tento zdroj ale nedokládá skutečnou instalaci, ztrátu dat ani stav staré aplikace.

**Stav.** Touto podobou skriptu se stavěla APK 1.45.0+59 a 1.46.0+60 (soubor je shodný v `b10ef3b3d`, `2aef011b2` i HEAD). APK 1.45.0+59 se neinstalovalo; APK 1.46.0+60 je od 12. 11. 2026 dopoledne nainstalované u majitele, podle jeho hlášení přes 1.44.0+58 bez odinstalace. Předchozí APK 1.44.0+58 stavěla starší podoba bez RUN9-APP-ID. Aktualizaci bez odinstalace Android přijme jen při stejném ID aplikace a stejném podpisovém klíči; hlášení proto odpovídá tomu, že sestavení majitele ID nezměnilo (podle komentáře skriptu má majitel ID v konfiguraci výslovně). Větev s prázdným `GB_APPLICATION_ID` z FIND-D3-1012 tím ověřená není. Dokumentace skript nespouštěla.

## `Say`

Identita `SYMBOL-10a78008bf9e4913`. Řádky 135–135 (HEAD `b035f4456`). Původní kvalifikace: `Say`.

**Účel.** Vypíše běžný odsazený informační řádek sestavení.

**Vstupy a jednotky.** Hodnota t implicitně převáděná interpolací na text; bez jednotky.

**Výsledek.** Hostitelský text s pěti úvodními mezerami, bez datového výsledku.

**Postup.** Předá formátovaný text Write-Host.

**Vedlejší účinky.** Výstup do konzole hostitele.

**Chyby a meze.** Vlastní zachycení chyby výstupu není. Neprokazuje úspěch popisované operace.

**Volající.** Skriptové brány, diagnostika, archivace; callback výpisu verze a další pomocníci.

**Čas a souběh.** Synchronní výpis, bez hodin, zámku nebo uloženého stavu.

## `Head`

Identita `SYMBOL-3d108118a391e957`. Řádky 136–136 (HEAD `b035f4456`). Původní kvalifikace: `Head`.

**Účel.** Oddělí další fázi buildu viditelným nadpisem.

**Vstupy a jednotky.** Hodnota t, implicitně text.

**Výsledek.** Prázdný řádek a tyrkysový nadpis ===.

**Postup.** Dvakrát zavolá Write-Host.

**Vedlejší účinky.** Konzole; žádný krok sestavení nespouští.

**Chyby a meze.** Výpis nemá vlastní catch a není stavem testů.

**Volající.** Skriptový orchestrátor před branami/prostředím/Flutter/evidencí/historií.

**Čas a souběh.** Synchronní, bez trvalého stavu.

## `Ok`

Identita `SYMBOL-d510210367ef826b`. Řádky 137–137 (HEAD `b035f4456`). Původní kvalifikace: `Ok`.

**Účel.** Označí konkrétní oznámený dílčí výsledek zeleným řádkem.

**Vstupy a jednotky.** t bez validační smlouvy.

**Výsledek.** Hostitelský text OK.

**Postup.** Pouze Write-Host s Green; podmínku pravdivosti vyhodnocuje volající.

**Vedlejší účinky.** Konzolová barva a text.

**Chyby a meze.** Zelený řádek neověřuje sám soubor, podpis ani instalaci.

**Volající.** Brány, Step a archivace.

**Čas a souběh.** Synchronní, bez vlastních časových pravidel.

## `Warn`

Identita `SYMBOL-c169c9016df3fad2`. Řádky 138–138 (HEAD `b035f4456`). Původní kvalifikace: `Warn`.

**Účel.** Vypíše nezastavující varovný řádek.

**Vstupy a jednotky.** t, libovolný interpolovaný text.

**Výsledek.** Žlutý hostitelský řádek !!.

**Postup.** Deleguje Write-Host s Yellow.

**Vedlejší účinky.** Pouze konzole; nemění exit ani seznam varování.

**Chyby a meze.** Samotné Warn běh neukončuje; pokračování/Die určuje volající.

**Volající.** Brány, chybové větve, ForkWarn a evidence.

**Čas a souběh.** Synchronní; žádná deduplikace.

## `Restore-OneDrive`

Identita `SYMBOL-fbcc50dfee15c36a`.

**Stav:** Odstraněná funkce. Současný wrapper ji nedefinuje ani nevolá a neudržuje její procesní stav. Obnovu OneDrive nelze tímto rozhraním vyvolat. Stabilní identita a nadpis zachovávají dohledatelnost starších odkazů; neoznačují dostupnou součást buildu.

Aktuální `Die` vypíše důvod zastavení a končí 1. Příprava prostředí dále může zasahovat do Java/Dart procesů prostřednictvím `Clean`, což je samostatný účinek a odstraněním této funkce se nemění.

## `Die`

Identita `SYMBOL-b7bc6a365b860081`. Aktuální funkce přijímá `Text:string` a volitelné `Jak:string[]`.

**Účel.** Vypíše důvod řízeného zastavení a ukončí skript kódem 1.

**Postup a výstup.** Vypíše prázdný řádek, červený `STOP` s textem, případně seznam kroků nápravy a další prázdný řádek; pak provede `exit 1`. Běžnému orchestrátoru se nevrací.

**Účinky a meze.** Mění konzolový výstup a ukončuje skript. OneDrive neobnovuje ani sama neprovádí úklid buildu. Vlastní catch nemá; nezachycená chyba z jiného místa sem není automaticky převedena.

**Volající a čas.** Volají ji řízené změnové a konfigurační brány, `Step` při nenulovém výsledku a kontroly výstupu. Tato synchronní větev sama nespouští časovač ani čekání. Při dokumentování nebyla vykonána.

## `Zapis-Evidenci`

Identita `SYMBOL-b4380072cac5c375`. Řádky 153–192 (HEAD `b035f4456`). Původní kvalifikace: `Zapis-Evidenci`.

**Účel.** Pokusí se appendovat jeden build řádek nebo novou hlavičku bez samostatného vytvářecího okna.

**Vstupy a jednotky.** Path:string, Hlavicka:string[], Radek:string; aktuální existence/citlivost souborové cesty.

**Výsledek.** True po dokončeném volání zápisu, False po pěti zachycených neúspěších.

**Postup.** Použije UTF8 bez BOM. Existující cestě AppendAllText přidá řádek s CRLF; nové WriteAllText uloží hlavičku i řádek najednou. Po chybě čeká a opakuje.

**Vedlejší účinky.** Zápis do evidence, případné její založení.

**Chyby a meze.** Catch zachytí chybu a nezastaví celý build. Neověřuje následným čtením obsah, neuzamyká souběžné zapisovatele ani nezajišťuje deduplikaci po nejasném částečném zápisu.

**Volající.** Skriptový konec APK po souborové identifikaci.

**Čas a souběh.** Nejvýše 5 pokusů; po každé chybě včetně poslední 400*i ms, celkem až 6 s čekání mimo trvání I/O.

## `Otisk-Z-Textu`

Identita `SYMBOL-b05f0a1e7f0c5d76`. Řádky 194–204 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Z-Textu`.

**Účel.** Zkrátí SHA256 UTF8 textu na osm hex znaků pro změnovou identitu.

**Vstupy a jednotky.** Text:string; žádný klíč ani náhodnost.

**Výsledek.** Osm velkých hex znaků, tedy 32 bitů z SHA256.

**Postup.** UTF8 bytes → SHA256Managed.ComputeHash → Dispose → hex bez pomlček → prvních 8.

**Vedlejší účinky.** Pouze dočasné paměťové kryptografické objekty.

**Chyby a meze.** Není plný integrity hash APK; chyby samotného výpočtu nezachytává.

**Volající.** Otisk-Zdroju po sestavení seřazených řádků cesta+hash.

**Čas a souběh.** Deterministický synchronní výpočet bez solení a bez zámku.

## `Otisk-Zdroju`

Identita `SYMBOL-09bbdf5cfa5af8b8`. Řádky 206–287 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Zdroju`.

**Účel.** Vytvoří krátký otisk vybraného diskového vstupu APK se známými výjimkami a stopou nečitelných souborů.

**Vstupy a jednotky.** Koren:string; Soubory/Slozky:string[]; souborový systém, globální OtiskNecitelne, přesné blacklisty adresářů a jmen.

**Výsledek.** Osm hex znaků; prázdno při žádné položce nebo zachycené vnější chybě.

**Postup.** Resolve kořen, přidá existující top soubory a rekurzivně Force soubory složek. Vyřadí build/cache/IDE a klíčové/konfigurační vzory. Pro každý ponechaný soubor dvakrát zkusí Get-FileHash; poté místo hash uloží ERR a zvýší čítač. Normalizované lowercase cesty+hash se seřadí a zkrátí přes Otisk-Z-Textu.

**Vedlejší účinky.** Čtení souborů, 250 ms retry a změna script čítače.

**Chyby a meze.** Na rozdíl od obecné části komentáře může nečitelný jednotlivý soubor stále dát neprázdný otisk s ERR. Chybějící požadovaný soubor/složka se může přeskočit. Není snapshot po celou dobu buildu ani úplná identita SDK/podpisu/prostředí;32bitový prefix může kolidovat.

**Volající.** G5b před opakovaným buildem a znovu evidence po Flutter buildu; vstupy pubspec*,l10n.yaml,lib/assets/third_party/android.

**Čas a souběh.** Synchronní, bez zmrazení zdrojů či zámku; čítač se mezi předběžným a následným voláním neresetuje.

## `Evidence-PosledniRadek`

Identita `SYMBOL-559353339593770b`. Řádky 289–303 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Zdroju.Evidence-PosledniRadek`.

**Účel.** Vybere poslední evidenční řádek přesně zadaného čísla APK včetně buildu.

**Vstupy a jednotky.** Path:string, Verze:string; obsah souboru čtený Get-Content.

**Výsledek.** Poslední matching řádek nebo prázdný string.

**Postup.** Chybějící cesta vrátí prázdno. Escapuje Verze pro regex a při každé shodě bold verze mezi pipes přepíše posledni.

**Vedlejší účinky.** Čtení evidence, bez zápisu.

**Chyby a meze.** Chyby čtení nemají lokální catch. Poslední řádek nemá hash → pozdější Otisk-Z-Radku vrátí prázdno; nehledá se starší řádek s hashem.

**Volající.** G5b; klasifikace posledního changelog bloku proti tomu, co bylo postaveno.

**Čas a souběh.** Textové pořadí souboru, nikoli třídění podle data.

## `Otisk-Z-Radku`

Identita `SYMBOL-6f060721fe195709`. Řádky 305–317 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Zdroju.Evidence-PosledniRadek.Otisk-Z-Radku`.

**Účel.** Vytáhne osmiznakový zdrojový otisk z poznámky jedné evidenční řádky.

**Vstupy a jednotky.** Radek:string nebo prázdno.

**Výsledek.** Osm uppercase hex znaků nebo prázdno.

**Postup.** Při neprázdném vstupu hledá všechny výskyty otisk+whitespace+8hex (`[regex]::Matches`, s rozlišením velikosti písmen u slova `otisk`) a vrátí poslední zachycenou hodnotu velkými písmeny (DD2-A1, 6. 11. 2026: řádek po G5b nese starý i nový otisk).

**Vedlejší účinky.** Bez zápisu; regex v lokálním scope používá Matches.

**Chyby a meze.** Nevaliduje celý řádek, datum, podpis ani identitu APK a nevyžaduje konec osmiznakové sekvence jako celý token.

**Volající.** Rozhodni-StejneCislo.

**Čas a souběh.** Synchronní čistě textová logika.

## `Rozhodni-StejneCislo`

Identita `SYMBOL-58140abce571fba3`. Řádky 319–338 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Zdroju.Rozhodni-StejneCislo`.

**Účel.** Rozliší dosud nepostavené číslo, shodný obsah, změnu a neznámý otisk G5b.

**Vstupy a jednotky.** RadekMin:string a OtiskTed:string; původní hash přes Otisk-Z-Radku.

**Výsledek.** PSCustomObject Stav/OtiskMin/OtiskTed; Stav ticho,shoda,zmena,nevime.

**Postup.** Bez řádku ticho; s oběma neprázdnými equal hash shoda; s oběma unequal zmena; jinak nevime.

**Vedlejší účinky.** Žádný souborový/procesní účinek; rozhodnutí o zastavení dělá volající.

**Chyby a meze.** Nezvedá verzi a neaplikuje StejneCislo. Platnost nynějšího hashe sám nevaliduje.

**Volající.** G5b v hlavním skriptu.

**Čas a souběh.** Synchronní deterministická větev; běh zde nebyl proveden.

## `Vytah-Changelogu`

Identita `SYMBOL-2377d9327c077a29`. Řádky 344–361 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Zdroju.Rozhodni-StejneCislo.Vytah-Changelogu`.

**Účel.** Vyjme konkrétní vydaný changelog blok do README archivovaného APK.

**Vstupy a jednotky.** Text:string, Verze:string včetně +N.

**Výsledek.** Vybraný blok s posunutými podnadpisy nebo prázdno.

**Postup.** Regex hledá od přesného nadpisu ##[verze] po další ##[ nebo konec; trimuje konec a nadpisy úrovně 2–5 posune o jednu úroveň.

**Vedlejší účinky.** Pouze textový výsledek.

**Chyby a meze.** Chybějící blok není automaticky chyba buildu; volající zapíše nevíme. Výňatek je stav při buildu, ne dnešní stav vydání.

**Volající.** Vytváření README v APK - history.

**Čas a souběh.** Bez hodin; význam závisí na okamžiku přečtení changelogu.

## `Slozka-Historie`

Identita `SYMBOL-e9cfef7699fa305b`. Řádky 363–383 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Zdroju.Slozka-Historie`.

**Účel.** Najde momentálně neexistující cílovou cestu pro nový archiv APK.

**Vstupy a jednotky.** Koren,Verze,Arch:string; Cas:datetime; aktuální Test-Path.

**Výsledek.** Kandidátní cesta, nezaložená touto funkcí.

**Postup.** Zkusí samotnou verzi, poté verze_arch_yyyy-MM-dd_HHmm a od 2 doplňuje suffix, dokud cesta existuje.

**Vedlejší účinky.** Čte existenci cest; nic nevytváří.

**Chyby a meze.** Bez lokálního catch a bez atomické rezervace. Současný druhý proces může stejnou cestu obsadit mezi návratem a Directory.CreateDirectory.

**Volající.** Archivace po evidenci; následný Copy používá overwrite=false.

**Čas a souběh.** Minutová přesnost názvu, dodatečné celé číselné suffixy, bez zámku.

## `Git-Info`

Identita `SYMBOL-cf127ecb37d8084b`. Řádky 385–418 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Zdroju.Git-Info`.

**Účel.** Získá best-effort commit, větev a počet změněných tracked řádků pro archivní README.

**Vstupy a jednotky.** Repo:string, Git dostupný přes Get-Command a pracovní strom.

**Výsledek.** PSCustomObject Commit/Vetev prázdné při neznámu, Zmenenych=-1 nebo počet status řádků, ZmenenychMobile=-1 nebo počet status řádků jen pro `mobile/` a Radky = samotné řádky `status --porcelain`.

**Postup.** Čtyři read-only Git dotazy (druhý `status` jen `-- mobile`); každý výsledek uzná jen po exit 0. Status používá --no-optional-locks a --untracked-files=no. Výjimku spolkne, preference obnoví ve finally.

**Vedlejší účinky.** Externí Git dotazy a dočasná změna ErrorActionPreference; žádný commit/push.

**Chyby a meze.** Nevidí untracked soubory;0 tracked změn není doklad, že se APK rovná čistému commitu. Částečně známá pole mohou zůstat.

**Současný kód** (HEAD `b035f4456`): O tom, zda APK odpovídá commitu, rozhoduje jen `ZmenenychMobile` (K-ZR-2); změny mimo `mobile/` jsou v README jen poznámkou s počtem. `Radky` předává rozpad změn funkci `Rozpad-Zmen` (K-Z146-1).

**Volající.** Evidence po buildu; sestavování textu README.

**Čas a souběh.** Sekvenční dotazy nejsou atomický Git/filesystem snapshot.

## `Rozpad-Zmen`

Identita `SYMBOL-e67a7b2a2fe90a3e`. Řádky 420–473 (HEAD `b035f4456`). Nová identita z 13. 11. 2026, bez původní kvalifikace.

**Účel.** Z řádků git status sestaví rozpad změněných sledovaných souborů pro README archivu v APK - history (K-Z146-1): kolik změn je v které složce a které patří do otisku zdrojů.

**Vstupy a jednotky.** Radky:string[] = řádky `git status --porcelain --untracked-files=no` (z Git-Info); OtiskSoubory:string[] = cesty relativní k `mobile/`; OtiskSlozky:string[] = první složky pod `mobile/`.

**Výsledek.** PSCustomObject Text, VOtisku (seřazené cesty v otisku) a Celkem (počet řádků). Bez platného řádku: Text `zadne zmenene sledovane soubory`, VOtisku `@()` a Celkem 0.

**Postup.** Řádky kratší než 4 znaky přeskočí. Cesta je text od 4. znaku; u přejmenování (`' -> '`) bere nové jméno, ořízne mezery a uvozovky a `\` nahradí `/`. Počítá změny podle první složky (`(koren)` pro soubor v kořeni). Do otisku zařadí jen cesty pod `mobile/`, které nemají mezilehlou složku `build`, `.gradle`, `.dart_tool`, `.idea`, `.kotlin` ani `ephemeral` a jejichž cesta v `mobile/` je v OtiskSoubory, nebo (je-li hlubší) první složka v OtiskSlozky. Text tvoří dvojice `složka: počet` seřazené a spojené čárkou, dále `; z toho v otisku zdroju: N` a v závorce nejvýš 20 jmen v backticku, zbytek jako `' ... a dalsich N'`.

**Vedlejší účinky.** Čistá funkce: nespouští git a nečte ani nepíše soubory; jen vrací objekt.

**Chyby a meze.** Escapované znaky Gitu uvnitř uvozovek nedekóduje, uvozovky jen odstraní. U přejmenování počítá jen nové jméno. Vyloučené složky hledá jen v mezilehlých částech cesty, ne v názvu souboru. Rozpad neříká, zda se změněný soubor do APK skutečně dostal.

**Volající.** Sestavení README archivu po buildu (ř. 1965), jen když Git-Info zjistil Zmenenych ≥ 0; jinak README uvede `nevime (git status se nepodarilo precist)`.

**Čas a souběh.** Deterministická synchronní funkce nad snímkem řádků z Git-Info; stav pracovního stromu se mezitím může změnit.

**Příklad a kontrola (NOT_EXECUTED):** Řádky ` M docs/a.md` a ` M mobile/lib/y.dart` s `OtiskSlozky` obsahujícím `lib` dají Text „docs: 1, mobile: 1; z toho v otisku zdroju: 1“ s cestou `mobile/lib/y.dart` a `Celkem` 2.

## `Sdk-Z-LocalProperties`

Identita `SYMBOL-ff9887483f7bcb94`. Řádky 483–496 (HEAD `b035f4456`). Nová identita z 13. 11. 2026, bez původní kvalifikace.

**Účel.** Přečte kořen Android SDK z řádku `sdk.dir` v `mobile\android\local.properties`, aby brána G7 našla aapt2 i v SDK, které používá Flutter/Gradle (K6-8).

**Vstupy a jednotky.** Cesta:string k souboru properties; caller předává `Join-Path $MobileDir 'android\local.properties'`. Může být prázdná nebo neexistující.

**Výsledek.** String: hodnota prvního řádku `sdk.dir` (za `=` nebo `:`, bez okolních mezer, zpětné lomítko před znakem odstraněno, tedy `\:` → `:` a `\\` → `\`), jinak prázdný String.

**Postup.** Prázdná cesta nebo neexistující soubor vrátí `''`. Jinak čte řádky přes Get-Content a vrátí první řádek, který odpovídá `^\s*sdk\.dir\s*[=:]\s*(.*?)\s*$`, po náhradě `'\\(.)'` → `'$1'`. Bez shody vrátí `''`.

**Vedlejší účinky.** Čte jen zadaný soubor; nic nevypisuje ani nezapisuje. Soubor s podpisovým klíčem nečte.

**Chyby a meze.** Chybu čtení tlumí SilentlyContinue a vrátí `''`. Neověřuje, že cesta existuje nebo obsahuje build-tools. Z rysů Java properties řeší jen zpětné lomítko před znakem (ne pokračovací řádky ani `\uXXXX`). Zakomentovaný řádek `#sdk.dir=` neodpovídá.

**Volající.** Příprava brány G7 (ř. 1361): výsledek přidá do seznamu kořenů za ANDROID_HOME a ANDROID_SDK_ROOT a před `LOCALAPPDATA\Android\Sdk`; prázdný kořen Najdi-Aapt2 přeskočí. Hláška při nenalezeném aapt2 (ř. 1367) tento zdroj jmenuje.

**Čas a souběh.** Synchronní čtení bez zámku; obsah souboru se může po přečtení změnit.

**Příklad a kontrola (NOT_EXECUTED):** Řádek `sdk.dir=C\:\\Android\\Sdk` dá `C:\Android\Sdk`. Bez souboru nebo bez řádku `sdk.dir` vrátí prázdný řetězec.

## `Najdi-Shrnuti`

Identita `SYMBOL-4f662d87baa3b88e`. Řádky 609–625 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Zdroju.Git-Info.Najdi-Shrnuti`.

**Účel.** Vybere poslední krátké shrnutí z uloženého výstupu kroku.

**Vstupy a jednotky.** Soubor:string, případně prázdno; text logu.

**Výsledek.** Poslední matching trim řádek, nejvýše 200 znaků plus..., nebo prázdno.

**Postup.** Chybějící soubor vrátí prázdno; prochází Get-Content a pamatuje poslední řádek s issues/tests/Built vzorem, pak zkrátí.

**Vedlejší účinky.** Čtení lokálního build logu.

**Chyby a meze.** Chybu čtení zachytí a vrátí prázdno. Regex není ověření počtu úspěšných testů nebo APK; bez Tise nebývá log předán.

**Volající.** Step zapisující VysledkyKroku.

**Čas a souběh.** Řídí se pořadím řádků, ne nezávislou telemetrií.

## `Zapis-Ocasek`

Identita `SYMBOL-7f511eee7413125a`. Řádky 667–675 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Zdroju.Git-Info.Najdi-Shrnuti.Zapis-Ocasek`.

**Účel.** Po selhání kroku zobrazí závěr jeho uloženého výstupu.

**Vstupy a jednotky.** Soubor:string; Radku:int default 60; souborová cesta.

**Výsledek.** Hostitelské řádky a cesta k úplnému logu, žádný datový návrat.

**Postup.** Pokud cesta existuje, vypíše nadpis, Get-Content -Tail a každý řádek odsazeně, pak cestu.

**Vedlejší účinky.** Čtení logu a konzole.

**Chyby a meze.** Vlastní catch/validace záporného Radku není. Nezajišťuje sanitizaci a neprokazuje, že log obsahuje celý nativní výpis.

**Volající.** Step při nenulovém native exit v režimu Tise.

**Čas a souběh.** Synchronní výpis; zobrazovaný úsek je výslovně omezený.

## `Step`

Identita `SYMBOL-005736f984717d94`. Řádky 677–749 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Zdroju.Git-Info.Najdi-Shrnuti.Zapis-Ocasek.Step`.

**Účel.** Provede jeden předaný Flutter krok, zaznamená jeho délku a zastaví při nenulovém LASTEXITCODE.

**Vstupy a jednotky.** Nazev:string, Prikaz:scriptblock, KdyzSpadne:string[], Ocekavani:string; script Tise/LogDir/KrokCislo/VysledkyKroku/ShrnutiVzory, native LASTEXITCODE.

**Výsledek.** Záznam Nazev/Sekund/Shrnuti ve script seznamu; bez běžného datového návratu; při chybě Die exit 1.

**Postup.** Vypíše název/očekávání, dočasně nastaví Continue. Tise založí log a sloučí stdout/stderr přes Tee+filtr, jinak blok přímo vykoná. Finally vrátí preferenci. Poté čte LASTEXITCODE, zaokrouhlí sekundy, při nonzero vypíše ocas a Die, jinak uloží shrnutí a Ok.

**Vedlejší účinky.** Vykonává předaný blok, vytváří log/adresář a mění script čítače; v normálním produktu skutečný build/test. V tomto přezkumu nevykonáno.

**Chyby a meze.** Úspěch je založen na native LASTEXITCODE, nikoli stderr či integritě artefaktu. Libovolná PowerShell výjimka/chybějící nástroj nemá vlastní jednotnou catch normalizaci; nepředstíráme otestované chování těchto selhání. Log/IO chyba může přerušit cestu mimo Die.

**Volající.** Šest syntaktických předaných bloků, z nichž jedna ze dvou architektur dává v běžném průchodu pět Flutter kroků.

**Čas a souběh.** Délka wall-clock zaokrouhlená na sekundy. Tise tep reaguje jen na příchod řádku, není samostatný timer ani timeout.

## `ForkWarn`

Identita `SYMBOL-ab52a95541685e5e`. Řádky 1228–1228 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Zdroju.ForkWarn`.

**Účel.** Zachová konkrétní varování health forku pro pozdější evidenci a současně je zobrazí.

**Vstupy a jednotky.** t; již vytvořený script:ForkWarnings List[string].

**Výsledek.** Přidaná položka a žlutý konzolový výpis.

**Postup.** List.Add(t), potom Warn(t).

**Vedlejší účinky.** Změní seznam v paměti skriptu.

**Chyby a meze.** Sám build neukončuje. Seznam potřebuje inicializaci; bez deduplikace či vlastní catch.

**Volající.** G6 kontrola zdrojového forku a post-pub-get ověření locku.

**Čas a souběh.** Pořadí přidávání zachováno; souhrn před pub-get nemusí zahrnovat pozdější varování locku.

## `Otisk-Zdroju.@ForEach-Object:collectSourceFiles`

Identita `SYMBOL-6300ed20ad808d54`. Řádky 241–241 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Zdroju.@ForEach-Object:collectSourceFiles`.

**Účel.** Přidá úplnou cestu každého rekurzivně nalezeného souboru do seznamu kandidátů otisku.

**Vstupy a jednotky.** Aktuální FileInfo v $_; sdílený List[string] vsechny.

**Výsledek.** Mutovaný seznam cest; vlastní datový výstup se nepoužívá.

**Postup.** Zavolá vsechny.Add($_.FullName).

**Vedlejší účinky.** Mění paměťový seznam uvnitř Otisk-Zdroju.

**Chyby a meze.** Nefiltruje klíče/cache; pozdější část vlastní funkce teprve uplatní výjimky a hash retry.

**Volající.** Get-ChildItem v Otisk-Zdroju.

**Čas a souběh.** Jednou pro každý emitovaný soubor, bez paralelního parametru a bez snapshotu FS.

## `Zapis-Ocasek.@ForEach-Object:printLogTail`

Identita `SYMBOL-076635008b156e15`. Řádky 672–672 (HEAD `b035f4456`). Původní kvalifikace: `Zapis-Ocasek.@ForEach-Object:printLogTail`.

**Účel.** Vypíše jeden řádek ocásku chybového build logu.

**Vstupy a jednotky.** $_ z Get-Content -Tail Radku; text může být libovolný.

**Výsledek.** Write-Host řádek s předponou |.

**Postup.** Interpoluje položku a vypíše.

**Vedlejší účinky.** Konzole, bez změny původního logu.

**Chyby a meze.** Nerediguje obsah a nevyhodnocuje úspěch či exit; chybu čtení řeší vlastník jen svými podmínkami, nikoli tento callback.

**Volající.** Zapis-Ocasek, nepřímý Step v režimu Tise při nenulovém exit.

**Čas a souběh.** Synchronní podle pořadí ocásku; Radku výchozí 60 ve vlastníkovi.

## `Step.@ForEach-Object:summarizeStepOutput`

Identita `SYMBOL-ad89e057a877eec2`. Řádky 721–735 (HEAD `b035f4456`). Původní kvalifikace: `Step.@ForEach-Object:summarizeStepOutput`.

**Účel.** Propustí rozpoznaný souhrnný řádek; u jiných příchozích řádků případně vypíše časový tep.

**Vstupy a jednotky.** $_ z Tee-Object; ShrnutiVzory, TepPosledni a lokální t0.

**Výsledek.** Hostitelský rozpoznaný text nebo ... bezi N s; většinou nic.

**Postup.** Převede řádek na string, první shodný regex vypíše a přeruší hledání. Jen při neshodě a rozdílu &gt;=30 s aktualizuje TepPosledni a vypíše zaokrouhlené sekundy od t0.

**Vedlejší účinky.** Konzole a script:TepPosledni. Kompletní sloučený proud před filtrem ukládá Tee-Object.

**Chyby a meze.** Není časovač: bez příchozího řádku se nespustí. Rozpoznané řádky neposouvají TepPosledni; tep nepotvrzuje postup kompilátoru.

**Volající.** Step: větev Tise; původní příkaz předán do Step.

**Čas a souběh.** Řádkově, Get-Date wall clock, limit 30 s pouze při dalším řádku; bez watchdogu či ukončení při tichu.

## `<script>.@Select-Object:formatWorkingSetMiB`

Identita `SYMBOL-0848e98568575e32`. Řádky 784–784 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@Select-Object:formatWorkingSetMiB`.

**Účel.** Spočítá zobrazenou pracovní sadu jednoho z největších procesů.

**Vstupy a jednotky.** $_ procesu s WS v bajtech.

**Výsledek.** Round(WS / 1MB) v celých MiB, sloupec pojmenovaný MB.

**Postup.** Dělí PowerShell konstantou 1MB=1048576 a zaokrouhlí bez číslic.

**Vedlejší účinky.** Žádná změna procesu; pouze vypočtená vlastnost Select-Object.

**Chyby a meze.** Working set může zahrnovat sdílené stránky; tento údaj se nepoužívá k součtu získatelné paměti.

**Volající.** Paměťová brána: osm největších WS po sestupném řazení.

**Čas a souběh.** Okamžitý stav procesu, nikoli maxima či trvalá rezervace.

## `<script>.@ForEach-Object:printMemoryTable`

Identita `SYMBOL-e0cdac4ab2923153`. Řádky 785–785 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@ForEach-Object:printMemoryTable`.

**Účel.** Vypíše textový řádek diagnostické tabulky procesů.

**Vstupy a jednotky.** $_ z Format-Table → Out-String → rozdělení newline.

**Výsledek.** Odsazený hostitelský text.

**Postup.** Write-Host s interpolací.

**Vedlejší účinky.** Konzole.

**Chyby a meze.** Nezavírá proces ani neuvolňuje paměť; není to samostatná měřicí sonda.

**Volající.** Paměťová brána při freeGb &lt; MinFreeGb.

**Čas a souběh.** Podle řádků vytvořené tabulky, bez dalších hodin.

## `<script>.@Where-Object:selectCivilianProcesses`

Identita `SYMBOL-2aed3c4a5ced85c7`. Řádky 802–802 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@Where-Object:selectCivilianProcesses`.

**Účel.** Vybere pojmenované běžné aplikace pro horní odhad paměti při jejich zavření.

**Vstupy a jednotky.** $_ procesu; hardcoded pole civilni.

**Výsledek.** Boolean členství Name v civilni.

**Postup.** PowerShell -contains nad názvem.

**Vedlejší účinky.** Žádné zastavení procesu; následný součet dělá hlavní skript.

**Chyby a meze.** Není úplný seznam bezpečně ukončitelných aplikací. Členství neprokazuje, že se veškerá PrivateMemorySize64 uvolní.

**Volající.** Get-Process při diagnostice nízké paměti.

**Čas a souběh.** Filtrace okamžitého seznamu, bez sledování vzniku/zániku procesů.

## `<script>.@ForEach-Object:printCurrentVersionCheck`

Identita `SYMBOL-ba380b66278543f7`. Řádky 911–911 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@ForEach-Object:printCurrentVersionCheck`.

**Účel.** Předá průběžný výstup externí kontroly CO BEZI běžnému výpisu.

**Vstupy a jednotky.** $_ z python/py check-co-bezi.py --repo RepoRoot --jen apk.

**Výsledek.** Hostitelský řádek přes Say.

**Postup.** String interpolace → Say.

**Vedlejší účinky.** Konzole; parser ani aplikaci tento callback neimportuje.

**Chyby a meze.** Nehodnotí řádek jako verdikt. Rozhoduje až hlavní skript podle LASTEXITCODE. Zde nebyl externí kontrolní skript spuštěn.

**Volající.** G4b potrubí kontroly CO BEZI.

**Čas a souběh.** Synchronní proud, native exit čten po dokončení.

## `<script>.@ForEach-Object:captureCompatibilityOutput`

Identita `SYMBOL-979880a3ef9a6c7a`. Řádky 983–983 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@ForEach-Object:captureCompatibilityOutput`.

**Účel.** Normalizuje sloučený stdout/stderr kompatibilitního kontrolního skriptu na řetězce.

**Vstupy a jednotky.** $_ z externího check-kompatibilita-apk.py.

**Výsledek.** String položka zachycená do kompatVypis.

**Postup.** Interpolací vytvoří text.

**Vedlejší účinky.** Pouze paměťový seznam výpisu; vlastní konzolový výpis provede pozdější smyčka.

**Chyby a meze.** Sám neparsuje @@ ani neprokazuje kompatibilitu. Interpretace markerů a nenulového exit je v hlavním skriptu.

**Volající.** G4c, pokud není BezKompatibility.

**Čas a souběh.** Pořadí sloučeného proudu; bez runtime provedení v tomto scope.

## `<script>.@Where-Object:selectUnreleasedChanges`

Identita `SYMBOL-4cbd85389c7ff1da`. Řádky 1042–1044 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@Where-Object:selectUnreleasedChanges`.

**Účel.** Rozpozná neprázdné odrážky a podnadpisy v zachyceném bloku Nevydano.

**Vstupy a jednotky.** $_ textového řádku už vybraného bloku changelogu.

**Výsledek.** Boolean shody alespoň jednoho ze dvou regexů.

**Postup.** Propustí začátek s -,*,+ a alespoň jedním ne-whitespace znakem za mezerou nebo s &gt;=3 znaky # a textem.

**Vedlejší účinky.** Žádný zápis changelogu.

**Chyby a meze.** Volný prose text bez těchto začátků se nepočítá; nejde o úplný Markdown parser. Nadřazený regex navíc potřebuje další ##[ blok jako konec.

**Volající.** G5 před rozhodnutím Force nebo Die.

**Čas a souběh.** Čistě textová filtrace; datum/verzi sám neporovnává.

## `<script>.@ForEach-Object:captureOneDriveCommand`

Identita `SYMBOL-329d67b5dd2c3ac5`.

**Stav:** Odstraněný callback. Současný wrapper nečte příkazové řádky procesů OneDrive a tuto projekci neobsahuje. Stabilní identita a nadpis zůstávají pro dohledání existujících odkazů, nikoli pro spuštění operace. Neexistuje současný vstup ani volající této jednotky.

## `<script>.@Where-Object:keepOneDriveCommands`

Identita `SYMBOL-47a76df364917b07`.

**Stav:** Odstraněný callback. Současný wrapper nefiltruje zachycené příkazové řádky OneDrive a nevede obnovovací seznam. Stabilní identita a nadpis zůstávají pro dohledání existujících odkazů; callback již není volán.

## `<script>.@Step:runFlutterPubGet`

Identita `SYMBOL-ca11675d8223cce4`. Řádky 1475–1475 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@Step:runFlutterPubGet`.

**Účel.** Spustí obnovu Flutter závislostí v kroku obalu.

**Vstupy a jednotky.** Procesní prostředí a pracovní adresář mobile nastavený hlavním skriptem.

**Výsledek.** Native výstup a exit příkazu flutter pub get.

**Postup.** Přímo zavolá flutter pub get; I/O a výsledek vyhodnotí Step.

**Vedlejší účinky.** Změny pracovní závislostní/cache struktury; konkrétní rozsah určuje Flutter.

**Chyby a meze.** Není čistě čtecí operace. Zde se blok neprovedl. Step nemá vlastní timeout ani simulovaně ověřený překlad chyb PS na exit.

**Volající.** Step po přípravě prostředí.

**Čas a souběh.** Sekvenční první Flutter krok; může zahrnout generování dle pubspec.

## `<script>.@Step:runFlutterL10n`

Identita `SYMBOL-31ffc58d97d2043e`. Řádky 1501–1501 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@Step:runFlutterL10n`.

**Účel.** Výslovně vygeneruje lokalizace po pub get.

**Vstupy a jednotky.** Flutter/l10n předpis a pracovní adresář mobile.

**Výsledek.** Native výstup/exit flutter gen-l10n.

**Postup.** Přímo volá flutter gen-l10n.

**Vedlejší účinky.** Generované soubory dle projektu, nikoli změna veřejné dokumentace.

**Chyby a meze.** Nový úspěšný běh není doložen; případný native nenulový exit zastaví Step.

**Volající.** Druhý syntaktický Flutter krok ve Step.

**Čas a souběh.** Sekvenčně po pub get, před analyze.

## `<script>.@Step:runFlutterAnalyze`

Identita `SYMBOL-26ce20a425dd7198`. Řádky 1575–1575 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@Step:runFlutterAnalyze`.

**Účel.** Spustí statickou analýzu mobilního projektu.

**Vstupy a jednotky.** Pracovní adresář mobile a dostupné Flutter závislosti.

**Výsledek.** Výstup/exit flutter analyze.

**Postup.** Přímé native volání v předaném scriptblocku.

**Vedlejší účinky.** Nástrojový běh a jeho výstup; při Tise log přes Step.

**Chyby a meze.** Nepotvrzuje zařízení, podpis ani klinické chování. Vlastní ticho neznamená timeout; zde nebylo spuštěno.

**Volající.** Step po gen-l10n.

**Čas a souběh.** Sekvenčně; výstraha očekávaného ticha ve Step není nezávislý tep.

## `<script>.@Step:runFlutterTests`

Identita `SYMBOL-9b3ea0381ae5fded`. Řádky 1580–1580 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@Step:runFlutterTests`.

**Účel.** Předá mobilní testovou sadu Flutteru s omezením souběhu na dva.

**Vstupy a jednotky.** mobile projekt a jeho aktuální testy/prostředí.

**Výsledek.** Výstup a exit flutter test --concurrency=2.

**Postup.** Přímé volání; následný Step interpretuje exit.

**Vedlejší účinky.** Běh testů může psát nástrojové artefakty.

**Chyby a meze.** Příkaz v kódu není novým výsledkem testů. V tomto přezkumu 0 appcases a žádné replay starých sad.

**Volající.** Step po analyze a před variantou APK.

**Čas a souběh.** Limit 2 se týká Flutter test concurrency, nikoli celého počítače či izolace systému.

## `<script>.@Step:runArm64Release`

Identita `SYMBOL-bd057e5fab3ed0a2`. Řádky 1696–1698 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@Step:runArm64Release`.

**Účel.** Přeloží release APK omezené na Android arm64.

**Vstupy a jednotky.** Přepínač Arm64; Flutter projekt, Gradle a lokální podpisové nastavení obsluhované externím buildem.

**Výsledek.** Native výstup/exit a při úspěchu app-release.apk.

**Postup.** flutter build apk --release --target-platform android-arm64 `$GbDartDefine` (`--dart-define-from-file=` cesta ke `glucobite.config.json`).

**Vedlejší účinky.** Výstupní APK a build artefakty; reálné podepisování nebylo provedeno ani klíče čteny.

**Chyby a meze.** Použití na jiné ABI není doloženo. Blok neověřuje certifikát ani instalaci. Adresu serveru předává jen přes `--dart-define-from-file` z `glucobite.config.json` (ověřené branami před buildem).

**Volající.** Výlučná větev Step při Arm64.

**Čas a souběh.** Sekvenčně po testech; druhá univerzální větev se v témž průchodu nespustí.

## `<script>.@Step:runUniversalRelease`

Identita `SYMBOL-d01734f86bc36b1b`. Řádky 1707–1709 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@Step:runUniversalRelease`.

**Účel.** Přeloží běžné release APK bez explicitního omezení target-platform.

**Vstupy a jednotky.** Arm64=false; mobile projekt, Flutter/Gradle a lokální podpisová konfigurace.

**Výsledek.** Native výstup/exit a očekávané app-release.apk.

**Postup.** flutter build apk --release `$GbDartDefine` (`--dart-define-from-file=` cesta ke `glucobite.config.json`).

**Vedlejší účinky.** Build artefakty v mobile/build.

**Chyby a meze.** Není zde výpis ověřené sady ABI ani certifikátu; nepřisuzujeme podepsanému APK jinou identitu bez kontroly. Žádný nový build či instalace.

**Volající.** Výlučná else větev Step bez Arm64.

**Čas a souběh.** Sekvenčně po testech; jediný z obou release bloků na průchod.

## `build-apk.ps1::<script-entry>`

Identita `SYMBOL-c1ca2818bc742f28`. Řádky 1–2083 (HEAD `b035f4456`). Původní kvalifikace: `build-apk.ps1::<script-entry>`.

**Účel.** Orchestruje Windows sestavení Android APK přes brány verzí, podmínek a nástrojů a pokusí se zapsat evidenci i archiv.

**Vstupy a jednotky.** Clean/Arm64/Force/StejneCislo/BezKompatibility/Tise:switch (bez `SkipOneDrive`); MinFreeGb:int default 6 bez ValidateRange; aktuální repo/mobile soubory, CIM paměť, procesy, Flutter/Python/Git/Gradle a lokální podpisová konfigurace.

**Výsledek.** Očekávané mobile/build/app/outputs/flutter-apk/app-release.apk; konzole, případná evidence a historie. Die exit 1 u řízených stop; obecný úspěšný konec není potvrzením instalace ani garantovaného zápisu obou dokladů.

**Postup.** Inicializuje Stop a script stav; ověří RAM, shodu pubspec/AppBuildInfo, changelog, CO BEZI/G4c, Nevydano/G5b a diagnostiku health forku. Připraví procesy/cache, postupně pub get→gen-l10n→analyze→test concurrency 2→jednu release větev. Znovu otiskne zdroje, zjistí tracked Git stav, ověří existenci APK a vypočte plný SHA; append evidence a historie se zpracují samostatně.

**Vedlejší účinky.** Při Clean může ukončit všechny java/dart procesy; zastavit Gradle daemon; mazat konkrétní build/cache adresáře; mění procesní env a pracovní adresář bez celkového návratu; nástrojové/archivní zápisy.

**Chyby a meze.** Force obchází nízkou RAM a neprázdné Nevydano, nikoli G4c či G5b. G6 je varování. Evidence False/archiv catch nebrání konečnému HOTOVO. Otisky nejsou snapshot SDK/podpisu. Žádný klíč, skutečný build/test/instalace ani pacientská data nebyly otevřeny/provedeny.

**Současný kód** (HEAD `b035f4456`): Skript OneDrive nezastavuje ani neobnovuje (přesun projektu mimo OneDrive 2. 11. 2026). Přibyly brány K-A7-1 (hned po `flutter gen-l10n`, před `flutter analyze`: generovaný l10n shodný s repem), mezi testy a release buildem čtení `glucobite.config.json` s kontrolou adresy serveru (Q1/N1/N2/N7, BU-7) a BU-1 s `GB_MAJITEL_APP_ID` v `try`/`finally` (VR-10), a G7 (oprávnění APK: příprava před povinným blokem kroků, porovnání oprávnění hotového APK po buildu); release build dostává `--dart-define-from-file` s touto konfigurací. `Force` neobchází ani G7.

**Volající.** Přímé spuštění; skutečný obal scripts/gb.ps1:928–963, dispatch apk:1008. Deploy backend pouze vypisuje další kroky; CI mobile-analyze je samostatný předpis, tento obal nevolá.

**Čas a souběh.** Sekvenční hlavní průchod; script stav není sdíleně zamčen, souběžné buildy/evidence/historie nejsou atomické. Wall-clock délky a heartbeat podle příchozích řádků, bez celkového timeoutu.


