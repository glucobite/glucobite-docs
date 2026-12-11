# Reference veřejného skriptu sestav-hodinky.ps1

[Sestavení widgetu](../../instalace/garmin-widget.md) · [Sestavení ciferníku](../../instalace/garmin-cifernik.md) · [Autorský skript widgetu](../provoz/build-widget-skript.md) · [Autorský skript ciferníku](sestaveni-face.md) · [Reference](../README.md)

Tato stránka popisuje veřejný skript `scripts/sestav-hodinky.ps1` ve verzi 1.0.0 na HEAD `bee0ab97b` (SHA-256 obsahu `6e93eb606eee…`, poslední změna v commitu `bbb0de1f6` z 5. 11. 2026). Skript přeloží z kopie projektu widget i ciferník GlucoBite pro jeden model hodinek vlastním podpisovým klíčem a s vlastními ID aplikací. Projektový návod `docs/navody/hodinky-sestaveni/NAVOD.md` používá stejné kódy kroků `K1-NASTROJE` až `K8-HOTOVO`. Autorské skripty `build-widget.ps1` a `build-cifernik.ps1` jsou samostatná cesta a veřejný skript je nevolá; popisuje je [reference widgetu](../provoz/build-widget-skript.md) a [reference ciferníku](sestaveni-face.md).

Karty vznikly ručním čtením celého zdroje na HEAD. Skript, PowerShell, parser, Java, SDK, openssl ani simulátor se při dokumentování nespouštěly. Stránka má 31 karet: hlavní tok skriptu a 30 pojmenovaných funkcí v pořadí zdroje. Anonymní bloky `ForEach-Object` a `Where-Object` nemají vlastní identitu; popisuje je karta funkce, ve které leží.

**Časová osa.** Skript je v repozitáři od 30. 10. 2026 (commit `62c833825`). Projektové doklady uvádějí dva běhy, oba pro model `fenix9pro43mm`: průchod K1–K8 z 30. 10. 2026 se zkušebním serverem Zkušebny a SDK 9.2.0 (hlavička návodu) a zkoušku od nuly ve virtuálním počítači 13. 11. 2026, která přeložila widget 1.31.0 a ciferník 0.3.0 ([postup widgetu](../../instalace/garmin-widget.md)). Nahrání do skutečných hodinek tímto skriptem podle návodu zatím nikdo neověřil. Widget 1.30.1 a ciferník 0.2.1, které majitel hlásil na vívoactive 6 od 26. 10. 2026, sestavily autorské skripty, ne tento skript. Stejně tak widget 1.31.0 a ciferník 0.3.0, které projekt 17. 11. 2026 sestavil autorskými skripty (sedm modelů výchozí sady) a majitel je 18. 11. 2026 nahrál na tytéž hodinky. Cesta v telefonu, kterou skript vypisuje v kroku K8 (**Menu → Zdraví & wearables → Připojit hodinky Garmin** a tlačítko **Spárovat**), je v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v kódu repozitáře.

**Modely.** Skript přijme kterýkoli z 69 modelů, které shodně vyjmenovávají manifesty widgetu 1.31.0 a ciferníku 0.3.0, pokud je model stažený v SDK Manageru. ID pro build vede projektová matice `docs/MATICE-HODINEK-GARMIN.md` (stav 27. 10. 2026, ověřeno jen překladem a v simulátoru). Výchozí sadu sedmi modelů mají jen autorské skripty ([sestavení widgetu](../../instalace/garmin-widget.md)).

<a id="symbol-04e4283cee6a4659"></a>
## Hlavní tok skriptu

**ID:** `SYMBOL-04e4283cee6a4659` · **Zdroj:** `scripts/sestav-hodinky.ps1:1–825` (HEAD `bee0ab97b`)

```powershell
param([string]$Server, [string]$Model, [switch]$Zkusebna, [string]$Domov, [string]$Vystup,
      [switch]$Simulator, [switch]$BezPruzkumnika, [switch]$JenFunkce)
```

Provede veřejné sestavení widgetu a ciferníku pro jeden model hodinek v osmi krocích `K1-NASTROJE` až `K8-HOTOVO` (verze skriptu 1.0.0).

**Vstupy.** Parametry Server (adresa vlastního serveru), Model (ID modelu), Zkusebna (povolí jen adresu `http://127.0.0.1:18765` pro simulátor), Domov (výchozí `%USERPROFILE%\.glucobite-hodinky`, klíč a `nastaveni.json`), Vystup (výchozí `<repo>\hodinky-vystup`), Simulator, BezPruzkumnika a JenFunkce. Bez Server a Model se skript zeptá; Enter ponechá hodnotu uloženou v `nastaveni.json`. Dále čte manifesty a projekty `garmin-widget\GlucoBiteWidget` a `garmin-cifernik\GlucoBiteFace`.

**Výsledek.** Při úspěchu `GlucoBiteWidget-<model>.prg` a `GlucoBiteFace-<model>.prg` ve výstupní složce, `diagnostika.txt` a `exit 0`. Při chybě `exit 1` přes Die s diagnostikou.

**Postup.** S přepínačem JenFunkce po definici funkcí skončí (ř. 558, pro testy). K1: výstupní složka smí v repozitáři být jen `hodinky-vystup`; musí existovat manifest widgetu, šablona `GlucoBiteServer.mc.sablona` a manifest ciferníku; hledá Javu aspoň 17 (její složku přidá na začátek PATH v tomto okně), SDK, aspoň jedno stažené zařízení v `%APPDATA%\Garmin\ConnectIQ\Devices` a openssl. K2: načte `nastaveni.json`, získá a zkontroluje adresu serveru. K3: model musí být v manifestu widgetu i ciferníku a stažený v SDK; nabídku tvoří průnik manifestu widgetu a stažených zařízení. K4: zkontroluje cestu klíče, varuje před OneDrive a klíč najde nebo vyrobí. K5: zajistí vlastní ID widgetu a ciferníku a uloží nastavení (adresu Zkušebny neukládá). K6: založí pracovní složku `prace-glucobite-hodinky` se značkou `.glucobite-hodinky-prace` (cizí složku bez značky nemaže a zastaví), připraví kopie obou projektů, smaže staré PRG ve výstupu a přeloží widget a potom ciferník stejným klíčem. K7: změří paměť pozadí widgetu a nad 30 500 B nebo při neznámé hodnotě zastaví. K8: smaže pracovní složku, zapíše diagnostiku, vypíše cesty a postup nahrání a párování (u Zkušebny jen varování, že soubor nepatří do hodinek), volitelně spustí simulátor a otevře výstupní složku.

