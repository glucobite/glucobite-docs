# Testy dohledu: souhlasy bez znění, potvrzenky záloh, T1-D, konfigurace U14, matice U14 a U15, potraviny, karta NAS, selhaný úklid a verze

**Vlastník oblasti:** vývoj / testy dohledového centra: souhlasy bez znění a obnovení souhlasu, pravdivé texty potvrzenek záloh, certifikátu a úklidu, T1-D, konfigurace U14 (F8, F9), matice verzí U14 a U15, potraviny U7, karta kopie na NAS, deník selhání úklidu a verze a kompatibilita.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_v5z3_uklid_selhal_2026_09_26.py` a `test_versions_2026_09_02.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Karty kontrol, které commit `700456a50` přesunul do soukromé části testu mimo veřejný kód, zůstávají kvůli stabilním odkazům bez podrobností.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `admin-dashboard/tests/test_souhlas_bez_textu_je_videt_2026_09_18.py` | `18361be2da7384a6cbd5ddb8430ce9c0bb90968252ae27467ca317daca0a7fee` | 222 |
| `admin-dashboard/tests/test_sourozenci_potvrzenek_2026_09_10.py` | `94d8740f41c02998ba889c907797caab17598a12ad72c200ac0f83b1cd698439` | 719 |
| `admin-dashboard/tests/test_t1d_dohled_2026_09_29.py` | `1114296e1078e04a23491e49a5d8b435aefa0814b813e5ecd06ddf2d1c4a2026` | 99 |
| `admin-dashboard/tests/test_u14_dohled_konfigurace_2026_10_18.py` | `48883ff8af838b473805224fe09ad46fcf0c6a217ca8a7426a4f9bb830bc4f3c` | 218 |
| `admin-dashboard/tests/test_u14_matice_2026_10_18.py` | `e5dc442651f62546cc0c5c02cd0a9edc6b2472431ea08d4de00bc37b08085ef0` | 108 |
| `admin-dashboard/tests/test_u15_matice_2026_10_19.py` | `15cd985e043e89879549e9e54a91ddc4a2d210a44b413a3eb1444628ab48dbd1` | 64 |
| `admin-dashboard/tests/test_u7_potraviny_2026_10_15.py` | `b809e75e57f2a9ab3680f33b0d9d5594368d72fa41316a79776823f76d286496` | 128 |
| `admin-dashboard/tests/test_v5z2_nas_bez_velikosti_2026_09_26.py` | `b14a8a511cdd3c89d516bba70be1f7254a5c313474b171499027351a2e5c2873` | 39 |
| `admin-dashboard/tests/test_v5z3_uklid_selhal_2026_09_26.py` | `dc1d7491a69134aa8943ac04265a42afdee11863b250a2aa8a8405cb5ab8645d` | 149 |
| `admin-dashboard/tests/test_versions_2026_09_02.py` | `df793f5de9fab9ee87613c260081953a184db79736b57d5249f8c5d43547dc50` | 440 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Dohled](../../dohled/README.md) · [Upozornění dohledu](../../dohled/upozorneni.md) · [Hlídač poplachů](../dohled/hlidac.md) · [Provozní potvrzenky](../dohled/provozni-potvrzenky.md) · [Verze dohledu](../dohled/verze.md) · [Konfigurace dohledu](../dohled/konfigurace.md)

Deset testových modulů dohledového centra (`admin-dashboard/tests`) z 2. 9. až 19. 10. 2026 hlídá, aby dohled neříkal víc, než ví: účel souhlasu bez znění a chybějící pole od staršího backendu, zestárlé potvrzenky záloh a úklidu bez věty o selhání, ale s trvajícím poplachem, konfiguraci z proměnných prostředí, matice verzí, stránku potravin, kartu kopie na NAS bez velikostí, deník selhání úklidu a tři stavy verzí. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o dohledu

Testy nedokládají, že dohled v provozu ukazuje pravdu ani že poplachy dorazí do telefonu. Dokládají jen, co by funkce dohledu, jeho šablony a hlídač poplachů vrátily nad syntetickými daty: odpověďmi náhradního backendu z fixture, potvrzenkami zapsanými do dočasné složky a náhradním transportem API klienta. Několik případů čte místo chování zdrojový text, šablonu nebo nasazovací skript. Příklady:

- [Modul 1, případ 5](#symbol-b97ad4b49cf37450): když starší backend pole o znění souhlasů nepošle, stránka nespadne a ukáže „Stav znění souhlasů neznáme“.
- [Modul 2, případ 1](#symbol-5b6c3ea782b9e90d): ze zestárlé potvrzenky hlavní zálohy neplyne v žádné ze zpráv slovo, které tvrdí selhání.
- [Modul 2, případ 3](#symbol-bc058b0b95ee06ec): táž potvrzenka přesto vyvolá poplach se závažností `critical`.
- [Modul 2, případ 8](#symbol-0332d44c3d4a6769): nezašifrovaná záloha serveru mluví o úniku, ne o neproběhlém běhu.
- [Modul 2, případ 14](#symbol-52eb478c3e7f1200): potvrzenka úklidu má týdenní práh: šest dní po běhu je pořád v pořádku.
- [Modul 3, případ 1](#symbol-26d55ae6599f239d): Libre u pacienta s Dexcomem se nekreslí jako „nevíme“ a poznámka řekne proč.
- [Modul 4, případ 10](#symbol-fa21b1a9a5f5ee17): čistý self-host bez konfigurace ukazuje u IP allowlistu „nenastaveno“.
- [Modul 5, případ 4](#symbol-8d4b43a3905c7f89): všech 45 řádků APK pod 1.32.0 nese známou závadu K-U11-1.
- [Modul 7, případ 3](#symbol-99cbab4a427060db): chyba backendu na stránce potravin je „Přehled se nenačetl“, ne prázdná tabulka.
- [Modul 8, případ 3](#symbol-e8138083cdc331bf): nulová velikost registru modelů se na kartě ukáže jako `0 Bytes`, ne jako „neznámo“.
- [Modul 9, případ 5](#symbol-7813e5cfcfeeb25e): doložené selhání úklidu jde do telefonu jako „ÚKLID DAT SELHAL“.
- [Modul 10, případ 3](#symbol-d6e138f4f97733e2): chybějící nebo nečitelná verze APK dostane otazník, nikdy ✅.

Případy volají funkce dohledu a hlídače přímo nebo vykreslují stránky testovacím klientem; produkční kód, šablony, nasazovací skript ani changelogy se zde nečetly a odkazy vedou na jejich přijaté reference. Tvrzení docstringů o tom, co proti dřívějšímu kódu „padá“, popisují stav před opravou; test ho nedokládá.

V souborech je 159 evidovaných identit: 112 terminálních test cases, 29 vlastních pomocných definic (18 definic nejvyšší úrovně včetně fixture a tříd, 4 metody tříd a 7 pojmenovaných vnořených funkcí uvnitř případů nebo helperů), 8 vnořených lambd (7 v případech, 1 v helperu) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Čas je v UTC (komentáře uvádějí i pražský čas), stáří potvrzenek a prahy v hodinách (h), lhůty obnovení souhlasu ve dnech, interval hlídače v sekundách (s), velikosti záloh v bajtech a jejich násobcích (B, MB), délka zpráv ve znacích; verze jsou texty ve tvaru `x.y.z` s volitelným `+N`. S hodnotami glykémie ani inzulinu tyto testy nepracují. Čísla jsou syntetická vstupní data nebo očekávané texty; dokládají, co program podle testu vypíše, nikoli správnost provozu. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md) — stav potvrzenek záloh a úklidu a deník selhání úklidu, čtené přes `snapshot` nebo `read_status` (moduly 2 a 9).

Ostatní případy (obrazovky, texty poplachů a připomínek, matice verzí, konfigurace, API klient, zdrojové texty a skripty) kartu nemají a uvádějí důvod bez karty; žádná výpočetní karta jejich volané funkce neeviduje. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_souhlas_bez_textu_je_videt_2026_09_18.py`

**Zdroj:** `admin-dashboard/tests/test_souhlas_bez_textu_je_videt_2026_09_18.py`

Modul dohledu hlídá podle docstringu nález #107 ze 17. 9. 2026: účel souhlasu `report_sharing` je ve výčtu účelů, ale v katalogu textů souhlasů pro něj chybí znění, a dohled to má ukázat na obrazovce, nesmí to vykreslit zeleně a stránka nesmí spadnout, když starší backend pole vůbec nepošle. Část C (#95) hlídá řádek obnovení souhlasu: bez stanovené lhůty se ukáže „nestanovená“, se stanovenou lhůtou je řádek ve stavu `critical`. Případy čtou [stránku účtů a souhlasů](../dohled/accounts-stranka.md) (cesta `/accounts-consents`) přes testovacího klienta; odpověď backendu skládá helper [`_accounts`](#symbol-642ec2f96b2b6753) přes `envelope` importovaný z `tests.conftest`. Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`; ten soubor nepatří do této dávky, přijatou referenci nemá a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Případy jsou synchronní, bez asynchronních testových funkcí.

### Dohledatelné test cases

<a id="symbol-14c6ce52a138fcb9"></a>
#### 1. Účel bez znění je na obrazovce i s důvodem

**ID:** `SYMBOL-14c6ce52a138fcb9` · **Funkce:** `58–80` · **Původní název:** `test_ucel_bez_textu_je_na_obrazovce_i_s_duvodem`

**Příprava:** Odpověď `/accounts-consents` z [`_accounts`](#symbol-642ec2f96b2b6753) nastavená do `fake_api.responses` s polem `consent_texty`: `uplny` false, dva účely se zněním a `report_sharing` bez znění s důvodem `chybi_uplne`; načte se stránka `/accounts-consents`.

**Požadovaný assert contract:** Text stránky obsahuje nadpis `Účel bez znění souhlasu`, `report_sharing` i `chybi_uplne` a neobsahuje nadpis `Každý účel má znění`.

**Meze:** Kontroluje výskyt řetězců v celé stránce, ne jejich umístění v řádku. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-a9fb447528ec4a8e"></a>
#### 2. Obrazovka řekne, že se účel nenabízí

**ID:** `SYMBOL-a9fb447528ec4a8e` · **Funkce:** `83–99` · **Původní název:** `test_obrazovka_rekne_ze_se_ten_ucel_nenabizi`

**Příprava:** Odpověď `/accounts-consents` z [`_accounts`](#symbol-642ec2f96b2b6753) nastavená do `fake_api.responses` s jediným účelem bez znění (`report_sharing`, `chybi_uplne`) a prázdným seznamem účelů se zněním; načte se `/accounts-consents`.

**Požadovaný assert contract:** Text stránky obsahuje `NENABÍZÍ SE` a kód `consent_text_missing`.

**Meze:** Že backend grant opravdu odmítne kódem 409, test nedokládá; kontroluje jen text na obrazovce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-5f4a01e2af186ada"></a>
#### 3. Zástupné znění má vlastní důvod

**ID:** `SYMBOL-5f4a01e2af186ada` · **Funkce:** `102–118` · **Původní název:** `test_zastupny_text_ma_vlastni_duvod_na_obrazovce`

**Příprava:** Odpověď `/accounts-consents` z [`_accounts`](#symbol-642ec2f96b2b6753) nastavená do `fake_api.responses` s účelem `report_sharing` bez znění s důvodem `zastupny_text`; načte se `/accounts-consents`.

**Požadovaný assert contract:** Text stránky obsahuje `zastupny_text`.

**Meze:** Že se zástupné znění na obrazovce odliší od chybějícího, dokládá jen výskyt kódu důvodu; jiný text nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-e76ea25e598c7972"></a>
#### 4. Když mají znění všechny účely, je zeleno

**ID:** `SYMBOL-e76ea25e598c7972` · **Funkce:** `125–137` · **Původní název:** `test_kdyz_maji_text_vsichni_je_zeleno`

**Příprava:** Odpověď `/accounts-consents` z [`_accounts`](#symbol-642ec2f96b2b6753) nastavená do `fake_api.responses` s `uplny` true, dvěma účely se zněním a prázdným seznamem bez znění; načte se `/accounts-consents`.

**Požadovaný assert contract:** Text stránky obsahuje `Každý účel má znění` a neobsahuje `Účel bez znění souhlasu`.

**Meze:** Barvu ani třídu stavu případ nekontroluje, jen text nadpisu. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-b97ad4b49cf37450"></a>
#### 5. Starší backend bez pole je „nevíme“, ne zelená

**ID:** `SYMBOL-b97ad4b49cf37450` · **Funkce:** `140–154` · **Původní název:** `test_starsi_backend_je_nevime_a_nevime_neni_zelena`

**Příprava:** Odpověď `/accounts-consents` z [`_accounts`](#symbol-642ec2f96b2b6753) nastavená do `fake_api.responses` bez pole `consent_texty` (podle komentáře takový backend pole neposílá); načte se `/accounts-consents`.

**Požadovaný assert contract:** Odpověď má stav 200, text obsahuje `Stav znění souhlasů neznáme` a neobsahuje `Každý účel má znění`.

**Meze:** Že šablony běží se `StrictUndefined`, uvádí jen docstring; test dokládá jen stav 200 při chybějícím poli. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-b9a8a0c47c7d6e91"></a>
#### 6. Porucha katalogu není zelená

**ID:** `SYMBOL-b9a8a0c47c7d6e91` · **Funkce:** `157–166` · **Původní název:** `test_porucha_katalogu_taky_neni_zelena`

**Příprava:** Odpověď `/accounts-consents` z [`_accounts`](#symbol-642ec2f96b2b6753) nastavená do `fake_api.responses` s `consent_texty`, kde `uplny`, `s_textem` i `bez_textu` jsou `None`; načte se `/accounts-consents`.

**Požadovaný assert contract:** Text stránky obsahuje `Stav znění souhlasů neznáme` a neobsahuje `Každý účel má znění`.

**Meze:** Stav odpovědi případ nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-c98b5e68fd948994"></a>
#### 7. Bez stanovené lhůty se ukáže „nestanovená“

**ID:** `SYMBOL-c98b5e68fd948994` · **Funkce:** `173–194` · **Původní název:** `test_bez_stanovene_lhuty_se_ukaze_nestanovena_a_zadny_poplach`

**Příprava:** Odpověď `/accounts-consents` z [`_accounts`](#symbol-642ec2f96b2b6753) nastavená do `fake_api.responses` s polem `reconsent`: `lhuta_dnu` `None`, `ceka` 1, `po_lhute` `None`, `nejdele_ceka_dnu` 12; načte se `/accounts-consents`.

**Požadovaný assert contract:** Text stránky obsahuje `nestanovená` a `nelze určit` (obojí s ikonou otazníku) a `12 dní`.

**Meze:** Název slibuje i „žádný poplach“ a docstring, že `po_lhute` se neukáže jako 0; případ ale nekontroluje nepřítomnost stavu `critical` ani nuly, jen tři uvedené řetězce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-c563b471ffe304c4"></a>
#### 8. Se stanovenou lhůtou je řádek poplachem

**ID:** `SYMBOL-c563b471ffe304c4` · **Funkce:** `197–215` · **Původní název:** `test_se_stanovenou_lhutou_uz_poplach_zvoni`

**Příprava:** Odpověď `/accounts-consents` z [`_accounts`](#symbol-642ec2f96b2b6753) nastavená do `fake_api.responses` s `reconsent`: `lhuta_dnu` 30, `ceka` 4, `po_lhute` 2, `nejdele_ceka_dnu` 61; načte se `/accounts-consents`.

**Požadovaný assert contract:** Text stránky obsahuje `30 dní` a `state-critical` a neobsahuje `nestanovená` s ikonou otazníku.

**Meze:** Třída `state-critical` se hledá v celé stránce, ne v řádku obnovení souhlasu; počet 2 za `po_lhute` se nekontroluje. Telefonní poplach případ nespouští. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-a50be08c4f9288cd"></a>
#### 9. Starší backend bez `reconsent` je „nevíme“

**ID:** `SYMBOL-a50be08c4f9288cd` · **Funkce:** `218–222` · **Původní název:** `test_starsi_backend_bez_reconsent_je_nevime`

**Příprava:** Bez úpravy odpovědi: načte se `/accounts-consents` s výchozí odpovědí fixture (podle komentáře bez `reconsent`).

**Požadovaný assert contract:** Odpověď má stav 200 a text obsahuje `Stav obnovení souhlasu neznáme`.

**Meze:** Že výchozí odpověď fixture pole `reconsent` nemá, uvádí jen komentář; obsah fixture se zde nečetl. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-souhlas-bez-textu-je-videt-2026-09-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_souhlas_bez_textu_je_videt_2026_09_18.py` · **Umístění:** `1–222` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: nález 17. 9. 2026 (#107), proč soubor není zdvojením backendového testu `backend/tests/test_souhlas_bez_textu_se_nenabizi_2026_09_18.py` (nečten) a co navíc hlídá (starší backend pole neposílá). Importuje `envelope` z `tests.conftest`. Konstanty `NADPIS_CHYBI`, `NADPIS_OK`, `NADPIS_NEVIME` a `NADPIS_LHUTA_NEVIME` jsou čtyři hledané nadpisy a nemají vlastní identitu. Příkaz spuštění v docstringu je projektový pokyn, ne zde provedený běh.

<a id="symbol-642ec2f96b2b6753"></a>
#### `_accounts`

**ID:** `SYMBOL-642ec2f96b2b6753` · **Umístění:** `40–51` · **Role:** pomocná definice

Vstup: libovolná pojmenovaná pole. Složí data karty účtů a souhlasů (jeden aktivní účet správce, jeden účel `care_analytics`, `consent_enforcement` `disabled`, anonymizace jednoho subjektu), doplní je o předaná pole a vrátí je zabalená přes `envelope`. Podle docstringu v podobě, jakou posílá dnešní backend; to test nedokládá. Podle výskytu jména ve zdroji ho používá 8 z 9 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8).

## Modul 2: `test_sourozenci_potvrzenek_2026_09_10.py`

**Zdroj:** `admin-dashboard/tests/test_sourozenci_potvrzenek_2026_09_10.py`

Modul dohledu hlídá podle docstringu nález z 10. 9. 2026: dohled dvakrát hlásil neproběhlou kopii záloh na NAS nad kopiemi, které proběhly; tentýž vzor zápisu potvrzenky mají i hlavní záloha a záloha serveru. Ze zestárlé potvrzenky proto nesmí plynout věta, že běh selhal, poplach ale dál chodí a je `critical`; nezašifrovaná záloha serveru má mluvit o úniku a certifikát má větu podle důvodu. Od 17. 9. 2026 přibyla potvrzenka úklidu s týdenním prahem. Potvrzenky se zapisují do `tmp_path` a čtou stejnou cestou jako v produkci přes [`_stav`](#symbol-4b61b52cb521c622), tedy přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9); texty definic případy volají přímo přes [`backup_definition`](../dohled/hlidac.md#symbol-59f1a7306032481d), [`server_backup_definition`](../dohled/hlidac.md#symbol-d7d36ce7d1c02783), [`cert_definition`](../dohled/hlidac.md#symbol-0afa9bccfba69406) a [`cleanup_definition`](../dohled/hlidac.md#symbol-fe3c52259a69d2fa) a celý cyklus hlídače [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) spouštějí přes [`_watcher`](#symbol-69a8f80921c5efb1). Čas `TEHDY` je 10. 9. 2026 10:13 UTC (podle komentáře 12:13 v Praze); stáří a prahy jsou v hodinách (h). Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá; ten soubor se v tomto balíku nečetl, takže případné automatické fixture z něj tento popis nezná. Případy se soubory potvrzenek žádají vestavěnou fixture `tmp_path`. Případy jsou synchronní, bez asynchronních testových funkcí. Odesílače poplachů jsou vnořené asynchronní funkce `sender`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-5b6c3ea782b9e90d"></a>
#### 1. Zestárlá potvrzenka hlavní zálohy netvrdí selhání

**ID:** `SYMBOL-5b6c3ea782b9e90d` · **Funkce:** `168–194` · **Původní název:** `test_hlavni_zaloha_zestarla_potvrzenka_NETVRDI_selhani`

**Příprava:** Potvrzenka hlavní zálohy `ZALOHA` (dokončena 8. 9. 2026 01:00 UTC) zapsaná přes [`_stav`](#symbol-4b61b52cb521c622) jako `backup`; čas `TEHDY`. Definice z [`backup_definition`](../dohled/hlidac.md#symbol-59f1a7306032481d) a statický záznam `ALERTS["backup"]`.

**Požadovaný assert contract:** `reason` je `stale`. Ve `message` a `reminder` definice ani ve `message`, `reminder` a `recovery` statického záznamu není žádné ze čtyř slov `ZAKAZANA_SLOVA_U_ZESTARLE` (`NEPROBĚHLA`, `neproběhl`, `přestala chodit`, `SELHALA`). `reason_label` obsahuje `NEZNAMENÁ, že záloha neproběhla` a `NEMÁME ČERSTVÝ DŮKAZ` a neobsahuje `přestala chodit`.

**Meze:** Stáří potvrzenky (podle docstringu asi 57 h proti prahu 36 h) případ přímo nečte. Popisek slovo „neproběhla“ obsahovat smí; test hlídá jen uvedený zápor. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-b68b5a6832a6b252"></a>
#### 2. Poplach hlavní zálohy řekne, co ví a kam se podívat

**ID:** `SYMBOL-b68b5a6832a6b252` · **Funkce:** `197–208` · **Původní název:** `test_hlavni_zaloha_rekne_co_vi_a_kam_se_podivat`

**Příprava:** Potvrzenka hlavní zálohy `ZALOHA` (dokončena 8. 9. 2026 01:00 UTC) zapsaná přes [`_stav`](#symbol-4b61b52cb521c622) jako `backup`; definice z [`backup_definition`](../dohled/hlidac.md#symbol-59f1a7306032481d).

**Požadovaný assert contract:** `message` obsahuje `NEVÍME, jestli denní ZÁLOHA proběhla`, `potvrzenka je stará 57 h`, `HNED` a hodnotu `BACKUP_LOG_PATH` z `app.policy`; `reminder` obsahuje `BACKUP_LOG_PATH`. `message` má nejvýše 180 znaků.

**Meze:** Hodnotu cesty logu bere test z konstanty, ne z literálu. Že se delší zpráva v telefonu ořízne, uvádí jen komentář. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-bc058b0b95ee06ec"></a>
#### 3. Hlavní záloha pořád budí a je `critical`

**ID:** `SYMBOL-bc058b0b95ee06ec` · **Funkce:** `211–232` · **Původní název:** `test_hlavni_zaloha_PORAD_BUDI_a_je_to_CRITICAL`

**Příprava:** Potvrzenka hlavní zálohy `ZALOHA` (dokončena 8. 9. 2026 01:00 UTC) zapsaná přes [`_stav`](#symbol-4b61b52cb521c622) jako `backup`. Hlídač z [`_watcher`](#symbol-69a8f80921c5efb1) s odesílačem [`test_hlavni_zaloha_PORAD_BUDI_a_je_to_CRITICAL.sender`](#symbol-882faf71da0bcd61) a čtečkou, která vrací připravený snapshot.

**Požadovaný assert contract:** Jeden cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) spuštěný přes `asyncio.run` odešle právě jeden payload s `component` `backup` a `severity` `critical`. Stav `backup` ve snapshotu zůstane `STATE_ERROR`, `message` obsahuje `NEVÍME, jestli denní ZÁLOHA proběhla` a `url` je adresa dohledu z [`_watcher`](#symbol-69a8f80921c5efb1) doplněná o `/system`.

**Meze:** Hlídač běží proti náhradnímu klientovi `WatchClient` z `tests.test_alerting` (cizí testový modul bez přijaté reference, zde nečten). Připomínku po `reminder_hours` případ nespouští. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-bb888a25480de627"></a>
#### 4. Prázdná hlavní záloha je doložená porucha

**ID:** `SYMBOL-bb888a25480de627` · **Funkce:** `235–255` · **Původní název:** `test_hlavni_zaloha_prazdna_JE_prokazana_porucha_a_smi_rict_SELHALA`

**Příprava:** Potvrzenka `ZALOHA` s `finished_at` 2 h před `TEHDY` a `db_bytes` 0 zapsaná přes [`_stav`](#symbol-4b61b52cb521c622); definice z [`backup_definition`](../dohled/hlidac.md#symbol-59f1a7306032481d).

**Požadovaný assert contract:** Stav je `STATE_ERROR`, `reason` `empty_artifact`; `message` obsahuje `denní ZÁLOHA SELHALA` a `PRÁZDNÁ` a neobsahuje `NEVÍME`.

**Meze:** Jen nulová velikost databáze; nulové `uploads_bytes` ani `model_registry_bytes` netestuje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-0a1f0c2658096390"></a>
#### 5. Zotavení hlavní zálohy dorazí a nedá se splést

**ID:** `SYMBOL-0a1f0c2658096390` · **Funkce:** `258–284` · **Původní název:** `test_hlavni_zaloha_zotaveni_dorazi_a_nelze_ho_splest`

**Příprava:** Slovník `stav` se snapshotem zestárlé potvrzenky `ZALOHA` z [`_stav`](#symbol-4b61b52cb521c622); hlídač z [`_watcher`](#symbol-69a8f80921c5efb1) s odesílačem [`test_hlavni_zaloha_zotaveni_dorazi_a_nelze_ho_splest.sender`](#symbol-8f44b90ef92d5fd9) čte vždy aktuální `stav["snap"]`. Po prvním cyklu se snapshot nahradí potvrzenkou 9 h starou.

**Požadovaný assert contract:** První payload má `severity` `critical`. Po druhém cyklu jsou payloady dva; druhý má `severity` `recovery` a jeho `message` obsahuje `záloha zase probíhá` a neobsahuje `NEVÍME` ani `NEPROBĚHLA`.

**Meze:** Oba cykly běží se stejným časem `TEHDY`; čas mezi nimi neplyne. Hlídač běží proti náhradnímu klientovi `WatchClient` z `tests.test_alerting` (cizí testový modul bez přijaté reference, zde nečten). Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-c3775d6ac121c047"></a>
#### 6. Zestárlá potvrzenka zálohy serveru netvrdí selhání

**ID:** `SYMBOL-c3775d6ac121c047` · **Funkce:** `292–313` · **Původní název:** `test_zaloha_serveru_zestarla_potvrzenka_NETVRDI_selhani`

**Příprava:** Potvrzenka zálohy serveru `SERVER` (dokončena 8. 9. 2026 02:45 UTC) zapsaná přes [`_stav`](#symbol-4b61b52cb521c622) jako `server`; definice z [`server_backup_definition`](../dohled/hlidac.md#symbol-d7d36ce7d1c02783) a statický záznam `ALERTS["server_backup"]`.

**Požadovaný assert contract:** `reason` je `stale` a stav `STATE_ERROR`. Ve `message` a `reminder` definice ani ve `message`, `reminder` a `recovery` statického záznamu není žádné ze čtyř slov `ZAKAZANA_SLOVA_U_ZESTARLE` (`NEPROBĚHLA`, `neproběhl`, `přestala chodit`, `SELHALA`). `reason_label` obsahuje `NEZNAMENÁ, že záloha serveru neproběhla` a neobsahuje `přestala chodit`; `message` obsahuje `NEVÍME, jestli ZÁLOHA CELÉHO SERVERU proběhla` a hodnotu `SERVER_BACKUP_LOG_PATH`.

**Meze:** Práh zálohy serveru případ nečte. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-ffe56c8d6d109e89"></a>
#### 7. Záloha serveru pořád budí

**ID:** `SYMBOL-ffe56c8d6d109e89` · **Funkce:** `316–326` · **Původní název:** `test_zaloha_serveru_PORAD_BUDI`

**Příprava:** Potvrzenka zálohy serveru `SERVER` (dokončena 8. 9. 2026 02:45 UTC) zapsaná přes [`_stav`](#symbol-4b61b52cb521c622) jako `server`. Hlídač z [`_watcher`](#symbol-69a8f80921c5efb1) s odesílačem [`test_zaloha_serveru_PORAD_BUDI.sender`](#symbol-ac7fee5186a94898) a čtečkou, která vrací připravený snapshot.

**Požadovaný assert contract:** Jeden cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) spuštěný přes `asyncio.run` odešle právě jeden payload s `component` `server_backup` a `severity` `critical`.

**Meze:** Text zprávy nekontroluje. Hlídač běží proti náhradnímu klientovi `WatchClient` z `tests.test_alerting` (cizí testový modul bez přijaté reference, zde nečten). Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-0332d44c3d4a6769"></a>
#### 8. Nezašifrovaná záloha serveru mluví o úniku

**ID:** `SYMBOL-0332d44c3d4a6769` · **Funkce:** `329–355` · **Původní název:** `test_NEZASIFROVANA_zaloha_mluvi_o_UNIKU_ne_o_neprobehnuti`

**Příprava:** Potvrzenka `SERVER` s `finished_at` 2 h před `TEHDY` a `encrypted` false zapsaná přes [`_stav`](#symbol-4b61b52cb521c622); definice z [`server_backup_definition`](../dohled/hlidac.md#symbol-d7d36ce7d1c02783).

**Požadovaný assert contract:** Stav je `STATE_ERROR`, `reason` `not_encrypted`. `message` obsahuje `NENÍ ZAŠIFROVANÁ` a `únik` a neobsahuje `NEPROBĚHLA` ani `NEVÍME`; `reminder` obsahuje `únik`.

**Meze:** Co na úložišti leží a jak je přístupné, uvádí jen docstring; test čte jen texty definice. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-e10a9c523dec4bbe"></a>
#### 9. Prázdný archiv serveru smí říct „SELHALA“

**ID:** `SYMBOL-e10a9c523dec4bbe` · **Funkce:** `358–369` · **Původní název:** `test_prazdny_archiv_serveru_smi_rict_SELHALA`

**Příprava:** Potvrzenka `SERVER` s `finished_at` 2 h před `TEHDY` a `docker_root_bytes` 0 zapsaná přes [`_stav`](#symbol-4b61b52cb521c622); definice z [`server_backup_definition`](../dohled/hlidac.md#symbol-d7d36ce7d1c02783).

**Požadovaný assert contract:** `reason` je `empty_artifact` a `message` obsahuje `ZÁLOHA CELÉHO SERVERU SELHALA`.

**Meze:** Stav potvrzenky tento případ nekontroluje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-b7e5fa270a9a8a2a"></a>
#### 10. Certifikát má pro každý důvod svou větu

**ID:** `SYMBOL-b7e5fa270a9a8a2a` · **Funkce:** `393–401` · **Dekorátor:** ř. 377–392 · **Původní název:** `test_certifikat_kazdy_duvod_ma_svou_vetu`

**Příprava:** Parametry `reason`, `musi_obsahovat` a `nesmi_obsahovat` ve čtyřech sadách: `expiring_soon` (`obnova selhala`, ne `DOPOČET`), `expiring_soon_stale` (`DOPOČET`, ne `obnova selhala`), `wrong_issuer` (`CIZÍ autority`, ne `obnova selhala`) a `empty_artifact` (`VYPRŠEL`, ne `obnova selhala`). Definice z [`cert_definition`](../dohled/hlidac.md#symbol-0afa9bccfba69406) pro stav `STATE_ERROR` a daný důvod.

**Požadovaný assert contract:** `message` obsahuje první řetězec sady a neobsahuje druhý; `message` převedená na malá písmena obsahuje aspoň jedno ze slov `hodinky`, `appka`, `garmin`.

**Meze:** Potvrzenka certifikátu se nečte, důvod se zadává přímo. Vazba: bez CALC karty (případ kontroluje text poplachu, připomínky nebo popisku, ne výpočet stavu potvrzenky).

<a id="symbol-305d46072910eabf"></a>
#### 11. Neznámý důvod certifikátu vrátí statický text

**ID:** `SYMBOL-305d46072910eabf` · **Funkce:** `404–410` · **Původní název:** `test_certifikat_neznamy_duvod_spadne_na_STATICKY_text`

**Příprava:** Definice z [`cert_definition`](../dohled/hlidac.md#symbol-0afa9bccfba69406) pro stav `STATE_ERROR` a důvod `neco_noveho`.

**Požadovaný assert contract:** Vrácená definice je tentýž objekt jako `ALERTS["cert"]`; její `message` neobsahuje `obnova selhala` a obsahuje `není v pořádku`.

**Meze:** Jen jeden neznámý důvod. Vazba: bez CALC karty (případ kontroluje text poplachu, připomínky nebo popisku, ne výpočet stavu potvrzenky).

<a id="symbol-509046a653160021"></a>
#### 12. Žádný práh se neposunul

**ID:** `SYMBOL-509046a653160021` · **Funkce:** `418–431` · **Původní název:** `test_zadny_prah_se_neposunul`

**Příprava:** Konstanty prahů z `app.policy`.

**Požadovaný assert contract:** `BACKUP_STALE_AFTER_HOURS` je 36.0, `NAS_COPY_STALE_AFTER_HOURS` a `SERVER_BACKUP_STALE_AFTER_HOURS` 52.0, `CERT_STATUS_STALE_AFTER_HOURS` 48.0 a `CLEANUP_STALE_AFTER_HOURS` 180.0 a zároveň větší než 168.0 (vše v hodinách).

**Meze:** Že čtečky potvrzenek tyto konstanty opravdu používají, případ nedokládá. Podle komentáře je 180 h týdenní interval úklidu 168 h plus 12 h odkladu. Vazba: bez CALC karty (případ porovnává konstanty nebo množinu klíčů s literály a nic nepočítá).

<a id="symbol-70c707f3319a603e"></a>
#### 13. Každá z pěti potvrzenek má svého stavitele textu

**ID:** `SYMBOL-70c707f3319a603e` · **Funkce:** `434–460` · **Původní název:** `test_kazda_z_PETI_potvrzenek_ma_SVUJ_stavitel_textu`

**Příprava:** Slovník `_DEFINICE_POTVRZENEK` z `app.alerting` a zdrojový text `app/alerting.py`, čtený přes cestu odvozenou od souboru testu.

**Požadovaný assert contract:** Množina klíčů `_DEFINICE_POTVRZENEK` je přesně `backup`, `backup_nas`, `server_backup`, `cert` a `cleanup`; zdrojový text obsahuje doslovně `for component in ("backup", "backup_nas", "server_backup", "cert", "cleanup")`.

**Meze:** Druhá část je podle komentáře textová kontrola zdroje, ne chování. Komentář na ř. 453 odkazuje na případ `test_cleanup_potvrzenka_projde_az_do_poplachu`, takové jméno ale v modulu není; chování ověřuje případ 16 `test_cleanup_zestarla_potvrzenka_PROJDE_AZ_DO_POPLACHU`. Platí kód. Vazba: bez CALC karty (případ čte zdrojový text, šablonu nebo skript, ne výpočet).

<a id="symbol-52eb478c3e7f1200"></a>
#### 14. Potvrzenka úklidu se čte a má týdenní práh

**ID:** `SYMBOL-52eb478c3e7f1200` · **Funkce:** `463–498` · **Původní název:** `test_cleanup_potvrzenka_je_ctena_a_ma_tydenni_prah`

**Příprava:** Tři snapshoty z [`_stav`](#symbol-4b61b52cb521c622) s potvrzenkou úklidu: z 6. 9. 2026 04:00 UTC a z 1. 9. 2026 04:00 UTC při čase `TEHDY`, a z 7. 9. 2026 04:00 UTC při čase 13. 9. 2026 04:00 UTC.

**Požadovaný assert contract:** První snapshot má klíč `cleanup` se stavem `STATE_OK`; druhý má stav `STATE_ERROR` a `reason` `stale`; třetí má stav `STATE_OK`.

**Meze:** Komentář u druhé potvrzenky uvádí „216 h“; ze zadaných časů vychází asi 222 h, závěr nad prahem 180 h se tím nemění. Platí kód. Komentář u první potvrzenky (asi 102 h) a u třetí (144 h) časům odpovídá. Hranici přesně na 180 h případ netestuje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-62e7248db6a396b1"></a>
#### 15. Chybějící potvrzenka úklidu není důkaz poruchy

**ID:** `SYMBOL-62e7248db6a396b1` · **Funkce:** `501–521` · **Původní název:** `test_cleanup_chybejici_potvrzenka_neni_dukaz_poruchy`

**Příprava:** Snapshot z [`_stav`](#symbol-4b61b52cb521c622) bez souboru potvrzenky úklidu; definice z [`cleanup_definition`](../dohled/hlidac.md#symbol-fe3c52259a69d2fa) a statický záznam `ALERTS["cleanup"]`.

**Požadovaný assert contract:** Stav `cleanup` je `STATE_UNKNOWN`. Ve `message` a `reminder` definice i statického záznamu je `NEVÍME` nebo `nemáme důkaz`; po odstranění `NEPROBĚHLA` v nich není `NEPROBĚHL` a není v nich `SELHAL`.

**Meze:** Že skript úklidu je při zápisu potvrzenky fail-open, uvádí jen docstring. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-8a3950ac2f24d38a"></a>
#### 16. Zestárlá potvrzenka úklidu projde až do poplachu

**ID:** `SYMBOL-8a3950ac2f24d38a` · **Funkce:** `524–573` · **Původní název:** `test_cleanup_zestarla_potvrzenka_PROJDE_AZ_DO_POPLACHU`

**Příprava:** V `tmp_path` je jen potvrzenka úklidu z 1. 9. 2026 04:00 UTC, ostatní čtyři cesty soubor nemají. Hlídač z [`_watcher`](#symbol-69a8f80921c5efb1) s odesílačem [`test_cleanup_zestarla_potvrzenka_PROJDE_AZ_DO_POPLACHU.sender`](#symbol-d372ea026ca3b0ed) čte snapshot přes lambdu, která volá [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) s pěti cestami a časem `TEHDY`.

**Požadovaný assert contract:** Jeden cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) spuštěný přes `asyncio.run` odešle právě jeden payload s `component` `cleanup`; jeho `message` obsahuje `NEVÍME`, není v ní žádné ze čtyř slov `ZAKAZANA_SLOVA_U_ZESTARLE` (`NEPROBĚHLA`, `neproběhl`, `přestala chodit`, `SELHALA`) a má nejvýše 180 znaků. `cleanup` není ve `WAKE_ON_STALE_UNKNOWN` a ta množina je přesně `frozenset({"backup_nas"})`.

**Meze:** `severity` payloadu případ nekontroluje. Hlídač běží proti náhradnímu klientovi `WatchClient` z `tests.test_alerting` (cizí testový modul bez přijaté reference, zde nečten). Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-fda569ff6bf2c8c3"></a>
#### 17. Připomínka jde naformátovat

**ID:** `SYMBOL-fda569ff6bf2c8c3` · **Funkce:** `588–593` · **Dekorátor:** ř. 576–587 · **Původní název:** `test_pripominka_jde_naformatovat`

**Příprava:** Parametr `definice` se sedmi definicemi vytvořenými už při sběru: [`backup_definition`](../dohled/hlidac.md#symbol-59f1a7306032481d) pro `stale` s `age_hours` 57.0 a pro `empty_artifact`, [`server_backup_definition`](../dohled/hlidac.md#symbol-d7d36ce7d1c02783) pro `stale`, `not_encrypted` a `empty_artifact` a [`cert_definition`](../dohled/hlidac.md#symbol-0afa9bccfba69406) pro `wrong_issuer` a `expiring_soon_stale` (vždy se stavem `STATE_ERROR`).

**Požadovaný assert contract:** `reminder` obsahuje `{hours}` a po `reminder.format(hours="3")` obsahuje `3 h`.

**Meze:** Že připomínku formátuje [`HAAlertWatcher._payload`](../dohled/hlidac.md#symbol-dd89887c18014098), uvádí jen docstring. Definice úklidu a kopie na NAS v seznamu nejsou. Vazba: bez CALC karty (případ kontroluje text poplachu, připomínky nebo popisku, ne výpočet stavu potvrzenky).

<a id="symbol-af27b72893537860"></a>
#### 18. Čtyři zprávy zůstaly rozlišitelné

**ID:** `SYMBOL-af27b72893537860` · **Funkce:** `596–608` · **Původní název:** `test_ctyri_zpravy_zustaly_rozlisitelne`

**Příprava:** Statické zprávy `ALERTS` pro `backup`, `backup_nas`, `server_backup` a `cert`.

**Požadovaný assert contract:** Čtyři zprávy jsou navzájem různé a postupně obsahují `denní ZÁLOHA`, `kopie záloh na NAS`, `ZÁLOHA CELÉHO SERVERU` a `TLS CERTIFIKÁT`.

**Meze:** Zprávu úklidu ani definice podle důvodu nekontroluje. Vazba: bez CALC karty (případ kontroluje text poplachu, připomínky nebo popisku, ne výpočet stavu potvrzenky).

<a id="symbol-02283e73024ec1c8"></a>
#### 19. Hlavní záloha netvrdí ověření na cíli

**ID:** `SYMBOL-02283e73024ec1c8` · **Funkce:** `616–641` · **Původní název:** `test_hlavni_zaloha_NETVRDI_ze_byla_overena_na_cili`

**Příprava:** Potvrzenka `ZALOHA` s `finished_at` 9 h před `TEHDY` zapsaná přes [`_stav`](#symbol-4b61b52cb521c622).

**Požadovaný assert contract:** Stav je `STATE_OK`; `reason_label` neobsahuje `ověřená na cíli` ani `kopie` a obsahuje `záloha podle ní doběhla`.

**Meze:** Co skript hlavní zálohy do potvrzenky zapisuje, uvádí jen docstring a komentář. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-9bb92336dc2738e3"></a>
#### 20. Kopie na NAS a záloha serveru ověření tvrdit smějí

**ID:** `SYMBOL-9bb92336dc2738e3` · **Funkce:** `644–669` · **Původní název:** `test_kopie_a_zaloha_serveru_tvrdit_overeni_SMEJI`

**Příprava:** Potvrzenka kopie na NAS 6 h stará (`db_bytes` 1, `uploads_bytes` 1, cíl na NAS) přes [`_stav`](#symbol-4b61b52cb521c622) jako `nas` a potvrzenka `SERVER` se stejným časem jako `server`.

**Požadovaný assert contract:** `backup_nas` má stav `STATE_OK` a `reason_label` obsahuje `gzip -t`; `server_backup` má stav `STATE_OK` a `reason_label` obsahuje `ROZŠIFROVÁNÍM`.

**Meze:** Že skripty cíl opravdu ověřují, uvádí jen docstring; test čte jen popisek. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-3c907517456e4972"></a>
#### 21. Karta pošle do logu toho skriptu

**ID:** `SYMBOL-3c907517456e4972` · **Funkce:** `672–681` · **Původní název:** `test_karta_posle_do_logu_TOHO_skriptu`

**Příprava:** Zestárlé potvrzenky `ZALOHA` a `SERVER` přes [`_stav`](#symbol-4b61b52cb521c622).

**Požadovaný assert contract:** Hodnota `BACKUP_LOG_PATH` je v `reason_label` hlavní zálohy, `SERVER_BACKUP_LOG_PATH` je v `reason_label` zálohy serveru a není v popisku hlavní zálohy.

**Meze:** Opačnou záměnu (cesta hlavní zálohy v popisku serveru) netestuje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-e0ac29527bece3be"></a>
#### 22. Stáří potvrzenky se nepočítá z `bool`

**ID:** `SYMBOL-e0ac29527bece3be` · **Funkce:** `684–689` · **Původní název:** `test_stari_potvrzenky_nespocita_hodiny_z_boolu`

**Příprava:** Volá [`stari_potvrzenky`](../dohled/hlidac.md#symbol-c38dadfe78b0fe88) se slovníky `age_hours` 55.9, `age_hours` True a s prázdným slovníkem.

**Požadovaný assert contract:** Pro 55.9 vrátí text s úvodní mezerou `— potvrzenka je stará 56 h`; pro True i pro prázdný slovník text s úvodní mezerou `— chybí čerstvá potvrzenka`.

**Meze:** Zaokrouhlení ověřuje jen pro jednu hodnotu. Vazba: bez CALC karty (případ kontroluje formát věty o stáří, ne výpočet stavu potvrzenky).

<a id="symbol-1cef079aef01511e"></a>
#### 23. Chybějící potvrzenka dál nebudí

**ID:** `SYMBOL-1cef079aef01511e` · **Funkce:** `692–703` · **Původní název:** `test_chybejici_potvrzenka_dal_NEBUDI`

**Příprava:** Snapshot z [`_stav`](#symbol-4b61b52cb521c622) bez jediného souboru potvrzenky; hlídač z [`_watcher`](#symbol-69a8f80921c5efb1) s odesílačem [`test_chybejici_potvrzenka_dal_NEBUDI.sender`](#symbol-b05acb4dd6d5739e) a čtečkou, která vrací připravený snapshot.

**Požadovaný assert contract:** Po jednom cyklu [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) je seznam odeslaných payloadů prázdný.

**Meze:** Výjimku pro zestárlou kopii na NAS (`WAKE_ON_STALE_UNKNOWN`) zmiňuje jen docstring. Hlídač běží proti náhradnímu klientovi `WatchClient` z `tests.test_alerting` (cizí testový modul bez přijaté reference, zde nečten). Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-0fd26e88e4ba6309"></a>
#### 24. Čtečka bez cesty logu nevypíše uříznutou větu

**ID:** `SYMBOL-0fd26e88e4ba6309` · **Funkce:** `706–714` · **Původní název:** `test_read_status_bez_logu_nevypise_uriznutou_vetu`

**Příprava:** Potvrzenka `ZALOHA` zapsaná do `x.json`; [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae) s `stale_after_hours` 1.0, časem `TEHDY` a `subject` `záloha`, bez `log_path`.

**Požadovaný assert contract:** `reason` je `stale`; `reason_label` neobsahuje `{log}` a obsahuje `logu toho skriptu na serveru`.

**Meze:** Jen jeden předmět a jeden důvod. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-sourozenci-potvrzenek-2026-09-10"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_sourozenci_potvrzenek_2026_09_10.py` · **Umístění:** `1–719` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: nález z 10. 9. 2026, tentýž vzor zápisu potvrzenky ve třech záložních skriptech, co se nemění (poplachy zůstávají `critical`), nezašifrovaná záloha serveru a čtyři důvody certifikátu. Importuje `asyncio`, `json`, `pytest`, z `app.alerting` slovník `_DEFINICE_POTVRZENEK`, `ALERTS`, `WAKE_ON_STALE_UNKNOWN`, `HAAlertWatcher`, stavitele definic a `stari_potvrzenky`, z `app.backup_status` stavy, `read_status` a `snapshot`, z `app.policy` prahy a cesty logů a `WatchClient` z `tests.test_alerting`. Konstanty `TEHDY`, `ZALOHA` (čtyři pole), `SERVER` (16 polí) a `ZAKAZANA_SLOVA_U_ZESTARLE` (čtyři slova) nemají vlastní identitu. Konec souboru tvoří tři komentářové řádky bez kódu.

<a id="symbol-4b61b52cb521c622"></a>
#### `_stav`

**ID:** `SYMBOL-4b61b52cb521c622` · **Umístění:** `124–145` · **Role:** pomocná definice

Vstupy: `tmp_path`, jméno potvrzenky (`backup`, `nas`, `server`, `cert` nebo `cleanup`), obsah (slovník nebo `None`) a volitelně čas `now` (výchozí `TEHDY`). Připraví pět cest `jméno.json` v `tmp_path`; je-li obsah zadán, zapíše ho jako JSON do souboru daného jména, jiné soubory nevytváří. Vrátí výsledek [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) s pěti cestami a časem `now`. Podle docstringu záměrně přes `snapshot`, ne přes `read_status` s ručně opsanými parametry. Podle výskytu jména ve zdroji ho používá 15 z 24 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 14, 15, 19, 20, 21, 23).

<a id="symbol-69a8f80921c5efb1"></a>
#### `_watcher`

**ID:** `SYMBOL-69a8f80921c5efb1` · **Umístění:** `148–160` · **Role:** pomocná definice

Vstupy: odesílač, čtečka snapshotu a volitelně `now` (výchozí `TEHDY`) a `reminder_hours` (výchozí 3). Vrátí [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) s náhradním klientem `WatchClient` z `tests.test_alerting` (cizí testový modul bez přijaté reference, zde nečten), syntetickými přihlašovacími údaji, adresou webhooku a adresou dohledu, intervalem 1 s, zadaným odesílačem a čtečkou jako `backup_reader`; čas dodává vnořená lambda. Podle výskytu jména ve zdroji ho používá 5 z 24 případů modulu (č. 3, 5, 7, 16, 23).

<a id="symbol-882faf71da0bcd61"></a>
#### `test_hlavni_zaloha_PORAD_BUDI_a_je_to_CRITICAL.sender` (vnořená funkce)

**ID:** `SYMBOL-882faf71da0bcd61` · **Umístění:** `221–222` · **Role:** pomocná definice · **Vlastník:** [případ 2.3 `test_hlavni_zaloha_PORAD_BUDI_a_je_to_CRITICAL`](#symbol-bc058b0b95ee06ec)

Vnořená asynchronní funkce: předaný payload přidá na konec seznamu `sent` svého případu, adresu ignoruje. Slouží jako odesílač hlídače. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 225.

<a id="symbol-8f44b90ef92d5fd9"></a>
#### `test_hlavni_zaloha_zotaveni_dorazi_a_nelze_ho_splest.sender` (vnořená funkce)

**ID:** `SYMBOL-8f44b90ef92d5fd9` · **Umístění:** `263–264` · **Role:** pomocná definice · **Vlastník:** [případ 2.5 `test_hlavni_zaloha_zotaveni_dorazi_a_nelze_ho_splest`](#symbol-0a1f0c2658096390)

Vnořená asynchronní funkce: předaný payload přidá na konec seznamu `sent` svého případu, adresu ignoruje. Slouží jako odesílač hlídače. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 267.

<a id="symbol-ac7fee5186a94898"></a>
#### `test_zaloha_serveru_PORAD_BUDI.sender` (vnořená funkce)

**ID:** `SYMBOL-ac7fee5186a94898` · **Umístění:** `320–321` · **Role:** pomocná definice · **Vlastník:** [případ 2.7 `test_zaloha_serveru_PORAD_BUDI`](#symbol-ffe56c8d6d109e89)

Vnořená asynchronní funkce: předaný payload přidá na konec seznamu `sent` svého případu, adresu ignoruje. Slouží jako odesílač hlídače. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 7) na ř. 324.

<a id="symbol-d372ea026ca3b0ed"></a>
#### `test_cleanup_zestarla_potvrzenka_PROJDE_AZ_DO_POPLACHU.sender` (vnořená funkce)

**ID:** `SYMBOL-d372ea026ca3b0ed` · **Umístění:** `538–539` · **Role:** pomocná definice · **Vlastník:** [případ 2.16 `test_cleanup_zestarla_potvrzenka_PROJDE_AZ_DO_POPLACHU`](#symbol-8a3950ac2f24d38a)

Vnořená asynchronní funkce: předaný payload přidá na konec seznamu `poslane` svého případu, adresu ignoruje. Slouží jako odesílač hlídače. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 16) na ř. 552.

<a id="symbol-b05acb4dd6d5739e"></a>
#### `test_chybejici_potvrzenka_dal_NEBUDI.sender` (vnořená funkce)

**ID:** `SYMBOL-b05acb4dd6d5739e` · **Umístění:** `698–699` · **Role:** pomocná definice · **Vlastník:** [případ 2.23 `test_chybejici_potvrzenka_dal_NEBUDI`](#symbol-1cef079aef01511e)

Vnořená asynchronní funkce: předaný payload přidá na konec seznamu `sent` svého případu, adresu ignoruje. Slouží jako odesílač hlídače. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 23) na ř. 702.

## Modul 3: `test_t1d_dohled_2026_09_29.py`

**Zdroj:** `admin-dashboard/tests/test_t1d_dohled_2026_09_29.py`

Modul dohledu hlídá podle docstringu dva body testera z 29. 9. 2026. T1-28: u pacienta s Dexcom Share se zdroj Libre nemá kreslit jako řádek „nevíme“, ale jako nečekaný zdroj s důvodem v poznámce „Nečeká se“. T1-29 / O14 A: u dvou skutečných pacientů je rozhodnutí o soukromí potvrzené a má být vidět jako tichý řádek s datem a odkazem, červený pruh se rozsvítí až u třetího. Případy čtou [stránku Pacienti](../dohled/patients-stranka.md) (helper [`_patients_page`](#symbol-c9658dafaf25125b)) a [přehled](../dohled/overview-stranka.md) (helper [`_overview`](#symbol-05625c58f800b986)) přes testovacího klienta; data pacienta skládají funkce `envelope`, `patient` a `patient_ops_data` z `tests.conftest`. Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`; ten soubor nepatří do této dávky, přijatou referenci nemá a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Případy jsou synchronní, bez asynchronních testových funkcí.

### Dohledatelné test cases

<a id="symbol-26d55ae6599f239d"></a>
#### 1. Libre u pacienta s Dexcomem není „nevíme“ a řekne proč

**ID:** `SYMBOL-26d55ae6599f239d` · **Funkce:** `38–45` · **Původní název:** `test_libre_u_dexcom_pacienta_neni_nevime_a_rika_proc`

**Příprava:** Stránka `/patients` z [`_patients_page`](#symbol-c9658dafaf25125b) se zdroji `TESTER_DEXCOM`: Oura a Health Connect se nečekají, Garmin a Dexcom tečou, Libre se nečeká s detekcí `other_cgm` a poznámkou `CGM = Dexcom (Libre se nečeká)`.

**Požadovaný assert contract:** Text obsahuje `✅ <strong>🩸 Dexcom</strong> — teče`, neobsahuje `<strong>🩸 Libre</strong> —` a obsahuje `Nečeká se` a `CGM = Dexcom (Libre se nečeká)`.

**Meze:** Že je poznámka právě v části „Nečeká se“, test neurčuje; kontroluje jen výskyt obou řetězců. Zdroje skládají `_sources` a `_src` z cizího modulu (cizí testový modul bez přijaté reference, zde nečten). Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-3c2c2880d4e6ce61"></a>
#### 2. Popisek „Nečeká se“ zná jiné CGM

**ID:** `SYMBOL-3c2c2880d4e6ce61` · **Funkce:** `48–49` · **Původní název:** `test_popisek_neceka_se_zna_jine_cgm`

**Příprava:** Konstanta `PATIENT_SOURCE_STATE_LABELS` z `app.policy`.

**Požadovaný assert contract:** Třetí prvek položky `not_expected` obsahuje `jiné CGM`.

**Meze:** Jen tento prvek; stránku nevykresluje. Vazba: bez CALC karty (případ kontroluje text popisku z `app.policy`, ne výpočet).

<a id="symbol-31db4cf70fa9150e"></a>
#### 3. Dva pacienti s potvrzením: bez červeného pruhu, s potvrzením

**ID:** `SYMBOL-31db4cf70fa9150e` · **Funkce:** `64–72` · **Původní název:** `test_dva_pacienti_s_potvrzenim_bez_cerveneho_pruhu_ale_s_potvrzenim`

**Příprava:** Odpověď `/overview` z fixture upravená helperem [`_overview`](#symbol-05625c58f800b986) na `review` `not_required` a `real_patients` 2; načte se `/`.

**Požadovaný assert contract:** Text neobsahuje `rozhodnutí o soukromí se musí zvážit ZNOVU` ani `role="alert" aria-label="Rozhodnutí o soukromí je nutné zvážit znovu"` a obsahuje `Rozhodnutí o soukromí potvrzeno`, `29. 9. 2026`, `O14 A` a `víc než 2`.

**Meze:** Pole potvrzení (`review_confirmed_*`) případ nenastavuje; pochází z výchozí odpovědi nebo konfigurace fixture, které se zde nečetly. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-a3996ec1ebe216df"></a>
#### 4. Třetí pacient rozsvítí pruh a řekne, co bylo potvrzeno

**ID:** `SYMBOL-a3996ec1ebe216df` · **Funkce:** `75–81` · **Původní název:** `test_treti_pacient_rozsviti_pruh_a_rekne_co_bylo_potvrzeno`

**Příprava:** Odpověď `/overview` z fixture upravená helperem [`_overview`](#symbol-05625c58f800b986) na `review` `required` a `real_patients` 3; načte se `/`.

**Požadovaný assert contract:** Text obsahuje `Přibyl další skutečný pacient nad potvrzené rozhodnutí`, `privacy.review · required · real_patients 3`, `29. 9. 2026` a `role="alert"` a neobsahuje `Rozhodnutí o soukromí potvrzeno`.

**Meze:** `role="alert"` se hledá v celé stránce, ne u pruhu soukromí. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-5cc25435873e7aad"></a>
#### 5. Jeden pacient: potvrzení se neukazuje

**ID:** `SYMBOL-5cc25435873e7aad` · **Funkce:** `84–88` · **Původní název:** `test_jeden_pacient_zadne_potvrzeni_neukazuje`

**Příprava:** Odpověď `/overview` z fixture upravená helperem [`_overview`](#symbol-05625c58f800b986) na `review` `not_required` a `real_patients` 1; načte se `/`.

**Požadovaný assert contract:** Text neobsahuje `Rozhodnutí o soukromí potvrzeno` ani `zvážit ZNOVU`.

**Meze:** Kontroluje jen nepřítomnost dvou řetězců. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-c3e5eed5d1d3fdfc"></a>
#### 6. Starší backend bez potvrzení: původní pruh

**ID:** `SYMBOL-c3e5eed5d1d3fdfc` · **Funkce:** `91–94` · **Původní název:** `test_starsi_backend_bez_potvrzeni_puvodni_pruh`

**Příprava:** Odpověď `/overview` z fixture upravená helperem [`_overview`](#symbol-05625c58f800b986) na `review` `required`, `real_patients` 2 a `confirmed` false (helper odebere tři pole potvrzení a nastaví `review_limit` 1); načte se `/`.

**Požadovaný assert contract:** Text obsahuje `Přibyl druhý skutečný pacient` a neobsahuje `nad potvrzené rozhodnutí`.

**Meze:** Červený pruh (`role="alert"`) tento případ přímo nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-t1d-dohled-2026-09-29"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_t1d_dohled_2026_09_29.py` · **Umístění:** `1–99` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: T1-D (tester 1, 29. 9. 2026), body T1-28 a T1-29 / O14 A. Importuje `PATIENT_SOURCE_STATE_LABELS` z `app.policy`, `envelope`, `patient` a `patient_ops_data` z `tests.conftest` a `_sources` a `_src` z `tests.test_ocekavane_zdroje_pacienta_2026_09_23` (cizí testový modul bez přijaté reference, zde nečten). Modulová konstanta `TESTER_DEXCOM` (pět zdrojů skládaných těmito dvěma funkcemi) nemá vlastní identitu. Konec souboru tvoří tři komentářové řádky bez kódu.

<a id="symbol-c9658dafaf25125b"></a>
#### `_patients_page`

**ID:** `SYMBOL-c9658dafaf25125b` · **Umístění:** `33–35` · **Role:** pomocná definice

Vstupy: `admin_client`, `fake_api` a zdroje. Nastaví `fake_api.patient_ops` na `envelope` s daty `patient_ops_data` jednoho pacienta `patient(sources=…)` a vrátí text stránky `/patients`. Podle výskytu jména ve zdroji ho používá 1 ze 6 případů modulu (č. 1).

<a id="symbol-05625c58f800b986"></a>
#### `_overview`

**ID:** `SYMBOL-05625c58f800b986` · **Umístění:** `54–61` · **Role:** pomocná definice

Vstupy: `admin_client`, `fake_api` a pojmenované `review`, `real_patients` a `confirmed` (výchozí true). Na místě upraví slovník `privacy` v odpovědi `/overview` z `fake_api.responses` o `review` a `real_patients`; při `confirmed` false z něj odebere `review_confirmed_for`, `review_confirmed_on` a `review_confirmed_ref` a nastaví `review_limit` 1. Vrátí text stránky `/`. Podle výskytu jména ve zdroji ho používají 4 ze 6 případů modulu (č. 3, 4, 5, 6).

## Modul 4: `test_u14_dohled_konfigurace_2026_10_18.py`

**Zdroj:** `admin-dashboard/tests/test_u14_dohled_konfigurace_2026_10_18.py`

Modul dohledu hlídá podle docstringu body F8 a F9 vydání U14 (18. 10. 2026, nálezy zkušebny U11). F8: adresa backendu, povolené hosty a Originy, veřejná adresa dohledu a cesta ke klíčům se berou z proměnných prostředí a bez nich platí výchozí hodnoty. F9: tvrzení platná jen pro produkci (potvrzené rozhodnutí o soukromí, IP allowlist v patičce) se ukazují jen z konfigurace, jinak „nenastaveno“. Případy F8 tvoří [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) přímo a jeden spouští aplikaci z [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) přes `TestClient`; případy F9 volají [`DashboardSettings.provoz_context`](../dohled/konfigurace.md#symbol-25f2bc4ddc9a3f54), čtou `deploy/redeploy.sh` jako text a vykreslují [přehled](../dohled/overview-stranka.md) buď přihlášeným klientem čistého self-hostu z vlastní fixture [`selfhost_client`](#symbol-43f7716eb15e2731), nebo sdíleným klientem fixture. Vlastní fixture [`bez_env`](#symbol-74bea9c876fe53b8) před případem odstraní proměnné prostředí `_ENV`. Příprava závisí na fixture `fake_api` a `admin_client` z `admin-dashboard/tests/conftest.py`; ten soubor nepatří do této dávky, přijatou referenci nemá a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Případy jsou synchronní, bez asynchronních testových funkcí. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-1771619ac4024730"></a>
#### 1. F8: výchozí hodnoty konfigurace

**ID:** `SYMBOL-1771619ac4024730` · **Funkce:** `51–60` · **Zmrazený rozsah (historie):** `51–58` · **Původní název:** `test_f8_vychozi_hodnoty_jsou_dnesni_2026_10_18`

**Příprava:** Fixture [`bez_env`](#symbol-74bea9c876fe53b8) bez dalšího nastavení; [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) bez argumentů.

**Požadovaný assert contract:** `backend_origin` je `http://glucobite:8765`, `allowed_hosts` `("localhost", "127.0.0.1")`, `allowed_origins` `("https://localhost:9443",)` a `public_dashboard_url` `https://localhost:9443`; [`_env_secret_dir`](../dohled/konfigurace.md#symbol-2c68fdf6f7e5cfee) i modulová hodnota `cfg.SECRET_DIR` jsou `Path("/run/secrets/glucobite-dashboard")`.

**Meze:** Název a docstring modulu mluví o „dnešních“ hodnotách jako výchozích, docstring případu (VV-D1, 29. 10. 2026) o neutrálních výchozích hodnotách, které produkce dostává v proměnných prostředí z `redeploy.sh`; test kontroluje jen uvedené literály. Jak a kdy se `cfg.SECRET_DIR` určuje, případ nedokládá. Vazba: bez CALC karty (případ kontroluje konfiguraci dohledu; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-1bab816d95e77915"></a>
#### 2. F8: proměnné prostředí přepíšou hodnoty

**ID:** `SYMBOL-1bab816d95e77915` · **Funkce:** `63–74` · **Zmrazený rozsah (historie):** `61–72` · **Původní název:** `test_f8_env_prepise_hodnoty_2026_10_18`

**Příprava:** Přes [`bez_env`](#symbol-74bea9c876fe53b8) nastaví pět proměnných na syntetické hodnoty: syntetickou adresu backendu, seznam dvou hostů s mezerami a koncovou čárkou, dva Originy, veřejnou adresu dohledu a `/run/secrets/dohled`; potom [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866).

**Požadovaný assert contract:** `backend_origin` a `public_dashboard_url` jsou zadané adresy, `allowed_hosts` je dvojice ořezaných hostů bez prázdné položky, `allowed_origins` oba Originy v zadaném pořadí a [`_env_secret_dir`](../dohled/konfigurace.md#symbol-2c68fdf6f7e5cfee) vrátí `Path("/run/secrets/dohled")`.

**Meze:** Syntetické hostitele a IP adresu stránka neopisuje. `DASHBOARD_PRIVACY_REVIEW_CONFIRMED` a `DASHBOARD_IP_ALLOWLIST` tento případ nenastavuje. Vazba: bez CALC karty (případ kontroluje konfiguraci dohledu; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-38923b3673c0e0e6"></a>
#### 3. F8: prázdná proměnná znamená výchozí hodnotu

**ID:** `SYMBOL-38923b3673c0e0e6` · **Funkce:** `78–88` · **Dekorátor:** ř. 77 · **Zmrazený rozsah (historie):** `76–86` · **Původní název:** `test_f8_prazdne_env_neni_prazdna_allowlist_2026_10_18`

**Příprava:** Parametr `prazdne` (prázdný řetězec a tři mezery); přes [`bez_env`](#symbol-74bea9c876fe53b8) se jím nastaví pět proměnných `DASHBOARD_BACKEND_ORIGIN`, `DASHBOARD_ALLOWED_HOSTS`, `DASHBOARD_ALLOWED_ORIGINS`, `DASHBOARD_PUBLIC_URL` a `DASHBOARD_SECRET_DIR`; potom [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866).

**Požadovaný assert contract:** Hodnoty se rovnají `cfg.DEFAULT_BACKEND_ORIGIN`, `cfg.DEFAULT_ALLOWED_HOSTS`, `cfg.DEFAULT_ALLOWED_ORIGINS` a `cfg.DEFAULT_PUBLIC_DASHBOARD_URL`; [`_env_secret_dir`](../dohled/konfigurace.md#symbol-2c68fdf6f7e5cfee) vrátí `Path(cfg.DEFAULT_SECRET_DIR)`.

**Meze:** Porovnává s konstantami modulu konfigurace, ne s literály. Že by prázdná allowlist dohled zavřela, uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje konfiguraci dohledu; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-74275f9107c4609d"></a>
#### 4. F8: seznam jen z čárek je výchozí

**ID:** `SYMBOL-74275f9107c4609d` · **Funkce:** `91–96` · **Zmrazený rozsah (historie):** `89–94` · **Původní název:** `test_f8_seznam_jen_z_carek_je_vychozi_2026_10_18`

**Příprava:** Přes [`bez_env`](#symbol-74bea9c876fe53b8) nastaví seznam hostů na mezery a čárky a seznam Originů na samotnou čárku; potom [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866).

**Požadovaný assert contract:** `allowed_hosts` se rovná `cfg.DEFAULT_ALLOWED_HOSTS` a `allowed_origins` se rovná `cfg.DEFAULT_ALLOWED_ORIGINS`.

**Meze:** Jen tyto dva seznamy. Vazba: bez CALC karty (případ kontroluje konfiguraci dohledu; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-2f67d2fa79fe7f3a"></a>
#### 5. F8: Origin z proměnné prostředí opravdu platí

**ID:** `SYMBOL-2f67d2fa79fe7f3a` · **Funkce:** `99–114` · **Zmrazený rozsah (historie):** `97–112` · **Původní název:** `test_f8_origin_z_env_opravdu_plati_2026_10_18`

**Příprava:** Přes [`bez_env`](#symbol-74bea9c876fe53b8) nastaví povoleného hosta `testserver` a jeden syntetický povolený Origin. `TestClient` nad [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) s `fake_api` a [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866), základní adresa `https://testserver`; načte `/login`, z formuláře vytáhne `login_csrf_token` a se syntetickými přihlašovacími údaji odešle dvakrát `POST /login` bez sledování přesměrování.

**Požadovaný assert contract:** Načtení `/login` má stav 200. Požadavek s Originem jiné syntetické adresy dohledu skončí stavem 403, požadavek s povoleným Originem stavem 303.

**Meze:** Že odmítnutý Origin odpovídá dnešní produkční adrese, uvádí jen docstring; stránka syntetické adresy neopisuje. Cíl přesměrování nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje konfiguraci dohledu; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-1288cd3cece2dde5"></a>
#### 6. F8: `redeploy.sh` připojuje klíče na výchozí cestu

**ID:** `SYMBOL-1288cd3cece2dde5` · **Funkce:** `117–120` · **Zmrazený rozsah (historie):** `115–118` · **Původní název:** `test_f8_redeploy_mountuje_klice_na_vychozi_cestu_2026_10_18`

**Příprava:** Text `deploy/redeploy.sh` čtený přes cestu `_REDEPLOY` odvozenou od souboru testu.

**Požadovaný assert contract:** Text obsahuje `CONTAINER_SECRET_DIR="…"` s hodnotou `cfg.DEFAULT_SECRET_DIR` v uvozovkách.

**Meze:** Že se proměnná ve skriptu použije jako cíl připojení, test nedokládá; hledá jen přiřazení. Vazba: bez CALC karty (případ čte zdrojový text, šablonu nebo skript, ne výpočet).

<a id="symbol-b4c6ff795a5d3bb9"></a>
#### 7. F9: bez konfigurace nic netvrdí

**ID:** `SYMBOL-b4c6ff795a5d3bb9` · **Funkce:** `125–127` · **Zmrazený rozsah (historie):** `123–125` · **Původní název:** `test_f9_bez_konfigurace_nic_netvrdi_2026_10_18`

**Příprava:** Fixture [`bez_env`](#symbol-74bea9c876fe53b8); [`DashboardSettings.provoz_context`](../dohled/konfigurace.md#symbol-25f2bc4ddc9a3f54) nad [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) bez argumentů.

**Požadovaný assert contract:** Výsledek je přesně `{"ip_allowlist_label": None, "privacy_review_confirmed": False}`.

**Meze:** Vykreslení stránky tento případ nekontroluje. Vazba: bez CALC karty (případ kontroluje konfiguraci dohledu; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-d967c6fd206bced4"></a>
#### 8. F9: konfigurace produkce

**ID:** `SYMBOL-d967c6fd206bced4` · **Funkce:** `130–136` · **Zmrazený rozsah (historie):** `128–134` · **Původní název:** `test_f9_konfigurace_produkce_2026_10_18`

**Příprava:** Přes [`bez_env`](#symbol-74bea9c876fe53b8) nastaví `DASHBOARD_PRIVACY_REVIEW_CONFIRMED` na `true` a `DASHBOARD_IP_ALLOWLIST` na `lan_vpn`, potom `DASHBOARD_IP_ALLOWLIST` na `jen VPN`; vždy [`DashboardSettings.provoz_context`](../dohled/konfigurace.md#symbol-25f2bc4ddc9a3f54) nad novým [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866).

**Požadovaný assert contract:** Napoprvé je výsledek přesně `{"ip_allowlist_label": "aktivní · LAN + VPN", "privacy_review_confirmed": True}`; napodruhé je `ip_allowlist_label` `jen VPN`.

**Meze:** Jiné zápisy hodnoty `true` netestuje. Vazba: bez CALC karty (případ kontroluje konfiguraci dohledu; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-289dfa8367956331"></a>
#### 9. F9: `redeploy.sh` zapíná tvrzení produkce

**ID:** `SYMBOL-289dfa8367956331` · **Funkce:** `139–143` · **Zmrazený rozsah (historie):** `137–141` · **Původní název:** `test_f9_redeploy_zapina_tvrzeni_produkce_2026_10_18`

**Příprava:** Text `deploy/redeploy.sh` čtený přes cestu `_REDEPLOY` odvozenou od souboru testu.

**Požadovaný assert contract:** Text obsahuje `--env DASHBOARD_PRIVACY_REVIEW_CONFIRMED=true` a `--env DASHBOARD_IP_ALLOWLIST=lan_vpn`.

**Meze:** Že majitel po nasazení vidí tentýž text jako dřív, uvádí jen docstring; test čte jen skript. Vazba: bez CALC karty (případ čte zdrojový text, šablonu nebo skript, ne výpočet).

<a id="symbol-fa21b1a9a5f5ee17"></a>
#### 10. F9: patička self-hostu „nenastaveno“

**ID:** `SYMBOL-fa21b1a9a5f5ee17` · **Funkce:** `178–181` · **Zmrazený rozsah (historie):** `176–179` · **Původní název:** `test_f9_selfhost_paticka_nenastaveno_2026_10_18`

**Příprava:** Přihlášený klient z fixture [`selfhost_client`](#symbol-43f7716eb15e2731); načte `/`.

**Požadovaný assert contract:** Text obsahuje `IP allowlist: nenastaveno` (s ikonou otazníku před „nenastaveno“) a neobsahuje `aktivní · LAN + VPN`.

**Meze:** Kontroluje výskyt v celé stránce, ne v patičce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-4bda94d08ede4e4a"></a>
#### 11. F9: soukromí self-hostu „nenastaveno“

**ID:** `SYMBOL-4bda94d08ede4e4a` · **Funkce:** `184–191` · **Původní název:** `test_f9_selfhost_soukromi_nenastaveno_2026_10_18`

**Příprava:** Přihlášený klient z [`selfhost_client`](#symbol-43f7716eb15e2731); [`_privacy`](#symbol-1deb7e109649f17b) nastaví `review` `not_required` a `real_patients` 2; načte `/`.

**Požadovaný assert contract:** Text neobsahuje `Rozhodnutí o soukromí potvrzeno`, `bylo rozhodnutí potvrzeno` ani `29. 9. 2026` a obsahuje `Potvrzení rozhodnutí o soukromí: nenastaveno` a `Potvrzení rozhodnutí o soukromí pro víc pacientů: nenastaveno.`.

**Meze:** Dřívější znění textu (podle komentáře RUN9c) netestuje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-cc542bb94f65e40c"></a>
#### 12. F9: červený pruh na self-hostu zůstává

**ID:** `SYMBOL-cc542bb94f65e40c` · **Funkce:** `194–201` · **Zmrazený rozsah (historie):** `192–199` · **Původní název:** `test_f9_selfhost_cerveny_pruh_zustava_2026_10_18`

**Příprava:** Přihlášený klient z [`selfhost_client`](#symbol-43f7716eb15e2731); [`_privacy`](#symbol-1deb7e109649f17b) nastaví `review` `required` a `real_patients` 3; načte `/`.

**Požadovaný assert contract:** Text obsahuje `role="alert" aria-label="Rozhodnutí o soukromí je nutné zvážit znovu"` a `Přibyl další skutečný pacient — rozhodnutí o soukromí se musí zvážit ZNOVU` a neobsahuje `nad potvrzené rozhodnutí` ani `29. 9. 2026`.

**Meze:** Že pojistku konfigurace nikdy nevypne, dokládá jen pro tuto konfiguraci. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-e358087149f6777d"></a>
#### 13. F9: produkce vidí totéž co dřív

**ID:** `SYMBOL-e358087149f6777d` · **Funkce:** `204–213` · **Původní název:** `test_f9_produkce_vidi_totez_co_driv_2026_10_18`

**Příprava:** Sdílený klient fixture `admin_client`; [`_privacy`](#symbol-1deb7e109649f17b) nastaví `review` `not_required` a `real_patients` 2; načte `/`.

**Požadovaný assert contract:** Text obsahuje `IP allowlist: aktivní · LAN + VPN`, `Rozhodnutí o soukromí potvrzeno`, `29. 9. 2026 bylo rozhodnutí potvrzeno pro 2 skutečné pacienty` a `pruh se vrátí u 3. pacienta` a neobsahuje `nenastaveno`.

**Meze:** Že sdílený klient má konfiguraci produkce, uvádí jen docstring. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-u14-dohled-konfigurace-2026-10-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_u14_dohled_konfigurace_2026_10_18.py` · **Umístění:** `1–218` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: U14 / F8 a F9 (18. 10. 2026, nálezy zkušebny U11). Importuje `re`, `pytest`, `TestClient` z `fastapi.testclient`, `app.config` jako `cfg`, `DashboardSettings` a `create_app`. Konstanty `_ENV` (sedm jmen proměnných prostředí) a `_REDEPLOY` (cesta k `deploy/redeploy.sh`) nemají vlastní identitu. Věta docstringu, co proti kódu před U14 padá, je tvrzení autora testu. Konec souboru tvoří tři komentářové řádky bez kódu.

<a id="symbol-74bea9c876fe53b8"></a>
#### `bez_env`

**ID:** `SYMBOL-74bea9c876fe53b8` · **Umístění:** `43–46` · **Role:** pomocná definice

Fixture s výchozím rozsahem `function` (dekorátor `pytest.fixture`): přes vestavěnou fixture `monkeypatch` odstraní sedm proměnných prostředí `_ENV` (chybějící nevadí) a vrátí `monkeypatch`, přes který případy proměnné nastavují. Jménem nebo přes `usefixtures` ji žádá 7 z 13 případů modulu (č. 1, 2, 3, 4, 5, 7, 8). Jménem ji žádá také fixture [`selfhost_client`](#symbol-43f7716eb15e2731).

<a id="symbol-64c500c7308bdfa4"></a>
#### `_prihlasit`

**ID:** `SYMBOL-64c500c7308bdfa4` · **Umístění:** `146–159` · **Zmrazený rozsah (historie):** `144–157` · **Role:** pomocná definice

Vstupy: nastavení a `fake_api`. Vytvoří `TestClient` nad [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) se základní adresou `https://testserver` a ručně vstoupí do jeho kontextu. Načte `/login`, z formuláře vytáhne `login_csrf_token` a odešle `POST /login` se syntetickými přihlašovacími údaji a Originem `https://testserver` bez sledování přesměrování; ověří stav 303 a vrátí přihlášeného klienta. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho helper [`selfhost_client`](#symbol-43f7716eb15e2731).

<a id="symbol-43f7716eb15e2731"></a>
#### `selfhost_client`

**ID:** `SYMBOL-43f7716eb15e2731` · **Umístění:** `163–168` · **Zmrazený rozsah (historie):** `161–166` · **Role:** pomocná definice

Fixture s výchozím rozsahem `function`, která jménem žádá [`bez_env`](#symbol-74bea9c876fe53b8) a `fake_api`. Přes [`_prihlasit`](#symbol-64c500c7308bdfa4) přihlásí klienta s [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) jen s hostem `testserver` a Originem `https://testserver`, vydá ho případu a po něm zavolá `client.__exit__`. Podle docstringu čistý self-host bez tvrzení produkce. Jménem nebo přes `usefixtures` ji žádají 3 z 13 případů modulu (č. 10, 11, 12).

<a id="symbol-1deb7e109649f17b"></a>
#### `_privacy`

**ID:** `SYMBOL-1deb7e109649f17b` · **Umístění:** `171–175` · **Zmrazený rozsah (historie):** `169–173` · **Role:** pomocná definice

Vstupy: `fake_api` a pojmenované změny. Na místě doplní slovník `privacy` v odpovědi `/overview` z `fake_api.responses` o změny a nastaví `accounts` na dva účty, oba aktivní (podle komentáře kvůli kartě skutečných pacientů v sekci Uživatelé). Nic nevrací. Podle výskytu jména ve zdroji ho používají 3 z 13 případů modulu (č. 11, 12, 13).

## Modul 5: `test_u14_matice_2026_10_18.py`

**Zdroj:** `admin-dashboard/tests/test_u14_matice_2026_10_18.py`

Modul dohledu hlídá podle docstringu matici verzí vydání U14 (18. 10. 2026 večer, zbytky ze zkušebny, rozhodnutí majitele E1–E7): APK 1.33.0 je nejnovější a ✅, APK 1.32.0 je jen starší (K-U11-1 je v ní opravená), všechna APK pod 1.32.0 nesou známou závadu K-U11-1 s doporučením 1.33.0 a backend 1.42.0 má řádek ✅. Případy čtou slovníky a konstanty [matice verzí](../dohled/matice-verzi.md) z `app.versions` a volají [`app_update_verdict`](../dohled/verze.md#symbol-e9131e4be46249d6); produkční `app/versions.py` se zde nečetl, hodnoty konstant `CURRENT_APP_VERSION`, `BACKEND_VERSION_EXPECTED` a `DASHBOARD_VERSION` proto stránka neuvádí. Verze porovnává helper [`_v`](#symbol-0328d46cdf58ab7e) jako n-tice celých čísel; podmíněné asserty platí jen při současné verzi APK přesně 1.33.0. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá; ten soubor se v tomto balíku nečetl, takže případné automatické fixture z něj tento popis nezná. Případy jsou synchronní, bez asynchronních testových funkcí.

### Dohledatelné test cases

<a id="symbol-776335180a21a58b"></a>
#### 1. APK 1.33.0: řádek matice a současná verze aspoň 1.33.0

**ID:** `SYMBOL-776335180a21a58b` · **Funkce:** `29–39` · **Původní název:** `test_apk_1_33_0_je_aktualni_2026_10_18`

**Příprava:** Konstanta `CURRENT_APP_VERSION` a řádek `APP_COMPATIBILITY["1.33.0"]`; porovnání přes [`_v`](#symbol-0328d46cdf58ab7e).

**Požadovaný assert contract:** Současná verze APK je aspoň 1.33.0. Je-li přesně `1.33.0`, má řádek verdikt `VERDICT_OK` a `prestava_fungovat` `nic`. `note` obsahuje deset řetězců: `U14`, `vykají`, `Texty alarmů`, `15 min`, `Je to tatáž dávka`, `nic se nesloučí samo`, `HbA1c`, `kontrast`, `beze změny` a `≥ 1.36.0`. [`app_update_verdict`](../dohled/verze.md#symbol-e9131e4be46249d6) pro `1.33.0+47` proti `1.33.0` vrátí `needs_update` False.

**Meze:** Při jiné současné verzi se podmíněné asserty neuplatní. Že výpočet dávky zůstal beze změny, test nedokládá; hledá jen text poznámky. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-a633ea8799bdea7d"></a>
#### 2. APK 1.32.0: starší, chybí U14

**ID:** `SYMBOL-a633ea8799bdea7d` · **Funkce:** `42–58` · **Původní název:** `test_apk_1_32_0_starsi_chybi_u14_2026_10_18`

**Příprava:** Řádek `APP_COMPATIBILITY["1.32.0"]`.

**Požadovaný assert contract:** Verdikt je `VERDICT_OLDER_OK` nebo `VERDICT_KNOWN_ISSUE`; při současné verzi přesně `1.33.0` přesně `VERDICT_OLDER_OK` a `note` bez `Známá závada`. `prestava_fungovat` obsahuje devět řetězců: `U14`, `vykání v notifikacích`, `texty alarmů`, `à 15 min`, `Je to tatáž dávka`, `HbA1c`, `kontakt ze serveru`, `kontrast` a `výpočet dávky, IOB a alarmy fungují`. `note` obsahuje `**1.33.0**` a `K-U11-1`. [`app_update_verdict`](../dohled/verze.md#symbol-e9131e4be46249d6) pro `1.32.0+46` proti `1.33.0` vrátí verdikt `needs_update`.

**Meze:** Podle komentáře smí pozdější vydání verdikt jen zpřísnit, proto je přípustná i známá závada. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-fe6d2777959971c2"></a>
#### 3. Řádky 1.12.0 až 1.9.0 jsou známá závada

**ID:** `SYMBOL-fe6d2777959971c2` · **Funkce:** `67–76` · **Původní název:** `test_d2_radky_1_12_0_az_1_9_0_jsou_znama_zavada_2026_10_18`

**Příprava:** Řádky matice pro pět verzí `1.12.0`, `1.11.0`, `1.10.0`, `1.9.1` a `1.9.0`; konstanta `_DUVOD_K_U11_1`.

**Požadovaný assert contract:** U všech pěti je verdikt `VERDICT_KNOWN_ISSUE`, `note` obsahuje větu `_DUVOD_K_U11_1` (služba na pozadí neběží, alarmy na pozadí jen asi po 15 min, aktualizace na 1.32.0) a [`app_update_verdict`](../dohled/verze.md#symbol-e9131e4be46249d6) pro verzi s `+1` proti `1.33.0` vrátí `needs_update` True. `note` řádku 1.12.0 obsahuje `hc_permissions_granted` a řádku 1.9.0 `Nula kroků`.

**Meze:** Podle docstringu jde o nekonzistenci D2 z kontroly U12; test kontroluje jen pět vyjmenovaných řádků. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-8d4b43a3905c7f89"></a>
#### 4. Všechna APK pod 1.32.0: známá závada a doporučení 1.33.0

**ID:** `SYMBOL-8d4b43a3905c7f89` · **Funkce:** `79–89` · **Původní název:** `test_vsechna_apk_pod_1_32_0_znama_zavada_a_doporuceni_1_33_0_2026_10_18`

**Příprava:** Verze matice APK menší než 1.32.0 podle [`_v`](#symbol-0328d46cdf58ab7e); řádky s verdiktem `VERDICT_OK`.

**Požadovaný assert contract:** Verzí pod 1.32.0 je přesně 45 (podle komentáře 40 z U12 / D2 A a pět řádků 1.12.0 až 1.9.0); u každé je verdikt `VERDICT_KNOWN_ISSUE` a `note` obsahuje `_DUVOD_K_U11_1` a `doporučeno APK **1.33.0**`. Aspoň jeden řádek má `VERDICT_OK` a každý takový má verzi aspoň 1.33.0.

**Meze:** Pevný počet 45 se rozbije přidáním nebo odebráním starého řádku matice. Řádky od 1.32.0 výš kromě verdiktu ✅ nekontroluje. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-5ea101cb6b4368f4"></a>
#### 5. Backend 1.42.0

**ID:** `SYMBOL-5ea101cb6b4368f4` · **Funkce:** `92–99` · **Původní název:** `test_backend_1_42_0_2026_10_18`

**Příprava:** Konstanta `BACKEND_VERSION_EXPECTED` a řádky `BACKEND_COMPATIBILITY`; porovnání přes [`_v`](#symbol-0328d46cdf58ab7e).

**Požadovaný assert contract:** Očekávaný backend je aspoň 1.42.0; řádek `1.42.0` má verdikt `VERDICT_OK` a `note` obsahuje `1.33.0` a `beze změny`; řádek `1.41.0` má verdikt `VERDICT_OK`.

**Meze:** Novější řádky backendu nekontroluje. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-5699f23b2a3e7ec6"></a>
#### 6. Dohled 1.17.0

**ID:** `SYMBOL-5699f23b2a3e7ec6` · **Funkce:** `102–103` · **Původní název:** `test_dohled_1_17_0_2026_10_18`

**Příprava:** Konstanta `DASHBOARD_VERSION`; porovnání přes [`_v`](#symbol-0328d46cdf58ab7e).

**Požadovaný assert contract:** Verze dohledu je aspoň 1.17.0.

**Meze:** Jen dolní mez. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-u14-matice-2026-10-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_u14_matice_2026_10_18.py` · **Umístění:** `1–108` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: vydání U14 (18. 10. 2026 večer), matice dohled 1.17.0, APK 1.33.0+47 a backend 1.42.0 a seznam hlídaných bodů. Importuje `app.versions` jako `v` a z něj `APP_COMPATIBILITY`, `BACKEND_COMPATIBILITY` a `app_update_verdict`. Konstanta `_DUVOD_K_U11_1` nemá vlastní identitu. Věta, že proti kódu před U14 testy modulu padají, je tvrzení autora testu. Konec souboru tvoří tři komentářové řádky bez kódu.

<a id="symbol-0328d46cdf58ab7e"></a>
#### `_v`

**ID:** `SYMBOL-0328d46cdf58ab7e` · **Umístění:** `25–26` · **Role:** pomocná definice

Vstup: text verze. Rozdělí ho podle teček a vrátí n-tici celých čísel; nečíselná část vyvolá výjimku `int`. Podle výskytu jména ve zdroji ho používají 4 ze 6 případů modulu (č. 1, 4, 5, 6).

## Modul 6: `test_u15_matice_2026_10_19.py`

**Zdroj:** `admin-dashboard/tests/test_u15_matice_2026_10_19.py`

Modul dohledu hlídá podle docstringu matici verzí vydání U15 (19. 10. 2026, „rizika a drobnosti“): APK 1.34.0 je nejnovější a ✅ (K-U10-1, čárka v notifikacích, tlačítka bez rodu), APK 1.33.0 je jen starší s doporučením 1.34.0 a backend 1.43.0 má řádek ✅ vedle 1.42.0. Případy čtou slovníky a konstanty [matice verzí](../dohled/matice-verzi.md) z `app.versions` a volají [`app_update_verdict`](../dohled/verze.md#symbol-e9131e4be46249d6); produkční `app/versions.py` se zde nečetl, hodnoty konstant proto stránka neuvádí. Verze porovnává helper [`_v`](#symbol-6cea33efa8b53434) (shodný s helperem modulu 5, vlastní identita); podmíněné asserty platí jen při současné verzi APK přesně 1.34.0. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá; ten soubor se v tomto balíku nečetl, takže případné automatické fixture z něj tento popis nezná. Případy jsou synchronní, bez asynchronních testových funkcí.

### Dohledatelné test cases

<a id="symbol-398846324675bbb4"></a>
#### 1. APK 1.34.0: řádek matice a současná verze aspoň 1.34.0

**ID:** `SYMBOL-398846324675bbb4` · **Funkce:** `26–35` · **Původní název:** `test_apk_1_34_0_je_aktualni_2026_10_19`

**Příprava:** Konstanta `CURRENT_APP_VERSION` a řádek `APP_COMPATIBILITY["1.34.0"]`; porovnání přes [`_v`](#symbol-6cea33efa8b53434).

**Požadovaný assert contract:** Současná verze APK je aspoň 1.34.0. Je-li přesně `1.34.0`, má řádek verdikt `VERDICT_OK` a `prestava_fungovat` `nic`. `note` obsahuje šest řetězců: `K-U10-1`, `Hypo`, `K-U14-2`, `U3`, `beze změny` a `≥ 1.36.0`. [`app_update_verdict`](../dohled/verze.md#symbol-e9131e4be46249d6) pro `1.34.0+48` proti `1.34.0` vrátí `needs_update` False.

**Meze:** Při jiné současné verzi se podmíněné asserty neuplatní. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-6e643dcd15b98b50"></a>
#### 2. APK 1.33.0: starší, chybí U15

**ID:** `SYMBOL-6e643dcd15b98b50` · **Funkce:** `38–51` · **Původní název:** `test_apk_1_33_0_starsi_chybi_u15_2026_10_19`

**Příprava:** Řádek `APP_COMPATIBILITY["1.33.0"]`.

**Požadovaný assert contract:** Verdikt je `VERDICT_OLDER_OK` nebo `VERDICT_KNOWN_ISSUE`; při současné verzi přesně `1.34.0` přesně `VERDICT_OLDER_OK` a `note` bez `Známá závada`. `prestava_fungovat` obsahuje pět řetězců: `U15`, `K-U10-1`, `čárky`, `rodové` a `výpočet dávky, IOB a alarmy fungují`. `note` obsahuje `**1.34.0**` a `Je to tatáž dávka` (podle komentáře původní popis U14). [`app_update_verdict`](../dohled/verze.md#symbol-e9131e4be46249d6) pro `1.33.0+47` proti `1.34.0` vrátí verdikt `needs_update`.

**Meze:** Že výpočet dávky, IOB a alarmy fungují, test nedokládá; hledá jen text. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-2331a2d4e248c70f"></a>
#### 3. Backend 1.43.0

**ID:** `SYMBOL-2331a2d4e248c70f` · **Funkce:** `54–60` · **Původní název:** `test_backend_1_43_0_2026_10_19`

**Příprava:** Konstanta `BACKEND_VERSION_EXPECTED` a řádky `BACKEND_COMPATIBILITY`; porovnání přes [`_v`](#symbol-6cea33efa8b53434).

**Požadovaný assert contract:** Očekávaný backend je aspoň 1.43.0; řádek `1.43.0` má verdikt `VERDICT_OK` a `note` obsahuje `1.34.0` a `beze změny`; řádek `1.42.0` má verdikt `VERDICT_OK`.

**Meze:** Novější řádky backendu nekontroluje. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-14e94f57bf6bf5b7"></a>
#### 4. Dohled 1.17.1

**ID:** `SYMBOL-14e94f57bf6bf5b7` · **Funkce:** `63–64` · **Původní název:** `test_dohled_1_17_1_2026_10_19`

**Příprava:** Konstanta `DASHBOARD_VERSION`; porovnání přes [`_v`](#symbol-6cea33efa8b53434).

**Požadovaný assert contract:** Verze dohledu je aspoň 1.17.1.

**Meze:** Jen dolní mez. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-u15-matice-2026-10-19"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_u15_matice_2026_10_19.py` · **Umístění:** `1–64` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: vydání U15 (19. 10. 2026), matice dohled 1.17.1, APK 1.34.0+48 a backend 1.43.0 a seznam hlídaných bodů. Importuje `app.versions` jako `v` a z něj `APP_COMPATIBILITY`, `BACKEND_COMPATIBILITY` a `app_update_verdict`. Věta, že proti kódu před U15 testy modulu padají, je tvrzení autora testu. Soubor končí posledním případem bez závěrečných komentářů.

<a id="symbol-6cea33efa8b53434"></a>
#### `_v`

**ID:** `SYMBOL-6cea33efa8b53434` · **Umístění:** `22–23` · **Role:** pomocná definice

Vstup: text verze. Rozdělí ho podle teček a vrátí n-tici celých čísel; nečíselná část vyvolá výjimku `int`. Podle výskytu jména ve zdroji ho používají 3 ze 4 případů modulu (č. 1, 3, 4).

## Modul 7: `test_u7_potraviny_2026_10_15.py`

**Zdroj:** `admin-dashboard/tests/test_u7_potraviny_2026_10_15.py`

Modul dohledu hlídá podle docstringu stránku „Potraviny: co lidé nenajdou“ (U7-7, 15. 10. 2026): dvě tabulky top 20 (EAN s odkazem na Open Food Facts a textové dotazy), prázdná data jako „zatím nic“, chyba backendu jako „nenačetlo se“ místo prázdné tabulky (DK11), odkaz v navigaci a auditní sekce. Čtyři případy čtou [stránku potravin](../dohled/potraviny-stranka.md) a [stránku systému](../dohled/system-stranka.md) testovacím klientem; tři případy volají [`DashboardApiClient.get_foods_not_found`](../dohled/api-klient.md#symbol-918d99c5fa6cc085) skutečného klienta nad náhradním transportem [`_Transport`](#symbol-c96d3f2672bcc579). Odpověď backendu skládá helper [`_data`](#symbol-bbcd8514e7d6a36c) a obal `envelope` z modulu `conftest`. Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`; ten soubor nepatří do této dávky, přijatou referenci nemá a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Případy jsou synchronní, bez asynchronních testových funkcí.

### Dohledatelné test cases

<a id="symbol-d52e0b9456bc9232"></a>
#### 1. Stránka ukáže obě tabulky s odkazem na Open Food Facts

**ID:** `SYMBOL-d52e0b9456bc9232` · **Funkce:** `42–53` · **Původní název:** `test_stranka_ukaze_obe_tabulky_s_odkazem_na_off_2026_10_15`

**Příprava:** Odpověď `/foods/not-found` nastavená na `envelope` s daty z [`_data`](#symbol-bbcd8514e7d6a36c); načte se `/foods`.

**Požadovaný assert contract:** Stav je 200. Text obsahuje `Potraviny: co lidé nenajdou`, atribut `id` s hodnotou `foods-sken` i s hodnotou `foods-hledani`, odkaz `href` na `https://world.openfoodfacts.org/product/` se syntetickým EAN `EAN_A`, `knedlík houskový`, `<th scope="col" class="muted">OFF neodpověděl</th>`, `2026-10-02` a `2026-10-14`. Záznam volání `fake_api.get_calls` obsahuje dvojici `("/foods/not-found", 20)`.

**Meze:** Pořadí sloupců a řádků tabulek nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-9ad9a781f2231c43"></a>
#### 2. Prázdná data říkají „Zatím nic“

**ID:** `SYMBOL-9ad9a781f2231c43` · **Funkce:** `56–60` · **Původní název:** `test_prazdna_data_rikaji_zatim_nic_2026_10_15`

**Příprava:** Bez úpravy odpovědi; načte se `/foods` s výchozí odpovědí fixture.

**Požadovaný assert contract:** Stav je 200, `<h3>Zatím nic</h3>` je v textu přesně dvakrát a text nemá atribut `id` s hodnotou `foods-sken`.

**Meze:** Že je výchozí odpověď fixture pro `/foods/not-found` prázdná, případ předpokládá; obsah fixture se zde nečetl. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-99cbab4a427060db"></a>
#### 3. Chyba backendu říká „nenačetlo se“, ne prázdno

**ID:** `SYMBOL-99cbab4a427060db` · **Funkce:** `63–68` · **Původní název:** `test_chyba_backendu_rika_nenacetlo_se_ne_prazdno_2026_10_15`

**Příprava:** Odpověď `/foods/not-found` nastavená na [`DashboardApiClient._unknown_envelope`](../dohled/api-klient.md#symbol-fca3072978e96777) s důvodem `source_unavailable`; načte se `/foods`.

**Požadovaný assert contract:** Stav je 200, text obsahuje `Přehled se nenačetl` a neobsahuje `Zatím nic` ani atribut `id` s hodnotou `foods-sken`.

**Meze:** Jen jeden důvod nedostupnosti. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-104265c2d51dc577"></a>
#### 4. Odkaz v navigaci a auditní sekce

**ID:** `SYMBOL-104265c2d51dc577` · **Funkce:** `71–79` · **Původní název:** `test_odkaz_v_navigaci_a_audit_sekce_2026_10_15`

**Příprava:** Načte se `/system`, potom `/foods`; konstanta `ALLOWED_AUDIT_SECTIONS` se importuje uvnitř případu z `app.api_client`.

**Požadovaný assert contract:** Text `/system` obsahuje atribut `href` s cestou `/foods` a `>Potraviny</a>`. Mezi auditními payloady `fake_api.audit_payloads` je záznam s `action` `admin_dashboard.view` a `section` `foods`; `foods` je v `ALLOWED_AUDIT_SECTIONS`.

**Meze:** Že auditní záznam vznikl právě načtením `/foods`, a ne dřívějším požadavkem, test nerozliší. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-1390ff525b0a688c"></a>
#### 5. Klient volá správnou cestu a pustí platný tvar

**ID:** `SYMBOL-1390ff525b0a688c` · **Funkce:** `99–103` · **Původní název:** `test_klient_vola_spravnou_cestu_a_pusti_platny_tvar_2026_10_15`

**Příprava:** Klient a transport z [`_klient`](#symbol-407b2e110617db3d) s tělem `envelope` nad daty z [`_data`](#symbol-bbcd8514e7d6a36c); [`DashboardApiClient.get_foods_not_found`](../dohled/api-klient.md#symbol-918d99c5fa6cc085) se syntetickým tokenem.

**Požadovaný assert contract:** `state` je `ok` a první položka `sken` má `ean` `EAN_A`; transport zaznamenal jedinou URL, a to cestu `/api/internal/admin-dashboard/v1/foods/not-found?top=20` na syntetické adrese backendu.

**Meze:** Hlavičky ani metodu požadavku nekontroluje. Vazba: bez CALC karty (případ kontroluje síto API klienta; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-9703681323be1b23"></a>
#### 6. Klient je fail-closed na cizí tvar a e-mail

**ID:** `SYMBOL-9703681323be1b23` · **Funkce:** `106–121` · **Původní název:** `test_klient_fail_closed_na_cizi_tvar_a_email_2026_10_15`

**Příprava:** Pět variant dat z [`_data`](#symbol-bbcd8514e7d6a36c): textový dotaz ve tvaru syntetického e-mailu, položka skenu s navíc `user_id`, EAN `abc`, `pocet` 1.5 a data s cizím klíčem `kdo`. Každá varianta jde přes nového klienta z [`_klient`](#symbol-407b2e110617db3d) a [`DashboardApiClient.get_foods_not_found`](../dohled/api-klient.md#symbol-918d99c5fa6cc085).

**Požadovaný assert contract:** U každé varianty je `state` `unknown` a `data` `None`.

**Meze:** Položky prvních čtyř variant nemají pole `pocet_off_odpovedel`, které výchozí položky [`_data`](#symbol-bbcd8514e7d6a36c) mají; zda klient odmítne kvůli jmenované vadě, nebo už kvůli chybějícímu poli, test nerozliší. Vazba: bez CALC karty (případ kontroluje síto API klienta; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-98e7ac74b04f0d38"></a>
#### 7. Klient nepošle nesmyslný `top`

**ID:** `SYMBOL-98e7ac74b04f0d38` · **Funkce:** `124–128` · **Původní název:** `test_klient_neposle_nesmyslny_top_2026_10_15`

**Příprava:** Klient a transport z [`_klient`](#symbol-407b2e110617db3d) s platným tělem z [`_data`](#symbol-bbcd8514e7d6a36c); [`DashboardApiClient.get_foods_not_found`](../dohled/api-klient.md#symbol-918d99c5fa6cc085) s `top` 0 a 500.

**Požadovaný assert contract:** Oba výsledky mají `state` `unknown` a transport nezaznamenal žádnou URL.

**Meze:** Mezní hodnoty povoleného rozsahu `top` netestuje. Vazba: bez CALC karty (případ kontroluje síto API klienta; žádná výpočetní karta volané funkce neeviduje).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-u7-potraviny-2026-10-15"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_u7_potraviny_2026_10_15.py` · **Umístění:** `1–128` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: U7-7 (15. 10. 2026), BACKLOG „Zbytky B8“ bod 2. Importuje `Message` z `email.message`, `json`, `DashboardApiClient` a `TransportResponse` z `app.api_client` a `envelope` z modulu `conftest` (import bez balíčku `tests`). Konstanta `EAN_A` (syntetický EAN) nemá vlastní identitu. Věta, že proti kódu před U7-7 padá 7 ze 7 případů, je tvrzení autora testu. Soubor končí posledním případem bez závěrečných komentářů.

<a id="symbol-bbcd8514e7d6a36c"></a>
#### `_data`

**ID:** `SYMBOL-bbcd8514e7d6a36c` · **Umístění:** `23–39` · **Role:** pomocná definice

Vstupy: volitelné seznamy `sken` a `hledani`. Vrátí data přehledu potravin od 1. 10. 2026: celkové a nenalezené počty, jednu položku skenu se syntetickým EAN `EAN_A` (3 výskyty, z toho jednou bez odpovědi Open Food Facts, od 2. do 14. 10.), jeden textový dotaz `knedlík houskový`, strop 2000 položek a poznámku. Předaný seznam, i prázdný, nahradí výchozí. Podle výskytu jména ve zdroji ho používají 4 ze 7 případů modulu (č. 1, 5, 6, 7).

<a id="symbol-c96d3f2672bcc579"></a>
#### `_Transport`

**ID:** `SYMBOL-c96d3f2672bcc579` · **Umístění:** `84–91` · **Role:** pomocná definice

Náhradní transport pro [`DashboardApiClient`](../dohled/api-klient.md#symbol-91a7fceaf1f1edc6): konstruktor [`_Transport.__init__`](#symbol-729dcee20efa5ca6) uloží tělo odpovědi, metoda [`_Transport.request`](#symbol-8c49fd4bee68654a) zaznamená URL a vrátí odpověď 200 s tímto tělem. Podle výskytu jména ve zdroji ho žádný ze 7 případů modulu nevolá přímo; používá ho helper [`_klient`](#symbol-407b2e110617db3d).

<a id="symbol-729dcee20efa5ca6"></a>
#### `_Transport.__init__` (metoda)

**ID:** `SYMBOL-729dcee20efa5ca6` · **Umístění:** `85–87` · **Role:** pomocná definice · **Vlastník:** [`_Transport`](#symbol-c96d3f2672bcc579)

Uloží předané tělo do atributu `telo` a založí prázdný seznam `urls`.

<a id="symbol-8c49fd4bee68654a"></a>
#### `_Transport.request` (metoda)

**ID:** `SYMBOL-8c49fd4bee68654a` · **Umístění:** `89–91` · **Role:** pomocná definice · **Vlastník:** [`_Transport`](#symbol-c96d3f2672bcc579)

Signatura transportu (metoda, URL a pojmenované `headers`, `body` a `timeout`): URL připojí do `urls` a vrátí [`TransportResponse`](../dohled/api-klient.md#symbol-5a8bc8f5f86a3655) se stavem 200, prázdnými hlavičkami `Message` a tělem převedeným na JSON v bajtech; ostatní argumenty ignoruje.

<a id="symbol-407b2e110617db3d"></a>
#### `_klient`

**ID:** `SYMBOL-407b2e110617db3d` · **Umístění:** `94–96` · **Role:** pomocná definice

Vstup: tělo odpovědi. Vytvoří [`_Transport`](#symbol-c96d3f2672bcc579) a [`DashboardApiClient`](../dohled/api-klient.md#symbol-91a7fceaf1f1edc6) se syntetickou adresou backendu, syntetickým servisním klíčem a tímto transportem; vrátí dvojici klient a transport. Podle výskytu jména ve zdroji ho používají 3 ze 7 případů modulu (č. 5, 6, 7).

## Modul 8: `test_v5z2_nas_bez_velikosti_2026_09_26.py`

**Zdroj:** `admin-dashboard/tests/test_v5z2_nas_bez_velikosti_2026_09_26.py`

Modul dohledu hlídá podle docstringu bod V5-Z2 (V5-D K předání): karta kopie záloh na NAS na [stránce systému](../dohled/system-stranka.md) nespadne, když potvrzenka `nas_copy_status.json` nemá `model_registry_bytes` nebo `uploads_bytes`, a chybějící údaj ukáže jako „neznámo“, ne jako 0 B (DK11). Stránku skládá cizí helper `_stranka` nad potvrzenkami z `_cerstvy`, oba z `tests.test_nas_copy_status_2026_09_02` (cizí testový modul bez přijaté reference, zde nečten); vlastní helper [`_karta`](#symbol-ea6e73bf0d75bb65) z ní vyřízne kartu kopie na NAS. Velikosti jsou v bajtech a jejich násobcích (B, MB). Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá; ten soubor se v tomto balíku nečetl, takže případné automatické fixture z něj tento popis nezná. Případy žádají vestavěnou fixture `tmp_path`. Případy jsou synchronní, bez asynchronních testových funkcí.

### Dohledatelné test cases

<a id="symbol-602683f817fa8de1"></a>
#### 1. Bez `model_registry_bytes` ukáže karta „neznámo“

**ID:** `SYMBOL-602683f817fa8de1` · **Funkce:** `19–24` · **Původní název:** `test_potvrzenka_bez_model_registry_nespadne`

**Příprava:** Potvrzenka kopie na NAS z cizího helperu `_cerstvy` bez klíče `model_registry_bytes`; karta z [`_karta`](#symbol-ea6e73bf0d75bb65) nad stránkou, kterou složí cizí helper `_stranka` z `tmp_path`, této potvrzenky a čerstvé hlavní zálohy z `_cerstvy`.

**Požadovaný assert contract:** Karta obsahuje `model-registry neznámo` a `DB 10.3 MB`.

**Meze:** Stav odpovědi případ sám nekontroluje; že se stránka dřív nevykreslila (chyba 500), uvádí jen docstring. Velikost databáze dodává cizí helper. Vazba: bez CALC karty (případ kontroluje zobrazení velikostí na kartě; stav potvrzenky nekontroluje a cizí helper, který stránku skládá, se zde nečetl).

<a id="symbol-59c8b3a445580e34"></a>
#### 2. Bez `uploads_bytes` ukáže karta „neznámo“

**ID:** `SYMBOL-59c8b3a445580e34` · **Funkce:** `27–31` · **Původní název:** `test_potvrzenka_bez_uploadu_nespadne`

**Příprava:** Potvrzenka kopie na NAS z cizího helperu `_cerstvy` bez klíče `uploads_bytes`; karta z [`_karta`](#symbol-ea6e73bf0d75bb65) nad stránkou, kterou složí cizí helper `_stranka` z `tmp_path`, této potvrzenky a čerstvé hlavní zálohy z `_cerstvy`.

**Požadovaný assert contract:** Karta obsahuje `uploady neznámo`.

**Meze:** Ostatní údaje karty nekontroluje. Vazba: bez CALC karty (případ kontroluje zobrazení velikostí na kartě; stav potvrzenky nekontroluje a cizí helper, který stránku skládá, se zde nečetl).

<a id="symbol-e8138083cdc331bf"></a>
#### 3. Nula u `model_registry_bytes` zůstává nulou

**ID:** `SYMBOL-e8138083cdc331bf` · **Funkce:** `34–39` · **Původní název:** `test_nula_model_registry_zustava_nula`

**Příprava:** Potvrzenka kopie na NAS z cizího helperu `_cerstvy` s `model_registry_bytes` 0; karta z [`_karta`](#symbol-ea6e73bf0d75bb65) nad stránkou, kterou složí cizí helper `_stranka` z `tmp_path`, této potvrzenky a čerstvé hlavní zálohy z `_cerstvy`.

**Požadovaný assert contract:** Karta obsahuje `model-registry 0 Bytes`.

**Meze:** Že nula znamená neběžící Model A shadow, uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje zobrazení velikostí na kartě; stav potvrzenky nekontroluje a cizí helper, který stránku skládá, se zde nečetl).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-v5z2-nas-bez-velikosti-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_v5z2_nas_bez_velikosti_2026_09_26.py` · **Umístění:** `1–39` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V5-Z2 (V5-D K předání), dřívější pád celé stránky `/system` kvůli jednomu chybějícímu číslu a pravidlo DK11. Importuje `_cerstvy` a `_stranka` z `tests.test_nas_copy_status_2026_09_02` (cizí testový modul bez přijaté reference, zde nečten). Soubor končí posledním případem bez závěrečných komentářů.

<a id="symbol-ea6e73bf0d75bb65"></a>
#### `_karta`

**ID:** `SYMBOL-ea6e73bf0d75bb65` · **Umístění:** `13–16` · **Role:** pomocná definice

Vstup: HTML stránky. Vrátí úsek mezi `aria-label="Kopie záloh na NAS"` a `aria-label="Záloha celého serveru"`; chybí-li první značka, skončí výjimkou `IndexError`, chybí-li druhá, vrátí zbytek stránky. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

## Modul 9: `test_v5z3_uklid_selhal_2026_09_26.py`

**Zdroj:** `admin-dashboard/tests/test_v5z3_uklid_selhal_2026_09_26.py`

Modul dohledu hlídá podle docstringu bod V5-Z3 (26. 9. 2026): skript úklidu při selhání nezapíše potvrzenku, ale zapíše deník `cleanup_failures.json`, a dohled ho má číst. Doložené selhání má být na obrazovce i v telefonu „ÚKLID DAT SELHAL“, bez deníku nebo s nulou selhání se nic nemění (třístavovost); „úklid“ je mužského rodu. Případy čtou stav úklidu přes [`_snap`](#symbol-22d5c5229559e0e4), tedy přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) s cestou deníku, jeden spouští celý cyklus [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491), jeden volá [`cleanup_definition`](../dohled/hlidac.md#symbol-fe3c52259a69d2fa), jeden čte zdrojový text `app/main.py` a `app/config.py` a jeden čte jen signaturu `snapshot`; kontrola mountu deníku v nasazovacím skriptu je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Čas `TED` je 27. 9. 2026 12:00 UTC; stáří a práh jsou v hodinách (h). Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá; ten soubor se v tomto balíku nečetl, takže případné automatické fixture z něj tento popis nezná. Případy s potvrzenkami žádají vestavěnou fixture `tmp_path`. Případy jsou synchronní, bez asynchronních testových funkcí. Odesílač poplachů je vnořená asynchronní funkce `sender`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-179994b758ddc7ea"></a>
#### 1. `snapshot` přijme deník úklidu

**ID:** `SYMBOL-179994b758ddc7ea` · **Funkce:** `63–64` · **Původní název:** `test_snapshot_prijme_denik_uklidu`

**Příprava:** Signatura [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) přes `inspect.signature`.

**Požadovaný assert contract:** Mezi parametry je `cleanup_failures_path`.

**Meze:** Co funkce s parametrem dělá, tento případ nekontroluje. Vazba: bez CALC karty (případ kontroluje jen signaturu funkce, ne výpočet).

<a id="symbol-26a9cc3b400db01b"></a>
#### 2. Stará potvrzenka a deník: „SELHAL“, ne „nevíme“

**ID:** `SYMBOL-26a9cc3b400db01b` · **Funkce:** `67–78` · **Původní název:** `test_stara_potvrzenka_plus_denik_je_SELHAL_ne_nevime`

**Příprava:** Snapshot z [`_snap`](#symbol-22d5c5229559e0e4) s potvrzenkou `STARA` (13. 9. 2026 04:00 UTC, podle komentáře 344 h před `TED`) a deníkem `SELHANI` (selhání 27. 9. 2026 04:00:05 UTC, dvakrát po sobě, chyba `cleanup_all skoncil kodem 1`).

**Požadovaný assert contract:** Stav `cleanup` je `STATE_ERROR`, `reason` `failing` a `failures_count` 2. `reason_label` obsahuje `SELHAL 2×`, `cleanup_all skoncil kodem 1` a `/var/log/glucobite-cleanup.log` a neobsahuje `SELHALA` ani nevyplněný zástupný symbol (regulární výraz `\{[a-z_]+\}`).

**Meze:** Věta docstringu „Dnes: stale“ popisuje stav před opravou; test ho nedokládá. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-531d65363f790c6a"></a>
#### 3. Čerstvá potvrzenka a novější selhání je vidět hned

**ID:** `SYMBOL-531d65363f790c6a` · **Funkce:** `81–90` · **Původní název:** `test_cerstva_potvrzenka_a_novejsi_selhani_je_videt_hned`

**Příprava:** Snapshot z [`_snap`](#symbol-22d5c5229559e0e4) s potvrzenkou `CERSTVA` (20. 9. 2026 04:00 UTC, podle komentáře 176 h před `TED`, pod prahem 180 h) a deníkem `SELHANI` (selhání 27. 9. 2026 04:00:05 UTC, dvakrát po sobě, chyba `cleanup_all skoncil kodem 1`).

**Požadovaný assert contract:** Stav je `STATE_ERROR`, `reason` `failing` a `failing_po_uspechu` True. `reason_label` obsahuje `POSLEDNÍ POKUS SELHAL` a neobsahuje `DOBRÁ úklid`, `SELHALA` ani nevyplněný zástupný symbol (regulární výraz `\{[a-z_]+\}`).

**Meze:** Selhání starší než potvrzenka netestuje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-cfdf13fba10d2b6f"></a>
#### 4. Bez deníku a s nulou se nic nemění

**ID:** `SYMBOL-cfdf13fba10d2b6f` · **Funkce:** `93–104` · **Původní název:** `test_bez_deniku_a_s_nulou_se_nic_nemeni`

**Příprava:** Tři snapshoty z [`_snap`](#symbol-22d5c5229559e0e4) v podsložkách `a`, `b` a `c` složky `tmp_path`: `CERSTVA` bez deníku; `CERSTVA` s deníkem s `consecutive` 0; `STARA` s deníkem s `consecutive` None a poznámkou, že soubor založil `redeploy.sh`.

**Požadovaný assert contract:** První dva mají stav `cleanup` `STATE_OK`; třetí má `reason` `stale`.

**Meze:** Stav třetí varianty (podle komentáře otazník) případ nekontroluje, jen důvod. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-7813e5cfcfeeb25e"></a>
#### 5. Poplach do telefonu říká „SELHAL“, ne „NEVÍME“

**ID:** `SYMBOL-7813e5cfcfeeb25e` · **Funkce:** `107–132` · **Původní název:** `test_poplach_do_telefonu_rika_SELHAL_ne_NEVIME`

**Příprava:** Hlídač [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) vytvořený přímo v případu: náhradní klient `WatchClient` z `tests.test_alerting` (cizí testový modul bez přijaté reference, zde nečten), syntetické přihlašovací údaje, adresa webhooku a adresa dohledu, interval 1 s, připomínka po 3 h, odesílač [`test_poplach_do_telefonu_rika_SELHAL_ne_NEVIME.sender`](#symbol-e17557f8c716461a), čas z lambdy a čtečka z lambdy, která volá [`_snap`](#symbol-22d5c5229559e0e4) s potvrzenkou `STARA` a deníkem `SELHANI`.

**Požadovaný assert contract:** Jeden cyklus [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) spuštěný přes `asyncio.run` odešle právě jeden payload s `component` `cleanup`; jeho `message` obsahuje `ÚKLID DAT SELHAL`, neobsahuje `NEVÍME` ani `SELHALA` a má nejvýše 180 znaků.

**Meze:** `severity` payloadu nekontroluje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-041ed60d221ba104"></a>
#### 6. Definice bez deníku dál říká „NEVÍME“

**ID:** `SYMBOL-041ed60d221ba104` · **Funkce:** `135–138` · **Původní název:** `test_definice_bez_deniku_dal_rika_NEVIME`

**Příprava:** [`cleanup_definition`](../dohled/hlidac.md#symbol-fe3c52259a69d2fa) pro stav `error`, důvod `stale` a `age_hours` 300.0.

**Požadovaný assert contract:** `message` obsahuje `NEVÍME` a neobsahuje `SELHAL`.

**Meze:** Připomínku nekontroluje. Vazba: bez CALC karty (případ kontroluje text poplachu, připomínky nebo popisku, ne výpočet stavu potvrzenky).

<a id="symbol-801072b8c1398ea8"></a>
#### 7. `main.py` a `config.py` předávají cestu deníku

**ID:** `SYMBOL-801072b8c1398ea8` · **Funkce:** `141–145` · **Původní název:** `test_main_a_config_predavaji_cestu`

**Příprava:** Zdrojový text `app/main.py` a `app/config.py` čtený přes `KOREN`.

**Požadovaný assert contract:** Text `main.py` obsahuje `cleanup_failures_path=settings.cleanup_failures_path`; text `config.py` obsahuje `cleanup_failures_path: str = "/data/cleanup_failures.json"`.

**Meze:** Textová kontrola zdroje; že předaná cesta dorazí do `snapshot`, nedokládá. Vazba: bez CALC karty (případ čte zdrojový text, šablonu nebo skript, ne výpočet).

<a id="symbol-d0e47d612e1ce2d0"></a>
#### 8. Přesunuto do soukromé části testu

**ID:** `SYMBOL-d0e47d612e1ce2d0` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_redeploy_mountuje_denik_uklidu_se_zalozenim`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_v5z3_uklid_selhal_2026_09_26.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-v5z3-uklid-selhal-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_v5z3_uklid_selhal_2026_09_26.py` · **Umístění:** `1–149` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V5-Z3 (26. 9. 2026), deník selhání úklidu, třístavovost a mužský rod slova „úklid“. Importuje `asyncio`, `inspect`, `json`, `re`, `HAAlertWatcher` a `cleanup_definition` z `app.alerting`, `STATE_ERROR`, `STATE_OK` a `snapshot` z `app.backup_status` a `WatchClient` z `tests.test_alerting`. Konstanty `TED`, `KOREN` (složka `admin-dashboard`), `CERSTVA`, `STARA` a `SELHANI` (čtyři pole) nemají vlastní identitu. Soubor končí posledním případem bez závěrečných komentářů.

<a id="symbol-22d5c5229559e0e4"></a>
#### `_snap`

**ID:** `SYMBOL-22d5c5229559e0e4` · **Umístění:** `33–48` · **Role:** pomocná definice

Vstupy: `tmp_path` a pojmenované `potvrzenka` (čas dokončení úklidu nebo `None`) a `denik` (slovník nebo `None`). Připraví pět cest potvrzenek v `tmp_path`; je-li zadán čas, zapíše potvrzenku úklidu s `finished_at`, je-li zadán deník, zapíše ho jako JSON do `cleanup_failures.json`. Vrátí výsledek [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) s pěti cestami, cestou deníku a časem `TED`. Podle výskytu jména ve zdroji ho používají 4 z 8 případů modulu (č. 2, 3, 4, 5).

<a id="symbol-e17557f8c716461a"></a>
#### `test_poplach_do_telefonu_rika_SELHAL_ne_NEVIME.sender` (vnořená funkce)

**ID:** `SYMBOL-e17557f8c716461a` · **Umístění:** `111–112` · **Role:** pomocná definice · **Vlastník:** [případ 9.5 `test_poplach_do_telefonu_rika_SELHAL_ne_NEVIME`](#symbol-7813e5cfcfeeb25e)

Vnořená asynchronní funkce: předaný payload přidá na konec seznamu `poslane` svého případu, adresu ignoruje. Slouží jako odesílač hlídače. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 122.

## Modul 10: `test_versions_2026_09_02.py`

**Zdroj:** `admin-dashboard/tests/test_versions_2026_09_02.py`

Modul dohledu hlídá podle docstringu verze a kompatibilitu (2. 9. 2026) ve čtyřech bodech: chybějící nebo neznámá verze má otazník, ne ✅ (tři stavy); verdikt verze nesmí barvit stav platformy (třída `flag-`, ne `state-`); matice v `app/versions.py` se porovnává s changelogy v `docs/changelog/`; vyhodnocení verze nesmí vyhodit výjimku. Případy volají [`app_version_verdict`](../dohled/verze.md#symbol-05c738ec42fd5962), [`backend_version_verdict`](../dohled/verze.md#symbol-13d98c4ad8088824), [`widget_version_verdict`](../dohled/verze.md#symbol-f46cb531c22ac020), [`dashboard_version_verdict`](../dohled/verze.md#symbol-0b247c0ab44f5232), [`semver_core`](../dohled/verze.md#symbol-4e4edd2d7a794e9e) a [`version_context`](../dohled/verze.md#symbol-b457832d7ca8b984), šablonu makra čtou jako text a pět případů čte [stránku systému](../dohled/system-stranka.md) a [stránku Pacienti](../dohled/patients-stranka.md) testovacím klientem. Oddíl 5 (pomocník `_newest_release` a pět případů proti changelogům) je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Produkční `app/versions.py` se zde nečetl, hodnoty konstant proto stránka neuvádí. Stáří hlášení widgetu je v hodinách (`WIDGET_VERSION_STALE_AFTER_HOURS`). Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`; ten soubor nepatří do této dávky, přijatou referenci nemá a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Případy jsou synchronní, bez asynchronních testových funkcí. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-5bfa282d5b59855c"></a>
#### 1. Současná verze APK je ✅

**ID:** `SYMBOL-5bfa282d5b59855c` · **Funkce:** `54–71` · **Původní název:** `test_known_current_apk_is_ok`

**Příprava:** [`app_version_verdict`](../dohled/verze.md#symbol-05c738ec42fd5962) pro `CURRENT_APP_VERSION` s příponou `+3`.

**Požadovaný assert contract:** Verdikt je `VERDICT_OK`, ikona `✅` a `reported` je zadaný text.

**Meze:** Docstring vysvětluje, proč se verze nebere z literálu (do 7. 9. 2026 tu stálo pevné číslo). Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-ebf84e369ca3f8f2"></a>
#### 2. Známá starší APK 1.0.0 je známá závada

**ID:** `SYMBOL-ebf84e369ca3f8f2` · **Funkce:** `74–89` · **Původní název:** `test_known_older_apk_is_warning_not_failure`

**Příprava:** [`app_version_verdict`](../dohled/verze.md#symbol-05c738ec42fd5962) pro `1.0.0+1`.

**Požadovaný assert contract:** Verdikt je `VERDICT_KNOWN_ISSUE`, ikona `⛔` a `note` převedená na malá písmena obsahuje `heartbeat`.

**Meze:** Název případu (`…is_warning_not_failure`) mluví o varování; kód od rozhodnutí UX01 (V3-E, 26. 9. 2026) požaduje známou závadu s ikonou ⛔, jak uvádí docstring i komentář. Platí kód. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-d6e138f4f97733e2"></a>
#### 3. Neznámá nebo chybějící verze není nikdy zelená

**ID:** `SYMBOL-d6e138f4f97733e2` · **Funkce:** `107–116` · **Dekorátor:** ř. 92–106 · **Původní název:** `test_unknown_or_missing_version_is_never_green`

**Příprava:** Parametr `raw` s deseti hodnotami: `None`, prázdný řetězec, tři mezery, `nesmysl`, `1.2.3.4.5`, smyšlená verze X.Y.Z, `9.42.0+142` (podle komentáře hodnota fixture z conftestu), 0, prázdný seznam a slovník s klíčem `version`; [`app_version_verdict`](../dohled/verze.md#symbol-05c738ec42fd5962).

**Požadovaný assert contract:** Verdikt je `VERDICT_UNKNOWN` a ikona otazník; verdikt není `VERDICT_OK`.

**Meze:** Že smyšlená verze X.Y.Z a `9.42.0+142` v matici nejsou, případ předpokládá; matice se zde nečetla. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-85f82cf932e15666"></a>
#### 4. Poznámka neznámé verze řekne, co dělat

**ID:** `SYMBOL-85f82cf932e15666` · **Funkce:** `119–122` · **Původní název:** `test_unknown_version_note_says_what_to_do`

**Příprava:** [`app_version_verdict`](../dohled/verze.md#symbol-05c738ec42fd5962) pro smyšlenou verzi X.Y.Z.

**Požadovaný assert contract:** `note` obsahuje `versions.py` a `40-VERZE-A-KOMPATIBILITA`.

**Meze:** Jen jedna neznámá verze. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-a6ac8e024c613737"></a>
#### 5. Číslo sestavení a přípona verdikt nemění

**ID:** `SYMBOL-a6ac8e024c613737` · **Funkce:** `125–130` · **Původní název:** `test_build_number_and_suffix_do_not_change_the_verdict`

**Příprava:** [`app_version_verdict`](../dohled/verze.md#symbol-05c738ec42fd5962) pro `CURRENT_APP_VERSION` samotnou a s příponami `+2`, `+99` a `+2-dev`.

**Požadovaný assert contract:** Všechny čtyři texty mají verdikt `VERDICT_OK`.

**Meze:** Že se mobilní `AppVersionGate` chová stejně, uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-ec7b4d94f22de098"></a>
#### 6. Čtení jádra verze

**ID:** `SYMBOL-ec7b4d94f22de098` · **Funkce:** `133–139` · **Původní název:** `test_semver_core_parsing`

**Příprava:** [`semver_core`](../dohled/verze.md#symbol-4e4edd2d7a794e9e) pro šest vstupů.

**Požadovaný assert contract:** `1.0.1+2` dá `1.0.1`, `1.0.1+2-dev` s mezerou na obou okrajích dá `1.0.1`, `1.0` dá `1.0`; `nesmysl`, `None` a 42 dají `None`.

**Meze:** Jen těchto šest vstupů. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-880ce813cb81b4df"></a>
<a id="7-backend-bez-verze-je--a-vysvětlí-nasazení"></a>
#### 7. Backend bez verze má otazník a vysvětlí nasazení

**ID:** `SYMBOL-880ce813cb81b4df` · **Funkce:** `147–153` · **Původní název:** `test_backend_without_version_field_is_unknown_and_explains_deploy`

**Příprava:** [`backend_version_verdict`](../dohled/verze.md#symbol-13d98c4ad8088824) pro `None`.

**Požadovaný assert contract:** Verdikt je `VERDICT_UNKNOWN` a `note` obsahuje `health/ops` a `deploy`.

**Meze:** Že chybějící verze znamená možná neprovedené nasazení, uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-0ffef8ce46e0d572"></a>
#### 8. Očekávaná verze backendu je ✅

**ID:** `SYMBOL-0ffef8ce46e0d572` · **Funkce:** `156–158` · **Původní název:** `test_backend_expected_version_is_ok`

**Příprava:** [`backend_version_verdict`](../dohled/verze.md#symbol-13d98c4ad8088824) pro `BACKEND_VERSION_EXPECTED`.

**Požadovaný assert contract:** Verdikt je `VERDICT_OK`.

**Meze:** Jen očekávaná verze. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-2976a2eb3669a362"></a>
<a id="9-neznámá-verze-backendu-je-"></a>
#### 9. Neznámá verze backendu má otazník

**ID:** `SYMBOL-2976a2eb3669a362` · **Funkce:** `161–163` · **Původní název:** `test_backend_unknown_version_is_unknown_not_ok`

**Příprava:** [`backend_version_verdict`](../dohled/verze.md#symbol-13d98c4ad8088824) pro `99.0.0` a `rozbite`.

**Požadovaný assert contract:** Oba verdikty jsou `VERDICT_UNKNOWN`.

**Meze:** Jen tyto dva vstupy. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-0f0b032db96bdc7c"></a>
<a id="10-mlčící-hodinky-jsou-"></a>
#### 10. Mlčící hodinky mají otazník

**ID:** `SYMBOL-0f0b032db96bdc7c` · **Funkce:** `166–177` · **Původní název:** `test_widget_silence_is_unknown_not_ok`

**Příprava:** [`widget_version_verdict`](../dohled/verze.md#symbol-f46cb531c22ac020) pro sedm hodnot: `None`, prázdný řetězec, tři mezery, `nesmysl`, 0, prázdný seznam a slovník s klíčem `v`.

**Požadovaný assert contract:** U všech sedmi je verdikt `VERDICT_UNKNOWN` a `note` obsahuje `16/19`.

**Meze:** Podle komentáře je `16/19` místo, kde tester verzi fyzicky přečte; test kontroluje jen řetězec. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-78acc9136e60adb3"></a>
#### 11. `/system` netvrdí, že hodinky mlčí

**ID:** `SYMBOL-78acc9136e60adb3` · **Funkce:** `180–193` · **Původní název:** `test_system_page_does_not_claim_the_watch_is_silent`

**Příprava:** Poznámka `widget` z [`version_context`](../dohled/verze.md#symbol-b457832d7ca8b984).

**Požadovaný assert contract:** `note` obsahuje `Pacienti` a neobsahuje `neozvaly`.

**Meze:** Stránku `/system` nevykresluje; kontroluje jen kontext verzí. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-37d36e80f5d23f81"></a>
#### 12. Čerstvě nahlášená cílová verze widgetu je ✅

**ID:** `SYMBOL-37d36e80f5d23f81` · **Funkce:** `196–204` · **Původní název:** `test_widget_current_version_is_ok_when_fresh`

**Příprava:** [`widget_version_verdict`](../dohled/verze.md#symbol-f46cb531c22ac020) pro `CURRENT_WIDGET_VERSION` a čerstvé razítko (skutečný aktuální čas UTC jako ISO text se `Z`).

**Požadovaný assert contract:** Verdikt je `VERDICT_OK` a `reported` je `CURRENT_WIDGET_VERSION`.

**Meze:** Výsledek závisí na skutečném čase běhu. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-73d5fd786d99c8bc"></a>
<a id="13-staré-hlášení-widgetu-je-"></a>
#### 13. Staré hlášení widgetu má otazník

**ID:** `SYMBOL-73d5fd786d99c8bc` · **Funkce:** `207–223` · **Původní název:** `test_widget_stale_report_is_unknown_not_ok`

**Příprava:** [`widget_version_verdict`](../dohled/verze.md#symbol-f46cb531c22ac020) pro `CURRENT_WIDGET_VERSION` a razítko o `WIDGET_VERSION_STALE_AFTER_HOURS` plus 1 h starší než skutečný aktuální čas UTC.

**Požadovaný assert contract:** Verdikt je `VERDICT_UNKNOWN` a `note` obsahuje `16/19`.

**Meze:** Hranici přesně na prahu netestuje. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-c27857b1fd9491ef"></a>
#### 14. Neznámá verze widgetu není zelená

**ID:** `SYMBOL-c27857b1fd9491ef` · **Funkce:** `226–232` · **Původní název:** `test_widget_unknown_version_is_never_green`

**Příprava:** [`widget_version_verdict`](../dohled/verze.md#symbol-f46cb531c22ac020) pro smyšlenou verzi X.Y.Z a čerstvé razítko (skutečný aktuální čas UTC jako ISO text se `Z`).

**Požadovaný assert contract:** Verdikt je `VERDICT_UNKNOWN` a `note` obsahuje `WIDGET_COMPATIBILITY`.

**Meze:** Že smyšlená verze X.Y.Z v matici widgetu není, případ předpokládá. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-fdbdfce4b681ce88"></a>
#### 15. Starší widget je varování s důsledky

**ID:** `SYMBOL-fdbdfce4b681ce88` · **Funkce:** `235–241` · **Původní název:** `test_widget_older_version_is_warning_with_consequences`

**Příprava:** [`widget_version_verdict`](../dohled/verze.md#symbol-f46cb531c22ac020) pro `1.16.0` a čerstvé razítko (skutečný aktuální čas UTC jako ISO text se `Z`).

**Požadovaný assert contract:** Verdikt je `VERDICT_OLDER_OK` a `note` obsahuje `IOB`.

**Meze:** Jen jedna starší verze. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-04c496dd0d428c39"></a>
#### 16. Chybějící razítko nepředstírá čerstvost ani stáří

**ID:** `SYMBOL-04c496dd0d428c39` · **Funkce:** `244–255` · **Původní název:** `test_widget_missing_timestamp_does_not_fake_freshness`

**Příprava:** [`widget_version_verdict`](../dohled/verze.md#symbol-f46cb531c22ac020) pro `CURRENT_WIDGET_VERSION` bez razítka (`None`) a s razítkem `rozbite`.

**Požadovaný assert contract:** Oba verdikty jsou `VERDICT_OK`.

**Meze:** Že razítko plní backend ve stejném UPDATE jako verzi, uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-aecdd8679facc2e0"></a>
#### 17. Dohled zná svou verzi

**ID:** `SYMBOL-aecdd8679facc2e0` · **Funkce:** `258–261` · **Původní název:** `test_dashboard_knows_its_own_version_for_sure`

**Příprava:** [`dashboard_version_verdict`](../dohled/verze.md#symbol-0b247c0ab44f5232) bez argumentů.

**Požadovaný assert contract:** Verdikt je `VERDICT_OK` a `reported` je `DASHBOARD_VERSION`.

**Meze:** Jen jedno volání. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-0cced7172a6b88be"></a>
#### 18. Vyhodnocení verze nikdy nevyhodí výjimku

**ID:** `SYMBOL-0cced7172a6b88be` · **Funkce:** `278–282` · **Dekorátor:** ř. 277 · **Původní název:** `test_verdict_never_raises`

**Příprava:** Parametr `raw` s pěti hodnotami: instance [`_Hostile`](#symbol-16f9fbd1d17843ae), `object()`, bajty `b"1.0.1"`, 3.14 a True; [`app_version_verdict`](../dohled/verze.md#symbol-05c738ec42fd5962) a [`backend_version_verdict`](../dohled/verze.md#symbol-13d98c4ad8088824).

**Požadovaný assert contract:** Oba verdikty jsou `VERDICT_UNKNOWN`; výjimka by případ shodila.

**Meze:** Verdikt widgetu ani dohledu s těmito vstupy nevolá. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-ac7a45156d7d354c"></a>
#### 19. Verdikt nepoužívá třídy stavu platformy

**ID:** `SYMBOL-ac7a45156d7d354c` · **Funkce:** `290–311` · **Původní název:** `test_verdict_never_uses_status_badge_classes`

**Příprava:** Šest verdiktů: [`app_version_verdict`](../dohled/verze.md#symbol-05c738ec42fd5962) pro `None`, `1.0.1+2` a `1.0.0+1`, [`backend_version_verdict`](../dohled/verze.md#symbol-13d98c4ad8088824) pro `None`, [`widget_version_verdict`](../dohled/verze.md#symbol-f46cb531c22ac020) a [`dashboard_version_verdict`](../dohled/verze.md#symbol-0b247c0ab44f5232) bez argumentů. Šablona `admin-dashboard/app/templates/macros.html` čtená jako text přes `_REPO_ROOT`.

**Požadovaný assert contract:** `css` každého verdiktu začíná `flag-` a nezačíná `state-`. Tělo makra `version_verdict` (od `{% macro version_verdict(` po první `{%- endmacro %}`) neobsahuje `status_badge` ani `status-badge`.

**Meze:** Že `dashboard.js` počítá stav platformy z `status-badge.state-*`, uvádí jen docstring; skript se nečte. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-5f00cf20f7bbf597"></a>
#### 20. Přesunuto do soukromé části testu

**ID:** `SYMBOL-5f00cf20f7bbf597` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_dashboard_version_matches_its_changelog`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_versions_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-0eb97d65a12e98ed"></a>
#### 21. Přesunuto do soukromé části testu

**ID:** `SYMBOL-0eb97d65a12e98ed` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_expected_backend_version_matches_backend_changelog`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_versions_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-dd6d4a88fa008959"></a>
#### 22. Přesunuto do soukromé části testu

**ID:** `SYMBOL-dd6d4a88fa008959` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_newest_released_apk_has_a_matrix_row`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_versions_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-3751bb14fa5fbf60"></a>
#### 23. Přesunuto do soukromé části testu

**ID:** `SYMBOL-3751bb14fa5fbf60` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_widget_version_matches_its_changelog`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_versions_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-6519745c814bef86"></a>
#### 24. Přesunuto do soukromé části testu

**ID:** `SYMBOL-6519745c814bef86` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_widget_matrix_has_no_holes_since_the_oldest_known_release`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_versions_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-e7d5056f005bbee8"></a>
#### 25. Řádky matic mají správný tvar

**ID:** `SYMBOL-e7d5056f005bbee8` · **Funkce:** `322–334` · **Původní název:** `test_matrix_entries_are_well_formed`

**Příprava:** Tři matice `APP_COMPATIBILITY`, `BACKEND_COMPATIBILITY` a `WIDGET_COMPATIBILITY`.

**Požadovaný assert contract:** U každého řádku se verze rovná [`semver_core`](../dohled/verze.md#symbol-4e4edd2d7a794e9e) téže verze, verdikt je jeden ze čtyř (`VERDICT_OK`, `VERDICT_OLDER_OK`, `VERDICT_KNOWN_ISSUE`, `VERDICT_UNKNOWN`) a `note` má víc než 40 znaků. `BACKEND_VERSION_EXPECTED` je klíčem matice backendu a `CURRENT_WIDGET_VERSION` klíčem matice widgetu.

**Meze:** Obsah poznámek kromě délky nekontroluje. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-148abd755fedd420"></a>
<a id="26-jediná--verze-widgetu-je-1250-a-řekne-proč"></a>
#### 26. Jediná verze widgetu s otazníkem je 1.25.0 a řekne proč

**ID:** `SYMBOL-148abd755fedd420` · **Funkce:** `337–360` · **Původní název:** `test_only_one_widget_version_is_unknown_and_it_says_why`

**Příprava:** Řádky `WIDGET_COMPATIBILITY` s verdiktem `VERDICT_UNKNOWN`.

**Požadovaný assert contract:** Seřazený seznam takových verzí je přesně `["1.25.0"]`; `note` řádku 1.25.0 obsahuje `1.26.0` a `10/19`.

**Meze:** Důvod (dvě různé binárky pod jedním číslem) uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

<a id="symbol-96cc845ef0b0286d"></a>
#### 27. `/system` ukáže verzi dohledu

**ID:** `SYMBOL-96cc845ef0b0286d` · **Funkce:** `368–372` · **Původní název:** `test_system_page_shows_dashboard_version`

**Příprava:** Načte se `/system` s výchozími odpověďmi fixture.

**Požadovaný assert contract:** Stav je 200 a text obsahuje `DASHBOARD_VERSION` a `Verze součástí`.

**Meze:** Umístění verze na stránce nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-de1a24ad835beff8"></a>
#### 28. `/system` přizná neznámou verzi backendu

**ID:** `SYMBOL-de1a24ad835beff8` · **Funkce:** `375–380` · **Původní název:** `test_system_page_admits_unknown_backend_version`

**Příprava:** Načte se `/system` s výchozími odpověďmi fixture (podle docstringu bez pole `backend`).

**Požadovaný assert contract:** Text obsahuje `Backend svoji verzi neposlal` a ikonu otazníku.

**Meze:** Ikona otazníku se hledá v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-96af0c07a61aa3a8"></a>
#### 29. `/system` ukáže verzi backendu, když ji backend pošle

**ID:** `SYMBOL-96af0c07a61aa3a8` · **Funkce:** `383–389` · **Původní název:** `test_system_page_shows_backend_version_when_backend_sends_it`

**Příprava:** Odpověď `/system` nastavená na `envelope` s prázdným `ingest` a `backend.version` rovným `BACKEND_VERSION_EXPECTED`; načte se `/system`.

**Požadovaný assert contract:** Text obsahuje `BACKEND_VERSION_EXPECTED` a neobsahuje `Backend svoji verzi neposlal`.

**Meze:** Verdikt u verze nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-43ba2c0b5b76eef9"></a>
#### 30. Pacienti: verdikt vedle čísla verze

**ID:** `SYMBOL-43ba2c0b5b76eef9` · **Funkce:** `392–406` · **Původní název:** `test_patients_page_shows_verdict_next_to_the_number`

**Příprava:** `fake_api.patient_ops` se dvěma syntetickými pacienty `patient` s verzemi aplikace `1.0.1+2` (Android SDK 36) a `1.0.0+1` (Android SDK 34); načte se `/patients`.

**Požadovaný assert contract:** Stav je 200; text obsahuje `1.0.1+2`, `1.0.0+1`, `Kompatibilita` a `známá závada` a neobsahuje `starší, ale funguje`.

**Meze:** Že verdikt stojí právě vedle čísla, test nerozliší; hledá řetězce v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-3707e7a2560a0972"></a>
#### 31. Pacienti: neznámá verze aplikace

**ID:** `SYMBOL-3707e7a2560a0972` · **Funkce:** `409–425` · **Původní název:** `test_patients_page_admits_unknown_app_version`

**Příprava:** `fake_api.patient_ops` s jedním syntetickým pacientem ve stavu `unknown`, bez podpory tepu a s verzí aplikace `None`; načte se `/patients`.

**Požadovaný assert contract:** Stav je 200; text obsahuje `nedorazilo nic` a `Telefon zatím serveru neposlal`.

**Meze:** Že se chybějící verze nezobrazí jako pomlčka, případ nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ kontroluje text vykreslené stránky dohledu, ne výpočet).

<a id="symbol-42773e0071960c4b"></a>
#### 32. Kontext verzí nemá pacientská data

**ID:** `SYMBOL-42773e0071960c4b` · **Funkce:** `428–435` · **Původní název:** `test_version_context_has_no_patient_data`

**Příprava:** [`version_context`](../dohled/verze.md#symbol-b457832d7ca8b984) bez argumentů.

**Požadovaný assert contract:** Množina klíčů je přesně `dashboard_version`, `dashboard`, `backend_version_expected`, `current_app_version`, `current_widget_version` a `widget`.

**Meze:** Hodnoty klíčů nekontroluje. Vazba: bez CALC karty (případ kontroluje verdikt nebo text matice verzí; žádná výpočetní karta volané funkce neeviduje).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-versions-2026-09-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_versions_2026_09_02.py` · **Umístění:** `1–440` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: verze a kompatibilita v dohledu (2. 9. 2026), čtyři hlídané díry. Importuje `pytest`, z `app.versions` tři matice, konstanty verzí a verdiktů, funkce verdiktů, `semver_core` a `version_context` a z `tests.conftest` `envelope`, `patient` a `patient_ops_data`. Konstanta `_REPO_ROOT` (kořen repozitáře) nemá vlastní identitu; konstantu `_CHANGELOGS` a import `re` commit `700456a50` odebral spolu s oddílem 5. Konec souboru tvoří tři komentářové řádky bez kódu.

<a id="symbol-16f9fbd1d17843ae"></a>
#### `_Hostile`

**ID:** `SYMBOL-16f9fbd1d17843ae` · **Umístění:** `269–274` · **Role:** pomocná definice

Třída, jejíž metody [`_Hostile.__str__`](#symbol-9333f3a2aff72ea5) a [`_Hostile.strip`](#symbol-ec26aff3f044c266) vyvolají `RuntimeError` se zprávou `nikdy nevolat`. Instance vzniká v dekorátoru parametrizace. Podle výskytu jména ve zdroji ho používá 1 z 32 případů modulu (č. 18).

<a id="symbol-9333f3a2aff72ea5"></a>
#### `_Hostile.__str__` (metoda)

**ID:** `SYMBOL-9333f3a2aff72ea5` · **Umístění:** `270–271` · **Role:** pomocná definice · **Vlastník:** [`_Hostile`](#symbol-16f9fbd1d17843ae)

Vyvolá `RuntimeError` se zprávou `nikdy nevolat`, takže převod instance na text selže.

<a id="symbol-ec26aff3f044c266"></a>
#### `_Hostile.strip` (metoda)

**ID:** `SYMBOL-ec26aff3f044c266` · **Umístění:** `273–274` · **Role:** pomocná definice · **Vlastník:** [`_Hostile`](#symbol-16f9fbd1d17843ae)

Vyvolá `RuntimeError` se zprávou `nikdy nevolat`, takže ořez instance jako řetězce selže.

<a id="symbol-d155190343b0dfbc"></a>
#### `_newest_release`

**ID:** `SYMBOL-d155190343b0dfbc` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `_newest_release`

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_versions_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-a920f0c76b8382ed"></a>
#### `test_widget_matrix_has_no_holes_since_the_oldest_known_release.klic` (vnořená funkce)

**ID:** `SYMBOL-a920f0c76b8382ed` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_widget_matrix_has_no_holes_since_the_oldest_known_release.klic`

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_versions_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce (odesílače `sender` a klíč `klic`) a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka (nejbližší případ nebo helper, nikdy jinou lambdu) s vlastní kotvou v tabulce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-014e231c13da656e"></a>`SYMBOL-014e231c13da656e` · 158 | `_watcher.lambda#1`, argument `now` hlídače | [helper modulu 2 `_watcher`](#symbol-69a8f80921c5efb1) | Vrátí `now()`, je-li parametr `now` helperu volatelný, jinak jeho hodnotu. |
| <a id="symbol-b8208d9352b3442d"></a>`SYMBOL-b8208d9352b3442d` · 225 | `test_hlavni_zaloha_PORAD_BUDI_a_je_to_CRITICAL.lambda#1`, argument `reader` helperu `_watcher` (hlídači ho předá jako `backup_reader`) | [případ 2.3 `test_hlavni_zaloha_PORAD_BUDI_a_je_to_CRITICAL`](#symbol-bc058b0b95ee06ec) | Vrátí snapshot `snap` připravený před cyklem. |
| <a id="symbol-c580e36f18b7512d"></a>`SYMBOL-c580e36f18b7512d` · 267 | `test_hlavni_zaloha_zotaveni_dorazi_a_nelze_ho_splest.lambda#1`, argument `reader` helperu `_watcher` (hlídači ho předá jako `backup_reader`) | [případ 2.5 `test_hlavni_zaloha_zotaveni_dorazi_a_nelze_ho_splest`](#symbol-0a1f0c2658096390) | Vrátí aktuální `stav["snap"]`, takže druhý cyklus vidí snapshot vyměněný po prvním cyklu. |
| <a id="symbol-ac7175d72bf4e36c"></a>`SYMBOL-ac7175d72bf4e36c` · 324 | `test_zaloha_serveru_PORAD_BUDI.lambda#1`, argument `reader` helperu `_watcher` (hlídači ho předá jako `backup_reader`) | [případ 2.7 `test_zaloha_serveru_PORAD_BUDI`](#symbol-ffe56c8d6d109e89) | Vrátí snapshot `snap` připravený před cyklem. |
| <a id="symbol-9046e110066ef15f"></a>`SYMBOL-9046e110066ef15f` · 553–560 | `test_cleanup_zestarla_potvrzenka_PROJDE_AZ_DO_POPLACHU.lambda#1`, argument `reader` helperu `_watcher` (hlídači ho předá jako `backup_reader`) | [případ 2.16 `test_cleanup_zestarla_potvrzenka_PROJDE_AZ_DO_POPLACHU`](#symbol-8a3950ac2f24d38a) | Při každém čtení zavolá `snapshot` s pěti cestami z `tmp_path` a časem `TEHDY`. |
| <a id="symbol-33b6dc0977ef8eb2"></a>`SYMBOL-33b6dc0977ef8eb2` · 702 | `test_chybejici_potvrzenka_dal_NEBUDI.lambda#1`, argument `reader` helperu `_watcher` (hlídači ho předá jako `backup_reader`) | [případ 2.23 `test_chybejici_potvrzenka_dal_NEBUDI`](#symbol-1cef079aef01511e) | Vrátí snapshot `snap` bez souborů potvrzenek. |
| <a id="symbol-9796b1b5bf7831ea"></a>`SYMBOL-9796b1b5bf7831ea` · 123 | `test_poplach_do_telefonu_rika_SELHAL_ne_NEVIME.lambda#1`, argument `now` hlídače | [případ 9.5 `test_poplach_do_telefonu_rika_SELHAL_ne_NEVIME`](#symbol-7813e5cfcfeeb25e) | Vrátí `TED`. |
| <a id="symbol-923b34cef73b3ffa"></a>`SYMBOL-923b34cef73b3ffa` · 124 | `test_poplach_do_telefonu_rika_SELHAL_ne_NEVIME.lambda#2`, argument `backup_reader` hlídače | [případ 9.5 `test_poplach_do_telefonu_rika_SELHAL_ne_NEVIME`](#symbol-7813e5cfcfeeb25e) | Při každém čtení zavolá [`_snap`](#symbol-22d5c5229559e0e4) s potvrzenkou `STARA` a deníkem `SELHANI`. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „pořád budí“ nebo „žádný poplach“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Většina případů na obrazovkách hledá řetězce v celé stránce; umístění v řádku nebo kartě ověřují jen tam, kde to výslovně uvádějí. Odkazy na helpery na této stránce build ověřuje strojově: případ nebo helper odkazuje jen na definici, kterou ve svém těle (včetně dekorátorů) opravdu volá.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 159 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi ani síť. Fixture a funkce z `admin-dashboard/tests/conftest.py` a helpery cizích testových modulů (`test_alerting`, `test_ocekavane_zdroje_pacienta_2026_09_23`, `test_nas_copy_status_2026_09_02`) přijatou referenci nemají a v tomto balíku se nečetly. Produkční `app/alerting.py`, `app/backup_status.py`, `app/versions.py`, `app/config.py`, `app/main.py`, `app/api_client.py`, `app/policy.py`, šablony, `deploy/redeploy.sh` a changelogy v `docs/changelog/` se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
