# IOB: úplná reference parametrů uživatele

[Reference](../README.md) · [Výklad a souvislosti](../../technika/iob-parametry.md)

Vlastník: backend, nastavení IOB. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Prošlo 65 kontrol původních numerických/časových helperů a databázových funkcí nad skutečnými SQLAlchemy modely v samostatné RAM SQLite. Asynchronní session byla výslovně adaptována na synchronní izolovanou session a audit repository nahrazeno záznamníkem. Produkční DB, PostgreSQL souběh, HTTP ani telefonní průchod nebyly použity.


## `backend/services/iob_parametry.py` — celý modul


<a id="symbol-4e5196b6d395a3b9"></a>

### `meze_peak`

Identita `SYMBOL-4e5196b6d395a3b9`.

```python
meze_peak(subtyp: str) -> Tuple[int, int]
```

Vrátí dvojici minimální/maximální vrchol v minutách:35/100 pro Fiasp a Lyumjev,50/120 pro ostatní.

**Účinky, chyby a čas:** Čisté, neznámý podtyp sám neodmítá.

**Návaznosti a ověření:** validuj a text_kodu; obě skupiny pokryty syntetickou validací.


<a id="symbol-a3fa82b2068a5448"></a>

### `validuj`

Identita `SYMBOL-a3fa82b2068a5448`.

```python
validuj(subtyp: str, dia_min: int, peak_min: int) -> Tuple[List[str], List[str]]
```

Vrátí seznamy chyb a varování pro podtyp, DIA a peak podle mezí, kroků a rezervy 5min od poloviny DIA.

**Účinky, chyby a čas:** Čisté. Neznámý subtyp okamžitý kód; varování DIA<300 jen bez chyb. Anotace int není samostatná parserová kontrola.

**Návaznosti a ověření:** Uložení a mobilní kontrakt, přesné hranice i pořadí kódů prověřeny; žádné léčebné doporučení.


<a id="symbol-dd5da692550a0f33"></a>

### `nazev_subtypu`

Identita `SYMBOL-dd5da692550a0f33`.

```python
nazev_subtypu(subtyp: str, locale: Optional[str]=None) -> str
```

Vrátí čitelný název inzulinu, pro other česky nebo anglicky; neznámý název ponechá.

**Účinky, chyby a čas:** Čisté, jazyk určuje _je_cs.

**Návaznosti a ověření:** Chybové hlášky a reporty; other pro sk/en skutečně ověřen.


<a id="symbol-8a7bb3263c4a433c"></a>

### `_je_cs`

Identita `SYMBOL-8a7bb3263c4a433c`.

```python
_je_cs(locale: Optional[str]) -> bool
```

Vrátí true při chybějícím locale nebo prefixu cs/sk bez ohledu na velikost písmen.

**Účinky, chyby a čas:** Čisté, všechny ostatní jazyky použijí anglickou větev.

**Návaznosti a ověření:** Lokalizované názvy a texty, nikoli obecný routerový resolver.


<a id="symbol-d683bfad9c7d2ae0"></a>

### `text_kodu`

Identita `SYMBOL-d683bfad9c7d2ae0`.

```python
text_kodu(kod: str, subtyp: str, dia_min: int, peak_min: int, locale: Optional[str]=None) -> str
```

Vytvoří lokální hlášku z kódu, podtypu a zadaných minut včetně validačních hranic.

**Účinky, chyby a čas:** Čisté, neznámý kód vrátí sám sebe; duplicitu má text, ale samotná validuj ji nemůže znát.

**Návaznosti a ověření:** Router HTTP 422 a varování; sdílený kód není klinický důkaz textu.


<a id="symbol-8d36517ee72cebff"></a>

### `Radek`

Identita `SYMBOL-8d36517ee72cebff`.

```python
Radek()
```

Frozen odpojený záznam historie: ID, podtyp, DIA, peak, zdroj, platnost, odvolání a poznámka.

**Účinky, chyby a čas:** Bez I/O a vlastní validace. Frozen omezuje přiřazení atributů, neověřuje časovou konzistenci.

