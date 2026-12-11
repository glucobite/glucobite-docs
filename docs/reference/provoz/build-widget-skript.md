# Sestavovací skript Garmin widgetu

Úplný statický popis vlastního skriptu. Nejde o doklad nově provedeného sestavení, podpisu, testů ani instalace. Původní raw jména zůstávají u svých ID; skutečné kvalifikace jsou uvedeny samostatně.

Rozsah: 20 významů; zdroj `garmin-widget/build-widget.ps1`, 870 řádků, SHA256 `084ffc8727d49389952fb332119642cac3e0f195e6680c2bd7eec08c1b3ab7cf`. Nová osmnáctá identita je ručně vymezený logický průchod G6, nikoli další deklarovaná funkce. Devatenáctá a dvacátá identita (`Vyber-IdAplikace` a `Uloz-IdDoKonfigurace`, 13. 11. 2026) uvádějí řádky na HEAD `aed4a67c6`.

[Společné kontrakty a provozní meze](../../technika/klientske-sestavovaci-skripty.md).

> Řádkové pozice starších nezměněných karet níže jsou historické pozice předchozího inventáře; karty dorovnané 12. 11. 2026 uvádějí řádky na HEAD `b035f4456` (1160 řádků, SHA-256 `8704c03da3df58d685c4ee082f206eae41c58677e7a1dc688ab39e209e8a1d95`). Aktuální pin celého zdroje je výše; tento běh nepoužil parser ani AST.

## Run2b: G6 je blokující i při „nevíme“

Identita `SYMBOL-1de80a1fa010e522`. Aktuální řádky 973–1062. Helper `Cti-BE32` zůstává pod stabilním ID `SYMBOL-71c9c2771c9d7f19` a je na HEAD `b035f4456` na řádcích 997–999.

**Účel.** Evidence a zamýšlené nahrání nesmějí pokračovat, pokud má úspěšně sestavený model známý součet pozadí nad 30 500 B nebo pokud součet nelze zjistit.

**Vstupy a postup.** Po `Uklid` se procházejí jen položky `vysledky` s `Ok=true`. Každý odpovídající PRG se čte celý. Smyčka sekcí používá big-endian tag a délku; v tagu `0xD000D00D` čte pole dat a kódu pozadí a sečte je. Přesně 30 500 B projde, 30 501 B už patří do seznamu nad limitem. Nenalezená sekce, chybějící soubor nebo výjimka čtení se uloží do samostatného seznamu `NEVIM`.

**Pořadí a chyba.** Všechny úspěšné modely se nejprve změří. Potom má přednost `Die` pro nadlimitní seznam; není-li neprázdný, následuje `Die` pro neznámé. Při smíšeném stavu tedy závěrečné hlášení nejprve popíše nadlimitní modely, ačkoli červené řádky neznámých už byly vypsány.

**Účinky a meze.** Při STOP se evidence nezapíše a PRG zůstává v `bin` jen pro rozbor. `Force` ani `Preinstalace` tuto větev neobcházejí. Modely, jejichž kompilace už skončila s `Ok=false`, G6 neměří. Vybraná pole sekce nejsou úplnou validací PRG, runtime peakem ani zárukou stability hodinek.

<a id="symbol-b20bd8e0244924e1"></a>

## `Say`

Identita `SYMBOL-b20bd8e0244924e1`. Historické řádky předchozího inventáře 90–90. Původní kvalifikace: `Say`.

**Účel.** Vypíše běžnou odsazenou zprávu sestavení widgetu.

**Vstupy a jednotky.** t jako interpolovaný text.

**Výsledek.** Hostitelský řádek s odsazením.

**Postup.** Write-Host bez vlastní validace.

**Vedlejší účinky.** Konzolový výstup.

**Chyby a meze.** Neověřuje samotné tvrzení ani native exit.

**Volající.** Orchestrátor widgetu a Die/varovné větve.

**Čas a souběh.** Synchronní, bez stavu.

<a id="symbol-65286f366c6560e3"></a>

## `Head`

Identita `SYMBOL-65286f366c6560e3`. Historické řádky předchozího inventáře 91–91. Původní kvalifikace: `Head`.

**Účel.** Označí novou část widgetového průchodu.

