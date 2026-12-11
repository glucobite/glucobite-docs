# gb.ps1 — vývojářský obal a jeho vlastní pomocné funkce

`scripts/gb.ps1` vybírá vývojářský příkaz, spouští nebo deleguje odpovídající práci, shromažďuje logy a sestaví krátký souhrn. Některé větve jen zpracují text, jiné při skutečném použití spouštějí procesy, vytvářejí soubory a mohou ukončit sledovaný procesní strom. Zde popisujeme přečtený zdroj; dokumentovaný obal, testy, build ani nasazení nebyly spuštěny, skutečné logy nebyly čteny a procesy nebyly řízeny. Práce na dokumentaci neměnila historii ani index Gitu a neprovedla push.

Celý soubor byl přečten 7. 11. 2026, tehdy měl 917 řádků. RUN9-L10N (commit `0f4a46793`, 9. 11. 2026) přidal tři funkce popsané v oddílu [RUN9-L10N](#run9-l10n) a změnil větev `mobil`; aktuální soubor v HEAD `c23642ff8` má 1013 řádků a čísla řádků níže platí pro něj (B6 posunul původní údaje o +3, resp. +85 za vloženým blokem, a ověřil shodu textu). Z původních osmnácti deklarací funkcí: sedmnáct helperů je vyloženo níže a `SpustFlutterTest` má vlastní [již přijatou úzkou referenci](gb-flutter-testy.md#symbol-3a95ce712da16b80). Devatenáct původních identit v doprovodném katalogu neznamená devatenáct současných funkcí: sedmnáct má zde ručně popsaný aktuální kontext, dvě historické deklarace v nynějším souboru nejsou. Modulový kontext nemá nový LOCAL identifikátor a historické kvalifikace ani rozsahy se nepřejmenovávají.

[Pravidla testového wrapperu](gb-flutter-testy.md) · [Testování](../../vyvoj/testovani.md) · [Sestavovací skripty klientů](../../technika/klientske-sestavovaci-skripty.md) · [Samostatná APK reference](build-apk-skript.md) · [Reference](../README.md)

<a id="gb-ps1-modul"></a>

## Vstupní parametry a hlavní průchod

| Vstup | Zdrojový účel a důležité omezení |
|---|---|
| `Co` | Povinná volba `test`, `analyze`, `mobil`, `push`, `backend`, `dohled`, `apk`, `zdravi` nebo `log`. Zpracování neznamená, že každý rozpoznaný příkaz provede původně zamýšlenou práci: `push` je odmítnutý. |
| `Message` | Text ponechaný pro staré tělo push. Aktuální bezpodmínečné odmítnutí před ním neodemkne. |
| `Vse` | Po normálním zápisu souhrnu může přečíst pouze konkrétní existující soubor se šablonou `$Zaklad-out.txt`; neznamená automatický výpis všech stdout/stderr/raw logů. |
| `MaxChyb` | Celočíselný parametr, v tomto zdroji default 12. Omezuje vybrané lidské výpisy nálezů; nemění počet skutečně načtených testových událostí ani sám neurčuje úspěch sady. |
| `StropTicha` | Celočíselný parametr, zde default 20 minut. Kladná hodnota hlídá dobu bez pozorované změny součtu velikostí logů; nekladná limit vypne. Není to maximální délka celého procesu. |

Deklarace parametrů je součástí PowerShell skriptu; tento přezkum ji neověřoval spuštěním parseru nebo příkazové řádky. Konkrétní nepřípustný vstup či selhání při I/O může skončit mimo dále popsané řízené návraty.

Před dispatch skript nastaví `ErrorActionPreference` na `Stop`, odvodí kořen repozitáře z vlastního umístění a připraví časované logové cesty. `New-Item -Force` vytváří adresář logů ještě před volbou větve. Pak inicializuje společný seznam `script:Radky`, cache průběžných testových informací a textové vzory varování. Ani odmítnutá větev push proto neznamená, že by případné skutečné spuštění nic nezapisovalo.

| Větev `Co` | Dosažitelné volání | Co je doloženo o výsledku |
|---|---|---|
| `test` | `SpustFlutterTest` | Používá již samostatně přijatý kontrakt strojových událostí a návratů. |
| `analyze` | `SpustFlutterAnalyze` | Samostatně interpretuje text analyzéru, dostupný nativní kód a stav runneru. |
| `mobil` | Analýza, při jejím 0 kontrola `SpustGenL10n`, při jejím 0 teprve testy | Při jiném výsledku analýzy nebo kontroly lokalizací testy nevolá a převezme jejich kód (RUN9-L10N). |
| `push` | `SpustPush` | Současná dosažitelná větev vrací 2 před původními Git operacemi. |
| `backend` | `SpustObal` → `scripts/deploy-backend.ps1` | Delegát není tímto textem znovu zdrojově přezkoumán ani skutečně nasazen. |
| `dohled` | `SpustObal` → `admin-dashboard/deploy-dashboard.ps1` | Stejná hranice delegace, vlastní účinky volaného skriptu jsou oddělené. |
| `apk` | `SpustObal` → `mobile/build-apk.ps1` | Nepřidává potvrzení sestavení, instalace ani předání klientských parametrů. |
| `zdravi` | `SpustObal` → `scripts/health-check.ps1` | Název příkazu není nově provedenou zdravotní kontrolou prostředí. |
| `log` | Čtení existujícího posledního souhrnu do `Radky` | Sám nemění počáteční kód 0; starší text není nový výsledek původního nástroje. |

Po normálním návratu z vybrané větve se volá `VypisSouhrn`, případně dodatečný výpis `Vse`, a až potom `exit $kod`. Výjimka při spouštění, čtení nebo zápisu může tuto koncovou sekvenci přerušit. Návrat helperu tedy není totéž jako nezávisle pozorovaný nativní exit celého skriptu.

## Průběžné údaje, souhrn a finální verdikt

`DelkaLogu` sleduje součet délek stdout a stderr; `TichoSekund` podle něj pamatuje poslední pohyb. Obsah se může měnit při stejné délce, součty změn se mohou vyrušit a některý soubor může být nedostupný. Měřidlo neprokazuje, že proces fyzicky nedělá žádnou práci.

`StavTestu` je jiný pomocný ukazatel: rozpoznává některé kompaktní textové tokeny strojových událostí a používá společnou cache. Není to konečný parser výsledku sady. Například jeho `Hotovo` může zahrnovat přeskočené události, zatímco konečný wrapper má jiný ok/fail/skipped kontrakt. [Podrobná reference `SpustFlutterTest`](gb-flutter-testy.md) zůstává autoritou pro jeho úzký výklad; tato kapitola jej znovu nepočítá jako nový audit.

`NajdiVarovani` je textová heuristika vedle hlavních rozhodovacích větví. Filtrované varování samo nezvyšuje počet pádů a nulový nález textového filtru není potvrzením nulových problémů ve všech nástrojích.

## Čas, zápisy a souběh

Runner má limit nehybné velikosti logů, nikoli celkový timeout; pokud logy stále mění velikost nebo je limit vypnutý, může pokračovat dlouho. Po zásahu je seznam cílených PID a počet následně nenalezených PID diagnostická informace, nikoli důkaz úspěšného ukončení každého potomka.

Časované prefixy, společný poslední souhrn, paměťový seznam a cache nemají vlastní zámek nebo atomický snímek. `Set-Content` souhrn přepisuje. Současné běhy se mohou střetnout, a samotná existence souboru neprokazuje, že patří k aktuálnímu úspěšnému běhu. Tato dokumentace žádné skutečné logy ani procesní stavy nečetla.

## Vlastní aktuální helpery

Čísla řádků níže patří výhradně k přečtenému aktuálnímu souboru. Původní dlouhé vnořené kvalifikace a široké rozsahy z historických metadat zůstávají v katalogu; nejsou použity jako důkaz současného zanoření ani přepsány na nové aliasy.

<a id="symbol-18585c7a5a734da2"></a>

### Pis

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 71–71. Historická identita `SYMBOL-18585c7a5a734da2`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Přidá řádek do společného skriptového souhrnu.

**Vstupy:** Řetězec t; nepředání má prázdný výchozí text. Používá script:Radky vytvořený při inicializaci.

**Průběh a větvení:** Jediné Add do Generic.List[string]. Nemá vlastní zpracování souborů ani konzole.

**Výsledek a návrat:** Samostatný souhrnný řádek v paměti; nejde o exit skriptu.

**Dosažitelné účinky:** Mutuje script:Radky. Samotný zápis souhrnu zajišťuje až VypisSouhrn.

**Chyby, čas a souběh:** Předpokládá existující seznam a použitelný převod argumentu na string. Seznam není chráněn zámkem ani odděleným souhrnem pro paralelní volání.

**Vazby a rozsah:** Volají Hlavicka, formátovače i hlavní dispatch; tato funkce nevytváří verdikt procesu.

<a id="symbol-a2a13f50c4f6d6eb"></a>

### Hlavicka

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 73–78. Historická identita `SYMBOL-a2a13f50c4f6d6eb`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Připraví hlavičku oddílu lidského souhrnu.

**Vstupy:** Řetězec t a funkce Pis; script:Radky zůstává společný.

**Průběh a větvení:** Sekvencí Pis přidá prázdný řádek, oddělovač, titulek a další oddělovač.

**Výsledek a návrat:** Pouze příspěvky do paměťového souhrnu; žádný procesní exit.

**Dosažitelné účinky:** Nepíše soubor ani přímo neukončuje běh.

**Chyby, čas a souběh:** Chyby přebírá od Pis; opakovaná volání přidávají další obsah bez resetu.

**Vazby a rozsah:** Současná deklarace na úrovni modulu, řádky 73–78 není důkazem historického zanoření `Pis.Hlavicka`; původní ID/kvalifikace a epocha zůstávají zachované.

<a id="symbol-9d8d7e999a78be0a"></a>

### DelkaLogu

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 100–113. Historická identita `SYMBOL-9d8d7e999a78be0a`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Spočítá součet velikostí dosažitelných položek logových cest.

**Vstupy:** Pole cest, z nichž nepravdivé hodnoty přeskočí.

**Průběh a větvení:** Každou cestu zkouší Get-Item -LiteralPath se Stop; přičte long Length a označí úspěšné čtení. Chyby jednotlivých položek polyká. Pokud se nepodaří nic, vrátí -1L; jinak součet včetně nuly.

**Výsledek a návrat:** Long součet nebo sentinel -1L, nikoli počet řádků či změn obsahu.

**Dosažitelné účinky:** Při skutečném volání by četla metadata souborů; tato dokumentace neotevřela žádný skutečný log.

**Chyby, čas a souběh:** Součet není atomický snímek více souborů. Změny stejných velikostí ani vzájemně vyrušené změny součtu neodhalí. Neúspěšná část pole je tiše vynechána.

**Vazby a rozsah:** SpustSledovane předává stdout+stderr; součet dále vyhodnocuje TichoSekund.

<a id="symbol-bb3d631134856498"></a>

### TichoSekund

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 117–127. Historická identita `SYMBOL-bb3d631134856498`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Sleduje dobu od poslední pozorované změny součtu délek.

**Vstupy:** Mutovatelný stav s Delka a PohybKdy, long delka a datetime ted.

**Průběh a větvení:** Pro zápornou délku vrací 0 bez aktualizace stavu. Při chybějícím času nebo jiné délce aktualizuje oba údaje a vrátí 0. Jinak vypočte TotalSeconds; záporný rozdíl chrání nulou, nezáporný převede [int].

**Výsledek a návrat:** Číselný odhad ticha, ne důkaz nečinnosti procesu nebo přesné floor časování.

**Dosažitelné účinky:** Mění předaný hashtable při prvním platném měření nebo změně délky; nečte soubor ani systémový čas sama.

**Chyby, čas a souběh:** Při stejné délce obsahu neobnoví čas. Návrat hodin může výsledek dočasně nulovat. Sdílený stav není zamčený a nepokrývá celý obsah souborů.

**Vazby a rozsah:** SpustSledovane dodává Get-Date a DelkaLogu; chybějící logové metadata neznamenají automaticky časový limit.

<a id="symbol-ca36bb7d2b8f0292"></a>

### UkonciStrom

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 133–165. Historická identita `SYMBOL-ca36bb7d2b8f0292`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Zdrojově určené ukončení procesu a známých potomků.

**Vstupy:** Kladný kořenový PID; nekladný vstup vrátí prázdnou posloupnost.

**Průběh a větvení:** Zkusí jednorázový CIM snímek ProcessId/ParentProcessId. Při prázdném snímku zkusí Get-Process a dostupnou vlastnost Parent. Frontou shromáždí kořen a potomky, proti cyklům/opakování kontroluje Contains. Potom zkusí taskkill /PID /T /F a v opačném pořadí Stop-Process -Force. Tyto chyby polyká.

**Výsledek a návrat:** Vrací seznam cílených PID, nikoli potvrzení, že všechny skončily. Výstup může být v PowerShell pipeline rozbalen; volající jej obaluje @(...).

**Dosažitelné účinky:** Při vykonání by zjišťovala systémové procesy a násilně je ukončovala. V tomto auditu nebylo provedeno ani zjišťování ani ukončování procesů.

**Chyby, čas a souběh:** Snímek stromu není atomický vůči novým potomkům či opětovnému použití PID. Chyby zjišťování a ukončování se zamlčí, a návrat seznamu proto není úspěšný verdikt.

**Vazby a rozsah:** Pouze SpustSledovane při dosaženém stropu ticha; současný modul neslouží ovládání OneDrive a tento název ani jeho historické helpery neobsahuje.

<a id="symbol-7983a30aca56c1db"></a>

### PocetUkoncenych

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 168–174. Historická identita `SYMBOL-7983a30aca56c1db`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Vyjádří kolik předaných PID nebylo možné znovu získat.

**Vstupy:** Pole int PID, typicky výsledek UkonciStrom.

**Průběh a větvení:** Pro každý Get-Process -Id se SilentlyContinue zvýší čítač, pokud proces nevrátí; catch jej rovněž zvýší. Duplicitní vstupní PID nededuplikuje.

**Výsledek a návrat:** Počet nepřítomných či chybově nezjištěných položek, nikoli nezávisle doložené úspěšné ukončení každého procesu.

**Dosažitelné účinky:** Při skutečném běhu by četla stav procesů; zde nic takového neproběhlo.

**Chyby, čas a souběh:** Měnící se stav, práva či chyba dotazu mohou zvýšit počet stejně jako reálně ukončený proces.

**Vazby a rozsah:** SpustSledovane jej po zásahu použije pro diagnostická pole Ukonceno/Cilu; PisTicho je pak jen interpretuje.

<a id="symbol-69f4948924354a06"></a>

### SpustSledovane

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 176–266. Historická identita `SYMBOL-69f4948924354a06`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Obecný spouštěč potomka s logy, průběhem a limitem nehybné velikosti logů.

**Vstupy:** Program, Argumenty, Adresar, Vystup, Chyby, Popis a volitelný Mera scriptblock; z globálu StropTicha.

**Průběh a větvení:** Start-Process přesměruje stdout/stderr a vrátí objekt procesu. Zkusí jeho Handle, spustí stopwatch a zvolí šířku konzole. Každý průchod čeká půl sekundy, volá Mera se stdout cestou v catch; při prázdném výsledku ukáže velikost stdout. Součet logových velikostí posílá TichoSekund. Kladný StropTicha převádí na sekundy; při dosažení délkového ticha volá UkonciStrom a končí smyčku. Potom omezeně WaitForExit, zastaví čas a při zásahu dopočítá PocetUkoncenych.

**Výsledek a návrat:** Objekt Kod,Sekundy,Zabito,TichoMin,Ukonceno,Cilu,Kde. Kod má sentinel -1, dokud lze přečíst ExitCode ukončeného procesu. Jde o návrat objektu, nikoli exit skriptu.

**Dosažitelné účinky:** Start potomka, zápis stdout/stderr, konzole, čekání; případně čtení logových metadat, vlastní callback a násilné ukončení. Zde nebyl tento postup spuštěn.

**Chyby, čas a souběh:** Start-Process není kryt obecnou catch a může ukončit skript při ErrorActionPreference=Stop. Limit není celkový timeout a při nekladném nastavení se vypne. Mera může mít vlastní efekty; její výjimku runner zamlčí. Zápisy/čtení logů nejsou atomické. WaitForExit po smyčce není záruka, že všichni potomci už skončili.

**Vazby a rozsah:** Používají jej SpustFlutterAnalyze a již přijatý SpustFlutterTest; současný detail testového verdiktu se zde znovu nepřejímá. Mera je pouze průběžná diagnostika.

<a id="symbol-120372ed5e699cdc"></a>

### PocetVyskytu

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 271–285. Historická identita `SYMBOL-120372ed5e699cdc`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Počítá řádky obsahující zadaný doslovný podřetězec.

**Vstupy:** Cesta a jehla; nejde o regulární výraz ani počet jednotlivých shod v řádku.

**Průběh a větvení:** Prázdná/neexistující cesta vrací -1. Otevře File.Open v režimu Open/Read/ReadWrite, čte StreamReaderem po řádcích, každý Contains(jehla) zvýší počet jednou. V finally zavře stream, v catch vrátí -1.

**Výsledek a návrat:** Int počet řádků nebo -1 pro nepoužitelný vstup/selhání.

**Dosažitelné účinky:** Při volání by četla logový soubor se sdílením pro souběžný zápis; zde žádný log neotevřela.

**Chyby, čas a souběh:** Nemá vlastní explicitní encoding v konstruktoru StreamReader. Změny souboru během čtení nejsou atomicky zafixovány; selhání/null jehly může skončit sentinel návratem.

**Vazby a rozsah:** Průběžný fallback testového měřidla; nejedná se o konečný součet unikátních vykonaných testů.

<a id="symbol-7b1181154b5c0d40"></a>

### KratkeJmeno

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 317–322. Historická identita `SYMBOL-7b1181154b5c0d40`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Zkrátí text cesty na poslední část podle obou oddělovačů.

**Vstupy:** Řetězec cesta; funkce jej pouze zpracuje textově.

**Průběh a větvení:** Pro nepravdivou cestu vrátí prázdný text. Najde poslední slash/backslash; při nálezu vrátí substring za ním, jinak původní text.

**Výsledek a návrat:** Řetězec; koncový oddělovač může dát prázdný řetězec.

**Dosažitelné účinky:** Žádný přístup k souboru, normalizace skutečné cesty ani ověření existence.

**Chyby, čas a souběh:** Nekontroluje platnost cesty a neodstraňuje jiné escape sekvence z původně zachyceného JSON textu.

**Vazby a rozsah:** StavTestu používá k popisu právě probíhajícího testu/suity; historický mnohonásobný prefix není současným funkčním zanořením.

<a id="symbol-9aff667f1f4c21cd"></a>

### StavTestu

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 324–418. Historická identita `SYMBOL-9aff667f1f4c21cd`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Přibližné průběžné měřidlo ze zdrojově rozpoznaných kompaktních řádků strojového výstupu.

**Vstupy:** Cesta logu a globální script:StavTestuMinule. Stav je společný, není klíčovaný cestou.

**Průběh a větvení:** Při chybějící cestě/souboru vrátí prázdný text. Znovu prohledá celý log jen při změně délky a současně alespoň dvousekundovém odstupu. Sdíleně čte řádky; požaduje počáteční { a koncové } a používá Contains/regex na kompaktní JSON tokeny, ne ConvertFrom-Json. testStart vloží id/name/suite/time do ordered startů; testDone odstraní start, hidden nepočítá, jinak zvýší Hotovo a neúspěšné/ne-skipped zvýší Padlo. suite uchová cestu. Vybere první zbývající start, rozliší loading prefix, zkrátí jméno a odvodí přibližný počáteční čas z rozdílu maximálního event-time a startu. Potom z cache sestaví text.

**Výsledek a návrat:** Průběžný řetězec nebo prázdný text. Hotovo zde může zahrnovat skipped události a opakovaná ukončení; nelze jej zaměnit s konečnými ok/fail čítači SpustFlutterTest.

**Dosažitelné účinky:** Čtení skutečného logu a mutace společné cache by nastaly až při volání; nebyly vykonány.

**Chyby, čas a souběh:** Stejná délka či změna jiné cesty se shodnou délkou nemusí obnovit cache. Regex vyžaduje určité whitespace/field tvary a nerozbalí JSON escape jako parser. Vstup není atomický snímek, čas není přesná doba jednotlivého testu. Catch vrací prázdný text.

**Vazby a rozsah:** Volá se pouze z již přijatého testového Mera; aktuální vztah helperu je nový vlastní výklad, konečný wrapper se neopakuje jako nově auditovaný. Vrací jen orientaci, ne důkaz kvality sady.

<a id="symbol-1f1b9e14c8ab1c5b"></a>

### NajdiVarovani

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 443–455. Historická identita `SYMBOL-1f1b9e14c8ab1c5b`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Filtruje zdrojové řádky podle pozitivních a šumových textových vzorů.

**Vstupy:** Pole řádků a globální VzoryVarovani/VzorySumu.

**Průběh a větvení:** Prázdné/bílé řádky přeskočí. Nejdřív hledá libovolný šumový vzor operátorem -like s vloženými wildcard; takový řádek zahodí před kontrolou varování. Jinak při první pozitivní shodě přidá Trim řádku a končí hledání dalších pozitivních vzorů. Na konci Select-Object -Unique.

**Výsledek a návrat:** Posloupnost unikátních nalezených textů; PowerShell ji může rozbalit na žádný/jeden/více výstupů. Nejde o počet testových pádů.

**Dosažitelné účinky:** Pouze zpracování dodaného textu, žádné vlastní čtení souboru.

**Chyby, čas a souběh:** Vzory jsou podřetězcová heuristika, nikoli úplná validace všech varování. Šum má přednost i před jinak závažným pozitivním vzorem. Prázdný nález nepotvrzuje čistý log ani úspěch nástroje.

**Vazby a rozsah:** SpustFlutterAnalyze i již přijatý testový wrapper používají tuto filtraci vedle samostatného finálního rozhodování.

<a id="symbol-ee278694390c7a78"></a>

### PisTicho

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 460–485. Historická identita `SYMBOL-ee278694390c7a78`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Přidává do souhrnu vysvětlení zásahu limitem ticha.

**Vstupy:** Očekávaný objekt výsledku runneru, relativní popis logu, bool jeTest a případně průběžná cache.

**Průběh a větvení:** Skládá řádky přes Pis. V testové větvi s použitelnou cache vypíše poslední průběžný stav; jinak alternativní text. Upozorní, pokud diagnostické Ukonceno je menší než Cilu. Nevytváří nový výpočet testového verdiktu.

**Výsledek a návrat:** Jen souhrnné zprávy; žádný vlastní číselný návrat řízeného výsledku a žádný exit.

**Dosažitelné účinky:** Mutuje Radky přes Pis; sama nezastavuje proces ani neotevírá logový soubor.

**Chyby, čas a souběh:** Předpokládá odpovídající pole objektu. Diagnostická čísla a jméno cache mohou být neúplná/zastaralá, obsah zprávy není nová příčina ani nezávislý důkaz ukončení.

**Vazby a rozsah:** Volají oba Flutter handlery po Zabito; má být oddělena od funkce `UkonciStrom` a od výsledku skutečné sady.

<a id="symbol-07e4b6225d2fd884"></a>

### VypisSouhrn

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 487–497. Historická identita `SYMBOL-07e4b6225d2fd884`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Zapíše a zobrazí právě sestavený souhrn.

**Vstupy:** Globální Radky a PosledniSouhrn.

**Průběh a větvení:** Spojí řádky CRLF, Set-Content UTF8 přepíše soubor posledního souhrnu a pak jej vypíše na konzoli včetně rámování.

**Výsledek a návrat:** Soubor i konzolový text, bez vlastního exit kódu.

**Dosažitelné účinky:** Skutečný zápis do sdíleného souboru posledního souhrnu; zde nebyl proveden.

**Chyby, čas a souběh:** Není zámek, atomická výměna ani vazba na ID konkrétního běhu. Chyba zápisu při Stop může zamezit i následnému exit $kod. Současné běhy se mohou přepisovat.

**Vazby a rozsah:** Volá se po normálním dispatch včetně log/push. Současný text v souboru není sám potvrzením dnešního běhu.

<a id="symbol-0fccaa864d8ca687"></a>

### PisVarovani — místní funkce v SpustFlutterTest

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 606–616. Historická identita `SYMBOL-0fccaa864d8ca687`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Lokální formátovač seznamu varování uvnitř již přijaté testové funkce.

**Vstupy:** Používá varovani ze svého vnějšího SpustFlutterTest a Pis.

**Průběh a větvení:** Při nulovém počtu přidá odpovídající text; jinak přidá nadpis, prvních osm řádků a při dalším obsahu informaci o zbytku. Nečte nový soubor a nemění konečný návrat wrapperu.

**Výsledek a návrat:** Jen textové příspěvky do Radky; ne počet pádů nebo procesní exit.

**Dosažitelné účinky:** Mutace souhrnu přes Pis, bez vlastního procesního/logovacího I/O.

**Chyby, čas a souběh:** Je to současná vnořená funkce `SpustFlutterTest`, řádky 606–616; není novou funkcí uvnitř historického prefixu SpustSledovane. Platnost vnějšího scope a připraveného seznamu se předpokládá.

**Vazby a rozsah:** Nový omezený výklad vybraného helperu a jeho současné vazby; žádná opakovaná nová přejímka celého SpustFlutterTest/SYMBOL-3a95.

<a id="symbol-b3c93b6cf7aaf016"></a>

### SpustFlutterAnalyze

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 655–727. Historická identita `SYMBOL-b3c93b6cf7aaf016`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Spuštění analyzéru a zdrojová interpretace jeho textu/známého nativního kódu.

**Vstupy:** Používá SpustSledovane pro flutter analyze a globální cesty/MaxChyb. Nepředává měřicí callback.

**Průběh a větvení:** Zabito vrací 2. Chybějící/prázdný stdout rovněž2 ještě před spojením se stderr. Jinak spojí obojí, hledá řádky error|warning|info na začátku, vyfiltruje doplňková varování a případně je uloží. Čistý závěr vyžaduje text No issues found, žádný nález a nativní kód buď neznámý(null/-1), nebo 0. Cisto vrací 0; alespoň jeden nález vrací 1; jinak2.

**Výsledek a návrat:** Řízený návrat 0/1/2 při běžném průchodu; není to přímé převzetí libovolného nativního exit kódu.

**Dosažitelné účinky:** Spouštění externí analýzy, logy, souhrnný text a případný soubor varování; dokumentace nic z toho neprovedla.

**Chyby, čas a souběh:** Výjimky runneru a čtení/zápisu nemají globální catch. Chybějící stdout může přednostně vrátit2 i při nějakém stderr. Pozitivní souhrnný text bez ověřeného nativního 0 může přesto vyhovět při sentinel neznámém kódu; jde o zdrojové pravidlo, ne provedené ověření analýzy.

**Vazby a rozsah:** Dispatch analyze volá přímo; mobil pokračuje přes `SpustGenL10n` do již přijatých testů pouze při výsledku 0. Varovný text a nález mají rozdílné role; samotný počet varování neurčuje stav.

<a id="symbol-d7df6038644d68c0"></a>

### SpustPush

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 814–924. Historická identita `SYMBOL-d7df6038644d68c0`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Dosažitelné odmítnutí příkazu push s ponechaným nedosažitelným historickým tělem.

**Vstupy:** Globální Message existuje, ale při současném průchodu se neposuzuje před návratem.

**Průběh a větvení:** 729..743: vytvoří hlavičku a odmítavé souhrnné zprávy, bezpodmínečně vrátí 2. Řádky745..838 za tímto návratem obsahují bývalý git add/commit/push/status a obnovy prostředí/pracovního místa, ale normální vstup do této funkce je nevykoná.

**Výsledek a návrat:** Vždy řízený návrat2 po dosažení návratové věty; neprovádí commit/push. Chyba formátovače může skončit dřív výjimkou.

**Dosažitelné účinky:** Dosažitelně pouze souhrnný text. Hlavní skript i pro tuto větev předtím vytvoří adresář logů a později přepíše poslední souhrn.

**Chyby, čas a souběh:** Message ani další příznak neodemkne starý tail. Nedosažitelný kód není povolením nebo podporovaným postupem pro Git.

**Vazby a rozsah:** Větev Co=push a již přijatý popis odmítnutí. Historické OneDrive helpery nejsou ani deklarované v přečteném současném souboru; žádný helper pro ovládání OneDrive zde není volán.

<a id="symbol-24818e017bbece99"></a>

### SpustObal

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 930–965. Historická identita `SYMBOL-24818e017bbece99`; její původní kvalifikace a rozsah se zachovávají.

**Úloha:** Deleguje externí skript a vybere důležité řádky jeho výstupu.

**Vstupy:** Cesta, popis a volitelný text pro kód2; modulové RepoRoot a základ výstupního souboru.

**Průběh a větvení:** Join-Path sestaví cestu. Při neexistenci vrátí 2. Spustí & $plna s přesměrováním všech streamů, načte LASTEXITCODE, změří délku. Při chybějícím/prázdném výstupu vrátí 2. Jinak vybere důležité řádky regex, popíše kód0/2/jiný a vrátí původní $kod. Nepředává další argumenty delegátu.

**Výsledek a návrat:** Řízený2 pro neexistenci/prázdný výstup; jinak nativní LASTEXITCODE, který nemusí být omezený na0/1/2. Samotný návrat funkce není závěrečný exit skriptu.

**Dosažitelné účinky:** Vykonání jiného souboru, jeho vlastní účinky, zápis všech proudů do logu a čtení výstupu; zde jen zdrojový výklad, žádný cizí skript neotevřen ani spuštěn.

**Chyby, čas a souběh:** Není obecný catch, časový limit, nezávislé ověření file-type/containment ani záruka, že každý delegát správně aktualizoval LASTEXITCODE. Obsahuje textový výběr, ne důkaz instalace/nasazení či úspěchu buildů.

**Vazby a rozsah:** Delegáty větví `backend`, `dohled`, `apk` a `zdravi` uvádí tabulka hlavního průchodu. Jejich plné algoritmy nejsou součástí tohoto přezkumu; skutečné logy ani hodnoty prostředí nebyly čteny.

<a id="run9-l10n"></a>

## RUN9-L10N: kontrola generovaných lokalizací ve větvi `mobil`

Stav: repozitář od commitu `0f4a46793` (9. 11. 2026), shodně v HEAD `c23642ff8`. Jde o vývojářský nástroj, který není součástí žádného APK. Podle komentáře ve zdroji vznikl proto, že první build APK 1.44.0+58 (6. 11.) spadl na bráně K-A7-1: generovaný `.dart` byl upravený ručně místo přes `flutter gen-l10n`. Větev `mobil` teď po `SpustFlutterAnalyze` = 0 volá `SpustGenL10n` a testy spustí jen při jejím návratu 0. Jinak vypíše „Test se NESPUSTIL“ a převezme její kód. Samostatné `analyze` a `test` kontrolu nevolají.

<a id="symbol-3a8da965a280ad5a"></a>

### OtiskyL10n

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 743–750. Nová identita `SYMBOL-3a8da965a280ad5a` (B6).

**Úloha:** Otiskne generované lokalizační soubory.

**Vstupy:** Cesta ke složce (volající dává `mobile\lib\l10n`).

**Průběh a větvení:** Chybí-li složka, vrátí prázdnou tabulku. Jinak projde jen soubory *.dart přímo ve složce (ne podsložky).

**Výsledek a návrat:** Hashtable jméno souboru → SHA-256 (Get-FileHash).

**Dosažitelné účinky:** Jen čtení souborů. Dokumentace nic z toho neprovedla.

**Chyby, čas a souběh:** Výjimky čtení nezachytává.

**Vazby a rozsah:** SpustGenL10n (před a po gen-l10n). Dvakrát za běh větve mobil.

<a id="symbol-bb083e34d53e3f1d"></a>

### RozdilL10n

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 752–755. Nová identita `SYMBOL-bb083e34d53e3f1d` (B6).

**Úloha:** Najde změněné, přidané a zmizelé generované soubory.

**Vstupy:** Dvě tabulky z OtiskyL10n.

**Průběh a větvení:** Sjednotí klíče obou tabulek (Sort-Object -Unique) a vybere ty, kde se hodnoty liší; chybějící klíč na jedné straně je rozdíl.

**Výsledek a návrat:** Pole jmen, u nichž se otisk liší.

**Dosažitelné účinky:** Žádné. Dokumentace nic z toho neprovedla.

**Chyby, čas a souběh:** Žádné vlastní.

**Vazby a rozsah:** SpustGenL10n. Jednou za běh.

<a id="symbol-da5980cfbf60d6c6"></a>

### SpustGenL10n

**Aktuální zdroj:** `scripts/gb.ps1`, řádky 757–808. Nová identita `SYMBOL-da5980cfbf60d6c6` (B6).

**Úloha:** Ověří, že generovaný l10n v pracovním stromu je přesně výstup `flutter gen-l10n`.

**Vstupy:** RepoRoot, Zaklad logů, `mobile\.dart_tool\package_config.json`, soubory `mobile\lib\l10n\*.dart`.

**Průběh a větvení:** Bez package_config.json vypíše NEVIME a gen-l10n nespustí (bez něj by formátoval jinak a hlásil falešný rozdíl). Jinak otiskne soubory, spustí `flutter gen-l10n` v `mobile` přes SpustSledovane, znovu otiskne a porovná. Zabitý běh ⇒ PisTicho a 2. Nenulový kód ⇒ CHYBA s posledními šesti řádky výstupu. Žádný .dart po běhu ⇒ NEVIME. Jakýkoli rozdíl ⇒ CHYBA se seznamem souborů a postupem (git diff, texty jen v .arb, pustit znovu). Jinak OK s počtem souborů a časem.

**Výsledek a návrat:** 0 = OK, 1 = CHYBA (gen-l10n selhal nebo něco přepsal), 2 = NEVIME (chybí package_config.json, proces zabit, po běhu žádný .dart).

**Dosažitelné účinky:** Spouští flutter gen-l10n, který generované soubory přepíše; po STOP proto pracovní strom už obsahuje správně přegenerované soubory. Zapisuje logy `<Zaklad>-gen-l10n.txt` a `-stderr.txt`. Dokumentace nic z toho neprovedla.

**Chyby, čas a souběh:** Porovnává pracovní strom, ne poslední commit (změna .arb se správně přegenerovaným .dart projde). S repem porovnává až build APK (K-A7-1).

**Vazby a rozsah:** Větev `mobil` po SpustFlutterAnalyze = 0; testy se spustí jen při návratu 0, jinak skript převezme kód kontroly. Jednou za `gb.ps1 mobil`; `analyze` a `test` samostatně ji nevolají.

## Dvě historické nepřítomné deklarace

<a id="symbol-3be1382ec8b72e0e"></a>

### ZastavOneDrive — v nynějším souboru nepřítomná

Historická identita `SYMBOL-3be1382ec8b72e0e` má zachovaný původní název a rozsah 743–1011. V přečteném souboru (917 řádků 7. 11. 2026) ani v HEAD `c23642ff8` (1013 řádků) nebyla nalezena její deklarace ani příslušný identifikátor. Aktuální dispatch ani helpery na ni nenavazují.

Tento výsledek popisuje pouze nepřítomnost v konkrétním současném snapshotu. Nedokládá datum odstranění, přejmenování, stav synchronizace ani chování jiné verze. Nevzniká nový současný helper, LOCAL nebo alias a tento text neposkytuje žádný postup pro ovládání OneDrive.

<a id="symbol-7c35aa246dde64b9"></a>

### VratOneDrive — v nynějším souboru nepřítomná

Historická identita `SYMBOL-7c35aa246dde64b9` má zachovaný původní název a rozsah 778–1011. V přečteném souboru (917 řádků 7. 11. 2026) ani v HEAD `c23642ff8` (1013 řádků) nebyla nalezena její deklarace ani příslušný identifikátor. Aktuální dispatch ani helpery na ni nenavazují.

Tento výsledek popisuje pouze nepřítomnost v konkrétním současném snapshotu. Nedokládá datum odstranění, přejmenování, stav synchronizace ani chování jiné verze. Nevzniká nový současný helper, LOCAL nebo alias a tento text neposkytuje žádný postup pro ovládání OneDrive.

## Ručně odvozené hranice — NOT_EXECUTED

- Dosažitelný `push` skončí před starým Git tělem bez ohledu na `Message`; přitom globální příprava adresáře a závěrečný souhrn mají vlastní diskové účinky.
- Nedostupná logová metadata mohou ve větvi měření ticha vést k nule; nejde o potvrzení aktivity ani o automatické spuštění časového limitu.
- Stejná délka logu nebo jiná cesta se stejnou délkou nemusí obnovit společnou cache `StavTestu`. Průběžný text se nepoužívá jako nový konečný verdikt.
- `SpustFlutterAnalyze` může podle zdrojového pravidla povolit textově čistý závěr také s neznámým nativním kódem; naopak známý nenulový kód se nerozpoznaným výstupem není automaticky úspěch.
- `SpustObal` může vrátit jiný nativní kód než 0/1/2; při chybějícím či prázdném výstupu má vlastní přednostní větev 2. Dodatečný text pro kód 2 nemění návratovou hodnotu.
- Selhání zápisu posledního souhrnu může zabránit závěrečnému `exit`; seznam řízených návratů helperů proto není úplný seznam všech možných ukončení skriptu.

Jde o ruční výklad zdrojového větvení, nikoli výsledky spuštění testů, práce s reálnými procesy, logy, soubory prostředí nebo nasazeným systémem. Podmíněné hranice nejsou vydávány za nově potvrzené aplikační chyby.

## Návaznosti a poslední doložený stav

[Úzká reference testového wrapperu](gb-flutter-testy.md) zachovává svůj přijatý rozsah a epochu; zde je doplněn celý obal a samostatné helpery. [Samostatná APK reference](build-apk-skript.md) vysvětluje jiný modul. Její dřívější citace řádků volajícího nejsou automaticky současnými rozsahy `gb.ps1`; aktuální volání APK je zde doloženo v `SpustObal` a dispatch, bez nového auditu či spuštění APK skriptu.

Historické identity pouze propojují původní metadatový původ s popsaným kontextem. Tento text neobnovuje staré RAW podpisy, `source_doc`, AST či SEM a samotný návrh katalogu neprovádí C1 join. Důkaz skutečného běhu, testů, sestavení nebo nasazení musí mít vlastní konkrétní čas a podklady; z této statické reference neplyne.
