# Testy mobilu: prostřiky ve výpisech, kalendář statistik, záložky nahoru, zdroj BLS, čitelnost v tmavém režimu, souhlasy a hláška o fotkách při odhlášení

**Vlastník oblasti:** vývoj / testy mobilního UI: skrytí prostřiků pera a dávek k jídlu ve výpisech, kalendář v Statistikách, návrat záložek nahoru, zdroj potravin BLS, kontrast varování na kartě návrhu dávky, dopad a odmítnutí souhlasů, lhůta obnovy souhlasu a věta o fotkách katalogu při odhlášení.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`. Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/odhlaseni_hlaska_fotky_2026_09_24_test.dart` | `8291dde05d40b7d659a63d52d97a80fbc7eae33386caa8685e554c14a10c69a6` | 129 |
| `mobile/test/presentation/b7_prostriky_vypis_2026_09_30_test.dart` | `4f072cffbcb23a3b8c0eaf339123d264f0b22e8450bd16ea160478d958329219` | 500 |
| `mobile/test/presentation/b7_statistiky_kalendar_2026_09_30_test.dart` | `065635ed3b1fbb39e6b64ce572cf02bcbab099fa034d06d04e988af7e966fe91` | 172 |
| `mobile/test/presentation/b7_zalozky_nahoru_2026_09_30_test.dart` | `ec5fecf6a3c79e4babbb81a5f74d2f9706deb289c3129f95d87efc9d7d83d06f` | 284 |
| `mobile/test/presentation/b8_potraviny_bls_2026_10_test.dart` | `763d29e0e6f173c10a35d3bb55bf3236fca3b7abdd19dc61f199cb83af9391b3` | 177 |
| `mobile/test/presentation/citelnost_tmavy_rezim_f1_6_2026_10_07_test.dart` | `d839a9c75d86041d5e18895cfa0bcf3beef263066fb5a42cf351489ef2d59336` | 428 |
| `mobile/test/presentation/consents/dialog_se_opravdu_ukaze_test.dart` | `cec6ef32ac8f06e76623e528505844364de694cf348c7cc0e39e8c154d0f6f4c` | 220 |
| `mobile/test/presentation/consents/dopad_souhlasu_test.dart` | `36e55bdd7cc89b86f4477634e547a98ff708cd6767e17c89eb91fbc8ea147c5a` | 255 |
| `mobile/test/presentation/consents/hlaska_ze_serveru_2026_09_22_test.dart` | `f05075091ebad43a046b1cb99d360506982b293ad6b2e29cc92c8294e4c280c4` | 307 |
| `mobile/test/presentation/consents/lhuta_a_pasek_test.dart` | `613b81851051ca13434731d6af95c276ee113fb438f450fb474da24811024539` | 144 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Prostřiky ve výpisu](../mobile/prostriky-ve-vypisu.md) · [Navigace záložek](../mobile/navigace-zalozek-a-navrat.md) · [Statistiky inzulinu](../mobile/inzulinove-statistiky-ui.md) · [Karta potraviny](../mobile/karta-potraviny.md) · [Karta návrhu](../mobile/karta-navrhu.md) · [Obrazovky souhlasů](../mobile/souhlasy-obrazovky.md) · [Odvolání souhlasu](../mobile/souhlasy-odvolani.md) · [Chybové hlášky](../mobile/odhlaseni-a-chybove-hlasky.md) · [Pozastavení](../mobile/souhlasy-pozastaveni.md) · [Systémové dialogy](../mobile/nastaveni-systemove-dialogy.md)

Deset mobilních testových modulů hlídá větu o fotkách katalogu v dialogu odhlášení, skrytí prostřiků pera a dávek přiřazených k jídlu ve výpisech Deníku a Přehledu (čisté funkce, volbu v Nastavení a Deník nad databází v paměti), kalendář v pohledu Den Statistik, návrat Menu a Přehledu nahoru po ťuknutí na záložku, zdroj potravin BLS na kartě a v atribuci, kontrast varování na kartě návrhu dávky v tmavém i světlém tématu a obrazovky souhlasů (dialog odvolání, popis dopadu, chyba 403 `consent_required`, věta serveru při odmítnutí, lhůta obnovy a pásek pozastavení). Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o souhlasech a údajích, které opouštějí telefon

Žádný z testů nedokládá ochranu soukromí obecně. Se souhlasy a s údaji, které telefon odesílá nebo přestává odesílat, souvisí jen několik konkrétních asercí nad lokalizací, čistými funkcemi a obrazovkami s atrapou serveru:

