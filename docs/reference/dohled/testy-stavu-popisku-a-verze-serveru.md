# Testy stavů, popisků a kontroly verze serveru (`admin-dashboard/tests`)

Tato stránka popisuje 27 definic z pěti testových modulů dohledu: Syai jako třetí zdroj CGM ve skupině, české popisky serverových událostí na stránce Chyby, kritický stav `misconfigured` stínového Modelu A, lidské věty stránky Modely na serveru bez modelu a řádek kontroly nové verze serveru na stránce Systém (P3).

[Reference](../README.md) · [Reference stránky Systém](system-stranka.md) · [Reference verzí](verze.md) · [Testy matice verzí F9 až RUN9](testy-matice-verzi-f9-az-run9.md) · [Testy bez údajů majitele a vykání](testy-bez-udaju-majitele-a-vykani.md) · **Testy stavů, popisků a kontroly verze serveru**

## Původ a způsob čtení

Celý zdroj souborů byl přečten ve stavu HEAD `bee0ab97b`.

| Soubor | Řádků | Definic | SHA-256 (po převodu konců řádků na LF) | Přibyl commitem |
|---|---|---|---|---|
| `admin-dashboard/tests/test_syai_cgm_skupina_2026_10_27.py` | 84 | 7 | `7a6b00008188cf9ba1a6e8ec0cf89f561b621689e082f78e3d895e367837fdec` | `f0a5d2ea7` |
| `admin-dashboard/tests/test_popisky_udalosti_329b_2026_10_28.py` | 73 | 4 | `68821924ace127f5f81b604a9fc28120ac3003953b296ddfc6170e022be6ca73` | `aea667f37` |
| `admin-dashboard/tests/test_r3_5_shadow_misconfigured_2026_11_03.py` | 34 | 5 | `8c8080ac62281733321b7e05e7e920ad3afebbb83497d23dd17a0193a8ce4606` | `c297cf509` |
| `admin-dashboard/tests/test_p9_modely_bez_modelu_lidska_veta_2026_11_09.py` | 63 | 5 | `c1b17aa615dcca8caccfda16cab6ac1b6ad3e571cfeb1c089e20a01da9903284` | `ebfcfbb54` |
| `admin-dashboard/tests/test_p3_nova_verze_serveru_2026_11_10.py` | 63 | 6 | `3302213cafcea79c71b37dbfa9c3116119ddd3fe28f5137d50e680cc3950bd2f` | `0a8d7f728` |

