# Reference společné přípravy testovacích bran

[Reference](../README.md) · [Příprava](../../technika/priprava-bran.md) · [Plná brána](../../provoz/plna-brana.md)

Vlastník: vývoj / provoz. Platnost dle [matice vydání](../../zmeny/vydani.md). Společná knihovna má devět vlastních funkcí, guard a inicializaci. Nový koordinátor doplnění běhových závislostí a jeho devět Python helperů mají [samostatnou referenci](brana-behovych-zavislosti.md). Dřívějších 41 izolovaných kontrol se vztahuje k tehdejším původním tělům s náhradní infrastrukturou; novou instalaci tento běh neprováděl.

## Modul `docker/_brana-spolecne.sh`

<a id="symbol-971932dceecc47ee"></a>
### `main.guard`

**ID:** `SYMBOL-971932dceecc47ee` · **Umístění:** `docker/_brana-spolecne.sh:26`

```bash
if BASH_SOURCE[0] == $0; exit2
```

Odmítne samostatné spuštění knihovny, která vyžaduje shellový kontext volající brány.

**Vstupy, výsledek, účinky a meze:** Porovná BASH_SOURCE[0] s $0; při přímém spuštění vypíše způsob source a exit2. Při source pokračuje. Sama nenastavuje set-e, závisí na chybovém režimu volajícího. Kontrola neprovádí Docker ani databázovou operaci.

**Souvislosti:** [Příprava a hranice prostředí](../../technika/priprava-bran.md), [plná/noční brána](../../provoz/plna-brana.md).

<a id="symbol-752dbf9ae0e0c361"></a>
### `main.nastaveni`

**ID:** `SYMBOL-752dbf9ae0e0c361` · **Umístění:** `docker/_brana-spolecne.sh:32`

```bash
APP DBC TESTDB SRC SRCB REPO _BRANA_KROK
```

Nastaví společné názvy a umístění pro K2 a plnou testovací bránu.

**Vstupy, výsledek, účinky a meze:** APP=glucobite, DBC=glucobite_db, TESTDB=glucobite_test, SRC=/tmp/k2src a backend uvnitř něj. REPO se odvodí od umístění této knihovny. Čítač kroků začíná 0, jmenovatel přebírá _BRANA_KROKU nebo 5. Jde o proměnné aktuálního shellu, bez vytvoření DB/souborů; pevné názvy nejsou konfiguračními parametry obecné jiné instalace.

**Souvislosti:** [Příprava a hranice prostředí](../../technika/priprava-bran.md), [plná/noční brána](../../provoz/plna-brana.md).

<a id="symbol-48c296b296fecaf1"></a>
### `krok`

**ID:** `SYMBOL-48c296b296fecaf1` · **Umístění:** `docker/_brana-spolecne.sh:44`

```bash
krok() {
```

Vypíše další očíslovaný krok společné přípravy.

**Vstupy, výsledek, účinky a meze:** Zvýší globální _BRANA_KROK a vytiskne jeho poměr k _BRANA_KROKU s prvním argumentem. Bez kontroly překročení jmenovatele nebo zápisu trvalé evidence. Volají helpery i brány, pořadí je dáno skutečnými voláními.

**Souvislosti:** [Příprava a hranice prostředí](../../technika/priprava-bran.md), [plná/noční brána](../../provoz/plna-brana.md).

<a id="symbol-d759b76171b6c720"></a>
### `brana_zaloz_testdb`

**ID:** `SYMBOL-d759b76171b6c720` · **Umístění:** `docker/_brana-spolecne.sh:50`

<a id="symbol-801e98b9521da4c3"></a>
**Inventární identita:** `SYMBOL-801e98b9521da4c3` označuje tutéž funkci `brana_zaloz_testdb` (ř. 50–56). Zmrazený lexikální inventář ji vedl jako `krok.brana_zaloz_testdb` s rozsahem 50–95; předpona je jméno dřívější funkce téhož skriptu (lexikální artefakt inventáře), nikoli obalující funkce. Na HEAD je funkce definovaná na nejvyšší úrovni skriptu a její význam popisuje tato karta.

```bash
brana_zaloz_testdb() {
```

Pokusí se zajistit existenci společné testovací databáze.

**Vstupy, výsledek, účinky a meze:** Vypíše krok a docker exec v DBC provede SELECT1 z pg_database pro TESTDB. Výstup pipe přes grep-q1 rozhoduje: bez shody nebo při chybě pipeline se zkusí CREATE DATABASE. Úspěšné CREATE může tedy zakrýt původní chybu čtení; nejde o tříhodnotovou sondu existence. Existující DB nečistí ani neověřuje její schéma. Návrat je kód příslušné větve, bez přemapování všech chyb na 2. Volají K2/plná brána.

**Souvislosti:** [Příprava a hranice prostředí](../../technika/priprava-bran.md), [plná/noční brána](../../provoz/plna-brana.md).

<a id="symbol-669e5e5006782632"></a>
### `brana_doinstaluj_balicky`

