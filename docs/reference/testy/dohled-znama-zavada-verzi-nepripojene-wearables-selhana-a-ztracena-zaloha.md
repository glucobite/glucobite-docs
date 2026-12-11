# Testy dohledu: známá závada verzí, nepřipojené wearables, selhaná záloha na NAS a ztracená záloha CGM

**Vlastník oblasti:** vývoj / testy dohledového centra (`admin-dashboard`): verdikt „známá závada“ v matici verzí, stav nepřipojeného zdroje `not_configured` u wearables, „záloha selhala N×“ místo „nevíme“ a ztracená záloha CGM bez odznaku na stránce `/system`.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `admin-dashboard/tests/test_verze_zname_zavady_2026_09_2x.py` | `cec01da487fccc0be48e4abf56d2030dcbb2932ff4453d1672ad8b122a3229c6` | 143 |
| `admin-dashboard/tests/test_wearables_tri_stavy_dohled_2026_09_09.py` | `684436a2787af17db3af7708da06658688999e0cb53d12bb77b45218f8a1a474` | 376 |
| `admin-dashboard/tests/test_zaloha_selhala_misto_nevime_2026_09_21.py` | `39d58657bd3ea80d7f659dab80545332df9844d4be2653c49c88441c1d894f8e` | 224 |
| `admin-dashboard/tests/test_ztracena_zaloha_nebarvi_platformu_2026_09_09.py` | `ee838a1ac408ce3ced5123e4a769c80435a8dd024af610d3758a99df53736911` | 185 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Matice verzí](../dohled/verze.md) · [Pravidla dohledu](../dohled/pravidla.md) · [Hlídač](../dohled/hlidac.md) · [Provozní potvrzenky](../dohled/provozni-potvrzenky.md) · [Stránka Systém](../dohled/system-stranka.md) · [Stránka Pacienti](../dohled/patients-stranka.md)

Čtyři testové moduly dohledového centra ze září 2026 hlídají, co dohled tvrdí o verzích, zdrojích dat a zálohách: verdikt „známá závada“ v matici verzí, chování ke zdroji, který nikdo nemá připojený, doložené selhání kopie zálohy na NAS místo „nevíme“ a řádek ztracené zálohy CGM bez odznaku, který by barvil platformu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o dohledu

Testy nedokládají, že dohled v provozu hlásí správně ani že data serveru odpovídají skutečnosti. Dokládají jen, co vrátí funkce dohledu a co obsahuje HTML jeho stránek nad syntetickými daty: tabulkami verzí, toky zdrojů z helperů, náhradním klientem hlídače, dočasnými soubory potvrzenek a odpověďmi fixture `fake_api`. Příklady:

- [Modul 1, případ 2](#symbol-dba967dda65e0746): widget 1.19.0 až 1.21.0 má verdikt „známá závada“ a poznámka zmiňuje `Out Of Memory`.
- [Modul 1, případ 4](#symbol-0eadd4d580d7aa30): štítek staršího vydání zní přesně „starší vydání — viz omezení“.
- [Modul 2, případ 3](#symbol-6c9b576e6f7de9de): nepřipojená Oura do `alerting` nepatří, zastaralý Garmin vedle ní ano.
- [Modul 2, případ 7](#symbol-3cbdf3bea1d96e70): odpojení zdroje během poplachu pošle zotavení s větou „nikdo nepoužívá“, ne „zase přitékají“.
- [Modul 2, případ 10](#symbol-4806c6dd2f6993c0): řádek nepřipojeného zdroje na `/system` zůstává bez odznaku.
- [Modul 3, případ 7](#symbol-786f0b1482fe285d): stará potvrzenka a deník s pěti selháními dají důvod `failing`.
- [Modul 3, případ 11](#symbol-924eeaf3a03d6716): nula selhání u staré potvrzenky zůstává `stale`.
- [Modul 4, případ 1](#symbol-f212eeb9ce8ac795): řádek mlčícího Libre vedle tekoucího Dexcomu nemá odznak.
- [Modul 4, případ 3](#symbol-23684600cd114010): když mlčí oba CGM zdroje, odznak na řádku Libre zůstává.

Případy volají funkce dohledu přímo nebo čtou jeho stránky přes fixture `admin_client`; produkční zdroj dohledu, šablony, styly, `dashboard.js` ani `conftest.py` se zde nečetly (kromě řetězce volání obsluhy `/system` a funkce `snapshot` pro vazbu na výpočetní karty) a odkazy vedou na přijaté reference produkčních symbolů. Tvrzení docstringů o tom, co „dnes spadne“, popisují stav před opravou; test ho nedokládá.

V souborech je 72 evidovaných identit: 46 terminálních test cases, 22 vlastních pomocných definic (14 definic nejvyšší úrovně včetně tříd, 6 metod tříd a 2 pojmenované vnořené funkce nebo třídy uvnitř helperů) a 4 registrační kořeny (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Stáří dat je v sekundách (v textech stránek v minutách, hodinách a dnech), práh stáří potvrzenky v hodinách (h), velikosti záloh v bajtech (B), počty selhání a zpráv jako počet. Verze APK a widgetu jsou řetězce verzí. Glykémie se v těchto testech neměří ani nepočítá; zdroje CGM (Dexcom, Libre) vystupují jen jako stav toku dat. Čísla v testech jsou syntetická vstupní data nebo očekávané texty; dokládají, co program podle testu vrátí nebo vykreslí, nikoli správnost provozu. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md) — stav potvrzenky a deníku selhání kopie zálohy (modul 3).
- [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md) — funkce `snapshot` vždy volá i čtení potvrzenky certifikátu (modul 3, případ 17).
- [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md) a [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md) — případy, které vykreslí stránku `/system` (modul 2, případy 10–12; modul 4, případy 1–4). Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` volá čtení potvrzenek včetně certifikátu a čtení testovací brány a šablona `system.html` souhrn úspěšnosti upozornění; případy jejich výsledek nekontrolují.

Ostatní případy matice verzí, pravidel zdrojů, hlídače, vykreslených stránek dohledu, čtení deníku a zdrojového textu kartu nemají: ve `vypocty-vyznam.json` žádná karta neuvádí jejich volané funkce mezi `symbol_names`. Uvádějí důvod bez karty. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_verze_zname_zavady_2026_09_2x.py`

**Zdroj:** `admin-dashboard/tests/test_verze_zname_zavady_2026_09_2x.py`

Modul dohledu podle docstringu hlídá bod UX01 (audit 23. 9. 2026, vlna V3-E): matice verzí `app/versions.py` má mít verdikt „známá závada“ pro widget 1.19.0–1.21.0 a pro APK s popsanou závadou alarmové nebo účetní cesty a štítek `older_ok` má znít „starší vydání — viz omezení“ místo „starší, ale funguje“. Případy volají přímo funkce matice [`widget_version_verdict`](../dohled/verze.md#symbol-f46cb531c22ac020), [`app_version_verdict`](../dohled/verze.md#symbol-05c738ec42fd5962) a [`app_update_verdict`](../dohled/verze.md#symbol-e9131e4be46249d6), čtou tabulky `APP_COMPATIBILITY` a `WIDGET_COMPATIBILITY` a slovník stylů `_VERDICT_STYLE` modulu `app.versions` (importovaného jako `v`). Konstantu nového verdiktu čte helper [`_known_issue`](#symbol-69968d88549a99dc) přes `getattr`, aby chybějící konstanta podle komentáře (ř. 40) shodila test na assertu, ne na importu. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-c203b008b5bd5a83"></a>
#### 1. Widget 1.21.0: štítek neslibuje „funguje“

**ID:** `SYMBOL-c203b008b5bd5a83` · **Funkce:** `46–49` · **Původní název:** `test_widget_1_21_0_label_neslibuje_ze_funguje`

**Příprava:** Volání [`widget_version_verdict`](../dohled/verze.md#symbol-f46cb531c22ac020) s verzí `1.21.0` a druhým argumentem `None`.

**Požadovaný assert contract:** Štítek `label` výsledku neobsahuje `funguje`.

**Meze:** Verdikt, ikonu ani poznámku nekontroluje. Docstring („dnes spadne“) popisuje stav před opravou; test ho nedokládá. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` funkce matice verzí).

<a id="symbol-dba967dda65e0746"></a>
#### 2. Widget se zastaveným sběrem má verdikt „známá závada“

**ID:** `SYMBOL-dba967dda65e0746` · **Funkce:** `53–59` · **Dekorátor:** ř. 52 · **Původní název:** `test_widget_se_zastavenym_sberem_ma_verdikt_znama_zavada`

**Příprava:** Parametr `verze`: pět verzí widgetu z `_ZNAME_ZAVADY_WIDGET` (1.19.0, 1.20.0, 1.20.1, 1.20.2 a 1.21.0); volání [`widget_version_verdict`](../dohled/verze.md#symbol-f46cb531c22ac020) s druhým argumentem `None`; očekávaný verdikt z [`_known_issue`](#symbol-69968d88549a99dc).

**Požadovaný assert contract:** Verdikt se rovná konstantě `VERDICT_KNOWN_ISSUE`, štítek obsahuje `závada`, ikona neobsahuje `✅` a poznámka `note` obsahuje `Out Of Memory`.

**Meze:** Kontroluje jen výskyt podřetězců, ne celé znění štítku ani poznámky. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` funkce matice verzí).

<a id="symbol-b47996f5dd1e2cf2"></a>
#### 3. APK před 1.4.0 má verdikt „známá závada“

**ID:** `SYMBOL-b47996f5dd1e2cf2` · **Funkce:** `63–70` · **Dekorátor:** ř. 62 · **Původní název:** `test_apk_pred_1_4_0_ma_verdikt_znama_zavada`

**Příprava:** Parametr `verze`: osm verzí APK z `_ZNAME_ZAVADY_APK` (1.0.0 až 1.3.3); volání [`app_version_verdict`](../dohled/verze.md#symbol-05c738ec42fd5962) s řetězcem verze a sestavením `+1`; očekávaný verdikt z [`_known_issue`](#symbol-69968d88549a99dc).

**Požadovaný assert contract:** Verdikt se rovná `VERDICT_KNOWN_ISSUE`, štítek obsahuje `závada`, poznámka obsahuje `AUD-03`, `AUD-04` i `AUD-02` a po převodu na malá písmena `alarm`.

**Meze:** Číslo sestavení `+1` je pevné v testu. Že tyto závady opravila až APK 1.4.0, uvádí jen komentář (ř. 34–35) s odkazem na CHANGELOG-APK, který se zde nečetl. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` funkce matice verzí).

<a id="symbol-0eadd4d580d7aa30"></a>
#### 4. Štítek staršího vydání už neslibuje „funguje“

**ID:** `SYMBOL-0eadd4d580d7aa30` · **Funkce:** `73–77` · **Původní název:** `test_starsi_vydani_uz_neslibuje_ze_funguje`

**Příprava:** Ze slovníku `v._VERDICT_STYLE` vezme trojici (ikona, štítek, třída) pro klíč `v.VERDICT_OLDER_OK`.

**Požadovaný assert contract:** Štítek neobsahuje `funguje` a rovná se přesně `starší vydání — viz omezení`.

**Meze:** Ikonu ani třídu nekontroluje. Docstring („dnes spadne“) popisuje stav před opravou. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` funkce matice verzí).

<a id="symbol-8c5c4e5d71ec9396"></a>
#### 5. Žádný štítek verdiktu neslibuje „funguje“

**ID:** `SYMBOL-8c5c4e5d71ec9396` · **Funkce:** `80–82` · **Původní název:** `test_zadny_stitek_verdiktu_neslibuje_funguje`

**Příprava:** Prochází položky slovníku `v._VERDICT_STYLE`.

**Požadovaný assert contract:** U žádného verdiktu štítek neobsahuje `funguje`; zprávou assertu je klíč verdiktu.

**Meze:** Kontroluje jen štítky stylů, ne ikony, třídy ani poznámky v tabulkách verzí. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` funkce matice verzí).

<a id="symbol-c84ea53a8ea93c32"></a>
#### 6. Styl známé závady má třídu `flag-…` se selektorem ve `styles.css`

**ID:** `SYMBOL-c84ea53a8ea93c32` · **Funkce:** `85–95` · **Původní název:** `test_znama_zavada_se_kresli_jako_patient_flag_s_existujici_tridou`

**Příprava:** Ze `v._VERDICT_STYLE` vezme trojici pro verdikt z [`_known_issue`](#symbol-69968d88549a99dc); soubor `static/styles.css` ve složce modulu `app.versions` přečte jako UTF-8 (`Path` importovaný uvnitř případu).

**Požadovaný assert contract:** Třída začíná `flag-`, text stylů obsahuje selektor `.patient-flag.` následovaný touto třídou a ikona i štítek nejsou prázdné.

**Meze:** Že vykreslení je obecné (`macros.version_verdict` bere ikonu, štítek a třídu z verdiktu), uvádí jen docstring; šablona se zde nečetla. Obsah stylu za selektorem test nekontroluje. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` funkce matice verzí).

<a id="symbol-8e37931257d6e23d"></a>
#### 7. Řádky dotčených verzí nesou signál závady a verdikt „známá závada“

**ID:** `SYMBOL-8e37931257d6e23d` · **Funkce:** `98–116` · **Původní název:** `test_zadny_radek_s_popsanou_zastavkou_sberu_nebo_alarmu_neni_zeleny`

**Příprava:** Signály `Out Of Memory` a `AUD-03`. Tabulka `APP_COMPATIBILITY` se porovnává se seznamem `_ZNAME_ZAVADY_APK`, tabulka `WIDGET_COMPATIBILITY` se seznamem `_ZNAME_ZAVADY_WIDGET`; podle komentáře (ř. 102–105) každá jen se svým seznamem, protože čísla verzí APK a widgetu jsou nezávislé řady. Očekávaný verdikt z [`_known_issue`](#symbol-69968d88549a99dc).

**Požadovaný assert contract:** Pro řádek tabulky, jehož verze je v příslušném seznamu, obsahuje poznámka aspoň jeden ze signálů a verdikt se rovná `VERDICT_KNOWN_ISSUE`; zprávou assertu je verze. Řádky mimo seznam se nekontrolují.

**Meze:** Docstring (ř. 99–100) říká, že žádný řádek, jehož poznámka popisuje zastavený sběr nebo alarmy bez varování, nesmí být ✅ ani „jen starší“. Kód ale rozhoduje podle členství verze v pevném seznamu (shodně s komentářem ř. 112–113), ne podle obsahu poznámky: řádek se signálem, jehož verze v seznamu není, se nekontroluje, a verze ze seznamu, která v tabulce chybí, nic neověří. Platí kód. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` funkce matice verzí).

<a id="symbol-22c540f2a05353f6"></a>
#### 8. APK 1.3.2 dostane verdikt „potřebuje novou“

**ID:** `SYMBOL-22c540f2a05353f6` · **Funkce:** `119–124` · **Původní název:** `test_znama_zavada_u_starsi_apk_vyhlasi_potrebuje_novou`

**Příprava:** Volání [`app_update_verdict`](../dohled/verze.md#symbol-e9131e4be46249d6) s verzí `1.3.2+7` a konstantou `CURRENT_APP_VERSION`.

**Požadovaný assert contract:** `needs_update` je `True` a verdikt se rovná `v.VERDICT_NEEDS_UPDATE`.

**Meze:** Jen jedna verze. Tvrzení docstringu, že 1.3.2 dřív dostávala „starší, ale stačí“, test nedokládá. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` funkce matice verzí).

<a id="symbol-52a415f90a0dc16a"></a>
#### 9. Konstanta `VERDICT_KNOWN_ISSUE` je jednoduché přiřazení čitelné přes `ast`

**ID:** `SYMBOL-52a415f90a0dc16a` · **Funkce:** `127–143` · **Původní název:** `test_brana_g4c_umi_konstantu_noveho_verdiktu_precist`

**Příprava:** Text souboru `app/versions.py` (cesta z `v.__file__`) parsuje modulem `ast` (import uvnitř případu) a z příkazů nejvyšší úrovně sebere přiřazení s jedním cílem typu jméno a konstantní hodnotou.

**Požadovaný assert contract:** Ve slovníku takových konstant má klíč `VERDICT_KNOWN_ISSUE` hodnotu rovnou výsledku [`_known_issue`](#symbol-69968d88549a99dc).

**Meze:** Skript `scripts/check-kompatibilita-apk.py`, jehož čtení případ podle docstringu napodobuje, se zde nečetl; test ho nespouští ani nevolá. Vazba: bez CALC karty (případ kontroluje signaturu nebo zdrojový text, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-verze-zname-zavady-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_verze_zname_zavady_2026_09_2x.py` · **Umístění:** `1–143` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: UX01 (audit 2026-09-23, vlna V3-E), nález a rozhodnutí z `V3.md` (nečteno). Importuje `pytest`, `app.versions` jako `v` a z něj `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `WIDGET_COMPATIBILITY`, `app_update_verdict`, `app_version_verdict` a `widget_version_verdict`. Konstanty `_ZNAME_ZAVADY_WIDGET` (5 verzí widgetu) a `_ZNAME_ZAVADY_APK` (8 verzí APK) nemají vlastní identitu. Bez `pytestmark`. Konfigurace sběru v `admin-dashboard/pyproject.toml` má jen `addopts = "-q -p no:cacheprovider"` a `testpaths = ["tests"]`, žádné nastavení `asyncio`; modul nemá asynchronní případy.

<a id="symbol-69968d88549a99dc"></a>
#### `_known_issue`

**ID:** `SYMBOL-69968d88549a99dc` · **Umístění:** `39–43` · **Role:** pomocná definice

Bez vstupů. Přečte `v.VERDICT_KNOWN_ISSUE` přes `getattr` s výchozí hodnotou `None`; když chybí, selže assert se zprávou, že `versions.py` nemá verdikt „známá závada“. Jinak hodnotu vrátí. Podle výskytu jména ve zdroji ho používá 5 z 9 případů modulu (č. 2, 3, 6, 7, 9).

## Modul 2: `test_wearables_tri_stavy_dohled_2026_09_09.py`

**Zdroj:** `admin-dashboard/tests/test_wearables_tri_stavy_dohled_2026_09_09.py`

Modul dohledu podle docstringu zamyká, jak se dohled chová ke čtvrtému stavu zdroje `not_configured` (zdroj, který nikdo nemá připojený), který podle docstringu posílá backend 1.11.x a novější u wearables: stav nemá vyvolat poplach ani odznak, řádek [stránky `/system`](../dohled/system-stranka.md) má zůstat a na kartě pacienta bez hodinek nemá být řádek widgetu. Případy 1–5 volají přímo pravidla [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48) a [`ingest_group_summary`](../dohled/pravidla.md#symbol-1d91a9a636a34c26) a konstanty `app.policy`. Případy 6–9 pouštějí cyklus hlídače [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) ([`run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`) proti náhradnímu klientovi z [`_client_for`](#symbol-36f0079d464e024c) nad odpověďmi z [`_sources`](#symbol-d9ce04684202f1b5); hlídače staví [`_watcher`](#symbol-e5ce53a4c35c1d13), čas dodávají hodiny [`_Clock`](#symbol-2504c07e2a1bf38d) a toky zdrojů helper [`_flow`](#symbol-d6f3f5d38f931cb5). Případy 10–16 čtou HTML [stránky `/system`](../dohled/system-stranka.md) a [stránky `/patients`](../dohled/patients-stranka.md) přes fixture `admin_client`; řádek stránky vyřízne [`_radek`](#symbol-01a7f2a0d2089d65), řádek pacienta skládá [`_s_hodinkami`](#symbol-0ec0a601766cbe74). Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`; ten soubor nepatří do této dávky a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Funkce `envelope`, `patient` a `patient_ops_data` jsou importované ze stejného nečteného souboru. Případy jsou synchronní; asynchronní je jen vnořená funkce `sender` helperu `_watcher`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-3c566d7d4b579bbc"></a>
#### 1. Stav `not_configured` není v množinách, které barví nebo zvoní

**ID:** `SYMBOL-3c566d7d4b579bbc` · **Funkce:** `137–143` · **Původní název:** `test_not_configured_neni_v_zadne_mnozine_ktera_barvi_nebo_zvoni`

**Příprava:** Jen konstanty z `app.policy`, žádná data.

**Požadovaný assert contract:** `INGEST_NOT_CONFIGURED` se rovná `not_configured` a není v `WARNING_STATES`, `CRITICAL_STATES` ani `INGEST_FLOW_ALERT_STATES`.

**Meze:** Kontroluje jen členství v množinách, ne vykreslení ani odeslání zprávy. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` volanou funkci pravidel zdrojů).

<a id="symbol-226ad25b9e9f351b"></a>
#### 2. Odpojená Oura není mezi `alerting` a je pojmenovaná

**ID:** `SYMBOL-226ad25b9e9f351b` · **Funkce:** `146–151` · **Původní název:** `test_classify_ingest_odpojenou_ouru_nealarmuje_a_umi_ji_pojmenovat`

**Příprava:** Volání [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48) s dvojicemi (`dexcom`, `ok`) a (`oura`, `not_configured`).

**Požadovaný assert contract:** `alerting` je prázdná n-tice, `not_configured` je `("oura",)` a `exempt_silent` je prázdná n-tice.

**Meze:** Jiná pole verdiktu nekontroluje. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` volanou funkci pravidel zdrojů).

<a id="symbol-6c9b576e6f7de9de"></a>
#### 3. Zastaralý Garmin vedle odpojené Oury zůstává v `alerting`

**ID:** `SYMBOL-6c9b576e6f7de9de` · **Funkce:** `154–159` · **Původní název:** `test_classify_ingest_nesmi_schovat_skutecnou_poruchu_vedle_bileho`

**Příprava:** Volání [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48) se stavy Dexcom `ok`, Oura `not_configured` a Garmin `stale`.

**Požadovaný assert contract:** `alerting` je `("garmin",)` a `not_configured` je `("oura",)`.

**Meze:** Že Garmin pak „zvoní“, plyne jen z pole `alerting`; odeslání zprávy případ nezkouší. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` volanou funkci pravidel zdrojů).

<a id="symbol-285df6f1c6110d4a"></a>
#### 4. CGM ve stavu `not_configured`: glykémie dál teče, bez poplachu

**ID:** `SYMBOL-285df6f1c6110d4a` · **Funkce:** `162–166` · **Původní název:** `test_cgm_not_configured_by_se_choval_jako_not_instrumented`

**Příprava:** Volání [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48) se stavy Dexcom `ok` a Libre `not_configured`.

**Požadovaný assert contract:** `glucose_flowing` je `True`, `alerting` i `cgm_backup_lost` jsou prázdné n-tice.

**Meze:** Název mluví o chování „jako `not_instrumented`“; případ ale nic se stavem `not_instrumented` neporovnává, kontroluje jen tři pole verdiktu. Podle docstringu backend stav `not_configured` u CGM dnes neposílá. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` volanou funkci pravidel zdrojů).

<a id="symbol-f5f8d8ba7e400b50"></a>
#### 5. Souhrn obrazovky nese seznam nepřipojených zdrojů

**ID:** `SYMBOL-f5f8d8ba7e400b50` · **Funkce:** `169–174` · **Původní název:** `test_souhrn_obrazovky_nese_seznam_bilych_zdroju`

**Příprava:** Volání [`ingest_group_summary`](../dohled/pravidla.md#symbol-1d91a9a636a34c26) s toky Dexcom `ok` 120 s (z [`_flow`](#symbol-d6f3f5d38f931cb5)) a `ODPOJENA_OURA`.

**Požadovaný assert contract:** `not_configured` je `["oura"]`, `not_configured_label` je `Oura` a `state` je `None`.

**Meze:** Podle komentáře souhrn nemá odznak, aby se jedna porucha nepočítala dvakrát; vykreslení případ nezkouší. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` volanou funkci pravidel zdrojů).

<a id="symbol-2213512903475a16"></a>
#### 6. Odpojená Oura nevyvolá zprávu `ingest_pipeline` ani po 3 h

**ID:** `SYMBOL-2213512903475a16` · **Funkce:** `181–199` · **Původní název:** `test_odpojena_oura_neposle_ven_nic_ani_po_hodinach`

**Příprava:** Hodiny [`_Clock`](#symbol-2504c07e2a1bf38d) (9. 9. 2026 7:00 UTC), hlídač z [`_watcher`](#symbol-e5ce53a4c35c1d13) se seznamem `sent` a klient z [`_client_for`](#symbol-36f0079d464e024c) nad [`_sources`](#symbol-d9ce04684202f1b5) s toky z [`_flow`](#symbol-d6f3f5d38f931cb5): Dexcom `ok` 120 s a Oura `not_configured` 5 dní (`daily`, `configured` false). Dva cykly [`run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`, mezi nimi posun hodin o 3 h 1 min.

**Požadovaný assert contract:** Mezi odeslanými zprávami není žádná s `component` rovným `ingest_pipeline`; `oura` není ve `watcher._ingest_expected`, `dexcom` v něm je a `watcher._critical["ingest_pipeline"]` je `False`.

**Meze:** Čte vnitřní atributy hlídače `_ingest_expected` a `_critical`. Že 5 dní spadá do okna západky 30 dní, uvádí jen docstring a komentář. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` hlídač nebo jeho cyklus).

<a id="symbol-3cbdf3bea1d96e70"></a>
#### 7. Odpojení během poplachu ukončí poplach poctivou větou

**ID:** `SYMBOL-3cbdf3bea1d96e70` · **Funkce:** `202–239` · **Původní název:** `test_odpojeni_za_behu_poplachu_ukonci_poplach_poctivou_vetou`

**Příprava:** Hodiny [`_Clock`](#symbol-2504c07e2a1bf38d) (9. 9. 2026 7:00 UTC), hlídač z [`_watcher`](#symbol-e5ce53a4c35c1d13) se seznamem `sent` a klient z [`_client_for`](#symbol-36f0079d464e024c) nad [`_sources`](#symbol-d9ce04684202f1b5) s toky z [`_flow`](#symbol-d6f3f5d38f931cb5). 1. cyklus: Dexcom `ok` 120 s a Oura `stale` 80 h (`daily`, `configured` true). 2. cyklus po 5 min: Oura `not_configured` se stejným stářím a `configured` false. 3. cyklus po dalších 3 h 1 min se stejnými daty.

**Požadovaný assert contract:** Po 1. cyklu je zpráva `ingest_pipeline` právě jedna se závažností `critical` a `oura` je v `_ingest_expected`. Po 2. cyklu jsou závažnosti `["critical", "recovery"]`; druhá zpráva obsahuje `nikdo nepoužívá` a `Oura` a neobsahuje `zase přitékají`; `oura` v `_ingest_expected` není. Po 3. cyklu jsou zprávy `ingest_pipeline` dál dvě.

**Meze:** Celé znění zpráv ani jiné komponenty nekontroluje. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` hlídač nebo jeho cyklus).

<a id="symbol-acfed85efaf2b414"></a>
#### 8. Skutečné zotavení má dál původní větu

**ID:** `SYMBOL-acfed85efaf2b414` · **Funkce:** `242–261` · **Původní název:** `test_skutecne_zotaveni_ma_dal_puvodni_vetu`

**Příprava:** Hodiny [`_Clock`](#symbol-2504c07e2a1bf38d) (9. 9. 2026 7:00 UTC), hlídač z [`_watcher`](#symbol-e5ce53a4c35c1d13) se seznamem `sent` a klient z [`_client_for`](#symbol-36f0079d464e024c) nad [`_sources`](#symbol-d9ce04684202f1b5) s toky z [`_flow`](#symbol-d6f3f5d38f931cb5). 1. cyklus: Dexcom `ok` 120 s a Oura `stale` 80 h (`daily`, `configured` true). 2. cyklus po 5 min: Oura `ok` 600 s (`configured` true).

**Požadovaný assert contract:** Závažnosti zpráv `ingest_pipeline` jsou `["critical", "recovery"]` a druhá zpráva obsahuje `zase přitékají`.

**Meze:** Celé znění zprávy nekontroluje. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` hlídač nebo jeho cyklus).

<a id="symbol-01d3b1e7588ee874"></a>
#### 9. Starší backend bez pole `configured`: stale Oura dál vyvolá zprávu

**ID:** `SYMBOL-01d3b1e7588ee874` · **Funkce:** `264–275` · **Původní název:** `test_starsi_backend_bez_pole_configured_se_chova_jako_driv`

**Příprava:** Hlídač z [`_watcher`](#symbol-e5ce53a4c35c1d13) s výchozími hodinami; toky z [`_flow`](#symbol-d6f3f5d38f931cb5) Dexcom `ok` 120 s a Oura `stale` 80 h (`daily`), oběma se klíč `configured` odstraní; klient z [`_client_for`](#symbol-36f0079d464e024c) nad [`_sources`](#symbol-d9ce04684202f1b5); jeden cyklus.

**Požadovaný assert contract:** Zpráva `ingest_pipeline` je právě jedna a obsahuje `Oura`.

**Meze:** Závažnost zprávy nekontroluje; srovnání s chováním z 1.–4. 9. uvádí jen docstring. Vazba: bez CALC karty (ve `vypocty-vyznam.json` žádná karta neuvádí mezi `symbol_names` hlídač nebo jeho cyklus).

<a id="symbol-4806c6dd2f6993c0"></a>
#### 10. Stránka `/system` kreslí řádek nepřipojeného zdroje bez odznaku

**ID:** `SYMBOL-4806c6dd2f6993c0` · **Funkce:** `294–311` · **Původní název:** `test_system_kresli_bily_radek_bez_odznaku`

**Příprava:** `fake_api.responses["/system"]` dostane obálku `envelope` s toky Dexcom `ok` 300 s, `ODPOJENA_OURA` a Garmin `ok` 120 s s `configured` true (z [`_flow`](#symbol-d6f3f5d38f931cb5)); HTML `/system` z `admin_client`; řádky z [`_radek`](#symbol-01a7f2a0d2089d65) podle kódů `system.ingest[oura]` a `system.ingest[garmin]`.

**Požadovaný assert contract:** Řádek Oury obsahuje `nikdo ho nepoužívá` a `před 40 dny` a neobsahuje `status-badge`, `class="metric-row state-`, `Zastaralé` ani ikonu otazníku. Řádek Garminu obsahuje `status-badge state-ok`.

**Meze:** Výřez řádku je textový (viz helper). Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-a34fa4a66881be94"></a>
#### 11. Připojený zdroj, ze kterého nikdy nic nedorazilo, je vidět bez odznaku

**ID:** `SYMBOL-a34fa4a66881be94` · **Funkce:** `314–323` · **Původní název:** `test_system_nekdo_ma_ale_nikdy_nic_nedorazilo_je_videt`

**Příprava:** Odpověď `/system` s toky Dexcom `ok` 300 s a Garmin `not_instrumented` bez stáří s `configured` true (z [`_flow`](#symbol-d6f3f5d38f931cb5)); řádek Garminu z [`_radek`](#symbol-01a7f2a0d2089d65).

**Požadovaný assert contract:** Řádek obsahuje `přitom ho někdo má připojený` a neobsahuje `status-badge`.

**Meze:** Že o poruše rozhoduje per-uživatelský watchdog, uvádí jen docstring. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-427e1b7a4a9156ff"></a>
#### 12. Stránka `/system` bez pole `configured` kreslí původní větu

**ID:** `SYMBOL-427e1b7a4a9156ff` · **Funkce:** `326–332` · **Původní název:** `test_system_bez_pole_configured_kresli_jako_driv`

**Příprava:** Výchozí odpověď `/system` z fixture (podle komentáře ř. 328 Health Connect `not_instrumented` bez `configured`; conftest se nečetl); řádek `system.ingest[health_connect]` z [`_radek`](#symbol-01a7f2a0d2089d65).

**Požadovaný assert contract:** Řádek obsahuje `tenhle zdroj sem nikdy nic nedodal`, jeho část před prvním `<details` neobsahuje `nikdo ho nepoužívá` a řádek neobsahuje `status-badge`.

**Meze:** Výchozí data fixture zná případ jen z komentáře. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-e0c8e7fc7d5f18fa"></a>
#### 13. Pacient bez hodinek nemá řádek widgetu

**ID:** `SYMBOL-e0c8e7fc7d5f18fa` · **Funkce:** `345–352` · **Původní název:** `test_pacient_bez_hodinek_nema_radek_widgetu`

**Příprava:** `fake_api.patient_ops` dostane obálku `envelope` s daty z `patient_ops_data` pro jednoho pacienta z [`_s_hodinkami`](#symbol-0ec0a601766cbe74) s `has_garmin` false; HTML `/patients` z `admin_client`.

**Požadovaný assert contract:** HTML neobsahuje `app.widget_version` ani `Garmin widget`, obsahuje `app.version` a po převodu na malá písmena neobsahuje `hodinky se neozvaly`.

**Meze:** Kontroluje celou stránku s jedním pacientem. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje vykreslenou stránku dohledu, ne výpočet).

<a id="symbol-865779e23091038f"></a>
#### 14. Pacient s hodinkami má řádek widgetu jako dřív

**ID:** `SYMBOL-865779e23091038f` · **Funkce:** `355–358` · **Původní název:** `test_pacient_s_hodinkami_ma_radek_jako_driv`

**Příprava:** Jako případ 13, ale [`_s_hodinkami`](#symbol-0ec0a601766cbe74) s `has_garmin` true.

**Požadovaný assert contract:** HTML `/patients` obsahuje `app.widget_version`.

**Meze:** Obsah řádku widgetu nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje vykreslenou stránku dohledu, ne výpočet).

<a id="symbol-8070278c5a8d9613"></a>
#### 15. Neznámé `has_garmin` řádek widgetu neskryje

**ID:** `SYMBOL-8070278c5a8d9613` · **Funkce:** `361–367` · **Původní název:** `test_nevime_znamena_radek_s_otaznikem_ne_skryti`

**Příprava:** Dvě načtení `/patients`: pacient z [`_s_hodinkami`](#symbol-0ec0a601766cbe74) s `has_garmin` `None`, pak pacient přímo z `patient()` bez úpravy.

**Požadovaný assert contract:** V obou HTML je `app.widget_version`.

**Meze:** Že `patient()` klíč `has_garmin` nemá, plyne jen z docstringu („bez klíče vůbec“); conftest se nečetl. Ikonu otazníku případ nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje vykreslenou stránku dohledu, ne výpočet).

<a id="symbol-bc8c63a5db048a06"></a>
#### 16. Stránka pacientů s `has_garmin` neskončí nesouladem kontraktu

**ID:** `SYMBOL-bc8c63a5db048a06` · **Funkce:** `370–376` · **Původní název:** `test_has_garmin_projde_sitem_soukromi`

**Příprava:** Pacient z [`_s_hodinkami`](#symbol-0ec0a601766cbe74) s `has_garmin` false; HTML `/patients` z `admin_client`.

**Požadovaný assert contract:** HTML obsahuje štítek pacienta nastavený v helperu (hodnota se neopisuje) a neobsahuje `patient_ops_contract_mismatch`.

**Meze:** Vlastnosti síta soukromí popisuje jen docstring; produkční síto se zde nečetlo. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje vykreslenou stránku dohledu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-wearables-tri-stavy-dohled-2026-09-09"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_wearables_tri_stavy_dohled_2026_09_09.py` · **Umístění:** `1–376` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: rozbor `docs/ROZBOR-WEARABLES-TRI-STAVY-2026-09-09.md` (kap. 3, D-01 až D-12; nečteno) a příkaz ke spuštění přes `python3 -m pytest`. Importuje `asyncio`, `datetime`, `timedelta` a `timezone`, `HAAlertWatcher` z `app.alerting`, `BackendCredentials` z `app.api_client`, z `app.policy` konstanty `CRITICAL_STATES`, `INGEST_FLOW_ALERT_STATES`, `INGEST_NOT_CONFIGURED` a `WARNING_STATES` a funkce `classify_ingest` a `ingest_group_summary` a z `tests.conftest` funkce `envelope`, `patient` a `patient_ops_data`. Konstanta `ODPOJENA_OURA` (tok Oury ve stavu `not_configured`, stáří 40 dní, druh `daily`, `configured` false) nemá vlastní identitu. Bez `pytestmark`. Konfigurace sběru v `admin-dashboard/pyproject.toml` má jen `addopts = "-q -p no:cacheprovider"` a `testpaths = ["tests"]`, žádné nastavení `asyncio`; modul nemá asynchronní případy, jen asynchronní vnořenou funkci helperu.

<a id="symbol-d6f3f5d38f931cb5"></a>
#### `_flow`

**ID:** `SYMBOL-d6f3f5d38f931cb5` · **Umístění:** `47–53` · **Role:** pomocná definice

Vstupy: klíč, stav, stáří v sekundách, druh (výchozí `realtime`) a `configured` (výchozí `None`). Vrátí slovník toku s klíčem, druhem, stavem, stářím, `freshness` rovným stavu, `last_ingest_at` (`None` při stáří `None`, jinak pevně 9. 9. 2026 5:00 UTC) a `configured`. Podle výskytu jména ve zdroji ho používá 7 ze 16 případů modulu (č. 5, 6, 7, 8, 9, 10, 11); dále deklarace modulu na ř. 57.

<a id="symbol-d9ce04684202f1b5"></a>
#### `_sources`

**ID:** `SYMBOL-d9ce04684202f1b5` · **Umístění:** `60–76` · **Role:** pomocná definice

Vstup: seznam toků. Vrátí slovník odpovědí pro náhradního klienta: obálky z `envelope` pro přehled, `system` s toky, modely, `ingest` s jednou položkou na tok (stav `suppressed`, důvod `cohort_below_k`, práh k 5), stav a shadow modelu A, chyby a pacienty (kontrakt `patient-ops-v1`, bez pacientů, nejhorší stav `ok`). Podle výskytu jména ve zdroji ho používají 4 ze 16 případů modulu (č. 6, 7, 8, 9).

<a id="symbol-2504c07e2a1bf38d"></a>
#### `_Clock`

**ID:** `SYMBOL-2504c07e2a1bf38d` · **Umístění:** `79–87` · **Role:** pomocná definice

Nastavitelné hodiny hlídače: začínají na 9. 9. 2026 7:00 UTC, volání vrátí aktuální hodnotu a metoda `advance` ji posune. Podle výskytu jména ve zdroji ho používají 3 ze 16 případů modulu (č. 6, 7, 8); dále helper [`_watcher`](#symbol-e5ce53a4c35c1d13).

<a id="symbol-4cb65fa7115b5d7f"></a>
#### `_Clock.__init__` (metoda)

**ID:** `SYMBOL-4cb65fa7115b5d7f` · **Umístění:** `80–81` · **Role:** pomocná definice · **Vlastník:** [`_Clock`](#symbol-2504c07e2a1bf38d)

Nastaví hodnotu na 9. 9. 2026 7:00 UTC.

<a id="symbol-5821e67b433c1694"></a>
#### `_Clock.__call__` (metoda)

**ID:** `SYMBOL-5821e67b433c1694` · **Umístění:** `83–84` · **Role:** pomocná definice · **Vlastník:** [`_Clock`](#symbol-2504c07e2a1bf38d)

Vrátí aktuální hodnotu hodin.

<a id="symbol-1755d86f9874c2b5"></a>
#### `_Clock.advance` (metoda)

**ID:** `SYMBOL-1755d86f9874c2b5` · **Umístění:** `86–87` · **Role:** pomocná definice · **Vlastník:** [`_Clock`](#symbol-2504c07e2a1bf38d)

Posune hodnotu o `timedelta` sestavenou z pojmenovaných argumentů.

<a id="symbol-e5ce53a4c35c1d13"></a>
#### `_watcher`

**ID:** `SYMBOL-e5ce53a4c35c1d13` · **Umístění:** `90–104` · **Role:** pomocná definice

Vstupy: seznam `sent` a jménem volitelné hodiny. Vytvoří [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) bez klienta, s testovacím jménem a heslem správce, testovací adresou webhooku a testovací adresou dohledu (hodnoty se neopisují), `interval_seconds=1`, `reminder_hours=3`, odesílačem z vnořené funkce [`_watcher.sender`](#symbol-8db973ab65265f14) a hodinami `clock` nebo novými [`_Clock`](#symbol-2504c07e2a1bf38d). Klienta dosadí až volající do `_client`. Podle výskytu jména ve zdroji ho používají 4 ze 16 případů modulu (č. 6, 7, 8, 9).

<a id="symbol-8db973ab65265f14"></a>
#### `_watcher.sender` (vnořená funkce)

**ID:** `SYMBOL-8db973ab65265f14` · **Umístění:** `91–92` · **Role:** pomocná definice · **Vlastník:** [`_watcher`](#symbol-e5ce53a4c35c1d13)

Asynchronní; vstupy: adresa a obsah zprávy. Adresu ignoruje a obsah přidá do seznamu `sent` z uzávěru; nic neodesílá po síti. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_watcher`) na ř. 102.

<a id="symbol-36f0079d464e024c"></a>
#### `_client_for`

**ID:** `SYMBOL-36f0079d464e024c` · **Umístění:** `107–130` · **Role:** pomocná definice

Vstup: slovník odpovědí (v případech z `_sources`). Vrátí instanci lokální třídy [`_client_for._Client`](#symbol-ef8cb725cc3edda7), která napodobuje API klienta dohledu. Podle výskytu jména ve zdroji ho používají 4 ze 16 případů modulu (č. 6, 7, 8, 9).

<a id="symbol-ef8cb725cc3edda7"></a>
#### `_client_for._Client` (vnořená třída)

**ID:** `SYMBOL-ef8cb725cc3edda7` · **Umístění:** `108–128` · **Role:** pomocná definice · **Vlastník:** [`_client_for`](#symbol-36f0079d464e024c)

Lokální třída se třemi metodami: přihlášení, čtení koncových bodů a čtení pacientů; odpovědi bere z uzávěru `payloads`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_client_for`) na ř. 130.

<a id="symbol-5813f8c4b28bc63b"></a>
#### `_client_for._Client.login` (metoda)

**ID:** `SYMBOL-5813f8c4b28bc63b` · **Umístění:** `109–110` · **Role:** pomocná definice · **Vlastník:** [`_client_for._Client`](#symbol-ef8cb725cc3edda7)

Argumenty ignoruje a vrátí [`BackendCredentials`](../dohled/api-klient.md#symbol-8f4e75f4b2648346) se dvěma testovacími tokenovými řetězci (hodnoty se neopisují).

<a id="symbol-6acd249cf89dcff3"></a>
#### `_client_for._Client.get` (metoda)

**ID:** `SYMBOL-6acd249cf89dcff3` · **Umístění:** `112–125` · **Role:** pomocná definice · **Vlastník:** [`_client_for._Client`](#symbol-ef8cb725cc3edda7)

Vstupy: koncový bod, token a jménem okno. Ze slovníku s 8 klíči vrátí odpověď pro `/overview`, `/system`, `/models`, `/system/ingest-health`, `/model-a/status`, `/model-a/shadow` a `/errors/top` z uzávěru `payloads` a pro `/accounts-consents` pevnou odpověď se stavem `ok` a prázdnými daty. Jiný koncový bod vyvolá `KeyError`; token a okno ignoruje. Podle komentáře (ř. 121–123) hlídač čte i kohortní souhlasy a odpověď bez pole `sber_bez_souhlasu` znamená starší backend.

<a id="symbol-9aa4984ea1d50e7b"></a>
#### `_client_for._Client.get_patient_ops` (metoda)

**ID:** `SYMBOL-9aa4984ea1d50e7b` · **Umístění:** `127–128` · **Role:** pomocná definice · **Vlastník:** [`_client_for._Client`](#symbol-ef8cb725cc3edda7)

Token ignoruje a vrátí `payloads["patients"]`.

<a id="symbol-01a7f2a0d2089d65"></a>
#### `_radek`

**ID:** `SYMBOL-01a7f2a0d2089d65` · **Umístění:** `282–291` · **Role:** pomocná definice

Vstupy: HTML a kód řádku. Od prvního výskytu kódu (chybějící kód vyvolá `ValueError` z `index`) najde nazpět poslední `<div class="metric-row` a dopředu první `</details>`; když jedno chybí, selže assert se zprávou kódu. Vrátí úsek mezi nimi bez `</details>`. Podle docstringu se tvrzení ověřují na řádku, protože stránka má i jiné řádky se stavem `not_configured`. Stejný prefix podle komentáře modulu 4 této stránky (ř. 86–87) odpovídá i vnitřnímu `<div class="metric-row-name">`; kde výřez skutečně začne, závisí na šabloně, která se zde nečetla. Podle výskytu jména ve zdroji ho používají 3 ze 16 případů modulu (č. 10, 11, 12).

<a id="symbol-0ec0a601766cbe74"></a>
#### `_s_hodinkami`

**ID:** `SYMBOL-0ec0a601766cbe74` · **Umístění:** `339–342` · **Role:** pomocná definice

Vstup: hodnota `has_garmin`. Vezme řádek pacienta z `patient` (conftest, nečteno) s pevným štítkem (hodnota se neopisuje) a do kopie slovníku `app` doplní `has_garmin`. Podle výskytu jména ve zdroji ho používají 4 ze 16 případů modulu (č. 13, 14, 15, 16).

## Modul 3: `test_zaloha_selhala_misto_nevime_2026_09_21.py`

**Zdroj:** `admin-dashboard/tests/test_zaloha_selhala_misto_nevime_2026_09_21.py`

Modul dohledu podle docstringu (21. 9. 2026) hlídá, že doložené selhání kopie zálohy na NAS se ukáže jako „selhala N×“ s důvodem místo „nevíme“, a zároveň že třístavovost zůstane: nula selhání ani chybějící deník nesmí vyrobit červenou a doložené selhání nesmí zůstat šedé. Případy volají [`precti_denik`](../dohled/provozni-potvrzenky.md#symbol-eacd90db12781233) a [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) přímo a [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae) přes helper [`_stav`](#symbol-5688bebeb4c400c9); potvrzenku a deník selhání zapisují helpery [`_potvrzenka`](#symbol-fadb2cd28c5369a0) a [`_denik`](#symbol-5e568b19151d4ff5) do dočasné složky `tmp_path`. Pevný okamžik `TEDKA` je 21. 9. 2026 8:00 UTC. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Používá jen vestavěnou fixture `tmp_path`. Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-516864f03f947adf"></a>
#### 1. Neexistující deník je „nevíme“, ne nula

**ID:** `SYMBOL-516864f03f947adf` · **Funkce:** `73–75` · **Původní název:** `test_denik_ktery_neexistuje_je_NEVIME_a_nikoli_nula`

**Příprava:** Volání [`precti_denik`](../dohled/provozni-potvrzenky.md#symbol-eacd90db12781233) s cestou k neexistujícímu `neni.json` v `tmp_path`.

**Požadovaný assert contract:** `consecutive` výsledku je `None`.

**Meze:** Jiná pole výsledku nekontroluje. Vazba: bez CALC karty (`precti_denik` není mezi `symbol_names` žádné karty ve `vypocty-vyznam.json`).

<a id="symbol-6cedf0417b7b966f"></a>
#### 2. Deník bez cesty je „nevíme“

**ID:** `SYMBOL-6cedf0417b7b966f` · **Funkce:** `78–79` · **Původní název:** `test_denik_bez_cesty_je_NEVIME`

**Příprava:** Volání [`precti_denik`](../dohled/provozni-potvrzenky.md#symbol-eacd90db12781233) s `None`.

**Požadovaný assert contract:** `consecutive` je `None`.

**Meze:** Jiná pole výsledku nekontroluje. Vazba: bez CALC karty (`precti_denik` není mezi `symbol_names` žádné karty ve `vypocty-vyznam.json`).

<a id="symbol-80b5874c9b1a7778"></a>
#### 3. Rozbitý JSON je „nevíme“ a nespadne

**ID:** `SYMBOL-80b5874c9b1a7778` · **Funkce:** `82–85` · **Původní název:** `test_rozbity_json_je_NEVIME_a_nespadne`

**Příprava:** Soubor `rozbity.json` s textem, který není JSON; volání [`precti_denik`](../dohled/provozni-potvrzenky.md#symbol-eacd90db12781233).

**Požadovaný assert contract:** Volání nevyvolá výjimku a `consecutive` je `None`.

**Meze:** Jiná pole výsledku nekontroluje. Vazba: bez CALC karty (`precti_denik` není mezi `symbol_names` žádné karty ve `vypocty-vyznam.json`).

<a id="symbol-d3692c2f9921780b"></a>
#### 4. Deník, který není slovník, je „nevíme“

**ID:** `SYMBOL-d3692c2f9921780b` · **Funkce:** `88–91` · **Původní název:** `test_denik_ktery_neni_slovnik_je_NEVIME`

**Příprava:** Soubor `pole.json` s JSON polem `[1, 2, 3]`; volání [`precti_denik`](../dohled/provozni-potvrzenky.md#symbol-eacd90db12781233).

**Požadovaný assert contract:** `consecutive` je `None`.

**Meze:** Jiná pole výsledku nekontroluje. Vazba: bez CALC karty (`precti_denik` není mezi `symbol_names` žádné karty ve `vypocty-vyznam.json`).

<a id="symbol-b4decd89e9c74b5b"></a>
#### 5. Deník přečte počet i důvod

**ID:** `SYMBOL-b4decd89e9c74b5b` · **Funkce:** `94–97` · **Původní název:** `test_denik_precte_pocet_i_duvod`

**Příprava:** Deník z [`_denik`](#symbol-5e568b19151d4ff5) s `consecutive` 5 a důvodem `nejde založit strukturu`; dvě samostatná volání [`precti_denik`](../dohled/provozni-potvrzenky.md#symbol-eacd90db12781233).

**Požadovaný assert contract:** `consecutive` je 5 a `last_error` je přesně zapsaný důvod.

**Meze:** Jen jedna kombinace hodnot. Vazba: bez CALC karty (`precti_denik` není mezi `symbol_names` žádné karty ve `vypocty-vyznam.json`).

<a id="symbol-64780a08d9702049"></a>
#### 6. Prázdný důvod se nečte jako důvod

**ID:** `SYMBOL-64780a08d9702049` · **Funkce:** `100–103` · **Původní název:** `test_prazdny_duvod_se_necte_jako_duvod`

**Příprava:** Deník z [`_denik`](#symbol-5e568b19151d4ff5) s `consecutive` 2 a prázdným `last_error`; volání [`precti_denik`](../dohled/provozni-potvrzenky.md#symbol-eacd90db12781233).

**Požadovaný assert contract:** `last_error` je `None`.

**Meze:** Hodnotu `consecutive` nekontroluje. Vazba: bez CALC karty (`precti_denik` není mezi `symbol_names` žádné karty ve `vypocty-vyznam.json`).

<a id="symbol-786f0b1482fe285d"></a>
#### 7. Stará potvrzenka a doložené selhání dají `failing`

**ID:** `SYMBOL-786f0b1482fe285d` · **Funkce:** `111–117` · **Původní název:** `test_stara_potvrzenka_plus_selhani_je_failing`

**Příprava:** Potvrzenka z [`_potvrzenka`](#symbol-fadb2cd28c5369a0) stará 120 h, deník z [`_denik`](#symbol-5e568b19151d4ff5) s 5 selháními a důvodem `nejde založit strukturu`; stav z [`_stav`](#symbol-5688bebeb4c400c9) (práh stáří 30 h).

**Požadovaný assert contract:** `reason` je `failing` a `failures_count` je 5.

**Meze:** Stav `state` ani popisek nekontroluje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-c97fa1a9faaba3be"></a>
#### 8. Popisek řekne počet i důvod

**ID:** `SYMBOL-c97fa1a9faaba3be` · **Funkce:** `120–128` · **Původní název:** `test_popisek_rekne_POCET_i_DUVOD`

**Příprava:** Stejná data jako případ 7; stav z [`_stav`](#symbol-5688bebeb4c400c9).

**Požadovaný assert contract:** `reason_label` převedený na text obsahuje `5×` i důvod `nejde založit strukturu`.

**Meze:** Pořadí ani celé znění popisku nekontroluje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-788b52b5c789894d"></a>
#### 9. Popisek nemá nevyplněný zástupný text

**ID:** `SYMBOL-788b52b5c789894d` · **Funkce:** `131–138` · **Původní název:** `test_popisek_nema_nevyplneny_placeholder`

**Příprava:** Potvrzenka z [`_potvrzenka`](#symbol-fadb2cd28c5369a0) stará 120 h, deník z [`_denik`](#symbol-5e568b19151d4ff5) se 3 selháními a důvodem `cíl je read-only`; stav z [`_stav`](#symbol-5688bebeb4c400c9).

**Požadovaný assert contract:** Popisek jako text neobsahuje `{` ani `}`.

**Meze:** Jiné podoby nevyplněného textu než složené závorky nehledá. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-953fd9dddf8879c1"></a>
#### 10. Selhání bez zapsaného důvodu to přizná

**ID:** `SYMBOL-953fd9dddf8879c1` · **Funkce:** `141–146` · **Původní název:** `test_selhani_bez_zapsaneho_duvodu_to_PRIZNA`

**Příprava:** Potvrzenka z [`_potvrzenka`](#symbol-fadb2cd28c5369a0) stará 120 h, deník z [`_denik`](#symbol-5e568b19151d4ff5) se 2 selháními bez důvodu; stav z [`_stav`](#symbol-5688bebeb4c400c9).

**Požadovaný assert contract:** Popisek jako text obsahuje `nezapsal`.

**Meze:** Celé znění popisku nekontroluje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-924eeaf3a03d6716"></a>
#### 11. Nula selhání zůstává `stale` („nevíme“)

**ID:** `SYMBOL-924eeaf3a03d6716` · **Funkce:** `154–159` · **Původní název:** `test_nula_selhani_zustava_NEVIME`

**Příprava:** Potvrzenka z [`_potvrzenka`](#symbol-fadb2cd28c5369a0) stará 120 h, deník z [`_denik`](#symbol-5e568b19151d4ff5) s `consecutive` 0; stav z [`_stav`](#symbol-5688bebeb4c400c9).

**Požadovaný assert contract:** `reason` je `stale`.

**Meze:** Stav `state` nekontroluje (viz případ 14). Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-fe7d18ff5f15614e"></a>
#### 12. Chybějící deník zůstává `stale` („nevíme“)

**ID:** `SYMBOL-fe7d18ff5f15614e` · **Funkce:** `162–165` · **Původní název:** `test_chybejici_denik_zustava_NEVIME`

**Příprava:** Potvrzenka z [`_potvrzenka`](#symbol-fadb2cd28c5369a0) stará 120 h a cesta k neexistujícímu `neni.json` jako deník; stav z [`_stav`](#symbol-5688bebeb4c400c9).

**Požadovaný assert contract:** `reason` je `stale`.

**Meze:** Stav `state` nekontroluje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-812c484b9ff68e5e"></a>
#### 13. Čerstvá potvrzenka přebije deník

**ID:** `SYMBOL-812c484b9ff68e5e` · **Funkce:** `168–178` · **Původní název:** `test_cerstva_potvrzenka_PREBIJI_denik`

**Příprava:** Potvrzenka z [`_potvrzenka`](#symbol-fadb2cd28c5369a0) stará 1 h, deník z [`_denik`](#symbol-5e568b19151d4ff5) s 5 selháními a důvodem `stará chyba`; stav z [`_stav`](#symbol-5688bebeb4c400c9).

**Požadovaný assert contract:** `state` je `STATE_OK` a `reason` je `fresh`.

**Meze:** Jen jedna kombinace stáří a počtu. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-e918cdffe0ae0eaa"></a>
#### 14. Závažnost staré potvrzenky je chyba (ověřená jen pro deník s nulou)

**ID:** `SYMBOL-e918cdffe0ae0eaa` · **Funkce:** `181–187` · **Původní název:** `test_zavaznost_se_NEMENI`

**Příprava:** N-tice dvou deníků z [`_denik`](#symbol-5e568b19151d4ff5) (5 selhání s důvodem `x` a `consecutive` 0); v cyklu se pro každý z nich zapíše potvrzenka z [`_potvrzenka`](#symbol-fadb2cd28c5369a0) stará 120 h a vyhodnotí stav z [`_stav`](#symbol-5688bebeb4c400c9).

**Požadovaný assert contract:** V obou průchodech je `state` rovno `STATE_ERROR`.

**Meze:** Obě volání [`_denik`](#symbol-5e568b19151d4ff5) zapisují do téhož souboru `denik.json` (ř. 53) a n-tice se vyhodnotí celá před cyklem, takže oba průchody čtou až druhý zápis s `consecutive` 0; varianta s pěti selháními se neověří. Název a docstring případu přitom mluví o tom, že se závažnost mezi variantami nemění. Platí kód. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-30c738b3e606c271"></a>
#### 15. Funkce `snapshot` umí přijmout oba deníky

**ID:** `SYMBOL-30c738b3e606c271` · **Funkce:** `195–199` · **Původní název:** `test_snapshot_umi_prijmout_oba_deniky`

**Příprava:** Signatura [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) přes `inspect.signature`.

**Požadovaný assert contract:** Parametry obsahují `nas_copy_failures_path` a `server_backup_failures_path`.

**Meze:** Kontroluje jen přítomnost jmen parametrů, ne jejich použití. Vazba: bez CALC karty (případ kontroluje signaturu nebo zdrojový text, ne výpočet).

<a id="symbol-648650d64e59d29a"></a>
#### 16. Soubor `main.py` předává obě cesty z konfigurace

**ID:** `SYMBOL-648650d64e59d29a` · **Funkce:** `202–207` · **Původní název:** `test_main_predava_obe_cesty_z_konfigurace`

**Příprava:** Text souboru `app/main.py` v kořeni `admin-dashboard` (cesta `parents[1]` od souboru testu) přečtený jako UTF-8.

**Požadovaný assert contract:** Text obsahuje `nas_copy_failures_path=settings.nas_copy_failures_path` i `server_backup_failures_path=settings.server_backup_failures_path`.

**Meze:** Hledá podřetězce v celém souboru, tedy i v komentářích; volání ani běh serveru nezkouší (docstring to říká výslovně). Soubor `main.py` se zde nečetl. Vazba: bez CALC karty (případ kontroluje signaturu nebo zdrojový text, ne výpočet).

<a id="symbol-e4b5a34e4173a158"></a>
#### 17. Funkce `snapshot` propustí deník až do výsledku

**ID:** `SYMBOL-e4b5a34e4173a158` · **Funkce:** `210–224` · **Původní název:** `test_snapshot_propusti_denik_az_do_vysledku`

**Příprava:** Volání [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) s potvrzenkou kopie na NAS z [`_potvrzenka`](#symbol-fadb2cd28c5369a0) (120 h), neexistujícími cestami `a.json`, `c.json`, `d.json` a `e.json` pro zálohu, zálohu serveru, certifikát a úklid, okamžikem `TEDKA` a deníkem kopie na NAS z [`_denik`](#symbol-5e568b19151d4ff5) (5 selhání s důvodem `nejde založit strukturu`).

**Požadovaný assert contract:** `backup_nas.reason` je `failing` a `backup_nas.reason_label` jako text obsahuje `5×`.

**Meze:** Jiné položky výsledku a deník zálohy serveru nekontroluje. Funkce `snapshot` podle zdroje `admin-dashboard/app/backup_status.py` (ř. 1049) vždy volá [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e); proto i vazba na kartu certifikátu. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-zaloha-selhala-misto-nevime-2026-09-21"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_zaloha_selhala_misto_nevime_2026_09_21.py` · **Umístění:** `1–224` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: „Záloha selhala 5×“ místo „nevíme“ (21. 9. 2026), log `nas-copy.log` (nečteno). Importuje `datetime`, `timedelta`, `timezone`, `inspect`, `json`, `Path` a z `app.backup_status` `STATE_ERROR`, `STATE_OK`, `precti_denik`, `read_status` a `snapshot`. Konstanta `TEDKA` nemá vlastní identitu. Bez `pytestmark`. Konfigurace sběru v `admin-dashboard/pyproject.toml` má jen `addopts = "-q -p no:cacheprovider"` a `testpaths = ["tests"]`, žádné nastavení `asyncio`; modul nemá asynchronní případy.

<a id="symbol-fadb2cd28c5369a0"></a>
#### `_potvrzenka`

**ID:** `SYMBOL-fadb2cd28c5369a0` · **Umístění:** `36–49` · **Role:** pomocná definice

Vstupy: složka a jménem stáří v hodinách. Zapíše do `stav.json` JSON s `finished_at` rovným `TEDKA` minus stáří (formát `%Y-%m-%dT%H:%M:%SZ`), `db_bytes` 12 583 314 B a `uploads_bytes` 4 479 407 B a vrátí cestu. Podle výskytu jména ve zdroji ho používá 9 ze 17 případů modulu (č. 7, 8, 9, 10, 11, 12, 13, 14, 17).

<a id="symbol-5e568b19151d4ff5"></a>
#### `_denik`

**ID:** `SYMBOL-5e568b19151d4ff5` · **Umístění:** `52–55` · **Role:** pomocná definice

Vstupy: složka a libovolná pojmenovaná pole. Zapíše pole jako JSON vždy do téhož souboru `denik.json` a vrátí jeho cestu. Podle výskytu jména ve zdroji ho používá 10 ze 17 případů modulu (č. 5, 6, 7, 8, 9, 10, 11, 13, 14, 17).

<a id="symbol-5688bebeb4c400c9"></a>
#### `_stav`

**ID:** `SYMBOL-5688bebeb4c400c9` · **Umístění:** `58–65` · **Role:** pomocná definice

Vstupy: cesta potvrzenky a cesta deníku (nebo `None`). Vrátí výsledek [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae) s prahem stáří 30 h, okamžikem `TEDKA`, deníkem jako `failures_path` a pevnou cestou logu kopie na NAS. Podle výskytu jména ve zdroji ho používá 8 ze 17 případů modulu (č. 7, 8, 9, 10, 11, 12, 13, 14).

## Modul 4: `test_ztracena_zaloha_nebarvi_platformu_2026_09_09.py`

**Zdroj:** `admin-dashboard/tests/test_ztracena_zaloha_nebarvi_platformu_2026_09_09.py`

Modul dohledu podle docstringu (9. 9. 2026) hlídá, že ztracená záloha CGM (Libre mlčí, Dexcom teče) nedostane na řádku [stránky `/system`](../dohled/system-stranka.md) odznak `status-badge`, protože podle docstringu `dashboard.js` počítá stav celé platformy z odznaků všech řádků; řádek ale nesmí zmizet a má říct, že záloha mlčí. Opačný směr: když mlčí oba CGM zdroje, odznak na řádku zůstává. Odpověď `/system` nastavuje helper [`_set_flow`](#symbol-96caac491f6447c3) z řádků [`_row`](#symbol-6cb4a9ed21dfe92c), řádek Libre vyřízne [`_libre_radek`](#symbol-49b402c60947f721). Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`; ten soubor nepatří do této dávky a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Funkce `envelope` je importovaná ze stejného nečteného souboru. Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-f212eeb9ce8ac795"></a>
#### 1. Ztracená záloha nedostane odznak

**ID:** `SYMBOL-f212eeb9ce8ac795` · **Funkce:** `130–142` · **Původní název:** `test_ztracena_zaloha_nedostane_odznak`

**Příprava:** [`_set_flow`](#symbol-96caac491f6447c3) s `_DEXCOM_TECE_LIBRE_MLCI` (Dexcom `ok` 180 s, Libre `stale` 811,8 h); HTML `/system` z `admin_client`; řádek z [`_libre_radek`](#symbol-49b402c60947f721).

**Požadovaný assert contract:** Řádek Libre neobsahuje `status-badge`.

**Meze:** Odznaky jiných řádků ani souhrnu nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-957fd197da058fe8"></a>
#### 2. Ztracená záloha je pořád vidět a řekne proč

**ID:** `SYMBOL-957fd197da058fe8` · **Funkce:** `145–155` · **Původní název:** `test_ztracena_zaloha_je_porad_videt_a_rekne_proc`

**Příprava:** [`_set_flow`](#symbol-96caac491f6447c3) s `_DEXCOM_TECE_LIBRE_MLCI` (Dexcom `ok` 180 s, Libre `stale` 811,8 h); HTML `/system` z `admin_client`; řádek z [`_libre_radek`](#symbol-49b402c60947f721).

**Požadovaný assert contract:** Řádek obsahuje `záloha mlčí`, `glykémie teče` a `system.ingest[libre]`.

**Meze:** Poslední podmínku splní každý výřez z helperu, protože začíná před kódem řádku a končí za ním. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-23684600cd114010"></a>
#### 3. Když mlčí oba CGM zdroje, odznak zůstává

**ID:** `SYMBOL-23684600cd114010` · **Funkce:** `160–177` · **Původní název:** `test_kdyz_mlci_OBA_CGM_zdroje_odznak_zustava`

**Příprava:** [`_set_flow`](#symbol-96caac491f6447c3) s `_OBA_CGM_MLCI` (Dexcom `stale` 2 h, Libre `stale` 811,8 h); HTML `/system` z `admin_client`; řádek z [`_libre_radek`](#symbol-49b402c60947f721).

**Požadovaný assert contract:** Řádek Libre obsahuje `status-badge` a neobsahuje `záloha mlčí`.

**Meze:** Druh ani text odznaku nekontroluje. Že `cgm_backup_lost` je v této situaci prázdné, uvádí jen docstring; pravidlo případ nevolá. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-80e0ed17ff410d11"></a>
#### 4. Stránka dál ukazuje kód řádku Dexcomu a „naposledy před 3 min“

**ID:** `SYMBOL-80e0ed17ff410d11` · **Funkce:** `180–185` · **Původní název:** `test_zdravy_zdroj_se_chova_jako_dosud`

**Příprava:** [`_set_flow`](#symbol-96caac491f6447c3) s `_DEXCOM_TECE_LIBRE_MLCI` (Dexcom `ok` 180 s, Libre `stale` 811,8 h); HTML `/system` z `admin_client`.

**Požadovaný assert contract:** HTML obsahuje `system.ingest[dexcom]` a `naposledy před 3 min`.

**Meze:** Hledá v celé stránce, ne v řádku Dexcomu; odznak Dexcomu nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-ztracena-zaloha-nebarvi-platformu-2026-09-09"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_ztracena_zaloha_nebarvi_platformu_2026_09_09.py` · **Umístění:** `1–185` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: událost z 9. 9. 2026, odkazy na `docs/CLAUDE-KNOWLEDGE-GOTCHAS.md` a `tests/test_cgm_jako_skupina_2026_09_07.py` (nečteno) a příkaz ke spuštění. Importuje `re` a z `tests.conftest` funkci `envelope`. Konstanty `_DEXCOM_TECE_LIBRE_MLCI` (Dexcom `ok` 180 s, Libre `stale` 2 922 480 s, tj. 811,8 h), `_OBA_CGM_MLCI` (Dexcom `stale` 7 200 s, Libre `stale` 2 922 480 s) a regulární výraz `_ROW_RE` (začátek `<div class="metric-row` následovaný uvozovkou nebo mezerou a `state-`) nemají vlastní identitu. Bez `pytestmark`. Konfigurace sběru v `admin-dashboard/pyproject.toml` má jen `addopts = "-q -p no:cacheprovider"` a `testpaths = ["tests"]`, žádné nastavení `asyncio`; modul nemá asynchronní případy.

<a id="symbol-6cb4a9ed21dfe92c"></a>
#### `_row`

**ID:** `SYMBOL-6cb4a9ed21dfe92c` · **Umístění:** `54–62` · **Role:** pomocná definice

Vstupy: klíč, stav, stáří v sekundách a druh (výchozí `realtime`). Vrátí slovník řádku toku s `freshness` `stale` pro stav `stale`, jinak `fresh`, a pevným `last_ingest_at` 6. 8. 2026 5:00 UTC. Podle výskytu jména ve zdroji ho žádný ze 4 případů modulu nevolá přímo; používají ho deklarace modulu na ř. 73, 74, 79, 80.

<a id="symbol-96caac491f6447c3"></a>
#### `_set_flow`

**ID:** `SYMBOL-96caac491f6447c3` · **Umístění:** `65–68` · **Role:** pomocná definice

Vstupy: `fake_api` a řádky. Nastaví `fake_api.responses["/system"]` na obálku `envelope` se stavem `ok`, čerstvostí `fresh` a daty `ingest`. Podle výskytu jména ve zdroji ho používají všechny 4 případy modulu.

<a id="symbol-49b402c60947f721"></a>
#### `_libre_radek`

**ID:** `SYMBOL-49b402c60947f721` · **Umístění:** `94–125` · **Role:** pomocná definice

Vstup: HTML. Ověří, že HTML obsahuje `system.ingest[libre]` (jinak selže assert), najde poslední začátek řádku podle `_ROW_RE` před prvním výskytem kódu a první `<details class="metric-help"` za ním (jinak selže assert se zprávou o změněné šabloně) a vrátí úsek mezi nimi. Docstring popisuje dva dřívější pokusy o výřez, které zasáhly cizí odznak. Podle výskytu jména ve zdroji ho používají 3 ze 4 případů modulu (č. 1, 2, 3).

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce, vnořená třída a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy ani jiné anonymní callbacky tyto čtyři moduly nemají.


## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „žádný řádek“ nebo „dnes spadne“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Případy nad stránkami hledají řetězce v HTML celé stránky nebo v textovém výřezu řádku; pořadí a umístění ověřují jen tam, kde to výslovně uvádějí. Odkazy na helpery na této stránce build ověřuje strojově: případ nebo helper odkazuje jen na definici, kterou ve svém těle (včetně dekorátorů) opravdu volá.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 72 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, server, databázi ani síť. Fixture a funkce z `admin-dashboard/tests/conftest.py` se nečetly (soubor patří do jiné dávky). Produkční `app/versions.py`, `app/policy.py`, `app/alerting.py`, `app/api_client.py`, `app/main.py`, šablony, `static/styles.css` ani `dashboard.js` se nečetly; v `app/backup_status.py` se jen vyhledaly řádky definic a volání kvůli vazbě na výpočetní kartu. Skript `scripts/check-kompatibilita-apk.py`, test `tests/test_cgm_jako_skupina_2026_09_07.py` a dokumenty zmíněné v docstrinzích se nečetly. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
