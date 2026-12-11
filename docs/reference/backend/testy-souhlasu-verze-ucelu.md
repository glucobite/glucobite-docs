# Testy verzí souhlasu po jednotlivých účelech

Celý zdroj `backend/tests/test_souhlas_verze_ucelu_2026_09_2x.py` má 11 dřívějších raw identit, z toho šest test_ funkcí a pět fixtures/helperů. Zde dostávají první individuální významy. **Všechny scénáře jsou NEPROVEDENÉ.** [Technický výklad](../../technika/souhlasy-cyklus-a-verze.md) · [Doplňková pole](../mobile/souhlasy-cyklus-pole.md).

- [_reset_rate_limit](#symbol-38b864452b1e728a)
- [uzivatel](#symbol-16aea3d30c092b59)
- [_login](#symbol-2827274b7c949333)
- [katalog_ucel_6](#symbol-9288189f613ba3c1)
- [_radek](#symbol-dded0930dd975f22)
- [test_texts_nese_verzi_ucelu_i_globalni](#symbol-77bc275d59cc5b09)
- [test_texts_bez_verzi_ucelu_vsechny_dedi_globalni](#symbol-e74c9594e8ed16f7)
- [test_grant_verze_ucelu_6_projde_a_ulozi_6](#symbol-3115f83fa8c387c6)
- [test_grant_stara_globalni_5_pri_ucelu_6_se_neulozi](#symbol-eb9b111008460299)
- [test_stara_apk_globalni_verze_projde_jako_dnes](#symbol-f60e050ab1b791cc)
- [test_grant_bez_verze_projde_a_ulozi_aktivni](#symbol-9689f1921abc8253)

<a id="symbol-38b864452b1e728a"></a>

### `_reset_rate_limit`

**ID:** `SYMBOL-38b864452b1e728a` · **Zdroj:** `backend/tests/test_souhlas_verze_ucelu_2026_09_2x.py:41–46` · **Současný běh:** NEPROVEDENO.

```python
def _reset_rate_limit():
```

**Účel:** Vyčistí paměť limiteru před a po jednom testu.

**Postup a rozhodování:** Autouse generatorová fixture vyprázdní rate_limit._buckets, yield předá řízení a po návratu vyprázdní znovu.

**Chyby a meze:** Při běhu mění procesový limiter. Nejde o test zapnutých produkčních limitů a nezajišťuje úklid při ukončení procesu.

**Vstupy a předpoklady:** Čistý prototyp: `def _reset_rate_limit():`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** Yield předá řízení testu; po pokračování implicitní None.

**Vedlejší účinky:** Při běhu dvě změny procesového dict limiteru. Zde nebylo nic z toho vykonáno.

**Volající a návaznosti:** Fixture či interní pomocník tohoto modulu: autouse pro jeho testy.

**Životní cyklus:** NOT_EXECUTED. Platí pro zdrojový snímek a uvedené fixture prostředí; staré výsledky jiné verze nejsou nový běh.

SHA-256 celého zdroje: `42ad7a56b78bd4e41fccb0d72a74a2057b56112bbab8a5401386481a1875c05f`.

SHA-256 přesného segmentu: `37a08f6cfc866b8462c55f95bb43780e3141b529f308919a14ed6fd20f154756`.

<a id="symbol-16aea3d30c092b59"></a>

### `uzivatel`

**ID:** `SYMBOL-16aea3d30c092b59` · **Zdroj:** `backend/tests/test_souhlas_verze_ucelu_2026_09_2x.py:50–60` · **Současný běh:** NEPROVEDENO.

```python
async def uzivatel(db) -> User:
```

**Účel:** Vloží syntetického aktivního neadministrátorského uživatele do fixture DB.

**Postup a rozhodování:** Vytvoří User s testovým emailem/jménem a hashem pevného testového hesla; db.add a flush získají stav, potom vrátí uživatele.

**Chyby a meze:** Sama necommituje ani neprovádí skutečnou registraci. Heslo je syntetický testový literal; žádný skutečný účet zde nevznikl.

**Vstupy a předpoklady:** Čistý prototyp: `async def uzivatel(db) -> User:`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** Návratové výrazy ze zdroje: u.

**Vedlejší účinky:** Při běhu hash syntetického hesla, ORM add/flush fixture DB. Zde nebylo nic z toho vykonáno.

**Volající a návaznosti:** Fixture či interní pomocník tohoto modulu: grantové testy.

**Životní cyklus:** NOT_EXECUTED. Platí pro zdrojový snímek a uvedené fixture prostředí; staré výsledky jiné verze nejsou nový běh.

SHA-256 celého zdroje: `42ad7a56b78bd4e41fccb0d72a74a2057b56112bbab8a5401386481a1875c05f`.

SHA-256 přesného segmentu: `fe202802c327d28de53478ca6cb373102298b7c521e7473788aa3ff3ce0ad24d`.

<a id="symbol-2827274b7c949333"></a>

### `_login`

**ID:** `SYMBOL-2827274b7c949333` · **Zdroj:** `backend/tests/test_souhlas_verze_ucelu_2026_09_2x.py:63–68` · **Současný běh:** NEPROVEDENO.

```python
async def _login(client, email: str) -> dict:
```

**Účel:** Získá testový Authorization header přes přihlášení klienta.

**Postup a rozhodování:** POST login s předaným emailem a syntetickým heslem musí mít 200; z access_token sestaví Bearer header.

**Chyby a meze:** Nepokrývá chybný login, refresh nebo skutečnou síť a token se zde nikdy nevytvořil.

**Vstupy a předpoklady:** Čistý prototyp: `async def _login(client, email: str) -> dict:`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** Návratové výrazy ze zdroje: {'Authorization': f"Bearer {r.json()['access_token']}"}.

**Vedlejší účinky:** Při běhu požadavek testového klienta na login a sestavení headeru. Zde nebylo nic z toho vykonáno.

**Volající a návaznosti:** Fixture či interní pomocník tohoto modulu: grantové testy.

**Životní cyklus:** NOT_EXECUTED. Platí pro zdrojový snímek a uvedené fixture prostředí; staré výsledky jiné verze nejsou nový běh.

SHA-256 celého zdroje: `42ad7a56b78bd4e41fccb0d72a74a2057b56112bbab8a5401386481a1875c05f`.

SHA-256 přesného segmentu: `67bbc340685adf6c32c1cd1a5a18624ec6156d884e15aeb7a8b2dcfc5d7cfa3c`.

<a id="symbol-9288189f613ba3c1"></a>

### `katalog_ucel_6`

**ID:** `SYMBOL-9288189f613ba3c1` · **Zdroj:** `backend/tests/test_souhlas_verze_ucelu_2026_09_2x.py:72–81` · **Současný běh:** NEPROVEDENO.

```python
def katalog_ucel_6(tmp_path, monkeypatch):
```

**Účel:** Vytvoří dočasnou kopii katalogu s vyšší verzí jediného účelu.

**Postup a rozhodování:** Načte veřejný katalog, zachová globalni, care_analytics nastaví globalni + 1, zapíše kopii do tmp_path a monkeypatchne katalog.CESTA_JSON; vrátí globalni.

**Chyby a meze:** Název 6 není pevná operace, tělo počítá +1. Mění jen dočasnou kopii, nikoli skutečný katalog nebo aktivní ConsentVersion řádky v DB.

**Vstupy a předpoklady:** Čistý prototyp: `def katalog_ucel_6(tmp_path, monkeypatch):`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** Návratové výrazy ze zdroje: globalni.

**Vedlejší účinky:** Při běhu čtení veřejného katalogu, syntetický tmp JSON zápis a monkeypatch cesty. Zde nebylo nic z toho vykonáno.

**Volající a návaznosti:** Fixture či interní pomocník tohoto modulu: test_texts_nese_verzi_ucelu_i_globalni.

**Životní cyklus:** NOT_EXECUTED. Platí pro zdrojový snímek a uvedené fixture prostředí; staré výsledky jiné verze nejsou nový běh.

SHA-256 celého zdroje: `42ad7a56b78bd4e41fccb0d72a74a2057b56112bbab8a5401386481a1875c05f`.

SHA-256 přesného segmentu: `8598432165c71d6f1935d8f55d8a6ae47ef0dc05ab074f1ea66172b70698868f`.

<a id="symbol-dded0930dd975f22"></a>

### `_radek`

**ID:** `SYMBOL-dded0930dd975f22` · **Zdroj:** `backend/tests/test_souhlas_verze_ucelu_2026_09_2x.py:84–91` · **Současný běh:** NEPROVEDENO.

```python
async def _radek(db, user_id: int) -> UserConsent:
```

**Účel:** Načte jediný UserConsent pro daného uživatele a testovaný účel.

**Postup a rozhodování:** SELECT filtruje user_id a UCEL=care_analytics, scalar_one vrátí přesně jeden řádek.

**Chyby a meze:** Při nule či více řádcích propaguje chybu; nevybírá poslední záznam jako obecná repository.

**Vstupy a předpoklady:** Čistý prototyp: `async def _radek(db, user_id: int) -> UserConsent:`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** Návratové výrazy ze zdroje: (await db.execute(select(UserConsent).where(UserConsent.user_id == user_id, UserConsent.purpose == UCEL))).scalar_one().

**Vedlejší účinky:** Při běhu SELECT fixture DB. Zde nebylo nic z toho vykonáno.

**Volající a návaznosti:** Fixture či interní pomocník tohoto modulu: test_grant_verze_ucelu_6_projde_a_ulozi_6.

**Životní cyklus:** NOT_EXECUTED. Platí pro zdrojový snímek a uvedené fixture prostředí; staré výsledky jiné verze nejsou nový běh.

SHA-256 celého zdroje: `42ad7a56b78bd4e41fccb0d72a74a2057b56112bbab8a5401386481a1875c05f`.

SHA-256 přesného segmentu: `0886656722895b2562edff9e5ff8a03ebb83ed67f705db494825841eedfcddd8`.

<a id="symbol-77bc275d59cc5b09"></a>

### `test_texts_nese_verzi_ucelu_i_globalni`

**ID:** `SYMBOL-77bc275d59cc5b09` · **Zdroj:** `backend/tests/test_souhlas_verze_ucelu_2026_09_2x.py:99–109` · **Současný běh:** NEPROVEDENO.

```python
async def test_texts_nese_verzi_ucelu_i_globalni(client, katalog_ucel_6):
```

**Účel:** Specifikuje současnou globální a vlastní verzi v endpointu texts.

**Postup a rozhodování:** S dočasným katalogem požaduje 200, globální verzi beze změny, UCEL global+1 a JINY globál.

**Chyby a meze:** Neuděluje žádný souhlas ani nesynchronizuje DB aktivních verzí s katalogem.

**Vstupy a předpoklady:** Čistý prototyp: `async def test_texts_nese_verzi_ucelu_i_globalni(client, katalog_ucel_6):`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** Po případném splnění assertions implicitní None; zde NOT_EXECUTED.

**Vedlejší účinky:** Při případném běhu testový HTTP klient, u grantových scénářů také příprava aktivní DB verze a login; konkrétní assertions uvádí postup. Zde nebylo nic z toho vykonáno.

**Volající a návaznosti:** Pytest podle test_ jména/dekorátorů.

**Životní cyklus:** NOT_EXECUTED. Platí pro zdrojový snímek a uvedené fixture prostředí; staré výsledky jiné verze nejsou nový běh.

SHA-256 celého zdroje: `42ad7a56b78bd4e41fccb0d72a74a2057b56112bbab8a5401386481a1875c05f`.

SHA-256 přesného segmentu: `79bc8f24d423652277081ce05643f2292458e917f54a7764b8b5b66a7c2bef6a`.

<a id="symbol-e74c9594e8ed16f7"></a>

### `test_texts_bez_verzi_ucelu_vsechny_dedi_globalni`

**ID:** `SYMBOL-e74c9594e8ed16f7` · **Zdroj:** `backend/tests/test_souhlas_verze_ucelu_2026_09_2x.py:112–129` · **Současný běh:** NEPROVEDENO.

```python
async def test_texts_bez_verzi_ucelu_vsechny_dedi_globalni(client):
```

**Účel:** Specifikuje dědění globální verze v katalogu se současnými výjimkami darování a cyklu.

**Postup a rozhodování:** GET texts musí mít 200 a neprázdné purposes; data_donation má 7 a data_donation_cycle 6 (od RUN10 13. 11. 2026), všechny ostatní položky globální verzi.

**Chyby a meze:** Přes obecný název nejde o libovolné budoucí vlastní verze. Od RUN10 má cyklus vlastní verzi 6 a vlastní větev; docstring testu (ř. 113–117) dál mluví jen o vlastní verzi 6 u data_donation.

**Vstupy a předpoklady:** Čistý prototyp: `async def test_texts_bez_verzi_ucelu_vsechny_dedi_globalni(client):`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** Po případném splnění assertions implicitní None; zde NOT_EXECUTED.

**Vedlejší účinky:** Při případném běhu testový HTTP klient, u grantových scénářů také příprava aktivní DB verze a login; konkrétní assertions uvádí postup. Zde nebylo nic z toho vykonáno.

**Volající a návaznosti:** Pytest podle test_ jména/dekorátorů.

**Životní cyklus:** NOT_EXECUTED. Platí pro zdrojový snímek a uvedené fixture prostředí; staré výsledky jiné verze nejsou nový běh.

SHA-256 celého zdroje: `42ad7a56b78bd4e41fccb0d72a74a2057b56112bbab8a5401386481a1875c05f`.

SHA-256 přesného segmentu: `768723f53ed3126237c1ca348b738e06dab253b3c2d76e8ac8e7a108ae9d9f48`.

<a id="symbol-3115f83fa8c387c6"></a>

### `test_grant_verze_ucelu_6_projde_a_ulozi_6`

**ID:** `SYMBOL-3115f83fa8c387c6` · **Zdroj:** `backend/tests/test_souhlas_verze_ucelu_2026_09_2x.py:137–158` · **Současný běh:** NEPROVEDENO.

```python
async def test_grant_verze_ucelu_6_projde_a_ulozi_6(client, db, uzivatel):
```

**Účel:** Specifikuje přijetí vlastní aktivní verze 6 a uložený grant.

**Postup a rozhodování:** Vloží aktivní ConsentVersion 6 pro care_analytics s testovým hash-v6, přihlásí syntetického uživatele, POST version 6/hash, očekává 200/verzi 6, DB řádek 6 a needs_reconsent false.

**Chyby a meze:** Testový hash je připravený DB literal, nikoli ověřený hash celého současného textu. Neprokazuje produkční seed nebo skutečné zobrazení textu člověku.

**Vstupy a předpoklady:** Čistý prototyp: `async def test_grant_verze_ucelu_6_projde_a_ulozi_6(client, db, uzivatel):`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** Po případném splnění assertions implicitní None; zde NOT_EXECUTED.

**Vedlejší účinky:** Při případném běhu testový HTTP klient, u grantových scénářů také příprava aktivní DB verze a login; konkrétní assertions uvádí postup. Zde nebylo nic z toho vykonáno.

**Volající a návaznosti:** Pytest podle test_ jména/dekorátorů.

**Životní cyklus:** NOT_EXECUTED. Platí pro zdrojový snímek a uvedené fixture prostředí; staré výsledky jiné verze nejsou nový běh.

SHA-256 celého zdroje: `42ad7a56b78bd4e41fccb0d72a74a2057b56112bbab8a5401386481a1875c05f`.

SHA-256 přesného segmentu: `de353b320763bd44d0e866dc6459bae10d11911960c61540dc3af35c1db79e1e`.

<a id="symbol-eb9b111008460299"></a>

### `test_grant_stara_globalni_5_pri_ucelu_6_se_neulozi`

**ID:** `SYMBOL-eb9b111008460299` · **Zdroj:** `backend/tests/test_souhlas_verze_ucelu_2026_09_2x.py:161–182` · **Současný běh:** NEPROVEDENO.

```python
async def test_grant_stara_globalni_5_pri_ucelu_6_se_neulozi(
    client, db, uzivatel
):
```

**Účel:** Specifikuje odmítnutí staré globální 5 proti aktivní 6.

**Postup a rozhodování:** Vloží aktivní DB 6, přihlásí uživatele a POST version 5.0 má 409 se substringem stale_or_unknown_version.

**Chyby a meze:** Tělo po odmítnutí nedotazuje neexistenci UserConsent. Název „neuloží“ není samostatná DB assertion tohoto testu.

**Vstupy a předpoklady:** Čistý prototyp: `async def test_grant_stara_globalni_5_pri_ucelu_6_se_neulozi( client, db, uzivatel ):`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** Po případném splnění assertions implicitní None; zde NOT_EXECUTED.

**Vedlejší účinky:** Při případném běhu testový HTTP klient, u grantových scénářů také příprava aktivní DB verze a login; konkrétní assertions uvádí postup. Zde nebylo nic z toho vykonáno.

**Volající a návaznosti:** Pytest podle test_ jména/dekorátorů.

**Životní cyklus:** NOT_EXECUTED. Platí pro zdrojový snímek a uvedené fixture prostředí; staré výsledky jiné verze nejsou nový běh.

SHA-256 celého zdroje: `42ad7a56b78bd4e41fccb0d72a74a2057b56112bbab8a5401386481a1875c05f`.

SHA-256 přesného segmentu: `85f3f9dfd7cc9906f51f14a9773585d38d20a135e5cdd8ecd4a4845d07c205c4`.

<a id="symbol-f60e050ab1b791cc"></a>

### `test_stara_apk_globalni_verze_projde_jako_dnes`

**ID:** `SYMBOL-f60e050ab1b791cc` · **Zdroj:** `backend/tests/test_souhlas_verze_ucelu_2026_09_2x.py:191–210` · **Současný běh:** NEPROVEDENO.

```python
async def test_stara_apk_globalni_verze_projde_jako_dnes(
    client, db, uzivatel, verze
):
```

**Účel:** Specifikuje tři kompatibilní tvary verze při aktivní DB 5.

**Postup a rozhodování:** Pro parametry řetězec 5.0, řetězec 5 a číslo 5 vloží aktivní DB 5, POST má 200 a odpověďversion 5.

**Chyby a meze:** Nejde o spuštění staré APK ani úplnou kompatibilitu historických klientů. Nepokrývá jiné číselné nebo neintegrální tvary.

**Vstupy a předpoklady:** Čistý prototyp: `async def test_stara_apk_globalni_verze_projde_jako_dnes( client, db, uzivatel, verze ):`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** Po případném splnění assertions implicitní None; zde NOT_EXECUTED.

**Vedlejší účinky:** Při případném běhu testový HTTP klient, u grantových scénářů také příprava aktivní DB verze a login; konkrétní assertions uvádí postup. Zde nebylo nic z toho vykonáno.

**Volající a návaznosti:** Pytest podle test_ jména/dekorátorů.

**Životní cyklus:** NOT_EXECUTED. Platí pro zdrojový snímek a uvedené fixture prostředí; staré výsledky jiné verze nejsou nový běh.

SHA-256 celého zdroje: `42ad7a56b78bd4e41fccb0d72a74a2057b56112bbab8a5401386481a1875c05f`.

SHA-256 přesného segmentu: `db991eeab2efd40ae271b5e7701a49e324a6d1f832e89551cf523807d9a74ef1`.

<a id="symbol-9689f1921abc8253"></a>

### `test_grant_bez_verze_projde_a_ulozi_aktivni`

**ID:** `SYMBOL-9689f1921abc8253` · **Zdroj:** `backend/tests/test_souhlas_verze_ucelu_2026_09_2x.py:213–226` · **Současný běh:** NEPROVEDENO.

```python
async def test_grant_bez_verze_projde_a_ulozi_aktivni(client, db, uzivatel):
```

**Účel:** Specifikuje serverové doplnění aktivní verze při vynechaném klíči.

**Postup a rozhodování:** Vloží aktivní DB 6 a testový hash, přihlásí uživatele, POST bez version má 200 a verzi 6 v odpovědi.

**Chyby a meze:** Tento test sám nečte UserConsent řádek a nezkouší null nebo neplatnou verzi. Výsledek zůstává NEPROVEDENO.

**Vstupy a předpoklady:** Čistý prototyp: `async def test_grant_bez_verze_projde_a_ulozi_aktivni(client, db, uzivatel):`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** Po případném splnění assertions implicitní None; zde NOT_EXECUTED.

**Vedlejší účinky:** Při případném běhu testový HTTP klient, u grantových scénářů také příprava aktivní DB verze a login; konkrétní assertions uvádí postup. Zde nebylo nic z toho vykonáno.

**Volající a návaznosti:** Pytest podle test_ jména/dekorátorů.

**Životní cyklus:** NOT_EXECUTED. Platí pro zdrojový snímek a uvedené fixture prostředí; staré výsledky jiné verze nejsou nový běh.

SHA-256 celého zdroje: `42ad7a56b78bd4e41fccb0d72a74a2057b56112bbab8a5401386481a1875c05f`.

SHA-256 přesného segmentu: `3713ebbb904e021f6b8cd415bfa9b23fa091efd1a719c3930289554cd2188602`.

