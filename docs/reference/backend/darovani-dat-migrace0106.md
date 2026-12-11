# Darování dat: aditivní migrace 0106

[Backend](../../technika/darovani-dat-backend.md) · [Současný kontrakt](../../technika/darovani-dat-api-schranky.md) · [Původní 0105](darovani-dat-monitor-migrace.md) · [Vydání](../../zmeny/vydani.md)

Současná druhá vlna revize 0106 navazuje na 0105 a přidává až 11 sloupců a pomocnou třísloupcovou tabulku. Neprovádí demografické výpočty ani backfill; datum narození či diagnózy v této nové darovací identitě není nový sloupec. Datovaný projektový záznam uvádí nasazení backendu 1.47.0 se schématem 0106 dne 25. října 2026 v 15:44; nejde o zde provedenou migraci nebo nezávislý výpis skutečného schématu. [Matice vydání](../../zmeny/vydani.md) uvádí rozsah důkazu.

| Objekt | Přidané deklarace | Důležité meze |
|---|---|---|
| donation_packages | sent_at timestamptz NULL; send_error varchar 48 NULL | Pouze chybějící názvy ve známé tabulce; bez nového indexu. |
| donation_settings | contact_email varchar 254 NULL; contact_opt_in/share_household bool NOT NULL DEFAULT false | Nemění intervalový DB default 7 ani už uložená nastavení. |
| user_profiles | sex/pregnancy_status varchar 16 NULL | Nevynucuje enum ani cross-field pravidlo; pravidla profilu patří jiné oblasti. |
| donation_identity | age_band_at_start/diabetes_duration_band_at_start varchar 8 NULL; bands_missing JSONB NULL; bands_frozen_at timestamptz NULL | Bez výpočtu a zmrazení při DDL, bez doplňování existujících řádků. |
| donation_server | id PK, household_id varchar 32 NOT NULL, created_at timestamptz NOT NULL DEFAULT now | Bez CHECK id=1; samotná migrace náhodný řádek nevytváří. |

<a id="symbol-3bc2bc007b2f82c0"></a>

## `_columns`

**ID:** `SYMBOL-3bc2bc007b2f82c0` · `backend/migrations/versions/0106_darovani_schranka.py:56–60` · SHA-256 `8ae6739590d9ba998f8c8024906e6cea13604a057725a001f908b286d41b76fe`.

```python
def _columns(table: str) -> set[str]:
```

**Účel:** Zjistí jména současných sloupců konkrétní tabulky před aditivním DDL.

**Vstupy:** Table:str a Alembic op.get_bind z migračního prostředí.

**Výsledek:** Set[str] názvů sloupců; prázdný set při neexistující tabulce.

**Postup:** Sa.inspect(bind), has_table, pak set comprehension nad get_columns a klíčem name.

**Vedlejší účinky:** Introspekční DB čtení až při skutečném spuštění migrace; žádný vlastní commit či změna schématu.

**Chyby a meze:** Chyby introspekce nechyta. Prázdná množina sloupců vede upgrade k přeskočení skupiny; není opravou chybějící předchozí migrace. Nekontroluje typy, null nebo default již existujících sloupců.

**Návaznosti:** Upgrade a downgrade v migraci 0106; set comprehension je doplňkový výraz mimo počet primárních funkcí.

**Čas a souběh:** Snímek schématu před následujícím DDL, bez souběžného zámku tímto helperem. V dokumentaci nebyl vyvolán.

<a id="symbol-e2e54d597589c49f"></a>

## `_has_table`

**ID:** `SYMBOL-e2e54d597589c49f` · `backend/migrations/versions/0106_darovani_schranka.py:63–64` · SHA-256 `8ae6739590d9ba998f8c8024906e6cea13604a057725a001f908b286d41b76fe`.

```python
def _has_table(name: str) -> bool:
```

**Účel:** Poskytne jednoduchou existenci tabulky pro idempotentní větve migrace.

**Vstupy:** Name:str a současný Alembic DB bind.

**Výsledek:** Bool z SQLAlchemy Inspector.has_table.

**Postup:** Přímo vytvoří inspector a deleguje has_table bez místní cache.

**Vedlejší účinky:** Pouze introspekce při běhu migrace; žádné vytvoření tabulky ani domácnosti.

**Chyby a meze:** Nezaručuje správnou strukturu existující tabulky a nechyta DB výjimky. Existence není doklad, že migrace byla dříve správně dokončená.

**Návaznosti:** Upgrade/downgrade při vytváření nebo rušení donation_server.

**Čas a souběh:** Kontrola a následující DDL nejsou v této funkci jedno souběžně zamčené rozhodnutí; transakční rámec poskytuje migrační runner.

<a id="symbol-a539e444a8e6f5d5"></a>

## `upgrade`

**ID:** `SYMBOL-a539e444a8e6f5d5` · `backend/migrations/versions/0106_darovani_schranka.py:67–107` · SHA-256 `8ae6739590d9ba998f8c8024906e6cea13604a057725a001f908b286d41b76fe`.

```python
def upgrade() -> None:
```

**Účel:** Aditivně připraví evidenci schránkového odeslání, dobrovolný kontakt/domácnost, profilové údaje a zmrazená pásma darovací identity v revizi 0106.