Řádky všech definic pocházejí z commitů `0a8d7f728`, `97de5a3dd`, `aea667f37`, `c297cf509`, `ebfcfbb54`, `f0a5d2ea7` (git blame). Všechny jsou předky revize `d240ba394`, ze které projekt podle evidence nasadil dohled 1.17.17 a backend 1.55.1. Testy ale nejsou součástí obrazu dohledu (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`), takže nasazení o nich nic nedokládá.

Hranice definic určila syntaktická analýza textu blobu (`ast.parse`); nic se neimportovalo ani nevykonalo. Definicí se rozumí funkce, třída, metoda i vnořená funkce nebo třída. Konstanty modulu jsou popsané seskupeně u souboru (D8) a anonymní funkce v kartě definice, ve které leží (N3E-03). **Žádný zde popsaný test ani pomocník nebyl vykonán (NOT_EXECUTED).** Hodnoty otisků, adresy, porty, zkušební domény, e-maily ani jména z testů se na stránce neuvádějí.

## Přehled definic

**`admin-dashboard/tests/test_syai_cgm_skupina_2026_10_27.py`**

- [`test_syai_je_ve_skupine_cgm_2026_10_27`](#symbol-5980f5bf7f7007f3) — Hlídá, že `syai` patří do skupiny CGM a Garmin, Oura ani Health Connect ne.
- [`test_jen_syai_tece_neni_falesny_poplach_dohledu_2026_10_27`](#symbol-ab5d98d31676611a) — Hlídá, že když teče jen Syai a Dexcom i Libre mlčí, skupina CGM platí za tekoucí.
- [`test_syai_nikdo_nema_nedrzi_skupinu_v_poruse_2026_10_27`](#symbol-d9aa4c8b01f1f74f) — Hlídá, že nepoužívaný Syai (`not_instrumented` nebo `not_configured`) nedrží skupinu v poruše.
- [`test_syai_mlci_dexcom_tece_jen_ticha_poznamka_2026_10_27`](#symbol-d936b29b383fb1b8) — Hlídá, že mlčící Syai při tekoucím Dexcomu je jen tichá poznámka o ztracené záloze.
- [`test_mlci_vsechno_poplach_dal_jde_ven_2026_10_27`](#symbol-6ef15163dbed55d2) — Hlídá, že když mlčí všechny tři zdroje CGM, skupina neteče a všechny tři jsou v `alerting`.
- [`test_zapadka_bez_dat_syai_nezvoni_2026_10_27`](#symbol-0e0830fedb415080) — Hlídá, že se v `alerting` objeví jen zdroje, od kterých se data čekají (parametr `watched`).
- [`test_popisky_syai_2026_10_27`](#symbol-4b86d7ee5180f7f8) — Hlídá popisky Syai na obrazovce dohledu a v textech zdroje.

**`admin-dashboard/tests/test_popisky_udalosti_329b_2026_10_28.py`**

- [`test_tri_udalosti_maji_cesky_popisek_a_co_delat_2026_10_28`](#symbol-c66090371f28d17c) — Hlídá, že každá ze tří událostí má neprázdný název a vysvětlení s radou „Co dělat“.
- [`test_neznamy_slug_zustane_syrovy_nikdy_nevyhazuje_2026_10_28`](#symbol-5cdefd3fa9458833) — Hlídá, že neznámý nebo neplatný identifikátor dá None místo výjimky a že slovník popisků zná všechny tři události.
- [`_render_errors`](#symbol-32d474d699a49f29) — Vykreslí šablonu stránky Chyby s řezem podle typu chyby bez celé aplikace.
- [`test_stranka_errors_ukaze_popisek_i_slug_2026_10_28`](#symbol-e18e0d972a334e86) — Hlídá, že stránka Chyby ukáže u známé události český název i původní identifikátor a neznámý typ nechá syrově.

**`admin-dashboard/tests/test_r3_5_shadow_misconfigured_2026_11_03.py`**

- [`envelope`](#symbol-5a397a72ae16c764) — Sestaví zjednodušenou obálku odpovědi zdroje pro hlídač.
- [`_zdroje`](#symbol-67654633e8ed26fd) — Sestaví čtyři zdroje hlídače se zadaným stavem běhu Modelu A.
- [`test_r3_5_misconfigured_je_kriticky_2026_11_03`](#symbol-e2dacd45c9805b7b) — Hlídá, že stav `misconfigured` patří mezi kritické a ne mezi varovné.
- [`test_r3_5_misconfigured_spusti_poplach_modelu_2026_11_03`](#symbol-94edce9f245d47d0) — Hlídá, že pro `misconfigured` vrátí hlídač u klíče `model_a_runtime` pravdu.
- [`test_r3_5_dormant_a_active_bez_poplachu_2026_11_03`](#symbol-717107175ef059f9) — Hlídá, že stavy `dormant` a `active` u klíče `model_a_runtime` vrátí nepravdu.

**`admin-dashboard/tests/test_p9_modely_bez_modelu_lidska_veta_2026_11_09.py`**

- [`_bez_modelu`](#symbol-ab8c61f0f6635b3f) — Nastaví v odpovědi falešného API stav Modelu A bez modelu a bez uživatele stínového běhu.
- [`test_server_bez_modelu_ukaze_lidskou_vetu_2026_11_09`](#symbol-8d097f20cd06f440) — Hlídá, že stránka Modely bez modelu ukáže lidskou větu.
- [`test_zapnuty_bez_uctu_neuklidnuje_a_stav_zustava_2026_11_10`](#symbol-c21c21f3e8ce695d) — Hlídá, že u zapnutého modelu bez uživatele (`misconfigured`) stránka neuklidňuje a stav zůstává vidět.
- [`test_dormant_vetu_neni_to_porucha_ukaze_2026_11_10`](#symbol-77a5e804545fefe5) — Hlídá, že u `dormant` stránka řekne „Není to porucha“ a neukáže větu pro `misconfigured`.
- [`test_bezici_model_vetu_neukaze_2026_11_09`](#symbol-2077657b3e996e64) — Hlídá, že u běžícího modelu z výchozí fixtury se věta o chybějícím modelu neukáže.

**`admin-dashboard/tests/test_p3_nova_verze_serveru_2026_11_10.py`**

- [`_system`](#symbol-a8faf1077e976f9e) — Nastaví odpověď `/system` falešného API s verzí backendu a volitelným blokem kontroly verze.
- [`_uc`](#symbol-1b9f5066b58d7c5c) — Sestaví blok kontroly verze s výchozími hodnotami „vyšla novější verze“ a s možností je přepsat.
- [`test_vysla_nova_verze`](#symbol-dad930bc4231de09) — Hlídá, že při novější verzi stránka ukáže větu „vyšla verze“, číslo vydání a odkaz z backendu.
- [`test_aktualni`](#symbol-a1d7eb62273f0af6) — Hlídá, že při nejnovější verzi stránka řekne, že běží nejnovější vydání.
- [`test_nelze_overit_neni_porucha`](#symbol-1a6dc60f74028782) — Hlídá, že nedostupná kontrola verze dá lidskou větu a nebarví stav platformy.
- [`test_vypnuto_a_starsi_backend`](#symbol-fd23eb0060a27b7b) — Hlídá lidské věty pro vypnutou kontrolu a pro starší backend, který blok neposílá.

## `admin-dashboard/tests/test_syai_cgm_skupina_2026_10_27.py`

SYAI-1 (vlna „Syai + R1 + Tvůj server“, 27. 10. 2026): Syai je třetí zdroj CGM ve skupině, podle které dohled posuzuje, jestli glykémie teče (`policy.CGM_INGEST_SOURCES`). Docstring uvádí rozhodnutí majitele z 25. 10. 2026, že Syai je plnohodnotná možnost připojení senzoru vedle Libre a Dexcomu. Testy volají čistou funkci `classify_ingest` z `app.policy` se dvojicemi (zdroj, stav) a kontrolují pole jejího výsledku; poslední test kontroluje popisky. Pravidlo poplachů samo karta nehodnotí (DK11); popisuje jen očekávání testu.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_SABLONY` (ř. 31): složka `app/templates`.

<a id="symbol-5980f5bf7f7007f3"></a>

### `test_syai_je_ve_skupine_cgm_2026_10_27`

`SYMBOL-5980f5bf7f7007f3` · zdrojové řádky 34–37 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_syai_je_ve_skupine_cgm_2026_10_27():
```

**Účel:** Hlídá, že `syai` patří do skupiny CGM a Garmin, Oura ani Health Connect ne.

**Vstupy a předpoklady:** Konstanta `CGM_INGEST_SOURCES` z `app.policy`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** `syai` musí být v množině a průnik s `garmin`, `oura` a `health_connect` musí být prázdný.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Úplný obsah množiny test nevyžaduje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `f0a5d2ea7` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 34–37 (spojených znakem LF, bez dekorátorů): `f778456724f337dab9441da013b3fb9ec6fcd90550bbe1e9370d437d4b839e8b`.

<a id="symbol-ab5d98d31676611a"></a>

### `test_jen_syai_tece_neni_falesny_poplach_dohledu_2026_10_27`

`SYMBOL-ab5d98d31676611a` · zdrojové řádky 40–48 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_jen_syai_tece_neni_falesny_poplach_dohledu_2026_10_27():
```

**Účel:** Hlídá, že když teče jen Syai a Dexcom i Libre mlčí, skupina CGM platí za tekoucí.

**Vstupy a předpoklady:** Funkce `classify_ingest`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Pro Dexcom a Libre ve stavu `stale` a Syai `ok` musí výsledek mít `glucose_flowing` True, `cgm_flowing` jen `syai`, prázdné `alerting` a `cgm_backup_lost` právě Dexcom a Libre.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Jeden vstup. Pravidlo poplachů samo karta nehodnotí (DK11); popisuje jen očekávání testu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `f0a5d2ea7` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 40–48 (spojených znakem LF, bez dekorátorů): `6817a7eda38afda8e96a26b601699da8a49d80ccf1e9330d6622df6e3c363f70`.

<a id="symbol-d9aa4c8b01f1f74f"></a>

### `test_syai_nikdo_nema_nedrzi_skupinu_v_poruse_2026_10_27`

`SYMBOL-d9aa4c8b01f1f74f` · zdrojové řádky 51–56 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_syai_nikdo_nema_nedrzi_skupinu_v_poruse_2026_10_27():
```

**Účel:** Hlídá, že nepoužívaný Syai (`not_instrumented` nebo `not_configured`) nedrží skupinu v poruše.

**Vstupy a předpoklady:** Funkce `classify_ingest`.

**Výstup:** Při splnění návrat None, jinak `AssertionError` se stavem.

**Postup a rozhodování:** Pro oba stavy Syai vedle Dexcomu `ok` musí být `glucose_flowing` True, `alerting` prázdné a `syai` nesmí být v `cgm_backup_lost`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Dva stavy v jednom případu, bez parametrizace. Pravidlo poplachů samo karta nehodnotí (DK11); popisuje jen očekávání testu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `f0a5d2ea7` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 51–56 (spojených znakem LF, bez dekorátorů): `e0ec26b70747f1648dd19e710630c529142e1652e24629d5499ac8afcee153e4`.

<a id="symbol-d936b29b383fb1b8"></a>

### `test_syai_mlci_dexcom_tece_jen_ticha_poznamka_2026_10_27`

`SYMBOL-d936b29b383fb1b8` · zdrojové řádky 59–62 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_syai_mlci_dexcom_tece_jen_ticha_poznamka_2026_10_27():
```

**Účel:** Hlídá, že mlčící Syai při tekoucím Dexcomu je jen tichá poznámka o ztracené záloze.

**Vstupy a předpoklady:** Funkce `classify_ingest`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Pro Dexcom `ok` a Syai `stale` musí být `alerting` prázdné a `cgm_backup_lost` právě `syai`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Jeden vstup. Pravidlo poplachů samo karta nehodnotí (DK11); popisuje jen očekávání testu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `f0a5d2ea7` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 59–62 (spojených znakem LF, bez dekorátorů): `b3f1c0584f366c2afc446b54b90cfd5174f64e9b6421966278c4e5e640da898f`.

<a id="symbol-6ef15163dbed55d2"></a>

### `test_mlci_vsechno_poplach_dal_jde_ven_2026_10_27`

`SYMBOL-6ef15163dbed55d2` · zdrojové řádky 65–68 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_mlci_vsechno_poplach_dal_jde_ven_2026_10_27():
```

**Účel:** Hlídá, že když mlčí všechny tři zdroje CGM, skupina neteče a všechny tři jsou v `alerting`.

**Vstupy a předpoklady:** Funkce `classify_ingest`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Pro Dexcom, Libre i Syai `stale` musí být `glucose_flowing` False a množina `alerting` právě tyto tři zdroje.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Jeden vstup. Pravidlo poplachů samo karta nehodnotí (DK11); popisuje jen očekávání testu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `f0a5d2ea7` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 65–68 (spojených znakem LF, bez dekorátorů): `e7a02e462e2e2647b62d3c90d5b5d2f166fdf3bcd15aa8f524404936a8233a02`.

<a id="symbol-0e0830fedb415080"></a>

### `test_zapadka_bez_dat_syai_nezvoni_2026_10_27`

`SYMBOL-0e0830fedb415080` · zdrojové řádky 71–76 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_zapadka_bez_dat_syai_nezvoni_2026_10_27():
```

**Účel:** Hlídá, že se v `alerting` objeví jen zdroje, od kterých se data čekají (parametr `watched`).

**Vstupy a předpoklady:** Funkce `classify_ingest` s `watched={"dexcom"}`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Pro Dexcom a Syai `stale` a sledovaný jen Dexcom musí být `alerting` právě `("dexcom",)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Jeden vstup. Pravidlo poplachů samo karta nehodnotí (DK11); popisuje jen očekávání testu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `f0a5d2ea7` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 71–76 (spojených znakem LF, bez dekorátorů): `0f8fa5b4f65c8b6bc998f464e739162854118751afbb9fe31971fdc8a44270f5`.

<a id="symbol-4b86d7ee5180f7f8"></a>

### `test_popisky_syai_2026_10_27`

`SYMBOL-4b86d7ee5180f7f8` · zdrojové řádky 79–84 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_popisky_syai_2026_10_27():
```

**Účel:** Hlídá popisky Syai na obrazovce dohledu a v textech zdroje.

**Vstupy a předpoklady:** `INGEST_SOURCE_LABELS`, `ingest_source_text` a `PATIENT_SOURCE_LABELS` z `app.policy` a text šablony `system.html`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Popisek zdroje i text zdroje musí být `Syai`, popisek pro pacienty `🩸 Syai` a šablona Systém musí v mapě názvů obsahovat dvojici `syai` a `Syai`.

**Vedlejší účinky:** Čte šablonu.

**Chyby a meze:** Šablonu kontroluje jen textově; na HEAD dvojice v mapě je (čtení blobu).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `f0a5d2ea7` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 79–84 (spojených znakem LF, bez dekorátorů): `7d4bee986e1bc78374442e95deb26dc0e38f14502d4c113238d04394a4fec1a6`.

## `admin-dashboard/tests/test_popisky_udalosti_329b_2026_10_28.py`

Úkol 329b (zbytky B8, 28. 10. 2026): backend zapisuje události `diagnostics.purge_failed`, `account.files_path_unverifiable` a `account.trash_unverifiable`, telemetrie je zachytí a stránka Chyby je ukazuje v řezu podle typu chyby. Do 28. 10. tam byl jen syrový identifikátor a správce nevěděl, co znamená a co dělat. Testy hlídají české popisky s radou „Co dělat“ v `app.policy` a jejich zobrazení vedle identifikátoru.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `UDALOSTI` (ř. 20–24): trojice identifikátorů událostí s popiskem.

<a id="symbol-c66090371f28d17c"></a>

### `test_tri_udalosti_maji_cesky_popisek_a_co_delat_2026_10_28`

`SYMBOL-c66090371f28d17c` · zdrojové řádky 28–33 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 27).