**Návaznosti a ověření:** EfektivniIobParametry převádí ORM řádky do této struktury.


<a id="symbol-8d5ed510c325be09"></a>

### `_utc`

Identita `SYMBOL-8d5ed510c325be09`.

```python
_utc(t: Optional[datetime]) -> Optional[datetime]
```

Pro None vrátí None, naivní datetime označí UTC, čas s pásmem ponechá.

**Účinky, chyby a čas:** Čisté; již zónovaný čas nepřevádí na UTC reprezentaci.

**Návaznosti a ověření:** Konstruktor, historický výběr a ISO; naivní hranice skutečně ověřena.


<a id="symbol-d9fde66b275af073"></a>

### `EfektivniIobParametry`

Identita `SYMBOL-d9fde66b275af073`.

```python
EfektivniIobParametry()
```

Objekt jednoho účtu poskytuje aktuální či časovou tabulku, nejdelší DIA, aktuální řádky a historii.

**Účinky, chyby a čas:** Není DB session a sám nic nenačítá; hodnoty nejsou chráněny proti modifikaci všech vrácených map.

**Návaznosti a ověření:** Všechny IOB konzumenty mají dostat objekt načtený jednou pro příslušného uživatele/požadavek.


<a id="symbol-dccae2b65e1bf017"></a>

### `EfektivniIobParametry.__init__`

Identita `SYMBOL-dccae2b65e1bf017`.

```python
__init__(self, radky: Iterable[Radek]=(), *, nahradni: Optional[Tabulka]=None, bez_nastaveni: bool=False, verze: str='', verze_sablony: int=SABLONA_V1_VERZE) -> None
```

Zkopíruje náhradní tabulku, převede řádky/int/naivní časy, seskupí a seřadí podle platnosti a ID; při jednoduché historii připraví konstantní tabulku.

**Účinky, chyby a čas:** Čisté objektové vytvoření. Nevaliduje numerické meze ani překryvy; prázdná náhradní mapa znamená v1.

**Návaznosti a ověření:** Skutečně prověřena historie, shodný čas a budoucí jediný řádek platící zpětně.


<a id="symbol-494719f25802481d"></a>

### `EfektivniIobParametry.__init__.lambda#1`

Identita `SYMBOL-494719f25802481d`.

```python
lambda x
```

Klíč platne_od nebo nejstarší UTC čas, poté ID nebo 0.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Poslední při shodné platnosti je vyšší ID, ověřeno synteticky.


<a id="symbol-2c05409b8cc35561"></a>

### `EfektivniIobParametry.z_tabulky`

Identita `SYMBOL-2c05409b8cc35561`.

```python
z_tabulky(cls, tabulka: Tabulka, *, verze: str='tabulka') -> 'EfektivniIobParametry'
```

Vytvoří konstantní objekt z tabulky přes řádky bez dat a zdroj tabulka; předá tutéž sadu jako fallback.

**Účinky, chyby a čas:** Čisté, očekává úplnou relevantní mapu včetně NovoRapid, chybějící strukturu sám nedoplňuje.

**Návaznosti a ověření:** Předvolby, testy a parametry_pred_b7.


<a id="symbol-f21daf1bb0631208"></a>

### `EfektivniIobParametry._pro_subtyp`

Identita `SYMBOL-f21daf1bb0631208`.

```python
_pro_subtyp(self, subtyp: str, t: Optional[datetime]) -> Tuple[Dict[str, int], Optional[Radek]]
```

Vrátí hodnoty a zdrojový řádek: aktuálně poslední neodvolaný; k času poslední platný v intervalu start≤t<revoked; před veškerou historií nejstarší; jinak fallback.

**Účinky, chyby a čas:** Čisté kopie hodnot. Aktuální režim nekontroluje start proti hodinám serveru; revoked bez náhrady nedává staré odvolané hodnoty.

**Návaznosti a ověření:** Přesné hrany změny, nejstarší zpětně a fallback odvolaného řádku skutečně ověřeny.


<a id="symbol-076e647af0121e93"></a>

### `EfektivniIobParametry._sestav`

Identita `SYMBOL-076e647af0121e93`.

