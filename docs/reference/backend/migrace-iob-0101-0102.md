# Reference migrací IOB 0101–0102

[Reference](../README.md) · [Modulový průchod](../../technika/migrace-parametru-a-odhadu-iob-0101-0102.md) · [Nastavení IOB](iob-parametry.md)

Všech šest původních raw identit má osm konkrétních os. Čtyřicet polí, devět schémových objektů a třináct deklarací nejsou další funkce. Dva explicitní parametry patří dvěma _has_table; další čtyři funkce explicitní parametry nemají. V těchto zdrojích není vlastní lambda nebo generátorová callback role. Žádný import, parser, SQL, DB, aplikace, test, HTTP nebo zařízení zde neběžely.

<a id="symbol-fea7e136459cc13f"></a>
## 0101 · `_has_table`

ID `SYMBOL-fea7e136459cc13f`; zdroj `backend/migrations/versions/0101_iob_parametry.py`, řádky 74–75, SHA256 `f5605bfd7f8bd135af4c81bf1c14e21c516bc0e432a34add5b942c92f4f6c339`.

```python
def _has_table(name: str) -> bool:
```

**Účel:** Zjistí jmennou přítomnost tabulky pro guard revize 0101.

**Vstupy a předpoklady:** Povinný name: str bez defaultu; lokální callery předávají iob_parameter_sets a user_iob_settings. Implicitně aktivní Alembic bind, žádné hodnoty klinických řádků.

**Výstup:** bool z Inspector.has_table(name); chyby nejsou převedeny na False.

**Postup a větve:** Přímo vrátí sa.inspect(op.get_bind()).has_table(name), bez kontroly sloupců, indexů nebo obsahu.

**Potenciální účinky při volání:** Při volání může číst DB katalog. Nemá vlastní DDL/DML a nenačítá řádky parametrů ani osobní data.

**Chyby a meze:** Chyby bindu/inspect/reflexe se propagují. True není kontrola kompatibilní struktury, existujícího indexu či seed řádků. Anotace str není runtime validátor.

**Volající a návaznosti:** Vlastní upgrade a downgrade revize 0101; callee SQLAlchemy Inspector a Alembic op.get_bind().

**Čas a souběh:** Synchronní katalogové čtení bez await, retry, vlastního commitu nebo locku. Jiný správce může měnit schéma mezi guardem a následným DDL.

**Parametry:** `name: str` — povinný, bez defaultu; Název předaný Inspector.has_table; anotace není vlastní validace; jednotka: SQL identifikátor tabulky.

