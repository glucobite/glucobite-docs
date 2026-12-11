# Testy dohledu bez údajů majitele a vykání (`admin-dashboard/tests`)

Tato stránka popisuje 44 definic ze sedmi modulů ve `admin-dashboard/tests/`: pomocníka s osolenými otisky údajů majitele a testů, které hlídají, že dohled nemá v kódu a v textech údaje jedné instalace (VV-D, F0 D, Den D, DOH-02, DOH-06) a že čtenáři vyká (RUN9c). Testy stránky Systém doplňují [Referenci stránky Systém](system-stranka.md) a [konfiguraci dohledu](konfigurace.md).

[Reference](../README.md) · [Reference stránky Systém](system-stranka.md) · [Reference verzí](verze.md) · [Testy matice verzí F9 až RUN9](testy-matice-verzi-f9-az-run9.md) · **Testy bez údajů majitele a vykání** · [Testy stavů, popisků a kontroly verze serveru](testy-stavu-popisku-a-verze-serveru.md)

## Původ a způsob čtení

Celý zdroj souborů byl přečten ve stavu HEAD `bee0ab97b`. Moduly `test_vv_d_dohled_bez_adres_majitele_2026_10_29.py`, `test_den_d_vychozi_bez_udaju_majitele_2026_11_05.py` a `test_run9d_nas_karta_verejna_2026_11_10.py` byly znovu přečteny v revizi `aae0f183f`: commit `700456a50` (19. 11. 2026) z nich přesunul pět kontrol produkčního skriptu nasazení do soukromé části testu mimo veřejný kód. Jejich karty zůstávají kvůli stabilním odkazům; řádky, definice a otisky v tabulce platí pro revizi `aae0f183f`.

| Soubor | Řádků | Definic | SHA-256 (po převodu konců řádků na LF) | Přibyl commitem |
|---|---|---|---|---|
| `admin-dashboard/tests/_otisky_majitele.py` | 147 | 7 | `46e49d4af5c1790d1e048e8ed4cd36197a355f667a70ed889cadb5ef0c157889` | `3c63b15df` |
| `admin-dashboard/tests/test_vv_d_dohled_bez_adres_majitele_2026_10_29.py` | 85 | 6 | `1283fe922ea3d3c5deb4afdc8f4c05f81941c3133746aed88396cc1395aab9b6` | `b4d21da06` |
| `admin-dashboard/tests/test_f0_d_system_z_konfigurace_2026_11_03.py` | 97 | 7 | `4785896f49306bedb4f57a9147480cd2762b72d184939c3a28e6f38936f1b708` | `3c63b15df` |
| `admin-dashboard/tests/test_den_d_vychozi_bez_udaju_majitele_2026_11_05.py` | 28 | 1 | `1887ff10d73658c51e8ea0aa57fc9532bdc061d5f5ca5ba73a2b0a4f95728270` | `9d901c024` |
| `admin-dashboard/tests/test_run9c_doh02_banner_2026_11_10.py` | 77 | 5 | `ebc018a50b014b35ade495fa492f8f0414df03f7c03b0440c2ca568372d43b68` | `51362b876` |
| `admin-dashboard/tests/test_run9c_vykani_dohled_2026_11_10.py` | 156 | 8 | `3146b4a48fb07eb995706446302ddcc579b36b751299c485e7e373fd38ee05f5` | `0651afc50` |
| `admin-dashboard/tests/test_run9d_nas_karta_verejna_2026_11_10.py` | 60 | 5 | `305457509bb23dfe295553a5d22d320e680d680583d562be0c5aa36eddfc8b55` | `6cd2820cf` |