```python
def test_tri_udalosti_maji_cesky_popisek_a_co_delat_2026_10_28(slug):
```

**Účel:** Hlídá, že každá ze tří událostí má neprázdný název a vysvětlení s radou „Co dělat“.

**Vstupy a předpoklady:** Parametr `slug` z `UDALOSTI` a funkce `server_event_label` z `app.policy`.

**Výstup:** Při splnění návrat None, jinak `AssertionError` s identifikátorem.

**Postup a rozhodování:** Popisek nesmí být None; rozloží se na název a vysvětlení, oba po oříznutí neprázdné, a vysvětlení musí obsahovat „Co dělat“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Obsah rady nehodnotí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); parametr `slug` z dekorátoru `parametrize`.

**Životní cyklus:** 3 případy parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `aea667f37` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 28–33 (spojených znakem LF, bez dekorátorů): `0c602726e9876b78b9ed1f799a367def2c23f498e2b09c060cc3e250572e64d3`.

<a id="symbol-5cdefd3fa9458833"></a>

### `test_neznamy_slug_zustane_syrovy_nikdy_nevyhazuje_2026_10_28`

`SYMBOL-5cdefd3fa9458833` · zdrojové řádky 36–40 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_neznamy_slug_zustane_syrovy_nikdy_nevyhazuje_2026_10_28():
```

**Účel:** Hlídá, že neznámý nebo neplatný identifikátor dá None místo výjimky a že slovník popisků zná všechny tři události.

**Vstupy a předpoklady:** `server_event_label` a `SERVER_EVENT_LABELS` z `app.policy`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Pro neznámý text, None a číslo 42 musí funkce vrátit None. Množina `UDALOSTI` musí být podmnožinou klíčů slovníku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Zkouší tři vzorky neplatných vstupů.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `aea667f37` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 36–40 (spojených znakem LF, bez dekorátorů): `1a352ab6ed104c494f69e9f92a3ef4b07ee15d01058056b70b3bcfcca41c4101`.

<a id="symbol-32d474d699a49f29"></a>

### `_render_errors`

`SYMBOL-32d474d699a49f29` · zdrojové řádky 43–60 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _render_errors(kind_rows):
```

