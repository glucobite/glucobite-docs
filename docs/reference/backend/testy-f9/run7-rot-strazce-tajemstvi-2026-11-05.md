# Strážce slabých tajemství pro heslo databáze a klíč dohledu (RUN7-ROT): testy

Konfigurace serveru odmítne v prostředí `production` nastartovat, když je některé tajemství slabé nebo známé z ukázkového vzoru. Běh RUN7-ROT (5. 11. 2026, RUN8 A15) rozšířil tuto kontrolu na `DB_PASSWORD`, `POSTGRES_PASSWORD` a `ADMIN_DASHBOARD_SERVICE_KEY`. Tato stránka popisuje sedm definic testového modulu, který rozšíření hlídá. S darováním dat modul nesouvisí; v této referenci je zařazen jako další datovaný serverový test.

[Rozcestník této reference](README.md) · [Karta strážce tajemství](../zivotni-cyklus.md#symbol-4d752772612b9a59)

## Původ a způsob čtení

Celý zdroj `backend/tests/test_run7_rot_strazce_db_hesla_a_klice_dohledu_2026_11_05.py` byl přečten ve stavu revize `aae0f183f`, SHA-256 (po převodu konců řádků na LF) `204d76305d4c0b86a25092f76525fbd6e803a78f95efd69cb1725e3dec8962c3`, 100 řádků. Soubor přibyl commitem `7018ef51d` (5. 11. 2026). Commit `2de86dc6b` (19. 11. 2026) změnil jen smyšlené silné hodnoty v testu `test_rot_silne_hodnoty_projdou_2026_11_05` (o dva řádky delší, další definice se posunuly). Commit `700456a50` (19. 11. 2026) přesunul test postupu výměny přístupových klíčů do soukromé části testu mimo veřejný kód; ostatní definice se nezměnily. Commit `b1fae5e01` (RUN10, 13. 11. 2026, VR-7) změnil test hlášky spolu s textem hlášky v `backend/config.py`; oba commity jsou předky revize `035b7b1a9` dřívějšího backendu 1.55.3 i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026. Commit `7b0b6e029` (17. 11. 2026) přesměroval odkaz v hlášce na veřejný návod správce a upravil test hlášky (ř. 91–92); tato podoba je v backendu 1.56.0, nasazeném 18. 11. 2026 z revize `1dae80729`. Rozsahy určilo ruční čtení řádků bez parseru aplikace. **Žádný zde popsaný test ani aplikační import nebyl vykonán.**

Ve zdroji je šest vlastních definic: fixture `setup_schema` a pět test_ funkcí. Parametrizace dává dohromady jedenáct případů (5 + 3 + 1 + 1 + 1). Modul importuje `pytest`, `ValidationError` z pydantic a `Settings` z `config`. Databázi nepotřebuje.

## Deklarace modulu

- `_SILNE` (ř. 25–33): argumenty `Settings` pro platnou produkční konfiguraci. Obsahují `_env_file=None` (soubor `.env` se nečte), `environment="production"`, vymyšlené silné hodnoty adresy databáze, klíče JWT a hesla správce a prázdné `STATUS_API_KEY` a `GARMIN_ENCRYPTION_KEY`. Hodnoty jsou smyšlené a zde se neuvádějí.
- `_VZOR_DB` a `_VZOR_KLIC` (ř. 36–37): veřejné zástupné hodnoty ze vzoru `.env.example` pro heslo databáze a klíč dohledu.

Tyto tři deklarace nemají samostatnou identitu v registru. Jsou popsané zde jako seskupené konstanty modulu a nepočítají se mezi definice.

## Chování strážce, na které testy spoléhají

`Settings._guard_weak_secrets` v `backend/config.py` kontroluje klíč JWT vždy. Volitelná tajemství, mezi nimi od RUN7-ROT i `DB_PASSWORD`, `POSTGRES_PASSWORD` a `ADMIN_DASHBOARD_SERVICE_KEY`, kontroluje jen tehdy, když nejsou prázdná. V prostředí `production` nebo `prod` vyhodí `ValueError`, kterou pydantic předá jako `ValidationError`. Zpráva vyjmenuje názvy a důvody bez hodnot, odkáže na veřejný návod správce `docs/self-host/NAVOD-SPRAVCE-NASTAVENI-SERVERU.md`, část 4 (dřívější backend 1.55.3 ještě na `docs/SECURITY-ROTATE-SECRETS.md`), a připomene, že šifrovací klíče se nikdy nemění. Mimo produkci jen zapíše varování do loggeru `glucobite.config`. Podrobně to popisuje [karta strážce](../zivotni-cyklus.md#symbol-4d752772612b9a59).

## Přehled definic

- [setup_schema](#symbol-e0ba32352ddb63cc) — Nahradí stejnojmennou fixture ze společného `backend/tests/conftest.py` prázdnou variantou, aby testy tohoto modulu nepotřebovaly databázi.
- [test_rot_slabe_tajemstvi_v_production_odmitnuto_2026_11_05](#symbol-2f68a148953c4a73) — Hlídá, že v prostředí `production` konfigurace odmítne slabé heslo databáze (`DB_PASSWORD`, `POSTGRES_PASSWORD`) i slabý klíč dohledu `ADMIN_DASHBOARD_SERVICE_KEY` a že chybová zpráva hodnotu neprozradí.
- [test_rot_prazdne_smi_2026_11_05](#symbol-16d60541cd25ec43) — Hlídá, že prázdné heslo databáze ani prázdný klíč dohledu v `production` start nezastaví.
- [test_rot_silne_hodnoty_projdou_2026_11_05](#symbol-1f6343029a44ad7a) — Hlídá, že silné hodnoty všech tří nově hlídaných tajemství v `production` projdou.
- [test_rot_mimo_production_jen_varovani_2026_11_05](#symbol-807d082f32373314) — Hlídá, že mimo `production` slabé hodnoty start nezastaví a zapíše se jen varování bez hodnot.
- [test_rot_hlaska_odkazuje_na_bfu_postup_2026_11_05](#symbol-379f1488945d23d7) — Hlídá znění hlášky při odmítnutém startu: odkazuje na veřejný návod správce `docs/self-host/NAVOD-SPRAVCE-NASTAVENI-SERVERU.md` (ne na `SECURITY-ROTATE-SECRETS`), upozorňuje, že šifrovací klíče se nikdy nemění, a nezmiňuje soukromý postup ani složku docker.
- [test_rot_bfu_postup_existuje_a_nesifrovaci_klice_nerotuje_2026_11_05](#symbol-8b6f1f7731dfaf09) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).

## Jednotlivé definice

<a id="symbol-e0ba32352ddb63cc"></a>
<a id="symbol-symbol-e0ba32352ddb63cc"></a>

### setup_schema

`SYMBOL-e0ba32352ddb63cc` · zdrojové řádky 41–43 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def setup_schema():
```

**Účel:** Nahradí stejnojmennou fixture ze společného `backend/tests/conftest.py` prázdnou variantou, aby testy tohoto modulu nepotřebovaly databázi.

**Vstupy a předpoklady:** Bez parametrů. Dekorátor `pytest.fixture(scope="session")`.

**Výstup:** Generátor, který jednou vydá None.

**Postup a rozhodování:** Jen `yield`: žádná příprava ani úklid schématu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Přepis platí jen pro testy tohoto modulu. Při běhu celé sady může společnou přípravu schématu spustit jiný modul; tato fixture to neovlivní.

**Volající a návaznosti:** Pytest místo autouse fixture `setup_schema` z conftestu.

**Životní cyklus:** Rozsah session. NOT_EXECUTED. Platí společný přijatý kontext testování; commit 7018ef51d (5. 11. 2026), ze kterého pocházejí řádky jednotky (git blame), i změna RUN10 b1fae5e01 (13. 11. 2026) jsou předky revize 1dae80729 nasazeného backendu 1.56.0 (nasazeno 18. 11. 2026).

Otisk přesných řádků 41–43 (spojených znakem LF, bez dekorátorů): `ae6037a0091796718aac111791273b9ace77c52350373b831384a11e52ac9218`.

<a id="symbol-2f68a148953c4a73"></a>
<a id="symbol-symbol-2f68a148953c4a73"></a>

### test_rot_slabe_tajemstvi_v_production_odmitnuto_2026_11_05

`SYMBOL-2f68a148953c4a73` · zdrojové řádky 53–58 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_rot_slabe_tajemstvi_v_production_odmitnuto_2026_11_05(pole, nazev, hodnota):
```

**Účel:** Hlídá, že v prostředí `production` konfigurace odmítne slabé heslo databáze (`DB_PASSWORD`, `POSTGRES_PASSWORD`) i slabý klíč dohledu `ADMIN_DASHBOARD_SERVICE_KEY` a že chybová zpráva hodnotu neprozradí.

**Vstupy a předpoklady:** `pole`, `nazev` a `hodnota` z pěti případů parametrizace: zástupná hodnota ze vzoru `.env.example` pro `DB_PASSWORD` a pro `POSTGRES_PASSWORD`, slabé testovací heslo pro `DB_PASSWORD`, zástupná hodnota ze vzoru pro klíč dohledu a slabý klíč dohledu bez náhodné části. Základem je slovník `_SILNE`.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `Settings(**{**_SILNE, pole: hodnota})` musí vyhodit `ValidationError` z pydantic. Text chyby musí obsahovat název proměnné a nesmí obsahovat samotnou hodnotu.

**Vedlejší účinky:** Jen objekt `Settings` v paměti; `_env_file=None`, takže se nečte `.env`.

**Chyby a meze:** Kontroluje text výjimky, ne log. Která hodnota je slabá, rozhoduje `_weak_secret_reason` (zakázané vzory, známé výchozí otisky; minimální délka jen u JWT). Pět případů není úplný výčet slabých hodnot.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán. Ověřuje `Settings._guard_weak_secrets` v `backend/config.py`.

**Životní cyklus:** Pět případů parametrizace. NOT_EXECUTED. Platí společný přijatý kontext testování; commit 7018ef51d (5. 11. 2026), ze kterého pocházejí řádky jednotky (git blame), i změna RUN10 b1fae5e01 (13. 11. 2026) jsou předky revize 1dae80729 nasazeného backendu 1.56.0 (nasazeno 18. 11. 2026).

Otisk přesných řádků 53–58 (spojených znakem LF, bez dekorátorů): `5b7d3a115e6c3dca33c7f76668c6ebe64f60dff33a0fc3f58784de614a3db15f`.

<a id="symbol-16d60541cd25ec43"></a>
<a id="symbol-symbol-16d60541cd25ec43"></a>

### test_rot_prazdne_smi_2026_11_05

`SYMBOL-16d60541cd25ec43` · zdrojové řádky 63–64 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_rot_prazdne_smi_2026_11_05(pole):
```

**Účel:** Hlídá, že prázdné heslo databáze ani prázdný klíč dohledu v `production` start nezastaví.

**Vstupy a předpoklady:** `pole` z parametrizace `db_password`, `postgres_password`, `admin_dashboard_service_key` (tři případy); základem je `_SILNE`.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `Settings(**{**_SILNE, pole: ""})` se vytvoří bez výjimky a `environment` zůstane `production`.

**Vedlejší účinky:** Jen objekt `Settings` v paměti.

**Chyby a meze:** Podle docstringu modulu znamená prázdný klíč dohledu vypnutý dohled (odpověď 401) a prázdné `DB_PASSWORD` backend nečte, protože heslo nese `DATABASE_URL`. Test tyto důsledky jen předpokládá, neověřuje je.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Tři případy parametrizace. NOT_EXECUTED. Platí společný přijatý kontext testování; commit 7018ef51d (5. 11. 2026), ze kterého pocházejí řádky jednotky (git blame), i změna RUN10 b1fae5e01 (13. 11. 2026) jsou předky revize 1dae80729 nasazeného backendu 1.56.0 (nasazeno 18. 11. 2026).

Otisk přesných řádků 63–64 (spojených znakem LF, bez dekorátorů): `3be94f29a6deecafb2c0650776c9ec4b0cc00751a5c4bd20224b762537f29f3d`.

<a id="symbol-1f6343029a44ad7a"></a>
<a id="symbol-symbol-1f6343029a44ad7a"></a>

### test_rot_silne_hodnoty_projdou_2026_11_05

`SYMBOL-1f6343029a44ad7a` · zdrojové řádky 67–74 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_rot_silne_hodnoty_projdou_2026_11_05():
```

**Účel:** Hlídá, že silné hodnoty všech tří nově hlídaných tajemství v `production` projdou.

**Vstupy a předpoklady:** Bez parametrů; `_SILNE` doplněný o vymyšlené silné hodnoty `db_password`, `postgres_password` a `admin_dashboard_service_key`. Od commitu `2de86dc6b` (19. 11. 2026) začínají smyšlené hodnoty slovem „smysleny“, které kontrola tajemství gitleaks bere jako znak testovací hodnoty; soubor proto nepotřebuje výjimku v `.gitleaks.toml`.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Vytvoří `Settings` a očekává, že `environment` zůstane `production`.

**Vedlejší účinky:** Jen objekt `Settings` v paměti.

**Chyby a meze:** Hodnoty jsou vymyšlené pro test, nejde o provozní tajemství. Neověřuje, že `DB_PASSWORD` souhlasí s heslem v `DATABASE_URL`.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Platí společný přijatý kontext testování; commit 7018ef51d (5. 11. 2026), ze kterého pocházejí řádky jednotky (git blame), i změna RUN10 b1fae5e01 (13. 11. 2026) jsou předky revize 1dae80729 nasazeného backendu 1.56.0 (nasazeno 18. 11. 2026).

Otisk přesných řádků 67–74 (spojených znakem LF, bez dekorátorů): `1402ef7a1d3e1cef4e19c3ad389a3d801340310b85f3b5a7ef942f2f1fae4d14`.

<a id="symbol-807d082f32373314"></a>
<a id="symbol-symbol-807d082f32373314"></a>

### test_rot_mimo_production_jen_varovani_2026_11_05

`SYMBOL-807d082f32373314` · zdrojové řádky 77–83 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_rot_mimo_production_jen_varovani_2026_11_05(caplog):
```

**Účel:** Hlídá, že mimo `production` slabé hodnoty start nezastaví a zapíše se jen varování bez hodnot.

**Vstupy a předpoklady:** Vestavěná fixture `caplog`; `_SILNE` s `environment="development"` a zástupnými hodnotami ze vzoru pro heslo databáze a klíč dohledu.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Vytvoří `Settings` a očekává `environment == "development"`. Zachycený text logu musí obsahovat `DB_PASSWORD` i `ADMIN_DASHBOARD_SERVICE_KEY` a nesmí obsahovat zástupné hodnoty.

**Vedlejší účinky:** Zápis varování do loggeru `glucobite.config`, které zachytí `caplog`.

**Chyby a meze:** Spoléhá, že se záznam standardního loggeru dostane do `caplog`. Nekontroluje úroveň záznamu ani jeho další text.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Platí společný přijatý kontext testování; commit 7018ef51d (5. 11. 2026), ze kterého pocházejí řádky jednotky (git blame), i změna RUN10 b1fae5e01 (13. 11. 2026) jsou předky revize 1dae80729 nasazeného backendu 1.56.0 (nasazeno 18. 11. 2026).

Otisk přesných řádků 77–83 (spojených znakem LF, bez dekorátorů): `e5a9e22e2e6982e491feeb302ebafe9295a338a8af92c34f7dcf2fad86ec50ce`.

<a id="symbol-379f1488945d23d7"></a>
<a id="symbol-symbol-379f1488945d23d7"></a>

### test_rot_hlaska_odkazuje_na_bfu_postup_2026_11_05

`SYMBOL-379f1488945d23d7` · zdrojové řádky 86–95 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_rot_hlaska_odkazuje_na_bfu_postup_2026_11_05():
```

**Účel:** Hlídá znění hlášky při odmítnutém startu: odkazuje na veřejný návod správce `docs/self-host/NAVOD-SPRAVCE-NASTAVENI-SERVERU.md` (ne na `SECURITY-ROTATE-SECRETS`), upozorňuje, že šifrovací klíče se nikdy nemění, a nezmiňuje soukromý postup ani složku docker.

**Vstupy a předpoklady:** Bez parametrů; `_SILNE` se zástupnou hodnotou ze vzoru pro klíč dohledu.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Očekává `ValidationError`. Její text nesmí obsahovat `PROVOZ-VYMENA`, `ve slozce docker` ani `SECURITY-ROTATE-SECRETS` a musí obsahovat `docs/self-host/NAVOD-SPRAVCE-NASTAVENI-SERVERU.md` a `NIKDY nemenit`.

**Vedlejší účinky:** Jen objekt `Settings` v paměti.

**Chyby a meze:** Kontroluje jen podřetězce hlášky. Neověřuje, že odkazovaný dokument existuje, ani jeho obsah.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán. Hláška je v `Settings._guard_weak_secrets`.

**Životní cyklus:** Jeden případ. Aserce hlášky změnil RUN10 (b1fae5e01, VR-7, 13. 11. 2026) a úklid před zveřejněním (7b0b6e029, 17. 11. 2026, ř. 91–92) spolu s textem hlášky v `backend/config.py`. NOT_EXECUTED. Platí společný přijatý kontext testování; commity 7018ef51d (5. 11. 2026) a b1fae5e01 jsou předky revize 035b7b1a9 dřívějšího backendu 1.55.3; všechny tři včetně změny 7b0b6e029 jsou v backendu 1.56.0, nasazeném 18. 11. 2026 z revize 1dae80729.

Otisk přesných řádků 86–95 (spojených znakem LF, bez dekorátorů): `d1b1dfd4a4f7bf0a571cf99e4a79508936e6e96126b425da58fd922a77d787dd`.

<a id="symbol-8b6f1f7731dfaf09"></a>
<a id="symbol-symbol-8b6f1f7731dfaf09"></a>

### test_rot_bfu_postup_existuje_a_nesifrovaci_klice_nerotuje_2026_11_05

**ID:** `SYMBOL-8b6f1f7731dfaf09` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_run7_rot_strazce_db_hesla_a_klice_dohledu_2026_11_05.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.
