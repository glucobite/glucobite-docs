# Registr souhlasů a textové pojistky

Čtrnáct definic hlídá rozsah scanneru, výjimky, čitelnost, registr a dvě přesné věty právního podkladu. Aktuální mapa obsahuje osm hodnot True včetně data_donation_cycle; textový výskyt neprokazuje runtime vynucení.

[Rozcestník této reference](README.md) · [Vývojová příručka](../../../vyvoj/testy-darovani-a-historie.md)

## Původ a způsob čtení

Celý zdroj `backend/tests/test_souhlas_slibuje_jen_to_co_kod_dela_2026_09_11.py` odpovídá SHA-256 `e3f3cf5df70993849d6a6fcd38bc07ebe52c1a3e30929fa51a6eb8c528268ae0`. V revizi `aae0f183f` má soubor SHA-256 `735fb0a20b86dacb37f8481ce33b653b230aee954aae4ad6db27959d2c7dd96c` a 407 řádků: commit `700456a50` (19. 11. 2026) přesunul dvě textové kontroly Zásad s pomocnou funkcí a deklarací `_ZASADY` do soukromé části testu mimo veřejný kód a odebral nepoužitý import `re`. Aktuální statické čtení bylo dokončeno 26. října 2026; žádný test, aplikační import, DB, HTTP ani kryptografický scénář nebyl vykonán. Jediný nový pasivní rozbor přesného snímku je uložen v pracovní evidenci; neopakoval starší úspěšný parser.

Zachováno 14 původních ID; tři z nich (pomocná funkce a dva testy) jsou od 19. 11. 2026 mimo veřejný kód. Ve veřejném souboru je 9 test_ definic, zbývající karty jsou fixtures, pomocné funkce, třídy či callbacky. Doplňkové deklarace nejsou další funkce. Starší vykonané výsledky se nepřenášejí na tento nový SHA.

## Přehled definic