**Účel:** Vykreslí šablonu stránky Chyby s řezem podle typu chyby bez celé aplikace.

**Vstupy a předpoklady:** `kind_rows`: řádky řezu `kind`.

**Výstup:** HTML šablony `errors.html` jako text.

**Postup a rozhodování:** Vezme šablonu z prostředí `main.TEMPLATES`. Sestaví data s oknem `7d`, třemi řádky a událostmi, kanálem `server` s řezy a živou rourou a prázdným kanálem `mobile`. Šablonu vykreslí s náhradním objektem požadavku (cesta `/errors`), zkušebním tokenem CSRF, prázdným provozem a zdrojem `errors` ve stavu `ok`.

**Vedlejší účinky:** Import modulu `app.main` při sběru testu; jinak žádné.

**Chyby a meze:** Kontext je minimální; šablona, která by potřebovala další klíč kontextu, vykreslí jen prázdnou hodnotu nebo spadne podle nastavení Jinja v `main.TEMPLATES`.

**Volající a návaznosti:** Volá ji `test_stranka_errors_ukaze_popisek_i_slug_2026_10_28`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `aea667f37` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 43–60 (spojených znakem LF, bez dekorátorů): `bdf0e9fb7d7f49ebca91bb84a7ae8cd5df77976d41c0457e0fb26f9b3c232229`.

