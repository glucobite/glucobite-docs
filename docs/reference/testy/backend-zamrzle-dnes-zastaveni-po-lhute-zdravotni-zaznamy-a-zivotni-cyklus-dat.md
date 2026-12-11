# Testy backendu: zamrzlé „dnes“, zastavení po lhůtě souhlasu, zdravotní záznamy a životní cyklus dat

**Vlastník oblasti:** vývoj / serverové testy životního cyklu dat a souhlasů: kotva „dnes“ v testu denního rollupu, zastavení zpracování po lhůtě pro opětovný souhlas (varianta C3), zdravotní záznamy (tlak, zásoby, dokumenty, fotky jídel) a životní cyklus dat (deaktivace, smazání účtu, výmaz artefaktů, deník odvolání, Libre P10, účtenky zásob).  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_zamrzle_dnes_2026_09_21.py` | `d67c3bbf2bee0fb4550702bdf5c42f7bbd6cac87c1aca74ed6558db6ed77f6d7` | 51 |
| `backend/tests/test_zastaveni_po_lhute_2026_09_18.py` | `40a82ab36676fe3811bff10f4be92eec6afca67ac995de86a99c8131c4141199` | 404 |
| `backend/tests/test_zdravotni_zaznamy_2026_09_2x.py` | `e0f222e55adf8c991d08f7230ecbd40dcbba7bd216b15291cf239d107f33403c` | 474 |
| `backend/tests/test_zivotni_cyklus_dat_2026_09_2x.py` | `eca6cc49bf954d9d3c56dd126229ebd0dd8ac698b4cef0627c0987943c12c3c8` | 665 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Souhlasy: lhůta](../backend/souhlasy-lhuta.md) · [Zásoby](../backend/zasoby.md) · [Laboratoře](../backend/laboratore.md) · [Vlastní data](../backend/vlastni-data.md) · [Deník odvolání](../backend/denik-odvolani.md)

Čtyři serverové testové moduly ze září 2026 hlídají kotvu „dnes“ v cizím testu denního rollupu, zastavení zpracování po lhůtě pro opětovný souhlas (audit varianty C3), zdravotní záznamy z auditu V4-G a životní cyklus dat z auditu V5-B. Většina případů běží nad testovací databází PostgreSQL z conftestu, část přes HTTP klienta testovací aplikace. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o souhlasech a životním cyklu dat

Testy nedokládají, že produkční server se tak dnes chová, ani klinickou správnost. Dokládají jen, co by služby, routery a úlohy vrátily nad syntetickými účty, zásobami a soubory v testovací databázi a dočasném adresáři. Příklady:

- [Modul 2, případ 3](#symbol-9a5bbcf05fdc0854): účely `care_analytics` a `third_party_integrations` se nezastaví ani při zapnutém přepínači.
- [Modul 2, případ 5](#symbol-25defb5664f9e109): souhlas na verzi 4 při aktivní verzi 5 staré 15 dní je při lhůtě 10 dní 5 dní po lhůtě a zpracování se zastaví.
- [Modul 2, případ 11](#symbol-3d67158120e7265e): tréninková množina vlastní cestou také vyřadí účet po lhůtě.
- [Modul 3, případ 1](#symbol-66c90b331b3bfdfd): úprava tlaku na neplatný pár vrátí 422 a uložené 130/80 mmHg se nezmění.
- [Modul 3, případ 4](#symbol-c4a6df9366361eba): nulová zásoba inzulinu je nízká i bez známé spotřeby.
- [Modul 3, případ 8](#symbol-28278e741a0d2a90): odběr zásoby se stejným klíčem idempotence odečte jen jednou.
- [Modul 3, případ 19](#symbol-6873d24a3c126ab1): chyba mazání souboru dokumentu vrátí 503 a řádek zůstane k opakování.
- [Modul 4, případ 1](#symbol-03e58bccddddf5c2): deaktivovaný účet synchronizace Dexcom přeskočí.
- [Modul 4, případ 6](#symbol-c6d7c274a4badbf2): selhání mazání souborů se v odpovědi nehlásí jako smazáno.
- [Modul 4, případ 13](#symbol-22a3d1104bf1fcab): přehrání deníku odvolání po simulované obnově znovu potlačí subjekt.

Produkční služby, routery, úlohy, migrace a skript přehrání se zde nečetly; odkazy vedou na jejich přijaté reference. Věty docstringů o tom, co „dnes spadne“, popisují stav před opravou; test ho nedokládá.

V souborech je 118 evidovaných identit: 66 terminálních test cases, 46 vlastních pomocných definic (22 definic nejvyšší úrovně včetně fixture a tříd, 9 metod tříd a 15 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 2 vnořené lambdy (0 v případech, 2 v helperech) a 4 registrační kořeny (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie (mmol/l) ani dávky inzulinu (U) v těchto testech nevystupují; inzulin se objevuje jen jako zásoba v kusech s prahem ve dnech (kapacita kusu v U podle přijaté reference [výdrže zásob](../../medicina/vydrz-zasob.md)). Tlak je v mmHg, zásoby v kusech, lhůty a stáří verzí ve dnech, čas v minutách a dnech. Čísla v testech jsou syntetická vstupní data nebo očekávané výsledky; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-SUPPLY-DAYS](../../medicina/vydrz-zasob.md) — výdrž zásob a příznak nízké zásoby (modul 3).

Ostatní případy kontrolují souhlasy, odpovědi API, idempotenci, migrace, mazání, deník a logy, ne výpočet popsaný kartou, a uvádějí důvod bez karty. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_zamrzle_dnes_2026_09_21.py`

**Zdroj:** `backend/tests/test_zamrzle_dnes_2026_09_21.py`