**Vstupy a jednotky.** t jako text.

**Výsledek.** Prázdný řádek a tyrkysový nadpis.

**Postup.** Dva Write-Host.

**Vedlejší účinky.** Pouze konzole.

**Chyby a meze.** Výstup není důkaz sestavení.

**Volající.** Brány, překlad, G6 a evidence.

**Čas a souběh.** Synchronní.

<a id="symbol-6c34756622a51272"></a>

## `Ok`

Identita `SYMBOL-6c34756622a51272`. Historické řádky předchozího inventáře 92–92. Původní kvalifikace: `Ok`.

**Účel.** Vypíše zelený dílčí výsledek widgetového skriptu.

**Vstupy a jednotky.** t.

**Výsledek.** Hostitelský text OK.

**Postup.** Write-Host Green.

**Vedlejší účinky.** Konzole.

**Chyby a meze.** Podmínka správnosti leží ve volajícím; samo nic neměří.

**Volající.** Brány, překladač, paměťové čtení a evidence.

**Čas a souběh.** Synchronní.

<a id="symbol-fb6771aaac233c1b"></a>

## `Warn`

Identita `SYMBOL-fb6771aaac233c1b`. Historické řádky předchozího inventáře 93–93. Původní kvalifikace: `Warn`.

**Účel.** Zobrazí žluté nezastavující upozornění widgetu.

**Vstupy a jednotky.** t.

**Výsledek.** Hostitelský text !!.

**Postup.** Write-Host Yellow.

**Vedlejší účinky.** Konzole bez změny exit.

**Chyby a meze.** Samotný `Warn` okamžitě nezastavuje. G3b je varovná, zatímco G6 blokuje nadlimitní i neznámý výsledek úspěšně sestaveného modelu. Pozdější nebo explicitně vybraný neúspěšný model se nejprve zaznamená přes varovnou větev, po evidenci však společný souhrn skončí červeně s `exit 1` a nevypíše zelené `HOTOVO`. G4 s chybějícím nebo shodným označeným uniklým klíčem volá `Die`; žádný klíč se při přezkumu nečetl.

**Volající.** Brány, překlad, G6, evidence a závěr.

**Čas a souběh.** Synchronní bez deduplikace.

<a id="symbol-3e7131b006af425c"></a>

## `Uklid`

Identita `SYMBOL-3e7131b006af425c`. Historické řádky předchozího inventáře 95–105. Původní kvalifikace: `Uklid`.

**Účel.** Odstraní JAVA_TOOL_OPTIONS z aktuálního procesu po widgetové práci.

**Vstupy a jednotky.** Aktuální env:JAVA_TOOL_OPTIONS.

**Výsledek.** Konzolové potvrzení; proměnná má být odstraněna.

**Postup.** Zapamatuje text hodnoty pro výpis, Remove-Item s SilentlyContinue, pak vypíše větev podle původní neprázdnosti.

**Vedlejší účinky.** Změna prostředí procesu; původní hodnotu nevrací.

**Chyby a meze.** Varovný/výsledkový text sám nedělá nové čtení proměnné po odstranění. Skript nemá globální finally kolem všech neočekávaných selhání.

**Volající.** Die a běžná cesta po překladech.

**Čas a souběh.** Synchronní; úklid může ovlivnit následné příkazy ve stejném okně.

<a id="symbol-409885bb480412cb"></a>

## `Zapis-Evidenci`

Identita `SYMBOL-409885bb480412cb`. Řádky 167–205 (HEAD `b035f4456`). Původní kvalifikace: `Zapis-Evidenci`.

**Účel.** Zapíše widgetový build řádek a při chybách opakuje bez zrušení již vytvořených PRG.

**Vstupy a jednotky.** Path:string, Hlavicka:string[], Radek:string.

**Výsledek.** True po úspěšném API zápisu, False po pěti pokusech.

**Postup.** UTF8 bez BOM; existující cesta AppendAllText řádek+CRLF, nová WriteAllText hlavička+řádek jedním zápisem.

**Vedlejší účinky.** Souborový zápis evidence.

**Chyby a meze.** Catch převádí chybu na retry; bez readback/fsync/zámku/deduplikace. False řeší volající varováním.