<a id="symbol-e18e0d972a334e86"></a>

### `test_stranka_errors_ukaze_popisek_i_slug_2026_10_28`

`SYMBOL-e18e0d972a334e86` · zdrojové řádky 63–73 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_stranka_errors_ukaze_popisek_i_slug_2026_10_28():
```

**Účel:** Hlídá, že stránka Chyby ukáže u známé události český název i původní identifikátor a neznámý typ nechá syrově.

**Vstupy a předpoklady:** Pomocná funkce `_render_errors` a `SERVER_EVENT_LABELS`.

**Výstup:** Při splnění návrat None, jinak `AssertionError` s identifikátorem.

**Postup a rozhodování:** Vykreslí tři řádky událostí a řádek `TimeoutError`. U každé události musí HTML obsahovat identifikátor i název z popisku a musí obsahovat i `TimeoutError`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Kontroluje přítomnost textů, ne jejich umístění ve stejném řádku tabulky.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `aea667f37` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 63–73 (spojených znakem LF, bez dekorátorů): `54bb33293931d5b8ce3d2ab63756899cb155fc01316f081d140cf64a640db8a6`.

## `admin-dashboard/tests/test_r3_5_shadow_misconfigured_2026_11_03.py`

R3-5 (3. 11. 2026): stav běhu Modelu A `misconfigured` (stínový model zapnutý bez `MODEL_SHADOW_USER_ID`) má vést k poplachu `model_a_runtime`. Testy volají čistou funkci `evaluate_sources` z `app.alerting` s ručně sestavenými obálkami zdrojů. Pravidlo poplachů samo karta nehodnotí (DK11); popisuje jen očekávání testu.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-5a397a72ae16c764"></a>

### `envelope`

`SYMBOL-5a397a72ae16c764` · zdrojové řádky 10–11 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def envelope(data=None, state="ok"):
```

**Účel:** Sestaví zjednodušenou obálku odpovědi zdroje pro hlídač.

**Vstupy a předpoklady:** `data` (výchozí prázdný slovník) a `state` (výchozí `ok`).

**Výstup:** Slovník s klíči `state`, `error_code` (None) a `data`.

**Postup a rozhodování:** Prázdná data nahradí prázdným slovníkem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Místní zjednodušená obálka, ne `envelope` z `conftest.py` (bez schématu a časů).

**Volající a návaznosti:** Volá ji `_zdroje`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `c297cf509` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 10–11 (spojených znakem LF, bez dekorátorů): `3f3eed32a20fe576aaf601d53e0326ac7ed0756e410cd34aa3a9779c5f3721cc`.

<a id="symbol-67654633e8ed26fd"></a>

### `_zdroje`

`SYMBOL-67654633e8ed26fd` · zdrojové řádky 14–20 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _zdroje(runtime_state):
```

**Účel:** Sestaví čtyři zdroje hlídače se zadaným stavem běhu Modelu A.

**Vstupy a předpoklady:** `runtime_state`.

**Výstup:** Slovník zdrojů `overview`, `system`, `models` a `model_a`.

**Postup a rozhodování:** Přehled má databázi `ok`, systém migrace `ok` a plánovače `running`, modely prázdné a `model_a` zadaný `runtime_state` s `rollback_state` `clear`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Ostatní zdroje jsou zdravé, takže testy zkoumají jen větev Modelu A.

**Volající a návaznosti:** Volají ji `test_r3_5_misconfigured_spusti_poplach_modelu_2026_11_03`, `test_r3_5_dormant_a_active_bez_poplachu_2026_11_03`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `c297cf509` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 14–20 (spojených znakem LF, bez dekorátorů): `60bc857aa988a075b1f544b311870e6ab5586a8cc77fdc4ac15d0bbb022d7639`.

<a id="symbol-e2dacd45c9805b7b"></a>

### `test_r3_5_misconfigured_je_kriticky_2026_11_03`

`SYMBOL-e2dacd45c9805b7b` · zdrojové řádky 23–25 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_r3_5_misconfigured_je_kriticky_2026_11_03():
```

**Účel:** Hlídá, že stav `misconfigured` patří mezi kritické a ne mezi varovné.

**Vstupy a předpoklady:** `CRITICAL_STATES` a `WARNING_STATES` z `app.policy`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** `misconfigured` musí být v první množině a nesmí být ve druhé.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Pravidlo poplachů samo karta nehodnotí (DK11); popisuje jen očekávání testu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `c297cf509` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 23–25 (spojených znakem LF, bez dekorátorů): `a260c2362c2a04696d45e362b5f0fee91e7f1c827d72003147553d7b69121060`.

<a id="symbol-94edce9f245d47d0"></a>

