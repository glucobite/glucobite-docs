# Testy RUN9 pomocníka, obnovy a záloh (`deploy/tests`)

Tato stránka popisuje 61 definic ze čtyř testových modulů RUN9 (9. a 10. 11. 2026): příkazy `assetlinks` a `reset-heslo` pomocníka `deploy/glucobite.py`, posun epochy transakcí a denní zálohu `zaloha.sh` při obnově na nový server, návod k dohledu (soubory hlídače a karty záloh) a veřejné návody na zálohu a obnovu. Testy zálohy a epochy spouštějí shellové skripty s falešným `docker` a vymyšlenými daty.

[Reference](../README.md) · [Pomocník vlastního serveru a obsah složky `deploy/`](deploy-glucobite.md) · [Skripty stěhování](deploy-stehovani.md) · [Provozní testy](deploy-testy-provoz.md) · **Testy RUN9 pomocníka, obnovy a záloh** · [Testy návodů a podkladů webu](deploy-testy-navody.md)

## Původ a způsob čtení

Celý zdroj souborů byl přečten ve stavu HEAD `bee0ab97b`.

| Soubor | Řádků | Definic | SHA-256 (po převodu konců řádků na LF) | Přibyl commitem |
|---|---|---|---|---|
| `deploy/tests/test_run9_assetlinks_a_reset_hesla_2026_11_09.py` | 262 | 24 | `eac36e53a9c72731faa5ad6274dea60394e9d4639a7772e8dd8a5803327c8257` | `04c058e2d` |
| `deploy/tests/test_run9_dohled_readme_secrety_2026_11_09.py` | 80 | 7 | `0ee8089a78cb7b264d6158f9e47784a9e89a074f556af72115612aa5a7358c04` | `3ec3ea02e` |
| `deploy/tests/test_run9_navody_zaloha_data_a_obnova_2026_11_09.py` | 89 | 8 | `b709eb2907573646cd8ffa4862a163ddf1d69c6b329fc59561ebba1f95eb1725` | `0cac95330` |
| `deploy/tests/test_run9_obnova_epocha_a_zaloha_2026_11_09.py` | 258 | 22 | `635d4b1288ff9a2977a2600ad74e16f1694f500c64e81378e43b2117f8fd80ae` | `0cac95330` |

Řádky všech definic pocházejí z commitů `04c058e2d`, `0cac95330`, `0cc18ceba`, `3ec3ea02e`, `c7d5c65d0`, `fd3d7ba49` (git blame). Všechny jsou předky revize `d240ba394`, ze které projekt podle evidence nasadil backend 1.55.1. Testy nejsou součástí obrazu backendu ani aplikace; nasazení o nich nic nedokládá.

Hranice definic určila syntaktická analýza textu blobu (`ast.parse`); nic se neimportovalo ani nevykonalo. Definicí se rozumí funkce, třída, metoda i vnořená funkce nebo třída. Konstanty modulu jsou popsané seskupeně u souboru (D8) a anonymní funkce v kartě definice, ve které leží. **Žádný zde popsaný program, test ani import nebyl vykonán (NOT_EXECUTED).** Hodnoty tajemství, adresy, porty, zkušební e-maily a domény ani vymyšlené otisky z testů se na stránce neuvádějí.

## Přehled definic

**`deploy/tests/test_run9_assetlinks_a_reset_hesla_2026_11_09.py`**

