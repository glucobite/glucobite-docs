# Reference veřejného skriptu sestav-apk.ps1

[Sestavení Androidu](../../instalace/android.md) · [Autorský skript APK](build-apk-skript.md) · [Reference](../README.md)

Tato stránka popisuje veřejný skript `scripts/sestav-apk.ps1` na HEAD `95a7f6c70` (SHA-256 obsahu `e86d93cd264d…`, 136 řádků, čisté ASCII). Skript přidal commit `fc4bf6d52` z 13. 11. 2026 a do HEAD `2e686dc1d` se nezměnil; číslo verze nemá. Commit `87d275d66` (16. 11. 2026) ho přepsal: log zapisuje jeden zapisovač s vyrovnávací pamětí, pruh průběhu obnovuje nejvýš dvakrát za sekundu, po řádku `What went wrong` vypíše příčinu chyby a výchozí odhad počtu úloh zvýšil na 1150. Na HEAD `43f1128c8` má skript 169 řádků (SHA-256 obsahu `1d70172af048…`, dál čisté ASCII). Karty hlavního toku a čtyř funkcí výpisu popisují tento stav; nová je karta funkce `Bez-Predpony`. Od commitu `59f6a6623` (13. 11. 2026) ho pouští veřejný export: `tools/export/allowlist-core.txt` ř. 185 a výjimka pravidla T20 v `tools/export/tripwire.py` ([veřejný export](verejny-export-run9.md)). Je to vývojářský nástroj pro vlastní sestavení: v adresáři `mobile` spustí dva příkazy kapitoly 5 projektového návodu `docs/navody/apk-sestaveni/NAVOD.md` a během sestavení ukazuje průběh v procentech. Autorský skript `mobile/build-apk.ps1` je samostatná cesta se změnovými branami, testy a archivní kopií; tento skript ho nevolá a nic z toho nedělá. Autorský skript popisuje [jeho reference](build-apk-skript.md), obě cesty srovnává [postup sestavení Androidu](../../instalace/android.md).

Karty vznikly ručním čtením celého zdroje na HEAD. Skript, PowerShell, parser, Flutter ani Gradle se při dokumentování nespouštěly. Stránka má 6 karet: hlavní tok skriptu, 4 jednořádkové funkce výpisu a od `87d275d66` funkci `Bez-Predpony` v pořadí zdroje. Dva anonymní bloky `ForEach-Object` nemají vlastní identitu; popisuje je karta hlavního toku.

**Časová osa.** Skript je jen v repozitáři. Návod ho od commitu `fc4bf6d52` nabízí v kapitole Sestavení místo dvou příkazů. Projektové zkoušky ve virtuálním počítači z 13. 11. 2026 (8 GB RAM a účet s diakritikou) sestavovaly APK přímo příkazy `flutter`, ne tímto skriptem; zkoušku skriptu zadala odpověď agentovi `ODPOVED-AGENTA-APLIKACE-ZKOUSKY-8GB-2026-11-13.md` z commitu `95a7f6c70`. Podle zprávy commitu `87d275d66` skript při zkoušce ve virtuálním počítači 13. 11. 2026 skončil až za 39 minut, ačkoli APK bylo hotové za 11; přepis to řeší. Sám commit přepsanou podobu ověřil jen náhradním příkazem `flutter`, který vypsal 30 000 řádků. Commit `00f41e9b7` (16. 11. 2026) potom zapsal do návodu zkoušku přepsaného skriptu ve virtuálním počítači: první sestavení 12 minut, další 3 minuty a hlášení „HOTOVO“ do půl minuty od vzniku APK. Návod skript od té doby doporučuje a poznámku, že není vyzkoušený, už nemá. Dokumentace skript nespouštěla. APK 1.46.1+61 z 16. 11. 2026 podle svého záznamu v `APK - history` sestavil autorský skript `mobile/build-apk.ps1`, ne tento skript. Žádné vydané APK skript nepotřebuje. APK 1.46.0+60, u majitele nainstalované 12. 11. 2026, vzniklo 11. 11. 2026, tedy před jeho přidáním ([přehled vydání](../../zmeny/vydani.md)). Dnes je u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62.

<a id="symbol-7d72c031b710ebaf"></a>
## Hlavní tok skriptu

**ID:** `SYMBOL-7d72c031b710ebaf` · **Zdroj:** `scripts/sestav-apk.ps1:1–169` (HEAD `43f1128c8`)

```powershell
param(
    # Ocekavany pocet uloh Gradlu pri prvnim sestaveni (VM 13. 11. 2026: 1150-1152 uloh).
    [int]$OdhadUloh = 1150
)
```

