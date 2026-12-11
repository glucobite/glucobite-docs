# Provozní testy `deploy/tests` (Run7 a RUN8)

Tato stránka popisuje 65 definic ze sedmi testových modulů ve `deploy/tests/`, které hlídají pomocníka `deploy/glucobite.py`, vzory `deploy/` a nástroj stěhování podle nálezů z Run7 (4. 11. 2026) a ze zkoušek RUN8 na Raspberry Pi (5. a 6. 11. 2026). Testy pomocníka načítají `glucobite.py` jako modul a volají jeho funkci `main`; ostatní čtou texty vzorů a skriptů nebo spouštějí výřezy shellových skriptů v bash. Testy P2 (`backup` a `update`) jsou na stránce pomocníka.

[Reference](../README.md) · [Pomocník vlastního serveru a obsah složky `deploy/`](deploy-glucobite.md) · [Skripty stěhování](deploy-stehovani.md) · **Provozní testy** · [Testy RUN9 pomocníka, obnovy a záloh](deploy-testy-run9.md) · [Testy návodů a podkladů webu](deploy-testy-navody.md)

## Původ a způsob čtení

Celý zdroj souborů byl přečten ve stavu HEAD `bee0ab97b`.

| Soubor | Řádků | Definic | SHA-256 (po převodu konců řádků na LF) | Přibyl commitem |
|---|---|---|---|---|
| `deploy/tests/test_a8_stehovani_bez_terminalu_2026_11_05.py` | 63 | 4 | `8a89f332e9fc963dc845b12dc914eaf453562a765d85aad8310db419a4deb23f` | `6d684c09e` |
| `deploy/tests/test_deploy_cli_2026_11_04.py` | 192 | 17 | `7d13d4d12fc69e5152743fdad0b77ef706a8045b70b6e9bdd12945c83c5ae0ad` | `ae2a0fd9a` |
| `deploy/tests/test_k7_35_dohled_klic_prava_kontejneru_2026_11_05.py` | 184 | 16 | `0168754cf2ccf7ec5cbe7f2b862ce957c204f8b8b1835eef4530de5adcec5bf3` | `abcd7d900` |
| `deploy/tests/test_k7_36_doctor_nginx_komentare_2026_11_05.py` | 94 | 8 | `55c1b142bd7b1ee04dbe2f2ec93406dc599fe0518305077acbc44e0a32cf3e8d` | `2e75be0b2` |
| `deploy/tests/test_k7_37_zaloha_dat_pres_kontejner_2026_11_05.py` | 47 | 4 | `5ae696fe39c548f07bf25c5aa44abc43a4dc176b408824f897b0beffdf5fbccb` | `a0a96a96e` |
| `deploy/tests/test_k7_38_stehovani_treti_misto_dohledu_2026_11_05.py` | 120 | 11 | `02a158a00c1355a5b5919002cecf0302ec64a977b1aedf8f9e2c98fd2b3bb349` | `75fe494a4` |
| `deploy/tests/test_k7_39_dockerfile_vrstvy_2026_11_05.py` | 62 | 5 | `b78c5de4bf9e5416e0bfa3e03aa4348b59bcdd571e6e219b67d1ec2e2849b8d4` | `460296ac1` |

Řádky všech definic pocházejí z commitů `2e75be0b2`, `460296ac1`, `6d684c09e`, `75fe494a4`, `784919a35`, `a0a96a96e`, `abcd7d900`, `ae2a0fd9a`, `c70d863a0` (git blame). Všechny jsou předky revize `d240ba394`, ze které projekt podle evidence nasadil backend 1.55.1. Testy nejsou součástí obrazu backendu ani aplikace; nasazení o nich nic nedokládá.

Hranice definic určila syntaktická analýza textu blobu (`ast.parse`); nic se neimportovalo ani nevykonalo. Definicí se rozumí funkce, třída, metoda i vnořená funkce nebo třída. Konstanty modulu jsou popsané seskupeně u souboru (D8) a anonymní funkce v kartě definice, ve které leží. **Žádný zde popsaný program, test ani import nebyl vykonán (NOT_EXECUTED).** Hodnoty tajemství, adresy, porty, zkušební e-maily a domény ani vymyšlené otisky z testů se na stránce neuvádějí.

## Přehled definic

**`deploy/tests/test_a8_stehovani_bez_terminalu_2026_11_05.py`**