- [`_cli`](#symbol-91b284572f2f9096) — Načte pomocníka `deploy/glucobite.py` jako modul, aby testy mohly volat jeho funkce.
- [`koren`](#symbol-9b9169a14a9f41f6) — Fixture: prázdný dočasný kořen instalace se vzorem `.env.example`.
- [`_al`](#symbol-b3fd7d28f3bbb8aa) — Přečte vytvořený `assetlinks.json` a vrátí jeho první záznam.
- [`test_otisk_v_obou_tvarech_2026_11_09`](#symbol-00f9573d7b8ebcbf) — Hlídá, že pomocník přijme otisk s dvojtečkami i bez nich a v různých zápisech.
- [`test_neplatny_otisk_odmitne_2026_11_09`](#symbol-1d73246af46ebcf8) — Hlídá, že neplatný otisk skončí `ValueError`.
- [`test_id_z_otisku_skutecneho_certifikatu_2026_11_09`](#symbol-68eb31e33a6b47db) — Hlídá definici ID: SHA-256 bajtů certifikátu (jako `keytool` a Gradle), prvních 12 znaků malými písmeny.
- [`test_assetlinks_prikaz_sestavi_soubor_2026_11_09`](#symbol-c5e7d1ddc2cc4e27) — Hlídá, že příkaz `assetlinks` sestaví platný soubor a bez `--prepsat` nepřepíše jiný otisk.
- [`test_assetlinks_prazdny_otisk_preskoci_s_vysvetlenim_2026_11_09`](#symbol-c51f092441a0a853) — Hlídá, že `assetlinks` bez otisku krok jen vysvětlí a nic nezapíše.
- [`test_assetlinks_prepise_zastupny_vzor_bez_prepsat_2026_11_09`](#symbol-5f28d287eb7520ec) — Hlídá, že kopii šablony se zástupným `CHANGE_ME` (README krok 4) přepíše i bez `--prepsat`.
- [`test_assetlinks_vyslovne_id_2026_11_09`](#symbol-8c692644a6b0523d) — Hlídá přepínač `--id-aplikace`.
- [`test_install_s_otiskem_i_bez_2026_11_09`](#symbol-b13e08011a593fa7) — Hlídá, že `install` s `--otisk-apk` vytvoří i `assetlinks.json` a bez otisku krok jen vysvětlí.
- [`test_doctor_pozna_nesouhlas_id_a_otisku_2026_11_09`](#symbol-5aa2b512a9a737c3) — Hlídá kontrolu `_assetlinks_shoda`, kterou používá `doctor`.
- [`test_nginx_vzor_assetlinks_serviruje_ze_slozky_compose_2026_11_09`](#symbol-4d4f7b29fdb74706) — Hlídá, že vzor nginx servíruje `assetlinks.json` ze složky, kterou vzor compose připojuje, a že kopie nejde do gitu.
- [`test_stejna_definice_jako_mobil_2026_11_09`](../mobile/id-aplikace-a-otisk.md#symbol-a031ff6669058fa5) — karta na jiné stránce.
- [`test_reset_heslo_je_jen_obal_backendu_2026_11_09`](#symbol-20eea13b92dec3d4) — Hlídá, že `reset-heslo` jen zavolá skript backendu v kontejneru a výstup nezachytává.
- [`test_reset_heslo_je_jen_obal_backendu_2026_11_09._R`](#symbol-ed9e4d9af6d573ef) — Náhradní výsledek procesu s `returncode` 0.
- [`test_reset_heslo_je_jen_obal_backendu_2026_11_09._run`](#symbol-8c5f27398c179b1d) — Náhrada `subprocess.run`, která volání jen zaznamená.
- [`test_reset_heslo_spatny_vstup_nic_nespusti_2026_11_09`](#symbol-9fd1c24742385fef) — Hlídá, že špatný vstup `reset-heslo` skončí STOP bez spuštění čehokoli.
- [`test_reset_heslo_bez_instalace_stop_2026_11_09`](#symbol-a212c6cf2a30fbef) — Hlídá, že `reset-heslo` bez `.env` skončí STOP.
- [`test_glucobite_py_ciste_ascii_2026_11_09`](#symbol-f7feb4fddb6e2d7e) — Hlídá, že `deploy/glucobite.py` obsahuje jen znaky ASCII.
- [`test_navod_zapomenute_heslo_verejny_text_2026_11_09`](#symbol-e7716d734721aac2) — Hlídá veřejný návod `docs/self-host/NAVOD-ZAPOMENUTE-HESLO.md`.
- [`test_r3_reset_heslo_vychozi_platnost_60_minut_2026_11_10`](#symbol-ff568c40c1fa4f16) — Hlídá rozhodnutí R3 (10. 11. 2026): bez `--platnost-minut` se předá 60.
- [`test_r3_reset_heslo_vychozi_platnost_60_minut_2026_11_10._R`](#symbol-4cfb056dbbd499f5) — Náhradní výsledek procesu s `returncode` 0.
- [`test_r3_navod_zapomenute_heslo_rika_60_minut_2026_11_10`](#symbol-9df6921a2e2cdb15) — Hlídá, že návod na zapomenuté heslo uvádí výchozí platnost 60 minut.

**`deploy/tests/test_run9_dohled_readme_secrety_2026_11_09.py`**

- [`_telo_funkce`](#symbol-b8d961242ab6078f) — Vyřízne text jedné funkce nejvyšší úrovně ze zdrojového kódu.
- [`_secrety_hlidace`](#symbol-0af57e75e89904bb) — Zjistí ze zdroje dohledu, které soubory tajemství hlídač vyžaduje a které jsou volitelné.
- [`test_hlidac_ma_povinne_prihlaseni_2026_11_09`](#symbol-2a6fe637ca15bdb8) — Pojistka testu: ověří, že hlídač ve zdroji opravdu vyžaduje webhook a přihlašovací soubory.
- [`test_readme_jmenuje_vsechny_soubory_hlidace_2026_11_09`](#symbol-f17f02466ba04722) — Hlídá, že README dohledu jmenuje všechny soubory tajemství hlídače.
- [`test_readme_rika_ze_bez_prihlaseni_upozorneni_nejdou_2026_11_09`](#symbol-89f22467ce65590b) — Hlídá, že řádek tabulky `GB_DOHLED_ALERTING` říká, že bez přihlašovacích souborů upozornění nejdou, a že návod říká, jak vznikne účet správce.
- [`test_compose_nepripojuje_neexistujici_potvrzenky_zaloh_2026_11_09`](#symbol-56f40d372f353edc) — Hlídá, že vzor compose nepřipojuje do dohledu soubory stavu záloh, které veřejná instalace nevyrábí.
- [`test_readme_vysvetluje_karty_zaloh_nevime_2026_11_09`](#symbol-23f6e9624c9a2fc5) — Hlídá, že README vysvětluje otazník („nevíme“) na kartách záloh stránky Systém.

**`deploy/tests/test_run9_navody_zaloha_data_a_obnova_2026_11_09.py`**

- [`_t`](#symbol-eb0c92980dbad72c) — Přečte soubor jako text.
- [`_bloky`](#symbol-f789717af2ab9d23) — Vrátí obsah bloků kódu `bash` a `text` z Markdownu.
- [`test_minipc_cron_zalohuje_i_data_2026_11_09`](#symbol-8108f2716ef11e7d) — Hlídá, že řádek cronu v návodu pro mini PC volá `zaloha.sh`.
- [`test_nas_planovac_zalohuje_i_data_2026_11_09`](#symbol-26831c31cac806de) — Hlídá, že úloha Plánovače v návodu pro NAS volá `zaloha.sh`.
- [`test_pi_flashka_pouziva_stejny_skript_2026_11_09`](#symbol-aeacb863d3390356) — Hlídá, že skript zálohy na flashku Raspberry Pi volá stejný `zaloha.sh`.
- [`test_navod_obnovy_existuje_a_vede_skriptem_2026_11_09`](#symbol-dc9a11e17bc0be76) — Hlídá návod na obnovu po havárii.
- [`test_navod_obnovy_verejna_pravidla_textu_2026_11_09`](#symbol-2aca6761bfb33801) — Hlídá pravidla veřejných textů v návodu na obnovu.
- [`test_deploy_readme_odkazuje_na_navody_2026_11_09`](#symbol-866f9ef91d6ba846) — Hlídá, že `deploy/README.md` odkazuje na šest návodů a krok 10 vede skripty zálohy a obnovy.

**`deploy/tests/test_run9_obnova_epocha_a_zaloha_2026_11_09.py`**

- [`_bash`](#symbol-7663cb500d4c61e0) — Najde bash pro spouštění shellových částí testu.
- [`_p`](#symbol-b096a175508803aa) — Převede cestu na text s dopřednými lomítky pro bash.
- [`_epocha`](#symbol-172ba867d4054fb3) — Spustí `posun_epochu_transakci` z `spolecne.sh` s falešnou databází a falešným `dc`.
- [`test_epocha_neni_potreba_kdyz_novy_citac_je_vys_2026_11_09`](#symbol-aab050234e1f3932) — Hlídá, že posun epochy se nedělá, když je nový čítač nad obnovenými daty.
- [`test_epocha_se_posune_nad_obnovena_data_2026_11_09`](#symbol-64de6a152a721451) — Hlídá posun epochy nad obnovená data a pořadí zastavení a startu databáze.
- [`test_epocha_uz_jednou_posunuta_jde_o_jednu_vys_2026_11_09`](#symbol-088065b50941d608) — Hlídá, že data už jednou posunutá (epocha 1) posunou epochu na 2.
- [`test_epocha_kdyz_posun_nezabere_skonci_chybou_2026_11_09`](#symbol-7a4f94de15e8fd36) — Hlídá, že nezabraný posun epochy skončí chybou se STOP.
- [`test_pg_resetwal_jen_s_prepinacem_e_2026_11_09`](#symbol-fb75de787adc3375) — Hlídá, že žádný shellový skript v `deploy/` nevolá `pg_resetwal` s jiným přepínačem než `-e`.
- [`_poradi`](#symbol-3eb37c42f4a991e4) — Ověří, že kotvy jsou v kódu skriptu (mimo komentářové řádky) přesně v daném pořadí.
- [`test_rozbal_posouva_epochu_po_obnove_a_pred_startem_2026_11_09`](#symbol-9dd5a1d78f5d8ec9) — Hlídá, že `rozbal.sh` posune epochu po obnově dat a před migrací a startem.
- [`test_obnova_ze_zalohy_posouva_epochu_po_obnove_a_pred_startem_2026_11_09`](#symbol-d0a02fa20a948087) — Hlídá pořadí kroků a pojistky `obnov_ze_zalohy.sh`.
- [`test_over_umi_bez_manifestu_2026_11_09`](#symbol-70f384ee5147100b) — Hlídá, že `over.sh` umí přepínač `--bez-manifestu`.
- [`_tgz`](#symbol-37997b9d2fbca38d) — Vyrobí v paměti archiv `tar.gz` ve tvaru zálohy `data/`.
- [`_zaloha`](#symbol-20819490e597cf27) — Spustí `zaloha.sh` s falešným dockerem v dočasném kořeni serveru.
- [`test_zaloha_obsahuje_databazi_i_data_a_kontroluje_je_2026_11_09`](#symbol-a8903d41aa4791cb) — Hlídá, že záloha obsahuje dump databáze i archiv dat a obojí zkontroluje.
- [`test_zaloha_prazdna_data_neni_ok_a_nic_nenecha_2026_11_09`](#symbol-9123b5397450a1ac) — Hlídá, že prázdný archiv dat není OK a nic nezůstane.
- [`test_zaloha_poskozeny_archiv_dat_neni_ok_2026_11_09`](#symbol-bd87c1087a88a287) — Hlídá, že poškozený archiv dat není OK.
- [`test_zaloha_necitelny_dump_neni_ok_2026_11_09`](#symbol-0b7aacba6ee3e8f4) — Hlídá, že nečitelný dump databáze není OK.
- [`test_zaloha_na_nepripojeny_disk_nic_nezapise_2026_11_09`](#symbol-692ac6db833c2ee1) — Hlídá, že s `--pripojeno` na nepřipojenou složku se nic nezapíše.
- [`test_zaloha_nebali_env_2026_11_09`](#symbol-ff3a4a6f9bd6667c) — Hlídá, že `zaloha.sh` nebalí `.env` a data bere přes kontejner.
- [`test_vr4_zaloha_pri_chybe_smaze_jen_vlastni_tmp_2026_11_10`](#symbol-2464ec91a64b4218) — Hlídá VR-4: při chybě zálohy se na sdílené složce smažou jen vlastní dnešní `.tmp`.
- [`test_vr4_zaloha_nemaze_hvezdickou_2026_11_10`](#symbol-6fd8b15e93fba35b) — Hlídá VR-4 textově: kód `zaloha.sh` nemaže `.tmp` hvězdičkou.

## `deploy/tests/test_run9_assetlinks_a_reset_hesla_2026_11_09.py`

RUN9 (9. 11. 2026) hlídá dvě části pomocníka `deploy/glucobite.py`. První je soubor `assetlinks.json` z otisku podpisového certifikátu APK (RUN9-APP-ID, varianta D): ID vlastního sestavení je předpona `ID_PREDPONA` a prvních 12 hexadecimálních znaků otisku malými písmeny; když ID v souboru nesedí, odkaz na obnovu hesla se otevře v prohlížeči místo v aplikaci. Druhá je příkaz `reset-heslo` (P1), který je jen obalem nad skriptem backendu v kontejneru a jeho výstup jde rovnou do terminálu. Testy načítají pomocníka přes `importlib`, příkazy volají přes `main` a spouštění procesů nahrazují.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_DEPLOY` (ř. 26): složka `deploy/`.
- `_REPO` (ř. 27): kořen repozitáře.
- `_OTISK_HEX` (ř. 29): vymyšlený testovací otisk jako 64 hexadecimálních znaků (stejný jako v mobilním testu RUN9).
- `_OTISK_DVOJ` (ř. 30): týž vymyšlený otisk ve tvaru velkých dvojic oddělených dvojtečkou.
- `_ID` (ř. 31): ID aplikace odvozené z vymyšleného otisku (předpona a 12 znaků).

**Anonymní funkce** (`lambda`, bez samostatné identity; popisuje je karta vlastníka): ř. 188 v `test_reset_heslo_je_jen_obal_backendu_2026_11_09`, ř. 208 v `test_reset_heslo_spatny_vstup_nic_nespusti_2026_11_09`, ř. 215 v `test_reset_heslo_bez_instalace_stop_2026_11_09`, ř. 250 v `test_r3_reset_heslo_vychozi_platnost_60_minut_2026_11_10`, ř. 251 v `test_r3_reset_heslo_vychozi_platnost_60_minut_2026_11_10`.

<a id="symbol-91b284572f2f9096"></a>

### `_cli`

`SYMBOL-91b284572f2f9096` · zdrojové řádky 34–38 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _cli():
```

**Účel:** Načte pomocníka `deploy/glucobite.py` jako modul, aby testy mohly volat jeho funkce.

**Vstupy a předpoklady:** Soubor `_DEPLOY / "glucobite.py"`.

**Výstup:** Nový objekt modulu `glucobite_cli_run9`.

**Postup a rozhodování:** `spec_from_file_location`, `module_from_spec` a `spec.loader.exec_module`; každé volání vytvoří čerstvý modul.

**Vedlejší účinky:** Vykoná kód nejvyšší úrovně pomocníka v procesu testu (importy, konstanty, definice); příkazy se nespouštějí.

**Chyby a meze:** Syntaktická chyba nebo chybějící soubor se projeví výjimkou při načtení.

**Volající a návaznosti:** Volají ji `test_otisk_v_obou_tvarech_2026_11_09`, `test_neplatny_otisk_odmitne_2026_11_09`, `test_id_z_otisku_skutecneho_certifikatu_2026_11_09`, `test_assetlinks_prikaz_sestavi_soubor_2026_11_09`, `test_assetlinks_prazdny_otisk_preskoci_s_vysvetlenim_2026_11_09`, `test_assetlinks_prepise_zastupny_vzor_bez_prepsat_2026_11_09`, `test_assetlinks_vyslovne_id_2026_11_09`, `test_install_s_otiskem_i_bez_2026_11_09`, `test_doctor_pozna_nesouhlas_id_a_otisku_2026_11_09`, `test_stejna_definice_jako_mobil_2026_11_09`, `test_reset_heslo_je_jen_obal_backendu_2026_11_09`, `test_reset_heslo_spatny_vstup_nic_nespusti_2026_11_09`, `test_reset_heslo_bez_instalace_stop_2026_11_09`, `test_r3_reset_heslo_vychozi_platnost_60_minut_2026_11_10`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 34–38 (spojených znakem LF, bez dekorátorů): `a3cab2e3d5c82f934b5ff86621fd55edaf082e49e93f31dc60ccf6d0e8bedcfa`.

<a id="symbol-9b9169a14a9f41f6"></a>

### `koren`

`SYMBOL-9b9169a14a9f41f6` · zdrojové řádky 42–44 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.fixture` (ř. 41).

```python
def koren(tmp_path: Path) -> Path:
```

**Účel:** Fixture: prázdný dočasný kořen instalace se vzorem `.env.example`.

**Vstupy a předpoklady:** `tmp_path` z pytestu; `.env.example` v kořeni repozitáře.

**Výstup:** Cesta k dočasné složce.

**Postup a rozhodování:** Zkopíruje `.env.example` do `tmp_path` a složku vrátí.

**Vedlejší účinky:** Zápis jen do dočasné složky testu.

**Chyby a meze:** Chybějící `.env.example` shodí přípravu fixture.

**Volající a návaznosti:** Pytest jako fixture pro `test_assetlinks_prikaz_sestavi_soubor_2026_11_09`, `test_assetlinks_prazdny_otisk_preskoci_s_vysvetlenim_2026_11_09`, `test_assetlinks_prepise_zastupny_vzor_bez_prepsat_2026_11_09`, `test_assetlinks_vyslovne_id_2026_11_09`, `test_install_s_otiskem_i_bez_2026_11_09`, `test_doctor_pozna_nesouhlas_id_a_otisku_2026_11_09`, `test_reset_heslo_je_jen_obal_backendu_2026_11_09`, `test_reset_heslo_spatny_vstup_nic_nespusti_2026_11_09`, `test_reset_heslo_bez_instalace_stop_2026_11_09`, `test_r3_reset_heslo_vychozi_platnost_60_minut_2026_11_10`.

**Životní cyklus:** Fixture s rozsahem funkce: nová pro každý test, který ji žádá. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 42–44 (spojených znakem LF, bez dekorátorů): `c461d7b0d53632261172b5b8dbfbd4d7be194c4f2ea4ab4552d8707e7c3e3b22`.

<a id="symbol-b3fd7d28f3bbb8aa"></a>

### `_al`

`SYMBOL-b3fd7d28f3bbb8aa` · zdrojové řádky 47–48 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _al(koren: Path) -> dict:
```

**Účel:** Přečte vytvořený `assetlinks.json` a vrátí jeho první záznam.

**Vstupy a předpoklady:** `koren`; soubor `deploy/nginx/public/assetlinks.json` v něm.

**Výstup:** Slovník prvního prvku pole JSON.

**Postup a rozhodování:** `json.loads` textu souboru a index 0.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Chybějící nebo neplatný soubor vyvolá výjimku.

**Volající a návaznosti:** Volají ji `test_assetlinks_prikaz_sestavi_soubor_2026_11_09`, `test_assetlinks_prepise_zastupny_vzor_bez_prepsat_2026_11_09`, `test_assetlinks_vyslovne_id_2026_11_09`, `test_install_s_otiskem_i_bez_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 47–48 (spojených znakem LF, bez dekorátorů): `af20a9d11f81011bd157303c299834c21b6ab0183744af33be5f3f1e05b58456`.

<a id="symbol-00f9573d7b8ebcbf"></a>

### `test_otisk_v_obou_tvarech_2026_11_09`

`SYMBOL-00f9573d7b8ebcbf` · zdrojové řádky 57–60 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 53).

```python
def test_otisk_v_obou_tvarech_2026_11_09(vstup):
```

**Účel:** Hlídá, že pomocník přijme otisk s dvojtečkami i bez nich a v různých zápisech.

**Vstupy a předpoklady:** Šest tvarů vymyšleného otisku: dvojice velkými a malými, souvislé hexadecimální znaky malými a velkými, s předponou `SHA256: ` a s mezerami a koncem řádku.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** `normalizuj_otisk` musí vrátit tvar `_OTISK_DVOJ` a `id_aplikace_z_otisku` musí vrátit `_ID`.

**Vedlejší účinky:** Žádné kromě načtení modulu.

**Chyby a meze:** Kontroluje jen vybrané zápisy; jiné oddělovače než dvojtečku netestuje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); parametry `vstup` z dekorátoru.

**Životní cyklus:** 6 případů parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 57–60 (spojených znakem LF, bez dekorátorů): `126f68233e73acc1f89cb4ca6bcef767bd0eb57d64f92e2e44e455cb741ce4fe`.

<a id="symbol-1d73246af46ebcf8"></a>

### `test_neplatny_otisk_odmitne_2026_11_09`

`SYMBOL-1d73246af46ebcf8` · zdrojové řádky 64–66 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 63).

```python
def test_neplatny_otisk_odmitne_2026_11_09(spatny):
```

**Účel:** Hlídá, že neplatný otisk skončí `ValueError`.

**Vstupy a předpoklady:** Pět případů: prázdný řetězec, dvě dvojice, otisk o znak kratší, otisk o bajt delší a 64 neplatných znaků.

**Výstup:** Test projde, když `normalizuj_otisk` vyvolá `ValueError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** `pytest.raises(ValueError)` kolem jednoho volání.

**Vedlejší účinky:** Žádné kromě načtení modulu.

**Chyby a meze:** Neověřuje text chyby.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); parametry `spatny` z dekorátoru.

**Životní cyklus:** 5 případů parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 64–66 (spojených znakem LF, bez dekorátorů): `f20f117daf686263499f77146aff33985ca65c31cf9db3e5cebb384743c06e14`.

<a id="symbol-68eb31e33a6b47db"></a>

### `test_id_z_otisku_skutecneho_certifikatu_2026_11_09`

`SYMBOL-68eb31e33a6b47db` · zdrojové řádky 69–73 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_id_z_otisku_skutecneho_certifikatu_2026_11_09():
```

**Účel:** Hlídá definici ID: SHA-256 bajtů certifikátu (jako `keytool` a Gradle), prvních 12 znaků malými písmeny.

**Vstupy a předpoklady:** Vymyšlené bajty certifikátu.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Spočte `hashlib.sha256(der).hexdigest()`, předá ho velkými písmeny do `id_aplikace_z_otisku` a čeká předponu ID a prvních 12 znaků otisku.

**Vedlejší účinky:** Žádné kromě načtení modulu.

**Chyby a meze:** Předponu porovnává s pevným řetězcem v testu, ne s konstantou `ID_PREDPONA`.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 69–73 (spojených znakem LF, bez dekorátorů): `d12cd50affab4c870e3cf4a501d23b1acf399fe13086a28821195906933a2965`.

<a id="symbol-c5e7d1ddc2cc4e27"></a>

### `test_assetlinks_prikaz_sestavi_soubor_2026_11_09`

`SYMBOL-c5e7d1ddc2cc4e27` · zdrojové řádky 76–91 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_assetlinks_prikaz_sestavi_soubor_2026_11_09(koren, capsys):
```

**Účel:** Hlídá, že příkaz `assetlinks` sestaví platný soubor a bez `--prepsat` nepřepíše jiný otisk.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`; `_OTISK_HEX`, `_OTISK_DVOJ` a druhý vymyšlený otisk.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** `main` s `assetlinks` a otiskem vrátí 0; soubor má `relation` `delegate_permission/common.handle_all_urls`, `namespace` `android_app`, `package_name` rovné `_ID` a jediný otisk ve tvaru dvojic; ID je ve výstupu. Stejný otisk v druhém zápisu vrátí 0. Jiný otisk bez `--prepsat` vrátí 2 a ID se nezmění; s `--prepsat` vrátí 0 a ID odpovídá novému otisku.

**Vedlejší účinky:** Zápis `assetlinks.json` do dočasného kořene.

**Chyby a meze:** Obsah hlášky STOP při odmítnutí nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 76–91 (spojených znakem LF, bez dekorátorů): `0d25f0d94b2dda501896b4c0f2cc61e544d69f1ade49ea9338c36128811865d6`.

<a id="symbol-c51f092441a0a853"></a>

### `test_assetlinks_prazdny_otisk_preskoci_s_vysvetlenim_2026_11_09`

`SYMBOL-c51f092441a0a853` · zdrojové řádky 94–99 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_assetlinks_prazdny_otisk_preskoci_s_vysvetlenim_2026_11_09(koren, capsys):
```

**Účel:** Hlídá, že `assetlinks` bez otisku krok jen vysvětlí a nic nezapíše.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** `main` s `assetlinks` bez argumentu vrátí 0; výstup obsahuje „PRESKOCENO“, „prohlizec“ a `assetlinks <otisk>`; soubor nevznikne.

**Vedlejší účinky:** Jen dočasný kořen.

**Chyby a meze:** Přesné znění vysvětlení nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 94–99 (spojených znakem LF, bez dekorátorů): `ef91835e3c392313fd40607153ca15c9aa54db5d6e73fd988236be406aaeaefe`.

<a id="symbol-5f28d287eb7520ec"></a>

### `test_assetlinks_prepise_zastupny_vzor_bez_prepsat_2026_11_09`

`SYMBOL-5f28d287eb7520ec` · zdrojové řádky 102–107 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_assetlinks_prepise_zastupny_vzor_bez_prepsat_2026_11_09(koren):
```

**Účel:** Hlídá, že kopii šablony se zástupným `CHANGE_ME` (README krok 4) přepíše i bez `--prepsat`.

**Vstupy a předpoklady:** Fixture `koren`; `deploy/assetlinks.json.template`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Zkopíruje šablonu na místo cílového souboru, `main` s `assetlinks` a otiskem vrátí 0 a `package_name` je `_ID`.

**Vedlejší účinky:** Zápis do dočasného kořene.

**Chyby a meze:** Testuje jen šablonu z repozitáře, ne ručně upravené soubory.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 102–107 (spojených znakem LF, bez dekorátorů): `c6a4adf43b7ccc47b380f755e60a34a0eaba7b08773700d03fe12819b87bfaff`.

<a id="symbol-8c692644a6b0523d"></a>

### `test_assetlinks_vyslovne_id_2026_11_09`

`SYMBOL-8c692644a6b0523d` · zdrojové řádky 110–115 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_assetlinks_vyslovne_id_2026_11_09(koren):
```

**Účel:** Hlídá přepínač `--id-aplikace`.

**Vstupy a předpoklady:** Fixture `koren`; vlastní platné ID a ID s mezerou.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** S platným vlastním ID vrátí `main` 0 a soubor ho nese. S neplatným ID vrátí 2 i s `--prepsat`.

**Vedlejší účinky:** Zápis do dočasného kořene.

**Chyby a meze:** Neověřuje, že soubor po odmítnutí zůstal beze změny.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 110–115 (spojených znakem LF, bez dekorátorů): `d38d67858e35fbe98386c5cde28c7093c05d03951329d5e0e028769c75e3d55b`.

<a id="symbol-b13e08011a593fa7"></a>

### `test_install_s_otiskem_i_bez_2026_11_09`

`SYMBOL-b13e08011a593fa7` · zdrojové řádky 118–132 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_install_s_otiskem_i_bez_2026_11_09(koren, capsys, tmp_path):
```

**Účel:** Hlídá, že `install` s `--otisk-apk` vytvoří i `assetlinks.json` a bez otisku krok jen vysvětlí.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`, `tmp_path`; zkušební adresa správce a doména.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** `install` s otiskem vrátí 0, `package_name` je `_ID` a výstup obsahuje „ID aplikace“ s ID. Ve druhém kořeni `k2` bez otisku vrátí 0, `.env` vznikne, výstup obsahuje „PRESKOCENO: assetlinks.json“ a soubor nevznikne.

**Vedlejší účinky:** Zápis `.env` a `assetlinks.json` jen do dočasných složek; nové tajné hodnoty vznikají jen tam.

**Chyby a meze:** Případ neplatného otisku při `install` netestuje (návratový kód viz FIND-D3-2651).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`, `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 118–132 (spojených znakem LF, bez dekorátorů): `77136e65b708c51db0458f9c0edb09cb5249cafe8e684e30fc47c13849fa66a5`.

<a id="symbol-5aa2b512a9a737c3"></a>

### `test_doctor_pozna_nesouhlas_id_a_otisku_2026_11_09`

`SYMBOL-5aa2b512a9a737c3` · zdrojové řádky 135–148 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_doctor_pozna_nesouhlas_id_a_otisku_2026_11_09(koren, capsys):
```

**Účel:** Hlídá kontrolu `_assetlinks_shoda`, kterou používá `doctor`.

**Vstupy a předpoklady:** Fixture `koren`, `capsys`; třída `Zprava` pomocníka.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Po `assetlinks` s otiskem dá `_assetlinks_shoda` 0 chyb a výstup „assetlinks.json je platny“. Po přepsání `package_name` na jiné ID dá 1 chybu a výstup „nesedi s otiskem“.

**Vedlejší účinky:** Přepis souboru v dočasném kořeni.

**Chyby a meze:** Volá funkci přímo, ne celý příkaz `doctor`.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `capsys`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 135–148 (spojených znakem LF, bez dekorátorů): `12a3cf978dd6b62d03f743025f9df904f94edfe9946534ffe7e295c0a8ac901f`.

<a id="symbol-4d4f7b29fdb74706"></a>

### `test_nginx_vzor_assetlinks_serviruje_ze_slozky_compose_2026_11_09`

`SYMBOL-4d4f7b29fdb74706` · zdrojové řádky 151–158 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_nginx_vzor_assetlinks_serviruje_ze_slozky_compose_2026_11_09():
```

**Účel:** Hlídá, že vzor nginx servíruje `assetlinks.json` ze složky, kterou vzor compose připojuje, a že kopie nejde do gitu.

**Vstupy a předpoklady:** `deploy/nginx.example.conf`, `deploy/docker-compose.example.yml`, `deploy/.gitignore`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Regulární výraz hledá blok `location = /.well-known/assetlinks.json` s `alias /etc/nginx/public/assetlinks.json;` a `default_type application/json;` uvnitř jedné složené závorky. Compose musí obsahovat připojení `./nginx/public:/etc/nginx/public:ro` a `.gitignore` řádek `nginx/public/assetlinks.json`.

**Vedlejší účinky:** Jen čtení souborů.

**Chyby a meze:** Textová kontrola; skutečné chování nginx neověřuje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 151–158 (spojených znakem LF, bez dekorátorů): `8cf44cbbcb8ba0e0302e35b1ec8af3a9666b7fb0ebc6f6a86890b3dd231b1334`.

Definice `test_stejna_definice_jako_mobil_2026_11_09` (ř. 161–169, `SYMBOL-a031ff6669058fa5`) už má významový záznam a kartu na stránce [ID aplikace z otisku klíče](../mobile/id-aplikace-a-otisk.md#symbol-a031ff6669058fa5); poloha i otisk souboru tam odpovídají HEAD. Tato inventura k ní doplnila jen raw záznam a kartu zde neopakuje.

<a id="symbol-20eea13b92dec3d4"></a>

### `test_reset_heslo_je_jen_obal_backendu_2026_11_09`

`SYMBOL-20eea13b92dec3d4` · zdrojové řádky 174–198 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_reset_heslo_je_jen_obal_backendu_2026_11_09(koren, monkeypatch):
```

**Účel:** Hlídá, že `reset-heslo` jen zavolá skript backendu v kontejneru a výstup nezachytává.

**Vstupy a předpoklady:** Fixture `koren`, `monkeypatch`; vymyšlený `.env` a prázdný `deploy/docker-compose.yml`; zkušební adresa a `--platnost-minut 15`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Anonymní funkce (ř. 188) nahradí `shutil.which` a vrací cestu k dockeru; `subprocess.run` nahradí vnořená `_run`. `main` vrátí 0. Zaznamenaný příkaz je `docker compose -f deploy/docker-compose.yml --env-file .env exec -T glucobite python scripts/reset_heslo.py` s adresou a `--platnost-minut 15`, `cwd` je kořen a chybí `capture_output` i `stdout`. Pokud je v repozitáři backend, musí existovat `backend/scripts/reset_heslo.py`.

**Vedlejší účinky:** Zápis jen do dočasného kořene; nic se nespouští.

**Chyby a meze:** Skutečný docker ani backend se nevolá; obsah skriptu backendu se nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `monkeypatch`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 174–198 (spojených znakem LF, bez dekorátorů): `41a4a21e29e65322d56f7b1ed6bd7a277a45a701a8550814f528a222755b2ddd`.

<a id="symbol-ed9e4d9af6d573ef"></a>

### `test_reset_heslo_je_jen_obal_backendu_2026_11_09._R`

`SYMBOL-ed9e4d9af6d573ef` · zdrojové řádky 181–182 · stav **NEPROVEDENO** · nová deterministická identita.

```python
class _R:
```

**Účel:** Náhradní výsledek procesu s `returncode` 0.

**Vstupy a předpoklady:** Žádné.

**Výstup:** Třída s atributem `returncode = 0`.

**Postup a rozhodování:** Jen atribut třídy.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nemá `stdout` ani `stderr`; stačí jen tam, kde pomocník čte návratový kód.

**Volající a návaznosti:** Jen uvnitř testu `test_reset_heslo_je_jen_obal_backendu_2026_11_09`; instanci vrací `_run`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 181–182 (spojených znakem LF, bez dekorátorů): `e023bb5df1f1b3a7e35b36fb528e9b338cd6d7c180fd500d5729b910c89f6679`.

<a id="symbol-8c5f27398c179b1d"></a>

### `test_reset_heslo_je_jen_obal_backendu_2026_11_09._run`

`SYMBOL-8c5f27398c179b1d` · zdrojové řádky 184–186 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _run(argv, **kw):
```

**Účel:** Náhrada `subprocess.run`, která volání jen zaznamená.

**Vstupy a předpoklady:** `argv` a klíčové argumenty.

**Výstup:** Instance `_R`.

**Postup a rozhodování:** Připojí dvojici `(argv, kw)` do seznamu `volani` a vrátí `_R()`.

**Vedlejší účinky:** Změní jen seznam v testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Jen uvnitř testu `test_reset_heslo_je_jen_obal_backendu_2026_11_09`; předá se do `monkeypatch.setattr` místo `subprocess.run`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 184–186 (spojených znakem LF, bez dekorátorů): `87ac44a22ae3336dff5d7f414ce6aa5b1ae9950794d08b4fe715164b2506e779`.

<a id="symbol-9fd1c24742385fef"></a>

### `test_reset_heslo_spatny_vstup_nic_nespusti_2026_11_09`

`SYMBOL-9fd1c24742385fef` · zdrojové řádky 206–210 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 201).

```python
def test_reset_heslo_spatny_vstup_nic_nespusti_2026_11_09(koren, monkeypatch, capsys, argv):
```

**Účel:** Hlídá, že špatný vstup `reset-heslo` skončí STOP bez spuštění čehokoli.

**Vstupy a předpoklady:** Tři případy: text bez tvaru e-mailu, platnost 500 minut a platnost 1 minuta.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Anonymní funkce (ř. 208) nahradí `subprocess.run` a při jakémkoli volání test shodí přes `pytest.fail`. `main` vrátí 2 a výstup obsahuje „STOP:“.

**Vedlejší účinky:** Žádné mimo dočasný kořen.

**Chyby a meze:** Přesné meze platnosti netestuje, jen dvě hodnoty mimo rozsah.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `monkeypatch`, `capsys`; parametry `argv` z dekorátoru.

**Životní cyklus:** 3 případy parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 206–210 (spojených znakem LF, bez dekorátorů): `d206c7bf946a07bc6e43ade044b009dfc5f63498d1cbeda33cf09d78cd812049`.

<a id="symbol-a212c6cf2a30fbef"></a>

### `test_reset_heslo_bez_instalace_stop_2026_11_09`

`SYMBOL-a212c6cf2a30fbef` · zdrojové řádky 213–217 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_reset_heslo_bez_instalace_stop_2026_11_09(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že `reset-heslo` bez `.env` skončí STOP.

**Vstupy a předpoklady:** Fixture `koren` bez `.env`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Anonymní funkce (ř. 215) shodí test při spuštění procesu. `main` vrátí 2 a výstup obsahuje „chybi .env“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící soubor compose zvlášť netestuje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `monkeypatch`, `capsys`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 213–217 (spojených znakem LF, bez dekorátorů): `410fc9b8242e9e62e7e0d17f1d21f40ec7290844c90a03ae95d533a2fe2673ca`.

<a id="symbol-f7feb4fddb6e2d7e"></a>

### `test_glucobite_py_ciste_ascii_2026_11_09`

`SYMBOL-f7feb4fddb6e2d7e` · zdrojové řádky 220–221 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_glucobite_py_ciste_ascii_2026_11_09():
```

**Účel:** Hlídá, že `deploy/glucobite.py` obsahuje jen znaky ASCII.

**Vstupy a předpoklady:** Bajty `deploy/glucobite.py`.

**Výstup:** Návrat None; při znaku mimo ASCII `UnicodeDecodeError`. Výsledek NOT_EXECUTED.

**Postup a rozhodování:** `read_bytes().decode("ascii")` bez aserce.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Selhání se projeví výjimkou dekódování, ne `AssertionError`.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 220–221 (spojených znakem LF, bez dekorátorů): `54a4b81ab6091f7c22d98f41b85482cc9944f8051dee8b78fe6f635834c21c5f`.

<a id="symbol-e7716d734721aac2"></a>

### `test_navod_zapomenute_heslo_verejny_text_2026_11_09`

`SYMBOL-e7716d734721aac2` · zdrojové řádky 224–236 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_navod_zapomenute_heslo_verejny_text_2026_11_09():
```

**Účel:** Hlídá veřejný návod `docs/self-host/NAVOD-ZAPOMENUTE-HESLO.md`.

**Vstupy a předpoklady:** Soubor návodu.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Když soubor návodu v repozitáři není (výřez bez dokumentace), test se přeskočí přes `pytest.skip`. Jinak text musí obsahovat příkaz `reset-heslo` se zkušební adresou, `--platnost-minut`, příkaz `assetlinks`, obě věty o aplikaci ve vývoji a kontaktní adresu projektu. V textu malými písmeny nesmí být zakázané fráze, zakázané slovo ze seznamu kontroly (přesný řetězec je ve zdroji testu), `/home/` ani cesta k profilu Windows se zpětným lomítkem (skládá se přes `chr(92)`, aby test nenašel sám sebe). Jiné e-mailové adresy než kontakt a zkušební adresa být nesmí.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Kontrola podřetězců; cestu k profilu Windows s dopředným lomítkem nehledá.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 224–236 (spojených znakem LF, bez dekorátorů): `4086c5e3c0c9189cd305529fd9a7750f151a8105ec6d493b574c07d5f5ef80ee`.

<a id="symbol-ff568c40c1fa4f16"></a>

### `test_r3_reset_heslo_vychozi_platnost_60_minut_2026_11_10`

`SYMBOL-ff568c40c1fa4f16` · zdrojové řádky 239–253 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_r3_reset_heslo_vychozi_platnost_60_minut_2026_11_10(koren, monkeypatch):
```

**Účel:** Hlídá rozhodnutí R3 (10. 11. 2026): bez `--platnost-minut` se předá 60.

**Vstupy a předpoklady:** Fixture `koren`, `monkeypatch`; vymyšlený `.env` a soubor compose.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Anonymní funkce (ř. 250) nahradí `shutil.which`, anonymní funkce (ř. 251) nahradí `subprocess.run`: zapíše `argv` a vrátí `_R()`. `main` s `reset-heslo` a adresou vrátí 0 a poslední dva argumenty jsou `--platnost-minut` a `60`.

**Vedlejší účinky:** Jen dočasný kořen.

**Chyby a meze:** Nic se nespouští; kontroluje jen sestavený příkaz.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `koren`, `monkeypatch`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cc18ceba` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 239–253 (spojených znakem LF, bez dekorátorů): `33f19e549b51e6eae140d76eab6def02855f31369f8058319c5873e90ff21d4a`.

<a id="symbol-4cfb056dbbd499f5"></a>

### `test_r3_reset_heslo_vychozi_platnost_60_minut_2026_11_10._R`

`SYMBOL-4cfb056dbbd499f5` · zdrojové řádky 247–248 · stav **NEPROVEDENO** · nová deterministická identita.

```python
class _R:
```

**Účel:** Náhradní výsledek procesu s `returncode` 0.

**Vstupy a předpoklady:** Žádné.

**Výstup:** Třída s atributem `returncode = 0`.

**Postup a rozhodování:** Jen atribut třídy.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Jen uvnitř testu `test_r3_reset_heslo_vychozi_platnost_60_minut_2026_11_10`; vrací ji anonymní náhrada `subprocess.run` (ř. 251).

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cc18ceba` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 247–248 (spojených znakem LF, bez dekorátorů): `e023bb5df1f1b3a7e35b36fb528e9b338cd6d7c180fd500d5729b910c89f6679`.

<a id="symbol-9df6921a2e2cdb15"></a>

### `test_r3_navod_zapomenute_heslo_rika_60_minut_2026_11_10`

`SYMBOL-9df6921a2e2cdb15` · zdrojové řádky 256–262 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_r3_navod_zapomenute_heslo_rika_60_minut_2026_11_10():
```

**Účel:** Hlídá, že návod na zapomenuté heslo uvádí výchozí platnost 60 minut.

**Vstupy a předpoklady:** `docs/self-host/NAVOD-ZAPOMENUTE-HESLO.md`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Když soubor návodu v repozitáři není (výřez bez dokumentace), test se přeskočí přes `pytest.skip`. Jinak text obsahuje „**60 minut**“ a „výchozí 60“ a neobsahuje „30 minut“ ani „výchozí 30“.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Kontrola podřetězců.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cc18ceba` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 256–262 (spojených znakem LF, bez dekorátorů): `39b2c551a59a166e7fc948f3b5d2bb1a75add8ce52b75a35dc42578f8c76208d`.

## `deploy/tests/test_run9_dohled_readme_secrety_2026_11_09.py`

RUN9-DOHLED-README (9. 11. 2026). Modelová situace: provozovatel zapne `GB_DOHLED_ALERTING=true` a do `deploy/dohled-secrets/` dá jen `ha-webhook-url`, jak dřív říkala tabulka v `deploy/README-dohled.md`; hlídač upozornění se ale bez `admin-username` a `admin-password` nespustí a zpráva nikdy nepřijde. Druhá past: karty záloh na stránce Systém ukazují otazník, protože veřejná instalace soubory stavu záloh nevyrábí a vzor compose je do dohledu nepřipojuje. Testy porovnávají README se zdrojem hlídače v `admin-dashboard/app/main.py` a se vzorem compose.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_DEPLOY` (ř. 21): složka `deploy/`.
- `_REPO` (ř. 22): kořen repozitáře.
- `_README` (ř. 23): `deploy/README-dohled.md`.
- `_COMPOSE` (ř. 24): `deploy/docker-compose.example.yml`.
- `_MAIN` (ř. 25): `admin-dashboard/app/main.py` (zdroj hlídače upozornění).

<a id="symbol-b8d961242ab6078f"></a>

### `_telo_funkce`

`SYMBOL-b8d961242ab6078f` · zdrojové řádky 28–31 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _telo_funkce(zdroj: str, jmeno: str) -> str:
```

**Účel:** Vyřízne text jedné funkce nejvyšší úrovně ze zdrojového kódu.

**Vstupy a předpoklady:** `zdroj` (text), `jmeno` funkce.

**Výstup:** Text od `def jmeno(` po další `def` nebo `async def` na začátku řádku, případně do konce.

**Postup a rozhodování:** `index` hlavičky, pak `re.search` s `re.M` od následujícího znaku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící funkce vyvolá `ValueError`. Dekorátor nebo komentář následující funkce zůstane ve výřezu; vnořené definice konec neurčují.

**Volající a návaznosti:** Volají ji `_secrety_hlidace`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3ec3ea02e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 28–31 (spojených znakem LF, bez dekorátorů): `65df31668a370e80d5f4f18fcd6c11dc66ce12b6481e208acbed881ce7633256`.

<a id="symbol-0af57e75e89904bb"></a>

### `_secrety_hlidace`

`SYMBOL-0af57e75e89904bb` · zdrojové řádky 34–38 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _secrety_hlidace() -> tuple[set[str], set[str]]:
```

**Účel:** Zjistí ze zdroje dohledu, které soubory tajemství hlídač vyžaduje a které jsou volitelné.

**Vstupy a předpoklady:** `_MAIN`; funkce `_build_alert_watcher`.

**Výstup:** Dvojice množin názvů (povinné, volitelné).

**Postup a rozhodování:** Z těla funkce vybere názvy v `read_runtime_secret("…")` a v `_optional_secret("…")` (malá písmena, číslice a pomlčka).

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Jiný způsob čtení tajemství (proměnná místo řetězce) by nenašel.

**Volající a návaznosti:** Volají ji `test_hlidac_ma_povinne_prihlaseni_2026_11_09`, `test_readme_jmenuje_vsechny_soubory_hlidace_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3ec3ea02e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 34–38 (spojených znakem LF, bez dekorátorů): `8efbb981af4898945eca58f2f728bcad8258c6ebb90196b8ccdc9df01dca502f`.

<a id="symbol-2a6fe637ca15bdb8"></a>

### `test_hlidac_ma_povinne_prihlaseni_2026_11_09`

`SYMBOL-2a6fe637ca15bdb8` · zdrojové řádky 41–45 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_hlidac_ma_povinne_prihlaseni_2026_11_09():
```

**Účel:** Pojistka testu: ověří, že hlídač ve zdroji opravdu vyžaduje webhook a přihlašovací soubory.

**Vstupy a předpoklady:** `_secrety_hlidace`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Množina povinných obsahuje `ha-webhook-url`, `admin-username` a `admin-password`; volitelných je aspoň jeden.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Statická textová analýza zdroje dohledu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3ec3ea02e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 41–45 (spojených znakem LF, bez dekorátorů): `7470ded5aac3544f66753b5912efa1f5049654def9f5a94baca287f4f9c8cf9f`.

<a id="symbol-f17f02466ba04722"></a>

### `test_readme_jmenuje_vsechny_soubory_hlidace_2026_11_09`

`SYMBOL-f17f02466ba04722` · zdrojové řádky 48–52 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_readme_jmenuje_vsechny_soubory_hlidace_2026_11_09():
```

**Účel:** Hlídá, že README dohledu jmenuje všechny soubory tajemství hlídače.

**Vstupy a předpoklady:** `_README`, `_secrety_hlidace`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Každý povinný i volitelný název musí být v README ve zpětných apostrofech; chybějící se vypíšou seřazené.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Neověřuje, zda README popisuje jejich význam správně.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3ec3ea02e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 48–52 (spojených znakem LF, bez dekorátorů): `cb7ad5104d32c5708bf830de242e6ff21924c4cf786caa331470c9650e690a30`.

<a id="symbol-89f22467ce65590b"></a>

### `test_readme_rika_ze_bez_prihlaseni_upozorneni_nejdou_2026_11_09`

`SYMBOL-89f22467ce65590b` · zdrojové řádky 55–62 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_readme_rika_ze_bez_prihlaseni_upozorneni_nejdou_2026_11_09():
```

**Účel:** Hlídá, že řádek tabulky `GB_DOHLED_ALERTING` říká, že bez přihlašovacích souborů upozornění nejdou, a že návod říká, jak vznikne účet správce.

**Vstupy a předpoklady:** `_README`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** První řádek se `GB_DOHLED_ALERTING` a svislou čarou musí obsahovat `admin-username` i `admin-password`; text musí obsahovat `create_dashboard_admin.py`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Když takový řádek chybí, vezme prázdný řetězec a test selže na první aserci.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3ec3ea02e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 55–62 (spojených znakem LF, bez dekorátorů): `7c8f4cafe218b584bac3800ccc0eae26cf8f5caadb82a73dd45e15bbbe7eaed7`.

<a id="symbol-56f40d372f353edc"></a>

### `test_compose_nepripojuje_neexistujici_potvrzenky_zaloh_2026_11_09`

`SYMBOL-56f40d372f353edc` · zdrojové řádky 65–72 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_compose_nepripojuje_neexistujici_potvrzenky_zaloh_2026_11_09():
```

**Účel:** Hlídá, že vzor compose nepřipojuje do dohledu soubory stavu záloh, které veřejná instalace nevyrábí.

**Vstupy a předpoklady:** `_COMPOSE`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Vyřízne službu `dohled` po kořenový klíč `volumes:`, vynechá komentářové řádky a čeká, že výřez neobsahuje `_status.json` ani `_failures.json`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Chybějící služba nebo klíč vyvolá `ValueError`.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3ec3ea02e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 65–72 (spojených znakem LF, bez dekorátorů): `68faa69e889461c1f0b6c575a68afb44b1e08972f54d6aabea3999566f53452c`.

<a id="symbol-23f6e9624c9a2fc5"></a>

### `test_readme_vysvetluje_karty_zaloh_nevime_2026_11_09`

`SYMBOL-23f6e9624c9a2fc5` · zdrojové řádky 75–80 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_readme_vysvetluje_karty_zaloh_nevime_2026_11_09():
```

**Účel:** Hlídá, že README vysvětluje otazník („nevíme“) na kartách záloh stránky Systém.

**Vstupy a předpoklady:** `_README`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Rozdělí text na odstavce (prázdný řádek nebo nová odrážka), vybere ty se „záloh“ a „Systém“ a aspoň jeden musí obsahovat ikonu otazníku a „nevíme“.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Zda je vysvětlení srozumitelné, nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3ec3ea02e` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 75–80 (spojených znakem LF, bez dekorátorů): `f78721e54d1d7e4bb276e773c7a4610c671739dca4519be91970d1734e7d70ee`.

## `deploy/tests/test_run9_navody_zaloha_data_a_obnova_2026_11_09.py`

RUN9-ZALOHA-DATA a RUN9-OBNOVA (9. 11. 2026): veřejné návody. Modelová situace: návody pro mini PC (cron) a Synology NAS (Plánovač úloh) zálohovaly každou noc jen databázi; po havárii disku se obnoví databáze, ale fotky jídel a dokumenty ze složky `data/` jsou pryč. Návod na obnovu po havárii neexistoval. Po opravě všechny tři návody volají stejný skript `deploy/stehovani/zaloha.sh`, nový návod `NAVOD-OBNOVA-PO-HAVARII.md` vede obnovu skriptem `obnov_ze_zalohy.sh` a `deploy/README.md` na návody odkazuje.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `KOREN` (ř. 20): kořen repozitáře.
- `SH` (ř. 21): složka `docs/self-host/`.

<a id="symbol-eb0c92980dbad72c"></a>

### `_t`

`SYMBOL-eb0c92980dbad72c` · zdrojové řádky 24–25 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _t(p: Path) -> str:
```

**Účel:** Přečte soubor jako text.

**Vstupy a předpoklady:** Cesta.

**Výstup:** Text (UTF-8).

**Postup a rozhodování:** `read_text(encoding="utf-8")`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Chybějící soubor vyvolá `FileNotFoundError`.

**Volající a návaznosti:** Volají ji `test_minipc_cron_zalohuje_i_data_2026_11_09`, `test_nas_planovac_zalohuje_i_data_2026_11_09`, `test_pi_flashka_pouziva_stejny_skript_2026_11_09`, `test_navod_obnovy_existuje_a_vede_skriptem_2026_11_09`, `test_navod_obnovy_verejna_pravidla_textu_2026_11_09`, `test_deploy_readme_odkazuje_na_navody_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 24–25 (spojených znakem LF, bez dekorátorů): `5965bcab47ea3b35bfdd7856f14bf316c6dae1d4c5cd35019d7d1854d4e824c5`.

<a id="symbol-f789717af2ab9d23"></a>

### `_bloky`

`SYMBOL-f789717af2ab9d23` · zdrojové řádky 28–29 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _bloky(text: str) -> list[str]:
```

**Účel:** Vrátí obsah bloků kódu `bash` a `text` z Markdownu.

**Vstupy a předpoklady:** Text.

**Výstup:** Seznam obsahů bloků.

**Postup a rozhodování:** `re.findall` s nenasytným vzorem přes řádky (`re.S`).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bloky jiných jazyků a bloky s odsazenou úvodní značkou nenajde.

**Volající a návaznosti:** Volají ji `test_minipc_cron_zalohuje_i_data_2026_11_09`, `test_nas_planovac_zalohuje_i_data_2026_11_09`, `test_pi_flashka_pouziva_stejny_skript_2026_11_09`, `test_navod_obnovy_existuje_a_vede_skriptem_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 28–29 (spojených znakem LF, bez dekorátorů): `a0b6280e9b8850b2358d96005e17e5bc0c657ec0f7a7f42587d740e158aabfa7`.

<a id="symbol-8108f2716ef11e7d"></a>

### `test_minipc_cron_zalohuje_i_data_2026_11_09`

`SYMBOL-8108f2716ef11e7d` · zdrojové řádky 32–37 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_minipc_cron_zalohuje_i_data_2026_11_09():
```

**Účel:** Hlídá, že řádek cronu v návodu pro mini PC volá `zaloha.sh`.

**Vstupy a předpoklady:** `NAVOD-MINIPC-UBUNTU.md`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Vybere bloky začínající časem cronu ve tvaru minuta, hodina a tři hvězdičky; aspoň jeden musí být, všechny obsahují `deploy/stehovani/zaloha.sh` a žádný `pg_dump`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Jiný zápis času cronu než denní by nenašel.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 32–37 (spojených znakem LF, bez dekorátorů): `e4746f762a4150f7dd0209556ec59e3b97c96caa3f2719268191b7a66a7c3e45`.

<a id="symbol-26831c31cac806de"></a>

### `test_nas_planovac_zalohuje_i_data_2026_11_09`

`SYMBOL-26831c31cac806de` · zdrojové řádky 40–46 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_nas_planovac_zalohuje_i_data_2026_11_09():
```

**Účel:** Hlídá, že úloha Plánovače v návodu pro NAS volá `zaloha.sh`.

**Vstupy a předpoklady:** `NAVOD-SYNOLOGY-NAS.md`, oddíl od „**B) Záloha“ po další číslovaný nadpis.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** V oddílu vybere bloky začínající `cd` do složky projektu na NAS; první musí obsahovat `bash deploy/stehovani/zaloha.sh` a doplnění `PATH` o `/usr/local/bin`; oddíl musí zmínit `glucobite-data-`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Chybějící nadpis oddílu vyvolá `IndexError`.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 40–46 (spojených znakem LF, bez dekorátorů): `4064c3f37d6016b7657432a74773f0e517ae24583955998746cfbb0d4436e4ff`.

<a id="symbol-aeacb863d3390356"></a>

### `test_pi_flashka_pouziva_stejny_skript_2026_11_09`

`SYMBOL-aeacb863d3390356` · zdrojové řádky 49–54 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_pi_flashka_pouziva_stejny_skript_2026_11_09():
```

**Účel:** Hlídá, že skript zálohy na flashku Raspberry Pi volá stejný `zaloha.sh`.

**Vstupy a předpoklady:** `NAVOD-ZALOHA-USB-A-SD.md`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Najde blok začínající `#!/bin/bash` se jménem `zaloha-usb.sh`; musí obsahovat `deploy/stehovani/zaloha.sh` a přepínač `--pripojeno` s přípojným bodem flashky. Text odkazuje na `NAVOD-OBNOVA-PO-HAVARII.md`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Kontrola podřetězců.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 49–54 (spojených znakem LF, bez dekorátorů): `61689224438a19b108176ac448fae9566e0807031a7ca3a61904ef50ac75652e`.

<a id="symbol-dc9a11e17bc0be76"></a>

### `test_navod_obnovy_existuje_a_vede_skriptem_2026_11_09`

`SYMBOL-dc9a11e17bc0be76` · zdrojové řádky 57–68 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_navod_obnovy_existuje_a_vede_skriptem_2026_11_09():
```

**Účel:** Hlídá návod na obnovu po havárii.

**Vstupy a předpoklady:** `NAVOD-OBNOVA-PO-HAVARII.md`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Některý blok začíná `bash deploy/stehovani/obnov_ze_zalohy.sh`; některý obsahuje `gpg -d` a `umask 077` (obnova `.env` ze zálohy klíčů s právy 600). Text obsahuje „glucobite.py install“ a varování „Nespouštěj“, slovo epocha a `pg_resetwal`. V ručním postupu je `--entrypoint pg_resetwal glucobite_db -e N` před dalším `$C up -d` a text zmiňuje `over.sh --bez-manifestu`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Chybějící kotva vyvolá `ValueError` z `index`.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 57–68 (spojených znakem LF, bez dekorátorů): `947faa1e62c57e4612f40b364807770bba47d9e4da7833e3d52f58365f6be854`.

<a id="symbol-2aca6761bfb33801"></a>

### `test_navod_obnovy_verejna_pravidla_textu_2026_11_09`

`SYMBOL-2aca6761bfb33801` · zdrojové řádky 71–79 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_navod_obnovy_verejna_pravidla_textu_2026_11_09():
```

**Účel:** Hlídá pravidla veřejných textů v návodu na obnovu.

**Vstupy a předpoklady:** `NAVOD-OBNOVA-PO-HAVARII.md`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text malými písmeny obsahuje obě věty o aplikaci ve vývoji, neobsahuje zakázané fráze ani kmen zakázaného slova ze seznamu kontroly, s výjimkou slova „certifikát“; e-mailové adresy jsou nejvýš kontaktní adresa projektu; každý řádek s `restore.sh` má značku ⛔.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Cesty k profilu uživatele Windows nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 71–79 (spojených znakem LF, bez dekorátorů): `20404b849d975eb3b9f758517f54ed49c7ded7588ec665279d815ec25e518a82`.

<a id="symbol-866f9ef91d6ba846"></a>

### `test_deploy_readme_odkazuje_na_navody_2026_11_09`

`SYMBOL-866f9ef91d6ba846` · zdrojové řádky 82–89 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_deploy_readme_odkazuje_na_navody_2026_11_09():
```

**Účel:** Hlídá, že `deploy/README.md` odkazuje na šest návodů a krok 10 vede skripty zálohy a obnovy.

**Vstupy a předpoklady:** `deploy/README.md`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** README obsahuje odkazy `../docs/self-host/` na návody obnovy, zapomenutého hesla, SMTP, průvodce dohledem, řešení potíží a stěhování. Krok 10 (od „10. 💾“ po další nadpis druhé úrovně) obsahuje `bash deploy/stehovani/zaloha.sh`, `obnov_ze_zalohy.sh` a slovo epocha.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Kontrola podřetězců; existenci odkazovaných souborů neověřuje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 82–89 (spojených znakem LF, bez dekorátorů): `15dc1ac02214972ceb9a253eb2ccc6075a8e4c82a0331d11456755f39b78e68e`.

## `deploy/tests/test_run9_obnova_epocha_a_zaloha_2026_11_09.py`

RUN9-OBNOVA a RUN9-ZALOHA-DATA (9. 11. 2026). Modelová situace 1: po obnově databáze ze zálohy do nového PostgreSQL nesou obnovené řádky čísla transakcí starého serveru, zatímco nový server je na mnohem nižším čísle; synchronizace s telefony podle nich řadí, takže telefon po obnově nové zápisy nevidí a nově nainstalovaný telefon nevidí obnovenou historii. Řešením je posun epochy transakcí (`pg_resetwal -e`) před startem backendu v `rozbal.sh` i `obnov_ze_zalohy.sh`. Modelová situace 2: denní záloha musí obsahovat databázi i `data/` a vadná záloha nesmí zůstat jako OK. Testy spouštějí shellové funkce přes bash s falešnými `db_sql`, `dc` a falešným programem `docker`; ostatní kontroly jsou textové.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `DEPLOY` (ř. 30): složka `deploy/`.
- `ST` (ř. 31): složka `deploy/stehovani/`.
- `_FALESNE` (ř. 51–68): shellový skript pro test epochy: načte `spolecne.sh`, vypne `set -e`, nahradí `db_sql` (dotaz s `gexec` vrátí nejvyšší číslo transakce z `FAKE_MAX`, dotaz `pg_current_xact_id` obsah souboru stavu), `db_sh` a `cekej_db` (vždy 0) a `dc` (zapisuje do logu a při `pg_resetwal -e N` uloží nový čítač, pokud `NEMEN` není `ano`); pak spustí `posun_epochu_transakci` v podshellu a vypíše `RC=`.
- `_FALESNY_DOCKER` (ř. 158–167): falešný program `docker` pro test `zaloha.sh`: `pg_dump` vypíše obsah `FAKE_DUMP` (nebo skončí 1), `pg_restore -l` ověří hlavičku `PGDMP` a vypíše dvě položky, `tar -czf` z `/app/data` vypíše `FAKE_DATA`, ostatní volání vrátí 0.

<a id="symbol-7663cb500d4c61e0"></a>

### `_bash`

`SYMBOL-7663cb500d4c61e0` · zdrojové řádky 34–43 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _bash() -> str:
```

**Účel:** Najde bash pro spouštění shellových částí testu.

**Vstupy a předpoklady:** `shutil.which` pro `git` a `bash`.

**Výstup:** Cesta k bash jako text.

**Postup a rozhodování:** Když je `git`, zkusí `bin/bash.exe` a `usr/bin/bash.exe` dvě úrovně nad ním (Git for Windows). Jinak vezme `bash` z `PATH`, pokud neleží v `system32` (spouštěč WSL).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Když bash není, test selže přes `pytest.fail`, ne přeskočením.

**Volající a návaznosti:** Volají ji `_epocha`, `_zaloha`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 34–43 (spojených znakem LF, bez dekorátorů): `03937b1dc432614656fbe1b09935430b79dc1a53d781f3166918ae756c887e12`.

<a id="symbol-b096a175508803aa"></a>

### `_p`

`SYMBOL-b096a175508803aa` · zdrojové řádky 46–47 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _p(cesta: Path) -> str:
```

**Účel:** Převede cestu na text s dopřednými lomítky pro bash.

**Vstupy a předpoklady:** `Path`.

**Výstup:** Text cesty.

**Postup a rozhodování:** `str(cesta).replace("\\", "/")`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Písmeno disku Windows nepřevádí na tvar MSYS.

**Volající a návaznosti:** Volají ji `_epocha`, `_zaloha`, `test_zaloha_na_nepripojeny_disk_nic_nezapise_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 46–47 (spojených znakem LF, bez dekorátorů): `f5cc3c3016a6cc79721940a563471f85bdf175f0959313c69ad4aa7d274e99b6`.

<a id="symbol-172ba867d4054fb3"></a>

### `_epocha`

`SYMBOL-172ba867d4054fb3` · zdrojové řádky 71–81 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _epocha(tmp_path: Path, max_txid: int, ted: int, nemen: bool = False):
```

**Účel:** Spustí `posun_epochu_transakci` z `spolecne.sh` s falešnou databází a falešným `dc`.

**Vstupy a předpoklady:** `tmp_path`, `max_txid` (nejvyšší číslo transakce v obnovených datech), `ted` (aktuální čítač), `nemen` (posun nezabere).

**Výstup:** Trojice (návratový kód z řádku `RC=`, stdout a stderr, obsah logu volání `dc`).

**Postup a rozhodování:** Zapíše soubor stavu a prázdný log, sestaví prostředí `ST`, `STAV`, `DCLOG`, `FAKE_MAX`, `NEMEN`, `GB_COMPOSE_FILE`, `GB_ENV_FILE` a `HOME` do dočasné složky a spustí `_bash()` s `_FALESNE` (limit 60 s).

**Vedlejší účinky:** Spouští bash s načteným `spolecne.sh`; zápisy jen do dočasné složky, skutečný docker ani databáze se nevolá.

**Chyby a meze:** Chybějící řádek `RC=` vyvolá `AttributeError`; překročení limitu `TimeoutExpired`.

**Volající a návaznosti:** Volají ji `test_epocha_neni_potreba_kdyz_novy_citac_je_vys_2026_11_09`, `test_epocha_se_posune_nad_obnovena_data_2026_11_09`, `test_epocha_uz_jednou_posunuta_jde_o_jednu_vys_2026_11_09`, `test_epocha_kdyz_posun_nezabere_skonci_chybou_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 71–81 (spojených znakem LF, bez dekorátorů): `caed991b044bf0eef9382bdae40fc9294749d7cc00af08e992963303b070a0b3`.

<a id="symbol-aab050234e1f3932"></a>

### `test_epocha_neni_potreba_kdyz_novy_citac_je_vys_2026_11_09`

`SYMBOL-aab050234e1f3932` · zdrojové řádky 84–88 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_epocha_neni_potreba_kdyz_novy_citac_je_vys_2026_11_09(tmp_path):
```

**Účel:** Hlídá, že posun epochy se nedělá, když je nový čítač nad obnovenými daty.

**Vstupy a předpoklady:** `_epocha` s nejvyšším číslem 700 a čítačem 5000.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Návratový kód 0, v logu není `pg_resetwal` a výstup obsahuje „neni potreba“.

**Vedlejší účinky:** Viz `_epocha`.

**Chyby a meze:** Falešná databáze; skutečné PostgreSQL se nezkouší.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 84–88 (spojených znakem LF, bez dekorátorů): `2761bea7b2c2e32fbc4c02fc16f8a5193d992a8dc7a4fefb57cddf8d49ca8500`.

<a id="symbol-64de6a152a721451"></a>

### `test_epocha_se_posune_nad_obnovena_data_2026_11_09`

`SYMBOL-64de6a152a721451` · zdrojové řádky 91–99 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_epocha_se_posune_nad_obnovena_data_2026_11_09(tmp_path):
```

**Účel:** Hlídá posun epochy nad obnovená data a pořadí zastavení a startu databáze.

**Vstupy a předpoklady:** `_epocha` s nejvyšším číslem 30000 a čítačem 900.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Návratový kód 0; log obsahuje `pg_resetwal glucobite_db -e 1 /var/lib/postgresql/data`; před ním je `stop glucobite_db` a po něm `up -d --no-deps glucobite_db`.

**Vedlejší účinky:** Viz `_epocha`.

**Chyby a meze:** Kontroluje jen zaznamenané příkazy falešného `dc`.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 91–99 (spojených znakem LF, bez dekorátorů): `bb108d5ffb016ffa435bcaef2db844f9b2acb8286d79ad8a78842f1276212a58`.

<a id="symbol-088065b50941d608"></a>

### `test_epocha_uz_jednou_posunuta_jde_o_jednu_vys_2026_11_09`

`SYMBOL-088065b50941d608` · zdrojové řádky 102–105 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_epocha_uz_jednou_posunuta_jde_o_jednu_vys_2026_11_09(tmp_path):
```

**Účel:** Hlídá, že data už jednou posunutá (epocha 1) posunou epochu na 2.

**Vstupy a předpoklady:** `_epocha` s nejvyšším číslem v epoše 1 a čítačem 800.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Návratový kód 0 a log obsahuje ` -e 2 `.

**Vedlejší účinky:** Viz `_epocha`.

**Chyby a meze:** Vyšší epochy netestuje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 102–105 (spojených znakem LF, bez dekorátorů): `4b8b04a277cebd965945ca7be1b4edfe2e88271e9d42162a07349acf46f78f0d`.

<a id="symbol-7a4f94de15e8fd36"></a>

### `test_epocha_kdyz_posun_nezabere_skonci_chybou_2026_11_09`

`SYMBOL-7a4f94de15e8fd36` · zdrojové řádky 108–111 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_epocha_kdyz_posun_nezabere_skonci_chybou_2026_11_09(tmp_path):
```

**Účel:** Hlídá, že nezabraný posun epochy skončí chybou se STOP.

**Vstupy a předpoklady:** `_epocha` s `nemen=True`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Návratový kód není 0 a výstup obsahuje „STOP“.

**Vedlejší účinky:** Viz `_epocha`.

**Chyby a meze:** Konkrétní nenulový kód nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 108–111 (spojených znakem LF, bez dekorátorů): `33462a5c1daeab3eb89ada8f21c3220e7eb05d36d23e94c3c0d524c48ea2d8ef`.

<a id="symbol-fb75de787adc3375"></a>

### `test_pg_resetwal_jen_s_prepinacem_e_2026_11_09`

`SYMBOL-fb75de787adc3375` · zdrojové řádky 114–119 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_pg_resetwal_jen_s_prepinacem_e_2026_11_09():
```

**Účel:** Hlídá, že žádný shellový skript v `deploy/` nevolá `pg_resetwal` s jiným přepínačem než `-e`.

**Vstupy a předpoklady:** Všechny soubory `*.sh` pod `deploy/` (rekurzivně).

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro nekomentářové řádky s `pg_resetwal` vybere přepínače za ním a jejich množina musí být podmnožinou `{-e}`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Komentář za kódem na stejném řádku se počítá jako kód; přepínače na pokračovacím řádku nevidí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 114–119 (spojených znakem LF, bez dekorátorů): `dbd557db670e02361f5084f8416748a3993f694ffcbe0a590729dbc3a5e3dbc9`.

<a id="symbol-3eb37c42f4a991e4"></a>

### `_poradi`

`SYMBOL-3eb37c42f4a991e4` · zdrojové řádky 122–129 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _poradi(skript: Path, *kotvy: str) -> None:
```

**Účel:** Ověří, že kotvy jsou v kódu skriptu (mimo komentářové řádky) přesně v daném pořadí.

**Vstupy a předpoklady:** Cesta ke skriptu a kotvy.

**Výstup:** None; při chybě `AssertionError` s názvem skriptu a kotvou.

**Postup a rozhodování:** Vynechá řádky začínající `#`, pak hledá každou kotvu od konce předchozí.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Kotva v komentáři za kódem by se započítala.

**Volající a návaznosti:** Volají ji `test_rozbal_posouva_epochu_po_obnove_a_pred_startem_2026_11_09`, `test_obnova_ze_zalohy_posouva_epochu_po_obnove_a_pred_startem_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 122–129 (spojených znakem LF, bez dekorátorů): `ebdaaf040cbd553da84f727a5fce0208f9936fbb668672f8c9ce1642727c54e2`.

<a id="symbol-9dd5a1d78f5d8ec9"></a>

### `test_rozbal_posouva_epochu_po_obnove_a_pred_startem_2026_11_09`

`SYMBOL-9dd5a1d78f5d8ec9` · zdrojové řádky 132–134 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_rozbal_posouva_epochu_po_obnove_a_pred_startem_2026_11_09():
```

**Účel:** Hlídá, že `rozbal.sh` posune epochu po obnově dat a před migrací a startem.

**Vstupy a předpoklady:** `rozbal.sh`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** `_poradi`: „obnova /app/data selhala“, řádek `posun_epochu_transakci`, `alembic` přes `--entrypoint` s `upgrade head`, řádek `dc up -d >/dev/null`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Textová kontrola pořadí, ne běh skriptu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 132–134 (spojených znakem LF, bez dekorátorů): `4e0a853e1f13236ab932ffcb2390d9dc9275922584023e681b9bfea2186ad9bb`.

<a id="symbol-d0a02fa20a948087"></a>

### `test_obnova_ze_zalohy_posouva_epochu_po_obnove_a_pred_startem_2026_11_09`

`SYMBOL-d0a02fa20a948087` · zdrojové řádky 137–148 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_obnova_ze_zalohy_posouva_epochu_po_obnove_a_pred_startem_2026_11_09():
```

**Účel:** Hlídá pořadí kroků a pojistky `obnov_ze_zalohy.sh`.

**Vstupy a předpoklady:** `obnov_ze_zalohy.sh`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** `_poradi` s `pg_restore -U` na začátku a dále stejné kotvy jako u `rozbal.sh`. Řádek „NENI prazdna … --prepsat-db.“ končí kódem 10; skript zná oba tvary archivu dat (`-C /app data` i `-C /app/data`); za druhým oddělovačem `# ====` není `glucobite.py install`; skript zmiňuje `over.sh` a `--bez-manifestu`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Textová kontrola.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 137–148 (spojených znakem LF, bez dekorátorů): `5dd0613dabc233cb13a72cf497dd1b646a697982118ae4d73dfeea580ee1afaa`.

<a id="symbol-70f384ee5147100b"></a>

### `test_over_umi_bez_manifestu_2026_11_09`

`SYMBOL-70f384ee5147100b` · zdrojové řádky 151–154 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_over_umi_bez_manifestu_2026_11_09():
```

**Účel:** Hlídá, že `over.sh` umí přepínač `--bez-manifestu`.

**Vstupy a předpoklady:** `over.sh`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text obsahuje `--bez-manifestu) BEZ_MANIFESTU=ano` a „K3 preskoceno“.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Textová kontrola.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 151–154 (spojených znakem LF, bez dekorátorů): `25f954840450e09418b38ed77119d3c836b003d30136b54bda846c1bf629cb98`.

<a id="symbol-37997b9d2fbca38d"></a>

### `_tgz`

`SYMBOL-37997b9d2fbca38d` · zdrojové řádky 170–176 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _tgz(soubory: dict[str, bytes]) -> bytes:
```

**Účel:** Vyrobí v paměti archiv `tar.gz` ve tvaru zálohy `data/`.

**Vstupy a předpoklady:** Slovník jméno → bajty.

**Výstup:** Bajty archivu.

**Postup a rozhodování:** Přidá položku složky `./` a pak každý soubor s velikostí podle obsahu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Volají ji `test_zaloha_obsahuje_databazi_i_data_a_kontroluje_je_2026_11_09`, `test_zaloha_prazdna_data_neni_ok_a_nic_nenecha_2026_11_09`, `test_zaloha_poskozeny_archiv_dat_neni_ok_2026_11_09`, `test_zaloha_necitelny_dump_neni_ok_2026_11_09`, `test_zaloha_na_nepripojeny_disk_nic_nezapise_2026_11_09`, `test_vr4_zaloha_pri_chybe_smaze_jen_vlastni_tmp_2026_11_10`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 170–176 (spojených znakem LF, bez dekorátorů): `055af548b0c97b0e4ea8ac40e62877c68d933e7ceaed3affa627d2eb9168db01`.

<a id="symbol-20819490e597cf27"></a>

### `_zaloha`

`SYMBOL-20819490e597cf27` · zdrojové řádky 179–195 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _zaloha(tmp_path: Path, *, data: bytes, dump: bytes = b"PGDMP-vymysleny-dump", extra=(), env_navic=None):
```

**Účel:** Spustí `zaloha.sh` s falešným dockerem v dočasném kořeni serveru.

**Vstupy a předpoklady:** `tmp_path`, bajty archivu `data`, bajty `dump` (výchozí s hlavičkou `PGDMP`), další argumenty `extra`, doplňkové prostředí `env_navic`.

**Výstup:** Trojice (návratový kód, stdout a stderr, cílová složka).

**Postup a rozhodování:** Zapíše `_FALESNY_DOCKER` jako `bin/docker`, soubory dumpu a dat, prázdný `deploy/docker-compose.yml` a `.env` s vymyšleným heslem. Do prostředí dá `GB_ROOT`, `FAKE_DUMP`, `FAKE_DATA`, `HOME` a `PATH` s falešným dockerem na začátku a spustí `bash zaloha.sh --cil` do složky `zalohy` (limit 120 s).

**Vedlejší účinky:** Spouští bash a skript `zaloha.sh`; zápisy jen do dočasné složky.

**Chyby a meze:** Na Windows `chmod` nic nezmění; spoléhá na bash z `_bash`. Překročení limitu vyvolá `TimeoutExpired`.

**Volající a návaznosti:** Volají ji `test_zaloha_obsahuje_databazi_i_data_a_kontroluje_je_2026_11_09`, `test_zaloha_prazdna_data_neni_ok_a_nic_nenecha_2026_11_09`, `test_zaloha_poskozeny_archiv_dat_neni_ok_2026_11_09`, `test_zaloha_necitelny_dump_neni_ok_2026_11_09`, `test_zaloha_na_nepripojeny_disk_nic_nezapise_2026_11_09`, `test_vr4_zaloha_pri_chybe_smaze_jen_vlastni_tmp_2026_11_10`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 179–195 (spojených znakem LF, bez dekorátorů): `554fd95b9f09e73584aa72f8d10b5fcbb3dc35a61b5de4eefa87c0253f18741b`.

<a id="symbol-a8903d41aa4791cb"></a>

### `test_zaloha_obsahuje_databazi_i_data_a_kontroluje_je_2026_11_09`

`SYMBOL-a8903d41aa4791cb` · zdrojové řádky 198–206 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_zaloha_obsahuje_databazi_i_data_a_kontroluje_je_2026_11_09(tmp_path):
```

**Účel:** Hlídá, že záloha obsahuje dump databáze i archiv dat a obojí zkontroluje.

**Vstupy a předpoklady:** `_zaloha` s archivem dvou souborů.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Návratový kód 0; v cíli jsou právě dva soubory: `.dump` s předponou `glucobite-2` a `.tar.gz` s předponou `glucobite-data-`. Výstup hlásí OK s počtem 2 položek u obou a archiv obsahuje vymyšlenou fotku.

**Vedlejší účinky:** Viz `_zaloha`.

**Chyby a meze:** Falešný docker; skutečný dump se netvoří.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 198–206 (spojených znakem LF, bez dekorátorů): `ff46f5cfa17d8393fa0e7a90764cdb5b05ecb7d8535a731d10351986ad06a976`.

<a id="symbol-9123b5397450a1ac"></a>

### `test_zaloha_prazdna_data_neni_ok_a_nic_nenecha_2026_11_09`

`SYMBOL-9123b5397450a1ac` · zdrojové řádky 209–213 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_zaloha_prazdna_data_neni_ok_a_nic_nenecha_2026_11_09(tmp_path):
```

**Účel:** Hlídá, že prázdný archiv dat není OK a nic nezůstane.

**Vstupy a předpoklady:** `_zaloha` s archivem bez souborů.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Návratový kód 1, výstup obsahuje „STOP“ a `data/`; v cíli není archiv dat ani `.tmp`.

**Vedlejší účinky:** Viz `_zaloha`.

**Chyby a meze:** Zda zůstal dump databáze, nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 209–213 (spojených znakem LF, bez dekorátorů): `39b77dcff9c2d50ea55da4e2d600614ff7aade52090e214ff475ab9ba276537f`.

<a id="symbol-bd87c1087a88a287"></a>

### `test_zaloha_poskozeny_archiv_dat_neni_ok_2026_11_09`

`SYMBOL-bd87c1087a88a287` · zdrojové řádky 216–219 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_zaloha_poskozeny_archiv_dat_neni_ok_2026_11_09(tmp_path):
```

**Účel:** Hlídá, že poškozený archiv dat není OK.

**Vstupy a předpoklady:** `_zaloha` s prvními 60 bajty archivu.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Návratový kód 1; v cíli není archiv dat ani `.tmp`.

**Vedlejší účinky:** Viz `_zaloha`.

**Chyby a meze:** Text hlášky nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 216–219 (spojených znakem LF, bez dekorátorů): `d5c7c4816ed8950579e2fce244fb6dbf33f2021cfe58ba315ae0417b1c1b9f97`.

<a id="symbol-0b7aacba6ee3e8f4"></a>

### `test_zaloha_necitelny_dump_neni_ok_2026_11_09`

`SYMBOL-0b7aacba6ee3e8f4` · zdrojové řádky 222–226 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_zaloha_necitelny_dump_neni_ok_2026_11_09(tmp_path):
```

**Účel:** Hlídá, že nečitelný dump databáze není OK.

**Vstupy a předpoklady:** `_zaloha` s dumpem bez hlavičky `PGDMP`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Návratový kód 1, výstup obsahuje „databaze“; v cíli není `.dump` ani `.tmp`.

**Vedlejší účinky:** Viz `_zaloha`.

**Chyby a meze:** Falešný `pg_restore -l` kontroluje jen hlavičku.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 222–226 (spojených znakem LF, bez dekorátorů): `537865735fe25b1f753ce05972174a53cae4c86c4d653005ef0a383b5dbd614f`.

<a id="symbol-692ac6db833c2ee1"></a>

### `test_zaloha_na_nepripojeny_disk_nic_nezapise_2026_11_09`

`SYMBOL-692ac6db833c2ee1` · zdrojové řádky 229–233 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_zaloha_na_nepripojeny_disk_nic_nezapise_2026_11_09(tmp_path):
```

**Účel:** Hlídá, že s `--pripojeno` na nepřipojenou složku se nic nezapíše.

**Vstupy a předpoklady:** `_zaloha` s `--pripojeno` na neexistující složku.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Návratový kód 1, výstup obsahuje „neni pripojeny“ a cíl neexistuje nebo je prázdný.

**Vedlejší účinky:** Viz `_zaloha`.

**Chyby a meze:** Skutečný přípojný bod se nezkouší.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 229–233 (spojených znakem LF, bez dekorátorů): `ca2e95844d37eb55c2ea2df0991b69357e8074e37e958803766f501c184fdc76`.

<a id="symbol-ff3a4a6f9bd6667c"></a>

### `test_zaloha_nebali_env_2026_11_09`

`SYMBOL-ff3a4a6f9bd6667c` · zdrojové řádky 236–240 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_zaloha_nebali_env_2026_11_09():
```

**Účel:** Hlídá, že `zaloha.sh` nebalí `.env` a data bere přes kontejner.

**Vstupy a předpoklady:** `zaloha.sh`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Kód bez komentářových řádků neobsahuje `.env` mimo `$GB_ENV_FILE` a obsahuje `dc exec -T "$GB_SVC_BACKEND" tar -czf - -C /app/data .`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Textová kontrola.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0cac95330` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 236–240 (spojených znakem LF, bez dekorátorů): `ac06d4e154fa089ba71a57a9a1f0d8025212cbc3107b058a18d4ed2716a9ad29`.

<a id="symbol-2464ec91a64b4218"></a>

### `test_vr4_zaloha_pri_chybe_smaze_jen_vlastni_tmp_2026_11_10`

`SYMBOL-2464ec91a64b4218` · zdrojové řádky 243–252 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_vr4_zaloha_pri_chybe_smaze_jen_vlastni_tmp_2026_11_10(tmp_path):
```

**Účel:** Hlídá VR-4: při chybě zálohy se na sdílené složce smažou jen vlastní dnešní `.tmp`.

**Vstupy a předpoklady:** Cíl s cizím `.tmp` a starším `glucobite-stara.tmp`; `_zaloha` s poškozeným archivem.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Návratový kód 1; cizí soubor má původní obsah, starší soubor zůstal a nezůstal žádný `glucobite-2*.tmp` ani `glucobite-data-*.tmp`.

**Vedlejší účinky:** Viz `_zaloha`.

**Chyby a meze:** Testuje jen jeden typ chyby.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `tmp_path`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `fd3d7ba49` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 243–252 (spojených znakem LF, bez dekorátorů): `39f60190d1f9f369dcc7973d1ab1ccb35f7420fc4385f42cc7e7977bd54bdda4`.

<a id="symbol-6fd8b15e93fba35b"></a>

### `test_vr4_zaloha_nemaze_hvezdickou_2026_11_10`

`SYMBOL-6fd8b15e93fba35b` · zdrojové řádky 255–258 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_vr4_zaloha_nemaze_hvezdickou_2026_11_10():
```

**Účel:** Hlídá VR-4 textově: kód `zaloha.sh` nemaže `.tmp` hvězdičkou.

**Vstupy a předpoklady:** `zaloha.sh`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Kód bez komentářových řádků neobsahuje `"$CIL"/*.tmp` ani `*.tmp`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Textová kontrola.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `fd3d7ba49` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 255–258 (spojených znakem LF, bez dekorátorů): `ebcde002674720b85c33156481f550029bbd24d03396bb7078970e828fffe887`.
