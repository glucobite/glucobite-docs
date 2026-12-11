# Účel data_donation a jeho brána

Sedm testových definic kontroluje účel data_donation, jeho vlastní text verze 7 (od RUN10 13. 11. 2026 bez označení NÁVRH; účel data_donation_cycle má vlastní verzi 6), politiku opětovného souhlasu, dvě náhradní služby a DB seed. Náhrady a jejich metody mají samostatné karty.

[Rozcestník této reference](README.md) · [Vývojová příručka](../../../vyvoj/testy-darovani-a-historie.md)

## Původ a způsob čtení

Celý zdroj `backend/tests/test_f9_souhlas_darovani_2026_10_23.py` odpovídá SHA-256 `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8` (stav `4d7f4258e`, na HEAD `9e87a7f90` beze změny). Commit `4d7f4258e` (RUN10, 13. 11. 2026) změnil tři těla: verze účelu data_donation je 7, text souhlasu nesmí obsahovat označení NÁVRH a seed hledá verzi 7. Ostatní definice jsou textově shodné, posunuté o jeden až devět řádků. Backend 1.55.1 (`d240ba394`, nasazen 12. 11. 2026) obsahoval předchozí snímek `ed6fc841…` s verzí 6. Commit `4d7f4258e` je předkem revize `30149fb0c` backendu 1.55.2, nasazeného 16. 11. 2026, a je i v revizi `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026. Aktuální statické čtení bylo dokončeno 26. října 2026, změny RUN10 přečteny 13. listopadu 2026; žádný test, aplikační import, DB, HTTP ani kryptografický scénář nebyl vykonán. Jediný nový pasivní rozbor přesného snímku je uložen v pracovní evidenci; neopakoval starší úspěšný parser.

Zachováno 17 původních ID. Počet test_ definic je 7, zbývající karty jsou fixtures, pomocné funkce, třídy či callbacky. Doplňkové deklarace nejsou další funkce. Starší vykonané výsledky se nepřenášejí na tento nový SHA.

## Přehled definic

- [test_ucel_existuje_a_ma_text_2026_10_23](#symbol-fc50619201e12bc0) — Specifikuje souhlasový účel darování a jeho vlastní zdrojovou verzi 7.
- [test_text_je_pracovni_a_poctivy_2026_10_23](#symbol-bebdee45fe4b7008) — Specifikuje vybrané povinné a zakázané formulace textu souhlasu s darováním; název testu zůstal z doby pracovního textu.
- [test_reconsent_politika_zna_ucel_2026_10_23](#symbol-7a68151b98f11519) — Specifikuje zařazení darování mezi účely, které smějí být po lhůtě zastaveny.
- [test_docstring_rika_pseudonymizovanych_2026_10_23](#symbol-e2bc53fcd3eab72f) — Specifikuje terminologii zdrojového výčtu účelů.
- [test_brana_je_fail_closed_2026_10_23](#symbol-df6b0cb466e13193) — Specifikuje odmítnutí darování při vybrané chybě kontroly souhlasu.
- [test_brana_je_fail_closed_2026_10_23._Rozbita](#symbol-f4a3a2c78871eac0) — Nahradí kontrolní službu chybující variantou.
- [test_brana_je_fail_closed_2026_10_23._Rozbita.__init__](#symbol-8d10c16700890145) — Přijme DB argument bez jeho použití.
- [test_brana_je_fail_closed_2026_10_23._Rozbita.has_consent](#symbol-cb3e4674d10df39d) — Simuluje chybu závislosti pro fail-closed větev.
- [test_brana_nezavisi_na_consent_enforced_2026_10_23](#symbol-874b684412dd7faa) — Specifikuje nezávislost F9 odmítnutí na obecném přepínači souhlasů.
- [test_brana_nezavisi_na_consent_enforced_2026_10_23._Bez](#symbol-1a3992fbe81645f7) — Nahradí kontrolní službu vždy odmítající variantou.
- [test_brana_nezavisi_na_consent_enforced_2026_10_23._Bez.__init__](#symbol-85ccd7810ef01f93) — Přijme syntetický session vstup odmítající služby.
- [test_brana_nezavisi_na_consent_enforced_2026_10_23._Bez.has_consent](#symbol-875a5a63ef4e8f15) — Vrátí zamítnutý souhlas pro test nezávislosti přepínače.
- [test_seed_pri_startu_vyrobi_radek_a_g7_ok_2026_10_23](#symbol-2fa733c1d723387e) — Specifikuje zajištění zdrojového textu v testové tabulce consent_versions.
- [test_seed_pri_startu_vyrobi_radek_a_g7_ok_2026_10_23._Sf](#symbol-4c93074ef34a94a2) — Předá sdílenou testovací session startup seed službě.
- [test_seed_pri_startu_vyrobi_radek_a_g7_ok_2026_10_23._Sf.__call__](#symbol-22433070563973a1) — Vrátí seed factory adaptér.
- [test_seed_pri_startu_vyrobi_radek_a_g7_ok_2026_10_23._Sf.__aenter__](#symbol-e8cb4aab8468aece) — Vydá zachycenou DB session pro kontrolu/seeding.
- [test_seed_pri_startu_vyrobi_radek_a_g7_ok_2026_10_23._Sf.__aexit__](#symbol-fe082882c80ea517) — Ponechá seed výjimku běžnému zpracování.

## Deklarace a nastavení modulu

### BACKEND

Řádky 19–19; `FIELD-F9-TEST-022`. Typ: Path.

```python
BACKEND = Path(__file__).resolve().parents[1]
```

**Hodnota a platnost:** Kořen backendu podle parents[1].

**Čtení a zápis:** Souhlasové testy čtou veřejný katalog a zdroj modelu.

**Meze:** Závisí na umístění souboru, nepracuje s aktuálním pracovním adresářem.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

## Jednotlivé definice

<a id="symbol-fc50619201e12bc0"></a>
<a id="symbol-symbol-fc50619201e12bc0"></a>

### test_ucel_existuje_a_ma_text_2026_10_23

`SYMBOL-fc50619201e12bc0` · zdrojové řádky 22–29 · stav **NEPROVEDENO**.

```python
def test_ucel_existuje_a_ma_text_2026_10_23():
```

**Účel:** Specifikuje souhlasový účel darování a jeho vlastní zdrojovou verzi 7.

**Vstupy a předpoklady:** ConsentPurpose, CONSENT_PURPOSE_SET a consent_katalog.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Vyžaduje data_donation, členství v CONSENT_PURPOSE_SET, ma_text True a verze_ucelu 7 (od RUN10 13. 11. 2026, dřív 6). Ostatní účely nepřebírají automaticky tuto vlastní verzi.

**Vedlejší účinky:** Přes katalog čte zdrojové texty; vlastní tělo nepotřebuje DB dotaz.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není to důkaz seedu konkrétní databáze, uděleného souhlasu nebo právního schválení textu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `34d3a40acf5126e6f1aec50ec9996de858f0aec2e94ffd0718aa5064e64dc3bf`.

<a id="symbol-bebdee45fe4b7008"></a>
<a id="symbol-symbol-bebdee45fe4b7008"></a>

### test_text_je_pracovni_a_poctivy_2026_10_23

`SYMBOL-bebdee45fe4b7008` · zdrojové řádky 32–52 · stav **NEPROVEDENO**.

```python
def test_text_je_pracovni_a_poctivy_2026_10_23():
```

**Účel:** Specifikuje vybrané povinné a zakázané formulace textu souhlasu s darováním; název testu zůstal z doby pracovního textu.

**Vstupy a předpoklady:** backend/consent_texts.json, cs.data_donation a _meta.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Položka cs.data_donation má vlastní version 7. Meta obsahuje klíče data_donation_pracovni_text_2026_10_23 a data_donation_navrh_2026_10_25; body obsahuje pseudonymizaci, automatické odesílání jednou denně, dospělost, odvolání a názvy jídel. Vyžaduje formulaci o nepřenášení data narození ani roku a zakazuje staré tvrzení, že server nic neodesílá. Od RUN10 (13. 11. 2026) titulek ani tělo nesmějí obsahovat NÁVRH, „[doplní“, „advokát“ ani „@glucobite.app“, tělo musí obsahovat „nejdéle 24 měsíců“ a cs.data_donation_cycle má vlastní version 6 a titulek ani tělo bez NÁVRH.

**Vedlejší účinky:** Zdrojové JSON čtení.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Kontrola substringů není posouzení pravdivosti všech vět, skutečné instalace ani právní revize.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `52c1ad282dbc5c2c6eabded379bb0e9e072a40559aff13349377cbcc21d47921`.

<a id="symbol-7a68151b98f11519"></a>
<a id="symbol-symbol-7a68151b98f11519"></a>

### test_reconsent_politika_zna_ucel_2026_10_23

`SYMBOL-7a68151b98f11519` · zdrojové řádky 55–58 · stav **NEPROVEDENO**.

```python
def test_reconsent_politika_zna_ucel_2026_10_23():
```

**Účel:** Specifikuje zařazení darování mezi účely, které smějí být po lhůtě zastaveny.

**Vstupy a předpoklady:** reconsent_policy.prehled.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** U data_donation vyžaduje smi_se_zastavitTrue a důvod bez sentinel slova nikdo.

**Vedlejší účinky:** Pouze sestavení přehledu v paměti.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neprověřuje konkrétní účet, běžící deadline nebo stav příznaku reconsent_zastavit_po_lhute.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `18c572af47b9e364de5d12d56c191df98941738198499f6ffb4df3e05cb58493`.

<a id="symbol-e2bc53fcd3eab72f"></a>
<a id="symbol-symbol-e2bc53fcd3eab72f"></a>

### test_docstring_rika_pseudonymizovanych_2026_10_23

`SYMBOL-e2bc53fcd3eab72f` · zdrojové řádky 61–64 · stav **NEPROVEDENO**.

```python
def test_docstring_rika_pseudonymizovanych_2026_10_23():
```

**Účel:** Specifikuje terminologii zdrojového výčtu účelů.

**Vstupy a předpoklady:** Text models/consent_purpose.py.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Zakáže doslovné (anonymizovaných) a vyžaduje (pseudonymizovaných).

**Vedlejší účinky:** Pouze zdrojové čtení.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neposuzuje anonymitu celého datasetu nebo všech UI textů; kontroluje dvě konkrétní fráze.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `835ef2033d9b92b307f7ed3e2228381af7ecafb111e5a29d1ae92b7ed6aa00df`.

<a id="symbol-df6b0cb466e13193"></a>
<a id="symbol-symbol-df6b0cb466e13193"></a>

### test_brana_je_fail_closed_2026_10_23

`SYMBOL-df6b0cb466e13193` · zdrojové řádky 68–79 · stav **NEPROVEDENO**.

```python
async def test_brana_je_fail_closed_2026_10_23(monkeypatch):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Specifikuje odmítnutí darování při vybrané chybě kontroly souhlasu.

