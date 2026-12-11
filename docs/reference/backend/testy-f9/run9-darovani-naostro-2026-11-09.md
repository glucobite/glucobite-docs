# Darování naostro bez klíče: testové kontrakty RUN9

Sada hlídá, že server bez platného veřejného klíče příjemce do schránky nenahraje žádný datový balíček (ručně ani automatem) a automat bez klíče neodešle nic, ani když je darování zapnuté a adresa schránky vyplněná. Ruční odeslání odvolání kontrolu příjemců záměrně nevolá: smazání dříve odeslaných dat a dříve vyrobená odvolací zpráva jdou i bez klíče ([test odvolání do schránky](f9s-schranka-2026-10-25.md#symbol-fcd0c6e508bc0607)). Jeden scénář navíc projde celou cestu s vymyšleným klíčem a místní schránkou. Testové změny konfigurace nejsou čtením provozního prostředí.

[Rozcestník této reference](README.md) · [Vývojová příručka](../../../vyvoj/testy-darovani-a-historie.md) · [Fail-closed bez klíče v technice](../../../technika/darovani-schrankou.md#fail-closed-bez-klice) · [Karta `_over_prijemce`](../darovani-schranka-a-dokumenty.md#symbol-c953653f657f40e6)

## Původ a způsob čtení

Celý zdroj `backend/tests/test_run9_darovani_naostro_2026_11_09.py` byl přečten ve stavu HEAD `069fd592f`, SHA-256 `6e6f230acbdffbe9abf576ac993139252227cd504695acd63ab86e516d38a40e`. Soubor přibyl v commitu `e93022954` (RUN9-DAR-FAILCLOSED), který je předkem backendu 1.55.0 (nasazen 10. a 11. 11. 2026) i backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026). Rozsahy určil lexikální lokátor bez parseru aplikace. **Žádný zde popsaný test, podproces ani aplikační import nebyl vykonán.**

Ve zdroji je 37 vlastních definic, z toho 10 test_ definic. Šest modulových konstant je popsáno níže prózou; jako doplňkové deklarace se samostatně neevidují.

Testy bez DB nahrazují transport schránky `MockTransport`, který si zapisuje každý požadavek; očekává se prázdný seznam. Náhradní session factory selže při prvním otevření. Dva testy s DB používají testového klienta aplikace. Scénář celé cesty spouští přes `node` místní schránku nad falešným úložištěm na `127.0.0.1` a bez `node` nebo složky `darovani-schranka` se přeskočí. Vymyšlený klíč existuje jen v `tmp_path`; nejde o provozní příjemcovský klíč.

Docstring modulu uvádí, že testy „dnes (před opravou) spadnou“. Vznikly před opravou ve stejném commitu; oprava je v [`_over_prijemce`](../darovani-schranka-a-dokumenty.md#symbol-c953653f657f40e6). Dva známé rozdíly mezi tvrzením a kódem vede evidence nálezů: ruční odeslání čte balíček z DB ještě před kontrolou příjemců (`FIND-D3-1000`) a automat bez klíče nepošle ani čekající odvolací zprávy (`FIND-D3-1001`).

## Modulové konstanty

| Konstanta | Hodnota a účel |
|---|---|
| `BACKEND`, `REPO` | Kořen backendu a repozitáře odvozený od cesty souboru. |
| `URL` | Syntetická adresa smyčky `127.0.0.1:8787` pro testy bez DB. |
| `ZPRAVA_KLIC` | Část lidské věty „veřejný klíč“, kterou musí obsahovat chyba ručního odeslání. |
| `ENABLE` | Tělo zapnutí darování: bez kategorií, interval 1 den, potvrzení dospělosti, verze souhlasu 5. |
| `LOKALNI_SCHRANKA` | Cesta k pomůcce `darovani-schranka/pomucky/lokalni-schranka.js`. |

## Přehled definic

- [_prazdny_soubor_prijemcu](#symbol-c86b125b460a80e4) — Vytvoří v tmp_path prázdný registr příjemců ve stejném tvaru jako dodávaný soubor.
- [_produkcni_konfigurace_bez_klice](#symbol-07c0ac0bb609cfef) — Nastaví produkční tvar konfigurace darování bez veřejného klíče příjemce a zachytí každý HTTP požadavek.
- [_produkcni_konfigurace_bez_klice._h](#symbol-926c59931cb4913c) — Zaznamená požadavek a vrátí syntetickou odpověď 201.
- [_HlidanaSF](#symbol-141501c980df6e13) — Náhradní session factory, která zaznamená každé otevření DB a hned selže.
- [_HlidanaSF.__init__](#symbol-016ea504c1460199) — Vynuluje čítač otevření.
- [_HlidanaSF.__call__](#symbol-3f13901e893d681f) — Označí nežádoucí otevření DB.
- [_FalesnaDB](#symbol-b56cd08868803fd5) — Náhrada DB relace, která dovolí jen přečíst jeden balíček ready.
- [_FalesnaDB.__init__](#symbol-444e45a8832c4cb5) — Připraví syntetický balíček ready.
- [_FalesnaDB.get](#symbol-b7d351ca3b582f41) — Vrátí syntetický balíček bez ohledu na model a ID.
- [_FalesnaDB.__getattr__](#symbol-98e8dec21cf556ad) — Zakáže jakýkoli další přístup k DB.
- [test_vychozi_konfigurace_vse_prazdne_a_vypnute_2026_11_09](#symbol-4e33cf06b92d0d71) — Hlídá výchozí konfiguraci darování: vypnuto, bez adresy schránky a bez klíče.
- [test_dodavany_soubor_prijemcu_jen_verejne_klice_2026_11_09](#symbol-fed185739f20ab01) — Hlídá, že dodávaný soubor příjemců obsahuje jen veřejné klíče a žádnou adresu schránky.
- [test_bez_klice_dostupnost_rika_proc_2026_11_09](#symbol-850301900c81a842) — Ověří, že bez klíče server hlásí nedostupnost s důvodem no_recipients.
- [test_bez_klice_automat_nic_neodesle_ani_nesahne_do_db_2026_11_09](#symbol-81c72e5026c9dfb7) — Ověří, že automat odesílání bez klíče nic neodešle a ani neotevře DB.
- [test_bez_klice_rucni_odeslani_409_no_recipients_bez_http_2026_11_09](#symbol-7c20afa954816d83) — Ověří, že ruční odeslání bez klíče skončí 409 no_recipients s lidskou větou a bez HTTP.
- [test_neplatny_klic_taky_nic_neodesle_2026_11_09](#symbol-609d4e1dda086c11) — Ověří, že ani neplatný klíč příjemce nic neodešle.
- [test_tik_planovace_bez_klice_neposila_2026_11_09](#symbol-8431d80c99c2263a) — Ověří celý tik plánovače exportu bez klíče: žádné HTTP a jen jeden dotaz na uživatele na řadě.
- [test_tik_planovace_bez_klice_neposila_2026_11_09._due](#symbol-93a03d63bd2d0cb4) — Vrátí prázdný seznam uživatelů na řadě.
- [test_tik_planovace_bez_klice_neposila_2026_11_09._SF](#symbol-15421690340a160d) — Počítá otevření session a předá inertní kontext.
- [test_tik_planovace_bez_klice_neposila_2026_11_09._SF.__init__](#symbol-cf9718a58680869d) — Vynuluje čítač.
- [test_tik_planovace_bez_klice_neposila_2026_11_09._SF.__call__](#symbol-d0e8548e09667b3b) — Započítá otevření a vrátí sebe jako kontext.
- [test_tik_planovace_bez_klice_neposila_2026_11_09._SF.__aenter__](#symbol-6b9ba7f4d61f631c) — Předá inertní objekt místo relace.
- [test_tik_planovace_bez_klice_neposila_2026_11_09._SF.__aexit__](#symbol-ed0b4243bfccdfa4) — Ukončí kontext bez potlačení výjimky.
- [_SFDB](#symbol-cc34f5b27bd45636) — Obalí testovou DB relaci do tvaru session factory pro plánovač.
- [_SFDB.__init__](#symbol-b2569a548ed98f44) — Uloží relaci.
- [_SFDB.__call__](#symbol-7585bfb2bf09823a) — Vrátí sebe jako kontext.
- [_SFDB.__aenter__](#symbol-5526516bafa44c5d) — Předá uloženou testovou relaci.
- [_SFDB.__aexit__](#symbol-307cec255bd1eba9) — Ukončí kontext bez zavření relace.
- [_MistniWorker](#symbol-6c49fe1575c1bf23) — Spustí přes node místní schránku nad falešným úložištěm na 127.0.0.1 a dovolí ji spravovat.
- [_MistniWorker.__init__](#symbol-cb5b2c777cc1a905) — Spustí místní schránku a zjistí její adresu.
- [_MistniWorker.admin](#symbol-b414dbd7f875e906) — Zavolá správcovské API místní schránky.
- [_MistniWorker.zavri](#symbol-6d703e80b8c40f4e) — Ukončí místní schránku.
- [_vyzkum_k_dispozici](#symbol-ae5951e31a66f11b) — Zjistí, zda lze v testu projít i výzkumnou stranu.
- [test_produkcni_konfigurace_falesny_klic_cela_cesta_2026_11_09](#symbol-ff3a4815c5aa5289) — Projde celou cestu darování s produkčním tvarem konfigurace a vymyšleným klíčem: stavba, šifrování, nahrání do místní schránky a rozšifrování.
- [test_produkcni_konfigurace_falesny_klic_cela_cesta_2026_11_09._py](#symbol-286054ef95cc239d) — Spustí výzkumný nástroj jako podproces a vrátí jeho výstup.
- [test_produkcni_konfigurace_bez_klice_status_a_zapnuti_rika_proc_2026_11_09](#symbol-3c7e174d9ce930f8) — Ověří, že bez klíče aplikace uvidí nedostupnost s důvodem a zapnutí skončí 409.
- [test_bez_klice_odvolani_bez_http_2026_11_09](#symbol-d9534f0c08adadc7) — Ověří, že odeslání odvolání bez klíče u uživatele, který nic neodvolal ani neodeslal, neudělá žádný HTTP požadavek.

## Jednotlivé definice

<a id="symbol-c86b125b460a80e4"></a>
<a id="symbol-symbol-c86b125b460a80e4"></a>

### _prazdny_soubor_prijemcu

`SYMBOL-c86b125b460a80e4` · zdrojové řádky 53–58 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _prazdny_soubor_prijemcu(tmp_path: Path) -> Path:
```

**Účel:** Vytvoří v tmp_path prázdný registr příjemců ve stejném tvaru jako dodávaný soubor.

**Vstupy a předpoklady:** tmp_path: Path.

**Výstup:** Cesta k souboru `recipients.json` v tmp_path.

**Postup a rozhodování:** Zapíše JSON s format_version 1 a prázdnými poli recipients a revoked.

**Vedlejší účinky:** Zápis jednoho dočasného souboru.

**Chyby a meze:** Neověřuje skutečný dodávaný soubor; je to jen testová náhrada.

**Volající a návaznosti:** _produkcni_konfigurace_bez_klice.

**Životní cyklus:** Soubor žije v tmp_path jednoho testu.

Otisk přesných řádků 53–58 (spojených znakem LF, bez dekorátorů): `321b88666fbad4a93c5197791b79b8f9f5b2b6bb41dffad4d1a1b24987dfaac4`.

<a id="symbol-07c0ac0bb609cfef"></a>
<a id="symbol-symbol-07c0ac0bb609cfef"></a>

### _produkcni_konfigurace_bez_klice

`SYMBOL-07c0ac0bb609cfef` · zdrojové řádky 61–75 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _produkcni_konfigurace_bez_klice(monkeypatch, tmp_path: Path, *, env_prazdna=True):
```

**Účel:** Nastaví produkční tvar konfigurace darování bez veřejného klíče příjemce a zachytí každý HTTP požadavek.

**Vstupy a předpoklady:** monkeypatch, tmp_path a klíčový parametr env_prazdna (výchozí True).

**Výstup:** Seznam zachycených httpx.Request; prázdný seznam znamená, že nic neodešlo.

**Postup a rozhodování:** Zapne `donation_enabled`, adresu schránky nastaví na smyčku `127.0.0.1:8787`, `donation_recipients` na prázdný řetězec nebo jen mezery (podle env_prazdna) a `donation_recipients_file` na prázdný registr z _prazdny_soubor_prijemcu. Transport schránky nahradí `MockTransport` s handlerem _h.

**Vedlejší účinky:** Při případném vykonání dočasně přepíše konfiguraci a `S._transport` a zapíše soubor do tmp_path.

**Chyby a meze:** Mock odpovídá vždy 201; samotná odpověď nic nedokazuje, testy kontrolují, že seznam požadavků zůstal prázdný.

**Volající a návaznosti:** Většina testů modulu.

**Životní cyklus:** Náhrady vrací monkeypatch po testu.

Otisk přesných řádků 61–75 (spojených znakem LF, bez dekorátorů): `4d7efc0f1d77c9eb5eafa3e6acd96374c78eebec8752ac27191aad076d80c6c0`.

<a id="symbol-926c59931cb4913c"></a>
<a id="symbol-symbol-926c59931cb4913c"></a>

### _produkcni_konfigurace_bez_klice._h

`SYMBOL-926c59931cb4913c` · zdrojové řádky 70–72 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _h(r: httpx.Request) -> httpx.Response:
```

**Účel:** Zaznamená požadavek a vrátí syntetickou odpověď 201.

**Vstupy a předpoklady:** httpx.Request.

**Výstup:** httpx.Response 201 s vymyšleným klíčem objektu.

**Postup a rozhodování:** Připojí požadavek do uzavřeného seznamu pozadavky a vrátí odpověď.

**Vedlejší účinky:** Mutuje seznam pozadavky.

**Chyby a meze:** Nevaliduje obsah požadavku.

**Volající a návaznosti:** `MockTransport` nastavený v _produkcni_konfigurace_bez_klice.

**Životní cyklus:** Closure jednoho testu.

Otisk přesných řádků 70–72 (spojených znakem LF, bez dekorátorů): `a6e579afa59e3a37a314d5ad319cadf3f7d0a8399a0b8d922e096e3c2c99ebee`.

<a id="symbol-141501c980df6e13"></a>
<a id="symbol-symbol-141501c980df6e13"></a>

### _HlidanaSF

`SYMBOL-141501c980df6e13` · zdrojové řádky 78–86 · stav **NEPROVEDENO** · nová deterministická identita.

```python
class _HlidanaSF:
```

**Účel:** Náhradní session factory, která zaznamená každé otevření DB a hned selže.

**Vstupy a předpoklady:** Bez parametrů.

**Výstup:** Objekt s čítačem otevreno.

**Postup a rozhodování:** __init__ nastaví otevreno na 0; __call__ čítač zvýší a vyvolá AssertionError.

**Vedlejší účinky:** Žádné mimo vlastní čítač.

**Chyby a meze:** Test, který factory zavolá, selže chybou o DB dotazu bez veřejného klíče.

**Volající a návaznosti:** test_bez_klice_automat_nic_neodesle_ani_nesahne_do_db_2026_11_09 a test_neplatny_klic_taky_nic_neodesle_2026_11_09.

**Životní cyklus:** Instance jednoho testu.

Otisk přesných řádků 78–86 (spojených znakem LF, bez dekorátorů): `e39eab4c8b08cbd499c8b2eb48adfebfdcd070f28e1a07d156f028ec9ddcaa76`.

<a id="symbol-016ea504c1460199"></a>
<a id="symbol-symbol-016ea504c1460199"></a>

### _HlidanaSF.__init__

`SYMBOL-016ea504c1460199` · zdrojové řádky 81–82 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def __init__(self):
```

**Účel:** Vynuluje čítač otevření.

**Vstupy a předpoklady:** self.

**Výstup:** None.

**Postup a rozhodování:** otevreno = 0.

**Vedlejší účinky:** Nastaví atribut instance.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Konstrukce _HlidanaSF.

**Životní cyklus:** Instance jednoho testu.

Otisk přesných řádků 81–82 (spojených znakem LF, bez dekorátorů): `6d0504c2ffe9763b2b39f66ef7596251e09a0b784b8b84a7ab68285e08202733`.

<a id="symbol-3f13901e893d681f"></a>
<a id="symbol-symbol-3f13901e893d681f"></a>

### _HlidanaSF.__call__

`SYMBOL-3f13901e893d681f` · zdrojové řádky 84–86 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def __call__(self):
```

**Účel:** Označí nežádoucí otevření DB.

**Vstupy a předpoklady:** self.

**Výstup:** Nevrací; vždy vyvolá výjimku.

**Postup a rozhodování:** Zvýší otevreno o 1 a vyvolá AssertionError.

**Vedlejší účinky:** Mutuje čítač.

**Chyby a meze:** AssertionError vždy.

**Volající a návaznosti:** Kód pod testem, pokud by otevřel session.

**Životní cyklus:** Instance jednoho testu.

Otisk přesných řádků 84–86 (spojených znakem LF, bez dekorátorů): `aae9a313920220c6d3dea401864f5e2dbcf44dff1516030f1e83350c7261937d`.

<a id="symbol-b56cd08868803fd5"></a>
<a id="symbol-symbol-b56cd08868803fd5"></a>

### _FalesnaDB

`SYMBOL-b56cd08868803fd5` · zdrojové řádky 89–101 · stav **NEPROVEDENO** · nová deterministická identita.

```python
class _FalesnaDB:
```

**Účel:** Náhrada DB relace, která dovolí jen přečíst jeden balíček ready.

**Vstupy a předpoklady:** Bez parametrů.

**Výstup:** Objekt s atributem balicek a asynchronní metodou get.

**Postup a rozhodování:** get vrátí připravený SimpleNamespace balíčku; jakýkoli jiný atribut vyvolá AssertionError.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Každý další DB krok (execute, commit, rollback) před kontrolou příjemců test shodí.

**Volající a návaznosti:** Testy ručního odeslání bez klíče a s neplatným klíčem.

**Životní cyklus:** Instance jednoho volání odesli_balicek.

Otisk přesných řádků 89–101 (spojených znakem LF, bez dekorátorů): `558ffdc446141fd250f254c7d3ec187159ca793490fb3d9373baab176c822944`.

<a id="symbol-444e45a8832c4cb5"></a>
<a id="symbol-symbol-444e45a8832c4cb5"></a>

### _FalesnaDB.__init__

`SYMBOL-444e45a8832c4cb5` · zdrojové řádky 92–95 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def __init__(self):
```

**Účel:** Připraví syntetický balíček ready.

**Vstupy a předpoklady:** self.

**Výstup:** None.

**Postup a rozhodování:** balicek = SimpleNamespace s user_id 1, kind data, status ready, náhodným file_name .gbdonation, sent_at None, identity_id 1, náhodným donation_id a id 7.

**Vedlejší účinky:** Nastaví atribut instance.

**Chyby a meze:** Nejde o ORM objekt.

**Volající a návaznosti:** Konstrukce _FalesnaDB.

**Životní cyklus:** Instance jednoho testu.

Otisk přesných řádků 92–95 (spojených znakem LF, bez dekorátorů): `1e82fba246764d690ab5894a961c96dae5fb221e85632a367fc5e73c68bf8f34`.

<a id="symbol-b7d351ca3b582f41"></a>
<a id="symbol-symbol-b7d351ca3b582f41"></a>

### _FalesnaDB.get

`SYMBOL-b7d351ca3b582f41` · zdrojové řádky 97–98 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def get(self, _model, _pid):
```

**Účel:** Vrátí syntetický balíček bez ohledu na model a ID.

**Vstupy a předpoklady:** _model, _pid (ignorované).

**Výstup:** self.balicek.

**Postup a rozhodování:** Vrátí připravený objekt.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nekontroluje, který model se čte.

**Volající a návaznosti:** odesli_balicek při případném vykonání.

**Životní cyklus:** Instance jednoho testu.

Otisk přesných řádků 97–98 (spojených znakem LF, bez dekorátorů): `c26310985a4dc4038da076205257920ec3d308833535a756038f22aed5f48337`.

<a id="symbol-98e8dec21cf556ad"></a>
<a id="symbol-symbol-98e8dec21cf556ad"></a>

### _FalesnaDB.__getattr__

`SYMBOL-98e8dec21cf556ad` · zdrojové řádky 100–101 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def __getattr__(self, jmeno):  # execute / commit / rollback …
```

**Účel:** Zakáže jakýkoli další přístup k DB.

**Vstupy a předpoklady:** Jméno chybějícího atributu.

**Výstup:** Nevrací; vždy vyvolá výjimku.

**Postup a rozhodování:** Vyvolá AssertionError s názvem atributu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** AssertionError vždy.

**Volající a návaznosti:** Kód pod testem při přístupu na execute, commit, rollback apod.

**Životní cyklus:** Instance jednoho testu.

Otisk přesných řádků 100–101 (spojených znakem LF, bez dekorátorů): `3511c5b2a5c5d801d0b1e4b2da4cfbbe3cbf1257521c49ea5906f049d0876641`.

<a id="symbol-4e33cf06b92d0d71"></a>
<a id="symbol-symbol-4e33cf06b92d0d71"></a>

### test_vychozi_konfigurace_vse_prazdne_a_vypnute_2026_11_09

`SYMBOL-4e33cf06b92d0d71` · zdrojové řádky 106–112 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_vychozi_konfigurace_vse_prazdne_a_vypnute_2026_11_09():
```

**Účel:** Hlídá výchozí konfiguraci darování: vypnuto, bez adresy schránky a bez klíče.

**Vstupy a předpoklady:** Bez parametrů; čte settings a K.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Očekává `donation_enabled` False, prázdné `donation_dropbox_url`, `donation_recipients` a `donation_recipients_file` a `K.schranka_nastavena()` False.

**Vedlejší účinky:** Čtení konfigurace v procesu testu.

**Chyby a meze:** Výsledek závisí na prostředí procesu: proměnné `DONATION_*` by výchozí hodnoty změnily. Od commitu `a31ea5159` (G5, 12. 11. 2026) je `backend/tests/conftest.py` při načtení sady z `os.environ` odstraňuje, takže v sadě platí výchozí hodnoty `config.py`; před touto změnou test v kontejneru se zapnutým darováním selhal (první pokus nasazení 1.55.1). `conftest.py` není připnutým zdrojem této karty; změnu popisuje [stránka G5](g5-izolace-darovani-2026-11-12.md).

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu; platí společný přijatý kontext testování.

Otisk přesných řádků 106–112 (spojených znakem LF, bez dekorátorů): `a8d6238fdcb5250c62219a2a7bdc9b9336700465aad42c42a4f5c6b8e3c3793f`.

<a id="symbol-fed185739f20ab01"></a>
<a id="symbol-symbol-fed185739f20ab01"></a>

### test_dodavany_soubor_prijemcu_jen_verejne_klice_2026_11_09

`SYMBOL-fed185739f20ab01` · zdrojové řádky 115–125 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_dodavany_soubor_prijemcu_jen_verejne_klice_2026_11_09():
```

**Účel:** Hlídá, že dodávaný soubor příjemců obsahuje jen veřejné klíče a žádnou adresu schránky.

**Vstupy a předpoklady:** Bez parametrů; čte `K.VYCHOZI_SOUBOR_PRIJEMCU`.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** V textu souboru nesmí být tvar soukromého klíče age, `://` ani `workers.dev`. JSON má format_version 1 a každý příjemce začíná age1 a má label.

**Vedlejší účinky:** Čtení souboru z repozitáře.

**Chyby a meze:** Regulární výraz zachytí jen typický tvar soukromého klíče; neověřuje platnost veřejných klíčů ani to, kdo drží soukromou část.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu; platí společný přijatý kontext testování.

Otisk přesných řádků 115–125 (spojených znakem LF, bez dekorátorů): `dea417acfbcaec23f1626a1093ddd95a101566232eb7ea89771756f078741791`.

<a id="symbol-850301900c81a842"></a>
<a id="symbol-symbol-850301900c81a842"></a>

### test_bez_klice_dostupnost_rika_proc_2026_11_09

`SYMBOL-850301900c81a842` · zdrojové řádky 129–134 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_bez_klice_dostupnost_rika_proc_2026_11_09(monkeypatch, tmp_path, env_prazdna):
```

Dekorátory ve zdroji:

```python
@pytest.mark.parametrize("env_prazdna", [True, False])
```

**Účel:** Ověří, že bez klíče server hlásí nedostupnost s důvodem `no_recipients`.

**Vstupy a předpoklady:** monkeypatch, tmp_path a parametr env_prazdna True/False (prázdná proměnná, nebo jen mezery).

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Po _produkcni_konfigurace_bez_klice očekává `dostupnost_serveru()` s available False a reason_code `no_recipients`, kód v REASON_CODES a `prijemci_pro_odvolani()` jako prázdný seznam s `no_recipients`.

**Vedlejší účinky:** Dočasné náhrady konfigurace.

**Chyby a meze:** Mobilní větu k důvodu jen zmiňuje komentář; test ji neověřuje.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Parametrizace vytváří dva případy.

Otisk přesných řádků 129–134 (spojených znakem LF, bez dekorátorů): `f70ed0715e53475a3e33a13086bb90f025f6479a15a850fddc4fe5cf4e41f8c9`.

<a id="symbol-81c72e5026c9dfb7"></a>
<a id="symbol-symbol-81c72e5026c9dfb7"></a>

### test_bez_klice_automat_nic_neodesle_ani_nesahne_do_db_2026_11_09

`SYMBOL-81c72e5026c9dfb7` · zdrojové řádky 138–143 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def test_bez_klice_automat_nic_neodesle_ani_nesahne_do_db_2026_11_09(monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Ověří, že automat odesílání bez klíče nic neodešle a ani neotevře DB.

**Vstupy a předpoklady:** monkeypatch, tmp_path; _HlidanaSF.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `S.odesli_cekajici(sf)` má vrátit 0, čítač otevření session 0 a seznam HTTP požadavků prázdný.

**Vedlejší účinky:** Dočasné náhrady konfigurace a transportu.

**Chyby a meze:** Automat bez klíče nepošle ani čekající odvolací zprávy (FIND-D3-1001).

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu; platí společný přijatý kontext testování.

Otisk přesných řádků 138–143 (spojených znakem LF, bez dekorátorů): `db5742929758345be4db407044079feac648c686bb5cb6b84cbba9282bb1f0bb`.

<a id="symbol-7c20afa954816d83"></a>
<a id="symbol-symbol-7c20afa954816d83"></a>

### test_bez_klice_rucni_odeslani_409_no_recipients_bez_http_2026_11_09

`SYMBOL-7c20afa954816d83` · zdrojové řádky 147–154 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def test_bez_klice_rucni_odeslani_409_no_recipients_bez_http_2026_11_09(monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Ověří, že ruční odeslání bez klíče skončí 409 `no_recipients` s lidskou větou a bez HTTP.

**Vstupy a předpoklady:** monkeypatch, tmp_path; _FalesnaDB.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `odesli_balicek(_FalesnaDB(), 1, 7)` má vyvolat `OdeslaniChyba` se status 409 a reason_code `no_recipients`. Zpráva má obsahovat „veřejný klíč“ a nesmí obsahovat adresu schránky. Seznam požadavků zůstane prázdný.

**Vedlejší účinky:** Dočasné náhrady konfigurace a transportu.

**Chyby a meze:** _FalesnaDB dovolí před kontrolou příjemců jedno čtení balíčku přes get; test tedy připouští DB čtení před kontrolou (FIND-D3-1000).

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu; platí společný přijatý kontext testování.

Otisk přesných řádků 147–154 (spojených znakem LF, bez dekorátorů): `d6b6233fbbfaa0bd06c4c32d1adf3bc461811733de0d195c67b33f41c22f0fec`.

<a id="symbol-609d4e1dda086c11"></a>
<a id="symbol-symbol-609d4e1dda086c11"></a>

### test_neplatny_klic_taky_nic_neodesle_2026_11_09

`SYMBOL-609d4e1dda086c11` · zdrojové řádky 158–165 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def test_neplatny_klic_taky_nic_neodesle_2026_11_09(monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Ověří, že ani neplatný klíč příjemce nic neodešle.

**Vstupy a předpoklady:** monkeypatch, tmp_path; `donation_recipients` nastaví na `hlavni=age1nesmysl`.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Ruční odeslání vyvolá `OdeslaniChyba` s reason_code `recipients_invalid`; automat s _HlidanaSF vrátí 0; žádný HTTP požadavek.

**Vedlejší účinky:** Dočasné náhrady konfigurace a transportu.

**Chyby a meze:** Pokrývá jeden tvar neplatného klíče.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu; platí společný přijatý kontext testování.

Otisk přesných řádků 158–165 (spojených znakem LF, bez dekorátorů): `1cef0eb3b078b969733cb80628767c9219e10f0ed9d9a5ce3a57015a586cf11d`.

<a id="symbol-8431d80c99c2263a"></a>
<a id="symbol-symbol-8431d80c99c2263a"></a>

### test_tik_planovace_bez_klice_neposila_2026_11_09

`SYMBOL-8431d80c99c2263a` · zdrojové řádky 169–198 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def test_tik_planovace_bez_klice_neposila_2026_11_09(monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Ověří celý tik plánovače exportu bez klíče: žádné HTTP a jen jeden dotaz na uživatele na řadě.

**Vstupy a předpoklady:** monkeypatch, tmp_path; náhrada `sluzba.due_uzivatele` vracející prázdný seznam a lokální _SF.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** `M.jeden_tik(sf)` má vrátit 0, factory se otevře právě jednou (výběr uživatelů na řadě) a seznam požadavků zůstane prázdný.

**Vedlejší účinky:** Dočasné náhrady konfigurace, transportu a `sluzba.due_uzivatele`.

**Chyby a meze:** Stavbu balíčku neprověří, protože due_uzivatele vrací prázdný seznam.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu; platí společný přijatý kontext testování.

Otisk přesných řádků 169–198 (spojených znakem LF, bez dekorátorů): `b299bc1cf18058d750f80e0c4fda56cf6df3b769ee43e9b43562c18fb8af42a0`.

<a id="symbol-93a03d63bd2d0cb4"></a>
<a id="symbol-symbol-93a03d63bd2d0cb4"></a>

### test_tik_planovace_bez_klice_neposila_2026_11_09._due

`SYMBOL-93a03d63bd2d0cb4` · zdrojové řádky 176–177 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def _due(db, limit):
```

**Účel:** Vrátí prázdný seznam uživatelů na řadě.

**Vstupy a předpoklady:** db, limit (ignorované).

**Výstup:** [].

**Postup a rozhodování:** Vrátí prázdný seznam.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** jeden_tik přes náhradu `sluzba.due_uzivatele`.

**Životní cyklus:** Closure jednoho testu.

Otisk přesných řádků 176–177 (spojených znakem LF, bez dekorátorů): `0a0e6e4c925baa22f5e99d7789ca62ba620d50c0ff28e9092910eba97da87db5`.

<a id="symbol-15421690340a160d"></a>
<a id="symbol-symbol-15421690340a160d"></a>

### test_tik_planovace_bez_klice_neposila_2026_11_09._SF

`SYMBOL-15421690340a160d` · zdrojové řádky 181–193 · stav **NEPROVEDENO** · nová deterministická identita.

```python
class _SF:
```

**Účel:** Počítá otevření session a předá inertní kontext.

**Vstupy a předpoklady:** Bez parametrů.

**Výstup:** Instance s čítačem n.

**Postup a rozhodování:** __call__ zvýší n a vrátí sebe; __aenter__ vrátí object(); __aexit__ vrátí False.

**Vedlejší účinky:** Mutuje čítač.

**Chyby a meze:** Nepodporuje skutečné DB dotazy.

**Volající a návaznosti:** M.jeden_tik.

**Životní cyklus:** Instance jednoho testu.

Otisk přesných řádků 181–193 (spojených znakem LF, bez dekorátorů): `adc1105ba02db452d0adda31f859945b969752e6d63c391ea9a07fef6023bf2f`.

<a id="symbol-cf9718a58680869d"></a>
<a id="symbol-symbol-cf9718a58680869d"></a>

### test_tik_planovace_bez_klice_neposila_2026_11_09._SF.__init__

`SYMBOL-cf9718a58680869d` · zdrojové řádky 182–183 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def __init__(self):
```

**Účel:** Vynuluje čítač.

**Vstupy a předpoklady:** self.

**Výstup:** None.

**Postup a rozhodování:** n = 0.

**Vedlejší účinky:** Atribut instance.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Konstrukce _SF.

**Životní cyklus:** Instance jednoho testu.

Otisk přesných řádků 182–183 (spojených znakem LF, bez dekorátorů): `45c5db9ee00acca62ecb1a4ee774d2e0bfa1935b5e24346e5bcb3dd626423a62`.

<a id="symbol-d0e8548e09667b3b"></a>
<a id="symbol-symbol-d0e8548e09667b3b"></a>

### test_tik_planovace_bez_klice_neposila_2026_11_09._SF.__call__

`SYMBOL-d0e8548e09667b3b` · zdrojové řádky 185–187 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def __call__(self):
```

**Účel:** Započítá otevření a vrátí sebe jako kontext.

**Vstupy a předpoklady:** self.

**Výstup:** self.

**Postup a rozhodování:** n += 1, vrátí self.

**Vedlejší účinky:** Mutuje čítač.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** jeden_tik.

**Životní cyklus:** Instance jednoho testu.

Otisk přesných řádků 185–187 (spojených znakem LF, bez dekorátorů): `7b914313f87f59af0b53b50864238115a6541a5370ecd1b87a31ca6bcc973d56`.

<a id="symbol-6b9ba7f4d61f631c"></a>
<a id="symbol-symbol-6b9ba7f4d61f631c"></a>

### test_tik_planovace_bez_klice_neposila_2026_11_09._SF.__aenter__

`SYMBOL-6b9ba7f4d61f631c` · zdrojové řádky 189–190 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def __aenter__(self):
```

**Účel:** Předá inertní objekt místo relace.

**Vstupy a předpoklady:** self.

**Výstup:** object().

**Postup a rozhodování:** Vrátí nový object.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Objekt nemá žádné DB metody.

**Volající a návaznosti:** async with v jeden_tik.

**Životní cyklus:** Jeden kontext.

Otisk přesných řádků 189–190 (spojených znakem LF, bez dekorátorů): `489a04b6faa392a0ed46e68797a07ea5023a7dd248208074cd6617f2eab1497a`.

<a id="symbol-ed0b4243bfccdfa4"></a>
<a id="symbol-symbol-ed0b4243bfccdfa4"></a>

### test_tik_planovace_bez_klice_neposila_2026_11_09._SF.__aexit__

`SYMBOL-ed0b4243bfccdfa4` · zdrojové řádky 192–193 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def __aexit__(self, *a):
```

**Účel:** Ukončí kontext bez potlačení výjimky.

**Vstupy a předpoklady:** self, *a.

**Výstup:** False.

**Postup a rozhodování:** Vrátí False.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Výjimky se propustí.

**Volající a návaznosti:** async with v jeden_tik.

**Životní cyklus:** Jeden kontext.

Otisk přesných řádků 192–193 (spojených znakem LF, bez dekorátorů): `848c5308f9241d1d6340c1de75de145714f2f7ce297b8b532c95fc8033a0ca3e`.

<a id="symbol-cc34f5b27bd45636"></a>
<a id="symbol-symbol-cc34f5b27bd45636"></a>

### _SFDB

`SYMBOL-cc34f5b27bd45636` · zdrojové řádky 208–219 · stav **NEPROVEDENO** · nová deterministická identita.

```python
class _SFDB:
```

**Účel:** Obalí testovou DB relaci do tvaru session factory pro plánovač.

**Vstupy a předpoklady:** db: testová relace.

**Výstup:** Instance použitelná jako factory i asynchronní kontext.

**Postup a rozhodování:** __call__ vrátí sebe, __aenter__ vrátí předanou relaci, __aexit__ vrátí False.

**Vedlejší účinky:** Žádné; relaci nezavírá ani necommituje.

**Chyby a meze:** Všechna otevření sdílí jednu relaci.

**Volající a návaznosti:** test_produkcni_konfigurace_falesny_klic_cela_cesta_2026_11_09.

**Životní cyklus:** Instance jednoho tiku.

Otisk přesných řádků 208–219 (spojených znakem LF, bez dekorátorů): `6675b5d6f3f3d52ed4578dda3a21d30a88767f4b4377964edb94ecc99174cfce`.

<a id="symbol-b2569a548ed98f44"></a>
<a id="symbol-symbol-b2569a548ed98f44"></a>

### _SFDB.__init__

`SYMBOL-b2569a548ed98f44` · zdrojové řádky 209–210 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def __init__(self, db):
```

**Účel:** Uloží relaci.

**Vstupy a předpoklady:** self, db.

**Výstup:** None.

**Postup a rozhodování:** self.db = db.

**Vedlejší účinky:** Atribut instance.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Konstrukce _SFDB.

**Životní cyklus:** Instance jednoho tiku.

Otisk přesných řádků 209–210 (spojených znakem LF, bez dekorátorů): `dcf69973833e6a85c1be72483a65a1926b08b8ae0915d5a96e4d4a35d5eab3d4`.

<a id="symbol-7585bfb2bf09823a"></a>
<a id="symbol-symbol-7585bfb2bf09823a"></a>

### _SFDB.__call__

`SYMBOL-7585bfb2bf09823a` · zdrojové řádky 212–213 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def __call__(self):
```

**Účel:** Vrátí sebe jako kontext.

**Vstupy a předpoklady:** self.

**Výstup:** self.

**Postup a rozhodování:** Vrátí self.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** jeden_tik a postav_balicek.

**Životní cyklus:** Instance jednoho tiku.

Otisk přesných řádků 212–213 (spojených znakem LF, bez dekorátorů): `58df0c033815f7ed1964e792a631ac54d01688ea95ea64b3f5b96b0e32202053`.

<a id="symbol-5526516bafa44c5d"></a>
<a id="symbol-symbol-5526516bafa44c5d"></a>

### _SFDB.__aenter__

`SYMBOL-5526516bafa44c5d` · zdrojové řádky 215–216 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def __aenter__(self):
```

**Účel:** Předá uloženou testovou relaci.

**Vstupy a předpoklady:** self.

**Výstup:** self.db.

**Postup a rozhodování:** Vrátí self.db.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** async with v plánovači.

**Životní cyklus:** Jeden kontext.

Otisk přesných řádků 215–216 (spojených znakem LF, bez dekorátorů): `f1b36a420d44a0edceed12bbf3ac72b0ccdb5a50e6ce018b3e5e818d18dd070d`.

<a id="symbol-307cec255bd1eba9"></a>
<a id="symbol-symbol-307cec255bd1eba9"></a>

### _SFDB.__aexit__

`SYMBOL-307cec255bd1eba9` · zdrojové řádky 218–219 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def __aexit__(self, *a):
```

**Účel:** Ukončí kontext bez zavření relace.

**Vstupy a předpoklady:** self, *a.

**Výstup:** False.

**Postup a rozhodování:** Vrátí False.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Výjimky se propustí.

**Volající a návaznosti:** async with v plánovači.

**Životní cyklus:** Jeden kontext.

Otisk přesných řádků 218–219 (spojených znakem LF, bez dekorátorů): `8bbd1631703ff58996cefd56ead897f2a8ecb8f73e6d0a3886c4c3e42d6fc807`.

<a id="symbol-6c49fe1575c1bf23"></a>
<a id="symbol-symbol-6c49fe1575c1bf23"></a>

### _MistniWorker

`SYMBOL-6c49fe1575c1bf23` · zdrojové řádky 222–245 · stav **NEPROVEDENO** · nová deterministická identita.

```python
class _MistniWorker:
```

**Účel:** Spustí přes node místní schránku nad falešným úložištěm na `127.0.0.1` a dovolí ji spravovat.

**Vstupy a předpoklady:** token: náhodný správcovský token.

**Výstup:** Instance s url, token a procesem p.

**Postup a rozhodování:** __init__ spustí pomůcku `lokalni-schranka.js` bez proměnných `DONATION_*` a `GB_*`, jen s předaným tokenem, a z prvního řádku výstupu přečte url. admin volá správcovské API s tokenem. zavri ukončí proces.

**Vedlejší účinky:** Spouští podproces node a místní HTTP posluchač na smyčce.

**Chyby a meze:** Bez node nebo složky darovani-schranka test, který třídu používá, přeskočí; chybějící první řádek výstupu skončí AssertionError.

**Volající a návaznosti:** test_produkcni_konfigurace_falesny_klic_cela_cesta_2026_11_09.

**Životní cyklus:** Žije po dobu jednoho testu; zavírá se ve finally.

Otisk přesných řádků 222–245 (spojených znakem LF, bez dekorátorů): `b25e24921aa31ee9d9eba357d246572f1d8234d114465fb4075013a1d4e1b7e7`.

<a id="symbol-cb5b2c777cc1a905"></a>
<a id="symbol-symbol-cb5b2c777cc1a905"></a>

### _MistniWorker.__init__

`SYMBOL-cb5b2c777cc1a905` · zdrojové řádky 225–234 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def __init__(self, token: str):
```

**Účel:** Spustí místní schránku a zjistí její adresu.

**Vstupy a předpoklady:** self, token.

**Výstup:** None.

**Postup a rozhodování:** Zkopíruje prostředí bez `DONATION_*` a `GB_*`, nastaví `GB_SCHRANKA_ADMIN_TOKEN`, spustí node s pomůckou a z prvního řádku JSON přečte url.

**Vedlejší účinky:** Podproces a posluchač na `127.0.0.1`.

**Chyby a meze:** AssertionError, když proces nevypíše řádek.

**Volající a návaznosti:** Konstrukce _MistniWorker.

**Životní cyklus:** Proces běží do zavri.

Otisk přesných řádků 225–234 (spojených znakem LF, bez dekorátorů): `cd5f9b542a56523a356837040cc9d5a80c4ad5e9365b6ecb45f0dfcd3d59e222`.

<a id="symbol-b414dbd7f875e906"></a>
<a id="symbol-symbol-b414dbd7f875e906"></a>

### _MistniWorker.admin

`SYMBOL-b414dbd7f875e906` · zdrojové řádky 236–238 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def admin(self, metoda: str, cesta: str) -> httpx.Response:
```

**Účel:** Zavolá správcovské API místní schránky.

**Vstupy a předpoklady:** metoda a cesta.

**Výstup:** httpx.Response.

**Postup a rozhodování:** httpx.request na url + cesta s hlavičkou Bearer token a timeoutem 10 s.

**Vedlejší účinky:** HTTP požadavek na smyčku.

**Chyby a meze:** Síťové chyby se propustí.

**Volající a návaznosti:** Kontroly obsahu schránky v testu celé cesty.

**Životní cyklus:** Za běhu procesu.

Otisk přesných řádků 236–238 (spojených znakem LF, bez dekorátorů): `81cc432c3afca5a3dd32463a1ec43712a87975ce08c00850d67481fc83ead054`.

<a id="symbol-6d703e80b8c40f4e"></a>
<a id="symbol-symbol-6d703e80b8c40f4e"></a>

### _MistniWorker.zavri

`SYMBOL-6d703e80b8c40f4e` · zdrojové řádky 240–245 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def zavri(self):
```

**Účel:** Ukončí místní schránku.

**Vstupy a předpoklady:** self.

**Výstup:** None.

**Postup a rozhodování:** Zavře stdin a čeká až 5 s; při jakékoli chybě proces zabije.

**Vedlejší účinky:** Ukončí podproces.

**Chyby a meze:** Výjimky potlačí a proces zabije.

**Volající a návaznosti:** finally v testu celé cesty.

**Životní cyklus:** Konec instance.

Otisk přesných řádků 240–245 (spojených znakem LF, bez dekorátorů): `b0028c109b3d89eae1d00b2d2e0136bda05ce6b3ecf3a6ce6271de7905ed82c5`.

<a id="symbol-ae5951e31a66f11b"></a>
<a id="symbol-symbol-ae5951e31a66f11b"></a>

### _vyzkum_k_dispozici

`SYMBOL-ae5951e31a66f11b` · zdrojové řádky 248–253 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _vyzkum_k_dispozici() -> bool:
```

**Účel:** Zjistí, zda lze v testu projít i výzkumnou stranu.

**Vstupy a předpoklady:** Bez parametrů.

**Výstup:** bool.

**Postup a rozhodování:** Bez knihovny jsonschema vrátí False; jinak vrátí, zda existuje `vyzkum/schranka/vyzvedni.py`.

**Vedlejší účinky:** Import a kontrola existence souboru.

**Chyby a meze:** Neověřuje funkčnost výzkumných nástrojů.

**Volající a návaznosti:** test_produkcni_konfigurace_falesny_klic_cela_cesta_2026_11_09.

**Životní cyklus:** Jedno volání.

Otisk přesných řádků 248–253 (spojených znakem LF, bez dekorátorů): `3016dc413c7b96e10fe7c51e50fe3e25147146a3ae30c059ea33c41a866298b8`.

<a id="symbol-ff3a4815c5aa5289"></a>
<a id="symbol-symbol-ff3a4815c5aa5289"></a>

### test_produkcni_konfigurace_falesny_klic_cela_cesta_2026_11_09

`SYMBOL-ff3a4815c5aa5289` · zdrojové řádky 258–347 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def test_produkcni_konfigurace_falesny_klic_cela_cesta_2026_11_09(
        client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Projde celou cestu darování s produkčním tvarem konfigurace a vymyšleným klíčem: stavba, šifrování, nahrání do místní schránky a rozšifrování.

**Vstupy a předpoklady:** client, auth_headers, db, test_user, monkeypatch, tmp_path; node a složka darovani-schranka, jinak skip.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Vygeneruje dočasnou identitu age a zapíše soubor příjemců s jedním aktivním příjemcem falesny-hlavni. Spustí _MistniWorker a nastaví konfiguraci včetně skutečného HTTP jen na smyčku. Stav darování má být available a dropbox_configured True s důvodem `consent_missing` a příjemcem ze souboru. Po souhlasu a zapnutí vloží 12 glykémií. První tik plánovače má vrátit 1 a ve schránce je právě jeden objekt d/. Obsah začíná hlavičkou age, po rozšifrování obsahuje `manifest.json` a `entries.json` a manifest nese otisk klíče. Balíček má stav sent a druhý tik nic nepřidá. Je-li k dispozici `vyzkum/`, vyzvedne balíček s mazáním, ověří prázdnou schránku a projde intake s potvrzením.

**Vedlejší účinky:** Při případném vykonání: podproces node, HTTP jen na `127.0.0.1`, zápisy do testové DB a tmp_path, případně podprocesy výzkumných nástrojů.

**Chyby a meze:** Vymyšlený klíč a místní schránka nejsou provozní příjemce ani skutečná schránka. Bez node nebo darovani-schranka se test přeskočí. Výzkumná část proběhne jen podmíněně.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Worker se zavírá ve finally.

Otisk přesných řádků 258–347 (spojených znakem LF, bez dekorátorů): `287555f64a0845705fd8729d8284825ba56f587bfa1be0371d7ebe3bdcece90e`.

<a id="symbol-286054ef95cc239d"></a>
<a id="symbol-symbol-286054ef95cc239d"></a>

### test_produkcni_konfigurace_falesny_klic_cela_cesta_2026_11_09._py

`SYMBOL-286054ef95cc239d` · zdrojové řádky 330–334 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def _py(*args):
```

**Účel:** Spustí výzkumný nástroj jako podproces a vrátí jeho výstup.

**Vstupy a předpoklady:** Argumenty příkazu.

**Výstup:** stdout podprocesu.

**Postup a rozhodování:** subprocess.run s aktuálním Pythonem v adresáři vyzkum, upraveným prostředím a timeoutem 300 s; nenulový návrat je AssertionError s koncem výstupu.

**Vedlejší účinky:** Podproces.

**Chyby a meze:** AssertionError při selhání nástroje.

**Volající a návaznosti:** Výzkumná část testu celé cesty.

**Životní cyklus:** Closure jednoho testu.

Otisk přesných řádků 330–334 (spojených znakem LF, bez dekorátorů): `49035d201edda361853b87f94a5b37e14846401f32a4eb78d017e3da6a9ea8ed`.

<a id="symbol-3c7e174d9ce930f8"></a>
<a id="symbol-symbol-3c7e174d9ce930f8"></a>

### test_produkcni_konfigurace_bez_klice_status_a_zapnuti_rika_proc_2026_11_09

`SYMBOL-3c7e174d9ce930f8` · zdrojové řádky 352–366 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def test_produkcni_konfigurace_bez_klice_status_a_zapnuti_rika_proc_2026_11_09(
        client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Ověří, že bez klíče aplikace uvidí nedostupnost s důvodem a zapnutí skončí 409.

**Vstupy a předpoklady:** client, auth_headers, db, test_user, monkeypatch, tmp_path.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Stav darování má available False, reason_code `no_recipients` a next_send_after null. Po udělení souhlasu vrátí POST enable 409 s `no_recipients` v těle. Žádný HTTP požadavek do schránky.

**Vedlejší účinky:** Zápis souhlasu do testové DB a dočasné náhrady konfigurace.

**Chyby a meze:** Neověřuje text, který ukáže mobilní aplikace.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu; platí společný přijatý kontext testování.

Otisk přesných řádků 352–366 (spojených znakem LF, bez dekorátorů): `77bb106ce3a6fcbbe747a0a0c9aae04a6e16d8838d0280f26a6a6ee7e6ee90cb`.

<a id="symbol-d9534f0c08adadc7"></a>
<a id="symbol-symbol-d9534f0c08adadc7"></a>

### test_bez_klice_odvolani_bez_http_2026_11_09

`SYMBOL-d9534f0c08adadc7` · zdrojové řádky 371–378 · stav **NEPROVEDENO** · nová deterministická identita.

```python
async def test_bez_klice_odvolani_bez_http_2026_11_09(client, auth_headers, monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Ověří, že odeslání odvolání bez klíče u uživatele, který nic neodvolal ani neodeslal, neudělá žádný HTTP požadavek.

**Vstupy a předpoklady:** client, auth_headers, monkeypatch, tmp_path.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** POST `revocation/send` má vrátit 200 nebo 409 a seznam požadavků zůstane prázdný.

**Vedlejší účinky:** Dočasné náhrady konfigurace a transportu; požadavek do testového klienta.

**Chyby a meze:** Přijímá dva stavové kódy, takže konkrétní odpověď neurčuje. Mazání dříve odeslaných dat při odvolání bez klíče kryje test_odvolani_do_schranky_smaze_odeslane_2026_10_25.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu; platí společný přijatý kontext testování.

Otisk přesných řádků 371–378 (spojených znakem LF, bez dekorátorů): `61370adee1316ea6a7ab63793803311db5f407b99d4819febf462df98bb16d18`.