**Volající.** Závěrečná evidence widgetového orchestrátoru.

**Čas a souběh.** Po každé chybě 400*i ms včetně poslední, nejvýše 5 pokusů; souběh není koordinován.

<a id="symbol-da2abcf52aaa0936"></a>

## `Otisk-Zdroju`

Identita `SYMBOL-da2abcf52aaa0936`. Historické řádky předchozího inventáře 148–190. Původní kvalifikace: `Otisk-Zdroju`.

**Účel.** Vypočte krátkou identitu vybraného manifestu a stromů widgetu.

**Vstupy a jednotky.** Manifest:string; Slozky:string[]; existence/čitelnost souborů a rodiče manifestu.

**Výsledek.** Prvních 8 velkých hex SHA256 nad seřazenými položkami cesta+plný hash.

**Postup.** Přidá existující manifest a rekurzivní soubory existujících složek. Odřízne textový prefix rodiče, sjednotí slash/lowercase, Get-FileHash všech souborů a hash seřazeného textu.

**Vedlejší účinky.** Čtení zdrojů, bez vlastního zápisu.

**Chyby a meze.** Nemá lokální catch ani retry jako APK varianta. Vnější gate jej volá bez vlastní ochrany, konečná evidence jej chytá. Nezahrnuje SDK, klíč, build skript nebo jungle, pokud nejsou mezi předanými stromy;32bitový prefix není úplný integrity důkaz.

**Volající.** G3c pro již nasazenou verzi a konečná evidence; běžné vstupy manifest/source/resources.

**Čas a souběh.** Bez source snapshotu/zámku; pořadí závisí na Sort-Object po normalizaci.

<a id="symbol-9065accbaf03ad81"></a>

## `Otisk-Posledni`

Identita `SYMBOL-9065accbaf03ad81`. Historické řádky předchozího inventáře 192–214. Původní kvalifikace: `Otisk-Zdroju.Otisk-Posledni`.

**Účel.** Najde otisk poslední evidenční řádky dané verze widgetu.

**Vstupy a jednotky.** Path:string a Verze:string.

**Výsledek.** 8 uppercase hex znaků nebo prázdno.

**Postup.** Chybějící cesta vrací prázdno; uloží poslední bold-version match, pak z něj vytáhne otisk.

**Vedlejší účinky.** Čtení evidence.

**Chyby a meze.** Nečte starší řádku jen proto, že poslední hash nemá. Nevaliduje modelový poměr ani úplnost dalších polí; chyby čtení nejsou lokálně zachyceny.

**Volající.** G3c porovnání již nasazené verze.

**Čas a souběh.** Pořadí souboru, nikoli chronologické třídění.

<a id="symbol-b6fe13b65e9b372f"></a>

## `Die`

Identita `SYMBOL-b6fe13b65e9b372f`. Historické řádky předchozího inventáře 216–228. Původní kvalifikace: `Otisk-Zdroju.Die`.

**Účel.** Řízeně zastaví widgetový skript po vysvětlení a úklidu procesního prostředí.

**Vstupy a jednotky.** Text:string, Jak:string[]; prostředí JAVA_TOOL_OPTIONS.

**Výsledek.** exit 1.

**Postup.** Vypíše STOP a pokyny, zavolá Uklid a ukončí.

**Vedlejší účinky.** Konzole, odstranění procesní proměnné, exit.

**Chyby a meze.** Nezachytává všechny neočekávané chyby. Pozdější či explicitně samostatný neúspěšný model nemusí volat `Die` přímo; po zápisu evidence jej ale zachytí samostatná červená větev s `exit 1`.

**Volající.** Brány, chybějící nástroje/klíč, neznámý model a chyba prvního implicitního fenix modelu.

**Čas a souběh.** Synchronní, bez návratu předchozích PRG či pracovního adresáře.

<a id="symbol-9ac8f174f033c3ab"></a>

## `Vyber-IdAplikace`

Identita `SYMBOL-9ac8f174f033c3ab`. Řádky na HEAD `aed4a67c6` 289–412.

**Účel.** Určí ID aplikace Connect IQ pro sestavení (RUN4-UUID, 30. 10. 2026). Chybějící klíč v `glucobite.config.json` sám doplní a uloží (RUN6-ID, 3. 11. 2026), aby dva lidé stavějící ze stejného repozitáře neměli na hodinkách stejné ID.