**Vstupy:** Alembic bind se schématem po 0105; konstanty TABLE, SETTINGS, PROFILES, IDENTITY a SERVER.

**Výsledek:** None; může přidat až 11 sloupců do čtyř již existujících tabulek a vytvořit jednu třísloupcovou tabulku, bez vytváření datového řádku domácnosti.

**Postup:** Postupně kontroluje donation_packages (sent_at timestamptz a send_error varchar 48), donation_settings (contact_email varchar 254 a dva bool NOT NULL DEFAULT false), user_profiles (sex a pregnancy_status varchar 16) a donation_identity (dvě pásma varchar 8, bands_missing JSONB a bands_frozen_at timestamptz). U neprázdné introspekce přidává jen chybějící názvy; všechny kromě dvou bool jsou nullable. Nakonec při absenci donation_server vytvoří id PK, household_id varchar 32 NOT NULL a created_at timestamptz NOT NULL DEFAULT now. Neprovádí výpočet pásem ani nemění intervalový default.

**Vedlejší účinky:** Skutečné DDL až při autorizovaném běhu migrace; žádný export, backfill, HMAC nebo síť. Tato dokumentace migraci neprovádí.

**Chyby a meze:** Chybějící původní tabulky přeskočí; existující nesprávné typy neopraví. Nevytváří singleton CHECK, unique household_id ani index pro sent_at. Opakované větve nejsou univerzální záruka bezchybného souběžného DDL.

**Návaznosti:** Alembic revision 0106 s down_revision 0105; současné modely DonationPackage, DonationSettings, DonationServer, DonationIdentity a UserProfile potřebují odpovídající schéma.

**Čas a souběh:** Commit a případný rollback DDL závisí na runneru/DB. Původní nesledovaný či pozdější pracovní stav je historický; současné znění je doložené commity a314d299 a 0d07488d a shodou zdroje při nezávislé kontrole. Commit sám nedokazuje aplikovanou revizi nebo připravenou schránku.

<a id="symbol-12076f0d0382b59d"></a>

## `downgrade`

**ID:** `SYMBOL-12076f0d0382b59d` · `backend/migrations/versions/0106_darovani_schranka.py:110–130` · SHA-256 `8ae6739590d9ba998f8c8024906e6cea13604a057725a001f908b286d41b76fe`.

```python
def downgrade() -> None:
```

**Účel:** Odstraní schránkové, kontaktní, profilové a identitní databázové doplňky revize 0106.

**Vstupy:** Alembic bind a skutečné existující tabulky/sloupce z introspekce.

**Výsledek:** None; může odstranit donation_server a 11 nových sloupců čtyř tabulek, pokud existují.

**Postup:** Nejdřív drop_table donation_server. Potom v donation_identity postupně bands_frozen_at, bands_missing, diabetes_duration_band_at_start a age_band_at_start; v user_profiles pregnancy_status a sex; v donation_settings share_household, contact_opt_in a contact_email; nakonec v donation_packages send_error a sent_at. Každý drop sloupce je podmíněn jeho jménem v introspekci.

**Vedlejší účinky:** DDL může ztratit společný identifikátor, kontakt a jeho volby, dvě profilové hodnoty, obě identitní pásma s důvody a časem zmrazení i evidenci odeslání. Nesahá na vzdálené objekty a nevysílá odvolání.

**Chyby a meze:** Žádný backfill návratu ani obnova původních hodnot. Opakovaná kontrola existence neověří konzistenci nové aplikace běžící nad starým schématem; DB výjimky se nechytají.

**Návaznosti:** Alembic downgrade revize 0106→0105 při samostatně posouzeném provozním postupu.

**Čas a souběh:** Není to bezpečný návod spustit downgrade během provozu. Tato práce jej neprovádí; rollback DB nevrací již doručená data a případné znovuvytvoření household může dostat jinou identitu.

## Konstanty, indexové a validační vazby

| Zdroj a vlastník | Jméno | Význam |
|---|---|---|
| `backend/migrations/versions/0106_darovani_schranka.py:44 / module` | `revision` | 0106, nové DDL; existence souboru neprokazuje nasazení. |
| `backend/migrations/versions/0106_darovani_schranka.py:45 / module` | `down_revision` | 0105, požadovaná předchozí revize. |
| `backend/migrations/versions/0106_darovani_schranka.py:46 / module` | `branch_labels` | None; není samostatná migrační větev. |
| `backend/migrations/versions/0106_darovani_schranka.py:47 / module` | `depends_on` | None; další explicitní závislost zde není. |
| `backend/migrations/versions/0106_darovani_schranka.py:49 / module` | `TABLE` | donation_packages; společná tabulka datových i odvolacích balíčků. |
| `backend/migrations/versions/0106_darovani_schranka.py:50 / module` | `SETTINGS` | donation_settings; tři nové kontaktní volby. |
| `backend/migrations/versions/0106_darovani_schranka.py:51 / module` | `SERVER` | donation_server; pomocný společný údaj. |
| `backend/migrations/versions/0106_darovani_schranka.py:52 / module` | `PROFILES` | user_profiles, dva nové nullable profilové sloupce. |
| `backend/migrations/versions/0106_darovani_schranka.py:53 / module` | `IDENTITY` | donation_identity, čtyři nullable sloupce pásem/důvodů/času. |