**Vedlejší účinky.** Zapisuje do složky Domov (klíč, `nastaveni.json`) a do výstupní složky (PRG, diagnostika, dočasná kopie projektu). Soubory projektu v repozitáři nemění, git ani server nevolá. Spouští Javu, openssl a překladač SDK, s přepínačem Simulator i simulátor a `monkeydo.bat`. Mění PATH a JAVA_TOOL_OPTIONS jen v procesu skriptu. Klíč majitele projektu nečte a cestu k němu odmítne.

**Chyby a meze.** Ošetřené chyby končí přes Die s kódem kroku. Neošetřená výjimka (například při kopírování nebo mazání v Priprav-Projekt v K6) ukončí skript bez Die, tedy bez rady a bez `diagnostika.txt`. Po chybě v K6 nebo K7 zůstane pracovní složka se značkou; smaže ji až další úspěšný běh. Skript sám nic nestahuje ani neodesílá; co dělají spuštěné nástroje SDK, dokumentace neověřovala. Nahrání do hodinek, párování a výběr ciferníku dělá člověk podle výpisu.

**Volající.** Člověk z kořene repozitáře, podle projektového návodu `powershell -ExecutionPolicy Bypass -File .\scripts\sestav-hodinky.ps1`. Testy načítají jen funkce přes JenFunkce.

**Kdy běží.** Jeden běh pro jeden model. Interaktivní dotazy v K2 a K3 blokují; bez konzole Zeptej vrátí `$null`; s hodnotou uloženou v `nastaveni.json` skript pokračuje s ní, bez ní zastaví s radou, jaký parametr zadat.

<a id="symbol-b8eafc0faf01422f"></a>
## `Krok`

**ID:** `SYMBOL-b8eafc0faf01422f` · **Zdroj:** `scripts/sestav-hodinky.ps1:116–120` (HEAD `bee0ab97b`)

```powershell
function Krok ($Kod, $Text)
```

Začne krok výpisu s kódem `K1` až `K8`.

**Vstupy.** Kod (kód kroku, například `K1-NASTROJE`) a Text (popis kroku).

**Výsledek.** Nic nevrací.

**Postup.** Uloží Kod do `$script:Stav.Krok`, vypíše prázdný řádek a azurový řádek `[Kod] Text`.

**Vedlejší účinky.** Mění sdílený stav `$script:Stav.Krok`; z něj berou kód kroku Die a diagnostika.

**Chyby a meze.** Kód kroku nekontroluje.

**Volající.** Hlavní tok na začátku kroků K1 až K8 (ř. 567, 620, 647, 676, 695, 716, 770 a 788).

**Kdy běží.** Osmkrát za úspěšný běh.

<a id="symbol-e4e1e9534de3b591"></a>
## `Ok`

**ID:** `SYMBOL-e4e1e9534de3b591` · **Zdroj:** `scripts/sestav-hodinky.ps1:121` (HEAD `bee0ab97b`)

```powershell
function Ok   ($t)
```

Vypíše zelený řádek s předponou OK.

**Vstupy.** t: text zprávy.

**Výsledek.** Nic nevrací.

**Postup.** `Write-Host` s předponou dvou mezer a OK, zeleně.

**Vedlejší účinky.** Jen výstup do konzole; do diagnostiky se nezapisuje.

**Chyby a meze.** Sama nic nepotvrzuje; význam řádku dává podmínka volajícího.

**Volající.** Hlavní tok po splněné kontrole v každém kroku.

**Kdy běží.** Libovolně často.

<a id="symbol-ca6bdf11dd302554"></a>
## `Warn`

**ID:** `SYMBOL-ca6bdf11dd302554` · **Zdroj:** `scripts/sestav-hodinky.ps1:122` (HEAD `bee0ab97b`)

```powershell
function Warn ($t)
```

Vypíše žluté upozornění, které běh nezastaví.

**Vstupy.** t: text upozornění.

**Výsledek.** Nic nevrací.

**Postup.** `Write-Host` s předponou `!!`, žlutě.

**Vedlejší účinky.** Jen výstup do konzole.

**Chyby a meze.** Nevyvolá výjimku ani nezastaví běh.

**Volající.** Režim Zkušebna (ř. 637–638), klíč v OneDrive (ř. 680) a rada zálohovat nový klíč (ř. 686–687).

**Kdy běží.** Jen v uvedených větvích.

<a id="symbol-f778f4bc4decbd91"></a>
## `Say`

**ID:** `SYMBOL-f778f4bc4decbd91` · **Zdroj:** `scripts/sestav-hodinky.ps1:123` (HEAD `bee0ab97b`)

```powershell
function Say  ($t)
```

Vypíše odsazený řádek bez barvy.

**Vstupy.** t: text.

**Výsledek.** Nic nevrací.

**Postup.** `Write-Host` s odsazením pěti mezer.

**Vedlejší účinky.** Jen výstup do konzole.

**Chyby a meze.** Žádné vlastní.

**Volající.** Nabídka modelů v K3 (ř. 653–654), rada k ID v K5 (ř. 708), postup nahrání a párování v K8 (ř. 801–810) a spuštění simulátoru (ř. 817).

**Kdy běží.** Jen v uvedených větvích.