**Vstupy a jednotky.** ProjektDir, ConfigPath, Klic (`GB_GARMIN_WIDGET_ID`) a ZastupneId (veřejné zástupné UUID repozitáře). Čte `manifest.xml`, `monkey.jungle` a konfiguraci jako JSON. Sama nic nevypisuje; text Chyby ale u neplatného nebo zástupného ID uvádí jeho hodnotu a volající ho vypíše přes `Die`.

**Výsledek.** Objekt s poli Rezim (`vychozi` nebo `vlastni`), Id, IdManifest, Jungle, Manifest, Chyba a Ulozeno (prázdné, `vytvoreno` nebo `prevzato`).

**Postup.** Z manifestu vezme `id` jediného prvku `iq:application`. Chybí-li konfigurace nebo není platný JSON, vrátí Chybu. Při chybějícím či prázdném klíči musí mít manifest právě jedno platné UUID: je-li to zástupné ID, vytvoří nové náhodné UUID v4 (`vytvoreno`), jinak ID z manifestu převezme (`prevzato`), a uloží ho přes `Uloz-IdDoKonfigurace`. Hodnotu převede na malá písmena a ověří tvar 8-4-4-4-12 i to, že nejde o zástupné ID. Shoda s manifestem znamená režim `vychozi` a překlad přes `monkey.jungle`. Jiné platné UUID vytvoří `manifest.vlastni.xml` (změněné jen `id`) a `monkey.vlastni.jungle` (změněný jen `project.manifest`) a vrátí režim `vlastni`.

**Vedlejší účinky.** Může zapsat konfiguraci a dva soubory v adresáři projektu, které jsou v `.gitignore`; zapisuje je jen při změně, v UTF-8 bez BOM.

**Chyby a meze.** Sama nic neukončuje: neprázdná Chyba znamená, že volající zastaví build přes `Die`. Když se ID nepodaří uložit, nestaví se s jednorázovým ID. `monkey.jungle` musí mít právě jeden řádek `project.manifest = manifest.xml`. Brány verze a modelů dál čtou původní `manifest.xml`. Funkce neověřuje, že ID odpovídá aplikaci, kterou hodinky už mají.

**Volající.** Hlavní tok skriptu před překladem. Stejná funkce je bajtově shodně i v `garmin-cifernik/build-cifernik.ps1`.

**Čas a souběh.** Synchronní; dvě souběžná sestavení nad stejnou konfigurací nic nezamyká.

<a id="symbol-706fadfcae7a98a4"></a>

## `Uloz-IdDoKonfigurace`

Identita `SYMBOL-706fadfcae7a98a4`. Řádky na HEAD `aed4a67c6` 414–492.

**Účel.** Zapíše jeden klíč s ID aplikace do `glucobite.config.json` cíleně, bez přeformátování ostatního obsahu (RUN6-ID, 3. 11. 2026).

**Vstupy a jednotky.** ConfigPath, Klic a Hodnota (řetězec UUID ověřený volajícím).

**Výsledek.** Prázdný řetězec při úspěchu, jinak česká věta s důvodem; hodnoty konfigurace nevypisuje.

**Postup.** Přečte bajty, zapamatuje si BOM a text dekóduje jako striktní UTF-8; musí jít o JSON objekt. Zjistí konec řádku a odsazení. Existující klíč s hodnotou `null` nebo řetězcem přepíše na místě, jiný tvar je chyba; chybějící klíč přidá jako poslední člen objektu. Nový text před zápisem znovu rozebere a ověří, že klíč má novou hodnotu a ostatní klíče, jejich pořadí i hodnoty se nezměnily. Zapíše dočasný soubor vedle a nahradí jím původní (`[IO.File]::Replace`), potom soubor znovu přečte a klíč ověří.

**Vedlejší účinky.** Přepis konfigurace; při chybě nahrazení se pokusí smazat dočasný soubor. Zálohu původního souboru nevytváří.

**Chyby a meze.** Chyba čtení, neplatný JSON, nečekaný tvar klíče, nesouhlasná kontrola i chyba zápisu se vrací textem, ne výjimkou. Hodnota se vkládá bez escapování, proto spoléhá na tvar UUID.