Řádky všech definic pocházejí z commitů `0651afc50`, `3c63b15df`, `51362b876`, `6cd2820cf`, `9d901c024`, `b4d21da06` (git blame). Všechny jsou předky revize `d240ba394`, ze které projekt podle evidence nasadil dohled 1.17.17 a backend 1.55.1. Testy ale nejsou součástí obrazu dohledu (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`), takže nasazení o nich nic nedokládá.

Hranice definic určila syntaktická analýza textu blobu (`ast.parse`); nic se neimportovalo ani nevykonalo. Definicí se rozumí funkce, třída, metoda i vnořená funkce nebo třída. Konstanty modulu jsou popsané seskupeně u souboru (D8) a anonymní funkce v kartě definice, ve které leží (N3E-03). **Žádný zde popsaný test ani pomocník nebyl vykonán (NOT_EXECUTED).** Hodnoty otisků, adresy, porty, zkušební domény, e-maily ani jména z testů se na stránce neuvádějí.

## Přehled definic

**`admin-dashboard/tests/_otisky_majitele.py`**

- [`_sul`](#symbol-b8a3e1d5d59218d1) — Najde sůl otisků, nebo rozhodne, že jde o veřejné repo bez soli.
- [`_otisk_se_soli`](#symbol-96b6c485f7d05817) — Spočítá osolený otisk jedné hodnoty.
- [`rezim`](#symbol-281b257f521b8417) — Řekne, v jakém režimu pomocník běží: plná kontrola, nebo veřejné repo.
- [`otisk`](#symbol-356fdd245117d873) — Spočítá osolený otisk hodnoty pro ruční přidání nového otisku.
- [`kousky`](#symbol-b2778e1caf361dcc) — Rozseká text na slova a jejich souvislé kousky, aby se daly porovnat s otisky.
- [`najdi`](#symbol-2f6d9dfeecd154f8) — Zjistí, které ze zadaných otisků se v textu objevují.
- [`popis`](#symbol-cbc018d0662eb96b) — Sestaví čitelnou hlášku o nálezu bez opsání hodnot.

**`admin-dashboard/tests/test_vv_d_dohled_bez_adres_majitele_2026_10_29.py`**

- [`bez_env`](#symbol-7710fd897e12c4b1) — Připraví prostředí bez pěti proměnných adres dohledu, aby se uplatnily výchozí hodnoty.
- [`test_d1_app_bez_adres_majitele_2026_10_29`](#symbol-0876d649b09f26e7) — Hlídá, že žádný soubor zdroje dohledu neobsahuje adresu v místní síti, doménu ani název stroje majitele.
- [`test_d1_vychozi_hodnoty_neutralni_2026_10_29`](#symbol-41ad5ae5216d1800) — Hlídá neutrální výchozí hodnoty konfigurace dohledu bez proměnných prostředí.
- [`test_d1_redeploy_preda_adresy_z_konfigurace_2026_10_29`](#symbol-6d89419b4fb9afb0) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).
- [`test_d2_host_z_konfigurace_2026_10_29`](#symbol-1090910bef508d8a) — Hlídá, že jméno serveru z proměnné `DASHBOARD_PUBLIC_SERVER_HOST` se očistí od schématu a koncového lomítka.
- [`test_d2_navod_openssl_podle_potvrzenky_konfigurace_nebo_nenastaveno_2026_10_29`](#symbol-59195d41d10ad0e5) — Hlídá, odkud bere nápověda u certifikátu jméno serveru: z potvrzenky, z konfigurace, jinak zástupný text.
- [`test_d3_studie_curl_z_konfigurace_2026_10_29`](#symbol-a5cdc02134c8b90f) — Hlídá, že návod `curl` na stránce Studie nemíří na doménu majitele a bez nastaveného jména ukáže zástupnou adresu.

**`admin-dashboard/tests/test_f0_d_system_z_konfigurace_2026_11_03.py`**

- [`bez_env`](#symbol-65b95e9dc64e3688) — Připraví prostředí bez obou proměnných cesty projektu a provozního uživatele.
- [`test_d_sablona_systemu_nema_cestu_ani_uzivatele_natvrdo_2026_11_03`](#symbol-c9a3512606384989) — Hlídá, že šablona stránky Systém nemá cestu projektu ani provozního uživatele instalace majitele a že místa návodů jdou přes konfiguraci.
- [`test_d_vychozi_konfigurace_je_dnesni_text_2026_11_03`](#symbol-18c70d53fa3d29bf) — Hlídá výchozí cestu projektu a provozního uživatele v nastavení dohledu a tvar kontextu `server_ops`.
- [`test_d_jina_konfigurace_bez_udaju_majitele_2026_11_03`](#symbol-3d7a873757a2dbd8) — Hlídá, že jiná instalace dostane v kontextu `server_ops` své hodnoty a že prázdná cesta vrací výchozí.
- [`_render_poznamek`](#symbol-5c7c67147ac39ec3) — Vykreslí jen řádky šablony Systém, které používají `server_ops`, bez celé stránky a backendu.
- [`test_d_vykresleni_vychozi_a_cizi_konfigurace_2026_11_03`](#symbol-db38fc04c4c6df0d) — Hlídá, že vykreslené nápovědy dosadí cestu a uživatele z konfigurace, výchozí i jiné instalace.
- [`test_d_stranka_system_preda_konfiguraci_sablone_2026_11_03`](#symbol-08ce7ee687872eeb) — Hlídá, že stránka Systém předává šabloně kontext `server_ops` z konfigurace.

**`admin-dashboard/tests/test_den_d_vychozi_bez_udaju_majitele_2026_11_05.py`**

- [`test_vychozi_bez_udaju_majitele_2026_11_05`](#symbol-7d2104af71e8cb2d) — Hlídá neutrální výchozí cestu projektu a provozního uživatele a to, že zdroj konfigurace neobsahuje údaje majitele.
- [`test_redeploy_cte_klice_z_dashboard_env_2026_11_05`](#symbol-cad43781f82bfe0e) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).
- [`_bash`](#symbol-94565fd46cd4f5e1) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).
- [`test_cteni_dashboard_env_v_bash_2026_11_05`](#symbol-9981de979b40f985) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).

**`admin-dashboard/tests/test_run9c_doh02_banner_2026_11_10.py`**

- [`_prehled`](#symbol-735de4735c19d1aa) — Nastaví v odpovědi falešného API stav soukromí a počet pacientů a vrátí HTML přehledu.
- [`test_verejna_instalace_pruh_bez_majitele_a_bez_internich_docs`](#symbol-1e91a984b0c7861c) — Hlídá, že na čisté instalaci bez potvrzení a se dvěma pacienty pruh svítí, ale mluví obecně a vyká.
- [`test_produkce_s_potvrzenim_pruh_ani_radek_neuvadi_majitele`](#symbol-0496112eee2fb19a) — Hlídá produkční konfiguraci: pruh nad potvrzeným počtem i tichý řádek potvrzení nemluví o majiteli.
- [`test_zadna_stranka_dohledu_nemluvi_o_majiteli`](#symbol-28a49372f7986e24) — Hlídá, že žádná z devíti stránek dohledu nemluví o majiteli.
- [`test_prehled_bez_pruhu_taky_bez_majitele`](#symbol-b580602f4c066e36) — Hlídá vysvětlivky karet přehledu bez pruhu na čisté instalaci.

**`admin-dashboard/tests/test_run9c_vykani_dohled_2026_11_10.py`**

- [`_py_texty`](#symbol-f500b37ad9cbccc0) — Vybere z modulu Python lidské texty: řetězcové literály a celé f-řetězce bez docstringů.
- [`_bez_komentaru_sablony`](#symbol-3c2d58a40a925c2b) — Odstraní ze šablony komentáře Jinja a HTML se zachováním čísel řádků.
- [`_bez_komentaru_js`](#symbol-82a9aa7f176d3fde) — Odstraní z JavaScriptu blokové a řádkové komentáře.
- [`_nalezy_v_textu`](#symbol-0f6934f5b0be00c0) — Najde v textu tykání a vrátí čitelné nálezy s místem a okolím.
- [`_vsechny_nalezy`](#symbol-5523ad37610d116d) — Projde zdroj dohledu a sesbírá nálezy tykání ze všech lidských textů.
- [`test_dohled_ctenari_vyka_zadne_tykani_v_lidskych_textech`](#symbol-82d679e029a74463) — Hlídá, že lidské texty dohledu nikde netykají.
- [`test_rada_karty_zaloh_je_vykana`](#symbol-a8dcb580e2886ec3) — Hlídá konkrétní příklad z požadavku: rada na kartě záloh vyká.
- [`test_strazce_opravdu_chyta_tykani_a_pousti_vyjimky`](#symbol-082471da170caa5e) — Hlídá samotného strážce: tykání najde a výjimky propustí.

**`admin-dashboard/tests/test_run9d_nas_karta_verejna_2026_11_10.py`**

- [`_karta`](#symbol-a3f9b27936edaea0) — Vyřízne z HTML stránky jednu kartu podle jejího popisku.
- [`test_vychozi_konfigurace_karta_nas_vypnuta`](#symbol-1d5c96a680884de6) — Hlídá, že bez proměnné je karta NAS vypnutá.
- [`test_env_kartu_zapne`](#symbol-05dbfcc44e1a0543) — Hlídá, že proměnná `DASHBOARD_NAS_COPY_CARD=true` kartu zapne.
- [`test_verejna_instalace_bez_nas_a_bez_internich_cest`](#symbol-e3f2d10573d913c7) — Hlídá, že čistá instalace ukáže obecnou kartu „Denní záloha“ bez NAS a bez interních cest.
- [`test_produkce_majitele_karta_nas_zustava`](#symbol-1aa009b6e63fae8d) — Hlídá, že produkční konfigurace kartu NAS dál ukazuje.
- [`test_redeploy_produkce_kartu_zapina`](#symbol-784695d9e5aa80d2) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).

## `admin-dashboard/tests/_otisky_majitele.py`

Pomocný modul strážních testů skupiny F0 A (3. 11. 2026). Strážní testy mají hlídat, že se údaje instalace majitele (doména, adresa v místní síti, název stroje, jméno, e-mailová schránka, cesta projektu a provozní uživatel na serveru) nevrátí do kódu, ale nesmějí je samy obsahovat. Modul proto drží jen osolené otisky SHA-256 těchto hodnot a umí najít, jestli se některá z nich objevila v textu. Sůl je tajná a do veřejného repa nepatří: čte se z proměnné `GB_OTISKY_SUL` nebo ze souboru `tools/export/otisky-majitele-sul.txt` soukromého repa. Režimy: soukromé repo se solí (plná kontrola), soukromé repo bez soli (chyba, aby pojistka nezmizela potichu) a veřejné repo bez soli (otisky se nedají spočítat, hledání vrací prázdno). Stejný pomocník je ještě v `backend/tests/` a `mobile/test/`; shodu otisků a algoritmu podle docstringu hlídá [`backend/tests/test_f0_strazni_testy_otisky_2026_11_03.py`](../testy/backend-pojistka-bezpecnostnich-funkci-otisky-tajemstvi-a-stin-modelu-a.md). Modul se jménem začínajícím podtržítkem pytest jako test nesbírá.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `REPO` (ř. 40): kořen repozitáře, dvě úrovně nad složkou testů.
- `SUL_SOUBOR` (ř. 41): cesta k souboru se solí v soukromém repu (`tools/export/otisky-majitele-sul.txt`).
- `ZNACKA_MASTERU` (ř. 42): soubor `docs/BACKLOG.md`; jeho existence znamená soukromé repo, kde sůl chybět nesmí.
- `KONTROLA` (ř. 45): kontrolní otisk pevného slova; podle něj se pozná špatná sůl (hodnota se zde neopisuje).
- `DOMENA` (ř. 48): otisk domény serveru majitele (hodnota se neopisuje).
- `DOMENA_BEZ_TLD` (ř. 49): otisk domény bez koncovky.
- `DOMENA_ZACATEK` (ř. 50): otisk začátku domény.
- `LAN_IP` (ř. 51): otisk adresy serveru v místní síti.
- `STROJ` (ř. 52): otisk názvu stroje.
- `SMTP` (ř. 53): otisk poskytovatele pošty.
- `EMAIL_JMENO` (ř. 54): otisk části e-mailové adresy před zavináčem.
- `PRIJMENI` (ř. 55): otisk příjmení.
- `JMENO` (ř. 56): otisk křestního jména.
- `PROJEKT_NA_SERVERU` (ř. 57): otisk cesty projektu na serveru.
- `PROVOZNI_UZIVATEL` (ř. 58): otisk provozního uživatele serveru.
- `POPISKY` (ř. 61–73): slovník otisk → lidský popis (co hodnota znamená, ne jaká je) pro hlášky testů.
- `_SLOVO` (ř. 75): regulární výraz „slova“: písmena, číslice, podtržítko a znaky `.`, `@`, `:`, `/`, `-`.
- `_ODDELOVACE` (ř. 76): oddělovače kousků slova: `.`, `@`, `:`, `/`, `-` a podtržítko.
- `_MAX_DELKA` (ř. 77): nejdelší zkoumaný kousek, 80 znaků.

<a id="symbol-b8a3e1d5d59218d1"></a>

### `_sul`

`SYMBOL-b8a3e1d5d59218d1` · zdrojové řádky 81–93 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `lru_cache` (ř. 80).

```python
def _sul() -> bytes | None:
```

**Účel:** Najde sůl otisků, nebo rozhodne, že jde o veřejné repo bez soli.

**Vstupy a předpoklady:** Proměnná prostředí `GB_OTISKY_SUL`, soubor `SUL_SOUBOR` a existence souboru `ZNACKA_MASTERU`.

**Výstup:** Sůl jako bajty UTF-8, nebo None ve veřejném repu.

**Postup a rozhodování:** Vezme oříznutou hodnotu proměnné prostředí. Když je prázdná a soubor se solí existuje, přečte a ořízne jeho obsah. Když sůl pořád chybí: existuje-li značka soukromého repa, vyhodí `AssertionError` s pokynem obnovit sůl ze zálohy (novou nevymýšlet), jinak vrátí None. Výsledek si pamatuje dekorátor `lru_cache(maxsize=1)`.

**Vedlejší účinky:** Čte proměnnou prostředí a nanejvýš jeden soubor. Sůl zůstává v paměti procesu po celou dobu běhu testů.

**Chyby a meze:** `AssertionError` v soukromém repu bez soli. Kvůli mezipaměti se pozdější změna proměnné prostředí v témže procesu neprojeví.

**Volající a návaznosti:** Volají ji `rezim`, `otisk`, `najdi`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3c63b15df` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 81–93 (spojených znakem LF, bez dekorátorů): `b32abf89098ba2f0065253ab0a61a4dbdcbf643df545a699aaf37ba2dd92e499`.

<a id="symbol-96b6c485f7d05817"></a>

### `_otisk_se_soli`

`SYMBOL-96b6c485f7d05817` · zdrojové řádky 97–98 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `lru_cache` (ř. 96).

```python
def _otisk_se_soli(sul: bytes, hodnota: str) -> str:
```

**Účel:** Spočítá osolený otisk jedné hodnoty.

**Vstupy a předpoklady:** `sul` (bajty) a `hodnota` (text).

**Výstup:** Šestnáctkový SHA-256 ze soli, nulového bajtu a hodnoty převedené na malá písmena (UTF-8).

**Postup a rozhodování:** Spojí sůl, bajt 0 a hodnotu malými písmeny a vrátí `hexdigest`. Výsledky si pamatuje `lru_cache(maxsize=200_000)`.

**Vedlejší účinky:** Jen mezipaměť výsledků v procesu.

**Chyby a meze:** Bez chyb pro textovou hodnotu. Velikost písmen se ztrácí záměrně, otisky jsou tedy necitlivé na velikost písmen.

**Volající a návaznosti:** Volají ji `rezim`, `otisk`, `najdi`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3c63b15df` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 97–98 (spojených znakem LF, bez dekorátorů): `3014c8066b68e2856e698a813e6053d44d3569773ad49d986877642d1f2ba47a`.

<a id="symbol-281b257f521b8417"></a>

### `rezim`

`SYMBOL-281b257f521b8417` · zdrojové řádky 101–108 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def rezim() -> str:
```

**Účel:** Řekne, v jakém režimu pomocník běží: plná kontrola, nebo veřejné repo.

**Vstupy a předpoklady:** Sůl z `_sul` a konstanta `KONTROLA`.

**Výstup:** Text `master` (sůl je a sedí) nebo `verejne` (bez soli mimo soukromé repo).

**Postup a rozhodování:** Bez soli vrátí `verejne`. Se solí spočítá otisk pevného kontrolního slova a porovná ho s `KONTROLA`; při neshodě vyhodí `AssertionError`, jinak vrátí `master`.

**Vedlejší účinky:** Žádné kromě volání `_sul` (čtení proměnné prostředí a souboru napoprvé).

**Chyby a meze:** `AssertionError` při špatné nebo poškozené soli a v soukromém repu bez soli (z `_sul`).

**Volající a návaznosti:** Volají ji `otisk`, `najdi`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3c63b15df` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 101–108 (spojených znakem LF, bez dekorátorů): `a4cb636bb74f075d5e15f57337802cef4a4f24b55a64da2d75ba206aee125c47`.

<a id="symbol-356fdd245117d873"></a>

### `otisk`

`SYMBOL-356fdd245117d873` · zdrojové řádky 111–117 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def otisk(hodnota: str) -> str | None:
```

**Účel:** Spočítá osolený otisk hodnoty pro ruční přidání nového otisku.

**Vstupy a předpoklady:** `hodnota`: text, jehož otisk se má přidat mezi konstanty.

**Výstup:** Otisk (šestnáctkový text), nebo None ve veřejném režimu.

**Postup a rozhodování:** Mimo režim `master` vrátí None. Jinak vezme sůl a vrátí `_otisk_se_soli(sul, hodnota)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chyby režimu z `rezim`. Docstring modulu žádá spočítat otisk jen lokálně a hodnotu do repa nepsat.

**Volající a návaznosti:** V `admin-dashboard/` ji žádný modul nevolá (`git grep` na HEAD); je určená k ručnímu výpočtu nového otisku. Stejnojmennou funkci backendové kopie volá [`backend/tests/test_f0_strazni_testy_otisky_2026_11_03.py`](../testy/backend-pojistka-bezpecnostnich-funkci-otisky-tajemstvi-a-stin-modelu-a.md).

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3c63b15df` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 111–117 (spojených znakem LF, bez dekorátorů): `a3a837501dcb68941fac69421cf0d4cf5a207ebe1c6bb4ea6ea680880cc8a827`.

<a id="symbol-b2778e1caf361dcc"></a>

### `kousky`

`SYMBOL-b2778e1caf361dcc` · zdrojové řádky 120–132 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def kousky(text: str) -> set[str]:
```

**Účel:** Rozseká text na slova a jejich souvislé kousky, aby se daly porovnat s otisky.

**Vstupy a předpoklady:** `text`: libovolný text souboru nebo stránky.

**Výstup:** Množina kousků malými písmeny bez prázdného řetězce.

**Postup a rozhodování:** Najde všechna různá slova podle `_SLOVO` a převede je na malá písmena. Pro každé slovo vezme jako začátky pozici 0 a pozice za každým oddělovačem a jako konce pozice oddělovačů a konec slova. Přidá každý úsek se začátkem před koncem a délkou nejvýš `_MAX_DELKA`, ořezaný o oddělovače na krajích. Ze slova `a.b.c` tak vzniknou `a`, `a.b`, `a.b.c`, `b`, `b.c` a `c`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Hodnota rozdělená jiným znakem než oddělovačem (například mezerou nebo uvozovkou uprostřed) se jako celek nenajde. Počet kousků roste kvadraticky s počtem oddělovačů ve slově; délka úseku je omezená.

**Volající a návaznosti:** Volá ji `najdi`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3c63b15df` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 120–132 (spojených znakem LF, bez dekorátorů): `49620b82f7aa50cfad1860fdc3836160c1fbd7921af51b5c890d694aa072027d`.

<a id="symbol-2f6d9dfeecd154f8"></a>

### `najdi`

`SYMBOL-2f6d9dfeecd154f8` · zdrojové řádky 135–142 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def najdi(text: str, otisky) -> set[str]:
```

**Účel:** Zjistí, které ze zadaných otisků se v textu objevují.

**Vstupy a předpoklady:** `text` a `otisky` (množina nebo jiný iterovatelný soubor otisků).

**Výstup:** Množina nalezených otisků (nikdy hodnot); ve veřejném režimu prázdná množina.

**Postup a rozhodování:** Mimo režim `master` vrátí prázdnou množinu. Jinak spočítá osolený otisk každého kousku z `kousky(text)` a vrátí ty, které jsou mezi hledanými.

**Vedlejší účinky:** Žádné kromě mezipaměti otisků.

**Chyby a meze:** Ve veřejném režimu nic nehledá, takže testy, které na ní stojí, ve veřejném repu nic nehlídají (záměr modulu). Chyby režimu z `rezim`.

**Volající a návaznosti:** Volají ji testy dohledu `test_vv_d_dohled_bez_adres_majitele_2026_10_29.py`, `test_f0_d_system_z_konfigurace_2026_11_03.py` a `test_den_d_vychozi_bez_udaju_majitele_2026_11_05.py` (přes `import _otisky_majitele as om`; `git grep` na HEAD).

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3c63b15df` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 135–142 (spojených znakem LF, bez dekorátorů): `4e73f4195dd0b1dc11e4fa13e17ddcc0b98c417fb2e5afe2d17735a5f98aa718`.

<a id="symbol-cbc018d0662eb96b"></a>

### `popis`

`SYMBOL-cbc018d0662eb96b` · zdrojové řádky 145–147 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def popis(nalezene) -> str:
```

**Účel:** Sestaví čitelnou hlášku o nálezu bez opsání hodnot.

**Vstupy a předpoklady:** `nalezene`: otisky vrácené funkcí `najdi`.

**Výstup:** Popisky z `POPISKY` seřazené a spojené čárkou; neznámý otisk se zkrátí na prvních 12 znaků.

**Postup a rozhodování:** Každý otisk převede přes `POPISKY.get`, seřadí a spojí `", "`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez chyb pro otisky v textové podobě.

**Volající a návaznosti:** Pro text hlášky aserce ji volají testy dohledu `test_vv_d_dohled_bez_adres_majitele_2026_10_29.py`, `test_f0_d_system_z_konfigurace_2026_11_03.py` a `test_den_d_vychozi_bez_udaju_majitele_2026_11_05.py` (přes `import _otisky_majitele as om`; `git grep` na HEAD).

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3c63b15df` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 145–147 (spojených znakem LF, bez dekorátorů): `0fce613a75868f7ef8274da42b573829a5f9af0da1d08301ab4e3163c5370603`.

## `admin-dashboard/tests/test_vv_d_dohled_bez_adres_majitele_2026_10_29.py`

Testy VV-D1 až D3 (29. 10. 2026, GlucoBite Open): dohled nesmí mít v kódu adresy serveru majitele. Výchozí hosté, Origin, veřejná adresa a cesta ke klíčům mají být neutrální; jméno serveru v návodu `openssl` u certifikátu bere dohled z potvrzenky, z proměnné `DASHBOARD_PUBLIC_SERVER_HOST`, nebo ukáže zástupný text; návod `curl` na stránce Studie nesmí mířit na doménu majitele. Produkční hodnoty předává kontejneru `deploy/redeploy.sh` ze souboru `dashboard.env` vedle tajemství. Hledání údajů majitele stojí na osolených otiscích z `_otisky_majitele.py`.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_APP` (ř. 24): složka `admin-dashboard/app` (zdroj dohledu).
- `_ZAKAZANE` (ř. 30): množina tří otisků: adresa v místní síti, doména a název stroje majitele.

<a id="symbol-7710fd897e12c4b1"></a>

### `bez_env`

`SYMBOL-7710fd897e12c4b1` · zdrojové řádky 34–38 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.fixture` (ř. 32).

```python
def bez_env(monkeypatch):
```

**Účel:** Připraví prostředí bez pěti proměnných adres dohledu, aby se uplatnily výchozí hodnoty.

**Vstupy a předpoklady:** Vestavěná fixture `monkeypatch`.

**Výstup:** Tentýž objekt `monkeypatch`, aby test mohl proměnné dál nastavovat.

**Postup a rozhodování:** Odstraní `DASHBOARD_ALLOWED_HOSTS`, `DASHBOARD_ALLOWED_ORIGINS`, `DASHBOARD_PUBLIC_URL`, `DASHBOARD_SECRET_DIR` a `DASHBOARD_PUBLIC_SERVER_HOST` (chybějící proměnná nevadí).

**Vedlejší účinky:** Dočasná změna prostředí procesu; `monkeypatch` ji po testu vrátí.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pytest jako fixture pro `test_d1_vychozi_hodnoty_neutralni_2026_10_29`, `test_d2_host_z_konfigurace_2026_10_29`, `test_d2_navod_openssl_podle_potvrzenky_konfigurace_nebo_nenastaveno_2026_10_29`.

**Životní cyklus:** Fixture s rozsahem funkce: nová pro každý test, který ji žádá. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `b4d21da06` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 34–38 (spojených znakem LF, bez dekorátorů): `897e463a275e98fb6262b69917dc8a5a8b8d648faac46cd541b8e2119de6e8ae`.

<a id="symbol-0876d649b09f26e7"></a>

### `test_d1_app_bez_adres_majitele_2026_10_29`

`SYMBOL-0876d649b09f26e7` · zdrojové řádky 41–50 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_d1_app_bez_adres_majitele_2026_10_29():
```

**Účel:** Hlídá, že žádný soubor zdroje dohledu neobsahuje adresu v místní síti, doménu ani název stroje majitele.

**Vstupy a předpoklady:** Všechny soubory `.py`, `.html`, `.js` a `.css` pod `app/` a otisky `_ZAKAZANE`.

**Výstup:** Při splnění návrat None, jinak `AssertionError` se seznamem souborů a popisů nálezů (bez hodnot).

**Postup a rozhodování:** Projde soubory pod `app/` seřazeně, vynechá jiné přípony, každý přečte jako UTF-8 a zavolá `najdi`. Nalezené zapíše jako jméno souboru a popis. Seznam musí být prázdný.

**Vedlejší účinky:** Čte soubory zdroje.

**Chyby a meze:** Ve veřejném režimu (bez soli) vrací `najdi` vždy prázdnou množinu, takže tato část kontroly nic nehlídá; v soukromém repu bez soli test spadne už při hledání soli (`AssertionError`). Hledá jen celé kousky slov podle `kousky`, ne libovolný podřetězec.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `b4d21da06`, `3c63b15df` (git blame). Všechny jsou předky revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 41–50 (spojených znakem LF, bez dekorátorů): `dd85e140c3125a17802f5b0e4c02261bd2797321c432ac5771dbec5ca670f895`.

<a id="symbol-41ad5ae5216d1800"></a>

### `test_d1_vychozi_hodnoty_neutralni_2026_10_29`

`SYMBOL-41ad5ae5216d1800` · zdrojové řádky 53–59 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_d1_vychozi_hodnoty_neutralni_2026_10_29(bez_env):
```

**Účel:** Hlídá neutrální výchozí hodnoty konfigurace dohledu bez proměnných prostředí.

**Vstupy a předpoklady:** Fixture `bez_env` a třída `DashboardSettings` s konstantou `DEFAULT_SECRET_DIR` z `app.config`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Vytvoří `DashboardSettings()` a porovná výchozí `allowed_hosts`, `allowed_origins` a `public_dashboard_url` s doslovnými hodnotami pro místní počítač; `public_server_host` musí být prázdný a `DEFAULT_SECRET_DIR` cesta `/run/secrets/glucobite-dashboard`.

**Vedlejší účinky:** Žádné mimo vytvoření objektu nastavení.

**Chyby a meze:** Hodnoty jsou na HEAD shodné s konstantami `DEFAULT_ALLOWED_HOSTS`, `DEFAULT_ALLOWED_ORIGINS` a `DEFAULT_PUBLIC_DASHBOARD_URL` v `app/config.py` (čtení blobu). Test neověřuje, že je dohled na takové adrese skutečně dostupný.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `bez_env`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `b4d21da06` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 53–59 (spojených znakem LF, bez dekorátorů): `71aae5a7c8bc8430884fd8310d2b29f8036cbb743b65aed08770ae0238c376a7`.

<a id="symbol-6d89419b4fb9afb0"></a>

### `test_d1_redeploy_preda_adresy_z_konfigurace_2026_10_29`

**ID:** `SYMBOL-6d89419b4fb9afb0` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_vv_d_dohled_bez_adres_majitele_2026_10_29.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-1090910bef508d8a"></a>

### `test_d2_host_z_konfigurace_2026_10_29`

`SYMBOL-1090910bef508d8a` · zdrojové řádky 63–66 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 75).

