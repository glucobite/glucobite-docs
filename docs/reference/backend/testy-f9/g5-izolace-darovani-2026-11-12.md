# Izolace darování v plné bráně G5: testový strážce

Plná brána G5 spouští celou backendovou sadu uvnitř produkčního kontejneru, a proto testy vidí jeho prostředí. Když majitel 11. 11. 2026 zapnul na serveru darování, přečetly testy výchozího stavu darování skutečné proměnné `DONATION_*` a první pokus o nasazení backendu 1.55.1 se zastavil. Od commitu `a31ea5159` je společný `backend/tests/conftest.py` z prostředí sady odstraňuje. Tato stránka popisuje tuto změnu a dva testy, které ji hlídají.

[Rozcestník této reference](README.md) · [Vývojová příručka](../../../vyvoj/testy-darovani-a-historie.md) · [Plná brána](../../../provoz/plna-brana.md) · [Nasazení 12. listopadu](../../../zmeny/vydani.md#nasazeni-syai-hc-20261112)

## Původ a způsob čtení

Celý zdroj `backend/tests/test_g5_izolace_darovani_2026_11_12.py` byl přečten ve stavu HEAD `4d4e063ba`, SHA-256 `75708248ccde38f2d47174979eb93bf620912dc4b3c9be994bf745088b40a66e`, 20 řádků s konci LF. Soubor přibyl spolu se změnou `conftest.py` v commitu `a31ea5159` (12. 11. 2026). Ten je předkem revize `d240ba394`, ze které projekt podle evidence nasadil backend 1.55.1 dne 12. 11. 2026 v 07:31. Rozsahy určilo ruční čtení řádků bez parseru aplikace. **Žádný zde popsaný test ani aplikační import nebyl vykonán.**

Ve zdroji jsou dvě vlastní definice, obě test_ funkce bez dekorátorů a bez parametrů. Modul importuje `os` a `settings` z `config`. Doplňkové deklarace nemá.

## Změna společného conftestu

`backend/tests/conftest.py` (HEAD `4d4e063ba`, SHA-256 `65f9ce2b80f5d36101c0e1943fd33f639b66ec31179490f50aae0205e3d4c03f`) nastavuje prostředí při svém načtení, ještě před importem aplikace. Na řádcích 106–115 přibyl blok, který z `os.environ` smaže každou proměnnou, jejíž název po převodu na velká písmena začíná `DONATION_`. Stojí hned za odstřižením pošty (`SMTP_USER`, `SMTP_PASSWORD`, `SMTP_HOST` a `CRASH_REPORT_EMAIL_TO` se nastaví na prázdný řetězec) a před nastavením `ENVIRONMENT=test`.

Proměnné se mažou, ne nastavují na prázdný řetězec. Komentář ve zdroji to zdůvodňuje tím, že `donation_enabled` je logická hodnota. V sadě pak platí výchozí hodnoty z `backend/config.py`: `donation_enabled` je `False`, `donation_recipients` a `donation_dropbox_url` jsou prázdné. Testy, které potřebují darování zapnuté, si ho podle komentáře nastavují samy.

Blok nemá vlastní pojmenovanou jednotku, a proto nemá ani samostatnou identitu v registru. Ostatní funkce a fixtures conftestu se o deset řádků posunuly, jinak se nezměnily.

**Meze:** Blok čistí jen proměnné procesu. `Settings` v `config.py` čte navíc soubor `.env` v pracovním adresáři procesu (`env_file=".env"`). Hodnoty z takového souboru tento blok neodstraní. Plná brána ale spouští pytest v kopii repozitáře vytvořené příkazem `git archive HEAD` (`/tmp/k2src/backend`, viz `docker/_brana-spolecne.sh` a `docker/run-full-gate.sh`). Soubor `.env` v Gitu není, a proto se do této kopie podle zdroje brány nedostane; serverové hodnoty má kontejner jen jako proměnné prostředí (`env_file` v `docker/docker-compose.yml`), které blok odstraní. Kdyby se sada spustila z adresáře s vlastním `.env`, zachytil by to druhý test níže, ale jen u tří kontrolovaných hodnot.

## Co uvádí projekt o nasazení

Podle `CHANGELOG-BACKEND.md` (`[1.55.1]`) zastavila brána G5 první pokus z revize `069fd592f` 12. 11. 2026 v 06:27: **7 z 7 805** testů bylo červených a na serveru se nic nezměnilo. Oprava byla jen v testech. Changelog uvádí ověření v Dockeru s prostředím jako na serveru (139 / 0) a mutaci bez ochrany, při které 9 testů selhalo. Otisk zdroje se změnil z `71E389C3` na `491D8F7F`, protože se změnil `backend/tests`. Druhý pokus z `d240ba394` prošel: **7 797 prošlo / 0 padlo / 10 přeskočeno**. Jde o převzatý projektový výsledek, ne o běh dokumentátora.

## Přehled definic

- [test_zadne_donation_promenne_v_prostredi_testu_2026_11_12](#symbol-e8bf2deeffdd67ad) — Hlídá, že conftest v prostředí testu nenechal žádnou proměnnou `DONATION_*`.
- [test_darovani_v_testech_ma_vychozi_hodnoty_2026_11_12](#symbol-de052ebd2bd43b58) — Hlídá, že nastavení darování má v sadě výchozí hodnoty: vypnuto, bez schránky a bez příjemců.

## Jednotlivé definice

<a id="symbol-e8bf2deeffdd67ad"></a>
<a id="symbol-symbol-e8bf2deeffdd67ad"></a>

### test_zadne_donation_promenne_v_prostredi_testu_2026_11_12

`SYMBOL-e8bf2deeffdd67ad` · zdrojové řádky 12–14 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_zadne_donation_promenne_v_prostredi_testu_2026_11_12():
```

**Účel:** Hlídá, že conftest v prostředí testu nenechal žádnou proměnnou `DONATION_*`.

**Vstupy a předpoklady:** Bez parametrů; čte `os.environ` v okamžiku testu.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Sestaví seznam názvů proměnných, které po převodu na velká písmena začínají `DONATION_`, a očekává prázdný seznam. Chybová zpráva vypíše zbylé názvy, ne jejich hodnoty.

**Vedlejší účinky:** Žádné; jen čtení prostředí procesu.

**Chyby a meze:** Test vidí prostředí až v době svého běhu. Proměnnou, kterou by jiný test nastavil a neuklidil, by také ohlásil. Nekontroluje soubor `.env` ani hodnoty už načtené do `settings`.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán. Hlídá blok v `backend/tests/conftest.py` popsaný výše.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu; platí společný přijatý kontext testování.

Otisk přesných řádků 12–14 (spojených znakem LF, bez dekorátorů): `015ac38a1166b4c9e850f7ce12f36d6feb9d9a2294fd8b71d59599ef3592bfbf`.

<a id="symbol-de052ebd2bd43b58"></a>
<a id="symbol-symbol-de052ebd2bd43b58"></a>

### test_darovani_v_testech_ma_vychozi_hodnoty_2026_11_12

`SYMBOL-de052ebd2bd43b58` · zdrojové řádky 17–20 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_darovani_v_testech_ma_vychozi_hodnoty_2026_11_12():
```

**Účel:** Hlídá, že nastavení darování má v sadě výchozí hodnoty: vypnuto, bez schránky a bez příjemců.

**Vstupy a předpoklady:** Bez parametrů; čte modulový objekt `settings` z `config`, vytvořený při prvním importu.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Očekává `settings.donation_enabled is False`, prázdné `settings.donation_dropbox_url` a prázdné `settings.donation_recipients`.

**Vedlejší účinky:** Žádné; jen čtení nastavení.

**Chyby a meze:** Kontroluje jen tři hodnoty; `donation_recipients_file` a limity darování neověřuje. Protože `settings` čte i soubor `.env`, zachytí na rozdíl od prvního testu i hodnoty z takového souboru. Výsledek závisí také na tom, zda jiný test nechal `settings` změněné; běžné změny přes `monkeypatch` pytest po testu vrací.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán. Výchozí hodnoty pocházejí z `backend/config.py`.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu; platí společný přijatý kontext testování.

Otisk přesných řádků 17–20 (spojených znakem LF, bez dekorátorů): `d0c6b39c156cc974893e2d9bb7e6af8a950d86d6657032c6bde689e4d9a4034e`.