**Vstupy a předpoklady:** monkeypatch ConsentService→lokální _Rozbita, object() místo db, uid1.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** ma_souhlas_darovani musí vrátitFalse po RuntimeError z has_consent.

**Vedlejší účinky:** Změna reference služby, varovný log a syntetická výjimka; žádná vlastní DB.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje každý možný druh chyby, BaseException nebo skutečný výpadek databáze.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `45d70f44b7e575d5aa956c63c97e4cea1a0892025ce9befa218dd5c81b4c1443`.

<a id="symbol-f4a3a2c78871eac0"></a>
<a id="symbol-symbol-f4a3a2c78871eac0"></a>

### test_brana_je_fail_closed_2026_10_23._Rozbita

`SYMBOL-f4a3a2c78871eac0` · zdrojové řádky 71–76 · stav **NEPROVEDENO**.

```python
class _Rozbita:
```

**Účel:** Nahradí kontrolní službu chybující variantou.

**Vstupy a předpoklady:** Konstrukční _db a libovolné argumenty has_consent.

**Výstup:** Instance falešné služby.

**Postup a rozhodování:** Konstruktor nic neuloží; has_consent vyvolá RuntimeError.

**Vedlejší účinky:** Žádná vlastní DB.

**Chyby a meze:** Je to zvolená testová chyba, nikoli důkaz skutečného výpadku.