<a id="symbol-fdefc88514a143f8"></a>
## `Uklid-Java`

**ID:** `SYMBOL-fdefc88514a143f8` · **Zdroj:** `scripts/sestav-hodinky.ps1:125–129` (HEAD `bee0ab97b`)

```powershell
function Uklid-Java
```

Odstraní proměnnou JAVA_TOOL_OPTIONS z procesu skriptu, aby nastavení `-Xmx3g` pro překladač nezůstalo v okně a nerozbilo jiný build.

**Vstupy.** Žádné.

**Výsledek.** Nic nevrací.

**Postup.** `Remove-Item Env:JAVA_TOOL_OPTIONS` s potlačenou chybou.

**Vedlejší účinky.** Smaže proměnnou procesu, i když ji tam měl uživatel nastavenou už před spuštěním. Předchozí hodnotu neobnovuje a nic nevypisuje. Trvalé proměnné Windows nemění.

**Chyby a meze.** Chybu odstranění potlačí.

**Volající.** Die (ř. 142) a blok finally v Sestav-Prg (ř. 475).

**Kdy běží.** Po každém překladu a při každém zastavení.

<a id="symbol-b0c08f6111c54ebf"></a>
## `Die`

**ID:** `SYMBOL-b0c08f6111c54ebf` · **Zdroj:** `scripts/sestav-hodinky.ps1:131–150` (HEAD `bee0ab97b`)

```powershell
function Die
    param([string]$Text, [string[]]$Jak)
```

Zastaví skript s kódem kroku, radou a diagnostikou bez tajemství.

**Vstupy.** Text (důvod) a Jak (řádky rady, může být prázdné).

**Výsledek.** Nevrací se; ukončí skript s `exit 1`.

**Postup.** Vypíše červený řádek `STOP [kód kroku] Text` a pod nadpisem `Co s tim:` řádky Jak. Do `$script:Stav.Hlaska` uloží `STOP Text`, zavolá Uklid-Java a Zapis-Diagnostiku do `$script:DiagSlozka` s výsledkem `CHYBA` a posledními řádky překladače. Vypíše cestu k diagnostice (když vznikla), cestu k návodu s kódem kroku a radu vložit návod, výpis a diagnostiku do AI.

**Vedlejší účinky.** Zapíše `diagnostika.txt` a ukončí proces. Nemaže pracovní složku `prace-glucobite-hodinky`, uložené nastavení ani vyrobený klíč. Do kontroly výstupní složky v K1 (ř. 570–573) jde diagnostika do výchozí složky `hodinky-vystup`, potom do zvolené výstupní složky.

**Chyby a meze.** Když diagnostiku zapsat nejde, cestu jen nevypíše a skript stejně ukončí.

**Volající.** Hlavní tok na 27 místech v krocích K1 až K7.

**Kdy běží.** Nejvýš jednou; po ní běh končí.

<a id="symbol-61aa82f5720e0404"></a>
## `Zeptej`

**ID:** `SYMBOL-61aa82f5720e0404` · **Zdroj:** `scripts/sestav-hodinky.ps1:152–156` (HEAD `bee0ab97b`)

```powershell
function Zeptej ([string]$Otazka)
```

Zeptá se uživatele v konzoli.

**Vstupy.** Otazka: text výzvy.

**Výsledek.** Odpověď jako text, nebo `$null`, když `Read-Host` selže (například bez interaktivní konzole).

**Postup.** `Read-Host` v try/catch.

**Vedlejší účinky.** Čeká na vstup uživatele.

**Chyby a meze.** Chybu `Read-Host` převede na `$null`; volající pak použije hodnotu uloženou v `nastaveni.json`, a když žádná není, zastaví s radou, jaký parametr zadat.

**Volající.** Dotaz na adresu serveru v K2 (ř. 628–629) a na model v K3 (ř. 656–657).

**Kdy běží.** Jen když chybí parametr Server nebo Model.

<a id="symbol-aa12953f238ad8f1"></a>
## `Maskuj-Adresu`

**ID:** `SYMBOL-aa12953f238ad8f1` · **Zdroj:** `scripts/sestav-hodinky.ps1:159–171` (HEAD `bee0ab97b`)

```powershell
function Maskuj-Adresu ([string]$Url)
```

Zkrátí adresu serveru pro výpis tak, aby z ní nešla poznat doména.

**Vstupy.** Url: adresa serveru.

**Výsledek.** Text: `(nezadana)` pro prázdnou adresu, `(neplatny tvar - nezobrazuji)` pro adresu bez schématu a hostitele, adresu Zkušebny s poznámkou `(Zkusebna)`, jinak schéma, první znak hostitele, `***` a poslední část hostitele, například `https://g***.org`.

**Postup.** Regulárním výrazem vezme schéma a hostitele (bez portu, cesty a dotazu). Přesná adresa Zkušebny se vrátí celá. Hostitele rozdělí podle teček; poslední část připojí, jen když jsou části aspoň dvě a poslední není číslo.

**Vedlejší účinky.** Žádné.

**Chyby a meze.** U IP adresy zůstane jen první číslice a `***`. Port a cesta se ve výsledku neobjeví.

**Volající.** Maskuj-Text (ř. 180), řádek Server v diagnostice (ř. 536) a výpisy adresy v K2 (ř. 628, 641 a 643).

**Kdy běží.** Čistá funkce.

<a id="symbol-5ef94f5be3a68205"></a>
## `Maskuj-Text`

**ID:** `SYMBOL-5ef94f5be3a68205` · **Zdroj:** `scripts/sestav-hodinky.ps1:173–188` (HEAD `bee0ab97b`)

```powershell
function Maskuj-Text ([string]$Text, [string]$Url)
```

Odstraní z textu pro diagnostiku cestu profilu, jméno uživatele, adresu serveru a bloky podobné klíči.

**Vstupy.** Text (libovolný text) a Url (adresa serveru, může být prázdná).