**Volající.** `Vyber-IdAplikace`, jen když klíč chybí nebo je prázdný.

**Čas a souběh.** Nahrazení souboru je jeden krok; souběžné zápisy jiných nástrojů do konfigurace nehlídá.

<a id="symbol-71c9c2771c9d7f19"></a>

## `Cti-BE32`

Identita `SYMBOL-71c9c2771c9d7f19`. Historické řádky předchozího inventáře 550–552. Původní kvalifikace: `Otisk-Zdroju.Cti-BE32`.

**Účel.** Přečte čtyři bajty jako nezáporné big-endian celé číslo pro hlavičku PRG.

**Vstupy a jednotky.** B:byte[] a O:long, předpoklad čtyř dostupných pozic.

**Výsledek.** Long součet bajtů s vahami 2^24,2^16,2^8,1.

**Postup.** Každý bajt převede na long a sečte násobky.

**Vedlejší účinky.** Žádný I/O či změna pole.

**Chyby a meze.** Vlastní bounds/negativní offset kontrola není. Význam a dostupnost pozic kontroluje volající PRG smyčka; žádný parse úplného formátu.

**Volající.** G6 pro tag/len/bgData/bgCode sekce0xD000D00D.

**Čas a souběh.** Synchronní aritmetika; velikost bajtů není měření běhové haldy.

<a id="symbol-811f34670ba29c82"></a>

## `Otisk-Zdroju.@ForEach-Object:collectSourceFiles`

Identita `SYMBOL-811f34670ba29c82`. Řádky 231–231 (HEAD `b035f4456`). Původní kvalifikace: `Otisk-Zdroju.@ForEach-Object:collectSourceFiles`.

**Účel.** Přidá soubor rekurzivně nalezený pod source/resources do seznamu widgetového otisku.

**Vstupy a jednotky.** $_ FileInfo a List[string] soubory.

**Výsledek.** Přidaná FullName.

**Postup.** Zavolá soubory.Add($_.FullName).

**Vedlejší účinky.** Paměťový seznam.

**Chyby a meze.** Samostatně neprovádí hash ani kontrolu existence jiných vstupů. Get-ChildItem nemá Force; hidden soubory se tímto voláním explicitně nevynucují.

**Volající.** Otisk-Zdroju, pro každou existující Slozky položku.

**Čas a souběh.** Sekvenčně při enumeraci, bez zmrazení vstupů.

<a id="symbol-ddf8fb98b3fc49ca"></a>

## `<script>.@Where-Object:countBackgroundCodeLines`

Identita `SYMBOL-ddf8fb98b3fc49ca`. Řádky 810–810 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@Where-Object:countBackgroundCodeLines`.

**Účel.** Propustí řádky pro orientační počet background kódu.

**Vstupy a jednotky.** $_ z Get-Content každého vybraného modulu.

**Výsledek.** Boolean: není začátek // a není pouze whitespace.

**Postup.** Dvě negované regex shody spojené -and.

**Vedlejší účinky.** Žádné změny zdrojů.

**Chyby a meze.** Blokové komentáře a řádky s inline komentářem nepřekládá. Počet řádků není počet bajtů ani runtime peak/limit haldy.

**Volající.** G3b pro BgFiles odvozené anotací plus AppBase.

**Čas a souběh.** Jednorázový textový součet, baseline 2272 a tolerance 150 aplikuje až volající.

<a id="symbol-60214e6d1aed6dba"></a>

## `<script>.@Where-Object:selectPrgHeaderCandidates`

Identita `SYMBOL-60214e6d1aed6dba`. Řádky 1002–1002 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@Where-Object:selectPrgHeaderCandidates`.

**Účel.** Vybere jen modely klasifikované překladovou větví jako úspěšné pro čtení hlavičky PRG.

**Vstupy a jednotky.** $_ výsledkový objekt s Ok.

**Výsledek.** Truthiness Ok.

**Postup.** Where-Object vrátí vlastnost.

**Vedlejší účinky.** Následný volající pak čte soubory PRG, tento filtr I/O nemá.