```python
def test_d2_host_z_konfigurace_2026_10_29(bez_env, prefix):
```

**Účel:** Hlídá, že jméno serveru z proměnné `DASHBOARD_PUBLIC_SERVER_HOST` se očistí od schématu a koncového lomítka.

**Vstupy a předpoklady:** Fixture `bez_env`, parametr `prefix` (prázdný, `https://` a `http://`) a funkce `verejny_host_serveru` z `app.config`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Nastaví proměnnou na zkušební jméno serveru s předponou a koncovým lomítkem. Výsledek `verejny_host_serveru()` i pole `public_server_host` nové instance `DashboardSettings` musí být samotné jméno bez předpony a lomítka.

**Vedlejší účinky:** Dočasná proměnná prostředí (vrátí ji `monkeypatch`).

**Chyby a meze:** Zkouší jen tři předpony a jedno koncové lomítko; port ani cestu v hodnotě nezkouší.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `bez_env`; parametr `prefix` z dekorátoru `parametrize`.

**Životní cyklus:** 3 případy parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `b4d21da06` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 63–66 (spojených znakem LF, bez dekorátorů): `c2186b6fe837ef9d7d6ec5d36f57a82be56b28ea0952e1746a630c05fed1dea8`.

<a id="symbol-59195d41d10ad0e5"></a>