**Výsledek.** Upravený text; pro `$null` prázdný text.

**Postup.** Postupně nahradí cestu profilu z proměnné USERPROFILE (bez ohledu na velikost písmen) textem `%USERPROFILE%` a jméno uživatele z proměnné USERNAME delší než dva znaky textem `<uzivatel>`. Celou adresu serveru a samotného hostitele (ne u Zkušebny) nahradí výsledkem Maskuj-Adresu. Blok PEM od `-----BEGIN` po `-----END` nebo do konce textu nahradí `<klic vynechan>` a souvislý úsek aspoň 120 znaků z písmen, číslic a `+/=` nahradí `<dlouhy blok vynechan>`.

**Vedlejší účinky.** Žádné.

**Chyby a meze.** Adresu a hostitele hledá s rozlišením velikosti písmen. Jméno uživatele kratší než tři znaky nemaskuje. Jiné cesty, e-maily ani krátké tajné hodnoty nepozná.

**Volající.** Zapis-Diagnostiku pro hlášku, Javu, openssl, soubory widgetu a ciferníku a řádky překladače (ř. 529–546).

**Kdy běží.** Čistá funkce.

<a id="symbol-a59433966c470abe"></a>
## `Test-AdresaServeru`

**ID:** `SYMBOL-a59433966c470abe` · **Zdroj:** `scripts/sestav-hodinky.ps1:191–211` (HEAD `bee0ab97b`)

```powershell
function Test-AdresaServeru ([string]$Url, [bool]$Zkusebna)
```

Zkontroluje adresu vlastního serveru, kterou widget dostane do pevného zdroje.

**Vstupy.** Url (oříznutá adresa) a Zkusebna (přepínač režimu Zkušebny).

**Výsledek.** Prázdný text = v pořádku, jinak česká chybová zpráva.

**Postup.** Prázdná adresa je chyba. Přesná adresa `http://127.0.0.1:18765` projde jen s přepínačem Zkusebna. Jinak musí mít tvar `https://` + hostitel z písmen, číslic, teček a pomlček (nezačíná ani nekončí tečkou či pomlčkou) + nepovinný port do pěti číslic, bez cesty a bez `/` na konci; schéma se porovnává s rozlišením velikosti písmen. Odmítne vzorovou adresu `https://glucobite.example`, hostitele `localhost`, `127.0.0.1` a `10.0.2.2` (s portem i bez) a část za `https://` delší než 60 znaků.

**Vedlejší účinky.** Žádné.

**Chyby a meze.** Dostupnost serveru, certifikát ani DNS neověřuje. Podle komentáře přebírá pravidla brány G1b z `build-widget.ps1`; úplnou shodu obou bran dokumentace neporovnávala.

**Volající.** K2 (ř. 634); chyba vede na Die.

**Kdy běží.** Jednou za běh.

<a id="symbol-cef4b53c9ee4d7b2"></a>
## `Nacti-Modely`

**ID:** `SYMBOL-cef4b53c9ee4d7b2` · **Zdroj:** `scripts/sestav-hodinky.ps1:213–217` (HEAD `bee0ab97b`)

```powershell
function Nacti-Modely ([string]$ManifestPath)
```

Přečte seznam podporovaných modelů z manifestu.

**Vstupy.** ManifestPath: cesta k `manifest.xml`.

**Výsledek.** Pole ID modelů v pořadí manifestu.

**Postup.** Načte celý soubor, odstraní komentáře XML a najde všechny prvky `iq:product` s atributem id z písmen, číslic a podtržítek. Anonymní `ForEach-Object` (ř. 216) z každé shody vezme jen ID.

**Vedlejší účinky.** Jen čte soubor.

**Chyby a meze.** XML nevaliduje. Prvek s jiným tvarem (například s dalším atributem) nenajde. Chybějící soubor vyvolá výjimku.

**Volající.** K3 pro manifest widgetu a ciferníku (ř. 648–649).

**Kdy běží.** Dvakrát za běh.

<a id="symbol-6c3c90be6ac7a4e8"></a>
## `Nacti-IdManifestu`

**ID:** `SYMBOL-6c3c90be6ac7a4e8` · **Zdroj:** `scripts/sestav-hodinky.ps1:219–224` (HEAD `bee0ab97b`)

```powershell
function Nacti-IdManifestu ([string]$ManifestPath)
```

Přečte ID aplikace z manifestu (ID projektu majitele).

**Vstupy.** ManifestPath: cesta k `manifest.xml`.

**Výsledek.** ID malými písmeny, nebo prázdný text, když manifest nemá právě jeden prvek `iq:application` s atributem id.

**Postup.** Spočítá shody prvku `iq:application` s atributem id a při jediné shodě vrátí jeho hodnotu malými písmeny.

**Vedlejší účinky.** Jen čte soubor.

**Chyby a meze.** Komentáře XML neodstraňuje, takže by do počtu vstoupil i zakomentovaný prvek. Tvar UUID nekontroluje.

**Volající.** K5 pro widget a ciferník (ř. 696–697); prázdný výsledek vede na Die.

**Kdy běží.** Dvakrát za běh.

<a id="symbol-ffd2122f821b0e78"></a>
## `Nacti-VerziManifestu`

**ID:** `SYMBOL-ffd2122f821b0e78` · **Zdroj:** `scripts/sestav-hodinky.ps1:226–231` (HEAD `bee0ab97b`)

```powershell
function Nacti-VerziManifestu ([string]$ManifestPath)
```

Přečte verzi aplikace z manifestu pro výpis a diagnostiku.

**Vstupy.** ManifestPath: cesta k `manifest.xml`.

**Výsledek.** Verze ve tvaru `x.y.z`, jinak `?`.

**Postup.** Odstraní komentáře XML a vezme atribut version prvku `iq:application`.

**Vedlejší účinky.** Jen čte soubor.

**Chyby a meze.** Verzi `?` skript nezastaví; jen ji vypíše.

