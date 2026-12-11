# Reference sestavení Face: pět funkcí a pět celých souborů

[Uživatelský postup](../../uzivatel/garmin-cifernik.md) · [Technický výklad](../../technika/garmin-cifernik.md) · [Sestavení](../../instalace/garmin-cifernik.md) · [Reference](../README.md)

Pět funkcí bylo vymezeno skutečným PowerShell parserem (0 chyb), jejich těla a pět vlastních konfiguračních/top-level jednotek byly významově přečteny. Skript, jeho brány, překladač ani přístup ke klíčům nebyly spuštěny. Jednotky manifest/jungle/XML a hlavní tok skriptu jsou popsány samostatně od pojmenovaných funkcí. Stránka tak celkem popisuje sedm funkcí: k pěti výše přibyly `Vyber-IdAplikace` a `Uloz-IdDoKonfigurace` (RUN4-UUID a RUN6-ID) s kartami z ručního čtení zdroje na HEAD `aed4a67c6`; parser se pro ně nespouštěl. Nadpis stránky zůstává kvůli stabilní kotvě; jeho „pět funkcí“ je počet z parserového vymezení před RUN4 a RUN6.

Tato stránka popisuje autorský skript `garmin-cifernik/build-cifernik.ps1`. Veřejný skript `scripts/sestav-hodinky.ps1` (verze skriptu 1.0.0) je samostatná cesta a `build-cifernik.ps1` nevolá. Přeloží kopii projektu ciferníku spolu s widgetem stejným vlastním klíčem uživatele a s vlastním ID ciferníku; klíč majitele projektu odmítne. Projektová zkouška 13. 11. 2026 ve virtuálním počítači jím přeložila ciferník 0.3.0 pro jediný model `fenix9pro43mm` (zpráva `docs/navody/apk-sestaveni/vm-zkousky/PRO-AGENTA-kompletni-pruchod-2026-11-13.md`, commit `1c15cd308`). Nahrání do hodinek ani výběr ciferníku zkouška neověřila. Rozsah a meze zkoušky popisuje [postup widgetu](../../instalace/garmin-widget.md); funkce veřejného skriptu popisuje [jeho reference](sestav-hodinky.md).

<a id="symbol-79b791c7530d2355"></a>
## `Head`

**ID:** `SYMBOL-79b791c7530d2355` · **Zdroj:** `garmin-cifernik/build-cifernik.ps1:79`

```powershell
function Head ($t)
```

Oddělí etapu sestavení ve výpisu.

**Vstupy, výsledek, účinky a meze:** Parametr t vypíše po prázdném řádku jako barevný nadpis. Nemění zdroje, výstupní soubory ani stav bran. Jde pouze o uživatelský výstup skriptu.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-498fc61c0850d7b6"></a>
## `Ok`

**ID:** `SYMBOL-498fc61c0850d7b6` · **Zdroj:** `garmin-cifernik/build-cifernik.ps1:80`

```powershell
function Ok   ($t)
```

Vypíše kladnou zprávu konkrétního kroku.

**Vstupy, výsledek, účinky a meze:** Text doplní předponou OK a zelenou barvou. Samotné zavolání nepotvrzuje nativní build či instalaci; jeho význam závisí na podmínce volajícího. Nevrací strukturovaný výsledek.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-12d2e205ad0de818"></a>
## `Warn`

**ID:** `SYMBOL-12d2e205ad0de818` · **Zdroj:** `garmin-cifernik/build-cifernik.ps1:81`

```powershell
function Warn ($t)
```

Vypíše upozornění pokračujícího sestavení.

**Vstupy, výsledek, účinky a meze:** Text zobrazí žlutě s předponou vykřičníků. Nevyvolává výjimku, nezvyšuje čítač neúspěchu a samo nezastavuje build; například chybějící Java z Android Studia dovolí použití PATH.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-d0f26f234a1fd986"></a>
## `Die`

**ID:** `SYMBOL-d0f26f234a1fd986` · **Zdroj:** `garmin-cifernik/build-cifernik.ps1:82`

```powershell
function Die  ($t)
```

Při nesplněné vstupní podmínce ukončí skript.

**Vstupy, výsledek, účinky a meze:** Vypíše červený STOP s důvodem, zavolá Uklid a exit 1. Většinou jej volají vstupní brány před vytvářením výstupů. Jde o příkaz ukončení procesu skriptu, nikoli navrácení jednotlivého modelu nebo smazání již vytvořených souborů.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-e209eff5a1bd7145"></a>
## `Uklid`

**ID:** `SYMBOL-e209eff5a1bd7145` · **Zdroj:** `garmin-cifernik/build-cifernik.ps1:83`

```powershell
function Uklid
```

Odstraní JAVA_TOOL_OPTIONS ze současného procesu sestavení.

**Vstupy, výsledek, účinky a meze:** Nejprve přečte původní hodnotu, potom Remove-Item Env:JAVA_TOOL_OPTIONS s potlačením chyby a oznámí výsledek; při původní neprázdné hodnotě ji zahrne do textu. Neobnovuje předchozí hodnotu ani nesahá na trvalé systémové proměnné. Volá ji Die a finally po překladech. Dokumentace tuto funkci nespouštěla a žádnou skutečnou hodnotu tohoto prostředí nečetla.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-15849128c448608e"></a>
## `Vyber-IdAplikace`