### `test_d2_navod_openssl_podle_potvrzenky_konfigurace_nebo_nenastaveno_2026_10_29`

`SYMBOL-59195d41d10ad0e5` · zdrojové řádky 69–78 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_d2_navod_openssl_podle_potvrzenky_konfigurace_nebo_nenastaveno_2026_10_29(bez_env):
```

**Účel:** Hlídá, odkud bere nápověda u certifikátu jméno serveru: z potvrzenky, z konfigurace, jinak zástupný text.

**Vstupy a předpoklady:** Fixture `bez_env`, funkce `_cert_labelled` z `app.backup_status` a konstanta `ZASTUPNA_ADRESA_SERVERU` z `app.config`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Potvrzenka s důvodem `verify_failed` a zkušebním jménem stroje musí dát `reason_label` s tímto jménem a portem TLS. Bez jména v potvrzence, s důvodem `expiring_soon_stale` a s proměnnou `DASHBOARD_PUBLIC_SERVER_HOST` musí nápověda obsahovat příkaz `openssl s_client -connect` se jménem z konfigurace. Bez proměnné a bez jména musí obsahovat zástupnou adresu a nesmí v ní zůstat nevyplněné `{host}`.

**Vedlejší účinky:** Dočasná proměnná prostředí.

**Chyby a meze:** Volá soukromou funkci `_cert_labelled` přímo, nikoli celou stránku Systém.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `bez_env`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `b4d21da06` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 69–78 (spojených znakem LF, bez dekorátorů): `bba6cb5f0b937a9dad862456464e087516a07eb875bfcd88bfc87caa1b8e15ec`.

<a id="symbol-a5cdc02134c8b90f"></a>

### `test_d3_studie_curl_z_konfigurace_2026_10_29`

`SYMBOL-a5cdc02134c8b90f` · zdrojové řádky 81–85 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_d3_studie_curl_z_konfigurace_2026_10_29(admin_client):
```

**Účel:** Hlídá, že návod `curl` na stránce Studie nemíří na doménu majitele a bez nastaveného jména ukáže zástupnou adresu.

**Vstupy a předpoklady:** Fixture `admin_client` z `conftest.py` (produkční konfigurace bez `public_server_host`).

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Načte `/study` (stav 200), v textu nesmí být otisk domény majitele a musí tam být adresa přihlášení na zástupném serveru `ADRESA-SERVERU-NENASTAVENA` (šablona `study.html` ji dosadí, když `server_host` chybí).

**Vedlejší účinky:** Jen požadavek na testovací klient s falešným API.

**Chyby a meze:** Kontrola domény je ve veřejném režimu bez soli vždy splněná.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `admin_client`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `b4d21da06`, `3c63b15df` (git blame). Všechny jsou předky revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 81–85 (spojených znakem LF, bez dekorátorů): `0aa349b74885792041c9ed7ec266c86730461b481afc7c38a672e88117fa5748`.

## `admin-dashboard/tests/test_f0_d_system_z_konfigurace_2026_11_03.py`

Testy F0 skupina D a R3-15 (3. 11. 2026): návody na stránce Systém (kde na serveru leží potvrzenky a komu patří soubor) mají brát cestu projektu a provozního uživatele z konfigurace (`DASHBOARD_SERVER_PROJECT_DIR`, `DASHBOARD_SERVER_OPS_USER`), ne mít hodnoty jedné instalace v šabloně. Od Dne D (5. 11. 2026) jsou výchozí hodnoty neutrální (`/opt/glucobite` a doslova `$USER`) a skutečné hodnoty instalace přicházejí ze souboru `dashboard.env`; jeden komentář v souboru to výslovně uvádí jako vědomou náhradu dřívějšího pokynu. Hledání údajů majitele stojí na otiscích z `_otisky_majitele.py`.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_SABLONA` (ř. 23): cesta k šabloně `app/templates/system.html`.

<a id="symbol-65b95e9dc64e3688"></a>

### `bez_env`

`SYMBOL-65b95e9dc64e3688` · zdrojové řádky 27–30 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.fixture` (ř. 26).