**Volající.** K6 pro widget a ciferník (ř. 729–730).

**Kdy běží.** Dvakrát za běh.

<a id="symbol-5b80d547fca8bf68"></a>
## `Je-Pod`

**ID:** `SYMBOL-5b80d547fca8bf68` · **Zdroj:** `scripts/sestav-hodinky.ps1:233–237` (HEAD `bee0ab97b`)

```powershell
function Je-Pod ([string]$Cesta, [string]$Koren)
```

Zjistí, zda cesta leží ve složce nebo je jí samotnou.

**Vstupy.** Cesta a Koren.

**Výsledek.** True nebo False.

**Postup.** Obě cesty převede na úplné a odřízne koncové `\`. Vrátí True při shodě bez ohledu na velikost písmen, nebo když Cesta začíná textem Koren a zpětným lomítkem.

**Vedlejší účinky.** Žádné; nesahá na disk.

**Chyby a meze.** Porovnává jen text cest. Symbolické odkazy, spojení složek ani krátká jména 8.3 neřeší. Relativní cestu doplní podle pracovního adresáře procesu; skript proto dává úplné cesty.

**Volající.** Test-KlicCesta (ř. 243 a 247), Je-VOneDrive (ř. 255), Priprav-Projekt (ř. 418) a kontrola výstupní složky v K1 (ř. 570).

**Kdy běží.** Čistá funkce.

<a id="symbol-b0fda3cf79af3f49"></a>
## `Test-KlicCesta`

**ID:** `SYMBOL-b0fda3cf79af3f49` · **Zdroj:** `scripts/sestav-hodinky.ps1:239–251` (HEAD `bee0ab97b`)

```powershell
function Test-KlicCesta ([string]$Cesta)
```

Odmítne cestu ke klíči, která vede ke klíči majitele projektu, k označené uniklé záloze nebo do repozitáře.

**Vstupy.** Cesta: zamýšlená cesta k `developer_key.der`.

**Výsledek.** Prázdný text = v pořádku, jinak chybová zpráva.

**Postup.** Chyba je, když úplná cesta je klíč majitele `garmin-widget\GlucoBiteWidget\developer_key` nebo leží ve složce `garmin-widget` či `garmin-cifernik`; když jméno souboru začíná `developer_key.UNIKLY`; nebo když leží kdekoli v repozitáři.

**Vedlejší účinky.** Žádné; obsah souboru nečte.

**Chyby a meze.** Posuzuje jen cestu, ne obsah klíče. Kopii klíče majitele mimo repozitář nepozná.

**Volající.** Zajisti-Klic (ř. 344) a K4 (ř. 677).

**Kdy běží.** Dvakrát za běh.

<a id="symbol-48934cedb3b1969c"></a>
## `Je-VOneDrive`

**ID:** `SYMBOL-48934cedb3b1969c` · **Zdroj:** `scripts/sestav-hodinky.ps1:253–258` (HEAD `bee0ab97b`)

```powershell
function Je-VOneDrive ([string]$Cesta)
```

Zjistí, zda složka s klíčem leží v OneDrive.

**Vstupy.** Cesta: složka Domov.

**Výsledek.** True, když leží pod `OneDrive`, `OneDriveConsumer` nebo `OneDriveCommercial` z proměnných prostředí; jinak False.

**Postup.** Pro každou neprázdnou z těchto proměnných volá Je-Pod.

**Vedlejší účinky.** Žádné.

**Chyby a meze.** Jiné synchronizované složky nepozná. Výsledek vede jen na upozornění, ne na zastavení.

**Volající.** K4 (ř. 680).

**Kdy běží.** Jednou za běh.

<a id="symbol-ea473c310b91d5dc"></a>
## `Parse-VerzeJavy`

**ID:** `SYMBOL-ea473c310b91d5dc` · **Zdroj:** `scripts/sestav-hodinky.ps1:260–267` (HEAD `bee0ab97b`)

```powershell
function Parse-VerzeJavy ([string]$Text)
```

Z řádku `java -version` vezme hlavní číslo verze.

**Vstupy.** Text: řádek výpisu, například `openjdk version "25.0.3"`.

**Výsledek.** Celé číslo: hlavní verze, u starého tvaru `1.x` druhé číslo (`1.8.0_402` → 8), bez shody 0.

**Postup.** Regulární výraz `version "` + číslo a nepovinná tečka s číslem.

**Vedlejší účinky.** Žádné.

**Chyby a meze.** Neznámý tvar vrátí 0, takže Javu skript nepřijme.

**Volající.** Najdi-Java (ř. 303).

**Kdy běží.** Čistá funkce.

<a id="symbol-668511b8a868ffb8"></a>
## `Spust-Nativne`

**ID:** `SYMBOL-668511b8a868ffb8` · **Zdroj:** `scripts/sestav-hodinky.ps1:270–282` (HEAD `bee0ab97b`)

```powershell
function Spust-Nativne
    param([string]$Exe, [string[]]$Argumenty)
```

Spustí nativní program tak, aby výstup na stderr ve Windows PowerShellu 5.1 nevyvolal chybu skriptu.

**Vstupy.** Exe (cesta k programu) a Argumenty.

**Výsledek.** Objekt Kod (návratový kód, při výjimce -1) a Vystup (řádky stdout i stderr jako text, při výjimce text chyby).

**Postup.** Dočasně nastaví `$ErrorActionPreference` na Continue, spustí program se sloučeným stderr a anonymním `ForEach-Object` (ř. 276) převede každý řádek na text. Kód vezme z `$LASTEXITCODE`. V bloku finally vrátí předchozí `$ErrorActionPreference`.

**Vedlejší účinky.** Spouští zadaný program se všemi jeho účinky.

**Chyby a meze.** Bez časového limitu; zaseknutý program zastaví i skript.

**Volající.** Najdi-Java (ř. 301) a Zajisti-Klic pro openssl (ř. 356 a 358).