### `test_r3_5_misconfigured_spusti_poplach_modelu_2026_11_03`

`SYMBOL-94edce9f245d47d0` · zdrojové řádky 28–29 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_r3_5_misconfigured_spusti_poplach_modelu_2026_11_03():
```

**Účel:** Hlídá, že pro `misconfigured` vrátí hlídač u klíče `model_a_runtime` pravdu.

**Vstupy a předpoklady:** `evaluate_sources` a `_zdroje`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Výsledek pro `_zdroje("misconfigured")` musí mít `model_a_runtime` přesně True.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Kontroluje jen vyhodnocení, ne odeslání zprávy. Pravidlo poplachů samo karta nehodnotí (DK11); popisuje jen očekávání testu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `c297cf509` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 28–29 (spojených znakem LF, bez dekorátorů): `e40bcd5bdc8a89da283b1b922f276ee256ea5453295c69ff111baa23e1d512a9`.

<a id="symbol-717107175ef059f9"></a>

### `test_r3_5_dormant_a_active_bez_poplachu_2026_11_03`

`SYMBOL-717107175ef059f9` · zdrojové řádky 32–34 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_r3_5_dormant_a_active_bez_poplachu_2026_11_03():
```

**Účel:** Hlídá, že stavy `dormant` a `active` u klíče `model_a_runtime` vrátí nepravdu.

**Vstupy a předpoklady:** `evaluate_sources` a `_zdroje`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Pro oba stavy musí být `model_a_runtime` přesně False.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Dva stavy v jednom případu. Pravidlo poplachů samo karta nehodnotí (DK11); popisuje jen očekávání testu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `c297cf509` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 32–34 (spojených znakem LF, bez dekorátorů): `66dfbab396212532586a3dcc8766ad0fad61852557575971789b3c5392e6fd72`.

## `admin-dashboard/tests/test_p9_modely_bez_modelu_lidska_veta_2026_11_09.py`

P9 (RUN9, 9. 11. 2026) a R9-1 (10. 11. 2026): stránka Modely na serveru bez modelu má lidsky říct, co se děje. Na instalaci podle veřejného návodu model předpovědi v repu ani v obrazu není a `MODEL_SHADOW_USER_ID` je prázdné, takže backend pošle stav `dormant` s důvodem `shadow_user_not_configured`. Dohled k tomu ukáže větu, že model předpovědi není součástí instalace a GlucoBite počítá podle pevných pravidel; u stavu `misconfigured` (zapnuto, ale není pro koho) ji ukázat nesmí a místo ní řekne, že chybí `MODEL_SHADOW_USER_ID`.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `VETA` (ř. 14): očekávaná věta o modelu, který není součástí instalace.
- `VETA_MISCONFIGURED` (ř. 39): začátek věty pro zapnutý model bez `MODEL_SHADOW_USER_ID`.

<a id="symbol-ab8c61f0f6635b3f"></a>

### `_bez_modelu`

`SYMBOL-ab8c61f0f6635b3f` · zdrojové řádky 17–29 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _bez_modelu(fake_api, *, enabled=False, runtime_state="dormant"):
```

**Účel:** Nastaví v odpovědi falešného API stav Modelu A bez modelu a bez uživatele stínového běhu.

**Vstupy a předpoklady:** `fake_api` a pojmenované `enabled` (výchozí False) a `runtime_state` (výchozí `dormant`).

**Výstup:** Nic; mění odpověď `/model-a/status`.

**Postup a rozhodování:** Zachová obálku dosavadní odpovědi a nahradí `data`: zadané `enabled` a `runtime_state`, `rollback_state` `clear`, bez schválení, bez `model_id` a posledního úspěchu, důvod `shadow_user_not_configured`.

**Vedlejší účinky:** Mění sdílený slovník odpovědí falešného API.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Volají ji `test_server_bez_modelu_ukaze_lidskou_vetu_2026_11_09`, `test_zapnuty_bez_uctu_neuklidnuje_a_stav_zustava_2026_11_10`, `test_dormant_vetu_neni_to_porucha_ukaze_2026_11_10`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ebfcfbb54` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 17–29 (spojených znakem LF, bez dekorátorů): `5f3c62b4c160db15662a2f3627100b54b8f0150e1f2450bf214b0d2798307ba8`.

<a id="symbol-8d097f20cd06f440"></a>

### `test_server_bez_modelu_ukaze_lidskou_vetu_2026_11_09`

`SYMBOL-8d097f20cd06f440` · zdrojové řádky 32–36 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_server_bez_modelu_ukaze_lidskou_vetu_2026_11_09(admin_client, fake_api):
```

**Účel:** Hlídá, že stránka Modely bez modelu ukáže lidskou větu.

**Vstupy a předpoklady:** Fixtures `admin_client` a `fake_api`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Po `_bez_modelu` musí `/models` vrátit 200 a obsahovat `VETA`.

**Vedlejší účinky:** Mění odpovědi falešného API.

**Chyby a meze:** Kontroluje přítomnost věty, ne její umístění.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `admin_client`, `fake_api`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ebfcfbb54` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 32–36 (spojených znakem LF, bez dekorátorů): `daead1dc29901b5148d39669a675a9edeeb5f8d0c03dbe0a0a9cefcaf4a9f214`.

<a id="symbol-c21c21f3e8ce695d"></a>

### `test_zapnuty_bez_uctu_neuklidnuje_a_stav_zustava_2026_11_10`