**Volající a návaznosti:** Monkeypatch souhlas.ConsentService v test_brana_je_fail_closed.

**Životní cyklus:** Lokální typ žije během jednoho testu.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `d2b570a68d226fc1ffa88320ad9f9aa635e4e453366fb0d0f80c1d224f8123da`.

<a id="symbol-8d10c16700890145"></a>
<a id="symbol-symbol-8d10c16700890145"></a>

### test_brana_je_fail_closed_2026_10_23._Rozbita.__init__

`SYMBOL-8d10c16700890145` · zdrojové řádky 72–73 · stav **NEPROVEDENO**.

```python
def __init__(self, _db):
```

**Účel:** Přijme DB argument bez jeho použití.

**Vstupy a předpoklady:** self a _db.

**Výstup:** Vrátí None jako běžný konstruktor; žádné DB spojení nevytvoří.

**Postup a rozhodování:** Tělo je pouze pass. Argument _db ignoruje a nevytváří vlastní stav.

**Vedlejší účinky:** Žádný vlastní stav nebo spojení.

**Chyby a meze:** Nevaliduje typ db ani prostředí.

**Volající a návaznosti:** Konstrukce fake ConsentService uvnitř ma_souhlas_darovani.

**Životní cyklus:** Synchronní testový adaptér před asynchronní kontrolou.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `b568337c3e28d08ba86af41700f98da91fa68be4162e39238ca2c40e6c7df05a`.