**ID:** `SYMBOL-15849128c448608e` · **Zdroj:** `garmin-cifernik/build-cifernik.ps1:89–212` (HEAD `aed4a67c6`)

```powershell
function Vyber-IdAplikace
```

Určí ID aplikace ciferníku z klíče `GB_GARMIN_FACE_ID` v `glucobite.config.json` (RUN4-UUID) a chybějící klíč doplní a uloží (RUN6-ID).

**Vstupy, výsledek, účinky a meze:** Přijímá ProjektDir, ConfigPath, Klic a ZastupneId, vrací objekt Rezim/Id/IdManifest/Jungle/Manifest/Chyba/Ulozeno. Bez konfigurace nebo s neplatným JSON vrátí Chybu. Prázdný klíč: z manifestu převezme jeho UUID, u veřejného zástupného ID vytvoří nové náhodné UUID, a uloží ho přes `Uloz-IdDoKonfigurace`; když uložení selže, vrátí Chybu. Hodnota musí mít tvar UUID a nesmí být zástupným ID. Shoda s manifestem znamená překlad přes `monkey.jungle`, jiné UUID vytvoří `manifest.vlastni.xml` a `monkey.vlastni.jungle`. Sama nic neukončuje; při Chybě volající zastaví přes `Die`. Tělo je bajtově shodné s funkcí ve `garmin-widget/build-widget.ps1`. Dokumentace skript nespouštěla.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-30924eb76f1bfef4"></a>
## `Uloz-IdDoKonfigurace`

**ID:** `SYMBOL-30924eb76f1bfef4` · **Zdroj:** `garmin-cifernik/build-cifernik.ps1:214–292` (HEAD `aed4a67c6`)

```powershell
function Uloz-IdDoKonfigurace
```

Cíleně zapíše jeden klíč s ID aplikace do `glucobite.config.json` (RUN6-ID).

**Vstupy, výsledek, účinky a meze:** Přijímá ConfigPath, Klic a Hodnota, vrací prázdný řetězec nebo text chyby. Zachová BOM, konce řádků, odsazení a ostatní klíče: existující klíč přepíše na místě, chybějící přidá na konec objektu. Před zápisem nový text znovu rozebere a porovná ostatní klíče, zapíše dočasný soubor a nahradí jím původní, potom zápis ověří čtením. Chyby vrací textem, hodnoty konfigurace nevypisuje a zálohu nevytváří. Volá ji jen `Vyber-IdAplikace`. Tělo je bajtově shodné s funkcí ve `garmin-widget/build-widget.ps1`. Dokumentace skript nespouštěla.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-5537d3353079be3c"></a>
## `logical-unit`

**ID:** `SYMBOL-5537d3353079be3c` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/manifest.xml`

Deklaruje samostatnou identitu, podporované modely a oprávnění ciferníku.

**Vstupy, výsledek, účinky a meze:** Manifest formátu 3 má typ watchface, vstup GlucoBiteFaceApp, verzi 0.3.0 a minApiLevel 5.0.0. `<iq:products>` vyjmenovává 69 modelů, stejný seznam a pořadí jako manifest widgetu 1.31.0. Oprávnění jsou pouze ComplicationSubscriber a SensorHistory; Communications a Background deklarované nejsou. Jméno/ikona odkazují do resources, jazyky jsou ces/eng. `build-cifernik.ps1` z manifestu čte verzi a seznam modelů bez komentářů: bez parametrů přeloží výchozí sadu sedmi modelů z proměnné `$Models` (venusq2, fenix843mm, fenix847mm, fenix8solar47mm, fenix8solar51mm, fenix8pro47mm a vivoactive6), která musí být podmnožinou manifestu; `-Model` přijme kterýkoli model manifestu, `-Vse` přeloží všechny a oba přepínače zároveň skript zastaví. Veřejný `scripts/sestav-hodinky.ps1` přijme jen model, který je v manifestu widgetu i ciferníku a je stažený v SDK Manageru. Seznam modelů není zkouškou podpisu, soukromé viditelnosti komplikace GB DATA, rozložení nebo spotřeby na hodinkách; GB DATA vyžaduje stejný podpis widgetu a Face.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

**Aktuální změna manifestu:** Proti 0.2.1 se změnily verze (0.2.1 → 0.3.0), seznam produktů (sedm → 69), komentáře a od commitu `ebe35caee` (17. 11. 2026) i ID aplikace: manifest nese veřejné zástupné ID `00000000-0000-4000-8000-000000000002`. Skutečné ID doplní `build-cifernik.ps1` z klíče `GB_GARMIN_FACE_ID` v `glucobite.config.json` do vygenerovaného `manifest.vlastni.xml` mimo Git. Typ, vstup, API minimum, oprávnění a jazyky jsou po odstranění komentářů shodné s 0.2.1 a šest MC souborů Face se nezměnilo. Předchozí 0.2.1 proti 0.2.0 změnila verzi a přidala produkt vivoactive6. Instalaci ani skutečnou kompatibilitu konkrétního podpisu manifest sám neprokazuje.

**Časové zařazení:** Face **0.3.0** projekt sestavil **17. 11. 2026 ve 21:54** pro sedm modelů výchozí sady s vlastním ID aplikace (`EVIDENCE-BUILDU-CIFERNIK.md`); podle `CHANGELOG-CIFERNIK.md` ho majitel 18. 11. 2026 ráno nahrál na své hodinky vívoactive 6 (spolu s widgetem 1.31.0); předtím tam byl ciferník **0.2.1**. Dříve zdroj zkušebně přeložila projektová matice (27. 10. 2026, překlad a simulátor) a zkouška ve virtuálním počítači 13. 11. 2026 pro `fenix9pro43mm`. Předchozí ciferník 0.2.1 se sedmi modely byl na hodinkách majitele (vívoactive 6) podle hlášení od 26. 10. 2026. Významový záznam této karty popisuje manifest 0.3.0 na HEAD `828e9871a`.

<a id="symbol-4b730ff2643b7a52"></a>
## `logical-unit`

**ID:** `SYMBOL-4b730ff2643b7a52` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/monkey.jungle`

