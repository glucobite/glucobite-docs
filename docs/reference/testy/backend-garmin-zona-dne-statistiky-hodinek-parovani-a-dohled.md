# Testy backendu: Garmin – zóna dne, statistiky hodinek, párování a dohled

**Vlastník oblasti:** vývoj / serverové testy Garminu: zóna pacienta v denní agregaci a úklidu, idempotence a watermark rollupu, klidový tep a nové denní metriky, přiložení `/current` k dávce, statistiky 24 h pro hodinky, čerstvost metrik a odmítnuté vzorky v dohledu, otočené párování a odpárování, nula kroků a kontrakt widgetu.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_garmin_agregace_zona_pacienta_2026_09_23.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `2de86dc6b`). Modul `test_garmin_w27_record_level_2026_08.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_garmin_agregace_zona_pacienta_2026_09_23.py` | `e0d6e7c23c4b3ed09c0d8a48116c2e4f4c3fee0c82b7c694cfab7b2f2ae863dc` | 337 |
| `backend/tests/test_garmin_agregace_zona_pacienta_db_2026_09_23.py` | `0af8f67090323956a12cc4385c5cdfce70d63846dac4a9a82a184cb56a4e3113` | 198 |
| `backend/tests/test_garmin_aud8_2026_08.py` | `0aa60470c26e501ec5e4d074d808db59c4c0ac3dd5c18435d9c97949418678ca` | 331 |
| `backend/tests/test_garmin_batch_current_w33_2026_08.py` | `35561fc8372ad33aacda51876c115fccf5ac0151d207ce5f1bbbf548b5e7b053` | 514 |
| `backend/tests/test_garmin_cerstvost_per_metriku_2026_09_23.py` | `9f919161da91b27cde7550498e5cbc41c71afbb64e427c6f4347352b25967bc7` | 281 |
| `backend/tests/test_garmin_current_stats_2026_08.py` | `6e0ae5d2b8a70f2e6c52e66bd2e67d8cabbae64c1e9304241dbac51df19ad2dc` | 675 |
| `backend/tests/test_garmin_daily_metrics_0078_2026_08.py` | `68a3fc0b4ae076c289818e7dba256b356248bc97c0abbc19f340987a6cc10dae` | 277 |
| `backend/tests/test_garmin_odmitnute_vzorky_dohled_2026_09_24.py` | `bd6962bc43c0baa3a6b69ab020742a1903e78f664f6c14bc4b4738b4670d9fe8` | 277 |
| `backend/tests/test_garmin_pair_reverse_2026_08.py` | `d5f71e9c7158cfe81ea6d67c1a25e3d862c397081fc20eb28313a630bc63e7ac` | 1689 |
| `backend/tests/test_garmin_w27_record_level_2026_08.py` | `9f43b7d26a9a402149a5815d0544889e15af45ab88cc50868d54a729b21b141c` | 626 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Denní souhrny Garminu](../backend/garmin-denni-souhrny.md) · [Přenos CIQ](../backend/garmin-ciq-prenos.md) · [Statistiky pro hodinky](../backend/hodinkove-statistiky.md) · [Párování Garminu](../backend/garmin-parovani.md) · [Dohledové metriky Garminu](../backend/garmin-dohledove-metriky.md) · [Garmin – přehled](../../technika/garmin-prehled.md)

Deset serverových testových modulů ze srpna a září 2026 hlídá příjem a zpracování dat z hodinek Garmin: denní agregaci v zóně pacienta, retenci a idempotenci, odpověď `/current` a její přiložení k dávce, statistiky 24 h pro displej, čerstvost metrik a odmítnuté vzorky v dohledu, otočené párování s odvoláním tokenů a nulu kroků v reportu spolu s kontraktem zdroje widgetu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o Garminu na serveru

Testy nedokládají, že agregace, statistiky ani párování fungují v provozu. Dokládají jen konkrétní hodnoty, texty SQL a zdrojů a odpovědi funkcí nad syntetickými daty, falešnými session a in-memory SQLite; jen modul 2 počítá s reálnou PostgreSQL (marker `db`). Příklady:

- [Modul 1, případ 1](#symbol-0adb584dbf8085dc): agregace Garminu předává zónu pacienta parametrem; bez zóny, s neplatnou zónou nebo při výpadku dotazu platí Praha (zaznamenané SQL, ne databáze).
- [Modul 2, případ 3](#symbol-882ef0521fb9fc1a): nad PostgreSQL padnou vzorky 30 min po pražské půlnoci v zimě i v létě do nového dne.
- [Modul 3, případ 8](#symbol-c492cbf3d2b60a1e): klidový tep v SQL rollupu nesmí být minimum tepu (nález B2); kontrola je textová.
- [Modul 4, případ 1](#symbol-b5ddd0647ae139e0): odpověď na dávku přikládá tělo shodné s `GET /current` při zafixovaném čase a nahrazeném IOB.
- [Modul 5, případ 2](#symbol-97e54d5652b6c201): stav Garminu v dohledu určuje nejhorší metrika: čerstvé kroky neskryjí tři dny mrtvý tep.
- [Modul 6, případ 4](#symbol-403225a833935242): čtení s vylučujícím příznakem kvality se do statistik hodinek nezapočítají.
- [Modul 6, případ 19](#symbol-9ee0faddaf006258): TIR, TBR, TAR, pásmo pod cílem a průměr se rovnají výsledku knihovních funkcí, které podle docstringu používá report.
- [Modul 6, případ 10](#symbol-b2dc8c6a7ff17ca9): při méně než `MIN_READINGS` čteních jsou statistiky `None`, ne nula.
- [Modul 8, případ 14](#symbol-4f107c2f9c6a1f83): odmítnuté vzorky se v sondě objeví jako doplňkové pole a stav řádku nemění.
- [Modul 9, případ 5](#symbol-cb44effbdc48d210): po pouhém lookupu bez potvrzení hodinky token nedostanou (202 `pending`).
- [Modul 9, případ 15](#symbol-d10e100fcb94d74a): cizí `device_id` token nevyzvedne ani kód nespotřebuje.
- [Modul 10, případ 4](#symbol-8ee08d8d2e7fa766): den s nulou kroků a svědkem stresu a Body Battery zůstane v párech reportu jako údaj ze zdroje Garmin.

Většina případů volá funkce endpointů a služeb přímo, bez HTTP klienta; závislosti FastAPI (rate limity, ověření tokenu) se tím obcházejí a testy je kontrolují zvlášť. Zdroje widgetu v Monkey C se čtou jen jako text. E-maily, IP adresy, ID zařízení a testovací klíče ze zdroje se na této stránce neopisují.

V souborech je 360 evidovaných identit: 209 terminálních test cases, 134 vlastních pomocných definic (68 definic nejvyšší úrovně včetně fixture a tříd, 44 metod tříd a 22 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 7 vnořených lambd (5 v případech, 2 v helperech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l (v jednom případu modulu 6 v mg/dL), pásma v %, čas v sekundách, minutách, hodinách a dnech, kroky jako počet za den, respirace v dechách za minutu, SpO2 v %, vzdálenost v metrech (na hodinkách v centimetrech) a IOB v jednotkách U. Čísla v testech jsou syntetická vstupní data nebo očekávané hodnoty; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost prahů. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí; IOB je v modulech 4 a 6 nahrazené konstantou.

- [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md) a [CALC-MEAN-SD-CV](../../medicina/statistiky.md) — statistiky posuvných 24 h pro hodinky, pásma a průměr (moduly 4 a 6).
- [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md) a [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md) — stáří metrik Garminu a počítadlo odmítnutých vzorků v dohledu (moduly 5 a 8).
- [CALC-REPORT-ACTIVE-DAY-TAR](../../technika/report-heatmap-aktivita.md), [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md), [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md) a [CALC-REPORT-BB-BEFORE-HYPO](../../technika/report-spanek-bb.md) — aktivní dny, kroky a CGM, priorita zdrojů a Body Battery před hypy (modul 10).

Moduly 1, 2, 3 a 7 kontrolují SQL a parametry denní agregace Garminu, migrace a úklid; přijatá reference [denních souhrnů Garminu](../backend/garmin-denni-souhrny.md) CALC ID nemá, proto tyto případy uvádějí důvod bez karty. Totéž platí pro párování (modul 9) a pro textové kontroly zdroje, modelů a widgetu. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_garmin_agregace_zona_pacienta_2026_09_23.py`

**Zdroj:** `backend/tests/test_garmin_agregace_zona_pacienta_2026_09_23.py`

Serverový modul „zóna pacienta na vše“ (rozhodnutí majitele 22. 9. 2026, úprava 23. 9. 2026) hlídá, že denní agregace Garminu [`aggregate_realtime_to_daily`](../backend/garmin-denni-souhrny.md#symbol-96847e258b5850e0) a sesterský úklid [`cleanup_garmin_realtime_readings`](../backend/uklid-dat.md#symbol-4b1bd05d1eaa3005) lámou den v časové zóně pacienta (`user_profiles.timezone`) přes parametr `:tz`, a ne pevným pražským literálem; bez zóny, s neplatnou zónou nebo při výpadku dotazu na profil platí doložený fallback Europe/Prague. Případy běží bez databáze: falešná session [`_FakeDb`](#symbol-187d36bd689a1013) zaznamená SQL a parametry a odpovídá podle textu dotazu; službu vytváří [`_service`](#symbol-b9b919121cb87f3f), korutiny spouští [`_run`](#symbol-e9fa6960a44119b6) a vkládací dotaz vybírá [`_insert_stmt`](#symbol-16e1725135532366). Skutečné lámání dne nad PostgreSQL je podle docstringu v modulu 2. Modul přepisuje `setup_schema` prázdnou fixture [`setup_schema`](#symbol-a40f13fd8f5111e9) a přes `os.environ.setdefault` nastaví testovací `DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` a `ENVIRONMENT` (jen když v prostředí chybí); hodnoty se neopisují. Konstanty `PRAGUE`, `NEW_YORK` a `OLD_LITERAL` (původní literál s pražskou zónou) nemají vlastní identitu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní; asynchronní službu spouštějí přes `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-0adb584dbf8085dc"></a>
#### 1. Pacient v New Yorku má den lámaný podle New Yorku

**ID:** `SYMBOL-0adb584dbf8085dc` · **Funkce:** `147–156` · **Původní název:** `test_pacient_v_new_yorku_lame_den_podle_new_yorku`

**Příprava:** Falešná session [`_FakeDb`](#symbol-187d36bd689a1013) s profilem uživatele 7 v zóně America/New_York; [`aggregate_realtime_to_daily`](../backend/garmin-denni-souhrny.md#symbol-96847e258b5850e0) pro uživatele 7.

**Požadovaný assert contract:** Parametr `tz` vkládacího dotazu do `garmin_daily_data` (z [`_insert_stmt`](#symbol-16e1725135532366)) je America/New_York; výsledek má `tz` America/New_York a `tz_source` rovné `TZ_SOURCE_PATIENT`; SQL neobsahuje původní literál ani řetězec Europe/Prague.

**Meze:** Kontroluje jen zaznamenané SQL a parametry falešné session, ne lámání dne v databázi. Hodnota konstanty `TZ_SOURCE_PATIENT` se zde nečetla. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-b984ebb669c4fb79"></a>
#### 2. Všech pět míst v SQL používá zónu pacienta

**ID:** `SYMBOL-b984ebb669c4fb79` · **Funkce:** `159–177` · **Původní název:** `test_vsech_pet_mist_v_sql_pouziva_zonu_pacienta`

**Příprava:** Falešná session [`_FakeDb`](#symbol-187d36bd689a1013) s profilem uživatele 7 v New Yorku, watermark 20. 9. 2026 UTC a změněné dny 21.–22. 9. 2026 (inkrementální běh).

**Požadovaný assert contract:** Spojený text vykonaných dotazů obsahuje výraz `gs.AGG_LOCAL_DAY_SQL` přesně šestkrát (komentář: pět míst ve zdroji, okno BETWEEN se vkládá do obou poddotazů) a neobsahuje původní literál; dotazy s tímto výrazem mají parametr `tz` America/New_York.

**Meze:** Počet 6 je vázaný na současný tvar SQL; text konstanty `AGG_LOCAL_DAY_SQL` se zde nečetl. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-abe3f8c4069f31c7"></a>
#### 3. Bez zóny v profilu platí Praha jako doložený fallback

**ID:** `SYMBOL-abe3f8c4069f31c7` · **Funkce:** `182–189` · **Původní název:** `test_bez_zony_v_profilu_je_praha_jako_dolozeny_fallback`

**Příprava:** Falešná session [`_FakeDb`](#symbol-187d36bd689a1013) s profilem uživatele 7 bez zóny (`None`).

**Požadovaný assert contract:** Parametr `tz` je Europe/Prague; výsledek má `tz` Europe/Prague a `tz_source` rovné `TZ_SOURCE_FALLBACK`.

**Meze:** Jedna kombinace dat (NULL v profilu). Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-3d41b93b3d0987ca"></a>
#### 4. Bez řádku v `user_profiles` platí Praha

**ID:** `SYMBOL-3d41b93b3d0987ca` · **Funkce:** `192–198` · **Původní název:** `test_bez_radku_v_user_profiles_je_praha`

**Příprava:** Falešná session s prázdnou mapou profilů (dotaz na profily nevrátí žádný řádek).

**Požadovaný assert contract:** Parametr `tz` je Europe/Prague a `tz_source` je `TZ_SOURCE_FALLBACK`.

**Meze:** Docstring zmiňuje možné `KeyError`; test kontroluje jen výsledek, ne typ chyby. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-6a12abc1cffa608d"></a>
#### 5. SQL s Prahou po dosazení odpovídá původnímu literálu

**ID:** `SYMBOL-6a12abc1cffa608d` · **Funkce:** `201–215` · **Původní název:** `test_sql_s_prahou_je_bit_identicke_s_puvodnim_literalem`

**Příprava:** Falešná session [`_FakeDb`](#symbol-187d36bd689a1013) s profilem uživatele 7 bez zóny; ve vkládacím dotazu se výraz `gs.AGG_LOCAL_DAY_SQL` textově nahradí voláním `timezone` s dosazenou hodnotou parametru `tz` a přetypováním na datum.

**Požadovaný assert contract:** Po dosazení obsahuje dotaz původní literál v přetypování `::date` přesně dvakrát a neobsahuje `:tz`.

**Meze:** Že `timezone(CAST(… AS text), ts)` a `timezone(…, ts)` jsou v PostgreSQL totéž, tvrdí docstring; test porovnává jen text po dosazení. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-f500a8b9ebeb0fb5"></a>
#### 6. Neplatná zóna dá Prahu a záznam v logu

**ID:** `SYMBOL-f500a8b9ebeb0fb5` · **Funkce:** `218–229` · **Původní název:** `test_nesmyslna_zona_je_praha_a_rekne_se_to_do_logu`

**Příprava:** Falešná session [`_FakeDb`](#symbol-187d36bd689a1013) s profilem uživatele 7 se zónou `Mars/Olympus`; fixture `caplog` zachytává úroveň WARNING loggeru `services.patient_ops_service`.

**Požadovaný assert contract:** `tz` je Europe/Prague a `tz_source` `TZ_SOURCE_FALLBACK`; mezi záznamy logu je aspoň jeden se jménem neplatné zóny a první takový obsahuje „denní agregace Garminu“ i Europe/Prague.

**Meze:** Přesné znění a úroveň záznamu kromě dvou podřetězců se nekontrolují. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-73a8583776fa9a16"></a>
#### 7. Výpadek dotazu na profil neshodí agregaci

**ID:** `SYMBOL-73a8583776fa9a16` · **Funkce:** `232–238` · **Původní název:** `test_vypadek_dotazu_na_profil_neshodi_agregaci`

**Příprava:** Falešná session [`_FakeDb`](#symbol-187d36bd689a1013) s profilem uživatele 7 v New Yorku, ale dotaz na profily vyhodí `RuntimeError` (`profile_query_fails=True`).

**Požadovaný assert contract:** Agregace doběhne, `tz` je Europe/Prague a `tz_source` `TZ_SOURCE_FALLBACK`.

**Meze:** Docstring zmiňuje šestihodinový plánovač wearables; ten se zde nespouští. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-24a29f1fdf35a39d"></a>
#### 8. Předává se název zóny IANA, ne pevný posun

**ID:** `SYMBOL-24a29f1fdf35a39d` · **Funkce:** `243–253` · **Původní název:** `test_predava_se_iana_nazev_ne_pevny_offset`

**Příprava:** Pro zóny Europe/Prague, America/New_York a Asia/Tokyo vždy nová falešná session s profilem uživatele 7 a agregace.

**Požadovaný assert contract:** Parametr `tz` je pokaždé přesně daná zóna, `ZoneInfo(tz).key` se jí rovná a hodnota nezačíná `+` ani `-`.

**Meze:** Že PostgreSQL řeší letní čas sám, tvrdí docstring; databáze se zde nespouští. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-cb941054be97cd6a"></a>
#### 9. Pražská půlnoc v zimě a v létě dává různé okamžiky UTC

**ID:** `SYMBOL-cb941054be97cd6a` · **Funkce:** `256–264` · **Původní název:** `test_dst_zimni_a_letni_pulnoc_stejne_zony_daji_ruzne_utc_okamziky`

**Příprava:** Bez služby; pražská půlnoc 15. 1. a 15. 7. 2026 ze `ZoneInfo` převedená do UTC.

**Požadovaný assert contract:** Zimní půlnoc je ve 23 h UTC a letní ve 22 h UTC.

**Meze:** Dokumentační pojistka: ověřuje knihovnu `zoneinfo`, ne kód aplikace. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-604685db63a4eb53"></a>
#### 10. Úklid láme den stejným výrazem jako agregace

**ID:** `SYMBOL-604685db63a4eb53` · **Funkce:** `269–278` · **Původní název:** `test_cleanup_lame_den_znak_po_znaku_stejne_jako_agregace`

**Příprava:** Bez session; text konstanty `cleanup_tasks.GARMIN_REALTIME_CLEANUP_SQL`.

**Požadovaný assert contract:** SQL úklidu obsahuje `gs.AGG_LOCAL_DAY_SQL` s `timestamp` nahrazeným `r.timestamp`, neobsahuje Europe/Prague a obsahuje `:uid` a `EXISTS` (pojistka rollupu z AUD8-028).

**Meze:** Kontroluje jen text SQL konstant, ne jejich běh. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-ef426adb07fb6da6"></a>
#### 11. Úklid použije zónu každého pacienta a Prahu pro ostatní

**ID:** `SYMBOL-ef426adb07fb6da6` · **Funkce:** `281–297` · **Původní název:** `test_cleanup_pouzije_zonu_kazdeho_pacienta_a_prahu_pro_ostatni`

**Příprava:** Profily: 1 bez zóny, 2 New York, 3 neplatná zóna, uživatel 4 bez profilu; kandidáti úklidu 1–4 a `DELETE` vrací 5 řádků. `monkeypatch` nahradí `cleanup_tasks.AsyncSessionLocal` lambdou vracející falešnou session (vnořená lambda, viz tabulku níže); úklid [`cleanup_garmin_realtime_readings`](../backend/uklid-dat.md#symbol-4b1bd05d1eaa3005) s `days=30`.

**Požadovaný assert contract:** Úklid vrátí 20 (4 × 5). Mapa `uid` → `tz` z parametrů `DELETE` je 1: Praha, 2: New York, 3: Praha, 4: Praha; parametry `cutoff` mají časovou zónu a session je potvrzená (`committed`).

**Meze:** Počet smazaných řádků určuje falešná session. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-842b350e85812075"></a>
#### 12. Úklid bez kandidátů nic nemaže a nespadne

**ID:** `SYMBOL-842b350e85812075` · **Funkce:** `300–306` · **Původní název:** `test_cleanup_bez_kandidatu_nic_nemaze_a_nespadne`

**Příprava:** Prázdné profily i kandidáti; stejná náhrada `AsyncSessionLocal` lambdou.

**Požadovaný assert contract:** Úklid vrátí 0 a žádný zaznamenaný dotaz neobsahuje `DELETE`.

**Meze:** Docstring zmiňuje prázdné `IN ()`; test kontroluje jen výsledek a nepřítomnost `DELETE`. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-11021d05c169363e"></a>
#### 13. Úklid s `days=0` je vypnutý

**ID:** `SYMBOL-11021d05c169363e` · **Funkce:** `309–314` · **Původní název:** `test_cleanup_vypnuty_kdyz_dny_nula`

**Příprava:** Výchozí falešná session a stejná náhrada `AsyncSessionLocal`; `days=0`.

**Požadovaný assert contract:** Úklid vrátí 0 a session nezaznamená žádný dotaz.

**Meze:** Podle docstringu beze změny proti AUD8-028. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-395ec16e7030ea76"></a>
#### 14. Ve zdroji agregace ani úklidu není pražský literál

**ID:** `SYMBOL-395ec16e7030ea76` · **Funkce:** `319–327` · **Původní název:** `test_v_garmin_service_ani_cleanup_uz_neni_prazsky_literal_v_sql`

**Příprava:** `inspect.getsource` metody [`aggregate_realtime_to_daily`](../backend/garmin-denni-souhrny.md#symbol-96847e258b5850e0) a celého modulu `cleanup_tasks`.

**Požadovaný assert contract:** Zdroj metody neobsahuje původní literál a obsahuje `AGG_LOCAL_DAY_SQL`; zdroj `cleanup_tasks` neobsahuje literál s `r.timestamp`.

**Meze:** Textová kontrola zdroje, ne běh. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-b80aab761673bdf7"></a>
#### 15. Agregace bere zónu týmž mechanismem jako dohled a report

**ID:** `SYMBOL-b80aab761673bdf7` · **Funkce:** `330–337` · **Původní název:** `test_agregace_bere_zonu_tymz_mechanismem_jako_dohled_a_report`

**Příprava:** `inspect.getsource` metody [`_resolve_agg_zone`](../backend/garmin-denni-souhrny.md#symbol-cc38a6ec677bccce).

**Požadovaný assert contract:** Zdroj obsahuje `resolve_patient_zones` a neobsahuje `ZoneInfo(` ani `pytz`.

**Meze:** Textová kontrola zdroje; [`resolve_patient_zones`](../backend/dohled-pacientu.md#symbol-845d4d2c13e6a0b8) se nespouští. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-garmin-agregace-zona-pacienta-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_garmin_agregace_zona_pacienta_2026_09_23.py` · **Umístění:** `1–337` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje přechod z pěti pevných pražských literálů v SQL agregace a šestého v úklidu na zónu pacienta s fallbackem Praha, uvádí běh bez DB s `--noconftest` a odkazuje na sesterský modul 2. Importuje `asyncio`, `logging`, `os`, `ZoneInfo`, `pytest`, `Fernet`, `cleanup_tasks`, `services.garmin_service` jako `gs` a konstanty `TZ_SOURCE_FALLBACK` a `TZ_SOURCE_PATIENT`. Nemá `pytestmark`.

<a id="symbol-a40f13fd8f5111e9"></a>
#### `setup_schema`

**ID:** `SYMBOL-a40f13fd8f5111e9` · **Umístění:** `59–61` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-e8029052d6d502e5"></a>
#### `_Result`

**ID:** `SYMBOL-e8029052d6d502e5` · **Umístění:** `66–79` · **Role:** pomocná definice

Třída falešného výsledku dotazu s hodnotou, řádky a `rowcount`. Podle výskytu jména ve zdroji ho žádný z 15 případů modulu nevolá přímo; používá ho helper [`_FakeDb`](#symbol-187d36bd689a1013).

<a id="symbol-5796d0f156d1eb21"></a>
#### `_Result.__init__` (metoda)

**ID:** `SYMBOL-5796d0f156d1eb21` · **Umístění:** `67–70` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-e8029052d6d502e5)

Uloží hodnotu, seznam řádků a `rowcount` (výchozí `None`, prázdno a 0).

<a id="symbol-1c36d21d976ef87e"></a>
#### `_Result.scalar_one_or_none` (metoda)

**ID:** `SYMBOL-1c36d21d976ef87e` · **Umístění:** `72–73` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-e8029052d6d502e5)

Vrátí uloženou hodnotu.

<a id="symbol-0f1c6af7b1557eae"></a>
#### `_Result.one` (metoda)

**ID:** `SYMBOL-0f1c6af7b1557eae` · **Umístění:** `75–76` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-e8029052d6d502e5)

Vrátí uloženou hodnotu.

<a id="symbol-972db878c8aea91b"></a>
#### `_Result.all` (metoda)

**ID:** `SYMBOL-972db878c8aea91b` · **Umístění:** `78–79` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-e8029052d6d502e5)

Vrátí seznam řádků.

<a id="symbol-187d36bd689a1013"></a>
#### `_FakeDb`

**ID:** `SYMBOL-187d36bd689a1013` · **Umístění:** `82–130` · **Role:** pomocná definice

Třída falešné asynchronní session: zaznamená SQL a parametry dotazů a odpovídá podle textu dotazu. Docstring: `profiles` mapuje uživatele na zónu (uživatel mimo mapu nemá řádek v `user_profiles`) a `profile_query_fails` simuluje výpadek. Má i asynchronní kontextový protokol pro úklid. Podle výskytu jména ve zdroji ho používá 11 z 15 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 11, 12, 13).

<a id="symbol-2a93bf5df606f271"></a>
#### `_FakeDb.__init__` (metoda)

**ID:** `SYMBOL-2a93bf5df606f271` · **Umístění:** `87–97` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-187d36bd689a1013)

Vstupy: mapa profilů a pojmenované `profile_query_fails`, `changed` (dvojice dnů), `watermark`, `cleanup_users` a `delete_rowcount` (výchozí 1). Uloží je, založí prázdný seznam `statements` a `committed = False`.

<a id="symbol-90d4eb0c0c894b63"></a>
#### `_FakeDb.execute` (metoda)

**ID:** `SYMBOL-90d4eb0c0c894b63` · **Umístění:** `99–120` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-187d36bd689a1013)

Asynchronní. Převede dotaz na text, zaznamená ho s kopií parametrů a vrátí [`_Result`](#symbol-e8029052d6d502e5) podle textu: dotaz na `user_profiles` se `timezone` vrátí řádky profilů (při `profile_query_fails` vyhodí `RuntimeError`); vložení do `garmin_ciq_agg_state` `rowcount` 1; čtení `aggregated_through` watermark; `SELECT MIN(d), MAX(d)` změněné dny; `SELECT MAX(c) FROM` pevný čas 23. 9. 2026 12:00 UTC; vložení do `garmin_daily_data` `rowcount` 2; výběr kandidátů úklidu jejich seznam; `DELETE` nastavený `rowcount`; jinak prázdný výsledek.

<a id="symbol-b7aef7cef480be77"></a>
#### `_FakeDb.commit` (metoda)

**ID:** `SYMBOL-b7aef7cef480be77` · **Umístění:** `122–123` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-187d36bd689a1013)

Asynchronní; nastaví `committed = True`.

<a id="symbol-80afdb30d86024a2"></a>
#### `_FakeDb.__aenter__` (metoda)

**ID:** `SYMBOL-80afdb30d86024a2` · **Umístění:** `126–127` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-187d36bd689a1013)

Asynchronní; vrátí sám sebe (komentář: pro `async with AsyncSessionLocal() as db` v úklidu).

<a id="symbol-1863297d97b7c5df"></a>
#### `_FakeDb.__aexit__` (metoda)

**ID:** `SYMBOL-1863297d97b7c5df` · **Umístění:** `129–130` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-187d36bd689a1013)

Asynchronní; vrátí `False`, výjimky nepotlačí.

<a id="symbol-b9b919121cb87f3f"></a>
#### `_service`

**ID:** `SYMBOL-b9b919121cb87f3f` · **Umístění:** `133–134` · **Role:** pomocná definice

Vstup: session. Vrátí [`GarminService`](../backend/garmin-denni-souhrny.md#symbol-10ca3acd02746948) s náhodným klíčem `Fernet`. Podle výskytu jména ve zdroji ho používá 8 z 15 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8).

<a id="symbol-e9fa6960a44119b6"></a>
#### `_run`

**ID:** `SYMBOL-e9fa6960a44119b6` · **Umístění:** `137–138` · **Role:** pomocná definice

Vstup: korutina. Spustí ji přes `asyncio.run` a vrátí výsledek. Podle výskytu jména ve zdroji ho používá 11 z 15 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 11, 12, 13).

<a id="symbol-16e1725135532366"></a>
#### `_insert_stmt`

**ID:** `SYMBOL-16e1725135532366` · **Umístění:** `141–142` · **Role:** pomocná definice

Vstup: falešná session. Vrátí první zaznamenanou dvojici (SQL, parametry), jejíž text obsahuje `INSERT INTO garmin_daily_data`. Podle výskytu jména ve zdroji ho používá 7 z 15 případů modulu (č. 1, 3, 4, 5, 6, 7, 8).

## Modul 2: `test_garmin_agregace_zona_pacienta_db_2026_09_23.py`

**Zdroj:** `backend/tests/test_garmin_agregace_zona_pacienta_db_2026_09_23.py`

Serverový modul je sesterský k modulu 1 a podle docstringu hlídá nad skutečným PostgreSQL, že [`aggregate_realtime_to_daily`](../backend/garmin-denni-souhrny.md#symbol-96847e258b5850e0) s parametrem `:tz` rozřízne den podle zóny pacienta, že bez zóny je výsledek shodný s původní Prahou, že přes přechod letního času se den láme podle místní půlnoci a že úklid [`cleanup_garmin_realtime_readings`](../backend/uklid-dat.md#symbol-4b1bd05d1eaa3005) maže podle téhož dne. `pytestmark = pytest.mark.db` označí případy markerem `db` (v `backend/pytest.ini`: test vyžaduje reálnou testovací PostgreSQL). Službu vytváří [`_svc`](#symbol-8cb5292cd3dcfeaa), data zakládají [`_profile`](#symbol-d7db68c07c21058d) a [`_reading`](#symbol-5ef7aad345a3266d) a denní řádky čte [`_daily_rows`](#symbol-5cd558184c4549dd). Kotva `_BASE` (02:00 UTC před sedmi dny; podle komentáře padne v New Yorku a v Praze do různých kalendářních dnů) a konstanty `NEW_YORK` a `PRAGUE` nemají vlastní identitu. Docstring uvádí spuštění přes `scripts/dev-sandbox-postgres.sh` (nečteno). Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-5e108e97c00e31ea"></a>
#### 1. Pacient v New Yorku má den rozříznutý podle New Yorku

**ID:** `SYMBOL-5e108e97c00e31ea` · **Funkce:** `63–81` · **Původní název:** `test_pacient_v_new_yorku_ma_den_rozriznuty_podle_new_yorku`

**Příprava:** Profil uživatele z fixture `test_user` v New Yorku; čtení 8000 kroků v `_BASE` a 300 kroků o 12 h později; agregace s `days=30`.

**Požadovaný assert contract:** Výsledek má `tz` America/New_York a `tz_source` `patient`; den `_BASE` v New Yorku se liší od pražského (pomocná aserce kotvy); denní řádek dne `_BASE` v New Yorku má 8000 kroků a následující den 300.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi (marker `db`). Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-846cb79cf5a68c9a"></a>
#### 2. Bez zóny je výsledek shodný s původní Prahou

**ID:** `SYMBOL-846cb79cf5a68c9a` · **Funkce:** `84–100` · **Původní název:** `test_bez_zony_je_vysledek_bit_identicky_s_prahou`

**Příprava:** Profil bez zóny, jedno čtení 8000 kroků v `_BASE`.

**Požadovaný assert contract:** `tz` je Europe/Prague a `tz_source` `fallback_prague`; referenční datum spočte SQL dotaz s původním pražským literálem nad `_BASE` a denní řádky jsou přesně referenční datum s 8000 kroky.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi (marker `db`). Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-882ef0521fb9fc1a"></a>
#### 3. Přechod letního času se láme podle místní půlnoci

**ID:** `SYMBOL-882ef0521fb9fc1a` · **Funkce:** `103–123` · **Původní název:** `test_dst_prechod_se_lame_podle_lokalni_pulnoci`

**Příprava:** Profil Europe/Prague; vzorky 30 min po pražské půlnoci 15. 1. (10 kroků) a 15. 7. 2026 (20 kroků), v UTC ještě 14. 1. a 14. 7.; agregace s `full=True`.

**Požadovaný assert contract:** Pomocná aserce ověří data v UTC; řádek 15. 1. má 10 kroků, řádek 15. 7. má 20 a dny 14. 1. a 14. 7. v řádcích nejsou.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi (marker `db`). Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-69bd52953572f0a3"></a>
#### 4. Vzorky CIQ se lámou toutéž zónou jako zrcadlené metriky

**ID:** `SYMBOL-69bd52953572f0a3` · **Funkce:** `126–145` · **Původní název:** `test_ciq_samples_se_lamou_touz_zonou_jako_zrcadlene_metriky`

**Příprava:** Profil v New Yorku; čtení 8000 kroků a vzorek `GarminCiqSample` respirace 14,0 ze zařízení `devA` ve stejném okamžiku `_BASE`; agregace s `days=30`.

**Požadovaný assert contract:** Řádek `garmin_daily_data` pro den `_BASE` v New Yorku má 8000 kroků a `avg_respiration_rate` přibližně 14,0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi (marker `db`). Ověřuje jeden den a jednu metriku CIQ. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-e69c94b65ec7a941"></a>
#### 5. Úklid maže jen dny, pro které rollup v zóně pacienta už existuje

**ID:** `SYMBOL-e69c94b65ec7a941` · **Funkce:** `148–173` · **Původní název:** `test_cleanup_maze_jen_dny_ktere_rollup_v_zone_pacienta_uz_ma`

**Příprava:** Profil v New Yorku, čtení 8000 kroků v `_BASE`, agregace s `days=30` (rollup v newyorském dni). Vnořená třída [`test_cleanup_maze_jen_dny_ktere_rollup_v_zone_pacienta_uz_ma._Ctx`](#symbol-8c8884ecbbe014c7) vrací session testu; `monkeypatch` nahradí `cleanup_tasks.AsyncSessionLocal` lambdou, která vrací její instanci; úklid s `days=1`.

**Požadovaný assert contract:** Úklid vrátí 1 a uživateli nezůstane žádné syrové čtení.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi (marker `db`). Docstring označuje úklid a agregaci za svázanou dvojici. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-c2db0f8f59615ccc"></a>
#### 6. Úklid nesmaže, když rollup existuje jen pro jiný den

**ID:** `SYMBOL-c2db0f8f59615ccc` · **Funkce:** `176–198` · **Původní název:** `test_cleanup_nesmaze_kdyz_rollup_existuje_jen_pro_jiny_den`

**Příprava:** Profil v New Yorku, čtení v `_BASE` a ručně založený řádek `garmin_daily_data` jen pro pražský den vzorku (1 krok, zdroj `test`), bez agregace; stejná náhrada session přes vnořenou třídu [`test_cleanup_nesmaze_kdyz_rollup_existuje_jen_pro_jiny_den._Ctx`](#symbol-8c766db93823e9cc).

**Požadovaný assert contract:** Úklid vrátí 0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ vyžaduje databázi (marker `db`). Že syrový vzorek zůstal, test samostatně nečte; kontroluje jen návratovou hodnotu. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-garmin-agregace-zona-pacienta-db-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_garmin_agregace_zona_pacienta_db_2026_09_23.py` · **Umístění:** `1–198` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje rozdělení s modulem 1 (tam SQL a parametry bez DB, zde lámání dne v databázi). Importuje `ZoneInfo`, `pytest`, `Fernet`, `select` a `text` ze SQLAlchemy, `cleanup_tasks`, modely `GarminCiqSample`, [`GarminDailyData`](../backend/modely.md#symbol-b98563f55e3f1317), [`GarminRealtimeReading`](../backend/modely.md#symbol-985991085d5d3221) a `UserProfile` a [`GarminService`](../backend/garmin-denni-souhrny.md#symbol-10ca3acd02746948). Má `pytestmark = pytest.mark.db`.

<a id="symbol-8cb5292cd3dcfeaa"></a>
#### `_svc`

**ID:** `SYMBOL-8cb5292cd3dcfeaa` · **Umístění:** `34–35` · **Role:** pomocná definice

Vstup: session. Vrátí [`GarminService`](../backend/garmin-denni-souhrny.md#symbol-10ca3acd02746948) s náhodným klíčem `Fernet`. Podle výskytu jména ve zdroji ho používá 5 ze 6 případů modulu (č. 1, 2, 3, 4, 5).

<a id="symbol-d7db68c07c21058d"></a>
#### `_profile`

**ID:** `SYMBOL-d7db68c07c21058d` · **Umístění:** `38–40` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele a zóna. Přidá `UserProfile` s danou zónou a provede `flush`. Podle výskytu jména ve zdroji ho používá všech 6 případů modulu.

<a id="symbol-5ef7aad345a3266d"></a>
#### `_reading`

**ID:** `SYMBOL-5ef7aad345a3266d` · **Umístění:** `43–44` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele, čas a kroky. Přidá řádek [`GarminRealtimeReading`](../backend/modely.md#symbol-985991085d5d3221) (bez `flush`). Podle výskytu jména ve zdroji ho používá všech 6 případů modulu.

<a id="symbol-5cd558184c4549dd"></a>
#### `_daily_rows`

**ID:** `SYMBOL-5cd558184c4549dd` · **Umístění:** `47–52` · **Role:** pomocná definice

Asynchronní; vstupy session a ID uživatele. Vrátí slovník datum → kroky z řádků [`GarminDailyData`](../backend/modely.md#symbol-b98563f55e3f1317) uživatele. Podle výskytu jména ve zdroji ho používají 3 ze 6 případů modulu (č. 1, 2, 3).

<a id="symbol-8c8884ecbbe014c7"></a>
#### `test_cleanup_maze_jen_dny_ktere_rollup_v_zone_pacienta_uz_ma._Ctx` (vnořená třída)

**ID:** `SYMBOL-8c8884ecbbe014c7` · **Umístění:** `158–163` · **Role:** pomocná definice · **Vlastník:** [případ 2.5 `test_cleanup_maze_jen_dny_ktere_rollup_v_zone_pacienta_uz_ma`](#symbol-e69c94b65ec7a941)

Vnořená třída případu: asynchronní kontextový správce místo `AsyncSessionLocal`, vrací session testu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 165.

<a id="symbol-f1957a12e1998f63"></a>
#### `test_cleanup_maze_jen_dny_ktere_rollup_v_zone_pacienta_uz_ma._Ctx.__aenter__` (metoda)

**ID:** `SYMBOL-f1957a12e1998f63` · **Umístění:** `159–160` · **Role:** pomocná definice · **Vlastník:** [`test_cleanup_maze_jen_dny_ktere_rollup_v_zone_pacienta_uz_ma._Ctx`](#symbol-8c8884ecbbe014c7)

Asynchronní; vrátí session `db` obalujícího případu.

<a id="symbol-0addc44b5d4948fe"></a>
#### `test_cleanup_maze_jen_dny_ktere_rollup_v_zone_pacienta_uz_ma._Ctx.__aexit__` (metoda)

**ID:** `SYMBOL-0addc44b5d4948fe` · **Umístění:** `162–163` · **Role:** pomocná definice · **Vlastník:** [`test_cleanup_maze_jen_dny_ktere_rollup_v_zone_pacienta_uz_ma._Ctx`](#symbol-8c8884ecbbe014c7)

Asynchronní; vrátí `False`.

<a id="symbol-8c766db93823e9cc"></a>
#### `test_cleanup_nesmaze_kdyz_rollup_existuje_jen_pro_jiny_den._Ctx` (vnořená třída)

**ID:** `SYMBOL-8c766db93823e9cc` · **Umístění:** `187–192` · **Role:** pomocná definice · **Vlastník:** [případ 2.6 `test_cleanup_nesmaze_kdyz_rollup_existuje_jen_pro_jiny_den`](#symbol-c2db0f8f59615ccc)

Vnořená třída případu, stejná jako v případu 5: asynchronní kontextový správce místo `AsyncSessionLocal`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 194.

<a id="symbol-56b1b5da7841c640"></a>
#### `test_cleanup_nesmaze_kdyz_rollup_existuje_jen_pro_jiny_den._Ctx.__aenter__` (metoda)

**ID:** `SYMBOL-56b1b5da7841c640` · **Umístění:** `188–189` · **Role:** pomocná definice · **Vlastník:** [`test_cleanup_nesmaze_kdyz_rollup_existuje_jen_pro_jiny_den._Ctx`](#symbol-8c766db93823e9cc)

Asynchronní; vrátí session `db` obalujícího případu.

<a id="symbol-6a1981985d61fda1"></a>
#### `test_cleanup_nesmaze_kdyz_rollup_existuje_jen_pro_jiny_den._Ctx.__aexit__` (metoda)

**ID:** `SYMBOL-6a1981985d61fda1` · **Umístění:** `191–192` · **Role:** pomocná definice · **Vlastník:** [`test_cleanup_nesmaze_kdyz_rollup_existuje_jen_pro_jiny_den._Ctx`](#symbol-8c766db93823e9cc)

Asynchronní; vrátí `False`.

## Modul 3: `test_garmin_aud8_2026_08.py`

**Zdroj:** `backend/tests/test_garmin_aud8_2026_08.py`

Serverový modul AUD8-028 a AUD8-029 (srpen 2026) hlídá idempotentní zápis vzorků Garminu (unikátní index a UPSERT místo slepého `INSERT`), retenci syrových dat s pojistkou rollupu, inkrementální agregaci [`aggregate_realtime_to_daily`](../backend/garmin-denni-souhrny.md#symbol-96847e258b5850e0) přes watermark, klidový tep z hodnoty hodinek místo minima tepu (nález B2) a neblokující klient Garminu s omezeným backfillem. Část případů spouští agregaci nad falešnou session [`_FakeDb`](#symbol-e86946174041a9b4) (zaznamenané SQL; služba z [`_service`](#symbol-067a247a7f1c354c), korutina přes [`_run`](#symbol-4e94ad848fe7cbb9)), část kontroluje jen text zdroje (`inspect.getsource`, `ast`, čtení souboru migrace). Modul přepisuje `setup_schema` prázdnou fixture [`setup_schema`](#symbol-5406f768084769ff) a přes `os.environ.setdefault` nastaví testovací `DATABASE_URL`, `JWT_SECRET_KEY` a `ADMIN_PASSWORD` (jen když v prostředí chybí); hodnoty se neopisují. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-33d6572e83eb36e0"></a>
#### 1. Syrové vzorky mají unikátní dvojici uživatel a čas

**ID:** `SYMBOL-33d6572e83eb36e0` · **Funkce:** `42–52` · **Původní název:** `test_realtime_readings_have_unique_user_timestamp`

**Příprava:** Bez session; indexy tabulky modelu [`GarminRealtimeReading`](../backend/modely.md#symbol-985991085d5d3221).

**Požadovaný assert contract:** Index `ux_garmin_rt_user_timestamp` existuje, je unikátní a má sloupce `user_id` a `timestamp` v tomto pořadí; existují i indexy `ix_garmin_rt_user_created` a `ix_garmin_rt_timestamp`.

**Meze:** Kontroluje metadata modelu SQLAlchemy, ne databázi ani migraci. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-f2a6e868e19d53e8"></a>
#### 2. Endpoint CIQ zapisuje UPSERTem, ne slepým `INSERT`

**ID:** `SYMBOL-f2a6e868e19d53e8` · **Funkce:** `55–71` · **Původní název:** `test_ciq_endpoint_upserts_instead_of_blind_insert`

**Příprava:** Text zdroje [`receive_ciq_data`](../backend/garmin-ciq-prenos.md#symbol-690c016d2622c21f) a [`_upsert_realtime_rows`](../backend/garmin-ciq-prenos.md#symbol-fafad597b4904185) (`inspect.getsource`).

**Požadovaný assert contract:** Zdroj endpointu obsahuje `_upsert_realtime_rows`; zdroj helperu obsahuje `on_conflict_do_update` a `coalesce`; žádný z obou zdrojů neobsahuje `db.add(`. Poslední aserce na `coalesce` (malými písmeny) míří po smyčce na proměnnou `source`, tedy znovu na zdroj helperu.

**Meze:** Komentář mluví o kontrole endpointu i helperu; `coalesce` se ověřuje jen ve zdroji helperu. Textová kontrola, ne běh. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-e8613c80ea67a0a1"></a>
#### 3. Migrace 0063 smaže duplicity před unikátním indexem

**ID:** `SYMBOL-e8613c80ea67a0a1` · **Funkce:** `74–86` · **Původní název:** `test_migration_0063_dedupes_before_creating_unique_index`

**Příprava:** Čte soubor `migrations/versions/0063_notification_text_garmin_idempotence.py` (cesta odvozená od umístění `services/garmin_service.py`).

**Požadovaný assert contract:** Text obsahuje přesně jednou `down_revision = "0062"` a obsahuje `revision = "0063"`; první výskyt `DELETE FROM garmin_realtime_readings` je před prvním výskytem `ux_garmin_rt_user_timestamp`.

**Meze:** Pořadí v textu migrace, ne běh migrace. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-6d53edfbc21c22a7"></a>
#### 4. Retence syrových dat Garminu je zapojená a bezpečná

**ID:** `SYMBOL-6d53edfbc21c22a7` · **Funkce:** `91–102` · **Původní název:** `test_garmin_raw_retention_is_wired_and_fail_safe`

**Příprava:** Konstanty `cleanup_tasks.GARMIN_REALTIME_RETENTION_DAYS` a `GARMIN_REALTIME_CLEANUP_SQL` a zdroj modulu `cleanup_tasks`.

**Požadovaný assert contract:** Retence je kladná; SQL obsahuje `DELETE FROM garmin_realtime_readings`, `EXISTS`, `garmin_daily_data` a `:tz` a neobsahuje Europe/Prague; zdroj modulu obsahuje `await cleanup_garmin_realtime_readings()`.

**Meze:** Komentář (TZ-PACIENT, 23. 9. 2026) odkazuje na modul 1; hodnota retence se nečetla. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-847d09bc0af67f92"></a>
#### 5. Bez nových dat agregace nic nepřepočítá

**ID:** `SYMBOL-847d09bc0af67f92` · **Funkce:** `163–174` · **Původní název:** `test_aggregate_skips_everything_when_nothing_is_new`

**Příprava:** [`_FakeDb`](#symbol-e86946174041a9b4) s watermarkem 1. 8. 2026 a bez změněných dnů; agregace uživatele 1.

**Požadovaný assert contract:** `days_written` je 0, `scope` obsahuje `no new data`, žádný dotaz nevkládá do `garmin_daily_data` a žádný nevkládá do `garmin_ciq_agg_state` (watermark se neposune).

**Meze:** Jen zaznamenané SQL falešné session. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-d9b6da609e3a32b6"></a>
#### 6. Agregace přepočítá jen změněné dny

**ID:** `SYMBOL-d9b6da609e3a32b6` · **Funkce:** `177–197` · **Původní název:** `test_aggregate_only_recomputes_changed_days`

**Příprava:** Watermark 1. 8. 2026, změněné dny 1.–2. 8. a nejnovější `created_at` 2. 8. 2026 12:00 UTC.

**Požadovaný assert contract:** `scope` je `incremental`; vkládací dotaz obsahuje `BETWEEN :day_min AND :day_max`; parametr `wm` zápisu watermarku je 2. 8. 2026 12:00 UTC minus `gs.AGG_WATERMARK_SAFETY_MINUTES` minut a session je potvrzená.

**Meze:** Hodnota bezpečnostní rezervy se nečetla; komentář ji zdůvodňuje pozdním commitem. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-854c7927e8169a42"></a>
#### 7. První běh bez watermarku agreguje celou historii

**ID:** `SYMBOL-854c7927e8169a42` · **Funkce:** `200–207` · **Původní název:** `test_first_run_without_watermark_does_full_aggregation`

**Příprava:** Bez watermarku; nejnovější `created_at` 2. 8. 2026.

**Požadovaný assert contract:** `scope` obsahuje `first run` a vkládací dotaz neobsahuje `BETWEEN` ani `cutoff`.

**Meze:** Jen text SQL. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-c492cbf3d2b60a1e"></a>
#### 8. Klidový tep není minimum tepu

**ID:** `SYMBOL-c492cbf3d2b60a1e` · **Funkce:** `218–227` · **Původní název:** `test_resting_heart_rate_is_never_min_of_heart_rate`

**Příprava:** SQL vkládacího dotazu z [`_aggregate_sql`](#symbol-6d32add41f364eca) (první běh bez watermarku).

**Požadovaný assert contract:** Text SQL bez mezer neobsahuje `MIN(heart_rate)` ani `heart_rate)FILTER`.

**Meze:** Docstring popisuje falešný sestupný trend v reportu pro lékaře (nález B2); test kontroluje jen text SQL. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-b9faa32b9dc27dce"></a>
#### 9. Klidový tep pochází z hodnoty hodinek

**ID:** `SYMBOL-b9faa32b9dc27dce` · **Funkce:** `230–235` · **Původní název:** `test_resting_heart_rate_comes_from_what_the_watch_reported`

**Příprava:** SQL vkládacího dotazu z [`_aggregate_sql`](#symbol-6d32add41f364eca) (první běh bez watermarku).

**Požadovaný assert contract:** SQL obsahuje `garmin_ciq_samples` a `metric = 'resting_heart_rate'`.

**Meze:** Že jde o sedmidenní průměr Garminu (`UserProfile.averageRestingHeartRate`), tvrdí docstring. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-ba8ca9b3b265ae09"></a>
#### 10. Den bez klidového tepu nepřijde o ostatní metriky

**ID:** `SYMBOL-ba8ca9b3b265ae09` · **Funkce:** `238–251` · **Původní název:** `test_a_day_without_resting_hr_still_gets_its_other_metrics`

**Příprava:** SQL vkládacího dotazu z [`_aggregate_sql`](#symbol-6d32add41f364eca) (první běh bez watermarku).

**Požadovaný assert contract:** SQL obsahuje `FULL OUTER JOIN` a `COALESCE(r.d, c.d)` a neobsahuje `INNER JOIN`.

**Meze:** Docstring vysvětluje přechod z LEFT JOIN na FULL OUTER JOIN (migrace 0078); kontroluje se text SQL. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-72cf260f8e79afc2"></a>
#### 11. Historie klidového tepu se nepřepíše prázdnou hodnotou

**ID:** `SYMBOL-72cf260f8e79afc2` · **Funkce:** `254–261` · **Původní název:** `test_history_of_resting_hr_is_never_overwritten_by_null`

**Příprava:** SQL vkládacího dotazu z [`_aggregate_sql`](#symbol-6d32add41f364eca) (první běh bez watermarku).

**Požadovaný assert contract:** SQL obsahuje přiřazení `resting_heart_rate = COALESCE(EXCLUDED.resting_heart_rate, garmin_daily_data.resting_heart_rate)`.

**Meze:** Docstring: dny do 27. 8. 2026 mají starou hodnotu minima tepu. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-35d029376c06409b"></a>
#### 12. Okno dnů platí pro obě tabulky

**ID:** `SYMBOL-35d029376c06409b` · **Funkce:** `264–272` · **Původní název:** `test_resting_hr_subquery_respects_the_same_day_window`

**Příprava:** Dvakrát [`_aggregate_sql`](#symbol-6d32add41f364eca): bez argumentů (první běh; v kódu proměnná `inc`) a s `days=7`.

**Požadovaný assert contract:** První SQL neobsahuje `BETWEEN :day_min AND :day_max` (komentář: první běh = plný); SQL s `days=7` obsahuje `timestamp >= :cutoff` přesně dvakrát.

**Meze:** Docstring (ř. 265–266) tvrdí, že test hlídá inkrementální běh; kód ověřuje jen první běh bez okna a výslovné okno `days=7`, inkrementální SQL s watermarkem a `BETWEEN` se v tomto případu nevytváří. Platí kód (FIND-D3-1680). Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-76462696a924be5f"></a>
#### 13. Výslovné okno `days` dál funguje

**ID:** `SYMBOL-76462696a924be5f` · **Funkce:** `275–281` · **Původní název:** `test_explicit_days_window_still_works`

**Příprava:** Watermark 1. 8. 2026, agregace s `days=7`.

**Požadovaný assert contract:** `scope` je `last 7d` a vkládací dotaz obsahuje `timestamp >= :cutoff`.

**Meze:** Podle docstringu zpětná kompatibilita `?days=N`. Vazba: bez CALC karty (případ kontroluje SQL, parametry nebo text zdroje denní agregace a úklidu Garminu; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-468a33e2c029d9cd"></a>
#### 14. Blokující volání Garminu běží mimo smyčku událostí

**ID:** `SYMBOL-468a33e2c029d9cd` · **Funkce:** `307–314` · **Původní název:** `test_blocking_garmin_calls_run_off_the_event_loop`

**Příprava:** Helper [`_awaited_to_thread_targets`](#symbol-18829110c90e597a) nad [`connect`](../backend/garmin-denni-souhrny.md#symbol-724fe897584c2893), [`fetch_today`](../backend/garmin-denni-souhrny.md#symbol-de11f4712e9a422c) a [`backfill`](../backend/garmin-denni-souhrny.md#symbol-613c8fde4bcce0eb).

**Požadovaný assert contract:** Mezi funkcemi předanými do `asyncio.to_thread` je `login` u `connect` a `_fetch_summary` u `fetch_today` i `backfill`.

**Meze:** Statická analýza zdroje (`ast`), ne běh; že klient `garminconnect` je synchronní a blokoval by i vyhodnocení CGM alarmů, tvrdí docstring. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-4aa89e3bdb5d350e"></a>
#### 15. Backfill je omezený na jedno volání

**ID:** `SYMBOL-4aa89e3bdb5d350e` · **Funkce:** `317–321` · **Původní název:** `test_backfill_is_bounded_per_call`

**Příprava:** Konstanta `gs.MAX_BACKFILL_FETCH_PER_CALL` a zdroj [`backfill`](../backend/garmin-denni-souhrny.md#symbol-613c8fde4bcce0eb).

**Požadovaný assert contract:** Konstanta je větší než 0 a nejvýš 90; zdroj obsahuje `MAX_BACKFILL_FETCH_PER_CALL` a `truncated = True`.

**Meze:** Hodnota konstanty se nečetla; docstring modulu uvádí dřívější backfill až 365 dní. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-d3d6ee450ae592e4"></a>
#### 16. Endpoint stavu backfillu existuje a nevolá Garmin

**ID:** `SYMBOL-d3d6ee450ae592e4` · **Funkce:** `324–331` · **Původní název:** `test_backfill_status_endpoint_exists_and_needs_no_garmin_call`

**Příprava:** Cesty routeru `routers.garmin` a zdroj [`backfill_status`](../backend/garmin-denni-souhrny.md#symbol-9f2f2aa65d9e57f1).

**Požadovaný assert contract:** Mezi cestami je `/garmin/backfill/status`; zdroj metody neobsahuje `_create_api_client` ani `_fetch_summary`.

**Meze:** Textová kontrola; komentář: musí fungovat i během rate limitu Garminu. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-garmin-aud8-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_garmin_aud8_2026_08.py` · **Umístění:** `1–331` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje opravy AUD8-028 (slepý `INSERT` bez unikátního klíče, chybějící úklid, reagregace celé historie každých 6 h) a AUD8-029 (synchronní `api.login` a `_fetch_summary` v asynchronních metodách, backfill až 365 dní) a běh bez PostgreSQL s `--noconftest`. Importuje `ast`, `inspect`, `os`, `pytest`, `Fernet`, `cleanup_tasks`, [`GarminRealtimeReading`](../backend/modely.md#symbol-985991085d5d3221) a `services.garmin_service` jako `gs`. Nemá `pytestmark`.

<a id="symbol-5406f768084769ff"></a>
#### `setup_schema`

**ID:** `SYMBOL-5406f768084769ff` · **Umístění:** `35–37` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-2e5a8bbc209299bb"></a>
#### `_Result`

**ID:** `SYMBOL-2e5a8bbc209299bb` · **Umístění:** `107–116` · **Role:** pomocná definice

Třída falešného výsledku dotazu s hodnotou a `rowcount`. Podle výskytu jména ve zdroji ho žádný ze 16 případů modulu nevolá přímo; používá ho helper [`_FakeDb`](#symbol-e86946174041a9b4).

<a id="symbol-a9eeabb55e53e4d0"></a>
#### `_Result.__init__` (metoda)

**ID:** `SYMBOL-a9eeabb55e53e4d0` · **Umístění:** `108–110` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-2e5a8bbc209299bb)

Uloží hodnotu a `rowcount` (výchozí `None` a 0).

<a id="symbol-e5454da34e02bfcb"></a>
#### `_Result.scalar_one_or_none` (metoda)

**ID:** `SYMBOL-e5454da34e02bfcb` · **Umístění:** `112–113` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-2e5a8bbc209299bb)

Vrátí uloženou hodnotu.

<a id="symbol-aa87d519cc6f3ab7"></a>
#### `_Result.one` (metoda)

**ID:** `SYMBOL-aa87d519cc6f3ab7` · **Umístění:** `115–116` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-2e5a8bbc209299bb)

Vrátí uloženou hodnotu.

<a id="symbol-e86946174041a9b4"></a>
#### `_FakeDb`

**ID:** `SYMBOL-e86946174041a9b4` · **Umístění:** `119–150` · **Role:** pomocná definice

Třída minimální náhrady `AsyncSession` (docstring): zaznamená vykonané SQL a odpovídá podle textu dotazu. Podle výskytu jména ve zdroji ho používají 4 ze 16 případů modulu (č. 5, 6, 7, 13); dále helper [`_aggregate_sql`](#symbol-6d32add41f364eca).

<a id="symbol-3f89528fa5c88c3a"></a>
#### `_FakeDb.__init__` (metoda)

**ID:** `SYMBOL-3f89528fa5c88c3a` · **Umístění:** `122–127` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-e86946174041a9b4)

Vstupy: `watermark`, `changed` (dvojice dnů, výchozí dvakrát `None`) a `max_created`. Založí prázdný seznam `statements` a `committed = False`.

<a id="symbol-2b42f219806ad7fd"></a>
#### `_FakeDb.execute` (metoda)

**ID:** `SYMBOL-2b42f219806ad7fd` · **Umístění:** `129–147` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-e86946174041a9b4)

Asynchronní. Zaznamená text dotazu s parametry a vrátí [`_Result`](#symbol-2e5a8bbc209299bb): vložení do `garmin_ciq_agg_state` `rowcount` 1, čtení `aggregated_through` watermark, `SELECT MIN(d), MAX(d)` změněné dny, `SELECT MAX(c) FROM` hodnotu `max_created`, vložení do `garmin_daily_data` `rowcount` 2, jinak prázdný výsledek. Komentář (migrace 0078) vysvětluje, že dotaz na změněné dny i watermark se ptají obou ingest tabulek.

<a id="symbol-fd9467e200749c39"></a>
#### `_FakeDb.commit` (metoda)

**ID:** `SYMBOL-fd9467e200749c39` · **Umístění:** `149–150` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-e86946174041a9b4)

Asynchronní; nastaví `committed = True`.

<a id="symbol-067a247a7f1c354c"></a>
#### `_service`

**ID:** `SYMBOL-067a247a7f1c354c` · **Umístění:** `153–154` · **Role:** pomocná definice

Vstup: session. Vrátí [`GarminService`](../backend/garmin-denni-souhrny.md#symbol-10ca3acd02746948) s náhodným klíčem `Fernet`. Podle výskytu jména ve zdroji ho používají 4 ze 16 případů modulu (č. 5, 6, 7, 13); dále helper [`_aggregate_sql`](#symbol-6d32add41f364eca).

<a id="symbol-4e94ad848fe7cbb9"></a>
#### `_run`

**ID:** `SYMBOL-4e94ad848fe7cbb9` · **Umístění:** `157–160` · **Role:** pomocná definice

Vstup: korutina. Importuje `asyncio`, spustí ji přes `asyncio.run` a vrátí výsledek. Podle výskytu jména ve zdroji ho používají 4 ze 16 případů modulu (č. 5, 6, 7, 13); dále helper [`_aggregate_sql`](#symbol-6d32add41f364eca).

<a id="symbol-6d32add41f364eca"></a>
#### `_aggregate_sql`

**ID:** `SYMBOL-6d32add41f364eca` · **Umístění:** `212–215` · **Role:** pomocná definice

Vstup: pojmenované argumenty agregace. Spustí [`aggregate_realtime_to_daily`](../backend/garmin-denni-souhrny.md#symbol-96847e258b5850e0) pro uživatele 1 nad [`_FakeDb`](#symbol-e86946174041a9b4) bez watermarku (nejnovější `created_at` 27. 8. 2026) a vrátí text prvního vkládacího dotazu do `garmin_daily_data`. Podle výskytu jména ve zdroji ho používá 5 ze 16 případů modulu (č. 8, 9, 10, 11, 12).

<a id="symbol-18829110c90e597a"></a>
#### `_awaited_to_thread_targets`

**ID:** `SYMBOL-18829110c90e597a` · **Umístění:** `286–304` · **Role:** pomocná definice

Vstup: funkce. Parsuje její zdroj (`inspect.getsource`, `ast`) a vrátí množinu jmen funkcí nebo atributů předaných jako první argument volání s atributem `to_thread`. Podle výskytu jména ve zdroji ho používá 1 ze 16 případů modulu (č. 14).

## Modul 4: `test_garmin_batch_current_w33_2026_08.py`

**Zdroj:** `backend/tests/test_garmin_batch_current_w33_2026_08.py`

Serverový modul W33 (widget 1.10.0; serverová změna se podle docstringu jmenuje W34, kontrakt v2.4, sekce 3c) hlídá, že odpověď [`receive_batch`](../backend/garmin-ciq-prenos.md#symbol-2a63998ca4b24d7e) (`POST /garmin-ciq/batch`) přikládá pod klíčem `current` totéž tělo, jaké vrátí [`get_current`](../backend/garmin-ciq-prenos.md#symbol-0bbc9c3f3044fbfe) (`GET /garmin-ciq/current`), že obě cesty volají jediné [`build_current_payload`](../backend/garmin-ciq-prenos.md#symbol-cc559095df9293ff), že selhání výpočtu glykémie nesmaže uložené vzorky, že uživatel bez CGM dostane `current` rovné `None` a že starý widget dál funguje. Endpointy se volají přímo jako funkce nad in-memory SQLite z vlastní fixture [`db`](#symbol-683b5efe0d8b6d86). Automatické fixture [`_no_stats_cache`](#symbol-86f17d77bcd910d3), [`_frozen_now`](#symbol-23b1545885c25332), [`_stub_iob`](#symbol-b41a5296c05c2424) a [`_sqlite_dialect`](#symbol-df12073df628e53a) mažou cache statistik, zafixují `datetime.now` routeru na `NOW` (28. 8. 2026 12:00 UTC), nahradí výpočet IOB konstantou 1,5 a stáří dávky 600 s a podstrčí SQLite variantu `INSERT … ON CONFLICT`. Ověřené hodinky představuje [`_Ctx`](#symbol-442538a17d0aea54), data skládají [`_seed_cgm`](#symbol-4e73c5c82d78f46c) a [`_metrics`](#symbol-e4fefcb3e41132a0) a volání [`_post_batch`](#symbol-67d2509a01d75a9e) a [`_get_current`](#symbol-5d3db76930fc7732). Modul přepisuje `setup_schema` prázdnou fixture [`setup_schema`](#symbol-259944111ca0feac) a přes `os.environ.setdefault` nastaví testovací `DATABASE_URL`, `JWT_SECRET_KEY` a `ADMIN_PASSWORD` (jen když v prostředí chybí); hodnoty se neopisují. Konstanty `NOW`, `USER` (1), `DEVICE` (syntetické ID zařízení; neopisuje se) a `_WIDGET_BG` (cesta ke zdroji widgetu `GlucoBiteBackground.mc`) nemají vlastní identitu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Případy 4, 8, 12, 13 a 14 jsou synchronní.

### Dohledatelné test cases

<a id="symbol-b5ddd0647ae139e0"></a>
#### 1. Dávka přikládá přesně to, co by vrátil `/current`

**ID:** `SYMBOL-b5ddd0647ae139e0` · **Funkce:** `228–244` · **Původní název:** `test_batch_attaches_exactly_what_current_would_return`

**Příprava:** 40 čtení CGM z [`_seed_cgm`](#symbol-4e73c5c82d78f46c) (nejnovější 2 min před `NOW`); dávka z [`_post_batch`](#symbol-67d2509a01d75a9e) a pak [`_get_current`](#symbol-5d3db76930fc7732).

**Požadovaný assert contract:** `current` v odpovědi dávky není `None` a jeho `model_dump()` se rovná `model_dump()` odpovědi `/current`.

**Meze:** Shoda platí při zafixovaném čase a nahrazeném IOB (automatické fixture); docstring případ označuje za nejdůležitější test souboru a odkazuje na nález AUD8-004. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-6fa193a23eba7aec"></a>
#### 2. Přiložené tělo nese skutečná čísla

**ID:** `SYMBOL-6fa193a23eba7aec` · **Funkce:** `247–262` · **Původní název:** `test_the_attached_body_carries_the_real_numbers_not_placeholders`

**Příprava:** 40 čtení CGM z [`_seed_cgm`](#symbol-4e73c5c82d78f46c) (nejnovější 2 min před `NOW`); jedna dávka.

**Požadovaný assert contract:** Glykémie 7,0 (nejnovější čtení), jednotka `mmol/L`, `stale` je `False`, `measured_ago_s` 120, IOB a stáří dávky (1,5; 600) a `stats.count` 40.

**Meze:** IOB a stáří dávky jsou ze stubu [`_stub_iob`](#symbol-b41a5296c05c2424); komentář uvádí práh zastaralosti 15 min, ten se zde nečetl. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-9f92a5bf274153ab"></a>
#### 3. Obě cesty jdou přes jediný sdílený builder

**ID:** `SYMBOL-9f92a5bf274153ab` · **Funkce:** `265–290` · **Původní název:** `test_both_paths_go_through_the_one_shared_builder`

**Příprava:** Text zdroje [`receive_batch`](../backend/garmin-ciq-prenos.md#symbol-2a63998ca4b24d7e) a [`get_current`](../backend/garmin-ciq-prenos.md#symbol-0bbc9c3f3044fbfe).

**Požadovaný assert contract:** Oba zdroje obsahují `build_current_payload` a žádný neobsahuje `select_current`, `_compute_server_iob`, `compute_window_stats`, `_trend_from_series` ani `_resolve_glucose_unit`.

**Meze:** Textová kontrola; případ je asynchronní, ale nic neočekává. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-48f5c38066310ef0"></a>
#### 4. Sdílené tělo se nikdy neukládá do cache

**ID:** `SYMBOL-48f5c38066310ef0` · **Funkce:** `293–306` · **Původní název:** `test_the_shared_body_is_never_cached`

**Příprava:** Zdroj a objekt [`build_current_payload`](../backend/garmin-ciq-prenos.md#symbol-cc559095df9293ff).

**Požadovaný assert contract:** Zdroj neobsahuje `lru_cache` ani `_current_cache` a funkce nemá atribut `cache_info`.

**Meze:** Docstring vysvětluje, že šedesátisekundová cache uvnitř `cgm_window_stats` je jiná věc; ta se zde nekontroluje. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-2839298016044ae5"></a>
#### 5. Statistiky se počítají jednou na dávku

**ID:** `SYMBOL-2839298016044ae5` · **Funkce:** `309–327` · **Původní název:** `test_the_stats_query_runs_once_per_batch_not_twice`

**Příprava:** 40 čtení CGM z [`_seed_cgm`](#symbol-4e73c5c82d78f46c) (nejnovější 2 min před `NOW`); `cws.compute_window_stats` nahradí vnořená funkce [`test_the_stats_query_runs_once_per_batch_not_twice._counted`](#symbol-be08b9ac8411a747), která počítá volání a deleguje na původní funkci; jedna dávka.

**Požadovaný assert contract:** Počítadlo volání je 1.

**Meze:** Počítá jen volání nahrazené funkce modulu `cgm_window_stats`. Vazba: bez CALC karty (případ počítá volání výpočtu, ne jeho výsledek).

<a id="symbol-8fdab4b21fb22353"></a>
#### 6. Selhání výpočtu glykémie neztratí vzorky

**ID:** `SYMBOL-8fdab4b21fb22353` · **Funkce:** `334–362` · **Původní název:** `test_a_failing_glucose_computation_never_loses_the_samples`

**Příprava:** 40 čtení CGM z [`_seed_cgm`](#symbol-4e73c5c82d78f46c) (nejnovější 2 min před `NOW`); `garmin_ciq.build_current_payload` nahradí vnořená [`test_a_failing_glucose_computation_never_loses_the_samples._boom`](#symbol-0285ef74876c74d6), která vyhodí `RuntimeError`; dávka se třemi vzorky z [`_metrics`](#symbol-e4fefcb3e41132a0).

**Požadovaný assert contract:** `accepted` je 3, `current` je `None` a tabulka `GarminCiqSample` má pro uživatele 3 řádky.

**Meze:** Že odpověď nesmí být 500, tvrdí docstring; test kontroluje odpověď funkce a počet řádků. Vazba: bez CALC karty (případ kontroluje tok zápisu, chyb nebo tvar odpovědi, ne výpočet statistik).

<a id="symbol-95f9660c3ffcd7fb"></a>
#### 7. Session je po selhání znovu použitelná

**ID:** `SYMBOL-95f9660c3ffcd7fb` · **Funkce:** `365–385` · **Původní název:** `test_the_session_is_usable_again_after_a_failed_current`

**Příprava:** 40 čtení CGM z [`_seed_cgm`](#symbol-4e73c5c82d78f46c) (nejnovější 2 min před `NOW`); náhrada `build_current_payload` vnořenou [`test_the_session_is_usable_again_after_a_failed_current._boom`](#symbol-11779ba0125b5bb3); po dávce nový dotaz na počet řádků.

**Požadovaný assert contract:** Dotaz `count` nad `GarminCiqSample` projde a vrátí 3.

**Meze:** Že bez `rollback()` by session odešla rozbitá do poolu, tvrdí docstring. Vazba: bez CALC karty (případ kontroluje tok zápisu, chyb nebo tvar odpovědi, ne výpočet statistik).

<a id="symbol-1d8e0a11b0236beb"></a>
#### 8. Větev selhání dělá rollback a výjimku nevyhazuje

**ID:** `SYMBOL-1d8e0a11b0236beb` · **Funkce:** `388–393` · **Původní název:** `test_the_failure_branch_rolls_back_and_does_not_reraise`

**Příprava:** Zdroj [`receive_batch`](../backend/garmin-ciq-prenos.md#symbol-2a63998ca4b24d7e) za prvním výskytem `build_current_payload`.

**Požadovaný assert contract:** Zbytek obsahuje `rollback` a jeho úsek před `return BatchResponse` neobsahuje `raise`.

**Meze:** Textová kontrola tvaru ošetření. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-ad69fe101b84653c"></a>
#### 9. Uživatel bez CGM dat dostane `current` rovné `None`

**ID:** `SYMBOL-ad69fe101b84653c` · **Funkce:** `400–414` · **Původní název:** `test_user_without_cgm_data_gets_no_current_and_nothing_crashes`

**Příprava:** Bez čtení CGM; dávka a pak `/current`.

**Požadovaný assert contract:** Dávka má `accepted` 3 a `current` `None`; `/current` vrátí odpověď se `status_code` 204.

**Meze:** Docstring: nula by se dala číst jako těžká hypoglykémie; test kontroluje jen `None` a 204. Vazba: bez CALC karty (případ kontroluje tok zápisu, chyb nebo tvar odpovědi, ne výpočet statistik).

<a id="symbol-1f5119a55c0e76ef"></a>
#### 10. Zastaralé čtení se přikládá také

**ID:** `SYMBOL-1f5119a55c0e76ef` · **Funkce:** `417–434` · **Původní název:** `test_a_stale_reading_is_still_attached`

**Příprava:** 40 čtení z [`_seed_cgm`](#symbol-4e73c5c82d78f46c) s nejnovějším 45 min před `NOW`; jedna dávka.

**Požadovaný assert contract:** `current` není `None`, `stale` je `True` a `measured_ago_s` je 2700 (45 × 60).

**Meze:** Docstring popisuje rozhodnutí nepodmiňovat přiložení čerstvostí a bezpečnostní pravidla kontraktu; ta se zde nečetla. Vazba: bez CALC karty (případ kontroluje tok zápisu, chyb nebo tvar odpovědi, ne výpočet statistik).

<a id="symbol-c7f917d1dd30aa32"></a>
#### 11. Starý klient dostane známá pole

**ID:** `SYMBOL-c7f917d1dd30aa32` · **Funkce:** `441–457` · **Původní název:** `test_old_client_still_gets_every_field_it_knows`

**Příprava:** 40 čtení CGM z [`_seed_cgm`](#symbol-4e73c5c82d78f46c) (nejnovější 2 min před `NOW`); `model_dump()` odpovědi dávky.

**Požadovaný assert contract:** Tělo obsahuje klíče `accepted`, `duplicates`, `cursor`, `rejected`, `activities_accepted` a `activities_duplicates`; `accepted` je 3 a kurzor `heart_rate` je větší než 0.

**Meze:** Že Monkey C neznámý klíč ignoruje, tvrdí docstring. Vazba: bez CALC karty (případ kontroluje tok zápisu, chyb nebo tvar odpovědi, ne výpočet statistik).

<a id="symbol-d1dc6c51a650c36c"></a>
#### 12. Klíč `current` je v modelu volitelný

**ID:** `SYMBOL-d1dc6c51a650c36c` · **Funkce:** `460–464` · **Původní název:** `test_the_attached_key_is_optional_on_the_model`

**Příprava:** [`BatchResponse`](../backend/garmin-ciq-prenos.md#symbol-a7aca5384c440b87) jen s `accepted` 1, `duplicates` 0 a prázdným `cursor`.

**Požadovaný assert contract:** `current` je `None`.

**Meze:** Kontroluje model, ne endpoint. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-0c661838b3129822"></a>
#### 13. Klíč `current` se posílá jako `null`, nevynechává se

**ID:** `SYMBOL-0c661838b3129822` · **Funkce:** `467–478` · **Původní název:** `test_the_key_is_sent_as_null_not_omitted`

**Příprava:** Stejný minimální [`BatchResponse`](../backend/garmin-ciq-prenos.md#symbol-a7aca5384c440b87) s `accepted` 0.

**Požadovaný assert contract:** `model_dump()` obsahuje klíč `current` s hodnotou `None`.

**Meze:** Že widget `null` zvládne, tvrdí docstring; zdroj widgetu se nečetl. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-3c58a581d7585e80"></a>
#### 14. Widget opravdu čte klíč, který server posílá

**ID:** `SYMBOL-3c58a581d7585e80` · **Funkce:** `494–514` · **Dekorátor:** ř. 491–493 · **Původní název:** `test_the_widget_really_reads_the_key_we_send`

**Příprava:** Dekorátor `pytest.mark.skipif` případ přeskočí, když soubor `_WIDGET_BG` (`garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc` od kořene repozitáře) neexistuje; jinak čte jeho text.

**Požadovaný assert contract:** Text obsahuje `hasKey("current")` a vyhovuje regulárnímu výrazu volání `GlucoBiteCurrent.store(` s argumentem 200.

**Meze:** Textová kontrola zdroje widgetu; komentář vysvětluje, proč se nehledá doslovné `GlucoBiteCurrent.store(200`. Zdroj widgetu se v tomto balíku nečetl. Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-garmin-batch-current-w33-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_garmin_batch_current_w33_2026_08.py` · **Umístění:** `1–514` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje úsporu druhého požadavku v pětiminutovém cyklu (podle něj 576 místo 288 požadavků denně), nález AUD8-004 a čtyři další hlídané věci; DB je in-memory SQLite. Importuje `inspect`, `os`, `re`, `Path`, `pytest`, `pytest_asyncio`, `func` a `select`, SQLite `insert`, `async_sessionmaker`, `create_async_engine`, `Base`, modely `GarminCiqSample`, [`GarminRealtimeReading`](../backend/modely.md#symbol-985991085d5d3221) a `GlucoseReading`, `routers.garmin_ciq` a `services.cgm_window_stats` jako `cws`. Nemá `pytestmark`.

<a id="symbol-259944111ca0feac"></a>
#### `setup_schema`

**ID:** `SYMBOL-259944111ca0feac` · **Umístění:** `74–76` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-86f17d77bcd910d3"></a>
#### `_no_stats_cache`

**ID:** `SYMBOL-86f17d77bcd910d3` · **Umístění:** `80–85` · **Role:** pomocná definice

Automatická fixture (`autouse=True`): před testem i po něm zavolá [`clear_cache`](../backend/hodinkove-statistiky.md#symbol-2ceb9ce8ea79e932). Docstring: cache je per proces. Jménem ji žádný případ nežádá.

<a id="symbol-23b1545885c25332"></a>
#### `_frozen_now`

**ID:** `SYMBOL-23b1545885c25332` · **Umístění:** `89–103` · **Role:** pomocná definice

Automatická fixture s `monkeypatch`: nahradí `garmin_ciq.datetime` vnořenou třídou [`_frozen_now._FixedDatetime`](#symbol-710f0f8b8df708ca). Docstring: bez toho by se pole `server_time` a `measured_ago_s` obou cest lišila o sekundy. Jménem ji žádný případ nežádá.

<a id="symbol-710f0f8b8df708ca"></a>
#### `_frozen_now._FixedDatetime` (vnořená třída)

**ID:** `SYMBOL-710f0f8b8df708ca` · **Umístění:** `98–101` · **Role:** pomocná definice · **Vlastník:** [`_frozen_now`](#symbol-23b1545885c25332)

Vnořená třída fixture, podtřída `datetime`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_frozen_now`) na ř. 103.

<a id="symbol-e1f928ac322ed83e"></a>
#### `_frozen_now._FixedDatetime.now` (metoda)

**ID:** `SYMBOL-e1f928ac322ed83e` · **Umístění:** `100–101` · **Role:** pomocná definice · **Vlastník:** [`_frozen_now._FixedDatetime`](#symbol-710f0f8b8df708ca)

Metoda třídy (`classmethod`); pro libovolné `tz` vrátí `NOW`.

<a id="symbol-b41a5296c05c2424"></a>
#### `_stub_iob`

**ID:** `SYMBOL-b41a5296c05c2424` · **Umístění:** `107–127` · **Role:** pomocná definice

Automatická fixture s `monkeypatch`: nahradí [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) v `services.bolus_calculator_service` vnořenou [`_stub_iob._fake_iob`](#symbol-3a374157f0b7c58d) a [`_newest_dose_age_seconds`](../backend/garmin-ciq-prenos.md#symbol-be5dd12a86edaed6) vnořenou [`_stub_iob._fake_age`](#symbol-cc87486afb742789). Docstring zdůvodňuje náhradu tím, že `insulin_doses` nejde v SQLite založit, a tvrdí, že test shody to neoslabuje. Výpočet IOB se zde nehodnotí. Jménem ji žádný případ nežádá.

<a id="symbol-3a374157f0b7c58d"></a>
#### `_stub_iob._fake_iob` (vnořená funkce)

**ID:** `SYMBOL-3a374157f0b7c58d` · **Umístění:** `120–121` · **Role:** pomocná definice · **Vlastník:** [`_stub_iob`](#symbol-b41a5296c05c2424)

Vnořená asynchronní funkce; pro libovolnou session a uživatele vrátí 1,5. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_stub_iob`) na ř. 126.

<a id="symbol-cc87486afb742789"></a>
#### `_stub_iob._fake_age` (vnořená funkce)

**ID:** `SYMBOL-cc87486afb742789` · **Umístění:** `123–124` · **Role:** pomocná definice · **Vlastník:** [`_stub_iob`](#symbol-b41a5296c05c2424)

Vnořená asynchronní funkce; vrátí 600 (sekund). Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_stub_iob`) na ř. 127.

<a id="symbol-df12073df628e53a"></a>
#### `_sqlite_dialect`

**ID:** `SYMBOL-df12073df628e53a` · **Umístění:** `131–137` · **Role:** pomocná definice

Automatická fixture s `monkeypatch`: nahradí `garmin_ciq.pg_insert` SQLite variantou `insert`. Docstring odkazuje na stejné zdůvodnění v `test_garmin_widget_v2_2026_08.py` (přijatá reference ani testová stránka toho modulu zatím není a modul se v tomto balíku nečetl). Jménem ji žádný případ nežádá.

<a id="symbol-683b5efe0d8b6d86"></a>
#### `db`

**ID:** `SYMBOL-683b5efe0d8b6d86` · **Umístění:** `141–177` · **Role:** pomocná definice

Asynchronní fixture (`pytest_asyncio.fixture`): in-memory SQLite, tabulky `GarminCiqSample`, [`GarminRealtimeReading`](../backend/modely.md#symbol-985991085d5d3221) a `GlucoseReading` z ORM a ručně `user_profiles` (meze cíle, zóna, preference zdrojů) a `user_app_settings` (nastavení jako text; docstring: JSONB nejde v SQLite z modelu vyrobit). Vydá session bez expirace po commitu, po testu ji zavře a engine uvolní. Jménem nebo přes `usefixtures` ji žádá 8 ze 14 případů modulu (č. 1, 2, 5, 6, 7, 9, 10, 11).

<a id="symbol-442538a17d0aea54"></a>
#### `_Ctx`

**ID:** `SYMBOL-442538a17d0aea54` · **Umístění:** `180–186` · **Role:** pomocná definice

Třída ověřeného kontextu hodinek bez razítka JWT (docstring). Podle výskytu jména ve zdroji ho žádný ze 14 případů modulu nevolá přímo; používají ho helpery [`_get_current`](#symbol-5d3db76930fc7732), [`_post_batch`](#symbol-67d2509a01d75a9e).

<a id="symbol-b54158e60c8a6f0d"></a>
#### `_Ctx.__init__` (metoda)

**ID:** `SYMBOL-b54158e60c8a6f0d` · **Umístění:** `183–186` · **Role:** pomocná definice · **Vlastník:** [`_Ctx`](#symbol-442538a17d0aea54)

Vstupy: ID uživatele (výchozí `USER`) a ID zařízení (výchozí `DEVICE`). Nastaví `user` (anonymní objekt s `id`), `jti = None` (komentář: přeskočí `touch_last_seen`) a `token_device_id`.

<a id="symbol-4e73c5c82d78f46c"></a>
#### `_seed_cgm`

**ID:** `SYMBOL-4e73c5c82d78f46c` · **Umístění:** `189–204` · **Role:** pomocná definice

Asynchronní; vstupy session a pojmenované `newest_minutes_ago` (výchozí 2) a `count` (40). Přidá řadu `GlucoseReading` po 5 minutách končící daný počet minut před `NOW`: hodnoty 7,0, 7,4 a 7,8 a zbytek 6,5 mmol/l, zdroj `libre3`, bez kalibrace a smazání, s klíči idempotence; potvrdí commit. Podle výskytu jména ve zdroji ho používá 7 ze 14 případů modulu (č. 1, 2, 5, 6, 7, 10, 11).

<a id="symbol-e4fefcb3e41132a0"></a>
#### `_metrics`

**ID:** `SYMBOL-e4fefcb3e41132a0` · **Umístění:** `207–209` · **Role:** pomocná definice

Vstup: posun v minutách (výchozí 0). Vrátí metriky dávky: dva vzorky tepu (72 a 73) a jeden stresu (25) s časem 10 min před `NOW` plus posun. Podle výskytu jména ve zdroji ho žádný ze 14 případů modulu nevolá přímo; používá ho helper [`_post_batch`](#symbol-67d2509a01d75a9e).

<a id="symbol-67d2509a01d75a9e"></a>
#### `_post_batch`

**ID:** `SYMBOL-67d2509a01d75a9e` · **Umístění:** `212–217` · **Role:** pomocná definice

Asynchronní; vstupy session a volitelné metriky (výchozí z [`_metrics`](#symbol-e4fefcb3e41132a0)). Zavolá [`receive_batch`](../backend/garmin-ciq-prenos.md#symbol-2a63998ca4b24d7e) s [`BatchRequest`](../backend/garmin-ciq-prenos.md#symbol-13fc5be34573a942) pro `DEVICE`, kontextem [`_Ctx`](#symbol-442538a17d0aea54) a session. Podle výskytu jména ve zdroji ho používá 8 ze 14 případů modulu (č. 1, 2, 5, 6, 7, 9, 10, 11).

<a id="symbol-5d3db76930fc7732"></a>
#### `_get_current`

**ID:** `SYMBOL-5d3db76930fc7732` · **Umístění:** `220–221` · **Role:** pomocná definice

Asynchronní; zavolá [`get_current`](../backend/garmin-ciq-prenos.md#symbol-0bbc9c3f3044fbfe) s kontextem [`_Ctx`](#symbol-442538a17d0aea54) a session. Podle výskytu jména ve zdroji ho používají 2 ze 14 případů modulu (č. 1, 9).

<a id="symbol-be08b9ac8411a747"></a>
#### `test_the_stats_query_runs_once_per_batch_not_twice._counted` (vnořená funkce)

**ID:** `SYMBOL-be08b9ac8411a747` · **Umístění:** `319–321` · **Role:** pomocná definice · **Vlastník:** [případ 4.5 `test_the_stats_query_runs_once_per_batch_not_twice`](#symbol-2839298016044ae5)

Vnořená asynchronní funkce: zvýší počítadlo `calls["n"]` a deleguje na původní `compute_window_stats`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 323.

<a id="symbol-0285ef74876c74d6"></a>
#### `test_a_failing_glucose_computation_never_loses_the_samples._boom` (vnořená funkce)

**ID:** `SYMBOL-0285ef74876c74d6` · **Umístění:** `345–346` · **Role:** pomocná definice · **Vlastník:** [případ 4.6 `test_a_failing_glucose_computation_never_loses_the_samples`](#symbol-8fdab4b21fb22353)

Vnořená asynchronní funkce: pro libovolné argumenty vyhodí `RuntimeError` (text o rozsypaném IOB). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 348.

<a id="symbol-11779ba0125b5bb3"></a>
#### `test_the_session_is_usable_again_after_a_failed_current._boom` (vnořená funkce)

**ID:** `SYMBOL-11779ba0125b5bb3` · **Umístění:** `373–374` · **Role:** pomocná definice · **Vlastník:** [případ 4.7 `test_the_session_is_usable_again_after_a_failed_current`](#symbol-95f9660c3ffcd7fb)

Vnořená asynchronní funkce: pro libovolné argumenty vyhodí `RuntimeError` (rozbitá transakce). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 7) na ř. 376.

## Modul 5: `test_garmin_cerstvost_per_metriku_2026_09_23.py`

**Zdroj:** `backend/tests/test_garmin_cerstvost_per_metriku_2026_09_23.py`

Serverový modul GB-CIQ-FRESH (23. 9. 2026) hlídá čerstvost Garminu po jednotlivých metrikách ve službě `services.garmin_metric_freshness`: seznam metrik shodný s `BATCH_METRICS` routeru, stav řádku z nejhorší metriky a stáří z nejnovější, zvláštní stav neznámé metriky, denní prahy SpO2, slévání vzorků CIQ a starých sloupců v [`last_by_metric`](../backend/garmin-dohledove-metriky.md#symbol-cf420433851ab307) a řádek `garmin` sondy [`_ingest_freshness`](../dohled/server-system.md#symbol-d0bbc1f0b4137913). Čisté funkce [`metric_rows`](../backend/garmin-dohledove-metriky.md#symbol-50975530d2a4fc5e), [`row_state`](../backend/garmin-dohledove-metriky.md#symbol-32ef6cb42d55c646), [`stale_metric_keys`](../backend/garmin-dohledove-metriky.md#symbol-a71ed44483c97944) a [`classify_metric`](../backend/garmin-dohledove-metriky.md#symbol-bf770698b93a9a83) se volají přímo s pevným `NOW` (27. 8. 2026 12:00 UTC) a časy z [`_ago`](#symbol-2f4062def97c24e5); DB vrstva běží nad falešnou session [`_FakeDb`](#symbol-ab866176a41a0b2f), sonda nad [`_ProbeDb`](#symbol-09e94399a2fa6c4c) přes [`_run_probe`](#symbol-497c3066d1bfc157). Docstring upozorňuje, že skutečný plán dotazů (zpětný sken indexu) se tím neověřuje. Modul vlastní `setup_schema` nedefinuje ani neimportuje (podobně jako modul 2) a proměnné prostředí nenastavuje (stejně jako moduly 2, 8 a 10); při běhu se conftestem se proto uplatní automatická session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367). Docstring „Bez PostgreSQL“ se týká DB vrstvy nad falešnou session. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní; asynchronní kód spouštějí přes `asyncio.run`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-9fef91ff3346d0ae"></a>
#### 1. Seznam metrik je totožný s `BATCH_METRICS`

**ID:** `SYMBOL-9fef91ff3346d0ae` · **Funkce:** `49–56` · **Původní název:** `test_seznam_metrik_je_totozny_s_batch_metrics`

**Příprava:** Konstanty `gmf.METRIC_KIND` a `gmf.LEGACY_COLUMNS` a z routeru `BATCH_METRICS` a `REALTIME_COLUMNS`.

**Požadovaný assert contract:** Klíče `METRIC_KIND` jsou stejná množina jako `BATCH_METRICS`; klíče `LEGACY_COLUMNS` jsou podmnožinou `METRIC_KIND`; hodnoty `LEGACY_COLUMNS` jsou stejná množina jako `REALTIME_COLUMNS`.

**Meze:** Obsah seznamů se nečetl. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-97e54d5652b6c201"></a>
#### 2. Kroky před 2 min a tep před 3 dny dají stav zastaralý

**ID:** `SYMBOL-97e54d5652b6c201` · **Funkce:** `61–72` · **Původní název:** `test_kroky_pred_2_min_a_tep_3_dny_je_stale`

**Příprava:** [`metric_rows`](../backend/garmin-dohledove-metriky.md#symbol-50975530d2a4fc5e) pro kroky 2 min, tep 3 dny, stres 3 dny a Body Battery 5 min staré.

**Požadovaný assert contract:** Kroky mají stav `ok`, tep `stale`; [`row_state`](../backend/garmin-dohledove-metriky.md#symbol-32ef6cb42d55c646) vrátí stav i čerstvost `stale`, stáří 120,0 s a poslední příjem jako ISO čas kroků; [`stale_metric_keys`](../backend/garmin-dohledove-metriky.md#symbol-a71ed44483c97944) vrátí (`heart_rate`, `stress`).

**Meze:** Regrese z 27. 8. 2026 podle docstringu; stáří řádku je z nejnovější metriky, stav z nejhorší. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-8b478bcce56e1f6f"></a>
#### 3. Když tečou všechny metriky, je stav ok

**ID:** `SYMBOL-8b478bcce56e1f6f` · **Funkce:** `75–78` · **Původní název:** `test_vsechno_tece_je_ok`

**Příprava:** Metriky z `METRIC_KIND` 3 min staré.

**Požadovaný assert contract:** Stav řádku je `ok` a seznam zastaralých metrik je prázdný.

**Meze:** Jedna kombinace stáří. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-33b71a60316c8ae6"></a>
#### 4. Stáří mezi prahy dá stav zhoršený

**ID:** `SYMBOL-33b71a60316c8ae6` · **Funkce:** `81–84` · **Původní název:** `test_stari_mezi_prahy_je_degraded`

**Příprava:** Tep 120 min a kroky 1 min staré.

**Požadovaný assert contract:** Tep má stav `degraded` a řádek také.

**Meze:** Hodnoty prahů se zde nečetly. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-cfbb2273b8a19d7c"></a>
#### 5. Neznámá metrika není ok ani zastaralá a řádek nebarví

**ID:** `SYMBOL-cfbb2273b8a19d7c` · **Funkce:** `89–98` · **Původní název:** `test_unknown_metric_neni_ok_ani_stale_a_nebarvi_radek`

**Příprava:** Jen kroky a tep 1 min staré.

**Požadovaný assert contract:** SpO2 má stav `gmf.STATE_UNKNOWN_METRIC`, `age_seconds` a `last_ingest_at` `None` a čerstvost `unknown`; stav řádku je `ok`; počet řádků se rovná počtu metrik v `METRIC_KIND`.

**Meze:** Počet neposlaných metrik (komentář uvádí 9) test nekontroluje. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-bbd7bf9018ec6b2f"></a>
#### 6. Když nikdo neposlal nic, řádek není instrumentovaný

**ID:** `SYMBOL-bbd7bf9018ec6b2f` · **Funkce:** `101–104` · **Původní název:** `test_nikdo_neposlal_nic_je_not_instrumented`

**Příprava:** Prázdná mapa časů.

**Požadovaný assert contract:** Řádky mají stav neznámé metriky a [`row_state`](../backend/garmin-dohledove-metriky.md#symbol-32ef6cb42d55c646) vrátí (`not_instrumented`, `unknown`, `None`, `None`).

**Meze:** Bez dat. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-1f6a95169ec79b21"></a>
#### 7. Stav neznámé metriky má vlastní hodnotu

**ID:** `SYMBOL-1f6a95169ec79b21` · **Funkce:** `107–109` · **Původní název:** `test_unknown_metric_ma_jinou_hodnotu_nez_ostatni_stavy`

**Příprava:** Konstanta `gmf.STATE_UNKNOWN_METRIC`.

**Požadovaný assert contract:** Hodnota není žádná z `ok`, `degraded`, `stale`, `unknown`, `not_instrumented` a `not_configured`.

**Meze:** Konkrétní hodnota se nečetla. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-99ee4e328b5bc243"></a>
#### 8. SpO2 má denní prahy

**ID:** `SYMBOL-99ee4e328b5bc243` · **Funkce:** `114–118` · **Původní název:** `test_spo2_ma_denni_prahy`

**Příprava:** Konstanta `METRIC_KIND` a [`classify_metric`](../backend/garmin-dohledove-metriky.md#symbol-bf770698b93a9a83).

**Požadovaný assert contract:** `METRIC_KIND["spo2"]` je `daily`; pro 20 h a `daily` vrátí `classify_metric` (`fresh`, `ok`), pro 20 h a `realtime` (`stale`, `stale`) a pro 80 h a `daily` (`stale`, `stale`).

**Meze:** Docstring: SpO2 se měří v noci. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-76175893718163be"></a>
#### 9. Denní počítadla widgetu mají kadenci realtime

**ID:** `SYMBOL-76175893718163be` · **Funkce:** `121–125` · **Původní název:** `test_denni_pocitadla_widgetu_maji_realtime_kadenci`

**Příprava:** Konstanta `METRIC_KIND`.

**Požadovaný assert contract:** Pro `steps`, `calories`, `floors`, `distance`, `active_minutes`, `respiration` a `resting_heart_rate` je druh `realtime`.

**Meze:** Docstring: widget je posílá v každém cyklu s razítkem `now`. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-8584ffdac70b652a"></a>
#### 10. `last_by_metric` slévá vzorky CIQ i staré sloupce

**ID:** `SYMBOL-8584ffdac70b652a` · **Funkce:** `173–191` · **Původní název:** `test_last_by_metric_sleva_ciq_samples_i_legacy_sloupce`

**Příprava:** [`_FakeDb`](#symbol-ab866176a41a0b2f) s tokenem (uživatel 1, zařízení `dev-A`), vzorky kroků 2 min, tepu 3 dny a SpO2 10 h a starými sloupci tep 1 den a stres 2 dny; [`last_by_metric`](../backend/garmin-dohledove-metriky.md#symbol-cf420433851ab307) s `now=NOW`.

**Požadovaný assert contract:** Kroky 2 min, tep 1 den (starý sloupec je novější, bere se maximum), stres 2 dny (jen starý sloupec), SpO2 10 h (jen vzorky) a kalorie `None`; žádný dotaz na `garmin_ciq_samples` neobsahuje `GROUP BY` a některý dotaz obsahuje `device_id = 'legacy'`.

**Meze:** Falešná session odpovídá podle textu SQL; plán dotazu se neověřuje. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-f354f286bfcbb7e0"></a>
#### 11. `last_by_metric` bez uživatelů vrátí jen `None`

**ID:** `SYMBOL-f354f286bfcbb7e0` · **Funkce:** `194–198` · **Původní název:** `test_last_by_metric_bez_uzivatelu_vrati_same_none`

**Příprava:** Prázdná [`_FakeDb`](#symbol-ab866176a41a0b2f); `user_ids=[]`.

**Požadovaný assert contract:** Výsledek je `None` pro metriky z `METRIC_KIND` a nevznikl žádný dotaz.

**Meze:** Jen prázdný seznam uživatelů. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-83dd2454c49f1cb7"></a>
#### 12. Sonda: mrtvý tep a tekoucí kroky dají zastaralý řádek

**ID:** `SYMBOL-83dd2454c49f1cb7` · **Funkce:** `230–242` · **Zmrazený rozsah (historie):** `230–241` · **Původní název:** `test_sonda_garmin_je_stale_kdyz_tep_umrel_a_kroky_tecou`

**Příprava:** [`_run_probe`](#symbol-497c3066d1bfc157) s `configured=True`, kroky 2 min a tep 3 dny.

**Požadovaný assert contract:** Řádek `garmin` má stav i čerstvost `stale`, `age_seconds` 120,0 a seznam `metrics` délky `METRIC_KIND`; tep má stav `stale` a SpO2 stav neznámé metriky; klíče řádků sondy jsou přesně `dexcom`, `libre`, `garmin`, `oura`, `health_connect` a `syai` a řádek `oura` nemá `metrics`.

**Meze:** Řádek `syai` přibyl podle komentáře 27. 10. 2026 (SYAI-1). Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-5edc5fe3bcd61c01"></a>
#### 13. Sonda: Garmin nikdo nemá nastavený, řádek je nenastavený

**ID:** `SYMBOL-5edc5fe3bcd61c01` · **Funkce:** `245–250` · **Zmrazený rozsah (historie):** `244–249` · **Původní název:** `test_sonda_garmin_nikdo_nema_je_not_configured`

**Příprava:** [`_run_probe`](#symbol-497c3066d1bfc157) s `configured=False` a kroky 40 dní starými.

**Požadovaný assert contract:** Řádek `garmin` má stav `not_configured`, čerstvost `unknown` a `configured` `False`.

**Meze:** Jedna kombinace. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-666a18b9488380d5"></a>
#### 14. Sonda: nic nedodáno, řádek není instrumentovaný

**ID:** `SYMBOL-666a18b9488380d5` · **Funkce:** `253–256` · **Zmrazený rozsah (historie):** `252–255` · **Původní název:** `test_sonda_garmin_nic_nedodal_je_not_instrumented`

**Příprava:** [`_run_probe`](#symbol-497c3066d1bfc157) s `configured=True` a bez metrik.

**Požadovaný assert contract:** Řádek `garmin` má stav `not_instrumented` a `age_seconds` `None`.

**Meze:** Jedna kombinace. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-7cdf47bfc431065f"></a>
#### 15. Sonda: selhání čtení dá stav neznámý

**ID:** `SYMBOL-7cdf47bfc431065f` · **Funkce:** `259–271` · **Zmrazený rozsah (historie):** `258–270` · **Původní název:** `test_sonda_garmin_selhani_je_unknown`

**Příprava:** [`last_by_metric`](../backend/garmin-dohledove-metriky.md#symbol-cf420433851ab307) nahradí vnořená [`test_sonda_garmin_selhani_je_unknown.boom`](#symbol-0dec66df6c719a23) (vyhodí `RuntimeError`) a [`_wearable_configured`](../dohled/server-system.md#symbol-a18c9ea48ff4bd33) vnořená [`test_sonda_garmin_selhani_je_unknown.fake_configured`](#symbol-340f4d57c3e1c85e) (Garmin nastavený); [`_ingest_freshness`](../dohled/server-system.md#symbol-d0bbc1f0b4137913) nad [`_ProbeDb`](#symbol-09e94399a2fa6c4c).

**Požadovaný assert contract:** Řádek `garmin` má stav `unknown`.

**Meze:** Ostatní pole řádku se nekontrolují. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-0f5c4d3d85cd4365"></a>
#### 16. Čerstvé stáří je ok

**ID:** `SYMBOL-0f5c4d3d85cd4365` · **Funkce:** `275–276` · **Dekorátor:** ř. 274 · **Zmrazený rozsah (historie):** `274–275` · **Původní název:** `test_cerstve_je_ok`

**Příprava:** Parametrizace `age`: 0, 1 a 5340 s (89 min), tedy 3 instance.

**Požadovaný assert contract:** `classify_metric(age, "realtime")` vrátí (`fresh`, `ok`).

**Meze:** Horní hranice pásma ok se zde nečetla. Vazba: [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-garmin-cerstvost-per-metriku-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_garmin_cerstvost_per_metriku_2026_09_23.py` · **Umístění:** `1–281` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje dřívější měření `MAX(garmin_realtime_readings.timestamp)` (kroky razítkované časem `now` skryly tři dny mrtvý tep, 27. 8. 2026) a sedm zamčených bodů. Importuje `asyncio`, `asynccontextmanager`, `pytest` a `services.garmin_metric_freshness` jako `gmf`. Konstanta `NOW` nemá vlastní identitu. Soubor končí třemi řádky komentáře (podle komentáře výplň pro integritu OneDrive). Nemá `pytestmark`.

<a id="symbol-2f4062def97c24e5"></a>
#### `_ago`

**ID:** `SYMBOL-2f4062def97c24e5` · **Umístění:** `43–44` · **Role:** pomocná definice

Vstup: pojmenované argumenty `timedelta`. Vrátí `NOW` minus daný interval. Podle výskytu jména ve zdroji ho používá 7 ze 16 případů modulu (č. 2, 3, 4, 5, 10, 12, 13).

<a id="symbol-87b6917f93e364f5"></a>
#### `_Result`

**ID:** `SYMBOL-87b6917f93e364f5` · **Umístění:** `130–138` · **Role:** pomocná definice

Třída falešného výsledku se skalárem a řádky. Podle výskytu jména ve zdroji ho žádný ze 16 případů modulu nevolá přímo; používají ho helpery [`_FakeDb`](#symbol-ab866176a41a0b2f), [`_ProbeDb`](#symbol-09e94399a2fa6c4c).

<a id="symbol-873028c1574fd20d"></a>
#### `_Result.__init__` (metoda)

**ID:** `SYMBOL-873028c1574fd20d` · **Umístění:** `131–132` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-87b6917f93e364f5)

Uloží skalár a seznam řádků (výchozí `None` a prázdno).

<a id="symbol-d84796d0bc22a3ec"></a>
#### `_Result.scalar` (metoda)

**ID:** `SYMBOL-d84796d0bc22a3ec` · **Umístění:** `134–135` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-87b6917f93e364f5)

Vrátí skalár.

<a id="symbol-6446caee65cd3eb0"></a>
#### `_Result.all` (metoda)

**ID:** `SYMBOL-6446caee65cd3eb0` · **Umístění:** `137–138` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-87b6917f93e364f5)

Vrátí řádky.

<a id="symbol-ab866176a41a0b2f"></a>
#### `_FakeDb`

**ID:** `SYMBOL-ab866176a41a0b2f` · **Umístění:** `141–170` · **Role:** pomocná definice

Třída falešné session pro [`last_by_metric`](../backend/garmin-dohledove-metriky.md#symbol-cf420433851ab307) (docstring: odpovídá podle textu SQL; tokeny dávají dvojice, vzorky časy po metrice, staré sloupce časy). Podle výskytu jména ve zdroji ho používají 2 ze 16 případů modulu (č. 10, 11).

<a id="symbol-b3db2752c666522a"></a>
#### `_FakeDb.__init__` (metoda)

**ID:** `SYMBOL-b3db2752c666522a` · **Umístění:** `144–146` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-ab866176a41a0b2f)

Pojmenované vstupy `tokens` (dvojice uživatel a zařízení), `samples` (mapa uživatel, zařízení a metrika → čas) a `legacy` (mapa sloupec → čas); založí prázdný seznam `sql`.

<a id="symbol-9e0cc0dc9efab7fb"></a>
#### `_FakeDb.begin_nested` (metoda)

**ID:** `SYMBOL-9e0cc0dc9efab7fb` · **Umístění:** `149–150` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-ab866176a41a0b2f)

Asynchronní kontextový správce (`asynccontextmanager`), který jen předá řízení.

<a id="symbol-3bce55a75891757a"></a>
#### `_FakeDb.execute` (metoda)

**ID:** `SYMBOL-3bce55a75891757a` · **Umístění:** `152–170` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-ab866176a41a0b2f)

Asynchronní. Zkompiluje dotaz s dosazenými literály, zaznamená ho a vrátí [`_Result`](#symbol-87b6917f93e364f5): `device_tokens` → řádky tokenů; `garmin_ciq_samples` s `DISTINCT` → prázdné řádky; `garmin_ciq_samples` → čas vzorku, jehož metrika, zařízení a uživatel jsou v textu dotazu, jinak `None`; `garmin_realtime_readings` → čas prvního starého sloupce s podmínkou `IS NOT NULL` v textu, jinak `None`; jiný dotaz vyhodí `AssertionError`.

<a id="symbol-09e94399a2fa6c4c"></a>
#### `_ProbeDb`

**ID:** `SYMBOL-09e94399a2fa6c4c` · **Umístění:** `203–211` · **Role:** pomocná definice

Třída falešné session pro sondu (docstring: cokoli jiného než Garmin dá `None`). Podle výskytu jména ve zdroji ho používá 1 ze 16 případů modulu (č. 15); dále helper [`_run_probe`](#symbol-497c3066d1bfc157).

<a id="symbol-3e7b580eba2ee4e5"></a>
#### `_ProbeDb.begin_nested` (metoda)

**ID:** `SYMBOL-3e7b580eba2ee4e5` · **Umístění:** `207–208` · **Role:** pomocná definice · **Vlastník:** [`_ProbeDb`](#symbol-09e94399a2fa6c4c)

Asynchronní kontextový správce, který jen předá řízení.

<a id="symbol-f8c5fd56ee1eac96"></a>
#### `_ProbeDb.execute` (metoda)

**ID:** `SYMBOL-f8c5fd56ee1eac96` · **Umístění:** `210–211` · **Role:** pomocná definice · **Vlastník:** [`_ProbeDb`](#symbol-09e94399a2fa6c4c)

Asynchronní; pro libovolný dotaz vrátí [`_Result`](#symbol-87b6917f93e364f5) se skalárem `None` a bez řádků.

<a id="symbol-497c3066d1bfc157"></a>
#### `_run_probe`

**ID:** `SYMBOL-497c3066d1bfc157` · **Umístění:** `214–227` · **Role:** pomocná definice

Vstupy: `monkeypatch` a pojmenované `by_metric` (mapa metrika → čas) a `configured`. Nahradí [`last_by_metric`](../backend/garmin-dohledove-metriky.md#symbol-cf420433851ab307) vnořenou [`_run_probe.fake_last`](#symbol-1af574d78ecfd604), [`_wearable_configured`](../dohled/server-system.md#symbol-a18c9ea48ff4bd33) vnořenou [`_run_probe.fake_configured`](#symbol-a47ef9b07754a5d5) a `_utcnow` služby lambdou vracející `NOW`; spustí [`_ingest_freshness`](../dohled/server-system.md#symbol-d0bbc1f0b4137913) nad [`_ProbeDb`](#symbol-09e94399a2fa6c4c) a vrátí řádky jako slovník podle klíče. Podle výskytu jména ve zdroji ho používají 3 ze 16 případů modulu (č. 12, 13, 14).

<a id="symbol-1af574d78ecfd604"></a>
#### `_run_probe.fake_last` (vnořená funkce)

**ID:** `SYMBOL-1af574d78ecfd604` · **Umístění:** `217–218` · **Role:** pomocná definice · **Vlastník:** [`_run_probe`](#symbol-497c3066d1bfc157)

Vnořená asynchronní funkce: pro metriky z `METRIC_KIND` vrátí čas z `by_metric` (chybějící `None`). Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_run_probe`) na ř. 223.

<a id="symbol-a47ef9b07754a5d5"></a>
#### `_run_probe.fake_configured` (vnořená funkce)

**ID:** `SYMBOL-a47ef9b07754a5d5` · **Umístění:** `220–221` · **Role:** pomocná definice · **Vlastník:** [`_run_probe`](#symbol-497c3066d1bfc157)

Vnořená asynchronní funkce: vrátí slovník s klíčem `garmin` a hodnotou `configured`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_run_probe`) na ř. 224.

<a id="symbol-0dec66df6c719a23"></a>
#### `test_sonda_garmin_selhani_je_unknown.boom` (vnořená funkce)

**ID:** `SYMBOL-0dec66df6c719a23` · **Umístění:** `262–263` · **Zmrazený rozsah (historie):** `261–262` · **Role:** pomocná definice · **Vlastník:** [případ 5.15 `test_sonda_garmin_selhani_je_unknown`](#symbol-7cdf47bfc431065f)

Vnořená asynchronní funkce se signaturou `last_by_metric`: vyhodí `RuntimeError` (db down). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 15) na ř. 268.

<a id="symbol-340f4d57c3e1c85e"></a>
#### `test_sonda_garmin_selhani_je_unknown.fake_configured` (vnořená funkce)

**ID:** `SYMBOL-340f4d57c3e1c85e` · **Umístění:** `265–266` · **Zmrazený rozsah (historie):** `264–265` · **Role:** pomocná definice · **Vlastník:** [případ 5.15 `test_sonda_garmin_selhani_je_unknown`](#symbol-7cdf47bfc431065f)

Vnořená asynchronní funkce: vrátí slovník s `garmin` rovným `True`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 15) na ř. 269.

## Modul 6: `test_garmin_current_stats_2026_08.py`

**Zdroj:** `backend/tests/test_garmin_current_stats_2026_08.py`

Serverový modul (srpen 2026) hlídá statistiky posuvných 24 h pro displej hodinek: [`compute_window_stats`](../backend/hodinkove-statistiky.md#symbol-68d06b410126d184) a tvar odpovědi [`get_current`](../backend/garmin-ciq-prenos.md#symbol-0bbc9c3f3044fbfe). Podle docstringu jde hlavně o vyloučení fantomových hodnot (`quality_flag`), o shodu s reportem pro lékaře (stejné prahy, funkce a filtr; nález AUD8-004) a o `None` místo nuly při malém množství dat. Případy běží nad in-memory SQLite z vlastní fixture [`db`](#symbol-aed073ddc30a47b1); čtení vkládá [`_insert`](#symbol-1e60f594ac079380) a statistiky bez cache s pevným `now` počítá [`_stats`](#symbol-67ebd065588c28b1). Automatická fixture [`_no_cache`](#symbol-e79cfd455966fab8) maže cache před testem i po něm, fixture [`_no_iob`](#symbol-7a255ce174f1533e) nahrazuje IOB a [`_call_current`](#symbol-f009c00478249c71) volá endpoint se zafixovaným časem. Modul přepisuje `setup_schema` prázdnou fixture [`setup_schema`](#symbol-26698ee56949dcce) a přes `os.environ.setdefault` nastaví testovací `DATABASE_URL`, `JWT_SECRET_KEY` a `ADMIN_PASSWORD` (jen když v prostředí chybí); hodnoty se neopisují. Konstanty `NOW` (27. 8. 2026 12:00 UTC), `USER` (1) a `BASE_VALUES` (10× 7,0, 5× 3,0 a 5× 12,0 mmol/l; podle komentáře TIR 50, TBR 25, TAR 25 a průměr 7,25) nemají vlastní identitu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Případy 14, 20, 21, 24, 28, 29 a 30 jsou synchronní.

### Dohledatelné test cases

<a id="symbol-9f6aa63ab035d9b5"></a>
#### 1. Základní případ vrátí pět čísel

**ID:** `SYMBOL-9f6aa63ab035d9b5` · **Funkce:** `150–161` · **Původní název:** `test_happy_path_returns_all_five_numbers`

**Příprava:** `BASE_VALUES` z [`_insert`](#symbol-1e60f594ac079380) (po 5 min, nejnovější 120 min před `NOW`); [`_stats`](#symbol-67ebd065588c28b1) s cílem 3,9–10,0.

**Požadovaný assert contract:** Statistiky nejsou `None`; `window_h` 24; TIR, TBR a TAR (50,0; 25,0; 25,0); průměr 7,25; počet 20; `tir_low` a `tir_high` (3,9; 10,0).

**Meze:** Jedna sada dat. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md), [CALC-MEAN-SD-CV](../../medicina/statistiky.md).

<a id="symbol-1d63f7431c0e3b40"></a>
#### 2. Počítá se jen posledních 24 h

**ID:** `SYMBOL-1d63f7431c0e3b40` · **Funkce:** `164–172` · **Původní název:** `test_only_the_last_24_hours_count`

**Příprava:** `BASE_VALUES` z [`_insert`](#symbol-1e60f594ac079380) (po 5 min, nejnovější 120 min před `NOW`) a 40 hodnot 20,0 začínajících 25 h před `NOW`.

**Požadovaný assert contract:** Počet 20 a TAR 25,0.

**Meze:** Hranice okna se zkouší jen daty o hodinu za ní. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-fd3a8dad861c9dc5"></a>
#### 3. Okno nesahá do budoucnosti

**ID:** `SYMBOL-fd3a8dad861c9dc5` · **Funkce:** `175–185` · **Původní název:** `test_the_window_never_reaches_into_the_future`

**Příprava:** `BASE_VALUES` z [`_insert`](#symbol-1e60f594ac079380) (po 5 min, nejnovější 120 min před `NOW`) a 20 hodnot 20,0 od 60 min po `NOW` dál do budoucnosti (záporný krok).

**Požadovaný assert contract:** Počet 20 a TAR 25,0.

**Meze:** Docstring: rozhozené hodiny zařízení. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-403225a833935242"></a>
#### 4. Fantomová čtení se do statistik nedostanou

**ID:** `SYMBOL-403225a833935242` · **Funkce:** `193–209` · **Dekorátor:** ř. 192 · **Původní název:** `test_phantom_readings_never_reach_the_statistics`

**Příprava:** Parametrizace `flag` přes seřazenou množinu `cgm_guard.STATS_EXCLUDED_FLAGS` (počet instancí podle jejího obsahu). `BASE_VALUES` z [`_insert`](#symbol-1e60f594ac079380) (po 5 min, nejnovější 120 min před `NOW`) a statistiky; pak 10 hodnot 20,0 s daným příznakem a znovu statistiky.

**Požadovaný assert contract:** Statistiky s fantomy se rovnají čistým a počet je 20.

**Meze:** Docstring jmenuje senzor mimo tělo, po expiraci, ve warm-upu a neaktivní; obsah množiny se zde nečetl. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-cabb594174297d27"></a>
#### 5. Slabý příznak `trend_unreliable` se dál počítá

**ID:** `SYMBOL-cabb594174297d27` · **Funkce:** `212–224` · **Původní název:** `test_weak_flag_trend_unreliable_still_counts`

**Příprava:** `BASE_VALUES` z [`_insert`](#symbol-1e60f594ac079380) (po 5 min, nejnovější 120 min před `NOW`) a 10 hodnot 7,0 s `cgm_guard.FLAG_TREND_UNRELIABLE`.

**Požadovaný assert contract:** Počet 30 a TIR `round(20 / 30 * 100, 1)`.

**Meze:** Že report příznak nevylučuje, tvrdí docstring. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-40e265703332d8fd"></a>
#### 6. Historické řádky bez příznaku projdou

**ID:** `SYMBOL-40e265703332d8fd` · **Funkce:** `227–231` · **Původní název:** `test_historic_rows_without_a_flag_pass`

**Příprava:** `BASE_VALUES` z [`_insert`](#symbol-1e60f594ac079380) (po 5 min, nejnovější 120 min před `NOW`) s `quality_flag=None`.

**Požadovaný assert contract:** Počet 20.

**Meze:** Docstring odkazuje na migraci 0069. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-170087e58337fe02"></a>
#### 7. Filtr kvality je doslova ten z reportu

**ID:** `SYMBOL-170087e58337fe02` · **Funkce:** `234–253` · **Původní název:** `test_the_quality_filter_is_literally_the_reports_one`

**Příprava:** Zkompilovaná podmínka [`cgm_quality_clause`](../backend/report-cgm-vyber-a-pokryti.md#symbol-1381820a61cc77bb) a [`stats_exclusion_clause`](../backend/cgm-zdroje.md#symbol-eff74ded64d987f0) nad `GlucoseReading.quality_flag`; zdroj modulu `cgm_window_stats`.

**Požadovaný assert contract:** Textové podoby obou podmínek se rovnají; zdroj modulu obsahuje `cgm_guard.stats_exclusion_clause(GlucoseReading.quality_flag)` a po odstranění odkazu z docstringu neobsahuje `STATS_EXCLUDED_FLAGS`.

**Meze:** Fixture [`db`](#symbol-aed073ddc30a47b1) případ žádá, ale nepoužívá. Textová kontrola. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-3592025c5a3a7ed0"></a>
#### 8. Řádky mimo senzor se vylučují

**ID:** `SYMBOL-3592025c5a3a7ed0` · **Funkce:** `269–277` · **Dekorátor:** ř. 260–268 · **Původní název:** `test_non_sensor_rows_are_excluded`

**Příprava:** Parametrizace `kwargs`: zdroj `manual`, zdroj `mock`, `is_calibration=True` a `is_deleted=True`, tedy 4 instance. `BASE_VALUES` z [`_insert`](#symbol-1e60f594ac079380) (po 5 min, nejnovější 120 min před `NOW`) a 20 hodnot 20,0 s danou výjimkou.

**Požadovaný assert contract:** Počet 20 a TAR 25,0.

**Meze:** Docstring odkazuje na `CGM_SENSOR_ONLY` reportu; to se nečetlo. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-b7c1e86204a1fe81"></a>
#### 9. Dva senzory se nemíchají

**ID:** `SYMBOL-b7c1e86204a1fe81` · **Funkce:** `280–290` · **Původní název:** `test_two_sensors_are_never_mixed`

**Příprava:** `BASE_VALUES` ze `libre3` po 1 min a 20 hodnot 20,0 z `dexcom_g7` po 5 min.

**Požadovaný assert contract:** Počet 20 a TAR je 25,0 nebo 100,0 (vybral se právě jeden zdroj).

**Meze:** Který zdroj vyhraje, test neurčuje; arbitráž `_resolve_cgm_sources` se nečetla. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-b2dc8c6a7ff17ca9"></a>
#### 10. Málo dat vrátí `None`, ne nulu

**ID:** `SYMBOL-b2dc8c6a7ff17ca9` · **Funkce:** `297–301` · **Původní název:** `test_not_enough_data_returns_none_not_zero`

**Příprava:** O jedno čtení méně než `cws.MIN_READINGS` (hodnoty 7,0).

**Požadovaný assert contract:** [`_stats`](#symbol-67ebd065588c28b1) vrátí `None`.

**Meze:** Hodnota `MIN_READINGS` se nečetla. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-0b0b8b90dd1abf17"></a>
#### 11. Přesně na prahu se už počítá

**ID:** `SYMBOL-0b0b8b90dd1abf17` · **Funkce:** `304–307` · **Původní název:** `test_exactly_at_the_threshold_it_already_counts`

**Příprava:** Přesně `cws.MIN_READINGS` hodnot 7,0.

**Požadovaný assert contract:** Statistiky nejsou `None` a TIR je 100,0.

**Meze:** Hodnota prahu se nečetla. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-d384e956d71bc24c"></a>
#### 12. Bez dat vrátí `None`

**ID:** `SYMBOL-d384e956d71bc24c` · **Funkce:** `310–311` · **Původní název:** `test_no_data_at_all_returns_none`

**Příprava:** Prázdná databáze.

**Požadovaný assert contract:** [`_stats`](#symbol-67ebd065588c28b1) vrátí `None`.

**Meze:** Bez dat. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-034c6677dda33257"></a>
#### 13. Čerstvě nasazený senzor nevymyslí číslo

**ID:** `SYMBOL-034c6677dda33257` · **Funkce:** `314–322` · **Původní název:** `test_a_freshly_started_sensor_does_not_fake_a_number`

**Příprava:** 200 hodnot 7,0 ze `libre3` po 1 min a 3 hodnoty z `dexcom_g7`; [`_stats`](#symbol-67ebd065588c28b1) s `min_readings=50`.

**Požadovaný assert contract:** Výsledek je `None`, nebo má počet aspoň 50.

**Meze:** Aserce připouští oba výsledky; který zdroj vyhraje, neurčuje. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-b7e2bb5105315105"></a>
#### 14. Prahy z profilu jako v reportu

**ID:** `SYMBOL-b7e2bb5105315105` · **Funkce:** `329–335` · **Původní název:** `test_targets_come_from_the_profile_exactly_like_the_report`

**Příprava:** Bez session; [`resolve_targets`](../backend/hodinkove-statistiky.md#symbol-f05a1a563eaf1a33).

**Požadovaný assert contract:** (4,5; 9,0) vrátí (4,5; 9,0); (`None`, `None`) i (0; 0) vrátí (3,9; 10,0).

**Meze:** Docstring cituje větev [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) (podle něj kolem ř. 4943 reportu); ta se zde nečetla. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-0031756af11b7f6a"></a>
#### 15. Prahy uživatele mění pásma

**ID:** `SYMBOL-0031756af11b7f6a` · **Funkce:** `338–350` · **Původní název:** `test_user_targets_change_the_bands`

**Příprava:** `BASE_VALUES` z [`_insert`](#symbol-1e60f594ac079380) (po 5 min, nejnovější 120 min před `NOW`); statistiky s výchozím cílem, s cílem 4,5–9,0 a s horní mezí 11,0.

**Požadovaný assert contract:** Výchozí TIR 50,0; úzký cíl TIR 50,0 a `tir_high` 9,0; TAR s horní mezí 11,0 je 25,0.

**Meze:** Komentáře vysvětlují, proč se TIR ani TAR nezmění. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-76648cd753f2e864"></a>
#### 16. Klinická pásma nemusí dát 100 %

**ID:** `SYMBOL-76648cd753f2e864` · **Funkce:** `353–367` · **Původní název:** `test_bands_need_not_sum_to_100_and_that_is_correct`

**Příprava:** 20 hodnot 4,2 a cíl 4,5–9,0.

**Požadovaný assert contract:** TIR, TBR a TAR jsou 0,0; `sums_to_100` je `False`; počet 20; `below` 100,0 a `bands_sum_to_100` `True`.

**Meze:** Že TBR má pevný práh 3,9 podle ATTD 2019 a report se chová stejně, tvrdí docstring. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-fa1eb5386c856ff0"></a>
#### 17. Trojice na displeji dá vždy 100 %

**ID:** `SYMBOL-fa1eb5386c856ff0` · **Funkce:** `383–402` · **Dekorátor:** ř. 375–382 · **Původní název:** `test_display_bands_always_sum_to_100`

**Příprava:** Parametrizace `tir_low,tir_high`: (3,5; 10,0), (3,9; 10,0) a (4,5; 9,0), tedy 3 instance; 20 hodnot od 2,8 do 14,5 mmol/l včetně pásem 3,5–3,9 a 3,9–4,5.

**Požadovaný assert contract:** `bands_sum_to_100` je `True`; při dolní mezi 3,9 se `below` rovná TBR.

**Meze:** Nález z 27. 8. 2026 (17 + 88 + 0 = 105 %) podle komentáře. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-cd628f43dc74534c"></a>
#### 18. Případ 105 % z hodinek

**ID:** `SYMBOL-cd628f43dc74534c` · **Funkce:** `405–426` · **Původní název:** `test_the_reported_105_percent_case`

**Příprava:** Tři hodnoty pod 3,5, dvě v pásmu 3,5–3,9 a 15× 6,0; cíl 3,5–10,0.

**Požadovaný assert contract:** TBR 25,0, TIR 85,0, TAR 0,0 a `sums_to_100` `False`; `below` 15,0 a `bands_sum_to_100` `True`.

**Meze:** Komentář uvádí součet 110 %; test kontroluje jednotlivá čísla. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-9ee0faddaf006258"></a>
#### 19. Stejná data dají stejné TIR jako knihovna reportu

**ID:** `SYMBOL-9ee0faddaf006258` · **Funkce:** `436–458` · **Dekorátor:** ř. 433–435 · **Původní název:** `test_same_data_give_the_same_tir_as_the_report`

**Příprava:** Parametrizace `tir_low,tir_high`: (3,9; 10,0), (4,5; 9,0), (3,9; 7,8) a (4,0; 12,0), tedy 4 instance; `BASE_VALUES` a dalších 8 hodnot.

**Požadovaný assert contract:** TIR, TBR a TAR se rovnají zaokrouhleným `tir`, `tbr1` a `tar1` z [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6); `below` zaokrouhlenému `below_target`; průměr zaokrouhlenému průměru z [`mean_sd_cv`](../backend/glykemicka-knihovna.md#symbol-a9a2f2ce36c7950d) na 2 místa; počet je počet hodnot.

**Meze:** Docstring tvrdí shodu s ř. 5027–5031 a 5013–5014 reportu; ty se nečetly. Srovnává se s knihovními funkcemi, ne s během reportu. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md), [CALC-MEAN-SD-CV](../../medicina/statistiky.md).

<a id="symbol-c1742006e9d66170"></a>
#### 20. TIR se nedefinuje dvakrát

**ID:** `SYMBOL-c1742006e9d66170` · **Funkce:** `461–472` · **Původní název:** `test_tir_is_never_defined_twice`

**Příprava:** Zdroj modulu `cgm_window_stats`.

**Požadovaný assert contract:** Zdroj obsahuje `gs.glucose_band_percentages` a `gs.mean_sd_cv` a neobsahuje `case(`, `func.count`, `func.avg`, `3.9 <=` ani `<= 10.0`.

**Meze:** Textová kontrola zdroje. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-1548dced22fb1e28"></a>
#### 21. Seznam zdrojů mimo senzor odpovídá reportu

**ID:** `SYMBOL-1548dced22fb1e28` · **Funkce:** `475–484` · **Původní název:** `test_the_non_sensor_source_list_matches_the_report`

**Příprava:** Konstanta `cws.NON_SENSOR_SOURCES` a zdroj [`_load_cgm_sources`](../backend/report-cgm-vyber-a-pokryti.md#symbol-5dafd3473561228f).

**Požadovaný assert contract:** Konstanta je (`manual`, `mock`) a zdroj obsahuje `notin_(("manual", "mock"))`.

**Meze:** Textová kontrola zdroje reportu. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-7692ce7a6a836042"></a>
#### 22. Cache je klíčovaná prahy

**ID:** `SYMBOL-7692ce7a6a836042` · **Funkce:** `491–503` · **Původní název:** `test_cache_is_keyed_by_the_targets`

**Příprava:** `BASE_VALUES` z [`_insert`](#symbol-1e60f594ac079380) (po 5 min, nejnovější 120 min před `NOW`); [`compute_window_stats`](../backend/hodinkove-statistiky.md#symbol-68d06b410126d184) s cache (výchozí) pro horní mez 10,0 a pak 6,5.

**Požadovaný assert contract:** Horní meze výsledků jsou 10,0 a 6,5; TAR úzkého je 75,0 a je větší než TAR širokého.

**Meze:** Délka TTL se zde nečte. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-9c4a0d596b2ffea5"></a>
#### 23. Cache vrací v TTL stejnou odpověď

**ID:** `SYMBOL-9c4a0d596b2ffea5` · **Funkce:** `506–522` · **Původní název:** `test_cache_returns_the_same_answer_within_ttl`

**Příprava:** `BASE_VALUES` z [`_insert`](#symbol-1e60f594ac079380) (po 5 min, nejnovější 120 min před `NOW`), první výpočet; pak 20 hodnot 20,0 a druhý výpočet; po [`clear_cache`](../backend/hodinkove-statistiky.md#symbol-2ceb9ce8ea79e932) třetí.

**Požadovaný assert contract:** Druhý výsledek se rovná prvnímu; třetí má počet 40.

**Meze:** Že obě první volání proběhnou v rámci TTL, se předpokládá (stejné `now`, bez čekání). Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-e11e44e6ccb88471"></a>
#### 24. TTL cache je nejvýš 60 s

**ID:** `SYMBOL-e11e44e6ccb88471` · **Funkce:** `525–527` · **Původní název:** `test_cache_ttl_cannot_hide_more_than_one_reading`

**Příprava:** Konstanta `cws.CACHE_TTL_S`.

**Požadovaný assert contract:** Hodnota je nejvýš 60,0.

**Meze:** Docstring zdůvodňuje kadencí Libre (asi 1 čtení za minutu). Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-205835593169630b"></a>
#### 25. `/current` nese prahy a statistiky

**ID:** `SYMBOL-205835593169630b` · **Funkce:** `566–588` · **Dekorátor:** ř. 565 · **Původní název:** `test_current_carries_thresholds_and_stats`

**Příprava:** Fixture [`_no_iob`](#symbol-7a255ce174f1533e) přes `usefixtures`; `BASE_VALUES` od 1 min před `NOW`; řádek `user_profiles` s cílem 4,5–9,0, zónou Europe/Prague a prázdnými preferencemi; [`_call_current`](#symbol-f009c00478249c71).

**Požadovaný assert contract:** Jednotka `mmol/L`; `low_threshold` a `high_threshold` (4,5; 9,0); `stats` není `None`, `window_h` i `avg_window_h` 24, počet 20 a průměr 7,2 (komentář: 7,25 zaokrouhleno pro displej).

**Meze:** IOB je nahrazené konstantou. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-40f86dbbd7c4336c"></a>
#### 26. `/current` posílá prahy v zobrazené jednotce

**ID:** `SYMBOL-40f86dbbd7c4336c` · **Funkce:** `592–611` · **Dekorátor:** ř. 591 · **Původní název:** `test_current_sends_thresholds_in_the_displayed_unit`

**Příprava:** `usefixtures` [`_no_iob`](#symbol-7a255ce174f1533e); `BASE_VALUES` od 1 min před `NOW`; nastavení `glucose_unit` `mg/dL` v `user_app_settings`.

**Požadovaný assert contract:** Jednotka `mg/dL`, prahy (70,0; 180,0), průměr 130,0 (komentář: 7,25 × 18 = 130,5 a bankéřské zaokrouhlení) a TIR 50,0.

**Meze:** Převodní faktor a zaokrouhlení jsou v komentáři testu; kód převodu se nečetl. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-899c5f89ced5440e"></a>
#### 27. `/current` posílá `None` místo statistik při malém množství dat

**ID:** `SYMBOL-899c5f89ced5440e` · **Funkce:** `615–625` · **Dekorátor:** ř. 614 · **Původní název:** `test_current_sends_null_stats_when_there_is_little_data`

**Příprava:** `usefixtures` [`_no_iob`](#symbol-7a255ce174f1533e); jedno čtení 7,0 před 1 min.

**Požadovaný assert contract:** Glykémie 7,0, `stats` `None` a `low_threshold` 3,9.

**Meze:** Jedno čtení. Vazba: [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-56517214163913be"></a>
#### 28. Klíče JSON odpovídají tomu, co widget čte

**ID:** `SYMBOL-56517214163913be` · **Funkce:** `628–647` · **Původní název:** `test_json_keys_match_what_the_widget_already_reads`

**Příprava:** Pole modelů [`CurrentStats`](../backend/garmin-ciq-prenos.md#symbol-af418a4631dd1a68) a [`CurrentResponse`](../backend/garmin-ciq-prenos.md#symbol-48a0d638a3a4e080).

**Požadovaný assert contract:** Pole `CurrentStats` jsou přesně `tir`, `tar`, `tbr`, `below`, `window_h`, `avg`, `avg_window_h` a `count`; pole `CurrentResponse` zahrnují `low_threshold`, `high_threshold` a `stats`.

**Meze:** Docstring vyjmenovává šest klíčů čtených widgetem 1.2.0, komentář doplňuje `below` (v1.9); `count` je v množině bez vysvětlení. Zdroj widgetu se nečetl. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-86bfa13fa0e4559b"></a>
#### 29. Nová pole jsou volitelná

**ID:** `SYMBOL-86bfa13fa0e4559b` · **Funkce:** `650–663` · **Původní název:** `test_new_fields_are_optional_so_old_widgets_survive`

**Příprava:** Pole modelu [`CurrentResponse`](../backend/garmin-ciq-prenos.md#symbol-48a0d638a3a4e080) a jeho minimální instance.

**Požadovaný assert contract:** `low_threshold`, `high_threshold` a `stats` jsou mezi poli a nejsou povinná; minimální odpověď (jednotka, trend `flat`, šipka, čas serveru, `stale` `False`) má `stats` `None`.

**Meze:** Kontroluje model, ne endpoint. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

<a id="symbol-a73ff4ffd34a06af"></a>
#### 30. Statistiky se nestanou alarmem ani dávkou

**ID:** `SYMBOL-a73ff4ffd34a06af` · **Funkce:** `666–675` · **Původní název:** `test_statistics_never_become_an_alarm_or_a_dose`

**Příprava:** Zdroj modulu `cgm_window_stats`.

**Požadovaný assert contract:** Zdroj neobsahuje `notification_service`, `send_notification`, `suggest_bolus`, `calculate_bolus` ani `worst_case_per_source`.

**Meze:** Textová kontrola zdroje. Vazba: bez CALC karty (případ kontroluje text zdroje nebo tvar modelu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-garmin-current-stats-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_garmin_current_stats_2026_08.py` · **Umístění:** `1–675` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje doplnění obrazovky „Statistiky“ na hodinkách a tři nejdůležitější skupiny testů (fantomové hodnoty, shoda s reportem, `None` místo nuly); DB je in-memory SQLite. Importuje `json`, `os`, `pytest`, `pytest_asyncio`, `text`, `async_sessionmaker`, `create_async_engine`, `Base`, `GlucoseReading`, `routers.garmin_ciq` a služby `cgm_ingest_guard` jako `cgm_guard`, `cgm_window_stats` jako `cws` a `glucose_stats` jako `gs`. Nemá `pytestmark`.

<a id="symbol-26698ee56949dcce"></a>
#### `setup_schema`

**ID:** `SYMBOL-26698ee56949dcce` · **Umístění:** `59–61` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-e79cfd455966fab8"></a>
#### `_no_cache`

**ID:** `SYMBOL-e79cfd455966fab8` · **Umístění:** `65–70` · **Role:** pomocná definice

Automatická fixture (`autouse=True`): před testem i po něm zavolá [`clear_cache`](../backend/hodinkove-statistiky.md#symbol-2ceb9ce8ea79e932). Docstring: cache v `cgm_window_stats` je per proces. Jménem ji žádný případ nežádá.

<a id="symbol-aed073ddc30a47b1"></a>
#### `db`

**ID:** `SYMBOL-aed073ddc30a47b1` · **Umístění:** `74–107` · **Role:** pomocná definice

Asynchronní fixture (`pytest_asyncio.fixture`): in-memory SQLite s tabulkou `GlucoseReading` z ORM a ručně založenými `user_profiles` a `user_app_settings` (docstring: JSONB nejde v SQLite z modelu vyrobit, čtení přes ORM funguje); vydá session bez expirace po commitu, po testu ji zavře a engine uvolní. Jménem nebo přes `usefixtures` ji žádá 23 z 30 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 15, 16, 17, 18, 19, 22, 23, 25, 26, 27).

<a id="symbol-1e60f594ac079380"></a>
#### `_insert`

**ID:** `SYMBOL-1e60f594ac079380` · **Umístění:** `110–136` · **Role:** pomocná definice

Asynchronní; vstupy session, hodnoty a pojmenované `source` (`libre3`), `quality_flag`, `is_calibration`, `is_deleted`, `first_minutes_ago` (120), `step_min` (5) a `tag`. Přidá řadu `GlucoseReading` uživatele `USER` končící daný počet minut před `NOW` s daným krokem a klíčem idempotence ze značky, zdroje a pořadí; potvrdí commit. Podle výskytu jména ve zdroji ho používá 21 z 30 případů modulu (č. 1, 2, 3, 4, 5, 6, 8, 9, 10, 11, 13, 15, 16, 17, 18, 19, 22, 23, 25, 26, 27).

<a id="symbol-67ebd065588c28b1"></a>
#### `_stats`

**ID:** `SYMBOL-67ebd065588c28b1` · **Umístění:** `139–143` · **Role:** pomocná definice

Asynchronní; vstupy session, `tir_low` (3,9), `tir_high` (10,0) a další pojmenované argumenty. Zavolá [`compute_window_stats`](../backend/hodinkove-statistiky.md#symbol-68d06b410126d184) pro `USER` s `now=NOW` a `use_cache=False`. Podle výskytu jména ve zdroji ho používá 17 z 30 případů modulu (č. 1, 2, 3, 4, 5, 6, 8, 9, 10, 11, 12, 13, 15, 16, 17, 18, 19).

<a id="symbol-7a255ce174f1533e"></a>
#### `_no_iob`

**ID:** `SYMBOL-7a255ce174f1533e` · **Umístění:** `535–548` · **Role:** pomocná definice

Fixture s `monkeypatch` (bez `autouse`): nahradí [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) vnořenou [`_no_iob._fake`](#symbol-7f807c1649261f78) a [`_newest_dose_age_seconds`](../backend/garmin-ciq-prenos.md#symbol-be5dd12a86edaed6) vnořenou [`_no_iob._fake_age`](#symbol-3fd48495c4141219). Docstring: modul testuje statistiky, ne inzulinový ledger. Výpočet IOB se zde nehodnotí. Jménem nebo přes `usefixtures` ji žádají 3 z 30 případů modulu (č. 25, 26, 27).

<a id="symbol-7f807c1649261f78"></a>
#### `_no_iob._fake` (vnořená funkce)

**ID:** `SYMBOL-7f807c1649261f78` · **Umístění:** `541–542` · **Role:** pomocná definice · **Vlastník:** [`_no_iob`](#symbol-7a255ce174f1533e)

Vnořená asynchronní funkce; vrátí 1,5. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_no_iob`) na ř. 547.

<a id="symbol-3fd48495c4141219"></a>
#### `_no_iob._fake_age` (vnořená funkce)

**ID:** `SYMBOL-3fd48495c4141219` · **Umístění:** `544–545` · **Role:** pomocná definice · **Vlastník:** [`_no_iob`](#symbol-7a255ce174f1533e)

Vnořená asynchronní funkce; vrátí 600 (sekund). Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_no_iob`) na ř. 548.

<a id="symbol-f009c00478249c71"></a>
#### `_call_current`

**ID:** `SYMBOL-f009c00478249c71` · **Umístění:** `551–562` · **Role:** pomocná definice

Asynchronní; vstupy session a `monkeypatch`. Nahradí `garmin_ciq.datetime` vnořenou třídou [`_call_current._FixedDatetime`](#symbol-f92f165ddbc11788), sestaví [`DeviceContext`](../backend/garmin-ciq-prenos.md#symbol-0fde2dc53c4b877e) pro `USER` bez `jti` se syntetickým ID zařízení a zavolá [`get_current`](../backend/garmin-ciq-prenos.md#symbol-0bbc9c3f3044fbfe). Podle výskytu jména ve zdroji ho používají 3 z 30 případů modulu (č. 25, 26, 27).

<a id="symbol-f92f165ddbc11788"></a>
#### `_call_current._FixedDatetime` (vnořená třída)

**ID:** `SYMBOL-f92f165ddbc11788` · **Umístění:** `553–556` · **Role:** pomocná definice · **Vlastník:** [`_call_current`](#symbol-f009c00478249c71)

Vnořená třída helperu, podtřída `datetime`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_call_current`) na ř. 558.

<a id="symbol-9d20ede158639150"></a>
#### `_call_current._FixedDatetime.now` (metoda)

**ID:** `SYMBOL-9d20ede158639150` · **Umístění:** `555–556` · **Role:** pomocná definice · **Vlastník:** [`_call_current._FixedDatetime`](#symbol-f92f165ddbc11788)

Metoda třídy (`classmethod`); pro libovolné `tz` vrátí `NOW`.

## Modul 7: `test_garmin_daily_metrics_0078_2026_08.py`

**Zdroj:** `backend/tests/test_garmin_daily_metrics_0078_2026_08.py`

Serverový modul migrace 0078 a denního rollupu (srpen 2026) hlídá podle docstringu, aby se po nálezu B2 (klidový tep plněný jako `MIN(heart_rate)` a falešný sestupný trend v reportu, 27. 8. 2026) neopakovala chybná agregace u sedmi nových sloupců: kumulativní čítače maximem, respirace průměrem a minimem, SpO2 průměrem, minimem a počtem měření. Testuje text migrace `migrations/versions/0078_wearable_daily_metrics.py`, text zdroje [`aggregate_realtime_to_daily`](../backend/garmin-denni-souhrny.md#symbol-96847e258b5850e0), model [`GarminDailyData`](../backend/modely.md#symbol-b98563f55e3f1317) a konstanty `services.model_b_context`, ne živou databázi; běh nad PostgreSQL je podle docstringu v jiném modulu (`test_wearable_daily_rollup_db_2026_08.py`, nečteno). Konstanty `_BACKEND`, `_MIGRATION`, `_ROLLUP_SRC` (zdroj metody rollupu načtený při importu), `_ROLLUP_CODE` (zdroj od `sql = sa_text(` bez řádků komentářů; komentář vysvětluje, že komentáře záměrně citují starou chybu) a `NEW_COLUMNS` (sedm sloupců) nemají vlastní identitu. Modul přepisuje `setup_schema` prázdnou fixture [`setup_schema`](#symbol-e75a00040bbad334) a přes `os.environ.setdefault` nastaví testovací `DATABASE_URL`, `JWT_SECRET_KEY` a `ADMIN_PASSWORD` (jen když v prostředí chybí); hodnoty se neopisují. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-e65d808bcb2b4ece"></a>
#### 1. Migrace 0078 navazuje na 0077

**ID:** `SYMBOL-e65d808bcb2b4ece` · **Funkce:** `77–80` · **Původní název:** `test_migration_is_head_and_chains_to_0077`

**Příprava:** Text migrace 0078.

**Požadovaný assert contract:** Text obsahuje `revision = "0078"` a `down_revision = "0077"`.

**Meze:** Název tvrdí i to, že jde o poslední migraci; to test neověřuje. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-579ded821d1c981d"></a>
#### 2. Migrace je bezpečná na tabulce s daty

**ID:** `SYMBOL-579ded821d1c981d` · **Funkce:** `83–94` · **Původní název:** `test_migration_is_safe_on_a_table_with_data`

**Příprava:** Text migrace 0078.

**Požadovaný assert contract:** Text obsahuje `nullable=True` a `op.add_column` a neobsahuje `server_default=` ani `nullable=False`.

**Meze:** Textová kontrola celé migrace; docstring vysvětluje zámek a přepis řádků při `NOT NULL DEFAULT`. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-dafb2081d97ae0c4"></a>
#### 3. Migrace má downgrade

**ID:** `SYMBOL-dafb2081d97ae0c4` · **Funkce:** `97–104` · **Původní název:** `test_migration_has_a_downgrade_that_undoes_everything`

**Příprava:** Text migrace a jeho část od `def downgrade` do konce (ř. 99 je přebytečné přiřazení jednoho znaku, ř. 100 ho přepíše celou částí).

**Požadovaný assert contract:** Sloupce z `NEW_COLUMNS` jsou v textu migrace; část downgrade obsahuje `drop_column` a `drop_index`.

**Meze:** Název slibuje, že downgrade vrátí vše; sloupce se ale hledají v celém textu migrace, ne v části downgrade. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-2544faece02c1105"></a>
#### 4. Migrace u sloupců popisuje agregaci

**ID:** `SYMBOL-2544faece02c1105` · **Funkce:** `107–120` · **Původní název:** `test_migration_documents_why_each_aggregation`

**Příprava:** Text migrace 0078.

**Požadovaný assert contract:** Pro sloupce z `NEW_COLUMNS` obsahuje 900 znaků od prvního výskytu jména v uvozovkách slovo `MAXIMUM`, `MINIMUM`, `PRUMER` nebo `POCET`.

**Meze:** Okno 900 znaků může zasáhnout i popis sousedního sloupce; že se komentář propíše do `COMMENT ON COLUMN`, tvrdí komentář. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-b3ef0717cac6eee5"></a>
#### 5. Model má nový sloupec

**ID:** `SYMBOL-b3ef0717cac6eee5` · **Funkce:** `127–128` · **Dekorátor:** ř. 126 · **Původní název:** `test_model_has_the_new_column`

**Příprava:** Parametrizace `col` přes `NEW_COLUMNS`, tedy 7 instancí.

**Požadovaný assert contract:** Sloupec je v tabulce modelu [`GarminDailyData`](../backend/modely.md#symbol-b98563f55e3f1317).

**Meze:** Metadata modelu, ne databáze. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-faad281aa964fb67"></a>
#### 6. Jména sloupců prozrazují agregaci

**ID:** `SYMBOL-faad281aa964fb67` · **Funkce:** `131–136` · **Původní název:** `test_column_names_reveal_their_aggregation`

**Příprava:** Tabulka modelu [`GarminDailyData`](../backend/modely.md#symbol-b98563f55e3f1317).

**Požadovaný assert contract:** `avg_respiration_rate`, `min_respiration_rate` a `min_spo2` jsou sloupce modelu.

**Meze:** Kontroluje tři ze sedmi sloupců. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-e74a4342d45851cf"></a>
#### 7. Minimum tepu se nevrátí jako klidový tep

**ID:** `SYMBOL-e74a4342d45851cf` · **Funkce:** `142–149` · **Původní název:** `test_min_heart_rate_never_returns_as_resting_hr`

**Příprava:** `_ROLLUP_CODE` a `_ROLLUP_SRC`.

**Požadovaný assert contract:** `_ROLLUP_CODE` neobsahuje `MIN(heart_rate)` ani `MIN(hr` a obsahuje `metric = 'resting_heart_rate'`; celý `_ROLLUP_SRC` `MIN(heart_rate)` obsahuje (komentář o chybě má podle komentáře zůstat).

**Meze:** Textová kontrola. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-4dec4994255e72e5"></a>
#### 8. Kumulativní čítače se agregují maximem

**ID:** `SYMBOL-4dec4994255e72e5` · **Funkce:** `154–157` · **Dekorátor:** ř. 152–153 · **Původní název:** `test_cumulative_counters_use_max`

**Příprava:** Parametrizace `metric`: `calories`, `floors`, `active_minutes` a `distance`, tedy 4 instance. Text zdroje rollupu `_ROLLUP_SRC`.

**Požadovaný assert contract:** Zdroj obsahuje výraz `MAX(value) FILTER (WHERE metric = …)` pro danou metriku a neobsahuje odpovídající `AVG(value) FILTER`.

**Meze:** Textová kontrola. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-4146483ea6ee49e8"></a>
#### 9. Respirace průměrem a minimem, nikdy maximem

**ID:** `SYMBOL-4146483ea6ee49e8` · **Funkce:** `160–165` · **Původní název:** `test_respiration_uses_average_and_minimum_but_never_max`

**Příprava:** Text zdroje rollupu `_ROLLUP_SRC`.

**Požadovaný assert contract:** Zdroj obsahuje `AVG(value) FILTER` a `MIN(value) FILTER` pro `respiration` a neobsahuje `MAX(value) FILTER` pro ni.

**Meze:** Docstring: maximum by měřilo chování, ne stav. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-a533d3020535c357"></a>
#### 10. SpO2 ukládá průměr, minimum a počet měření

**ID:** `SYMBOL-a533d3020535c357` · **Funkce:** `168–178` · **Původní název:** `test_spo2_stores_average_minimum_and_measurement_count`

**Příprava:** Text zdroje rollupu `_ROLLUP_SRC`.

**Požadovaný assert contract:** Zdroj obsahuje `AVG(value) FILTER`, `MIN(value) FILTER` a `COUNT(*) FILTER` pro `spo2` a výraz `NULLIF(COUNT(*) FILTER (WHERE metric = 'spo2'), 0)` a neobsahuje `MAX(value) FILTER` pro `spo2`.

**Meze:** Že Venu Sq 2 měří SpO2 jen občas, tvrdí docstring. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-036cf07a0c74659f"></a>
#### 11. Historie je chráněná přes COALESCE

**ID:** `SYMBOL-036cf07a0c74659f` · **Funkce:** `181–188` · **Původní název:** `test_history_is_protected_by_coalesce`

**Příprava:** Text zdroje rollupu `_ROLLUP_SRC`.

**Požadovaný assert contract:** Pro `resting_heart_rate`, `steps`, `avg_spo2`, `calories`, `floors_climbed` a `avg_respiration_rate` obsahuje zdroj přiřazení ve tvaru `sloupec = COALESCE(EXCLUDED.sloupec, garmin_daily_data.sloupec)`.

**Meze:** Kontroluje šest vyjmenovaných sloupců, ne všechny sloupce rollupu. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-682193d7c39fbdb2"></a>
#### 12. Dny jen s CIQ se neztratí

**ID:** `SYMBOL-682193d7c39fbdb2` · **Funkce:** `191–196` · **Původní název:** `test_ciq_only_days_are_not_lost`

**Příprava:** Text zdroje rollupu `_ROLLUP_SRC`.

**Požadovaný assert contract:** Zdroj obsahuje `FULL OUTER JOIN` a `COALESCE(r.d, c.d)`.

**Meze:** Textová kontrola. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-2a03edded9efb90d"></a>
#### 13. Inkrementální watermark sleduje obě ingest tabulky

**ID:** `SYMBOL-2a03edded9efb90d` · **Funkce:** `199–205` · **Původní název:** `test_incremental_watermark_looks_at_both_ingest_tables`

**Příprava:** Text zdroje rollupu `_ROLLUP_SRC`. Zdroj [`_max_ingest_created_at`](../backend/garmin-denni-souhrny.md#symbol-79e5a4f7fb803493).

**Požadovaný assert contract:** Zdroj rollupu obsahuje `UNION ALL` a `garmin_ciq_samples`; zdroj `_max_ingest_created_at` obsahuje `garmin_realtime_readings` i `garmin_ciq_samples`.

**Meze:** Textová kontrola. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-68bafa6ce456a49b"></a>
#### 14. Nový index podporuje inkrementální sken

**ID:** `SYMBOL-68bafa6ce456a49b` · **Funkce:** `208–213` · **Původní název:** `test_new_index_backs_the_incremental_scan`

**Příprava:** Text migrace 0078.

**Požadovaný assert contract:** Text obsahuje `ix_garmin_ciq_samples_user_created` a `"user_id", "created_at"`.

**Meze:** Textová kontrola. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-aeaedaa07fa656cd"></a>
#### 15. Každá přijatá metrika má denní cíl nebo se zrcadlí

**ID:** `SYMBOL-aeaedaa07fa656cd` · **Funkce:** `219–236` · **Původní název:** `test_every_accepted_metric_has_a_daily_home_or_is_mirrored`

**Příprava:** `BATCH_METRICS` a `_MIRROR_COLUMNS` z routeru a text zdroje rollupu `_ROLLUP_SRC`.

**Požadovaný assert contract:** Žádná metrika z `BATCH_METRICS` není zároveň mimo `_MIRROR_COLUMNS` a bez výrazu `metric = …` ve zdroji rollupu.

**Meze:** Že se zrcadlené metriky do denní tabulky opravdu dostanou, se zde neověřuje; obsah seznamů se nečetl. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-b9cb407529b50845"></a>
#### 16. Metriky, které hodinky neposílají, se nedopočítávají

**ID:** `SYMBOL-b9cb407529b50845` · **Funkce:** `239–247` · **Původní název:** `test_metrics_the_watch_does_not_send_are_documented_not_faked`

**Příprava:** Text migrace 0078. Text zdroje rollupu `_ROLLUP_SRC`.

**Požadovaný assert contract:** Text migrace obsahuje `NEPOSILA` nebo `NEPOSÍLÁ`; zdroj rollupu obsahuje `MAX(value) FILTER (WHERE metric = 'active_minutes')` a 300 znaků před prvním `AS active_minutes` neobsahuje `steps`.

**Meze:** Docstring jmenuje `active_minutes` i `distance`; kód ověřuje původ jen u `active_minutes`. Vazba: bez CALC karty (případ kontroluje text migrace, SQL rollupu nebo model; přijatá reference denních souhrnů CALC ID nemá).

<a id="symbol-2288334882b44ada"></a>
#### 17. Kontext modelu čte syrové vzorky CIQ

**ID:** `SYMBOL-2288334882b44ada` · **Funkce:** `253–258` · **Původní název:** `test_model_context_reads_raw_ciq_samples`

**Příprava:** Konstanty `services.model_b_context`.

**Požadovaný assert contract:** `model_b_garmin_ciq_samples.csv` je v `REALTIME_CONTEXT_FILES` a `respiration_last_brpm` i `spo2_min_12h_pct` jsou v `CONTEXT_FEATURE_NAMES`.

**Meze:** Modul `model_b_context` se zde nečetl. Vazba: bez CALC karty (případ kontroluje konstanty kontextu modelu, ne výpočet).

<a id="symbol-d034a928ebaae31b"></a>
#### 18. Kontext modelu nezapočítá zrcadlené metriky dvakrát

**ID:** `SYMBOL-d034a928ebaae31b` · **Funkce:** `261–268` · **Původní název:** `test_model_context_never_double_counts_mirrored_metrics`

**Příprava:** Konstanty `services.model_b_context` a `_MIRROR_COLUMNS` routeru.

**Požadovaný assert contract:** `CIQ_MIRRORED_METRICS` je stejná množina jako `_MIRROR_COLUMNS` a průnik `CIQ_MIRRORED_METRICS` s `CIQ_EXCLUSIVE_METRICS` je prázdný.

**Meze:** Docstring: zrcadlené metriky jsou v obou exportech. Vazba: bez CALC karty (případ kontroluje konstanty kontextu modelu, ne výpočet).

<a id="symbol-6da84afda0e8093c"></a>
#### 19. Verze kontraktu kontextu se zvýšila

**ID:** `SYMBOL-6da84afda0e8093c` · **Funkce:** `271–277` · **Původní název:** `test_model_context_contract_version_bumped`

**Příprava:** Konstanta `CONTEXT_CONTRACT_VERSION`.

**Požadovaný assert contract:** Hodnota se nerovná `model-b-context-v2-physical-time-reconstruction`.

**Meze:** Kontroluje jen rozdíl od jedné starší hodnoty. Vazba: bez CALC karty (případ kontroluje konstanty kontextu modelu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-garmin-daily-metrics-0078-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_garmin_daily_metrics_0078_2026_08.py` · **Umístění:** `1–277` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring („agregace je rozhodnutí, ne detail“) popisuje nález B2 a pravidla agregace nových sloupců a uvádí běh bez PostgreSQL. Importuje `inspect`, `os`, `re`, `Path`, `pytest`, [`GarminDailyData`](../backend/modely.md#symbol-b98563f55e3f1317) a `services.garmin_service` jako `gs`. Nemá `pytestmark`.

<a id="symbol-e75a00040bbad334"></a>
#### `setup_schema`

**ID:** `SYMBOL-e75a00040bbad334` · **Umístění:** `44–46` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

## Modul 8: `test_garmin_odmitnute_vzorky_dohled_2026_09_24.py`

**Zdroj:** `backend/tests/test_garmin_odmitnute_vzorky_dohled_2026_09_24.py`

Serverový modul GB-CIQ-REJECTED (24. 9. 2026) hlídá, že dohled vidí, co server z hodinek odmítl: počítadlo `services.garmin_ciq_reject_stats` ([`record`](../backend/garmin-dohledove-metriky.md#symbol-6889184c4137cc56), [`snapshot`](../backend/garmin-dohledove-metriky.md#symbol-56c0e55c531b336e), [`reset`](../backend/garmin-dohledove-metriky.md#symbol-6a4e48111dc95147)) se stavy neznámý, ok a odmítající, rozpad podle důvodu a jmen neznámých metrik se stropem a ořezem, zápis z routeru [`receive_batch`](../backend/garmin-ciq-prenos.md#symbol-2a63998ca4b24d7e) a doplňkové pole `rejected` v řádku `garmin` sondy [`_ingest_freshness`](../dohled/server-system.md#symbol-d0bbc1f0b4137913). Automatická fixture [`_cisty_stav`](#symbol-1d275324acb86e0f) před testem resetuje počítadlo na `NOW` (24. 9. 2026 08:00 UTC) a po testu znovu. Případy endpointu používají fixture `db`, `_sqlite_dialect` a `setup_schema` a helper `_post_batch` importované z `tests.test_garmin_widget_v2_2026_08` (přijatá reference ani testová stránka toho modulu zatím není a modul se v tomto balíku nečetl); `_sqlite_dialect` se žádá přes `usefixtures`. Sonda běží nad falešnou session [`_ProbeDb`](#symbol-21ba08a59ac0a7cd) přes [`_run_probe`](#symbol-3ee09163101b8ced). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy 11–13 (endpoint) jsou asynchronní bez dekorátoru `asyncio` a spoléhají na `asyncio_mode = auto`; ostatní jsou synchronní.

### Dohledatelné test cases

<a id="symbol-79b166d3d8b12657"></a>
#### 1. Před první dávkou je stav neznámý, ne ok

**ID:** `SYMBOL-79b166d3d8b12657` · **Funkce:** `61–66` · **Původní název:** `test_pred_prvni_davkou_je_unknown_ne_ok`

**Příprava:** Počítadlo po resetu z [`_cisty_stav`](#symbol-1d275324acb86e0f).

**Požadovaný assert contract:** Snímek [`snapshot`](../backend/garmin-dohledove-metriky.md#symbol-56c0e55c531b336e) v `NOW` má stav `rs.STATE_UNKNOWN`, `batches` i `total` 0, `since` jako ISO čas `NOW` a `last_batch_at` i `last_rejected_at` `None`.

**Meze:** Paměť procesu, ne databáze. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-4b9328f54cbc71a5"></a>
#### 2. Tři stavy mají různé hodnoty

**ID:** `SYMBOL-4b9328f54cbc71a5` · **Funkce:** `69–70` · **Původní název:** `test_tri_stavy_maji_ruzne_hodnoty`

**Příprava:** Konstanty `STATE_OK`, `STATE_REJECTING` a `STATE_UNKNOWN`.

**Požadovaný assert contract:** Jsou to tři různé hodnoty.

**Meze:** Konkrétní hodnoty se nečetly. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-841ee980b771cf91"></a>
#### 3. Dávka bez zahození je ok

**ID:** `SYMBOL-841ee980b771cf91` · **Funkce:** `75–81` · **Původní název:** `test_davka_bez_zahozeni_je_ok`

**Příprava:** [`record`](../backend/garmin-dohledove-metriky.md#symbol-6889184c4137cc56) s prázdným rozpadem v `NOW`.

**Požadovaný assert contract:** Stav `STATE_OK`, `batches` 1, `total` 0, `last_batch_at` ISO čas `NOW` a `last_rejected_at` `None`.

**Meze:** Jedna dávka. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-f6b5b25ee0b946bd"></a>
#### 4. Zahození dá stav odmítající s počty a jmény

**ID:** `SYMBOL-f6b5b25ee0b946bd` · **Funkce:** `84–99` · **Původní název:** `test_zahozeni_je_rejecting_a_rika_kolik_a_ceho`

**Příprava:** Prázdná dávka v `NOW`; v `NOW` + 1 min `unknown_metric` 3 a `out_of_range` 1 se jmény `hrv` 2 a `vo2max` 1; v `NOW` + 2 min `unknown_metric` 2 se jménem `hrv` 2; snímek v `NOW` + 3 min.

**Požadovaný assert contract:** Stav `STATE_REJECTING`, `batches` 3, `total` 6, `by_reason` (`out_of_range` 1, `unknown_metric` 5), `unknown_metrics` (`hrv` 4, `vo2max` 1) v pořadí od nejčastějšího a `last_rejected_at` ISO čas `NOW` + 2 min.

**Meze:** Komentář: bez jmen by dohled neřekl, co se odmítá. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-8f67ecbd25ebf264"></a>
#### 5. Nesmyslné počty se ignorují

**ID:** `SYMBOL-8f67ecbd25ebf264` · **Funkce:** `102–105` · **Původní název:** `test_nesmyslne_pocty_se_ignoruji`

**Příprava:** Záznam s důvody o počtech 0, −2 a řetězci `x`.

**Požadovaný assert contract:** Stav `STATE_OK` a `by_reason` je prázdný.

**Meze:** Jedna kombinace vadných počtů. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-f2982a6471b00b75"></a>
#### 6. Duplicita v dávce je vidět, ale nebarví

**ID:** `SYMBOL-f2982a6471b00b75` · **Funkce:** `110–116` · **Původní název:** `test_dup_in_batch_je_videt_ale_nebarvi`

**Příprava:** Záznam `activity_dup_in_batch` 2.

**Požadovaný assert contract:** `by_reason` obsahuje jen `activity_dup_in_batch` 2, `total` je 0, stav `STATE_OK` a `last_rejected_at` `None`.

**Meze:** Docstring: deduplikace není ztráta. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-c8ef2d395546f174"></a>
#### 7. Informativní důvody jsou jen deduplikace

**ID:** `SYMBOL-c8ef2d395546f174` · **Funkce:** `119–121` · **Původní název:** `test_informativni_duvody_jsou_jen_dedup`

**Příprava:** Konstanta `rs.INFORMATIONAL_REASONS`.

**Požadovaný assert contract:** Množina je přesně `activity_dup_in_batch`.

**Meze:** Komentář: skutečná ztráta přidaná sem by přestala barvit dohled. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-f9150223e53863b9"></a>
#### 8. Strop na jména neznámých metrik

**ID:** `SYMBOL-f9150223e53863b9` · **Funkce:** `126–135` · **Původní název:** `test_strop_na_jmena_neznamych_metrik`

**Příprava:** `unknown_metric` o 10 větší než `MAX_UNKNOWN_NAMES` se stejným počtem různých jmen `m0`, `m1`, …; pak ještě jeden záznam `m0`.

**Požadovaný assert contract:** Snímek má `MAX_UNKNOWN_NAMES` + 1 jmen a `_other` je 10; po dalším záznamu má `m0` hodnotu 2.

**Meze:** Hodnota stropu se nečetla. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-0e3e67a5d8cd4cba"></a>
#### 9. Jméno se ořízne a jiný typ než řetězec přežije

**ID:** `SYMBOL-0e3e67a5d8cd4cba` · **Funkce:** `138–142` · **Původní název:** `test_jmeno_se_orizne_a_nestringy_prezije`

**Příprava:** Jména: 200 znaků `x` a číslo 42.

**Požadovaný assert contract:** Žádné jméno není delší než `MAX_NAME_LEN` a mezi jmény je řetězec `42`.

**Meze:** Hodnota `MAX_NAME_LEN` se nečetla. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-81c5f1b3dfa3f695"></a>
#### 10. Rozbor dávky a záznam dají jméno neznámé metriky

**ID:** `SYMBOL-81c5f1b3dfa3f695` · **Funkce:** `147–167` · **Původní název:** `test_parse_batch_metrics_a_record_daji_jmeno_nezname_metriky`

**Příprava:** Metriky: tep (1 vzorek), neznámé `hrv` (2 vzorky) a `steps` jako číslo 12 (vadný tvar); [`parse_batch_metrics`](../backend/garmin-ciq-prenos.md#symbol-577b16d40838a9cf) s oknem 48 h zpět a 5 min dopředu od `NOW`; jména neznámých metrik spočte test sám (docstring: stejným výrazem jako router).

**Požadovaný assert contract:** Rozbor vrátí neprázdná data a `rejected` (`unknown_metric` 2, `malformed` 1); spočtená jména jsou `hrv` 2; po záznamu je stav `STATE_REJECTING`, jména `hrv` 2 a `by_reason` (`malformed` 1, `unknown_metric` 2).

**Meze:** Že router počítá jména stejně, tvrdí docstring; kód routeru se zde nečetl. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-46a2967b8dc7a6d6"></a>
#### 11. Endpoint naplní počítadlo i jménem neznámé metriky

**ID:** `SYMBOL-46a2967b8dc7a6d6` · **Funkce:** `171–184` · **Dekorátor:** ř. 170 · **Původní název:** `test_endpoint_naplni_pocitadlo_i_jmenem_nezname_metriky`

**Příprava:** `usefixtures` s importovanou `_sqlite_dialect` a importovaná fixture `db`; importovaný `_post_batch` s tepem a dvěma vzorky `hrv` v čase `W2_NOW` importovaného modulu.

**Požadovaný assert contract:** `accepted` 1 a `rejected` (`unknown_metric` 2); snímek: stav `STATE_REJECTING`, `batches` 1, `by_reason` (`unknown_metric` 2) a jména `hrv` 2.

**Meze:** Fixture a helper jsou z nepřečteného modulu `test_garmin_widget_v2_2026_08.py`. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-9189a4fe074491ba"></a>
#### 12. Endpoint bez zahození dá ok

**ID:** `SYMBOL-9189a4fe074491ba` · **Funkce:** `188–191` · **Dekorátor:** ř. 187 · **Původní název:** `test_endpoint_bez_zahozeni_je_ok`

**Příprava:** `usefixtures` s importovanou `_sqlite_dialect` a importovaná fixture `db`; dávka jen s tepem.

**Požadovaný assert contract:** Stav snímku je `STATE_OK`.

**Meze:** Fixture a helper jsou z nepřečteného modulu. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-4bc70a6ce138ff2a"></a>
#### 13. Pád počítadla neshodí dávku

**ID:** `SYMBOL-4bc70a6ce138ff2a` · **Funkce:** `195–204` · **Dekorátor:** ř. 194 · **Původní název:** `test_pad_pocitadla_neshodi_davku`

**Příprava:** `usefixtures` s importovanou `_sqlite_dialect` a importovaná fixture `db`; `garmin_ciq._reject_stats.record` nahradí vnořená [`test_pad_pocitadla_neshodi_davku.boom`](#symbol-2ad1b4f733bc7602) (vyhodí `RuntimeError`); dávka jen s tepem.

**Požadovaný assert contract:** `accepted` je 1.

**Meze:** Docstring: hodinky by neúspěšnou dávku opakovaly donekonečna. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-4f107c2f9c6a1f83"></a>
#### 14. Sonda posílá `rejected` a nemění stav řádku

**ID:** `SYMBOL-4f107c2f9c6a1f83` · **Funkce:** `248–257` · **Původní název:** `test_sonda_posila_rejected_a_nemeni_stav_radku`

**Příprava:** Záznam `unknown_metric` 4 se jménem `hrv`; [`_run_probe`](#symbol-3ee09163101b8ced) s kroky a tepem 2 min starými.

**Požadovaný assert contract:** Řádek `garmin` má stav `ok`; `rejected` má stav `STATE_REJECTING`, jména `hrv` 4 a `total` 4; řádek `oura` nemá `rejected`.

**Meze:** Komentář: odmítání nesmí barvit řádek (alarmová cesta). Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md), [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-45bb917a1f06cd2c"></a>
#### 15. Sonda před první dávkou říká nevíme

**ID:** `SYMBOL-45bb917a1f06cd2c` · **Funkce:** `260–262` · **Původní název:** `test_sonda_pred_prvni_davkou_rika_nevime`

**Příprava:** [`_run_probe`](#symbol-3ee09163101b8ced) s kroky 2 min starými.

**Požadovaný assert contract:** Stav `rejected` řádku `garmin` je `STATE_UNKNOWN`.

**Meze:** Jedna kombinace. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md), [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-9245efb5669fa25f"></a>
#### 16. Sonda přežije pád počítadla

**ID:** `SYMBOL-9245efb5669fa25f` · **Funkce:** `265–271` · **Původní název:** `test_sonda_prezije_pad_pocitadla`

**Příprava:** `rs.snapshot` nahradí vnořená [`test_sonda_prezije_pad_pocitadla.boom`](#symbol-fc2da33c707c3b62) (vyhodí `RuntimeError`); [`_run_probe`](#symbol-3ee09163101b8ced) s kroky 2 min starými.

**Požadovaný assert contract:** Řádek `garmin` má stav `ok` a `rejected` `None`.

**Meze:** Jedna kombinace. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md), [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-11fc3a5fbd8ac1c7"></a>
#### 17. Snímek jde serializovat do JSON

**ID:** `SYMBOL-11fc3a5fbd8ac1c7` · **Funkce:** `274–277` · **Původní název:** `test_snapshot_je_json_serializovatelny`

**Příprava:** Záznam `unknown_metric` 1 se jménem `hrv`.

**Požadovaný assert contract:** `json.dumps` snímku v `NOW` nevyhodí výjimku.

**Meze:** Bez aserce; případ selže jen výjimkou. Vazba: [CALC-GARMIN-REJECT-COUNTER](../../technika/garmin-dohledove-metriky.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-garmin-odmitnute-vzorky-dohled-2026-09-24"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_garmin_odmitnute_vzorky_dohled_2026_09_24.py` · **Umístění:** `1–277` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje tiché zahazování neznámých metrik a vadných vzorků v `POST /garmin-ciq/batch` a šest zamčených bodů. Importuje `asyncio`, `pytest`, `services.garmin_ciq_reject_stats` jako `rs` a z `tests.test_garmin_widget_v2_2026_08` `NOW` jako `W2_NOW`, `_post_batch`, `_sqlite_dialect`, `db` a `setup_schema` (komentář: včetně přepisu `setup_schema`, bez kterého by conftest sahal na PostgreSQL). Konstanta `NOW` nemá vlastní identitu. Nemá `pytestmark`.

<a id="symbol-1d275324acb86e0f"></a>
#### `_cisty_stav`

**ID:** `SYMBOL-1d275324acb86e0f` · **Umístění:** `53–56` · **Role:** pomocná definice

Automatická fixture (`autouse=True`): zavolá [`reset`](../backend/garmin-dohledove-metriky.md#symbol-6a4e48111dc95147) s `NOW`, předá řízení a po testu zavolá `reset()` bez argumentu. Jménem ji žádný případ nežádá.

<a id="symbol-465b946972a36264"></a>
#### `_Result`

**ID:** `SYMBOL-465b946972a36264` · **Umístění:** `209–217` · **Role:** pomocná definice

Třída falešného výsledku se skalárem a řádky. Podle výskytu jména ve zdroji ho žádný ze 17 případů modulu nevolá přímo; používá ho helper [`_ProbeDb`](#symbol-21ba08a59ac0a7cd).

<a id="symbol-59149acdfe3b0514"></a>
#### `_Result.__init__` (metoda)

**ID:** `SYMBOL-59149acdfe3b0514` · **Umístění:** `210–211` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-465b946972a36264)

Uloží skalár a řádky (výchozí `None` a prázdný seznam).

<a id="symbol-e631c6f3010db33a"></a>
#### `_Result.scalar` (metoda)

**ID:** `SYMBOL-e631c6f3010db33a` · **Umístění:** `213–214` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-465b946972a36264)

Vrátí skalár.

<a id="symbol-f22969084fdbbf89"></a>
#### `_Result.all` (metoda)

**ID:** `SYMBOL-f22969084fdbbf89` · **Umístění:** `216–217` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-465b946972a36264)

Vrátí řádky.

<a id="symbol-21ba08a59ac0a7cd"></a>
#### `_ProbeDb`

**ID:** `SYMBOL-21ba08a59ac0a7cd` · **Umístění:** `220–228` · **Role:** pomocná definice

Třída falešné session pro sondu; v těle třídy importuje `asynccontextmanager`. Podle výskytu jména ve zdroji ho žádný ze 17 případů modulu nevolá přímo; používá ho helper [`_run_probe`](#symbol-3ee09163101b8ced).

<a id="symbol-8654654b58e21266"></a>
#### `_ProbeDb.begin_nested` (metoda)

**ID:** `SYMBOL-8654654b58e21266` · **Umístění:** `224–225` · **Role:** pomocná definice · **Vlastník:** [`_ProbeDb`](#symbol-21ba08a59ac0a7cd)

Asynchronní kontextový správce, který jen předá řízení.

<a id="symbol-d8ae8037f3ea6411"></a>
#### `_ProbeDb.execute` (metoda)

**ID:** `SYMBOL-d8ae8037f3ea6411` · **Umístění:** `227–228` · **Role:** pomocná definice · **Vlastník:** [`_ProbeDb`](#symbol-21ba08a59ac0a7cd)

Asynchronní; pro libovolný dotaz vrátí prázdný [`_Result`](#symbol-465b946972a36264).

<a id="symbol-3ee09163101b8ced"></a>
#### `_run_probe`

**ID:** `SYMBOL-3ee09163101b8ced` · **Umístění:** `231–245` · **Role:** pomocná definice

Vstupy: `monkeypatch` a pojmenované `by_metric` a `configured` (výchozí `True`). Importuje `admin_dashboard_service` a `garmin_metric_freshness`, nahradí [`last_by_metric`](../backend/garmin-dohledove-metriky.md#symbol-cf420433851ab307) vnořenou [`_run_probe.fake_last`](#symbol-f3085cdc2b7c4b9d), [`_wearable_configured`](../dohled/server-system.md#symbol-a18c9ea48ff4bd33) vnořenou [`_run_probe.fake_configured`](#symbol-3d349402b07cf4b9) a `_utcnow` lambdou vracející `NOW`; spustí [`_ingest_freshness`](../dohled/server-system.md#symbol-d0bbc1f0b4137913) nad [`_ProbeDb`](#symbol-21ba08a59ac0a7cd) a vrátí řádky jako slovník podle klíče. Podle výskytu jména ve zdroji ho používají 3 ze 17 případů modulu (č. 14, 15, 16).

<a id="symbol-f3085cdc2b7c4b9d"></a>
#### `_run_probe.fake_last` (vnořená funkce)

**ID:** `SYMBOL-f3085cdc2b7c4b9d` · **Umístění:** `235–236` · **Role:** pomocná definice · **Vlastník:** [`_run_probe`](#symbol-3ee09163101b8ced)

Vnořená asynchronní funkce: pro metriky z `METRIC_KIND` vrátí čas z `by_metric` (chybějící `None`). Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_run_probe`) na ř. 241.

<a id="symbol-3d349402b07cf4b9"></a>
#### `_run_probe.fake_configured` (vnořená funkce)

**ID:** `SYMBOL-3d349402b07cf4b9` · **Umístění:** `238–239` · **Role:** pomocná definice · **Vlastník:** [`_run_probe`](#symbol-3ee09163101b8ced)

Vnořená asynchronní funkce: vrátí slovník s klíčem `garmin` a hodnotou `configured`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_run_probe`) na ř. 242.

<a id="symbol-2ad1b4f733bc7602"></a>
#### `test_pad_pocitadla_neshodi_davku.boom` (vnořená funkce)

**ID:** `SYMBOL-2ad1b4f733bc7602` · **Umístění:** `198–199` · **Role:** pomocná definice · **Vlastník:** [případ 8.13 `test_pad_pocitadla_neshodi_davku`](#symbol-4bc70a6ce138ff2a)

Vnořená synchronní funkce: pro libovolné argumenty vyhodí `RuntimeError`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 13) na ř. 201.

<a id="symbol-fc2da33c707c3b62"></a>
#### `test_sonda_prezije_pad_pocitadla.boom` (vnořená funkce)

**ID:** `SYMBOL-fc2da33c707c3b62` · **Umístění:** `266–267` · **Role:** pomocná definice · **Vlastník:** [případ 8.16 `test_sonda_prezije_pad_pocitadla`](#symbol-9245efb5669fa25f)

Vnořená synchronní funkce s argumentem `now`: vyhodí `RuntimeError`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 16) na ř. 268.

## Modul 9: `test_garmin_pair_reverse_2026_08.py`

**Zdroj:** `backend/tests/test_garmin_pair_reverse_2026_08.py`

Serverový modul otočeného párování Garminu (migrace 0077, srpen 2026) hlídá cestu, kdy hodinky vydají kód ([`pair_init`](../backend/garmin-parovani.md#symbol-de2c9f837e34f330)), aplikace ho jen přečte ([`pair_lookup`](../backend/garmin-parovani.md#symbol-3330920373d5e829)), uživatel potvrdí ([`pair_confirm`](../backend/garmin-parovani.md#symbol-5ed6addfc078c14f)) a hodinky si vyzvednou device token ([`pair_poll`](../backend/garmin-parovani.md#symbol-f14ccd3b2821019d)). Docstring vyjmenovává osm invariantů: shoda `device_id` při vyzvednutí, jednorázovost, jedna chybová hláška, žádný kód v čitelné podobě v DB, TTL 5 min, rate limity v endpointech, lookup bez zápisu a nutnost lookupu před potvrzením. Další oddíly hlídají křížení se starou cestou ([`pair_device`](../backend/garmin-parovani.md#symbol-b9ae1ae276870619), [`create_code`](../backend/garmin-parovani.md#symbol-32d454e92bea25c2), [`consume_code`](../backend/garmin-parovani.md#symbol-3b742a38569bf592)), odvolání předchozího tokenu při přepárování, odpárování ([`unpair_device`](../backend/garmin-ciq-prenos.md#symbol-257f0cf96d745297)) a kolizi hashe kódu. Endpointy se volají přímo jako funkce nad in-memory SQLite z vlastní fixture [`db`](#symbol-1eb851c45cd0728b); majitele hodinek zakládá fixture [`user`](#symbol-385188db8e96ffd0). Automatická fixture [`_limiter_off`](#symbol-ae51f7ecbf533f87) vypíná rate limiter a vyprazdňuje kbelíky, [`_limiter_on`](#symbol-69afd99db4076b8b) ho pro testy limitů zapíná. Průběh v aplikaci skládají [`_lookup`](#symbol-e6cd11de5c0c0451), [`_confirm`](#symbol-ac6b755f1e221c38) a [`_pair_in_app`](#symbol-5ece1316eec8b48e), celé párování [`_pair_watch`](#symbol-836c49300f5a623b), prošlé okno simuluje [`_expire`](#symbol-10468fa879d96aca). Modul přepisuje `setup_schema` prázdnou fixture [`setup_schema`](#symbol-cd7bd5609576a7e4) a přes `os.environ.setdefault` nastaví testovací `DATABASE_URL`, `JWT_SECRET_KEY` a `ADMIN_PASSWORD` (jen když v prostředí chybí); hodnoty se neopisují. E-maily účtů a IP adresy klientů ze zdroje se také neopisují. Konstanty `WATCH` a `OTHER_WATCH` (syntetická ID dvojích hodinek) nemají vlastní identitu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Případy 13, 23, 33–41 a 51 jsou synchronní. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-f4101a2e8ca65060"></a>
#### 1. Celá otočená cesta od kódu na displeji po device token

**ID:** `SYMBOL-f4101a2e8ca65060` · **Funkce:** `224–270` · **Původní název:** `test_full_happy_path_init_claim_poll_token`

**Příprava:** [`pair_init`](../backend/garmin-parovani.md#symbol-de2c9f837e34f330) pro `WATCH` (model `venusq2`), pak [`_lookup`](#symbol-e6cd11de5c0c0451) a [`_confirm`](#symbol-ac6b755f1e221c38) uživatelem z [`user`](#symbol-385188db8e96ffd0) a nakonec [`pair_poll`](../backend/garmin-parovani.md#symbol-f14ccd3b2821019d).

**Požadovaný assert contract:** Init: `expires_in_seconds` 300 a kód s pomlčkou; lookup: model `venusq2` a zbývající platnost větší než 0 a nejvýš 300 s; confirm: model `venusq2`; poll: stav odpovědi není 202, `device_token` je neprázdný, `expires_in_days` 365 a `user_hint` je maskovaný e-mail, který neobsahuje lokální část adresy uživatele (hodnoty se neopisují). V [`DeviceToken`](../backend/modely.md#symbol-dee6c78fa7aa55dd) je token uživatele pro `WATCH` s modelem `venusq2` a v [`GarminPairCode`](../backend/modely.md#symbol-da49ca6d954bc636) nezůstal žádný řádek.

**Meze:** Název nese starší krok „claim“, dnes jde o lookup a confirm. Komentář: `user_hint` chodí bez autentizace. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-c0f768cbf5769514"></a>
#### 2. Řádek z init nemá uživatele, dokud aplikace nepotvrdí

**ID:** `SYMBOL-c0f768cbf5769514` · **Funkce:** `273–286` · **Původní název:** `test_init_row_has_no_user_until_the_app_confirms`

**Příprava:** Init pro `WATCH` (model `venusq2`).

**Požadovaný assert contract:** Řádek kódu má `user_id` a `claimed_at` `None` a `device_id` `WATCH`.

**Meze:** Docstring: kvůli tomu byl sloupec v migraci 0077 povolen jako NULL. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-64314d76e537a867"></a>
#### 3. Lookup vrací model hodinek k ověření uživatelem

**ID:** `SYMBOL-64314d76e537a867` · **Funkce:** `289–310` · **Původní název:** `test_lookup_returns_device_model_for_the_user_to_verify`

**Příprava:** Init pro `OTHER_WATCH` s modelem `fenix7`; lookup a confirm uživatelem.

**Požadovaný assert contract:** Lookup i confirm vrátí model `fenix7`.

**Meze:** Obrana proti podstrčenému kódu je podle docstringu v aplikaci; zde se ověřuje jen, že server model vrací. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-8a83bf8a0f2d2161"></a>
#### 4. Lookup v databázi nic nezmění

**ID:** `SYMBOL-8a83bf8a0f2d2161` · **Funkce:** `325–360` · **Původní název:** `test_lookup_changes_absolutely_nothing_in_the_database`

**Příprava:** Init pro `WATCH` (model `venusq2`); vnořená [`test_lookup_changes_absolutely_nothing_in_the_database._snapshot`](#symbol-2921d7ccd98103ba) načte hodnoty sloupců řádků kódů; snímek před lookupem uživatele 1, pak `expire_all()` a snímek po něm.

**Požadovaný assert contract:** Lookup vrátí `venusq2`; snímky před a po se rovnají; řádek má `user_id` a `claimed_at` `None`.

**Meze:** Fixture `user` se nežádá, uživatel 1 je jen číslo. Komentář vysvětluje čtení z čerstvého stavu session. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-cb44effbdc48d210"></a>
#### 5. Poll po lookupu bez potvrzení token nedostane

**ID:** `SYMBOL-cb44effbdc48d210` · **Funkce:** `363–400` · **Původní název:** `test_poll_after_lookup_without_confirm_gets_no_token`

**Příprava:** Init pro `WATCH` (model `venusq2`) a lookup bez confirm; poll; pak confirm a nový poll.

**Požadovaný assert contract:** První poll: stav 202, tělo se `status` `pending` bez `device_token` a [`DeviceToken`](../backend/modely.md#symbol-dee6c78fa7aa55dd) je prázdná; po potvrzení poll vrátí neprázdný `device_token`.

**Meze:** Docstring: situace, kdy uživatel v dialogu zvolil Zrušit. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-11afc83fa2f94090"></a>
#### 6. Potvrzení bez předchozího lookupu se odmítne

**ID:** `SYMBOL-11afc83fa2f94090` · **Funkce:** `403–431` · **Původní název:** `test_confirm_without_a_preceding_lookup_is_refused`

**Příprava:** Init pro `WATCH` (model `venusq2`); confirm s podvrženým `pairing_id` (`-`, `x`, 32 nul a 64 znaků `f`); pak řádný [`_pair_in_app`](#symbol-5ece1316eec8b48e).

**Požadovaný assert contract:** Podvržené confirmy vyhodí (400, `invalid_code`); řádek zůstane bez uživatele a `claimed_at`; řádný průběh vrátí model `venusq2`.

**Meze:** Že `pairing_id` je HMAC pod serverovým tajemstvím, tvrdí docstring. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-c5fc3347e86b8c79"></a>
#### 7. Potvrzení odmítne `pairing_id` jiného kódu

**ID:** `SYMBOL-c5fc3347e86b8c79` · **Funkce:** `434–471` · **Původní název:** `test_confirm_refuses_a_pairing_id_belonging_to_another_code`

**Příprava:** Dva kódy (`WATCH` s `venusq2` a `OTHER_WATCH` s `fenix7`); lookup prvního, confirm druhého s `pairing_id` prvního.

**Požadovaný assert contract:** Confirm vyhodí (400, `invalid_code`) a druhý kód má `user_id` a `claimed_at` `None`.

**Meze:** Docstring: pojistka proti chybě klienta, ne proti souběhu. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-6bde29eafeb840c9"></a>
#### 8. Kód vyprší mezi lookupem a potvrzením

**ID:** `SYMBOL-6bde29eafeb840c9` · **Funkce:** `474–507` · **Původní název:** `test_code_that_expires_between_lookup_and_confirm`

**Příprava:** Init pro `WATCH` (model `venusq2`), lookup (zbývající čas větší než 0), [`_expire`](#symbol-10468fa879d96aca), confirm.

**Požadovaný assert contract:** Confirm vyhodí (400, `invalid_code`); v [`GarminPairCode`](../backend/modely.md#symbol-da49ca6d954bc636) nezůstal řádek; poll vyhodí `HTTPException` a [`DeviceToken`](../backend/modely.md#symbol-dee6c78fa7aa55dd) je prázdná.

**Meze:** U pollu se kód chyby nekontroluje. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-905afcf2398ddaf0"></a>
#### 9. Lookup prošlého kódu selže a nic nesmaže

**ID:** `SYMBOL-905afcf2398ddaf0` · **Funkce:** `510–526` · **Původní název:** `test_lookup_of_an_expired_code_fails_and_still_changes_nothing`

**Příprava:** Init pro `WATCH` (model `venusq2`), [`_expire`](#symbol-10468fa879d96aca), lookup uživatele 1.

**Požadovaný assert contract:** Lookup vyhodí (400, `invalid_code`) a v tabulce kódů zůstal 1 řádek.

**Meze:** Docstring: úklid patří do vydání kódu, ne do lookupu. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-86d05402e877c6ca"></a>
#### 10. Lookup už potvrzeného kódu selže

**ID:** `SYMBOL-86d05402e877c6ca` · **Funkce:** `529–542` · **Původní název:** `test_lookup_of_an_already_confirmed_code_fails`

**Příprava:** Init pro `WATCH` (model `venusq2`) a [`_pair_in_app`](#symbol-5ece1316eec8b48e); znovu lookup.

**Požadovaný assert contract:** Lookup vyhodí (400, `invalid_code`).

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-ab89420ad8dc7f0a"></a>
#### 11. Lookup neprozradí nic kromě modelu

**ID:** `SYMBOL-ab89420ad8dc7f0a` · **Funkce:** `545–561` · **Původní název:** `test_lookup_leaks_nothing_beyond_the_device_model`

**Příprava:** Init pro `WATCH` (model `venusq2`); `model_dump()` lookupu uživatele 1.

**Požadovaný assert contract:** Klíče odpovědi jsou přesně `device_model`, `expires_in_seconds` a `pairing_id`; textová podoba neobsahuje `WATCH` ani (bez ohledu na velikost písmen) `user`.

**Meze:** Kontroluje klíče a dva podřetězce. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-f48597e8bc2960af"></a>
#### 12. Lookup hlásí zbývající čas, ne celé TTL

**ID:** `SYMBOL-f48597e8bc2960af` · **Funkce:** `564–579` · **Původní název:** `test_lookup_reports_the_remaining_time_not_the_full_ttl`

**Příprava:** Init pro `WATCH` (model `venusq2`); platnost řádku nastavena na teď + 42 s; lookup.

**Požadovaný assert contract:** `expires_in_seconds` je v rozmezí 30–42.

**Meze:** Rozmezí toleruje běh testu. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-3b196f957e3f5801"></a>
#### 13. Jednokrokový `/pair-claim` je pryč

**ID:** `SYMBOL-3b196f957e3f5801` · **Funkce:** `582–595` · **Původní název:** `test_the_one_step_pair_claim_endpoint_is_gone`

**Příprava:** Cesty routeru `garmin_ciq`.

**Požadovaný assert contract:** Mezi cestami není `/garmin-ciq/pair-claim` a jsou `/garmin-ciq/pair-lookup` a `/garmin-ciq/pair-confirm`; modul nemá atribut `pair_claim`.

**Meze:** Textová kontrola routeru. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-315761f257df6a02"></a>
#### 14. Poll před potvrzením vrátí 202

**ID:** `SYMBOL-315761f257df6a02` · **Funkce:** `602–622` · **Původní název:** `test_poll_before_claim_returns_202_pending`

**Příprava:** Init pro `WATCH` (model `venusq2`); poll.

**Požadovaný assert contract:** Stav 202, tělo se `status` `pending` a v tabulce kódů zůstal 1 řádek.

**Meze:** Docstring: 202 znamená pro widget „ptej se dál“. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-d10e100fcb94d74a"></a>
#### 15. Poll z cizího zařízení token nedostane

**ID:** `SYMBOL-d10e100fcb94d74a` · **Funkce:** `629–663` · **Původní název:** `test_poll_from_a_foreign_device_gets_no_token`

**Příprava:** Init pro `WATCH` (model `venusq2`), [`_pair_in_app`](#symbol-5ece1316eec8b48e); poll s `OTHER_WATCH`; pak poll s `WATCH`.

**Požadovaný assert contract:** Cizí poll vyhodí (400, `invalid_code`); [`DeviceToken`](../backend/modely.md#symbol-dee6c78fa7aa55dd) je prázdná a kód zůstal (1 řádek); poll pravých hodinek vrátí `device_token`.

**Meze:** Docstring případ označuje za nejdůležitější test modulu. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-d64a61fb0a64dcc6"></a>
#### 16. Cizí zařízení se nedozví, že kód čeká

**ID:** `SYMBOL-d64a61fb0a64dcc6` · **Funkce:** `666–683` · **Původní název:** `test_pending_is_not_leaked_to_a_foreign_device`

**Příprava:** Init pro `WATCH` (model `venusq2`); poll s `OTHER_WATCH` bez potvrzení.

**Požadovaný assert contract:** Poll vyhodí (400, `invalid_code`), ne 202.

**Meze:** Docstring: poll má volnější limit než lookup a confirm. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-b69850105b21f00d"></a>
#### 17. Kód jde vyzvednout jen jednou

**ID:** `SYMBOL-b69850105b21f00d` · **Funkce:** `690–711` · **Původní název:** `test_code_can_be_redeemed_only_once`

**Příprava:** Init pro `WATCH` (model `venusq2`), [`_pair_in_app`](#symbol-5ece1316eec8b48e), dva polly.

**Požadovaný assert contract:** První vrátí `device_token`; druhý vyhodí (400, `invalid_code`); v [`DeviceToken`](../backend/modely.md#symbol-dee6c78fa7aa55dd) je 1 řádek.

**Meze:** Stejné zařízení obakrát. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-1306de0d87e2dcf8"></a>
#### 18. Kód jde potvrdit jen jednou

**ID:** `SYMBOL-1306de0d87e2dcf8` · **Funkce:** `714–730` · **Původní název:** `test_code_can_be_claimed_only_once`

**Příprava:** Init pro `WATCH` (model `venusq2`); dvakrát [`claim_code`](../backend/garmin-parovani.md#symbol-ded1a2f1d0705187) s uživatelem z fixture.

**Požadovaný assert contract:** První volání vrátí `ok` `True`, druhé `False`; `user_id` řádku je uživatel z fixture.

**Meze:** Docstring (ř. 715 a 718) tvrdí, že druhý účet kód nepřevezme a že by si dva uživatelé mohli přepsat vlastnictví; kód ale volá `claim_code` dvakrát se stejným uživatelem a jiný účet nezkouší. Platí kód (FIND-D3-1681). Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-1e2b4f6f6b146d69"></a>
#### 19. Prošlý kód nejde potvrdit

**ID:** `SYMBOL-1e2b4f6f6b146d69` · **Funkce:** `737–750` · **Původní název:** `test_expired_code_cannot_be_claimed`

**Příprava:** Init pro `WATCH` (model `venusq2`), [`_expire`](#symbol-10468fa879d96aca), `claim_code`.

**Požadovaný assert contract:** `ok` je `False` a tabulka kódů je prázdná.

**Meze:** Docstring: prošlý řádek rovnou zmizí. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-644a7fcc601f2b7e"></a>
#### 20. Prošlý kód nejde vyzvednout ani po potvrzení

**ID:** `SYMBOL-644a7fcc601f2b7e` · **Funkce:** `753–771` · **Původní název:** `test_expired_code_cannot_be_polled_even_after_claim`

**Příprava:** Init pro `WATCH` (model `venusq2`), [`_pair_in_app`](#symbol-5ece1316eec8b48e), [`_expire`](#symbol-10468fa879d96aca), poll.

**Požadovaný assert contract:** Poll vyhodí (400, `invalid_code`); [`DeviceToken`](../backend/modely.md#symbol-dee6c78fa7aa55dd) i tabulka kódů jsou prázdné.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-044aaf27b7f66e82"></a>
#### 21. Prošlý nepotvrzený kód nečeká

**ID:** `SYMBOL-044aaf27b7f66e82` · **Funkce:** `774–788` · **Původní název:** `test_expired_unclaimed_code_is_not_pending`

**Příprava:** Init pro `WATCH` (model `venusq2`), [`_expire`](#symbol-10468fa879d96aca), poll.

**Požadovaný assert contract:** Poll vyhodí (400, `invalid_code`).

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-005e996a7883e8b4"></a>
#### 22. Jedna chybová hláška pro všechny důvody

**ID:** `SYMBOL-005e996a7883e8b4` · **Funkce:** `795–852` · **Původní název:** `test_one_error_message_for_every_bad_claim_reason`

**Příprava:** Tři kódy: nikdy nevydaný (syntetický řetězec), prošlý (init `WATCH` a [`_expire`](#symbol-10468fa879d96aca)) a už potvrzený (init `OTHER_WATCH` a [`_pair_in_app`](#symbol-5ece1316eec8b48e)). Lookup každého; confirm každého s `pairing_id` z [`pairing_id_for`](../backend/garmin-parovani.md#symbol-f67ebfe712852fbc) a confirm nevydaného s 32 nulami.

**Požadovaný assert contract:** Tři lookupy dají třikrát (400, `invalid_code`); čtyři confirmy čtyřikrát (400, `invalid_code`).

**Meze:** Docstring uvádí prostor 31⁸ kódů; abeceda kódu se zde nečetla. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-17b69eb807b82cab"></a>
#### 23. Prázdné `device_id` neprojde validací

**ID:** `SYMBOL-17b69eb807b82cab` · **Funkce:** `856–870` · **Dekorátor:** ř. 855 · **Původní název:** `test_blank_device_id_is_rejected_by_validation`

**Příprava:** Parametrizace `blank`: tři mezery, tabulátor a mezera s novým řádkem, tedy 3 instance.

**Požadovaný assert contract:** Sestavení [`PairInitRequest`](../backend/garmin-parovani.md#symbol-281dbbb0da3deec2) i [`PairPollRequest`](../backend/garmin-parovani.md#symbol-c02f71c8debc7f02) s takovým `device_id` vyhodí `ValidationError`.

**Meze:** Že endpoint vrátí 422, tvrdí docstring; test volá jen modely. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-7d6b4facaa7c2dc7"></a>
#### 24. Pokažené kódy neprojdou potvrzením

**ID:** `SYMBOL-7d6b4facaa7c2dc7` · **Funkce:** `874–880` · **Dekorátor:** ř. 873 · **Původní název:** `test_malformed_claim_codes_are_rejected`

**Příprava:** Parametrizace `bogus`: prázdný řetězec, mezery, krátký, příliš dlouhý a otazníky, tedy 5 instancí; vedle existuje platný kód z init.

**Požadovaný assert contract:** `claim_code` vrátí `ok` `False`.

**Meze:** Jen služba, ne endpoint. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-1c1669918334c8fc"></a>
#### 25. Kód se v databázi neukládá v čitelné podobě

**ID:** `SYMBOL-1c1669918334c8fc` · **Funkce:** `887–935` · **Původní název:** `test_plaintext_code_is_never_stored_anywhere`

**Příprava:** Init pro `WATCH` (model `venusq2`); vnořená [`test_plaintext_code_is_never_stored_anywhere._dump`](#symbol-b962ec1b538f84af) spojí hodnoty sloupců řádků kódů; normalizovaný kód z [`normalize_code`](../backend/garmin-parovani.md#symbol-6e52ad3f2e5454d2).

**Požadovaný assert contract:** Po init výpis neobsahuje kód bez oddělovače ani s ním a obsahuje jeho hash z [`hash_code`](../backend/garmin-parovani.md#symbol-c4338c3246a5bf03); `pairing_id` z lookupu kód neobsahuje; po confirm výpis neobsahuje kód ani `pairing_id`; po pollu výpis sloupců [`DeviceToken`](../backend/modely.md#symbol-dee6c78fa7aa55dd) kód neobsahuje.

**Meze:** Docstring: v DB smí být jen SHA-256 hash; algoritmus se zde nečetl. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-795952189b000d52"></a>
#### 26. Nový init zneplatní předchozí nepotvrzený kód

**ID:** `SYMBOL-795952189b000d52` · **Funkce:** `942–963` · **Původní název:** `test_new_init_invalidates_the_previous_unclaimed_code`

**Příprava:** Dva init pro `WATCH`.

**Požadovaný assert contract:** `claim_code` prvního kódu vrátí `False`, druhého `True`; v tabulce je 1 řádek.

**Meze:** Jedno zařízení. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-84138aad3dafbc81"></a>
#### 27. Init nesahá na jiné hodinky

**ID:** `SYMBOL-84138aad3dafbc81` · **Funkce:** `966–978` · **Původní název:** `test_init_does_not_touch_other_watches`

**Příprava:** Init `WATCH`, pak init `OTHER_WATCH`.

**Požadovaný assert contract:** `claim_code` kódu `WATCH` vrátí `True`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-94904d3dabad2983"></a>
#### 28. Init jiného zařízení nezruší potvrzený kód

**ID:** `SYMBOL-94904d3dabad2983` · **Funkce:** `981–1001` · **Původní název:** `test_init_keeps_a_claimed_code_waiting_for_pickup`

**Příprava:** Init `WATCH`, [`_pair_in_app`](#symbol-5ece1316eec8b48e), init `OTHER_WATCH`, poll `WATCH`.

**Požadovaný assert contract:** Poll vrátí `device_token`.

**Meze:** Docstring: ruší se jen nepotvrzené kódy téhož `device_id`; nový init téhož zařízení po potvrzení se zde nezkouší. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-6e195249e8cdfda4"></a>
#### 29. Úklid odstraní i prošlé řádky bez uživatele

**ID:** `SYMBOL-6e195249e8cdfda4` · **Funkce:** `1004–1025` · **Původní název:** `test_cleanup_also_removes_expired_rows_with_null_user`

**Příprava:** Init `OTHER_WATCH` a [`_expire`](#symbol-10468fa879d96aca) (pomocná aserce: `user_id` je `None`); nový init `WATCH`.

**Požadovaný assert contract:** V tabulce zůstalo jen `device_id` `WATCH`.

**Meze:** Komentář: úklid běží při vydání kódu oběma cestami. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-573b617386ba58b6"></a>
#### 30. Úklid staré cesty smaže i řádky bez uživatele

**ID:** `SYMBOL-573b617386ba58b6` · **Funkce:** `1028–1038` · **Původní název:** `test_legacy_path_cleanup_also_sweeps_null_user_rows`

**Příprava:** Init `WATCH` a [`_expire`](#symbol-10468fa879d96aca); [`create_code`](../backend/garmin-parovani.md#symbol-32d454e92bea25c2) pro uživatele.

**Požadovaný assert contract:** V tabulce zůstal jen řádek s `user_id` uživatele.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-f03aac7c10856a3b"></a>
#### 31. Stará cesta nesmaže potvrzené otočené párování

**ID:** `SYMBOL-f03aac7c10856a3b` · **Funkce:** `1041–1060` · **Původní název:** `test_legacy_path_does_not_delete_a_claimed_reverse_pairing`

**Příprava:** Init `WATCH`, [`_pair_in_app`](#symbol-5ece1316eec8b48e), `create_code` pro téhož uživatele, poll.

**Požadovaný assert contract:** Poll vrátí `device_token`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-52f72cbcb0c37784"></a>
#### 32. Stará cesta funguje beze změny

**ID:** `SYMBOL-52f72cbcb0c37784` · **Funkce:** `1063–1077` · **Původní název:** `test_legacy_path_still_works_unchanged`

**Příprava:** `create_code` pro uživatele.

**Požadovaný assert contract:** TTL je 600; řádek má `device_id` `gps.LEGACY_DEVICE_ID`, `user_id` uživatele a `claimed_at` `None`; [`consume_code`](../backend/garmin-parovani.md#symbol-3b742a38569bf592) vrátí ID uživatele.

**Meze:** Hodnota `LEGACY_DEVICE_ID` se zde nečetla. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-fea29ca3a0470d4a"></a>
#### 33. Otočené párování má kratší TTL než stará cesta

**ID:** `SYMBOL-fea29ca3a0470d4a` · **Funkce:** `1084–1090` · **Původní název:** `test_reverse_pairing_ttl_is_shorter_than_the_legacy_one`

**Příprava:** Konstanty `gps.INIT_TTL` a `gps.DEFAULT_TTL`.

**Požadovaný assert contract:** `INIT_TTL` je 5 min a je kratší než `DEFAULT_TTL`.

**Meze:** Hodnota `DEFAULT_TTL` se nečetla (stará cesta vrací TTL 600 v případu 32). Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-7200616da5188aee"></a>
#### 34. Nové endpointy mají rate limit v závislostech

**ID:** `SYMBOL-7200616da5188aee` · **Funkce:** `1103–1113` · **Dekorátor:** ř. 1093–1102 · **Původní název:** `test_new_endpoints_declare_their_rate_limit`

**Příprava:** Parametrizace `path,limiter`: `pair-init`, `pair-lookup`, `pair-confirm`, `pair-poll` a `unpair` s odpovídající funkcí limitu, tedy 5 instancí.

**Požadovaný assert contract:** Mezi jmény funkcí v `dependencies` cesty je daný limit.

**Meze:** Kontroluje deklaraci, ne chování. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-45e8eb69273edb99"></a>
#### 35. Confirm má limit 5 na IP

**ID:** `SYMBOL-45e8eb69273edb99` · **Funkce:** `1141–1148` · **Původní název:** `test_confirm_is_the_tightest_limit`

**Příprava:** Fixture [`_limiter_on`](#symbol-69afd99db4076b8b); falešný požadavek [`_FakeRequest`](#symbol-650c9a343d5bb9c8) s výchozí syntetickou IP.

**Požadovaný assert contract:** Pět volání [`garmin_pair_confirm_rate_limit`](../backend/bezpecnost-zaklad.md#symbol-3d05f03f9e925371) projde, šesté vyhodí `HTTPException` 429.

**Meze:** Okno 15 min uvádí docstring; čas se zde neposouvá. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-903dd22c0b56e902"></a>
#### 36. Lookup má stejně přísný limit

**ID:** `SYMBOL-903dd22c0b56e902` · **Funkce:** `1151–1165` · **Původní název:** `test_lookup_limit_is_just_as_tight`

**Příprava:** [`_limiter_on`](#symbol-69afd99db4076b8b); [`_FakeRequest`](#symbol-650c9a343d5bb9c8) s jinou syntetickou IP.

**Požadovaný assert contract:** Pět volání [`garmin_pair_lookup_rate_limit`](../backend/bezpecnost-zaklad.md#symbol-2c06508b6310b90b) projde, šesté vyhodí 429.

**Meze:** Docstring: lookup nic nemění, proto nesmí mít volnější limit. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-93e9bad794f2a4e2"></a>
#### 37. Lookup a confirm sdílejí brzdu na uživatele

**ID:** `SYMBOL-93e9bad794f2a4e2` · **Funkce:** `1168–1185` · **Původní název:** `test_lookup_and_confirm_share_the_per_user_brake`

**Příprava:** [`_limiter_on`](#symbol-69afd99db4076b8b).

**Požadovaný assert contract:** Deset volání [`garmin_pair_user_limit`](../backend/bezpecnost-zaklad.md#symbol-c5f6478816a3e8cc) pro uživatele 42 projde (komentář: sedm přes lookup a tři přes confirm), jedenácté vyhodí 429; volání pro uživatele 43 projde.

**Meze:** Volá se přímo funkce limitu, ne endpointy lookup a confirm; že je oba endpointy sdílejí, dokládají jen komentář a docstring. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-3ccac7fe35501592"></a>
#### 38. Běžné párování se do rozpočtu vejde

**ID:** `SYMBOL-3ccac7fe35501592` · **Funkce:** `1188–1197` · **Původní název:** `test_a_legitimate_pairing_fits_in_the_per_user_budget`

**Příprava:** [`_limiter_on`](#symbol-69afd99db4076b8b).

**Požadovaný assert contract:** Deset volání `garmin_pair_user_limit` pro uživatele 77 (podle komentářů pět dvojic lookup a confirm) projde bez výjimky.

**Meze:** Bez aserce; případ selže jen výjimkou. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-fe3ccad558147631"></a>
#### 39. Limit init brání zaplavení tabulky

**ID:** `SYMBOL-fe3ccad558147631` · **Funkce:** `1200–1207` · **Původní název:** `test_init_limit_stops_table_flooding`

**Příprava:** [`_limiter_on`](#symbol-69afd99db4076b8b); [`_FakeRequest`](#symbol-650c9a343d5bb9c8) se syntetickou IP.

**Požadovaný assert contract:** Šest volání [`garmin_pair_init_rate_limit`](../backend/bezpecnost-zaklad.md#symbol-1faf3ba8259c3be8) projde, sedmé vyhodí 429.

**Meze:** Docstring: init je bez autentizace a zakládá řádek. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-71f0f30ccb868eef"></a>
#### 40. Limit pollu stačí na skutečné doptávání

**ID:** `SYMBOL-71f0f30ccb868eef` · **Funkce:** `1210–1224` · **Původní název:** `test_poll_limit_is_loose_enough_for_real_polling`

**Příprava:** [`_limiter_on`](#symbol-69afd99db4076b8b); [`_FakeRequest`](#symbol-650c9a343d5bb9c8) se syntetickou IP.

**Požadovaný assert contract:** Devadesát volání [`garmin_pair_poll_rate_limit`](../backend/bezpecnost-zaklad.md#symbol-b27ae1a2a8337b2f) (60 a 30) projde, další vyhodí 429.

**Meze:** Docstring: kadence 5 s po dobu 5 min. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-783222e28f59624d"></a>
#### 41. Limit unpair existuje a zabírá

**ID:** `SYMBOL-783222e28f59624d` · **Funkce:** `1227–1240` · **Původní název:** `test_unpair_limit_exists_and_bites`

**Příprava:** [`_limiter_on`](#symbol-69afd99db4076b8b); [`_FakeRequest`](#symbol-650c9a343d5bb9c8) se syntetickou IP.

**Požadovaný assert contract:** Deset volání [`garmin_unpair_rate_limit`](../backend/bezpecnost-zaklad.md#symbol-6ed1bec6c19801dd) projde, jedenácté vyhodí 429.

**Meze:** Docstring: 10 za 15 min na IP. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-4a7daaddf3c51d76"></a>
#### 42. Stará `/pair` nesáhne na kód otočené cesty

**ID:** `SYMBOL-4a7daaddf3c51d76` · **Funkce:** `1253–1304` · **Původní název:** `test_legacy_pair_cannot_touch_a_reverse_path_code`

**Příprava:** Init pro `WATCH` (model `venusq2`); [`pair_device`](../backend/garmin-parovani.md#symbol-b9ae1ae276870619) s tímto kódem.

**Požadovaný assert contract:** Vyhodí (400, `invalid_code`); dotaz po sloupcích vrátí jediný řádek s `user_id` a `claimed_at` `None`; řádný [`_pair_in_app`](#symbol-5ece1316eec8b48e) a poll pak vrátí `device_token`.

**Meze:** Docstring popisuje dřívější 500, orákulum a odepření služby; kontroluje se 400 a zachovaný řádek. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-ccb73ae57c155d65"></a>
#### 43. Stará cesta ignoruje potvrzené otočené párování

**ID:** `SYMBOL-ccb73ae57c155d65` · **Funkce:** `1307–1323` · **Původní název:** `test_legacy_pair_ignores_a_confirmed_reverse_pairing`

**Příprava:** Init pro `WATCH` (model `venusq2`), [`_pair_in_app`](#symbol-5ece1316eec8b48e); [`consume_code`](../backend/garmin-parovani.md#symbol-3b742a38569bf592).

**Požadovaný assert contract:** `consume_code` vrátí `None`; [`DeviceToken`](../backend/modely.md#symbol-dee6c78fa7aa55dd) je prázdná a řádek kódu zůstal (1).

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-9ee54d35661707d4"></a>
#### 44. Poll není orákulum pro kódy staré cesty

**ID:** `SYMBOL-9ee54d35661707d4` · **Funkce:** `1326–1355` · **Původní název:** `test_poll_is_not_an_oracle_for_legacy_codes`

**Příprava:** `create_code`; poll s `device_id` rovným `gps.LEGACY_DEVICE_ID` a tímto kódem.

**Požadovaný assert contract:** Poll vyhodí (400, `invalid_code`); v tabulce zůstal 1 řádek a `consume_code` vrátí ID uživatele.

**Meze:** Výpočet 54× levnějšího hádání je jen v docstringu. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-23563f8c5827f1c2"></a>
#### 45. Rezervované `device_id` nejde protlačit do init

**ID:** `SYMBOL-23563f8c5827f1c2` · **Funkce:** `1358–1368` · **Původní název:** `test_poll_with_the_reserved_device_id_never_yields_a_token`

**Příprava:** Přímé volání [`create_init_code`](../backend/garmin-parovani.md#symbol-4513c1c8820eed9a) s `gps.LEGACY_DEVICE_ID`.

**Požadovaný assert contract:** Vyhodí `ValueError` a tabulka kódů zůstane prázdná.

**Meze:** Název mluví o pollu; případ volá jen službu init a poll nespouští. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-49c3a6b114bf90ae"></a>
#### 46. Init nesmaže kódy staré cesty všech uživatelů

**ID:** `SYMBOL-49c3a6b114bf90ae` · **Funkce:** `1371–1398` · **Původní název:** `test_pair_init_cannot_wipe_the_legacy_codes_of_all_users`

**Příprava:** `create_code` pro uživatele; [`PairInitRequest`](../backend/garmin-parovani.md#symbol-281dbbb0da3deec2) s `gps.LEGACY_DEVICE_ID`; přímé volání `create_init_code` s touto hodnotou.

**Požadovaný assert contract:** Model vyhodí `ValidationError`, služba `ValueError` a [`consume_code`](../backend/garmin-parovani.md#symbol-3b742a38569bf592) kódu staré cesty vrátí ID uživatele.

**Meze:** Docstring tvrdí, že test ověřuje i vyloučení řádků staré cesty v `DELETE`; v jakém místě služba `ValueError` vyhodí, se zde nečetlo, takže tuto pojistku dokládá jen přežití kódu. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-1584e9ba6008431e"></a>
#### 47. Otočená cesta nepřevezme kód staré cesty

**ID:** `SYMBOL-1584e9ba6008431e` · **Funkce:** `1401–1435` · **Původní název:** `test_reverse_path_cannot_hijack_a_legacy_code`

**Příprava:** Druhý účet (syntetický e-mail, neopisuje se) a jeho `create_code`; lookup tohoto kódu uživatelem z fixture; přímé `claim_code`.

**Požadovaný assert contract:** Lookup vyhodí (400, `invalid_code`); `claim_code` vrátí `False`; jediný řádek má `user_id` druhého účtu a `claimed_at` `None`; `consume_code` vrátí ID druhého účtu.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-bf8f07f22891e6f9"></a>
#### 48. Přepárování týchž hodinek odvolá předchozí token

**ID:** `SYMBOL-bf8f07f22891e6f9` · **Funkce:** `1457–1478` · **Původní název:** `test_repairing_the_same_watch_revokes_the_previous_token`

**Příprava:** Třikrát [`_pair_watch`](#symbol-836c49300f5a623b) pro uživatele a `WATCH`.

**Požadovaný assert contract:** Každé vrátí `device_token`; [`_revoked_flags`](#symbol-e4fb54d765789225) je posloupnost `True`, `True`, `False`; pro dva starší `jti` vyhodí [`assert_not_revoked`](../backend/autentizace.md#symbol-c295d4fc7ef709ca) `DeviceTokenRevoked` a pro nejnovější nevyhodí.

**Meze:** Platnost 365 dní uvádí docstring. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-d34b104b129e16d4"></a>
#### 49. Přepárování nesáhne na jiného uživatele ani jiné hodinky

**ID:** `SYMBOL-d34b104b129e16d4` · **Funkce:** `1481–1510` · **Původní název:** `test_repairing_never_touches_another_user_or_another_watch`

**Příprava:** Druhý účet; [`_pair_watch`](#symbol-836c49300f5a623b) druhého účtu s `WATCH`, uživatele s `OTHER_WATCH` (`fenix7`) a dvakrát uživatele s `WATCH`.

**Požadovaný assert contract:** [`_revoked_flags`](#symbol-e4fb54d765789225) je posloupnost `False`, `False`, `True`, `False`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-a51bb3880c4a7c97"></a>
#### 50. Odpárování zastaví token i na serveru

**ID:** `SYMBOL-a51bb3880c4a7c97` · **Funkce:** `1529–1550` · **Původní název:** `test_unpair_makes_the_token_stop_working`

**Příprava:** [`_pair_watch`](#symbol-836c49300f5a623b); [`_authenticate`](#symbol-6c05066b877f4892) tokenem; [`unpair_device`](../backend/garmin-ciq-prenos.md#symbol-257f0cf96d745297) s kontextem.

**Požadovaný assert contract:** Před odpárováním má kontext uživatele a `token_device_id` `WATCH`; odpověď je (`unpaired`, `True`); další ověření vyhodí `HTTPException` 401.

**Meze:** Docstring: dřív bylo odpárování jen lokální na hodinkách. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-08a695321eade5f3"></a>
#### 51. `/batch`, `/current` i `/unpair` jdou přes stejnou bránu

**ID:** `SYMBOL-08a695321eade5f3` · **Funkce:** `1553–1569` · **Původní název:** `test_batch_and_current_go_through_the_same_gate`

**Příprava:** Cesty routeru `garmin_ciq`.

**Požadovaný assert contract:** Pro `/garmin-ciq/batch`, `/garmin-ciq/current` a `/garmin-ciq/unpair` je [`get_device_context`](../backend/garmin-ciq-prenos.md#symbol-eae849590ad161dd) mezi voláními `dependencies`.

**Meze:** Kontroluje deklaraci závislostí. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-9e41c32fc10e2636"></a>
#### 52. Odpárování odvolá jen vlastní token

**ID:** `SYMBOL-9e41c32fc10e2636` · **Funkce:** `1572–1613` · **Původní název:** `test_unpair_revokes_only_its_own_token`

**Příprava:** Druhý účet; tokeny: uživatel s `WATCH`, uživatel s `OTHER_WATCH` a druhý účet s dalším syntetickým zařízením; odpárování prvního tokenu; podvržený [`DeviceContext`](../backend/garmin-ciq-prenos.md#symbol-0fde2dc53c4b877e) s `jti` druhého účtu a uživatelem z fixture.

**Požadovaný assert contract:** Druhé hodinky uživatele i token druhého účtu se dál ověří; podvržené odpárování vrátí `revoked` `False` a token druhého účtu se dál ověří.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-3ff3ae45e99d8ca9"></a>
#### 53. Odpárování je idempotentní

**ID:** `SYMBOL-3ff3ae45e99d8ca9` · **Funkce:** `1616–1634` · **Původní název:** `test_unpair_is_idempotent`

**Příprava:** [`_pair_watch`](#symbol-836c49300f5a623b), [`_authenticate`](#symbol-6c05066b877f4892), dvakrát [`unpair_device`](../backend/garmin-ciq-prenos.md#symbol-257f0cf96d745297) se stejným kontextem.

**Požadovaný assert contract:** První `revoked` je `True`, druhé `False`; ověření pak vyhodí 401; [`_revoked_flags`](#symbol-e4fb54d765789225) je jediné `True`.

**Meze:** Docstring mluví o přímém zavolání služby; test volá podruhé funkci endpointu se stejným kontextem. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-dedb0f5a91b5e74c"></a>
#### 54. Odpárování tokenu bez `jti` nespadne

**ID:** `SYMBOL-dedb0f5a91b5e74c` · **Funkce:** `1637–1648` · **Původní název:** `test_unpair_of_a_token_without_jti_does_not_explode`

**Příprava:** Kontext [`DeviceContext`](../backend/garmin-ciq-prenos.md#symbol-0fde2dc53c4b877e) bez `jti` pro `WATCH`.

**Požadovaný assert contract:** Odpověď je (`unpaired`, `False`).

**Meze:** Docstring: fail-open na chybějící `jti` je záměrný. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

<a id="symbol-1321a18d1825c5f5"></a>
#### 55. Init přežije kolizi kódu

**ID:** `SYMBOL-1321a18d1825c5f5` · **Funkce:** `1655–1689` · **Původní název:** `test_init_survives_a_code_collision`

**Příprava:** Init `OTHER_WATCH`; [`generate_code`](../backend/garmin-parovani.md#symbol-fbae799d141cbae6) nahradí vnořená [`test_init_survives_a_code_collision._generate`](#symbol-3a99fdbf7b724436), která poprvé vrátí normalizovaný existující kód a podruhé pevný nový kód; init `WATCH`.

**Požadovaný assert contract:** Generátor byl volán dvakrát; nový kód po normalizaci je ten pevný; v tabulce jsou zařízení `WATCH` i `OTHER_WATCH`.

**Meze:** Docstring: opakování musí zahrnout i úklid. Vazba: bez CALC karty (případ kontroluje párování, odvolání tokenu nebo rate limit, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-garmin-pair-reverse-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_garmin_pair_reverse_2026_08.py` · **Umístění:** `1–1689` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje otočený směr párování (sideloadovaná aplikace nemá App Settings v Garmin Connect Mobile), rozdělení na lookup a confirm (druhá vlna, 27. 8. 2026), osm invariantů a útok podstrčeným kódem. Importuje `os`, `pytest`, `pytest_asyncio`, `HTTPException` a `Response` z FastAPI, `HTTPAuthorizationCredentials`, `func` a `select`, `async_sessionmaker`, `create_async_engine`, `middleware.rate_limit`, `Base`, modely [`DeviceToken`](../backend/modely.md#symbol-dee6c78fa7aa55dd), [`GarminPairCode`](../backend/modely.md#symbol-da49ca6d954bc636) a `User`, `routers.garmin_ciq` a služby `device_token_service` jako `dts` a `garmin_pair_service` jako `gps`. Nemá `pytestmark`.

<a id="symbol-cd7bd5609576a7e4"></a>
#### `setup_schema`

**ID:** `SYMBOL-cd7bd5609576a7e4` · **Umístění:** `89–91` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-ae51f7ecbf533f87"></a>
#### `_limiter_off`

**ID:** `SYMBOL-ae51f7ecbf533f87` · **Umístění:** `95–116` · **Role:** pomocná definice

Automatická fixture s `monkeypatch`: nastaví `rate_limit._ENABLED` na `False` a `_buckets` na prázdný slovník. Docstring: limit na uživatele se volá v těle endpointů lookup a confirm, kbelíky jsou globální a na `ENVIRONMENT=test` se testy nemají spoléhat. Jménem ji žádá fixture [`_limiter_on`](#symbol-69afd99db4076b8b) (kvůli pořadí), žádný případ ne.

<a id="symbol-1eb851c45cd0728b"></a>
#### `db`

**ID:** `SYMBOL-1eb851c45cd0728b` · **Umístění:** `120–141` · **Role:** pomocná definice

Asynchronní fixture: in-memory SQLite s tabulkami `User`, [`GarminPairCode`](../backend/modely.md#symbol-da49ca6d954bc636) a [`DeviceToken`](../backend/modely.md#symbol-dee6c78fa7aa55dd); vydá session bez expirace po commitu, po testu ji zavře a engine uvolní. Docstring: tabulka `users` je nutná pro vydání tokenu. Jménem nebo přes `usefixtures` ji žádá 43 z 55 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 14, 15, 16, 17, 18, 19, 20, 21, 22, 24, 25, 26, 27, 28, 29, 30, 31, 32, 42, 43, 44, 45, 46, 47, 48, 49, 50, 52, 53, 54, 55).

<a id="symbol-385188db8e96ffd0"></a>
#### `user`

**ID:** `SYMBOL-385188db8e96ffd0` · **Umístění:** `145–155` · **Role:** pomocná definice

Asynchronní fixture, žádá [`db`](#symbol-1eb851c45cd0728b): založí aktivního `User` se syntetickým e-mailem a jménem a zástupným otiskem hesla (hodnoty se neopisují), potvrdí commit a vrátí ho. Jménem nebo přes `usefixtures` ji žádá 33 z 55 případů modulu (č. 1, 3, 5, 6, 7, 8, 10, 15, 17, 18, 19, 20, 22, 24, 25, 26, 27, 28, 30, 31, 32, 42, 43, 44, 45, 46, 47, 48, 49, 50, 52, 53, 54).

<a id="symbol-ef92481d07a4b592"></a>
#### `_FakeUser`

**ID:** `SYMBOL-ef92481d07a4b592` · **Umístění:** `158–162` · **Role:** pomocná definice

Třída minima objektu `current_user` pro endpointy `/pair-*` (docstring). Podle výskytu jména ve zdroji ho používají 2 z 55 případů modulu (č. 52, 54); dále helpery [`_confirm`](#symbol-ac6b755f1e221c38), [`_lookup`](#symbol-e6cd11de5c0c0451).

<a id="symbol-39f0c0bbe069a748"></a>
#### `_FakeUser.__init__` (metoda)

**ID:** `SYMBOL-39f0c0bbe069a748` · **Umístění:** `161–162` · **Role:** pomocná definice · **Vlastník:** [`_FakeUser`](#symbol-ef92481d07a4b592)

Vstup: ID uživatele; uloží ho jako `id`.

<a id="symbol-e6cd11de5c0c0451"></a>
#### `_lookup`

**ID:** `SYMBOL-e6cd11de5c0c0451` · **Umístění:** `165–171` · **Role:** pomocná definice

Asynchronní; vstupy session, kód a ID uživatele. Zavolá [`pair_lookup`](../backend/garmin-parovani.md#symbol-3330920373d5e829) s `PairLookupRequest` a [`_FakeUser`](#symbol-ef92481d07a4b592). Docstring: krok, který nic nemění. Podle výskytu jména ve zdroji ho používá 13 z 55 případů modulu (č. 1, 3, 4, 5, 7, 8, 9, 10, 11, 12, 22, 25, 47); dále helper [`_pair_in_app`](#symbol-5ece1316eec8b48e).

<a id="symbol-ac6b755f1e221c38"></a>
#### `_confirm`

**ID:** `SYMBOL-ac6b755f1e221c38` · **Umístění:** `174–180` · **Role:** pomocná definice

Asynchronní; vstupy session, kód, ID uživatele a `pairing_id`. Zavolá [`pair_confirm`](../backend/garmin-parovani.md#symbol-5ed6addfc078c14f) s `PairConfirmRequest` a [`_FakeUser`](#symbol-ef92481d07a4b592). Podle výskytu jména ve zdroji ho používá 8 z 55 případů modulu (č. 1, 3, 5, 6, 7, 8, 22, 25); dále helper [`_pair_in_app`](#symbol-5ece1316eec8b48e).

<a id="symbol-5ece1316eec8b48e"></a>
#### `_pair_in_app`

**ID:** `SYMBOL-5ece1316eec8b48e` · **Umístění:** `183–191` · **Role:** pomocná definice

Asynchronní; průběh v aplikaci: [`_lookup`](#symbol-e6cd11de5c0c0451) a pak [`_confirm`](#symbol-ac6b755f1e221c38) s `pairing_id` z lookupu; vrátí výsledek potvrzení. Podle výskytu jména ve zdroji ho používá 10 z 55 případů modulu (č. 6, 10, 15, 17, 20, 22, 28, 31, 42, 43); dále helper [`_pair_watch`](#symbol-836c49300f5a623b).

<a id="symbol-10468fa879d96aca"></a>
#### `_expire`

**ID:** `SYMBOL-10468fa879d96aca` · **Umístění:** `194–203` · **Role:** pomocná definice

Asynchronní; vstupy session a kód. Najde řádek podle hashe z [`hash_code`](../backend/garmin-parovani.md#symbol-c4338c3246a5bf03) (pomocná aserce: řádek existuje), nastaví `expires_at` na teď minus 1 s a potvrdí commit. Podle výskytu jména ve zdroji ho používá 8 z 55 případů modulu (č. 8, 9, 19, 20, 21, 22, 29, 30).

<a id="symbol-836c49300f5a623b"></a>
#### `_pair_watch`

**ID:** `SYMBOL-836c49300f5a623b` · **Umístění:** `206–217` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele, `device_id` (výchozí `WATCH`) a model (`venusq2`). Zavolá [`pair_init`](../backend/garmin-parovani.md#symbol-de2c9f837e34f330), [`_pair_in_app`](#symbol-5ece1316eec8b48e) a [`pair_poll`](../backend/garmin-parovani.md#symbol-f14ccd3b2821019d) a vrátí tělo pollu. Podle výskytu jména ve zdroji ho používá 5 z 55 případů modulu (č. 48, 49, 50, 52, 53).

<a id="symbol-69afd99db4076b8b"></a>
#### `_limiter_on`

**ID:** `SYMBOL-69afd99db4076b8b` · **Umístění:** `1117–1130` · **Role:** pomocná definice

Fixture bez `autouse`, žádá [`_limiter_off`](#symbol-ae51f7ecbf533f87) a `monkeypatch`: nastaví `_ENABLED` na `True` a vyprázdní kbelíky. Docstring: závislost na `_limiter_off` zaručuje pořadí. Jménem nebo přes `usefixtures` ji žádá 7 z 55 případů modulu (č. 35, 36, 37, 38, 39, 40, 41).

<a id="symbol-650c9a343d5bb9c8"></a>
#### `_FakeRequest`

**ID:** `SYMBOL-650c9a343d5bb9c8` · **Umístění:** `1133–1138` · **Role:** pomocná definice

Třída minima požadavku pro `middleware.rate_limit._client_ip` (docstring). Podle výskytu jména ve zdroji ho používá 5 z 55 případů modulu (č. 35, 36, 39, 40, 41).

<a id="symbol-4e991d65fd9cd7de"></a>
#### `_FakeRequest.__init__` (metoda)

**ID:** `SYMBOL-4e991d65fd9cd7de` · **Umístění:** `1136–1138` · **Role:** pomocná definice · **Vlastník:** [`_FakeRequest`](#symbol-650c9a343d5bb9c8)

Vstup: IP adresa (výchozí syntetická dokumentační adresa; neopisuje se). Nastaví hlavičku `x-real-ip` a `client = None`.

<a id="symbol-e4fb54d765789225"></a>
#### `_revoked_flags`

**ID:** `SYMBOL-e4fb54d765789225` · **Umístění:** `1442–1454` · **Role:** pomocná definice

Asynchronní; vstup session. Dotazem na sloupec `revoked_at` modelu [`DeviceToken`](../backend/modely.md#symbol-dee6c78fa7aa55dd) seřazený podle `id` vrátí seznam příznaků, zda je token odvolán. Docstring: čte se sloupec, ne objekt ORM. Podle výskytu jména ve zdroji ho používají 3 z 55 případů modulu (č. 48, 49, 53).

<a id="symbol-6c05066b877f4892"></a>
#### `_authenticate`

**ID:** `SYMBOL-6c05066b877f4892` · **Umístění:** `1517–1526` · **Role:** pomocná definice

Asynchronní; vstupy session a token. Zavolá [`get_device_context`](../backend/garmin-ciq-prenos.md#symbol-eae849590ad161dd) s pověřením `Bearer`. Docstring: stejná cesta jako u `/batch` a `/current`. Podle výskytu jména ve zdroji ho používají 3 z 55 případů modulu (č. 50, 52, 53).

<a id="symbol-2921d7ccd98103ba"></a>
#### `test_lookup_changes_absolutely_nothing_in_the_database._snapshot` (vnořená funkce)

**ID:** `SYMBOL-2921d7ccd98103ba` · **Umístění:** `341–346` · **Role:** pomocná definice · **Vlastník:** [případ 9.4 `test_lookup_changes_absolutely_nothing_in_the_database`](#symbol-8a83bf8a0f2d2161)

Vnořená asynchronní funkce: pro řádky [`GarminPairCode`](../backend/modely.md#symbol-da49ca6d954bc636) vrátí slovníky hodnot sloupců tabulky. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 348, 356.

<a id="symbol-b962ec1b538f84af"></a>
#### `test_plaintext_code_is_never_stored_anywhere._dump` (vnořená funkce)

**ID:** `SYMBOL-b962ec1b538f84af` · **Umístění:** `899–904` · **Role:** pomocná definice · **Vlastník:** [případ 9.25 `test_plaintext_code_is_never_stored_anywhere`](#symbol-1c1669918334c8fc)

Vnořená asynchronní funkce: textové hodnoty sloupců tabulky kódů napříč řádky spojí do jednoho řetězce. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 25) na ř. 906, 917.

<a id="symbol-3a99fdbf7b724436"></a>
#### `test_init_survives_a_code_collision._generate` (vnořená funkce)

**ID:** `SYMBOL-3a99fdbf7b724436` · **Umístění:** `1670–1674` · **Role:** pomocná definice · **Vlastník:** [případ 9.55 `test_init_survives_a_code_collision`](#symbol-1321a18d1825c5f5)

Vnořená funkce: při prvním volání vrátí normalizovaný existující kód, při dalším pevný nový kód; vydané kódy ukládá do seznamu `issued`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 55) na ř. 1676.

## Modul 10: `test_garmin_w27_record_level_2026_08.py`

**Zdroj:** `backend/tests/test_garmin_w27_record_level_2026_08.py`

Serverový modul W27 (27. 8. 2026) hlídá podle docstringu pět věcí: nula aktivních dnů a nezměřené kroky nejsou totéž ([`_detect_exercise_tar`](../backend/report-heatmap-aktivita.md#symbol-7c12ee2e407da998), [`calculate_activity_cgm`](../backend/report-wearable-schema.md#symbol-203b392d8e2cd527)), „žádné hypo“ není datová mezera ([`calculate_bb_hypo_correlation`](../backend/report-spanek-bb.md#symbol-83abda02c30214f8)), kontrakt hodinky–server pro seznam metrik (`GlucoBiteCursors.METRICS` proti `BATCH_METRICS`), znalost metrik v sondě widgetu a strukturální invarianty zdroje widgetu v Monkey C, který se v sandboxu nepřekládá. Případy volají funkce reportu přímo (asynchronní přes [`_run`](#symbol-65cfa0c781b9eded)), část nad falešnou session [`_FakeDB`](#symbol-0713d761e7c76e7d), jejíž řádky [`_Row`](#symbol-053fc2e99d0fbfd2) vznikají podle sloupců, které dotaz opravdu vybral; zbytek čte jako text `routers/report_html.py` a zdroje widgetu přes [`_widget`](#symbol-9945370abe50a403), [`_strip_mc_comments`](#symbol-e0994c16603e9bf2) a [`_cursor_metrics`](#symbol-a34836bbf29f9073). Docstring výslovně uvádí, že textová kontrola widgetu nenahrazuje build. Modul přepisuje `setup_schema` prázdnou fixture [`setup_schema`](#symbol-4524e6ff24535f95) a nenastavuje proměnné prostředí. Konstanty `_ROOT`, `_WIDGET_SRC`, `_MANIFEST` a `_REPORT_HTML` (text šablony načtený při importu modulu) nemají vlastní identitu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-b526b9b8cc3dcc00"></a>
#### 1. Bez krokových dat se nehodnotí

**ID:** `SYMBOL-b526b9b8cc3dcc00` · **Funkce:** `77–89` · **Původní název:** `test_no_step_data_is_not_evaluable`

**Příprava:** [`_detect_exercise_tar`](../backend/report-heatmap-aktivita.md#symbol-7c12ee2e407da998) s prahem 10,0, 30 dny a `db=None`, bez párů a CGM.

**Požadovaný assert contract:** `available` je `False` a `reason` `no_step_data`.

**Meze:** Docstring: do W27 report bez dat kreslil zelenou fajfku. Vazba: [CALC-REPORT-ACTIVE-DAY-TAR](../../technika/report-heatmap-aktivita.md).

<a id="symbol-2b1e8237950987af"></a>
#### 2. Bez krokových dat se nehodnotí ani s předanou session

**ID:** `SYMBOL-2b1e8237950987af` · **Funkce:** `92–104` · **Původní název:** `test_no_step_data_is_not_evaluable_even_when_db_is_passed`

**Příprava:** Stejné vstupy s atrapou `SimpleNamespace(execute=None)` jako `db`; `user_id` a `period_from` `None`.

**Požadovaný assert contract:** `available` je `False`.

**Meze:** Komentář: větev tepu se přeskočí a session se nedotkne; `reason` se zde nekontroluje. Vazba: [CALC-REPORT-ACTIVE-DAY-TAR](../../technika/report-heatmap-aktivita.md).

<a id="symbol-a5e7eefb3d6ee559"></a>
#### 3. Kroková data bez aktivního dne jsou dostupná s nulou

**ID:** `SYMBOL-a5e7eefb3d6ee559` · **Funkce:** `107–120` · **Původní název:** `test_step_data_without_any_active_day_is_available_but_counts_zero`

**Příprava:** [`_detect_exercise_tar`](../backend/report-heatmap-aktivita.md#symbol-7c12ee2e407da998) s prahem 10,0, 30 dny a `db=None`; deset párů z [`_pair`](#symbol-2dabf049506271f7) (1.–10. 8. 2026, 1200 kroků).

**Požadovaný assert contract:** `available` `True`, `exercise_day_count` 0, `reason` `None` a `step_days_pct` větší než 0.

**Meze:** Práh aktivního dne se zde nečetl. Vazba: [CALC-REPORT-ACTIVE-DAY-TAR](../../technika/report-heatmap-aktivita.md).

<a id="symbol-8ee08d8d2e7fa766"></a>
#### 4. Den s nulou kroků je údaj, ne mezera

**ID:** `SYMBOL-8ee08d8d2e7fa766` · **Funkce:** `187–250` · **Původní název:** `test_zero_steps_day_is_data_not_a_gap`

**Příprava:** [`_FakeDB`](#symbol-0713d761e7c76e7d): `garmin_daily_data` pro 1.–6. 8. 2026, první den 0 kroků se svědky `avg_stress` 18 a Body Battery 72 a 15, ostatní dny 6500–8500 kroků; `health_connect_daily` pro první den 8000 kroků; průměry CGM 7,0–7,5; [`calculate_activity_cgm`](../backend/report-wearable-schema.md#symbol-203b392d8e2cd527) od 1. 8. 2026 s prázdnými preferencemi.

**Požadovaný assert contract:** Mezi páry je první den s 0 kroky a zdrojem `garmin`; výsledek má `available` `True` a `n` 6; [`_detect_exercise_tar`](../backend/report-heatmap-aktivita.md#symbol-7c12ee2e407da998) nad těmito páry vrátí `available` `True`.

**Meze:** Komentář popisuje dřívější mrtvou větev testu a rozhodnutí majitele z 18. 9. 2026; resolver [`resolve_daily`](../backend/priorita-wearables.md#symbol-07e6ef1654418e52) se zde nečetl. Vazba: [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md), [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md), [CALC-REPORT-ACTIVE-DAY-TAR](../../technika/report-heatmap-aktivita.md).

<a id="symbol-7322ec2ac8400181"></a>
#### 5. Nula bez svědka propadne na další zdroj

**ID:** `SYMBOL-7322ec2ac8400181` · **Funkce:** `253–282` · **Původní název:** `test_zero_steps_without_witness_falls_through_to_next_source`

**Příprava:** Den 1. 8. 2026: Garmin 0 kroků bez svědků, Health Connect 8000 kroků se svědkem `avg_heart_rate`, CGM 7,4; [`calculate_activity_cgm`](../backend/report-wearable-schema.md#symbol-203b392d8e2cd527).

**Požadovaný assert contract:** Jediný pár má 8000 kroků a zdroj `health_connect`.

**Meze:** Jedna kombinace. Vazba: [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md), [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-10724a4f4f6f249d"></a>
#### 6. Kalorie nezdědily pravidlo nuly

**ID:** `SYMBOL-10724a4f4f6f249d` · **Funkce:** `285–308` · **Původní název:** `test_calories_did_not_inherit_the_zero_rule`

**Příprava:** Konstanty `_ZERO_IS_REAL` a `_ZERO_WITNESS` a [`sources_for`](../backend/priorita-wearables.md#symbol-2cf941c4274f4240) ze `services.wearable_source_priority`.

**Požadovaný assert contract:** `calories` není v `_ZERO_IS_REAL` ani `_ZERO_WITNESS`; `steps` není v `_ZERO_IS_REAL`; pro zdroje a sloupce svědků kroků má model zdroje z `sources_for("steps")` odpovídající atribut.

**Meze:** Obsah konstant se zde nečetl. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-d51d21ac08a6e357"></a>
#### 7. Aktivní den s vysokou glykémií se dál detekuje

**ID:** `SYMBOL-d51d21ac08a6e357` · **Funkce:** `311–326` · **Původní název:** `test_an_active_day_with_high_cgm_is_still_detected`

**Příprava:** [`_detect_exercise_tar`](../backend/report-heatmap-aktivita.md#symbol-7c12ee2e407da998) s prahem 10,0, 30 dny a `db=None`; pár 5. 8. 2026 s 12000 kroky a CGM 14,0 ve 14:30 UTC.

**Požadovaný assert contract:** `available` `True`, `exercise_day_count` 1 a `exercise_tar_count` aspoň 1.

**Meze:** Komentář uvádí okno 14–22 h; to se zde nečetlo. Vazba: [CALC-REPORT-ACTIVE-DAY-TAR](../../technika/report-heatmap-aktivita.md).

<a id="symbol-9f8d86a5c18428b9"></a>
#### 8. Žádné hypo není datová mezera

**ID:** `SYMBOL-9f8d86a5c18428b9` · **Funkce:** `333–340` · **Původní název:** `test_no_hypo_events_is_not_a_data_gap`

**Příprava:** [`calculate_bb_hypo_correlation`](../backend/report-spanek-bb.md#symbol-83abda02c30214f8) s prázdným seznamem hypo epizod a `db=None`.

**Požadovaný assert contract:** `available` `False`, `data_gap` `False` a `reason` neobsahuje `Noste`.

**Meze:** Docstring: dřív se pod nejlepším výsledkem objevila výzva k nošení hodinek. Vazba: [CALC-REPORT-BB-BEFORE-HYPO](../../technika/report-spanek-bb.md).

<a id="symbol-5b00f1a61fc5aad1"></a>
#### 9. Report neukáže zelenou fajfku pro nulu aktivních dnů

**ID:** `SYMBOL-5b00f1a61fc5aad1` · **Funkce:** `351–365` · **Původní název:** `test_report_never_shows_green_check_for_zero_active_days`

**Příprava:** Text `routers/report_html.py` (`_REPORT_HTML`).

**Požadovaný assert contract:** Text obsahuje `elif _ex_tar_day_count == 0:` a jeho první výskyt je před prvním výskytem věty zelené fajfky o nedetekované hyperglykémii po cvičení.

**Meze:** Pořadí v textu šablony, ne vykreslení. Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

<a id="symbol-2325b2098df2c782"></a>
#### 10. Dovětek o nošení hodinek je podmíněný

**ID:** `SYMBOL-2325b2098df2c782` · **Funkce:** `368–373` · **Původní název:** `test_wear_your_watch_advice_is_conditional`

**Příprava:** Text `_REPORT_HTML`.

**Požadovaný assert contract:** Text obsahuje `bb_hypo.get("data_gap", True)`.

**Meze:** Textová kontrola šablony. Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

<a id="symbol-d9f4f6822e6b9226"></a>
#### 11. Každou metriku hodinek server zná

**ID:** `SYMBOL-d9f4f6822e6b9226` · **Funkce:** `389–404` · **Původní název:** `test_every_metric_the_watch_sends_is_known_to_the_server`

**Příprava:** Seznam z [`_cursor_metrics`](#symbol-a34836bbf29f9073) a `BATCH_METRICS` routeru.

**Požadovaný assert contract:** Seznam hodinek není prázdný a žádná jeho metrika v `BATCH_METRICS` nechybí.

**Meze:** Docstring: právě tato mezera tiše zahazovala `resting_heart_rate`. Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

<a id="symbol-338b733eeb198c80"></a>
#### 12. W27 přidal vzdálenost a aktivní minuty

**ID:** `SYMBOL-338b733eeb198c80` · **Funkce:** `407–412` · **Původní název:** `test_w27_added_distance_and_active_minutes`

**Příprava:** Seznam z [`_cursor_metrics`](#symbol-a34836bbf29f9073).

**Požadovaný assert contract:** Seznam obsahuje `distance` a `active_minutes`.

**Meze:** Textová kontrola zdroje widgetu. Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

<a id="symbol-702a4cf8096815e7"></a>
#### 13. Vzdálenost se převádí z centimetrů

**ID:** `SYMBOL-702a4cf8096815e7` · **Funkce:** `415–423` · **Původní název:** `test_distance_is_converted_from_centimeters`

**Příprava:** Text `GlucoBiteSamples.mc`, 400 znaků za `if (info has :distance)`.

**Požadovaný assert contract:** Úsek obsahuje `/ 100`.

**Meze:** Že `ActivityMonitor.Info.distance` je v centimetrech, tvrdí docstring. Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

<a id="symbol-c4e4bf07192086ad"></a>
#### 14. Sonda zná každou sbíranou metriku

**ID:** `SYMBOL-c4e4bf07192086ad` · **Funkce:** `430–440` · **Původní název:** `test_probe_covers_every_collected_metric`

**Příprava:** Text `GlucoBiteProbe.mc` a seznam z [`_cursor_metrics`](#symbol-a34836bbf29f9073).

**Požadovaný assert contract:** Každá metrika seznamu je v textu sondy v uvozovkách.

**Meze:** Textová kontrola zdroje widgetu. Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

<a id="symbol-822c392a04cbd911"></a>
#### 15. Nula se na hodinkách nepovažuje za chybějící

**ID:** `SYMBOL-822c392a04cbd911` · **Funkce:** `447–454` · **Původní název:** `test_zero_is_never_treated_as_missing_on_the_watch`

**Příprava:** 600 znaků za `function _addSingle(` v `GlucoBiteSamples.mc`.

**Požadovaný assert contract:** Úsek obsahuje `if (value == null) { return; }` a neobsahuje `value == 0`.

**Meze:** Pevné okno 600 znaků. Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

<a id="symbol-3d0d619fe2104fe2"></a>
#### 16. Sonda hlásí vzorek i při nulové hodnotě

**ID:** `SYMBOL-3d0d619fe2104fe2` · **Funkce:** `457–491` · **Původní název:** `test_probe_reports_a_sample_even_when_the_value_is_zero`

**Příprava:** Text `GlucoBiteProbe.mc` bez řádkových komentářů ([`_strip_mc_comments`](#symbol-e0994c16603e9bf2)).

**Požadovaný assert contract:** Text vyhovuje výrazu `val != null` nebo `stepsVal != null`; neobsahuje `stepsVal > 0`, `distVal > 0`, `amVal > 0`, `respVal > 0`, `floorsVal > 0` ani `val > 0`.

**Meze:** Komentář popisuje opravu mrtvého testu z 10. 9. 2026. Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

<a id="symbol-afaa1247e0b1e1d6"></a>
#### 17. Pole aktivity se čtou jednotlivě

**ID:** `SYMBOL-afaa1247e0b1e1d6` · **Funkce:** `494–508` · **Původní název:** `test_activity_fields_are_read_one_by_one`

**Příprava:** Tělo `function _toEntry(` v `GlucoBiteActivities.mc` až po komentář `//! Vzdálenost`.

**Požadovaný assert contract:** Tělo obsahuje aspoň pět výskytů `try {`, `meters = _distance(item, duration)` a návrat `[start, end, duration, sport, subSport, meters]`.

**Meze:** Komentář na ř. 502 uvádí, že vlastní `try/catch` má každé ze čtyř polí; kód na ř. 503 požaduje aspoň pět bloků `try`. Platí kód (FIND-D3-1682). Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

<a id="symbol-2f1e6b245ad6a64e"></a>
#### 18. Zahozená neúplná aktivita se počítá

**ID:** `SYMBOL-2f1e6b245ad6a64e` · **Funkce:** `511–519` · **Původní název:** `test_dropped_incomplete_activity_is_counted_not_silent`

**Příprava:** Text `GlucoBiteActivities.mc` a `GlucoBiteDiagView.mc`.

**Požadovaný assert contract:** První obsahuje `SKIP_COUNT_KEY = "act_skip_n"` a aspoň třikrát `_bump(SKIP_COUNT_KEY, 1)`; druhý obsahuje `"act_skip_n"`.

**Meze:** Textová kontrola zdroje widgetu. Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

<a id="symbol-b04794fdd4372826"></a>
#### 19. Odpárování smaže i nové počítadlo

**ID:** `SYMBOL-b04794fdd4372826` · **Funkce:** `522–551` · **Původní název:** `test_cursor_reset_clears_the_new_diagnostic_key`

**Příprava:** Text `GlucoBiteDiagView.mc` za značkou „Provozní stopa“: pole `deleteKeys([` až po `]);`.

**Požadovaný assert contract:** Značka je v textu, pole existuje, je uzavřené a obsahuje `"act_skip_n"`.

**Meze:** Komentář popisuje opravu z 10. 9. 2026 (dřív pevné okno 1200 znaků). Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

<a id="symbol-25aed79c148e46b4"></a>
#### 20. Verze manifestu odpovídá konstantě widgetu

**ID:** `SYMBOL-25aed79c148e46b4` · **Funkce:** `554–612` · **Původní název:** `test_manifest_version_matches_widget_version_constant`

**Příprava:** Text `manifest.xml`, `GlucoBiteCurrent.mc` a `GlucoBiteDiagView.mc`.

**Požadovaný assert contract:** V manifestu se najde verze aplikace za `minApiLevel`; literál `WIDGET_VERSION = "x.y.z"` je aspoň v jednom ze dvou souborů a nalezené literály se shodují; `GlucoBiteDiagView.mc` obsahuje `WIDGET_VERSION =` (literál nebo alias); verze manifestu se rovná literálu.

**Meze:** Komentář popisuje opravu mrtvého testu z 10. 9. 2026 a dvě různé binárky 1.25.0 z 9. 9. 2026. Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

<a id="symbol-b8c2a343cab250af"></a>
#### 21. `minApiLevel` sedí na obě cílová zařízení

**ID:** `SYMBOL-b8c2a343cab250af` · **Funkce:** `615–626` · **Původní název:** `test_min_api_level_fits_both_target_devices`

**Příprava:** Text `manifest.xml`.

**Požadovaný assert contract:** Manifest má `minApiLevel`; pokud mezi produkty je `venusq2` (atribut `id`), je úroveň nejvýš 5.0.0.

**Meze:** Stropy Connect IQ 5.0 a 6.0 pro Venu Sq 2 a fenix 8 uvádí docstring. Vazba: bez CALC karty (případ kontroluje text zdroje widgetu, manifestu nebo šablony, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-garmin-w27-record-level-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_garmin_w27_record_level_2026_08.py` · **Umístění:** `1–626` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vyjmenovává body A až E („ptej se na záznam, ne na zařízení“ a nula není chybějící hodnota) a upozorňuje, že textová kontrola widgetu není náhrada buildu. Importuje `asyncio`, `re`, `Path`, `SimpleNamespace`, `pytest` a z `routers.export_report` [`_detect_exercise_tar`](../backend/report-heatmap-aktivita.md#symbol-7c12ee2e407da998), [`calculate_activity_cgm`](../backend/report-wearable-schema.md#symbol-203b392d8e2cd527) a [`calculate_bb_hypo_correlation`](../backend/report-spanek-bb.md#symbol-83abda02c30214f8). Nemá `pytestmark`.

<a id="symbol-4524e6ff24535f95"></a>
#### `setup_schema`

**ID:** `SYMBOL-4524e6ff24535f95` · **Umístění:** `40–42` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-65cfa0c781b9eded"></a>
#### `_run`

**ID:** `SYMBOL-65cfa0c781b9eded` · **Umístění:** `45–46` · **Role:** pomocná definice

Vstup: korutina; spustí ji přes `asyncio.run` a vrátí výsledek. Podle výskytu jména ve zdroji ho používá 7 z 21 případů modulu (č. 1, 2, 3, 4, 5, 7, 8).

<a id="symbol-9945370abe50a403"></a>
#### `_widget`

**ID:** `SYMBOL-9945370abe50a403` · **Umístění:** `54–55` · **Role:** pomocná definice

Vstup: jméno souboru. Vrátí text souboru ze zdrojové složky widgetu `garmin-widget/GlucoBiteWidget/source`. Podle výskytu jména ve zdroji ho používá 8 z 21 případů modulu (č. 13, 14, 15, 16, 17, 18, 19, 20); dále helper [`_cursor_metrics`](#symbol-a34836bbf29f9073).

<a id="symbol-e0994c16603e9bf2"></a>
#### `_strip_mc_comments`

**ID:** `SYMBOL-e0994c16603e9bf2` · **Umístění:** `58–65` · **Role:** pomocná definice

Vstup: zdroj Monkey C. Na řádcích odstraní text od `//` do konce. Docstring: projekt zakázané vzory v komentářích popisuje. Podle výskytu jména ve zdroji ho používá 1 z 21 případů modulu (č. 16).

<a id="symbol-2dabf049506271f7"></a>
#### `_pair`

**ID:** `SYMBOL-2dabf049506271f7` · **Umístění:** `68–70` · **Role:** pomocná definice

Vstupy: den, kroky a průměr CGM (výchozí 7,0). Vrátí pár se zdrojem kroků `garmin`. Podle výskytu jména ve zdroji ho používají 2 z 21 případů modulu (č. 3, 7).

<a id="symbol-053fc2e99d0fbfd2"></a>
#### `_Row`

**ID:** `SYMBOL-053fc2e99d0fbfd2` · **Umístění:** `133–145` · **Role:** pomocná definice

Třída řádku, který jde číst indexem i jménem (podtřída `tuple`; docstring: jako SQLAlchemy). Podle výskytu jména ve zdroji ho žádný z 21 případů modulu nevolá přímo; používá ho helper [`_FakeDB`](#symbol-0713d761e7c76e7d).

<a id="symbol-bef63e7e0d9a0692"></a>
#### `_Row.__new__` (metoda)

**ID:** `SYMBOL-bef63e7e0d9a0692` · **Umístění:** `136–139` · **Role:** pomocná definice · **Vlastník:** [`_Row`](#symbol-053fc2e99d0fbfd2)

Vstupy: klíče a slovník dat. Vytvoří n-tici hodnot v pořadí klíčů (chybějící `None`) a uloží seznam klíčů.

<a id="symbol-652ae98b570285c2"></a>
#### `_Row.__getattr__` (metoda)

**ID:** `SYMBOL-652ae98b570285c2` · **Umístění:** `141–145` · **Role:** pomocná definice · **Vlastník:** [`_Row`](#symbol-053fc2e99d0fbfd2)

Vrátí hodnotu podle pozice jména v klíčích; neznámé jméno vyhodí `AttributeError`.

<a id="symbol-9a761c2e534afd42"></a>
#### `_FakeResult`

**ID:** `SYMBOL-9a761c2e534afd42` · **Umístění:** `148–156` · **Role:** pomocná definice

Třída falešného výsledku s řádky. Podle výskytu jména ve zdroji ho žádný z 21 případů modulu nevolá přímo; používá ho helper [`_FakeDB`](#symbol-0713d761e7c76e7d).

<a id="symbol-8eec32308a38c45f"></a>
#### `_FakeResult.__init__` (metoda)

**ID:** `SYMBOL-8eec32308a38c45f` · **Umístění:** `149–150` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-9a761c2e534afd42)

Uloží seznam řádků.

<a id="symbol-4ac13702a2b76518"></a>
#### `_FakeResult.all` (metoda)

**ID:** `SYMBOL-4ac13702a2b76518` · **Umístění:** `152–153` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-9a761c2e534afd42)

Vrátí kopii seznamu řádků.

<a id="symbol-354e5bc3380a83cc"></a>
#### `_FakeResult.fetchall` (metoda)

**ID:** `SYMBOL-354e5bc3380a83cc` · **Umístění:** `155–156` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-9a761c2e534afd42)

Vrátí kopii seznamu řádků.

<a id="symbol-0713d761e7c76e7d"></a>
#### `_FakeDB`

**ID:** `SYMBOL-0713d761e7c76e7d` · **Umístění:** `159–184` · **Role:** pomocná definice

Třída minimální náhrady `AsyncSession` (docstring). Data se zadávají jako tabulka → seznam řádků; řádky se skládají podle sloupců, které dotaz vybral (`selected_columns`), aby falešná session nevracela, oč si dotaz neřekl. Podle výskytu jména ve zdroji ho používají 2 z 21 případů modulu (č. 4, 5).

<a id="symbol-c063aa5ceffe4cc8"></a>
#### `_FakeDB.__init__` (metoda)

**ID:** `SYMBOL-c063aa5ceffe4cc8` · **Umístění:** `172–174` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-0713d761e7c76e7d)

Vstup: mapa tabulka → řádky; založí prázdný seznam `seen`.

<a id="symbol-ba0bf7326b1e992c"></a>
#### `_FakeDB.execute` (metoda)

**ID:** `SYMBOL-ba0bf7326b1e992c` · **Umístění:** `176–184` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-0713d761e7c76e7d)

Asynchronní. Vezme text dotazu a klíče vybraných sloupců; pro první tabulku, jejíž jméno je v textu, zaznamená dvojici tabulka a klíče a vrátí [`_FakeResult`](#symbol-9a761c2e534afd42) s řádky [`_Row`](#symbol-053fc2e99d0fbfd2); jinak zaznamená `?` a vrátí prázdný výsledek.

<a id="symbol-a34836bbf29f9073"></a>
#### `_cursor_metrics`

**ID:** `SYMBOL-a34836bbf29f9073` · **Umístění:** `380–386` · **Role:** pomocná definice

Bez vstupu. Z `GlucoBiteCursors.mc` vyřízne blok `const METRICS = [` po `];`, odstraní řádkové komentáře a vrátí řetězce z malých písmen, číslic a podtržítek v uvozovkách. Podle výskytu jména ve zdroji ho používají 3 z 21 případů modulu (č. 11, 12, 14).

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce a třídy (včetně metod tříd) mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-92af2b26aff5080b"></a>`SYMBOL-92af2b26aff5080b` · 286 | `test_cleanup_pouzije_zonu_kazdeho_pacienta_a_prahu_pro_ostatni.lambda#1`, náhrada `cleanup_tasks.AsyncSessionLocal` přes `monkeypatch.setattr` | [případ 1.11 `test_cleanup_pouzije_zonu_kazdeho_pacienta_a_prahu_pro_ostatni`](#symbol-ef426adb07fb6da6) | Bez vstupu vrátí falešnou session případu. |
| <a id="symbol-f36c4892ec60b0f3"></a>`SYMBOL-f36c4892ec60b0f3` · 304 | `test_cleanup_bez_kandidatu_nic_nemaze_a_nespadne.lambda#1`, náhrada `cleanup_tasks.AsyncSessionLocal` přes `monkeypatch.setattr` | [případ 1.12 `test_cleanup_bez_kandidatu_nic_nemaze_a_nespadne`](#symbol-842b350e85812075) | Bez vstupu vrátí falešnou session případu. |
| <a id="symbol-bf243aa4287ea718"></a>`SYMBOL-bf243aa4287ea718` · 312 | `test_cleanup_vypnuty_kdyz_dny_nula.lambda#1`, náhrada `cleanup_tasks.AsyncSessionLocal` přes `monkeypatch.setattr` | [případ 1.13 `test_cleanup_vypnuty_kdyz_dny_nula`](#symbol-11021d05c169363e) | Bez vstupu vrátí falešnou session případu. |
| <a id="symbol-0d998bcb443f5e02"></a>`SYMBOL-0d998bcb443f5e02` · 165 | `test_cleanup_maze_jen_dny_ktere_rollup_v_zone_pacienta_uz_ma.lambda#1`, náhrada `cleanup_tasks.AsyncSessionLocal` přes `monkeypatch.setattr` | [případ 2.5 `test_cleanup_maze_jen_dny_ktere_rollup_v_zone_pacienta_uz_ma`](#symbol-e69c94b65ec7a941) | Bez vstupu vrátí novou instanci vnořené třídy `_Ctx` případu. |
| <a id="symbol-5caeb9f5da54a830"></a>`SYMBOL-5caeb9f5da54a830` · 194 | `test_cleanup_nesmaze_kdyz_rollup_existuje_jen_pro_jiny_den.lambda#1`, náhrada `cleanup_tasks.AsyncSessionLocal` přes `monkeypatch.setattr` | [případ 2.6 `test_cleanup_nesmaze_kdyz_rollup_existuje_jen_pro_jiny_den`](#symbol-c2db0f8f59615ccc) | Bez vstupu vrátí novou instanci vnořené třídy `_Ctx` případu. |
| <a id="symbol-2640d5f3e85f92c5"></a>`SYMBOL-2640d5f3e85f92c5` · 225 | `_run_probe.lambda#1`, náhrada `admin_dashboard_service._utcnow` přes `monkeypatch.setattr` | [helper modulu 5 `_run_probe`](#symbol-497c3066d1bfc157) | Bez vstupu vrátí `NOW`. |
| <a id="symbol-a44219db1c786d63"></a>`SYMBOL-a44219db1c786d63` · 243 | `_run_probe.lambda#1`, náhrada `admin_dashboard_service._utcnow` přes `monkeypatch.setattr` | [helper modulu 8 `_run_probe`](#symbol-3ee09163101b8ced) | Bez vstupu vrátí `NOW`. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „všechny“, „bit-identické“ nebo „nejdůležitější test“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Řada případů ověřuje produkční kód jen textovou přítomností výrazu ve zdroji (`inspect.getsource`, `ast`, čtení migrace, šablony nebo zdroje widgetu), ne jeho během; meze to uvádějí. Session jsou často falešné a odpovídají podle textu SQL; skutečný plán dotazů ani chování PostgreSQL (kromě modulu 2) se tím neověřují. Tvrzení o produkčním chování (konstanty, prahy, seznamy metrik, texty) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 360 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, prohlížeč, zařízení ani build widgetu. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01. Produkční moduly `services/garmin_service.py`, `cleanup_tasks.py`, `routers/garmin_ciq.py`, `services/cgm_window_stats.py`, `services/garmin_metric_freshness.py`, `services/garmin_ciq_reject_stats.py`, `services/garmin_pair_service.py`, `middleware/rate_limit.py`, `routers/export_report.py`, `routers/report_html.py`, `services/wearable_source_priority.py` a `services/model_b_context.py`, migrace 0063 a 0078 ani zdroje widgetu se zde nově nečetly; odkazy vedou na jejich přijaté reference. Testový modul `test_garmin_widget_v2_2026_08.py`, z něhož modul 8 importuje fixture a helper, se v tomto balíku nečetl. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