**Kdy běží.** Synchronní.

<a id="symbol-74a8cda8fad163eb"></a>
## `Najdi-Java`

**ID:** `SYMBOL-74a8cda8fad163eb` · **Zdroj:** `scripts/sestav-hodinky.ps1:284–309` (HEAD `bee0ab97b`)

```powershell
function Najdi-Java
```

Najde Javu aspoň ve verzi 17 pro překladač Connect IQ.

**Vstupy.** Žádné parametry; čte PATH, JAVA_HOME a složky v `%ProgramFiles%`.

**Výsledek.** Objekt Exe, Text (řádek verze) a Major. První kandidát s Major aspoň 17; když žádný nevyhoví, první existující kandidát (volající pak zastaví, že je Java stará); když není žádný, `$null`.

**Postup.** Kandidáti v pořadí: první `java.exe` z PATH, `JAVA_HOME\bin\java.exe` a nalezené `java.exe` v `Eclipse Adoptium`, `Java`, `Microsoft\jdk-*` a `Android\Android Studio\jbr` (v každé složce sestupně podle cesty). Pro existující soubor spustí `-version` přes Spust-Nativne, anonymní `Where-Object` (ř. 302) vybere řádek s `version "` a Parse-VerzeJavy z něj vezme hlavní verzi. Anonymní `ForEach-Object` (ř. 296) přidává nalezené soubory do seznamu.

**Vedlejší účinky.** Spouští nalezené programy `java.exe -version`.

**Chyby a meze.** Složku `Program Files (x86)` neprohledává. Duplicitní kandidáty neodstraňuje.

**Volající.** K1 (ř. 581).

**Kdy běží.** Jednou za běh.

<a id="symbol-68301c94dc1cc9b4"></a>
## `Najdi-Sdk`

**ID:** `SYMBOL-68301c94dc1cc9b4` · **Zdroj:** `scripts/sestav-hodinky.ps1:311–324` (HEAD `bee0ab97b`)

```powershell
function Najdi-Sdk
```

Najde nainstalované Connect IQ SDK s nejvyšší verzí.

**Vstupy.** Žádné parametry; čte `%APPDATA%\Garmin\ConnectIQ\Sdks`.

**Výsledek.** Objekt Nazev, Bin, Monkeyc (cesta k `monkeyc.bat`) a Verze, nebo `$null`.

**Postup.** Pro každou podsložku s `bin\monkeyc.bat` vezme z jejího jména první trojici čísel `x.y.z` (jinak 0.0.0) a vrátí kandidáta s nejvyšší verzí podle typu version.

**Vedlejší účinky.** Jen čte seznam složek.

**Chyby a meze.** Nebere ohled na SDK zvolené v SDK Manageru tlačítkem „Use as SDK“. Na rozdíl od `build-cifernik.ps1` neřadí cesty podle textu, ale podle čísla verze.

**Volající.** K1 (ř. 593).

**Kdy běží.** Jednou za běh.

<a id="symbol-d5c39606df45bb63"></a>
## `Najdi-OpenSsl`

**ID:** `SYMBOL-d5c39606df45bb63` · **Zdroj:** `scripts/sestav-hodinky.ps1:326–336` (HEAD `bee0ab97b`)

```powershell
function Najdi-OpenSsl
```

Najde openssl pro výrobu podpisového klíče.

**Vstupy.** Žádné parametry.

**Výsledek.** Cesta k `openssl.exe`, nebo `$null`.

**Postup.** Nejdřív `openssl.exe` z PATH, potom `Git\usr\bin` a `Git\mingw64\bin` v `%ProgramFiles%` a `Git\usr\bin` v `%ProgramFiles(x86)%`.

**Vedlejší účinky.** Žádné; program nespouští.

**Chyby a meze.** Funkčnost nalezeného programu neověřuje.

**Volající.** K1 (ř. 612).

**Kdy běží.** Jednou za běh.

<a id="symbol-9003e5005bc5fa9f"></a>
## `Zajisti-Klic`

**ID:** `SYMBOL-9003e5005bc5fa9f` · **Zdroj:** `scripts/sestav-hodinky.ps1:339–367` (HEAD `bee0ab97b`)

```powershell
function Zajisti-Klic
    param([string]$Slozka, [string]$OpenSsl)
```

Najde vlastní podpisový klíč ve složce Domov, nebo vyrobí nový.

**Vstupy.** Slozka (Domov) a OpenSsl (cesta k programu, může být prázdná).

**Výsledek.** Objekt Cesta (`<Slozka>\developer_key.der`), Novy a Chyba.

**Postup.** Cestu zkontroluje Test-KlicCesta. Existující soubor menší než 1 000 B je chyba (pravděpodobně poškozený), jinak se použije beze změny. Bez openssl je chyba. Jinak ve složce Domov spustí `openssl genrsa` pro RSA 4096 bitů do dočasného `docasny-klic.pem` a `openssl pkcs8 -topk8 … -outform DER -nocrypt` do `developer_key.der`; jména souborů předává relativně kvůli cestám s diakritikou a mezerami. V bloku finally smaže dočasný PEM a vrátí pracovní adresář.

**Vedlejší účinky.** Může vytvořit `developer_key.der`. Obsah klíče nečte ani nevypisuje; při chybě vrátí poslední tři řádky výstupu openssl.

**Chyby a meze.** Klíč DER je bez hesla a oprávnění souboru skript nemění. Shodu existujícího klíče s dříve nainstalovanou aplikací neověřuje.

**Volající.** K4 (ř. 681); chyba vede na Die.

**Kdy běží.** Jednou za běh; klíč vznikne jen při prvním běhu.

<a id="symbol-75d36958a16502c1"></a>
## `Nacti-Nastaveni`

**ID:** `SYMBOL-75d36958a16502c1` · **Zdroj:** `scripts/sestav-hodinky.ps1:369–381` (HEAD `bee0ab97b`)