```python
_sestav(self, t: Optional[datetime]) -> Tabulka
```

Sestaví šestipoložkovou tabulku známých podtypů pro předaný čas.

**Účinky, chyby a čas:** Čisté; neznámé historické podtypy nevstupují do výsledné šestice.

**Návaznosti a ověření:** Konstantní i dynamická cesta k_casu.


<a id="symbol-6352c7af0a94dec5"></a>

### `EfektivniIobParametry.k_casu`

Identita `SYMBOL-6352c7af0a94dec5`.

```python
k_casu(self, t: Optional[datetime]) -> Tabulka
```

Vrátí předpočtenou konstantní tabulku, je-li k dispozici, jinak vytvoří časově vybranou.

**Účinky, chyby a čas:** Bez I/O; konstantní mapa se vrací přímo a nemá se mutovat.

**Návaznosti a ověření:** IOB výpočet používá čas vyhodnocení, ne automaticky čas původní dávky.


<a id="symbol-a4406d90bf56e678"></a>

### `EfektivniIobParametry.aktualni`

Identita `SYMBOL-a4406d90bf56e678`.

```python
aktualni(self) -> Tabulka
```

Deleguje k_casu(None).

**Účinky, chyby a čas:** Čisté, aktuální znamená neodvolané řádky; není to vyvolání s datetime.now.

**Návaznosti a ověření:** API a report; ověřeny aktivní i pouze odvolané historie.


<a id="symbol-d068f084e36ad95b"></a>

### `EfektivniIobParametry.aktualni_radek`

Identita `SYMBOL-d068f084e36ad95b`.

```python
aktualni_radek(self, subtyp: str) -> Optional[Radek]
```

Vrátí zdrojový neodvolaný řádek nebo None, pokud hodnoty pocházejí z fallbacku.

**Účinky, chyby a čas:** Čisté, číselná tabulka může být platná i bez řádku.

**Návaznosti a ověření:** Zdroj, poznámka, datum a reportový popisek.


<a id="symbol-9aac4f7c1ffe9ba0"></a>

### `EfektivniIobParametry.max_dia`

Identita `SYMBOL-9aac4f7c1ffe9ba0`.

```python
max_dia(self) -> int
```

Vrátí maximum minut ze všech historických řádků i aktuální tabulky.

**Účinky, chyby a čas:** Čisté; zahrnuje odvolané řádky a případné jiné historické podtypy. Nepředstavuje jen současnou DIA.

**Návaznosti a ověření:** Dávkové okno; historických 540 proti současným 360 skutečně ověřeno.


<a id="symbol-f5b713837d824695"></a>

### `EfektivniIobParametry.historie`

Identita `SYMBOL-f5b713837d824695`.

```python
historie(self) -> List[Radek]
```

Spojí řádky všech podtypů do nového seznamu a seřadí nejnovější platností/ID první.

**Účinky, chyby a čas:** Čisté, obsah řádků nemění; limit 50 uplatní až API popis.

**Návaznosti a ověření:** Celá historie pro logiku, nejvýše 50 řádků pro odpověď.


<a id="symbol-a5b2038235788ec7"></a>

### `EfektivniIobParametry.historie.lambda#1`

Identita `SYMBOL-a5b2038235788ec7`.

```python
lambda x
```

Klíč začátku nebo nejstaršího UTC času a ID pro sestupné řazení.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní pořadí napříč podtypy.


<a id="symbol-09a3dcbf0ea52bf8"></a>

### `parametry_pred_b7`

Identita `SYMBOL-09a3dcbf0ea52bf8`.

```python
parametry_pred_b7() -> EfektivniIobParametry
```

Vrátí konstantní objekt kompatibilní tabulky s verzí pred-b7.

**Účinky, chyby a čas:** Čisté, nezapisuje migrační řádky.

**Návaznosti a ověření:** Testy/kompatibilita; přesná shoda tabulky a maxDIA300 prověřeny.


<a id="symbol-6b873e37dbe7775b"></a>

### `predvolba_hodnot`

Identita `SYMBOL-6b873e37dbe7775b`.