<a id="symbol-cb3e4674d10df39d"></a>
<a id="symbol-symbol-cb3e4674d10df39d"></a>

### test_brana_je_fail_closed_2026_10_23._Rozbita.has_consent

`SYMBOL-cb3e4674d10df39d` · zdrojové řádky 75–76 · stav **NEPROVEDENO**.

```python
async def has_consent(self, *_a):
```

**Účel:** Simuluje chybu závislosti pro fail-closed větev.

**Vstupy a předpoklady:** self a variadické ignorované argumenty.

**Výstup:** Žádný běžný návrat.

**Postup a rozhodování:** Async raise RuntimeError DB pryč.

**Vedlejší účinky:** Jen syntetická výjimka.

**Chyby a meze:** F9 brána ji má zachytit a vrátitFalse; metoda sama ji nechytá.

**Volající a návaznosti:** ma_souhlas_darovani přes testový monkeypatch.

**Životní cyklus:** Stabilní role consent_check_error_simulation; nic při dokumentování neproběhlo.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `265d1c6103267f03165e991ddbf11bf3e6c9bb188ff209b43d94d1586c510cd4`.

<a id="symbol-874b684412dd7faa"></a>
<a id="symbol-symbol-874b684412dd7faa"></a>

### test_brana_nezavisi_na_consent_enforced_2026_10_23

`SYMBOL-874b684412dd7faa` · zdrojové řádky 83–98 · stav **NEPROVEDENO**.