Spustí v adresáři `mobile` dva příkazy kapitoly 5 projektového návodu `docs/navody/apk-sestaveni/NAVOD.md`, `flutter pub get --enforce-lockfile` a `flutter build apk --release --dart-define-from-file=../glucobite.config.json`, a během sestavení ukazuje průběh v procentech.

**Vstupy.** Parametr OdhadUloh (výchozí 1150): očekávaný počet úloh Gradlu, dokud skript nemá zapamatovaný skutečný počet; komentář u parametru uvádí 1150–1152 úloh ze zkoušky ve virtuálním počítači 13. 11. 2026. Dále proměnné prostředí USERPROFILE, PUB_CACHE a LOCALAPPDATA, první řádek souboru `%LOCALAPPDATA%\GlucoBite\apk-pocet-uloh.txt` (když existuje) a výstup obou příkazů `flutter`. U `glucobite.config.json` v kořeni repozitáře a u `mobile\android\key.properties` jen ověří, že existují; jejich obsah nečte.

**Výsledek.** Při úspěchu zelený řádek `OK HOTOVO za <n> min` s cestou `mobile\build\app\outputs\flutter-apk\app-release.apk` a odkaz na kapitolu 6 návodu; skript pak skončí bez výslovného `exit`. Soubor APK vytváří `flutter build apk`; skript jeho existenci samostatně nekontroluje a za úspěch považuje nulový návratový kód spolu s řádkem `Built build` ve výpisu. Při chybě `exit 1` přes Die.

**Postup.** Kořen repozitáře je nadřazená složka složky skriptu; `mobile` musí obsahovat `pubspec.yaml` (ř. 43–45). Kontroly před startem (ř. 51–54): příkaz `flutter` musí být dostupný, v kořeni musí být `glucobite.config.json` a v `mobile\android` soubor `key.properties`. Obsahuje-li cesta profilu (USERPROFILE) jiný znak než viditelné ASCII 0x21–0x7E, tedy například diakritiku nebo mezeru, skript varuje a proměnná PUB_CACHE pak musí být nastavená a sama bez takových znaků, jinak zastaví (ř. 56–63); umístění Android SDK nekontroluje. Očekávaný počet úloh vezme ze souboru paměti, je-li na jeho prvním řádku celé číslo větší než 50 (pak píše procenta bez slova „asi“), jinak použije OdhadUloh (ř. 66–73). Založí `mobile\build` a otevře `mobile\build\sestav-apk.log` jedním zapisovačem StreamWriter v UTF-8 bez BOM (ř. 78–83): soubor přepíše, jiné procesy ho smějí během běhu číst, automatické vyprázdnění je vypnuté a první řádek je hlavička s časem. Výstupní kódování konzole přepne na UTF-8, aby znak u řádku `Built` z Flutteru nebyl nečitelný; selhání přepnutí tiše přejde (ř. 86). V `mobile` (Push-Location) přepne ErrorActionPreference na Continue, aby řádky chybového výstupu flutteru skript neshodily (ř. 92). Krok [1/2]: `flutter pub get --enforce-lockfile`, výstup jen do logu, potom log vyprázdní; nenulový návratový kód vede na Die. Krok [2/2]: `flutter build apk --release --dart-define-from-file=../glucobite.config.json -v`, proti návodu navíc s podrobným výpisem `-v`; čas měří Stopwatch. Každý řádek výpisu zpracuje anonymní blok ForEach-Object (ř. 112–151): zapíše ho do logu; řádek `> Task :…` zvýší počet hotových úloh a určí fázi. Po řádku `What went wrong` vypíše červeně další tři neprázdné řádky jako příčinu (například chybu sítě). Řádek `Installing` s NDK, CMake, Build-Tools nebo Android SDK Platform vypíše jako fázi stahování, řádky s ID aplikace (`GlucoBite: ID aplikace`, `RUN9-APP-ID`) normálně, `What went wrong` a `BUILD FAILED` červeně a `Built build` zeleně, přičemž zaznamená úspěch; úvodní značku `[…]` podrobného výpisu odstraní funkce `Bez-Predpony`. Za řádkem `BUILD FAILED` přidá žluté upozornění, že Flutter může sestavení zkusit znovu. Pruh Write-Progress obnoví nejvýš jednou za 500 ms; procenta jsou dolní celá část ze 100 × hotové úlohy / očekávaný počet, nejvýš 99. S každou novou celou minutou vypíše řádek `... <min> min, <procenta>` a log vyprázdní. Po skončení příkazu pruh zavře a log vyprázdní; nenulový kód nebo chybějící řádek `Built build` vede na Die (ř. 156). Při úspěchu a více než 50 úlohách uloží počet úloh do souboru paměti (ASCII) a vypíše HOTOVO s dobou zaokrouhlenou na minuty. Blok finally zavře zapisovač logu a vrátí původní složku (Pop-Location).

