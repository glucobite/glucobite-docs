# Testy veřejných návodů a podkladů webu RUN9 (`deploy/tests`)

Tato stránka popisuje 47 definic z deseti testových modulů RUN9 a RUN9b (9. a 10. 11. 2026), které hlídají veřejné návody a podklady pro web: existenci dokumentu, pravidla veřejných textů (věta o aplikaci ve vývoji a na vlastní odpovědnost, žádné zakázané fráze, jen kontaktní adresa projektu, žádné cesty k profilu uživatele), existenci obrázků a odkazovaných souborů a klíčové výrazy tématu. Kontrolují jen text dokumentů, aplikaci nespouštějí.

[Reference](../README.md) · [Pomocník vlastního serveru a obsah složky `deploy/`](deploy-glucobite.md) · [Skripty stěhování](deploy-stehovani.md) · [Provozní testy](deploy-testy-provoz.md) · [Testy RUN9 pomocníka, obnovy a záloh](deploy-testy-run9.md) · **Testy návodů a podkladů webu**

## Původ a způsob čtení

Celý zdroj souborů byl přečten ve stavu HEAD `bee0ab97b`.

| Soubor | Řádků | Definic | SHA-256 (po převodu konců řádků na LF) | Přibyl commitem |
|---|---|---|---|---|
| `deploy/tests/test_run9_n2_navod_apk_do_telefonu_2026_11_09.py` | 44 | 4 | `c19d9b07419133a6547677f0ab4e26d7d7a2e6e8d82ec9616aeae54ec03a55bf` | `7fe757d3d` |
| `deploy/tests/test_run9_n3_navod_aktualizace_aplikace_2026_11_09.py` | 44 | 4 | `d6fa2a149aa4dac6cfd1acf63b8d4e11f855ef1ce548858e2067f07244212ab0` | `46cb2d261` |
| `deploy/tests/test_run9_n4_navod_dohled_pruvodce_2026_11_09.py` | 44 | 4 | `057b4fcaa78caf432731a555399db926e848b374fb4df8e24e4184c9c936310d` | `69e48f254` |
| `deploy/tests/test_run9_n5_navod_upozorneni_webhook_2026_11_09.py` | 44 | 4 | `3f2be8fe349fd6f48beb4f6cb052810d92b8515f01f09a308078db4287d85178` | `7d1f737d6` |
| `deploy/tests/test_run9_n6_navod_email_smtp_2026_11_09.py` | 44 | 4 | `93b6f0983bb0b8ca30c5d2825b57daf9e7d37c9fee7657c9daeb370382360f5a` | `8dc41398d` |
| `deploy/tests/test_run9_n7_navod_reseni_potizi_2026_11_09.py` | 44 | 4 | `4638a521e4fb8df28590751b5cee2f960f0c8e6ebe11338419433ee9fc77c126` | `c871a32f9` |
| `deploy/tests/test_run9_pi5_boot_zdroj_2026_11_09.py` | 37 | 4 | `68a3f2ec101431d509cd84abf62d715339bb7aab7a1ec7b627ff62f4f1a4af35` | `64f70c0a3` |
| `deploy/tests/test_run9_w_briefy_web_2026_11_09.py` | 44 | 4 | `8b6417d5e049d398be8ca3ca226fc9e634be06bde433584edc6d4da94e8292ee` | `dfb9fd887` |
| `deploy/tests/test_run9b_kolo5_podklady_web_2026_11_10.py` | 79 | 7 | `1a3b00e8ed389d9196c0d7016314450d92c401f64383873c8c001d62c3f17ff5` | `d1859c48d` |
| `deploy/tests/test_run9b_n_report_lekar_a_varianty_2026_11_10.py` | 39 | 2 | `a1459a8da251a2c8d1a9885d2a114071396cf1e46828f0a6cbdf23b48931a892` | `4a4494838` |

Řádky všech definic pocházejí z commitů `46cb2d261`, `4a4494838`, `5b5cb8753`, `64f70c0a3`, `69e48f254`, `7d1f737d6`, `7fe757d3d`, `8dc41398d`, `c871a32f9`, `d1859c48d`, `dfb9fd887` (git blame). Všechny jsou předky revize `d240ba394`, ze které projekt podle evidence nasadil backend 1.55.1. Testy nejsou součástí obrazu backendu ani aplikace; nasazení o nich nic nedokládá.

Commit `59f6a6623` (13. 11. 2026) změnil v `deploy/tests/test_run9b_n_report_lekar_a_varianty_2026_11_10.py` jen konec testu `test_kapitola_09_ma_tabulku_a_pdf_pres_prohlizec_2026_11_10` (ř. 84–85); na HEAD `2e686dc1d` i na HEAD `a623160ba` má soubor 87 řádků a SHA-256 (po převodu konců řádků na LF) `4f242e9889e1c042e8a0e45f8b37527983e0ad31907429b55d49ce6d9f2cdd53`. Commit není předkem revize `d240ba394`, je předkem revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026. Ostatních sedm definic souboru má na HEAD stejné řádky i tělo jako ve stavu `bee0ab97b`. Commit `700456a50` (19. 11. 2026) přesunul šest definic nad podklady webu do soukromé části testu mimo veřejný kód; v revizi `aae0f183f` má soubor 39 řádků, SHA-256 `a1459a8da251a2c8d1a9885d2a114071396cf1e46828f0a6cbdf23b48931a892`, a dvě definice: `_pravidla` a test kapitoly 09.

Hranice definic určila syntaktická analýza textu blobu (`ast.parse`); nic se neimportovalo ani nevykonalo. Definicí se rozumí funkce, třída, metoda i vnořená funkce nebo třída. Konstanty modulu jsou popsané seskupeně u souboru (D8) a anonymní funkce v kartě definice, ve které leží. **Žádný zde popsaný program, test ani import nebyl vykonán (NOT_EXECUTED).** Hodnoty tajemství, adresy, porty, zkušební e-maily a domény ani vymyšlené otisky z testů se na stránce neuvádějí.

## Přehled definic

**`deploy/tests/test_run9_n2_navod_apk_do_telefonu_2026_11_09.py`**

