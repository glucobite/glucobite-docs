# Libre: serverový poller, API a schémata — úplná reference

[Reference](../README.md) · [Serverový průchod Libre](../../technika/libre-server.md)

Úplný výklad 47 definic. Původní těla byla prověřena 144 izolovanými kontrolami s vymezenými nosiči. Společný guard a uložení samotných glykémií mají vlastní výklad; zde jsou při vykonání nahrazené. Skutečný poskytovatel, telefon, PostgreSQL a klinické převzetí nebyly zkoušeny.


**Platnost dotčených modulů:** `backend/routers/libre.py` — přezkum celého souboru 22. října 2026. Aktuální výklad zachovává stejná pravidla; mění se pouze vymezené textové hlášky. Rozsah ostatních modulů na této stránce se tím nerozšiřuje. [Provedené kontroly a jejich meze](../../vyvoj/overeni-dokumentace.md#overeni-serverove-texty-20261022).

## Modul `backend/services/libre_link_up_poller.py`

<a id="symbol-fa841900f9e06991"></a>
### `_safe_host`

**ID:** `SYMBOL-fa841900f9e06991` · **Umístění:** `backend/services/libre_link_up_poller.py:105`

```python
_safe_host(host: Optional[str]) -> str
```

Omezí cílový host na povolený tvar LibreView.

**Vstupy, výsledek, účinky a meze:** None/prázdný vstup vrací evropský host. Text ořízne a převede na malá písmena, porovná api[-region].libreview.io, region má 1–8 písmen/číslic. Neplatný neprázdný host zkráceně zaloguje a použije EU fallback. Nejde o ověření DNS ani seznam podporovaných regionů. Volá se při připojení, JSON redirectu a čtení uloženého regionu.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-9ae6eecc9a23505a"></a>
### `_LluError`

**ID:** `SYMBOL-9ae6eecc9a23505a` · **Umístění:** `backend/services/libre_link_up_poller.py:155`

```python
_LluError(Exception)
```

Nese klasifikaci chyby poskytovatele.

**Vstupy, výsledek, účinky a meze:** Exception má code, stage a volitelný HTTP status. Vlastní HTTP helpery je sestavují z konstant a statusu, nikoli těla odpovědi. Obecná chyba se liší od auth podtřídy, která zneplatňuje token cache.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-be49ee2cb2a19338"></a>
### `_LluError.__init__`

**ID:** `SYMBOL-be49ee2cb2a19338` · **Umístění:** `backend/services/libre_link_up_poller.py:166`

```python
__init__(self, code: str, *, stage: str='', status: Optional[int]=None)
```

Uloží kód a místo chyby.

**Vstupy, výsledek, účinky a meze:** Code předá Exception a uloží spolu se stage/status. Výchozí stage je prázdný text, status None. Bez sítě, logování a validace povolených kódů.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-aaf92409cedefb75"></a>
### `_LluAuthError`

**ID:** `SYMBOL-aaf92409cedefb75` · **Umístění:** `backend/services/libre_link_up_poller.py:173`

```python
_LluAuthError(_LluError)
```

Rozlišuje chybu autentizace u poskytovatele.

**Vstupy, výsledek, účinky a meze:** Dědí konstruktor bez změny. Používá se pro 401/403 a login bez tokenu. Connections i graph mají jeden vlastní auth retry; konečná auth chyba odstraní cache.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-a2ec987b9d91430f"></a>
### `patient_state`

**ID:** `SYMBOL-a2ec987b9d91430f` · **Umístění:** `backend/services/libre_link_up_poller.py:200`

```python
patient_state(user_id: int) -> Optional[dict]
```

Vrací poslední procesní stav výběru člověka.

**Vstupy, výsledek, účinky a meze:** Pod user_id vrací mělkou kopii dictu status/patients_count/checked_at, nebo None. Změna vrácených skalárních polí neovlivní uložený stav. Restart mapu odstraní.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-2490cac6b4616a3e"></a>
### `_set_patient_state`

**ID:** `SYMBOL-2490cac6b4616a3e` · **Umístění:** `backend/services/libre_link_up_poller.py:206`

```python
_set_patient_state(user_id: int, status: str, count: Optional[int]) -> None
```

Zapamatuje výsledek ověření osoby.

**Vstupy, výsledek, účinky a meze:** Přepíše mapu účtu hodnotami status, count a aware UTC ISO checked_at. Nemá TTL, zámek ani commit. Neúspěšný síťový pokus tento stav sám nemaže.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-dd4e5b4634406a18"></a>
### `LluPatientChoiceError`

**ID:** `SYMBOL-dd4e5b4634406a18` · **Umístění:** `backend/services/libre_link_up_poller.py:214`

```python
LluPatientChoiceError(ValueError)
```

Nese nevyřešenou nebo neplatnou volbu člověka.

**Vstupy, výsledek, účinky a meze:** ValueError s code a patients. Nabídka obsahuje ID a iniciály. Router ji zachytává před obecným ValueError, aby zachoval strukturovanou chybu místo 502.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-d099b610efc52edb"></a>
### `LluPatientChoiceError.__init__`

**ID:** `SYMBOL-d099b610efc52edb` · **Umístění:** `backend/services/libre_link_up_poller.py:222`

```python
__init__(self, code: str, patients: list[dict])
```

Připojí nabídku lidí ke konkrétní chybě volby.

**Vstupy, výsledek, účinky a meze:** Code předá ValueError, uloží code/patients. Seznam nekopíruje ani nevaliduje. Chyba vzniká po loginu a connections, ale před uložením nových přihlašovacích údajů.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-2038d7d0f7c84203"></a>
### `_patient_id_of`

**ID:** `SYMBOL-2038d7d0f7c84203` · **Umístění:** `backend/services/libre_link_up_poller.py:228`

```python
_patient_id_of(connection: object) -> Optional[str]
```

Vytáhne ID člověka z jednoho spojení.

**Vstupy, výsledek, účinky a meze:** Nedict nebo patientId None/prázdný text vrací None; ostatní převádí přes str. Neověřuje URL znaky ani délku ID poskytovatele. Klientova explicitní volba má samostatnou Pydantic validaci.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-a24903eef1c76294"></a>
### `_initials`

**ID:** `SYMBOL-a24903eef1c76294` · **Umístění:** `backend/services/libre_link_up_poller.py:237`

```python
_initials(connection: dict) -> str
```

Vytvoří označení člověka pro nabídku výběru.

**Vstupy, výsledek, účinky a meze:** Z neprázdných stringů firstName a lastName vezme první znak po trim, uppercase a tečku. Spojí mezerou, bez jmen vrátí ?. Celé jméno do výsledku neposílá.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-88e7e3071e1b7040"></a>
### `_patients_summary`

**ID:** `SYMBOL-88e7e3071e1b7040` · **Umístění:** `backend/services/libre_link_up_poller.py:246`

```python
_patients_summary(connections: list) -> list[dict]
```

Připraví nabídku lidí v původním pořadí.

**Vstupy, výsledek, účinky a meze:** Přeskočí položky bez ID, ostatním přiřadí patient_id/initials. Neredukuje duplicitní ID; počet nemusí znamenat počet unikátních lidí.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-70a2270a5d90f9b9"></a>
### `status_patient_fields`

**ID:** `SYMBOL-70a2270a5d90f9b9` · **Umístění:** `backend/services/libre_link_up_poller.py:256`

```python
status_patient_fields(user_id: int, stored_patient_id: Optional[str]) -> dict
```

Spojí uloženou volbu s procesním stavem.

**Vstupy, výsledek, účinky a meze:** Patient_id přebírá z parametru, patient_status a patients_count z mapy účtu nebo None. Checked_at API neposílá; stav nemá zveřejněný čas platnosti.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-f148b82d98059a91"></a>
### `_as_connection_list`

**ID:** `SYMBOL-f148b82d98059a91` · **Umístění:** `backend/services/libre_link_up_poller.py:266`

```python
_as_connection_list(raw: object) -> list
```

Normalizuje dnešní seznam a starší dict odpověď.

**Vstupy, výsledek, účinky a meze:** Dict obalí do jednočlenného listu, list mělkou kopií zachová, ostatní typy změní na prázdný list. Samotné osoby zde neověřuje.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-997d1c80c09d1d0e"></a>
### `_LluSession`

**ID:** `SYMBOL-997d1c80c09d1d0e` · **Umístění:** `backend/services/libre_link_up_poller.py:274`

```python
_LluSession()
```

Drží dočasnou přihlášenou relaci poskytovatele.

**Vstupy, výsledek, účinky a meze:** Dataclass: token, account_id jako SHA-256 účtu, host, optional patient_id, expires_at v epoch sekundách. Cache je procesní per user_id. Warm cache po connect má patient_id ještě None; sync jej doplní. Není to uložený DB token.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-ff0d115b16774fcc"></a>
### `_base_headers`

**ID:** `SYMBOL-ff0d115b16774fcc` · **Umístění:** `backend/services/libre_link_up_poller.py:288`

```python
_base_headers() -> dict
```

Sestaví hlavičky kompatibilního LLU klienta.

**Vstupy, výsledek, účinky a meze:** Nový dict používá LLU_VERSION 4.16.0, identifikaci iOS, JSON a gzip/deflate bez brotli. Neobsahuje auth. Jde o implementaci kódu, nikoli doložené oficiální veřejné API nebo nově ověřené přijetí poskytovatelem.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-ccd6d3cc6e33fe9b"></a>
### `_is_num`

**ID:** `SYMBOL-ccd6d3cc6e33fe9b` · **Umístění:** `backend/services/libre_link_up_poller.py:303`

```python
_is_num(x: object) -> bool
```

Odliší číslo od textu a booleanu.

**Vstupy, výsledek, účinky a meze:** Int/float kromě bool vrací True. Sama nekontroluje konečnost; NaN a Infinity tímto helperem projdou.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-242daf24b9f462e5"></a>
### `_parse_glucose_value`

**ID:** `SYMBOL-242daf24b9f462e5` · **Umístění:** `backend/services/libre_link_up_poller.py:306`

```python
_parse_glucose_value(measurement: dict, unit_fallback: object=None)
```

Přeloží glukózu do mmol/l a pomocného mg/dl.

**Vstupy, výsledek, účinky a meze:** Jednotka z GlucoseUnits nebo fallback musí být číselné celé 0/1. Pro 0 vyžaduje číselné Value; přítomné číselné raw ValueInMgPerDl má potom přednost pro výpočet mmol/l jako raw/18.0. Bez číselného raw použije Value a dopočítá mg/dL násobením 18.0. Pro 1 vyžaduje ValueInMgPerDl a dělí 18.0. Přijímá výsledné mmol/l včetně 0.5–40.0. Text a bool nejsou číselné raw. Na rozdíl od mobilu backend u nepovinného raw neověřuje konečnost před jeho upřednostněním: NaN/Infinity se tak odmítne výsledným rozsahem místo návratu k Value. Nejednoznačnost vrací None. NaN/Infinity v kódu jednotky vyhodí výjimku při int ještě před odmítnutím; podrobné příklady uvádí převodová karta.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-25a84f492df86289"></a>
### `_parse_abbott_timestamp_utc`

**ID:** `SYMBOL-25a84f492df86289` · **Umístění:** `backend/services/libre_link_up_poller.py:348`

```python
_parse_abbott_timestamp_utc(ts: str, tz: ZoneInfo) -> Optional[datetime]
```

Převede čas poskytovatele na aware UTC.

**Vstupy, výsledek, účinky a meze:** ISO respektuje offset, bez něj přiřadí zadanou zónu. Potom zkouší M/d/yyyy h:mm:ss AM/PM s doslovnými mezerami; suffix není povinný a neznámý ponechá hodinu. ValueError/TypeError vrací None. DST mezeru ani dvojznačnost neodmítá, ZoneInfo použije fold=0. Zóna účtu Abbott se zde nezjišťuje.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-3dd2ea3a4d06ef0e"></a>
### `LibreLinkUpPoller`

**ID:** `SYMBOL-3dd2ea3a4d06ef0e` · **Umístění:** `backend/services/libre_link_up_poller.py:390`

```python
LibreLinkUpPoller()
```

Koordinuje serverové připojení, stahování a předání měření.

**Vstupy, výsledek, účinky a meze:** Vlastní session a Fernet; údaje jsou v LibreConnection, cache a stav osoby v procesních mapách. Sám nespouští smyčku. Síť, výběr osoby, metadata, parser a create_batch mají odlišné chybové a transakční hranice popsané v technické kapitole.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-425a0d7dda0cf278"></a>
### `LibreLinkUpPoller.__init__`

**ID:** `SYMBOL-425a0d7dda0cf278` · **Umístění:** `backend/services/libre_link_up_poller.py:393`

```python
__init__(self, db: AsyncSession, encryption_key: str) -> None
```

Připraví session a šifrování integrace.

**Vstupy, výsledek, účinky a meze:** Uloží db a vytvoří Fernet ze stringu/bytes. Vadný klíč může selhat v konstruktoru. Ověření použilo nový syntetický klíč; skutečná konfigurace nebyla čtena.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-de92c5fdfabb55c6"></a>
### `LibreLinkUpPoller._encrypt`

**ID:** `SYMBOL-de92c5fdfabb55c6` · **Umístění:** `backend/services/libre_link_up_poller.py:401`

```python
_encrypt(self, plain: str) -> str
```

Zašifruje přihlašovací řetězec.

**Vstupy, výsledek, účinky a meze:** UTF-8 bytes šifruje Fernet a vrací token jako string. Bez DB, sítě a vlastního catch. Zápis zajišťuje connect; ciphertext není deterministická identita vstupu.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-11921643f5b2dce9"></a>
### `LibreLinkUpPoller._decrypt`

**ID:** `SYMBOL-11921643f5b2dce9` · **Umístění:** `backend/services/libre_link_up_poller.py:404`

```python
_decrypt(self, enc: str) -> str
```

Obnoví jeden uložený přihlašovací údaj.

**Vstupy, výsledek, účinky a meze:** Fernet.decrypt a UTF-8 decode. InvalidToken zaznamená bez obsahu a přeloží na ValueError Failed to decrypt Libre credentials. Ostatní typové/dekódovací chyby tato větev nepokrývá.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-c2c3564018f16b2e"></a>
### `LibreLinkUpPoller._get_connection`

**ID:** `SYMBOL-c2c3564018f16b2e` · **Umístění:** `backend/services/libre_link_up_poller.py:411`

```python
_get_connection(self, user_id: int) -> Optional[LibreConnection]
```

Vyhledá připojení konkrétního účtu GlucoBite.

**Vstupy, výsledek, účinky a meze:** SELECT podle user_id, scalar_one_or_none, také neaktivní řádky. Jedinečnost zajišťuje modelový index. Neprovádí síť ani zápis.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-3f7b8cb53f99cb4a"></a>
### `LibreLinkUpPoller._tz`

**ID:** `SYMBOL-3f7b8cb53f99cb4a` · **Umístění:** `backend/services/libre_link_up_poller.py:418`

```python
_tz() -> ZoneInfo
```

Najde výchozí serverové pásmo pro Libre.

**Vstupy, výsledek, účinky a meze:** Settings.tz nebo Europe/Prague; chyba ZoneInfo rovněž vede na Prahu. Není to automatické určení zóny poskytovatele. Skutečné settings byly při vykonání nahrazeny.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-792281dabafba332"></a>
### `LibreLinkUpPoller._user_tz`

**ID:** `SYMBOL-792281dabafba332` · **Umístění:** `backend/services/libre_link_up_poller.py:425`

```python
_user_tz(self, user_id: int) -> ZoneInfo
```

Upřednostní zónu uloženou v profilu uživatele.

**Vstupy, výsledek, účinky a meze:** SELECT UserProfile.timezone podle user_id a převod ZoneInfo. Chybějící hodnota nebo zachycená chyba → _tz. Nemá rollback po DB chybě; PostgreSQL transakce tak nemusí být dále použitelná. Kontrola použila úzký profilový nosič v RAM SQLite.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-1e41a6ca53977d8e"></a>
### `LibreLinkUpPoller._auth_headers`

**ID:** `SYMBOL-1e41a6ca53977d8e` · **Umístění:** `backend/services/libre_link_up_poller.py:451`

```python
_auth_headers(sess: _LluSession, email: str) -> dict
```

Doplní autentizaci do nové sady hlaviček.

**Vstupy, výsledek, účinky a meze:** Authorization Bearer token, neprázdné account-id a login-id s e-mailem přidá k _base_headers. Nesíťuje ani neloguje. Vstupní sess/email musí patřit správnému účtu.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-5fd592232633e8a0"></a>
### `LibreLinkUpPoller._login`

**ID:** `SYMBOL-5fd592232633e8a0` · **Umístění:** `backend/services/libre_link_up_poller.py:459`

```python
_login(self, client: httpx.AsyncClient, email: str, password: str, host: str, redirects: int=0) -> _LluSession
```

Přihlásí účet a vytvoří dočasnou relaci.

**Vstupy, výsledek, účinky a meze:** POST /llu/auth/login, timeout určuje klient. 401/403 → auth chyba, jiný ne-200 → LLU chyba. JSON redirect s regionem a redirects<3 opakuje přes safe host, nejvýše čtyři pokusy. Bez tokenu auth chyba i při 200. Account-id je SHA-256 str(user.id), nebo prázdný. Číselný expires převezme bez kontroly konečnosti; ostatní typy nyní+3000 s. Samotný helper nezachytává síť, JSON decode a nečekané tvary.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-6f4fbe39c017c382"></a>
### `LibreLinkUpPoller._get_connections`

**ID:** `SYMBOL-6f4fbe39c017c382` · **Umístění:** `backend/services/libre_link_up_poller.py:510`

```python
_get_connections(self, client: httpx.AsyncClient, sess: _LluSession, email: str) -> list
```

Načte seznam objektů sledovaných lidí.

**Vstupy, výsledek, účinky a meze:** GET /llu/connections, 401/403 auth chyba, další ne-200 obecná. Data musí být neprázdný list, jinak no_connections. Vyfiltruje nedict položky; bez výsledku bad_connection. Prázdný seznam nedojde do pozdější větve patient_missing.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-34a0c54652cee746"></a>
### `LibreLinkUpPoller._get_graph`

**ID:** `SYMBOL-34a0c54652cee746` · **Umístění:** `backend/services/libre_link_up_poller.py:539`

```python
_get_graph(self, client: httpx.AsyncClient, sess: _LluSession, patient_id: str, email: str) -> dict
```

Načte graf vybrané osoby.

**Vstupy, výsledek, účinky a meze:** GET /llu/connections/{patient_id}/graph s interpolovaným ID. Status mapuje jako connections. Data typu dict vrátí, jiná data změní na {}. Neověřuje zde body ani čas.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-d7416bdb9a14bced"></a>
### `LibreLinkUpPoller._sensor_state`

**ID:** `SYMBOL-d7416bdb9a14bced` · **Umístění:** `backend/services/libre_link_up_poller.py:562`

```python
_sensor_state(connection: dict, now: datetime)
```

Předá metadata společnému vyhodnocení senzoru.

**Vstupy, výsledek, účinky a meze:** Deleguje cgm_ingest_guard.libre_sensor_state(connection,now). Interní heuristiky se zde neduplikují. V ověření Libre byla závislost nahrazená řízeným SensorState; společný guard má vlastní výklad a ověření.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-950a6865d26de163"></a>
### `LibreLinkUpPoller._with_absence`

**ID:** `SYMBOL-950a6865d26de163` · **Umístění:** `backend/services/libre_link_up_poller.py:572`

```python
_with_absence(conn, state, now: datetime)
```

Udrží první známou nepřítomnost senzoru.

**Vstupy, výsledek, účinky a meze:** Unknown zachová DB; první present=False zapíše now a vrátí kopii stavu s absent_since, first=True. Opakování čas neposouvá. Present=True jej smaže, ale first=False. Sama necommitne; první absenci volající potvrdí před graph, návrat senzoru čeká na pozdější commit.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-14504b5806815d3d"></a>
### `LibreLinkUpPoller._sensor_active`

**ID:** `SYMBOL-14504b5806815d3d` · **Umístění:** `backend/services/libre_link_up_poller.py:598`

```python
_sensor_active(cls, connection: dict, now: datetime)
```

Vrátí starší dvojici aktivita a metadata senzoru.

**Vstupy, výsledek, účinky a meze:** Bool(present) and expired is not True, plus dict serial/activated_at/expires_at. Používá kompatibilní seed, poller pracuje se SensorState přímo. Seed nebyl importován ani vykonán.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-ce852549796f7c37"></a>
### `LibreLinkUpPoller._append_item`

**ID:** `SYMBOL-ce852549796f7c37` · **Umístění:** `backend/services/libre_link_up_poller.py:615`

```python
_append_item(self, items: list, measurement: dict, unit_fallback, sensor_serial, tz: ZoneInfo, now: datetime) -> None
```

Převede jeden použitelný bod na GlucoseReadingItem.

**Vstupy, výsledek, účinky a meze:** Přeskočí nedict, odmítnutou hodnotu či čas a bod více než 5 minut napřed; dolní stáří neomezuje. Value round na dvě místa, raw mg/dl round a int, source libre_api, kalibrace False, klíč libre_api_epoch_s. Původní schéma vynucuje aware čas, délky a vlastní 15minutový limit. Konstrukce je v catch, ale parser jednotky před ním; chyba jednotky může propagovat.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-09d67a5abd920ceb"></a>
### `LibreLinkUpPoller._graph_to_items`

**ID:** `SYMBOL-09d67a5abd920ceb` · **Umístění:** `backend/services/libre_link_up_poller.py:643`

```python
_graph_to_items(self, graph: dict, sensor_serial, tz: ZoneInfo, now: datetime) -> list
```

Spojí aktuální hodnotu a historii s deduplikací.

**Vstupy, výsledek, účinky a meze:** Aktuální glucoseMeasurement je první, pak graphData v přijatém pořadí. Fallback jednotky historie je z aktuálního bodu. První idempotency_key vyhrává, až pak limit prvních 1440; neřadí podle času. Vadný tvar connection nebo nefinite jednotka může přerušit celý parser. Deduplikace této vrstvy neobsahuje osobu ani senzor.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-73d04c5e13b3014f"></a>
### `LibreLinkUpPoller.connect`

**ID:** `SYMBOL-73d04c5e13b3014f` · **Umístění:** `backend/services/libre_link_up_poller.py:674`

```python
connect(self, user_id: int, email: str, password: str, region: str=_DEFAULT_HOST, patient_id: Optional[str]=None) -> bool
```

Ověří účet a uloží připojení zvoleného člověka.

**Vstupy, výsledek, účinky a meze:** Safe host → login/connections s timeoutem 20 s. Auth → BAD_CREDENTIALS, jiné chyby této části → LIBRE_UNAVAILABLE. Explicitní ID musí být v nabídce; více bez volby → LLU_MULTIPLE_PATIENTS. Jediné ID vybere, nulový počet použitelných ID dovolí uložit None. Pak šifrování obou údajů, insert/update a commit, až potom cache a stav. Reconnect zachová staré sensor_* i last_sync. Select+insert není atomický upsert, bez vlastního zámku proti ticku.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-c6481ee25a5216e7"></a>
### `LibreLinkUpPoller.disconnect`

**ID:** `SYMBOL-c6481ee25a5216e7` · **Umístění:** `backend/services/libre_link_up_poller.py:741`

```python
disconnect(self, user_id: int) -> bool
```

Vypne serverové spojení a vyprázdní údaje.

**Vstupy, výsledek, účinky a meze:** Bez řádku False, mapy se nemění. Jinak is_active=False, enc_email/enc_password prázdné, patient_id=None, updated_at=now, commit a potom odstranění cache/stavu. Historická měření, region, last_sync a sensor_* zůstávají. Chyba commitu zabrání následnému úklidu map.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-6129c52fe11c1da4"></a>
### `LibreLinkUpPoller.get_status`

**ID:** `SYMBOL-6129c52fe11c1da4` · **Umístění:** `backend/services/libre_link_up_poller.py:756`

```python
get_status(self, user_id: int) -> dict
```

Vrátí uložený stav bez živého dotazu.

**Vstupy, výsledek, účinky a meze:** Bez aktivního řádku connected=False; jinak region, ISO časy, sensor_* a stav osoby. Connected znamená is_active, nikoli platné heslo či nová data. HTTP GET má vlastní přímou DB implementaci bez vytvoření Fernet služby.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-4b7ce0130e05b1d8"></a>
### `LibreLinkUpPoller.sync_from_db`

**ID:** `SYMBOL-4b7ce0130e05b1d8` · **Umístění:** `backend/services/libre_link_up_poller.py:776`

```python
sync_from_db(self, user_id: int) -> dict
```

Provede jeden pokus o stažení a příjem glykémií.

**Vstupy, výsledek, účinky a meze:** Disabled při chybějícím/neaktivním řádku či prázdném e-mailu; decrypt_failed při ValueError dešifrování. Volí zónu, obnoví cache při expires_at−120<=now, connections/graph mají samostatný auth retry. Uloženou osobu nenahradí; missing/selection_required vrací před graph s commit hostu. Aktualizuje senzor, první absenci commitne před graph. Fetch catch rollbackuje, auth odstraní cache; bez senzoru a graph 4xx kromě auth vrací no_sensor_no_graph. Transport má warning bez telemetrie. Parser je za catch; prázdný graf přesto ok a nový last_sync. Chyba guardu nezastaví create_batch, chyba parseru/ingestu může propagovat. Po příjmu commit a počty. Úplné větve a varianty odpovědi uvádí technická kapitola.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

## Modul `backend/routers/libre.py`

<a id="symbol-a6a9be1ed35ee184"></a>
### `_get_encryption_key`

**ID:** `SYMBOL-a6a9be1ed35ee184` · **Umístění:** `backend/routers/libre.py:52`

```python
_get_encryption_key() -> str
```

Vyžádá klíč pro Libre službu.

**Vstupy, výsledek, účinky a meze:** Settings.cred_encryption_key; prázdný → HTTP 500 Libre encryption key not configured. Neprázdný zde není validovaný Fernet klíč. Skutečné tajné hodnoty nebyly čteny.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-67040501db629a07"></a>
### `_service`

**ID:** `SYMBOL-67040501db629a07` · **Umístění:** `backend/routers/libre.py:65`

```python
_service(db: AsyncSession=Depends(get_db), key: str=Depends(_get_encryption_key)) -> LibreLinkUpPoller
```

Sestaví službu pro connect a disconnect.

**Vstupy, výsledek, účinky a meze:** Dependency vrací LibreLinkUpPoller(db,key), konstrukce může odmítnout vadný klíč. GET status tento helper nepoužívá.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-41b5fa0869aa197b"></a>
### `connect`

**ID:** `SYMBOL-41b5fa0869aa197b` · **Umístění:** `backend/routers/libre.py:82`

```python
connect(data: LibreConnectRequest, current_user=Depends(get_current_user), service: LibreLinkUpPoller=Depends(_service)) -> LibreConnectResponse
```

Připojí serverovou cestu pod aktuálním uživatelem.

**Vstupy, výsledek, účinky a meze:** POST s LibreConnectRequest, uživatelskou auth a souhlasovou bránou třetích stran. Předá všechna pole i user.id. Úspěch True/message; více osob → 409, neplatná volba → 422 se strukturovaným error/message/patients. ValueError obsahující BAD_CREDENTIALS → 401, další ValueError → 502. Obecné DB chyby nemapuje. Opakování přepíše vazbu; souběh služba nezamyká.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

**Současný text a význam:** Při více lidech vrací větev LLU_MULTIPLE_PATIENTS stav 409 a zprávu „Tento LibreLinkUp účet sleduje víc lidí. Vyberte, koho má GlucoBite sledovat — jeden LLU účet = jeden člověk.“ Nejde o automatický výběr člověka.

<a id="symbol-972a892b85a188c0"></a>
### `disconnect`

**ID:** `SYMBOL-972a892b85a188c0` · **Umístění:** `backend/routers/libre.py:126`

```python
disconnect(current_user=Depends(get_current_user), service: LibreLinkUpPoller=Depends(_service))
```

Odpojí serverovou cestu bez souhlasové brány.

**Vstupy, výsledek, účinky a meze:** Pod autentizovaným uživatelem volá službu a vrací None, deklarace HTTP 204. Ignoruje False při neexistujícím řádku. Šifrovací klíč je stále dependency. Historii zachová; telefonní stahování nevypíná.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-fcc2fb79451214f3"></a>
### `get_status`

**ID:** `SYMBOL-fcc2fb79451214f3` · **Umístění:** `backend/routers/libre.py:139`

```python
get_status(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> LibreStatusResponse
```

Čte stav přímo z DB bez šifrovacího klíče.

**Vstupy, výsledek, účinky a meze:** SELECT podle current_user.id, bez aktivního řádku connected=False a ostatní None. Jinak metadata a procesní stav osoby. Bez sítě, zápisu a souhlasové brány. Stav osoby po restartu nemusí být znám.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

## Modul `backend/schemas/libre.py`

<a id="symbol-d7ac0bc585166cb2"></a>
### `LibreConnectRequest`

**ID:** `SYMBOL-d7ac0bc585166cb2` · **Umístění:** `backend/schemas/libre.py:22`

```python
LibreConnectRequest(BaseModel)
```

Definuje údaje připojení a volbu osoby.

**Vstupy, výsledek, účinky a meze:** Email/password string 1–255, bez EmailStr a trim. Region default EU, max 64 a přesný lowercase host pattern. Patient_id None nebo 1–100 znaků A–Z/a–z/0–9/pomlčka. Extra pole standardně ignoruje. Skutečné přihlášení a členství osoby ověřuje služba.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-2fb502f79c08cc99"></a>
### `LibrePatientOption`

**ID:** `SYMBOL-2fb502f79c08cc99` · **Umístění:** `backend/schemas/libre.py:48`

```python
LibrePatientOption(BaseModel)
```

Pojmenuje položku nabídky sledovaných lidí.

**Vstupy, výsledek, účinky a meze:** Patient_id a initials jsou povinné stringy bez dalších mezí. HTTPException však sestavuje dict; model není response_model trasy a není samostatnou komponentou dnešního OpenAPI exportu.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-2e85ba4ee34d4fb0"></a>
### `LibreConnectResponse`

**ID:** `SYMBOL-2e85ba4ee34d4fb0` · **Umístění:** `backend/schemas/libre.py:55`

```python
LibreConnectResponse(BaseModel)
```

Potvrdí dokončené serverové připojení.

**Vstupy, výsledek, účinky a meze:** Connected:boolean a message:string povinné. Úspěšný handler vrací True a LibreLinkUp připojen. Neobsahuje novou glykémii, čerstvost ani běh telefonu.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).

<a id="symbol-a17da7a29766865a"></a>
### `LibreStatusResponse`

**ID:** `SYMBOL-a17da7a29766865a` · **Umístění:** `backend/schemas/libre.py:60`

```python
LibreStatusResponse(BaseModel)
```

Definuje uložený stav připojení a osoby.

**Vstupy, výsledek, účinky a meze:** Connected povinný; region, last_sync, sensor_serial, sensor_activated_at, sensor_expires_at, patient_id, patient_status, patients_count mají None default. Časy jsou stringy, status volný string bez enum; nula lidí se liší od neznámého počtu. Checked_at není součást odpovědi.

**Souvislosti:** [Serverový průchod](../../technika/libre-server.md), [API](../../api/operace/libre.md), [převod hodnot a času](../../medicina/prijem-libre.md), [úlohy sběru](../../technika/sber-planovane-ulohy.md).