**Vedlejší účinky.** Zapisuje `mobile\build\sestav-apk.log` (při každém běhu ho přepíše; `mobile/.gitignore` vylučuje složku `/build/` z gitu) a po úspěchu `%LOCALAPPDATA%\GlucoBite\apk-pocet-uloh.txt` mimo repozitář. Log se doplňuje po kroku [1/2], s každou novou minutou a na konci; čtení za běhu proto může zaostávat. Spouští `flutter pub get` a `flutter build apk`; ty stahují knihovny a nástroje (při prvním sestavení podle návodu i NDK, CMake, Build-Tools a platformy SDK) a zapisují do `mobile\build`, do Pub cache, do cache Gradlu a do dalších souborů, které sestavení Flutteru generuje; ty dokumentace nevyjmenovává. Skript sám git, server ani síť nevolá a obsah klíče, `key.properties` ani `glucobite.config.json` nečte. ErrorActionPreference mění jen v procesu skriptu; přepnuté výstupní kódování může platit pro celé okno konzole i po skončení skriptu.

**Chyby a meze.** Ošetřené chyby končí přes Die červeným řádkem `STOP …` a `exit 1`: chybějící `mobile`, `flutter`, `glucobite.config.json` nebo `key.properties`, u profilu s diakritikou nebo mezerou nenastavená PUB_CACHE nebo PUB_CACHE s takovými znaky, chyba `flutter pub get` a neúspěšné sestavení. Hlášky odkazují na kapitoly návodu a na log. Do ř. 92 platí ErrorActionPreference Stop, takže neošetřená výjimka (například při zakládání `mobile\build` nebo otevření logu) ukončí skript bez Die. Hláška neúspěšného sestavení odkazuje na „Caste chyby v navodu“; návod takový oddíl nemá, potíže sbírá v oddílu „Pasti“. Kontrola profilu s diakritikou hlídá jen PUB_CACHE: Android SDK uložené v takovém profilu skript nezastaví, přestože ho dnešní návod vyžaduje mimo profil a sestavení podle zkoušky ve virtuálním počítači bez toho spadne až při linkování. Procenta jsou při prvním běhu jen odhad se stropem 99 %. Pruh i minutový řádek se obnovují jen s novým řádkem výpisu; když Gradle dlouho nic nevypíše, údaje stojí. Tři řádky po `What went wrong` vypíše jako příčinu bez ohledu na obsah a během nich nepoužije ostatní zvýraznění. Úspěch pozná jen podle anglického řádku `Built build` ve výpisu Flutteru. Řádky `FAILURE:` a `error:` od `87d275d66` zvlášť nezvýrazňuje.

**Volající.** Člověk z kořene repozitáře příkazem `powershell -ExecutionPolicy Bypass -File .\scripts\sestav-apk.ps1` (příklad v hlavičce skriptu a v kapitole 5 návodu). Kořen repozitáře skript odvozuje od své polohy, takže na aktuální složce nezáleží. Jiný skript ani test ho v repozitáři nevolá.

**Kdy běží.** Jeden běh = jedno sestavení. Běží v popředí okna, dokud flutter neskončí; podle hlášky skriptu trvá první sestavení 10–30 minut a další asi 5. Počet úloh z úspěšného běhu použije příští běh pod stejným účtem Windows.

<a id="symbol-cb3361a4b734eadc"></a>
## `Ok`

**ID:** `SYMBOL-cb3361a4b734eadc` · **Zdroj:** `scripts/sestav-apk.ps1:38` (HEAD `43f1128c8`)

```powershell
function Ok   ($t) { Write-Host "  OK $t" -ForegroundColor Green }
```

Vypíše zelený řádek s předponou `OK`.

**Vstupy.** t (text zprávy).

**Výsledek.** Nic nevrací.

**Postup.** Write-Host `  OK <t>` zelenou barvou.

**Vedlejší účinky.** Jen výstup do konzole; do logu nezapisuje.

**Chyby a meze.** Vlastní ošetření chyb nemá.

**Volající.** Hlavní tok (ř. 54, 62, 99 a 164).

**Kdy běží.** Při úspěšném běhu třikrát, u profilu s diakritikou nebo mezerou čtyřikrát.

<a id="symbol-59eceb5c90d9a1c9"></a>
## `Warn`

