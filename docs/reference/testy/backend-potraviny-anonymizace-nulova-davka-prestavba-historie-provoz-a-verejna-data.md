# Testy backendu: potraviny, anonymizace dohledu, přesná nula, přestavba historie, provoz a veřejná data

**Vlastník oblasti:** vývoj / serverové testy: import katalogu BLS a hledání v Open Food Facts s měřením „nenalezeno“, anonymizace dohledu a pojistka revize soukromí, viditelnost přepínače C3, přesná nula návrhu dávky, přestavba historie jídla, kopie HbA1c a váhy v profilu, prostřik mimo historii a vyhodnocení, provozní nálezy vlny V5-C a výzkumná veřejná data Modelu A.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_presna_nula_2026_09_25.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `2de86dc6b`). Modul `test_provoz_backend_2026_09_2x.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitech `700456a50` a `98361b77b`). Pomocná definice, kterou commit `700456a50` odebral, má kartu „vyřazená jednotka“ (identita zůstává kvůli stabilním odkazům). Nový test veřejného souboru má kartu „Nový symbol mimo zmrazený inventář“.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_potraviny_bls_db_2026_10_01.py` | `0eedb73314827656963d082d43ed653f6dbd575fa2b2aa29656f80a3aab1f053` | 213 |
| `backend/tests/test_potraviny_off_2026_10_01.py` | `c90130c67481eadb5340f85a56397590ecfcd55534b74791f07623a7bcc3aa2c` | 505 |
| `backend/tests/test_prah_sundan_anonymizace_2026_09_18.py` | `f1e45dd05a559726bae347676547102f7c9231c7c42a14d44b074772631aa3a7` | 185 |
| `backend/tests/test_prepinac_c3_je_videt_2026_09_19.py` | `70b7d11ff3afd4555149d145d6563797cf76a859597a00c42db558146d9ea30f` | 154 |
| `backend/tests/test_presna_nula_2026_09_25.py` | `7f07ed7cf086d673e71426bfb9a211c722e2aef9745777c4cb0124fee9d3ad8f` | 232 |
| `backend/tests/test_prestavba_historie_2026_09_2x.py` | `e0a2fb34dc296470c4f090b45d435e78b2b991fbaa673710418adae5e4d1e38e` | 737 |
| `backend/tests/test_profil_kopie_hba1c_2026_09_2x.py` | `70ea060dfb96ead6a78cdc421dc23f2ea721f313958be61d5d8e26a1c6d405f0` | 191 |
| `backend/tests/test_prostrik_nikam_2026_09_25.py` | `b9bcc8ed7daef6c62ecbad5623817dd71289010d081b30933bff848e852c3b3d` | 409 |
| `backend/tests/test_provoz_backend_2026_09_2x.py` | `31406df84c152281673b7a2c8e19a695914de568ea22a605df1a1e33e1cec279` | 945 |
| `backend/tests/test_public_data.py` | `75c304cae09b92837bc968292f5cb673b77d4a356b41917be3ad9aaa6127f06e` | 243 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Hledání potravin](../backend/potraviny-hledani.md) · [Katalog BLS](../backend/bls-katalog.md) · [Jádro dohledu](../dohled/server-jadro.md) · [Návrh dávky k jídlu](../backend/bolus-navrh-jidla.md) · [Přestavba jídel](../backend/prestavba-jidel.md) · [Cache reportu](../backend/report-cache.md) · [Data Modelu A](../backend/model-a-data.md)

Deset serverových testových modulů hlídá import katalogu potravin BLS a hledání v Open Food Facts s hlavičkou User-Agent a agregovaným měřením „nenalezeno“, anonymizaci souhrnů dohledu místo prahu k-anonymity a strojovou pojistku revize soukromí, viditelnost přepínače zastavení po lhůtě, přesnou nulu návrhu dávky bez výzvy k jídlu, přestavbu historie jídla po změnách dávek a jídel, kopii HbA1c a váhy v profilu po smazání, vyloučení prostřiku z historie, pizza efektu a vyhodnocení návrhu, provozní nálezy vlny V5-C (cache a sloty reportu, logy bez čísel, souhlas, nginx, registrace modelů, texty a epizody reportu, AUC jídel, denní zátěž, fotky katalogu) a výzkumné zpracování veřejných datových sad Modelu A. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o potravinách, soukromí, historii jídel a provozu

Testy nedokládají chování v provozu ani na skutečných datech pacienta. Dokládají konkrétní výstupy funkcí a endpointů nad testovací databází, atrapami a syntetickými daty; některé případy čtou jen text zdroje nebo konfigurace. Příklady:

- [Modul 1, případ 7](#symbol-33e283ad5d6ff54c): hledání najde houskový knedlík z BLS i bez diakritiky a v jiném slovosledu.
- [Modul 2, případ 6](#symbol-6baff4db4ff83a30): 15 hledání po sobě nevede k víc než 10 voláním Open Food Facts za minutu.
- [Modul 2, případ 16](#symbol-b87469bea9a29fd5): soubor měření „nenalezeno“ nese jen agregát bez uživatele a času.
- [Modul 3, případ 11](#symbol-adb186ea82d2d185): druhý skutečný pacient bez potvrzení vrátí stav revize soukromí `required`.
- [Modul 5, případ 1](#symbol-fe50a04dfe86a5ed): oběd 30 g s IOB 3 U na cíli dá 0 U bez výzvy k jídlu a s textem „není potřeba“.
- [Modul 6, případ 1](#symbol-f708aa7fc4147e35): pozdní sken pera po zápisu jídla doplní dávku do protokolu oběda.
- [Modul 6, případ 20](#symbol-ea64738279d7ad6f): skript přestavby historie vrátí dávky do protokolů bez prostřiku a druhý běh nic nezmění.
- [Modul 7, případ 1](#symbol-a3e00c4f0326a3e2): smazání jediného HbA1c vymaže shodnou kopii v profilu.
- [Modul 8, případ 3](#symbol-d742af5a065af60e): dodatečně označený prostřik se odpojí od jídla i návrhu a protokol se přestaví.
- [Modul 9, případ 6](#symbol-205bd9735cc5e312): log zásahu pojistky dávky neobsahuje čísla dávky ani porce.
- [Modul 9, případ 32](#symbol-d7441b394115af6a): AUC jídla se nepočítá ze dvou senzorů najednou.
- [Modul 10, případ 5](#symbol-d52d9b202e7e9a96): populační modely nehodnotí vzorky zapečetěného holdoutu.

Případy volají služby, routery a skripty přímo nebo přes testovacího klienta; produkční soubory se zde nově nečetly a odkazy vedou na jejich přijaté reference. Čísla dávek v modulech 5, 6, 8 a 9 jsou podle docstringů testovací, ne doporučení dávky.

V souborech je 313 evidovaných identit: 147 terminálních test cases, 128 vlastních pomocných definic (66 definic nejvyšší úrovně včetně fixture a tříd, 34 metod tříd a 28 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 28 vnořených lambd (18 přímo v případech, 10 v helperech, fixture nebo metodách tříd) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, u surových veřejných dat v mg/dL (modul 10); inzulin a IOB v jednotkách U, sacharidy v gramech, HbA1c v %, váha v kg, čas v minutách, hodinách a dnech. Čísla v testech jsou syntetická vstupní data nebo očekávané hodnoty; dokládají, co program podle testu vrátí, nikoli medicínskou správnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md) — hranice revize soukromí a metadata kohorty (modul 3).
- [CALC-DAVKA](../../medicina/davka.md) a [CALC-DAVKA-GUARDY](../../medicina/davka.md) — návrh dávky, přesná nula a stropy (moduly 5 a 8).
- [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md) — návrh z historie jídla (modul 8).
- [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md) — nové vyhodnocení protokolu po přestavbě (modul 6).
- [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md) — pizza efekt a druhá dávka (modul 8).
- [CALC-BOLUS-OUTCOME](../../medicina/zpetne-vysledky.md) — vyhodnocení návrhu monitorem (modul 8).
- [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md) — epizody TAR v reportu (modul 9).
- [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md) — jídla vynechaná ze srovnání kvůli pokrytí (modul 9).
- [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md) — ISF pro hypo událost a příčina Overcorrection (modul 9).
- [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md) — AUC jídla z jednoho senzoru bez zamrzlých bodů (modul 9).
- [CALC-MORNING-STRAIN-INTERNAL](../../technika/ranni-zatez.md) — denní zátěž s neznámými složkami (modul 9).
- [CALC-MODEL-A-BACKTEST](../../medicina/model-a-vyzkum.md) — výzkumné vzorky, rozdělení a hodnocení veřejných dat (modul 10).

Případy importu a hledání potravin, viditelnosti přepínače, kopie v profilu, párování prostřiku, cache, logů, nginx, textů reportu a fotek karty nemají a uvádějí důvod bez karty. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_potraviny_bls_db_2026_10_01.py`

**Zdroj:** `backend/tests/test_potraviny_bls_db_2026_10_01.py`

Serverový modul POTRAVINY-BLS (1. 10. 2026) hlídá nad testovací databází import katalogu BLS 4.0 do tabulky `public_foods` skriptem [`import_bls.proved`](../backend/bls-katalog.md#symbol-91be21f6326beb27) a hledání [`search_foods`](../backend/potraviny-hledani.md#symbol-d868887fa9ff544f) v lokálním katalogu. Položky katalogu čte [`bls_katalog.nacti`](../backend/bls-katalog.md#symbol-916dd7f789c4d6a5); podmnožinu podle kódů vybírá [`_vyber`](#symbol-97370e51cbfb6655) a řádky se zdrojem `bls` počítá [`_pocet_bls`](#symbol-6015b7f1f1cd030d). Vlastní fixture [`bez_off`](#symbol-0de33f759ec0e439) vypne hledání v Open Food Facts a USDA, aby případy hledání nešly do sítě. Docstring odkazuje na záznam testera (neotevírán) a na statický sesterský modul `test_potraviny_bls_2026_10_01.py` (není v této dávce) a uvádí spuštění přes `scripts/dev-sandbox-postgres.sh` (nečteno). Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy mají dekorátor `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-23cde8faba0f3a30"></a>
#### 1. Import nanečisto nic nezapíše

**ID:** `SYMBOL-23cde8faba0f3a30` · **Funkce:** `48–51` · **Dekorátor:** ř. 47 · **Původní název:** `test_nanecisto_nic_nezapise`

**Příprava:** Prázdná testovací DB; [`import_bls.proved`](../backend/bls-katalog.md#symbol-91be21f6326beb27) s `apply=False` nad celým katalogem.

**Požadovaný assert contract:** Souhrn hlásí v `novych` tolik položek, kolik jich vrací [`bls_katalog.nacti`](../backend/bls-katalog.md#symbol-916dd7f789c4d6a5), a v DB je po běhu 0 řádků se zdrojem `bls` (podle [`_pocet_bls`](#symbol-6015b7f1f1cd030d)).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-106ac610bc68060b"></a>
#### 2. Ostrý import vloží vše a druhý běh nic

**ID:** `SYMBOL-106ac610bc68060b` · **Funkce:** `55–72` · **Dekorátor:** ř. 54 · **Původní název:** `test_ostre_vlozi_vse_a_druhy_beh_nic`

**Příprava:** Dva ostré běhy (`apply=True`) importu nad celým katalogem po sobě.

**Požadovaný assert contract:** První běh: `novych` = počet položek katalogu, `beze_zmeny` 0 a stejný počet řádků `bls` v DB. Druhý běh: `novych` 0, `beze_zmeny` = počet položek, `zmenene` prázdné a `prepsano` 0; počet řádků se nezmění a dotaz seskupený podle `source_id` nenajde žádnou hodnotu se dvěma a více řádky.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-93fa83ac8f37487b"></a>
#### 3. Řádek má český název, zdroj a u chybějící hodnoty `NULL`, ne nulu

**ID:** `SYMBOL-93fa83ac8f37487b` · **Funkce:** `76–89` · **Dekorátor:** ř. 75 · **Původní název:** `test_radek_ma_cesky_nazev_zdroj_a_null_ne_nulu`

**Příprava:** Ostrý import tří položek vybraných přes [`_vyber`](#symbol-97370e51cbfb6655): E608032 (houskový knedlík), H151000 (kokosová voda; podle komentáře vláknina v BLS „-“) a M032100 (mozzarella; vláknina `<LOD`).

**Požadovaný assert contract:** Řádek `bls:E608032` má `name_cs` „Knedlík houskový (český), vařený“, `name` rovné `name_cs`, sacharidy 25,33 g/100 g (tolerance 0,01), důvěru `A`, neprázdnou kategorii a bez čárového kódu i značky. Vláknina u `bls:H151000` i `bls:M032100` je `None` (ne 0); sacharidy mozzarelly nejsou `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Konkrétní hodnoty pocházejí z datového souboru katalogu, který se zde nečetl. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-d621a9a24b283fa1"></a>
#### 4. Import nepřepíše řádek OFF ani ruční seed se stejným jménem

**ID:** `SYMBOL-d621a9a24b283fa1` · **Funkce:** `97–109` · **Dekorátor:** ř. 96 · **Původní název:** `test_neprepise_off_ani_seed_se_stejnym_jmenem`

**Příprava:** V DB je řádek [`PublicFood`](../backend/modely.md#symbol-6f83780430ce849d) se zdrojem `off` se jménem BLS položky B511000 (rohlík), syntetickým čárovým kódem a 60 g sacharidů a ruční řádek `manual` „Rohliky“ s 52 g; pak ostrý import jen položky B511000.

**Požadovaný assert contract:** Řádek `off` má dál 60 g sacharidů a stejný čárový kód, řádek `manual` 52 g a jméno „Rohliky“; řádků `bls` je přesně 1.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-02a74951c5a819c0"></a>
#### 5. Převzatý řádek jiného zdroje se nemění ani neduplikuje

**ID:** `SYMBOL-02a74951c5a819c0` · **Funkce:** `113–121` · **Dekorátor:** ř. 112 · **Původní název:** `test_prevzaty_radek_jineho_zdroje_se_nemeni_ani_neduplikuje`

**Příprava:** V DB je ruční řádek (`manual`) se `source_id` `bls:B511000` a 99 g sacharidů; ostrý import položky B511000.

**Požadovaný assert contract:** Souhrn má `cizi_zdroj` přesně `["bls:B511000"]` a `novych` 0; řádek s tímto `source_id` je v DB jeden a má dál 99 g.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-0ffc28df62b49651"></a>
#### 6. Ručně upravený řádek BLS se bez volby nepřepíše

**ID:** `SYMBOL-0ffc28df62b49651` · **Funkce:** `125–146` · **Dekorátor:** ř. 124 · **Původní název:** `test_rucne_upraveny_bls_radek_se_bez_volby_neprepise`

**Příprava:** Ostrý import položky E608032; řádek se pak ručně změní (sacharidy 30 g, vlastní `name_cs`) a import se zopakuje nejdřív bez volby a pak s `prepsat_zmenene=True`.

**Požadovaný assert contract:** Bez volby: `prepsano` 0, první záznam `zmenene` má `source_id` `bls:E608032` a množinu polí `carbs_per_100g` a `name_cs`; po `refresh` zůstane ruční úprava. S volbou: `prepsano` 1, sacharidy zpět na 25,33 (tolerance 0,01), `name_cs` zpět na hodnotu z katalogu a řádků `bls` je 1.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-33e283ad5d6ff54c"></a>
#### 7. Hledání najde houskový knedlík i bez diakritiky a v jiném slovosledu

**ID:** `SYMBOL-33e283ad5d6ff54c` · **Funkce:** `156–164` · **Dekorátor:** ř. 153–155 · **Původní název:** `test_hledani_najde_knedlik`

**Příprava:** Parametrizace `dotaz` (5 hodnot: „knedlík“, „knedlik“, „Knedlík houskový“, „houskový knedlík“, „knedliky“); vlastní fixture [`bez_off`](#symbol-0de33f759ec0e439); ostrý import celého katalogu a [`search_foods`](../backend/potraviny-hledani.md#symbol-d868887fa9ff544f) s `limit=20`.

**Požadovaný assert contract:** Mezi výsledky je `source_id` `bls:E608032`; tento výsledek má `source` `bls`, `name_cs` „Knedlík houskový (český), vařený“ a `carbs_include_fiber` i `needs_refresh` rovné `False`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Pořadí výsledků se zde nekontroluje. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-5283300eee8ddac9"></a>
#### 8. Hledání najde rohlík, chleba a vařenou rýži

**ID:** `SYMBOL-5283300eee8ddac9` · **Funkce:** `168–174` · **Dekorátor:** ř. 167 · **Původní název:** `test_hledani_rohlik_chleba_ryze`

**Příprava:** Vlastní fixture [`bez_off`](#symbol-0de33f759ec0e439); ostrý import celého katalogu a čtyři dotazy s `limit=20`: „rohlík“ a „rohlik“ (očekává `bls:B511000`), „chleba“ (`bls:B271000`) a „rýže vařená“ (`bls:C352032`).

**Požadovaný assert contract:** Pro každý dotaz je očekávané `source_id` mezi výsledky.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Kontroluje jen přítomnost, ne pořadí. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-be623cc346c4db29"></a>
#### 9. Přesná shoda je nahoře

**ID:** `SYMBOL-be623cc346c4db29` · **Funkce:** `178–185` · **Dekorátor:** ř. 177 · **Původní název:** `test_presna_shoda_je_nahore`

**Příprava:** Vlastní fixture [`bez_off`](#symbol-0de33f759ec0e439); ostrý import celého katalogu; dotazy „Rýže bílá, vařená“ a „knedlík“ s `limit=20`.

**Požadovaný assert contract:** Pro první dotaz je první výsledek `bls:C352032`; pro druhý začíná `name_cs` každého z prvních pěti výsledků (malými písmeny) slovem „knedlík“ (komentář: prefixová shoda před výskytem jinde v názvu).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-3a562521b8b0878e"></a>
#### 10. Endpoint hledání vrací stejný tvar odpovědi

**ID:** `SYMBOL-3a562521b8b0878e` · **Funkce:** `189–213` · **Dekorátor:** ř. 188 · **Původní název:** `test_api_search_tvar_odpovedi_beze_zmeny`

**Příprava:** Vlastní fixture [`bez_off`](#symbol-0de33f759ec0e439), pak `monkeypatch` přepne [`_can_search_off`](../backend/potraviny-hledani.md#symbol-c08afa6c49b5ccfe) lambdou na `True` (vnořená lambda, viz tabulku níže) a [`_off_hledej`](../backend/potraviny-hledani.md#symbol-339cf7567fb0c942) nahradí vnořenou funkcí [`test_api_search_tvar_odpovedi_beze_zmeny._off_odpovedel_nic`](#symbol-173c78ac5941a770) (OFF „odpoví, nic nového“, bez sítě; komentář U14/B3 z 18. 10. 2026). Ostrý import položek E608032 a B511000, ruční řádek `manual` „Knedliky houskove“; `GET /api/v1/foods/search` s `q=knedlík` přes fixture `client`.

**Požadovaný assert contract:** Stav 200; klíče těla přesně `results`, `total` a `sources`; mezi výsledky je aspoň jeden se zdrojem `bls` a první takový má `name_cs` z katalogu. Množina klíčů tohoto výsledku se rovná klíčům ručního výsledku (komentář: tvar [`food_to_dict`](../backend/potraviny-hledani.md#symbol-255e586eb756ccfe)) a obsahuje `carbs_per_100g`, `source`, `source_id`, `confidence`, `name_cs`, `carbs_include_fiber`, `carbs_note` a `needs_refresh`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Hodnota `total` ani obsah `sources` se nekontrolují. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-potraviny-bls-db-2026-10-01"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_potraviny_bls_db_2026_10_01.py` · **Umístění:** `1–213` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje POTRAVINY-BLS a stav „dnes spadne → po opravě projde“ (před opravou chyběl skript importu a hledání bez diakritiky, slovosledu a synonym BLS řádky nenašlo). Importuje `pytest`, `func` a `select` ze SQLAlchemy, [`PublicFood`](../backend/modely.md#symbol-6f83780430ce849d), `scripts.import_bls`, `services.bls_katalog` a `services.food_lookup_service` (alias `fls`).

<a id="symbol-97370e51cbfb6655"></a>
#### `_vyber`

**ID:** `SYMBOL-97370e51cbfb6655` · **Umístění:** `24–26` · **Role:** pomocná definice

Vstup: libovolný počet kódů BLS. Ze slovníku kód → položka nad `polozky` z [`bls_katalog.nacti`](../backend/bls-katalog.md#symbol-916dd7f789c4d6a5) vrátí seznam položek v pořadí kódů (neznámý kód vyhodí `KeyError`). Podle výskytu jména ve zdroji ho používá 5 z 10 případů modulu (č. 3, 4, 5, 6, 10).

<a id="symbol-6015b7f1f1cd030d"></a>
#### `_pocet_bls`

**ID:** `SYMBOL-6015b7f1f1cd030d` · **Umístění:** `29–32` · **Role:** pomocná definice

Asynchronní; vstup session. Vrátí počet řádků [`PublicFood`](../backend/modely.md#symbol-6f83780430ce849d) se zdrojem `bls` (`count`, `scalar_one`). Podle výskytu jména ve zdroji ho používají 4 z 10 případů modulu (č. 1, 2, 4, 6).

<a id="symbol-0de33f759ec0e439"></a>
#### `bez_off`

**ID:** `SYMBOL-0de33f759ec0e439` · **Umístění:** `36–40` · **Role:** pomocná definice

Fixture (`pytest.fixture`) s parametrem `monkeypatch`. Docstring: hledání jen v lokálním katalogu, OFF se nevolá. Nahradí [`_can_search_off`](../backend/potraviny-hledani.md#symbol-c08afa6c49b5ccfe) a [`_can_search_off_svet`](../backend/potraviny-hledani.md#symbol-1d290fcc29322e10) lambdami vracejícími `False` (vnořené lambdy, viz tabulku níže) a odstraní proměnnou prostředí `USDA_API_KEY` (`raising=False`). Jménem nebo přes `usefixtures` ji žádají 4 z 10 případů modulu (č. 7, 8, 9, 10).

<a id="symbol-173c78ac5941a770"></a>
#### `test_api_search_tvar_odpovedi_beze_zmeny._off_odpovedel_nic` (vnořená funkce)

**ID:** `SYMBOL-173c78ac5941a770` · **Umístění:** `194–195` · **Role:** pomocná definice · **Vlastník:** [případ 1.10 `test_api_search_tvar_odpovedi_beze_zmeny`](#symbol-3a562521b8b0878e)

Vnořená asynchronní funkce případu; vstupy dotaz, velikost stránky a klíčové `cz`. Vrátí dvojici `"ok"` a prázdný seznam (OFF odpověděl bez výsledků). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 198.

## Modul 2: `test_potraviny_off_2026_10_01.py`

**Zdroj:** `backend/tests/test_potraviny_off_2026_10_01.py`

Serverový modul POTRAVINY-OFF (1. 10. 2026) hlídá podle docstringu tři věci: hledání v Open Food Facts nejdřív s filtrem `cc=cz` a při malém počtu výsledků jedno celosvětové doplnění (deduplikace podle EAN, české výsledky první, nikdy přes limit 10 hledání za minutu), hlavičku User-Agent z nastavení bez vymyšleného kontaktu a měření „nenalezeno“ jen jako agregát s read-only endpointem pro správce za `X-API-Key`. Případy volají [`search_foods`](../backend/potraviny-hledani.md#symbol-d868887fa9ff544f), [`search_foods_detail`](../backend/potraviny-hledani.md#symbol-db6023c73e40f0fe), [`lookup_barcode`](../backend/potraviny-hledani.md#symbol-867b41a53e8d0507), [`lookup_barcode_detail`](../backend/potraviny-hledani.md#symbol-f79704daaed9429d), [`user_agent`](../backend/potraviny-hledani.md#symbol-d355dd90cf15909f) a funkce měření z přijaté reference „nenalezeno“. Síť nahrazuje falešný `httpx.AsyncClient` z továrny [`_off`](#symbol-841f52ed8446fa2a), databázi falešná session [`_FakeDB`](#symbol-5a5bdb2599a15bc1) s výsledkem [`_Vysledek`](#symbol-93e06fda08e9dce1), odpovědi OFF objekt [`_Odp`](#symbol-e5f2c9d3662e3e88) a produkty [`_produkt`](#symbol-4b7a0456113bd07c); volání hledání vybírá [`_hledani`](#symbol-6e6a5691438d2464). Automatická fixture [`_cisty_stav`](#symbol-23bf219cdfa03a52) vyprázdní před každým testem okna omezovačů a přesměruje soubor měření do `tmp_path`. Na začátku modul přes `os.environ.setdefault` nastaví testovací `DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` a `ENVIRONMENT` (jen když v prostředí chybí); hodnoty se neopisují. Konstanty `EAN_A`, `EAN_B` a `EAN_C` (platné EAN-13) a `_PravyKlient` (původní třída `httpx.AsyncClient` pro volání vlastní ASGI aplikace, protože `fls.httpx` je tentýž modul) nemají vlastní identitu. Docstring uvádí, že proti kódu před opravou padá 18 z 22 případů a čtyři pojistky procházejí i předtím; to je historické tvrzení autora, zde se nespouštělo. Docstring také uvádí spuštění s `--noconftest`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`. Modul je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`).

### Dohledatelné test cases

<a id="symbol-94fe4a911e4ad873"></a>
#### 1. Když české hledání nic nenajde, doplní se celosvětové

**ID:** `SYMBOL-94fe4a911e4ad873` · **Funkce:** `163–181` · **Původní název:** `test_hledani_doplni_celosvetove_kdyz_cz_nic_nenajde`

**Příprava:** Falešný klient z [`_off`](#symbol-841f52ed8446fa2a) přes `monkeypatch` místo `fls.httpx.AsyncClient`: české hledání prázdné, celosvětové vrátí jeden produkt s `EAN_B` a 4 g sacharidů; [`search_foods_detail`](../backend/potraviny-hledani.md#symbol-db6023c73e40f0fe) nad [`_FakeDB`](#symbol-5a5bdb2599a15bc1) s dotazem „milbona jogurt“.

**Požadovaný assert contract:** Výsledky obsahují přesně čárový kód `EAN_B` a stav je `odpovedel`. Hledání byla dvě: první s `cc=cz` a `lc=cs`, druhé bez `cc` a s `lc=cs`. Výsledek má zdroj `off`, důvěru `B` nebo `C` a 4,0 g sacharidů na 100 g.

**Meze:** Síť ani databáze se nepoužívají. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-439c0e8eb6365ff2"></a>
#### 2. Deduplikace podle EAN a české výsledky první

**ID:** `SYMBOL-439c0e8eb6365ff2` · **Funkce:** `184–199` · **Původní název:** `test_hledani_dedup_podle_ean_a_cz_prvni`

**Příprava:** Falešný klient z [`_off`](#symbol-841f52ed8446fa2a) přes `monkeypatch` místo `fls.httpx.AsyncClient`: české hledání vrátí produkt `EAN_A` „Jogurt bílý“, celosvětové `EAN_A` s jiným názvem a `EAN_B`; [`search_foods`](../backend/potraviny-hledani.md#symbol-d868887fa9ff544f) s dotazem „jogurt“.

**Požadovaný assert contract:** Pořadí čárových kódů je přesně `EAN_A`, `EAN_B`; první výsledek má český název „Jogurt bílý“, `total` je 2 a `sources` je `["off"]`.

**Meze:** Síť ani databáze se nepoužívají. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-76b9201c1975aa69"></a>
#### 3. Dost českých výsledků: druhé hledání se nevolá

**ID:** `SYMBOL-76b9201c1975aa69` · **Funkce:** `202–212` · **Původní název:** `test_hledani_dost_cz_vysledku_druhe_nevola`

**Příprava:** Počet `dost` je hodnota `fls._OFF_SVET_KDYZ_MENE_NEZ` (výchozí 5, pokud chybí); falešný klient z [`_off`](#symbol-841f52ed8446fa2a) přes `monkeypatch` místo `fls.httpx.AsyncClient` vrátí v českém hledání `dost` produktů; dotaz „rohlík“.

**Požadovaný assert contract:** Proběhlo jedno hledání a výsledků je přesně `dost`.

**Meze:** Docstring řadí případ mezi pojistky původního chování. Hodnoty konstant omezovače se zde nečetly; test je bere ze služby. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-f2020402997b698e"></a>
#### 4. Po chybě českého hledání se celosvětové nezkouší

**ID:** `SYMBOL-f2020402997b698e` · **Funkce:** `215–228` · **Původní název:** `test_hledani_po_chybe_cz_nezkousi_svet`

**Příprava:** Falešný klient z [`_off`](#symbol-841f52ed8446fa2a) přes `monkeypatch` místo `fls.httpx.AsyncClient`: české hledání vrací stav 503; dotaz „rohlík“ přes [`search_foods`](../backend/potraviny-hledani.md#symbol-d868887fa9ff544f).

**Požadovaný assert contract:** Proběhlo jedno hledání a výsledky jsou prázdné. Pokud služba má [`search_foods_detail`](../backend/potraviny-hledani.md#symbol-db6023c73e40f0fe), po vyprázdnění `_off_search_times` vrátí stejný dotaz stav `chyba`.

**Meze:** Podmínka `hasattr` dovoluje projít i bez `search_foods_detail` (docstring: pojistka původního chování). Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-90babe1df8861112"></a>
#### 5. Druhé hledání nepřečerpá limit

**ID:** `SYMBOL-90babe1df8861112` · **Funkce:** `231–245` · **Původní název:** `test_druhe_hledani_neprecerpa_limit_raději_jen_jedno`

**Příprava:** V okně `_off_search_times` je šest časů „teď“; falešný klient z [`_off`](#symbol-841f52ed8446fa2a) přes `monkeypatch` místo `fls.httpx.AsyncClient` s prázdným českým výsledkem; [`search_foods_detail`](../backend/potraviny-hledani.md#symbol-db6023c73e40f0fe) s dotazem „rohlík“.

**Požadovaný assert contract:** Proběhlo jedno hledání, a to s `cc=cz`; v okně je po něm 7 časů; výsledky jsou prázdné a stav `odpovedel`. Docstring: 7 + 1 + rezerva 4 je víc než 10.

**Meze:** Výpočet rezervy se kontroluje jen nepřímo počtem volání. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-6baff4db4ff83a30"></a>
#### 6. Dávka hledání nikdy nepřekročí 10 za minutu

**ID:** `SYMBOL-6baff4db4ff83a30` · **Funkce:** `248–266` · **Původní název:** `test_davka_hledani_nikdy_pres_10_za_minutu`

**Příprava:** Falešný klient z [`_off`](#symbol-841f52ed8446fa2a) přes `monkeypatch` místo `fls.httpx.AsyncClient` s prázdnými výsledky; 15 volání [`search_foods_detail`](../backend/potraviny-hledani.md#symbol-db6023c73e40f0fe) s různými dotazy po sobě.

**Požadovaný assert contract:** Počet hledání se rovná `fls._OFF_SEARCH_MAX_PER_MIN` a ten je 10; českých hledání je aspoň `fls._OFF_SVET_REZERVA` plus počet celosvětových, celosvětových je aspoň jedno a počet stavů `limit` je 15 minus počet českých hledání.

**Meze:** Jen jedna minuta bez posunu času. Hodnoty konstant omezovače se zde nečetly; test je bere ze služby. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-8c9762184853ff98"></a>
#### 7. Při plném limitu se OFF nevolá

**ID:** `SYMBOL-8c9762184853ff98` · **Funkce:** `269–278` · **Původní název:** `test_hledani_plny_limit_off_nevola`

**Příprava:** V okně `_off_search_times` je deset časů „teď“; falešný klient z [`_off`](#symbol-841f52ed8446fa2a) přes `monkeypatch` místo `fls.httpx.AsyncClient`; [`search_foods`](../backend/potraviny-hledani.md#symbol-d868887fa9ff544f) s dotazem „rohlík“.

**Požadovaný assert contract:** Klient nebyl zavolán a výsledky jsou prázdné; pokud služba má [`search_foods_detail`](../backend/potraviny-hledani.md#symbol-db6023c73e40f0fe), vrátí stav `limit`.

**Meze:** Docstring modulu řadí případ mezi pojistky původního chování. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-e28862421bacd921"></a>
#### 8. Sken čárového kódu je celosvětový bez `cc`

**ID:** `SYMBOL-e28862421bacd921` · **Funkce:** `281–291` · **Původní název:** `test_sken_je_celosvetovy_bez_cc`

**Příprava:** Falešný klient z [`_off`](#symbol-841f52ed8446fa2a) přes `monkeypatch` místo `fls.httpx.AsyncClient` se skenem `EAN_B` (stav 200, produkt „Milbona“); [`lookup_barcode`](../backend/potraviny-hledani.md#symbol-867b41a53e8d0507).

**Požadovaný assert contract:** Výsledek má čárový kód `EAN_B` a zdroj `off`; první volání jde na adresu `world.openfoodfacts.org` s cestou `/api/v2/product/` a kódem `EAN_B` s příponou `.json` a nemá parametr `cc`.

**Meze:** Docstring: ověření beze změny chování. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-40d0d78e7bf8a985"></a>
#### 9. Sken 404 je „nenalezeno“, 503 je „OFF neodpověděl“

**ID:** `SYMBOL-40d0d78e7bf8a985` · **Funkce:** `294–305` · **Původní název:** `test_sken_404_je_nenalezeno_503_je_off_neodpovedel`

**Příprava:** Falešný klient z [`_off`](#symbol-841f52ed8446fa2a) přes `monkeypatch` místo `fls.httpx.AsyncClient`: `EAN_A` není ve skenech (odpověď 404 se `status` 0), `EAN_C` vrací 503 bez JSON; [`lookup_barcode_detail`](../backend/potraviny-hledani.md#symbol-f79704daaed9429d) pro oba kódy.

**Požadovaný assert contract:** Pro `EAN_A` dvojice `None` a `nenalezeno`, pro `EAN_C` `None` a `off_neodpovedel`; starý vstup [`lookup_barcode`](../backend/potraviny-hledani.md#symbol-867b41a53e8d0507) pro `EAN_A` vrátí `None`.

**Meze:** Timeout zmíněný v docstringu se zde nesimuluje. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-7195393f0a28dd28"></a>
#### 10. Výchozí User-Agent bez vymyšleného e-mailu

**ID:** `SYMBOL-7195393f0a28dd28` · **Funkce:** `312–316` · **Původní název:** `test_user_agent_vychozi_bez_vymysleneho_emailu`

**Příprava:** Fixture [`_cisty_stav`](#symbol-23bf219cdfa03a52) vyprázdní `off_contact` a `off_user_agent`; volání [`user_agent`](../backend/potraviny-hledani.md#symbol-d355dd90cf15909f).

**Požadovaný assert contract:** Hodnota je `GlucoBite/` s verzí `BACKEND_VERSION` a závorkou „contact not configured“; neobsahuje zavináč, starou nedoručitelnou doménu ani „DM1“.

**Meze:** Hodnota `BACKEND_VERSION` se zde nečetla. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-7446d1cac80a6d25"></a>
#### 11. User-Agent z nastavení

**ID:** `SYMBOL-7446d1cac80a6d25` · **Funkce:** `319–324` · **Původní název:** `test_user_agent_z_nastaveni`

**Příprava:** `monkeypatch` nastaví `settings.off_contact` na testovací kontakt; pak i `settings.off_user_agent` na vlastní řetězec se smyšlenou verzí 9.9 (testovací adresa na ukázkové doméně).

**Požadovaný assert contract:** S kontaktem: `GlucoBite/` s verzí a kontaktem v závorce. S vlastním User-Agentem: [`user_agent`](../backend/potraviny-hledani.md#symbol-d355dd90cf15909f) vrátí přesně nastavený řetězec.

**Meze:** Testovací kontakty se zde neopisují. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-4354d68c5df855d6"></a>
#### 12. Do User-Agentu neproleze CR, LF ani znak mimo Latin-1

**ID:** `SYMBOL-4354d68c5df855d6` · **Funkce:** `327–331` · **Původní název:** `test_user_agent_neproleze_cr_lf_ani_ne_latin1`

**Příprava:** `off_contact` nejdřív obsahuje kontakt s CR LF a vloženou hlavičkou, pak text s emoji.

**Požadovaný assert contract:** V prvním případě výsledek neobsahuje `\r` ani `\n`; ve druhém končí závorkou „contact not configured“.

**Meze:** Jak se CR LF odstraní (vynechání, nebo náhrada), se nekontroluje. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-e72fac090872460d"></a>
#### 13. Hlavička jde do skenu i hledání

**ID:** `SYMBOL-e72fac090872460d` · **Funkce:** `334–342` · **Původní název:** `test_user_agent_jde_do_skenu_i_hledani`

**Příprava:** Testovací kontakt v `off_contact`; falešný klient z [`_off`](#symbol-841f52ed8446fa2a) přes `monkeypatch` místo `fls.httpx.AsyncClient` s prázdnými výsledky; sken `EAN_A` přes [`lookup_barcode_detail`](../backend/potraviny-hledani.md#symbol-f79704daaed9429d) a hledání „rohlík“ s `limit=5`.

**Požadovaný assert contract:** Volání proběhla a každé má hlavičku `User-Agent` rovnou `GlucoBite/` s verzí a kontaktem.

**Meze:** Hlavička se kontroluje jen ve falešném klientu. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-490a605641b8e5e7"></a>
#### 14. Konfigurace má proměnné OFF s prázdným výchozím

**ID:** `SYMBOL-490a605641b8e5e7` · **Funkce:** `345–348` · **Původní název:** `test_config_ma_off_promenne_s_prazdnym_vychozim`

**Příprava:** Bez přípravy; `model_fields` třídy [`Settings`](../backend/zivotni-cyklus.md#symbol-5bbae51ccda0a80e).

**Požadovaný assert contract:** Pole `off_contact` i `off_user_agent` mají výchozí hodnotu prázdný řetězec.

**Meze:** Kontroluje jen deklaraci, ne čtení z prostředí. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-cf7fe4cd383cb896"></a>
#### 15. Platnost EAN a normalizace dotazu

**ID:** `SYMBOL-cf7fe4cd383cb896` · **Funkce:** `355–364` · **Původní název:** `test_ean_platny_a_normalizace_dotazu`

**Příprava:** Bez přípravy; přímá volání [`ean_platny`](../backend/potraviny-nenalezeno.md#symbol-4ca46feca315af9b) a [`normalizuj_dotaz`](../backend/potraviny-nenalezeno.md#symbol-56617d16cc92f750).

**Požadovaný assert contract:** `EAN_A` je platný (vrátí se), kód se špatnou kontrolní číslicí, „12345“ a „abc“ dají `None`. Normalizace zkrátí mezery a převede na malá písmena („rohlík tukový“); dotaz ve tvaru e-mailu, telefonního čísla a EAN dá `None`; „jogurt 2x150 g“ zůstane; dotaz 200 znaků se zkrátí na `fls._NENALEZENO_DOTAZ_MAX`.

**Meze:** Hodnota limitu délky se zde nečetla. Testovací e-mail se neopisuje. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-b87469bea9a29fd5"></a>
#### 16. Měření ukládá jen agregát bez uživatele

**ID:** `SYMBOL-b87469bea9a29fd5` · **Funkce:** `367–395` · **Původní název:** `test_mereni_jen_agregat_bez_uzivatele`

**Příprava:** Fixture [`_cisty_stav`](#symbol-23bf219cdfa03a52) přesměruje soubor do `tmp_path`. Čtyři záznamy skenu (`EAN_A` nenalezeno a OFF neodpověděl, `EAN_B` nalezen, neplatný „12345“) a čtyři hledání (dvakrát normalizovaně stejný dotaz bez výsledku, „chleba“ se 3 výsledky, dotaz ve tvaru e-mailu) přes [`zaznamenej_sken`](../backend/potraviny-nenalezeno.md#symbol-1b1f8315bcc7bc66) a [`zaznamenej_hledani`](../backend/potraviny-nenalezeno.md#symbol-be417107a3be3c9a).

**Požadovaný assert contract:** Přehled [`nenalezeno_prehled`](../backend/potraviny-nenalezeno.md#symbol-a584c81a84352f50) s `top=10`: `celkem` je 4 skeny a 4 hledání; ve skenech je jen `EAN_A` s počtem 2, `off_neodpovedel` 1 a `pocet_off_odpovedel` 1; v hledáních jen „rohlík tukový“ s počtem 2 a `off_neodpovedel` 1. [`nenalezeno_zapis`](../backend/potraviny-nenalezeno.md#symbol-0b349f0c164c4ab6) s `vynutit=True` vrátí `True`; soubor `fls.NENALEZENO_SOUBOR` má klíče přesně `verze`, `od`, `celkem`, `sken` a `hledani`, každá položka přesně `pocet`, `off_neodpovedel`, `prvni` a `posledni`, `prvni` má 10 znaků a `posledni` neobsahuje `T`; text souboru neobsahuje „user“, „seznam“ ani „12345“ v uvozovkách.

**Meze:** Že stav `limit` se počítá jako `off_neodpovedel`, plyne jen z hodnot přehledu; mapování stavů se zde nečetlo. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-ab523f3aedc60142"></a>
#### 17. Měření přežije restart a soubor se při načtení čistí

**ID:** `SYMBOL-ab523f3aedc60142` · **Funkce:** `398–417` · **Původní název:** `test_mereni_prezije_restart_a_soubor_se_cisti`

**Příprava:** Záznam skenu `EAN_A` a hledání „knedlík“, zápis s `vynutit=True`; do souboru se pak podvrhne neplatný EAN, dotaz ve tvaru e-mailu a pole `user_id` u položky „knedlík“; [`_nenalezeno_reset`](../backend/potraviny-nenalezeno.md#symbol-3c5fd58bdb98c227) (simulace restartu).

**Požadovaný assert contract:** Přehled má ve skenech jen `EAN_A`, v hledáních jen „knedlík“ bez `user_id` a `celkem` 1 a 1.

**Meze:** Načtení po restartu se testuje jen resetem paměti v témže procesu. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-6387f765dfc4d94d"></a>
#### 18. Měření má strop a vypadne nejslabší položka

**ID:** `SYMBOL-6387f765dfc4d94d` · **Funkce:** `420–430` · **Původní název:** `test_mereni_ma_strop_vypadne_nejslabsi`

**Příprava:** `fls._NENALEZENO_STROP` nastaven na 3; třikrát „silný dotaz“, pak po jednom „slabý jedna“, „slabý dva“ a „nový“.

**Požadovaný assert contract:** V přehledu jsou přesně 3 dotazy, první je „silný dotaz“ a mezi nimi je „nový“.

**Meze:** Který ze slabých dotazů vypadl, se nekontroluje. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-24e414ae27f51650"></a>
#### 19. Měření nikdy nevyhodí výjimku

**ID:** `SYMBOL-24e414ae27f51650` · **Funkce:** `433–441` · **Původní název:** `test_mereni_nikdy_nevyhodi`

**Příprava:** [`_nenalezeno_cesta`](../backend/potraviny-nenalezeno.md#symbol-f974f0dae9ef9c91) nahrazen vnořenou funkcí [`test_mereni_nikdy_nevyhodi._boom`](#symbol-4b1193cb52cf05ca), která vyhodí `OSError`; reset, záznam skenu a hledání.

**Požadovaný assert contract:** Záznamy výjimku nevyhodí a [`nenalezeno_zapis`](../backend/potraviny-nenalezeno.md#symbol-0b349f0c164c4ab6) s `vynutit=True` vrátí `False`.

**Meze:** Kontroluje jen, že volání doběhnou; obsah paměti se nekontroluje. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-7f5d9b0075db41e6"></a>
#### 20. Router zaznamená sken a hledání a endpoint vrátí přehled

**ID:** `SYMBOL-7f5d9b0075db41e6` · **Funkce:** `469–485` · **Původní název:** `test_router_zaznamena_sken_a_hledani_a_endpoint_vrati_top`

**Příprava:** Vlastní fixture [`_app`](#symbol-a09b2aeb5c24a495) (router potravin, falešná DB, testovací klíč správce); klient [`_klient`](#symbol-b1dff5a63a50027b); falešný klient z [`_off`](#symbol-841f52ed8446fa2a) přes `monkeypatch` místo `fls.httpx.AsyncClient` s prázdnými výsledky. Dvakrát `GET /api/v1/foods/barcode/` s `EAN_A`, jednou hledání „Knedlík Houskový“, pak `GET /api/v1/foods/ops/not-found` s hlavičkou `X-API-Key`.

**Požadovaný assert contract:** Oba skeny vrátí 404, hledání 200 s prázdnými výsledky. Přehled má stav 200, první sken `EAN_A` s počtem 2, první dotaz „knedlík houskový“ a `celkem` 2 skeny a 1 hledání.

**Meze:** Router běží v samostatné aplikaci FastAPI bez middleware hlavní aplikace. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-4959ee73f4f65421"></a>
#### 21. Endpoint pro správce bez platného klíče vrací 401

**ID:** `SYMBOL-4959ee73f4f65421` · **Funkce:** `488–498` · **Původní název:** `test_endpoint_fail_closed_401`

**Příprava:** Fixture [`_app`](#symbol-a09b2aeb5c24a495) a klient [`_klient`](#symbol-b1dff5a63a50027b); požadavky na `/api/v1/foods/ops/not-found` bez klíče, se špatným klíčem, s klíčem mimo ASCII (bajty UTF-8) a po vyprázdnění `settings.status_api_key` s prázdným klíčem.

**Požadovaný assert contract:** Všechny čtyři požadavky vrátí 401.

**Meze:** Kontroluje jen stavový kód. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

<a id="symbol-2410235702754b5f"></a>
#### 22. Cesta pro správce není zastíněná cestou s ID potraviny

**ID:** `SYMBOL-2410235702754b5f` · **Funkce:** `501–505` · **Původní název:** `test_ops_cesta_neni_zastinena_food_id`

**Příprava:** Fixture [`_app`](#symbol-a09b2aeb5c24a495) a klient [`_klient`](#symbol-b1dff5a63a50027b); `GET /api/v1/foods/ops/not-found` bez klíče.

**Požadovaný assert contract:** Stav je 401 a text odpovědi neobsahuje `int_parsing` (docstring: cesta nesmí skončit v cestě s `food_id`).

**Meze:** Pořadí cest v routeru se zde nečetlo. Vazba: bez CALC karty (případ kontroluje import a hledání v katalogu potravin, ne výpočet dávky).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-potraviny-off-2026-10-01"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_potraviny_off_2026_10_01.py` · **Umístění:** `1–505` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje POTRAVINY-OFF, odkazuje na výzkumný dokument a záznam testera (nečteny) a uvádí statické spuštění bez conftestu. Na úrovni modulu nastaví přes `os.environ.setdefault` pět testovacích proměnných prostředí (hodnoty se neopisují), pak importuje `httpx`, `pytest`, `BACKEND_VERSION`, `settings` a `services.food_lookup_service` (alias `fls`) a definuje `_PravyKlient` a tři platné EAN.

<a id="symbol-93e06fda08e9dce1"></a>
#### `_Vysledek`

**ID:** `SYMBOL-93e06fda08e9dce1` · **Umístění:** `62–70` · **Role:** pomocná definice

Třída výsledku falešného dotazu: `scalars` vrátí sebe, `all` prázdný seznam a `scalar` `None` (prázdná cache `public_foods`). Podle výskytu jména ve zdroji ho žádný z 22 případů modulu nevolá přímo; používá ho helper [`_FakeDB`](#symbol-5a5bdb2599a15bc1).

<a id="symbol-6c344334898cbb59"></a>
#### `_Vysledek.scalars` (metoda)

**ID:** `SYMBOL-6c344334898cbb59` · **Umístění:** `63–64` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-93e06fda08e9dce1)

Bez vstupu vrátí stejnou instanci.

<a id="symbol-4ab29034179a8430"></a>
#### `_Vysledek.all` (metoda)

**ID:** `SYMBOL-4ab29034179a8430` · **Umístění:** `66–67` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-93e06fda08e9dce1)

Bez vstupu vrátí prázdný seznam.

<a id="symbol-ccce8b918a01cdca"></a>
#### `_Vysledek.scalar` (metoda)

**ID:** `SYMBOL-ccce8b918a01cdca` · **Umístění:** `69–70` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-93e06fda08e9dce1)

Bez vstupu vrátí `None`.

<a id="symbol-5a5bdb2599a15bc1"></a>
#### `_FakeDB`

**ID:** `SYMBOL-5a5bdb2599a15bc1` · **Umístění:** `73–86` · **Role:** pomocná definice

Falešná session; docstring: prázdná cache `public_foods`, zápisy jen sbírá do seznamu `pridano`. Podle výskytu jména ve zdroji ho používá 10 z 22 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 13); dále helper [`_app`](#symbol-a09b2aeb5c24a495).

<a id="symbol-b1d8a1ed0701ff91"></a>
#### `_FakeDB.__init__` (metoda)

**ID:** `SYMBOL-b1d8a1ed0701ff91` · **Umístění:** `76–77` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-5a5bdb2599a15bc1)

Založí prázdný seznam `pridano`.

<a id="symbol-98502c80fe6b80e0"></a>
#### `_FakeDB.execute` (metoda)

**ID:** `SYMBOL-98502c80fe6b80e0` · **Umístění:** `79–80` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-5a5bdb2599a15bc1)

Asynchronní; libovolné argumenty ignoruje a vrátí nový [`_Vysledek`](#symbol-93e06fda08e9dce1).

<a id="symbol-7794e5b30eae84a4"></a>
#### `_FakeDB.add` (metoda)

**ID:** `SYMBOL-7794e5b30eae84a4` · **Umístění:** `82–83` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-5a5bdb2599a15bc1)

Vstup objekt; připojí ho do `pridano`.

<a id="symbol-59c4697bec7bda6f"></a>
#### `_FakeDB.commit` (metoda)

**ID:** `SYMBOL-59c4697bec7bda6f` · **Umístění:** `85–86` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-5a5bdb2599a15bc1)

Asynchronní; nic nedělá.

<a id="symbol-e5f2c9d3662e3e88"></a>
#### `_Odp`

**ID:** `SYMBOL-e5f2c9d3662e3e88` · **Umístění:** `89–97` · **Role:** pomocná definice

Falešná odpověď HTTP se stavovým kódem a tělem. Podle výskytu jména ve zdroji ho používají 2 z 22 případů modulu (č. 8, 9); dále helper [`_off`](#symbol-841f52ed8446fa2a).

<a id="symbol-91c9d6896d1066af"></a>
#### `_Odp.__init__` (metoda)

**ID:** `SYMBOL-91c9d6896d1066af` · **Umístění:** `90–92` · **Role:** pomocná definice · **Vlastník:** [`_Odp`](#symbol-e5f2c9d3662e3e88)

Vstupy stavový kód a tělo; uloží je do `status_code` a `_body`.

<a id="symbol-0674343a8c3544b5"></a>
#### `_Odp.json` (metoda)

**ID:** `SYMBOL-0674343a8c3544b5` · **Umístění:** `94–97` · **Role:** pomocná definice · **Vlastník:** [`_Odp`](#symbol-e5f2c9d3662e3e88)

Vrátí tělo; když je tělo `None`, vyhodí `ValueError` (odpověď bez JSON).

<a id="symbol-4b7a0456113bd07c"></a>
#### `_produkt`

**ID:** `SYMBOL-4b7a0456113bd07c` · **Umístění:** `100–102` · **Role:** pomocná definice

Vstupy kód, jméno a sacharidy (výchozí 10,0). Vrátí slovník produktu OFF s `code`, `product_name`, `completeness` 0,9 a `nutriments` se `carbohydrates_100g`. Podle výskytu jména ve zdroji ho používá 7 z 22 případů modulu (č. 1, 2, 3, 4, 5, 7, 8).

<a id="symbol-841f52ed8446fa2a"></a>
#### `_off`

**ID:** `SYMBOL-841f52ed8446fa2a` · **Umístění:** `105–133` · **Role:** pomocná definice

Továrna falešného `httpx.AsyncClient`; vstupy seznam volání a klíčové `cz`, `svet`, `status_cz`, `status_svet` (výchozí 200) a `sken`. Vrátí vnořenou třídu [`_off._K`](#symbol-48da553241082741); docstring: rozliší české hledání (`cc=cz`) od celosvětového. Podle výskytu jména ve zdroji ho používá 11 z 22 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 13, 20).

<a id="symbol-48da553241082741"></a>
#### `_off._K` (vnořená třída)

**ID:** `SYMBOL-48da553241082741` · **Umístění:** `109–131` · **Role:** pomocná definice · **Vlastník:** [`_off`](#symbol-841f52ed8446fa2a)

Vnořená třída továrny: asynchronní kontextový správce s metodou `get`, který zaznamenává volání do seznamu z továrny. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_off`) na ř. 133.

<a id="symbol-0ebdcd319b7ca197"></a>
#### `_off._K.__init__` (metoda)

**ID:** `SYMBOL-0ebdcd319b7ca197` · **Umístění:** `110–111` · **Role:** pomocná definice · **Vlastník:** [`_off._K`](#symbol-48da553241082741)

Libovolné argumenty ignoruje.

<a id="symbol-e57f456100b5e12a"></a>
#### `_off._K.__aenter__` (metoda)

**ID:** `SYMBOL-e57f456100b5e12a` · **Umístění:** `113–114` · **Role:** pomocná definice · **Vlastník:** [`_off._K`](#symbol-48da553241082741)

Asynchronní; vrátí sebe.

<a id="symbol-7e219dd842a8c83f"></a>
#### `_off._K.__aexit__` (metoda)

**ID:** `SYMBOL-7e219dd842a8c83f` · **Umístění:** `116–117` · **Role:** pomocná definice · **Vlastník:** [`_off._K`](#symbol-48da553241082741)

Asynchronní; vrátí `False` (výjimky nepotlačí).

<a id="symbol-ecf8ee9e4705c590"></a>
#### `_off._K.get` (metoda)

**ID:** `SYMBOL-ecf8ee9e4705c590` · **Umístění:** `119–131` · **Role:** pomocná definice · **Vlastník:** [`_off._K`](#symbol-48da553241082741)

Asynchronní; vstupy URL, `params` a `headers`. Zaznamená URL, parametry a hlavičky. Pro `search.pl` vrátí [`_Odp`](#symbol-e5f2c9d3662e3e88) s produkty `cz` a stavem `status_cz`, když `cc` je `cz`, jinak produkty `svet` se stavem `status_svet`. Pro cestu `/api/v2/product/` vrátí odpověď ze `sken` podle kódu (bez přípony `.json`), a když chybí, 404 se `status` 0. Jinak 404 s prázdným tělem.

<a id="symbol-23bf219cdfa03a52"></a>
#### `_cisty_stav`

**ID:** `SYMBOL-23bf219cdfa03a52` · **Umístění:** `137–152` · **Role:** pomocná definice

Automatická fixture (`autouse=True`) s parametry `monkeypatch` a `tmp_path`; docstring: prázdné minutové okno a prázdné měření v dočasném souboru. Vyprázdní `fls._off_search_times` a `fls._off_product_times` (komentář U7-1, `raising=False`), cestu souboru měření [`_nenalezeno_cesta`](../backend/potraviny-nenalezeno.md#symbol-f974f0dae9ef9c91) nahradí lambdou na `food_not_found.json` v `tmp_path` (vnořená lambda, viz tabulku níže), zavolá [`_nenalezeno_reset`](../backend/potraviny-nenalezeno.md#symbol-3c5fd58bdb98c227) (nebo náhradní lambdu, když funkce chybí) a pokud nastavení má pole `off_contact`, vyprázdní `off_contact` a `off_user_agent`. Po testu reset zopakuje. Komentář: `raising=False` a `getattr`, aby test proti kódu před opravou padal na svém tvrzení, ne na fixture. Jménem ji žádný případ nežádá; jako automatická platí pro celý modul.

<a id="symbol-6e6a5691438d2464"></a>
#### `_hledani`

**ID:** `SYMBOL-6e6a5691438d2464` · **Umístění:** `155–156` · **Role:** pomocná definice

Vstup seznam volání; vrátí jen volání, jejichž URL obsahuje `search.pl`. Podle výskytu jména ve zdroji ho používá 5 z 22 případů modulu (č. 1, 3, 4, 5, 6).

<a id="symbol-4b1193cb52cf05ca"></a>
#### `test_mereni_nikdy_nevyhodi._boom` (vnořená funkce)

**ID:** `SYMBOL-4b1193cb52cf05ca` · **Umístění:** `435–436` · **Role:** pomocná definice · **Vlastník:** [případ 2.19 `test_mereni_nikdy_nevyhodi`](#symbol-24e414ae27f51650)

Vnořená funkce případu bez vstupu; vyhodí `OSError` („disk“). Nahrazuje cestu souboru měření. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 19) na ř. 437.

<a id="symbol-a09b2aeb5c24a495"></a>
#### `_app`

**ID:** `SYMBOL-a09b2aeb5c24a495` · **Umístění:** `447–462` · **Role:** pomocná definice

Fixture (`pytest.fixture`) s parametrem `monkeypatch`. Sestaví samostatnou aplikaci FastAPI s routerem `routers.foods` pod prefixem `/api/v1`, závislost [`get_db`](../backend/zivotni-cyklus.md#symbol-a9f89997e42fcb3f) nahradí vnořenou funkcí [`_app._db`](#symbol-a5237c65d664ef11), odstraní `USDA_API_KEY` a nastaví `settings.status_api_key` na testovací klíč (hodnota se neopisuje). Vrátí aplikaci. Jménem nebo přes `usefixtures` ji žádají 3 z 22 případů modulu (č. 20, 21, 22).

<a id="symbol-a5237c65d664ef11"></a>
#### `_app._db` (vnořená funkce)

**ID:** `SYMBOL-a5237c65d664ef11` · **Umístění:** `456–457` · **Role:** pomocná definice · **Vlastník:** [`_app`](#symbol-a09b2aeb5c24a495)

Vnořená asynchronní generátorová funkce bez vstupu; vrátí (`yield`) nový [`_FakeDB`](#symbol-5a5bdb2599a15bc1). Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_app`) na ř. 459.

<a id="symbol-b1dff5a63a50027b"></a>
#### `_klient`

**ID:** `SYMBOL-b1dff5a63a50027b` · **Umístění:** `465–466` · **Role:** pomocná definice

Vstup aplikace; vrátí `_PravyKlient` (původní `httpx.AsyncClient`) nad `httpx.ASGITransport` aplikace se základní adresou `http://t`. Podle výskytu jména ve zdroji ho používají 3 z 22 případů modulu (č. 20, 21, 22).

## Modul 3: `test_prah_sundan_anonymizace_2026_09_18.py`

**Zdroj:** `backend/tests/test_prah_sundan_anonymizace_2026_09_18.py`

Serverový modul z 18. 9. 2026 zamyká rozhodnutí majitele sundat v dohledovém centru práh k-anonymity (k ≥ 5) a místo schovávání souhrnů je anonymizovat; zároveň hlídá strojovou pojistku, která si při druhém skutečném pacientovi vyžádá novou revizi soukromí. Případy volají funkce služby `admin_dashboard_service` (alias `ads`) [`suppress_aggregate`](../dohled/server-jadro.md#symbol-0a7acb186ac3cf3e), [`anonymization_meta`](../dohled/server-jadro.md#symbol-2625976f4bfd8435) a [`privacy_review_state`](../dohled/server-jadro.md#symbol-9310a30a875b17dc) a čtou její konstanty `K_THRESHOLD`, `AGGREGATE_K_SUPPRESSION`, `ANONYMIZATION_MODE` a `PRIVACY_REVIEW_PATIENT_LIMIT`; poslední případ volá [`pseudonym`](../backend/dohled-pacientu.md#symbol-1096197f59a7090b). Před importem modul přes `os.environ.setdefault` nastaví testovací `DATABASE_URL` a `JWT_SECRET_KEY` (jen když v prostředí chybí); hodnoty se neopisují. Docstring cituje majitele a uvádí, že nic z toho nesahá na výpočet dávky, IOB, prahy ani alarmovou logiku. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní, bez databáze.

### Dohledatelné test cases

<a id="symbol-0a61b6c74a3eadbc"></a>
#### 1. Práh je sundaný, ne snížený

**ID:** `SYMBOL-0a61b6c74a3eadbc` · **Funkce:** `41–49` · **Původní název:** `test_prah_je_sundany_ne_snizeny`

**Příprava:** Bez přípravy; čtení konstant služby.

**Požadovaný assert contract:** `K_THRESHOLD` je 5 a `AGGREGATE_K_SUPPRESSION` je `False`.

**Meze:** Docstring zdůvodňuje, proč se práh nesnižuje; test kontroluje jen dvě konstanty. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-ed29172471120993"></a>
#### 2. Pod prahem se souhrn už neschovává

**ID:** `SYMBOL-ed29172471120993` · **Funkce:** `52–55` · **Původní název:** `test_suppress_aggregate_pod_prahem_uz_neschovava`

**Příprava:** Kohorty 0, 1, 2, 4, 5 a 100.

**Požadovaný assert contract:** [`suppress_aggregate`](../dohled/server-jadro.md#symbol-0a7acb186ac3cf3e) vrátí pro každou `False`.

**Meze:** Jen výchozí stav vypínače. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-4d2bc8b3650a0c91"></a>
#### 3. Neznámá kohorta není důvod schovávat

**ID:** `SYMBOL-4d2bc8b3650a0c91` · **Funkce:** `58–64` · **Původní název:** `test_suppress_aggregate_nevydava_nevim_za_suppression`

**Příprava:** Kohorta `None` (kohortu neumíme spočítat).

**Požadovaný assert contract:** [`suppress_aggregate`](../dohled/server-jadro.md#symbol-0a7acb186ac3cf3e) vrátí `False`.

**Meze:** Že volající z toho udělá stav `unknown`, říká docstring; volající se zde nečte. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-f8d52455fcd5d0f1"></a>
#### 4. Vypínač vrátí původní chování jedním řádkem

**ID:** `SYMBOL-f8d52455fcd5d0f1` · **Funkce:** `67–78` · **Původní název:** `test_vypinac_vraci_puvodni_chovani_jednim_radkem`

**Příprava:** `monkeypatch` nastaví `AGGREGATE_K_SUPPRESSION` na `True`.

**Požadovaný assert contract:** [`suppress_aggregate`](../dohled/server-jadro.md#symbol-0a7acb186ac3cf3e) vrátí `True` pro kohorty 1 a 4, `False` pro 5 a `True` pro `None` (komentář: se zapnutým schováváním je „nevíme“ fail-closed).

**Meze:** Že návrat je opravdu jeden řádek, test nekontroluje; ověřuje jen chování funkce po přepnutí konstanty. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-196f74c044fe1c30"></a>
#### 5. Metadata anonymizace řeknou, že jde o jednoho člověka

**ID:** `SYMBOL-196f74c044fe1c30` · **Funkce:** `85–94` · **Původní název:** `test_anonymization_meta_rekne_ze_je_to_jeden_clovek`

**Příprava:** Kohorta 1.

**Požadovaný assert contract:** [`anonymization_meta`](../dohled/server-jadro.md#symbol-2625976f4bfd8435) vrátí `single_subject` `True`, `below_k` `True`, `cohort_size` 1 a `mode` rovné `ANONYMIZATION_MODE`.

**Meze:** Jak obrazovka metadata zobrazí, se zde nečte. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-2a4abf8a6f86671b"></a>
#### 6. Prázdná kohorta není jeden člověk

**ID:** `SYMBOL-2a4abf8a6f86671b` · **Funkce:** `97–105` · **Původní název:** `test_anonymization_meta_prazdna_kohorta_neni_jeden_clovek`

**Příprava:** Kohorta 0.

**Požadovaný assert contract:** `single_subject` je `False` a `cohort_size` 0.

**Meze:** Hodnota `below_k` se zde nekontroluje. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-5966d6a12d798b00"></a>
#### 7. Nad prahem jde opravdu o agregát

**ID:** `SYMBOL-5966d6a12d798b00` · **Funkce:** `108–111` · **Původní název:** `test_anonymization_meta_nad_prahem_uz_je_opravdu_agregat`

**Příprava:** Kohorta 7.

**Požadovaný assert contract:** `single_subject` i `below_k` jsou `False`.

**Meze:** Jedna hodnota nad prahem. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-fca5de09d29f88fe"></a>
#### 8. Neznámá kohorta zůstane neznámá

**ID:** `SYMBOL-fca5de09d29f88fe` · **Funkce:** `114–119` · **Původní název:** `test_anonymization_meta_nevi_zustava_nevim`

**Příprava:** Kohorta `None`.

**Požadovaný assert contract:** `single_subject`, `below_k` i `cohort_size` jsou `None`.

**Meze:** Klíč `mode` se zde nekontroluje. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-610ad5ede8442dcd"></a>
#### 9. Způsob anonymizace je verzovaný

**ID:** `SYMBOL-610ad5ede8442dcd` · **Funkce:** `122–124` · **Původní název:** `test_anonymization_mode_je_verzovany`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `ANONYMIZATION_MODE` končí příponou `_v1`.

**Meze:** Kontroluje jen příponu, ne obsah režimu. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-305364d22dffdff2"></a>
#### 10. Jeden pacient revizi nevyžaduje

**ID:** `SYMBOL-305364d22dffdff2` · **Funkce:** `131–134` · **Původní název:** `test_jeden_pacient_revizi_nevyzaduje`

**Příprava:** Počty pacientů 0 a 1.

**Požadovaný assert contract:** [`privacy_review_state`](../dohled/server-jadro.md#symbol-9310a30a875b17dc) vrátí v obou případech `not_required`.

**Meze:** Bez parametru `confirmed_for`. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-adb186ea82d2d185"></a>
#### 11. Druhý skutečný pacient spustí revizi

**ID:** `SYMBOL-adb186ea82d2d185` · **Funkce:** `137–150` · **Původní název:** `test_druhy_skutecny_pacient_spusti_revizi`

**Příprava:** Počty pacientů 2 a 17 s `confirmed_for=None` a 3 bez tohoto parametru.

**Požadovaný assert contract:** [`privacy_review_state`](../dohled/server-jadro.md#symbol-9310a30a875b17dc) vrátí ve všech třech voláních `required`.

**Meze:** Docstring (T1-29 / O14 A, 29. 9. 2026) uvádí, že s potvrzením se pojistka posouvá na třetího pacienta a zamyká to jiný testový modul; ten není v této dávce a potvrzená varianta se zde nevolá. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-1567c651ecc8b89f"></a>
#### 12. Neznámý počet pacientů není poplach ani zelená

**ID:** `SYMBOL-1567c651ecc8b89f` · **Funkce:** `153–160` · **Původní název:** `test_neznamy_pocet_pacientu_neni_poplach_ani_zelena`

**Příprava:** Počet pacientů `None`.

**Požadovaný assert contract:** [`privacy_review_state`](../dohled/server-jadro.md#symbol-9310a30a875b17dc) vrátí `unknown`.

**Meze:** Tři stavy funkce jsou pokryté případy 10 až 12. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-c71225878f45d46f"></a>
#### 13. Limit je jeden pacient

**ID:** `SYMBOL-c71225878f45d46f` · **Funkce:** `163–165` · **Původní název:** `test_limit_je_jeden_pacient`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `PRIVACY_REVIEW_PATIENT_LIMIT` je 1.

**Meze:** Kontroluje jen konstantu. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-c973111664742d56"></a>
#### 14. Řez po pacientech zůstává bez k-anonymity

**ID:** `SYMBOL-c973111664742d56` · **Funkce:** `172–185` · **Původní název:** `test_per_pacientsky_rez_zustava_bez_k_anonymity`

**Příprava:** Import [`pseudonym`](../backend/dohled-pacientu.md#symbol-1096197f59a7090b) uvnitř případu; pseudonym pacienta 1 a 2 se solí „test“.

**Požadovaný assert contract:** Štítek pacienta 1 začíná `P-` a má 8 znaků; druhé volání se stejným vstupem dá stejný štítek a pacient 2 jiný.

**Meze:** Docstring tvrdí, že v řezu `/patients` není žádná zdravotní hodnota a že balík na `/patients` nesahá; test kontroluje jen pseudonym, řez samotný se zde nečte. Vazba: bez CALC karty (případ kontroluje jen tvar a stabilitu pseudonymu, ne hranici revize soukromí).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-prah-sundan-anonymizace-2026-09-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_prah_sundan_anonymizace_2026_09_18.py` · **Umístění:** `1–185` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje rozhodnutí majitele z 18. 9. 2026 (zápis v `docs/BACKLOG.md`, nečten), vysvětluje anonymizaci místo schovávání a pojistku na druhého pacienta (`privacy_review_state`). Na úrovni modulu nastaví dvě testovací proměnné prostředí (hodnoty se neopisují) a importuje `services.admin_dashboard_service` jako `ads`.

## Modul 4: `test_prepinac_c3_je_videt_2026_09_19.py`

**Zdroj:** `backend/tests/test_prepinac_c3_je_videt_2026_09_19.py`

Serverový modul z 19. 9. 2026 vznikl podle docstringu z nálezu, že přepínač varianty C3 `RECONSENT_ZASTAVIT_PO_LHUTE` (zastavení zpracování po lhůtě pro nový souhlas) se neobjevoval v žádném výstupu, takže by po přepnutí nešlo poznat, jestli platí. Případy volají [`_reconsent_stav`](../dohled/server-souhlasy-studie.md#symbol-8fe8fb72f0ba50ec) z `admin_dashboard_service` (import uvnitř případu) a hlídají, že blok `reconsent` nese stav přepínače jako `bool`, a poslední případ čte šablonu dohledu `admin-dashboard/app/templates/accounts_consents.html` (podle [přijaté reference stránky účtů](../dohled/accounts-stranka.md)). Nastavení přepíná helper [`_rc`](#symbol-f599aa6ddd68315e). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Asynchronní případy mají dekorátor `pytest.mark.asyncio`. Podle docstringu jde o tutéž třídu chyby jako dřív u `ALERTING_ENABLED` (nastavení není důkaz o chování).

### Dohledatelné test cases

<a id="symbol-793385c8c7e2020e"></a>
#### 1. Stav přepínače je ve větvích bez účtů a bez seznamu

**ID:** `SYMBOL-793385c8c7e2020e` · **Funkce:** `43–63` · **Dekorátor:** ř. 41–42 · **Původní název:** `test_prepinac_jde_precist_ve_VSECH_vetvich`

**Příprava:** Parametrizace `zapnuto` (`True`, `False`); helper [`_rc`](#symbol-f599aa6ddd68315e) nastaví `reconsent_zastavit_po_lhute` na danou hodnotu a lhůtu 10 dní. [`_reconsent_stav`](../dohled/server-souhlasy-studie.md#symbol-8fe8fb72f0ba50ec) se volá dvakrát bez session: se seznamem účtů `None` (větev „nevíme“) a s prázdným seznamem (žádný aktivní účet).

**Požadovaný assert contract:** V obou výsledcích je `zastavuje_po_lhute` identicky rovno parametru `zapnuto`.

**Meze:** Docstring mluví o čtyřech větvích `return` (nevíme, žádný účet, žádná aktivní verze, spočítáno) a o tom, že stav musí být v každé; kód ověřuje jen první dvě, větev při chybě dotazu je v případu 2 a zbylé dvě se nevolají. Platí kód (FIND-D3-1781). Vazba: bez CALC karty (případ kontroluje, že stav přepínače zastavení po lhůtě je vidět v bloku dohledu nebo v šabloně, ne výpočet).

<a id="symbol-5205f1d83eafac8c"></a>
#### 2. Při chybě dotazu se přepínač neztratí

**ID:** `SYMBOL-5205f1d83eafac8c` · **Funkce:** `67–86` · **Dekorátor:** ř. 66 · **Původní název:** `test_pri_chybe_dotazu_se_prepinac_NEZTRATI`

**Příprava:** Helper [`_rc`](#symbol-f599aa6ddd68315e) nastaví `reconsent_zastavit_po_lhute` na `True`; vnořená třída [`test_pri_chybe_dotazu_se_prepinac_NEZTRATI._RozbitaDb`](#symbol-25cd57da1ae2f095) vyhodí při `execute` `RuntimeError`; volání se seznamem účtů 1, 2 a 3.

**Požadovaný assert contract:** `zastavuje_po_lhute` je `True` (docstring: fail-open větev vrací `prazdno` a i v ní musí stav být).

**Meze:** Ostatní pole výsledku se nekontrolují. Vazba: bez CALC karty (případ kontroluje, že stav přepínače zastavení po lhůtě je vidět v bloku dohledu nebo v šabloně, ne výpočet).

<a id="symbol-31c5334c5e8731ad"></a>
#### 3. Ven jde jen `bool` a nic z konfigurace navíc

**ID:** `SYMBOL-31c5334c5e8731ad` · **Funkce:** `90–108` · **Dekorátor:** ř. 89 · **Původní název:** `test_ven_jde_jen_bool_a_nic_z_konfigurace_navic`

**Příprava:** Helper [`_rc`](#symbol-f599aa6ddd68315e) nastaví `reconsent_zastavit_po_lhute` na `True`; volání s prázdným seznamem účtů.

**Požadovaný assert contract:** Klíče výsledku jsou podmnožinou `lhuta_dnu`, `zastavuje_po_lhute`, `ceka`, `po_lhute` a `nejdele_ceka_dnu`; `zastavuje_po_lhute` je instance `bool`.

**Meze:** Kontroluje jen jednu větev (žádný aktivní účet). Vazba: bez CALC karty (případ kontroluje, že stav přepínače zastavení po lhůtě je vidět v bloku dohledu nebo v šabloně, ne výpočet).

<a id="symbol-9966ac25aa2da153"></a>
#### 4. Přepínač je nezávislý na lhůtě

**ID:** `SYMBOL-9966ac25aa2da153` · **Funkce:** `112–128` · **Dekorátor:** ř. 111 · **Původní název:** `test_prepinac_je_nezavisly_na_lhute`

**Příprava:** Helper [`_rc`](#symbol-f599aa6ddd68315e) nastaví `reconsent_zastavit_po_lhute` na `True` a lhůtu `None`; volání s prázdným seznamem účtů.

**Požadovaný assert contract:** `zastavuje_po_lhute` je `True`, `lhuta_dnu` `None` a `po_lhute` `None` (bez lhůty nejde říct, kdo ji překročil, ani 0).

**Meze:** Jen větev bez aktivních účtů. Vazba: bez CALC karty (případ kontroluje, že stav přepínače zastavení po lhůtě je vidět v bloku dohledu nebo v šabloně, ne výpočet).

<a id="symbol-6df1e3b722c1b29f"></a>
#### 5. Šablona dohledu ten řádek opravdu kreslí

**ID:** `SYMBOL-6df1e3b722c1b29f` · **Funkce:** `131–154` · **Původní název:** `test_sablona_dohledu_ten_radek_opravdu_kresli`

**Příprava:** Cesta o dvě úrovně nad `backend/tests/` do `admin-dashboard/app/templates/accounts_consents.html`; když soubor chybí (jiný layout repozitáře), případ se přeskočí přes `pytest.skip`.

**Požadovaný assert contract:** Text šablony obsahuje `reconsent.zastavuje_po_lhute` a popisek „Zastavuje po lhůtě“.

**Meze:** Kontroluje jen přítomnost textu v šabloně, ne vykreslení. Šablona se zde nečetla. Vazba: bez CALC karty (případ kontroluje, že stav přepínače zastavení po lhůtě je vidět v bloku dohledu nebo v šabloně, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-prepinac-c3-je-videt-2026-09-19"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_prepinac_c3_je_videt_2026_09_19.py` · **Umístění:** `1–154` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Má hlavičku kódování UTF-8 a docstring s nálezem z 19. 9. 2026 (přepínač C3 nebyl vidět v `/api/health/ops` ani v dohledu). Importuje `pytest` a `settings` z `config`; službu dohledu importují až případy.

<a id="symbol-f599aa6ddd68315e"></a>
#### `_rc`

**ID:** `SYMBOL-f599aa6ddd68315e` · **Umístění:** `30–38` · **Role:** pomocná definice

Vstupy `monkeypatch`, klíčové `zapnuto` a `lhuta` (výchozí 10). Přes `monkeypatch` nastaví `settings.reconsent_zastavit_po_lhute` a `settings.reconsent_lhuta_dnu` a vrátí dvojici `(zapnuto, lhuta)`. Docstring tvrdí, že vrátí blok `reconsent` z dohledového servisu pro prázdný seznam účtů (rychlá větev bez dotazu do DB); kód službu nevolá a blok nevrací, platí kód (FIND-D3-1780). Návratovou hodnotu žádný případ nepoužívá. Podle výskytu jména ve zdroji ho používají 4 z 5 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-25cd57da1ae2f095"></a>
#### `test_pri_chybe_dotazu_se_prepinac_NEZTRATI._RozbitaDb` (vnořená třída)

**ID:** `SYMBOL-25cd57da1ae2f095` · **Umístění:** `78–80` · **Role:** pomocná definice · **Vlastník:** [případ 4.2 `test_pri_chybe_dotazu_se_prepinac_NEZTRATI`](#symbol-5205f1d83eafac8c)

Vnořená třída případu: falešná session, jejíž dotaz vždy selže. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 82.

<a id="symbol-9fa52c60ce820fd8"></a>
#### `test_pri_chybe_dotazu_se_prepinac_NEZTRATI._RozbitaDb.execute` (metoda)

**ID:** `SYMBOL-9fa52c60ce820fd8` · **Umístění:** `79–80` · **Role:** pomocná definice · **Vlastník:** [`test_pri_chybe_dotazu_se_prepinac_NEZTRATI._RozbitaDb`](#symbol-25cd57da1ae2f095)

Asynchronní; libovolné argumenty, vždy vyhodí `RuntimeError` („DB mimo“).

## Modul 5: `test_presna_nula_2026_09_25.py`

**Zdroj:** `backend/tests/test_presna_nula_2026_09_25.py`

Serverový modul C05 (25. 9. 2026) hlídá rozhodnutí majitele Q5 A: přesná nula návrhu dávky znamená „0 U, další inzulin není potřeba“ bez výzvy k jídlu, záporný výsledek vede k výzvě k jídlu. Docstring vysvětluje, že dřív větev ICR posílala i přesnou nulu do odpovědi „sněz ~5 g“ a že výsledek −0,0 rozhodoval znaménkem plovoucí nuly; pásmo přesné nuly je `−0,05 < x < +0,05`. Případy volají [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) přes helper [`_navrh`](#symbol-1f85fd9307f5c741) nad skutečnou testovací databází s profilem z [`_profil`](#symbol-c852f76006a0fe2f); serverové IOB nahrazuje továrna [`_server_iob`](#symbol-16c6403cb8423d6b) a průměrný TDD továrna [`_tdd`](#symbol-3b25a3a9d74f9249). Kladnou nulu ověřuje [`_kladna_nula`](#symbol-ed1eaa6289472e35). Výpočet dávky ani IOB tato stránka nemění ani nehodnotí; popisuje jen, co případy požadují. Docstring uvádí spuštění přes `scripts/dev-sandbox-postgres.sh` (nečteno). Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-fe50a04dfe86a5ed"></a>
#### 1. Oběd 30 g, IOB 3 U, glykémie na cíli: 0 U bez výzvy k jídlu

**ID:** `SYMBOL-fe50a04dfe86a5ed` · **Funkce:** `84–104` · **Původní název:** `test_obed_30g_iob_3u_na_cili_je_0u_bez_vyzvy_k_jidlu`

**Příprava:** serverové IOB [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) nahrazené přes [`_server_iob`](#symbol-16c6403cb8423d6b) hodnotou 3,0 U; profil z [`_profil`](#symbol-c852f76006a0fe2f) (ICR 10, ISF 2, cíl 6 mmol/l); návrh pro 30 g sacharidů, IOB 3,0 U a CGM 6,0 mmol/l.

**Požadovaný assert contract:** `eat_carbs_instead` je `False` (nebo chybí) a `recommended_carbs_g` `None`; `suggested_dose` je 0 a kladná nula; dávka `icr_suggestion` je 0; v `breakdown.guardrails_applied` není `M279_eat_carbs`; `no_more_insulin_needed` je `True` a `reason` obsahuje „není potřeba“. Uložený řádek [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0) podle `suggestion_id` má dávku 0 a mezi spuštěnými guardraily není `M279_eat_carbs`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-bab72c6220448b3a"></a>
#### 2. Oběd 30 g, IOB 3,5 U: záporná potřeba, výzva k jídlu zůstává

**ID:** `SYMBOL-bab72c6220448b3a` · **Funkce:** `107–115` · **Původní název:** `test_obed_30g_iob_3_5u_zaporne_vyzva_k_jidlu_zustava`

**Příprava:** serverové IOB [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) nahrazené přes [`_server_iob`](#symbol-16c6403cb8423d6b) hodnotou 3,5 U; profil z [`_profil`](#symbol-c852f76006a0fe2f) (ICR 10, ISF 2, cíl 6 mmol/l); 30 g sacharidů.

**Požadovaný assert contract:** `eat_carbs_instead` je `True`, `suggested_dose` 0, `recommended_carbs_g` aspoň 5 a `no_more_insulin_needed` není `True`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-21609352cb5f44f5"></a>
#### 3. Kladná potřeba se nemění

**ID:** `SYMBOL-21609352cb5f44f5` · **Funkce:** `118–125` · **Původní název:** `test_kladna_potreba_se_nemeni`

**Příprava:** serverové IOB [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) nahrazené přes [`_server_iob`](#symbol-16c6403cb8423d6b) hodnotou 2,0 U; profil z [`_profil`](#symbol-c852f76006a0fe2f) (ICR 10, ISF 2, cíl 6 mmol/l); 30 g sacharidů.

**Požadovaný assert contract:** `suggested_dose` je 1,0; `eat_carbs_instead` je `False` (nebo chybí) a `no_more_insulin_needed` není `True`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-75d994548bc59b9b"></a>
#### 4. Minus nula ve větvi ICR je 0 U bez výzvy

**ID:** `SYMBOL-75d994548bc59b9b` · **Funkce:** `130–140` · **Původní název:** `test_minus_nula_v_icr_vetvi_je_0u_bez_vyzvy`

**Příprava:** Nejdřív aserce, že v Pythonu `round(2.0 + -1.1 + -0.9 + 0.0, 1)` má textový tvar `-0.0`. Pak serverové IOB [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) nahrazené přes [`_server_iob`](#symbol-16c6403cb8423d6b) hodnotou 0,9 U; profil s ISF 1,0; 20 g sacharidů, IOB 0,9 U a CGM 4,9 mmol/l.

**Požadovaný assert contract:** `eat_carbs_instead` je `False` (nebo chybí); `suggested_dose` i dávka `icr_suggestion` jsou kladná nula; `no_more_insulin_needed` je `True`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Rozpis výpočtu −0,0 je jen v docstringu. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-e9800388916fcff8"></a>
#### 5. Minus nula ve větvi MIDI je kladná nula

**ID:** `SYMBOL-e9800388916fcff8` · **Funkce:** `143–161` · **Původní název:** `test_minus_nula_v_midi_vetvi_je_kladna_nula`

**Příprava:** serverové IOB [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) nahrazené přes [`_server_iob`](#symbol-16c6403cb8423d6b) hodnotou 0,9 U; profil s ISF 1,0; pro jídlo z fixture `test_meal` tři vyhodnocené úspěšné řádky [`MealProtocol`](../backend/modely.md#symbol-afe5bcc1e6b946ec) s bolusem 2,0 U (`linked_to` `this_meal`, kbelík IOB `medium`); návrh bez sacharidů (`carbs=None`), IOB 0,9 U, CGM 4,9 mmol/l a `meal_id` jídla.

**Požadovaný assert contract:** `primary_source` je `midi`; `eat_carbs_instead` je `False` (nebo chybí); `suggested_dose` i dávka `midi_suggestion` jsou kladná nula; `no_more_insulin_needed` je `True`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Tvar JSON odpovědi se zde nekontroluje, jen hodnoty ve slovníku. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-c8f0a65e419880d6"></a>
#### 6. Pásmo přesné nuly je od −0,05 do +0,05

**ID:** `SYMBOL-c8f0a65e419880d6` · **Funkce:** `164–170` · **Původní název:** `test_pasmo_presne_nuly_je_od_minus_do_plus_0_05`

**Příprava:** Bez databáze; přímé volání [`_je_presna_nula`](../backend/bolus-pomocne.md#symbol-a070a3bbbddefd8d).

**Požadovaný assert contract:** Pro 0,0, −0,0, −0,04, 0,04, −1e-16 a 1e-16 vrátí `True`; pro −0,05, 0,05, −0,1, 0,1, −1,0 a `None` vrátí `False`.

**Meze:** Synchronní případ bez fixture. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-3d797bbd4c803328"></a>
#### 7. Hodnota −0,04 za stropy je 0 U

**ID:** `SYMBOL-3d797bbd4c803328` · **Funkce:** `173–182` · **Původní název:** `test_minus_0_04_pred_zaokrouhlenim_je_0u`

**Příprava:** serverové IOB [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) nahrazené přes [`_server_iob`](#symbol-16c6403cb8423d6b) hodnotou 3,0 U; [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02) nahrazen lambdou vracející −0,04 (vnořená lambda, viz tabulku níže); profil z [`_profil`](#symbol-c852f76006a0fe2f) (ICR 10, ISF 2, cíl 6 mmol/l); 30 g sacharidů.

**Požadovaný assert contract:** `eat_carbs_instead` je `False` (nebo chybí) a `suggested_dose` je kladná nula.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Docstring: taková hodnota ze vstupů zaokrouhlených na 0,1 U nevznikne, proto se dosazuje za výstup stropů a testuje se jen rozhodnutí větve. Docstring modulu tvrdí, že se mockuje jen serverové IOB a u testu G2 TDD a guardraily jedou skutečně; tento případ nahrazuje i společné guardraily. Platí kód (FIND-D3-1782). Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-c3b295e0f3bdf209"></a>
#### 8. Minus 1 U: výzva k jídlu zůstává

**ID:** `SYMBOL-c3b295e0f3bdf209` · **Funkce:** `185–191` · **Původní název:** `test_minus_1u_vyzva_k_jidlu_zustava`

**Příprava:** serverové IOB [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) nahrazené přes [`_server_iob`](#symbol-16c6403cb8423d6b) hodnotou 4,0 U; profil z [`_profil`](#symbol-c852f76006a0fe2f) (ICR 10, ISF 2, cíl 6 mmol/l); 30 g sacharidů.

**Požadovaný assert contract:** `eat_carbs_instead` je `True` a `recommended_carbs_g` aspoň 5.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-174c3654faba835b"></a>
#### 9. Hranice G2: IOB přesně 40 % TDD dává 0 U bez výzvy

**ID:** `SYMBOL-174c3654faba835b` · **Funkce:** `196–215` · **Původní název:** `test_hranice_g2_iob_presne_40_procent_tdd_je_0u_bez_vyzvy`

**Příprava:** serverové IOB [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) nahrazené přes [`_server_iob`](#symbol-16c6403cb8423d6b) hodnotou 16,0 U; průměrný TDD [`_get_avg_tdd`](../backend/isf.md#symbol-9adc07c7113a02e1) nahrazen přes [`_tdd`](#symbol-3b25a3a9d74f9249) hodnotou 40,0; profil z [`_profil`](#symbol-c852f76006a0fe2f) (ICR 10, ISF 2, cíl 6 mmol/l); 200 g sacharidů.

**Požadovaný assert contract:** `eat_carbs_instead` je `False` (nebo chybí); `suggested_dose` je kladná nula; v `breakdown.guardrails_applied` je `G2_kombiob_limit`; `dose_limited.limited` je `True`; `no_more_insulin_needed` je `False`; `iob_strop.na_strope` je `True` a `reason` obsahuje „na stropu“.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Komentář (O30 → A, V2c-B) uvádí, že dřívější očekávání `no_more_insulin_needed is True` bylo vědomě změněno, protože nula zde vznikla jen stropem. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-a0ca78157f5aef97"></a>
#### 10. Nad hranicí G2: 0 U na stropu bez výzvy

**ID:** `SYMBOL-a0ca78157f5aef97` · **Funkce:** `218–232` · **Původní název:** `test_nad_hranici_g2_je_0u_na_strope_bez_vyzvy`

**Příprava:** serverové IOB [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) nahrazené přes [`_server_iob`](#symbol-16c6403cb8423d6b) hodnotou 16,5 U; průměrný TDD přes [`_tdd`](#symbol-3b25a3a9d74f9249) 40,0; profil z [`_profil`](#symbol-c852f76006a0fe2f) (ICR 10, ISF 2, cíl 6 mmol/l); 200 g sacharidů.

**Požadovaný assert contract:** `eat_carbs_instead` je `False` (nebo chybí); `suggested_dose` je kladná nula; `iob_strop.na_strope` je `True` a `iob_strop.davka_bez_stropu` je 3,5.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Docstring uvádí, že dřívější varianta s výzvou k jídlu byla vědomě změněna (O30 → A); citované rozhodnutí Q5 A v docstringu modulu („záporný výsledek ⇒ výzva“) tento případ výslovně upravuje. Varování zmíněné v docstringu se nekontroluje. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-presna-nula-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_presna_nula_2026_09_25.py` · **Umístění:** `1–232` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje rozhodnutí majitele Q5 A, popisuje dřívější chybu větve ICR a modelové situace a uvádí, co se mockuje. Importuje `math`, `select` ze SQLAlchemy, modely [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0), [`MealProtocol`](../backend/modely.md#symbol-afe5bcc1e6b946ec) a [`UserProfile`](../backend/modely.md#symbol-79408ccad4866405) a `services.bolus_calculator_service` (alias `bcs`).

<a id="symbol-16c6403cb8423d6b"></a>
#### `_server_iob`

**ID:** `SYMBOL-16c6403cb8423d6b` · **Umístění:** `49–52` · **Role:** pomocná definice

Továrna; vstup hodnota IOB. Vrátí vnořenou asynchronní funkci [`_server_iob._inner`](#symbol-f4684359dd8a2a81), která místo [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) vrací tuto hodnotu. Podle výskytu jména ve zdroji ho používá 9 z 10 případů modulu (č. 1, 2, 3, 4, 5, 7, 8, 9, 10).

<a id="symbol-f4684359dd8a2a81"></a>
#### `_server_iob._inner` (vnořená funkce)

**ID:** `SYMBOL-f4684359dd8a2a81` · **Umístění:** `50–51` · **Role:** pomocná definice · **Vlastník:** [`_server_iob`](#symbol-16c6403cb8423d6b)

Vnořená asynchronní funkce; vstupy session a ID uživatele (nepoužité). Vrátí hodnotu z továrny. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_server_iob`) na ř. 52.

<a id="symbol-3b25a3a9d74f9249"></a>
#### `_tdd`

**ID:** `SYMBOL-3b25a3a9d74f9249` · **Umístění:** `55–58` · **Role:** pomocná definice

Továrna; vstup hodnota průměrného TDD. Vrátí vnořenou asynchronní funkci [`_tdd._inner`](#symbol-97a93d78b9438244), která místo [`_get_avg_tdd`](../backend/isf.md#symbol-9adc07c7113a02e1) vrací tuto hodnotu. Podle výskytu jména ve zdroji ho používají 2 z 10 případů modulu (č. 9, 10).

<a id="symbol-97a93d78b9438244"></a>
#### `_tdd._inner` (vnořená funkce)

**ID:** `SYMBOL-97a93d78b9438244` · **Umístění:** `56–57` · **Role:** pomocná definice · **Vlastník:** [`_tdd`](#symbol-3b25a3a9d74f9249)

Vnořená asynchronní funkce; vstupy session a ID uživatele (nepoužité). Vrátí hodnotu z továrny. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_tdd`) na ř. 58.

<a id="symbol-c852f76006a0fe2f"></a>
#### `_profil`

**ID:** `SYMBOL-c852f76006a0fe2f` · **Umístění:** `61–66` · **Role:** pomocná definice

Asynchronní; vstupy session, uživatel a klíčové `icr` (výchozí 10,0), `isf` (2,0) a `cil` (6,0). Přidá [`UserProfile`](../backend/modely.md#symbol-79408ccad4866405) s cílovým rozsahem 4,0–8,0, `target_postmeal` = cíl, `isf_manual` a `icr` a provede `flush`. Podle výskytu jména ve zdroji ho používá 9 z 10 případů modulu (č. 1, 2, 3, 4, 5, 7, 8, 9, 10).

<a id="symbol-1f85fd9307f5c741"></a>
#### `_navrh`

**ID:** `SYMBOL-1f85fd9307f5c741` · **Umístění:** `69–75` · **Role:** pomocná definice

Asynchronní; vstupy session, uživatel a klíčové `carbs`, `iob`, `cgm` (výchozí 6,0), `meal_id` (0) a `trend` (`stable`). Vrátí výsledek [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s porcí 1,0, rychlostí trendu 0,0, čerstvým CGM a locale `cs`. Podle výskytu jména ve zdroji ho používá 9 z 10 případů modulu (č. 1, 2, 3, 4, 5, 7, 8, 9, 10).

<a id="symbol-ed1eaa6289472e35"></a>
#### `_kladna_nula`

**ID:** `SYMBOL-ed1eaa6289472e35` · **Umístění:** `78–79` · **Role:** pomocná definice

Vstup číslo; vrátí `True`, když je rovno nule a `math.copysign(1.0, …)` je 1,0 (kladná, ne záporná nula). Podle výskytu jména ve zdroji ho používá 6 z 10 případů modulu (č. 1, 4, 5, 7, 9, 10).

## Modul 6: `test_prestavba_historie_2026_09_2x.py`

**Zdroj:** `backend/tests/test_prestavba_historie_2026_09_2x.py`

Serverový modul V2b-A2 hlídá přestavbu historie jídla podle rozhodnutí majitele Q4 A (přestavět celou historii, týdenní úloha a přestavba po každé změně jídla nebo skenu pera), Q13 A (chyba přepočtu nesmí shodit uložení dávky ani jídla), DK3 (prostřik se ani přestavbou nevrátí) a V2a-2 (oprava dávky přestaví, označení nebo odznačení prostřiku znovu napáruje jídlo a návrh). Modelová situace: svíčková zapsaná ve 12:00 a pero naskenované ve 12:10 se 6 U; docstring výslovně uvádí, že čísla jsou testovací, ne doporučení dávky. Případy volají endpointy dávek a jídel přes klienta, [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c), [`prestav_po_zmene_davky`](../backend/prestavba-jidel.md#symbol-d878026d8783ac62), týdenní úlohu [`jeden_tik`](../backend/prestavba-jidel.md#symbol-e640f303b35439e5) a skript [`prestavba`](../backend/skript-prestavby.md#symbol-3bd03759e0fadd21). Data zakládají [`_jidlo`](#symbol-de9aed918078805e), [`_polozka`](#symbol-7795683cbd73ad9a), [`_cgm`](#symbol-166fad3efdfaac20) a [`_scenar_historie`](#symbol-3579495bc06d7516), čas oběda dává [`_obed`](#symbol-3dea19532ca7c875); protokol a dávku čtou [`_protokol`](#symbol-dfd71001cac99165), [`_davka`](#symbol-3ce74921dcfa6501) a [`_pocet_protokolu`](#symbol-9414b9ad94ac36ed), bolusy jídla vybírá [`_vlastni`](#symbol-c22b01e5f8f74c97) a porci [`_porce`](#symbol-29b5d87f7d43ecb0); stav všech protokolů uživatele shrnuje [`_otisk`](#symbol-1dd9a1c5cd5af7cf). Automatická fixture [`_bez_prepoctu_na_pozadi`](#symbol-447ebb462e9a1e01) ztlumí přepočty na pozadí. Konstanty `URL_DAVKY` a `URL_JIDLA` nemají vlastní identitu. Docstring uvádí, že případy označené hvězdičkou na kódu před opravou spadly (historické tvrzení, zde nespouštěno). Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy mají dekorátor `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-f708aa7fc4147e35"></a>
#### 1. Svíčková ve 12:00 a sken pera ve 12:10: protokol má 6 U

**ID:** `SYMBOL-f708aa7fc4147e35` · **Funkce:** `131–159` · **Dekorátor:** ř. 130 · **Původní název:** `test_c04_svickova_12_00_sken_12_10_protokol_ma_6_u`

**Příprava:** Jídlo z fixture `test_meal` uložené `POST` na `URL_JIDLA` v čase [`_obed`](#symbol-3dea19532ca7c875) (včera 12:00); když protokol chybí (podle komentáře se staví na pozadí, které testovací transakci nevidí), sestaví ho [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c). Pak dávka 6 U o 10 min později přes `POST` na `URL_DAVKY`.

**Požadovaný assert contract:** Jídlo vrátí 201 a protokol zprvu nemá vlastní bolus; dávka vrátí 201 a je napárovaná na jídlo; protokol pak má vlastní bolusy přesně `[6.0]` a protokol jídla je jediný.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-dfe604ff21da448c"></a>
#### 2. Oprava porce 1 na 2 přestaví protokol a znovu ho vyhodnotí

**ID:** `SYMBOL-dfe604ff21da448c` · **Funkce:** `163–198` · **Dekorátor:** ř. 162 · **Původní název:** `test_c04_oprava_porce_1_na_2_prestavi_a_znovu_vyhodnoti`

**Příprava:** Jídlo s porcí 1 přes [`_jidlo`](#symbol-de9aed918078805e), plná křivka CGM v cíli z [`_cgm`](#symbol-166fad3efdfaac20), dávka 6 U napárovaná na jídlo; protokol z [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c) se ručně označí jako vyhodnocený neúspěch se skóre 1,0 a `commit`. Pak `PUT` jídla s porcí 2,0.

**Požadovaný assert contract:** Odpověď 200 s porcí 2,0; protokol má porci 2,0, vlastní bolusy `[6.0]` a podíl bolusu a porce 3,0; `outcome_evaluated` i `success` jsou `True` a `success_score` už není 1,0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-0664f1841416feb5"></a>
#### 3. Změna času jídla přestaví okno

**ID:** `SYMBOL-0664f1841416feb5` · **Funkce:** `202–222` · **Dekorátor:** ř. 201 · **Původní název:** `test_c04_zmena_casu_jidla_prestavi_okno`

**Příprava:** Jídlo zapsané v 15:00 (o 3 h později) a dávka 6 U ve 12:05 ručně napárovaná na jídlo; protokol z [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c) zprvu dávku nemá. Pak `PUT` jídla s časem 12:00.

**Požadovaný assert contract:** Odpověď 200 a protokol má vlastní bolusy `[6.0]`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Okno −90 min zmiňuje jen docstring. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-533ff6fd4c98e8da"></a>
#### 4. Oprava množství přes `update_existing` přestaví protokol

**ID:** `SYMBOL-533ff6fd4c98e8da` · **Funkce:** `230–247` · **Dekorátor:** ř. 229 · **Původní název:** `test_v2a2_oprava_mnozstvi_update_existing_prestavi`

**Příprava:** Jídlo a dávka 6 U o 3 min později přes `URL_DAVKY` se stejným klíčem idempotence; protokol z [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c) má `[6.0]`. Pak druhý `POST` téže dávky se 4 U a `update_existing=True`.

**Požadovaný assert contract:** Stav 201 a protokol má vlastní bolusy `[4.0]`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-afd2d519ee6ec450"></a>
#### 5. `PATCH` množství přestaví protokol

**ID:** `SYMBOL-afd2d519ee6ec450` · **Funkce:** `251–262` · **Dekorátor:** ř. 250 · **Původní název:** `test_v2a2_patch_mnozstvi_prestavi`

**Příprava:** Jídlo, dávka 6 U přes `URL_DAVKY`, protokol z [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c); `PATCH` dávky s `amount` 5,0.

**Požadovaný assert contract:** Stav 200 a protokol má vlastní bolusy `[5.0]`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-81a8bb550cabccb7"></a>
#### 6. Smazání dávky přestaví protokol

**ID:** `SYMBOL-81a8bb550cabccb7` · **Funkce:** `266–277` · **Dekorátor:** ř. 265 · **Původní název:** `test_v2a2_smazani_davky_prestavi`

**Příprava:** Jídlo, dávka 6 U, protokol; `DELETE` dávky.

**Požadovaný assert contract:** Stav 204 a protokol nemá vlastní bolus.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-4bf70e4fb634b8f0"></a>
#### 7. Ruční přesun dávky přestaví obě jídla

**ID:** `SYMBOL-4bf70e4fb634b8f0` · **Funkce:** `281–301` · **Dekorátor:** ř. 280 · **Původní název:** `test_v2a2_rucni_prirazeni_davky_prestavi_obe_jidla`

**Příprava:** Oběd ve 12:00 a svačina ve 12:50 (obě přes [`_jidlo`](#symbol-de9aed918078805e)), dávka 6 U ve 12:03 a protokoly obou jídel; dávka je napárovaná na oběd. Pak `PATCH` na `…/link` dávky s ID svačiny.

**Požadovaný assert contract:** Stav 200; protokol oběda nemá vlastní bolus a protokol svačiny má `[6.0]`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-e278413a3b21b6ba"></a>
#### 8. Označení prostřiku znovu napáruje jídlo i návrh

**ID:** `SYMBOL-e278413a3b21b6ba` · **Funkce:** `305–336` · **Dekorátor:** ř. 304 · **Původní název:** `test_v2a2_oznaceni_prostriku_znovu_naparuje_jidlo_i_navrh`

**Příprava:** Jídlo ve 12:00, návrh [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0) na 6 U vytvořený 11:57; v jednom `POST` dávka 2 U v 11:58 s ID návrhu a dávka 6 U ve 12:02; 6 U zůstane bez jídla; protokol z [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c). Pak `POST` dávky 2 U s `is_prime=True` a `update_existing=True`.

**Požadovaný assert contract:** Stav 201; dávka 2 U nemá jídlo ani návrh; dávka 6 U je napárovaná na jídlo i návrh a protokol má vlastní bolusy `[6.0]`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Že 2 U byla zprvu napárovaná na jídlo, tvrdí docstring; kód to před přeznačením nekontroluje. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-8107743a7218c787"></a>
#### 9. Odznačení prostřiku napáruje dávku

**ID:** `SYMBOL-8107743a7218c787` · **Funkce:** `340–359` · **Dekorátor:** ř. 339 · **Původní název:** `test_v2a2_odznaceni_prostriku_napáruje_davku`

**Příprava:** Jídlo a dávka 6 U ve 12:02 uložená jako prostřik (`is_prime=True`); protokol bez vlastního bolusu. Pak `POST` téže dávky s `is_prime=False` a `update_existing=True`.

**Požadovaný assert contract:** Stav 201; dávka je napárovaná na jídlo a protokol má `[6.0]`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-7f6ab7eadb83ca7d"></a>
#### 10. Odznačení prostřiku přes `PATCH` napáruje dávku

**ID:** `SYMBOL-7f6ab7eadb83ca7d` · **Funkce:** `363–378` · **Dekorátor:** ř. 362 · **Původní název:** `test_v2a2_patch_odznaceni_prostriku_napáruje_davku`

**Příprava:** Jídlo, dávka 6 U jako prostřik a protokol; `PATCH` dávky s `is_prime` `False`.

**Požadovaný assert contract:** Stav 200; `meal_event_id` v odpovědi je ID jídla a protokol má `[6.0]`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-4a201f83a83bff28"></a>
#### 11. Přestavba nevrátí prostřik

**ID:** `SYMBOL-4a201f83a83bff28` · **Funkce:** `382–392` · **Dekorátor:** ř. 381 · **Původní název:** `test_prestavba_nevrati_prostrik`

**Příprava:** Jídlo ve 12:00; v jednom `POST` prostřik 2 U v 11:58 a dávka 6 U ve 12:02 (bez ruční stavby protokolu).

**Požadovaný assert contract:** Protokol jídla existuje a seřazené částky jeho bolusových akcí jsou přesně `[6.0]` (DK3).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Kontroluje všechny bolusové akce protokolu bez ohledu na `linked_to`. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-87fe888852e1250a"></a>
#### 12. Chyba přestavby neshodí uložení dávky ani jídla

**ID:** `SYMBOL-87fe888852e1250a` · **Funkce:** `400–440` · **Dekorátor:** ř. 399 · **Původní název:** `test_chyba_prestavby_davka_i_jidlo_ulozene`

**Příprava:** [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c) nahrazen vnořenou funkcí [`test_chyba_prestavby_davka_i_jidlo_ulozene._boom`](#symbol-54ade11f0fe3f070) (vždy `RuntimeError`); ID uživatele se uloží předem (komentář: po rollbacku je objekt expirovaný). Postupně: uložení jídla, dávka 6 U, `PUT` porce 2,0, `PATCH` množství 5,0, `PATCH` odpojení od jídla, duplikace jídla, smazání dávky a smazání jídla.

**Požadovaný assert contract:** Stavy 201, 201 (s `accepted_count` 1 a uloženou dávkou 6,0), 200 s porcí 2,0, 200 s množstvím 5,0, 200, 201, 204 a 204.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Zda se chyba přestavby zaloguje, se nekontroluje. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-0f1e1ca07f58abe4"></a>
#### 13. Mnoho jídel jde na pozadí

**ID:** `SYMBOL-0f1e1ca07f58abe4` · **Funkce:** `444–456` · **Dekorátor:** ř. 443 · **Původní název:** `test_mnoho_jidel_jde_na_pozadi`

**Příprava:** Čtyři jídla s odstupem 1 min; `LIMIT_INLINE` ve `services.meal_protocol_rebuild` nastaven na 2 a [`_na_pozadi`](../backend/prestavba-jidel.md#symbol-fa7413b07c6c124a) nahrazen lambdou, která zapisuje seznam ID (vnořená lambda, viz tabulku níže); volání [`prestav_po_zmene_davky`](../backend/prestavba-jidel.md#symbol-d878026d8783ac62) s časem prvního jídla.

**Požadovaný assert contract:** Funkce vrátí `None`, naplánováno je jednou a se čtyřmi ID jídel.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Fixture `client` a `auth_headers` případ nežádá. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-9ea9900e32968966"></a>
#### 14. Zopakování jídla založí protokol

**ID:** `SYMBOL-9ea9900e32968966` · **Funkce:** `464–469` · **Dekorátor:** ř. 463 · **Původní název:** `test_new18_duplicate_zalozi_protokol`

**Příprava:** Jídlo z [`_jidlo`](#symbol-de9aed918078805e); `POST` na `…/duplicate`.

**Požadovaný assert contract:** Stav 201 a pro nové jídlo existuje protokol.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-1c61cf0fd610a696"></a>
#### 15. `/sync/push` založí protokol s dávkou

**ID:** `SYMBOL-1c61cf0fd610a696` · **Funkce:** `473–493` · **Dekorátor:** ř. 472 · **Původní název:** `test_new18_sync_push_zalozi_protokol_s_davkou`

**Příprava:** Jedno volání `POST /api/v1/sync/push/` s jídlem ve 12:00 (vlastní klíč idempotence) a dávkou 6 U ve 12:10.

**Požadovaný assert contract:** Stav 200 nebo 201; jídlo jde dohledat podle klíče, protokol existuje a má vlastní bolusy `[6.0]`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-1e7487ee7f2124b0"></a>
#### 16. Týdenní úloha je registrovaná a hlásí úspěch

**ID:** `SYMBOL-1e7487ee7f2124b0` · **Funkce:** `517–539` · **Dekorátor:** ř. 516 · **Původní název:** `test_new16_uloha_registrovana_a_hlasi_uspech`

**Příprava:** Import `tasks.meal_protocol_rebuild_monitor` a `tasks.task_registry` uvnitř případu. Jídlo před dvěma dny s protokolem a dávkou 6 U přidanou až potom; [`reset_for_tests`](../backend/zivotni-cyklus.md#symbol-b9b582b350a4daf3) a jeden tik [`jeden_tik`](../backend/prestavba-jidel.md#symbol-e640f303b35439e5) s továrnou session [`_Tovarna`](#symbol-9a035ea1b43d39e1) a seznamem s testovacím uživatelem.

**Požadovaný assert contract:** `TASK_NAME` úlohy je v `EXPECTED_TASKS`; tik vrátí aspoň 1; protokol má `[6.0]`; záznam úlohy v [`snapshot`](../backend/zivotni-cyklus.md#symbol-d515f5582b99d5cc) má `success_count` 1 a `error_count` 0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje registraci, hlášení nebo spuštění úlohy či skriptu, ne výpočet).

<a id="symbol-0eeed73ac0a84311"></a>
#### 17. Týdenní úloha hlásí chybu

**ID:** `SYMBOL-0eeed73ac0a84311` · **Funkce:** `543–554` · **Dekorátor:** ř. 542 · **Původní název:** `test_new16_uloha_hlasi_chybu`

**Příprava:** [`_prestav_vsechny`](../backend/prestavba-jidel.md#symbol-958451138d3fdbf7) nahrazen vnořenou funkcí [`test_new16_uloha_hlasi_chybu._boom`](#symbol-634e1c04e0f26867) (vždy `RuntimeError`); reset registru a jeden tik s [`_Tovarna`](#symbol-9a035ea1b43d39e1) bez seznamu uživatelů.

**Požadovaný assert contract:** Záznam úlohy má `error_count` 1 a `success_count` 0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Fixture `test_user` je požadována, ale tik ji nepoužívá. Vazba: bez CALC karty (případ kontroluje registraci, hlášení nebo spuštění úlohy či skriptu, ne výpočet).

<a id="symbol-bb381aa07d9ce37b"></a>
#### 18. Úloha se startuje v `main.py`

**ID:** `SYMBOL-bb381aa07d9ce37b` · **Funkce:** `557–561` · **Původní název:** `test_new16_uloha_se_startuje_v_main`

**Příprava:** Bez databáze; text `backend/main.py` (o úroveň nad `tests/`).

**Požadovaný assert contract:** Text obsahuje `schedule_meal_protocol_rebuild_monitor` ([`schedule_meal_protocol_rebuild_monitor`](../backend/prestavba-jidel.md#symbol-4152b4c420d925eb)).

**Meze:** Kontroluje jen výskyt jména v textu, ne že se volání skutečně provede. Soubor `main.py` se zde nečetl. Vazba: bez CALC karty (případ kontroluje registraci, hlášení nebo spuštění úlohy či skriptu, ne výpočet).

<a id="symbol-36b8c1e845b76a72"></a>
#### 19. Skript nanečisto nic nezapíše

**ID:** `SYMBOL-36b8c1e845b76a72` · **Funkce:** `611–628` · **Dekorátor:** ř. 610 · **Původní název:** `test_new17_nanecisto_nic_nezapise`

**Příprava:** Scénář [`_scenar_historie`](#symbol-3579495bc06d7516) (tři staré obědy A, B, C); otisk protokolů [`_otisk`](#symbol-1dd9a1c5cd5af7cf) před během; [`prestavba`](../backend/skript-prestavby.md#symbol-3bd03759e0fadd21) nad spojením session s `ostre=False`, `zaloha=False`, seznamem s uživatelem a výpisem do seznamu.

**Požadovaný assert contract:** Otisk po běhu se rovná otisku před ním. V souhrnu uživatele je před během `C04_davka_je_ale_v_historii_chybi` 2 (komentář: A i C) a `jidel_bez_protokolu` 1, po běhu 0 a 0 a `historie_s_vlastni_davkou` 3; některý řádek výpisu obsahuje „NANEČISTO“.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje přestavbu nebo napárování protokolu jídla, ne výpočet dávky ani hodnocení).

<a id="symbol-ea64738279d7ad6f"></a>
#### 20. Ostrý běh přestaví a vynuluje vyhodnocení; druhý běh je idempotentní

**ID:** `SYMBOL-ea64738279d7ad6f` · **Funkce:** `632–653` · **Dekorátor:** ř. 631 · **Původní název:** `test_new17_ostre_prestavi_resetuje_a_druhy_beh_je_idempotentni`

**Příprava:** Scénář [`_scenar_historie`](#symbol-3579495bc06d7516); dva ostré běhy [`prestavba`](../backend/skript-prestavby.md#symbol-3bd03759e0fadd21) se zálohou a tichým výpisem (lambdy, viz tabulku níže).

**Požadovaný assert contract:** Po prvním běhu: oběd A má bolusy `[(6.0, "this_meal")]`, B `[(5.0, "this_meal")]` a C `[(4.0, "this_meal")]` (prostřik se nevrátil); u všech protokolů jsou `outcome_evaluated` i `success` `True`. Druhý běh otisk nezmění, souhrn před a po je stejný a `zmena_zdroje_navrhu` je prázdná.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-b4733ffb2c91dbbb"></a>
#### 21. Záloha zkopíruje `meal_protocols`

**ID:** `SYMBOL-b4733ffb2c91dbbb` · **Funkce:** `657–668` · **Dekorátor:** ř. 656 · **Původní název:** `test_new17_zaloha_zkopiruje_meal_protocols`

**Příprava:** Scénář [`_scenar_historie`](#symbol-3579495bc06d7516); počet řádků `meal_protocols` před během; ostrý běh se zálohou a tichým výpisem (vnořená lambda, viz tabulku níže).

**Požadovaný assert contract:** Jméno záložní tabulky v souhrnu začíná `meal_protocols_zaloha_` a počet jejích řádků se rovná počtu před během a je 2.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje registraci, hlášení nebo spuštění úlohy či skriptu, ne výpočet).

<a id="symbol-730e2a7b17637370"></a>
#### 22. Ostrý běh bez zálohy skript odmítne

**ID:** `SYMBOL-730e2a7b17637370` · **Funkce:** `671–681` · **Původní název:** `test_new17_ostre_bez_zalohy_odmitne`

**Příprava:** Bez databáze; [`_spust`](../backend/skript-prestavby.md#symbol-54ea21338a01b3d0) nahrazen vnořenou funkcí [`test_new17_ostre_bez_zalohy_odmitne._nesahat`](#symbol-c23f1a538b95997f), která vyhodí `AssertionError`; volání [`main`](../backend/skript-prestavby.md#symbol-3b0f792b14af44e5) s argumenty `--ostre` a pak `--ostre --zaloha`.

**Požadovaný assert contract:** Bez zálohy vrátí 2; s oběma volbami se dostane až k náhradě a vyhodí `AssertionError`.

**Meze:** Synchronní případ s `monkeypatch`. Vazba: bez CALC karty (případ kontroluje registraci, hlášení nebo spuštění úlohy či skriptu, ne výpočet).

<a id="symbol-31853c3eb5ebef31"></a>
#### 23. Endpoint `backfill` jde přes přestavbu

**ID:** `SYMBOL-31853c3eb5ebef31` · **Funkce:** `685–705` · **Dekorátor:** ř. 684 · **Původní název:** `test_backfill_endpoint_jde_pres_prestavbu`

**Příprava:** Jídlo před třemi dny s plnou křivkou CGM a protokolem označeným jako vyhodnocený neúspěch; pak dávka 6 U napárovaná na jídlo a `commit`. Volání `POST /api/v1/bolus-calculator/backfill?days=30` a `?days=400`.

**Požadovaný assert contract:** První volání 200 a protokol má `[6.0]` a `success` `True`; druhé vrátí 422 (docstring: strop 365 dní).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-6cf22d5b12ff7726"></a>
#### 24. Skript vyhodnotí celou historii, ne jen 20 jídel

**ID:** `SYMBOL-6cf22d5b12ff7726` · **Funkce:** `709–737` · **Dekorátor:** ř. 708 · **Původní název:** `test_new17_vyhodnoti_vse_ne_jen_20`

**Příprava:** 25 obědů 30 až 54 dní zpět, každý s plnou křivkou CGM, dávkou 6 U a protokolem označeným jako vyhodnocený neúspěch; `commit` a ostrý běh skriptu se zálohou a tichým výpisem (vnořená lambda, viz tabulku níže).

**Požadovaný assert contract:** V souhrnu uživatele je `prestavba.vyhodnoceno` 25, `po.pouzitelne_s_vlastni_davkou` 25 a `pred.pouzitelne_s_vlastni_davkou` 0; `zmena_zdroje_navrhu` má jeden záznam se `zdroj_po` `historie`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Úspěch jednotlivých jídel, o kterém mluví docstring, se zde přímo nekontroluje. Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-prestavba-historie-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_prestavba_historie_2026_09_2x.py` · **Umístění:** `1–737` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje rozhodnutí Q4 A, Q13 A, DK3 a V2a-2 a modelovou situaci svíčkové. Importuje `uuid`, typy času, `pytest`, `func`, `select` a `text` ze SQLAlchemy, služby `insulin_service`, `meal_event_service` a `meal_protocol_service` (alias `mps`) a modely [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0), [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55), [`InsulinDose`](../backend/modely.md#symbol-2827e324fbefd7e7), [`MealEvent`](../backend/modely.md#symbol-438ec91ae7db6b92) a [`MealProtocol`](../backend/modely.md#symbol-afe5bcc1e6b946ec).

<a id="symbol-447ebb462e9a1e01"></a>
#### `_bez_prepoctu_na_pozadi`

**ID:** `SYMBOL-447ebb462e9a1e01` · **Umístění:** `43–58` · **Role:** pomocná definice

Automatická fixture (`autouse=True`) s parametrem `monkeypatch`; docstring: přepočty IOB, AUC a ISF na pozadí s testem nesouvisí a testovací transakci nevidí. Přes `monkeypatch` (`raising=False`) nahradí [`invalidate_after_dose_mutation`](../backend/invalidace.md#symbol-598a364c957980dd) v `routers.insulin` i v `insulin_service` a [`invalidate_after_meal_change`](../backend/invalidace.md#symbol-82d330eb1230cb9e) v `meal_event_service` vnořenou funkcí [`_bez_prepoctu_na_pozadi._nic`](#symbol-8c3372ce3378ff90) a [`schedule_iob_recalc_after_dose_save`](../backend/invalidace.md#symbol-638d34968f926d52) lambdou vracející `None` (vnořená lambda, viz tabulku níže). Jménem ji žádný případ nežádá; jako automatická platí pro celý modul.

<a id="symbol-8c3372ce3378ff90"></a>
#### `_bez_prepoctu_na_pozadi._nic` (vnořená funkce)

**ID:** `SYMBOL-8c3372ce3378ff90` · **Umístění:** `49–50` · **Role:** pomocná definice · **Vlastník:** [`_bez_prepoctu_na_pozadi`](#symbol-447ebb462e9a1e01)

Vnořená asynchronní funkce fixture; libovolné argumenty, vrátí `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_bez_prepoctu_na_pozadi`) na ř. 52, 53, 55.

<a id="symbol-3dea19532ca7c875"></a>
#### `_obed`

**ID:** `SYMBOL-3dea19532ca7c875` · **Umístění:** `61–63` · **Role:** pomocná definice

Vstup počet dní zpět (výchozí 1). Vrátí okamžik před tolika dny ve 12:00:00 UTC. Podle výskytu jména ve zdroji ho používá 18 z 24 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 23, 24); dále helper [`_scenar_historie`](#symbol-3579495bc06d7516).

<a id="symbol-7795683cbd73ad9a"></a>
#### `_polozka`

**ID:** `SYMBOL-7795683cbd73ad9a` · **Umístění:** `66–71` · **Role:** pomocná definice

Vstupy množství, čas, klíč (výchozí nové UUID) a další klíčová pole. Vrátí slovník dávky pro `URL_DAVKY`: typ `rapid`, jméno `NovoRapid`, čas ISO, zdroj `novopen6` a klíč idempotence. Podle výskytu jména ve zdroji ho používá 11 z 24 případů modulu (č. 1, 4, 5, 6, 7, 8, 9, 10, 11, 12, 15).

<a id="symbol-de9aed918078805e"></a>
#### `_jidlo`

**ID:** `SYMBOL-de9aed918078805e` · **Umístění:** `74–82` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele, jídlo, čas a porce (výchozí 1,0). Přidá [`MealEvent`](../backend/modely.md#symbol-438ec91ae7db6b92) se jménem jídla, novým klíčem, jednotkou `porce` a zdrojem `mobile`, provede `flush` a vrátí ho. Podle výskytu jména ve zdroji ho používá 15 z 24 případů modulu (č. 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 16, 23, 24); dále helper [`_scenar_historie`](#symbol-3579495bc06d7516).

<a id="symbol-3ce74921dcfa6501"></a>
#### `_davka`

**ID:** `SYMBOL-3ce74921dcfa6501` · **Umístění:** `85–90` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele a klíč idempotence. Vrátí jedinou [`InsulinDose`](../backend/modely.md#symbol-2827e324fbefd7e7) (`scalar_one`) a přes `populate_existing` obnoví její stav z DB. Podle výskytu jména ve zdroji ho používá 8 z 24 případů modulu (č. 1, 5, 6, 7, 8, 9, 10, 12).

<a id="symbol-dfd71001cac99165"></a>
#### `_protokol`

**ID:** `SYMBOL-dfd71001cac99165` · **Umístění:** `93–97` · **Role:** pomocná definice

Asynchronní; vstupy session a ID jídla. Vrátí první [`MealProtocol`](../backend/modely.md#symbol-afe5bcc1e6b946ec) jídla nebo `None` (s `populate_existing`). Podle výskytu jména ve zdroji ho používá 16 z 24 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 14, 15, 16, 23, 24); dále helper [`_scenar_historie`](#symbol-3579495bc06d7516).

<a id="symbol-9414b9ad94ac36ed"></a>
#### `_pocet_protokolu`

**ID:** `SYMBOL-9414b9ad94ac36ed` · **Umístění:** `100–103` · **Role:** pomocná definice

Asynchronní; vstupy session a ID jídla. Vrátí počet protokolů jídla jako celé číslo (0, když dotaz vrátí `None`). Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 1).

<a id="symbol-c22b01e5f8f74c97"></a>
#### `_vlastni`

**ID:** `SYMBOL-c22b01e5f8f74c97` · **Umístění:** `106–109` · **Role:** pomocná definice

Vstup protokol. Vrátí částky akcí typu `bolus` s `linked_to` `this_meal` (docstring: K2-2 B, jen ty smějí do historie). Podle výskytu jména ve zdroji ho používá 13 z 24 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 15, 16, 23).

<a id="symbol-29b5d87f7d43ecb0"></a>
#### `_porce`

**ID:** `SYMBOL-29b5d87f7d43ecb0` · **Umístění:** `112–113` · **Role:** pomocná definice

Vstup protokol. Vrátí `portions` první akce typu `meal`. Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 2).

<a id="symbol-166fad3efdfaac20"></a>
#### `_cgm`

**ID:** `SYMBOL-166fad3efdfaac20` · **Umístění:** `116–123` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele, čas a hodnota (výchozí 6,5). Přidá [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55) po 5 min od 0 do 240 min se zdrojem `dexcom_share` a provede `flush`; docstring: plná křivka v cíli, takže jídlo je vyhodnotitelné a úspěšné. Podle výskytu jména ve zdroji ho používají 3 z 24 případů modulu (č. 2, 23, 24); dále helper [`_scenar_historie`](#symbol-3579495bc06d7516).

<a id="symbol-54ade11f0fe3f070"></a>
#### `test_chyba_prestavby_davka_i_jidlo_ulozene._boom` (vnořená funkce)

**ID:** `SYMBOL-54ade11f0fe3f070` · **Umístění:** `403–404` · **Role:** pomocná definice · **Vlastník:** [případ 6.12 `test_chyba_prestavby_davka_i_jidlo_ulozene`](#symbol-87fe888852e1250a)

Vnořená asynchronní funkce případu; libovolné argumenty, vždy vyhodí `RuntimeError` („přestavba spadla“). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 12) na ř. 406.

<a id="symbol-9a035ea1b43d39e1"></a>
#### `_Tovarna`

**ID:** `SYMBOL-9a035ea1b43d39e1` · **Umístění:** `500–513` · **Role:** pomocná definice

Docstring: náhrada `AsyncSessionLocal`, vrací testovací session a nezavírá ji. Volání instance vrátí ji samu, takže jde použít jako továrna i kontextový správce. Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 16, 17).

<a id="symbol-9c70be79dde783bd"></a>
#### `_Tovarna.__init__` (metoda)

**ID:** `SYMBOL-9c70be79dde783bd` · **Umístění:** `503–504` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-9a035ea1b43d39e1)

Vstup session; uloží ji do `db`.

<a id="symbol-175b72bc4a56cc12"></a>
#### `_Tovarna.__call__` (metoda)

**ID:** `SYMBOL-175b72bc4a56cc12` · **Umístění:** `506–507` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-9a035ea1b43d39e1)

Bez vstupu vrátí sebe.

<a id="symbol-9e556461adcb0fa6"></a>
#### `_Tovarna.__aenter__` (metoda)

**ID:** `SYMBOL-9e556461adcb0fa6` · **Umístění:** `509–510` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-9a035ea1b43d39e1)

Asynchronní; vrátí uloženou session.

<a id="symbol-63a5304ed034e4d4"></a>
#### `_Tovarna.__aexit__` (metoda)

**ID:** `SYMBOL-63a5304ed034e4d4` · **Umístění:** `512–513` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-9a035ea1b43d39e1)

Asynchronní; vrátí `False`, session nezavře.

<a id="symbol-634e1c04e0f26867"></a>
#### `test_new16_uloha_hlasi_chybu._boom` (vnořená funkce)

**ID:** `SYMBOL-634e1c04e0f26867` · **Umístění:** `547–548` · **Role:** pomocná definice · **Vlastník:** [případ 6.17 `test_new16_uloha_hlasi_chybu`](#symbol-0eeed73ac0a84311)

Vnořená asynchronní funkce případu; libovolné argumenty, vždy vyhodí `RuntimeError` („DB pryč“). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 17) na ř. 550.

<a id="symbol-3579495bc06d7516"></a>
#### `_scenar_historie`

**ID:** `SYMBOL-3579495bc06d7516` · **Umístění:** `568–596` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele a jídlo. Založí tři obědy před 40, 41 a 42 dny s plnou křivkou z [`_cgm`](#symbol-166fad3efdfaac20): A s protokolem a dávkou 6 U, B bez protokolu s dávkou 5 U, C s protokolem, prostřikem 2 U (bez jídla) a dávkou 4 U. Protokoly A a C označí jako vyhodnocený neúspěch; dávky přidá až po stavbě protokolu. Provede `flush` a `commit` a vrátí seznam tří jídel. Docstring: obědy jsou mimo 14denní okno týdenní úlohy. Podle výskytu jména ve zdroji ho používají 3 z 24 případů modulu (č. 19, 20, 21).

<a id="symbol-1dd9a1c5cd5af7cf"></a>
#### `_otisk`

**ID:** `SYMBOL-1dd9a1c5cd5af7cf` · **Umístění:** `599–607` · **Role:** pomocná definice

Asynchronní; vstupy session a ID uživatele. Vrátí seznam (ID jídla, seřazené dvojice částka a `linked_to` bolusových akcí, `success`, `outcome_evaluated`) protokolů uživatele seřazený podle ID jídla. Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 19, 20).

<a id="symbol-c23f1a538b95997f"></a>
#### `test_new17_ostre_bez_zalohy_odmitne._nesahat` (vnořená funkce)

**ID:** `SYMBOL-c23f1a538b95997f` · **Umístění:** `675–676` · **Role:** pomocná definice · **Vlastník:** [případ 6.22 `test_new17_ostre_bez_zalohy_odmitne`](#symbol-730e2a7b17637370)

Vnořená funkce případu; libovolné argumenty, vždy vyhodí `AssertionError` („na DB se nesmí sáhnout“). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 22) na ř. 678.

## Modul 7: `test_profil_kopie_hba1c_2026_09_2x.py`

**Zdroj:** `backend/tests/test_profil_kopie_hba1c_2026_09_2x.py`

Serverový modul HR02 (audit 23. 9. 2026, vlna V3-E) hlídá kopii HbA1c a váhy v profilu po smazání záznamu historie. Docstring popisuje nález: [`_refresh_profile_cache`](../backend/profil-a-mereni.md#symbol-8f2bc5eed483fed0) v `routers/health_readings.py` po smazání posledního záznamu skončil bez úpravy profilu, takže v `user_profiles` dál zůstala smazaná hodnota a report z ní počítal. Rozhodnutí HR02 („nic nezmizí potichu“): kopii v profilu smazat jen při shodě se smazaným záznamem (HbA1c hodnota i datum, váha hodnota), ručně zadaná jiná hodnota zůstane, bez migrace. Případy zapisují záznamy přes [`_post`](#symbol-d5e12887d0d40a57), mažou přes [`_delete`](#symbol-af27a0fad8b68f72), profil ručně mění přes [`_put_profile`](#symbol-676f7a98bc33a0f2) a čtou přes [`_profile`](#symbol-6f2745d0b759e0ea). `pytestmark = pytest.mark.asyncio` označí všechny případy markerem `asyncio`; případy samy dekorátor nemají. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference.

### Dohledatelné test cases

<a id="symbol-a3e00c4f0326a3e2"></a>
#### 1. Smazání posledního HbA1c se shodou vyčistí profil

**ID:** `SYMBOL-a3e00c4f0326a3e2` · **Funkce:** `66–79` · **Původní název:** `test_smazani_posledniho_hba1c_se_shodou_vycisti_profil`

**Příprava:** Jeden záznam HbA1c 7,1 % s časem 10. 6. 2026 9:00 +02:00 přes [`_post`](#symbol-d5e12887d0d40a57); pak jeho smazání.

**Požadovaný assert contract:** Po zápisu má profil `lab_hba1c` 7,1 (`pytest.approx`) a `lab_hba1c_date` 10. 6. 2026; po smazání jsou obě pole `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Docstring označuje případ jako „dnes spadne“ (historické tvrzení). Vazba: bez CALC karty (případ kontroluje kopii HbA1c nebo váhy v profilu po zápisu a smazání, ne výpočet reportu).

<a id="symbol-e97395f55f57cd57"></a>
#### 2. Smazání HbA1c těsně po místní půlnoci se stále shoduje

**ID:** `SYMBOL-e97395f55f57cd57` · **Funkce:** `82–96` · **Původní název:** `test_smazani_hba1c_tesne_po_pulnoci_mistniho_casu_se_stale_shoduje`

**Příprava:** Záznam HbA1c 7,1 % s časem 10. 6. 2026 0:30 +02:00 (v UTC 9. 6. 22:30); pak smazání.

**Požadovaný assert contract:** Po zápisu je `lab_hba1c_date` 10. 6. 2026; po smazání jsou `lab_hba1c` i `lab_hba1c_date` `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Že při mazání přijde čas z DB v UTC, uvádí docstring; router se zde nečetl. Vazba: bez CALC karty (případ kontroluje kopii HbA1c nebo váhy v profilu po zápisu a smazání, ne výpočet reportu).

<a id="symbol-5e6a9a85e5a8333e"></a>
#### 3. Ručně jiná hodnota HbA1c v profilu zůstane

**ID:** `SYMBOL-5e6a9a85e5a8333e` · **Funkce:** `99–109` · **Původní název:** `test_rucne_jina_hodnota_hba1c_v_profilu_zustane`

**Příprava:** Záznam HbA1c 7,1 % z 10. 6. 2026; pak přes [`_put_profile`](#symbol-676f7a98bc33a0f2) ruční profil 6,5 % s datem 1. 7. 2026; pak smazání záznamu.

**Požadovaný assert contract:** Profil má dál `lab_hba1c` 6,5 a datum 1. 7. 2026.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje kopii HbA1c nebo váhy v profilu po zápisu a smazání, ne výpočet reportu).

<a id="symbol-d181e5ab1a4c481e"></a>
#### 4. Stejná hodnota HbA1c s jiným datem zůstane

**ID:** `SYMBOL-d181e5ab1a4c481e` · **Funkce:** `112–123` · **Původní název:** `test_stejna_hodnota_hba1c_ale_jine_datum_zustane`

**Příprava:** Záznam HbA1c 7,1 % z 10. 6. 2026; ruční profil 7,1 % s datem 1. 5. 2026; smazání záznamu.

**Požadovaný assert contract:** Profil má dál 7,1 a datum 1. 5. 2026 (docstring: porovnává se hodnota i datum).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje kopii HbA1c nebo váhy v profilu po zápisu a smazání, ne výpočet reportu).

<a id="symbol-578e865762e14d2a"></a>
#### 5. Smazání novějšího ze dvou HbA1c vrátí starší

**ID:** `SYMBOL-578e865762e14d2a` · **Funkce:** `126–137` · **Původní název:** `test_smazani_nejnovejsiho_ze_dvou_hba1c_vrati_starsi`

**Příprava:** Záznamy HbA1c 6,8 % z 10. 3. 2026 (+01:00) a 7,1 % z 10. 6. 2026; smazání novějšího.

**Požadovaný assert contract:** Profil má `lab_hba1c` 6,8 a datum 10. 3. 2026 (docstring: dokud historie něco má, profil je nejnovější zbývající záznam).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje kopii HbA1c nebo váhy v profilu po zápisu a smazání, ne výpočet reportu).

<a id="symbol-940b887855cc4ea4"></a>
#### 6. Opakované smazání už smazaného záznamu nesmaže ruční hodnotu

**ID:** `SYMBOL-940b887855cc4ea4` · **Funkce:** `140–153` · **Původní název:** `test_opakovane_smazani_uz_smazaneho_nesmaze_rucni_hodnotu`

**Příprava:** Záznam HbA1c 7,1 % z 10. 6. 2026 a jeho smazání; pak ruční profil se stejným číslem a datem; pak druhé smazání téhož ID.

**Požadovaný assert contract:** Druhé smazání vrátí také 204 (aserce v [`_delete`](#symbol-af27a0fad8b68f72)) a profil má dál 7,1 a 10. 6. 2026.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Docstring zmiňuje opakování z fronty mobilu; zde se volá přímo. Vazba: bez CALC karty (případ kontroluje kopii HbA1c nebo váhy v profilu po zápisu a smazání, ne výpočet reportu).

<a id="symbol-fadb3ca0b673c56d"></a>
#### 7. Smazání poslední váhy se shodou vyčistí profil

**ID:** `SYMBOL-fadb3ca0b673c56d` · **Funkce:** `158–169` · **Původní název:** `test_smazani_posledni_vahy_se_shodou_vycisti_profil`

**Příprava:** Jeden záznam váhy 82,4 kg z 10. 6. 2026; pak jeho smazání.

**Požadovaný assert contract:** Po zápisu má profil `weight_kg` 82,4; po smazání `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Docstring označuje případ jako „dnes spadne“ (historické tvrzení). Vazba: bez CALC karty (případ kontroluje kopii HbA1c nebo váhy v profilu po zápisu a smazání, ne výpočet reportu).

<a id="symbol-a1129511167ff199"></a>
#### 8. Ručně jiná váha v profilu zůstane

**ID:** `SYMBOL-a1129511167ff199` · **Funkce:** `172–179` · **Původní název:** `test_rucne_jina_vaha_v_profilu_zustane`

**Příprava:** Záznam váhy 82,4 kg; ruční profil 80,0 kg; smazání záznamu.

**Požadovaný assert contract:** Profil má dál `weight_kg` 80,0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje kopii HbA1c nebo váhy v profilu po zápisu a smazání, ne výpočet reportu).

<a id="symbol-8f7fa5a23c88bbca"></a>
#### 9. Smazání novější ze dvou vah vrátí starší

**ID:** `SYMBOL-8f7fa5a23c88bbca` · **Funkce:** `182–191` · **Původní název:** `test_smazani_nejnovejsi_ze_dvou_vah_vrati_starsi`

**Příprava:** Záznamy váhy 83,0 kg z 10. 5. 2026 a 82,4 kg z 10. 6. 2026; smazání novější.

**Požadovaný assert contract:** Profil má `weight_kg` 83,0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje kopii HbA1c nebo váhy v profilu po zápisu a smazání, ne výpočet reportu).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-profil-kopie-hba1c-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_profil_kopie_hba1c_2026_09_2x.py` · **Umístění:** `1–191` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje nález HR02, rozhodnutí „nic nezmizí potichu“ a modelovou situaci (HbA1c 7,1 % z června jako překlep). Importuje `uuid`, `date`, `pytest`, `select` ze SQLAlchemy a [`UserProfile`](../backend/modely.md#symbol-79408ccad4866405); má `pytestmark = pytest.mark.asyncio`.

<a id="symbol-6f2745d0b759e0ea"></a>
#### `_profile`

**ID:** `SYMBOL-6f2745d0b759e0ea` · **Umístění:** `33–37` · **Role:** pomocná definice

Asynchronní; vstupy session a ID uživatele. Zavolá `expire_all` (načte čerstvý stav) a vrátí [`UserProfile`](../backend/modely.md#symbol-79408ccad4866405) uživatele nebo `None`. Podle výskytu jména ve zdroji ho používá všech 9 případů modulu.

<a id="symbol-d5e12887d0d40a57"></a>
#### `_post`

**ID:** `SYMBOL-d5e12887d0d40a57` · **Umístění:** `40–51` · **Role:** pomocná definice

Asynchronní; vstupy klient, hlavičky, druh (`hba1c` nebo `weight`), čas měření a hodnota. Pošle `POST /api/v1/<druh>/` s novým klíčem idempotence, aserce vyžaduje 201 a vrátí `id` z odpovědi. Podle výskytu jména ve zdroji ho používá všech 9 případů modulu.

<a id="symbol-af27a0fad8b68f72"></a>
#### `_delete`

**ID:** `SYMBOL-af27a0fad8b68f72` · **Umístění:** `54–56` · **Role:** pomocná definice

Asynchronní; vstupy klient, hlavičky, druh a ID záznamu. Pošle `DELETE` a aserce vyžaduje 204. Podle výskytu jména ve zdroji ho používá všech 9 případů modulu.

<a id="symbol-676f7a98bc33a0f2"></a>
#### `_put_profile`

**ID:** `SYMBOL-676f7a98bc33a0f2` · **Umístění:** `59–61` · **Role:** pomocná definice

Asynchronní; vstupy klient, hlavičky a pole profilu jako klíčové argumenty. Pošle `PUT /api/v1/profile` a aserce vyžaduje 200. Podle výskytu jména ve zdroji ho používají 4 z 9 případů modulu (č. 3, 4, 6, 8).

## Modul 8: `test_prostrik_nikam_2026_09_25.py`

**Zdroj:** `backend/tests/test_prostrik_nikam_2026_09_25.py`

Serverový modul V2a-A1 (C18) hlídá rozhodnutí majitele DK3 / Q3b / K2-6: dávka prostřiku (`is_prime`) se tvrdě označí a nevstupuje do historie jídla (protokolu), pizza efektu, automatického párování ani vyhodnocení návrhu; při označení se odpojí od jídla i návrhu a zasažené záznamy se přepočítají. Jedinou výjimku, odečet zásoby inzulinu v peru, docstring výslovně vylučuje z testu. Modelová situace: prostřik 2 U v 11:58 a 6 U ve 12:02 k obědu ve 12:00; čísla jsou podle docstringu testovací, ne doporučení dávky. Případy volají endpoint dávek, [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c), [`_detect_from_protocols`](../backend/protokoly-jidel.md#symbol-47658e1229553d0b), [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) a vyhodnocení návrhů [`_evaluate_user`](../backend/zpetne-vysledky.md#symbol-35c1eb0e326be3b8). Data zakládají [`_jidlo`](#symbol-eef1b4ef74a5d2ab), [`_polozka`](#symbol-cfb6eb9868112dbb), [`_dose`](#symbol-a458c676cf56b1b8) a [`_cteni`](#symbol-f1afbe2b7c4a0fd2), čas oběda [`_obed`](#symbol-709b2b18866f6757); dávku, protokol a návrh čtou [`_davka`](#symbol-27c7014d370ba39d), [`_protokol`](#symbol-65b008acf87f676e) a [`_sug_znovu`](#symbol-73882f84d44a2112), bolusy protokolu vybírá [`_bolusy`](#symbol-f7c7bc4fd92c07f1) a průběh glykémie dává [`_krivka`](#symbol-37b4bc4ad6e3705b). Vlastní fixture [`invalidace`](#symbol-71b52dad958d4677) zaznamenává přepočty po změně dávky a [`monitor_db`](#symbol-8c570993109d6a46) podstrčí monitoru testovací session přes [`_Ctx`](#symbol-ebeaaa0745f4f1fd). Z testového modulu `tests/test_bolus_golden.py` ([přijatá reference](davka-bolus-golden.md)) se importují [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6), [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116), [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a), [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6), [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) a [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) a automatická fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) (komentář V2c-B/K5-2: vypočtený ISF mimo `FakeDb`), která se tím uplatní na celý modul. Konstanta `URL` nemá vlastní identitu. Docstring uvádí, že každý případ na kódu před opravou spadl (historické tvrzení, zde nespouštěno). Výpočet dávky, IOB ani pizza efektu tato stránka nemění ani nehodnotí. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy mají dekorátor `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-522187c8799bb666"></a>
#### 1. Oběd s prostřikem: protokol jen 6 U a návrh 6 U

**ID:** `SYMBOL-522187c8799bb666` · **Funkce:** `111–153` · **Dekorátor:** ř. 110 · **Původní název:** `test_c18_obed_s_prostrikem_protokol_jen_6_u_a_navrh_6_u`

**Příprava:** Tři obědy (1, 2 a 3 dny zpět, porce 300 g); ke každému v jednom `POST` prostřik 2 U v 11:58 a dávka 6 U ve 12:02 a protokol z [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c). Pak [`detect_delayed_absorption`](../backend/protokoly-jidel.md#symbol-301a9c7a758a182d) nahrazen [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6), serverové IOB [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) nahrazeno [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) s 0,0 a [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) se volá nad [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) se sedmi připravenými výsledky (mimo jiné skutečné protokoly jako historie oběda a řádek profilu [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18)), porcí 300 g, CGM 6,0 a čerstvým časem CGM.

**Požadovaný assert contract:** Každý `POST` vrátí `accepted_count` 2; návrh má `suggested_dose` 6,0 a `breakdown.meal_dose` 6,0; bolusy každého ze tří protokolů jsou přesně `[6.0]`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Pořadí výsledků falešné session je svázané s pořadím dotazů v kalkulačce; komentáře k jednotlivým výsledkům (ISF 2,0, cíl 6,0 apod.) se zde neověřovaly. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-40e46a74120955dd"></a>
#### 2. Nový prostřik se nenaváže na jídlo ani návrh

**ID:** `SYMBOL-40e46a74120955dd` · **Funkce:** `161–177` · **Dekorátor:** ř. 160 · **Původní název:** `test_c18_novy_prostrik_se_nenavaze_na_jidlo_ani_navrh`

**Příprava:** Oběd ve 12:00 a návrh [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0) na 6 U; `POST` prostřiku 2 U v 11:58 s ID návrhu.

**Požadovaný assert contract:** Uložená dávka nemá `meal_event_id` ani `bolus_suggestion_id`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje odpojení prostřiku od jídla a návrhu nebo přestavbu protokolu, ne výpočet).

<a id="symbol-d742af5a065af60e"></a>
#### 3. Označení prostřiku odpojí dávku a přestaví protokol

**ID:** `SYMBOL-d742af5a065af60e` · **Funkce:** `186–227` · **Dekorátor:** ř. 184–185 · **Původní název:** `test_c18_oznaceni_prostriku_odpoji_a_prestavi_protokol`

**Příprava:** Parametrizace `update_existing` (`True` s ID `nova_appka`, `False` s ID `stara_appka`). Oběd, návrh na 6 U a v jednom `POST` dávka 2 U v 11:58 s ID návrhu a dávka 6 U ve 12:02; protokol z [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c). Pak opakovaný `POST` dávky 2 U s `is_prime=True` (a podle parametru s `update_existing`); nakonec ještě jednou totéž.

**Požadovaný assert contract:** Před označením je 2 U napárovaná na jídlo i návrh a protokol má bolusy 2,0 a 6,0. Po označení: stav 201, `is_prime` `True`, bez `meal_event_id`, `meal_carbs_snapshot` i `bolus_suggestion_id`; protokol má jen `[6.0]`; fixture [`invalidace`](#symbol-71b52dad958d4677) zaznamenala volání a poslední má `recompute_iob` `True`. Opakované doručení nepřidá další volání přepočtu.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje odpojení prostřiku od jídla a návrhu nebo přestavbu protokolu, ne výpočet).

<a id="symbol-eb17d969caca1ee7"></a>
#### 4. Označení přes `PATCH` také odpojí

**ID:** `SYMBOL-eb17d969caca1ee7` · **Funkce:** `231–259` · **Dekorátor:** ř. 230 · **Původní název:** `test_c18_patch_prostrik_taky_odpoji`

**Příprava:** [`invalidate_after_dose_mutation`](../backend/invalidace.md#symbol-598a364c957980dd) v `routers.insulin` i v `insulin_service` nahrazen vnořenou funkcí [`test_c18_patch_prostrik_taky_odpoji._nic`](#symbol-e3cb1d9d2ceccfe9). Oběd, dávka 2 U v 11:58 a 6 U ve 12:02, protokol; dávka 2 U je napárovaná na jídlo. Pak `PATCH` dávky s `is_prime` `True`.

**Požadovaný assert contract:** Stav 200 a `meal_event_id` v odpovědi je `None`; v DB má dávka `is_prime` `True` a bez jídla; protokol má jen `[6.0]`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Odpojení od návrhu se zde nekontroluje. Vazba: bez CALC karty (případ kontroluje odpojení prostřiku od jídla a návrhu nebo přestavbu protokolu, ne výpočet).

<a id="symbol-5abfb664238b8a22"></a>
#### 5. Prostřik není další bolus, který potlačí pizza efekt

**ID:** `SYMBOL-5abfb664238b8a22` · **Funkce:** `278–307` · **Dekorátor:** ř. 277 · **Původní název:** `test_c18_prostrik_neni_dalsi_bolus_ktery_potlaci_pizza_efekt`

**Příprava:** Tři obědy, každý s vyhodnoceným protokolem [`MealProtocol`](../backend/modely.md#symbol-afe5bcc1e6b946ec) jen s akcí jídla (300 g, `cgm_before` 6,0), prostřikem 2 U v 60. minutě a CGM po 10 min podle [`_krivka`](#symbol-37b4bc4ad6e3705b) (druhý vzestup); volání [`_detect_from_protocols`](../backend/protokoly-jidel.md#symbol-47658e1229553d0b).

**Požadovaný assert contract:** `detected` je `True` a `protocols_with_second_dose` je 0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Prahy detekce se zde nečetly. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-fa12330fa7ff9130"></a>
#### 6. Prostřik není druhý bolus v protokolu

**ID:** `SYMBOL-fa12330fa7ff9130` · **Funkce:** `311–326` · **Dekorátor:** ř. 310 · **Původní název:** `test_c18_prostrik_neni_druhy_bolus_v_protokolu`

**Příprava:** Oběd ve 12:00; v jednom `POST` dávka 6 U ve 12:02 a prostřik 1 U ve 13:00; protokol z [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c).

**Požadovaný assert contract:** Protokol nemá žádnou bolusovou akci s `time_offset_min` větším než 30.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Docstring zmiňuje prostřik 13:00 „před druhou dávkou“; druhá skutečná dávka v případu není. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-37897066712a379b"></a>
#### 7. Návrh navázaný jen na prostřik se nevyhodnotí

**ID:** `SYMBOL-37897066712a379b` · **Funkce:** `375–387` · **Dekorátor:** ř. 374 · **Původní název:** `test_c18_navrh_navazany_jen_na_prostrik_se_nevyhodnoti`

**Příprava:** Vlastní fixture [`monitor_db`](#symbol-8c570993109d6a46); návrh na 3 U, prostřik 2 U před 5 h navázaný na návrh přes [`_dose`](#symbol-a458c676cf56b1b8) a CGM 7,0 po 5 min po 240 min z [`_cteni`](#symbol-f1afbe2b7c4a0fd2); volání [`_evaluate_user`](../backend/zpetne-vysledky.md#symbol-35c1eb0e326be3b8).

**Požadovaný assert contract:** `outcome` znovu načteného návrhu je `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: [CALC-BOLUS-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-9120110c377c11bc"></a>
#### 8. Okno vyhodnocení začíná skutečnou dávkou, ne prostřikem

**ID:** `SYMBOL-9120110c377c11bc` · **Funkce:** `391–409` · **Dekorátor:** ř. 390 · **Původní název:** `test_c18_okno_vyhodnoceni_zacina_skutecnou_davkou_ne_prostrikem`

**Příprava:** Vlastní fixture [`monitor_db`](#symbol-8c570993109d6a46); návrh na 6 U, prostřik 2 U o 30 min dřív a skutečná dávka 6 U před 5 h, obě navázané na návrh; CGM od skutečné dávky po 5 min po 240 min; volání [`_evaluate_user`](../backend/zpetne-vysledky.md#symbol-35c1eb0e326be3b8).

**Požadovaný assert contract:** `outcome` není `None` a `n_readings` je 49.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Pravidlo díry v datech větší než 15 min uvádí jen docstring. Vazba: [CALC-BOLUS-OUTCOME](../../medicina/zpetne-vysledky.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-prostrik-nikam-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_prostrik_nikam_2026_09_25.py` · **Umístění:** `1–409` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje rozhodnutí DK3 / Q3b / K2-6 a modelovou situaci. Importuje `uuid`, typy času, `pytest`, `select`, `database`, služby `insulin_service` a `meal_protocol_service` (alias `mps`), modely [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0), [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55), [`InsulinDose`](../backend/modely.md#symbol-2827e324fbefd7e7), [`MealEvent`](../backend/modely.md#symbol-438ec91ae7db6b92) a [`MealProtocol`](../backend/modely.md#symbol-afe5bcc1e6b946ec), `bolus_calculator_service` (alias `bcs`), `tasks.bolus_outcome_monitor` (alias `bom`) a pomůcky z `tests.test_bolus_golden` včetně automatické fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791).

<a id="symbol-71b52dad958d4677"></a>
#### `invalidace`

**ID:** `SYMBOL-71b52dad958d4677` · **Umístění:** `51–60` · **Role:** pomocná definice

Fixture (`pytest.fixture`) s parametrem `monkeypatch`. Nahradí [`invalidate_after_dose_mutation`](../backend/invalidace.md#symbol-598a364c957980dd) v `insulin_service` (`raising=False`) vnořenou funkcí [`invalidace._fake`](#symbol-40c33f4eb7d208a5), která zapisuje volání, a vrátí seznam volání. Jménem nebo přes `usefixtures` ji žádají 4 z 8 případů modulu (č. 1, 2, 3, 6).

<a id="symbol-40c33f4eb7d208a5"></a>
#### `invalidace._fake` (vnořená funkce)

**ID:** `SYMBOL-40c33f4eb7d208a5` · **Umístění:** `54–55` · **Role:** pomocná definice · **Vlastník:** [`invalidace`](#symbol-71b52dad958d4677)

Vnořená asynchronní funkce fixture; vstupy ID uživatele, starý čas, nový čas (výchozí `None`) a `recompute_iob` (výchozí `True`). Připojí čtveřici do seznamu volání. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `invalidace`) na ř. 58.

<a id="symbol-709b2b18866f6757"></a>
#### `_obed`

**ID:** `SYMBOL-709b2b18866f6757` · **Umístění:** `63–65` · **Role:** pomocná definice

Vstup počet dní zpět. Vrátí okamžik před tolika dny ve 12:00:00 UTC. Podle výskytu jména ve zdroji ho používá 6 z 8 případů modulu (č. 1, 2, 3, 4, 5, 6).

<a id="symbol-cfb6eb9868112dbb"></a>
#### `_polozka`

**ID:** `SYMBOL-cfb6eb9868112dbb` · **Umístění:** `68–73` · **Role:** pomocná definice

Vstupy množství, čas, klíč (výchozí nové UUID) a další klíčová pole. Vrátí slovník dávky pro `URL`: typ `rapid`, jméno `NovoRapid`, čas ISO, zdroj `novopen6` a klíč idempotence. Podle výskytu jména ve zdroji ho používá 5 z 8 případů modulu (č. 1, 2, 3, 4, 6).

<a id="symbol-eef1b4ef74a5d2ab"></a>
#### `_jidlo`

**ID:** `SYMBOL-eef1b4ef74a5d2ab` · **Umístění:** `76–84` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele, jídlo a čas. Přidá [`MealEvent`](../backend/modely.md#symbol-438ec91ae7db6b92) s porcí 300 g, novým klíčem a zdrojem `mobile`, provede `flush` a vrátí ho. Podle výskytu jména ve zdroji ho používá 6 z 8 případů modulu (č. 1, 2, 3, 4, 5, 6).

<a id="symbol-27c7014d370ba39d"></a>
#### `_davka`

**ID:** `SYMBOL-27c7014d370ba39d` · **Umístění:** `87–92` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele a klíč idempotence. Vrátí jedinou [`InsulinDose`](../backend/modely.md#symbol-2827e324fbefd7e7) (s `populate_existing`). Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 2, 3, 4).

<a id="symbol-65b008acf87f676e"></a>
#### `_protokol`

**ID:** `SYMBOL-65b008acf87f676e` · **Umístění:** `95–99` · **Role:** pomocná definice

Asynchronní; vstupy session a ID jídla. Vrátí jediný [`MealProtocol`](../backend/modely.md#symbol-afe5bcc1e6b946ec) jídla (`scalar_one`, s `populate_existing`). Podle výskytu jména ve zdroji ho používají 4 z 8 případů modulu (č. 1, 3, 4, 6).

<a id="symbol-f7c7bc4fd92c07f1"></a>
#### `_bolusy`

**ID:** `SYMBOL-f7c7bc4fd92c07f1` · **Umístění:** `102–103` · **Role:** pomocná definice

Vstup protokol. Vrátí částky akcí typu `bolus` bez ohledu na `linked_to`. Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 1, 3, 4).

<a id="symbol-e3cb1d9d2ceccfe9"></a>
#### `test_c18_patch_prostrik_taky_odpoji._nic` (vnořená funkce)

**ID:** `SYMBOL-e3cb1d9d2ceccfe9` · **Umístění:** `237–238` · **Role:** pomocná definice · **Vlastník:** [případ 8.4 `test_c18_patch_prostrik_taky_odpoji`](#symbol-eb17d969caca1ee7)

Vnořená asynchronní funkce případu; libovolné argumenty, vrátí `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 240, 241.

<a id="symbol-37b4bc4ad6e3705b"></a>
#### `_krivka`

**ID:** `SYMBOL-37b4bc4ad6e3705b` · **Umístění:** `266–274` · **Role:** pomocná definice

Vstup minuta. Vrátí glykémii po úsecích lineárně: 6,0 → 9,0 do 40. min, → 6,3 do 100. min, → 9,0 do 180. min a pak pokles o 1 za 60 min (docstring: oběd s druhým vzestupem). Podle výskytu jména ve zdroji ho používá 1 z 8 případů modulu (č. 5).

<a id="symbol-ebeaaa0745f4f1fd"></a>
#### `_Ctx`

**ID:** `SYMBOL-ebeaaa0745f4f1fd` · **Umístění:** `333–341` · **Role:** pomocná definice

Asynchronní kontextový správce, který vrací předanou session a nezavírá ji. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nevolá přímo; používá ho helper [`monitor_db`](#symbol-8c570993109d6a46).

<a id="symbol-650287d25ac85641"></a>
#### `_Ctx.__init__` (metoda)

**ID:** `SYMBOL-650287d25ac85641` · **Umístění:** `334–335` · **Role:** pomocná definice · **Vlastník:** [`_Ctx`](#symbol-ebeaaa0745f4f1fd)

Vstup session; uloží ji do `_db`.

<a id="symbol-9f948eaaf9d1f8ee"></a>
#### `_Ctx.__aenter__` (metoda)

**ID:** `SYMBOL-9f948eaaf9d1f8ee` · **Umístění:** `337–338` · **Role:** pomocná definice · **Vlastník:** [`_Ctx`](#symbol-ebeaaa0745f4f1fd)

Asynchronní; vrátí uloženou session.

<a id="symbol-aff106fa76b833d4"></a>
#### `_Ctx.__aexit__` (metoda)

**ID:** `SYMBOL-aff106fa76b833d4` · **Umístění:** `340–341` · **Role:** pomocná definice · **Vlastník:** [`_Ctx`](#symbol-ebeaaa0745f4f1fd)

Asynchronní; vrátí `False`.

<a id="symbol-8c570993109d6a46"></a>
#### `monitor_db`

**ID:** `SYMBOL-8c570993109d6a46` · **Umístění:** `345–347` · **Role:** pomocná definice

Fixture (`pytest.fixture`), žádá `db` a `monkeypatch`. `database.AsyncSessionLocal` nahradí lambdou vracející [`_Ctx`](#symbol-ebeaaa0745f4f1fd) nad testovací session (vnořená lambda, viz tabulku níže) a vrátí session. Jménem nebo přes `usefixtures` ji žádají 2 z 8 případů modulu (č. 7, 8).

<a id="symbol-73882f84d44a2112"></a>
#### `_sug_znovu`

**ID:** `SYMBOL-73882f84d44a2112` · **Umístění:** `350–354` · **Role:** pomocná definice

Asynchronní; vstupy session a návrh. Znovu načte [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0) podle ID (s `populate_existing`). Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 7, 8).

<a id="symbol-a458c676cf56b1b8"></a>
#### `_dose`

**ID:** `SYMBOL-a458c676cf56b1b8` · **Umístění:** `357–362` · **Role:** pomocná definice

Vstupy ID uživatele, čas, množství, ID návrhu a `is_prime` (výchozí `False`). Vrátí neuloženou [`InsulinDose`](../backend/modely.md#symbol-2827e324fbefd7e7) typu `rapid`, jméno `Fiasp`, zdroj `manual`, s novým klíčem a vazbou na návrh. Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 7, 8).

<a id="symbol-f1afbe2b7c4a0fd2"></a>
#### `_cteni`

**ID:** `SYMBOL-f1afbe2b7c4a0fd2` · **Umístění:** `365–371` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele, začátek a minuty. Přidá [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55) s hodnotou 7,0 v daných minutách od začátku (zdroj `dexcom_share`) a provede `flush`. Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 7, 8).

## Modul 9: `test_provoz_backend_2026_09_2x.py`

**Zdroj:** `backend/tests/test_provoz_backend_2026_09_2x.py`

Serverový modul vlny V5-C (realizace auditu z 23. 9. 2026) sdružuje nálezy cache reportů, úloh, logů, nginx a registrace modelů a přesunuté položky reportu z vln V3 a V4: SECOPS10/11 (pojistky nginx), SECOPS12 (invalidace cache reportu maže skutečné soubory), SECOPS13 (cache jádra se po smazání účtu nezapíše), SECOPS14 (zrušený render drží slot, dokud běží jeho vlákno), LOG01 (Q22 B, v logu bez čísel dávek a sacharidů), LOG02 (odvolání souhlasu během dotazu), MIG01 (metadata pro Alembic znají všechny tabulky), V3-1, V3-2, V3-4, V3-7, V3-8, V4-7 a V4-19. Docstring uvádí, že případy s hvězdičkou byly ověřené spuštěním proti kódu před V5-C (historické tvrzení, zde nespouštěno) a spuštění přes `scripts/dev-sandbox-postgres.sh` (nečteno). Na úrovni modulu jsou konstanty `UTC`, `BACKEND` (složka `backend`) a `REPO` (kořen repozitáře) bez vlastní identity; `REPO` po commitu `700456a50` žádná definice nepoužívá. Text konfigurace nginx od commitu `700456a50` (19. 11. 2026, G-2) dostávají případy 12–14 parametrem `conf_cesta` ze značky `_NGINXY` (bez vlastní identity), která bere seznam z pomocné funkce [`nginx_konfigurace`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-35083c3716ecf563) modulu `tests._cesty_repa` (alias `cr`): v úplném repozitáři autora produkční `nginx/nginx.conf` i vzor `deploy/nginx.example.conf`, ve veřejném kódu jen vzor. Dřívější pomocnou funkci `_nginx` commit odebral; nový test `test_g2_nginx_konfigurace_v_repu_2026_11_19` hlídá, že seznam nic nevynechá. Report HTML sestavuje [`_render`](#symbol-bd7cb628333e5fed) přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0), mapy nginx čtou [`_nginx_mapa`](#symbol-dfb051f2ee4135e2), [`_vyhodnot`](#symbol-8b8e8d067fcba3c4) a [`_blokovano`](#symbol-873b83bcad48e4ce), logy zachytává [`_ZachytLog`](#symbol-c766e0ec4d9476f8), tabulky modelů sbírá [`_tabulky_v_models`](#symbol-0d548b554ded001d), data reportu dávají [`_tar_ep`](#symbol-f54a7b911ab96f73), [`_body`](#symbol-5d00366204c4db34), [`_jidlo`](#symbol-58900b7898f1834e), [`_odhad`](#symbol-55b5cc780f985b58), [`_cgm_rada`](#symbol-e0280964a6f81ef9) a [`_jidlo_vcera`](#symbol-980261110c0c9fde) a obrázek [`_png`](#symbol-30526e7c12804399). Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f), [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Soubor se od zmrazeného pinu změnil; rozsahy identit jsou přepočtené na revizi `aae0f183f` (po commitech `700456a50` a `98361b77b`).

### Dohledatelné test cases

<a id="symbol-b414c5f609377730"></a>
#### 1. Invalidace cache reportu smaže skutečný soubor

**ID:** `SYMBOL-b414c5f609377730` · **Funkce:** `62–77` · **Původní název:** `test_secops12_invalidace_smaze_skutecny_soubor_cache`

**Příprava:** `settings.upload_dir` nastaven na `tmp_path`; přes [`_report_cache_path`](../backend/report-cache.md#symbol-18c766243f42ea91) a [`_report_cache_key`](../backend/report-cache.md#symbol-60ee24e11ed2b781) cesty cache pro uživatele 7 a 8 (14 dní, `cs`, revize a okno) a zápis obou přes [`_write_cache_sync`](../backend/report-cache.md#symbol-60117c126ef5d185); pak [`_invalidate_report_cache_sync`](../backend/report-cache.md#symbol-2711892a4f9a398e) pro uživatele 7.

**Požadovaný assert contract:** Oba soubory po zápisu existují; invalidace vrátí aspoň 1, soubor uživatele 7 zmizí a soubor uživatele 8 zůstane.

**Meze:** Docstring popisuje dřívější nesoulad tvaru klíče a jména souboru; test ověřuje jen výsledek na disku v `tmp_path`. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-79f87182e1061ef0"></a>
#### 2. Po smazání účtu se cache jádra nezapíše

**ID:** `SYMBOL-79f87182e1061ef0` · **Funkce:** `125–134` · **Původní název:** `test_secops13_smazany_ucet_cache_jadra_nezapise`

**Příprava:** Harness [`_jadro_harness`](#symbol-3b669a4aff4c9fa6) nahradí výpočet jádra, revizi, okno a čtení i zápis cache; falešná session [`_DbUcet`](#symbol-3f7da39e449ae15b) s neexistujícím účtem; [`build_report_data_cached`](../backend/report-cache-snapshot.md#symbol-12d807abff542678) pro syntetického uživatele 31 (14 dní, `cs`).

**Požadovaný assert contract:** Vrácená data mají značku `core` a do slovníku zápisů se nic nezapsalo.

**Meze:** Testovací e-mail uživatele se neopisuje. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-2f26cf303bd3df37"></a>
#### 3. Pro existující účet se cache jádra zapíše

**ID:** `SYMBOL-2f26cf303bd3df37` · **Funkce:** `137–141` · **Původní název:** `test_secops13_existujici_ucet_cache_zapise`

**Příprava:** Stejný harness [`_jadro_harness`](#symbol-3b669a4aff4c9fa6) a [`_DbUcet`](#symbol-3f7da39e449ae15b) s existujícím účtem.

**Požadovaný assert contract:** Zapsaný slovník má přesně jednu položku.

**Meze:** Obsah položky se nekontroluje. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-29fcfd8298a1686e"></a>
#### 4. Zrušený render drží slot do doběhnutí vlákna

**ID:** `SYMBOL-29fcfd8298a1686e` · **Funkce:** `148–192` · **Původní název:** `test_secops14_zruseny_render_drzi_slot_do_dobehnuti_vlakna`

**Příprava:** [`reset_state_for_tests`](../backend/report-jobs.md) a `CPU_OFFLOAD_ENABLED` na `True`. Vnořená [`test_secops14_zruseny_render_drzi_slot_do_dobehnuti_vlakna.prvni`](#symbol-a55be26645e1b6a3) vezme [`render_slot`](../backend/report-jobs.md) a přes [`run_cpu`](../backend/report-jobs.md) spustí [`test_secops14_zruseny_render_drzi_slot_do_dobehnuti_vlakna.tezka_prace`](#symbol-a94d81d465414990), která čeká na událost; jakmile vlákno běží, první úloha se zruší a spustí se [`test_secops14_zruseny_render_drzi_slot_do_dobehnuti_vlakna.druhy`](#symbol-2b6f0d7d0993c560).

**Požadovaný assert contract:** Vlákno do 5 s nastaví příznak běhu; 0,3 s po spuštění druhé úlohy ještě nevstoupila do slotu; po uvolnění vlákna druhá úloha do 5 s vstoupí. V bloku `finally` se vlákno uvolní, nedokončená druhá úloha zruší a stav se znovu vynuluje.

**Meze:** Časování (0,3 s, 5 s, 10 s) je pevné; výsledek může záviset na rychlosti stroje. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-e5dab9f5eebf14a9"></a>
#### 5. Běžný render beze změny

**ID:** `SYMBOL-e5dab9f5eebf14a9` · **Funkce:** `195–203` · **Původní název:** `test_secops14_bezny_render_beze_zmeny`

**Příprava:** Vynulovaný stav a `CPU_OFFLOAD_ENABLED` na `True`; v prvním slotu [`run_cpu`](../backend/report-jobs.md) s lambdou sčítající dva argumenty (vnořená lambda, viz tabulku níže) a čísly 2 a 3; pak druhý prázdný slot.

**Požadovaný assert contract:** Výsledek je 5 a [`active_jobs`](../backend/report-jobs.md) je po obou slotech prázdný seznam.

**Meze:** Jen sekvenční použití. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-205bd9735cc5e312"></a>
#### 6. Log zásahu pojistky bez čísel dávky

**ID:** `SYMBOL-205bd9735cc5e312` · **Funkce:** `228–261` · **Původní název:** `test_log01_dose_limited_bez_cisel_davky`

**Příprava:** Logger modulu `bolus_calculator_service` nahrazen [`_ZachytLog`](#symbol-c766e0ec4d9476f8), [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) vnořenou [`test_log01_dose_limited_bez_cisel_davky._iob`](#symbol-05d94020329ed3e0) (16,0) a [`_get_avg_tdd`](../backend/isf.md#symbol-9adc07c7113a02e1) vnořenou [`test_log01_dose_limited_bez_cisel_davky._tdd`](#symbol-60675b71e26559a3) (40,0); profil [`UserProfile`](../backend/modely.md#symbol-79408ccad4866405) (cíl 6,0, ISF 2,0, ICR 10,0); [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) pro 200 g sacharidů a IOB 16,0 U (situace z C05).

**Požadovaný assert contract:** `dose_limited.limited` je `True`; událost `suggest.dose_limited` je zalogovaná a poslední záznam neobsahuje klíče `original`, `final`, `portions` ani `portion_multiplier`, má `user_id` testovacího uživatele a v `events` je `G2_kombiob_limit`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Výpočet dávky se zde nehodnotí; kontroluje se jen obsah logu. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-7beb98a6fc109673"></a>
#### 7. Log léčby hypo bez množství a sacharidů

**ID:** `SYMBOL-7beb98a6fc109673` · **Funkce:** `264–280` · **Původní název:** `test_log01_rescue_log_bez_mnozstvi_a_sacharidu`

**Příprava:** Logger `routers.rescue` nahrazen [`_ZachytLog`](#symbol-c766e0ec4d9476f8); [`log_rescue`](../backend/lecba-hypo.md#symbol-e2d6b9bb2d68d637) s tělem [`RescueLogRequest`](../backend/lecba-hypo.md#symbol-0b4cb07db2fbfcf5) (3,0 a 15 g) přímo jako funkce.

**Požadovaný assert contract:** Událost `rescue.log` je zalogovaná; poslední záznam neobsahuje `amount`, `carbs_grams` ani `carb_type`, má `user_id` uživatele a neprázdné `rescue_id`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-1aadde281dfdead6"></a>
#### 8. Traceback v logu zůstává

**ID:** `SYMBOL-1aadde281dfdead6` · **Funkce:** `283–289` · **Původní název:** `test_log01_traceback_zustava`

**Příprava:** Bez databáze; text `backend/utils/logging.py`.

**Požadovaný assert contract:** Text obsahuje `format_exc_info`, `ExceptionRenderer` nebo `dict_tracebacks` a malými písmeny neobsahuje „allowlist“.

**Meze:** Kontroluje jen výskyt textu ve zdroji konfigurace logů, ne její běh. Soubor se zde nečetl. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-541d950db18366a5"></a>
#### 9. Odvolání souhlasu během dotazu neuloží „granted“

**ID:** `SYMBOL-541d950db18366a5` · **Funkce:** `296–323` · **Původní název:** `test_log02_odvolani_behem_dotazu_neulozi_granted`

**Příprava:** Uživatel 424242; [`invalidate_consent_cache`](../backend/serverovy-sber-chyb.md#symbol-5987c2bc71d93081); vnořená třída [`test_log02_odvolani_behem_dotazu_neulozi_granted._Session`](#symbol-245dc081e85cb5bc) při `execute` zavolá [`on_consent_revoked`](../backend/serverovy-sber-chyb.md#symbol-b23ad62b89db9340) a vrátí řádek se stavem `granted`; `database.AsyncSessionLocal` nahrazen lambdou (viz tabulku níže); volání [`_resolve_consented_users`](../backend/serverovy-sber-chyb.md#symbol-3aeb79409b9ad5fb).

**Požadovaný assert contract:** Uživatel není ve výsledku a není ani mezi udělenými souhlasy v [`_cached_consent`](../backend/serverovy-sber-chyb.md#symbol-dba216513e4c866b). V bloku `finally` se cache vyprázdní.

**Meze:** Docstring zmiňuje pětiminutovou platnost cache; délka se zde nekontroluje. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-4dc8fc50512d593c"></a>
#### 10. Bez odvolání beze změny

**ID:** `SYMBOL-4dc8fc50512d593c` · **Funkce:** `326–348` · **Původní název:** `test_log02_bez_odvolani_beze_zmeny`

**Příprava:** Uživatel 424243; vnořená třída [`test_log02_bez_odvolani_beze_zmeny._Session`](#symbol-bc3bb3071856a131) vrátí řádek `granted` bez odvolání; náhrada `AsyncSessionLocal` lambdou.

**Požadovaný assert contract:** Uživatel je ve výsledku [`_resolve_consented_users`](../backend/serverovy-sber-chyb.md#symbol-3aeb79409b9ad5fb) i mezi udělenými souhlasy v cache.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-1dccf7552de71ef9"></a>
#### 11. `import models` zaregistruje všechny tabulky

**ID:** `SYMBOL-1dccf7552de71ef9` · **Funkce:** `367–384` · **Původní název:** `test_mig01_models_registruje_vsechny_tabulky`

**Příprava:** Samostatný interpret Pythonu (`subprocess.run` s `sys.executable`, pracovní složka `backend`, limit 120 s) spustí kód, který importuje `models` a vypíše seřazené tabulky `Base.metadata`; množinu `__tablename__` ze souborů `backend/models/*.py` sbírá [`_tabulky_v_models`](#symbol-0d548b554ded001d).

**Požadovaný assert contract:** Návratový kód je 0 a žádná tabulka ze souborů modelů nechybí mezi registrovanými.

**Meze:** Případ spouští podproces Pythonu; proměnná `pořadí` v kódu podprocesu se nepoužije. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-148f0765a9389a93"></a>
#### 12. Nginx odmítne tělo `x-www-form-urlencoded` na API

**ID:** `SYMBOL-148f0765a9389a93` · **Funkce:** `445–455` · **Dekorátor:** ř. 444 · **Původní název:** `test_secops10_nginx_odmita_urlencoded_telo_na_api`

**Příprava:** Parametrizace `conf_cesta` (značka `_NGINXY`): text každé konfigurace nginx z [`nginx_konfigurace`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-35083c3716ecf563); emulace map `gb_ct_urlencoded` a `gb_api_form_blocked` přes [`_blokovano`](#symbol-873b83bcad48e4ce).

**Požadovaný assert contract:** Je blokovaný `POST` s urlencoded na `/api/v1/labs/documents` i `PUT` s velkými písmeny a `charset` na `/api/v1/meals/5/photo`; blok `location /api/` obsahuje `if ($gb_api_form_blocked)` s `return 415;`.

**Meze:** Emulace map v Pythonu, ne běh nginx (komentář: nginx v sandboxu není). Konfigurace se zde nečetla. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-76a3928f5247c6a1"></a>
#### 13. Nginx nezablokuje mobil, widget ani dohled

**ID:** `SYMBOL-76a3928f5247c6a1` · **Funkce:** `459–478` · **Dekorátor:** ř. 458 · **Původní název:** `test_secops10_nginx_nezablokuje_mobil_widget_ani_dohled`

**Příprava:** Parametrizace `conf_cesta` (značka `_NGINXY`): text každé konfigurace nginx z [`nginx_konfigurace`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-35083c3716ecf563); vyhodnocení přes [`_blokovano`](#symbol-873b83bcad48e4ce).

**Požadovaný assert contract:** Není blokovaný JSON `POST` na přihlášení, multipart `POST` fotky, urlencoded `GET` na `/api/v1/garmin-ciq/current`, urlencoded `POST` na `/api/v1/garmin-ciq/unpair` ani `POST` bez typu na `/api/v1/rescue/log`; produkční `nginx/nginx.conf` obsahuje `listen 9443` a u konfigurace, která `listen 9443` má, část za ním neobsahuje `gb_api_form_blocked`. Vzor `deploy/nginx.example.conf` server dohledu podle komentáře nemá.

**Meze:** Emulace map, ne běh nginx. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-f68ee463dc86378c"></a>
#### 14. Nginx nepředá hlavičku `Range` na API

**ID:** `SYMBOL-f68ee463dc86378c` · **Funkce:** `482–489` · **Dekorátor:** ř. 481 · **Původní název:** `test_secops11_nginx_nepredava_range_na_api`

**Příprava:** Parametrizace `conf_cesta` (značka `_NGINXY`): blok `location /api/` z textu každé konfigurace nginx z [`nginx_konfigurace`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-35083c3716ecf563).

**Požadovaný assert contract:** Blok obsahuje `proxy_set_header Range ""`, `proxy_set_header If-Range ""` a `max_ranges 0`.

**Meze:** Kontroluje jen text konfigurace. Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-1805a7a86a26b138"></a>
#### 15. Verze schématu cache reportu

**ID:** `SYMBOL-1805a7a86a26b138` · **Funkce:** `517–536` · **Původní název:** `test_cache_reportu_v9`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `_REPORT_CACHE_SCHEMA_VERSION` v `routers.report_html` je `gb024-v26` (komentář: diakritika 20. 11. 2026, v25 → v26).

**Meze:** Jméno případu a docstring popisují zvedání verze od v9 do v15; kód požaduje v26. Platí kód (FIND-D3-1783). Vazba: bez CALC karty (případ kontroluje cache, sloty renderu, logy, souhlas, registraci modelů nebo konfiguraci nginx, ne výpočet).

<a id="symbol-01db2cdfa100c82c"></a>
#### 16. Večerní blok bez rady o bolusu

**ID:** `SYMBOL-01db2cdfa100c82c` · **Funkce:** `548–556` · **Původní název:** `test_v3_4_vecer_blok_bez_rady_o_bolusu`

**Příprava:** HTML z [`_render`](#symbol-bd7cb628333e5fed) s polem `advanced` s jedním blokem rizika hypo „Večer“ (18–22, TBR 8,0 %, vysoké riziko).

**Požadovaný assert contract:** HTML neobsahuje „Zvazit snížení večerního bolusu“, obsahuje tučný text bloku `Večer: pod 3,9: 8,0 % (cíl &lt; 4 %)` (cíl pod 4 %) a malými písmeny „probrat s lékařem“.

**Meze:** Komentář B20.7 uvádí, že text bloku se změnil (změna existujícího testu k potvrzení). Řetězec záporné kontroly „Zvazit snížení večerního bolusu“ má od commitu `98361b77b` smíšený tvar (první slovo bez diakritiky, další s ní), takže neodpovídá dřívějšímu textu bez diakritiky ani textu s diakritikou (FIND-D3-3425). Vazba: bez CALC karty (případ kontroluje texty reportu bez terapeutické rady, ne výpočet).

<a id="symbol-c64e89d82ed29f6f"></a>
#### 17. Noční hypo po večerním bolusu bez rady

**ID:** `SYMBOL-c64e89d82ed29f6f` · **Funkce:** `559–564` · **Původní název:** `test_v3_4_nocni_hypo_po_vecernim_bolusu_bez_rady`

**Příprava:** HTML z [`_render`](#symbol-bd7cb628333e5fed) s polem `advanced` se statistikou noci (2 hypo po pozdním bolusu).

**Požadovaný assert contract:** HTML neobsahuje radu o snížení večerního bolusu ani „jídlo před spaním“ a obsahuje „Noční hypo po večerním bolusu“.

**Meze:** Kontroluje jen přítomnost a nepřítomnost textů. Záporná kontrola rady o večerním bolusu hledá od commitu `98361b77b` smíšený tvar „Zvazit snížení večerního bolusu“ (FIND-D3-3425). Vazba: bez CALC karty (případ kontroluje texty reportu bez terapeutické rady, ne výpočet).

<a id="symbol-13ad9a96a88291e4"></a>
#### 18. Rychlý pokles bez rady

**ID:** `SYMBOL-13ad9a96a88291e4` · **Funkce:** `567–571` · **Původní název:** `test_v3_4_rychly_pokles_bez_rady`

**Příprava:** HTML z [`_render`](#symbol-bd7cb628333e5fed) s polem `advanced` se 4 rychlými poklesy.

**Požadovaný assert contract:** HTML neobsahuje „predcasny snack“ ani „nastavení CGM alarmu“ a obsahuje „Rychlý pokles glykem.“.

**Meze:** Kontroluje jen texty. Vazba: bez CALC karty (případ kontroluje texty reportu bez terapeutické rady, ne výpočet).

<a id="symbol-fd5eb9c2636cec8e"></a>
#### 19. Stravovací okno bez rady

**ID:** `SYMBOL-fd5eb9c2636cec8e` · **Funkce:** `574–585` · **Původní název:** `test_v3_4_stravovaci_okno_bez_rady`

**Příprava:** HTML z [`_render`](#symbol-bd7cb628333e5fed) s polem `advanced` se stravovacím oknem (10 dní, 4 dny pozdního jídla) a poli `late_meal_night_hyper_pct` i `late_meal_night_hyper_pct_d86` 75,0 (komentář D8-6: box čte nové pole s prahem 10,0).

**Požadovaný assert contract:** HTML neobsahuje „posun večeře“ ani „snížení večerního bolusu“, obsahuje „4× pozdní jídlo“ (entita `&times;`) a neobsahuje starý práh `CGM &gt;9,0`.

**Meze:** Kontroluje jen texty. Vazba: bez CALC karty (případ kontroluje texty reportu bez terapeutické rady, ne výpočet).

<a id="symbol-8b5613d79428d950"></a>
#### 20. Pravidla epizod TAR bez rady

**ID:** `SYMBOL-8b5613d79428d950` · **Funkce:** `593–596` · **Dekorátor:** ř. 588–592 · **Původní název:** `test_v3_4_tar_pravidla_bez_rady`

**Příprava:** Parametrizace `pricina, zakazane` (3 dvojice: pozdní bolus a pre-bolus, dawn fenomén a úprava bazálu, stres a korekce); HTML z [`_render`](#symbol-bd7cb628333e5fed) s polem `advanced` se čtyřmi epizodami TAR z [`_tar_ep`](#symbol-f54a7b911ab96f73) s danou příčinou.

**Požadovaný assert contract:** HTML neobsahuje zakázaný text a obsahuje „Detekováno 4 hyperglykemických epizod“.

**Meze:** Kontroluje jen texty. Zakázané řetězce „úpravy bazalniho inzulinu“ a „zvazit korekcí“ mají od commitu `98361b77b` smíšený tvar bez diakritiky a s ní (FIND-D3-3425). Vazba: bez CALC karty (případ kontroluje texty reportu bez terapeutické rady, ne výpočet).

<a id="symbol-9397226d9f9c22e9"></a>
#### 21. Časování bolusu bez rady k pre-bolusu

**ID:** `SYMBOL-9397226d9f9c22e9` · **Funkce:** `599–603` · **Původní název:** `test_v3_4_bolus_timing_bez_rady_pre_bolusu`

**Příprava:** HTML z [`_render`](#symbol-bd7cb628333e5fed) s polem `advanced` s časováním bolusu (průměr 12 min, 30 bolusů, 20 % optimálních).

**Požadovaný assert contract:** HTML neobsahuje „zkuste podavat 10-15 min před jídlem“ ani „Cíl: bolus 15 min PŘED jídlem“.

**Meze:** Kontroluje jen nepřítomnost textů. Řetězec „zkuste podavat 10-15 min před jídlem“ má od commitu `98361b77b` smíšený tvar bez diakritiky a s ní (FIND-D3-3425). Vazba: bez CALC karty (případ kontroluje texty reportu bez terapeutické rady, ne výpočet).

<a id="symbol-dc9a913e4cc03681"></a>
#### 22. Léčba hypo bez gramových doporučení a kauzality

**ID:** `SYMBOL-dc9a913e4cc03681` · **Funkce:** `606–616` · **Původní název:** `test_v3_4_lecba_hypo_bez_gramovych_doporuceni_a_kauzality`

**Příprava:** HTML z [`_render`](#symbol-bd7cb628333e5fed) s polem `advanced` s 5 hypo a statistikou léčby (5 léčení, 3 spárovaná s hypo, zotavení 20 a 50 min).

**Požadovaný assert contract:** HTML neobsahuje „Doporučení léčby hypo“, doporučení 10–15 g rychlých sacharidů ani „Léčba zkracuje recovery“; obsahuje řetězce „20“ a „50“ (komentář: popis dat zůstává).

**Meze:** Výskyt „20“ a „50“ kdekoli v HTML je slabá kontrola; nedokládá, že jde právě o doby zotavení. Vazba: bez CALC karty (případ kontroluje texty reportu bez terapeutické rady, ne výpočet).

<a id="symbol-02d70e14c56cb52f"></a>
#### 23. Epizoda TAR až do konce dat se nezahodí

**ID:** `SYMBOL-02d70e14c56cb52f` · **Funkce:** `626–637` · **Původní název:** `test_v3_7_tar_epizoda_do_konce_dat_se_nezahodi`

**Příprava:** Body po 5 min z [`_body`](#symbol-5d00366204c4db34): tři 7,0 a třináct 12,0 mmol/l od 20. 9. 2026 20:00 UTC; [`_detect_tar_episodes`](../backend/report-tar-rebound.md#symbol-193a30827a1ad097) s prahem 10,0.

**Požadovaný assert contract:** Je jedna epizoda s `ongoing_at_data_end` `True` a trváním 70 min.

**Meze:** Komentář B20.5 uvádí změnu očekávání z 60 na 70 min (trvání z času); výpočet trvání se zde nehodnotí. Vazba: [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md).

<a id="symbol-0ae07a2e6ea0b154"></a>
#### 24. Mezera senzoru rozdělí epizodu

**ID:** `SYMBOL-0ae07a2e6ea0b154` · **Funkce:** `640–652` · **Původní název:** `test_v3_7_tar_mezera_senzoru_rozdeli_epizodu`

**Příprava:** Dva úseky po devíti bodech 12,0 (10:00–10:40 a 12:40–13:20) a dva body 7,0 od 13:25; [`_detect_tar_episodes`](../backend/report-tar-rebound.md#symbol-193a30827a1ad097) s prahem 10,0.

**Požadovaný assert contract:** Trvání epizod jsou přesně `[50, 45]` a žádná nepokračuje do konce dat.

**Meze:** Komentář B20.5 uvádí změnu očekávání z `[40, 40]`. Vazba: [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md).

<a id="symbol-404fd0b301ffe514"></a>
#### 25. Uzavřená epizoda beze změny

**ID:** `SYMBOL-404fd0b301ffe514` · **Funkce:** `655–661` · **Původní název:** `test_v3_7_uzavrena_epizoda_beze_zmeny`

**Příprava:** Body 7,0, osmkrát 12,0 a 7,0; [`_detect_tar_episodes`](../backend/report-tar-rebound.md#symbol-193a30827a1ad097) s prahem 10,0.

**Požadovaný assert contract:** Je jedna epizoda s trváním 40 min a `ongoing_at_data_end` `False`.

**Meze:** Komentář B20.5 uvádí změnu očekávání z 35 na 40 min. Vazba: [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md).

<a id="symbol-338461b31f10af92"></a>
#### 26. Render epizody do konce dat je dolní mez

**ID:** `SYMBOL-338461b31f10af92` · **Funkce:** `664–667` · **Původní název:** `test_v3_7_render_tar_do_konce_dat_je_dolni_mez`

**Příprava:** HTML z [`_render`](#symbol-bd7cb628333e5fed) s polem `advanced` s jednou epizodou z [`_tar_ep`](#symbol-f54a7b911ab96f73) s trváním 45 min a `ongoing_at_data_end` `True`.

**Požadovaný assert contract:** HTML obsahuje „≥ 45 min (konec mimo data)“ ve tvaru s entitami.

**Meze:** Kontroluje jen text. Vazba: [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md).

<a id="symbol-e33783daf4c9dc27"></a>
#### 27. Počet jídel vynechaných pro pokrytí

**ID:** `SYMBOL-e33783daf4c9dc27` · **Funkce:** `684–695` · **Původní název:** `test_v3_1_pocet_vynechanych_pro_pokryti`

**Příprava:** Okno 14 dní do teď; pět jídel přes [`_jidlo`](#symbol-58900b7898f1834e) s pokrytím CGM 90, 50, `None`, 40 (nečisté) a 30 % (před 30 dny, mimo okno); [`_pocet_jidel_pod_pokrytim`](../backend/report-korekce-jidla-bloky.md#symbol-2461aa0891425e90).

**Požadovaný assert contract:** Výsledek je 2.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Hranici pokrytí 70 % uvádí jen render v případu 28. Vazba: [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md).

<a id="symbol-2e796de7acb446a3"></a>
#### 28. Render říká, kolik jídel bylo vynecháno

**ID:** `SYMBOL-2e796de7acb446a3` · **Funkce:** `698–709` · **Původní název:** `test_v3_1_render_rika_kolik_jidel_vynechano`

**Příprava:** HTML z [`_render`](#symbol-bd7cb628333e5fed) s polem `advanced` s jedním jídlem v pořadí AUC a třemi vynechanými kvůli pokrytí.

**Požadovaný assert contract:** HTML obsahuje „3 jídla vynechaná“ a „senzor pokryl méně než 70“.

**Meze:** Kontroluje jen texty. Vazba: [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md).

<a id="symbol-de15062eb103fd02"></a>
#### 29. Když je vynecháno vše, report nemlčí

**ID:** `SYMBOL-de15062eb103fd02` · **Funkce:** `712–715` · **Původní název:** `test_v3_1_render_vse_vynechano_neni_ticho`

**Příprava:** HTML z [`_render`](#symbol-bd7cb628333e5fed) s polem `advanced` s prázdným pořadím a pěti vynechanými jídly.

**Požadovaný assert contract:** HTML obsahuje „5 jídel vynecháno“.

**Meze:** Kontroluje jen text. Vazba: [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md).

<a id="symbol-19a65d5582591941"></a>
#### 30. ISF pro událost: den, jinak blok

**ID:** `SYMBOL-19a65d5582591941` · **Funkce:** `733–744` · **Původní název:** `test_v3_2_isf_pro_udalost_den_jinak_blok`

**Příprava:** Odhady z [`_odhad`](#symbol-55b5cc780f985b58) a čas 10. 9. 2026 6:00 UTC (komentář: 8:00 SELČ, blok „rano“) v zóně Europe/Prague; [`_isf_report_pro_udalost`](../backend/report-phantom-isf-auc.md#symbol-4da50607196d0a6d).

**Požadovaný assert contract:** Denní odhad 2,4 s 12 korekcemi dá 2,4; denní se 4 korekcemi a blok „rano“ 1,8 se 6 korekcemi dá 1,8; při bloku jen „vecer“ dá `None`; bez odhadu `None`.

**Meze:** Minimální počty korekcí bere helper ze služby; hodnoty se zde nečetly. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-5cebbcf1b94623b5"></a>
#### 31. Overcorrection z odhadu ISF

**ID:** `SYMBOL-5cebbcf1b94623b5` · **Funkce:** `747–771` · **Původní název:** `test_v3_2_overcorrection_z_odhadu_isf`

**Příprava:** Jedno čtení [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55) 6,0 dvě hodiny před hypem (10. 9. 2026 23:00 UTC); událost hypo s IOB 2,0 U dvě hodiny předem a nadirem 3,4; [`_add_hypo_root_cause`](../backend/report-hypo-souvislosti.md#symbol-d5acc0d821c89fff) s prahem 3,0 a ISF pro událost z lambdy 2,5, pak pro druhou událost z lambdy vracející `None` (vnořené lambdy, viz tabulku níže).

**Požadovaný assert contract:** První událost má `root_cause` `Overcorrection`, druhá ne.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Docstring popisuje druhou situaci s ISF 0,85; kód ji volá bez odhadu (komentář B24.4: parametr záložního ISF zmizel). Platí kód (FIND-D3-1784). Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-d7441b394115af6a"></a>
#### 32. Dva senzory se nemíchají

**ID:** `SYMBOL-d7441b394115af6a` · **Funkce:** `800–819` · **Původní název:** `test_v3_8_dva_senzory_se_nemichaji`

**Příprava:** Jídlo včera ve 12:00 z [`_jidlo_vcera`](#symbol-980261110c0c9fde); přes [`_cgm_rada`](#symbol-e0280964a6f81ef9) Dexcom stále 6,0 a Libre stále 8,6 po 5 min po 300 min (lambdy hodnot, viz tabulku níže); [`run_daily_meal_calculations`](../backend/meal-auc.md#symbol-eda58282ed9358eb).

**Požadovaný assert contract:** Řádek [`MealResponse`](../backend/modely.md#symbol-91155cd80802d62c) jídla má `auc_value` 0,0 a [`MissedBolusEvent`](../backend/modely.md#symbol-3d35f91ac6cf2e00) pro jídlo neexistuje.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-4d8a68b3f91f28ae"></a>
#### 33. Skutečný vzestup na prioritním senzoru se neztiší

**ID:** `SYMBOL-4d8a68b3f91f28ae` · **Funkce:** `822–843` · **Původní název:** `test_v3_8_simulace_skutecny_vzestup_na_prioritnim_se_neztisi`

**Příprava:** Profil s preferencí CGM `dexcom_share`; Dexcom 6,0 a od 60. min stoupá o 0,1 za minutu až na 9,5, Libre stále 8,6 (lambdy hodnot, viz tabulku níže); denní výpočet jídel.

**Požadovaný assert contract:** Vynechaný bolus existuje a `cgm_rise_mmol` je 3,5 (tolerance 0,05).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Docstring: simulace DK5, upozornění musí zůstat i před opravou. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-0eebbc909ea30ad6"></a>
#### 34. Zamrzlé body se nepočítají

**ID:** `SYMBOL-0eebbc909ea30ad6` · **Funkce:** `846–860` · **Původní název:** `test_v3_8_zamrzle_body_se_nepocitaji`

**Příprava:** Jediný senzor 6,0, mezi 90. a 150. min 9,0 s `quality_flag` `frozen` (lambdy hodnoty a příznaku, viz tabulku níže); denní výpočet jídel.

**Požadovaný assert contract:** Vynechaný bolus pro jídlo neexistuje.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-32aab394421f281e"></a>
#### 35. Denní zátěž: chybějící složky jako ranní skóre

**ID:** `SYMBOL-32aab394421f281e` · **Funkce:** `865–877` · **Původní název:** `test_v4_19_denni_zatez_chybejici_slozky_jako_ranni_skore`

**Příprava:** Noc bez teploty, HRV, tepu i skóre; [`strain_for_day_detail`](../backend/ranni-zatez.md#symbol-77582955dc35601f) s 40,0, 6,0 a 55,0 a bez připravenosti; [`calculate_strain_for_day`](../backend/ranni-zatez.md#symbol-891776f0a9dbada2) se stejnými vstupy.

**Požadovaný assert contract:** Skóre detailu je 12 + 2; neznámé složky jsou přesně `temperature`, `hrv`, `sleep`, `rhr` a `readiness`; druhá funkce vrátí 14.

**Meze:** Aritmetiku bodů uvádí docstring; vzorec skóre se zde nehodnotí. Vazba: [CALC-MORNING-STRAIN-INTERNAL](../../technika/ranni-zatez.md).

<a id="symbol-85a66feb68b28794"></a>
#### 36. Úplná noc beze změny

**ID:** `SYMBOL-85a66feb68b28794` · **Funkce:** `880–889` · **Původní název:** `test_v4_19_uplna_noc_beze_zmeny`

**Příprava:** Noc s odchylkou teploty 0,5, HRV 34,0, tepem 60,5 a skóre 70; detail s připraveností 80.

**Požadovaný assert contract:** Neznámé složky jsou prázdné; skóre detailu se rovná [`calculate_strain_for_day`](../backend/ranni-zatez.md#symbol-891776f0a9dbada2) se stejnými vstupy a je 15 + 12 + 8 + 8 + 1.

**Meze:** Rozpis bodů je jen v komentáři. Vazba: [CALC-MORNING-STRAIN-INTERNAL](../../technika/ranni-zatez.md).

<a id="symbol-324d19f38f343129"></a>
#### 37. Render říká dny s neúplnými daty

**ID:** `SYMBOL-324d19f38f343129` · **Funkce:** `892–899` · **Původní název:** `test_v4_19_render_rika_dny_s_neuplnymi_daty`

**Příprava:** HTML z [`_render`](#symbol-bd7cb628333e5fed) s polem `advanced` s ranní zátěží za 5 dní, z toho 2 s neznámými složkami, a dostupnými daty Oura.

**Požadovaný assert contract:** HTML obsahuje „2 z 5 dní“.

**Meze:** Kontroluje jen text. Vazba: [CALC-MORNING-STRAIN-INTERNAL](../../technika/ranni-zatez.md).

<a id="symbol-7b95726488d8fa43"></a>
#### 38. Chyba šifrování fotky katalogu je 503

**ID:** `SYMBOL-7b95726488d8fa43` · **Funkce:** `919–930` · **Původní název:** `test_v4_7_chyba_sifrovani_katalogu_je_503`

**Příprava:** Vlastní fixture [`_fotky_zapnute`](#symbol-fbb313f7b72aef41); `storage_service.encrypt_bytes` nahrazen vnořenou funkcí [`test_v4_7_chyba_sifrovani_katalogu_je_503._bez_klice`](#symbol-17e14014cd2d2566) (vždy `RuntimeError`); `POST` fotky PNG z [`_png`](#symbol-30526e7c12804399) k jídlu z `test_meal`.

**Požadovaný assert contract:** Stav je 503.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Docstring: dřív každá výjimka vedla na 415 a telefon fotku zahodil. Vazba: bez CALC karty (případ kontroluje stavový kód nahrání fotky katalogu, ne výpočet).

<a id="symbol-a5b7951ff3ff5844"></a>
#### 39. Poškozený obrázek dál vrací 415

**ID:** `SYMBOL-a5b7951ff3ff5844` · **Funkce:** `933–938` · **Původní název:** `test_v4_7_poskozeny_obrazek_dal_415`

**Příprava:** Fixture [`_fotky_zapnute`](#symbol-fbb313f7b72aef41); `POST` souboru s hlavičkou PNG a poškozeným zbytkem.

**Požadovaný assert contract:** Stav je 415.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje stavový kód nahrání fotky katalogu, ne výpočet).

<a id="symbol-c98514cfc19b4735"></a>
#### 40. Platná fotka projde

**ID:** `SYMBOL-c98514cfc19b4735` · **Funkce:** `941–944` · **Původní název:** `test_v4_7_platna_fotka_projde`

**Příprava:** Fixture [`_fotky_zapnute`](#symbol-fbb313f7b72aef41); `POST` platného PNG z [`_png`](#symbol-30526e7c12804399).

**Požadovaný assert contract:** Stav je 200.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje stavový kód nahrání fotky katalogu, ne výpočet).

<a id="novy-symbol-test-provoz-backend-2026-09-2x-test-g2-nginx-konfigurace-v-repu-2026-11-19"></a>
#### Nový symbol mimo zmrazený inventář: Mezi konfiguracemi nginx je vždy vzor a v úplném repozitáři i produkce

**ID:** žádné (nový symbol, není klíčem C1) · **Funkce:** `397–401` · **Původní název:** `test_g2_nginx_konfigurace_v_repu_2026_11_19`

**Příprava:** Seznam konfigurací nginx z [`nginx_konfigurace`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-35083c3716ecf563).

**Požadovaný assert contract:** Seznam obsahuje veřejný vzor `NGINX_VZOR`; v úplném repozitáři autora (`SOUKROME_REPO`) obsahuje i produkční `NGINX_PRODUKCE`.

**Meze:** Podle docstringu měřidlo pro případy SECOPS10/11 (12–14), aby parametrizace tiše nic nevynechala. Přidal ho commit `700456a50` (19. 11. 2026). Nový případ mimo zmrazený inventář, není klíčem C1. Vazba: bez CALC karty (případ kontroluje seznam konfigurací nginx, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-provoz-backend-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_provoz_backend_2026_09_2x.py` · **Umístění:** `1–945` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vyjmenovává nálezy vlny V5-C a přesunuté položky reportu. Importuje standardní moduly (`asyncio`, `ast`, `io`, `json`, `re`, `subprocess`, `sys`, `threading`, `uuid`, `suppress`, typy času, `Path`, `SimpleNamespace`), `pytest`, `insert` a `select`, `settings`, modely [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55), [`MealEvent`](../backend/modely.md#symbol-438ec91ae7db6b92), [`MealResponse`](../backend/modely.md#symbol-91155cd80802d62c), [`MissedBolusEvent`](../backend/modely.md#symbol-3d35f91ac6cf2e00) a [`UserProfile`](../backend/modely.md#symbol-79408ccad4866405), `routers.export_report` (alias `er`), `routers.report_html` (alias `rh`) a `services.report_jobs`.

<a id="symbol-3f7da39e449ae15b"></a>
#### `_DbUcet`

**ID:** `SYMBOL-3f7da39e449ae15b` · **Umístění:** `84–94` · **Role:** pomocná definice

Docstring: session pro [`build_report_data_cached`](../backend/report-cache-snapshot.md#symbol-12d807abff542678) s profilem a existencí účtu. Podle výskytu jména ve zdroji ho používají 2 ze 40 případů modulu (č. 2, 3).

<a id="symbol-577bfe91aa806f1e"></a>
#### `_DbUcet.__init__` (metoda)

**ID:** `SYMBOL-577bfe91aa806f1e` · **Umístění:** `87–88` · **Role:** pomocná definice · **Vlastník:** [`_DbUcet`](#symbol-3f7da39e449ae15b)

Vstup `ucet_existuje`; uloží ho.

<a id="symbol-fb98caa5a001c2b2"></a>
#### `_DbUcet.execute` (metoda)

**ID:** `SYMBOL-fb98caa5a001c2b2` · **Umístění:** `90–91` · **Role:** pomocná definice · **Vlastník:** [`_DbUcet`](#symbol-3f7da39e449ae15b)

Asynchronní; libovolné argumenty. Vrátí objekt, jehož `scalar_one_or_none` je lambda vracející `None` (vnořená lambda, viz tabulku níže).

<a id="symbol-202a8ee4d76277d8"></a>
#### `_DbUcet.scalar` (metoda)

**ID:** `SYMBOL-202a8ee4d76277d8` · **Umístění:** `93–94` · **Role:** pomocná definice · **Vlastník:** [`_DbUcet`](#symbol-3f7da39e449ae15b)

Asynchronní; vrátí 1, když účet existuje, jinak `None`.

<a id="symbol-3b669a4aff4c9fa6"></a>
#### `_jadro_harness`

**ID:** `SYMBOL-3b669a4aff4c9fa6` · **Umístění:** `97–122` · **Role:** pomocná definice

Vstup `monkeypatch`. Nahradí [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) vnořenou [`_jadro_harness.fake_core`](#symbol-fbf41e27472599c9), [`_report_data_revision`](../backend/report-cache.md#symbol-8fe8c6964746c926) [`_jadro_harness.fake_revision`](#symbol-6ee6b5f18d19493b), [`_report_window_key`](../backend/report-cache.md#symbol-0d41d0476a4585ef) [`_jadro_harness.fake_window`](#symbol-227416ad351d5c5f), [`_read_cached_artifact`](../backend/report-cache.md#symbol-b73a27946b4624d6) [`_jadro_harness.fake_read`](#symbol-dffcfc06c965c27a) a [`_write_cached_artifact`](../backend/report-cache.md#symbol-f062dcff8192a568) [`_jadro_harness.fake_write`](#symbol-3df33a84ce7369d7); [`_core_cache_dump`](../backend/report-cache-snapshot.md#symbol-cfd2d744b71ec67f) nahradí lambdou vracející `{}` (vnořená lambda, viz tabulku níže) a vyprázdní `_CORE_CACHE_LOCKS`. Vrátí slovník zápisů. Podle výskytu jména ve zdroji ho používají 2 ze 40 případů modulu (č. 2, 3).

<a id="symbol-fbf41e27472599c9"></a>
#### `_jadro_harness.fake_core` (vnořená funkce)

**ID:** `SYMBOL-fbf41e27472599c9` · **Umístění:** `100–101` · **Role:** pomocná definice · **Vlastník:** [`_jadro_harness`](#symbol-3b669a4aff4c9fa6)

Vnořená asynchronní funkce; vstupy uživatel, dny, session a klíčové argumenty. Vrátí objekt se značkou `core`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_jadro_harness`) na ř. 115.

<a id="symbol-6ee6b5f18d19493b"></a>
#### `_jadro_harness.fake_revision` (vnořená funkce)

**ID:** `SYMBOL-6ee6b5f18d19493b` · **Umístění:** `103–104` · **Role:** pomocná definice · **Vlastník:** [`_jadro_harness`](#symbol-3b669a4aff4c9fa6)

Vnořená asynchronní funkce; vrátí `rev-1`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_jadro_harness`) na ř. 116.

<a id="symbol-227416ad351d5c5f"></a>
#### `_jadro_harness.fake_window` (vnořená funkce)

**ID:** `SYMBOL-227416ad351d5c5f` · **Umístění:** `106–107` · **Role:** pomocná definice · **Vlastník:** [`_jadro_harness`](#symbol-3b669a4aff4c9fa6)

Vnořená asynchronní funkce; vrátí `2026-09-26`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_jadro_harness`) na ř. 117.

<a id="symbol-dffcfc06c965c27a"></a>
#### `_jadro_harness.fake_read` (vnořená funkce)

**ID:** `SYMBOL-dffcfc06c965c27a` · **Umístění:** `109–110` · **Role:** pomocná definice · **Vlastník:** [`_jadro_harness`](#symbol-3b669a4aff4c9fa6)

Vnořená asynchronní funkce; vstup klíč cache, vrátí `None` (cache je prázdná). Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_jadro_harness`) na ř. 118.

<a id="symbol-3df33a84ce7369d7"></a>
#### `_jadro_harness.fake_write` (vnořená funkce)

**ID:** `SYMBOL-3df33a84ce7369d7` · **Umístění:** `112–113` · **Role:** pomocná definice · **Vlastník:** [`_jadro_harness`](#symbol-3b669a4aff4c9fa6)

Vnořená asynchronní funkce; vstupy klíč a artefakt, zapíše je do slovníku zápisů. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_jadro_harness`) na ř. 119.

<a id="symbol-a94d81d465414990"></a>
#### `test_secops14_zruseny_render_drzi_slot_do_dobehnuti_vlakna.tezka_prace` (vnořená funkce)

**ID:** `SYMBOL-a94d81d465414990` · **Umístění:** `157–160` · **Role:** pomocná definice · **Vlastník:** [případ 9.4 `test_secops14_zruseny_render_drzi_slot_do_dobehnuti_vlakna`](#symbol-29fcfd8298a1686e)

Vnořená funkce případu: nastaví příznak, že vlákno běží, čeká až 10 s na uvolnění a vrátí 1. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 164.

<a id="symbol-a55be26645e1b6a3"></a>
#### `test_secops14_zruseny_render_drzi_slot_do_dobehnuti_vlakna.prvni` (vnořená funkce)

**ID:** `SYMBOL-a55be26645e1b6a3` · **Umístění:** `162–164` · **Role:** pomocná definice · **Vlastník:** [případ 9.4 `test_secops14_zruseny_render_drzi_slot_do_dobehnuti_vlakna`](#symbol-29fcfd8298a1686e)

Vnořená asynchronní funkce případu: v [`render_slot`](../backend/report-jobs.md) pro uživatele 1 spustí přes [`run_cpu`](../backend/report-jobs.md) těžkou práci. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 174.

<a id="symbol-2b6f0d7d0993c560"></a>
#### `test_secops14_zruseny_render_drzi_slot_do_dobehnuti_vlakna.druhy` (vnořená funkce)

**ID:** `SYMBOL-2b6f0d7d0993c560` · **Umístění:** `168–170` · **Role:** pomocná definice · **Vlastník:** [případ 9.4 `test_secops14_zruseny_render_drzi_slot_do_dobehnuti_vlakna`](#symbol-29fcfd8298a1686e)

Vnořená asynchronní funkce případu: v [`render_slot`](../backend/report-jobs.md) pro uživatele 2 nastaví událost vstupu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 179.

<a id="symbol-c766e0ec4d9476f8"></a>
#### `_ZachytLog`

**ID:** `SYMBOL-c766e0ec4d9476f8` · **Umístění:** `210–225` · **Role:** pomocná definice

Náhrada loggeru: metody `info`, `warning`, `error`, `debug`, `exception` a `critical` zapisují trojici úroveň, událost a klíčové argumenty do `udalosti`; jiný atribut vyhodí `AttributeError`; `najdi` vrátí klíčové argumenty záznamů dané události. Podle výskytu jména ve zdroji ho používají 2 ze 40 případů modulu (č. 6, 7).

<a id="symbol-e564452b270ab438"></a>
#### `_ZachytLog.__init__` (metoda)

**ID:** `SYMBOL-e564452b270ab438` · **Umístění:** `211–212` · **Role:** pomocná definice · **Vlastník:** [`_ZachytLog`](#symbol-c766e0ec4d9476f8)

Založí prázdný seznam `udalosti`.

<a id="symbol-50aeba39df7fdb45"></a>
#### `_ZachytLog._zapis` (metoda)

**ID:** `SYMBOL-50aeba39df7fdb45` · **Umístění:** `214–217` · **Role:** pomocná definice · **Vlastník:** [`_ZachytLog`](#symbol-c766e0ec4d9476f8)

Vstup úroveň; vrátí vnořenou funkci [`_ZachytLog._zapis._f`](#symbol-4dc334f48076b67e) pro tuto úroveň.

<a id="symbol-4dc334f48076b67e"></a>
#### `_ZachytLog._zapis._f` (vnořená funkce)

**ID:** `SYMBOL-4dc334f48076b67e` · **Umístění:** `215–216` · **Role:** pomocná definice · **Vlastník:** [`_ZachytLog._zapis`](#symbol-50aeba39df7fdb45)

Vnořená funkce; vstupy událost, poziční a klíčové argumenty. Připojí úroveň, událost a klíčové argumenty do `udalosti`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_ZachytLog._zapis`) na ř. 217.

<a id="symbol-3b01b9a9d07d954e"></a>
#### `_ZachytLog.__getattr__` (metoda)

**ID:** `SYMBOL-3b01b9a9d07d954e` · **Umístění:** `219–222` · **Role:** pomocná definice · **Vlastník:** [`_ZachytLog`](#symbol-c766e0ec4d9476f8)

Pro jména šesti úrovní logu vrátí zapisovač z `_zapis`, jinak vyhodí `AttributeError`.

<a id="symbol-610bfe5bd4ebf184"></a>
#### `_ZachytLog.najdi` (metoda)

**ID:** `SYMBOL-610bfe5bd4ebf184` · **Umístění:** `224–225` · **Role:** pomocná definice · **Vlastník:** [`_ZachytLog`](#symbol-c766e0ec4d9476f8)

Vstup jméno události; vrátí seznam klíčových argumentů jejích záznamů.

<a id="symbol-05d94020329ed3e0"></a>
#### `test_log01_dose_limited_bez_cisel_davky._iob` (vnořená funkce)

**ID:** `SYMBOL-05d94020329ed3e0` · **Umístění:** `234–235` · **Role:** pomocná definice · **Vlastník:** [případ 9.6 `test_log01_dose_limited_bez_cisel_davky`](#symbol-205bd9735cc5e312)

Vnořená asynchronní funkce případu; vstupy session a ID uživatele, vrátí 16,0 (náhrada serverového IOB). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 242.

<a id="symbol-60675b71e26559a3"></a>
#### `test_log01_dose_limited_bez_cisel_davky._tdd` (vnořená funkce)

**ID:** `SYMBOL-60675b71e26559a3` · **Umístění:** `237–238` · **Role:** pomocná definice · **Vlastník:** [případ 9.6 `test_log01_dose_limited_bez_cisel_davky`](#symbol-205bd9735cc5e312)

Vnořená asynchronní funkce případu; vstupy session a ID uživatele, vrátí 40,0 (náhrada průměrného TDD). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 243.

<a id="symbol-245dc081e85cb5bc"></a>
#### `test_log02_odvolani_behem_dotazu_neulozi_granted._Session` (vnořená třída)

**ID:** `SYMBOL-245dc081e85cb5bc` · **Umístění:** `305–314` · **Role:** pomocná definice · **Vlastník:** [případ 9.9 `test_log02_odvolani_behem_dotazu_neulozi_granted`](#symbol-541d950db18366a5)

Vnořená třída případu: asynchronní kontextový správce místo `database.AsyncSessionLocal`, jehož `execute` během čekání odvolá souhlas. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 9) na ř. 316.

<a id="symbol-0aabfd888887a3ea"></a>
#### `test_log02_odvolani_behem_dotazu_neulozi_granted._Session.__aenter__` (metoda)

**ID:** `SYMBOL-0aabfd888887a3ea` · **Umístění:** `306–307` · **Role:** pomocná definice · **Vlastník:** [`test_log02_odvolani_behem_dotazu_neulozi_granted._Session`](#symbol-245dc081e85cb5bc)

Asynchronní; vrátí sebe.

<a id="symbol-8174ae03a4a6b298"></a>
#### `test_log02_odvolani_behem_dotazu_neulozi_granted._Session.__aexit__` (metoda)

**ID:** `SYMBOL-8174ae03a4a6b298` · **Umístění:** `309–310` · **Role:** pomocná definice · **Vlastník:** [`test_log02_odvolani_behem_dotazu_neulozi_granted._Session`](#symbol-245dc081e85cb5bc)

Asynchronní; vrátí `False`.

<a id="symbol-a7309d5bd5f0bb73"></a>
#### `test_log02_odvolani_behem_dotazu_neulozi_granted._Session.execute` (metoda)

**ID:** `SYMBOL-a7309d5bd5f0bb73` · **Umístění:** `312–314` · **Role:** pomocná definice · **Vlastník:** [`test_log02_odvolani_behem_dotazu_neulozi_granted._Session`](#symbol-245dc081e85cb5bc)

Asynchronní; vstup dotaz. Zavolá [`on_consent_revoked`](../backend/serverovy-sber-chyb.md#symbol-b23ad62b89db9340) pro uživatele případu (komentář: odvolání přesně během čekání) a vrátí objekt, jehož `all` je lambda s řádkem uživatele, stavem `granted` a verzí 1 (vnořená lambda, viz tabulku níže).

<a id="symbol-bc3bb3071856a131"></a>
#### `test_log02_bez_odvolani_beze_zmeny._Session` (vnořená třída)

**ID:** `SYMBOL-bc3bb3071856a131` · **Umístění:** `333–341` · **Role:** pomocná definice · **Vlastník:** [případ 9.10 `test_log02_bez_odvolani_beze_zmeny`](#symbol-4dc8fc50512d593c)

Vnořená třída případu: asynchronní kontextový správce místo `database.AsyncSessionLocal`, jehož `execute` vrátí souhlas bez odvolání. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 343.

<a id="symbol-7c001b2a8f0e2e8c"></a>
#### `test_log02_bez_odvolani_beze_zmeny._Session.__aenter__` (metoda)

**ID:** `SYMBOL-7c001b2a8f0e2e8c` · **Umístění:** `334–335` · **Role:** pomocná definice · **Vlastník:** [`test_log02_bez_odvolani_beze_zmeny._Session`](#symbol-bc3bb3071856a131)

Asynchronní; vrátí sebe.

<a id="symbol-13abb68ce75e42dd"></a>
#### `test_log02_bez_odvolani_beze_zmeny._Session.__aexit__` (metoda)

**ID:** `SYMBOL-13abb68ce75e42dd` · **Umístění:** `337–338` · **Role:** pomocná definice · **Vlastník:** [`test_log02_bez_odvolani_beze_zmeny._Session`](#symbol-bc3bb3071856a131)

Asynchronní; vrátí `False`.

<a id="symbol-d15b8b7d7cf04137"></a>
#### `test_log02_bez_odvolani_beze_zmeny._Session.execute` (metoda)

**ID:** `SYMBOL-d15b8b7d7cf04137` · **Umístění:** `340–341` · **Role:** pomocná definice · **Vlastník:** [`test_log02_bez_odvolani_beze_zmeny._Session`](#symbol-bc3bb3071856a131)

Asynchronní; vstup dotaz. Vrátí objekt, jehož `all` je lambda s řádkem uživatele, stavem `granted` a verzí 1 (vnořená lambda, viz tabulku níže).

<a id="symbol-0d548b554ded001d"></a>
#### `_tabulky_v_models`

**ID:** `SYMBOL-0d548b554ded001d` · **Umístění:** `355–364` · **Role:** pomocná definice

Bez vstupu. Soubory `backend/models/*.py` jeden po druhém rozparsuje modulem `ast` a sebere řetězcové hodnoty přiřazení do `__tablename__`; vrátí množinu jmen. Podle výskytu jména ve zdroji ho používá 1 ze 40 případů modulu (č. 11).

<a id="symbol-a9d16e2e6bde16a9"></a>
#### `_nginx` (vyřazená jednotka)

**ID:** `SYMBOL-a9d16e2e6bde16a9` · **Poslední poloha:** `390–391` (revize `d0e4e8741`) · **Jméno:** `_nginx`

Pomocnou funkci commit `700456a50` (19. 11. 2026, G-2) z veřejného souboru odebral: případy 12–14 dostávají konfiguraci nginx parametrem `conf_cesta` (značka `_NGINXY`) ze seznamu [`nginx_konfigurace`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-35083c3716ecf563) a text čtou samy. Identita zůstává kvůli stabilním odkazům; poloha platí pro revizi `d0e4e8741`.

<a id="symbol-dfb051f2ee4135e2"></a>
#### `_nginx_mapa`

**ID:** `SYMBOL-dfb051f2ee4135e2` · **Umístění:** `404–421` · **Role:** pomocná definice

Vstupy text konfigurace a jméno proměnné. Regulárním výrazem najde blok `map … $proměnná { … }` (aserce, že existuje) a vrátí zdrojový výraz, seznam dvojic klíč a hodnota (bez komentářů a středníků) a hodnotu `default`. Podle výskytu jména ve zdroji ho žádný ze 40 případů modulu nevolá přímo; používá ho helper [`_blokovano`](#symbol-873b83bcad48e4ce).

<a id="symbol-8b8e8d067fcba3c4"></a>
#### `_vyhodnot`

**ID:** `SYMBOL-8b8e8d067fcba3c4` · **Umístění:** `424–434` · **Role:** pomocná definice

Vstupy pravidla, výchozí hodnota a vstup. Postupně zkouší klíče: `~*` jako regulární výraz bez ohledu na velikost písmen, `~` jako regulární výraz, jinak přesnou shodu; vrátí hodnotu prvního pravidla, které sedí, jinak výchozí. Podle výskytu jména ve zdroji ho žádný ze 40 případů modulu nevolá přímo; používá ho helper [`_blokovano`](#symbol-873b83bcad48e4ce).

<a id="symbol-873b83bcad48e4ce"></a>
#### `_blokovano`

**ID:** `SYMBOL-873b83bcad48e4ce` · **Umístění:** `437–441` · **Role:** pomocná definice

Vstupy text konfigurace a klíčové `content_type`, `metoda` a `uri`. Přes mapu `gb_ct_urlencoded` vyhodnotí typ obsahu a výsledek spojený s metodou a URI vyhodnotí mapou `gb_api_form_blocked`; vrátí, zda je výsledek `1`. Podle výskytu jména ve zdroji ho používají 2 ze 40 případů modulu (č. 12, 13).

<a id="symbol-bd7cb628333e5fed"></a>
#### `_render`

**ID:** `SYMBOL-bd7cb628333e5fed` · **Umístění:** `496–514` · **Role:** pomocná definice

Klíčové vstupy `advanced`, `tir` (80,0), `tbr1` (1,0) a `period_days` (14). Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) s daty CGM (4000 čtení, průměr 6,5, senzor 95 %), prázdnými odhady ISF, výchozí kvalitou a `advanced` s cílovým rozsahem 3,9–10,0 a TIR, doplněným o předané pole, a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v locale `cs`. Podle výskytu jména ve zdroji ho používá 11 ze 40 případů modulu (č. 16, 17, 18, 19, 20, 21, 22, 26, 28, 29, 37).

<a id="symbol-f54a7b911ab96f73"></a>
#### `_tar_ep`

**ID:** `SYMBOL-f54a7b911ab96f73` · **Umístění:** `541–545` · **Role:** pomocná definice

Vstupy příčina a index. Vrátí slovník epizody TAR 1. 9. 2026 + index dní ve 12:00 UTC (místně 14:00), trvání 60 min, vrchol 14,0, úroveň `TAR1`, ne noční, s danou `root_cause`. Podle výskytu jména ve zdroji ho používají 2 ze 40 případů modulu (č. 20, 26).

<a id="symbol-5d00366204c4db34"></a>
#### `_body`

**ID:** `SYMBOL-5d00366204c4db34` · **Umístění:** `621–623` · **Role:** pomocná definice

Vstupy začátek, seznam hodnot a krok (výchozí 5 min). Vrátí objekty s `timestamp` a `value` po kroku. Podle výskytu jména ve zdroji ho používají 3 ze 40 případů modulu (č. 23, 24, 25).

<a id="symbol-58900b7898f1834e"></a>
#### `_jidlo`

**ID:** `SYMBOL-58900b7898f1834e` · **Umístění:** `672–681` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele, čas, pokrytí a klíčové `auc` (300,0), `clean` (`True`) a `nazev`. Přidá [`MealEvent`](../backend/modely.md#symbol-438ec91ae7db6b92) a k němu [`MealResponse`](../backend/modely.md#symbol-91155cd80802d62c) s AUC, vrcholem 9,0, pokrytím CGM a příznakem čistoty; vrátí ID jídla. Podle výskytu jména ve zdroji ho používá 1 ze 40 případů modulu (č. 27).

<a id="symbol-55b5cc780f985b58"></a>
#### `_odhad`

**ID:** `SYMBOL-55b5cc780f985b58` · **Umístění:** `720–730` · **Role:** pomocná definice

Klíčové vstupy `den`, `den_n` a `bloky`. Uvnitř importuje `services.isf_service`; pro bloky z `BLOKY` založí přes vnořenou [`_odhad._u`](#symbol-3c908a36013f7c6f) nepoužitelnou úroveň, předané bloky přepíše a vrátí [`IsfOdhad`](../backend/isf.md#symbol-50c94d1ef487014b) s denní úrovní, časem „teď“ a oknem 90 dní. Podle výskytu jména ve zdroji ho používá 1 ze 40 případů modulu (č. 30).

<a id="symbol-3c908a36013f7c6f"></a>
#### `_odhad._u` (vnořená funkce)

**ID:** `SYMBOL-3c908a36013f7c6f` · **Umístění:** `723–725` · **Role:** pomocná definice · **Vlastník:** [`_odhad`](#symbol-55b5cc780f985b58)

Vnořená funkce; vstupy ISF, počet korekcí a minimum. Vrátí [`IsfUroven`](../backend/isf.md#symbol-bec00c23207f2b65), použitelnou, když ISF není `None` a počet dosáhne minima. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_odhad`) na ř. 726, 728, 729.

<a id="symbol-e0280964a6f81ef9"></a>
#### `_cgm_rada`

**ID:** `SYMBOL-e0280964a6f81ef9` · **Umístění:** `776–785` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele, začátek, počet minut, funkce hodnoty, zdroj, klíč, krok (výchozí 5) a příznak (hodnota nebo funkce). Vloží řádky [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55) hromadným `insert` a provede `flush`. Podle výskytu jména ve zdroji ho používají 3 ze 40 případů modulu (č. 32, 33, 34).

<a id="symbol-980261110c0c9fde"></a>
#### `_jidlo_vcera`

**ID:** `SYMBOL-980261110c0c9fde` · **Umístění:** `788–797` · **Role:** pomocná definice

Asynchronní; vstupy session a ID uživatele. Přidá [`MealEvent`](../backend/modely.md#symbol-438ec91ae7db6b92) „Testovaci obed“ včera ve 12:00 UTC a vrátí jeho ID a čas. Podle výskytu jména ve zdroji ho používají 3 ze 40 případů modulu (č. 32, 33, 34).

<a id="symbol-30526e7c12804399"></a>
#### `_png`

**ID:** `SYMBOL-30526e7c12804399` · **Umístění:** `904–910` · **Role:** pomocná definice

Bez vstupu. Přes PIL vytvoří zelený obrázek RGB 32 × 32 a vrátí ho jako bajty PNG. Podle výskytu jména ve zdroji ho používají 2 ze 40 případů modulu (č. 38, 40).

<a id="symbol-fbb313f7b72aef41"></a>
#### `_fotky_zapnute`

**ID:** `SYMBOL-fbb313f7b72aef41` · **Umístění:** `914–916` · **Role:** pomocná definice

Fixture (`pytest.fixture`) s parametry `monkeypatch` a `tmp_path`. Zapne `settings.enable_photo_upload` a nastaví `upload_dir` do `tmp_path` (`raising=False`). Jménem nebo přes `usefixtures` ji žádají 3 ze 40 případů modulu (č. 38, 39, 40).

<a id="symbol-17e14014cd2d2566"></a>
#### `test_v4_7_chyba_sifrovani_katalogu_je_503._bez_klice` (vnořená funkce)

**ID:** `SYMBOL-17e14014cd2d2566` · **Umístění:** `924–925` · **Role:** pomocná definice · **Vlastník:** [případ 9.38 `test_v4_7_chyba_sifrovani_katalogu_je_503`](#symbol-7b95726488d8fa43)

Vnořená funkce případu; vstup bajty, vždy vyhodí `RuntimeError` s textem o chybějícím šifrovacím klíči. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 38) na ř. 927.

## Modul 10: `test_public_data.py`

**Zdroj:** `backend/tests/test_public_data.py`

Serverový modul bez docstringu hlídá výzkumné zpracování veřejných datových sad pro Model A: adaptéry [`load_hupa_ucm`](../backend/model-a-data.md#symbol-3dce1b6c9a01ad0d) (HUPA-UCM) a [`load_azt1d`](../backend/model-a-data.md#symbol-141eb9d7301aa1c4) (AZT1D), populační rozdělení [`build_population_split_manifest`](../backend/model-a-vyzkum.md#symbol-2e34499af2a773d5) se zkrácením `_compact_split_manifest` ze skriptu `scripts/public_data_m1m2.py`, rekonstrukci kauzálního IOB [`reconstruct_subject_iob`](../backend/model-a-data.md#symbol-bce3afd5512c64b2) a hodnocení populačních modelů [`evaluate_population_models`](../backend/model-a-vyzkum.md#symbol-1e4d46de76de7345) se souhrnem [`summarize_public_models`](../backend/model-a-vyzkum.md#symbol-2b5af32718ce7980). Syntetickou řadu CGM [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24) vytváří [`_raw_series`](#symbol-7ac6003b90024eb4); soubory adaptérů vznikají v `tmp_path`. Výsledky jsou výzkumné a podle přijaté karty neovládají dávkování. Výpočet IOB ani dávky tato stránka nemění ani nehodnotí. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní, bez databáze.

### Dohledatelné test cases

<a id="symbol-072f22c1c94e599b"></a>
#### 1. Adaptér HUPA používá surová data Libre a inzulin z pumpy

**ID:** `SYMBOL-072f22c1c94e599b` · **Funkce:** `46–84` · **Původní název:** `test_hupa_adapter_uses_raw_libre_and_pump_insulin`

**Příprava:** V `tmp_path` surová složka subjektu HUPA0001P se souborem Libre (tři řádky: historická 180 a 171 mg/dL a jedna načtená 162 mg/dL), složka pumpy se značkovým souborem, předzpracovaný soubor se třemi řádky (bazál 0,1, jeden bolus 2,0) a archiv zdroje; [`load_hupa_ucm`](../backend/model-a-data.md#symbol-3dce1b6c9a01ad0d).

**Požadovaný assert contract:** Hodnoty CGM prvního subjektu zaokrouhlené na 3 místa jsou přesně 10,0, 9,5 a 9,0; všechny mají zdroj začínající `libre`; inzulin má 4 události, pokrytí inzulinem není prázdné a metadata mají `preprocessed_cgm_excluded` `True`.

**Meze:** Převod mg/dL na mmol/l a skladba čtyř událostí inzulinu se zde nehodnotí; test kontroluje jen výsledné hodnoty. Vazba: bez CALC karty (případ kontroluje načtení veřejné datové sady adaptérem, ne výpočet).

<a id="symbol-1eabdf21c91d3d25"></a>
#### 2. Adaptér AZT1D přijme jinou hlavičku CGM a kauzální bazál

**ID:** `SYMBOL-1eabdf21c91d3d25` · **Funkce:** `87–108` · **Původní název:** `test_azt1d_adapter_accepts_alternate_cgm_header_and_causal_basal`

**Příprava:** V `tmp_path` soubor subjektu 14 se sloupcem `Readings (CGM / BGM)`, dvěma řádky po 5 min s bazálem 1,2 a jedním bolusem 1,5; archiv zdroje; [`load_azt1d`](../backend/model-a-data.md#symbol-141eb9d7301aa1c4).

**Požadovaný assert contract:** Subjekt má 2 hodnoty CGM; první událost inzulinu typu `basal_interval` má 0,1 U (`pytest.approx`) a mezi událostmi je aspoň jeden `bolus`.

**Meze:** Jak vzniká 0,1 U z bazálu 1,2 U/h, se zde nehodnotí. Vazba: bez CALC karty (případ kontroluje načtení veřejné datové sady adaptérem, ne výpočet).

<a id="symbol-542f3fa83eb82597"></a>
#### 3. Populační rozdělení je disjunktní podle subjektu, sezení i surových měření

**ID:** `SYMBOL-542f3fa83eb82597` · **Funkce:** `111–151` · **Původní název:** `test_population_split_is_subject_session_and_raw_ref_disjoint`

**Příprava:** Osm syntetických subjektů [`PublicSubject`](../backend/model-a-data.md#symbol-4f60c74f82a58bf5) s řadou z [`_raw_series`](#symbol-7ac6003b90024eb4) posunutou o den; datová sada [`PublicDataset`](../backend/model-a-data.md#symbol-8dc7278352b86c8c) (licence CC0-1.0, testovací URL, SHA z nul); vzorky [`build_public_samples`](../backend/model-a-vyzkum.md#symbol-9d33a8a0fb3cba31) a manifest [`build_population_split_manifest`](../backend/model-a-vyzkum.md#symbol-2e34499af2a773d5) s otiskem [`combined_dataset_fingerprint`](../backend/model-a-vyzkum.md#symbol-6fb6cd29b0b3177b); zkrácení `_compact_split_manifest`.

**Požadovaný assert contract:** Invarianty `all_folds_subject_disjoint`, `all_folds_session_disjoint` a `all_folds_raw_cgm_disjoint` jsou `True` a holdout není otevřený. Zkrácený manifest nemá v holdoutu `sample_ids`, ale má stejný `sample_ids_sha256`; první fold nemá `train_sample_ids` a má kladný `train_sample_count`. V žádném foldu se trénovací a validační subjekty nepřekrývají.

**Meze:** Jedna syntetická sada osmi subjektů. Vazba: [CALC-MODEL-A-BACKTEST](../../medicina/model-a-vyzkum.md).

<a id="symbol-a88d5636f6492876"></a>
#### 4. IOB vyžaduje plné pokrytí a vynechá budoucí událost

**ID:** `SYMBOL-a88d5636f6492876` · **Funkce:** `154–193` · **Původní název:** `test_iob_requires_full_coverage_and_excludes_future_event`

**Příprava:** Řada 100 bodů z [`_raw_series`](#symbol-7ac6003b90024eb4), vzorky [`build_samples`](../backend/model-a-vyzkum.md#symbol-44bec7795c22c01a); subjekt se dvěma bolusy [`InsulinEvent`](../backend/model-a-data.md#symbol-60154583fc6df4d7) (2,0 U ve 300. min a 100,0 U v 390. min) a pokrytím [`CoverageInterval`](../backend/model-a-data.md#symbol-54e732197fb09685) 0–500 min; [`reconstruct_subject_iob`](../backend/model-a-data.md#symbol-bce3afd5512c64b2).

**Požadovaný assert contract:** Žádný vzorek s rozhodnutím před 300. min nemá hodnotu IOB; vzorek s rozhodnutím ve 360. min má IOB větší než 0 a menší než 2,0 (budoucích 100 U se nezapočítá); `covered_sample_count` v diagnostice se rovná počtu hodnot.

**Meze:** Přesná hodnota IOB se nekontroluje; model IOB se zde nehodnotí. Vazba: [CALC-MODEL-A-BACKTEST](../../medicina/model-a-vyzkum.md).

<a id="symbol-d52d9b202e7e9a96"></a>
#### 5. Populační modely nikdy nehodnotí zapečetěné subjekty

**ID:** `SYMBOL-d52d9b202e7e9a96` · **Funkce:** `196–243` · **Původní název:** `test_population_models_never_score_sealed_subjects`

**Příprava:** Osm subjektů po 120 bodech z [`_raw_series`](#symbol-7ac6003b90024eb4), sada a manifest jako v případu 3 (SHA z jedniček); [`evaluate_population_models`](../backend/model-a-vyzkum.md#symbol-1e4d46de76de7345) s prázdným IOB a [`summarize_public_models`](../backend/model-a-vyzkum.md#symbol-2b5af32718ce7980) s 25 replikacemi bootstrapu.

**Požadovaný assert contract:** Predikce `lightgbm_cgm` nejsou prázdné; žádná predikce žádného modelu nemá vzorek z holdoutu; souhrn má `primary_gate.holdout_opened` `False` a diagnostika neprázdné `lightgbm_folds`.

**Meze:** Případ trénuje populační modely nad syntetickými daty; kvalita predikce se nekontroluje. Vazba: [CALC-MODEL-A-BACKTEST](../../medicina/model-a-vyzkum.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-public-data"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_public_data.py` · **Umístění:** `1–243` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Modul nemá docstring. Importuje typy času, `Path`, `pytest`, [`reconstruct_subject_iob`](../backend/model-a-data.md#symbol-bce3afd5512c64b2), [`build_samples`](../backend/model-a-vyzkum.md#symbol-44bec7795c22c01a), [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24), funkce `public_backtest` a `public_data` a `_compact_split_manifest`; konstanta `UTC` nemá vlastní identitu.

<a id="symbol-7ac6003b90024eb4"></a>
#### `_raw_series`

**ID:** `SYMBOL-7ac6003b90024eb4` · **Umístění:** `32–43` · **Role:** pomocná definice

Vstupy subjekt, začátek a počet (výchozí 80). Vrátí n-tici [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24) po 5 min s hodnotou 6,0 + 0,01 × index, `available_at` rovným času měření, zdrojem `dexcom_public_test` a sériovým číslem subjektu. Podle výskytu jména ve zdroji ho používají 3 z 5 případů modulu (č. 3, 4, 5).

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce, vnořené třídy a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce. Lambda uvnitř metody vnořené třídy případu (`_Session.execute` v případech 9.9 a 9.10) má za vlastníka tuto metodu, tedy nejbližší helper, ne případ; vede se proto jako callback helperu (stejně jako přijatá lambda ve vnořeném helperu `_profil` dávky W1-01).

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-682be4b4c847ab44"></a>`SYMBOL-682be4b4c847ab44` · 38 | `bez_off.lambda#1`, náhrada `fls._can_search_off` přes `monkeypatch.setattr` | [helper modulu 1 `bez_off`](#symbol-0de33f759ec0e439) | Bez vstupu vrátí `False`; hledání v OFF je vypnuté. |
| <a id="symbol-28ecad35ec899938"></a>`SYMBOL-28ecad35ec899938` · 39 | `bez_off.lambda#2`, náhrada `fls._can_search_off_svet` přes `monkeypatch.setattr` | [helper modulu 1 `bez_off`](#symbol-0de33f759ec0e439) | Bez vstupu vrátí `False`; hledání ve světovém OFF je vypnuté. |
| <a id="symbol-cecb238b3f3a4e52"></a>`SYMBOL-cecb238b3f3a4e52` · 197 | `test_api_search_tvar_odpovedi_beze_zmeny.lambda#1`, náhrada `fls._can_search_off` přes `monkeypatch.setattr` | [případ 1.10 `test_api_search_tvar_odpovedi_beze_zmeny`](#symbol-3a562521b8b0878e) | Bez vstupu vrátí `True`; přepíše vypnutí z fixture `bez_off`, aby se testoval tvar odpovědi při fungujícím OFF. |
| <a id="symbol-3cd5544d9d2e1bbe"></a>`SYMBOL-3cd5544d9d2e1bbe` · 145 | `_cisty_stav.lambda#1`, náhrada `fls._nenalezeno_cesta` přes `monkeypatch.setattr` (`raising=False`) | [helper modulu 2 `_cisty_stav`](#symbol-23bf219cdfa03a52) | Bez vstupu vrátí cestu `food_not_found.json` v `tmp_path` testu. |
| <a id="symbol-6c11f32ddf4c6614"></a>`SYMBOL-6c11f32ddf4c6614` · 146 | `_cisty_stav.lambda#2`, výchozí hodnota `getattr` pro chybějící `fls._nenalezeno_reset` | [helper modulu 2 `_cisty_stav`](#symbol-23bf219cdfa03a52) | Bez vstupu vrátí `None`; použije se jen tehdy, když služba reset nemá. |
| <a id="symbol-0f61e51872dc52cc"></a>`SYMBOL-0f61e51872dc52cc` · 178 | `test_minus_0_04_pred_zaokrouhlenim_je_0u.lambda#1`, náhrada `bcs._apply_shared_guardrails` přes `monkeypatch.setattr` | [případ 5.7 `test_minus_0_04_pred_zaokrouhlenim_je_0u`](#symbol-3d797bbd4c803328) | Vstupy dávka a libovolné klíčové argumenty; vždy vrátí −0,04 (výstup společných stropů dosazený přímo). |
| <a id="symbol-b75160ef3040a855"></a>`SYMBOL-b75160ef3040a855` · 58 | `_bez_prepoctu_na_pozadi.lambda#1`, náhrada `recalc_invalidation.schedule_iob_recalc_after_dose_save` přes `monkeypatch.setattr` (`raising=False`) | [helper modulu 6 `_bez_prepoctu_na_pozadi`](#symbol-447ebb462e9a1e01) | Libovolné argumenty ignoruje a vrátí `None`; plánování přepočtu IOB po uložení dávky se nespustí. |
| <a id="symbol-4b3ad7bc9e791333"></a>`SYMBOL-4b3ad7bc9e791333` · 454 | `test_mnoho_jidel_jde_na_pozadi.lambda#1`, náhrada `mpr._na_pozadi` přes `monkeypatch.setattr` | [případ 6.13 `test_mnoho_jidel_jde_na_pozadi`](#symbol-0f1e1ca07f58abe4) | Vstupy ID uživatele, ID jídel a důvod; připojí seznam ID do `naplanovano` místo plánování na pozadí. |
| <a id="symbol-ba5fadfe7b3ba929"></a>`SYMBOL-ba5fadfe7b3ba929` · 640 | `test_new17_ostre_prestavi_resetuje_a_druhy_beh_je_idempotentni.lambda#1`, parametr `vypis` volání `skript.prestavba` (první běh) | [případ 6.20 `test_new17_ostre_prestavi_resetuje_a_druhy_beh_je_idempotentni`](#symbol-ea64738279d7ad6f) | Libovolné argumenty ignoruje a vrátí `None` (tichý výpis). |
| <a id="symbol-f44c30afc5efe2e2"></a>`SYMBOL-f44c30afc5efe2e2` · 649 | `test_new17_ostre_prestavi_resetuje_a_druhy_beh_je_idempotentni.lambda#2`, parametr `vypis` volání `skript.prestavba` (druhý běh) | [případ 6.20 `test_new17_ostre_prestavi_resetuje_a_druhy_beh_je_idempotentni`](#symbol-ea64738279d7ad6f) | Libovolné argumenty ignoruje a vrátí `None` (tichý výpis). |
| <a id="symbol-6ed30424a79d0e78"></a>`SYMBOL-6ed30424a79d0e78` · 664 | `test_new17_zaloha_zkopiruje_meal_protocols.lambda#1`, parametr `vypis` volání `skript.prestavba` | [případ 6.21 `test_new17_zaloha_zkopiruje_meal_protocols`](#symbol-b4733ffb2c91dbbb) | Libovolné argumenty ignoruje a vrátí `None` (tichý výpis). |
| <a id="symbol-1511a193b71ac14c"></a>`SYMBOL-1511a193b71ac14c` · 731 | `test_new17_vyhodnoti_vse_ne_jen_20.lambda#1`, parametr `vypis` volání `skript.prestavba` | [případ 6.24 `test_new17_vyhodnoti_vse_ne_jen_20`](#symbol-6cf22d5b12ff7726) | Libovolné argumenty ignoruje a vrátí `None` (tichý výpis). |
| <a id="symbol-a2756a403da3842b"></a>`SYMBOL-a2756a403da3842b` · 346 | `monitor_db.lambda#1`, náhrada `database.AsyncSessionLocal` přes `monkeypatch.setattr` | [helper modulu 8 `monitor_db`](#symbol-8c570993109d6a46) | Bez vstupu vrátí nový [`_Ctx`](#symbol-ebeaaa0745f4f1fd) nad testovací session; monitor výsledků návrhů tak čte data testu. |
| <a id="symbol-f515ae3d6275fd34"></a>`SYMBOL-f515ae3d6275fd34` · 91 | `_DbUcet.execute.lambda#1`, atribut `scalar_one_or_none` vráceného `SimpleNamespace` | [helper modulu 9 `_DbUcet.execute`](#symbol-fb98caa5a001c2b2) | Bez vstupu vrátí `None` (profil nenalezen). |
| <a id="symbol-dcc9a083bec0c64e"></a>`SYMBOL-dcc9a083bec0c64e` · 120 | `_jadro_harness.lambda#1`, náhrada `er._core_cache_dump` přes `monkeypatch.setattr` | [helper modulu 9 `_jadro_harness`](#symbol-3b669a4aff4c9fa6) | Vstup data; vrátí prázdný JSON `{}`. |
| <a id="symbol-5dfc5be8c43b5bcd"></a>`SYMBOL-5dfc5be8c43b5bcd` · 199 | `test_secops14_bezny_render_beze_zmeny.lambda#1`, funkce předaná `report_jobs.run_cpu` | [případ 9.5 `test_secops14_bezny_render_beze_zmeny`](#symbol-e5dab9f5eebf14a9) | Vstupy dvě čísla; vrátí jejich součet. |
| <a id="symbol-3709db20d3693484"></a>`SYMBOL-3709db20d3693484` · 314 | `test_log02_odvolani_behem_dotazu_neulozi_granted._Session.execute.lambda#1`, atribut `all` vráceného `SimpleNamespace` | [helper modulu 9 `test_log02_odvolani_behem_dotazu_neulozi_granted._Session.execute`](#symbol-a7309d5bd5f0bb73) | Bez vstupu vrátí seznam s jedním řádkem: uživatel případu, `granted`, 1. |
| <a id="symbol-f390c1c727b43cdc"></a>`SYMBOL-f390c1c727b43cdc` · 316 | `test_log02_odvolani_behem_dotazu_neulozi_granted.lambda#1`, náhrada `database.AsyncSessionLocal` přes `monkeypatch.setattr` | [případ 9.9 `test_log02_odvolani_behem_dotazu_neulozi_granted`](#symbol-541d950db18366a5) | Bez vstupu vrátí novou instanci vnořené třídy `_Session` případu. |
| <a id="symbol-acba8ef8ced000e8"></a>`SYMBOL-acba8ef8ced000e8` · 341 | `test_log02_bez_odvolani_beze_zmeny._Session.execute.lambda#1`, atribut `all` vráceného `SimpleNamespace` | [helper modulu 9 `test_log02_bez_odvolani_beze_zmeny._Session.execute`](#symbol-d15b8b7d7cf04137) | Bez vstupu vrátí seznam s jedním řádkem: uživatel případu, `granted`, 1. |
| <a id="symbol-9ba6bd0b38c2eaaf"></a>`SYMBOL-9ba6bd0b38c2eaaf` · 343 | `test_log02_bez_odvolani_beze_zmeny.lambda#1`, náhrada `database.AsyncSessionLocal` přes `monkeypatch.setattr` | [případ 9.10 `test_log02_bez_odvolani_beze_zmeny`](#symbol-4dc8fc50512d593c) | Bez vstupu vrátí novou instanci vnořené třídy `_Session` případu. |
| <a id="symbol-28dacd522ce531cd"></a>`SYMBOL-28dacd522ce531cd` · 764 | `test_v3_2_overcorrection_z_odhadu_isf.lambda#1`, parametr `isf_pro_udalost` volání `er._add_hypo_root_cause` (první událost) | [případ 9.31 `test_v3_2_overcorrection_z_odhadu_isf`](#symbol-5cebbcf1b94623b5) | Vstup událost; vrátí ISF 2,5. |
| <a id="symbol-1ec857d595f66b34"></a>`SYMBOL-1ec857d595f66b34` · 770 | `test_v3_2_overcorrection_z_odhadu_isf.lambda#2`, parametr `isf_pro_udalost` (druhá událost) | [případ 9.31 `test_v3_2_overcorrection_z_odhadu_isf`](#symbol-5cebbcf1b94623b5) | Vstup událost; vrátí `None` (bez odhadu). |
| <a id="symbol-bf69a41f6839378f"></a>`SYMBOL-bf69a41f6839378f` · 808 | `test_v3_8_dva_senzory_se_nemichaji.lambda#1`, argument `hodnota_fn` helperu `_cgm_rada` (Dexcom) | [případ 9.32 `test_v3_8_dva_senzory_se_nemichaji`](#symbol-d7441b394115af6a) | Vstup minuta; vrátí stále 6,0. |
| <a id="symbol-6346d0406e1a0c6d"></a>`SYMBOL-6346d0406e1a0c6d` · 810 | `test_v3_8_dva_senzory_se_nemichaji.lambda#2`, argument `hodnota_fn` helperu `_cgm_rada` (Libre) | [případ 9.32 `test_v3_8_dva_senzory_se_nemichaji`](#symbol-d7441b394115af6a) | Vstup minuta; vrátí stále 8,6. |
| <a id="symbol-7efcd9de547519d7"></a>`SYMBOL-7efcd9de547519d7` · 833 | `test_v3_8_simulace_skutecny_vzestup_na_prioritnim_se_neztisi.lambda#1`, argument `hodnota_fn` helperu `_cgm_rada` (Dexcom) | [případ 9.33 `test_v3_8_simulace_skutecny_vzestup_na_prioritnim_se_neztisi`](#symbol-4d8a68b3f91f28ae) | Vstup minuta; do 60. min vrátí 6,0, potom 6,0 + 0,1 za každou minutu nad 60, nejvýš 9,5. |
| <a id="symbol-28181c4f0a5fbc38"></a>`SYMBOL-28181c4f0a5fbc38` · 836 | `test_v3_8_simulace_skutecny_vzestup_na_prioritnim_se_neztisi.lambda#2`, argument `hodnota_fn` helperu `_cgm_rada` (Libre) | [případ 9.33 `test_v3_8_simulace_skutecny_vzestup_na_prioritnim_se_neztisi`](#symbol-4d8a68b3f91f28ae) | Vstup minuta; vrátí stále 8,6. |
| <a id="symbol-a25f73da31075a3a"></a>`SYMBOL-a25f73da31075a3a` · 853 | `test_v3_8_zamrzle_body_se_nepocitaji.lambda#1`, argument `hodnota_fn` helperu `_cgm_rada` | [případ 9.34 `test_v3_8_zamrzle_body_se_nepocitaji`](#symbol-0eebbc909ea30ad6) | Vstup minuta; mezi 90. a 150. min vrátí 9,0, jinak 6,0. |
| <a id="symbol-26915d6ae7fb8545"></a>`SYMBOL-26915d6ae7fb8545` · 854 | `test_v3_8_zamrzle_body_se_nepocitaji.lambda#2`, argument `flag` helperu `_cgm_rada` | [případ 9.34 `test_v3_8_zamrzle_body_se_nepocitaji`](#symbol-0eebbc909ea30ad6) | Vstup minuta; mezi 90. a 150. min vrátí `frozen`, jinak `None`. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název nebo docstring. Docstringy jako „dnes spadne“ nebo „každý test na kódu před opravou spadl“ jsou historická tvrzení autora testu, zde se nespouštělo. Rozpory komentáře a kódu jsou uvedené u dotčeného případu nebo helperu s odkazem na FIND. Několik případů modulů 4, 6 a 9 ověřuje jen text šablony, `main.py`, konfigurace logů nebo nginx, ne jejich běh; meze to uvádějí. Tvrzení o produkčním chování se zde nově nečetla a vedou na přijaté reference.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 313 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, síť ani podproces. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01 a pomůcky z `tests/test_bolus_golden.py` přes její přijatou stránku. Produkční služby, routery, skripty, šablona dohledu, `nginx/nginx.conf`, `backend/main.py`, `backend/utils/logging.py` ani datový soubor katalogu BLS se zde nově nečetly. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
