# Testy dohledu: poznámky verzí, sundaný práh a anonymizace, příručky 40 a 51, matice R-1, mounty secretů, sběr bez souhlasu, sekce webu, záloha serveru a obnova relace

**Vlastník oblasti:** vývoj / testy dohledového centra (správcovského webu): poznámky matice verzí, sundaný práh k ≥ 5 a anonymizace, příručky 40 a 51, matice R-1, mounty secretů, sběr bez doloženého souhlasu, sekce jen pro čtení, záloha celého serveru a obnova relace.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_server_backup_status_2026_09_02.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Karty kontrol, které commit `700456a50` přesunul do soukromé části testu mimo veřejný kód, zůstávají kvůli stabilním odkazům bez podrobností.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `admin-dashboard/tests/test_poznamky_verzi_2026_09_10.py` | `accd134c5027cfa33dad3093fb53d212efd29dccddfe96432e880f20e3314ef4` | 247 |
| `admin-dashboard/tests/test_prah_sundan_anonymizace_2026_09_18.py` | `961fbe54f875fc7cfd9a2c2e64b2f325d98db8144e178c33f0ecc6bb08c2dc7a` | 447 |
| `admin-dashboard/tests/test_prirucka_40_neni_zastarala_2026_09_11.py` | `46775a2bd26c7dd1e8db03073d0ff8a779d1e84f352641a45e9682c4e214ddb2` | 161 |
| `admin-dashboard/tests/test_prirucka_51_odpovida_rozhodnuti_2026_09_23.py` | `41837e1387de60be077345b392864eab37dba4dec4f051a62f7f0b72e621e62f` | 110 |
| `admin-dashboard/tests/test_r1_matice_2026_10_07.py` | `942c2c0aafbab11a5235332ab2db53814a0b86f5ef39b6cf918dc8c1df7736f4` | 42 |
| `admin-dashboard/tests/test_redeploy_mounts_all_secrets_2026_09_01.py` | `ce436fc170d8d4947dbfbe0c28cc548c1276089d4318d2c04f96e2ebd13ed83c` | 37 |
| `admin-dashboard/tests/test_sber_bez_souhlasu_2026_09_22.py` | `cca9157acc4a1789fa39cf614a8bd401aa37879dcf038f306d4b61812039871e` | 503 |
| `admin-dashboard/tests/test_sections_read_only.py` | `fbe335aaddafbb267146536e089433c69b0c34d066c1ac7e5699194d858dca78` | 639 |
| `admin-dashboard/tests/test_server_backup_status_2026_09_02.py` | `f4d31045d79bbc8b95be9ff35da285bee276cd0a1be970cd7ab0ecd8e8b40e38` | 562 |
| `admin-dashboard/tests/test_session_refresh_2026_08.py` | `1cb539b3c3a9ad693c409b7053a2f1872092ddf1da87cdded503719a0ffe113e` | 227 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Verze dohledu](../dohled/verze.md) · [Hlídač](../dohled/hlidac.md) · [API klient](../dohled/api-klient.md) · [Provozní potvrzenky](../dohled/provozni-potvrzenky.md) · [Hlavní web](../dohled/hlavni-web.md) · [Konfigurace](../dohled/konfigurace.md)

Deset testových modulů dohledového centra (`admin-dashboard/tests/`) ze srpna až října 2026 hlídá vykreslení stránek správcovského webu, rozhodnutí hlídače poplachů, anonymizační síto klienta, čtení potvrzenky zálohy serveru, relaci a obnovu tokenu a soulad dvou příruček a skriptů s rozhodnutím nebo kódem. Dohled podle testů jen čte a zobrazuje; výpočet dávky, IOB ani alarmů aplikace tyto testy nemění. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o dohledu

Testy nedokládají, že dohled v provozu ukazuje pravdivý stav ani že poplachy dorazí. Dokládají jen, co aplikace dohledu, hlídač a čtečka potvrzenek vrátí nad syntetickými daty: náhradním klientem backendu z conftestu nebo z modulu, ručními hodinami a dočasnými soubory. Několik případů čte jako text dokumenty a skripty v repozitáři. Příklady:

