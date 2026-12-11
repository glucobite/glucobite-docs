# Pomocník vlastního serveru `deploy/glucobite.py` a testy P2

`deploy/glucobite.py` je pomocník pro vlastní server ve veřejném rozložení instalace podle `deploy/README.md`. Spouští se na hostiteli z kořene klonu repozitáře příkazem `python3 deploy/glucobite.py <příkaz>` a potřebuje jen standardní knihovnu Pythonu. Na revizích popsaných touto stránkou měl sedm příkazů: `install`, `doctor`, `dohled-klic`, `assetlinks`, `reset-heslo`, `backup` a `update`. Na HEAD `f9b3b0dcc` (25. 11. 2026) přibyly `nainstaluj` a `ssh-jen-klicem` a `doctor` má volbu `--oprav`; karty jejich definic zde zatím nejsou, postup popisují [první server](../../instalace/prvni-server.md) a [zálohy](../../provoz/zalohy.md). Tato stránka popisuje všech 58 jeho definic a 23 definic testového modulu `deploy/tests/test_p2_backup_update_2026_11_10.py`, který hlídá příkazy `backup` a `update`. Poslední oddíl doplňuje sedm definic testového modulu z 13. 11. 2026, který hlídá STOP z `assetlinks` v příkazu `install`.

[Reference](../README.md) · [Zálohy a veřejné rozložení `deploy/`](../../provoz/zalohy.md) · [Obnova hesla správcem a verze serveru](../backend/obnova-hesla-a-verze-serveru.md) · [ID aplikace z otisku klíče](../mobile/id-aplikace-a-otisk.md) · [Skripty stěhování](deploy-stehovani.md) · [Provozní testy](deploy-testy-provoz.md) · [Testy RUN9 pomocníka, obnovy a záloh](deploy-testy-run9.md) · [Testy návodů a podkladů webu](deploy-testy-navody.md)

## Původ a způsob čtení

Celý zdroj obou souborů byl přečten ve stavu HEAD `bee0ab97b`. Tabulka, polohy karet a otisky uvádějí stav na HEAD `a623160ba` (složka `deploy/` je beze změny od `828e9871a`): testový modul se od `bee0ab97b` nezměnil, `glucobite.py` měl tehdy 793 řádků.

| Soubor | Řádků | SHA-256 (po převodu konců řádků na LF) |
|---|---|---|
| `deploy/glucobite.py` | 1100 | `7f0ca058a8335e08de1f8f3253a25c88df8d8a6a4bd3109d0c09f6642f9af996` |
| `deploy/tests/test_p2_backup_update_2026_11_10.py` | 228 | `ad4b823290d84cb189b99093c73cf2fcabeedc10c45d18cc55869d0000547071` |

`glucobite.py` přibyl commitem `ae2a0fd9a` (4. 11. 2026, Run7) a testový modul commitem `92dd7db27` (10. 11. 2026, P2). Testový modul naposledy změnil `b1fae5e01` (RUN10 B, 13. 11. 2026, ZK-2), `glucobite.py` naposledy `562be10e6` (17. 11. 2026) a před ním `2e686dc1d` (13. 11. 2026). Commit `b1fae5e01` přidal do `update` kontrolu odpojeného HEAD (na HEAD `fa3bffa2d` ř. 990–998) a s ní test z 13. 11. 2026 (ř. 162–173). Tyto commity včetně `b1fae5e01` jsou předky revize `1dae80729`, ze které projekt podle evidence nasadil 18. 11. 2026 backend 1.56.0. V téže revizi jsou i pozdější změny `glucobite.py` z `2e686dc1d` (13. 11. 2026) a `562be10e6` (17. 11. 2026); popisují je odstavec níže a karty dotčených funkcí. Pomocník se ale nespouští v kontejneru backendu, nýbrž na hostiteli z klonu repozitáře, takže nasazení backendu o jeho verzi na konkrétním serveru nic nedokládá. U každé definice je uveden commit, ze kterého její řádky pocházejí (git blame).

**Změny z 20. 11. 2026 (`94be2cb83`, `f838dd1ad`).** Commit `94be2cb83` (backend 1.56.3) změnil v `glucobite.py` funkce `_navrat` a `update` a přidal konstantu `OBRAZ_DOHLED`: návrat přes `git reset --keep`, schování a návrat obrazu dohledu, výpis postupu návratu i po úspěchu a v ukázce a nová hláška STOP na odpojeném HEAD. Commit `f838dd1ad` (backend 1.56.4) přidal kontrolu obrazu nginx (bezpečnostní chyby NGINX2Root): konstanty `NGINX_OPRAVENO` a `NGINX_MINIMUM`, funkce `nginx_obraz_verze`, `nginx_zranitelny` a `_nginx_obraz` a v `doctor` jejich volání. V revizi `fef5eabe5` (složka `deploy/` shodná s `54018eb58`) má soubor 1169 řádků a SHA-256 (po převodu konců řádků na LF) `a0ff169aa461db363a3404859283d0793d0d60f6880362509255d22f267b630e`. Polohy a otisky karet `glucobite.py` uvádějí stav v této revizi; těla ostatních 52 definic jsou bajtově stejná jako v revizi `e1cd233a8`, definice od `verdikt_disku` po `doctor` jsou o 44 řádků níž, od `dohled_klic` po `reset_heslo` o 45, od `backup` po `_navrat` o 46, `update` o 55 a `main` o 69. Testový modul P2 změnil commit `94be2cb83` jen v jednom očekávání (`git reset --keep` místo `git checkout` v testu selhaného sestavení); jeho karty popisuje dřívější stav.

**Změna z 13. 11. 2026 (`2e686dc1d`).** Commit `2e686dc1d` změnil v `glucobite.py` jen funkci `install` (FIND-D3-2651): za kontrolu e-mailu přidal 16 řádků a za volání `assetlinks` 4 řádky. Na HEAD `2e686dc1d` má soubor 813 řádků a SHA-256 (po převodu konců řádků na LF) `ef8b9d1186aed824c2ad60af0eefcbdda69a5c983cb30cd29eac96af42c99de9`. Karta `install` popisuje tělo ve stavu na HEAD `2e686dc1d`; na HEAD `a623160ba` je beze změny o 4 řádky níž (ř. 104–186). Ostatních 40 definic má na HEAD `2e686dc1d` bajtově stejné tělo. 8 definic před `install` má stejné řádky; 32 definic za ní a deklarace modulu od `ID_PREDPONA` (ve stavu `bee0ab97b` ř. 452–579) jsou na HEAD `2e686dc1d` o 20 řádků níž. Karty, oddíl Deklarace a anonymní funkce uvádějí polohy na HEAD `a623160ba`. U 36 definic, jejichž tělo se od `bee0ab97b` nezměnilo, a u `install` se proti dřívějšímu stavu karty změnila jen čísla řádků; otisky zůstávají stejné. Commit `2e686dc1d` je předkem revize `1dae80729` backendu 1.56.0 (nasazen 18. 11. 2026). Týž commit přidal testový modul `deploy/tests/test_install_assetlinks_stop_2026_11_13.py`; popisuje ho poslední oddíl stránky.

Hranice definic určil vlastní řádkový lexer nad textem blobu (řetězce, závorky, komentáře a odsazení), ne parser aplikace; polohy jsou ručně zkontrolované. Definicí se rozumí funkce, třída, metoda i vnořená funkce. **Žádný zde popsaný příkaz, test ani import nebyl vykonán (NOT_EXECUTED).** Hodnoty tajemství, adresy serverů a kontaktní údaje se na stránce neuvádějí.

## Obsah složky `deploy/`

Složka má na HEAD `bee0ab97b` 38 souborů a na HEAD `2e686dc1d` 39 (přibyl testový modul z 13. 11. 2026). Na HEAD `a623160ba` jich má 40: commit `562be10e6` (17. 11. 2026) přidal testový modul `test_vm_doctor_2026_11_17.py`. Tabulka uvádí počty řádků na HEAD `a623160ba`; od té doby změnil commit `2de86dc6b` (19. 11. 2026) `README-dohled.md`, jehož řádek tabulky uvádí stav v revizi `e1cd233a8`. Commity z 20. 11. 2026 změnily `README.md`, `docker-compose.example.yml` a `glucobite.py` a přidaly testové moduly `test_nginx_nginx2root_2026_11_20.py` a `test_vm_navrat_po_aktualizaci_2026_11_20.py`; jejich řádky tabulky uvádějí stav v revizi `fef5eabe5`. Ostatní řádky uvádějí stav na HEAD `a623160ba`. `README.md` v kroku aktualizace nově vypisuje postup návratu přes `git reset --keep` (návrat jen obrazu, bez změny databáze; s dohledem i obraz dohledu) a minimum nginx 1.30.7 s návodem, jak ve vlastní kopii `deploy/docker-compose.yml` přepsat řádek `image:` podle vzoru a nginx spustit znovu; vzor `docker-compose.example.yml` má obraz `nginx:1.30.7-alpine` připnutý digestem `@sha256:…` místo `nginx:1.25-alpine`. `README.md` naposledy změnil commit `2e9812c44` (16. 11. 2026): v kroku 1 přibyly poznámky, že pomocník `install` nevyplní `OFF_CONTACT`, a že vzor má darování dat zapnuté (`DONATION_ENABLED=true`), a v tabulce návodů přibyl odkaz na návod nastavení serveru pro správce. `README-dohled.md` naposledy změnil commit `2de86dc6b` (19. 11. 2026): u kontroly `/ready` přidal hodnotu `unreachable` pole `backend_auth` (backend v posledním cyklu neodpověděl, výpadek nebo restart; dohled 1.18.1) a u `unknown` už neuvádí nedostupný backend. Předtím ho změnil commit `562be10e6` (17. 11. 2026): vysvětlení pole `backend_auth` (`ok`, `unauthenticated`, `unknown`) a jedné zprávy hlídače po spuštění. Sloupec „Definice“ uvádí počet funkcí, tříd a metod v souborech Python podle stejného lexeru; sloupec „Identity“ počet identit v registru po této inventuře.

| Soubor | Druh | Řádků | Definice | Identity |
|---|---|---|---|---|
| `deploy/.gitignore` | seznam ignorovaných | 5 | — | — |
| `deploy/README-dohled.md` | Markdown | 115 | — | — |
| `deploy/README.md` | Markdown | 217 | — | — |
| `deploy/assetlinks.json.template` | šablona | 12 | — | — |
| `deploy/docker-compose.example.yml` | vzor Compose | 138 | — | — |
| `deploy/glucobite.py` | Python | 1169 (na `bee0ab97b` 793, na `2e686dc1d` 813, na `a623160ba` 1100) | 58 | 58 |
| `deploy/nginx.example.conf` | vzor nginx | 164 | — | — |
| `deploy/stehovani/README.md` | Markdown | 66 | — | — |
| `deploy/stehovani/obnov_ze_zalohy.sh` | shell | 154 | — | — |
| `deploy/stehovani/over.sh` | shell | 138 | — | — |
| `deploy/stehovani/over_sifrovani.py` | Python | 110 | 3 | 3 |
| `deploy/stehovani/pomocnik.py` | Python | 87 | 3 | 3 |
| `deploy/stehovani/rozbal.sh` | shell | 263 | — | — |
| `deploy/stehovani/spolecne.sh` | shell | 319 | — | — |
| `deploy/stehovani/zabal.sh` | shell | 170 | — | — |
| `deploy/stehovani/zaloha.sh` | shell | 82 | — | — |
| `deploy/tests/test_a8_stehovani_bez_terminalu_2026_11_05.py` | Python | 63 | 4 | 4 |
| `deploy/tests/test_deploy_cli_2026_11_04.py` | Python | 192 | 17 | 17 |
| `deploy/tests/test_install_assetlinks_stop_2026_11_13.py` | Python | 92 | 7 | 7 |
| `deploy/tests/test_k7_35_dohled_klic_prava_kontejneru_2026_11_05.py` | Python | 184 | 16 | 16 |
| `deploy/tests/test_k7_36_doctor_nginx_komentare_2026_11_05.py` | Python | 94 | 8 | 8 |
| `deploy/tests/test_k7_37_zaloha_dat_pres_kontejner_2026_11_05.py` | Python | 47 | 4 | 4 |
| `deploy/tests/test_k7_38_stehovani_treti_misto_dohledu_2026_11_05.py` | Python | 120 | 11 | 11 |
| `deploy/tests/test_k7_39_dockerfile_vrstvy_2026_11_05.py` | Python | 62 | 5 | 5 |
| `deploy/tests/test_nginx_nginx2root_2026_11_20.py` | Python | 126 | 12 | 12 |
| `deploy/tests/test_p2_backup_update_2026_11_10.py` | Python | 228 | 23 | 23 |
| `deploy/tests/test_run9_assetlinks_a_reset_hesla_2026_11_09.py` | Python | 262 | 24 | 24 |
| `deploy/tests/test_run9_dohled_readme_secrety_2026_11_09.py` | Python | 80 | 7 | 7 |
| `deploy/tests/test_run9_n2_navod_apk_do_telefonu_2026_11_09.py` | Python | 44 | 4 | 4 |
| `deploy/tests/test_run9_n3_navod_aktualizace_aplikace_2026_11_09.py` | Python | 44 | 4 | 4 |
| `deploy/tests/test_run9_n4_navod_dohled_pruvodce_2026_11_09.py` | Python | 44 | 4 | 4 |
| `deploy/tests/test_run9_n5_navod_upozorneni_webhook_2026_11_09.py` | Python | 44 | 4 | 4 |
| `deploy/tests/test_run9_n6_navod_email_smtp_2026_11_09.py` | Python | 44 | 4 | 4 |
| `deploy/tests/test_run9_n7_navod_reseni_potizi_2026_11_09.py` | Python | 44 | 4 | 4 |
| `deploy/tests/test_run9_navody_zaloha_data_a_obnova_2026_11_09.py` | Python | 89 | 8 | 8 |
| `deploy/tests/test_run9_obnova_epocha_a_zaloha_2026_11_09.py` | Python | 258 | 22 | 22 |
| `deploy/tests/test_run9_pi5_boot_zdroj_2026_11_09.py` | Python | 37 | 4 | 4 |
| `deploy/tests/test_run9_w_briefy_web_2026_11_09.py` | Python | 44 | 4 | 4 |
| `deploy/tests/test_run9b_kolo5_podklady_web_2026_11_10.py` | Python | 79 | 7 | 7 |
| `deploy/tests/test_run9b_n_report_lekar_a_varianty_2026_11_10.py` | Python | 39 (na `e1cd233a8` 87) | 2 | 2 |
| `deploy/tests/test_vm_doctor_2026_11_17.py` | Python | 241 | 21 | 21 |
| `deploy/tests/test_vm_navrat_po_aktualizaci_2026_11_20.py` | Python | 163 | 14 | 14 |