```python
def bez_env(monkeypatch):
```

**Účel:** Připraví prostředí bez obou proměnných cesty projektu a provozního uživatele.

**Vstupy a předpoklady:** Vestavěná fixture `monkeypatch`.

**Výstup:** Tentýž objekt `monkeypatch` pro další nastavování v testu.

**Postup a rozhodování:** Odstraní `DASHBOARD_SERVER_PROJECT_DIR` a `DASHBOARD_SERVER_OPS_USER`, pokud existují.

**Vedlejší účinky:** Dočasná změna prostředí; po testu se vrátí.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pytest jako fixture pro `test_d_vychozi_konfigurace_je_dnesni_text_2026_11_03`, `test_d_jina_konfigurace_bez_udaju_majitele_2026_11_03`, `test_d_vykresleni_vychozi_a_cizi_konfigurace_2026_11_03`.

**Životní cyklus:** Fixture s rozsahem funkce: nová pro každý test, který ji žádá. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3c63b15df` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 27–30 (spojených znakem LF, bez dekorátorů): `2bfc228bec0e1625cd0999c9c9beca07c481ec457ab608cafcf5d153c299cd00`.

<a id="symbol-c9a3512606384989"></a>

### `test_d_sablona_systemu_nema_cestu_ani_uzivatele_natvrdo_2026_11_03`

`SYMBOL-c9a3512606384989` · zdrojové řádky 33–39 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_d_sablona_systemu_nema_cestu_ani_uzivatele_natvrdo_2026_11_03():
```

**Účel:** Hlídá, že šablona stránky Systém nemá cestu projektu ani provozního uživatele instalace majitele a že místa návodů jdou přes konfiguraci.

**Vstupy a předpoklady:** Text šablony `system.html` a otisky cesty projektu a provozního uživatele.

**Výstup:** Při splnění návrat None, jinak `AssertionError` s popisem nálezu.

**Postup a rozhodování:** V textu šablony nesmí být oba otisky. Text `{{ server_ops.data_dir }}/` se musí objevit přesně čtyřikrát a `{{ server_ops.ops_user }}` přesně třikrát.

**Vedlejší účinky:** Čte šablonu.

**Chyby a meze:** Na HEAD šablona obě počty splňuje a řádků se `server_ops.` má pět (čtení blobu, `s1`). Komentář testu uvádí čísla řádků z doby vzniku; test je nekontroluje. Kontrola otisků je ve veřejném režimu bez soli vždy splněná.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3c63b15df` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 33–39 (spojených znakem LF, bez dekorátorů): `b30e5ad8c55f0320bba6eff297cfec17a7dd4f707bfad754ca2077097626ead9`.

<a id="symbol-18c70d53fa3d29bf"></a>

### `test_d_vychozi_konfigurace_je_dnesni_text_2026_11_03`

`SYMBOL-18c70d53fa3d29bf` · zdrojové řádky 42–57 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_d_vychozi_konfigurace_je_dnesni_text_2026_11_03(bez_env):
```

**Účel:** Hlídá výchozí cestu projektu a provozního uživatele v nastavení dohledu a tvar kontextu `server_ops`.

**Vstupy a předpoklady:** Fixture `bez_env`, třída `DashboardSettings` a konstanty `DEFAULT_SERVER_PROJECT_DIR` a `DEFAULT_SERVER_OPS_USER`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Bez proměnných musí mít nastavení výchozí cestu a uživatele. `server_ops_context()` musí vrátit přesně `project_dir`, `data_dir` (cesta + `/data`) a `ops_user`. Nakonec výchozí hodnoty nesmějí obsahovat otisky údajů majitele.

**Vedlejší účinky:** Žádné mimo vytvoření objektu nastavení.

**Chyby a meze:** Název testu („výchozí je dnešní text“) pochází z 3. 11.; komentář v těle vysvětluje, že od Dne D výchozí hodnoty údaje majitele vědomě nejsou. Kontrola otisků je ve veřejném režimu bez soli vždy splněná.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `bez_env`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `3c63b15df`, `9d901c024` (git blame). Všechny jsou předky revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 42–57 (spojených znakem LF, bez dekorátorů): `8bf73a5847380a9597522ceec7ebebdf5c4a1c3754448c45ef6b5afd6f48fd69`.

<a id="symbol-3d7a873757a2dbd8"></a>

### `test_d_jina_konfigurace_bez_udaju_majitele_2026_11_03`

`SYMBOL-3d7a873757a2dbd8` · zdrojové řádky 60–67 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_d_jina_konfigurace_bez_udaju_majitele_2026_11_03(bez_env):
```

**Účel:** Hlídá, že jiná instalace dostane v kontextu `server_ops` své hodnoty a že prázdná cesta vrací výchozí.

**Vstupy a předpoklady:** Fixture `bez_env` a třída `DashboardSettings`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Nastaví cestu se závěrečným lomítkem a jiného uživatele; kontext musí mít cestu bez závěrečného lomítka, `data_dir` s `/data` a zadaného uživatele. Potom nastaví cestu jen z mezer a `server_project_dir` musí být výchozí cesta.

**Vedlejší účinky:** Dočasné proměnné prostředí.

**Chyby a meze:** Uživatele z mezer nezkouší (pole uživatele se jen čte přes `_env_text`).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `bez_env`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3c63b15df` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 60–67 (spojených znakem LF, bez dekorátorů): `a0a61b5f43b8a11495cf95e3fd4f0d4082b135ec1523fd419f08bce4ad2b103b`.

<a id="symbol-5c7c67147ac39ec3"></a>

### `_render_poznamek`

`SYMBOL-5c7c67147ac39ec3` · zdrojové řádky 70–79 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _render_poznamek(ctx: dict) -> str:
```

**Účel:** Vykreslí jen řádky šablony Systém, které používají `server_ops`, bez celé stránky a backendu.

**Vstupy a předpoklady:** `ctx`: slovník kontextu `server_ops`.

**Výstup:** HTML vykreslených řádků jako text.

**Postup a rozhodování:** Přečte šablonu, vybere řádky obsahující `server_ops.` a ověří, že je jich pět. Z každého odstraní řídicí značky Jinja `{% … %}`, spojí je a vykreslí novým prostředím Jinja s automatickým escapováním; kromě `server_ops` předá prázdné slovníky `nas`, `srv`, `crt`, `clr` a `tg`.

**Vedlejší účinky:** Čte šablonu; import `jinja2` až při volání.

**Chyby a meze:** `AssertionError`, když se počet řádků změní. Řádky se vykreslují vytržené z podmínek šablony, takže výsledek neukazuje, kdy se která nápověda na stránce opravdu zobrazí.

**Volající a návaznosti:** Volá ji `test_d_vykresleni_vychozi_a_cizi_konfigurace_2026_11_03`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3c63b15df` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 70–79 (spojených znakem LF, bez dekorátorů): `6c194cd20f6f37c24f6ca3a379edaeeb4b5b1d1bffe15e120f5bb78977d83b23`.

<a id="symbol-db38fc04c4c6df0d"></a>

### `test_d_vykresleni_vychozi_a_cizi_konfigurace_2026_11_03`

`SYMBOL-db38fc04c4c6df0d` · zdrojové řádky 82–92 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_d_vykresleni_vychozi_a_cizi_konfigurace_2026_11_03(bez_env):
```

**Účel:** Hlídá, že vykreslené nápovědy dosadí cestu a uživatele z konfigurace, výchozí i jiné instalace.

**Vstupy a předpoklady:** Fixture `bez_env`, pomocná funkce `_render_poznamek` a `DashboardSettings`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** S výchozí konfigurací musí výstup obsahovat cestu ke stavu zálohy serveru pod výchozí cestou a příkaz `sudo chown` s výchozím uživatelem. S jinou cestou a uživatelem musí obsahovat cestu ke stavu testové brány pod touto cestou a `sudo chown` s tímto uživatelem a nesmí obsahovat otisky údajů majitele.

**Vedlejší účinky:** Dočasné proměnné prostředí; čte šablonu.

**Chyby a meze:** Zděděné meze `_render_poznamek`. Kontrola otisků je ve veřejném režimu bez soli vždy splněná.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `bez_env`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3c63b15df` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 82–92 (spojených znakem LF, bez dekorátorů): `578a5c69fa15a4631842defe1f5816370bc6bafd09c7e042872295ab51786726`.

<a id="symbol-08ce7ee687872eeb"></a>

### `test_d_stranka_system_preda_konfiguraci_sablone_2026_11_03`