- [Modul 1, případ 4](#symbol-c4eb956ce820eb3b): filtr poznámek matice verzí escapuje vše a pustí jen tučné písmo a kód.
- [Modul 2, případ 4](#symbol-6b267ac2121abc83): mlčící Libre při tekoucím Dexcomu poplach o toku dat nevyhlásí.
- [Modul 2, případ 14](#symbol-167363746fa93f8d): anonymizační síto odmítne agregát s klíčem identifikujícím osobu.
- [Modul 3, případ 2](#symbol-d567f83c25bcf1ac): příručka 40 uvádí u každé součásti číslo verze ze zdroje v repozitáři.
- [Modul 4, případ 4](#symbol-2f5e39436d23e6bf): příručka 51 říká, že rozhodnutá realizace offsite záloh je odložená.
- [Modul 6, případ 2](#symbol-7f6e296b203f8d80): každý deklarovaný secret je ve skriptu nasazení zmíněný.
- [Modul 7, případ 9](#symbol-6f2963a3f13e9bc4): po poplachu o sběru bez souhlasu stav „nevíme“ nepošle zprávu o zotavení.
- [Modul 7, případ 11](#symbol-89b29954f0e01864): poplach o souhlasech se nepřipomíná.
- [Modul 8, případ 13](#symbol-04d81adfcda566f7): při zapnuté suppression nevypadne z víceuživatelských řezů číslo.
- [Modul 9, případ 4](#symbol-45212077ecc456f6): nezašifrovaná záloha celého serveru je porucha.
- [Modul 9, případ 17](#symbol-a6315859b41a50e5): poplach o záloze serveru jde až za pacientem, denní zálohou a kopií na NAS.
- [Modul 10, případ 2](#symbol-a7fc0af3e56d370d): neúspěšná obnova tokenu ukončí relaci a pošle správce na přihlášení.

Případy volají produkční funkce dohledu přímo nebo přes vykreslenou stránku; produkční moduly `app/*.py`, šablony, statické skripty, dokumenty příruček ani skripty nasazení a zálohy se zde nečetly (kromě krátkého ověření, že volané symboly existují) a odkazy vedou na přijaté reference produkčních symbolů, kde existují. Tvrzení docstringů o minulých nálezech popisují historii; test je nedokládá.

V souborech je 228 evidovaných identit: 149 terminálních test cases, 66 vlastních pomocných definic (34 definic nejvyšší úrovně včetně fixture a tříd, 20 metod tříd a 12 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 3 vnořené lambdy (1 v případech, 2 v helperech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Čas je v sekundách, hodinách a dnech (stáří potvrzenky v hodinách, prahy 48, 52 a 72 h, okna historie 7, 30, 60 a 90 dní, zpoždění náhradního klienta 0,08 s a limit doby 0,45 s); latence v ms, chyba modelu A (MAE) v mmol/l (v textu stránky `mmol/L`), pokrytí intervalu a podíl čerstvých uživatelů v %, velikosti archivu v bajtech a počty účtů, pacientů, zpráv a souběžných načtení jako počet. Čísla v testech jsou syntetická vstupní data nebo očekávané texty; dokládají, co program podle testu vypíše, nikoli správnost provozu. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md) — stav potvrzenky zálohy celého serveru: čerstvost, šifrování, prázdný archiv, nečitelný obsah, čas z budoucnosti a práh 52 h (modul 9).
- [CALC-DASHBOARD-TREND](../../technika/dohled-prohlizec.md) — okna srovnání historie 7 a 30 dní a směr zlepšení (modul 8).
- [CALC-DASHBOARD-STUDY-PROGRESS](../../technika/dohled-studie.md) — počet zapojených proti náborovému cíli (modul 8).

Případy nad popisky, escapováním, rozhodnutím hlídače, anonymizačním sítem, relací, dokumenty, skripty a zdrojovým textem aplikace karty nemají a uvádějí důvod bez karty; pravidla hlídače poplachů nemají výpočetní kartu. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_poznamky_verzi_2026_09_10.py`

**Zdroj:** `admin-dashboard/tests/test_poznamky_verzi_2026_09_10.py`

Modul dohledu hlídá podle docstringu nález z 10. 9. 2026: poznámky matice verzí v `app/versions.py` jsou psané markdownem a stránka `/patients` je vypisovala jako holý text s hvězdičkami. Podle docstringu se poznámky renderují filtrem [`note_html`](../dohled/verze.md#symbol-a8c2ebb59f107463), který nejdřív escapuje celý vstup a teprve potom převede dva vzory (tučné písmo a kód); do atributu `title` jde [`note_plain`](../dohled/verze.md#symbol-278f46fc93c18bc1). Případy volají oba filtry přímo, pracují s maticemi `APP_COMPATIBILITY`, `BACKEND_COMPATIBILITY` a `WIDGET_COMPATIBILITY` a s [`app_version_verdict`](../dohled/verze.md#symbol-05c738ec42fd5962), nebo čtou vykreslené stránky `/patients` a `/system`. Ze souboru conftestu importuje modul přímo funkce `envelope`, `patient` a `patient_ops_data` (tvar odpovědi `patient-ops-v1`). Seznam `_HOSTILE` obsahuje pět nepřátelských poznámek (značka skriptu, obrázek s atributem události, uvozovka s apostrofem, odkaz se schématem `javascript:` a ampersand), n-tice `_ALLOWED_TAGS` čtyři povolené značky. Příprava závisí na fixture `fake_api` a `admin_client` z `admin-dashboard/tests/conftest.py`. Ten soubor patří dávce W2-46, jejíž reference zatím není přijatá; v tomto balíku byl přečten jen jako kontext. Podle této četby fixture `fake_api` vytváří náhradního klienta backendu `FakeApiClient` s výchozími odpověďmi a `admin_client` je testovací klient nad aplikací dohledu vytvořenou přes [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) s přihlášeným správcem; pevné testovací přihlašovací údaje se zde neopisují. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-df9bb07ee7e8b5ca"></a>
#### 1. Stránka Pacienti nemá doslovné hvězdičky a zvýraznění se vykreslí

**ID:** `SYMBOL-df9bb07ee7e8b5ca` · **Funkce:** `57–80` · **Původní název:** `test_patients_page_has_no_literal_asterisks`

**Příprava:** Fixture `fake_api` a `admin_client`; `fake_api.patient_ops` dostane obálku s jedním pacientem s verzí APK `1.3.1+7` a verzí widgetu `1.26.0`.

**Požadovaný assert contract:** `GET /patients` vrátí 200, text stránky neobsahuje `**` a obsahuje `<strong>` i `class="note-code"`.

**Meze:** Kontroluje celou stránku, ne konkrétní poznámku; neověřuje, že se zvýraznění týká právě poznámky k APK nebo widgetu. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje escapování a zvýraznění poznámek, ne výpočet).

<a id="symbol-5af046dd6479bed8"></a>
#### 2. Stránka Systém nemá doslovné hvězdičky

**ID:** `SYMBOL-5af046dd6479bed8` · **Funkce:** `83–89` · **Původní název:** `test_system_page_has_no_literal_asterisks`

**Příprava:** Fixture `admin_client` s výchozími odpověďmi; `GET /system`.

**Požadovaný assert contract:** Stav 200, text bez `**` a s `<strong>`.

**Meze:** Docstring jmenuje poznámku `WIDGET_SYSTEM_NOTE`; test ji samostatně nevyhledává. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje escapování a zvýraznění poznámek, ne výpočet).

<a id="symbol-479463fabf3ee830"></a>
#### 3. Tooltip poznámky je prostý text

**ID:** `SYMBOL-479463fabf3ee830` · **Funkce:** `92–100` · **Původní název:** `test_tooltip_is_plain_text_without_markers`

**Příprava:** Fixture `fake_api` a `admin_client`; `GET /patients` s výchozí odpovědí (fixture `fake_api` se v těle nepoužije).

**Požadovaný assert contract:** Stránka obsahuje `title="` a neobsahuje `&lt;strong&gt;` ani `&lt;code`.

**Meze:** Že atribut `title` plní právě [`note_plain`](../dohled/verze.md#symbol-278f46fc93c18bc1), test nedokládá; kontroluje jen nepřítomnost escapovaných značek v celém textu stránky. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje escapování a zvýraznění poznámek, ne výpočet).

<a id="symbol-c4eb956ce820eb3b"></a>
#### 4. Filtr poznámek escapuje vše kromě dvou povolených značek

**ID:** `SYMBOL-c4eb956ce820eb3b` · **Funkce:** `115–140` · **Dekorátor:** ř. 114 · **Původní název:** `test_note_html_escapes_everything_first`

**Příprava:** Parametr `hostile` (pět poznámek ze seznamu `_HOSTILE`); [`note_html`](../dohled/verze.md#symbol-a8c2ebb59f107463) vrátí text, z něhož se odstraní čtyři povolené značky z `_ALLOWED_TAGS`.

**Požadovaný assert contract:** Ve zbytku není `<` ani `>`. Když vstup obsahuje `<`, výstup obsahuje `&lt;`; s uvozovkou `&#34;`, s apostrofem `&#39;` a s ampersandem `&amp;`.

**Meze:** Jen těchto pět vstupů; povolené značky se odstraňují jako řetězce bez ohledu na pořadí. Vazba: bez CALC karty (případ kontroluje escapování a zvýraznění poznámek, ne výpočet).

<a id="symbol-3ae9caa5fcfcf5e3"></a>
#### 5. Filtr pustí přesně tučné písmo a kód

**ID:** `SYMBOL-3ae9caa5fcfcf5e3` · **Funkce:** `143–150` · **Původní název:** `test_note_html_lets_through_only_the_two_intended_tags`

**Příprava:** [`note_html`](../dohled/verze.md#symbol-a8c2ebb59f107463) nad vstupem s tučným slovem, slovem v zpětných apostrofech a značkou `<b>`.

**Požadovaný assert contract:** Výstup se přesně rovná řetězci s `<strong>tučně</strong>`, `<code class="note-code">kód</code>` a escapovaným `&lt;b&gt;ne&lt;/b&gt;`.

**Meze:** Docstring tvrdí, že přidání třetí značky (odkaz, obrázek) test shodí; vstup takový vzor neobsahuje, takže by ho test zachytil jen při změně výstupu pro tento vstup. Vazba: bez CALC karty (případ kontroluje escapování a zvýraznění poznámek, ne výpočet).

<a id="symbol-f030882b028e435b"></a>
#### 6. Nepřátelská poznámka zůstane na stránce neškodná

**ID:** `SYMBOL-f030882b028e435b` · **Funkce:** `153–178` · **Původní název:** `test_hostile_note_stays_inert_on_the_rendered_page`

**Příprava:** Fixture `fake_api` a `admin_client`; do `APP_COMPATIBILITY` se dočasně vloží smyšlená verze X.Y.Z s verdiktem `ok` a poznámkou se značkou skriptu, obrázkem s atributem události, uvozovkou a tučným slovem; pacient má verzi APK X.Y.Z+1. Po testu se položka v bloku `finally` odstraní.

**Požadovaný assert contract:** `GET /patients` vrátí 200; stránka neobsahuje syrovou značku skriptu, `<img src=x` ani `onerror="alert(1)"`, obsahuje escapovanou značku skriptu `&lt;script&gt;alert(1)&lt;/script&gt;` a vykreslené `<strong>tučně</strong>`.

**Meze:** Že poznámka prošla i atributem `title`, test samostatně neověřuje. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje escapování a zvýraznění poznámek, ne výpočet).

<a id="symbol-9392e019cdc5dd21"></a>
#### 7. Filtry nevyhodí výjimku ani nad nečekaným typem

**ID:** `SYMBOL-9392e019cdc5dd21` · **Funkce:** `181–186` · **Původní název:** `test_hostile_note_never_breaks_the_render`

**Příprava:** Hodnoty `None`, 3,14, bajty, `object()` a seznam s jedním řetězcem.

**Požadovaný assert contract:** Pro každou hodnotu je `str(note_html(...))` řetězec a `note_plain(...)` vrátí řetězec (bez výjimky).

**Meze:** Obsah výstupu se nekontroluje; jen těchto pět hodnot. Vazba: bez CALC karty (případ kontroluje escapování a zvýraznění poznámek, ne výpočet).

<a id="symbol-02f8a072d9e0e19e"></a>
#### 8. Prostý text odstraní značky markdownu a nic neescapuje

**ID:** `SYMBOL-02f8a072d9e0e19e` · **Funkce:** `189–193` · **Původní název:** `test_note_plain_strips_markers_but_keeps_the_sentence`

**Příprava:** [`note_plain`](../dohled/verze.md#symbol-278f46fc93c18bc1) nad dvěma vstupy.

**Požadovaný assert contract:** Vstup s tučným `Pacienti` a kódem `versions.py` dá `Pacienti → versions.py`; vstup `<b>` vrátí beze změny `<b>`.

**Meze:** Podle komentáře escapování v atributu zajišťuje šablonovací systém Jinja; test to neověřuje. Vazba: bez CALC karty (případ kontroluje escapování a zvýraznění poznámek, ne výpočet).

<a id="symbol-5f1a6ec1d8764b67"></a>
#### 9. Každá poznámka matice má párové značky

**ID:** `SYMBOL-5f1a6ec1d8764b67` · **Funkce:** `211–221` · **Původní název:** `test_every_matrix_note_has_paired_markers`

**Příprava:** Všechny poznámky tří matic přes generátor [`_all_notes`](#symbol-5f2094e0f6d061a2).

**Požadovaný assert contract:** Počet `**` i počet zpětných apostrofů v každé poznámce je sudý.

**Meze:** Sudý počet nedokládá správné spárování (např. pořadí značek). Vazba: bez CALC karty (případ kontroluje escapování a zvýraznění poznámek, ne výpočet).

<a id="symbol-51990bb9254517be"></a>
#### 10. Žádná poznámka matice po vykreslení nemá značky markdownu

**ID:** `SYMBOL-51990bb9254517be` · **Funkce:** `224–232` · **Původní název:** `test_every_matrix_note_renders_without_markers`

**Příprava:** Všechny poznámky z [`_all_notes`](#symbol-5f2094e0f6d061a2); každá se vykreslí přes [`note_html`](../dohled/verze.md#symbol-a8c2ebb59f107463) a [`note_plain`](../dohled/verze.md#symbol-278f46fc93c18bc1).

**Požadovaný assert contract:** Vykreslený HTML text nemá `**` ani zpětný apostrof a prostý text nemá `**`.

**Meze:** Prostý text se na zpětné apostrofy nekontroluje. Vazba: bez CALC karty (případ kontroluje escapování a zvýraznění poznámek, ne výpočet).

<a id="symbol-c4f944fcc256aea4"></a>
#### 11. Poznámky skládané za běhu se vykreslí bez značek

**ID:** `SYMBOL-c4f944fcc256aea4` · **Funkce:** `235–242` · **Původní název:** `test_dynamic_notes_are_rendered_too`

**Příprava:** [`app_version_verdict`](../dohled/verze.md#symbol-05c738ec42fd5962) pro verze `None`, `nesmysl` a smyšlenou X.Y.Z+1; poznámka verdiktu jde přes [`note_html`](../dohled/verze.md#symbol-a8c2ebb59f107463).

**Požadovaný assert contract:** Vykreslená poznámka nemá `**` ani zpětný apostrof.

**Meze:** Docstring zmiňuje i starou zprávu z hodinek; test volá jen verdikt verze aplikace pro tři vstupy. Vazba: bez CALC karty (případ kontroluje escapování a zvýraznění poznámek, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-poznamky-verzi-2026-09-10"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_poznamky_verzi_2026_09_10.py` · **Umístění:** `1–247` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje nález z 10. 9. 2026 a zvolenou cestu (renderovat, ale ne přes `|safe`). Importuje `pytest`, z `app.versions` tři matice a funkce `app_version_verdict`, `note_html` a `note_plain` a z conftestu `envelope`, `patient` a `patient_ops_data`. Konstanty `_HOSTILE` a `_ALLOWED_TAGS` nemají vlastní identitu.

<a id="symbol-5f2094e0f6d061a2"></a>
#### `_all_notes`

**ID:** `SYMBOL-5f2094e0f6d061a2` · **Umístění:** `201–208` · **Role:** pomocná definice

Generátor bez parametrů: pro každou ze tří matic (`APP_COMPATIBILITY`, `BACKEND_COMPATIBILITY`, `WIDGET_COMPATIBILITY`) a každou její verzi vrací dvojici popisu místa (jméno matice a verze) a textu poznámky `note`. Podle výskytu jména ve zdroji ho používají 2 z 11 případů modulu (č. 9, 10).

## Modul 2: `test_prah_sundan_anonymizace_2026_09_18.py`

**Zdroj:** `admin-dashboard/tests/test_prah_sundan_anonymizace_2026_09_18.py`

Modul dohledu hlídá podle docstringu tři důsledky rozhodnutí majitele z 18. 9. 2026 sundat práh k ≥ 5 a nahradit ho anonymizací: probuzený poplach o toku dat (a brzdu „očekávané zdroje“), popisky, které by při jednom uživateli tvrdily statistiku kohorty, a výchozí stav fixture. Navíc hlídá náhradní ochranu: fail-closed síto [`_assert_aggregate_anonymous`](../dohled/api-klient.md#symbol-8478e5eb276d8172) a hlasitý pruh, když backend ohlásí druhého skutečného pacienta. Případy volají [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) přímo, jeden cyklus [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) nad náhradním klientem, síto a [`DashboardApiClient`](../dohled/api-klient.md#symbol-91a7fceaf1f1edc6) s vlastním transportem, nebo čtou úvodní stránku `/` dohledu. Z conftestu importuje modul přímo `envelope` a `suppressed_k_responses`. Čas hlídače je pevný (18. 9. 2026 7:35 UTC). Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`. Ten soubor patří dávce W2-46, jejíž reference zatím není přijatá; v tomto balíku byl přečten jen jako kontext. Podle této četby fixture `fake_api` vytváří náhradního klienta backendu `FakeApiClient` s výchozími odpověďmi a `admin_client` je testovací klient nad aplikací dohledu vytvořenou přes [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) s přihlášeným správcem; pevné testovací přihlašovací údaje se zde neopisují. Případy jsou synchronní, bez asynchronních funkcí. Dva případy volají asynchronní cyklus hlídače přes `asyncio.run`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-a1c038a23711586a"></a>
#### 1. Bez západky by karta zvonila na mlčící Ouru (dokumentace rizika)

**ID:** `SYMBOL-a1c038a23711586a` · **Funkce:** `64–76` · **Původní název:** `test_probuzena_vetev_bez_zapadky_by_zvonila_na_nepouzivany_zdroj`

**Příprava:** Karta ingestu z [`_kanon`](#symbol-e6ccd41d9aa6ae01) s Dexcomem `ok` a Ourou `stale`; [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) bez parametru `ingest_expected`.

**Požadovaný assert contract:** Výsledek má `ingest_pipeline` rovno `True`.

**Meze:** Podle docstringu jde o zdokumentované riziko, ne o požadované chování; test hlídá, že brzda není zadrátovaná natvrdo. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-22207161f7992c62"></a>
#### 2. Západka umlčí zdroj, ze kterého nic neteče

**ID:** `SYMBOL-22207161f7992c62` · **Funkce:** `79–93` · **Původní název:** `test_zapadka_umlci_zdroj_ze_ktereho_uz_davno_nic_netece`

**Příprava:** Stejná karta; `ingest_expected` je prázdná množina.

**Požadovaný assert contract:** `ingest_pipeline` je `False`.

**Meze:** Podle docstringu odpovídá chování platformní sondy (30denní okno); okno samo test nenastavuje. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-4528cf402080a519"></a>
#### 3. Západka neumlčí očekávaný zdroj

**ID:** `SYMBOL-4528cf402080a519` · **Funkce:** `96–105` · **Původní název:** `test_zapadka_neumlci_zdroj_ktery_ocekavame`

**Příprava:** Stejná karta; `ingest_expected` je množina s `oura`.

**Požadovaný assert contract:** `ingest_pipeline` je `True`.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-6b267ac2121abc83"></a>
#### 4. Mlčící Libre při tekoucím Dexcomu nezvoní

**ID:** `SYMBOL-6b267ac2121abc83` · **Funkce:** `108–121` · **Původní název:** `test_cgm_skupina_prezije_i_se_zapadkou`

**Příprava:** Karta ingestu z [`_kanon`](#symbol-e6ccd41d9aa6ae01) s Dexcomem `ok` a Libre `stale`; `ingest_expected` obsahuje `dexcom` i `libre`.

**Požadovaný assert contract:** `ingest_pipeline` je `False`.

**Meze:** Jen tato dvojice CGM zdrojů. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-3093b43952f69563"></a>
#### 5. Když mlčí oba CGM zdroje, poplach zůstane

**ID:** `SYMBOL-3093b43952f69563` · **Funkce:** `124–133` · **Původní název:** `test_slepota_zvoni_i_se_zapadkou`

**Příprava:** Karta ingestu z [`_kanon`](#symbol-e6ccd41d9aa6ae01) s Dexcomem i Libre `stale`; `ingest_expected` obsahuje oba.

**Požadovaný assert contract:** `ingest_pipeline` je `True`.

**Meze:** Jen tato dvojice zdrojů. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-0e2860a05976516c"></a>
#### 6. Hlídač nepošle poplach na dávno mlčící Ouru

**ID:** `SYMBOL-0e2860a05976516c` · **Funkce:** `195–226` · **Původní název:** `test_hlidac_po_sundani_prahu_neposle_smrst_na_nepouzivanou_ouru`

**Příprava:** Hlídač z [`_watcher`](#symbol-658a5ffe7dc93332) se seznamem `sent`; atribut `_client` se přímo nahradí náhradním klientem z [`_client_for`](#symbol-2c7be37730445b15) nad daty z [`_payloads`](#symbol-b6b081643a46ee03) (tok `flow` se dvěma zdroji Dexcom a Oura a kanonická karta se dvěma řádky); jeden cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`. Oura má v toku stáří 60 dní (5 184 000 s), v kartě `pipeline_state` `stale` a nulu čerstvých uživatelů.

**Požadovaný assert contract:** Mezi odeslanými zprávami není žádná s komponentou `ingest_pipeline` a `watcher._critical["ingest_pipeline"]` je `False`.

**Meze:** Podle docstringu jde o 30denní okno sondy; test kontroluje jen výsledek jednoho cyklu a čte soukromý atribut `_critical`. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-288aa0b3dee68f94"></a>
#### 7. Hlídač zvoní na zdroj, ze kterého data tekla a přestala

**ID:** `SYMBOL-288aa0b3dee68f94` · **Funkce:** `229–255` · **Původní název:** `test_hlidac_porad_zvoni_na_zdroj_ze_ktereho_data_tekla_a_prestala`

**Příprava:** Hlídač z [`_watcher`](#symbol-658a5ffe7dc93332) se seznamem `sent`; atribut `_client` se přímo nahradí náhradním klientem z [`_client_for`](#symbol-2c7be37730445b15) nad daty z [`_payloads`](#symbol-b6b081643a46ee03) (tok `flow` se dvěma zdroji Dexcom a Oura a kanonická karta se dvěma řádky); jeden cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`. Oura má v toku stáří 3 dny (259 200 s).

**Požadovaný assert contract:** Odeslané zprávy obsahují aspoň jednu s komponentou `ingest_pipeline` a `watcher._critical["ingest_pipeline"]` je `True`.

**Meze:** Text ani počet zpráv se nekontroluje. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-55e159b28d74b608"></a>
#### 8. Při jednom uživateli stránka netvrdí medián kohorty

**ID:** `SYMBOL-55e159b28d74b608` · **Funkce:** `262–273` · **Původní název:** `test_pri_jednom_uzivateli_nesmi_obrazovka_tvrdit_median_napric_uzivateli`

**Příprava:** Fixture `admin_client` s výchozí odpovědí (podle docstringu jeden stínový uživatel); text `GET /`.

**Požadovaný assert contract:** Text obsahuje `Chyba (jednoho člověka)`, `není medián kohorty` a `Jediný uživatel` a neobsahuje `Medián uživatelských MAE`.

**Meze:** Podmínka s `or` je nadbytečná: první varianta (se symbolem) obsahuje druhou, takže stačí kratší řetězec. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-1709f18f55286aa5"></a>
#### 9. Při kohortě devíti uživatelů zůstane popisek agregátní

**ID:** `SYMBOL-1709f18f55286aa5` · **Funkce:** `276–294` · **Původní název:** `test_pri_vice_uzivatelich_zustava_popisek_agregatni`

**Příprava:** Fixture `admin_client` a `fake_api`; odpověď `/model-a/shadow-aggregate` dostane `active_shadow_users` 9 a blok `anonymization` s velikostí kohorty 9, prahem 5 a `single_subject` `False`.

**Požadovaný assert contract:** Text `GET /` obsahuje `Medián uživatelských MAE` a `Agregát napříč uživateli` a neobsahuje `Chyba (jednoho člověka)`.

**Meze:** Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-09084539ea6a7e15"></a>
#### 10. Jeden pacient: žádný pruh o soukromí

**ID:** `SYMBOL-09084539ea6a7e15` · **Funkce:** `308–312` · **Původní název:** `test_jeden_pacient_zadny_pruh`

**Příprava:** Fixture `admin_client` s výchozí odpovědí; text `GET /`.

**Požadovaný assert contract:** Text neobsahuje `rozhodnutí o soukromí se musí zvážit ZNOVU` ani `Nevíme, kolik je skutečných pacientů`.

**Meze:** Jen nepřítomnost dvou vět. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-7f8463c58138bcd8"></a>
#### 11. Druhý skutečný pacient rozsvítí hlasitý pruh

**ID:** `SYMBOL-7f8463c58138bcd8` · **Funkce:** `315–334` · **Původní název:** `test_druhy_pacient_rozsviti_hlasity_pruh`

**Příprava:** Fixture `admin_client` a `fake_api`; [`_with_review`](#symbol-9f2770e592657ef7) nastaví `review` na `required` a 2 skutečné pacienty, z `privacy` se odstraní tři klíče potvrzení majitele a `review_limit` je 1.

**Požadovaný assert contract:** Text `GET /` obsahuje `Přibyl druhý skutečný pacient`, `privacy.review · required`, `AGGREGATE_K_SUPPRESSION` a `role="alert"`.

**Meze:** Podle docstringu jde o tvar staršího backendu (bez potvrzení majitele); umístění pruhu na stránce se nekontroluje. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-9a46d37212b7f913"></a>
#### 12. Neznámý počet pacientů je třetí stav

**ID:** `SYMBOL-9a46d37212b7f913` · **Funkce:** `337–342` · **Původní název:** `test_neznamy_pocet_pacientu_je_sedy_ne_cerveny`

**Příprava:** Fixture `admin_client` a `fake_api`; [`_with_review`](#symbol-9f2770e592657ef7) s `review` `unknown` a počtem `None`.

**Požadovaný assert contract:** Text obsahuje `Nevíme, kolik je skutečných pacientů` a neobsahuje `Přibyl druhý skutečný pacient`.

**Meze:** Barvu (šedá proti červené) z názvu test nekontroluje. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-5db2ce196cb8c51d"></a>
#### 13. Síto propustí poctivý agregát

**ID:** `SYMBOL-5db2ce196cb8c51d` · **Funkce:** `349–355` · **Původní název:** `test_sito_propusti_poctivy_agregat`

**Příprava:** [`_assert_aggregate_anonymous`](../dohled/api-klient.md#symbol-8478e5eb276d8172) nad agregátem se zdrojem Dexcom (1 připojený uživatel, medián stáří 300 s) a blokem `anonymization` (kohorta 1).

**Požadovaný assert contract:** Volání nevyvolá výjimku.

**Meze:** Výslovný assert test nemá; projde, pokud síto nevyhodí výjimku. Vazba: bez CALC karty (případ kontroluje anonymizační síto nebo skrytí hodnot, ne výpočet).

<a id="symbol-167363746fa93f8d"></a>
#### 14. Síto odmítne klíč identifikující osobu

**ID:** `SYMBOL-167363746fa93f8d` · **Funkce:** `358–370` · **Původní název:** `test_sito_odmitne_klic_ktery_dela_drill_down_na_osobu`

**Příprava:** Tři vstupy: řádek s `user_id`, účet s klíčem `email` (hodnota `None`) a seznam `patients` se syntetickým štítkem.

**Požadovaný assert contract:** Každé volání [`_assert_aggregate_anonymous`](../dohled/api-klient.md#symbol-8478e5eb276d8172) vyvolá [`ApiError`](../dohled/api-klient.md#symbol-0faae466082f33fa) s kódem `aggregate_identifier_leak`; jinak test skončí `AssertionError`.

**Meze:** Jen tyto tři klíče. Vazba: bez CALC karty (případ kontroluje anonymizační síto nebo skrytí hodnot, ne výpočet).

<a id="symbol-9fa4f246acb492bb"></a>
#### 15. Síto chytí e-mail i pod nevinným klíčem

**ID:** `SYMBOL-9fa4f246acb492bb` · **Funkce:** `373–380` · **Původní název:** `test_sito_chytne_i_prejmenovany_klic_podle_hodnoty`

**Příprava:** [`_assert_aggregate_anonymous`](../dohled/api-klient.md#symbol-8478e5eb276d8172) nad slovníkem s klíčem `kdo` a hodnotou ve tvaru e-mailové adresy (syntetická hodnota se neopisuje).

**Požadovaný assert contract:** Vyvolá [`ApiError`](../dohled/api-klient.md#symbol-0faae466082f33fa) s kódem `aggregate_identifier_leak`; jinak `AssertionError`.

**Meze:** Jen jeden tvar hodnoty. Vazba: bez CALC karty (případ kontroluje anonymizační síto nebo skrytí hodnot, ne výpočet).

<a id="symbol-9cf1e2eeb47d7952"></a>
#### 16. Agregát s identifikátorem se nevydá vůbec

**ID:** `SYMBOL-9cf1e2eeb47d7952` · **Funkce:** `383–415` · **Původní název:** `test_agregat_s_identifikatorem_se_vubec_nevykresli`

**Příprava:** [`DashboardApiClient`](../dohled/api-klient.md#symbol-91a7fceaf1f1edc6) se základní adresou testovacího backendu, služebním klíčem, timeoutem 1 s, prahem zastarání 3600 s a transportem [`test_agregat_s_identifikatorem_se_vubec_nevykresli._Transport`](#symbol-1356747b4e28e306), který vrátí 200 a obálku `admin-dashboard-api-v1` se souhlasem obsahujícím `user_id`; [`DashboardApiClient.get`](../dohled/api-klient.md#symbol-79cb7aff4bba0a98) pro `/accounts-consents`.

**Požadovaný assert contract:** Vrácená obálka má `state` `unknown`, `error_code` `aggregate_identifier_leak` a `data` `None`.

**Meze:** Vykreslení stránky test nekontroluje; jde o výsledek klienta. Vazba: bez CALC karty (případ kontroluje anonymizační síto nebo skrytí hodnot, ne výpočet).

<a id="symbol-2787a6dacff00abd"></a>
#### 17. Stránka pacientů a souhrn studie nejsou mezi agregáty síta

**ID:** `SYMBOL-2787a6dacff00abd` · **Funkce:** `418–428` · **Původní název:** `test_patients_rez_sitem_agregatu_neprochazi`

**Příprava:** Import množiny `_AGGREGATE_ENDPOINTS` z `app.api_client`.

**Požadovaný assert contract:** Množina neobsahuje `/patients/ops` ani `/study/summary`.

**Meze:** Kontroluje jen nepřítomnost dvou cest v množině. Vazba: bez CALC karty (případ kontroluje anonymizační síto nebo skrytí hodnot, ne výpočet).

<a id="symbol-b84d11bfcfe5ed25"></a>
#### 18. Varianta se zapnutou suppression zůstává v conftestu

**ID:** `SYMBOL-b84d11bfcfe5ed25` · **Funkce:** `435–447` · **Původní název:** `test_suppressed_varianta_je_porad_testovatelna`

**Příprava:** Funkce `suppressed_k_responses` z conftestu.

**Požadovaný assert contract:** Vrací přesně klíče `/accounts-consents`, `/history/accounts`, `/model-a/shadow-aggregate` a `/system/ingest-health` a každá odpověď má `state` `suppressed`.

**Meze:** Kontroluje pomocnou funkci conftestu, ne vykreslení. Vazba: bez CALC karty (případ kontroluje anonymizační síto nebo skrytí hodnot, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-prah-sundan-anonymizace-2026-09-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_prah_sundan_anonymizace_2026_09_18.py` · **Umístění:** `1–447` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje rozhodnutí majitele z 18. 9. 2026 a body a) až c). Importuje `asyncio`, `datetime`, z `app.alerting` `HAAlertWatcher` a `evaluate_sources`, z `app.api_client` `ApiError`, `BackendCredentials`, `DashboardApiClient` a `_assert_aggregate_anonymous` a z conftestu `envelope` a `suppressed_k_responses`.

<a id="symbol-e6ccd41d9aa6ae01"></a>
#### `_kanon`

**ID:** `SYMBOL-e6ccd41d9aa6ae01` · **Umístění:** `55–61` · **Role:** pomocná definice

Ze zadaných řádků zdrojů (proměnný počet argumentů) složí zdroje pro [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862): obálky `overview` (prázdné `system`), `system` (prázdná data) a `ingest` se seznamem `sources`. Obálky skládá funkce `envelope` z conftestu. Podle výskytu jména ve zdroji ho používá 5 z 18 případů modulu (č. 1, 2, 3, 4, 5).

<a id="symbol-2c7be37730445b15"></a>
#### `_client_for`

**ID:** `SYMBOL-2c7be37730445b15` · **Umístění:** `138–161` · **Role:** pomocná definice

Ze slovníku odpovědí vytvoří instanci lokální třídy [`_client_for._Client`](#symbol-beb20bf447a90cd5) (náhradní klient backendu pro hlídač) a vrátí ji. Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 6, 7).

<a id="symbol-beb20bf447a90cd5"></a>
#### `_client_for._Client` (vnořená třída)

**ID:** `SYMBOL-beb20bf447a90cd5` · **Umístění:** `139–159` · **Role:** pomocná definice · **Vlastník:** [`_client_for`](#symbol-2c7be37730445b15)

Lokální třída náhradního klienta se třemi metodami: přihlášení, čtení obálky podle cesty a čtení pacientů. Data bere ze slovníku `payloads` vlastníka. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_client_for`) na ř. 161.

<a id="symbol-d0487d60ae324a77"></a>
#### `_client_for._Client.login` (metoda)

**ID:** `SYMBOL-d0487d60ae324a77` · **Umístění:** `140–141` · **Role:** pomocná definice · **Vlastník:** [`_client_for._Client`](#symbol-beb20bf447a90cd5)

Přihlášení s parametry `username` a `password` (nepoužité) vrátí [`BackendCredentials`](../dohled/api-klient.md#symbol-8f4e75f4b2648346) se dvěma syntetickými tokeny.

<a id="symbol-83ca6e9e3c510403"></a>
#### `_client_for._Client.get` (metoda)

**ID:** `SYMBOL-83ca6e9e3c510403` · **Umístění:** `143–156` · **Role:** pomocná definice · **Vlastník:** [`_client_for._Client`](#symbol-beb20bf447a90cd5)

Podle cesty vrátí obálku ze slovníku `payloads` pro osm cest (`/overview`, `/system`, `/models`, `/system/ingest-health`, `/model-a/status`, `/model-a/shadow`, `/errors/top` a `/accounts-consents`); jiná cesta skončí `KeyError`. Pro `/accounts-consents` vrací pevně `state` `ok` a prázdná data; podle komentáře z 22. 9. 2026 tím chybí pole `sber_bez_souhlasu`, poplach o souhlasech se nevyhlásí a na ingest to nemá vliv. Parametry `token` a `window` nepoužívá.

<a id="symbol-72d4c18ac0077f8f"></a>
#### `_client_for._Client.get_patient_ops` (metoda)

**ID:** `SYMBOL-72d4c18ac0077f8f` · **Umístění:** `158–159` · **Role:** pomocná definice · **Vlastník:** [`_client_for._Client`](#symbol-beb20bf447a90cd5)

Vrátí obálku `patients` ze slovníku `payloads`; token nepoužívá.

<a id="symbol-b6b081643a46ee03"></a>
#### `_payloads`

**ID:** `SYMBOL-b6b081643a46ee03` · **Umístění:** `164–175` · **Role:** pomocná definice

Z toku `flow` a kanonických řádků `kanon` složí slovník osmi obálek: `overview`, `system` (data `ingest` = `flow`), `models`, `ingest` (`sources` = `kanon`), `model_a`, `shadow`, `errors` a `patients` (kontrakt `patient-ops-v1` bez pacientů, nejhorší stav `ok`). Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 6, 7).

<a id="symbol-658a5ffe7dc93332"></a>
#### `_watcher`

**ID:** `SYMBOL-658a5ffe7dc93332` · **Umístění:** `178–192` · **Role:** pomocná definice

Vytvoří [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) bez klienta (`client=None`), se syntetickými přihlašovacími údaji správce, adresou webhooku a adresou dohledu (hodnoty se neopisují), intervalem 1 s, připomínkou po 3 h, odesílatelem [`_watcher.sender`](#symbol-d4023f68c269277b) a hodinami `now` z lambdy, která vrací 18. 9. 2026 7:35 UTC. Parametr `sent` je seznam, do kterého odesílatel ukládá zprávy. Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 6, 7).

<a id="symbol-d4023f68c269277b"></a>
#### `_watcher.sender` (vnořená funkce)

**ID:** `SYMBOL-d4023f68c269277b` · **Umístění:** `179–180` · **Role:** pomocná definice · **Vlastník:** [`_watcher`](#symbol-658a5ffe7dc93332)

Asynchronní odesílatel s parametry `url` a `payload`: zprávu přidá do seznamu `sent` vlastníka, nic neodesílá. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_watcher`) na ř. 190.

<a id="symbol-9f2770e592657ef7"></a>
#### `_with_review`

**ID:** `SYMBOL-9f2770e592657ef7` · **Umístění:** `301–305` · **Role:** pomocná definice

Ve výchozí odpovědi `/overview` fixture `fake_api` nahradí blok `privacy` kopií s novými hodnotami `review` a `real_patients`; ostatní klíče bloku zachová. Nic nevrací. Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 11, 12).

<a id="symbol-1356747b4e28e306"></a>
#### `test_agregat_s_identifikatorem_se_vubec_nevykresli._Transport` (vnořená třída)

**ID:** `SYMBOL-1356747b4e28e306` · **Umístění:** `391–406` · **Role:** pomocná definice · **Vlastník:** [případ 2.16 `test_agregat_s_identifikatorem_se_vubec_nevykresli`](#symbol-9cf1e2eeb47d7952)

Lokální třída transportu s jedinou metodou `request`; nahrazuje síťový přenos klienta dohledu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 16) na ř. 410.

<a id="symbol-4fc73fbf6ff6947b"></a>
#### `test_agregat_s_identifikatorem_se_vubec_nevykresli._Transport.request` (metoda)

**ID:** `SYMBOL-4fc73fbf6ff6947b` · **Umístění:** `392–406` · **Role:** pomocná definice · **Vlastník:** [`test_agregat_s_identifikatorem_se_vubec_nevykresli._Transport`](#symbol-1356747b4e28e306)

Pro jakýkoli požadavek vrátí [`TransportResponse`](../dohled/api-klient.md#symbol-5a8bc8f5f86a3655) se stavem 200, prázdnými hlavičkami a JSON obálkou (`schema_version` `admin-dashboard-api-v1`, čas vytvoření z případu, `state` `ok`, `freshness` `fresh`), jejíž data obsahují počet účtů 1 a souhlas s klíčem `user_id`. Moduly `json`, `email.message` a `TransportResponse` importuje lokálně; parametry požadavku nepoužívá.

## Modul 3: `test_prirucka_40_neni_zastarala_2026_09_11.py`

**Zdroj:** `admin-dashboard/tests/test_prirucka_40_neni_zastarala_2026_09_11.py`

Modul dohledu hlídá podle docstringu z 11. 9. 2026, že příručka `docs/prirucka/40-VERZE-A-KOMPATIBILITA.md` uvádí v tabulkách „Dnešní hodnota“ (kap. 1) a „V repu / Nasazeno“ (kap. 3.1) aktuální čísla verzí. Čísla bere ze zdrojů v repozitáři: `BACKEND_VERSION` z `backend/build_info.py`, `DASHBOARD_VERSION` z `app.versions`, řádek `version:` z `mobile/pubspec.yaml` a první atribut `version` se třemi čísly z `garmin-widget/GlucoBiteWidget/manifest.xml`. Případy čtou soubory jako text (cesty od kořene repozitáře `_REPO_ROOT`, tedy dvě úrovně nad složkou testů); aplikaci dohledu nespouštějí. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-09d7a6ff65b22ea1"></a>
#### 1. Příručka existuje a má řádky obou tabulek

**ID:** `SYMBOL-09d7a6ff65b22ea1` · **Funkce:** `99–116` · **Původní název:** `test_prirucka_existuje_a_ma_obe_tabulky`

**Příprava:** Cesta `_PRIRUCKA`; pro čtyři popisky (Backend, Dohled, APK, Garmin widget) řádky z [`_radky_zacinajici`](#symbol-ac2a521fff2aa380).

**Požadovaný assert contract:** Soubor existuje a pro každý popisek jsou aspoň 2 řádky tabulky začínající tučným popiskem.

**Meze:** Podle docstringu je to pojistka, aby další případy neprošly nad prázdným seznamem. Neověřuje, že řádky jsou v kap. 1 a 3.1. Vazba: bez CALC karty (případ kontroluje text dokumentu v repozitáři, ne výpočet).

<a id="symbol-d567f83c25bcf1ac"></a>
#### 2. Každý řádek součásti uvádí aktuální verzi

**ID:** `SYMBOL-d567f83c25bcf1ac` · **Funkce:** `128–144` · **Dekorátor:** ř. 119–127 · **Původní název:** `test_prirucka_40_uvadi_aktualni_verzi`

**Příprava:** Parametry `popisek`, `verze` a `kde` (čtyři řádky: Backend z [`_verze_backendu`](#symbol-1764eb66d283beb0), Dohled z `DASHBOARD_VERSION`, APK z [`_verze_apk`](#symbol-76a5afc60cf58ad7) a Garmin widget z [`_verze_widgetu`](#symbol-f8b47afda40bde59)); řádky z [`_radky_zacinajici`](#symbol-ac2a521fff2aa380).

**Požadovaný assert contract:** Každý nalezený řádek s daným popiskem obsahuje číslo verze jako podřetězec; jinak test vypíše zastaralé řádky a zdroj pravdy.

**Meze:** Verze se čtou už při sběru testů (v dekorátoru), takže chybějící zdrojový soubor shodí sběr, ne jen případ. Hledání podřetězcem přijme i řádek s delším číslem se stejným začátkem (např. 1.12.5 uvnitř 1.12.50). Nad prázdným seznamem řádků by případ prošel; to hlídá případ 3.1. Vazba: bez CALC karty (případ kontroluje text dokumentu v repozitáři, ne výpočet).

<a id="symbol-3bda2a3aab0bbc25"></a>
#### 3. Mechanika testu umí najít řádky a smyšlené číslo v nich není

**ID:** `SYMBOL-3bda2a3aab0bbc25` · **Funkce:** `147–161` · **Původní název:** `test_test_by_spadl_kdyby_prirucka_lhala`

**Příprava:** Řádky s popiskem Backend z [`_radky_zacinajici`](#symbol-ac2a521fff2aa380).

**Požadovaný assert contract:** Seznam není prázdný a žádný řádek neobsahuje `99.99.99`.

**Meze:** Neověřuje, že porovnání verzí v případě 3.2 umí selhat; jen že řádky existují a neobsahují smyšlenou verzi. Vazba: bez CALC karty (případ kontroluje text dokumentu v repozitáři, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-prirucka-40-neni-zastarala-2026-09-11"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_prirucka_40_neni_zastarala_2026_09_11.py` · **Umístění:** `1–161` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje dvě dřívější zastarání příručky (4. 9. a 11. 9. 2026), tabulku zdrojů pravdy a pokyn neopravovat test zvýšením čísla. Tvrdí také, že se hlídá „jmenovitě těch pět řádků tabulek“; kód ale hledá řádky pro čtyři popisky, u každého aspoň dva (případ 3.1), a v případu 3.2 kontroluje nalezené řádky bez výjimky, tedy nejméně osm řádků. **Platí kód.** Konstanty `_REPO_ROOT` a `_PRIRUCKA` nemají vlastní identitu.

<a id="symbol-76b6f9d46577b934"></a>
#### `_text`

**ID:** `SYMBOL-76b6f9d46577b934` · **Umístění:** `52–53` · **Role:** pomocná definice

Bez parametrů přečte soubor příručky `_PRIRUCKA` jako UTF-8 a vrátí jeho text. Podle výskytu jména ve zdroji ho žádný z 3 případů modulu nevolá přímo; používá ho helper [`_radky_zacinajici`](#symbol-ac2a521fff2aa380).

<a id="symbol-ac2a521fff2aa380"></a>
#### `_radky_zacinajici`

**ID:** `SYMBOL-ac2a521fff2aa380` · **Umístění:** `56–64` · **Role:** pomocná definice

Pro zadaný popisek vrátí seznam řádků textu z [`_text`](#symbol-76b6f9d46577b934), které začínají buňkou tabulky s tučným popiskem (víceřádkový regulární výraz, popisek escapovaný), ne jen první výskyt. Podle docstringu záměrně celý seznam, protože čísla jsou ve dvou tabulkách. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

<a id="symbol-1764eb66d283beb0"></a>
#### `_verze_backendu`

**ID:** `SYMBOL-1764eb66d283beb0` · **Umístění:** `72–76` · **Role:** pomocná definice

Přečte `backend/build_info.py`, najde řádek přiřazení `BACKEND_VERSION` s řetězcem v uvozovkách a vrátí číslo; když řádek chybí, skončí `AssertionError`. Podle výskytu jména ve zdroji ho používá 1 z 3 případů modulu (č. 2).

<a id="symbol-76a5afc60cf58ad7"></a>
#### `_verze_apk`

**ID:** `SYMBOL-76a5afc60cf58ad7` · **Umístění:** `79–84` · **Role:** pomocná definice

Přečte `mobile/pubspec.yaml` a vrátí celou hodnotu řádku `version:` včetně čísla sestavení za znakem plus; když řádek chybí, skončí `AssertionError`. Podle výskytu jména ve zdroji ho používá 1 z 3 případů modulu (č. 2).

<a id="symbol-f8b47afda40bde59"></a>
#### `_verze_widgetu`

**ID:** `SYMBOL-f8b47afda40bde59` · **Umístění:** `87–93` · **Role:** pomocná definice

Přečte `garmin-widget/GlucoBiteWidget/manifest.xml` a vrátí první hodnotu atributu `version` ve tvaru tří čísel oddělených tečkou; když chybí, skončí `AssertionError`. Podle výskytu jména ve zdroji ho používá 1 z 3 případů modulu (č. 2).

## Modul 4: `test_prirucka_51_odpovida_rozhodnuti_2026_09_23.py`

**Zdroj:** `admin-dashboard/tests/test_prirucka_51_odpovida_rozhodnuti_2026_09_23.py`

Modul dohledu hlídá podle docstringu z 23. 9. 2026, že rozhodovací podklad `docs/prirucka/51-OFFSITE-ZALOHY-NAVRH.md` doporučuje to, co majitel rozhodl (NAS→NAS a šifrovaný cloud, realizace odložena): rozhodnutí stojí v kapitole 4 nahoře, je označené jako odložené a původní varianty nejsou smazané, jen přeznačené. Případy čtou dokument jako text přes vlastní fixture [`text`](#symbol-b8bf95cef18265f0) a [`kapitola_4`](#symbol-f1042218fcf7b0e1) s rozsahem modulu; hledají pevné řetězce. Podle docstringu záměrně nehlídají znění celé kapitoly ani pořadí odstavců. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-b230a16957baa46f"></a>
#### 1. Kapitola 4 začíná rozhodnutím §4.0

**ID:** `SYMBOL-b230a16957baa46f` · **Funkce:** `51–55` · **Původní název:** `test_kapitola_4_zacina_rozhodnutim`

**Příprava:** Fixture [`kapitola_4`](#symbol-f1042218fcf7b0e1).

**Požadovaný assert contract:** Kapitola obsahuje `## 4.0 ·` a ten stojí před `## 4.1 ·`.

**Meze:** Chybí-li `## 4.1 ·`, skončí případ výjimkou `ValueError` z `index`, ne assertem. Vazba: bez CALC karty (případ kontroluje text dokumentu v repozitáři, ne výpočet).

<a id="symbol-aae381bf85894c60"></a>
#### 2. Rozhodnutí obsahuje obě části

**ID:** `SYMBOL-aae381bf85894c60` · **Funkce:** `59–61` · **Dekorátor:** ř. 58 · **Původní název:** `test_rozhodnuti_obsahuje_obe_casti`

**Příprava:** Fixture [`kapitola_4`](#symbol-f1042218fcf7b0e1); parametr `veta` (`NAS→NAS` a `šifrovaný cloud`); výřez §4.0 od `## 4.0 ·` po `## 4.1 ·`.

**Požadovaný assert contract:** Výřez obsahuje danou větu.

**Meze:** Jen výskyt řetězce. Vazba: bez CALC karty (případ kontroluje text dokumentu v repozitáři, ne výpočet).

<a id="symbol-10bedf6dd68cf564"></a>
#### 3. Rozhodnutí je i v hlavičce dokumentu

**ID:** `SYMBOL-10bedf6dd68cf564` · **Funkce:** `64–68` · **Původní název:** `test_rozhodnuti_je_i_v_hlavicce_dokumentu`

**Příprava:** Fixture [`text`](#symbol-b8bf95cef18265f0); hlavička je text před `# 1 · Skutečný dnešní stav`.

**Požadovaný assert contract:** Hlavička obsahuje `ROZHODNUTO 23. 9. 2026` a `NAS→NAS`.

**Meze:** Jen výskyt dvou řetězců. Vazba: bez CALC karty (případ kontroluje text dokumentu v repozitáři, ne výpočet).

<a id="symbol-2f5e39436d23e6bf"></a>
#### 4. Odložení realizace je vidět

**ID:** `SYMBOL-2f5e39436d23e6bf` · **Funkce:** `72–77` · **Původní název:** `test_je_videt_ze_realizace_je_odlozena`

**Příprava:** Fixture [`kapitola_4`](#symbol-f1042218fcf7b0e1); výřez §4.0 od `## 4.0 ·` po `## 4.1 ·`.

**Požadovaný assert contract:** Výřez obsahuje `⏸️`, po převodu na velká písmena `ODLOŽENA` a po převodu na malá písmena `rozhodnuto a zatím se nedělá`.

**Meze:** Jen výskyt řetězců, ne jejich vztah. Vazba: bez CALC karty (případ kontroluje text dokumentu v repozitáři, ne výpočet).

<a id="symbol-00cc84431f935a24"></a>
#### 5. Odložené se netváří jako hotové

**ID:** `SYMBOL-00cc84431f935a24` · **Funkce:** `80–86` · **Původní název:** `test_odlozene_se_netvari_jako_hotove`

**Příprava:** Fixture [`kapitola_4`](#symbol-f1042218fcf7b0e1); výřez §4.0 od `## 4.0 ·` po `## 4.1 ·`.

**Požadovaný assert contract:** Výřez obsahuje `2-2-0`.

**Meze:** Docstring říká, že nikde nesmí být tvrzení „offsite máme“ bez podmínky; test hledá jen řetězec `2-2-0` v §4.0, jiné části dokumentu neprohledává. Vazba: bez CALC karty (případ kontroluje text dokumentu v repozitáři, ne výpočet).

<a id="symbol-13a3602bab01004e"></a>
#### 6. Původní varianty nejsou smazané

**ID:** `SYMBOL-13a3602bab01004e` · **Funkce:** `90–94` · **Původní název:** `test_puvodni_varianty_nejsou_smazane`

**Příprava:** Fixture [`text`](#symbol-b8bf95cef18265f0); čtyři kusy rozboru (nadpisy variant 🅰️, 🅱️, 🅲 a `## 4.3 · Proč ⛔ ne 🅲`).

**Požadovaný assert contract:** Každý kus je v textu dokumentu.

**Meze:** Jen výskyt nadpisů, ne obsah rozboru. Vazba: bez CALC karty (případ kontroluje text dokumentu v repozitáři, ne výpočet).

<a id="symbol-4f3f3e2d5b4b8587"></a>
#### 7. Původní doporučení je přeznačené na zvažovanou variantu

**ID:** `SYMBOL-4f3f3e2d5b4b8587` · **Funkce:** `97–100` · **Původní název:** `test_puvodni_doporuceni_je_preznaceno_na_zvazovanou_variantu`

**Příprava:** Fixture [`kapitola_4`](#symbol-f1042218fcf7b0e1); nadpis §4.1 od `## 4.1 ·` do konce řádku.

**Požadovaný assert contract:** Nadpis po převodu na velká písmena obsahuje `ZVAŽOVANÁ VARIANTA` a obsahuje `už NE doporučení`.

**Meze:** Druhá část podmínky s `or` je nadbytečná: delší varianta se symbolem obsahuje kratší řetězec. Vazba: bez CALC karty (případ kontroluje text dokumentu v repozitáři, ne výpočet).

<a id="symbol-34fed459af7373f7"></a>
#### 8. Starý nadpis „Cíl: A plus B“ v kapitole není

**ID:** `SYMBOL-34fed459af7373f7` · **Funkce:** `103–105` · **Původní název:** `test_cil_A_plus_B_uz_neni_prezentovan_jako_zaver`

**Příprava:** Fixture [`kapitola_4`](#symbol-f1042218fcf7b0e1).

**Požadovaný assert contract:** Kapitola neobsahuje přesný řetězec `## 4.1 · Cíl: 🅰️ **plus** 🅱️`.

**Meze:** Jiná podoba téhož nadpisu by případ nezachytila. Vazba: bez CALC karty (případ kontroluje text dokumentu v repozitáři, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-prirucka-51-odpovida-rozhodnuti-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_prirucka_51_odpovida_rozhodnuti_2026_09_23.py` · **Umístění:** `1–110` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje rozpor dokumentu s rozhodnutím majitele a tři hlídané věci. Importuje `Path` a `pytest`; konstanty `_REPO_ROOT` a `_PRIRUCKA` nemají vlastní identitu.

<a id="symbol-b8bf95cef18265f0"></a>
#### `text`

**ID:** `SYMBOL-b8bf95cef18265f0` · **Umístění:** `39–40` · **Role:** pomocná definice

Fixture s rozsahem modulu: přečte `docs/prirucka/51-OFFSITE-ZALOHY-NAVRH.md` jako UTF-8 a vrátí text. Jménem ji žádá i fixture `kapitola_4`. Jménem nebo přes `usefixtures` ji žádají 2 z 8 případů modulu (č. 3, 6).

<a id="symbol-f1042218fcf7b0e1"></a>
#### `kapitola_4`

**ID:** `SYMBOL-f1042218fcf7b0e1` · **Umístění:** `44–47` · **Role:** pomocná definice

Fixture s rozsahem modulu závislá na [`text`](#symbol-b8bf95cef18265f0): vrátí výřez textu od `# 4 · ⭐ Doporučení` po začátek `# 5 · ⚠️ Dvě pasti`. Chybí-li některý nadpis, skončí `ValueError` už při přípravě fixture. Jménem nebo přes `usefixtures` ji žádá 6 z 8 případů modulu (č. 1, 2, 4, 5, 7, 8).

## Modul 5: `test_r1_matice_2026_10_07.py`

**Zdroj:** `admin-dashboard/tests/test_r1_matice_2026_10_07.py`

Modul dohledu hlídá podle docstringu matici verzí pro vydání R-1 ze 7. 10. 2026: backend 1.37.7 a dohled 1.15.16, APK beze změny 1.24.0. Čte konstanty modulu `app.versions` (`BACKEND_VERSION_EXPECTED`, `DASHBOARD_VERSION`, `CURRENT_APP_VERSION`, `VERDICT_OK`) a položku `1.37.7` matice `BACKEND_COMPATIBILITY`. Podle komentářů z 7. 10. 2026 (V-1) je přesné „teď“ hlídané v `test_u2_matice_2026_10_07.py` (zde nečten); tady jen řádek 1.37.7 a podmínka „ne starší než“. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-bb547d3f0c990f59"></a>
#### 1. Řádek backendu 1.37.7 v matici

**ID:** `SYMBOL-bb547d3f0c990f59` · **Funkce:** `21–32` · **Původní název:** `test_backend_1_37_7_r1_2026_10_07`

**Příprava:** Konstanta `BACKEND_VERSION_EXPECTED` převedená přes [`_verze`](#symbol-eb10122ee0870077); položka `BACKEND_COMPATIBILITY["1.37.7"]`.

**Požadovaný assert contract:** Očekávaná verze backendu je aspoň 1.37.7; položka má verdikt `VERDICT_OK` a poznámka obsahuje `0102`, `BEZ migrace`, `beze změny`, `R-1`, `gb024-v24`, `1.24.0` a `1.15.16`.

**Meze:** Jen výskyt řetězců v poznámce; docstring o výpočtu dávky beze změny test nedokládá jinak než výskytem `beze změny`. Vazba: bez CALC karty (případ kontroluje čísla verzí a poznámku matice, ne výpočet).

<a id="symbol-abe5c9e1c47ca19c"></a>
#### 2. Dohled aspoň 1.15.16 a APK aspoň 1.24.0

**ID:** `SYMBOL-abe5c9e1c47ca19c` · **Funkce:** `35–37` · **Původní název:** `test_dohled_1_15_16_apk_beze_zmeny_2026_10_07`

**Příprava:** Konstanty `DASHBOARD_VERSION` a `CURRENT_APP_VERSION` převedené přes [`_verze`](#symbol-eb10122ee0870077).

**Požadovaný assert contract:** `DASHBOARD_VERSION` je aspoň 1.15.16 a `CURRENT_APP_VERSION` aspoň 1.24.0 (porovnání n-tic celých čísel).

**Meze:** Název říká „APK beze změny“; test kontroluje jen dolní mez, ne rovnost 1.24.0. Vazba: bez CALC karty (případ kontroluje čísla verzí a poznámku matice, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-r1-matice-2026-10-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_r1_matice_2026_10_07.py` · **Umístění:** `1–42` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring shrnuje hlídané údaje vydání R-1. Importuje `app.versions` jako `v` a matici `BACKEND_COMPATIBILITY`.

<a id="symbol-eb10122ee0870077"></a>
#### `_verze`

**ID:** `SYMBOL-eb10122ee0870077` · **Umístění:** `17–18` · **Role:** pomocná definice

Rozdělí text verze podle teček a vrátí n-tici celých čísel; část, která není celé číslo (např. s číslem sestavení za znakem plus), skončí `ValueError`. Podle výskytu jména ve zdroji ho používají oba případy modulu.

## Modul 6: `test_redeploy_mounts_all_secrets_2026_09_01.py`

**Zdroj:** `admin-dashboard/tests/test_redeploy_mounts_all_secrets_2026_09_01.py`

Modul dohledu hlídá podle docstringu nález z 1. 9. 2026: názvy secretů v `app.config._SECRET_NAMES` a mounty ve skriptu `admin-dashboard/deploy/redeploy.sh` se rozešly a dva secrety se do kontejneru nedostaly. Test čte skript staticky jako text (konstanta `REDEPLOY_SCRIPT`), běh nasazení nekontroluje; podle docstringu běh hlídá `test_alerting_channels_2026_09_01.py` (zde nečten). Skript ani konfigurace se zde nečetly. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-7ef84b09292859c8"></a>
#### 1. Skript redeploy.sh existuje

**ID:** `SYMBOL-7ef84b09292859c8` · **Funkce:** `21–22` · **Původní název:** `test_redeploy_script_exists`

**Příprava:** Cesta `REDEPLOY_SCRIPT` (složka `deploy` vedle složky testů).

**Požadovaný assert contract:** Cesta je soubor.

**Meze:** Obsah skriptu se nekontroluje. Vazba: bez CALC karty (případ kontroluje text nasazovacího nebo zálohovacího skriptu, ne výpočet).

<a id="symbol-7f6e296b203f8d80"></a>
#### 2. Každý deklarovaný secret je ve skriptu zmíněný

**ID:** `SYMBOL-7f6e296b203f8d80` · **Funkce:** `25–32` · **Původní název:** `test_every_declared_secret_has_a_mount_reference_in_redeploy`

**Příprava:** Text skriptu `REDEPLOY_SCRIPT` (UTF-8) a množina `_SECRET_NAMES`.

**Požadovaný assert contract:** Seznam jmen, pro která text skriptu neobsahuje lomítko následované jménem, je prázdný; jinak hláška jmenuje chybějící secrety.

**Meze:** Docstring modulu říká, že test hlídá zmínku jako cestu `${SECRET_DIR}/<jméno>`; kód ale hledá jen podřetězec lomítko a jméno kdekoli v textu skriptu (i v komentáři nebo v jiné cestě) a předponu `${SECRET_DIR}` neověřuje. **Platí kód.** Že jde o skutečný mount do kontejneru, test nedokládá. Vazba: bez CALC karty (případ kontroluje text nasazovacího nebo zálohovacího skriptu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-redeploy-mounts-all-secrets-2026-09-01"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_redeploy_mounts_all_secrets_2026_09_01.py` · **Umístění:** `1–37` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje nález z 1. 9. 2026 a účel statického srovnání. Importuje `Path` a `_SECRET_NAMES` z `app.config`; konstanta `REDEPLOY_SCRIPT` nemá vlastní identitu.

## Modul 7: `test_sber_bez_souhlasu_2026_09_22.py`

**Zdroj:** `admin-dashboard/tests/test_sber_bez_souhlasu_2026_09_22.py`

Modul dohledu hlídá podle docstringu z 22. 9. 2026 poplach a dlaždici o sběru dat bez doloženého souhlasu: úlohy backendu se podle docstringu na souhlas ptají, ale záměrně se nezastavují. Zamyká pět pravidel: poplach jen z opravdu spočítaného čísla, hodnota „nevíme“ (`None`) poplach nevyhlásí ani nezruší, poplach se nepřipomíná, zpráva netvrdí, že se sběr vypnul, a poplach o souhlasech nepředběhne pacienta. Většina případů běží jeden nebo více cyklů [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) nad náhradním klientem s hodinami [`_Clock`](#symbol-34c93e020fe1a455); jiné volají [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862), [`pocet_uctu_cesky`](../dohled/hlidac.md#symbol-88c9a7a94590898c) nebo čtou definici zprávy v `ALERTS`, a pět případů čte stránku `/accounts-consents`. Modul má vlastní jednoduchou funkci [`envelope`](#symbol-7c5087d9685510a5) (jen `state`, `data` a další klíče); obálku karty skládá funkce `envelope` z conftestu, kterou lokálně importuje [`_karta`](#symbol-1b6bf90ad2e82ccc). Nadpisy dlaždice jsou v konstantách `NADPIS_POPLACH` (`Sbíráme data bez dokladu o souhlasu`), `NADPIS_OK` (`Každý sběr má doložený souhlas`) a `NADPIS_NEVIME` (`Nevíme, jestli sbíráme se souhlasem`). Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`. Ten soubor patří dávce W2-46, jejíž reference zatím není přijatá; v tomto balíku byl přečten jen jako kontext. Podle této četby fixture `fake_api` vytváří náhradního klienta backendu `FakeApiClient` s výchozími odpověďmi a `admin_client` je testovací klient nad aplikací dohledu vytvořenou přes [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) s přihlášeným správcem; pevné testovací přihlašovací údaje se zde neopisují. Případy jsou synchronní, bez asynchronních funkcí. Asynchronní cyklus hlídače volají přes `asyncio.run`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-29b7c3732d1d37d0"></a>
#### 1. Kladný počet pošle poplach s číslem a rozpadem

**ID:** `SYMBOL-29b7c3732d1d37d0` · **Funkce:** `138–155` · **Původní název:** `test_kladny_pocet_posle_poplach_s_cislem_i_rozpadem`

**Příprava:** Hlídač z [`_watcher`](#symbol-fb5730d098a413ff) nad klientem [`_Client`](#symbol-d75496950046c9a5), jehož `/accounts-consents` vrací obálku z [`envelope`](#symbol-7c5087d9685510a5) s polem `sber_bez_souhlasu` z [`_prehled`](#symbol-742beb27b75d47d1) (2 účty: 1 odvolaný, 1 bez záznamu); jeden cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`; zprávy vybrané přes [`_o_souhlasech`](#symbol-197c93ab7bff717c).

**Požadovaný assert contract:** Je přesně jedna zpráva o souhlasech se závažností `critical`; text obsahuje `2`, po převodu na malá písmena `odvolan` a `chyb` a odkaz zprávy končí `/accounts-consents`.

**Meze:** Číslo se hledá jako podřetězec `2` kdekoli v textu. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-983cfa0412dd662f"></a>
#### 2. Zpráva netvrdí výpadek sběru

**ID:** `SYMBOL-983cfa0412dd662f` · **Funkce:** `158–174` · **Původní název:** `test_zprava_NETVRDI_ze_se_neco_vyplo`

**Příprava:** Hlídač z [`_watcher`](#symbol-fb5730d098a413ff) nad klientem [`_Client`](#symbol-d75496950046c9a5), jehož `/accounts-consents` vrací obálku z [`envelope`](#symbol-7c5087d9685510a5) s polem `sber_bez_souhlasu` z [`_prehled`](#symbol-742beb27b75d47d1) (1 účet bez záznamu); jeden cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`; první z zprávy vybrané přes [`_o_souhlasech`](#symbol-197c93ab7bff717c).

**Požadovaný assert contract:** Text po převodu na malá písmena neobsahuje `zastaven`, `vypnut`, `přestal`, `nesbír` ani `neteče` a obsahuje `běží dál`.

**Meze:** Jen pět zakázaných kmenů slov. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-645ea5883f35a41e"></a>
#### 3. Počet účtů se skloňuje česky

**ID:** `SYMBOL-645ea5883f35a41e` · **Funkce:** `184–188` · **Dekorátor:** ř. 177–183 · **Původní název:** `test_pocet_uctu_se_sklonuje_cesky`

**Příprava:** Parametry `pocet` a `ocekavano` (pět dvojic: 1, 2, 4, 5 a 11); [`pocet_uctu_cesky`](../dohled/hlidac.md#symbol-88c9a7a94590898c) importovaná lokálně.

**Požadovaný assert contract:** Funkce vrátí `1 účet SBÍRÁ`, `2 účty SBÍRAJÍ`, `4 účty SBÍRAJÍ`, `5 účtů SBÍRÁ` a `11 účtů SBÍRÁ`.

**Meze:** Jen těchto pět počtů. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-3f0eb3091cffe238"></a>
#### 4. Zpráva používá správný tvar pro jeden účet

**ID:** `SYMBOL-3f0eb3091cffe238` · **Funkce:** `191–195` · **Původní název:** `test_zprava_pouziva_spravny_tvar`

**Příprava:** Fixture `monkeypatch` (v těle se nepoužije); hlídač z [`_watcher`](#symbol-fb5730d098a413ff) nad klientem [`_Client`](#symbol-d75496950046c9a5), jehož `/accounts-consents` vrací obálku z [`envelope`](#symbol-7c5087d9685510a5) s polem `sber_bez_souhlasu` z [`_prehled`](#symbol-742beb27b75d47d1) (1 účet bez záznamu); jeden cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`.

**Požadovaný assert contract:** Text první zprávy o souhlasech obsahuje `1 účet SBÍRÁ`.

**Meze:** Jen jeden počet. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-09285fdc18694a20"></a>
#### 5. Statický text zprávy netvrdí vypnutí

**ID:** `SYMBOL-09285fdc18694a20` · **Funkce:** `198–204` · **Původní název:** `test_staticky_text_rika_totez_co_dynamicky`

**Příprava:** Definice `ALERTS[CONSENT_COLLECTION_COMPONENT]` (instance [`AlertDefinition`](../dohled/hlidac.md#symbol-2f3ec51dbb2bd3bb)).

**Požadovaný assert contract:** Texty `message`, `reminder` a `recovery` (chybějící jako prázdný řetězec) po převodu na malá písmena neobsahují `vypnut` ani `zastaven` a `path` je `/accounts-consents`.

**Meze:** Název slibuje shodu statického a dynamického textu; test kontroluje jen nepřítomnost dvou kmenů a cestu. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-f00bca4c1a0282ef"></a>
#### 6. Nula po poplachu pošle zotavení

**ID:** `SYMBOL-f00bca4c1a0282ef` · **Funkce:** `211–221` · **Původní název:** `test_nula_po_poplachu_posle_zotaveni`

**Příprava:** Hlídač z [`_watcher`](#symbol-fb5730d098a413ff) nad klientem [`_Client`](#symbol-d75496950046c9a5), jehož `/accounts-consents` vrací obálku z [`envelope`](#symbol-7c5087d9685510a5) s polem `sber_bez_souhlasu` z [`_prehled`](#symbol-742beb27b75d47d1) (2 odvolané); cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`; potom klient vrátí počet 0 a proběhne druhý cyklus.

**Požadovaný assert contract:** Závažnosti zpráv o souhlasech jsou `critical` a `recovery` v tomto pořadí a druhá zpráva obsahuje `doložený`.

**Meze:** Jen tato posloupnost. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-b255fe52ef3218ff"></a>
#### 7. Nula od začátku nepošle nic

**ID:** `SYMBOL-b255fe52ef3218ff` · **Funkce:** `224–229` · **Původní název:** `test_nula_od_zacatku_neposle_nic`

**Příprava:** Hlídač z [`_watcher`](#symbol-fb5730d098a413ff) nad klientem [`_Client`](#symbol-d75496950046c9a5), jehož `/accounts-consents` vrací obálku z [`envelope`](#symbol-7c5087d9685510a5) s polem `sber_bez_souhlasu` z [`_prehled`](#symbol-742beb27b75d47d1) s počtem 0; jeden cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`.

**Požadovaný assert contract:** Žádná zpráva o souhlasech.

**Meze:** Ostatní zprávy se nekontrolují. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-adf4048f50794da4"></a>
#### 8. Stav „nevíme“ poplach nevyhlásí

**ID:** `SYMBOL-adf4048f50794da4` · **Funkce:** `252–255` · **Dekorátor:** ř. 236–251 · **Původní název:** `test_nevime_nevyhlasi_poplach`

**Příprava:** Parametr `ucty` (osm obálek: počet `None`, data bez pole, data `None` se stavem `unknown`, počet 0 se stavem `stale`, stav `suppressed`, `error_code` `source_unavailable`, počet `True` a text místo slovníku); hlídač z [`_watcher`](#symbol-fb5730d098a413ff) nad [`_Client`](#symbol-d75496950046c9a5); jeden cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`.

**Požadovaný assert contract:** Žádná zpráva o souhlasech.

**Meze:** Jen těchto osm tvarů. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-6f2963a3f13e9bc4"></a>
#### 9. Po poplachu „nevíme“ nepošle falešné zotavení

**ID:** `SYMBOL-6f2963a3f13e9bc4` · **Funkce:** `258–280` · **Původní název:** `test_nevime_po_poplachu_NEPOSLE_FALESNE_ZOTAVENI`

**Příprava:** Hlídač z [`_watcher`](#symbol-fb5730d098a413ff) nad klientem [`_Client`](#symbol-d75496950046c9a5), jehož `/accounts-consents` vrací obálku z [`envelope`](#symbol-7c5087d9685510a5) s polem `sber_bez_souhlasu` z [`_prehled`](#symbol-742beb27b75d47d1) (3 bez záznamu) a hodinami [`_Clock`](#symbol-34c93e020fe1a455); cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`; potom počet `None`, posun hodin o 9 h a dva další cykly.

**Požadovaný assert contract:** Po prvním cyklu i na konci jsou zprávy o souhlasech jen `critical`.

**Meze:** Podle docstringu nejdůležitější test souboru; kontroluje jen závažnosti zpráv. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-25f966a919aadbc3"></a>
#### 10. Po „nevíme“ se skutečné zotavení ohlásí

**ID:** `SYMBOL-25f966a919aadbc3` · **Funkce:** `283–294` · **Původní název:** `test_po_nevime_se_skutecne_zotaveni_porad_ohlasi`

**Příprava:** Hlídač z [`_watcher`](#symbol-fb5730d098a413ff) nad klientem [`_Client`](#symbol-d75496950046c9a5), jehož `/accounts-consents` vrací obálku z [`envelope`](#symbol-7c5087d9685510a5) s polem `sber_bez_souhlasu` z [`_prehled`](#symbol-742beb27b75d47d1) (1 bez záznamu); cykly s počtem 1, `None` a 0.

**Požadovaný assert contract:** Závažnosti zpráv o souhlasech jsou `critical` a `recovery`.

**Meze:** Hodiny se neposouvají. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-89b29954f0e01864"></a>
#### 11. Poplach o souhlasech se nepřipomíná

**ID:** `SYMBOL-89b29954f0e01864` · **Funkce:** `301–318` · **Původní název:** `test_poplach_o_souhlasech_NEPRIPOMINA`

**Příprava:** Hlídač z [`_watcher`](#symbol-fb5730d098a413ff) nad klientem [`_Client`](#symbol-d75496950046c9a5), jehož `/accounts-consents` vrací obálku z [`envelope`](#symbol-7c5087d9685510a5) s polem `sber_bez_souhlasu` z [`_prehled`](#symbol-742beb27b75d47d1) (2 odvolané) a hodinami [`_Clock`](#symbol-34c93e020fe1a455); cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run` a potom čtyřikrát posun o 4 h a další cyklus.

**Požadovaný assert contract:** Zprávy o souhlasech jsou jen jedna `critical`.

**Meze:** Interval připomínky hlídače je 3 h (z [`_watcher`](#symbol-fb5730d098a413ff)); podle komentáře je posun o 4 h daleko za ním. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-68c5500717a2b6df"></a>
#### 12. Připomínky záloh nepřestaly

**ID:** `SYMBOL-68c5500717a2b6df` · **Funkce:** `321–342` · **Původní název:** `test_zaloha_pripominat_NEPRESTALA`

**Příprava:** Hlídač z [`_watcher`](#symbol-fb5730d098a413ff) nad [`_Client`](#symbol-d75496950046c9a5) s prázdnými daty a hodinami [`_Clock`](#symbol-34c93e020fe1a455); soukromý atribut `_backup_reader` se nahradí lokální funkcí [`test_zaloha_pripominat_NEPRESTALA.reader`](#symbol-72a74da2e5e28423); cyklus, posun o 4 h a druhý cyklus.

**Požadovaný assert contract:** Závažnosti zpráv s komponentou `backup` jsou `critical` a `reminder`.

**Meze:** Podle docstringu jde o protipól: výjimka bez připomínky nesmí umlčet jiné komponenty; test to ověřuje jen pro zálohu. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-5502d5677a3097b2"></a>
#### 13. Množina bez připomínky obsahuje jen souhlas

**ID:** `SYMBOL-5502d5677a3097b2` · **Funkce:** `345–347` · **Původní název:** `test_v_bez_pripominky_je_jen_souhlas`

**Příprava:** Konstanty `BEZ_PRIPOMINKY` a `CONSENT_COLLECTION_COMPONENT` z `app.policy`.

**Požadovaný assert contract:** `BEZ_PRIPOMINKY` se rovná `frozenset` s jedinou komponentou o souhlasech.

**Meze:** Jen rovnost množin. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-c3c9d06041eec3a8"></a>
#### 14. Pacient jde ve frontě před poplachem o souhlasech

**ID:** `SYMBOL-c3c9d06041eec3a8` · **Funkce:** `354–374` · **Původní název:** `test_pacient_jde_pred_poplachem_o_souhlasech`

**Příprava:** Hlídač z [`_watcher`](#symbol-fb5730d098a413ff) nad klientem [`_Client`](#symbol-d75496950046c9a5), jehož `/accounts-consents` vrací obálku z [`envelope`](#symbol-7c5087d9685510a5) s polem `sber_bez_souhlasu` z [`_prehled`](#symbol-742beb27b75d47d1) (2 odvolané) a jedním kritickým pacientem se syntetickým štítkem a důvodem `heartbeat_stale`; jeden cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`.

**Požadovaný assert contract:** První odeslaná komponenta je `PATIENT_ALERT_PREFIX` se štítkem pacienta a komponenta o souhlasech má index větší než 0.

**Meze:** Pořadí ostatních komponent se nekontroluje. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-d91662e393762dbc"></a>
#### 15. Funkce evaluate_sources o souhlasech nerozhoduje

**ID:** `SYMBOL-d91662e393762dbc` · **Funkce:** `377–383` · **Původní název:** `test_evaluate_sources_o_souhlasech_nerozhoduje`

**Příprava:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) nad zdroji z [`_sources`](#symbol-1cbf17bb80f16e1f) s počtem 5 odvolaných.

**Požadovaný assert contract:** Výsledek neobsahuje klíč `CONSENT_COLLECTION_COMPONENT`.

**Meze:** Docstring říká, že klíč vkládá až [`HAAlertWatcher._apply_consent_collection`](../dohled/hlidac.md#symbol-461c460405769059); test to nevolá, kontroluje jen nepřítomnost klíče. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-d50aa02a40841768"></a>
#### 16. Zpráva neobsahuje identifikátor osoby

**ID:** `SYMBOL-d50aa02a40841768` · **Funkce:** `390–401` · **Původní název:** `test_zprava_neobsahuje_identifikator_osoby`

**Příprava:** Hlídač z [`_watcher`](#symbol-fb5730d098a413ff) nad klientem [`_Client`](#symbol-d75496950046c9a5), jehož `/accounts-consents` vrací obálku z [`envelope`](#symbol-7c5087d9685510a5) s polem `sber_bez_souhlasu` z [`_prehled`](#symbol-742beb27b75d47d1) (2 účty: 1 odvolaný, 1 bez záznamu); jeden cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`.

**Požadovaný assert contract:** Text první zprávy o souhlasech neobsahuje `@`, `P-` ani `user_id`.

**Meze:** Jen tři vzory. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-4935a945510ddab3"></a>
#### 17. Dlaždice ukáže poplach i rozpad

**ID:** `SYMBOL-4935a945510ddab3` · **Funkce:** `434–445` · **Původní název:** `test_dlazdice_ukaze_poplach_i_rozpad`

**Příprava:** Fixture `admin_client` a `fake_api`; odpověď `/accounts-consents` je karta z [`_karta`](#symbol-1b6bf90ad2e82ccc) s polem z [`_prehled`](#symbol-742beb27b75d47d1) (2 účty: 1 odvolaný, 1 bez záznamu, 0 nevíme); text `GET /accounts-consents`.

**Požadovaný assert contract:** Text obsahuje `NADPIS_POPLACH`, `sber_bez_souhlasu.odvolano` a `sber_bez_souhlasu.chybi` a neobsahuje `NADPIS_OK`.

**Meze:** Umístění na stránce se nekontroluje. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-37c694cf24fb8b4f"></a>
#### 18. Dlaždice zezelená až z doložené nuly

**ID:** `SYMBOL-37c694cf24fb8b4f` · **Funkce:** `448–455` · **Původní název:** `test_dlazdice_zezelena_az_z_doloZene_nuly`

**Příprava:** Fixture `admin_client` a `fake_api`; odpověď `/accounts-consents` je karta z [`_karta`](#symbol-1b6bf90ad2e82ccc) s počtem 0 z [`_prehled`](#symbol-742beb27b75d47d1).

**Požadovaný assert contract:** Text obsahuje `NADPIS_OK` a neobsahuje `NADPIS_POPLACH` ani `NADPIS_NEVIME`.

**Meze:** Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-178dd5eab29ec3c6"></a>
#### 19. Dlaždice při „nevíme“ nezezelená

**ID:** `SYMBOL-178dd5eab29ec3c6` · **Funkce:** `459–470` · **Dekorátor:** ř. 458 · **Původní název:** `test_dlazdice_pri_NEVIME_NEZEZELENA`

**Příprava:** Fixture `admin_client` a `fake_api`; odpověď `/accounts-consents` je karta z [`_karta`](#symbol-1b6bf90ad2e82ccc); parametr `prehled` (`None` = karta bez pole, nebo pole z [`_prehled`](#symbol-742beb27b75d47d1) s počtem `None`).

**Požadovaný assert contract:** Text obsahuje `NADPIS_NEVIME` a neobsahuje `NADPIS_OK` ani `NADPIS_POPLACH`.

**Meze:** Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-8142cf766e5e5ea3"></a>
#### 20. Dlaždice nezamění chybějící souhlas a starší znění

**ID:** `SYMBOL-8142cf766e5e5ea3` · **Funkce:** `473–487` · **Původní název:** `test_dlazdice_nezamenuje_dve_ruzne_veci`

**Příprava:** Fixture `admin_client` a `fake_api`; odpověď `/accounts-consents` je karta z [`_karta`](#symbol-1b6bf90ad2e82ccc) s polem z [`_prehled`](#symbol-742beb27b75d47d1) (1 bez záznamu) a blokem `reconsent` (čeká 3, nejdéle 12 dní).

**Požadovaný assert contract:** Text obsahuje `sber_bez_souhlasu.sbira_bez_souhlasu`, `reconsent.ceka` a `NADPIS_POPLACH`.

**Meze:** Docstring chce obě čísla vedle sebe a odlišená; test kontroluje jen výskyt kódů polí. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-e506d1d557f4192c"></a>
#### 21. Hodnota „nevíme“ má vlastní řádek a nepřičítá se k poplachu

**ID:** `SYMBOL-e506d1d557f4192c` · **Funkce:** `490–503` · **Původní název:** `test_nevime_ma_vlastni_radek_a_neni_pricteny_k_poplachu`

**Příprava:** Fixture `admin_client` a `fake_api`; odpověď `/accounts-consents` je karta z [`_karta`](#symbol-1b6bf90ad2e82ccc) s polem z [`_prehled`](#symbol-742beb27b75d47d1) (0 bez souhlasu, 4 nevíme).

**Požadovaný assert contract:** Text obsahuje `sber_bez_souhlasu.nevime` a `Ověření souhlasů není úplné` a neobsahuje `NADPIS_POPLACH` ani `NADPIS_OK`.

**Meze:** Podle komentáře (V5-D, 26. 9. 2026) test dřív požadoval zelený nadpis a tím zakotvil chybu. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-sber-bez-souhlasu-2026-09-22"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_sber_bez_souhlasu_2026_09_22.py` · **Umístění:** `1–503` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje stav sběru bez doloženého souhlasu a pět zamčených pravidel. Importuje `asyncio`, `datetime` a `timedelta`, `pytest`, z `app.alerting` `ALERTS`, `HAAlertWatcher` a `evaluate_sources`, `BackendCredentials` a z `app.policy` `BEZ_PRIPOMINKY`, `CONSENT_COLLECTION_COMPONENT` a `PATIENT_ALERT_PREFIX`. Konstanty `NADPIS_POPLACH`, `NADPIS_OK` a `NADPIS_NEVIME` nemají vlastní identitu.

<a id="symbol-7c5087d9685510a5"></a>
#### `envelope`

**ID:** `SYMBOL-7c5087d9685510a5` · **Umístění:** `41–42` · **Role:** pomocná definice

Vrátí slovník se `state` (výchozí `ok`), `data` (výchozí `None`) a dalšími pojmenovanými klíči (např. `error_code`). Je jednodušší než stejnojmenná funkce conftestu (bez verze schématu a časů). Podle výskytu jména ve zdroji ho používá 13 z 21 případů modulu (č. 1, 2, 4, 6, 7, 8, 9, 10, 11, 12, 14, 15, 16); dále helper [`_sources`](#symbol-1cbf17bb80f16e1f).

<a id="symbol-742beb27b75d47d1"></a>
#### `_prehled`

**ID:** `SYMBOL-742beb27b75d47d1` · **Umístění:** `45–52` · **Role:** pomocná definice

Podle docstringu tvar, který posílá backend (`reconsent_potreba.prehled_pro_dohled`, zde nečten): slovník s počtem `sbira_bez_souhlasu` z prvního parametru a pojmenovanými počty `odvolano`, `chybi` a `nevime` (výchozí 0). Podle výskytu jména ve zdroji ho používá 17 z 21 případů modulu (č. 1, 2, 4, 6, 7, 8, 9, 10, 11, 14, 15, 16, 17, 18, 19, 20, 21).

<a id="symbol-1cbf17bb80f16e1f"></a>
#### `_sources`

**ID:** `SYMBOL-1cbf17bb80f16e1f` · **Umístění:** `55–72` · **Role:** pomocná definice

Zdroje jednoho cyklu: devět obálek z [`envelope`](#symbol-7c5087d9685510a5) (`overview`, `system`, `models`, `ingest`, `model_a`, `shadow`, `errors`, `patients` s kontraktem `patient-ops-v1` a zadanými pacienty, a `accounts` = parametr `ucty`). Podle výskytu jména ve zdroji ho používá 1 z 21 případů modulu (č. 15); dále helper [`_Client`](#symbol-d75496950046c9a5).

<a id="symbol-34c93e020fe1a455"></a>
#### `_Clock`

**ID:** `SYMBOL-34c93e020fe1a455` · **Umístění:** `75–83` · **Role:** pomocná definice

Ruční hodiny pro hlídač: začínají 22. 9. 2026 7:00 UTC, volání instance vrátí aktuální hodnotu a metoda `advance` ji posune. Podle výskytu jména ve zdroji ho používají 3 z 21 případů modulu (č. 9, 11, 12); dále helper [`_watcher`](#symbol-fb5730d098a413ff).

<a id="symbol-66b54622bade1f13"></a>
#### `_Clock.__init__` (metoda)

**ID:** `SYMBOL-66b54622bade1f13` · **Umístění:** `76–77` · **Role:** pomocná definice · **Vlastník:** [`_Clock`](#symbol-34c93e020fe1a455)

Nastaví počáteční čas 22. 9. 2026 7:00 UTC do atributu `value`.

<a id="symbol-b4ef66eee6748cc3"></a>
#### `_Clock.__call__` (metoda)

**ID:** `SYMBOL-b4ef66eee6748cc3` · **Umístění:** `79–80` · **Role:** pomocná definice · **Vlastník:** [`_Clock`](#symbol-34c93e020fe1a455)

Vrátí aktuální `value`; hlídač instanci volá jako `now`.

<a id="symbol-379e3bc76e64769a"></a>
#### `_Clock.advance` (metoda)

**ID:** `SYMBOL-379e3bc76e64769a` · **Umístění:** `82–83` · **Role:** pomocná definice · **Vlastník:** [`_Clock`](#symbol-34c93e020fe1a455)

Posune `value` o `timedelta` z pojmenovaných parametrů (např. hodiny).

<a id="symbol-d75496950046c9a5"></a>
#### `_Client`

**ID:** `SYMBOL-d75496950046c9a5` · **Umístění:** `86–110` · **Role:** pomocná definice

Náhradní klient backendu pro hlídač; podle docstringu se odpověď `ucty` dá mezi cykly přepsat. Podle výskytu jména ve zdroji ho používá 12 z 21 případů modulu (č. 1, 2, 4, 6, 7, 8, 9, 10, 11, 12, 14, 16).

<a id="symbol-4c49ce8a71c61c86"></a>
#### `_Client.__init__` (metoda)

**ID:** `SYMBOL-4c49ce8a71c61c86` · **Umístění:** `89–91` · **Role:** pomocná definice · **Vlastník:** [`_Client`](#symbol-d75496950046c9a5)

Uloží obálku `ucty` a seznam pacientů (výchozí prázdný).

<a id="symbol-9579d53f11ec3a31"></a>
#### `_Client.login` (metoda)

**ID:** `SYMBOL-9579d53f11ec3a31` · **Umístění:** `93–94` · **Role:** pomocná definice · **Vlastník:** [`_Client`](#symbol-d75496950046c9a5)

Parametry přihlášení nepoužije a vrátí [`BackendCredentials`](../dohled/api-klient.md#symbol-8f4e75f4b2648346) se dvěma syntetickými tokeny.

<a id="symbol-3de673ddf8fd1fd2"></a>
#### `_Client.get` (metoda)

**ID:** `SYMBOL-3de673ddf8fd1fd2` · **Umístění:** `96–107` · **Role:** pomocná definice · **Vlastník:** [`_Client`](#symbol-d75496950046c9a5)

Při každém volání složí zdroje přes [`_sources`](#symbol-1cbf17bb80f16e1f) z aktuálních `ucty` a pacientů a podle cesty vrátí jednu z osmi obálek; pro `/accounts-consents` vrací přímo `ucty`. Jiná cesta skončí `KeyError`; token a okno nepoužívá.

<a id="symbol-fb14fcf5456e440b"></a>
#### `_Client.get_patient_ops` (metoda)

**ID:** `SYMBOL-fb14fcf5456e440b` · **Umístění:** `109–110` · **Role:** pomocná definice · **Vlastník:** [`_Client`](#symbol-d75496950046c9a5)

Vrátí obálku `patients` ze zdrojů z [`_sources`](#symbol-1cbf17bb80f16e1f); token nepoužívá.

<a id="symbol-fb5730d098a413ff"></a>
#### `_watcher`

**ID:** `SYMBOL-fb5730d098a413ff` · **Umístění:** `113–127` · **Role:** pomocná definice

Vytvoří [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) nad zadaným klientem se syntetickými přihlašovacími údaji správce, adresou webhooku a adresou dohledu (hodnoty se neopisují), intervalem 1 s, připomínkou po 3 h, odesílatelem [`_watcher.sender`](#symbol-e80f52a99f362083) a hodinami `clock`, nebo novými [`_Clock`](#symbol-34c93e020fe1a455). Podle výskytu jména ve zdroji ho používá 12 z 21 případů modulu (č. 1, 2, 4, 6, 7, 8, 9, 10, 11, 12, 14, 16).

<a id="symbol-e80f52a99f362083"></a>
#### `_watcher.sender` (vnořená funkce)

**ID:** `SYMBOL-e80f52a99f362083` · **Umístění:** `114–115` · **Role:** pomocná definice · **Vlastník:** [`_watcher`](#symbol-fb5730d098a413ff)

Asynchronní odesílatel s parametry `url` a `payload`: zprávu přidá do seznamu `sent` vlastníka, nic neodesílá. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_watcher`) na ř. 125.

<a id="symbol-197c93ab7bff717c"></a>
#### `_o_souhlasech`

**ID:** `SYMBOL-197c93ab7bff717c` · **Umístění:** `130–131` · **Role:** pomocná definice

Ze seznamu odeslaných zpráv vybere ty s komponentou `CONSENT_COLLECTION_COMPONENT`. Podle výskytu jména ve zdroji ho používá 10 z 21 případů modulu (č. 1, 2, 4, 6, 7, 8, 9, 10, 11, 16).

<a id="symbol-72a74da2e5e28423"></a>
#### `test_zaloha_pripominat_NEPRESTALA.reader` (vnořená funkce)

**ID:** `SYMBOL-72a74da2e5e28423` · **Umístění:** `333–334` · **Role:** pomocná definice · **Vlastník:** [případ 7.12 `test_zaloha_pripominat_NEPRESTALA`](#symbol-68c5500717a2b6df)

Lokální funkce bez parametrů nahrazující čtečku záloh hlídače: vrací stav `backup` s `state` `error`, důvodem `stale` a stářím 40 h. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 12) na ř. 336.

<a id="symbol-1b6bf90ad2e82ccc"></a>
#### `_karta`

**ID:** `SYMBOL-1b6bf90ad2e82ccc` · **Umístění:** `417–431` · **Role:** pomocná definice

Podle docstringu karta `/accounts-consents` v podobě, jakou posílá dnešní backend: 2 účty (oba aktivní, 1 správce), jeden účel souhlasu se 1 uděleným a 1 odvolaným, `consent_enforcement` `disabled` a blok `anonymization` (kohorta 2). Pojmenované parametry slovník doplní nebo přepíšou; výsledek zabalí funkce `envelope` z conftestu (importovaná lokálně jako `_env`). Podle výskytu jména ve zdroji ho používá 5 z 21 případů modulu (č. 17, 18, 19, 20, 21).

## Modul 8: `test_sections_read_only.py`

**Zdroj:** `admin-dashboard/tests/test_sections_read_only.py`

Modul dohledu (bez docstringu) hlídá, že sekce správcovského webu jsou jen pro čtení a vykreslují stav podle odpovědí backendu: osm hlavních stránek ze slovníku `SECTIONS` (cesta a nadpis), skrytí hodnot při suppression, karty modelu A, historii a okna 7, 30 a 90 dní, zápatí s IP allowlistem, export grafů na straně prohlížeče, studii a chyby aplikací. Většina případů čte HTML přes fixture `admin_client` po úpravě výchozích odpovědí `fake_api`; jiné čtou jako text statické soubory `app/static/charts.js`, `app/static/dashboard.js`, `app/static/styles.css`, šablony `app/templates/*.html` nebo zdrojové soubory `app/*.py`. Jeden případ volá [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) přímo. Z conftestu importuje modul přímo `suppressed_k_responses`. Vlastní pomocné definice modul nemá. Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`. Ten soubor patří dávce W2-46, jejíž reference zatím není přijatá; v tomto balíku byl přečten jen jako kontext. Podle této četby fixture `fake_api` vytváří náhradního klienta backendu `FakeApiClient` s výchozími odpověďmi a `admin_client` je testovací klient nad aplikací dohledu vytvořenou přes [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) s přihlášeným správcem; pevné testovací přihlašovací údaje se zde neopisují. Fixture `client` podle této četby předává aplikaci nastavení s potvrzením soukromí, IP allowlistem `lan_vpn` a kartou kopie záloh na NAS. Případy jsou synchronní, bez asynchronních funkcí. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-b099b828b9dc44e6"></a>
#### 1. Osm sekcí se vykreslí s nadpisem a značkou serverového API

**ID:** `SYMBOL-b099b828b9dc44e6` · **Funkce:** `22–27` · **Zmrazený rozsah (historie):** `21–26` · **Původní název:** `test_all_sections_render_state_aware`

**Příprava:** Fixture `admin_client`; `GET` pro každou z osmi cest ve `SECTIONS`.

**Požadovaný assert contract:** Každá odpověď má stav 200 a obsahuje svůj nadpis i `SERVER-SIDE API`.

**Meze:** Název slibuje vykreslení podle stavu; test kontroluje jen nadpis a značku. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-2648c515194b0c1f"></a>
#### 2. Při suppression se nezobrazí hodnoty souhlasů

**ID:** `SYMBOL-2648c515194b0c1f` · **Funkce:** `30–44` · **Zmrazený rozsah (historie):** `29–43` · **Původní název:** `test_privacy_suppression_has_no_consent_values`

**Příprava:** Fixture `admin_client` a `fake_api`; odpovědi se aktualizují tvarem se zapnutou suppression z `suppressed_k_responses`; `GET /accounts-consents`.

**Požadovaný assert contract:** Text obsahuje `Skryto kvůli soukromí`, `Backend souhlasy nevydal` a `cohort_below_k` a neobsahuje `granted` ani `revoked`.

**Meze:** Že se nezobrazí žádné číslo, test dokládá jen nepřítomností dvou slov. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje anonymizační síto nebo skrytí hodnot, ne výpočet).

<a id="symbol-2206c4914e076a1e"></a>
#### 3. Bez suppression se souhlasy vydají a stránka řekne, že účet je jeden

**ID:** `SYMBOL-2206c4914e076a1e` · **Funkce:** `47–59` · **Zmrazený rozsah (historie):** `46–58` · **Původní název:** `test_prah_sundan_souhlasy_se_vydaji_a_rikaji_ze_je_uzivatel_jeden`

**Příprava:** Fixture `admin_client` s výchozí odpovědí; `GET /accounts-consents`.

**Požadovaný assert contract:** Text obsahuje `udělené 1 · odvolané 0` a `Aktivní účet je dnes JEDEN`; v části za posledním výskytem `<body` po odstranění entity `&#64;` není znak `@`.

**Meze:** Komentář odkazuje na síto [`_assert_aggregate_anonymous`](../dohled/api-klient.md#symbol-8478e5eb276d8172); test ho nevolá. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje anonymizační síto nebo skrytí hodnot, ne výpočet).

<a id="symbol-b6e4aa6371e10da4"></a>
#### 4. Zastaralý systém se nevykreslí jako v pořádku

**ID:** `SYMBOL-b6e4aa6371e10da4` · **Funkce:** `62–66` · **Zmrazený rozsah (historie):** `61–65` · **Původní název:** `test_stale_system_never_renders_as_ok`

**Příprava:** Fixture `admin_client` s výchozí odpovědí; `GET /system`.

**Požadovaný assert contract:** Text obsahuje `Zastaralé` (s ikonou přesýpacích hodin) a `state · stale` a neobsahuje `state · ok`.

**Meze:** Zastaralý stav dodává výchozí odpověď fixture. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-29a5a82055f80eaa"></a>
#### 5. Systém vykreslí agregovaný stav příjmu dat

**ID:** `SYMBOL-29a5a82055f80eaa` · **Funkce:** `69–84` · **Zmrazený rozsah (historie):** `68–83` · **Původní název:** `test_system_renders_aggregated_ingest_health`

**Příprava:** Fixture `admin_client` a `fake_api`; `/system/ingest-health` má `state` `ok` a jeden zdroj Dexcom (8 připojených, 7 čerstvých, 87,5 %, medián stáří 300 s, p90 900 s, práh čerstvosti 1800 s).

**Požadovaný assert contract:** `GET /system` vrátí 200 a text obsahuje `Dexcom`, `připojeno 8 · čerstvých 87.5 % · medián 300 s` a `sources[dexcom]`.

**Meze:** Procento je v textu s desetinnou tečkou. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-dc08e55ffe99dc39"></a>
#### 6. Stránka nabízí ruční obnovení a nekešuje se

**ID:** `SYMBOL-dc08e55ffe99dc39` · **Funkce:** `87–92` · **Zmrazený rozsah (historie):** `86–91` · **Původní název:** `test_pages_offer_cache_safe_manual_refresh`

**Příprava:** Fixture `admin_client`; `GET /models`.

**Požadovaný assert contract:** Stav 200, text obsahuje atribut `href` s hodnotou `/models` a `Obnovit` a hlavička `cache-control` je `no-store`.

**Meze:** Jen jedna stránka. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-b37c9d0cd4fdaf32"></a>
#### 7. Zápatí hlásí aktivní IP allowlist

**ID:** `SYMBOL-b37c9d0cd4fdaf32` · **Funkce:** `95–98` · **Zmrazený rozsah (historie):** `94–97` · **Původní název:** `test_footer_reports_active_ip_allowlist`

**Příprava:** Fixture `admin_client` (nastavení s allowlistem `lan_vpn`); `GET /`.

**Požadovaný assert contract:** Text obsahuje `IP allowlist: aktivní · LAN + VPN` a neobsahuje `deployment hardening TBD`.

**Meze:** Výsledek závisí na nastavení fixture, ne na skutečné síti. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-a7c8d9d641e067db"></a>
#### 8. Přívětivá metrika zachová kód pole a přístupnou nápovědu

**ID:** `SYMBOL-a7c8d9d641e067db` · **Funkce:** `101–121` · **Zmrazený rozsah (historie):** `100–120` · **Původní název:** `test_friendly_metric_keeps_code_and_accessible_help`

**Příprava:** Fixture `admin_client` a `fake_api`; odpověď `/model-a/shadow-aggregate` má `state` `ok` a souhrn 7 uživatelů, 42 pokusů, 31 spárovaných, medián MAE 0,7 mmol/l, pokrytí intervalu 80 % a p95 latence 12 ms.

**Požadovaný assert contract:** Text `GET /` obsahuje `📏 Medián chyby`, `mae_mmol.median`, `0.7 mmol/L`, `aria-label="Vysvětlení metriky 📏 Medián chyby"`, `Rozkliknout detail Modelu A`, `Rapid-change zatím nemá otagované řádky` a `rapid_change`.

**Meze:** Jen výskyt řetězců. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-ae4827475862b8b4"></a>
#### 9. Detail modelu A vykreslí agregát rapid-change, když ho backend dodá

**ID:** `SYMBOL-ae4827475862b8b4` · **Funkce:** `124–148` · **Zmrazený rozsah (historie):** `123–147` · **Původní název:** `test_model_a_detail_renders_rapid_aggregate_when_backend_supplies_it`

**Příprava:** Fixture `admin_client` a `fake_api`; odpověď `/model-a/shadow-aggregate` má `state` `ok` a blokem `rapid_change` se stavem `ok` (medián MAE 0,6 mmol/l, 7 uživatelů, verze definice `model-a-rapid-change-v1`).

**Požadovaný assert contract:** Text obsahuje `⚡ Rapid MAE — medián`, `rapid_change.mae_mmol.median` a `0.6 mmol/L` a neobsahuje `Rapid-change zatím nemá otagované řádky`.

**Meze:** Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-d3994750cab53847"></a>
#### 10. Vnořená suppression bloku rapid-change nepropustí číslo

**ID:** `SYMBOL-d3994750cab53847` · **Funkce:** `151–170` · **Zmrazený rozsah (historie):** `150–169` · **Původní název:** `test_model_a_detail_respects_nested_rapid_suppression`

**Příprava:** Fixture `admin_client` a `fake_api`; odpověď `/model-a/shadow-aggregate` má `state` `ok`; blok `rapid_change` má `state` `suppressed` s důvodem `cohort_below_k`.

**Požadovaný assert contract:** Text obsahuje `Backend rapid-change řez nevydal` a neobsahuje `rapid_change.mae_mmol.median`.

**Meze:** Podle komentáře se 18. 9. 2026 změnil jen text; že se nezobrazí žádné číslo, test dokládá jen nepřítomností jednoho kódu pole. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje anonymizační síto nebo skrytí hodnot, ne výpočet).

<a id="symbol-59e558cc81577fcd"></a>
#### 11. Historie agregátu vykreslí grafy rapid-change

**ID:** `SYMBOL-59e558cc81577fcd` · **Funkce:** `173–200` · **Zmrazený rozsah (historie):** `172–199` · **Původní název:** `test_aggregate_rapid_history_renders_only_backend_series`

**Příprava:** Fixture `admin_client` a `fake_api`; `/history/model-a-shadow-aggregate` má jeden bod řady (23. 7. 2026) s celkovým blokem a blokem `rapid_change`.

**Požadovaný assert contract:** Text `GET /` obsahuje atributy `id` s hodnotami `shadow-aggregate-history-data`, `rapid-mae-chart`, `rapid-coverage-chart` a `rapid-latency-chart` a řetězec `model-a-rapid-change-v1`.

**Meze:** Název říká „jen řady z backendu“; test kontroluje jen přítomnost prvků a verze definice, ne že graf nedopočítává hodnoty. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-e9f64b4c62c92e3b"></a>
#### 12. Kód grafu změní vnořenou suppression v mezeru

**ID:** `SYMBOL-e9f64b4c62c92e3b` · **Funkce:** `203–208` · **Zmrazený rozsah (historie):** `202–207` · **Původní název:** `test_rapid_chart_code_turns_nested_suppression_into_gap`

**Příprava:** soubor `app/static/charts.js` přečtený jako text.

**Požadovaný assert contract:** Text obsahuje `point[slice].state !== "ok"`, `return null`, `["mae_mmol", "iqr", 0]` a `["mae_mmol", "iqr", 1]`.

**Meze:** Soubor se čte přes `read_text()` bez zadaného kódování (výchozí kódování platformy). Jen výskyt řetězců, ne jejich souvislost v kódu. Vazba: bez CALC karty (případ kontroluje zdrojový text aplikace dohledu, ne výpočet popsaný kartou).

<a id="symbol-04d81adfcda566f7"></a>
#### 13. Při suppression nevypadne z víceuživatelských řezů číslo

**ID:** `SYMBOL-04d81adfcda566f7` · **Funkce:** `211–225` · **Zmrazený rozsah (historie):** `210–224` · **Původní název:** `test_multiuser_sections_fail_closed_under_k_threshold`

**Příprava:** Fixture `admin_client` a `fake_api`; odpovědi se aktualizují tvarem se zapnutou suppression z `suppressed_k_responses`; `GET /` a `GET /system`.

**Požadovaný assert contract:** Úvodní stránka obsahuje `Backend shadow agregát nevydal` a neobsahuje `active_shadow_users`; stránka Systém obsahuje `Neukazujeme to — připojených účtů je míň než 5` a `AGGREGATE_K_SUPPRESSION` a neobsahuje `připojeno None`.

**Meze:** Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje anonymizační síto nebo skrytí hodnot, ne výpočet).

<a id="symbol-1fe72167413e37ac"></a>
#### 14. Pražský čas a automatické obnovení jsou v externím skriptu

**ID:** `SYMBOL-1fe72167413e37ac` · **Funkce:** `228–236` · **Zmrazený rozsah (historie):** `227–235` · **Původní název:** `test_prague_time_and_auto_refresh_are_external_and_accessible`

**Příprava:** Fixture `admin_client`; `GET /provenance` a soubor `app/static/dashboard.js` přečtený jako text.

**Požadovaný assert contract:** Stránka obsahuje `class="js-prague-time"`, `Europe/Prague`, atribut `id` s hodnotou `auto-refresh-toggle` a `/static/dashboard.js`; skript obsahuje `timeZone: zone` a `window.location.reload(), DASHBOARD_POLICY.autoRefreshMs`.

**Meze:** Soubor se čte přes `read_text()` bez zadaného kódování (výchozí kódování platformy). Přístupnost z názvu test samostatně nekontroluje. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje zdrojový text aplikace dohledu, ne výpočet popsaný kartou).

<a id="symbol-d80bcd812ec7b8df"></a>
#### 15. Stavové kódy mají přívětivé odznaky

**ID:** `SYMBOL-d80bcd812ec7b8df` · **Funkce:** `239–242` · **Zmrazený rozsah (historie):** `238–241` · **Původní název:** `test_status_codes_have_friendly_badges`

**Příprava:** Fixture `admin_client`; `GET /system`.

**Požadovaný assert contract:** Text obsahuje `class="status-badge state-stale"` a `aria-label="Stav: Zastaralé"`.

**Meze:** Jen stav `stale` z výchozí odpovědi. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-82dc14a93a641103"></a>
#### 16. Karty modelů používají pole kontraktu a přívětivé popisky

**ID:** `SYMBOL-82dc14a93a641103` · **Funkce:** `245–262` · **Zmrazený rozsah (historie):** `244–261` · **Původní název:** `test_model_cards_use_real_contract_fields_and_friendly_labels`

**Příprava:** Fixture `admin_client` a `fake_api`; `/models` má jeden model `A` (brána `M4`, verdikt `None`, nasazení `active`, bez schválení obsluhy, s ověřeným hashem zdroje).

**Požadovaný assert contract:** Text `GET /models` obsahuje `🤖 Model A`, `model_key · A`, `🚦 Brána vývoje` a `source.hash_verified`.

**Meze:** Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-2e55aaf9eeb9a09e"></a>
#### 17. Přehled vykreslí přívětivé názvy účtů a kódy polí soukromí

**ID:** `SYMBOL-2e55aaf9eeb9a09e` · **Funkce:** `265–293` · **Zmrazený rozsah (historie):** `264–292` · **Původní název:** `test_overview_renders_account_friendly_names_and_privacy_code`

**Příprava:** Fixture `admin_client` a `fake_api`; data `/overview` dostanou počty účtů (6 celkem, 5 aktivních) a blok `privacy` s anonymizací `aggregate_no_identifiers_v1`, 1 skutečným pacientem a `review` `not_required`.

**Požadovaný assert contract:** Text `GET /` obsahuje `👥 Uživatelé celkem`, `accounts.total`, `🔒 Ochrana souhrnů`, `privacy.anonymization.mode`, `🎭 anonymizace (práh sundán)` a `privacy.real_patients`.

**Meze:** Docstring odkazuje na testy `test_privacy_review_*` „níž“ v tomto souboru; žádný případ s takovým jménem modul nemá. **Platí kód.** Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-7985a726894892e8"></a>
#### 18. Přepínač okna historie a skutečná řada

**ID:** `SYMBOL-7985a726894892e8` · **Funkce:** `296–305` · **Zmrazený rozsah (historie):** `295–304` · **Původní název:** `test_history_window_switch_and_real_series_render`

**Příprava:** Fixture `admin_client` a `fake_api`; `/history/model-a-shadow` má jeden bod s `attempt_count` 5; `GET /?window=30d`.

**Požadovaný assert contract:** Stav 200; text obsahuje atribut `href` s hodnotou `/?window=30d` spolu s `aria-current="page"`, atribut `id` s hodnotou `shadow-history-data` a `"attempt_count": 5`.

**Meze:** Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-9815ad42b915372b"></a>
#### 19. Skrytá historie účtů nevydá data grafu

**ID:** `SYMBOL-9815ad42b915372b` · **Funkce:** `308–317` · **Zmrazený rozsah (historie):** `307–316` · **Původní název:** `test_suppressed_account_history_never_emits_chart_data`

**Příprava:** Fixture `admin_client` a `fake_api`; odpovědi se aktualizují tvarem se zapnutou suppression z `suppressed_k_responses`; `GET /accounts-consents`.

**Požadovaný assert contract:** Text obsahuje `Backend historii nevydal` a `history/accounts · cohort_below_k` a nemá atribut `id` s hodnotou `accounts-history-data`.

**Meze:** Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje anonymizační síto nebo skrytí hodnot, ne výpočet).

<a id="symbol-5d157565b3ec668c"></a>
#### 20. Kód grafu zachová chybějící dny jako null

**ID:** `SYMBOL-5d157565b3ec668c` · **Funkce:** `320–323` · **Zmrazený rozsah (historie):** `319–322` · **Původní název:** `test_chart_code_preserves_missing_days_as_null`

**Příprava:** soubor `app/static/charts.js` přečtený jako text.

**Požadovaný assert contract:** Text obsahuje `byDay.has(day) ? byDay.get(day) : null` a `spanGaps: false`.

**Meze:** Soubor se čte přes `read_text()` bez zadaného kódování (výchozí kódování platformy). Jen výskyt řetězců. Vazba: bez CALC karty (případ kontroluje zdrojový text aplikace dohledu, ne výpočet popsaný kartou).

<a id="symbol-421a72efed11f321"></a>
#### 21. Panely změny zachovají směr zlepšení

**ID:** `SYMBOL-421a72efed11f321` · **Funkce:** `326–333` · **Zmrazený rozsah (historie):** `325–332` · **Původní název:** `test_p2_delta_panels_preserve_semantic_directions`

**Příprava:** Fixture `admin_client` a `fake_api`; `/history/model-a-shadow` má jeden bod s `mae_mmol` 1,0; `GET /?window=7d`.

**Požadovaný assert contract:** Text obsahuje `data-trend-key="mae_mmol" data-trend-better="lower"`, `data-trend-key="availability_pct" data-trend-better="higher"` a `nedostatek předchozího okna`.

**Meze:** Výpočet změny v prohlížeči test nespouští; kontroluje jen atributy a náhradní text v HTML. Fixture z `conftest.py` popisuje úvod modulu. Vazba: [CALC-DASHBOARD-TREND](../../technika/dohled-prohlizec.md).

<a id="symbol-57109e8ed7f65c82"></a>
#### 22. Politika upozornění je na jednom místě a pruh platformy existuje

**ID:** `SYMBOL-57109e8ed7f65c82` · **Funkce:** `336–346` · **Zmrazený rozsah (historie):** `335–345` · **Původní název:** `test_p2_alert_policy_is_centralized_and_platform_strip_exists`

**Příprava:** Fixture `admin_client`; `GET /models` a soubor `app/static/dashboard.js` přečtený jako text.

**Požadovaný assert contract:** Stránka má atributy `id` s hodnotami `platform-status` a `dashboard-policy` a `data-alert-label="Model A runtime"`; skript obsahuje `const DASHBOARD_POLICY` právě jednou a dále `criticalStates: new Set(rawPolicy.criticalStates)`, `pairedWindowCriticalMax: rawPolicy.pairedWindowCriticalMax`, `shadowStallCycles: rawPolicy.shadowStallCycles` a `platform.replaceChildren`.

**Meze:** Soubor se čte přes `read_text()` bez zadaného kódování (výchozí kódování platformy). Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje zdrojový text aplikace dohledu, ne výpočet popsaný kartou).

<a id="symbol-db80a26164885abc"></a>
#### 23. Změna za 30 dní používá srovnání nad 60 dny

**ID:** `SYMBOL-db80a26164885abc` · **Funkce:** `349–356` · **Zmrazený rozsah (historie):** `348–355` · **Původní název:** `test_30d_delta_uses_deployed_60d_comparison`

**Příprava:** Fixture `admin_client` a `fake_api`; `GET /?window=30d` a soubor `app/static/dashboard.js` přečtený jako text.

**Požadovaný assert contract:** Text obsahuje `data-delta-window="30d"` a `data-delta-days="30"`; mezi voláními `fake_api.get_calls` je `/history/model-a-shadow` s oknem `60d`; skript obsahuje `![7, 30].includes(days)` a `metricDelta(source, item.dataset.trendKey, mode, days)`.

**Meze:** Soubor se čte přes `read_text()` bez zadaného kódování (výchozí kódování platformy). Výpočet změny test nespouští; kontroluje jen atributy, načtené okno a text skriptu. Fixture z `conftest.py` popisuje úvod modulu. Vazba: [CALC-DASHBOARD-TREND](../../technika/dohled-prohlizec.md).

<a id="symbol-0213b3f8c509cdb2"></a>
#### 24. Okno 90 dní je dostupné bez vymyšlené změny za 90 dní

**ID:** `SYMBOL-0213b3f8c509cdb2` · **Funkce:** `359–365` · **Zmrazený rozsah (historie):** `358–364` · **Původní název:** `test_90d_window_is_available_without_fabricated_90d_delta`

**Příprava:** Fixture `admin_client` a `fake_api`; `GET /?window=90d`.

**Požadovaný assert contract:** Stav 200; text obsahuje atribut `href` s hodnotou `/?window=90d` spolu s `aria-current="page"` a `data-delta-window="90d" data-delta-days="0"`; `fake_api.get_calls` obsahuje `/history/model-a-shadow` a `/history/model-a-shadow-aggregate` s oknem `90d`.

**Meze:** Že prohlížeč pro 90 dní změnu nevykreslí, test nespouští. Fixture z `conftest.py` popisuje úvod modulu. Vazba: [CALC-DASHBOARD-TREND](../../technika/dohled-prohlizec.md).

<a id="symbol-538cac8b87d9f68e"></a>
#### 25. Systém a účty nabízí 90 dní a srovnání nad 60 dny

**ID:** `SYMBOL-538cac8b87d9f68e` · **Funkce:** `368–372` · **Zmrazený rozsah (historie):** `367–371` · **Původní název:** `test_system_and_accounts_offer_90d_history_and_use_60d_comparison`

**Příprava:** Fixture `admin_client` a `fake_api`; `GET /system` a `GET /accounts-consents`.

**Požadovaný assert contract:** Stránky obsahují odkazy atribut `href` s hodnotou `/system?window=90d` a atribut `href` s hodnotou `/accounts-consents?window=90d`; `fake_api.get_calls` obsahuje `/history/ingest` a `/history/accounts` s oknem `60d`.

**Meze:** Kontroluje jen odkazy a načtená okna historie. Fixture z `conftest.py` popisuje úvod modulu. Vazba: [CALC-DASHBOARD-TREND](../../technika/dohled-prohlizec.md).

<a id="symbol-b5d30d02d7ae3093"></a>
#### 26. Selhání auditu varuje jednou a nepřeruší vykreslení

**ID:** `SYMBOL-b5d30d02d7ae3093` · **Funkce:** `375–389` · **Zmrazený rozsah (historie):** `374–388` · **Původní název:** `test_audit_failure_warns_once_without_interrupting_render`

**Příprava:** Fixture `admin_client`, `fake_api` a `caplog`; `fake_api.audit_result` je `False`; záznamy úrovně WARNING loggeru `glucobite.admin_dashboard` při `GET /models`; potom `audit_result` `True` a druhý `GET /models`.

**Požadovaný assert contract:** Stav 200 a varování s `audit_delivery_failed` je přesně jedno: `admin_dashboard.audit_delivery_failed action=admin_dashboard.view section=models`; neobsahuje žádnou ze tří syntetických hodnot přihlášení z conftestu (neopisují se). Po obnovení auditu je stav 200 a žádné takové varování.

**Meze:** Jen sekce `models`. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje relaci, obnovu tokenu nebo souběh načítání, ne výpočet).

<a id="symbol-8853d1b7eb69621a"></a>
#### 27. Jediné lokální cesty POST jsou přihlášení a odhlášení

**ID:** `SYMBOL-8853d1b7eb69621a` · **Funkce:** `392–396` · **Zmrazený rozsah (historie):** `391–395` · **Původní název:** `test_only_login_and_logout_are_local_post_routes`

**Příprava:** Fixture `fake_api`; [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) (importovaná lokálně) s tímto klientem.

**Požadovaný assert contract:** Množina cest s metodou POST je přesně `/login` a `/logout`.

**Meze:** Jiné metody zápisu (např. PUT nebo DELETE) se nekontrolují. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje zdrojový text aplikace dohledu, ne výpočet popsaný kartou).

<a id="symbol-20aaa83551916fd5"></a>
#### 28. Aplikace dohledu neimportuje databázového klienta

**ID:** `SYMBOL-20aaa83551916fd5` · **Funkce:** `399–410` · **Zmrazený rozsah (historie):** `398–409` · **Původní název:** `test_app_has_no_database_client_imports`

**Příprava:** Každý soubor `*.py` přímo ve složce `app` se parsuje modulem `ast`; sbírají se první části jmen importovaných modulů.

**Požadovaný assert contract:** Průnik s `sqlalchemy`, `asyncpg`, `psycopg` a `sqlite3` je prázdný.

**Meze:** Podsložky `app` se neprohledávají a relativní import bez jména modulu se přeskočí; dynamický import test nezachytí. Vazba: bez CALC karty (případ kontroluje zdrojový text aplikace dohledu, ne výpočet popsaný kartou).

<a id="symbol-73b0a221b65e8d2a"></a>
#### 29. Šablony nemají produkční ovládací prvky

**ID:** `SYMBOL-73b0a221b65e8d2a` · **Funkce:** `413–417` · **Zmrazený rozsah (historie):** `412–416` · **Původní název:** `test_templates_have_no_production_controls`

**Příprava:** Spojený text šablon `app/templates/*.html` (UTF-8).

**Požadovaný assert contract:** Text po převodu na malá písmena neobsahuje `retrain`, `kill-switch`, `activate model` ani `delete user`.

**Meze:** Jen čtyři výrazy; podsložky šablon se neprohledávají. Vazba: bez CALC karty (případ kontroluje zdrojový text aplikace dohledu, ne výpočet popsaný kartou).

<a id="symbol-3aad5f35c928ad84"></a>
#### 30. Export běží v prohlížeči a bere jen vykreslené hodnoty grafu

**ID:** `SYMBOL-3aad5f35c928ad84` · **Funkce:** `420–428` · **Zmrazený rozsah (historie):** `419–427` · **Původní název:** `test_p3_export_is_client_side_and_uses_only_rendered_chart_values`

**Příprava:** Fixture `admin_client`; `GET /` a soubor `app/static/charts.js` přečtený jako text.

**Požadovaný assert contract:** Stránka má atribut `id` s hodnotou `export-view-csv`; skript obsahuje `exportableCharts`, `chart.data.datasets`, `typeof value === "number" && Number.isFinite(value)` a `toBase64Image` a neobsahuje `innerHTML`.

**Meze:** Soubor se čte přes `read_text()` bez zadaného kódování (výchozí kódování platformy). Jen výskyt řetězců. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje zdrojový text aplikace dohledu, ne výpočet popsaný kartou).

<a id="symbol-89d63846a4e0ab7d"></a>
#### 31. Skrytý pohled nevydá exportovatelné řady

**ID:** `SYMBOL-89d63846a4e0ab7d` · **Funkce:** `431–440` · **Zmrazený rozsah (historie):** `430–439` · **Původní název:** `test_p3_suppressed_views_do_not_emit_exportable_series`

**Příprava:** Fixture `admin_client` a `fake_api`; odpovědi se aktualizují tvarem se zapnutou suppression z `suppressed_k_responses`; `GET /accounts-consents`.

**Požadovaný assert contract:** Text obsahuje `Backend historii nevydal` a nemá atributy `id` s hodnotami `accounts-history-data` ani `accounts-history-chart`.

**Meze:** Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje anonymizační síto nebo skrytí hodnot, ne výpočet).

<a id="symbol-66d432c2d6b954ef"></a>
#### 32. Zástupný blok personalizace se rozsvítí podle kontraktu

**ID:** `SYMBOL-66d432c2d6b954ef` · **Funkce:** `443–453` · **Zmrazený rozsah (historie):** `442–452` · **Původní název:** `test_p3_personalization_placeholder_auto_activates_from_contract`

**Příprava:** Fixture `admin_client` a `fake_api`; data `/overview` dostanou blok `instrumentation` (připraveno, 7 modelů na uživatele, fronta tréninku 0).

**Požadovaný assert contract:** Text `GET /` obsahuje `Roadmapa K8`, `aktivní — data jsou dostupná`, `7 aktivních` a `zatím neaktivní — rozsvítí se s daty`.

**Meze:** Který prvek je aktivní a který ne, test nerozlišuje. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-05a7c400420802ca"></a>
#### 33. Háčky pro mobil a přístupnost jsou přítomné

**ID:** `SYMBOL-05a7c400420802ca` · **Funkce:** `456–464` · **Zmrazený rozsah (historie):** `455–463` · **Původní název:** `test_p3_mobile_and_accessibility_hooks_are_present`

**Příprava:** Fixture `admin_client`; `GET /`, šablona `app/templates/overview.html` a styl `app/static/styles.css` přečtené jako text.

**Požadovaný assert contract:** Stránka obsahuje přesný řetězec atributu `id` s hodnotou `export-status`, za ním `class="sr-only" role="status" aria-live="polite"`; šablona obsahuje `aria-label="Rozbalit detail Modelu A"`; styl obsahuje `@media (max-width: 520px)`, `@media (prefers-reduced-motion: reduce)` a `focus-visible`.

**Meze:** Soubor se čte přes `read_text()` bez zadaného kódování (výchozí kódování platformy). Jen výskyt řetězců. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje zdrojový text aplikace dohledu, ne výpočet popsaný kartou).

<a id="symbol-1104c4f870cc91e0"></a>
#### 34. Přehled zvacích kódů je jen pro čtení a bez materiálu kódů

**ID:** `SYMBOL-1104c4f870cc91e0` · **Funkce:** `467–477` · **Zmrazený rozsah (historie):** `466–476` · **Původní název:** `test_study_invite_overview_is_read_only_and_contains_no_code_material`

**Příprava:** Fixture `admin_client` a `fake_api`; `GET /study`.

**Požadovaný assert contract:** Stav 200; text obsahuje `🎟️ Přehled zvacích kódů`, `P01`, `● Nepoužitý`, `study.invites.issued` a `plaintext ani hash`, neobsahuje kontrolní značku z conftestu (neopisuje se) ani `code_hash`; `fake_api.get_calls` obsahuje volání pozvánek `/api/v1/auth/study/invites`.

**Meze:** Že stránka nemá zápisové ovládání, test nekontroluje. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje anonymizační síto nebo skrytí hodnot, ne výpočet).

<a id="symbol-d520dac509aea044"></a>
#### 35. Poznámka pozvánky se escapuje

**ID:** `SYMBOL-d520dac509aea044` · **Funkce:** `480–484` · **Zmrazený rozsah (historie):** `479–483` · **Původní název:** `test_study_note_is_html_escaped`

**Příprava:** Fixture `admin_client` a `fake_api`; první pozvánka dostane poznámku se značkou skriptu kolem textu `patient-marker`; `GET /study`.

**Požadovaný assert contract:** Text obsahuje `&lt;script&gt;patient-marker&lt;/script&gt;` a neobsahuje syrovou značku skriptu s tímto textem.

**Meze:** Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje escapování a zvýraznění poznámek, ne výpočet).

<a id="symbol-20ae24cd9d8a9408"></a>
#### 36. Souhrn studie vykreslí počty, náborový cíl a časovou osu

**ID:** `SYMBOL-20ae24cd9d8a9408` · **Funkce:** `487–504` · **Zmrazený rozsah (historie):** `486–503` · **Původní název:** `test_study_summary_contract_renders_aggregates_progress_and_timeline`

**Příprava:** Fixture `admin_client` a `fake_api`; `/study/summary` má `state` `ok`, 8 účtů (7 aktivních, 6 za 7 dní) a dva body registrací (23. a 24. 7. 2026).

**Požadovaný assert contract:** Text `GET /study` obsahuje `8 z 15 zapojeno`, `study.accounts.active_last_7d` a atributy `id` s hodnotami `study-recruitment-chart` a `study-recruitment-data` a neobsahuje syntetický fragment e-mailové adresy (neopisuje se).

**Meze:** Cíl 15 pochází z nastavení fixture, test ho nenastavuje; procento náboru nekontroluje. Fixture z `conftest.py` popisuje úvod modulu. Vazba: [CALC-DASHBOARD-STUDY-PROGRESS](../../technika/dohled-studie.md).

<a id="symbol-c29798edb7de4343"></a>
#### 37. Prázdný souhrn studie nic nevymýšlí

**ID:** `SYMBOL-c29798edb7de4343` · **Funkce:** `507–513` · **Zmrazený rozsah (historie):** `506–512` · **Původní název:** `test_study_empty_summary_is_honest_and_does_not_fabricate_chart`

**Příprava:** Fixture `admin_client` s výchozí odpovědí; `GET /study`.

**Požadovaný assert contract:** Text obsahuje `0 z 15 zapojeno`, `Timeline zatím nemá body`, `study.accounts.active_last_7d` a `nejde o nulu` a nemá atribut `id` s hodnotou `study-recruitment-data`.

**Meze:** Výchozí souhrn dodává fixture. Fixture z `conftest.py` popisuje úvod modulu. Vazba: [CALC-DASHBOARD-STUDY-PROGRESS](../../technika/dohled-studie.md).

<a id="symbol-6d25e44c9e4370b7"></a>
#### 38. Neznámý souhrn studie nezobrazí čísla ani graf

**ID:** `SYMBOL-6d25e44c9e4370b7` · **Funkce:** `516–527` · **Zmrazený rozsah (historie):** `515–526` · **Původní název:** `test_study_unknown_summary_fails_closed_without_metrics_or_chart`

**Příprava:** Fixture `admin_client` a `fake_api`; `/study/summary` má `state` `unknown`, `data` `None` a `error_code` `backend_failure`.

**Požadovaný assert contract:** Text `GET /study` obsahuje `Analýza studie je dočasně nedostupná` a `fail-closed nezobrazuje žádná čísla ani graf` a neobsahuje `study.accounts.total` ani atribut `id` s hodnotou `study-recruitment-data`.

**Meze:** Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-34f6a927cb598553"></a>
#### 39. Návod ke studii je statický text s kopírováním

**ID:** `SYMBOL-34f6a927cb598553` · **Funkce:** `530–540` · **Zmrazený rozsah (historie):** `529–539` · **Původní název:** `test_study_guide_is_static_copy_friendly_and_has_no_write_route`

**Příprava:** Fixture `admin_client`; `GET /study` a soubor `app/static/dashboard.js` přečtený jako text.

**Požadovaný assert contract:** Text obsahuje `class="secondary-button copy-command"` přesně dvakrát, `data-copy-target="study-login-command"`, `data-copy-target="study-invite-command"`, `&lt;admin-email&gt;`, `&lt;heslo&gt;` a `Kód se zobrazí jen jednou`; skript obsahuje `navigator.clipboard.writeText(target.textContent)` a neobsahuje `innerHTML`.

**Meze:** Soubor se čte přes `read_text()` bez zadaného kódování (výchozí kódování platformy). Že neexistuje zápisová cesta, ověřuje jiný případ (8.27). Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje zdrojový text aplikace dohledu, ne výpočet popsaný kartou).

<a id="symbol-1126a3167944b091"></a>
#### 40. Graf studie čte jen agregované řady

**ID:** `SYMBOL-1126a3167944b091` · **Funkce:** `543–548` · **Zmrazený rozsah (historie):** `542–547` · **Původní název:** `test_study_chart_uses_only_aggregate_series`

**Příprava:** soubor `app/static/charts.js` přečtený jako text.

**Požadovaný assert contract:** Text obsahuje `read("study-recruitment-data")`, `"registered_count"` a `"cumulative_count"` a neobsahuje `email`.

**Meze:** Soubor se čte přes `read_text()` bez zadaného kódování (výchozí kódování platformy). Jen výskyt řetězců v celém souboru. Vazba: bez CALC karty (případ kontroluje zdrojový text aplikace dohledu, ne výpočet popsaný kartou).

<a id="symbol-d53ac78758747c34"></a>
#### 41. Sekce chyb ukáže skupiny chyb bez volného textu

**ID:** `SYMBOL-d53ac78758747c34` · **Funkce:** `556–590` · **Zmrazený rozsah (historie):** `555–589` · **Původní název:** `test_errors_section_shows_top_groups_without_free_text`

**Příprava:** Fixture `admin_client` a `fake_api`; `/errors/top` má `state` `ok`, okno 7 dní, rozsah napříč uživateli, 42 událostí v 17 řádcích a řezy `kind`, `endpoint`, `screen` a `version` po jedné položce.

**Požadovaný assert contract:** `GET /errors` vrátí 200; text obsahuje `DioException.badResponse`, `/api/v1/insulin/doses/` a `bolus_calculator`, po převodu na malá písmena neobsahuje `stack` a neobsahuje `user_id`.

**Meze:** Podle docstringu (migrace 0065) backend volný text neposílá; test to dokládá jen nepřítomností dvou slov. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-95f80af20b7fc2d5"></a>
#### 42. Sekce chyb ukáže řezy podle zařízení a systému

**ID:** `SYMBOL-95f80af20b7fc2d5` · **Funkce:** `593–629` · **Zmrazený rozsah (historie):** `592–628` · **Původní název:** `test_errors_section_shows_device_and_os_slices`

**Příprava:** Fixture `admin_client` a `fake_api`; `/errors/top` s řezy `kind`, `device`, `manufacturer` a `os` (12 událostí v 5 řádcích); ostatní řezy chybí.

**Požadovaný assert contract:** `GET /errors` vrátí 200; text obsahuje `samsung SM-S911B`, `Android 15 (SDK 35)` a jednu z vět `Zadna data v tomto rezu` nebo `Žádná data v tomto řezu`.

**Meze:** Docstring zmiňuje kontrolu, že se dostane jen kategorický údaj, ne identifikátor kusu; test žádnou nepřítomnost nekontroluje. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

<a id="symbol-0b626202c73c30f1"></a>
#### 43. Prázdná sekce chyb se nevykreslí jako v pořádku

**ID:** `SYMBOL-0b626202c73c30f1` · **Funkce:** `632–639` · **Zmrazený rozsah (historie):** `631–638` · **Původní název:** `test_errors_section_empty_is_not_rendered_as_ok`

**Příprava:** Fixture `admin_client` s výchozí odpovědí; `GET /errors`.

**Požadovaný assert contract:** Stav 200; text obsahuje `Za období nedorazil ani jeden záznam` a `state · not_instrumented` a neobsahuje `aria-label="Stav: V pořádku"`.

**Meze:** Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje text, popisek nebo značky vykreslené stránky, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-sections-read-only"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_sections_read_only.py` · **Umístění:** `1–639` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Modul nemá docstring. Importuje `ast`, `logging`, `Path` a z conftestu `suppressed_k_responses`. Slovník `SECTIONS` (osm cest s nadpisy) nemá vlastní identitu; podle komentářů z 31. 8. 2026 a RUN9c přibyla cesta `/patients` s vykaným nadpisem.

## Modul 9: `test_server_backup_status_2026_09_02.py`

**Zdroj:** `admin-dashboard/tests/test_server_backup_status_2026_09_02.py`

Od RUN10 B (`b1fae5e01`, 13. 11. 2026, V-7) má soubor 628 řádků (SHA-256 v tabulce nahoře). Případ 24 dostal nové asserty k obecnému popisku `not_mounted` a všechny jednotky za ním leží o 4 řádky níž. Polohy karet níže jsou přepočtené na HEAD `087d726fa`; zmrazené rozsahy zůstávají historií. Ostatní části stránky popisují snímek `55b361347`.

Modul dohledu hlídá podle docstringu ze 2. 9. 2026 kartu zálohy celého serveru na stránce `/system` a poplach do Home Assistantu. Původní skript zálohy mimo git podle docstringu padal každou noc, protože `set -e` nerozlišil varování `tar` (návratový kód 1) od chyby, a hlásič selhání nefungoval. Hlídá pět věcí: tři stavy (v pořádku, porucha, „nevíme“), nezašifrovanou zálohu jako poruchu, viditelné varování `tar`, poplach o serveru až za pacientem a daty a kartu, která neslibuje obnovitelnost. Potvrzenku čte stejnou cestou jako produkce, přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) (který podle přijaté reference volá [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae)); konstanta `STATUS` (15 polí) je podle komentáře opsaná z `printf` skriptu `scripts/server/backup-server.sh`. Pevné „teď“ je `NOW` = 2. 9. 2026 12:00 UTC. Poplachové případy běží [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) s náhradním klientem `WatchClient` z `tests/test_alerting.py` (modul mimo tuto dávku bez přijaté reference; zde přečten jen začátek této třídy jako kontext: výchozí zdravé odpovědi a kontrola předaných syntetických údajů při přihlášení) a se čtečkou záloh z [`_reader`](#symbol-af5a8a55d5db02d2). Karty čte stránka z vlastní aplikace v [`_stranka`](#symbol-cee4fb269c9fc357) (bez fixture conftestu, s `FakeApiClient` z conftestu a vlastním přihlášením). Pět případů, které četly jako text skripty nasazení a zálohy serveru, a jejich pomocník `_skript` jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí. Asynchronní cyklus hlídače volají přes `asyncio.run`; lokální odesílatelé jsou asynchronní funkce. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-7968b28b92cd1dea"></a>
#### 1. Čerstvá potvrzenka je v pořádku a nese pole

**ID:** `SYMBOL-7968b28b92cd1dea` · **Funkce:** `120–133` · **Původní název:** `test_cerstvy_status_je_ok_a_nese_vsechna_pole`

**Příprava:** Fixture `tmp_path`; potvrzenka `STATUS` přečtená přes [`_srv`](#symbol-7a998a8cf6f9fc5e) ([`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9), pevné „teď“ `NOW`).

**Požadovaný assert contract:** Stav `STATE_OK`, důvod `fresh`, stáří 1,11 h ± 0,02 h; `encrypted` je `True`, šifra `gpg-symmetric-aes256`, `verified` `full`, `docker_root_bytes` 1 234 567 890, `volumes_count` 2, `tar_warnings` 3, `ha_synced` `True`, `retention_deleted` 1 a textová podoba `excluded` obsahuje `jellyfin`.

**Meze:** Název říká „všechna pole“; `mount`, `fstype`, `dest`, `volumes_bytes` a `total_bytes` test nekontroluje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-b2a6208b515a3e9a"></a>
#### 2. Text karty mluví o záloze serveru, ne o kopii

**ID:** `SYMBOL-b2a6208b515a3e9a` · **Funkce:** `136–153` · **Původní název:** `test_text_mluvi_o_zaloze_serveru_ne_o_kopii`

**Příprava:** Fixture `tmp_path`; potvrzenka `STATUS` s dokončením 20. 8. 2026 přečtená přes [`_srv`](#symbol-7a998a8cf6f9fc5e) ([`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9), pevné „teď“ `NOW`).

**Požadovaný assert contract:** Stav `STATE_ERROR`; popisek důvodu obsahuje `záloha serveru`, `NEMÁME ČERSTVÝ DŮKAZ` a cestu `SERVER_BACKUP_LOG_PATH` a neobsahuje `přestala chodit` ani `kopie přestala`.

**Meze:** Podle komentáře se 10. 9. 2026 měnil jen text, ne závažnost. Jiné zmínky o kopii než `kopie přestala` test nehledá. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-1435c20c8911509e"></a>
#### 3. Varování tar není porucha

**ID:** `SYMBOL-1435c20c8911509e` · **Funkce:** `156–166` · **Původní název:** `test_varovani_tar_exit_1_NENI_chyba`

**Příprava:** Fixture `tmp_path`; potvrzenka `STATUS` s `tar_warnings` 0, 3 a 250 přečtená přes [`_srv`](#symbol-7a998a8cf6f9fc5e) ([`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9), pevné „teď“ `NOW`).

**Požadovaný assert contract:** Pro každý počet je stav `STATE_OK` a `tar_warnings` se rovná zadanému počtu.

**Meze:** Jen tři počty. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-45212077ecc456f6"></a>
#### 4. Nezašifrovaná záloha je porucha

**ID:** `SYMBOL-45212077ecc456f6` · **Funkce:** `169–181` · **Původní název:** `test_NEZASIFROVANA_zaloha_je_CERVENA`

**Příprava:** Fixture `tmp_path`; potvrzenka `STATUS` s `encrypted` `False` přečtená přes [`_srv`](#symbol-7a998a8cf6f9fc5e) ([`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9), pevné „teď“ `NOW`).

**Požadovaný assert contract:** Stav `STATE_ERROR`, důvod `not_encrypted` a popisek obsahuje `NENÍ ZAŠIFROVANÁ`.

**Meze:** Jen hodnota `False`. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-280ccca02b3f7598"></a>
#### 5. Chybějící pole encrypted je také porucha

**ID:** `SYMBOL-280ccca02b3f7598` · **Funkce:** `184–191` · **Původní název:** `test_chybejici_pole_encrypted_je_taky_cervene`

**Příprava:** Fixture `tmp_path`; potvrzenka `STATUS` bez klíče `encrypted` přečtená přes [`_srv`](#symbol-7a998a8cf6f9fc5e) ([`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9), pevné „teď“ `NOW`).

**Požadovaný assert contract:** Stav `STATE_ERROR` a důvod `not_encrypted`.

**Meze:** Jiné hodnoty než chybějící klíč (např. text) se nekontrolují. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-6ee813c0aeaf3f2e"></a>
#### 6. Prázdný archiv je porucha

**ID:** `SYMBOL-6ee813c0aeaf3f2e` · **Funkce:** `194–198` · **Původní název:** `test_prazdny_archiv_je_problem`

**Příprava:** Fixture `tmp_path`; potvrzenka `STATUS` s `docker_root_bytes` 0 přečtená přes [`_srv`](#symbol-7a998a8cf6f9fc5e) ([`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9), pevné „teď“ `NOW`).

**Požadovaný assert contract:** Stav `STATE_ERROR` a důvod `empty_artifact`.

**Meze:** Jen nula, ne záporná nebo chybějící hodnota. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-b0d0a0520c5c8ade"></a>
#### 7. Nula docker volumes není porucha

**ID:** `SYMBOL-b0d0a0520c5c8ade` · **Funkce:** `201–207` · **Původní název:** `test_nula_volumes_NENI_chyba_ale_je_videt`

**Příprava:** Fixture `tmp_path`; potvrzenka `STATUS` s `volumes_count` 0 a `volumes_bytes` 0 přečtená přes [`_srv`](#symbol-7a998a8cf6f9fc5e) ([`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9), pevné „teď“ `NOW`).

**Požadovaný assert contract:** Stav `STATE_OK` a `volumes_count` 0.

**Meze:** Že je počet vidět na kartě, test nekontroluje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-3f72db8c3dabf94a"></a>
#### 8. Chybějící soubor je „nevíme“ a řekne, kde se hledal

**ID:** `SYMBOL-3f72db8c3dabf94a` · **Funkce:** `210–225` · **Původní název:** `test_chybejici_soubor_je_NEVIME_a_rekne_kde_hledal`

**Příprava:** Fixture `tmp_path`; [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) přímo, s neexistující potvrzenkou serveru a ostatními cestami také neexistujícími, `now` = `NOW`.

**Požadovaný assert contract:** Stav `STATE_UNKNOWN`, důvod `not_mounted`, `path` je textová cesta hledaného souboru a popisek obsahuje `nedoletěl mountem`.

**Meze:** Jen chybějící soubor. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-8aa3cf83f9e742df"></a>
#### 9. Nesmyslný obsah je „nevíme“, ne porucha

**ID:** `SYMBOL-8aa3cf83f9e742df` · **Funkce:** `229–232` · **Dekorátor:** ř. 228 · **Původní název:** `test_nesmyslny_obsah_je_NEVIME_ne_porucha`

**Příprava:** Fixture `tmp_path`; parametr `obsah` (prázdný text, rozbitý JSON, prázdný seznam a objekt jen s `encrypted`) zapsaný jako text a přečtený přes [`_srv`](#symbol-7a998a8cf6f9fc5e).

**Požadovaný assert contract:** Stav `STATE_UNKNOWN` a důvod `unparseable`.

**Meze:** Jen tyto čtyři tvary. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-6cd5069c6cf86f87"></a>
#### 10. Razítko z budoucnosti je „nevíme“

**ID:** `SYMBOL-6cd5069c6cf86f87` · **Funkce:** `235–238` · **Původní název:** `test_razitko_z_budoucnosti_je_NEVIME`

**Příprava:** Fixture `tmp_path`; potvrzenka `STATUS` s dokončením 5. 9. 2026 přečtená přes [`_srv`](#symbol-7a998a8cf6f9fc5e) ([`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9), pevné „teď“ `NOW`).

**Požadovaný assert contract:** Stav `STATE_UNKNOWN` a důvod `clock_skew`.

**Meze:** Jen posun o necelé tři dny; hranice tolerance se nekontroluje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-06fb7b579566ced2"></a>
#### 11. Stará potvrzenka je porucha a poslední údaje zůstanou

**ID:** `SYMBOL-06fb7b579566ced2` · **Funkce:** `241–246` · **Původní název:** `test_stary_status_je_PROBLEM_a_posledni_uspech_zustane_videt`

**Příprava:** Fixture `tmp_path`; potvrzenka `STATUS` s dokončením 25. 8. 2026 přečtená přes [`_srv`](#symbol-7a998a8cf6f9fc5e) ([`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9), pevné „teď“ `NOW`).

**Požadovaný assert contract:** Stav `STATE_ERROR`, důvod `stale`, `finished_at` zůstane 25. 8. 2026 10:00 UTC a `docker_root_bytes` 1 234 567 890.

**Meze:** Jen dvě zachovaná pole. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-5d79c75c3cb4386e"></a>
#### 12. Práh 52 h přežije jedno vynechání, ne dvě

**ID:** `SYMBOL-5d79c75c3cb4386e` · **Funkce:** `265–267` · **Dekorátor:** ř. 254–264 · **Původní název:** `test_prah_52h_prezije_jedno_vynechani_ne_dve`

**Příprava:** Fixture `tmp_path`; parametry `stari_h` a `ocekavany_stav` (šest dvojic); dokončení `NOW` minus zadané hodiny; čtení přes [`_srv`](#symbol-7a998a8cf6f9fc5e).

**Požadovaný assert contract:** Stáří 1, 25, 47 a 51 h dá `STATE_OK`, stáří 53 a 72 h `STATE_ERROR`.

**Meze:** Hodnoty těsně kolem 52 h (např. přesně 52 h) se nekontrolují. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-3f005b2051205b72"></a>
#### 13. Práh je odvozený z denního cyklu

**ID:** `SYMBOL-3f005b2051205b72` · **Funkce:** `270–277` · **Původní název:** `test_prah_je_odvozeny_z_cyklu_24h`

**Příprava:** Konstanty `SERVER_BACKUP_STALE_AFTER_HOURS` a `NAS_COPY_STALE_AFTER_HOURS` z `app.policy`.

**Požadovaný assert contract:** Práh zálohy serveru je 52,0 h, leží mezi 48 a 72 h a rovná se prahu kopie na NAS.

**Meze:** Docstring zdůvodňuje práh cyklem 4:45 a rezervou na ověření archivu; test kontroluje jen hodnoty konstant. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-b1a86190430a4799"></a>
#### 14. Stará záloha serveru pošle poplach a potom zotavení

**ID:** `SYMBOL-b1a86190430a4799` · **Funkce:** `311–333` · **Původní název:** `test_stara_zaloha_serveru_posle_poplach_a_pak_zotaveni`

**Příprava:** Lokální odesílatel [`test_stara_zaloha_serveru_posle_poplach_a_pak_zotaveni.sender`](#symbol-0353c12a22d7520b); slovník `stav` s hodnotou `error`; hlídač z [`_watcher`](#symbol-5dc8aa161c5b395c) se čtečkou z lambdy, která při každém volání vytvoří čtečku z [`_reader`](#symbol-af5a8a55d5db02d2) pro aktuální stav serveru; dva cykly, potom stav `ok` a třetí cyklus.

**Požadovaný assert contract:** Po dvou cyklech je odeslaná jen komponenta `server_backup`; první zpráva má závažnost `critical`, obsahuje `NEVÍME, jestli ZÁLOHA CELÉHO SERVERU proběhla`, neobsahuje `NEPROBĚHLA` a odkazuje na adresu dohledu s cestou `/system`. Druhá zpráva má závažnost `recovery`, neobsahuje `NEPROBĚHLA` a obsahuje `zase probíhá`.

**Meze:** Adresa dohledu je syntetická a neopisuje se. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-6e33b4872eaeb20e"></a>
#### 15. Čerstvá záloha serveru mlčí

**ID:** `SYMBOL-6e33b4872eaeb20e` · **Funkce:** `336–343` · **Původní název:** `test_cerstva_zaloha_serveru_mlci`

**Příprava:** Lokální odesílatel [`test_cerstva_zaloha_serveru_mlci.sender`](#symbol-0201764edaa2d30f); hlídač z [`_watcher`](#symbol-5dc8aa161c5b395c) se čtečkou z [`_reader`](#symbol-af5a8a55d5db02d2) (vše v pořádku); jeden cyklus.

**Požadovaný assert contract:** Nic se neodešle.

**Meze:** Jen jeden cyklus. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-3894b39e6f7540a1"></a>
#### 16. Stav „nevíme“ o záloze serveru nebudí

**ID:** `SYMBOL-3894b39e6f7540a1` · **Funkce:** `346–357` · **Původní název:** `test_NEVIME_o_zaloze_serveru_nebudi`

**Příprava:** Lokální odesílatel [`test_NEVIME_o_zaloze_serveru_nebudi.sender`](#symbol-0b00233dcb63503c); hlídač z [`_watcher`](#symbol-5dc8aa161c5b395c) se čtečkou z [`_reader`](#symbol-af5a8a55d5db02d2) (server `unknown`); jeden cyklus.

**Požadovaný assert contract:** Nic se neodešle a `server_backup` není v soukromém atributu `_critical` hlídače.

**Meze:** Že je stav vidět na kartě, ověřují případy karty. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-a6315859b41a50e5"></a>
#### 17. Záloha serveru jde ve frontě úplně poslední

**ID:** `SYMBOL-a6315859b41a50e5` · **Funkce:** `360–388` · **Původní název:** `test_zaloha_serveru_jde_UPLNE_POSLEDNI`

**Příprava:** Lokální odesílatel [`test_zaloha_serveru_jde_UPLNE_POSLEDNI.sender`](#symbol-45ce179861ee549f) ukládá komponenty; náhradní klient `WatchClient` z `tests/test_alerting.py` s jedním kritickým pacientem (důvod `cgm_gap_night_now`); hlídač z [`_watcher`](#symbol-5dc8aa161c5b395c) se čtečkou z [`_reader`](#symbol-af5a8a55d5db02d2) (všechny tři zálohy `error`); jeden cyklus.

**Požadovaný assert contract:** Pořadí odeslaných komponent: pacient před `backup`, `backup` před `backup_nas` a `backup_nas` před `server_backup`.

**Meze:** Pacient se hledá podle komponenty s předponou `patient:` a syntetickým štítkem. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-e913684989b9a499"></a>
#### 18. O záloze serveru se dozvíme i bez backendu

**ID:** `SYMBOL-e913684989b9a499` · **Funkce:** `391–404` · **Původní název:** `test_o_zaloze_serveru_se_dozvime_i_kdyz_backend_neodpovida`

**Příprava:** Lokální odesílatel [`test_o_zaloze_serveru_se_dozvime_i_kdyz_backend_neodpovida.sender`](#symbol-323452246297f854); klient [`test_o_zaloze_serveru_se_dozvime_i_kdyz_backend_neodpovida.MrtvyBackend`](#symbol-6ecc4072312f8e86), jehož přihlášení vyvolá `OSError`; hlídač z [`_watcher`](#symbol-5dc8aa161c5b395c) se čtečkou z [`_reader`](#symbol-af5a8a55d5db02d2) (server `error`); jeden cyklus.

**Požadovaný assert contract:** Odeslaná je přesně komponenta `server_backup`.

**Meze:** Jen jedna podoba nedostupného backendu (výjimka při přihlášení). Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-d1beb864cc0da9d1"></a>
#### 19. Texty rozliší tři zálohy

**ID:** `SYMBOL-d1beb864cc0da9d1` · **Funkce:** `407–424` · **Původní název:** `test_texty_rozlisuji_vsechny_tri_zalohy`

**Příprava:** Definice `ALERTS` pro `backup`, `backup_nas` a `server_backup` (instance [`AlertDefinition`](../dohled/hlidac.md#symbol-2f3ec51dbb2bd3bb)).

**Požadovaný assert contract:** Zprávy obsahují `denní ZÁLOHA`, `kopie záloh na NAS` a `ZÁLOHA CELÉHO SERVERU`, žádná neobsahuje `NEPROBĚHLA` a všechny tři jsou různé; připomínka serveru obsahuje `{hours}`, cesta je `/system` a zpráva o zotavení existuje a neobsahuje `NEPROBĚHLA`.

**Meze:** Podle komentáře „NEPROBĚHLA“ zmizelo 10. 9. 2026 ze všech tří zpráv. Vazba: bez CALC karty (případ kontroluje rozhodnutí a zprávy hlídače; pravidla hlídače nemají výpočetní kartu).

<a id="symbol-b2cbd6de6ef86cc8"></a>
#### 20. Karta zálohy serveru existuje a má název

**ID:** `SYMBOL-b2cbd6de6ef86cc8` · **Funkce:** `477–480` · **Původní název:** `test_karta_existuje_a_ma_svuj_nazev`

**Příprava:** Fixture `tmp_path`; stránka Systém z [`_stranka`](#symbol-cee4fb269c9fc357) s potvrzenkou z [`_cerstvy`](#symbol-dc0e31b23072e6b0).

**Požadovaný assert contract:** HTML obsahuje `🖥️ Záloha celého serveru` a `server_backup_status.finished_at`.

**Meze:** Potvrzenka má čas dokončení z hodin počítače, ne `NOW`. Vazba: bez CALC karty (případ kontroluje text a značky karty zálohy serveru, ne pravidlo stavu potvrzenky).

<a id="symbol-695e932fe440bcaf"></a>
#### 21. Karta ukáže šifrování i ověření rozšifrováním

**ID:** `SYMBOL-695e932fe440bcaf` · **Funkce:** `483–489` · **Původní název:** `test_karta_ukazuje_ze_je_to_zasifrovane_a_OVERENE`

**Příprava:** Fixture `tmp_path`; stránka Systém z [`_stranka`](#symbol-cee4fb269c9fc357) s potvrzenkou z [`_cerstvy`](#symbol-dc0e31b23072e6b0); výřez karty z [`_blok`](#symbol-85118429f0d8a855).

**Požadovaný assert contract:** Výřez obsahuje `zašifrováno`, `gpg-symmetric-aes256` a `ověřeno rozšifrováním: full`.

**Meze:** Jen výskyt řetězců. Vazba: bez CALC karty (případ kontroluje text a značky karty zálohy serveru, ne pravidlo stavu potvrzenky).

<a id="symbol-ea934fadd06423ed"></a>
#### 22. Karta ukáže počet varování tar

**ID:** `SYMBOL-ea934fadd06423ed` · **Funkce:** `492–496` · **Původní název:** `test_karta_ukazuje_varovani_tar`

**Příprava:** Fixture `tmp_path`; stránka Systém z [`_stranka`](#symbol-cee4fb269c9fc357) s potvrzenkou z [`_cerstvy`](#symbol-dc0e31b23072e6b0) s `tar_warnings` 7; výřez karty z [`_blok`](#symbol-85118429f0d8a855).

**Požadovaný assert contract:** Výřez obsahuje `server_backup_status.tar_warnings` a `7×`.

**Meze:** Jen jeden počet. Vazba: bez CALC karty (případ kontroluje text a značky karty zálohy serveru, ne pravidlo stavu potvrzenky).

<a id="symbol-699c9b393a7b7048"></a>
#### 23. Karta nezašifrované zálohy je červená a mluví o úniku

**ID:** `SYMBOL-699c9b393a7b7048` · **Funkce:** `499–503` · **Původní název:** `test_karta_nezasifrovane_zalohy_je_CERVENA_a_rekne_ze_jde_o_unik`

**Příprava:** Fixture `tmp_path`; stránka Systém z [`_stranka`](#symbol-cee4fb269c9fc357) s potvrzenkou z [`_cerstvy`](#symbol-dc0e31b23072e6b0) s `encrypted` `False`; výřez karty z [`_blok`](#symbol-85118429f0d8a855).

**Požadovaný assert contract:** Výřez obsahuje `class="status-badge state-error"`, `NENÍ ZAŠIFROVÁNO` a `únik`.

**Meze:** Jen hodnota `False`. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-a97c1a879decf899"></a>
#### 24. Karta chybějící potvrzenky je „nevíme“ a poradí s mountem

**ID:** `SYMBOL-a97c1a879decf899` · **Funkce:** `506–516` · **Původní název:** `test_karta_chybejici_soubor_je_NEVIME_a_poradi_s_mountem`

**Příprava:** Fixture `tmp_path`; stránka z [`_stranka`](#symbol-cee4fb269c9fc357) bez souboru potvrzenky serveru; výřez karty z [`_blok`](#symbol-85118429f0d8a855).

**Požadovaný assert contract:** Výřez obsahuje `class="status-badge state-unknown"`, `status se k dohledu nedostal`, `nedoletěl mountem` a `kterým dohled spouštíte` a neobsahuje `class="status-badge state-error"`. Popisek `REASON_LABELS["not_mounted"]` (import uvnitř případu) neobsahuje `redeploy.sh`.

**Meze:** Jen chybějící soubor. Od RUN10 B (`b1fae5e01`, V-7) případ nevyžaduje `redeploy.sh` ve výřezu; podle komentáře jsou vysvětlivky karty v šabloně samostatná položka RUN10. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-14ecd48fb4a3b20d"></a>
#### 25. Karta neslibuje obnovitelnost a připomíná úschovu hesla

**ID:** `SYMBOL-14ecd48fb4a3b20d` · **Funkce:** `519–527` · **Původní název:** `test_karta_NESLIBUJE_obnovitelnost_a_pripomina_escrow`

**Příprava:** Fixture `tmp_path`; stránka Systém z [`_stranka`](#symbol-cee4fb269c9fc357) s potvrzenkou z [`_cerstvy`](#symbol-dc0e31b23072e6b0); výřez karty z [`_blok`](#symbol-85118429f0d8a855).

**Požadovaný assert contract:** Výřez obsahuje `neznamená, že z toho jde postavit server`, `escrow` a `50-ZALOHA-KLICU.md`.

**Meze:** Docstring odkazuje na `51-OFFSITE-ZALOHY-NAVRH.md` §5.2 (zde nečten); test kontroluje jen tři řetězce. Vazba: bez CALC karty (případ kontroluje text a značky karty zálohy serveru, ne pravidlo stavu potvrzenky).

<a id="symbol-4a9fef1834590e45"></a>
#### 26. Karta řekne, že sama na obnovu GlucoBite nestačí

**ID:** `SYMBOL-4a9fef1834590e45` · **Funkce:** `530–535` · **Původní název:** `test_karta_rekne_ze_sama_na_obnovu_GlucoBite_NESTACI`

**Příprava:** Fixture `tmp_path`; stránka Systém z [`_stranka`](#symbol-cee4fb269c9fc357) s potvrzenkou z [`_cerstvy`](#symbol-dc0e31b23072e6b0); výřez karty z [`_blok`](#symbol-85118429f0d8a855).

**Požadovaný assert contract:** Výřez obsahuje `NESTAČÍ k obnově GlucoBite` a `jellyfin/config/cache`.

**Meze:** Že je z archivu vyloučené `glucobite/backups`, test v kartě samostatně nehledá. Vazba: bez CALC karty (případ kontroluje text a značky karty zálohy serveru, ne pravidlo stavu potvrzenky).

<a id="symbol-96c3f271d9d1317f"></a>
#### 27. Karta nese jediný stavový odznak

**ID:** `SYMBOL-96c3f271d9d1317f` · **Funkce:** `538–541` · **Původní název:** `test_karta_nese_JEDEN_odznak`

**Příprava:** Fixture `tmp_path`; stránka Systém z [`_stranka`](#symbol-cee4fb269c9fc357) s potvrzenkou z [`_cerstvy`](#symbol-dc0e31b23072e6b0); výřez karty z [`_blok`](#symbol-85118429f0d8a855).

**Požadovaný assert contract:** Výřez obsahuje `class="status-badge` právě jednou.

**Meze:** Podle docstringu počítá `dashboard.js` stav platformy z odznaků; test to nespouští. Vazba: bez CALC karty (případ kontroluje text a značky karty zálohy serveru, ne pravidlo stavu potvrzenky).

<a id="symbol-22886c966fb97a27"></a>
#### 28. Stránka přežije úplně rozbitou potvrzenku

**ID:** `SYMBOL-22886c966fb97a27` · **Funkce:** `544–548` · **Původní název:** `test_stranka_prezije_uplne_rozbity_status`

**Příprava:** Fixture `tmp_path`; stránka z [`_stranka`](#symbol-cee4fb269c9fc357) s rozbitým textem potvrzenky; výřez karty z [`_blok`](#symbol-85118429f0d8a855).

**Požadovaný assert contract:** HTML obsahuje `🖥️ Záloha celého serveru` (a [`_stranka`](#symbol-cee4fb269c9fc357) ověří stav 200) a výřez obsahuje `class="status-badge state-unknown"`.

**Meze:** Jen jeden tvar poškození. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-fe621ee8fbef45a7"></a>
#### 29. Přesunuto do soukromé části testu

**ID:** `SYMBOL-fe621ee8fbef45a7` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_redeploy_mountuje_i_treti_status_soubor`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_server_backup_status_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-ec8391b0003cde6e"></a>
#### 30. Přesunuto do soukromé části testu

**ID:** `SYMBOL-ec8391b0003cde6e` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_skript_je_v_gitu_a_pise_stejna_pole_jako_ctecka`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_server_backup_status_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-c1d0b3df01656023"></a>
#### 31. Přesunuto do soukromé části testu

**ID:** `SYMBOL-c1d0b3df01656023` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_skript_NIKDY_nezalohuje_nezasifrovane`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_server_backup_status_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-ab7f5cbfe38b24bd"></a>
#### 32. Přesunuto do soukromé části testu

**ID:** `SYMBOL-ab7f5cbfe38b24bd` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_skript_rozlisuje_tar_exit_1_od_2`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_server_backup_status_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-1c2332b5c43a8f6f"></a>
#### 33. Přesunuto do soukromé části testu

**ID:** `SYMBOL-1c2332b5c43a8f6f` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_skript_pusti_retenci_az_po_uspechu`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_server_backup_status_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-server-backup-status-2026-09-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_server_backup_status_2026_09_02.py` · **Umístění:** `1–562` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje padající zálohu serveru a pět hlídaných věcí. Importuje `asyncio`, `datetime`, `json`, `Path`, `re`, `pytest`, `TestClient`, z `app.alerting` `ALERTS` a `HAAlertWatcher`, z `app.backup_status` tři stavy, `read_status` a `snapshot`, `DashboardSettings`, `create_app`, tři konstanty z `app.policy`, `FakeApiClient` z conftestu a `WatchClient` a `envelope` z `tests.test_alerting`. Konstanty `NOW` a `STATUS` nemají vlastní identitu.

<a id="symbol-590147101c1b0898"></a>
#### `_write`

**ID:** `SYMBOL-590147101c1b0898` · **Umístění:** `88–92` · **Role:** pomocná definice

Zapíše do zadané cesty text beze změny, jinou hodnotu jako JSON (UTF-8), a cestu vrátí. Podle výskytu jména ve zdroji ho žádný z 33 případů modulu nevolá přímo; používají ho helpery [`_srv`](#symbol-7a998a8cf6f9fc5e) a [`_stranka`](#symbol-cee4fb269c9fc357).

<a id="symbol-7a998a8cf6f9fc5e"></a>
#### `_srv`

**ID:** `SYMBOL-7a998a8cf6f9fc5e` · **Umístění:** `95–112` · **Role:** pomocná definice

Zapíše potvrzenku přes [`_write`](#symbol-590147101c1b0898) do `server_backup_status.json` v dočasné složce a zavolá [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) s touto cestou, s neexistujícími cestami ostatních dokladů (záloha, kopie na NAS, certifikát, úklid) a s `now` (výchozí `NOW`); vrátí položku `server_backup`. Podle docstringu záměrně touž cestou jako produkce, ne přes [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae) s ručně opsanými parametry. Podle výskytu jména ve zdroji ho používá 11 z 33 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12).

<a id="symbol-5dc8aa161c5b395c"></a>
#### `_watcher`

**ID:** `SYMBOL-5dc8aa161c5b395c` · **Umístění:** `285–295` · **Role:** pomocná definice

Vytvoří [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) s klientem z parametru, jinak s novým `WatchClient`, se syntetickými přihlašovacími údaji správce, adresou webhooku a adresou dohledu (hodnoty se neopisují), intervalem 1 s, zadaným odesílatelem a čtečkou záloh. Připomínku ani hodiny nenastavuje. Podle výskytu jména ve zdroji ho používá 5 z 33 případů modulu (č. 14, 15, 16, 17, 18).

<a id="symbol-af5a8a55d5db02d2"></a>
#### `_reader`

**ID:** `SYMBOL-af5a8a55d5db02d2` · **Umístění:** `298–308` · **Role:** pomocná definice

Ze tří stavů (`ok`, `error`, `unknown` s důvody `fresh`, `stale` a `not_mounted`) pro server, kopii na NAS a denní zálohu (výchozí hodnota u tří parametrů `ok`) vrátí čtečku jako lambdu bez parametrů. Podle výskytu jména ve zdroji ho používá 5 z 33 případů modulu (č. 14, 15, 16, 17, 18).

<a id="symbol-cee4fb269c9fc357"></a>
#### `_stranka`

**ID:** `SYMBOL-cee4fb269c9fc357` · **Umístění:** `432–462` · **Role:** pomocná definice

Když potvrzenka serveru není `None`, zapíše ji přes [`_write`](#symbol-590147101c1b0898); sestaví [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) s testovacím hostem a originem a cestami tří potvrzenek v dočasné složce (denní záloha a kopie na NAS neexistují), spustí [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) s `FakeApiClient` v `TestClient`, přihlásí správce (token CSRF z přihlašovací stránky, pevné syntetické údaje, hlavička `Origin`, očekává 303) a vrátí text `GET /system` po kontrole stavu 200. Podle výskytu jména ve zdroji ho používá 9 z 33 případů modulu (č. 20, 21, 22, 23, 24, 25, 26, 27, 28).

<a id="symbol-dc0e31b23072e6b0"></a>
#### `_cerstvy`

**ID:** `SYMBOL-dc0e31b23072e6b0` · **Umístění:** `465–470` · **Role:** pomocná definice

Vrátí kopii `STATUS` s časem dokončení podle aktuálních hodin počítače (UTC) a s přepsanými pojmenovanými poli. Podle výskytu jména ve zdroji ho používá 7 z 33 případů modulu (č. 20, 21, 22, 23, 25, 26, 27).

<a id="symbol-85118429f0d8a855"></a>
#### `_blok`

**ID:** `SYMBOL-85118429f0d8a855` · **Umístění:** `473–474` · **Role:** pomocná definice

Vrátí část HTML za prvním výskytem `🖥️ Záloha celého serveru` po nejbližší `</section>`; když nadpis chybí, skončí `IndexError`. Podle výskytu jména ve zdroji ho používá 8 z 33 případů modulu (č. 21, 22, 23, 24, 25, 26, 27, 28).

<a id="symbol-4eaeb8097e44a851"></a>
#### `_skript`

**ID:** `SYMBOL-4eaeb8097e44a851` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `_skript`

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_server_backup_status_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-0353c12a22d7520b"></a>
#### `test_stara_zaloha_serveru_posle_poplach_a_pak_zotaveni.sender` (vnořená funkce)

**ID:** `SYMBOL-0353c12a22d7520b` · **Umístění:** `314–315` · **Role:** pomocná definice · **Vlastník:** [případ 9.14 `test_stara_zaloha_serveru_posle_poplach_a_pak_zotaveni`](#symbol-b1a86190430a4799)

Lokální asynchronní odesílatel s parametry `_url` a `payload`: celou zprávu přidá do seznamu `sent` případu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 14) na ř. 318.

<a id="symbol-0201764edaa2d30f"></a>
#### `test_cerstva_zaloha_serveru_mlci.sender` (vnořená funkce)

**ID:** `SYMBOL-0201764edaa2d30f` · **Umístění:** `339–340` · **Role:** pomocná definice · **Vlastník:** [případ 9.15 `test_cerstva_zaloha_serveru_mlci`](#symbol-6e33b4872eaeb20e)

Lokální asynchronní odesílatel s parametry `_url` a `payload`: celou zprávu přidá do seznamu `sent` případu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 15) na ř. 342.

<a id="symbol-0b00233dcb63503c"></a>
#### `test_NEVIME_o_zaloze_serveru_nebudi.sender` (vnořená funkce)

**ID:** `SYMBOL-0b00233dcb63503c` · **Umístění:** `351–352` · **Role:** pomocná definice · **Vlastník:** [případ 9.16 `test_NEVIME_o_zaloze_serveru_nebudi`](#symbol-3894b39e6f7540a1)

Lokální asynchronní odesílatel s parametry `_url` a `payload`: celou zprávu přidá do seznamu `sent` případu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 16) na ř. 354.

<a id="symbol-45ce179861ee549f"></a>
#### `test_zaloha_serveru_jde_UPLNE_POSLEDNI.sender` (vnořená funkce)

**ID:** `SYMBOL-45ce179861ee549f` · **Umístění:** `372–373` · **Role:** pomocná definice · **Vlastník:** [případ 9.17 `test_zaloha_serveru_jde_UPLNE_POSLEDNI`](#symbol-a6315859b41a50e5)

Lokální asynchronní odesílatel s parametry `_url` a `payload`: do seznamu `sent` přidá jen komponentu zprávy. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 17) na ř. 383.

<a id="symbol-323452246297f854"></a>
#### `test_o_zaloze_serveru_se_dozvime_i_kdyz_backend_neodpovida.sender` (vnořená funkce)

**ID:** `SYMBOL-323452246297f854` · **Umístění:** `396–397` · **Role:** pomocná definice · **Vlastník:** [případ 9.18 `test_o_zaloze_serveru_se_dozvime_i_kdyz_backend_neodpovida`](#symbol-e913684989b9a499)

Lokální asynchronní odesílatel s parametry `_url` a `payload`: do seznamu `sent` přidá jen komponentu zprávy. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 18) na ř. 403.

<a id="symbol-6ecc4072312f8e86"></a>
#### `test_o_zaloze_serveru_se_dozvime_i_kdyz_backend_neodpovida.MrtvyBackend` (vnořená třída)

**ID:** `SYMBOL-6ecc4072312f8e86` · **Umístění:** `399–401` · **Role:** pomocná definice · **Vlastník:** [případ 9.18 `test_o_zaloze_serveru_se_dozvime_i_kdyz_backend_neodpovida`](#symbol-e913684989b9a499)

Lokální podtřída `WatchClient`, která přepisuje jen přihlášení. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 18) na ř. 403.

<a id="symbol-726c86a0e435536d"></a>
#### `test_o_zaloze_serveru_se_dozvime_i_kdyz_backend_neodpovida.MrtvyBackend.login` (metoda)

**ID:** `SYMBOL-726c86a0e435536d` · **Umístění:** `400–401` · **Role:** pomocná definice · **Vlastník:** [`test_o_zaloze_serveru_se_dozvime_i_kdyz_backend_neodpovida.MrtvyBackend`](#symbol-6ecc4072312f8e86)

Přihlášení vždy vyvolá `OSError` s textem „backend neodpovídá“.

## Modul 10: `test_session_refresh_2026_08.py`

**Zdroj:** `admin-dashboard/tests/test_session_refresh_2026_08.py`

Modul dohledu hlídá podle docstringu dva nálezy auditu ze srpna 2026. AUD8-016: přístupový JWT backendu platí 60 min, relace dohledu až 8 h, obnovovací cookie se ukládala, ale nepoužívala, a odpověď 401 se v obálce měnila na „neznámá data“; nově se token proaktivně obnoví a když to nejde, relace se zahodí a správce jde na přihlášení. AUD8-036: přehled dělal až 7 načtení sekvenčně blokujícím klientem přímo z asynchronní routy; nově jdou přes `to_thread` souběžně s omezeným stropem. Případy spouštějí aplikaci [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) v `TestClient` s vlastním nastavením [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) z [`_client`](#symbol-0b33a2ec588688d1) a přihlašují se přes [`_login`](#symbol-8db68534f3061250); náhradní klienti dědí z `FakeApiClient` z conftestu. Jeden případ volá [`DashboardApiClient.refresh`](../dohled/api-klient.md#symbol-dd6ec37f0adfa32e) s vlastním transportem. Příprava závisí na fixture `fake_api` z `admin-dashboard/tests/conftest.py`. Ten soubor patří dávce W2-46, jejíž reference zatím není přijatá; v tomto balíku byl přečten jen jako kontext. Podle této četby fixture `fake_api` vytváří náhradního klienta backendu `FakeApiClient` s výchozími odpověďmi a `admin_client` je testovací klient nad aplikací dohledu vytvořenou přes [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) s přihlášeným správcem; pevné testovací přihlašovací údaje se zde neopisují. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-47618341a532797f"></a>
#### 1. Prošlý přístupový token se obnoví na serveru

**ID:** `SYMBOL-47618341a532797f` · **Funkce:** `68–81` · **Původní název:** `test_expired_access_token_is_refreshed_server_side`

**Příprava:** Náhradní klient [`TokenTrackingApiClient`](#symbol-2d6a3a8c005f07c5); klient z [`_client`](#symbol-0b33a2ec588688d1) s prahem obnovy 0 s; přihlášení přes [`_login`](#symbol-8db68534f3061250); seznam viděných tokenů se vyprázdní a následuje `GET /`.

**Požadovaný assert contract:** Stav 200 a text `Provoz na jedné obrazovce`; obnova se zavolala, jen se syntetickým obnovovacím tokenem z přihlášení conftestu, a všechna další načtení použila druhý syntetický přístupový token (hodnoty se neopisují).

**Meze:** Podle komentáře důkaz, že nový token dosedl do relace; test kontroluje jen množiny tokenů. Vazba: bez CALC karty (případ kontroluje relaci, obnovu tokenu nebo souběh načítání, ne výpočet).

<a id="symbol-a7fc0af3e56d370d"></a>
#### 2. Neúspěšná obnova ukončí relaci

**ID:** `SYMBOL-a7fc0af3e56d370d` · **Funkce:** `84–94` · **Původní název:** `test_failed_refresh_ends_the_session_instead_of_showing_unknown`

**Příprava:** Fixture `fake_api`; klient z [`_client`](#symbol-0b33a2ec588688d1) s prahem obnovy 0 s; přihlášení přes [`_login`](#symbol-8db68534f3061250); potom `refresh_error` `unauthenticated`.

**Požadovaný assert contract:** `GET /` bez sledování přesměrování vrátí 303 na `/login?expired=1`; další `GET /` vrátí opět 303; přihlašovací stránka `/login?expired=1` obsahuje `Přihlášení vypršelo`.

**Meze:** Že byla zahozena cookie relace, test dokládá jen dalším přesměrováním. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje relaci, obnovu tokenu nebo souběh načítání, ne výpočet).

<a id="symbol-00c709ca1d5b621b"></a>
#### 3. Obálka unauthenticated vynutí nové přihlášení

**ID:** `SYMBOL-00c709ca1d5b621b` · **Funkce:** `97–109` · **Původní název:** `test_unauthenticated_envelope_forces_relogin`

**Příprava:** Fixture `fake_api`; klient z [`_client`](#symbol-0b33a2ec588688d1) s výchozím prahem; přihlášení přes [`_login`](#symbol-8db68534f3061250); potom odpověď `/models` nahradí [`DashboardApiClient._unknown_envelope`](../dohled/api-klient.md#symbol-fca3072978e96777) s kódem `unauthenticated`.

**Požadovaný assert contract:** `GET /` vrátí 303 na `/login?expired=1` a další `GET /` vrátí 303.

**Meze:** Jen jedna cesta s neověřenou obálkou. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje relaci, obnovu tokenu nebo souběh načítání, ne výpočet).

<a id="symbol-2741f3513818a484"></a>
#### 4. Čerstvá relace se zbytečně neobnovuje

**ID:** `SYMBOL-2741f3513818a484` · **Funkce:** `112–118` · **Původní název:** `test_session_survives_below_the_refresh_threshold`

**Příprava:** Fixture `fake_api`; klient z [`_client`](#symbol-0b33a2ec588688d1) s výchozím prahem; přihlášení přes [`_login`](#symbol-8db68534f3061250); `GET /` a `GET /system`.

**Požadovaný assert contract:** Obě odpovědi mají stav 200 a seznam volání obnovy je prázdný.

**Meze:** Podle docstringu kvůli omezení četnosti na `/refresh`; to se netestuje. Fixture z `conftest.py` popisuje úvod modulu. Vazba: bez CALC karty (případ kontroluje relaci, obnovu tokenu nebo souběh načítání, ne výpočet).

<a id="symbol-443564b7cde6e2e6"></a>
#### 5. Práh obnovy je kratší než platnost JWT

**ID:** `SYMBOL-443564b7cde6e2e6` · **Funkce:** `121–124` · **Původní název:** `test_refresh_threshold_is_below_backend_jwt_lifetime`

**Příprava:** Výchozí [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866).

**Požadovaný assert contract:** `access_refresh_after_seconds` je menší než 3600 s.

**Meze:** Platnost 60 min v `backend/config.py` je v testu jen pevné číslo z docstringu; konfiguraci backendu test nečte. Vazba: bez CALC karty (případ kontroluje relaci, obnovu tokenu nebo souběh načítání, ne výpočet).

<a id="symbol-776c474deebf5603"></a>
#### 6. Načtení přehledu běží souběžně a se stropem

**ID:** `SYMBOL-776c474deebf5603` · **Funkce:** `158–170` · **Původní název:** `test_overview_fetches_run_in_parallel_and_bounded`

**Příprava:** Náhradní klient [`SlowFakeApiClient`](#symbol-65c564b0c4754873) (každé načtení trvá 0,08 s); klient z [`_client`](#symbol-0b33a2ec588688d1) se stropem souběhu 4; přihlášení přes [`_login`](#symbol-8db68534f3061250); vynulování maxima a měření `GET /` přes `time.monotonic`.

**Požadovaný assert contract:** Stav 200; doba je kratší než 0,45 s, nejvyšší souběh je větší než 1 a nejvýš 4.

**Meze:** Podle komentáře 7 načtení × 0,08 s sekvenčně = 0,56 s a se stropem 4 jsou to 2 dávky. Výsledek závisí na rychlosti stroje; souběh se měří jen v náhradním klientovi. Vazba: bez CALC karty (případ kontroluje relaci, obnovu tokenu nebo souběh načítání, ne výpočet).

<a id="symbol-031bb27a228dc2ad"></a>
#### 7. Routy nevolají blokujícího klienta přímo

**ID:** `SYMBOL-031bb27a228dc2ad` · **Funkce:** `173–184` · **Původní název:** `test_blocking_client_is_never_called_directly_from_a_route`

**Příprava:** Zdrojový text modulu `app.main` přes `inspect.getsource` (importy lokálně).

**Požadovaný assert contract:** Text obsahuje `asyncio.to_thread(backend.login`, `await gather_sources(jobs)`, `asyncio.to_thread(job)` a `asyncio.Semaphore`.

**Meze:** Docstring mluví o pojistce, že se v routách nesmí objevit přímé blokující načtení; test kontroluje jen přítomnost čtyř řetězců, ne nepřítomnost přímého volání. Vazba: bez CALC karty (případ kontroluje zdrojový text aplikace dohledu, ne výpočet popsaný kartou).

<a id="symbol-a1758e8c97fbb9ff"></a>
#### 8. Obnova posílá cookie a odmítne cizí odpověď

**ID:** `SYMBOL-a1758e8c97fbb9ff` · **Funkce:** `187–222` · **Původní název:** `test_refresh_uses_refresh_cookie_and_validates_contract`

**Příprava:** Lokální třída [`test_refresh_uses_refresh_cookie_and_validates_contract.Transport`](#symbol-c718476ec3bdef4f); [`DashboardApiClient`](../dohled/api-klient.md#symbol-91a7fceaf1f1edc6) se základní adresou testovacího backendu, služebním klíčem a transportem s odpovědí typu `bearer`; druhý klient s typem tokenu `mac`; třetí klient bez transportu.

**Požadovaný assert contract:** První [`DashboardApiClient.refresh`](../dohled/api-klient.md#symbol-dd6ec37f0adfa32e) se syntetickou cookie vrátí nový token a transport dostal hlavičku `Cookie` s touto hodnotou pod jménem `refresh_token`; druhý klient vyvolá [`ApiError`](../dohled/api-klient.md#symbol-0faae466082f33fa); třetí klient při obnově s `None` vyvolá [`ApiError`](../dohled/api-klient.md#symbol-0faae466082f33fa).

**Meze:** Syntetické hodnoty se neopisují. Že třetí volání neodejde na síť, test nekontroluje. Vazba: bez CALC karty (případ kontroluje relaci, obnovu tokenu nebo souběh načítání, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-session-refresh-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_session_refresh_2026_08.py` · **Umístění:** `1–227` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje nálezy AUD8-016 a AUD8-036. Importuje `re`, `threading`, `time`, `pytest`, `TestClient`, `ApiError` a `DashboardApiClient`, `DashboardSettings`, `create_app` a z conftestu `FakeApiClient`.

<a id="symbol-8db68534f3061250"></a>
#### `_login`

**ID:** `SYMBOL-8db68534f3061250` · **Umístění:** `28–42` · **Role:** pomocná definice

Přihlásí správce v zadaném testovacím klientovi: z přihlašovací stránky vytáhne regulárním výrazem token CSRF (musí existovat), pošle `POST /login` s pevnými syntetickými údaji (neopisují se), tokenem a hlavičkou `Origin` bez sledování přesměrování a ověří stav 303. Podle výskytu jména ve zdroji ho používá 5 z 8 případů modulu (č. 1, 2, 3, 4, 6).

<a id="symbol-0b33a2ec588688d1"></a>
#### `_client`

**ID:** `SYMBOL-0b33a2ec588688d1` · **Umístění:** `45–53` · **Role:** pomocná definice

Sestaví [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) s testovacím hostem a originem a s pojmenovanými přepisy (např. práh obnovy nebo strop souběhu) a vrátí `TestClient` nad [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) se zadaným náhradním klientem. Na rozdíl od fixture conftestu nenastavuje potvrzení soukromí ani IP allowlist. Podle výskytu jména ve zdroji ho používá 5 z 8 případů modulu (č. 1, 2, 3, 4, 6).

<a id="symbol-2d6a3a8c005f07c5"></a>
#### `TokenTrackingApiClient`

**ID:** `SYMBOL-2d6a3a8c005f07c5` · **Umístění:** `58–65` · **Role:** pomocná definice

Podtřída `FakeApiClient`, která si u každého načtení zapamatuje přístupový token. Podle výskytu jména ve zdroji ho používá 1 z 8 případů modulu (č. 1).

<a id="symbol-e20aab635787126f"></a>
#### `TokenTrackingApiClient.__init__` (metoda)

**ID:** `SYMBOL-e20aab635787126f` · **Umístění:** `59–61` · **Role:** pomocná definice · **Vlastník:** [`TokenTrackingApiClient`](#symbol-2d6a3a8c005f07c5)

Zavolá konstruktor rodiče a založí prázdný seznam `tokens_seen`.

<a id="symbol-88997df4a9443d44"></a>
#### `TokenTrackingApiClient.get` (metoda)

**ID:** `SYMBOL-88997df4a9443d44` · **Umístění:** `63–65` · **Role:** pomocná definice · **Vlastník:** [`TokenTrackingApiClient`](#symbol-2d6a3a8c005f07c5)

Přidá přístupový token do `tokens_seen` a vrátí výsledek `get` rodiče se stejnou cestou a oknem.

<a id="symbol-65c564b0c4754873"></a>
#### `SlowFakeApiClient`

**ID:** `SYMBOL-65c564b0c4754873` · **Umístění:** `129–155` · **Role:** pomocná definice

Podle docstringu měří souběh načtení: podtřída `FakeApiClient` se zpožděním 0,08 s na načtení (atribut třídy `delay`), čítačem právě běžících a jeho maximem. Podle výskytu jména ve zdroji ho používá 1 z 8 případů modulu (č. 6).

<a id="symbol-06b3e64636c54ec8"></a>
#### `SlowFakeApiClient.__init__` (metoda)

**ID:** `SYMBOL-06b3e64636c54ec8` · **Umístění:** `134–138` · **Role:** pomocná definice · **Vlastník:** [`SlowFakeApiClient`](#symbol-65c564b0c4754873)

Zavolá konstruktor rodiče a založí zámek, čítač `active` a maximum `max_active` (oba 0).

<a id="symbol-b22df79962e343fc"></a>
#### `SlowFakeApiClient._enter` (metoda)

**ID:** `SYMBOL-b22df79962e343fc` · **Umístění:** `140–143` · **Role:** pomocná definice · **Vlastník:** [`SlowFakeApiClient`](#symbol-65c564b0c4754873)

Pod zámkem zvýší `active` o 1 a aktualizuje `max_active`.

<a id="symbol-7b31afac6186be8a"></a>
#### `SlowFakeApiClient._exit` (metoda)

**ID:** `SYMBOL-7b31afac6186be8a` · **Umístění:** `145–147` · **Role:** pomocná definice · **Vlastník:** [`SlowFakeApiClient`](#symbol-65c564b0c4754873)

Pod zámkem sníží `active` o 1.

<a id="symbol-fa101e43736d696f"></a>
#### `SlowFakeApiClient.get` (metoda)

**ID:** `SYMBOL-fa101e43736d696f` · **Umístění:** `149–155` · **Role:** pomocná definice · **Vlastník:** [`SlowFakeApiClient`](#symbol-65c564b0c4754873)

Zavolá `_enter`, počká `delay` sekund a vrátí výsledek `get` rodiče; `_exit` zavolá v bloku `finally`.

<a id="symbol-c718476ec3bdef4f"></a>
#### `test_refresh_uses_refresh_cookie_and_validates_contract.Transport` (vnořená třída)

**ID:** `SYMBOL-c718476ec3bdef4f` · **Umístění:** `190–203` · **Role:** pomocná definice · **Vlastník:** [případ 10.8 `test_refresh_uses_refresh_cookie_and_validates_contract`](#symbol-a1758e8c97fbb9ff)

Lokální třída transportu s pevnou odpovědí a zapamatovanými hlavičkami posledního požadavku. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 8) na ř. 205, 215.

<a id="symbol-956c35bef64f251a"></a>
#### `test_refresh_uses_refresh_cookie_and_validates_contract.Transport.__init__` (metoda)

**ID:** `SYMBOL-956c35bef64f251a` · **Umístění:** `191–193` · **Role:** pomocná definice · **Vlastník:** [`test_refresh_uses_refresh_cookie_and_validates_contract.Transport`](#symbol-c718476ec3bdef4f)

Uloží slovník odpovědi `payload` a nastaví `headers` na `None`.

<a id="symbol-63ce548bacb81595"></a>
#### `test_refresh_uses_refresh_cookie_and_validates_contract.Transport.request` (metoda)

**ID:** `SYMBOL-63ce548bacb81595` · **Umístění:** `195–203` · **Role:** pomocná definice · **Vlastník:** [`test_refresh_uses_refresh_cookie_and_validates_contract.Transport`](#symbol-c718476ec3bdef4f)

Uloží hlavičky požadavku a vrátí [`TransportResponse`](../dohled/api-klient.md#symbol-5a8bc8f5f86a3655) se stavem 200, prázdnou zprávou hlaviček a JSON odpovědí; moduly `email.message`, `json` a `TransportResponse` importuje lokálně.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce a třídy a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka. Vlastníkem je nejbližší pojmenovaný případ, helper, metoda, lokální funkce nebo registrace, u členů tříd třída (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`); build to ověřuje strojově nad AST a nikdy za vlastníka nebere jinou anonymní closure. Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-ea836578ca0ee0ac"></a>`SYMBOL-ea836578ca0ee0ac` · 191 | `_watcher.lambda#1`, hodiny `now` předané hlídači | [helper modulu 2 `_watcher`](#symbol-658a5ffe7dc93332) | Bez parametrů vrací pevný čas 18. 9. 2026 7:35 UTC; hlídač tak nečte skutečné hodiny. |
| <a id="symbol-ce11a01347187e3d"></a>`SYMBOL-ce11a01347187e3d` · 304–308 | `_reader.lambda#1`, vrácená čtečka záloh | [helper modulu 9 `_reader`](#symbol-af5a8a55d5db02d2) | Bez parametrů vrátí nový slovník s kopiemi stavů pro `backup`, `backup_nas` a `server_backup` podle parametrů vlastníka. |
| <a id="symbol-3d908b73400141f2"></a>`SYMBOL-3d908b73400141f2` · 318 | `test_stara_zaloha_serveru_posle_poplach_a_pak_zotaveni.lambda#1`, čtečka záloh předaná hlídači | [případ 9.14 `test_stara_zaloha_serveru_posle_poplach_a_pak_zotaveni`](#symbol-b1a86190430a4799) | Při každém volání vytvoří přes `_reader` čtečku pro aktuální hodnotu `stav["s"]` a hned ji zavolá; případ tak mezi cykly mění stav zálohy serveru. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „všechna pole“ nebo „nesmí“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Většina případů hledá řetězce ve vykresleném HTML nebo ve zprávách hlídače; pořadí a umístění ověřují jen tam, kde to výslovně uvádějí. Odkazy na helpery na této stránce build ověřuje strojově: případ nebo helper odkazuje jen na definici, kterou ve svém těle (včetně dekorátorů, bez docstringů a importů) opravdu volá.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 228 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi ani síť. Soubor `admin-dashboard/tests/conftest.py` patří souběžné dávce W2-46 a v tomto balíku byl přečten jen jako kontext fixture; z `admin-dashboard/tests/test_alerting.py` jen začátek třídy `WatchClient`. Produkční `app/*.py`, šablony `app/templates/`, statické `app/static/`, dokumenty `docs/prirucka/40-VERZE-A-KOMPATIBILITA.md` a `docs/prirucka/51-OFFSITE-ZALOHY-NAVRH.md`, skripty `admin-dashboard/deploy/redeploy.sh` a `scripts/server/backup-server.sh` ani cizí testové moduly zmíněné v komentářích se zde nečetly; odkazy vedou na přijaté reference produkčních symbolů, kde existují. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
