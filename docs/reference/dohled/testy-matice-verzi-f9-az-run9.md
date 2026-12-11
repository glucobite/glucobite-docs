# Testy matice verzí dohledu F9 až RUN9 (`admin-dashboard/tests`)

Tato stránka popisuje 65 definic z dvanácti testových modulů matice verzí dohledu, které vznikly s vydáními od F9 (23. 10. 2026) po RUN9 (10. 11. 2026). Každé vydání přidalo do `app/versions.py` řádky nové APK, backendu, případně widgetu a zvýšilo verzi dohledu; jeho testový modul hlídá, že nové řádky existují, mají správný verdikt a poznámka popisuje novinky, a že předchozí verze zůstaly vedené jako starší funkční. Starší moduly matice popisuje [Reference verzí](verze.md) a stránka testů starších matic.

[Reference](../README.md) · [Reference stránky Systém](system-stranka.md) · [Reference verzí](verze.md) · **Testy matice verzí F9 až RUN9** · [Testy bez údajů majitele a vykání](testy-bez-udaju-majitele-a-vykani.md) · [Testy stavů, popisků a kontroly verze serveru](testy-stavu-popisku-a-verze-serveru.md)

## Původ a způsob čtení

Celý zdroj souborů byl přečten ve stavu HEAD `bee0ab97b`.

| Soubor | Řádků | Definic | SHA-256 (po převodu konců řádků na LF) | Přibyl commitem |
|---|---|---|---|---|
| `admin-dashboard/tests/test_f9_matice_2026_10_23.py` | 125 | 10 | `ac3cae2f9aee5678957bec2ae2d9fa1d965c32a343fcfa067cf4d77c9ceb37cc` | `dab5e0526` |
| `admin-dashboard/tests/test_f9s_matice_2026_10_25.py` | 53 | 5 | `808b5527fa5de3d9b6083b841f1ed41c3170395c893d8babca6da27249935e88` | `a314d2994` |
| `admin-dashboard/tests/test_model_a_rollback_matice_2026_10_26.py` | 41 | 4 | `7daa8c4a0d57088c3d3a22a133b574c8dd328ad3ba757c550d55b7ba5973acdb` | `285a061a8` |
| `admin-dashboard/tests/test_vlna_syai_r1_server_matice_2026_10_27.py` | 71 | 6 | `7eda392dab7b02ac26319d26c55dc1b680d895b927b19747226f0b087c3b234f` | `40efb8610` |
| `admin-dashboard/tests/test_run_po_vlne_matice_2026_10_28.py` | 53 | 5 | `24424b660f6f9bbad683f61d377d58842226aa6a09deb69cf3603a22f2152dee` | `a5e0f632c` |
| `admin-dashboard/tests/test_run2b_matice_2026_10_29.py` | 56 | 5 | `744e0b8916cf55770c7e15a1e89c0be198f2842dac589cf9fbee0f11fc8fe3a5` | `d9b3a899d` |
| `admin-dashboard/tests/test_run3_matice_2026_10_29.py` | 56 | 5 | `4d43ad647549559cee6d7b3544c325090babd32c198747d000cbc6b2cb09de56` | `24e26b967` |
| `admin-dashboard/tests/test_run4_matice_2026_10_30.py` | 56 | 5 | `6b38a97369659ba677b384ff03926413c08e21cb3cf42777efd8e451356d53e8` | `394e4106b` |
| `admin-dashboard/tests/test_run5_matice_2026_10_31.py` | 57 | 5 | `ce74735961ef77b1a3d6368577fe828b8ee84a5fa3cba35132d38f9b241a19bb` | `d16c3fc78` |
| `admin-dashboard/tests/test_run6_matice_2026_11_03.py` | 59 | 5 | `47bfa6023fea5f30b44f15f7a5386a3d6534341b82a936d1f2b1bc3767e818a9` | `71063d64b` |
| `admin-dashboard/tests/test_run8_matice_2026_11_05.py` | 61 | 5 | `2605e8ef688c9439154f83f3e39f56ee25c2084488d8088103d31d4fac9bb781` | `953ed8ec6` |
| `admin-dashboard/tests/test_run9_matice_2026_11_10.py` | 62 | 5 | `24b28cefb884827f9a176dd4ba2deef56ffb493c2b3517d92ac18972ca9d74d4` | `121d07c4e` |