Serverový modul z 21. 9. 2026 hlídá podle docstringu „zamrzlé dnes“: test, který drží pravdu jen v den, kdy byl napsán. Docstring popisuje empirické hledání s posunutými hodinami (`libfaketime`, posun o 400 a 1100 dní) a jediný nalezený odpočet: modul `test_wearable_daily_rollup_db_2026_08.py` měl pevný den `_DAY` proti agregaci [`aggregate_realtime_to_daily`](../backend/garmin-denni-souhrny.md#symbol-96847e258b5850e0) s oknem 30 dní počítaným od skutečného teď; oprava je kotva na `now()`. Modul importuje tento cizí testový modul jako `rollup` a čte jeho konstantu `_DAY`. Konstanta `_ROLLUP_WINDOW_DAYS` (30 dní) nemá vlastní identitu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-c01ce1b4cd30661d"></a>
#### 1. Den rollup testu leží v okně agregace od dneška

**ID:** `SYMBOL-c01ce1b4cd30661d` · **Funkce:** `44–51` · **Původní název:** `test_den_v_rollup_testu_je_ukotveny_na_now_a_lezi_v_oknu_agregace`

**Příprava:** Bez fixture; dnešní datum v UTC z `datetime.now` a konstanta `rollup._DAY` cizího testového modulu (bez přijaté reference; z cizího modulu se zde vyhledal jen řádek s definicí `_DAY`).

**Požadovaný assert contract:** Stáří `_DAY` ve dnech od dneška je aspoň 0 a menší než 30.

**Meze:** Test nevolá produkční agregaci ani databázi; okno 30 dní je vlastní konstanta modulu převzatá z komentáře, ne hodnota čtená z produkčního kódu. Tvar kotvy (pevné datum, nebo výraz od `now()`) test nečte: pevné datum by odhalil až ve chvíli, kdy vypadne z 30denního okna nebo leží v budoucnosti. Vazba: bez CALC karty (případ kontroluje kotvu data v jiném testovém modulu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-zamrzle-dnes-2026-09-21"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_zamrzle_dnes_2026_09_21.py` · **Umístění:** `1–51` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: nález z 18. 9. 2026 (test s pevným `_NOW` spadl beze změny kódu), postup hledání z 21. 9. 2026 a návod k zopakování pod `libfaketime` na Linuxu. Importuje `datetime`, `timezone` a cizí testový modul jako `rollup`.

## Modul 2: `test_zastaveni_po_lhute_2026_09_18.py`

**Zdroj:** `backend/tests/test_zastaveni_po_lhute_2026_09_18.py`

Serverový modul z 18. 9. 2026 hlídá podle docstringu variantu C3: zastavení zpracování po lhůtě pro opětovný souhlas s novým zněním a celý řetěz přepínač → výpočet → brána → appka. Docstring jmenuje čtyři pasti: zastavení nesmí umlčet alarm (`care_analytics` a `third_party_integrations` se nesmějí zastavit), `model_training` jde mimo `has_consent`, vypnutý přepínač nesmí změnit chování ani počet dotazů do databáze a zastavení nesmí být tiché (`GET /api/v1/consents` nese `zastavene_ucely`). Případy volají [`je_zastaveny`](../backend/souhlasy-lhuta.md#symbol-57f4db905a7466ee), [`zastavene_ucely`](../backend/souhlasy-lhuta.md#symbol-04c9bd387044d7b1), [`smi_se_zastavit`](../backend/souhlasy-lhuta.md#symbol-bffcb1f609d6c0a5), [`has_consent`](../backend/souhlasy-sluzba.md#symbol-e65ab562339f691a) služby [`ConsentService`](../backend/souhlasy-sluzba.md#symbol-4940d242b7ec2259), [`eligible_training_user_ids`](../backend/souhlasy-brany.md#symbol-25425b3d816a407a) a [`get_consents`](../backend/souhlasy-router.md#symbol-8742021a0a60d0cd); nastavení `reconsent_zastavit_po_lhute` a `reconsent_lhuta_dnu` mění přes `monkeypatch` na objektu `config.settings`. Konstanta `_NYNI` (čas importu v UTC) nemá vlastní identitu. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy mají `@pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-0c4c8f13878a519a"></a>
#### 1. Vypnutý přepínač: žádný přístup k databázi

**ID:** `SYMBOL-0c4c8f13878a519a` · **Funkce:** `74–81` · **Dekorátor:** ř. 73 · **Původní název:** `test_pri_vypnutem_prepinaci_se_nesahne_na_databazi`

**Příprava:** Fixture `monkeypatch`; přepínač `reconsent_zastavit_po_lhute` vypnutý; místo session atrapa [`_FalesnaDb`](#symbol-23bec13ba0adb818), uživatel 1.

**Požadovaný assert contract:** [`je_zastaveny`](../backend/souhlasy-lhuta.md#symbol-57f4db905a7466ee) pro `model_training` vrátí `zastaveno` False a [`zastavene_ucely`](../backend/souhlasy-lhuta.md#symbol-04c9bd387044d7b1) vrátí prázdný slovník, aniž by se volání dotkla atributu atrapy (jinak by atrapa vyvolala `SahloSeNaDatabazi`, která není `Exception`).

**Meze:** Docstring: past 3, nasazení nesmí změnit ani počet dotazů. Případ dokládá jen to, že se volání neobrátí na session; dotazy jinde nepočítá. Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

<a id="symbol-830cf6e406574173"></a>
#### 2. Bez stanovené lhůty se nezastavuje

**ID:** `SYMBOL-830cf6e406574173` · **Funkce:** `85–94` · **Dekorátor:** ř. 84 · **Původní název:** `test_bez_stanovene_lhuty_se_taky_nesahne_na_databazi`

**Příprava:** Fixture `monkeypatch`; přepínač zapnutý, lhůta `None`; atrapa [`_FalesnaDb`](#symbol-23bec13ba0adb818), uživatel 1.

**Požadovaný assert contract:** [`zastavene_ucely`](../backend/souhlasy-lhuta.md#symbol-04c9bd387044d7b1) vrátí prázdný slovník bez přístupu k atrapě.

**Meze:** Docstring: neznámá lhůta neznamená nulu ani „ano“. `je_zastaveny` se zde nevolá. Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

<a id="symbol-9a5bbcf05fdc0854"></a>
#### 3. Alarmový účel se nezastaví ani při zapnutém přepínači

**ID:** `SYMBOL-9a5bbcf05fdc0854` · **Funkce:** `103–120` · **Dekorátor:** ř. 101–102 · **Původní název:** `test_alarmovy_ucel_se_nezastavi_ani_pri_zapnutem_prepinaci`

**Příprava:** Parametrizace `ucel` přes `care_analytics` a `third_party_integrations`; fixture `monkeypatch`; přepínač zapnutý, lhůta 10 dní; atrapa [`_FalesnaDb`](#symbol-23bec13ba0adb818), uživatel 1.

**Požadovaný assert contract:** [`je_zastaveny`](../backend/souhlasy-lhuta.md#symbol-57f4db905a7466ee) vrátí `zastaveno` False, bez přístupu k atrapě.

**Meze:** Docstring ho označuje za nejdůležitější test souboru; filtr jmenného seznamu podle něj stojí před dotazem do databáze. Hláška assertu varuje, že zastavení by vypnulo noční alarmy hypoglykémie; alarmy ani příjem glykémií případ nespouští. Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

<a id="symbol-efad6071ee6f8808"></a>
#### 4. Neznámý účel se nezastaví

**ID:** `SYMBOL-efad6071ee6f8808` · **Funkce:** `124–131` · **Dekorátor:** ř. 123 · **Původní název:** `test_neznamy_ucel_se_nezastavi`

**Příprava:** Fixture `monkeypatch`; přepínač zapnutý, lhůta 10 dní; atrapa [`_FalesnaDb`](#symbol-23bec13ba0adb818), uživatel 1, účel `ucel_z_budoucna`.

**Požadovaný assert contract:** [`je_zastaveny`](../backend/souhlasy-lhuta.md#symbol-57f4db905a7466ee) vrátí `zastaveno` False.

**Meze:** Docstring: co není jmenovitě povolené, je zakázané. Jen tento jeden neznámý účel. Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

<a id="symbol-25defb5664f9e109"></a>
#### 5. Po lhůtě se zpracování opravdu zastaví

**ID:** `SYMBOL-25defb5664f9e109` · **Funkce:** `185–196` · **Dekorátor:** ř. 184 · **Původní název:** `test_po_lhute_se_opravdu_zastavi`

**Příprava:** Fixture `db` a `monkeypatch`; přepínač zapnutý, lhůta 10 dní; situace z [`_vyrob_situaci`](#symbol-77498b4aa14ad816) pro uživatele 4242 a `model_training`: souhlas udělený na verzi 4, aktivní verze 5 vznikla před 15 dny.

**Požadovaný assert contract:** [`je_zastaveny`](../backend/souhlasy-lhuta.md#symbol-57f4db905a7466ee) vrátí `zastaveno` True, `dnu_po_lhute` 5 (hláška: 15 dní od vydání verze, lhůta 10) a `duvod` obsahuje slovo „potvrzení“.

**Meze:** Docstring: pozitivní případ souboru. Jen tato kombinace dnů. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

<a id="symbol-d0a06c80e888125f"></a>
#### 6. V den lhůty ještě není po lhůtě

**ID:** `SYMBOL-d0a06c80e888125f` · **Funkce:** `200–216` · **Dekorátor:** ř. 199 · **Původní název:** `test_v_den_lhuty_jeste_neni_po_lhute`

**Příprava:** Fixture `db` a `monkeypatch`; přepínač zapnutý, lhůta 10 dní; situace z [`_vyrob_situaci`](#symbol-77498b4aa14ad816) pro uživatele 4243 a `labs_docs_processing`: verze 4 proti aktivní 5, aktivní verze vznikla před 10 dny.

**Požadovaný assert contract:** [`je_zastaveny`](../backend/souhlasy-lhuta.md#symbol-57f4db905a7466ee) vrátí `zastaveno` False.

**Meze:** Docstring: práh je ostře větší, stejně jako v dohledu; dohledové centrum případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

<a id="symbol-20445bc5bbd1eb0b"></a>
#### 7. Potvrzený na aktuální znění se nezastaví

**ID:** `SYMBOL-20445bc5bbd1eb0b` · **Funkce:** `220–231` · **Dekorátor:** ř. 219 · **Původní název:** `test_kdo_je_potvrzeny_na_aktualni_zneni_se_nezastavi`

**Příprava:** Fixture `db` a `monkeypatch`; přepínač zapnutý, lhůta 10 dní; situace z [`_vyrob_situaci`](#symbol-77498b4aa14ad816) pro uživatele 4244 a `crash_reports`: souhlas i aktivní verze 5, verze vznikla před 400 dny.

**Požadovaný assert contract:** [`je_zastaveny`](../backend/souhlasy-lhuta.md#symbol-57f4db905a7466ee) vrátí `zastaveno` False.

**Meze:** Jen shoda verzí. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

<a id="symbol-d278b8fb98fa3305"></a>
#### 8. Kdo souhlas nikdy nedal, není zastavený po lhůtě

**ID:** `SYMBOL-d278b8fb98fa3305` · **Funkce:** `235–257` · **Dekorátor:** ř. 234 · **Původní název:** `test_kdo_souhlas_nikdy_nedal_neni_zastaveny`

**Příprava:** Fixture `db` a `monkeypatch`; přepínač zapnutý, lhůta 10 dní; přímo vložená aktivní `ConsentVersion` pro `crash_reports` verze 9 vzniklá před 99 dny, bez uživatele a bez souhlasu; uživatel 999 111.

**Požadovaný assert contract:** [`je_zastaveny`](../backend/souhlasy-lhuta.md#symbol-57f4db905a7466ee) vrátí `zastaveno` False.

**Meze:** Docstring: chybějící souhlas není zastavení po lhůtě a appka má pro něj jinou hlášku; hlášky appky případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

<a id="symbol-c93378c4d333841c"></a>
#### 9. Brána `has_consent` honoruje zastavení

**ID:** `SYMBOL-c93378c4d333841c` · **Funkce:** `265–291` · **Dekorátor:** ř. 264 · **Původní název:** `test_has_consent_vrati_false_kdyz_je_ucel_zastaveny`

**Příprava:** Fixture `db` a `monkeypatch`; situace z [`_vyrob_situaci`](#symbol-77498b4aa14ad816) pro uživatele 4245 a `analytics_diagnostics` (verze 4 proti 5, před 30 dny); služba [`ConsentService`](../backend/souhlasy-sluzba.md#symbol-4940d242b7ec2259) nad session.

**Požadovaný assert contract:** Při vypnutém přepínači vrátí [`has_consent`](../backend/souhlasy-sluzba.md#symbol-e65ab562339f691a) True; po zapnutí přepínače s lhůtou 10 dní vrátí False.

**Meze:** Docstring: chybějící zapojení brány z rána 18. 9. 2026. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

<a id="symbol-578ac7bdb3d0bf21"></a>
#### 10. Brána nezastaví alarmový účel ani po lhůtě

**ID:** `SYMBOL-578ac7bdb3d0bf21` · **Funkce:** `295–311` · **Dekorátor:** ř. 294 · **Původní název:** `test_has_consent_alarmovy_ucel_nezastavi_ani_po_lhute`

**Příprava:** Fixture `db` a `monkeypatch`; situace z [`_vyrob_situaci`](#symbol-77498b4aa14ad816) pro uživatele 4246 a `care_analytics` (verze 4 proti 5, před 999 dny); přepínač zapnutý, lhůta 10 dní; služba [`ConsentService`](../backend/souhlasy-sluzba.md#symbol-4940d242b7ec2259).

**Požadovaný assert contract:** [`has_consent`](../backend/souhlasy-sluzba.md#symbol-e65ab562339f691a) vrátí True.

**Meze:** Docstring: druhá pojistka přes skutečnou bránu. Hláška zmiňuje zastavení příjmu glykémií; příjem případ nespouští. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

<a id="symbol-3d67158120e7265e"></a>
#### 11. Trénink má vlastní cestu a zastavení také honoruje

**ID:** `SYMBOL-3d67158120e7265e` · **Funkce:** `315–339` · **Dekorátor:** ř. 314 · **Původní název:** `test_trenink_ma_vlastni_cestu_a_taky_ji_honoruje`

**Příprava:** Fixture `db` a `monkeypatch`; situace z [`_vyrob_situaci`](#symbol-77498b4aa14ad816) pro uživatele 4247 a `model_training` (verze 4 proti 5, před 30 dny); [`eligible_training_user_ids`](../backend/souhlasy-brany.md#symbol-25425b3d816a407a).

**Požadovaný assert contract:** Při vypnutém přepínači je 4247 ve vrácené množině; při zapnutém s lhůtou 10 dní v ní není.

**Meze:** Docstring: past 2, trénink jde mimo `has_consent` vlastním dávkovým SQL; SQL případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

<a id="symbol-4f849d96a7c56f51"></a>
#### 12. Endpoint souhlasů řekne appce, co se zastavilo

**ID:** `SYMBOL-4f849d96a7c56f51` · **Funkce:** `347–370` · **Dekorátor:** ř. 346 · **Původní název:** `test_endpoint_rekne_appce_co_se_zastavilo`

**Příprava:** Fixture `db` a `monkeypatch`; přepínač zapnutý, lhůta 10 dní; situace z [`_vyrob_situaci`](#symbol-77498b4aa14ad816) pro uživatele 4248 a `labs_docs_processing` (verze 4 proti 5, před 30 dny); vnořená třída [`test_endpoint_rekne_appce_co_se_zastavilo._Uzivatel`](#symbol-3a2e6f9fed6d9fa3) s `id` 4248; [`get_consents`](../backend/souhlasy-router.md#symbol-8742021a0a60d0cd) volaný přímo jako funkce se službou [`ConsentService`](../backend/souhlasy-sluzba.md#symbol-4940d242b7ec2259).

**Požadovaný assert contract:** `zastavene_ucely` odpovědi obsahuje `labs_docs_processing`; jeho položka má neprázdný `duvod` a `dnu_po_lhute` 20.

**Meze:** Endpoint se volá jako funkce, bez HTTP, autentizace a serializace odpovědi. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

<a id="symbol-0f01f4f9a9e7582e"></a>
#### 13. Endpoint při vypnuté variantě nic nehlásí

**ID:** `SYMBOL-0f01f4f9a9e7582e` · **Funkce:** `374–388` · **Dekorátor:** ř. 373 · **Původní název:** `test_endpoint_pri_vypnute_variante_nic_nehlasi`

**Příprava:** Fixture `db` a `monkeypatch`; přepínač vypnutý; vnořená třída [`test_endpoint_pri_vypnute_variante_nic_nehlasi._Uzivatel`](#symbol-7fbc9bcb9e0375f1) s `id` 4249; [`get_consents`](../backend/souhlasy-router.md#symbol-8742021a0a60d0cd) volaný přímo se službou [`ConsentService`](../backend/souhlasy-sluzba.md#symbol-4940d242b7ec2259).

**Požadovaný assert contract:** `zastavene_ucely` je prázdný seznam.

**Meze:** Docstring: prázdný seznam, ne chybějící pole ani `null`. Účet 4249 se v databázi nezakládá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

<a id="symbol-fd24420b1b7157be"></a>
#### 14. Zastavitelné účely existují v seznamu účelů

**ID:** `SYMBOL-fd24420b1b7157be` · **Funkce:** `395–397` · **Původní název:** `test_kazdy_zastavitelny_ucel_je_skutecny`

**Příprava:** Bez fixture; množina `reconsent_policy.ZASTAVITELNE_PO_LHUTE` proti `CONSENT_PURPOSES` z `models.consent_purpose`.

**Požadovaný assert contract:** Rozdíl množin je prázdný.

**Meze:** Obsah obou seznamů případ neuvádí. Vazba: bez CALC karty (případ kontroluje soulad seznamů účelů, ne výpočet).

<a id="symbol-220737069df955d7"></a>
#### 15. Žádný alarmový účel není zastavitelný

**ID:** `SYMBOL-220737069df955d7` · **Funkce:** `400–404` · **Původní název:** `test_zadny_alarmovy_ucel_neni_zastavitelny`

**Příprava:** Bez fixture; [`smi_se_zastavit`](../backend/souhlasy-lhuta.md#symbol-bffcb1f609d6c0a5) pro `care_analytics` a `third_party_integrations`.

**Požadovaný assert contract:** Pro oba účely vrátí nepravdivou hodnotu.

**Meze:** Docstring: třetí nezávislá pojistka. Jen tyto dva účely. Vazba: bez CALC karty (případ kontroluje bránu souhlasu a zastavení po lhůtě; přijaté reference souhlasů CALC ID nemají).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-zastaveni-po-lhute-2026-09-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_zastaveni_po_lhute_2026_09_18.py` · **Umístění:** `1–404` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: varianta C3, nález z 18. 9. 2026 (přepínač, který nikdo nečetl) a čtyři pasti. Importuje `datetime`, `timedelta`, `timezone`, `pytest`, `CONSENT_PURPOSES` a služby `reconsent_policy` a `reconsent_stav`.

<a id="symbol-68060a003689daa8"></a>
#### `SahloSeNaDatabazi`

**ID:** `SYMBOL-68060a003689daa8` · **Umístění:** `42–55` · **Role:** pomocná definice

Kontrolní výjimka odvozená od `BaseException`, tělo má jen docstring. Docstring vysvětluje, že původní `AssertionError` spolkl produkční `except Exception` kolem výpočtu v `je_zastaveny` (fail-open) a test pak nemohl spadnout; proto se nemá přepsat zpět. Podle výskytu jména ve zdroji ho žádný z 15 případů modulu nevolá přímo; používá ho helper [`_FalesnaDb`](#symbol-23bec13ba0adb818).

<a id="symbol-23bec13ba0adb818"></a>
#### `_FalesnaDb`

**ID:** `SYMBOL-23bec13ba0adb818` · **Umístění:** `58–66` · **Role:** pomocná definice

Atrapa session: přístup k jakémukoli atributu vyvolá [`SahloSeNaDatabazi`](#symbol-68060a003689daa8). Docstring: měří pořadí, přepínač se má ptát jako první. Podle výskytu jména ve zdroji ho používají 4 z 15 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-5451cad679b4fa24"></a>
#### `_FalesnaDb.__getattr__` (metoda)

**ID:** `SYMBOL-5451cad679b4fa24` · **Umístění:** `61–66` · **Role:** pomocná definice · **Vlastník:** [`_FalesnaDb`](#symbol-23bec13ba0adb818)

Vstup: jméno atributu. Vyvolá [`SahloSeNaDatabazi`](#symbol-68060a003689daa8) se zprávou o dotazu do databáze při vypnuté variantě C. Komentář `pragma: no cover` uvádí, že se nemá nikdy zavolat.

<a id="symbol-77498b4aa14ad816"></a>
#### `_vyrob_situaci`

**ID:** `SYMBOL-77498b4aa14ad816` · **Umístění:** `138–181` · **Role:** pomocná definice

Asynchronní; vstupy: session, ID uživatele, účel, verze uděleného souhlasu, aktivní verze znění a stáří aktivní verze ve dnech. Založí aktivního uživatele (syntetický e-mail a heslo se neopisují), po `flush` aktivní `ConsentVersion` (locale `cs`, vznik před zadaným počtem dní) a udělený `UserConsent` na zadané verzi s `granted_at` o 5 dní starším; nakonec `commit`. Docstring: uživatel musí vzniknout kvůli cizímu klíči `user_consents.user_id`. Podle výskytu jména ve zdroji ho používá 7 z 15 případů modulu (č. 5, 6, 7, 9, 10, 11, 12).

<a id="symbol-3a2e6f9fed6d9fa3"></a>
#### `test_endpoint_rekne_appce_co_se_zastavilo._Uzivatel` (vnořená třída)

**ID:** `SYMBOL-3a2e6f9fed6d9fa3` · **Umístění:** `357–358` · **Role:** pomocná definice · **Vlastník:** [případ 2.12 `test_endpoint_rekne_appce_co_se_zastavilo`](#symbol-4f849d96a7c56f51)

Vnořená třída s atributem `id` 4248 jako přihlášený uživatel pro přímé volání endpointu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 12) na ř. 361.

<a id="symbol-7fbc9bcb9e0375f1"></a>
#### `test_endpoint_pri_vypnute_variante_nic_nehlasi._Uzivatel` (vnořená třída)

**ID:** `SYMBOL-7fbc9bcb9e0375f1` · **Umístění:** `382–383` · **Role:** pomocná definice · **Vlastník:** [případ 2.13 `test_endpoint_pri_vypnute_variante_nic_nehlasi`](#symbol-0f01f4f9a9e7582e)

Vnořená třída s atributem `id` 4249 jako přihlášený uživatel pro přímé volání endpointu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 13) na ř. 386.

## Modul 3: `test_zdravotni_zaznamy_2026_09_2x.py`

**Zdroj:** `backend/tests/test_zdravotni_zaznamy_2026_09_2x.py`

Serverový modul V4-G (audit 23. 9. 2026) hlídá podle docstringu zdravotní záznamy: tlak, zásoby, dokumenty laboratoře a fotky jídel. Nálezy: HR01 (stažení dokumentu s neanglickým názvem padalo na 500, nově `filename*` podle RFC 6266/5987), HR04 (PATCH tlaku kontroluje výsledný pár jako vytvoření), HR06 (nulová zásoba je „dochází“ i bez dat o spotřebě), HR07 (volitelná hlavička `Idempotency-Key` u odběru a doplnění zásoby, migrace 0092), HR08 (mazání dokumentu nejdřív soubor, pak řádek; chyba souboru 503 a řádek zůstane), FOOD03 (415 jen pro neplatný obrázek, chyba šifrování nebo disku 503) a V2a-11 (opakované smazání události jídla vrátí 404). Většina případů jde přes HTTP klienta testovací aplikace; HR06 volá [`_to_response`](../backend/zasoby.md#symbol-58638b7c76d6de95) přímo s průměry [`_InsulinAverages`](../backend/zasoby.md#symbol-a9d3d92fcece2c70). Autouse fixture [`_upload_dir`](#symbol-3294232e2275f0a9) přesměruje soubory do dočasného adresáře a zapne nahrávání fotek. Konstanty `_NEZNAMO` (průměry spotřeby `None`) a `_PDF` (minimální PDF) nemají vlastní identitu. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nemají značku a spoléhají na `asyncio_mode = auto` z `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-66c90b331b3bfdfd"></a>
#### 1. Tlak: diastolický nad systolickým vrátí 422 a řádek se nezmění

**ID:** `SYMBOL-66c90b331b3bfdfd` · **Funkce:** `73–82` · **Původní název:** `test_hr04_patch_diastolicky_nad_systolicky_422_radek_beze_zmeny`

**Příprava:** Fixture `client` a `auth_headers`; měření 130/80 mmHg založené přes [`_bp`](#symbol-8487047184b7d800); PATCH `/api/v1/blood-pressure/{id}` s diastolickým tlakem 135 mmHg.

**Požadovaný assert contract:** PATCH vrátí 422; řádek načtený přes [`_bp_row`](#symbol-c566fcbe27778413) má dál 130/80 mmHg.

**Meze:** Docstring: před opravou 200 a uložení 130/135. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API, validaci nebo uložení, ne výpočet).

<a id="symbol-f7a2f5b75d7695ec"></a>
#### 2. Tlak: systolický pod diastolickým vrátí 422

**ID:** `SYMBOL-f7a2f5b75d7695ec` · **Funkce:** `85–94` · **Původní název:** `test_hr04_patch_systolicky_pod_diastolicky_422`

**Příprava:** Fixture `client` a `auth_headers`; měření 130/80 mmHg z [`_bp`](#symbol-8487047184b7d800); PATCH se systolickým 80 mmHg, potom se 120/125 mmHg najednou.

**Požadovaný assert contract:** Oba PATCH vrátí 422; řádek z [`_bp_row`](#symbol-c566fcbe27778413) má dál 130/80 mmHg.

**Meze:** Jen tyto dvě neplatné úpravy. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API, validaci nebo uložení, ne výpočet).

<a id="symbol-bf582bffcbc6b9f6"></a>
#### 3. Tlak: platná úprava projde

**ID:** `SYMBOL-bf582bffcbc6b9f6` · **Funkce:** `97–106` · **Původní název:** `test_hr04_platna_uprava_projde`

**Příprava:** Fixture `client` a `auth_headers`; měření 130/80 mmHg z [`_bp`](#symbol-8487047184b7d800); PATCH s diastolickým 85 mmHg, potom jen s poznámkou „po kávě“.

**Požadovaný assert contract:** První PATCH vrátí 200 s párem 130/85 mmHg, druhý 200.

**Meze:** Docstring: regrese, platná úprava i jedné složky se dál uloží. Obsah poznámky po druhém PATCH případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API, validaci nebo uložení, ne výpočet).

<a id="symbol-c4a6df9366361eba"></a>
#### 4. Inzulin: nulová zásoba bez historie spotřeby je nízká

**ID:** `SYMBOL-c4a6df9366361eba` · **Funkce:** `123–127` · **Původní název:** `test_hr06_inzulin_nula_bez_historie_je_low`

**Příprava:** Řádek z [`_supply`](#symbol-509ede467d55c844) s množstvím 0 kusů (inzulin `long`, práh 14 dní) a průměry `_NEZNAMO`; přímo [`_to_response`](../backend/zasoby.md#symbol-58638b7c76d6de95).

**Požadovaný assert contract:** `is_low` je True a `days_left` je `None`.

**Meze:** Docstring: před opravou `is_low` False. Řádek se neukládá do databáze. Vazba: [CALC-SUPPLY-DAYS](../../medicina/vydrz-zasob.md).

<a id="symbol-39284753b231c7ff"></a>
#### 5. Inzulin: kladná zásoba bez historie spotřeby není nízká

**ID:** `SYMBOL-39284753b231c7ff` · **Funkce:** `130–134` · **Původní název:** `test_hr06_kladna_zasoba_bez_historie_neni_low`

**Příprava:** Řádek z [`_supply`](#symbol-509ede467d55c844) se 3 kusy a průměry `_NEZNAMO`; přímo [`_to_response`](../backend/zasoby.md#symbol-58638b7c76d6de95).

**Požadovaný assert contract:** `is_low` je False a `days_left` je `None`.

**Meze:** Docstring: neznámá spotřeba nedává falešné „dochází“. Řádek se neukládá. Vazba: [CALC-SUPPLY-DAYS](../../medicina/vydrz-zasob.md).

<a id="symbol-f034eefd8aa754f2"></a>
#### 6. Nulová zásoba bez průměrů je nízká

**ID:** `SYMBOL-f034eefd8aa754f2` · **Funkce:** `137–139` · **Původní název:** `test_hr06_nula_bez_avgs_vubec_je_low`

**Příprava:** Řádek z [`_supply`](#symbol-509ede467d55c844) s 0 kusy a typem inzulinu `None`; [`_to_response`](../backend/zasoby.md#symbol-58638b7c76d6de95) s průměry `None`.

**Požadovaný assert contract:** `is_low` je True.

**Meze:** Jen nulové množství. Vazba: [CALC-SUPPLY-DAYS](../../medicina/vydrz-zasob.md).

<a id="symbol-c39a1087c411b30d"></a>
#### 7. Senzor: nulová zásoba je nízká i s prahem 0

**ID:** `SYMBOL-c39a1087c411b30d` · **Funkce:** `142–145` · **Původní název:** `test_hr06_senzor_nula_je_low_i_s_prahem_nula`

**Příprava:** Řádek z [`_supply`](#symbol-509ede467d55c844) druhu `sensor` s 0 kusy, prahem 0 kusů a typem `None`; [`_to_response`](../backend/zasoby.md#symbol-58638b7c76d6de95) s průměry `None`.

**Požadovaný assert contract:** `is_low` je True.

**Meze:** U senzoru se podle přijaté reference [`_to_response`](../backend/zasoby.md#symbol-58638b7c76d6de95) porovnává množství s prahem v kusech; případ to dokládá jen výsledkem. Vazba: [CALC-SUPPLY-DAYS](../../medicina/vydrz-zasob.md).

<a id="symbol-28278e741a0d2a90"></a>
#### 8. Odběr se stejným klíčem dvakrát odečte jednou

**ID:** `SYMBOL-28278e741a0d2a90` · **Funkce:** `165–176` · **Původní název:** `test_hr07_consume_stejny_klic_dvakrat_odecte_jednou`

**Příprava:** Fixture `client`, `auth_headers` a `db`; senzorová zásoba 3 kusy z [`_zasoba`](#symbol-e7117ef927bbceaa); dvakrát POST `consume` se stejnou hlavičkou `Idempotency-Key`.

**Požadovaný assert contract:** Obě odpovědi 200 s množstvím 2 kusy; první má `idempotent_replay` False, druhá True; [`_pocet_uctenek`](#symbol-c51765f77e60dba2) vrátí 1.

**Meze:** Docstring: před opravou se hlavička ignorovala (3, 2, 1). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje idempotenci operací se zásobou, pravidlo RULE-SUPPLY-IDEMPOTENCY, ne výpočet).

<a id="symbol-e2e75c6a79c2e9c8"></a>
#### 9. Doplnění s jiným množstvím a stejným klíčem vrátí 409

**ID:** `SYMBOL-e2e75c6a79c2e9c8` · **Funkce:** `179–192` · **Původní název:** `test_hr07_restock_jiny_amount_stejny_klic_409`

**Příprava:** Fixture `client` a `auth_headers`; senzorová zásoba 1 kus z [`_zasoba`](#symbol-e7117ef927bbceaa); hlavička `Idempotency-Key` `restock-1`.

**Požadovaný assert contract:** Doplnění o 5 vrátí 200 a 6 kusů; opakování se stejným množstvím vrátí 200, 6 kusů a `idempotent_replay` True; stejný klíč s množstvím 2 vrátí 409 a odběr se stejným klíčem 409; seznam zásob ukazuje 6 kusů.

**Meze:** Hláška: stejný klíč pro jinou operaci je konflikt. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje idempotenci operací se zásobou, pravidlo RULE-SUPPLY-IDEMPOTENCY, ne výpočet).

<a id="symbol-27bd73047680c9d1"></a>
#### 10. Bez klíče jako dříve

**ID:** `SYMBOL-27bd73047680c9d1` · **Funkce:** `195–205` · **Původní název:** `test_hr07_bez_klice_jako_drive`

**Příprava:** Fixture `client`, `auth_headers` a `db`; senzorová zásoba 3 kusy z [`_zasoba`](#symbol-e7117ef927bbceaa); dvakrát odběr bez hlavičky, potom doplnění bez těla a bez hlavičky.

**Požadovaný assert contract:** Oba odběry vrátí 200 s `idempotent_replay` False, poté 1 kus; doplnění vrátí 200 a 2 kusy; [`_pocet_uctenek`](#symbol-c51765f77e60dba2) vrátí 0.

**Meze:** Docstring: stará APK 1.15.0. Výchozí množství doplnění plyne jen z výsledku. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje idempotenci operací se zásobou, pravidlo RULE-SUPPLY-IDEMPOTENCY, ne výpočet).

<a id="symbol-97745a519a930833"></a>
#### 11. Prázdný nebo dlouhý klíč se ignoruje

**ID:** `SYMBOL-97745a519a930833` · **Funkce:** `208–214` · **Původní název:** `test_hr07_prazdny_nebo_dlouhy_klic_se_ignoruje`

**Příprava:** Fixture `client` a `auth_headers`; senzorová zásoba 3 kusy z [`_zasoba`](#symbol-e7117ef927bbceaa); odběr s klíčem ze tří mezer a s klíčem o 101 znacích.

**Požadovaný assert contract:** Oba odběry vrátí 200, výsledně 1 kus.

**Meze:** Že se klíč ignoroval, plyne jen z dvojího odečtu; účtenky případ nepočítá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje idempotenci operací se zásobou, pravidlo RULE-SUPPLY-IDEMPOTENCY, ne výpočet).

<a id="symbol-da41cdb4ba9bd36c"></a>
#### 12. Klíč platí jen pro svou zásobu

**ID:** `SYMBOL-da41cdb4ba9bd36c` · **Funkce:** `217–222` · **Původní název:** `test_hr07_klic_plati_jen_pro_svou_zasobu`

**Příprava:** Fixture `client` a `auth_headers`; dvě senzorové zásoby po 3 kusech z [`_zasoba`](#symbol-e7117ef927bbceaa); odběr z obou se stejným klíčem `k-1`.

**Požadovaný assert contract:** Obě odpovědi mají 2 kusy.

**Meze:** Jen dvě zásoby téhož účtu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje idempotenci operací se zásobou, pravidlo RULE-SUPPLY-IDEMPOTENCY, ne výpočet).

<a id="symbol-ec331983a14cd593"></a>
#### 13. Cizí zásoba vrátí 404 i s klíčem

**ID:** `SYMBOL-ec331983a14cd593` · **Funkce:** `225–239` · **Původní název:** `test_hr07_cizi_zasoba_404_i_s_klicem`

**Příprava:** Fixture `client`, `auth_headers` a `db`; v databázi cizí uživatel (syntetický e-mail a heslo se neopisují) se senzorovou zásobou 3 kusy; odběr s klíčem pod hlavičkami přihlášeného testovacího uživatele.

**Požadovaný assert contract:** Odběr vrátí 404.

**Meze:** Množství cizí zásoby po pokusu případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje idempotenci operací se zásobou, pravidlo RULE-SUPPLY-IDEMPOTENCY, ne výpočet).

<a id="symbol-90bb401259ebf110"></a>
#### 14. Smazání zásoby uklidí účtenky

**ID:** `SYMBOL-90bb401259ebf110` · **Funkce:** `242–250` · **Původní název:** `test_hr07_smazani_zasoby_uklidi_uctenky`

**Příprava:** Fixture `client`, `auth_headers` a `db`; senzorová zásoba 3 kusy z [`_zasoba`](#symbol-e7117ef927bbceaa); odběr s klíčem; DELETE zásoby.

**Požadovaný assert contract:** [`_pocet_uctenek`](#symbol-c51765f77e60dba2) vrátí před smazáním 1; DELETE vrátí 204; po `expunge_all` vrátí 0.

**Meze:** Mechanismus úklidu (podle přijaté reference [zásob](../backend/zasoby.md) cizí klíč s kaskádou) případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje idempotenci operací se zásobou, pravidlo RULE-SUPPLY-IDEMPOTENCY, ne výpočet).

<a id="symbol-eae8f5d734894b3d"></a>
#### 15. Migrace 0092 navazuje na 0091

**ID:** `SYMBOL-eae8f5d734894b3d` · **Funkce:** `263–265` · **Původní název:** `test_migrace_0092_navazuje_na_0091`

**Příprava:** Modul migrace načtený přes [`_migrace_0092`](#symbol-e05febdfd2154c5e).

**Požadovaný assert contract:** Revize je `0092` a předchozí revize `0091`.

**Meze:** Soubor migrace se zde nečetl; databáze se nepoužívá. Vazba: bez CALC karty (případ kontroluje migraci databáze, ne výpočet).

<a id="symbol-157a2598a563f4d3"></a>
#### 16. Migrace 0092: opakovaný downgrade a upgrade

**ID:** `SYMBOL-157a2598a563f4d3` · **Funkce:** `268–305` · **Původní název:** `test_migrace_0092_upgrade_downgrade_idempotentni`

**Příprava:** Fixture `db` a `test_user`; modul z [`_migrace_0092`](#symbol-e05febdfd2154c5e); zásoba 4 kusy uživatele `test_user`; vnořené funkce [`test_migrace_0092_upgrade_downgrade_idempotentni._beh`](#symbol-7b575b3ce539669d) a [`test_migrace_0092_upgrade_downgrade_idempotentni._stav`](#symbol-9d1ad4b63d5f2a92) přes `run_sync` spojení session.

**Požadovaný assert contract:** Po dvojím `downgrade` tabulka migrace neexistuje; po dvojím `upgrade` má aspoň sloupce `supply_id`, `idempotency_key`, `operation` a `amount`, unikátní omezení `m.UNIQUE` na `supply_id` a `idempotency_key` a zásoba má dál množství 4,0.

**Meze:** Docstring: skutečná PostgreSQL uvnitř transakce testu, DDL se na konci vrátí. Jména tabulky a omezení jsou konstanty migrace, zde nečtené. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje migraci databáze, ne výpočet).

<a id="symbol-2af7bfa297073002"></a>
#### 17. Stažení dokumentu s názvem mimo ASCII

**ID:** `SYMBOL-2af7bfa297073002` · **Funkce:** `326–336` · **Dekorátor:** ř. 322–325 · **Původní název:** `test_hr01_stazeni_s_unicode_nazvem`

**Příprava:** Fixture `client` a `auth_headers`; parametrizace `nazev, ascii_ocekavany` přes `lékařská_zpráva.pdf` (očekáváno `lekarska_zprava.pdf`) a `文档.pdf` (očekáváno `document.pdf`); dokument nahraný přes [`_nahrat`](#symbol-3accebe2c86e0e0c); GET stažení.

**Požadovaný assert contract:** Stažení vrátí 200; `content-disposition` obsahuje `filename="…"` s očekávaným názvem ASCII a `filename*=UTF-8''` s procentově kódovaným původním názvem; obsah je `_PDF`; `x-content-type-options` je `nosniff`.

**Meze:** Docstring: před opravou `UnicodeEncodeError` v hlavičce latin-1. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API, validaci nebo uložení, ne výpočet).

<a id="symbol-14aab9690fc64f07"></a>
#### 18. Hlavička stažení bez CR, LF a uvozovek

**ID:** `SYMBOL-14aab9690fc64f07` · **Funkce:** `339–347` · **Původní název:** `test_hr01_hlavicka_bez_crlf_a_uvozovek`

**Příprava:** Bez fixture conftestu; [`_content_disposition_attachment`](../backend/laboratore.md#symbol-8d57be0a327a5e76) s názvem obsahujícím CR, LF, uvozovku a středník a s `None`.

**Požadovaný assert contract:** Výsledek nemá CR ani LF, jde zakódovat do latin-1, začíná `attachment; filename="` a část s názvem ASCII nemá uvozovku ani středník; pro `None` začíná `attachment; filename="document"`.

**Meze:** Jen tento jeden škodlivý název. Vazba: bez CALC karty (případ kontroluje odpověď API, validaci nebo uložení, ne výpočet).

<a id="symbol-6873d24a3c126ab1"></a>
#### 19. Chyba mazání souboru vrátí 503 a řádek zůstane

**ID:** `SYMBOL-6873d24a3c126ab1` · **Funkce:** `350–386` · **Původní název:** `test_hr08_chyba_mazani_souboru_503_radek_zustane`

**Příprava:** Fixture `client`, `auth_headers`, `db` a `monkeypatch`; dokument z [`_nahrat`](#symbol-3accebe2c86e0e0c); cesta souboru z [`_doc_abs_path_from_ref`](../backend/uloziste-souboru.md#symbol-5036f569b9b2198b); [`delete_medical_document`](../backend/uloziste-souboru.md#symbol-1e4578ca879d049a) nahrazena vnořenou funkcí [`test_hr08_chyba_mazani_souboru_503_radek_zustane._hodi`](#symbol-fe315ca2bb2e4587), která vyvolá `PermissionError`.

**Požadovaný assert contract:** DELETE vrátí 503 (probublaná výjimka se počítá jako neúspěch); řádek dokumentu i soubor zůstanou. Po vrácení původní funkce vrátí opakované DELETE 204 a řádek i soubor zmizí.

**Meze:** Docstring: před opravou se nejdřív commitlo smazání řádku a výjimka probublala. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API, validaci nebo uložení, ne výpočet).

<a id="symbol-7c39ccef76ed975e"></a>
#### 20. Chybějící soubor smazání dokumentu nebrání

**ID:** `SYMBOL-7c39ccef76ed975e` · **Funkce:** `389–396` · **Původní název:** `test_hr08_chybejici_soubor_nevadi`

**Příprava:** Fixture `client`, `auth_headers` a `db`; dokument z [`_nahrat`](#symbol-3accebe2c86e0e0c); soubor ručně smazaný podle cesty z [`_doc_abs_path_from_ref`](../backend/uloziste-souboru.md#symbol-5036f569b9b2198b).

**Požadovaný assert contract:** DELETE vrátí 204.

**Meze:** Docstring: opakování po částečném úspěchu. Stav řádku po smazání případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API, validaci nebo uložení, ne výpočet).

<a id="symbol-0863034b9172d7f1"></a>
#### 21. Fotka jídla: chyba šifrování vrátí 503, ne 415

**ID:** `SYMBOL-0863034b9172d7f1` · **Funkce:** `425–434` · **Původní název:** `test_food03_chyba_sifrovani_je_503_ne_415`

**Příprava:** Fixture `client`, `auth_headers` a `monkeypatch`; událost jídla z [`_udalost`](#symbol-6eadfa0a5f1cedc0); jméno `encrypt_bytes` v `storage_service` (podle přijaté reference [`encrypt_bytes`](../backend/bezpecnost-zaklad.md#symbol-ab5447d2874874b3) z `utils.field_crypto`) nahrazeno vnořenou funkcí [`test_food03_chyba_sifrovani_je_503_ne_415._bez_klice`](#symbol-9d1120e0ac44641f), která vyvolá `RuntimeError`; obrázek z [`_png`](#symbol-78a1e3c3dc41c33e) nahraný přes [`_nahrat_fotku`](#symbol-fb7c2a683591da78).

**Požadovaný assert contract:** Nahrání vrátí 503.

**Meze:** Docstring: před opravou vracela každá výjimka 415 a mobil fotku zahodil; chování mobilu případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API, validaci nebo uložení, ne výpočet).

<a id="symbol-e67563a99c47fd86"></a>
#### 22. Fotka jídla: chyba disku vrátí 503

**ID:** `SYMBOL-e67563a99c47fd86` · **Funkce:** `437–444` · **Původní název:** `test_food03_chyba_disku_je_503`

**Příprava:** Fixture `client`, `auth_headers`, `monkeypatch` a `tmp_path`; událost z [`_udalost`](#symbol-6eadfa0a5f1cedc0); `upload_dir` přesměrovaný na soubor místo adresáře; obrázek z [`_png`](#symbol-78a1e3c3dc41c33e) přes [`_nahrat_fotku`](#symbol-fb7c2a683591da78).

**Požadovaný assert contract:** Nahrání vrátí 503.

**Meze:** Docstring: před opravou 415. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API, validaci nebo uložení, ne výpočet).

<a id="symbol-9fcadb27736a7eb0"></a>
#### 23. Fotka jídla: neplatný obrázek dál vrátí 415

**ID:** `SYMBOL-9fcadb27736a7eb0` · **Funkce:** `447–450` · **Původní název:** `test_food03_neplatny_obrazek_dal_415`

**Příprava:** Fixture `client` a `auth_headers`; událost z [`_udalost`](#symbol-6eadfa0a5f1cedc0); přes [`_nahrat_fotku`](#symbol-fb7c2a683591da78) bajty textu místo obrázku.

**Požadovaný assert contract:** Nahrání vrátí 415.

**Meze:** Jen tento jeden neplatný obsah. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API, validaci nebo uložení, ne výpočet).

<a id="symbol-5687239cea598429"></a>
#### 24. Fotka jídla: platný obrázek projde

**ID:** `SYMBOL-5687239cea598429` · **Funkce:** `453–457` · **Původní název:** `test_food03_platna_fotka_projde`

**Příprava:** Fixture `client` a `auth_headers`; událost z [`_udalost`](#symbol-6eadfa0a5f1cedc0); obrázek z [`_png`](#symbol-78a1e3c3dc41c33e) přes [`_nahrat_fotku`](#symbol-fb7c2a683591da78).

**Požadovaný assert contract:** Nahrání vrátí 200 a neprázdné `photo_path`.

**Meze:** Uložený soubor případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API, validaci nebo uložení, ne výpočet).

<a id="symbol-4879109df049110b"></a>
#### 25. Výjimka neplatné fotky při chybě dekódování

**ID:** `SYMBOL-4879109df049110b` · **Funkce:** `460–462` · **Původní název:** `test_food03_invalid_photo_error_jen_pro_dekodovani`

**Příprava:** Bez fixture conftestu; [`_encode_photo_webp_encrypted`](../backend/uloziste-souboru.md#symbol-4770f4976fcf5702) s hlavičkou PNG a poškozeným zbytkem.

**Požadovaný assert contract:** Volání vyvolá [`InvalidPhotoError`](../backend/uloziste-souboru.md#symbol-3ba7688570f94128).

**Meze:** Název říká „jen pro dekódování“; případ dokládá jen to, že poškozený obrázek tuto výjimku vyvolá, ne že ji jiné chyby nevyvolají. Vazba: bez CALC karty (případ kontroluje odpověď API, validaci nebo uložení, ne výpočet).

<a id="symbol-fa70973dbaa3491c"></a>
#### 26. Opakované smazání události jídla vrátí 404

**ID:** `SYMBOL-fa70973dbaa3491c` · **Funkce:** `468–474` · **Původní název:** `test_v2a11_opakovany_delete_meal_eventu_je_404`

**Příprava:** Fixture `client` a `auth_headers`; událost z [`_udalost`](#symbol-6eadfa0a5f1cedc0); dvakrát DELETE.

**Požadovaný assert contract:** První DELETE vrátí 204, druhé 404.

**Meze:** Docstring: tvar ověřen, ne oprava; mobil podle něj bere 204 i 404 jako hotovo (mobil se zde nečetl). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API, validaci nebo uložení, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-zdravotni-zaznamy-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_zdravotni_zaznamy_2026_09_2x.py` · **Umístění:** `1–474` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V4-G, nálezy HR01, HR04, HR06, HR07, HR08, FOOD03 a V2a-11 a spuštění v sandboxu s PostgreSQL. Importuje mimo jiné `settings`, modely `MedicalDocument` a `UserSupply`, router `labs` jako `labs_router`, z routeru zásob `SupplyOperationReceipt`, `_InsulinAverages` a `_to_response` a `storage_service`.

<a id="symbol-39b3f7552c09f040"></a>
#### `_past_iso`

**ID:** `SYMBOL-39b3f7552c09f040` · **Umístění:** `43–44` · **Role:** pomocná definice

Vstup: počet minut (výchozí 15). Vrátí čas v UTC posunutý o tolik minut do minulosti ve formátu ISO. Podle výskytu jména ve zdroji ho žádný z 26 případů modulu nevolá přímo; používají ho helpery [`_bp`](#symbol-8487047184b7d800), [`_udalost`](#symbol-6eadfa0a5f1cedc0).

<a id="symbol-3294232e2275f0a9"></a>
#### `_upload_dir`

**ID:** `SYMBOL-3294232e2275f0a9` · **Umístění:** `48–52` · **Role:** pomocná definice

Autouse fixture (`tmp_path`, `monkeypatch`): nastaví `upload_dir` na podadresář `uploads` dočasného adresáře a zapne `enable_photo_upload`; vrátí tuto cestu. Docstring: ne `/app/data/uploads`. Uplatní se u případů modulu automaticky; jménem ji žádný případ nežádá.

<a id="symbol-8487047184b7d800"></a>
#### `_bp`

**ID:** `SYMBOL-8487047184b7d800` · **Umístění:** `58–64` · **Role:** pomocná definice

Asynchronní; vstupy: klient, hlavičky, systolický a diastolický tlak (výchozí 130/80 mmHg). POST `/api/v1/blood-pressure/` s časem z [`_past_iso`](#symbol-39b3f7552c09f040) a náhodným `idempotency_key`; požaduje 201 a vrátí `id`. Podle výskytu jména ve zdroji ho používají 3 z 26 případů modulu (č. 1, 2, 3).

<a id="symbol-c566fcbe27778413"></a>
#### `_bp_row`

**ID:** `SYMBOL-c566fcbe27778413` · **Umístění:** `67–70` · **Role:** pomocná definice

Asynchronní; GET seznamu měření tlaku, požaduje 200 a vrátí položku se zadaným `id`. Podle výskytu jména ve zdroji ho používají 2 z 26 případů modulu (č. 1, 2).

<a id="symbol-509ede467d55c844"></a>
#### `_supply`

**ID:** `SYMBOL-509ede467d55c844` · **Umístění:** `112–117` · **Role:** pomocná definice

Vstupy jménem přepíší výchozí řádek: `id` 1, druh `insulin`, množství 0 kusů, typ `long`, práh 14 dní, `auto_track` True, ostatní `None`. Vrátí neuložený `UserSupply`. Podle výskytu jména ve zdroji ho používají 4 z 26 případů modulu (č. 4, 5, 6, 7).

<a id="symbol-e7117ef927bbceaa"></a>
#### `_zasoba`

**ID:** `SYMBOL-e7117ef927bbceaa` · **Umístění:** `151–155` · **Role:** pomocná definice

Asynchronní; POST `/api/v1/supplies` se senzorem a zadaným množstvím (výchozí 3 kusy); požaduje 201 a vrátí `id`. Podle výskytu jména ve zdroji ho používá 6 z 26 případů modulu (č. 8, 9, 10, 11, 12, 14).

<a id="symbol-c51765f77e60dba2"></a>
#### `_pocet_uctenek`

**ID:** `SYMBOL-c51765f77e60dba2` · **Umístění:** `158–162` · **Role:** pomocná definice

Asynchronní; přes session spočítá řádky `SupplyOperationReceipt` zadané zásoby. Podle výskytu jména ve zdroji ho používají 3 z 26 případů modulu (č. 8, 10, 14).

<a id="symbol-e05febdfd2154c5e"></a>
#### `_migrace_0092`

**ID:** `SYMBOL-e05febdfd2154c5e` · **Umístění:** `254–260` · **Role:** pomocná definice

Bez vstupů. Načte soubor `migrations/versions/0092_supplies_idempotency_receipt.py` jako modul přes `importlib` a vrátí ho. Podle výskytu jména ve zdroji ho používají 2 z 26 případů modulu (č. 15, 16).

<a id="symbol-7b575b3ce539669d"></a>
#### `test_migrace_0092_upgrade_downgrade_idempotentni._beh` (vnořená funkce)

**ID:** `SYMBOL-7b575b3ce539669d` · **Umístění:** `282–286` · **Role:** pomocná definice · **Vlastník:** [případ 3.16 `test_migrace_0092_upgrade_downgrade_idempotentni`](#symbol-157a2598a563f4d3)

Vstupy: synchronní spojení a seznam kroků. V kontextu operací Alembic zavolá zadané funkce (`upgrade` nebo `downgrade`) modulu migrace. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 16) na ř. 297, 299.

<a id="symbol-9d1ad4b63d5f2a92"></a>
#### `test_migrace_0092_upgrade_downgrade_idempotentni._stav` (vnořená funkce)

**ID:** `SYMBOL-9d1ad4b63d5f2a92` · **Umístění:** `288–295` · **Role:** pomocná definice · **Vlastník:** [případ 3.16 `test_migrace_0092_upgrade_downgrade_idempotentni`](#symbol-157a2598a563f4d3)

Vstup: synchronní spojení. Bez tabulky migrace vrátí `None`, jinak dvojici: množina jmen sloupců a slovník unikátních omezení na jejich sloupce. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 16) na ř. 298, 300.

<a id="symbol-3accebe2c86e0e0c"></a>
#### `_nahrat`

**ID:** `SYMBOL-3accebe2c86e0e0c` · **Umístění:** `314–319` · **Role:** pomocná definice

Asynchronní; vstupy: klient, hlavičky a jméno souboru. POST `/api/v1/labs/documents` s `_PDF` jako `application/pdf` a druhem `other`; požaduje 200 nebo 201 a vrátí `id`. Podle výskytu jména ve zdroji ho používají 3 z 26 případů modulu (č. 17, 19, 20).

<a id="symbol-fe315ca2bb2e4587"></a>
#### `test_hr08_chyba_mazani_souboru_503_radek_zustane._hodi` (vnořená funkce)

**ID:** `SYMBOL-fe315ca2bb2e4587` · **Umístění:** `364–365` · **Role:** pomocná definice · **Vlastník:** [případ 3.19 `test_hr08_chyba_mazani_souboru_503_radek_zustane`](#symbol-6873d24a3c126ab1)

Libovolné vstupy; vyvolá `PermissionError`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 19) na ř. 367.

<a id="symbol-78a1e3c3dc41c33e"></a>
#### `_png`

**ID:** `SYMBOL-78a1e3c3dc41c33e` · **Umístění:** `402–408` · **Role:** pomocná definice

Bez vstupů. Přes Pillow vytvoří jednobarevný obrázek PNG 32 × 32 bodů a vrátí jeho bajty. Podle výskytu jména ve zdroji ho používají 3 z 26 případů modulu (č. 21, 22, 24).

<a id="symbol-6eadfa0a5f1cedc0"></a>
#### `_udalost`

**ID:** `SYMBOL-6eadfa0a5f1cedc0` · **Umístění:** `411–417` · **Role:** pomocná definice

Asynchronní; POST `/api/v1/meal-events/` (název „Rohlík“, 1 porce, čas z [`_past_iso`](#symbol-39b3f7552c09f040) před 10 minutami, náhodný `idempotency_key`); požaduje 201 a vrátí `id`. Podle výskytu jména ve zdroji ho používá 5 z 26 případů modulu (č. 21, 22, 23, 24, 26).

<a id="symbol-fb7c2a683591da78"></a>
#### `_nahrat_fotku`

**ID:** `SYMBOL-fb7c2a683591da78` · **Umístění:** `420–422` · **Role:** pomocná definice

Asynchronní; POST fotky zadané události jako `jidlo.png` typu `image/png` se zadanými bajty; vrátí odpověď. Podle výskytu jména ve zdroji ho používají 4 z 26 případů modulu (č. 21, 22, 23, 24).

<a id="symbol-9d1120e0ac44641f"></a>
#### `test_food03_chyba_sifrovani_je_503_ne_415._bez_klice` (vnořená funkce)

**ID:** `SYMBOL-9d1120e0ac44641f` · **Umístění:** `429–430` · **Role:** pomocná definice · **Vlastník:** [případ 3.21 `test_food03_chyba_sifrovani_je_503_ne_415`](#symbol-0863034b9172d7f1)

Vstup: bajty (nepoužité). Vyvolá `RuntimeError` s hláškou o chybějícím šifrovacím klíči. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 21) na ř. 432.

## Modul 4: `test_zivotni_cyklus_dat_2026_09_2x.py`

**Zdroj:** `backend/tests/test_zivotni_cyklus_dat_2026_09_2x.py`

Serverový modul V5-B (audit 23. 9. 2026, vlna V5) hlídá podle docstringu životní cyklus dat: SECOPS01 (deaktivovaný účet se dál stahoval z Dexcomu a Libre), SECOPS03 (při smazání účtu se soubory mazaly před commitem a počet smazaných se počítal předem), SECOPS05 / INT08 (výmaz de-id artefaktu zapsal `deleted_at` i při `OSError`), SECOPS06 (deník odvolání mimo databázi a jeho přehrání po obnově zálohy), P10 (zmizelý člověk v seznamu LibreLinkUp hlásí vlastní událost hned) a V4-8 (model účtenky zásob v `models/` a v registru `OWNED_TABLES`). Helper [`_user`](#symbol-de6bcff15ab32225) zakládá účty, [`_presmeruj_session`](#symbol-b8074b1739f4a791) přesměruje session úloh na testovací session a fixture [`denik`](#symbol-f6e088e26f18ae5f) vede deník odvolání do dočasného souboru. Služby `DataSubjectService` popisuje přijatá reference [`data_subject_service`](../backend/vlastni-data.md). Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy mají `@pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-03e58bccddddf5c2"></a>
#### 1. Deaktivovaný účet: synchronizace Dexcom ho přeskočí

**ID:** `SYMBOL-03e58bccddddf5c2` · **Funkce:** `104–124` · **Dekorátor:** ř. 103 · **Původní název:** `test_secops01_deaktivovany_ucet_dexcom_sync_preskoci`

**Příprava:** Fixture `db` a `monkeypatch`; účet z [`_user`](#symbol-de6bcff15ab32225) s aktivním připojením Dexcom (šifrované údaje jsou atrapy), deaktivovaný přes [`deactivate`](../backend/vlastni-data.md#symbol-49c42918ed9dc504); session úloh přes [`_presmeruj_session`](#symbol-b8074b1739f4a791); [`_sync_user`](../backend/sber-planovane-ulohy.md#symbol-a7772d2c74725e9a) nahrazen vnořenou funkcí [`test_secops01_deaktivovany_ucet_dexcom_sync_preskoci._spion`](#symbol-1d83427d2ec164cd), která zapisuje ID uživatele.

**Požadovaný assert contract:** Šifrovací klíč přihlašovacích údajů je nastavený (hláška: nastavuje ho conftest); [`sync_all_dexcom`](../backend/sber-planovane-ulohy.md#symbol-538dcd5140194708) nezavolá synchronizaci tohoto účtu a vrátí 0.

**Meze:** Návratová hodnota 0 platí pro celou testovací databázi, ne jen pro tento účet. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-a9dbd5e17e9caaf6"></a>
#### 2. Deaktivovaný účet: synchronizace Libre ho přeskočí

**ID:** `SYMBOL-a9dbd5e17e9caaf6` · **Funkce:** `128–148` · **Dekorátor:** ř. 127 · **Původní název:** `test_secops01_deaktivovany_ucet_libre_sync_preskoci`

**Příprava:** Fixture `db` a `monkeypatch`; účet z [`_user`](#symbol-de6bcff15ab32225) s aktivním připojením Libre (atrapy údajů), deaktivovaný přes [`deactivate`](../backend/vlastni-data.md#symbol-49c42918ed9dc504); session úloh přes [`_presmeruj_session`](#symbol-b8074b1739f4a791); [`_sync_user`](../backend/sber-planovane-ulohy.md#symbol-de491464d4e454d8) nahrazen vnořenou funkcí [`test_secops01_deaktivovany_ucet_libre_sync_preskoci._spion`](#symbol-8d9542c4d2c8bdc1).

**Požadovaný assert contract:** Šifrovací klíč přihlašovacích údajů je nastavený; [`sync_all_libre`](../backend/sber-planovane-ulohy.md#symbol-0390b14a43f68912) nezavolá synchronizaci tohoto účtu a vrátí 0.

**Meze:** Návratová hodnota 0 platí pro celou testovací databázi. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-782744ea599a2ace"></a>
#### 3. Aktivní účet bez souhlasu se sbírá dál

**ID:** `SYMBOL-782744ea599a2ace` · **Funkce:** `152–180` · **Dekorátor:** ř. 151 · **Původní název:** `test_secops01_aktivni_ucet_bez_souhlasu_se_sbira_dal`

**Příprava:** Fixture `db` a `monkeypatch`; účet z [`_user`](#symbol-de6bcff15ab32225) s aktivními připojeními Dexcom i Libre, bez řádku souhlasu; session úloh přes [`_presmeruj_session`](#symbol-b8074b1739f4a791); [`_sync_user`](../backend/sber-planovane-ulohy.md#symbol-a7772d2c74725e9a) a [`_sync_user`](../backend/sber-planovane-ulohy.md#symbol-de491464d4e454d8) nahrazeny vnořenými funkcemi [`test_secops01_aktivni_ucet_bez_souhlasu_se_sbira_dal._spion_dex`](#symbol-0838f69241adf971) a [`test_secops01_aktivni_ucet_bez_souhlasu_se_sbira_dal._spion_llu`](#symbol-bed02b401a261470).

**Požadovaný assert contract:** Po [`sync_all_dexcom`](../backend/sber-planovane-ulohy.md#symbol-538dcd5140194708) a [`sync_all_libre`](../backend/sber-planovane-ulohy.md#symbol-0390b14a43f68912) je ID účtu v obou záznamech volání.

**Meze:** Docstring: regresní pojistka, prochází i před opravou; u Dexcomu jde o jediný zdroj nočních alarmů. Alarmy případ nespouští. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-6046e4ca459486be"></a>
#### 4. Deaktivace nemaže připojení

**ID:** `SYMBOL-6046e4ca459486be` · **Funkce:** `184–196` · **Dekorátor:** ř. 183 · **Původní název:** `test_secops01_deaktivace_nemaze_pripojeni`

**Příprava:** Fixture `db`; účet z [`_user`](#symbol-de6bcff15ab32225) s připojením Dexcom; deaktivace přes [`deactivate`](../backend/vlastni-data.md#symbol-49c42918ed9dc504).

**Požadovaný assert contract:** Připojení účtu existuje a jeho `enc_username` je dál atrapa `x`.

**Meze:** Docstring: deaktivace je vratná; znovuaktivaci případ neprovádí. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-095cc305e2a6261a"></a>
#### 5. Selhání commitu při smazání účtu: soubory zůstanou

**ID:** `SYMBOL-095cc305e2a6261a` · **Funkce:** `217–234` · **Dekorátor:** ř. 216 · **Původní název:** `test_secops03_selhani_commitu_soubory_zustanou`

**Příprava:** Fixture `db`, `monkeypatch` a [`denik`](#symbol-f6e088e26f18ae5f); účet z [`_user`](#symbol-de6bcff15ab32225); dva soubory z [`_nasad_soubory`](#symbol-a2d26c0f3ce4475e); `commit` session služby `DataSubjectService` nahrazen vnořenou funkcí [`test_secops03_selhani_commitu_soubory_zustanou._commit_spadne`](#symbol-9561535333184538).

**Požadovaný assert contract:** [`hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca) vyvolá `RuntimeError`; oba soubory existují a [`_radky`](#symbol-1c1d9d72cf0c36c6) deníku vrátí prázdný seznam.

**Meze:** Na konci případ adresář účtu smaže. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-c6d7c274a4badbf2"></a>
#### 6. Selhání mazání souborů se nehlásí jako smazáno

**ID:** `SYMBOL-c6d7c274a4badbf2` · **Funkce:** `238–263` · **Dekorátor:** ř. 237 · **Původní název:** `test_secops03_mazani_souboru_selze_nehlasi_smazano`

**Příprava:** Fixture `db`, `monkeypatch` a `denik`; účet z [`_user`](#symbol-de6bcff15ab32225); soubory z [`_nasad_soubory`](#symbol-a2d26c0f3ce4475e); `os.remove` a `os.unlink` nahrazeny vnořenou funkcí [`test_secops03_mazani_souboru_selze_nehlasi_smazano._nejde`](#symbol-3f0c894f3a0eff5d), `shutil.rmtree` vnořenou funkcí [`test_secops03_mazani_souboru_selze_nehlasi_smazano._tiche_rmtree`](#symbol-df030725761f04c5).

**Požadovaný assert contract:** Výsledek [`hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca) má `files_deleted` 0 a `files_cleanup_pending` 2.

**Meze:** Náhrady se po volání vrátí přes `monkeypatch.undo()`; potom úklid adresáře účtu a koše `.trash`. Deník případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-30838a6bc4121ea3"></a>
#### 7. Úspěšné smazání: soubory pryč a počet sedí

**ID:** `SYMBOL-30838a6bc4121ea3` · **Funkce:** `267–279` · **Dekorátor:** ř. 266 · **Původní název:** `test_secops03_uspech_soubory_pryc_a_pocet_sedi`

**Příprava:** Fixture `db` a `denik`; účet z [`_user`](#symbol-de6bcff15ab32225); dva soubory z [`_nasad_soubory`](#symbol-a2d26c0f3ce4475e); [`hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca).

**Požadovaný assert contract:** `files_deleted` je 2, oba soubory zmizely a v koši `.trash` není položka začínající ID účtu.

**Meze:** Docstring: regresní pojistka. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-2a643ca0c1cb9196"></a>
#### 8. Výmaz artefaktu: při chybě zůstane `deleted_at` prázdné

**ID:** `SYMBOL-2a643ca0c1cb9196` · **Funkce:** `287–312` · **Dekorátor:** ř. 286 · **Původní název:** `test_secops05_oserror_deleted_at_zustane_none_a_retry`

**Příprava:** Fixture `db`, `monkeypatch` a `tmp_path`; soubor de-id artefaktu zaregistrovaný přes [`register_artifact`](../backend/training-suppression.md#symbol-73ad1ff8c44302c1) pro jeden pseudonym; `os.remove` nahrazen vnořenou funkcí [`test_secops05_oserror_deleted_at_zustane_none_a_retry._nejde`](#symbol-70ac4fb7d00d8ce2).

**Požadovaný assert contract:** První [`purge_artifacts_for_subject`](../backend/training-suppression.md#symbol-a04c6336af1a11ed) vrátí 0, `deleted_at` zůstane `None` a soubor existuje; po vrácení `os.remove` vrátí druhý pokus 1, `deleted_at` je vyplněné a soubor zmizel.

**Meze:** Jen chyba `PermissionError`. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-c7d270cda2903f82"></a>
#### 9. Výmaz artefaktu: chybějící soubor je úspěch

**ID:** `SYMBOL-c7d270cda2903f82` · **Funkce:** `316–324` · **Dekorátor:** ř. 315 · **Původní název:** `test_secops05_chybejici_soubor_je_uspech`

**Příprava:** Fixture `db` a `tmp_path`; artefakt zaregistrovaný přes [`register_artifact`](../backend/training-suppression.md#symbol-73ad1ff8c44302c1) s cestou k neexistujícímu souboru.

**Požadovaný assert contract:** [`purge_artifacts_for_subject`](../backend/training-suppression.md#symbol-a04c6336af1a11ed) vrátí 1 a `deleted_at` je vyplněné.

**Meze:** Jen tento stav. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-d23996fa41241007"></a>
#### 10. Nedokončený výmaz se zopakuje

**ID:** `SYMBOL-d23996fa41241007` · **Funkce:** `328–352` · **Dekorátor:** ř. 327 · **Původní název:** `test_secops05_opakovani_nedokonceneho_vymazu`

**Příprava:** Fixture `db`, `monkeypatch` a `tmp_path`; artefakt z [`register_artifact`](../backend/training-suppression.md#symbol-73ad1ff8c44302c1), pseudonym potlačený přes [`suppress_subject`](../backend/training-suppression.md#symbol-8d6a1ed4cd62af63); první [`purge_artifacts_for_subject`](../backend/training-suppression.md#symbol-a04c6336af1a11ed) se `os.remove` nahrazeným vnořenou funkcí [`test_secops05_opakovani_nedokonceneho_vymazu._nejde`](#symbol-8498bd0cb4f26514) soubor nesmaže.

**Požadovaný assert contract:** Soubor po prvním pokusu existuje; [`opakuj_nedokonceny_vymaz`](../backend/training-suppression.md#symbol-f63e393dab6d476b) pak vrátí `purged` 1 a `failed` 0, `deleted_at` je vyplněné a soubor zmizel.

**Meze:** Docstring: jen pro aktivně potlačené subjekty; nepotlačený subjekt případ nezkouší. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-2d00cd0cfb5c680d"></a>
#### 11. Odvolání souhlasu zapíše řádek do deníku

**ID:** `SYMBOL-2d00cd0cfb5c680d` · **Funkce:** `360–378` · **Dekorátor:** ř. 359 · **Původní název:** `test_secops06_odvolani_zapise_radek_do_deniku`

**Příprava:** Fixture `db` a [`denik`](#symbol-f6e088e26f18ae5f); účet z [`_user`](#symbol-de6bcff15ab32225); [`grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) a [`revoke`](../backend/souhlasy-sluzba.md#symbol-996662485671ff69) účelu `model_training`; pseudonym z [`pseudonymous_subject_id`](../backend/denik-odvolani.md#symbol-81eb007ef46457f6); řádky z [`_radky`](#symbol-1c1d9d72cf0c36c6).

**Požadovaný assert contract:** Deník má aspoň jeden řádek s důvodem `consent_revoked`; poslední z nich má pseudonym účtu, účel `model_training` a čas `at` a nemá `user_id`; text deníku neobsahuje e-mail účtu.

**Meze:** Komentář: jen pseudonym, čas a důvod. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-f86f04730e084f5b"></a>
#### 12. Smazání účtu zapíše řádek do deníku

**ID:** `SYMBOL-f86f04730e084f5b` · **Funkce:** `382–391` · **Dekorátor:** ř. 381 · **Původní název:** `test_secops06_smazani_uctu_zapise_radek_do_deniku`

**Příprava:** Fixture `db` a [`denik`](#symbol-f6e088e26f18ae5f); účet z [`_user`](#symbol-de6bcff15ab32225); pseudonym z [`pseudonymous_subject_id`](../backend/denik-odvolani.md#symbol-81eb007ef46457f6); [`hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca); řádky z [`_radky`](#symbol-1c1d9d72cf0c36c6).

**Požadovaný assert contract:** Deník má řádek s pseudonymem účtu a důvodem `account_deleted`; e-mail účtu v deníku není.

**Meze:** Jen tento účet. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-22a3d1104bf1fcab"></a>
#### 13. Přehrání deníku po obnově potlačí subjekt

**ID:** `SYMBOL-22a3d1104bf1fcab` · **Funkce:** `395–433` · **Dekorátor:** ř. 394 · **Původní název:** `test_secops06_prehrani_po_obnove_potlaci_subjekt`

**Příprava:** Fixture `db` a `denik`; účet z [`_user`](#symbol-de6bcff15ab32225); udělení a odvolání `model_training` přes [`grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) a [`revoke`](../backend/souhlasy-sluzba.md#symbol-996662485671ff69); „obnova zálohy“ simulovaná smazáním řádku potlačení a vrácením souhlasu na `granted`.

**Požadovaný assert contract:** Po odvolání je pseudonym v [`active_suppressed_subject_ids`](../backend/training-suppression.md#symbol-c36e80c150f484a2), po simulované obnově není. [`prehrat_denik`](../backend/denik-odvolani.md#symbol-f57254768f4cfe6e) nanečisto vrátí `potlacit` s pseudonymem a nic nezapíše; ostře vrátí totéž a pseudonym je znovu potlačený; druhé ostré přehrání vrátí prázdné `potlacit`.

**Meze:** Obnova zálohy se jen simuluje v databázi testu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-43e5736efd2cb1ab"></a>
#### 14. Přehrání zablokuje obnovený smazaný účet

**ID:** `SYMBOL-43e5736efd2cb1ab` · **Funkce:** `437–463` · **Dekorátor:** ř. 436 · **Původní název:** `test_secops06_prehrani_zablokuje_obnoveny_smazany_ucet`

**Příprava:** Fixture `db` a `denik`; účet z [`_user`](#symbol-de6bcff15ab32225) založený před 30 dny s připojením Dexcom; událost smazání účtu zapsaná přes [`zapis_udalost`](../backend/denik-odvolani.md#symbol-0849c1b7ada7b42c) s `DUVOD_SMAZANI_UCTU`.

**Požadovaný assert contract:** [`prehrat_denik`](../backend/denik-odvolani.md#symbol-f57254768f4cfe6e) nanečisto vrátí `zablokovat_ucty` s ID účtu a účet zůstane aktivní; po ostrém přehrání je účet i připojení neaktivní, `enc_username` připojení je dál atrapa `x` a účet existuje.

**Meze:** Komentář: nic se nemaže, jen blokace. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-10d5d4a1008e4f5c"></a>
#### 15. Přehrání neblokuje nový účet se stejným ID

**ID:** `SYMBOL-10d5d4a1008e4f5c` · **Funkce:** `467–487` · **Dekorátor:** ř. 466 · **Původní název:** `test_secops06_prehrani_neblokuje_novy_ucet_se_stejnym_id`

**Příprava:** Fixture `db` a `denik`; účet z [`_user`](#symbol-de6bcff15ab32225) založený teď; událost smazání účtu přes [`zapis_udalost`](../backend/denik-odvolani.md#symbol-0849c1b7ada7b42c) s časem před 2 dny.

**Požadovaný assert contract:** Ostré [`prehrat_denik`](../backend/denik-odvolani.md#symbol-f57254768f4cfe6e) nechá účet aktivní, `zablokovat_ucty` je prázdné, `preskoceno_novy_ucet` obsahuje ID účtu a pseudonym není v tabulce `TrainingSuppression`.

**Meze:** Docstring: účet založený po události je jiný člověk, jen ohlásit; ohlášení mimo vrácený slovník případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-9e9860e58a352435"></a>
#### 16. Znovuudělení po odvolání se nepotlačí

**ID:** `SYMBOL-9e9860e58a352435` · **Funkce:** `491–505` · **Dekorátor:** ř. 490 · **Původní název:** `test_secops06_znovuudeleni_po_odvolani_neni_potlaceno`

**Příprava:** Fixture `db` a [`denik`](#symbol-f6e088e26f18ae5f); účet z [`_user`](#symbol-de6bcff15ab32225); udělení, odvolání a znovuudělení `model_training` přes [`grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) a [`revoke`](../backend/souhlasy-sluzba.md#symbol-996662485671ff69); řádky z [`_radky`](#symbol-1c1d9d72cf0c36c6).

**Požadovaný assert contract:** Poslední řádek deníku má důvod `consent_regranted`; [`prehrat_denik`](../backend/denik-odvolani.md#symbol-f57254768f4cfe6e) nanečisto nemá pseudonym v `potlacit`.

**Meze:** Docstring: platí poslední vůle. Ostré přehrání případ nevolá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-52e328846c70a425"></a>
#### 17. Vadný řádek deníku se nahlásí

**ID:** `SYMBOL-52e328846c70a425` · **Funkce:** `509–515` · **Dekorátor:** ř. 508 · **Původní název:** `test_secops06_vadny_radek_se_nahlasi_nezamlci`

**Příprava:** Fixture `db` a [`denik`](#symbol-f6e088e26f18ae5f); deník ručně zapsaný se dvěma řádky: nedokončený JSON a platné odvolání pro pseudonym `gb-x`.

**Požadovaný assert contract:** [`prehrat_denik`](../backend/denik-odvolani.md#symbol-f57254768f4cfe6e) nanečisto vrátí `vadne_radky` s číslem 1 a `potlacit` s `gb-x`.

**Meze:** Jen jeden vadný řádek. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-d7cb39278582d7b2"></a>
#### 18. Výchozí cesta deníku leží vedle `uploads`, ne v něm

**ID:** `SYMBOL-d7cb39278582d7b2` · **Funkce:** `518–527` · **Původní název:** `test_secops06_vychozi_cesta_deniku_je_vedle_uploads_ne_v_nich`

**Příprava:** Bez fixture; [`cesta_deniku`](../backend/denik-odvolani.md#symbol-68c68a10ded86984) bez náhrady.

**Požadovaný assert contract:** Jméno souboru je `erasure_ledger.jsonl`, rodič cesty je rodič `settings.upload_dir` a cesta nezačíná `/app/data`.

**Meze:** Docstring: v testech je `upload_dir` dočasný adresář, protože ho conftest přepisuje; conftest se zde nečetl. Produkční cestu `/app/data` případ jen vylučuje. Vazba: bez CALC karty (případ kontroluje sběr, mazání nebo deník odvolání, ne výpočet).

<a id="symbol-c9e8ae94be1248b3"></a>
#### 19. Libre: zmizelý člověk hlásí vlastní událost hned

**ID:** `SYMBOL-c9e8ae94be1248b3` · **Funkce:** `552–575` · **Původní název:** `test_p10_zmizely_clovek_hlasi_vlastni_udalost_hned`

**Příprava:** Fixture `monkeypatch`; logger `libre_sync` nahrazen špiónem [`_LogSpy`](#symbol-a0c3a95458e01e44), vyprázdněné `_last_ok` a `_last_stale_log`; pevný čas 26. 9. 2026 3:00 UTC; [`_check_ingest_health`](../backend/sber-planovane-ulohy.md#symbol-f69ac7b6ff16ff94) pro uživatele 7: stav `ok`, za minutu `patient_missing`, pak za 2 a za 25 minut znovu `patient_missing`.

**Požadovaný assert contract:** Po první chybě je seznam chybových událostí právě `libre.ingest_patient_missing`; po dalších dvou voláních se nezmění.

**Meze:** Komentáře: omezení četnosti a po 20 minutách žádný druhý obecný poplach. Jiné úrovně logu špión zahazuje. Vazba: bez CALC karty (případ kontroluje chybové události logu, ne výpočet).

<a id="symbol-4ef85c729d668b2d"></a>
#### 20. Libre: nutný výběr člověka hlásí vlastní událost

**ID:** `SYMBOL-4ef85c729d668b2d` · **Funkce:** `578–590` · **Původní název:** `test_p10_vyber_cloveka_hlasi_vlastni_udalost`

**Příprava:** Fixture `monkeypatch`; špión [`_LogSpy`](#symbol-a0c3a95458e01e44) místo loggeru `libre_sync`, vyprázdněné `_last_ok` a `_last_stale_log`; [`_check_ingest_health`](../backend/sber-planovane-ulohy.md#symbol-f69ac7b6ff16ff94) pro uživatele 8 se stavem `patient_selection_required`.

**Požadovaný assert contract:** Jediná chybová událost je `libre.ingest_patient_missing` s `last_status` `patient_selection_required`.

**Meze:** Jen jedno volání. Vazba: bez CALC karty (případ kontroluje chybové události logu, ne výpočet).

<a id="symbol-7d43c8aa8467081e"></a>
#### 21. Model účtenky zásob je v `models/` a v registru

**ID:** `SYMBOL-7d43c8aa8467081e` · **Funkce:** `597–611` · **Původní název:** `test_v4_8_model_uctenky_je_v_models_a_v_registru`

**Příprava:** Bez fixture; [`SupplyOperationReceipt`](../backend/modely.md#symbol-131986705840ef5c) z `models.supply_operation_receipt` a jméno `SupplyOperationReceipt` z routeru zásob; `OWNED_TABLES` a `SCOPE_VIA_SUPPLIES` ze služby `data_subject_service`.

**Požadovaný assert contract:** Router používá týž model; registr má položku `supply_operation_receipts` s rozsahem `SCOPE_VIA_SUPPLIES`, zahrnutou v exportu i v mazání, a stojí před `user_supplies`.

**Meze:** Hláška: dítě před rodičem kvůli mazání bezpečnému vůči cizím klíčům. Ostatní položky registru případ nečte. Vazba: bez CALC karty (případ kontroluje registr tabulek a export, ne výpočet).

<a id="symbol-ef6b9935df730989"></a>
#### 22. Export obsahuje jen vlastní účtenky

**ID:** `SYMBOL-ef6b9935df730989` · **Funkce:** `615–637` · **Dekorátor:** ř. 614 · **Původní název:** `test_v4_8_export_obsahuje_jen_vlastni_uctenky`

**Příprava:** Fixture `db`; dva účty z [`_user`](#symbol-de6bcff15ab32225), každý se senzorovou zásobou 3 kusy a účtenkou s klíčem `k-` a ID účtu; [`export_all_json`](../backend/vlastni-data.md#symbol-34c1316fcd46aca8) pro první účet.

**Požadovaný assert contract:** Tabulka `supply_operation_receipts` exportu má jen klíč prvního účtu a souhrn `counts` pro ni 1.

**Meze:** Soubor exportu se po přečtení smaže. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje registr tabulek a export, ne výpočet).

<a id="symbol-1918ed5e7dfab28c"></a>
#### 23. Skript přehrání: ostrý běh bez zálohy odmítne

**ID:** `SYMBOL-1918ed5e7dfab28c` · **Funkce:** `644–652` · **Původní název:** `test_secops06_skript_ostre_bez_zalohy_odmitne`

**Příprava:** Fixture `monkeypatch`; argumenty příkazové řádky jen `--ostre`; [`main`](../backend/denik-a-dataset-cli.md#symbol-ec3e7f50a37be02b) skriptu `scripts/prehraj_denik_odvolani.py`.

**Požadovaný assert contract:** Skončí `SystemExit` s kódem 2.

**Meze:** Jen tato kombinace argumentů. Vazba: bez CALC karty (případ kontroluje skript přehrání deníku, ne výpočet).

<a id="symbol-d11abe14b03d6ef9"></a>
#### 24. Skript přehrání: chybějící deník nahlas a nenulový kód

**ID:** `SYMBOL-d11abe14b03d6ef9` · **Funkce:** `656–665` · **Dekorátor:** ř. 655 · **Původní název:** `test_secops06_skript_bez_deniku_nahlas_a_nenulovy_kod`

**Příprava:** Fixture `tmp_path` a `capsys`; [`_run`](../backend/denik-a-dataset-cli.md#symbol-f1fd9f4711d44cb0) s neexistujícím deníkem, bez zálohy, nanečisto.

**Požadovaný assert contract:** Vrátí kód 2 a standardní výstup obsahuje `NEEXISTUJE`.

**Meze:** Databázi případ nežádá. Vazba: bez CALC karty (případ kontroluje skript přehrání deníku, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-zivotni-cyklus-dat-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_zivotni_cyklus_dat_2026_09_2x.py` · **Umístění:** `1–665` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V5-B, nálezy SECOPS01, SECOPS03, SECOPS05 / INT08, SECOPS06, P10 a V4-8; uvádí, že testy před opravou spadnou, kromě výslovně označených regresních pojistek (docstringy je uvádějí u případů 3 a 7). Importuje `json`, `os`, `shutil`, `datetime`, `Path`, `pytest`, `select`, `settings`, modely připojení Dexcom a Libre, `TrainingSuppression`, `User`, `UserConsent`, `UserSupply`, `pseudonymous_subject_id` a `hash_password`.

<a id="symbol-de6bcff15ab32225"></a>
#### `_user`

**ID:** `SYMBOL-de6bcff15ab32225` · **Umístění:** `49–60` · **Role:** pomocná definice

Asynchronní; vstupy: session, jméno a jménem volitelně `created_at`. Založí aktivního uživatele s e-mailem odvozeným ze jména a se syntetickým heslem (doména a heslo se neopisují), případně nastaví čas založení, a po `flush` ho vrátí. Podle výskytu jména ve zdroji ho používá 14 z 24 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 11, 12, 13, 14, 15, 16, 22).

<a id="symbol-a347d4a5ad84a555"></a>
#### `_SessionShim`

**ID:** `SYMBOL-a347d4a5ad84a555` · **Umístění:** `63–74` · **Role:** pomocná definice

Náhrada `AsyncSessionLocal()` z úloh: asynchronní kontextový správce, který vrátí testovací session (docstring: vidí necommitnutá data v SAVEPOINTu fixture `db`). Podle výskytu jména ve zdroji ho žádný z 24 případů modulu nevolá přímo; používá ho helper [`_presmeruj_session`](#symbol-b8074b1739f4a791).

<a id="symbol-58ec8fbb759add40"></a>
#### `_SessionShim.__init__` (metoda)

**ID:** `SYMBOL-58ec8fbb759add40` · **Umístění:** `67–68` · **Role:** pomocná definice · **Vlastník:** [`_SessionShim`](#symbol-a347d4a5ad84a555)

Vstup: session; uloží ji.

<a id="symbol-2805290edc2fdb6a"></a>
#### `_SessionShim.__aenter__` (metoda)

**ID:** `SYMBOL-2805290edc2fdb6a` · **Umístění:** `70–71` · **Role:** pomocná definice · **Vlastník:** [`_SessionShim`](#symbol-a347d4a5ad84a555)

Asynchronní; vrátí uloženou session.

<a id="symbol-371693a8fe355fa8"></a>
#### `_SessionShim.__aexit__` (metoda)

**ID:** `SYMBOL-371693a8fe355fa8` · **Umístění:** `73–74` · **Role:** pomocná definice · **Vlastník:** [`_SessionShim`](#symbol-a347d4a5ad84a555)

Asynchronní; vrátí False, výjimku tedy nepotlačí.

<a id="symbol-b8074b1739f4a791"></a>
#### `_presmeruj_session`

**ID:** `SYMBOL-b8074b1739f4a791` · **Umístění:** `77–80` · **Role:** pomocná definice

Vstupy: fixture `monkeypatch` a session. Nahradí `database.AsyncSessionLocal` lambdou, která vrátí [`_SessionShim`](#symbol-a347d4a5ad84a555) nad session. Podle výskytu jména ve zdroji ho používají 3 z 24 případů modulu (č. 1, 2, 3).

<a id="symbol-f6e088e26f18ae5f"></a>
#### `denik`

**ID:** `SYMBOL-f6e088e26f18ae5f` · **Umístění:** `84–90` · **Role:** pomocná definice

Fixture (`monkeypatch`, `tmp_path`): nahradí `erasure_ledger.cesta_deniku` lambdou, která vrátí soubor `erasure_ledger.jsonl` v dočasném adresáři, a tuto cestu vrátí. Docstring: nikdy sdílená cesta. Jménem nebo přes `usefixtures` ji žádá 10 z 24 případů modulu (č. 5, 6, 7, 11, 12, 13, 14, 15, 16, 17).

<a id="symbol-1c1d9d72cf0c36c6"></a>
#### `_radky`

**ID:** `SYMBOL-1c1d9d72cf0c36c6` · **Umístění:** `93–96` · **Role:** pomocná definice

Vstup: cesta deníku. Bez souboru vrátí prázdný seznam, jinak neprázdné řádky převedené z JSON. Podle výskytu jména ve zdroji ho používají 4 z 24 případů modulu (č. 5, 11, 12, 16).

<a id="symbol-1d83427d2ec164cd"></a>
#### `test_secops01_deaktivovany_ucet_dexcom_sync_preskoci._spion` (vnořená funkce)

**ID:** `SYMBOL-1d83427d2ec164cd` · **Umístění:** `116–117` · **Role:** pomocná definice · **Vlastník:** [případ 4.1 `test_secops01_deaktivovany_ucet_dexcom_sync_preskoci`](#symbol-03e58bccddddf5c2)

Asynchronní; vstupy: ID uživatele a klíč. Připíše ID do seznamu `volano` případu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 119.

<a id="symbol-8d9542c4d2c8bdc1"></a>
#### `test_secops01_deaktivovany_ucet_libre_sync_preskoci._spion` (vnořená funkce)

**ID:** `SYMBOL-8d9542c4d2c8bdc1` · **Umístění:** `140–141` · **Role:** pomocná definice · **Vlastník:** [případ 4.2 `test_secops01_deaktivovany_ucet_libre_sync_preskoci`](#symbol-a9dbd5e17e9caaf6)

Asynchronní; vstupy: ID uživatele a klíč. Připíše ID do seznamu `volano` případu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 143.

<a id="symbol-0838f69241adf971"></a>
#### `test_secops01_aktivni_ucet_bez_souhlasu_se_sbira_dal._spion_dex` (vnořená funkce)

**ID:** `SYMBOL-0838f69241adf971` · **Umístění:** `167–168` · **Role:** pomocná definice · **Vlastník:** [případ 4.3 `test_secops01_aktivni_ucet_bez_souhlasu_se_sbira_dal`](#symbol-782744ea599a2ace)

Asynchronní; připíše ID uživatele do seznamu `volano_dex`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 173.

<a id="symbol-bed02b401a261470"></a>
#### `test_secops01_aktivni_ucet_bez_souhlasu_se_sbira_dal._spion_llu` (vnořená funkce)

**ID:** `SYMBOL-bed02b401a261470` · **Umístění:** `170–171` · **Role:** pomocná definice · **Vlastník:** [případ 4.3 `test_secops01_aktivni_ucet_bez_souhlasu_se_sbira_dal`](#symbol-782744ea599a2ace)

Asynchronní; připíše ID uživatele do seznamu `volano_llu`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 174.

<a id="symbol-a2d26c0f3ce4475e"></a>
#### `_nasad_soubory`

**ID:** `SYMBOL-a2d26c0f3ce4475e` · **Umístění:** `203–213` · **Role:** pomocná definice

Vstup: ID uživatele. V `upload_dir` vytvoří adresář účtu s podadresářem `medical_docs` a dva soubory (`foto.webp`, `medical_docs/zprava.bin`) s obsahem `data`; vrátí jejich cesty. Podle výskytu jména ve zdroji ho používají 3 z 24 případů modulu (č. 5, 6, 7).

<a id="symbol-9561535333184538"></a>
#### `test_secops03_selhani_commitu_soubory_zustanou._commit_spadne` (vnořená funkce)

**ID:** `SYMBOL-9561535333184538` · **Umístění:** `224–225` · **Role:** pomocná definice · **Vlastník:** [případ 4.5 `test_secops03_selhani_commitu_soubory_zustanou`](#symbol-095cc305e2a6261a)

Asynchronní; vyvolá `RuntimeError` se zprávou o pádu databáze při commitu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 227.

<a id="symbol-3f0c894f3a0eff5d"></a>
#### `test_secops03_mazani_souboru_selze_nehlasi_smazano._nejde` (vnořená funkce)

**ID:** `SYMBOL-3f0c894f3a0eff5d` · **Umístění:** `244–245` · **Role:** pomocná definice · **Vlastník:** [případ 4.6 `test_secops03_mazani_souboru_selze_nehlasi_smazano`](#symbol-c6d7c274a4badbf2)

Libovolné vstupy; vyvolá `PermissionError`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 250, 251.

<a id="symbol-df030725761f04c5"></a>
#### `test_secops03_mazani_souboru_selze_nehlasi_smazano._tiche_rmtree` (vnořená funkce)

**ID:** `SYMBOL-df030725761f04c5` · **Umístění:** `247–248` · **Role:** pomocná definice · **Vlastník:** [případ 4.6 `test_secops03_mazani_souboru_selze_nehlasi_smazano`](#symbol-c6d7c274a4badbf2)

Libovolné vstupy; nic neudělá a vrátí `None` (komentář: jako `ignore_errors=True`). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 252.

<a id="symbol-70ac4fb7d00d8ce2"></a>
#### `test_secops05_oserror_deleted_at_zustane_none_a_retry._nejde` (vnořená funkce)

**ID:** `SYMBOL-70ac4fb7d00d8ce2` · **Umístění:** `295–296` · **Role:** pomocná definice · **Vlastník:** [případ 4.8 `test_secops05_oserror_deleted_at_zustane_none_a_retry`](#symbol-2a643ca0c1cb9196)

Libovolné vstupy; vyvolá `PermissionError`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 8) na ř. 298.

<a id="symbol-8498bd0cb4f26514"></a>
#### `test_secops05_opakovani_nedokonceneho_vymazu._nejde` (vnořená funkce)

**ID:** `SYMBOL-8498bd0cb4f26514` · **Umístění:** `339–340` · **Role:** pomocná definice · **Vlastník:** [případ 4.10 `test_secops05_opakovani_nedokonceneho_vymazu`](#symbol-d23996fa41241007)

Libovolné vstupy; vyvolá `PermissionError`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 342.

<a id="symbol-a0c3a95458e01e44"></a>
#### `_LogSpy`

**ID:** `SYMBOL-a0c3a95458e01e44` · **Umístění:** `534–549` · **Role:** pomocná definice

Špión loggeru: chybové události ukládá, `info` a `warning` zahazuje. Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 19, 20).

<a id="symbol-83ca3f7ba49ef783"></a>
#### `_LogSpy.__init__` (metoda)

**ID:** `SYMBOL-83ca3f7ba49ef783` · **Umístění:** `535–536` · **Role:** pomocná definice · **Vlastník:** [`_LogSpy`](#symbol-a0c3a95458e01e44)

Založí prázdný seznam `errors`.

<a id="symbol-51fdf8cc09619a3f"></a>
#### `_LogSpy.error` (metoda)

**ID:** `SYMBOL-51fdf8cc09619a3f` · **Umístění:** `538–539` · **Role:** pomocná definice · **Vlastník:** [`_LogSpy`](#symbol-a0c3a95458e01e44)

Vstupy: událost a pojmenované argumenty; uloží je jako dvojici do `errors`.

<a id="symbol-59ab5faec8127135"></a>
#### `_LogSpy.info` (metoda)

**ID:** `SYMBOL-59ab5faec8127135` · **Umístění:** `541–542` · **Role:** pomocná definice · **Vlastník:** [`_LogSpy`](#symbol-a0c3a95458e01e44)

Libovolné vstupy; nic nedělá.

<a id="symbol-c65de2f55aabb0bf"></a>
#### `_LogSpy.warning` (metoda)

**ID:** `SYMBOL-c65de2f55aabb0bf` · **Umístění:** `544–545` · **Role:** pomocná definice · **Vlastník:** [`_LogSpy`](#symbol-a0c3a95458e01e44)

Libovolné vstupy; nic nedělá.

<a id="symbol-df279eec757f962c"></a>
#### `_LogSpy.error_events` (metoda)

**ID:** `SYMBOL-df279eec757f962c` · **Umístění:** `548–549` · **Role:** pomocná definice · **Vlastník:** [`_LogSpy`](#symbol-a0c3a95458e01e44)

Vlastnost (`@property`): vrátí seznam jmen uložených chybových událostí.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce a třídy a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-c3454e5741aa94dc"></a>`SYMBOL-c3454e5741aa94dc` · 80 | `_presmeruj_session.lambda#1`, náhrada `database.AsyncSessionLocal` přes `monkeypatch.setattr` | [helper modulu 4 `_presmeruj_session`](#symbol-b8074b1739f4a791) | Bez vstupů vrátí nový [`_SessionShim`](#symbol-a347d4a5ad84a555) nad testovací session. |
| <a id="symbol-ba42001de88e41b8"></a>`SYMBOL-ba42001de88e41b8` · 89 | `denik.lambda#1`, náhrada `erasure_ledger.cesta_deniku` přes `monkeypatch.setattr` | [helper modulu 4 `denik`](#symbol-f6e088e26f18ae5f) | Bez vstupů vrátí cestu dočasného souboru deníku. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „celý řetěz“ nebo „dnes spadne“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Případy modulů 2 a 4 volají služby a úlohy přímo nad testovací session; modul 3 jde většinou přes HTTP klienta. Případ modulu 1 nevolá produkční kód vůbec, jen čte konstantu jiného testového modulu. Odkazy na helpery na této stránce build ověřuje strojově: případ nebo helper odkazuje jen na definici, kterou ve svém těle (včetně dekorátorů) opravdu volá.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 118 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi ani síť. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01. Produkční `services/reconsent_stav.py`, `services/reconsent_policy.py`, `services/consent_service.py`, `services/consent_data_gate.py`, `routers/consents.py`, `routers/supplies.py`, `routers/labs.py`, `routers/blood_pressure.py`, `routers/meal_events.py`, `services/storage_service.py`, `services/data_subject_service.py`, `tasks/dexcom_sync.py`, `tasks/libre_sync.py`, `services/training_suppression.py`, `services/erasure_ledger.py`, `utils/pseudonym.py`, `scripts/prehraj_denik_odvolani.py`, migrace 0092 ani cizí testový modul `test_wearable_daily_rollup_db_2026_08.py` (kromě vyhledání řádku s definicí `_DAY`) se zde nově nečetly; odkazy vedou na jejich přijaté reference, kde existují. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