- [`_text`](#symbol-cbfc1d4b9c6792ec) — Načte kontrolovaný dokument `docs/navody/apk-do-telefonu/NAVOD.md`.
- [`test_pravidla_verejnych_textu_2026_11_09`](#symbol-a9cf01db812dbdfe) — Hlídá pravidla veřejných textů v dokumentu `docs/navody/apk-do-telefonu/NAVOD.md`.
- [`test_obrazky_existuji_2026_11_09`](#symbol-343f86384d5f54af) — Hlídá, že všechny obrázky odkazované z dokumentu existují.
- [`test_klicove_veci_2026_11_09`](#symbol-ee3450cef96906dd) — Hlídá, že dokument říká klíčové věci tématu.

**`deploy/tests/test_run9_n3_navod_aktualizace_aplikace_2026_11_09.py`**

- [`_text`](#symbol-c0c9952838d3dad1) — Načte kontrolovaný dokument `docs/navody/aktualizace-aplikace/NAVOD.md`.
- [`test_pravidla_verejnych_textu_2026_11_09`](#symbol-06ed909d60406ea4) — Hlídá pravidla veřejných textů v dokumentu `docs/navody/aktualizace-aplikace/NAVOD.md`.
- [`test_obrazky_existuji_2026_11_09`](#symbol-3dcd23c3c551838e) — Hlídá, že všechny obrázky odkazované z dokumentu existují.
- [`test_klicove_veci_2026_11_09`](#symbol-00ce366be3fcf511) — Hlídá, že dokument říká klíčové věci tématu.

**`deploy/tests/test_run9_n4_navod_dohled_pruvodce_2026_11_09.py`**

- [`_text`](#symbol-d75b59bb2775ab16) — Načte kontrolovaný dokument `docs/self-host/NAVOD-DOHLED-PRUVODCE.md`.
- [`test_pravidla_verejnych_textu_2026_11_09`](#symbol-d5a84e11364fa332) — Hlídá pravidla veřejných textů v dokumentu `docs/self-host/NAVOD-DOHLED-PRUVODCE.md`.
- [`test_obrazky_existuji_2026_11_09`](#symbol-c3aeec9084552d52) — Hlídá, že všechny obrázky odkazované z dokumentu existují.
- [`test_klicove_veci_2026_11_09`](#symbol-27b205320822eb68) — Hlídá, že dokument říká klíčové věci tématu.

**`deploy/tests/test_run9_n5_navod_upozorneni_webhook_2026_11_09.py`**

- [`_text`](#symbol-69e85c82b5259983) — Načte kontrolovaný dokument `docs/self-host/NAVOD-UPOZORNENI-DOHLEDU-WEBHOOK.md`.
- [`test_pravidla_verejnych_textu_2026_11_09`](#symbol-63a2ebe61175c479) — Hlídá pravidla veřejných textů v dokumentu `docs/self-host/NAVOD-UPOZORNENI-DOHLEDU-WEBHOOK.md`.
- [`test_obrazky_existuji_2026_11_09`](#symbol-6c7eb894d82f6914) — Hlídá, že všechny obrázky odkazované z dokumentu existují.
- [`test_klicove_veci_2026_11_09`](#symbol-b6552d3e63b14f1c) — Hlídá, že dokument říká klíčové věci tématu.

**`deploy/tests/test_run9_n6_navod_email_smtp_2026_11_09.py`**

- [`_text`](#symbol-8fea5581c39d92ea) — Načte kontrolovaný dokument `docs/self-host/NAVOD-EMAIL-SMTP.md`.
- [`test_pravidla_verejnych_textu_2026_11_09`](#symbol-5c9dfbb1deab9a96) — Hlídá pravidla veřejných textů v dokumentu `docs/self-host/NAVOD-EMAIL-SMTP.md`.
- [`test_obrazky_existuji_2026_11_09`](#symbol-92832418c854c05b) — Hlídá, že všechny obrázky odkazované z dokumentu existují.
- [`test_klicove_veci_2026_11_09`](#symbol-c55d58977f97b2c9) — Hlídá, že dokument říká klíčové věci tématu.

**`deploy/tests/test_run9_n7_navod_reseni_potizi_2026_11_09.py`**

- [`_text`](#symbol-7afffb713691ea9d) — Načte kontrolovaný dokument `docs/self-host/NAVOD-RESENI-POTIZI.md`.
- [`test_pravidla_verejnych_textu_2026_11_09`](#symbol-da973140fda4efa8) — Hlídá pravidla veřejných textů v dokumentu `docs/self-host/NAVOD-RESENI-POTIZI.md`.
- [`test_obrazky_existuji_2026_11_09`](#symbol-50cac38659e6d669) — Hlídá, že všechny obrázky odkazované z dokumentu existují.
- [`test_klicove_veci_2026_11_09`](#symbol-f3341d7696e16bbd) — Hlídá, že dokument říká klíčové věci tématu.

**`deploy/tests/test_run9_pi5_boot_zdroj_2026_11_09.py`**

- [`_text`](#symbol-15e79dee8fb0aada) — Přečte návod pro Raspberry Pi.
- [`test_neslibuje_pi5_usb_boot_rovnou_2026_11_09`](#symbol-a34a58cb0ee5f69d) — Hlídá, že návod už neobsahuje původní slib startu z USB nebo NVMe „rovnou“.
- [`test_pi5_zdroj_27w_a_600ma_2026_11_09`](#symbol-90d8da654e2bebda) — Hlídá, že návod uvádí zdroj 27 W, omezení 600 mA a nastavení proudu USB.
- [`test_pi4_pi5_oznaceno_neovereno_2026_11_09`](#symbol-3762e5a49ed0ec82) — Hlídá, že oddíl o spouštění ze SSD je označen jako neověřený a odkazuje na oficiální dokumentaci.

**`deploy/tests/test_run9_w_briefy_web_2026_11_09.py`**

- [`_text`](#symbol-0a09ecbe351274eb) — Načte kontrolovaný dokument `docs/navody/BRIEF-WEB-RUN9-2026-11-09.md`.
- [`test_pravidla_verejnych_textu_2026_11_09`](#symbol-af3ef4e0575612e3) — Hlídá pravidla veřejných textů v dokumentu `docs/navody/BRIEF-WEB-RUN9-2026-11-09.md`.
- [`test_obrazky_existuji_2026_11_09`](#symbol-b4cc3a77d0470746) — Hlídá, že všechny obrázky odkazované z dokumentu existují.
- [`test_klicove_veci_2026_11_09`](#symbol-077ede7392b43f3d) — Hlídá, že dokument říká klíčové věci tématu.

**`deploy/tests/test_run9b_kolo5_podklady_web_2026_11_10.py`**

- [`_text`](#symbol-ab6bec7f9da62772) — Načte podklad pro web daného tématu.
- [`test_pravidla_verejnych_textu_2026_11_10`](#symbol-19cb499c0b7a0fbd) — Hlídá pravidla veřejných textů u všech sedmi podkladů.
- [`test_revize_zadani_webu_2026_11_10`](#symbol-ec64ab53565f67fe) — Hlídá revizi podle zadání webu: kde se pracuje, žádné interní skripty a kódy snímků nekolidují se značením nálezů auditora.
- [`test_faq_10_az_20_otazek_2026_11_10`](#symbol-014d346fd3df8cbd) — Hlídá, že FAQ má 10 až 20 souvisle číslovaných otázek.
- [`test_nove_funkce_od_verze_2026_11_10`](#symbol-cd380335584afd4f) — Hlídá, že tři podklady uvádějí nové funkce RUN9b s verzí.
- [`test_health_neukazuje_verzi_2026_11_10`](#symbol-376692659becd8b2) — Hlídá, že podklad kontroly serveru netvrdí, že verzi ukáže `/api/health` (backend tam má verzi záměrně vždy 1.0.0).
- [`test_odkazy_na_soubory_existuji_2026_11_10`](#symbol-29ca2195653d1109) — Hlídá, že soubory repozitáře zmíněné v podkladech existují.

**`deploy/tests/test_run9b_n_report_lekar_a_varianty_2026_11_10.py`**

- [`_text`](#symbol-f9156aeb2bfca767) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).
- [`_pravidla`](#symbol-bc8f100f5fa1c0ee) — Společná kontrola pravidel veřejných textů.
- [`test_pravidla_verejnych_textu_2026_11_10`](#symbol-fdcee29b4b2712c5) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).
- [`test_odkazy_na_soubory_existuji_2026_11_10`](#symbol-c642037887de7be3) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).
- [`test_varianty_c_d_e_priznavaji_nezkouseno_2026_11_10`](#symbol-adf973aec0182901) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).
- [`test_hlavni_tabulka_varianta_x_odkaz_pro_lekare_2026_11_10`](#symbol-de90957f0b405356) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).
- [`test_verdikt_pdf_neslibuje_vlastni_pdf_2026_11_10`](#symbol-f73888fee5627787) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).
- [`test_kapitola_09_ma_tabulku_a_pdf_pres_prohlizec_2026_11_10`](#symbol-d89bec98c9e0aada) — Hlídá kapitolu 09 návodu aplikace o reportu.

## `deploy/tests/test_run9_n2_navod_apk_do_telefonu_2026_11_09.py`

Modul je jedna ze sedmi stejných šablon RUN9 (9. 11. 2026); liší se jen docstringem, cestou `_NAVOD` a seznamem `_KLICOVE`. Hlídá, že dokument existuje, splňuje pravidla veřejných textů (věta o aplikaci ve vývoji, žádné zakázané fráze, jen kontaktní adresa projektu, žádné jméno uživatele Windows), že odkazované obrázky existují a že text obsahuje klíčové výrazy. N2: návod, jak dostat APK do telefonu (Google Disk, USB, neznámé zdroje, Play Protect, ADB). Modelová situace: začátečník má soubor APK v počítači a návod mu řekne jen „zkopírujte do telefonu“.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_REPO` (ř. 15): kořen repozitáře (dvě úrovně nad `deploy/tests/`).
- `_NAVOD` (ř. 16): cesta ke kontrolovanému dokumentu `docs/navody/apk-do-telefonu/NAVOD.md`.
- `_ZAKAZANA` (ř. 17): tři zakázané fráze veřejných textů (malými písmeny, hledají se jako podřetězce).
- `_KLICOVE` (ř. 18): seznam řetězců, které dokument musí obsahovat: Google Disk, „Povolit z tohoto zdroje“, Play Protect, `adb install`, rok 2027, značka přesýpacích hodin, „Neověřeno“ a kód snímku `AP-01`.

<a id="symbol-cbfc1d4b9c6792ec"></a>

### `_text`

`SYMBOL-cbfc1d4b9c6792ec` · zdrojové řádky 21–23 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _text() -> str:
```

**Účel:** Načte kontrolovaný dokument `docs/navody/apk-do-telefonu/NAVOD.md`.

**Vstupy a předpoklady:** Soubor `_NAVOD` v repozitáři.

**Výstup:** Text dokumentu (UTF-8).

**Postup a rozhodování:** Nejdřív `assert _NAVOD.is_file()` s hláškou `chybi …`, pak `read_text`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Chybějící dokument shodí test přes `AssertionError` (nepřeskočí se).

**Volající a návaznosti:** Volají ji `test_pravidla_verejnych_textu_2026_11_09`, `test_obrazky_existuji_2026_11_09`, `test_klicove_veci_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `7fe757d3d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 21–23 (spojených znakem LF, bez dekorátorů): `63c2aa009efefa3d83bc93fe282e52d81d46f37f2327fd97f103f06111be4b4e`.

<a id="symbol-a9cf01db812dbdfe"></a>

### `test_pravidla_verejnych_textu_2026_11_09`

`SYMBOL-a9cf01db812dbdfe` · zdrojové řádky 26–32 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_pravidla_verejnych_textu_2026_11_09():
```

**Účel:** Hlídá pravidla veřejných textů v dokumentu `docs/navody/apk-do-telefonu/NAVOD.md`.

**Vstupy a předpoklady:** Text z `_text`; `_ZAKAZANA`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text musí obsahovat věty „aplikace ve vývoji“ a „na vlastní odpovědnost“. V textu malými písmeny nesmí být žádná zakázaná fráze. Všechny e-mailové adresy (bez koncové tečky) kromě kontaktní adresy projektu tvoří prázdnou množinu. Text malými písmeny nesmí obsahovat cestu k profilu uživatele (`/users/` nebo písmeno disku), kromě proměnných začínajících `%` nebo `<`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Vzor cesty k profilu uživatele Windows má znakovou třídu `[\/]`, která v regulárním výrazu znamená jen dopředné lomítko; cestu se zpětnými lomítky proto nezachytí, na rozdíl od testů RUN9b, které mají `[\\/]` (FIND-D3-2701). Kontakt a zakázané fráze se hledají jen jako podřetězce.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `7fe757d3d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 26–32 (spojených znakem LF, bez dekorátorů): `0c66bf97af76e892d4c42c70e34c994c89f5d3b41256fbd92d2c8d7f557136a4`.

<a id="symbol-343f86384d5f54af"></a>

### `test_obrazky_existuji_2026_11_09`

`SYMBOL-343f86384d5f54af` · zdrojové řádky 35–38 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_obrazky_existuji_2026_11_09():
```

**Účel:** Hlídá, že všechny obrázky odkazované z dokumentu existují.

**Vstupy a předpoklady:** Text z `_text`; složka dokumentu.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro každý odkaz na obrázek ve tvaru Markdownu `![…](cesta)` ověří, že cesta relativně ke složce `_NAVOD` je soubor.

**Vedlejší účinky:** Jen čtení souborového systému.

**Chyby a meze:** Obrázky vložené značkou HTML nekontroluje. Odkaz s kotvou nebo absolutní adresou by selhal, protože se bere doslova jako cesta.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `7fe757d3d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 35–38 (spojených znakem LF, bez dekorátorů): `5128f888e7594cedef7c22535f4dbbbce54fa3b84a7973587ce06550ff1baffc`.

<a id="symbol-ee3450cef96906dd"></a>

### `test_klicove_veci_2026_11_09`

`SYMBOL-ee3450cef96906dd` · zdrojové řádky 41–44 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_klicove_veci_2026_11_09():
```

**Účel:** Hlídá, že dokument říká klíčové věci tématu.

**Vstupy a předpoklady:** Text z `_text`; `_KLICOVE`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Sestaví seznam řetězců z `_KLICOVE`, které v textu nejsou (podřetězec, rozlišuje velikost písmen); seznam musí být prázdný a při selhání se vypíše.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Kontroluje jen přítomnost řetězců, ne jejich souvislost ani správnost obsahu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `7fe757d3d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 41–44 (spojených znakem LF, bez dekorátorů): `baf97d27f1950631383fa992c004640d0f9b73567f9ca7a868b2df68254c4b46`.

## `deploy/tests/test_run9_n3_navod_aktualizace_aplikace_2026_11_09.py`

Modul je jedna ze sedmi stejných šablon RUN9 (9. 11. 2026); liší se jen docstringem, cestou `_NAVOD` a seznamem `_KLICOVE`. Hlídá, že dokument existuje, splňuje pravidla veřejných textů (věta o aplikaci ve vývoji, žádné zakázané fráze, jen kontaktní adresa projektu, žádné jméno uživatele Windows), že odkazované obrázky existují a že text obsahuje klíčové výrazy. N3: návod na aktualizaci aplikace přes starou verzi. Modelová situace: začátečník sestaví novou verzi jiným klíčem nebo aplikaci odinstaluje a přijde o data v telefonu.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_REPO` (ř. 15): kořen repozitáře (dvě úrovně nad `deploy/tests/`).
- `_NAVOD` (ř. 16): cesta ke kontrolovanému dokumentu `docs/navody/aktualizace-aplikace/NAVOD.md`.
- `_ZAKAZANA` (ř. 17): tři zakázané fráze veřejných textů (malými písmeny, hledají se jako podřetězce).
- `_KLICOVE` (ř. 18): seznam řetězců, které dokument musí obsahovat: `versionCode`, „Stejný podpisový klíč“, `allowBackup="false"`, hláška „Aplikace nebyla nainstalována“, „druhá appka“, „starou appku odinstaluj“ a kód snímku `AK-01`.

<a id="symbol-c0c9952838d3dad1"></a>

### `_text`

`SYMBOL-c0c9952838d3dad1` · zdrojové řádky 21–23 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _text() -> str:
```

**Účel:** Načte kontrolovaný dokument `docs/navody/aktualizace-aplikace/NAVOD.md`.

**Vstupy a předpoklady:** Soubor `_NAVOD` v repozitáři.

**Výstup:** Text dokumentu (UTF-8).

**Postup a rozhodování:** Nejdřív `assert _NAVOD.is_file()` s hláškou `chybi …`, pak `read_text`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Chybějící dokument shodí test přes `AssertionError` (nepřeskočí se).

**Volající a návaznosti:** Volají ji `test_pravidla_verejnych_textu_2026_11_09`, `test_obrazky_existuji_2026_11_09`, `test_klicove_veci_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `46cb2d261` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 21–23 (spojených znakem LF, bez dekorátorů): `63c2aa009efefa3d83bc93fe282e52d81d46f37f2327fd97f103f06111be4b4e`.

<a id="symbol-06ed909d60406ea4"></a>

### `test_pravidla_verejnych_textu_2026_11_09`

`SYMBOL-06ed909d60406ea4` · zdrojové řádky 26–32 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_pravidla_verejnych_textu_2026_11_09():
```

**Účel:** Hlídá pravidla veřejných textů v dokumentu `docs/navody/aktualizace-aplikace/NAVOD.md`.

**Vstupy a předpoklady:** Text z `_text`; `_ZAKAZANA`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text musí obsahovat věty „aplikace ve vývoji“ a „na vlastní odpovědnost“. V textu malými písmeny nesmí být žádná zakázaná fráze. Všechny e-mailové adresy (bez koncové tečky) kromě kontaktní adresy projektu tvoří prázdnou množinu. Text malými písmeny nesmí obsahovat cestu k profilu uživatele (`/users/` nebo písmeno disku), kromě proměnných začínajících `%` nebo `<`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Vzor cesty k profilu uživatele Windows má znakovou třídu `[\/]`, která v regulárním výrazu znamená jen dopředné lomítko; cestu se zpětnými lomítky proto nezachytí, na rozdíl od testů RUN9b, které mají `[\\/]` (FIND-D3-2701). Kontakt a zakázané fráze se hledají jen jako podřetězce.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `46cb2d261` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 26–32 (spojených znakem LF, bez dekorátorů): `0c66bf97af76e892d4c42c70e34c994c89f5d3b41256fbd92d2c8d7f557136a4`.

<a id="symbol-3dcd23c3c551838e"></a>

### `test_obrazky_existuji_2026_11_09`

`SYMBOL-3dcd23c3c551838e` · zdrojové řádky 35–38 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_obrazky_existuji_2026_11_09():
```

**Účel:** Hlídá, že všechny obrázky odkazované z dokumentu existují.

**Vstupy a předpoklady:** Text z `_text`; složka dokumentu.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro každý odkaz na obrázek ve tvaru Markdownu `![…](cesta)` ověří, že cesta relativně ke složce `_NAVOD` je soubor.

**Vedlejší účinky:** Jen čtení souborového systému.

**Chyby a meze:** Obrázky vložené značkou HTML nekontroluje. Odkaz s kotvou nebo absolutní adresou by selhal, protože se bere doslova jako cesta.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `46cb2d261` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 35–38 (spojených znakem LF, bez dekorátorů): `5128f888e7594cedef7c22535f4dbbbce54fa3b84a7973587ce06550ff1baffc`.

<a id="symbol-00ce366be3fcf511"></a>

### `test_klicove_veci_2026_11_09`

`SYMBOL-00ce366be3fcf511` · zdrojové řádky 41–44 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_klicove_veci_2026_11_09():
```

**Účel:** Hlídá, že dokument říká klíčové věci tématu.

**Vstupy a předpoklady:** Text z `_text`; `_KLICOVE`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Sestaví seznam řetězců z `_KLICOVE`, které v textu nejsou (podřetězec, rozlišuje velikost písmen); seznam musí být prázdný a při selhání se vypíše.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Kontroluje jen přítomnost řetězců, ne jejich souvislost ani správnost obsahu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `46cb2d261` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 41–44 (spojených znakem LF, bez dekorátorů): `baf97d27f1950631383fa992c004640d0f9b73567f9ca7a868b2df68254c4b46`.

## `deploy/tests/test_run9_n4_navod_dohled_pruvodce_2026_11_09.py`

Modul je jedna ze sedmi stejných šablon RUN9 (9. 11. 2026); liší se jen docstringem, cestou `_NAVOD` a seznamem `_KLICOVE`. Hlídá, že dokument existuje, splňuje pravidla veřejných textů (věta o aplikaci ve vývoji, žádné zakázané fráze, jen kontaktní adresa projektu, žádné jméno uživatele Windows), že odkazované obrázky existují a že text obsahuje klíčové výrazy. N4: průvodce dohledovým centrem se snímky ze Zkušebny. Modelová situace: správce rodinného serveru otevře dohled a neví, co která stránka znamená a zda je otazník u záloh porucha.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_REPO` (ř. 15): kořen repozitáře (dvě úrovně nad `deploy/tests/`).
- `_NAVOD` (ř. 16): cesta ke kontrolovanému dokumentu `docs/self-host/NAVOD-DOHLED-PRUVODCE.md`.
- `_ZAKAZANA` (ř. 17): tři zakázané fráze veřejných textů (malými písmeny, hledají se jako podřetězce).
- `_KLICOVE` (ř. 18): seznam řetězců, které dokument musí obsahovat: věta, že model předpovědi není součástí instalace, značka otazníku, „nedělá alarmy“, „Rodina“, názvy snímků `DOH-01-prihlaseni.png` a `DOH-12-provenance.png` a „vymyšlen“.

<a id="symbol-d75b59bb2775ab16"></a>

### `_text`

`SYMBOL-d75b59bb2775ab16` · zdrojové řádky 21–23 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _text() -> str:
```

**Účel:** Načte kontrolovaný dokument `docs/self-host/NAVOD-DOHLED-PRUVODCE.md`.

**Vstupy a předpoklady:** Soubor `_NAVOD` v repozitáři.

**Výstup:** Text dokumentu (UTF-8).

**Postup a rozhodování:** Nejdřív `assert _NAVOD.is_file()` s hláškou `chybi …`, pak `read_text`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Chybějící dokument shodí test přes `AssertionError` (nepřeskočí se).

**Volající a návaznosti:** Volají ji `test_pravidla_verejnych_textu_2026_11_09`, `test_obrazky_existuji_2026_11_09`, `test_klicove_veci_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `69e48f254` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 21–23 (spojených znakem LF, bez dekorátorů): `63c2aa009efefa3d83bc93fe282e52d81d46f37f2327fd97f103f06111be4b4e`.

<a id="symbol-d5a84e11364fa332"></a>

### `test_pravidla_verejnych_textu_2026_11_09`

`SYMBOL-d5a84e11364fa332` · zdrojové řádky 26–32 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_pravidla_verejnych_textu_2026_11_09():
```

**Účel:** Hlídá pravidla veřejných textů v dokumentu `docs/self-host/NAVOD-DOHLED-PRUVODCE.md`.

**Vstupy a předpoklady:** Text z `_text`; `_ZAKAZANA`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text musí obsahovat věty „aplikace ve vývoji“ a „na vlastní odpovědnost“. V textu malými písmeny nesmí být žádná zakázaná fráze. Všechny e-mailové adresy (bez koncové tečky) kromě kontaktní adresy projektu tvoří prázdnou množinu. Text malými písmeny nesmí obsahovat cestu k profilu uživatele (`/users/` nebo písmeno disku), kromě proměnných začínajících `%` nebo `<`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Vzor cesty k profilu uživatele Windows má znakovou třídu `[\/]`, která v regulárním výrazu znamená jen dopředné lomítko; cestu se zpětnými lomítky proto nezachytí, na rozdíl od testů RUN9b, které mají `[\\/]` (FIND-D3-2701). Kontakt a zakázané fráze se hledají jen jako podřetězce.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `69e48f254` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 26–32 (spojených znakem LF, bez dekorátorů): `0c66bf97af76e892d4c42c70e34c994c89f5d3b41256fbd92d2c8d7f557136a4`.

<a id="symbol-c3aeec9084552d52"></a>

### `test_obrazky_existuji_2026_11_09`

`SYMBOL-c3aeec9084552d52` · zdrojové řádky 35–38 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_obrazky_existuji_2026_11_09():
```

**Účel:** Hlídá, že všechny obrázky odkazované z dokumentu existují.

**Vstupy a předpoklady:** Text z `_text`; složka dokumentu.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro každý odkaz na obrázek ve tvaru Markdownu `![…](cesta)` ověří, že cesta relativně ke složce `_NAVOD` je soubor.

**Vedlejší účinky:** Jen čtení souborového systému.

**Chyby a meze:** Obrázky vložené značkou HTML nekontroluje. Odkaz s kotvou nebo absolutní adresou by selhal, protože se bere doslova jako cesta.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `69e48f254` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 35–38 (spojených znakem LF, bez dekorátorů): `5128f888e7594cedef7c22535f4dbbbce54fa3b84a7973587ce06550ff1baffc`.

<a id="symbol-27b205320822eb68"></a>

### `test_klicove_veci_2026_11_09`

`SYMBOL-27b205320822eb68` · zdrojové řádky 41–44 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_klicove_veci_2026_11_09():
```

**Účel:** Hlídá, že dokument říká klíčové věci tématu.

**Vstupy a předpoklady:** Text z `_text`; `_KLICOVE`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Sestaví seznam řetězců z `_KLICOVE`, které v textu nejsou (podřetězec, rozlišuje velikost písmen); seznam musí být prázdný a při selhání se vypíše.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Kontroluje jen přítomnost řetězců, ne jejich souvislost ani správnost obsahu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `69e48f254` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 41–44 (spojených znakem LF, bez dekorátorů): `baf97d27f1950631383fa992c004640d0f9b73567f9ca7a868b2df68254c4b46`.

## `deploy/tests/test_run9_n5_navod_upozorneni_webhook_2026_11_09.py`

Modul je jedna ze sedmi stejných šablon RUN9 (9. 11. 2026); liší se jen docstringem, cestou `_NAVOD` a seznamem `_KLICOVE`. Hlídá, že dokument existuje, splňuje pravidla veřejných textů (věta o aplikaci ve vývoji, žádné zakázané fráze, jen kontaktní adresa projektu, žádné jméno uživatele Windows), že odkazované obrázky existují a že text obsahuje klíčové výrazy. N5: upozornění dohledu přes webhook (Home Assistant), ntfy jen jako nezkoušené. Modelová situace: správce čeká integraci glykémií, ale webhook bez přihlašovacích souborů hlídače nikdy nic nepošle.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_REPO` (ř. 15): kořen repozitáře (dvě úrovně nad `deploy/tests/`).
- `_NAVOD` (ř. 16): cesta ke kontrolovanému dokumentu `docs/self-host/NAVOD-UPOZORNENI-DOHLEDU-WEBHOOK.md`.
- `_ZAKAZANA` (ř. 17): tři zakázané fráze veřejných textů (malými písmeny, hledají se jako podřetězce).
- `_KLICOVE` (ř. 18): seznam řetězců, které dokument musí obsahovat: `admin-username`, `admin-password`, `ha-webhook-url`, `trigger.json.message`, značka otazníku, „nezkoušeno“, „glykémi“ a `GB_DOHLED_ALERTING=true`.

<a id="symbol-69e85c82b5259983"></a>

### `_text`

`SYMBOL-69e85c82b5259983` · zdrojové řádky 21–23 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _text() -> str:
```

**Účel:** Načte kontrolovaný dokument `docs/self-host/NAVOD-UPOZORNENI-DOHLEDU-WEBHOOK.md`.

**Vstupy a předpoklady:** Soubor `_NAVOD` v repozitáři.

**Výstup:** Text dokumentu (UTF-8).

**Postup a rozhodování:** Nejdřív `assert _NAVOD.is_file()` s hláškou `chybi …`, pak `read_text`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Chybějící dokument shodí test přes `AssertionError` (nepřeskočí se).

**Volající a návaznosti:** Volají ji `test_pravidla_verejnych_textu_2026_11_09`, `test_obrazky_existuji_2026_11_09`, `test_klicove_veci_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `7d1f737d6` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 21–23 (spojených znakem LF, bez dekorátorů): `63c2aa009efefa3d83bc93fe282e52d81d46f37f2327fd97f103f06111be4b4e`.

<a id="symbol-63a2ebe61175c479"></a>

### `test_pravidla_verejnych_textu_2026_11_09`

`SYMBOL-63a2ebe61175c479` · zdrojové řádky 26–32 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_pravidla_verejnych_textu_2026_11_09():
```

**Účel:** Hlídá pravidla veřejných textů v dokumentu `docs/self-host/NAVOD-UPOZORNENI-DOHLEDU-WEBHOOK.md`.

**Vstupy a předpoklady:** Text z `_text`; `_ZAKAZANA`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text musí obsahovat věty „aplikace ve vývoji“ a „na vlastní odpovědnost“. V textu malými písmeny nesmí být žádná zakázaná fráze. Všechny e-mailové adresy (bez koncové tečky) kromě kontaktní adresy projektu tvoří prázdnou množinu. Text malými písmeny nesmí obsahovat cestu k profilu uživatele (`/users/` nebo písmeno disku), kromě proměnných začínajících `%` nebo `<`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Vzor cesty k profilu uživatele Windows má znakovou třídu `[\/]`, která v regulárním výrazu znamená jen dopředné lomítko; cestu se zpětnými lomítky proto nezachytí, na rozdíl od testů RUN9b, které mají `[\\/]` (FIND-D3-2701). Kontakt a zakázané fráze se hledají jen jako podřetězce.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `7d1f737d6` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 26–32 (spojených znakem LF, bez dekorátorů): `0c66bf97af76e892d4c42c70e34c994c89f5d3b41256fbd92d2c8d7f557136a4`.

<a id="symbol-6c7eb894d82f6914"></a>

### `test_obrazky_existuji_2026_11_09`

`SYMBOL-6c7eb894d82f6914` · zdrojové řádky 35–38 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_obrazky_existuji_2026_11_09():
```

**Účel:** Hlídá, že všechny obrázky odkazované z dokumentu existují.

**Vstupy a předpoklady:** Text z `_text`; složka dokumentu.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro každý odkaz na obrázek ve tvaru Markdownu `![…](cesta)` ověří, že cesta relativně ke složce `_NAVOD` je soubor.

**Vedlejší účinky:** Jen čtení souborového systému.

**Chyby a meze:** Obrázky vložené značkou HTML nekontroluje. Odkaz s kotvou nebo absolutní adresou by selhal, protože se bere doslova jako cesta.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `7d1f737d6` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 35–38 (spojených znakem LF, bez dekorátorů): `5128f888e7594cedef7c22535f4dbbbce54fa3b84a7973587ce06550ff1baffc`.

<a id="symbol-b6552d3e63b14f1c"></a>

### `test_klicove_veci_2026_11_09`

`SYMBOL-b6552d3e63b14f1c` · zdrojové řádky 41–44 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_klicove_veci_2026_11_09():
```

**Účel:** Hlídá, že dokument říká klíčové věci tématu.

**Vstupy a předpoklady:** Text z `_text`; `_KLICOVE`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Sestaví seznam řetězců z `_KLICOVE`, které v textu nejsou (podřetězec, rozlišuje velikost písmen); seznam musí být prázdný a při selhání se vypíše.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Kontroluje jen přítomnost řetězců, ne jejich souvislost ani správnost obsahu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `7d1f737d6` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 41–44 (spojených znakem LF, bez dekorátorů): `baf97d27f1950631383fa992c004640d0f9b73567f9ca7a868b2df68254c4b46`.

## `deploy/tests/test_run9_n6_navod_email_smtp_2026_11_09.py`

Modul je jedna ze sedmi stejných šablon RUN9 (9. 11. 2026); liší se jen docstringem, cestou `_NAVOD` a seznamem `_KLICOVE`. Hlídá, že dokument existuje, splňuje pravidla veřejných textů (věta o aplikaci ve vývoji, žádné zakázané fráze, jen kontaktní adresa projektu, žádné jméno uživatele Windows), že odkazované obrázky existují a že text obsahuje klíčové výrazy. N6: e-mail serveru (SMTP) pro obnovu hesla a hlášení pádů. Modelová situace: uživatel zapomene heslo a server bez SMTP e-mail neodešle, přičemž nikde není napsané, co nastavit.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_REPO` (ř. 15): kořen repozitáře (dvě úrovně nad `deploy/tests/`).
- `_NAVOD` (ř. 16): cesta ke kontrolovanému dokumentu `docs/self-host/NAVOD-EMAIL-SMTP.md`.
- `_ZAKAZANA` (ř. 17): tři zakázané fráze veřejných textů (malými písmeny, hledají se jako podřetězce).
- `_KLICOVE` (ř. 18): seznam řetězců, které dokument musí obsahovat: `SMTP_HOST`, `SMTP_USER`, `SMTP_PASSWORD`, `CRASH_REPORT_EMAIL_TO`, `NAVOD-ZAPOMENUTE-HESLO.md`, číslo portu SMTP, klíč hlášky `password_reset.smtp_not_configured` a adresa serveru SMTP služby Gmail.

<a id="symbol-8fea5581c39d92ea"></a>

### `_text`

`SYMBOL-8fea5581c39d92ea` · zdrojové řádky 21–23 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _text() -> str:
```

**Účel:** Načte kontrolovaný dokument `docs/self-host/NAVOD-EMAIL-SMTP.md`.

**Vstupy a předpoklady:** Soubor `_NAVOD` v repozitáři.

**Výstup:** Text dokumentu (UTF-8).

**Postup a rozhodování:** Nejdřív `assert _NAVOD.is_file()` s hláškou `chybi …`, pak `read_text`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Chybějící dokument shodí test přes `AssertionError` (nepřeskočí se).

**Volající a návaznosti:** Volají ji `test_pravidla_verejnych_textu_2026_11_09`, `test_obrazky_existuji_2026_11_09`, `test_klicove_veci_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `8dc41398d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 21–23 (spojených znakem LF, bez dekorátorů): `63c2aa009efefa3d83bc93fe282e52d81d46f37f2327fd97f103f06111be4b4e`.

<a id="symbol-5c9dfbb1deab9a96"></a>

### `test_pravidla_verejnych_textu_2026_11_09`

`SYMBOL-5c9dfbb1deab9a96` · zdrojové řádky 26–32 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_pravidla_verejnych_textu_2026_11_09():
```

**Účel:** Hlídá pravidla veřejných textů v dokumentu `docs/self-host/NAVOD-EMAIL-SMTP.md`.

**Vstupy a předpoklady:** Text z `_text`; `_ZAKAZANA`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text musí obsahovat věty „aplikace ve vývoji“ a „na vlastní odpovědnost“. V textu malými písmeny nesmí být žádná zakázaná fráze. Všechny e-mailové adresy (bez koncové tečky) kromě kontaktní adresy projektu tvoří prázdnou množinu. Text malými písmeny nesmí obsahovat cestu k profilu uživatele (`/users/` nebo písmeno disku), kromě proměnných začínajících `%` nebo `<`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Vzor cesty k profilu uživatele Windows má znakovou třídu `[\/]`, která v regulárním výrazu znamená jen dopředné lomítko; cestu se zpětnými lomítky proto nezachytí, na rozdíl od testů RUN9b, které mají `[\\/]` (FIND-D3-2701). Kontakt a zakázané fráze se hledají jen jako podřetězce.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `8dc41398d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 26–32 (spojených znakem LF, bez dekorátorů): `0c66bf97af76e892d4c42c70e34c994c89f5d3b41256fbd92d2c8d7f557136a4`.

<a id="symbol-92832418c854c05b"></a>

### `test_obrazky_existuji_2026_11_09`

`SYMBOL-92832418c854c05b` · zdrojové řádky 35–38 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_obrazky_existuji_2026_11_09():
```

**Účel:** Hlídá, že všechny obrázky odkazované z dokumentu existují.

**Vstupy a předpoklady:** Text z `_text`; složka dokumentu.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro každý odkaz na obrázek ve tvaru Markdownu `![…](cesta)` ověří, že cesta relativně ke složce `_NAVOD` je soubor.

**Vedlejší účinky:** Jen čtení souborového systému.

**Chyby a meze:** Obrázky vložené značkou HTML nekontroluje. Odkaz s kotvou nebo absolutní adresou by selhal, protože se bere doslova jako cesta.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `8dc41398d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 35–38 (spojených znakem LF, bez dekorátorů): `5128f888e7594cedef7c22535f4dbbbce54fa3b84a7973587ce06550ff1baffc`.

<a id="symbol-c55d58977f97b2c9"></a>

### `test_klicove_veci_2026_11_09`

`SYMBOL-c55d58977f97b2c9` · zdrojové řádky 41–44 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_klicove_veci_2026_11_09():
```

**Účel:** Hlídá, že dokument říká klíčové věci tématu.

**Vstupy a předpoklady:** Text z `_text`; `_KLICOVE`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Sestaví seznam řetězců z `_KLICOVE`, které v textu nejsou (podřetězec, rozlišuje velikost písmen); seznam musí být prázdný a při selhání se vypíše.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Kontroluje jen přítomnost řetězců, ne jejich souvislost ani správnost obsahu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `8dc41398d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 41–44 (spojených znakem LF, bez dekorátorů): `baf97d27f1950631383fa992c004640d0f9b73567f9ca7a868b2df68254c4b46`.

## `deploy/tests/test_run9_n7_navod_reseni_potizi_2026_11_09.py`

Modul je jedna ze sedmi stejných šablon RUN9 (9. 11. 2026); liší se jen docstringem, cestou `_NAVOD` a seznamem `_KLICOVE`. Hlídá, že dokument existuje, splňuje pravidla veřejných textů (věta o aplikaci ve vývoji, žádné zakázané fráze, jen kontaktní adresa projektu, žádné jméno uživatele Windows), že odkazované obrázky existují a že text obsahuje klíčové výrazy. N7: řešení potíží s hláškami doslova z kódu. Modelová situace: uživatel vidí hlášku v aplikaci nebo v logu a nikde ji nenajde.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_REPO` (ř. 15): kořen repozitáře (dvě úrovně nad `deploy/tests/`).
- `_NAVOD` (ř. 16): cesta ke kontrolovanému dokumentu `docs/self-host/NAVOD-RESENI-POTIZI.md`.
- `_ZAKAZANA` (ř. 17): tři zakázané fráze veřejných textů (malými písmeny, hledají se jako podřetězce).
- `_KLICOVE` (ř. 18): seznam řetězců, které dokument musí obsahovat: šest doslovných hlášek z kódu: požadavek na připojení jen přes https, neplatný kód pozvánky, LibreLinkUp vyžaduje jiný účet, backend odmítá nastartovat se slabými sekrety v produkci, věta o modelu předpovědi a `alert_watcher.disabled_missing_or_invalid_config`.

<a id="symbol-7afffb713691ea9d"></a>

### `_text`

`SYMBOL-7afffb713691ea9d` · zdrojové řádky 21–23 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _text() -> str:
```

**Účel:** Načte kontrolovaný dokument `docs/self-host/NAVOD-RESENI-POTIZI.md`.

**Vstupy a předpoklady:** Soubor `_NAVOD` v repozitáři.

**Výstup:** Text dokumentu (UTF-8).

**Postup a rozhodování:** Nejdřív `assert _NAVOD.is_file()` s hláškou `chybi …`, pak `read_text`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Chybějící dokument shodí test přes `AssertionError` (nepřeskočí se).

**Volající a návaznosti:** Volají ji `test_pravidla_verejnych_textu_2026_11_09`, `test_obrazky_existuji_2026_11_09`, `test_klicove_veci_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `c871a32f9` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 21–23 (spojených znakem LF, bez dekorátorů): `63c2aa009efefa3d83bc93fe282e52d81d46f37f2327fd97f103f06111be4b4e`.

<a id="symbol-da973140fda4efa8"></a>

### `test_pravidla_verejnych_textu_2026_11_09`

`SYMBOL-da973140fda4efa8` · zdrojové řádky 26–32 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_pravidla_verejnych_textu_2026_11_09():
```

**Účel:** Hlídá pravidla veřejných textů v dokumentu `docs/self-host/NAVOD-RESENI-POTIZI.md`.

**Vstupy a předpoklady:** Text z `_text`; `_ZAKAZANA`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text musí obsahovat věty „aplikace ve vývoji“ a „na vlastní odpovědnost“. V textu malými písmeny nesmí být žádná zakázaná fráze. Všechny e-mailové adresy (bez koncové tečky) kromě kontaktní adresy projektu tvoří prázdnou množinu. Text malými písmeny nesmí obsahovat cestu k profilu uživatele (`/users/` nebo písmeno disku), kromě proměnných začínajících `%` nebo `<`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Vzor cesty k profilu uživatele Windows má znakovou třídu `[\/]`, která v regulárním výrazu znamená jen dopředné lomítko; cestu se zpětnými lomítky proto nezachytí, na rozdíl od testů RUN9b, které mají `[\\/]` (FIND-D3-2701). Kontakt a zakázané fráze se hledají jen jako podřetězce.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `c871a32f9` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 26–32 (spojených znakem LF, bez dekorátorů): `0c66bf97af76e892d4c42c70e34c994c89f5d3b41256fbd92d2c8d7f557136a4`.

<a id="symbol-50cac38659e6d669"></a>

### `test_obrazky_existuji_2026_11_09`

`SYMBOL-50cac38659e6d669` · zdrojové řádky 35–38 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_obrazky_existuji_2026_11_09():
```

**Účel:** Hlídá, že všechny obrázky odkazované z dokumentu existují.

**Vstupy a předpoklady:** Text z `_text`; složka dokumentu.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro každý odkaz na obrázek ve tvaru Markdownu `![…](cesta)` ověří, že cesta relativně ke složce `_NAVOD` je soubor.

**Vedlejší účinky:** Jen čtení souborového systému.

**Chyby a meze:** Obrázky vložené značkou HTML nekontroluje. Odkaz s kotvou nebo absolutní adresou by selhal, protože se bere doslova jako cesta.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `c871a32f9` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 35–38 (spojených znakem LF, bez dekorátorů): `5128f888e7594cedef7c22535f4dbbbce54fa3b84a7973587ce06550ff1baffc`.

<a id="symbol-f3341d7696e16bbd"></a>

### `test_klicove_veci_2026_11_09`

`SYMBOL-f3341d7696e16bbd` · zdrojové řádky 41–44 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_klicove_veci_2026_11_09():
```

**Účel:** Hlídá, že dokument říká klíčové věci tématu.

**Vstupy a předpoklady:** Text z `_text`; `_KLICOVE`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Sestaví seznam řetězců z `_KLICOVE`, které v textu nejsou (podřetězec, rozlišuje velikost písmen); seznam musí být prázdný a při selhání se vypíše.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Kontroluje jen přítomnost řetězců, ne jejich souvislost ani správnost obsahu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `c871a32f9` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 41–44 (spojených znakem LF, bez dekorátorů): `baf97d27f1950631383fa992c004640d0f9b73567f9ca7a868b2df68254c4b46`.

## `deploy/tests/test_run9_pi5_boot_zdroj_2026_11_09.py`

RUN9-PI5-BOOT (9. 11. 2026). Modelová situace: začátečník koupí Pi 5 s levným zdrojem 3 A a disk USB a návod mu slíbí, že Pi 5 naběhne z USB rovnou. Podle oficiální dokumentace Raspberry Pi (načtena 9. 11. 2026) je se zdrojem 3 A start z USB ve výchozím stavu vypnutý a zařízení USB dostanou jen 600 mA; doporučený je zdroj 27 W. Test hlídá návod `docs/self-host/NAVOD-RASPBERRY-TAILSCALE.md`.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_NAVOD` (ř. 14): cesta k `docs/self-host/NAVOD-RASPBERRY-TAILSCALE.md`.

<a id="symbol-15e79dee8fb0aada"></a>

### `_text`

`SYMBOL-15e79dee8fb0aada` · zdrojové řádky 17–18 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _text() -> str:
```

**Účel:** Přečte návod pro Raspberry Pi.

**Vstupy a předpoklady:** `_NAVOD`.

**Výstup:** Text (UTF-8).

**Postup a rozhodování:** `read_text`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Chybějící soubor vyvolá `FileNotFoundError` (bez přeskočení).

**Volající a návaznosti:** Volají ji `test_neslibuje_pi5_usb_boot_rovnou_2026_11_09`, `test_pi5_zdroj_27w_a_600ma_2026_11_09`, `test_pi4_pi5_oznaceno_neovereno_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `64f70c0a3` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 17–18 (spojených znakem LF, bez dekorátorů): `34ef9d9289cb6a964f5698414ba509ac746c2fcadee979ccb44426b2da46bed5`.

<a id="symbol-a34a58cb0ee5f69d"></a>

### `test_neslibuje_pi5_usb_boot_rovnou_2026_11_09`

`SYMBOL-a34a58cb0ee5f69d` · zdrojové řádky 21–22 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_neslibuje_pi5_usb_boot_rovnou_2026_11_09():
```

**Účel:** Hlídá, že návod už neobsahuje původní slib startu z USB nebo NVMe „rovnou“.

**Vstupy a předpoklady:** `_text`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Původní věta o Pi 5 a novějším Pi 4 nesmí být v textu.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Hlídá jen přesné původní znění.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `64f70c0a3` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 21–22 (spojených znakem LF, bez dekorátorů): `b2300baf08750370ec0b3aabe7b83edee948f4f6a6aa6c4ee01f179bb25e37ca`.

<a id="symbol-90d8da654e2bebda"></a>

### `test_pi5_zdroj_27w_a_600ma_2026_11_09`

`SYMBOL-90d8da654e2bebda` · zdrojové řádky 25–29 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_pi5_zdroj_27w_a_600ma_2026_11_09():
```

**Účel:** Hlídá, že návod uvádí zdroj 27 W, omezení 600 mA a nastavení proudu USB.

**Vstupy a předpoklady:** `_text`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text obsahuje „27W“, „600 mA“ a `usb_max_current_enable=1`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Kontrola podřetězců.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `64f70c0a3` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 25–29 (spojených znakem LF, bez dekorátorů): `dbccbdb8c105e42853374af58046e08f1a082e19f503234c8560bebae41654c9`.

<a id="symbol-3762e5a49ed0ec82"></a>

### `test_pi4_pi5_oznaceno_neovereno_2026_11_09`

`SYMBOL-3762e5a49ed0ec82` · zdrojové řádky 32–37 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_pi4_pi5_oznaceno_neovereno_2026_11_09():
```

**Účel:** Hlídá, že oddíl o spouštění ze SSD je označen jako neověřený a odkazuje na oficiální dokumentaci.

**Vstupy a předpoklady:** `_text`; oddíl od „Spouštění ze SSD“ po další číslovaný nadpis.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Oddíl obsahuje značku přesýpacích hodin, „neověřeno“ a odkaz na dokumentaci na webu Raspberry Pi.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Chybějící kotva oddílu vyvolá `ValueError`.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `64f70c0a3` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 32–37 (spojených znakem LF, bez dekorátorů): `124add81e6289753b6e215316cbb900bd7573a7dfefddbf92d0d013b82413d81`.

## `deploy/tests/test_run9_w_briefy_web_2026_11_09.py`

Modul je jedna ze sedmi stejných šablon RUN9 (9. 11. 2026); liší se jen docstringem, cestou `_NAVOD` a seznamem `_KLICOVE`. Hlídá, že dokument existuje, splňuje pravidla veřejných textů (věta o aplikaci ve vývoji, žádné zakázané fráze, jen kontaktní adresa projektu, žádné jméno uživatele Windows), že odkazované obrázky existují a že text obsahuje klíčové výrazy. RUN9-W a RUN9-WEB-HA: briefy pro web (kostry, přejmenování karty Home Assistant, ilustrace). Modelová situace: web slibuje integraci Home Assistantu nebo obnovu serveru na nový stroj, která nebyla vyzkoušena.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_REPO` (ř. 15): kořen repozitáře (dvě úrovně nad `deploy/tests/`).
- `_NAVOD` (ř. 16): cesta ke kontrolovanému dokumentu `docs/navody/BRIEF-WEB-RUN9-2026-11-09.md`.
- `_ZAKAZANA` (ř. 17): tři zakázané fráze veřejných textů (malými písmeny, hledají se jako podřetězce).
- `_KLICOVE` (ř. 18): seznam řetězců, které dokument musí obsahovat: „čeká na výsledek zkoušky RUN9-OBNOVA“ se značkou přesýpacích hodin na začátku, „Syai bez cloudu“, „oficiální aplikace“, odkazy `NAVOD-RESENI-POTIZI.md` a `NAVOD-DOHLED-PRUVODCE.md` a název karty „Upozornění dohledu přes webhook (volitelné)“.

<a id="symbol-0a09ecbe351274eb"></a>

### `_text`

`SYMBOL-0a09ecbe351274eb` · zdrojové řádky 21–23 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _text() -> str:
```

**Účel:** Načte kontrolovaný dokument `docs/navody/BRIEF-WEB-RUN9-2026-11-09.md`.

**Vstupy a předpoklady:** Soubor `_NAVOD` v repozitáři.

**Výstup:** Text dokumentu (UTF-8).

**Postup a rozhodování:** Nejdřív `assert _NAVOD.is_file()` s hláškou `chybi …`, pak `read_text`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Chybějící dokument shodí test přes `AssertionError` (nepřeskočí se).

**Volající a návaznosti:** Volají ji `test_pravidla_verejnych_textu_2026_11_09`, `test_obrazky_existuji_2026_11_09`, `test_klicove_veci_2026_11_09`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `dfb9fd887` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 21–23 (spojených znakem LF, bez dekorátorů): `63c2aa009efefa3d83bc93fe282e52d81d46f37f2327fd97f103f06111be4b4e`.

<a id="symbol-af3ef4e0575612e3"></a>

### `test_pravidla_verejnych_textu_2026_11_09`

`SYMBOL-af3ef4e0575612e3` · zdrojové řádky 26–32 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_pravidla_verejnych_textu_2026_11_09():
```

**Účel:** Hlídá pravidla veřejných textů v dokumentu `docs/navody/BRIEF-WEB-RUN9-2026-11-09.md`.

**Vstupy a předpoklady:** Text z `_text`; `_ZAKAZANA`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text musí obsahovat věty „aplikace ve vývoji“ a „na vlastní odpovědnost“. V textu malými písmeny nesmí být žádná zakázaná fráze. Všechny e-mailové adresy (bez koncové tečky) kromě kontaktní adresy projektu tvoří prázdnou množinu. Text malými písmeny nesmí obsahovat cestu k profilu uživatele (`/users/` nebo písmeno disku), kromě proměnných začínajících `%` nebo `<`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Vzor cesty k profilu uživatele Windows má znakovou třídu `[\/]`, která v regulárním výrazu znamená jen dopředné lomítko; cestu se zpětnými lomítky proto nezachytí, na rozdíl od testů RUN9b, které mají `[\\/]` (FIND-D3-2701). Kontakt a zakázané fráze se hledají jen jako podřetězce.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `dfb9fd887` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 26–32 (spojených znakem LF, bez dekorátorů): `0c66bf97af76e892d4c42c70e34c994c89f5d3b41256fbd92d2c8d7f557136a4`.

<a id="symbol-b4cc3a77d0470746"></a>

### `test_obrazky_existuji_2026_11_09`

`SYMBOL-b4cc3a77d0470746` · zdrojové řádky 35–38 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_obrazky_existuji_2026_11_09():
```

**Účel:** Hlídá, že všechny obrázky odkazované z dokumentu existují.

**Vstupy a předpoklady:** Text z `_text`; složka dokumentu.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro každý odkaz na obrázek ve tvaru Markdownu `![…](cesta)` ověří, že cesta relativně ke složce `_NAVOD` je soubor.

**Vedlejší účinky:** Jen čtení souborového systému.

**Chyby a meze:** Obrázky vložené značkou HTML nekontroluje. Odkaz s kotvou nebo absolutní adresou by selhal, protože se bere doslova jako cesta.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `dfb9fd887` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 35–38 (spojených znakem LF, bez dekorátorů): `5128f888e7594cedef7c22535f4dbbbce54fa3b84a7973587ce06550ff1baffc`.

<a id="symbol-077ede7392b43f3d"></a>

### `test_klicove_veci_2026_11_09`

`SYMBOL-077ede7392b43f3d` · zdrojové řádky 41–44 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_klicove_veci_2026_11_09():
```

**Účel:** Hlídá, že dokument říká klíčové věci tématu.

**Vstupy a předpoklady:** Text z `_text`; `_KLICOVE`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Sestaví seznam řetězců z `_KLICOVE`, které v textu nejsou (podřetězec, rozlišuje velikost písmen); seznam musí být prázdný a při selhání se vypíše.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Kontroluje jen přítomnost řetězců, ne jejich souvislost ani správnost obsahu.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `dfb9fd887` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 41–44 (spojených znakem LF, bez dekorátorů): `baf97d27f1950631383fa992c004640d0f9b73567f9ca7a868b2df68254c4b46`.

## `deploy/tests/test_run9b_kolo5_podklady_web_2026_11_10.py`

RUN9b kolo 5 (10. 11. 2026): podklady pro web k sedmi novým návodům pro začátečníky (`docs/navody/<téma>/PODKLAD-PRO-WEB.md`). Modelová situace: web převezme podklad a na veřejnou stránku se dostane zakázaná fráze, cizí e-mail nebo cesta se jménem uživatele Windows, nebo podklad chybí a web si fakta domyslí. Testy hlídají pravidla veřejných textů, seznam snímků pro majitele, revizi podle zadání webu a existenci odkazovaných souborů.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_REPO` (ř. 16): kořen repozitáře.
- `_TEMATA` (ř. 17): sedm témat podkladů: nový telefon, kontrola serveru, výpadek a restart, bezpečnost, aktualizace hodinek, ukončení a FAQ.
- `_VLASTNI_KOPIE` (ř. 19): `deploy/docker-compose.yml` a `deploy/nginx.conf`, které si provozovatel vyrobí ze vzoru a v repozitáři nejsou.
- `_ZAKAZANA` (ř. 20): tři zakázané fráze veřejných textů.
- `_INTERNI` (ř. 40): interní skripty, serverová cesta a runbooky autora, které podklad nesmí zmínit.

<a id="symbol-ab6bec7f9da62772"></a>

### `_text`

`SYMBOL-ab6bec7f9da62772` · zdrojové řádky 23–26 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _text(tema: str) -> str:
```

**Účel:** Načte podklad pro web daného tématu.

**Vstupy a předpoklady:** `tema`; soubor `docs/navody/<tema>/PODKLAD-PRO-WEB.md`.

**Výstup:** Text (UTF-8).

**Postup a rozhodování:** `assert cesta.is_file()` s hláškou `chybi …`, pak `read_text`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Chybějící podklad shodí test (bez přeskočení).

**Volající a návaznosti:** Volají ji `test_pravidla_verejnych_textu_2026_11_10`, `test_revize_zadani_webu_2026_11_10`, `test_faq_10_az_20_otazek_2026_11_10`, `test_nove_funkce_od_verze_2026_11_10`, `test_health_neukazuje_verzi_2026_11_10`, `test_odkazy_na_soubory_existuji_2026_11_10`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `d1859c48d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 23–26 (spojených znakem LF, bez dekorátorů): `fae2d8dd8cc990b134a9e283f39d022ed86c7bbb02834c9bfa499f30ca03e397`.

<a id="symbol-19cb499c0b7a0fbd"></a>

### `test_pravidla_verejnych_textu_2026_11_10`

`SYMBOL-19cb499c0b7a0fbd` · zdrojové řádky 30–37 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 29).

```python
def test_pravidla_verejnych_textu_2026_11_10(tema):
```

**Účel:** Hlídá pravidla veřejných textů u všech sedmi podkladů.

**Vstupy a předpoklady:** `tema` z `_TEMATA`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Obě věty o aplikaci ve vývoji, žádná zakázaná fráze, žádné e-maily mimo kontaktní adresu projektu, žádná cesta k profilu uživatele (vzor `[\\/]` zachytí obě lomítka) a nadpis „📸 Snímky pro majitele“.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Kontrola podřetězců a regulárních výrazů.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); parametry `tema` z dekorátoru.

**Životní cyklus:** 7 případů parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `d1859c48d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 30–37 (spojených znakem LF, bez dekorátorů): `9deaeaad52ea286598ba65165faa55fdabd5d010ba23bcac6bde9014226bf56a`.

<a id="symbol-ec64ab53565f67fe"></a>

### `test_revize_zadani_webu_2026_11_10`

`SYMBOL-ec64ab53565f67fe` · zdrojové řádky 44–50 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 43).

```python
def test_revize_zadani_webu_2026_11_10(tema):
```

**Účel:** Hlídá revizi podle zadání webu: kde se pracuje, žádné interní skripty a kódy snímků nekolidují se značením nálezů auditora.

**Vstupy a předpoklady:** `tema` z `_TEMATA`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text obsahuje „Kde se pracuje“, žádný řetězec z `_INTERNI` a žádný řádek tabulky začínající `| VR-` a číslicí.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Kontrola podřetězců.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); parametry `tema` z dekorátoru.

**Životní cyklus:** 7 případů parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `5b5cb8753` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 44–50 (spojených znakem LF, bez dekorátorů): `db7ae8b2825b2570695a6ca3cf0234f784e89bff4aff781a9e212daaaf65fe94`.

<a id="symbol-014d346fd3df8cbd"></a>

### `test_faq_10_az_20_otazek_2026_11_10`

`SYMBOL-014d346fd3df8cbd` · zdrojové řádky 53–56 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_faq_10_az_20_otazek_2026_11_10():
```

**Účel:** Hlídá, že FAQ má 10 až 20 souvisle číslovaných otázek.

**Vstupy a předpoklady:** Podklad `faq`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Najde řádky tabulky začínající číslem; jejich počet je 10 až 20 a čísla jdou 1, 2, … bez mezer.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Otázky mimo tabulku nepočítá.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `5b5cb8753` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 53–56 (spojených znakem LF, bez dekorátorů): `d423ddd102b57c626824da9be7b9ca5944bda435b825a9906b18b00edad78ad3`.

<a id="symbol-cd380335584afd4f"></a>

### `test_nove_funkce_od_verze_2026_11_10`

`SYMBOL-cd380335584afd4f` · zdrojové řádky 60–64 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 59).

```python
def test_nove_funkce_od_verze_2026_11_10(tema):
```

**Účel:** Hlídá, že tři podklady uvádějí nové funkce RUN9b s verzí.

**Vstupy a předpoklady:** Témata nový telefon, bezpečnost a FAQ.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text obsahuje „1.55.0“, „APK 1.45.0“, „Mám kód“, „Nahlásit problém“, „60 min“ a „GitHub“ (kontrola nové verze).

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Kontrola podřetězců.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); parametry `tema` z dekorátoru.

**Životní cyklus:** 3 případy parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `5b5cb8753` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 60–64 (spojených znakem LF, bez dekorátorů): `efa695e5f02d215668f69d12bcbf9898e1b3b082daf2b8f7b831fc6e7ec13c2e`.

<a id="symbol-376692659becd8b2"></a>

### `test_health_neukazuje_verzi_2026_11_10`

`SYMBOL-376692659becd8b2` · zdrojové řádky 67–69 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_health_neukazuje_verzi_2026_11_10():
```

**Účel:** Hlídá, že podklad kontroly serveru netvrdí, že verzi ukáže `/api/health` (backend tam má verzi záměrně vždy 1.0.0).

**Vstupy a předpoklady:** Podklad `kontrola-serveru`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Text neobsahuje přesnou větu, že verzi ukáže `/api/health`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Hlídá jen jedno znění.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `5b5cb8753` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 67–69 (spojených znakem LF, bez dekorátorů): `fc11422f346f4d6e8d3b0b0265789ed140aa43b789c15860b69a0da8ae33f6ec`.

<a id="symbol-29ca2195653d1109"></a>

### `test_odkazy_na_soubory_existuji_2026_11_10`

`SYMBOL-29ca2195653d1109` · zdrojové řádky 73–79 · stav **NEPROVEDENO** · nová deterministická identita.

Dekorátory: `pytest.mark.parametrize` (ř. 72).

```python
def test_odkazy_na_soubory_existuji_2026_11_10(tema):
```

**Účel:** Hlídá, že soubory repozitáře zmíněné v podkladech existují.

**Vstupy a předpoklady:** `tema` z `_TEMATA`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Najde cesty ve zpětných apostrofech začínající `docs/`, `deploy/`, `backend/`, `mobile/` nebo `public-root/` s příponami md, py, sh, yml, xml, arb, dart a png; kromě `_VLASTNI_KOPIE` musí každá být soubor.

**Vedlejší účinky:** Jen čtení souborového systému.

**Chyby a meze:** Cesty mimo zpětné apostrofy a jiné přípony nekontroluje.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`); parametry `tema` z dekorátoru.

**Životní cyklus:** 7 případů parametrizace. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `d1859c48d` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 73–79 (spojených znakem LF, bez dekorátorů): `d1431deedd0c3c462784743b85f5f62ecf1ab0d5de3b4464b11364422f1767db`.

## `deploy/tests/test_run9b_n_report_lekar_a_varianty_2026_11_10.py`

RUN9b N (10. 11. 2026): report pro lékaře podle varianty připojení a podklady webu pro varianty C, D a E. Modelová situace: web slíbí, že lékař odkaz otevře vždy (u Tailscale ne), nebo že aplikace vyrobí PDF (nevyrobí, stránka PDF je jen návod na tisk), nebo do podkladu pronikne zakázaná fráze či cizí e-mail. Ve veřejném souboru zůstal test kapitoly 09 návodu aplikace; testy čtyř podkladů webu a hlavní tabulky variant jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód.

**Deklarace modulu** (bez samostatné identity, seskupeně podle D8):

- `_REPO` (ř. 14): kořen repozitáře.
- `_ZAKAZANA` (ř. 17): tři zakázané fráze veřejných textů.
- `_INTERNI` (ř. 18–19): interní skripty, serverová cesta, runbooky autora a `restore.sh`.
- `_KAPITOLA` (ř. 20): `docs/navody/aplikace/kapitoly/09-statistiky-a-report.md`.

<a id="symbol-f9156aeb2bfca767"></a>

### `_text`

**ID:** `SYMBOL-f9156aeb2bfca767` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `deploy/tests/test_run9b_n_report_lekar_a_varianty_2026_11_10.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-bc8f100f5fa1c0ee"></a>

### `_pravidla`

`SYMBOL-bc8f100f5fa1c0ee` · zdrojové řádky 23–28 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _pravidla(text: str) -> None:
```

**Účel:** Společná kontrola pravidel veřejných textů.

**Vstupy a předpoklady:** Text.

**Výstup:** None; při porušení `AssertionError`.

**Postup a rozhodování:** Žádná zakázaná fráze, e-mailové adresy nejvýš kontaktní adresa projektu, žádná cesta k profilu uživatele (obě lomítka) a žádný řetězec z `_INTERNI`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Věty o aplikaci ve vývoji nekontroluje (to dělá volající test).

**Volající a návaznosti:** Ve veřejném souboru ji volá `test_kapitola_09_ma_tabulku_a_pdf_pres_prohlizec_2026_11_10`; druhý volající test je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `4a4494838` (git blame). Je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, i revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 23–28 (spojených znakem LF, bez dekorátorů): `613e412f4214f845a28bf2c64fb7debbf1c3bd52b27566da7caf41dbbec839c1`.

<a id="symbol-fdcee29b4b2712c5"></a>

### `test_pravidla_verejnych_textu_2026_11_10`

**ID:** `SYMBOL-fdcee29b4b2712c5` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `deploy/tests/test_run9b_n_report_lekar_a_varianty_2026_11_10.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-c642037887de7be3"></a>

### `test_odkazy_na_soubory_existuji_2026_11_10`

**ID:** `SYMBOL-c642037887de7be3` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `deploy/tests/test_run9b_n_report_lekar_a_varianty_2026_11_10.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-adf973aec0182901"></a>

### `test_varianty_c_d_e_priznavaji_nezkouseno_2026_11_10`

**ID:** `SYMBOL-adf973aec0182901` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `deploy/tests/test_run9b_n_report_lekar_a_varianty_2026_11_10.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-de90957f0b405356"></a>

### `test_hlavni_tabulka_varianta_x_odkaz_pro_lekare_2026_11_10`

**ID:** `SYMBOL-de90957f0b405356` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `deploy/tests/test_run9b_n_report_lekar_a_varianty_2026_11_10.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-f73888fee5627787"></a>

### `test_verdikt_pdf_neslibuje_vlastni_pdf_2026_11_10`

**ID:** `SYMBOL-f73888fee5627787` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `deploy/tests/test_run9b_n_report_lekar_a_varianty_2026_11_10.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-d89bec98c9e0aada"></a>

### `test_kapitola_09_ma_tabulku_a_pdf_pres_prohlizec_2026_11_10`

`SYMBOL-d89bec98c9e0aada` · zdrojové řádky 31–39 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_kapitola_09_ma_tabulku_a_pdf_pres_prohlizec_2026_11_10():
```

**Účel:** Hlídá kapitolu 09 návodu aplikace o reportu.

**Vstupy a předpoklady:** `_KAPITOLA`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** `_pravidla` a text obsahuje „Otevře lékař odkaz?“, „Lékař se k odkazu nejspíš nedostane“, „Uložit jako PDF“, „verze 1.45.0“ (od `59f6a6623`, podle dřívějšího štítku s verzí 1.45.0 z `aa6d02044`; dřív „APK 1.45.0“) a značky všech pěti variant tučně.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Chybějící kapitola vyvolá `FileNotFoundError` (bez přeskočení).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD `2e686dc1d` pocházejí z commitů `4a4494838` a `59f6a6623` (git blame). První je předkem revize `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026, druhý ne; oba jsou předky revize `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 31–39 (spojených znakem LF, bez dekorátorů): `bf723208631205fd59ebf5b3a0371d22c0591eb279bf85b1a21882ce326f2fe4`. Předchozí otisk řádků 79–86: `cfa20735f67cd9616781fe821411ab89daead3bbb5a7bf41058b92deede73b7c`.