**ID:** `SYMBOL-669e5e5006782632` · **Umístění:** `docker/_brana-spolecne.sh:59`

<a id="symbol-535840d7111316b9"></a>
**Inventární identita:** `SYMBOL-535840d7111316b9` označuje tutéž funkci `brana_doinstaluj_balicky` (ř. 59–100). Zmrazený lexikální inventář ji vedl jako `krok.brana_zaloz_testdb.brana_doinstaluj_balicky` s rozsahem 59–95; předpony jsou jména dvou dřívějších funkcí téhož skriptu (lexikální artefakt inventáře), nikoli obalujících funkcí. Na HEAD je funkce definovaná na nejvyšší úrovni skriptu a její význam popisuje tato karta. Kontrolní import na HEAD (ř. 97–99) ověřuje osm balíků včetně `jsonschema` (FIND-D3-2230).

```bash
brana_doinstaluj_balicky() {
```

Doplní vývojové závislosti do kontejneru a ověří import vybraných balíků.

**Vstupy, výsledek, účinky a meze:** Kopíruje requirements-dev.txt z hostitelského pracovního stromu do /tmp v APP a jako root spustí pip install --break-system-packages --no-cache-dir -q -r. Poté importuje pytest,pytest_timeout,aiosqlite,psycopg2,sklearn,pandas,pyarrow a `jsonschema` (testy darování dat ho berou přes `pytest.importorskip`, bez něj by se tiše přeskočily); chyba této kontroly exit2. Dřívější cp/pip chyby se řídí volajícím set-e. Nejde o samostatný immutable test image; balíky jsou instalované v témže aplikačním kontejneru. Bez zamykání či rollbacku závislostí v tomto helperu.

**Souvislosti:** [Příprava a hranice prostředí](../../technika/priprava-bran.md), [plná/noční brána](../../provoz/plna-brana.md).

<a id="symbol-7d4657088810f11b"></a>
### `brana_zkopiruj_repo`

**ID:** `SYMBOL-7d4657088810f11b` · **Umístění:** `docker/_brana-spolecne.sh:103`

```bash
brana_zkopiruj_repo() {
```

Vytvoří uvnitř kontejneru úplnou dočasnou kopii verzovaného HEAD pro testy.

**Vstupy, výsledek, účinky a meze:** Dockerem odstraní a vytvoří SRC, git archive HEAD z REPO pošle přes stdin docker cp. Výběr je celý commit, ne aktuální neuložené soubory. Následuje test existence backend/main.py (jinak exit2), chmod-R a+rX a odstranění __pycache__ v kopii. Vnitřní find má ||true, takže jeho chyby se ignorují; selhání samotného docker exec je jiná větev. Nevytváří kopii .git ani nezverzovaných dat. Nikdy sám nekontroluje, zda ve verzovaném commitu historicky není citlivý soubor.

**Souvislosti:** [Příprava a hranice prostředí](../../technika/priprava-bran.md), [plná/noční brána](../../provoz/plna-brana.md).

<a id="symbol-ae91fe4fe878bd0d"></a>
### `_assert_fresh`

**ID:** `SYMBOL-ae91fe4fe878bd0d` · **Umístění:** `docker/_brana-spolecne.sh:223`

```bash
_assert_fresh() {
```

Porovná SHA-256 jednoho hostitelského backendového souboru s jeho kopií v kontejneru.

**Vstupy, výsledek, účinky a meze:** První argument rel je cesta vůči backendu. Host hash počítá python3, při chybě zkusí python; kontejner hash přes docker python. Používá načtení celého souboru v hashlib. Neshoda vypíše oba hashe a exit2; chyby chybějícího souboru či procesu závisí na chybovém režimu volajícího. Nevrací souborový manifest, jen kontroluje konkrétní dvojici. Volá brana_over_cerstvost devětkrát.

**Souvislosti:** [Příprava a hranice prostředí](../../technika/priprava-bran.md), [plná/noční brána](../../provoz/plna-brana.md).

<a id="symbol-5a2f166e450b701e"></a>
### `brana_over_cerstvost`

**ID:** `SYMBOL-5a2f166e450b701e` · **Umístění:** `docker/_brana-spolecne.sh:236`

```bash
brana_over_cerstvost() {
```

Zkontroluje vybraný vzorek kopie a potřebnou strukturu celého repozitáře.

**Vstupy, výsledek, účinky a meze:** Devět explicitních _assert_fresh porovnání zahrnuje izolační test, conftest,pytest.ini,auditní skript,čtyři routery a auth_service. Dále grep markeru test_every_router_is_classified a existence Garmin manifestu, docs/changelog, nginx.conf a mobile/lib. Každá explicitní obsahová chyba exit2. Nehashuje každý soubor repa ani instalované závislosti. Je to vzorek čerstvosti a struktury, nikoli úplná shoda pracovního stromu s HEAD.