`SYMBOL-08ce7ee687872eeb` · zdrojové řádky 95–97 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_d_stranka_system_preda_konfiguraci_sablone_2026_11_03():
```

**Účel:** Hlídá, že stránka Systém předává šabloně kontext `server_ops` z konfigurace.

**Vstupy a předpoklady:** Text `app/main.py`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Text musí obsahovat doslova řádek kontextu `"server_ops": config.server_ops_context(),`.

**Vedlejší účinky:** Čte soubor.

**Chyby a meze:** Textová kontrola: jiné formátování téhož kódu by test shodilo a řádek v nepoužívané větvi by ho splnil. Na HEAD řádek v `main.py` je (čtení blobu).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `3c63b15df` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 95–97 (spojených znakem LF, bez dekorátorů): `120738f85baac4ff543b13660b0a276194e199f54e94e29a25ef85ad388416b3`.

## `admin-dashboard/tests/test_den_d_vychozi_bez_udaju_majitele_2026_11_05.py`

Testy Dne D (5. 11. 2026): výchozí `DEFAULT_SERVER_PROJECT_DIR` a `DEFAULT_SERVER_OPS_USER` v `app/config.py` byly hodnoty serveru majitele, což zastavovalo export veřejného repa. Po opravě jsou výchozí hodnoty neutrální (`/opt/glucobite`, `$USER`) a konkrétní server je dá do `dashboard.env`; `deploy/redeploy.sh` oba klíče čte (`DASH_ENV_KEYS`) a předá kontejneru, a když chybějí, jen upozorní.

**Deklarace modulu:** žádné. Kontroly čtení klíčů ze souboru `dashboard.env` ve skriptu nasazení jsou i s konstantami, které používaly, od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód.

<a id="symbol-7d2104af71e8cb2d"></a>

### `test_vychozi_bez_udaju_majitele_2026_11_05`

`SYMBOL-7d2104af71e8cb2d` · zdrojové řádky 21–26 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_vychozi_bez_udaju_majitele_2026_11_05():
```

**Účel:** Hlídá neutrální výchozí cestu projektu a provozního uživatele a to, že zdroj konfigurace neobsahuje údaje majitele.

**Vstupy a předpoklady:** Modul `app.config` a pomocník `_otisky_majitele`.

**Výstup:** Při splnění návrat None, jinak `AssertionError` s popisem nálezu.

**Postup a rozhodování:** Výchozí cesta musí být `/opt/glucobite` a uživatel doslova `$USER`. Potom přečte soubor modulu `app.config` a v jeho textu nesmí být otisky cesty projektu ani provozního uživatele majitele.

**Vedlejší účinky:** Čte zdrojový soubor modulu.

**Chyby a meze:** Kontrola otisků je ve veřejném režimu bez soli vždy splněná.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `9d901c024` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 21–26 (spojených znakem LF, bez dekorátorů): `fc2d6a702dae05e74e17d04e73c2d3baf793dd00e89c1e5d2dd45a5ede13d831`.

<a id="symbol-cad43781f82bfe0e"></a>

### `test_redeploy_cte_klice_z_dashboard_env_2026_11_05`

**ID:** `SYMBOL-cad43781f82bfe0e` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_den_d_vychozi_bez_udaju_majitele_2026_11_05.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-94565fd46cd4f5e1"></a>

### `_bash`

**ID:** `SYMBOL-94565fd46cd4f5e1` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_den_d_vychozi_bez_udaju_majitele_2026_11_05.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-9981de979b40f985"></a>

### `test_cteni_dashboard_env_v_bash_2026_11_05`

**ID:** `SYMBOL-9981de979b40f985` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_den_d_vychozi_bez_udaju_majitele_2026_11_05.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

## `admin-dashboard/tests/test_run9c_doh02_banner_2026_11_10.py`

RUN9c (10. 11. 2026), nález DOH-02: veřejný snímek přehledu dohledu ukazoval červený pruh o soukromí s odůvodněním o jediném pacientovi majiteli a s odkazem do interního `docs/BACKLOG.md`. Pruh se ukazuje, když backend pošle `privacy.review == "required"`, tedy když je skutečných pacientů víc, než kolik kryje potvrzené rozhodnutí; na veřejné instalaci s víc lidmi tedy běžně. Řešení podle docstringu: pruh neschovat (pojistka soukromí se nesmí ztratit potichu), ale mluvit obecně, vykat a říct, kde se rozhodnutí potvrzuje (konfigurace serveru a dohledu). Fixtures `bez_env` a `selfhost_client` (čistá instalace bez produkční konfigurace) soubor importuje z `test_u14_dohled_konfigurace_2026_10_18.py`, `fake_api` a `admin_client` (produkční konfigurace) jsou z `conftest.py`.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `PRUH` (ř. 21): atributy červeného pruhu (`role="alert"` a popisek o nutném novém zvážení rozhodnutí o soukromí), podle kterých testy pruh v HTML poznají.

<a id="symbol-735de4735c19d1aa"></a>

### `_prehled`

`SYMBOL-735de4735c19d1aa` · zdrojové řádky 24–37 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _prehled(klient, fake_api, *, review, real_patients, potvrzeno=True):
```

**Účel:** Nastaví v odpovědi falešného API stav soukromí a počet pacientů a vrátí HTML přehledu.

**Vstupy a předpoklady:** `klient` (testovací klient), `fake_api`, pojmenované `review`, `real_patients` a `potvrzeno` (výchozí True).

**Výstup:** Text stránky `/`.

**Postup a rozhodování:** V datech odpovědi `/overview` doplní do `privacy` hodnoty `review` a `real_patients`. Bez potvrzení odebere tři klíče potvrzeného rozhodnutí a nastaví `review_limit` na 1. Pokud odkaz na zápis rozhodnutí zůstal, nahradí ho neutrálním textem (data fixtury obsahují text produkce). Do `accounts` zapíše celkový i aktivní počet pacientů a načte přehled.

**Vedlejší účinky:** Mění sdílený slovník odpovědí falešného API pro zbytek testu.

**Chyby a meze:** Předpokládá, že fixture `/overview` má blok `privacy`; jinak `KeyError`.

**Volající a návaznosti:** Volají ji `test_verejna_instalace_pruh_bez_majitele_a_bez_internich_docs`, `test_produkce_s_potvrzenim_pruh_ani_radek_neuvadi_majitele`, `test_prehled_bez_pruhu_taky_bez_majitele`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `51362b876` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 24–37 (spojených znakem LF, bez dekorátorů): `669219f6990eace11f2911e42b4c9632c73f383ed319557acdd297b934167b20`.

<a id="symbol-1e91a984b0c7861c"></a>

### `test_verejna_instalace_pruh_bez_majitele_a_bez_internich_docs`

`SYMBOL-1e91a984b0c7861c` · zdrojové řádky 40–50 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_verejna_instalace_pruh_bez_majitele_a_bez_internich_docs(selfhost_client, fake_api):
```

**Účel:** Hlídá, že na čisté instalaci bez potvrzení a se dvěma pacienty pruh svítí, ale mluví obecně a vyká.

**Vstupy a předpoklady:** Fixtures `selfhost_client` a `fake_api`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Přehled s `review="required"`, dvěma pacienty a bez potvrzení musí obsahovat pruh. Nesmí obsahovat slovo majitel (bez ohledu na velikost písmen), `docs/BACKLOG.md` ani tykavé „projdi“. Musí jmenovat proměnné `PRIVACY_REVIEW_CONFIRMED_FOR` a `DASHBOARD_PRIVACY_REVIEW_CONFIRMED` a obsahovat vykavé „Zvažte“.

**Vedlejší účinky:** Mění odpovědi falešného API.

**Chyby a meze:** Kontroluje text celé stránky, ne jen pruhu; slovo majitel kdekoli jinde na stránce by test také shodilo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `selfhost_client`, `fake_api`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `51362b876` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 40–50 (spojených znakem LF, bez dekorátorů): `ee0e453dbb954319bfb04e95e110d988b9b9639b22e0392c1492f6390ab4251c`.

<a id="symbol-0496112eee2fb19a"></a>

### `test_produkce_s_potvrzenim_pruh_ani_radek_neuvadi_majitele`

`SYMBOL-0496112eee2fb19a` · zdrojové řádky 53–60 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_produkce_s_potvrzenim_pruh_ani_radek_neuvadi_majitele(admin_client, fake_api):
```

**Účel:** Hlídá produkční konfiguraci: pruh nad potvrzeným počtem i tichý řádek potvrzení nemluví o majiteli.

**Vstupy a předpoklady:** Fixtures `admin_client` a `fake_api`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Se třemi pacienty a `review="required"` musí stránka obsahovat pruh a datum potvrzení `29. 9. 2026` z fixtury a nesmí obsahovat slovo majitel. Se dvěma pacienty a `not_required` musí obsahovat „Rozhodnutí o soukromí potvrzeno“ a opět ne slovo majitel.

**Vedlejší účinky:** Mění odpovědi falešného API.

**Chyby a meze:** Datum pochází z dat fixtury, ne z kódu dohledu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `admin_client`, `fake_api`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `51362b876` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 53–60 (spojených znakem LF, bez dekorátorů): `4882e9e880c310f6c74897b0306dcd1a27278bb0ad8d98fba2c169aebd345586`.

<a id="symbol-28a49372f7986e24"></a>

### `test_zadna_stranka_dohledu_nemluvi_o_majiteli`

`SYMBOL-28a49372f7986e24` · zdrojové řádky 63–71 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_zadna_stranka_dohledu_nemluvi_o_majiteli(admin_client):
```

**Účel:** Hlídá, že žádná z devíti stránek dohledu nemluví o majiteli.

**Vstupy a předpoklady:** Fixture `admin_client`.

**Výstup:** Při splnění návrat None, jinak `AssertionError` s cestou stránky.

**Postup a rozhodování:** Načte `/`, `/patients`, `/system`, `/models`, `/errors`, `/foods`, `/accounts-consents`, `/study` a `/provenance`, odstraní bloky `<script>` a doslovný odkaz na zápis rozhodnutí z dat fixtury. Ve zbytku nesmí být slovo majitel.

**Vedlejší účinky:** Jen požadavky na testovací klient.

**Chyby a meze:** Obsah skriptů ve stránkách se nekontroluje. Stránky se vykreslují nad výchozími daty fixtury, ne nad všemi stavy.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `admin_client`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `51362b876` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 63–71 (spojených znakem LF, bez dekorátorů): `94d46525794c27121aca7e22f21b251901d45b276ba82be15da8976976928733`.

