# Testy backendu: Syai, version-info, kontrola nové verze a aktualizace serveru

[Reference](../README.md) · [Zdroje CGM](../backend/cgm-zdroje.md#symbol-1da455ca3ecd7ff6) · [Zdroje pacienta](../backend/pacientske-zdroje.md#symbol-c2a6d553d773893c) · [Karta příjmu dat v dohledu](../dohled/server-ingest-chyby.md#symbol-c6ea47be12b0419d) · [Verze a moduly serveru](../backend/verze-a-api-pomocnici.md#symbol-a851c5950b52d8d1) · [Kontrola nové verze serveru](../backend/obnova-hesla-a-verze-serveru.md#symbol-56e8139bca2aa73b)

Sedm testových modulů backendu z 26. 10. až 10. 11. 2026 hlídá dvě oblasti. Zdroj CGM Syai: kontrakt ID a hodnot zdroje, příjem glykémie z telefonu, guard kvality, senzor, report a jeho místo v dohledu (inventář zdrojů pacienta, platformní sonda a karta příjmu dat). Informace o serveru pro aplikaci: moduly a kontrakt ve veřejném `version-info` a kontrola nové verze serveru na GitHubu, kterou vidí každý přihlášený člen domácnosti. Testy příjmu glykémie, guardu kvality a hypo-risku stránka jen popisuje; syntetické hodnoty glykémie, adresy a testovací tajemství ze zdroje neuvádí.

Stránka popisuje 114 definic 7 modulů s 77 případy testů. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Karty jsou definice modulu a metody tříd; vnořené funkce, vnořené třídy a anonymní funkce jsou součástí karty rodiče a konstanty modulů popisuje úvod oddílu souboru. Seznamy případů parametrizace jsou v dekorátorech zkrácené na počet. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py`

Soubor má 302 řádků (SHA-256 obsahu v LF `b4d79e475de9ab14ed480c8e089cf5f717366b5585207d73d5a97869813836c8`). Přidal ho commit `f0a5d2ea7` (26. 10. 2026). Hlídá serverovou stranu zdroje CGM Syai: ID `syai` v registru zdrojů, hodnotu zdroje `syai_app`, klíč idempotence `syai_<sekundy>`, životnost senzoru 14 dní a popisek „Syai Tag“ v reportu. Podle docstringu se tato ID už nemají měnit, rozsah hodnot a mez času do budoucna platí pro Syai stejnou cestou jako pro Libre a Dexcom a mobilní aplikace drží protějšek v testu `syai_kontrakt_zdroje_2026_10_27_test.dart`. Testy registru, schématu, guardu kvality, senzoru, reportu a datového kontraktu jsou čisté; čtyři testy příjmu a hypo-risku pracují s testovací databází společného conftestu. Konstanty modulu: `SYAI_ID`, `SYAI_SOURCE`, `NOW` (pevný čas 27. 10. 2026), `URL` (cesta API příjmu glykémie) a počítadlo `_seq`. Definic: 22, z toho 17 testů; testy celkem: 18 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-5e63783241125de7"></a>
### `test_syai_je_v_registru_zdroju_s_hodnotou_syai_app_2026_10_27`

**ID:** `SYMBOL-5e63783241125de7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:45–52`

```python
def test_syai_je_v_registru_zdroju_s_hodnotou_syai_app_2026_10_27():
```

**Účel:** Hlídá, že registr zdrojů CGM zná Syai pod ID `syai` s jedinou hodnotou zdroje `syai_app`.

**Vstupy:** Bez parametrů; konstanty `SYAI_ID` a `SYAI_SOURCE`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `guard.get_guard_by_id("syai")` nesmí vrátit `None`; záznam má popisek „Syai“, `source_values` jen `syai_app` a `provider_reports_sensor_state` rovné `False` (komentář: vysílání aplikace Syai o senzoru nic neříká, platí jen heuristiky jako u Dexcomu). `guard.get_guard_for_source("syai_app")` musí vrátit záznam s ID `syai`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čistý test bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-61f0c00b89fafd2b"></a>
### `test_dosavadni_zdroje_v_registru_beze_zmeny_2026_10_27`

**ID:** `SYMBOL-61f0c00b89fafd2b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:55–61`

```python
def test_dosavadni_zdroje_v_registru_beze_zmeny_2026_10_27():
```

**Účel:** Regresní pojistka: přidání Syai nezměnilo hodnoty zdrojů Libre a Dexcomu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Záznam `libre_linkup` musí mít hodnoty zdroje `libre_api`, `libre2`, `libre3` a `libre_ble`, záznam `dexcom_share` hodnoty `dexcom_share` a `dexcom_g7`; pro ruční zdroj `manual` registr záznam nevrátí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-710e5dfc77cd9f28"></a>
### `test_syai_zna_priorita_a_katalog_zdroju_2026_10_27`

**ID:** `SYMBOL-710e5dfc77cd9f28` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:64–71`

```python
def test_syai_zna_priorita_a_katalog_zdroju_2026_10_27():
```

**Účel:** Hlídá, že priorita zdrojů CGM a katalog zdrojů Syai znají a uloženou preferenci Syai nezahodí.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** ID `syai` musí být v `csp.known_source_ids()`, `csp.source_id_for_reading("syai_app")` musí vrátit `syai` a katalog `csp.source_catalog()` musí mít položku `syai`. Preference `{"mode": "prefer", "preferred": "syai"}` musí po `normalize_preference_payload` zůstat beze změny (komentář: nezahodí se jako neznámý zdroj).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-879a806e38873739"></a>
### `test_syai_app_je_znamy_zdroj_prijmu_2026_10_27`

**ID:** `SYMBOL-879a806e38873739` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:74–84`

```python
def test_syai_app_je_znamy_zdroj_prijmu_2026_10_27():
```

**Účel:** Hlídá, že schéma příjmu glykémie zná zdroj `syai_app`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Hodnota `syai_app` musí být v `KNOWN_GLUCOSE_SOURCES` ze `schemas.glucose`. Položka `GlucoseReadingItem` se syntetickou hodnotou, aktuálním časem, zdrojem `syai_app` a klíčem idempotence ve tvaru `syai_<sekundy>` musí projít validací a zachovat zdroj.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c9f5f5a90df22b72"></a>
### `test_syai_rozsah_jako_dexcom_2026_10_27`

**ID:** `SYMBOL-c9f5f5a90df22b72` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:88–97`

```python
def test_syai_rozsah_jako_dexcom_2026_10_27(hodnota):
```

**Dekorátory:** `@pytest.mark.parametrize('hodnota', [2 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že hodnota těsně mimo rozsah schématu příjmu se u Syai odmítne stejnou existující cestou jako u Dexcomu.

**Vstupy:** Parametrizace `hodnota` (dva případy): hodnota těsně pod spodní a těsně nad horní mezí rozsahu schématu.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro zdroj `syai_app` i `dexcom_share` musí vytvoření `GlucoseReadingItem` s touto hodnotou, aktuálním časem a klíčem vyhodit `ValidationError`. Podle docstringu modulu platí pro Syai stejný rozsah jako pro ostatní zdroje a žádná nová pravidla nevznikla.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Mez rozsahu sama test nehodnotí, jen shodu cesty se zdrojem Dexcom. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4699ce7a004313e0"></a>
### `test_syai_hranice_rozsahu_projdou_2026_10_27`

**ID:** `SYMBOL-4699ce7a004313e0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:100–107`

```python
def test_syai_hranice_rozsahu_projdou_2026_10_27():
```

**Účel:** Hlídá, že obě hraniční hodnoty rozsahu schématu příjmu se u Syai přijmou.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro spodní a horní mez rozsahu vytvoří `GlucoseReadingItem` se zdrojem `syai_app`; vytvoření nesmí vyhodit výjimku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-610dc55675c3ceb4"></a>
### `test_syai_budouci_cas_odmitnut_jako_u_ostatnich_2026_10_27`

**ID:** `SYMBOL-610dc55675c3ceb4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:110–118`

```python
def test_syai_budouci_cas_odmitnut_jako_u_ostatnich_2026_10_27():
```

**Účel:** Hlídá, že záznam Syai s časem příliš daleko v budoucnosti schéma odmítne.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `GlucoseReadingItem` se zdrojem `syai_app` a časem o 16 minut v budoucnosti musí vyhodit `ValidationError` (docstring modulu uvádí mez nejvýš 15 minut do budoucna, stejnou jako u ostatních zdrojů).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2f2882cb06f81de7"></a>
### `test_idempotency_klic_syai_se_vejde_do_sloupce_2026_10_27`

**ID:** `SYMBOL-2f2882cb06f81de7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:121–128`

```python
def test_idempotency_klic_syai_se_vejde_do_sloupce_2026_10_27():
```

**Účel:** Hlídá, že klíč idempotence Syai ve tvaru `syai_<sekundy>` se vejde do limitu 36 znaků schématu i sloupce databáze.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Sestaví klíč z předpony `syai_` a času v milisekundách vyděleného tisícem. Délka musí být nejvýš 36 znaků a `GlucoseReadingItem` s tímto klíčem musí projít validací.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-88d7c67ccc7ab3d8"></a>
### `_R`

**ID:** `SYMBOL-88d7c67ccc7ab3d8` · **Druh:** třída · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:139–142`

```python
class _R:
```

**Dekorátory:** `@dataclass`

**Účel:** Napodobenina řádku glykémie pro guard kvality.

**Vstupy:** Pole `value` (číslo), `timestamp` (čas) a nepovinné `raw_value` (celé číslo, výchozí `None`).

**Výstup:** Datová třída se třemi poli.

**Postup:** Dekorátor `@dataclass` vytvoří konstruktor a porovnání; metody třída nemá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o model databáze.

**Volající a návaznosti:** `_rada`.

**Čas a životní cyklus:** Bez stavu mimo instanci.

<a id="symbol-a0f161383cfea862"></a>
### `_rada`

**ID:** `SYMBOL-a0f161383cfea862` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:145–147`

```python
def _rada(n: int, value: float, step_min: int = 5) -> list[_R]:
```

**Účel:** Vytvoří řadu bodů se stejnou hodnotou v pravidelném kroku, jakou dává zamrzlý senzor.

**Vstupy:** `n`: počet bodů; `value`: hodnota všech bodů; `step_min`: krok v minutách, výchozí 5.

**Výstup:** Seznam `n` objektů `_R`.

**Postup:** Začne `n` kroků před konstantou modulu `NOW` a přidává body po `step_min` minutách; poslední bod je jeden krok před `NOW`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy zamrzlé řady.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-fbce020e8b7ee372"></a>
### `test_syai_hypo_zamrzla_rada_se_neoznaci_2026_10_27`

**ID:** `SYMBOL-fbce020e8b7ee372` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:150–154`

```python
def test_syai_hypo_zamrzla_rada_se_neoznaci_2026_10_27():
```

**Účel:** Hlídá, že guard kvality u Syai neoznačí zamrzlou řadu, jejíž hodnota je v pásmu hypoglykémie.

**Vstupy:** Bez parametrů; konstanta `NOW`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `guard.evaluate` s guardem `syai` nad řadou 24 bodů se stejnou syntetickou hodnotou v pásmu hypoglykémie musí vrátit 24 příznaků a `flagged` rovné 0. Docstring: alarmy mají přednost před čistotou dat.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** DK11: test pravidlo guardu jen popisuje, nehodnotí ho. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b84609c0cb266e82"></a>
### `test_syai_zamrzla_rada_nad_hypo_se_oznaci_ale_neztrati_2026_10_27`

**ID:** `SYMBOL-b84609c0cb266e82` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:157–161`

```python
def test_syai_zamrzla_rada_nad_hypo_se_oznaci_ale_neztrati_2026_10_27():
```

**Účel:** Hlídá, že zamrzlou řadu Syai nad pásmem hypoglykémie guard označí, ale žádný bod nezahodí.

**Vstupy:** Bez parametrů; konstanta `NOW`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Řada 24 bodů se syntetickou hodnotou nad pásmem hypoglykémie: počet příznaků musí být 24 (komentář: nic se nezahazuje), `flagged` větší než 0 a jediný neprázdný příznak `frozen`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** DK11: jen popis. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ec6b302c6f5fde0e"></a>
### `test_syai_senzor_14_dni_rodina_syai_2026_10_27`

**ID:** `SYMBOL-ec6b302c6f5fde0e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:168–178`

```python
def test_syai_senzor_14_dni_rodina_syai_2026_10_27():
```

**Účel:** Hlídá výchozí životnost senzoru Syai 14 dní a rodinu senzoru `syai`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `sensor_lifetime.default_duration_days` musí pro `syai_tag` i `syai` vrátit 14 a `family_of` musí pro `syai_tag` i `SYAI` vrátit `syai`. Regresní část: `libre3` patří do rodiny `libre`, `dexcom_g7` do `dexcom` a neznámý typ nemá rodinu (`None`).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a489c6978b9454c9"></a>
### `test_syai_popisek_v_reportu_2026_10_27`

**ID:** `SYMBOL-a489c6978b9454c9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:181–188`

```python
def test_syai_popisek_v_reportu_2026_10_27():
```

**Účel:** Hlídá popisek zdroje CGM v reportu pro lékaře: Syai jako „Syai Tag“ a dosavadní popisky beze změny.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_cgm_source_label` z `routers.export_report` musí pro `syai_app` i `syai` vrátit „Syai Tag“, pro `dexcom_share` „Dexcom“ a pro `libre_api` i chybějící zdroj (`None`) „FreeStyle Libre 2+“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e77b7a6aa053ffdb"></a>
### `test_syai_rodina_datoveho_kontraktu_striktni_10_min_2026_10_27`

**ID:** `SYMBOL-e77b7a6aa053ffdb` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:191–197`

```python
def test_syai_rodina_datoveho_kontraktu_striktni_10_min_2026_10_27():
```

**Účel:** Hlídá, že datový kontrakt CGM řadí Syai do vlastní rodiny s mezerou cesty 10 minut.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `cgm_data_contract._source_family("syai_app")` musí vrátit `syai`. Výchozí `ContractConfig()` musí mít `path_gap_for("syai")` 10 minut a pro `libre` 16 minut.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-7c18edccab61c40f"></a>
### `_r`

**ID:** `SYMBOL-7c18edccab61c40f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:207–213`

```python
def _r(value: float, source: str, *, minut_zpet: int = 0, klic: str | None = None) -> dict:
```

**Účel:** Sestaví jednu položku těla požadavku na příjem glykémie.

**Vstupy:** `value`: hodnota; `source`: zdroj; `minut_zpet`: o kolik minut dřív, výchozí 0; `klic`: klíč idempotence, výchozí `None`.

**Výstup:** Slovník s klíči `value`, `timestamp`, `source` a `idempotency_key`.

**Postup:** Čas je aktuální čas UTC minus `minut_zpet` minut ve formátu ISO. Bez zadaného klíče použije náhodné UUID.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** DB testy příjmu z telefonu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-ec26724b38c0f4ec"></a>
### `_pocet`

**ID:** `SYMBOL-ec26724b38c0f4ec` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:216–222`

```python
async def _pocet(db, user_id: int, source: str) -> int:
```

**Účel:** Spočítá uložené glykémie uživatele z jednoho zdroje.

**Vstupy:** `db`: testovací session; `user_id`; `source`.

**Výstup:** Počet řádků (celé číslo).

**Postup:** Importuje model `GlucoseReading` a pošle dotaz `select(func.count())` s podmínkou na uživatele a zdroj; vrátí `scalar_one()`.

**Vedlejší účinky:** Čtení testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** DB testy příjmu z telefonu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-ca4d6ce0175229d6"></a>
### `test_syai_z_telefonu_se_ulozi_neni_unknown_source_2026_10_27`

**ID:** `SYMBOL-ca4d6ce0175229d6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:225–239`

```python
async def test_syai_z_telefonu_se_ulozi_neni_unknown_source_2026_10_27(client, auth_headers, db, test_user):
```

**Účel:** Hlídá, že glykémie Syai poslaná z telefonu se uloží a neskončí mezi odmítnutými položkami jako neznámý zdroj.

**Vstupy:** Fixture `client`, `auth_headers`, `db` a `test_user` ze společného conftestu; konstanta `URL` (cesta API příjmu glykémie).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pošle `POST` na `URL` se dvěma položkami: zdroj `libre_api` (před 6 minutami) a `syai_app` (před 5 minutami, se zadaným klíčem). Odpověď musí mít stav 201, `accepted_count` 2 a prázdné `rejected_items`; v databázi musí být právě jeden řádek Syai uživatele.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Syntetické hodnoty glykémie test neposuzuje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-31b8ebc2069e3ff2"></a>
### `test_syai_dedup_stejny_klic_jednou_2026_10_27`

**ID:** `SYMBOL-31b8ebc2069e3ff2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:242–249`

```python
async def test_syai_dedup_stejny_klic_jednou_2026_10_27(client, auth_headers, db, test_user):
```

**Účel:** Hlídá, že tentýž bod Syai poslaný dvakrát se stejným klíčem se uloží jen jednou.

**Vstupy:** Fixture `client`, `auth_headers`, `db` a `test_user`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Jeden bod Syai se zadaným klíčem pošle dvakrát. Obě odpovědi musí mít stav 201, druhá `duplicate_count` 1 a v databázi musí být jeden řádek Syai. Docstring jako příčinu uvádí frontu ze dvou izolátů nebo opakované odeslání.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-765435b37b639550"></a>
### `test_syai_mimo_rozsah_odmitnut_po_polozkach_2026_10_27`

**ID:** `SYMBOL-765435b37b639550` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:252–263`

```python
async def test_syai_mimo_rozsah_odmitnut_po_polozkach_2026_10_27(client, auth_headers, db, test_user):
```

**Účel:** Hlídá, že položka Syai mimo rozsah schématu se odmítne sama a ostatní položky dávky se uloží.

**Vstupy:** Fixture `client`, `auth_headers`, `db` a `test_user`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Dávka dvou položek Syai: první s hodnotou mimo rozsah, druhá v rozsahu. Odpověď musí mít stav 201, `accepted_count` 1 a v `rejected_items` jen index 0; v databázi musí být jeden řádek Syai.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-e36835972b233b44"></a>
### `_reading`

**ID:** `SYMBOL-e36835972b233b44` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:269–279`

```python
def _reading(user_id: int, value: float, minutes_ago: float, source: str):
```

**Účel:** Vytvoří model glykémie pro přímý zápis do testovací databáze.

**Vstupy:** `user_id`, `value`, `minutes_ago` (o kolik minut dřív) a `source`.

**Výstup:** Nový objekt `GlucoseReading` (zatím neuložený).

**Postup:** Zvýší počítadlo v konstantě modulu `_seq`. Klíč idempotence složí z předpony `sy27-`, prvních šesti znaků zdroje, počítadla a stáří v sekundách; `is_calibration` je `False`.

**Vedlejší účinky:** Změna počítadla `_seq` (platí po celý běh modulu).

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_syai_hypo_jen_na_syai_zazvoni_2026_10_27`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-4aeb3aa473e31c10"></a>
### `test_syai_hypo_jen_na_syai_zazvoni_2026_10_27`

**ID:** `SYMBOL-4aeb3aa473e31c10` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_kontrakt_zdroje_2026_10_27.py:282–302`

```python
async def test_syai_hypo_jen_na_syai_zazvoni_2026_10_27(db, test_user):
```

**Účel:** Hlídá, že výpočet hypo-risku při nenastavené prioritě zdrojů vezme hodnotu Syai, i když vedle čerstvých dat Libre ukazuje hypoglykémii jen Syai.

**Vstupy:** Fixture `db` a `test_user`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Do testovací databáze přidá tři čerstvé body Libre se stejnou hodnotou mimo pásmo hypoglykémie a tři body Syai, z nichž nejčerstvější je v pásmu hypoglykémie, a zavolá `flush`. `calculate_risk_score(db, uid)` z `routers.statistics` musí vrátit `cgm_value` rovnou hodnotě tohoto bodu Syai. Docstring: bez priority se bere nejhorší z čerstvých hodnot a bez registru zdrojů by hodnota Syai zmizela za Libre.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** DK11: výpočet rizika test jen popisuje, nehodnotí ho. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

## Soubor `backend/tests/test_syai_dohled_zdroje_2026_10_27.py`

Soubor má 307 řádků (SHA-256 obsahu v LF `2f58a23b0db08ed12399857d05c53018b08ac398c1dff1750b3de30b70216bbc`). Přidal ho commit `f0a5d2ea7` (26. 10. 2026). Hlídá Syai v dohledu: inventář očekávaných zdrojů pacienta (`services/patient_sources_service.py`), platformní sondu toku dat a kartu `ingest-health` (`services/admin_dashboard_service.py`). U pacienta jen se Syai mají Dexcom a Libre stav „nečeká se“, sonda Syai se neptá na tabulku připojení (Syai zapisuje jen telefon) a Syai, kterého zatím nikdo nemá, kartu neobarví. Podle docstringu se alarmová cesta nemění. Testy běží bez databáze nad náhradními session. Konstanta modulu: `NOW` (pevný čas 27. 10. 2026). Definic: 39, z toho 15 testů; testy celkem: 15 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-52d01e37b83b8cc1"></a>
### `_ago`

**ID:** `SYMBOL-52d01e37b83b8cc1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:33–34`

```python
def _ago(**kw):
```

**Účel:** Vrátí čas o zadanou dobu před pevným „teď“ modulu.

**Vstupy:** Pojmenované hodnoty pro `timedelta` (například `minutes`, `hours`).

**Výstup:** Čas `NOW - timedelta(**kw)`.

**Postup:** Odečte dobu od konstanty modulu `NOW`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy inventáře a sondy Syai.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-6dcff4cc1937ec3a"></a>
### `_Db`

**ID:** `SYMBOL-6dcff4cc1937ec3a` · **Druh:** třída · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:37–43`

```python
class _Db:
```

**Účel:** Náhradní session pro sběr zdrojů pacienta, která dotaz do databáze nepustí.

**Vstupy:** Bez parametrů.

**Výstup:** Objekt s metodami `begin_nested` a `execute`.

**Postup:** Sondy zdrojů testy nahrazují, proto skutečný dotaz znamená chybu testu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o skutečnou session SQLAlchemy.

**Volající a návaznosti:** `_collect`.

**Čas a životní cyklus:** Jedna instance na volání `_collect`.

<a id="symbol-8bbe7b5a8318a93d"></a>
### `_Db.begin_nested`

**ID:** `SYMBOL-8bbe7b5a8318a93d` · **Druh:** metoda · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:39–40`

```python
async def begin_nested(self):
```

**Dekorátory:** `@asynccontextmanager`

**Účel:** Napodobí vnořenou transakci jako prázdný asynchronní kontext.

**Vstupy:** Bez parametrů.

**Výstup:** Asynchronní správce kontextu.

**Postup:** Dekorátor `@asynccontextmanager`; tělo jen jednou předá řízení.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Služba zdrojů pacienta při sběru.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-e7373053919dea19"></a>
### `_Db.execute`

**ID:** `SYMBOL-e7373053919dea19` · **Druh:** metoda · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:42–43`

```python
async def execute(self, stmt):  # pragma: no cover — sondy se patchují
```

**Účel:** Odmítne každý dotaz do databáze.

**Vstupy:** `stmt`: dotaz.

**Výstup:** Nevrací, vždy vyhodí výjimku.

**Postup:** Vyhodí `AssertionError` s textem „neočekávaný dotaz do DB“ a dotazem; komentář řádku vyřazuje metodu z měření pokrytí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Dotaz mimo nahrazené sondy test shodí.

**Volající a návaznosti:** Služba zdrojů pacienta, kdyby se ptala databáze.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-f259923d9b1ba5e4"></a>
### `_item`

**ID:** `SYMBOL-f259923d9b1ba5e4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:46–50`

```python
def _item(key, *, expected, last=None, detection):
```

**Účel:** Sestaví položku inventáře zdroje stejnou klasifikací jako služba.

**Vstupy:** `key`: zdroj; `expected`: zda se zdroj čeká (`True`, `False` nebo `None`); `last`: čas posledních dat; `detection`: jak se to zjistilo.

**Výstup:** Slovník položky z `pss.classify_source`.

**Postup:** Zavolá `classify_source` s časem `NOW`; kotva je `data`, pokud je zadán čas dat, jinak žádná.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_collect` a testy inventáře.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-3381c9d54cbc69e9"></a>
### `_collect`

**ID:** `SYMBOL-3381c9d54cbc69e9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:53–74`

```python
def _collect(monkeypatch, items_by_key):
```

**Účel:** Spustí sběr zdrojů pacienta nad podvrženými sondami a vrátí blok i položky podle klíče.

**Vstupy:** `monkeypatch`; `items_by_key`: slovník zdroj → položka nebo výjimka.

**Výstup:** Dvojice (blok výsledku, slovník položek podle `key`).

**Postup:** Vnořené funkce, součást této karty: `consent` vrací souhlas „granted“, `intents` prázdný záměr a `probe` vrací položku ze slovníku, vyhodí zadanou výjimku a pro chybějící zdroj vrátí položku „nečeká se“ zjištěnou z tokenu. Nahradí jimi `pss._consent_state`, `wsr.user_source_intents` a `pss._probe_source` a přes `asyncio.run` zavolá `pss.collect_for_user(_Db(), 1, now=NOW)`.

**Vedlejší účinky:** Dočasné náhrady funkcí služby.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy zobecnění jiného CGM.

**Čas a životní cyklus:** Synchronní, uvnitř vlastní smyčky `asyncio.run`.

<a id="symbol-8d264a04fb0da845"></a>
### `test_syai_je_v_inventari_zdroju_pacienta_2026_10_27`

**ID:** `SYMBOL-8d264a04fb0da845` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:79–83`

```python
def test_syai_je_v_inventari_zdroju_pacienta_2026_10_27():
```

**Účel:** Hlídá, že Syai je v inventáři zdrojů pacienta s prahem zastarání jako ostatní CGM a dosavadní pořadí zdrojů se nezměnilo.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `syai` musí být v `pss.SOURCE_KEYS`, `STALE_AFTER["syai"]` musí být rovné druhé hodnotě `THRESH_CGM` a prvních pět klíčů musí být `oura`, `garmin`, `dexcom`, `libre` a `health_connect` (Syai až na konci).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e8a7473f94610669"></a>
### `test_pacient_jen_se_syai_dexcom_a_libre_necekaji_2026_10_27`

**ID:** `SYMBOL-e8a7473f94610669` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:88–100`

```python
def test_pacient_jen_se_syai_dexcom_a_libre_necekaji_2026_10_27(monkeypatch):
```

**Účel:** Hlídá, že u pacienta jen se Syai se Dexcom a Libre označí „nečeká se“ místo „nevíme“.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přes `_collect` podvrhne Syai jako očekávaný zdroj s čerstvými daty zjištěný z tepu telefonu a Dexcom s Libre bez informace. Syai musí mít stav `ok`; Dexcom i Libre stav `not_expected`, zjištění `other_cgm`, poznámku se slovem „Syai“ a musí být v seznamu `not_expected` bloku. Docstring: dvojice jiného CGM byla dřív pevně Dexcom a Libre a Syai neznala.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-af994d2e04dd383d"></a>
### `test_pacient_s_dexcomem_syai_se_neceka_2026_10_27`

**ID:** `SYMBOL-af994d2e04dd383d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:103–112`

```python
def test_pacient_s_dexcomem_syai_se_neceka_2026_10_27(monkeypatch):
```

**Účel:** Hlídá, že u pacienta s Dexcomem se Syai nečeká a věta u Libre zůstala stejná.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Dexcom je očekávaný s čerstvými daty z připojení, Libre a Syai bez informace. Syai musí mít stav `not_expected` a poznámku „CGM = Dexcom (Syai se nečeká)“, Libre poznámku „CGM = Dexcom (Libre se nečeká)“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-76b57629b76d199d"></a>
### `test_dve_pouzivana_cgm_poznamka_vyjmenuje_obe_2026_10_27`

**ID:** `SYMBOL-76b57629b76d199d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:115–122`

```python
def test_dve_pouzivana_cgm_poznamka_vyjmenuje_obe_2026_10_27(monkeypatch):
```

**Účel:** Hlídá, že při dvou používaných CGM poznámka u třetího vyjmenuje obě.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Dexcom i Syai jsou očekávané s čerstvými daty, Libre bez informace. Libre musí mít poznámku „CGM = Dexcom + Syai (Libre se nečeká)“; Dexcom i Syai stav `ok`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d951522875c8e27a"></a>
### `test_bez_jakehokoli_cgm_vsechna_nevime_2026_10_27`

**ID:** `SYMBOL-d951522875c8e27a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:125–133`

```python
def test_bez_jakehokoli_cgm_vsechna_nevime_2026_10_27(monkeypatch):
```

**Účel:** Regrese: bez kladné informace o jakémkoli CGM zůstanou všechny tři zdroje „nevíme“.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Dexcom, Libre a Syai jsou bez informace; každý musí mít stav `unknown` (docstring: žádný dohad).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4b7dae1709ab2bef"></a>
### `test_selhana_sonda_syai_nevysvetluje_nic_2026_10_27`

**ID:** `SYMBOL-4b7dae1709ab2bef` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:136–142`

```python
def test_selhana_sonda_syai_nevysvetluje_nic_2026_10_27(monkeypatch):
```

**Účel:** Hlídá, že selhaná sonda Syai nic nevysvětluje: Libre zůstane „nevíme“.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Sonda Syai vyhodí `RuntimeError`, Libre je bez informace. Syai musí mít zjištění `probe_failed` a Libre stav `unknown`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c1f986196827d3d5"></a>
### `_Result`

**ID:** `SYMBOL-c1f986196827d3d5` · **Druh:** třída · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:147–152`

```python
class _Result:
```

**Účel:** Napodobenina výsledku dotazu s jednou skalární hodnotou.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s metodou `scalar`.

**Postup:** Uloží hodnotu a vrátí ji.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o výsledek SQLAlchemy.

**Volající a návaznosti:** `_JedenDotazDb.execute`.

**Čas a životní cyklus:** Jedna instance na dotaz.

<a id="symbol-d238663cb92362ff"></a>
### `_Result.__init__`

**ID:** `SYMBOL-d238663cb92362ff` · **Druh:** metoda · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:148–149`

```python
def __init__(self, scalar):
```

**Účel:** Konstruktor výsledku.

**Vstupy:** `scalar`: vracená hodnota.

**Výstup:** Instance.

**Postup:** Uloží hodnotu do `_scalar`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_JedenDotazDb.execute`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-672f1464b2d73a34"></a>
### `_Result.scalar`

**ID:** `SYMBOL-672f1464b2d73a34` · **Druh:** metoda · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:151–152`

```python
def scalar(self):
```

**Účel:** Vrátí uloženou hodnotu.

**Vstupy:** Bez parametrů.

**Výstup:** Uložená hodnota.

**Postup:** Vrátí `_scalar`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Sonda Syai.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-8ad791e696957620"></a>
### `_JedenDotazDb`

**ID:** `SYMBOL-8ad791e696957620` · **Druh:** třída · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:155–164`

```python
class _JedenDotazDb:
```

**Účel:** Náhradní session pro sondu Syai, která zaznamená dotazy a na každý vrátí čas posledních dat.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s polem `dotazy` a metodou `execute`.

**Postup:** Docstring: sonda Syai smí udělat jen jeden dotaz, a to na nejnovější čas dat se zdrojem `syai_app`.

**Vedlejší účinky:** Žádné mimo paměť objektu.

**Chyby a meze:** Nejde o skutečnou session.

**Volající a návaznosti:** Testy sondy Syai.

**Čas a životní cyklus:** Jedna instance na test.

<a id="symbol-27376fc68ef677f8"></a>
### `_JedenDotazDb.__init__`

**ID:** `SYMBOL-27376fc68ef677f8` · **Druh:** metoda · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:158–160`

```python
def __init__(self, last):
```

**Účel:** Konstruktor náhradní session.

**Vstupy:** `last`: čas posledních dat nebo `None`.

**Výstup:** Instance s prázdným seznamem `dotazy`.

**Postup:** Uloží `last` a založí seznam dotazů.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy sondy Syai.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-15d3fb988d095eef"></a>
### `_JedenDotazDb.execute`

**ID:** `SYMBOL-15d3fb988d095eef` · **Druh:** metoda · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:162–164`

```python
async def execute(self, stmt):
```

**Účel:** Zaznamená dotaz a vrátí čas posledních dat.

**Vstupy:** `stmt`: dotaz.

**Výstup:** `_Result` s hodnotou `last`.

**Postup:** Připojí text dotazu do `dotazy`.

**Vedlejší účinky:** Změna seznamu `dotazy`.

**Chyby a meze:** Na obsah dotazu se neohlíží.

**Volající a návaznosti:** Sonda zdroje Syai.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-23de73ffe98c5dfe"></a>
### `_probe_syai`

**ID:** `SYMBOL-23de73ffe98c5dfe` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:167–169`

```python
async def _probe_syai(db, hb):
```

**Účel:** Zavolá sondu zdroje Syai služby zdrojů pacienta.

**Vstupy:** `db`: náhradní session; `hb`: poslední tep telefonu (slovník).

**Výstup:** Položka inventáře ze sondy.

**Postup:** Importuje `wearable_source_registry` a zavolá `pss._probe_source(db, "syai", 1, NOW, hb, None, wsr)`.

**Vedlejší účinky:** Viz sonda.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy sondy Syai.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-395d806767476ed4"></a>
### `test_sonda_syai_bez_tabulky_pripojeni_ceka_se_podle_tepu_2026_10_27`

**ID:** `SYMBOL-395d806767476ed4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:172–179`

```python
def test_sonda_syai_bez_tabulky_pripojeni_ceka_se_podle_tepu_2026_10_27():
```

**Účel:** Hlídá, že sonda Syai se neptá na tabulku připojení a „čeká se“ pozná z tepu telefonu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Session vrací čerstvý čas dat, tep hlásí `cgm_source` `syai_app`. Musí proběhnout právě jeden dotaz, a to na `glucose_readings` bez slova „connection“; položka musí mít `expected` `True`, zjištění `heartbeat` a stav `ok`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ec906c3f116404e5"></a>
### `test_sonda_syai_tep_jineho_zdroje_nerika_nic_2026_10_27`

**ID:** `SYMBOL-ec906c3f116404e5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:182–185`

```python
def test_sonda_syai_tep_jineho_zdroje_nerika_nic_2026_10_27():
```

**Účel:** Hlídá, že tep telefonu s jiným zdrojem CGM o Syai nic neříká.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Session bez dat, tep hlásí `dexcom_share`. Položka musí mít `expected` `None` a stav `unknown`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d987a0b898eadd3d"></a>
### `test_sonda_syai_tep_hlasi_ale_data_nechodi_je_stale_2026_10_27`

**ID:** `SYMBOL-d987a0b898eadd3d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:188–191`

```python
def test_sonda_syai_tep_hlasi_ale_data_nechodi_je_stale_2026_10_27():
```

**Účel:** Hlídá, že Syai hlášený tepem bez čerstvých dat je zastaralý.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Poslední data před dvěma hodinami, tep hlásí `syai_app`; stav položky musí být `stale`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-39827a465ebe4ab4"></a>
### `_Rows`

**ID:** `SYMBOL-39827a465ebe4ab4` · **Druh:** třída · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:196–208`

```python
class _Rows:
```

**Účel:** Napodobenina výsledku dotazu pro karty dohledu: řádky i skalár.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s metodami `scalars`, `all` a `scalar`.

**Postup:** Vrací uložené řádky nebo skalár.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o výsledek SQLAlchemy.

**Volající a návaznosti:** `_PodleZdrojeDb.execute`.

**Čas a životní cyklus:** Jedna instance na dotaz.

<a id="symbol-386f8099218b30fe"></a>
### `_Rows.__init__`

**ID:** `SYMBOL-386f8099218b30fe` · **Druh:** metoda · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:197–199`

```python
def __init__(self, rows=None, scalar=None):
```

**Účel:** Konstruktor výsledku.

**Vstupy:** `rows`: seznam řádků, výchozí prázdný; `scalar`: skalár, výchozí `None`.

**Výstup:** Instance.

**Postup:** Uloží řádky (při `None` prázdný seznam) a skalár.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_PodleZdrojeDb.execute`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-375293e7818db3d3"></a>
### `_Rows.scalars`

**ID:** `SYMBOL-375293e7818db3d3` · **Druh:** metoda · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:201–202`

```python
def scalars(self):
```

**Účel:** Vrátí sám sebe, aby šlo volat `scalars().all()`.

**Vstupy:** Bez parametrů.

**Výstup:** Tentýž objekt.

**Postup:** Vrátí `self`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Služba dohledu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-71286a5b94cca4f0"></a>
### `_Rows.all`

**ID:** `SYMBOL-71286a5b94cca4f0` · **Druh:** metoda · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:204–205`

```python
def all(self):
```

**Účel:** Vrátí uložené řádky.

**Vstupy:** Bez parametrů.

**Výstup:** Seznam řádků.

**Postup:** Vrátí `_rows`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Služba dohledu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-452a827975b20a72"></a>
### `_Rows.scalar`

**ID:** `SYMBOL-452a827975b20a72` · **Druh:** metoda · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:207–208`

```python
def scalar(self):
```

**Účel:** Vrátí uložený skalár.

**Vstupy:** Bez parametrů.

**Výstup:** Skalár nebo `None`.

**Postup:** Vrátí `_scalar`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Služba dohledu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-726a4f384b885c60"></a>
### `_PodleZdrojeDb`

**ID:** `SYMBOL-726a4f384b885c60` · **Druh:** třída · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:211–241`

```python
class _PodleZdrojeDb:
```

**Účel:** Náhradní session pro karty dohledu, která odpovídá podle obsahu dotazu, ne podle pořadí.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s metodami `execute` a `begin_nested`.

**Postup:** Rozliší dotaz na glykémie Syai, na aktivní uživatele a ostatní.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o skutečnou session; obsah dotazu pozná jen podle textu a parametrů.

**Volající a návaznosti:** Testy karty `ingest-health` a platformní sondy.

**Čas a životní cyklus:** Jedna instance na test.

<a id="symbol-c1f18e22ab2e2a0a"></a>
### `_PodleZdrojeDb.__init__`

**ID:** `SYMBOL-c1f18e22ab2e2a0a` · **Druh:** metoda · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:214–217`

```python
def __init__(self, *, active_ids, syai_rows, syai_last=None):
```

**Účel:** Konstruktor náhradní session.

**Vstupy:** Jen pojmenované: `active_ids` (aktivní uživatelé), `syai_rows` (dvojice uživatel a čas posledních dat), `syai_last` (nejnovější čas dat Syai, výchozí `None`).

**Výstup:** Instance.

**Postup:** Uloží tři hodnoty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy karty a sondy.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-7b425cac3bf9b281"></a>
### `_PodleZdrojeDb.execute`

**ID:** `SYMBOL-7b425cac3bf9b281` · **Druh:** metoda · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:219–234`

```python
async def execute(self, stmt, *_a, **_k):
```

**Účel:** Vrátí odpověď podle toho, na co se dotaz ptá.

**Vstupy:** `stmt`: dotaz; další argumenty se ignorují.

**Výstup:** `_Rows` s řádky nebo skalárem.

**Postup:** Pro dotaz na `glucose_readings` zploští parametry zkompilovaného dotazu. Když mezi nimi je `syai_app`, vrátí při `GROUP BY` řádky `syai_rows`, jinak skalár `syai_last`; jiný zdroj dostane prázdný výsledek. Dotaz na `users` s `is_active` dostane aktivní uživatele, vše ostatní prázdný výsledek.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Rozhoduje podle textu dotazu.

**Volající a návaznosti:** Služba dohledu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-20873d29c9ead63b"></a>
### `_PodleZdrojeDb.begin_nested`

**ID:** `SYMBOL-20873d29c9ead63b` · **Druh:** metoda · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:236–241`

```python
def begin_nested(self):
```

**Účel:** Napodobí vnořenou transakci.

**Vstupy:** Bez parametrů.

**Výstup:** Instance prázdného asynchronního kontextu.

**Postup:** Vnořená funkce `_cm` s dekorátorem `@asynccontextmanager`, součást této karty, jen jednou předá řízení; metoda vrátí její instanci.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Služba dohledu při izolaci dotazů.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-9c1e1655d3493ce5"></a>
### `_registr_wearables_odpovi`

**ID:** `SYMBOL-9c1e1655d3493ce5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:245–251`

```python
def _registr_wearables_odpovi(monkeypatch):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixture: registr wearables odpoví, že Oura ani Garmin nemá nikdo připojené.

**Vstupy:** `monkeypatch`.

**Výstup:** Bez návratové hodnoty.

**Postup:** Vnořená asynchronní funkce `_owners`, součást této karty, vrací pro `oura` i `garmin` prázdnou množinu; fixture jí nahradí `platform_connected_users` v `services.wearable_source_registry`.

**Vedlejší účinky:** Dočasná náhrada funkce registru.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy karty `ingest-health` a platformní sondy (jménem parametru).

**Čas a životní cyklus:** Fixture platná pro jeden test; dekorátor `@pytest.fixture`.

<a id="symbol-5cf71835624d9020"></a>
### `_sources`

**ID:** `SYMBOL-5cf71835624d9020` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:254–255`

```python
def _sources(envelope):
```

**Účel:** Převede obálku karty `ingest-health` na slovník zdrojů.

**Vstupy:** `envelope`: odpověď služby.

**Výstup:** Slovník `source_key` → řádek zdroje.

**Postup:** Projde `envelope["data"]["sources"]`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy karty.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-4403bf12d624b1c3"></a>
### `test_karta_ingest_health_syai_nikdo_nema_neni_nevime_2026_10_27`

**ID:** `SYMBOL-4403bf12d624b1c3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:258–265`

```python
async def test_karta_ingest_health_syai_nikdo_nema_neni_nevime_2026_10_27(_registr_wearables_odpovi):
```

**Účel:** Hlídá, že Syai, který zatím nikdo nemá, je na kartě `ingest-health` „nenastaveno“, ne „nevíme“.

**Vstupy:** Fixture `_registr_wearables_odpovi`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Dva aktivní uživatelé, žádná data Syai. `ads.get_ingest_health` musí pro Syai vrátit stav i `pipeline_state` rovné `STATE_NOT_CONFIGURED` a 0 připojených. Docstring: stav „nevíme“ by obarvil platformu a po nasazení vyvolal falešný poplach.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-fb9f1c58bda47aab"></a>
### `test_karta_ingest_health_syai_s_daty_je_agregat_2026_10_27`

**ID:** `SYMBOL-fb9f1c58bda47aab` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:268–277`

```python
async def test_karta_ingest_health_syai_s_daty_je_agregat_2026_10_27(_registr_wearables_odpovi):
```

**Účel:** Hlídá, že Syai s čerstvými daty je na kartě jen v agregátu: v pořádku, jeden připojený a jeden čerstvý.

**Vstupy:** Fixture `_registr_wearables_odpovi`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Jeden uživatel má data Syai před třemi minutami. Stav musí být `STATE_OK`, `connected_users` 1, `fresh_users` 1 a `pipeline_state` `ok`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-62f73389ca5a57db"></a>
### `test_karta_ingest_health_syai_mlci_je_stale_2026_10_27`

**ID:** `SYMBOL-62f73389ca5a57db` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:280–287`

```python
async def test_karta_ingest_health_syai_mlci_je_stale_2026_10_27(_registr_wearables_odpovi):
```

**Účel:** Hlídá, že Syai, který data posílal a teď nechodí, je zastaralý a stav „nenastaveno“ poruchu neschová.

**Vstupy:** Fixture `_registr_wearables_odpovi`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Poslední data Syai před pěti hodinami; `pipeline_state` musí být `stale`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-ec5fad802912412d"></a>
### `test_platformni_sonda_syai_bez_dat_not_instrumented_2026_10_27`

**ID:** `SYMBOL-ec5fad802912412d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:290–294`

```python
async def test_platformni_sonda_syai_bez_dat_not_instrumented_2026_10_27(_registr_wearables_odpovi):
```

**Účel:** Hlídá, že platformní sonda toku dat Syai bez dat hlásí `not_instrumented`.

**Vstupy:** Fixture `_registr_wearables_odpovi`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `ads._ingest_freshness` bez dat Syai musí pro řádek `syai` vrátit stav `not_instrumented` a druh `realtime`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-ad1312b98c5ccffd"></a>
### `test_platformni_sonda_syai_cerstva_data_ok_2026_10_27`

**ID:** `SYMBOL-ad1312b98c5ccffd` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:297–301`

```python
async def test_platformni_sonda_syai_cerstva_data_ok_2026_10_27(_registr_wearables_odpovi):
```

**Účel:** Hlídá, že platformní sonda Syai s čerstvými daty hlásí `ok`.

**Vstupy:** Fixture `_registr_wearables_odpovi`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nejnovější data Syai před dvěma minutami; řádek `syai` musí mít stav `ok`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-e9517f27cb64c98c"></a>
### `test_dexcom_a_libre_na_karte_beze_zmeny_jmenovatel_z_dat_2026_10_27`

**ID:** `SYMBOL-e9517f27cb64c98c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_syai_dohled_zdroje_2026_10_27.py:304–307`

```python
def test_dexcom_a_libre_na_karte_beze_zmeny_jmenovatel_z_dat_2026_10_27():
```

**Účel:** Regrese: výjimka „jen telefon“ na kartě platí jen pro Syai.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `ads._CGM_PHONE_ONLY_KEYS` musí být jen `syai` a `ads._CGM_SYAI_SOURCES` jen `syai_app`; Dexcom a Libre tak dál počítají uživatele z dat.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py`

Soubor má 138 řádků (SHA-256 obsahu v LF `f2dd2c58d8b5a314ef8a3cd07fe60cb1d4702609e5129ee1aafdecc7c7e6708b`). Přidal ho commit `41e37c7bf` (27. 10. 2026). Hlídá kartu `ingest-health` dohledu: uživatele Syai počítá i podle tepu telefonu (`cgm_source` `syai_app`), aby telefon, který Syai má, ale data už neposílá, z karty nezmizel. Podle docstringu jdou ven dál jen agregáty bez `user_id` a alarmová cesta se nemění. Testy běží bez databáze nad náhradní session. Modul nemá konstanty. Definic: 17, z toho 5 testů; testy celkem: 5 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-53cf076c1b39a693"></a>
### `_Rows`

**ID:** `SYMBOL-53cf076c1b39a693` · **Druh:** třída · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:25–37`

```python
class _Rows:
```

**Účel:** Napodobenina výsledku dotazu pro kartu dohledu: řádky i skalár.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s metodami `scalars`, `all` a `scalar`.

**Postup:** Vrací uložené řádky nebo skalár.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o výsledek SQLAlchemy.

**Volající a návaznosti:** `_TepDb.execute`.

**Čas a životní cyklus:** Jedna instance na dotaz.

<a id="symbol-ba399a80c477b4f1"></a>
### `_Rows.__init__`

**ID:** `SYMBOL-ba399a80c477b4f1` · **Druh:** metoda · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:26–28`

```python
def __init__(self, rows=None, scalar=None):
```

**Účel:** Konstruktor výsledku.

**Vstupy:** `rows`: seznam řádků, výchozí prázdný; `scalar`: skalár, výchozí `None`.

**Výstup:** Instance.

**Postup:** Uloží řádky (při `None` prázdný seznam) a skalár.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_TepDb.execute`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-b2ad82593185829f"></a>
### `_Rows.scalars`

**ID:** `SYMBOL-b2ad82593185829f` · **Druh:** metoda · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:30–31`

```python
def scalars(self):
```

**Účel:** Vrátí sám sebe, aby šlo volat `scalars().all()`.

**Vstupy:** Bez parametrů.

**Výstup:** Tentýž objekt.

**Postup:** Vrátí `self`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Služba dohledu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-a3c16c2e02f595f1"></a>
### `_Rows.all`

**ID:** `SYMBOL-a3c16c2e02f595f1` · **Druh:** metoda · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:33–34`

```python
def all(self):
```

**Účel:** Vrátí uložené řádky.

**Vstupy:** Bez parametrů.

**Výstup:** Seznam řádků.

**Postup:** Vrátí `_rows`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Služba dohledu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-dd17a94692af26c6"></a>
### `_Rows.scalar`

**ID:** `SYMBOL-dd17a94692af26c6` · **Druh:** metoda · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:36–37`

```python
def scalar(self):
```

**Účel:** Vrátí uložený skalár.

**Vstupy:** Bez parametrů.

**Výstup:** Skalár nebo `None`.

**Postup:** Vrátí `_scalar`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Služba dohledu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-2ec823864d8ff1f7"></a>
### `_parametry`

**ID:** `SYMBOL-2ec823864d8ff1f7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:40–44`

```python
def _parametry(stmt) -> list:
```

**Účel:** Vrátí plochý seznam hodnot parametrů zkompilovaného dotazu.

**Vstupy:** `stmt`: dotaz SQLAlchemy.

**Výstup:** Seznam hodnot.

**Postup:** Projde `stmt.compile().params`; seznamy a n-tice rozbalí, ostatní hodnoty přidá jednotlivě.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_TepDb.execute`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-9f812f6a0d608e20"></a>
### `_TepDb`

**ID:** `SYMBOL-9f812f6a0d608e20` · **Druh:** třída · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:47–79`

```python
class _TepDb:
```

**Účel:** Náhradní session pro kartu `ingest-health`, která odpovídá podle obsahu dotazu a umí napodobit selhání dotazu na tep telefonu.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s polem `tep_dotazy` a metodami `execute` a `begin_nested`.

**Postup:** Rozliší dotaz na tep telefonu, na glykémie Syai a na aktivní uživatele (docstring: podle obsahu, ne podle pořadí).

**Vedlejší účinky:** Žádné mimo paměť objektu.

**Chyby a meze:** Nejde o skutečnou session; obsah dotazu pozná jen podle textu a parametrů.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Jedna instance na test.

<a id="symbol-fda2932e581cf06d"></a>
### `_TepDb.__init__`

**ID:** `SYMBOL-fda2932e581cf06d` · **Druh:** metoda · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:50–55`

```python
def __init__(self, *, active_ids, syai_rows, tep_ids, tep_selze=False):
```

**Účel:** Konstruktor náhradní session.

**Vstupy:** Jen pojmenované: `active_ids` (aktivní uživatelé), `syai_rows` (dvojice uživatel a čas posledních dat), `tep_ids` (uživatelé, jejichž tep hlásí Syai), `tep_selze` (výchozí `False`).

**Výstup:** Instance s prázdným seznamem `tep_dotazy`.

**Postup:** Uloží hodnoty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-573d387afde882e3"></a>
### `_TepDb.execute`

**ID:** `SYMBOL-573d387afde882e3` · **Druh:** metoda · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:57–72`

```python
async def execute(self, stmt, *_a, **_k):
```

**Účel:** Vrátí odpověď podle toho, na co se dotaz ptá.

**Vstupy:** `stmt`: dotaz; další argumenty se ignorují.

**Výstup:** `_Rows` s řádky.

**Postup:** Dotaz na `device_monitor_heartbeats` zapíše parametry do `tep_dotazy`; při `tep_selze` vyhodí `RuntimeError`, jinak vrátí `tep_ids`, pokud se ptá na `syai_app`. Dotaz na `glucose_readings` se `syai_app` vrátí `syai_rows`, dotaz na aktivní uživatele `active_ids`, vše ostatní prázdný výsledek.

**Vedlejší účinky:** Změna seznamu `tep_dotazy`.

**Chyby a meze:** Napodobené selhání tepu je `RuntimeError`.

**Volající a návaznosti:** Služba dohledu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-ce25aa67557f23f2"></a>
### `_TepDb.begin_nested`

**ID:** `SYMBOL-ce25aa67557f23f2` · **Druh:** metoda · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:74–79`

```python
def begin_nested(self):
```

**Účel:** Napodobí vnořenou transakci.

**Vstupy:** Bez parametrů.

**Výstup:** Instance prázdného asynchronního kontextu.

**Postup:** Vnořená funkce `_cm` s dekorátorem `@asynccontextmanager`, součást této karty, jen jednou předá řízení.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Služba dohledu při izolaci dotazů.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-a6c6d9ea1135b5fd"></a>
### `_registr_wearables_odpovi`

**ID:** `SYMBOL-a6c6d9ea1135b5fd` · **Druh:** funkce · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:83–89`

```python
def _registr_wearables_odpovi(monkeypatch):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixture: registr wearables odpoví, že Oura ani Garmin nemá nikdo připojené.

**Vstupy:** `monkeypatch`.

**Výstup:** Bez návratové hodnoty.

**Postup:** Vnořená asynchronní funkce `_owners`, součást této karty, vrací pro `oura` i `garmin` prázdnou množinu; fixture jí nahradí `platform_connected_users` v `services.wearable_source_registry`.

**Vedlejší účinky:** Dočasná náhrada funkce registru.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu (jménem parametru).

**Čas a životní cyklus:** Fixture platná pro jeden test; dekorátor `@pytest.fixture`.

<a id="symbol-0e542f26130b3ab6"></a>
### `_syai`

**ID:** `SYMBOL-0e542f26130b3ab6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:92–94`

```python
async def _syai(db):
```

**Účel:** Vrátí řádek Syai z karty `ingest-health`.

**Vstupy:** `db`: náhradní session.

**Výstup:** Slovník řádku zdroje `syai`.

**Postup:** Zavolá `ads.get_ingest_health(db)` a vybere zdroj s klíčem `syai`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez řádku Syai vyhodí `KeyError`.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-a140bdb1c0a8696f"></a>
### `test_syai_jen_s_tepem_bez_dat_je_porucha_ne_nikdo_2026_10_28`

**ID:** `SYMBOL-a140bdb1c0a8696f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:97–105`

```python
async def test_syai_jen_s_tepem_bez_dat_je_porucha_ne_nikdo_2026_10_28(_registr_wearables_odpovi):
```

**Účel:** Hlídá, že telefon, jehož tep hlásí Syai, ale data neposílá, se na kartě počítá jako připojený se zastaralými daty, ne jako „nikdo ho nemá“.

**Vstupy:** Fixture `_registr_wearables_odpovi`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Dva aktivní uživatelé, žádná data Syai, tep jednoho hlásí Syai. Stav nesmí být `STATE_NOT_CONFIGURED`, `connected_users` musí být 1 a `pipeline_state` `stale`; některý dotaz na tep musí mít parametr `syai_app`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Komentář zmiňuje i okno 90 dní, test ale ověřuje jen parametr zdroje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-3d4dc84ca93c5ca5"></a>
### `test_syai_tep_a_data_se_nesecitaji_dvakrat_2026_10_28`

**ID:** `SYMBOL-3d4dc84ca93c5ca5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:108–113`

```python
async def test_syai_tep_a_data_se_nesecitaji_dvakrat_2026_10_28(_registr_wearables_odpovi):
```

**Účel:** Hlídá, že uživatel s daty i tepem se na kartě nezapočítá dvakrát.

**Vstupy:** Fixture `_registr_wearables_odpovi`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Uživatel 1 má čerstvá data Syai, tep hlásí Syai u uživatelů 1 a 2. `connected_users` musí být 2 a `fresh_users` 1.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-693cae9873c664c4"></a>
### `test_syai_bez_tepu_i_dat_zustava_nikdo_nema_2026_10_28`

**ID:** `SYMBOL-693cae9873c664c4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:116–121`

```python
async def test_syai_bez_tepu_i_dat_zustava_nikdo_nema_2026_10_28(_registr_wearables_odpovi):
```

**Účel:** Regrese: bez tepu i bez dat zůstává Syai „nenastaveno“.

**Vstupy:** Fixture `_registr_wearables_odpovi`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Žádná data ani tep; stav musí být `STATE_NOT_CONFIGURED` a `connected_users` 0.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-6b19fbf29de66bb5"></a>
### `test_selhani_dotazu_na_tep_kartu_neshodi_2026_10_28`

**ID:** `SYMBOL-6b19fbf29de66bb5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:124–130`

```python
async def test_selhani_dotazu_na_tep_kartu_neshodi_2026_10_28(_registr_wearables_odpovi):
```

**Účel:** Hlídá, že selhání dotazu na tep kartu neshodí: počet se vezme jen z dat jako dřív.

**Vstupy:** Fixture `_registr_wearables_odpovi`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Dotaz na tep vyhodí výjimku, uživatel 1 má čerstvá data. `connected_users` musí být 1 a `pipeline_state` `ok`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-bab0ced1371a67c5"></a>
### `test_tep_se_cte_jen_pro_zdroje_jen_telefon_2026_10_28`

**ID:** `SYMBOL-bab0ced1371a67c5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_dohled_syai_tep_na_karte_2026_10_28.py:133–138`

```python
async def test_tep_se_cte_jen_pro_zdroje_jen_telefon_2026_10_28(_registr_wearables_odpovi):
```

**Účel:** Hlídá, že tep telefonu se čte jen pro zdroje, které zapisuje jen telefon (Dexcom a Libre mají tabulku připojení).

**Vstupy:** Fixture `_registr_wearables_odpovi`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Po `ads.get_ingest_health` musí být zaznamenán právě jeden dotaz na tep a množina klíčů `_PHONE_ONLY_HEARTBEAT_SOURCES` se musí rovnat `_CGM_PHONE_ONLY_KEYS`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

## Soubor `backend/tests/test_version_info_moduly_2026_10_27.py`

Soubor má 155 řádků (SHA-256 obsahu v LF `35feff4ae2497a94a7d223181a5fe5c991003e3d6e92dace8d1b8cf3bc8d4334`). Přidal ho commit `f0a5d2ea7` (26. 10. 2026), později ho upravily commity `41e37c7bf` (27. 10. 2026) a `9c3f65a31` (28. 10. 2026). Hlídá veřejný endpoint `GET /api/v1/version-info`: dosavadní pole vynucené aktualizace beze změny, nová pole `api_contract_version` a `modules` (jen logické hodnoty), žádnou verzi backendu, adresu ani tajemství, moduly podle nastavení serveru a selhání výpočtu modulů bez pádu vynucené aktualizace. Konstanty modulu: `STARA_POLE` (čtyři dosavadní pole) a `MODULY` (14 jmen modulů; komentáře u `cgm_syai`, `crash_report_email` a `household_invites` uvádějí, které testy je přidaly). Definic: 10, z toho 9 testů; testy celkem: 12 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-e198bad823e89249"></a>
### `_zavolej`

**ID:** `SYMBOL-e198bad823e89249` · **Druh:** funkce · **Zdroj:** `backend/tests/test_version_info_moduly_2026_10_27.py:42–43`

```python
def _zavolej() -> dict:
```

**Účel:** Zavolá funkci veřejného endpointu `version-info` a vrátí tělo odpovědi.

**Vstupy:** Bez parametrů.

**Výstup:** Slovník těla.

**Postup:** Přes `asyncio.run` zavolá `vi.version_info()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu kromě posledního.

**Čas a životní cyklus:** Synchronní, vlastní smyčka.

<a id="symbol-98c710dd956a2f64"></a>
### `test_stara_pole_beze_zmeny_2026_10_27`

**ID:** `SYMBOL-98c710dd956a2f64` · **Druh:** funkce · **Zdroj:** `backend/tests/test_version_info_moduly_2026_10_27.py:46–55`

```python
def test_stara_pole_beze_zmeny_2026_10_27(monkeypatch):
```

**Účel:** Hlídá, že dosavadní pole vynucené aktualizace se vracejí beze změny, aby je starší aplikace četly dál.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví v `settings` nejnižší podporovanou a nejnovější verzi aplikace a prázdnou adresu i zprávu aktualizace. Tělo musí vrátit tytéž hodnoty v polích `min_supported_version`, `latest_version`, `update_url` a `message`.

**Vedlejší účinky:** Dočasná změna nastavení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-5eca081394974e85"></a>
### `test_kontrakt_a_moduly_jsou_v_odpovedi_2026_10_27`

**ID:** `SYMBOL-5eca081394974e85` · **Druh:** funkce · **Zdroj:** `backend/tests/test_version_info_moduly_2026_10_27.py:58–64`

```python
def test_kontrakt_a_moduly_jsou_v_odpovedi_2026_10_27():
```

**Účel:** Hlídá verzi kontraktu API a úplný seznam modulů v odpovědi.

**Vstupy:** Bez parametrů; konstanty `STARA_POLE` a `MODULY` (14 jmen modulů).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `api_contract_version` musí být celé číslo 1, klíče `modules` přesně `MODULY` a všechny hodnoty typu `bool`. Tělo nesmí mít jiné klíče než `STARA_POLE`, `api_contract_version` a `modules`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-fbd2d4e35fa0e9ba"></a>
### `test_verejny_endpoint_neprozradi_verzi_ani_tajemstvi_2026_10_27`

**ID:** `SYMBOL-fbd2d4e35fa0e9ba` · **Druh:** funkce · **Zdroj:** `backend/tests/test_version_info_moduly_2026_10_27.py:67–76`

```python
def test_verejny_endpoint_neprozradi_verzi_ani_tajemstvi_2026_10_27():
```

**Účel:** Hlídá, že veřejný endpoint neprozradí přesnou verzi backendu, adresu ani e-mail.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Tělo nesmí mít `server_version`. Text JSON modulů a nových polí nesmí obsahovat `BACKEND_VERSION` z `build_info`, znak zavináče ani „http“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a1463c39204c2a20"></a>
### `test_registrace_podle_serveru_2026_10_27`

**ID:** `SYMBOL-a1463c39204c2a20` · **Druh:** funkce · **Zdroj:** `backend/tests/test_version_info_moduly_2026_10_27.py:88–93`

```python
def test_registrace_podle_serveru_2026_10_27(monkeypatch, verejna, studie, registrace, jen_kod):
```

**Dekorátory:** `@pytest.mark.parametrize('verejna, studie, registrace, jen_kod', [4 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že moduly `registration` a `registration_invite_only` odpovídají nastavení veřejné registrace a studijního režimu.

**Vstupy:** Fixture `monkeypatch`; parametrizace `verejna`, `studie`, `registrace`, `jen_kod` (čtyři případy): obojí vypnuto (komentář: dnešní produkce, registrace zavřená), jen veřejná registrace, jen studijní režim (komentář: jen se zvacím kódem) a obojí zapnuto.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `enable_registration` a `study_mode`. Modul `registration` musí odpovídat očekávané možnosti registrace a `registration_invite_only` tomu, zda jde jen se zvacím kódem.

**Vedlejší účinky:** Dočasná změna nastavení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-dd0d5458dfffdc68"></a>
### `test_moduly_odpovidaji_nastaveni_2026_10_27`

**ID:** `SYMBOL-dd0d5458dfffdc68` · **Druh:** funkce · **Zdroj:** `backend/tests/test_version_info_moduly_2026_10_27.py:96–109`

```python
def test_moduly_odpovidaji_nastaveni_2026_10_27(monkeypatch):
```

**Účel:** Hlídá, že moduly darování, dat pro ciferník, exportu, fotek, Oury a Garminu odpovídají nastavení.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zapne darování a nahrávání fotek, vypne data pro ciferník a export, nastaví ID klienta Oura bez secretu. Moduly `donation` a `photo_upload` musí být `True`, `garmin_cifernik_data` a `export` `False`, `oura` `False` (komentář: bez secretu OAuth Oura nejde) a `garmin_ciq` `True`.

**Vedlejší účinky:** Dočasná změna nastavení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-358eef942d261d48"></a>
### `test_serverove_pollery_cgm_podle_klice_2026_10_27`

**ID:** `SYMBOL-358eef942d261d48` · **Druh:** funkce · **Zdroj:** `backend/tests/test_version_info_moduly_2026_10_27.py:112–119`

```python
def test_serverove_pollery_cgm_podle_klice_2026_10_27(monkeypatch):
```

**Účel:** Hlídá, že serverové stahování Dexcomu a Libre se hlásí jen s nastaveným šifrovacím klíčem přihlašovacích údajů.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** S prázdným `credentials_encryption_key` i `garmin_encryption_key` musí být `dexcom_server_poll` i `libre_server_poll` `False`. Po nastavení vymyšleného klíče délky 44 znaků do `credentials_encryption_key` musí být oba `True`.

**Vedlejší účinky:** Dočasná změna nastavení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bdfabb5c79f92ab9"></a>
### `test_reset_hesla_emailem_podle_smtp_2026_10_27`

**ID:** `SYMBOL-bdfabb5c79f92ab9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_version_info_moduly_2026_10_27.py:122–135`

```python
def test_reset_hesla_emailem_podle_smtp_2026_10_27(monkeypatch):
```

**Účel:** Hlídá, že modul resetu hesla e-mailem se hlásí jen s úplným nastavením SMTP včetně hostitele.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V modulu `routers.password_reset` vyprázdní uživatele a heslo SMTP: modul musí být `False`. S vymyšleným uživatelem a heslem, ale prázdným `SMTP_HOST` musí být dál `False` (komentář: výchozí server už není); s vymyšleným hostitelem v doméně `example` musí být `True`.

**Vedlejší účinky:** Dočasná změna hodnot modulu routeru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3e20debe40147a86"></a>
### `test_selhani_modulu_neshodi_force_update_2026_10_27`

**ID:** `SYMBOL-3e20debe40147a86` · **Druh:** funkce · **Zdroj:** `backend/tests/test_version_info_moduly_2026_10_27.py:138–147`

```python
def test_selhani_modulu_neshodi_force_update_2026_10_27(monkeypatch):
```

**Účel:** Hlídá, že selhání výpočtu modulů neshodí vynucenou aktualizaci: tělo jen nemá `modules`.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vnořená funkce `_boom`, součást této karty, vyhodí `RuntimeError`; test jí nahradí `vi.server_modules`. Tělo nesmí mít `modules`, musí mít všechna `STARA_POLE` a `api_contract_version` 1.

**Vedlejší účinky:** Dočasná náhrada funkce.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-7d48839426f3fc21"></a>
### `test_endpoint_bez_prihlaseni_vraci_moduly_2026_10_27`

**ID:** `SYMBOL-7d48839426f3fc21` · **Druh:** funkce · **Zdroj:** `backend/tests/test_version_info_moduly_2026_10_27.py:150–155`

```python
async def test_endpoint_bez_prihlaseni_vraci_moduly_2026_10_27(client):
```

**Účel:** Hlídá, že `GET /api/v1/version-info` odpoví bez přihlášení i s moduly.

**Vstupy:** Fixture `client` ze společného conftestu.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Odpověď musí mít stav 200, pole `min_supported_version` a klíče `modules` přesně `MODULY`.

**Vedlejší účinky:** Požadavek na testovací aplikaci.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

## Soubor `backend/tests/test_version_info_cgm_syai_2026_10_28.py`

Soubor má 39 řádků (SHA-256 obsahu v LF `765de33719b7d9e15c4047dc3e290b6110a10e1198b976a9c8dadd7c9cb68e88`). Přidal ho commit `41e37c7bf` (27. 10. 2026). Hlídá modul `cgm_syai` v odpovědi `version-info`. Podle docstringu se aplikace podle něj pozná, že posílat Syai na server má smysl; starší server pole nepošle a aplikace pak ví „nevíme“, ne „vypnuto“. Modul nemá konstanty. Definic: 3, z toho 3 testy; testy celkem: 3 případy.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-f4b5f27fa94266fc"></a>
### `test_moduly_hlasi_ze_server_zna_syai_2026_10_28`

**ID:** `SYMBOL-f4b5f27fa94266fc` · **Druh:** funkce · **Zdroj:** `backend/tests/test_version_info_cgm_syai_2026_10_28.py:21–23`

```python
def test_moduly_hlasi_ze_server_zna_syai_2026_10_28():
```

**Účel:** Hlídá, že `server_modules()` hlásí modul `cgm_syai` jako `True`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Volá `vi.server_modules()` a čte klíč `cgm_syai`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-25acbb420c7225b4"></a>
### `test_cgm_syai_je_v_odpovedi_endpointu_jen_jako_bool_2026_10_28`

**ID:** `SYMBOL-25acbb420c7225b4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_version_info_cgm_syai_2026_10_28.py:26–29`

```python
def test_cgm_syai_je_v_odpovedi_endpointu_jen_jako_bool_2026_10_28():
```

**Účel:** Hlídá, že odpověď `version-info` nese `cgm_syai` jen jako logickou hodnotu `True`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přes `asyncio.run` zavolá `vi.version_info()`; `modules["cgm_syai"]` musí být `True` a typu `bool`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-317aa016c4b75f1c"></a>
### `test_cgm_syai_odpovida_schematu_prijmu_2026_10_28`

**ID:** `SYMBOL-317aa016c4b75f1c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_version_info_cgm_syai_2026_10_28.py:32–39`

```python
def test_cgm_syai_odpovida_schematu_prijmu_2026_10_28():
```

**Účel:** Hlídá, že `cgm_syai` je `True` jen proto, že schéma příjmu zdroj `syai_app` opravdu bere.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `syai_app` musí být mezi hodnotami `GlucoseSourceLiteral` ze `schemas.glucose` a `server_modules()["cgm_syai"]` musí být `True`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py`

Soubor má 278 řádků (SHA-256 obsahu v LF `745423e2b1194bd7eb5fbf87a8906e6d51eabd64244cc381cc119e09a61c20d3`). Přidal ho commit `70cd8162e` (10. 11. 2026); commit `cc3e111d3` (20. 11. 2026, backend 1.56.3) přidal pět testů E2 pro tag vydání sestavy `sestava-X.Y.Z` (dřívější karty mají v revizi `fef5eabe5` stejná těla). Hlídá kontrolu nové verze serveru na veřejném GitHubu: jediný požadavek GET na pevnou adresu API s obecným User-Agentem, tichý stav při neúspěchu, nejvýš jeden pokus za 24 hodin, repozitář jen ve tvaru vlastník/repo, porovnání verzí, nic o nové verzi ve veřejném `version-info`, `GET /api/v1/app/server-update` jen za přihlášením, stav v bloku backendu stránky Systém dohledu a žádný požadavek, který by testovací prostředí vyvolalo samo. Skutečná síť se nepoužije: klient HTTP dostane paměťový transport `httpx.MockTransport`. Před importy modul nastaví testovací proměnné prostředí pro databázi, klíč JWT a prostředí (hodnoty se zde neuvádějí); konstanta `_PuvodniKlient` drží původní třídu klienta. Docstring cituje souhlas majitele z 10. 11. 2026 s tím, že server se může dívat na veřejný repozitář. Definic: 15, z toho 12 testů; testy celkem: 21 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-bf3aaae858ef402d"></a>
### `_cisty_stav`

**ID:** `SYMBOL-bf3aaae858ef402d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:40–45`

```python
def _cisty_stav(monkeypatch):
```

**Dekorátory:** `@pytest.fixture(autouse=True)`

**Účel:** Automatická fixture: každý test začne s čistým stavem kontroly nové verze a se zapnutou kontrolou.

**Vstupy:** `monkeypatch`.

**Výstup:** Generátor fixture (předá řízení testu).

**Postup:** Zavolá `ucs._reset_for_tests()`, zapne `settings.update_check_enabled` a nastaví `update_check_repo` na repozitář ve tvaru vlastník/repo. Po testu stav znovu vynuluje.

**Vedlejší účinky:** Dočasná změna nastavení; vynulování stavu služby před testem i po něm.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pytest u každého testu modulu (`autouse=True`).

**Čas a životní cyklus:** Fixture platná pro jeden test.

<a id="symbol-ddd9435c880d285d"></a>
### `_podvrhni`

**ID:** `SYMBOL-ddd9435c880d285d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:48–62`

```python
def _podvrhni(monkeypatch, obsluha):
```

**Účel:** Podstrčí každému `httpx.AsyncClient` v kontrole paměťový transport a vrátí seznam přijatých požadavků.

**Vstupy:** `monkeypatch`; `obsluha`: funkce požadavek → odpověď.

**Výstup:** Seznam `prijato` (plní se při každém požadavku).

**Postup:** Vnořená funkce `_zaznamenej` a vnořená třída `_Klient` s konstruktorem jsou součástí této karty. `_zaznamenej` požadavek zapíše a vrátí odpověď `obsluha`. `_Klient` dědí z původního `httpx.AsyncClient` (konstanta modulu `_PuvodniKlient`) a v konstruktoru vždy nastaví `transport` na `httpx.MockTransport(_zaznamenej)`. Funkce jím nahradí `httpx.AsyncClient`.

**Vedlejší účinky:** Dočasná náhrada třídy klienta HTTP v celém procesu.

**Chyby a meze:** Žádná síť; skutečný požadavek ven tím nevznikne.

**Volající a návaznosti:** Testy A až D a G.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-23370fba45fcaa4f"></a>
### `_vydani`

**ID:** `SYMBOL-23370fba45fcaa4f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:65–73`

```python
def _vydani(tag="v1.99.0", **navic):
```

**Účel:** Vrátí obsluhu, která odpoví jako API GitHubu se zadaným vydáním.

**Vstupy:** `tag`: značka vydání, výchozí `v1.99.0`; `**navic`: pole, která přepíší výchozí.

**Výstup:** Anonymní funkce požadavek → odpověď 200 s JSON.

**Postup:** Výchozí data: `tag_name`, `html_url` (odkaz na stránku vydání v repozitáři projektu), `draft` a `prerelease` rovné `False`; doplní je `navic`. Anonymní funkce je součástí této karty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy A, C, D a G.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-13f6df2efd5f249d"></a>
### `test_a_jeden_get_na_pevnou_adresu_s_obecnym_ua`

**ID:** `SYMBOL-13f6df2efd5f249d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:77–93`

```python
async def test_a_jeden_get_na_pevnou_adresu_s_obecnym_ua(monkeypatch):
```

**Účel:** Hlídá, že kontrola pošle jen jeden požadavek GET na pevnou adresu API posledního vydání s obecným User-Agentem a bez dat instalace.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Po `ucs.refresh_now()` musí být přijat právě jeden požadavek: metoda GET, adresa API posledního vydání nastaveného repozitáře na GitHubu, User-Agent „GlucoBite-update-check“ bez verze backendu a bez číslic, bez hlavičky `authorization` a s prázdným tělem. Stav musí být `ok`, poslední vydání `v1.99.0`, `newer_available` `True` a odkaz na vydání musí vést do repozitáře projektu.

**Vedlejší účinky:** Viz `_podvrhni`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-2f15841c4b709fdb"></a>
### `test_a_cizi_odkaz_vydani_se_neprevezme`

**ID:** `SYMBOL-2f15841c4b709fdb` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:96–100`

```python
async def test_a_cizi_odkaz_vydani_se_neprevezme(monkeypatch):
```

**Účel:** Hlídá, že odkaz na vydání mimo repozitář projektu se do stavu nepřevezme.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Odpověď nese `html_url` na vymyšlené cizí doméně v doméně `example`. Stav musí být `ok` a `release_url` `None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-0cf5aefff1b4d852"></a>
### `test_b_neuspech_je_ticho`

**ID:** `SYMBOL-0cf5aefff1b4d852` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:111–116`

```python
async def test_b_neuspech_je_ticho(monkeypatch, odpoved):
```

**Dekorátory:** `@pytest.mark.parametrize('odpoved', [5 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že neúspěšná nebo nepoužitelná odpověď vede k tichému stavu `unavailable` bez výjimky.

**Vstupy:** Fixture `monkeypatch`; parametrizace `odpoved` (pět případů, každý anonymní funkcí v dekorátoru): 404, 403 s překročeným limitem API, 200 s HTML, 200 se značkou „nightly“ a 200 s předběžným vydáním.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Po `refresh_now()` musí být stav `unavailable` a `latest_release` i `newer_available` `None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-40329ec6333de4ab"></a>
### `test_b_sitova_chyba_je_ticho`

**ID:** `SYMBOL-40329ec6333de4ab` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:119–125`

```python
async def test_b_sitova_chyba_je_ticho(monkeypatch):
```

**Účel:** Hlídá, že síťová chyba vede k tichému stavu `unavailable`.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vnořená funkce `_spadni`, součást této karty, vyhodí `httpx.ConnectError`. Po `refresh_now()` musí být stav `unavailable`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-61aebe9ac43e2378"></a>
### `test_c_nejvys_jednou_za_den`

**ID:** `SYMBOL-61aebe9ac43e2378` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:129–140`

```python
async def test_c_nejvys_jednou_za_den(monkeypatch):
```

**Účel:** Hlídá, že kontrola proběhne nejvýš jednou za 24 hodin, i po neúspěchu.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Obsluha (anonymní funkce, součást karty) vrací 404. Třikrát zavolá `ucs.maybe_refresh(i_v_testech=True)` a počká na úlohu: musí být jen jeden požadavek. Pak posune `_last_attempt` o `INTERVAL` a sekundu zpět a po dalším volání musí být požadavky dva.

**Vedlejší účinky:** Dočasná změna času posledního pokusu ve službě.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-f45f21f72222fab9"></a>
### `test_c_vypnuto_nic_neposle`

**ID:** `SYMBOL-f45f21f72222fab9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:143–150`

```python
async def test_c_vypnuto_nic_neposle(monkeypatch):
```

**Účel:** Hlídá, že vypnutá kontrola nepošle ani jeden požadavek a stav hlásí vypnuto.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vypne `settings.update_check_enabled`, zavolá `maybe_refresh(i_v_testech=True)` a jednou předá řízení smyčce. Seznam požadavků musí být prázdný; `get_state()` musí vrátit `enabled` `False` a stav `disabled`.

**Vedlejší účinky:** Dočasná změna nastavení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-bb1109622fbc8b8a"></a>
### `test_d_repo_jen_vlastnik_lomeno_repo`

**ID:** `SYMBOL-bb1109622fbc8b8a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:157–162`

```python
async def test_d_repo_jen_vlastnik_lomeno_repo(monkeypatch, repo):
```

**Dekorátory:** `@pytest.mark.parametrize('repo', [6 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že repozitář jiného tvaru než vlastník/repo se odmítne bez požadavku.

**Vstupy:** Fixture `monkeypatch`; parametrizace `repo` (šest případů): cesta s návratem o složku výš, celá adresa s `https`, tři části, prázdný text, mezera ve jménu a cesta k systémové složce.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `update_check_repo` a zavolá `refresh_now()`. Nesmí odejít žádný požadavek a stav musí být `invalid_repo`.

**Vedlejší účinky:** Dočasná změna nastavení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-d0750d54f81d91bb"></a>
### `test_e_porovnani`

**ID:** `SYMBOL-d0750d54f81d91bb` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:166–173`

```python
def test_e_porovnani():
```

**Účel:** Hlídá porovnání verzí: semver se semverem, vlak s vlakem a různé schéma jako „nelze porovnat“.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `ucs.newer_available` musí vrátit `True` pro vyšší semver, `False` pro stejnou a pro číselně nižší verzi (`v1.9.0` proti `1.55.0`), `True` pro novější vlak `v2027.02.1` proti `v2027.01.3`, `None` pro vlak proti semveru backendu (komentář: jinak falešné „vyšla nová“) a `None` pro nesmyslnou značku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2e781f3335fd9921"></a>
### `test_e2_sestava_tag_projde_parserem`

**ID:** `SYMBOL-2e781f3335fd9921` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:177–181`

```python
def test_e2_sestava_tag_projde_parserem():
```

**Účel:** Hlídá, že `parse_tag` přijme tag vydání sestavy a odmítne chybné tvary.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `ucs.parse_tag` musí vrátit `(1, 0, 0)` pro `sestava-1.0.0` a `(1, 10, 2)` pro `sestava-1.10.2`; pro `sestava-1.0`, `Sestava-1.0.0`, `sestava-v1.0.0` a `sestava-1.0.0-rc1` vrací None.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-66f229573808b720"></a>
### `test_e2_sestava_proti_sestave_semver`

**ID:** `SYMBOL-66f229573808b720` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:184–189`

```python
def test_e2_sestava_proti_sestave_semver():
```

**Účel:** Hlídá porovnání sestavy se sestavou podle čísel.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `ucs.newer_available` vrací `True` pro vyšší sestavu (včetně 1.10.0 proti 1.9.0 a 2.0.0 proti 1.99.99) a `False` pro stejnou nebo nižší.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a1a5e3227a954f47"></a>
### `test_e2_sestava_nikdy_s_backend_version`

**ID:** `SYMBOL-a1a5e3227a954f47` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:192–201`

```python
def test_e2_sestava_nikdy_s_backend_version():
```

**Účel:** Hlídá, že sestava se nikdy neporovnává se semverem ani s vlakem.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Sestava proti `1.56.3` i `1.0.0` dá None, stejně semver `v1.57.0` a vlak `v2027.01.1` proti sestavě; nečitelný vlastní tag (`sestava-1.0`, `nesmysl`) také None.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4e271a486e494a49"></a>
### `test_e2_own_release_prazdny_tag_sestava_nelze_porovnat`

**ID:** `SYMBOL-4e271a486e494a49` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:204–211`

```python
def test_e2_own_release_prazdny_tag_sestava_nelze_porovnat(monkeypatch):
```

**Účel:** Hlídá porovnání s vlastním `RELEASE_TAG`.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přes `monkeypatch` nastaví `RELEASE_TAG`: prázdný dá pro sestavu None; `sestava-1.0.0` dá `True` pro 1.0.1 a `False` pro 1.0.0; nečitelný `sestava-x` dá None.

**Vedlejší účinky:** Náhrada konstanty jen po dobu testu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-37e2e2d8dd97c4a3"></a>
### `test_e2_release_sestava_neni_nelze_overit`

**ID:** `SYMBOL-37e2e2d8dd97c4a3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:214–219`

```python
async def test_e2_release_sestava_neni_nelze_overit(monkeypatch):
```

**Účel:** Hlídá, že vydání s tagem sestavy projde načtením a stav je `ok`.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Podvrhne odpověď GitHubu s vydáním `sestava-1.0.0`, zavolá `refresh_now` a `get_state`: stav musí být `ok` a `latest_release` `sestava-1.0.0` (dřív `_fetch_latest` tag sestavy zahodil jako `tag_format`).

**Vedlejší účinky:** Náhrady jen po dobu testu; síť se nepoužije (paměťový transport).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-c77334a1a1840af6"></a>
### `test_g_testovaci_prostredi_samo_na_sit_nesaha`

**ID:** `SYMBOL-c77334a1a1840af6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:223–229`

```python
async def test_g_testovaci_prostredi_samo_na_sit_nesaha(monkeypatch):
```

**Účel:** Hlídá, že v testovacím prostředí kontrola sama na síť nesahá.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `settings.environment` na `test`, zavolá `get_state()` a `maybe_refresh()` bez testovacího přepínače a předá řízení smyčce. Žádný požadavek nesmí odejít a `ucs._task` musí být `None`.

**Vedlejší účinky:** Dočasná změna nastavení.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-c913f8ed4f9d0160"></a>
### `test_f_verejne_version_info_nic_neprozradi`

**ID:** `SYMBOL-c913f8ed4f9d0160` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:233–238`

```python
async def test_f_verejne_version_info_nic_neprozradi():
```

**Účel:** Hlídá, že veřejný `version-info` o nové verzi serveru nic neprozradí.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Tělo `version_info()` nesmí mít klíče `update_check`, `latest_release`, `newer_available` ani `server_update`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-944ddf30872bfacf"></a>
### `test_f_server_update_jen_za_prihlasenim`

**ID:** `SYMBOL-944ddf30872bfacf` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:241–252`

```python
async def test_f_server_update_jen_za_prihlasenim(client, auth_headers, monkeypatch):
```

**Účel:** Hlídá, že `GET /api/v1/app/server-update` odpoví jen přihlášenému a s pevnou sadou polí.

**Vstupy:** Fixture `client`, `auth_headers` ze společného conftestu a `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez přihlášení musí odpověď mít stav 401. Po nastavení stavu služby na `ok` a vydání `v1.99.0` musí přihlášený dostat 200, `enabled` `True`, toto vydání, `newer_available` `True` a právě klíče `enabled`, `status`, `latest_release`, `release_url` a `newer_available`.

**Vedlejší účinky:** Dočasná změna stavu služby; požadavky na testovací aplikaci.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-ef332284915c5c87"></a>
### `test_f_system_dohledu_ma_update_check`

**ID:** `SYMBOL-ef332284915c5c87` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p3_kontrola_nove_verze_2026_11_10.py:255–278`

```python
async def test_f_system_dohledu_ma_update_check(monkeypatch):
```

**Účel:** Hlídá, že stránka Systém dohledu má v bloku backendu stav kontroly nové verze a ten stav ji nezčervená.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vnořené asynchronní funkce `_db_state`, `_mig_state`, `_ingest` a `_storage` a anonymní funkce pro plánovače (součást této karty) vrací stav `ok` nebo prázdná data; test jimi nahradí soukromé funkce `admin_dashboard_service`. `ads.get_system(None)` musí v `data.backend.update_check` vrátit `enabled` `True` a stav `unknown`; celkový stav nesmí být `critical`.

**Vedlejší účinky:** Dočasné náhrady funkcí služby dohledu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

## Soubor `backend/tests/test_run9c_server_update_vsichni_2026_11_10.py`

Soubor má 89 řádků (SHA-256 obsahu v LF `55232b9560384f768aca1494de246675efaa8208b7aa213d622c5be7a7b04fa0`). Přidal ho commit `6dfedf4fc` (10. 11. 2026). Hlídá, že proužek „vyšla nová verze serveru“ vidí každý přihlášený člen domácnosti, nejen správce: `GET /api/v1/app/server-update` vrátí členovi stejnou odpověď jako správci a bez přihlášení dál 401. Testy pracují s testovací aplikací a databází společného conftestu. Konstanta modulu: `_PW` (testovací heslo, zde se neuvádí). Definic: 8, z toho 3 testy; testy celkem: 3 případy.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-0963858df120d34e"></a>
### `_stav`

**ID:** `SYMBOL-0963858df120d34e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run9c_server_update_vsichni_2026_11_10.py:29–38`

```python
def _stav(monkeypatch):
```

**Dekorátory:** `@pytest.fixture(autouse=True)`

**Účel:** Automatická fixture: čistý stav kontroly verze s nalezeným novějším vydáním a prázdný omezovač požadavků.

**Vstupy:** `monkeypatch`.

**Výstup:** Generátor fixture.

**Postup:** Importuje `middleware.rate_limit`, vynuluje stav služby a vyprázdní `rate_limit._buckets`; nastaví stav `ok` a vydání `v1.99.0`. Po testu stav i omezovač znovu vyčistí.

**Vedlejší účinky:** Dočasná změna stavu služby a omezovače požadavků procesu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pytest u každého testu modulu (`autouse=True`).

**Čas a životní cyklus:** Fixture platná pro jeden test.

<a id="symbol-f0ea1375b9421362"></a>
### `_ucet`

**ID:** `SYMBOL-f0ea1375b9421362` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run9c_server_update_vsichni_2026_11_10.py:41–48`

```python
async def _ucet(db, jmeno: str, admin: bool) -> User:
```

**Účel:** Založí aktivní účet v testovací databázi.

**Vstupy:** `db`; `jmeno`: uživatelské jméno; `admin`: zda je správce.

**Výstup:** Uložený objekt `User`.

**Postup:** Vytvoří `User` s e-mailem z jména a vymyšlené místní domény, zahešovaným testovacím heslem z konstanty modulu `_PW`, `is_active` `True` a zadaným `is_admin`; přidá ho a zavolá `flush`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Fixture `spravce` a `clen`.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-5f9acbfcf08651a2"></a>
### `_login`

**ID:** `SYMBOL-5f9acbfcf08651a2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run9c_server_update_vsichni_2026_11_10.py:51–54`

```python
async def _login(client, email: str) -> dict:
```

**Účel:** Přihlásí účet a vrátí hlavičku s tokenem.

**Vstupy:** `client`; `email`.

**Výstup:** Slovník s hlavičkou `Authorization` typu Bearer.

**Postup:** Pošle `POST /api/v1/auth/login` s e-mailem a testovacím heslem; stav musí být 200, jinak assert selže s textem odpovědi.

**Vedlejší účinky:** Požadavek na testovací aplikaci.

**Chyby a meze:** Neúspěšné přihlášení shodí test.

**Volající a návaznosti:** `test_clen_domacnosti_vidi_totez_co_spravce`.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-ec797c943a81b69b"></a>
### `spravce`

**ID:** `SYMBOL-ec797c943a81b69b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run9c_server_update_vsichni_2026_11_10.py:58–59`

```python
async def spravce(db) -> User:
```

**Dekorátory:** `@pytest_asyncio.fixture`

**Účel:** Fixture: účet správce domácnosti.

**Vstupy:** `db`.

**Výstup:** Objekt `User` s `is_admin` `True`.

**Postup:** Zavolá `_ucet` se jménem správce a `admin=True`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy jménem parametru.

**Čas a životní cyklus:** Asynchronní fixture (`@pytest_asyncio.fixture`).

<a id="symbol-688e21e4ce42990c"></a>
### `clen`

**ID:** `SYMBOL-688e21e4ce42990c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run9c_server_update_vsichni_2026_11_10.py:63–64`

```python
async def clen(db) -> User:
```

**Dekorátory:** `@pytest_asyncio.fixture`

**Účel:** Fixture: účet člena domácnosti bez práv správce.

**Vstupy:** `db`.

**Výstup:** Objekt `User` s `is_admin` `False`.

**Postup:** Zavolá `_ucet` se jménem člena a `admin=False`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy jménem parametru.

**Čas a životní cyklus:** Asynchronní fixture (`@pytest_asyncio.fixture`).

<a id="symbol-a7347c9688bf78ca"></a>
### `test_clen_domacnosti_vidi_totez_co_spravce`

**ID:** `SYMBOL-a7347c9688bf78ca` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run9c_server_update_vsichni_2026_11_10.py:67–75`

```python
async def test_clen_domacnosti_vidi_totez_co_spravce(client, spravce, clen):
```

**Účel:** Hlídá, že člen domácnosti dostane o nové verzi serveru stejnou odpověď jako správce.

**Vstupy:** Fixture `client`, `spravce` a `clen`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Oba se přihlásí přes `_login` a zavolají `GET /api/v1/app/server-update`. Obě odpovědi musí mít stav 200 a shodný JSON s `newer_available` `True` a vydáním `v1.99.0`. Docstring cituje rozhodnutí majitele z 10. 11. 2026, že proužek má vidět každý.

**Vedlejší účinky:** Požadavky na testovací aplikaci a databázi.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-3fd0a223cca9983b"></a>
### `test_bez_prihlaseni_dal_401`

**ID:** `SYMBOL-3fd0a223cca9983b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run9c_server_update_vsichni_2026_11_10.py:78–80`

```python
async def test_bez_prihlaseni_dal_401(client):
```

**Účel:** Hlídá, že bez přihlášení endpoint dál vrací 401.

**Vstupy:** Fixture `client`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `GET /api/v1/app/server-update` bez hlavičky musí vrátit stav 401.

**Vedlejší účinky:** Požadavek na testovací aplikaci.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-c1f13cc9e5696f93"></a>
### `test_endpoint_nevyzaduje_spravce`

**ID:** `SYMBOL-c1f13cc9e5696f93` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run9c_server_update_vsichni_2026_11_10.py:83–89`

```python
def test_endpoint_nevyzaduje_spravce():
```

**Účel:** Hlídá, že funkce endpointu nekontroluje roli správce.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přečte zdroj funkce `server_update` z `routers.server_update` přes `inspect.getsource` a hledá text `is_admin`, `get_current_admin` a `require_admin`; žádný tam nesmí být.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Textová kontrola zdroje jedné funkce; závislosti jiných modulů neprochází. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