**Neprovedené příklady:** IOB-MIG-EX-01, IOB-MIG-EX-02, IOB-MIG-EX-03; [celá syntetická očekávání](../../technika/migrace-parametru-a-odhadu-iob-0101-0102.md#migrace-iob-priklady).

<a id="symbol-c3b846ba4b428cbe"></a>
## 0101 · `upgrade`

ID `SYMBOL-c3b846ba4b428cbe`; zdroj `backend/migrations/versions/0101_iob_parametry.py`, řádky 78–154, SHA256 `f5605bfd7f8bd135af4c81bf1c14e21c516bc0e432a34add5b942c92f4f6c339`.

```python
def upgrade() -> None:
```

**Účel:** Připraví tabulku šablon a historické nastavení uživatelů a doplní zachovávající seed, nikoli nový numerický výpočet IOB.

**Vstupy a předpoklady:** Žádné explicitní parametry. Alembic bind, katalog, users.id a aktuální již uložené řádky obou tabulek; pevné SABLONA_V1, DNESNI a tři textové deklarace původu/poznámky. DIA/peak v minutách.

**Výstup:** Implicitní None po normálním dokončení; žádný report počtu uživatelů nebo nově vložených řádků. Při chybě výjimka.

**Postup a větve:** Nezávisle vytvoří chybějící iob_parameter_sets (9 polí, UNIQUE version+subtype) a user_iob_settings (10 polí, dvě FK a index). Vytvoření user indexu je uvnitř guardu tabulky. Potom vždy provede šest parametrizovaných INSERT SELECT pro šablonu verze 1 a šest INSERT SELECT FROM users pro původní hodnoty. NOT EXISTS šablony kontroluje version/subtype, uživatelský kontroluje jakýkoli řádek user/subtype včetně odvolaného. Všechny bind parametry mají nyní explicitní SQL CAST.

**Potenciální účinky při volání:** Může vytvořit dvě tabulky/index/omezení a zapisovat seed do obou. Šablona dostává valid_from a created_at z DB času, uživatelský seed source=migrace, note a created_at z DB času; changed_by/revoked nejsou vloženy a mohou zůstat NULL. Neodvolává ani nepřepisuje již přítomná nastavení a nevytváří iob_timeline.

**Chyby a meze:** Existující tabulka se strukturou ani chybějícím indexem neopraví, seed se přesto zkusí. Přítomný řádek zablokuje doplnění i při jiných hodnotách nebo revoked_at. NOT EXISTS není samostatný mutex; šablona má UNIQUE, user/subtype aktivní jedinečnost nemá. Chyby se propagují bez místní kompenzace; vnější transakce rozhoduje o rollbacku. Kód neměří výkon a neprokazuje aplikování na účty.

**Volající a návaznosti:** Alembic řetězec 0100→0101→0102 přes env.py::do_run_migrations/offline a alembic.context.run_migrations(); startup pod vnějším session lockem požaduje upgrade head. Dnešní IobParameterSet/UserIobSetting, efektivni_iob_parametry, zkopiruj_sablonu a uloz_nastaveni jsou doménové návaznosti, ne API callery migrace.

**Čas a souběh:** Synchronní guard→DDL, potom šest šablonových a šest uživatelských statementů v pořadí konstant. Žádný vlastní await/commit/retry/lock. Časy jsou vkládané DB now(), nikoli čas původních dávek; pravidlo použít nejstarší nastavení i zpětně realizuje až služba. Pořadí seed kroků není důkaz trvání či nulového blokování.

**Parametry:** Žádné explicitní. Implicitní vstupy uvádí vlastní osa výše.

**Neprovedené příklady:** IOB-MIG-EX-07, IOB-MIG-EX-08, IOB-MIG-EX-09, IOB-MIG-EX-10, IOB-MIG-EX-11, IOB-MIG-EX-12, IOB-MIG-EX-13; [celá syntetická očekávání](../../technika/migrace-parametru-a-odhadu-iob-0101-0102.md#migrace-iob-priklady).

<a id="symbol-015b1107e430a948"></a>
## 0101 · `downgrade`

ID `SYMBOL-015b1107e430a948`; zdroj `backend/migrations/versions/0101_iob_parametry.py`, řádky 157–162, SHA256 `f5605bfd7f8bd135af4c81bf1c14e21c516bc0e432a34add5b942c92f4f6c339`.

```python
def downgrade() -> None:
```

**Účel:** Odstraní obě úložiště parametrů revize 0101 včetně historie a šablon; nevrací jejich dřívější hodnoty.

**Vstupy a předpoklady:** Bez explicitních parametrů; aktivní bind a existence user_iob_settings/iob_parameter_sets.

**Výstup:** Implicitní None při dokončení/skipping; výjimky drop/reflexe se propagují.

**Postup a větve:** Pokud existuje user_iob_settings, bez samostatného guardu indexu drop_index ix_user_iob_settings_user_subtype a potom drop_table. Následně podle has_table odstraní iob_parameter_sets.

**Potenciální účinky při volání:** Může ztratit historická i současná uživatelská nastavení a šablony. Nemaže users nebo iob_timeline a neprovádí přepočet minulých hodnot. Znovu vytvořený seed není obnovení původních vlastních změn.

**Chyby a meze:** Přítomná tabulka s chybějícím indexem může způsobit chybu ještě před drop_table. Není tu export/záloha, catch/retry ani místní řízení transakce. Dnešní ORM a služby nemusí nad odstraněnými tabulkami fungovat; fallback na prázdný výsledek není totéž co chybějící tabulka.

**Volající a návaznosti:** Alembic downgrade 0101→0100. Startup upgrade head tuto sestupnou větev nevybírá. Auth/IOB služby nejsou její přímé callery.

**Čas a souběh:** Synchronní user-index→user-table→template-table. Nečeká na dokončení běžných writerů a nemá jejich zámek. Účinnost/drop/rollback závisí na vnějším Alembic/DB rámci; žádná doba nebyla měřena.

**Parametry:** Žádné explicitní. Implicitní vstupy uvádí vlastní osa výše.

**Neprovedené příklady:** IOB-MIG-EX-14, IOB-MIG-EX-15, IOB-MIG-EX-16, IOB-MIG-EX-17; [celá syntetická očekávání](../../technika/migrace-parametru-a-odhadu-iob-0101-0102.md#migrace-iob-priklady).

<a id="symbol-c53f15b5ef9718b7"></a>
## 0102 · `_has_table`

ID `SYMBOL-c53f15b5ef9718b7`; zdroj `backend/migrations/versions/0102_iob_nabeh_odhady.py`, řádky 35–36, SHA256 `8bbf95df00ec9776d993cd41d083d575555d54ee625b4fd4746b8190252b2301`.

```python
def _has_table(name: str) -> bool:
```

**Účel:** Zjistí jmennou přítomnost tabulky pro guard revize 0102.

**Vstupy a předpoklady:** Povinný name: str bez defaultu; lokální callery předávají iob_nabeh_odhady. Implicitně aktivní Alembic bind, žádné hodnoty klinických řádků.

**Výstup:** bool z Inspector.has_table(name); chyby nejsou převedeny na False.

**Postup a větve:** Přímo vrátí sa.inspect(op.get_bind()).has_table(name), bez kontroly sloupců, indexů nebo obsahu.

**Potenciální účinky při volání:** Při volání může číst DB katalog. Nemá vlastní DDL/DML a nenačítá řádky parametrů ani osobní data.

**Chyby a meze:** Chyby bindu/inspect/reflexe se propagují. True není kontrola kompatibilní struktury, existujícího indexu či seed řádků. Anotace str není runtime validátor.

**Volající a návaznosti:** Vlastní upgrade a downgrade revize 0102; callee SQLAlchemy Inspector a Alembic op.get_bind().

**Čas a souběh:** Synchronní katalogové čtení bez await, retry, vlastního commitu nebo locku. Jiný správce může měnit schéma mezi guardem a následným DDL.

**Parametry:** `name: str` — povinný, bez defaultu; Název předaný Inspector.has_table; anotace není vlastní validace; jednotka: SQL identifikátor tabulky.

**Neprovedené příklady:** IOB-MIG-EX-04, IOB-MIG-EX-05, IOB-MIG-EX-06; [celá syntetická očekávání](../../technika/migrace-parametru-a-odhadu-iob-0101-0102.md#migrace-iob-priklady).

<a id="symbol-f14b9acf73d1141a"></a>
## 0102 · `upgrade`

ID `SYMBOL-f14b9acf73d1141a`; zdroj `backend/migrations/versions/0102_iob_nabeh_odhady.py`, řádky 39–72, SHA256 `8bbf95df00ec9776d993cd41d083d575555d54ee625b4fd4746b8190252b2301`.

```python
def upgrade() -> None:
```

**Účel:** Připraví samostatné místo pro informativní odhady náběhu inzulinu, oddělené od účinného uživatelského nastavení.

**Vstupy a předpoklady:** Bez explicitních parametrů. Alembic bind, katalog a existující users pro FK; pevná deklarace iob_nabeh_odhady a indexu.

**Výstup:** None při časném return pro existující tabulku i po úspěšném create. Žádný odhad/počet vzorků nevypočítává.

**Postup a větve:** Při existenci iob_nabeh_odhady ihned vrátí. Jinak vytvoří 21 polí a FK users.id CASCADE; poté index user_id,insulin_subtype,created_at. n_korekci a n_dni mají server_default 0, created_at now(); ostatní pole nemají server default.

**Potenciální účinky při volání:** Může vytvořit tabulku/index s místem pro stav, hodnoty v minutách, počty, SSE a JSON detail. Nevloží žádný výsledek, nespustí fit/bootstrap/skript a nezmění user_iob_settings ani IOB/dávku.

**Chyby a meze:** Guard podle tabulky přeskočí i opravu neúplné struktury nebo indexu. Není tu UNIQUE nejnovějšího subtypu, CHECK stavů/počtů/DIA ani JSON schema. Chyby se propagují; žádné vlastní rollback/retry. Serverové default 0 pro počty se liší vrstvou od ORM default=0; neznamenají známý odhad vrcholu.

**Volající a návaznosti:** Alembic upgrade 0102 po 0101, přes context.run_migrations(); startup žádá head. Doménově IobNabehOdhad, samostatný prepocet_nabehu_inzulinu.radek_z_odhadu/prepocet a GET iob/nabeh-nanecisto. Migrační tělo tyto služby nevolá.

**Čas a souběh:** Synchronní guard→create_table→create_index, bez await/commitu/locku/retry. created_at nastavuje DB čas budoucího insertu, ne interval dat odhadu. Založení schématu není doklad průběhu ani periodického spouštění přepočtu.

**Parametry:** Žádné explicitní. Implicitní vstupy uvádí vlastní osa výše.

**Neprovedené příklady:** IOB-MIG-EX-18, IOB-MIG-EX-19, IOB-MIG-EX-20, IOB-MIG-EX-21, IOB-MIG-EX-22; [celá syntetická očekávání](../../technika/migrace-parametru-a-odhadu-iob-0101-0102.md#migrace-iob-priklady).

<a id="symbol-2b40e78c587dad7c"></a>
## 0102 · `downgrade`

ID `SYMBOL-2b40e78c587dad7c`; zdroj `backend/migrations/versions/0102_iob_nabeh_odhady.py`, řádky 75–78, SHA256 `8bbf95df00ec9776d993cd41d083d575555d54ee625b4fd4746b8190252b2301`.

```python
def downgrade() -> None:
```

**Účel:** Odstraní úložiště informativních odhadů revize 0102 a jeho historii, nikoli účinná nastavení.

**Vstupy a předpoklady:** Bez parametrů; aktivní bind a jmenná existence iob_nabeh_odhady.

**Výstup:** Implicitní None při dokončení/no-op, chyby se propagují.

**Postup a větve:** Je-li tabulka přítomna, nejprve drop_index ix_iob_nabeh_odhady_user_subtype a pak drop_table. Index samotný se nekontroluje.

**Potenciální účinky při volání:** Může zahodit všechny uložené odhady a jejich detail/verzi výpočtu. user_iob_settings, iob_parameter_sets, dávky a timeline tělo nemaže ani nepřepočítá.

**Chyby a meze:** Chybějící index při přítomné tabulce může způsobit chybu před drop_table. Žádná záloha/obnova, catch nebo kompenzace; nový upgrade vytvoří prázdné úložiště, ne původní výstupy.

**Volající a návaznosti:** Alembic downgrade 0102→0101, nikoli běžný GET/skript ani startup upgrade head.

**Čas a souběh:** Synchronní index→tabulka, bez vlastního await/commitu/retry/locku. Současné čtení a writer nejsou touto funkcí aplikačně koordinovány; délka zámků ani rollback nebyly zkoušeny.

**Parametry:** Žádné explicitní. Implicitní vstupy uvádí vlastní osa výše.

**Neprovedené příklady:** IOB-MIG-EX-23, IOB-MIG-EX-24, IOB-MIG-EX-25; [celá syntetická očekávání](../../technika/migrace-parametru-a-odhadu-iob-0101-0102.md#migrace-iob-priklady).

## Všech 40 schémových polí

NULL znamená chybějící volitelný údaj, nikoli automaticky 0. PK implicitní not-null je odlišeno od explicitního nullable argumentu. Default uvádí pouze server_default v migraci; tři id nemají explicitní autoincrement argument. Ukázky jsou pouze syntetické schémové ilustrace a nejsou požadavky validované API nebo skutečné odhady.

| Revize a tabulka.pole | Typ / NULL | Server default | Význam a jednotka | Syntetická ukázka | Zdrojové řádky |
|---|---|---|---|---|---|
| 0101 / `iob_parameter_sets.id` | `Integer` / ne (PK) | žádný | PK řádku šablony; identifikátor | `101` | 82–82 |
| 0101 / `iob_parameter_sets.version` | `Integer` / ne | žádný | Číslo verze šablony; verze | `1` | 83–83 |
| 0101 / `iob_parameter_sets.insulin_subtype` | `String(50)` / ne | žádný | Klíč subtypu; DB bez enum CHECK; identifikátor subtypu | `"fiasp"` | 84–84 |
| 0101 / `iob_parameter_sets.dia_min` | `Integer` / ne | žádný | Doba účinku; min | `360` | 85–85 |
| 0101 / `iob_parameter_sets.peak_min` | `Integer` / ne | žádný | Čas vrcholu; min | `55` | 86–86 |
| 0101 / `iob_parameter_sets.source_note` | `Text` / ano | žádný | Původ nastavení; ne právní/klinické schválení; text | `"Syntetický popis původu"` | 87–87 |
| 0101 / `iob_parameter_sets.approved_by` | `String(100)` / ano | žádný | Zaznamenaný autor schválení; ne FK uživatele; text | `"Syntetický schvalovatel"` | 88–88 |
| 0101 / `iob_parameter_sets.valid_from` | `DateTime(timezone=True)` / ano | žádný | Deklarovaný počátek platnosti; seed dává now; čas s pásmem | `"2026-10-26T00:00:00+00:00"` | 89–89 |
| 0101 / `iob_parameter_sets.created_at` | `DateTime(timezone=True)` / ne | `now()` | Vytvoření řádku; čas s pásmem | `"2026-10-26T00:00:00+00:00"` | 90–91 |
| 0101 / `user_iob_settings.id` | `Integer` / ne (PK) | žádný | PK historie; identifikátor | `101` | 98–98 |
| 0101 / `user_iob_settings.user_id` | `Integer` / ne | žádný | FK users.id CASCADE; identifikátor účtu | `1001` | 99–100 |
| 0101 / `user_iob_settings.insulin_subtype` | `String(50)` / ne | žádný | Klíč historie, bez enum CHECK; identifikátor subtypu | `"fiasp"` | 101–101 |
| 0101 / `user_iob_settings.dia_min` | `Integer` / ne | žádný | Uložená doba účinku; min | `360` | 102–102 |
| 0101 / `user_iob_settings.peak_min` | `Integer` / ne | žádný | Uložený čas vrcholu; min | `55` | 103–103 |
| 0101 / `user_iob_settings.source` | `String(20)` / ne | žádný | Zdroj migrace / vychozi_v{N} / uzivatel / spravce dle služby; suffix N je verze šablony, DB bez enum CHECK; textový kód | `"migrace"` | 104–104 |
| 0101 / `user_iob_settings.changed_by_user_id` | `Integer` / ano | žádný | FK users.id SET NULL; seed nevkládá; identifikátor účtu | `1002` | 105–106 |
| 0101 / `user_iob_settings.note` | `Text` / ano | žádný | Poznámka změny; text | `"Syntetická poznámka změny"` | 107–107 |
| 0101 / `user_iob_settings.created_at` | `DateTime(timezone=True)` / ne | `now()` | Služba používá jako počátek časové platnosti; čas s pásmem | `"2026-10-26T00:00:00+00:00"` | 108–109 |
| 0101 / `user_iob_settings.revoked_at` | `DateTime(timezone=True)` / ano | žádný | NULL neodvoláno; od tohoto času je řádek neplatný; čas s pásmem | `"2026-10-27T00:00:00+00:00"` | 110–110 |
| 0102 / `iob_nabeh_odhady.id` | `Integer` / ne (PK) | žádný | PK výstupu odhadu; identifikátor | `101` | 44–44 |
| 0102 / `iob_nabeh_odhady.user_id` | `Integer` / ne | žádný | FK users.id CASCADE; identifikátor účtu | `1001` | 45–46 |
| 0102 / `iob_nabeh_odhady.insulin_subtype` | `String(50)` / ne | žádný | Subtyp odhadu, ne aktivní jedinečnost; identifikátor subtypu | `"fiasp"` | 47–47 |
| 0102 / `iob_nabeh_odhady.stav` | `String(20)` / ne | žádný | Stav odhadu dle služby, bez enum CHECK; textový kód | `"navrh"` | 48–48 |
| 0102 / `iob_nabeh_odhady.duvod` | `String(50)` / ano | žádný | Důvod stavu; textový kód | `"synteticky_duvod"` | 49–49 |
| 0102 / `iob_nabeh_odhady.dia_min` | `Integer` / ne | žádný | DIA použitá při odhadu; min | `360` | 50–50 |
| 0102 / `iob_nabeh_odhady.peak_aktualni_min` | `Integer` / ne | žádný | Aktuální vrchol při odhadu; min | `55` | 51–51 |
| 0102 / `iob_nabeh_odhady.zdroj_nastaveni` | `String(20)` / ano | žádný | Odkud parametry odhadu pocházely; textový kód | `"migrace"` | 52–52 |
| 0102 / `iob_nabeh_odhady.n_korekci` | `Integer` / ne | `0` | Počet použitých korekcí; počet | `12` | 53–53 |
| 0102 / `iob_nabeh_odhady.n_dni` | `Integer` / ne | `0` | Počet dnů dat; počet dnů | `4` | 54–54 |
| 0102 / `iob_nabeh_odhady.nabeh_fit_min` | `Integer` / ano | žádný | Odhad vrcholu; NULL není 0; min | `60` | 55–55 |
| 0102 / `iob_nabeh_odhady.interval_od_min` | `Integer` / ano | žádný | Dolní mez intervalu odhadu; min | `50` | 56–56 |
| 0102 / `iob_nabeh_odhady.interval_do_min` | `Integer` / ano | žádný | Horní mez intervalu odhadu; min | `70` | 57–57 |
| 0102 / `iob_nabeh_odhady.navrh_min` | `Integer` / ano | žádný | Informativní navržený vrchol, ne aplikované nastavení; min | `60` | 58–58 |
| 0102 / `iob_nabeh_odhady.na_hrane_mrizky` | `Boolean` / ano | žádný | Odhad na hraně fitovací mřížky; příznak | `false` | 59–59 |
| 0102 / `iob_nabeh_odhady.sse` | `Float` / ano | žádný | Metrika fitu, ne klinická záruka; součet čtverců odchylek podílů, bez fyzikální jednotky | `0.01` | 60–60 |
| 0102 / `iob_nabeh_odhady.bootstrap_platnych` | `Integer` / ano | žádný | Počet platných bootstrap opakování; počet | `20` | 61–61 |
| 0102 / `iob_nabeh_odhady.krivka` | `JSON` / ano | žádný | Vzorky křivky: časy a hodnoty/podíly dle služby; bez DB schema CHECK; JSON | `{"30": {"median_pokles_na_u": 0.5, "korekci": 12, "podil_dat": 0.2}}` | 62–62 |
| 0102 / `iob_nabeh_odhady.detail` | `JSON` / ano | žádný | Doplňkové vysvětlení odhadu; bez DB schema CHECK; JSON | `{"synteticky": true}` | 63–63 |
| 0102 / `iob_nabeh_odhady.verze_vypoctu` | `String(30)` / ne | žádný | Verze použité výpočetní implementace; textový identifikátor | `"synteticka-v1"` | 64–64 |
| 0102 / `iob_nabeh_odhady.created_at` | `DateTime(timezone=True)` / ne | `now()` | Vytvoření výstupu, ne čas období dat; čas s pásmem | `"2026-10-26T00:00:00+00:00"` | 65–66 |

## Devět PK, FK, UNIQUE a index objektů

Bezejmenná PK/FK nemají v tomto zdroji explicitní jméno. Sloupec/cíl se proto neprezentuje jako jméno constraintu.

| Druh | Tabulka | Explicitní jméno | Sloupce / cíl / účinek |
|---|---|---|---|
| PRIMARY KEY | `iob_parameter_sets` | neuvedeno | id |
| PRIMARY KEY | `user_iob_settings` | neuvedeno | id |
| PRIMARY KEY | `iob_nabeh_odhady` | neuvedeno | id |
| FOREIGN KEY | `user_iob_settings` | neuvedeno | user_id → users.id ON DELETE CASCADE |
| FOREIGN KEY | `user_iob_settings` | neuvedeno | changed_by_user_id → users.id ON DELETE SET NULL |
| FOREIGN KEY | `iob_nabeh_odhady` | neuvedeno | user_id → users.id ON DELETE CASCADE |
| UNIQUE | `iob_parameter_sets` | `uq_iob_parameter_sets_version_subtype` | version, insulin_subtype |
| INDEX | `user_iob_settings` | `ix_user_iob_settings_user_subtype` | user_id, insulin_subtype, created_at; neunikátní |
| INDEX | `iob_nabeh_odhady` | `ix_iob_nabeh_odhady_user_subtype` | user_id, insulin_subtype, created_at; neunikátní |

## Třináct modulových deklarací

Hodnoty jsou dokumentační projekce doslovných deklarací, ne importované SQLAlchemy objekty nebo nový předpis parametrů.

| Revize | Deklarace | Hodnota | Význam |
|---|---|---|---|
| 0101 | `revision` | `"0101"` | Registrační údaj, nikoli nasazená revize. |
| 0101 | `down_revision` | `"0100"` | Registrační údaj, nikoli nasazená revize. |
| 0101 | `branch_labels` | `null` | Registrační údaj, nikoli nasazená revize. |
| 0101 | `depends_on` | `null` | Registrační údaj, nikoli nasazená revize. |
| 0101 | `SABLONA_V1` | `{"fiasp": [360, 55], "lyumjev": [360, 55], "humalog": [360, 75], "apidra": [360, 75], "novorapid": [360, 75], "other": [360, 75]}` | Pevná dvojice DIA/peak v minutách pro seed; zde zdrojový údaj, ne nové klinické doporučení. |
| 0101 | `SABLONA_V1_ZDROJ` | `"Loop (LoopKit ExponentialInsulinModelPreset), konzervativní volba majitele 29. 9. 2026"` | Doslovná poznámka původu/převzetí v seed řádku; ne důkaz právního či klinického schválení. |
| 0101 | `SABLONA_V1_SCHVALIL` | `"autor projektu, kolo 8, 29. 9. 2026"` | Doslovná poznámka původu/převzetí v seed řádku; ne důkaz právního či klinického schválení. |
| 0101 | `DNESNI` | `{"fiasp": [240, 55], "novorapid": [300, 75], "humalog": [270, 65], "apidra": [255, 60], "lyumjev": [240, 50], "other": [300, 75]}` | Pevná dvojice DIA/peak v minutách pro seed; zde zdrojový údaj, ne nové klinické doporučení. |
| 0101 | `MIGRACE_POZNAMKA` | `"zachování dosavadního výpočtu (rozhodnutí majitele 29. 9. 2026)"` | Doslovná poznámka původu/převzetí v seed řádku; ne důkaz právního či klinického schválení. |
| 0102 | `revision` | `"0102"` | Registrační údaj, nikoli nasazená revize. |
| 0102 | `down_revision` | `"0101"` | Registrační údaj, nikoli nasazená revize. |
| 0102 | `branch_labels` | `null` | Registrační údaj, nikoli nasazená revize. |
| 0102 | `depends_on` | `null` | Registrační údaj, nikoli nasazená revize. |

## Meze důkazu

Přítomný soubor/revision, metadata schvalovatele nebo poznámka původu nejsou doklad aplikování migrace, naměřeného parametru, runtime testu, právního schválení nebo klinické validity. Chronologii a místa opravy SQL CAST uchovává pracovní časová osa. Všechny příklady jsou NOT_EXECUTED.