Řádky všech definic pocházejí z commitů `121d07c4e`, `24e26b967`, `285a061a8`, `394e4106b`, `40efb8610`, `4e729f7af`, `66bbe7c16`, `71063d64b`, `953ed8ec6`, `a314d2994`, `a5e0f632c`, `be4222102`, `d16c3fc78`, `d9b3a899d`, `dab5e0526` (git blame). Všechny jsou předky revize `d240ba394`, ze které projekt podle evidence nasadil dohled 1.17.17 a backend 1.55.1. Testy ale nejsou součástí obrazu dohledu (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`), takže nasazení o nich nic nedokládá.

Hranice definic určila syntaktická analýza textu blobu (`ast.parse`); nic se neimportovalo ani nevykonalo. Definicí se rozumí funkce, třída, metoda i vnořená funkce nebo třída. Konstanty modulu jsou popsané seskupeně u souboru (D8) a anonymní funkce v kartě definice, ve které leží (N3E-03). **Žádný zde popsaný test ani pomocník nebyl vykonán (NOT_EXECUTED).** Hodnoty otisků, adresy, porty, zkušební domény, e-maily ani jména z testů se na stránce neuvádějí.

## Přehled definic

**`admin-dashboard/tests/test_f9_matice_2026_10_23.py`**

- [`_v`](#symbol-27e2a51e83190bc5) — Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.
- [`test_apk_1_35_0_je_aktualni_2026_10_23`](#symbol-afe213cd5e0e0ca4) — Hlídá řádek APK `1.35.0` z vydání F9 „darování dat“ (23. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.35.0` a poznámka řádku popisuje novinky vydání.
- [`test_apk_1_34_0_starsi_chybi_f9_2026_10_23`](#symbol-c4eab7a754f308aa) — Hlídá, že předchozí APK `1.34.0` je po vydání F9 „darování dat“ (23. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.
- [`test_backend_1_46_0_2026_10_23`](#symbol-761cedad6cbba008) — Hlídá řádek backendu `1.46.0` z vydání F9 „darování dat“ (23. 10. 2026) a to, že backendy `1.45.0`, `1.44.0`, `1.43.0` zůstávají funkční (`ok`).
- [`test_dohled_1_17_4_2026_10_23`](#symbol-0afce75b69902054) — Hlídá, že vlastní verze dohledu je aspoň ta z vydání F9 „darování dat“ (23. 10. 2026).
- [`test_widget_1_30_0_je_aktualni_2026_10_23`](#symbol-b07dbc41687725da) — Hlídá řádek widgetu `1.30.0` (bolus, GB DATA a ciferník GlucoBite Face) jako funkční verzi a aspoň tak novou aktuální verzi widgetu. Vydání F9 „darování dat“ (23. 10. 2026).
- [`test_widget_1_29_1_starsi_chybi_bolus_2026_10_23`](#symbol-e703006582e62015) — Hlídá, že widget `1.29.1` je vedený jako starší funkční (`older_ok`, ne známá závada) s poznámkou, co mu chybí oproti `1.30.0`. Vydání F9 „darování dat“ (23. 10. 2026).
- [`test_widget_1_29_0_starsi_chybi_pojistky_2026_10_23`](#symbol-396b084d6e0e38a0) — Hlídá, že widget `1.29.0` je starší funkční (`older_ok`) s poznámkou o chybějících pojistkách a že jeho verdikt nedostane ikonu ✅. Vydání F9 „darování dat“ (23. 10. 2026).
- [`test_widget_1_28_1_starsi_chybi_gb_data_2026_10_23`](#symbol-0af71cc0f140bde2) — Hlídá, že widget `1.28.1` je starší funkční (`older_ok`) s poznámkou, že mu chybí GB DATA a ciferník. Vydání F9 „darování dat“ (23. 10. 2026).
- [`test_widget_oom_verdikty_1_26_a_1_27_beze_zmeny_2026_10_23`](#symbol-082482572df97c7c) — Hlídá, že widgety `1.26.0`, `1.27.0` a `1.28.0` zůstávají ve známé závadě (OOM) beze změny. Vydání F9 „darování dat“ (23. 10. 2026).

**`admin-dashboard/tests/test_f9s_matice_2026_10_25.py`**

- [`_v`](#symbol-d3e9039a472fe2bc) — Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.
- [`test_apk_1_36_0_je_aktualni_2026_10_25`](#symbol-cd8ab61d05c33548) — Hlídá řádek APK `1.36.0` z vydání F9-S „přijímací schránka“ (25. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.36.0` a poznámka řádku popisuje novinky vydání.
- [`test_apk_1_35_0_starsi_chybi_schranka_2026_10_25`](#symbol-a9ae355b05fc080e) — Hlídá, že předchozí APK `1.35.0` je po vydání F9-S „přijímací schránka“ (25. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.
- [`test_backend_1_47_0_2026_10_25`](#symbol-69f982ef2cc4ce64) — Hlídá řádek backendu `1.47.0` z vydání F9-S „přijímací schránka“ (25. 10. 2026) a to, že předchozí backend `1.46.0` zůstává funkční (`ok`).
- [`test_dohled_1_17_5_2026_10_25`](#symbol-cc18494f19d476a9) — Hlídá, že vlastní verze dohledu je aspoň ta z vydání F9-S „přijímací schránka“ (25. 10. 2026).

**`admin-dashboard/tests/test_model_a_rollback_matice_2026_10_26.py`**

- [`_v`](#symbol-3e9b5777b5694f9a) — Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.
- [`test_backend_1_47_1_jen_pojistka_shadow_2026_10_26`](#symbol-c5808a93ba96e14e) — Hlídá řádek backendu `1.47.1` z vydání #17 oprava falešného rollbacku Model A shadow (26. 10. 2026) a to, že předchozí backend `1.47.0` zůstává funkční (`ok`).
- [`test_widget_1_30_1_je_aktualni_2026_10_26`](#symbol-00139e05b0059e72) — Hlídá řádek widgetu `1.30.1` (opravné vydání pro vívoactive 6) jako funkční verzi a to, že `1.30.0` zůstává funkční. Vydání #17 oprava falešného rollbacku Model A shadow (26. 10. 2026).
- [`test_dohled_1_17_6_2026_10_26`](#symbol-32d5eed067017f05) — Hlídá, že vlastní verze dohledu je aspoň ta z vydání #17 oprava falešného rollbacku Model A shadow (26. 10. 2026).

**`admin-dashboard/tests/test_vlna_syai_r1_server_matice_2026_10_27.py`**

- [`_v`](#symbol-dbed758f4cf02fd1) — Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.
- [`test_apk_1_37_0_je_aktualni_a_chce_backend_1_48_0_2026_10_27`](#symbol-fb5e65443d026cbd) — Hlídá řádek APK `1.37.0` z vydání vlna „Syai + R1 + Tvůj server“ (27. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.37.0` a poznámka řádku popisuje novinky vydání.
- [`test_apk_1_36_0_starsi_chybi_vlna_2026_10_27`](#symbol-f9dc628132406bd2) — Hlídá, že předchozí APK `1.36.0` je po vydání vlna „Syai + R1 + Tvůj server“ (27. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.
- [`test_backend_1_48_0_syai_a_moduly_bez_migrace_2026_10_27`](#symbol-4d37664c548084b5) — Hlídá řádek backendu `1.48.0` z vydání vlna „Syai + R1 + Tvůj server“ (27. 10. 2026) a to, že předchozí backend `1.47.1` zůstává funkční (`ok`).
- [`test_widget_1_31_0_a_1_30_1_zustava_2026_10_27`](#symbol-a4aa48933b044566) — Hlídá řádek widgetu `1.31.0` (adresa serveru z konfigurace) jako funkční verzi a to, že `1.30.1` s pevnou adresou zůstává funkční. Vydání vlna „Syai + R1 + Tvůj server“ (27. 10. 2026).
- [`test_dohled_1_17_7_2026_10_27`](#symbol-3ff2d99c01775acf) — Hlídá, že vlastní verze dohledu je aspoň ta z vydání vlna „Syai + R1 + Tvůj server“ (27. 10. 2026).

**`admin-dashboard/tests/test_run_po_vlne_matice_2026_10_28.py`**

- [`_v`](#symbol-74ef9a1b4f80cc2b) — Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.
- [`test_apk_1_38_0_je_aktualni_a_push_syai_chce_backend_1_49_0_2026_10_28`](#symbol-2c8bd1e588424691) — Hlídá řádek APK `1.38.0` z vydání run po vlně (28. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.38.0` a poznámka řádku popisuje novinky vydání.
- [`test_apk_1_37_0_starsi_chybi_run_po_vlne_2026_10_28`](#symbol-9c69e7f1d84e6632) — Hlídá, že předchozí APK `1.37.0` je po vydání run po vlně (28. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.
- [`test_backend_1_49_0_cgm_syai_bez_migrace_2026_10_28`](#symbol-bc1b923f9a07cb28) — Hlídá řádek backendu `1.49.0` z vydání run po vlně (28. 10. 2026) a to, že předchozí backend `1.48.0` zůstává funkční (`ok`).
- [`test_dohled_1_17_8_2026_10_28`](#symbol-f6b8fea224f135a2) — Hlídá, že vlastní verze dohledu je aspoň ta z vydání run po vlně (28. 10. 2026).

**`admin-dashboard/tests/test_run2b_matice_2026_10_29.py`**

- [`_v`](#symbol-95ddde623e987fc7) — Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.
- [`test_apk_1_39_0_je_aktualni_a_pozvanky_chteji_backend_1_50_0_2026_10_29`](#symbol-ce594b6d6129691e) — Hlídá řádek APK `1.39.0` z vydání Run2b (29. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.39.0` a poznámka řádku popisuje novinky vydání.
- [`test_apk_1_38_0_starsi_chybi_run2b_2026_10_29`](#symbol-00d792972a5a2a28) — Hlídá, že předchozí APK `1.38.0` je po vydání Run2b (29. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.
- [`test_backend_1_50_0_pozvanky_migrace_0107_2026_10_29`](#symbol-8e0c089bcdf90afd) — Hlídá řádek backendu `1.50.0` z vydání Run2b (29. 10. 2026) a to, že předchozí backend `1.49.0` zůstává funkční (`ok`).
- [`test_dohled_1_17_9_2026_10_29`](#symbol-978a860d74b62ad8) — Hlídá, že vlastní verze dohledu je aspoň ta z vydání Run2b (29. 10. 2026).

**`admin-dashboard/tests/test_run3_matice_2026_10_29.py`**

- [`_v`](#symbol-2afc93fd0949b3a2) — Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.
- [`test_apk_1_40_0_je_aktualni_k_run_1_beze_zmeny_vypoctu_2026_10_29`](#symbol-a9e0a0ca9d2fa3f5) — Hlídá řádek APK `1.40.0` z vydání Run3 (29. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.40.0` a poznámka řádku popisuje novinky vydání.
- [`test_apk_1_39_0_starsi_chybi_run3_2026_10_29`](#symbol-cfbebeb3bf7f67ff) — Hlídá, že předchozí APK `1.39.0` je po vydání Run3 (29. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.
- [`test_backend_1_51_0_bez_migrace_env_pred_nasazenim_2026_10_29`](#symbol-5ff3bbb04dbd9b8d) — Hlídá řádek backendu `1.51.0` z vydání Run3 (29. 10. 2026) a to, že předchozí backend `1.50.0` zůstává funkční (`ok`).
- [`test_dohled_1_17_10_2026_10_29`](#symbol-1563b96324647752) — Hlídá, že vlastní verze dohledu je aspoň ta z vydání Run3 (29. 10. 2026).

**`admin-dashboard/tests/test_run4_matice_2026_10_30.py`**

- [`_v`](#symbol-f9bcc4996bcf8e6e) — Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.
- [`test_apk_1_41_0_je_aktualni_ns_1_beze_zmeny_vypoctu_2026_10_30`](#symbol-c6a347c6ab44664b) — Hlídá řádek APK `1.41.0` z vydání Run4 (30. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.41.0` a poznámka řádku popisuje novinky vydání.
- [`test_apk_1_40_0_starsi_chybi_ns_1_2026_10_30`](#symbol-3f5dd51632c19f1d) — Hlídá, že předchozí APK `1.40.0` je po vydání Run4 (30. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.
- [`test_backend_1_52_0_bez_migrace_bez_env_2026_10_30`](#symbol-078e289974364a9e) — Hlídá řádek backendu `1.52.0` z vydání Run4 (30. 10. 2026) a to, že předchozí backend `1.51.0` zůstává funkční (`ok`).
- [`test_dohled_1_17_11_2026_10_30`](#symbol-043ba290aa00c670) — Hlídá, že vlastní verze dohledu je aspoň ta z vydání Run4 (30. 10. 2026).

**`admin-dashboard/tests/test_run5_matice_2026_10_31.py`**

- [`_v`](#symbol-6860173c3fd7850d) — Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.
- [`test_apk_1_42_0_je_aktualni_beze_zmeny_vypoctu_2026_10_31`](#symbol-4d0549f92df822a2) — Hlídá řádek APK `1.42.0` z vydání Run5 (31. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.42.0` a poznámka řádku popisuje novinky vydání.
- [`test_apk_1_41_0_starsi_chybi_run5_2026_10_31`](#symbol-e7bb060efd0b4052) — Hlídá, že předchozí APK `1.41.0` je po vydání Run5 (31. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.
- [`test_backend_1_53_0_bez_migrace_bez_env_2026_10_31`](#symbol-ffb0e3d96e46ed1f) — Hlídá řádek backendu `1.53.0` z vydání Run5 (31. 10. 2026) a to, že předchozí backend `1.52.0` zůstává funkční (`ok`).
- [`test_dohled_1_17_12_2026_10_31`](#symbol-9dfc03a74f58ddef) — Hlídá, že vlastní verze dohledu je aspoň ta z vydání Run5 (31. 10. 2026).

**`admin-dashboard/tests/test_run6_matice_2026_11_03.py`**

- [`_v`](#symbol-cfd656a970ad32aa) — Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.
- [`test_apk_1_43_0_je_aktualni_dexcom_v_telefonu_2026_11_03`](#symbol-2db8092573e30b31) — Hlídá řádek APK `1.43.0` z vydání Run6 (3. 11. 2026): aktuální verze aplikace v dohledu je aspoň `1.43.0` a poznámka řádku popisuje novinky vydání.
- [`test_apk_1_42_0_starsi_chybi_run6_2026_11_03`](#symbol-f341256bba84c82c) — Hlídá, že předchozí APK `1.42.0` je po vydání Run6 (3. 11. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.
- [`test_backend_1_54_0_tdd_uzavrene_dny_bez_migrace_2026_11_03`](#symbol-87164d0bddfaa859) — Hlídá řádek backendu `1.54.0` z vydání Run6 (3. 11. 2026) a to, že předchozí backend `1.53.0` zůstává funkční (`ok`).
- [`test_dohled_1_17_13_2026_11_03`](#symbol-a792bd7b464f73b8) — Hlídá, že vlastní verze dohledu je aspoň ta z vydání Run6 (3. 11. 2026).

**`admin-dashboard/tests/test_run8_matice_2026_11_05.py`**

- [`_v`](#symbol-761b6917524879f4) — Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.
- [`test_apk_1_44_0_je_aktualni_svetly_rezim_2026_11_05`](#symbol-2a0dfcf3566cc542) — Hlídá řádek APK `1.44.0` z vydání RUN8 a Den D (5. 11. 2026): aktuální verze aplikace v dohledu je aspoň `1.44.0` a poznámka řádku popisuje novinky vydání.
- [`test_apk_1_43_0_starsi_chybi_run8_2026_11_05`](#symbol-601e1c242654c9a3) — Hlídá, že předchozí APK `1.43.0` je po vydání RUN8 a Den D (5. 11. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.
- [`test_backend_1_54_2_migrace_0109_straz_tajemstvi_2026_11_05`](#symbol-eb60f5ff3b2e0714) — Hlídá řádek backendu `1.54.2` z vydání RUN8 a Den D (5. 11. 2026) a to, že předchozí backend `1.54.0` zůstává funkční (`ok`).
- [`test_dohled_1_17_15_2026_11_05`](#symbol-f5e3ddeac86d0324) — Hlídá, že vlastní verze dohledu je aspoň ta z vydání RUN8 a Den D (5. 11. 2026).

**`admin-dashboard/tests/test_run9_matice_2026_11_10.py`**

- [`_v`](#symbol-972964217bc2dd49) — Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.
- [`test_apk_1_45_0_je_aktualni_run9_2026_11_10`](#symbol-35eef7422da81371) — Hlídá řádek APK `1.45.0` z vydání RUN9 až RUN9d (10. 11. 2026): aktuální verze aplikace v dohledu je aspoň `1.45.0` a poznámka řádku popisuje novinky vydání.
- [`test_apk_1_44_0_starsi_chybi_run9_2026_11_10`](#symbol-5ddef91407f9c6da) — Hlídá, že předchozí APK `1.44.0` je po vydání RUN9 až RUN9d (10. 11. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.
- [`test_backend_1_55_0_bez_migrace_0109_2026_11_10`](#symbol-a92bd931c1d0d04a) — Hlídá řádek backendu `1.55.0` z vydání RUN9 až RUN9d (10. 11. 2026) a to, že předchozí backend `1.54.2` zůstává funkční (`ok`).
- [`test_dohled_1_17_16_2026_11_10`](#symbol-92d4a4a67cb17bd2) — Hlídá, že vlastní verze dohledu je aspoň ta z vydání RUN9 až RUN9d (10. 11. 2026).

## `admin-dashboard/tests/test_f9_matice_2026_10_23.py`

Vydání F9 (darování dat): dohled 1.17.4, APK 1.35.0+49 a backend 1.46.0. Docstring popisuje dvojí přečíslování téhož dne kvůli souběžným vydáním W-CIF a W-CIF 2 (backend 1.44.0 a 1.45.0, dohled 1.17.2 a 1.17.3, widget 1.30.0); řádky backendu 1.44.0 a 1.45.0 hlídají jiné moduly. Kromě APK, backendu a dohledu hlídá i matici widgetu převzatou z W-CIF (aktuální 1.30.0, starší 1.29.1, 1.29.0 a 1.28.1, známá závada OOM u 1.26.0 až 1.28.0). Všechny testy souboru čtou jen konstanty a řádky matic z modulu `app.versions` (slovník řádku má klíče `verdict`, `note` a u APK `prestava_fungovat`) a volají nanejvýš čisté funkce verdiktu `app_update_verdict` a `widget_version_verdict`. Docstring modulu uvádí, které aserce by proti předchozí verzi dohledu selhaly. Na HEAD `bee0ab97b` má `app/versions.py` hodnoty `DASHBOARD_VERSION` `1.17.17`, `BACKEND_VERSION_EXPECTED` `1.55.1`, `CURRENT_APP_VERSION` `1.46.0` a `CURRENT_WIDGET_VERSION` `1.31.0`.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-27e2a51e83190bc5"></a>

### `_v`

`SYMBOL-27e2a51e83190bc5` · zdrojové řádky 34–35 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _v(text: str) -> tuple[int, ...]:
```

**Účel:** Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.

**Vstupy a předpoklady:** `text`: verze tvaru `a.b.c` jen z číslic a teček.

**Výstup:** N-tice celých čísel, například `(1, 45, 0)`.

**Postup a rozhodování:** Rozdělí text podle teček a každou část převede funkcí `int`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text s příponou sestavení (`+59`) nebo s písmeny vyhodí `ValueError`. Testy souboru ji volají jen s konstantami verzí z `app.versions` a s literály bez přípony.

**Volající a návaznosti:** Volají ji `test_apk_1_35_0_je_aktualni_2026_10_23`, `test_backend_1_46_0_2026_10_23`, `test_dohled_1_17_4_2026_10_23`, `test_widget_1_30_0_je_aktualni_2026_10_23`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `dab5e0526` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 34–35 (spojených znakem LF, bez dekorátorů): `ab5b3d3b283306676fc69e6b5252d2c63f8b5cbd15a452c3590b286b5f8e59f5`.

<a id="symbol-afe213cd5e0e0ca4"></a>

### `test_apk_1_35_0_je_aktualni_2026_10_23`

`SYMBOL-afe213cd5e0e0ca4` · zdrojové řádky 38–47 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_35_0_je_aktualni_2026_10_23():
```

**Účel:** Hlídá řádek APK `1.35.0` z vydání F9 „darování dat“ (23. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.35.0` a poznámka řádku popisuje novinky vydání.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_APP_VERSION` je aspoň `1.35.0`; vezme řádek `1.35.0` z `APP_COMPATIBILITY`; jen pokud platí `CURRENT_APP_VERSION == '1.35.0'`: řádek `1.35.0` (matice APK) má verdikt `ok`, pole „přestává fungovat“ je přesně `nic`; poznámka řádku `1.35.0` (matice APK) obsahuje všech 6 výrazů `Darování dat`, `VYPNUTO`, `DK11`, `< 1.46.0`, `beze změny`, `≥ 1.36.0`; `app_update_verdict('1.35.0+49', '1.35.0')` vrátí `needs_update` = False.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.35.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Slovo „aktuální“ v názvu tak popisuje stav v den vydání. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 7 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `dab5e0526`, `4e729f7af` (git blame). Všechny jsou předky revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 38–47 (spojených znakem LF, bez dekorátorů): `2c2459e9b8b03b6dbf724372f4a9b4231a332b6090217982e40660ceeab5a71c`.

<a id="symbol-c4eab7a754f308aa"></a>

### `test_apk_1_34_0_starsi_chybi_f9_2026_10_23`

`SYMBOL-c4eab7a754f308aa` · zdrojové řádky 50–62 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_34_0_starsi_chybi_f9_2026_10_23():
```

**Účel:** Hlídá, že předchozí APK `1.34.0` je po vydání F9 „darování dat“ (23. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.34.0` z `APP_COMPATIBILITY`; řádek `1.34.0` (matice APK) má verdikt `older_ok` nebo `known_issue`; jen pokud platí `CURRENT_APP_VERSION == '1.35.0'`: řádek `1.34.0` (matice APK) má verdikt `older_ok`, poznámka řádku `1.34.0` (matice APK) neobsahuje `Známá závada`; pole „přestává fungovat“ řádku `1.34.0` (matice APK) obsahuje všechny 3 výrazy `F9`, `darování dat`, `výpočet dávky, IOB a alarmy fungují`; poznámka řádku `1.34.0` (matice APK) obsahuje `**1.35.0**`; poznámka řádku `1.34.0` (matice APK) obsahuje `K-U10-1`; `app_update_verdict('1.34.0+48', '1.35.0')` vrátí verdikt `needs_update`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.35.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 6 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `dab5e0526` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 50–62 (spojených znakem LF, bez dekorátorů): `cdcfb0cd0022fa12c50c096fc643c76348479b0b274a283796d1582e42c6af27`.

<a id="symbol-761cedad6cbba008"></a>

### `test_backend_1_46_0_2026_10_23`

`SYMBOL-761cedad6cbba008` · zdrojové řádky 65–77 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backend_1_46_0_2026_10_23():
```

**Účel:** Hlídá řádek backendu `1.46.0` z vydání F9 „darování dat“ (23. 10. 2026) a to, že backendy `1.45.0`, `1.44.0`, `1.43.0` zůstávají funkční (`ok`).

**Vstupy a předpoklady:** Modul `app.versions`: `BACKEND_COMPATIBILITY`, `BACKEND_VERSION_EXPECTED`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `BACKEND_VERSION_EXPECTED` je aspoň `1.46.0`; vezme řádek `1.46.0` z `BACKEND_COMPATIBILITY`; řádek `1.46.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.46.0` (matice backendu) obsahuje všech 8 výrazů `1.35.0`, `beze změny`, `0105`, `VYPNUTO`, `donation_export_monitor`, `GARMIN_CIFERNIK_DATA`, `last_bolus_ago_s`, `1.17.4`; řádek `1.45.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.45.0` (matice backendu) obsahuje `1.46.0`; řádek `1.44.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.44.0` (matice backendu) obsahuje `1.46.0`; řádek `1.43.0` (matice backendu) má verdikt `ok`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 15 asercí nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `4e729f7af`, `dab5e0526`, `66bbe7c16` (git blame). Všechny jsou předky revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 65–77 (spojených znakem LF, bez dekorátorů): `b6a0935f67ba53dd0f793f10e91782098223f36d82b8c5f842832d2342390ba1`.

<a id="symbol-0afce75b69902054"></a>

### `test_dohled_1_17_4_2026_10_23`

`SYMBOL-0afce75b69902054` · zdrojové řádky 80–81 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_1_17_4_2026_10_23():
```

**Účel:** Hlídá, že vlastní verze dohledu je aspoň ta z vydání F9 „darování dat“ (23. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `DASHBOARD_VERSION`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `DASHBOARD_VERSION` je aspoň `1.17.4`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): jediná aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `4e729f7af` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 80–81 (spojených znakem LF, bez dekorátorů): `e93ac1e92bfcda5813f989287b6410dfc92243476e857a2e831b413153d14376`.

<a id="symbol-b07dbc41687725da"></a>

### `test_widget_1_30_0_je_aktualni_2026_10_23`

`SYMBOL-b07dbc41687725da` · zdrojové řádky 90–95 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_widget_1_30_0_je_aktualni_2026_10_23():
```

**Účel:** Hlídá řádek widgetu `1.30.0` (bolus, GB DATA a ciferník GlucoBite Face) jako funkční verzi a aspoň tak novou aktuální verzi widgetu. Vydání F9 „darování dat“ (23. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `CURRENT_WIDGET_VERSION`, `WIDGET_COMPATIBILITY`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_WIDGET_VERSION` je aspoň `1.30.0`; vezme řádek `1.30.0` z `WIDGET_COMPATIBILITY`; řádek `1.30.0` (matice widgetu) má verdikt `ok`; poznámka řádku `1.30.0` (matice widgetu) obsahuje všech 5 výrazů `bolus`, `GB DATA`, `GlucoBite Face`, `1.45.0`, `29 816 B`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 7 asercí nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `4e729f7af`, `be4222102` (git blame). Všechny jsou předky revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 90–95 (spojených znakem LF, bez dekorátorů): `a4e107f13784c200d3b1cafe70e5d96bfb98f3683627614257c3ef38c3e51097`.

<a id="symbol-e703006582e62015"></a>

### `test_widget_1_29_1_starsi_chybi_bolus_2026_10_23`

`SYMBOL-e703006582e62015` · zdrojové řádky 98–102 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_widget_1_29_1_starsi_chybi_bolus_2026_10_23():
```

**Účel:** Hlídá, že widget `1.29.1` je vedený jako starší funkční (`older_ok`, ne známá závada) s poznámkou, co mu chybí oproti `1.30.0`. Vydání F9 „darování dat“ (23. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `WIDGET_COMPATIBILITY`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.29.1` z `WIDGET_COMPATIBILITY`; řádek `1.29.1` (matice widgetu) má verdikt `older_ok`; poznámka řádku `1.29.1` (matice widgetu) obsahuje všech 6 výrazů `GB DATA`, `GlucoBite Face`, `_data()`, `29 638 B`, `bolus`, `**1.30.0**`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 7 asercí nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `4e729f7af`, `be4222102` (git blame). Všechny jsou předky revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 98–102 (spojených znakem LF, bez dekorátorů): `590e1305b1538a486e4919e4511070aba635faccd5a483dfe91bf7517a03340d`.

<a id="symbol-396b084d6e0e38a0"></a>

### `test_widget_1_29_0_starsi_chybi_pojistky_2026_10_23`

`SYMBOL-396b084d6e0e38a0` · zdrojové řádky 105–112 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_widget_1_29_0_starsi_chybi_pojistky_2026_10_23():
```

**Účel:** Hlídá, že widget `1.29.0` je starší funkční (`older_ok`) s poznámkou o chybějících pojistkách a že jeho verdikt nedostane ikonu ✅. Vydání F9 „darování dat“ (23. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `WIDGET_COMPATIBILITY`, `widget_version_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.29.0` z `WIDGET_COMPATIBILITY`; řádek `1.29.0` (matice widgetu) má verdikt `older_ok`; poznámka řádku `1.29.0` (matice widgetu) obsahuje všech 5 výrazů `pojistky complication`, `_data()`, `10.0`, `bolus`, `**1.30.0**`; zavolá `v.widget_version_verdict('1.29.0', None)`; ikona výsledku `v.widget_version_verdict('1.29.0', None)` neobsahuje `✅`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 6 asercí nad literály platí. Volání `widget_version_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `be4222102`, `4e729f7af` (git blame). Všechny jsou předky revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 105–112 (spojených znakem LF, bez dekorátorů): `a5a4ffa0daed59263aa5dc1290b6cdd305f9a66e205cbdf27e1a45b52b4fa306`.

<a id="symbol-0af71cc0f140bde2"></a>

### `test_widget_1_28_1_starsi_chybi_gb_data_2026_10_23`

`SYMBOL-0af71cc0f140bde2` · zdrojové řádky 115–120 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_widget_1_28_1_starsi_chybi_gb_data_2026_10_23():
```

**Účel:** Hlídá, že widget `1.28.1` je starší funkční (`older_ok`) s poznámkou, že mu chybí GB DATA a ciferník. Vydání F9 „darování dat“ (23. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `WIDGET_COMPATIBILITY`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.28.1` z `WIDGET_COMPATIBILITY`; řádek `1.28.1` (matice widgetu) má verdikt `older_ok`; poznámka řádku `1.28.1` (matice widgetu) obsahuje všechny 3 výrazy `GB DATA`, `GlucoBite Face`, `**1.30.0**`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všechny 4 aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitů `be4222102`, `4e729f7af` (git blame). Všechny jsou předky revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 115–120 (spojených znakem LF, bez dekorátorů): `22572caad1eccbf90895301d5bf2ace16f824174946a5d7505da124f41352f21`.

<a id="symbol-082482572df97c7c"></a>

### `test_widget_oom_verdikty_1_26_a_1_27_beze_zmeny_2026_10_23`

`SYMBOL-082482572df97c7c` · zdrojové řádky 123–125 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_widget_oom_verdikty_1_26_a_1_27_beze_zmeny_2026_10_23():
```

**Účel:** Hlídá, že widgety `1.26.0`, `1.27.0` a `1.28.0` zůstávají ve známé závadě (OOM) beze změny. Vydání F9 „darování dat“ (23. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `WIDGET_COMPATIBILITY`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: řádky `1.26.0`, `1.27.0`, `1.28.0` matice widgetu mají verdikt `known_issue`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všechny 3 aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `be4222102` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 123–125 (spojených znakem LF, bez dekorátorů): `0bcb743bd9bb412c2885ba4d5898f694c1c08e5419f6523d1e3b982eed8ac61b`.

## `admin-dashboard/tests/test_f9s_matice_2026_10_25.py`

Vydání F9-S (přijímací schránka darování dat): dohled 1.17.5, APK 1.36.0+50 a backend 1.47.0. Všechny testy souboru čtou jen konstanty a řádky matic z modulu `app.versions` (slovník řádku má klíče `verdict`, `note` a u APK `prestava_fungovat`) a volají nanejvýš čisté funkce verdiktu `app_update_verdict` a `widget_version_verdict`. Docstring modulu uvádí, které aserce by proti předchozí verzi dohledu selhaly. Na HEAD `bee0ab97b` má `app/versions.py` hodnoty `DASHBOARD_VERSION` `1.17.17`, `BACKEND_VERSION_EXPECTED` `1.55.1`, `CURRENT_APP_VERSION` `1.46.0` a `CURRENT_WIDGET_VERSION` `1.31.0`.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-d3e9039a472fe2bc"></a>

### `_v`

`SYMBOL-d3e9039a472fe2bc` · zdrojové řádky 13–14 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _v(text: str) -> tuple[int, ...]:
```

**Účel:** Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.

**Vstupy a předpoklady:** `text`: verze tvaru `a.b.c` jen z číslic a teček.

**Výstup:** N-tice celých čísel, například `(1, 45, 0)`.

**Postup a rozhodování:** Rozdělí text podle teček a každou část převede funkcí `int`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text s příponou sestavení (`+59`) nebo s písmeny vyhodí `ValueError`. Testy souboru ji volají jen s konstantami verzí z `app.versions` a s literály bez přípony.

**Volající a návaznosti:** Volají ji `test_apk_1_36_0_je_aktualni_2026_10_25`, `test_backend_1_47_0_2026_10_25`, `test_dohled_1_17_5_2026_10_25`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a314d2994` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 13–14 (spojených znakem LF, bez dekorátorů): `ab5b3d3b283306676fc69e6b5252d2c63f8b5cbd15a452c3590b286b5f8e59f5`.

<a id="symbol-cd8ab61d05c33548"></a>

### `test_apk_1_36_0_je_aktualni_2026_10_25`

`SYMBOL-cd8ab61d05c33548` · zdrojové řádky 17–25 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_36_0_je_aktualni_2026_10_25():
```

**Účel:** Hlídá řádek APK `1.36.0` z vydání F9-S „přijímací schránka“ (25. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.36.0` a poznámka řádku popisuje novinky vydání.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_APP_VERSION` je aspoň `1.36.0`; vezme řádek `1.36.0` z `APP_COMPATIBILITY`; jen pokud platí `CURRENT_APP_VERSION == '1.36.0'`: řádek `1.36.0` (matice APK) má verdikt `ok`, pole „přestává fungovat“ je přesně `nic`; poznámka řádku `1.36.0` (matice APK) obsahuje všech 7 výrazů `schránk`, `NÁVRH`, `VYPNUTO`, `DK11`, `< 1.47.0`, `beze změny`, `≥ 1.36.0`; `app_update_verdict('1.36.0+50', '1.36.0')` vrátí `needs_update` = False.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.36.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Slovo „aktuální“ v názvu tak popisuje stav v den vydání. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 8 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a314d2994` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 17–25 (spojených znakem LF, bez dekorátorů): `fc304f8919b7d77d3a69992f7f28c0054152c084784d5b6605acf3c2d9de675b`.

<a id="symbol-a9ae355b05fc080e"></a>

### `test_apk_1_35_0_starsi_chybi_schranka_2026_10_25`

`SYMBOL-a9ae355b05fc080e` · zdrojové řádky 28–38 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_35_0_starsi_chybi_schranka_2026_10_25():
```

**Účel:** Hlídá, že předchozí APK `1.35.0` je po vydání F9-S „přijímací schránka“ (25. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.35.0` z `APP_COMPATIBILITY`; řádek `1.35.0` (matice APK) má verdikt `older_ok` nebo `known_issue`; jen pokud platí `CURRENT_APP_VERSION == '1.36.0'`: řádek `1.35.0` (matice APK) má verdikt `older_ok`, poznámka řádku `1.35.0` (matice APK) neobsahuje `Známá závada`; pole „přestává fungovat“ řádku `1.35.0` (matice APK) obsahuje všechny 3 výrazy `F9-S`, `schránky`, `výpočet dávky, IOB a alarmy fungují`; poznámka řádku `1.35.0` (matice APK) obsahuje `**1.36.0**`; poznámka řádku `1.35.0` (matice APK) obsahuje `Darování dat`; `app_update_verdict('1.35.0+49', '1.36.0')` vrátí verdikt `needs_update`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.36.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 6 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a314d2994` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 28–38 (spojených znakem LF, bez dekorátorů): `dee44681af9c83c17f75b015c628ed9e3b1ceed5f951caf1c9073a6db1deed5d`.

<a id="symbol-69f982ef2cc4ce64"></a>

### `test_backend_1_47_0_2026_10_25`

`SYMBOL-69f982ef2cc4ce64` · zdrojové řádky 41–49 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backend_1_47_0_2026_10_25():
```

**Účel:** Hlídá řádek backendu `1.47.0` z vydání F9-S „přijímací schránka“ (25. 10. 2026) a to, že předchozí backend `1.46.0` zůstává funkční (`ok`).

**Vstupy a předpoklady:** Modul `app.versions`: `BACKEND_COMPATIBILITY`, `BACKEND_VERSION_EXPECTED`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `BACKEND_VERSION_EXPECTED` je aspoň `1.47.0`; vezme řádek `1.47.0` z `BACKEND_COMPATIBILITY`; řádek `1.47.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.47.0` (matice backendu) obsahuje všech 7 výrazů `0106`, `beze změny`, `VYPNUTO`, `DONATION_DROPBOX_URL`, `donation_export_monitor`, `1.36.0`, `1.17.5`; řádek `1.46.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.46.0` (matice backendu) obsahuje `1.47.0`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 11 asercí nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a314d2994` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 41–49 (spojených znakem LF, bez dekorátorů): `5ec98bae53d9221a754fc10497f2ad2d6a199f02020bced4ab26b8c1dfb61bc7`.

<a id="symbol-cc18494f19d476a9"></a>

### `test_dohled_1_17_5_2026_10_25`

`SYMBOL-cc18494f19d476a9` · zdrojové řádky 52–53 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_1_17_5_2026_10_25():
```

**Účel:** Hlídá, že vlastní verze dohledu je aspoň ta z vydání F9-S „přijímací schránka“ (25. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `DASHBOARD_VERSION`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `DASHBOARD_VERSION` je aspoň `1.17.5`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): jediná aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a314d2994` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 52–53 (spojených znakem LF, bez dekorátorů): `287af7c5357e7767146df9e206dd7b8aa5c359c7a27881a2e510a66b48b9218b`.

## `admin-dashboard/tests/test_model_a_rollback_matice_2026_10_26.py`

Oprava falešného rollbacku Model A shadow (#17): dohled 1.17.6, backend 1.47.1 a widget 1.30.1. Bez těchto řádků by dohled u nového backendu i hodinek s 1.30.1 ukazoval neznámou verzi. Všechny testy souboru čtou jen konstanty a řádky matic z modulu `app.versions` (slovník řádku má klíče `verdict`, `note` a u APK `prestava_fungovat`) a volají nanejvýš čisté funkce verdiktu `app_update_verdict` a `widget_version_verdict`. Docstring modulu uvádí, které aserce by proti předchozí verzi dohledu selhaly. Na HEAD `bee0ab97b` má `app/versions.py` hodnoty `DASHBOARD_VERSION` `1.17.17`, `BACKEND_VERSION_EXPECTED` `1.55.1`, `CURRENT_APP_VERSION` `1.46.0` a `CURRENT_WIDGET_VERSION` `1.31.0`.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-3e9b5777b5694f9a"></a>

### `_v`

`SYMBOL-3e9b5777b5694f9a` · zdrojové řádky 13–14 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _v(text: str) -> tuple[int, ...]:
```

**Účel:** Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.

**Vstupy a předpoklady:** `text`: verze tvaru `a.b.c` jen z číslic a teček.

**Výstup:** N-tice celých čísel, například `(1, 45, 0)`.

**Postup a rozhodování:** Rozdělí text podle teček a každou část převede funkcí `int`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text s příponou sestavení (`+59`) nebo s písmeny vyhodí `ValueError`. Testy souboru ji volají jen s konstantami verzí z `app.versions` a s literály bez přípony.

**Volající a návaznosti:** Volají ji `test_backend_1_47_1_jen_pojistka_shadow_2026_10_26`, `test_widget_1_30_1_je_aktualni_2026_10_26`, `test_dohled_1_17_6_2026_10_26`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `285a061a8` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 13–14 (spojených znakem LF, bez dekorátorů): `ab5b3d3b283306676fc69e6b5252d2c63f8b5cbd15a452c3590b286b5f8e59f5`.

<a id="symbol-c5808a93ba96e14e"></a>

### `test_backend_1_47_1_jen_pojistka_shadow_2026_10_26`

`SYMBOL-c5808a93ba96e14e` · zdrojové řádky 17–26 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backend_1_47_1_jen_pojistka_shadow_2026_10_26():
```

**Účel:** Hlídá řádek backendu `1.47.1` z vydání #17 oprava falešného rollbacku Model A shadow (26. 10. 2026) a to, že předchozí backend `1.47.0` zůstává funkční (`ok`).

**Vstupy a předpoklady:** Modul `app.versions`: `BACKEND_COMPATIBILITY`, `BACKEND_VERSION_EXPECTED`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `BACKEND_VERSION_EXPECTED` je aspoň `1.47.1`; vezme řádek `1.47.1` z `BACKEND_COMPATIBILITY`; řádek `1.47.1` (matice backendu) má verdikt `ok`; poznámka řádku `1.47.1` (matice backendu) obsahuje všech 7 výrazů `beze změny`, `Model A shadow`, `prediction_interval_too_wide`, `model_abstain_rate`, `50 %`, `M4`, `1.17.6`; řádek `1.47.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.47.0` (matice backendu) obsahuje `1.47.1`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 11 asercí nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `285a061a8` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 17–26 (spojených znakem LF, bez dekorátorů): `08e59482275ce130c81e8153b7ecaf9dd39b5d4803552a4379e0d49698a9ae29`.

<a id="symbol-00139e05b0059e72"></a>

### `test_widget_1_30_1_je_aktualni_2026_10_26`

`SYMBOL-00139e05b0059e72` · zdrojové řádky 29–37 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_widget_1_30_1_je_aktualni_2026_10_26():
```

**Účel:** Hlídá řádek widgetu `1.30.1` (opravné vydání pro vívoactive 6) jako funkční verzi a to, že `1.30.0` zůstává funkční. Vydání #17 oprava falešného rollbacku Model A shadow (26. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `CURRENT_WIDGET_VERSION`, `WIDGET_COMPATIBILITY`, `widget_version_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_WIDGET_VERSION` je aspoň `1.30.1`; vezme řádek `1.30.1` z `WIDGET_COMPATIBILITY`; řádek `1.30.1` (matice widgetu) má verdikt `ok`; poznámka řádku `1.30.1` (matice widgetu) obsahuje všechny 4 výrazy `vívoactive 6`, `1.30.0`, `GB DATA`, `1.45.0`; ikona výsledku `v.widget_version_verdict('1.30.1', None)` obsahuje `✅`; řádek `1.30.0` (matice widgetu) má verdikt `ok`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 7 asercí nad literály platí. Volání `widget_version_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `285a061a8` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 29–37 (spojených znakem LF, bez dekorátorů): `a04b35812bef256db2fe5057adac94aae0c78b76799cfabb707006bdc555ec83`.

<a id="symbol-32d5eed067017f05"></a>

### `test_dohled_1_17_6_2026_10_26`

`SYMBOL-32d5eed067017f05` · zdrojové řádky 40–41 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_1_17_6_2026_10_26():
```

**Účel:** Hlídá, že vlastní verze dohledu je aspoň ta z vydání #17 oprava falešného rollbacku Model A shadow (26. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `DASHBOARD_VERSION`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `DASHBOARD_VERSION` je aspoň `1.17.6`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): jediná aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `285a061a8` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 40–41 (spojených znakem LF, bez dekorátorů): `697dcad09dccc9b46bb85d8dc96eb6a37dcff0a4a2e026ca013283aab706fff6`.

## `admin-dashboard/tests/test_vlna_syai_r1_server_matice_2026_10_27.py`

Vlna „Syai + R1 + Tvůj server“: dohled 1.17.7, backend 1.48.0, APK 1.37.0+51 a widget 1.31.0. Všechny testy souboru čtou jen konstanty a řádky matic z modulu `app.versions` (slovník řádku má klíče `verdict`, `note` a u APK `prestava_fungovat`) a volají nanejvýš čisté funkce verdiktu `app_update_verdict` a `widget_version_verdict`. Docstring modulu uvádí, které aserce by proti předchozí verzi dohledu selhaly. Na HEAD `bee0ab97b` má `app/versions.py` hodnoty `DASHBOARD_VERSION` `1.17.17`, `BACKEND_VERSION_EXPECTED` `1.55.1`, `CURRENT_APP_VERSION` `1.46.0` a `CURRENT_WIDGET_VERSION` `1.31.0`.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-dbed758f4cf02fd1"></a>

### `_v`

`SYMBOL-dbed758f4cf02fd1` · zdrojové řádky 19–20 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _v(text: str) -> tuple[int, ...]:
```

**Účel:** Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.

**Vstupy a předpoklady:** `text`: verze tvaru `a.b.c` jen z číslic a teček.

**Výstup:** N-tice celých čísel, například `(1, 45, 0)`.

**Postup a rozhodování:** Rozdělí text podle teček a každou část převede funkcí `int`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text s příponou sestavení (`+59`) nebo s písmeny vyhodí `ValueError`. Testy souboru ji volají jen s konstantami verzí z `app.versions` a s literály bez přípony.

**Volající a návaznosti:** Volají ji `test_apk_1_37_0_je_aktualni_a_chce_backend_1_48_0_2026_10_27`, `test_backend_1_48_0_syai_a_moduly_bez_migrace_2026_10_27`, `test_widget_1_31_0_a_1_30_1_zustava_2026_10_27`, `test_dohled_1_17_7_2026_10_27`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `40efb8610` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 19–20 (spojených znakem LF, bez dekorátorů): `ab5b3d3b283306676fc69e6b5252d2c63f8b5cbd15a452c3590b286b5f8e59f5`.

<a id="symbol-fb5e65443d026cbd"></a>

### `test_apk_1_37_0_je_aktualni_a_chce_backend_1_48_0_2026_10_27`

`SYMBOL-fb5e65443d026cbd` · zdrojové řádky 23–31 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_37_0_je_aktualni_a_chce_backend_1_48_0_2026_10_27():
```

**Účel:** Hlídá řádek APK `1.37.0` z vydání vlna „Syai + R1 + Tvůj server“ (27. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.37.0` a poznámka řádku popisuje novinky vydání.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_APP_VERSION` je aspoň `1.37.0`; vezme řádek `1.37.0` z `APP_COMPATIBILITY`; jen pokud platí `CURRENT_APP_VERSION == '1.37.0'`: řádek `1.37.0` (matice APK) má verdikt `ok`; poznámka řádku `1.37.0` (matice APK) obsahuje všech 7 výrazů `Syai`, `Tvůj server`, `R1`, `≥ 1.48.0`, `syai_app`, `server dřív než APK`, `beze změny`; `app_update_verdict('1.37.0+51', '1.37.0')` vrátí `needs_update` = False.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.37.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Slovo „aktuální“ v názvu tak popisuje stav v den vydání. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 8 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `40efb8610` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 23–31 (spojených znakem LF, bez dekorátorů): `65e06b28f13ab3d657aee30acafc4389d5db5b3715f5737783102eaa3a2327ac`.

<a id="symbol-f9dc628132406bd2"></a>

### `test_apk_1_36_0_starsi_chybi_vlna_2026_10_27`

`SYMBOL-f9dc628132406bd2` · zdrojové řádky 34–43 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_36_0_starsi_chybi_vlna_2026_10_27():
```

**Účel:** Hlídá, že předchozí APK `1.36.0` je po vydání vlna „Syai + R1 + Tvůj server“ (27. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.36.0` z `APP_COMPATIBILITY`; řádek `1.36.0` (matice APK) má verdikt `older_ok` nebo `known_issue`; jen pokud platí `CURRENT_APP_VERSION == '1.37.0'`: řádek `1.36.0` (matice APK) má verdikt `older_ok`, poznámka řádku `1.36.0` (matice APK) neobsahuje `Známá závada`; pole „přestává fungovat“ řádku `1.36.0` (matice APK) obsahuje všechny 3 výrazy `Syai`, `R1`, `výpočet dávky, IOB a alarmy fungují`; poznámka řádku `1.36.0` (matice APK) obsahuje `Přijímací schránka`; `app_update_verdict('1.36.0+50', '1.37.0')` vrátí verdikt `needs_update`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.37.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 5 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `40efb8610` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 34–43 (spojených znakem LF, bez dekorátorů): `d5a168c7b292b7a506c111fc60a4e509291d83bb6f9ee8e8f1619f4cea15c785`.

<a id="symbol-4d37664c548084b5"></a>

### `test_backend_1_48_0_syai_a_moduly_bez_migrace_2026_10_27`

`SYMBOL-4d37664c548084b5` · zdrojové řádky 46–55 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backend_1_48_0_syai_a_moduly_bez_migrace_2026_10_27():
```

**Účel:** Hlídá řádek backendu `1.48.0` z vydání vlna „Syai + R1 + Tvůj server“ (27. 10. 2026) a to, že předchozí backend `1.47.1` zůstává funkční (`ok`).

**Vstupy a předpoklady:** Modul `app.versions`: `BACKEND_COMPATIBILITY`, `BACKEND_VERSION_EXPECTED`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `BACKEND_VERSION_EXPECTED` je aspoň `1.48.0`; vezme řádek `1.48.0` z `BACKEND_COMPATIBILITY`; řádek `1.48.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.48.0` (matice backendu) obsahuje všech 7 výrazů `beze změny`, `syai_app`, `version-info`, `modules`, `0106`, `1.37.0`, `1.17.7`; řádek `1.47.1` (matice backendu) má verdikt `ok`; poznámka řádku `1.47.1` (matice backendu) obsahuje `1.48.0`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 11 asercí nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `40efb8610` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 46–55 (spojených znakem LF, bez dekorátorů): `d0a426a265215c1e285c80511b921407bdd8cbf7759e36b0a3dcadd3c73abfac`.

<a id="symbol-a4aa48933b044566"></a>

### `test_widget_1_31_0_a_1_30_1_zustava_2026_10_27`

`SYMBOL-a4aa48933b044566` · zdrojové řádky 58–67 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_widget_1_31_0_a_1_30_1_zustava_2026_10_27():
```

**Účel:** Hlídá řádek widgetu `1.31.0` (adresa serveru z konfigurace) jako funkční verzi a to, že `1.30.1` s pevnou adresou zůstává funkční. Vydání vlna „Syai + R1 + Tvůj server“ (27. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `CURRENT_WIDGET_VERSION`, `WIDGET_COMPATIBILITY`, `widget_version_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_WIDGET_VERSION` je aspoň `1.31.0`; vezme řádek `1.31.0` z `WIDGET_COMPATIBILITY`; řádek `1.31.0` (matice widgetu) má verdikt `ok`; poznámka řádku `1.31.0` (matice widgetu) obsahuje všechny 4 výrazy `glucobite.config.json`, `#18`, `vívoactive 6`, `1.30.1`; ikona výsledku `v.widget_version_verdict('1.31.0', None)` obsahuje `✅`; řádek `1.30.1` (matice widgetu) má verdikt `ok`; ikona výsledku `v.widget_version_verdict('1.30.1', None)` obsahuje `✅`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 7 asercí nad literály platí. Volání `widget_version_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `40efb8610` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 58–67 (spojených znakem LF, bez dekorátorů): `b3a5ad0af4e7d801ee19963f38a224c35b8d54d9fd5af52cbd7f28286227852d`.

<a id="symbol-3ff2d99c01775acf"></a>

### `test_dohled_1_17_7_2026_10_27`

`SYMBOL-3ff2d99c01775acf` · zdrojové řádky 70–71 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_1_17_7_2026_10_27():
```

**Účel:** Hlídá, že vlastní verze dohledu je aspoň ta z vydání vlna „Syai + R1 + Tvůj server“ (27. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `DASHBOARD_VERSION`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `DASHBOARD_VERSION` je aspoň `1.17.7`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): jediná aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `40efb8610` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 70–71 (spojených znakem LF, bez dekorátorů): `a6b3d3bbe7481a647375b0990f269c709506a0f809c5ae302c49cdff9a34f738`.

## `admin-dashboard/tests/test_run_po_vlne_matice_2026_10_28.py`

Run po vlně: dohled 1.17.8, backend 1.49.0 a APK 1.38.0+52; widget 1.31.0 beze změny. Všechny testy souboru čtou jen konstanty a řádky matic z modulu `app.versions` (slovník řádku má klíče `verdict`, `note` a u APK `prestava_fungovat`) a volají nanejvýš čisté funkce verdiktu `app_update_verdict` a `widget_version_verdict`. Docstring modulu uvádí, které aserce by proti předchozí verzi dohledu selhaly. Na HEAD `bee0ab97b` má `app/versions.py` hodnoty `DASHBOARD_VERSION` `1.17.17`, `BACKEND_VERSION_EXPECTED` `1.55.1`, `CURRENT_APP_VERSION` `1.46.0` a `CURRENT_WIDGET_VERSION` `1.31.0`.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-74ef9a1b4f80cc2b"></a>

### `_v`

`SYMBOL-74ef9a1b4f80cc2b` · zdrojové řádky 14–15 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _v(text: str) -> tuple[int, ...]:
```

**Účel:** Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.

**Vstupy a předpoklady:** `text`: verze tvaru `a.b.c` jen z číslic a teček.

**Výstup:** N-tice celých čísel, například `(1, 45, 0)`.

**Postup a rozhodování:** Rozdělí text podle teček a každou část převede funkcí `int`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text s příponou sestavení (`+59`) nebo s písmeny vyhodí `ValueError`. Testy souboru ji volají jen s konstantami verzí z `app.versions` a s literály bez přípony.

**Volající a návaznosti:** Volají ji `test_apk_1_38_0_je_aktualni_a_push_syai_chce_backend_1_49_0_2026_10_28`, `test_backend_1_49_0_cgm_syai_bez_migrace_2026_10_28`, `test_dohled_1_17_8_2026_10_28`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a5e0f632c` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 14–15 (spojených znakem LF, bez dekorátorů): `ab5b3d3b283306676fc69e6b5252d2c63f8b5cbd15a452c3590b286b5f8e59f5`.

<a id="symbol-2c8bd1e588424691"></a>

### `test_apk_1_38_0_je_aktualni_a_push_syai_chce_backend_1_49_0_2026_10_28`

`SYMBOL-2c8bd1e588424691` · zdrojové řádky 18–26 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_38_0_je_aktualni_a_push_syai_chce_backend_1_49_0_2026_10_28():
```

**Účel:** Hlídá řádek APK `1.38.0` z vydání run po vlně (28. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.38.0` a poznámka řádku popisuje novinky vydání.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_APP_VERSION` je aspoň `1.38.0`; vezme řádek `1.38.0` z `APP_COMPATIBILITY`; jen pokud platí `CURRENT_APP_VERSION == '1.38.0'`: řádek `1.38.0` (matice APK) má verdikt `ok`; poznámka řádku `1.38.0` (matice APK) obsahuje všech 7 výrazů `Syai`, `ZK-6`, `cgm_syai`, `≥ 1.49.0`, `alarmy`, `beze změny`, `nesmažou`; `app_update_verdict('1.38.0+52', '1.38.0')` vrátí `needs_update` = False.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.38.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Slovo „aktuální“ v názvu tak popisuje stav v den vydání. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 8 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a5e0f632c` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 18–26 (spojených znakem LF, bez dekorátorů): `262f7049d0f205355a648e987ac0e5d83a00eb36b6c57847092177454e7dd318`.

<a id="symbol-9c69e7f1d84e6632"></a>

### `test_apk_1_37_0_starsi_chybi_run_po_vlne_2026_10_28`

`SYMBOL-9c69e7f1d84e6632` · zdrojové řádky 29–38 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_37_0_starsi_chybi_run_po_vlne_2026_10_28():
```

**Účel:** Hlídá, že předchozí APK `1.37.0` je po vydání run po vlně (28. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.37.0` z `APP_COMPATIBILITY`; řádek `1.37.0` (matice APK) má verdikt `older_ok` nebo `known_issue`; jen pokud platí `CURRENT_APP_VERSION == '1.38.0'`: řádek `1.37.0` (matice APK) má verdikt `older_ok`, poznámka řádku `1.37.0` (matice APK) neobsahuje `Známá závada`; pole „přestává fungovat“ řádku `1.37.0` (matice APK) obsahuje všechny 3 výrazy `ZK-6`, `Syai`, `výpočet dávky, IOB a alarmy fungují`; poznámka řádku `1.37.0` (matice APK) obsahuje `Tvůj server`; `app_update_verdict('1.37.0+51', '1.38.0')` vrátí verdikt `needs_update`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.38.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 5 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a5e0f632c` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 29–38 (spojených znakem LF, bez dekorátorů): `c28d171bbe875e7f488fe23ec0c189505771acba27b85dc46ecfc73c68333fd5`.

<a id="symbol-bc1b923f9a07cb28"></a>

### `test_backend_1_49_0_cgm_syai_bez_migrace_2026_10_28`

`SYMBOL-bc1b923f9a07cb28` · zdrojové řádky 41–49 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backend_1_49_0_cgm_syai_bez_migrace_2026_10_28():
```

**Účel:** Hlídá řádek backendu `1.49.0` z vydání run po vlně (28. 10. 2026) a to, že předchozí backend `1.48.0` zůstává funkční (`ok`).

**Vstupy a předpoklady:** Modul `app.versions`: `BACKEND_COMPATIBILITY`, `BACKEND_VERSION_EXPECTED`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `BACKEND_VERSION_EXPECTED` je aspoň `1.49.0`; vezme řádek `1.49.0` z `BACKEND_COMPATIBILITY`; řádek `1.49.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.49.0` (matice backendu) obsahuje všech 5 výrazů `beze změny`, `cgm_syai`, `0106`, `1.38.0`, `1.17.8`; řádek `1.48.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.48.0` (matice backendu) obsahuje `1.49.0`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 9 asercí nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a5e0f632c` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 41–49 (spojených znakem LF, bez dekorátorů): `5ea00f9a695c98597993417f4512e2cb0edbc1e5cfd3d2bfd347f5e82c819396`.

<a id="symbol-f6b8fea224f135a2"></a>

### `test_dohled_1_17_8_2026_10_28`

`SYMBOL-f6b8fea224f135a2` · zdrojové řádky 52–53 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_1_17_8_2026_10_28():
```

**Účel:** Hlídá, že vlastní verze dohledu je aspoň ta z vydání run po vlně (28. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `DASHBOARD_VERSION`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `DASHBOARD_VERSION` je aspoň `1.17.8`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): jediná aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `a5e0f632c` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 52–53 (spojených znakem LF, bez dekorátorů): `d2a604b02f4db411b37dec68e6962153600632ce62e6bf114678e5dd8d938e4a`.

## `admin-dashboard/tests/test_run2b_matice_2026_10_29.py`

Run2b (pozvánky domácnosti): dohled 1.17.9, backend 1.50.0 s migrací 0107 a APK 1.39.0+53; widget beze změny. Všechny testy souboru čtou jen konstanty a řádky matic z modulu `app.versions` (slovník řádku má klíče `verdict`, `note` a u APK `prestava_fungovat`) a volají nanejvýš čisté funkce verdiktu `app_update_verdict` a `widget_version_verdict`. Docstring modulu uvádí, které aserce by proti předchozí verzi dohledu selhaly. Na HEAD `bee0ab97b` má `app/versions.py` hodnoty `DASHBOARD_VERSION` `1.17.17`, `BACKEND_VERSION_EXPECTED` `1.55.1`, `CURRENT_APP_VERSION` `1.46.0` a `CURRENT_WIDGET_VERSION` `1.31.0`.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-95ddde623e987fc7"></a>

### `_v`

`SYMBOL-95ddde623e987fc7` · zdrojové řádky 15–16 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _v(text: str) -> tuple[int, ...]:
```

**Účel:** Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.

**Vstupy a předpoklady:** `text`: verze tvaru `a.b.c` jen z číslic a teček.

**Výstup:** N-tice celých čísel, například `(1, 45, 0)`.

**Postup a rozhodování:** Rozdělí text podle teček a každou část převede funkcí `int`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text s příponou sestavení (`+59`) nebo s písmeny vyhodí `ValueError`. Testy souboru ji volají jen s konstantami verzí z `app.versions` a s literály bez přípony.

**Volající a návaznosti:** Volají ji `test_apk_1_39_0_je_aktualni_a_pozvanky_chteji_backend_1_50_0_2026_10_29`, `test_backend_1_50_0_pozvanky_migrace_0107_2026_10_29`, `test_dohled_1_17_9_2026_10_29`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `d9b3a899d` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 15–16 (spojených znakem LF, bez dekorátorů): `ab5b3d3b283306676fc69e6b5252d2c63f8b5cbd15a452c3590b286b5f8e59f5`.

<a id="symbol-ce594b6d6129691e"></a>

### `test_apk_1_39_0_je_aktualni_a_pozvanky_chteji_backend_1_50_0_2026_10_29`

`SYMBOL-ce594b6d6129691e` · zdrojové řádky 19–28 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_39_0_je_aktualni_a_pozvanky_chteji_backend_1_50_0_2026_10_29():
```

**Účel:** Hlídá řádek APK `1.39.0` z vydání Run2b (29. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.39.0` a poznámka řádku popisuje novinky vydání.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_APP_VERSION` je aspoň `1.39.0`; vezme řádek `1.39.0` z `APP_COMPATIBILITY`; jen pokud platí `CURRENT_APP_VERSION == '1.39.0'`: řádek `1.39.0` (matice APK) má verdikt `ok`; poznámka řádku `1.39.0` (matice APK) obsahuje všech 8 výrazů `Pozvánky domácnosti`, `household_invites`, `≥ 1.50.0`, `glucobite://register`, `R-1`, `MD-1`, `beze změny`, `registrace funguje jako dřív`; `app_update_verdict('1.39.0+53', '1.39.0')` vrátí `needs_update` = False.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.39.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Slovo „aktuální“ v názvu tak popisuje stav v den vydání. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 9 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `d9b3a899d` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 19–28 (spojených znakem LF, bez dekorátorů): `1e803fe7b885388ea403aa0b8dddc806368ab0abd223b4d5b16920aaa4fc93ce`.

<a id="symbol-00d792972a5a2a28"></a>

### `test_apk_1_38_0_starsi_chybi_run2b_2026_10_29`

`SYMBOL-00d792972a5a2a28` · zdrojové řádky 31–40 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_38_0_starsi_chybi_run2b_2026_10_29():
```

**Účel:** Hlídá, že předchozí APK `1.38.0` je po vydání Run2b (29. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.38.0` z `APP_COMPATIBILITY`; řádek `1.38.0` (matice APK) má verdikt `older_ok` nebo `known_issue`; jen pokud platí `CURRENT_APP_VERSION == '1.39.0'`: řádek `1.38.0` (matice APK) má verdikt `older_ok`, poznámka řádku `1.38.0` (matice APK) neobsahuje `Známá závada`; pole „přestává fungovat“ řádku `1.38.0` (matice APK) obsahuje všechny 4 výrazy `VV-R1 B`, `R-1`, `MD-1`, `výpočet dávky, IOB a alarmy fungují`; poznámka řádku `1.38.0` (matice APK) obsahuje `ZK-6`; `app_update_verdict('1.38.0+52', '1.39.0')` vrátí verdikt `needs_update`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.39.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 6 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `d9b3a899d` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 31–40 (spojených znakem LF, bez dekorátorů): `0993ff326f77025ff81415c5b0a80d20a10c244254f5abf52ce05af3f296b581`.

<a id="symbol-8e0c089bcdf90afd"></a>

### `test_backend_1_50_0_pozvanky_migrace_0107_2026_10_29`

`SYMBOL-8e0c089bcdf90afd` · zdrojové řádky 43–52 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backend_1_50_0_pozvanky_migrace_0107_2026_10_29():
```

**Účel:** Hlídá řádek backendu `1.50.0` z vydání Run2b (29. 10. 2026) a to, že předchozí backend `1.49.0` zůstává funkční (`ok`).

**Vstupy a předpoklady:** Modul `app.versions`: `BACKEND_COMPATIBILITY`, `BACKEND_VERSION_EXPECTED`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `BACKEND_VERSION_EXPECTED` je aspoň `1.50.0`; vezme řádek `1.50.0` z `BACKEND_COMPATIBILITY`; řádek `1.50.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.50.0` (matice backendu) obsahuje všech 8 výrazů `beze změny`, `household_invites`, `0107`, `B-3`, `VV-S5`, `1.39.0`, `1.17.9`, `Obsahuje vše z 1.49.0`; řádek `1.49.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.49.0` (matice backendu) obsahuje `1.50.0`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 12 asercí nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `d9b3a899d` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 43–52 (spojených znakem LF, bez dekorátorů): `01fd8d6da3c47bf05ac9c37a24754ebd4a1f6410da512c72f84d1365f07d6d39`.

<a id="symbol-978a860d74b62ad8"></a>

### `test_dohled_1_17_9_2026_10_29`

`SYMBOL-978a860d74b62ad8` · zdrojové řádky 55–56 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_1_17_9_2026_10_29():
```

**Účel:** Hlídá, že vlastní verze dohledu je aspoň ta z vydání Run2b (29. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `DASHBOARD_VERSION`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `DASHBOARD_VERSION` je aspoň `1.17.9`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): jediná aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `d9b3a899d` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 55–56 (spojených znakem LF, bez dekorátorů): `fd65d153739a63e5316c80716d30176b408d925ef757dc82146ac93d36f568ce`.

## `admin-dashboard/tests/test_run3_matice_2026_10_29.py`

Run3: dohled 1.17.10, backend 1.51.0 bez migrace (schéma 0107) a APK 1.40.0+54; widget beze změny. Všechny testy souboru čtou jen konstanty a řádky matic z modulu `app.versions` (slovník řádku má klíče `verdict`, `note` a u APK `prestava_fungovat`) a volají nanejvýš čisté funkce verdiktu `app_update_verdict` a `widget_version_verdict`. Docstring modulu uvádí, které aserce by proti předchozí verzi dohledu selhaly. Na HEAD `bee0ab97b` má `app/versions.py` hodnoty `DASHBOARD_VERSION` `1.17.17`, `BACKEND_VERSION_EXPECTED` `1.55.1`, `CURRENT_APP_VERSION` `1.46.0` a `CURRENT_WIDGET_VERSION` `1.31.0`.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-2afc93fd0949b3a2"></a>

### `_v`

`SYMBOL-2afc93fd0949b3a2` · zdrojové řádky 15–16 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _v(text: str) -> tuple[int, ...]:
```

**Účel:** Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.

**Vstupy a předpoklady:** `text`: verze tvaru `a.b.c` jen z číslic a teček.

**Výstup:** N-tice celých čísel, například `(1, 45, 0)`.

**Postup a rozhodování:** Rozdělí text podle teček a každou část převede funkcí `int`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text s příponou sestavení (`+59`) nebo s písmeny vyhodí `ValueError`. Testy souboru ji volají jen s konstantami verzí z `app.versions` a s literály bez přípony.

**Volající a návaznosti:** Volají ji `test_apk_1_40_0_je_aktualni_k_run_1_beze_zmeny_vypoctu_2026_10_29`, `test_backend_1_51_0_bez_migrace_env_pred_nasazenim_2026_10_29`, `test_dohled_1_17_10_2026_10_29`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `24e26b967` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 15–16 (spojených znakem LF, bez dekorátorů): `ab5b3d3b283306676fc69e6b5252d2c63f8b5cbd15a452c3590b286b5f8e59f5`.

<a id="symbol-a9e0a0ca9d2fa3f5"></a>

### `test_apk_1_40_0_je_aktualni_k_run_1_beze_zmeny_vypoctu_2026_10_29`

`SYMBOL-a9e0a0ca9d2fa3f5` · zdrojové řádky 19–27 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_40_0_je_aktualni_k_run_1_beze_zmeny_vypoctu_2026_10_29():
```

**Účel:** Hlídá řádek APK `1.40.0` z vydání Run3 (29. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.40.0` a poznámka řádku popisuje novinky vydání.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_APP_VERSION` je aspoň `1.40.0`; vezme řádek `1.40.0` z `APP_COMPATIBILITY`; jen pokud platí `CURRENT_APP_VERSION == '1.40.0'`: řádek `1.40.0` (matice APK) má verdikt `ok`; poznámka řádku `1.40.0` (matice APK) obsahuje všech 8 výrazů `K-RUN-1`, `za me ano`, `NS-1`, `R2-13`, `R2-14`, `VV-S7`, `beze změny`, `≥ 1.50.0`; `app_update_verdict('1.40.0+54', '1.40.0')` vrátí `needs_update` = False.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.40.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Slovo „aktuální“ v názvu tak popisuje stav v den vydání. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 9 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `24e26b967` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 19–27 (spojených znakem LF, bez dekorátorů): `5bb7831c6440f0fde0054e79bd69e1c6567bbc068ac8fab55765728fb8ab770a`.

<a id="symbol-cfbebeb3bf7f67ff"></a>

### `test_apk_1_39_0_starsi_chybi_run3_2026_10_29`

`SYMBOL-cfbebeb3bf7f67ff` · zdrojové řádky 30–40 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_39_0_starsi_chybi_run3_2026_10_29():
```

**Účel:** Hlídá, že předchozí APK `1.39.0` je po vydání Run3 (29. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.39.0` z `APP_COMPATIBILITY`; řádek `1.39.0` (matice APK) má verdikt `older_ok` nebo `known_issue`; jen pokud platí `CURRENT_APP_VERSION == '1.40.0'`: řádek `1.39.0` (matice APK) má verdikt `older_ok`, poznámka řádku `1.39.0` (matice APK) neobsahuje `Známá závada`; pole „přestává fungovat“ řádku `1.39.0` (matice APK) obsahuje všech 6 výrazů `K-RUN-1`, `NS-1`, `R2-13`, `R2-14`, `VV-S7`, `výpočet dávky, IOB vzorec a alarmy fungují`; poznámka řádku `1.39.0` (matice APK) obsahuje `Pozvánky domácnosti`; `app_update_verdict('1.39.0+53', '1.40.0')` vrátí verdikt `needs_update`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.40.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 8 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `24e26b967` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 30–40 (spojených znakem LF, bez dekorátorů): `42e1697c88e98fd8f17bd824ba8590ce88ade6c60f73e70f905b3480257d9cbf`.

<a id="symbol-5ff3bbb04dbd9b8d"></a>

### `test_backend_1_51_0_bez_migrace_env_pred_nasazenim_2026_10_29`

`SYMBOL-5ff3bbb04dbd9b8d` · zdrojové řádky 43–52 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backend_1_51_0_bez_migrace_env_pred_nasazenim_2026_10_29():
```

**Účel:** Hlídá řádek backendu `1.51.0` z vydání Run3 (29. 10. 2026) a to, že předchozí backend `1.50.0` zůstává funkční (`ok`).

**Vstupy a předpoklady:** Modul `app.versions`: `BACKEND_COMPATIBILITY`, `BACKEND_VERSION_EXPECTED`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `BACKEND_VERSION_EXPECTED` je aspoň `1.51.0`; vezme řádek `1.51.0` z `BACKEND_COMPATIBILITY`; řádek `1.51.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.51.0` (matice backendu) obsahuje všech 11 výrazů `beze změny`, `R2-2`, `R2-3`, `VV-S3`, `VV-S4`, `R2-10`, `Bez migrace`, `0107`, `1.40.0`, `1.17.10`, ``.env``; řádek `1.50.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.50.0` (matice backendu) obsahuje `1.51.0`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 15 asercí nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `24e26b967` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 43–52 (spojených znakem LF, bez dekorátorů): `137435ce9e78d1c1b000600408a19f0e0acab08a7324ce17c7479e8c57c32879`.

<a id="symbol-1563b96324647752"></a>

### `test_dohled_1_17_10_2026_10_29`

`SYMBOL-1563b96324647752` · zdrojové řádky 55–56 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_1_17_10_2026_10_29():
```

**Účel:** Hlídá, že vlastní verze dohledu je aspoň ta z vydání Run3 (29. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `DASHBOARD_VERSION`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `DASHBOARD_VERSION` je aspoň `1.17.10`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): jediná aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `24e26b967` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 55–56 (spojených znakem LF, bez dekorátorů): `c30a993b28a4ddc12cc308d4a211419616f61626b02106256a0fe3c8a2d790e8`.

## `admin-dashboard/tests/test_run4_matice_2026_10_30.py`

Run4: dohled 1.17.11, backend 1.52.0 bez migrace a APK 1.41.0+55; widget beze změny. Všechny testy souboru čtou jen konstanty a řádky matic z modulu `app.versions` (slovník řádku má klíče `verdict`, `note` a u APK `prestava_fungovat`) a volají nanejvýš čisté funkce verdiktu `app_update_verdict` a `widget_version_verdict`. Docstring modulu uvádí, které aserce by proti předchozí verzi dohledu selhaly. Na HEAD `bee0ab97b` má `app/versions.py` hodnoty `DASHBOARD_VERSION` `1.17.17`, `BACKEND_VERSION_EXPECTED` `1.55.1`, `CURRENT_APP_VERSION` `1.46.0` a `CURRENT_WIDGET_VERSION` `1.31.0`.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-f9bcc4996bcf8e6e"></a>

### `_v`

`SYMBOL-f9bcc4996bcf8e6e` · zdrojové řádky 15–16 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _v(text: str) -> tuple[int, ...]:
```

**Účel:** Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.

**Vstupy a předpoklady:** `text`: verze tvaru `a.b.c` jen z číslic a teček.

**Výstup:** N-tice celých čísel, například `(1, 45, 0)`.

**Postup a rozhodování:** Rozdělí text podle teček a každou část převede funkcí `int`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text s příponou sestavení (`+59`) nebo s písmeny vyhodí `ValueError`. Testy souboru ji volají jen s konstantami verzí z `app.versions` a s literály bez přípony.

**Volající a návaznosti:** Volají ji `test_apk_1_41_0_je_aktualni_ns_1_beze_zmeny_vypoctu_2026_10_30`, `test_backend_1_52_0_bez_migrace_bez_env_2026_10_30`, `test_dohled_1_17_11_2026_10_30`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `394e4106b` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 15–16 (spojených znakem LF, bez dekorátorů): `ab5b3d3b283306676fc69e6b5252d2c63f8b5cbd15a452c3590b286b5f8e59f5`.

<a id="symbol-c6a347c6ab44664b"></a>

### `test_apk_1_41_0_je_aktualni_ns_1_beze_zmeny_vypoctu_2026_10_30`

`SYMBOL-c6a347c6ab44664b` · zdrojové řádky 19–27 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_41_0_je_aktualni_ns_1_beze_zmeny_vypoctu_2026_10_30():
```

**Účel:** Hlídá řádek APK `1.41.0` z vydání Run4 (30. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.41.0` a poznámka řádku popisuje novinky vydání.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_APP_VERSION` je aspoň `1.41.0`; vezme řádek `1.41.0` z `APP_COMPATIBILITY`; jen pokud platí `CURRENT_APP_VERSION == '1.41.0'`: řádek `1.41.0` (matice APK) má verdikt `ok`; poznámka řádku `1.41.0` (matice APK) obsahuje všech 5 výrazů `NS-1`, `odelej vsecko`, `SingleChildScrollView`, `beze změny`, `≥ 1.50.0`; `app_update_verdict('1.41.0+55', '1.41.0')` vrátí `needs_update` = False.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.41.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Slovo „aktuální“ v názvu tak popisuje stav v den vydání. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 6 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `394e4106b` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 19–27 (spojených znakem LF, bez dekorátorů): `48987d6c2d35d81cb81785a20ab1c8189ba26552aad01e0649f6775b49179fed`.

<a id="symbol-3f5dd51632c19f1d"></a>

### `test_apk_1_40_0_starsi_chybi_ns_1_2026_10_30`

`SYMBOL-3f5dd51632c19f1d` · zdrojové řádky 30–40 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_40_0_starsi_chybi_ns_1_2026_10_30():
```

**Účel:** Hlídá, že předchozí APK `1.40.0` je po vydání Run4 (30. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.40.0` z `APP_COMPATIBILITY`; řádek `1.40.0` (matice APK) má verdikt `older_ok` nebo `known_issue`; jen pokud platí `CURRENT_APP_VERSION == '1.41.0'`: řádek `1.40.0` (matice APK) má verdikt `older_ok`, poznámka řádku `1.40.0` (matice APK) neobsahuje `Známá závada`; pole „přestává fungovat“ řádku `1.40.0` (matice APK) obsahuje všechny 4 výrazy `NS-1`, `mezery`, `přeskakuje`, `výpočet dávky, IOB vzorec a alarmy fungují`; poznámka řádku `1.40.0` (matice APK) obsahuje `K-RUN-1`; `app_update_verdict('1.40.0+54', '1.41.0')` vrátí verdikt `needs_update`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.41.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 6 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `394e4106b` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 30–40 (spojených znakem LF, bez dekorátorů): `e31aeb023ca99aa0ff59e009b94ea0b288b3f0ab8ace9a9d3c394e33ea635131`.

<a id="symbol-078e289974364a9e"></a>

### `test_backend_1_52_0_bez_migrace_bez_env_2026_10_30`

`SYMBOL-078e289974364a9e` · zdrojové řádky 43–52 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backend_1_52_0_bez_migrace_bez_env_2026_10_30():
```

**Účel:** Hlídá řádek backendu `1.52.0` z vydání Run4 (30. 10. 2026) a to, že předchozí backend `1.51.0` zůstává funkční (`ok`).

**Vstupy a předpoklady:** Modul `app.versions`: `BACKEND_COMPATIBILITY`, `BACKEND_VERSION_EXPECTED`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `BACKEND_VERSION_EXPECTED` je aspoň `1.52.0`; vezme řádek `1.52.0` z `BACKEND_COMPATIBILITY`; řádek `1.52.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.52.0` (matice backendu) obsahuje všech 7 výrazů `beze změny`, `K-DST-1`, `Bez migrace`, `0107`, `1.41.0`, `1.17.11`, ``.env``; řádek `1.51.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.51.0` (matice backendu) obsahuje `1.52.0`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 11 asercí nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `394e4106b` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 43–52 (spojených znakem LF, bez dekorátorů): `38580e0c726a4d39ee8996e7987fbe700c4b53ca1b2998dad1f5c260580f366f`.

<a id="symbol-043ba290aa00c670"></a>

### `test_dohled_1_17_11_2026_10_30`

`SYMBOL-043ba290aa00c670` · zdrojové řádky 55–56 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_1_17_11_2026_10_30():
```

**Účel:** Hlídá, že vlastní verze dohledu je aspoň ta z vydání Run4 (30. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `DASHBOARD_VERSION`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `DASHBOARD_VERSION` je aspoň `1.17.11`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): jediná aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `394e4106b` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 55–56 (spojených znakem LF, bez dekorátorů): `b4fb9262c3129dae024bfacdf0bffb7ca8c32944b3990160966ae89ad245bb47`.

## `admin-dashboard/tests/test_run5_matice_2026_10_31.py`

Run5: dohled 1.17.12, backend 1.53.0 bez migrace a APK 1.42.0+56; widget beze změny. Všechny testy souboru čtou jen konstanty a řádky matic z modulu `app.versions` (slovník řádku má klíče `verdict`, `note` a u APK `prestava_fungovat`) a volají nanejvýš čisté funkce verdiktu `app_update_verdict` a `widget_version_verdict`. Docstring modulu uvádí, které aserce by proti předchozí verzi dohledu selhaly. Na HEAD `bee0ab97b` má `app/versions.py` hodnoty `DASHBOARD_VERSION` `1.17.17`, `BACKEND_VERSION_EXPECTED` `1.55.1`, `CURRENT_APP_VERSION` `1.46.0` a `CURRENT_WIDGET_VERSION` `1.31.0`.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-6860173c3fd7850d"></a>

### `_v`

`SYMBOL-6860173c3fd7850d` · zdrojové řádky 16–17 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _v(text: str) -> tuple[int, ...]:
```

**Účel:** Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.

**Vstupy a předpoklady:** `text`: verze tvaru `a.b.c` jen z číslic a teček.

**Výstup:** N-tice celých čísel, například `(1, 45, 0)`.

**Postup a rozhodování:** Rozdělí text podle teček a každou část převede funkcí `int`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text s příponou sestavení (`+59`) nebo s písmeny vyhodí `ValueError`. Testy souboru ji volají jen s konstantami verzí z `app.versions` a s literály bez přípony.

**Volající a návaznosti:** Volají ji `test_apk_1_42_0_je_aktualni_beze_zmeny_vypoctu_2026_10_31`, `test_backend_1_53_0_bez_migrace_bez_env_2026_10_31`, `test_dohled_1_17_12_2026_10_31`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `d16c3fc78` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 16–17 (spojených znakem LF, bez dekorátorů): `ab5b3d3b283306676fc69e6b5252d2c63f8b5cbd15a452c3590b286b5f8e59f5`.

<a id="symbol-4d0549f92df822a2"></a>

### `test_apk_1_42_0_je_aktualni_beze_zmeny_vypoctu_2026_10_31`

`SYMBOL-4d0549f92df822a2` · zdrojové řádky 20–28 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_42_0_je_aktualni_beze_zmeny_vypoctu_2026_10_31():
```

**Účel:** Hlídá řádek APK `1.42.0` z vydání Run5 (31. 10. 2026): aktuální verze aplikace v dohledu je aspoň `1.42.0` a poznámka řádku popisuje novinky vydání.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_APP_VERSION` je aspoň `1.42.0`; vezme řádek `1.42.0` z `APP_COMPATIBILITY`; jen pokud platí `CURRENT_APP_VERSION == '1.42.0'`: řádek `1.42.0` (matice APK) má verdikt `ok`; poznámka řádku `1.42.0` (matice APK) obsahuje všech 7 výrazů `ZXing`, `RUN4-TZ`, `RUN5-NAL`, `N10`, `K-R5-3`, `beze změny`, `≥ 1.50.0`; `app_update_verdict('1.42.0+56', '1.42.0')` vrátí `needs_update` = False.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.42.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Slovo „aktuální“ v názvu tak popisuje stav v den vydání. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 8 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `d16c3fc78` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 20–28 (spojených znakem LF, bez dekorátorů): `e11040c14ac3f0fe42a605316ab48e40f75315131afb5f40a4ced31e5a9ed69f`.

<a id="symbol-e7bb060efd0b4052"></a>

### `test_apk_1_41_0_starsi_chybi_run5_2026_10_31`

`SYMBOL-e7bb060efd0b4052` · zdrojové řádky 31–41 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_41_0_starsi_chybi_run5_2026_10_31():
```

**Účel:** Hlídá, že předchozí APK `1.41.0` je po vydání Run5 (31. 10. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.41.0` z `APP_COMPATIBILITY`; řádek `1.41.0` (matice APK) má verdikt `older_ok` nebo `known_issue`; jen pokud platí `CURRENT_APP_VERSION == '1.42.0'`: řádek `1.41.0` (matice APK) má verdikt `older_ok`, poznámka řádku `1.41.0` (matice APK) neobsahuje `Známá závada`; pole „přestává fungovat“ řádku `1.41.0` (matice APK) obsahuje všechny 4 výrazy `ZXing`, `pásma`, `N4`, `výpočet dávky, IOB vzorec a alarmy fungují`; poznámka řádku `1.41.0` (matice APK) obsahuje `NS-1`; `app_update_verdict('1.41.0+55', '1.42.0')` vrátí verdikt `needs_update`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.42.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 6 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `d16c3fc78` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 31–41 (spojených znakem LF, bez dekorátorů): `fb60ecda76f195d4ec80363c32f986d4391f683e1953da4fc04b72e005279dcc`.

<a id="symbol-ffb0e3d96e46ed1f"></a>

### `test_backend_1_53_0_bez_migrace_bez_env_2026_10_31`

`SYMBOL-ffb0e3d96e46ed1f` · zdrojové řádky 44–53 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backend_1_53_0_bez_migrace_bez_env_2026_10_31():
```

**Účel:** Hlídá řádek backendu `1.53.0` z vydání Run5 (31. 10. 2026) a to, že předchozí backend `1.52.0` zůstává funkční (`ok`).

**Vstupy a předpoklady:** Modul `app.versions`: `BACKEND_COMPATIBILITY`, `BACKEND_VERSION_EXPECTED`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `BACKEND_VERSION_EXPECTED` je aspoň `1.53.0`; vezme řádek `1.53.0` z `BACKEND_COMPATIBILITY`; řádek `1.53.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.53.0` (matice backendu) obsahuje všech 8 výrazů `KROMĚ schváleného vstupu TZ-N1 / `, `golden beze změny`, `R3-8`, `Bez migrace`, `0107`, `1.42.0`, `1.17.12`, ``.env``; řádek `1.52.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.52.0` (matice backendu) obsahuje `1.53.0`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 12 asercí nad literály platí. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `d16c3fc78` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 44–53 (spojených znakem LF, bez dekorátorů): `61fff385ef9791339b77a103916aefeac00420369da21b308c3ad27cd67cdda6`.

<a id="symbol-9dfc03a74f58ddef"></a>

### `test_dohled_1_17_12_2026_10_31`

`SYMBOL-9dfc03a74f58ddef` · zdrojové řádky 56–57 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_1_17_12_2026_10_31():
```

**Účel:** Hlídá, že vlastní verze dohledu je aspoň ta z vydání Run5 (31. 10. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `DASHBOARD_VERSION`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `DASHBOARD_VERSION` je aspoň `1.17.12`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): jediná aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `d16c3fc78` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 56–57 (spojených znakem LF, bez dekorátorů): `7971eaedde667676dea380fbeb73370a1e57c893ad127aff4e80cdfa94d77a17`.

## `admin-dashboard/tests/test_run6_matice_2026_11_03.py`

Run6: dohled 1.17.13, backend 1.54.0 bez migrace a APK 1.43.0+57 (Dexcom přímo v telefonu); widget a ciferník beze změny. Všechny testy souboru čtou jen konstanty a řádky matic z modulu `app.versions` (slovník řádku má klíče `verdict`, `note` a u APK `prestava_fungovat`) a volají nanejvýš čisté funkce verdiktu `app_update_verdict` a `widget_version_verdict`. Docstring modulu uvádí, které aserce by proti předchozí verzi dohledu selhaly. Na HEAD `bee0ab97b` má `app/versions.py` hodnoty `DASHBOARD_VERSION` `1.17.17`, `BACKEND_VERSION_EXPECTED` `1.55.1`, `CURRENT_APP_VERSION` `1.46.0` a `CURRENT_WIDGET_VERSION` `1.31.0`.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-cfd656a970ad32aa"></a>

### `_v`

`SYMBOL-cfd656a970ad32aa` · zdrojové řádky 16–17 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _v(text: str) -> tuple[int, ...]:
```

**Účel:** Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.

**Vstupy a předpoklady:** `text`: verze tvaru `a.b.c` jen z číslic a teček.

**Výstup:** N-tice celých čísel, například `(1, 45, 0)`.

**Postup a rozhodování:** Rozdělí text podle teček a každou část převede funkcí `int`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text s příponou sestavení (`+59`) nebo s písmeny vyhodí `ValueError`. Testy souboru ji volají jen s konstantami verzí z `app.versions` a s literály bez přípony.

**Volající a návaznosti:** Volají ji `test_apk_1_43_0_je_aktualni_dexcom_v_telefonu_2026_11_03`, `test_backend_1_54_0_tdd_uzavrene_dny_bez_migrace_2026_11_03`, `test_dohled_1_17_13_2026_11_03`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `71063d64b` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 16–17 (spojených znakem LF, bez dekorátorů): `ab5b3d3b283306676fc69e6b5252d2c63f8b5cbd15a452c3590b286b5f8e59f5`.

<a id="symbol-2db8092573e30b31"></a>

### `test_apk_1_43_0_je_aktualni_dexcom_v_telefonu_2026_11_03`

`SYMBOL-2db8092573e30b31` · zdrojové řádky 20–28 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_43_0_je_aktualni_dexcom_v_telefonu_2026_11_03():
```

**Účel:** Hlídá řádek APK `1.43.0` z vydání Run6 (3. 11. 2026): aktuální verze aplikace v dohledu je aspoň `1.43.0` a poznámka řádku popisuje novinky vydání.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_APP_VERSION` je aspoň `1.43.0`; vezme řádek `1.43.0` z `APP_COMPATIBILITY`; jen pokud platí `CURRENT_APP_VERSION == '1.43.0'`: řádek `1.43.0` (matice APK) má verdikt `ok`; poznámka řádku `1.43.0` (matice APK) obsahuje všech 8 výrazů `R1-C`, `K9`, `N-4`, `R3-9`, `K-F9D-1`, `beze změny`, `≥ 1.50.0`, `1.54.0`; `app_update_verdict('1.43.0+57', '1.43.0')` vrátí `needs_update` = False.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.43.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Slovo „aktuální“ v názvu tak popisuje stav v den vydání. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 9 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `71063d64b` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 20–28 (spojených znakem LF, bez dekorátorů): `980736a68fd07ca6ca585c24c7eaf59f1de8be266c511c3fdfc81aca406dd467`.

<a id="symbol-f341256bba84c82c"></a>

### `test_apk_1_42_0_starsi_chybi_run6_2026_11_03`

`SYMBOL-f341256bba84c82c` · zdrojové řádky 31–41 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_42_0_starsi_chybi_run6_2026_11_03():
```

**Účel:** Hlídá, že předchozí APK `1.42.0` je po vydání Run6 (3. 11. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.42.0` z `APP_COMPATIBILITY`; řádek `1.42.0` (matice APK) má verdikt `older_ok` nebo `known_issue`; jen pokud platí `CURRENT_APP_VERSION == '1.43.0'`: řádek `1.42.0` (matice APK) má verdikt `older_ok`, poznámka řádku `1.42.0` (matice APK) neobsahuje `Známá závada`; pole „přestává fungovat“ řádku `1.42.0` (matice APK) obsahuje všechny 4 výrazy `Dexcom`, `K9`, `N-4`, `výpočet dávky, IOB vzorec a alarmy fungují`; poznámka řádku `1.42.0` (matice APK) obsahuje `ZXing`; `app_update_verdict('1.42.0+56', '1.43.0')` vrátí verdikt `needs_update`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.43.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 6 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `71063d64b` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 31–41 (spojených znakem LF, bez dekorátorů): `b805fb90aaf130d9d3d3d9744e9d339de4eaa1219a15afafe0718ca8092c5929`.

<a id="symbol-87164d0bddfaa859"></a>

### `test_backend_1_54_0_tdd_uzavrene_dny_bez_migrace_2026_11_03`

`SYMBOL-87164d0bddfaa859` · zdrojové řádky 44–55 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backend_1_54_0_tdd_uzavrene_dny_bez_migrace_2026_11_03():
```

**Účel:** Hlídá řádek backendu `1.54.0` z vydání Run6 (3. 11. 2026) a to, že předchozí backend `1.53.0` zůstává funkční (`ok`).

**Vstupy a předpoklady:** Modul `app.versions`: `BACKEND_COMPATIBILITY`, `BACKEND_VERSION_EXPECTED`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `BACKEND_VERSION_EXPECTED` je aspoň `1.54.0`; vezme řádek `1.54.0` z `BACKEND_COMPATIBILITY`; řádek `1.54.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.54.0` (matice backendu) obsahuje všech 11 výrazů `K-Z133-1`, `schválená změna vstupu dávky`, `uzavřených dnů`, `golden beze změny`, `Bez migrace`, `0107`, `1.43.0`, `1.17.13`, ``.env``, `DONATION_CONTROLLER_`, `PERSONAL_EXPORT_USER_IDS`; řádek `1.53.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.53.0` (matice backendu) obsahuje `1.54.0`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 15 asercí nad literály platí. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `71063d64b` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 44–55 (spojených znakem LF, bez dekorátorů): `6da51ddc6443b8f1efebb67f7c8fb5e7d6cb6fc6836100f9cafba07b59b01678`.

<a id="symbol-a792bd7b464f73b8"></a>

### `test_dohled_1_17_13_2026_11_03`

`SYMBOL-a792bd7b464f73b8` · zdrojové řádky 58–59 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_1_17_13_2026_11_03():
```

**Účel:** Hlídá, že vlastní verze dohledu je aspoň ta z vydání Run6 (3. 11. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `DASHBOARD_VERSION`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `DASHBOARD_VERSION` je aspoň `1.17.13`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): jediná aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `71063d64b` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 58–59 (spojených znakem LF, bez dekorátorů): `75f612f8df368f8abcd80afadae5be8e66b0f2f3ef2246c70409169eb2eada04`.

## `admin-dashboard/tests/test_run8_matice_2026_11_05.py`

RUN8 a Den D: dohled 1.17.15, backend 1.54.2 s migrací 0109 (1.54.1 a dohled 1.17.14 přeskočeny) a APK 1.44.0+58; widget a ciferník beze změny. Všechny testy souboru čtou jen konstanty a řádky matic z modulu `app.versions` (slovník řádku má klíče `verdict`, `note` a u APK `prestava_fungovat`) a volají nanejvýš čisté funkce verdiktu `app_update_verdict` a `widget_version_verdict`. Docstring modulu uvádí, které aserce by proti předchozí verzi dohledu selhaly. Na HEAD `bee0ab97b` má `app/versions.py` hodnoty `DASHBOARD_VERSION` `1.17.17`, `BACKEND_VERSION_EXPECTED` `1.55.1`, `CURRENT_APP_VERSION` `1.46.0` a `CURRENT_WIDGET_VERSION` `1.31.0`.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-761b6917524879f4"></a>

### `_v`

`SYMBOL-761b6917524879f4` · zdrojové řádky 17–18 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _v(text: str) -> tuple[int, ...]:
```

**Účel:** Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.

**Vstupy a předpoklady:** `text`: verze tvaru `a.b.c` jen z číslic a teček.

**Výstup:** N-tice celých čísel, například `(1, 45, 0)`.

**Postup a rozhodování:** Rozdělí text podle teček a každou část převede funkcí `int`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text s příponou sestavení (`+59`) nebo s písmeny vyhodí `ValueError`. Testy souboru ji volají jen s konstantami verzí z `app.versions` a s literály bez přípony.

**Volající a návaznosti:** Volají ji `test_apk_1_44_0_je_aktualni_svetly_rezim_2026_11_05`, `test_backend_1_54_2_migrace_0109_straz_tajemstvi_2026_11_05`, `test_dohled_1_17_15_2026_11_05`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `953ed8ec6` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 17–18 (spojených znakem LF, bez dekorátorů): `ab5b3d3b283306676fc69e6b5252d2c63f8b5cbd15a452c3590b286b5f8e59f5`.

<a id="symbol-2a0dfcf3566cc542"></a>

### `test_apk_1_44_0_je_aktualni_svetly_rezim_2026_11_05`

`SYMBOL-2a0dfcf3566cc542` · zdrojové řádky 21–29 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_44_0_je_aktualni_svetly_rezim_2026_11_05():
```

**Účel:** Hlídá řádek APK `1.44.0` z vydání RUN8 a Den D (5. 11. 2026): aktuální verze aplikace v dohledu je aspoň `1.44.0` a poznámka řádku popisuje novinky vydání.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_APP_VERSION` je aspoň `1.44.0`; vezme řádek `1.44.0` z `APP_COMPATIBILITY`; jen pokud platí `CURRENT_APP_VERSION == '1.44.0'`: řádek `1.44.0` (matice APK) má verdikt `ok`; poznámka řádku `1.44.0` (matice APK) obsahuje všech 7 výrazů `Světlý režim`, `upravit / smazat`, `1 den`, `QR`, `beze změny`, `≥ 1.50.0`, `1.54.2`; `app_update_verdict('1.44.0+58', '1.44.0')` vrátí `needs_update` = False.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.44.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Slovo „aktuální“ v názvu tak popisuje stav v den vydání. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 8 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `953ed8ec6` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 21–29 (spojených znakem LF, bez dekorátorů): `3d0ee4f1efdf726aaa7fe851573579ab437e2b9ae0bd3f722cfe7e515061a035`.

<a id="symbol-601e1c242654c9a3"></a>

### `test_apk_1_43_0_starsi_chybi_run8_2026_11_05`

`SYMBOL-601e1c242654c9a3` · zdrojové řádky 32–42 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_43_0_starsi_chybi_run8_2026_11_05():
```

**Účel:** Hlídá, že předchozí APK `1.43.0` je po vydání RUN8 a Den D (5. 11. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.43.0` z `APP_COMPATIBILITY`; řádek `1.43.0` (matice APK) má verdikt `older_ok` nebo `known_issue`; jen pokud platí `CURRENT_APP_VERSION == '1.44.0'`: řádek `1.43.0` (matice APK) má verdikt `older_ok`, poznámka řádku `1.43.0` (matice APK) neobsahuje `Známá závada`; pole „přestává fungovat“ řádku `1.43.0` (matice APK) obsahuje všechny 4 výrazy `světlý režim`, `ruční glykémie`, `1 den`, `výpočet dávky, IOB vzorec a alarmy fungují`; poznámka řádku `1.43.0` (matice APK) obsahuje `R1-C`; `app_update_verdict('1.43.0+57', '1.44.0')` vrátí verdikt `needs_update`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.44.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 6 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `953ed8ec6` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 32–42 (spojených znakem LF, bez dekorátorů): `c3d0ab938cf075748559d6b88ecabd2273d71bbf8d589b9e13dcfd1a80b7f928`.

<a id="symbol-eb60f5ff3b2e0714"></a>

### `test_backend_1_54_2_migrace_0109_straz_tajemstvi_2026_11_05`

`SYMBOL-eb60f5ff3b2e0714` · zdrojové řádky 45–57 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backend_1_54_2_migrace_0109_straz_tajemstvi_2026_11_05():
```

**Účel:** Hlídá řádek backendu `1.54.2` z vydání RUN8 a Den D (5. 11. 2026) a to, že předchozí backend `1.54.0` zůstává funkční (`ok`).

**Vstupy a předpoklady:** Modul `app.versions`: `BACKEND_COMPATIBILITY`, `BACKEND_VERSION_EXPECTED`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `BACKEND_VERSION_EXPECTED` je aspoň `1.54.2`; vezme řádek `1.54.2` z `BACKEND_COMPATIBILITY`; řádek `1.54.2` (matice backendu) má verdikt `ok`; poznámka řádku `1.54.2` (matice backendu) obsahuje všech 9 výrazů `RUN7-ROT`, `DB_PASSWORD`, `ADMIN_DASHBOARD_SERVICE_KEY`, `0109`, `0107 → 0109`, `Výpočet dávky **beze změny**`, `1.44.0`, `1.17.15`, `PROVOZ-VYMENA-PRISTUPOVYCH-KLICU`; klíč `1.54.1` v `BACKEND_COMPATIBILITY` není; řádek `1.54.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.54.0` (matice backendu) obsahuje `1.54.2`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 14 asercí nad literály platí. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `953ed8ec6` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 45–57 (spojených znakem LF, bez dekorátorů): `5631a6b629e8a9eb90ae2f36566aa94aa751bcf6a1e9933031f228e02b86d9f5`.

<a id="symbol-f5e3ddeac86d0324"></a>

### `test_dohled_1_17_15_2026_11_05`

`SYMBOL-f5e3ddeac86d0324` · zdrojové řádky 60–61 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_1_17_15_2026_11_05():
```

**Účel:** Hlídá, že vlastní verze dohledu je aspoň ta z vydání RUN8 a Den D (5. 11. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `DASHBOARD_VERSION`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `DASHBOARD_VERSION` je aspoň `1.17.15`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): jediná aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `953ed8ec6` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 60–61 (spojených znakem LF, bez dekorátorů): `1008ae54f6ab1a30b3eceb7b53d4728e51deac15dee03133bf6f2b792efa74f1`.

## `admin-dashboard/tests/test_run9_matice_2026_11_10.py`

RUN9 až RUN9d: dohled 1.17.16, backend 1.55.0 bez migrace (schéma 0109) a APK 1.45.0+59; widget a ciferník beze změny. Všechny testy souboru čtou jen konstanty a řádky matic z modulu `app.versions` (slovník řádku má klíče `verdict`, `note` a u APK `prestava_fungovat`) a volají nanejvýš čisté funkce verdiktu `app_update_verdict` a `widget_version_verdict`. Docstring modulu uvádí, které aserce by proti předchozí verzi dohledu selhaly. Na HEAD `bee0ab97b` má `app/versions.py` hodnoty `DASHBOARD_VERSION` `1.17.17`, `BACKEND_VERSION_EXPECTED` `1.55.1`, `CURRENT_APP_VERSION` `1.46.0` a `CURRENT_WIDGET_VERSION` `1.31.0`.

Modul nemá deklarace na úrovni modulu.

<a id="symbol-972964217bc2dd49"></a>

### `_v`

`SYMBOL-972964217bc2dd49` · zdrojové řádky 17–18 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _v(text: str) -> tuple[int, ...]:
```

**Účel:** Převede text verze na n-tici celých čísel, aby testy souboru mohly verze porovnávat podle čísel, ne podle textu.

**Vstupy a předpoklady:** `text`: verze tvaru `a.b.c` jen z číslic a teček.

**Výstup:** N-tice celých čísel, například `(1, 45, 0)`.

**Postup a rozhodování:** Rozdělí text podle teček a každou část převede funkcí `int`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text s příponou sestavení (`+59`) nebo s písmeny vyhodí `ValueError`. Testy souboru ji volají jen s konstantami verzí z `app.versions` a s literály bez přípony.

**Volající a návaznosti:** Volají ji `test_apk_1_45_0_je_aktualni_run9_2026_11_10`, `test_backend_1_55_0_bez_migrace_0109_2026_11_10`, `test_dohled_1_17_16_2026_11_10`.

**Životní cyklus:** NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `121d07c4e` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 17–18 (spojených znakem LF, bez dekorátorů): `ab5b3d3b283306676fc69e6b5252d2c63f8b5cbd15a452c3590b286b5f8e59f5`.

<a id="symbol-35eef7422da81371"></a>

### `test_apk_1_45_0_je_aktualni_run9_2026_11_10`

`SYMBOL-35eef7422da81371` · zdrojové řádky 21–30 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_45_0_je_aktualni_run9_2026_11_10():
```

**Účel:** Hlídá řádek APK `1.45.0` z vydání RUN9 až RUN9d (10. 11. 2026): aktuální verze aplikace v dohledu je aspoň `1.45.0` a poznámka řádku popisuje novinky vydání.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `CURRENT_APP_VERSION` je aspoň `1.45.0`; vezme řádek `1.45.0` z `APP_COMPATIBILITY`; jen pokud platí `CURRENT_APP_VERSION == '1.45.0'`: řádek `1.45.0` (matice APK) má verdikt `ok`; poznámka řádku `1.45.0` (matice APK) obsahuje všech 9 výrazů `Mám kód`, `Nahlásit problém`, `nové verze serveru`, `report pro lékaře`, `Vyzkoušet alarm nízké`, `světlý režim`, `beze změny`, `≥ 1.50.0`, `1.55.0`; `app_update_verdict('1.45.0+59', '1.45.0')` vrátí `needs_update` = False.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.45.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Slovo „aktuální“ v názvu tak popisuje stav v den vydání. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 10 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `121d07c4e` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 21–30 (spojených znakem LF, bez dekorátorů): `0812501fa53b04932b1b6a2f2a3b80f724ec746e66b3ca01f93f5621dcd02808`.

<a id="symbol-5ddef91407f9c6da"></a>

### `test_apk_1_44_0_starsi_chybi_run9_2026_11_10`

`SYMBOL-5ddef91407f9c6da` · zdrojové řádky 33–44 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_apk_1_44_0_starsi_chybi_run9_2026_11_10():
```

**Účel:** Hlídá, že předchozí APK `1.44.0` je po vydání RUN9 až RUN9d (10. 11. 2026) vedená jako starší funkční verze (ne známá závada) a říká, co jí oproti novému vydání chybí.

**Vstupy a předpoklady:** Modul `app.versions`: `APP_COMPATIBILITY`, `CURRENT_APP_VERSION`, `app_update_verdict`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: vezme řádek `1.44.0` z `APP_COMPATIBILITY`; řádek `1.44.0` (matice APK) má verdikt `older_ok` nebo `known_issue`; jen pokud platí `CURRENT_APP_VERSION == '1.45.0'`: řádek `1.44.0` (matice APK) má verdikt `older_ok`, poznámka řádku `1.44.0` (matice APK) neobsahuje `Známá závada`; pole „přestává fungovat“ řádku `1.44.0` (matice APK) obsahuje všech 7 výrazů `Mám kód`, `Nahlásit problém`, `nové verze serveru`, `report pro lékaře`, `zkouška alarmu`, `světlý režim`, `výpočet dávky, IOB vzorec a alarmy fungují`; poznámka řádku `1.44.0` (matice APK) obsahuje `Světlý režim`; `app_update_verdict('1.44.0+58', '1.45.0')` vrátí verdikt `needs_update`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu a volá čistou funkci verdiktu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Na HEAD je `CURRENT_APP_VERSION` `1.46.0`, takže podmínka `CURRENT_APP_VERSION == '1.45.0'` neplatí a přísnější část v ní se přeskočí; test pak hlídá jen to, co je mimo podmínku. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 9 asercí nad literály platí. Volání `app_update_verdict` se staticky nevyhodnocovalo. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `121d07c4e` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 33–44 (spojených znakem LF, bez dekorátorů): `467ec8aabfbaaab86b4ae7d6c55a0cfdd1affaeab446c5efce2ea55d63dbefaa`.

<a id="symbol-a92bd931c1d0d04a"></a>

### `test_backend_1_55_0_bez_migrace_0109_2026_11_10`

`SYMBOL-a92bd931c1d0d04a` · zdrojové řádky 47–58 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_backend_1_55_0_bez_migrace_0109_2026_11_10():
```

**Účel:** Hlídá řádek backendu `1.55.0` z vydání RUN9 až RUN9d (10. 11. 2026) a to, že předchozí backend `1.54.2` zůstává funkční (`ok`).

**Vstupy a předpoklady:** Modul `app.versions`: `BACKEND_COMPATIBILITY`, `BACKEND_VERSION_EXPECTED`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `BACKEND_VERSION_EXPECTED` je aspoň `1.55.0`; vezme řádek `1.55.0` z `BACKEND_COMPATIBILITY`; řádek `1.55.0` (matice backendu) má verdikt `ok`; poznámka řádku `1.55.0` (matice backendu) obsahuje všech 13 výrazů `fail-closed`, `no_recipients`, `hlavni`, `reset_heslo.py`, `P3`, `UPDATE_CHECK_ENABLED`, `/api/v1/app/server-update`, `Výpočet dávky **beze změny**`, `1.45.0`, `Bez migrace`, `0109`, `Obsahuje vše z 1.54.2`, `1.17.16`; řádek `1.54.2` (matice backendu) má verdikt `ok`; poznámka řádku `1.54.2` (matice backendu) obsahuje `1.55.0`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): všech 17 asercí nad literály platí. Text o výpočtu dávky a alarmech test jen vyhledává v poznámce; o výpočtech samotných nic nedokládá a karta je nehodnotí (DK11).

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `121d07c4e` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 47–58 (spojených znakem LF, bez dekorátorů): `47918b831166f12d6d08a784ab9455bc3d4fcddb682b08cbbca9ad9c4e853774`.

<a id="symbol-92d4a4a67cb17bd2"></a>

### `test_dohled_1_17_16_2026_11_10`

`SYMBOL-92d4a4a67cb17bd2` · zdrojové řádky 61–62 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dohled_1_17_16_2026_11_10():
```

**Účel:** Hlídá, že vlastní verze dohledu je aspoň ta z vydání RUN9 až RUN9d (10. 11. 2026).

**Vstupy a předpoklady:** Modul `app.versions`: `DASHBOARD_VERSION`.

**Výstup:** Při splnění všech očekávání návrat None, jinak `AssertionError`; výsledek NOT_EXECUTED.

**Postup a rozhodování:** Postupně: `DASHBOARD_VERSION` je aspoň `1.17.16`.

**Vedlejší účinky:** Žádné; jen čte konstanty a slovníky modulu.

**Chyby a meze:** Kontroluje jen literální deklaraci řádků matice ve zdroji dohledu, ne skutečnou funkci aplikace, backendu nebo hodinek. Statické vyhodnocení literálů `app/versions.py` na HEAD (`s1b_matice.py`, nic se nespouštělo): jediná aserce nad literály platí.

**Volající a návaznosti:** Pytest (sběr podle názvu `test_`).

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Řádky jednotky na HEAD pocházejí z commitu `121d07c4e` (git blame). Je předkem revize `d240ba394` dohledu 1.17.17 (nasazen 12. 11. 2026) i revize `d47ce4be4` dohledu 1.18.0 (nasazen 18. 11. 2026); testy ale do obrazu dohledu nepatří (`Dockerfile` kopíruje jen `app/`, `.dockerignore` vylučuje `tests/`).

Otisk přesných řádků 61–62 (spojených znakem LF, bez dekorátorů): `642d273e6fb24b4fff0e7944db706fc98b711205a4e74d3f27265490ee350e00`.
