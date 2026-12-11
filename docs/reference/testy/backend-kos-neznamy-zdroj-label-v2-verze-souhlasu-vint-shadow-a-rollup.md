# Testy backendu: koš a výmaz účtu, neznámý zdroj glykémie, zbytky V5, label v2, verze souhlasu, VINT N2, výsledek smyček, výzkum V6-C a rollup wearables

**Vlastník oblasti:** vývoj / serverové testy smazání účtu a koše, příjmu glykémií s neznámým zdrojem, týdenního úklidu, výzkumných pojistek labelu v2, verzí a jazyka souhlasů, integrace Garmin, Oura a hypo-risk (VINT N2), měření výsledku smyček, výzkumu V6-C a denního rollupu wearables.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_verze_souhlasu_mobil_vs_server_2026_09_23.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `2de86dc6b`). Modul `test_v5z2_zbytky_predat_2026_09_26.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Karty kontrol, které commit `700456a50` přesunul do soukromé části testu mimo veřejný kód, zůstávají kvůli stabilním odkazům bez podrobností.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_v5_opravy_2026_09_26.py` | `07bec550ec912038fe82a99df48d914d0cfb9796fa71f30da3eba243059487df` | 260 |
| `backend/tests/test_v5z2_neznamy_zdroj_po_polozkach_2026_09_26.py` | `ca0736afff781f9e053137f4d759f2da62920afedd74c20984dd39fd273548d2` | 332 |
| `backend/tests/test_v5z2_zbytky_predat_2026_09_26.py` | `6eb335225014d839909cd13270888597f255ad5cc57c521faaf9ecf62fb26148` | 365 |
| `backend/tests/test_v6z_uklid_2026_09_26.py` | `dec3e8246b663235e3d6e6ceb954acae470f29549ff9e7e3df169108a67f410c` | 205 |
| `backend/tests/test_verze_per_ucel_a_priznany_jazyk_2026_09_18.py` | `cb98c2239a71e397fde9b3e8a56071e67343b167b69c6c7a4d436271bede81c3` | 226 |
| `backend/tests/test_verze_souhlasu_mobil_vs_server_2026_09_23.py` | `21eb1e12f2fdc8b079720009897bd76e4df14002bc7c6a91c9edbb713ac93b7d` | 185 |
| `backend/tests/test_vint_n2_2026_09_28.py` | `998621aa4c91d66dcffc2a3151da94b1691cd69bd2a3e176fd9749f0c58f7b55` | 614 |
| `backend/tests/test_vysledek_dalsi_smycky_2026_09_24b.py` | `3ceb3b80fec4a02bceda30f74bd3e28a5a40f165e0f28e1d5ffd2295cddb8fb9` | 240 |
| `backend/tests/test_vyzkum_shadow_m3_2026_09_2x.py` | `130f25c1b160df2da42cbc89326b1926e8f32a3ccb4e4413011305040a21e3b0` | 742 |
| `backend/tests/test_wearable_daily_rollup_db_2026_08.py` | `614487ddcef5bbd1404744c803dd8ff3cab1e54419b421d9fc9744d0079cbaf1` | 262 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Vlastní data a výmaz](../backend/vlastni-data.md) · [Příjem glykémií](../backend/glucose-ingest.md) · [Zdroje CGM](../backend/cgm-zdroje.md) · [Úklid dat](../backend/uklid-dat.md) · [Katalog souhlasů](../backend/souhlasy-katalog.md) · [Denní souhrny Garmin](../backend/garmin-denni-souhrny.md) · [Model A](../backend/model-a.md)

Deset serverových testových modulů ze srpna až září 2026 hlídá opravy z auditních vln V5 a V6 a integrační nálezy N2: smazání účtu a koš souborů, odmítání neznámého zdroje glykémie po položkách, týdenní úklid a drobné „Předat“ úkoly, pojistky labelu v2 ve výzkumných skriptech Modelu C, verzi a jazyk textů souhlasu na serveru i v mobilu, stahování Garmin, zámek skóre Oura a hypo-risk ze starších dat CGM, rozhodnutí, které smyčky měří výsledek, výzkumná čísla shadow, veřejných dat a brány M3 a denní rollup metrik wearables nad PostgreSQL. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o chování serveru

Testy nedokládají klinickou správnost ani to, že se oprava na serveru chová stejně v provozu. Dokládají jen, co volaná funkce, endpoint nebo skript vrátí nad syntetickými daty: s testovací databází přes fixture conftestu, s atrapami session, klientů a skriptů nebo nad textem zdrojových souborů. Příklady:

- [Modul 1, případ 1](#symbol-e16792f4952939ff): když smazání účtu selže na DELETE před commitem, soubory účtu se vrátí z koše a účet zůstane.
- [Modul 1, případ 3](#symbol-9919a5b8cf10e19f): úklid koše nechá položky účtu, který dál existuje, a zapíše chybu.
- [Modul 2, případ 1](#symbol-575939a5e702a6bd): položka s neznámým zdrojem se odmítne sama a ostatní glykémie dávky se uloží.
- [Modul 3, případ 9](#symbol-9ddb1805045ced36): `carbs_grams: null` v úpravě jídla uloží „nevím“.
- [Modul 4, případ 2](#symbol-f3fa65a0b2b47563): sealed holdout M2 se s labelem v2 nespustí.
- [Modul 5, případ 10](#symbol-527e46d3c0a5b518): při chybějícím jazyce server přizná náhradní češtinu a texty souhlasu pošle.
- [Modul 6, případ 2](#symbol-a10ecdcd29365f15): hlavní číslo verze souhlasu v mobilu se rovná verzi v katalogu serveru.
- [Modul 7, případ 1](#symbol-7c64d8da4870da55): stahování historie Garmin skončí po 60 pokusech i bez úspěšného dne.
- [Modul 7, případ 24](#symbol-13684955b9aadca5): hodnota CGM v hypo-risk zůstává v mřížce kombinací stejná jako před opravou VINT-02.
- [Modul 8, případ 8](#symbol-40d31b7f96ec135a): dohled dostane u měřící smyčky bez dat procento `None`, ne 0.
- [Modul 9, případ 1](#symbol-383a77e30fc112e9): realita predikce shadow se bere ze senzoru predikce, ne z pozdě dorazivšího Libre.
- [Modul 10, případ 5](#symbol-1c2c70a8c9e4fe17): kroky z Garminu a Health Connect se pro týž den nesčítají.

Případy volají produkční služby, endpointy a skripty přímo; jejich kód se zde nečetl a odkazy vedou na přijaté reference. Tvrzení docstringů o tom, co „dnes spadne“ nebo „dřív“ platilo, popisují stav před opravou; test ho nedokládá.

V souborech je 324 evidovaných identit: 123 terminálních test cases, 149 vlastních pomocných definic (67 definic nejvyšší úrovně včetně fixture a tříd, 52 metod tříd a 30 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 42 vnořených lambd (23 v případech, 19 v helperech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l (v modulu 4 vstupně v mg/dl, přepočet dělením 18; v modulu 9 CSV AZT1D v mg/dl); čas v minutách, hodinách a dnech, skóre hypo-risk v bodech, IOB v jednotkách U, kroky a kalorie jako počty, SpO2 v %, respirace v dechech za minutu. Čísla v testech jsou syntetická vstupní data nebo očekávané výsledky; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md) — výběr senzoru a priorita zdroje CGM (modul 2).
- [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md) — skóre hypo-risk ze serveru (moduly 2 a 7).
- [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md) — maska „dávka má L2“ podle labelu v2 (modul 4).
- [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md) — zámek starého skóre spánku Oura (modul 7).
- [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md) — zobrazení výsledku smyček v dohledu (modul 8).
- [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md) — priorita zdrojů denních metrik wearables (modul 10).

Případy nad smazáním účtu, příjmem dávek, úklidem, pojistkami skriptů, souhlasy, stahováním Garmin, výzkumnými skripty a denním rollupem kartu nemají a uvádějí důvod bez karty. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_v5_opravy_2026_09_26.py`

**Zdroj:** `backend/tests/test_v5_opravy_2026_09_26.py`

Serverový modul hlídá podle docstringu dva logické nálezy revize vlny V5: L1 – výjimka v DELETE (krok 5 nebo 6) před commitem v [`DataSubjectService.hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca) nechala fotky a dokumenty živého účtu v koši, který by týdenní úklid nevratně smazal; L2 – [`uklid_kose`](../backend/vlastni-data.md#symbol-96d50bb60005b013) mazal celý koš včetně položek žijícího účtu, nově jen účty, které v `users` nejsou, a jen položky starší než 24 h. Případy pracují se skutečnými soubory v `settings.upload_dir` (podadresář uživatele a koš `.trash`) a ve `finally` je uklízejí. Deník odvolání přesměrovává fixture [`denik`](#symbol-4880a6f68eea3b84) do dočasného souboru. Docstring modulu tvrdí, že každý test před opravou spadne, kromě označených regresních pojistek; test to nedokládá. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Šest asynchronních případů nese značku `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-e16792f4952939ff"></a>
#### 1. L1: DELETE v kroku 5 spadne, soubory zpět, účet žije

**ID:** `SYMBOL-e16792f4952939ff` · **Funkce:** `100–145` · **Dekorátor:** ř. 99 · **Původní název:** `test_l1_delete_v_kroku_5_spadne_soubory_zpet_ucet_existuje`

**Příprava:** Fixture `db`, `monkeypatch` a [`denik`](#symbol-4880a6f68eea3b84); uživatel z [`_user`](#symbol-5b0919fe1e58fd20) (testovací heslo, hodnota se neopisuje) zapsaný `commit`; dva soubory z [`_nasad_soubory`](#symbol-75b022c34699272b) (fotka a lékařská zpráva); `logger` služby nahrazený špionem [`_SpionLogu`](#symbol-3ceb94462ee2071a). `db.execute` nahradí vnořená funkce [`test_l1_delete_v_kroku_5_spadne_soubory_zpet_ucet_existuje._execute`](#symbol-196a54769cfdf8fe), která na jakýkoli příkaz `Delete` vyvolá `RuntimeError`; potom [`DataSubjectService.hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca) a ve `finally` vrácení původního `execute`.

**Požadovaný assert contract:** Volání skončí `RuntimeError`. Oba soubory existují na původním místě, [`_polozky_kose`](#symbol-51c49844b48be277) pro uživatele vrátí prázdný seznam, účet je v DB (`select` vrátí jeho ID), špion zaznamenal chybu `account.delete_failed_rolled_back` a deník odvolání neexistuje nebo je prázdný.

**Meze:** Uklízí soubory uživatele a jeho položky koše přes [`_kos`](#symbol-90f8a1924445f256). Na které tabulce DELETE selže, test neurčuje (první příkaz `Delete`). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje smazání účtu, koš a soubory, ne výpočet).

<a id="symbol-c11b62a7910590df"></a>
#### 2. L1: DELETE users v kroku 6 spadne, soubory zpět

**ID:** `SYMBOL-c11b62a7910590df` · **Funkce:** `149–177` · **Dekorátor:** ř. 148 · **Původní název:** `test_l1_delete_users_v_kroku_6_spadne_soubory_zpet`

**Příprava:** Fixture `db`, `monkeypatch` a `denik` (jen jménem; deník případ nečte); uživatel z [`_user`](#symbol-5b0919fe1e58fd20) (bez `commit`), soubory z [`_nasad_soubory`](#symbol-75b022c34699272b); vnořená [`test_l1_delete_users_v_kroku_6_spadne_soubory_zpet._execute`](#symbol-c482295bfa16c518) vyvolá `RuntimeError` jen pro `Delete` nad tabulkou `users`; potom [`DataSubjectService.hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca).

**Požadovaný assert contract:** Volání skončí `RuntimeError`, oba soubory existují a [`_polozky_kose`](#symbol-51c49844b48be277) pro uživatele je prázdný.

**Meze:** Existenci účtu, log ani deník tento případ nečte. Uklízí přes [`_kos`](#symbol-90f8a1924445f256). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje smazání účtu, koš a soubory, ne výpočet).

<a id="symbol-9919a5b8cf10e19f"></a>
#### 3. L2: úklid koše nesmaže koš živého účtu

**ID:** `SYMBOL-9919a5b8cf10e19f` · **Funkce:** `194–211` · **Dekorátor:** ř. 193 · **Původní název:** `test_l2_uklid_kose_nesmaze_kos_ziveho_uctu`

**Příprava:** Fixture `db` a `monkeypatch`; uživatel z [`_user`](#symbol-5b0919fe1e58fd20); položka koše z [`_polozka`](#symbol-3abff3d99d68e697) stará 3 dny; `logger` služby nahrazený špionem [`_SpionLogu`](#symbol-3ceb94462ee2071a). Volá [`uklid_kose`](../backend/vlastni-data.md#symbol-96d50bb60005b013).

**Požadovaný assert contract:** Fotka v položce koše dál existuje, výsledek má `ponechano_zivy_ucet` = 1 a špion zaznamenal chybu `account.trash_of_live_account_kept`.

**Meze:** Položku ve `finally` smaže. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje smazání účtu, koš a soubory, ne výpočet).

<a id="symbol-8238bcac2395a568"></a>
#### 4. L2: úklid nesmaže čerstvou položku

**ID:** `SYMBOL-8238bcac2395a568` · **Funkce:** `215–226` · **Dekorátor:** ř. 214 · **Původní název:** `test_l2_uklid_kose_nesmaze_cerstvou_polozku`

**Příprava:** Fixture `db`; položka z [`_polozka`](#symbol-3abff3d99d68e697) pro ID 999 991 (není v `users`) stará 5 min. Volá [`uklid_kose`](../backend/vlastni-data.md#symbol-96d50bb60005b013).

**Požadovaný assert contract:** Fotka v položce existuje a `ponechano_cerstve` je aspoň 1.

**Meze:** Mez 24 h z docstringu test neměří, jen položku starou 5 min. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje smazání účtu, koš a soubory, ne výpočet).

<a id="symbol-3a2127cb777fd2c3"></a>
#### 5. L2: úklid smaže starou položku smazaného účtu

**ID:** `SYMBOL-3a2127cb777fd2c3` · **Funkce:** `230–241` · **Dekorátor:** ř. 229 · **Původní název:** `test_l2_uklid_kose_smaze_starou_polozku_smazaneho_uctu`

**Příprava:** Fixture `db`; položka z [`_polozka`](#symbol-3abff3d99d68e697) pro ID 999 992 (není v `users`) stará 2 dny. Volá [`uklid_kose`](../backend/vlastni-data.md#symbol-96d50bb60005b013). Docstring ji označuje jako regresní pojistku.

**Požadovaný assert contract:** Adresář položky neexistuje a `smazano` je aspoň 1.

**Meze:** Jen jedna položka. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje smazání účtu, koš a soubory, ne výpočet).

<a id="symbol-c890dde8c7b8f44a"></a>
#### 6. L2: bez DB úklid nesmaže nic

**ID:** `SYMBOL-c890dde8c7b8f44a` · **Funkce:** `245–260` · **Dekorátor:** ř. 244 · **Původní název:** `test_l2_uklid_kose_bez_db_nesmaze_nic`

**Příprava:** Fixture `monkeypatch`; vnořená třída [`test_l2_uklid_kose_bez_db_nesmaze_nic._RozbitaDb`](#symbol-2b2b724d79d1cf10), jejíž `execute` vyvolá `RuntimeError`; položka z [`_polozka`](#symbol-3abff3d99d68e697) pro ID 999 993 stará 2 dny. [`uklid_kose`](../backend/vlastni-data.md#symbol-96d50bb60005b013) s atrapou místo session.

**Požadovaný assert contract:** Volání skončí `RuntimeError` a fotka v položce existuje.

**Meze:** Že výjimku zaloguje `cleanup_erasure_leftovers`, uvádí jen docstring; test to nekontroluje. Databázi nepoužívá. Vazba: bez CALC karty (případ kontroluje smazání účtu, koš a soubory, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-v5-opravy-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v5_opravy_2026_09_26.py` · **Umístění:** `1–260` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V5-OPRAVY, nálezy L1 a L2 z revize vlny V5 (`V5-REVIZE.md`, nečteno). Importuje `os`, `shutil`, `datetime`, `pytest`, `sqlalchemy.select`, třídu příkazu `Delete`, `config.settings`, model `User` a [`hash_password`](../backend/bezpecnost-zaklad.md#symbol-01977355222ec082). Konstanty modulu nemá.

<a id="symbol-5b0919fe1e58fd20"></a>
#### `_user`

**ID:** `SYMBOL-5b0919fe1e58fd20` · **Umístění:** `30–39` · **Role:** pomocná definice

Asynchronní; vstupy session a jméno. Založí aktivního `User` s e-mailem odvozeným ze jména na syntetické doméně (doména se neopisuje), stejným uživatelským jménem a otiskem testovacího hesla z [`hash_password`](../backend/bezpecnost-zaklad.md#symbol-01977355222ec082) (hodnota se neopisuje), provede `flush` a uživatele vrátí. Podle výskytu jména ve zdroji ho používají 3 ze 6 případů modulu (č. 1, 2, 3).

<a id="symbol-75b022c34699272b"></a>
#### `_nasad_soubory`

**ID:** `SYMBOL-75b022c34699272b` · **Umístění:** `42–52` · **Role:** pomocná definice

Vstup ID uživatele. V `settings.upload_dir` založí adresář uživatele s podadresářem `medical_docs`, zapíše do něj `foto.webp` a `medical_docs/zprava.bin` (obsah `data`) a vrátí seznam obou cest. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 1, 2).

<a id="symbol-90f8a1924445f256"></a>
#### `_kos`

**ID:** `SYMBOL-90f8a1924445f256` · **Umístění:** `55–56` · **Role:** pomocná definice

Bez vstupů. Vrátí cestu ke koši `.trash` v `settings.upload_dir`. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 1, 2); dále helpery [`_polozka`](#symbol-3abff3d99d68e697), [`_polozky_kose`](#symbol-51c49844b48be277).

<a id="symbol-51c49844b48be277"></a>
#### `_polozky_kose`

**ID:** `SYMBOL-51c49844b48be277` · **Umístění:** `59–63` · **Role:** pomocná definice

Vstup ID uživatele. Když koš z [`_kos`](#symbol-90f8a1924445f256) neexistuje, vrátí prázdný seznam; jinak jména položek koše, která začínají ID a pomlčkou. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 1, 2).

<a id="symbol-3ceb94462ee2071a"></a>
#### `_SpionLogu`

**ID:** `SYMBOL-3ceb94462ee2071a` · **Umístění:** `66–82` · **Role:** pomocná definice

Špion loggeru: podle docstringu zaznamená `logger.error` a ostatní úrovně propustí. Metody `error` a `exception` přidávají záznam do seznamu `errory`, `warning` a `info` nic nedělají. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 1, 3).

<a id="symbol-b25e9adbdf252973"></a>
#### `_SpionLogu.__init__` (metoda)

**ID:** `SYMBOL-b25e9adbdf252973` · **Umístění:** `69–70` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-3ceb94462ee2071a)

Bez vstupů; založí prázdný seznam `errory` (dvojice událost a slovník parametrů).

<a id="symbol-d5dc56951640e1bc"></a>
#### `_SpionLogu.error` (metoda)

**ID:** `SYMBOL-d5dc56951640e1bc` · **Umístění:** `72–73` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-3ceb94462ee2071a)

Vstup událost a jménem parametry; připíše je jako dvojici do `errory`.

<a id="symbol-aeb4a6bd3cd7f2b4"></a>
#### `_SpionLogu.warning` (metoda)

**ID:** `SYMBOL-aeb4a6bd3cd7f2b4` · **Umístění:** `75–76` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-3ceb94462ee2071a)

Přijme libovolné argumenty a vrátí `None` (nic nezaznamená).

<a id="symbol-e8e0a893f410edb0"></a>
#### `_SpionLogu.info` (metoda)

**ID:** `SYMBOL-e8e0a893f410edb0` · **Umístění:** `78–79` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-3ceb94462ee2071a)

Přijme libovolné argumenty a vrátí `None` (nic nezaznamená).

<a id="symbol-20581da8aa12097b"></a>
#### `_SpionLogu.exception` (metoda)

**ID:** `SYMBOL-20581da8aa12097b` · **Umístění:** `81–82` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-3ceb94462ee2071a)

Vstup událost a jménem parametry; stejně jako `error` je připíše do `errory`.

<a id="symbol-4880a6f68eea3b84"></a>
#### `denik`

**ID:** `SYMBOL-4880a6f68eea3b84` · **Umístění:** `86–92` · **Role:** pomocná definice

Fixture (`pytest.fixture`, výchozí rozsah) s parametry `monkeypatch` a `tmp_path`. Podle docstringu přesměruje deník odvolání do dočasného souboru, nikdy na sdílenou cestu: [`cesta_deniku`](../backend/denik-odvolani.md#symbol-68c68a10ded86984) nahradí lambdou vracející `erasure_ledger.jsonl` v `tmp_path` a tuto cestu vrátí. Jménem nebo přes `usefixtures` ji žádají 2 ze 6 případů modulu (č. 1, 2).

<a id="symbol-196a54769cfdf8fe"></a>
#### `test_l1_delete_v_kroku_5_spadne_soubory_zpet_ucet_existuje._execute` (vnořená funkce)

**ID:** `SYMBOL-196a54769cfdf8fe` · **Umístění:** `120–123` · **Role:** pomocná definice · **Vlastník:** [případ 1.1 `test_l1_delete_v_kroku_5_spadne_soubory_zpet_ucet_existuje`](#symbol-e16792f4952939ff)

Vnořená asynchronní náhrada `db.execute`. Na příkaz typu `Delete` vyvolá `RuntimeError` se zprávou o FK v kroku 5, jiný příkaz předá původnímu `execute`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 125.

<a id="symbol-c482295bfa16c518"></a>
#### `test_l1_delete_users_v_kroku_6_spadne_soubory_zpet._execute` (vnořená funkce)

**ID:** `SYMBOL-c482295bfa16c518` · **Umístění:** `159–162` · **Role:** pomocná definice · **Vlastník:** [případ 1.2 `test_l1_delete_users_v_kroku_6_spadne_soubory_zpet`](#symbol-c11b62a7910590df)

Vnořená asynchronní náhrada `db.execute`. Na `Delete` nad tabulkou se jménem `users` vyvolá `RuntimeError` (deadlock), jiný příkaz předá původnímu `execute`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 164.

<a id="symbol-3abff3d99d68e697"></a>
#### `_polozka`

**ID:** `SYMBOL-3abff3d99d68e697` · **Umístění:** `184–190` · **Role:** pomocná definice

Vstupy ID uživatele a čas. V koši z [`_kos`](#symbol-90f8a1924445f256) založí adresář pojmenovaný ID a časem ve tvaru `%Y%m%dT%H%M%S%f`, zapíše do něj `foto.webp` a vrátí jeho cestu. Podle výskytu jména ve zdroji ho používají 4 ze 6 případů modulu (č. 3, 4, 5, 6).

<a id="symbol-2b2b724d79d1cf10"></a>
#### `test_l2_uklid_kose_bez_db_nesmaze_nic._RozbitaDb` (vnořená třída)

**ID:** `SYMBOL-2b2b724d79d1cf10` · **Umístění:** `250–252` · **Role:** pomocná definice · **Vlastník:** [případ 1.6 `test_l2_uklid_kose_bez_db_nesmaze_nic`](#symbol-c890dde8c7b8f44a)

Vnořená atrapa session s jedinou asynchronní metodou `execute`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 257.

<a id="symbol-b2b755d3c4cef652"></a>
#### `test_l2_uklid_kose_bez_db_nesmaze_nic._RozbitaDb.execute` (metoda)

**ID:** `SYMBOL-b2b755d3c4cef652` · **Umístění:** `251–252` · **Role:** pomocná definice · **Vlastník:** [`test_l2_uklid_kose_bez_db_nesmaze_nic._RozbitaDb`](#symbol-2b2b724d79d1cf10)

Přijme libovolné argumenty a vyvolá `RuntimeError` („db pryč“).

## Modul 2: `test_v5z2_neznamy_zdroj_po_polozkach_2026_09_26.py`

**Zdroj:** `backend/tests/test_v5z2_neznamy_zdroj_po_polozkach_2026_09_26.py`

Serverový modul hlídá podle docstringu nález NEW22 a zásadu O2 c (DK11) z vlny V5: neznámý zdroj glykémie se odmítá po položkách v `rejected_items`, ne odpovědí 422 na celou dávku, a odmítnutí je vidět v logu i v počtu v odpovědi. Podle rozhodnutí majitele O2 se most Juggluco odstraňuje; historická data se zdrojem `juggluco*` se nemažou a dál se čtou a uložená priorita `juggluco` se v alarmové cestě chová jako bez priority. Většina případů posílá dávky `POST` na adresu z konstanty `URL` (`/api/v1/glucose/readings/`, endpoint [`create_readings_batch`](../backend/glucose-ingest.md#symbol-9efcd3332d249446)) a počty uložených řádků čte [`_pocet`](#symbol-344d184b28d61362). Podle docstringu testy označené jako regresní pojistka procházely už před změnou, ostatní před ní spadly; test to nedokládá. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Devět asynchronních případů nese značku `pytest.mark.asyncio`, tři případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-575939a5e702a6bd"></a>
#### 1. Položka Juggluco odmítnuta, zbytek uložen

**ID:** `SYMBOL-575939a5e702a6bd` · **Funkce:** `63–88` · **Dekorátor:** ř. 62 · **Původní název:** `test_juggluco_polozka_odmitnuta_zbytek_ulozen`

**Příprava:** Fixture `client`, `auth_headers`, `db` a `test_user`. Tři položky z [`_r`](#symbol-9e8b01470487dae0): `libre_api` 6,2, `juggluco_bridge` 6,1 a `manual` 5,9 (10, 9 a 8 min zpět). Dávku posílá `POST` na `URL` s hlavičkami `auth_headers`.

**Požadovaný assert contract:** Stav 201; `accepted_count` 2, `duplicate_count` 0, jediná položka v `rejected_items` s indexem 1, kódem `unknown_source`, `permanent` pravda a důvodem obsahujícím `juggluco_bridge`; `rejected_unknown_source_count` 1. Podle [`_pocet`](#symbol-344d184b28d61362) má uživatel 2 řádky: po jednom `libre_api` a `manual`, žádný `juggluco_bridge`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje příjem a odmítání položek podle zdroje, ne výpočet).

<a id="symbol-ad0a608369d5d473"></a>
#### 2. Dávka jen z neznámých zdrojů není 422

**ID:** `SYMBOL-ad0a608369d5d473` · **Funkce:** `92–103` · **Dekorátor:** ř. 91 · **Původní název:** `test_cela_davka_neznamych_zdroju_neni_422`

**Příprava:** Fixture jako případ 1; dvě položky z [`_r`](#symbol-9e8b01470487dae0) se zdroji `juggluco` a `xdrip_neco`. Dávku posílá `POST` na `URL` s hlavičkami `auth_headers`.

**Požadovaný assert contract:** Stav 201; `accepted_count` 0, indexy odmítnutých `[0, 1]`, jediný kód `unknown_source`, `rejected_unknown_source_count` 2 a [`_pocet`](#symbol-344d184b28d61362) vrátí 0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje příjem a odmítání položek podle zdroje, ne výpočet).

<a id="symbol-ad3114bb6e948b7c"></a>
#### 3. Kontrakt staré APK 1.15: počty sedí

**ID:** `SYMBOL-ad3114bb6e948b7c` · **Funkce:** `107–121` · **Dekorátor:** ř. 106 · **Původní název:** `test_kontrakt_stare_apk_1_15_pocty_sedi`

**Příprava:** Fixture `client` a `auth_headers`. Nejprve se odešle samotná položka `libre_api` z [`_r`](#symbol-9e8b01470487dae0), potom dávka se stejnou položkou, `juggluco_bridge` a `dexcom_share`.

**Požadovaný assert contract:** Druhá odpověď má stav 201, `accepted_count` 1, `duplicate_count` 1 a součet přijatých, duplicitních a odmítnutých je 3; u odmítnutých je `index` celé číslo a `reason` neprázdný řetězec.

**Meze:** Že mobil 1.15 označí odeslané jen při shodě součtu, uvádí docstring; mobil se zde nečetl. Odpověď na první odeslání test nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje příjem a odmítání položek podle zdroje, ne výpočet).

<a id="symbol-af52dbcddbc23cdd"></a>
#### 4. Známé zdroje se přijmou

**ID:** `SYMBOL-af52dbcddbc23cdd` · **Funkce:** `125–137` · **Dekorátor:** ř. 124 · **Původní název:** `test_zname_zdroje_se_prijmou_vsechny`

**Příprava:** Fixture `client` a `auth_headers`. Pro zdroje z `schemas.glucose.KNOWN_GLUCOSE_SOURCES` (seřazené) po jedné položce z [`_r`](#symbol-9e8b01470487dae0) s hodnotou 6,0, posunuté o pořadí v minutách. Docstring ji označuje jako regresní pojistku.

**Požadovaný assert contract:** Stav 201, `accepted_count` rovný počtu známých zdrojů, `rejected_items` prázdné a `rejected_unknown_source_count` 0.

**Meze:** Výčet zdrojů se zde nečetl; test bere množinu tak, jak je. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje příjem a odmítání položek podle zdroje, ne výpočet).

<a id="symbol-c0362b9ac06e5034"></a>
#### 5. Hodnota mimo rozsah: odmítnutí po položce s jiným kódem

**ID:** `SYMBOL-c0362b9ac06e5034` · **Funkce:** `141–156` · **Dekorátor:** ř. 140 · **Původní název:** `test_jina_chyba_polozky_zustava_422`

**Příprava:** Fixture `client` a `auth_headers`; jediná položka z [`_r`](#symbol-9e8b01470487dae0) `libre_api` s hodnotou 50,0.

**Požadovaný assert contract:** Stav 201, kódy odmítnutých `["out_of_range"]`, `rejected_unknown_source_count` 0 a `accepted_count` 0.

**Meze:** Jméno případu zní „zůstává 422“; docstring vysvětluje, že jde o vědomou změnu PA-P1 podle rozhodnutí O138 → B a jméno zůstalo kvůli dohledatelnosti. Test 422 nevyžaduje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje příjem a odmítání položek podle zdroje, ne výpočet).

<a id="symbol-6ce611b94eee2467"></a>
#### 6. Příliš dlouhý zdroj: odmítnutí po položce jako rozbitá položka

**ID:** `SYMBOL-6ce611b94eee2467` · **Funkce:** `160–175` · **Dekorátor:** ř. 159 · **Původní název:** `test_prilis_dlouhy_zdroj_je_422`

**Příprava:** Fixture `client` a `auth_headers`; jediná položka z [`_r`](#symbol-9e8b01470487dae0) se zdrojem z 51 znaků `x` (podle docstringu delší než sloupec DB s délkou 50).

**Požadovaný assert contract:** Stav 201, odmítnuté položky jsou přesně `[("invalid_item", True)]` (kód a `permanent`) a `rejected_unknown_source_count` 0.

**Meze:** Jméno případu zní „je 422“; docstring uvádí vědomou změnu podle O138 → B. Test 422 nevyžaduje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje příjem a odmítání položek podle zdroje, ne výpočet).

<a id="symbol-1aa0484d3511b81a"></a>
#### 7. Odmítnutí je varování v logu

**ID:** `SYMBOL-1aa0484d3511b81a` · **Funkce:** `198–214` · **Dekorátor:** ř. 197 · **Původní název:** `test_odmitnuti_je_warning_v_logu`

**Příprava:** Fixture `client`, `auth_headers` a `monkeypatch`; `logger` služby `glucose_service` nahrazený špionem [`_SpionLog`](#symbol-2f3fe5f2c1913c86); dávka z [`_r`](#symbol-9e8b01470487dae0) se zdroji `libre_api` a `juggluco_bridge`.

**Požadovaný assert contract:** Stav 201. Událost `glucose.batch_item_unknown_source` je ve špionovi přesně jednou, na úrovni `warning`, s `source` `juggluco_bridge` a `error_code` `unknown_source`. Událost `glucose.batch_processed` existuje a její první výskyt má `rejected_unknown_source` 1.

**Meze:** Kód, který log zapisuje ([`GlucoseService.create_batch`](../backend/glucose-ingest.md#symbol-b4c076ab3474e09c)), se zde nečetl. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje příjem a odmítání položek podle zdroje, ne výpočet).

<a id="symbol-62f2a501f3a475b4"></a>
#### 8. Nové klíče logu jsou na allowlistu

**ID:** `SYMBOL-62f2a501f3a475b4` · **Funkce:** `217–222` · **Původní název:** `test_nove_klice_logu_jsou_na_allowlistu`

**Příprava:** Bez fixture; čte `LOG_CONTEXT_ALLOWLIST` z `utils.log_redaction`.

**Požadovaný assert contract:** Klíče `index`, `rejected_unknown_source`, `error_code` a `source` jsou v allowlistu.

**Meze:** Docstring uvádí důvod (jinak by v telemetrii zbylo jen `dropped_keys`, V5-B Předat 4). Jen přítomnost klíčů. Vazba: bez CALC karty (případ kontroluje zdrojový text, allowlist nebo tvar odpovědi, ne výpočet).

<a id="symbol-863ae67f00cd0d07"></a>
#### 9. Historická data Juggluco se dál čtou

**ID:** `SYMBOL-863ae67f00cd0d07` · **Funkce:** `245–273` · **Dekorátor:** ř. 244 · **Původní název:** `test_historicka_juggluco_data_se_ctou`

**Příprava:** Fixture `client`, `auth_headers`, `db` a `test_user`; [`_historie`](#symbol-d272e290b4e3e440) vloží 36 dvojic řádků `juggluco_bridge` a `libre_api`. Docstring ji označuje jako regresní pojistku (NEW22).

**Požadovaný assert contract:** `GET` na `URL` s limitem 1440 (endpoint [`list_readings`](../backend/glucose-ingest.md#symbol-cd94dc81ba56e814)) vrátí 200 a mezi zdroji položek je `juggluco_bridge`. Pět dalších `GET` (`cgm-stats` za 1 den, `data-quality`, `daily-tir`, `report-data` a `agp-data` za 7 dní) vrátí 200. CSV `/api/v1/export/csv/cgm` i export `/api/v1/data/export` ve formátu JSON vrátí 200 a obsahují `juggluco_bridge`. Podle [`_pocet`](#symbol-344d184b28d61362) zůstává 36 řádků `juggluco_bridge`.

**Meze:** U pěti statistických a exportních cest test kontroluje jen stav 200, ne obsah. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje příjem a odmítání položek podle zdroje, ne výpočet).

<a id="symbol-2c9ed4d2f7d9dfc8"></a>
#### 10. Uložená priorita Juggluco = bez priority

**ID:** `SYMBOL-2c9ed4d2f7d9dfc8` · **Funkce:** `280–289` · **Původní název:** `test_ulozena_priorita_juggluco_je_bez_priority`

**Příprava:** Bez fixture; pro preferenci `juggluco` a `juggluco_bridge` v režimu `prefer` volá [`parse_preference`](../backend/cgm-zdroje.md#symbol-2db601c874e24730), [`preferred_source_values`](../backend/cgm-zdroje.md#symbol-661484ca32bbea1a) a [`normalize_preference_payload`](../backend/cgm-zdroje.md#symbol-e580d95e147237a0).

**Požadovaný assert contract:** Pro obě hodnoty: rozparsovaná preference má `is_latest` pravda a rovná se `DEFAULT_PREFERENCE`, preferované zdroje jsou `None` a normalizace nového payloadu s touto preferencí vrátí `None` (podle komentáře takovou prioritu nejde uložit).

**Meze:** Jen tyto dvě hodnoty preference. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-3f8ae017021d5c89"></a>
#### 11. Výběr pro alarm ignoruje Juggluco a bere Libre

**ID:** `SYMBOL-3f8ae017021d5c89` · **Funkce:** `292–309` · **Původní název:** `test_alarmovy_vyber_ignoruje_juggluco_a_bere_libre`

**Příprava:** Bez fixture; dva body jako `SimpleNamespace`: `juggluco_bridge` 3,1 před 1 min a `libre_api` 3,4 před 2 min; preference `juggluco`; [`select_for_alarm`](../backend/cgm-zdroje.md#symbol-6fd7dfff1802899b) s týmž `now`.

**Požadovaný assert contract:** Vybraný bod existuje, má `source_id` `libre_linkup` a hodnotu 3,4 (`pytest.approx`).

**Meze:** Že hypo alarm z Libre pořád přijde, uvádí jen docstring; alarm se zde nespouští. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-6dbc5d8594464772"></a>
#### 12. Hypo-risk s uloženou prioritou Juggluco nespadne

**ID:** `SYMBOL-6dbc5d8594464772` · **Funkce:** `313–332` · **Dekorátor:** ř. 312 · **Původní název:** `test_hypo_risk_s_ulozenou_prioritou_juggluco`

**Příprava:** Fixture `client`, `auth_headers`, `db` a `test_user`; `UserProfile` s preferencí `juggluco` a šest dvojic řádků: `libre_api` 5,0 až 4,5 a `juggluco_bridge` 9,0, po 5 min.

**Požadovaný assert contract:** `GET /api/v1/statistics/hypo-risk` vrátí stav 200.

**Meze:** Že skóre použije Libre, uvádí jen docstring; test obsah odpovědi nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-v5z2-neznamy-zdroj-po-polozkach-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v5z2_neznamy_zdroj_po_polozkach_2026_09_26.py` · **Umístění:** `1–332` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V5-Z2, NEW22 a P4 (c), rozhodnutí majitele O2 a zásada O2 c; pět hlídaných bodů. Importuje `uuid`, `datetime`, `pytest`, `sqlalchemy.func` a `select` a modely `GlucoseReading` a `UserProfile`. Konstanta `URL` nemá vlastní identitu.

<a id="symbol-9e8b01470487dae0"></a>
#### `_r`

**ID:** `SYMBOL-9e8b01470487dae0` · **Umístění:** `38–46` · **Role:** pomocná definice

Vstupy hodnota, zdroj a jménem počet minut zpět (výchozí 0). Vrátí položku dávky: hodnota, čas UTC posunutý o zadané minuty v ISO tvaru, zdroj a náhodný `idempotency_key`. Podle výskytu jména ve zdroji ho používá 7 z 12 případů modulu (č. 1, 2, 3, 4, 5, 6, 7).

<a id="symbol-344d184b28d61362"></a>
#### `_pocet`

**ID:** `SYMBOL-344d184b28d61362` · **Umístění:** `49–55` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele a volitelně zdroj. Vrátí počet řádků `GlucoseReading` uživatele, se zdrojem jen těch daného zdroje. Podle výskytu jména ve zdroji ho používají 3 z 12 případů modulu (č. 1, 2, 9).

<a id="symbol-2f3fe5f2c1913c86"></a>
#### `_SpionLog`

**ID:** `SYMBOL-2f3fe5f2c1913c86` · **Umístění:** `182–194` · **Role:** pomocná definice

Špion loggeru, který zaznamená volání úrovní `warning`, `info`, `error`, `debug` a `exception` jako trojice úroveň, událost a parametry. Podle výskytu jména ve zdroji ho používá 1 z 12 případů modulu (č. 7).

<a id="symbol-78061387f0de8647"></a>
#### `_SpionLog.__init__` (metoda)

**ID:** `SYMBOL-78061387f0de8647` · **Umístění:** `183–184` · **Role:** pomocná definice · **Vlastník:** [`_SpionLog`](#symbol-2f3fe5f2c1913c86)

Bez vstupů; založí prázdný seznam `udalosti`.

<a id="symbol-67fc819f1012ee33"></a>
#### `_SpionLog._zapis` (metoda)

**ID:** `SYMBOL-67fc819f1012ee33` · **Umístění:** `186–189` · **Role:** pomocná definice · **Vlastník:** [`_SpionLog`](#symbol-2f3fe5f2c1913c86)

Vstup úroveň; vrátí vnořenou funkci [`_SpionLog._zapis.f`](#symbol-c87eb919877cd2fc), která zápis provede.

<a id="symbol-c87eb919877cd2fc"></a>
#### `_SpionLog._zapis.f` (vnořená funkce)

**ID:** `SYMBOL-c87eb919877cd2fc` · **Umístění:** `187–188` · **Role:** pomocná definice · **Vlastník:** [`_SpionLog._zapis`](#symbol-67fc819f1012ee33)

Vnořená funkce; vstup událost a jménem parametry. Připíše do `udalosti` trojici úroveň, událost a parametry. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_SpionLog._zapis`) na ř. 189.

<a id="symbol-c194fa4bf7db967c"></a>
#### `_SpionLog.__getattr__` (metoda)

**ID:** `SYMBOL-c194fa4bf7db967c` · **Umístění:** `191–194` · **Role:** pomocná definice · **Vlastník:** [`_SpionLog`](#symbol-2f3fe5f2c1913c86)

Pro jména `warning`, `info`, `error`, `debug` a `exception` vrátí zapisovač z `_zapis`, jiné jméno vyvolá `AttributeError`.

<a id="symbol-d272e290b4e3e440"></a>
#### `_historie`

**ID:** `SYMBOL-d272e290b4e3e440` · **Umístění:** `229–241` · **Role:** pomocná definice

Asynchronní; vstupy session a ID uživatele. Vloží 36 časů po 5 min (od 30 min zpět), v každém řádek `juggluco_bridge` (6,0 až 7,2) a `libre_api` (6,1 až 7,0), a provede `flush`. Podle výskytu jména ve zdroji ho používá 1 z 12 případů modulu (č. 9).

## Modul 3: `test_v5z2_zbytky_predat_2026_09_26.py`

**Zdroj:** `backend/tests/test_v5z2_zbytky_predat_2026_09_26.py`

Serverový modul hlídá podle docstringu zbytky „Předat“ z auditu vlny V5 pro backend: týdenní úklid [`cleanup_all`](../backend/uklid-dat.md#symbol-66e45c4e57448385) dočistí koš po smazaných účtech a zopakuje nedokončený výmaz de-id artefaktů s commitem (Předat 2), odpověď `DELETE /account` nese `files_cleanup_pending` (Předat 3), nové klíče logu jsou na allowlistu kromě `trash_path` (Předat 4), podklad pro právníka odkazuje na existující testy (Předat 5) a [`GarminService.sync_all_users`](../backend/garmin-denni-souhrny.md#symbol-fb73603cb5ac25f6) přeskočí deaktivovaný účet (Předat 6). K tomu V2b-4 / O60 (deduplikace výsledků Open Food Facts podle čárového kódu, jinak podle jména) a V2b-7 / O67 (`PUT /meals/{id}` s explicitním `carbs_grams: null` znamená „nevím“). Konstanta `REPO` je kořen repozitáře (dva adresáře nad souborem testu). Docstring modulu tvrdí, že každý test před opravou spadne, kromě regresních pojistek; test to nedokládá. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) a [`test_category`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-11a619401b8e5a01) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Osm asynchronních případů nese značku `pytest.mark.asyncio`, dva jsou synchronní. Případ podkladu pro právníka (Předat 5) je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód.

### Dohledatelné test cases

<a id="symbol-b103378aa37b5e4d"></a>
#### 1. Týdenní úklid dočistí koš a nedokončený výmaz

**ID:** `SYMBOL-b103378aa37b5e4d` · **Funkce:** `60–109` · **Dekorátor:** ř. 59 · **Původní název:** `test_cleanup_all_docisti_kos_a_nedokonceny_vymaz`

**Příprava:** Fixture `db`, `monkeypatch` a `tmp_path`. V koši `settings.upload_dir/.trash` položka `999999-…` s `foto.webp`; dočasný soubor artefaktu zaregistrovaný [`register_artifact`](../backend/training-suppression.md#symbol-73ad1ff8c44302c1) pro subjekt, který [`suppress_subject`](../backend/training-suppression.md#symbol-8d6a1ed4cd62af63) potlačí. Osm ostatních úklidových funkcí modulu `cleanup_tasks` (smazané události, prošlé tokeny, logy událostí, chyb a notifikací, realtime a CIQ vzorky Garmin a audit růstu glykémií) nahradí vnořená [`test_cleanup_all_docisti_kos_a_nedokonceny_vymaz._nic`](#symbol-6643254356464b18), `AsyncSessionLocal` lambda vracející [`_SessionShim`](#symbol-b612acd2b02ed51b) nad testovací session a `db.commit` vnořená [`test_cleanup_all_docisti_kos_a_nedokonceny_vymaz._commit`](#symbol-501e8af2b0c82cc2), která volání počítá. Potom [`cleanup_all`](../backend/uklid-dat.md#symbol-66e45c4e57448385); ve `finally` se smaže celý `.trash`.

**Požadovaný assert contract:** Fotka v koši neexistuje; artefakt má po `refresh` vyplněné `deleted_at`, soubor artefaktu neexistuje a seznam commitů není prázdný.

**Meze:** Docstring popisuje volání [`uklid_kose`](../backend/vlastni-data.md#symbol-96d50bb60005b013) a [`opakuj_nedokonceny_vymaz`](../backend/training-suppression.md#symbol-f63e393dab6d476b) uvnitř úklidu; test je nevolá přímo, sleduje jen výsledek celého [`cleanup_all`](../backend/uklid-dat.md#symbol-66e45c4e57448385). Kolik commitů proběhlo, nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje zapojení úklidu, ne výpočet).

<a id="symbol-2233ebc95d9e8996"></a>
#### 2. Selhání dočištění neshodí ostatní úklid

**ID:** `SYMBOL-2233ebc95d9e8996` · **Funkce:** `113–145` · **Dekorátor:** ř. 112 · **Původní název:** `test_uklid_zbytku_selhani_neshodi_ostatni_uklid`

**Příprava:** Fixture `monkeypatch`. Osm ostatních úklidových funkcí modulu `cleanup_tasks` (smazané události, prošlé tokeny, logy událostí, chyb a notifikací, realtime a CIQ vzorky Garmin a audit růstu glykémií) nahradí vnořený špion [`test_uklid_zbytku_selhani_neshodi_ostatni_uklid._spion`](#symbol-a75116f1fac43399), který zapisuje jejich jména; `uklid_kose` služby nahradí [`test_uklid_zbytku_selhani_neshodi_ostatni_uklid._spadne`](#symbol-4d322b35a40e5f60) (vyvolá `OSError`) a `AsyncSessionLocal` lambda vracející [`test_uklid_zbytku_selhani_neshodi_ostatni_uklid._Rozbita`](#symbol-13c6c9b096a7543a). Potom [`cleanup_all`](../backend/uklid-dat.md#symbol-66e45c4e57448385). Docstring ji označuje jako regresní pojistku tvaru.

**Požadovaný assert contract:** Volání nevyvolá výjimku a mezi zavolanými jmény jsou `audit_glucose_readings_growth` a `cleanup_garmin_ciq_samples`.

**Meze:** Že chybu zapíše `logger.exception`, uvádí jen docstring; test log nečte. Ostatních šest jmen nekontroluje. Zda se náhrada `_spadne` vůbec zavolá, test nesleduje. Vazba: bez CALC karty (případ kontroluje zapojení úklidu, ne výpočet).

<a id="symbol-24804052ac3dd7a0"></a>
#### 3. Smazání účtu vrací files_cleanup_pending

**ID:** `SYMBOL-24804052ac3dd7a0` · **Funkce:** `153–177` · **Dekorátor:** ř. 152 · **Původní název:** `test_smazani_uctu_vraci_files_cleanup_pending`

**Příprava:** Fixture `client`, `auth_headers` a `monkeypatch`. [`DataSubjectService.require_password_reauth`](../backend/vlastni-data.md#symbol-9584e7da2917fc09) nahradí vnořená [`test_smazani_uctu_vraci_files_cleanup_pending._reauth`](#symbol-16286984691e4ec2) (nic nekontroluje) a [`DataSubjectService.hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca) vnořená [`test_smazani_uctu_vraci_files_cleanup_pending._hard_delete`](#symbol-01506e3b4d96f013) s pevným výsledkem. Požadavek `DELETE /api/v1/account` s potvrzením a heslem (hodnota se neopisuje).

**Požadovaný assert contract:** Stav 200, `files_deleted` 1 (podle komentáře ho čte mobil) a `files_cleanup_pending` 2.

**Meze:** Skutečné smazání ani ověření hesla neprobíhá; test kontroluje jen předání polí výsledku do odpovědi. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje smazání účtu, koš a soubory, ne výpočet).

<a id="symbol-7cf33d431e76fa05"></a>
#### 4. Allowlist logu nese nové klíče V5-B bez cesty koše

**ID:** `SYMBOL-7cf33d431e76fa05` · **Funkce:** `184–193` · **Původní název:** `test_allowlist_nese_nove_klice_v5b_bez_cesty_kose`

**Příprava:** Bez fixture; `LOG_CONTEXT_ALLOWLIST` a [`redact_log_context`](../backend/logovani-a-redakce.md#symbol-00506a2d4f98c61e) z `utils.log_redaction`.

**Požadovaný assert contract:** Klíče `files_pending`, `artifacts_failed`, `potlaceno`, `zablokovano` a `vadne_radky` v allowlistu jsou, `trash_path` ne. Redakce kontextu s `files_pending` 2 a cestou v koši vrátí text `files_pending=2` a jeden zahozený klíč.

**Meze:** Podle komentáře nese cesta v koši ID uživatele. Vazba: bez CALC karty (případ kontroluje zdrojový text, allowlist nebo tvar odpovědi, ne výpočet).

<a id="symbol-902ad25ea2abc648"></a>
#### 5. Přesunuto do soukromé části testu

**ID:** `SYMBOL-902ad25ea2abc648` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_podklad_pro_pravnika_odkazuje_na_existujici_testy`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_v5z2_zbytky_predat_2026_09_26.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-a8d29602bff07b17"></a>
#### 6. Garmin sync_all_users přeskočí deaktivovaný účet

**ID:** `SYMBOL-a8d29602bff07b17` · **Funkce:** `209–233` · **Dekorátor:** ř. 208 · **Původní název:** `test_garmin_sync_all_users_preskoci_deaktivovany_ucet`

**Příprava:** Fixture `db` a `monkeypatch`. Dva uživatelé z [`_user`](#symbol-c72bb246f70a59e6), druhý s `is_active` nepravda; oba s aktivním `GarminConnection` (e-mail atrapy, doména se neopisuje). `GarminService` s náhodným klíčem Fernet; [`GarminService.fetch_today`](../backend/garmin-denni-souhrny.md#symbol-de11f4712e9a422c) nahradí vnořený špion [`test_garmin_sync_all_users_preskoci_deaktivovany_ucet._spion`](#symbol-cb6c595e54aa1588), který zapisuje ID uživatele. Potom [`GarminService.sync_all_users`](../backend/garmin-denni-souhrny.md#symbol-fb73603cb5ac25f6).

**Požadovaný assert contract:** ID deaktivovaného uživatele mezi zavolanými není, ID aktivního ano.

**Meze:** Skutečné stahování z Garminu neprobíhá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje strop a počítání pokusů a dní stahování Garmin, ne výpočetní kartu).

<a id="symbol-8a453f10f5db4f69"></a>
#### 7. Hledání ukáže oba výrobky stejného jména

**ID:** `SYMBOL-8a453f10f5db4f69` · **Funkce:** `271–294` · **Dekorátor:** ř. 270 · **Původní název:** `test_hledani_ukaze_oba_vyrobky_stejneho_jmena`

**Příprava:** Fixture `db` a `monkeypatch`. V cache `PublicFood` výrobek A (EAN 8590000000011, 5 g/100 g); atrapa klienta [`_OffKlient`](#symbol-9d4d8169c1c1095e) vrátí výsledky z [`_off`](#symbol-b51421ceaa8c9f0f): A znovu a B se stejným jménem (EAN 8590000000028, 12 g/100 g). `httpx.AsyncClient` modulu služby nahradí [`_OffKlient`](#symbol-9d4d8169c1c1095e) a [`_can_search_off`](../backend/potraviny-hledani.md#symbol-c08afa6c49b5ccfe) lambda vracející pravdu; potom [`search_foods`](../backend/potraviny-hledani.md#symbol-d868887fa9ff544f) s limitem 20.

**Požadovaný assert contract:** Kód A je mezi čárovými kódy výsledků přesně jednou a kód B je mezi nimi.

**Meze:** Pořadí výsledků ani sacharidy nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje hledání potravin nebo zápis sacharidů jídla, ne výpočet).

<a id="symbol-d477700f14805967"></a>
#### 8. Bez čárového kódu dál deduplikace podle jména

**ID:** `SYMBOL-d477700f14805967` · **Funkce:** `298–310` · **Dekorátor:** ř. 297 · **Původní název:** `test_hledani_bez_barcode_dal_dedup_podle_jmena`

**Příprava:** Fixture `db` a `monkeypatch`. V cache `PublicFood` „Rohlík v5z2“ bez čárového kódu; atrapa [`_OffKlient`](#symbol-9d4d8169c1c1095e) vrátí položku stejného jména s kódem `None`; nahrazení jako v případu 7 a [`search_foods`](../backend/potraviny-hledani.md#symbol-d868887fa9ff544f). Docstring ji označuje jako regresní pojistku.

**Požadovaný assert contract:** Jméno „Rohlík v5z2“ je mezi jmény výsledků přesně jednou.

**Meze:** Docstring odkazuje na mobilní `klicPotraviny`; mobil se zde nečetl. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje hledání potravin nebo zápis sacharidů jídla, ne výpočet).

<a id="symbol-9ddb1805045ced36"></a>
#### 9. PUT jídla s explicitním null = „nevím“

**ID:** `SYMBOL-9ddb1805045ced36` · **Funkce:** `331–343` · **Dekorátor:** ř. 330 · **Původní název:** `test_put_meal_explicitni_null_je_nevim`

**Příprava:** Fixture `client`, `auth_headers`, `test_category` a `db`; jídlo z [`_jidlo`](#symbol-36f79d57c9603514) s 20 g sacharidů; `PUT /api/v1/meals/{id}` ([`update_meal`](../backend/katalog-routery.md#symbol-75591f5bbde89144)) s `carbs_grams` `None`.

**Požadovaný assert contract:** Stav 200 a `carbs_grams` v odpovědi `None`; řádek `Meal` v DB má po `refresh` `carbs_grams` `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje hledání potravin nebo zápis sacharidů jídla, ne výpočet).

<a id="symbol-94e7dae632965b82"></a>
#### 10. PUT jídla bez pole sacharidů je beze změny

**ID:** `SYMBOL-94e7dae632965b82` · **Funkce:** `347–354` · **Dekorátor:** ř. 346 · **Původní název:** `test_put_meal_bez_pole_carbs_je_beze_zmeny`

**Příprava:** Fixture `client`, `auth_headers` a `test_category`; jídlo z [`_jidlo`](#symbol-36f79d57c9603514) s 20 g; `PUT` jen s `is_favorite` a potom `PUT` s `carbs_grams` 35. Docstring ji označuje jako regresní pojistku.

**Požadovaný assert contract:** První odpověď má stav 200 a `carbs_grams` 20,0; druhá má `carbs_grams` 35,0.

**Meze:** Stav druhé odpovědi ani DB test nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje hledání potravin nebo zápis sacharidů jídla, ne výpočet).

<a id="symbol-b08d16bf5c13bace"></a>
#### 11. Dočištění je zapojené v cleanup_all

**ID:** `SYMBOL-b08d16bf5c13bace` · **Funkce:** `357–365` · **Původní název:** `test_dohled_uklid_je_v_cleanup_all`

**Příprava:** Bez fixture; zdroj [`cleanup_all`](../backend/uklid-dat.md#symbol-66e45c4e57448385) přes `inspect.getsource`.

**Požadovaný assert contract:** Text funkce obsahuje volání `cleanup_erasure_leftovers()` ([`cleanup_erasure_leftovers`](../backend/uklid-dat.md#symbol-30d0266c3dfed830)) a soubor modulu se jmenuje `cleanup_tasks.py`.

**Meze:** Jen textová kontrola; že úklid volá cron, uvádí docstring. Vazba: bez CALC karty (případ kontroluje zapojení úklidu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-v5z2-zbytky-predat-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v5z2_zbytky_predat_2026_09_26.py` · **Umístění:** `1–365` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V5-Z2, zbytky z PREDAT pro backend (Předat 2 až 6, V2b-4 / O60, V2b-7 / O67). Importuje `os`, `shutil`, `pathlib.Path`, `pytest`, `sqlalchemy.select`, `config.settings`, model `User` a [`hash_password`](../backend/bezpecnost-zaklad.md#symbol-01977355222ec082). Konstanta `REPO` nemá vlastní identitu.

<a id="symbol-b612acd2b02ed51b"></a>
#### `_SessionShim`

**ID:** `SYMBOL-b612acd2b02ed51b` · **Umístění:** `34–42` · **Role:** pomocná definice

Atrapa kontextového správce session: obalí předanou session a při vstupu ji vrátí. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 1).

<a id="symbol-2bc0c6360c5a6eea"></a>
#### `_SessionShim.__init__` (metoda)

**ID:** `SYMBOL-2bc0c6360c5a6eea` · **Umístění:** `35–36` · **Role:** pomocná definice · **Vlastník:** [`_SessionShim`](#symbol-b612acd2b02ed51b)

Vstup session; uloží ji do `_db`.

<a id="symbol-a60a00b7c16b88df"></a>
#### `_SessionShim.__aenter__` (metoda)

**ID:** `SYMBOL-a60a00b7c16b88df` · **Umístění:** `38–39` · **Role:** pomocná definice · **Vlastník:** [`_SessionShim`](#symbol-b612acd2b02ed51b)

Asynchronní; vrátí uloženou session.

<a id="symbol-6050594b995dccff"></a>
#### `_SessionShim.__aexit__` (metoda)

**ID:** `SYMBOL-6050594b995dccff` · **Umístění:** `41–42` · **Role:** pomocná definice · **Vlastník:** [`_SessionShim`](#symbol-b612acd2b02ed51b)

Asynchronní; vrátí nepravdu, takže výjimku nepotlačí.

<a id="symbol-c72bb246f70a59e6"></a>
#### `_user`

**ID:** `SYMBOL-c72bb246f70a59e6` · **Umístění:** `45–52` · **Role:** pomocná definice

Asynchronní; vstupy session, jméno a jménem `aktivni` (výchozí pravda). Založí `User` s e-mailem na syntetické doméně (doména se neopisuje), otiskem testovacího hesla z [`hash_password`](../backend/bezpecnost-zaklad.md#symbol-01977355222ec082) (hodnota se neopisuje) a zadaným `is_active`, provede `flush` a vrátí ho. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 6).

<a id="symbol-6643254356464b18"></a>
#### `test_cleanup_all_docisti_kos_a_nedokonceny_vymaz._nic` (vnořená funkce)

**ID:** `SYMBOL-6643254356464b18` · **Umístění:** `87–88` · **Role:** pomocná definice · **Vlastník:** [případ 3.1 `test_cleanup_all_docisti_kos_a_nedokonceny_vymaz`](#symbol-b103378aa37b5e4d)

Vnořená asynchronní náhrada úklidové funkce, definovaná v cyklu přes osm jmen; přijme libovolné argumenty a vrátí `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 89.

<a id="symbol-501e8af2b0c82cc2"></a>
#### `test_cleanup_all_docisti_kos_a_nedokonceny_vymaz._commit` (vnořená funkce)

**ID:** `SYMBOL-501e8af2b0c82cc2` · **Umístění:** `94–96` · **Role:** pomocná definice · **Vlastník:** [případ 3.1 `test_cleanup_all_docisti_kos_a_nedokonceny_vymaz`](#symbol-b103378aa37b5e4d)

Vnořená asynchronní náhrada `db.commit`: připíše 1 do seznamu commitů a zavolá původní `commit`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 98.

<a id="symbol-a75116f1fac43399"></a>
#### `test_uklid_zbytku_selhani_neshodi_ostatni_uklid._spion` (vnořená funkce)

**ID:** `SYMBOL-a75116f1fac43399` · **Umístění:** `125–126` · **Role:** pomocná definice · **Vlastník:** [případ 3.2 `test_uklid_zbytku_selhani_neshodi_ostatni_uklid`](#symbol-2233ebc95d9e8996)

Vnořená asynchronní náhrada úklidové funkce; jméno z cyklu si váže výchozím argumentem `_j` a připíše ho do seznamu zavolaných. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 127.

<a id="symbol-4d322b35a40e5f60"></a>
#### `test_uklid_zbytku_selhani_neshodi_ostatni_uklid._spadne` (vnořená funkce)

**ID:** `SYMBOL-4d322b35a40e5f60` · **Umístění:** `129–130` · **Role:** pomocná definice · **Vlastník:** [případ 3.2 `test_uklid_zbytku_selhani_neshodi_ostatni_uklid`](#symbol-2233ebc95d9e8996)

Vnořená synchronní funkce bez argumentů; vyvolá `OSError` („disk“). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 133.

<a id="symbol-13c6c9b096a7543a"></a>
#### `test_uklid_zbytku_selhani_neshodi_ostatni_uklid._Rozbita` (vnořená třída)

**ID:** `SYMBOL-13c6c9b096a7543a` · **Umístění:** `135–140` · **Role:** pomocná definice · **Vlastník:** [případ 3.2 `test_uklid_zbytku_selhani_neshodi_ostatni_uklid`](#symbol-2233ebc95d9e8996)

Vnořená atrapa kontextového správce session, jejíž vstup selže. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 142.

<a id="symbol-5f27441bda40e1ea"></a>
#### `test_uklid_zbytku_selhani_neshodi_ostatni_uklid._Rozbita.__aenter__` (metoda)

**ID:** `SYMBOL-5f27441bda40e1ea` · **Umístění:** `136–137` · **Role:** pomocná definice · **Vlastník:** [`test_uklid_zbytku_selhani_neshodi_ostatni_uklid._Rozbita`](#symbol-13c6c9b096a7543a)

Asynchronní; vyvolá `RuntimeError` („db pryč“).

<a id="symbol-3b25425d0b930370"></a>
#### `test_uklid_zbytku_selhani_neshodi_ostatni_uklid._Rozbita.__aexit__` (metoda)

**ID:** `SYMBOL-3b25425d0b930370` · **Umístění:** `139–140` · **Role:** pomocná definice · **Vlastník:** [`test_uklid_zbytku_selhani_neshodi_ostatni_uklid._Rozbita`](#symbol-13c6c9b096a7543a)

Asynchronní; vrátí nepravdu.

<a id="symbol-16286984691e4ec2"></a>
#### `test_smazani_uctu_vraci_files_cleanup_pending._reauth` (vnořená funkce)

**ID:** `SYMBOL-16286984691e4ec2` · **Umístění:** `156–157` · **Role:** pomocná definice · **Vlastník:** [případ 3.3 `test_smazani_uctu_vraci_files_cleanup_pending`](#symbol-24804052ac3dd7a0)

Vnořená asynchronní náhrada metody opětovného ověření heslem; přijme libovolné argumenty a vrátí `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 168.

<a id="symbol-01506e3b4d96f013"></a>
#### `test_smazani_uctu_vraci_files_cleanup_pending._hard_delete` (vnořená funkce)

**ID:** `SYMBOL-01506e3b4d96f013` · **Umístění:** `159–166` · **Role:** pomocná definice · **Vlastník:** [případ 3.3 `test_smazani_uctu_vraci_files_cleanup_pending`](#symbol-24804052ac3dd7a0)

Vnořená asynchronní náhrada metody smazání; vrátí pevný slovník: smazané 3 glykémie, `files_deleted` 1, `files_cleanup_pending` 2, `training_suppressed` pravda a `artifacts_purged` 0. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 169.

<a id="symbol-cb6c595e54aa1588"></a>
#### `test_garmin_sync_all_users_preskoci_deaktivovany_ucet._spion` (vnořená funkce)

**ID:** `SYMBOL-cb6c595e54aa1588` · **Umístění:** `227–228` · **Role:** pomocná definice · **Vlastník:** [případ 3.6 `test_garmin_sync_all_users_preskoci_deaktivovany_ucet`](#symbol-a8d29602bff07b17)

Vnořená asynchronní náhrada `fetch_today`; připíše ID uživatele do seznamu zavolaných. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 230.

<a id="symbol-0c880d65cabefcb1"></a>
#### `_OffOdpoved`

**ID:** `SYMBOL-0c880d65cabefcb1` · **Umístění:** `240–247` · **Role:** pomocná definice

Atrapa odpovědi Open Food Facts se stavem 200 (atribut třídy `status_code`), která v `json` vrací slovník s klíčem `products`. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nevolá přímo; používá ho helper [`_OffKlient`](#symbol-9d4d8169c1c1095e).

<a id="symbol-a87474555a78f2ee"></a>
#### `_OffOdpoved.__init__` (metoda)

**ID:** `SYMBOL-a87474555a78f2ee` · **Umístění:** `243–244` · **Role:** pomocná definice · **Vlastník:** [`_OffOdpoved`](#symbol-0c880d65cabefcb1)

Vstup seznam produktů; uloží ho.

<a id="symbol-f8a755ef8b298b3c"></a>
#### `_OffOdpoved.json` (metoda)

**ID:** `SYMBOL-f8a755ef8b298b3c` · **Umístění:** `246–247` · **Role:** pomocná definice · **Vlastník:** [`_OffOdpoved`](#symbol-0c880d65cabefcb1)

Vrátí slovník `{"products": …}` s uloženými produkty.

<a id="symbol-9d4d8169c1c1095e"></a>
#### `_OffKlient`

**ID:** `SYMBOL-9d4d8169c1c1095e` · **Umístění:** `250–263` · **Role:** pomocná definice

Atrapa `httpx.AsyncClient`: seznam produktů je atribut třídy `produkty`, který případy přepisují. Podle výskytu jména ve zdroji ho používají 2 z 11 případů modulu (č. 7, 8).

<a id="symbol-4329afa3c93ef895"></a>
#### `_OffKlient.__init__` (metoda)

**ID:** `SYMBOL-4329afa3c93ef895` · **Umístění:** `253–254` · **Role:** pomocná definice · **Vlastník:** [`_OffKlient`](#symbol-9d4d8169c1c1095e)

Přijme libovolné argumenty a nic neuloží.

<a id="symbol-bedf4abb18568446"></a>
#### `_OffKlient.__aenter__` (metoda)

**ID:** `SYMBOL-bedf4abb18568446` · **Umístění:** `256–257` · **Role:** pomocná definice · **Vlastník:** [`_OffKlient`](#symbol-9d4d8169c1c1095e)

Asynchronní; vrátí sám sebe.

<a id="symbol-bac856e062f28fef"></a>
#### `_OffKlient.__aexit__` (metoda)

**ID:** `SYMBOL-bac856e062f28fef` · **Umístění:** `259–260` · **Role:** pomocná definice · **Vlastník:** [`_OffKlient`](#symbol-9d4d8169c1c1095e)

Asynchronní; vrátí nepravdu.

<a id="symbol-ff5b085de3b28367"></a>
#### `_OffKlient.get` (metoda)

**ID:** `SYMBOL-ff5b085de3b28367` · **Umístění:** `262–263` · **Role:** pomocná definice · **Vlastník:** [`_OffKlient`](#symbol-9d4d8169c1c1095e)

Asynchronní; přijme libovolné argumenty a vrátí [`_OffOdpoved`](#symbol-0c880d65cabefcb1) s produkty třídy.

<a id="symbol-b51421ceaa8c9f0f"></a>
#### `_off`

**ID:** `SYMBOL-b51421ceaa8c9f0f` · **Umístění:** `266–267` · **Role:** pomocná definice

Vstupy kód, jméno a sacharidy na 100 g. Vrátí produkt ve tvaru Open Food Facts (`code`, `product_name`, `nutriments.carbohydrates_100g`). Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 7).

<a id="symbol-36f79d57c9603514"></a>
#### `_jidlo`

**ID:** `SYMBOL-36f79d57c9603514` · **Umístění:** `317–327` · **Role:** pomocná definice

Asynchronní; vstupy klient, hlavičky, kategorie a sacharidy (výchozí 20,0). Pošle `POST /api/v1/meals/` s náhodným klíčem `palacinky_v5z2_…`, jménem „Palačinky v5z2“, kategorií, výchozí porcí 2 ks a zadanými sacharidy; vyžaduje stav 200 nebo 201 a vrátí `id` z odpovědi. Podle výskytu jména ve zdroji ho používají 2 z 11 případů modulu (č. 9, 10).

## Modul 4: `test_v6z_uklid_2026_09_26.py`

**Zdroj:** `backend/tests/test_v6z_uklid_2026_09_26.py`

Serverový modul hlídá podle docstringu výzkumné pojistky Modelu C ze závěrečného úklidu auditu (26. 9. 2026): sealed holdout M2 a noční potvrzovací skripty se s labelem v2 nespustí a verze labelu vstupuje do klíče predikční plochy i do výstupu skriptů (Předat V6-A 1 a 3); maska „dávka má L2“ ve skriptu `model_b_l2_safety_audit` se řídí labelem v2 (INT07), ne začátkem běhu nad celou řadou (Předat V6-A 2). Podle docstringu jde o offline výzkum bez vlivu na dávky a alarmy a testy nesahají na DB. Případy importují skripty (`scripts.…`), nahrazují v nich kroky přes `monkeypatch` a čekají `RuntimeError` se slovem „label“; zástupný krok [`_stop`](#symbol-ba03d386fe22218b) vyvolá [`_DosloSeDal`](#symbol-73196dd91d2946bd), kdyby skript prošel za pojistku. Konstanty `UTC` a `T0` (1. 1. 2026 8:00 UTC) nemají vlastní identitu. Vlastní fixture [`setup_schema`](#symbol-85c59612707f176e) stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže se schéma testovací databáze pro modul nezakládá. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-da7e5b43acab1b50"></a>
#### 1. Pojistka historického labelu odmítne v2

**ID:** `SYMBOL-da7e5b43acab1b50` · **Funkce:** `48–51` · **Původní název:** `test_pojistka_labelu_odmitne_v2`

**Příprava:** Bez fixture; konstanty `MODEL_C_LABEL_VERSION` a `MODEL_C_HISTORICAL_LABEL_VERSION_V1` a [`require_historical_label_lineage`](../backend/model-bc-kontrakty.md#symbol-57b45056d072249e) z `services.model_c_data_contract`.

**Požadovaný assert contract:** Aktuální verze labelu se liší od historické v1 a volání pojistky s argumentem `test` skončí `RuntimeError` se zprávou obsahující „label“.

**Meze:** Hodnoty verzí se zde neopisují ani nehodnotí. Vazba: bez CALC karty (případ kontroluje pojistku verze labelu ve výzkumném skriptu, ne výpočet).

<a id="symbol-f3fa65a0b2b47563"></a>
#### 2. M2 main se s labelem v2 nespustí

**ID:** `SYMBOL-f3fa65a0b2b47563` · **Funkce:** `54–62` · **Původní název:** `test_m2_main_se_s_labelem_v2_nespusti`

**Příprava:** Fixture `monkeypatch`; skript `scripts.model_c_m2_sealed_holdout`: `_refuse_existing_outputs` nahradí lambda, `_verify_frozen_spec` zástupce [`_stop`](#symbol-ba03d386fe22218b), `sys.argv` `m2 --preflight-only`; potom [`main`](../backend/model-c-m2.md#symbol-ba1871435c7354fd).

**Požadovaný assert contract:** Volání `main()` skončí `RuntimeError` se zprávou obsahující „label“.

**Meze:** Podle komentáře by bez pojistky `main` pokračoval na ověření specifikace. Pojistku v kódu skriptu test nečte; dokládá jen, že `main()` skončí touto výjimkou dřív, než dojde na nahrazený krok. Vazba: bez CALC karty (případ kontroluje pojistku verze labelu ve výzkumném skriptu, ne výpočet).

<a id="symbol-0a99ed1ebfa1a36c"></a>
#### 3. Klíč predikční plochy M2 nese verzi labelu

**ID:** `SYMBOL-0a99ed1ebfa1a36c` · **Funkce:** `65–74` · **Původní název:** `test_m2_klic_plochy_nese_verzi_labelu`

**Příprava:** Fixture `monkeypatch`; [`_surface_key`](../backend/model-c-m2.md#symbol-d078e2932cb0113a) se studií `DCLP3`, syntetickým SHA zdroje, dvěma ID holdoutu a hashem modelu; potom se `MODEL_C_LABEL_VERSION` ve skriptu nahradí hodnotou `jiny-label`.

**Požadovaný assert contract:** Klíč po změně verze labelu se liší od původního.

**Meze:** Tvar klíče test nečte. Vazba: bez CALC karty (případ kontroluje pojistku verze labelu ve výzkumném skriptu, ne výpočet).

<a id="symbol-ebf004b42c7b7b81"></a>
#### 4. Noční potvrzení CLVER se s labelem v2 nespustí

**ID:** `SYMBOL-ebf004b42c7b7b81` · **Funkce:** `77–85` · **Původní název:** `test_nocni_clver_se_s_labelem_v2_nespusti`

**Příprava:** Fixture `monkeypatch`; skript `scripts.nightly_model_c_confirm_clver`: `_verify_frozen_inputs` a `_verify_headers` nahradí lambdy, `canonical_json` zástupce [`_stop`](#symbol-ba03d386fe22218b), `sys.argv` `clver --mode primary`; potom [`main`](../backend/model-c-clver.md#symbol-fc8dea8c84600cd2).

**Požadovaný assert contract:** Volání `main()` skončí `RuntimeError` se zprávou obsahující „label“.

**Meze:** Pojistku v kódu skriptu test nečte; dokládá jen, že `main()` skončí touto výjimkou dřív, než dojde na nahrazený krok. Vazba: bez CALC karty (případ kontroluje pojistku verze labelu ve výzkumném skriptu, ne výpočet).

<a id="symbol-de587a2adb53d67f"></a>
#### 5. Noční potvrzení IOBP2 se s labelem v2 nespustí

**ID:** `SYMBOL-de587a2adb53d67f` · **Funkce:** `88–95` · **Původní název:** `test_nocni_iobp2_se_s_labelem_v2_nespusti`

**Příprava:** Fixture `monkeypatch`; skript `scripts.nightly_model_c_confirm_iobp2`: `_verify_frozen_inputs` nahradí lambda, `_file_sha` zástupce [`_stop`](#symbol-ba03d386fe22218b), `sys.argv` `iobp2 --mode reproduce`; potom [`main`](../backend/model-c-iobp2.md#symbol-e691ecaa53544e90).

**Požadovaný assert contract:** Volání `main()` skončí `RuntimeError` se zprávou obsahující „label“.

**Meze:** Pojistku v kódu skriptu test nečte; dokládá jen, že `main()` skončí touto výjimkou dřív, než dojde na nahrazený krok. Vazba: bez CALC karty (případ kontroluje pojistku verze labelu ve výzkumném skriptu, ne výpočet).

<a id="symbol-286b4ae959ce4ba1"></a>
#### 6. Noční potvrzení nových kohort se s labelem v2 nespustí

**ID:** `SYMBOL-286b4ae959ce4ba1` · **Funkce:** `98–105` · **Původní název:** `test_nocni_potvrzeni_novych_kohort_se_s_labelem_v2_nespusti`

**Příprava:** Fixture `monkeypatch`; skript `scripts.nightly_model_c_confirm_new_cohorts`: `_verify_frozen_inputs` nahradí lambda se dvěma parametry, `canonical_json` zástupce [`_stop`](#symbol-ba03d386fe22218b), `sys.argv` `confirm --mode primary`; potom [`main`](../backend/model-c-nove-potvrzeni.md#symbol-1d7a4aabd2ddd562).

**Požadovaný assert contract:** Volání `main()` skončí `RuntimeError` se zprávou obsahující „label“.

**Meze:** Pojistku v kódu skriptu test nečte; dokládá jen, že `main()` skončí touto výjimkou dřív, než dojde na nahrazený krok. Vazba: bez CALC karty (případ kontroluje pojistku verze labelu ve výzkumném skriptu, ne výpočet).

<a id="symbol-fc93c6e3da151dc0"></a>
#### 7. Noční nové kohorty se s labelem v2 nespustí

**ID:** `SYMBOL-fc93c6e3da151dc0` · **Funkce:** `108–118` · **Původní název:** `test_nocni_nove_kohorty_se_s_labelem_v2_nespusti`

**Příprava:** Fixture `monkeypatch`; skript `scripts.nightly_model_c_new_cohorts`: `_file_sha` nahradí lambda vracející `sha256:x`, stejnou hodnotu dostanou `SPEC_SHA256` a `PARENT_HYPOTHESIS_SHA256`, `COHORTS` jediná kohorta `X`, `canonical_json` zástupce [`_stop`](#symbol-ba03d386fe22218b), `sys.argv` `nove --mode primary`; potom [`main`](../backend/model-c-nocni-pso.md#symbol-30c38b3bc76c6934).

**Požadovaný assert contract:** Volání `main()` skončí `RuntimeError` se zprávou obsahující „label“.

**Meze:** Pojistku v kódu skriptu test nečte; dokládá jen, že `main()` skončí touto výjimkou dřív, než dojde na nahrazený krok. Vazba: bez CALC karty (případ kontroluje pojistku verze labelu ve výzkumném skriptu, ne výpočet).

<a id="symbol-d15f0569849bfbee"></a>
#### 8. Výstup nočních skriptů nese verzi labelu

**ID:** `SYMBOL-d15f0569849bfbee` · **Funkce:** `130–136` · **Dekorátor:** ř. 121–129 · **Původní název:** `test_nocni_vystup_nese_verzi_labelu`

**Příprava:** Parametr `modul`: čtyři noční skripty (`confirm_clver`, `confirm_iobp2`, `confirm_new_cohorts`, `new_cohorts`); modul se importuje přes `importlib` a zdroj jeho `main` se čte přes `inspect.getsource`.

**Požadovaný assert contract:** Zdroj `main` obsahuje text `"label_version": MODEL_C_LABEL_VERSION`.

**Meze:** Jen textová kontrola zdroje; skutečný výstup se netvoří. Vazba: bez CALC karty (případ kontroluje pojistku verze labelu ve výzkumném skriptu, ne výpočet).

<a id="symbol-2d7c3d73a5ba3e50"></a>
#### 9. L2 potvrzené až za hranicí 240 min není pozitivní

**ID:** `SYMBOL-2d7c3d73a5ba3e50` · **Funkce:** `177–184` · **Původní název:** `test_l2_potvrzene_az_za_hranici_240_min_neni_pozitivni`

**Příprava:** Bez fixture; souhrn z [`_summary`](#symbol-d8acaa261ed02c98) pro nízké hodnoty 235–255 min po dávce.

**Požadovaný assert contract:** `dose_windows_with_l2_count` je 0 a `dose_windows_with_l2_label_version` se rovná `MODEL_C_LABEL_VERSION`.

**Meze:** Podle docstringu běh začne 235 min po dávce a 15 min potvrdí až ve 250 min; maska v1 by dávku počítala. Test starou masku nevolá. Vazba: [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md).

<a id="symbol-bd5b97e961a7c4fb"></a>
#### 10. L2 s celými 15 min uvnitř okna je pozitivní

**ID:** `SYMBOL-bd5b97e961a7c4fb` · **Funkce:** `187–188` · **Původní název:** `test_l2_celych_15_min_uvnitr_okna_je_pozitivni`

**Příprava:** Bez fixture; souhrn z [`_summary`](#symbol-d8acaa261ed02c98) pro nízké hodnoty 200–225 min.

**Požadovaný assert contract:** `dose_windows_with_l2_count` je 1.

**Meze:** Jen tato řada. Vazba: [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md).

<a id="symbol-b307b748bcec6950"></a>
#### 11. Běh nízké glykémie před dávkou není pozitivní

**ID:** `SYMBOL-b307b748bcec6950` · **Funkce:** `191–193` · **Původní název:** `test_l2_beh_pred_davkou_neni_pozitivni`

**Příprava:** Bez fixture; souhrn z [`_summary`](#symbol-d8acaa261ed02c98) pro nízké hodnoty od 20 min před dávkou do 30 min po ní.

**Požadovaný assert contract:** `dose_windows_with_l2_count` je 0.

**Meze:** Podle docstringu hypo, které běží už v okamžiku dávky, dávka nezpůsobila. Vazba: [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md).

<a id="symbol-0e92a29be173ab41"></a>
#### 12. Maska L2 podle definice v2

**ID:** `SYMBOL-0e92a29be173ab41` · **Funkce:** `196–205` · **Původní název:** `test_l2_maska_shodna_s_modelem_c`

**Příprava:** Bez fixture; pro tři řady z [`_rada`](#symbol-e0c888d6698d3ca1) (235–255, 200–225 a 5–20 min) volá [`_dose_windows_with_l2_v2`](../backend/model-b-l2-audit.md#symbol-5e6acaa82086a949) s časy, hodnotami převedenými na mmol/l (děleno 18) a dávkou v čase 0 z [`_ns`](#symbol-a7e10a2914a5e975).

**Požadovaný assert contract:** První prvek masky je postupně nepravda, pravda a pravda.

**Meze:** Docstring tvrdí shodu s hustým builderem Modelu C (`model_c_risk`); test ho nevolá, očekávané hodnoty jsou pevné. Jde o mez testu. Vazba: [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-v6z-uklid-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v6z_uklid_2026_09_26.py` · **Umístění:** `1–205` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V6-Z, závěrečný úklid auditu (Předat V6-A 1 až 3). Importuje `sys`, `datetime`, `numpy`, `pytest` a z `services.model_c_data_contract` dvě konstanty verzí labelu a [`require_historical_label_lineage`](../backend/model-bc-kontrakty.md#symbol-57b45056d072249e). Konstanty `UTC` a `T0` nemají vlastní identitu.

<a id="symbol-85c59612707f176e"></a>
#### `setup_schema`

**ID:** `SYMBOL-85c59612707f176e` · **Umístění:** `30–32` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Podle docstringu jsou testy čisté bez DB a fixture přebije automatickou fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Jménem ji žádný případ nežádá.

<a id="symbol-73196dd91d2946bd"></a>
#### `_DosloSeDal`

**ID:** `SYMBOL-73196dd91d2946bd` · **Umístění:** `35–36` · **Role:** pomocná definice

Podtřída `AssertionError` bez těla; podle docstringu znamená, že skript prošel za místo, kde měl stát. Podle výskytu jména ve zdroji ho žádný z 12 případů modulu nevolá přímo; používá ho helper [`_stop`](#symbol-ba03d386fe22218b).

<a id="symbol-ba03d386fe22218b"></a>
#### `_stop`

**ID:** `SYMBOL-ba03d386fe22218b` · **Umístění:** `39–40` · **Role:** pomocná definice

Přijme libovolné argumenty a vyvolá [`_DosloSeDal`](#symbol-73196dd91d2946bd) se zprávou, že skript pokračoval za pojistku labelu. Podle výskytu jména ve zdroji ho používá 5 z 12 případů modulu (č. 2, 4, 5, 6, 7).

<a id="symbol-a7e10a2914a5e975"></a>
#### `_ns`

**ID:** `SYMBOL-a7e10a2914a5e975` · **Umístění:** `147–148` · **Role:** pomocná definice

Vstup minuty; vrátí čas `T0` posunutý o zadané minuty v nanosekundách od epochy (celé číslo). Podle výskytu jména ve zdroji ho používá 1 z 12 případů modulu (č. 12); dále helpery [`_rada`](#symbol-e0c888d6698d3ca1), [`_summary`](#symbol-d8acaa261ed02c98).

<a id="symbol-e0c888d6698d3ca1"></a>
#### `_rada`

**ID:** `SYMBOL-e0c888d6698d3ca1` · **Umístění:** `151–158` · **Role:** pomocná definice

Vstupy začátek a konec nízkých hodnot v minutách a jménem `konec` (výchozí 300). Vrátí časy z [`_ns`](#symbol-a7e10a2914a5e975) po 5 min od −60 do `konec` a hodnoty v mg/dl: 45 (podle docstringu 2,5 mmol/l) v zadaném intervalu včetně krajů, jinak 110. Podle výskytu jména ve zdroji ho používá 1 z 12 případů modulu (č. 12); dále helper [`_summary`](#symbol-d8acaa261ed02c98).

<a id="symbol-d8acaa261ed02c98"></a>
#### `_summary`

**ID:** `SYMBOL-d8acaa261ed02c98` · **Umístění:** `161–174` · **Role:** pomocná definice

Vstupy začátek a konec nízkých hodnot. Ze řady [`_rada`](#symbol-e0c888d6698d3ca1) a jedné dávky 4 U v čase 0 z [`_ns`](#symbol-a7e10a2914a5e975) (sacharidy prázdné) sestaví vstupy a vrátí souhrn z [`_subject_safety_summary`](../backend/model-b-l2-audit.md#symbol-83b587041d8f1576) pro studii `TEST` a subjekt `s1`. Podle výskytu jména ve zdroji ho používají 3 z 12 případů modulu (č. 9, 10, 11).

## Modul 5: `test_verze_per_ucel_a_priznany_jazyk_2026_09_18.py`

**Zdroj:** `backend/tests/test_verze_per_ucel_a_priznany_jazyk_2026_09_18.py`

Serverový modul hlídá podle docstringu dvě rozhodnutí z 18. 9. 2026. B: verze souhlasu je per účel; účel bez vlastní verze dědí globální, takže dnešní `consent_texts.json` se chová jako dosud a APK 1.9.0+15 dál čte globální `version`. D: když server požadovaný jazyk nemá, přizná to (`fallback_locale`), ale texty pošle dál a nic neblokuje. Případy volají [`verze_ucelu`](../backend/souhlasy-katalog.md#symbol-590603817ec8e004), [`verze_ucelu_prehled`](../backend/souhlasy-katalog.md#symbol-4cad09e8edf3e8ff) a endpoint [`get_consent_texts`](../backend/souhlasy-router.md#symbol-9dbb0be0ac891bb5) přímo přes `asyncio.run` (helper [`_texts`](#symbol-d14e7a07d1284d5c)), bez HTTP klienta a DB. Katalog [`nacti_katalog`](../backend/souhlasy-katalog.md#symbol-85734451829f9571) nahrazují lambdami s falešným katalogem. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-de3c3e349c2208de"></a>
#### 1. Každý účel má dnes čitelnou verzi

**ID:** `SYMBOL-de3c3e349c2208de` · **Funkce:** `45–53` · **Původní název:** `test_kazdy_ucel_ma_dnes_ctitelnou_verzi`

**Příprava:** Bez fixture; [`verze_ucelu_prehled`](../backend/souhlasy-katalog.md#symbol-4cad09e8edf3e8ff) pro `cs` nad skutečným katalogem.

**Požadovaný assert contract:** Klíče přehledu se rovnají množině `CONSENT_PURPOSES`, žádný účel nemá verzi `None` a všechny verze jsou aspoň 1.

**Meze:** Podle docstringu jde o měřidlo: kdyby verze byly všude `None`, ostatní testy by procházely naprázdno. Katalog `consent_texts.json` se zde nečetl. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-24a161cb17a6a0c9"></a>
#### 2. Účel bez vlastní verze dědí globální

**ID:** `SYMBOL-24a161cb17a6a0c9` · **Funkce:** `56–68` · **Původní název:** `test_ucel_bez_vlastni_verze_dedi_globalni`

**Příprava:** Fixture `monkeypatch`; [`nacti_katalog`](../backend/souhlasy-katalog.md#symbol-85734451829f9571) nahradí lambda vracející falešný katalog s globální verzí 7 a účelem `care_analytics` v `cs` bez vlastní verze.

**Požadovaný assert contract:** [`verze_ucelu`](../backend/souhlasy-katalog.md#symbol-590603817ec8e004) pro `care_analytics` a `cs` vrátí 7.

**Meze:** Docstring uvádí, že dnešní katalog nemá u položek žádnou verzi; test to nečte. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-d1c7df44948eec86"></a>
#### 3. Vlastní verze přebije globální

**ID:** `SYMBOL-d1c7df44948eec86` · **Funkce:** `71–87` · **Původní název:** `test_vlastni_verze_prebije_globalni`

**Příprava:** Fixture `monkeypatch`; [`nacti_katalog`](../backend/souhlasy-katalog.md#symbol-85734451829f9571) nahradí lambda vracející falešný katalog s globální verzí 4, účelem `care_analytics` s vlastní verzí 9 a účelem `model_training` bez ní.

**Požadovaný assert contract:** `care_analytics` má verzi 9 a `model_training` 4.

**Meze:** Jen tyto dva účely. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-1f7e68d3e2e8b67a"></a>
#### 4. Nesmyslná verze je „nevíme“, ne jednička

**ID:** `SYMBOL-1f7e68d3e2e8b67a` · **Funkce:** `93–107` · **Dekorátor:** ř. 90–92 · **Původní název:** `test_nesmyslna_verze_je_nevime_a_nezaokrouhli_se_na_jednicku`

**Příprava:** Parametr `hodnota` (devět hodnot: 0, −1, řetězec `"4"`, 4.0, `True`, `False`, `None`, prázdný seznam a prázdný slovník) a fixture `monkeypatch`; [`nacti_katalog`](../backend/souhlasy-katalog.md#symbol-85734451829f9571) nahradí lambda s katalogem bez globální verze, kde `care_analytics` má vlastní verzi rovnou parametru.

**Požadovaný assert contract:** [`verze_ucelu`](../backend/souhlasy-katalog.md#symbol-590603817ec8e004) vrátí `None`.

**Meze:** Podle docstringu je `True` v Pythonu podtřída `int` rovná 1; proto je mezi parametry. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-9d5f955ae8567ba7"></a>
#### 5. Nečitelný katalog je „nevíme“

**ID:** `SYMBOL-9d5f955ae8567ba7` · **Funkce:** `110–112` · **Původní název:** `test_necitelny_katalog_je_nevime_a_ne_jednicka`

**Příprava:** Fixture `monkeypatch`; [`nacti_katalog`](../backend/souhlasy-katalog.md#symbol-85734451829f9571) nahradí lambda vracející `None`.

**Požadovaný assert contract:** [`verze_ucelu`](../backend/souhlasy-katalog.md#symbol-590603817ec8e004) pro `care_analytics` a `cs` vrátí `None`.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-4b0bb490ba2bd194"></a>
#### 6. Seed přeskočí účel s nečitelnou verzí

**ID:** `SYMBOL-4b0bb490ba2bd194` · **Funkce:** `115–133` · **Původní název:** `test_seed_ucel_s_necitelnou_verzi_preskoci`

**Příprava:** Bez fixture; čte text `backend/scripts/seed_consent_versions.py` (souvisí s [`upsert_texty`](../backend/souhlasy-start.md#symbol-59db8a7eee61db2d)).

**Požadovaný assert contract:** Text obsahuje `verze_ucelu`, `if version is None:` a `continue`.

**Meze:** Podle docstringu se hlídá text skriptu, protože spustit ho proti DB tu nejde. Že `continue` patří k této podmínce, test neověřuje; stačí výskyt kdekoli v souboru. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-fab06b29025a31cd"></a>
#### 7. Endpoint vrací verzi u každého účelu

**ID:** `SYMBOL-fab06b29025a31cd` · **Funkce:** `140–147` · **Původní název:** `test_endpoint_vraci_verzi_u_kazdeho_ucelu`

**Příprava:** Bez fixture; odpověď z [`_texts`](#symbol-d14e7a07d1284d5c) pro `cs`.

**Požadovaný assert contract:** `purposes` není prázdné a každá položka má `version` typu `int`.

**Meze:** Skutečný katalog; hodnoty verzí test nečte. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-5e30527ad479aa07"></a>
#### 8. Globální verze z odpovědi nezmizela

**ID:** `SYMBOL-5e30527ad479aa07` · **Funkce:** `150–161` · **Původní název:** `test_globalni_verze_z_odpovedi_nezmizela`

**Příprava:** Bez fixture; odpověď z [`_texts`](#symbol-d14e7a07d1284d5c) pro `cs`.

**Požadovaný assert contract:** Odpověď má globální `version` typu `int`.

**Meze:** Podle docstringu z ní žije APK 1.9.0+15; mobil se zde nečetl. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-5db0f2cf0f283d73"></a>
#### 9. Čeština není fallback

**ID:** `SYMBOL-5db0f2cf0f283d73` · **Funkce:** `168–172` · **Původní název:** `test_cestina_neni_fallback`

**Příprava:** Bez fixture; odpověď z [`_texts`](#symbol-d14e7a07d1284d5c) pro `cs`.

**Požadovaný assert contract:** `fallback_locale` je nepravda, `pozadovany_locale` i `locale` jsou `cs`.

**Meze:** Jen čeština. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-527e46d3c0a5b518"></a>
#### 10. Chybějící jazyk se přizná a texty přijdou dál

**ID:** `SYMBOL-527e46d3c0a5b518` · **Funkce:** `176–193` · **Dekorátor:** ř. 175 · **Původní název:** `test_chybejici_jazyk_se_prizna_a_texty_prijdou_dal`

**Příprava:** Parametr `jazyk` (`en`, `sk`, `de`); odpověď z [`_texts`](#symbol-d14e7a07d1284d5c) pro daný jazyk.

**Požadovaný assert contract:** `pozadovany_locale` je zadaný jazyk, `locale` je `cs`, `fallback_locale` je pravda, `purposes` není prázdné a `available` je pravda.

**Meze:** Předpokládá skutečný katalog jen s češtinou; kdyby jazyk přibyl, případ by spadl (pojistku pro ten stav nese případ 11). Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-23b7f369117f20bc"></a>
#### 11. Až přibude jazyk, přestane být fallbackem

**ID:** `SYMBOL-23b7f369117f20bc` · **Funkce:** `196–226` · **Původní název:** `test_az_pribude_jazyk_prestane_byt_fallbackem`

**Příprava:** Bez fixture; falešný katalog s globální verzí 4 a účelem `care_analytics` v `cs` i `en` (texty po 300 znacích). Podle komentáře je třeba nahradit `nacti_katalog` na dvou místech: v modulu `routers.consents` i v katalogu; obojí přímým přiřazením lambd a ve `finally` vrácením původních funkcí. Potom [`get_consent_texts`](../backend/souhlasy-router.md#symbol-9dbb0be0ac891bb5) pro `en` přes `asyncio.run`.

**Požadovaný assert contract:** `locale` je `en` a `fallback_locale` je nepravda.

**Meze:** Nahrazení bez `monkeypatch`; obnovu zajišťuje `finally`. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-verze-per-ucel-a-priznany-jazyk-2026-09-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_verze_per_ucel_a_priznany_jazyk_2026_09_18.py` · **Umístění:** `1–226` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: verze per účel a přiznaný jazyk, rozhodnutí B a D z 18. 9. 2026. Importuje `asyncio`, `pytest`, `CONSENT_PURPOSES` z `models.consent_purpose` a `services.consent_katalog` jako `katalog`. Konstanty modulu nemá.

<a id="symbol-d14e7a07d1284d5c"></a>
#### `_texts`

**ID:** `SYMBOL-d14e7a07d1284d5c` · **Umístění:** `35–38` · **Role:** pomocná definice

Vstup jazyk (výchozí `cs`). Importuje [`get_consent_texts`](../backend/souhlasy-router.md#symbol-9dbb0be0ac891bb5) a vrátí výsledek jeho volání přes `asyncio.run` s daným jazykem. Podle výskytu jména ve zdroji ho používají 4 z 11 případů modulu (č. 7, 8, 9, 10).

## Modul 6: `test_verze_souhlasu_mobil_vs_server_2026_09_23.py`

**Zdroj:** `backend/tests/test_verze_souhlasu_mobil_vs_server_2026_09_23.py`

Serverový modul hlídá podle docstringu, aby se verze souhlasu na dvou místech nerozešla: `version` v `backend/consent_texts.json` (23. 9. 2026 zvýšená ze 4 na 5 kvůli lhůtě) a konstanta `kConsentVersion` v mobilním `consents_page.dart`. Při rozchodu by podle docstringu server souhlas udělený ke staré verzi vracel do „potřebuje potvrdit“ donekonečna. Kontrolu dělá serverová sada, protože vidí oba soubory. Případy jen čtou soubory jako text (konstanty `REPO`, `TEXTY` a `MOBIL` s cestami nemají vlastní identitu); nic neimportují z aplikace. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-df5a9d2881671ec4"></a>
#### 1. Oba soubory existují a nejsou prázdné

**ID:** `SYMBOL-df5a9d2881671ec4` · **Funkce:** `60–70` · **Původní název:** `test_oba_soubory_existuji_a_nejsou_prazdne`

**Příprava:** Bez fixture; cesty `TEXTY` a `MOBIL`.

**Požadovaný assert contract:** Oba soubory existují a každý má víc než 500 bajtů.

**Meze:** Podle docstringu jde o důkaz neprázdnosti pro ostatní kontroly. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-a10ecdcd29365f15"></a>
#### 2. Verze v mobilu a na serveru sedí

**ID:** `SYMBOL-a10ecdcd29365f15` · **Funkce:** `108–131` · **Původní název:** `test_verze_v_mobilu_a_na_serveru_SEDI`

**Příprava:** Bez fixture; verze serveru z [`_verze_serveru`](#symbol-71f13e2561617f62) a verze mobilu z [`_verze_mobilu`](#symbol-c41acb31201d0b46).

**Požadovaný assert contract:** Část verze mobilu před první tečkou se skládá z číslic a jako celé číslo se rovná verzi serveru.

**Meze:** Podle komentáře má mobil tvar „5.0“ a server 5; porovnává se jen hlavní číslo. Hodnoty verzí se zde nečetly. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-5bdebf3547a71b7f"></a>
#### 3. Verze je aspoň 5

**ID:** `SYMBOL-5bdebf3547a71b7f` · **Funkce:** `139–149` · **Původní název:** `test_verze_je_aspon_5_a_nikdy_neklesne`

**Příprava:** Bez fixture; verze serveru z [`_verze_serveru`](#symbol-71f13e2561617f62).

**Požadovaný assert contract:** Verze serveru je aspoň 5.

**Meze:** Název říká „nikdy neklesne“; test hlídá jen dolní mez 5, ne pokles proti předchozí hodnotě. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-b7e901fc2098ab58"></a>
#### 4. Regulární výraz na verzi opravdu něco měří

**ID:** `SYMBOL-b7e901fc2098ab58` · **Funkce:** `157–170` · **Původní název:** `test_regex_na_verzi_opravdu_neco_meri`

**Příprava:** Bez fixture; verze mobilu z [`_verze_mobilu`](#symbol-c41acb31201d0b46).

**Požadovaný assert contract:** Verze není prázdná a celá odpovídá tvaru `\d+(\.\d+)*`.

**Meze:** Jen tvar čísla, ne jeho hodnota. Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

<a id="symbol-ffd3d82f9265db20"></a>
#### 5. Komentáře se do měření nepočítají

**ID:** `SYMBOL-ffd3d82f9265db20` · **Funkce:** `173–185` · **Původní název:** `test_komentare_se_do_mereni_nepocitaji`

**Příprava:** Bez fixture; text `MOBIL`, verze z [`_verze_mobilu`](#symbol-c41acb31201d0b46) a [`_verze_serveru`](#symbol-71f13e2561617f62).

**Požadovaný assert contract:** Text obsahuje dvě lomítka s mezerou a `4.0`; hlavní číslo verze mobilu se jako řetězec rovná verzi serveru.

**Meze:** Že `4.0` leží právě v komentáři, test neověřuje; stačí výskyt kdekoli v souboru. Komentáře odstraňuje jen [`_verze_mobilu`](#symbol-c41acb31201d0b46) (celé řádky začínající `//`). Vazba: bez CALC karty (případ kontroluje verzi a jazyk textů souhlasu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-verze-souhlasu-mobil-vs-server-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_verze_souhlasu_mobil_vs_server_2026_09_23.py` · **Umístění:** `1–185` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: proč test existuje, past nekonečného potvrzování a proč se hlídá ze serveru. Importuje `json`, `re` a `pathlib.Path`. Konstanty `REPO`, `TEXTY` a `MOBIL` nemají vlastní identitu.

<a id="symbol-71f13e2561617f62"></a>
#### `_verze_serveru`

**ID:** `SYMBOL-71f13e2561617f62` · **Umístění:** `78–84` · **Role:** pomocná definice

Bez vstupů. Načte `TEXTY` jako JSON a vrátí `version`; když nejde o celé číslo, aserce selže se zprávou s hodnotou. Podle výskytu jména ve zdroji ho používají 3 z 5 případů modulu (č. 2, 3, 5).

<a id="symbol-c41acb31201d0b46"></a>
#### `_verze_mobilu`

**ID:** `SYMBOL-c41acb31201d0b46` · **Umístění:** `87–105` · **Role:** pomocná definice

Bez vstupů. Načte `MOBIL`, vynechá řádky, které po odstranění úvodních mezer začínají `//`, a ve zbytku hledá `const String kConsentVersion = …` s hodnotou v apostrofech nebo uvozovkách. Když nic nenajde, aserce selže; jinak vrátí nalezenou hodnotu. Komentář zdůvodňuje vynechání tím, že soubor v komentářích uvádí staré verze. Komentáře za kódem ani blokové komentáře se nevynechávají. Komentář na ř. 89 („Komentáře vyhazuju“) tvrdí víc, než kód dělá: kód na ř. 93–95 vynechá jen celé řádky začínající `//`, ne komentář za kódem na témže řádku ani blokový komentář `/* … */`; platí kód (FIND-D3-1861). Podle výskytu jména ve zdroji ho používají 3 z 5 případů modulu (č. 2, 4, 5).

## Modul 7: `test_vint_n2_2026_09_28.py`

**Zdroj:** `backend/tests/test_vint_n2_2026_09_28.py`

Serverový modul N2 (28. 9. 2026) hlídá podle docstringu čtyři opravy integrace s testem „dnes spadne, po opravě projde“ a strážemi: VINT-03 – strop 60 při stahování historie Garmin počítá pokusy, ne úspěchy ([`GarminService.backfill`](../backend/garmin-denni-souhrny.md#symbol-613c8fde4bcce0eb)); VINT-06 – [`GarminService.backfill_status`](../backend/garmin-denni-souhrny.md#symbol-9f2f2aa65d9e57f1) počítá jako pokrytý jen den s aspoň jednou ne-null metrikou; VINT-04 – zámek Oura „starý formát“ jen pro řádky založené před nasazením 1.31.0, [`_is_legacy_readiness_score`](../backend/oura-provider-auth.md#symbol-5b9a6656a523f43d) beze změny; VINT-02 – [`calculate_risk_score`](../backend/statistiky-signaly-trendy.md#symbol-1342e7da0ddd6799) bere starší CGM (16–20 min) jen z prioritního nebo vybraného senzoru, trend neslepuje dva senzory, přidává `cgm_age_min` a podle DK5 zachovává hodnotu i notifikaci id 11 z prioritního senzoru. Podle docstringu jsou VINT-03, VINT-04 a mřížka DK5 čisté (atrapy klienta a DB, volání přes `asyncio.run`) a VINT-06 a VINT-02 jdou přes skutečný PostgreSQL. Podklady `C-integrace.md`, `PLAN.md` a záznam `N2.md` se zde nečetly. Konstanty `UTC`, `PREFER_DEXCOM` (preference `prefer` se zdrojem `dexcom_share`) a počítadlo `_seq` nemají vlastní identitu. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Dvanáct asynchronních případů nemá značku `asyncio` a spoléhá na `asyncio_mode = auto` z `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-7c64d8da4870da55"></a>
#### 1. VINT-03: strop platí i pro neúspěšné dny

**ID:** `SYMBOL-7c64d8da4870da55` · **Funkce:** `103–115` · **Původní název:** `test_vint03_limit_plati_i_pro_neuspesne_dny`

**Příprava:** Fixture `monkeypatch`; služba z [`_garmin`](#symbol-c9a910aca5a091a0), jejíž stahování vrátí souhrn z [`_summary`](#symbol-f00d87e4146cf57b) s `failed` rovným `FETCH_SUMMARY_CALLS` a bez kroků; [`GarminService.backfill`](../backend/garmin-denni-souhrny.md#symbol-613c8fde4bcce0eb) pro 90 dní přes `asyncio.run`.

**Požadovaný assert contract:** Počet pokusů se rovná `MAX_BACKFILL_FETCH_PER_CALL`, které je 60; výsledek má `truncated` pravda, `attempts` 60, `fetched` 0, žádný zápis a `failed_days` 60.

**Meze:** Že dřív šlo o 90 pokusů (asi 630 volání), uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje strop a počítání pokusů a dní stahování Garmin, ne výpočetní kartu).

<a id="symbol-1ce55658b69710e4"></a>
#### 2. VINT-03: strop platí i při výjimce dne

**ID:** `SYMBOL-1ce55658b69710e4` · **Funkce:** `118–127` · **Původní název:** `test_vint03_limit_plati_i_pri_vyjimce_dne`

**Příprava:** Fixture `monkeypatch`; služba z [`_garmin`](#symbol-c9a910aca5a091a0), jejíž stahování volá vnořenou [`test_vint03_limit_plati_i_pri_vyjimce_dne._boom`](#symbol-5e377d6f944401db) (vyvolá `RuntimeError`); [`GarminService.backfill`](../backend/garmin-denni-souhrny.md#symbol-613c8fde4bcce0eb) pro 90 dní.

**Požadovaný assert contract:** Pokusů je 60, `truncated` pravda a `fetched` 0.

**Meze:** Že se den přeskočí přes `continue`, uvádí docstring; produkční kód se zde nečetl. Vazba: bez CALC karty (případ kontroluje strop a počítání pokusů a dní stahování Garmin, ne výpočetní kartu).

<a id="symbol-32b5844513640a9e"></a>
#### 3. VINT-03 stráž: úspěšné dny beze změny

**ID:** `SYMBOL-32b5844513640a9e` · **Funkce:** `130–140` · **Původní název:** `test_vint03_straz_uspesne_dny_beze_zmeny`

**Příprava:** Fixture `monkeypatch`; služba z [`_garmin`](#symbol-c9a910aca5a091a0), stahování vrátí výchozí souhrn z [`_summary`](#symbol-f00d87e4146cf57b) (5000 kroků); [`GarminService.backfill`](../backend/garmin-denni-souhrny.md#symbol-613c8fde4bcce0eb) pro 90 dní.

**Požadovaný assert contract:** `fetched` 60, 60 zápisů a 60 pokusů, `truncated` pravda. Výsledek obsahuje klíče `fetched`, `skipped`, `rate_limited`, `days_requested`, `truncated`, `failed_days`, `auth_failed` a `max_fetch_per_call`.

**Meze:** Podle komentáře je `attempts` aditivní; tento případ jeho přítomnost nekontroluje. Vazba: bez CALC karty (případ kontroluje strop a počítání pokusů a dní stahování Garmin, ne výpočetní kartu).

<a id="symbol-44944f457d8ecaef"></a>
#### 4. VINT-03 stráž: přeskočené dny se do stropu nepočítají

**ID:** `SYMBOL-44944f457d8ecaef` · **Funkce:** `143–154` · **Původní název:** `test_vint03_straz_preskocene_dny_se_do_stropu_nepocitaji`

**Příprava:** Fixture `monkeypatch`; služba z [`_garmin`](#symbol-c9a910aca5a091a0) a 40 existujícími řádky pro dny 1–40 zpět od dnešního data v Praze; stahování vrátí souhrn z [`_summary`](#symbol-f00d87e4146cf57b); [`GarminService.backfill`](../backend/garmin-denni-souhrny.md#symbol-613c8fde4bcce0eb) pro 90 dní.

**Požadovaný assert contract:** `skipped` 40, `fetched` 50, 50 pokusů a `truncated` nepravda.

**Meze:** Odkaz AUD8-029 je z docstringu. Vazba: bez CALC karty (případ kontroluje strop a počítání pokusů a dní stahování Garmin, ne výpočetní kartu).

<a id="symbol-1e12d6ad0c42e980"></a>
#### 5. VINT-03 stráž: 429 dál zastaví hned

**ID:** `SYMBOL-1e12d6ad0c42e980` · **Funkce:** `157–165` · **Původní název:** `test_vint03_straz_429_dal_zastavi_hned`

**Příprava:** Fixture `monkeypatch`; služba z [`_garmin`](#symbol-c9a910aca5a091a0), jejíž stahování volá vnořenou [`test_vint03_straz_429_dal_zastavi_hned._b`](#symbol-f2e1eb1238ec5b62) (vyvolá `GarminConnectTooManyRequestsError`); [`GarminService.backfill`](../backend/garmin-denni-souhrny.md#symbol-613c8fde4bcce0eb) pro 90 dní.

**Požadovaný assert contract:** Proběhl jediný pokus a `rate_limited` je pravda.

**Meze:** Nastavení limitu se nahrazuje atrapou; jeho volání test nečte. Vazba: bez CALC karty (případ kontroluje strop a počítání pokusů a dní stahování Garmin, ne výpočetní kartu).

<a id="symbol-5fe518733efc43f0"></a>
#### 6. VINT-06: prázdný den není pokrytý

**ID:** `SYMBOL-5fe518733efc43f0` · **Funkce:** `189–197` · **Původní název:** `test_vint06_prazdny_den_neni_pokryty`

**Příprava:** Fixture `db` a `test_user`; [`_status`](#symbol-9d4efaf4e21b54d7) se čtyřmi řádky `GarminDailyData`: tři prázdné (1, 2 a 5 dní zpět) a jeden se 4000 kroky (3 dny zpět); okno 10 dní.

**Požadovaný assert contract:** `days_covered` 1, `days_missing` 9 a `oldest_day` i `newest_day` jsou datum 3 dny zpět.

**Meze:** Že prázdné řádky vznikly během 429, uvádí docstring. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje strop a počítání pokusů a dní stahování Garmin, ne výpočetní kartu).

<a id="symbol-73891bfbb37ca6b8"></a>
#### 7. VINT-06: naměřená nula je pokrytý den, prázdný ne

**ID:** `SYMBOL-73891bfbb37ca6b8` · **Funkce:** `200–209` · **Původní název:** `test_vint06_namerena_nula_je_pokryty_den_prazdny_ne`

**Příprava:** Fixture `db` a `test_user`; [`_status`](#symbol-9d4efaf4e21b54d7) s řádky: 0 kroků (1 den zpět), skóre spánku 71 (2 dny) a prázdný (4 dny); okno 10 dní.

**Požadovaný assert contract:** `days_covered` 2 a `days_missing` 8.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje strop a počítání pokusů a dní stahování Garmin, ne výpočetní kartu).

<a id="symbol-26fdce960a62cf2a"></a>
#### 8. VINT-04: nový řádek 83/83 se smí aktualizovat

**ID:** `SYMBOL-26fdce960a62cf2a` · **Funkce:** `301–306` · **Původní název:** `test_vint04_novy_radek_83_83_se_smi_aktualizovat`

**Příprava:** Fixture `monkeypatch`; řádek z [`_row`](#symbol-2ce958dc59ab5ec2) pro 28. 9. 2026 založený 28. 9. 6:00 UTC (skóre i připravenost 83); [`_oura_sync`](#symbol-a01fe058cb9a899e) s denním skóre 58.

**Požadovaný assert contract:** Skóre řádku je po synchronizaci 58.

**Meze:** Podle docstringu dřív zůstalo 83. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-e843aff84c043db2"></a>
#### 9. VINT-04 stráž: historický řádek zůstává zamčený

**ID:** `SYMBOL-e843aff84c043db2` · **Funkce:** `309–314` · **Původní název:** `test_vint04_straz_historicky_radek_zustava_zamceny`

**Příprava:** Fixture `monkeypatch`; řádek z [`_row`](#symbol-2ce958dc59ab5ec2) pro 20. 9. 2026 založený 20. 9. 7:00 UTC bez zálohy O111; [`_oura_sync`](#symbol-a01fe058cb9a899e) se skóre 58.

**Požadovaný assert contract:** Skóre zůstává 83.

**Meze:** Jen tento řádek. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-222822cfa234b4b4"></a>
#### 10. VINT-04 stráž: bez created_at původní chování

**ID:** `SYMBOL-222822cfa234b4b4` · **Funkce:** `317–320` · **Původní název:** `test_vint04_straz_bez_created_at_puvodni_chovani`

**Příprava:** Fixture `monkeypatch`; řádek z [`_row`](#symbol-2ce958dc59ab5ec2) pro 21. 9. 2026 s `created_at` `None`; [`_oura_sync`](#symbol-a01fe058cb9a899e) se skóre 58.

**Požadovaný assert contract:** Skóre zůstává 83.

**Meze:** Jen tento řádek. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-166db1d82ce3c8bc"></a>
#### 11. VINT-04: hranice nasazení 1.31.0

**ID:** `SYMBOL-166db1d82ce3c8bc` · **Funkce:** `323–331` · **Původní název:** `test_vint04_hranice_nasazeni_1_31_0`

**Příprava:** Bez fixture; konstanta `_LEGACY_SCORE_CUTOVER` služby a tři řádky z [`_row`](#symbol-2ce958dc59ab5ec2): založený 27. 9. 2026 18:36:59 UTC, přesně 18:37 UTC a naivní čas 28. 9. 1:00 (podle komentáře naivní = UTC); [`_sync_zamkne_skore`](../backend/oura-provider-auth.md#symbol-3e3543ebdd7e5fc8).

**Požadovaný assert contract:** Hranice je 27. 9. 2026 18:37 UTC; první řádek se zamkne, druhý a třetí ne.

**Meze:** Že hranice odpovídá konci nasazení 1.31.0 (20:37 CEST), uvádí docstring. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-dc12d65d39914d6e"></a>
#### 12. VINT-04: funkce skriptu O111 beze změny

**ID:** `SYMBOL-dc12d65d39914d6e` · **Funkce:** `334–343` · **Původní název:** `test_vint04_nova_funkce_jen_pro_sync_o111_beze_zmeny`

**Příprava:** Bez fixture; řádek z [`_row`](#symbol-2ce958dc59ab5ec2) z 28. 9. 2026 (83/83) a starý řádek z 20. 9. 2026 s vyplněnou zálohou `score_legacy_readiness` 83.

**Požadovaný assert contract:** Pro nový řádek [`_is_legacy_readiness_score`](../backend/oura-provider-auth.md#symbol-5b9a6656a523f43d) vrátí pravdu a [`_sync_zamkne_skore`](../backend/oura-provider-auth.md#symbol-3e3543ebdd7e5fc8) nepravdu; starý řádek se zálohou se nezamkne.

**Meze:** Skript O111 se zde nečetl. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-354c93d824d510db"></a>
#### 13. VINT-02: starý prioritní Dexcom neslepí trend s Libre

**ID:** `SYMBOL-354c93d824d510db` · **Funkce:** `382–394` · **Původní název:** `test_vint02_stary_prioritni_dexcom_trend_neslepuje_libre`

**Příprava:** Fixture `db` a `test_user`; skóre z [`_risk`](#symbol-489969ebbf3fb2ab) nad řádky z [`_gr`](#symbol-54f0a65199b50d9a): `dexcom_share` 3,2 (16 min) a `libre_api` 9,0 (18 min), preference `PREFER_DEXCOM`.

**Požadovaný assert contract:** `cgm_value` 3,2, `cgm_trend` `None`, skóre aspoň 35, mezi faktory `CGM 3.2 (nizka)` a `cgm_age_min` v intervalu 15,5–17,0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-13aa0cdb384dd3a1"></a>
#### 14. VINT-02: dva staré senzory bez priority nemíchají trend

**ID:** `SYMBOL-13aa0cdb384dd3a1` · **Funkce:** `397–408` · **Původní název:** `test_vint02_dva_stare_senzory_bez_priority_nemichaji_trend`

**Příprava:** Fixture `db` a `test_user`; skóre z [`_risk`](#symbol-489969ebbf3fb2ab) nad řádky z [`_gr`](#symbol-54f0a65199b50d9a) bez preference: `libre_api` 4,4 (16 min) a `dexcom_share` 8,0 (17 a 19 min).

**Požadovaný assert contract:** `cgm_value` 4,4, `cgm_trend` `None` a žádný faktor neobsahuje `klesa`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-3177e8e3a15dd546"></a>
#### 15. VINT-02 DK5: starý prioritní klesající senzor dál dá skóre pro id 11

**ID:** `SYMBOL-3177e8e3a15dd546` · **Funkce:** `411–423` · **Původní název:** `test_vint02_dk5_stary_prioritni_klesa_id11_vznika_dal`

**Příprava:** Fixture `db` a `test_user`; skóre z [`_risk`](#symbol-489969ebbf3fb2ab) nad řádky z [`_gr`](#symbol-54f0a65199b50d9a): `dexcom_share` 3,2 (16 min) a 4,5 (19,5 min), preference `PREFER_DEXCOM`, IOB 3,0.

**Požadovaný assert contract:** `cgm_value` 3,2, `cgm_trend` `rapidly_falling`, faktor `CGM 3.2 a klesa` a skóre aspoň 70.

**Meze:** Docstring uvádí druhý bod Dexcomu „4,5 (20 min)“, kód ho zakládá 19,5 min zpět (ř. 418); platí kód (FIND-D3-1860). Že mobil vytvoří notifikaci id 11 od skóre 70, uvádí jen zpráva aserce. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-f4ddb9d62aa89333"></a>
#### 16. VINT-02 DK5: druhý senzor v řadě prioritnímu nevadí

**ID:** `SYMBOL-f4ddb9d62aa89333` · **Funkce:** `426–437` · **Původní název:** `test_vint02_dk5_druhy_senzor_v_rade_prioritnimu_nevadi`

**Příprava:** Fixture `db` a `test_user`; skóre z [`_risk`](#symbol-489969ebbf3fb2ab) nad řádky z [`_gr`](#symbol-54f0a65199b50d9a): `dexcom_share` 3,2 (16 min) a 3,9 (19 min), mezi nimi `libre_api` 9,0 (17 min); preference `PREFER_DEXCOM`, IOB 3,0.

**Požadovaný assert contract:** `cgm_value` 3,2, `cgm_trend` je `falling` nebo `rapidly_falling` a skóre aspoň 70.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-02bde48f8e9dd9b9"></a>
#### 17. VINT-02 stráž: ruční zadání bez senzoru zůstává

**ID:** `SYMBOL-02bde48f8e9dd9b9` · **Funkce:** `440–448` · **Původní název:** `test_vint02_straz_rucni_zadani_bez_senzoru_zustava`

**Příprava:** Fixture `db` a `test_user`; skóre z [`_risk`](#symbol-489969ebbf3fb2ab) nad řádky z [`_gr`](#symbol-54f0a65199b50d9a) bez preference: `manual` 3,5 (2 min) a 4,6 (12 min).

**Požadovaný assert contract:** `cgm_value` 3,5 a `cgm_trend` je `falling` nebo `rapidly_falling`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-e0b84e5ad883c0b3"></a>
#### 18. VINT-02 stráž: čerstvý záložní Libre platí

**ID:** `SYMBOL-e0b84e5ad883c0b3` · **Funkce:** `451–460` · **Původní název:** `test_vint02_straz_cerstvy_fallback_libre_plati`

**Příprava:** Fixture `db` a `test_user`; skóre z [`_risk`](#symbol-489969ebbf3fb2ab) nad řádky z [`_gr`](#symbol-54f0a65199b50d9a): `dexcom_share` 5,5 (18 min), `libre_api` 3,2 (1 min) a 3,6 (4 min); preference `PREFER_DEXCOM`.

**Požadovaný assert contract:** `cgm_value` 3,2 a `cgm_trend` je `falling` nebo `rapidly_falling`.

**Meze:** Odkaz K3-1 je z docstringu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-e1fb3d97f1670b4a"></a>
#### 19. VINT-02: stáří dat ve výstupu

**ID:** `SYMBOL-e1fb3d97f1670b4a` · **Funkce:** `463–469` · **Původní název:** `test_vint02_stari_dat_ve_vystupu`

**Příprava:** Fixture `db` a `test_user`; skóre z [`_risk`](#symbol-489969ebbf3fb2ab) nad řádky z [`_gr`](#symbol-54f0a65199b50d9a): `dexcom_share` 6,0 (1 min) a 6,1 (6 min); preference `PREFER_DEXCOM`.

**Požadovaný assert contract:** `cgm_age_min` existuje a leží v intervalu 0,5–2,0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-cbd12f3e8bb1b5f9"></a>
#### 20. VINT-02: stáří dat starého senzoru

**ID:** `SYMBOL-cbd12f3e8bb1b5f9` · **Funkce:** `472–477` · **Původní název:** `test_vint02_stari_dat_stary_senzor`

**Příprava:** Fixture `db` a `test_user`; skóre z [`_risk`](#symbol-489969ebbf3fb2ab) nad řádky z [`_gr`](#symbol-54f0a65199b50d9a): `dexcom_share` 3,2 (16 min) a 4,5 (19,5 min); preference `PREFER_DEXCOM`.

**Požadovaný assert contract:** `cgm_age_min` existuje a leží v intervalu 15,5–17,0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-6046a258258d89b0"></a>
#### 21. VINT-02: bez CGM je stáří None

**ID:** `SYMBOL-6046a258258d89b0` · **Funkce:** `480–482` · **Původní název:** `test_vint02_stari_dat_bez_cgm_je_none`

**Příprava:** Fixture `db` a `test_user`; skóre z [`_risk`](#symbol-489969ebbf3fb2ab) bez preference a bez řádků.

**Požadovaný assert contract:** `cgm_value` i `cgm_age_min` jsou `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-7c5952e15cbffac2"></a>
#### 22. VINT-02: stáří dat ručního zadání

**ID:** `SYMBOL-7c5952e15cbffac2` · **Funkce:** `485–488` · **Původní název:** `test_vint02_stari_dat_rucni_zadani`

**Příprava:** Fixture `db` a `test_user`; skóre z [`_risk`](#symbol-489969ebbf3fb2ab) nad řádky z [`_gr`](#symbol-54f0a65199b50d9a) bez preference: jediný `manual` 3,5 (2 min).

**Požadovaný assert contract:** `cgm_age_min` existuje a leží v intervalu 1,5–3,0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-d8c0d8dc5061c9d6"></a>
#### 23. VINT-02: kontrakt odpovědi jen přidává

**ID:** `SYMBOL-d8c0d8dc5061c9d6` · **Funkce:** `491–502` · **Původní název:** `test_vint02_kontrakt_odpovedi_jen_pridava`

**Příprava:** Bez fixture; pole modelu [`HypoRiskScoreResponse`](../backend/statistiky-signaly-trendy.md#symbol-1749d2fc4654d72d) (`model_fields`).

**Požadovaný assert contract:** Pole `score`, `risk_level`, `cgm_value`, `cgm_trend`, `iob_value`, `body_battery`, `stress`, `contributing_factors` a `timestamp` existují; `cgm_age_min` existuje a není povinné.

**Meze:** Kdo pole čte (mobil, `tasks/risk_monitor.py`), uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje zdrojový text, allowlist nebo tvar odpovědi, ne výpočet).

<a id="symbol-13684955b9aadca5"></a>
#### 24. VINT-02 DK5: mřížka nic neubírá

**ID:** `SYMBOL-13684955b9aadca5` · **Funkce:** `585–614` · **Původní název:** `test_vint02_dk5_mrizka_nic_neubira`

**Příprava:** Bez fixture; kombinace z [`_grid`](#symbol-8ebfd8b5ea6d6443). Pro každou se sestaví body: Dexcom s hodnotou `dv` a o 0,8 vyšší u staršího bodu dvojice, Libre s hodnotou `lv`. Stará logika z [`_legacy_cgm_part`](#symbol-ea9587d38be86fea) a nové [`calculate_risk_score`](../backend/statistiky-signaly-trendy.md#symbol-1342e7da0ddd6799) nad atrapou [`_RiskDb`](#symbol-f0bada807d6fef05) přes `asyncio.run`.

**Požadovaný assert contract:** U každé kombinace je nová `cgm_value` rovna staré; kde stará řada byla jen z jednoho senzoru, je nové skóre rovno starým bodům za CGM. Zkontrolovaných kombinací je víc než 100.

**Meze:** Podle komentáře je skóre bez IOB a Garmin jen body za CGM. Kombinace se slepeným trendem dvou senzorů se v bodech nesrovnávají (podle docstringu je hlídají případy 13 a 14). Stará logika je snímek z docstringu (HEAD 791bd0c7, `statistics.py` 839–886), ne produkční kód. Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-vint-n2-2026-09-28"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_vint_n2_2026_09_28.py` · **Umístění:** `1–614` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: N2, backend integrace VINT-03, VINT-06, VINT-04 a VINT-02 (28. 9. 2026). Importuje `asyncio`, `itertools`, `datetime`, `SimpleNamespace`, `Optional`, `ZoneInfo`, model `OuraDailySleep` a `services.oura_sync_service` jako `oss`. Konstanty `UTC`, `PREFER_DEXCOM` a `_seq` nemají vlastní identitu.

<a id="symbol-0649f712eb77fbf9"></a>
#### `_Rows`

**ID:** `SYMBOL-0649f712eb77fbf9` · **Umístění:** `38–43` · **Role:** pomocná definice

Atrapa výsledku dotazu s metodou `all`. Podle výskytu jména ve zdroji ho žádný z 24 případů modulu nevolá přímo; používá ho helper [`_garmin`](#symbol-c9a910aca5a091a0).

<a id="symbol-bf0e74a9b55a8db4"></a>
#### `_Rows.__init__` (metoda)

**ID:** `SYMBOL-bf0e74a9b55a8db4` · **Umístění:** `39–40` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-0649f712eb77fbf9)

Vstup řádky; uloží je.

<a id="symbol-72e6807a041d05d2"></a>
#### `_Rows.all` (metoda)

**ID:** `SYMBOL-72e6807a041d05d2` · **Umístění:** `42–43` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-0649f712eb77fbf9)

Vrátí uložené řádky.

<a id="symbol-c9a910aca5a091a0"></a>
#### `_garmin`

**ID:** `SYMBOL-c9a910aca5a091a0` · **Umístění:** `46–94` · **Role:** pomocná definice

Vstupy `monkeypatch`, funkce stahování dne a jménem existující řádky. Podle docstringu sestaví `GarminService` s atrapou DB a klienta a vrátí trojici služba, seznam pokusů a seznam zápisů. Službu založí nad vnořenou atrapou [`_garmin._Db`](#symbol-5742e7ad355f55eb) s náhodným klíčem Fernet; připojení je aktivní, bez limitu. Nahradí `_get_connection`, `_upsert_daily`, `_set_rate_limit`, `_fetch_summary`, `resolve_user_timezone` a `asyncio.sleep` vnořenými funkcemi a `_decrypt_token`, `_create_api_client` a `_restore_session` lambdami. Podle výskytu jména ve zdroji ho používá 5 z 24 případů modulu (č. 1, 2, 3, 4, 5).

<a id="symbol-5742e7ad355f55eb"></a>
#### `_garmin._Db` (vnořená třída)

**ID:** `SYMBOL-5742e7ad355f55eb` · **Umístění:** `53–58` · **Role:** pomocná definice · **Vlastník:** [`_garmin`](#symbol-c9a910aca5a091a0)

Vnořená atrapa DB: `execute` vrátí [`_Rows`](#symbol-0649f712eb77fbf9) s existujícími řádky, `commit` nic nedělá. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_garmin`) na ř. 60.

<a id="symbol-00a6f6d66358bf7c"></a>
#### `_garmin._Db.execute` (metoda)

**ID:** `SYMBOL-00a6f6d66358bf7c` · **Umístění:** `54–55` · **Role:** pomocná definice · **Vlastník:** [`_garmin._Db`](#symbol-5742e7ad355f55eb)

Asynchronní; pro jakýkoli dotaz vrátí `_Rows` s kopií existujících řádků.

<a id="symbol-a399d942e0bf04e3"></a>
#### `_garmin._Db.commit` (metoda)

**ID:** `SYMBOL-a399d942e0bf04e3` · **Umístění:** `57–58` · **Role:** pomocná definice · **Vlastník:** [`_garmin._Db`](#symbol-5742e7ad355f55eb)

Asynchronní; vrátí `None`.

<a id="symbol-d788ad094c35ad49"></a>
#### `_garmin._get_conn` (vnořená funkce)

**ID:** `SYMBOL-d788ad094c35ad49` · **Umístění:** `66–67` · **Role:** pomocná definice · **Vlastník:** [`_garmin`](#symbol-c9a910aca5a091a0)

Vnořená asynchronní náhrada `_get_connection`; vrátí atrapu připojení. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_garmin`) na ř. 85.

<a id="symbol-9244c6780745f6f7"></a>
#### `_garmin._upsert` (vnořená funkce)

**ID:** `SYMBOL-9244c6780745f6f7` · **Umístění:** `69–70` · **Role:** pomocná definice · **Vlastník:** [`_garmin`](#symbol-c9a910aca5a091a0)

Vnořená asynchronní náhrada `_upsert_daily`; připíše den do seznamu zápisů. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_garmin`) na ř. 89.

<a id="symbol-95ff8d7c45f47c5d"></a>
#### `_garmin._set_rl` (vnořená funkce)

**ID:** `SYMBOL-95ff8d7c45f47c5d` · **Umístění:** `72–73` · **Role:** pomocná definice · **Vlastník:** [`_garmin`](#symbol-c9a910aca5a091a0)

Vnořená asynchronní náhrada `_set_rate_limit`; vrátí `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_garmin`) na ř. 90.

<a id="symbol-9b29680e156b4fbf"></a>
#### `_garmin._tz` (vnořená funkce)

**ID:** `SYMBOL-9b29680e156b4fbf` · **Umístění:** `75–76` · **Role:** pomocná definice · **Vlastník:** [`_garmin`](#symbol-c9a910aca5a091a0)

Vnořená asynchronní náhrada `resolve_user_timezone`; vrátí `Europe/Prague`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_garmin`) na ř. 92.

<a id="symbol-3fdf35c026d720f4"></a>
#### `_garmin._nosleep` (vnořená funkce)

**ID:** `SYMBOL-3fdf35c026d720f4` · **Umístění:** `78–79` · **Role:** pomocná definice · **Vlastník:** [`_garmin`](#symbol-c9a910aca5a091a0)

Vnořená asynchronní náhrada `asyncio.sleep`; nečeká a vrátí `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_garmin`) na ř. 93.

<a id="symbol-e361fcab0a167d79"></a>
#### `_garmin._fetch` (vnořená funkce)

**ID:** `SYMBOL-e361fcab0a167d79` · **Umístění:** `81–83` · **Role:** pomocná definice · **Vlastník:** [`_garmin`](#symbol-c9a910aca5a091a0)

Vnořená náhrada `_fetch_summary`: připíše počáteční den do seznamu pokusů a vrátí výsledek zadané funkce stahování (nebo propustí její výjimku). Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_garmin`) na ř. 91.

<a id="symbol-f00d87e4146cf57b"></a>
#### `_summary`

**ID:** `SYMBOL-f00d87e4146cf57b` · **Umístění:** `97–100` · **Role:** pomocná definice

Jménem vstupy `failed` (výchozí 0) a `steps` (výchozí 5000). Vrátí `SimpleNamespace` s kroky a atributem `_failed_metrics`. Podle výskytu jména ve zdroji ho používají 3 z 24 případů modulu (č. 1, 3, 4).

<a id="symbol-5e377d6f944401db"></a>
#### `test_vint03_limit_plati_i_pri_vyjimce_dne._boom` (vnořená funkce)

**ID:** `SYMBOL-5e377d6f944401db` · **Umístění:** `121–122` · **Role:** pomocná definice · **Vlastník:** [případ 7.2 `test_vint03_limit_plati_i_pri_vyjimce_dne`](#symbol-1ce55658b69710e4)

Vnořená funkce stahování dne; vyvolá `RuntimeError` („garmin 502“). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 124.

<a id="symbol-f2e1eb1238ec5b62"></a>
#### `test_vint03_straz_429_dal_zastavi_hned._b` (vnořená funkce)

**ID:** `SYMBOL-f2e1eb1238ec5b62` · **Umístění:** `160–161` · **Role:** pomocná definice · **Vlastník:** [případ 7.5 `test_vint03_straz_429_dal_zastavi_hned`](#symbol-1e12d6ad0c42e980)

Vnořená funkce stahování dne; vyvolá `GarminConnectTooManyRequestsError` („429“). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 163.

<a id="symbol-9d4efaf4e21b54d7"></a>
#### `_status`

**ID:** `SYMBOL-9d4efaf4e21b54d7` · **Umístění:** `172–186` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele, řádky (slovníky s posunem `ago` ve dnech a metrikami) a počet dní (výchozí 10). Vloží `GarminDailyData` s datem dnešek v Praze minus `ago`, provede `flush` a vrátí dvojici: výsledek [`GarminService.backfill_status`](../backend/garmin-denni-souhrny.md#symbol-9f2f2aa65d9e57f1) a dnešní datum. Anotace návratu uvádí `dict`, kód vrací dvojici. Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 6, 7).

<a id="symbol-70803af0735f5807"></a>
#### `_Resp`

**ID:** `SYMBOL-70803af0735f5807` · **Umístění:** `216–222` · **Role:** pomocná definice

Atrapa HTTP odpovědi se stavem 200 a tělem v `json`. Podle výskytu jména ve zdroji ho žádný z 24 případů modulu nevolá přímo; používá ho helper [`_FakeOura`](#symbol-a76044220d6bb0c6).

<a id="symbol-0c4ad32c8130b6dd"></a>
#### `_Resp.__init__` (metoda)

**ID:** `SYMBOL-0c4ad32c8130b6dd` · **Umístění:** `217–219` · **Role:** pomocná definice · **Vlastník:** [`_Resp`](#symbol-70803af0735f5807)

Vstup tělo; nastaví `status_code` 200 a tělo uloží.

<a id="symbol-ee1050790d5bbca4"></a>
#### `_Resp.json` (metoda)

**ID:** `SYMBOL-ee1050790d5bbca4` · **Umístění:** `221–222` · **Role:** pomocná definice · **Vlastník:** [`_Resp`](#symbol-70803af0735f5807)

Vrátí uložené tělo.

<a id="symbol-a76044220d6bb0c6"></a>
#### `_FakeOura`

**ID:** `SYMBOL-a76044220d6bb0c6` · **Umístění:** `225–237` · **Role:** pomocná definice

Atrapa klienta Oura jako asynchronní kontextový správce; stránky odpovědí drží podle posledního úseku URL. Podle výskytu jména ve zdroji ho žádný z 24 případů modulu nevolá přímo; používá ho helper [`_oura_sync`](#symbol-a01fe058cb9a899e).

<a id="symbol-299addcdfa39b85a"></a>
#### `_FakeOura.__init__` (metoda)

**ID:** `SYMBOL-299addcdfa39b85a` · **Umístění:** `226–227` · **Role:** pomocná definice · **Vlastník:** [`_FakeOura`](#symbol-a76044220d6bb0c6)

Vstup slovník stránek; uloží ho.

<a id="symbol-4d7424052a78f776"></a>
#### `_FakeOura.get` (metoda)

**ID:** `SYMBOL-4d7424052a78f776` · **Umístění:** `229–231` · **Role:** pomocná definice · **Vlastník:** [`_FakeOura`](#symbol-a76044220d6bb0c6)

Asynchronní; z URL vezme poslední úsek za lomítkem a vrátí [`_Resp`](#symbol-70803af0735f5807) se stránkou pro tento endpoint, jinak s prázdnými daty a `next_token` `None`.

<a id="symbol-4189bd3f7847a485"></a>
#### `_FakeOura.__aenter__` (metoda)

**ID:** `SYMBOL-4189bd3f7847a485` · **Umístění:** `233–234` · **Role:** pomocná definice · **Vlastník:** [`_FakeOura`](#symbol-a76044220d6bb0c6)

Asynchronní; vrátí sám sebe.

<a id="symbol-65dfeb6a2f0f0df3"></a>
#### `_FakeOura.__aexit__` (metoda)

**ID:** `SYMBOL-65dfeb6a2f0f0df3` · **Umístění:** `236–237` · **Role:** pomocná definice · **Vlastník:** [`_FakeOura`](#symbol-a76044220d6bb0c6)

Asynchronní; vrátí nepravdu.

<a id="symbol-314d6582c7fe52b4"></a>
#### `_Scalar`

**ID:** `SYMBOL-314d6582c7fe52b4` · **Umístění:** `240–245` · **Role:** pomocná definice

Atrapa výsledku dotazu s metodou `scalar`. Podle výskytu jména ve zdroji ho žádný z 24 případů modulu nevolá přímo; používá ho helper [`_OuraDb`](#symbol-a7ca0615593154cf).

<a id="symbol-f36f87c331001766"></a>
#### `_Scalar.__init__` (metoda)

**ID:** `SYMBOL-f36f87c331001766` · **Umístění:** `241–242` · **Role:** pomocná definice · **Vlastník:** [`_Scalar`](#symbol-314d6582c7fe52b4)

Vstup hodnota; uloží ji.

<a id="symbol-70ff88d87eb3e55c"></a>
#### `_Scalar.scalar` (metoda)

**ID:** `SYMBOL-70ff88d87eb3e55c` · **Umístění:** `244–245` · **Role:** pomocná definice · **Vlastník:** [`_Scalar`](#symbol-314d6582c7fe52b4)

Vrátí uloženou hodnotu.

<a id="symbol-a7ca0615593154cf"></a>
#### `_OuraDb`

**ID:** `SYMBOL-a7ca0615593154cf` · **Umístění:** `248–265` · **Role:** pomocná definice

Atrapa DB pro synchronizaci Oura: řádky spánku podle data a seznam přidaných objektů. Podle výskytu jména ve zdroji ho žádný z 24 případů modulu nevolá přímo; používá ho helper [`_oura_sync`](#symbol-a01fe058cb9a899e).

<a id="symbol-2840cca33b9b16eb"></a>
#### `_OuraDb.__init__` (metoda)

**ID:** `SYMBOL-2840cca33b9b16eb` · **Umístění:** `249–251` · **Role:** pomocná definice · **Vlastník:** [`_OuraDb`](#symbol-a7ca0615593154cf)

Vstup slovník řádků podle data; založí prázdný seznam `added`.

<a id="symbol-cbb1554e5b2dd512"></a>
#### `_OuraDb.execute` (metoda)

**ID:** `SYMBOL-cbb1554e5b2dd512` · **Umístění:** `253–259` · **Role:** pomocná definice · **Vlastník:** [`_OuraDb`](#symbol-a7ca0615593154cf)

Asynchronní; když text dotazu obsahuje `FROM oura_daily_sleep` a neobsahuje `max(`, vezme z parametrů zkompilovaného dotazu první datum a vrátí [`_Scalar`](#symbol-314d6582c7fe52b4) s řádkem pro ně; jinak `_Scalar` s `None`.

<a id="symbol-38b40bc413e1f796"></a>
#### `_OuraDb.add` (metoda)

**ID:** `SYMBOL-38b40bc413e1f796` · **Umístění:** `261–262` · **Role:** pomocná definice · **Vlastník:** [`_OuraDb`](#symbol-a7ca0615593154cf)

Připíše objekt do `added`.

<a id="symbol-58ad85d938bd8f18"></a>
#### `_OuraDb.commit` (metoda)

**ID:** `SYMBOL-58ad85d938bd8f18` · **Umístění:** `264–265` · **Role:** pomocná definice · **Vlastník:** [`_OuraDb`](#symbol-a7ca0615593154cf)

Asynchronní; vrátí `None`.

<a id="symbol-4403a64d2793edd6"></a>
#### `_sleep_item`

**ID:** `SYMBOL-4403a64d2793edd6` · **Umístění:** `268–271` · **Role:** pomocná definice

Vstupy den a připravenost (výchozí 83). Vrátí položku spánku Oura: ID `s-` a den, typ `long_sleep`, celková doba 25 000 s a připravenost se skóre a odchylkou teploty 0,1. Podle výskytu jména ve zdroji ho žádný z 24 případů modulu nevolá přímo; používají ho helpery [`_oura_sync`](#symbol-a01fe058cb9a899e), [`_row`](#symbol-2ce958dc59ab5ec2).

<a id="symbol-a01fe058cb9a899e"></a>
#### `_oura_sync`

**ID:** `SYMBOL-a01fe058cb9a899e` · **Umístění:** `274–291` · **Role:** pomocná definice

Vstupy `monkeypatch`, řádek `OuraDailySleep` a denní skóre. Atrapa [`_FakeOura`](#symbol-a76044220d6bb0c6) vrací pro `sleep` položku z [`_sleep_item`](#symbol-4403a64d2793edd6) pro den řádku a pro `daily_sleep` zadané skóre. Nahradí `get_valid_token` a `resolve_user_timezone` vnořenými funkcemi a `httpx.AsyncClient` lambdou, vymaže `_last_sync_ts` a přes `asyncio.run` zavolá [`sync_oura_data`](../backend/oura-sber.md#symbol-7f89c7055a5a2351) nad [`_OuraDb`](#symbol-a7ca0615593154cf) s tímto řádkem, uživatelem 1, třemi dny zpět a `force`. Podle výskytu jména ve zdroji ho používají 3 z 24 případů modulu (č. 8, 9, 10).

<a id="symbol-ea3c0b12be8aeffe"></a>
#### `_oura_sync._token` (vnořená funkce)

**ID:** `SYMBOL-ea3c0b12be8aeffe` · **Umístění:** `281–282` · **Role:** pomocná definice · **Vlastník:** [`_oura_sync`](#symbol-a01fe058cb9a899e)

Vnořená asynchronní náhrada `get_valid_token`; vrátí syntetický token `tok`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_oura_sync`) na ř. 287.

<a id="symbol-ce9fc3d02826d7e9"></a>
#### `_oura_sync._tz` (vnořená funkce)

**ID:** `SYMBOL-ce9fc3d02826d7e9` · **Umístění:** `284–285` · **Role:** pomocná definice · **Vlastník:** [`_oura_sync`](#symbol-a01fe058cb9a899e)

Vnořená asynchronní náhrada `resolve_user_timezone`; vrátí `Europe/Prague`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_oura_sync`) na ř. 288.

<a id="symbol-2ce958dc59ab5ec2"></a>
#### `_row`

**ID:** `SYMBOL-2ce958dc59ab5ec2` · **Umístění:** `294–298` · **Role:** pomocná definice

Vstupy den, `created_at` a skóre (výchozí 83). Vrátí `OuraDailySleep` uživatele 1 s délkou spánku 25 000 s a `raw_json` z [`_sleep_item`](#symbol-4403a64d2793edd6) s připraveností 83; `created_at` nastaví dodatečně. Podle výskytu jména ve zdroji ho používá 5 z 24 případů modulu (č. 8, 9, 10, 11, 12).

<a id="symbol-54f0a65199b50d9a"></a>
#### `_gr`

**ID:** `SYMBOL-54f0a65199b50d9a` · **Umístění:** `354–363` · **Role:** pomocná definice

Vstupy ID uživatele, hodnota, minuty zpět a zdroj. Zvýší počítadlo `_seq` a vrátí `GlucoseReading` bez kalibrace s časem teď minus zadané minuty a klíčem `n2-…` ze zdroje, pořadí a sekund. Podle výskytu jména ve zdroji ho používá 9 z 24 případů modulu (č. 13, 14, 15, 16, 17, 18, 19, 20, 22).

<a id="symbol-489969ebbf3fb2ab"></a>
#### `_risk`

**ID:** `SYMBOL-489969ebbf3fb2ab` · **Umístění:** `366–379` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele, preference (nebo `None`), řádky a jménem IOB. Podle potřeby přidá `UserProfile` s preferencí, řádky a `IOBTimeline` s IOB 1 min zpět, provede `flush` a vrátí [`calculate_risk_score`](../backend/statistiky-signaly-trendy.md#symbol-1342e7da0ddd6799). Podle výskytu jména ve zdroji ho používá 10 z 24 případů modulu (č. 13, 14, 15, 16, 17, 18, 19, 20, 21, 22).

<a id="symbol-b402539a5be8582a"></a>
#### `_Res`

**ID:** `SYMBOL-b402539a5be8582a` · **Umístění:** `508–519` · **Role:** pomocná definice

Atrapa výsledku dotazu pro mřížku: řádky a skalár. Podle výskytu jména ve zdroji ho žádný z 24 případů modulu nevolá přímo; používá ho helper [`_RiskDb`](#symbol-f0bada807d6fef05).

<a id="symbol-4caf6dc2fac091db"></a>
#### `_Res.__init__` (metoda)

**ID:** `SYMBOL-4caf6dc2fac091db` · **Umístění:** `509–510` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-b402539a5be8582a)

Vstupy řádky (výchozí prázdné) a skalár; uloží je.

<a id="symbol-af8bc94180ac61fd"></a>
#### `_Res.scalars` (metoda)

**ID:** `SYMBOL-af8bc94180ac61fd` · **Umístění:** `512–513` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-b402539a5be8582a)

Vrátí sám sebe.

<a id="symbol-18ec57f5df2cdead"></a>
#### `_Res.all` (metoda)

**ID:** `SYMBOL-18ec57f5df2cdead` · **Umístění:** `515–516` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-b402539a5be8582a)

Vrátí uložené řádky.

<a id="symbol-dba88a27e47ee19e"></a>
#### `_Res.scalar` (metoda)

**ID:** `SYMBOL-dba88a27e47ee19e` · **Umístění:** `518–519` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-b402539a5be8582a)

Vrátí uložený skalár.

<a id="symbol-f0bada807d6fef05"></a>
#### `_RiskDb`

**ID:** `SYMBOL-f0bada807d6fef05` · **Umístění:** `522–532` · **Role:** pomocná definice

Atrapa DB pro [`calculate_risk_score`](../backend/statistiky-signaly-trendy.md#symbol-1342e7da0ddd6799) s řádky glykémie a preferencí. Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 24).

<a id="symbol-e8e732850dc0e149"></a>
#### `_RiskDb.__init__` (metoda)

**ID:** `SYMBOL-e8e732850dc0e149` · **Umístění:** `523–524` · **Role:** pomocná definice · **Vlastník:** [`_RiskDb`](#symbol-f0bada807d6fef05)

Vstupy řádky a preference; uloží je.

<a id="symbol-d3866dc7e454b269"></a>
#### `_RiskDb.execute` (metoda)

**ID:** `SYMBOL-d3866dc7e454b269` · **Umístění:** `526–532` · **Role:** pomocná definice · **Vlastník:** [`_RiskDb`](#symbol-f0bada807d6fef05)

Asynchronní; pro dotaz na `glucose_readings` vrátí [`_Res`](#symbol-b402539a5be8582a) s 60 nejnovějšími řádky (řazení lambdou podle času sestupně), pro dotaz s `user_profiles` `_Res` se skalárem preference, jinak prázdný `_Res`.

<a id="symbol-ea9587d38be86fea"></a>
#### `_legacy_cgm_part`

**ID:** `SYMBOL-ea9587d38be86fea` · **Umístění:** `535–565` · **Role:** pomocná definice

Vstupy řádky, preference a čas. Podle docstringu snímek logiky před VINT-02 (HEAD 791bd0c7, `statistics.py` 839–886, nečteno), vrací hodnotu, trend, body za CGM a příznak řady z jednoho senzoru. Vezme 60 nejnovějších řádků; když [`select_for_alarm`](../backend/cgm-zdroje.md#symbol-6fd7dfff1802899b) bod vybere, hodnota je jeho a řada jsou řádky téhož zdroje podle [`source_id_for_reading`](../backend/cgm-zdroje.md#symbol-2da24cade9439f8a), jinak nejnovější hodnota a čtyři nejnovější řádky. Trend z rozdílu prvního a posledního bodu řady za minutu: pod −0,2 `rapidly_falling`, pod −0,1 `falling`, nad 0,1 `rising`, jinak `stable`. Body: 40 pod 4,5 při klesání, jinak 35 pod 4,0, jinak 25 pod 5,0 při rychlém klesání. Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 24).

<a id="symbol-8ebfd8b5ea6d6443"></a>
#### `_grid`

**ID:** `SYMBOL-8ebfd8b5ea6d6443` · **Umístění:** `568–582` · **Role:** pomocná definice

Generátor bez vstupů. Pro tři preference (žádná, `PREFER_DEXCOM`, `libre_linkup`), nula až dva body Dexcomu a nula až jeden bod Libre ze stáří 16, 17,5 a 19,5 min (ne oba prázdné, bez shodného stáří) a dvojice hodnot z 3,2, 4,4 a 9,0 vydá pětice preference, stáří Dexcomu, stáří Libre a obě hodnoty. Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 24).

## Modul 8: `test_vysledek_dalsi_smycky_2026_09_24b.py`

**Zdroj:** `backend/tests/test_vysledek_dalsi_smycky_2026_09_24b.py`

Serverový modul (24. 9. 2026 b) podle docstringu zamyká rozhodnutí, které smyčky v `tasks/` zaznamenávají výsledek: jen ty v `task_registry.OUTCOME_TASKS` (dnes jediná, vyhodnocení výsledku notifikací), aby se [`record_outcome`](../backend/zivotni-cyklus.md#symbol-82cccaf6b1bb2ea4) nerozšířil do smyček, které nic nepředpovídají, nebo do alarmové cesty. Druhá půlka hlídá projekci pro dohled ([`_scheduler_summary`](../dohled/server-jadro.md#symbol-7fccc6ca1dadb678) a [`_outcome_projection`](../dohled/server-jadro.md#symbol-778ac304d3c83b56)) ve třech stavech: měří a má data, měří, ale zatím nevíme, a neměří; stav „nevíme“ nesmí vypadat jako 0 %. Podle docstringu soubor nesahá na klasifikaci, prahy ani bolusovou matematiku. Registr smyček se importuje jako `reg`, služba dohledu jako `ads`; konstanty `_BACKEND` a `_TASKS_DIR` (adresář `backend/tasks`) nemají vlastní identitu. Automatická fixture [`_cisty_registr`](#symbol-0aaaf59fc4d7f298) před případem i po něm vynuluje registr a zapne `task_outcome_recording_enabled`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-e752470e603fc8df"></a>
#### 1. Výsledek měří jen vyhodnocení notifikací

**ID:** `SYMBOL-e752470e603fc8df` · **Funkce:** `51–59` · **Původní název:** `test_vysledek_meri_JEN_notification_outcome_monitor`

**Příprava:** Bez fixture jménem; registr smyček `reg`.

**Požadovaný assert contract:** Množina `OUTCOME_TASKS` je přesně `{TASK_NOTIFICATION_OUTCOME}` a je podmnožinou `EXPECTED_TASKS`.

**Meze:** Zdůvodnění per smyčka je podle docstringu v komentáři u `OUTCOME_TASKS`; test ho zde nečte (viz případ 4). Vazba: bez CALC karty (případ kontroluje, které smyčky výsledek měří, ne výpočet).

<a id="symbol-e7d6310a53d75cbb"></a>
#### 2. Smyčky, které neměří, o record_outcome nevědí

**ID:** `SYMBOL-e7d6310a53d75cbb` · **Funkce:** `62–80` · **Původní název:** `test_smycky_ktere_NEMERI_o_record_outcome_vubec_nevi`

**Příprava:** Bez fixture jménem; text souborů `tasks/*.py` kromě `task_registry.py`, `notification_outcome_monitor.py` a `__init__.py`.

**Požadovaný assert contract:** Žádný z ostatních souborů neobsahuje volání `record_outcome(` ani samotný text `record_outcome`.

**Meze:** Povolený `__init__.py` docstring nejmenuje. Jde o textovou kontrolu, ne o běh smyček. Vazba: bez CALC karty (případ kontroluje, které smyčky výsledek měří, ne výpočet).

<a id="symbol-44698c4fcb311816"></a>
#### 3. Smyčka, která měří, record_outcome opravdu volá

**ID:** `SYMBOL-44698c4fcb311816` · **Funkce:** `83–92` · **Původní název:** `test_smycka_ktera_MERI_record_outcome_opravdu_vola`

**Příprava:** Bez fixture jménem; mapa smyčky `TASK_NOTIFICATION_OUTCOME` na soubor `notification_outcome_monitor.py`.

**Požadovaný assert contract:** Pro smyčky z `OUTCOME_TASKS` obsahuje text jejich souboru volání `record_outcome(`.

**Meze:** Smyčka mimo mapu by skončila chybou `KeyError`; test pro ni jinou zprávu nemá. Vazba: bez CALC karty (případ kontroluje, které smyčky výsledek měří, ne výpočet).

<a id="symbol-aaba8a348db2b44c"></a>
#### 4. Zdůvodnění je zapsané u rozhodnutí

**ID:** `SYMBOL-aaba8a348db2b44c` · **Funkce:** `95–104` · **Původní název:** `test_zduvodneni_je_zapsane_u_rozhodnuti`

**Příprava:** Bez fixture jménem; zdroj modulu registru přes `inspect.getsource`, úsek od 2500 znaků před prvním výskytem `OUTCOME_TASKS` po text `OUTCOME_TASKS: tuple`.

**Požadovaný assert contract:** Úsek obsahuje jména `outcome_monitor`, `bolus_outcome_monitor`, `proactive_alerts_monitor`, `post_meal_monitor`, `risk_monitor` a `model_shadow`.

**Meze:** Stačí výskyt jména v úseku, ne celé zdůvodnění. Zdroj registru se zde nečetl. Vazba: bez CALC karty (případ kontroluje, které smyčky výsledek měří, ne výpočet).

<a id="symbol-cd5d2c3c374d86aa"></a>
#### 5. Snímek odliší měří od neměří

**ID:** `SYMBOL-cd5d2c3c374d86aa` · **Funkce:** `111–120` · **Původní název:** `test_snapshot_odlisi_meri_od_nemeri`

**Příprava:** Bez fixture jménem; [`snapshot`](../backend/zivotni-cyklus.md#symbol-d515f5582b99d5cc) po vynulování.

**Požadovaný assert contract:** Smyčka výsledku notifikací má `outcome_measured` pravda; sedm dalších smyček (výsledek jídla, výsledek bolusu, proaktivní, po jídle, riziko, stín modelu a Dexcom) má `outcome_measured` nepravda, `outcome_total` 0 a `outcome_hit_rate_pct` `None`.

**Meze:** Jen tyto smyčky. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-cc97f9aae0fa36af"></a>
#### 6. Snímek měří, i když smyčka ještě netikla

**ID:** `SYMBOL-cc97f9aae0fa36af` · **Funkce:** `123–130` · **Původní název:** `test_snapshot_meri_i_kdyz_smycka_jeste_netikla`

**Příprava:** Bez fixture jménem; položka smyčky výsledku notifikací ze snímku [`snapshot`](../backend/zivotni-cyklus.md#symbol-d515f5582b99d5cc).

**Požadovaný assert contract:** `ever_ran` nepravda, `outcome_measured` pravda a `outcome_hit_rate_pct` `None`.

**Meze:** Podle komentáře „zatím nevíme“, ne 0. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-b925708ecfbec381"></a>
#### 7. Dohled dostane tři stavy

**ID:** `SYMBOL-b925708ecfbec381` · **Funkce:** `142–160` · **Původní název:** `test_dohled_dostane_tri_stavy`

**Příprava:** Bez fixture jménem; [`record_outcome`](../backend/zivotni-cyklus.md#symbol-82cccaf6b1bb2ea4) čtyřikrát pro smyčku výsledku notifikací (dva zásahy, jedno minutí a jeden neznámý výsledek s různými klíči); položky dohledu z [`_polozka`](#symbol-bc0badba67210866).

**Požadovaný assert contract:** Projekce smyčky notifikací je přesně `measured` pravda, `hit` 2, `miss` 1, `unknown` 1, `total` 4 a `hit_rate_pct` 66,7 (podle komentáře ze zásahů a minutí bez neznámých). Projekce smyčky výsledku jídla má `measured` nepravda, `total` 0 a `hit_rate_pct` `None`.

**Meze:** Stav „měří, zatím nevíme“ hlídá případ 8. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-40d31b7f96ec135a"></a>
#### 8. Bez dat dohled dostane None, ne nulu

**ID:** `SYMBOL-40d31b7f96ec135a` · **Funkce:** `163–170` · **Původní název:** `test_dohled_u_bez_dat_dostane_None_a_ne_nulu`

**Příprava:** Bez fixture jménem; položka smyčky výsledku notifikací z [`_polozka`](#symbol-bc0badba67210866) bez záznamů.

**Požadovaný assert contract:** `measured` pravda, `hit`, `miss`, `unknown` a `total` jsou nuly a `hit_rate_pct` je `None`.

**Meze:** Jen tento stav. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-09414c567c0a8ec0"></a>
#### 9. Projekce neobsahuje pacientská data

**ID:** `SYMBOL-09414c567c0a8ec0` · **Funkce:** `173–180` · **Původní název:** `test_projekce_neobsahuje_pacientska_data`

**Příprava:** Bez fixture jménem; jeden zásah přes [`record_outcome`](../backend/zivotni-cyklus.md#symbol-82cccaf6b1bb2ea4) a položka z [`_polozka`](#symbol-bc0badba67210866).

**Požadovaný assert contract:** Klíče projekce jsou přesně `measured`, `hit`, `miss`, `unknown`, `total` a `hit_rate_pct`; čtyři počty jsou `int`, ne `bool`.

**Meze:** Že registr pacientská data nemá, uvádí docstring; test kontroluje jen klíče a typy. Vazba: bez CALC karty (případ kontroluje zdrojový text, allowlist nebo tvar odpovědi, ne výpočet).

<a id="symbol-1126a0f8a6793112"></a>
#### 10. Projekce přežije starší registr bez výsledku

**ID:** `SYMBOL-1126a0f8a6793112` · **Funkce:** `183–199` · **Původní název:** `test_projekce_prezije_starsi_registr_bez_vysledku`

**Příprava:** Bez fixture jménem; ruční snímek s jedinou smyčkou `x` bez polí `outcome_*` pro [`_scheduler_summary`](../dohled/server-jadro.md#symbol-7fccc6ca1dadb678) a přímá volání [`_outcome_projection`](../dohled/server-jadro.md#symbol-778ac304d3c83b56).

**Požadovaný assert contract:** Položka dohledu nemá klíč `outcome`. Projekce slovníku s nesmyslným `outcome_hit` `x` a `outcome_miss` `None` je `measured` nepravda, nulové počty a `hit_rate_pct` `None`; projekce `None` je `None`.

**Meze:** Jen tyto vstupy. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-bc6b0b0be964720f"></a>
#### 11. Projekce přepočítá procento ze součtů

**ID:** `SYMBOL-bc6b0b0be964720f` · **Funkce:** `202–211` · **Původní název:** `test_projekce_prepocitava_procento_ze_souctu`

**Příprava:** Bez fixture jménem; [`_outcome_projection`](../dohled/server-jadro.md#symbol-778ac304d3c83b56) se zásahem 1, minutím 3, neznámými 10 a dodaným procentem 99,0.

**Požadovaný assert contract:** `hit_rate_pct` 25,0 a `total` 14.

**Meze:** Jen tento vstup. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-c563ab26291944f0"></a>
#### 12. Projekce pro dohled je čistá paměť

**ID:** `SYMBOL-c563ab26291944f0` · **Funkce:** `218–225` · **Původní název:** `test_projekce_pro_dohled_je_cista_pamet`

**Příprava:** Bez fixture jménem; [`_outcome_projection`](../dohled/server-jadro.md#symbol-778ac304d3c83b56) a její zdroj přes `inspect.getsource`.

**Požadovaný assert contract:** Funkce není korutina a její text neobsahuje `await`, `AsyncSessionLocal`, `db.execute` ani `select(`.

**Meze:** Jen textová kontrola; vyhledává se `await` s mezerou za slovem. Vazba: bez CALC karty (případ kontroluje zdrojový text, allowlist nebo tvar odpovědi, ne výpočet).

<a id="symbol-261852e82b3a25a7"></a>
#### 13. Vypínač vypne i to, co vidí dohled

**ID:** `SYMBOL-261852e82b3a25a7` · **Funkce:** `228–240` · **Původní název:** `test_vypinac_vypne_i_to_co_vidi_dohled`

**Příprava:** Fixture `monkeypatch`; `task_outcome_recording_enabled` nepravda; pro smyčku výsledku notifikací [`record_outcome`](../backend/zivotni-cyklus.md#symbol-82cccaf6b1bb2ea4) (minutí), `record_tick` s intervalem 1800 s a `record_success` s jedním zpracovaným; položka z [`_polozka`](#symbol-bc0badba67210866).

**Požadovaný assert contract:** Stav položky je `STATE_OK`; projekce má `total` 0, `hit_rate_pct` `None` a `measured` pravda.

**Meze:** Podle komentáře smyčka měří, jen je zrovna vypnuto. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-vysledek-dalsi-smycky-2026-09-24b"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_vysledek_dalsi_smycky_2026_09_24b.py` · **Umístění:** `1–240` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: které další smyčky měří výsledek a proč většina ne (24. 9. 2026 b), zadání majitele a projekce pro dohled. Importuje `inspect`, `re`, `pathlib.Path`, `pytest`, `services.admin_dashboard_service` jako `ads` a `tasks.task_registry` jako `reg`. Konstanty `_BACKEND` a `_TASKS_DIR` nemají vlastní identitu.

<a id="symbol-0aaaf59fc4d7f298"></a>
#### `_cisty_registr`

**ID:** `SYMBOL-0aaaf59fc4d7f298` · **Umístění:** `38–44` · **Role:** pomocná definice

Automatická fixture (`pytest.fixture`, `autouse=True`) s parametrem `monkeypatch`. Před případem zavolá [`reset_for_tests`](../backend/zivotni-cyklus.md#symbol-b9b582b350a4daf3) a zapne `task_outcome_recording_enabled` v `config.settings` (`raising=False`), po případu registr znovu vynuluje. Jménem ji žádný případ nežádá; jako automatická fixture modulu se uplatní u jeho 13 případů.

<a id="symbol-bc0badba67210866"></a>
#### `_polozka`

**ID:** `SYMBOL-bc0badba67210866` · **Umístění:** `137–139` · **Role:** pomocná definice

Vstup jméno smyčky. Ze snímku [`snapshot`](../backend/zivotni-cyklus.md#symbol-d515f5582b99d5cc) sestaví položky [`_scheduler_summary`](../dohled/server-jadro.md#symbol-7fccc6ca1dadb678) a vrátí první se zadaným jménem. Podle výskytu jména ve zdroji ho používají 4 z 13 případů modulu (č. 7, 8, 9, 13).

## Modul 9: `test_vyzkum_shadow_m3_2026_09_2x.py`

**Zdroj:** `backend/tests/test_vyzkum_shadow_m3_2026_09_2x.py`

Serverový modul V6-C (26. 9. 2026) hlídá podle docstringu poctivost výzkumných čísel: shadow Modelu A, veřejná data a bránu M3 (nálezy INT06, INT12, RS04, RS05, RS06 a RS14). Podle docstringu každý test popisuje správné chování a na kódu před opravou spadl (záznam `V6-C.md`, nečteno) a nic z toho nemění návrh dávky, alarmy ani to, co uživatel vidí. INT06 (pozdě dorazivší Libre nesmí přepnout realitu predikce z Dexcomu, kotva zdroje, migrace 0094) jde přes testovací PostgreSQL a službu `model_shadow_service` (import jako `svc`); INT12, RS04, RS05, RS06 a RS14 jsou čisté funkce nebo skripty s atrapami. Docstring uvádí spuštění v sandboxu s Pythonem 3.12 a PostgreSQL. Konstanty `UTC`, `DEXCOM` (`dexcom_share`), `LIBRE` (`libre_api`), `T` (20. 9. 2026 10:00 UTC), `_MIGRACE` (cesta `0094_model_shadow_anchor.py`), `_AZT_HLAVICKA` a `STUDIE` (DCLP3, DCLP5, Flair, IOBP2) nemají vlastní identitu. Vlastní fixture [`shadow_bez_modelu`](#symbol-20c155d9c5650671) vyřadí model ze shadow cyklu. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Čtyři asynchronní případy nemají značku `asyncio` a spoléhají na `asyncio_mode = auto` z `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-383a77e30fc112e9"></a>
#### 1. INT06: pozdní Libre nepřepne realitu Dexcomu z 5 na 20

**ID:** `SYMBOL-383a77e30fc112e9` · **Funkce:** `83–118` · **Původní název:** `test_int06_pozdni_libre_neprepne_dexcom_label_5_na_20`

**Příprava:** Fixture `db`, `test_user`, `monkeypatch` a [`shadow_bez_modelu`](#symbol-20c155d9c5650671). Nejprve řádky Dexcomu z [`_reading`](#symbol-083450b03ed97fe2) s hodnotou 5,0 po 5 min (sériové číslo `DX-1`, na server o 3 min později) od 9:30 do 10:00; čas služby `_utcnow` 10:04 (lambda) a [`run_shadow_cycle`](../backend/model-a.md#symbol-056bc72261f5cf55). Potom Dexcom 10:05–10:40 a pozdě Libre (`LB-1`) 10:00 = 5,5, 10:15 = 12,0 a 10:30 = 20,0, vše dorazivší v 10:40; čas 10:45 a [`run_actual_fill`](../backend/model-a.md#symbol-faf471691646539f). Řádek predikce z [`_radek`](#symbol-e91e6d3be74cb9dd).

**Požadovaný assert contract:** Shadow cyklus vytvoří aspoň jeden řádek. Řádek pro 10:00 a Dexcom má vyplněné `actual_filled_at` a `actual_cgm` 5,0 (`pytest.approx`).

**Meze:** Komentář modulu popisuje dřívější chybu (realita 20,0 z Libre); test ji nereprodukuje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-1c8f9cbfe56809fc"></a>
#### 2. INT06: kotva se ukládá při predikci

**ID:** `SYMBOL-1c8f9cbfe56809fc` · **Funkce:** `121–142` · **Původní název:** `test_int06_kotva_se_uklada_pri_predikci`

**Příprava:** Fixture `db`, `test_user`, `monkeypatch` a [`shadow_bez_modelu`](#symbol-20c155d9c5650671); řádky Dexcomu z [`_reading`](#symbol-083450b03ed97fe2) s hodnotou 5,0 po 5 min (sériové číslo `DX-1`, na server o 3 min později) od 9:30 do 10:00; čas 10:04 a [`run_shadow_cycle`](../backend/model-a.md#symbol-056bc72261f5cf55); řádek z [`_radek`](#symbol-e91e6d3be74cb9dd).

**Požadovaný assert contract:** `anchor_decision` `single_causal_candidate`, `anchor_source` Dexcom, `anchor_timestamp` 10:00, `anchor_available_at` 10:03 (podle komentáře čas příchodu na server), `anchor_reading_id` vyplněné a `anchor_sensor_key_sha256` má 64 znaků a neobsahuje sériové číslo.

**Meze:** Podle komentáře se ukládá jen otisk sériového čísla. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-d28d276c23e70744"></a>
#### 3. INT06: starý řádek bez kotvy se uzavře bez vymyšlené reality

**ID:** `SYMBOL-d28d276c23e70744` · **Funkce:** `145–167` · **Původní název:** `test_int06_stary_radek_bez_kotvy_se_uzavre_bez_vymyslene_reality`

**Příprava:** Fixture `db`, `test_user`, `monkeypatch` a [`shadow_bez_modelu`](#symbol-20c155d9c5650671); řádky Dexcomu z [`_reading`](#symbol-083450b03ed97fe2) s hodnotou 5,0 po 5 min (sériové číslo `DX-1`, na server o 3 min později) od 9:30 do 10:40 a ručně vložený řádek `ModelAShadowPrediction` bez kotvy (stav `unavailable`, důvod `model_not_deployed`, cíl 10:30); čas 10:45 a [`run_actual_fill`](../backend/model-a.md#symbol-faf471691646539f); řádek z [`_radek`](#symbol-e91e6d3be74cb9dd).

**Požadovaný assert contract:** `actual_filled_at` je vyplněné, `actual_cgm` je `None` a `reason` obsahuje `label:legacy_no_anchor`.

**Meze:** Podle docstringu zdroj v okamžiku predikce nejde doložit a realita zůstane neznámá (DK11). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-cbbd6b53991ba972"></a>
#### 4. INT06: kotvená realita jako čistá funkce

**ID:** `SYMBOL-cbbd6b53991ba972` · **Funkce:** `170–203` · **Původní název:** `test_int06_kotvena_realita_je_cista_funkce`

**Příprava:** Bez fixture; body `RawCgmReading`: Dexcom 5,0 po 5 min od 9:30 do 10:40 (ID 94–108) a Libre 5,5, 12,0 a 20,0 v 10:00, 10:15 a 10:30; kotva `single_causal_candidate` na čtení `100` s otiskem z [`_sensor_key_sha256`](../backend/model-a.md#symbol-f9aabf217d4628f1); [`_construct_anchored_label`](../backend/model-a.md#symbol-f060fc6e9610c0c2).

**Požadovaný assert contract:** S kotvou a cílem 10:30 je hodnota 5,0. S kotvou `concurrent_sensor_conflict` bez čtení je hodnota `None` a důvod `source_abstained_at_decision`. S cílem 10:35 volání skončí `ValueError` se zprávou `target_mismatch`.

**Meze:** Jen tato situace. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-d9e010dbed27e4c2"></a>
#### 5. INT06: migrace 0094 navazuje na 0093 a je jediná hlava

**ID:** `SYMBOL-d9e010dbed27e4c2` · **Funkce:** `219–224` · **Původní název:** `test_int06_migrace_navazuje_na_0093_a_je_jedina_hlava`

**Příprava:** Bez fixture; modul migrace z [`_migrace`](#symbol-e2a0ae0ffd89f04c) a text souborů `*.py` v adresáři migrací.

**Požadovaný assert contract:** `revision` je `0094` a `down_revision` `0093`; jediný soubor s textem `down_revision = "0093"` je soubor migrace 0094.

**Meze:** Textové hledání; jiný zápis `down_revision` by případ nepoznal. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-47a70b01c58d0bed"></a>
#### 6. INT06: upgrade a downgrade migrace jen přidává

**ID:** `SYMBOL-47a70b01c58d0bed` · **Funkce:** `227–259` · **Původní název:** `test_int06_migrace_upgrade_downgrade_jen_pridava`

**Příprava:** Fixture `db` a `test_user`; modul z [`_migrace`](#symbol-e2a0ae0ffd89f04c); řádek predikce s hodnotou 6,1 a intervalem 5,0–7,0. Na spojení session přes `run_sync` provede vnořená [`test_int06_migrace_upgrade_downgrade_jen_pridava._beh`](#symbol-95e17d241f1ec04b) dvakrát `downgrade` a potom dvakrát `upgrade` ([`upgrade`](../backend/migrace-korekce-idempotence-0090-0094.md#symbol-7103ee3f8cca78c9)); sloupce tabulky čte vnořená [`test_int06_migrace_upgrade_downgrade_jen_pridava._sloupce`](#symbol-7644d3fceaaf9c7e). Podle docstringu jde o skutečnou PostgreSQL v transakci testu.

**Požadovaný assert contract:** Po downgrade nejsou v tabulce žádné nové sloupce z `COLUMNS` migrace, po upgrade jsou všechny; řádek uživatele má dál `predicted_value` 6,1 a `anchor_decision` `None` (podle komentáře žádný backfill).

**Meze:** Že se DDL na konci vrátí, uvádí docstring. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-daf848e8e57c581a"></a>
#### 7. INT12: změna hodnoty v CSV změní otisk obsahu

**ID:** `SYMBOL-daf848e8e57c581a` · **Funkce:** `290–304` · **Původní název:** `test_int12_zmena_hodnoty_v_csv_zmeni_otisk_obsahu`

**Příprava:** Fixture `tmp_path`; společný falešný archiv (bajty, ne zip); tři kořeny z [`_azt_root`](#symbol-fb8344f08379bc7d) s CSV z [`_azt_csv`](#symbol-73e790c484b631f1) (druhá glykémie 100, 200 a znovu 100); [`load_azt1d`](../backend/model-a-data.md#symbol-141eb9d7301aa1c4).

**Požadovaný assert contract:** `content_fingerprint` se pro 100 a 200 liší, `fingerprint` je stejný a pro dvě stejná data je `content_fingerprint` stejný.

**Meze:** Podle komentáře se identita splitu záměrně nemění, protože je semínkem výběru zapečetěných osob. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-e6bbf9584d3714b8"></a>
#### 8. INT12: CSV jiné než v archivu se odmítne

**ID:** `SYMBOL-e6bbf9584d3714b8` · **Funkce:** `314–317` · **Původní název:** `test_int12_csv_jine_nez_v_archivu_se_odmitne`

**Příprava:** Fixture `tmp_path`; kořen z [`_azt_root`](#symbol-fb8344f08379bc7d) s CSV (200) a zip z [`_zip_s`](#symbol-86e3edbe451be3e4) s CSV (100); [`load_azt1d`](../backend/model-a-data.md#symbol-141eb9d7301aa1c4).

**Požadovaný assert contract:** Volání skončí `ValueError` se zprávou obsahující „archiv“.

**Meze:** Jen tento rozdíl. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-2366691fff635429"></a>
#### 9. INT12: CSV shodné s archivem je ověřené

**ID:** `SYMBOL-2366691fff635429` · **Funkce:** `320–324` · **Původní název:** `test_int12_csv_shodne_s_archivem_je_overene`

**Příprava:** Fixture `tmp_path`; kořen z [`_azt_root`](#symbol-fb8344f08379bc7d) i zip z [`_zip_s`](#symbol-86e3edbe451be3e4) se stejným CSV (100); [`load_azt1d`](../backend/model-a-data.md#symbol-141eb9d7301aa1c4).

**Požadovaný assert contract:** Metadata mají `tabular_vs_archive` `overeno` a neprázdné `tabular_files_sha256`.

**Meze:** Hodnotu otisku nečte. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-6ed8601819c57df3"></a>
#### 10. INT12: archiv bez CSV je „neznámo“, ne chyba

**ID:** `SYMBOL-6ed8601819c57df3` · **Funkce:** `327–332` · **Původní název:** `test_int12_archiv_bez_csv_je_neznamo_ne_chyba`

**Příprava:** Fixture `tmp_path`; archiv s bajty, které nejsou zip (podle komentáře nejde ověřit, ale nepadá); kořen z [`_azt_root`](#symbol-fb8344f08379bc7d) s CSV (100); [`load_azt1d`](../backend/model-a-data.md#symbol-141eb9d7301aa1c4).

**Požadovaný assert contract:** Metadata mají `tabular_vs_archive` `nelze_overit`.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-cdf7a0292121301b"></a>
#### 11. RS04: porce změněná po dávce se nezapíše

**ID:** `SYMBOL-cdf7a0292121301b` · **Funkce:** `407–413` · **Původní název:** `test_rs04_porce_zmenena_po_davce_se_nezapise`

**Příprava:** Fixture `monkeypatch`; situace z [`_rs04_situace`](#symbol-74287e3245392f79) s porcí 200 g změněnou hodinu po dávce; skript spuštěný přes [`_rs04_pust`](#symbol-a55f7cceb941192a).

**Požadovaný assert contract:** Dávka má `meal_carbs_snapshot` i `meal_carbs_snapshot_at` `None`.

**Meze:** Podle komentáře modulu dřív backfill zapsal sacharidy z dnešní porce. Volání [`_run`](../provoz/backfill-snapshotu-jidla.md#symbol-a8fb8ead34440286) s argumentem `True` (význam se zde nečetl). Vazba: bez CALC karty (případ kontroluje hledání potravin nebo zápis sacharidů jídla, ne výpočet).

<a id="symbol-f3cffad45eb8ef25"></a>
#### 12. RS04: doložené nezměněné jídlo se zapíše

**ID:** `SYMBOL-f3cffad45eb8ef25` · **Funkce:** `416–420` · **Původní název:** `test_rs04_dolozene_nezmenene_jidlo_se_zapise`

**Příprava:** Fixture `monkeypatch`; situace z [`_rs04_situace`](#symbol-74287e3245392f79) bez změny porce (100 g, katalog 30 g na 100 g); [`_rs04_pust`](#symbol-a55f7cceb941192a).

**Požadovaný assert contract:** `meal_carbs_snapshot` je 30,0 (`pytest.approx`) a `meal_carbs_snapshot_at` se rovná času dávky.

**Meze:** Jen tato situace. Vazba: bez CALC karty (případ kontroluje hledání potravin nebo zápis sacharidů jídla, ne výpočet).

<a id="symbol-195cef17406a0174"></a>
#### 13. RS04: neznámé razítko jídla se nezapíše

**ID:** `SYMBOL-195cef17406a0174` · **Funkce:** `423–427` · **Původní název:** `test_rs04_nezname_razitko_jidla_se_nezapise`

**Příprava:** Fixture `monkeypatch`; situace z [`_rs04_situace`](#symbol-74287e3245392f79) bez změny porce, ale `updated_at` jídla nastavené na `None`; [`_rs04_pust`](#symbol-a55f7cceb941192a).

**Požadovaný assert contract:** `meal_carbs_snapshot` je `None`.

**Meze:** `meal_carbs_snapshot_at` nekontroluje. Vazba: bez CALC karty (případ kontroluje hledání potravin nebo zápis sacharidů jídla, ne výpočet).

<a id="symbol-e47065b7c360852d"></a>
#### 14. RS05: zapečetěné osoby nedorazí do osobního vyhodnocení

**ID:** `SYMBOL-e47065b7c360852d` · **Funkce:** `457–503` · **Původní název:** `test_rs05_zapecetene_osoby_nedorazi_do_osobniho_vyhodnoceni`

**Příprava:** Fixture `monkeypatch`; data z [`_public_dataset`](#symbol-17be0a55b5412e2c) pro 6 osob, vzorky, otisk a populační manifest ze `services.public_backtest`; zapečetěné osoby z `holdout`. Ve skriptu `scripts.public_data_m1m2` nahradí vyhodnocení modelů vnořená [`test_rs05_zapecetene_osoby_nedorazi_do_osobniho_vyhodnoceni.fake_eval`](#symbol-53b8160d85edb5c4), souhrn [`test_rs05_zapecetene_osoby_nedorazi_do_osobniho_vyhodnoceni.fake_summary`](#symbol-cab92a8cdc1a0a51) a tvorbu osobních manifestů špion [`test_rs05_zapecetene_osoby_nedorazi_do_osobniho_vyhodnoceni.spy_manifests`](#symbol-b39f4d330c3b96de); potom `_run_personalized_azt1d`.

**Požadovaný assert contract:** Zapečetěných osob je aspoň jedna. Žádná zapečetěná osoba nedostala osobní manifest ani se nevyhodnotila; `population_sealed_subjects_excluded` se rovná jejich počtu a nejsou mezi úspěšnými ani neúspěšnými.

**Meze:** Výpočty skriptu jsou nahrazené; test sleduje jen, které osoby k nim doputují. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-beec6b131f0d597b"></a>
#### 15. RS05: jiná identita dat se odmítne

**ID:** `SYMBOL-beec6b131f0d597b` · **Funkce:** `506–523` · **Původní název:** `test_rs05_jina_identita_dat_se_odmitne`

**Příprava:** Bez fixture; data z [`_public_dataset`](#symbol-17be0a55b5412e2c) pro 6 osob a populační manifest; `_run_personalized_azt1d` s jiným otiskem dat `sha256:jina-data`.

**Požadovaný assert contract:** Volání skončí `ValueError` se zprávou obsahující „identit“.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-95d467e155144a5e"></a>
#### 16. RS06: jeden přispěvatel a sedm prázdných neprojde

**ID:** `SYMBOL-95d467e155144a5e` · **Funkce:** `582–587` · **Původní název:** `test_rs06_jeden_prispevatel_a_sedm_prazdnych_neprojde`

**Příprava:** Fixture `monkeypatch`; výsledek z [`_evaluate_ext`](#symbol-6540ec1acc4ffb18) nad daty z [`_ext_dataset`](#symbol-a01f7c3f867b7f83) s 1 přispěvatelem a 7 osobami bez CGM.

**Požadovaný assert contract:** `selected_subject_count` 8, `contributing_subject_count` 1, brána podpory osob a `external_dataset_passed` nepravda.

**Meze:** Podle komentáře modulu brána dřív počítala načtené osoby. Výpočty skriptu jsou nahrazené atrapami. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-3c65df85ad218370"></a>
#### 17. RS06: osm přispěvatelů projde

**ID:** `SYMBOL-3c65df85ad218370` · **Funkce:** `590–594` · **Původní název:** `test_rs06_osm_prispevatelu_projde`

**Příprava:** Fixture `monkeypatch`; výsledek z [`_evaluate_ext`](#symbol-6540ec1acc4ffb18) nad daty z [`_ext_dataset`](#symbol-a01f7c3f867b7f83) s 8 přispěvateli.

**Požadovaný assert contract:** `contributing_subject_count` 8, verze podpory `evaluated-subjects-v2` a `external_dataset_passed` pravda.

**Meze:** Výpočty skriptu jsou nahrazené atrapami. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-000684f4fad21c40"></a>
#### 18. RS06: merge počítá přispěvatele a starý report odmítne

**ID:** `SYMBOL-000684f4fad21c40` · **Funkce:** `613–629` · **Původní název:** `test_rs06_merge_pocita_prispevatele_a_stary_report_odmitne`

**Příprava:** Bez fixture; výsledky z [`_merge_result`](#symbol-92b802f2f9588b31) a [`_refresh_dataset_gate`](../provoz/m3-metabonet-screening-confirmatory-merge.md#symbol-b9019416c15368c1): 8 vybraných s 1 přispěvatelem, 8 s 8 (voláno dvakrát) a starý report bez počtu přispěvatelů a bez verze.

**Požadovaný assert contract:** S jedním přispěvatelem `external_dataset_passed` nepravda; s osmi pravda i po druhém volání; starý report nepravda a verze podpory `legacy-unverified`.

**Meze:** Podle komentáře nesmí opakované volání verzi „zapomenout“. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-f33139ca1c3abe65"></a>
#### 19. RS14: dvě studie se 24 shodnými dny jsou jedno potvrzení

**ID:** `SYMBOL-f33139ca1c3abe65` · **Funkce:** `723–729` · **Původní název:** `test_rs14_dve_studie_se_24_shodnymi_dny_jsou_jedno_potvrzeni`

**Příprava:** Fixture `monkeypatch` a `tmp_path`; report z [`_m3_compose`](#symbol-2b2a5423074618a7) s 24 sdílenými dny DCLP3 a IOBP2.

**Požadovaný assert contract:** Brána M3 má `raw_passing_external_study_count` 2, `passing_external_study_count` 1, jedinou skupinu nezávislého potvrzení složenou z DCLP3 a IOBP2 a verdikt `NO_GO`.

**Meze:** Načítání dat a otisky dnů jsou atrapy. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-b9e9941c745a0224"></a>
#### 20. RS14: disjunktní studie dají GO

**ID:** `SYMBOL-b9e9941c745a0224` · **Funkce:** `732–736` · **Původní název:** `test_rs14_disjunktni_studie_daji_go`

**Příprava:** Fixture `monkeypatch` a `tmp_path`; report z [`_m3_compose`](#symbol-2b2a5423074618a7) bez sdílených dnů.

**Požadovaný assert contract:** `passing_external_study_count` 2 a verdikt `GO`.

**Meze:** Načítání dat a otisky dnů jsou atrapy. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

<a id="symbol-33ed4819271b8ead"></a>
#### 21. RS06 v M3: merge odmítne studii s jedním přispěvatelem

**ID:** `SYMBOL-33ed4819271b8ead` · **Funkce:** `739–742` · **Původní název:** `test_rs06_m3_merge_odmitne_studii_s_jednim_prispevatelem`

**Příprava:** Fixture `monkeypatch` a `tmp_path`; [`_m3_compose`](#symbol-2b2a5423074618a7) bez sdílených dnů a s IOBP2 s jedním přispěvatelem.

**Požadovaný assert contract:** Volání skončí `AssertionError` se zprávou obsahující `confirmatory subject floor`.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (případ kontroluje výzkumný skript nebo veřejná data, ne kartu aplikace).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-vyzkum-shadow-m3-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_vyzkum_shadow_m3_2026_09_2x.py` · **Umístění:** `1–742` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V6-C, výzkum (shadow, veřejná data, M3), nálezy INT06, INT12, RS04, RS05, RS06 a RS14, spuštění v sandboxu. Importuje `asyncio`, `importlib.util`, `json`, `pathlib`, `uuid`, `zipfile`, `datetime`, `SimpleNamespace`, `pytest`, `sqlalchemy`, modely `GlucoseReading` a `ModelAShadowPrediction`, `services.model_shadow_service` jako `svc`, `RawCgmReading` a z `services.public_data` třídy dat a [`load_azt1d`](../backend/model-a-data.md#symbol-141eb9d7301aa1c4). Konstanty `UTC`, `DEXCOM`, `LIBRE`, `T`, `_MIGRACE`, `_AZT_HLAVICKA` a `STUDIE` nemají vlastní identitu.

<a id="symbol-083450b03ed97fe2"></a>
#### `_reading`

**ID:** `SYMBOL-083450b03ed97fe2` · **Umístění:** `54–60` · **Role:** pomocná definice

Jménem vstupy čas, hodnota, zdroj, sériové číslo a čas příchodu; vrátí `GlucoseReading` uživatele s náhodným `idempotency_key` a zadaným `created_at`. Podle výskytu jména ve zdroji ho používají 3 z 21 případů modulu (č. 1, 2, 3).

<a id="symbol-20c155d9c5650671"></a>
#### `shadow_bez_modelu`

**ID:** `SYMBOL-20c155d9c5650671` · **Umístění:** `64–70` · **Role:** pomocná definice

Fixture (`pytest.fixture`) s parametrem `monkeypatch`. Podle docstringu se model nevolá a řádky vzniknou jako `unavailable`, kotva a doplnění reality ale běží jako v provozu. Nastaví `_model_infer` služby na `None` a před i po případu zavolá [`reset_shadow_runtime_state`](../backend/model-a.md#symbol-3288c9e406cbb6f0). Jménem nebo přes `usefixtures` ji žádají 3 z 21 případů modulu (č. 1, 2, 3).

<a id="symbol-e91e6d3be74cb9dd"></a>
#### `_radek`

**ID:** `SYMBOL-e91e6d3be74cb9dd` · **Umístění:** `73–80` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele, čas rozhodnutí a zdroj. Vrátí jediný řádek `ModelAShadowPrediction` s těmito hodnotami, načtený znovu z DB (`populate_existing`). Podle výskytu jména ve zdroji ho používají 3 z 21 případů modulu (č. 1, 2, 3).

<a id="symbol-e2a0ae0ffd89f04c"></a>
#### `_migrace`

**ID:** `SYMBOL-e2a0ae0ffd89f04c` · **Umístění:** `210–216` · **Role:** pomocná definice

Bez vstupů. Když soubor migrace 0094 chybí, případ selže přes `pytest.fail` (podle zprávy se nesmí přeskočit); jinak modul migrace načte přes `importlib.util` a vrátí ho. Podle výskytu jména ve zdroji ho používají 2 z 21 případů modulu (č. 5, 6).

<a id="symbol-73e790c484b631f1"></a>
#### `_azt_csv`

**ID:** `SYMBOL-73e790c484b631f1` · **Umístění:** `276–279` · **Role:** pomocná definice

Vstup druhá glykémie (mg/dl). Vrátí text CSV ve formátu AZT1D: hlavička a dva řádky z 13. 1. 2024 (glykémie 126 a zadaná hodnota). Podle výskytu jména ve zdroji ho používají 4 z 21 případů modulu (č. 7, 8, 9, 10).

<a id="symbol-fb8344f08379bc7d"></a>
#### `_azt_root`

**ID:** `SYMBOL-fb8344f08379bc7d` · **Umístění:** `282–287` · **Role:** pomocná definice

Vstupy dočasný adresář, jméno a obsah. Založí `jméno/CGM Records/Subject 14/Subject 14.csv` s obsahem a vrátí kořen. Podle výskytu jména ve zdroji ho používají 4 z 21 případů modulu (č. 7, 8, 9, 10).

<a id="symbol-86e3edbe451be3e4"></a>
#### `_zip_s`

**ID:** `SYMBOL-86e3edbe451be3e4` · **Umístění:** `307–311` · **Role:** pomocná definice

Vstupy dočasný adresář a obsah. Vytvoří `azt1d-v1.zip` se souborem `AZT1D 2025/CGM Records/Subject 14/Subject 14.csv` a vrátí jeho cestu. Podle výskytu jména ve zdroji ho používají 2 z 21 případů modulu (č. 8, 9).

<a id="symbol-2690775d31ed2616"></a>
#### `_Vysledek`

**ID:** `SYMBOL-2690775d31ed2616` · **Umístění:** `344–352` · **Role:** pomocná definice

Atrapa výsledku dotazu s metodami `scalars` a `all`. Podle výskytu jména ve zdroji ho žádný z 21 případů modulu nevolá přímo; používá ho helper [`_FakeSession`](#symbol-60e88061db5e87d8).

<a id="symbol-7da9880b5f8c0acc"></a>
#### `_Vysledek.__init__` (metoda)

**ID:** `SYMBOL-7da9880b5f8c0acc` · **Umístění:** `345–346` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-2690775d31ed2616)

Vstup položky; uloží je.

<a id="symbol-4eff69895ab41936"></a>
#### `_Vysledek.scalars` (metoda)

**ID:** `SYMBOL-4eff69895ab41936` · **Umístění:** `348–349` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-2690775d31ed2616)

Vrátí sám sebe.

<a id="symbol-54a961e629800388"></a>
#### `_Vysledek.all` (metoda)

**ID:** `SYMBOL-54a961e629800388` · **Umístění:** `351–352` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-2690775d31ed2616)

Vrátí položky jako seznam.

<a id="symbol-60e88061db5e87d8"></a>
#### `_FakeSession`

**ID:** `SYMBOL-60e88061db5e87d8` · **Umístění:** `355–376` · **Role:** pomocná definice

Atrapa session skriptu: podle docstringu vrací postupně dávky, jídla a katalog (pořadí dotazů ve skriptu) a počítá commity a rollbacky. Podle výskytu jména ve zdroji ho žádný z 21 případů modulu nevolá přímo; používá ho helper [`_rs04_pust`](#symbol-a55f7cceb941192a).

<a id="symbol-d344c7378e1ba4b9"></a>
#### `_FakeSession.__init__` (metoda)

**ID:** `SYMBOL-d344c7378e1ba4b9` · **Umístění:** `358–361` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-60e88061db5e87d8)

Vstupy dávky, jídla a katalog; uloží je jako frontu a vynuluje počítadla.

<a id="symbol-63cc2ce6b118019b"></a>
#### `_FakeSession.execute` (metoda)

**ID:** `SYMBOL-63cc2ce6b118019b` · **Umístění:** `363–364` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-60e88061db5e87d8)

Asynchronní; dotaz ignoruje a vrátí [`_Vysledek`](#symbol-2690775d31ed2616) s první položkou fronty, kterou z fronty odebere.

<a id="symbol-1a47be22b36fe521"></a>
#### `_FakeSession.commit` (metoda)

**ID:** `SYMBOL-1a47be22b36fe521` · **Umístění:** `366–367` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-60e88061db5e87d8)

Asynchronní; zvýší počet commitů.

<a id="symbol-d7c4dcb450c2e1e0"></a>
#### `_FakeSession.rollback` (metoda)

**ID:** `SYMBOL-d7c4dcb450c2e1e0` · **Umístění:** `369–370` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-60e88061db5e87d8)

Asynchronní; zvýší počet rollbacků.

<a id="symbol-0135fb5887057db5"></a>
#### `_FakeSession.__aenter__` (metoda)

**ID:** `SYMBOL-0135fb5887057db5` · **Umístění:** `372–373` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-60e88061db5e87d8)

Asynchronní; vrátí sám sebe.

<a id="symbol-f99c594b75487c5d"></a>
#### `_FakeSession.__aexit__` (metoda)

**ID:** `SYMBOL-f99c594b75487c5d` · **Umístění:** `375–376` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-60e88061db5e87d8)

Asynchronní; vrátí nepravdu.

<a id="symbol-74287e3245392f79"></a>
#### `_rs04_situace`

**ID:** `SYMBOL-74287e3245392f79` · **Umístění:** `379–395` · **Role:** pomocná definice

Jménem vstup `porce_zmenena_po_davce`. Vrátí trojici dávka (1. 9. 2026 12:00 UTC, bez snímku sacharidů), jídlo (porce 200 g a změna hodinu po dávce, nebo 100 g a změna 5 min před dávkou) a katalogová položka (30 g sacharidů na 100 g, založená a změněná 30 dní před dávkou). Podle výskytu jména ve zdroji ho používají 3 z 21 případů modulu (č. 11, 12, 13).

<a id="symbol-a55f7cceb941192a"></a>
#### `_rs04_pust`

**ID:** `SYMBOL-a55f7cceb941192a` · **Umístění:** `398–404` · **Role:** pomocná definice

Vstupy `monkeypatch`, dávka, jídlo a katalog. Nad nimi založí [`_FakeSession`](#symbol-60e88061db5e87d8), ve skriptu `scripts.backfill_meal_carbs_snapshot` nahradí `AsyncSessionLocal` lambdou a přes `asyncio.run` spustí [`_run`](../provoz/backfill-snapshotu-jidla.md#symbol-a8fb8ead34440286) s argumentem `True`; vrátí session. Podle výskytu jména ve zdroji ho používají 3 z 21 případů modulu (č. 11, 12, 13).

<a id="symbol-17be0a55b5412e2c"></a>
#### `_public_dataset`

**ID:** `SYMBOL-17be0a55b5412e2c` · **Umístění:** `435–454` · **Role:** pomocná definice

Vstup počet osob. Vrátí `PublicDataset` `test` s licencí CC0-1.0, syntetickou adresou zdroje (doména se neopisuje) a nulovým SHA; osoba `s{i}` má 80 bodů CGM po 5 min od 1. 1. 2025 posunutých o i dní (hodnota 6,0 + 0,01 k). Podle výskytu jména ve zdroji ho používají 2 z 21 případů modulu (č. 14, 15).

<a id="symbol-a01f7c3f867b7f83"></a>
#### `_ext_dataset`

**ID:** `SYMBOL-a01f7c3f867b7f83` · **Umístění:** `535–552` · **Role:** pomocná definice

Vstupy počet přispěvatelů a počet prázdných osob. Vrátí `PublicDataset` `ext`; přispěvatelé `e{i}` mají 80 bodů CGM po 5 min od 1. 1. 2025 posunutých o i dní (hodnota 6,0 + 0,01 k), prázdné osoby žádné. Podle výskytu jména ve zdroji ho používají 2 z 21 případů modulu (č. 16, 17).

<a id="symbol-6540ec1acc4ffb18"></a>
#### `_evaluate_ext`

**ID:** `SYMBOL-6540ec1acc4ffb18` · **Umístění:** `555–579` · **Role:** pomocná definice

Vstupy `monkeypatch` a data. Ve skriptu `scripts.m3_metabonet_external` nahradí osm funkcí (příznaky, kvantily, přenos pokrytí, párové srovnání, bodovou a zónovou bránu, kontrolu křížení a otisky dnů) lambdami s pevnými výsledky (brány projdou) a zavolá `_evaluate_dataset` se studií `TEST`, bodovým modelem z vnořené třídy [`_evaluate_ext._Model`](#symbol-d60455e108808db6) a minimem 8 potvrzujících osob; vrátí výsledek. Podle výskytu jména ve zdroji ho používají 2 z 21 případů modulu (č. 16, 17).

<a id="symbol-d60455e108808db6"></a>
#### `_evaluate_ext._Model` (vnořená třída)

**ID:** `SYMBOL-d60455e108808db6` · **Umístění:** `570–572` · **Role:** pomocná definice · **Vlastník:** [`_evaluate_ext`](#symbol-6540ec1acc4ffb18)

Vnořená atrapa bodového modelu s metodou `predict`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_evaluate_ext`) na ř. 575.

<a id="symbol-9987de0efae853ea"></a>
#### `_evaluate_ext._Model.predict` (metoda)

**ID:** `SYMBOL-9987de0efae853ea` · **Umístění:** `571–572` · **Role:** pomocná definice · **Vlastník:** [`_evaluate_ext._Model`](#symbol-d60455e108808db6)

Vstup matice; vrátí seznam nul stejné délky.

<a id="symbol-92b802f2f9588b31"></a>
#### `_merge_result`

**ID:** `SYMBOL-92b802f2f9588b31` · **Umístění:** `597–610` · **Role:** pomocná definice

Vstupy počet vybraných osob, počet přispěvatelů (nebo `None`) a verze podpory (výchozí `evaluated-subjects-v2`, nebo `None`). Vrátí výsledek studie s prošlou bodovou a kalibrační bránou a nulovými porušeními; počet přispěvatelů a bránu podpory přidá, jen když nejsou `None`. Podle výskytu jména ve zdroji ho používá 1 z 21 případů modulu (č. 18).

<a id="symbol-2d48fa39e910a995"></a>
#### `_study_result`

**ID:** `SYMBOL-2d48fa39e910a995` · **Umístění:** `644–652` · **Role:** pomocná definice

Vstupy studie, jménem `passed` a počet přispěvatelů (výchozí 8). Vrátí výsledek studie s 8 vybranými osobami, verzí podpory `evaluated-subjects-v2`, bez adaptivní rekalibrace a se zadaným `external_dataset_passed`. Podle výskytu jména ve zdroji ho žádný z 21 případů modulu nevolá přímo; používá ho helper [`_m3_soubory`](#symbol-86c94b89640b9f8f).

<a id="symbol-86c94b89640b9f8f"></a>
#### `_m3_soubory`

**ID:** `SYMBOL-86c94b89640b9f8f` · **Umístění:** `655–689` · **Role:** pomocná definice

Vstupy dočasný adresář, jménem prošlé studie (výchozí DCLP3 a IOBP2) a počty přispěvatelů. Zapíše vývojový report (zmrazená metoda, ochranné příznaky nepravda) a prázdný manifest; pro studie z `STUDIE` zapíše report s výsledkem z [`_study_result`](#symbol-2d48fa39e910a995), neprošlou studií ShanghaiT1DM, SHA vývojového reportu a manifest. Vrátí cesty k vývojovému reportu, manifestu a seznamy reportů a manifestů studií. Podle výskytu jména ve zdroji ho žádný z 21 případů modulu nevolá přímo; používá ho helper [`_m3_compose`](#symbol-2b2a5423074618a7).

<a id="symbol-2b2a5423074618a7"></a>
#### `_m3_compose`

**ID:** `SYMBOL-2b2a5423074618a7` · **Umístění:** `692–720` · **Role:** pomocná definice

Vstupy `monkeypatch`, dočasný adresář, jménem počet sdílených dnů a další argumenty pro [`_m3_soubory`](#symbol-86c94b89640b9f8f). Ve skriptu `scripts.m3_hypo_generalization_merge` nahradí inventář a načítání dat lambdami a otisky dnů vnořenou [`_m3_compose.fake_fp`](#symbol-132df05288aea2ac); ze souborů [`_m3_soubory`](#symbol-86c94b89640b9f8f) sestaví report přes [`compose`](../backend/m3-slouceni-externich-potvrzeni.md#symbol-b525fd9482cf76b2) a vrátí ho. Podle výskytu jména ve zdroji ho používají 3 z 21 případů modulu (č. 19, 20, 21).

<a id="symbol-132df05288aea2ac"></a>
#### `_m3_compose.fake_fp` (vnořená funkce)

**ID:** `SYMBOL-132df05288aea2ac` · **Umístění:** `702–711` · **Role:** pomocná definice · **Vlastník:** [`_m3_compose`](#symbol-2b2a5423074618a7)

Vnořená náhrada otisků dnů: pro studii vrátí 30 vlastních otisků; DCLP3 a IOBP2 navíc dostanou zadaný počet sdílených otisků `sdileny-…`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_m3_compose`) na ř. 713.

<a id="symbol-95e17d241f1ec04b"></a>
#### `test_int06_migrace_upgrade_downgrade_jen_pridava._beh` (vnořená funkce)

**ID:** `SYMBOL-95e17d241f1ec04b` · **Umístění:** `241–245` · **Role:** pomocná definice · **Vlastník:** [případ 9.6 `test_int06_migrace_upgrade_downgrade_jen_pridava`](#symbol-47a70b01c58d0bed)

Vnořená funkce pro `run_sync`: nad synchronním spojením nastaví kontext migrace Alembic a postupně zavolá zadané kroky migrace (`downgrade` nebo `upgrade`). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 252, 254.

<a id="symbol-7644d3fceaaf9c7e"></a>
#### `test_int06_migrace_upgrade_downgrade_jen_pridava._sloupce` (vnořená funkce)

**ID:** `SYMBOL-7644d3fceaaf9c7e` · **Umístění:** `247–249` · **Role:** pomocná definice · **Vlastník:** [případ 9.6 `test_int06_migrace_upgrade_downgrade_jen_pridava`](#symbol-47a70b01c58d0bed)

Vnořená funkce pro `run_sync`: vrátí množinu jmen sloupců tabulky `model_a_shadow_predictions`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 253, 255.

<a id="symbol-53b8160d85edb5c4"></a>
#### `test_rs05_zapecetene_osoby_nedorazi_do_osobniho_vyhodnoceni.fake_eval` (vnořená funkce)

**ID:** `SYMBOL-53b8160d85edb5c4` · **Umístění:** `474–476` · **Role:** pomocná definice · **Vlastník:** [případ 9.14 `test_rs05_zapecetene_osoby_nedorazi_do_osobniho_vyhodnoceni`](#symbol-e47065b7c360852d)

Vnořená náhrada vyhodnocení populačních modelů: osoby ze vzorků přidá do množiny viděných a vrátí prázdný seznam a slovník. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 14) na ř. 491.

<a id="symbol-cab92a8cdc1a0a51"></a>
#### `test_rs05_zapecetene_osoby_nedorazi_do_osobniho_vyhodnoceni.fake_summary` (vnořená funkce)

**ID:** `SYMBOL-cab92a8cdc1a0a51` · **Umístění:** `478–482` · **Role:** pomocná definice · **Vlastník:** [případ 9.14 `test_rs05_zapecetene_osoby_nedorazi_do_osobniho_vyhodnoceni`](#symbol-e47065b7c360852d)

Vnořená náhrada souhrnu modelů: vrátí pevný slovník s prázdnými metrikami `lightgbm_cgm`, prázdnou primární bránou a ablací IOB. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 14) na ř. 492.

<a id="symbol-b39f4d330c3b96de"></a>
#### `test_rs05_zapecetene_osoby_nedorazi_do_osobniho_vyhodnoceni.spy_manifests` (vnořená funkce)

**ID:** `SYMBOL-b39f4d330c3b96de` · **Umístění:** `487–489` · **Role:** pomocná definice · **Vlastník:** [případ 9.14 `test_rs05_zapecetene_osoby_nedorazi_do_osobniho_vyhodnoceni`](#symbol-e47065b7c360852d)

Vnořený špion tvorby osobních manifestů: osoby ze vzorků přidá do množiny a zavolá původní funkci skriptu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 14) na ř. 493.

## Modul 10: `test_wearable_daily_rollup_db_2026_08.py`

**Zdroj:** `backend/tests/test_wearable_daily_rollup_db_2026_08.py`

Serverový modul (srpen 2026) testuje podle docstringu denní rollup nových metrik a prioritu zdrojů nad skutečným PostgreSQL, protože agregace v SQL (`FILTER`, `FULL OUTER JOIN`, časové pásmo Praha) nejde ověřit staticky; statické pojistky jsou podle docstringu v modulu `test_garmin_daily_metrics_0078_2026_08.py` (nečten zde). Hlídá pět bodů: vlastní agregaci každé metriky (čítač maximem, respirace průměrem a minimem, SpO2 průměrem, minimem a počtem), neztracený den jen s respirací nebo SpO2, nezmizelou historii (spánek a starý `resting_heart_rate`), žádné dvojí započtení kroků z Garminu a telefonu a nové metriky u konzumenta. Rollup volá [`GarminService.aggregate_realtime_to_daily`](../backend/garmin-denni-souhrny.md#symbol-96847e258b5850e0) a priorita zdrojů [`resolve_daily`](../backend/priorita-wearables.md#symbol-07e6ef1654418e52). Konstanta `_DAY` je den před týdnem od skutečného teď (UTC); podle komentáře (21. 9. 2026) byl dřív natvrdo 20. 8. 2026 a od 19. 9. vypadl z 30denního okna. Modul nastavuje `pytestmark = pytest.mark.db`. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f), [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Osm asynchronních případů nemá značku `asyncio` a spoléhá na `asyncio_mode = auto` z `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-bcee92a7bc6fc521"></a>
#### 1. Každá metrika dostane svou agregaci

**ID:** `SYMBOL-bcee92a7bc6fc521` · **Funkce:** `59–91` · **Původní název:** `test_each_metric_gets_its_own_aggregation`

**Příprava:** Fixture `db` a `test_user`; vzorky CIQ z [`_sample`](#symbol-7c989b9aeaedf92e) pro `_DAY`: kalorie 500, 1400 a 2300 a patra 2, 7 a 11 (v 8, 14 a 21 h UTC), respirace 12,0, 18,0 a 15,0 a SpO2 96,0, 92,0 a 94,0; potom [`GarminService.aggregate_realtime_to_daily`](../backend/garmin-denni-souhrny.md#symbol-96847e258b5850e0) z [`_svc`](#symbol-83d930010a1f844e) za 30 dní a denní řádek `GarminDailyData` pro `_DAY` načtený z tabulky.

**Požadovaný assert contract:** Kalorie 2300 a patra 11 (maximum); `avg_respiration_rate` 15,0 (±0,05) a `min_respiration_rate` 12,0; `avg_spo2` 94,0 (±0,05), `min_spo2` 92,0 a `spo2_measurements` 3.

**Meze:** Podle komentáře by průměr kalorií dal asi 1400 místo 2300. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje denní agregaci a sloupce v databázi nebo odpovědi, ne výpočetní kartu).

<a id="symbol-43daca73584cb24c"></a>
#### 2. Den jen s metrikami CIQ se neztratí

**ID:** `SYMBOL-43daca73584cb24c` · **Funkce:** `94–111` · **Původní název:** `test_day_with_only_ciq_exclusive_metrics_is_not_lost`

**Příprava:** Fixture `db` a `test_user`; jen respirace 13,0 a SpO2 95,0 ve 4 h z [`_sample`](#symbol-7c989b9aeaedf92e); rollup z [`_svc`](#symbol-83d930010a1f844e) za 30 dní.

**Požadovaný assert contract:** Řádek pro `_DAY` existuje, `min_respiration_rate` je 13,0 a `steps` je `None`.

**Meze:** Že by den při `LEFT JOIN` vypadl, uvádí docstring; SQL se zde nečetlo. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje denní agregaci a sloupce v databázi nebo odpovědi, ne výpočetní kartu).

<a id="symbol-f3bd1f3ee18a94b4"></a>
#### 3. Přepočet nesmaže historii

**ID:** `SYMBOL-f3bd1f3ee18a94b4` · **Funkce:** `114–141` · **Původní název:** `test_reaggregation_never_erases_history`

**Příprava:** Fixture `db` a `test_user`; existující řádek pro `_DAY` se spánkem 25 200 s, skóre 81, hlubokým spánkem 5400 s, `resting_heart_rate` 48, 9000 kroky a zdrojem `flutter_direct`; vzorek kalorií 2100 z [`_sample`](#symbol-7c989b9aeaedf92e); rollup z [`_svc`](#symbol-83d930010a1f844e) za 30 dní.

**Požadovaný assert contract:** Řádek má dál spánek 25 200 s, skóre 81, hluboký spánek 5400 s, klidový tep 48 a 9000 kroků a nově kalorie 2100.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje denní agregaci a sloupce v databázi nebo odpovědi, ne výpočetní kartu).

<a id="symbol-4091455bafb32172"></a>
#### 4. Přírůstkový běh přepočítá dávku jen z CIQ

**ID:** `SYMBOL-4091455bafb32172` · **Funkce:** `144–166` · **Původní název:** `test_incremental_run_reaggregates_a_ciq_only_batch`

**Příprava:** Fixture `db` a `test_user`; `GarminRealtimeReading` se 4000 kroky v 9 h z [`_ts`](#symbol-362854b4525364fb) a první rollup z [`_svc`](#symbol-83d930010a1f844e) bez `days`; potom respirace 16,0 ve 12 h z [`_sample`](#symbol-7c989b9aeaedf92e) a druhý rollup.

**Požadovaný assert contract:** Druhý běh má `days_written` aspoň 1; řádek pro `_DAY` má `avg_respiration_rate` 16,0 (±0,05) a 4000 kroků.

**Meze:** Že se watermark posune, uvádí docstring; test ho nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje denní agregaci a sloupce v databázi nebo odpovědi, ne výpočetní kartu).

<a id="symbol-1c2c70a8c9e4fe17"></a>
#### 5. Kroky ze dvou zdrojů se nesčítají

**ID:** `SYMBOL-1c2c70a8c9e4fe17` · **Funkce:** `172–183` · **Původní název:** `test_steps_from_two_sources_are_never_summed`

**Příprava:** Fixture `db` a `test_user`; pro `_DAY` `GarminDailyData` s 8000 kroky (`ciq_aggregate`) a `HealthConnectDaily` se 7600 kroky; [`resolve_daily`](../backend/priorita-wearables.md#symbol-07e6ef1654418e52) pro kroky a jeden den.

**Požadovaný assert contract:** Hodnota dne je 8000 ze zdroje `garmin` a není 15 600.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-878ed33996310aa3"></a>
#### 6. Health Connect doplní jen dny bez Garminu

**ID:** `SYMBOL-878ed33996310aa3` · **Funkce:** `186–200` · **Původní název:** `test_health_connect_fills_only_days_garmin_lacks`

**Příprava:** Fixture `db` a `test_user`; `_DAY` s Garminem 8000 a Health Connect 7600, následující den jen Health Connect 5100; [`resolve_daily`](../backend/priorita-wearables.md#symbol-07e6ef1654418e52) pro oba dny.

**Požadovaný assert contract:** `_DAY` má zdroj `garmin`, následující den `health_connect` a [`source_breakdown`](../backend/priorita-wearables.md#symbol-7a67322eddd6cf7d) vrátí po jednom dni pro každý zdroj.

**Meze:** Hodnoty kroků test nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-0e6f7172ade1b7b6"></a>
#### 7. Endpoint dashboardu vrací nové metriky se zdrojem

**ID:** `SYMBOL-0e6f7172ade1b7b6` · **Funkce:** `206–238` · **Původní název:** `test_dashboard_endpoint_returns_new_metrics_with_source`

**Příprava:** Fixture `db`, `client`, `test_user` a `auth_headers`; řádek `GarminDailyData` pro dnešek z [`wp_today`](#symbol-4eb77c504c19c703) (7000 kroků, 2400 kcal, 9 pater, respirace 14,2 a 11,8, SpO2 95,4 a 91,0, 42 měření SpO2); `GET /api/v1/wearables/daily?days=3`.

**Požadovaný assert contract:** Stav 200. Poslední den má kalorie 2400, patra 9, průměrnou respiraci 14,2 a 42 měření SpO2; zdroj kalorií je `garmin` a `sources.calories` je `{"garmin": 1}`. Popis agregace kalorií obsahuje `MAX` (bez ohledu na velikost písmen) nebo `maximum`. `hrv` je v `not_configured` a není v `missing`.

**Meze:** Podle komentáře (2026-09-09, rozbor B-06) měří HRV jen Oura a uživatel ji nemá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje denní agregaci a sloupce v databázi nebo odpovědi, ne výpočetní kartu).

<a id="symbol-c29898d0ea6f8907"></a>
#### 8. Endpoint denních dat Garmin vystaví nové sloupce

**ID:** `SYMBOL-c29898d0ea6f8907` · **Funkce:** `241–257` · **Původní název:** `test_garmin_daily_data_endpoint_exposes_new_columns`

**Příprava:** Fixture `db`, `client`, `test_user` a `auth_headers`; řádek pro dnešek z [`wp_today`](#symbol-4eb77c504c19c703) (1900 kcal, 17 měření SpO2, minimum 93,0); `GET /api/v1/garmin/daily-data`.

**Požadovaný assert contract:** Stav 200, kalorie 1900, `spo2_measurements` 17, `min_spo2` 93,0 a `active_minutes` i `distance_meters` jsou `None`.

**Meze:** Podle komentáře je widget neposílá a dopočet se nedělá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje denní agregaci a sloupce v databázi nebo odpovědi, ne výpočetní kartu).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-wearable-daily-rollup-db-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_wearable_daily_rollup_db_2026_08.py` · **Umístění:** `1–262` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: denní rollup nových metrik a priorita zdrojů nad reálným PostgreSQL, pět hlídaných bodů. Importuje `datetime`, `pytest`, `Fernet`, modely `GarminCiqSample`, `GarminDailyData`, `GarminRealtimeReading` a `HealthConnectDaily`, `services.wearable_source_priority` jako `wp` a `GarminService`. `pytestmark` je `pytest.mark.db`; konstanta `_DAY` nemá vlastní identitu.

<a id="symbol-362854b4525364fb"></a>
#### `_ts`

**ID:** `SYMBOL-362854b4525364fb` · **Umístění:** `45–46` · **Role:** pomocná definice

Vstupy den a hodina; vrátí čas v UTC na celou hodinu. Podle výskytu jména ve zdroji ho používá 1 z 8 případů modulu (č. 4); dále helper [`_sample`](#symbol-7c989b9aeaedf92e).

<a id="symbol-83d930010a1f844e"></a>
#### `_svc`

**ID:** `SYMBOL-83d930010a1f844e` · **Umístění:** `49–50` · **Role:** pomocná definice

Vstup session; vrátí `GarminService` s náhodným klíčem Fernet. Podle výskytu jména ve zdroji ho používají 4 z 8 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-7c989b9aeaedf92e"></a>
#### `_sample`

**ID:** `SYMBOL-7c989b9aeaedf92e` · **Umístění:** `53–56` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele, metrika, den, hodina a hodnota. Přidá `GarminCiqSample` zařízení `devA` s časem z [`_ts`](#symbol-362854b4525364fb); `flush` neprovádí. Podle výskytu jména ve zdroji ho používají 4 z 8 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-4eb77c504c19c703"></a>
#### `wp_today`

**ID:** `SYMBOL-4eb77c504c19c703` · **Umístění:** `260–262` · **Role:** pomocná definice

Bez vstupů; vrátí `today_prague()` z `utils.time_utils` (dnešní datum v Praze). Definice stojí na konci modulu. Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 7, 8).

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce, třídy a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka (nejbližší případ, helper nebo metodu) s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-4c113c6a3d058d3c"></a>`SYMBOL-4c113c6a3d058d3c` · 91 | `denik.lambda#1`, náhrada `erasure_ledger.cesta_deniku` přes `monkeypatch.setattr` | [helper modulu 1 `denik`](#symbol-4880a6f68eea3b84) | Bez vstupu vrátí cestu k dočasnému souboru deníku v `tmp_path`. |
| <a id="symbol-9339ee2e1347429c"></a>`SYMBOL-9339ee2e1347429c` · 90 | `test_cleanup_all_docisti_kos_a_nedokonceny_vymaz.lambda#1`, náhrada `cleanup_tasks.AsyncSessionLocal` přes `monkeypatch.setattr` | [případ 3.1 `test_cleanup_all_docisti_kos_a_nedokonceny_vymaz`](#symbol-b103378aa37b5e4d) | Bez vstupu vrátí nový `_SessionShim` nad testovací session, takže úklid pracuje v transakci testu. |
| <a id="symbol-82e496f00d08bf75"></a>`SYMBOL-82e496f00d08bf75` · 142 | `test_uklid_zbytku_selhani_neshodi_ostatni_uklid.lambda#1`, náhrada `cleanup_tasks.AsyncSessionLocal` přes `monkeypatch.setattr` | [případ 3.2 `test_uklid_zbytku_selhani_neshodi_ostatni_uklid`](#symbol-2233ebc95d9e8996) | Bez vstupu vrátí novou atrapu `_Rozbita`, jejíž vstup selže. |
| <a id="symbol-042ec64e1951575e"></a>`SYMBOL-042ec64e1951575e` · 289 | `test_hledani_ukaze_oba_vyrobky_stejneho_jmena.lambda#1`, náhrada `_can_search_off` přes `monkeypatch.setattr` | [případ 3.7 `test_hledani_ukaze_oba_vyrobky_stejneho_jmena`](#symbol-8a453f10f5db4f69) | Bez vstupu vrátí pravdu, takže služba smí hledat v Open Food Facts. |
| <a id="symbol-b628ac569c385c22"></a>`SYMBOL-b628ac569c385c22` · 308 | `test_hledani_bez_barcode_dal_dedup_podle_jmena.lambda#1`, náhrada `_can_search_off` přes `monkeypatch.setattr` | [případ 3.8 `test_hledani_bez_barcode_dal_dedup_podle_jmena`](#symbol-d477700f14805967) | Bez vstupu vrátí pravdu, takže služba smí hledat v Open Food Facts. |
| <a id="symbol-d479bbc96d8ec8af"></a>`SYMBOL-d479bbc96d8ec8af` · 57 | `test_m2_main_se_s_labelem_v2_nespusti.lambda#1`, náhrada `_refuse_existing_outputs` přes `monkeypatch.setattr` | [případ 4.2 `test_m2_main_se_s_labelem_v2_nespusti`](#symbol-f3fa65a0b2b47563) | Přijme argumenty skriptu a vrátí `None`, takže kontrola existujících výstupů nic neodmítne. |
| <a id="symbol-eb336b971e013359"></a>`SYMBOL-eb336b971e013359` · 80 | `test_nocni_clver_se_s_labelem_v2_nespusti.lambda#1`, náhrada `_verify_frozen_inputs` přes `monkeypatch.setattr` | [případ 4.4 `test_nocni_clver_se_s_labelem_v2_nespusti`](#symbol-ebf004b42c7b7b81) | Přijme argumenty skriptu a vrátí `None` (ověření zmrazených vstupů se přeskočí). |
| <a id="symbol-2238758bb5e11644"></a>`SYMBOL-2238758bb5e11644` · 81 | `test_nocni_clver_se_s_labelem_v2_nespusti.lambda#2`, náhrada `_verify_headers` přes `monkeypatch.setattr` | [případ 4.4 `test_nocni_clver_se_s_labelem_v2_nespusti`](#symbol-ebf004b42c7b7b81) | Přijme argumenty skriptu a vrátí `None` (ověření hlaviček se přeskočí). |
| <a id="symbol-4633019f96fbee83"></a>`SYMBOL-4633019f96fbee83` · 91 | `test_nocni_iobp2_se_s_labelem_v2_nespusti.lambda#1`, náhrada `_verify_frozen_inputs` přes `monkeypatch.setattr` | [případ 4.5 `test_nocni_iobp2_se_s_labelem_v2_nespusti`](#symbol-de587a2adb53d67f) | Přijme argumenty skriptu a vrátí `None` (ověření zmrazených vstupů se přeskočí). |
| <a id="symbol-766accf301ca81cb"></a>`SYMBOL-766accf301ca81cb` · 101 | `test_nocni_potvrzeni_novych_kohort_se_s_labelem_v2_nespusti.lambda#1`, náhrada `_verify_frozen_inputs` přes `monkeypatch.setattr` | [případ 4.6 `test_nocni_potvrzeni_novych_kohort_se_s_labelem_v2_nespusti`](#symbol-286b4ae959ce4ba1) | Přijme specifikaci a rodiče a vrátí `None` (ověření zmrazených vstupů se přeskočí). |
| <a id="symbol-1a7590d1611628a4"></a>`SYMBOL-1a7590d1611628a4` · 111 | `test_nocni_nove_kohorty_se_s_labelem_v2_nespusti.lambda#1`, náhrada `_file_sha` přes `monkeypatch.setattr` | [případ 4.7 `test_nocni_nove_kohorty_se_s_labelem_v2_nespusti`](#symbol-fc93c6e3da151dc0) | Pro jakoukoli cestu vrátí `sha256:x`, stejně jako nahrazené konstanty SHA, takže kontrola otisků projde. |
| <a id="symbol-c394d9b20b050da3"></a>`SYMBOL-c394d9b20b050da3` · 67 | `test_ucel_bez_vlastni_verze_dedi_globalni.lambda#1`, náhrada `katalog.nacti_katalog` přes `monkeypatch.setattr` | [případ 5.2 `test_ucel_bez_vlastni_verze_dedi_globalni`](#symbol-24a161cb17a6a0c9) | Bez vstupu vrátí falešný katalog s globální verzí 7. |
| <a id="symbol-3ce58f64b10f255b"></a>`SYMBOL-3ce58f64b10f255b` · 82 | `test_vlastni_verze_prebije_globalni.lambda#1`, náhrada `katalog.nacti_katalog` přes `monkeypatch.setattr` | [případ 5.3 `test_vlastni_verze_prebije_globalni`](#symbol-d1c7df44948eec86) | Bez vstupu vrátí falešný katalog s globální verzí 4 a vlastní verzí 9 u `care_analytics`. |
| <a id="symbol-4c5fde1c29dff9d5"></a>`SYMBOL-4c5fde1c29dff9d5` · 105 | `test_nesmyslna_verze_je_nevime_a_nezaokrouhli_se_na_jednicku.lambda#1`, náhrada `katalog.nacti_katalog` přes `monkeypatch.setattr` | [případ 5.4 `test_nesmyslna_verze_je_nevime_a_nezaokrouhli_se_na_jednicku`](#symbol-1f7e68d3e2e8b67a) | Bez vstupu vrátí falešný katalog bez globální verze s verzí účelu rovnou parametru. |
| <a id="symbol-c730645a88ef45b8"></a>`SYMBOL-c730645a88ef45b8` · 111 | `test_necitelny_katalog_je_nevime_a_ne_jednicka.lambda#1`, náhrada `katalog.nacti_katalog` přes `monkeypatch.setattr` | [případ 5.5 `test_necitelny_katalog_je_nevime_a_ne_jednicka`](#symbol-9d5f955ae8567ba7) | Bez vstupu vrátí `None` jako nečitelný katalog. |
| <a id="symbol-a8ddabfd6412b02b"></a>`SYMBOL-a8ddabfd6412b02b` · 217 | `test_az_pribude_jazyk_prestane_byt_fallbackem.lambda#1`, přímé přiřazení `routers.consents.nacti_katalog` | [případ 5.11 `test_az_pribude_jazyk_prestane_byt_fallbackem`](#symbol-23b7f369117f20bc) | Bez vstupu vrátí falešný katalog s češtinou i angličtinou. |
| <a id="symbol-1f897e9d97a88f07"></a>`SYMBOL-1f897e9d97a88f07` · 218 | `test_az_pribude_jazyk_prestane_byt_fallbackem.lambda#2`, přímé přiřazení `katalog.nacti_katalog` | [případ 5.11 `test_az_pribude_jazyk_prestane_byt_fallbackem`](#symbol-23b7f369117f20bc) | Bez vstupu vrátí týž falešný katalog i z modulu katalogu. |
| <a id="symbol-3a503467a5da5a7f"></a>`SYMBOL-3a503467a5da5a7f` · 86 | `_garmin.lambda#1`, náhrada `_decrypt_token` přes `monkeypatch.setattr` | [helper modulu 7 `_garmin`](#symbol-c9a910aca5a091a0) | Pro šifrovaný token vrátí prázdný slovník. |
| <a id="symbol-1335e363cb586d8f"></a>`SYMBOL-1335e363cb586d8f` · 87 | `_garmin.lambda#2`, náhrada `_create_api_client` přes `monkeypatch.setattr` | [helper modulu 7 `_garmin`](#symbol-c9a910aca5a091a0) | Pro libovolné argumenty vrátí nový prázdný `object()` jako klienta API. |
| <a id="symbol-27312bcaac1c9838"></a>`SYMBOL-27312bcaac1c9838` · 88 | `_garmin.lambda#3`, náhrada `_restore_session` přes `monkeypatch.setattr` | [helper modulu 7 `_garmin`](#symbol-c9a910aca5a091a0) | Pro klienta a token vrátí `None` (obnova relace nic nedělá). |
| <a id="symbol-f8299641f91c957c"></a>`SYMBOL-f8299641f91c957c` · 109 | `test_vint03_limit_plati_i_pro_neuspesne_dny.lambda#1`, funkce stahování dne předaná `_garmin` | [případ 7.1 `test_vint03_limit_plati_i_pro_neuspesne_dny`](#symbol-7c64d8da4870da55) | Pro den vrátí souhrn se všemi neúspěšnými metrikami (`FETCH_SUMMARY_CALLS`) a bez kroků. |
| <a id="symbol-4dddf1cf544a1c8b"></a>`SYMBOL-4dddf1cf544a1c8b` · 133 | `test_vint03_straz_uspesne_dny_beze_zmeny.lambda#1`, funkce stahování dne předaná `_garmin` | [případ 7.3 `test_vint03_straz_uspesne_dny_beze_zmeny`](#symbol-32b5844513640a9e) | Pro den vrátí výchozí úspěšný souhrn s 5000 kroky. |
| <a id="symbol-871951bc5b6f40c2"></a>`SYMBOL-871951bc5b6f40c2` · 150 | `test_vint03_straz_preskocene_dny_se_do_stropu_nepocitaji.lambda#1`, funkce stahování dne předaná `_garmin` | [případ 7.4 `test_vint03_straz_preskocene_dny_se_do_stropu_nepocitaji`](#symbol-44944f457d8ecaef) | Pro den vrátí výchozí úspěšný souhrn s 5000 kroky. |
| <a id="symbol-77d86c148c2eb4cc"></a>`SYMBOL-77d86c148c2eb4cc` · 289 | `_oura_sync.lambda#1`, náhrada `httpx.AsyncClient` služby Oura přes `monkeypatch.setattr` | [helper modulu 7 `_oura_sync`](#symbol-a01fe058cb9a899e) | Pro libovolné jmenné argumenty vrátí připravenou atrapu `_FakeOura`. |
| <a id="symbol-30cdbcdb44ce2557"></a>`SYMBOL-30cdbcdb44ce2557` · 529 | `_RiskDb.execute.lambda#1`, klíč řazení `sorted` v metodě `execute` | [helper modulu 7 `_RiskDb.execute`](#symbol-d3866dc7e454b269) | Pro řádek vrátí jeho čas; řádky se řadí od nejnovějšího. |
| <a id="symbol-35dc5f3681c01fbf"></a>`SYMBOL-35dc5f3681c01fbf` · 540 | `_legacy_cgm_part.lambda#1`, klíč řazení `sorted` ve snímku staré logiky | [helper modulu 7 `_legacy_cgm_part`](#symbol-ea9587d38be86fea) | Pro řádek vrátí jeho čas; řádky se řadí od nejnovějšího. |
| <a id="symbol-a096b412b2bbf0a6"></a>`SYMBOL-a096b412b2bbf0a6` · 95 | `test_int06_pozdni_libre_neprepne_dexcom_label_5_na_20.lambda#1`, náhrada `svc._utcnow` přes `monkeypatch.setattr` | [případ 9.1 `test_int06_pozdni_libre_neprepne_dexcom_label_5_na_20`](#symbol-383a77e30fc112e9) | Vrátí 10:04 (`T` plus 4 min) pro první shadow cyklus. |
| <a id="symbol-222f51ae20af5312"></a>`SYMBOL-222f51ae20af5312` · 110 | `test_int06_pozdni_libre_neprepne_dexcom_label_5_na_20.lambda#2`, náhrada `svc._utcnow` přes `monkeypatch.setattr` | [případ 9.1 `test_int06_pozdni_libre_neprepne_dexcom_label_5_na_20`](#symbol-383a77e30fc112e9) | Vrátí 10:45 (`T` plus 45 min) pro doplnění reality. |
| <a id="symbol-fc7ba29795952b80"></a>`SYMBOL-fc7ba29795952b80` · 130 | `test_int06_kotva_se_uklada_pri_predikci.lambda#1`, náhrada `svc._utcnow` přes `monkeypatch.setattr` | [případ 9.2 `test_int06_kotva_se_uklada_pri_predikci`](#symbol-1c8f9cbfe56809fc) | Vrátí 10:04 (`T` plus 4 min). |
| <a id="symbol-a19cbe37091a79e3"></a>`SYMBOL-a19cbe37091a79e3` · 161 | `test_int06_stary_radek_bez_kotvy_se_uzavre_bez_vymyslene_reality.lambda#1`, náhrada `svc._utcnow` přes `monkeypatch.setattr` | [případ 9.3 `test_int06_stary_radek_bez_kotvy_se_uzavre_bez_vymyslene_reality`](#symbol-d28d276c23e70744) | Vrátí 10:45 (`T` plus 45 min). |
| <a id="symbol-d250ef27c225fe79"></a>`SYMBOL-d250ef27c225fe79` · 402 | `_rs04_pust.lambda#1`, náhrada `AsyncSessionLocal` skriptu přes `monkeypatch.setattr` | [helper modulu 9 `_rs04_pust`](#symbol-a55f7cceb941192a) | Bez vstupu vrátí připravenou atrapu `_FakeSession`. |
| <a id="symbol-dba80af09daf77e1"></a>`SYMBOL-dba80af09daf77e1` · 558 | `_evaluate_ext.lambda#1`, náhrada `cgm_feature_vector` | [helper modulu 9 `_evaluate_ext`](#symbol-6540ec1acc4ffb18) | Pro vzorek vrátí vektor příznaků `[0.0]`. |
| <a id="symbol-1e0aec5e265f8db1"></a>`SYMBOL-1e0aec5e265f8db1` · 559 | `_evaluate_ext.lambda#2`, náhrada `predict_quantiles` | [helper modulu 9 `_evaluate_ext`](#symbol-6540ec1acc4ffb18) | Pro modely a výběr vrátí výběr jako n-tici. |
| <a id="symbol-f6820d5607b6277f"></a>`SYMBOL-f6820d5607b6277f` · 561 | `_evaluate_ext.lambda#3`, náhrada `_transferred_coverage` | [helper modulu 9 `_evaluate_ext`](#symbol-6540ec1acc4ffb18) | Pro kvantily a profil rekalibrace vrátí prázdný slovník a 0. |
| <a id="symbol-005259cc6d0fc62d"></a>`SYMBOL-005259cc6d0fc62d` · 562 | `_evaluate_ext.lambda#4`, náhrada `_paired_point_comparison` | [helper modulu 9 `_evaluate_ext`](#symbol-6540ec1acc4ffb18) | Pro libovolné argumenty vrátí prázdný slovník. |
| <a id="symbol-6f8e5dcebd27d3c0"></a>`SYMBOL-6f8e5dcebd27d3c0` · 563 | `_evaluate_ext.lambda#5`, náhrada `_point_gate` | [helper modulu 9 `_evaluate_ext`](#symbol-6540ec1acc4ffb18) | Pro vstup vrátí bránu s `passed` pravda. |
| <a id="symbol-a164939a9d809f7c"></a>`SYMBOL-a164939a9d809f7c` · 564–566 | `_evaluate_ext.lambda#6`, náhrada `_zone_gate` | [helper modulu 9 `_evaluate_ext`](#symbol-6540ec1acc4ffb18) | Pro pokrytí vrátí zónovou bránu s prošlou primární 80% a rozumnými 50% a 90% kontrolami. |
| <a id="symbol-44c8ef7619df2ed8"></a>`SYMBOL-44c8ef7619df2ed8` · 567 | `_evaluate_ext.lambda#7`, náhrada `non_crossing_violations` | [helper modulu 9 `_evaluate_ext`](#symbol-6540ec1acc4ffb18) | Pro kvantily vrátí 0 porušení. |
| <a id="symbol-4f44e6f6072f719b"></a>`SYMBOL-4f44e6f6072f719b` · 568 | `_evaluate_ext.lambda#8`, náhrada `subject_day_fingerprints` | [helper modulu 9 `_evaluate_ext`](#symbol-6540ec1acc4ffb18) | Pro data a minimum bodů vrátí prázdnou n-tici otisků. |
| <a id="symbol-5d6ad295270cd211"></a>`SYMBOL-5d6ad295270cd211` · 695 | `_m3_compose.lambda#1`, náhrada `inventory_metabonet` | [helper modulu 9 `_m3_compose`](#symbol-2b2a5423074618a7) | Pro cestu vrátí inventář se SHA souboru `src`. |
| <a id="symbol-53608bea5cc8dcd2"></a>`SYMBOL-53608bea5cc8dcd2` · 697–698 | `_m3_compose.lambda#2`, náhrada `load_metabonet_study` | [helper modulu 9 `_m3_compose`](#symbol-2b2a5423074618a7) | Pro cestu a jménem studii, osoby a SHA vrátí `SimpleNamespace` se jménem studie. |
| <a id="symbol-b22a01cd31c9b078"></a>`SYMBOL-b22a01cd31c9b078` · 700 | `_m3_compose.lambda#3`, náhrada `load_shanghai_t1dm` | [helper modulu 9 `_m3_compose`](#symbol-2b2a5423074618a7) | Pro cestu vrátí `SimpleNamespace` se studií `shanghai`. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „všechny“ nebo „dnes spadne“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Kde případ volá produkční kód jen přes atrapy (nahrazené funkce skriptů, falešné session), dokládá jen chování za těmito atrapami. Odkazy na helpery na této stránce build ověřuje strojově: případ nebo helper odkazuje jen na definici, kterou ve svém těle opravdu volá.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 324 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi ani síť. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01. Produkční služby, routery, skripty, migrace, katalog `consent_texts.json`, mobilní `consents_page.dart`, podklad pro právníka ani záznamy auditních vln se zde nečetly; odkazy vedou na jejich přijaté reference, kde existují. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