- [_prohledavane_adresare](#symbol-67750f5e468e2e23) — Určí dnešní rozsah adresářového textového hledání účelů souhlasu.
- [_vyskyty_v_kodu](#symbol-baf3d2a0745221e0) — Vrátí soubory, které zmiňují daný účel souhlasu mimo známé deklarace.
- [test_kazde_vynechani_adresare_ma_duvod](#symbol-083aa4c12b4d8a63) — Hlídá odůvodnění a aktuálnost výjimek z prohledávání.
- [test_vyjimky_jen_deklarace_jsou_male_a_dolozitelne](#symbol-61f1f760bf82e2b4) — Omezuje seznam souborů, které scanner pokládá pouze za deklaraci.
- [test_zadny_potrebny_adresar_neni_skryty](#symbol-f218a00e119025e0) — Chrání jmenovaná důležitá místa před vypadnutím z rozsahu.
- [test_prohledava_se_i_tasks_a_kazdy_novy_adresar](#symbol-951a8acf5fef2df9) — Výslovně drží tasks a hlavní kódové adresáře ve výsledku scanneru.
- [test_vsechny_soubory_jdou_precist](#symbol-e79276d7344f129d) — Nedovolí scanneru tiše vydat závěr nad nečitelnými zdroji.
- [test_registr_zna_vsechny_ucely_a_zadny_navic](#symbol-2452e2a030895d46) — Synchronizuje rozhodnutí o účelech s produkčním výčtem.
- [test_ucel_oznaceny_jako_vynuceny_je_v_kodu](#symbol-b0f5c0b326fb43c3) — Pro každý účel vedený jako True požaduje alespoň textovou stopu v kódu.
- [test_ucel_oznaceny_jako_nevynuceny_v_kodu_opravdu_neni](#symbol-2899faa77a68ae83) — Upozorní na zastaralou hodnotu False po objevení účelu ve zdrojích.
- [test_zamek_consent_enforced_dokud_neco_neni_vynucene](#symbol-b2a018631f44acb9) — Při přiznaném nevynucovaném účelu blokuje zapnutí globálního vynucování.
- [_zasady_text](#symbol-ce1db539f6a5d8ff) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).
- [test_zasady_netvrdi_ze_nemame_smtp_kdyz_reset_hesla_maily_posila](#symbol-34fc2fdc408538fb) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).
- [test_zasady_netvrdi_ze_neukladame_identifikator_instalace](#symbol-245e5cc50904e317) — Přesunuto do soukromé části testu mimo veřejný kód (commit `700456a50`, 19. 11. 2026).

## Deklarace a nastavení modulu

### _BACKEND

Řádky 55–55; `FIELD-F9-TEST-033`. Typ: Path.

```python
_BACKEND = Path(__file__).resolve().parents[1]
```

**Hodnota a platnost:** Kořen backendu pro scanner účelů.

**Čtení a zápis:** Určuje přímé adresáře a právní cestu od parent.

**Meze:** Scanner není bezpečnostní hranice skutečných API.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

### _NEPROHLEDAVA_SE

Řádky 87–96; `FIELD-F9-TEST-034`. Typ: dict[str,str].

```python
_NEPROHLEDAVA_SE: dict[str, str] = {
    "tests": "testy o kódu MLUVÍ, ⛔ nejsou kód — jinak by se test našel sám",
    "migrations": "historie schématu; ⛔ vynucení souhlasu se v migraci nedělá",
    "scripts": "jednorázové nástroje pouštěné ručně, ⛔ ne produkční cesta",
    "static": "obrázky a CSS",
    "locales": "překlady",
    "venv": "cizí knihovny (jméno bez tečky)",
    "__pycache__": "generované",
    "htmlcov": "výstup pokrytí",
}
```

**Hodnota a platnost:** Osm konkrétních vynechaných kořenových adresářů s důvody.

**Čtení a zápis:** _prohledavane_adresare filtruje tyto názvy; testy ověřují důvod a existenci s výjimkami.

**Meze:** Neřeší pravdivost důvodu ani všechny vnořené cesty.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

### _PRESKOCIT_SKRYTE

Řádky 107–107; `FIELD-F9-TEST-035`. Typ: bool.

```python
_PRESKOCIT_SKRYTE = True
```

**Hodnota a platnost:** True zapne vynechání skrytých přímých podadresářů.

**Čtení a zápis:** Čte jej _prohledavane_adresare.

**Meze:** Další rglob tím automaticky nevylučuje vnořené skryté podadresáře.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

### _JEN_DEKLARACE

Řádky 116–120; `FIELD-F9-TEST-036`. Typ: dict[str,str].

```python
_JEN_DEKLARACE: dict[str, str] = {
    "models/consent_purpose.py": (
        "výčet `ConsentPurpose` — jména účelů tu MUSÍ být, ⛔ nic nevynucuje"
    ),
}
```

**Hodnota a platnost:** Jediná výjimka models/consent_purpose.py, která jen deklaruje účely.

**Čtení a zápis:** Scanner přesnou relativní cestu vynechá.

**Meze:** Strop tří a zákaz prefixů neprokazují, že každý vynechaný soubor skutečně jen deklaruje.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

### VYNUCUJE_KOD

Řádky 138–163; `FIELD-F9-TEST-037`. Typ: dict[str,bool].

```python
VYNUCUJE_KOD: dict[str, bool] = {
    "care_analytics": True,           # require_consent na glucose/insulin/meal_events
    "model_training": True,           # consent_data_gate → jen granted účty
    "labs_docs_processing": True,     # routers/labs.py
    # ✅ 14. 9. 2026 (AUD-07 část 2): dexcom/libre `connect`, oura `login-url`
    # + obojí `sync`, garmin `connect`/`sync`/`backfill`/`aggregate-daily`/
    # `push-data`, health_connect `daily` + `heart-rate-batch`.
    # ⭐ A hlavně: odvolání teď opravdu ZASTAVÍ sběr
    # (`services/integrations_disconnect.py`) — zámek na routeru by
    # nestačil, protože úlohy v `tasks/` žádný HTTP požadavek nemají.
    "third_party_integrations": True,
    "crash_reports": True,            # routers/crash_report.py
    "analytics_diagnostics": True,    # utils/diagnostics_consent (fail-closed)
    "data_donation": True,            # services/donation/souhlas.py (fail-closed, F9 23. 10. 2026)
    "data_donation_cycle": True,      # services/donation/souhlas.ma_souhlas_cyklu (F9-M 25. 10. 2026)
    # 18. 9. 2026: `report_sharing` tu byl od 14. 9. a ⛔ UŽ TU NENÍ.
    # ⛔ Nesmazal se proto, že by se přestalo hlídat vydání odkazu ven —
    # ⭐ hlídá se dál, jen ⛔ už ne souhlasem: majitel rozhodl, že se sdílení
    # potvrzuje POKAŽDÉ znovu (potvrzení úkonu), ⛔ ne trvalým přepínačem.
    # ⇒ Účel zmizel z `ConsentPurpose`, brána je `_potvrzeni_sdileni`
    # v `routers/export_report.py`. Pojistky na ni:
    #   tests/test_sdileni_ven_je_za_potvrzenim_2026_09_18.py
    #   tests/test_alarmova_cesta_neni_za_zamkem_2026_09_14.py
    # ⛔ Vrátit sem řádek smí JEN ten, kdo současně vrátí účel DO výčtu
    # A napíše mu text — jinak vznikne souhlas, který nikdo neviděl.
}
```

Značky z komentářů kódu jsou v citacích vynechané.

**Hodnota a platnost:** Osm současných účelů má True, včetně data_donation_cycle.

**Čtení a zápis:** Parametrizace True má osm vstupů, False žádný; zámek proto nyní časně vrací.

**Meze:** Je to ruční deklarace opřená o lexikální výskyty, nikoli důkaz runtime vynucení.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

### _ZASADY

Deklarace je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód; veřejný soubor ji nemá.

## Jednotlivé definice

<a id="symbol-67750f5e468e2e23"></a>
<a id="symbol-symbol-67750f5e468e2e23"></a>

### _prohledavane_adresare

`SYMBOL-67750f5e468e2e23` · zdrojové řádky 123–134 · stav **NEPROVEDENO**.

```python
def _prohledavane_adresare() -> list[Path]:
```

**Účel:** Určí dnešní rozsah adresářového textového hledání účelů souhlasu.

**Vstupy a předpoklady:** Kořen backendu, seznam výjimek a přepínač přeskočení skrytých adresářů.

**Výstup:** Seřazený list Path bez skrytých a jmenovitě vyloučených přímých podadresářů.

**Postup a rozhodování:** Iteruje přímé děti backendu, ponechá adresáře a aplikuje oba filtry. Nový běžný adresář se zahrne automaticky.

**Vedlejší účinky:** Čte adresářový seznam; nic nezapisuje.

**Chyby a meze:** iterdir může vyhodit I/O chybu. Filtr skrytých adresářů se uplatní jen na přímé děti backendu; následné rglob může projít vnořený skrytý podadresář.

**Volající a návaznosti:** _vyskyty_v_kodu a testy rozsahu i čitelnosti.

**Životní cyklus:** Pomocník jedné inventury, nikoli bezpečnostní hranice aplikace; pravidlo o skrytých cestách hlídá jen jmenované adresáře.

SHA-256 celého zdroje: `e3f3cf5df70993849d6a6fcd38bc07ebe52c1a3e30929fa51a6eb8c528268ae0`.
Otisk přesného segmentu: `09a17b39efb0e7c8a3a66759c2ecf9e9011b93f2de302b0e1e707c75c6c6363b`.

<a id="symbol-baf3d2a0745221e0"></a>
<a id="symbol-symbol-baf3d2a0745221e0"></a>

### _vyskyty_v_kodu

`SYMBOL-baf3d2a0745221e0` · zdrojové řádky 166–200 · stav **NEPROVEDENO**.

```python
def _vyskyty_v_kodu(ucel: str) -> list[str]:
```

**Účel:** Vrátí soubory, které zmiňují daný účel souhlasu mimo známé deklarace.

**Vstupy a předpoklady:** ucel jako řetězec; soubory *.py v zahrnutých adresářích a přímo v backendu.

**Výstup:** List relativních cest obsahujících předaný řetězec ucel nebo jeho upper variantu. Helper vstup sám nepřevádí na malá písmena.

**Postup a rozhodování:** Rekurzivně vyhledá Python soubory, přeskočí přesné cesty deklarací, čte UTF-8 a hledá podřetězce včetně komentářů.

**Vedlejší účinky:** Čte zdrojové soubory; bez importu a zápisu.

**Chyby a meze:** OSError a UnicodeDecodeError při jednotlivém čtení přeskočí; samostatný test čitelnosti má takové vynechání odhalit.

**Volající a návaznosti:** Oba parametrizované testy vynucovaných a nevynucovaných účelů.

**Životní cyklus:** Výskyt textu je stopa k ruční kontrole. Neprokazuje dosažitelnost větve, skutečné vynucování ani zastavení sběru.

SHA-256 celého zdroje: `e3f3cf5df70993849d6a6fcd38bc07ebe52c1a3e30929fa51a6eb8c528268ae0`.
Otisk přesného segmentu: `56e55e566f076249f971b167f2f8e1d2276bcc25fc8535fad17b6dfcbdf74f23`.

<a id="symbol-083aa4c12b4d8a63"></a>
<a id="symbol-symbol-083aa4c12b4d8a63"></a>

### test_kazde_vynechani_adresare_ma_duvod

`SYMBOL-083aa4c12b4d8a63` · zdrojové řádky 203–233 · stav **NEPROVEDENO**.

```python
def test_kazde_vynechani_adresare_ma_duvod():
```

**Účel:** Hlídá odůvodnění a aktuálnost výjimek z prohledávání.

**Vstupy a předpoklady:** _NEPROHLEDAVA_SE a skutečná existence cest.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Každému důvodu vyžaduje neprázdný strip; kromě __pycache__, venv a htmlcov nesmí výjimka ukazovat na chybějící cestu.

**Vedlejší účinky:** Čte existenci cest.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nezjišťuje věcnou správnost napsaného důvodu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `e3f3cf5df70993849d6a6fcd38bc07ebe52c1a3e30929fa51a6eb8c528268ae0`.
Otisk přesného segmentu: `8b37db9a2d2c28f96b112775e2b23577fffddeccf7f21de86c554fce432b42ce`.

<a id="symbol-61f1f760bf82e2b4"></a>
<a id="symbol-symbol-61f1f760bf82e2b4"></a>

### test_vyjimky_jen_deklarace_jsou_male_a_dolozitelne

`SYMBOL-61f1f760bf82e2b4` · zdrojové řádky 236–258 · stav **NEPROVEDENO**.

```python
def test_vyjimky_jen_deklarace_jsou_male_a_dolozitelne():
```

**Účel:** Omezuje seznam souborů, které scanner pokládá pouze za deklaraci.

**Vstupy a předpoklady:** _JEN_DEKLARACE, aktuálně models/consent_purpose.py.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Vyžaduje nejvýše tři položky, neprázdný důvod, existenci souboru a zákaz prefixů routers/, services/ a tasks/.

**Vedlejší účinky:** Čte metadata cest.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nevyhodnocuje obsah deklarace a nepokrývá každou možnou cestu vynucování.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `e3f3cf5df70993849d6a6fcd38bc07ebe52c1a3e30929fa51a6eb8c528268ae0`.
Otisk přesného segmentu: `503fadb5b83d132061ae26fc4696f7dbafb069639426be1fd0a3345e6c73d87a`.

<a id="symbol-f218a00e119025e0"></a>
<a id="symbol-symbol-f218a00e119025e0"></a>

### test_zadny_potrebny_adresar_neni_skryty

`SYMBOL-f218a00e119025e0` · zdrojové řádky 261–279 · stav **NEPROVEDENO**.

```python
def test_zadny_potrebny_adresar_neni_skryty():
```

**Účel:** Chrání jmenovaná důležitá místa před vypadnutím z rozsahu.

**Vstupy a předpoklady:** Osm názvů routers, services, utils, tasks, models, repositories, middleware a schemas.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Každý musí existovat jako adresář a jmenovaný název nesmí začínat tečkou.

**Vedlejší účinky:** Čte metadata cest.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neodhalí přesun části kódu do libovolného nového skrytého podadresáře.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `e3f3cf5df70993849d6a6fcd38bc07ebe52c1a3e30929fa51a6eb8c528268ae0`.
Otisk přesného segmentu: `027343eafb252c1b0c79359b6a375fcdfabdc3f2c957739160f7bbfcc8d6fee3`.

<a id="symbol-951a8acf5fef2df9"></a>
<a id="symbol-symbol-951a8acf5fef2df9"></a>

### test_prohledava_se_i_tasks_a_kazdy_novy_adresar

`SYMBOL-951a8acf5fef2df9` · zdrojové řádky 282–302 · stav **NEPROVEDENO**.

```python
def test_prohledava_se_i_tasks_a_kazdy_novy_adresar():
```

**Účel:** Výslovně drží tasks a hlavní kódové adresáře ve výsledku scanneru.

**Vstupy a předpoklady:** Výsledek _prohledavane_adresare.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Kontroluje tasks a dalších pět názvů routers/services/utils/models/repositories.

**Vedlejší účinky:** Čte seznam adresářů.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Název testu neznamená ověření každého budoucího adresáře samostatným případem.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `e3f3cf5df70993849d6a6fcd38bc07ebe52c1a3e30929fa51a6eb8c528268ae0`.
Otisk přesného segmentu: `1e743a3df09e7343cb4e7f36a75d7a7eb46dc33f06954b709d88aa2bb4706129`.

<a id="symbol-e79276d7344f129d"></a>
<a id="symbol-symbol-e79276d7344f129d"></a>

### test_vsechny_soubory_jdou_precist

`SYMBOL-e79276d7344f129d` · zdrojové řádky 305–326 · stav **NEPROVEDENO**.

```python
def test_vsechny_soubory_jdou_precist():
```

**Účel:** Nedovolí scanneru tiše vydat závěr nad nečitelnými zdroji.

**Vstupy a předpoklady:** Všechny *.py z vybraných adresářů a kořene backendu.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Zkusí každé UTF-8 čtení, shromáždí relativní cestu a typ OSError/UnicodeDecodeError, vyžaduje prázdný seznam.

**Vedlejší účinky:** Čte celé příslušné soubory.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje syntaxi, importovatelnost ani správnost kódu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `e3f3cf5df70993849d6a6fcd38bc07ebe52c1a3e30929fa51a6eb8c528268ae0`.
Otisk přesného segmentu: `7d31040fcb7120ed7b70abb9067a633701f7ac7383e717fd49a62b2243c1cba4`.

<a id="symbol-2452e2a030895d46"></a>
<a id="symbol-symbol-2452e2a030895d46"></a>

### test_registr_zna_vsechny_ucely_a_zadny_navic

`SYMBOL-2452e2a030895d46` · zdrojové řádky 329–348 · stav **NEPROVEDENO**.

```python
def test_registr_zna_vsechny_ucely_a_zadny_navic():
```

**Účel:** Synchronizuje rozhodnutí o účelech s produkčním výčtem.

**Vstupy a předpoklady:** CONSENT_PURPOSES a klíče VYNUCUJE_KOD.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Porovná množiny účelů s klíči VYNUCUJE_KOD a odmítne chybějící i nadbytečné položky. Současný registr obsahuje osm účelů včetně data_donation a data_donation_cycle.

**Vedlejší účinky:** Bez vlastní změny stavu; importy při skutečném běhu podléhají conftest.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Rovnost názvů neposuzuje správnost jednotlivých hodnot True.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `e3f3cf5df70993849d6a6fcd38bc07ebe52c1a3e30929fa51a6eb8c528268ae0`.
Otisk přesného segmentu: `979d4de8ef2429d629a4ad14fb83e84769a2662ce2a545672a6209294775bf29`.

<a id="symbol-b0f5c0b326fb43c3"></a>
<a id="symbol-symbol-b0f5c0b326fb43c3"></a>

### test_ucel_oznaceny_jako_vynuceny_je_v_kodu

`SYMBOL-b0f5c0b326fb43c3` · zdrojové řádky 352–362 · stav **NEPROVEDENO**.

```python
def test_ucel_oznaceny_jako_vynuceny_je_v_kodu(ucel: str):
```

Dekorátory ve zdroji:

```python
@pytest.mark.parametrize('ucel', sorted((u for u, v in VYNUCUJE_KOD.items() if v)))
```

**Účel:** Pro každý účel vedený jako True požaduje alespoň textovou stopu v kódu.

**Vstupy a předpoklady:** Parametr ucel z osmi současných True položek registru; přesná parametrizace je v dekorátoru.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Zavolá scanner a požaduje neprázdné nalezy.

**Vedlejší účinky:** Čte zdroje přes scanner.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Komentář i nepoužitá větev mohou podmínku splnit; nejde o důkaz skutečné bezpečnostní brány.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Parametrizace deklarovaná dekorátorem, nikoli samostatné nové funkce. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `e3f3cf5df70993849d6a6fcd38bc07ebe52c1a3e30929fa51a6eb8c528268ae0`.
Otisk přesného segmentu: `28e435c15ec91d9f05b2dd514cbd6e4c16e3218ad0afdb4d7aa3b21dfdd72321`.

<a id="symbol-2899faa77a68ae83"></a>
<a id="symbol-symbol-2899faa77a68ae83"></a>

### test_ucel_oznaceny_jako_nevynuceny_v_kodu_opravdu_neni

`SYMBOL-2899faa77a68ae83` · zdrojové řádky 366–378 · stav **NEPROVEDENO**.

```python
def test_ucel_oznaceny_jako_nevynuceny_v_kodu_opravdu_neni(ucel: str):
```

Dekorátory ve zdroji:

```python
@pytest.mark.parametrize('ucel', sorted((u for u, v in VYNUCUJE_KOD.items() if not v)))
```

**Účel:** Upozorní na zastaralou hodnotu False po objevení účelu ve zdrojích.

**Vstupy a předpoklady:** Parametr ucel z False položek registru.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Vyžaduje prázdné nalezy; při výskytu žádá ručně rozhodnout, zda je to skutečné vynucení.

**Vedlejší účinky:** Čte zdroje jen při existujících parametrech.

**Chyby a meze:** Současných osm položek má True, proto parametrizace False nemá případy. Není to osm vykonaných záporných testů. Případné budoucí neprázdné parametry by vyžadovaly prázdné nalezy.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Parametrizace deklarovaná dekorátorem, nikoli samostatné nové funkce. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `e3f3cf5df70993849d6a6fcd38bc07ebe52c1a3e30929fa51a6eb8c528268ae0`.
Otisk přesného segmentu: `e822316f6545e53171adf44dbb934b9cc9c86d1719e52bd3f039e0f44dcddfd2`.

<a id="symbol-b2a018631f44acb9"></a>
<a id="symbol-symbol-b2a018631f44acb9"></a>

### test_zamek_consent_enforced_dokud_neco_neni_vynucene

`SYMBOL-b2a018631f44acb9` · zdrojové řádky 381–402 · stav **NEPROVEDENO**.

```python
def test_zamek_consent_enforced_dokud_neco_neni_vynucene():
```

**Účel:** Při přiznaném nevynucovaném účelu blokuje zapnutí globálního vynucování.

**Vstupy a předpoklady:** VYNUCUJE_KOD a settings.consent_enforced.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Sestaví False účely. Je-li seznam prázdný, okamžitě vrátí; jinak vyžaduje doslovné is False.

**Vedlejší účinky:** Čte konfiguraci; nepřepíná ji.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Dnešní samé True znamenají časný návrat. Test proto nedokládá dnešní skutečné nastavení CONSENT_ENFORCED.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `e3f3cf5df70993849d6a6fcd38bc07ebe52c1a3e30929fa51a6eb8c528268ae0`.
Otisk přesného segmentu: `417a225193f596dd11486c33ddedbaa86421d7e4b0d4dbb4e816ecf1adb3709d`.

<a id="symbol-ce1db539f6a5d8ff"></a>
<a id="symbol-symbol-ce1db539f6a5d8ff"></a>

### _zasady_text

**ID:** `SYMBOL-ce1db539f6a5d8ff` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_souhlas_slibuje_jen_to_co_kod_dela_2026_09_11.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-34fc2fdc408538fb"></a>
<a id="symbol-symbol-34fc2fdc408538fb"></a>

### test_zasady_netvrdi_ze_nemame_smtp_kdyz_reset_hesla_maily_posila

**ID:** `SYMBOL-34fc2fdc408538fb` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_souhlas_slibuje_jen_to_co_kod_dela_2026_09_11.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-245e5cc50904e317"></a>
<a id="symbol-symbol-245e5cc50904e317"></a>

### test_zasady_netvrdi_ze_neukladame_identifikator_instalace

**ID:** `SYMBOL-245e5cc50904e317` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_souhlas_slibuje_jen_to_co_kod_dela_2026_09_11.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

