# Router a datové typy souhlasů

[Reference](../README.md) · [Souhlasy](../../technika/souhlasy.md) · [Přesné serverové chování](../../technika/souhlasy-server.md) · [API](../../api/souhlasy.md)

Úplná významová reference uvedených modulů, dohromady 57 symbolů v šesti souborech. Ověřeno 96 izolovanými scénáři původních těl s výslovnými nosiči prostředí; přesné časové hranice s pevnými hodinami. HTTP/auth/SQL server se nespouštěl.

## Modul `backend/routers/consents.py`

<a id="symbol-69f3c05ff41e72ee"></a>
### `ConsentGrantRequest`

**ID:** `SYMBOL-69f3c05ff41e72ee` · **Umístění:** `backend/routers/consents.py:47`

```python
ConsentGrantRequest(BaseModel)
```

Tělo grant: povinný ConsentPurpose; volitelné version>=1, locale s výchozím cs a délkou do 10, source do 20 a text_hash do 64 znaků, všechna tato pole mohou být null.

**Vstupy, výsledek, účinky a meze:** Neověřuje hex ani přesnou délku hashe, povolené jazyky či enum source. Pydantic převody nejsou obecně strict. Významové porovnání katalogu/verze dělá služba. Neznámý účel a strukturální chyba vedou před handlerem k 422.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-818cc57785e6f2f2"></a>
### `ConsentItem`

**ID:** `SYMBOL-818cc57785e6f2f2` · **Umístění:** `backend/routers/consents.py:59`

```python
ConsentItem(BaseModel)
```

Výstup jednoho účelu: purpose/status, nullable verze a oba jazyky, časy, needs_reconsent a text_available s výchozí False.

**Vstupy, výsledek, účinky a meze:** Status není vstupní enum; model sám neověří vztah statusu a časů. Null shown_locale znamená neznámý historický jazyk. Mutační odpověď nechává needs_reconsent na výchozí False.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-aab98681f1f4fadf"></a>
### `ZastavenyUcel`

**ID:** `SYMBOL-aab98681f1f4fadf` · **Umístění:** `backend/routers/consents.py:85`

```python
ZastavenyUcel(BaseModel)
```

Výstup pozastaveného účelu s povinným purpose/duvod a nullable dnu_po_lhute.

**Vstupy, výsledek, účinky a meze:** Není změnou uloženého souhlasu. Tvoří jej GET po samostatném vyhodnocení lhůt; samotný model nepřepočítává čas.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-971f5df7e0c1ee9c"></a>
### `LhutaInfo`

**ID:** `SYMBOL-971f5df7e0c1ee9c` · **Umístění:** `backend/routers/consents.py:105`

```python
LhutaInfo(BaseModel)
```

API tvar přepínače/lhůty, dvou seznamů účelů a mapy zbývajících dnů; výchozí neaktivní, prázdné seznamy a mapa.

**Vstupy, výsledek, účinky a meze:** Seznamy názvů nejsou enum. None lhůta se liší od nuly; výstup přebírá hodnoty reconsent_stav. Pydantic konstrukce není důkazem úspěšného SQL vyhodnocení.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-c3c91c7f0dd2327c"></a>
### `ConsentStatusResponse`

**ID:** `SYMBOL-c3c91c7f0dd2327c` · **Umístění:** `backend/routers/consents.py:131`

```python
ConsentStatusResponse(BaseModel)
```

Obálka povinného seznamu consents plus výchozí LhutaInfo a prázdných zastavene_ucely.

**Vstupy, výsledek, účinky a meze:** Sdružuje tři významy: uložené rozhodnutí, dostupnou lhůtu a dočasné pozastavení. Počet/unikátnost účelů zde nevynucuje; šest položek vytváří služba.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-e555f7ee91758a15"></a>
### `_service`

**ID:** `SYMBOL-e555f7ee91758a15` · **Umístění:** `backend/routers/consents.py:151`

```python
_service(db: AsyncSession=Depends(get_db)) -> ConsentService
```

Z požadavkové session dependency sestaví ConsentService.

**Vstupy, výsledek, účinky a meze:** Bez vlastního dotazu; autentizaci účetních cest zajišťuje samostatné get_current_user. Veřejný endpoint textů tuto dependency nepoužívá.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-ef307ba759373d32"></a>
### `_row_to_item`

**ID:** `SYMBOL-ef307ba759373d32` · **Umístění:** `backend/routers/consents.py:155`

```python
_row_to_item(row: UserConsent) -> ConsentItem
```

