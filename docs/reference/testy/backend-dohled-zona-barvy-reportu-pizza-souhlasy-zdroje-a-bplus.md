# Testy backendu: noční okno dohledu, barvy reportu, pizza efekt, souhlasy, zdroje pacienta a B+

**Vlastník oblasti:** vývoj / serverové testy: noční okno dohledu v zóně pacienta, barvy HTML reportu (O-1), druhý vzestup pizza efektu z čisté křivky (O94 B), obnovení souhlasu, očekávané zdroje pacienta, odpojení zamykaných zdrojů, diakritika v kontaktu pro Open Food Facts, srovnávací B+ nanečisto, texty G4/G2 a 40 % TDD a metodika snapshotů.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_o1_barvy_2026_10_06.py` a `test_opr3_snapshot_metodika_2026_10_03.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_nocni_okno_zona_pacienta_2026_09_23.py` | `9ea8687d58f62616a51a3738d2aa701e73a1026a4f41b396f8302816d63d0d29` | 320 |
| `backend/tests/test_o1_barvy_2026_10_06.py` | `2d80f648e7226562ea50b105c7ec34e2568ea601f43de0a890509d9ff6761d57` | 861 |
| `backend/tests/test_o94_pizza_krivka_2026_09_26.py` | `bb198927e1d43b2741cb022d7894141beeb4850d0254683298c679ad2d8b628c` | 429 |
| `backend/tests/test_obnoveni_souhlasu_2026_09_22.py` | `98d2904a05e141dc5678c5b629ad7061a6eca1c85964634e448c2d06d98ad388` | 407 |
| `backend/tests/test_ocekavane_zdroje_pacienta_2026_09_23.py` | `d406af3b14c03165296aee1f4c78d210a393a6f449c80b5ec9298fbd9a390d6b` | 313 |
| `backend/tests/test_odpojeni_kryje_vsechny_zamykane_zdroje_2026_09_15.py` | `327cf0be0bf40215b6eed2db6af66099d1cf7134972883e5086e19917d5f66f9` | 199 |
| `backend/tests/test_off_kontakt_diakritika_2026_10_01.py` | `310163a1bafab188fc285bb40592ca385eb019754c993ac087e912e4c4df2856` | 117 |
| `backend/tests/test_opr1_bplus_2026_10_02.py` | `0496625343a0ba6e4c019b1bf687b4f3049b31b91783fd31e478658f184e58fd` | 400 |
| `backend/tests/test_opr1_g2_tdd40_2026_10_02.py` | `f2e9d99b48b402e42226ab82a71f8b1e622073a137e5c1aedb71bee8b0abdc66` | 177 |
| `backend/tests/test_opr3_snapshot_metodika_2026_10_03.py` | `f8cb8948165778929e4f20786a1ab064b0140aba5a9938fe178520810e58e314` | 103 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Dohled pacientů](../backend/dohled-pacientu.md) · [Prahy reportu](../backend/report-prahy.md) · [Protokoly jídel](../backend/protokoly-jidel.md) · [Obnovení souhlasu](../backend/souhlasy-obnoveni.md) · [Zdroje pacienta](../backend/pacientske-zdroje.md) · [Omezení dávky a IOB](../backend/bolus-omezeni-iob.md) · [Rozpad historie](../backend/rozpad-historie.md)

Deset serverových testových modulů ze září a října 2026 hlídá dohled nad pacienty, HTML report a srovnávací výpočty k dávce: noční okno dohledu v časové zóně pacienta, sjednocení barev reportu, rozpoznání druhého vzestupu po jídle z čisté křivky, obnovení a dopad odvolání souhlasu, blok očekávaných zdrojů pacienta, hlavičku pro Open Food Facts, B+ nanečisto, texty omezení dávky a metodiku snapshotů. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o dohledu, reportu, souhlasech a B+

Testy nedokládají, že dohled, report ani výpočty fungují v provozu. Dokládají jen konkrétní hodnoty, texty HTML a zdrojů a odpovědi funkcí nad syntetickými daty, falešnými session a náhradami přes `monkeypatch`; jen modul 3 počítá s testovací databází z conftestu. Příklady:

- [Modul 1, případ 1](#symbol-28d3ec37c09b1dad): noční okno 22–8 h se počítá v zóně pacienta, pro New York jinak než pro Prahu.
- [Modul 1, případ 5](#symbol-11db1d99b6d1c6ee): pacient bez zóny má po vyjmutí doložení zdroje stejný výsledek jako dosavadní volání s Prahou.
- [Modul 1, případ 15](#symbol-a1310e46234ac165): zdroj dohledu neobsahuje jména alarmové cesty ani bolusu (textová kontrola).
- [Modul 2, případ 9](#symbol-e6d85289fad058fa): CV 40 % má na kartě, v KPI, v tabulkách snapshotů a měsíců i v řádku statistik žlutou `#F9A825`.
- [Modul 2, případ 36](#symbol-bb084d7e738a40d1): u pediatrie report neukazuje cíle D8-8 pro dospělé.
- [Modul 3, případ 1](#symbol-66ee43fed8613bd5): s ručním měřením 9,0 a Dexcomem 6,0 v čase jídla se druhý vzestup nezapočte (0/3).
- [Modul 3, případ 9](#symbol-40762ecb30818ff5): velikost druhé dávky jde jen z historie dávek a přepočítá se na porci.
- [Modul 4, případ 1](#symbol-c4adf3d2497c09c3): brána souhlasu pro serverový sběr zůstává propustná ve čtyřech stavech.
- [Modul 4, případ 13](#symbol-3e4283750dec396e): bez souhlasu, ale bez aktivní integrace se obnovení nenabízí.
- [Modul 5, případ 13](#symbol-6f45ded98cbd5da6): u Garminu rozhoduje nejstarší známá metrika a blok jmenuje, co nechodí.
- [Modul 6, případ 3](#symbol-9ecf2d1d11cadb51): zdroj zamčený souhlasem jde odvoláním i odpojit, nebo má výjimku s důvodem.
- [Modul 7, případ 2](#symbol-d35da353223ba2c8): diakritika v kontaktu pro Open Food Facts se převede, ne zahodí.
- [Modul 8, případ 8](#symbol-5717df32acba81d5): B+ neodečte víc než zaokrouhlený IOB na 100 000 pseudonáhodných vzorcích.
- [Modul 9, případ 5](#symbol-1905226372a1ce27): vedlejší záložka návrhu dostane upozornění 40 % TDD, dávky beze změny.
- [Modul 10, případ 1](#symbol-77707323e0b74860): mezi snapshoty s jinou metodikou výpočtu procent není šipka změny.

Většina případů volá produkční funkce přímo, bez HTTP klienta; HTML reportu se kontroluje jako text. Modul 7 posílá požadavek skutečným klientem `httpx`, ale jen do paměťového transportu, bez sítě. Testovací klíče, hesla, e-maily a připojovací řetězec ze zdroje se na této stránce neopisují.

V souborech je 321 evidovaných identit: 165 terminálních test cases, 144 vlastních pomocných definic (74 definic nejvyšší úrovně včetně fixture a tříd, 36 metod tříd a 34 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 2 vnořené lambdy (0 v případech, 2 v helperech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, dávky a IOB v jednotkách U, TIR, TBR, CV a podíly v %, čas v minutách, hodinách a dnech (UTC nebo místní čas zóny), barvy jako hexadecimální kódy CSS. Čísla v testech jsou syntetická vstupní data nebo očekávané hodnoty; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost prahů. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí; B+ v modulu 8 je podle docstringu srovnávací výpočet nanečisto.

- [CALC-REPORT-PRAHY](../../medicina/report-prahy.md) — prezentační pravidla a barvy serverového reportu (modul 2).
- [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md) — rozpoznání druhého vzestupu a historie druhé dávky (modul 3).
- [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md) — očekávání a čerstvost zdrojů pacienta (modul 5).
- [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md) a [CALC-MEAL-SPLIT](../../medicina/rozpad-historicke-davky.md) — B+ nanečisto a rozpad dávky na jídlo a korekci (modul 8).
- [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md) — dávka po G4 a G2 a oddělené upozornění 40 % TDD (modul 9).
- [CALC-REPORT-SNIMKY](../../technika/report-snimky.md) a [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md) — tabulka metrik mezi snapshoty a payload snapshotu (modul 10).

Moduly 1, 4, 6 a 7 kontrolují noční okno dohledu, souhlasy, odpojení integrací a hlavičku požadavku; jejich přijaté reference CALC ID nemají, proto tyto případy uvádějí důvod bez karty. Totéž platí pro kontroly překladových klíčů, konstant a textu zdroje. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_nocni_okno_zona_pacienta_2026_09_23.py`

**Zdroj:** `backend/tests/test_nocni_okno_zona_pacienta_2026_09_23.py`

Serverový modul podle docstringu zamyká rozhodnutí majitele z 23. 9. 2026: noční okno dohledu (kdy se tlumí hlášení, že data nechodí) se počítá v časové zóně pacienta, ne natvrdo v Praze. Volá [`night_window`](../backend/dohled-pacientu.md#symbol-5dd52d8edc16b98a), [`is_night`](../backend/dohled-pacientu.md#symbol-f39e99c092c9c029), [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099), [`resolve_patient_zone`](../backend/dohled-pacientu.md#symbol-e74107c656ae3580), [`resolve_patient_zones`](../backend/dohled-pacientu.md#symbol-845d4d2c13e6a0b8) a [`_union_night_window`](../backend/dohled-pacientu.md#symbol-2a01677671f21c4a) ze `services/patient_ops_service.py`; práh bere z výchozí instance [`Thresholds`](../backend/dohled-pacientu.md#symbol-136af499dd447ac6) (konstanta `TH`). Bez databáze: falešné session tvoří třídy [`_Rows`](#symbol-14efa93f50827673), [`_Db`](#symbol-ccdfb35f8aa3d2a2) a [`_BoomDb`](#symbol-b5646dbad467ada1), čas skládá [`_utc`](#symbol-bc682a450b273e44) a zdravý heartbeat [`_healthy_hb`](#symbol-9c8334e02913b840). Konstanty `NEW_YORK`, `TOKYO`, `TH` a `BACKEND_ROOT` nemají vlastní identitu. Před importem aplikace nastaví přes `os.environ.setdefault` testovací `DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` a `ENVIRONMENT` (jen když v prostředí chybí); hodnoty se neopisují. Vlastní fixture [`setup_schema`](#symbol-de65614ffae58aa1) přepisuje databázovou fixture conftestu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (conftest popisuje přijatá reference W2-01). Případy jsou synchronní; asynchronní produkční funkce volají přes `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-28d3ec37c09b1dad"></a>
#### 1. Okno pacienta v New Yorku je jeho noc, ne pražská

**ID:** `SYMBOL-28d3ec37c09b1dad` · **Funkce:** `84–94` · **Původní název:** `test_okno_pacienta_v_new_yorku_je_jeho_noc_ne_prazska`

**Příprava:** Čas 23. 9. 2026 12:00 UTC (podle komentáře 08:00 v New Yorku); okno 22–8 h pro New York a pro Prahu.

**Požadovaný assert contract:** Newyorské okno je 23. 9. 02:00 až 12:00 UTC, pražské 22. 9. 20:00 až 23. 9. 06:00 UTC a obě dvojice se liší.

**Meze:** Jeden okamžik, výslovné hodiny 22 a 8. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-c39791bd6e6a5da5"></a>
#### 2. Zda je noc, se bere v zóně pacienta

**ID:** `SYMBOL-c39791bd6e6a5da5` · **Funkce:** `97–103` · **Původní název:** `test_je_ted_noc_se_bere_v_zone_pacienta`

**Příprava:** Čas 23. 9. 2026 03:00 UTC.

**Požadovaný assert contract:** `is_night` vrátí `True` pro Prahu a New York a `False` pro Tokio.

**Meze:** Jeden okamžik, výchozí hodiny okna. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-4f42a6921feb0cdc"></a>
#### 3. Vyhodnocení pacienta použije jeho zónu pro okno i práh

**ID:** `SYMBOL-4f42a6921feb0cdc` · **Funkce:** `106–123` · **Původní název:** `test_evaluate_patient_pouzije_zonu_pacienta_pro_okno_a_prah`

**Příprava:** Čas 23. 9. 2026 03:00 UTC; poslední CGM o 60 s mladší, než je denní kritický práh díry; prázdné noční časy; zdravý heartbeat z [`_healthy_hb`](#symbol-9c8334e02913b840); `evaluate_patient` pro Tokio a New York se zdrojem zóny `patient`.

**Požadovaný assert contract:** Pole `night_window.tz` je Asia/Tokyo, resp. America/New_York, a okna se liší. Jen když je noční kritický práh díry menší než denní, požaduje stav `critical` pro New York a jiný než `critical` pro Tokio.

**Meze:** Porovnání stavů je podmíněné hodnotami prahů z `Thresholds()`; při opačném vztahu prahů se stavy neověřují. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-e835b84de1c2e127"></a>
#### 4. Pacient bez zóny dostane Prahu jako doložený fallback

**ID:** `SYMBOL-e835b84de1c2e127` · **Funkce:** `134–137` · **Dekorátor:** ř. 133 · **Původní název:** `test_pacient_bez_zony_dostane_prahu_jako_dolozeny_fallback`

**Příprava:** Parametrizace `raw`: `None`, prázdný řetězec a tři mezery.

**Požadovaný assert contract:** `resolve_patient_zone` vrátí právě objekt `PRAGUE` a zdroj `TZ_SOURCE_FALLBACK`.

**Meze:** Tři vstupy, log se nekontroluje. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-11db1d99b6d1c6ee"></a>
#### 5. Pacient bez zóny má výsledek shodný s dosavadním

**ID:** `SYMBOL-11db1d99b6d1c6ee` · **Funkce:** `140–156` · **Původní název:** `test_pacient_bez_zony_ma_bit_identicky_vysledek_s_dneskem`

**Příprava:** Čas 23. 9. 2026 01:00 UTC; 30 časů CGM po 5 min; zóna z `resolve_patient_zone(None)`; druhé volání `evaluate_patient` jen s `tz=PRAGUE` bez zdroje zóny (podle komentáře volání jako před 23. 9.).

**Požadovaný assert contract:** Po vyjmutí `tz_source` z `night_window` (u nového volání `TZ_SOURCE_FALLBACK`, u starého `None`) jsou oba výsledky rovné a `night_window.tz` je Europe/Prague.

**Meze:** Jeden okamžik a jedna sada dat. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-1298eacd86f1c8bf"></a>
#### 6. Okno bez zóny je přesně pražské

**ID:** `SYMBOL-1298eacd86f1c8bf` · **Funkce:** `159–163` · **Původní název:** `test_okno_bez_zony_je_presne_to_prazske`

**Příprava:** Čas 23. 9. 2026 12:00 UTC; zóna z `resolve_patient_zone(None)`.

**Požadovaný assert contract:** `night_window` s touto zónou se rovná oknu pro `PRAGUE` i oknu bez parametru zóny.

**Meze:** Jeden okamžik. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-a04d2e8f5175242e"></a>
#### 7. Neznámá zóna nespadne, použije Prahu a zaloguje

**ID:** `SYMBOL-a04d2e8f5175242e` · **Funkce:** `175–183` · **Dekorátor:** ř. 174 · **Původní název:** `test_neznama_zona_nespadne_pouzije_prahu_a_zaloguje`

**Příprava:** Parametrizace `raw`: `Mars/Olympus`, `GMT+2foo`, `Europe/Praha` a `42`; `caplog` na úrovni WARNING loggeru `services.patient_ops_service`; štítek `P-abcdef`.

**Požadovaný assert contract:** Výsledek je `PRAGUE` se zdrojem `TZ_SOURCE_FALLBACK`; mezi záznamy je aspoň jeden s textem „neznámou časovou zónu“, první takový obsahuje štítek a neobsahuje znak `@`.

**Meze:** Kontroluje jen první odpovídající záznam logu. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-c517d84973b19d0f"></a>
#### 8. Platná zóna se neloguje a má zdroj patient

**ID:** `SYMBOL-c517d84973b19d0f` · **Funkce:** `186–191` · **Původní název:** `test_platna_zona_se_neloguje_a_je_patient`

**Příprava:** Vstup `America/New_York` s mezerou na začátku i na konci řetězce; `caplog` jako v předchozím případu.

**Požadovaný assert contract:** Zóna má klíč America/New_York, zdroj je `TZ_SOURCE_PATIENT` a žádný záznam logu neobsahuje „časovou zónu“.

**Meze:** Jedna zóna. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-35ccf095dfb3fe00"></a>
#### 9. Zóny pacientů jedním dotazem ve třech stavech

**ID:** `SYMBOL-35ccf095dfb3fe00` · **Funkce:** `215–222` · **Původní název:** `test_zony_vsech_pacientu_jednim_dotazem_tri_stavy`

**Příprava:** Falešná session [`_Db`](#symbol-ccdfb35f8aa3d2a2) vrací řádky (1, America/New_York), (2, `None`) a (3, Mars/Olympus); `resolve_patient_zones` pro ID 1 až 4 přes `asyncio.run`.

**Požadovaný assert contract:** Pacient 1 má (`NEW_YORK`, `TZ_SOURCE_PATIENT`); pacienti 2, 3 a 4 (bez řádku) mají (`PRAGUE`, `TZ_SOURCE_FALLBACK`).

**Meze:** Falešná session nehodnotí text dotazu; že jde o jediný dotaz, případ nepočítá. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-cf9dc638e0d1ce38"></a>
#### 10. Spadlý dotaz na zóny neshodí dohled a dá Prahu

**ID:** `SYMBOL-cf9dc638e0d1ce38` · **Funkce:** `225–229` · **Původní název:** `test_spadly_dotaz_na_zony_neshodi_dohled_a_da_prahu_vsem`

**Příprava:** Session [`_BoomDb`](#symbol-b5646dbad467ada1) při `execute` vyhodí `RuntimeError`; `resolve_patient_zones` pro ID 1 a 2; `caplog` WARNING.

**Požadovaný assert contract:** Výsledek je slovník, kde oba pacienti mají (`PRAGUE`, `TZ_SOURCE_FALLBACK`), a některý záznam logu obsahuje „nepodařilo načíst“.

**Meze:** Dva pacienti. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-08c5929a572cea1a"></a>
#### 11. Sjednocené okno pro dotaz pokrývá zóny a pro Prahu je stejné

**ID:** `SYMBOL-08c5929a572cea1a` · **Funkce:** `232–240` · **Původní název:** `test_sjednocene_okno_pro_dotaz_pokryva_vsechny_zony_a_pro_prahu_je_stejne`

**Příprava:** Čas 23. 9. 2026 12:00 UTC; interní `_union_night_window` pro samotnou Prahu a pro Prahu, New York a Tokio.

**Požadovaný assert contract:** Pro samotnou Prahu se rovná `night_window(now)`; pro tři zóny začíná nejpozději na začátku a končí nejdříve na konci okna každé z nich.

**Meze:** Tři zóny a jeden okamžik. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-94ec9e92aebc38cc"></a>
#### 12. Pražská noc přechodu na letní čas má 9 hodin

**ID:** `SYMBOL-94ec9e92aebc38cc` · **Funkce:** `250–257` · **Původní název:** `test_prazska_noc_prechodu_na_letni_cas_ma_9_hodin_a_konci_v_8_lokalne`

**Příprava:** Čas 29. 3. 2026 08:00 UTC; okno pro Prahu.

**Požadovaný assert contract:** Začátek je 28. 3. 21:00 UTC, konec 29. 3. 06:00 UTC, délka 9 h a místní hodiny začátku a konce jsou 22 a 8.

**Meze:** Jeden přechod času. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-446b19d5cab62846"></a>
#### 13. Pražská noc přechodu na zimní čas má 11 hodin

**ID:** `SYMBOL-446b19d5cab62846` · **Funkce:** `260–265` · **Původní název:** `test_prazska_noc_prechodu_na_zimni_cas_ma_11_hodin`

**Příprava:** Čas 25. 10. 2026 09:00 UTC; okno pro Prahu.

**Požadovaný assert contract:** Délka okna je 11 h a místní hodiny konce a začátku jsou 8 a 22.

**Meze:** Přesné časy začátku a konce v UTC neověřuje. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-e413cd334d6b41dc"></a>
#### 14. Newyorská noc přechodu na zimní čas sedí na místní hodiny

**ID:** `SYMBOL-e413cd334d6b41dc` · **Funkce:** `268–275` · **Původní název:** `test_newyorska_noc_prechodu_na_zimni_cas_sedi_na_stenove_hodiny`

**Příprava:** Čas 1. 11. 2026 15:00 UTC; okno pro New York.

**Požadovaný assert contract:** Začátek je 1. 11. 02:00 UTC, konec 1. 11. 13:00 UTC, délka 11 h a místní hodiny 22 a 8.

**Meze:** Jeden přechod času. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

<a id="symbol-a1310e46234ac165"></a>
#### 15. Dohled nesahá na alarmovou cestu ani na bolus

**ID:** `SYMBOL-a1310e46234ac165` · **Funkce:** `286–294` · **Původní název:** `test_dohled_nesaha_na_alarmovou_cestu_ani_na_bolus`

**Příprava:** Čte jako text `backend/services/patient_ops_service.py`.

**Požadovaný assert contract:** Zdroj neobsahuje žádný z deseti řetězců: `worst_case_per_source`, `get_alarm_worst_case`, `cgm_source_priority`, `notification_service`, `send_notification`, `proactive_alerts`, `suggest_bolus`, `calculate_bolus`, `bolus_calculator` a `GlucoseReading.value`.

**Meze:** Textová kontrola podřetězců, ne analýza volání. Vazba: bez CALC karty (případ kontroluje text zdroje, překladové klíče nebo konstanty, ne výpočet).

<a id="symbol-bae58b13273b10ba"></a>
#### 16. Alarmová cesta nezná dohled ani jeho noční okno

**ID:** `SYMBOL-bae58b13273b10ba` · **Funkce:** `297–302` · **Původní název:** `test_alarmova_cesta_nezna_dohled_ani_jeho_nocni_okno`

**Příprava:** Čte jako text `services/cgm_source_priority.py` a `repositories/glucose_reading_repo.py`.

**Požadovaný assert contract:** Ani jeden soubor neobsahuje `patient_ops_service`, `night_window`, `resolve_patient_zone` ani `TZ_SOURCE_`.

**Meze:** Textová kontrola dvou souborů; produkční soubory se v tomto balíku nečetly. Vazba: bez CALC karty (případ kontroluje text zdroje, překladové klíče nebo konstanty, ne výpočet).

<a id="symbol-36cb67085a1c468f"></a>
#### 17. Zóna je jen doložení a nevstupuje do stavu ani důvodů

**ID:** `SYMBOL-36cb67085a1c468f` · **Funkce:** `305–315` · **Původní název:** `test_zona_je_dolozeni_a_nevstupuje_do_stavu_ani_duvodu`

**Příprava:** Čas 23. 9. 2026 12:00 UTC; CGM před 3 min; noční časy 1 až 11 h zpět; zdravý heartbeat; zóna New York; zdroj zóny postupně `patient`, `fallback` a `None`.

**Požadovaný assert contract:** Pole `night_window.tz_source` se rovná předanému zdroji, žádný důvod v `reasons` neobsahuje podřetězec `tz` ani `zon` a stav patří do `ops.STATE_ORDER`.

**Meze:** Stavy mezi zdroji zóny přímo neporovnává. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-nocni-okno-zona-pacienta-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_nocni_okno_zona_pacienta_2026_09_23.py` · **Umístění:** `1–320` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring uvádí spuštění bez databáze s `--noconftest`. Importuje `asyncio`, `logging`, `os`, `ZoneInfo`, `pytest`, modul `patient_ops_service` jako `ops` a z něj `PRAGUE`, `TZ_SOURCE_FALLBACK`, `TZ_SOURCE_PATIENT`, [`Thresholds`](../backend/dohled-pacientu.md#symbol-136af499dd447ac6), [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099), [`is_night`](../backend/dohled-pacientu.md#symbol-f39e99c092c9c029), [`night_window`](../backend/dohled-pacientu.md#symbol-5dd52d8edc16b98a), [`resolve_patient_zone`](../backend/dohled-pacientu.md#symbol-e74107c656ae3580) a [`resolve_patient_zones`](../backend/dohled-pacientu.md#symbol-845d4d2c13e6a0b8).

<a id="symbol-de65614ffae58aa1"></a>
#### `setup_schema`

**ID:** `SYMBOL-de65614ffae58aa1` · **Umístění:** `55–57` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); podle docstringu přepisuje stejnojmennou automatickou fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), protože modul databázi nepotřebuje. Jménem ji žádný případ nežádá.

<a id="symbol-bc682a450b273e44"></a>
#### `_utc`

**ID:** `SYMBOL-bc682a450b273e44` · **Umístění:** `60–61` · **Role:** pomocná definice

Vstup: poziční složky data a času. Vrátí `datetime` v UTC. Podle výskytu jména ve zdroji ho používá 10 ze 17 případů modulu (č. 1, 2, 3, 5, 6, 11, 12, 13, 14, 17).

<a id="symbol-9c8334e02913b840"></a>
#### `_healthy_hb`

**ID:** `SYMBOL-9c8334e02913b840` · **Umístění:** `64–74` · **Role:** pomocná definice

Vstup: čas `now`. Vrátí slovník heartbeatu telefonu: přijatý 2 min před `now`, zapnutý monitoring, poslední zdroj `dexcom`, kanál obchází nerušit, povolené notifikace, neomezená baterie a přesné alarmy, `watchdog_fired_at` `None`. Podle výskytu jména ve zdroji ho používají 3 ze 17 případů modulu (č. 3, 5, 17).

<a id="symbol-14efa93f50827673"></a>
#### `_Rows`

**ID:** `SYMBOL-14efa93f50827673` · **Umístění:** `194–199` · **Role:** pomocná definice

Atrapa výsledku dotazu s metodou `all`. Podle výskytu jména ve zdroji ho žádný ze 17 případů modulu nevolá přímo; používá ho helper [`_Db`](#symbol-ccdfb35f8aa3d2a2).

<a id="symbol-0c6ae0f9f263f847"></a>
#### `_Rows.__init__` (metoda)

**ID:** `SYMBOL-0c6ae0f9f263f847` · **Umístění:** `195–196` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-14efa93f50827673)

Uloží předané řádky.

<a id="symbol-f5d25511f477a2e1"></a>
#### `_Rows.all` (metoda)

**ID:** `SYMBOL-f5d25511f477a2e1` · **Umístění:** `198–199` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-14efa93f50827673)

Vrátí uložené řádky.

<a id="symbol-ccdfb35f8aa3d2a2"></a>
#### `_Db`

**ID:** `SYMBOL-ccdfb35f8aa3d2a2` · **Umístění:** `202–207` · **Role:** pomocná definice

Falešná session vracející předané řádky. Podle výskytu jména ve zdroji ho používá 1 ze 17 případů modulu (č. 9).

<a id="symbol-89fcba19eea84673"></a>
#### `_Db.__init__` (metoda)

**ID:** `SYMBOL-89fcba19eea84673` · **Umístění:** `203–204` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-ccdfb35f8aa3d2a2)

Uloží předané řádky.

<a id="symbol-38798cbe5f002a89"></a>
#### `_Db.execute` (metoda)

**ID:** `SYMBOL-38798cbe5f002a89` · **Umístění:** `206–207` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-ccdfb35f8aa3d2a2)

Asynchronní; argumenty ignoruje a vrátí [`_Rows`](#symbol-14efa93f50827673) s uloženými řádky.

<a id="symbol-b5646dbad467ada1"></a>
#### `_BoomDb`

**ID:** `SYMBOL-b5646dbad467ada1` · **Umístění:** `210–212` · **Role:** pomocná definice

Falešná session, jejíž dotaz vždy selže. Podle výskytu jména ve zdroji ho používá 1 ze 17 případů modulu (č. 10).

<a id="symbol-dbf3735d54d0d53a"></a>
#### `_BoomDb.execute` (metoda)

**ID:** `SYMBOL-dbf3735d54d0d53a` · **Umístění:** `211–212` · **Role:** pomocná definice · **Vlastník:** [`_BoomDb`](#symbol-b5646dbad467ada1)

Asynchronní; vyhodí `RuntimeError` s textem o chybějící tabulce `user_profiles`.

## Modul 2: `test_o1_barvy_2026_10_06.py`

**Zdroj:** `backend/tests/test_o1_barvy_2026_10_06.py`

Serverový modul O-1 ze 6. 10. 2026 podle docstringu dorovnává barvy HTML reportu před vydáním 1.37.6; každý bod O-1.1 až O-1.6 má vlastní oddíl. Report skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) z dat [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) (s [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb), [`ReportInsulinData`](../backend/report-wearable-schema.md#symbol-f93a8d3e7920a603) a [`ReportDataQuality`](../backend/report-wearable-schema.md#symbol-6936fc07e48eeb0c)). Vstupní data skládají vlastní helpery [`_o11_render`](#symbol-f444871aa9b84a14), [`_o12_render`](#symbol-a971f6f1275cf47c), [`_o13_render`](#symbol-b8b974f27cfe4a98), [`_o14_render`](#symbol-a5c8f2a72bda3cce) a [`_o16_render`](#symbol-6294f17d0119cb8b); oddíl O-1.5 používá importovaný helper [`_render`](backend-report-d8-zamer-wearables-deid-a-pizza-efekt.md#symbol-7dc09fc89f98146b) pod jménem `_o15_render` a seznam citací `ZDROJE` ze `services/report_zdroje.py`. Kontrolu, že anglický report neobsahuje češtinu, dělá importovaný [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13). Konstanty `O12_ZLUTA`, `O12_ZELENA`, `O12_STARE`, `O13_LOCALES`, `O13_1_NOVE`, `O13_1_STARE`, `O13_15_RAM`, `O14_NOVY`, `O15_CS_ZAKAZANE`, `O15_EN_ZAKAZANE`, `O15_CARY`, `O16_NEUTRAL` a `O16_HODNOTICI` nemají vlastní identitu. Případy hledají v HTML přesné řetězce stylů a tříd; barvy jsou hexadecimální kódy CSS. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (conftest popisuje přijatá reference W2-01). Případy jsou synchronní, bez databáze. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-19b75d5a77a41d0b"></a>
#### 1. TIR 65 % se standardním cílem má žlutý řádek, ne oranžový

**ID:** `SYMBOL-19b75d5a77a41d0b` · **Funkce:** `57–64` · **Původní název:** `test_o11_tir_65_standard_radek_zlute_ne_hl_2026_10_06`

**Příprava:** Report z [`_o11_render`](#symbol-f444871aa9b84a14) s TIR 65 % a cílem 3,9–10,0 mmol/l.

**Požadovaný assert contract:** HTML obsahuje řádek TIR s třídou `tgtmiss`, hodnotou 65,0% a prahem `>= 70%` a za ním popisný řádek s třídou `dr tgtmiss`; řádek TIR s třídou `hl` v něm není a žádný řádek nalezený [`_o11_tir_radky`](#symbol-3d0e4f8c9a126c50) nemá `class="hl"` ani `class="dr w"`.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-34a35134fdcc0cf4"></a>
#### 2. CSS třídy tgtmiss jsou žluté a třída hl se nemění

**ID:** `SYMBOL-34a35134fdcc0cf4` · **Funkce:** `67–82` · **Původní název:** `test_o11_css_tgtmiss_zluta_hl_beze_zmeny_2026_10_06`

**Příprava:** Report z [`_o11_render`](#symbol-f444871aa9b84a14) s TIR 65 %.

**Požadovaný assert contract:** CSS obsahuje tři pravidla `tgtmiss` (pozadí `#FFF8E1`, levý okraj `#F9A825`, popisný řádek `#FFFDE7`), konstanta `TIR_NESPLNUJE_BARVA_D72` je `#F9A825`, pravidla `.hl` a `.dr.w` zůstávají a v pravidlech `tgtmiss` není žádná z barev `#FF9800`, `#E65100`, `#FFF3E0`, `#7B4700` a `#C62828`.

**Meze:** Počet pravidel `tgtmiss` hledá regulárním výrazem (přesně 3). Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-d6f86206bba86e7a"></a>
#### 3. Vlastní cíl s mezinárodním TIR 65 % má žlutý mezinárodní řádek

**ID:** `SYMBOL-d6f86206bba86e7a` · **Funkce:** `85–92` · **Původní název:** `test_o11_vlastni_cil_mezinarodni_65_zlute_2026_10_06`

**Příprava:** Report s TIR 90 %, vlastním cílem 3,9–13,0 a mezinárodním TIR 65 %.

**Požadovaný assert contract:** Řádek „TIR mezinárodní (3,9–10,0)“ s 65,0% má třídu `tgtmiss` a za ním `dr tgtmiss`; s třídou `hl` není; řádek vlastního cíle 3,9–13,0 s 90,0% je bez třídy.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-afa67e882142cd60"></a>
#### 4. TIR 75 % je bez zvýraznění

**ID:** `SYMBOL-afa67e882142cd60` · **Funkce:** `95–100` · **Původní název:** `test_o11_tir_75_bez_zvyrazneni_2026_10_06`

**Příprava:** Report s TIR 75 % a standardním cílem.

**Požadovaný assert contract:** Řádek TIR s 75,0% je bez třídy a popisný řádek má jen třídu `dr`; třídy `tgtmiss` ani `dr tgtmiss` v HTML nejsou.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-3042e98c6284063c"></a>
#### 5. Vlastní cíl s mezinárodním TIR 80 % je bez zvýraznění

**ID:** `SYMBOL-3042e98c6284063c` · **Funkce:** `103–106` · **Původní název:** `test_o11_vlastni_cil_mezinarodni_80_bez_zvyrazneni_2026_10_06`

**Příprava:** Report s TIR 60 %, vlastním cílem a mezinárodním TIR 80 %.

**Požadovaný assert contract:** Mezinárodní řádek s 80,0% je bez třídy a třída `tgtmiss` v HTML není.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-6059711e4ac67845"></a>
#### 6. TBR nad cílem dál zvýrazněné třídou hl

**ID:** `SYMBOL-6059711e4ac67845` · **Funkce:** `109–116` · **Původní název:** `test_o11_tbr_nad_cilem_dal_hl_2026_10_06`

**Příprava:** Report s TIR 65 % a TBR 8 %.

**Požadovaný assert contract:** Řádek „Pod 3,9 celkem“ s 8,0% má třídu `hl`, do 400 znaků za ním je popisný řádek `dr w` a řádek TIR má zároveň třídu `tgtmiss`.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-e8b7cd9b048cbd5e"></a>
#### 7. Anglický report má žlutý řádek TIR bez češtiny

**ID:** `SYMBOL-e8b7cd9b048cbd5e` · **Funkce:** `120–130` · **Dekorátor:** ř. 119 · **Původní název:** `test_o11_anglicky_report_zlute_bez_cestiny_2026_10_06`

**Příprava:** Parametrizace: standardní cíl s TIR 65 % a vlastní cíl s TIR 90 % a mezinárodním 65 %; jazyk `en`.

**Požadovaný assert contract:** Importovaný [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nenajde češtinu; mezi řádky TIR je právě jeden s třídou `tgtmiss` a obsahuje popisný řádek `dr tgtmiss`; řádek TIR s třídou `hl` není a CSS má pravidlo `.dr.tgtmiss`.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-6f84a832ea096bc3"></a>
#### 8. Konstanta žluté pro CV

**ID:** `SYMBOL-6f84a832ea096bc3` · **Funkce:** `198–199` · **Zmrazený rozsah (historie):** `193–194` · **Původní název:** `test_o12_konstanta_zluta_2026_10_06`

**Příprava:** Bez renderu.

**Požadovaný assert contract:** `CV_NESPLNUJE_BARVA_O1` se rovná `TIR_NESPLNUJE_BARVA_D72` a obě jsou `#F9A825`.

**Meze:** Kontroluje jen konstanty modulu `report_html`. Vazba: bez CALC karty (případ kontroluje text zdroje, překladové klíče nebo konstanty, ne výpočet).

<a id="symbol-e6d85289fad058fa"></a>
#### 9. CV 40 % je žluté na kartě, v KPI, snapshotech, měsících i tabulce

**ID:** `SYMBOL-e6d85289fad058fa` · **Funkce:** `203–224` · **Dekorátor:** ř. 202 · **Zmrazený rozsah (historie):** `198–218` · **Původní název:** `test_o12_cv_40_vsude_zlute_2026_10_06`

**Příprava:** Parametrizace jazyka `cs` a `en`; report z [`_o12_render`](#symbol-a971f6f1275cf47c) s CV 40 %.

**Požadovaný assert contract:** Karta CV má třídu `mc yellow` (ne `mc red`); barvy KPI CV z [`_o12_kpi_barvy`](#symbol-176967b87fd6c9e1) jsou neprázdné a jen `#F9A825`; buňky CV z [`_o12_cv_bunky`](#symbol-892ad42a64951eb5) jsou aspoň čtyři a jen žluté; řádek CV v tabulce „CGM Statistiky“ má třídu `tgtmiss` (v češtině s 40,0%) a `dr tgtmiss`, řádek s `hl` není; v barvách KPI a buněk není `#C62828` ani `#E65100`.

**Meze:** Komentář počítá pět buněk (2 snapshoty a 3 měsíce); kód požaduje aspoň čtyři. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-b4b8be6b25449d3d"></a>
#### 10. CV 30 % zůstává zelené

**ID:** `SYMBOL-b4b8be6b25449d3d` · **Funkce:** `228–238` · **Dekorátor:** ř. 227 · **Zmrazený rozsah (historie):** `222–231` · **Původní název:** `test_o12_cv_30_zelene_beze_zmeny_2026_10_06`

**Příprava:** Parametrizace jazyka; report s CV 30 %.

**Požadovaný assert contract:** Karta má třídu `mc green`, barvy KPI jsou jen `#2E7D32`, buněk CV je aspoň čtyři a jsou jen zelené, řádek CV je bez třídy s popisem `dr` a třída `tgtmiss` v HTML není.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-1bfe4104972b02af"></a>
#### 11. Anglický report s CV 40 % je bez češtiny

**ID:** `SYMBOL-1bfe4104972b02af` · **Funkce:** `241–244` · **Zmrazený rozsah (historie):** `234–237` · **Původní název:** `test_o12_anglicky_bez_cestiny_2026_10_06`

**Příprava:** Report s CV 40 % v jazyce `en`.

**Požadovaný assert contract:** Importovaný [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) vrátí prázdný seznam.

**Meze:** Barvy nekontroluje. Vazba: bez CALC karty (případ kontroluje text zdroje, překladové klíče nebo konstanty, ne výpočet).

<a id="symbol-b2dea793ae310866"></a>
#### 12. Rámeček dvou měřítek TIR je neutrální (funkce)

**ID:** `SYMBOL-b2dea793ae310866` · **Funkce:** `288–292` · **Zmrazený rozsah (historie):** `281–285` · **Původní název:** `test_o13_1_dve_meritka_tir_funkce_neutralni_2026_10_06`

**Příprava:** Volá [`build_tir_scale_note`](../backend/report-prahy.md#symbol-d7d66fe786673994) s TIR pacienta 90 %, rozmezím 3,9–13,0, mezinárodním TIR 75 % a 4000 čteními.

**Požadovaný assert contract:** Výstup obsahuje neutrální styl `O13_1_NOVE` (pozadí `#ECEFF1`, okraj `#607D8B`), neobsahuje dřívější zelený `O13_1_STARE` a obsahuje větu „TIR se v tomto reportu uvádí ve dvou měřítkách.“

**Meze:** Jedna sada vstupů. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-22ac73e605571ffa"></a>
#### 13. Rámeček dvou měřítek TIR je neutrální v reportu

**ID:** `SYMBOL-22ac73e605571ffa` · **Funkce:** `296–300` · **Dekorátor:** ř. 295 · **Zmrazený rozsah (historie):** `289–293` · **Původní název:** `test_o13_1_dve_meritka_tir_render_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; report z [`_o13_render`](#symbol-b8b974f27cfe4a98) bez doplňků.

**Požadovaný assert contract:** HTML obsahuje `O13_1_NOVE` a neobsahuje `O13_1_STARE`; v angličtině [`_o13_bez_cestiny`](#symbol-cbbe0fe4502ddf9a) nenajde češtinu.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-6b6a65dceedeb400"></a>
#### 14. Box pozdního jídla je neutrální

**ID:** `SYMBOL-6b6a65dceedeb400` · **Funkce:** `312–327` · **Dekorátor:** ř. 311 · **Zmrazený rozsah (historie):** `305–320` · **Původní název:** `test_o13_2_pozdni_jidlo_box_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; report s doplňkem z [`_o13_ew`](#symbol-939816d911a6d92b) (4 dny pozdního jídla, 75 % a 60 % nočních hyper).

**Požadovaný assert contract:** HTML obsahuje box s pozadím `#ECEFF1`, okrajem `#607D8B` a textem `#455A64` začínající „4×“; dřívější oranžový styl v HTML není a úsek boxu do `</div>` neobsahuje `#FFF3E0`, `#E65100` ani `#BF360C`. V češtině box obsahuje text o pozdním jídle po 19:00 s 60 % a štítek „pravidlo GlucoBite)“, v angličtině HTML neobsahuje češtinu.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-9afd0c9fad1ce030"></a>
#### 15. Karta klidového dechu je neutrální

**ID:** `SYMBOL-9afd0c9fad1ce030` · **Funkce:** `350–353` · **Dekorátor:** ř. 348–349 · **Zmrazený rozsah (historie):** `340–343` · **Původní název:** `test_o13_3_klidovy_dech_karta_neutralni_2026_10_06`

**Příprava:** Dvojí parametrizace: jazyk a příznak „vyšší než baseline“ `True` i `False`; doplněk z [`_o13_dech`](#symbol-0524da8b17779202) s průměrem 16,4.

**Požadovaný assert contract:** Karta nalezená [`_o13_dech_karta`](#symbol-def5426305362b57) má barvu okraje i čísla `#455A64`.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-99690e0f97ddf705"></a>
#### 16. Klidový dech, o kterém nelze rozhodnout, zůstává šedý

**ID:** `SYMBOL-99690e0f97ddf705` · **Funkce:** `356–358` · **Zmrazený rozsah (historie):** `346–348` · **Původní název:** `test_o13_3_klidovy_dech_nelze_rozhodnout_seda_zustava_2026_10_06`

**Příprava:** Doplněk dechu s příznakem `None`, jazyk `cs`.

**Požadovaný assert contract:** Okraj i číslo karty mají `#9E9E9E`.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-e12ed56f257b0711"></a>
#### 17. Box „vyšší než baseline“ je neutrální

**ID:** `SYMBOL-e12ed56f257b0711` · **Funkce:** `362–370` · **Dekorátor:** ř. 361 · **Zmrazený rozsah (historie):** `352–360` · **Původní název:** `test_o13_4_dech_vyssi_nez_baseline_box_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; doplněk dechu s příznakem `True`.

**Požadovaný assert contract:** HTML obsahuje box s pozadím `#ECEFF1`, okrajem `#607D8B` a textem `#455A64` a neobsahuje dřívější styl s `#FFF3E0` a `#FF9800`; v češtině je v HTML věta „Je to popis dat, ne diagnóza.“, v angličtině není čeština.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-f4d2f3f833583e5f"></a>
#### 18. Karta průměrného overridu má třídu mc neutral

**ID:** `SYMBOL-f4d2f3f833583e5f` · **Funkce:** `375–384` · **Dekorátor:** ř. 374 · **Zmrazený rozsah (historie):** `365–373` · **Původní název:** `test_o13_5_prumerny_override_mc_neutral_2026_10_06`

**Příprava:** Parametrizace jazyka; doplněk asistenta bolusu s průměrným overridem 1,5.

**Požadovaný assert contract:** Karta s hodnotou +1,5 U (v angličtině +1.5 U) má třídu `neutral` a CSS obsahuje `.mc.neutral` s okrajem `#607D8B`.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-a11b6266df4dcb15"></a>
#### 19. Denní karty bez hypa mají neutrální značku

**ID:** `SYMBOL-a11b6266df4dcb15` · **Funkce:** `389–396` · **Dekorátor:** ř. 388 · **Zmrazený rozsah (historie):** `378–385` · **Původní název:** `test_o13_6_denni_karty_bez_hypo_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; report bez doplňků.

**Požadovaný assert contract:** V 700 znacích JavaScriptu denních karet od větve `d.has_hypo` není zelená značka `#4CAF50`, je tam značka `#455A64` a šedá `#9E9E9E` zůstává.

**Meze:** Kontroluje text vloženého JavaScriptu, ne jeho běh. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-5183529a97841278"></a>
#### 20. Věta „Žádné hypo příhody“ je neutrální

**ID:** `SYMBOL-5183529a97841278` · **Funkce:** `401–408` · **Dekorátor:** ř. 400 · **Zmrazený rozsah (historie):** `390–397` · **Původní název:** `test_o13_7_zadne_hypo_prihody_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; doplněk bez hyp, s detekovaným ranním vzestupem (podle komentáře se sekce hyp pak kreslí).

**Požadovaný assert contract:** HTML neobsahuje odstavec s barvou `#4CAF50`, obsahuje odstavec s `#455A64` a v češtině přesně „Žádné hypo příhody.“

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-4c66f1ce9aaf9bd0"></a>
#### 21. Souhrn bez hypoglykémií je neutrální

**ID:** `SYMBOL-4c66f1ce9aaf9bd0` · **Funkce:** `413–419` · **Dekorátor:** ř. 412 · **Zmrazený rozsah (historie):** `402–408` · **Původní název:** `test_o13_8_souhrn_zadne_hypoglykemie_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; doplněk s prázdným seznamem hyp.

**Požadovaný assert contract:** Dřívější zelený styl v HTML není, neutrální blok `#455A64` se značkou ✓ je a v češtině pokračuje větou „Žádné hypoglykemické příhody v tomto období.“

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-f307561e3c8c6a7d"></a>
#### 22. Věta bez post-cvičební hyperglykémie je neutrální

**ID:** `SYMBOL-f307561e3c8c6a7d` · **Funkce:** `434–440` · **Dekorátor:** ř. 432–433 · **Zmrazený rozsah (historie):** `423–429` · **Původní název:** `test_o13_9_zadna_post_cviceni_hyper_neutralni_2026_10_06`

**Příprava:** Dvojí parametrizace: jazyk a počet hodnotitelných dní 4 a 3; doplněk z [`_o13_ex`](#symbol-cbabd2b6ef6b4855) bez TAR epizod po cvičení.

**Požadovaný assert contract:** Dřívější zelený styl není, neutrální blok `#455A64` je a v češtině pokračuje „Žádná post-cvičení hyperglykemie detekována (“.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-0bade6adfb5935d4"></a>
#### 23. Nadpis post-cvičebního TAR je neutrální

**ID:** `SYMBOL-0bade6adfb5935d4` · **Funkce:** `444–450` · **Dekorátor:** ř. 443 · **Zmrazený rozsah (historie):** `433–439` · **Původní název:** `test_o13_10_nadpis_post_cviceni_tar_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; doplněk z [`_o13_ex`](#symbol-cbabd2b6ef6b4855) se 4 dny.

**Požadovaný assert contract:** Nadpis má barvu `#37474F` a spodní okraj `#CFD8DC`; dřívější `#E65100` s `#FFE0B2` v HTML není; v češtině nadpis zní „Post-cvičení TAR“.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-7a7836113eb2ce2a"></a>
#### 24. Box o anaerobní zátěži v reportu není

**ID:** `SYMBOL-7a7836113eb2ce2a` · **Funkce:** `454–465` · **Dekorátor:** ř. 453 · **Zmrazený rozsah (historie):** `443–454` · **Původní název:** `test_o13_11_box_anaerobni_zatez_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; doplněk z [`_o13_ex`](#symbol-cbabd2b6ef6b4855).

**Požadovaný assert contract:** HTML neobsahuje neutrální box o anaerobní zátěži, větu „ne každé cvičení glykemii snižuje“, dřívější oranžový styl ani `#7B4700;line-height:1.6`; v angličtině není čeština.

**Meze:** Název případu mluví o neutrálním boxu; podle komentáře (R-1.5, 6. 10. 2026) byl box smazán a případ nyní požaduje jeho nepřítomnost. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-6f9b0bd66eb00e89"></a>
#### 25. TAR2 v kartě TAR bloku je neutrální

**ID:** `SYMBOL-6f9b0bd66eb00e89` · **Funkce:** `471–476` · **Dekorátor:** ř. 469–470 · **Zmrazený rozsah (historie):** `460–464` · **Původní název:** `test_o13_12_tar_blok_tar2_neutralni_2026_10_06`

**Příprava:** Dvojí parametrizace: jazyk a TAR2 0,0 a 6,0 %; blok z importovaného [`_hyper`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-9b11e8ea88c95c75) (večer, TAR 30 %).

**Požadovaný assert contract:** Hodnota TAR2 (v češtině s desetinnou čárkou) má barvu `#37474F` a styl s `#C62828` v HTML není.

**Meze:** Barvu samotné karty (podle komentáře dál semafor) nekontroluje. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-1ccfd4f1525af146"></a>
#### 26. Vrchol TAR epizody v tabulce je neutrální

**ID:** `SYMBOL-1ccfd4f1525af146` · **Funkce:** `487–491` · **Dekorátor:** ř. 486 · **Zmrazený rozsah (historie):** `475–478` · **Původní název:** `test_o13_13_tar_epizody_peak_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; jedna epizoda z [`_o13_tar_ep`](#symbol-0fccbebe9f2c62aa) s vrcholem 12,0.

**Požadovaný assert contract:** Buňka vrcholu má barvu `#37474F` a dřívější `#E65100` u ní není.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-14cfe473eb8687a5"></a>
#### 27. Počty v souhrnu TAR epizod jsou neutrální

**ID:** `SYMBOL-14cfe473eb8687a5` · **Funkce:** `495–508` · **Dekorátor:** ř. 494 · **Zmrazený rozsah (historie):** `482–495` · **Původní název:** `test_o13_14_tar_souhrn_pocty_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; jedna epizoda z [`_o13_tar_ep`](#symbol-0fccbebe9f2c62aa).

**Požadovaný assert contract:** Souhrn obsahuje neutrální dlaždice s počty 1 a 0 (okraj `#607D8B`, číslo `#37474F`), oranžová a červená dlaždice nejsou a modrá dlaždice nočních epizod s 0 zůstává.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-b4d526d041069c18"></a>
#### 28. Rám karet Den a Víkend je neutrální

**ID:** `SYMBOL-b4d526d041069c18` · **Funkce:** `518–532` · **Dekorátor:** ř. 517 · **Zmrazený rozsah (historie):** `505–518` · **Původní název:** `test_o13_15_karty_den_vikend_ram_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; doplněk `weekday_weekend` z importovaného [`_adv`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-171c20359e248da3) (TIR 75 %).

**Požadovaný assert contract:** Obě karty začínají neutrálním rámem `O13_15_RAM`; dřívější pozadí `#fffff0`, `#fffff5` a nadpis `#F57F17` v HTML nejsou; do 600 znaků od karty Víkend je TIR 45 % žlutě `#F9A825` a do 900 znaků od karty Den je pruh `#388E3C`.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-33264bfddab176be"></a>
#### 29. Vysvětlivka „Korekce před hypem“ je neutrální

**ID:** `SYMBOL-33264bfddab176be` · **Funkce:** `537–548` · **Dekorátor:** ř. 536 · **Zmrazený rozsah (historie):** `523–534` · **Původní název:** `test_o13_16_vysvetlivka_korekce_pred_hypem_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; jedna hypo událost z importovaného [`_hypo`](alarm-cgm-priorita-report-a-dexcom.md#symbol-a79fde1d78fbaf07) (2,5, 60 min, `Overcorrection`).

**Požadovaný assert contract:** HTML obsahuje vysvětlivku s pozadím `#f5f5f5` a okrajem `#607D8B`, neobsahuje dřívější styl s `#BF360C`; v češtině text „Korekce před hypem“, v angličtině bez češtiny.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-63f47679cc12ff2e"></a>
#### 30. Nezaznamenaný bazál má třídu kvality dat a opravený text

**ID:** `SYMBOL-63f47679cc12ff2e` · **Funkce:** `580–585` · **Zmrazený rozsah (historie):** `566–571` · **Původní název:** `test_o14_bazal_nezaznamenan_dq_a_bez_preklepu_2026_10_06`

**Příprava:** Report z [`_o14_render`](#symbol-a5c8f2a72bda3cce) s nulovým bazálem.

**Požadovaný assert contract:** HTML obsahuje `O14_NOVY` (třída `note dq`, text „Bazální inzulin nezaznamenán“), neobsahuje překlep „nezaznamnan“ ani `note bad` u bazálu.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-7bff9e659c4e0abe"></a>
#### 31. CSS note dq má barvu kvality dat a note bad zůstává

**ID:** `SYMBOL-7bff9e659c4e0abe` · **Funkce:** `588–591` · **Zmrazený rozsah (historie):** `574–577` · **Původní název:** `test_o14_css_note_dq_barva_kvality_dat_bad_beze_zmeny_2026_10_06`

**Příprava:** Report s nulovým bazálem.

**Požadovaný assert contract:** CSS obsahuje `.note.dq` s `#BF360C` a `.note.bad` s `#C62828`.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-67514e04d77ca911"></a>
#### 32. Zaznamenaný bazál nemá poznámku

**ID:** `SYMBOL-67514e04d77ca911` · **Funkce:** `594–597` · **Zmrazený rozsah (historie):** `580–583` · **Původní název:** `test_o14_bazal_zaznamenan_zadna_poznamka_2026_10_06`

**Příprava:** Report s bazálem 15 U denně.

**Požadovaný assert contract:** Třída `note dq` ani text „Bazální inzulin nezaznam“ v HTML nejsou.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-de06ad7df48a65d9"></a>
#### 33. Nízká glykémie nad cílem zůstává note bad

**ID:** `SYMBOL-de06ad7df48a65d9` · **Funkce:** `600–604` · **Zmrazený rozsah (historie):** `586–590` · **Původní název:** `test_o14_nizka_glykemie_dal_note_bad_2026_10_06`

**Příprava:** Report s nulovým bazálem a TBR 6 %.

**Požadovaný assert contract:** HTML obsahuje `note bad` s textem o nízké glykémii 6,0 % nad cílem a vedle něj `O14_NOVY`.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-cdcf4fb0f89daf29"></a>
#### 34. Nový a starý překladový klíč bazálu

**ID:** `SYMBOL-cdcf4fb0f89daf29` · **Funkce:** `607–613` · **Zmrazený rozsah (historie):** `593–599` · **Původní název:** `test_o14_klice_cs_en_novy_a_stary_zustava_2026_10_06`

**Příprava:** Importuje `locales.cs` a `locales.en`.

**Požadovaný assert contract:** Klíč `report.o1.bazal_nezaznamenan` má v češtině „Bazální inzulin nezaznamenán“ a v angličtině „Basal insulin not recorded“, anglický text se rovná starému klíči `report.p3b.basal_insulin_not_recorded` a starý klíč v češtině zůstává.

**Meze:** Kontroluje slovníky textů, ne report. Vazba: bez CALC karty (případ kontroluje text zdroje, překladové klíče nebo konstanty, ne výpočet).

<a id="symbol-67ebbc795b711f99"></a>
#### 35. Anglický report: bazál note dq, hypo note bad, bez češtiny

**ID:** `SYMBOL-67ebbc795b711f99` · **Funkce:** `616–621` · **Zmrazený rozsah (historie):** `602–607` · **Původní název:** `test_o14_anglicky_dq_bez_cestiny_2026_10_06`

**Příprava:** Report s nulovým bazálem a TBR 6 % v angličtině.

**Požadovaný assert contract:** HTML obsahuje `note dq` s „Basal insulin not recorded“, neobsahuje `note bad` u bazálu, obsahuje jinou `note bad` (hypo) a [`_o13_bez_cestiny`](#symbol-cbbe0fe4502ddf9a) nenajde češtinu.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-bb084d7e738a40d1"></a>
#### 36. Pediatrie je bez cílů D8-8 pro dospělé

**ID:** `SYMBOL-bb084d7e738a40d1` · **Funkce:** `666–677` · **Dekorátor:** ř. 663–665 · **Zmrazený rozsah (historie):** `652–663` · **Původní název:** `test_o15_pediatrie_bez_cilu_d8_8_2026_10_06`

**Příprava:** Dvojí parametrizace: BMI 17 a 27; jazyk s českým nebo anglickým seznamem zakázaných textů; render přes importovaný [`_render`](backend-report-d8-zamer-wearables-deid-a-pizza-efekt.md#symbol-7dc09fc89f98146b) s věkovou skupinou `pediatrie` (podle komentáře z [`vekova_skupina`](../backend/report-semafory.md#symbol-aa51dbab9fe302c4)).

**Požadovaný assert contract:** HTML neobsahuje žádný zakázaný text (věty, štítky WHO, ADA, AASM, 130/80) ani klíče čar `tkSysD88`, `tkDiaD88`, `hba1cCilD88` a `bmiWhoD88`; JavaScript grafů `bpTrendChart`, `hba1cTrendChart` a `bmiTrendChart` z [`_o15_js`](#symbol-dabbc31f0fdd8a74) má prázdné anotace a [`_o15_zdroj`](#symbol-9d0b8e13f995e5b0) nenajde citace LX5-01 až LX5-04 ani L4-21.

**Meze:** Kontroluje nepřítomnost vyjmenovaných textů, ne úplnost. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-3392e2664924c114"></a>
#### 37. Pediatrie: BMI jen jako číslo v hlavičce a kartě

**ID:** `SYMBOL-3392e2664924c114` · **Funkce:** `680–692` · **Zmrazený rozsah (historie):** `666–678` · **Původní název:** `test_o15_pediatrie_bmi_jen_cislo_hlavicka_a_karta_2026_10_06`

**Příprava:** Render pro pediatrii s BMI 17, jazyk `cs`.

**Požadovaný assert contract:** Hlavička obsahuje BMI 17,0; karta „Poslední BMI“ obsahuje 17,0 a neobsahuje „WHO“ ani „cit“; plátna tří grafů v HTML zůstávají (atribut `id`); zůstávají i věty o jídlech pod 10,0 za 2 h, o průměrné délce spánku 6,2 h a o čistých jídlech.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-e849b57e8cee001c"></a>
#### 38. Pediatrie v angličtině bez češtiny

**ID:** `SYMBOL-e849b57e8cee001c` · **Funkce:** `695–697` · **Zmrazený rozsah (historie):** `681–683` · **Původní název:** `test_o15_pediatrie_en_bez_cestiny_2026_10_06`

**Příprava:** Render pro pediatrii s BMI 17 v angličtině.

**Požadovaný assert contract:** Importovaný [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) (alias `_o15_czech_hits`) vrátí prázdný seznam.

**Meze:** Barvy ani cíle nekontroluje. Vazba: bez CALC karty (případ kontroluje text zdroje, překladové klíče nebo konstanty, ne výpočet).

<a id="symbol-592855bb6b743bc8"></a>
#### 39. Dospělý s BMI 27 beze změny

**ID:** `SYMBOL-592855bb6b743bc8` · **Funkce:** `702–717` · **Dekorátor:** ř. 700–701 · **Zmrazený rozsah (historie):** `688–703` · **Původní název:** `test_o15_dospely_bmi_27_beze_zmeny_2026_10_06`

**Příprava:** Parametrizace jazyka se štítkem nadváhy WHO; render pro dospělé s BMI 27.

**Požadovaný assert contract:** Hlavička má BMI 27 se štítkem a citací, citace LX5-03 je v oddílu zdrojů, všechny čtyři klíče čar jsou v HTML a graf HbA1c má čáru 7,0; v češtině jsou věty ADA, AASM, cíl TK a ADA pro kapilární glykémii a spánek 6,2 h, v angličtině není čeština.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-56861af21a4ffc92"></a>
#### 40. Senior 65+ s citací L4-21 beze změny

**ID:** `SYMBOL-56861af21a4ffc92` · **Funkce:** `723–730` · **Dekorátor:** ř. 720–722 · **Zmrazený rozsah (historie):** `709–716` · **Původní název:** `test_o15_senior_65_l4_21_beze_zmeny_2026_10_06`

**Příprava:** Parametrizace jazyka s větou o HbA1c pro zdravé seniory; render pro skupinu `senior`.

**Požadovaný assert contract:** HTML obsahuje větu, citaci L4-21, čáru HbA1c 7,5 se štítkem „ADA 2026, 65+“ a všechny čtyři klíče čar.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-a9ff722ff15100f2"></a>
#### 41. Vlastní cíl: čtverečky TIR den po dni jsou neutrální

**ID:** `SYMBOL-a9ff722ff15100f2` · **Funkce:** `790–803` · **Dekorátor:** ř. 789 · **Zmrazený rozsah (historie):** `776–789` · **Původní název:** `test_o16_vlastni_cil_ctverecky_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; report z [`_o16_render`](#symbol-6294f17d0119cb8b) s vlastním cílem a třemi dny (85 %, 55 % a 40 % s nízkým pokrytím); úsek z [`_o16_ctverecky`](#symbol-eea878fd7f44a236).

**Požadovaný assert contract:** Úsek neobsahuje hodnoticí barvy `#388E3C`, `#4CAF50` a `#F9A825`; má dva čtverečky `#607D8B`, jeden šedý `#9E9E9E` a šedou položku legendy; legenda ≥ 70 % a pod 70 % v něm není a je tam položka „TIR ve vlastním rozmezí (bez normy)“ (anglicky „TIR in own range (no norm)“).

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-385cddf9fc353846"></a>
#### 42. Vlastní cíl: denní karty a graf TIR jsou neutrální

**ID:** `SYMBOL-385cddf9fc353846` · **Funkce:** `807–826` · **Dekorátor:** ř. 806 · **Zmrazený rozsah (historie):** `793–812` · **Původní název:** `test_o16_vlastni_cil_denni_karty_a_graf_neutralni_2026_10_06`

**Příprava:** Parametrizace jazyka; report s vlastním cílem.

**Požadovaný assert contract:** JavaScript karet má `tc` jen šedou nebo `#607D8B` bez prahu `d.tir_percent>=70`; graf `tir` z [`_o16_js`](#symbol-c57d6935e625877a) má barvu `rgba(96,125,139,.8)` bez zelené a žluté a práh `x.tir_percent>=70` v HTML není; 3000 znaků před mřížkou denních karet (legenda) nemá `#4CAF50`, má pruh `#607D8B` a v češtině větu „jedna barva: vlastní cíl, bez normy“ bez „zelená = cíl“ (anglicky obdobně).

**Meze:** Kontroluje text vloženého JavaScriptu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-cb356731eaa1dd22"></a>
#### 43. Standardní cíl beze změny

**ID:** `SYMBOL-cb356731eaa1dd22` · **Funkce:** `830–847` · **Dekorátor:** ř. 829 · **Zmrazený rozsah (historie):** `816–833` · **Původní název:** `test_o16_standardni_cil_beze_zmeny_2026_10_06`

**Příprava:** Parametrizace jazyka; report se standardním cílem.

**Požadovaný assert contract:** Čtverečky: jeden `#388E3C` (85 %), jeden `#F9A825` (55 %), jeden šedý, legenda ≥ 70 % a pod 70 % a bez `#607D8B`; JavaScript karet a grafu má prah 70 se zelenou a žlutou; legenda karet má zelený pruh a gradient a v češtině větu „zelená = cíl ≥ 70 % splněn, žlutá = nesplněn“.

**Meze:** Kontroluje přesné řetězce vykresleného HTML, ne vzhled stránky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-d9cff91f20cc2b90"></a>
#### 44. Vlastní cíl v angličtině bez češtiny

**ID:** `SYMBOL-d9cff91f20cc2b90` · **Funkce:** `850–853` · **Zmrazený rozsah (historie):** `836–839` · **Původní název:** `test_o16_anglicky_vlastni_cil_bez_cestiny_2026_10_06`

**Příprava:** Report s vlastním cílem v angličtině.

**Požadovaný assert contract:** Importovaný [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) vrátí prázdný seznam.

**Meze:** Barvy nekontroluje. Vazba: bez CALC karty (případ kontroluje text zdroje, překladové klíče nebo konstanty, ne výpočet).

<a id="symbol-82ccde4bd0212135"></a>
#### 45. Překladové klíče vlastního cíle

**ID:** `SYMBOL-82ccde4bd0212135` · **Funkce:** `856–861` · **Zmrazený rozsah (historie):** `842–847` · **Původní název:** `test_o16_klice_cs_en_2026_10_06`

**Příprava:** Importuje `locales.cs` a `locales.en`.

**Požadovaný assert contract:** Klíč `report.o1.tir_vlastni_bez_normy` má český a anglický text jako v legendě; klíč `report.o1.pruh_tir_vlastni` začíná „Barevný pruh = “, resp. „Colour bar = “.

**Meze:** Kontroluje slovníky textů. Vazba: bez CALC karty (případ kontroluje text zdroje, překladové klíče nebo konstanty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-o1-barvy-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_o1_barvy_2026_10_06.py` · **Umístění:** `1–861` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring odkazuje na zadání `PROMPT-O-1-BARVY-2026-10-06.md` a nálezy `KONTROLA-D7-D8.md` (nečteno). Importuje `re`, `datetime`, `pytest`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`; uprostřed modulu (oddíl O-1.5) importuje [`_render`](backend-report-d8-zamer-wearables-deid-a-pizza-efekt.md#symbol-7dc09fc89f98146b) jako `_o15_render`, [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) jako `_o15_czech_hits`, modul `html` jako `_o15_html` a `ZDROJE` jako `_O15_ZDROJE`.

<a id="symbol-f444871aa9b84a14"></a>
#### `_o11_render`

**ID:** `SYMBOL-f444871aa9b84a14` · **Umístění:** `27–48` · **Role:** pomocná definice

Vstupy: TIR, příznak vlastního cíle (3,9–13,0 místo 3,9–10,0 mmol/l), mezinárodní TIR, TBR (výchozí 1,0 %) a jazyk. Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní (TAR dopočtený do 100 %, 4000 čtení, průměr 8,0 mmol/l, CV 30 %, TDD 50 U) a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá 7 ze 45 případů modulu (č. 1, 2, 3, 4, 5, 6, 7).

<a id="symbol-3d0e4f8c9a126c50"></a>
#### `_o11_tir_radky`

**ID:** `SYMBOL-3d0e4f8c9a126c50` · **Umístění:** `51–54` · **Role:** pomocná definice

Vstup: HTML. Regulárním výrazem vrátí řádky TIR tabulky „CGM Statistiky“ spolu se začátkem následujícího popisného řádku. Podle výskytu jména ve zdroji ho používají 2 ze 45 případů modulu (č. 1, 7).

<a id="symbol-a971f6f1275cf47c"></a>
#### `_o12_render`

**ID:** `SYMBOL-a971f6f1275cf47c` · **Umístění:** `146–176` · **Role:** pomocná definice

Vstupy: CV a jazyk. Z importovaných [`_adv`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-171c20359e248da3), [`_daily_tir`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-93bd46aeef5e8c6e) a [`_mesic`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-10469154ed91b160) složí rozšířená data s TIR 75 % a třemi měsíci s daným CV, report za 14 dní a dva snapshoty (3. a 5. 10. 2026) z vnořené funkce [`_o12_render.s`](#symbol-a08c5a2e73e940a5); vrátí HTML. Podle výskytu jména ve zdroji ho používají 3 ze 45 případů modulu (č. 9, 10, 11).

<a id="symbol-a08c5a2e73e940a5"></a>
#### `_o12_render.s` (vnořená funkce)

**ID:** `SYMBOL-a08c5a2e73e940a5` · **Umístění:** `156–160` · **Role:** pomocná definice · **Vlastník:** [`_o12_render`](#symbol-a971f6f1275cf47c)

Vstup: datum. Vrátí `SimpleNamespace` snapshotu za 14 dní s metrikami (TIR 75 %, CV z obalujícího helperu, GRI, GMI, průměr, TDD, cíl 3,9–10,0, metodika 2). Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_o12_render`) na ř. 175.

<a id="symbol-176967b87fd6c9e1"></a>
#### `_o12_kpi_barvy`

**ID:** `SYMBOL-176967b87fd6c9e1` · **Umístění:** `179–185` · **Role:** pomocná definice

Vstup: HTML. Vrátí barvy rámečku a čísla obou bloků KPI „CV“. Podle výskytu jména ve zdroji ho používají 2 ze 45 případů modulu (č. 9, 10).

<a id="symbol-892ad42a64951eb5"></a>
#### `_o12_cv_bunky`

**ID:** `SYMBOL-892ad42a64951eb5` · **Umístění:** `188–195` · **Zmrazený rozsah (historie):** `188–190` · **Role:** pomocná definice

Vstupy: HTML, hodnota a jazyk. Vrátí barvy buněk s hodnotou CV v tabulkách snapshotů a 12 měsíců; oddělovač desetin bere podle jazyka (čárka v češtině, tečka v angličtině; podle docstringu změna R2-12 z 29. 10. 2026). Podle výskytu jména ve zdroji ho používají 2 ze 45 případů modulu (č. 9, 10).

<a id="symbol-b8b974f27cfe4a98"></a>
#### `_o13_render`

**ID:** `SYMBOL-b8b974f27cfe4a98` · **Umístění:** `257–274` · **Zmrazený rozsah (historie):** `250–267` · **Role:** pomocná definice

Vstupy: doplněk rozšířených dat a jazyk. Sestaví report za 14 dní (TIR 80 %, mezinárodní TIR 80 %, cíl 3,9–10,0 mmol/l) s doplněkem a vrátí HTML. Podle výskytu jména ve zdroji ho používá 17 ze 45 případů modulu (č. 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29).

<a id="symbol-cbbe0fe4502ddf9a"></a>
#### `_o13_bez_cestiny`

**ID:** `SYMBOL-cbbe0fe4502ddf9a` · **Umístění:** `277–279` · **Zmrazený rozsah (historie):** `270–272` · **Role:** pomocná definice

Vstup: HTML. Aserce, že importovaný [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nenajde češtinu; nic nevrací. Podle výskytu jména ve zdroji ho používá 6 ze 45 případů modulu (č. 13, 14, 17, 24, 29, 35).

<a id="symbol-939816d911a6d92b"></a>
#### `_o13_ew`

**ID:** `SYMBOL-939816d911a6d92b` · **Umístění:** `304–308` · **Zmrazený rozsah (historie):** `297–301` · **Role:** pomocná definice

Bez vstupu vrátí doplněk `eating_window` (7 dní, 4 dny pozdního jídla, 75 % a 60 % nočních hyper). Podle výskytu jména ve zdroji ho používá 1 ze 45 případů modulu (č. 14).

<a id="symbol-0524da8b17779202"></a>
#### `_o13_dech`

**ID:** `SYMBOL-0524da8b17779202` · **Umístění:** `331–334` · **Zmrazený rozsah (historie):** `324–327` · **Role:** pomocná definice

Vstup: příznak „vyšší než baseline“. Vrátí doplněk dechu s klidovým průměrem 16,4 a baseline 14,0. Podle výskytu jména ve zdroji ho používají 3 ze 45 případů modulu (č. 15, 16, 17).

<a id="symbol-def5426305362b57"></a>
#### `_o13_dech_karta`

**ID:** `SYMBOL-def5426305362b57` · **Umístění:** `337–345` · **Zmrazený rozsah (historie):** `330–335` · **Role:** pomocná definice

Vstupy: HTML a jazyk. Najde kartu klidového dechu s hodnotou 16,4 (oddělovač podle jazyka) a vrátí dvojici barev okraje a čísla; když karta chybí, aserce selže. Podle výskytu jména ve zdroji ho používají 2 ze 45 případů modulu (č. 15, 16).

<a id="symbol-cbabd2b6ef6b4855"></a>
#### `_o13_ex`

**ID:** `SYMBOL-cbabd2b6ef6b4855` · **Umístění:** `423–429` · **Zmrazený rozsah (historie):** `412–418` · **Role:** pomocná definice

Vstupy: počet TAR epizod po cvičení a počet hodnotitelných dní. Vrátí doplněk s heatmapou z importovaného [`_heatmapa`](alarm-cgm-priorita-report-a-dexcom.md#symbol-2a9ec196007511c2) a blokem `exercise_tar`. Podle výskytu jména ve zdroji ho používají 3 ze 45 případů modulu (č. 22, 23, 24).

<a id="symbol-0fccbebe9f2c62aa"></a>
#### `_o13_tar_ep`

**ID:** `SYMBOL-0fccbebe9f2c62aa` · **Umístění:** `480–483` · **Zmrazený rozsah (historie):** `468–471` · **Role:** pomocná definice

Bez vstupu vrátí doplněk s jednou TAR epizodou (11. 9. 14:00, 60 min, vrchol 12,0, úroveň TAR1). Podle výskytu jména ve zdroji ho používají 2 ze 45 případů modulu (č. 26, 27).

<a id="symbol-a5c8f2a72bda3cce"></a>
#### `_o14_render`

**ID:** `SYMBOL-a5c8f2a72bda3cce` · **Umístění:** `561–577` · **Zmrazený rozsah (historie):** `547–563` · **Role:** pomocná definice

Vstupy: denní bazál, TBR a jazyk. Sestaví report za 14 dní (TIR 80 %, rapid 35 U denně) a vrátí HTML. Podle výskytu jména ve zdroji ho používá 5 ze 45 případů modulu (č. 30, 31, 32, 33, 35).

<a id="symbol-9d0b8e13f995e5b0"></a>
#### `_o15_zdroj`

**ID:** `SYMBOL-9d0b8e13f995e5b0` · **Umístění:** `653–655` · **Zmrazený rozsah (historie):** `639–641` · **Role:** pomocná definice

Vstupy: HTML a kód citace. Vrátí, zda HTML obsahuje escapovanou bibliografii citace ze seznamu `ZDROJE`. Podle výskytu jména ve zdroji ho používají 3 ze 45 případů modulu (č. 36, 39, 40).

<a id="symbol-dabbc31f0fdd8a74"></a>
#### `_o15_js`

**ID:** `SYMBOL-dabbc31f0fdd8a74` · **Umístění:** `658–660` · **Zmrazený rozsah (historie):** `644–646` · **Role:** pomocná definice

Vstupy: HTML a jméno plátna grafu. Vrátí úsek JavaScriptu od `getElementById` plátna po nejbližší konec `})();`. Podle výskytu jména ve zdroji ho používají 3 ze 45 případů modulu (č. 36, 39, 40).

<a id="symbol-6294f17d0119cb8b"></a>
#### `_o16_render`

**ID:** `SYMBOL-6294f17d0119cb8b` · **Umístění:** `745–772` · **Zmrazený rozsah (historie):** `731–758` · **Role:** pomocná definice

Vstup: příznak vlastního cíle a jazyk. Sestaví report se třemi denními TIR (85 %, 55 % a 40 % s nízkým pokrytím) a denními profily a vrátí HTML. Podle výskytu jména ve zdroji ho používají 4 ze 45 případů modulu (č. 41, 42, 43, 44).

<a id="symbol-eea878fd7f44a236"></a>
#### `_o16_ctverecky`

**ID:** `SYMBOL-eea878fd7f44a236` · **Umístění:** `775–781` · **Zmrazený rozsah (historie):** `761–767` · **Role:** pomocná definice

Vstup: HTML. Vrátí úsek „TIR den po dni“ (česky nebo anglicky) s čtverečky a legendou; bez nadpisu vyhodí `AssertionError`. Podle výskytu jména ve zdroji ho používají 2 ze 45 případů modulu (č. 41, 43).

<a id="symbol-c57d6935e625877a"></a>
#### `_o16_js`

**ID:** `SYMBOL-c57d6935e625877a` · **Umístění:** `784–786` · **Zmrazený rozsah (historie):** `770–772` · **Role:** pomocná definice

Vstupy: HTML, kotva a délka (výchozí 400). Vrátí úsek HTML od kotvy dané délky. Podle výskytu jména ve zdroji ho používá 1 ze 45 případů modulu (č. 42).

## Modul 3: `test_o94_pizza_krivka_2026_09_26.py`

**Zdroj:** `backend/tests/test_o94_pizza_krivka_2026_09_26.py`

Serverový modul V3-5 / O94 B z 26. 9. 2026 podle docstringu zamyká, že rozpoznání druhého vzestupu (pizza efekt) v [`_detect_from_protocols`](../backend/protokoly-jidel.md#symbol-47658e1229553d0b) čte čistou křivku jednoho vybraného senzoru bez ručních měření, smazaných a budoucích bodů a s „málo dat“ podle času, zatímco velikost druhé dávky a cesta „z tvých druhých dávek“ zůstávají; docstring uvádí i pozdější rozhodnutí O102 B a O103 B (čas připomínky z mediánu druhých dávek bez −15 min má přednost) a výpis změn při přestavbě historie (DK11). Data zakládá nad databází: jídlo [`_jidlo`](#symbol-062299cced1aaffd), dávku [`_davka`](#symbol-a196716658cefa2c), CGM [`_cgm`](#symbol-97354a035b2de0f3), prioritu senzoru [`_priorita`](#symbol-b13819cd80369709) a celý večer s protokolem [`_vecer`](#symbol-e5fc109bbeec81e8) (volá [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c)); křivky skládá [`_lin`](#symbol-e683943e98cea581) s modely [`_pizza_dexcom`](#symbol-02f55cab74f89aa8) a [`_cista_pizza`](#symbol-6f8c108ce236312a), čas [`_den`](#symbol-085d94b3a64f26d7). Konstanty `DEXCOM` (`dexcom_g7`) a `LIBRE` (`libre3`) nemají vlastní identitu. Podle docstringu jsou čísla testovací, ne doporučení dávky. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy mají dekorátor `@pytest.mark.asyncio` (strojově ověřeno u 13 z 13).

### Dohledatelné test cases

<a id="symbol-66ee43fed8613bd5"></a>
#### 1. Prst 9,0 a Dexcom 6,0: vzestup se nezapočte

**ID:** `SYMBOL-66ee43fed8613bd5` · **Funkce:** `135–150` · **Dekorátor:** ř. 134 · **Původní název:** `test_o94_prst_9_dexcom_6_vzestup_se_nezapocte`

**Příprava:** Tři večery (2 až 4 dny zpět, 18:00) s křivkou [`_pizza_dexcom`](#symbol-02f55cab74f89aa8) a ručním měřením 9,0 mmol/l v čase jídla, bez druhé dávky.

**Požadovaný assert contract:** U každého večera zůstane uložené `cgm_before` 9,0; detekce vrátí `protocol_count` 3, `frequency` „0/3“, `detected` `False` a `avg_second_dose` `None`.

**Meze:** Docstring popisuje i chování před změnou; to se neověřuje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-736f8099f6615f63"></a>
#### 2. Prst s druhou dávkou: číslo i nabídka zůstanou

**ID:** `SYMBOL-736f8099f6615f63` · **Funkce:** `154–176` · **Dekorátor:** ř. 153 · **Původní název:** `test_o94_prst_s_druhou_davkou_cislo_i_nabidka_zustanou`

**Příprava:** Tři večery jako v případu 1 a druhá dávka 2 U v 90. minutě.

**Požadovaný assert contract:** `protocols_with_second_dose` 3, `avg_second_dose` 2,0, `detected` `True`, `avg_second_rise_time_min` `None`, `avg_second_delay_min` 90 a `suggested_notification_delay_min` 90.

**Meze:** První odstavec docstringu uvádí čas 75; podle doplňku V4-PIZZA (O103 B) a kódu se požaduje 90. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-204516b26e1e0669"></a>
#### 3. Dva senzory: Libre nevyrobí vzestup

**ID:** `SYMBOL-204516b26e1e0669` · **Funkce:** `180–197` · **Dekorátor:** ř. 179 · **Původní název:** `test_o94_dva_senzory_libre_nevyrobi_vzestup`

**Příprava:** Priorita senzoru `dexcom_share` přes [`_priorita`](#symbol-b13819cd80369709); křivka Dexcomu z vnořené funkce [`test_o94_dva_senzory_libre_nevyrobi_vzestup.dexcom`](#symbol-70ca6259e9fd292a) bez druhého vzestupu; Libre od 116. min o 1,8 výš.

**Požadovaný assert contract:** `frequency` „0/3“ a `detected` `False`.

**Meze:** Tři večery. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-9bd9e07bebf35e01"></a>
#### 4. Smazaný bod není údolí

**ID:** `SYMBOL-9bd9e07bebf35e01` · **Funkce:** `201–216` · **Dekorátor:** ř. 200 · **Původní název:** `test_o94_smazany_bod_neni_udoli`

**Příprava:** Křivka z [`test_o94_smazany_bod_neni_udoli.dexcom`](#symbol-b93d399e4b63bbda) (6,0 → 10,0 → 8,5 → 9,2) a smazaný bod 3,2 ve 101. min.

**Požadovaný assert contract:** `frequency` „0/3“ a `detected` `False`.

**Meze:** Tři večery. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-7e79e085dffd063b"></a>
#### 5. Ruční glukometr není druhý vrchol

**ID:** `SYMBOL-7e79e085dffd063b` · **Funkce:** `220–234` · **Dekorátor:** ř. 219 · **Původní název:** `test_o94_rucni_glukometr_neni_druhy_vrchol`

**Příprava:** Křivka z [`test_o94_rucni_glukometr_neni_druhy_vrchol.dexcom`](#symbol-037ef186f7801bba) a ruční měření 12,0 ve 150. min.

**Požadovaný assert contract:** `frequency` „0/3“ a `detected` `False`.

**Meze:** Tři večery. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-36a13de0b044aa81"></a>
#### 6. Body z budoucnosti se nečtou

**ID:** `SYMBOL-36a13de0b044aa81` · **Funkce:** `238–256` · **Dekorátor:** ř. 237 · **Původní název:** `test_o94_body_z_budoucnosti_se_nectou`

**Příprava:** Dva večery 2 a 3 dny zpět a třetí jídlo 210 min před současností s křivkou z [`test_o94_body_z_budoucnosti_se_nectou.dexcom`](#symbol-9dde753745575c9c); u něj pět bodů 10,0 v 5. až 25. min po současném čase.

**Požadovaný assert contract:** `protocol_count` 3 a `frequency` „0/3“.

**Meze:** Závisí na skutečném čase běhu; `detected` nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-fdeb97e3ddf33b4b"></a>
#### 7. Málo dat podle času

**ID:** `SYMBOL-fdeb97e3ddf33b4b` · **Funkce:** `260–274` · **Dekorátor:** ř. 259 · **Původní název:** `test_o94_malo_dat_podle_casu`

**Příprava:** Tři večery s křivkou z [`test_o94_malo_dat_podle_casu.dexcom`](#symbol-690469530346038c) jen do 130. min (body po 5 min).

**Požadovaný assert contract:** `protocol_count` 3 a `frequency` „0/3“.

**Meze:** Podle docstringu večer zůstává ve jmenovateli; to vyjadřuje jen jmenovatel 3. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-81f812ab164944b0"></a>
#### 8. Stráž: čas při nezměněném rozpoznání

**ID:** `SYMBOL-81f812ab164944b0` · **Funkce:** `287–301` · **Dekorátor:** ř. 286 · **Původní název:** `test_o94_straz_cas_pri_nezmenenem_rozpoznani`

**Příprava:** Tři večery s křivkou [`_cista_pizza`](#symbol-6f8c108ce236312a) (body po 10 min), bez druhé dávky.

**Požadovaný assert contract:** `detected` `True`, `frequency` „3/3“, `avg_second_rise_time_min` 180, `avg_second_rise_magnitude` 2,7, `suggested_notification_delay_min` 165, `protocols_with_second_dose` 0 a `avg_second_dose` `None`.

**Meze:** Jedna modelová křivka. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-40762ecb30818ff5"></a>
#### 9. Stráž: velikost druhé dávky a přepočet na porci

**ID:** `SYMBOL-40762ecb30818ff5` · **Funkce:** `305–326` · **Dekorátor:** ř. 304 · **Původní název:** `test_o94_straz_velikost_druhe_davky_a_prepocet_na_porci`

**Příprava:** Priorita Dexcomu; tři večery s druhou dávkou 2, 3 a 1 U v 90. min, ruční měření 9,0 a 12,0 a Libre o 1,0 výš.

**Požadovaný assert contract:** Bez porce: `protocols_with_second_dose` 3, `avg_second_dose` 2,0, `second_dose_sample_count` 3 a `detected` `True`; s násobkem porce 1,5 a katalogovou porcí 1,0: `avg_second_dose` 3,0 a 3 protokoly s druhou dávkou.

**Meze:** Dvě volání detekce nad stejnými daty. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-ac3e377aabd68b6d"></a>
#### 10. Stráž: cesta z dávek nezávisí na čisté křivce

**ID:** `SYMBOL-ac3e377aabd68b6d` · **Funkce:** `330–347` · **Dekorátor:** ř. 329 · **Původní název:** `test_o94_straz_cesta_z_davek_nezavisi_na_ciste_krivce`

**Příprava:** Tři večery s křivkou z [`test_o94_straz_cesta_z_davek_nezavisi_na_ciste_krivce.dexcom`](#symbol-8c1e9e3cf4cb4fc0) jen do 130. min a druhou dávkou 2 U v 75. min.

**Požadovaný assert contract:** `protocols_with_second_dose` 3, `avg_second_dose` 2,0, `detected` `True` a `avg_second_delay_min` 75.

**Meze:** Docstring uvádí čas připomínky 75 − 15 = 60. Podle doplňku V4-PIZZA v docstringu modulu (O103 B) a podle kódu případu 2 (aserce `avg_second_delay_min` 90 a `suggested_notification_delay_min` 90, ř. 175–176) se čas připomínky bere jako medián druhých dávek bez −15, tady tedy 75 min; docstring je zastaralý, platí kód (FIND-D3-1760). Čas připomínky případ sám neověřuje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-2f587f3ce6fad203"></a>
#### 11. Přestavba vypíše změnu rozpoznání

**ID:** `SYMBOL-2f587f3ce6fad203` · **Funkce:** `355–381` · **Dekorátor:** ř. 354 · **Původní název:** `test_o94_prestavba_vypise_zmenu_rozpoznani`

**Příprava:** Tři večery jako v případu 1, `commit`; [`prestavba`](../backend/skript-prestavby.md#symbol-3bd03759e0fadd21) ze skriptu `prestavba_historie_jidel` nanečisto bez zálohy pro uživatele testu, výpis do seznamu.

**Požadovaný assert contract:** Sekce `o94` uživatele má právě jednu změnu pro jídlo testu: dříve rozpoznáno s časem, nově nerozpoznáno bez času a `pricina_o94` `True`; výpis obsahuje „O94“, název jídla, „ANO → NE“ a „ISF“.

**Meze:** Nanečisto. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-fa6f168b3687ee9c"></a>
#### 12. Čisté jídlo ve výpisu přestavby není

**ID:** `SYMBOL-fa6f168b3687ee9c` · **Funkce:** `385–401` · **Dekorátor:** ř. 384 · **Původní název:** `test_o94_prestavba_ciste_jidlo_ve_vypisu_neni`

**Příprava:** Tři večery s [`_cista_pizza`](#symbol-6f8c108ce236312a), `commit`; přestavba ostře se zálohou.

**Požadovaný assert contract:** Sekce `o94` uživatele je prázdná a některý řádek výpisu obsahuje „O94“ a „: 0“.

**Meze:** Docstring zmiňuje idempotenci druhého běhu; druhý běh případ nespouští. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-72fd5f3a84faab13"></a>
#### 13. Původní detekce pro výpis dává čísla dřívější aplikace

**ID:** `SYMBOL-72fd5f3a84faab13` · **Funkce:** `405–429` · **Dekorátor:** ř. 404 · **Původní název:** `test_o94_puvodni_detekce_pro_vypis_je_dnesni`

**Příprava:** Tři večery jako v případu 2; detekce s `_krivka_vzestupu` = [`_krivka_pizzy_puvodni`](../backend/protokoly-jidel.md#symbol-f60253ddd453fa49), `_brana_davek_z_krivky=True` a `_cas_z_vrcholu_prednost=True`.

**Požadovaný assert contract:** `frequency` „3/3“, `avg_second_rise_time_min` 168, `avg_second_rise_magnitude` 2,3, `suggested_notification_delay_min` 153, `avg_second_dose` 2,0 a `protocols_with_second_dose` 3.

**Meze:** Čísla podle docstringu naměřená na kódu před O94 B; zde jen požadovaná. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-o94-pizza-krivka-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_o94_pizza_krivka_2026_09_26.py` · **Umístění:** `1–429` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje rozhodnutí O94, O102 a O103 a záznamy v `docs/audit-realizace-2026-09-25/` (nečteno). Importuje `uuid`, `datetime`, `pytest`, `select`, `services.meal_protocol_service` jako `mps` a modely `GlucoseReading`, `InsulinDose`, `MealEvent`, `MealProtocol` a `UserProfile`.

<a id="symbol-085d94b3a64f26d7"></a>
#### `_den`

**ID:** `SYMBOL-085d94b3a64f26d7` · **Umístění:** `53–55` · **Role:** pomocná definice

Vstupy: počet dní zpět a hodina (výchozí 18). Vrátí současný čas UTC posunutý o dny a zaokrouhlený na celou hodinu. Podle výskytu jména ve zdroji ho používá všech 13 případů modulu.

<a id="symbol-062299cced1aaffd"></a>
#### `_jidlo`

**ID:** `SYMBOL-062299cced1aaffd` · **Umístění:** `58–66` · **Role:** pomocná definice

Asynchronní; vstupy session, uživatel, jídlo a čas. Přidá `MealEvent` (1 porce, zdroj `mobile`, náhodný idempotenční klíč), provede `flush` a vrátí ho. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho helper [`_vecer`](#symbol-e5fc109bbeec81e8).

<a id="symbol-a196716658cefa2c"></a>
#### `_davka`

**ID:** `SYMBOL-a196716658cefa2c` · **Umístění:** `69–74` · **Role:** pomocná definice

Vstupy: session, uživatel, jednotky, čas a volitelně ID jídla. Přidá rychlou dávku `InsulinDose` (NovoRapid, zdroj `novopen6`, bez primingu); nic nevrací. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho helper [`_vecer`](#symbol-e5fc109bbeec81e8).

<a id="symbol-97354a035b2de0f3"></a>
#### `_cgm`

**ID:** `SYMBOL-97354a035b2de0f3` · **Umístění:** `77–81` · **Role:** pomocná definice

Vstupy: session, uživatel, čas, hodnota, zdroj (výchozí `DEXCOM`) a další pole. Přidá `GlucoseReading` s hodnotou zaokrouhlenou na dvě desetiny. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho helper [`_vecer`](#symbol-e5fc109bbeec81e8).

<a id="symbol-b13819cd80369709"></a>
#### `_priorita`

**ID:** `SYMBOL-b13819cd80369709` · **Umístění:** `84–88` · **Role:** pomocná definice

Asynchronní; vstupy session, uživatel a preferovaný zdroj CGM. Přidá `UserProfile` (ICR 10, ISF 2,0, cíl po jídle 6,0) s preferencí zdroje v režimu `prefer` a provede `flush`. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 3, 9).

<a id="symbol-e683943e98cea581"></a>
#### `_lin`

**ID:** `SYMBOL-e683943e98cea581` · **Umístění:** `91–96` · **Role:** pomocná definice

Vstupy: minuta a seznam bodů (minuta, hodnota). Vrátí lineárně interpolovanou hodnotu; za posledním bodem jeho hodnotu. Podle výskytu jména ve zdroji ho používá 6 z 13 případů modulu (č. 3, 4, 5, 6, 7, 10); dále helpery [`_cista_pizza`](#symbol-6f8c108ce236312a), [`_pizza_dexcom`](#symbol-02f55cab74f89aa8).

<a id="symbol-e5fc109bbeec81e8"></a>
#### `_vecer`

**ID:** `SYMBOL-e5fc109bbeec81e8` · **Umístění:** `99–122` · **Role:** pomocná definice

Asynchronní; vstupy session, uživatel, jídlo, čas, křivka, minuty (výchozí 3 až 238 po 5), volitelná druhá dávka a další body. Založí jídlo, dávku 5 U k jídlu, volitelnou druhou dávku, bod CGM 2 min před jídlem, body křivky a další body, sestaví protokol přes [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c), označí ho jako vyhodnocený a vrátí ho. Podle výskytu jména ve zdroji ho používá všech 13 případů modulu.

<a id="symbol-02f55cab74f89aa8"></a>
#### `_pizza_dexcom`

**ID:** `SYMBOL-02f55cab74f89aa8` · **Umístění:** `126–127` · **Role:** pomocná definice

Vstup: minuta. Modelová křivka podle komentáře: 6,0 → vrchol 10,5 (60. min) → údolí 7,5 (110.) → 10,0 (170.) → 8,0 (240.). Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 1, 2, 9, 11, 13).

<a id="symbol-70ca6259e9fd292a"></a>
#### `test_o94_dva_senzory_libre_nevyrobi_vzestup.dexcom` (vnořená funkce)

**ID:** `SYMBOL-70ca6259e9fd292a` · **Umístění:** `187–188` · **Role:** pomocná definice · **Vlastník:** [případ 3.3 `test_o94_dva_senzory_libre_nevyrobi_vzestup`](#symbol-204516b26e1e0669)

Vnořená křivka Dexcomu: 6,0 → 9,5 → 6,5 → 7,0 (body 0, 60, 110 a 240 min); slouží i k výpočtu bodů Libre. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 192, 194.

<a id="symbol-b93d399e4b63bbda"></a>
#### `test_o94_smazany_bod_neni_udoli.dexcom` (vnořená funkce)

**ID:** `SYMBOL-b93d399e4b63bbda` · **Umístění:** `207–208` · **Role:** pomocná definice · **Vlastník:** [případ 3.4 `test_o94_smazany_bod_neni_udoli`](#symbol-9bd9e07bebf35e01)

Vnořená křivka 6,0 → 10,0 → 8,5 → 9,2 (body 0, 60, 100 a 240 min). Případ ji předává do [`_vecer`](#symbol-e5fc109bbeec81e8) jako křivku. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 212.

<a id="symbol-037ef186f7801bba"></a>
#### `test_o94_rucni_glukometr_neni_druhy_vrchol.dexcom` (vnořená funkce)

**ID:** `SYMBOL-037ef186f7801bba` · **Umístění:** `225–226` · **Role:** pomocná definice · **Vlastník:** [případ 3.5 `test_o94_rucni_glukometr_neni_druhy_vrchol`](#symbol-7e79e085dffd063b)

Vnořená křivka 6,0 → 9,5 → 6,5 → 6,6 (body 0, 60, 110 a 240 min). Případ ji předává do [`_vecer`](#symbol-e5fc109bbeec81e8) jako křivku. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 230.

<a id="symbol-9dde753745575c9c"></a>
#### `test_o94_body_z_budoucnosti_se_nectou.dexcom` (vnořená funkce)

**ID:** `SYMBOL-9dde753745575c9c` · **Umístění:** `244–245` · **Role:** pomocná definice · **Vlastník:** [případ 3.6 `test_o94_body_z_budoucnosti_se_nectou`](#symbol-36a13de0b044aa81)

Vnořená křivka 6,0 → 9,5 → 6,5 → 6,6 (body 0, 60, 110 a 240 min). Případ ji předává do [`_vecer`](#symbol-e5fc109bbeec81e8) jako křivku. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 248, 252.

<a id="symbol-690469530346038c"></a>
#### `test_o94_malo_dat_podle_casu.dexcom` (vnořená funkce)

**ID:** `SYMBOL-690469530346038c` · **Umístění:** `267–268` · **Role:** pomocná definice · **Vlastník:** [případ 3.7 `test_o94_malo_dat_podle_casu`](#symbol-fdeb97e3ddf33b4b)

Vnořená křivka 6,0 → 9,5 → 6,5 → 8,5 (body 0, 60, 100 a 130 min). Případ ji předává do [`_vecer`](#symbol-e5fc109bbeec81e8) jako křivku. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 7) na ř. 271.

<a id="symbol-6f8c108ce236312a"></a>
#### `_cista_pizza`

**ID:** `SYMBOL-6f8c108ce236312a` · **Umístění:** `281–283` · **Role:** pomocná definice

Vstup: minuta. Čistá křivka jednoho senzoru podle docstringu: 6,0 → 9,0 (40.) → 6,3 (100.) → 9,0 (180.) → 8,0 (240.). Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 8, 12).

<a id="symbol-8c1e9e3cf4cb4fc0"></a>
#### `test_o94_straz_cesta_z_davek_nezavisi_na_ciste_krivce.dexcom` (vnořená funkce)

**ID:** `SYMBOL-8c1e9e3cf4cb4fc0` · **Umístění:** `337–338` · **Role:** pomocná definice · **Vlastník:** [případ 3.10 `test_o94_straz_cesta_z_davek_nezavisi_na_ciste_krivce`](#symbol-ac3e377aabd68b6d)

Vnořená křivka 6,0 → 9,5 → 6,5 → 8,5 (body 0, 60, 100 a 130 min). Případ ji předává do [`_vecer`](#symbol-e5fc109bbeec81e8) jako křivku. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 341.

## Modul 4: `test_obnoveni_souhlasu_2026_09_22.py`

**Zdroj:** `backend/tests/test_obnoveni_souhlasu_2026_09_22.py`

Serverový modul z 22. 9. 2026 podle docstringu zamyká obnovení souhlasu i pro odvolaný nebo chybějící souhlas: brána [`zkontroluj_a_nahlas`](../backend/souhlasy-brany.md#symbol-4af05ab0a56ef5d9) zůstává propustná (fail-open) pro čtyři stavy, stav „nešlo zjistit“ se odlišuje od chybějícího souhlasu a příznak obnovení dostane jen ten, komu se prokazatelně sbírá. Volá [`stav_souhlasu_integraci`](../backend/souhlasy-brany.md#symbol-ae1708b5cf4372c2), [`_sbira_se`](../backend/souhlasy-obnoveni.md#symbol-72d07f81d30c02aa), [`potreba_obnovit`](../backend/souhlasy-obnoveni.md#symbol-f774d462bff40798), [`prehled_pro_dohled`](../backend/souhlasy-obnoveni.md#symbol-093c08950079af11), [`Verdikt`](../backend/souhlasy-obnoveni.md#symbol-d2a429d9afac97bb) a [`ConsentService._doplnit_obnoveni_sberu`](../backend/souhlasy-sluzba.md#symbol-4f546fba455c4822). Falešné session tvoří [`_Skalar`](#symbol-d264056fc255d088), [`_DbSeSouhlasem`](#symbol-915a00e98987acc7), [`_DbRozbita`](#symbol-7e0c4e4a49188ffe), [`_Vysledek`](#symbol-8003137071875613) a [`_FakeDb`](#symbol-e0a682e8fc49280b) (přes [`_db`](#symbol-ec8ef8610f995d29)); počty integrací skládá [`_pocty`](#symbol-219dbe6432d19eaa) nad seznamem `INTEGRACE`, náhrady zapojuje [`_priprav`](#symbol-8648e97c8e6f54ea), službu souhlasů vytváří [`_sluzba`](#symbol-3156aa145a8db58e) a výstup [`_vystup`](#symbol-b33b959ec4f78aa4) s textem [`_Text`](#symbol-fff0c33f1f2746a5). Konstanta `_UCEL` (`third_party_integrations`) nemá vlastní identitu. Modul vkládá kořen `backend` do `sys.path`, aby šel spustit s `--noconftest`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (conftest popisuje přijatá reference W2-01). Případy jsou synchronní; asynchronní produkční funkce volají přes `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-c4adf3d2497c09c3"></a>
#### 1. Brána souhlasu vrací vždy True

**ID:** `SYMBOL-c4adf3d2497c09c3` · **Funkce:** `46–59` · **Dekorátor:** ř. 43–45 · **Původní název:** `test_zkontroluj_a_nahlas_vraci_VZDY_True`

**Příprava:** Parametrizace `stav`: `STAV_OK`, `STAV_ODVOLAN`, `STAV_CHYBI` a `STAV_NEVIME`; vnořená [`test_zkontroluj_a_nahlas_vraci_VZDY_True._stav`](#symbol-4e0abc74edabb269) nahradí `stav_souhlasu_integraci` v `reconsent_potreba` i v `consent_pro_ulohy`.

**Požadovaný assert contract:** `zkontroluj_a_nahlas(None, 1, "dexcom_sync")` vrátí `True`.

**Meze:** Docstring ho označuje za nejdůležitější test souboru; kontroluje jen návratovou hodnotu, ne zápis do logu. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-01f5adcf646ef8aa"></a>
#### 2. Stavy odvolán, chybí a nevíme mají vlastní poznámku do logu

**ID:** `SYMBOL-01f5adcf646ef8aa` · **Funkce:** `62–74` · **Původní název:** `test_kazdy_stav_ma_vlastni_poznamku_do_logu`

**Příprava:** Čte slovník `_POZNAMKA` modulu `consent_pro_ulohy`.

**Požadovaný assert contract:** Poznámky stavů odvolán, chybí a nevíme jsou tři různé; poznámka „nevíme“ obsahuje „NEPODAŘILO ZJISTIT“ a „netvrdí“ a neobsahuje „CHYBÍ“.

**Meze:** Název mluví o každém stavu; porovnávají se jen tři stavy, poznámka stavu OK se nekontroluje. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-875f8fe5764f30c0"></a>
#### 3. Čtvrtý stav je odlišitelný

**ID:** `SYMBOL-875f8fe5764f30c0` · **Funkce:** `77–81` · **Původní název:** `test_ctvrty_stav_je_odlisitelny`

**Příprava:** Konstanty čtyř stavů.

**Požadovaný assert contract:** Množina `STAV_OK`, `STAV_ODVOLAN`, `STAV_CHYBI` a `STAV_NEVIME` má čtyři prvky.

**Meze:** Kontroluje jen různost hodnot. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-334f865249543d90"></a>
#### 4. Nefunkční databáze netvrdí, že souhlas chybí

**ID:** `SYMBOL-334f865249543d90` · **Funkce:** `105–115` · **Původní název:** `test_nefunkcni_databaze_NETVRDI_ze_souhlas_chybi`

**Příprava:** Session [`_DbRozbita`](#symbol-7e0c4e4a49188ffe), jejíž dotaz vyhodí `RuntimeError`.

**Požadovaný assert contract:** `stav_souhlasu_integraci` vrátí `STAV_NEVIME`.

**Meze:** Jedna výjimka. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-ff45be1b69f3dbe6"></a>
#### 5. Stav souhlasu čte tři zbylé stavy

**ID:** `SYMBOL-ff45be1b69f3dbe6` · **Funkce:** `123–127` · **Dekorátor:** ř. 118–122 · **Původní název:** `test_stav_souhlasu_cte_tri_zbyle_stavy`

**Příprava:** Parametrizace řádku: `granted`, `revoked` a `None`; session [`_DbSeSouhlasem`](#symbol-915a00e98987acc7).

**Požadovaný assert contract:** Výsledek je postupně `STAV_OK`, `STAV_ODVOLAN` a `STAV_CHYBI`.

**Meze:** Falešná session text dotazu nehodnotí. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-4edf331e15498864"></a>
#### 6. Jistá aktivní integrace přebije nejistotu

**ID:** `SYMBOL-4edf331e15498864` · **Funkce:** `140–142` · **Původní název:** `test_sbira_se_jista_jednicka_prebije_nejistotu`

**Příprava:** Počty z [`_pocty`](#symbol-219dbe6432d19eaa) s `dexcom=1` a `oura=-1`.

**Požadovaný assert contract:** `_sbira_se` vrátí `True`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-bc112e1591182e5e"></a>
#### 7. Nejistota bez jistoty je „nevíme“

**ID:** `SYMBOL-bc112e1591182e5e` · **Funkce:** `145–146` · **Původní název:** `test_sbira_se_nejistota_bez_jistoty_je_NEVIME`

**Příprava:** Počty s `oura=-1`, ostatní 0.

**Požadovaný assert contract:** `_sbira_se` vrátí `None`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-6106457f4a8abb32"></a>
#### 8. Samé nuly znamenají ne

**ID:** `SYMBOL-6106457f4a8abb32` · **Funkce:** `149–150` · **Původní název:** `test_sbira_se_same_nuly_jsou_NE`

**Příprava:** Počty se všemi nulami.

**Požadovaný assert contract:** `_sbira_se` vrátí `False`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-9c2dc60b7eca6988"></a>
#### 9. Chybějící klíč je „nevíme“

**ID:** `SYMBOL-9c2dc60b7eca6988` · **Funkce:** `153–155` · **Původní název:** `test_sbira_se_chybejici_klic_je_NEVIME`

**Příprava:** Slovník jen s `dexcom` 0.

**Požadovaný assert contract:** `_sbira_se` vrátí `None`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-bb4b289af884573e"></a>
#### 10. Udělený souhlas nepotřebuje obnovení

**ID:** `SYMBOL-bb4b289af884573e` · **Funkce:** `176–178` · **Původní název:** `test_granted_nepotrebuje_nic`

**Příprava:** [`_priprav`](#symbol-8648e97c8e6f54ea) se stavem `STAV_OK` a nulovými počty.

**Požadovaný assert contract:** `potreba_obnovit` vrátí verdikt s `potreba` `False`.

**Meze:** Důvod nekontroluje. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-06508249058afaec"></a>
#### 11. Odvolaný souhlas a živá integrace jsou důvod se zeptat

**ID:** `SYMBOL-06508249058afaec` · **Funkce:** `181–186` · **Původní název:** `test_odvolany_souhlas_a_ZIVA_integrace_JE_duvod_zeptat_se`

**Příprava:** Stav `STAV_ODVOLAN`, Dexcom 1.

**Požadovaný assert contract:** `potreba` je `True` a důvod `DUVOD_ODVOLAN`.

**Meze:** Jedna integrace. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-ccf05f58bd53cc78"></a>
#### 12. Chybějící řádek a živá integrace jsou důvod se zeptat

**ID:** `SYMBOL-ccf05f58bd53cc78` · **Funkce:** `189–193` · **Původní název:** `test_chybejici_radek_a_ZIVA_integrace_JE_duvod_zeptat_se`

**Příprava:** Stav `STAV_CHYBI`, Libre 2.

**Požadovaný assert contract:** `potreba` je `True` a důvod `DUVOD_CHYBI`.

**Meze:** Jedna integrace. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-3e4283750dec396e"></a>
#### 13. Bez souhlasu, ale bez integrací se neptáme

**ID:** `SYMBOL-3e4283750dec396e` · **Funkce:** `196–205` · **Původní název:** `test_bez_souhlasu_ale_BEZ_INTEGRACI_se_NEPTAME`

**Příprava:** Stav `STAV_ODVOLAN`, všechny počty 0.

**Požadovaný assert contract:** `potreba` je `False`.

**Meze:** Důvod nekontroluje. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-b9d82fc1327bb300"></a>
#### 14. Neznámý stav souhlasu je „nevíme“, ne poplach

**ID:** `SYMBOL-b9d82fc1327bb300` · **Funkce:** `208–213` · **Původní název:** `test_neznamy_stav_souhlasu_je_NEVIME_a_NE_poplach`

**Příprava:** Stav `STAV_NEVIME`, nulové počty.

**Požadovaný assert contract:** `potreba` je `None` a důvod `DUVOD_NEVIME_SOUHLAS`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-417dc5df2c3f23eb"></a>
#### 15. Výjimka při zjišťování stavu nic neshodí

**ID:** `SYMBOL-417dc5df2c3f23eb` · **Funkce:** `216–220` · **Původní název:** `test_vyjimka_pri_zjistovani_stavu_NESHODI_nic`

**Příprava:** [`_priprav`](#symbol-8648e97c8e6f54ea) s náhradou stavu, která vyhodí `RuntimeError`.

**Požadovaný assert contract:** `potreba_obnovit` výjimku nepropustí a vrátí `potreba` `None`.

**Meze:** Důvod nekontroluje; endpoint `GET /consents` z docstringu se nevolá. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-83c8d23308a41f45"></a>
#### 16. Nepřečtené integrace jsou „nevíme“

**ID:** `SYMBOL-83c8d23308a41f45` · **Funkce:** `223–228` · **Původní název:** `test_neprectene_integrace_jsou_NEVIME`

**Příprava:** Stav `STAV_CHYBI`, počty −1 u Dexcomu, Libre, Garminu a Oury.

**Požadovaný assert contract:** `potreba` je `None` a důvod `DUVOD_NEVIME_INTEGRACE`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-b0f8ae44a58cb4ef"></a>
#### 17. Přehled bez seznamu účtů je celý „nevíme“

**ID:** `SYMBOL-b0f8ae44a58cb4ef` · **Funkce:** `269–273` · **Původní název:** `test_prehled_bez_seznamu_uctu_je_cely_NEVIME`

**Příprava:** `prehled_pro_dohled(None, None)`.

**Požadovaný assert contract:** Výsledek je slovník čtyř klíčů `sbira_bez_souhlasu`, `odvolano`, `chybi` a `nevime` s hodnotou `None`.

**Meze:** Bez session. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-dcec96e1ccfaf224"></a>
#### 18. Přehled bez účtů je poctivá nula

**ID:** `SYMBOL-dcec96e1ccfaf224` · **Funkce:** `276–280` · **Původní název:** `test_prehled_bez_uctu_je_poctiva_nula`

**Příprava:** `prehled_pro_dohled(None, [])`.

**Požadovaný assert contract:** `sbira_bez_souhlasu` a `nevime` jsou 0.

**Meze:** Klíče `odvolano` a `chybi` nekontroluje. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-00da018083eb0248"></a>
#### 19. Přehled spočítá odvolané i chybějící

**ID:** `SYMBOL-00da018083eb0248` · **Funkce:** `283–292` · **Původní název:** `test_prehled_spocita_odvolane_i_chybejici`

**Příprava:** Session z [`_db`](#symbol-ec8ef8610f995d29): souhlasy (1, granted) a (2, revoked), účet 3 bez řádku; Dexcom sbírá u 1 a 2, Libre u 3.

**Požadovaný assert contract:** Výsledek je přesně `sbira_bez_souhlasu` 2, `odvolano` 1, `chybi` 1 a `nevime` 0.

**Meze:** Pořadí dotazů je dané atrapou [`_FakeDb`](#symbol-e0a682e8fc49280b). Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-15c936565feb68fb"></a>
#### 20. Přehled nepočítá toho, kdo nic nesbírá

**ID:** `SYMBOL-15c936565feb68fb` · **Funkce:** `295–300` · **Původní název:** `test_prehled_NEPOCITA_toho_kdo_nic_nesbira`

**Příprava:** Souhlas (1, revoked), prázdné seznamy sbírajících.

**Požadovaný assert contract:** `sbira_bez_souhlasu` a `nevime` jsou 0.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-ef42b6644faef441"></a>
#### 21. Udělený souhlas se nepočítá, ani když sbírá

**ID:** `SYMBOL-ef42b6644faef441` · **Funkce:** `303–306` · **Původní název:** `test_prehled_granted_se_nepocita_ani_kdyz_sbira`

**Příprava:** Souhlas (1, granted), Dexcom sbírá u 1.

**Požadovaný assert contract:** `sbira_bez_souhlasu` je 0.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-4a8d1defb5cb968a"></a>
#### 22. Přehled při chybě vrátí „nevíme“, ne nuly

**ID:** `SYMBOL-4a8d1defb5cb968a` · **Funkce:** `309–317` · **Původní název:** `test_prehled_pri_chybe_vrati_NEVIME_a_ne_nuly`

**Příprava:** Vnořená třída [`test_prehled_pri_chybe_vrati_NEVIME_a_ne_nuly._Rozbita`](#symbol-a326aa7be7d9949e), jejíž dotaz vyhodí `RuntimeError`; účty 1 a 2.

**Požadovaný assert contract:** `sbira_bez_souhlasu` a `odvolano` jsou `None`.

**Meze:** Klíče `chybi` a `nevime` nekontroluje. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-189ab6aacc2b19b9"></a>
#### 23. Příznak pro aplikaci vzniká jen z jistoty

**ID:** `SYMBOL-189ab6aacc2b19b9` · **Funkce:** `355–362` · **Dekorátor:** ř. 346–354 · **Původní název:** `test_priznak_pro_appku_vznika_jen_z_JISTOTY`

**Příprava:** Parametrizace verdiktu: (potřeba `True`, odvolán), (`False`, odvolán) a (`None`, nevíme); vnořená [`test_priznak_pro_appku_vznika_jen_z_JISTOTY._v`](#symbol-65c3aadd73f4fc54) nahradí `potreba_obnovit`; výstup z [`_vystup`](#symbol-b33b959ec4f78aa4) a text účelu s příznakem textu `True`.

**Požadovaný assert contract:** Po `_doplnit_obnoveni_sberu` služby z [`_sluzba`](#symbol-3156aa145a8db58e) je `needs_reconsent` postupně `True`, `False` a `False`.

**Meze:** Bez databáze; [`_sluzba`](#symbol-3156aa145a8db58e) případ přeskočí, když nejde načíst konfiguraci. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-d340d6c1b8d1e716"></a>
#### 24. Účel bez textu se nenabízí

**ID:** `SYMBOL-d340d6c1b8d1e716` · **Funkce:** `365–377` · **Původní název:** `test_ucel_bez_textu_se_NENABIZI`

**Příprava:** Náhrada [`test_ucel_bez_textu_se_NENABIZI._v`](#symbol-2367625b6a9b51ec) vrací jistou potřebu (chybí); text účelu s příznakem `False`.

**Požadovaný assert contract:** `needs_reconsent` zůstane `False`.

**Meze:** Docstring zmiňuje odmítnutí `grant()` kódem 409; to se nevolá. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-63d8fe4da4c098e6"></a>
#### 25. Už rozsvícený příznak se nepřepisuje

**ID:** `SYMBOL-63d8fe4da4c098e6` · **Funkce:** `380–388` · **Původní název:** `test_uz_rozsvicene_se_neprepisuje`

**Příprava:** Výstup s `needs_reconsent` `True`; náhrada [`test_uz_rozsvicene_se_neprepisuje._v`](#symbol-a2b6031db5b816ff) by vyhodila `AssertionError`.

**Požadovaný assert contract:** `needs_reconsent` zůstane `True`.

**Meze:** Že se náhrada nezavolá, případ přímo nepočítá; zda by vyvolaná `AssertionError` test shodila, závisí na ošetření výjimek v produkční metodě (zde nečteno). Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-c1e154aa60e46a0b"></a>
#### 26. Výjimka neshodí celé GET /consents

**ID:** `SYMBOL-c1e154aa60e46a0b` · **Funkce:** `391–399` · **Původní název:** `test_vyjimka_NESHODI_cely_GET_consents`

**Příprava:** Náhrada [`test_vyjimka_NESHODI_cely_GET_consents._v`](#symbol-459bc571afc40f3d) vyhodí `RuntimeError`.

**Požadovaný assert contract:** Metoda výjimku nepropustí a `needs_reconsent` zůstane `False`.

**Meze:** Volá jen metodu služby, ne endpoint. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

<a id="symbol-14d68164d95ddfe6"></a>
#### 27. Přehled nevydává žádný identifikátor

**ID:** `SYMBOL-14d68164d95ddfe6` · **Funkce:** `402–407` · **Původní název:** `test_prehled_nevydava_zadny_identifikator`

**Příprava:** Souhlas (1, revoked), Dexcom sbírá u 1.

**Požadovaný assert contract:** Klíče výsledku jsou přesně čtyři počty a každá hodnota je celé číslo nebo `None`.

**Meze:** Konkrétní hodnoty nekontroluje. Vazba: bez CALC karty (případ kontroluje stav souhlasu, příznak obnovení nebo souhrnné počty pro dohled, ne výpočet glykémie či dávky).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-obnoveni-souhlasu-2026-09-22"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_obnoveni_souhlasu_2026_09_22.py` · **Umístění:** `1–407` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring odkazuje na test `test_alarmova_cesta_neni_za_zamkem_2026_09_14.py` (nečteno). Importuje `asyncio`, `sys`, `Path`, `pytest`, `services.reconsent_potreba` jako `rp`, `INTEGRACE` z `services.integrations_disconnect` a `utils.consent_pro_ulohy` jako `cpu`.

<a id="symbol-4e0abc74edabb269"></a>
#### `test_zkontroluj_a_nahlas_vraci_VZDY_True._stav` (vnořená funkce)

**ID:** `SYMBOL-4e0abc74edabb269` · **Umístění:** `54–55` · **Role:** pomocná definice · **Vlastník:** [případ 4.1 `test_zkontroluj_a_nahlas_vraci_VZDY_True`](#symbol-c4adf3d2497c09c3)

Vnořená asynchronní náhrada stavu souhlasu; vstupy session a ID uživatele, vrátí parametrizovaný stav. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 57, 58.

<a id="symbol-d264056fc255d088"></a>
#### `_Skalar`

**ID:** `SYMBOL-d264056fc255d088` · **Umístění:** `84–89` · **Role:** pomocná definice

Atrapa výsledku dotazu s jednou skalární hodnotou. Podle výskytu jména ve zdroji ho žádný z 27 případů modulu nevolá přímo; používá ho helper [`_DbSeSouhlasem`](#symbol-915a00e98987acc7).

<a id="symbol-995b652648476685"></a>
#### `_Skalar.__init__` (metoda)

**ID:** `SYMBOL-995b652648476685` · **Umístění:** `85–86` · **Role:** pomocná definice · **Vlastník:** [`_Skalar`](#symbol-d264056fc255d088)

Uloží hodnotu.

<a id="symbol-057d492bbcb7a187"></a>
#### `_Skalar.scalar_one_or_none` (metoda)

**ID:** `SYMBOL-057d492bbcb7a187` · **Umístění:** `88–89` · **Role:** pomocná definice · **Vlastník:** [`_Skalar`](#symbol-d264056fc255d088)

Vrátí uloženou hodnotu.

<a id="symbol-915a00e98987acc7"></a>
#### `_DbSeSouhlasem`

**ID:** `SYMBOL-915a00e98987acc7` · **Umístění:** `92–97` · **Role:** pomocná definice

Falešná session vracející jeden stav souhlasu. Podle výskytu jména ve zdroji ho používá 1 z 27 případů modulu (č. 5).

<a id="symbol-15ba2204a6da6b1e"></a>
#### `_DbSeSouhlasem.__init__` (metoda)

**ID:** `SYMBOL-15ba2204a6da6b1e` · **Umístění:** `93–94` · **Role:** pomocná definice · **Vlastník:** [`_DbSeSouhlasem`](#symbol-915a00e98987acc7)

Uloží hodnotu řádku souhlasu.

<a id="symbol-10177e3b560a0942"></a>
#### `_DbSeSouhlasem.execute` (metoda)

**ID:** `SYMBOL-10177e3b560a0942` · **Umístění:** `96–97` · **Role:** pomocná definice · **Vlastník:** [`_DbSeSouhlasem`](#symbol-915a00e98987acc7)

Asynchronní; dotaz ignoruje a vrátí [`_Skalar`](#symbol-d264056fc255d088) s uloženou hodnotou.

<a id="symbol-7e0c4e4a49188ffe"></a>
#### `_DbRozbita`

**ID:** `SYMBOL-7e0c4e4a49188ffe` · **Umístění:** `100–102` · **Role:** pomocná definice

Falešná session, jejíž dotaz selže. Podle výskytu jména ve zdroji ho používá 1 z 27 případů modulu (č. 4).

<a id="symbol-bdecf1c011a59703"></a>
#### `_DbRozbita.execute` (metoda)

**ID:** `SYMBOL-bdecf1c011a59703` · **Umístění:** `101–102` · **Role:** pomocná definice · **Vlastník:** [`_DbRozbita`](#symbol-7e0c4e4a49188ffe)

Asynchronní; vyhodí `RuntimeError`.

<a id="symbol-219dbe6432d19eaa"></a>
#### `_pocty`

**ID:** `SYMBOL-219dbe6432d19eaa` · **Umístění:** `134–137` · **Role:** pomocná definice

Vstup: pojmenované počty. Vrátí slovník s nulou pro klíče ze seznamu `INTEGRACE`, přepsaný předanými počty. Podle výskytu jména ve zdroji ho používá 7 z 27 případů modulu (č. 6, 7, 8, 11, 12, 13, 16); dále helper [`_priprav`](#symbol-8648e97c8e6f54ea).

<a id="symbol-8648e97c8e6f54ea"></a>
#### `_priprav`

**ID:** `SYMBOL-8648e97c8e6f54ea` · **Umístění:** `162–173` · **Role:** pomocná definice

Vstupy: `monkeypatch`, stav, počty a příznak `souhlas_spadne`. Nahradí `stav_souhlasu_integraci` v `reconsent_potreba` vnořenou [`_priprav._stav`](#symbol-e023cff98fa10a0f) a `pocet_aktivnich_integraci` v `services.integrations_disconnect` vnořenou [`_priprav._pocet`](#symbol-369ddd040bc9e49f) (náhrada [`pocet_aktivnich_integraci`](../backend/souhlasy-integrace.md#symbol-b1b3253f9c5739d6)). Podle výskytu jména ve zdroji ho používá 7 z 27 případů modulu (č. 10, 11, 12, 13, 14, 15, 16).

<a id="symbol-e023cff98fa10a0f"></a>
#### `_priprav._stav` (vnořená funkce)

**ID:** `SYMBOL-e023cff98fa10a0f` · **Umístění:** `163–166` · **Role:** pomocná definice · **Vlastník:** [`_priprav`](#symbol-8648e97c8e6f54ea)

Vnořená asynchronní náhrada stavu; při `souhlas_spadne` vyhodí `RuntimeError`, jinak vrátí předaný stav. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_priprav`) na ř. 171.

<a id="symbol-369ddd040bc9e49f"></a>
#### `_priprav._pocet` (vnořená funkce)

**ID:** `SYMBOL-369ddd040bc9e49f` · **Umístění:** `168–169` · **Role:** pomocná definice · **Vlastník:** [`_priprav`](#symbol-8648e97c8e6f54ea)

Vnořená asynchronní náhrada počtu integrací; vrátí předané počty, jinak nulové z [`_pocty`](#symbol-219dbe6432d19eaa). Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_priprav`) na ř. 173.

<a id="symbol-8003137071875613"></a>
#### `_Vysledek`

**ID:** `SYMBOL-8003137071875613` · **Umístění:** `235–246` · **Role:** pomocná definice

Atrapa výsledku dotazu nad seznamem řádků. Podle výskytu jména ve zdroji ho žádný z 27 případů modulu nevolá přímo; používá ho helper [`_FakeDb`](#symbol-e0a682e8fc49280b).

<a id="symbol-f4918cc4799f62ba"></a>
#### `_Vysledek.__init__` (metoda)

**ID:** `SYMBOL-f4918cc4799f62ba` · **Umístění:** `236–237` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-8003137071875613)

Uloží řádky.

<a id="symbol-d73d8db0e6114c19"></a>
#### `_Vysledek.all` (metoda)

**ID:** `SYMBOL-d73d8db0e6114c19` · **Umístění:** `239–240` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-8003137071875613)

Vrátí řádky.

<a id="symbol-29638763d35ac401"></a>
#### `_Vysledek.scalars` (metoda)

**ID:** `SYMBOL-29638763d35ac401` · **Umístění:** `242–243` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-8003137071875613)

Vrátí sebe.

<a id="symbol-37034009f6b9eed4"></a>
#### `_Vysledek.first` (metoda)

**ID:** `SYMBOL-37034009f6b9eed4` · **Umístění:** `245–246` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-8003137071875613)

Vrátí první řádek nebo `None`; podle komentáře jen pro úplnost rozhraní (`pragma: no cover`).

<a id="symbol-e0a682e8fc49280b"></a>
#### `_FakeDb`

**ID:** `SYMBOL-e0a682e8fc49280b` · **Umístění:** `249–261` · **Role:** pomocná definice

Falešná session s frontou výsledků; podle docstringu jeden dotaz na souhlasy a pak jeden na položku `INTEGRACE`. Podle výskytu jména ve zdroji ho žádný z 27 případů modulu nevolá přímo; používá ho helper [`_db`](#symbol-ec8ef8610f995d29).

<a id="symbol-05fc94609f2dfba5"></a>
#### `_FakeDb.__init__` (metoda)

**ID:** `SYMBOL-05fc94609f2dfba5` · **Umístění:** `255–256` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-e0a682e8fc49280b)

Vstupy: souhlasy a seznam sbírajících po zdrojích; složí z nich frontu.

<a id="symbol-d10f37a43f4e7c73"></a>
#### `_FakeDb.execute` (metoda)

**ID:** `SYMBOL-d10f37a43f4e7c73` · **Umístění:** `258–261` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-e0a682e8fc49280b)

Asynchronní; při prázdné frontě vyhodí `AssertionError`, jinak vrátí [`_Vysledek`](#symbol-8003137071875613) s první položkou fronty.

<a id="symbol-ec8ef8610f995d29"></a>
#### `_db`

**ID:** `SYMBOL-ec8ef8610f995d29` · **Umístění:** `264–266` · **Role:** pomocná definice

Vstupy: souhlasy a sbírající u Dexcomu, Libre, Garminu a Oury. Vrátí [`_FakeDb`](#symbol-e0a682e8fc49280b) s frontou v tomto pořadí. Podle výskytu jména ve zdroji ho používají 4 z 27 případů modulu (č. 19, 20, 21, 27).

<a id="symbol-a326aa7be7d9949e"></a>
#### `test_prehled_pri_chybe_vrati_NEVIME_a_ne_nuly._Rozbita` (vnořená třída)

**ID:** `SYMBOL-a326aa7be7d9949e` · **Umístění:** `311–313` · **Role:** pomocná definice · **Vlastník:** [případ 4.22 `test_prehled_pri_chybe_vrati_NEVIME_a_ne_nuly`](#symbol-4a8d1defb5cb968a)

Vnořená falešná session případu, jejíž dotaz selže. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 22) na ř. 315.

<a id="symbol-32b3cc01334c862c"></a>
#### `test_prehled_pri_chybe_vrati_NEVIME_a_ne_nuly._Rozbita.execute` (metoda)

**ID:** `SYMBOL-32b3cc01334c862c` · **Umístění:** `312–313` · **Role:** pomocná definice · **Vlastník:** [`test_prehled_pri_chybe_vrati_NEVIME_a_ne_nuly._Rozbita`](#symbol-a326aa7be7d9949e)

Asynchronní; vyhodí `RuntimeError`.

<a id="symbol-fff0c33f1f2746a5"></a>
#### `_Text`

**ID:** `SYMBOL-fff0c33f1f2746a5` · **Umístění:** `324–326` · **Role:** pomocná definice

Atrapa textu souhlasu s jediným atributem `ma_text`. Podle výskytu jména ve zdroji ho používají 4 z 27 případů modulu (č. 23, 24, 25, 26).

<a id="symbol-fea3fbddd536fbfb"></a>
#### `_Text.__init__` (metoda)

**ID:** `SYMBOL-fea3fbddd536fbfb` · **Umístění:** `325–326` · **Role:** pomocná definice · **Vlastník:** [`_Text`](#symbol-fff0c33f1f2746a5)

Uloží příznak `ma_text`.

<a id="symbol-3156aa145a8db58e"></a>
#### `_sluzba`

**ID:** `SYMBOL-3156aa145a8db58e` · **Umístění:** `329–336` · **Role:** pomocná definice

Bez vstupu importuje [`ConsentService`](../backend/souhlasy-sluzba.md#symbol-4940d242b7ec2259) a vrátí instanci s prázdnou session; když import selže, případ přeskočí (`pytest.skip`). Podle výskytu jména ve zdroji ho používají 4 z 27 případů modulu (č. 23, 24, 25, 26).

<a id="symbol-b33b959ec4f78aa4"></a>
#### `_vystup`

**ID:** `SYMBOL-b33b959ec4f78aa4` · **Umístění:** `342–343` · **Role:** pomocná definice

Vstup: příznak `needs`. Vrátí výstup s účelem `_UCEL` ve stavu `revoked` a daným `needs_reconsent`. Podle výskytu jména ve zdroji ho používají 4 z 27 případů modulu (č. 23, 24, 25, 26).

<a id="symbol-65c3aadd73f4fc54"></a>
#### `test_priznak_pro_appku_vznika_jen_z_JISTOTY._v` (vnořená funkce)

**ID:** `SYMBOL-65c3aadd73f4fc54` · **Umístění:** `356–357` · **Role:** pomocná definice · **Vlastník:** [případ 4.23 `test_priznak_pro_appku_vznika_jen_z_JISTOTY`](#symbol-189ab6aacc2b19b9)

Vnořená asynchronní náhrada `potreba_obnovit` se vstupy session a ID uživatele; vrátí parametrizovaný verdikt. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 23) na ř. 359.

<a id="symbol-2367625b6a9b51ec"></a>
#### `test_ucel_bez_textu_se_NENABIZI._v` (vnořená funkce)

**ID:** `SYMBOL-2367625b6a9b51ec` · **Umístění:** `371–372` · **Role:** pomocná definice · **Vlastník:** [případ 4.24 `test_ucel_bez_textu_se_NENABIZI`](#symbol-d340d6c1b8d1e716)

Vnořená asynchronní náhrada `potreba_obnovit` se vstupy session a ID uživatele; vrátí `Verdikt(True, STAV_CHYBI, DUVOD_CHYBI)`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 24) na ř. 374.

<a id="symbol-a2b6031db5b816ff"></a>
#### `test_uz_rozsvicene_se_neprepisuje._v` (vnořená funkce)

**ID:** `SYMBOL-a2b6031db5b816ff` · **Umístění:** `382–383` · **Role:** pomocná definice · **Vlastník:** [případ 4.25 `test_uz_rozsvicene_se_neprepisuje`](#symbol-63d8fe4da4c098e6)

Vnořená asynchronní náhrada `potreba_obnovit` se vstupy session a ID uživatele; vyhodí `AssertionError` (podle komentáře se nemá zavolat). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 25) na ř. 385.

<a id="symbol-459bc571afc40f3d"></a>
#### `test_vyjimka_NESHODI_cely_GET_consents._v` (vnořená funkce)

**ID:** `SYMBOL-459bc571afc40f3d` · **Umístění:** `393–394` · **Role:** pomocná definice · **Vlastník:** [případ 4.26 `test_vyjimka_NESHODI_cely_GET_consents`](#symbol-c1e154aa60e46a0b)

Vnořená asynchronní náhrada `potreba_obnovit` se vstupy session a ID uživatele; vyhodí `RuntimeError`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 26) na ř. 396.

## Modul 5: `test_ocekavane_zdroje_pacienta_2026_09_23.py`

**Zdroj:** `backend/tests/test_ocekavane_zdroje_pacienta_2026_09_23.py`

Serverový modul z 23. 9. 2026 podle docstringu zamyká blok `sources` dohledu ze `services/patient_sources_service.py`: čistou klasifikaci [`classify_source`](../backend/pacientske-zdroje.md#symbol-4fa580eda2c8124e) (stavy `ok`, `stale`, `no_data`, `unknown` a `not_expected`), nepřítomnost čísel s plovoucí čárkou v bloku, souhlas `third_party_integrations` (bez něj se sondy nespustí), kotvy Garminu, Oury a Health Connect, záměr uživatele a napojení na [`collect_patient_ops`](../backend/dohled-pacientu.md#symbol-4c57d709905c89d1). Bez databáze: sondy [`collect_for_user`](../backend/pacientske-zdroje.md#symbol-c2a6d553d773893c) a [`_probe_source`](../backend/pacientske-zdroje.md#symbol-abb2074e88268c4a) běží nad atrapou [`_Db`](#symbol-5e687364c202efd0) a náhradami přes `monkeypatch`, které zapojují [`_patch_consent`](#symbol-68524cc6b6af854a), [`_patch_intents`](#symbol-569bd0af12007de6) a [`_run_probe`](#symbol-47c12fec4e2acbf6). Čas `NOW` je 23. 9. 2026 12:00 UTC; posun počítá [`_ago`](#symbol-2c96de576f2602fe), klasifikaci s výchozími argumenty volá [`_c`](#symbol-eef431ab0bc84d45) a hodnoty bloku prochází [`_walk`](#symbol-bbe9c868ab8ba108). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (conftest popisuje přijatá reference W2-01). Případy jsou synchronní; asynchronní produkční funkce volají přes `asyncio.run`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-3ccf6bebae806578"></a>
#### 1. Čeká se a data jsou čerstvá: ok

**ID:** `SYMBOL-3ccf6bebae806578` · **Funkce:** `62–64` · **Původní název:** `test_ceka_se_a_cerstve_je_ok`

**Příprava:** [`_c`](#symbol-eef431ab0bc84d45) pro Ouru s daty před 5 h a pro Dexcom s daty před 4 min.

**Požadovaný assert contract:** Oba výsledky mají stav `ok`.

**Meze:** Prahy čerstvosti se nečtou, jen dva body. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-ca13fe86c15d5bbd"></a>
#### 2. Čeká se a data jsou stará: stale

**ID:** `SYMBOL-ca13fe86c15d5bbd` · **Funkce:** `67–71` · **Původní název:** `test_ceka_se_a_stare_je_stale`

**Příprava:** Oura s daty před 80 h; Dexcom před 45 min; Garmin před 4 h.

**Požadovaný assert contract:** Oura má stav `stale`, `age_seconds` 80 × 3600 a kotvu `data`; Dexcom i Garmin mají `stale`.

**Meze:** Tři body. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-9cbb645320e86e5a"></a>
#### 3. Čeká se a nikdy nic nepřišlo: no_data

**ID:** `SYMBOL-9cbb645320e86e5a` · **Funkce:** `74–76` · **Původní název:** `test_ceka_se_a_nikdy_nic_je_no_data`

**Příprava:** Oura bez data posledních dat.

**Požadovaný assert contract:** Stav `no_data`, kotva `None` a `age_seconds` `None`.

**Meze:** Jeden zdroj. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-12fbf9ecdad98174"></a>
#### 4. Nevíme a nic nepřišlo: unknown, ne ok

**ID:** `SYMBOL-12fbf9ecdad98174` · **Funkce:** `79–81` · **Původní název:** `test_nevime_a_nic_je_unknown_ne_ok`

**Příprava:** Očekávání `None`, detekce `none`, bez dat.

**Požadovaný assert contract:** Stav `unknown`.

**Meze:** Jeden zdroj. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-5aaa433c58a280ae"></a>
#### 5. Nevíme a nedávná data rozhodnou

**ID:** `SYMBOL-5aaa433c58a280ae` · **Funkce:** `84–87` · **Původní název:** `test_nevime_a_nedavna_data_rozhodnou_data`

**Příprava:** Očekávání `None` s daty před 5 h a před 5 dny.

**Požadovaný assert contract:** První má stav `ok`; druhý `stale` s detekcí `data`.

**Meze:** Dva body. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-87195c5d034645b5"></a>
#### 6. Nevíme a stará data: not_expected

**ID:** `SYMBOL-87195c5d034645b5` · **Funkce:** `90–92` · **Původní název:** `test_nevime_a_stara_data_je_not_expected`

**Příprava:** Očekávání `None` s daty před 40 dny.

**Požadovaný assert contract:** Stav `not_expected` s detekcí `data_old`.

**Meze:** Hranici 30 dní z docstringu přímo nezkouší. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-65d78772d39997c7"></a>
#### 7. Nečeká se: not_expected i s čerstvými daty

**ID:** `SYMBOL-65d78772d39997c7` · **Funkce:** `95–96` · **Původní název:** `test_neceka_se_je_not_expected_i_s_cerstvymi_daty`

**Příprava:** Očekávání `False`, data před 1 min.

**Požadovaný assert contract:** Stav `not_expected`.

**Meze:** Jeden zdroj. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-ae0e6f0fe6101793"></a>
#### 8. Kotva inserted se přenese

**ID:** `SYMBOL-ae0e6f0fe6101793` · **Funkce:** `99–100` · **Původní název:** `test_kotva_inserted_se_prenese`

**Příprava:** Data před 1 h s kotvou `inserted`.

**Požadovaný assert contract:** Výsledek má kotvu `inserted`.

**Meze:** Stav nekontroluje. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-cbc72813009f87d7"></a>
#### 9. V bloku není číslo s plovoucí čárkou

**ID:** `SYMBOL-cbc72813009f87d7` · **Funkce:** `105–109` · **Původní název:** `test_v_bloku_neni_float`

**Příprava:** Data 90,7 s před `NOW`.

**Požadovaný assert contract:** [`_walk`](#symbol-bbe9c868ab8ba108) v klasifikaci nenajde žádné `float` a `age_seconds` je `int`.

**Meze:** Jedna klasifikace. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-6e6d2b13ad3c458e"></a>
#### 10. Bez souhlasu se nepošle nic a sondy se nespustí

**ID:** `SYMBOL-6e6d2b13ad3c458e` · **Funkce:** `139–149` · **Původní název:** `test_bez_souhlasu_se_neposle_nic_a_sondy_se_nespusti`

**Příprava:** [`_patch_consent`](#symbol-68524cc6b6af854a) se stavem `missing`; vnořená [`test_bez_souhlasu_se_neposle_nic_a_sondy_se_nespusti.probe`](#symbol-307f7dfdf48ae4c2) nahradí `_probe_source` a zaznamená volání.

**Požadovaný assert contract:** `collect_for_user` nad [`_Db`](#symbol-5e687364c202efd0) vrátí přesně `consent` `missing`, `items` `None` a prázdný `not_expected`; sonda se nezavolá.

**Meze:** Jeden stav souhlasu. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-666c198c50d811b2"></a>
#### 11. Neznámý souhlas je fail-closed

**ID:** `SYMBOL-666c198c50d811b2` · **Funkce:** `152–155` · **Původní název:** `test_neznamy_souhlas_je_fail_closed`

**Příprava:** Stav souhlasu `unknown`.

**Požadovaný assert contract:** `items` je `None` a `consent` `unknown`.

**Meze:** Že se sondy nespustí, zde výslovně nepočítá; sondu nenahrazuje. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-cb2b8466a747e4d7"></a>
#### 12. Účel souhlasu kryje zdroje třetích stran

**ID:** `SYMBOL-cb2b8466a747e4d7` · **Funkce:** `158–160` · **Původní název:** `test_ucel_souhlasu_kryje_zdroje_tretich_stran`

**Příprava:** Importuje `ConsentPurpose`.

**Požadovaný assert contract:** `CONSENT_PURPOSE` se rovná hodnotě `THIRD_PARTY_INTEGRATIONS`.

**Meze:** Kontrola konstanty. Vazba: bez CALC karty (případ kontroluje text zdroje, překladové klíče nebo konstanty, ne výpočet).

<a id="symbol-6f45ded98cbd5da6"></a>
#### 13. Garmin: kotva je nejstarší známá metrika a jmenuje, co nechodí

**ID:** `SYMBOL-6f45ded98cbd5da6` · **Funkce:** `204–210` · **Původní název:** `test_garmin_kotva_je_nejstarsi_znama_metrika_a_jmenuje_co_nechodi`

**Příprava:** [`_run_probe`](#symbol-47c12fec4e2acbf6) pro `garmin`: spárováno, kroky před 2 min, tep před 3 dny.

**Požadovaný assert contract:** Stav `stale`, `age_seconds` 3 × 86 400, `stale_metrics` jen `heart_rate` a detekce `device_token`.

**Meze:** Dvě metriky, ostatní `None`. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-98c65810e22d02fb"></a>
#### 14. Garmin spárovaný bez dat: no_data

**ID:** `SYMBOL-98c65810e22d02fb` · **Funkce:** `213–215` · **Původní název:** `test_garmin_sparovano_bez_dat_je_no_data`

**Příprava:** Spárováno, bez metrik.

**Požadovaný assert contract:** Stav `no_data`.

**Meze:** Jeden stav. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-2787e7390270fefe"></a>
#### 15. Oura přizná kotvu inserted

**ID:** `SYMBOL-2787e7390270fefe` · **Funkce:** `218–221` · **Původní název:** `test_oura_kotva_inserted_se_prizna`

**Příprava:** Oura připojená, kotva (před 2 h, `inserted`).

**Požadovaný assert contract:** Stav `ok` a kotva `inserted`.

**Meze:** Jeden stav. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-a28072eea6372ff7"></a>
#### 16. Dexcom z hlášení telefonu

**ID:** `SYMBOL-a28072eea6372ff7` · **Funkce:** `224–227` · **Původní název:** `test_dexcom_z_hlaseni_telefonu`

**Příprava:** Heartbeat se zdrojem `dexcom_g7`, poslední CGM před 3 min.

**Požadovaný assert contract:** Stav `ok` a detekce `heartbeat`.

**Meze:** Jeden stav. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-7cdfe137e673a392"></a>
#### 17. Libre bez připojení se starými daty: not_expected

**ID:** `SYMBOL-7cdfe137e673a392` · **Funkce:** `230–233` · **Původní název:** `test_libre_bez_pripojeni_a_se_starymi_daty_je_not_expected`

**Příprava:** Heartbeat se zdrojem `dexcom_g7`, poslední CGM před 60 dny, sonda `libre`.

**Požadovaný assert contract:** Stav `not_expected` a `expected` `None`.

**Meze:** Jeden stav. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-5e2911aec6828380"></a>
#### 18. Health Connect bez hlášení a bez dat: unknown

**ID:** `SYMBOL-5e2911aec6828380` · **Funkce:** `236–239` · **Původní název:** `test_health_connect_bez_hlaseni_a_bez_dat_je_unknown`

**Příprava:** Sonda `health_connect` bez heartbeatu a dat.

**Požadovaný assert contract:** Stav `unknown`, `expected` `None` a neprázdná poznámka `note`.

**Meze:** Text poznámky nekontroluje. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-35a4c8b7ffcae724"></a>
#### 19. Health Connect s kotvou date

**ID:** `SYMBOL-35a4c8b7ffcae724` · **Funkce:** `242–245` · **Původní název:** `test_health_connect_kotva_date`

**Příprava:** Heartbeat s povoleným Health Connect, kotva (před 10 h, `date`).

**Požadovaný assert contract:** Stav `ok`, kotva `date` a detekce `heartbeat`.

**Meze:** Jeden stav. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-1fe5124a8a687681"></a>
#### 20. Kotva Health Connect bere den dat, ne created_at

**ID:** `SYMBOL-1fe5124a8a687681` · **Funkce:** `248–268` · **Původní název:** `test_hc_anchor_bere_den_dat_ne_created_at`

**Příprava:** Vnořené třídy [`test_hc_anchor_bere_den_dat_ne_created_at._R`](#symbol-6868a59ca4a69cd8) a [`test_hc_anchor_bere_den_dat_ne_created_at._HcDb`](#symbol-6d90008b66d0f06b): dotaz na `health_connect_hr_readings` vrátí `None`, jiný dotaz datum 22. 9. 2026; volá [`_hc_anchor`](../backend/pacientske-zdroje.md#symbol-53249ea4fbacd7b6).

**Požadovaný assert contract:** Kotva je `date` a čas posledních dat 23. 9. 2026 00:00 UTC (konec dne).

**Meze:** Atrapa rozlišuje dotazy jen podle textu SQL. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-6f3278e7af1d8527"></a>
#### 21. Záměr dont_use přebije token

**ID:** `SYMBOL-6f3278e7af1d8527` · **Funkce:** `271–274` · **Původní název:** `test_zamer_dont_use_prebije_token`

**Příprava:** Garmin spárovaný s kroky před 1 min a záměrem `False`.

**Požadovaný assert contract:** Stav `not_expected` a detekce `intent`.

**Meze:** Jeden stav. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-d0ddd5955a8199be"></a>
#### 22. Selhání sondy jednoho zdroje je unknown jen pro něj

**ID:** `SYMBOL-d0ddd5955a8199be` · **Funkce:** `279–296` · **Zmrazený rozsah (historie):** `279–295` · **Původní název:** `test_selhani_sondy_jednoho_zdroje_je_unknown_jen_pro_nej`

**Příprava:** Souhlas `granted`, prázdné záměry; vnořená [`test_selhani_sondy_jednoho_zdroje_je_unknown_jen_pro_nej.probe`](#symbol-35a35c6eb04dd149) pro Ouru vyhodí `RuntimeError`, jinak vrátí klasifikaci „nečeká se“.

**Požadovaný assert contract:** Oura má stav `unknown` s detekcí `probe_failed`, Garmin `not_expected`, seznam `not_expected` je přesně garmin, dexcom, libre, health_connect a syai a v bloku není `float`.

**Meze:** Pořadí `SOURCE_KEYS` je dané produkcí; podle komentáře je `syai` na konci od 27. 10. 2026. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-4793e5ae4120741b"></a>
#### 23. Vyhodnocení pacienta: blok zdrojů nevstupuje do důvodů

**ID:** `SYMBOL-4793e5ae4120741b` · **Funkce:** `299–308` · **Zmrazený rozsah (historie):** `298–307` · **Původní název:** `test_evaluate_patient_stav_bloku_nemeni`

**Příprava:** Volá [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) s CGM před 3 min a bez heartbeatu.

**Požadovaný assert contract:** Výsledek nemá klíč `sources`, důvody obsahují `heartbeat_never` a žádný důvod neobsahuje `oura`, `garmin` ani `source`.

**Meze:** Docstring mluví o tom, že stav a důvody zůstanou beze změny; případ volá čistou funkci jen jednou a s blokem zdrojů ji neporovnává. Fixture `monkeypatch` nepoužije. Vazba: bez CALC karty (případ kontroluje noční okno a zónu dohledu nad pacienty nebo text zdroje; přijatá reference dohledu pacientů CALC ID nemá).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-ocekavane-zdroje-pacienta-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_ocekavane_zdroje_pacienta_2026_09_23.py` · **Umístění:** `1–313` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vyjmenovává sedm zamčených bodů a uvádí, že body 3–7 běží bez PostgreSQL nad nahrazenými sondami. Importuje `asyncio`, `asynccontextmanager`, `datetime` a `services.patient_sources_service` jako `pss`.

<a id="symbol-2c96de576f2602fe"></a>
#### `_ago`

**ID:** `SYMBOL-2c96de576f2602fe` · **Umístění:** `39–40` · **Role:** pomocná definice

Vstup: pojmenované složky `timedelta`. Vrátí `NOW` minus tento posun. Podle výskytu jména ve zdroji ho používá 13 z 23 případů modulu (č. 1, 2, 5, 6, 7, 8, 13, 15, 16, 17, 19, 21, 23).

<a id="symbol-bbe9c868ab8ba108"></a>
#### `_walk`

**ID:** `SYMBOL-bbe9c868ab8ba108` · **Umístění:** `43–51` · **Role:** pomocná definice

Vstup: hodnota. Generátor, který rekurzivně projde slovníky a seznamy a vydá listové hodnoty. Podle výskytu jména ve zdroji ho používají 2 z 23 případů modulu (č. 9, 22).

<a id="symbol-eef431ab0bc84d45"></a>
#### `_c`

**ID:** `SYMBOL-eef431ab0bc84d45` · **Umístění:** `56–59` · **Role:** pomocná definice

Vstupy: klíč zdroje (výchozí `oura`) a přepisy. Zavolá [`classify_source`](../backend/pacientske-zdroje.md#symbol-4fa580eda2c8124e) s výchozími hodnotami `now=NOW`, očekáváno, bez dat, kotva `data`, detekce `token`. Podle výskytu jména ve zdroji ho používá 9 z 23 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9).

<a id="symbol-5e687364c202efd0"></a>
#### `_Db`

**ID:** `SYMBOL-5e687364c202efd0` · **Umístění:** `114–120` · **Role:** pomocná definice

Atrapa session: `begin_nested` jako prázdný asynchronní kontext, dotaz vyhodí chybu. Podle výskytu jména ve zdroji ho používají 3 z 23 případů modulu (č. 10, 11, 22); dále helper [`_run_probe`](#symbol-47c12fec4e2acbf6).

<a id="symbol-a19dc2b6c0d93721"></a>
#### `_Db.begin_nested` (metoda)

**ID:** `SYMBOL-a19dc2b6c0d93721` · **Umístění:** `116–117` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-5e687364c202efd0)

Asynchronní kontextový správce (`asynccontextmanager`), který jen jednou vydá `None`.

<a id="symbol-23d40a8f631a9869"></a>
#### `_Db.execute` (metoda)

**ID:** `SYMBOL-23d40a8f631a9869` · **Umístění:** `119–120` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-5e687364c202efd0)

Asynchronní; vyhodí `AssertionError` s textem neočekávaného dotazu (podle komentáře se sondy nahrazují).

<a id="symbol-68524cc6b6af854a"></a>
#### `_patch_consent`

**ID:** `SYMBOL-68524cc6b6af854a` · **Umístění:** `123–126` · **Role:** pomocná definice

Vstupy: `monkeypatch` a stav. Nahradí [`_consent_state`](../backend/pacientske-zdroje.md#symbol-dc4f098775794a14) vnořenou [`_patch_consent.fake`](#symbol-699c3742d711f640). Podle výskytu jména ve zdroji ho používají 3 z 23 případů modulu (č. 10, 11, 22).

<a id="symbol-699c3742d711f640"></a>
#### `_patch_consent.fake` (vnořená funkce)

**ID:** `SYMBOL-699c3742d711f640` · **Umístění:** `124–125` · **Role:** pomocná definice · **Vlastník:** [`_patch_consent`](#symbol-68524cc6b6af854a)

Vnořená asynchronní náhrada; vrátí předaný stav souhlasu. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_patch_consent`) na ř. 126.

<a id="symbol-569bd0af12007de6"></a>
#### `_patch_intents`

**ID:** `SYMBOL-569bd0af12007de6` · **Umístění:** `129–134` · **Role:** pomocná definice

Vstupy: `monkeypatch` a záměry. Nahradí [`user_source_intents`](../backend/registr-wearables.md#symbol-4d062faecdcf0847) vnořenou [`_patch_intents.fake`](#symbol-d4e35881816a81f3). Podle výskytu jména ve zdroji ho používá 1 z 23 případů modulu (č. 22).

<a id="symbol-d4e35881816a81f3"></a>
#### `_patch_intents.fake` (vnořená funkce)

**ID:** `SYMBOL-d4e35881816a81f3` · **Umístění:** `132–133` · **Role:** pomocná definice · **Vlastník:** [`_patch_intents`](#symbol-569bd0af12007de6)

Vnořená asynchronní náhrada; vrátí kopii záměrů. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_patch_intents`) na ř. 134.

<a id="symbol-307f7dfdf48ae4c2"></a>
#### `test_bez_souhlasu_se_neposle_nic_a_sondy_se_nespusti.probe` (vnořená funkce)

**ID:** `SYMBOL-307f7dfdf48ae4c2` · **Umístění:** `143–144` · **Role:** pomocná definice · **Vlastník:** [případ 5.10 `test_bez_souhlasu_se_neposle_nic_a_sondy_se_nespusti`](#symbol-6e6d2b13ad3c458e)

Vnořená asynchronní náhrada sondy; přidá záznam do seznamu volání. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 145.

<a id="symbol-47c12fec4e2acbf6"></a>
#### `_run_probe`

**ID:** `SYMBOL-47c12fec4e2acbf6` · **Umístění:** `165–201` · **Role:** pomocná definice

Vstupy: `monkeypatch`, klíč zdroje, heartbeat, záměr a pojmenované náhradní hodnoty. Nahradí [`spec_for`](../backend/registr-wearables.md#symbol-9076b48708ed9b3e) (lambda nad slovníkem dvou specifikací [`_run_probe._Spec`](#symbol-1365346825511ee6)), [`last_by_metric`](../backend/garmin-dohledove-metriky.md#symbol-cf420433851ab307), [`_cgm_connection_active`](../backend/pacientske-zdroje.md#symbol-ad741cb55e0775fa), [`_cgm_last`](../backend/pacientske-zdroje.md#symbol-a00e7c89e1aaa70e) a [`_hc_anchor`](../backend/pacientske-zdroje.md#symbol-53249ea4fbacd7b6) vnořenými funkcemi a vrátí výsledek [`_probe_source`](../backend/pacientske-zdroje.md#symbol-abb2074e88268c4a) pro uživatele 1 v čase `NOW` přes `asyncio.run`. Podle výskytu jména ve zdroji ho používá 8 z 23 případů modulu (č. 13, 14, 15, 16, 17, 18, 19, 21).

<a id="symbol-7a9c5e53962527c4"></a>
#### `_run_probe.detect_oura` (vnořená funkce)

**ID:** `SYMBOL-7a9c5e53962527c4` · **Umístění:** `169–170` · **Role:** pomocná definice · **Vlastník:** [`_run_probe`](#symbol-47c12fec4e2acbf6)

Vnořená asynchronní detekce Oury; vrátí hodnotu `oura_connected`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_run_probe`) na ř. 195.

<a id="symbol-fd5ee96f3c7cf005"></a>
#### `_run_probe.anchor_oura` (vnořená funkce)

**ID:** `SYMBOL-fd5ee96f3c7cf005` · **Umístění:** `172–173` · **Role:** pomocná definice · **Vlastník:** [`_run_probe`](#symbol-47c12fec4e2acbf6)

Vnořená asynchronní kotva; vrátí `oura_anchor`, jinak (`None`, `None`). Používá ji specifikace Oury i Garminu. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_run_probe`) na ř. 195.

<a id="symbol-519bcbae522bb97f"></a>
#### `_run_probe.detect_garmin` (vnořená funkce)

**ID:** `SYMBOL-519bcbae522bb97f` · **Umístění:** `175–176` · **Role:** pomocná definice · **Vlastník:** [`_run_probe`](#symbol-47c12fec4e2acbf6)

Vnořená asynchronní detekce Garminu; vrátí `garmin_connected`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_run_probe`) na ř. 195.

<a id="symbol-fecfee5f8a5d8d30"></a>
#### `_run_probe.last_by_metric` (vnořená funkce)

**ID:** `SYMBOL-fecfee5f8a5d8d30` · **Umístění:** `178–179` · **Role:** pomocná definice · **Vlastník:** [`_run_probe`](#symbol-47c12fec4e2acbf6)

Vnořená asynchronní náhrada; pro klíče `METRIC_KIND` vrátí čas z `garmin_metrics`, jinak `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_run_probe`) na ř. 197.

<a id="symbol-1364ec959bbe1be7"></a>
#### `_run_probe.cgm_active` (vnořená funkce)

**ID:** `SYMBOL-1364ec959bbe1be7` · **Umístění:** `181–182` · **Role:** pomocná definice · **Vlastník:** [`_run_probe`](#symbol-47c12fec4e2acbf6)

Vnořená asynchronní náhrada aktivního připojení CGM; vrátí `cgm_connection`, výchozí `False`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_run_probe`) na ř. 198.

<a id="symbol-000732b04b93411b"></a>
#### `_run_probe.cgm_last` (vnořená funkce)

**ID:** `SYMBOL-000732b04b93411b` · **Umístění:** `184–185` · **Role:** pomocná definice · **Vlastník:** [`_run_probe`](#symbol-47c12fec4e2acbf6)

Vnořená asynchronní náhrada posledního CGM; vrátí `cgm_last`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_run_probe`) na ř. 199.

<a id="symbol-5bf93bfb00816000"></a>
#### `_run_probe.hc_anchor` (vnořená funkce)

**ID:** `SYMBOL-5bf93bfb00816000` · **Umístění:** `187–188` · **Role:** pomocná definice · **Vlastník:** [`_run_probe`](#symbol-47c12fec4e2acbf6)

Vnořená asynchronní kotva Health Connect; vrátí `hc_anchor`, jinak (`None`, `None`). Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_run_probe`) na ř. 200.

<a id="symbol-1365346825511ee6"></a>
#### `_run_probe._Spec` (vnořená třída)

**ID:** `SYMBOL-1365346825511ee6` · **Umístění:** `190–193` · **Role:** pomocná definice · **Vlastník:** [`_run_probe`](#symbol-47c12fec4e2acbf6)

Vnořená atrapa specifikace zdroje s detekcí a objektem čerstvosti. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_run_probe`) na ř. 195.

<a id="symbol-1285f247b9464fa0"></a>
#### `_run_probe._Spec.__init__` (metoda)

**ID:** `SYMBOL-1285f247b9464fa0` · **Umístění:** `191–193` · **Role:** pomocná definice · **Vlastník:** [`_run_probe._Spec`](#symbol-1365346825511ee6)

Uloží detekci jako `detect_connected` a vytvoří objekt čerstvosti se statickou metodou `anchor`.

<a id="symbol-6868a59ca4a69cd8"></a>
#### `test_hc_anchor_bere_den_dat_ne_created_at._R` (vnořená třída)

**ID:** `SYMBOL-6868a59ca4a69cd8` · **Umístění:** `252–257` · **Role:** pomocná definice · **Vlastník:** [případ 5.20 `test_hc_anchor_bere_den_dat_ne_created_at`](#symbol-1fe5124a8a687681)

Vnořená atrapa výsledku se skalární hodnotou. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 20) na ř. 263, 264.

<a id="symbol-2d2013e3f902979f"></a>
#### `test_hc_anchor_bere_den_dat_ne_created_at._R.__init__` (metoda)

**ID:** `SYMBOL-2d2013e3f902979f` · **Umístění:** `253–254` · **Role:** pomocná definice · **Vlastník:** [`test_hc_anchor_bere_den_dat_ne_created_at._R`](#symbol-6868a59ca4a69cd8)

Uloží hodnotu.

<a id="symbol-c05d07ac3fdb0156"></a>
#### `test_hc_anchor_bere_den_dat_ne_created_at._R.scalar` (metoda)

**ID:** `SYMBOL-c05d07ac3fdb0156` · **Umístění:** `256–257` · **Role:** pomocná definice · **Vlastník:** [`test_hc_anchor_bere_den_dat_ne_created_at._R`](#symbol-6868a59ca4a69cd8)

Vrátí hodnotu.

<a id="symbol-6d90008b66d0f06b"></a>
#### `test_hc_anchor_bere_den_dat_ne_created_at._HcDb` (vnořená třída)

**ID:** `SYMBOL-6d90008b66d0f06b` · **Umístění:** `259–264` · **Role:** pomocná definice · **Vlastník:** [případ 5.20 `test_hc_anchor_bere_den_dat_ne_created_at`](#symbol-1fe5124a8a687681)

Vnořená falešná session rozlišující dotazy podle textu SQL. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 20) na ř. 266.

<a id="symbol-86b0701641b0644f"></a>
#### `test_hc_anchor_bere_den_dat_ne_created_at._HcDb.execute` (metoda)

**ID:** `SYMBOL-86b0701641b0644f` · **Umístění:** `260–264` · **Role:** pomocná definice · **Vlastník:** [`test_hc_anchor_bere_den_dat_ne_created_at._HcDb`](#symbol-6d90008b66d0f06b)

Asynchronní; pro dotaz obsahující `health_connect_hr_readings` vrátí výsledek s `None`, jinak s datem 22. 9. 2026.

<a id="symbol-35a35c6eb04dd149"></a>
#### `test_selhani_sondy_jednoho_zdroje_je_unknown_jen_pro_nej.probe` (vnořená funkce)

**ID:** `SYMBOL-35a35c6eb04dd149` · **Umístění:** `283–287` · **Role:** pomocná definice · **Vlastník:** [případ 5.22 `test_selhani_sondy_jednoho_zdroje_je_unknown_jen_pro_nej`](#symbol-d0ddd5955a8199be)

Vnořená asynchronní náhrada sondy; pro `oura` vyhodí `RuntimeError`, jinak vrátí klasifikaci s očekáváním `False` a detekcí `token`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 22) na ř. 288.

## Modul 6: `test_odpojeni_kryje_vsechny_zamykane_zdroje_2026_09_15.py`

**Zdroj:** `backend/tests/test_odpojeni_kryje_vsechny_zamykane_zdroje_2026_09_15.py`

Serverový modul z 15. 9. 2026 podle docstringu hlídá rovnici: co účel souhlasu `third_party_integrations` zamyká, musí odvolání umět i vypnout. Zamykané routery hledá [`_zamykane_routery`](#symbol-586e82e557881e1e) textově (soubory `routers/*.py`, které obsahují `THIRD_PARTY_INTEGRATIONS` i `require_consent`), seznam odpojovaných integrací vrací [`_integrace`](#symbol-753b7284bfad48b6) (`INTEGRACE` ze `services/integrations_disconnect.py`). Slovník `BEZ_SERVEROVEHO_SBERU` vyjímá `health_connect` s důvodem (data posílá telefon) a slovník `ROUTER_PRO_KLIC` páruje klíče integrací s routery; konstanty `ROUTERS`, `SERVICES` a oba slovníky nemají vlastní identitu. Docstring zdůvodňuje textové měřidlo místo `ast.parse` rozdílem verzí Pythonu v sandboxu a v produkci. Volá [`popis_dopadu`](../backend/souhlasy-integrace.md#symbol-b3dfb0d144831586) a [`_nacti_model`](../backend/souhlasy-integrace.md#symbol-c9b6bf7a041f3f27). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (conftest popisuje přijatá reference W2-01). Případy jsou synchronní, bez databáze.

### Dohledatelné test cases

<a id="symbol-f36a3daf46f2f917"></a>
#### 1. Měřidlo opravdu našlo routery

**ID:** `SYMBOL-f36a3daf46f2f917` · **Funkce:** `82–88` · **Původní název:** `test_mericko_opravdu_naslo_routery`

**Příprava:** Výsledek [`_zamykane_routery`](#symbol-586e82e557881e1e).

**Požadovaný assert contract:** Množina je neprázdná a obsahuje `dexcom`.

**Meze:** Textové hledání dvou řetězců v souborech, ne kontrola závislostí FastAPI. Vazba: bez CALC karty (případ kontroluje soupis zámků a odpojení integrací nebo text pro uživatele, ne výpočet).

<a id="symbol-6261149eb021d103"></a>
#### 2. Měřidlo pozná, že něco chybí

**ID:** `SYMBOL-6261149eb021d103` · **Funkce:** `91–96` · **Původní název:** `test_mericko_pozna_ze_neco_chybi`

**Příprava:** Umělá množina zamykaných `dexcom` a `vymysleny_router`; kryté = routery z `ROUTER_PRO_KLIC` pro klíče z [`_integrace`](#symbol-753b7284bfad48b6) a výjimky.

**Požadovaný assert contract:** Rozdíl zamykaných a krytých je přesně `vymysleny_router`.

**Meze:** Negativní kontrola nad umělou množinou. Vazba: bez CALC karty (případ kontroluje soupis zámků a odpojení integrací nebo text pro uživatele, ne výpočet).

<a id="symbol-9ecf2d1d11cadb51"></a>
#### 3. Zamykaný zdroj jde i odpojit

**ID:** `SYMBOL-9ecf2d1d11cadb51` · **Funkce:** `100–110` · **Původní název:** `test_kazdy_zamykany_zdroj_jde_i_odpojit`

**Příprava:** Skutečné zamykané routery a kryté routery z `INTEGRACE`.

**Požadovaný assert contract:** Zamykané minus kryté minus výjimky je prázdné.

**Meze:** Textové měřidlo. Vazba: bez CALC karty (případ kontroluje soupis zámků a odpojení integrací nebo text pro uživatele, ne výpočet).

<a id="symbol-5512382b891d97fd"></a>
#### 4. Integrace má svůj zamykaný router

**ID:** `SYMBOL-5512382b891d97fd` · **Funkce:** `113–124` · **Původní název:** `test_kazda_integrace_ma_svuj_router`

**Příprava:** Pro položky `INTEGRACE` hledá router v `ROUTER_PRO_KLIC`.

**Požadovaný assert contract:** Pro klíč položky existuje router a ten je mezi zamykanými.

**Meze:** Textové měřidlo. Vazba: bez CALC karty (případ kontroluje soupis zámků a odpojení integrací nebo text pro uživatele, ne výpočet).

<a id="symbol-a087f234874c860b"></a>
#### 5. Důvody u výjimek nejsou prázdné

**ID:** `SYMBOL-a087f234874c860b` · **Funkce:** `127–132` · **Původní název:** `test_duvody_u_vyjimek_nejsou_prazdne`

**Příprava:** Výjimky `BEZ_SERVEROVEHO_SBERU`.

**Požadovaný assert contract:** Důvod po oříznutí mezer má aspoň 40 znaků.

**Meze:** Kontroluje délku textu, ne jeho pravdivost. Vazba: bez CALC karty (případ kontroluje soupis zámků a odpojení integrací nebo text pro uživatele, ne výpočet).

<a id="symbol-dc3d2839030c19e8"></a>
#### 6. Model integrace má vypínač

**ID:** `SYMBOL-dc3d2839030c19e8` · **Funkce:** `137–151` · **Dekorátor:** ř. 136 · **Původní název:** `test_model_ma_vypinac`

**Příprava:** Parametrizace klíče: `dexcom`, `libre`, `garmin` a `oura`; model načte `_nacti_model` pro položku `INTEGRACE`.

**Požadovaný assert contract:** Model má atributy `is_active` a `user_id`.

**Meze:** Kontroluje atributy třídy, ne databázový sloupec; migrace 0083 z docstringu se nečte. Vazba: bez CALC karty (případ kontroluje soupis zámků a odpojení integrací nebo text pro uživatele, ne výpočet).

<a id="symbol-6fd869d05865af0a"></a>
#### 7. Popis dopadu nepřezdí zdroj

**ID:** `SYMBOL-6fd869d05865af0a` · **Funkce:** `155–166` · **Původní název:** `test_popis_dopadu_nikdy_neprezdi_neznamy_zdroj`

**Příprava:** `popis_dopadu` s počty Dexcom 0, Libre 0, Garmin 2 a Oura 0.

**Požadovaný assert contract:** `zastavi_se` je přesně Garmin Connect, neobsahuje FreeStyle Libre a `nejiste` je prázdné.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje soupis zámků a odpojení integrací nebo text pro uživatele, ne výpočet).

<a id="symbol-55a7e68c7438ff17"></a>
#### 8. Popis dopadu odliší nulu od neznáma

**ID:** `SYMBOL-55a7e68c7438ff17` · **Funkce:** `169–178` · **Původní název:** `test_popis_dopadu_odlisi_nulu_od_neznama`

**Příprava:** Počty Dexcom 1, Libre 0, Garmin −1 a Oura −1.

**Požadovaný assert contract:** `zastavi_se` je přesně Dexcom; `nejiste` neobsahuje FreeStyle Libre a jako množina je Garmin Connect a Oura Ring.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje soupis zámků a odpojení integrací nebo text pro uživatele, ne výpočet).

<a id="symbol-b63ceca32d728b1e"></a>
#### 9. Popis dopadu nezamlčí neznámý klíč

**ID:** `SYMBOL-b63ceca32d728b1e` · **Funkce:** `181–186` · **Původní název:** `test_popis_dopadu_nezamlci_klic_ktery_nezna`

**Příprava:** Počty Dexcom 0 a neznámý klíč `novy_senzor` 3.

**Požadovaný assert contract:** `nejiste` obsahuje `novy_senzor`.

**Meze:** Ostatní pole nekontroluje. Vazba: bez CALC karty (případ kontroluje soupis zámků a odpojení integrací nebo text pro uživatele, ne výpočet).

<a id="symbol-7290b272c7e35b1b"></a>
#### 10. Prázdný vstup nic netvrdí

**ID:** `SYMBOL-7290b272c7e35b1b` · **Funkce:** `189–195` · **Původní název:** `test_popis_dopadu_prazdny_vstup_nic_netvrdi`

**Příprava:** Prázdný slovník počtů.

**Požadovaný assert contract:** `zastavi_se` je prázdné a `nejiste` má čtyři položky.

**Meze:** Jména položek nekontroluje. Vazba: bez CALC karty (případ kontroluje soupis zámků a odpojení integrací nebo text pro uživatele, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-odpojeni-kryje-vsechny-zamykane-zdroje-2026-09-15"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_odpojeni_kryje_vsechny_zamykane_zdroje_2026_09_15.py` · **Umístění:** `1–199` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje nález z 15. 9. 2026 (zamykané čtyři routery, odpojované dva) a odkazuje na `docs/CLAUDE-KNOWLEDGE-GOTCHAS.md` (nečteno). Importuje `Path` a `pytest`.

<a id="symbol-586e82e557881e1e"></a>
#### `_zamykane_routery`

**ID:** `SYMBOL-586e82e557881e1e` · **Umístění:** `65–72` · **Role:** pomocná definice

Bez vstupu projde soubory `routers/*.py` a vrátí množinu jmen souborů (bez přípony), jejichž text obsahuje `THIRD_PARTY_INTEGRATIONS` a zároveň `require_consent`. Podle výskytu jména ve zdroji ho používají 3 z 10 případů modulu (č. 1, 3, 4).

<a id="symbol-753b7284bfad48b6"></a>
#### `_integrace`

**ID:** `SYMBOL-753b7284bfad48b6` · **Umístění:** `75–78` · **Role:** pomocná definice

Bez vstupu importuje a vrátí seznam `INTEGRACE` ze `services.integrations_disconnect`. Podle výskytu jména ve zdroji ho používají 3 z 10 případů modulu (č. 2, 3, 4).

## Modul 7: `test_off_kontakt_diakritika_2026_10_01.py`

**Zdroj:** `backend/tests/test_off_kontakt_diakritika_2026_10_01.py`

Serverový modul z 1. 10. 2026 (nález auditu P3 NEW-INT-01-01) podle docstringu zamyká, že diakritika v nastavení `OFF_CONTACT` nebo `OFF_USER_AGENT` neshodí požadavek na Open Food Facts: hlavička `User-Agent` z [`user_agent`](../backend/potraviny-hledani.md#symbol-d355dd90cf15909f) (ochrana [`_bezpecna_hlavicka`](../backend/potraviny-hledani.md#symbol-806bb8e957b4dc39)) musí projít skutečným sestavením požadavku v knihovně `httpx`. Požadavek posílá [`_posli_jako_off`](#symbol-ee230f44b5c80426) přes paměťový transport `MockTransport`, bez sítě. Automatická fixture [`_cisty_stav`](#symbol-d1276beada3ee90a) před každým případem vyprázdní nastavení a stav varování. Kontakty v případech jsou syntetické (jméno a e-mail v testovací doméně); e-mailové adresy se na této stránce neopisují. Verzi v očekávané hlavičce bere z `BACKEND_VERSION`. Před importem aplikace nastaví přes `os.environ.setdefault` testovací `DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` a `ENVIRONMENT` (jen když v prostředí chybí); hodnoty se neopisují. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (conftest popisuje přijatá reference W2-01). Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-290110f07f9344e8"></a>
#### 1. Kontakt s diakritikou projde skutečným httpx

**ID:** `SYMBOL-290110f07f9344e8` · **Funkce:** `66–72` · **Původní název:** `test_kontakt_s_diakritikou_projde_skutecnym_httpx`

**Příprava:** Nastavení `off_contact` na syntetický kontakt se jménem „André“.

**Požadovaný assert contract:** Transport přijme právě jeden požadavek a jeho `User-Agent` obsahuje kontakt se jménem „Andre“ (bez čárky nad e). Očekávaná hlavička má tvar `GlucoBite/` + verze backendu a kontakt v závorce.

**Meze:** Jeden znak z latin-1. Vazba: bez CALC karty (případ kontroluje hlavičku `User-Agent` požadavku na Open Food Facts, ne výpočet).

<a id="symbol-d35da353223ba2c8"></a>
#### 2. Český kontakt se nezahodí

**ID:** `SYMBOL-d35da353223ba2c8` · **Funkce:** `75–80` · **Původní název:** `test_cesky_kontakt_se_nezahodi`

**Příprava:** Kontakt se jménem „Jiří Čermák“.

**Požadovaný assert contract:** `User-Agent` obsahuje kontakt jako „Jiri Cermak“ s původním e-mailem. Očekávaná hlavička má tvar `GlucoBite/` + verze backendu a kontakt v závorce.

**Meze:** Počet požadavků nekontroluje. Vazba: bez CALC karty (případ kontroluje hlavičku `User-Agent` požadavku na Open Food Facts, ne výpočet).

<a id="symbol-c3b180584f821920"></a>
#### 3. Přebití OFF_USER_AGENT s diakritikou

**ID:** `SYMBOL-c3b180584f821920` · **Funkce:** `83–87` · **Původní název:** `test_off_user_agent_s_diakritikou`

**Příprava:** Nastavení `off_user_agent` na celý řetězec verze 9.9 se jménem „Jiří“.

**Požadovaný assert contract:** `User-Agent` je tentýž řetězec s „Jiri“.

**Meze:** Jeden vstup. Vazba: bez CALC karty (případ kontroluje hlavičku `User-Agent` požadavku na Open Food Facts, ne výpočet).

<a id="symbol-b7e141ce966c3920"></a>
#### 4. Neplatný kontakt hlásí varování

**ID:** `SYMBOL-b7e141ce966c3920` · **Funkce:** `90–100` · **Původní název:** `test_neplatny_kontakt_hlasi_varovani`

**Příprava:** Kontakt „kontakt“ s emoji chleba; `caplog` WARNING loggeru `glucobite.food_lookup`; synchronní volání `user_agent()`.

**Požadovaný assert contract:** Výsledek končí „(contact not configured)“; některá zpráva logu obsahuje `off.user_agent_neplatny_znak` a `OFF_CONTACT` a žádná neobsahuje emoji.

**Meze:** Docstring říká, že log nesmí vyzývat k nastavení `OFF_CONTACT`; text výzvy případ nekontroluje. Vazba: bez CALC karty (případ kontroluje hlavičku `User-Agent` požadavku na Open Food Facts, ne výpočet).

<a id="symbol-fadc97f158716fd6"></a>
#### 5. ASCII kontakt beze změny

**ID:** `SYMBOL-fadc97f158716fd6` · **Funkce:** `103–108` · **Původní název:** `test_ascii_kontakt_beze_zmeny`

**Příprava:** Platný ASCII kontakt „Provoz GlucoBite“ s e-mailem.

**Požadovaný assert contract:** `User-Agent` obsahuje kontakt přesně tak, jak je nastavený. Očekávaná hlavička má tvar `GlucoBite/` + verze backendu a kontakt v závorce.

**Meze:** Pojistka; podle docstringu prochází i před opravou. Vazba: bez CALC karty (případ kontroluje hlavičku `User-Agent` požadavku na Open Food Facts, ne výpočet).

<a id="symbol-190e83a102997105"></a>
#### 6. CR a LF se dál odstraní

**ID:** `SYMBOL-190e83a102997105` · **Funkce:** `111–117` · **Původní název:** `test_cr_lf_se_dal_odstrani`

**Příprava:** Kontakt s vloženým CR/LF a další hlavičkou `X-Evil`.

**Požadovaný assert contract:** Požadavek nemá hlavičku `X-Evil` a `User-Agent` neobsahuje CR ani LF.

**Meze:** Pojistka; konkrétní tvar hlavičky nekontroluje. Vazba: bez CALC karty (případ kontroluje hlavičku `User-Agent` požadavku na Open Food Facts, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-off-kontakt-diakritika-2026-10-01"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_off_kontakt_diakritika_2026_10_01.py` · **Umístění:** `1–117` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring uvádí, které případy proti kódu před opravou padají a které jsou pojistky, a spuštění s `--noconftest`. Importuje `logging`, `os`, `httpx`, `pytest`, `BACKEND_VERSION`, `settings` a `services.food_lookup_service` jako `fls`.

<a id="symbol-d1276beada3ee90a"></a>
#### `_cisty_stav`

**ID:** `SYMBOL-d1276beada3ee90a` · **Umístění:** `44–50` · **Role:** pomocná definice

Automatická fixture (`autouse=True`): nastaví prázdné `off_contact` a `off_user_agent`, prázdnou množinu `_ua_neplatne_vypsano` (s `raising=False`, podle komentáře kvůli kódu před opravou) a `_ua_varovani_vypsano` na `False`. Jménem ji žádný případ nežádá.

<a id="symbol-ee230f44b5c80426"></a>
#### `_posli_jako_off`

**ID:** `SYMBOL-ee230f44b5c80426` · **Umístění:** `53–63` · **Role:** pomocná definice

Asynchronní; vstup: hodnota `User-Agent`. Skutečným `httpx.AsyncClient` s transportem `MockTransport` pošle `GET` na vyhledávání OFF s touto hlavičkou a vrátí seznam přijatých požadavků; odpovědi tvoří vnořená [`_posli_jako_off._obsluha`](#symbol-ecd3c166d5ee29b1). Podle výskytu jména ve zdroji ho používá 5 ze 6 případů modulu (č. 1, 2, 3, 5, 6).

<a id="symbol-ecd3c166d5ee29b1"></a>
#### `_posli_jako_off._obsluha` (vnořená funkce)

**ID:** `SYMBOL-ecd3c166d5ee29b1` · **Umístění:** `57–59` · **Role:** pomocná definice · **Vlastník:** [`_posli_jako_off`](#symbol-ee230f44b5c80426)

Vnořená obsluha transportu: požadavek uloží do seznamu a vrátí odpověď 200 s prázdným seznamem produktů. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_posli_jako_off`) na ř. 61.

## Modul 8: `test_opr1_bplus_2026_10_02.py`

**Zdroj:** `backend/tests/test_opr1_bplus_2026_10_02.py`

Serverový modul OPR-1 (body 4, 10, 11 a 12 kontroly noční větve z 2. 10. 2026) podle docstringu zamyká srovnávací výpočet B+ nanečisto: B+ se uloží i u výzvy k jídlu (odpověď výzvy beze změny), dávky k právě počítanému jídlu se počítají jako korekční IOB, B+ nikdy neodečte víc než `−round(IOB, 1)` a snímek návrhu s 0 U dává podíl jídla 0. Volá [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb), [`_bplus_nanecisto`](../backend/bolus-omezeni-iob.md#symbol-9e9528ae23461683), [`_bplus_zaklad_a_strop`](../backend/bolus-omezeni-iob.md#symbol-2d38f2652927e559), [`bplus_iob_adj`](../backend/rozpad-historie.md#symbol-3c94e21f785ac280), [`podil_jidla_ze_snimku`](../backend/rozpad-historie.md#symbol-5d0eb258f3fadc9f), [`iob_jidlo_z_davek`](../backend/rozpad-historie.md#symbol-b6d55c6668b7adb2), [`rozpad_davky`](../backend/rozpad-historie.md#symbol-c90fe109da5cef5d) a [`rozpad_pro_protokol`](../backend/protokoly-jidel.md#symbol-f3df58f7b5eaf7d1). Z přijatého golden modulu importuje [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6), [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116), [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a), [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6), [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18), [`_proto`](davka-bolus-golden.md#symbol-161448da39195723), [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) a fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) a [`setup_schema`](davka-bolus-golden.md#symbol-dc7b604a93a9ce55). Vlastní atrapy: [`_Nested`](#symbol-563bcfca175a8bc8), [`_Rows`](#symbol-6e5d014a2f7d36e5), [`_FakeDbSeSavepointem`](#symbol-ab56801d293fdc50), [`_DbE1`](#symbol-080127fb1c835b62), [`_Res`](#symbol-1fc52fa6d7f209b0) a [`_DbSnimek`](#symbol-a848e3e78901f13b); snímky skládá [`_snimek`](#symbol-8f83b3430a51c22d), atribuci IOB [`_atribuce`](#symbol-667787ed0b1c29e8), vypnutí B+ [`_vypnuto`](#symbol-3afba03ec238c18a). Konstanty `_E1` a `_VYZVA` nemají vlastní identitu. Podle docstringu jsou čísla modelová (ISF 1,0, cíl 5,8) a ne doporučení dávky; výpočet dávky ani IOB tato stránka nehodnotí. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (conftest popisuje přijatá reference W2-01). Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-97fe1cf52db30aa0"></a>
#### 1. Výzva k jídlu (historie) uloží B+

**ID:** `SYMBOL-97fe1cf52db30aa0` · **Funkce:** `114–135` · **Původní název:** `test_opr1_bod4_vyzva_k_jidlu_midi_uklada_bplus_2026_10_02`

**Příprava:** Náhrady: [`detect_delayed_absorption`](../backend/protokoly-jidel.md#symbol-301a9c7a758a182d) na [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6), [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) na 2,7 U a [`_compute_matched_iob_with_detail`](../backend/bolus-omezeni-iob.md#symbol-ed01edd97122f4f9) na [`_atribuce`](#symbol-667787ed0b1c29e8) se zbytkem 2,7; session z [`_midi_vyzva_db`](#symbol-7d0b61d0884ea3c3) se snímkem 6,0 U; návrh přes [`_suggest_vyzva`](#symbol-cf87c4b14eab0762) (CGM 5,0). Druhý běh v `monkeypatch.context` s B+ vypnutým přes [`_vypnuto`](#symbol-3afba03ec238c18a).

**Požadovaný assert contract:** Odpověď má `eat_carbs_instead` `True` a `suggested_dose` 0 a rovná se odpovědi bez B+; první uložený záznam má dávku 0 a guardrail `M279_eat_carbs`, (`davka_bplus`, `iob_jidlo_pouzity`, `iob_korekce_pouzity`) = (1,2, 2,7, 0,0), ISF 1,0 a cíl 5,8; obě atrapy spotřebují připravené výsledky.

**Meze:** Jedna modelová situace (situace 4 runbooku). Vazba: [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-f980c527c34b6a6b"></a>
#### 2. Výzva k jídlu (z gramů) uloží B+

**ID:** `SYMBOL-f980c527c34b6a6b` · **Funkce:** `154–172` · **Původní název:** `test_opr1_bod4_vyzva_k_jidlu_icr_uklada_bplus_2026_10_02`

**Příprava:** Stejné náhrady; session z [`_icr_vyzva_db`](#symbol-b4dbb67fdb902c05) (ICR 10); návrh s 20 g.

**Požadovaný assert contract:** Odpověď je výzva k jídlu s 0 U a rovná se odpovědi bez B+; uložený záznam má (1,2, 2,7, 0,0) a atrapy jsou spotřebované.

**Meze:** ISF a cíl tentokrát nekontroluje. Vazba: [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-b4fc576cec610d44"></a>
#### 3. Hypo blok G3 nechá B+ prázdné

**ID:** `SYMBOL-b4fc576cec610d44` · **Funkce:** `175–187` · **Původní název:** `test_opr1_bod4_hypo_blok_g3_zustava_null_2026_10_02`

**Příprava:** Náhrada atribuce; `FakeDb` bez výsledků; `suggest_dose` s CGM 3,5.

**Požadovaný assert contract:** `suggested_dose` je 0 a uložený záznam má `davka_bplus`, `iob_jidlo_pouzity` i `iob_korekce_pouzity` `None`.

**Meze:** Docstring mluví o žádném dotazu do DB; případ to vyjadřuje jen atrapou bez připravených výsledků, počet dotazů nekontroluje. Vazba: [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-e2db3aedf881338c"></a>
#### 4. Jeden výběr základu a stropu B+

**ID:** `SYMBOL-e2db3aedf881338c` · **Funkce:** `190–203` · **Původní název:** `test_opr1_bod4_jeden_vyber_zakladu_a_stropu_2026_10_02`

**Příprava:** Volá `_bplus_zaklad_a_strop` pro zdroje `midi`, `icr` a `none`.

**Požadovaný assert contract:** `midi` s dávkou 4,0 a násobkem 2,0 dá (4,0, 8,0); `icr` s 2,5 dá (2,5, 5,0); chybějící vstupy u `midi` i `icr` a zdroj `none` dají (`None`, `None`).

**Meze:** Pět kombinací. Vazba: [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-ef2f268dd60f2c8e"></a>
#### 5. Druhý výpočet stejného jídla: dávka k němu je korekce

**ID:** `SYMBOL-ef2f268dd60f2c8e` · **Funkce:** `243–253` · **Původní název:** `test_opr1_bod10_druhy_vypocet_stejneho_jidla_2026_10_02`

**Příprava:** Session [`_DbE1`](#symbol-080127fb1c835b62) se snímkem 4,0 U pro jídlo 10 a ID záznamu jídla 100; výpočet [`_bplus_e1`](#symbol-79f3254087326e75) s dávkou `_E1` (zbytek 2,6 U ke stejnému záznamu) s klíčem a bez klíče.

**Požadovaný assert contract:** S klíčem: (dávka, IOB jídla, IOB korekce) = (1,4, 0,0, 2,6) a padl dotaz na `meal_events`. Bez klíče: dávka 1,4, IOB jídla 0,0 a dotaz na `meal_events` nepadl.

**Meze:** Dotazy rozlišuje atrapa podle textu SQL. Vazba: [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-75e236f105fd6b23"></a>
#### 6. Jiné jídlo zůstává IOB jídla

**ID:** `SYMBOL-75e236f105fd6b23` · **Funkce:** `256–266` · **Původní název:** `test_opr1_bod10_jine_jidlo_zustava_iob_jidlo_2026_10_02`

**Příprava:** Tři session [`_DbE1`](#symbol-080127fb1c835b62): záznam jídla 200 s klíčem; bez klíče s jídlem 11 v katalogu; záznam nenalezen (`None`) s klíčem.

**Požadovaný assert contract:** První dá (4,0, 2,6); druhá a třetí dávku 4,0.

**Meze:** Tři varianty. Vazba: [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-18952a1428f8bb9a"></a>
#### 7. Návrh /suggest pro E1 beze změny

**ID:** `SYMBOL-18952a1428f8bb9a` · **Funkce:** `269–309` · **Původní název:** `test_opr1_bod10_suggest_navrh_beze_zmeny_2026_10_02`

**Příprava:** Náhrady s IOB 2,6 a atribucí ke snímku 7 a záznamu 100; session z vnořené [`test_opr1_bod10_suggest_navrh_beze_zmeny_2026_10_02._db`](#symbol-679c9191291b11b5), návrh přes [`test_opr1_bod10_suggest_navrh_beze_zmeny_2026_10_02._suggest`](#symbol-9914d2f0a673b6dd) (CGM 5,8, klíč záznamu `e1-uuid`); druhý běh bez B+.

**Požadovaný assert contract:** Odpovědi se rovnají a `suggested_dose` je 1,4; uložený záznam má (1,4, 0,0, 2,6) a atrapy jsou spotřebované.

**Meze:** Jedna situace. Vazba: [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-5717df32acba81d5"></a>
#### 8. B+ nikdy neodečte víc než dosud (50 000 vzorků)

**ID:** `SYMBOL-5717df32acba81d5` · **Funkce:** `316–337` · **Původní název:** `test_opr1_bod11_bplus_nikdy_mene_nez_dnes_50000_2026_10_02`

**Příprava:** Dva generátory s pevným semínkem 3 a 1: IOB 0,01 až 10 po 50 vzorcích IOB jídla s korekcí 12,0; dále 50 000 náhodných IOB, IOB jídla a korekcí −5 až 8.

**Požadovaný assert contract:** Vzorků je 50 000 a ani jednou není `−bplus_iob_adj` větší než `round(IOB, 1)` (tolerance 1e-9); v druhé sadě totéž pro každý vzorek; bez IOB jídla se `hr.bplus_iob_adj(2.65, 0.0, 1.0)` rovná `-round(2.65, 1)`.

**Meze:** Pseudonáhodné vzorky s pevným semínkem; název říká „nikdy méně“, aserce omezuje velikost odečtu. Vazba: [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-0ed364f7f390d799"></a>
#### 9. Snímek s 0 U dává podíl jídla 0

**ID:** `SYMBOL-0ed364f7f390d799` · **Funkce:** `348–355` · **Původní název:** `test_opr1_bod12_snimek_0u_podil_jidla_0_2026_10_02`

**Příprava:** Snímek výzvy `_VYZVA` (0 U, korekce −0,8, IOB −2,7) a další snímky z [`_snimek`](#symbol-8f83b3430a51c22d).

**Požadovaný assert contract:** `podil_jidla_ze_snimku` je 0,0 pro výzvu i pro 0 U s korekcí 0,5; `iob_jidlo_z_davek` pro dávku navázanou na výzvu je 0,0; kladný návrh 3,0 dá podíl 1,0.

**Meze:** Čtyři vstupy. Vazba: [CALC-MEAL-SPLIT](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-9b9baff2b06a8d51"></a>
#### 10. Rozpad B3 po nulovém návrhu je dopočet

**ID:** `SYMBOL-9b9baff2b06a8d51` · **Funkce:** `358–368` · **Původní název:** `test_opr1_bod12_rozpad_b3_po_nulovem_navrhu_je_dopocet_2026_10_02`

**Příprava:** Snímek s návrhem 0 a starší snímek bez pole `suggested_dose`.

**Požadovaný assert contract:** `rozpad_davky` pro 2,0 U má zdroj `ZDROJ_DOPOCET_BEZ_CGM` (ne `ZDROJ_NAVRH`); pro starší snímek a 5,0 U zdroj „navrh“.

**Meze:** Dva snímky. Vazba: [CALC-MEAL-SPLIT](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-499ba2d2402a727f"></a>
#### 11. Rozpad pro protokol po výzvě je dopočet z CGM

**ID:** `SYMBOL-499ba2d2402a727f` · **Funkce:** `387–400` · **Původní název:** `test_opr1_bod12_rozpad_pro_protokol_po_vyzve_2026_10_02`

**Příprava:** Vnořená [`test_opr1_bod12_rozpad_pro_protokol_po_vyzve_2026_10_02._korekce`](#symbol-99a097048f7b5c3c) nahradí [`_vyber_korekce`](../backend/isf.md#symbol-edb9944d113c4428) (cíl 5,8, ISF 1,0, zdroj `manual`); dávka 2 U navázaná na snímek s návrhem 0; session [`_DbSnimek`](#symbol-a848e3e78901f13b).

**Požadovaný assert contract:** `rozpad_pro_protokol` vrátí zdroj `ZDROJ_DOPOCET`.

**Meze:** Jen zdroj rozpadu, ne čísla. Vazba: [CALC-MEAL-SPLIT](../../medicina/rozpad-historicke-davky.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-opr1-bplus-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_opr1_bplus_2026_10_02.py` · **Umístění:** `1–400` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring odkazuje na zadání OPR-1, nálezy NOC-B30-01 až 04 a runbook B30.1 (nečteno). Importuje `random`, `datetime`, `SimpleNamespace`, `services.meal_protocol_service` jako `mps`, `bolus_calculator_service` jako `bcs`, `historie_rozpad` jako `hr` a z `tests.test_bolus_golden` atrapy, helpery a fixture [`setup_schema`](davka-bolus-golden.md#symbol-dc7b604a93a9ce55) a [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) (komentář: „fixtures + FakeDb“).

<a id="symbol-563bcfca175a8bc8"></a>
#### `_Nested`

**ID:** `SYMBOL-563bcfca175a8bc8` · **Umístění:** `41–46` · **Role:** pomocná definice

Atrapa savepointu jako asynchronní kontextový správce. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nevolá přímo; používají ho helpery [`_DbE1`](#symbol-080127fb1c835b62), [`_FakeDbSeSavepointem`](#symbol-ab56801d293fdc50).

<a id="symbol-c9bcb1df9c6586cd"></a>
#### `_Nested.__aenter__` (metoda)

**ID:** `SYMBOL-c9bcb1df9c6586cd` · **Umístění:** `42–43` · **Role:** pomocná definice · **Vlastník:** [`_Nested`](#symbol-563bcfca175a8bc8)

Asynchronní; vrátí sebe.

<a id="symbol-94898992bb6e2477"></a>
#### `_Nested.__aexit__` (metoda)

**ID:** `SYMBOL-94898992bb6e2477` · **Umístění:** `45–46` · **Role:** pomocná definice · **Vlastník:** [`_Nested`](#symbol-563bcfca175a8bc8)

Asynchronní; vrátí `False` (výjimku nepotlačí).

<a id="symbol-6e5d014a2f7d36e5"></a>
#### `_Rows`

**ID:** `SYMBOL-6e5d014a2f7d36e5` · **Umístění:** `49–54` · **Role:** pomocná definice

Atrapa výsledku se seznamem řádků. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 7); dále helpery [`_DbE1`](#symbol-080127fb1c835b62), [`_icr_vyzva_db`](#symbol-b4dbb67fdb902c05), [`_midi_vyzva_db`](#symbol-7d0b61d0884ea3c3).

<a id="symbol-81695c37f6bc4427"></a>
#### `_Rows.__init__` (metoda)

**ID:** `SYMBOL-81695c37f6bc4427` · **Umístění:** `50–51` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-6e5d014a2f7d36e5)

Uloží řádky.

<a id="symbol-2645ed23ac8950df"></a>
#### `_Rows.all` (metoda)

**ID:** `SYMBOL-2645ed23ac8950df` · **Umístění:** `53–54` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-6e5d014a2f7d36e5)

Vrátí kopii řádků jako seznam.

<a id="symbol-ab56801d293fdc50"></a>
#### `_FakeDbSeSavepointem`

**ID:** `SYMBOL-ab56801d293fdc50` · **Umístění:** `57–59` · **Role:** pomocná definice

Podtřída importovaného [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) se savepointem. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 7); dále helpery [`_icr_vyzva_db`](#symbol-b4dbb67fdb902c05), [`_midi_vyzva_db`](#symbol-7d0b61d0884ea3c3).

<a id="symbol-7efcec5ed323b206"></a>
#### `_FakeDbSeSavepointem.begin_nested` (metoda)

**ID:** `SYMBOL-7efcec5ed323b206` · **Umístění:** `58–59` · **Role:** pomocná definice · **Vlastník:** [`_FakeDbSeSavepointem`](#symbol-ab56801d293fdc50)

Vrátí novou instanci [`_Nested`](#symbol-563bcfca175a8bc8).

<a id="symbol-8f83b3430a51c22d"></a>
#### `_snimek`

**ID:** `SYMBOL-8f83b3430a51c22d` · **Umístění:** `62–65` · **Role:** pomocná definice

Vstupy: navržená dávka, korekce, trend, úprava IOB a ID jídla. Vrátí slovník snímku návrhu se stejnojmennými poli. Podle výskytu jména ve zdroji ho používají 4 z 11 případů modulu (č. 5, 6, 7, 9); dále helpery [`_icr_vyzva_db`](#symbol-b4dbb67fdb902c05), [`_midi_vyzva_db`](#symbol-7d0b61d0884ea3c3), deklarace modulu na ř. 345.

<a id="symbol-667787ed0b1c29e8"></a>
#### `_atribuce`

**ID:** `SYMBOL-667787ed0b1c29e8` · **Umístění:** `68–77` · **Role:** pomocná definice

Vstupy: zbytek dávky, ID návrhu (výchozí 42) a ID záznamu jídla. Vrátí vnořenou asynchronní náhradu [`_atribuce._fake`](#symbol-2ffb5232bab7502b). Podle výskytu jména ve zdroji ho používají 4 z 11 případů modulu (č. 1, 2, 3, 7).

<a id="symbol-2ffb5232bab7502b"></a>
#### `_atribuce._fake` (vnořená funkce)

**ID:** `SYMBOL-2ffb5232bab7502b` · **Umístění:** `69–76` · **Role:** pomocná definice · **Vlastník:** [`_atribuce`](#symbol-667787ed0b1c29e8)

Vnořená asynchronní náhrada přiřazeného IOB: nastaví kontextovou proměnnou `_BPLUS_DAVKY` na jednu dávku se zbytkem a vrátí zbytek a detail jedné dávky 6,0 U před 120 min. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_atribuce`) na ř. 77.

<a id="symbol-3afba03ec238c18a"></a>
#### `_vypnuto`

**ID:** `SYMBOL-3afba03ec238c18a` · **Umístění:** `80–81` · **Role:** pomocná definice

Asynchronní; libovolné argumenty, vrátí `None` (náhrada `_bplus_nanecisto` při běhu bez B+). Podle výskytu jména ve zdroji ho používají 3 z 11 případů modulu (č. 1, 2, 7).

<a id="symbol-7d0b61d0884ea3c3"></a>
#### `_midi_vyzva_db`

**ID:** `SYMBOL-7d0b61d0884ea3c3` · **Umístění:** `90–101` · **Role:** pomocná definice

Vstup: příznak `s_bplus`. Vrátí [`_FakeDbSeSavepointem`](#symbol-ab56801d293fdc50) s pěti výsledky (bez mixu, pět protokolů 2,0 U, profil ISF 1,0 a cíl 5,8, TDD neznámý, G10 0); s B+ přidá řádek snímku 6,0 U. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 1).

<a id="symbol-cf87c4b14eab0762"></a>
#### `_suggest_vyzva`

**ID:** `SYMBOL-cf87c4b14eab0762` · **Umístění:** `104–111` · **Role:** pomocná definice

Asynchronní; vstupy session, CGM (výchozí 5,0) a gramy. Zavolá [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) pro jídlo 10 a 1 porci s IOB 2,7, stabilním trendem a čerstvým CGM z [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a). Podle výskytu jména ve zdroji ho používají 2 z 11 případů modulu (č. 1, 2).

<a id="symbol-b4dbb67fdb902c05"></a>
#### `_icr_vyzva_db`

**ID:** `SYMBOL-b4dbb67fdb902c05` · **Umístění:** `138–151` · **Role:** pomocná definice

Vstup: příznak `s_bplus`. Vrátí [`_FakeDbSeSavepointem`](#symbol-ab56801d293fdc50) se sedmi výsledky (bez mixu, bez historie jídla, profil, TDD neznámý, G10, bez protokolů, ICR 10); s B+ přidá řádek snímku. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 2).

<a id="symbol-080127fb1c835b62"></a>
#### `_DbE1`

**ID:** `SYMBOL-080127fb1c835b62` · **Umístění:** `212–228` · **Role:** pomocná definice

Falešná session se savepointem a dvěma druhy dotazů; podle docstringu dotaz na snímky a s klíčem dotaz na ID záznamu jídla. Podle výskytu jména ve zdroji ho používají 2 z 11 případů modulu (č. 5, 6).

<a id="symbol-dad62ad4a25c9ee5"></a>
#### `_DbE1.__init__` (metoda)

**ID:** `SYMBOL-dad62ad4a25c9ee5` · **Umístění:** `215–218` · **Role:** pomocná definice · **Vlastník:** [`_DbE1`](#symbol-080127fb1c835b62)

Uloží snímky, ID záznamu jídla a prázdný seznam textů dotazů.

<a id="symbol-b10e240f2d7b5e02"></a>
#### `_DbE1.begin_nested` (metoda)

**ID:** `SYMBOL-b10e240f2d7b5e02` · **Umístění:** `220–221` · **Role:** pomocná definice · **Vlastník:** [`_DbE1`](#symbol-080127fb1c835b62)

Vrátí [`_Nested`](#symbol-563bcfca175a8bc8).

<a id="symbol-19c9d5be9a66359c"></a>
#### `_DbE1.execute` (metoda)

**ID:** `SYMBOL-19c9d5be9a66359c` · **Umístění:** `223–228` · **Role:** pomocná definice · **Vlastník:** [`_DbE1`](#symbol-080127fb1c835b62)

Asynchronní; zaznamená text dotazu; pro dotaz obsahující `meal_events` vrátí výsledek s ID záznamu, jinak [`_Rows`](#symbol-6e5d014a2f7d36e5) snímků.

<a id="symbol-79f3254087326e75"></a>
#### `_bplus_e1`

**ID:** `SYMBOL-79f3254087326e75` · **Umístění:** `231–236` · **Role:** pomocná definice

Asynchronní; vstupy session, dávky, ID jídla (výchozí 10) a klíč záznamu. Zavolá [`_bplus_nanecisto`](../backend/bolus-omezeni-iob.md#symbol-9e9528ae23461683) s přiřazeným i celkovým IOB 2,6, korekcí 0, základem 4,0, stropem 8,0, CGM 5,8 a jazykem `cs`. Podle výskytu jména ve zdroji ho používají 2 z 11 případů modulu (č. 5, 6).

<a id="symbol-679c9191291b11b5"></a>
#### `test_opr1_bod10_suggest_navrh_beze_zmeny_2026_10_02._db` (vnořená funkce)

**ID:** `SYMBOL-679c9191291b11b5` · **Umístění:** `276–288` · **Role:** pomocná definice · **Vlastník:** [případ 8.7 `test_opr1_bod10_suggest_navrh_beze_zmeny_2026_10_02`](#symbol-18952a1428f8bb9a)

Vnořená funkce: vstup `s_bplus`; vrátí [`_FakeDbSeSavepointem`](#symbol-ab56801d293fdc50) se šesti výsledky (pět protokolů 4,0 U) a s B+ přidá snímek 4,0 U a ID záznamu 100. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 7) na ř. 299, 303.

<a id="symbol-9914d2f0a673b6dd"></a>
#### `test_opr1_bod10_suggest_navrh_beze_zmeny_2026_10_02._suggest` (vnořená funkce)

**ID:** `SYMBOL-9914d2f0a673b6dd` · **Umístění:** `290–297` · **Role:** pomocná definice · **Vlastník:** [případ 8.7 `test_opr1_bod10_suggest_navrh_beze_zmeny_2026_10_02`](#symbol-18952a1428f8bb9a)

Vnořená asynchronní funkce: zavolá [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s CGM 5,8, IOB 2,6 a klíčem záznamu `e1-uuid`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 7) na ř. 300, 304.

<a id="symbol-1fc52fa6d7f209b0"></a>
#### `_Res`

**ID:** `SYMBOL-1fc52fa6d7f209b0` · **Umístění:** `371–376` · **Role:** pomocná definice

Atrapa výsledku, jehož `scalars().first()` vrátí uložený objekt. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nevolá přímo; používá ho helper [`_DbSnimek`](#symbol-a848e3e78901f13b).

<a id="symbol-da2a1e53591cc9c9"></a>
#### `_Res.__init__` (metoda)

**ID:** `SYMBOL-da2a1e53591cc9c9` · **Umístění:** `372–373` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-1fc52fa6d7f209b0)

Uloží objekt.

<a id="symbol-e8b8753c572a242f"></a>
#### `_Res.scalars` (metoda)

**ID:** `SYMBOL-e8b8753c572a242f` · **Umístění:** `375–376` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-1fc52fa6d7f209b0)

Vrátí `SimpleNamespace` s metodou `first` (lambda vracející uložený objekt).

<a id="symbol-a848e3e78901f13b"></a>
#### `_DbSnimek`

**ID:** `SYMBOL-a848e3e78901f13b` · **Umístění:** `379–384` · **Role:** pomocná definice

Falešná session vracející jeden snímek. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 11).

<a id="symbol-81a6cfb36cd88dc8"></a>
#### `_DbSnimek.__init__` (metoda)

**ID:** `SYMBOL-81a6cfb36cd88dc8` · **Umístění:** `380–381` · **Role:** pomocná definice · **Vlastník:** [`_DbSnimek`](#symbol-a848e3e78901f13b)

Uloží snímek.

<a id="symbol-19266cc3f64b5a08"></a>
#### `_DbSnimek.execute` (metoda)

**ID:** `SYMBOL-19266cc3f64b5a08` · **Umístění:** `383–384` · **Role:** pomocná definice · **Vlastník:** [`_DbSnimek`](#symbol-a848e3e78901f13b)

Asynchronní; argumenty ignoruje a vrátí [`_Res`](#symbol-1fc52fa6d7f209b0) se snímkem.

<a id="symbol-99a097048f7b5c3c"></a>
#### `test_opr1_bod12_rozpad_pro_protokol_po_vyzve_2026_10_02._korekce` (vnořená funkce)

**ID:** `SYMBOL-99a097048f7b5c3c` · **Umístění:** `389–390` · **Role:** pomocná definice · **Vlastník:** [případ 8.11 `test_opr1_bod12_rozpad_pro_protokol_po_vyzve_2026_10_02`](#symbol-499ba2d2402a727f)

Vnořená asynchronní náhrada výběru korekce; vrátí cíl 5,8, ISF 1,0, `None`, zdroj `manual` a prázdný slovník. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 11) na ř. 391.

## Modul 9: `test_opr1_g2_tdd40_2026_10_02.py`

**Zdroj:** `backend/tests/test_opr1_g2_tdd40_2026_10_02.py`

Serverový modul OPR-1 (body 5 a 7 kontroly noční větve z 2. 10. 2026) podle docstringu mění jen texty, dávka zůstává: věta úpravy G4 při současném zásahu stropu aktivního inzulinu G2 neukáže mezivýsledek a upozornění 40 % TDD dostane i vedlejší záložka návrhu. Volá [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02), [`_build_dose_limited`](../backend/bolus-pomocne.md#symbol-d06d6195284d42c6), [`_upozorneni_tdd40_zalozky`](../backend/bolus-pomocne.md#symbol-ff4bc7365d2ef980) a [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb); očekávané texty skládá [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65) pro češtinu (konstanta `_TR`). Z přijatého golden modulu importuje [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6), [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116), automatickou fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) (podle komentáře drží vypočtený ISF mimo `FakeDb`), [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a), [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6), [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18), [`_proto`](davka-bolus-golden.md#symbol-161448da39195723), [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) a [`_tdd_doses`](davka-bolus-golden.md#symbol-d655d7d52dd1086e). Vlastní fixture [`setup_schema`](#symbol-8e0b53f048d2844a) přepisuje databázovou fixture. Pomocné: [`_g4_g2`](#symbol-eb633d05ee96b81e), [`_db_historie_a_gramy`](#symbol-d4873cf7b693668e) a [`_navrh`](#symbol-12425b62f16458e6). Výpočet dávky tato stránka nehodnotí. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (conftest popisuje přijatá reference W2-01). Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-f0cb9b8652e17d20"></a>
#### 1. Věta G4 se stropem G2 bez mezivýsledku

**ID:** `SYMBOL-f0cb9b8652e17d20` · **Funkce:** `64–83` · **Původní název:** `test_g4_a_g2_veta_bez_mezivysledku_2026_10_02`

**Příprava:** [`_g4_g2`](#symbol-eb633d05ee96b81e) v češtině: CGM 4,3, výpočet 3,0 U, IOB 7, TDD 20.

**Požadovaný assert contract:** Výsledná dávka 1,0; limity jsou v pořadí `G4_low_glucose_warning` a `G2_kombiob_limit`; varování neobsahuje „2,4“, „3,0“ ani šipku a obsahuje „DÁVKA SNÍŽENA“, „−20 %“, „4,5 mmol/L“ a „na 1,0 U“; payload má původní 3,0, konečnou 1,0, závažnost `critical` a `adjusted` `True`; první limit má `from_u` 3,0 a `to_u` 2,4.

**Meze:** Komentář cituje dřívější znění věty; podle komentáře U6-6 (13. 10. 2026) je věta ve vykání. Vazba: [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md).

<a id="symbol-1d517868ce569fa2"></a>
#### 2. Anglická věta G4 se stropem G2 bez mezivýsledku

**ID:** `SYMBOL-1d517868ce569fa2` · **Funkce:** `86–90` · **Původní název:** `test_g4_a_g2_veta_en_bez_mezivysledku_2026_10_02`

**Příprava:** [`_g4_g2`](#symbol-eb633d05ee96b81e) v angličtině.

**Požadovaný assert contract:** Dávka 1,0; varování neobsahuje „2.4“ ani „3.0“ a obsahuje „I REDUCED YOUR DOSE“ a „−20%“.

**Meze:** Pořadí limitů ani payload nekontroluje. Vazba: [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md).

<a id="symbol-8952119e3daa0123"></a>
#### 3. Kontrola: G4 bez G2 ponechá čísla

**ID:** `SYMBOL-8952119e3daa0123` · **Funkce:** `93–107` · **Původní název:** `test_kontrola_g4_bez_g2_cisla_zustavaji_2026_10_02`

**Příprava:** `_apply_shared_guardrails` s 10,0 U, CGM 4,0, IOB 0 a bez TDD; věta z `_build_dose_limited`.

**Požadovaný assert contract:** Dávka 8,0 a varování se rovná textu `bolus.dose_adjusted.v1` s 10,0 → 8,0, rozdílem 2,0 a důvodem `G4_low_glucose_warning`.

**Meze:** Jedna kombinace. Vazba: [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md).

<a id="symbol-c47a91d2957f648f"></a>
#### 4. Upozornění záložky jako čistá funkce

**ID:** `SYMBOL-c47a91d2957f648f` · **Funkce:** `114–121` · **Původní název:** `test_upozorneni_zalozky_cista_funkce_2026_10_02`

**Příprava:** `_upozorneni_tdd40_zalozky` se záznamem `G_tdd40_warning` (25,0 U, limit 16,0).

**Požadovaný assert contract:** Pro 25,0 U vrátí text `bolus.tdd40_warning` s dávkou 25,0 a limitem 16,0; pro 16,0 U, bez záznamu a pro `None` vrátí `None`.

**Meze:** Čtyři vstupy. Vazba: [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md).

<a id="symbol-1905226372a1ce27"></a>
#### 5. Vedlejší záložka z gramů 25 U dostane upozornění 40 %

**ID:** `SYMBOL-1905226372a1ce27` · **Funkce:** `148–166` · **Původní název:** `test_vedlejsi_zalozka_gramy_25u_upozorneni_40_2026_10_02`

**Příprava:** Náhrady [`detect_delayed_absorption`](../backend/protokoly-jidel.md#symbol-301a9c7a758a182d) a [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) (0 U); session z [`_db_historie_a_gramy`](#symbol-d4873cf7b693668e); návrh [`_navrh`](#symbol-12425b62f16458e6) s 250 g.

**Požadovaný assert contract:** Hlavní zdroj `midi` s 8,0 U, záložka `midi` 8,0 a `icr` 25,0; `icr_suggestion.tdd40_warning` se rovná textu `bolus.tdd40_warning` (25,0, limit 16,0), který obsahuje „víc než 40 %“ a „(16,0 U)“; hlavní `dose_limited.warned` je `False`, `G_tdd40_warning` není mezi guardrails, text není v hlavních varováních a záložka `midi` pole nemá.

**Meze:** Jedna modelová situace (TDD 40). Vazba: [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md).

<a id="symbol-895815f7d0c16eec"></a>
#### 6. Kontrola: záložka pod 40 % nemá pole

**ID:** `SYMBOL-895815f7d0c16eec` · **Funkce:** `169–177` · **Původní název:** `test_kontrola_zalozka_pod_40_bez_pole_2026_10_02`

**Příprava:** Stejné náhrady; návrh se 100 g.

**Požadovaný assert contract:** Hlavní dávka 8,0, záložka `icr` 10,0 a ani jedna záložka nemá pole `tdd40_warning`.

**Meze:** Jedna situace. Vazba: [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-opr1-g2-tdd40-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_opr1_g2_tdd40_2026_10_02.py` · **Umístění:** `1–177` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vyjmenovává případy, které na HEAD e93cb870 padaly, a kontroly. Importuje `pytest`, `services.meal_protocol_service` jako `mps`, `bolus_calculator_service` jako `bcs`, [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65) a atrapy, helpery a fixture z `tests.test_bolus_golden`.

<a id="symbol-8e0b53f048d2844a"></a>
#### `setup_schema`

**ID:** `SYMBOL-8e0b53f048d2844a` · **Umístění:** `42–44` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); podle docstringu přepisuje databázovou fixture ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), protože testy jako golden sada nepotřebují reálnou DB. Jménem ji žádný případ nežádá.

<a id="symbol-eb633d05ee96b81e"></a>
#### `_g4_g2`

**ID:** `SYMBOL-eb633d05ee96b81e` · **Umístění:** `51–61` · **Role:** pomocná definice

Vstup: jazyk. Zavolá [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02) s 3,0 U, CGM 4,3, IOB 7,0 a TDD 20,0 a pak [`_build_dose_limited`](../backend/bolus-pomocne.md#symbol-d06d6195284d42c6); vrátí výslednou dávku, limity, payload a varování. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 1, 2).

<a id="symbol-d4873cf7b693668e"></a>
#### `_db_historie_a_gramy`

**ID:** `SYMBOL-d4873cf7b693668e` · **Umístění:** `124–135` · **Role:** pomocná definice

Bez vstupu vrátí [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) s osmi výsledky: bez mixu, pět protokolů 8 U, profil, přiřazený IOB 0, TDD 40 ze 14 dní dávek, G10, bez historie protokolů a ruční ICR 10. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 5, 6).

<a id="symbol-12425b62f16458e6"></a>
#### `_navrh`

**ID:** `SYMBOL-12425b62f16458e6` · **Umístění:** `138–145` · **Role:** pomocná definice

Asynchronní; vstupy session a gramy. Zavolá [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) pro jídlo 10 a 1 porci s CGM 6,0, IOB 0, stabilním trendem a čerstvým CGM. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 5, 6).

## Modul 10: `test_opr3_snapshot_metodika_2026_10_03.py`

**Zdroj:** `backend/tests/test_opr3_snapshot_metodika_2026_10_03.py`

Serverový modul OPR-3 N3-REP-1 z 3. 10. 2026 podle docstringu zamyká tabulku „Trend metrik mezi reporty“: šipka změny jen mezi snapshoty se stejnou metodikou výpočtu procent (od backendu 1.36.0 z času se senzorem, dříve z počtu čtení) a TDD bez hodnoticí barvy. Volá [`_build_snapshot_trend_section`](../backend/report-prahy.md#symbol-57677b9574cef9b3), [`snapshot_metrics_payload`](../backend/report-cache-snapshot.md#symbol-1f9326623eb2e0bd) a [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b). Snapshoty skládá [`_snap`](#symbol-da79d428dc79f8e9) a řádky tabulky vrací [`_radky`](#symbol-b0a16c267df4720e). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (conftest popisuje přijatá reference W2-01). Případy jsou synchronní, bez databáze. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-77707323e0b74860"></a>
#### 1. Snímky 1. 10. a 4. 10.: jiná metodika

**ID:** `SYMBOL-77707323e0b74860` · **Funkce:** `36–43` · **Původní název:** `test_model_1_10_a_4_10_jina_metodika_2026_10_03`

**Příprava:** Snapshoty 1. 10. a 4. 10. 2026 s mezinárodním TIR 70 a 75 %.

**Požadovaný assert contract:** Druhý datový řádek obsahuje „— (jiná metodika)“ a neobsahuje „+5.0“.

**Meze:** Negativní kontrola hledá zápis s tečkou; případy 2 a 4 očekávají v češtině „+5,0“ s čárkou, ten se zde výslovně nevylučuje. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

<a id="symbol-e2094006cb527396"></a>
#### 2. Snímky 3. 10. a 4. 10.: šipka zůstává

**ID:** `SYMBOL-e2094006cb527396` · **Funkce:** `46–52` · **Původní název:** `test_3_10_a_4_10_sipka_zustava_2026_10_03`

**Příprava:** Snapshoty 3. 10. a 4. 10. s TIR 70 a 75 %.

**Požadovaný assert contract:** Druhý řádek obsahuje „+5,0“ a neobsahuje „jiná metodika“.

**Meze:** Barvu šipky nekontroluje. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

<a id="symbol-dbfd9ccba4576bdd"></a>
#### 3. Snímek 2. 10. bez metodiky je bez šipky

**ID:** `SYMBOL-dbfd9ccba4576bdd` · **Funkce:** `55–64` · **Původní název:** `test_snimek_2_10_bez_metodiky_bez_sipky_2026_10_03`

**Příprava:** Tři snapshoty 1. až 3. 10. s TIR a GMI, bez klíče `metodika`.

**Požadovaný assert contract:** Datové řádky od druhého neobsahují „+2.0“ ani „+3.0“ a obsahují „jiná metodika“.

**Meze:** Rozdíly hledá jen v zápisu s tečkou. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

<a id="symbol-375c42b5bf3a8c31"></a>
#### 4. Klíč metodika přebije datum

**ID:** `SYMBOL-375c42b5bf3a8c31` · **Funkce:** `67–72` · **Původní název:** `test_klic_metodika_prebije_datum_2026_10_03`

**Příprava:** Snapshoty 2. 10. a 4. 10. oba s `metodika` 2.

**Požadovaný assert contract:** Druhý řádek obsahuje „+5,0“.

**Meze:** Jedna dvojice. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

<a id="symbol-25e0f3be478cbbc6"></a>
#### 5. TDD má šipku bez hodnocení

**ID:** `SYMBOL-25e0f3be478cbbc6` · **Funkce:** `75–82` · **Původní název:** `test_tdd_seda_sipka_bez_hodnoceni_2026_10_03`

**Příprava:** Snapshoty 3. 10. a 4. 10. s TDD 38 a 42.

**Požadovaný assert contract:** Druhý řádek obsahuje „+4,0“ a neobsahuje `#C62828`.

**Meze:** Šedou barvu z docstringu přímo nekontroluje; jen nepřítomnost červené. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

<a id="symbol-d3c38ce45e296941"></a>
#### 6. Anglická tabulka bez češtiny

**ID:** `SYMBOL-d3c38ce45e296941` · **Funkce:** `85–93` · **Původní název:** `test_anglicky_bez_cestiny_2026_10_03`

**Příprava:** Snapshoty 1. 10. a 4. 10.; HTML lokalizované [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b) do angličtiny.

**Požadovaný assert contract:** Výstup neobsahuje „jiná metodika“, „pocitaji“, „snimky“ ani „bez hodnocení“ a obsahuje „different method“.

**Meze:** Čtyři vyjmenované řetězce. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

<a id="symbol-4546f28721f0a7f8"></a>
#### 7. Payload snapshotu nese metodiku

**ID:** `SYMBOL-4546f28721f0a7f8` · **Funkce:** `96–103` · **Původní název:** `test_payload_nese_metodiku_2026_10_03`

**Příprava:** `snapshot_metrics_payload` s CGM jako `SimpleNamespace` (TIR 70 %, TITR 40 %, GMI 6,9 % aj.), TDD 40 a prázdnými rozšířenými daty.

**Požadovaný assert contract:** Klíč `metodika` je 2 a rovná se `SNAPSHOT_METODIKA`.

**Meze:** Ostatní klíče payloadu nekontroluje. Vazba: [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-opr3-snapshot-metodika-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_opr3_snapshot_metodika_2026_10_03.py` · **Umístění:** `1–103` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vyjmenovává, co proti dřívějšímu kódu padá, a pojistku 3. × 4. 10. Importuje `date`, `SimpleNamespace`, `routers.export_report` jako `er`, `routers.report_html` jako `rh` a [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b).

<a id="symbol-da79d428dc79f8e9"></a>
#### `_snap`

**ID:** `SYMBOL-da79d428dc79f8e9` · **Umístění:** `28–29` · **Role:** pomocná definice

Vstupy: datum, metriky a počet dní (výchozí 30). Vrátí `SimpleNamespace` snapshotu s `generated_at`, `metrics` a `period_days`. Podle výskytu jména ve zdroji ho používá 6 ze 7 případů modulu (č. 1, 2, 3, 4, 5, 6).

<a id="symbol-b0a16c267df4720e"></a>
#### `_radky`

**ID:** `SYMBOL-b0a16c267df4720e` · **Umístění:** `32–33` · **Role:** pomocná definice

Vstup: HTML. Rozdělí ho podle `<tr>` a vrátí části od třetí dál; podle komentáře je první část před tabulkou a druhá hlavička. Podle výskytu jména ve zdroji ho používá 5 ze 7 případů modulu (č. 1, 2, 3, 4, 5).

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce a třídy (včetně metod tříd) mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-77d22a36f4aeab45"></a>`SYMBOL-77d22a36f4aeab45` · 196 | `_run_probe.lambda#1`, náhrada `spec_for` přes `monkeypatch.setattr` | [helper modulu 5 `_run_probe`](#symbol-47c12fec4e2acbf6) | Pro klíč vrátí specifikaci ze slovníku (Oura a Garmin), jinak `None`. |
| <a id="symbol-e3f7bed1c0158940"></a>`SYMBOL-e3f7bed1c0158940` · 376 | `_Res.scalars.lambda#1`, metoda `first` vráceného `SimpleNamespace` | [helper modulu 8 `_Res.scalars`](#symbol-e8b8753c572a242f) | Bez vstupu vrátí objekt uložený v `_Res`. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „vždy“, „nikdy“, „bit-identické“ nebo „nejdůležitější test“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Řada případů ověřuje produkční kód jen textovou přítomností nebo nepřítomností řetězce ve zdroji nebo ve vykresleném HTML, ne jeho chováním v prohlížeči; meze to uvádějí. Session jsou falešné nebo nahrazené a odpovídají podle pořadí nebo textu SQL; skutečný plán dotazů ani chování PostgreSQL (kromě modulu 3) se tím neověřují. Tvrzení o produkčním chování (konstanty, prahy, texty) se zde nově nečetla a vedou na přijaté reference.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 321 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, síť ani prohlížeč. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01; importované helpery a fixture jiných testových modulů jen přes jejich přijaté testové reference. Produkční moduly `services/patient_ops_service.py`, `routers/report_html.py`, `routers/export_report.py`, `services/meal_protocol_service.py`, `scripts/prestavba_historie_jidel.py`, `services/reconsent_potreba.py`, `utils/consent_pro_ulohy.py`, `services/consent_service.py`, `services/integrations_disconnect.py`, `services/patient_sources_service.py`, `services/food_lookup_service.py`, `services/bolus_calculator_service.py` a `services/historie_rozpad.py` se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