<a id="symbol-b580602f4c066e36"></a>

### `test_prehled_bez_pruhu_taky_bez_majitele`

`SYMBOL-b580602f4c066e36` · zdrojové řádky 74–77 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_prehled_bez_pruhu_taky_bez_majitele(selfhost_client, fake_api):
```

**Účel:** Hlídá vysvětlivky karet přehledu bez pruhu na čisté instalaci.

**Vstupy a předpoklady:** Fixtures `selfhost_client` a `fake_api`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Přehled s `review="not_required"` a jedním pacientem nesmí obsahovat slovo majitel.

**Vedlejší účinky:** Mění odpovědi falešného API.

**Chyby a meze:** Jediný stav (jeden pacient, potvrzení z fixtury).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `selfhost_client`, `fake_api`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `51362b876` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 74–77 (spojených znakem LF, bez dekorátorů): `894346ba8311977611cf9cbbd501aa678e0a66aa3e43a374bd9c9beafa8561bd`.

## `admin-dashboard/tests/test_run9c_vykani_dohled_2026_11_10.py`

Strážce RUN9c (10. 11. 2026): dohled čtenáři vyká stejně jako web. Kontrolují se jen lidské texty: šablony `app/templates/*.html` bez komentářů Jinja a HTML, řetězcové literály v `app/**/*.py` včetně částí f-řetězců, ale bez docstringů, a `app/static/*.js` bez komentářů. Výjimky podle docstringu: citace v českých uvozovkách (doslovné texty aplikace nebo slova majitele), vlastní jméno „Tvůj server“, spojka „buď … nebo“, tvary `oprav`/`obnov` (nehlídají se) a vyjmenovaná příslovce a zájmena končící na -íš, -áš nebo -eš.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `APP` (ř. 37): složka `admin-dashboard/app`.
- `_SLOVA` (ř. 39–51): výčet tykavých tvarů (rozkazovací způsob, 2. osoba a zájmena ty, tvůj a podobně) spojený svislítkem do regulárního výrazu.
- `_TYKANI` (ř. 52): výraz pro celé slovo z `_SLOVA` bez ohledu na velikost písmen (okolo nesmí být písmeno, číslice ani pomlčka).
- `_DRUHA_OSOBA` (ř. 53): obecný výraz pro slovo končící na -eš, -íš nebo -áš.
- `_NE_DRUHA_OSOBA` (ř. 54): osm slov s tímto zakončením, která 2. osobou nejsou (například nejspíš, příliš, váš).
- `_CITACE` (ř. 55): citace v českých uvozovkách do 200 znaků na jednom řádku.
- `_VLASTNI_JMENA` (ř. 56): vlastní jméno „Tvůj server“.

**Anonymní funkce** (`lambda`, bez samostatné identity; popisuje je karta vlastníka podle N3E-03): ř. 96 v `_bez_komentaru_sablony`, ř. 102 v `_bez_komentaru_js`.

<a id="symbol-f500b37ad9cbccc0"></a>

### `_py_texty`

`SYMBOL-f500b37ad9cbccc0` · zdrojové řádky 59–92 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _py_texty(zdroj: str):
```

**Účel:** Vybere z modulu Python lidské texty: řetězcové literály a celé f-řetězce bez docstringů.

**Vstupy a předpoklady:** `zdroj`: text modulu.

**Výstup:** Generátor dvojic (číslo řádku, text).

**Postup a rozhodování:** Rozebere zdroj `ast.parse` (jen syntakticky). Zapamatuje si docstringy modulu, funkcí a tříd. Každý f-řetězec vydá vcelku, s `{}` místo vložených výrazů, a jeho části si poznamená. Potom vydá každý další řetězcový literál, který není docstring ani část f-řetězce.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Syntaktická chyba ve zdroji vyhodí `SyntaxError`. Klíče slovníků, názvy proměnných prostředí a podobné technické řetězce se kontrolují taky; falešné shody tlumí jen výjimky v `_nalezy_v_textu`.

**Volající a návaznosti:** Volá ji `_vsechny_nalezy`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0651afc50` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 59–92 (spojených znakem LF, bez dekorátorů): `a8f9272b6abbfa3d78467166b54bd3d87bd2aaa54335393367dc295a384c31e4`.

<a id="symbol-3c2d58a40a925c2b"></a>

### `_bez_komentaru_sablony`

`SYMBOL-3c2d58a40a925c2b` · zdrojové řádky 95–98 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _bez_komentaru_sablony(zdroj: str) -> str:
```

**Účel:** Odstraní ze šablony komentáře Jinja a HTML se zachováním čísel řádků.

**Vstupy a předpoklady:** `zdroj`: text šablony.

**Výstup:** Text bez komentářů; každý komentář nahradí stejný počet konců řádků.

**Postup a rozhodování:** Anonymní funkce `nahrad` (ř. 96, bez vlastní identity, popsaná zde) vrátí tolik konců řádků, kolik jich komentář měl. Nahradí jí nejdřív komentáře `{# … #}`, pak `<!-- … -->` (víceřádkově).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Komentář uvnitř řetězce nebo atributu se odstraní také; neuzavřený komentář zůstane.

**Volající a návaznosti:** Volá ji `_vsechny_nalezy`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0651afc50` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 95–98 (spojených znakem LF, bez dekorátorů): `32a5a64f394ebd49eb876ebbb8331157b616c29470584b24f83497fe8706d7d6`.

<a id="symbol-82a9aa7f176d3fde"></a>

### `_bez_komentaru_js`

`SYMBOL-82a9aa7f176d3fde` · zdrojové řádky 101–103 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _bez_komentaru_js(zdroj: str) -> str:
```

**Účel:** Odstraní z JavaScriptu blokové a řádkové komentáře.

**Vstupy a předpoklady:** `zdroj`: text skriptu.

**Výstup:** Text bez komentářů.

**Postup a rozhodování:** Blokové komentáře `/* … */` nahradí anonymní funkcí (ř. 102, bez vlastní identity, popsaná zde) se stejným počtem konců řádků. Řádkový komentář `//` až do konce řádku smaže, pokud před ním není dvojtečka, zpětné lomítko, apostrof ani uvozovka (aby zůstaly adresy `https://`).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Přibližné odstranění bez lexeru JavaScriptu: `//` uvnitř řetězce za jiným znakem se smaže jako komentář a text za ním se nezkontroluje.

**Volající a návaznosti:** Volá ji `_vsechny_nalezy`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0651afc50` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 101–103 (spojených znakem LF, bez dekorátorů): `73d94d68a6f23d09ceaf9ad449c861aff57df02a5073ba476e2b6cfcbdc70cdd`.

<a id="symbol-0f6934f5b0be00c0"></a>

### `_nalezy_v_textu`

`SYMBOL-0f6934f5b0be00c0` · zdrojové řádky 106–119 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _nalezy_v_textu(text: str, kde: str, radek: int) -> list[str]:
```

**Účel:** Najde v textu tykání a vrátí čitelné nálezy s místem a okolím.

**Vstupy a předpoklady:** `text`, `kde` (relativní cesta souboru) a `radek` (číslo prvního řádku).

**Výstup:** Seznam textů nálezů ve tvaru místo, slovo a okolí 40 znaků.

**Postup a rozhodování:** Pro každý řádek nahradí citace a vlastní jméno mezerou. Nálezy `_TYKANI` přidá, kromě „buď“, za kterým do 400 znaků následuje „nebo“. Nálezy `_DRUHA_OSOBA` přidá, kromě slov z `_NE_DRUHA_OSOBA`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Citace přes konec řádku se neodstraní. Výčet tykavých tvarů je konečný; jiný tvar projde, pokud nekončí na -eš, -íš nebo -áš.

**Volající a návaznosti:** Volají ji `_vsechny_nalezy`, `test_strazce_opravdu_chyta_tykani_a_pousti_vyjimky`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0651afc50` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 106–119 (spojených znakem LF, bez dekorátorů): `484c7d3ec1e21a8ecfad77f4a949b9e2f5206da71f5e9b8b94a8f2afd06822b8`.

<a id="symbol-5523ad37610d116d"></a>

### `_vsechny_nalezy`

`SYMBOL-5523ad37610d116d` · zdrojové řádky 122–133 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _vsechny_nalezy() -> list[str]:
```

**Účel:** Projde zdroj dohledu a sesbírá nálezy tykání ze všech lidských textů.

**Vstupy a předpoklady:** Soubory pod `APP`.

**Výstup:** Seznam nálezů.

**Postup a rozhodování:** Projde soubory seřazeně: u `.py` zkontroluje texty z `_py_texty` s jejich řádky, u `.html` text bez komentářů šablony a u `.js` text bez komentářů skriptu.

**Vedlejší účinky:** Čte soubory zdroje.

**Chyby a meze:** Styly `.css` ani jiné přípony se nekontrolují.

**Volající a návaznosti:** Volá ji `test_dohled_ctenari_vyka_zadne_tykani_v_lidskych_textech`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0651afc50` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 122–133 (spojených znakem LF, bez dekorátorů): `8daedc2822a4b678171f166e67fc58bfff9da7c6e82896adea73af92730243b0`.

<a id="symbol-82d679e029a74463"></a>

### `test_dohled_ctenari_vyka_zadne_tykani_v_lidskych_textech`

`SYMBOL-82d679e029a74463` · zdrojové řádky 136–138 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_ctenari_vyka_zadne_tykani_v_lidskych_textech():
```