```powershell
function Nacti-Nastaveni ([string]$Soubor)
```

Načte `nastaveni.json` se serverem, modelem a vlastními ID.

**Vstupy.** Soubor: cesta k `nastaveni.json` ve složce Domov.

**Výsledek.** Objekt verze (vždy 1), server, model, widget_id a cifernik_id; chybějící soubor dá prázdné hodnoty. Neplatný nebo prázdný JSON vrátí `$null`.

**Postup.** Čte UTF-8 přes `ConvertFrom-Json`. Ze čtyř známých klíčů převezme hodnotu jako text; anonymní `ForEach-Object` (ř. 377) zjišťuje jména vlastností. Ostatní klíče zahodí.

**Vedlejší účinky.** Jen čte soubor.

**Chyby a meze.** Neznámé klíče a jinou hodnotu verze při dalším uložení ztratí.

**Volající.** K2 (ř. 622); `$null` vede na Die s radou soubor opravit.

**Kdy běží.** Jednou za běh.

<a id="symbol-372eec15f35b18eb"></a>
## `Uloz-Nastaveni`

**ID:** `SYMBOL-372eec15f35b18eb` · **Zdroj:** `scripts/sestav-hodinky.ps1:383–386` (HEAD `bee0ab97b`)

```powershell
function Uloz-Nastaveni ([string]$Soubor, $Nast)
```

Uloží nastavení do `nastaveni.json`.

**Vstupy.** Soubor a Nast (objekt z Nacti-Nastaveni).

**Výsledek.** Nic nevrací.

**Postup.** `ConvertTo-Json` a zápis v UTF-8 bez BOM.

**Vedlejší účinky.** Přepíše soubor.

**Chyby a meze.** Zapisuje přímo, bez dočasného souboru a zálohy. Výjimku zachytí volající a zastaví přes Die.

**Volající.** K5 (ř. 703).

**Kdy běží.** Jednou za běh.

<a id="symbol-01e078af6f7ced95"></a>
## `Zajisti-Id`

**ID:** `SYMBOL-01e078af6f7ced95` · **Zdroj:** `scripts/sestav-hodinky.ps1:388–407` (HEAD `bee0ab97b`)

```powershell
function Zajisti-Id
    param($Nast, [string]$IdWidgetuMajitele, [string]$IdCifernikuMajitele)
```

Zajistí vlastní ID aplikace pro widget a ciferník; uložené ID nemění.

**Vstupy.** Nast (nastavení), IdWidgetuMajitele a IdCifernikuMajitele (ID z manifestů projektu).

**Výsledek.** Objekt Nove (seznam nově vytvořených klíčů) a Chyba. ID zapíše do Nast.

**Postup.** Pro widget_id a cifernik_id hodnotu ořízne a převede na malá písmena. Prázdnou nahradí novým náhodným GUID; jinou musí mít tvar UUID 8-4-4-4-12 z malých šestnáctkových číslic. Shoda s ID majitele z manifestu je chyba. Nakonec je chyba, když jsou obě ID stejná.

**Vedlejší účinky.** Mění jen objekt v paměti; uloží ho volající.

**Chyby a meze.** Při chybě vrátí hned a volající zastaví dřív, než se nastavení uloží.

**Volající.** K5 (ř. 699).

**Kdy běží.** Jednou za běh; nová ID vzniknou jen při prvním běhu.

<a id="symbol-a6b6936a561079ae"></a>
## `Priprav-Projekt`

**ID:** `SYMBOL-a6b6936a561079ae` · **Zdroj:** `scripts/sestav-hodinky.ps1:410–456` (HEAD `bee0ab97b`)

```powershell
function Priprav-Projekt
    param([string]$Zdroj, [string]$Cil, [string]$Id, [string]$ServerUrl)
```

Připraví kopii projektu widgetu nebo ciferníku s vlastním ID a u widgetu s adresou serveru.

**Vstupy.** Zdroj (složka projektu v repozitáři), Cil (složka v pracovní složce), Id (vlastní ID) a ServerUrl (u ciferníku prázdné).

**Výsledek.** Prázdný text = v pořádku, jinak chybová zpráva.

**Postup.** Cíl mimo pracovní složku je vnitřní chyba. Cíl smaže a založí znovu, zkopíruje `manifest.xml`, `monkey.jungle`, `source` a `resources`. Z kopie smaže soubory `developer_key*`, `*.vlastni.*`, `GlucoBiteServer.mc` a přípony `.der`, `.pem`, `.key` a `.prg` (anonymní `Where-Object`, ř. 431–434). V kopii manifestu nahradí hodnotu ID jediného prvku `iq:application` vlastním ID. Když existuje `source\GlucoBiteServer.mc.sablona`, vyžaduje ServerUrl a značku `@@GB_API_BASE_URL@@`, nahradí ji adresou, zkontroluje, že nezbyla žádná značka `@@`, zapíše `source\GlucoBiteServer.mc` a šablonu z kopie smaže.

**Vedlejší účinky.** Maže a zapisuje jen v pracovní složce; soubory v repozitáři nemění. Manifest a vygenerovaný soubor zapisuje v UTF-8 bez BOM.

**Chyby a meze.** Chybějící soubor nebo složku zdroje a jiný počet prvků `iq:application` než jeden vrátí jako text. Výjimky kopírování a mazání nechytá.

**Volající.** K6 pro widget s adresou serveru (ř. 732) a pro ciferník bez adresy (ř. 734).

**Kdy běží.** Dvakrát za běh.

<a id="symbol-6dcbd53e51e80f36"></a>
## `Sestav-Prg`

**ID:** `SYMBOL-6dcbd53e51e80f36` · **Zdroj:** `scripts/sestav-hodinky.ps1:458–479` (HEAD `bee0ab97b`)

```powershell
function Sestav-Prg
    param([string]$Monkeyc, [string]$Jungle, [string]$KlicSoubor, [string]$Zarizeni, [string]$Out)
```