```python
predvolba_hodnot(subtyp: str, dia_min: int, peak_min: int, zdroj: str) -> str
```

Označí zdroj migrace jako prevzato; jinak přesná shoda s v1 loop, s předvolbou 5 h aaps, ostatní vlastni.

**Účinky, chyby a čas:** Čisté, označení sady nezmění skutečný původ řádku.

**Návaznosti a ověření:** API položky; migrace má prioritu i při číslech rovných Loop, ověřeno.


<a id="symbol-5e58e3b7bd65d8c9"></a>

### `nejnovejsi_sablona`

Identita `SYMBOL-5e58e3b7bd65d8c9`.

```python
nejnovejsi_sablona(db: AsyncSession) -> Tuple[int, Tabulka]
```

SQL max(version), potom načtení řádků této verze; overlay na kopii konstanty v1, při prázdné DB v1.

**Účinky, chyby a čas:** Dva čtecí dotazy nebo jeden při prázdné tabulce. valid_from nefiltruje a chybějící podtyp nebere z předchozí DB verze.

**Návaznosti a ověření:** Registrace/fallback/reset; skutečné SQL nad izolovanou RAM SQLite ověřilo částečnou v2 i budoucí valid_from.


<a id="symbol-28dd69ba15056bba"></a>

### `efektivni_iob_parametry`

Identita `SYMBOL-28dd69ba15056bba`.

```python
efektivni_iob_parametry(db: AsyncSession, user_id: int) -> EfektivniIobParametry
```

Načte celou historii konkrétního uživatele, při chybějícím podtypu dotáže šablonu, vytvoří cache verzi a objekt; prázdnou/částečnou historii loguje.

**Účinky, chyby a čas:** Čtecí DB a log. Chybění posuzuje podle jakéhokoli historického řádku, ne aktivního; při všech podtypech pouze odvolaných zůstává fallback v1 a bez_nastaveni False.

**Návaznosti a ověření:** Původní SQL uživatelská izolace i kraj odvolaných záznamů ověřeny bez produkční DB.


<a id="symbol-2a21ac4101099b54"></a>

### `max_dia_uzivatele`

Identita `SYMBOL-2a21ac4101099b54`.

```python
max_dia_uzivatele(db: AsyncSession, user_id: int) -> int
```

Načte efektivní objekt a vrátí jeho nejdelší DIA.

**Účinky, chyby a čas:** Asynchronní čtení stejně jako efektivni_iob_parametry.

**Návaznosti a ověření:** Okno dávkového dotazu; původní wrapper skutečně vykonán.


<a id="symbol-99404213ca122666"></a>

### `zkopiruj_sablonu`

Identita `SYMBOL-99404213ca122666`.

```python
zkopiruj_sablonu(db: AsyncSession, user_id: int) -> int
```

Načte nejnovější šablonu a přidá šest vlastních řádků účtu s jedním aktuálním UTC časem a zdrojem vychozi_vN; vrátí verzi.

**Účinky, chyby a čas:** DB add bez commitu a bez kontroly předchozích řádků. Samostatně není idempotentní.

**Návaznosti a ověření:** AuthService.register/register_study ve společné transakci účtu; skutečně ověřeno 6 přidaných ORM objektů a metadata.


<a id="symbol-c5a762182e5d5fbb"></a>

### `NeplatneParametry`

Identita `SYMBOL-c5a762182e5d5fbb`.

```python
NeplatneParametry(ValueError)
```

ValueError nese úplný seznam čtveřic kód/subtyp/DIA/peak.

**Účinky, chyby a čas:** Čistý chybový kontejner.

**Návaznosti a ověření:** Služba před změnou dat; router překládá HTTP 422.


<a id="symbol-63f393729e17e81a"></a>

### `NeplatneParametry.__init__`

Identita `SYMBOL-63f393729e17e81a`.

```python
__init__(self, chyby: List[Tuple[str, str, int, int]])
```

Spojí kódy do textu výjimky a uloží seznam do chyby.

**Účinky, chyby a čas:** Bez I/O, seznam nekopíruje hluboce.