```python
async def test_brana_nezavisi_na_consent_enforced_2026_10_23(monkeypatch):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Specifikuje nezávislost F9 odmítnutí na obecném přepínači souhlasů.

**Vstupy a předpoklady:** consent_enforcedFalse a fake ConsentService, který vracíFalse.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** F9 brána zůstaneFalse a text souhlas.py nesmí obsahovat require_consent(.

**Vedlejší účinky:** Monkeypatch settings a služby; čtení zdrojového souboru.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Substring absence není úplný dependency důkaz; test neověřuje konkrétního uživatele v DB.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `c4a0476619b46d0811a0546688fcdfb6114579d63a9b1c7ee54192249b599104`.

<a id="symbol-1a3992fbe81645f7"></a>
<a id="symbol-symbol-1a3992fbe81645f7"></a>

### test_brana_nezavisi_na_consent_enforced_2026_10_23._Bez

`SYMBOL-1a3992fbe81645f7` · zdrojové řádky 87–92 · stav **NEPROVEDENO**.

```python
class _Bez:
```

**Účel:** Nahradí kontrolní službu vždy odmítající variantou.

**Vstupy a předpoklady:** Konstrukční _db a volání has_consent.

**Výstup:** Instance falešné služby.

**Postup a rozhodování:** Konstruktor je prázdný, asynchronní kontrola vracíFalse.

**Vedlejší účinky:** Žádná skutečná DB.

**Chyby a meze:** Nezkouší has_consent s grantedTrue ani reconsent stavy.

**Volající a návaznosti:** Monkeypatch ve větvi consent_enforcedFalse.

**Životní cyklus:** Lokální typ izolovaný monkeypatch fixture.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `f1dd3869b286592da83c7e13b2c1bf8da8fe660783bbf7202eb6f794592161c7`.

<a id="symbol-85ccd7810ef01f93"></a>
<a id="symbol-symbol-85ccd7810ef01f93"></a>

### test_brana_nezavisi_na_consent_enforced_2026_10_23._Bez.__init__

`SYMBOL-85ccd7810ef01f93` · zdrojové řádky 88–89 · stav **NEPROVEDENO**.

```python
def __init__(self, _db):
```

**Účel:** Přijme syntetický session vstup odmítající služby.

**Vstupy a předpoklady:** self a _db.

**Výstup:** Vrátí None jako běžný konstruktor; žádné DB spojení nevytvoří.

**Postup a rozhodování:** Tělo je pouze pass. Argument _db ignoruje a nevytváří vlastní stav.

**Vedlejší účinky:** Žádný stav nebo zápis.

**Chyby a meze:** Nemá vlastní validaci.

**Volající a návaznosti:** Konstrukce služby v ma_souhlas_darovani.

**Životní cyklus:** Pouze adaptuje konstrukční signaturu ConsentService.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `b568337c3e28d08ba86af41700f98da91fa68be4162e39238ca2c40e6c7df05a`.

<a id="symbol-875a5a63ef4e8f15"></a>
<a id="symbol-symbol-875a5a63ef4e8f15"></a>

### test_brana_nezavisi_na_consent_enforced_2026_10_23._Bez.has_consent

`SYMBOL-875a5a63ef4e8f15` · zdrojové řádky 91–92 · stav **NEPROVEDENO**.

```python
async def has_consent(self, *_a):
```

**Účel:** Vrátí zamítnutý souhlas pro test nezávislosti přepínače.

**Vstupy a předpoklady:** self a variadické argumenty.

**Výstup:** Po await vždy vrátí False jako náhradu chybějícího výslovného souhlasu.

**Postup a rozhodování:** Bezpodmínečný asynchronní návratFalse.

**Vedlejší účinky:** Žádný vlastní DB účinek.

**Chyby a meze:** Nevyjadřuje skutečný uložený souhlas osoby.

**Volající a návaznosti:** F9 brána přes monkeypatch ConsentService.

**Životní cyklus:** Stabilní role consent_missing_simulation; výsledek nemá časový nebo cache stav.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `7219fcbf522ecbd0da4b40b27d8adac0079e7a4f1285e44ef3b06bf6ed42732d`.

<a id="symbol-2fa733c1d723387e"></a>
<a id="symbol-symbol-2fa733c1d723387e"></a>

### test_seed_pri_startu_vyrobi_radek_a_g7_ok_2026_10_23

`SYMBOL-2fa733c1d723387e` · zdrojové řádky 103–123 · stav **NEPROVEDENO**.

```python
async def test_seed_pri_startu_vyrobi_radek_a_g7_ok_2026_10_23(db):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje zajištění zdrojového textu v testové tabulce consent_versions.

**Vstupy a předpoklady:** Fixture db a lokální session factory _Sf.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** zajisti_texty_souhlasu má vrátit ok nebo naseedovano. SELECT účelu data_donation a version 7 (od RUN10 13. 11. 2026, dřív 6) má první řádek s pravdivým text_hash. Tato assertion neporovnává hash s konkrétním textem.

**Vedlejší účinky:** Při skutečném testu čte/seeduje/commituje testovou DB a načítá zdrojový katalog.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje kompletní shodu všech hashů, nepředstavuje spuštěný aplikační startup a nevytváří lidský grant.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `dc954e9dd54f864d996b558ec674297100bb5b5c93c465ecd84e8e48016114ff`.

<a id="symbol-4c93074ef34a94a2"></a>
<a id="symbol-symbol-4c93074ef34a94a2"></a>

### test_seed_pri_startu_vyrobi_radek_a_g7_ok_2026_10_23._Sf

`SYMBOL-4c93074ef34a94a2` · zdrojové řádky 110–118 · stav **NEPROVEDENO**.