`SYMBOL-c21c21f3e8ce695d` · zdrojové řádky 42–51 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_zapnuty_bez_uctu_neuklidnuje_a_stav_zustava_2026_11_10(admin_client, fake_api):
```

**Účel:** Hlídá, že u zapnutého modelu bez uživatele (`misconfigured`) stránka neuklidňuje a stav zůstává vidět.

**Vstupy a předpoklady:** Fixtures `admin_client` a `fake_api`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** S `enabled=True` a `misconfigured` nesmí stránka obsahovat „Není to porucha“ ani `VETA`, musí obsahovat `VETA_MISCONFIGURED` a atribut `data-alert-state="misconfigured"`.

**Vedlejší účinky:** Mění odpovědi falešného API.

**Chyby a meze:** Poplach sám test nespouští ani nekontroluje; atribut je jen značka ve stránce.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `admin_client`, `fake_api`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `97de5a3dd`, `ebfcfbb54` (git blame). Všechny jsou předky revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 42–51 (spojených znakem LF, bez dekorátorů): `05710d949c540d648dae6a2cc8e19fbb1346f46be6cf250a2e3bb3814cd0a8b1`.

<a id="symbol-77a5e804545fefe5"></a>

### `test_dormant_vetu_neni_to_porucha_ukaze_2026_11_10`

`SYMBOL-77a5e804545fefe5` · zdrojové řádky 54–58 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dormant_vetu_neni_to_porucha_ukaze_2026_11_10(admin_client, fake_api):
```

**Účel:** Hlídá, že u `dormant` stránka řekne „Není to porucha“ a neukáže větu pro `misconfigured`.

**Vstupy a předpoklady:** Fixtures `admin_client` a `fake_api`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Po výchozím `_bez_modelu` musí stránka obsahovat „Není to porucha“ a nesmí `VETA_MISCONFIGURED`.

**Vedlejší účinky:** Mění odpovědi falešného API.

**Chyby a meze:** Jeden stav.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `admin_client`, `fake_api`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `97de5a3dd` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 54–58 (spojených znakem LF, bez dekorátorů): `39016fee1952dd7d7ecc4fe313c4bad0b4eb083ec90153f7826072338336c934`.

<a id="symbol-2077657b3e996e64"></a>

### `test_bezici_model_vetu_neukaze_2026_11_09`

`SYMBOL-2077657b3e996e64` · zdrojové řádky 61–63 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_bezici_model_vetu_neukaze_2026_11_09(admin_client):
```

**Účel:** Hlídá, že u běžícího modelu z výchozí fixtury se věta o chybějícím modelu neukáže.

**Vstupy a předpoklady:** Fixture `admin_client` (výchozí odpověď `active` bez důvodu).

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Stránka `/models` nesmí obsahovat `VETA`.

**Vedlejší účinky:** Jen požadavek na testovací klient.

**Chyby a meze:** Stav kódu odpovědi nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `admin_client`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `ebfcfbb54` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 61–63 (spojených znakem LF, bez dekorátorů): `72129ba6fc8ba07ff5f3ab09e8bed0645259718cec111d4a3f40d6e62da2626a`.

## `admin-dashboard/tests/test_p3_nova_verze_serveru_2026_11_10.py`

P3 RUN9b (10. 11. 2026): stránka Systém ukáže, že vyšla nová verze serveru. Backend posílá blok `data.backend.update_check` (služba `services/update_check_service.py`), který ověřil veřejný seznam vydání. Testy hlídají větu „vyšla verze“ s odkazem na poznámky k vydání, lidské věty pro nejnovější verzi, nedostupnou kontrolu, vypnutou kontrolu a starší backend bez bloku a to, že údaj nebarví stav platformy.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-a8faf1077e976f9e"></a>

### `_system`

`SYMBOL-a8faf1077e976f9e` · zdrojové řádky 17–21 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _system(fake_api, update_check):
```

**Účel:** Nastaví odpověď `/system` falešného API s verzí backendu a volitelným blokem kontroly verze.

**Vstupy a předpoklady:** `fake_api` a `update_check` (slovník; `...` znamená bez bloku).

**Výstup:** Nic; mění odpověď `/system`.

**Postup a rozhodování:** Backend má verzi `1.55.0`; když `update_check` není `...`, přidá ho do bloku backendu. Odpověď je obálka z `conftest.py` s prázdným tokem dat `ingest` a backendem.

**Vedlejší účinky:** Mění sdílený slovník odpovědí falešného API; výchozí data stránky Systém (komponenty, řádky toku dat) tím nahradí.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Volají ji `test_vysla_nova_verze`, `test_aktualni`, `test_nelze_overit_neni_porucha`, `test_vypnuto_a_starsi_backend`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0a8d7f728` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 17–21 (spojených znakem LF, bez dekorátorů): `3eddd4c048a91283bb75823af945981f2787f5d17ac1673d9a3bd8a3fe11bb5b`.

<a id="symbol-1b9f5066b58d7c5c"></a>

### `_uc`

`SYMBOL-1b9f5066b58d7c5c` · zdrojové řádky 24–29 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _uc(**kw):
```

**Účel:** Sestaví blok kontroly verze s výchozími hodnotami „vyšla novější verze“ a s možností je přepsat.

**Vstupy a předpoklady:** Pojmenované přepisy klíčů.

