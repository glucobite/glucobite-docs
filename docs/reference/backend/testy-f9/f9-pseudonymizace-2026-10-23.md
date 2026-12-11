# Pseudonymizace času a identifikátorů

Sada zkouší týdenní posun, lokální čas a offset při DST, denní datum, HMAC identifikátory a formát odvolacího důkazu. Pracuje s veřejnými syntetickými tajemstvími.

[Rozcestník této reference](README.md) · [Vývojová příručka](../../../vyvoj/testy-darovani-a-historie.md)

## Původ a způsob čtení

Celý zdroj `backend/tests/test_f9_pseudonymizace_2026_10_23.py` byl přečten ve stavu SHA-256 `7e20bc9bc421e02f0a9168a05520d1e07f78a31f530b2a9463c481d08c27c24c`. Rozsahy a prototypy níže odpovídají tomuto snímku z 25. 10. 2026. Jediná pasivní inventura byla převzata z již úspěšného výstupu; nový parser se neopakoval. Žádný zde popsaný test ani aplikační import nebyl vykonán.

Ve zdroji je 8 vlastních definic a 3 doplňkových module deklarací. Doplňkové konstanty se nepřičítají k počtu funkcí.

Údaj bez DB v docstringu popisuje testové tělo; conftest má vlastní DB lifecycle. Dva vybrané okamžiky Prahy nejsou úplná kontrola světových pásem. Stabilita UID při stejném klíči není anonymita dárce.

## Přehled definic