**Chyby a meze.** Ok se odvozuje od compiler exit a dostupnosti souboru/hash; neznamená instalaci, validovaný formát ani runtime paměť.

**Volající.** G6 foreach před čtením jednotlivých PRG.

**Čas a souběh.** Po ukončení celé překladové smyčky a Uklid.

<a id="symbol-1366912e22b8c007"></a>

## `<script>.@Where-Object:countSuccessfulModels`

Identita `SYMBOL-1366912e22b8c007`. Řádky 1068–1068 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@Where-Object:countSuccessfulModels`.

**Účel.** Vybere úspěšné výsledky k výpočtu poměru v evidenci.

**Vstupy a jednotky.** $_ z vysledky.

**Výsledek.** Položky s truthy Ok; hlavní skript je obalí `@()` a spočítá Count (R4N-11: i jediný úspěšný model dá v PowerShellu 5.1 počet 1).

**Postup.** Provede jednoduchou filtraci podle vlastnosti.

**Vedlejší účinky.** Bez změny výsledků.

**Chyby a meze.** Počet neprokazuje nahrání na hodinky. Pro explicitní Model může být 0/1 a skript nemusí volat Die.

**Volající.** Výpočet uspech v EVIDENCE.

**Čas a souběh.** Po G6. Samotný záznam výsledku modelu se nepřepisuje, ale nadlimitní nebo neznámý stav nyní zastaví celý skript před evidencí.

<a id="symbol-ea4ef6f412501d57"></a>

## `<script>.@ForEach-Object:formatModelEvidence`

Identita `SYMBOL-ea4ef6f412501d57`. Řádky 1092–1094 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@ForEach-Object:formatModelEvidence`.

**Účel.** Sestaví jednotlivou část evidenčního detailu pro každý model.

**Vstupy a jednotky.** $_ s Model/Ok/Kb/Sha.

**Výsledek.** Model Kb kB s inline SHA12, nebo Model SELHAL.

**Postup.** Větví podle Ok; hlavní skript spojí položky &lt;br&gt;.

**Vedlejší účinky.** Pouze text evidence v paměti.

**Chyby a meze.** SHA má 12hex, nikoli plný digest nebo podpis. kB je zaokrouhlené Length/1KB (KiB). Formát nevaliduje, že soubor je právě nově vytvořen.

**Volající.** EVIDENCE před Zapis-Evidenci.

**Čas a souběh.** Původní pořadí překladové smyčky, bez nového časového razítka pro každý model.

<a id="symbol-9a1ac6ee630bb71a"></a>

## `<script>.@Where-Object:selectInstallTargets`

Identita `SYMBOL-9a1ac6ee630bb71a`. Řádky 1147–1147 (HEAD `b035f4456`). Původní kvalifikace: `<script>.@Where-Object:selectInstallTargets`.

**Účel.** Omezí závěrečný seznam doporučených PRG k ručnímu kopírování na úspěšné modely.

**Vstupy a jednotky.** $_ z vysledky; mapování KamPatri čte vnější foreach.

**Výsledek.** Položky s Ok.

**Postup.** Where-Object vrátí vlastnost Ok.

**Vedlejší účinky.** Jen výběr do konzolového návodu; kopírování se neprovádí.

**Chyby a meze.** Neskenuje připojené hodinky ani neověřuje jejich model/verzi. Závěrečný text o jediném způsobu ověření není důkazem současného serverového kontraktu.

**Volající.** Závěr skriptu po HOTOVO.

**Čas a souběh.** Po evidenci; reálné nahrání a ověření leží mimo skript.

<a id="symbol-29bcbbbe020fed65"></a>

## `build-widget.ps1::<script-entry>`

Identita `SYMBOL-29bcbbbe020fed65`. Řádky 1–1160 (HEAD `b035f4456`). Původní kvalifikace: `build-widget.ps1::<script-entry>`.

**Účel.** Orchestruje modelové Connect IQ překlady widgetu, varovnou G3b a blokující G6, evidenci a následné ruční pokyny.

