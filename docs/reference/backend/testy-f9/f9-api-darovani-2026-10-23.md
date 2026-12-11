# API darování, balíček a výmaz

Tři úvodní kontroly schémat, registru a outboxu doplňuje deset API scénářů. Pomocníci vytvoří testový recipient, grant souhlasu a adaptér nad sdílenou session. Globální handler vrací slovníkovou chybu v error; _chyba ji kontroluje.

[Rozcestník této reference](README.md) · [Vývojová příručka](../../../vyvoj/testy-darovani-a-historie.md)

## Původ a způsob čtení

Celý zdroj `backend/tests/test_f9_api_darovani_2026_10_23.py` byl přečten ve stavu SHA-256 `0faefa82933010b1cbe8080b649b52aa59b5491a3656d9f483ad3df149fc4fa9`. Rozsahy a prototypy níže odpovídají tomuto snímku z 25. 10. 2026. Jediná pasivní inventura byla převzata z již úspěšného výstupu; nový parser se neopakoval. Žádný zde popsaný test ani aplikační import nebyl vykonán.

Ve zdroji je 21 vlastních definic a 1 doplňkových module deklarací. Doplňkové konstanty se nepřičítají k počtu funkcí.

ASGI klient a db pocházejí z conftest. _SF vrací tutéž db, nikoli vlastní izolovanou session. Testy mohou zapisovat, commitovat, šifrovat, stavět a mazat soubory a smazat testový účet. Případ 999999 ověřuje neexistující ID; skutečný cizí balíček řeší samostatná A/B sada.

## Přehled definic