```python
class _Sf:
```

**Účel:** Předá sdílenou testovací session startup seed službě.

**Vstupy a předpoklady:** Closure db z fixture okolního testu.

**Výstup:** Callable async context manager.

**Postup a rozhodování:** __call__ self, __aenter__ db, __aexit__False.

**Vedlejší účinky:** Neotvírá a nezavírá samostatnou session.

**Chyby a meze:** Výjimku contextu neskrývá; nezkouší samostatnou produkční factory.

**Volající a návaznosti:** zajisti_texty_souhlasu(_Sf()).

**Životní cyklus:** Lokální třída a closure platí po dobu seed testu.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `f7620e798984d95c3c7a329bec6a0b97d26ddb46736e556940d7c4af8c5ddb09`.

<a id="symbol-22433070563973a1"></a>
<a id="symbol-symbol-22433070563973a1"></a>

### test_seed_pri_startu_vyrobi_radek_a_g7_ok_2026_10_23._Sf.__call__

`SYMBOL-22433070563973a1` · zdrojové řádky 111–112 · stav **NEPROVEDENO**.

```python
def __call__(self):
```

**Účel:** Vrátí seed factory adaptér.

**Vstupy a předpoklady:** self; testová db je zachycena z vnějšího seed testu.

**Výstup:** Tentýž self.

**Postup a rozhodování:** return self.

**Vedlejší účinky:** Žádné spojení ani zápis.

**Chyby a meze:** Nepřijímá libovolné factory argumenty.

**Volající a návaznosti:** _proved při vyvolání session_factory.

**Životní cyklus:** Každé vyvolání sdílí tentýž testový db kontext.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `60ba5015b0b679e8a3306f0bf1a3502bb234b3130d707def4c71602f8f291dcf`.

<a id="symbol-e8cb4aab8468aece"></a>
<a id="symbol-symbol-e8cb4aab8468aece"></a>

### test_seed_pri_startu_vyrobi_radek_a_g7_ok_2026_10_23._Sf.__aenter__

`SYMBOL-e8cb4aab8468aece` · zdrojové řádky 114–115 · stav **NEPROVEDENO**.

```python
async def __aenter__(self):
```

**Účel:** Vydá zachycenou DB session pro kontrolu/seeding.

**Vstupy a předpoklady:** Closure db.

**Výstup:** Po await vrátí stejnou testovou session db z vnějšího rozsahu.

**Postup a rozhodování:** Async return db.

**Vedlejší účinky:** Žádné další vlastní otevření nebo commit.

**Chyby a meze:** Platnost session nekontroluje.

**Volající a návaznosti:** Async with v consent_seed_pri_startu._proved.

**Životní cyklus:** Stabilní role consent_seed_session_entry; commit řídí skutečná seed služba.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `128e530ea347594aeff03c128356ea1bacef2323a0799d31f0cf3ada3bf9f9b3`.

<a id="symbol-fe082882c80ea517"></a>
<a id="symbol-symbol-fe082882c80ea517"></a>

### test_seed_pri_startu_vyrobi_radek_a_g7_ok_2026_10_23._Sf.__aexit__

`SYMBOL-fe082882c80ea517` · zdrojové řádky 117–118 · stav **NEPROVEDENO**.

```python
async def __aexit__(self, *a):
```

**Účel:** Ponechá seed výjimku běžnému zpracování.

**Vstupy a předpoklady:** self a variadické exception argumenty.

**Výstup:** Po await vrátí False a případnou výjimku nepotlačí.

**Postup a rozhodování:** Pouhý návratFalse.

**Vedlejší účinky:** Nezavírá session a neprovádí rollback.

**Chyby a meze:** Výjimka není supprimována; vnější služba má vlastní normalizaci chyb.

**Volající a návaznosti:** Ukončení async with nad lokální _Sf.

**Životní cyklus:** Úklid sdíleného db zůstává conftestu.

SHA-256 celého zdroje: `9fc795244ee84d91238719445f85772ce363815f2b96ed5767925789305c5cb8`.
Otisk přesného segmentu: `aeec1805c54513fbd3af3888048782af0556295c56fb03ac901a6836bf000018`.