Přeloží jednu aplikaci překladačem `monkeyc` pro jeden model.

**Vstupy.** Monkeyc (cesta k `monkeyc.bat`), Jungle (cesta k `monkey.jungle` v kopii), KlicSoubor, Zarizeni (ID modelu) a Out (cílový PRG).

**Výsledek.** Objekt Ok (návratový kód 0 a existující soubor), Kod, Vystup (řádky překladače) a Sek (sekundy).

**Postup.** Smaže starý cílový soubor, nastaví JAVA_TOOL_OPTIONS na `-Xmx3g` a `$ErrorActionPreference` na Continue a spustí `monkeyc -o Out -f Jungle -y KlicSoubor -d Zarizeni -w`. Anonymní `ForEach-Object` (ř. 466–470) každý řádek výstupu vypíše a uloží. V bloku finally vrátí `$ErrorActionPreference` a zavolá Uklid-Java.

**Vedlejší účinky.** Vytvoří PRG a spouští Javu se SDK.

**Chyby a meze.** Bez časového limitu. Volající předává cíl jako `Join-Path <kopie> ('bin' + jméno PRG)`, takže dočasný soubor vzniká v kořeni kopie pod jménem `binGlucoBiteWidget-<model>.prg` (u ciferníku `binGlucoBiteFace-<model>.prg`); složky `bin`, které hlavní tok zakládá, zůstanou prázdné (FIND-D3-2842). Výsledek se pak kopíruje do výstupní složky, takže konečné jméno PRG je správné.

**Volající.** K6 pro widget (ř. 752) a ciferník (ř. 761); neúspěch vede na Die s radami k překladu.

**Kdy běží.** Dvakrát za běh.

<a id="symbol-7afbc45375174cc4"></a>
## `Cti-BE32`

**ID:** `SYMBOL-7afbc45375174cc4` · **Zdroj:** `scripts/sestav-hodinky.ps1:481–483` (HEAD `bee0ab97b`)

```powershell
function Cti-BE32 ([byte[]]$B, [long]$O)
```

Přečte čtyřbajtové číslo bez znaménka v pořadí big-endian.

**Vstupy.** B (bajty souboru) a O (posun).

**Výsledek.** Číslo typu long.

**Postup.** B[O]·16777216 + B[O+1]·65536 + B[O+2]·256 + B[O+3].

**Vedlejší účinky.** Žádné.

**Chyby a meze.** Meze pole nekontroluje; hlídá je volající.

**Volající.** Zmer-Pozadi (ř. 492, 493, 496 a 497).

**Kdy běží.** Čistá funkce.

<a id="symbol-350893b75dfa1353"></a>
## `Zmer-Pozadi`

**ID:** `SYMBOL-350893b75dfa1353` · **Zdroj:** `scripts/sestav-hodinky.ps1:485–507` (HEAD `bee0ab97b`)

```powershell
function Zmer-Pozadi ([string]$Prg)
```

Zjistí z hlavičky PRG widgetu velikost kódu a dat pozadí (brána G6, limit 30 500 B).

**Vstupy.** Prg: cesta k přeloženému widgetu.

**Výsledek.** Objekt Kod, Data, Soucet a Chyba; bez nalezené sekce jsou čísla -1 a Chyba je vyplněná.

**Postup.** Projde sekce souboru: značka a délka jsou čísla big-endian na posunu 0 a 4; značka 0 ukončí hledání. U sekce `0xD000D00D` vezme Data z posunu 12 a Kod z posunu 16 (bajty 4–7 a 8–11 dat sekce, stejné posuny jako G6 v `build-widget.ps1`) a sečte je. Jinak se posune o 8 + délku sekce, dokud od posunu zbývá aspoň 20 bajtů.

**Vedlejší účinky.** Jen čte soubor.

**Chyby a meze.** Chybějící sekci i chybu čtení vrací jako Chybu; volající pak zastaví („nevím“ není OK). Měří jen vybraná pole hlavičky, ne skutečnou špičku paměti na hodinkách. Ciferník neměří.

**Volající.** K7 (ř. 771).

**Kdy běží.** Jednou za běh.

<a id="symbol-d9212ae957693005"></a>
## `Zapis-Diagnostiku`

**ID:** `SYMBOL-d9212ae957693005` · **Zdroj:** `scripts/sestav-hodinky.ps1:510–556` (HEAD `bee0ab97b`)

```powershell
function Zapis-Diagnostiku
    param([string]$Slozka, $Stav, [string]$Vysledek, [string[]]$Preklad)
```

Zapíše `diagnostika.txt` pro člověka i AI bez klíče, plné adresy serveru a jména uživatele.

**Vstupy.** Slozka, Stav (sdílený `$script:Stav`), Vysledek (`OK` nebo `CHYBA`) a Preklad (řádky překladače).

**Výsledek.** Cesta k souboru, nebo `$null`, když zápis selže.

**Postup.** Založí složku a zapíše řádky: verze skriptu, datum, výsledek, krok, maskovaná hláška, Windows (název z CIM, jinak verze systému), PowerShell, maskovaná Java, název SDK, maskovaný openssl, model, maskovaný server, Zkušebna, stav klíče a ID (jen slovní popis, ne hodnoty), verze a velikosti widgetu a ciferníku a paměť pozadí. Přidá nejvýš 25 posledních maskovaných řádků překladače a závěrečnou poznámku. Soubor zapíše s konci řádků CRLF v UTF-8 bez BOM.

**Vedlejší účinky.** Přepíše `diagnostika.txt` ve zvolené složce.

**Chyby a meze.** Každou výjimku potlačí a vrátí `$null`, aby zápis neshodil skript. Maskování má meze Maskuj-Text; název SDK a model se nemaskují.

**Volající.** Die (ř. 143) a K8 (ř. 791).

**Kdy běží.** Jednou na konci běhu.