**Vstupy a jednotky.** Model:string nepovinný; Vse/Force/Preinstalace:switch; Klic:string (cesta k podpisovému klíči, výchozí `GlucoBiteWidget\developer_key`); `glucobite.config.json` (`GB_API_BASE_URL`, volitelně `GB_GARMIN_WIDGET_ID`); manifest/WIDGET_VERSION/changelog/evidence/source/resources/monkey.jungle, dostupný SDK/Java a existence lokálního developer_key. Sedm ručně vyjmenovaných modelů včetně vivoactive6.

**Výsledek.** `bin/GlucoBiteWidget-<model>.prg` pro úspěšné modely a modelová evidence. Zelené `HOTOVO` vzniká jen při úspěchu všech požadovaných modelů; částečný výsledek po evidenci končí červeně s `exit 1`. Nahrání do `GARMIN/APPS` skript neprovádí.

**Postup.** Porovná dvě verze, changelog a podmíněnou G3c již nasazené verze; G3b varovně počítá řádky. Ověří existenci klíče a neshodu s pojmenovanými UNIKLY kopiemi a vybere `monkeyc.bat` lexikograficky z SDK stromu. Před každou kompilací odstraní starý cílový PRG; chyba odstranění je STOP a návrat překladače 0 bez nového souboru se změní na neúspěch. První implicitní chyba zastaví hned, pozdější nebo explicitní neúspěch dovolí dokončit modelovou smyčku a evidenci, ale pak skončí `exit 1`. Po `Uklid` G6 čte vybraná big-endian pole PRG, sbírá hodnoty nad 30 500 B i neznámé výsledky a po dokončení měření blokuje před evidencí. Při úplném modelovém úspěchu následuje nový otisk, evidence, `HOTOVO` a ruční instalační pokyny.

**Vedlejší účinky.** Při skutečném spuštění compiler čte podpisový klíč a vytváří PRG; procesní PATH se může doplnit JBR, Uklid odstraní JAVA_TOOL_OPTIONS bez obnovení původní hodnoty; Set-Location na WidgetDir bez závěrečného návratu. Tento přezkum žádný klíč/PRG nepřečetl ani build nespustil.

**Chyby a meze.** `Force` pouze toleruje chybějící nadpis verze v existujícím changelogu; chybějící soubor changelogu zastaví i s `Force`; `Preinstalace` je výslovné obejití G3c. Skript nekontroluje přesnou verzi JDK/SDK a lexikografické pořadí není semver maximum. Starý cílový PRG maže před kompilací; chyba smazání zastaví a návrat 0 bez nového souboru se počítá jako selhání. G3b a chyba zápisu evidence samy neblokují. G6 blokuje známý součet nad 30 500 B i neznámý výsledek u úspěšného modelu. Částečný modelový výsledek se může zapsat jako `NEUPLNE`, ale závěr je červený `exit 1`, ne zelené `HOTOVO`. Výchozí poznámka `vsech sest` je zastaralá; poměr se počítá z aktuálního seznamu (FIND-D3-847). Skript nepotvrzuje runtime haldu, hodinky ani plnou podpisovou identitu.

**Současný kód** (HEAD `b035f4456`): Před překladem skript ověří adresu serveru z `glucobite.config.json` a vygeneruje z šablony `source\GlucoBiteServer.mc`. ID aplikace hodinek vybírá `Vyber-IdAplikace` z `GB_GARMIN_WIDGET_ID` (RUN4-UUID): shodné s manifestem znamená beze změny, jiné platné UUID přeloží přes `manifest.vlastni.xml` a `monkey.vlastni.jungle`; chybějící klíč skript doplní a uloží do konfigurace (RUN6-ID), a když zápis nejde, zastaví. `-Klic` s jinou cestou zapne vlastní podpisový klíč, který musí dostat i sestavení ciferníku. Bez `-Model` a `-Vse` se staví výchozí sada sedmi modelů; `-Vse` přidá všechny modely z `<iq:products>` v manifestu.

**Volající.** Přímé spuštění; scripts/deploy-backend.ps1 pouze vytiskne ruční doporučení. Aktuální CI widget build nevolá.

**Čas a souběh.** Implicitně fenix847mm, potom venusq2, fenix843mm, fenix8solar47mm, fenix8solar51mm, fenix8pro47mm, vivoactive6; explicitní Model jediný člen. Sekvenční native volání bez timeoutu/zámku; průběžné zdroje se mohou změnit.


