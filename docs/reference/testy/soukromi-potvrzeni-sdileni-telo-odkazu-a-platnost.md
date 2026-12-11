# Testy soukromí: potvrzení sdílení v těle požadavku na odkaz a textové kontroly platnosti a zneplatnění

**Vlastník oblasti:** vývoj / testy těla požadavku na veřejný reportový odkaz (potvrzení sdílení a vynechané zdroje), otázky na nepoužívané zdroje a textových kontrol platnosti, zneplatnění a uložení URL odkazu v mobilní aplikaci.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/export/potvrzeni_sdileni_test.dart` | `177721c2dc4236645b93978a72525327570fb3f4f01db45b80ce5518b6f34f5c` | 226 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Volba nepoužívaných zdrojů](../mobile/report-nepouzivane-zdroje.md) · [Obrazovka exportu](../mobile/export-obrazovka.md) · [Vydané odkazy](../mobile/vydane-odkazy.md) · [Stavy a volby exportu](../../medicina/export-stavy-a-volby.md)

Jeden mobilní testový modul hlídá tělo požadavku na vytvoření veřejného odkazu na report, otázku na nepoužívané zdroje a to, že obrazovka exportu nemá natvrdo zapsanou platnost odkazu, nabízí cestu ke zneplatnění a ukládá vrácené URL. Dávka ho zařadila do domény soukromí. Reference vychází z ruční četby současného zdroje. **Tato testová sada zde nebyla spuštěna.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o soukromí

Žádný z testů nedokládá ochranu soukromí obecně. S ochranou údajů souvisí jen několik konkrétních asercí nad čistými funkcemi aplikace nebo nad textem zdrojových souborů:

- [Modul 1, případ 1](#symbol-513db854c242dc2d): tělo požadavku na veřejný odkaz nese `sharing_acknowledged: true` i tehdy, když se nic nevynechává.
- [Modul 1, případ 3](#symbol-dbb0afe283c000b1): nepotvrzené sdílení se v těle pošle jako `false`, ne jako chybějící klíč.
- [Modul 1, případ 4](#symbol-00ab179c8010c891): rozhodnutí `cancelled` nevyrobí v těle klíč `exclude_sources`, ani když seznam zdrojů není prázdný.
- [Modul 1, případ 6](#symbol-a09663946ec1401b): text obrazovky exportu bez řádkových komentářů neobsahuje tři pevné zápisy platnosti a obsahuje `expires_at`; je to textová kontrola zdroje, ne běh.
- [Modul 1, případ 7](#symbol-bd1fe9734d424336): pokud text obrazovky slibuje zrušení odkazu, musí v něm být i `VydaneOdkazyPage` a klíč dlaždice seznamu; opačný směr se nehlídá.
- [Modul 1, případ 8](#symbol-1458c3a3c02c8a04): text repozitáře obsahuje `/revoke` a text stránky seznamu volání `_repo.zneplatni(`.
- [Modul 1, případ 9](#symbol-b18f8cd8878bd1f0): text obrazovky exportu obsahuje volání `zapamatujUrl(`.

Aserce běží nad čistou funkcí sestavení těla, nad funkcí rozhodnutí o otázce nebo nad textem zdrojových souborů. Případy nevolají server, nevytvářejí ani neruší odkaz a nespouštějí obrazovku. Žádný test nedokládá, že veřejný odkaz vznikne jen po potvrzení; dokládá jen tvar těla, které by aplikace poslala. Testový soubor neobsahuje hesla, tokeny ani e-maily. Klíče zdrojů `garmin` a `oura` nejsou citlivé hodnoty.

V souboru je 19 evidovaných identit: 11 terminálních test cases, 1 vlastní pomocná funkce, 4 registrační kořeny (`main` a tři skupiny) a 3 vnořené closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Testy nepracují s glykémií, sacharidy ani inzulínem. Jedinou číselnou hodnotou je počet dnů s daty (3) v pomocné funkci a řetězce o platnosti (7 dní, 48 hodin) v textové kontrole. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision) — tělo požadavku podle volby zahrnout, vynechat nebo zrušit a otázka jen při neprázdném seznamu (případy 1.1–1.5, 1.10 a 1.11).
- [CALC-EXPORT-LINK-STATE](../../medicina/export-stavy-a-volby.md#calc-export-link-state) — platnost odkazu ze serveru, zneplatnění ve Vydaných odkazech a místně uložené URL (případy 1.6–1.9; jen textová kontrola zdroje).

Vazba na kartu znamená jen společné téma; případy kartu nepřepočítávají. Komentáře testu uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `potvrzeni_sdileni_test.dart`

**Zdroj:** `mobile/test/presentation/export/potvrzeni_sdileni_test.dart`

Jedenáct případů ve třech skupinách. Skupiny 1 a 3 volají přímo čisté funkce [`buildGenerateBodyForDecision`](../mobile/report-nepouzivane-zdroje.md#symbol-7e13de4d161d7af0) a [`shouldAskAboutUnusedSources`](../mobile/report-nepouzivane-zdroje.md#symbol-0f4986268cab8f0c) nad položkami z pomocné funkce [`_zdroj`](#symbol-ca6bd285a7f06dd9). Skupina 2 čte tři zdrojové soubory aplikace jako text (`File(…).readAsStringSync()` s relativní cestou `lib/…`, tedy z pracovního adresáře `mobile`) a hledá v nich řetězce; produkční kód nespouští. Modul nemá `setUp`, mocky ani předvolby. Hlavičkový komentář souboru (ř. 1–26) popisuje historii změny a chování serveru při chybějícím poli; jde o tvrzení autora testu. Server se zde nečetl, viz přijatá reference [`_potvrzeni_sdileni`](../backend/report-export-tokeny-csv.md#symbol-6fa136bf79071cd8).

### Dohledatelné test cases

<a id="symbol-513db854c242dc2d"></a>
#### 1. Potvrzení jde v těle, i když se nic nevynechává

**ID:** `SYMBOL-513db854c242dc2d` · **Volání:** ř. 41 · **Callback:** `41–55` · **Skupina:** [`main.@group:1`](#symbol-f66b41498e43dedd) · **Původní název:** `potvrzení jde ven i když se nic nevynechává`

**Příprava:** Rozhodnutí `ExportUnusedSourcesDecision.include`, prázdný seznam zdrojů a `acknowledged: true`.

**Požadovaný assert contract:** Tělo z [`buildGenerateBodyForDecision`](../mobile/report-nepouzivane-zdroje.md#symbol-7e13de4d161d7af0) má `sharing_acknowledged` rovné `true` a neobsahuje klíč `exclude_sources`.

**Meze:** Komentář o dřívějším chování (tělo `null`) je historická poznámka. Parametr `clientVersion` se nepředává a klíč `sharing_ack_client` případ nekontroluje. Vazba: [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision).

<a id="symbol-ece3a74c6be2efe1"></a>
#### 2. Vynechání a potvrzení jdou v těle společně

**ID:** `SYMBOL-ece3a74c6be2efe1` · **Volání:** ř. 57 · **Callback:** `57–65` · **Skupina:** [`main.@group:1`](#symbol-f66b41498e43dedd) · **Původní název:** `vynechání i potvrzení jdou ven společně`

**Příprava:** Rozhodnutí `exclude`, dva zdroje z [`_zdroj`](#symbol-ca6bd285a7f06dd9) (`garmin`, `oura`) a `acknowledged: true`.

**Požadovaný assert contract:** Tělo má `sharing_acknowledged` rovné `true` a `exclude_sources` rovné `<String>['garmin', 'oura']`.

**Meze:** Dva zdroje; pořadí je součástí rovnosti seznamů. Duplicitní klíče ani větší seznam se neověřují. Vazba: [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision).

<a id="symbol-dbb0afe283c000b1"></a>
#### 3. Nepotvrzené sdílení se pošle jako `false`, ne jako chybějící pole

**ID:** `SYMBOL-dbb0afe283c000b1` · **Volání:** ř. 67 · **Callback:** `67–79` · **Skupina:** [`main.@group:1`](#symbol-f66b41498e43dedd) · **Původní název:** `⛔ nepotvrzeno se pošle jako false, ⛔ ne jako chybějící pole`

**Příprava:** Rozhodnutí `include`, prázdný seznam a `acknowledged: false`.

**Požadovaný assert contract:** Tělo obsahuje klíč `sharing_acknowledged` a jeho hodnota je `false`.

**Meze:** Reakci serveru (odmítnutí `false`, převzetí chybějícího pole jako neznámého dokladu) uvádí jen komentář; server se tu nevolá. Podle přijaté reference [`_potvrzeni_sdileni`](../backend/report-export-tokeny-csv.md#symbol-6fa136bf79071cd8) server `false` odmítne stavem 422 a při chybějícím údaji vrátí neznámý doklad bez blokace. Vazba: [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision).

<a id="symbol-00ab179c8010c891"></a>
#### 4. Rozhodnutí `cancelled` nevyrobí vynechání zdrojů

**ID:** `SYMBOL-00ab179c8010c891` · **Volání:** ř. 81 · **Callback:** `81–90` · **Skupina:** [`main.@group:1`](#symbol-f66b41498e43dedd) · **Původní název:** `⛔ zrušený dialog nevyrobí vynechání z nepozornosti`

**Příprava:** Rozhodnutí `cancelled`, jeden zdroj z [`_zdroj`](#symbol-ca6bd285a7f06dd9) (`garmin`) a `acknowledged: true`.

**Požadovaný assert contract:** Tělo neobsahuje klíč `exclude_sources`.

**Meze:** Hodnotu `sharing_acknowledged` případ nekontroluje. Že volající při `cancelled` export vůbec nespustí, uvádí jen komentář; podle přijaté reference [`_ExportPageState._generateReport`](../mobile/export-obrazovka.md#symbol-64e466ff31005118) volající při `cancelled` skončí před odesláním požadavku. Vazba: [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision).

<a id="symbol-47b90325590621b4"></a>
#### 5. Prázdný seznam při volbě „Vynechat“ nevyrobí prázdné pole

**ID:** `SYMBOL-47b90325590621b4` · **Volání:** ř. 92 · **Callback:** `92–102` · **Skupina:** [`main.@group:1`](#symbol-f66b41498e43dedd) · **Původní název:** `prázdný seznam při „Vynechat" nevyrobí prázdné pole`

**Příprava:** Rozhodnutí `exclude`, prázdný seznam a `acknowledged: true`.

**Požadovaný assert contract:** Tělo neobsahuje klíč `exclude_sources` a `sharing_acknowledged` je `true`.

**Meze:** Jak by server vyložil prázdný seznam, uvádí jen komentář; server se nevolá. Vazba: [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision).

<a id="symbol-a09663946ec1401b"></a>
#### 6. Kód obrazovky exportu nemá natvrdo tři zápisy platnosti a obsahuje `expires_at`

**ID:** `SYMBOL-a09663946ec1401b` · **Volání:** ř. 119 · **Callback:** `119–142` · **Skupina:** [`main.@group:2`](#symbol-c8f98fcc6f42abd7) · **Původní název:** `⛔ v kódu není natvrdo žádný počet dní ani hodin`

**Příprava:** Text `lib/presentation/pages/export/export_page.dart` načtený jako řetězec; vynechají se z něj řádky, které po odsazení začínají `//` (closure [`main.@group:2.@test:1.@where:1`](#symbol-25a2f813dc63a439)).

**Požadovaný assert contract:** Takto očištěný text neobsahuje žádný ze tří řetězců `Platnost 7 dni`, `Platnost 7 dní` a `Platí 48 hodin` a obsahuje `expires_at`.

**Meze:** Textová kontrola zdroje, ne běh obrazovky. Hledají se jen tři pevné zápisy; jiný natvrdo zapsaný počet dní nebo hodin by neodhalila, přestože název mluví o žádném počtu. Přítomnost `expires_at` nedokládá, že se hodnota čte nebo zobrazuje. Komentář na ř. 123 uvádí, že se nehledá v komentářích; filtr ale vynechá jen celé řádkové komentáře, komentář za kódem na témže řádku a blokový komentář zůstanou. Platí kód (FIND-D3-1540). Podle přijaté reference [`_ExportPageState._popisPlatnosti`](../mobile/export-obrazovka.md#symbol-7b8406ebabdc0d5a) obrazovka převádí serverové `expires_at` na popis platnosti. Komentář o zkrácení platnosti na serveru je historická poznámka. Vazba: [CALC-EXPORT-LINK-STATE](../../medicina/export-stavy-a-volby.md#calc-export-link-state).

<a id="symbol-bd1fe9734d424336"></a>
#### 7. Když kód obrazovky exportu slibuje zrušení odkazu, obsahuje i `VydaneOdkazyPage` a klíč dlaždice seznamu

**ID:** `SYMBOL-bd1fe9734d424336` · **Volání:** ř. 144 · **Callback:** `144–179` · **Skupina:** [`main.@group:2`](#symbol-c8f98fcc6f42abd7) · **Původní název:** `⭐ slib o zneplatnění má KRYTÍ v kódu`

**Příprava:** Týž text `export_page.dart`, očištěný stejně (closure [`main.@group:2.@test:2.@where:1`](#symbol-9b30afc4c98d8452)).

**Požadovaný assert contract:** Pokud očištěný text obsahuje `Zrušit ho můžete` nebo `Vydané odkazy`, musí obsahovat i `VydaneOdkazyPage` a `export_vydane_odkazy_tile`. Pokud neobsahuje ani jeden z obou zápisů, případ skončí příkazem `return` bez aserce.

**Meze:** Jednosměrná implikace nad přesnými řetězci: zmizí-li oba zápisy slibu, test projde bez ohledu na obrazovku. Komentář na ř. 147 uvádí, že věta a obrazovka nikdy nezmizí jedna bez druhé, a na ř. 152–154, že se měří na slovese, ne na formulaci; kód ale hledá dva pevné zápisy a hlídá jen směr slib ⇒ cesta. Platí kód (FIND-D3-1541). Že vstup do seznamu na stránku opravdu vede, dokládá jen výskyt jmen v textu; podle přijaté reference [`_ExportPageState.build.@onTap:1`](../mobile/export-obrazovka.md#symbol-caed7a39fa228d93) vstup otevírá [`VydaneOdkazyPage`](../mobile/vydane-odkazy.md#symbol-c5caf96f10964dfa). Vazba: [CALC-EXPORT-LINK-STATE](../../medicina/export-stavy-a-volby.md#calc-export-link-state).

<a id="symbol-1458c3a3c02c8a04"></a>
#### 8. Text repozitáře obsahuje `/revoke` a text stránky seznamu `_repo.zneplatni(`

**ID:** `SYMBOL-1458c3a3c02c8a04` · **Volání:** ř. 181 · **Callback:** `181–196` · **Skupina:** [`main.@group:2`](#symbol-c8f98fcc6f42abd7) · **Původní název:** `⭐ obrazovka seznamu opravdu umí zneplatnit`

**Příprava:** Text `lib/data/repositories/vydane_odkazy_repository.dart` a text `lib/presentation/pages/export/vydane_odkazy_page.dart`, oba bez očištění od komentářů.

**Požadovaný assert contract:** Text repozitáře obsahuje `/revoke` a text stránky obsahuje `_repo.zneplatni(`.

**Meze:** Výskyt kdekoli v souboru, i v komentáři nebo v jiné metodě; že právě `zneplatni()` volá endpoint revoke, jak říká komentář, test nedokládá. Podle přijatých referencí [`VydaneOdkazyRepository.zneplatni`](../mobile/vydane-odkazy.md#symbol-764ee27428d148fe) posílá požadavek na `/api/v1/export/tokens/{id}/revoke` a [`_VydaneOdkazyPageState._zneplatni`](../mobile/vydane-odkazy.md#symbol-714dfdc20e8dd716) po potvrzení volá repozitář. Vazba: [CALC-EXPORT-LINK-STATE](../../medicina/export-stavy-a-volby.md#calc-export-link-state).

<a id="symbol-b18f8cd8878bd1f0"></a>
#### 9. Kód obrazovky exportu obsahuje volání `zapamatujUrl(`

**ID:** `SYMBOL-b18f8cd8878bd1f0` · **Volání:** ř. 198 · **Callback:** `198–212` · **Skupina:** [`main.@group:2`](#symbol-c8f98fcc6f42abd7) · **Původní název:** `⭐ URL se ukládá hned po vytvoření — jinak ji už nikdo nedostane`

**Příprava:** Text `export_page.dart`, očištěný stejně jako v případu 1.6 (closure [`main.@group:2.@test:4.@where:1`](#symbol-64f2d626f2409ab4)).

**Požadovaný assert contract:** Očištěný text obsahuje `zapamatujUrl(`.

**Meze:** Že se URL ukládá hned po vytvoření, uvádí jen název; pořadí vůči požadavku na vytvoření odkazu se neověřuje. Komentář o tom, co server o tokenu drží, je tvrzení autora testu. Podle přijaté reference [`_ExportPageState._generateReport`](../mobile/export-obrazovka.md#symbol-64e466ff31005118) se URL po odpovědi předá [`VydaneOdkazyRepository.zapamatujUrl`](../mobile/vydane-odkazy.md#symbol-bf433cb03b813d77). Vazba: [CALC-EXPORT-LINK-STATE](../../medicina/export-stavy-a-volby.md#calc-export-link-state).

<a id="symbol-95b47aad4d252859"></a>
#### 10. Pro prázdný seznam nepoužívaných zdrojů funkce rozhodne neptat se

**ID:** `SYMBOL-95b47aad4d252859` · **Volání:** ř. 216 · **Callback:** `216–220` · **Skupina:** [`main.@group:3`](#symbol-b21a6583ee321527) · **Původní název:** `prázdný seznam ⇒ ⛔ žádný dialog`

**Příprava:** Prázdný seznam `const []`.

**Požadovaný assert contract:** [`shouldAskAboutUnusedSources`](../mobile/report-nepouzivane-zdroje.md#symbol-0f4986268cab8f0c) vrátí `false`.

**Meze:** Podle přijaté reference [`shouldAskAboutUnusedSources`](../mobile/report-nepouzivane-zdroje.md#symbol-0f4986268cab8f0c) funkce vrací jen to, zda seznam není prázdný. Vazba: [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision).

<a id="symbol-74376244d79964e8"></a>
#### 11. Pro neprázdný seznam nepoužívaných zdrojů funkce rozhodne zeptat se

**ID:** `SYMBOL-74376244d79964e8` · **Volání:** ř. 222 · **Callback:** `222–224` · **Skupina:** [`main.@group:3`](#symbol-b21a6583ee321527) · **Původní název:** `neprázdný seznam ⇒ zeptat se`

**Příprava:** Seznam s jednou položkou z [`_zdroj`](#symbol-ca6bd285a7f06dd9) (`garmin`).

**Požadovaný assert contract:** [`shouldAskAboutUnusedSources`](../mobile/report-nepouzivane-zdroje.md#symbol-0f4986268cab8f0c) vrátí `true`.

**Meze:** Jedna položka se třemi dny dat; nulový nebo záporný počet dnů se neověřuje. Vazba: [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision).

### Vlastní pomocné definice a registrace

<a id="symbol-ca6bd285a7f06dd9"></a>
#### `_zdroj`

**ID:** `SYMBOL-ca6bd285a7f06dd9` · **Umístění:** `32–37` · **Role:** pomocná definice

Sestaví položku [`UnusedSourceWithData`](../mobile/report-nepouzivane-zdroje.md#symbol-7ed9395b324b2d22) (konstruktor [`UnusedSourceWithData.new`](../mobile/report-nepouzivane-zdroje.md#symbol-7ebabddd06c0c5e1)) s klíčem i popiskem rovnými argumentu, záměrem `dont_use` a třemi dny s daty. Podle výskytu jména ve zdroji ho používá 3 z 11 případů modulu (č. 2, 4, 11).

<a id="symbol-95446e0d0a7b7882"></a>
#### `main`

**ID:** `SYMBOL-95446e0d0a7b7882` · **Umístění:** `39–226` · **Role:** registrační kořen

Registrační kořen: registruje tři skupiny s jedenácti případy. Nemá `setUp`, `tearDown` ani lokální funkce. Hlavičkový komentář souboru (ř. 1–26) a oddílový komentář před skupinou 2 (ř. 105–117) jsou historické poznámky autora testu, ne výsledek této reference.

<a id="symbol-f66b41498e43dedd"></a>
#### `main.@group:1`

**ID:** `SYMBOL-f66b41498e43dedd` · **Volání:** ř. 40 · **Umístění:** `40–103` · **Role:** registrační kořen

Skupina `tělo požadavku na vytvoření odkazu` registruje případy 1.1–1.5 nad [`buildGenerateBodyForDecision`](../mobile/report-nepouzivane-zdroje.md#symbol-7e13de4d161d7af0).

<a id="symbol-c8f98fcc6f42abd7"></a>
#### `main.@group:2`

**ID:** `SYMBOL-c8f98fcc6f42abd7` · **Volání:** ř. 118 · **Umístění:** `118–213` · **Role:** registrační kořen

Skupina `platnost odkazu se bere ZE SERVERU` registruje případy 1.6–1.9; čtyři případy čtou zdrojové soubory aplikace jako text.

<a id="symbol-b21a6583ee321527"></a>
#### `main.@group:3`

**ID:** `SYMBOL-b21a6583ee321527` · **Volání:** ř. 215 · **Umístění:** `215–225` · **Role:** registrační kořen

Skupina `kdy se appka vůbec ptá na nepoužívané zdroje` registruje případy 1.10 a 1.11 nad [`shouldAskAboutUnusedSources`](../mobile/report-nepouzivane-zdroje.md#symbol-0f4986268cab8f0c).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ. Ordinál `@where:N` se počítá ve zdrojovém pořadí uvnitř vlastníka (štítek je jméno volané metody). Pojmenované vnořené funkce ani třídy modul nemá.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-25a2f813dc63a439"></a>`SYMBOL-25a2f813dc63a439` · 126 | `main.@group:2.@test:1.@where:1`, filtr `where` | [případ 1.6 `main.@group:2.@test:1`](#symbol-a09663946ec1401b) | Vrátí `true` pro řádek, který po `trimLeft()` nezačíná `//`; ponechané řádky se spojí zpět do textu, ve kterém případ hledá. |
| <a id="symbol-9b30afc4c98d8452"></a>`SYMBOL-9b30afc4c98d8452` · 160 | `main.@group:2.@test:2.@where:1`, filtr `where` | [případ 1.7 `main.@group:2.@test:2`](#symbol-bd1fe9734d424336) | Vrátí `true` pro řádek, který po `trimLeft()` nezačíná `//`; ponechané řádky se spojí zpět do textu, ve kterém případ hledá. |
| <a id="symbol-64f2d626f2409ab4"></a>`SYMBOL-64f2d626f2409ab4` · 207 | `main.@group:2.@test:4.@where:1`, filtr `where` | [případ 1.9 `main.@group:2.@test:4`](#symbol-b18f8cd8878bd1f0) | Vrátí `true` pro řádek, který po `trimLeft()` nezačíná `//`; ponechané řádky se spojí zpět do textu, ve kterém případ hledá. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „natvrdo“, „opravdu“ nebo „hned“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Čtyři případy skupiny 2 ověřují produkční kód jen textovou přítomností nebo nepřítomností zápisu ve zdrojovém souboru, ne jeho během; meze to uvádějí. Komentáře o nálezu z 19. 9. 2026, o zkrácení platnosti odkazu na serveru a o reakci serveru na chybějící pole jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `472c9978d` a shodují se se zmrazeným pinem. Přiřazení všech 19 existujících identit k případům, pomocné funkci, registracím a vnořeným closure zachovává doprovodná evidence modulu. Nejde o plošné vyřazení testů ani o tvrzení, že pomocnou funkci lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, server, HTTP klienta, zařízení ani proměnné prostředí. Soubory `export_page.dart`, `vydane_odkazy_repository.dart` a `vydane_odkazy_page.dart`, které případy skupiny 2 čtou za běhu, ani produkční `export_unused_sources_dialog.dart` a serverový router exportu se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