Určí hlavní manifest sestavovaného ciferníku.

**Vstupy, výsledek, účinky a meze:** Soubor má jedinou deklaraci project.manifest=manifest.xml. Nezahrnuje zdrojový adresář widgetu, takže jde o samostatnou aplikaci; data sdílí prostřednictvím komplikace, nikoli přes společný proces/storage. Výběr modelu a podpisu dodává build skript.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-1e0601bfd9800ba5"></a>
## `logical-unit`

**ID:** `SYMBOL-1e0601bfd9800ba5` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/resources/drawables/drawables.xml`

Propojí zaváděcí ikonu s vlastním SVG zdrojem.

**Vstupy, výsledek, účinky a meze:** Deklaruje bitmap LauncherIcon ze souboru launcher_icon.svg a dithering=none. Manifest používá tento identifikátor jako launcherIcon. SVG bylo zachováno jako původní zdrojový asset; tím není provedena kontrola skutečného vykreslení či kontrastu na hodinkách. Zdravotní data do ikony nevstupují.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-29c7e2e5a7562091"></a>
## `logical-unit`

**ID:** `SYMBOL-29c7e2e5a7562091` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/resources/strings/strings.xml`

Poskytuje systémové jméno ciferníku.

**Vstupy, výsledek, účinky a meze:** Jediný řetězec AppName zní GlucoBite Face a používá jej manifest. Nepokrývá texty hlavní plochy nebo nabídky: ty jsou přímo ve zdroji. Deklarace angličtiny v manifestu sama nedokládá samostatnou anglickou lokalizaci všech zpráv.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-06b635bc6dbeaf7a"></a>
## `logical-unit`

**ID:** `SYMBOL-06b635bc6dbeaf7a` · **Zdroj:** `garmin-cifernik/build-cifernik.ps1`

Řídí brány, překlad vybraných modelů a zápis evidence sestavení.

**Vstupy, výsledek, účinky a meze:** Volitelný Model vybírá jeden model z `<iq:products>` v manifestu; bez něj se překládá výchozí sada sedmi modelů od fenix8solar47mm po vivoactive6 a `-Vse` přidá všechny modely z manifestu (`-Model` a `-Vse` zároveň zastaví). G1 ověřuje verzi/nadpis changelogu, G2 existenci původního klíče widgetu a označené uniklé kopie, G3 dostupné Java/SDK. Lexikografický výběr SDK není semver maximum. Před překladem modelu založí bin a smaže předchozí cílový PRG. Úspěch hodnotí Test-Path, nikoli samostatně LASTEXITCODE (FIND-D3-694). Finally kolem překladů vrátí pracovní adresář a odstraní JAVA_TOOL_OPTIONS bez obnovy jeho původní hodnoty. Evidence obsahuje verzi, poměr výsledků, velikosti, 12 hexprefixy SHA a trvání; nejvýše pět pokusů zápisu a potom varování. Skript neinstaluje ani neověřuje chování hodinek, podpis proti skutečné instalaci nebo nativní paměť. Zde byl pouze přečten a původní cache znovu použita, nikoli spuštěn nebo znovu parsován.

**Současný kód** (HEAD `b035f4456`): Skript má celkem 455 řádků. Parametr `-Klic` zvolí jiný podpisový klíč; musí být tentýž jako u widgetu, jinak ciferník neuvidí soukromou komplikaci GB DATA. ID aplikace bere `Vyber-IdAplikace` z `GB_GARMIN_FACE_ID` v `glucobite.config.json` (RUN4-UUID): shodné s manifestem znamená překlad přes `monkey.jungle`, jiné platné UUID přes vygenerované `manifest.vlastni.xml` a `monkey.vlastni.jungle`. Chybějící klíč skript doplní (z manifestu převezme ID, u veřejného zástupného ID vytvoří nové UUID) a uloží přes `Uloz-IdDoKonfigurace` (RUN6-ID); nejde-li konfigurace zapsat, zastaví.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.