Ostatních 23 souborů Python (179 definic) dostalo identity inventurou N3-DEP (13. 11. 2026, HEAD `bee0ab97b`) a všech 38 souborů složky má položku v `manifest-current.json`; FIND-D3-2650 je tím vyřešený. Testový modul z 13. 11. 2026 dostal sedm identit v dávce U-01 a položku v `manifest-current.json` v dávce U-13c. Dva testové moduly z 20. 11. 2026 (`test_nginx_nginx2root_2026_11_20.py` a `test_vm_navrat_po_aktualizaci_2026_11_20.py`) popisuje stránka [Testy a soubory vydání serveru z 20. a 23. 11. 2026: diakritika zprávy, nginx, návrat po aktualizaci a vydání sestavy](../testy/opravy-serveru-20261120-diakritika-zpravy-nginx-navrat-a-vydani-sestavy.md). Testový modul `test_vm_doctor_2026_11_17.py` dostal 21 identit a položku v manifestu v dávce U-10; jeho definice popisuje stránka [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md). Jejich definice popisují stránky [Skripty Python nástroje stěhování](deploy-stehovani.md) (`over_sifrovani.py` a `pomocnik.py`), [Provozní testy](deploy-testy-provoz.md) (Run7 a RUN8), [Testy RUN9 pomocníka, obnovy a záloh](deploy-testy-run9.md) a [Testy veřejných návodů a podkladů webu](deploy-testy-navody.md). Jedna z definic, test shody ID s mobilem, má kartu na stránce [ID aplikace z otisku klíče](../mobile/id-aplikace-a-otisk.md#symbol-a031ff6669058fa5).

## Deklarace modulu `glucobite.py`

- `KOREN` (ř. 37): kořen repozitáře odvozený od umístění souboru; výchozí hodnota skrytého přepínače `--koren`.
- `ZASTUPNA_DOMENA` (ř. 38): zástupná doména ze vzorů; `install` ji odmítne a `doctor` ji hledá v `nginx.conf`.
- `SLABE` (ř. 39): čtyři známé slabé řetězce (zástupná hodnota ze vzoru a obecná slova pro heslo), které `doctor` nepřipustí v hesle správce.
- `DOHLED_UID` (ř. 41): uživatel 10001, pod kterým běží kontejner dohledu.
- `JE_POSIX` (ř. 42): zda běží na Linuxu nebo macOS; jen tam se kontrolují a nastavují práva.
- `RUCNI_PRAVA` (ř. 43–44): dva příkazy `sudo chown` a `sudo chmod` pro ruční opravu práv souboru klíče dohledu.
- `ID_PREDPONA` a `ID_HEX` (ř. 759–760): předpona ID vlastního sestavení aplikace a počet hexadecimálních znaků otisku, které se k ní připojí (12).
- `ASSETLINKS_CESTA` (ř. 761): `deploy/nginx/public/assetlinks.json`.
- `_PROC_OTISK` (ř. 762–765): vysvětlení, co bez otisku certifikátu nefunguje a kde otisk najít.
- `ZALOHA_SH` (ř. 880): `deploy/stehovani/zaloha.sh`.
- `OBRAZ_BACKEND` a `OBRAZ_ZALOZNI_TAG` (ř. 881–882): název obrazu backendu podle vzoru compose a značka `pred-aktualizaci`, pod kterou `update` schová starý obraz.
- `COMPOSE` (ř. 883): začátek příkazů `docker compose` se souborem `deploy/docker-compose.yml` a `--env-file .env`.
- `VERSE_INFO_PY` (ř. 884–886): krátký program Pythonu pro krok 7 aktualizace; uvnitř kontejneru backendu se zeptá na `/api/v1/version-info` a vypíše verzi rozhraní.

Commity z 20. 11. 2026 přidaly tři deklarace (řádky v revizi `fef5eabe5`; ostatní deklarace uvedené výše jsou tam od `GB` po `FORMAT_PS` o 44 řádků, od `ID_PREDPONA` po `OBRAZ_BACKEND` o 45 a od `OBRAZ_ZALOZNI_TAG` o 46 řádků níž):

- `NGINX_OPRAVENO` (ř. 458): první opravený patch pro větve 1.30 (7) a 1.31 (9); větve od 1.32 jsou opravené.
- `NGINX_MINIMUM` (ř. 459): `1.30.7`, minimum, které `_nginx_obraz` uvádí v radě.
- `OBRAZ_DOHLED` (ř. 927): název obrazu dohledu `glucobite-dohled` ze stejného projektu compose; `update` s `--dohled` ho schová pod značkou `pred-aktualizaci` a návrat ho vrací.

Testový modul má dvě deklarace: `_DEPLOY` (ř. 20, složka `deploy/`) a `_REPO` (ř. 21, kořen repozitáře).

Těchto 17 deklarací nemá samostatnou identitu v registru. Jsou popsané zde jako seskupené konstanty modulu a nepočítají se mezi definice.

Commit `562be10e6` (17. 11. 2026) přidal devět dalších deklarací modulu (řádky na HEAD `fa3bffa2d`):

- `SLOZKA_MISTO_SOUBORU` (ř. 340–343): vysvětlení pro chybu, kdy Docker místo chybějícího souboru sám vytvořil složku a nginx pak padá ve smyčce; obsahuje postup opravy se zástupnou cestou `{c}`.
- `_SOUBOR_V_KONTEJNERU` (ř. 344): regulární výraz přípon `conf`, `html`, `json`, `pem`, `key`, `crt`, `txt`, `yaml` a `yml`, podle kterých `slozky_misto_souboru_v_compose` pozná, že cíl připojení v kontejneru je soubor.
- `GB` (ř. 456): 1024³ bajtů.
- `DISK_CHYBA_POD_GB`, `DISK_POZOR_POD_GB` a `DISK_POZOR_POD_PROCENT` (ř. 457–459): prahy volného místa pro `verdikt_disku`, tedy 1 GB pro chybu a 5 GB nebo 10 % kapacity pro upozornění.
- `CERT_POZOR_POD_DNY` (ř. 460): 21 dní do konce platnosti certifikátu; pod touto hranicí `_cert_vysledek` upozorní, stejně jako poplach dohledu.
- `OCEKAVANE_SLUZBY` (ř. 461): služby compose `glucobite`, `glucobite_db` a `nginx`, které `vyhodnot_kontejnery` kontroluje vždy.
- `FORMAT_PS` (ř. 638): formát výpisu `docker ps` se službou compose, stavem a popisem stavu oddělenými tabulátorem.

Ani těchto devět deklarací nemá samostatnou identitu a nepočítají se mezi definice.

## Anonymní funkce

Anonymní funkce (`lambda`) nemají samostatnou identitu. Popisují je karty definic, ve kterých leží: v `glucobite.py` ř. 56 v `_skupina_hostitele` a ř. 168 v `install` (ve stavu `bee0ab97b` ř. 52 a 148, na HEAD `2e686dc1d` ř. 52 a 164), v testovém modulu 14 (ř. 46, 46, 53, 55, 87, 97, 104, 111, 167, 178, 186, 195, 207, 217).

## Přehled definic

### Pomocník `glucobite.py`

- [`_chown`](#symbol-a6998dc438a167a3) — Tenký obal nad `os.chown`: změní vlastníka a skupinu souboru.
- [`_skupina_hostitele`](#symbol-0c68c06e00e3854b) — Určí číselnou skupinu běžného uživatele hostitele, aby soubor klíče dohledu dál četl `doctor` i `zabal.sh`, i když příkaz běží přes sudo.
- [`_vlastnik_a_prava`](#symbol-405fe063813301fc) — Vrátí vlastníka, skupinu a přístupová práva souboru nebo složky.
- [`_kontejner_precte`](#symbol-74b02421f9cca43e) — Rozhodne, zda uživatel kontejneru dohledu (UID = GID = 10001) má k souboru nebo složce dané právo.
- [`_fernet_klic`](#symbol-443dd610392bb310) — Vyrobí nový náhodný šifrovací klíč ve stejném tvaru, jaký vrací `Fernet.generate_key()`, bez knihovny cryptography.
- [`_je_fernet`](#symbol-f157f91cbdf1862e) — Zkontroluje tvar šifrovacího klíče: URL-safe base64, který dává přesně 32 bajtů.
- [`nacti_env`](#symbol-18abbc5f09ffdaef) — Načte soubor `.env` do slovníku název → hodnota.
- [`_zapis_tajne`](#symbol-8d8ce77e5a28ce92) — Bezpečně zapíše nový soubor s tajným obsahem: jen pro vlastníka a nikdy přes existující soubor.
- [`install`](#symbol-4b3127371d2243a1) — Vytvoří soubor `.env` vlastního serveru z `.env.example` s vlastními náhodnými klíči a hesly. Existující `.env` nikdy nepřepíše.
- [`Zprava`](#symbol-b957ae31bb72b733) — Sběrač výsledků příkazu `doctor`: počítá chyby a upozornění a vypisuje řádky OK, CHYBA a POZOR.
- [`Zprava.__init__`](#symbol-77d9155ebf24c6e7) — Vynuluje čítače chyb a upozornění.
- [`Zprava.ok`](#symbol-4295990488be087f) — Vypíše řádek úspěšné kontroly.
- [`Zprava.chyba`](#symbol-77b214a7425cc7ef) — Zaznamená a vypíše chybu instalace i s důvodem.
- [`Zprava.varuj`](#symbol-c385788b13441e25) — Zaznamená a vypíše upozornění i s důvodem.
- [`_docker`](#symbol-ce1fe5712c88edbc) — Zkontroluje, že je k dispozici Docker s pluginem Compose v2.
- [`_env`](#symbol-315b2b57d4836be0) — Zkontroluje `.env` v kořeni repozitáře bez vypisování hodnot.
- [`_data_klic_prazdny`](#symbol-3a3cd0c16817ec2f) — Při prázdném `DATA_ENCRYPTION_KEY` vysvětlí, z jakého klíče backend odvozuje šifrování dokumentů a pseudonymy.
- [`_soubory`](#symbol-ba267bf5557e188a) — Zkontroluje soubory a složky veřejného rozložení `deploy/`, které server potřebuje.
- [`slozky_misto_souboru_v_compose`](#symbol-bba1cf777f187288) — Najde relativní připojení (bind mount) v compose, kde je cíl v kontejneru soubor, ale na hostiteli leží složka.
- [`_assetlinks_shoda`](#symbol-e0cf5b8c104fd382) — Ověří, že ID aplikace v `assetlinks.json` odpovídá otisku podpisového certifikátu ve stejném souboru.
- [`_service_key`](#symbol-4804439011684597) — Zkontroluje volitelný soubor klíče dohledu: zda ho kontejner dohledu přečte a zda souhlasí s `.env`.
- [`_bez_komentare`](#symbol-51405e6f2c2ddffd) — Vrátí řádek konfigurace nginx bez komentáře, aby se zástupná doména v komentáři nepočítala.
- [`radky_se_zastupnou_domenou`](#symbol-0e63a6418e81a954) — Najde řádky konfigurace nginx, kde zůstala zástupná doména ve skutečné direktivě.
- [`verejny_port_nginx`](#symbol-edc3a5044871d9d4) — Zjistí z textu compose port hostitele, na který je namapován HTTPS port 443 nginx.
- [`_port`](#symbol-9ee93ce182f9d0d9) — Při serveru mimo port 443 (například NAS) zkontroluje, že `PUBLIC_BASE_URL` nese stejný port jako nginx.
- [`nginx_obraz_verze`](#symbol-2709461c1f4cb03b) — Najde v textu compose obraz nginx a jeho číslo verze.
- [`nginx_zranitelny`](#symbol-9c1df8398efaad0e) — Rozhodne, zda je verze nginx starší než oprava chyb NGINX2Root.
- [`_nginx_obraz`](#symbol-2eed027131cf5c2a) — Kontrola příkazu `doctor`: upozorní na starý obraz nginx ve vlastní kopii `deploy/docker-compose.yml`.
- [`verdikt_disku`](#symbol-64a0b9db6df8968f) — Ohodnotí volné místo na disku jako `chyba`, `pozor` nebo `ok`.
- [`_disk`](#symbol-20ab138959a2db39) — Kontrola `doctor` pro volné místo na disku: pro repozitář a na Linuxu i pro data Dockeru.
- [`cesty_certifikatu`](#symbol-47d52e5928e8dfaf) — Vypíše cesty k certifikátům z direktiv `ssl_certificate` v konfiguraci nginx.
- [`server_name_nginx`](#symbol-194724dce67d6eee) — Najde první skutečný název serveru v konfiguraci nginx.
- [`konec_platnosti_pem`](#symbol-652d0776b73cca3f) — Zjistí konec platnosti certifikátu z PEM souboru (jen veřejný certifikát, ne klíč).
- [`konec_platnosti_z_portu`](#symbol-66d0bb876a883009) — Zeptá se běžícího nginx na certifikát, když soubor na hostiteli nejde přečíst (soubory Let’s Encrypt čte jen root).
- [`_cert_vysledek`](#symbol-5278e328ff645cdf) — Zapíše výsledek kontroly platnosti jednoho certifikátu.
- [`_certifikat`](#symbol-5586bef332d8f73f) — Kontrola `doctor` pro platnost certifikátů TLS z `deploy/nginx.conf`.
- [`stav_kontejneru`](#symbol-9945d466e4b4f514) — Převede výpis `docker ps` na slovník služba → (stav, popis stavu).
- [`_projekt_compose`](#symbol-d0ae0308d2a6a0a8) — Zjistí název projektu compose pro filtr `docker ps`.
- [`vyhodnot_kontejnery`](#symbol-80098257402b5b96) — Ohodnotí stav kontejnerů služeb compose.
- [`_kontejnery`](#symbol-8453386fbb52fe88) — Kontrola `doctor` pro stav kontejnerů projektu compose.
- [`doctor`](#symbol-f167a65c6a93b151) — Příkaz `doctor`: jen čte instalaci vlastního serveru a u každého problému řekne proč.
- [`dohled_klic`](#symbol-c31ad879c094e0ab) — Příkaz `dohled-klic`: zapíše klíč dohledu z `.env` do `deploy/dohled-secrets/service-key` a zpřístupní ho kontejneru dohledu.
- [`_zpristupni_dohledu`](#symbol-2f3c5e5917fdbccf) — Nastaví práva souboru klíče tak, aby ho přečetl kontejner dohledu (UID 10001) a běžný uživatel, ale nikdo další.
- [`_prava_rucne`](#symbol-e1f537344e726bd2) — Vypíše upozornění, že soubor klíče je zapsán, ale kontejner dohledu ho zatím nepřečte, a ruční opravu.
- [`normalizuj_otisk`](#symbol-f12a65921b175e89) — Převede otisk SHA-256 podpisového certifikátu z běžných zápisů na tvar dvojic velkých hexadecimálních znaků oddělených dvojtečkou.
- [`id_aplikace_z_otisku`](#symbol-efe6e1a4e18ba940) — Odvodí ID vlastního sestavení aplikace z otisku podpisového certifikátu.
- [`sestav_assetlinks`](#symbol-00d0a319690f71d0) — Sestaví obsah `assetlinks.json`, podle kterého Android otevře odkaz obnovy hesla přímo v aplikaci.
- [`assetlinks`](#symbol-d5af90b0d39e48e0) — Příkaz `assetlinks`: z otisku certifikátu APK vyrobí `deploy/nginx/public/assetlinks.json`.
- [`reset_heslo_prikaz`](#symbol-0f1e1d3a31ff882c) — Sestaví příkaz, který v kontejneru backendu spustí obnovu hesla správcem.
- [`reset_heslo`](#symbol-28607b9468d2f3d5) — Příkaz `reset-heslo`: na serveru bez odchozí pošty vydá jednorázový kód pro obnovu zapomenutého hesla. Logiku dělá skript backendu.
- [`_instalace_ok`](#symbol-a20c5869118f6ac7) — Společná vstupní kontrola příkazů `backup` a `update`: existuje instalace veřejného rozložení a potřebné programy.
- [`zaloha_prikaz`](#symbol-00ff017b6b269862) — Sestaví příkaz pro zálohovací skript veřejného rozložení.
- [`backup`](#symbol-a49622efbb066e30) — Příkaz `backup`: záloha databáze a složky `data/` s kontrolou čitelnosti. Celou práci deleguje na `deploy/stehovani/zaloha.sh`.
- [`_krok`](#symbol-2be3cb5b92f2cae0) — Vypíše záhlaví kroku aktualizace ve tvaru „[n/7] text“.
- [`_spust`](#symbol-cf6e41f58864cd4e) — Spustí příkaz v kořeni repozitáře, volitelně se zachyceným výstupem.
- [`_navrat`](#symbol-7b2f3c304dac1ad2) — Vypíše přesný postup návratu ke staré verzi: po neúspěšné aktualizaci a od backendu 1.56.3 i po úspěšné aktualizaci a v ukázce `--jen-ukaz`. Sám nic nevrací.
- [`update`](#symbol-c0fea09098a8b262) — Příkaz `update`: aktualizace serveru veřejného rozložení v sedmi krocích (záloha, obraz stranou, kód, sestavení, výměna, migrace, kontrola). Při chybě nic samo nevrací.
- [`main`](#symbol-4b43af256bbae862) — Rozcestník příkazové řádky pomocníka vlastního serveru.

### Testy P2

- [`_cli`](#symbol-0eca0382b5f729a8) — Načte `deploy/glucobite.py` jako nový samostatný modul, aby každý test měl vlastní kopii.
- [`_R`](#symbol-d09b54d1b581992c) — Nejmenší náhrada výsledku `subprocess.run`: jen `returncode` a `stdout`.
- [`_R.__init__`](#symbol-c1f441f8383379ad) — Uloží návratový kód a text standardního výstupu.
- [`koren`](#symbol-f80f06222643affe) — Fixture: vymyšlená minimální instalace veřejného rozložení v dočasné složce.
- [`_maketa`](#symbol-57d9381e1c5d918b) — Nahradí v načteném modulu spouštění procesů, hledání programů a čekání, aby test zaznamenal příkazy bez skutečného Dockeru a gitu.
- [`_maketa._run`](#symbol-d9be7cabd3d88819) — Náhrada `subprocess.run`: zaznamená volání a vrátí smyšlený výsledek.
- [`_je`](#symbol-bb6c2acf9f2762cd) — Pomocník: obsahuje seznam argumentů všechny zadané části?
- [`test_backup_vola_zaloha_sh_z_korene_2026_11_10`](#symbol-db218c2d942567ee) — Hlídá, že `backup` volá jen `zaloha.sh` z kořene repozitáře s proměnnou `GB_ROOT` a předá `--cil` a `--dny`.
- [`test_backup_vychozi_cil_a_dny_2026_11_10`](#symbol-37cc84371a18603a) — Hlídá výchozí hodnoty: bez přepínačů se nepředá `--cil` a předá se `--dny 14`.
- [`test_backup_chyba_zalohy_neni_ok_2026_11_10`](#symbol-964779c62e68a5c1) — Hlídá, že neúspěšná záloha je chyba příkazu, ne úspěch.
- [`test_backup_bez_instalace_nic_nespusti_2026_11_10`](#symbol-a4c6651d5c374350) — Hlídá, že bez úplné instalace `backup` nic nespustí a skončí STOP.
- [`test_backup_spatne_dny_2026_11_10`](#symbol-3e3d234e5e4b40dd) — Hlídá, že `--dny 0` skončí STOP bez spuštění zálohy.
- [`test_update_jen_ukaz_nic_nespusti_2026_11_10`](#symbol-19ea7ae36faebd17) — Hlídá, že `update --jen-ukaz` jen vypíše sedm kroků a nic nespustí.
- [`_uspech`](#symbol-4e86c0f6e938dbd7) — Smyšlený standardní výstup pro úspěšnou aktualizaci.
- [`test_update_poradi_kroku_2026_11_10`](#symbol-55a67992430502dc) — Hlídá přesné pořadí příkazů úspěšné aktualizace se značkou a to, že žádný příkaz nemaže data.
- [`test_update_bez_verze_pull_ff_only_a_dohled_2026_11_10`](#symbol-9e6ddaec832cff9a) — Hlídá, že bez značky se kód stáhne přes `git pull --ff-only` a s `--dohled` se sestavuje i spouští s profilem dohledu.
- [`test_update_bez_verze_na_znacce_stop_pred_zalohou_2026_11_13`](#symbol-14523db519bd1345) — Hlídá změnu RUN10 ZK-2: na odpojeném HEAD po minulém `update --verze` skončí `update` bez `--verze` hned STOP, bez zálohy i bez `git pull`.
- [`test_update_zmeneny_repo_stop_pred_zalohou_2026_11_10`](#symbol-2c47e1a1635e0990) — Hlídá, že repozitář se změněnými sledovanými soubory aktualizaci zastaví ještě před zálohou.
- [`test_update_bez_zalohy_dal_nejde_2026_11_10`](#symbol-f4545dafba4edb15) — Hlídá, že bez platné zálohy aktualizace dál nepokračuje.
- [`test_update_selhany_build_rekne_jak_zpet_2026_11_10`](#symbol-1c02924650bed218) — Hlídá, že po selhaném sestavení se nespustí nová verze a vypíše se postup návratu.
- [`test_update_neodpovida_po_startu_navrat_vc_databaze_2026_11_10`](#symbol-36ccdf4520dfa8fd) — Hlídá, že když server po aktualizaci neodpovídá, výstup upozorní i na návrat databáze ze zálohy.
- [`test_update_spatna_verze_stop_2026_11_10`](#symbol-04c5c57082c67b62) — Hlídá, že hodnota `--verze`, která nemá tvar značky, skončí STOP bez spuštění čehokoli.
- [`test_navody_znaji_backup_a_update_2026_11_10`](#symbol-71dcf51b05ac73c0) — Hlídá, že návody znají příkazy `backup` a `update`.

## Definice pomocníka `glucobite.py`

Karty 14 definic, které přidal commit `562be10e6` (17. 11. 2026) pro nové kontroly příkazu `doctor` (prázdný `DATA_ENCRYPTION_KEY`, složka místo souboru v připojení compose, volné místo na disku, platnost certifikátu TLS a stav kontejnerů), jsou zařazené v pořadí zdroje a popisují stav na HEAD `fa3bffa2d`. Testy těchto kontrol popisuje stránka [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md).

<a id="symbol-a6998dc438a167a3"></a>

### `_chown`

`SYMBOL-a6998dc438a167a3` · zdrojové řádky 47–48 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _chown(cesta: Path, uid: int, gid: int) -> None:
```

**Účel:** Tenký obal nad `os.chown`: změní vlastníka a skupinu souboru.

**Vstupy a předpoklady:** `cesta` (Path), číselné `uid` a `gid`.

**Výstup:** None.

**Postup a rozhodování:** Zavolá `os.chown(str(cesta), uid, gid)`; nic dalšího nedělá.

**Vedlejší účinky:** Změní vlastníka souboru v souborovém systému.

**Chyby a meze:** Výjimky `os.chown` (například `PermissionError` nebo jiné `OSError`) propouští volajícímu. Funkce `os.chown` existuje jen na Linuxu a macOS; na Windows by volání skončilo `AttributeError`, proto ji volající používá jen na systému POSIX.

**Volající a návaznosti:** `_zpristupni_dohledu`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 47–48 (spojených znakem LF, bez dekorátorů): `b3176ccfd13def200ecd6eba555655d38f0fc1cf582faf170a13489cf588c28d`.

<a id="symbol-0c68c06e00e3854b"></a>

### `_skupina_hostitele`

`SYMBOL-0c68c06e00e3854b` · zdrojové řádky 51–58 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _skupina_hostitele(koren: Path) -> int:
```

**Účel:** Určí číselnou skupinu běžného uživatele hostitele, aby soubor klíče dohledu dál četl `doctor` i `zabal.sh`, i když příkaz běží přes sudo.

**Vstupy a předpoklady:** `koren` (kořen repozitáře); proměnná prostředí `SUDO_GID`.

**Výstup:** Celé číslo GID.

**Postup a rozhodování:** Když je `SUDO_GID` číslo, vrátí ho. Jinak když je efektivní UID 0 (root bez sudo), vrátí skupinu vlastníka kořene repozitáře ze `stat`. Jinak vrátí `os.getgid()`. Chybějící `os.geteuid` nahradí anonymní funkce (ř. 56), která vrací -1.

**Vedlejší účinky:** Žádné; čte jen prostředí a metadata kořene.

**Chyby a meze:** `stat` kořene může vyhodit `OSError`. Na Windows chybí `os.getgid`; funkce se volá jen na systému POSIX.

**Volající a návaznosti:** `_zpristupni_dohledu`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 51–58 (spojených znakem LF, bez dekorátorů): `92ac751539392f65aab86243bc8e5d46f41c02e76ca706441b31d13e8c49476a`.

<a id="symbol-405fe063813301fc"></a>

### `_vlastnik_a_prava`

`SYMBOL-405fe063813301fc` · zdrojové řádky 61–63 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _vlastnik_a_prava(cesta: Path) -> tuple[int, int, int]:
```

**Účel:** Vrátí vlastníka, skupinu a přístupová práva souboru nebo složky.

**Vstupy a předpoklady:** `cesta` (Path).

**Výstup:** Trojice `(st_uid, st_gid, mode & 0o777)`.

**Postup a rozhodování:** Jedno volání `stat`; z režimu ponechá jen devět bitů práv.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** `OSError` ze `stat` propouští volajícímu.

**Volající a návaznosti:** `_service_key` (soubor klíče dohledu i jeho složka).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 61–63 (spojených znakem LF, bez dekorátorů): `4eced688391443c9bdf7ae2b63e4c731845dcae22094e3c359b27b19b5b9846e`.

<a id="symbol-74b02421f9cca43e"></a>

### `_kontejner_precte`

`SYMBOL-74b02421f9cca43e` · zdrojové řádky 66–72 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _kontejner_precte(uid: int, gid: int, mode: int, kontejner: int = DOHLED_UID, bit: int = 4) -> bool:
```

**Účel:** Rozhodne, zda uživatel kontejneru dohledu (UID = GID = 10001) má k souboru nebo složce dané právo.

**Vstupy a předpoklady:** `uid`, `gid` a `mode` ze `stat`; `kontejner` (výchozí `DOHLED_UID`); `bit` 4 pro čtení, 1 pro vstup do složky.

**Výstup:** True nebo False.

**Postup a rozhodování:** Když vlastníkem je kontejner, rozhodují bity vlastníka (`bit << 6`). Jinak když skupinou je kontejner, rozhodují bity skupiny (`bit << 3`). Jinak rozhodují bity ostatních.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Předpokládá, že UID i GID kontejneru jsou stejné číslo. Neřeší ACL, doplňkové skupiny ani uživatele root. Stejně jako jádro systému nepoužije bity skupiny, když je kontejner vlastníkem.

**Volající a návaznosti:** `_service_key`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 66–72 (spojených znakem LF, bez dekorátorů): `df43af333e4f7019129798e1b59e20696c6c26b4c806dd5bf14823fed22fd17a`.

<a id="symbol-443dd610392bb310"></a>

### `_fernet_klic`

`SYMBOL-443dd610392bb310` · zdrojové řádky 75–77 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _fernet_klic() -> str:
```

**Účel:** Vyrobí nový náhodný šifrovací klíč ve stejném tvaru, jaký vrací `Fernet.generate_key()`, bez knihovny cryptography.

**Vstupy a předpoklady:** Bez parametrů.

**Výstup:** Řetězec ASCII: 32 náhodných bajtů z `secrets.token_bytes` zakódovaných jako URL-safe base64.

**Postup a rozhodování:** `base64.urlsafe_b64encode(secrets.token_bytes(32)).decode("ascii")`.

**Vedlejší účinky:** Žádné; čerpá jen systémový zdroj náhody.

**Chyby a meze:** Hodnota se nikam nevypisuje; vrací ji jen volajícímu.

**Volající a návaznosti:** `install` (`CREDENTIALS_ENCRYPTION_KEY` a `DATA_ENCRYPTION_KEY`).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 75–77 (spojených znakem LF, bez dekorátorů): `a7c8d12c0339b01b57e70710016231884478ea34388c3a0c695a937639c3d9f0`.

<a id="symbol-f157f91cbdf1862e"></a>

### `_je_fernet`

`SYMBOL-f157f91cbdf1862e` · zdrojové řádky 80–84 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _je_fernet(hodnota: str) -> bool:
```

**Účel:** Zkontroluje tvar šifrovacího klíče: URL-safe base64, který dává přesně 32 bajtů.

**Vstupy a předpoklady:** `hodnota` (text z `.env`).

**Výstup:** True nebo False.

**Postup a rozhodování:** Zakóduje text jako ASCII, dekóduje URL-safe base64 a porovná délku s 32. Jakákoli výjimka znamená False.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Ověřuje jen tvar, ne že klíč patří k už zašifrovaným datům. Dekodér bez přísné kontroly abecedy znaky mimo abecedu přeskočí, takže tvar posuzuje volněji než knihovna cryptography.

**Volající a návaznosti:** `_env` (příkaz `doctor`).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 80–84 (spojených znakem LF, bez dekorátorů): `695a0ff6af58b4c635bb6abcb32bb427fd031214baf7df618218e6814c0db472`.

<a id="symbol-18abbc5f09ffdaef"></a>

### `nacti_env`

`SYMBOL-18abbc5f09ffdaef` · zdrojové řádky 87–93 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def nacti_env(cesta: Path) -> dict[str, str]:
```

**Účel:** Načte soubor `.env` do slovníku název → hodnota.

**Vstupy a předpoklady:** `cesta` k souboru (UTF-8).

**Výstup:** Slovník řetězců.

**Postup a rozhodování:** Prochází řádky. Řádek ve tvaru velké písmeno, velká písmena, číslice nebo podtržítka, `=` a hodnota uloží s hodnotou oříznutou o mezery. Pozdější výskyt téhož názvu přepíše dřívější.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Neodstraňuje uvozovky ani komentáře na konci řádku a nezná zápis `export NAZEV=`. Zakomentované řádky a názvy s malými písmeny ignoruje. Chyby čtení (`OSError`, `UnicodeDecodeError`) propouští.

**Volající a návaznosti:** `_env`, `dohled_klic`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 87–93 (spojených znakem LF, bez dekorátorů): `3b6493443009f300aba6b0664a68e885191fb7f92b63da6435776cce373ed9f7`.

<a id="symbol-8d8ce77e5a28ce92"></a>

### `_zapis_tajne`

`SYMBOL-8d8ce77e5a28ce92` · zdrojové řádky 96–100 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _zapis_tajne(cesta: Path, text: str) -> None:
```

**Účel:** Bezpečně zapíše nový soubor s tajným obsahem: jen pro vlastníka a nikdy přes existující soubor.

**Vstupy a předpoklady:** `cesta` a `text`.

**Výstup:** None.

**Postup a rozhodování:** Vytvoří nadřazené složky. Soubor otevře s příznaky `O_WRONLY | O_CREAT | O_EXCL` a právy 600 a zapíše text v UTF-8 s konci řádků LF.

**Vedlejší účinky:** Vytvoří soubor (a případně složky).

**Chyby a meze:** Když soubor existuje, `O_EXCL` vyvolá `FileExistsError`; obsah se nikdy nepřepíše. Výsledná práva může dál omezit umask. Na Windows mají bity práv jen omezený význam.

**Volající a návaznosti:** `install` (soubor `.env`), `dohled_klic` (soubor klíče dohledu).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 96–100 (spojených znakem LF, bez dekorátorů): `7639589b7a821dd39fd807504cd9b3c3c1e72f601e7f58690fe63af3ad930c32`.

<a id="symbol-4b3127371d2243a1"></a>

### `install`

`SYMBOL-4b3127371d2243a1` · zdrojové řádky 104–186 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def install(koren: Path, admin_email: str, domena: str, otisk_apk: str | None = None) -> int:
```

**Účel:** Vytvoří soubor `.env` vlastního serveru z `.env.example` s vlastními náhodnými klíči a hesly. Existující `.env` nikdy nepřepíše.

**Vstupy a předpoklady:** `koren`, `admin_email`, `domena` a volitelný `otisk_apk`. V kořeni musí být `.env.example`.

**Výstup:** 0 při úspěchu, 2 při STOP. Kdyby `assetlinks` selhal až po zápisu `.env`, vrátí jeho nenulový kód.

**Postup a rozhodování:** STOP (2), když `.env` už existuje; hláška vysvětlí, že šifrovací klíče se po spuštění serveru nesmí změnit. STOP, když chybí `.env.example`. Doménu ořízne o mezery, předponu `https://` nebo `http://` a lomítka na okrajích; STOP, když nemá tvar písmena, číslice, tečky a pomlčky s volitelným portem nebo když začíná zástupnou doménou. STOP, když e-mail neprojde jednoduchým vzorem. S neprázdným `otisk_apk` ještě před zápisem `.env` sestaví obsah `assetlinks.json` přes `sestav_assetlinks`; při `ValueError` STOP (2) s ukázkou tvaru otisku a hláškou, že nezapsal nic. Když `deploy/nginx/public/assetlinks.json` už existuje s jiným obsahem bez zástupného `CHANGE_ME`, také STOP (2) bez zápisu `.env`: nový otisk znamená jinou APK a starou by Android přestal ověřovat; hláška radí spustit `install` bez otisku a soubor pak změnit příkazem `assetlinks` s `--prepsat`, nebo zadat otisk, ke kterému soubor patří. Potom vygeneruje heslo databáze, klíč JWT, klíč stavového rozhraní, klíč dohledu (náhodné hexadecimální řetězce), dva šifrovací klíče (`_fernet_klic`), `ALLOWED_ORIGINS` a `PUBLIC_BASE_URL` z domény a `FIRST_ADMIN_EMAIL`; `ADMIN_PASSWORD` nechá prázdné. Šablonu prochází po řádcích: zakomentovaný řádek proměnné, která má i aktivní řádek, ponechá; první výskyt každé generované proměnné nahradí řádkem s novou hodnotou; v aktivním `DATABASE_URL` nahradí heslo za dvojtečkou novým heslem databáze (anonymní funkce ř. 168). Proměnné, které ve vzoru chybí, připíše na konec. Soubor zapíše přes `_zapis_tajne`, vypíše jen názvy vyplněných proměnných a připomene zálohu `.env` mimo server. Nakonec zavolá `assetlinks` s otiskem nebo prázdným řetězcem. Když vrátí nenulový kód, vypíše, že `.env` už je zapsaný a `assetlinks.json` ne, poradí opravit otisk a spustit jen příkaz `assetlinks` a vrátí tento kód. Jinak vypíše další krok a vrátí 0.

**Vedlejší účinky:** Vytvoří `.env` s právy 600; se zadaným otiskem může zapsat i `deploy/nginx/public/assetlinks.json`.

**Chyby a meze:** Hodnoty se nikdy nevypisují. Do commitu `2e686dc1d` se návratový kód `assetlinks` nepoužil: s neplatným otiskem nebo s existujícím `assetlinks.json` jiného obsahu bez `CHANGE_ME` vypsal `install` STOP z `assetlinks`, a přesto skončil 0 s už zapsaným `.env` (FIND-D3-2651). Od `2e686dc1d` obě situace zastaví před zápisem `.env` kódem 2 a pojistka po zápisu `.env` vrátí kód `assetlinks`. Backend 1.55.1 (`d240ba394`, nasazen 12. 11. 2026) tuto změnu neobsahoval, revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026, ji obsahuje; pomocník se ale spouští z klonu repozitáře na hostiteli, takže rozhoduje revize klonu. Řádky vzoru, které `install` negeneruje, převezme do nového `.env` beze změny. Od `59f6a6623` (13. 11. 2026) jsou mezi nimi aktivní řádky vzoru `.env.example`, které zapínají darování dat a vyplňují adresu přijímací schránky projektu a kontakt správce ([konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-donation-enabled)); nový server tak má darování zapnuté, dokud ho správce nevypne. Když aktivní `DATABASE_URL` nemá tvar `uživatel:heslo@`, náhrada nic nezmění, ale název se vypíše mezi vyplněnými. Kontrola e-mailu je jen tvarová.

**Volající a návaznosti:** `main` (příkaz `install`).

**Životní cyklus:** Volání `assetlinks` přibylo v RUN9 (`04c058e2d`). Kontroly otisku a existujícího `assetlinks.json` před zápisem `.env` a použití návratového kódu přibyly v `2e686dc1d` (13. 11. 2026) spolu s testy v posledním oddílu stránky. Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD `a623160ba` (tělo beze změny od HEAD `2e686dc1d`) pocházejí z commitů `04c058e2d`, `ae2a0fd9a`, `0cf86a99d` a `2e686dc1d` (git blame). První tři jsou předky revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, `2e686dc1d` ne; všechny čtyři jsou předky revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 104–186 (spojených znakem LF, bez dekorátorů): `3e7c42a55d55aa35c735222482319181ebdded4a1a0dcd280895746a4aeadbf5`; tělo je bajtově shodné s ř. 100–182 na HEAD `2e686dc1d`. Předchozí otisk řádků 100–162 ve stavu `bee0ab97b`: `baa32d2baafa08ee4c66e1d538babccd2b966c62c64712d5517827611d7a570b`.

<a id="symbol-b957ae31bb72b733"></a>

### `Zprava`

`SYMBOL-b957ae31bb72b733` · zdrojové řádky 190–204 · stav **NEPROVEDENO** · nová deterministická identita.

```python
class Zprava:
```

**Účel:** Sběrač výsledků příkazu `doctor`: počítá chyby a upozornění a vypisuje řádky OK, CHYBA a POZOR.

**Vstupy a předpoklady:** Bez parametrů při vytvoření.

**Výstup:** Objekt s čítači `chyby` a `pozor`.

**Postup a rozhodování:** Tři metody tisku; `chyba` a `varuj` zvyšují příslušný čítač a přidají řádek s důvodem.

**Vedlejší účinky:** Výpis na standardní výstup.

**Chyby a meze:** Hodnoty tajemství sama nevypisuje; obsah zpráv určují volající.

**Volající a návaznosti:** Vytváří ji `doctor`; plní ji `_docker`, `_env`, `_soubory`, `_assetlinks_shoda`, `_service_key` a `_port`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 190–204 (spojených znakem LF, bez dekorátorů): `34bdd5f5d18d69a2773c95ae175d65bd970a54055b3564595c93ea5a4811496e`.

<a id="symbol-77d9155ebf24c6e7"></a>

### `Zprava.__init__`

`SYMBOL-77d9155ebf24c6e7` · zdrojové řádky 191–193 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def __init__(self) -> None:
```

**Účel:** Vynuluje čítače chyb a upozornění.

**Vstupy a předpoklady:** Bez parametrů.

**Výstup:** None.

**Postup a rozhodování:** `chyby = 0`, `pozor = 0`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Vytvoření `Zprava()` v `doctor`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 191–193 (spojených znakem LF, bez dekorátorů): `0fc8eaec9546b0a288284cb625cad9dedbebbdeebf3b00a7f320e060eee9ec5f`.

<a id="symbol-4295990488be087f"></a>

### `Zprava.ok`

`SYMBOL-4295990488be087f` · zdrojové řádky 195–196 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def ok(self, co: str) -> None:
```

**Účel:** Vypíše řádek úspěšné kontroly.

**Vstupy a předpoklady:** `co`: popis kontroly.

**Výstup:** None.

**Postup a rozhodování:** Vytiskne `OK` a popis.

**Vedlejší účinky:** Výpis na standardní výstup.

**Chyby a meze:** Čítače nemění.

**Volající a návaznosti:** Kontrolní funkce příkazu `doctor`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 195–196 (spojených znakem LF, bez dekorátorů): `80209e877e0b18f16cd5d54ec427bfd3865ba0feec44cd10b0728a530d36046a`.

<a id="symbol-77b214a7425cc7ef"></a>

### `Zprava.chyba`

`SYMBOL-77b214a7425cc7ef` · zdrojové řádky 198–200 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def chyba(self, co: str, proc: str) -> None:
```

**Účel:** Zaznamená a vypíše chybu instalace i s důvodem.

**Vstupy a předpoklady:** `co` (co je špatně) a `proc` (proč na tom záleží nebo jak to opravit).

**Výstup:** None.

**Postup a rozhodování:** Zvýší `chyby` o 1 a vytiskne `CHYBA` s popisem a na dalším řádku důvod.

**Vedlejší účinky:** Výpis na standardní výstup.

**Chyby a meze:** Každá chyba způsobí, že `doctor` skončí kódem 1.

**Volající a návaznosti:** Kontrolní funkce příkazu `doctor`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 198–200 (spojených znakem LF, bez dekorátorů): `638baf173cae6ca816a352636a5ffba4aff1418528a9b57fa682f634dbbd2a01`.

<a id="symbol-c385788b13441e25"></a>

### `Zprava.varuj`

`SYMBOL-c385788b13441e25` · zdrojové řádky 202–204 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def varuj(self, co: str, proc: str) -> None:
```

**Účel:** Zaznamená a vypíše upozornění i s důvodem.

**Vstupy a předpoklady:** `co` a `proc`.

**Výstup:** None.

**Postup a rozhodování:** Zvýší `pozor` o 1 a vytiskne `POZOR` s popisem a důvodem.

**Vedlejší účinky:** Výpis na standardní výstup.

**Chyby a meze:** Upozornění samo návratový kód `doctor` nezmění.

**Volající a návaznosti:** Kontrolní funkce příkazu `doctor`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 202–204 (spojených znakem LF, bez dekorátorů): `751af8ff551675774c9d645de4e1bc13bfac1d5256cfa1eb0f33bd59df80a758`.

<a id="symbol-ce1fe5712c88edbc"></a>

### `_docker`

`SYMBOL-ce1fe5712c88edbc` · zdrojové řádky 207–220 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _docker(z: Zprava) -> None:
```

**Účel:** Zkontroluje, že je k dispozici Docker s pluginem Compose v2.

**Vstupy a předpoklady:** `z` (Zprava).

**Výstup:** None; výsledek je ve `z`.

**Postup a rozhodování:** Když `shutil.which("docker")` nic nenajde, zapíše chybu. Jinak spustí `docker compose version` se zachyceným výstupem a limitem 20 s. `OSError` nebo vypršení limitu zapíše jako chybu s názvem výjimky; nenulový kód jako chybějící plugin nebo neběžící službu; jinak OK.

**Vedlejší účinky:** Spustí proces `docker compose version`.

**Chyby a meze:** Ověřuje jen dostupnost příkazu, ne oprávnění uživatele ke kontejnerům.

**Volající a návaznosti:** `doctor`, pokud není zadán skrytý přepínač `--bez-dockeru`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ae2a0fd9a` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 207–220 (spojených znakem LF, bez dekorátorů): `159b4b542eb13ff8ba868233b900a3c5137d8dad92185c35dc6b5229542f373c`.

<a id="symbol-315b2b57d4836be0"></a>

### `_env`

`SYMBOL-315b2b57d4836be0` · zdrojové řádky 223–270 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _env(z: Zprava, koren: Path) -> dict[str, str]:
```

**Účel:** Zkontroluje `.env` v kořeni repozitáře bez vypisování hodnot.

**Vstupy a předpoklady:** `z` (Zprava) a `koren`.

**Výstup:** Slovník proměnných z `.env`; prázdný, když soubor chybí.

**Postup a rozhodování:** Chybí-li `.env`, zapíše chybu s radou spustit `install` a vrátí prázdný slovník. Na systému POSIX upozorní, když soubor může číst i někdo jiný než vlastník. Chybou je: hodnota obsahující `CHANGE_ME` (vypíše jen názvy), prázdné `DB_PASSWORD`, heslo v `DATABASE_URL`, které chybí nebo se neshoduje s `DB_PASSWORD`, `JWT_SECRET_KEY` kratší než 32 znaků, `CREDENTIALS_ENCRYPTION_KEY` nebo neprázdný `DATA_ENCRYPTION_KEY` v jiném tvaru než klíč Fernet a neprázdné `ADMIN_PASSWORD` kratší než 12 znaků nebo obsahující některé slabé slovo ze `SLABE`. Platný neprázdný `DATA_ENCRYPTION_KEY` potvrdí, prázdný předá `_data_klic_prazdny`: ten upozorní, že místo něj se použije nastavený `CREDENTIALS_ENCRYPTION_KEY` (ve starším `.env` `GARMIN_ENCRYPTION_KEY`), který se už nesmí měnit a patří do zálohy mimo server, nebo – chybí-li i ten – že se pseudonymy dohledu a darování dat odvozují z `JWT_SECRET_KEY` a jeho výměna je všechny změní. Upozornění dostane také chybějící `FIRST_ADMIN_EMAIL` při prázdném hesle správce, chybějící nebo krátký `ADMIN_DASHBOARD_SERVICE_KEY` a chybějící `PUBLIC_BASE_URL`.

**Vedlejší účinky:** Jen čtení `.env` a jeho práv.

**Chyby a meze:** Hodnoty nikdy nevypisuje, ani u prázdného `DATA_ENCRYPTION_KEY` (jen „nastaveno / prázdné“). Délky a tvary nejsou totéž co kontrola slabých tajemství v backendu. Platí meze `nacti_env` (uvozovky, komentáře).

**Volající a návaznosti:** `doctor`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů ae2a0fd9a a 562be10e6 (git blame). Commit ae2a0fd9a je předkem revize 035b7b1a9 dřívějšího backendu 1.55.3, commit 562be10e6 (17. 11. 2026) ne; oba jsou předky revize 1dae80729 backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 223–270 (spojených znakem LF, bez dekorátorů): `7aadbe73a10834847bc5a5eaa236ed915f8203250c3d37d4d9b2222df4116143`.

<a id="symbol-3a3cd0c16817ec2f"></a>

### `_data_klic_prazdny`

`SYMBOL-3a3cd0c16817ec2f` · zdrojové řádky 273–290 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _data_klic_prazdny(z: Zprava, env: dict[str, str]) -> None:
```

**Účel:** Při prázdném `DATA_ENCRYPTION_KEY` vysvětlí, z jakého klíče backend odvozuje šifrování dokumentů a pseudonymy.

**Vstupy a předpoklady:** `z` (sběrač výsledků `Zprava`) a `env` (načtený `.env`).

**Výstup:** None.

**Postup a rozhodování:** Najde první neprázdný klíč z dvojice `CREDENTIALS_ENCRYPTION_KEY` a `GARMIN_ENCRYPTION_KEY` (starší `.env`). Když ho najde, vypíše upozornění, že se místo `DATA_ENCRYPTION_KEY` používá on (jen „nastaveno“), že ho už nikdy neměňte a zálohujte mimo server a že `DATA_ENCRYPTION_KEY` teď bez návodu nedoplňujte (změnily by se pseudonymy a už zašifrovaná data by potřebovala původní klíč). Když nenajde ani jeden, upozorní, že pseudonymy dohledu a darování dat se odvozují z `JWT_SECRET_KEY` a jeho výměna všechny pseudonymy změní (návod správce k nastavení serveru, část 4C).

**Vedlejší účinky:** Výpis řádku POZOR a zvýšení čítače upozornění.

**Chyby a meze:** Hodnoty klíčů nevypisuje. Tvar náhradního klíče neověřuje; chování backendu popisuje podle zdroje, za běhu ho nezjišťuje.

**Volající a návaznosti:** `_env`, když je `DATA_ENCRYPTION_KEY` prázdné. Testy: [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 273–290 (spojených znakem LF, bez dekorátorů): `e4f87dad95629fedd56d4fb2ab328cf2e0a9c2bd86aafe584eb9582860611eb8`.

<a id="symbol-ba267bf5557e188a"></a>

### `_soubory`

`SYMBOL-ba267bf5557e188a` · zdrojové řádky 293–337 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _soubory(z: Zprava, koren: Path, env: dict[str, str]) -> None:
```

**Účel:** Zkontroluje soubory a složky veřejného rozložení `deploy/`, které server potřebuje.

**Vstupy a předpoklady:** `z`, `koren` a `env` z `_env`.

**Výstup:** None.

**Postup a rozhodování:** Chybou je chybějící `deploy/docker-compose.yml`, chybějící `deploy/nginx.conf` nebo zástupná doména v nekomentované části `nginx.conf` (vypíše nejvýš pět čísel řádků) a chybějící `nginx/security_headers.conf` či `nginx/public/reset-password.html`. Leží-li na místě `deploy/nginx.conf` nebo těchto dvou souborů složka, hlásí chybu s radou ze `SLOZKA_MISTO_SOUBORU` (zastavit nginx, smazat prázdnou složku, nakopírovat správný soubor a znovu spustit `up -d`). Existuje-li compose, projde přes `slozky_misto_souboru_v_compose` relativní připojení souborů (cíl v kontejneru s příponou .conf, .html, .json, .pem, .key, .crt, .txt nebo .yml/.yaml) a chybou označí každé, jehož zdroj na hostiteli je složka; tři už nahlášené cesty přeskočí. U `assetlinks.json` upozorní, když chybí nebo obsahuje zástupný otisk; jinak ho předá `_assetlinks_shoda`. Upozorní na chybějící složky `data/` a `logs/` (Docker by je vytvořil jako root). Nakonec zavolá `_service_key`.

**Vedlejší účinky:** Jen čtení souborů.

**Chyby a meze:** Obsah compose ani nginx kromě zástupné domény a připojených souborů neověřuje.

**Volající a návaznosti:** `doctor`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů ae2a0fd9a, 2e75be0b2, 04c058e2d, abcd7d900 a 562be10e6 (git blame). Všechny kromě 562be10e6 (17. 11. 2026) jsou předky revize 035b7b1a9 dřívějšího backendu 1.55.3 a všechny jsou předky revize 1dae80729 backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 293–337 (spojených znakem LF, bez dekorátorů): `496bcae297b6a9fb6d9a989cb2dbeedf264e4cb122c505ba1173aeadca88e18c`.

<a id="symbol-bba1cf777f187288"></a>

### `slozky_misto_souboru_v_compose`

`SYMBOL-bba1cf777f187288` · zdrojové řádky 347–360 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def slozky_misto_souboru_v_compose(compose_text: str, dep: Path) -> list[str]:
```

**Účel:** Najde relativní připojení (bind mount) v compose, kde je cíl v kontejneru soubor, ale na hostiteli leží složka.

**Vstupy a předpoklady:** `compose_text` (text compose) a `dep` (složka `deploy/`).

**Výstup:** Seřazený seznam cest bez duplicit, relativně ke kořeni repozitáře se znakem `/`; cesta mimo kořen zůstane absolutní.

**Postup a rozhodování:** U každého řádku bez komentáře (`_bez_komentare`) hledá položku seznamu ve tvaru `- ./zdroj:/cíl` (i v uvozovkách; zdroj začíná `./` nebo `../`). Cíl musí odpovídat `_SOUBOR_V_KONTEJNERU`, tedy končit příponou souboru. Zdroj vyřeší vůči `dep`; je-li na hostiteli složkou, zapíše ho.

**Vedlejší účinky:** Jen čtení metadat souborového systému.

**Chyby a meze:** Dlouhý zápis připojení (`type: bind`, `source:`), absolutní zdroje a pojmenované svazky nepozná; cíl bez uvedené přípony nepovažuje za soubor.

**Volající a návaznosti:** `_soubory`: u každé nalezené cesty mimo tři už hlášené soubory zapíše chybu s vysvětlením `SLOZKA_MISTO_SOUBORU`. Testy: [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 347–360 (spojených znakem LF, bez dekorátorů): `a162e06732b4e7019a6755d96b0865be9795c8e799a5fc53726b652636024b75`.

<a id="symbol-e0cf5b8c104fd382"></a>

### `_assetlinks_shoda`

`SYMBOL-e0cf5b8c104fd382` · zdrojové řádky 363–378 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _assetlinks_shoda(z: Zprava, al: Path) -> None:
```

**Účel:** Ověří, že ID aplikace v `assetlinks.json` odpovídá otisku podpisového certifikátu ve stejném souboru.

**Vstupy a předpoklady:** `z` a cesta `al` k `deploy/nginx/public/assetlinks.json`.

**Výstup:** None.

**Postup a rozhodování:** Načte JSON a z první položky vezme `target.package_name` a normalizované otisky (`normalizuj_otisk`). Chyba tvaru (`ValueError` včetně neplatného otisku, `KeyError`, `IndexError`, `TypeError`) je chyba „není platný“ s radou soubor znovu vyrobit. Když ID začíná předponou `ID_PREDPONA` a žádný otisk z něj neodvodí stejné ID, je to chyba nesouladu; jinak OK s ID aplikace.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Kontroluje jen první položku. ID bez předpony (výslovně jiné ID aplikace) přijme bez porovnání s otiskem. Neověřuje, že otisk patří ke skutečné APK.

**Volající a návaznosti:** `_soubory`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 363–378 (spojených znakem LF, bez dekorátorů): `b8b4b3209ec74356859e93353bb512a62e4acfdf270eeff8c7dabf6f0cca339e`.

<a id="symbol-4804439011684597"></a>

### `_service_key`

`SYMBOL-4804439011684597` · zdrojové řádky 381–408 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _service_key(z: Zprava, dep: Path, env: dict[str, str]) -> None:
```

**Účel:** Zkontroluje volitelný soubor klíče dohledu: zda ho kontejner dohledu přečte a zda souhlasí s `.env`.

**Vstupy a předpoklady:** `z`, `dep` (složka `deploy`) a `env`.

**Výstup:** None.

**Postup a rozhodování:** Když `deploy/dohled-secrets/service-key` neexistuje, skončí bez hlášení (dohled je volitelný). Na systému POSIX zjistí ze `stat`, zda kontejner (UID 10001) soubor přečte a do složky vstoupí; `OSError` bere jako „přečte“ a rozhodnutí nechá na čtení níže; jinak zapíše chybu s ruční opravou `RUCNI_PRAVA`. Potom soubor přečte; `PermissionError` je upozornění, že nejde porovnat s `.env`. Když se obsah liší od `ADMIN_DASHBOARD_SERVICE_KEY`, zapíše chybu s radou `dohled-klic --prepsat`; když souhlasí a kontejner ho přečte, OK.

**Vedlejší účinky:** Jen čtení souboru a metadat.

**Chyby a meze:** Hodnotu klíče nevypisuje. Při prázdném klíči v `.env` o porovnání nic neřekne. Jiné chyby čtení než `PermissionError` (například chybné kódování) propouští.

**Volající a návaznosti:** `_soubory`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `abcd7d900`, `ae2a0fd9a` (git blame). Všechny jsou předky revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 381–408 (spojených znakem LF, bez dekorátorů): `7ddc3f3192030394f7187fdf5553ac96e56e24d637735aada12b5774caed988e`.

<a id="symbol-51405e6f2c2ddffd"></a>

### `_bez_komentare`

`SYMBOL-51405e6f2c2ddffd` · zdrojové řádky 411–422 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _bez_komentare(radek: str) -> str:
```

**Účel:** Vrátí řádek konfigurace nginx bez komentáře, aby se zástupná doména v komentáři nepočítala.

**Vstupy a předpoklady:** `radek` (jeden řádek textu).

**Výstup:** Řádek do prvního znaku `#` mimo uvozovky; bez komentáře celý řádek.

**Postup a rozhodování:** Prochází znaky a pamatuje si otevřenou jednoduchou nebo dvojitou uvozovku. Uvozovka se zavře stejným znakem, před kterým není zpětné lomítko. První `#` mimo uvozovky řádek ukončí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Zná jen jednořádkové uvozovky; zdvojené zpětné lomítko před uvozovkou bere jako escape.

**Volající a návaznosti:** `radky_se_zastupnou_domenou`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2e75be0b2` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 411–422 (spojených znakem LF, bez dekorátorů): `9b75130d73b7efa1c5c4447cde1da127f2159cb2c8cb4636ae41085e4a464f6c`.

<a id="symbol-0e63a6418e81a954"></a>

### `radky_se_zastupnou_domenou`

`SYMBOL-0e63a6418e81a954` · zdrojové řádky 425–427 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def radky_se_zastupnou_domenou(nginx_text: str) -> list[int]:
```

**Účel:** Najde řádky konfigurace nginx, kde zůstala zástupná doména ve skutečné direktivě.

**Vstupy a předpoklady:** `nginx_text` (celý text konfigurace).

**Výstup:** Seznam čísel řádků od 1.

**Postup a rozhodování:** Pro každý řádek porovná část bez komentáře (`_bez_komentare`) se zástupnou doménou `ZASTUPNA_DOMENA`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Hledá podřetězec, takže najde i doménu, která zástupnou doménou jen začíná nebo ji obsahuje.

**Volající a návaznosti:** `_soubory`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `2e75be0b2` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 425–427 (spojených znakem LF, bez dekorátorů): `8c0aeb92db3abf21ac4c20396ae9799e08bac7fbc2d7d88de0c7291c123a0b24`.

<a id="symbol-edc3a5044871d9d4"></a>

### `verejny_port_nginx`

`SYMBOL-edc3a5044871d9d4` · zdrojové řádky 430–433 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def verejny_port_nginx(compose_text: str) -> int | None:
```

**Účel:** Zjistí z textu compose port hostitele, na který je namapován HTTPS port 443 nginx.

**Vstupy a předpoklady:** `compose_text`.

**Výstup:** Číslo portu nebo None, když mapování nenajde.

**Postup a rozhodování:** Regulárním výrazem najde první zápis `[adresa:]port:443` s volitelnými uvozovkami a příponou `/tcp` a vrátí port jako číslo.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neparsuje YAML: najde i zakomentovaný řádek nebo mapování jiné služby a bere jen první výskyt. Rozsah čísla portu neověřuje.

**Volající a návaznosti:** `_port`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `21d11f864` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 430–433 (spojených znakem LF, bez dekorátorů): `802c43dd5824c0b0dd65832bc53209531a180cc199c95bb8641cc53148128602`.

<a id="symbol-9ee93ce182f9d0d9"></a>

### `_port`

`SYMBOL-9ee93ce182f9d0d9` · zdrojové řádky 436–452 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _port(z: Zprava, koren: Path, env: dict[str, str]) -> None:
```

**Účel:** Při serveru mimo port 443 (například NAS) zkontroluje, že `PUBLIC_BASE_URL` nese stejný port jako nginx.

**Vstupy a předpoklady:** `z`, `koren` a `env`.

**Výstup:** None.

**Postup a rozhodování:** Bez `deploy/docker-compose.yml` nic nedělá. Port zjistí `verejny_port_nginx`; při None nebo 443 skončí. Prázdné `PUBLIC_BASE_URL` je chyba; adresa bez `:port` následovaného lomítkem nebo koncem je chyba s radou; jinak OK.

**Vedlejší účinky:** Jen čtení compose.

**Chyby a meze:** Spoléhá na meze `verejny_port_nginx`. Kontroluje jen přítomnost portu v textu adresy, ne název hostitele.

**Volající a návaznosti:** `doctor`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `21d11f864` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 436–452 (spojených znakem LF, bez dekorátorů): `4240c70cb83fea3c2008cb16ab7439f258f53605b10f9c33bf2c433058c0f41d`.

<a id="symbol-2709461c1f4cb03b"></a>

### `nginx_obraz_verze`

`SYMBOL-2709461c1f4cb03b` · zdrojové řádky 462–469 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def nginx_obraz_verze(compose_text: str) -> tuple[str, tuple[int, ...]] | None:
```

**Účel:** Najde v textu compose obraz nginx a jeho číslo verze.

**Vstupy a předpoklady:** `compose_text` – text souboru compose.

**Výstup:** Dvojice (celé jméno obrazu, čísla verze jako n-tice dvou nebo tří čísel), nebo None, když řádek s obrazem nginx nenašla.

**Postup a rozhodování:** Prochází řádky; každý nejdřív zbaví komentáře přes `_bez_komentare`. První řádek tvaru `image:` s volitelnými uvozovkami a obrazem `nginx:X.Y` nebo `nginx:X.Y.Z` (i s předponou `docker.io/` nebo `library/` a s libovolnou příponou, například `-alpine@sha256:…`) vrátí jako jméno obrazu a čísla verze; patch chybí, když ho značka nemá.

**Vedlejší účinky:** Žádné; jen text v paměti.

**Chyby a meze:** Značka bez čísla verze (například `nginx:alpine`) ani jiný obraz se nenajde (None). Bere jen první nalezený řádek nginx.

**Volající a návaznosti:** `_nginx_obraz`; testy NGINX2Root.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky pocházejí z commitu `f838dd1ad` (20. 11. 2026, git blame), který je předkem revize `54018eb58` backendu 1.56.4, nasazeného 20. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 462–469 (spojených znakem LF, bez dekorátorů): `64720d460cafdefeb026ba312b644c25546c7567d364d72f38377fe6caa40d62`.

<a id="symbol-9c1df8398efaad0e"></a>

### `nginx_zranitelny`

`SYMBOL-9c1df8398efaad0e` · zdrojové řádky 472–479 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def nginx_zranitelny(verze: tuple[int, ...]) -> bool:
```

**Účel:** Rozhodne, zda je verze nginx starší než oprava chyb NGINX2Root.

**Vstupy a předpoklady:** `verze` – n-tice čísel z `nginx_obraz_verze`.

**Výstup:** True = verze před opravou; False = opravená.

**Postup a rozhodování:** Větev (první dvě čísla) pod 1.30 je zranitelná. Pro větve v `NGINX_OPRAVENO` (1.30 od patche 7, 1.31 od patche 9) je zranitelná verze bez patche nebo s nižším patchem. Větve od 1.32 výš se berou jako opravené.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Verze bez patche (například 1.25 nebo 1.30) se bere jako zranitelná. Rozhoduje jen podle čísla, obraz ani běžící nginx neověřuje.

**Volající a návaznosti:** `_nginx_obraz`; testy NGINX2Root.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky pocházejí z commitu `f838dd1ad` (20. 11. 2026, git blame), který je předkem revize `54018eb58` backendu 1.56.4, nasazeného 20. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 472–479 (spojených znakem LF, bez dekorátorů): `192aacf91dc642b5729d17e25447f43de9c8a8fb16917ef462fe6cca7f598183`.

<a id="symbol-2eed027131cf5c2a"></a>

### `_nginx_obraz`

`SYMBOL-2eed027131cf5c2a` · zdrojové řádky 482–496 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _nginx_obraz(z: Zprava, koren: Path) -> None:
```

**Účel:** Kontrola příkazu `doctor`: upozorní na starý obraz nginx ve vlastní kopii `deploy/docker-compose.yml`.

**Vstupy a předpoklady:** `z` (sběrač `Zprava`) a `koren`.

**Výstup:** None.

**Postup a rozhodování:** Bez `deploy/docker-compose.yml` nic nedělá. Obraz najde `nginx_obraz_verze`; bez nálezu skončí. Zranitelná verze podle `nginx_zranitelny` je upozornění: kopie compose má starý obraz (bezpečnostní chyba NGINX2Root, port 443), minimum je `NGINX_MINIMUM` (1.30.7) a rada přepsat řádek `image:` podle vzoru `deploy/docker-compose.example.yml` a spustit `docker compose -f deploy/docker-compose.yml --env-file .env up -d nginx`. Jinak OK s jménem obrazu bez digestu.

**Vedlejší účinky:** Čte soubor compose; výpis přes `Zprava`.

**Chyby a meze:** Jen upozornění, ne chyba: návratový kód `doctor` nemění. Čte kopii compose, ne běžící kontejner.

**Volající a návaznosti:** `doctor`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky pocházejí z commitu `f838dd1ad` (20. 11. 2026, git blame), který je předkem revize `54018eb58` backendu 1.56.4, nasazeného 20. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 482–496 (spojených znakem LF, bez dekorátorů): `3eb6d0a52d77bda097d25a11ea5a488d89434af1d33288c3f6fdf68e3d0fa666`.

<a id="symbol-64a0b9db6df8968f"></a>

### `verdikt_disku`

`SYMBOL-64a0b9db6df8968f` · zdrojové řádky 508–514 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def verdikt_disku(volno: int, celkem: int) -> str:
```

**Účel:** Ohodnotí volné místo na disku jako `chyba`, `pozor` nebo `ok`.

**Vstupy a předpoklady:** `volno` a `celkem` v bajtech.

**Výstup:** Text `chyba`, `pozor` nebo `ok`.

**Postup a rozhodování:** Pod `DISK_CHYBA_POD_GB` × `GB` (1 GB) vrátí `chyba`. Pod `DISK_POZOR_POD_GB` × `GB` (5 GB) nebo, je-li `celkem` nenulové, pod `DISK_POZOR_POD_PROCENT` (10 %) kapacity vrátí `pozor`. Jinak `ok`. Hodnota přesně na prahu do horšího stupně ještě nespadá: přesně 1 GB je `pozor`, přesně 5 GB nebo přesně 10 % kapacity (při jinak dostatečném místě) je `ok`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neověřuje, že `volno` nepřesahuje `celkem`; nulová kapacita vypne jen procentní práh.

**Volající a návaznosti:** `_disk`. Testy: [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 508–514 (spojených znakem LF, bez dekorátorů): `145ad6226f47a15f0b818234e361f0f7612b63a63a983a8173d6927642fcdbd9`.

<a id="symbol-20ab138959a2db39"></a>

### `_disk`

`SYMBOL-20ab138959a2db39` · zdrojové řádky 517–541 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _disk(z: Zprava, koren: Path) -> None:
```

**Účel:** Kontrola `doctor` pro volné místo na disku: pro repozitář a na Linuxu i pro data Dockeru.

**Vstupy a předpoklady:** `z` a `koren`.

**Výstup:** None.

**Postup a rozhodování:** Měří místo pro kořen repozitáře (data, logy, zálohy) a na POSIX i pro `/var/lib/docker`, pokud existuje. Stejné zařízení (`st_dev`) nehlásí dvakrát. Pro každé místo zjistí `shutil.disk_usage`, sestaví text s volným místem v GB z celkové kapacity a podle `verdikt_disku` zapíše chybu s radou uvolnit místo, upozornění, že se disk brzy zaplní, nebo OK. Chyba `OSError` dá upozornění „nezjištěno“ s radou ověřit ručně `df -h`.

**Vedlejší účinky:** Jen čtení metadat a výpis na terminál.

**Chyby a meze:** Jiné disky a připojené svazky neměří; bez `/var/lib/docker` (jiný Docker root nebo jiný systém) měří jen repozitář.

**Volající a návaznosti:** `doctor`. Testy: [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 517–541 (spojených znakem LF, bez dekorátorů): `8ee0eb90e290df392eab6410186638a850589bd3be8ddd4ca1ebf4a95f7c5b39`.

<a id="symbol-47d52e5928e8dfaf"></a>

### `cesty_certifikatu`

`SYMBOL-47d52e5928e8dfaf` · zdrojové řádky 544–553 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def cesty_certifikatu(nginx_text: str) -> list[str]:
```

**Účel:** Vypíše cesty k certifikátům z direktiv `ssl_certificate` v konfiguraci nginx.

**Vstupy a předpoklady:** `nginx_text`.

**Výstup:** Seznam cest v pořadí výskytu bez duplicit.

**Postup a rozhodování:** U každého řádku bez komentáře hledá `ssl_certificate <cesta>;` na začátku řádku nebo za mezerou, `;` či `{`; direktiva `ssl_certificate_key` se nepočítá. Z cesty ořízne uvozovky.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Proměnné nginx a direktivy z vložených souborů (`include`) nevyhodnocuje.

**Volající a návaznosti:** `_certifikat`. Testy: [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 544–553 (spojených znakem LF, bez dekorátorů): `2bc95e88e7dd18d12759fcb0e5fbf4d5fc25de462ea1ac49c00f10879d5d69ea`.

<a id="symbol-194724dce67d6eee"></a>

### `server_name_nginx`

`SYMBOL-194724dce67d6eee` · zdrojové řádky 556–561 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def server_name_nginx(nginx_text: str) -> str | None:
```

**Účel:** Najde první skutečný název serveru v konfiguraci nginx.

**Vstupy a předpoklady:** `nginx_text`.

**Výstup:** Název serveru, nebo None.

**Postup a rozhodování:** U řádků bez komentáře hledá `server_name` a vezme první hodnotu; přeskočí `_`, `localhost` a hodnoty se zástupnou doménou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bere jen první název z direktivy; další názvy a bloky `server` nerozlišuje.

**Volající a návaznosti:** `_certifikat` (název pro SNI při dotazu na běžící nginx).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 556–561 (spojených znakem LF, bez dekorátorů): `b14c47807550478e1e925165a05c51c7b22599b9fe02413e79d1720835982a56`.

<a id="symbol-652d0776b73cca3f"></a>

### `konec_platnosti_pem`

`SYMBOL-652d0776b73cca3f` · zdrojové řádky 564–586 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def konec_platnosti_pem(cesta: Path) -> float | None:
```

**Účel:** Zjistí konec platnosti certifikátu z PEM souboru (jen veřejný certifikát, ne klíč).

**Vstupy a předpoklady:** `cesta` k souboru.

**Výstup:** Unixový čas konce platnosti, nebo None.

**Postup a rozhodování:** Nejdřív soubor otevře pro čtení, aby se chyba práv nebo chybějící soubor projevily hned. Pak zkusí interní funkci CPythonu `ssl._ssl._test_decode_cert` a `ssl.cert_time_to_seconds` nad `notAfter`. Když to nejde a je k dispozici `openssl`, spustí `openssl x509 -enddate -noout -in` s limitem 10 s a přečte řádek `notAfter=`.

**Vedlejší účinky:** Čtení souboru, případně spuštění `openssl`.

**Chyby a meze:** `PermissionError` a `FileNotFoundError` propadnou volajícímu („nepřečtu“ není totéž co „neumím“). Ostatní chyby dekódování i `openssl` vedou na None.

**Volající a návaznosti:** `_certifikat` a `konec_platnosti_z_portu`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 564–586 (spojených znakem LF, bez dekorátorů): `1b7f6f85da8dca2c0df8ea8a90588da2946596300b534a6ff9b7abc6f82ad577`.

<a id="symbol-66d0bb876a883009"></a>

### `konec_platnosti_z_portu`

`SYMBOL-66d0bb876a883009` · zdrojové řádky 589–608 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def konec_platnosti_z_portu(host: str, port: int, sni: str | None, timeout: float = 5.0) -> float | None:
```

**Účel:** Zeptá se běžícího nginx na certifikát, když soubor na hostiteli nejde přečíst (soubory Let’s Encrypt čte jen root).

**Vstupy a předpoklady:** `host`, `port`, `sni` (název pro SNI nebo None) a `timeout` (výchozí 5 s).

**Výstup:** Unixový čas konce platnosti, nebo None.

**Postup a rozhodování:** Naváže TLS spojení s vypnutým ověřením názvu i certifikátu (čte jen datum platnosti, nic neposílá) a vezme certifikát protistrany v DER. Uloží ho jako PEM do dočasné složky a zavolá `konec_platnosti_pem`.

**Vedlejší účinky:** Čtecí TLS spojení a dočasný soubor v systémové dočasné složce, která se po použití smaže.

**Chyby a meze:** Chyby spojení, TLS a hodnot i prázdný certifikát vrací None. Důvěryhodnost certifikátu neověřuje.

**Volající a návaznosti:** `_certifikat` s hostem `127.0.0.1`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 589–608 (spojených znakem LF, bez dekorátorů): `42fe828546be913003665e50eafaf7dcdf58ef8ce0eb5ca230d9c8661bd4d4bd`.

<a id="symbol-5278e328ff645cdf"></a>

### `_cert_vysledek`

`SYMBOL-5278e328ff645cdf` · zdrojové řádky 611–622 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _cert_vysledek(z: Zprava, odkud: str, konec: float, ted: float | None = None) -> None:
```

**Účel:** Zapíše výsledek kontroly platnosti jednoho certifikátu.

**Vstupy a předpoklady:** `z`, `odkud` (popis zdroje), `konec` (unixový čas) a volitelně `ted` (jinak aktuální čas).

**Výstup:** None.

**Postup a rozhodování:** Spočítá celé dny do konce platnosti (dělení 86 400 se zaokrouhlením dolů) a datum ve tvaru `dd. mm. rrrr` (UTC). Záporný počet dní je chyba „VYPRSEL“ s radou obnovit certifikát a restartovat nginx; méně než `CERT_POZOR_POD_DNY` (21) je upozornění s radou ověřit automatickou obnovu; jinak OK s počtem zbývajících dní.

**Vedlejší účinky:** Výpis na terminál a čítače chyb a upozornění.

**Chyby a meze:** Datum vypisuje v UTC, ne v místním čase.

**Volající a návaznosti:** `_certifikat`. Testy: [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 611–622 (spojených znakem LF, bez dekorátorů): `42d07a07b79ffc55e446d241570ee74d7b93f77f3d3dac8a5ab0ad9278f824e5`.

<a id="symbol-5586bef332d8f73f"></a>

### `_certifikat`

`SYMBOL-5586bef332d8f73f` · zdrojové řádky 625–660 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _certifikat(z: Zprava, koren: Path, env: dict[str, str]) -> None:
```

**Účel:** Kontrola `doctor` pro platnost certifikátů TLS z `deploy/nginx.conf`.

**Vstupy a předpoklady:** `z`, `koren` a `env`.

**Výstup:** None.

**Postup a rozhodování:** Bez `deploy/nginx.conf` nebo bez direktivy `ssl_certificate` nic nedělá (chybějící soubor hlásí `_soubory`, bez certifikátu končí TLS jinde). Port vezme z compose (`verejny_port_nginx`), jinak 443. Složku certifikátů vezme z proměnné `GB_CERT_DIR` prostředí, pak z `.env`, jinak `/etc/letsencrypt`. U každé cesty kromě zástupné domény: leží-li pod `/etc/letsencrypt/`, přečte odpovídající soubor na hostiteli přes `konec_platnosti_pem`; jinak, nebo když se soubor přečíst nedá, se zeptá běžícího nginx na `127.0.0.1` a zjištěném portu se SNI ze `server_name_nginx`. Zjištěný konec předá `_cert_vysledek`; jinak zapíše upozornění s důvodem (soubor čte jen root, soubor neexistuje, soubor není certifikát nebo cesta na hostiteli není známá) a ručním příkazem `sudo openssl x509 -enddate -noout -in …`.

**Vedlejší účinky:** Čtení konfigurace a souborů certifikátů, případně `openssl` a čtecí spojení TLS na `127.0.0.1`.

**Chyby a meze:** Nezjištěná platnost je jen upozornění. Dostupnost serveru zvenčí neověřuje.

**Volající a návaznosti:** `doctor`. Testy: [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 625–660 (spojených znakem LF, bez dekorátorů): `39c791e5619f4f7760e9d778ed46ea095d5f406d8991f693a1735bd53738893a`.

<a id="symbol-9945d466e4b4f514"></a>

### `stav_kontejneru`

`SYMBOL-9945d466e4b4f514` · zdrojové řádky 663–670 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def stav_kontejneru(vystup: str) -> dict[str, tuple[str, str]]:
```

**Účel:** Převede výpis `docker ps` na slovník služba → (stav, popis stavu).

**Vstupy a předpoklady:** `vystup`: řádky ve tvaru služba, `State` a `Status` oddělené tabulátorem.

**Výstup:** Slovník `{služba: (state, status)}`; stav malými písmeny.

**Postup a rozhodování:** Řádky s méně než třemi poli nebo s prázdnou službou přeskočí; pozdější řádek téže služby přepíše dřívější.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Tvar výpisu neověřuje nad rámec počtu polí.

**Volající a návaznosti:** `_kontejnery`. Testy: [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 663–670 (spojených znakem LF, bez dekorátorů): `9d9e4757919704898f531a3c12b6c57cf7e31c51dfd0a746c44e37183f3228b6`.

<a id="symbol-d0ae0308d2a6a0a8"></a>

### `_projekt_compose`

`SYMBOL-d0ae0308d2a6a0a8` · zdrojové řádky 673–679 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _projekt_compose(koren: Path) -> str:
```

**Účel:** Zjistí název projektu compose pro filtr `docker ps`.

**Vstupy a předpoklady:** `koren`.

**Výstup:** Název projektu.

**Postup a rozhodování:** V `deploy/docker-compose.yml` hledá řádek `name:` na začátku řádku (písmena, číslice, `_`, `.` a `-`, případně v uvozovkách). Bez souboru nebo bez `name:` vrátí `deploy`, protože Compose pak bere jméno složky.

**Vedlejší účinky:** Čtení souboru compose.

**Chyby a meze:** Projekt zadaný jinak (proměnná `COMPOSE_PROJECT_NAME`, přepínač `-p`) nepozná.

**Volající a návaznosti:** `_kontejnery`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 673–679 (spojených znakem LF, bez dekorátorů): `a06e2a0a324a04d3fec3e6bd270dc60bc31ceb08baf994c3cc18ffa445f66b35`.

<a id="symbol-80098257402b5b96"></a>

### `vyhodnot_kontejnery`

`SYMBOL-80098257402b5b96` · zdrojové řádky 685–701 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def vyhodnot_kontejnery(z: Zprava, stav: dict[str, tuple[str, str]]) -> None:
```

**Účel:** Ohodnotí stav kontejnerů služeb compose.

**Vstupy a předpoklady:** `z` a `stav` ze `stav_kontejneru`.

**Výstup:** None.

**Postup a rozhodování:** Projde `OCEKAVANE_SLUZBY` (`glucobite`, `glucobite_db`, `nginx`) a pak abecedně další nalezené služby. Chybějící kontejner je upozornění s příkazem `up -d`. Běžící kontejner s `unhealthy` v popisu je chyba, se `starting` upozornění („pusťte doctor za minutu znovu“), jinak OK. Jiný stav než běžící je chyba s vysvětlením, že `restarting` znamená pád ve smyčce; chyby nesou příkaz pro posledních 50 řádků logu služby.

**Vedlejší účinky:** Výpis na terminál a čítače.

**Chyby a meze:** Hodnotí jen text stavu z Dockeru; odpovědi aplikace neověřuje.

**Volající a návaznosti:** `_kontejnery`. Testy: [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 685–701 (spojených znakem LF, bez dekorátorů): `31999e27584dce7c4c05cd5ff2df4273e55f4aab06c37eb4c008ce55099e5831`.

<a id="symbol-8453386fbb52fe88"></a>

### `_kontejnery`

`SYMBOL-8453386fbb52fe88` · zdrojové řádky 704–716 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _kontejnery(z: Zprava, koren: Path) -> None:
```

**Účel:** Kontrola `doctor` pro stav kontejnerů projektu compose.

**Vstupy a předpoklady:** `z` a `koren`.

**Výstup:** None.

**Postup a rozhodování:** Spustí `docker ps -a` s filtrem štítku projektu z `_projekt_compose` a formátem `FORMAT_PS` (služba, stav a popis stavu oddělené tabulátorem), s limitem 20 s. Výsledek předá `vyhodnot_kontejnery` přes `stav_kontejneru`.

**Vedlejší účinky:** Spuštění `docker ps`; do instalace nic nezapisuje.

**Chyby a meze:** Chyba spuštění nebo vypršení limitu je upozornění; nenulový návratový kód je upozornění, že nejspíš chybí právo na Docker (skupina `docker` nebo sudo).

**Volající a návaznosti:** `doctor`, jen když Docker není vypnutý přepínačem a příkaz `docker` je k dispozici.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. Řádky jednotky pocházejí z commitu `562be10e6` (17. 11. 2026), který je předkem revize `1dae80729` backendu 1.56.0 nasazeného 18. 11. 2026, ale ne revize `035b7b1a9` (1.55.3); o verzi pomocníka na konkrétním serveru to nic nedokládá. NOT_EXECUTED (stav na HEAD `fa3bffa2d`).

Otisk přesných řádků 704–716 (spojených znakem LF, bez dekorátorů): `f8f154a862079f63072b9df5537ef5ab88e2e8972241a87466d52d839ff1aec9`.

<a id="symbol-f167a65c6a93b151"></a>

### `doctor`

`SYMBOL-f167a65c6a93b151` · zdrojové řádky 719–733 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def doctor(koren: Path, bez_dockeru: bool = False) -> int:
```

**Účel:** Příkaz `doctor`: jen čte instalaci vlastního serveru a u každého problému řekne proč.

**Vstupy a předpoklady:** `koren` a `bez_dockeru` (skrytý přepínač; přeskočí kontrolu Dockeru).

**Výstup:** 1, když našel aspoň jednu chybu; jinak 0. Upozornění kód nemění.

**Postup a rozhodování:** Vytvoří `Zprava`, vypíše záhlaví, provede `_docker` (není-li vypnut), `_env`, `_soubory`, `_port`, `_nginx_obraz` (od backendu 1.56.4, commit `f838dd1ad`, 20. 11. 2026), `_disk` a `_certifikat`; není-li vypnut Docker a je-li příkaz `docker` k dispozici, ještě `_kontejnery`. Nakonec vypíše souhrn počtu chyb a upozornění. `_disk` měří volné místo pro kořen repozitáře a na POSIX i pro `/var/lib/docker`, leží-li na jiném zařízení: pod 1 GB chyba, pod 5 GB nebo pod 10 % kapacity upozornění. `_certifikat` u každé cesty `ssl_certificate` z `deploy/nginx.conf` zjistí konec platnosti z PEM souboru na hostiteli (adresář `GB_CERT_DIR`, výchozí `/etc/letsencrypt`), a když soubor nepřečte, z běžícího nginx na `127.0.0.1` a veřejném portu z compose (výchozí 443); vypršelý certifikát je chyba, méně než 21 dní upozornění, nezjištěná platnost upozornění s ručním příkazem. `_kontejnery` přečte `docker ps -a` s filtrem projektu compose; u služeb `glucobite`, `glucobite_db`, `nginx` a dalších nalezených hlásí chybějící kontejner a stav „starting“ jako upozornění, stav „unhealthy“ a jiný stav než běžící jako chybu.

**Vedlejší účinky:** Výpis na terminál; spuštění `docker compose version` a `docker ps`, případně `openssl x509`; čtecí TLS spojení na `127.0.0.1` (ověření certifikátu vypnuté, jen datum platnosti) s dočasným souborem v systémové dočasné složce. Do instalace nic nezapisuje.

**Chyby a meze:** Hodnoty tajemství nevypisuje, jen názvy proměnných. Dostupnost serveru z internetu ani odpovědi aplikace neověřuje; certifikát a kontejnery čte jen místně.

**Volající a návaznosti:** `main` (příkaz `doctor`).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky v revizi `fef5eabe5` pocházejí z commitů ae2a0fd9a, 21d11f864, 562be10e6 a f838dd1ad (git blame). Commit `f838dd1ad` (20. 11. 2026, backend 1.56.4) vložil jediný řádek, volání `_nginx_obraz`, a je předkem revize `54018eb58` backendu 1.56.4, nasazeného 20. 11. 2026. Pro první tři commity platí: Commity ae2a0fd9a a 21d11f864 jsou předky revize 035b7b1a9 dřívějšího backendu 1.55.3, commit 562be10e6 (17. 11. 2026) ne; všechny tři jsou předky revize 1dae80729 backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 719–733 (spojených znakem LF, bez dekorátorů): `622bc31e3b8cee86f50ce72b8512c49df1828fb651e240b677008ba8c0392b29`.

<a id="symbol-c31ad879c094e0ab"></a>

### `dohled_klic`

`SYMBOL-c31ad879c094e0ab` · zdrojové řádky 737–756 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def dohled_klic(koren: Path, prepsat: bool) -> int:
```

**Účel:** Příkaz `dohled-klic`: zapíše klíč dohledu z `.env` do `deploy/dohled-secrets/service-key` a zpřístupní ho kontejneru dohledu.

**Vstupy a předpoklady:** `koren` a `prepsat`.

**Výstup:** 0 při úspěchu; 2 při STOP; 3, když je soubor zapsán, ale kontejner ho nepřečte.

**Postup a rozhodování:** STOP (2), když chybí `.env`, když je `ADMIN_DASHBOARD_SERVICE_KEY` kratší než 32 znaků nebo obsahuje `CHANGE_ME`, a když cílový soubor existuje bez `--prepsat`. S `--prepsat` starý soubor smaže. Klíč zapíše přes `_zapis_tajne`. Mimo POSIX skončí 0; na POSIX vrátí 0 nebo 3 podle `_zpristupni_dohledu`.

**Vedlejší účinky:** Vytvoří nebo nahradí soubor klíče dohledu; na POSIX mění práva a vlastníka.

**Chyby a meze:** Hodnotu klíče nevypisuje. Když po smazání starého souboru selže zápis, soubor nezůstane žádný.

**Volající a návaznosti:** `main` (příkaz `dohled-klic`; výchozí větev rozcestníku).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `ae2a0fd9a`, `abcd7d900` (git blame). Všechny jsou předky revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 737–756 (spojených znakem LF, bez dekorátorů): `c136f9e404c8e789ba729c829919459c78aaf3143b972f4e67089e950435ded8`.

<a id="symbol-2f3c5e5917fdbccf"></a>

### `_zpristupni_dohledu`

`SYMBOL-2f3c5e5917fdbccf` · zdrojové řádky 759–787 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _zpristupni_dohledu(cil: Path, koren: Path) -> bool:
```

**Účel:** Nastaví práva souboru klíče tak, aby ho přečetl kontejner dohledu (UID 10001) a běžný uživatel, ale nikdo další.

**Vstupy a předpoklady:** `cil` (soubor klíče) a `koren`.

**Výstup:** True při úspěchu; False, když je potřeba ruční oprava.

**Postup a rozhodování:** Složce nastaví práva 755 a souboru 640 a zkusí vlastníka 10001 se skupinou z `_skupina_hostitele`. Při `PermissionError` bez sudo vrátí `_prava_rucne()`; se sudo vysvětlí důvod a spustí `sudo chown` (může se zeptat na heslo uživatele). Selhání spuštění nebo nenulový kód vede na `_prava_rucne()`. Jiná `OSError` (například nepodporovaná změna vlastníka v kontejneru bez roota nebo systém jen pro čtení) vede rovnou na ruční postup. Při úspěchu vypíše OK.

**Vedlejší účinky:** Mění práva složky a souboru a vlastníka souboru; může spustit `sudo`.

**Chyby a meze:** Obě změny práv jsou mimo blok `try`, takže jejich `OSError` by skončila výpisem výjimky. Hodnotu klíče nevypisuje.

**Volající a návaznosti:** `dohled_klic`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `abcd7d900`, `784919a35` (git blame). Všechny jsou předky revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 759–787 (spojených znakem LF, bez dekorátorů): `267a1ecbc84c207b5d973c5fadb61183b40b0d6e9dd0590b6014a014f7c68a50`.

<a id="symbol-e1f537344e726bd2"></a>

### `_prava_rucne`

`SYMBOL-e1f537344e726bd2` · zdrojové řádky 790–795 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _prava_rucne() -> bool:
```

**Účel:** Vypíše upozornění, že soubor klíče je zapsán, ale kontejner dohledu ho zatím nepřečte, a ruční opravu.

**Vstupy a předpoklady:** Bez parametrů.

**Výstup:** Vždy False.

**Postup a rozhodování:** Tři výpisy: upozornění, úvod a příkazy `RUCNI_PRAVA`.

**Vedlejší účinky:** Výpis na terminál.

**Chyby a meze:** Nic neopravuje.

**Volající a návaznosti:** `_zpristupni_dohledu`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `abcd7d900` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 790–795 (spojených znakem LF, bez dekorátorů): `82cbf6e0242ef9fbc8761990281fc263f8c1f559de1cd5dc04b55968ffc9d1ed`.

<a id="symbol-f12a65921b175e89"></a>

### `normalizuj_otisk`

`SYMBOL-f12a65921b175e89` · zdrojové řádky 813–824 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def normalizuj_otisk(text: str) -> str:
```

**Účel:** Převede otisk SHA-256 podpisového certifikátu z běžných zápisů na tvar dvojic velkých hexadecimálních znaků oddělených dvojtečkou.

**Vstupy a předpoklady:** `text`: otisk s dvojtečkami nebo bez nich, malými či velkými písmeny, případně s předponou `SHA256:` a mezerami.

**Výstup:** Řetězec 32 dvojic oddělených dvojtečkou.

**Postup a rozhodování:** Ořízne text, odstraní předponu `sha256` nebo `sha-256` s volitelnou dvojtečkou nebo rovnítkem (bez ohledu na velikost písmen), odstraní mezery a dvojtečky, ověří přesně 64 hexadecimálních znaků, převede na velká písmena a rozdělí po dvou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Jiný počet nebo jiné znaky vyvolají `ValueError` s vysvětlením.

**Volající a návaznosti:** `_assetlinks_shoda`, `id_aplikace_z_otisku`, `sestav_assetlinks`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 813–824 (spojených znakem LF, bez dekorátorů): `d75caf84d7f46e543f480ad40253b8b6a684ebfb6094143591df035306abffae`.

<a id="symbol-efe6e1a4e18ba940"></a>

### `id_aplikace_z_otisku`

`SYMBOL-efe6e1a4e18ba940` · zdrojové řádky 827–829 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def id_aplikace_z_otisku(otisk: str) -> str:
```

**Účel:** Odvodí ID vlastního sestavení aplikace z otisku podpisového certifikátu.

**Vstupy a předpoklady:** `otisk` v libovolném tvaru, který přijme `normalizuj_otisk`.

**Výstup:** `ID_PREDPONA` následované prvními 12 hexadecimálními znaky otisku malými písmeny.

**Postup a rozhodování:** Normalizuje otisk, odstraní dvojtečky, převede na malá písmena a vezme prvních `ID_HEX` znaků. Komentář ve zdroji uvádí, že stejnou definici používá sestavení APK.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neplatný otisk vyvolá `ValueError`.

**Volající a návaznosti:** `_assetlinks_shoda`, `sestav_assetlinks`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 827–829 (spojených znakem LF, bez dekorátorů): `956fc28c4447309d83442c259d0ae67b818955c681e6f40a9d3b2a7fc2d222e7`.

<a id="symbol-00d0a319690f71d0"></a>

### `sestav_assetlinks`

`SYMBOL-00d0a319690f71d0` · zdrojové řádky 832–845 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def sestav_assetlinks(otisk: str, id_aplikace: str | None = None) -> str:
```

**Účel:** Sestaví obsah `assetlinks.json`, podle kterého Android otevře odkaz obnovy hesla přímo v aplikaci.

**Vstupy a předpoklady:** `otisk` a volitelné `id_aplikace` (výchozí se odvodí z otisku).

**Výstup:** Text JSON s odsazením 2, jen ASCII, zakončený LF.

**Postup a rozhodování:** Normalizuje otisk a určí ID. Ověří tvar ID balíčku Android (aspoň dvě části, každá začíná písmenem). Sestaví seznam s jedním prohlášením: vztah `delegate_permission/common.handle_all_urls`, `namespace` `android_app`, název balíčku a seznam s otiskem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neplatný otisk nebo ID vyvolá `ValueError`.

**Volající a návaznosti:** `assetlinks`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 832–845 (spojených znakem LF, bez dekorátorů): `91722dc17e4ee7c44de96579fcd5975335813cdea7f403d2d1c0902ead383d43`.

<a id="symbol-d5af90b0d39e48e0"></a>

### `assetlinks`

`SYMBOL-d5af90b0d39e48e0` · zdrojové řádky 848–877 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def assetlinks(koren: Path, otisk: str | None, prepsat: bool = False, id_aplikace: str | None = None) -> int:
```

**Účel:** Příkaz `assetlinks`: z otisku certifikátu APK vyrobí `deploy/nginx/public/assetlinks.json`.

**Vstupy a předpoklady:** `koren`, `otisk`, `prepsat` a volitelné `id_aplikace`.

**Výstup:** 0 při zápisu, shodě nebo přeskočení; 2 při STOP.

**Postup a rozhodování:** Prázdný otisk: vypíše PŘESKOČENO s vysvětlením a vrátí 0. `ValueError` ze `sestav_assetlinks`: STOP (2), nic nezapíše. Když soubor existuje se stejným obsahem, vypíše OK a vrátí 0. Když existuje s jiným obsahem bez `--prepsat` a bez zástupného `CHANGE_ME`, STOP (2): nový otisk znamená jinou APK a starou by Android přestal ověřovat. Jinak vytvoří složku, zapíše soubor s konci řádků LF, na POSIX nastaví práva 644 a vypíše ID aplikace a postup ověření v telefonu.

**Vedlejší účinky:** Zapíše `deploy/nginx/public/assetlinks.json`.

**Chyby a meze:** Soubor se zástupným otiskem přepíše i bez `--prepsat`. Otisk není tajný, proto soubor může číst každý.

**Volající a návaznosti:** `main` (příkaz `assetlinks`), `install` (bez přepsání).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 848–877 (spojených znakem LF, bez dekorátorů): `0a04c281342a33343365eda8a06c9b0d4ace0a8b6669154a04e49efa48d031ed`.

<a id="symbol-0f1e1d3a31ff882c"></a>

### `reset_heslo_prikaz`

`SYMBOL-0f1e1d3a31ff882c` · zdrojové řádky 885–888 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def reset_heslo_prikaz(email: str, platnost_minut: int) -> list[str]:
```

**Účel:** Sestaví příkaz, který v kontejneru backendu spustí obnovu hesla správcem.

**Vstupy a předpoklady:** `email` a `platnost_minut`.

**Výstup:** Seznam argumentů pro `subprocess.run`: `docker compose` se souborem `deploy/docker-compose.yml` a `--env-file .env`, `exec -T glucobite python scripts/reset_heslo.py <email> --platnost-minut <N>`.

**Postup a rozhodování:** Vrátí pevný seznam s dosazeným e-mailem a počtem minut.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vstupy neověřuje; dělá to `reset_heslo`.

**Volající a návaznosti:** `reset_heslo`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 885–888 (spojených znakem LF, bez dekorátorů): `f18fc38df7f5f4bcc70ac66d1414f1c866ffa0ec6b4b5dcb9373993380ec3782`.

<a id="symbol-28607b9468d2f3d5"></a>

### `reset_heslo`

`SYMBOL-28607b9468d2f3d5` · zdrojové řádky 891–915 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def reset_heslo(koren: Path, email: str, platnost_minut: int) -> int:
```

**Účel:** Příkaz `reset-heslo`: na serveru bez odchozí pošty vydá jednorázový kód pro obnovu zapomenutého hesla. Logiku dělá skript backendu.

**Vstupy a předpoklady:** `koren`, `email` účtu a `platnost_minut` (výchozí 60 z rozcestníku).

**Výstup:** Návratový kód příkazu v kontejneru; 2 při STOP.

**Postup a rozhodování:** STOP (2), když e-mail neprojde jednoduchým vzorem, když platnost není 5 až 120 minut, když chybí `.env` nebo `deploy/docker-compose.yml` a když chybí `docker`. Pak spustí příkaz z `reset_heslo_prikaz` v kořeni repozitáře, bez zachycení výstupu. `OSError` při spuštění je STOP (2). Kód jiný než 0, 2 nebo 3 doplní hláškou CHYBA s radou spustit `doctor`.

**Vedlejší účinky:** Spustí `docker compose exec` v kontejneru backendu; skript backendu vydá kód.

**Chyby a meze:** Výstup jde přímo do terminálu a nikam se neukládá, protože obsahuje jednorázový kód. Kódy 2 a 3 jsou vlastní STOP stavy skriptu backendu.

**Volající a návaznosti:** `main` (příkaz `reset-heslo`).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `04c058e2d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 891–915 (spojených znakem LF, bez dekorátorů): `41117b0667c05b33bccc54b186bf8641633820ba8ac70e558a3f56ce1400728f`.

<a id="symbol-a20c5869118f6ac7"></a>

### `_instalace_ok`

`SYMBOL-a20c5869118f6ac7` · zdrojové řádky 935–946 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _instalace_ok(koren: Path) -> bool:
```

**Účel:** Společná vstupní kontrola příkazů `backup` a `update`: existuje instalace veřejného rozložení a potřebné programy.

**Vstupy a předpoklady:** `koren`.

**Výstup:** True, nebo False po vypsání STOP s důvodem.

**Postup a rozhodování:** Postupně ověří `.env`, `deploy/docker-compose.yml` a `deploy/stehovani/zaloha.sh` a pak programy `docker` a `bash` v cestě. První nesplněná podmínka vypíše STOP a vrátí False.

**Vedlejší účinky:** Jen výpis.

**Chyby a meze:** Ověřuje jen existenci, ne obsah souborů ani běžící Docker.

**Volající a návaznosti:** `backup`, `update`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 935–946 (spojených znakem LF, bez dekorátorů): `e4964ba95ff80a1e96b22371a19c8c308d455237f9eac371cf7a7cfe65514ca9`.

<a id="symbol-00ff017b6b269862"></a>

### `zaloha_prikaz`

`SYMBOL-00ff017b6b269862` · zdrojové řádky 949–953 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def zaloha_prikaz(cil: str | None, dny: int) -> list[str]:
```

**Účel:** Sestaví příkaz pro zálohovací skript veřejného rozložení.

**Vstupy a předpoklady:** `cil` (volitelná cílová složka) a `dny`.

**Výstup:** `["bash", "deploy/stehovani/zaloha.sh"]`, případně `--cil <cíl>`, a vždy `--dny <N>`.

**Postup a rozhodování:** Přidá `--cil` jen při zadaném cíli.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Hodnoty neověřuje.

**Volající a návaznosti:** `backup`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 949–953 (spojených znakem LF, bez dekorátorů): `64ee6fb5d9877c5921bd1d858a9fcc795e382582d00f26815bf19bcef1255d2f`.

<a id="symbol-a49622efbb066e30"></a>

### `backup`

`SYMBOL-a49622efbb066e30` · zdrojové řádky 956–974 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def backup(koren: Path, cil: str | None = None, dny: int = 14) -> int:
```

**Účel:** Příkaz `backup`: záloha databáze a složky `data/` s kontrolou čitelnosti. Celou práci deleguje na `deploy/stehovani/zaloha.sh`.

**Vstupy a předpoklady:** `koren`, `cil` (výchozí `zalohy/` určuje skript) a `dny` (výchozí 14).

**Výstup:** 0 při úspěchu, 1 při chybě zálohy, 2 při STOP.

**Postup a rozhodování:** STOP (2), když je `dny` menší než 1 nebo když neprojde `_instalace_ok`. Vypíše, co se zálohuje, a že `.env` se nezálohuje. Spustí `zaloha_prikaz` v kořeni repozitáře s proměnnou `GB_ROOT` nastavenou na kořen a bez zachycení výstupu. `OSError` je STOP s kódem 1; nenulový kód je CHYBA (1). Při úspěchu poradí držet kopii záloh mimo server.

**Vedlejší účinky:** Zálohovací skript zapíše soubory zálohy.

**Chyby a meze:** `.env` (šifrovací klíče) se nezálohuje; nástroj radí uložit ho jednou zvlášť offline. Vlastní kontroly záloh dělá skript, ne tato funkce.

**Volající a návaznosti:** `main` (příkaz `backup`), `update` (krok 1).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 956–974 (spojených znakem LF, bez dekorátorů): `e99bea819b42a078888b19823a3598bf195055a5cb2da95f35b6df559d0e8f86`.

<a id="symbol-2be3cb5b92f2cae0"></a>

### `_krok`

`SYMBOL-2be3cb5b92f2cae0` · zdrojové řádky 977–978 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _krok(cislo: int, text: str) -> None:
```

**Účel:** Vypíše záhlaví kroku aktualizace ve tvaru „[n/7] text“.

**Vstupy a předpoklady:** `cislo` a `text`.

**Výstup:** None.

**Postup a rozhodování:** Jeden výpis s prázdným řádkem před záhlavím.

**Vedlejší účinky:** Výpis na terminál.

**Chyby a meze:** Počet kroků 7 je pevný.

**Volající a návaznosti:** `update`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 977–978 (spojených znakem LF, bez dekorátorů): `a570c5f48181e2289cfe49e325c89bff43c3f6a31f01e0c56c029df4837f35f7`.

<a id="symbol-cf6e41f58864cd4e"></a>

### `_spust`

`SYMBOL-cf6e41f58864cd4e` · zdrojové řádky 981–982 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _spust(argv: list[str], koren: Path, zachytit: bool = False) -> subprocess.CompletedProcess:
```

**Účel:** Spustí příkaz v kořeni repozitáře, volitelně se zachyceným výstupem.

**Vstupy a předpoklady:** `argv`, `koren` a `zachytit`.

**Výstup:** `subprocess.CompletedProcess`.

**Postup a rozhodování:** `subprocess.run(argv, cwd=koren, capture_output=zachytit, text=True)`.

**Vedlejší účinky:** Spustí externí proces.

**Chyby a meze:** `OSError` při spuštění nezachytává.

**Volající a návaznosti:** `update`.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 981–982 (spojených znakem LF, bez dekorátorů): `4cb43020024b0e934532b713933667d36f744d9bb3dea8a1c51c1c8320b201ca`.

<a id="symbol-7b2f3c304dac1ad2"></a>

### `_navrat`

`SYMBOL-7b2f3c304dac1ad2` · zdrojové řádky 985–1004 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _navrat(koren: Path, puvodni: str, migrace_mozna: bool, dohled: list[str], obraz_dohledu: bool = True) -> None:
```

**Účel:** Vypíše přesný postup návratu ke staré verzi: po neúspěšné aktualizaci a od backendu 1.56.3 i po úspěšné aktualizaci a v ukázce `--jen-ukaz`. Sám nic nevrací.

**Vstupy a předpoklady:** `koren`, `puvodni` (původní revize; v ukázce zástupný text `<soucasna-verze>`), `migrace_mozna`, `dohled` (argumenty profilu) a `obraz_dohledu` (výchozí `True`: obraz dohledu se před aktualizací podařilo schovat).

**Výstup:** None.

**Postup a rozhodování:** Vypíše `git reset --keep <původní revize>` (od commitu `94be2cb83`, 20. 11. 2026, backend 1.56.3; dřív `git checkout <původní revize>`, po kterém repozitář zůstal na odpojeném HEAD a příští `update` skončil STOP), přeznačení schovaného obrazu backendu `pred-aktualizaci` zpět na `latest`, s profilem dohledu a schovaným obrazem dohledu také přeznačení `glucobite-dohled:pred-aktualizaci` na `latest`, a `up -d --no-build` (případně s profilem dohledu). S profilem dohledu bez schovaného obrazu dohledu dodá, že dohled zůstane na nové verzi. Potom vypíše, že repozitář zůstane na své větvi a další aktualizace proběhne normálně. Když mohla proběhnout migrace, upozorní, že stará verze potřebuje i zálohu databáze z této aktualizace, a odkáže na návod sestavení na PC (část Návrat) a složku `zalohy/`. Vždy poradí nic nemazat (žádné `down -v` ani `prune`) a uvede kontaktní adresu projektu.

**Vedlejší účinky:** Jen výpis.

**Chyby a meze:** Příkazy nespouští; návrat databáze má udělat člověk vědomě.

**Volající a návaznosti:** `update`: při selhání kroků 3 až 7 a od commitu `94be2cb83` (20. 11. 2026) i po úspěšném kroku 7 a v ukázce `--jen-ukaz` (se zástupnou revizí a s upozorněním na zálohu databáze).

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky v revizi `fef5eabe5` pocházejí z commitů `92dd7db27` a `94be2cb83` (git blame). Commit `94be2cb83` (20. 11. 2026, backend 1.56.3) změnil tělo: `git reset --keep` místo `git checkout`, návrat obrazu dohledu, parametr `obraz_dohledu` a závěrečná věta o větvi; je předkem revize `121cc5435` backendu 1.56.3, nasazeného 20. 11. 2026. Commit `92dd7db27` je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 985–1004 (spojených znakem LF, bez dekorátorů): `04a41a63409aa7a8e5d3bf8871fdd6aded2744f04ebdb5af08616f7540a5a4c4`.

<a id="symbol-c0fea09098a8b262"></a>

### `update`

`SYMBOL-c0fea09098a8b262` · zdrojové řádky 1007–1121 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def update(koren: Path, verze: str | None, dohled: bool = False, jen_ukaz: bool = False, pokusu: int = 12, pauza_s: float = 5.0) -> int:
```

**Účel:** Příkaz `update`: aktualizace serveru veřejného rozložení v sedmi krocích (záloha, obraz stranou, kód, sestavení, výměna, migrace, kontrola). Při chybě nic samo nevrací.

**Vstupy a předpoklady:** `koren`, `verze` (značka nebo větev; bez ní `git pull --ff-only`), `dohled` (profil dohledu), `jen_ukaz`, `pokusu` (12) a `pauza_s` (5 s).

**Výstup:** 0 při úspěchu nebo ukázce; 1 při selhání kroku; 2 při STOP před zálohou.

**Postup a rozhodování:** STOP (2), když `verze` nemá tvar značky nebo větve (písmeno nebo číslice, pak nejvýš 99 znaků z písmen, číslic, tečky, podtržítka, lomítka a pomlčky). Sestaví příkazy kódu a texty kroků. S `--jen-ukaz` vypíše kroky (s `--dohled` krok 2 i se schováním obrazu dohledu), od commitu `94be2cb83` (20. 11. 2026) i postup návratu se zástupnou revizí `<soucasna-verze>`, a vrátí 0. Jinak: `_instalace_ok`; dostupnost `git`; `git status --porcelain --untracked-files=no` musí projít a být prázdný (jinak STOP 2, „Nic jsem nezměnil“). Od RUN10 (v revizi `fef5eabe5` ř. 1051–1057) bez `--verze` ověří `git symbolic-ref -q HEAD`; na odpojeném HEAD (značka po minulém `update --verze` nebo ruční návrat přes `git checkout`) skončí kódem 2 ještě před zálohou. Od commitu `94be2cb83` poradí pro nejnovější kód hlavní větve `git checkout main` a nový `update`, pro konkrétní vydání `update --verze <znacka>`; dřív jen `update --verze <znacka>`. Vypíše prvních 12 znaků současné revize. Krok 1: `backup`; neúspěch je STOP (1). Krok 2: `docker tag` obrazu backendu `latest` na `pred-aktualizaci`; neúspěch je STOP (1). S `--dohled` (od commitu `94be2cb83`) schová stejně i obraz `glucobite-dohled`; když to nejde (například dohled ještě nebyl sestaven), vypíše POZOR, pokračuje a návrat pak obraz dohledu nevrací. Krok 3: `git fetch --tags` a `git checkout <verze>` nebo `git pull --ff-only`; neúspěch je STOP (1), po neúspěchu jiného příkazu než `fetch` vypíše návrat bez migrace. Krok 4: build (s profilem); neúspěch je STOP (1) s radou při nedostatku paměti a návrat bez migrace. Krok 5: `up -d`; neúspěch je CHYBA (1) a návrat s migrací. Krok 6: `alembic upgrade head` v kontejneru, až `pokusu`krát s pauzou; neúspěch je CHYBA (1) a návrat s migrací. Krok 7: dotaz na `/api/v1/version-info` uvnitř kontejneru backendu, až `pokusu`krát; úspěch vypíše verzi rozhraní, radu spustit `doctor` a smazat starý obraz až po několika dnech (se schovaným obrazem dohledu oba obrazy), od commitu `94be2cb83` i postup návratu pro pozdější problém, a vrátí 0; jinak CHYBA (1) a návrat s migrací.

**Vedlejší účinky:** Záloha, nová značka obrazu backendu (s `--dohled` i obrazu dohledu), změna pracovního stromu gitu, sestavení obrazu, restart kontejnerů a migrace databáze.

**Chyby a meze:** Automatický návrat neexistuje; kód i databázi vrací člověk podle vypsaného postupu. Ukázka `--jen-ukaz` instalaci neověřuje. Krok 2 předpokládá název obrazu ze vzoru compose; při jiném názvu projektu selže. `git status` nesledované soubory ignoruje.

**Volající a návaznosti:** `main` (příkaz `update`).

**Životní cyklus:** Kontrola odpojeného HEAD (v revizi `fef5eabe5` ř. 1051–1057) přibyla v RUN10 B (`b1fae5e01`, ZK-2). Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky v revizi `fef5eabe5` pocházejí z commitů `92dd7db27`, `b1fae5e01` a `94be2cb83` (git blame). Commit `94be2cb83` (20. 11. 2026, backend 1.56.3) přidal schování a návrat obrazu dohledu, výpis postupu návratu v ukázce i po úspěchu a novou hlášku STOP na odpojeném HEAD; je předkem revize `121cc5435` backendu 1.56.3, nasazeného 20. 11. 2026. Commity `92dd7db27` a `b1fae5e01` jsou předky revize `1dae80729` backendu 1.56.0 (nasazen 18. 11. 2026); o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 1007–1121 (spojených znakem LF, bez dekorátorů): `24ffa2b89e24df31c5d02231419a765a9f2c106ef9c9e6c722722a9ef4b03506`.

<a id="symbol-4b43af256bbae862"></a>

### `main`

`SYMBOL-4b43af256bbae862` · zdrojové řádky 1124–1165 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def main(argv: list[str] | None = None) -> int:
```

**Účel:** Rozcestník příkazové řádky pomocníka vlastního serveru.

**Vstupy a předpoklady:** `argv` (výchozí argumenty procesu). Skrytý přepínač `--koren` (výchozí kořen repozitáře odvozený od umístění souboru) a podpříkazy `install`, `doctor`, `dohled-klic`, `assetlinks`, `reset-heslo`, `backup` a `update` s jejich přepínači.

**Výstup:** Návratový kód zvoleného příkazu.

**Postup a rozhodování:** Sestaví `argparse` s povinným podpříkazem, rozparsuje argumenty a podle názvu podpříkazu zavolá `backup`, `update`, `install`, `doctor`, `assetlinks` nebo `reset_heslo`; ve zbývající větvi `dohled_klic`.

**Vedlejší účinky:** Podle zvoleného příkazu.

**Chyby a meze:** Neplatné argumenty ukončí `argparse` vlastní chybou (`SystemExit` s kódem 2).

**Volající a návaznosti:** `sys.exit(main())` při spuštění souboru jako skriptu; testy volají `main` s vlastním seznamem argumentů.

**Životní cyklus:** Běží v procesu příkazu na hostiteli z klonu repozitáře, ne v kontejneru backendu. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `ae2a0fd9a`, `04c058e2d`, `0cc18ceba`, `92dd7db27` (git blame). Všechny jsou předky revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026; o verzi pomocníka na konkrétním serveru to nic nedokládá.

Otisk přesných řádků 1124–1165 (spojených znakem LF, bez dekorátorů): `de24e66095e4c506c7423fbdc61c137ec95e689df3be1a7e3dc71bb23c8f5edc`.

## Definice testů P2

<a id="symbol-0eca0382b5f729a8"></a>

### `_cli`

`SYMBOL-0eca0382b5f729a8` · zdrojové řádky 24–28 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _cli():
```

**Účel:** Načte `deploy/glucobite.py` jako nový samostatný modul, aby každý test měl vlastní kopii.

**Vstupy a předpoklady:** Bez parametrů; cesta `_DEPLOY / "glucobite.py"`.

**Výstup:** Načtený modul (jméno `glucobite_cli_p2`).

**Postup a rozhodování:** `importlib.util.spec_from_file_location`, `module_from_spec` a `spec.loader.exec_module`.

**Vedlejší účinky:** Vykoná nejvyšší úroveň `glucobite.py` (importy, konstanty a definice); `main` se nespustí, protože jméno modulu není `__main__`.

**Chyby a meze:** Chyba v souboru by se projevila už při načtení.

**Volající a návaznosti:** Všechny testy modulu.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 24–28 (spojených znakem LF, bez dekorátorů): `0c852eb09496d9020f1ead187bc33a7cfacf58544d912cd24aeedb62582b0f84`.

<a id="symbol-d09b54d1b581992c"></a>

### `_R`

`SYMBOL-d09b54d1b581992c` · zdrojové řádky 31–34 · stav **NEPROVEDENO** · nová deterministická identita.

```python
class _R:
```

**Účel:** Nejmenší náhrada výsledku `subprocess.run`: jen `returncode` a `stdout`.

**Vstupy a předpoklady:** Viz `_R.__init__`.

**Výstup:** Objekt se dvěma atributy.

**Postup a rozhodování:** Jediná metoda `__init__`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nemá `stderr` ani `args`; testovaný kód je nepoužívá.

**Volající a návaznosti:** `_maketa._run`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 31–34 (spojených znakem LF, bez dekorátorů): `ebd8d65cdf69f61db2de2bb6ce62bd53e015d961dd8241f546462138667d564c`.

<a id="symbol-c1f441f8383379ad"></a>

### `_R.__init__`

`SYMBOL-c1f441f8383379ad` · zdrojové řádky 32–34 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def __init__(self, rc: int = 0, out: str = ""):
```

**Účel:** Uloží návratový kód a text standardního výstupu.

**Vstupy a předpoklady:** `rc` (výchozí 0) a `out` (výchozí prázdný).

**Výstup:** None.

**Postup a rozhodování:** `returncode = rc`, `stdout = out`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Vytvoření `_R(...)` v `_maketa._run`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 32–34 (spojených znakem LF, bez dekorátorů): `7e806c7664df0aa8fea712f79fa1cec4be64c9fa993f7109b2a8dbddd9c2991d`.

<a id="symbol-f80f06222643affe"></a>

### `koren`

`SYMBOL-f80f06222643affe` · zdrojové řádky 38–43 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.fixture` (ř. 37).

```python
def koren(tmp_path: Path) -> Path:
```

**Účel:** Fixture: vymyšlená minimální instalace veřejného rozložení v dočasné složce.

**Vstupy a předpoklady:** Vestavěná fixture `tmp_path`.

**Výstup:** Cesta k dočasnému kořeni.

**Postup a rozhodování:** Zapíše `.env` s jedním vymyšleným řádkem, vytvoří `deploy/stehovani`, zapíše `deploy/docker-compose.yml` s prázdnými službami a `deploy/stehovani/zaloha.sh` jen s hlavičkou interpretu.

**Vedlejší účinky:** Zápis do dočasné složky pytestu.

**Chyby a meze:** Obsah souborů je jen zástupný; skutečná záloha ani Docker se nevolají.

**Volající a návaznosti:** Pytest pro testy s parametrem `koren`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 38–43 (spojených znakem LF, bez dekorátorů): `1c4a2adbafe4a88d2b6479efdc2f51756a037eb56df4c3581886bf541dfa0ca5`.

<a id="symbol-57d9381e1c5d918b"></a>

### `_maketa`

`SYMBOL-57d9381e1c5d918b` · zdrojové řádky 46–56 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _maketa(monkeypatch, cli, selze=lambda argv: False, stdout=lambda argv: ""):
```

**Účel:** Nahradí v načteném modulu spouštění procesů, hledání programů a čekání, aby test zaznamenal příkazy bez skutečného Dockeru a gitu.

**Vstupy a předpoklady:** `monkeypatch`, modul `cli`, funkce `selze(argv)` (výchozí vždy False) a `stdout(argv)` (výchozí prázdný text).

**Výstup:** Seznam `volani` s dvojicemi (argumenty, pojmenované parametry).

**Postup a rozhodování:** Nahradí `cli.shutil.which` anonymní funkcí, která každý program „najde“ v `/usr/bin`, `cli.subprocess.run` vnořenou funkcí `_run` a `time.sleep` funkcí, která nečeká.

**Vedlejší účinky:** `cli.shutil` a `cli.subprocess` jsou sdílené standardní moduly, takže náhrady platí po dobu testu pro celý proces; `monkeypatch` je po testu vrátí.

**Chyby a meze:** Výchozí hodnoty parametrů jsou anonymní funkce (ř. 46); další anonymní funkce jsou na ř. 53 a 55.

**Volající a návaznosti:** Testy příkazů `backup` a `update`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 46–56 (spojených znakem LF, bez dekorátorů): `e1c746b386001cdf29f825294b8e8dcf2ddf3ec027e664759c72da029e781be1`.

<a id="symbol-d9be7cabd3d88819"></a>

### `_maketa._run`

`SYMBOL-d9be7cabd3d88819` · zdrojové řádky 49–51 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _run(argv, **kw):
```

**Účel:** Náhrada `subprocess.run`: zaznamená volání a vrátí smyšlený výsledek.

**Vstupy a předpoklady:** `argv` a pojmenované parametry.

**Výstup:** `_R` s kódem 1, když `selze(argv)` vrátí pravdu, jinak 0, a se `stdout(argv)`.

**Postup a rozhodování:** Připojí kopii argumentů a parametry do `volani` a vytvoří `_R`.

**Vedlejší účinky:** Zápis do seznamu `volani`.

**Chyby a meze:** Neověřuje, že by příkaz skutečně šel spustit.

**Volající a návaznosti:** Testovaný kód přes nahrazené `cli.subprocess.run`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 49–51 (spojených znakem LF, bez dekorátorů): `57a6cefe245f6cb7a3839bca74b4ff46b8665f4ee3b8660ffd1bec8009b813b8`.

<a id="symbol-bb6c2acf9f2762cd"></a>

### `_je`

`SYMBOL-bb6c2acf9f2762cd` · zdrojové řádky 59–60 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _je(argv, *kusy):
```

**Účel:** Pomocník: obsahuje seznam argumentů všechny zadané části?

**Vstupy a předpoklady:** `argv` a části `*kusy`.

**Výstup:** True nebo False.

**Postup a rozhodování:** `all(k in argv for k in kusy)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Porovnává celé prvky, ne podřetězce.

**Volající a návaznosti:** `test_update_poradi_kroku_2026_11_10`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 59–60 (spojených znakem LF, bez dekorátorů): `35f409295ff82e617128686cab5407571850c9154a7e930fb0780be69f65e65d`.

<a id="symbol-db218c2d942567ee"></a>

### `test_backup_vola_zaloha_sh_z_korene_2026_11_10`

`SYMBOL-db218c2d942567ee` · zdrojové řádky 64–75 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backup_vola_zaloha_sh_z_korene_2026_11_10(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že `backup` volá jen `zaloha.sh` z kořene repozitáře s proměnnou `GB_ROOT` a předá `--cil` a `--dny`.

**Vstupy a předpoklady:** Fixture `koren`, `monkeypatch`, `capsys`; vymyšlená cílová složka a 7 dní.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `main` s `backup --cil … --dny 7` vrátí 0; je právě jedno volání s argumenty `bash deploy/stehovani/zaloha.sh --cil … --dny 7`, `cwd` i `GB_ROOT` jsou kořen a parametry neobsahují `capture_output` ani `stdout`. Výstup obsahuje „OK: zaloha hotova“ a upozornění, že se `.env` nezálohuje.

**Vedlejší účinky:** Jen smyšlené volání; nic se nezálohuje.

**Chyby a meze:** Ověřuje sestavení příkazu, ne skript `zaloha.sh`.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 64–75 (spojených znakem LF, bez dekorátorů): `c1df185fe7b399547bbfc5bea13a829c160235942fb642f98ecd6bb57f94bcbe`.

<a id="symbol-37cc84371a18603a"></a>

### `test_backup_vychozi_cil_a_dny_2026_11_10`

`SYMBOL-37cc84371a18603a` · zdrojové řádky 78–82 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backup_vychozi_cil_a_dny_2026_11_10(koren, monkeypatch):
```

**Účel:** Hlídá výchozí hodnoty: bez přepínačů se nepředá `--cil` a předá se `--dny 14`.

**Vstupy a předpoklady:** `koren`, `monkeypatch`.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `main` s `backup` vrátí 0 a první volání je `bash deploy/stehovani/zaloha.sh --dny 14`.

**Vedlejší účinky:** Jen smyšlené volání.

**Chyby a meze:** Výchozí cíl `zalohy/` určuje skript; test ho neověřuje.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 78–82 (spojených znakem LF, bez dekorátorů): `0e25e7e6ca4f2abe629ee9f27babb6ffe6b2656143907a0946be9ebc1cb49c01`.

<a id="symbol-964779c62e68a5c1"></a>

### `test_backup_chyba_zalohy_neni_ok_2026_11_10`

`SYMBOL-964779c62e68a5c1` · zdrojové řádky 85–90 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backup_chyba_zalohy_neni_ok_2026_11_10(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že neúspěšná záloha je chyba příkazu, ne úspěch.

**Vstupy a předpoklady:** `koren`, `monkeypatch`, `capsys`; `_maketa` s `selze` vždy pravdivým (anonymní funkce ř. 87).

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `main` s `backup` vrátí 1; výstup obsahuje „CHYBA“ a neobsahuje „OK: zaloha hotova“.

**Vedlejší účinky:** Jen smyšlené volání.

**Chyby a meze:** Simuluje jen nenulový kód, ne výjimku při spuštění.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 85–90 (spojených znakem LF, bez dekorátorů): `9ddc85497f0a9e08156e6f9a78120f31cb9b40387f28c9f8666ed9c583d234c4`.

<a id="symbol-a4c6651d5c374350"></a>

### `test_backup_bez_instalace_nic_nespusti_2026_11_10`

`SYMBOL-a4c6651d5c374350` · zdrojové řádky 94–99 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 93).

```python
def test_backup_bez_instalace_nic_nespusti_2026_11_10(koren, monkeypatch, capsys, chybi):
```

**Účel:** Hlídá, že bez úplné instalace `backup` nic nespustí a skončí STOP.

**Vstupy a předpoklady:** `koren`, `monkeypatch`, `capsys`; `chybi` z parametrizace `.env`, `deploy/docker-compose.yml`, `deploy/stehovani/zaloha.sh` (tři případy).

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Smaže zvolený soubor a nahradí `subprocess.run` anonymní funkcí (ř. 97), která test při jakémkoli volání shodí. `main` s `backup` vrátí 2 a výstup obsahuje „`STOP: chybi <soubor>`“.

**Vedlejší účinky:** Smazání souboru v dočasné složce.

**Chyby a meze:** `shutil.which` se nenahrazuje; kontrola souborů v `_instalace_ok` proběhne dřív než hledání programů.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Tři případy parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 94–99 (spojených znakem LF, bez dekorátorů): `8478b738fe56e9aa62194cd36a1c3ce76696e29e3e652021cd2b9a07e0771918`.

<a id="symbol-3e3d234e5e4b40dd"></a>

### `test_backup_spatne_dny_2026_11_10`

`SYMBOL-3e3d234e5e4b40dd` · zdrojové řádky 102–105 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backup_spatne_dny_2026_11_10(koren, monkeypatch):
```

**Účel:** Hlídá, že `--dny 0` skončí STOP bez spuštění zálohy.

**Vstupy a předpoklady:** `koren`, `monkeypatch`.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `subprocess.run` shodí test při volání (anonymní funkce ř. 104); `main` s `backup --dny 0` vrátí 2.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text hlášky nekontroluje.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 102–105 (spojených znakem LF, bez dekorátorů): `21a37764fe2977727473832771f30119c4438210dcc4884adfff4aabbe43ee3c`.

<a id="symbol-19ea7ae36faebd17"></a>

### `test_update_jen_ukaz_nic_nespusti_2026_11_10`

`SYMBOL-19ea7ae36faebd17` · zdrojové řádky 109–116 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_update_jen_ukaz_nic_nespusti_2026_11_10(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že `update --jen-ukaz` jen vypíše sedm kroků a nic nespustí.

**Vstupy a předpoklady:** `koren`, `monkeypatch`, `capsys`.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `subprocess.run` shodí test při volání (anonymní funkce ř. 111). `main` s `update --verze v2027.01.1 --jen-ukaz` vrátí 0 a výstup obsahuje části „1. zaloha“, „2. obraz stranou“, `git checkout` se značkou, `build`, `up -d`, `alembic upgrade head` a „7. kontrola“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Kontroluje jen přítomnost částí, ne jejich pořadí.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 109–116 (spojených znakem LF, bez dekorátorů): `abe9530ef3f08c9ff4a1196c6b9fccb63cf21b5605fa0b12f3254d303bb6cadc`.

<a id="symbol-4e86c0f6e938dbd7"></a>

### `_uspech`

`SYMBOL-4e86c0f6e938dbd7` · zdrojové řádky 119–124 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _uspech(argv):
```

**Účel:** Smyšlený standardní výstup pro úspěšnou aktualizaci.

**Vstupy a předpoklady:** `argv`.

**Výstup:** Pro `git rev-parse` vymyšlenou revizi, pro příkaz s `python` text „1“, jinak prázdný text.

**Postup a rozhodování:** Dvě podmínky a výchozí prázdný řetězec.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Revize je vymyšlená.

**Volající a návaznosti:** Testy aktualizace jako parametr `stdout` pro `_maketa`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 119–124 (spojených znakem LF, bez dekorátorů): `090ac798686decf1f99117b5d20ec029cff095fabe78eef005d64159acba5eaf`.

<a id="symbol-55a67992430502dc"></a>

### `test_update_poradi_kroku_2026_11_10`

`SYMBOL-55a67992430502dc` · zdrojové řádky 127–149 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_update_poradi_kroku_2026_11_10(koren, monkeypatch, capsys):
```

**Účel:** Hlídá přesné pořadí příkazů úspěšné aktualizace se značkou a to, že žádný příkaz nemaže data.

**Vstupy a předpoklady:** `koren`, `monkeypatch`, `capsys`; `_maketa` se `stdout=_uspech`.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `main` s `update --verze v2027.01.1` vrátí 0. Prvních devět volání je: `git status --porcelain --untracked-files=no`, `git rev-parse HEAD`, `bash deploy/stehovani/zaloha.sh --dny 14`, `docker tag` obrazu `latest` na `pred-aktualizaci`, `git fetch --tags`, `git checkout` se značkou, compose `build`, compose `up -d` a compose `exec -T glucobite alembic upgrade head`. Desáté volání obsahuje `exec`, `-T`, `glucobite` a `python` (pomocník `_je`) a jeho poslední argument obsahuje `/api/v1/version-info`. Žádné volání nemá prvek `-v`, `prune` ani `down`. Výstup obsahuje prvních 12 znaků smyšlené revize a „Aktualizace hotova“.

**Vedlejší účinky:** Jen smyšlená volání.

**Chyby a meze:** Se zadanou značkou se `git symbolic-ref` nevolá, proto v pořadí chybí. Zákaz mazání ověřuje jen celé prvky argumentů.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 127–149 (spojených znakem LF, bez dekorátorů): `d5ce72edb152f81c9dd1027cd3569957fe4b21c92dc3e9eef35ca7ba998b18e1`.

<a id="symbol-9e6ddaec832cff9a"></a>

### `test_update_bez_verze_pull_ff_only_a_dohled_2026_11_10`

`SYMBOL-9e6ddaec832cff9a` · zdrojové řádky 152–159 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_update_bez_verze_pull_ff_only_a_dohled_2026_11_10(koren, monkeypatch):
```

**Účel:** Hlídá, že bez značky se kód stáhne přes `git pull --ff-only` a s `--dohled` se sestavuje i spouští s profilem dohledu.

**Vstupy a předpoklady:** `koren`, `monkeypatch`; `stdout=_uspech`.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `main` s `update --dohled` vrátí 0; volání obsahují `git pull --ff-only`, compose `--profile dohled build` a compose `--profile dohled up -d`.

**Vedlejší účinky:** Jen smyšlená volání.

**Chyby a meze:** Smyšlený `git symbolic-ref` uspěje (repozitář je na větvi); stav na značce hlídá test z 13. 11. 2026.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 152–159 (spojených znakem LF, bez dekorátorů): `0b6937b1cfa08c719966cb6ca3d0c450b15da41c07786b578e785f5a8657f23f`.

<a id="symbol-14523db519bd1345"></a>

### `test_update_bez_verze_na_znacce_stop_pred_zalohou_2026_11_13`

`SYMBOL-14523db519bd1345` · zdrojové řádky 162–173 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_update_bez_verze_na_znacce_stop_pred_zalohou_2026_11_13(koren, monkeypatch, capsys):
```

**Účel:** Hlídá změnu RUN10 ZK-2: na odpojeném HEAD po minulém `update --verze` skončí `update` bez `--verze` hned STOP, bez zálohy i bez `git pull`.

**Vstupy a předpoklady:** `koren`, `monkeypatch`, `capsys`; `_maketa` se `selze` pravdivým jen pro `git symbolic-ref` (anonymní funkce ř. 167).

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `main` s `update` vrátí 2. Volání jsou přesně dvě: `git status --porcelain --untracked-files=no` a `git symbolic-ref -q HEAD`. Výstup obsahuje „`update --verze <znacka>`“ a „Nic jsem nezmenil“.

**Vedlejší účinky:** Jen smyšlená volání.

**Chyby a meze:** Docstring („Dnes spadne … po opravě projde“) popisuje stav před opravou v témže commitu.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. Test přibyl v RUN10 B (`b1fae5e01`, ZK-2). NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `b1fae5e01` (git blame). `b1fae5e01` (RUN10 B, 13. 11. 2026) je předkem revize `1dae80729` backendu 1.56.0 (nasazen 18. 11. 2026).

Otisk přesných řádků 162–173 (spojených znakem LF, bez dekorátorů): `7af194e5a4a9f8d82a820043c23920c4e139a3f335812bb5dda6fd82054dacf8`.

<a id="symbol-2c47e1a1635e0990"></a>

### `test_update_zmeneny_repo_stop_pred_zalohou_2026_11_10`

`SYMBOL-2c47e1a1635e0990` · zdrojové řádky 176–181 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_update_zmeneny_repo_stop_pred_zalohou_2026_11_10(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že repozitář se změněnými sledovanými soubory aktualizaci zastaví ještě před zálohou.

**Vstupy a předpoklady:** `koren`, `monkeypatch`, `capsys`; smyšlený výstup `git status` s jedním změněným souborem (anonymní funkce ř. 178).

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `main` s `update --verze v1` vrátí 2, jediné volání je `git status …` a výstup obsahuje „Nic jsem nezmenil“.

**Vedlejší účinky:** Jen smyšlené volání.

**Chyby a meze:** Nesledované soubory se nezkoušejí.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 176–181 (spojených znakem LF, bez dekorátorů): `643ebb0b1e911e215e673dcf41bce4370200a53fd0c07be886935deec0b353b2`.

<a id="symbol-f4545dafba4edb15"></a>

### `test_update_bez_zalohy_dal_nejde_2026_11_10`

`SYMBOL-f4545dafba4edb15` · zdrojové řádky 184–190 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_update_bez_zalohy_dal_nejde_2026_11_10(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že bez platné zálohy aktualizace dál nepokračuje.

**Vstupy a předpoklady:** `koren`, `monkeypatch`, `capsys`; `selze` pro volání se `zaloha.sh` (anonymní funkce ř. 186), `stdout=_uspech`.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `main` s `update --verze v1` vrátí 1; žádné volání nezačíná `docker tag`, `git fetch` ani `git checkout`; výstup obsahuje „bez platne zalohy neaktualizuji“.

**Vedlejší účinky:** Jen smyšlená volání.

**Chyby a meze:** Ověřuje jen první dva prvky argumentů.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 184–190 (spojených znakem LF, bez dekorátorů): `8d7343022f24c356cc509f9996f46a7445c6f60d8c4142f31075b817b42a182b`.

<a id="symbol-1c02924650bed218"></a>

### `test_update_selhany_build_rekne_jak_zpet_2026_11_10`

`SYMBOL-1c02924650bed218` · zdrojové řádky 193–202 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_update_selhany_build_rekne_jak_zpet_2026_11_10(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že po selhaném sestavení se nespustí nová verze a vypíše se postup návratu.

**Vstupy a předpoklady:** `koren`, `monkeypatch`, `capsys`; `selze` pro volání končící `build` (anonymní funkce ř. 195), `stdout=_uspech`.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `main` s `update --verze v1` vrátí 1; compose `up -d` se nevolá. Výstup obsahuje „JAK SE VRATIT“, `git reset --keep` s celou smyšlenou revizí (od commitu `94be2cb83`, 20. 11. 2026; dřív `git checkout`), přeznačení obrazu `pred-aktualizaci` zpět na `latest`, odkaz na návod sestavení na PC a kontaktní adresu projektu.

**Vedlejší účinky:** Jen smyšlená volání.

**Chyby a meze:** Kontroluje jen podřetězce výstupu.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky v revizi `fef5eabe5` pocházejí z commitů `92dd7db27` a `94be2cb83` (git blame). Commit `94be2cb83` (20. 11. 2026, backend 1.56.3) změnil jedno očekávání na `git reset --keep` a je předkem revize `121cc5435` backendu 1.56.3, nasazeného 20. 11. 2026; commit `92dd7db27` je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 193–202 (spojených znakem LF, bez dekorátorů): `1c6eb39d19ac5fe26fb524e96490c4b4626e0c8745f0d0767296ebf6e53726ae`.

<a id="symbol-36ccdf4520dfa8fd"></a>

### `test_update_neodpovida_po_startu_navrat_vc_databaze_2026_11_10`

`SYMBOL-36ccdf4520dfa8fd` · zdrojové řádky 205–210 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_update_neodpovida_po_startu_navrat_vc_databaze_2026_11_10(koren, monkeypatch, capsys):
```

**Účel:** Hlídá, že když server po aktualizaci neodpovídá, výstup upozorní i na návrat databáze ze zálohy.

**Vstupy a předpoklady:** `koren`, `monkeypatch`, `capsys`; `selze` pro volání s `python` (anonymní funkce ř. 207), `stdout=_uspech`.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Všech 12 pokusů kontroly verze selže (čekání je nahrazeno). `main` s `update --verze v1` vrátí 1; výstup obsahuje „neodpovida“ a „ZALOHU databaze“.

**Vedlejší účinky:** Jen smyšlená volání.

**Chyby a meze:** Migrace v testu projde, protože její příkaz `python` neobsahuje.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 205–210 (spojených znakem LF, bez dekorátorů): `a30d0bcf400b5e16d7f98744ee5e35920766f053b2cc4694febccf56e64f0f00`.

<a id="symbol-04c5c57082c67b62"></a>

### `test_update_spatna_verze_stop_2026_11_10`

`SYMBOL-04c5c57082c67b62` · zdrojové řádky 214–218 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 213).

```python
def test_update_spatna_verze_stop_2026_11_10(koren, monkeypatch, verze):
```

**Účel:** Hlídá, že hodnota `--verze`, která nemá tvar značky, skončí STOP bez spuštění čehokoli.

**Vstupy a předpoklady:** `koren`, `monkeypatch`; `verze` z parametrizace: text s oddělovačem příkazů shellu, text začínající pomlčkou a text s mezerou (tři případy).

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `subprocess.run` shodí test při volání (anonymní funkce ř. 217). `main` s `update --verze=<hodnota>` vrátí 2.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text hlášky nekontroluje.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Tři případy parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 214–218 (spojených znakem LF, bez dekorátorů): `23253dbf909869eab766770ef503a0b81a96420bb12537c6e1704908773b869c`.

<a id="symbol-71dcf51b05ac73c0"></a>

### `test_navody_znaji_backup_a_update_2026_11_10`

`SYMBOL-71dcf51b05ac73c0` · zdrojové řádky 221–228 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_navody_znaji_backup_a_update_2026_11_10():
```

**Účel:** Hlídá, že návody znají příkazy `backup` a `update`.

**Vstupy a předpoklady:** Bez parametrů; čte `deploy/README.md` a, existuje-li, `docs/self-host/NAVOD-SESTAVENI-NA-PC.md`.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `deploy/README.md` musí obsahovat `python3 deploy/glucobite.py backup` i `python3 deploy/glucobite.py update`. Když návod sestavení na PC existuje, musí obsahovat `python3 deploy/glucobite.py update --verze` a nesmí obsahovat větu, že příkaz pro aktualizaci chybí.

**Vedlejší účinky:** Jen čtení souborů.

**Chyby a meze:** Ve veřejné kopii bez návodu na PC se kontroluje jen `deploy/README.md`. Hledá jen podřetězce.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `92dd7db27` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 221–228 (spojených znakem LF, bez dekorátorů): `ef6e6530619e727542d707ff1c094eb9a04b88b2d5b3b2bd9c8f1d3263fec8ab`.

## Testy STOP z `assetlinks` v `install`

Testový modul `deploy/tests/test_install_assetlinks_stop_2026_11_13.py` přibyl commitem `2e686dc1d` (13. 11. 2026) spolu s opravou `install` (FIND-D3-2651). Celý zdroj byl přečten ve stavu HEAD `2e686dc1d` a na HEAD `a623160ba` je beze změny: 92 řádků, SHA-256 (po převodu konců řádků na LF) `fd23a11c17e314fa426e63ec20b927b6829bfc2c820f2308d5f9aaf60baeb96e`, sedm definic. Parametrizace dává dohromady šest případů (3 + 1 + 1 + 1). Hranice definic určila syntaktická analýza textu blobu (`ast.parse`); nic se neimportovalo ani nevykonalo. Commit `2e686dc1d` je předkem revize `1dae80729` backendu 1.56.0 (nasazen 18. 11. 2026); test sám není součástí obrazu backendu. **Žádný zde popsaný test ani import nebyl vykonán (NOT_EXECUTED).**

Deklarace modulu: `_DEPLOY` (ř. 18, složka `deploy/`), `_REPO` (ř. 19, kořen repozitáře), `_OTISK_HEX` a `_JINY_OTISK` (ř. 20–21, dva vymyšlené otisky v hexadecimálním tvaru) a `_ARGS` (ř. 22, argumenty příkazu `install` s vymyšleným e-mailem a doménou). Hodnoty se na stránce neuvádějí. Testy pracují jen v dočasných složkách a skutečný `.env` nečtou.

- [`_cli`](#symbol-89105fb3bf6c784c) — Načte `deploy/glucobite.py` jako samostatný modul pod vlastním jménem, aby testy mohly volat jeho funkce.
- [`koren`](#symbol-3eb16427db1ad990) — Fixture: dočasný kořen instalace se vzorem `.env.example`.
- [`_al_cesta`](#symbol-0afa37a5be41e09d) — Vrátí cestu k `deploy/nginx/public/assetlinks.json` v daném kořeni.
- [`test_neplatny_otisk_stop_a_zadny_env_2026_11_13`](#symbol-7e24cca7611e9aaf) — Hlídá, že `install` s neplatným otiskem skončí STOP s kódem 2 a nezapíše `.env` ani `assetlinks.json`.
- [`test_existujici_jiny_assetlinks_stop_a_zadny_env_2026_11_13`](#symbol-828e72e627e9c46a) — Hlídá, že `install` s otiskem, ke kterému nepatří už existující `assetlinks.json`, skončí STOP s kódem 2, nezapíše `.env` a soubor nezmění.
- [`test_existujici_stejny_nebo_vzor_projde_2026_11_13`](#symbol-d7c1d57cd56da9ee) — Hlídá, že existující `assetlinks.json` se stejným obsahem nebo se zástupným `CHANGE_ME` instalaci nezastaví.
- [`test_selhani_assetlinks_po_zapisu_env_neni_nula_2026_11_13`](#symbol-9ffcebcf374db011) — Hlídá pojistku: když `assetlinks` selže až po zápisu `.env`, `install` neskončí 0 a vypíše, co je zapsané.

<a id="symbol-89105fb3bf6c784c"></a>

### `_cli`

`SYMBOL-89105fb3bf6c784c` · zdrojové řádky 25–29 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _cli():
```

**Účel:** Načte `deploy/glucobite.py` jako samostatný modul pod vlastním jménem, aby testy mohly volat jeho funkce.

**Vstupy a předpoklady:** Bez parametrů; soubor `deploy/glucobite.py` ve složce nad testy.

**Výstup:** Načtený modul pomocníka.

**Postup a rozhodování:** Přes `importlib.util.spec_from_file_location` vytvoří ze souboru `glucobite.py` modul s vlastním jménem a načte ho (`exec_module`). Každé volání vrátí novou kopii.

**Vedlejší účinky:** Při načtení se vykoná jen kód na úrovni modulu pomocníka (importy, konstanty a definice); žádný jeho příkaz se nespustí.

**Chyby a meze:** Chybějící soubor nebo chyba při načtení shodí test, který funkci volá.

**Volající a návaznosti:** `test_neplatny_otisk_stop_a_zadny_env_2026_11_13`, `test_existujici_jiny_assetlinks_stop_a_zadny_env_2026_11_13`, `test_existujici_stejny_nebo_vzor_projde_2026_11_13`, `test_selhani_assetlinks_po_zapisu_env_neni_nula_2026_11_13`.

**Životní cyklus:** Pomocná funkce testů. NOT_EXECUTED. Řádky jednotky na HEAD `2e686dc1d` pocházejí z commitu `2e686dc1d` (git blame), který je předkem revize `1dae80729` backendu 1.56.0 (nasazen 18. 11. 2026).

Otisk přesných řádků 25–29 (spojených znakem LF, bez dekorátorů): `ca61a2a3125820095a3d470a6e4964dbbfdc0ffec7bc72a9b2af5b9934052d5d`.

<a id="symbol-3eb16427db1ad990"></a>

### `koren`

`SYMBOL-3eb16427db1ad990` · zdrojové řádky 33–35 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.fixture` (ř. 32).

```python
def koren(tmp_path: Path) -> Path:
```

**Účel:** Fixture: dočasný kořen instalace se vzorem `.env.example`.

**Vstupy a předpoklady:** `tmp_path` z pytestu; `.env.example` v kořeni repozitáře.

**Výstup:** Cesta k dočasné složce.

**Postup a rozhodování:** Zkopíruje `.env.example` do `tmp_path` a složku vrátí.

**Vedlejší účinky:** Zápis jen do dočasné složky testu.

**Chyby a meze:** Chybějící `.env.example` shodí přípravu fixture.

**Volající a návaznosti:** Pytest jako fixture pro `test_neplatny_otisk_stop_a_zadny_env_2026_11_13`, `test_existujici_jiny_assetlinks_stop_a_zadny_env_2026_11_13`, `test_existujici_stejny_nebo_vzor_projde_2026_11_13`, `test_selhani_assetlinks_po_zapisu_env_neni_nula_2026_11_13`.

**Životní cyklus:** Fixture s rozsahem funkce: nová pro každý test, který ji žádá. NOT_EXECUTED. Řádky jednotky na HEAD `2e686dc1d` pocházejí z commitu `2e686dc1d` (git blame), který je předkem revize `1dae80729` backendu 1.56.0 (nasazen 18. 11. 2026).

Otisk přesných řádků 33–35 (spojených znakem LF, bez dekorátorů): `c461d7b0d53632261172b5b8dbfbd4d7be194c4f2ea4ab4552d8707e7c3e3b22`.

<a id="symbol-0afa37a5be41e09d"></a>

### `_al_cesta`

`SYMBOL-0afa37a5be41e09d` · zdrojové řádky 38–39 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _al_cesta(koren: Path) -> Path:
```

**Účel:** Vrátí cestu k `deploy/nginx/public/assetlinks.json` v daném kořeni.

**Vstupy a předpoklady:** `koren`: kořen dočasné instalace.

**Výstup:** Cesta k souboru; zda existuje, nezjišťuje.

**Postup a rozhodování:** Spojí kořen se složkami `deploy`, `nginx`, `public` a jménem `assetlinks.json`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Cestu nepřebírá z pomocníka (`ASSETLINKS_CESTA`), ale skládá ji sama; při změně cesty v pomocníkovi by se rozešla.

**Volající a návaznosti:** `test_neplatny_otisk_stop_a_zadny_env_2026_11_13`, `test_existujici_jiny_assetlinks_stop_a_zadny_env_2026_11_13`, `test_existujici_stejny_nebo_vzor_projde_2026_11_13`.

**Životní cyklus:** Pomocná funkce testů. NOT_EXECUTED. Řádky jednotky na HEAD `2e686dc1d` pocházejí z commitu `2e686dc1d` (git blame), který je předkem revize `1dae80729` backendu 1.56.0 (nasazen 18. 11. 2026).

Otisk přesných řádků 38–39 (spojených znakem LF, bez dekorátorů): `bfe632318491ec13cd2ed1348792a89719967f4952a3fc88428af14f0b131562`.

<a id="symbol-7e24cca7611e9aaf"></a>

### `test_neplatny_otisk_stop_a_zadny_env_2026_11_13`

`SYMBOL-7e24cca7611e9aaf` · zdrojové řádky 43–49 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 42).

```python
def test_neplatny_otisk_stop_a_zadny_env_2026_11_13(koren, capsys, spatny):
```

**Účel:** Hlídá, že `install` s neplatným otiskem skončí STOP s kódem 2 a nezapíše `.env` ani `assetlinks.json`.

**Vstupy a předpoklady:** Fixtures `koren` a `capsys`; parametr `spatny` ze tří případů: krátký otisk s dvojtečkou, platný hexadecimální otisk bez posledního znaku a 64 znaků, které nejsou hexadecimální.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Zavolá `main` pomocníka se skrytým `--koren` na dočasný kořen a příkazem `install` s vymyšleným e-mailem a doménou a s `--otisk-apk` v daném tvaru. Očekává návratový kód 2, ve výstupu „STOP: --otisk-apk“, žádný `.env`, žádný `assetlinks.json` a žádnou hlášku o vytvoření `.env`.

**Vedlejší účinky:** Zápis jen do dočasné složky; výstup zachytí `capsys`.

**Chyby a meze:** Přesné znění rady s ukázkou otisku nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Tři případy parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD `2e686dc1d` pocházejí z commitu `2e686dc1d` (git blame), který je předkem revize `1dae80729` backendu 1.56.0 (nasazen 18. 11. 2026).

Otisk přesných řádků 43–49 (spojených znakem LF, bez dekorátorů): `be0ab6eb807c12354ae50d8efdfe48e4351aeaa0ce67a1250e2829ff9a80999a`.

<a id="symbol-828e72e627e9c46a"></a>

### `test_existujici_jiny_assetlinks_stop_a_zadny_env_2026_11_13`

`SYMBOL-828e72e627e9c46a` · zdrojové řádky 52–62 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_existujici_jiny_assetlinks_stop_a_zadny_env_2026_11_13(koren, capsys):
```

**Účel:** Hlídá, že `install` s otiskem, ke kterému nepatří už existující `assetlinks.json`, skončí STOP s kódem 2, nezapíše `.env` a soubor nezmění.

**Vstupy a předpoklady:** Fixtures `koren` a `capsys`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Do dočasného kořene zapíše `assetlinks.json` sestavený funkcí `sestav_assetlinks` z jiného vymyšleného otisku a zavolá `install` s prvním otiskem. Očekává kód 2, ve výstupu hlášku, že soubor už existuje s jiným obsahem, žádný `.env` a původní obsah `assetlinks.json`.

**Vedlejší účinky:** Zápis jen do dočasné složky; výstup zachytí `capsys`.

**Chyby a meze:** Radu, jak pokračovat, nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD `2e686dc1d` pocházejí z commitu `2e686dc1d` (git blame), který je předkem revize `1dae80729` backendu 1.56.0 (nasazen 18. 11. 2026).

Otisk přesných řádků 52–62 (spojených znakem LF, bez dekorátorů): `9071d3cc3678c0caef18fc60c97c5b2e664b98b5e0a7e7d31be47af208c048b9`.

<a id="symbol-d7c1d57cd56da9ee"></a>

### `test_existujici_stejny_nebo_vzor_projde_2026_11_13`

`SYMBOL-d7c1d57cd56da9ee` · zdrojové řádky 65–81 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_existujici_stejny_nebo_vzor_projde_2026_11_13(koren, capsys, tmp_path):
```

**Účel:** Hlídá, že existující `assetlinks.json` se stejným obsahem nebo se zástupným `CHANGE_ME` instalaci nezastaví.

**Vstupy a předpoklady:** Fixtures `koren`, `capsys` a `tmp_path`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Nejprve do kořene zapíše `assetlinks.json` se stejným obsahem, jaký pomocník sestaví ze zadaného otisku; `install` musí vrátit 0 a `.env` musí vzniknout. Pak ve druhé dočasné složce pod `tmp_path` se zkopírovaným `.env.example` připraví vzor `assetlinks.json` se zástupným `CHANGE_ME`; `install` musí vrátit 0, `.env` musí vzniknout a `assetlinks.json` už nesmí `CHANGE_ME` obsahovat, tedy se přepíše i bez `--prepsat`.

**Vedlejší účinky:** Zápis jen do dočasných složek; výstup zachytí `capsys`, test ho nečte.

**Chyby a meze:** Obsah vzniklého `.env` ani výstup nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD `2e686dc1d` pocházejí z commitu `2e686dc1d` (git blame), který je předkem revize `1dae80729` backendu 1.56.0 (nasazen 18. 11. 2026).

Otisk přesných řádků 65–81 (spojených znakem LF, bez dekorátorů): `f11cd31e081267b36585255c03de8767bc120ec110f150737b6003360c153ec6`.

<a id="symbol-9ffcebcf374db011"></a>

### `test_selhani_assetlinks_po_zapisu_env_neni_nula_2026_11_13`

`SYMBOL-9ffcebcf374db011` · zdrojové řádky 84–92 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_selhani_assetlinks_po_zapisu_env_neni_nula_2026_11_13(koren, capsys, monkeypatch):
```

**Účel:** Hlídá pojistku: když `assetlinks` selže až po zápisu `.env`, `install` neskončí 0 a vypíše, co je zapsané.

**Vstupy a předpoklady:** Fixtures `koren`, `capsys` a `monkeypatch`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Přes `monkeypatch.setattr` nahradí v načteném modulu funkci `assetlinks` náhradou, která vždy vrátí 2, a zavolá `install` s platným otiskem. Očekává kód 2, existující `.env`, ve výstupu hlášky, že `.env` je zapsaný a `assetlinks.json` ne, a žádný další krok.

**Vedlejší účinky:** Zápis jen do dočasné složky; výstup zachytí `capsys`.

**Chyby a meze:** Náhrada obchází skutečný `assetlinks`. Test ověřuje jen větev po zápisu `.env`, která podle komentáře ve zdroji při skutečném běhu nastat nemá: obě známé příčiny zastaví kontrola před zápisem.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD `2e686dc1d` pocházejí z commitu `2e686dc1d` (git blame), který je předkem revize `1dae80729` backendu 1.56.0 (nasazen 18. 11. 2026).

Otisk přesných řádků 84–92 (spojených znakem LF, bez dekorátorů): `79685c7b772bf3dd3c764ef988aba07c906ac60085dc650176faf3d490121676`.