- [`_bash`](#symbol-619ef4c210b6755c) — Najde interpret bash pro spuštění shellových úryvků, a když žádný není, test výslovně shodí.
- [`test_terminal_se_nezjistuje_jen_pravy_souboru_2026_11_05`](#symbol-fcad7b226ab6d566) — Hlídá, že žádný skript stěhování nezjišťuje terminál jen podle práv souboru `/dev/tty`.
- [`test_over_a_heslo_pouzivaji_ma_terminal_2026_11_05`](#symbol-af363eeee8876891) — Hlídá, že `spolecne.sh` definuje `ma_terminal` a že ji používá načítání hesla i krok K6 v `over.sh`.
- [`test_ma_terminal_bez_terminalu_vrati_nepravdu_2026_11_05`](#symbol-92399f00ed0264d8) — Spustí funkci `ma_terminal` bez terminálu a kontroluje, že nespadne.

**`deploy/tests/test_deploy_cli_2026_11_04.py`**

- [`_cli`](#symbol-fdb62fa4ba6bcec3) — Načte `deploy/glucobite.py` jako samostatný modul pro test.
- [`koren`](#symbol-f550c713fb7f176c) — Fixture: dočasný kořen „repozitáře“ se vzorem `.env.example`.
- [`_install`](#symbol-8018986012ea1fdb) — Zavolá `install` se zkušebním e-mailem správce a zkušební doménou a vrátí kód a výstup.
- [`test_install_vyrobi_env_bez_zastupnych_hodnot_2026_11_04`](#symbol-1201dc693da8af20) — Hlídá, že `install` vyrobí `.env` bez zástupných hodnot a se silnými tajemstvími.
- [`test_install_nikdy_nevypise_tajemstvi_2026_11_04`](#symbol-f340eadeb95fc360) — Hlídá, že `install` nevypíše žádné vygenerované tajemství.
- [`test_install_nikdy_neprepise_existujici_env_2026_11_04`](#symbol-4399774a9b09288b) — Hlídá, že druhé `install` existující `.env` nepřepíše.
- [`test_install_odmitne_zastupnou_domenu_2026_11_04`](#symbol-5a79897acbd24aac) — Hlídá, že `install` odmítne prázdnou nebo zástupnou doménu ze vzorů.
- [`test_doctor_na_prazdnem_stroji_rekne_proc_2026_11_04`](#symbol-00809486e6df7bf7) — Hlídá, že `doctor` na prázdném stroji hlásí chyby a u každé uvede důvod.
- [`test_doctor_po_instalaci_bez_chyb_a_bez_hodnot_2026_11_04`](#symbol-895ad81b3b6d74c0) — Hlídá, že po `install` a připravených souborech projde `doctor` bez chyb a bez výpisu tajemství.
- [`test_doctor_pozna_nesouhlas_hesla_databaze_2026_11_04`](#symbol-17c14819473fbfea) — Hlídá, že `doctor` pozná rozdílné heslo v `DB_PASSWORD` a v `DATABASE_URL` a heslo nevypíše.
- [`test_dohled_klic_zapise_bez_vypisu_a_neprepise_2026_11_04`](#symbol-2ab4b599e540e9cf) — Hlídá, že `dohled-klic` zapíše klíč dohledu do souboru, nevypíše ho a podruhé ho nepřepíše.
- [`test_r8_a1_dohled_klic_chown_oserror_bez_tracebacku_2026_11_06`](#symbol-a91392cea50d72a5) — R8-A1: hlídá, že obecná chyba `os.chown` (ne jen `PermissionError`) po zapsání klíče nevyvolá výpis výjimky.
- [`test_r8_a1_dohled_klic_chown_oserror_bez_tracebacku_2026_11_06._chown`](#symbol-aac19797f49724ca) — Náhrada `_chown`, která vždy vyhodí `OSError` s číslem z parametru testu.
- [`_compose`](#symbol-c0b9563cc616961e) — Vrátí text vzoru `deploy/docker-compose.example.yml`.
- [`test_compose_nemountuje_cesty_mimo_verejny_strom_2026_11_04`](#symbol-8213e0265bd2ff4d) — N9: hlídá, že vzor compose nepřipojuje cesty `../nginx…` a že připojené soubory `./nginx/…` existují.
- [`test_compose_dohled_jen_profil_a_jen_loopback_2026_11_04`](#symbol-56584eb80a6564e8) — Hlídá, že služba dohledu ve vzoru compose běží jen v profilu `dohled`, port zveřejňuje jen na smyčce a je zpevněná.
- [`test_assetlinks_vzor_je_platny_json_se_zastupnym_otiskem_2026_11_04`](#symbol-fb8815c968d0fcb6) — Hlídá, že vzor `assetlinks.json.template` je platný JSON se zástupným otiskem a s ID vlastního sestavení.

**`deploy/tests/test_k7_35_dohled_klic_prava_kontejneru_2026_11_05.py`**

- [`_cli`](#symbol-4e4b29a182ebbca2) — Načte `deploy/glucobite.py` jako samostatný modul pro test.
- [`koren`](#symbol-e5cab0ae2947115e) — Fixture: dočasný kořen „repozitáře“ se vzorem `.env.example`.
- [`_instaluj`](#symbol-d56c8ba30c34d241) — Provede `install` a vrátí klíč dohledu z nového `.env`.
- [`test_kontejner_precte_2026_11_05`](#symbol-31c261cbf418d447) — Ověří rozhodovací tabulku `_kontejner_precte` na pěti kombinacích vlastníka, skupiny a práv.
- [`_linux`](#symbol-eaa2a162b525c063) — Napodobí Linux pro příkaz `dohled-klic`: zaznamená volání `chown` a `sudo` a podle parametrů je nechá uspět nebo selhat.
- [`_linux.chown`](#symbol-7e950aaea6b3a970) — Náhrada `_chown`: zapíše volání a podle `chown_chyba` vyhodí `PermissionError`.
- [`_linux.run`](#symbol-51077656187959e6) — Náhrada `subprocess.run`: zapíše argumenty a vrátí objekt se zadaným návratovým kódem.
- [`_linux.run.R`](#symbol-c8376bfc6cc2586e) — Minimální náhrada výsledku `subprocess.run` s atributem `returncode`.
- [`test_dohled_klic_jako_root_nastavi_vlastnika_10001_2026_11_05`](#symbol-b91ebfb589b7e761) — Hlídá, že při úspěšném `chown` (běh jako root) nastaví `dohled-klic` vlastníka 10001 a skupinu hostitele bez sudo.
- [`test_dohled_klic_bez_roota_pouzije_sudo_2026_11_05`](#symbol-5bd559b9339c80b7) — Hlídá, že když `chown` selže na `PermissionError`, `dohled-klic` zkusí `sudo chown`.
- [`test_dohled_klic_kdyz_to_nejde_nehlasi_ok_2026_11_05`](#symbol-7b7e1db9313a5225) — Hlídá, že když vlastníka nastavit nejde, `dohled-klic` nehlásí OK, vrátí 3 a vypíše ruční příkazy.
- [`test_doctor_nespadne_na_permission_error_2026_11_05`](#symbol-37e915cf9599de4e) — Hlídá, že `doctor` nespadne, když nesmí číst `service-key`, a ohlásí to jako POZOR s důvodem.
- [`test_doctor_nespadne_na_permission_error_2026_11_05.read_text`](#symbol-9da2791097ebbee2) — Náhrada `Path.read_text`, která pro soubor `service-key` vyhodí `PermissionError`.
- [`test_doctor_pozna_ze_kontejner_klic_neprecte_2026_11_05`](#symbol-7f7e705a0ab69766) — Hlídá, že `doctor` pozná, že kontejner dohledu klíč nepřečte, a pozná i opravený stav.
- [`test_rozbal_obnovi_secrety_citelne_pro_kontejner_2026_11_05`](#symbol-4d8fbefc761ee42c) — Hlídá, že `rozbal.sh` obnoví složku tajemství dohledu tak, aby ji kontejner přečetl.
- [`test_readme_dohled_popisuje_prava_pro_kontejner_2026_11_05`](#symbol-49174f252e6a22fc) — Hlídá, že `deploy/README-dohled.md` popisuje práva pro kontejner místo `chmod 600`.

**`deploy/tests/test_k7_36_doctor_nginx_komentare_2026_11_05.py`**

- [`_cli`](#symbol-1865d750158aac3c) — Načte `deploy/glucobite.py` jako samostatný modul pro test.
- [`koren`](#symbol-85ce7629cdbe7c8d) — Fixture: dočasný kořen „repozitáře“ se vzorem `.env.example` a připravenými soubory `deploy/`.
- [`_doctor`](#symbol-4325f7183040f36a) — Zapíše zadaný `nginx.conf` a spustí `doctor --bez-dockeru`.
- [`_priprav`](#symbol-efead96de6c80bbf) — Provede `install` se zkušebním e-mailem a doménou a zahodí jeho výstup.
- [`test_vzor_s_prepsanou_domenou_bez_chyby_2026_11_05`](#symbol-5144201fed553c84) — Postup kroku 3 README: ve vzoru se přepíšou jen direktivy, komentář se zástupnou doménou zůstane a `doctor` nesmí hlásit chybu.
- [`test_komentar_za_direktivou_se_nepocita_2026_11_05`](#symbol-4940f545d4ff7820) — Hlídá, že zástupná doména v komentáři za direktivou na stejném řádku se nepočítá.
- [`test_zastupna_domena_v_direktive_je_dal_chyba_s_radkem_2026_11_05`](#symbol-ed329ce5f0402351) — Hlídá, že zástupná doména ve skutečné direktivě zůstává chybou a `doctor` uvede řádek.
- [`test_mriz_v_uvozovkach_neni_komentar_2026_11_05`](#symbol-b77cb6e22d207c33) — Hlídá, že znak `#` uvnitř uvozovek nezačíná komentář.

**`deploy/tests/test_k7_37_zaloha_dat_pres_kontejner_2026_11_05.py`**

- [`_krok_10`](#symbol-d413ac7ff7524036) — Vyřízne z `deploy/README.md` text kroku 10 (záloha).
- [`test_krok_10_bali_data_pres_kontejner_2026_11_05`](#symbol-27c61f657450fbee) — Hlídá, že krok 10 obsahuje příkaz, který balí `/app/data` uvnitř kontejneru backendu.
- [`test_krok_10_kontrola_zalohy_dat_2026_11_05`](#symbol-b0e409b2ee68579d) — Hlídá, že krok 10 obsahuje kontrolu archivu dat.
- [`test_krok_10_vysvetli_proc_ne_tar_z_hostitele_2026_11_05`](#symbol-3f7c4bcb860aa4b6) — Hlídá, že krok 10 vysvětluje chybu `Permission denied` a že žádný příkaz nebalí `data/` přímo z hostitele.

**`deploy/tests/test_k7_38_stehovani_treti_misto_dohledu_2026_11_05.py`**

- [`_bash`](#symbol-41bf5abcab1cebee) — Najde interpret bash pro spuštění shellových úryvků, a když žádný není, test výslovně shodí.
- [`_blok`](#symbol-11ee936d910f3eb3) — Vyřízne ze `spolecne.sh` blok, který určuje složku tajemství dohledu.
- [`_spust`](#symbol-1d50935caab1701a) — Spustí blok `_blok` v bash s připravenými složkami a vrátí zvolenou složku, počet nalezených míst a kořen.
- [`test_relativni_cesta_z_env_od_slozky_compose_2026_11_05`](#symbol-84bc3933303fd172) — Relativní cesta v `.env` se bere od složky souboru compose.
- [`test_absolutni_cesta_v_uvozovkach_2026_11_05`](#symbol-b0d54b61b5c01703) — Absolutní cesta v uvozovkách se použije beze změny.
- [`test_promenna_prostredi_ma_prednost_pred_env_2026_11_05`](#symbol-ed02ba5e88708b43) — Proměnná prostředí `GB_DOHLED_SECRETS` má přednost před hodnotou v `.env`.
- [`test_treti_misto_ma_prednost_a_vic_mist_se_hlasi_2026_11_05`](#symbol-5517dd80797361ae) — Třetí místo (`GB_DOHLED_SECRETS`) má přednost před výchozím a víc nalezených míst se započte.
- [`test_compose_bez_env_file_cte_env_vedle_compose_2026_11_05`](#symbol-fa1ac80682b63cc7) — Když compose nemá `--env-file` (`GB_COMPOSE_ENV` = „-“), čte se `.env` vedle souboru compose.
- [`test_stejna_slozka_jako_vychozi_se_nepocita_dvakrat_2026_11_05`](#symbol-5dd9bf1c412dbf13) — Když `GB_DOHLED_SECRETS` ukazuje na výchozí `deploy/dohled-secrets`, počítá se jedno místo.
- [`test_bez_gb_dohled_secrets_beze_zmeny_k7_20_2026_11_05`](#symbol-4b68d7382ea88ca4) — Bez `GB_DOHLED_SECRETS` zůstává chování K7-20 (dvě výchozí místa).
- [`test_zabal_pouziva_pocet_a_zminuje_treti_misto_2026_11_05`](#symbol-84ff694e55d15545) — Hlídá, že `zabal.sh` používá počet míst a hláška o nenalezených tajemstvích zmiňuje `GB_DOHLED_SECRETS`.

**`deploy/tests/test_k7_39_dockerfile_vrstvy_2026_11_05.py`**

- [`_produkce`](#symbol-022d526ae9a18816) — Vrátí řádky produkční fáze Dockerfile bez komentářů a se spojenými pokračováními.
- [`_index`](#symbol-7c5843be55fde48f) — Najde index prvního řádku odpovídajícího vzoru.
- [`test_apt_get_pred_kodem_backendu_2026_11_05`](#symbol-01cfeffc032975d1) — Hlídá, že `RUN apt-get update` je před kopírováním kódu backendu a knihoven z fáze `deps`.
- [`test_uzivatel_vznika_pred_apt_get_jako_drive_2026_11_05`](#symbol-08680543de44426a) — Hlídá, že systémový uživatel `glucobite` vzniká před `apt-get`, aby se jeho UID neposunulo (data na serveru mu patří).
- [`test_obsah_obrazu_beze_zmeny_2026_11_05`](#symbol-13885acf7d58ce69) — Hlídá, že změna pořadí nezměnila obsah obrazu.

## `deploy/tests/test_a8_stehovani_bez_terminalu_2026_11_05.py`

RUN8 A8 (5. 11. 2026, nález ze Zkušebny): stěhování spuštěné bez terminálu (`docker exec` bez `-t`, cron, ssh bez `-t`) nesmí spadnout. Test `[ -r /dev/tty ]` je pravdivý i tehdy, když terminál otevřít nejde, a `over.sh` proto v kroku K6 padal pod `set -e`. Po opravě se terminál zkouší skutečným otevřením ve funkci `ma_terminal` ve `spolecne.sh`; K6 se bez terminálu přeskočí s POZOR a heslo balíku skončí srozumitelným STOP.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `ST` (ř. 23): složka `deploy/stehovani/` odvozená od umístění testu.

<a id="symbol-619ef4c210b6755c"></a>

### `_bash`

`SYMBOL-619ef4c210b6755c` · zdrojové řádky 26–35 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _bash() -> str:
```

**Účel:** Najde interpret bash pro spuštění shellových úryvků, a když žádný není, test výslovně shodí.

**Vstupy a předpoklady:** `PATH` (umístění `git` a `bash`).

**Výstup:** Cesta k bash jako řetězec.

**Postup a rozhodování:** Když je k dispozici `git`, zkusí `bin/bash.exe` a `usr/bin/bash.exe` dvě úrovně nad ním (Git pro Windows). Jinak vezme `bash` z `PATH`, pokud neleží ve složce `system32` (tam je bash z WSL). Jinak `pytest.fail` s hláškou, že se test nesmí tiše přeskočit.

**Vedlejší účinky:** Žádné; jen hledání v souborovém systému.

**Chyby a meze:** Úmyslně selže místo přeskočení, takže stroj bez bash test neprojde.

**Volající a návaznosti:** Volají ji `test_ma_terminal_bez_terminalu_vrati_nepravdu_2026_11_05`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `6d684c09e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 26–35 (spojených znakem LF, bez dekorátorů): `03937b1dc432614656fbe1b09935430b79dc1a53d781f3166918ae756c887e12`.

<a id="symbol-fcad7b226ab6d566"></a>

### `test_terminal_se_nezjistuje_jen_pravy_souboru_2026_11_05`

`SYMBOL-fcad7b226ab6d566` · zdrojové řádky 38–41 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_terminal_se_nezjistuje_jen_pravy_souboru_2026_11_05():
```

**Účel:** Hlídá, že žádný skript stěhování nezjišťuje terminál jen podle práv souboru `/dev/tty`.

**Vstupy a předpoklady:** Texty `over.sh`, `spolecne.sh`, `zabal.sh` a `rozbal.sh`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro každý skript hledá regulárním výrazem tvar `[ -r /dev/tty ]` (s libovolnými mezerami); výskyt shodí test s názvem skriptu.

**Vedlejší účinky:** Jen čtení souborů.

**Chyby a meze:** Jiné nespolehlivé zápisy (například `test -r /dev/tty`) nehledá.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `6d684c09e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 38–41 (spojených znakem LF, bez dekorátorů): `8726e46dbe8a5951a0136422f03d037a98310cfbfee2dbeb0276b96022ec483b`.

<a id="symbol-af363eeee8876891"></a>

### `test_over_a_heslo_pouzivaji_ma_terminal_2026_11_05`

`SYMBOL-af363eeee8876891` · zdrojové řádky 44–49 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_over_a_heslo_pouzivaji_ma_terminal_2026_11_05():
```

**Účel:** Hlídá, že `spolecne.sh` definuje `ma_terminal` a že ji používá načítání hesla i krok K6 v `over.sh`.

**Vstupy a předpoklady:** Texty `spolecne.sh` a `over.sh`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Najde řádek začínající `ma_terminal() {`; z těla funkce `nacti_heslo` (do první řádky `}` na začátku) vyžaduje `ma_terminal ||`; v `over.sh` vyžaduje `elif ma_terminal; then`.

**Vedlejší účinky:** Jen čtení souborů.

**Chyby a meze:** Textová kontrola: chování funkcí neověřuje. Chybějící `nacti_heslo() {` skončí `IndexError` místo srozumitelné aserce.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `6d684c09e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 44–49 (spojených znakem LF, bez dekorátorů): `a0330169de939258d13cf227822f2a7b9135e3d2b37b7aff7a9e3f18993d4b28`.

<a id="symbol-92399f00ed0264d8"></a>

### `test_ma_terminal_bez_terminalu_vrati_nepravdu_2026_11_05`

`SYMBOL-92399f00ed0264d8` · zdrojové řádky 52–63 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_ma_terminal_bez_terminalu_vrati_nepravdu_2026_11_05():
```

**Účel:** Spustí funkci `ma_terminal` bez terminálu a kontroluje, že nespadne.

**Vstupy a předpoklady:** Text funkce `ma_terminal` ze `spolecne.sh`, interpret z `_bash`, případně `setsid`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Vyřízne tělo funkce, připojí `if ma_terminal; then echo ano; else echo ne; fi` a spustí bash se standardním vstupem z `DEVNULL` (na Linuxu přes `setsid`, který odpojí řídicí terminál). Očekává návratový kód 0, výstup „ne“ nebo „ano“ a v chybovém výstupu žádné „No such device“.

**Vedlejší účinky:** Spustí podproces bash.

**Chyby a meze:** Název slibuje „vrátí nepravdu“, ale aserce přijme i „ano“ (komentář v kódu: funkce nikdy nespadne). Test tedy hlídá jen to, že funkce nespadne, ne že bez terminálu vrátí nepravdu (FIND-D3-2700).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `6d684c09e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 52–63 (spojených znakem LF, bez dekorátorů): `1736389162d5e0870a7194c6cb563b3c32bbadece58b0644da0a31bbfd920925`.

## `deploy/tests/test_deploy_cli_2026_11_04.py`

N8 a N9 (Run7, 4. 11. 2026): pomocník `deploy/glucobite.py` a vzor compose. Modelová situace: cizí člověk staví server podle `deploy/README.md`. `install` nesmí vypsat tajemství ani podruhé přepsat `.env` (nové šifrovací klíče by znečitelnily data), `doctor` musí u každé chyby říct proč a vzor compose nesmí připojovat `../nginx/…`, která v čistém klonu neexistuje. Testy používají jen standardní knihovnu a pytest a běží ve vývojovém repozitáři i ve veřejném exportu. Zkušební e-mail a doména v testech jsou vymyšlené a stránka je neuvádí.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_DEPLOY` (ř. 24): složka `deploy/` odvozená od umístění testu.
- `_REPO` (ř. 25): kořen repozitáře (nadřazená složka `deploy/`).

**Anonymní funkce** (`lambda`, bez samostatné identity; popisuje je karta vlastníka): ř. 131 v `test_dohled_klic_zapise_bez_vypisu_a_neprepise_2026_11_04`, ř. 152 v `test_r8_a1_dohled_klic_chown_oserror_bez_tracebacku_2026_11_06`, ř. 153 v `test_r8_a1_dohled_klic_chown_oserror_bez_tracebacku_2026_11_06`.

<a id="symbol-fdb62fa4ba6bcec3"></a>

### `_cli`

`SYMBOL-fdb62fa4ba6bcec3` · zdrojové řádky 28–32 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _cli():
```

**Účel:** Načte `deploy/glucobite.py` jako samostatný modul pro test.

**Vstupy a předpoklady:** Soubor `glucobite.py` ve složce `_DEPLOY`.

**Výstup:** Nově vykonaný modul pomocníka pod jménem `glucobite_cli`.

**Postup a rozhodování:** `importlib.util.spec_from_file_location`, `module_from_spec` a `exec_module`; každé volání vytvoří čerstvou kopii modulu, takže úpravy přes `monkeypatch` se mezi testy nepřenášejí.

**Vedlejší účinky:** Vykoná kód modulu na úrovni souboru (konstanty a definice); příkazy pomocníka nespouští.

**Chyby a meze:** Chyba syntaxe nebo importu v `glucobite.py` se projeví výjimkou v testu.

**Volající a návaznosti:** Volají ji `test_install_vyrobi_env_bez_zastupnych_hodnot_2026_11_04`, `test_install_nikdy_nevypise_tajemstvi_2026_11_04`, `test_install_nikdy_neprepise_existujici_env_2026_11_04`, `test_install_odmitne_zastupnou_domenu_2026_11_04`, `test_doctor_na_prazdnem_stroji_rekne_proc_2026_11_04`, `test_doctor_po_instalaci_bez_chyb_a_bez_hodnot_2026_11_04`, `test_doctor_pozna_nesouhlas_hesla_databaze_2026_11_04`, `test_dohled_klic_zapise_bez_vypisu_a_neprepise_2026_11_04`, `test_r8_a1_dohled_klic_chown_oserror_bez_tracebacku_2026_11_06`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 28–32 (spojených znakem LF, bez dekorátorů): `6c534e0013718289c5a20087dfe265e2becf7f6ee7ca2b8edc95fd0e670a6947`.

<a id="symbol-f550c713fb7f176c"></a>

### `koren`

`SYMBOL-f550c713fb7f176c` · zdrojové řádky 36–38 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.fixture` (ř. 35).

```python
def koren(tmp_path: Path) -> Path:
```

**Účel:** Fixture: dočasný kořen „repozitáře“ se vzorem `.env.example`.

**Vstupy a předpoklady:** Vestavěná fixture `tmp_path`; soubor `.env.example` v kořeni repozitáře.

**Výstup:** Cesta k dočasné složce.

**Postup a rozhodování:** Zkopíruje `.env.example` z repozitáře do `tmp_path` a vrátí `tmp_path`.

**Vedlejší účinky:** Zápis jen do dočasné složky pytestu.

**Chyby a meze:** Bez `.env.example` v kořeni (výřez repozitáře) skončí `FileNotFoundError`.

**Volající a návaznosti:** Pytest jako fixture pro `test_install_vyrobi_env_bez_zastupnych_hodnot_2026_11_04`, `test_install_nikdy_nevypise_tajemstvi_2026_11_04`, `test_install_nikdy_neprepise_existujici_env_2026_11_04`, `test_install_odmitne_zastupnou_domenu_2026_11_04`, `test_doctor_po_instalaci_bez_chyb_a_bez_hodnot_2026_11_04`, `test_doctor_pozna_nesouhlas_hesla_databaze_2026_11_04`, `test_dohled_klic_zapise_bez_vypisu_a_neprepise_2026_11_04`, `test_r8_a1_dohled_klic_chown_oserror_bez_tracebacku_2026_11_06`.

**Životní cyklus:** Fixture s rozsahem funkce: nová pro každý test, který ji žádá. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 36–38 (spojených znakem LF, bez dekorátorů): `c461d7b0d53632261172b5b8dbfbd4d7be194c4f2ea4ab4552d8707e7c3e3b22`.

<a id="symbol-8018986012ea1fdb"></a>

### `_install`

`SYMBOL-8018986012ea1fdb` · zdrojové řádky 41–44 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _install(cli, koren: Path, capsys) -> tuple[int, str]:
```

**Účel:** Zavolá `install` se zkušebním e-mailem správce a zkušební doménou a vrátí kód a výstup.

**Vstupy a předpoklady:** Načtený modul `cli`, dočasný kořen a fixture `capsys`.

**Výstup:** Dvojice (návratový kód, zachycený standardní výstup).

**Postup a rozhodování:** `cli.main` s přepínači `--koren`, `install`, `--admin-email` a `--domena`; výstup přečte přes `capsys.readouterr()`.

**Vedlejší účinky:** `install` zapíše `.env` do dočasného kořene.

**Chyby a meze:** Návratový kód nekontroluje; to dělají volající testy.

**Volající a návaznosti:** Volají ji `test_install_vyrobi_env_bez_zastupnych_hodnot_2026_11_04`, `test_install_nikdy_nevypise_tajemstvi_2026_11_04`, `test_install_nikdy_neprepise_existujici_env_2026_11_04`, `test_doctor_po_instalaci_bez_chyb_a_bez_hodnot_2026_11_04`, `test_doctor_pozna_nesouhlas_hesla_databaze_2026_11_04`, `test_dohled_klic_zapise_bez_vypisu_a_neprepise_2026_11_04`, `test_r8_a1_dohled_klic_chown_oserror_bez_tracebacku_2026_11_06`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 41–44 (spojených znakem LF, bez dekorátorů): `7ab2261547033dd264e274748343ef53897f17768c480a2955f27c7c517a3c74`.

<a id="symbol-1201dc693da8af20"></a>

### `test_install_vyrobi_env_bez_zastupnych_hodnot_2026_11_04`

`SYMBOL-1201dc693da8af20` · zdrojové řádky 47–60 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_install_vyrobi_env_bez_zastupnych_hodnot_2026_11_04(koren, capsys):
```

**Účel:** Hlídá, že `install` vyrobí `.env` bez zástupných hodnot a se silnými tajemstvími.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Po `install` (kód 0) načte `.env` přes `nacti_env`. Žádná hodnota nesmí obsahovat `CHANGE_ME`. Heslo v `DATABASE_URL` se musí rovnat `DB_PASSWORD` a mít aspoň 32 znaků, oba šifrovací klíče musí po dekódování base64 mít 32 bajtů, `ADMIN_PASSWORD` je prázdné, `FIRST_ADMIN_EMAIL` a `PUBLIC_BASE_URL` odpovídají zadání (adresa začíná `https://`) a `JWT_SECRET_KEY` má aspoň 64 znaků.

**Vedlejší účinky:** Zápis jen do dočasné složky.

**Chyby a meze:** Ostatní tajemství (`STATUS_API_KEY`, `ADMIN_DASHBOARD_SERVICE_KEY`) kontroluje jen nepřímo přes absenci `CHANGE_ME`.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 47–60 (spojených znakem LF, bez dekorátorů): `b4c1de875b0bd6826f0f17768ef6a10a58abd2b2c9a4d5e6670c6462ddf8cef5`.

<a id="symbol-f340eadeb95fc360"></a>

### `test_install_nikdy_nevypise_tajemstvi_2026_11_04`

`SYMBOL-f340eadeb95fc360` · zdrojové řádky 63–69 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_install_nikdy_nevypise_tajemstvi_2026_11_04(koren, capsys):
```

**Účel:** Hlídá, že `install` nevypíše žádné vygenerované tajemství.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro šest klíčů (`DB_PASSWORD`, `JWT_SECRET_KEY`, `STATUS_API_KEY`, `ADMIN_DASHBOARD_SERVICE_KEY` a oba šifrovací klíče) ověří, že hodnota není prázdná a nevyskytuje se ve výstupu `install`.

**Vedlejší účinky:** Zápis jen do dočasné složky.

**Chyby a meze:** Kontroluje jen standardní výstup, ne chybový.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 63–69 (spojených znakem LF, bez dekorátorů): `1faca40a1b4572a8b4a28e4d4d39a3ef828f3bb47f32a560f788f1d5fd12f576`.

<a id="symbol-4399774a9b09288b"></a>

### `test_install_nikdy_neprepise_existujici_env_2026_11_04`

`SYMBOL-4399774a9b09288b` · zdrojové řádky 72–78 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_install_nikdy_neprepise_existujici_env_2026_11_04(koren, capsys):
```

**Účel:** Hlídá, že druhé `install` existující `.env` nepřepíše.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Po prvním `install` uloží bajty `.env`. Druhé volání musí vrátit 2, výstup musí obsahovat „STOP“ a „sifrovaci“ a `.env` musí zůstat bajtově stejný.

**Vedlejší účinky:** Zápis jen do dočasné složky.

**Chyby a meze:** —

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 72–78 (spojených znakem LF, bez dekorátorů): `4caa350f0121565b4c6681df063f22b056fb6c6bfb653a04c010ea43eb54a44d`.

<a id="symbol-5a79897acbd24aac"></a>

### `test_install_odmitne_zastupnou_domenu_2026_11_04`

`SYMBOL-5a79897acbd24aac` · zdrojové řádky 82–84 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 81).

```python
def test_install_odmitne_zastupnou_domenu_2026_11_04(koren, capsys, domena):
```

**Účel:** Hlídá, že `install` odmítne prázdnou nebo zástupnou doménu ze vzorů.

**Vstupy a předpoklady:** Parametr `domena`: prázdný řetězec, zástupná doména a táž doména jako adresa s `https://` a lomítkem.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** `main` s `install` a danou doménou musí vrátit 2 a `.env` nesmí vzniknout.

**Vedlejší účinky:** Žádné mimo dočasnou složku.

**Chyby a meze:** Text hlášky nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`; parametry `domena` z dekorátoru.

**Životní cyklus:** 3 případy parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 82–84 (spojených znakem LF, bez dekorátorů): `1c61419631121263c2f85ac2fe9580b0e034e791042afdc22cd1644bf1bf3332`.

<a id="symbol-00809486e6df7bf7"></a>

### `test_doctor_na_prazdnem_stroji_rekne_proc_2026_11_04`

`SYMBOL-00809486e6df7bf7` · zdrojové řádky 87–97 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_doctor_na_prazdnem_stroji_rekne_proc_2026_11_04(tmp_path, capsys):
```

**Účel:** Hlídá, že `doctor` na prázdném stroji hlásí chyby a u každé uvede důvod.

**Vstupy a předpoklady:** Prázdná dočasná složka, `capsys`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** `doctor --bez-dockeru` musí vrátit 1 a vypsat aspoň jeden řádek začínající „CHYBA“; za každým takovým řádkem musí následovat řádek začínající „proc:“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Řádek „CHYBA“ na úplném konci výstupu by skončil `IndexError` místo aserce.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`, `capsys`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 87–97 (spojených znakem LF, bez dekorátorů): `163bfee01974f06cec8fb6c21cf35cac0f9a33b0a9d8dfd5157b5119d049e569`.

<a id="symbol-895ad81b3b6d74c0"></a>

### `test_doctor_po_instalaci_bez_chyb_a_bez_hodnot_2026_11_04`

`SYMBOL-895ad81b3b6d74c0` · zdrojové řádky 100–114 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_doctor_po_instalaci_bez_chyb_a_bez_hodnot_2026_11_04(koren, capsys):
```

**Účel:** Hlídá, že po `install` a připravených souborech projde `doctor` bez chyb a bez výpisu tajemství.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Po `install` vytvoří ve `deploy/` zástupné `docker-compose.yml`, `nginx.conf` s vlastní doménou, `nginx/security_headers.conf` a `nginx/public/reset-password.html`. `doctor --bez-dockeru` musí vrátit 0 a ve výstupu nesmí být `DB_PASSWORD`, `JWT_SECRET_KEY` ani klíč přihlášení.

**Vedlejší účinky:** Zápis jen do dočasné složky.

**Chyby a meze:** Bez Dockeru se kontroly kontejnerů neprovádějí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 100–114 (spojených znakem LF, bez dekorátorů): `641078046ebde202fc9f54c714b13fa9195bda0521e5ba1e3509f08a70125d0e`.

<a id="symbol-17c14819473fbfea"></a>

### `test_doctor_pozna_nesouhlas_hesla_databaze_2026_11_04`

`SYMBOL-17c14819473fbfea` · zdrojové řádky 117–125 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_doctor_pozna_nesouhlas_hesla_databaze_2026_11_04(koren, capsys):
```

**Účel:** Hlídá, že `doctor` pozná rozdílné heslo v `DB_PASSWORD` a v `DATABASE_URL` a heslo nevypíše.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Po `install` přepíše řádek `DB_PASSWORD` na 32 znaků „a“. Výstup `doctor --bez-dockeru` musí obsahovat „DATABASE_URL se neshoduje“ a nesmí obsahovat nové heslo.

**Vedlejší účinky:** Zápis jen do dočasné složky.

**Chyby a meze:** Návratový kód `doctor` nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 117–125 (spojených znakem LF, bez dekorátorů): `98bb99bb2cdf91bd9ee14d45b334b4c9afc45b34dbe0ea79ae501bb663df73f8`.

<a id="symbol-2ab4b599e540e9cf"></a>

### `test_dohled_klic_zapise_bez_vypisu_a_neprepise_2026_11_04`

`SYMBOL-2ab4b599e540e9cf` · zdrojové řádky 128–138 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_klic_zapise_bez_vypisu_a_neprepise_2026_11_04(koren, capsys, monkeypatch):
```

**Účel:** Hlídá, že `dohled-klic` zapíše klíč dohledu do souboru, nevypíše ho a podruhé ho nepřepíše.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`, `monkeypatch`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Anonymní funkce (ř. 131) nahradí `_chown`, aby se na Linuxu bez roota nevolalo skutečné `sudo chown` (R8-A1). Po `install` vrátí `dohled-klic` 0; obsah `deploy/dohled-secrets/service-key` (bez bílých znaků) se musí rovnat `ADMIN_DASHBOARD_SERVICE_KEY` z `.env` a klíč nesmí být ve výstupu. Druhé volání musí vrátit 2.

**Vedlejší účinky:** Zápis jen do dočasné složky.

**Chyby a meze:** Práva souboru tento test neřeší (viz testy K7-35).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`, `monkeypatch`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `784919a35`, `ae2a0fd9a` (git blame). Všechny jsou předky revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 128–138 (spojených znakem LF, bez dekorátorů): `e5182d2811f07eaf27f0c682c6a62de4b062a676452876b87217b3058b35f249`.

<a id="symbol-a91392cea50d72a5"></a>

### `test_r8_a1_dohled_klic_chown_oserror_bez_tracebacku_2026_11_06`

`SYMBOL-a91392cea50d72a5` · zdrojové řádky 142–159 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 141).

```python
def test_r8_a1_dohled_klic_chown_oserror_bez_tracebacku_2026_11_06(koren, capsys, monkeypatch, cislo):
```

**Účel:** R8-A1: hlídá, že obecná chyba `os.chown` (ne jen `PermissionError`) po zapsání klíče nevyvolá výpis výjimky.

**Vstupy a předpoklady:** Parametr `cislo`: 22 (`EINVAL`, rootless kontejner nebo LXC) a 30 (`EROFS`); fixture `koren`, `capsys`, `monkeypatch`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Po `install` nahradí `_chown` vnořenou funkcí, která vyhodí `OSError` s daným číslem, nastaví `JE_POSIX` na True, anonymní funkcí (ř. 152) vrací skupinu hostitele 1000 a druhou anonymní funkcí (ř. 153) při volání `shutil.which` test shodí (sudo se nesmí volat). `dohled-klic` musí vrátit 3, výstup musí obsahovat „POZOR“ a ruční příkaz `sudo chown 10001` a nesmí obsahovat klíč.

**Vedlejší účinky:** Zápis jen do dočasné složky.

**Chyby a meze:** Že se sudo nezkouší, plyne z toho, že chyba není `PermissionError`; test to hlídá jen přes `which`.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`, `monkeypatch`; parametry `cislo` z dekorátoru.

**Životní cyklus:** 2 případy parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `784919a35` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 142–159 (spojených znakem LF, bez dekorátorů): `b8a3a353f6732bd0265b6ee9ce0af08da08f57d4d353d80e19f9d71cf2e0e38c`.

<a id="symbol-aac19797f49724ca"></a>

### `test_r8_a1_dohled_klic_chown_oserror_bez_tracebacku_2026_11_06._chown`

`SYMBOL-aac19797f49724ca` · zdrojové řádky 147–148 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _chown(*a, **k):
```

**Účel:** Náhrada `_chown`, která vždy vyhodí `OSError` s číslem z parametru testu.

**Vstupy a předpoklady:** Libovolné argumenty (ignoruje je); `cislo` z obklopujícího testu.

**Výstup:** Nevrací; vždy výjimka.

**Postup a rozhodování:** `raise OSError(cislo, …)` s textem napodobené chyby.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** —

**Volající a návaznosti:** Jen uvnitř `test_r8_a1_dohled_klic_chown_oserror_bez_tracebacku_2026_11_06`; přes `monkeypatch.setattr` nahradí `_chown` modulu.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `784919a35` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 147–148 (spojených znakem LF, bez dekorátorů): `394185095730ed828c5d0f6721d05dc7cae0b29e34c7c6c83235bc578caa2363`.

<a id="symbol-c0b9563cc616961e"></a>

### `_compose`

`SYMBOL-c0b9563cc616961e` · zdrojové řádky 163–164 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _compose() -> str:
```

**Účel:** Vrátí text vzoru `deploy/docker-compose.example.yml`.

**Vstupy a předpoklady:** Soubor vzoru ve složce `_DEPLOY`.

**Výstup:** Text souboru.

**Postup a rozhodování:** Jedno čtení v UTF-8.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Chybějící vzor skončí `FileNotFoundError`.

**Volající a návaznosti:** Volají ji `test_compose_nemountuje_cesty_mimo_verejny_strom_2026_11_04`, `test_compose_dohled_jen_profil_a_jen_loopback_2026_11_04`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 163–164 (spojených znakem LF, bez dekorátorů): `82cafef968e5cb9e940e48ba1e7ec701ce7d61af26a8cb9e86e8ca82dba6b36f`.

<a id="symbol-8213e0265bd2ff4d"></a>

### `test_compose_nemountuje_cesty_mimo_verejny_strom_2026_11_04`

`SYMBOL-8213e0265bd2ff4d` · zdrojové řádky 167–174 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_compose_nemountuje_cesty_mimo_verejny_strom_2026_11_04():
```

**Účel:** N9: hlídá, že vzor compose nepřipojuje cesty `../nginx…` a že připojené soubory `./nginx/…` existují.

**Vstupy a předpoklady:** Text vzoru compose; složky `deploy/` a kořen repozitáře.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Najde zdroje všech řádků připojení (`- zdroj:/…`); žádný nesmí začínat `../nginx`. Pro každé `./nginx/…` musí soubor existovat ve `deploy/` (veřejné rozložení) nebo v kořeni repozitáře (vývojové repo, export ho přemapuje).

**Vedlejší účinky:** Jen čtení souborů.

**Chyby a meze:** Pozná jen připojení zapsaná jako položka seznamu na samostatném řádku.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 167–174 (spojených znakem LF, bez dekorátorů): `da6ac2ddaaa870e6364e5a0af058b35244260427de3c3db0c07d00aff2588b60`.

<a id="symbol-56584eb80a6564e8"></a>

### `test_compose_dohled_jen_profil_a_jen_loopback_2026_11_04`

`SYMBOL-56584eb80a6564e8` · zdrojové řádky 177–182 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_compose_dohled_jen_profil_a_jen_loopback_2026_11_04():
```

**Účel:** Hlídá, že služba dohledu ve vzoru compose běží jen v profilu `dohled`, port zveřejňuje jen na smyčce a je zpevněná.

**Vstupy a předpoklady:** Text vzoru compose.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Vyřízne blok od `dohled:` po `volumes:` a vyžaduje `profiles: [dohled]`, přesný řetězec zveřejnění portu na adrese smyčky, `read_only: true` a `cap_drop: [ALL]`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Textová kontrola pevných řetězců; jinak zapsaný ekvivalent by neprošel.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 177–182 (spojených znakem LF, bez dekorátorů): `788b11f9160d078d81618e41fa40b8ef8a797abc57df2b80ccb3dd2b7b9d69bb`.

<a id="symbol-fb8815c968d0fcb6"></a>

### `test_assetlinks_vzor_je_platny_json_se_zastupnym_otiskem_2026_11_04`

`SYMBOL-fb8815c968d0fcb6` · zdrojové řádky 185–192 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_assetlinks_vzor_je_platny_json_se_zastupnym_otiskem_2026_11_04():
```

**Účel:** Hlídá, že vzor `assetlinks.json.template` je platný JSON se zástupným otiskem a s ID vlastního sestavení.

**Vstupy a předpoklady:** Soubor `deploy/assetlinks.json.template`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Načte JSON; seznam `sha256_cert_fingerprints` první položky musí být neprázdný a každý otisk musí obsahovat `CHANGE_ME`. Podle RUN9-APP-ID (varianta D) nesmí `package_name` být ID autorovy aplikace a musí začínat předponou ID vlastního sestavení.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** —

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `ae2a0fd9a`, `c70d863a0` (git blame). Všechny jsou předky revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 185–192 (spojených znakem LF, bez dekorátorů): `fa2b861f18579493db1497f0a5f0713367e944694e0fb9b28c6fa83d8a18cce1`.

## `deploy/tests/test_k7_35_dohled_klic_prava_kontejneru_2026_11_05.py`

K7-35 (RUN8, 5. 11. 2026): klíč dohledu musí umět přečíst kontejner dohledu (UID 10001). Na zkoušce s Raspberry Pi zapsal `dohled-klic` soubor `service-key` s právy 600 pro uživatele hostitele, dohled ho nepřečetl a `doctor` padal na `PermissionError`. Testy hlídají opravu: vlastník 10001 a práva 640 (jako root přímo, jinak přes sudo), kód 3 s přesnými ručními příkazy, když to nejde, `doctor` bez pádu a s poznáním nečitelného klíče, `rozbal.sh` a `README-dohled.md`. Linuxové chování (`chown`, `stat`) se simuluje, takže testy běží i na Windows.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_DEPLOY` (ř. 28): složka `deploy/` odvozená od umístění testu.
- `_REPO` (ř. 29): kořen repozitáře (nadřazená složka `deploy/`).

**Anonymní funkce** (`lambda`, bez samostatné identity; popisuje je karta vlastníka): ř. 80 v `_linux`, ř. 81 v `_linux`, ř. 152 v `test_doctor_pozna_ze_kontejner_klic_neprecte_2026_11_05`.

<a id="symbol-4e4b29a182ebbca2"></a>

### `_cli`

`SYMBOL-4e4b29a182ebbca2` · zdrojové řádky 32–36 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _cli():
```

**Účel:** Načte `deploy/glucobite.py` jako samostatný modul pro test.

**Vstupy a předpoklady:** Soubor `glucobite.py` ve složce `_DEPLOY`.

**Výstup:** Nově vykonaný modul pomocníka pod jménem `glucobite_cli_k7_35`.

**Postup a rozhodování:** `importlib.util.spec_from_file_location`, `module_from_spec` a `exec_module`; každé volání vytvoří čerstvou kopii modulu, takže úpravy přes `monkeypatch` se mezi testy nepřenášejí.

**Vedlejší účinky:** Vykoná kód modulu na úrovni souboru (konstanty a definice); příkazy pomocníka nespouští.

**Chyby a meze:** Chyba syntaxe nebo importu v `glucobite.py` se projeví výjimkou v testu.

**Volající a návaznosti:** Volají ji `test_kontejner_precte_2026_11_05`, `test_dohled_klic_jako_root_nastavi_vlastnika_10001_2026_11_05`, `test_dohled_klic_bez_roota_pouzije_sudo_2026_11_05`, `test_dohled_klic_kdyz_to_nejde_nehlasi_ok_2026_11_05`, `test_doctor_nespadne_na_permission_error_2026_11_05`, `test_doctor_pozna_ze_kontejner_klic_neprecte_2026_11_05`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 32–36 (spojených znakem LF, bez dekorátorů): `1c0cbd217ecd829a6d8d5423984a6ae6281758c64199a41eda7c955b70664ebf`.

<a id="symbol-e5cab0ae2947115e"></a>

### `koren`

`SYMBOL-e5cab0ae2947115e` · zdrojové řádky 40–42 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.fixture` (ř. 39).

```python
def koren(tmp_path: Path) -> Path:
```

**Účel:** Fixture: dočasný kořen „repozitáře“ se vzorem `.env.example`.

**Vstupy a předpoklady:** Vestavěná fixture `tmp_path`; soubor `.env.example` v kořeni repozitáře.

**Výstup:** Cesta k dočasné složce.

**Postup a rozhodování:** Zkopíruje `.env.example` z repozitáře do `tmp_path` a vrátí `tmp_path`.

**Vedlejší účinky:** Zápis jen do dočasné složky pytestu.

**Chyby a meze:** Bez `.env.example` v kořeni (výřez repozitáře) skončí `FileNotFoundError`.

**Volající a návaznosti:** Pytest jako fixture pro `test_dohled_klic_jako_root_nastavi_vlastnika_10001_2026_11_05`, `test_dohled_klic_bez_roota_pouzije_sudo_2026_11_05`, `test_dohled_klic_kdyz_to_nejde_nehlasi_ok_2026_11_05`, `test_doctor_nespadne_na_permission_error_2026_11_05`, `test_doctor_pozna_ze_kontejner_klic_neprecte_2026_11_05`.

**Životní cyklus:** Fixture s rozsahem funkce: nová pro každý test, který ji žádá. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 40–42 (spojených znakem LF, bez dekorátorů): `c461d7b0d53632261172b5b8dbfbd4d7be194c4f2ea4ab4552d8707e7c3e3b22`.

<a id="symbol-d56c8ba30c34d241"></a>

### `_instaluj`

`SYMBOL-d56c8ba30c34d241` · zdrojové řádky 45–49 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _instaluj(cli, koren: Path, capsys) -> str:
```

**Účel:** Provede `install` a vrátí klíč dohledu z nového `.env`.

**Vstupy a předpoklady:** Načtený modul `cli`, dočasný kořen, `capsys`.

**Výstup:** Hodnota `ADMIN_DASHBOARD_SERVICE_KEY`.

**Postup a rozhodování:** `main` s `install`, zkušebním e-mailem a doménou musí vrátit 0; zachycený výstup zahodí a načte `.env` přes `nacti_env`.

**Vedlejší účinky:** Zápis `.env` do dočasné složky.

**Chyby a meze:** Neúspěšný `install` shodí volající test asercí.

**Volající a návaznosti:** Volají ji `test_dohled_klic_jako_root_nastavi_vlastnika_10001_2026_11_05`, `test_dohled_klic_bez_roota_pouzije_sudo_2026_11_05`, `test_dohled_klic_kdyz_to_nejde_nehlasi_ok_2026_11_05`, `test_doctor_nespadne_na_permission_error_2026_11_05`, `test_doctor_pozna_ze_kontejner_klic_neprecte_2026_11_05`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 45–49 (spojených znakem LF, bez dekorátorů): `0595cd77ba513f9ebe7e8c0c1254a160db95102651f7f77e77248943ad58f952`.

<a id="symbol-31c261cbf418d447"></a>

### `test_kontejner_precte_2026_11_05`

`SYMBOL-31c261cbf418d447` · zdrojové řádky 59–60 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 52).

```python
def test_kontejner_precte_2026_11_05(uid, gid, mode, cekam):
```

**Účel:** Ověří rozhodovací tabulku `_kontejner_precte` na pěti kombinacích vlastníka, skupiny a práv.

**Vstupy a předpoklady:** Parametry `uid`, `gid`, `mode`, `cekam`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Očekává False pro stav ze zkoušky (vlastník i skupina hostitel, 600) a pro vlastníka 10001 bez práva čtení (040), True pro vlastníka 10001 s 640, pro skupinu 10001 s 640 a pro 644 (čtení pro všechny).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Testuje jen právo čtení (výchozí `bit`), ne vstup do složky.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); parametry `uid`, `gid`, `mode`, `cekam` z dekorátoru.

**Životní cyklus:** 5 případů parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 59–60 (spojených znakem LF, bez dekorátorů): `85d33ca6b48789261514c8865d008432180e767ad82b59fc1eb25a941ed6f9e6`.

<a id="symbol-eaa2a162b525c063"></a>

### `_linux`

`SYMBOL-eaa2a162b525c063` · zdrojové řádky 63–83 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _linux(cli, monkeypatch, *, chown_chyba: bool, sudo: str | None, sudo_rc: int = 0):
```

**Účel:** Napodobí Linux pro příkaz `dohled-klic`: zaznamená volání `chown` a `sudo` a podle parametrů je nechá uspět nebo selhat.

**Vstupy a předpoklady:** Modul `cli`, `monkeypatch`; klíčové parametry `chown_chyba`, `sudo` (cesta, nebo None) a `sudo_rc`.

**Výstup:** Slovník seznamů volání `chown` a `sudo`.

**Postup a rozhodování:** Nastaví `JE_POSIX` na True, nahradí `_chown` vnořenou funkcí `chown`, anonymní funkcí (ř. 80) vrací skupinu hostitele 1000, anonymní funkcí (ř. 81) vrací pro `shutil.which("sudo")` zadanou cestu a pro ostatní None a `subprocess.run` nahradí vnořenou funkcí `run`.

**Vedlejší účinky:** Úpravy modulu `cli` přes `monkeypatch` (po testu se vrátí).

**Chyby a meze:** —

**Volající a návaznosti:** Volají ji `test_dohled_klic_jako_root_nastavi_vlastnika_10001_2026_11_05`, `test_dohled_klic_bez_roota_pouzije_sudo_2026_11_05`, `test_dohled_klic_kdyz_to_nejde_nehlasi_ok_2026_11_05`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 63–83 (spojených znakem LF, bez dekorátorů): `2b986fbc403572f3b99c26f89402509557c42fd6fd204b57609e570467b8b94e`.

<a id="symbol-7e950aaea6b3a970"></a>

### `_linux.chown`

`SYMBOL-7e950aaea6b3a970` · zdrojové řádky 66–69 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def chown(p, u, g):
```

**Účel:** Náhrada `_chown`: zapíše volání a podle `chown_chyba` vyhodí `PermissionError`.

**Vstupy a předpoklady:** Cesta, UID a GID.

**Výstup:** None, nebo výjimka.

**Postup a rozhodování:** Připojí trojici (cesta jako text, UID, GID) do seznamu `chown`; když je `chown_chyba` pravda, vyhodí `PermissionError(1, …)`.

**Vedlejší účinky:** Zápis do slovníku volání.

**Chyby a meze:** —

**Volající a návaznosti:** Jen uvnitř `_linux`; nahradí `_chown` modulu.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 66–69 (spojených znakem LF, bez dekorátorů): `a042d93ce0a8bbcf0d4b86e5162408183144a729ed964cdf93b1fed876bae33d`.

<a id="symbol-51077656187959e6"></a>

### `_linux.run`

`SYMBOL-51077656187959e6` · zdrojové řádky 71–76 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def run(args, **kw):
```

**Účel:** Náhrada `subprocess.run`: zapíše argumenty a vrátí objekt se zadaným návratovým kódem.

**Vstupy a předpoklady:** Seznam argumentů a libovolné klíčové argumenty.

**Výstup:** Instance vnořené třídy `R` s `returncode = sudo_rc`.

**Postup a rozhodování:** Připojí kopii argumentů do seznamu `sudo` a vrátí `R()`.

**Vedlejší účinky:** Zápis do slovníku volání; nic se nespouští.

**Chyby a meze:** —

**Volající a návaznosti:** Jen uvnitř `_linux`; nahradí `subprocess.run` modulu.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 71–76 (spojených znakem LF, bez dekorátorů): `d88f90872c87e49016698f028d71d9ee1f23f5db6131259104067733815fa0bd`.

<a id="symbol-c8376bfc6cc2586e"></a>

### `_linux.run.R`

`SYMBOL-c8376bfc6cc2586e` · zdrojové řádky 74–75 · stav **NEPROVEDENO** · nová deterministická identita.

```python
class R:
```

**Účel:** Minimální náhrada výsledku `subprocess.run` s atributem `returncode`.

**Vstupy a předpoklady:** Hodnota `sudo_rc` z obklopující funkce.

**Výstup:** Třída s atributem `returncode`.

**Postup a rozhodování:** Atribut třídy `returncode = sudo_rc`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** —

**Volající a návaznosti:** Jen uvnitř `_linux.run`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 74–75 (spojených znakem LF, bez dekorátorů): `96ecdc9d403555f9412e0476498dec2dd8c825454e5b7f0f7ec1594bdbaa8b2f`.

<a id="symbol-b91ebfb589b7e761"></a>

### `test_dohled_klic_jako_root_nastavi_vlastnika_10001_2026_11_05`

`SYMBOL-b91ebfb589b7e761` · zdrojové řádky 86–95 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_klic_jako_root_nastavi_vlastnika_10001_2026_11_05(koren, capsys, monkeypatch):
```

**Účel:** Hlídá, že při úspěšném `chown` (běh jako root) nastaví `dohled-klic` vlastníka 10001 a skupinu hostitele bez sudo.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`, `monkeypatch`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Po `_instaluj` a `_linux` bez chyby a bez sudo vrátí `dohled-klic` 0. Jediné volání `chown` je (cesta `service-key`, 10001, 1000), sudo se nevolá a výstup obsahuje „10001“ a „640“, ale ne klíč.

**Vedlejší účinky:** Zápis jen do dočasné složky.

**Chyby a meze:** Skutečná práva souboru na disku nekontroluje (`chmod` běží na skutečném souboru, na Windows bez účinku).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`, `monkeypatch`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 86–95 (spojených znakem LF, bez dekorátorů): `4d1481c84bee190e658af72257d23fed8d6992daa77c696e9e9ddc561e3ca48d`.

<a id="symbol-5bd559b9339c80b7"></a>

### `test_dohled_klic_bez_roota_pouzije_sudo_2026_11_05`

`SYMBOL-5bd559b9339c80b7` · zdrojové řádky 98–106 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_klic_bez_roota_pouzije_sudo_2026_11_05(koren, capsys, monkeypatch):
```

**Účel:** Hlídá, že když `chown` selže na `PermissionError`, `dohled-klic` zkusí `sudo chown`.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`, `monkeypatch`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** S `chown_chyba` a dostupným sudo (návratový kód 0) vrátí `dohled-klic` 0; jediné volání sudo je `sudo chown 10001:1000 <cesta>`; výstup zmiňuje sudo a neobsahuje klíč.

**Vedlejší účinky:** Zápis jen do dočasné složky.

**Chyby a meze:** —

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`, `monkeypatch`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 98–106 (spojených znakem LF, bez dekorátorů): `19d837c3a28e1987fe9c5e56b7d261131c663eb8fd1d632a6efc17f5a73f41d7`.

<a id="symbol-7b7e1db9313a5225"></a>

### `test_dohled_klic_kdyz_to_nejde_nehlasi_ok_2026_11_05`

`SYMBOL-7b7e1db9313a5225` · zdrojové řádky 110–119 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 109).

```python
def test_dohled_klic_kdyz_to_nejde_nehlasi_ok_2026_11_05(koren, capsys, monkeypatch, sudo, rc):
```

**Účel:** Hlídá, že když vlastníka nastavit nejde, `dohled-klic` nehlásí OK, vrátí 3 a vypíše ruční příkazy.

**Vstupy a předpoklady:** Parametry: sudo chybí, nebo sudo selže s kódem 1.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** S `chown_chyba` vrátí `dohled-klic` 3; výstup obsahuje „POZOR“, přesný příkaz `sudo chown 10001:$(id -g) deploy/dohled-secrets/service-key`, „chmod 640“ a neobsahuje klíč.

**Vedlejší účinky:** Zápis jen do dočasné složky.

**Chyby a meze:** —

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`, `monkeypatch`; parametry `sudo`, `rc` z dekorátoru.

**Životní cyklus:** 2 případy parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 110–119 (spojených znakem LF, bez dekorátorů): `9921aadd726ec68b1712e912f452f07d41692ce1dc3586c33c1a7113d5f9eecb`.

<a id="symbol-37e915cf9599de4e"></a>

### `test_doctor_nespadne_na_permission_error_2026_11_05`

`SYMBOL-37e915cf9599de4e` · zdrojové řádky 122–141 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_doctor_nespadne_na_permission_error_2026_11_05(koren, capsys, monkeypatch):
```

**Účel:** Hlídá, že `doctor` nespadne, když nesmí číst `service-key`, a ohlásí to jako POZOR s důvodem.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`, `monkeypatch`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Po `_instaluj` vytvoří `service-key` a nahradí `Path.read_text` vnořenou funkcí, která pro tento soubor vyhodí `PermissionError`. `doctor --bez-dockeru` musí vrátit 0 nebo 1; ve výstupu musí být řádek začínající „POZOR“ se `service-key` a za ním řádek „proc:“.

**Vedlejší účinky:** Dočasná náhrada `Path.read_text` (třída `Path` je společná, `monkeypatch` ji po testu vrátí).

**Chyby a meze:** Přijme 0 i 1, protože jiné kontroly bez Dockeru mohou hlásit chybu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`, `monkeypatch`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 122–141 (spojených znakem LF, bez dekorátorů): `aeef516a71bc6b30c61c78b96829cdfe89362370987e2fb49b88078b89d8ab32`.

<a id="symbol-9da2791097ebbee2"></a>

### `test_doctor_nespadne_na_permission_error_2026_11_05.read_text`

`SYMBOL-9da2791097ebbee2` · zdrojové řádky 130–133 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def read_text(self, *a, **kw):
```

**Účel:** Náhrada `Path.read_text`, která pro soubor `service-key` vyhodí `PermissionError`.

**Vstupy a předpoklady:** Instance `Path` a argumenty čtení.

**Výstup:** Text souboru, nebo výjimka.

**Postup a rozhodování:** Pro jméno `service-key` vyhodí `PermissionError(13, …)`, jinak zavolá původní metodu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** —

**Volající a návaznosti:** Jen uvnitř `test_doctor_nespadne_na_permission_error_2026_11_05`; přes `monkeypatch.setattr` nahradí metodu třídy `Path`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 130–133 (spojených znakem LF, bez dekorátorů): `4bf0b59c0815c2facfb14798e3bc4872647be379b5ba97b3513488a70ffedce0`.

<a id="symbol-7f7e705a0ab69766"></a>

### `test_doctor_pozna_ze_kontejner_klic_neprecte_2026_11_05`

`SYMBOL-7f7e705a0ab69766` · zdrojové řádky 144–167 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_doctor_pozna_ze_kontejner_klic_neprecte_2026_11_05(koren, capsys, monkeypatch):
```

**Účel:** Hlídá, že `doctor` pozná, že kontejner dohledu klíč nepřečte, a pozná i opravený stav.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`, `monkeypatch`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Zapíše skutečný klíč do `service-key`, nastaví `JE_POSIX` a anonymní funkcí (ř. 152) vrací vlastníka a práva podle slovníku. S 600 musí být ve výstupu CHYBA „kontejner dohledu (UID 10001) neprecte …“ a příkaz `chown 10001:$(id -g)`. Po změně na 10001 s 640 chyba zmizí a objeví se OK pro soubor. Se složkou 700 se CHYBA vrátí.

**Vedlejší účinky:** Zápis jen do dočasné složky.

**Chyby a meze:** Návratové kódy `doctor` nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`, `monkeypatch`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 144–167 (spojených znakem LF, bez dekorátorů): `466e7c4ba9f628467cbd1ecf0466a3b27a8756ee56798b3f6ae0c16a8ac37a51`.

<a id="symbol-4d8fbefc761ee42c"></a>

### `test_rozbal_obnovi_secrety_citelne_pro_kontejner_2026_11_05`

`SYMBOL-4d8fbefc761ee42c` · zdrojové řádky 170–176 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_rozbal_obnovi_secrety_citelne_pro_kontejner_2026_11_05():
```

**Účel:** Hlídá, že `rozbal.sh` obnoví složku tajemství dohledu tak, aby ji kontejner přečetl.

**Vstupy a předpoklady:** Text `deploy/stehovani/rozbal.sh`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** V bloku za `if [ -f "$B/dohled.tar" ]; then` až po první samostatný řádek `fi` nesmí být `chmod 700` složky, musí tam být `chmod 755` složky, „10001“, „640“ a volání `varuj`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Textová kontrola; skript se nespouští.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 170–176 (spojených znakem LF, bez dekorátorů): `cae698f4000bc9ebd5acb20de7588d0077b6577d4ec26b4e78cabbcca9842e0a`.

<a id="symbol-49174f252e6a22fc"></a>

### `test_readme_dohled_popisuje_prava_pro_kontejner_2026_11_05`

`SYMBOL-49174f252e6a22fc` · zdrojové řádky 179–184 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_readme_dohled_popisuje_prava_pro_kontejner_2026_11_05():
```

**Účel:** Hlídá, že `deploy/README-dohled.md` popisuje práva pro kontejner místo `chmod 600`.

**Vstupy a předpoklady:** Text `README-dohled.md`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text nesmí obsahovat `` `chmod 600` `` a musí obsahovat příkazy `chown 10001:$(id -g) …/service-key` a `chmod 640 …/service-key` a číslo 10001.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** —

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 179–184 (spojených znakem LF, bez dekorátorů): `51425ba913593b01f452e7f5d5a5a18e2ef0ee41850bf17b5e3bcddc11da3803`.

## `deploy/tests/test_k7_36_doctor_nginx_komentare_2026_11_05.py`

K7-36 (RUN8, 5. 11. 2026): `doctor` nesmí hlásit chybu kvůli zástupné doméně v komentáři `nginx.conf`. Na zkoušce s Raspberry Pi zůstal ve vzoru po přepsání domény komentář se zástupnou doménou a `doctor` hlásil CHYBA. Po opravě se komentáře (od `#` do konce řádku) nepočítají, zástupná doména ve skutečné direktivě je dál CHYBA a `doctor` uvede číslo řádku.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_DEPLOY` (ř. 19): složka `deploy/` odvozená od umístění testu.
- `_REPO` (ř. 20): kořen repozitáře (nadřazená složka `deploy/`).

<a id="symbol-1865d750158aac3c"></a>

### `_cli`

`SYMBOL-1865d750158aac3c` · zdrojové řádky 23–27 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _cli():
```

**Účel:** Načte `deploy/glucobite.py` jako samostatný modul pro test.

**Vstupy a předpoklady:** Soubor `glucobite.py` ve složce `_DEPLOY`.

**Výstup:** Nově vykonaný modul pomocníka pod jménem `glucobite_cli_k7_36`.

**Postup a rozhodování:** `importlib.util.spec_from_file_location`, `module_from_spec` a `exec_module`; každé volání vytvoří čerstvou kopii modulu, takže úpravy přes `monkeypatch` se mezi testy nepřenášejí.

**Vedlejší účinky:** Vykoná kód modulu na úrovni souboru (konstanty a definice); příkazy pomocníka nespouští.

**Chyby a meze:** Chyba syntaxe nebo importu v `glucobite.py` se projeví výjimkou v testu.

**Volající a návaznosti:** Volají ji `test_vzor_s_prepsanou_domenou_bez_chyby_2026_11_05`, `test_komentar_za_direktivou_se_nepocita_2026_11_05`, `test_zastupna_domena_v_direktive_je_dal_chyba_s_radkem_2026_11_05`, `test_mriz_v_uvozovkach_neni_komentar_2026_11_05`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2e75be0b2` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 23–27 (spojených znakem LF, bez dekorátorů): `6f77044c3d9c2ee6aa855143e93116b1f50ab7f4a9c2a26455c2adbb285f35a6`.

<a id="symbol-85ce7629cdbe7c8d"></a>

### `koren`

`SYMBOL-85ce7629cdbe7c8d` · zdrojové řádky 31–38 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.fixture` (ř. 30).

```python
def koren(tmp_path: Path) -> Path:
```

**Účel:** Fixture: dočasný kořen „repozitáře“ se vzorem `.env.example` a připravenými soubory `deploy/`.

**Vstupy a předpoklady:** Vestavěná fixture `tmp_path`; soubor `.env.example` v kořeni repozitáře.

**Výstup:** Cesta k dočasné složce.

**Postup a rozhodování:** Zkopíruje `.env.example` z repozitáře do `tmp_path` a připraví složku `deploy/` s prázdnými vzory (`docker-compose.yml`, `nginx/security_headers.conf`, `nginx/public/reset-password.html`) a vrátí `tmp_path`.

**Vedlejší účinky:** Zápis jen do dočasné složky pytestu.

**Chyby a meze:** Bez `.env.example` v kořeni (výřez repozitáře) skončí `FileNotFoundError`.

**Volající a návaznosti:** Pytest jako fixture pro `test_vzor_s_prepsanou_domenou_bez_chyby_2026_11_05`, `test_komentar_za_direktivou_se_nepocita_2026_11_05`, `test_zastupna_domena_v_direktive_je_dal_chyba_s_radkem_2026_11_05`, `test_mriz_v_uvozovkach_neni_komentar_2026_11_05`.

**Životní cyklus:** Fixture s rozsahem funkce: nová pro každý test, který ji žádá. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2e75be0b2` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 31–38 (spojených znakem LF, bez dekorátorů): `67e54fe54355be544d085199ddd94ce7acaa647d31094aa723aa4ebeb9f6bd60`.

<a id="symbol-4325f7183040f36a"></a>

### `_doctor`

`SYMBOL-4325f7183040f36a` · zdrojové řádky 41–44 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _doctor(cli, koren: Path, capsys, nginx: str) -> tuple[int, str]:
```

**Účel:** Zapíše zadaný `nginx.conf` a spustí `doctor --bez-dockeru`.

**Vstupy a předpoklady:** Modul `cli`, dočasný kořen, `capsys`, text konfigurace.

**Výstup:** Dvojice (návratový kód, výstup).

**Postup a rozhodování:** Zápis `deploy/nginx.conf`, volání `main` a přečtení výstupu.

**Vedlejší účinky:** Zápis do dočasné složky.

**Chyby a meze:** —

**Volající a návaznosti:** Volají ji `test_vzor_s_prepsanou_domenou_bez_chyby_2026_11_05`, `test_komentar_za_direktivou_se_nepocita_2026_11_05`, `test_zastupna_domena_v_direktive_je_dal_chyba_s_radkem_2026_11_05`, `test_mriz_v_uvozovkach_neni_komentar_2026_11_05`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2e75be0b2` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 41–44 (spojených znakem LF, bez dekorátorů): `dc2b6ff3d78be3d851a2eddfd173a814b6500b6b992f8033b6a2d1dda5c7b452`.

<a id="symbol-efead96de6c80bbf"></a>

### `_priprav`

`SYMBOL-efead96de6c80bbf` · zdrojové řádky 47–50 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _priprav(cli, koren: Path, capsys) -> None:
```

**Účel:** Provede `install` se zkušebním e-mailem a doménou a zahodí jeho výstup.

**Vstupy a předpoklady:** Modul `cli`, dočasný kořen, `capsys`.

**Výstup:** None.

**Postup a rozhodování:** `main` s `install` musí vrátit 0; potom `capsys.readouterr()`.

**Vedlejší účinky:** Zápis `.env` do dočasné složky.

**Chyby a meze:** Neúspěšný `install` shodí test asercí.

**Volající a návaznosti:** Volají ji `test_vzor_s_prepsanou_domenou_bez_chyby_2026_11_05`, `test_komentar_za_direktivou_se_nepocita_2026_11_05`, `test_zastupna_domena_v_direktive_je_dal_chyba_s_radkem_2026_11_05`, `test_mriz_v_uvozovkach_neni_komentar_2026_11_05`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2e75be0b2` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 47–50 (spojených znakem LF, bez dekorátorů): `01df16b231155ddf8ca29ce60d8ee725c2e39ea057db08c58e6479a803e5cfec`.

<a id="symbol-5144201fed553c84"></a>

### `test_vzor_s_prepsanou_domenou_bez_chyby_2026_11_05`

`SYMBOL-5144201fed553c84` · zdrojové řádky 53–67 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_vzor_s_prepsanou_domenou_bez_chyby_2026_11_05(koren, capsys):
```

**Účel:** Postup kroku 3 README: ve vzoru se přepíšou jen direktivy, komentář se zástupnou doménou zůstane a `doctor` nesmí hlásit chybu.

**Vstupy a předpoklady:** Vzor `deploy/nginx.example.conf`; fixture `koren`, `capsys`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** V řádcích vzoru, které nezačínají `#`, nahradí zástupnou doménu zkušební doménou; ověří, že zástupná doména v textu zůstala (komentář). Výstup `doctor` nesmí obsahovat „zastupna domena“, musí obsahovat „OK     deploy/nginx.conf ma tvou domenu“ a kód musí být 0.

**Vedlejší účinky:** Zápis do dočasné složky.

**Chyby a meze:** Komentáře za direktivou na stejném řádku tento test nemění (řeší je další test).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2e75be0b2` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 53–67 (spojených znakem LF, bez dekorátorů): `8e52fbdecda8b8e91128dc9f69b823c9850bd05937064e67a9f0f2363d18075c`.

<a id="symbol-4940f545d4ff7820"></a>

### `test_komentar_za_direktivou_se_nepocita_2026_11_05`

`SYMBOL-4940f545d4ff7820` · zdrojové řádky 70–74 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_komentar_za_direktivou_se_nepocita_2026_11_05(koren, capsys):
```

**Účel:** Hlídá, že zástupná doména v komentáři za direktivou na stejném řádku se nepočítá.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Konfigurace s jednou direktivou `server_name` a komentářem se zástupnou doménou; výstup bez „zastupna domena“ a kód 0.

**Vedlejší účinky:** Zápis do dočasné složky.

**Chyby a meze:** —

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2e75be0b2` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 70–74 (spojených znakem LF, bez dekorátorů): `fb987853b9012c03cdaa58b809c9dddbb7a0dfa6adf71703922c7a51ded26a1c`.

<a id="symbol-ed329ce5f0402351"></a>

### `test_zastupna_domena_v_direktive_je_dal_chyba_s_radkem_2026_11_05`

`SYMBOL-ed329ce5f0402351` · zdrojové řádky 81–87 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 77).

```python
def test_zastupna_domena_v_direktive_je_dal_chyba_s_radkem_2026_11_05(koren, capsys, text, radek):
```

**Účel:** Hlídá, že zástupná doména ve skutečné direktivě zůstává chybou a `doctor` uvede řádek.

**Vstupy a předpoklady:** Dva případy: direktiva `server_name` za komentářovou hlavičkou a cesta certifikátu v `ssl_certificate`; oba na řádku 2.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Kód `doctor` musí být 1, výstup musí obsahovat CHYBA o zástupné doméně v `deploy/nginx.conf` a text „radek 2“.

**Vedlejší účinky:** Zápis do dočasné složky.

**Chyby a meze:** —

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`; parametry `text`, `radek` z dekorátoru.

**Životní cyklus:** 2 případy parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2e75be0b2` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 81–87 (spojených znakem LF, bez dekorátorů): `bb3d4a3cb7e66c03fa853d4da0408c4f5e5348d524467b7806bcf85028ab7535`.

<a id="symbol-b77cb6e22d207c33"></a>

### `test_mriz_v_uvozovkach_neni_komentar_2026_11_05`

`SYMBOL-b77cb6e22d207c33` · zdrojové řádky 90–94 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_mriz_v_uvozovkach_neni_komentar_2026_11_05(koren, capsys):
```

**Účel:** Hlídá, že znak `#` uvnitř uvozovek nezačíná komentář.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Konfigurace: `add_header` s hodnotou obsahující `#` v uvozovkách a na druhém řádku direktiva se zástupnou doménou. Kód musí být 1 a výstup musí uvést „radek 2“.

**Vedlejší účinky:** Zápis do dočasné složky.

**Chyby a meze:** Že první řádek nebyl celý brán jako komentář, plyne jen nepřímo (chyba se hlásí na řádku 2).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2e75be0b2` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 90–94 (spojených znakem LF, bez dekorátorů): `3529f9ca238950128f41a8c51d11c88646a7f70f3cfb2e56217b51701846b366`.

## `deploy/tests/test_k7_37_zaloha_dat_pres_kontejner_2026_11_05.py`

K7-37 (RUN8, 5. 11. 2026): krok 10 v `deploy/README.md` musí zálohovat složku `data/` přes kontejner backendu. Na zkoušce s Raspberry Pi skončilo balení `data/` z hostitele chybou `Permission denied`, protože soubory patří uživateli kontejneru, a záloha by byla neúplná. Testy hlídají hotový příkaz, který balí `/app/data` uvnitř kontejneru (`exec -T`, bez terminálu), kontrolu zálohy a vysvětlení, proč ne `tar` z hostitele.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_DEPLOY` (ř. 19): složka `deploy/` odvozená od umístění testu.

<a id="symbol-d413ac7ff7524036"></a>

### `_krok_10`

`SYMBOL-d413ac7ff7524036` · zdrojové řádky 22–24 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _krok_10() -> str:
```

**Účel:** Vyřízne z `deploy/README.md` text kroku 10 (záloha).

**Vstupy a předpoklady:** Text `deploy/README.md`.

**Výstup:** Text od nadpisu kroku „10. 💾“ po první oddělovač `---`.

**Postup a rozhodování:** Dvě operace `split`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Chybějící značka kroku 10 skončí `IndexError`.

**Volající a návaznosti:** Volají ji `test_krok_10_bali_data_pres_kontejner_2026_11_05`, `test_krok_10_kontrola_zalohy_dat_2026_11_05`, `test_krok_10_vysvetli_proc_ne_tar_z_hostitele_2026_11_05`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a0a96a96e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 22–24 (spojených znakem LF, bez dekorátorů): `c0876a979eb8ab9915f333b19eb38e84b9a51ed94f9f2048bbc2f76d06ae94ea`.

<a id="symbol-27c61f657450fbee"></a>

### `test_krok_10_bali_data_pres_kontejner_2026_11_05`

`SYMBOL-27c61f657450fbee` · zdrojové řádky 27–34 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_krok_10_bali_data_pres_kontejner_2026_11_05():
```

**Účel:** Hlídá, že krok 10 obsahuje příkaz, který balí `/app/data` uvnitř kontejneru backendu.

**Vstupy a předpoklady:** Text kroku 10.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Z bloků kódu `bash` vybere ty, které obsahují `tar`, `/app/data` a přesměrování `>`. První z nich musí obsahovat `docker compose -f deploy/docker-compose.yml --env-file .env exec -T glucobite tar` a `-C /app/data .`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Kontroluje jen první vyhovující blok.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a0a96a96e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 27–34 (spojených znakem LF, bez dekorátorů): `51381d09f7434346d291b66477e80f3403f6946aa1948e2406dd8da37c065eda`.

<a id="symbol-b0e409b2ee68579d"></a>

### `test_krok_10_kontrola_zalohy_dat_2026_11_05`

`SYMBOL-b0e409b2ee68579d` · zdrojové řádky 37–39 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_krok_10_kontrola_zalohy_dat_2026_11_05():
```

**Účel:** Hlídá, že krok 10 obsahuje kontrolu archivu dat.

**Vstupy a předpoklady:** Text kroku 10.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Některý blok `bash` musí začínat `tar -tzf zaloha-glucobite-data.tar.gz` a obsahovat `wc -l`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** —

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a0a96a96e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 37–39 (spojených znakem LF, bez dekorátorů): `fbb5a4050d519814a1167e1487b268b35bd7cd90be53bd80077a9821b51e0c02`.

<a id="symbol-3f7c4bcb860aa4b6"></a>

### `test_krok_10_vysvetli_proc_ne_tar_z_hostitele_2026_11_05`

`SYMBOL-3f7c4bcb860aa4b6` · zdrojové řádky 42–47 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_krok_10_vysvetli_proc_ne_tar_z_hostitele_2026_11_05():
```

**Účel:** Hlídá, že krok 10 vysvětluje chybu `Permission denied` a že žádný příkaz nebalí `data/` přímo z hostitele.

**Vstupy a předpoklady:** Text kroku 10.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text musí obsahovat „Permission denied“. Žádný řádek bloku `bash` nesmí odpovídat vzoru `tar -c…` (i se `sudo`) se složkou `data` na konci slova.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Vzor nepozná balení přes jiný nástroj než `tar`.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a0a96a96e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 42–47 (spojených znakem LF, bez dekorátorů): `59c2d26d94ed2c48598e04094d29ba4c70aec0e40d68ce2c108afa9fc363bc8d`.

## `deploy/tests/test_k7_38_stehovani_treti_misto_dohledu_2026_11_05.py`

K7-38 (RUN8, 5. 11. 2026): stěhování musí najít tajemství dohledu i ve složce, na kterou ukazuje `GB_DOHLED_SECRETS`. Vzor compose připojuje do dohledu `${GB_DOHLED_SECRETS:-./dohled-secrets}`; kdo si složku přesunul a proměnnou nastavil v `.env`, tomu by `zabal.sh` klíč a webhook dohledu potichu nepřibalil. Po opravě je `GB_DOHLED_SECRETS` (z prostředí, jinak z `.env`, který čte compose) třetí místo s předností a relativní cesta se bere od složky souboru compose. Testy spouštějí výřez bloku ze `spolecne.sh` v bash s dočasnou domovskou složkou a repozitářem.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `ST` (ř. 24): složka `deploy/stehovani/` odvozená od umístění testu.

<a id="symbol-41bf5abcab1cebee"></a>

### `_bash`

`SYMBOL-41bf5abcab1cebee` · zdrojové řádky 27–36 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _bash() -> str:
```

**Účel:** Najde interpret bash pro spuštění shellových úryvků, a když žádný není, test výslovně shodí.

**Vstupy a předpoklady:** `PATH` (umístění `git` a `bash`).

**Výstup:** Cesta k bash jako řetězec.

**Postup a rozhodování:** Když je k dispozici `git`, zkusí `bin/bash.exe` a `usr/bin/bash.exe` dvě úrovně nad ním (Git pro Windows). Jinak vezme `bash` z `PATH`, pokud neleží ve složce `system32` (tam je bash z WSL). Jinak `pytest.fail` s hláškou, že se test nesmí tiše přeskočit.

**Vedlejší účinky:** Žádné; jen hledání v souborovém systému.

**Chyby a meze:** Úmyslně selže místo přeskočení, takže stroj bez bash test neprojde.

**Volající a návaznosti:** Volají ji `_spust`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `75fe494a4` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 27–36 (spojených znakem LF, bez dekorátorů): `03937b1dc432614656fbe1b09935430b79dc1a53d781f3166918ae756c887e12`.

<a id="symbol-11ee936d910f3eb3"></a>

### `_blok`

`SYMBOL-11ee936d910f3eb3` · zdrojové řádky 39–43 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _blok() -> str:
```

**Účel:** Vyřízne ze `spolecne.sh` blok, který určuje složku tajemství dohledu.

**Vstupy a předpoklady:** Text `deploy/stehovani/spolecne.sh`.

**Výstup:** Text od `GB_DASHBOARD_DIR_VYCHOZI_1=` po konec podmínky `if [ -z "${GB_DASHBOARD_DIR:-}" ]; then … fi` včetně.

**Postup a rozhodování:** Dvě hledání `index` a výřez.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Chybějící značka skončí `ValueError`.

**Volající a návaznosti:** Volají ji `_spust`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `75fe494a4` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 39–43 (spojených znakem LF, bez dekorátorů): `43f4b9a5ef016db97feeae4d295fb4ca7c90cece36504f1d77378040aa2ab58c`.

<a id="symbol-1d50935caab1701a"></a>

### `_spust`

`SYMBOL-1d50935caab1701a` · zdrojové řádky 46–68 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _spust(tmp_path: Path, *, env_radek: str = "", prostredi: str | None = None, compose_env: str | None = None, slozky: tuple[str, ...] = ()) -> tuple[str, str, str]:
```

**Účel:** Spustí blok `_blok` v bash s připravenými složkami a vrátí zvolenou složku, počet nalezených míst a kořen.

**Vstupy a předpoklady:** `tmp_path`; volitelně řádek `.env` (`env_radek`), proměnná prostředí `prostredi`, hodnota `GB_COMPOSE_ENV` (`compose_env`) a složky k vytvoření (`slozky`).

**Výstup:** Trojice (zvolená složka, počet míst `GB_DASHBOARD_DIR_POCET`, kořen jako cesta s lomítky).

**Postup a rozhodování:** Vytvoří dočasný domov a repozitář, `.env` s daným řádkem a `deploy/.env` s relativní cestou `./z-deploy-env`. Z prostředí odstraní `GB_DASHBOARD_DIR` a `GB_DOHLED_SECRETS` a případně nastaví `GB_DOHLED_SECRETS`. Sestaví skript s proměnnými `GB_ROOT`, `HOME`, `GB_ENV_FILE`, `GB_COMPOSE_FILE` a `GB_COMPOSE_ENV`, blokem a výpisem výsledku. Očekává kód 0, prázdný chybový výstup a `GB_DASHBOARD_DIR_ZADANA` = „ne“.

**Vedlejší účinky:** Spustí podproces bash; zápis do dočasné složky.

**Chyby a meze:** Výstup čte z posledního řádku; bez něj skončí výjimkou rozbalení.

**Volající a návaznosti:** Volají ji `test_relativni_cesta_z_env_od_slozky_compose_2026_11_05`, `test_absolutni_cesta_v_uvozovkach_2026_11_05`, `test_promenna_prostredi_ma_prednost_pred_env_2026_11_05`, `test_treti_misto_ma_prednost_a_vic_mist_se_hlasi_2026_11_05`, `test_compose_bez_env_file_cte_env_vedle_compose_2026_11_05`, `test_stejna_slozka_jako_vychozi_se_nepocita_dvakrat_2026_11_05`, `test_bez_gb_dohled_secrets_beze_zmeny_k7_20_2026_11_05`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `75fe494a4` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 46–68 (spojených znakem LF, bez dekorátorů): `7f53d98c942047684eb677ba50e8d195ca5a4451e1ad4761114d4bd366daf8d2`.

<a id="symbol-84bc3933303fd172"></a>

### `test_relativni_cesta_z_env_od_slozky_compose_2026_11_05`

`SYMBOL-84bc3933303fd172` · zdrojové řádky 71–75 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_relativni_cesta_z_env_od_slozky_compose_2026_11_05(tmp_path):
```

**Účel:** Relativní cesta v `.env` se bere od složky souboru compose.

**Vstupy a předpoklady:** `.env` s `GB_DOHLED_SECRETS=./moje-secrety`, složka `repo/deploy/moje-secrety`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Výsledek je `<koren>/deploy/moje-secrety` a počet míst 1.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** —

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `75fe494a4` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 71–75 (spojených znakem LF, bez dekorátorů): `b7b9e2522d54634f04d30aadb45dd72491458b8ee82b6efec828193f9b6d7c0e`.

<a id="symbol-b0d54b61b5c01703"></a>

### `test_absolutni_cesta_v_uvozovkach_2026_11_05`

`SYMBOL-b0d54b61b5c01703` · zdrojové řádky 78–81 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_absolutni_cesta_v_uvozovkach_2026_11_05(tmp_path):
```

**Účel:** Absolutní cesta v uvozovkách se použije beze změny.

**Vstupy a předpoklady:** `.env` s absolutní cestou v uvozovkách a odpovídající složka.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Výsledek je tato cesta a počet míst 1.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** —

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `75fe494a4` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 78–81 (spojených znakem LF, bez dekorátorů): `beb936a2f865a0bde5c141d15680e9467544c9ca599785b08e86072eccb30042`.

<a id="symbol-ed02ba5e88708b43"></a>

### `test_promenna_prostredi_ma_prednost_pred_env_2026_11_05`

`SYMBOL-ed02ba5e88708b43` · zdrojové řádky 84–88 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_promenna_prostredi_ma_prednost_pred_env_2026_11_05(tmp_path):
```

**Účel:** Proměnná prostředí `GB_DOHLED_SECRETS` má přednost před hodnotou v `.env`.

**Vstupy a předpoklady:** `.env` s relativní cestou, prostředí s jinou absolutní cestou; obě složky existují.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Výsledek je cesta z prostředí.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** Počet míst nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `75fe494a4` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 84–88 (spojených znakem LF, bez dekorátorů): `d4a0af9c42f59c069942745b65f85ac0e82037fdab5916e3c1a559c003ae6b56`.

<a id="symbol-5517dd80797361ae"></a>

### `test_treti_misto_ma_prednost_a_vic_mist_se_hlasi_2026_11_05`

`SYMBOL-5517dd80797361ae` · zdrojové řádky 91–95 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_treti_misto_ma_prednost_a_vic_mist_se_hlasi_2026_11_05(tmp_path):
```

**Účel:** Třetí místo (`GB_DOHLED_SECRETS`) má přednost před výchozím a víc nalezených míst se započte.

**Vstupy a předpoklady:** Výchozí složka v `.config` domova a složka z `.env`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Výsledek je složka z `.env` a počet míst 2 (podle komentáře pak `zabal.sh` hlásí POZOR o dvou místech).

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** Hlášku `zabal.sh` tento test nespouští.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `75fe494a4` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 91–95 (spojených znakem LF, bez dekorátorů): `10cdc9d8ce557551376e931071c50bdcb26db686239558e15d7b2eca63a69645`.

<a id="symbol-fa1ac80682b63cc7"></a>

### `test_compose_bez_env_file_cte_env_vedle_compose_2026_11_05`

`SYMBOL-fa1ac80682b63cc7` · zdrojové řádky 98–100 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_compose_bez_env_file_cte_env_vedle_compose_2026_11_05(tmp_path):
```

**Účel:** Když compose nemá `--env-file` (`GB_COMPOSE_ENV` = „-“), čte se `.env` vedle souboru compose.

**Vstupy a předpoklady:** `compose_env` „-“, složka `repo/deploy/z-deploy-env`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Výsledek je `<koren>/deploy/z-deploy-env` z `deploy/.env`.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** —

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `75fe494a4` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 98–100 (spojených znakem LF, bez dekorátorů): `fd1f853a4ce71a28a716843401bd4d02b74bbcba4bce73ca9388e5c745381573`.

<a id="symbol-5dd9bf1c412dbf13"></a>

### `test_stejna_slozka_jako_vychozi_se_nepocita_dvakrat_2026_11_05`

`SYMBOL-5dd9bf1c412dbf13` · zdrojové řádky 103–106 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_stejna_slozka_jako_vychozi_se_nepocita_dvakrat_2026_11_05(tmp_path):
```

**Účel:** Když `GB_DOHLED_SECRETS` ukazuje na výchozí `deploy/dohled-secrets`, počítá se jedno místo.

**Vstupy a předpoklady:** `.env` s `./dohled-secrets` a existující složka.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Výsledek je `<koren>/deploy/dohled-secrets` a počet míst 1.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** —

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `75fe494a4` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 103–106 (spojených znakem LF, bez dekorátorů): `e5ec1fbf8647289a2ca0a161f2ef486013f9d9fdafa9d7d8265e59b9fd3fcda3`.

<a id="symbol-4b68d7382ea88ca4"></a>

### `test_bez_gb_dohled_secrets_beze_zmeny_k7_20_2026_11_05`

`SYMBOL-4b68d7382ea88ca4` · zdrojové řádky 109–113 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_bez_gb_dohled_secrets_beze_zmeny_k7_20_2026_11_05(tmp_path):
```

**Účel:** Bez `GB_DOHLED_SECRETS` zůstává chování K7-20 (dvě výchozí místa).

**Vstupy a předpoklady:** Dva běhy: s existující `deploy/dohled-secrets` a v nové složce bez ní.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** První běh vybere `deploy/dohled-secrets` s počtem 1. Druhý běh (žádné místo neexistuje) vrátí cestu končící `.config/glucobite-dashboard` a počet 0.

**Vedlejší účinky:** Viz `_spust`.

**Chyby a meze:** —

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `75fe494a4` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 109–113 (spojených znakem LF, bez dekorátorů): `3f0b0a90146649b107560dda1ee338e36fd00b67b401c7fbb701e50ad5703df7`.

<a id="symbol-84ff694e55d15545"></a>

### `test_zabal_pouziva_pocet_a_zminuje_treti_misto_2026_11_05`

`SYMBOL-84ff694e55d15545` · zdrojové řádky 116–120 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_zabal_pouziva_pocet_a_zminuje_treti_misto_2026_11_05():
```

**Účel:** Hlídá, že `zabal.sh` používá počet míst a hláška o nenalezených tajemstvích zmiňuje `GB_DOHLED_SECRETS`.

**Vstupy a předpoklady:** Text `deploy/stehovani/zabal.sh`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text obsahuje `GB_DASHBOARD_DIR_POCET`; zbytek řádku za `varuj "secrety dohledu jsem nenasel` obsahuje `GB_DOHLED_SECRETS`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Chybějící hláška skončí `IndexError`.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `75fe494a4` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 116–120 (spojených znakem LF, bez dekorátorů): `0017f1738dd5fde2c034778da8a32ff596b213db28f9ceb8e751557e46ad096e`.

## `deploy/tests/test_k7_39_dockerfile_vrstvy_2026_11_05.py`

K7-39 (RUN8, 5. 11. 2026): v produkční fázi `docker/Dockerfile` musí být systémové balíčky (`apt-get`) před kódem backendu. Na Raspberry Pi každá změna jednoho souboru `.py` zneplatnila vrstvu s balíčky a ty se při každé aktualizaci instalovaly znovu. Po opravě je pořadí: uživatel, `apt-get`, knihovny z fáze `deps`, kód backendu; obsah obrazu se nemění.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_REPO` (ř. 18): kořen repozitáře (nadřazená složka `deploy/`).
- `_DOCKERFILE` (ř. 19): soubor `docker/Dockerfile` v kořeni repozitáře.

<a id="symbol-022d526ae9a18816"></a>

### `_produkce`

`SYMBOL-022d526ae9a18816` · zdrojové řádky 22–27 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _produkce() -> list[str]:
```

**Účel:** Vrátí řádky produkční fáze Dockerfile bez komentářů a se spojenými pokračováními.

**Vstupy a předpoklady:** Text `docker/Dockerfile`.

**Výstup:** Seznam oříznutých neprázdných řádků za `AS production`.

**Postup a rozhodování:** Výřez za první `AS production`, spojení řádků zakončených zpětným lomítkem mezerou, vynechání prázdných a komentářových řádků.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Chybějící `AS production` skončí `IndexError`.

**Volající a návaznosti:** Volají ji `test_apt_get_pred_kodem_backendu_2026_11_05`, `test_uzivatel_vznika_pred_apt_get_jako_drive_2026_11_05`, `test_obsah_obrazu_beze_zmeny_2026_11_05`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `460296ac1` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 22–27 (spojených znakem LF, bez dekorátorů): `837d69363a1f2bdf1788608363e732582aa9e1f97b82af1fc4d32b2eb77b39e5`.

<a id="symbol-7c5843be55fde48f"></a>

### `_index`

`SYMBOL-7c5843be55fde48f` · zdrojové řádky 30–34 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _index(radky: list[str], vzor: str) -> int:
```

**Účel:** Najde index prvního řádku odpovídajícího vzoru.

**Vstupy a předpoklady:** Seznam řádků a regulární výraz.

**Výstup:** Index řádku.

**Postup a rozhodování:** Lineární průchod s `re.search`; bez shody vyhodí `AssertionError` s textem, že vzor v produkční fázi chybí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** —

**Volající a návaznosti:** Volají ji `test_apt_get_pred_kodem_backendu_2026_11_05`, `test_uzivatel_vznika_pred_apt_get_jako_drive_2026_11_05`, `test_obsah_obrazu_beze_zmeny_2026_11_05`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `460296ac1` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 30–34 (spojených znakem LF, bez dekorátorů): `c2554056d559708a9cd35e69699b990126cf662cad73256a359716b988e7f241`.

<a id="symbol-01cfeffc032975d1"></a>

### `test_apt_get_pred_kodem_backendu_2026_11_05`

`SYMBOL-01cfeffc032975d1` · zdrojové řádky 37–42 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apt_get_pred_kodem_backendu_2026_11_05():
```

**Účel:** Hlídá, že `RUN apt-get update` je před kopírováním kódu backendu a knihoven z fáze `deps`.

**Vstupy a předpoklady:** Řádky produkční fáze.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Index `apt-get` musí být menší než index `COPY backend/ .`, `COPY --from=deps …/site-packages` (Python 3.12) a `COPY --from=deps /usr/local/bin`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Pevně předpokládá Python 3.12 v cestě knihoven.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `460296ac1` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 37–42 (spojených znakem LF, bez dekorátorů): `946a338a4a95261835a1449090d93aa5166ab2fa9e421bc442ddededb5f4c3ae`.

<a id="symbol-08680543de44426a"></a>

### `test_uzivatel_vznika_pred_apt_get_jako_drive_2026_11_05`

`SYMBOL-08680543de44426a` · zdrojové řádky 45–49 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_uzivatel_vznika_pred_apt_get_jako_drive_2026_11_05():
```

**Účel:** Hlídá, že systémový uživatel `glucobite` vzniká před `apt-get`, aby se jeho UID neposunulo (data na serveru mu patří).

**Vstupy a předpoklady:** Řádky produkční fáze.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Index řádku `RUN addgroup --system glucobite && adduser --system --group glucobite` je menší než index `apt-get`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Samotné UID nekontroluje, jen pořadí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `460296ac1` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 45–49 (spojených znakem LF, bez dekorátorů): `19fd6966fbb9b8dbe4624ebd3372f421bd087a7c73e97d8518a374f4b4c50272`.

<a id="symbol-13885acf7d58ce69"></a>

### `test_obsah_obrazu_beze_zmeny_2026_11_05`

`SYMBOL-13885acf7d58ce69` · zdrojové řádky 52–62 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_obsah_obrazu_beze_zmeny_2026_11_05():
```

**Účel:** Hlídá, že změna pořadí nezměnila obsah obrazu.

**Vstupy a předpoklady:** Řádky produkční fáze.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Řádek `apt-get` obsahuje devět balíčků (`curl`, `libgomp1`, knihovny Pango, Cairo, GDK-Pixbuf, `libffi-dev`, `shared-mime-info`), `--no-install-recommends` a úklid seznamů balíčků. Řádek `mkdir … && chown -R glucobite:glucobite /app` je mezi `COPY backend/ .` a `USER glucobite`. Příkaz `CMD` spouští uvicorn s `main:app` a jedním workerem a `HEALTHCHECK` volá `/api/health/live`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Hotové obrazy neporovnává (podle docstringu to dělala Zkušebna).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `460296ac1` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 52–62 (spojených znakem LF, bez dekorátorů): `04a4f23d301694902195053ece614063560b4c70cda2dd3b9cddc051781e6eef`.