- [Modul 1, případ 1.1](#symbol-488d8ab986bb8f56): věta při odhlášení musí říct, že nahrané fotky katalogu se po přihlášení vrátí ze serveru a nenahraná offline fotka se ztratí, a nesmí slibovat zálohu všeho; ověřuje se jen text lokalizace.
- [Modul 7, případ 7.3](#symbol-8e2b0b13b5a42a72): odvolání souhlasu s integracemi, které zastaví sběr dat, odejde podruhé až po potvrzení v dialogu; po zrušení (případ 7.2) druhý požadavek neodejde.
- [Modul 8, případ 8.7](#symbol-fda93bd7cf981f8d): u účelu `third_party_integrations` (senzory) nesmí být prosba ani doporučení.
- [Modul 8, případ 8.10](#symbol-74dd63f9c809ce58): chybějící souhlas (403 `consent_required`) se nehlásí jako vypršené přihlášení; případy 8.11–8.14 hlídají název účelu, cestu do Nastavení a obyčejné 403.
- [Modul 9, případ 9.2](#symbol-7ec2b21aff840657): odmítnuté udělení souhlasu se na obrazovce netváří jako uložené: přepínač zůstane vypnutý.
- [Modul 10, případ 10.1](#symbol-650bfbbdb22cbe3e): bez zapnuté lhůty obnovy souhlasu se v dialogu neukáže karta s lhůtou ani slovo `pozastavíme`.

Ostatní moduly (prostřiky, kalendář, záložky, BLS a kontrast) soukromí neověřují; patří sem jako testy mobilního UI téže dávky. Obrazovky souhlasů běží bez `AuthInterceptor`, jak uvádějí hlavičky modulů 7 a 9; obnova přihlášení se tu nezkouší. Adresa `example.invalid` v modulech 7 a 9 je vyhrazená testovací doména, ne skutečný server.

V souborech je 222 evidovaných identit: 79 terminálních test cases, 62 vlastních pomocných definic (atrapy a třídy na oko s konstruktory a metodami, funkce modulů a lokální funkce `main`, skupin a `setUp`), 43 registračních kořenů (mobilní `main`, jejich skupiny, `setUp` a `tearDown`) a 38 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Dávka inzulinu a IOB jsou v U, glykémie v mmol/l, sacharidy a porce v g, výška řádku v logických pixelech, čas v minutách nebo dnech podle testu. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-DOSE-FEED-VISIBLE-ROWS](../../technika/prostriky-ve-vypisu.md#calc-dose-feed-visible-rows) — výběr samostatných řádků, skrytí a započtení prostřiků a stabilizace výřezu (modul 2, případy 1–8, 15 a 17–18).
- [CALC-MEAL-LINKED-DOSE-SUM](../../technika/prostriky-ve-vypisu.md#calc-meal-linked-dose-sum) — součet dávek navázaných na jídlo bez prostřiků a smazaných dávek (modul 2, případ 9).
- [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md) — volba obnovy nebo resetu větve a signál návratu nahoru po ťuknutí na záložku přes `TabNavigace.onTabTapped` a `NavratNaZacatek` (modul 4, případy 1–6).
- [CALC-MOBILE-NUTRITION-SNAPSHOT-DAY](../../technika/vyziva-mobilni-jadro.md) — živiny skutečné porce; karta potraviny ukazuje sacharidy porce `25,3 g` (modul 5, případ 2).

Ostatní případy (texty lokalizace a hlášek, kalendář, zdrojová pojistka záložek, texty a ikony karty potraviny, kontrast barev a obrazovky souhlasů) vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `odhlaseni_hlaska_fotky_2026_09_24_test.dart`

**Zdroj:** `mobile/test/odhlaseni_hlaska_fotky_2026_09_24_test.dart`

Případy čtou lokalizovaný text `logoutConfirmPhotos` přes `lookupAppLocalizations` pro jazyky `cs`, `en` a `sk`, porovnávají ho se soubory ARB a v posledním případu vykreslí [`LogoutConfirmDialog`](../mobile/nastaveni-systemove-dialogy.md#symbol-fb4e04591b6a05b2). Hlavička souboru (ř. 1–30) uvádí důvod: podle ní se fotky položek katalogu od nasazení backendu 23. 9. 2026 nahrávají na server a po přihlášení stahují zpět, kdežto fotka pořízená offline, která se ještě nenahrála, se odhlášením ztratí. Tato tvrzení o serveru a o `AuthRepositoryImpl._clearLocalPhotos` jsou z komentáře; produkční kód se zde nečetl. Výčet mutací v hlavičce je historie ověřování testu. Konstanty `_jazyky`, `_musiObsahovat` a `_nesmiObsahovat` (ř. 42–66) nejsou samostatné identity; doc komentář `_musiObsahovat` (ř. 44) uvádí „co MUSÍ zaznít“ u návratu po přihlášení i u ztráty nenahrané fotky.

### Dohledatelné test cases

<a id="symbol-488d8ab986bb8f56"></a>
#### 1.1 Text při odhlášení nelže o fotkách, říká návrat i ztrátu a neslibuje zálohu všeho

**ID:** `SYMBOL-488d8ab986bb8f56` · **Volání `test`:** ř. 71 · **Callback:** `71–84` · **Skupina:** [`main.@group:1`](#symbol-f7aaa43c7384ec68) · **Původní název:** `$kod — nelže, říká obojí, neslibuje zálohu všeho`

**Příprava:** Cyklus skupiny registruje případ pro jazyky `cs`, `en` a `sk` z konstanty `_jazyky`; text `logoutConfirmPhotos` z `lookupAppLocalizations(Locale(kod))`.

**Požadovaný assert contract:** Text neodpovídá žádnému regulárnímu výrazu z `_nesmiObsahovat` daného jazyka (v češtině `jen tady`, `uložené jen`, `všechn` a `zálohuj`, v angličtině `only here`, `stored only`, `\ball\b`, `backed up` a `backup`, ve slovenštině `len tu`, `uložené len`, `všetk` a `zálohuj`) a odpovídá každému výrazu z `_musiObsahovat` (v češtině `na server`, `po přihlášení`, `zpět`, `offline`, `nenahran` a `ztratí`; v angličtině `server`, `log in`, `come back`, `offline`, `not been uploaded` a `lost`; ve slovenštině `na server`, `po prihlásení`, `späť`, `offline`, `nenahran` a `stratí`).

**Meze:** Jde jen o textovou shodu výrazů v lokalizaci, ne o skutečný průběh odhlášení ani nahrávání fotek. Výrazy „všechn“, „zálohuj“, `\ball\b`, „backed up“, „backup“ a „všetk“ se hledají bez ohledu na velikost písmen, ostatní s ní. Vazba: případ porovnává text lokalizace s regulárními výrazy; nejde o výpočet.

<a id="symbol-fe833e2090256adc"></a>
#### 1.2 Anglický a slovenský text nejsou kopie češtiny

**ID:** `SYMBOL-fe833e2090256adc` · **Volání `test`:** ř. 87 · **Callback:** `87–94` · **Skupina:** [`main.@group:1`](#symbol-f7aaa43c7384ec68) · **Původní název:** `en a sk nejsou zkopírovaná čeština`

**Příprava:** Texty `logoutConfirmPhotos` pro `cs`, `en` a `sk` z `lookupAppLocalizations`.

**Požadovaný assert contract:** Anglický i slovenský text se liší od českého a anglický neobsahuje žádný znak z třídy `[ěščřžýáíéůúňťď]`.

**Meze:** Slovenský text se na diakritiku ani na shodu s angličtinou nekontroluje. Vazba: případ porovnává texty lokalizace; nejde o výpočet.

<a id="symbol-fd412afbe270b2c3"></a>
#### 1.3 Soubor ARB a ručně upravený generovaný Dart mají stejný text

**ID:** `SYMBOL-fd412afbe270b2c3` · **Volání `test`:** ř. 99 · **Callback:** `99–109` · **Skupina:** [`main.@group:2`](#symbol-e015604b4d360af2) · **Původní název:** `kod`

**Příprava:** Cyklus skupiny registruje případ pro jazyky `cs`, `en` a `sk`; čte se soubor `lib/l10n/app_$kod.arb` relativně k pracovnímu adresáři `mobile` a dekóduje se jako JSON.

**Požadovaný assert contract:** Soubor existuje a hodnota klíče `logoutConfirmPhotos` v ARB se rovná textu z `lookupAppLocalizations` téhož jazyka.

**Meze:** Původní název je proměnná `kod` (kód jazyka), ne řetězec. Textová kontrola souborů: generátor lokalizací se nespouští a jiné klíče se neporovnávají. Vazba: případ porovnává soubor ARB s generovaným textem; nejde o výpočet.

<a id="symbol-0df14a75f4e207ff"></a>
#### 1.4 Dialog odhlášení českou větu o fotkách opravdu ukazuje

**ID:** `SYMBOL-0df14a75f4e207ff` · **Volání `testWidgets`:** ř. 114 · **Callback:** `114–127` · **Skupina:** [`main.@group:3`](#symbol-514fdc6bb40c6be2) · **Původní název:** `cs: bullet s fotkami je v dialogu`

**Příprava:** `MaterialApp` s českým locale a lokalizacemi aplikace, v `Scaffold` přímo [`LogoutConfirmDialog`](../mobile/nastaveni-systemove-dialogy.md#symbol-fb4e04591b6a05b2); `pumpAndSettle`.

**Požadovaný assert contract:** Text `logoutConfirmPhotos` české lokalizace je ve stromu právě jednou a žádný text neobsahuje `jen tady`.

**Meze:** Jen čeština a jen přítomnost textu; tlačítka a průběh odhlášení se nezkoušejí. Vazba: případ ověřuje jen vykreslení textu v dialogu; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-b7b37f10e9b84177"></a>
#### `main`

**ID:** `SYMBOL-b7b37f10e9b84177` · **Umístění:** `68–129` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-f7aaa43c7384ec68"></a>
#### `main.@group:1`

**ID:** `SYMBOL-f7aaa43c7384ec68` · **Volání:** ř. 69 · **Umístění:** `69–95` · **Role:** registrační kořen

Skupina `A + B + C — text hlášky` registruje 2 případy (č. 1.1, 1.2). Případ 1.1 registruje cyklem přes `_jazyky` pro jednotlivé jazyky zvlášť; registrace sdílejí jedno ID.

<a id="symbol-e015604b4d360af2"></a>
#### `main.@group:2`

**ID:** `SYMBOL-e015604b4d360af2` · **Volání:** ř. 97 · **Umístění:** `97–111` · **Role:** registrační kořen

Skupina `D — 🪤 ARB a ručně upravený generovaný Dart říkají totéž` registruje 1 případ (č. 1.3). Případ 1.3 registruje cyklem přes `_jazyky` s názvem podle kódu jazyka; registrace sdílejí jedno ID.

<a id="symbol-514fdc6bb40c6be2"></a>
#### `main.@group:3`

**ID:** `SYMBOL-514fdc6bb40c6be2` · **Volání:** ř. 113 · **Umístění:** `113–128` · **Role:** registrační kořen

Skupina `E — dialog větu ukazuje` registruje 1 případ (č. 1.4).

## Modul 2: `b7_prostriky_vypis_2026_09_30_test.dart`

**Zdroj:** `mobile/test/presentation/b7_prostriky_vypis_2026_09_30_test.dart`

Skupiny A–C volají čisté funkce [`vyrezVypisu`](../mobile/prostriky-ve-vypisu.md#symbol-fad074828f05167d) (přes [`_vyrez`](#symbol-1e54f89e403293d0)), [`soucetDavekJidla`](../mobile/prostriky-ve-vypisu.md#symbol-bc6db2235457d38c), [`dashboardMealRowMeta`](../mobile/prehled-oura-a-iob.md#symbol-d6350f13147bca29) a widget [`SkryteProstrikyRadek`](../mobile/prostriky-ve-vypisu.md#symbol-2738730f02777f16); skupina D zkouší volbu „Zobrazovat prostřik pera“ v [`AppSettingsNotifier`](../mobile/app-settings-notifier.md#symbol-80d4ccac95a14137), [`PenPrimeDisplayStore`](../mobile/vzhled-a-notifier.md#symbol-1142d00235902b97) a [`ZobrazitProstrikPeraTile`](../mobile/vzhled-a-notifier.md#symbol-50d9c2e3b2bd3762); skupina E vykresluje Deník [`RecordHistoryPage`](../mobile/denik-seznam.md#symbol-1b0a6da6252d46bf) nad databází v paměti. Hlavička souboru (ř. 1–31) shrnuje zadání B7 z 30. 9. 2026: prostřik pera je ve výpisech ve výchozím stavu skrytý a započtený do šedého řádku a dávka spojená s jídlem se ukazuje jen pod jídlem; odstavec „Dnes spadne“ popisuje stav před B7 a je historický. Dávky jsou v U.

### Dohledatelné test cases

<a id="symbol-c1fb76fd651b865b"></a>
#### 2.1 Ve výchozím stavu je prostřik skrytý a započtený a dávka k jídlu je jen pod jídlem

**ID:** `SYMBOL-c1fb76fd651b865b` · **Volání `test`:** ř. 153 · **Callback:** `154–158` · **Skupina:** [`main.@group:1`](#symbol-bf13d06f388acc44) · **Původní název:** `⭐ výchozí: prostřik skrytý a započtený, dávka k jídlu jen pod jídlem`

**Příprava:** Seznam `vse` skupiny přes [`_vyrez`](#symbol-1e54f89e403293d0) s výchozími volbami; jména řádků přes [`_jmena`](#symbol-4a7acf28d9518ced).

**Požadovaný assert contract:** Řádky jsou `D3` a `J500` a `skrytychProstriku` je 1.

**Meze:** Vstup je ručně seřazený seznam; řazení ani filtr výpisu se nezkouší. Vazba: [CALC-DOSE-FEED-VISIBLE-ROWS](../../technika/prostriky-ve-vypisu.md#calc-dose-feed-visible-rows).

<a id="symbol-afd8f18a6c35d7e7"></a>
#### 2.2 Se zobrazením prostřiků se prostřik vrátí a nic není skryté

**ID:** `SYMBOL-afd8f18a6c35d7e7` · **Volání `test`:** ř. 160 · **Callback:** `160–164` · **Skupina:** [`main.@group:1`](#symbol-bf13d06f388acc44) · **Původní název:** `zapnutá volba (nebo „zobrazit") ⇒ prostřik zpět, 0 skrytých`

**Příprava:** Seznam `vse` přes [`_vyrez`](#symbol-1e54f89e403293d0) se `zobrazit: true`; jména přes [`_jmena`](#symbol-4a7acf28d9518ced).

**Požadovaný assert contract:** Řádky jsou `D3`, `J500` a `D1` a `skrytychProstriku` je 0.

**Meze:** Zkouší se jen parametr `zobrazit`; že jde o zapnutou volbu v Nastavení nebo o ťuknutí na „zobrazit“, je jen v názvu. Vazba: [CALC-DOSE-FEED-VISIBLE-ROWS](../../technika/prostriky-ve-vypisu.md#calc-dose-feed-visible-rows).

<a id="symbol-1e8a2812fa0d822b"></a>
#### 2.3 Když jídlo ve výpisu chybí, ukáže se jeho dávka samostatně

**ID:** `SYMBOL-1e8a2812fa0d822b` · **Volání `test`:** ř. 166 · **Callback:** `167–170` · **Skupina:** [`main.@group:1`](#symbol-bf13d06f388acc44) · **Původní název:** `⭐ DK11: jídlo ve výpisu není (filtr / hledání) ⇒ dávka samostatně`

**Příprava:** Seznam korekce, dávka ke snídani a prostřik (bez položky jídla) přes [`_vyrez`](#symbol-1e54f89e403293d0); jména přes [`_jmena`](#symbol-4a7acf28d9518ced).

**Požadovaný assert contract:** Řádky jsou `D3` a `D2`.

**Meze:** Počet skrytých prostřiků se nekontroluje; filtr ani hledání se nespouštějí, chybějící jídlo je jen vynechané ze vstupu. Vazba: [CALC-DOSE-FEED-VISIBLE-ROWS](../../technika/prostriky-ve-vypisu.md#calc-dose-feed-visible-rows).

<a id="symbol-fed5ff0c652c72c5"></a>
#### 2.4 Dávka bez serverového ID jídla zůstává samostatně

**ID:** `SYMBOL-fed5ff0c652c72c5` · **Volání `test`:** ř. 172 · **Callback:** `173–177` · **Skupina:** [`main.@group:1`](#symbol-bf13d06f388acc44) · **Původní název:** `⭐ DK11: dávka bez serverového id jídla (zařazená lokálně) zůstává`

**Příprava:** Dávka 5 U (lokální ID 4) bez `mealEventId` z [`_davka`](#symbol-4f4721d2b7d411cb) zabalená přes [`_P.davka`](#symbol-8936cdaab975ebbd) a položka jídla 500; [`_vyrez`](#symbol-1e54f89e403293d0) a [`_jmena`](#symbol-4a7acf28d9518ced).

**Požadovaný assert contract:** Řádky jsou `D4` a `J500`.

**Meze:** Jde jen o dávku s `mealEventId` `null`; lokální zařazení dávky k jídlu se nezkouší. Vazba: [CALC-DOSE-FEED-VISIBLE-ROWS](../../technika/prostriky-ve-vypisu.md#calc-dose-feed-visible-rows).

<a id="symbol-8983c5b2aaf51e05"></a>
#### 2.5 Jen prostřik v rozsahu dá prázdné řádky, ale 1 skrytý prostřik

**ID:** `SYMBOL-8983c5b2aaf51e05` · **Volání `test`:** ř. 179 · **Callback:** `180–184` · **Skupina:** [`main.@group:1`](#symbol-bf13d06f388acc44) · **Původní název:** `⭐ jen prostřik v rozsahu ⇒ žádný řádek, ale 1 skrytý (ne „prázdno")`

**Příprava:** Seznam jen s prostřikem skupiny přes [`_vyrez`](#symbol-1e54f89e403293d0).

**Požadovaný assert contract:** `radky` je prázdný a `skrytychProstriku` je 1.

**Meze:** Text šedého řádku se zde nevykresluje. Vazba: [CALC-DOSE-FEED-VISIBLE-ROWS](../../technika/prostriky-ve-vypisu.md#calc-dose-feed-visible-rows).

<a id="symbol-25a4324b82f9d9b1"></a>
#### 2.6 Při limitu, do kterého se jídlo nevejde, se jeho dávka ukáže samostatně

**ID:** `SYMBOL-25a4324b82f9d9b1` · **Volání `test`:** ř. 186 · **Callback:** `186–197` · **Skupina:** [`main.@group:1`](#symbol-bf13d06f388acc44) · **Původní název:** `⭐ „posledních N": jídlo se nevejde ⇒ jeho dávka samostatně`

**Příprava:** Dávka 4 U k jídlu 700 (ID 10, 20 minut), dávky 1 U (ID 11 a 12, 25 a 26 minut) z [`_davka`](#symbol-4f4721d2b7d411cb) přes [`_P.davka`](#symbol-8936cdaab975ebbd) a položka jídla 700 v tomto pořadí; [`_vyrez`](#symbol-1e54f89e403293d0) s `limit` 2 a pak 3, jména přes [`_jmena`](#symbol-4a7acf28d9518ced).

**Požadovaný assert contract:** S limitem 2 jsou řádky `D10` a `D11`; s limitem 3 jsou `D11`, `D12` a `J700`.

**Meze:** Počty skrytých prostřiků se nekontrolují; vstup je ručně seřazený. Vazba: [CALC-DOSE-FEED-VISIBLE-ROWS](../../technika/prostriky-ve-vypisu.md#calc-dose-feed-visible-rows).

<a id="symbol-d7a2f34070c61941"></a>
#### 2.7 Limit počítá jen vykreslené řádky, prostřiky do něj nepatří

**ID:** `SYMBOL-d7a2f34070c61941` · **Volání `test`:** ř. 199 · **Callback:** `199–204` · **Skupina:** [`main.@group:1`](#symbol-bf13d06f388acc44) · **Původní název:** `limit počítá jen vykreslené řádky, prostřiky do něj nepatří`

**Příprava:** Prostřik 2 U (ID 20) z [`_davka`](#symbol-4f4721d2b7d411cb) přes [`_P.davka`](#symbol-8936cdaab975ebbd), korekce a položka jídla 500 skupiny; [`_vyrez`](#symbol-1e54f89e403293d0) s `limit` 2 a [`_jmena`](#symbol-4a7acf28d9518ced).

**Požadovaný assert contract:** Řádky jsou `D3` a `J500` a `skrytychProstriku` je 1.

**Meze:** Prostřik je ve vstupu první; jiné pořadí se nezkouší. Vazba: [CALC-DOSE-FEED-VISIBLE-ROWS](../../technika/prostriky-ve-vypisu.md#calc-dose-feed-visible-rows).

<a id="symbol-92f9d377becd091e"></a>
#### 2.8 Při `vazanyProstrikPodJidlem: false` přiřazený prostřik nezmizí v součtu jídla

**ID:** `SYMBOL-92f9d377becd091e` · **Volání `test`:** ř. 206 · **Callback:** `206–213` · **Skupina:** [`main.@group:1`](#symbol-bf13d06f388acc44) · **Původní název:** `⭐ Přehled: přiřazený prostřik ⛔ nezmizí v součtu jídla`

**Příprava:** Prostřik 2 U přiřazený k jídlu 500 (ID 30) z [`_davka`](#symbol-4f4721d2b7d411cb) přes [`_P.davka`](#symbol-8936cdaab975ebbd) a položka jídla 500; [`_vyrez`](#symbol-1e54f89e403293d0) s `podJidlem: false`, podruhé navíc se `zobrazit: true`; jména přes [`_jmena`](#symbol-4a7acf28d9518ced).

**Požadovaný assert contract:** Bez zobrazení jsou řádky jen `J500` a `skrytychProstriku` je 1; se zobrazením jsou řádky `D30` a `J500`.

**Meze:** Že jde o Přehled, plyne jen z `podJidlem: false`; obrazovka Přehledu se nevykresluje. Vazba: [CALC-DOSE-FEED-VISIBLE-ROWS](../../technika/prostriky-ve-vypisu.md#calc-dose-feed-visible-rows).

<a id="symbol-5e5a0365f058c145"></a>
#### 2.9 Součet dávek u jídla bere jen skutečné dávky daného jídla, jinak `null`

**ID:** `SYMBOL-5e5a0365f058c145` · **Volání `test`:** ř. 218 · **Callback:** `218–229` · **Skupina:** [`main.@group:2`](#symbol-cbc014dcb6569b48) · **Původní název:** `jen skutečné dávky daného jídla; nic ⇒ null (⛔ „0 U")`

**Příprava:** Dávky z [`_davka`](#symbol-4f4721d2b7d411cb): 1.5 U a 0.5 U k jídlu 500, prostřik 2 U k jídlu 500, smazaná dávka 9 U k jídlu 500 a 7 U k jídlu 501.

**Požadovaný assert contract:** [`soucetDavekJidla`](../mobile/prostriky-ve-vypisu.md#symbol-bc6db2235457d38c) pro jídlo 500 vrátí 2.0 (U); pro jídlo 502 a pro `null` vrátí `null`.

**Meze:** Kontroluje se jen součet pro jídla 500, 502 a `null`; nulový součet se nezkouší. Vazba: [CALC-MEAL-LINKED-DOSE-SUM](../../technika/prostriky-ve-vypisu.md#calc-meal-linked-dose-sum).

<a id="symbol-a884f902c92102ae"></a>
#### 2.10 Řádek jídla na Přehledu ukazuje porci a dávku v U bez zaokrouhlení

**ID:** `SYMBOL-a884f902c92102ae` · **Volání `test`:** ř. 231 · **Callback:** `231–251` · **Skupina:** [`main.@group:2`](#symbol-cbc014dcb6569b48) · **Původní název:** `⭐ řádek jídla: „150.0 g · 2 U", 7,5 U bez zaokrouhlení`

**Příprava:** `MealEventEntity` s názvem `Oběd`, serverovým ID 500 a porcí 150 g.

**Požadovaný assert contract:** [`dashboardMealRowMeta`](../mobile/prehled-oura-a-iob.md#symbol-d6350f13147bca29) s dávkou 2 vrátí `150.0 g · 2 U`, s dávkou 7.5 vrátí `150.0 g · 7,5 U` a s `null` vrátí `150.0 g`.

**Meze:** Součet dávek se zde nepočítá, dávka je zadaná přímo; čas a název jídla se ve výsledku nekontrolují. Vazba: případ ověřuje textový zápis porce a dávky v U; součet dávek se zde nepočítá.

<a id="symbol-8bb6367ea1b9679c"></a>
#### 2.11 Šedý řádek má české tvary pro 1, 3 a 5, pro 0 se nevykreslí a reaguje na ťuknutí

**ID:** `SYMBOL-8bb6367ea1b9679c` · **Volání `testWidgets`:** ř. 261 · **Callback:** `261–280` · **Skupina:** [`main.@group:3`](#symbol-3780df3e66dffc49) · **Původní název:** `⭐ české tvary 1 / 2–4 / 5+; 0 ⇒ nic; ťuknutí`

**Příprava:** Lokální funkce [`main.@group:3.radek`](#symbol-602e3144b2d9b4c3) vykreslí řádek pro počty 1, 3, 5, 0 a 2; pro 1 s akcí, která zvyšuje počítadlo ťuknutí.

**Požadovaný assert contract:** Pro 1 je text `1 prostřik skrytý · zobrazit` a ťuknutí na `SkryteProstrikyRadek.radekKey` zvýší počítadlo na 1; pro 3 je text `3 prostřiky skryty · zobrazit`, pro 5 `5 prostřiků skryto · zobrazit`; pro 0 řádek s klíčem není a pro 2 má výšku aspoň 48 (logických pixelů).

**Meze:** Text pro 2 a 4 se nekontroluje; výška je vlastnost sestaveného stromu v testu, ne měření na telefonu. Vazba: případ ověřuje české tvary textu a velikost řádku; nejde o výpočet.

<a id="symbol-b7f1d4206356fd2c"></a>
#### 2.12 Volba je ve výchozím stavu vypnutá, uloží se a přežije nové načtení

**ID:** `SYMBOL-b7f1d4206356fd2c` · **Volání `test`:** ř. 287 · **Callback:** `287–306` · **Skupina:** [`main.@group:4`](#symbol-c717e7abf882276f) · **Původní název:** `⭐ výchozí = nezobrazovat; uloží se a přežije „restart"`

**Příprava:** Prázdné předvolby; [`AppSettingsNotifier`](../mobile/app-settings-notifier.md#symbol-80d4ccac95a14137) s atrapou uživatelských nastavení, [`AppSettingsNotifier.load`](../mobile/app-settings-notifier.md#symbol-ae4893c7e3c4f72c), posluchač počítá upozornění; pak [`AppSettingsNotifier.setZobrazitProstrikPera`](../mobile/app-settings-notifier.md#symbol-fc98b6ebf6c18d2d) s `true`.

**Požadovaný assert contract:** Po načtení je `zobrazitProstrikPera.value` `false`, po nastavení `true`; posluchač celého notifieru nedostal žádné upozornění; v předvolbách je `PrefKeys.showPenPrime` `true` a nový notifier po `load` má hodnotu `true`.

**Meze:** „Restart“ je jen nový objekt nad týmiž mockovanými předvolbami; aplikace se nerestartuje. Vazba: případ ověřuje uložení a načtení volby zobrazení; nejde o výpočet.

<a id="symbol-289ab926687d6e02"></a>
#### 2.13 Nečitelná uložená hodnota vrátí výchozí „nezobrazovat“

**ID:** `SYMBOL-289ab926687d6e02` · **Volání `test`:** ř. 308 · **Callback:** `308–313` · **Skupina:** [`main.@group:4`](#symbol-c717e7abf882276f) · **Původní název:** `nečitelná hodnota ⇒ výchozí „nezobrazovat"`

**Příprava:** Předvolby s `PrefKeys.showPenPrime` uloženým jako řetězec `ano`.

**Požadovaný assert contract:** [`PenPrimeDisplayStore.load`](../mobile/vzhled-a-notifier.md#symbol-d96eb9f83f9c1d4a) vrátí `false`.

**Meze:** Zkouší se jen řetězec na místě logické hodnoty. Vazba: případ ověřuje uložení a načtení volby zobrazení; nejde o výpočet.

<a id="symbol-b509d788b98375f8"></a>
#### 2.14 Dlaždice v Nastavení volbu přepíná

**ID:** `SYMBOL-b509d788b98375f8` · **Volání `testWidgets`:** ř. 315 · **Callback:** `315–336` · **Skupina:** [`main.@group:4`](#symbol-c717e7abf882276f) · **Původní název:** `dlaždice v Nastavení přepíná volbu`

**Příprava:** [`AppSettingsNotifier`](../mobile/app-settings-notifier.md#symbol-80d4ccac95a14137) bez načtení a [`ZobrazitProstrikPeraTile`](../mobile/vzhled-a-notifier.md#symbol-50d9c2e3b2bd3762) vykreslená přes [`_app`](#symbol-344c093581d3c4e8).

**Požadovaný assert contract:** Text `Zobrazovat prostřik pera` je ve stromu jednou; `SwitchListTile` s klíčem `ZobrazitProstrikPeraTile.tileKey` má hodnotu `false`; po ťuknutí a `pumpAndSettle` je hodnota notifieru i přepínače `true`.

**Meze:** Obrazovka Nastavení se nevykresluje, jen samotná dlaždice; uložení do předvoleb se zde nekontroluje. Vazba: případ ověřuje uložení a načtení volby zobrazení; nejde o výpočet.

<a id="symbol-c4c3f5b784797758"></a>
#### 2.15 Deník ve výchozím stavu ukáže šedý řádek místo prostřiku a dávku k obědu jen pod jídlem

**ID:** `SYMBOL-c4c3f5b784797758` · **Volání `testWidgets`:** ř. 444 · **Callback:** `446–458` · **Skupina:** [`main.@group:5`](#symbol-f73d5e8fd41b3360) · **Původní název:** `⭐ výchozí: šedý řádek místo prostřiku, dávka k obědu jen pod ním, volná dávka samostatně`

**Příprava:** Data ze `setUp` skupiny; Deník otevře [`main.@group:5.otevri`](#symbol-c59c6445bd56ba1e).

**Požadovaný assert contract:** Text `1 prostřik skrytý · zobrazit` je jednou; `2,0 U NovoRapid` ani `4,0 U NovoRapid` není; `6,0 U NovoRapid` je jednou; `4,0 U Rychlý` je jednou a `Oběd` je jednou.

**Meze:** Kontroluje se jen přítomnost textů; pořadí řádků ani umístění šedého řádku se nekontrolují. Vazba: [CALC-DOSE-FEED-VISIBLE-ROWS](../../technika/prostriky-ve-vypisu.md#calc-dose-feed-visible-rows).

<a id="symbol-c0222b6b7d4c31fa"></a>
#### 2.16 Dlouhý stisk na dávce pod jídlem otevře úpravu

**ID:** `SYMBOL-c0222b6b7d4c31fa` · **Volání `testWidgets`:** ř. 460 · **Callback:** `461–466` · **Skupina:** [`main.@group:5`](#symbol-f73d5e8fd41b3360) · **Původní název:** `⭐ dávka pod jídlem: dlouhý stisk ⇒ úprava (i prostřik)`

**Příprava:** Deník z [`main.@group:5.otevri`](#symbol-c59c6445bd56ba1e); dlouhý stisk na textu `4,0 U Rychlý` a [`main.@group:5.pumpni`](#symbol-e74ef62b9eeaf2f3).

**Požadovaný assert contract:** Text `Upravit inzulín` je ve stromu jednou.

**Meze:** Název uvádí i prostřik, případ ale dlouze stiskne jen dávku 4 U k obědu; prostřik se tak nezkouší. Vazba: případ ověřuje otevření úpravy dávky; nejde o výpočet.

<a id="symbol-3c85c58360800a44"></a>
#### 2.17 Ťuknutí na „zobrazit“ ukáže prostřik jen dočasně, změna záložky ho znovu schová

**ID:** `SYMBOL-3c85c58360800a44` · **Volání `testWidgets`:** ř. 468 · **Callback:** `470–481` · **Skupina:** [`main.@group:5`](#symbol-f73d5e8fd41b3360) · **Původní název:** `⭐ „zobrazit" ukáže prostřik jen dočasně; přepnutí záložky ho znovu schová`

**Příprava:** Deník z [`main.@group:5.otevri`](#symbol-c59c6445bd56ba1e); ťuknutí na `SkryteProstrikyRadek.radekKey`, [`main.@group:5.pumpni`](#symbol-e74ef62b9eeaf2f3), pak [`TabNavigace.oznamitZmenuZalozky`](../mobile/navigace-zalozek-a-navrat.md#symbol-9937cf69eaec1ace) a znovu `pumpni`.

**Požadovaný assert contract:** Po ťuknutí je `2,0 U NovoRapid` jednou a šedý řádek chybí; po oznámení změny záložky `2,0 U NovoRapid` chybí a text `1 prostřik skrytý · zobrazit` je jednou.

**Meze:** Skutečné přepnutí záložky se nedělá, volá se jen oznámení. Vazba: [CALC-DOSE-FEED-VISIBLE-ROWS](../../technika/prostriky-ve-vypisu.md#calc-dose-feed-visible-rows).

<a id="symbol-3b908d55f76dcedc"></a>
#### 2.18 Zapnutá volba v Nastavení vrátí chování bez šedého řádku a vypnutí platí hned

**ID:** `SYMBOL-3b908d55f76dcedc` · **Volání `testWidgets`:** ř. 483 · **Callback:** `484–498` · **Skupina:** [`main.@group:5`](#symbol-f73d5e8fd41b3360) · **Původní název:** `zapnutá volba v Nastavení = chování do 1.20.0 (bez šedého řádku)`

**Příprava:** [`AppSettingsNotifier`](../mobile/app-settings-notifier.md#symbol-80d4ccac95a14137) s [`AppSettingsNotifier.setZobrazitProstrikPera`](../mobile/app-settings-notifier.md#symbol-fc98b6ebf6c18d2d) `true` zaregistrovaný v `GetIt`; Deník z [`main.@group:5.otevri`](#symbol-c59c6445bd56ba1e); pak volba `false` a [`main.@group:5.pumpni`](#symbol-e74ef62b9eeaf2f3).

**Požadovaný assert contract:** Se zapnutou volbou je `2,0 U NovoRapid` jednou a šedý řádek chybí; po vypnutí `2,0 U NovoRapid` chybí a šedý řádek s klíčem je jednou.

**Meze:** Notifier se nenačítá z předvoleb; obrazovka Nastavení se nevykresluje. Vazba: [CALC-DOSE-FEED-VISIBLE-ROWS](../../technika/prostriky-ve-vypisu.md#calc-dose-feed-visible-rows).

### Vlastní pomocné definice a registrace

<a id="symbol-5759c832d5a89196"></a>
#### `_MockApiClient`

**ID:** `SYMBOL-5759c832d5a89196` · **Umístění:** `70` · **Role:** atrapa nebo třída na oko

Atrapa `ApiClient` přes `Mock` z balíčku mocktail. Podle výskytu jména ve zdroji ho žádný z 18 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:5.@setUp:1`](#symbol-0193f608f6f673dd).

<a id="symbol-4f4721d2b7d411cb"></a>
#### `_davka`

**ID:** `SYMBOL-4f4721d2b7d411cb` · **Umístění:** `74–101` · **Role:** pomocná definice

Sestaví `InsulinDoseRow` s lokálním ID `id`, dávkou `u` v U, typem `rapid`, jménem `NovoRapid`, zdrojem `novopen6`, podtypem `novorapid`, stavem `synced` a časem `_t0` (30. 9. 2026 12:00) mínus `minut` minut; volitelně příznak prostřiku `prostrik`, ID jídla `jidlo` (do `mealEventId`) a příznak smazání. Podle výskytu jména ve zdroji ho používá 5 z 18 případů modulu (č. 2.4, 2.6, 2.7, 2.8, 2.9); dále registrace [`main.@group:1`](#symbol-bf13d06f388acc44).

<a id="symbol-15dea32225159563"></a>
#### `_P`

**ID:** `SYMBOL-15dea32225159563` · **Umístění:** `103–113` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 103, deklarace na ř. 104: položka výpisu pro čistou funkci, buď dávka `d`, nebo serverové ID jídla `jidlo`. Podle výskytu jména ve zdroji ho používá 6 z 18 případů modulu (č. 2.3, 2.4, 2.5, 2.6, 2.7, 2.8); dále helpery [`_vyrez`](#symbol-1e54f89e403293d0), [`_jmena`](#symbol-4a7acf28d9518ced), registrace [`main.@group:1`](#symbol-bf13d06f388acc44).

<a id="symbol-8936cdaab975ebbd"></a>
#### `_P.davka`

**ID:** `SYMBOL-8936cdaab975ebbd` · **Umístění:** `105` · **Role:** konstruktor třídy · **Vlastník:** [`_P`](#symbol-15dea32225159563)

Pojmenovaný konstruktor: položka s dávkou `d`; `jidlo` je `null`.

<a id="symbol-1b216c6951452c88"></a>
#### `_P.jidlo`

**ID:** `SYMBOL-1b216c6951452c88` · **Umístění:** `106` · **Role:** konstruktor třídy · **Vlastník:** [`_P`](#symbol-15dea32225159563)

Pojmenovaný konstruktor: položka se serverovým ID jídla; `d` je `null`.

<a id="symbol-25761ad4e685b2f5"></a>
#### `_P.toString`

**ID:** `SYMBOL-25761ad4e685b2f5` · **Umístění:** `111–112` · **Role:** člen třídy · **Vlastník:** [`_P`](#symbol-15dea32225159563)

Vrátí `D` a lokální ID dávky, nebo `J` a ID jídla; podle těchto jmen případy porovnávají řádky.

<a id="symbol-1e54f89e403293d0"></a>
#### `_vyrez`

**ID:** `SYMBOL-1e54f89e403293d0` · **Umístění:** `115–128` · **Role:** pomocná definice

Zavolá [`vyrezVypisu`](../mobile/prostriky-ve-vypisu.md#symbol-fad074828f05167d) s položkami `p`, s výběrem dávky a serverového ID jídla přes closure (níže), se `zobrazitProstriky` (výchozí `false`), `vazanyProstrikPodJidlem` (výchozí `true`) a `limit`. Podle výskytu jména ve zdroji ho používá 8 z 18 případů modulu (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8).

<a id="symbol-4a7acf28d9518ced"></a>
#### `_jmena`

**ID:** `SYMBOL-4a7acf28d9518ced` · **Umístění:** `130–131` · **Role:** pomocná definice

Vrátí jména řádků výsledku [`VyrezVypisu`](../mobile/prostriky-ve-vypisu.md#symbol-c097de0fc5eb91b3) přes `toString()`. Podle výskytu jména ve zdroji ho používá 7 z 18 případů modulu (č. 2.1, 2.2, 2.3, 2.4, 2.6, 2.7, 2.8).

<a id="symbol-344c093581d3c4e8"></a>
#### `_app`

**ID:** `SYMBOL-344c093581d3c4e8` · **Umístění:** `133–138` · **Role:** pomocná definice

Vrátí `MaterialApp` s českým locale, lokalizacemi aplikace a `child` v `Scaffold`. Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 2.14); dále helper [`main.@group:3.radek`](#symbol-602e3144b2d9b4c3).

<a id="symbol-f4371f3b0d85c7c1"></a>
#### `main`

**ID:** `SYMBOL-f4371f3b0d85c7c1` · **Umístění:** `140–500` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu a vypne varování driftu o více databázích. Lokální `void main()` registruje 5 skupin; volajícím je testovací framework.

<a id="symbol-bf13d06f388acc44"></a>
#### `main.@group:1`

**ID:** `SYMBOL-bf13d06f388acc44` · **Volání:** ř. 145 · **Umístění:** `145–214` · **Role:** registrační kořen

Skupina `A — výběr řádků` registruje 8 případů (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8). Sdílená data deklaruje skupina přes [`_davka`](#symbol-4f4721d2b7d411cb) a [`_P.davka`](#symbol-8936cdaab975ebbd): prostřik 2 U (lokální ID 1, 60 minut před `_t0`), dávku 6 U ke snídani s jídlem 500 (ID 2), položku jídla 500 a korekci 1 U (ID 3); seznam `vse` má pořadí korekce, dávka ke snídani, jídlo, prostřik.

<a id="symbol-cbc014dcb6569b48"></a>
#### `main.@group:2`

**ID:** `SYMBOL-cbc014dcb6569b48` · **Volání:** ř. 217 · **Umístění:** `217–252` · **Role:** registrační kořen

Skupina `B — součet dávek u jídla (Přehled)` registruje 2 případy (č. 2.9, 2.10).

<a id="symbol-3780df3e66dffc49"></a>
#### `main.@group:3`

**ID:** `SYMBOL-3780df3e66dffc49` · **Volání:** ř. 255 · **Umístění:** `255–281` · **Role:** registrační kořen

Skupina `C — šedý řádek` registruje 1 případ (č. 2.11) a definuje lokální funkci [`main.@group:3.radek`](#symbol-602e3144b2d9b4c3).

<a id="symbol-602e3144b2d9b4c3"></a>
#### `main.@group:3.radek`

**ID:** `SYMBOL-602e3144b2d9b4c3` · **Umístění:** `256–259` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-3780df3e66dffc49)

Lokální funkce skupiny: vykreslí přes [`_app`](#symbol-344c093581d3c4e8) [`SkryteProstrikyRadek`](../mobile/prostriky-ve-vypisu.md#symbol-2738730f02777f16) s počtem `n` a akcí `onTap`. Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 2.11).

<a id="symbol-c717e7abf882276f"></a>
#### `main.@group:4`

**ID:** `SYMBOL-c717e7abf882276f` · **Volání:** ř. 284 · **Umístění:** `284–337` · **Role:** registrační kořen

Skupina `D — volba v Nastavení` registruje `setUp` a 3 případy (č. 2.12, 2.13, 2.14).

<a id="symbol-a701fd3002c86f49"></a>
#### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-a701fd3002c86f49` · **Volání:** ř. 285 · **Umístění:** `285` · **Role:** registrační kořen

Před případy skupiny vyprázdní mockované předvolby (`SharedPreferences.setMockInitialValues`).

<a id="symbol-f73d5e8fd41b3360"></a>
#### `main.@group:5`

**ID:** `SYMBOL-f73d5e8fd41b3360` · **Volání:** ř. 340 · **Umístění:** `340–499` · **Role:** registrační kořen

Skupina `E — Deník nad databází` registruje `setUp`, `tearDown` a 4 případy (č. 2.15, 2.16, 2.17, 2.18) a definuje lokální funkce [`main.@group:5.pumpni`](#symbol-e74ef62b9eeaf2f3), [`main.@group:5.otevri`](#symbol-c59c6445bd56ba1e). Proměnné `db` a `ted` deklaruje skupina.

<a id="symbol-0193f608f6f673dd"></a>
#### `main.@group:5.@setUp:1`

**ID:** `SYMBOL-0193f608f6f673dd` · **Volání:** ř. 344 · **Umístění:** `344–416` · **Role:** registrační kořen

Připraví prázdné předvolby a databázi v paměti (`AppDatabase.forTesting` nad `NativeDatabase.memory()`), vynuluje `GetIt` a zaregistruje databázi, DAO dávek, jídel, záchranných událostí, tlaku, HbA1c a hmotnosti, atrapu synchronizace, atrapu [`_MockApiClient`](#symbol-5759c832d5a89196) vracející `Dio()` a atrapu uživatelských nastavení. `ted` je `DateTime.now()`. Vloží jídlo `Oběd` se serverovým ID 500 a časem 60 minut před `ted` a lokální funkcí [`main.@group:5.@setUp:1.davka`](#symbol-5ba0b4e20759deac) dávku 4 U k jídlu 500 (58 minut před `ted`), prostřik 2 U (62 minut) a korekci 6 U (10 minut). Komentář na ř. 396–397 uvádí oběd „ve 11:00“; kód ale bere čas 60 minut před okamžikem běhu (ř. 369 a ř. 407). Platí kód (FIND-D3-1970).

<a id="symbol-5ba0b4e20759deac"></a>
#### `main.@group:5.@setUp:1.davka`

**ID:** `SYMBOL-5ba0b4e20759deac` · **Umístění:** `371–395` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:5.@setUp:1`](#symbol-0193f608f6f673dd)

Lokální funkce `setUp`: vloží přes `InsulinDoseDao.insertDose` dávku s klíčem `klic` (z něj `localUuid` a `idempotencyKey`), množstvím `u` v U, typem `rapid`, jménem `NovoRapid`, podtypem `novorapid`, zdrojem `manual`, stavem `synced`, časem `minut` minut před `ted`, příznakem prostřiku a ID jídla. Podle výskytu jména ve zdroji ho žádný z 18 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:5.@setUp:1`](#symbol-0193f608f6f673dd).

<a id="symbol-ec3194e574dce7b6"></a>
#### `main.@group:5.@tearDown:1`

**ID:** `SYMBOL-ec3194e574dce7b6` · **Volání:** ř. 418 · **Umístění:** `418–421` · **Role:** registrační kořen

Vynuluje `GetIt` a zavře databázi.

<a id="symbol-e74ef62b9eeaf2f3"></a>
#### `main.@group:5.pumpni`

**ID:** `SYMBOL-e74ef62b9eeaf2f3` · **Umístění:** `423–427` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:5`](#symbol-f73d5e8fd41b3360)

Lokální funkce skupiny: 10× `pump` po 50 ms. Podle výskytu jména ve zdroji ho používají 3 z 18 případů modulu (č. 2.16, 2.17, 2.18); dále helper [`main.@group:5.otevri`](#symbol-c59c6445bd56ba1e).

<a id="symbol-c59c6445bd56ba1e"></a>
#### `main.@group:5.otevri`

**ID:** `SYMBOL-c59c6445bd56ba1e` · **Umístění:** `429–442` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:5`](#symbol-f73d5e8fd41b3360)

Lokální funkce skupiny: nastaví plochu 1200 × 4000 při poměru pixelů 1.0 s návratem přes `addTearDown`, vykreslí `MaterialApp` s českým locale a [`RecordHistoryPage`](../mobile/denik-seznam.md#symbol-1b0a6da6252d46bf) a zavolá [`main.@group:5.pumpni`](#symbol-e74ef62b9eeaf2f3). Podle výskytu jména ve zdroji ho používají 4 z 18 případů modulu (č. 2.15, 2.16, 2.17, 2.18).

## Modul 3: `b7_statistiky_kalendar_2026_09_30_test.dart`

**Zdroj:** `mobile/test/presentation/b7_statistiky_kalendar_2026_09_30_test.dart`

Skupina 1 volá čisté funkce [`rozsahKalendareDne`](../mobile/inzulinove-statistiky-ui.md#symbol-ef50ac1cdcc4db79) a [`omezDenNaRozsah`](../mobile/inzulinove-statistiky-ui.md#symbol-92b2dd1c6383c383); skupina 2 vykreslí [`InsulinStatisticsPage`](../mobile/inzulinove-statistiky-ui.md#symbol-4ae0552895dc3fc6) nad databází v paměti a s `Dio`, jehož interceptor odpovídá prázdným seznamem a zapisuje datum dotazů na výživu dne. Hlavička souboru (ř. 1–12) uvádí zadání: ťuknutí na datum nebo „Dnes“ v pohledu Den otevře kalendář s rozsahem 2 roky zpět až dnešek; odstavec „Dnes spadne“ popisuje stav před B7 a je historický.

### Dohledatelné test cases

<a id="symbol-43aed06e4b3ff625"></a>
#### 3.1 Rozsah kalendáře sahá 2 roky zpět kalendářně až po dnešek

**ID:** `SYMBOL-43aed06e4b3ff625` · **Volání `test`:** ř. 40 · **Callback:** `40–44` · **Skupina:** [`main.@group:1`](#symbol-caa9e1dfdcd8c94b) · **Původní název:** `2 roky zpět kalendářně až dnes (⛔ budoucnost)`

**Příprava:** [`rozsahKalendareDne`](../mobile/inzulinove-statistiky-ui.md#symbol-ef50ac1cdcc4db79) pro 30. 9. 2026 21:15.

**Požadovaný assert contract:** `start` je 30. 9. 2024 a `end` 30. 9. 2026 (bez času).

**Meze:** Zkouší se jedno datum; budoucnost vylučuje jen `end` rovný dnešku. Vazba: případ ověřuje rozsah a oříznutí data kalendáře; nejde o výpočet dávky ani statistiky.

<a id="symbol-47e7524fd67aa2fc"></a>
#### 3.2 U přestupného dne 29. 2. 2028 je začátek rozsahu 1. 3. 2026

**ID:** `SYMBOL-47e7524fd67aa2fc` · **Volání `test`:** ř. 46 · **Callback:** `47–50` · **Skupina:** [`main.@group:1`](#symbol-caa9e1dfdcd8c94b) · **Původní název:** `přestupný den: 29. 2. 2028 ⇒ 2 roky zpět = 1. 3. 2026 (bez pádu)`

**Příprava:** [`rozsahKalendareDne`](../mobile/inzulinove-statistiky-ui.md#symbol-ef50ac1cdcc4db79) pro 29. 2. 2028.

**Požadovaný assert contract:** `start` je 1. 3. 2026.

**Meze:** `end` se nekontroluje; „bez pádu“ dokládá jen dokončený výpočet. Vazba: případ ověřuje rozsah a oříznutí data kalendáře; nejde o výpočet dávky ani statistiky.

<a id="symbol-64760abd08192d07"></a>
#### 3.3 Den mimo rozsah se ořízne na okraj a čas se zahodí

**ID:** `SYMBOL-64760abd08192d07` · **Volání `test`:** ř. 52 · **Callback:** `52–63` · **Skupina:** [`main.@group:1`](#symbol-caa9e1dfdcd8c94b) · **Původní název:** `den mimo rozsah se ořízne (kalendář by jinak spadl na assert)`

**Příprava:** Rozsah 30. 9. 2024 až 30. 9. 2026 a [`omezDenNaRozsah`](../mobile/inzulinove-statistiky-ui.md#symbol-92b2dd1c6383c383).

**Požadovaný assert contract:** 1. 1. 2027 dá 30. 9. 2026, 1. 1. 2020 dá 30. 9. 2024 a 5. 5. 2025 13:30 dá 5. 5. 2025 bez času.

**Meze:** Že by kalendář jinak spadl na assert, je jen v názvu; kalendář se zde nevykresluje. Vazba: případ ověřuje rozsah a oříznutí data kalendáře; nejde o výpočet dávky ani statistiky.

<a id="symbol-cf88318ff8179ba6"></a>
#### 3.4 Ťuknutí na „Dnes“ otevře kalendář a výběr dne změní popisek i dotaz na výživu

**ID:** `SYMBOL-cf88318ff8179ba6` · **Volání `testWidgets`:** ř. 117 · **Callback:** `119–170` · **Skupina:** [`main.@group:2`](#symbol-a18843fb2b2e8938) · **Původní název:** `⭐ ťuknutí na „Dnes" ⇒ kalendář (max dnes, 2 roky zpět); výběr dne ⇒ popisek i dotaz na ten den`

**Příprava:** Plocha 1200 × 4000 při poměru pixelů 1.0; `MaterialApp` s českým locale a [`InsulinStatisticsPage`](../mobile/inzulinove-statistiky-ui.md#symbol-4ae0552895dc3fc6); ťuknutí na první text `Den` a [`main.@group:2.pumpni`](#symbol-a88b6f65334cfafc); pak ťuknutí na klíč `b7_den_kalendar`, výběr prvního viditelného dne `1` v dialogu a ťuknutí na poslední `TextButton` dialogu.

**Požadovaný assert contract:** Před otevřením má text s klíčem `t2c_den_popis` hodnotu `Dnes`; `DatePickerDialog` je jednou, jeho `lastDate` je dnešek, `firstDate` se rovná `start` z [`rozsahKalendareDne`](../mobile/inzulinove-statistiky-ui.md#symbol-ef50ac1cdcc4db79) pro dnešek a `helpText` je `Vyberte den`. Po potvrzení dialog zmizí, popisek se rovná [`popisDne`](../mobile/inzulinove-statistiky-ui.md#symbol-8e2bacee1f2659ba) pro 1. den aktuálního měsíce a poslední zaznamenaný dotaz na `/statistics/nutrition/day` má datum z [`datumProServer`](../mobile/vyziva-jadro.md#symbol-2a6ed8f900ff304e) pro tento den.

**Meze:** Že poslední tlačítko je OK, je předpoklad komentáře; případ závisí na skutečném dnešním datu a nekontroluje karty statistik ani jiné dny. Vazba: případ ověřuje dialog kalendáře a datum dotazu; nejde o výpočet dávky ani statistiky.

### Vlastní pomocné definice a registrace

<a id="symbol-22f8247fdab07ac9"></a>
#### `_MockApiClient`

**ID:** `SYMBOL-22f8247fdab07ac9` · **Umístění:** `33` · **Role:** atrapa nebo třída na oko

Atrapa `ApiClient` přes `Mock` z balíčku mocktail. Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:2.@setUp:1`](#symbol-823e2d10253c1fcb).

<a id="symbol-33e2e62ed17c8124"></a>
#### `main`

**ID:** `SYMBOL-33e2e62ed17c8124` · **Umístění:** `35–172` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu a vypne varování driftu o více databázích. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-caa9e1dfdcd8c94b"></a>
#### `main.@group:1`

**ID:** `SYMBOL-caa9e1dfdcd8c94b` · **Volání:** ř. 39 · **Umístění:** `39–64` · **Role:** registrační kořen

Skupina `rozsah kalendáře` registruje 3 případy (č. 3.1, 3.2, 3.3).

<a id="symbol-a18843fb2b2e8938"></a>
#### `main.@group:2`

**ID:** `SYMBOL-a18843fb2b2e8938` · **Volání:** ř. 66 · **Umístění:** `66–171` · **Role:** registrační kořen

Skupina `Statistiky → Den → kalendář` registruje `setUp`, `tearDown` a 1 případ (č. 3.4) a definuje lokální funkci [`main.@group:2.pumpni`](#symbol-a88b6f65334cfafc). Proměnné `db` a `dotazyNaDen` deklaruje skupina.

<a id="symbol-823e2d10253c1fcb"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-823e2d10253c1fcb` · **Volání:** ř. 70 · **Umístění:** `70–104` · **Role:** registrační kořen

Připraví prázdné předvolby a databázi v paměti, vyprázdní seznam `dotazyNaDen`, sestaví `Dio` s interceptorem (níže), vynuluje `GetIt` a zaregistruje databázi, DAO dávek a glykémií a atrapu [`_MockApiClient`](#symbol-22f8247fdab07ac9), jejíž `dio` vrací toto `Dio`.

<a id="symbol-dfff4261f8926cd5"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-dfff4261f8926cd5` · **Volání:** ř. 106 · **Umístění:** `106–109` · **Role:** registrační kořen

Vynuluje `GetIt` a zavře databázi.

<a id="symbol-a88b6f65334cfafc"></a>
#### `main.@group:2.pumpni`

**ID:** `SYMBOL-a88b6f65334cfafc` · **Umístění:** `111–115` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-a18843fb2b2e8938)

Lokální funkce skupiny: 8× `pump` po 50 ms. Podle výskytu jména ve zdroji ho používá 1 z 4 případů modulu (č. 3.4).

## Modul 4: `b7_zalozky_nahoru_2026_09_30_test.dart`

**Zdroj:** `mobile/test/presentation/b7_zalozky_nahoru_2026_09_30_test.dart`

Případy staví skutečný `GoRouter` se `StatefulShellRoute.indexedStack` a 4 větvemi (Přehled, Deník, Statistiky, Menu). Kořenové stránky Přehledu, Deníku a Menu jsou testovací seznamy [`_Seznam`](#symbol-a9d7d82ba4bb4c03) napojené přes [`NavratNaZacatek`](../mobile/navigace-zalozek-a-navrat.md#symbol-fbecb0248a5b2e71); spodní lišta [`_TestShell`](#symbol-152d4d2946ed53eb) přepíná záložky přes [`TabNavigace.onTabTapped`](../mobile/navigace-zalozek-a-navrat.md#symbol-440bd78ea22b3ff6). Hlavička souboru (ř. 1–17) uvádí, že totéž dělají `MenuPage` a `DashboardPage`; produkční stránky se zde nevykreslují, jen poslední případ čte jejich zdroj jako text. Odstavec „Dnes spadne“ je historický.

### Dohledatelné test cases

<a id="symbol-4103f92d1a10a9ad"></a>
#### 4.1 Menu posunuté dolů je po návratu z Přehledu zase nahoře

**ID:** `SYMBOL-4103f92d1a10a9ad` · **Volání `testWidgets`:** ř. 210 · **Callback:** `211–220` · **Původní název:** `⭐ M3: Menu dole → Přehled → Menu ⇒ Menu nahoře`

**Příprava:** [`main.start`](#symbol-de12f218348f8211), [`main.tab`](#symbol-62ca76338aa53c6d) 3 (Menu), [`main.odscrolluj`](#symbol-0de0d5e42c8049f6) Menu na 1500, pak záložka 0 a znovu 3.

**Požadovaný assert contract:** Poloha seznamu Menu z [`main.pozice`](#symbol-e203294ec516a996) je 0 a text `MENU 0` je ve stromu jednou.

**Meze:** Zkouší se testovací seznam, ne skutečná `MenuPage`. Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

<a id="symbol-51fd24d7b6ef9b31"></a>
#### 4.2 Z podstránky Menu přes Přehled zpět na Menu se ukáže kořen Menu nahoře

**ID:** `SYMBOL-51fd24d7b6ef9b31` · **Volání `testWidgets`:** ř. 222 · **Callback:** `223–233` · **Původní název:** `M3: Menu → podstránka → Přehled → Menu ⇒ kořen Menu nahoře`

**Příprava:** [`main.start`](#symbol-de12f218348f8211), [`main.tab`](#symbol-62ca76338aa53c6d) 3, [`main.odscrolluj`](#symbol-0de0d5e42c8049f6) Menu, `router.push` na `/garmin-pair`, pak záložka 0 a 3.

**Požadovaný assert contract:** Text `GARMIN` není ve stromu ani mimo obrazovku a poloha Menu z [`main.pozice`](#symbol-e203294ec516a996) je 0.

**Meze:** Podstránka je jen testovací text, ne skutečné párování Garminu. Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

<a id="symbol-c8bd1f3d9b72442c"></a>
#### 4.3 Opětovné ťuknutí na Přehled vrátí Přehled nahoru

**ID:** `SYMBOL-c8bd1f3d9b72442c` · **Volání `testWidgets`:** ř. 235 · **Callback:** `236–241` · **Původní název:** `⭐ M4: opětovné ťuknutí na Přehled ⇒ nahoru na graf`

**Příprava:** [`main.start`](#symbol-de12f218348f8211) (výchozí `/dashboard`), [`main.odscrolluj`](#symbol-0de0d5e42c8049f6) Přehled, pak [`main.tab`](#symbol-62ca76338aa53c6d) 0.

**Požadovaný assert contract:** Poloha Přehledu z [`main.pozice`](#symbol-e203294ec516a996) je 0.

**Meze:** Přehled je testovací seznam s `animovat: true`; graf skutečného Přehledu se nevykresluje. Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

<a id="symbol-e404fc649f789607"></a>
#### 4.4 Přehled z jiné záložky ukáže hlavní stránku nahoře

**ID:** `SYMBOL-e404fc649f789607` · **Volání `testWidgets`:** ř. 243 · **Callback:** `244–253` · **Původní název:** `⭐ M4: Přehled z jiné záložky ⇒ hlavní stránka nahoře`

**Příprava:** [`main.start`](#symbol-de12f218348f8211), [`main.odscrolluj`](#symbol-0de0d5e42c8049f6) Přehled, `router.push` na `/detail0`, pak [`main.tab`](#symbol-62ca76338aa53c6d) 1 a 0.

**Požadovaný assert contract:** Text `DETAIL0` není ve stromu ani mimo obrazovku a poloha Přehledu z [`main.pozice`](#symbol-e203294ec516a996) je 0.

**Meze:** Podstránka je jen testovací text. Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

<a id="symbol-88a2928c75145949"></a>
#### 4.5 Deník zůstane posunutý, kde byl

**ID:** `SYMBOL-88a2928c75145949` · **Volání `testWidgets`:** ř. 255 · **Callback:** `255–262` · **Původní název:** `Deník se chová jako dřív (zůstane, kde byl)`

**Příprava:** [`main.start`](#symbol-de12f218348f8211), [`main.tab`](#symbol-62ca76338aa53c6d) 1, [`main.odscrolluj`](#symbol-0de0d5e42c8049f6) Deník, pak záložka 0 a 1.

**Požadovaný assert contract:** Poloha Deníku z [`main.pozice`](#symbol-e203294ec516a996) je 1500.

**Meze:** Deník je testovací seznam bez návratu na začátek u záložky 1. Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

<a id="symbol-f68689abdca6de7b"></a>
#### 4.6 Přepnutí záložky oznámí opuštění obrazovky, opětovné ťuknutí ne

**ID:** `SYMBOL-f68689abdca6de7b` · **Volání `testWidgets`:** ř. 264 · **Callback:** `265–272` · **Původní název:** `💉 M1: přepnutí záložky oznámí „opuštění obrazovky"`

**Příprava:** [`main.start`](#symbol-de12f218348f8211), hodnota `TabNavigace.zmenaZalozky` před přepnutím, pak [`main.tab`](#symbol-62ca76338aa53c6d) 1 a znovu [`main.tab`](#symbol-62ca76338aa53c6d) 1.

**Požadovaný assert contract:** Po prvním přepnutí je hodnota o 1 vyšší; po opětovném ťuknutí na tutéž záložku se už nezvýší.

**Meze:** Co s oznámením dělají obrazovky, se zde nezkouší. Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

<a id="symbol-fa92b2859ae60f4f"></a>
#### 4.7 Zdrojová pojistka: Menu a Přehled opravdu poslouchají signál

**ID:** `SYMBOL-fa92b2859ae60f4f` · **Volání `test`:** ř. 274 · **Callback:** `274–283` · **Původní název:** `zdrojová pojistka: Menu a Přehled opravdu poslouchají signál`

**Příprava:** Soubory `lib/presentation/pages/menu/menu_page.dart` a `lib/presentation/pages/dashboard/dashboard_page.dart` se čtou jako text relativně k pracovnímu adresáři `mobile`.

**Požadovaný assert contract:** Text Menu obsahuje `zalozka: TabNavigace.menuIndex` a `controller: _scroll`; text Přehledu obsahuje `zalozka: TabNavigace.prehledIndex` a `controller: scrollController`.

**Meze:** Textová kontrola zdroje: hledají se jen podřetězce, ne to, že patří k [`NavratNaZacatek`](../mobile/navigace-zalozek-a-navrat.md#symbol-fbecb0248a5b2e71) nebo k témuž seznamu. Vazba: případ čte zdroj obrazovek jako text; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-a9d7d82ba4bb4c03"></a>
#### `_Seznam`

**ID:** `SYMBOL-a9d7d82ba4bb4c03` · **Umístění:** `30–40` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 30, deklarace na ř. 31: kořenová stránka záložky s dlouhým seznamem; nese název, index záložky a příznak animace. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho helper [`_SeznamState`](#symbol-41fa948caf751a6a), registrace [`main.@setUp:1`](#symbol-fc01b572b72f10ab).

<a id="symbol-d481b7d6fcd2c013"></a>
#### `_Seznam.new`

**ID:** `SYMBOL-d481b7d6fcd2c013` · **Umístění:** `32` · **Role:** konstruktor třídy · **Vlastník:** [`_Seznam`](#symbol-a9d7d82ba4bb4c03)

Konstruktor s názvem, indexem záložky a volitelným `animovat` (výchozí `false`).

<a id="symbol-83b6d8daf940db43"></a>
#### `_Seznam.createState`

**ID:** `SYMBOL-83b6d8daf940db43` · **Umístění:** `38–39` · **Role:** člen třídy · **Vlastník:** [`_Seznam`](#symbol-a9d7d82ba4bb4c03)

Vrátí nový stav [`_SeznamState`](#symbol-41fa948caf751a6a).

<a id="symbol-41fa948caf751a6a"></a>
#### `_SeznamState`

**ID:** `SYMBOL-41fa948caf751a6a` · **Umístění:** `42–75` · **Role:** atrapa nebo třída na oko

Stav seznamu s vlastním `ScrollController` a objektem [`NavratNaZacatek`](../mobile/navigace-zalozek-a-navrat.md#symbol-fbecb0248a5b2e71). Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používá ho helper [`_Seznam`](#symbol-a9d7d82ba4bb4c03).

<a id="symbol-f51641fa9f2ef073"></a>
#### `_SeznamState.initState`

**ID:** `SYMBOL-f51641fa9f2ef073` · **Umístění:** `46–54` · **Role:** člen třídy · **Vlastník:** [`_SeznamState`](#symbol-41fa948caf751a6a)

Vytvoří [`NavratNaZacatek`](../mobile/navigace-zalozek-a-navrat.md#symbol-fbecb0248a5b2e71) s indexem záložky, controllerem a příznakem animace z widgetu.

<a id="symbol-7d9570fc4bd55869"></a>
#### `_SeznamState.dispose`

**ID:** `SYMBOL-7d9570fc4bd55869` · **Umístění:** `56–61` · **Role:** člen třídy · **Vlastník:** [`_SeznamState`](#symbol-41fa948caf751a6a)

Uvolní objekt návratu a controller.

<a id="symbol-455351f5f32fb920"></a>
#### `_SeznamState.build`

**ID:** `SYMBOL-455351f5f32fb920` · **Umístění:** `63–74` · **Role:** člen třídy · **Vlastník:** [`_SeznamState`](#symbol-41fa948caf751a6a)

`Scaffold` s `ListView.builder` s klíčem `seznam_` a názvem, s controllerem a 100 položkami (builder níže).

<a id="symbol-073845a94c974a49"></a>
#### `_Stranka`

**ID:** `SYMBOL-073845a94c974a49` · **Umístění:** `77–84` · **Role:** atrapa nebo třída na oko

Jednoduchá stránka s textem názvu (podstránky a Statistiky). Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-fc01b572b72f10ab).

<a id="symbol-4059100b642dd5d6"></a>
#### `_Stranka.new`

**ID:** `SYMBOL-4059100b642dd5d6` · **Umístění:** `78` · **Role:** konstruktor třídy · **Vlastník:** [`_Stranka`](#symbol-073845a94c974a49)

Konstruktor s názvem.

<a id="symbol-a7a49b13110f4862"></a>
#### `_Stranka.build`

**ID:** `SYMBOL-a7a49b13110f4862` · **Umístění:** `82–83` · **Role:** člen třídy · **Vlastník:** [`_Stranka`](#symbol-073845a94c974a49)

`Scaffold` s textem názvu.

<a id="symbol-152d4d2946ed53eb"></a>
#### `_TestShell`

**ID:** `SYMBOL-152d4d2946ed53eb` · **Umístění:** `86–112` · **Role:** atrapa nebo třída na oko

Testovací obal shellu se spodní lištou. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-fc01b572b72f10ab).

<a id="symbol-192ec7b7ba0bb073"></a>
#### `_TestShell.new`

**ID:** `SYMBOL-192ec7b7ba0bb073` · **Umístění:** `87` · **Role:** konstruktor třídy · **Vlastník:** [`_TestShell`](#symbol-152d4d2946ed53eb)

Konstruktor s `shell` a klíči navigátorů větví.

<a id="symbol-ba2d012f424ac2c8"></a>
#### `_TestShell.build`

**ID:** `SYMBOL-ba2d012f424ac2c8` · **Umístění:** `92–111` · **Role:** člen třídy · **Vlastník:** [`_TestShell`](#symbol-152d4d2946ed53eb)

`Scaffold` s tělem `shell` a lištou 4 tlačítek `TextButton` s klíči `tab0` až `tab3` a texty `T0` až `T3`; stisk volá [`TabNavigace.onTabTapped`](../mobile/navigace-zalozek-a-navrat.md#symbol-440bd78ea22b3ff6) (closure níže).

<a id="symbol-94f8651d7ef95053"></a>
#### `main`

**ID:** `SYMBOL-94f8651d7ef95053` · **Umístění:** `114–284` · **Role:** registrační kořen

Registrační kořen. Proměnné `keys` a `router` deklaruje `main`. Lokální `void main()` registruje `setUp` a 7 případů na nejvyšší úrovni a definuje lokální funkce [`main.start`](#symbol-de12f218348f8211), [`main.tab`](#symbol-62ca76338aa53c6d), [`main.pozice`](#symbol-e203294ec516a996), [`main.odscrolluj`](#symbol-0de0d5e42c8049f6); volajícím je testovací framework.

<a id="symbol-fc01b572b72f10ab"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-fc01b572b72f10ab` · **Volání:** ř. 118 · **Umístění:** `118–182` · **Role:** registrační kořen

Před případy vytvoří 4 klíče navigátorů a `GoRouter` s počátkem `/dashboard` a `StatefulShellRoute.indexedStack` s obalem [`_TestShell`](#symbol-152d4d2946ed53eb); větev 0 má `/dashboard` (seznam `PREHLED` s indexem `TabNavigace.prehledIndex` a animací) a `/detail0`, větev 1 `/record-history` (seznam `DENIK` s indexem 1), větev 2 `/insulin-statistics` (stránka `STATISTIKY`) a větev 3 `/menu` (seznam `MENU` s indexem `TabNavigace.menuIndex`) a `/garmin-pair`. Seznamy a stránky tvoří [`_Seznam`](#symbol-a9d7d82ba4bb4c03) a [`_Stranka`](#symbol-073845a94c974a49) v builderech (níže).

<a id="symbol-de12f218348f8211"></a>
#### `main.start`

**ID:** `SYMBOL-de12f218348f8211` · **Umístění:** `184–187` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-94f8651d7ef95053)

Lokální funkce `main`: vykreslí `MaterialApp.router` s routerem a počká na `pumpAndSettle`. Podle výskytu jména ve zdroji ho používá 6 z 7 případů modulu (č. 4.1, 4.2, 4.3, 4.4, 4.5, 4.6).

<a id="symbol-62ca76338aa53c6d"></a>
#### `main.tab`

**ID:** `SYMBOL-62ca76338aa53c6d` · **Umístění:** `189–192` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-94f8651d7ef95053)

Lokální funkce `main`: ťukne na tlačítko s klíčem `tab` a číslem záložky a počká na `pumpAndSettle`. Podle výskytu jména ve zdroji ho používá 6 z 7 případů modulu (č. 4.1, 4.2, 4.3, 4.4, 4.5, 4.6).

<a id="symbol-e203294ec516a996"></a>
#### `main.pozice`

**ID:** `SYMBOL-e203294ec516a996` · **Umístění:** `194–202` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-94f8651d7ef95053)

Lokální funkce `main`: vrátí `ScrollPosition` scrollovatelného prvku uvnitř seznamu s klíčem `seznam_` a názvem, i mimo obrazovku. Podle výskytu jména ve zdroji ho používá 5 z 7 případů modulu (č. 4.1, 4.2, 4.3, 4.4, 4.5); dále helper [`main.odscrolluj`](#symbol-0de0d5e42c8049f6).

<a id="symbol-0de0d5e42c8049f6"></a>
#### `main.odscrolluj`

**ID:** `SYMBOL-0de0d5e42c8049f6` · **Umístění:** `204–208` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-94f8651d7ef95053)

Lokální funkce `main`: přes [`main.pozice`](#symbol-e203294ec516a996) skočí na 1500, zavolá `pump` a ověří, že poloha je 1500. Podle výskytu jména ve zdroji ho používá 5 z 7 případů modulu (č. 4.1, 4.2, 4.3, 4.4, 4.5).

## Modul 5: `b8_potraviny_bls_2026_10_test.dart`

**Zdroj:** `mobile/test/presentation/b8_potraviny_bls_2026_10_test.dart`

Případy 5.1–5.5 vykreslí kartu [`NutritionCard`](../mobile/karta-potraviny.md#symbol-7e1e66218b738ebf) přes [`_pumpKarta`](#symbol-526d7a309f840cb1) pro konstanty [`PublicFood`](../mobile/potraviny-klient.md#symbol-54894d9ad46d41f2) modulu: knedlík a guláš ze zdroje `bls` (důvěryhodnost A a B) a jogurt z Open Food Facts s čárovým kódem (důvěryhodnost B). Případy 5.6–5.8 čtou zdroj hledání, Nastavení a soubory ARB jako text. Hlavička souboru (ř. 1–16) uvádí, že server od backendu 1.35.0 vrací i položky obecné tabulky BLS 4.0 a že se testuje jen text, ne číslo sacharidů; odstavec „Dnes spadne“ a komentáře „Dnes:“ v případech popisují stav před opravou a jsou historické. Sacharidy jsou v g.

### Dohledatelné test cases

<a id="symbol-3aa32c4af2f542e7"></a>
#### 5.1 Zdroj `bls` má na kartě název „Obecná tabulka (BLS)“ a vlastní ikonu

**ID:** `SYMBOL-3aa32c4af2f542e7` · **Volání `testWidgets`:** ř. 67 · **Callback:** `68–77` · **Skupina:** [`main.@group:1`](#symbol-9505f0b0e9977093) · **Původní název:** `⭐ zdroj bls ⇒ „Obecná tabulka (BLS)", ne holé „bls"`

**Příprava:** Karta knedlíku (`source` `bls`) přes [`_pumpKarta`](#symbol-526d7a309f840cb1).

**Požadovaný assert contract:** Text `Obecná tabulka (BLS)` je jednou, holé `bls` není, ikona `📊` není a ikona `📗` je jednou.

**Meze:** Kontroluje se jen přesná shoda textů; umístění řádku zdroje se nekontroluje. Vazba: případ ověřuje jen texty a ikonu zdroje potraviny; přepočet sacharidů se zde nezkouší.

<a id="symbol-d7c84874ee3cb053"></a>
#### 5.2 Zdroj `bls` ukáže upozornění na průměrnou hodnotu a sacharidy zůstanou

**ID:** `SYMBOL-d7c84874ee3cb053` · **Volání `testWidgets`:** ř. 79 · **Callback:** `80–104` · **Skupina:** [`main.@group:1`](#symbol-9505f0b0e9977093) · **Původní název:** `⭐ bls ⇒ upozornění „průměrná hodnota — ověřte"`

**Příprava:** Karta knedlíku přes [`_pumpKarta`](#symbol-526d7a309f840cb1).

**Požadovaný assert contract:** Prvek s klíčem `nutrition_card_bls_prumer` je jednou; uvnitř něj je jednou text obsahující `Průměrná hodnota` a jednou text obsahující `Ověřte`; na kartě je jednou text `25,3 g`.

**Meze:** Že jde o porci 100 g, je jen v komentáři; přepočet na jinou porci se nezkouší. Vazba: [CALC-MOBILE-NUTRITION-SNAPSHOT-DAY](../../technika/vyziva-mobilni-jadro.md).

<a id="symbol-be9afc6bafe71551"></a>
#### 5.3 Zdroj `bls` s důvěryhodností B má štítek „Průměr (recept)“

**ID:** `SYMBOL-be9afc6bafe71551` · **Volání `testWidgets`:** ř. 106 · **Callback:** `107–114` · **Skupina:** [`main.@group:1`](#symbol-9505f0b0e9977093) · **Původní název:** `⭐ bls + confidence B ⇒ „Průměr (recept)", ne „Etiketove"`

**Příprava:** Karta guláše (`source` `bls`, `confidence` B) přes [`_pumpKarta`](#symbol-526d7a309f840cb1).

**Požadovaný assert contract:** Text `Etiketové` není a text `Průměr (recept)` je jednou.

**Meze:** Původní název jmenuje dřívější text bez diakritiky; aserce hledá nepřítomnost textu s diakritikou `Etiketové` (komentář na ř. 111). Vazba: případ ověřuje jen texty a ikonu zdroje potraviny; přepočet sacharidů se zde nezkouší.

<a id="symbol-c70717079dd4b116"></a>
#### 5.4 Zdroj `bls` s důvěryhodností A má štítek „Tabulkové“

**ID:** `SYMBOL-c70717079dd4b116` · **Volání `testWidgets`:** ř. 116 · **Callback:** `116–121` · **Skupina:** [`main.@group:1`](#symbol-9505f0b0e9977093) · **Původní název:** `bls + confidence A ⇒ „Tabulkové"`

**Příprava:** Karta knedlíku (`confidence` A) přes [`_pumpKarta`](#symbol-526d7a309f840cb1).

**Požadovaný assert contract:** Text `Tabulkové` je jednou a text `Ověřeno` není.

**Meze:** Jen přesná shoda textu štítku. Vazba: případ ověřuje jen texty a ikonu zdroje potraviny; přepočet sacharidů se zde nezkouší.

<a id="symbol-71ff6d7520110e2e"></a>
#### 5.5 Potravina z Open Food Facts zůstane beze změny: štítek „Etiketové“ a bez upozornění BLS

**ID:** `SYMBOL-71ff6d7520110e2e` · **Volání `testWidgets`:** ř. 123 · **Callback:** `124–135` · **Skupina:** [`main.@group:1`](#symbol-9505f0b0e9977093) · **Původní název:** `pozitivní kontrola: OFF beze změny (Etiketove, bez upozornění BLS)`

**Příprava:** Karta jogurtu z Open Food Facts (`confidence` B, bez `source`) přes [`_pumpKarta`](#symbol-526d7a309f840cb1).

**Požadovaný assert contract:** Text obsahující `Open Food Facts` je jednou, text `Etiketové` je jednou, prvek s klíčem `nutrition_card_bls_prumer` není a text `Obecná tabulka (BLS)` není.

**Meze:** Původní název uvádí u Open Food Facts štítek „Etiketove“ bez diakritiky, aserce na ř. 129 ale požaduje text `Etiketové` (komentář na ř. 128 uvádí opravu ARB). Platí kód (FIND-D3-1971). Vazba: případ ověřuje jen texty a ikonu zdroje potraviny; přepočet sacharidů se zde nezkouší.

<a id="symbol-fb3cc7ff5c5040a7"></a>
#### 5.6 Výsledky hledání berou název i ikonu zdroje ze sdílené funkce

**ID:** `SYMBOL-fb3cc7ff5c5040a7` · **Volání `test`:** ř. 139 · **Callback:** `140–147` · **Skupina:** [`main.@group:2`](#symbol-54181df62bce1cba) · **Původní název:** `výsledky hledání berou název i ikonu zdroje ze sdílené funkce (bls se štítkem)`

**Příprava:** Soubor `lib/presentation/pages/food/food_search_page.dart` se čte jako text relativně k pracovnímu adresáři `mobile`.

**Požadovaný assert contract:** Text neobsahuje `_sourceIcon(` a obsahuje `ikonaZdrojePotraviny(` a `popisZdrojePotraviny(` (funkce [`ikonaZdrojePotraviny`](../mobile/karta-potraviny.md#symbol-1c21f619d75357df) a [`popisZdrojePotraviny`](../mobile/karta-potraviny.md#symbol-eea7de129cca8ad7)).

**Meze:** Textová kontrola zdroje: že výsledek hledání u `bls` ukáže štítek, se nevykresluje. Vazba: případ čte zdrojový soubor jako text; nejde o výpočet.

<a id="symbol-e1494cc23e2bd743"></a>
#### 5.7 O aplikaci uvádí atribuci BLS hned za Open Food Facts

**ID:** `SYMBOL-e1494cc23e2bd743` · **Volání `test`:** ř. 149 · **Callback:** `149–158` · **Skupina:** [`main.@group:2`](#symbol-54181df62bce1cba) · **Původní název:** `⭐ O aplikaci: atribuce BLS (CC BY 4.0) vedle Open Food Facts`

**Příprava:** Soubor `lib/presentation/pages/settings/settings_page.dart` se čte jako text.

**Požadovaný assert contract:** Pozice textu `Open Food Facts (openfoodfacts.org)` je větší než 0, pozice klíče `b8FoodAttributionBls` leží za ní a rozdíl pozic je menší než 400 znaků.

**Meze:** Že jde o tutéž dlaždici, se dovozuje jen ze vzdálenosti v textu; obrazovka se nevykresluje. Vazba: případ čte zdrojový soubor jako text; nejde o výpočet.

<a id="symbol-a400c4a7a8ae854c"></a>
#### 5.8 Text atribuce BLS má v jazycích `cs`, `en` a `sk` licenci, autora a odkazy

**ID:** `SYMBOL-a400c4a7a8ae854c` · **Volání `test`:** ř. 160 · **Callback:** `161–175` · **Skupina:** [`main.@group:2`](#symbol-54181df62bce1cba) · **Původní název:** `⭐ text atribuce ve všech jazycích: BLS 4.0, Max Rubner-Institut, CC BY 4.0, odkazy`

**Příprava:** Pro `cs`, `en` a `sk` se čte `lib/l10n/app_$loc.arb` a regulárním výrazem se z něj vezme hodnota klíče `b8FoodAttributionBls`.

**Požadovaný assert contract:** Hodnota existuje a obsahuje `(BLS) 4.0`, `Max Rubner-Institut`, `CC BY 4.0`, `blsdb.de` a `creativecommons.org/licenses/by/4.0`.

**Meze:** Textová kontrola souborů ARB; výraz bere hodnotu jen do první uvozovky. Vazba: případ čte zdrojový soubor jako text; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-526d7a309f840cb1"></a>
#### `_pumpKarta`

**ID:** `SYMBOL-526d7a309f840cb1` · **Umístění:** `53–63` · **Role:** pomocná definice

Vykreslí `MaterialApp` s českým locale a lokalizacemi aplikace a v `Scaffold` kartu [`NutritionCard`](../mobile/karta-potraviny.md#symbol-7e1e66218b738ebf) pro zadanou potravinu; pak jednou `pump`. Podle výskytu jména ve zdroji ho používá 5 z 8 případů modulu (č. 5.1, 5.2, 5.3, 5.4, 5.5).

<a id="symbol-a5af06ee2c121798"></a>
#### `main`

**ID:** `SYMBOL-a5af06ee2c121798` · **Umístění:** `65–177` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-9505f0b0e9977093"></a>
#### `main.@group:1`

**ID:** `SYMBOL-9505f0b0e9977093` · **Volání:** ř. 66 · **Umístění:** `66–136` · **Role:** registrační kořen

Skupina `B8 BLS — karta potraviny` registruje 5 případů (č. 5.1, 5.2, 5.3, 5.4, 5.5).

<a id="symbol-54181df62bce1cba"></a>
#### `main.@group:2`

**ID:** `SYMBOL-54181df62bce1cba` · **Volání:** ř. 138 · **Umístění:** `138–176` · **Role:** registrační kořen

Skupina `B8 BLS — hledání a atribuce (text zdrojů)` registruje 3 případy (č. 5.6, 5.7, 5.8).

## Modul 6: `citelnost_tmavy_rezim_f1_6_2026_10_07_test.dart`

**Zdroj:** `mobile/test/presentation/citelnost_tmavy_rezim_f1_6_2026_10_07_test.dart`

Widgetové případy vykreslí kartu návrhu dávky [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) v tmavém tématu [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4) nebo ve světlém `ThemeData` s cubitem [`_StavCubit`](#symbol-ea672709373dfa29) nastaveným na pevný stav a kontrolují kontrast textů v barevných boxech varování přes [`_overBox`](#symbol-78c15525026b0c46) a [`_kontrast`](#symbol-27cf3037bae07cd8). Hlavička souboru (ř. 1–24) uvádí příčinu F1-6: texty natvrdo `Colors.grey.shade900` a `shade800` na průsvitném barevném pozadí měly na tmavé kartě kontrast asi 1–2 : 1, zatímco WCAG chce aspoň 4,5; mění se jen barva textu, ne texty, pozadí, výpočet dávky ani alarmy. Odstavec „Dnes padá“ je historický. Glykémie je v mmol/l, dávka a IOB v U, sacharidy v g; výpočet dávky se zde nespouští, stavy karty jsou zadané přímo.

### Dohledatelné test cases

<a id="symbol-f80059c9770aaf20"></a>
#### 6.1 Záporná kontrola: dřívější tmavě šedé texty jsou na průsvitných boxech tmavé karty nečitelné

**ID:** `SYMBOL-f80059c9770aaf20` · **Volání `test`:** ř. 368 · **Callback:** `369–384` · **Původní název:** `záporná kontrola: dřívější šedé #212121 / #424242 na průsvitných boxech tmavé karty jsou nečitelné (_2026_10_07)`

**Příprava:** Tmavé téma [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4); pro barvy boxů z konstanty `_barvyBoxu` (oranžová, jantarová, světle modrá, zelená a modrošedá s průhledností) a pozadí z [`_zakladniPozadi`](#symbol-00f55d8bf401828a) se barva boxu složí přes `Color.alphaBlend`.

**Požadovaný assert contract:** Kontrast z [`_kontrast`](#symbol-27cf3037bae07cd8) je pro `Colors.grey.shade900` i `Colors.grey.shade800` menší než 4.5 a pro `colorScheme.onSurface` tématu aspoň 4.5.

**Meze:** Počítají se jen barvy, karta se nevykresluje; komentář o tom, proč testy dřív padaly, je historický. Vazba: případ ověřuje kontrast barev textu; výpočet dávky, IOB ani alarmů se nezkouší.

<a id="symbol-556e19d39a30dd4f"></a>
#### 6.2 Statická kontrola: v souborech karty dávky, korekce a potraviny už není natvrdo tmavá šedá

**ID:** `SYMBOL-556e19d39a30dd4f` · **Volání `test`:** ř. 386 · **Callback:** `387–403` · **Původní název:** `statická kontrola: v boxech karty dávky, korekce a potraviny už nezůstala natvrdo tmavá šedá u textu (_2026_10_07)`

**Příprava:** Soubory `lib/presentation/widgets/meal_insight_card.dart`, `lib/presentation/pages/korekce/korekce_page.dart` a `lib/presentation/widgets/nutrition_card.dart` se čtou po řádcích relativně k `mobile`; z řádku se bere část před prvním `//`.

**Požadovaný assert contract:** Žádná taková část neodpovídá výrazu `Colors\.grey\.shade(900|800)|Colors\.black87`.

**Meze:** Kontrola prochází celé soubory, ne jen boxy, a je jen textová; řez na prvním `//` vynechá i zbytek řádku za `//` uvnitř řetězce. Vazba: případ čte zdrojové soubory jako text; nejde o výpočet.

<a id="symbol-801cc66d073325a3"></a>
#### 6.3 V tmavém tématu jsou varování na kartě dávky čitelná s kontrastem aspoň 4,5

**ID:** `SYMBOL-801cc66d073325a3` · **Volání `testWidgets`:** ř. 405 · **Callback:** `407–409` · **Původní název:** `tmavé téma ⇒ varování na kartě dávky (IOB strop, léčená hypo, glukometr, nemoc, regenerace, pizza) čitelná, kontrast ≥ 4,5 (_2026_10_07)`

**Příprava:** [`main.overReady`](#symbol-efd3c2a5937daad5) s [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4).

**Požadovaný assert contract:** Boxy stropu aktivního inzulinu, nedávno léčené hypoglykémie, výpočtu z glukometru, nemoci, nízké regenerace a pizza efektu existují, mají aspoň jeden text, ten má barvu a kontrast aspoň 4.5 proti složeným pozadím (helper `_overBox`); prvek odkryté dávky bez stropu je ve stromu jednou.

**Meze:** Stav karty je zadaný přímo, server ani výpočet dávky se nevolají; texty uvnitř tlačítek se nekontrolují. Vazba: případ ověřuje kontrast barev textu; výpočet dávky, IOB ani alarmů se nezkouší.

<a id="symbol-d2c107eaf71c66ee"></a>
#### 6.4 V tmavém tématu jsou čitelné boxy jídla sacharidů, konfliktu glukometru, starého CGM a nesladěných dávek

**ID:** `SYMBOL-d2c107eaf71c66ee` · **Volání `testWidgets`:** ř. 411 · **Callback:** `412–414` · **Původní název:** `tmavé téma ⇒ boxy „sněz sacharidy", konflikt glukometru, staré CGM a nesladěné dávky čitelné (_2026_10_07)`

**Příprava:** [`main.overOstatniStavy`](#symbol-764afce44a141278) s [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4).

**Požadovaný assert contract:** Boxy kolem nadpisů `Vysoký aktivní inzulín`, `Snězte ~15g sacharidů`, `CGM a glukometr se liší`, `Není aktuální CGM` a `Dávky nejsou sladěné se serverem` existují a jejich texty mají barvu a kontrast aspoň 4.5 (helper `_overBox`).

**Meze:** Stavy jsou zadané přímo; hodnoty CGM a IOB v nich slouží jen k vykreslení karty. Vazba: případ ověřuje kontrast barev textu; výpočet dávky, IOB ani alarmů se nezkouší.

<a id="symbol-dc0317084c7b6c5e"></a>
#### 6.5 V tmavém tématu je čitelný box USDA vlákniny

**ID:** `SYMBOL-dc0317084c7b6c5e` · **Volání `testWidgets`:** ř. 416 · **Callback:** `417–419` · **Původní název:** `tmavé téma ⇒ USDA vláknina čitelná (_2026_10_07)`

**Příprava:** [`main.overUsda`](#symbol-6120fef65575a42c) s [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4).

**Požadovaný assert contract:** Box kolem textu `kUsdaVlakninaText` existuje a jeho texty mají barvu a kontrast aspoň 4.5 (helper `_overBox`).

**Meze:** Box se vykresluje samostatně, mimo kartu návrhu dávky. Vazba: případ ověřuje kontrast barev textu; výpočet dávky, IOB ani alarmů se nezkouší.

<a id="symbol-8d37712fb4952b23"></a>
#### 6.6 Ve světlém tématu jsou všechna varování čitelná s kontrastem aspoň 4,5

**ID:** `SYMBOL-8d37712fb4952b23` · **Volání `testWidgets`:** ř. 421 · **Callback:** `422–427` · **Původní název:** `světlé téma ⇒ všechna varování čitelná, kontrast ≥ 4,5 (_2026_10_07)`

**Příprava:** Téma `ThemeData` se světlým jasem a Material 3; postupně [`main.overReady`](#symbol-efd3c2a5937daad5), [`main.overOstatniStavy`](#symbol-764afce44a141278) a [`main.overUsda`](#symbol-6120fef65575a42c).

**Požadovaný assert contract:** Tytéž požadavky jako v případech 6.3–6.5, ve světlém tématu.

**Meze:** Světlé téma není `AppTheme` aplikace, ale obecné `ThemeData`. Vazba: případ ověřuje kontrast barev textu; výpočet dávky, IOB ani alarmů se nezkouší.

### Vlastní pomocné definice a registrace

<a id="symbol-246719710852bb9d"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-246719710852bb9d` · **Umístění:** `42` · **Role:** atrapa nebo třída na oko

Atrapa `BolusCalculatorApiClient` přes `Mock` z balíčku mocktail. Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-754689aa454ff2d8), [`main.@setUp:1`](#symbol-89ee2b0948ff7b9f).

<a id="symbol-ea672709373dfa29"></a>
#### `_StavCubit`

**ID:** `SYMBOL-ea672709373dfa29` · **Umístění:** `44–54` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 44–45, deklarace na ř. 46: potomek [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b), kterému test nastaví stav přímo bez serveru. Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používá ho helper [`main.pumpCard`](#symbol-890649be8b9fd8db).

<a id="symbol-27962fde88e98012"></a>
#### `_StavCubit.new`

**ID:** `SYMBOL-27962fde88e98012` · **Umístění:** `47–51` · **Role:** konstruktor třídy · **Vlastník:** [`_StavCubit`](#symbol-ea672709373dfa29)

Konstruktor předá `api`, `glucoseDao` a `insulinDao` rodiči.

<a id="symbol-24deb5acd41afc0e"></a>
#### `_StavCubit.nastav`

**ID:** `SYMBOL-24deb5acd41afc0e` · **Umístění:** `53` · **Role:** člen třídy · **Vlastník:** [`_StavCubit`](#symbol-ea672709373dfa29)

Vyšle zadaný stav přes `emit`.

<a id="symbol-27cf3037bae07cd8"></a>
#### `_kontrast`

**ID:** `SYMBOL-27cf3037bae07cd8` · **Umístění:** `56–62` · **Role:** pomocná definice

Kontrastní poměr barev podle relativní luminance (`computeLuminance`): (světlejší + 0.05) / (tmavší + 0.05). Podle výskytu jména ve zdroji ho používá 1 z 6 případů modulu (č. 6.1); dále helper [`_overBox`](#symbol-78c15525026b0c46).

<a id="symbol-b353c6437b813b62"></a>
#### `_navrh`

**ID:** `SYMBOL-b353c6437b813b62` · **Umístění:** `64–107` · **Role:** pomocná definice

Doc komentář na ř. 64, deklarace na ř. 65: odpověď `BolusSuggestionResponse.fromJson` s ID návrhu 61, navrženou dávkou 10.0 U, zdrojem `icr`, rozpisem (dávka k jídlu 18.0 U, úprava za IOB −6.0 U, cíl 6.0 mmol/l, ISF 2.0 mmol/l na U), stropem aktivního inzulinu (IOB 6.0 U, dávka bez stropu 12.0 U a se stropem 10.0 U, strop 16.0 U, texty stropu) a opožděnou absorpcí `detected: true`; platnost 15 minut od okamžiku volání. Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používají ho helpery [`main.stavReady`](#symbol-9c2e1e0899787120), [`main.overOstatniStavy`](#symbol-764afce44a141278).

<a id="symbol-00f55d8bf401828a"></a>
#### `_zakladniPozadi`

**ID:** `SYMBOL-00f55d8bf401828a` · **Umístění:** `109–111` · **Role:** pomocná definice

Doc komentář na ř. 109, deklarace na ř. 110: vrátí pozadí, na kterých boxy leží, tedy `colorScheme.surface` a `scaffoldBackgroundColor` tématu. Podle výskytu jména ve zdroji ho používá 1 z 6 případů modulu (č. 6.1); dále helper [`_overBox`](#symbol-78c15525026b0c46).

<a id="symbol-1fd629d91cc12282"></a>
#### `_boxKolem`

**ID:** `SYMBOL-1fd629d91cc12282` · **Umístění:** `124–135` · **Role:** pomocná definice

Doc komentář na ř. 124, deklarace na ř. 125: vrátí prvního předka prvního nalezeného prvku, který je `Container` s `BoxDecoration` s barvou (predikát níže). Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používají ho helpery [`main.overReady`](#symbol-efd3c2a5937daad5), [`main.overOstatniStavy`](#symbol-764afce44a141278), [`main.overUsda`](#symbol-6120fef65575a42c).

<a id="symbol-78c15525026b0c46"></a>
#### `_overBox`

**ID:** `SYMBOL-78c15525026b0c46` · **Umístění:** `137–175` · **Role:** pomocná definice

Doc komentář na ř. 137–140, deklarace na ř. 141: požaduje, aby box byl ve stromu jednou, vezme barvu jeho `BoxDecoration` a složí ji přes pozadí z [`_zakladniPozadi`](#symbol-00f55d8bf401828a). Pak vybere `RichText` uvnitř boxu, které neleží v tlačítku `ButtonStyleButton` (closure níže), požaduje neprázdný výběr a u vybraných textů barvu a kontrast z [`_kontrast`](#symbol-27cf3037bae07cd8) aspoň 4.5 proti složeným pozadím. Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používají ho helpery [`main.overReady`](#symbol-efd3c2a5937daad5), [`main.overOstatniStavy`](#symbol-764afce44a141278), [`main.overUsda`](#symbol-6120fef65575a42c).

<a id="symbol-754689aa454ff2d8"></a>
#### `main`

**ID:** `SYMBOL-754689aa454ff2d8` · **Umístění:** `177–428` · **Role:** registrační kořen

Registrační kořen. Proměnné `db` a `api` deklaruje `main`. Lokální `void main()` registruje `setUp`, `tearDown` a 6 případů na nejvyšší úrovni a definuje lokální funkce [`main.pumpCard`](#symbol-890649be8b9fd8db), [`main.stavReady`](#symbol-9c2e1e0899787120), [`main.overReady`](#symbol-efd3c2a5937daad5), [`main.overOstatniStavy`](#symbol-764afce44a141278), [`main.overUsda`](#symbol-6120fef65575a42c); volajícím je testovací framework.

<a id="symbol-89ee2b0948ff7b9f"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-89ee2b0948ff7b9f` · **Volání:** ř. 181 · **Umístění:** `181–187` · **Role:** registrační kořen

Prázdné předvolby, databáze v paměti, nová [`MockBolusApi`](#symbol-246719710852bb9d) a vynulovaný `GetIt` s registrovanou databází.

<a id="symbol-5026b194f88a6e8d"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-5026b194f88a6e8d` · **Volání:** ř. 189 · **Umístění:** `189–192` · **Role:** registrační kořen

Vynuluje `GetIt` a zavře databázi.

<a id="symbol-890649be8b9fd8db"></a>
#### `main.pumpCard`

**ID:** `SYMBOL-890649be8b9fd8db` · **Umístění:** `194–231` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-754689aa454ff2d8)

Lokální funkce `main`: nastaví plochu 1000 × 9000 při poměru pixelů 1.0 s návratem přes `addTearDown`, vytvoří [`_StavCubit`](#symbol-ea672709373dfa29) s atrapou API a DAO databáze a zadaný stav mu nastaví přes [`_StavCubit.nastav`](#symbol-24deb5acd41afc0e); vykreslí `MaterialApp` se zadaným tématem a českým locale a v něm [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) (jídlo 1 `Pizza`, 1 porce, prázdné akce níže) pod `BlocProvider` s tímto cubitem; pak `pump` a `pump` po 50 ms a vrátí cubit. Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používají ho helpery [`main.overReady`](#symbol-efd3c2a5937daad5), [`main.overOstatniStavy`](#symbol-764afce44a141278).

<a id="symbol-9c2e1e0899787120"></a>
#### `main.stavReady`

**ID:** `SYMBOL-9c2e1e0899787120` · **Umístění:** `233–248` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-754689aa454ff2d8)

Lokální funkce `main`: stav [`BolusCalcReady`](../mobile/kalkulacka-rizeni.md#symbol-b07f27014e55b396) s návrhem z [`_navrh`](#symbol-b353c6437b813b62), CGM 9.4 mmol/l, IOB 6.0 U, trendem `stable`, časem CGM před 3 minutami, upravenou dávkou 10.0 U, příznakem nemoci s nadpisem a textem, nízkou regenerací, záchranou hypoglykémie před 18 minutami, výpočtem z glukometru a odkrytým stropem. Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používá ho helper [`main.overReady`](#symbol-efd3c2a5937daad5).

<a id="symbol-efd3c2a5937daad5"></a>
#### `main.overReady`

**ID:** `SYMBOL-efd3c2a5937daad5` · **Umístění:** `250–294` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-754689aa454ff2d8)

Lokální funkce `main`: přes [`main.pumpCard`](#symbol-890649be8b9fd8db) vykreslí kartu ve stavu z [`main.stavReady`](#symbol-9c2e1e0899787120) a přes [`_overBox`](#symbol-78c15525026b0c46) ověří box s klíčem `bolus_iob_strop`, box kolem textu `jste léčili hypoglykémii` (přes [`_boxKolem`](#symbol-1fd629d91cc12282)), boxy s klíči `bolus_z_glukometru` a `bolus_sick_day`, box kolem klíče `bolus_recovery_low` a box kolem textu `Pizza efekt`. Prvek s klíčem `bolus_iob_strop_odkryto` musí být ve stromu jednou; komentář na ř. 261 ho nazývá hlídaným, kontrast tohoto prvku ale helper samostatně neověřuje. Nakonec zavře cubit v `runAsync`. Podle výskytu jména ve zdroji ho používají 2 z 6 případů modulu (č. 6.3, 6.6).

<a id="symbol-764afce44a141278"></a>
#### `main.overOstatniStavy`

**ID:** `SYMBOL-764afce44a141278` · **Umístění:** `296–351` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-754689aa454ff2d8)

Lokální funkce `main`: postupně vykreslí kartu přes [`main.pumpCard`](#symbol-890649be8b9fd8db) a přes [`_overBox`](#symbol-78c15525026b0c46) s [`_boxKolem`](#symbol-1fd629d91cc12282) ověří boxy kolem nadpisů: `BolusCalcEatCarbs` (CGM 5.1 mmol/l, IOB 7.0 U, doporučeno 15 g sacharidů) s nadpisy `Vysoký aktivní inzulín` a `Snězte ~15g sacharidů`; `BolusCalcGlukometrKonflikt` (CGM 8.1 mmol/l, glukometr 3.6 mmol/l) s nadpisem `CGM a glukometr se liší`; `BolusCalcStaleCgm` (poslední CGM 6.2 mmol/l před 40 minutami) s nadpisem `Není aktuální CGM`; `BolusCalcIobUnsynced` (IOB 3.0 U, nesladěno 2.0 U v 1 dávce) s nadpisem `Dávky nejsou sladěné se serverem`. Po stavu zavře cubit v `runAsync`. Podle výskytu jména ve zdroji ho používají 2 z 6 případů modulu (č. 6.4, 6.6).

<a id="symbol-6120fef65575a42c"></a>
#### `main.overUsda`

**ID:** `SYMBOL-6120fef65575a42c` · **Umístění:** `353–366` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-754689aa454ff2d8)

Lokální funkce `main`: vykreslí `MaterialApp` se zadaným tématem a [`UsdaVlakninaBox`](../mobile/karta-navrhu.md#symbol-a61ecb3aa90980a3) a přes [`_overBox`](#symbol-78c15525026b0c46) ověří box kolem textu `kUsdaVlakninaText` (přes [`_boxKolem`](#symbol-1fd629d91cc12282)). Podle výskytu jména ve zdroji ho používají 2 z 6 případů modulu (č. 6.5, 6.6).

## Modul 7: `dialog_se_opravdu_ukaze_test.dart`

**Zdroj:** `mobile/test/presentation/consents/dialog_se_opravdu_ukaze_test.dart`

Případy vykreslí skutečnou obrazovku [`ConsentsPage`](../mobile/souhlasy-obrazovky.md#symbol-27500d324bdff477) nad skutečným `Dio` s produkčním [`ErrorTelemetryInterceptor`](../mobile/http-telemetrie.md#symbol-e4d18f42580d4510) a s adaptérem na oko [`_Server`](#symbol-ea1379bf1b017a29), který na nepotvrzené odvolání souhlasu s integracemi odpoví 409. Hlavička souboru (ř. 1–25) uvádí reprodukci chyby z 15. 9. 2026, kdy se dialog odvolání neukázal, a výslovně uvádí, co test nepokrývá: `AuthInterceptor` (fronta a obnova tokenu) v testu chybí, protože trezor `flutter_secure_storage` nemá v testovacím prostředí nativní stranu. Komentář u konstanty `_odmitnuti409` (ř. 44–50) uvádí, že tvar `{"error": …}` odpovídá serveru a že dřívější tvar `{"detail": …}` byl vymyšlený; server se zde nevolá.

### Dohledatelné test cases

<a id="symbol-fe334c8e1890ca97"></a>
#### 7.1 Vypnutí integrací ukáže dialog odvolání s konkrétním zdrojem

**ID:** `SYMBOL-fe334c8e1890ca97` · **Volání `testWidgets`:** ř. 156 · **Callback:** `156–178` · **Původní název:** `🔴 TA REPRODUKCE: vypnutí integrací ukáže dialog`

**Příprava:** [`main.otevriObrazovku`](#symbol-14ce6bcbf575f315), přepínač z [`main.prepinacIntegraci`](#symbol-e6bbec7024b94cf1), ťuknutí na něj a `pumpAndSettle`.

**Požadovaný assert contract:** Přepínač je ve stromu jednou; po ťuknutí je text `Odvoláním se zastaví sběr dat` jednou, text obsahující `Dexcom` aspoň jednou a text obsahující `noční alarmy` jednou.

**Meze:** Bez `AuthInterceptor`, jak uvádí hlavička souboru; ostatní text dialogu se nekontroluje. Vazba: případ ověřuje dialog odvolání souhlasu a odeslané požadavky; nejde o výpočet.

<a id="symbol-60f73bc9e6d9e2dd"></a>
#### 7.2 Zrušit vrátí přepínač zpět bez chybové hlášky a nic dalšího neodešle

**ID:** `SYMBOL-60f73bc9e6d9e2dd` · **Volání `testWidgets`:** ř. 180 · **Callback:** `180–199` · **Původní název:** `⭐ Zrušit = přepínač zpět a ⛔ ŽÁDNÁ chybová hláška`

**Příprava:** [`main.otevriObrazovku`](#symbol-14ce6bcbf575f315), přepínač z [`main.prepinacIntegraci`](#symbol-e6bbec7024b94cf1), ťuknutí a pak ťuknutí na `TextButton` s textem `Zrušit`.

**Požadovaný assert contract:** Žádný `SnackBar` není, přepínač má hodnotu `true` a v záznamu volání adaptéru je právě 1 volání obsahující `/revoke`.

**Meze:** Jiné druhy chybových hlášek než `SnackBar` se nekontrolují. Vazba: případ ověřuje dialog odvolání souhlasu a odeslané požadavky; nejde o výpočet.

<a id="symbol-8e2b0b13b5a42a72"></a>
#### 7.3 Potvrzení odešle druhý požadavek a odvolání projde

**ID:** `SYMBOL-8e2b0b13b5a42a72` · **Volání `testWidgets`:** ř. 201 · **Callback:** `201–219` · **Původní název:** `✅ Potvrzení odešle příznak a odvolání projde`

**Příprava:** [`main.otevriObrazovku`](#symbol-14ce6bcbf575f315), přepínač z [`main.prepinacIntegraci`](#symbol-e6bbec7024b94cf1), ťuknutí a pak ťuknutí na `TextButton` s textem `Odvolat a zastavit sběr`.

**Požadovaný assert contract:** V záznamu volání jsou 2 volání obsahující `/revoke`, žádný `SnackBar` není a přepínač má hodnotu `false`.

**Meze:** Že druhý požadavek nese příznak `potvrzuji_vypnuti_sberu`, dokládá jen úspěšná odpověď adaptéru; tělo požadavku případ přímo nečte. Vazba: případ ověřuje dialog odvolání souhlasu a odeslané požadavky; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-ea1379bf1b017a29"></a>
#### `_Server`

**ID:** `SYMBOL-ea1379bf1b017a29` · **Umístění:** `58–103` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 58, deklarace na ř. 59: `HttpClientAdapter` na oko, který rozlišuje čtení stavů od odvolání; seznam `volani` zaznamenává metodu a cestu. Podle výskytu jména ve zdroji ho žádný z 3 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-f2bd462e20ca3dc1), [`main.@setUp:1`](#symbol-9a387352d396ccd5).

<a id="symbol-4cc203945a1eb8e7"></a>
#### `_Server.fetch`

**ID:** `SYMBOL-4cc203945a1eb8e7` · **Umístění:** `62–99` · **Role:** člen třídy · **Vlastník:** [`_Server`](#symbol-ea1379bf1b017a29)

Zapíše metodu a cestu. Cesta bez `/revoke` dostane 200 se stavy souhlasů (`third_party_integrations` a `care_analytics` udělené). U `/revoke` vrátí 200 se stavem `revoked`, je-li tělo mapa s `potvrzuji_vypnuti_sberu` rovným `true`; jinak 409 s tělem `_odmitnuti409`: kód `revoke_stops_data_collection`, aktivní integrace Dexcom, seznam zastavovaného a zpráva o zastavení sběru.

<a id="symbol-4f85a7ebd0668c20"></a>
#### `_Server.close`

**ID:** `SYMBOL-4f85a7ebd0668c20` · **Umístění:** `101–102` · **Role:** člen třídy · **Vlastník:** [`_Server`](#symbol-ea1379bf1b017a29)

Prázdné zavření adaptéru.

<a id="symbol-f2bd462e20ca3dc1"></a>
#### `main`

**ID:** `SYMBOL-f2bd462e20ca3dc1` · **Umístění:** `105–220` · **Role:** registrační kořen

Registrační kořen. Proměnnou `server` deklaruje `main`. Lokální `void main()` registruje `setUp`, `tearDown` a 3 případy na nejvyšší úrovni a definuje lokální funkce [`main.otevriObrazovku`](#symbol-14ce6bcbf575f315), [`main.prepinacIntegraci`](#symbol-e6bbec7024b94cf1); volajícím je testovací framework.

<a id="symbol-9a387352d396ccd5"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-9a387352d396ccd5` · **Volání:** ř. 108 · **Umístění:** `108–134` · **Role:** registrační kořen

Prázdné předvolby; nový [`_Server`](#symbol-ea1379bf1b017a29) jako adaptér `Dio` se základní adresou `https://example.invalid` a typem `application/json`; přidá produkční [`ErrorTelemetryInterceptor`](../mobile/http-telemetrie.md#symbol-e4d18f42580d4510); vynuluje `GetIt` a zaregistruje [`ConsentsRepository`](../mobile/souhlasy-data.md#symbol-df1db247180b8dc2) s [`ConsentsApiClient`](../mobile/souhlasy-data.md#symbol-49e9cba4220e7042) nad tímto `Dio` a s prázdným zrcadlem souhlasu s pády (closure níže). Komentář ř. 125–130 uvádí, že skutečné zrcadlo by v testu viselo na trezoru.

<a id="symbol-08b220b0bafd40d5"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-08b220b0bafd40d5` · **Volání:** ř. 136 · **Umístění:** `136–138` · **Role:** registrační kořen

Vynuluje `GetIt`.

<a id="symbol-14ce6bcbf575f315"></a>
#### `main.otevriObrazovku`

**ID:** `SYMBOL-14ce6bcbf575f315` · **Umístění:** `140–143` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-f2bd462e20ca3dc1)

Lokální funkce `main`: vykreslí `MaterialApp` s [`ConsentsPage`](../mobile/souhlasy-obrazovky.md#symbol-27500d324bdff477) a počká na `pumpAndSettle`. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

<a id="symbol-e6bbec7024b94cf1"></a>
#### `main.prepinacIntegraci`

**ID:** `SYMBOL-e6bbec7024b94cf1` · **Umístění:** `149–154` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-f2bd462e20ca3dc1)

Lokální funkce `main` (doc komentář na ř. 145–148 nad ní): posouvá seznam po 250, dokud není vidět text `Propojení s dalšími službami`, počká na `pumpAndSettle` a vrátí hledání `SwitchListTile` nad tímto textem. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

## Modul 8: `dopad_souhlasu_test.dart`

**Zdroj:** `mobile/test/presentation/consents/dopad_souhlasu_test.dart`

Skupiny 1–3 čtou texty dopadu souhlasu z [`dopadPro`](../mobile/souhlasy-odvolani.md#symbol-7b6674a7bcd451c5) a mapy `kDopadySouhlasu` pro účely z konstanty `_ucelyNaSeveru` (opsané podle komentáře ze serverového `backend/models/consent_purpose.py`); skupina 4 volá [`describeApiError`](../mobile/odhlaseni-a-chybove-hlasky.md#symbol-5ec7f15d4f404b1e) a [`consentRequiredPurpose`](../mobile/odhlaseni-a-chybove-hlasky.md#symbol-ea3658a17eed7efe) s chybou 403 z [`_chyba403`](#symbol-2a620735c8802448). Hlavička souboru (ř. 1–22) popisuje nález z 19. 9. 2026: aplikace nerozlišovala „nedat“ a „odvolat“, většina přepínačů se vypínala bez dialogu a chybějící souhlas (403 `consent_required`) se hlásil jako vypršené přihlášení; jde o historii a zdůvodnění, ne o výsledek této reference.

### Dohledatelné test cases

<a id="symbol-b61d6eb74e5c6677"></a>
#### 8.1 Žádný účel ze serveru nemá chybějící popis dopadu

**ID:** `SYMBOL-b61d6eb74e5c6677` · **Volání `test`:** ř. 60 · **Callback:** `60–70` · **Skupina:** [`main.@group:1`](#symbol-5925f8a53cdbfc24) · **Původní název:** `žádný účel ze serveru nechybí`

**Příprava:** Účely z konstanty `_ucelyNaSeveru`: `care_analytics`, `model_training`, `labs_docs_processing`, `third_party_integrations`, `crash_reports` a `analytics_diagnostics`.

**Požadovaný assert contract:** Pro žádný z nich nevrátí [`dopadPro`](../mobile/souhlasy-odvolani.md#symbol-7b6674a7bcd451c5) `null`.

**Meze:** Seznam účelů je opsaný v testu; serverový soubor se nečte, shodu se serverem test nedokládá. Vazba: případ ověřuje texty dopadu souhlasu; nejde o výpočet.

<a id="symbol-e2cacde88d921942"></a>
#### 8.2 Aplikace nepopisuje účel, který server nezná

**ID:** `SYMBOL-e2cacde88d921942` · **Volání `test`:** ř. 72 · **Callback:** `72–79` · **Skupina:** [`main.@group:1`](#symbol-5925f8a53cdbfc24) · **Původní název:** `⛔ appka nepopisuje účel, který server nezná`

**Příprava:** Klíče mapy `kDopadySouhlasu`.

**Požadovaný assert contract:** Žádný klíč neleží mimo `_ucelyNaSeveru`.

**Meze:** Porovnává se s opsaným seznamem, ne se serverem. Vazba: případ ověřuje texty dopadu souhlasu; nejde o výpočet.

<a id="symbol-400aa61b0ccf5e34"></a>
#### 8.3 Žádný text dopadu není prázdný ani odbytý

**ID:** `SYMBOL-400aa61b0ccf5e34` · **Volání `test`:** ř. 81 · **Callback:** `81–88` · **Skupina:** [`main.@group:1`](#symbol-5925f8a53cdbfc24) · **Původní název:** `⛔ žádný text není prázdný ani odbytý`

**Příprava:** Pro účely z `_ucelyNaSeveru` výsledek [`dopadPro`](../mobile/souhlasy-odvolani.md#symbol-7b6674a7bcd451c5).

**Požadovaný assert contract:** `bezSouhlasu` i `priOdvolani` mají po oříznutí víc než 60 znaků a `nadpisOdvolani` není po oříznutí prázdný.

**Meze:** Kvalita textu se měří jen délkou. Vazba: případ ověřuje texty dopadu souhlasu; nejde o výpočet.

<a id="symbol-d4caaf7972bce2d2"></a>
#### 8.4 Texty pro „nedat“ a „odvolat“ nejsou kopie téhož

**ID:** `SYMBOL-d4caaf7972bce2d2` · **Volání `test`:** ř. 96 · **Callback:** `96–106` · **Skupina:** [`main.@group:2`](#symbol-cbe3b6f725b8e73c) · **Původní název:** `⛔ nejsou to dvě kopie téhož textu`

**Příprava:** Pro účely z `_ucelyNaSeveru` výsledek [`dopadPro`](../mobile/souhlasy-odvolani.md#symbol-7b6674a7bcd451c5).

**Požadovaný assert contract:** `bezSouhlasu` se nerovná `priOdvolani`.

**Meze:** Stačí rozdíl v jediném znaku. Vazba: případ ověřuje texty dopadu souhlasu; nejde o výpočet.

<a id="symbol-da6cb05559823887"></a>
#### 8.5 Text pro nezapnutý souhlas nemluví o odvolání

**ID:** `SYMBOL-da6cb05559823887` · **Volání `test`:** ř. 108 · **Callback:** `108–122` · **Skupina:** [`main.@group:2`](#symbol-cbe3b6f725b8e73c) · **Původní název:** `⛔ text pro „nemám zapnuto" nemluví o odvolání`

**Příprava:** Pro účely z `_ucelyNaSeveru` text `bezSouhlasu` malými písmeny.

**Požadovaný assert contract:** Text neobsahuje `odvolán`, `odvolat`, `zrušíte` ani `přijdete o`.

**Meze:** Hledají se jen tyto podřetězce. Vazba: případ ověřuje texty dopadu souhlasu; nejde o výpočet.

<a id="symbol-d0502774b6b2ecc8"></a>
#### 8.6 Text pro odvolání mluví o odvolání

**ID:** `SYMBOL-d0502774b6b2ecc8` · **Volání `test`:** ř. 124 · **Callback:** `124–133` · **Skupina:** [`main.@group:2`](#symbol-cbe3b6f725b8e73c) · **Původní název:** `⭐ text pro odvolání mluví o změně, ⛔ ne o stavu`

**Příprava:** Pro účely z `_ucelyNaSeveru` text `priOdvolani` malými písmeny.

**Požadovaný assert contract:** Text obsahuje `odvolán`.

**Meze:** Že text mluví o změně, ne o stavu, se dovozuje jen z tohoto podřetězce. Vazba: případ ověřuje texty dopadu souhlasu; nejde o výpočet.

<a id="symbol-fda93bd7cf981f8d"></a>
#### 8.7 U senzorů a integrací se neprosí ani nedoporučuje

**ID:** `SYMBOL-fda93bd7cf981f8d` · **Volání `test`:** ř. 141 · **Callback:** `141–151` · **Skupina:** [`main.@group:3`](#symbol-d861e7a3d15cafe0) · **Původní název:** `🔴 u senzorů se ⛔ NEPROSÍ`

**Příprava:** [`dopadPro`](../mobile/souhlasy-odvolani.md#symbol-7b6674a7bcd451c5) pro `third_party_integrations` (konstanta `_ucelSenzory`).

**Požadovaný assert contract:** `prosba` je `null` a `doporucujeme` je `false`.

**Meze:** Odkaz na GDPR čl. 7 v komentáři je zdůvodnění autora testu, ne právní posouzení této reference. Vazba: případ ověřuje texty dopadu souhlasu; nejde o výpočet.

<a id="symbol-8b9e08ca99f7a39d"></a>
#### 8.8 U tréninku modelů se netvrdí ztráta funkce a prosba zůstává

**ID:** `SYMBOL-8b9e08ca99f7a39d` · **Volání `test`:** ř. 153 · **Callback:** `153–168` · **Skupina:** [`main.@group:3`](#symbol-d861e7a3d15cafe0) · **Původní název:** `🔴 u tréninku modelů se ⛔ netvrdí ztráta funkce`

**Příprava:** [`dopadPro`](../mobile/souhlasy-odvolani.md#symbol-7b6674a7bcd451c5) pro `model_training`; spojený text `bezSouhlasu` a `priOdvolani` malými písmeny.

**Požadovaný assert contract:** Spojený text obsahuje `neztrácíte` nebo `nic nechybí` a `prosba` není `null`.

**Meze:** Serverový právní text citovaný v komentáři se nečte. Vazba: případ ověřuje texty dopadu souhlasu; nejde o výpočet.

<a id="symbol-cf60be29dc3c0708"></a>
#### 8.9 Nikde se nestraší ani nepodmiňuje používání aplikace souhlasem

**ID:** `SYMBOL-cf60be29dc3c0708` · **Volání `test`:** ř. 170 · **Callback:** `170–184` · **Skupina:** [`main.@group:3`](#symbol-d861e7a3d15cafe0) · **Původní název:** `⛔ nikde se nestraší a nepodmiňuje`

**Příprava:** Pro účely z `_ucelyNaSeveru` spojený text `bezSouhlasu`, `priOdvolani` a `prosba` (nebo prázdný řetězec) malými písmeny.

**Požadovaný assert contract:** Text neobsahuje `musíte souhlasit`, `jinak nemůžete aplikaci` ani `bez souhlasu aplikaci nepoužijete`.

**Meze:** Hledají se jen tyto podřetězce; jiné formulace nátlaku se nezkoušejí. Vazba: případ ověřuje texty dopadu souhlasu; nejde o výpočet.

<a id="symbol-74dd63f9c809ce58"></a>
#### 8.10 Chyba 403 `consent_required` neřekne „přihlaste se znovu“

**ID:** `SYMBOL-74dd63f9c809ce58` · **Volání `test`:** ř. 192 · **Callback:** `192–204` · **Skupina:** [`main.@group:4`](#symbol-50e0f8cc8d895324) · **Původní název:** `⛔ NEŘEKNE „přihlaste se znovu"`

**Příprava:** Chyba z [`_chyba403`](#symbol-2a620735c8802448) s tělem `detail` `consent_required:care_analytics` a [`describeApiError`](../mobile/odhlaseni-a-chybove-hlasky.md#symbol-5ec7f15d4f404b1e) s náhradní hláškou `Nepovedlo se.`

**Požadovaný assert contract:** Hláška malými písmeny neobsahuje `přihlas`.

**Meze:** Jen tělo s `detail` jako řetězcem. Vazba: případ ověřuje text chybové hlášky a rozpoznání účelu; nejde o výpočet.

<a id="symbol-08dbc8858c8fd6f1"></a>
#### 8.11 Chyba 403 `consent_required` řekne důvod, účel a cestu do Nastavení

**ID:** `SYMBOL-08dbc8858c8fd6f1` · **Volání `test`:** ř. 206 · **Callback:** `206–215` · **Skupina:** [`main.@group:4`](#symbol-50e0f8cc8d895324) · **Původní název:** `⭐ řekne PROČ, CO to odemkne a KAM jít`

**Příprava:** Chyba z [`_chyba403`](#symbol-2a620735c8802448) s tělem `detail` `consent_required:care_analytics` a [`describeApiError`](../mobile/odhlaseni-a-chybove-hlasky.md#symbol-5ec7f15d4f404b1e) s náhradní hláškou `Nepovedlo se.`

**Požadovaný assert contract:** Hláška malými písmeny obsahuje `souhlas`, hláška obsahuje `Analýza dat pro vaši péči` a `Nastavení`.

**Meze:** Konkrétní znění hlášky se dál nekontroluje. Vazba: případ ověřuje text chybové hlášky a rozpoznání účelu; nejde o výpočet.

<a id="symbol-6f32b778ddc0219b"></a>
#### 8.12 Účel `consent_required` se pozná v tvarech těla, které případ zkouší

**ID:** `SYMBOL-6f32b778ddc0219b` · **Volání `test`:** ř. 217 · **Callback:** `217–229` · **Skupina:** [`main.@group:4`](#symbol-50e0f8cc8d895324) · **Původní název:** `pozná účel v obou tvarech těla, které backend posílá`

**Příprava:** Chyby 403 z [`_chyba403`](#symbol-2a620735c8802448) s tělem: `detail` jako řetězec, `message` jako řetězec, `detail` jako mapa s `code` a holý řetězec, vždy s `consent_required:model_training`.

**Požadovaný assert contract:** [`consentRequiredPurpose`](../mobile/odhlaseni-a-chybove-hlasky.md#symbol-ea3658a17eed7efe) vrátí pro každé tělo `model_training`.

**Meze:** Název (`v obou tvarech těla`) mluví o tvarech od backendu; případ zkouší i mapu `detail` s `code` a holý řetězec. Backend se nečte. Vazba: případ ověřuje text chybové hlášky a rozpoznání účelu; nejde o výpočet.

<a id="symbol-7a1e8f4cbaf675f2"></a>
#### 8.13 Obyčejná chyba 403 dál radí přihlásit se znovu

**ID:** `SYMBOL-7a1e8f4cbaf675f2` · **Volání `test`:** ř. 231 · **Callback:** `231–244` · **Skupina:** [`main.@group:4`](#symbol-50e0f8cc8d895324) · **Původní název:** `⛔ obyčejné 403 zůstane „přihlaste se znovu"`

**Příprava:** Chyba z [`_chyba403`](#symbol-2a620735c8802448) s prázdnou mapou jako tělem a [`describeApiError`](../mobile/odhlaseni-a-chybove-hlasky.md#symbol-5ec7f15d4f404b1e).

**Požadovaný assert contract:** Hláška malými písmeny obsahuje `přihlas`.

**Meze:** Komentář uvádí, že tělo s čitelnou hláškou by `serverMessageFrom` vrátil doslova; to se zde netestuje. Vazba: případ ověřuje text chybové hlášky a rozpoznání účelu; nejde o výpočet.

<a id="symbol-11c8dc8dfc1bb735"></a>
#### 8.14 U neznámého účelu se nevymýšlí název, ale cesta do Nastavení zůstane

**ID:** `SYMBOL-11c8dc8dfc1bb735` · **Volání `test`:** ř. 246 · **Callback:** `246–253` · **Skupina:** [`main.@group:4`](#symbol-50e0f8cc8d895324) · **Původní název:** `⛔ neznámý účel: ⛔ nevymýšlí název, ⭐ ale cestu řekne`

**Příprava:** Chyba z [`_chyba403`](#symbol-2a620735c8802448) s tělem `detail` `consent_required:ucel_z_budoucna` a [`describeApiError`](../mobile/odhlaseni-a-chybove-hlasky.md#symbol-5ec7f15d4f404b1e).

**Požadovaný assert contract:** Hláška neobsahuje `ucel_z_budoucna` a obsahuje `Nastavení`.

**Meze:** Že se nevymýšlí název, dokládá jen nepřítomnost kódu účelu. Vazba: případ ověřuje text chybové hlášky a rozpoznání účelu; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-2a620735c8802448"></a>
#### `_chyba403`

**ID:** `SYMBOL-2a620735c8802448` · **Umístění:** `44–52` · **Role:** pomocná definice

Sestaví `DioException` typu `badResponse` s cestou `/api/v1/glucose/readings/` a odpovědí 403 se zadaným tělem. Podle výskytu jména ve zdroji ho používá 5 z 14 případů modulu (č. 8.10, 8.11, 8.12, 8.13, 8.14).

<a id="symbol-54efe8d5f176a725"></a>
#### `main`

**ID:** `SYMBOL-54efe8d5f176a725` · **Umístění:** `54–255` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 4 skupiny; volajícím je testovací framework.

<a id="symbol-5925f8a53cdbfc24"></a>
#### `main.@group:1`

**ID:** `SYMBOL-5925f8a53cdbfc24` · **Volání:** ř. 59 · **Umístění:** `59–89` · **Role:** registrační kořen

Skupina `dopad je popsaný u každého účelu` registruje 3 případy (č. 8.1, 8.2, 8.3).

<a id="symbol-cbe3b6f725b8e73c"></a>
#### `main.@group:2`

**ID:** `SYMBOL-cbe3b6f725b8e73c` · **Volání:** ř. 95 · **Umístění:** `95–134` · **Role:** registrační kořen

Skupina `nedat ≠ odvolat` registruje 3 případy (č. 8.4, 8.5, 8.6).

<a id="symbol-d861e7a3d15cafe0"></a>
#### `main.@group:3`

**ID:** `SYMBOL-d861e7a3d15cafe0` · **Volání:** ř. 140 · **Umístění:** `140–185` · **Role:** registrační kořen

Skupina `svobodný souhlas` registruje 3 případy (č. 8.7, 8.8, 8.9).

<a id="symbol-50e0f8cc8d895324"></a>
#### `main.@group:4`

**ID:** `SYMBOL-50e0f8cc8d895324` · **Volání:** ř. 191 · **Umístění:** `191–254` · **Role:** registrační kořen

Skupina `403 consent_required` registruje 5 případů (č. 8.10, 8.11, 8.12, 8.13, 8.14).

## Modul 9: `hlaska_ze_serveru_2026_09_22_test.dart`

**Zdroj:** `mobile/test/presentation/consents/hlaska_ze_serveru_2026_09_22_test.dart`

Skupina 1 vykreslí obrazovku [`ConsentsPage`](../mobile/souhlasy-obrazovky.md#symbol-27500d324bdff477) nad `Dio` s produkčním [`ErrorTelemetryInterceptor`](../mobile/http-telemetrie.md#symbol-e4d18f42580d4510) a adaptérem na oko [`_Server`](#symbol-35b44b4b730a5500), který udělení souhlasu odmítne 409 `consent_text_missing`; skupina 2 vykreslí [`ReconsentPage`](../mobile/souhlasy-obrazovky.md#symbol-cec5f6942371c05b) s atrapou repozitáře [`_MockRepo`](#symbol-a99b532a8f3d7338), jejíž `grant` vyhazuje různé chyby. Hlavička souboru (ř. 1–33) uvádí rozhodnutí majitele z 18. 9. 2026 (bod 10), že aplikace zobrazí větu ze serveru, a výslovně, že `AuthInterceptor` v testu chybí. Odkazy na řádky serverových souborů v komentářích jsou tvrzení autora testu; serverové soubory se nečetly.

### Dohledatelné test cases

<a id="symbol-fecf2131e78e48a9"></a>
#### 9.1 Odmítnutí 409 `consent_text_missing` ukáže větu serveru místo obecné hlášky

**ID:** `SYMBOL-fecf2131e78e48a9` · **Volání `testWidgets`:** ř. 146 · **Callback:** `147–177` · **Skupina:** [`main.@group:1`](#symbol-0e0b0e63c33fcaf5) · **Původní název:** `` 409 `consent_text_missing` → VĚTA SERVERU v hlášce ``

**Příprava:** `MaterialApp` s [`ConsentsPage`](../mobile/souhlasy-obrazovky.md#symbol-27500d324bdff477) a `pumpAndSettle`; ťuknutí na `SwitchListTile` nad textem `Analýza dat pro vaši péči` (vypnutý účel, tedy udělení) a `pumpAndSettle`.

**Požadovaný assert contract:** Text `Analýza dat pro vaši péči` je jednou; po ťuknutí je jednou text obsahující `zatím není znění souhlasu` a není text obsahující `Změnu se nepodařilo uložit` ani `consent_text_missing`.

**Meze:** Bez `AuthInterceptor`, jak uvádí hlavička souboru; odpověď je atrapa adaptéru. Vazba: případ ověřuje text hlášky a stav přepínače po odmítnutí; nejde o výpočet.

<a id="symbol-7ec2b21aff840657"></a>
#### 9.2 Po odmítnutí se přepínač vrátí do vypnuté polohy

**ID:** `SYMBOL-7ec2b21aff840657` · **Volání `testWidgets`:** ř. 179 · **Callback:** `180–195` · **Skupina:** [`main.@group:1`](#symbol-0e0b0e63c33fcaf5) · **Původní název:** `⭐ Přepínač se po odmítnutí vrátí ZPĚT (⛔ netváří se uloženě)`

**Příprava:** `MaterialApp` s [`ConsentsPage`](../mobile/souhlasy-obrazovky.md#symbol-27500d324bdff477), ťuknutí na přepínač u `Analýza dat pro vaši péči` a `pumpAndSettle`.

**Požadovaný assert contract:** Přepínač má hodnotu `false`.

**Meze:** Hláška se v tomto případu nekontroluje. Vazba: případ ověřuje text hlášky a stav přepínače po odmítnutí; nejde o výpočet.

<a id="symbol-4545e789debab6de"></a>
#### 9.3 Rozešlý otisk znění `text_hash_mismatch` nevypadá jako výpadek sítě

**ID:** `SYMBOL-4545e789debab6de` · **Volání `testWidgets`:** ř. 235 · **Callback:** `236–262` · **Skupina:** [`main.@group:2`](#symbol-e683f7ddaeccc896) · **Původní název:** `` 🪤 `text_hash_mismatch` ⛔ NESMÍ vypadat jako výpadek sítě ``

**Příprava:** Stub `grant` vyhodí chybu z [`_konflikt409`](#symbol-2926302748125646) s tělem `detail` `consent_version_invalid:text_hash_mismatch:care_analytics` (closure níže); [`main.@group:2.otevri`](#symbol-eae7920e46fdbc12), ťuknutí na `Souhlasím s novým zněním` a `pumpAndSettle`.

**Požadovaný assert contract:** Text obsahující `Zkontrolujte připojení` není, text obsahující `znění` je aspoň jednou a text obsahující `text_hash_mismatch` ani `consent_version_invalid` není.

**Meze:** Podřetězec `znění` obsahuje i text tlačítka a znění ve výzvě, takže tato aserce sama nedokládá hlášku; konkrétní věta hlášky se nekontroluje. Vazba: případ ověřuje text hlášky a stav přepínače po odmítnutí; nejde o výpočet.

<a id="symbol-e7b131334fd67613"></a>
#### 9.4 Bez připojení hláška řekne, že chybí připojení

**ID:** `SYMBOL-e7b131334fd67613` · **Volání `testWidgets`:** ř. 264 · **Callback:** `264–286` · **Skupina:** [`main.@group:2`](#symbol-e683f7ddaeccc896) · **Původní název:** `⭐ Offline dál řekne, že platí DOSAVADNÍ nastavení`

**Příprava:** Stub `grant` vyhodí `DioException` typu `connectionError` (closure níže); [`main.@group:2.otevri`](#symbol-eae7920e46fdbc12), ťuknutí na `Souhlasím s novým zněním` a `pumpAndSettle`.

**Požadovaný assert contract:** Text obsahující `Nejste připojeni` je jednou.

**Meze:** Původní název a komentář na ř. 265–267 uvádějí, že případ měří větu o dosavadním nastavení; aserce na ř. 285 hledá jen `Nejste připojeni` a komentář na ř. 282–284 sám uvádí, že pro výpadek sítě je vlastní věta. Platí kód (FIND-D3-1972). Vazba: případ ověřuje text hlášky a stav přepínače po odmítnutí; nejde o výpočet.

<a id="symbol-05cd3c255cd58371"></a>
#### 9.5 Obecná chyba ukáže náhradní hlášku, která netvrdí uložení

**ID:** `SYMBOL-05cd3c255cd58371` · **Volání `testWidgets`:** ř. 288 · **Callback:** `289–305` · **Skupina:** [`main.@group:2`](#symbol-e683f7ddaeccc896) · **Původní název:** `⭐ Obecná chyba → fallback, který ⛔ NETVRDÍ, že se uložilo`

**Příprava:** Stub `grant` vyhodí obecnou `Exception` (closure níže); [`main.@group:2.otevri`](#symbol-eae7920e46fdbc12), ťuknutí na `Souhlasím s novým zněním` a `pumpAndSettle`.

**Požadovaný assert contract:** Text obsahující `platí vaše dosavadní nastavení` je jednou.

**Meze:** Že hláška netvrdí uložení, dokládá jen přítomnost této věty; jiná část hlášky se nekontroluje. Vazba: případ ověřuje text hlášky a stav přepínače po odmítnutí; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-35b44b4b730a5500"></a>
#### `_Server`

**ID:** `SYMBOL-35b44b4b730a5500` · **Umístění:** `70–92` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 70, deklarace na ř. 71: `HttpClientAdapter` na oko se záznamem volání `volani`. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:1`](#symbol-0e0b0e63c33fcaf5), [`main.@group:1.@setUp:1`](#symbol-7cc02c5d1e887c3e).

<a id="symbol-3180f13d83742766"></a>
#### `_Server.fetch`

**ID:** `SYMBOL-3180f13d83742766` · **Umístění:** `74–88` · **Role:** člen třídy · **Vlastník:** [`_Server`](#symbol-35b44b4b730a5500)

Zapíše metodu a cestu; `GET` dostane 200 se stavem `care_analytics` `revoked` a `text_available: false`, jiná metoda 409 s tělem `_odmitnutiBezTextu` (kód `consent_text_missing` a zpráva, že pro účel zatím není znění souhlasu).

<a id="symbol-d36dd1e9be4ea3f7"></a>
#### `_Server.close`

**ID:** `SYMBOL-d36dd1e9be4ea3f7` · **Umístění:** `90–91` · **Role:** člen třídy · **Vlastník:** [`_Server`](#symbol-35b44b4b730a5500)

Prázdné zavření adaptéru.

<a id="symbol-a99b532a8f3d7338"></a>
#### `_MockRepo`

**ID:** `SYMBOL-a99b532a8f3d7338` · **Umístění:** `94` · **Role:** atrapa nebo třída na oko

Atrapa [`ConsentsRepository`](../mobile/souhlasy-data.md#symbol-df1db247180b8dc2) přes `Mock` z balíčku mocktail. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:2`](#symbol-e683f7ddaeccc896), [`main.@group:2.@setUp:1`](#symbol-dc4dd65d149799fe).

<a id="symbol-2926302748125646"></a>
#### `_konflikt409`

**ID:** `SYMBOL-2926302748125646` · **Umístění:** `96–107` · **Role:** pomocná definice

Sestaví `DioException` typu `badResponse` s cestou `/api/v1/consents` a odpovědí 409 se zadaným tělem. Podle výskytu jména ve zdroji ho používá 1 z 5 případů modulu (č. 9.3).

<a id="symbol-a9e4ab5ec5b64ef1"></a>
#### `main`

**ID:** `SYMBOL-a9e4ab5ec5b64ef1` · **Umístění:** `109–307` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-0e0b0e63c33fcaf5"></a>
#### `main.@group:1`

**ID:** `SYMBOL-0e0b0e63c33fcaf5` · **Volání:** ř. 112 · **Umístění:** `112–196` · **Role:** registrační kořen

Skupina `Obrazovka souhlasů (bod 10)` registruje `setUp`, `tearDown` a 2 případy (č. 9.1, 9.2). Proměnnou `server` deklaruje skupina.

<a id="symbol-7cc02c5d1e887c3e"></a>
#### `main.@group:1.@setUp:1`

**ID:** `SYMBOL-7cc02c5d1e887c3e` · **Volání:** ř. 115 · **Umístění:** `115–140` · **Role:** registrační kořen

Prázdné předvolby; nový [`_Server`](#symbol-35b44b4b730a5500) jako adaptér `Dio` se základní adresou `https://example.invalid` a typem `application/json`; produkční [`ErrorTelemetryInterceptor`](../mobile/http-telemetrie.md#symbol-e4d18f42580d4510); vynulovaný `GetIt` s [`ConsentsRepository`](../mobile/souhlasy-data.md#symbol-df1db247180b8dc2) nad [`ConsentsApiClient`](../mobile/souhlasy-data.md#symbol-49e9cba4220e7042) a s prázdným zrcadlem souhlasu s pády (closure níže).

<a id="symbol-78283b8b945ef118"></a>
#### `main.@group:1.@tearDown:1`

**ID:** `SYMBOL-78283b8b945ef118` · **Volání:** ř. 142 · **Umístění:** `142–144` · **Role:** registrační kořen

Vynuluje `GetIt`.

<a id="symbol-e683f7ddaeccc896"></a>
#### `main.@group:2`

**ID:** `SYMBOL-e683f7ddaeccc896` · **Volání:** ř. 198 · **Umístění:** `198–306` · **Role:** registrační kořen

Skupina `Re-consent (bod 10)` registruje `setUp` a 3 případy (č. 9.3, 9.4, 9.5) a definuje lokální funkce [`main.@group:2.prompt`](#symbol-2ff5dfe4ab8336ea), [`main.@group:2.otevri`](#symbol-eae7920e46fdbc12). Proměnnou `repo` deklaruje skupina.

<a id="symbol-dc4dd65d149799fe"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-dc4dd65d149799fe` · **Volání:** ř. 201 · **Umístění:** `201–205` · **Role:** registrační kořen

Prázdné předvolby, nová [`_MockRepo`](#symbol-a99b532a8f3d7338) a stub `revoke` s libovolným účelem, který skončí bez chyby (closure níže).

<a id="symbol-2ff5dfe4ab8336ea"></a>
#### `main.@group:2.prompt`

**ID:** `SYMBOL-2ff5dfe4ab8336ea` · **Umístění:** `207–222` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-e683f7ddaeccc896)

Lokální funkce skupiny: konstantní [`ReconsentPrompt`](../mobile/souhlasy-obnoveni.md#symbol-2d7c228d8f438800) verze 5 v češtině s položkou `care_analytics` (nadpis `Analýza dat pro vaši péči`, nové znění, otisk `hash-stary`, udělená verze 4). Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nepoužívá přímo; používá ho helper [`main.@group:2.otevri`](#symbol-eae7920e46fdbc12).

<a id="symbol-eae7920e46fdbc12"></a>
#### `main.@group:2.otevri`

**ID:** `SYMBOL-eae7920e46fdbc12` · **Umístění:** `224–233` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-e683f7ddaeccc896)

Lokální funkce skupiny: vykreslí `MaterialApp` s [`ReconsentPage`](../mobile/souhlasy-obrazovky.md#symbol-cec5f6942371c05b) nad výzvou z [`main.@group:2.prompt`](#symbol-2ff5dfe4ab8336ea), atrapou repozitáře a [`ReconsentService`](../mobile/souhlasy-obnoveni.md#symbol-c048a21b6b582d0f) nad ní; pak `pumpAndSettle`. Podle výskytu jména ve zdroji ho používají 3 z 5 případů modulu (č. 9.3, 9.4, 9.5).

## Modul 10: `lhuta_a_pasek_test.dart`

**Zdroj:** `mobile/test/presentation/consents/lhuta_a_pasek_test.dart`

Skupina 1 vykreslí [`ReconsentPage`](../mobile/souhlasy-obrazovky.md#symbol-cec5f6942371c05b) přes [`_vykresli`](#symbol-300fd492a7af45be) s výzvou z [`_prompt`](#symbol-19b31a1ec08e8db5) a s lhůtou [`LhutaObnoveni`](../mobile/souhlasy-data.md#symbol-0e012fde5b23a95e): bez lhůty, s konstantou `_zapnuta` (lhůta 10 dní, zastavitelné `model_training` a `crash_reports`, nikdy nezastavované `care_analytics` a `third_party_integrations`, zbývá 6 a 2 dny) nebo s jinou lhůtou. Skupina 2 vykreslí pásek [`PasekAppkaNebeziCela`](../mobile/souhlasy-pozastaveni.md#symbol-fd320325b25c3b49) se seznamem pozastavených účelů. Hlavička souboru (ř. 1–6) cituje 2 věty majitele z 19. 9. 2026: lhůtu říct předem a pozastavení říct i potom.

### Dohledatelné test cases

<a id="symbol-650bfbbdb22cbe3e"></a>
#### 10.1 Bez zapnuté lhůty karta s lhůtou v dialogu není

**ID:** `SYMBOL-650bfbbdb22cbe3e` · **Volání `testWidgets`:** ř. 52 · **Callback:** `52–58` · **Skupina:** [`main.@group:1`](#symbol-8a4227ef2dedb623) · **Původní název:** `🔴 vypnutá varianta C ⇒ karta ⛔ NENÍ`

**Příprava:** [`ReconsentPage`](../mobile/souhlasy-obrazovky.md#symbol-cec5f6942371c05b) s výzvou z [`_prompt`](#symbol-19b31a1ec08e8db5) s výchozí lhůtou, vykreslená přes [`_vykresli`](#symbol-300fd492a7af45be).

**Požadovaný assert contract:** Prvek s klíčem `reconsent_lhuta_karta` není a žádný text (včetně `RichText`) neobsahuje `pozastavíme`.

**Meze:** Že jde o „variantu C“, je jen v názvu; výchozí `LhutaObnoveni` se nečte. Vazba: případ ověřuje texty karty s lhůtou; nejde o výpočet dávky ani alarmů.

<a id="symbol-e346f98be890a24c"></a>
#### 10.2 Se zapnutou lhůtou karta je a říká nejkratší zbývající lhůtu

**ID:** `SYMBOL-e346f98be890a24c` · **Volání `testWidgets`:** ř. 60 · **Callback:** `61–66` · **Skupina:** [`main.@group:1`](#symbol-8a4227ef2dedb623) · **Původní název:** `⭐ zapnutá varianta ⇒ karta JE a říká kolik zbývá`

**Příprava:** [`ReconsentPage`](../mobile/souhlasy-obrazovky.md#symbol-cec5f6942371c05b) s výzvou z [`_prompt`](#symbol-19b31a1ec08e8db5) s lhůtou `_zapnuta`, vykreslená přes [`_vykresli`](#symbol-300fd492a7af45be).

**Požadovaný assert contract:** Karta s klíčem `reconsent_lhuta_karta` je jednou a text obsahující `Zbývají 2 dny` je jednou.

**Meze:** Že jde o nejkratší lhůtu, dokládá jen volba hodnot v `_zapnuta`; jiná data se nezkoušejí. Vazba: případ ověřuje texty karty s lhůtou; nejde o výpočet dávky ani alarmů.

<a id="symbol-d8b9f14a72e274eb"></a>
#### 10.3 Karta jmenuje, co se pozastaví

**ID:** `SYMBOL-d8b9f14a72e274eb` · **Volání `testWidgets`:** ř. 68 · **Callback:** `68–73` · **Skupina:** [`main.@group:1`](#symbol-8a4227ef2dedb623) · **Původní název:** `🔴 karta JMENUJE, co se pozastaví`

**Příprava:** Totéž vykreslení s `_zapnuta` přes [`_prompt`](#symbol-19b31a1ec08e8db5) a [`_vykresli`](#symbol-300fd492a7af45be).

**Požadovaný assert contract:** Text obsahující `Trénink modelu` je aspoň jednou a text obsahující `Hlášení chyb a pádů` je jednou.

**Meze:** `Trénink modelu` je i nadpis znění `_text` ve výzvě; aserce s `findsWidgets` nerozlišuje, zda text leží v kartě. Vazba: případ ověřuje texty karty s lhůtou; nejde o výpočet dávky ani alarmů.

<a id="symbol-68fbcdae86611978"></a>
#### 10.4 Karta říká, že alarmy se nezastavují

**ID:** `SYMBOL-68fbcdae86611978` · **Volání `testWidgets`:** ř. 75 · **Callback:** `75–80` · **Skupina:** [`main.@group:1`](#symbol-8a4227ef2dedb623) · **Původní název:** `🔴🔴 karta říká, že ALARMY BĚŽÍ DÁL`

**Příprava:** Totéž vykreslení s `_zapnuta` přes [`_prompt`](#symbol-19b31a1ec08e8db5) a [`_vykresli`](#symbol-300fd492a7af45be).

**Požadovaný assert contract:** Text obsahující `NIKDY nezastavují` je jednou.

**Meze:** Kontroluje se jen tento podřetězec; o alarmech samotných test nic nedokládá. Vazba: případ ověřuje texty karty s lhůtou; nejde o výpočet dávky ani alarmů.

<a id="symbol-024588f09ae4d9af"></a>
#### 10.5 Karta říká, že pozastavení jde vrátit

**ID:** `SYMBOL-024588f09ae4d9af` · **Volání `testWidgets`:** ř. 82 · **Callback:** `82–85` · **Skupina:** [`main.@group:1`](#symbol-8a4227ef2dedb623) · **Původní název:** `⭐ karta říká, že to jde vrátit`

**Příprava:** Totéž vykreslení s `_zapnuta` přes [`_prompt`](#symbol-19b31a1ec08e8db5) a [`_vykresli`](#symbol-300fd492a7af45be).

**Požadovaný assert contract:** Text obsahující `zpracování se zase obnoví` je jednou.

**Meze:** Kontroluje se jen tento podřetězec. Vazba: případ ověřuje texty karty s lhůtou; nejde o výpočet dávky ani alarmů.

<a id="symbol-10a2f32d698209f4"></a>
#### 10.6 Délka lhůty se bere ze serveru, ne natvrdo

**ID:** `SYMBOL-10a2f32d698209f4` · **Volání `testWidgets`:** ř. 87 · **Callback:** `87–97` · **Skupina:** [`main.@group:1`](#symbol-8a4227ef2dedb623) · **Původní název:** `⛔ lhůta se bere ze SERVERU, ⛔ ne natvrdo`

**Příprava:** Lhůta 30 dní se zastavitelným `model_training` a 21 zbývajícími dny; [`_prompt`](#symbol-19b31a1ec08e8db5) a [`_vykresli`](#symbol-300fd492a7af45be).

**Požadovaný assert contract:** Text obsahující `máte 30 dní` je jednou a text obsahující `máte 10 dní` není.

**Meze:** Server se nevolá; „ze serveru“ znamená z objektu [`LhutaObnoveni`](../mobile/souhlasy-data.md#symbol-0e012fde5b23a95e) předaného výzvě. Vazba: případ ověřuje texty karty s lhůtou; nejde o výpočet dávky ani alarmů.

<a id="symbol-908e9366f334a647"></a>
#### 10.7 Bez pozastaveného účelu se pásek vůbec nevykreslí

**ID:** `SYMBOL-908e9366f334a647` · **Volání `testWidgets`:** ř. 101 · **Callback:** `102–106` · **Skupina:** [`main.@group:2`](#symbol-66080333eb6b711f) · **Původní název:** `⛔ nic zastaveného ⇒ pásek se ⛔ VŮBEC nevykreslí`

**Příprava:** [`PasekAppkaNebeziCela`](../mobile/souhlasy-pozastaveni.md#symbol-fd320325b25c3b49) s prázdným seznamem přes [`_vykresli`](#symbol-300fd492a7af45be).

**Požadovaný assert contract:** Prvek s klíčem `pasek_appka_necela` není.

**Meze:** Jen prázdný seznam. Vazba: případ ověřuje vykreslení a texty pásku; nejde o výpočet.

<a id="symbol-2287941dc8e1d791"></a>
#### 10.8 Pásek řekne počet pozastavených věcí a že alarmy běží

**ID:** `SYMBOL-2287941dc8e1d791` · **Volání `testWidgets`:** ř. 108 · **Callback:** `108–120` · **Skupina:** [`main.@group:2`](#symbol-66080333eb6b711f) · **Původní název:** `⭐ pásek řekne KOLIK a že alarmy běží`

**Příprava:** [`PasekAppkaNebeziCela`](../mobile/souhlasy-pozastaveni.md#symbol-fd320325b25c3b49) se 2 pozastavenými účely (`model_training` a `crash_reports`, důvod `lhůta`) přes [`_vykresli`](#symbol-300fd492a7af45be).

**Požadovaný assert contract:** Prvek s klíčem `pasek_appka_necela` je jednou, text `Aplikace neběží celá` je jednou, text obsahující `2 věci` je jednou a text obsahující `Alarmy běží dál` je jednou.

**Meze:** Kontrolují se jen tyto texty. Vazba: případ ověřuje vykreslení a texty pásku; nejde o výpočet.

<a id="symbol-d112ce22024f0bc4"></a>
#### 10.9 U 1 pozastavené položky je jednotné číslo

**ID:** `SYMBOL-d112ce22024f0bc4` · **Volání `testWidgets`:** ř. 122 · **Callback:** `122–130` · **Skupina:** [`main.@group:2`](#symbol-66080333eb6b711f) · **Původní název:** `⭐ jednotné číslo u jedné položky`

**Příprava:** [`PasekAppkaNebeziCela`](../mobile/souhlasy-pozastaveni.md#symbol-fd320325b25c3b49) s 1 pozastaveným účelem `model_training` přes [`_vykresli`](#symbol-300fd492a7af45be).

**Požadovaný assert contract:** Text obsahující `1 věc,` je jednou.

**Meze:** Jiné tvary než pro 1 a 2 se nezkoušejí. Vazba: případ ověřuje vykreslení a texty pásku; nejde o výpočet.

<a id="symbol-909b13b95491a522"></a>
#### 10.10 Pásek je klepnutelný

**ID:** `SYMBOL-909b13b95491a522` · **Volání `testWidgets`:** ř. 132 · **Callback:** `132–142` · **Skupina:** [`main.@group:2`](#symbol-66080333eb6b711f) · **Původní název:** `⭐ pásek je klepnutelný (vede do Souhlasů)`

**Příprava:** [`PasekAppkaNebeziCela`](../mobile/souhlasy-pozastaveni.md#symbol-fd320325b25c3b49) s 1 pozastaveným účelem přes [`_vykresli`](#symbol-300fd492a7af45be).

**Požadovaný assert contract:** Ve stromu je právě 1 `InkWell`.

**Meze:** Kam proklik vede (Souhlasy), se nekontroluje; ťuknutí se neprovádí. Vazba: případ ověřuje vykreslení a texty pásku; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-19b31a1ec08e8db5"></a>
#### `_prompt`

**ID:** `SYMBOL-19b31a1ec08e8db5` · **Umístění:** `23–35` · **Role:** pomocná definice

Vrátí [`ReconsentPrompt`](../mobile/souhlasy-obnoveni.md#symbol-2d7c228d8f438800) verze 4 v češtině s položkou `model_training` (konstanta `_text`, udělená verze 3) a zadanou lhůtou (výchozí prázdná `LhutaObnoveni`). Podle výskytu jména ve zdroji ho používá 6 z 10 případů modulu (č. 10.1, 10.2, 10.3, 10.4, 10.5, 10.6).

<a id="symbol-300fd492a7af45be"></a>
#### `_vykresli`

**ID:** `SYMBOL-300fd492a7af45be` · **Umístění:** `45–48` · **Role:** pomocná definice

Vykreslí widget v `MaterialApp` a jednou zavolá `pump`. Podle výskytu jména ve zdroji ho používá všech 10 případů modulu.

<a id="symbol-a646f750fb46be9d"></a>
#### `main`

**ID:** `SYMBOL-a646f750fb46be9d` · **Umístění:** `50–144` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-8a4227ef2dedb623"></a>
#### `main.@group:1`

**ID:** `SYMBOL-8a4227ef2dedb623` · **Volání:** ř. 51 · **Umístění:** `51–98` · **Role:** registrační kořen

Skupina `⏱️ Karta s lhůtou v dialogu` registruje 6 případů (č. 10.1, 10.2, 10.3, 10.4, 10.5, 10.6).

<a id="symbol-66080333eb6b711f"></a>
#### `main.@group:2`

**ID:** `SYMBOL-66080333eb6b711f` · **Volání:** ř. 100 · **Umístění:** `100–143` · **Role:** registrační kořen

Skupina `🟠 Trvalý pásek „aplikace neběží celá"` registruje 4 případy (č. 10.7, 10.8, 10.9, 10.10).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ, helper nebo metoda, a není-li žádný, registrace. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-052a186b94e9f63a"></a>`SYMBOL-052a186b94e9f63a` · 123 | `_vyrez.@davka:1`, výběr dávky `davka` | [helper `_vyrez`](#symbol-1e54f89e403293d0) | Vrátí dávku `d` položky. |
| <a id="symbol-da784c7c1ee85d8b"></a>`SYMBOL-da784c7c1ee85d8b` · 124 | `_vyrez.@serverIdJidla:1`, výběr ID jídla `serverIdJidla` | [helper `_vyrez`](#symbol-1e54f89e403293d0) | Vrátí serverové ID jídla `jidlo` položky. |
| <a id="symbol-3689362bf51bbc87"></a>`SYMBOL-3689362bf51bbc87` · 131 | `_jmena.@map:1`, převod `map` | [helper `_jmena`](#symbol-4a7acf28d9518ced) | Převede řádek na jméno přes `toString()`. |
| <a id="symbol-7ec3c62d8e9bd0ae"></a>`SYMBOL-7ec3c62d8e9bd0ae` · 263 | `main.@group:3.@testWidgets:1.@radek:1`, akce `onTap` pro počet 1 | [případ 2.11 `main.@group:3.@testWidgets:1`](#symbol-8bb6367ea1b9679c) | Zvýší počítadlo ťuknutí případu. |
| <a id="symbol-abce09533fe9cb66"></a>`SYMBOL-abce09533fe9cb66` · 268 | `main.@group:3.@testWidgets:1.@radek:2`, akce `onTap` pro počet 3 | [případ 2.11 `main.@group:3.@testWidgets:1`](#symbol-8bb6367ea1b9679c) | Prázdná akce. |
| <a id="symbol-a2b10f681d82602f"></a>`SYMBOL-a2b10f681d82602f` · 270 | `main.@group:3.@testWidgets:1.@radek:3`, akce `onTap` pro počet 5 | [případ 2.11 `main.@group:3.@testWidgets:1`](#symbol-8bb6367ea1b9679c) | Prázdná akce. |
| <a id="symbol-fa427d6c9d4bc66a"></a>`SYMBOL-fa427d6c9d4bc66a` · 272 | `main.@group:3.@testWidgets:1.@radek:4`, akce `onTap` pro počet 0 | [případ 2.11 `main.@group:3.@testWidgets:1`](#symbol-8bb6367ea1b9679c) | Prázdná akce. |
| <a id="symbol-a739b31844f466d5"></a>`SYMBOL-a739b31844f466d5` · 275 | `main.@group:3.@testWidgets:1.@radek:5`, akce `onTap` pro počet 2 | [případ 2.11 `main.@group:3.@testWidgets:1`](#symbol-8bb6367ea1b9679c) | Prázdná akce. |
| <a id="symbol-3ad061f24354a1fb"></a>`SYMBOL-3ad061f24354a1fb` · 294 | `main.@group:4.@test:1.@addListener:1`, posluchač `addListener` | [případ 2.12 `main.@group:4.@test:1`](#symbol-b7f1d4206356fd2c) | Zvýší počítadlo upozornění `pingu`. |
| <a id="symbol-0a951d3ad63b5208"></a>`SYMBOL-0a951d3ad63b5208` · 363 | `main.@group:5.@setUp:1.@when:1`, předpis `when` (mocktail) | [registrace `main.@group:5.@setUp:1`](#symbol-0193f608f6f673dd) | Volání `api.dio`, které stub nahradí vrácením `Dio()`. |
| <a id="symbol-4486502960aa2108"></a>`SYMBOL-4486502960aa2108` · 82–93 | `main.@group:2.@setUp:1.@onRequest:1`, interceptor `onRequest` | [registrace `main.@group:2.@setUp:1`](#symbol-823e2d10253c1fcb) | Končí-li cesta `/statistics/nutrition/day`, přidá parametr `date` do `dotazyNaDen`; každý požadavek vyřeší odpovědí 200 s prázdným seznamem. |
| <a id="symbol-bfba3cb46fbd968f"></a>`SYMBOL-bfba3cb46fbd968f` · 102 | `main.@group:2.@setUp:1.@when:1`, předpis `when` (mocktail) | [registrace `main.@group:2.@setUp:1`](#symbol-823e2d10253c1fcb) | Volání `api.dio`, které stub nahradí vrácením připraveného `Dio`. |
| <a id="symbol-c599b0a4108b7980"></a>`SYMBOL-c599b0a4108b7980` · 69–72 | `_SeznamState.build.@itemBuilder:1`, builder položek `itemBuilder` | [helper `_SeznamState.build`](#symbol-455351f5f32fb920) | `SizedBox` výšky 60 s textem názvu a indexu položky. |
| <a id="symbol-cfc26ccabb4a9423"></a>`SYMBOL-cfc26ccabb4a9423` · 101–105 | `_TestShell.build.@onPressed:1`, stisk tlačítka `onPressed` | [helper `_TestShell.build`](#symbol-ba2d012f424ac2c8) | Zavolá `TabNavigace.onTabTapped` se `shell`, indexem tlačítka a klíči navigátorů. |
| <a id="symbol-a96b6abd2edc0391"></a>`SYMBOL-a96b6abd2edc0391` · 126–127 | `main.@setUp:1.@builder:1`, builder shellu `builder` | [registrace `main.@setUp:1`](#symbol-fc01b572b72f10ab) | Vrátí `_TestShell` se `shell` a klíči. |
| <a id="symbol-715e01593f93b6fb"></a>`SYMBOL-715e01593f93b6fb` · 134–138 | `main.@setUp:1.@builder:2`, builder cesty `/dashboard` | [registrace `main.@setUp:1`](#symbol-fc01b572b72f10ab) | Vrátí seznam `PREHLED` s indexem `TabNavigace.prehledIndex` a `animovat: true`. |
| <a id="symbol-9672fd8c4c5ba505"></a>`SYMBOL-9672fd8c4c5ba505` · 142 | `main.@setUp:1.@builder:3`, builder cesty `/detail0` | [registrace `main.@setUp:1`](#symbol-fc01b572b72f10ab) | Vrátí stránku `DETAIL0`. |
| <a id="symbol-21a7116011382998"></a>`SYMBOL-21a7116011382998` · 151 | `main.@setUp:1.@builder:4`, builder cesty `/record-history` | [registrace `main.@setUp:1`](#symbol-fc01b572b72f10ab) | Vrátí seznam `DENIK` s indexem 1. |
| <a id="symbol-1ebfb1f9f6635092"></a>`SYMBOL-1ebfb1f9f6635092` · 160 | `main.@setUp:1.@builder:5`, builder cesty `/insulin-statistics` | [registrace `main.@setUp:1`](#symbol-fc01b572b72f10ab) | Vrátí stránku `STATISTIKY`. |
| <a id="symbol-90a9069880e1748b"></a>`SYMBOL-90a9069880e1748b` · 169–170 | `main.@setUp:1.@builder:6`, builder cesty `/menu` | [registrace `main.@setUp:1`](#symbol-fc01b572b72f10ab) | Vrátí seznam `MENU` s indexem `TabNavigace.menuIndex`. |
| <a id="symbol-0f4db7a8c6b08abb"></a>`SYMBOL-0f4db7a8c6b08abb` · 174 | `main.@setUp:1.@builder:7`, builder cesty `/garmin-pair` | [registrace `main.@setUp:1`](#symbol-fc01b572b72f10ab) | Vrátí stránku `GARMIN`. |
| <a id="symbol-38d9b291c9394bd7"></a>`SYMBOL-38d9b291c9394bd7` · 129–132 | `_boxKolem.@byWidgetPredicate:1`, predikát `byWidgetPredicate` | [helper `_boxKolem`](#symbol-1fd629d91cc12282) | Pravda pro `Container` s `BoxDecoration`, jejíž barva není `null`. |
| <a id="symbol-0f72e685b7ee7002"></a>`SYMBOL-0f72e685b7ee7002` · 146 | `_overBox.@map:1`, převod `map` | [helper `_overBox`](#symbol-78c15525026b0c46) | Složí barvu boxu přes pozadí (`Color.alphaBlend`). |
| <a id="symbol-c6d6e15ba1607dec"></a>`SYMBOL-c6d6e15ba1607dec` · 150–160 | `_overBox.@where:1`, filtr `where` | [helper `_overBox`](#symbol-78c15525026b0c46) | Ponechá `RichText`, pokud mezi jeho předky až po box není `ButtonStyleButton` (procházení níže). |
| <a id="symbol-b99db265e52cd5f8"></a>`SYMBOL-b99db265e52cd5f8` · 152–158 | `_overBox.@where:1.@visitAncestorElements:1`, procházení předků `visitAncestorElements` | [helper `_overBox`](#symbol-78c15525026b0c46) | Narazí-li na `ButtonStyleButton`, nastaví příznak tlačítka a skončí; jinak pokračuje, dokud nedojde k widgetu boxu. |
| <a id="symbol-d7f490b2d6a22e16"></a>`SYMBOL-d7f490b2d6a22e16` · 221 | `main.pumpCard.@onConfirm:1`, akce `onConfirm` | [helper `main.pumpCard`](#symbol-890649be8b9fd8db) | Prázdná akce potvrzení. |
| <a id="symbol-6a92ca00c09399fc"></a>`SYMBOL-6a92ca00c09399fc` · 222 | `main.pumpCard.@onCancel:1`, akce `onCancel` | [helper `main.pumpCard`](#symbol-890649be8b9fd8db) | Prázdná akce zrušení. |
| <a id="symbol-dbecaf7340839518"></a>`SYMBOL-dbecaf7340839518` · 131 | `main.@setUp:1.@crashConsentMirror:1`, zrcadlo `crashConsentMirror` | [registrace `main.@setUp:1`](#symbol-9a387352d396ccd5) | Prázdné asynchronní zrcadlo souhlasu s pády; trezor se nevolá. |
| <a id="symbol-f662403fbe465c3e"></a>`SYMBOL-f662403fbe465c3e` · 195 | `main.@testWidgets:2.@where:1`, filtr `where` | [případ 7.2 `main.@testWidgets:2`](#symbol-60f73bc9e6d9e2dd) | Ponechá záznamy volání obsahující `/revoke`. |
| <a id="symbol-da82955a2f91bb0b"></a>`SYMBOL-da82955a2f91bb0b` · 211 | `main.@testWidgets:3.@where:1`, filtr `where` | [případ 7.3 `main.@testWidgets:3`](#symbol-8e2b0b13b5a42a72) | Ponechá záznamy volání obsahující `/revoke`. |
| <a id="symbol-270be9939ddc1f07"></a>`SYMBOL-270be9939ddc1f07` · 62 | `main.@group:1.@test:1.@where:1`, filtr `where` | [případ 8.1 `main.@group:1.@test:1`](#symbol-b61d6eb74e5c6677) | Ponechá účely, pro které `dopadPro` vrátí `null`. |
| <a id="symbol-8539652aa786f849"></a>`SYMBOL-8539652aa786f849` · 76 | `main.@group:1.@test:2.@where:1`, filtr `where` | [případ 8.2 `main.@group:1.@test:2`](#symbol-e2cacde88d921942) | Ponechá klíče, které nejsou v `_ucelyNaSeveru`. |
| <a id="symbol-a0c13e3afcc464f1"></a>`SYMBOL-a0c13e3afcc464f1` · 137 | `main.@group:1.@setUp:1.@crashConsentMirror:1`, zrcadlo `crashConsentMirror` | [registrace `main.@group:1.@setUp:1`](#symbol-7cc02c5d1e887c3e) | Prázdné asynchronní zrcadlo souhlasu s pády; trezor se nevolá. |
| <a id="symbol-1d778e0fe79064c3"></a>`SYMBOL-1d778e0fe79064c3` · 204 | `main.@group:2.@setUp:1.@when:1`, předpis `when` (mocktail) | [registrace `main.@group:2.@setUp:1`](#symbol-dc4dd65d149799fe) | Volání `repo.revoke` s libovolným účelem pro stub. |
| <a id="symbol-f070499b22781940"></a>`SYMBOL-f070499b22781940` · 204 | `main.@group:2.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-dc4dd65d149799fe) | Asynchronně skončí bez výsledku. |
| <a id="symbol-41658a41d623dd58"></a>`SYMBOL-41658a41d623dd58` · 241–246 | `main.@group:2.@testWidgets:1.@when:1`, předpis `when` (mocktail) | [případ 9.3 `main.@group:2.@testWidgets:1`](#symbol-4545e789debab6de) | Volání `repo.grant` s libovolným účelem, verzí, locale a otiskem pro stub. |
| <a id="symbol-8e047f987e72d58c"></a>`SYMBOL-8e047f987e72d58c` · 268–273 | `main.@group:2.@testWidgets:2.@when:1`, předpis `when` (mocktail) | [případ 9.4 `main.@group:2.@testWidgets:2`](#symbol-e7b131334fd67613) | Volání `repo.grant` s libovolným účelem, verzí, locale a otiskem pro stub. |
| <a id="symbol-782efb408717ed84"></a>`SYMBOL-782efb408717ed84` · 290–295 | `main.@group:2.@testWidgets:3.@when:1`, předpis `when` (mocktail) | [případ 9.5 `main.@group:2.@testWidgets:3`](#symbol-05cd3c255cd58371) | Volání `repo.grant` s libovolným účelem, verzí, locale a otiskem pro stub. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“ nebo „TA REPRODUKCE“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje zdroj aplikace, soubory ARB a lokalizace jen textovou přítomností zápisu v souboru, ne během; meze to uvádějí. Hlavičky a komentáře o auditech, rozhodnutích a stavu před opravou („Dnes spadne“, „dřív“) jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Obsah modulů 2 a 5 se liší od zmrazeného pinu, jména, druhy i rozsahy identit jsou ale shodné se zmrazeným inventářem. Přiřazení všech 222 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: `lib/l10n/app_*.arb`, `menu_page.dart`, `dashboard_page.dart`, `food_search_page.dart`, `settings_page.dart`, `meal_insight_card.dart`, `korekce_page.dart` a `nutrition_card.dart`. Nečetly se ani serverové soubory zmíněné v komentářích (`backend/main.py`, `routers/consents.py`, `backend/models/consent_purpose.py`) ani interní záznamy auditů, na které komentáře odkazují. Produkční moduly se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