- [_tajemstvi](#symbol-symbol-29b10bec2ee4a650) — Vytvoří pouze syntetický neměnný stav identity pro čisté testy.
- [test_posun_je_nasobek_7_a_1_az_10_let_zpet_2026_10_23](#symbol-symbol-ee3091465ae39819) — Specifikuje tvar a rozsah generovaného posunu kalendáře.
- [test_cas_dne_a_den_v_tydnu_zustavaji_2026_10_23](#symbol-symbol-6ddef25af0671d3b) — Specifikuje zachování času dne, weekday a posunutého epoch času.
- [test_dst_offset_skutecny_v_okamziku_udalosti_2026_10_23](#symbol-symbol-46588e1d12544024) — Specifikuje dvojí místní čas při podzimní změně offsetu.
- [test_denni_zaznam_posouva_jen_datum_2026_10_23](#symbol-symbol-6457d36dc5fa261b) — Specifikuje jednoduchý posun denního data.
- [test_event_uid_stabilni_a_ruzny_podle_klice_2026_10_23](#symbol-symbol-f599f8e526c26673) — Specifikuje determinismus UID pro stejný vstup a rozlišení ukázek.
- [test_odvolaci_kod_format_a_dukaz_2026_10_23](#symbol-symbol-0eaa87794b1eaec5) — Specifikuje formát náhodného kódu a jeho proof.
- [test_pseudonymizace_je_cista_a_stabilni_2026_10_23](#symbol-symbol-28e3e0c53f82163a) — Specifikuje stabilní výstup ukázkového modelu a zachování vstupního času.

## Deklarace a nastavení modulu

### PRAHA

Řádky 27–27; FIELD-F9-TEST-019. Typ: ZoneInfo.

```python
PRAHA = ZoneInfo("Europe/Prague")
```

**Hodnota a původ:** Europe/Prague

**Úloha:** Ověření lokálního času a původního UTC offsetu.

**Meze:** Vyžaduje dostupnou databázi pásem; neověřuje všechna světová pásma.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### ZONY

Řádky 28–28; FIELD-F9-TEST-020. Typ: list historie pásem.

```python
ZONY = [(None, "Europe/Prague")]
```

**Hodnota a původ:** [(None, Europe/Prague)]

**Úloha:** Předává se pcas a ExportniModel; neznámý počátek platnosti jediné zóny.

**Meze:** Jde o fixture bez přestěhování; žádný skutečný profil nebyl načten.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### POSUN

Řádky 29–29; FIELD-F9-TEST-021. Typ: int dnů.

```python
POSUN = -7 * 300
```

**Hodnota a původ:** -7 * 300 = -2100

**Úloha:** Pevný posun pro kalendář a stabilitu testových modelů.

**Meze:** Nenahrazuje rozsah náhodně generovaného posunu a nezaručuje anonymitu.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

## Jednotlivé definice

<a id="symbol-29b10bec2ee4a650"></a>
<a id="symbol-symbol-29b10bec2ee4a650"></a>

### _tajemstvi

`SYMBOL-29b10bec2ee4a650` · řádky 32–33 · nová deterministická raw identita.

```python
def _tajemstvi(posun: int=POSUN) -> Tajemstvi:
```

**Účel:** Vytvoří pouze syntetický neměnný stav identity pro čisté testy.

**Vstupy a předpoklady:** posun int dní, default POSUN=-2100; pevné testovací bajty a vymyšlený kód.

**Výstup:** Tajemstvi s 32B HMAC klíčem, posunem a kódem.

**Postup a rozhodování:** Pouze konstruktor dataclass se známými testovacími hodnotami.

**Vedlejší účinky:** Žádný zápis, DB ani náhodná skutečná identita.

**Chyby a meze:** Konstruktor zde nevaliduje rozsah posunu; nepoužívat jako návod k vytvoření skutečného tajemství.

**Volající a návaznosti:** test_pseudonymizace_je_cista_a_stabilni.

**Životní cyklus:** Při volání nový objekt se stejným testovacím obsahem; hodnoty nikdy nejsou skutečnými údaji osoby.

Otisk přesného uloženého zdrojového segmentu: `d20eb599e1112d545d4d0463467c826c22fc047b9d82982df7cb1cbe0e6ab66c`.

<a id="symbol-ee3091465ae39819"></a>
<a id="symbol-symbol-ee3091465ae39819"></a>

### test_posun_je_nasobek_7_a_1_az_10_let_zpet_2026_10_23

`SYMBOL-ee3091465ae39819` · řádky 36–40 · nová deterministická raw identita.

```python
def test_posun_je_nasobek_7_a_1_az_10_let_zpet_2026_10_23():
```

**Účel:** Specifikuje tvar a rozsah generovaného posunu kalendáře.

**Vstupy a předpoklady:** 2 000 volání vygeneruj_posun.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Každý vzorek musí být násobek sedmi a mezi -3640 a -364 dny včetně.

**Vedlejší účinky:** Při skutečném testu čerpá systémovou kryptografickou náhodu.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Konečné vzorkování není statistický důkaz rovnoměrnosti nebo anonymity; název 1–10 let je přibližný přepočet týdnů.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `3c65167dcbbe14985f4d53cac2dee4376dad5cd01ae48b766943f329687358a8`.

<a id="symbol-6ddef25af0671d3b"></a>
<a id="symbol-symbol-6ddef25af0671d3b"></a>

### test_cas_dne_a_den_v_tydnu_zustavaji_2026_10_23

`SYMBOL-6ddef25af0671d3b` · řádky 43–52 · nová deterministická raw identita.

```python
def test_cas_dne_a_den_v_tydnu_zustavaji_2026_10_23():
```

**Účel:** Specifikuje zachování času dne, weekday a posunutého epoch času.

**Vstupy a předpoklady:** UTC okamžik 14.7.2026 05:12:33, pražská zóna a POSUN.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Porovná místní HH:MM:SS a weekday, rozdíl dní, offset 120 a epoch ms proti UTC+POSUN.

**Vedlejší účinky:** Pouze paměťové časové převody a ZoneInfo.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Pokrývá jeden letní okamžik; nezaručuje anonymitu posunu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `ed28fca73962361b69ed9edd2049782b2a9908b10586233eb5bdf207784cb0db`.

<a id="symbol-46588e1d12544024"></a>
<a id="symbol-symbol-46588e1d12544024"></a>

### test_dst_offset_skutecny_v_okamziku_udalosti_2026_10_23

`SYMBOL-46588e1d12544024` · řádky 55–66 · nová deterministická raw identita.

```python
def test_dst_offset_skutecny_v_okamziku_udalosti_2026_10_23():
```

**Účel:** Specifikuje dvojí místní čas při podzimní změně offsetu.

**Vstupy a předpoklady:** 25.10.2026 00:30 a 01:30 UTC, Europe/Prague a POSUN.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Očekává offsety 120/60, UTC rozestup 3 600 000ms a obě ISO lokální hodiny 02:30.

**Vedlejší účinky:** Čisté časové převody.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Výsledek závisí na dostupné databázi zón; test neověřuje jiné zóny ani utajení kalendáře.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `d97b4715fab6a1d9e876aea61de236282f479c72ca15db332a08b3da0d2f2e5c`.

<a id="symbol-6457d36dc5fa261b"></a>
<a id="symbol-symbol-6457d36dc5fa261b"></a>

### test_denni_zaznam_posouva_jen_datum_2026_10_23

`SYMBOL-6457d36dc5fa261b` · řádky 69–70 · nová deterministická raw identita.

```python
def test_denni_zaznam_posouva_jen_datum_2026_10_23():
```

**Účel:** Specifikuje jednoduchý posun denního data.

**Vstupy a předpoklady:** Datum 1.3.2026 a -7 dní.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Očekává text 2026-02-22.

**Vedlejší účinky:** Pouze date aritmetika.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nevkládá čas ani offset a není kontrolou celé denní exportní větve.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `1b1c30ee188c97861206a1d0fdad36b28b4c68c57e679bf36f347341c1378544`.

<a id="symbol-f599f8e526c26673"></a>
<a id="symbol-symbol-f599f8e526c26673"></a>

### test_event_uid_stabilni_a_ruzny_podle_klice_2026_10_23

`SYMBOL-f599f8e526c26673` · řádky 73–80 · nová deterministická raw identita.

```python
def test_event_uid_stabilni_a_ruzny_podle_klice_2026_10_23():
```

**Účel:** Specifikuje determinismus UID pro stejný vstup a rozlišení ukázek.

**Vstupy a předpoklady:** Dva vymyšlené 32B klíče, dvě tabulky a ID42/43.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Stejný klíč/tabulka/ID musí dát stejné 32hex; změněné ID, tabulka a klíč musí v ukázkách dát jinou hodnotu.

**Vedlejší účinky:** HMAC pouze v paměti.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nedokládá absenci všech možných kolizí nebo identifikovatelnosti reálného člověka.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `1f3783a2f31ab5e4a5f206160f9ce66b01f6a6a42c74dc1442180cc4e05a0b44`.

<a id="symbol-0eaa87794b1eaec5"></a>
<a id="symbol-symbol-0eaa87794b1eaec5"></a>

### test_odvolaci_kod_format_a_dukaz_2026_10_23

`SYMBOL-0eaa87794b1eaec5` · řádky 83–87 · nová deterministická raw identita.

```python
def test_odvolaci_kod_format_a_dukaz_2026_10_23():
```

**Účel:** Specifikuje formát náhodného kódu a jeho proof.

**Vstupy a předpoklady:** Dva generované testové kódy.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Regex požaduje osm skupin čtyř Base32 znaků, sha256:64hex a rozdílný proof dvou vzorků.

**Vedlejší účinky:** Systémová náhoda a hash v paměti.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není to statistická zkouška entropie; tento backendový helper zde neprovádí kanonizaci lidského vstupu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `4ceb83a2043b3e3a2ff03917115cd29015a51af3e679be9c0c483d7eff8097d2`.

<a id="symbol-28e3e0c53f82163a"></a>
<a id="symbol-symbol-28e3e0c53f82163a"></a>

### test_pseudonymizace_je_cista_a_stabilni_2026_10_23

`SYMBOL-28e3e0c53f82163a` · řádky 90–99 · nová deterministická raw identita.

```python
def test_pseudonymizace_je_cista_a_stabilni_2026_10_23():
```

**Účel:** Specifikuje stabilní výstup ukázkového modelu a zachování vstupního času.

**Vstupy a předpoklady:** ExportniModel s jednou CGM událostí 6.4mmol/L a jedním denním Garmin záznamem, ZONY a _tajemstvi.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Dvakrát pseudonymizuje; porovná UID/čas, původní t_utc a posunuté datum dne.

**Vedlejší účinky:** Nové modelové objekty v paměti.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nekontroluje hlubokou neměnnost každého vnořeného pole a všech proudů modelu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `687828d2d1d93fd7d332eff7949cafe1576158c17c356f08cde5a60040ac08a7`.