**Účel:** Hlídá, že lidské texty dohledu nikde netykají.

**Vstupy a předpoklady:** Zdroj dohledu přes `_vsechny_nalezy`.

**Výstup:** Při splnění návrat None, jinak `AssertionError` se seznamem nálezů.

**Postup a rozhodování:** Seznam nálezů musí být prázdný.

**Vedlejší účinky:** Čte soubory zdroje.

**Chyby a meze:** Zděděné meze pomocných funkcí (výčet tvarů, přibližné komentáře JavaScriptu, výjimky citací).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0651afc50` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 136–138 (spojených znakem LF, bez dekorátorů): `06ca383ed4600c96d9adadcb3c229026f0b56e84913a68509ad4b3429762ba0e`.

<a id="symbol-a8dcb580e2886ec3"></a>

### `test_rada_karty_zaloh_je_vykana`

`SYMBOL-a8dcb580e2886ec3` · zdrojové řádky 141–145 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_rada_karty_zaloh_je_vykana():
```

**Účel:** Hlídá konkrétní příklad z požadavku: rada na kartě záloh vyká.

**Vstupy a předpoklady:** Text šablony `system.html`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Šablona nesmí obsahovat „spusť znovu“ a musí obsahovat „Spusťte znovu“ nebo „spusťte znovu“.

**Vedlejší účinky:** Čte šablonu.

**Chyby a meze:** Na HEAD šablona podmínku splňuje (čtení blobu).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0651afc50` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 141–145 (spojených znakem LF, bez dekorátorů): `8eaf7f959f26c18155eb48c7fdb01a877c3dcbe92746d538dfb2f5e8c246db34`.

<a id="symbol-082471da170caa5e"></a>

### `test_strazce_opravdu_chyta_tykani_a_pousti_vyjimky`

`SYMBOL-082471da170caa5e` · zdrojové řádky 148–156 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_strazce_opravdu_chyta_tykani_a_pousti_vyjimky():
```

**Účel:** Hlídá samotného strážce: tykání najde a výjimky propustí.

**Vstupy a předpoklady:** Funkce `_nalezy_v_textu`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Tři věty s tykáním (rozkaz, 2. osoba slovesa, zájmeno) musí dát nález. Čtyři věty bez nálezu: vykavá verze, spojka „buď … nebo“, citace textu aplikace v uvozovkách a vlastní jméno s příslovci nejspíš a příliš.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Ověřuje jen vybrané vzorky, ne úplnost výčtu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0651afc50` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 148–156 (spojených znakem LF, bez dekorátorů): `80763c267d6ab7e30beca1b9704ffc7deb864593405583074d5f6fcccbe18f48`.

## `admin-dashboard/tests/test_run9d_nas_karta_verejna_2026_11_10.py`

RUN9d (10. 11. 2026), nález DOH-06: karta „Kopie záloh na NAS“ na stránce Systém ukazovala na čisté instalaci neznámý stav něčeho, co tam vůbec není (NAS a noční cron), interní cestu serveru a odkazy do interní příručky. Řešení: karta NAS jen s `DASHBOARD_NAS_COPY_CARD=true` (produkce majitele, zapíná ji `deploy/redeploy.sh`), jinak obecná karta „Denní záloha“ jen s hlavní zálohou. Docstring vysvětluje, proč přepínač a ne automatika podle existence potvrzenky: zmizelá potvrzenka by u majitele kartu potichu schovala. Logika záloh, čtení potvrzenek ani poplachy se nemění, jen zobrazení. Fixtures `bez_env` a `selfhost_client` soubor importuje z `test_u14_dohled_konfigurace_2026_10_18.py`, `admin_client` (produkce s `nas_copy_card=True`) je z `conftest.py`.

**Deklarace modulu:** žádné. Kontrola, že produkční skript nasazení kartu NAS zapíná, je i s cestou ke skriptu od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód.

<a id="symbol-a3f9b27936edaea0"></a>

### `_karta`

`SYMBOL-a3f9b27936edaea0` · zdrojové řádky 26–27 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _karta(html: str, label: str) -> str:
```

**Účel:** Vyřízne z HTML stránky jednu kartu podle jejího popisku.

**Vstupy a předpoklady:** `html` a `label` (hodnota `aria-label` sekce).

**Výstup:** Text od atributu `aria-label` karty po první `</section>` za ním.

**Postup a rozhodování:** Rozdělí HTML za prvním výskytem atributu s popiskem a pak před prvním koncem sekce.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybí-li popisek, skončí `IndexError`. Vnořená sekce uvnitř karty by výřez zkrátila.

**Volající a návaznosti:** Volají ji `test_verejna_instalace_bez_nas_a_bez_internich_cest`, `test_produkce_majitele_karta_nas_zustava`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `6cd2820cf` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 26–27 (spojených znakem LF, bez dekorátorů): `681b53fb90155385cab196d0e358a878dabea82dcb82ec9f4a6716d243856268`.

<a id="symbol-1d5c96a680884de6"></a>

### `test_vychozi_konfigurace_karta_nas_vypnuta`

`SYMBOL-1d5c96a680884de6` · zdrojové řádky 30–32 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_vychozi_konfigurace_karta_nas_vypnuta(bez_env):
```

**Účel:** Hlídá, že bez proměnné je karta NAS vypnutá.

**Vstupy a předpoklady:** Fixture `bez_env` a třída `DashboardSettings`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Odstraní `DASHBOARD_NAS_COPY_CARD` a pole `nas_copy_card` nové instance musí být přesně False.

**Vedlejší účinky:** Dočasná změna prostředí.

**Chyby a meze:** Žádné další.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `bez_env`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `6cd2820cf` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 30–32 (spojených znakem LF, bez dekorátorů): `bf2717e516be805fdf200d4d5976bbd37ac21bfbea3b0cf26912755c8e4fa185`.

<a id="symbol-05dbfcc44e1a0543"></a>

### `test_env_kartu_zapne`

`SYMBOL-05dbfcc44e1a0543` · zdrojové řádky 35–37 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_env_kartu_zapne(bez_env):
```

**Účel:** Hlídá, že proměnná `DASHBOARD_NAS_COPY_CARD=true` kartu zapne.

**Vstupy a předpoklady:** Fixture `bez_env` a `DashboardSettings`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Nastaví proměnnou na `true` a `nas_copy_card` musí být přesně True.

**Vedlejší účinky:** Dočasná proměnná prostředí.

**Chyby a meze:** Zkouší jen hodnotu `true`; jiné pravdivé zápisy přijímá `_env_bool` v `app/config.py` a test je nezkouší.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `bez_env`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `6cd2820cf` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 35–37 (spojených znakem LF, bez dekorátorů): `bbd58ed2b3749ab53c96b456d5849684b8edf06630711ca6ec28017e5b4b0066`.

<a id="symbol-e3f2d10573d913c7"></a>

### `test_verejna_instalace_bez_nas_a_bez_internich_cest`

`SYMBOL-e3f2d10573d913c7` · zdrojové řádky 40–50 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_verejna_instalace_bez_nas_a_bez_internich_cest(selfhost_client):
```

**Účel:** Hlídá, že čistá instalace ukáže obecnou kartu „Denní záloha“ bez NAS a bez interních cest.

**Vstupy a předpoklady:** Fixture `selfhost_client`.

**Výstup:** Při splnění návrat None, jinak `AssertionError` s nalezeným výrazem.

**Postup a rozhodování:** Stránka `/system` nesmí obsahovat „Kopie záloh na NAS“ a musí mít sekci „Denní záloha“. Ve výřezu karty musí být řádek „🗄️ Hlavní záloha“ a vykavé „zařiďte“ a nesmí být interní cesta dat, odkaz na příručku, „na NAS“, čas cronu, jméno souboru stavu kopie ani přípojný bod NAS.

**Vedlejší účinky:** Jen požadavek na testovací klient.

**Chyby a meze:** Hledá jen šest vyjmenovaných výrazů ve výřezu karty.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `selfhost_client`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `6cd2820cf` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 40–50 (spojených znakem LF, bez dekorátorů): `acbd2eb01dfa26d26a3208ef1cc7dec92b45ca8bd87997eac5eb18ac68c1892d`.

<a id="symbol-1aa009b6e63fae8d"></a>

### `test_produkce_majitele_karta_nas_zustava`

`SYMBOL-1aa009b6e63fae8d` · zdrojové řádky 53–58 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_produkce_majitele_karta_nas_zustava(admin_client):
```

**Účel:** Hlídá, že produkční konfigurace kartu NAS dál ukazuje.

**Vstupy a předpoklady:** Fixture `admin_client` (`nas_copy_card=True`).

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Stránka `/system` musí obsahovat „💾 Kopie záloh na NAS“ a nesmí mít sekci „Denní záloha“; ve výřezu karty NAS musí být řádek „🗄️ Hlavní záloha (zdroj té kopie)“.

**Vedlejší účinky:** Jen požadavek na testovací klient.

**Chyby a meze:** Kontroluje jen přítomnost karty a jednoho řádku, ne hodnoty.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `admin_client`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `6cd2820cf` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 53–58 (spojených znakem LF, bez dekorátorů): `4dcbc67585d688a1be49b1602b0ffb92d08a3e3d983322ebe149821ab78cc41e`.

<a id="symbol-784695d9e5aa80d2"></a>

### `test_redeploy_produkce_kartu_zapina`

**ID:** `SYMBOL-784695d9e5aa80d2` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_run9d_nas_karta_verejna_2026_11_10.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.