**Návaznosti a ověření:** Přesné kódy duplicity a první chyby mezí ověřeny.


<a id="symbol-3b8afeafdb7a6391"></a>

### `uloz_nastaveni`

Identita `SYMBOL-3b8afeafdb7a6391`.

```python
uloz_nastaveni(db: AsyncSession, user_id: int, polozky: Sequence[Tuple[str, Optional[int], Optional[int]]], *, predvolba: str, zmenil_user_id: Optional[int], zdroj: str='uzivatel', poznamka: Optional[str]=None, ted: Optional[datetime]=None) -> Tuple[List[Tuple[str, str, int, int]], List[dict]]
```

Pro vychozi doplní nejnovější šablonu, validuje všechny hodnoty a duplicity; porovná aktivní řádky, nezměněné přeskočí, jiné odvolá/vloží a vytvoří audit před/po.

**Účinky, chyby a čas:** DB mutace bez vlastního commitu nebo zvláštního zámku. Stejná čísla nezmění zdroj/poznámku; varování se vrací i bez změny. Audit recorder v testu je explicitně náhradní.

**Návaznosti a ověření:** Původní ORM/SQL cesta na RAM DB: změna, audit, izolace účtů, no-op, duplicate/invalid bez přidání i resetv2. PostgreSQL souběh tím neověřen.


<a id="symbol-6c7f49263a26888a"></a>

### `uloz_nastaveni.lambda#1`

Identita `SYMBOL-6c7f49263a26888a`.

```python
lambda r
```

Vybere nejpozdější aktivní ORM řádek podle created_at a ID.

**Účinky, chyby a čas:** Čistý callback, předpokládá vzájemně porovnatelné časy/ID.

**Návaznosti a ověření:** Porovnání před/po; při změně odvolá služba všechny nalezené aktivní řádky.


<a id="symbol-1c193435a759070b"></a>

### `_iso`

Identita `SYMBOL-1c193435a759070b`.

```python
_iso(t: Optional[datetime]) -> Optional[str]
```

Vrátí None nebo isoformat času po označení naivního UTC.

**Účinky, chyby a čas:** Čisté, již zónovaný offset zachová.

**Návaznosti a ověření:** API platne_od/odvolano.


<a id="symbol-e429215c7b6e1126"></a>

### `_tab_api`

Identita `SYMBOL-e429215c7b6e1126`.

```python
_tab_api(tab: Tabulka) -> Dict[str, Dict[str, int]]
```

Převede šest podtypů z klíčů dia/peak na celočíselné dia_min/peak_min.

**Účinky, chyby a čas:** Čisté, neúplná vstupní tabulka KeyError.

**Návaznosti a ověření:** API parametry a obě konstantní předvolby.


<a id="symbol-d54f081276b738ac"></a>

### `popis_nastaveni`

Identita `SYMBOL-d54f081276b738ac`.

```python
popis_nastaveni(par: EfektivniIobParametry) -> dict
```

Vytvoří celý API kontrakt s verzí, parametry, zdroji, předvolbami, mezemi, maxDIA a50posledními historickými řádky.

**Účinky, chyby a čas:** Čisté, počítá pouze nad předaným objektem a nic nenačítá. Limit je společný napříč podtypy.

**Návaznosti a ověření:** GET/PUT iob nastavení; test55řádků vrátil 50,6podtypů a správné maximum.


<a id="symbol-dca3faedc5948605"></a>

### `radek_reportu`

Identita `SYMBOL-dca3faedc5948605`.

```python
radek_reportu(par: EfektivniIobParametry, subtyp: str, locale: Optional[str]=None) -> str
```

Vytvoří cs/en text aktuální DIA v hodinách, vrcholu a zdroje/dne změny, pro neznámý podtyp NovoRapid.

**Účinky, chyby a čas:** Čisté; nemá časový argument pro historický bod. Desetinné hodiny používají čárku i anglicky; zdroj jiný než vychozi/migrace/uzivatel popíše jako správce.

**Návaznosti a ověření:** Report pro lékaře; ověřena aktuální 7h větev a neznámý podtyp.