**Souvislosti:** [Příprava a hranice prostředí](../../technika/priprava-bran.md), [plná/noční brána](../../provoz/plna-brana.md).

<a id="symbol-f07f0f99bf0051d6"></a>
### `brana_over_postovni_pojistku`

**ID:** `SYMBOL-f07f0f99bf0051d6` · **Umístění:** `docker/_brana-spolecne.sh:278`

```bash
brana_over_postovni_pojistku() {
```

Odmítne testy, pokud v kopii chybí očekávané textové znaky ochrany pošty a uploadů.

**Vstupy, výsledek, účinky a meze:** V conftest vyhledá setter os.environ[_promenna]="" a čtyři jména SMTP_USER,SMTP_PASSWORD,SMTP_HOST,CRASH_REPORT_EMAIL_TO. V crash_report vyhledá def bezi_testy. Pak vyžaduje přesný text přesměrování UPLOAD_DIR na TEST_UPLOAD_DIR. Chybějící grep shoda exit2. Sedm textových kontrol nevolá ochrany a neprokazuje, že se každý setter vykoná před každým testem; mohou je uspokojit i nesouvisející texty. Vypíše dva kroky a pozitivní zprávy.

**Souvislosti:** [Příprava a hranice prostředí](../../technika/priprava-bran.md), [plná/noční brána](../../provoz/plna-brana.md).

<a id="symbol-08701382cf2e6513"></a>
### `brana_env`

**ID:** `SYMBOL-08701382cf2e6513` · **Umístění:** `docker/_brana-spolecne.sh:334`

```bash
brana_env() {
```

Sestaví text prefixu prostředí pro budoucí příkaz pytest v kontejneru.

**Vstupy, výsledek, účinky a meze:** Bez parametrů, implicitně SRCB a TESTDB. Tiskne HOME=/tmp,zakázaný bytecode,PYTHONPATH nejprve kopie backendu a potom její .brana-zavislosti,prázdné SMTP_USER/PASSWORD/HOST/FROM a CRASH_REPORT_EMAIL_TO,dočasný UPLOAD_DIR a TEST_DATABASE_URL. Expanze ${DATABASE_URL%/*} je escapovaná, takže proběhne až ve vnitřním shellu kontejneru; nahradí poslední část URL jménem TESTDB. Samotná funkce skutečné credentials nečte, shellový text pouze vypíše. Nejde o validátor URL nebo obecný seznam všech tajemství. Používá _pytest a K2 spouštění.

**Souvislosti:** [Příprava a hranice prostředí](../../technika/priprava-bran.md), [plná/noční brána](../../provoz/plna-brana.md).

<a id="symbol-58ff9f655d016697"></a>
## entry

`SYMBOL-58ff9f655d016697` · `docker/run-k2-gate.sh:1`

```bash
set -euo pipefail; source common; prepare; docker exec selected pytest
```

**Účel:** Spustí po společné přípravě pevný výběr deseti testovacích souborů brány K2: izolace účtů, registrace, souhlasy a další vybrané okruhy. Od 29. 10. 2026 je mezi nimi místo `test_entitlements.py` pojistka bezpečnostních funkcí D11 ([`test_d11_safety_gates_2026_10_28.py`](../testy/backend-pojistka-bezpecnostnich-funkci-otisky-tajemstvi-a-stin-modelu-a.md)).

**Vstupy:** Kořen a pevná konfigurace sdílené knihovny; tento vstup nemá vlastní přepínače. Proměnná `${GB_HOME}` je jen v komentáři s příkladem spuštění; skript ji nečte.

**Výstup:** Kód přípravy nebo testovacího příkazu; 0 sám neoznačuje celý backend za ověřený.

**Postup:** set-euo, source common, šest přípravných volání včetně doplnění běhových závislostí; docker exec s brana_env spustí python -m pytest bez cacheprovider nad přesným seznamem deseti testovacích souborů: `test_multiuser_isolation.py`, `test_registration.py`, `test_d11_safety_gates_2026_10_28.py`, `test_consent_acceptance.py`, `test_deid_dataset.py`, `test_study_mode.py`, `test_study_summary.py`, `test_patient_ops_2026_08.py`, `test_sync_change_feed_v2_2026_08.py` a `test_account_delete_stepup_2026_07.py`. Soubor D11 nahradil commitem `03dfd3b5c` dřívější `test_entitlements.py`, který v současném zdroji už není.

**Účinky:** Může založit testovací DB, instalovat balíky, přepsat kopii a vykonat testy v běžícím kontejneru. Zde se nespouštěl.

**Chyby a meze:** Nemá vlastní zámek/úklid kopie ani kontrolu všech skipů. Komentář o přibližném počtu testů není současný vykonaný výsledek; úspěch není celá sada ani nasazení.

**Skutečné vazby:** Ruční/provozní vstup K2; plná brána má jiný vstup se sběrem a všemi tests.

**Čas a souběh:** Sériové kroky pod set-e; sdílí pevná jména kontejneru, kopie a testovací DB se společnou knihovnou.