**Výstup:** Slovník `enabled`, `status`, `latest_release`, `release_url`, `newer_available` a `checked_at`.

**Postup a rozhodování:** Výchozí: zapnuto, stav `ok`, nejnovější vydání `v1.56.0` s odkazem na stránku vydání na GitHubu, novější je k dispozici. Přepisy doplní `update`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Volají ji `test_vysla_nova_verze`, `test_aktualni`, `test_nelze_overit_neni_porucha`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0a8d7f728` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 24–29 (spojených znakem LF, bez dekorátorů): `5a45e00b102d66d8d72e914cae18147671adef8058e0bab2ca4780026c97d944`.

<a id="symbol-dad930bc4231de09"></a>

### `test_vysla_nova_verze`

`SYMBOL-dad930bc4231de09` · zdrojové řádky 32–38 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_vysla_nova_verze(fake_api, admin_client):
```

**Účel:** Hlídá, že při novější verzi stránka ukáže větu „vyšla verze“, číslo vydání a odkaz z backendu.

**Vstupy a předpoklady:** Fixtures `fake_api` a `admin_client`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** S výchozím blokem musí `/system` vrátit 200 a obsahovat značku `data-testid="update-check"`, „vyšla verze“, `v1.56.0` a odkaz přesně na adresu vydání z bloku.

**Vedlejší účinky:** Mění odpovědi falešného API.

**Chyby a meze:** Ověřuje jen odkaz poslaný backendem; ověření adresy dělá backend, ne dohled.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `fake_api`, `admin_client`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0a8d7f728` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 32–38 (spojených znakem LF, bez dekorátorů): `1a47c2e878f14a9a8c83fd90766386bef30591702503b6b5d932ac36b8b6b821`.

<a id="symbol-a1d7eb62273f0af6"></a>

### `test_aktualni`

`SYMBOL-a1d7eb62273f0af6` · zdrojové řádky 41–45 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_aktualni(fake_api, admin_client):
```

**Účel:** Hlídá, že při nejnovější verzi stránka řekne, že běží nejnovější vydání.

**Vstupy a předpoklady:** Fixtures `fake_api` a `admin_client`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** S `newer_available` False a vydáním `v1.55.0` musí stránka obsahovat „běží nejnovější vydání“ a nesmí „vyšla verze“.

**Vedlejší účinky:** Mění odpovědi falešného API.

**Chyby a meze:** Žádné další.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `fake_api`, `admin_client`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0a8d7f728` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 41–45 (spojených znakem LF, bez dekorátorů): `dc59d1e742d4ca4eb57efe4d70fc7f58faedad5b78d833fafe3bc795ccf5d3cb`.

<a id="symbol-1a6dc60f74028782"></a>

### `test_nelze_overit_neni_porucha`

`SYMBOL-1a6dc60f74028782` · zdrojové řádky 48–55 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_nelze_overit_neni_porucha(fake_api, admin_client):
```

**Účel:** Hlídá, že nedostupná kontrola verze dá lidskou větu a nebarví stav platformy.

**Vstupy a předpoklady:** Fixtures `fake_api` a `admin_client`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** Nejdřív načte `/system` s výchozími daty fixtury jako srovnání. Pak nastaví blok se stavem `unavailable` bez vydání a odkazu; stránka musí obsahovat „nelze ověřit“ a „není porucha“ a počet výskytů `status-badge` nesmí být větší než na srovnávací stránce.

**Vedlejší účinky:** Mění odpovědi falešného API.

**Chyby a meze:** Srovnávací stránka má jiná data `/system` než zkoušená: výchozí fixture posílá komponenty a tři řádky toku dat, z nichž dva (Dexcom `ok` a Oura `stale`) mají odznak stavu, `_system` jen prázdný tok a backend. Zkoušená stránka tedy má odznaků méně z jiných důvodů a nerovnost by prošla, i kdyby řádek kontroly verze odznak přidal; komentář testu („žádný nový status-badge proti stránce bez údaje“) slibuje víc. Vede to FIND-D3-2830.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `fake_api`, `admin_client`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0a8d7f728` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 48–55 (spojených znakem LF, bez dekorátorů): `93d55233534863c00000c288aab3c8f601d27548938850255bcf6673ed5fa484`.

<a id="symbol-fd23eb0060a27b7b"></a>

### `test_vypnuto_a_starsi_backend`

`SYMBOL-fd23eb0060a27b7b` · zdrojové řádky 58–63 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_vypnuto_a_starsi_backend(fake_api, admin_client):
```

**Účel:** Hlídá lidské věty pro vypnutou kontrolu a pro starší backend, který blok neposílá.

**Vstupy a předpoklady:** Fixtures `fake_api` a `admin_client`.

**Výstup:** Při splnění návrat None, jinak `AssertionError`.

**Postup a rozhodování:** S blokem `enabled` False a stavem `disabled` musí stránka obsahovat „kontrola je vypnutá“. Bez bloku (`...`) musí obsahovat „server tuhle kontrolu neumí“.

**Vedlejší účinky:** Mění odpovědi falešného API.

**Chyby a meze:** Ostatní stavy bloku (`invalid_repo`, `unknown`) test nezkouší.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); fixture `fake_api`, `admin_client`.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `0a8d7f728` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 58–63 (spojených znakem LF, bez dekorátorů): `9925eb2c81645ea45e546aed7d458123ffb87530e599d7d3f51ce1cc75feb689`.