**ID:** `SYMBOL-59eceb5c90d9a1c9` · **Zdroj:** `scripts/sestav-apk.ps1:39` (HEAD `43f1128c8`)

```powershell
function Warn ($t) { Write-Host "  !! $t" -ForegroundColor Yellow }
```

Vypíše žlutý řádek s předponou `!!`.

**Vstupy.** t (text zprávy).

**Výsledek.** Nic nevrací.

**Postup.** Write-Host `  !! <t>` žlutou barvou.

**Vedlejší účinky.** Jen výstup do konzole; do logu nezapisuje.

**Chyby a meze.** Vlastní ošetření chyb nemá.

**Volající.** Hlavní tok při cestě profilu s diakritikou nebo mezerou (ř. 58) a od `87d275d66` anonymní blok zpracování výpisu sestavení po řádku `BUILD FAILED` (ř. 132).

**Kdy běží.** U profilu nejvýš jednou za běh; v bloku výpisu při každém řádku `BUILD FAILED`.

<a id="symbol-e3cc2cff2d7adc8e"></a>
## `Say`

**ID:** `SYMBOL-e3cc2cff2d7adc8e` · **Zdroj:** `scripts/sestav-apk.ps1:40` (HEAD `43f1128c8`)

```powershell
function Say  ($t) { Write-Host "     $t" }
```

Vypíše odsazený řádek bez barvy.

**Vstupy.** t (text zprávy).

**Výsledek.** Nic nevrací.

**Postup.** Write-Host s pěti mezerami před textem.

**Vedlejší účinky.** Jen výstup do konzole; do logu nezapisuje.

**Chyby a meze.** Vlastní ošetření chyb nemá.

**Volající.** Hlavní tok (ř. 103 a 165) a anonymní blok zpracování výpisu sestavení (ř. 124 fáze stahování, ř. 147 minutový řádek průběhu).

**Kdy běží.** Několikrát za běh; v bloku výpisu při každé fázi stahování a každé nové celé minutě, pokud mezitím přišel řádek výpisu.

<a id="symbol-fd4b6821b9dd2da1"></a>
## `Die`

**ID:** `SYMBOL-fd4b6821b9dd2da1` · **Zdroj:** `scripts/sestav-apk.ps1:41` (HEAD `43f1128c8`)

```powershell
function Die  ($t) { Write-Host "  STOP $t" -ForegroundColor Red; exit 1 }
```

Vypíše červený řádek `STOP` a ukončí skript s kódem 1.

**Vstupy.** t (text hlášky, obvykle s odkazem na kapitolu návodu nebo na log).

**Výsledek.** Nevrací se; `exit 1`.

**Postup.** Write-Host `  STOP <t>` červenou barvou a potom `exit 1`.

**Vedlejší účinky.** Ukončí skript. Při volání uvnitř bloku try (ř. 98 a 156) následuje blok finally, který zavře zapisovač logu a vrátí původní složku (Pop-Location); soubor paměti nezapisuje.

**Chyby a meze.** Vlastní ošetření chyb nemá.

**Volající.** Hlavní tok (ř. 45, 51, 52, 53, 60, 98 a 156).

**Kdy běží.** Nejvýš jednou za běh; po něm skript končí.

<a id="symbol-a307c7a8eacf0ab0"></a>
## `Bez-Predpony`

**ID:** `SYMBOL-a307c7a8eacf0ab0` · **Zdroj:** `scripts/sestav-apk.ps1:88` (HEAD `43f1128c8`)

```powershell
function Bez-Predpony ([string]$r) { return ($r -replace '^\[[^\]]*\]\s*', '' -replace '^[^\w\[]+\s*', '') }
```

Odstraní ze začátku řádku výpisu Flutteru úvodní značku `[…]` podrobného výpisu a nepísmenné znaky před textem.

**Vstupy.** r (řádek výpisu jako text).

**Výsledek.** Upravený text.

**Postup.** Dvě náhrady regulárním výrazem: nejprve odstraní úvodní `[…]` s mezerami za ní, potom úvodní znaky, které nejsou písmeno, číslice, podtržítko ani `[`, i s mezerami za nimi.

**Vedlejší účinky.** Žádné; nic nevypisuje ani nezapisuje.

**Chyby a meze.** Vlastní ošetření chyb nemá. Druhá náhrada odstraní i úvodní symbol, například znak před `Built`, a s ním případné uvozovky nebo pomlčku na začátku řádku.

**Volající.** Anonymní blok zpracování výpisu sestavení (ř. 120, 124, 126, 128, 131 a 135).

**Kdy běží.** Pro každý vypisovaný řádek; funkci přidal commit `87d275d66` (16. 11. 2026).
