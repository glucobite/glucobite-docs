# Historie parametrů K9

Sada spojuje ORM Session bez enginu, přímý hook, intervaly a DB/API případy. Historie nastavení respektuje allowlist; shoda názvů sloupců čte také migraci 0106. Ani jedno samo neprokazuje aplikované DB schéma.

[Rozcestník této reference](README.md) · [Vývojová příručka](../../../vyvoj/testy-darovani-a-historie.md)

## Původ a způsob čtení

Celý zdroj `backend/tests/test_k9_historie_parametru_2026_10_23.py` odpovídá SHA-256 `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`. Aktuální statické čtení bylo dokončeno 26. října 2026; žádný test, aplikační import, DB, HTTP ani kryptografický scénář nebyl vykonán. Jediný nový pasivní rozbor přesného snímku je uložen v pracovní evidenci; neopakoval starší úspěšný parser.

Zachováno 21 původních ID. Počet test_ definic je 14, zbývající karty jsou fixtures, pomocné funkce, třídy či callbacky. Doplňkové deklarace nejsou další funkce. Starší vykonané výsledky se nepřenášejí na tento nový SHA.

## Přehled definic

- [_perzistentni](#symbol-4b946c7513d9c1f8) — Připraví objekt s načteným původním stavem bez skutečného DB načtení.
- [_historie](#symbol-ed6cdf5741c7adc3) — Vybere dosud neuložené historie z paměťové session.
- [test_hak_je_registrovany_2026_10_23](#symbol-1fd9f46289399f8a) — Specifikuje připojení before_flush zachytávače na SQLAlchemy Session.
- [test_zmena_icr_zapise_radek_a_hodnotu_nemeni_2026_10_23](#symbol-aa0cbbc1897acb6e) — Specifikuje jednu změnu ICR a zachování nové hodnoty profilu.
- [test_zmena_jen_zony_nepise_icr_a_stejna_hodnota_nic_2026_10_23](#symbol-e28ec97c86481bd6) — Specifikuje vynechání shodné ICR při změně časové zóny.
- [test_osobni_udaje_se_nepisou_2026_10_23](#symbol-a0378f00009edefd) — Specifikuje nesledování vybraných identifikačních atributů profilu.
- [test_zalozeni_profilu_zapise_server_default_2026_10_23](#symbol-32a90622ea29e17f) — Specifikuje záznam známých modelových defaultů při založení profilu.
- [test_app_settings_diff_top_level_klicu_2026_10_23](#symbol-6eb7409e528a2268) — Specifikuje historii jen povolených vrchních klíčů nastavení.
- [test_chyba_haku_neshodi_ulozeni_2026_10_23](#symbol-1fa785468d702044) — Specifikuje pokračování po chybě rozdílového helperu v capture.
- [test_chyba_haku_neshodi_ulozeni_2026_10_23._boom](#symbol-b0e38587a7726819) — Vyvolá chybu rozdílu profilu pro paměťový capture test.
- [test_intervaly_z_radku_poctive_2026_10_23](#symbol-abc4876f31f64a2f) — Specifikuje neznámý počátek a následnou účinnou změnu ICR.
- [test_migrace_0104_a_0105_retez_a_jedina_hlava_2026_10_23](#symbol-75513e538c4af2bb) — Specifikuje lokální migrační řetěz a vybrané textové pojistky.
- [test_migrace_0104_a_0105_retez_a_jedina_hlava_2026_10_23._nacti](#symbol-833f76fe200e1a11) — Načte konkrétní migrační modul pro kontrolu deklarací.
- [test_model_a_migrace_maji_stejne_sloupce_2026_10_23](#symbol-4745f9dc4d20251d) — Specifikuje zmínku každého modelového sloupce v příslušné migraci.
- [test_put_profile_zapise_historii_icr_2026_10_23](#symbol-553d6ac524851cf6) — Specifikuje historii změny ICR přes skutečnou testovou API cestu.
- [test_chyba_haku_neshodi_put_profile_2026_10_23](#symbol-863f302fb4e7240b) — Specifikuje HTTP pokračování při zvolené chybě history helperu.
- [test_chyba_haku_neshodi_put_profile_2026_10_23._boom](#symbol-6e1e092e00a3a762) — Simuluje chybu history helperu během testového PUT profilu.
- [test_odpoved_put_profile_beze_zmeny_tvaru_2026_10_23](#symbol-b1ad5ca60ab41e7a) — Specifikuje zachování množiny klíčů odpovědi profilu.
- [test_backfill_0104_poctive_valid_from_2026_10_23](#symbol-adc8b2aaef9bd334) — Specifikuje backfill změněného profilu s neznámou starší účinností.
- [test_backfill_0104_poctive_valid_from_2026_10_23._run](#symbol-5df7e3814aa8fb04) — Zavolá upgrade migrace nad synchronním bindem testové async connection.
- [test_backfill_0104_poctive_valid_from_2026_10_23._run.lambda#1](#symbol-953c80cee9b2771a) — Vrátí synchronní bind místo Alembic op.get_bind.

## Deklarace a nastavení modulu

### BACKEND

Řádky 23–23; `FIELD-F9-TEST-023`. Typ: Path.

```python
BACKEND = Path(__file__).resolve().parents[1]
```

**Hodnota a platnost:** Kořen backendu podle parents[1].

**Čtení a zápis:** K9 scénáře vyhledávají konkrétní migrace.

**Meze:** Čtení textu a případné spuštění loaderu jsou různé operace; loader nebyl proveden.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

## Jednotlivé definice

<a id="symbol-4b946c7513d9c1f8"></a>
<a id="symbol-symbol-4b946c7513d9c1f8"></a>

### _perzistentni

`SYMBOL-4b946c7513d9c1f8` · zdrojové řádky 26–29 · stav **NEPROVEDENO**.

```python
def _perzistentni(obj, session: Session):
```

**Účel:** Připraví objekt s načteným původním stavem bez skutečného DB načtení.

**Vstupy a předpoklady:** ORM obj s primárním klíčem a Session bez enginu.

**Výstup:** Tentýž obj po přidání do session.

**Postup a rozhodování:** make_transient_to_detached nastaví detached podobu a session.add jej připojí.

**Vedlejší účinky:** Změna ORM identity/stavu v paměti, vlastní helper neflushuje ani neprovádí SELECT.

**Chyby a meze:** Nejde o skutečně přečtený DB snapshot; chybné předpoklady stavu objektu mohou vyvolat SQLAlchemy chybu.

**Volající a návaznosti:** ORM testy změn profilu, nastavení a chyby capture.

**Životní cyklus:** Původní atributy slouží pro následné inspect.history porovnání; objekt není kopií jiného účtu.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `857af7d25946d0411dde073ea3b733e238e63933b1f25fc7bae7aa81c2061b8c`.

<a id="symbol-ed6cdf5741c7adc3"></a>
<a id="symbol-symbol-ed6cdf5741c7adc3"></a>

### _historie

`SYMBOL-ed6cdf5741c7adc3` · zdrojové řádky 32–33 · stav **NEPROVEDENO**.

```python
def _historie(session: Session) -> list:
```

**Účel:** Vybere dosud neuložené historie z paměťové session.

**Vstupy a předpoklady:** Session.new a typ H.UserProfileHistory.

**Výstup:** List nových UserProfileHistory objektů.

**Postup a rozhodování:** List comprehension přes session.new s isinstance.

**Vedlejší účinky:** Žádný DB dotaz ani flush.

**Chyby a meze:** Nejde o celé historii uloženou v DB; nezahrne již flushnuté řádky.

**Volající a návaznosti:** ORM testy přímo vyvolávající H._zachyt.

**Životní cyklus:** Kontrola bezprostředně po capture ve stejném Session objektu.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `fdc4bed662cccc5e83c6997439caea87146040c8d5d5f078c2388ff781b064cf`.

<a id="symbol-1fd9f46289399f8a"></a>
<a id="symbol-symbol-1fd9f46289399f8a"></a>

### test_hak_je_registrovany_2026_10_23

`SYMBOL-1fd9f46289399f8a` · zdrojové řádky 36–39 · stav **NEPROVEDENO**.

```python
def test_hak_je_registrovany_2026_10_23():
```

**Účel:** Specifikuje připojení before_flush zachytávače na SQLAlchemy Session.

**Vstupy a předpoklady:** Po import models, event.contains a H._zachyt.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Vyžaduje event.contains(Session,before_flush,H._zachyt).

**Vedlejší účinky:** Čte ORM event registr v procesu.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Přítomnost hooku není vykonaný flush nebo důkaz úspěšné historie každé budoucí transakce.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `8cfc2913a180aeb872d285423a94b601adb59530cd551da3e55189114d0f71d3`.

<a id="symbol-aa0cbbc1897acb6e"></a>
<a id="symbol-symbol-aa0cbbc1897acb6e"></a>

### test_zmena_icr_zapise_radek_a_hodnotu_nemeni_2026_10_23

`SYMBOL-aa0cbbc1897acb6e` · zdrojové řádky 42–53 · stav **NEPROVEDENO**.

```python
def test_zmena_icr_zapise_radek_a_hodnotu_nemeni_2026_10_23():
```

**Účel:** Specifikuje jednu změnu ICR a zachování nové hodnoty profilu.

**Vstupy a předpoklady:** Session bez enginu, syntetický profil uid5/icr10 a source api_profile.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Změní icr12, přímo volá capture; požaduje jedinou tuple icr/10/12/zmena/api_profile, valid_from==changed_at, actor/user5 a původní profil 12.

**Vedlejší účinky:** Paměťová mutace ORM objektu a přidaný nový history objekt.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neprovádí skutečný DB flush/commit a neověřuje každou sledovanou položku.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `33b21585dfe7eb2ab57a7ae01d30f7e231225dde467a4fd18bc37e0dca2e11aa`.

<a id="symbol-e28ec97c86481bd6"></a>
<a id="symbol-symbol-e28ec97c86481bd6"></a>

### test_zmena_jen_zony_nepise_icr_a_stejna_hodnota_nic_2026_10_23

`SYMBOL-e28ec97c86481bd6` · zdrojové řádky 56–62 · stav **NEPROVEDENO**.

```python
def test_zmena_jen_zony_nepise_icr_a_stejna_hodnota_nic_2026_10_23():
```

**Účel:** Specifikuje vynechání shodné ICR při změně časové zóny.

**Vstupy a předpoklady:** Syntetický persistent-like profil icr10/EuropePrague.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Nastaví London a znovu icr10; po capture musí být jediná field timezone.

**Vedlejší účinky:** Nové ORM history objekty v paměti.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neřeší překrývající se historické intervaly nebo skutečný přesun měření mezi zónami.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `7ba06d51a4c8c7529bce1488cee331813d388f2c0f2047dd3a760e5dfb3953da`.

<a id="symbol-a0378f00009edefd"></a>
<a id="symbol-symbol-a0378f00009edefd"></a>

### test_osobni_udaje_se_nepisou_2026_10_23

`SYMBOL-a0378f00009edefd` · zdrojové řádky 65–71 · stav **NEPROVEDENO**.

```python
def test_osobni_udaje_se_nepisou_2026_10_23():
```

**Účel:** Specifikuje nesledování vybraných identifikačních atributů profilu.

**Vstupy a předpoklady:** Profil s first_name, poté změna first_name/address.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Po přímém capture je _historie prázdná.

**Vedlejší účinky:** Pouze testové objektové změny v RAM.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neprokazuje, že žádné jiné sledované pole nemůže obsahovat osobní údaj; kontroluje dva konkrétní atributy.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `6fb448b2c252eccd9e7c5f55f8a156d52d11ecebeb8805fb193f41de7cb81f50`.

<a id="symbol-32a90622ea29e17f"></a>
<a id="symbol-symbol-32a90622ea29e17f"></a>

### test_zalozeni_profilu_zapise_server_default_2026_10_23

`SYMBOL-32a90622ea29e17f` · zdrojové řádky 74–85 · stav **NEPROVEDENO**.

```python
def test_zalozeni_profilu_zapise_server_default_2026_10_23():
```

**Účel:** Specifikuje záznam známých modelových defaultů při založení profilu.

**Vstupy a předpoklady:** Nový UserProfile uid 9/icr11 v Session bez enginu.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Po capture mapuje fields; požaduje low 3.9/high10/postmeal10/carbs500/icr11, kind zalozeni/sourcejine a absenci isf_manual.

**Vedlejší účinky:** Nové history objekty, bez INSERT do skutečné DB.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Hodnoty jsou testovaná zdrojová výchozí nastavení, nikoli univerzální doporučení léčby nebo důkaz serverového DDL aplikace.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `4d0d1358a9ef3f91b69a4579986507458b9cbb67ffec43ac56d65ac126ee098d`.

<a id="symbol-6eb7409e528a2268"></a>
<a id="symbol-symbol-6eb7409e528a2268"></a>

### test_app_settings_diff_top_level_klicu_2026_10_23

`SYMBOL-6eb7409e528a2268` · zdrojové řádky 88–100 · stav **NEPROVEDENO**.

```python
def test_app_settings_diff_top_level_klicu_2026_10_23():
```

**Účel:** Specifikuje historii jen povolených vrchních klíčů nastavení.

**Vstupy a předpoklady:** Session bez enginu a syntetické nastavení glucose_unit mmol a alarm_hypo_threshold 3.9; nový blob mgdl a přidané notif_low_threshold 4.0.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Po přímém capture očekává změnu glucose_unit mmol→mgdl a založení notif_low_threshold None→4.0; nezměněný alarm_hypo_threshold nepřidá řádek. Všechny entity mají user_app_settings.

**Vedlejší účinky:** Paměťová náhrada JSON blobu a history řádky.

**Chyby a meze:** AssertionError nebo chyba závislosti propaguje. Nepokrývá všechny klíče allowlistu, hluboké in-place mutace JSON nebo skutečný DB flush.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `6008498131ac1abe6e7a138eaa705d83246b08ba01aaa0366bb6f247f81f0032`.

<a id="symbol-1fa785468d702044"></a>
<a id="symbol-symbol-1fa785468d702044"></a>

### test_chyba_haku_neshodi_ulozeni_2026_10_23

`SYMBOL-1fa785468d702044` · zdrojové řádky 103–113 · stav **NEPROVEDENO**.

```python
def test_chyba_haku_neshodi_ulozeni_2026_10_23(monkeypatch):
```

**Účel:** Specifikuje pokračování po chybě rozdílového helperu v capture.

**Vstupy a předpoklady:** Session/profil icr10→12, monkeypatch H._rozdil_profilu→_boom.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Přímo volá capture bez očekávané výjimky; history[] a profil 12.

**Vedlejší účinky:** Monkeypatch, paměťová změna a případný error log.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Vlastní tělo nic neukládá do DB; název uložení není důkaz zachycení SQL chyby pozdějšího flush.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `76ac97db52cad50e93ef5de233f31ebe543b43d39323b33f4118b8a4e140169a`.

<a id="symbol-b0e38587a7726819"></a>
<a id="symbol-symbol-b0e38587a7726819"></a>

### test_chyba_haku_neshodi_ulozeni_2026_10_23._boom

`SYMBOL-b0e38587a7726819` · zdrojové řádky 108–109 · stav **NEPROVEDENO**.

```python
def _boom(*_a, **_k):
```

**Účel:** Vyvolá chybu rozdílu profilu pro paměťový capture test.

**Vstupy a předpoklady:** Variadické ignorované argumenty.

**Výstup:** Žádný běžný návrat.

**Postup a rozhodování:** raise RuntimeError diff selhal.

**Vedlejší účinky:** Pouze syntetická výjimka.

**Chyby a meze:** Nejde o skutečný DB failure.

**Volající a návaznosti:** Monkeypatch H._rozdil_profilu v ORM testu.

**Životní cyklus:** Stabilní role profile_history_diff_error_in_memory.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `db9f06ed63dfa21c94238a341f642b0add600ed395b55b53025d46afb7a07127`.

<a id="symbol-abc4876f31f64a2f"></a>
<a id="symbol-symbol-abc4876f31f64a2f"></a>

### test_intervaly_z_radku_poctive_2026_10_23

`SYMBOL-abc4876f31f64a2f` · zdrojové řádky 116–135 · stav **NEPROVEDENO**.

```python
def test_intervaly_z_radku_poctive_2026_10_23():
```

**Účel:** Specifikuje neznámý počátek a následnou účinnou změnu ICR.

**Vstupy a předpoklady:** Tři syntetické history objekty: icr10 a isfNone jako stav při zavedení, icr12 po deseti dnech.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** intervaly_z_radku má vrátit dva intervaly; první startNone/reason a hodnoty icr10/isfNone, druhý startt1/icr12/reasonNone; target_low v nezname.

**Vedlejší účinky:** Pouze časové a dict objekty v RAM.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; None známé hodnoty a nepřítomný klíč jsou rozdílné; test není přepočet ISF/dávky ani dotaz historie skutečného účtu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `7ff4df2a29db698bdd496103a9e9b7c50faa6134ddf0be8dd83e3a94913b7d95`.

<a id="symbol-75513e538c4af2bb"></a>
<a id="symbol-symbol-75513e538c4af2bb"></a>

### test_migrace_0104_a_0105_retez_a_jedina_hlava_2026_10_23

`SYMBOL-75513e538c4af2bb` · zdrojové řádky 138–161 · stav **NEPROVEDENO**.

```python
def test_migrace_0104_a_0105_retez_a_jedina_hlava_2026_10_23():
```

**Účel:** Specifikuje lokální migrační řetěz a vybrané textové pojistky.

**Vstupy a předpoklady:** Dva migrační moduly a všechny migration source filenames.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Načte moduly, porovná revision/down_revision0104←0103 a0105←0104, kopii sledovaných polí; textově najde právě jednoho dědice0103/0104; zkontroluje downgrade pořadí a důvod/absenci model importu 0104.

**Vedlejší účinky:** Při skutečném testu vykoná module-level těla dvou migrací; samotné upgrade zde nevolá.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není to úplný Alembic graph ani skutečný upgrade/downgrade DB. Textové značky mohou být ovlivněny formátováním.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `0ad28b3955b371421e4a594414b3c1f2b8862b31e8cf51b4a36adf667edd93df`.

<a id="symbol-833f76fe200e1a11"></a>
<a id="symbol-symbol-833f76fe200e1a11"></a>

### test_migrace_0104_a_0105_retez_a_jedina_hlava_2026_10_23._nacti

`SYMBOL-833f76fe200e1a11` · zdrojové řádky 141–145 · stav **NEPROVEDENO**.

```python
def _nacti(nazev):
```

**Účel:** Načte konkrétní migrační modul pro kontrolu deklarací.

**Vstupy a předpoklady:** nazev String a closure verze Path.

**Výstup:** Modulový objekt.

**Postup a rozhodování:** spec_from_file_location s cestou, module_from_spec, loader.exec_module.

**Vedlejší účinky:** Při skutečném testu vykoná module-level importy/deklarace migrace.

**Chyby a meze:** Importní/I/O/loader chyby propagují; není to statický textový parser a upgrade zde nevolá.

**Volající a návaznosti:** Dvě volání v testu lokálního migračního řetězu.

**Životní cyklus:** Stabilní role migration_module_loader; dokumentování jej neprovedlo.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `02c8fa8aa7a480562d2e0ece56e8d6933fe6307eac45b45b1fb02006af0bb8ee`.

<a id="symbol-4745f9dc4d20251d"></a>
<a id="symbol-symbol-4745f9dc4d20251d"></a>

### test_model_a_migrace_maji_stejne_sloupce_2026_10_23

`SYMBOL-4745f9dc4d20251d` · zdrojové řádky 164–177 · stav **NEPROVEDENO**.

```python
def test_model_a_migrace_maji_stejne_sloupce_2026_10_23():
```

**Účel:** Specifikuje zmínku každého modelového sloupce v příslušné migraci.

**Vstupy a předpoklady:** Čtyři ORM modely a zdrojové texty migrací 0104,0105,0106.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Pro historii hledá quoted názvy sloupců v 0104; pro dárcovské modely v konkatenaci textů 0105 a 0106. Neporovnává přesné definice sloupců.

**Vedlejší účinky:** Čtení textů a procesových ORM metadat.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Shoda jména může být i v jiném výrazu či komentáři; nekontroluje přesné typy, nullable, FK, indexy nebo skutečné schema DB.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `237cbadba0bd52e56c452a7bdf3d46f80ccd910d497c85d7f18524e569a7eb3e`.

<a id="symbol-553d6ac524851cf6"></a>
<a id="symbol-symbol-553d6ac524851cf6"></a>

### test_put_profile_zapise_historii_icr_2026_10_23

`SYMBOL-553d6ac524851cf6` · zdrojové řádky 184–202 · stav **NEPROVEDENO**.

```python
async def test_put_profile_zapise_historii_icr_2026_10_23(client, auth_headers, db, test_user):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje historii změny ICR přes skutečnou testovou API cestu.

**Vstupy a předpoklady:** client/auth_headers/db/test_user, PUT icr10 a12.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Vyžaduje 200, odpověď 12 a poslední DB history tuple zmena/10/12/api_profile; další PUT zóny nesmí změnit počet ICR řádků.

**Vedlejší účinky:** API zápisy a DB SELECT nad testovou session.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje každé pole, každý zdroj změny a plnou historii před migrací.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `c5fae5494ced0b28a2f0bf8c909e8f342c6d7606786ad7363316a930f32d41bd`.

<a id="symbol-863f302fb4e7240b"></a>
<a id="symbol-symbol-863f302fb4e7240b"></a>

### test_chyba_haku_neshodi_put_profile_2026_10_23

`SYMBOL-863f302fb4e7240b` · zdrojové řádky 207–213 · stav **NEPROVEDENO**.

```python
async def test_chyba_haku_neshodi_put_profile_2026_10_23(client, auth_headers, monkeypatch):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje HTTP pokračování při zvolené chybě history helperu.

**Vstupy a předpoklady:** client/auth_headers a monkeypatch rozdílu profilu na RuntimeError.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** PUT icr9.5 musí vrátit 200 a v odpovědi 9.5.

**Vedlejší účinky:** API testové DB uložení a error log capture.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje přítomnost history řádku ani všechna možná DB omezení; výjimka je konkrétní monkeypatch.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `43111533f9f012b649b7e6f31175946e0a3438c4cef5fcba22994d13770a1870`.

<a id="symbol-6e1e092e00a3a762"></a>
<a id="symbol-symbol-6e1e092e00a3a762"></a>

### test_chyba_haku_neshodi_put_profile_2026_10_23._boom

`SYMBOL-6e1e092e00a3a762` · zdrojové řádky 208–209 · stav **NEPROVEDENO**.

```python
def _boom(*_a, **_k):
```

**Účel:** Simuluje chybu history helperu během testového PUT profilu.

**Vstupy a předpoklady:** Variadické ignorované argumenty.

**Výstup:** Žádný běžný návrat.

**Postup a rozhodování:** raise RuntimeError x.

**Vedlejší účinky:** Syntetická výjimka do skutečné testované API cesty.

**Chyby a meze:** Netestuje chyby všech dalších fází DB flush.

**Volající a návaznosti:** Monkeypatch H._rozdil_profilu v HTTP testu.

**Životní cyklus:** Stabilní role profile_history_diff_error_api; reference žije jen po dobu monkeypatch.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `7e7d6a574b143b5fc47fe2280f05a90bc84e3aa08f071f1827ad86c656cc3f96`.

<a id="symbol-b1ad5ca60ab41e7a"></a>
<a id="symbol-symbol-b1ad5ca60ab41e7a"></a>

### test_odpoved_put_profile_beze_zmeny_tvaru_2026_10_23

`SYMBOL-b1ad5ca60ab41e7a` · zdrojové řádky 218–222 · stav **NEPROVEDENO**.

```python
async def test_odpoved_put_profile_beze_zmeny_tvaru_2026_10_23(client, auth_headers):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje zachování množiny klíčů odpovědi profilu.

**Vstupy a předpoklady:** client/auth_headers a ProfileResponse.model_fields.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** PUT icr10; set(r.json()) musí být shodný se set deklarovaných response fields.

**Vedlejší účinky:** API požadavek proti testové DB.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neporovnává všechny hodnoty/typy, samotný status kód výslovně neassertuje a není úplná kompatibilita všech klientů.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `84d38df83b1ab65a3dfeeab82d8bd5089cc106f215b37ad813407f486f6602df`.

<a id="symbol-adc8b2aaef9bd334"></a>
<a id="symbol-symbol-adc8b2aaef9bd334"></a>

### test_backfill_0104_poctive_valid_from_2026_10_23

`SYMBOL-adc8b2aaef9bd334` · zdrojové řádky 227–256 · stav **NEPROVEDENO**.

```python
async def test_backfill_0104_poctive_valid_from_2026_10_23(db, test_user):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje backfill změněného profilu s neznámou starší účinností.

**Vstupy a předpoklady:** db/test_user; jediný explicitně vložený profil createdt0/updatedt0+3d a načtená migrace 0104.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Raw INSERT a DELETE jeho history; conn.run_sync(_run) zavolá upgrade s náhradním bind; jediný ICR má stav_pri_zavedeni, valid_fromNone, důvod a known_valid_sincet0+3d.

**Vedlejší účinky:** Při skutečném testu raw SQL zápis/výmaz a backfill upgrade v testové DB.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Přes širší docstring se zde neověřuje druhý nezměněný profil. Není to úplná nová instalace nebo celý řetěz Alembic.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `5408aea137ffe58bd5e2a2d84c62f8fcdc6474e6ff181b25dd5d2363ccbb1463`.

<a id="symbol-5df7e3814aa8fb04"></a>
<a id="symbol-symbol-5df7e3814aa8fb04"></a>

### test_backfill_0104_poctive_valid_from_2026_10_23._run

`SYMBOL-5df7e3814aa8fb04` · zdrojové řádky 245–248 · stav **NEPROVEDENO**.

```python
def _run(sync_conn):
```

**Účel:** Zavolá upgrade migrace nad synchronním bindem testové async connection.

**Vstupy a předpoklady:** sync_conn a zachycený modul m.

**Výstup:** None po případném upgrade.

**Postup a rozhodování:** Nahradí m.op novým typem s get_bind staticmethod closure a zavolá m.upgrade.

**Vedlejší účinky:** Při testu skutečný migrační backfill SQL v již existujícím schématu; mění pouze načtený modulový op objekt.

**Chyby a meze:** Výjimky upgrade propagují do run_sync; tato náhrada nepokrývá každou operaci reálného Alembic op.

**Volající a návaznosti:** await conn.run_sync(_run) v backfill testu.

**Životní cyklus:** Stabilní role migration_test_bind_adapter; nepoužívá produkční engine ani vlastní připojení mimo předaný kontext.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `ad8701836ddb78aa830a732a688cd45ad60b34047b8bc5c8b7821d8b15ba67fa`.

<a id="symbol-953c80cee9b2771a"></a>
<a id="symbol-symbol-953c80cee9b2771a"></a>

### test_backfill_0104_poctive_valid_from_2026_10_23._run.lambda#1

`SYMBOL-953c80cee9b2771a` · zdrojové řádky 247–247 · stav **NEPROVEDENO**.

```python
lambda :
```

**Účel:** Vrátí synchronní bind místo Alembic op.get_bind.

**Vstupy a předpoklady:** Zachycený sync_conn; žádné přímé argumenty.

**Výstup:** Tentýž synchronní connection objekt.

**Postup a rozhodování:** Pouhý návrat sync_conn uvnitř staticmethod.

**Vedlejší účinky:** Neotevírá nové spojení.

**Chyby a meze:** Platnost connection odpovídá době run_sync; mimo ni se zde nepoužívá.

**Volající a návaznosti:** Migrace0104._has_table a upgrade přes náhradní op.get_bind.

**Životní cyklus:** Stabilní role migration_bind_provider; nejde o nový produktový DB kontrakt.

SHA-256 celého zdroje: `3e5131cc0fd98f96cc1f31efb1d585b0dc5d5b18eccdc3e4d4710e9f8c3b5163`.
Otisk přesného segmentu: `4655b9716273f6f440444f7c0d88a41f9acb0d30dbbe71445f9c8ee6da4eff57`.