- [test_schemata_api_validuji_interval_2026_10_23](#symbol-symbol-99739b0745277c75) — Specifikuje validační intervaly vstupních modelů a katalog stavu.
- [test_registr_vymazu_obsahuje_darovani_a_historii_2026_10_23](#symbol-symbol-71769bb391fb62b8) — Specifikuje zařazení F9/K9 do registru účtových dat.
- [test_vymaz_smaze_odchozi_slozku_uzivatele_2026_10_23](#symbol-symbol-2061885d8aa6edfe) — Specifikuje cílený souborový úklid vlastního outboxu.
- [_klic_a_prijemci](#symbol-symbol-904f6c4f4fcd0a35) — Připraví zapnuté darování s jedním testovým příjemcem a dočasným výstupem.
- [_souhlas](#symbol-symbol-c10084b8ec6e3bfa) — Udělí a commitne syntetický souhlas darování pro vybraného uživatele.
- [_SF](#symbol-symbol-f45e942c07b6f4d8) — Přizpůsobí jednu testovací session rozhraní asynchronní session factory stavby.
- [_SF.__init__](#symbol-symbol-d55715dc3eb88018) — Zachytí testovací session pro factory adaptér.
- [_SF.__call__](#symbol-symbol-e191da318c486fce) — Vrátí factory adaptér pro async with.
- [_SF.__aenter__](#symbol-symbol-f0b999fbf84177c4) — Vydá sdílenou testovací session do stavby.
- [_SF.__aexit__](#symbol-symbol-4c5e03402ccd6ed5) — Ponechá výjimku ze stavby nezakrytou.
- [_chyba](#symbol-symbol-4836422da25afb2b) — Vybere slovníkový aplikační detail ze skutečného globálního error obalu.
- [test_bez_prihlaseni_401_2026_10_23](#symbol-symbol-47e47acf6812fa79) — Specifikuje uzavření tří darovacích cest bez přihlášení.
- [test_stav_vypnuto_dk11_2026_10_23](#symbol-symbol-b70fe29c05e8d270) — Specifikuje přiznanou nedostupnost při předpokládaném vypnutém flagu.
- [test_enable_bez_souhlasu_409_a_kod_jen_1x_2026_10_23](#symbol-symbol-dd9467a88a995b3c) — Specifikuje souhlasovou a dospělostní bránu a jednorázové vydání kódu.
- [test_jadro_nejde_vypnout_422_2026_10_23](#symbol-symbol-31140cea0438dae0) — Specifikuje HTTP odmítnutí vypnutého jádra a neznámé kategorie.
- [test_revoke_funguje_i_s_vypnutym_flagem_2026_10_23](#symbol-symbol-e00532885e4ba739) — Specifikuje možnost odvolat bez dostupného exporteru.
- [test_stavba_balicku_a_cizi_404_a_download_2026_10_23](#symbol-symbol-f2c8de9db348a7be) — Specifikuje stavbu a stažení konkrétního CGM balíčku.
- [test_odvolany_souhlas_zastavi_stavbu_2026_10_23](#symbol-symbol-ef36f4ec0365f3cc) — Specifikuje odmítnutí přípravy po odvolání souhlasu před stavbou.
- [test_prilis_velky_balicek_too_large_2026_10_23](#symbol-symbol-9984f313220bf155) — Specifikuje odmítnutí při uměle sníženém byte limitu.
- [test_rate_limit_nahledu_2026_10_23](#symbol-symbol-fafd4ccf5c638290) — Specifikuje sedm rychlých žádostí v jednom preview bucketu.
- [test_vymaz_uctu_smaze_darovaci_data_2026_10_23](#symbol-symbol-ad9a3ab681d65094) — Specifikuje skutečnou testovou cestu hard_delete pro F9 metadata a soubor.

## Deklarace a nastavení modulu

### ENABLE

Řádky 103–104; FIELD-F9-TEST-009. Typ: dict základního enable požadavku.

```python
ENABLE = {"categories": {}, "interval_days": 7, "adult_and_own_data": True,
          "consent_version": "5"}
```

**Hodnota a původ:** categories={}, interval_days=7, adult_and_own_data=True, consent_version=5 jako str

**Úloha:** API testy tvoří kopii při změně dospělosti a posílají tento základ.

**Meze:** Testový payload není aktuální volba uživatele ani potvrzení dospělosti v reálném účtu.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

## Jednotlivé definice

<a id="symbol-99739b0745277c75"></a>
<a id="symbol-symbol-99739b0745277c75"></a>

### test_schemata_api_validuji_interval_2026_10_23

`SYMBOL-99739b0745277c75` · řádky 25–32 · nová deterministická raw identita.

```python
def test_schemata_api_validuji_interval_2026_10_23():
```

**Účel:** Specifikuje validační intervaly vstupních modelů a katalog stavu.

**Vstupy a předpoklady:** DonationSettingsIn a DonationEnableIn, intervaly 30/14/2.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Přijme 30;14 a2 musí vyhodit ValidationError; DonationStatus musí obsahovat categories_catalog.

**Vedlejší účinky:** Konstrukce Pydantic modelů v paměti.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nejde o úplné API volání; interval 1/7 a každé pole nejsou touto funkcí samostatně ověřeny.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `768b4d3d383b518684c5a2462060171b8f5123ee39b13fdd159102194ed50f03`.

<a id="symbol-71769bb391fb62b8"></a>
<a id="symbol-symbol-71769bb391fb62b8"></a>

### test_registr_vymazu_obsahuje_darovani_a_historii_2026_10_23

`SYMBOL-71769bb391fb62b8` · řádky 35–43 · nová deterministická raw identita.

```python
def test_registr_vymazu_obsahuje_darovani_a_historii_2026_10_23():
```

**Účel:** Specifikuje zařazení F9/K9 do registru účtových dat.

**Vstupy a předpoklady:** OWNED_TABLES.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Čtyři tabulky musí mít hard delete; identity neexportovat, packages exportovat a packages před identity kvůli FK.

**Vedlejší účinky:** Čte registrové objekty.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neprovádí samotný export nebo výmaz všech tabulek; pořadí ostatních tabulek neověřuje.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `7c56f567ca99ff79f614cbeb1e613d75621d0273290d07421f346929ad78145a`.

<a id="symbol-2061885d8aa6edfe"></a>
<a id="symbol-symbol-2061885d8aa6edfe"></a>

### test_vymaz_smaze_odchozi_slozku_uzivatele_2026_10_23

`SYMBOL-2061885d8aa6edfe` · řádky 46–56 · nová deterministická raw identita.

```python
def test_vymaz_smaze_odchozi_slozku_uzivatele_2026_10_23(monkeypatch, tmp_path):
```

**Účel:** Specifikuje cílený souborový úklid vlastního outboxu.

**Vstupy a předpoklady:** monkeypatch/tmp_path, uživatelé 41/42 a dva vymyšlené jednobajtové soubory.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Přepne outbox/minfree, zapíše soubory; _smaz_odchozi_darovani(41) má vrátit(1,0), odstranit 41 a ponechat 42.

**Vedlejší účinky:** Při testu skutečný tmp filesystem zápis a výmaz.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nevyvolává celý hard_delete nebo DB operace a netestuje selhání mazání.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `2ef1b38147f2365c580182d021f5a4a142fbaa9e9d5ea6e7fbf294ecfb9fc9b8`.

<a id="symbol-904f6c4f4fcd0a35"></a>
<a id="symbol-symbol-904f6c4f4fcd0a35"></a>

### _klic_a_prijemci

`SYMBOL-904f6c4f4fcd0a35` · řádky 61–68 · nová deterministická raw identita.

```python
def _klic_a_prijemci(monkeypatch, tmp_path):
```

**Účel:** Připraví zapnuté darování s jedním testovým příjemcem a dočasným výstupem.

**Vstupy a předpoklady:** monkeypatch, tmp_path, settings a pyrage generátor.

**Výstup:** Nová age Identity.

**Postup a rozhodování:** Vygeneruje klíč, přepne donation_enabled=True, recipient=test=\<public>, tmp outbox a min_free_disk=0.

**Vedlejší účinky:** Při testu mění singleton settings a čerpá náhodu; monkeypatch později vrací původní atributy.

**Chyby a meze:** Import/crypto chyby propagují; nejde o zjištění skutečné konfigurace serveru a souhlas ani účet tento helper nevytváří.

**Volající a návaznosti:** Enable/build/revoke-consent/size/delete DB případy.

**Životní cyklus:** Function testová příprava před voláním API; privátní identita je pouze v paměti.

Otisk přesného uloženého zdrojového segmentu: `983dcf7cce0460e219b43289bc53e16b4e265e436f37c94d4d8dfeea3c9ef343`.

<a id="symbol-c10084b8ec6e3bfa"></a>
<a id="symbol-symbol-c10084b8ec6e3bfa"></a>

### _souhlas

`SYMBOL-c10084b8ec6e3bfa` · řádky 71–75 · nová deterministická raw identita.

```python
async def _souhlas(db, uid):
```

**Účel:** Udělí a commitne syntetický souhlas darování pro vybraného uživatele.

**Vstupy a předpoklady:** db AsyncSession a uid int.

**Výstup:** None po dokončení grant a commit.

**Postup a rozhodování:** ConsentService(db).grant data_donation version 5 locale cs; await db.commit.

**Vedlejší účinky:** Při testu skutečný DB zápis v testovacím transakčním prostředí.

**Chyby a meze:** DB/katalog/commit chyby nejsou zachyceny. Nejde o lidské právní potvrzení.

**Volající a návaznosti:** Testy zapnutí, stavby, odvolání souhlasu, velikosti a výmazu účtu.

**Životní cyklus:** Asynchronní, commit musí předcházet testovanému enable; společný conftest vrací izolovaný testovací DB kontext.

Otisk přesného uloženého zdrojového segmentu: `fd5dd9e28b28c3e2183fa3f6fac2d03def6064aaafdb4375e909aed9b240fe04`.

<a id="symbol-f45e942c07b6f4d8"></a>
<a id="symbol-symbol-f45e942c07b6f4d8"></a>

### _SF

`SYMBOL-f45e942c07b6f4d8` · řádky 78–91 · nová deterministická raw identita.

```python
class _SF():
```

**Účel:** Přizpůsobí jednu testovací session rozhraní asynchronní session factory stavby.

**Vstupy a předpoklady:** db předaná při konstrukci.

**Výstup:** Callable a async context manager, který vrací tentýž db objekt.

**Postup a rozhodování:** Uloží db, __call__ vrací self, __aenter__ vrací db a __aexit__ vrací False.

**Vedlejší účinky:** Nevytvoří nezávislé DB spojení a sám session nezavírá.

**Chyby a meze:** Neskrývá výjimky context manageru; nenahrazuje test souběhu či životnosti reálných nových session.

**Volající a návaznosti:** Případy postav_balicek v tomto souboru.

**Životní cyklus:** Objekt platí pro životnost jednoho testu a zachovává sdílené transakční prostředí.

Otisk přesného uloženého zdrojového segmentu: `88b4a4d363e348db59f788c266bc6b8d4d59140b745c48ca06c6338955d3cb56`.

<a id="symbol-d55715dc3eb88018"></a>
<a id="symbol-symbol-d55715dc3eb88018"></a>

### _SF.__init__

`SYMBOL-d55715dc3eb88018` · řádky 81–82 · nová deterministická raw identita.

```python
def __init__(self, db):
```

**Účel:** Zachytí testovací session pro factory adaptér.

**Vstupy a předpoklady:** self a předaná asynchronní testová session db.

**Výstup:** None; self.db je předaný objekt.

**Postup a rozhodování:** Jediné přiřazení self.db=db.

**Vedlejší účinky:** Změna vlastního RAM atributu.

**Chyby a meze:** Typ db nekontroluje ani neotevírá spojení.

**Volající a návaznosti:** Konstrukce _SF(db) v build případech.

**Životní cyklus:** Reference není kopie ani samostatná session; vlastnictví úklidu zůstává conftestu.

Otisk přesného uloženého zdrojového segmentu: `c4e78ab9a249e11852937dc594f7f135269e4fef25913746b6877a85e6f38a8f`.

<a id="symbol-e191da318c486fce"></a>
<a id="symbol-symbol-e191da318c486fce"></a>

### _SF.__call__

`SYMBOL-e191da318c486fce` · řádky 84–85 · nová deterministická raw identita.

```python
def __call__(self):
```

**Účel:** Vrátí factory adaptér pro async with.

**Vstupy a předpoklady:** self, tedy již vytvořený adaptér držící testovou session.

**Výstup:** Tentýž _SF objekt.

**Postup a rozhodování:** return self.

**Vedlejší účinky:** Žádný nový DB objekt ani spojení.

**Chyby a meze:** Rozhraní podporuje konkrétní testovou potřebu, nikoli libovolné session_factory argumenty.

**Volající a návaznosti:** Stavba volá předanou session factory.

**Životní cyklus:** Opakované volání sdílí adaptér i db; není pool ani concurrency izolace.

Otisk přesného uloženého zdrojového segmentu: `5fb507d2b0a05dae3565473e3da1cbc7b2ef337f0176044985fd0da921a03998`.

<a id="symbol-f0b999fbf84177c4"></a>
<a id="symbol-symbol-f0b999fbf84177c4"></a>

### _SF.__aenter__

`SYMBOL-f0b999fbf84177c4` · řádky 87–88 · nová deterministická raw identita.

```python
async def __aenter__(self):
```

**Účel:** Vydá sdílenou testovací session do stavby.

**Vstupy a předpoklady:** self s dříve uloženou testovou session self.db.

**Výstup:** Předaný db objekt.

**Postup a rozhodování:** Async metoda pouze return self.db.

**Vedlejší účinky:** Žádný vlastní zápis nebo otevření spojení.

**Chyby a meze:** Existenci a platnost db neověřuje.

**Volající a návaznosti:** Async with nad _SF při stavbě.

**Životní cyklus:** Pouze vstup do bloku; nepřidá rollback/commit hranici.

Otisk přesného uloženého zdrojového segmentu: `ba62d29679608ade2b4f2cd67821de805833d3729d90cfd73612b0aa5dbbf5c5`.

<a id="symbol-4c5e03402ccd6ed5"></a>
<a id="symbol-symbol-4c5e03402ccd6ed5"></a>

### _SF.__aexit__

`SYMBOL-4c5e03402ccd6ed5` · řádky 90–91 · nová deterministická raw identita.

```python
async def __aexit__(self, *a):
```

**Účel:** Ponechá výjimku ze stavby nezakrytou.

**Vstupy a předpoklady:** self a variadické a s context exception trojicí.

**Výstup:** Po await vrátí False; případnou výjimku z async with nezamlčí.

**Postup a rozhodování:** Návrat False bez práce s argumenty.

**Vedlejší účinky:** Nezavírá db a sám neprovádí rollback.

**Chyby a meze:** Výjimky v těle contextu se nesupprimují.

**Volající a návaznosti:** Ukončení async with nad _SF.

**Životní cyklus:** Transakční úklid zůstává testovací fixture a volaným službám.

Otisk přesného uloženého zdrojového segmentu: `99f86e957158416857bd188d1a4358f60018d4d05b0393b77ec6b99ed4a2f28b`.

<a id="symbol-4836422da25afb2b"></a>
<a id="symbol-symbol-4836422da25afb2b"></a>

### _chyba

`SYMBOL-4836422da25afb2b` · řádky 94–100 · nová deterministická raw identita.

```python
def _chyba(r) -> dict:
```

**Účel:** Vybere slovníkový aplikační detail ze skutečného globálního error obalu.

**Vstupy a předpoklady:** HTTP response r.

**Výstup:** Dict body[error].

**Postup a rozhodování:** r.json, assertion typu dict na error, pak návrat hodnoty.

**Vedlejší účinky:** Jen dekódování odpovědi; assertion může vypsat r.text.

**Chyby a meze:** JSON chyba a neodpovídající tvar selžou; tento helper neakceptuje libovolnou detail/root kompatibilní variantu mobilního klienta.

**Volající a návaznosti:** DB případy disabled, consent missing a core category error.

**Životní cyklus:** Synchronní po await requestu; testuje globální handler app přes client, nikoli samotný routerův docstring.

Otisk přesného uloženého zdrojového segmentu: `1217299199f5b82a8a16c6483e23087e46435ec53f635ef3c4f5fbde0d51398a`.

<a id="symbol-47e47acf6812fa79"></a>
<a id="symbol-symbol-47e47acf6812fa79"></a>

### test_bez_prihlaseni_401_2026_10_23

`SYMBOL-47e47acf6812fa79` · řádky 109–113 · nová deterministická raw identita.

```python
async def test_bez_prihlaseni_401_2026_10_23(client):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje uzavření tří darovacích cest bez přihlášení.

**Vstupy a předpoklady:** client bez tokenu; GET status, POST revoke, GET packages.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Každý požadavek musí vrátit 401.

**Vedlejší účinky:** ASGI app requesty přes DB-backed client.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nezkouší všechny endpointy, device token a všechny role; POST revoke nemá tělo, důležité je pořadí auth proti validaci.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `a0a57b9fbd00b9afce086d321add505e0328d683d557cc35cafe3f0c611bb509`.

<a id="symbol-b70fe29c05e8d270"></a>
<a id="symbol-symbol-b70fe29c05e8d270"></a>

### test_stav_vypnuto_dk11_2026_10_23

`SYMBOL-b70fe29c05e8d270` · řádky 118–127 · nová deterministická raw identita.

```python
async def test_stav_vypnuto_dk11_2026_10_23(client, auth_headers):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje přiznanou nedostupnost při předpokládaném vypnutém flagu.

**Vstupy a předpoklady:** client/auth_headers a testové výchozí settings.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** GET status 200 má availableFalse/reason server_disabled a šest required klíčů; enable vrátí 409 se stejným důvodem.

**Vedlejší účinky:** API čtení a odmítnutý požadavek v test DB kontextu.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Funkce sama flag nevypíná; její předpoklad není důkaz skutečného provozního env.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `6f07c40ae10ab0fb3d4f2e155a73f06b71f89a097ee28ee370e3f787042a80f1`.

<a id="symbol-dd9467a88a995b3c"></a>
<a id="symbol-symbol-dd9467a88a995b3c"></a>

### test_enable_bez_souhlasu_409_a_kod_jen_1x_2026_10_23

`SYMBOL-dd9467a88a995b3c` · řádky 132–150 · nová deterministická raw identita.

```python
async def test_enable_bez_souhlasu_409_a_kod_jen_1x_2026_10_23(client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje souhlasovou a dospělostní bránu a jednorázové vydání kódu.

**Vstupy a předpoklady:** client/auth_headers/db/test_user/monkeypatch/tmp_path; ENABLE.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Zachytí uid, připraví klíč; bez souhlasu 409, po grantu adultFalse422; první enable 200 s kódem, další null/already_shown a stejný donor_id.

**Vedlejší účinky:** Při testu grant/commit, vytvoření identity a nastavení; klíčové settings dočasně změněny.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje ztracenou HTTP odpověď, doručení či bezpečné uložení kódu v telefonu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `3c959dd36df6bd80f49e1cb7f5fee93b27917abc5bce979803fb7740affb1406`.

<a id="symbol-31140cea0438dae0"></a>
<a id="symbol-symbol-31140cea0438dae0"></a>

### test_jadro_nejde_vypnout_422_2026_10_23

`SYMBOL-31140cea0438dae0` · řádky 155–164 · nová deterministická raw identita.

```python
async def test_jadro_nejde_vypnout_422_2026_10_23(client, auth_headers):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje HTTP odmítnutí vypnutého jádra a neznámé kategorie.

**Vstupy a předpoklady:** PUT settings s glucoseFalse a později neznamaTrue, interval 7.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Oba požadavky 422; první má code donation_core_category_required.

**Vedlejší účinky:** ASGI requesty proti testové session; normalizace odmítá vstup.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; U druhé chyby netvrdí přesný error code; neověřuje mobilní zamčený přepínač.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `53273a35d28b68764fac8f40256d85b1856b30863d0fbb6b10e135cd6f79c3de`.

<a id="symbol-e00532885e4ba739"></a>
<a id="symbol-symbol-e00532885e4ba739"></a>

### test_revoke_funguje_i_s_vypnutym_flagem_2026_10_23

`SYMBOL-e00532885e4ba739` · řádky 169–175 · nová deterministická raw identita.

```python
async def test_revoke_funguje_i_s_vypnutym_flagem_2026_10_23(client, auth_headers):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje možnost odvolat bez dostupného exporteru.

**Vstupy a předpoklady:** Výchozí donation_enabledFalse, client/auth_headers, confirmTrue.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Vyžaduje 200, revokedTrue, revocation_packageNone a neprázdný reason_code_if_null.

**Vedlejší účinky:** Případné souhlasové/nastavovací DB změny odvolání.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nevytváří předem aktivní identitu a netestuje skutečný odvolací balíček nebo doručení příjemci.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `fd266545df1757b6d3b511d561afc37a261414355d2b8fe5f502f2398f766708`.

<a id="symbol-f2c8de9db348a7be"></a>
<a id="symbol-symbol-f2c8de9db348a7be"></a>

### test_stavba_balicku_a_cizi_404_a_download_2026_10_23

`SYMBOL-f2c8de9db348a7be` · řádky 180–222 · nová deterministická raw identita.

```python
async def test_stavba_balicku_a_cizi_404_a_download_2026_10_23(client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje stavbu a stažení konkrétního CGM balíčku.

**Vstupy a předpoklady:** Testový účet, souhlas/enable, pět Libre6.0..6.4mmol/L záznamů, testový klíč a _SF.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Postaví ok, první ready counts.entries5, download 200/octet-stream/filename a dešifrované entries; preview 200; ID999999404; druhý build entries 0; DELETE 204 a následný download 410.

**Vedlejší účinky:** DB inserty/commity, tmp outbox, age decrypt a souborový výmaz při skutečném běhu.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Větev označená cizi používá neexistující ID999999; skutečné cizí vlastnictví ověřuje samostatný A/B test. Nulový druhý CGM počet není důkaz bez opakování všech okenních dat.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `552c806fe8673fb4baf9202af4d8263f2b1380f6eaf95587563d9e3115453b4f`.

<a id="symbol-ef36f4ec0365f3cc"></a>
<a id="symbol-symbol-ef36f4ec0365f3cc"></a>

### test_odvolany_souhlas_zastavi_stavbu_2026_10_23

`SYMBOL-ef36f4ec0365f3cc` · řádky 227–246 · nová deterministická raw identita.

```python
async def test_odvolany_souhlas_zastavi_stavbu_2026_10_23(client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje odmítnutí přípravy po odvolání souhlasu před stavbou.

**Vstupy a předpoklady:** Aktivovaná testová identita, založený package a následný ConsentService.revoke.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Zachytí uid/pid, postav_balicek vrátí consent_missing, refresh má failed/důvod a outbox absent/prázdný.

**Vedlejší účinky:** DB souhlas a metadata; testový outbox nemá mít výsledek.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nejde o souběžné odvolání během skutečně probíhajícího build; přesný race zkoumá služba samostatně.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `5b47cc908b84e5233268251a681a034dec50d0314f882bbd62cec5ebfd1f773f`.

<a id="symbol-9984f313220bf155"></a>
<a id="symbol-symbol-9984f313220bf155"></a>

### test_prilis_velky_balicek_too_large_2026_10_23

`SYMBOL-9984f313220bf155` · řádky 251–260 · nová deterministická raw identita.

```python
async def test_prilis_velky_balicek_too_large_2026_10_23(client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje odmítnutí při uměle sníženém byte limitu.

**Vstupy a předpoklady:** Povolené testové darování a donation_max_package_bytes10.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** postav_balicek přes _SF má vrátit too_large.

**Vedlejší účinky:** Grant/enable/DB a sestavení exportu do testového prostředí.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nepokrývá rovnost limitu, všechny úklidové cesty ani velký reálný dataset.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `ba833b468471c7046a8adec0b27bcf3fe20c58fa81317e3163117c33374febc4`.

<a id="symbol-fafd4ccf5c638290"></a>
<a id="symbol-symbol-fafd4ccf5c638290"></a>

### test_rate_limit_nahledu_2026_10_23

`SYMBOL-fafd4ccf5c638290` · řádky 266–269 · nová deterministická raw identita.

```python
async def test_rate_limit_nahledu_2026_10_23(client, auth_headers):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.db
@pytest.mark.rate_limit_on
@pytest.mark.asyncio
```

**Účel:** Specifikuje sedm rychlých žádostí v jednom preview bucketu.

**Vstupy a předpoklady:** client/auth_headers a marker rate_limit_on.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Sedm POST preview s {} musí dát šest 200 a sedmý 429.

**Vedlejší účinky:** ASGI requesty a změna procesových rate-limit bucketů; globální fixture je izoluje.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje přísnou časovou hranu 60s, více procesů nebo IP/uživatelské kombinace.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `a8062e2be74780bc4e0122e09d69e495a6c15cc90813082ff088dba3f25daa9f`.

<a id="symbol-ad9a3ab681d65094"></a>
<a id="symbol-symbol-ad9a3ab681d65094"></a>

### test_vymaz_uctu_smaze_darovaci_data_2026_10_23

`SYMBOL-ad9a3ab681d65094` · řádky 274–294 · nová deterministická raw identita.

```python
async def test_vymaz_uctu_smaze_darovaci_data_2026_10_23(client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje skutečnou testovou cestu hard_delete pro F9 metadata a soubor.

**Vstupy a předpoklady:** Povolená testová identita, jeden soubor x.gbdonation, db/test_user.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Hard_delete musí uvést identity 1, files_deleted1/pending0; SELECT identity/settings prázdný a uživatelská outbox složka neexistuje.

**Vedlejší účinky:** Při skutečném testu provádí účetní DB výmaz a tmp filesystem výmaz.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nepotvrzuje odstranění externích výzkumných kopií, všech chybových větví nebo všech druhů účtových dat.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `48484add7884ba49b4ec6497b475ce7debcdacc7f2c1bc3b7e851ee8f0c43faf`.