Převede ORM řádek na ConsentItem a dostupnost textu znovu zjistí podle shown_locale, jinak locale, jinak cs.

**Vstupy, výsledek, účinky a meze:** Čte katalog po mutaci/commitu, needs_reconsent ponechá False. Chyba této fáze nemusí znamenat neuložené rozhodnutí. Nevrací source ani kompletní audit.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-8742021a0a60d0cd"></a>
### `get_consents`

**ID:** `SYMBOL-8742021a0a60d0cd` · **Umístění:** `backend/routers/consents.py:174`

```python
get_consents(current_user=Depends(get_current_user), service: ConsentService=Depends(_service)) -> ConsentStatusResponse
```

GET /api/v1/consents pro current_user.id postupně získá stav, zastavené účely a přehled lhůty. Sestaví šest položek, zastavené účely a mapu zbyva_dnu seřadí názvem.

**Vstupy, výsledek, účinky a meze:** Důvod bez textu nahradí obecnou větou o uplynutí lhůty. Pouze čte, ale více dotazů není atomický společný snímek. Chyby běžné služby se šíří; lhůtové obálky mohou vrátit neaktivní/prázdný fallback. Vrací 200 obálku, autentizační odmítnutí řeší dependency.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-9dbb0be0ac891bb5"></a>
### `get_consent_texts`

**ID:** `SYMBOL-9dbb0be0ac891bb5` · **Umístění:** `backend/routers/consents.py:231`

```python
get_consent_texts(locale: str=Query('cs', max_length=10))
```

Veřejný GET /api/v1/consents/texts přijímá locale do 10 znaků s výchozím cs. Nečitelný katalog vrací available=False; jinak vybere jazyk, ověří použitelné texty, přidá verzi účelu a SHA-256 z celku (title + dvě nové řádky + body).strip().

**Vstupy, výsledek, účinky a meze:** Vrací skutečný/požadovaný jazyk, fallback, available, uplny, chybějící účely a draft=False. Vnořené locales nepovažuje robustně za libovolný typ, jeho špatný tvar může vyvolat chybu. ma_text, verze_ucelu a seznam chyb čtou katalog znovu, nejde o jeden neměnný snímek. Hash není po samostatném strip title/body. Veřejnost textu není oprávnění k účtovým změnám.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-e45f336e6e6a6f6c"></a>
### `grant_consent`

**ID:** `SYMBOL-e45f336e6e6a6f6c` · **Umístění:** `backend/routers/consents.py:331`

```python
grant_consent(body: ConsentGrantRequest, current_user=Depends(get_current_user), service: ConsentService=Depends(_service)) -> ConsentItem
```

POST /api/v1/consents předá ověřené tělo službě se skutečným ID účtu; prázdný/null source nahradí api. Vrátí ConsentItem po převodu uloženého řádku.

**Vstupy, výsledek, účinky a meze:** SouhlasBezTextu mapuje na strukturovanou 409 consent_text_missing, ConsentVerificationError na 409 consent_version_invalid. Ostatní chyby nejsou lokálně přemapované. Bez idempotency klíče; opakování mění časy/audit. Mutační odpověď není nový kompletní přehled lhůt.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-f8ee0cef9a0834e8"></a>
### `RevokeBody`

**ID:** `SYMBOL-f8ee0cef9a0834e8` · **Umístění:** `backend/routers/consents.py:372`

```python
RevokeBody(BaseModel)
```

Volitelné tělo odvolání s bool potvrzuji_vypnuti_sberu, výchozí False.

**Vstupy, výsledek, účinky a meze:** Samotný model neověří pochopení dopadu; jde o výslovný klientský signál. Chybějící tělo je podporované pro odvolání bez potvrzovací větve.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-606e099db80a2045"></a>
### `revoke_consent`

**ID:** `SYMBOL-606e099db80a2045` · **Umístění:** `backend/routers/consents.py:385`

```python
revoke_consent(purpose: ConsentPurpose, body: RevokeBody | None=None, current_user=Depends(get_current_user), service: ConsentService=Depends(_service)) -> ConsentItem
```

POST /api/v1/consents/{purpose}/revoke převede enum, volitelné potvrzení a ID účtu do služby, zdroj nastaví api. Při úspěchu vrátí ConsentItem.

**Vstupy, výsledek, účinky a meze:** Nepotvrzený dopad integrací vrací 409 s aktivni_integrace, jmennými zastavi_se/nejiste a zprávou. Ostatní výjimky se šíří. Opakované potvrzení je nový požadavek, který stav znovu načte; nespotřebovává jednorázový potvrzovací token.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

