# Darování dat: všechna API schémata

[Reference](../README.md) · [Backend a hranice](../../technika/darovani-dat-backend.md) · [API](../../api/darovani-dat.md)

Každá níže uvedená jednotka má vlastní významový popis současného zdroje. Čtení a pasivní inventura nejsou spuštění aplikace, DB, migrace nebo kryptografie. Datové položky jsou doplňkové kontrakty, nezvyšují počet pojmenovaných funkcí.


<a id="symbol-8cbe62b3f15a268d"></a>

## `ConsentStateOut`

**ID:** `SYMBOL-8cbe62b3f15a268d` · `backend/schemas/donation.py:19–21` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class ConsentStateOut(BaseModel):
```

**Účel:** Oddělí platnost darovacího souhlasu od jeho známé verze.

**Vstupy:** Povinný granted:bool a version:int nebo None, default None.

**Výsledek:** Pydantic datový objekt pro stavový přehled.

**Postup:** Běžná BaseModel validace dvou polí; verze sama neposuzuje aktivní znění.

**Vedlejší účinky:** Bez vlastní DB, udělení nebo odvolání.

**Chyby a meze:** False či neznámá version se nesmějí převést na důkaz dříve uděleného souhlasu.

**Návaznosti:** DonationStatus.consent sestavuje služba stav.

**Čas a souběh:** Neobsahuje datum ani historii rozhodnutí; aktuálnost zjišťuje služba.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `granted` · `granted: bool` | Povinný bool výsledku darovací brány, nikoli token pro další operace. |
| `version` · `version: Optional[int] = None` | Optional int default None; nezjištěná či chybějící verze se nenahrazuje nulou. |

<a id="symbol-ba6e1744072f816b"></a>

## `IdentityOut`

**ID:** `SYMBOL-ba6e1744072f816b` · `backend/schemas/donation.py:24–27` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class IdentityOut(BaseModel):
```

**Účel:** Poskytne telefonu omezený stav darovací identity.

**Vstupy:** exists:bool, donor_id_short nullable a revocation_code_shown s default False.

**Výsledek:** Přehled tří polí bez tajného JSON a celého odvolacího kódu.

**Postup:** Validuje typy a výchozí hodnoty; nezkracuje donor_id sama.

**Vedlejší účinky:** Žádné zobrazení kódu ani změna shown_at.

**Chyby a meze:** exists není důkaz, že je identita aktivní pro všechny další operace; přípravu vybírá služba.

**Návaznosti:** DonationStatus.identity a mobilní stavová obrazovka.

**Čas a souběh:** shown je informace o zaznamenaném vydání; sama nepotvrzuje, že si uživatel kód bezpečně uložil.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `exists` · `exists: bool` | Povinný bool informace o identitě z callee; neslouží jako oprávnění přístupu k balíčkům. |
| `donor_id_short` · `donor_id_short: Optional[str] = None` | Optional str default None pro zkrácené veřejné ID; není interní user_id ani úplné tajemství. |
| `revocation_code_shown` · `revocation_code_shown: bool = False` | Bool default False, zda služba eviduje vydání kódu. Nepotvrzuje bezpečné uložení. |

<a id="symbol-7d8bef165159fca0"></a>

## `DonationSettingsOut`

**ID:** `SYMBOL-7d8bef165159fca0` · `backend/schemas/donation.py:30–41` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class DonationSettingsOut(BaseModel):
```

**Účel:** Vrátí veřejnou část nastavení darování.

**Vstupy:** Deset polí: původních sedm a nullable contact_email, bool contact_opt_in a bool share_household.

**Výsledek:** Výstupní BaseModel s enabled=false, novou mapou kategorií, intervalem 1, kontaktem None a oběma volbami false. Nový nastaveni_out(None) výslovně vrací 1; skutečný uložený interval se však vrací beze změny.

**Postup:** Veřejně pro vlastníka serializuje nastavení; cursor a další interní časy nezahrnuje. Nové booleovské defaulty nejsou důkaz actual DB stavu.

**Vedlejší účinky:** Jen serializace/validace; žádný commit.

**Chyby a meze:** Nemá intervalový nebo e-mailový vstupní validátor ani cross-field vazbu opt-in→email. E-mail zůstává osobním kontaktním údajem; odpověď jej neposílá výzkumníkovi.

**Návaznosti:** DonationStatus.settings a PUT/settings odpověď z uloz_nastaveni.

**Čas a souběh:** Vrací stav po uložení nebo v souhrnu; změna kontaktu ovlivní příští stavbu, nikoli starý šifrovaný soubor.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `enabled` · `enabled: bool = False` | Bool default False uživatelského zapnutí; není totéž jako available serveru. |
| `categories` · `categories: dict[str, bool] = Field(default_factory=dict)` | Mapa str→bool s default_factory=dict, vlastní nový objekt; nevrací cursor. |
| `interval_days` · `interval_days: int = 1` | Int default 1 bez vstupního intervalového validátoru. Nový nastaveni_out(None) rovněž vrací 1; existující nastavení vrací jeho skutečně uložený interval. |
| `next_due_at` · `next_due_at: Optional[datetime] = None` | Optional datetime default None, plánovaná splatnost bez záruky přesné hodiny. |
| `last_package_at` · `last_package_at: Optional[datetime] = None` | Optional datetime default None pro poslední dokončený balíček. |
| `last_reason_code` · `last_reason_code: Optional[str] = None` | Optional str default None; neznámý důvod zůstává neznámý. |
| `adult_confirmed_at` · `adult_confirmed_at: Optional[datetime] = None` | Optional datetime default None potvrzení uživatele, nikoli nezávislý důkaz věku. |
| `contact_email` · `contact_email: Optional[str] = None` | Vrací vlastnímu přihlášenému dárci současnou uloženou adresu. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-3c6417ec0c2b746a). |
| `contact_opt_in` · `contact_opt_in: bool = False` | Ukazuje uloženou volbu kontaktu. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-ab3dd8fe14811e48). |
| `share_household` · `share_household: bool = False` | Ukazuje uloženou volbu sdílení společného označení. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-d4a0522da042dde8). |

<a id="symbol-55a0ec0497727f99"></a>

## `RecipientOut`

**ID:** `SYMBOL-55a0ec0497727f99` · `backend/schemas/donation.py:44–46` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class RecipientOut(BaseModel):
```

**Účel:** Zobrazí příjemce s čitelným otiskem.

**Vstupy:** Dva povinné texty label a fingerprint_short.

**Výsledek:** Výstup bez samotného soukromého klíče nebo plného veřejného recipient řetězce.

**Postup:** Typově validuje text; krátký otisk zde nepočítá.

**Vedlejší účinky:** Bez kontaktování příjemce nebo odesílání balíčku.

**Chyby a meze:** Krátký otisk není plný hash ani potvrzení identity osoby; význam určuje ověřený katalog.

**Návaznosti:** DonationStatus.recipients, konfigurace serveru a mobilní kontrolní obrazovka.

**Čas a souběh:** Výpis je snímek při dotazu; změny katalogu mohou ovlivnit další balíček.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `label` · `label: str` | Povinný textový popisek příjemce z katalogu. |
| `fingerprint_short` · `fingerprint_short: str` | Povinný zkrácený otisk pro lidské srovnání; nenahrazuje plný hash či ověřenou identitu osoby. |

<a id="symbol-150b51378ac30d8d"></a>

## `CategoryCatalogItem`

**ID:** `SYMBOL-150b51378ac30d8d` · `backend/schemas/donation.py:49–56` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class CategoryCatalogItem(BaseModel):
```

**Účel:** Popíše dostupnou kategorii a míru projektově přiřazeného rizika.

**Vstupy:** key,default,risk z low/medium/high; has_data bool nebo None; required default False.

**Výsledek:** Jedna položka katalogu pro formulář a náhled.

**Postup:** Literal hlídá pouze tři názvy rizika; None has_data znamená neznámý výsledek dotazu.

**Vedlejší účinky:** Nenačítá vlastní data a nic nezapíná.

**Chyby a meze:** required není zdejší cross-field validátor categories; risk není právní posouzení identifikovatelnosti.

**Návaznosti:** DonationStatus.categories_catalog, kategorie.py a mobilní zamčené jádro.

**Čas a souběh:** Dostupnost dat se může od dalších exportů změnit; neznámé není totéž co žádné.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `key` · `key: str` | Povinný stabilní textový klíč kategorie. |
| `default` · `default: bool` | Povinný bool výchozí volby, odlišný od skutečné aktuální volby vlastníka. |
| `risk` · `risk: Literal["low", "medium", "high"]` | Povinný Literal low/medium/high; projektový štítek rizika není právní posudek. |
| `has_data` · `has_data: Optional[bool] = None` | Optional bool default None: True znamená nalezená data, False zjištěné prázdno, None neznámý výsledek. |
| `required` · `required: bool = False` | Bool default False; označuje povinné jádro pro UI, vlastní validaci kategorií provádí služba. |

<a id="symbol-345636ed9d278129"></a>

## `PackageOut`

**ID:** `SYMBOL-345636ed9d278129` · `backend/schemas/donation.py:59–76` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class PackageOut(BaseModel):
```

**Účel:** Vrátí přenosná metadata balíčku bez skutečného období a interních cest.

**Vstupy:** Patnáct polí: interní id, donation UUID text, druh, stav, metadatové časy/počty/otisk a nově sent_at/send_error.

**Výsledek:** Veřejné DTO jednoho záznamu, doplněné o nullable evidenci odeslání a poslední chybový kód.

**Postup:** Běžná validace; status je libovolný str. Zkrácení SHA ani výpočet posunutého období nedělá model.

**Vedlejší účinky:** Žádné čtení souboru, download nebo ověření kontrolního součtu.

**Chyby a meze:** Status zůstává libovolný str. None counts/size nejsou nula, krátký SHA neověří bajty. Sent_at sám neprokazuje příjem výzkumem ani fyzické smazání místních souborů.

**Návaznosti:** balicek_out, stav, seznam, založení 202 a odvolání.

**Čas a souběh:** Downloaded_at se zapisuje před předáním Response; sent_at po odpovědi schránky a před místním úklidem. Rozdílné časové značky se neslévají do jednoho hotovo.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `id` · `id: int` | Povinný int interního balíčku pro API cestu. |
| `donation_id` · `donation_id: str` | Povinný str UUID v přenosné podobě. |
| `kind` · `kind: Literal["data", "revocation"]` | Povinný Literal data/revocation, užší než databázový String. |
| `status` · `status: str` | Povinný str stavu bez zdejšího uzavřeného Enum. |
| `reason_code` · `reason_code: Optional[str] = None` | Optional str default None vysvětlující stav nebo nedostupnost. |
| `trigger` · `trigger: Optional[str] = None` | Optional str default None zdroje vytvoření. |
| `created_at` · `created_at: Optional[datetime] = None` | Optional datetime default None; chybějící čas není nula. |
| `ready_at` · `ready_at: Optional[datetime] = None` | Optional datetime default None okamžiku připravenosti. |
| `period_shifted` · `period_shifted: Optional[dict[str, Optional[str]]] = None` | Optional mapa str→Optional[str] default None; obsahuje posunuté období, nikoli skutečné serverové datum. |
| `counts` · `counts: Optional[dict[str, int]] = None` | Optional mapa str→int default None; None není prázdná mapa s nulovými počty. |
| `size_bytes` · `size_bytes: Optional[int] = None` | Optional int default None, velikost výsledných bajtů. |
| `sha256_short` · `sha256_short: Optional[str] = None` | Optional str default None, pouze zkrácený otisk; pro plné ověření bajtů nestačí. |
| `downloaded_at` · `downloaded_at: Optional[datetime] = None` | Optional datetime default None, serverová značka před přenosem odpovědi. |
| `sent_at` · `sent_at: Optional[datetime] = None` | Přenáší čas přijetí schránkou pro jeden balíček. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-91fb92b661a49d29). |
| `send_error` · `send_error: Optional[str] = None` | Přenáší uložený chybový kód odeslání pro srozumitelný klientský výklad. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-33333ae641565855). |

<a id="symbol-e7e3217841977552"></a>

## `DonationStatus`

**ID:** `SYMBOL-e7e3217841977552` · `backend/schemas/donation.py:79–99` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class DonationStatus(BaseModel):
```

**Účel:** Spojí dostupnost serveru, zapnutí účtu, souhlas, identitu a katalog.

**Vstupy:** Patnáct polí včetně povinných vnořených modelů a format_version. Nově dropbox_configured=false, last_sent_at=None a next_send_after=None.

**Výsledek:** Souhrn serverové dostupnosti, vlastního zapnutí, souhlasu, identity, kategorií a schránkové evidence.

**Postup:** Vnořené části validují své typy. Callee určí configured syntakticky z URL, poslední datové sent_at přes MAX a další čas z next_due_at pouze při splněných bránách.

**Vedlejší účinky:** Sám nečte konfiguraci ani DB.

**Chyby a meze:** Configured není síťový healthcheck. Available neznamená souhlas ani doručení. Last_sent_at neznamená poslední odvolání nebo výzkumný import; reason_code není uzavřený Enum.

**Návaznosti:** sluzba.stav; mobilní cubit a kontrola průvodce.

**Čas a souběh:** Next_send_after je plánovací údaj, nikoli garantovaný nejdřívější okamžik každého retry nebo skutečného předání. Ready starší balíček se může řešit zvlášť; souhrn není atomickým potvrzením DB+FS+schránky.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `available` · `available: bool` | Povinný bool dostupnosti serverové větve, odlišný od enabled vlastníka. |
| `reason_code` · `reason_code: str` | Povinný str důvodu dostupnosti; zde bez Literal/Enum. |
| `enabled` · `enabled: bool = False` | Bool default False uživatelského přepínače. |
| `consent` · `consent: ConsentStateOut` | Povinný vnořený ConsentStateOut; souhlas je oddělený od availability. |
| `identity` · `identity: IdentityOut` | Povinný IdentityOut bez tajného JSON. |
| `settings` · `settings: DonationSettingsOut` | Povinný DonationSettingsOut s vlastními časovými poli. |
| `last_package` · `last_package: Optional[PackageOut] = None` | Optional PackageOut default None; prázdno neznamená historicky nikdy žádná data. |
| `next_due_at` · `next_due_at: Optional[datetime] = None` | Optional datetime default None v souhrnu; není potvrzení proběhlého tiku. |
| `recipients` · `recipients: list[RecipientOut] = Field(default_factory=list)` | List RecipientOut s default_factory=list; snímek katalogu při dotazu. |
| `recipients_overridden_by_env` · `recipients_overridden_by_env: bool = False` | Bool default False, zda seznam přepsalo prostředí; není potvrzení odborného schválení příjemců. |
| `format_version` · `format_version: str` | Povinný str verze datového formátu, nezávislý na vydání APK. |
| `categories_catalog` · `categories_catalog: list[CategoryCatalogItem] = Field(default_factory=list)` | List CategoryCatalogItem s čerstvým default_factory=list; prázdný katalog nemusí znamenat vypnutý souhlas. |
| `dropbox_configured` · `dropbox_configured: bool = False` | Oddělí přijatelně nastavenou adresu schránky od ostatní dostupnosti. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-b4f062fc2f13a19c). |
| `last_sent_at` · `last_sent_at: Optional[datetime] = None` | Ukáže poslední známý čas odeslání datového balíčku tohoto účtu. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-d1f5098b83958c49). |
| `next_send_after` · `next_send_after: Optional[datetime] = None` | Přenese plánovací splatnost při splněných odesílacích bránách. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-7892f01de7291756). |

<a id="symbol-09f93c945c6d6fab"></a>

## `_over_interval`

**ID:** `SYMBOL-09f93c945c6d6fab` · `backend/schemas/donation.py:102–105` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
def _over_interval(v: Optional[int]) -> Optional[int]:
```

**Účel:** Omezí vstupní interval na 1, 7 nebo 30 celých dní.

**Vstupy:** Optional[int] po zpracování Pydantic a konstanta POVOLENE_INTERVALY=(1,7,30).

**Výsledek:** Stejná hodnota nebo None; mimo množinu ValueError.

**Postup:** Kontroluje v is not None a členství; vlastní typovou kontrolu isinstance nepřidává.

**Vedlejší účinky:** Bez I/O a mutace.

**Chyby a meze:** Samostatně None propouští; požadavek na nenulový typ a konverze určuje pole konkrétního modelu. Nejde o plnou kalendářní měsíční periodicitu.

**Návaznosti:** field_validator _iv ve SettingsIn,PreviewIn,EnableIn.

**Čas a souběh:** 30 dní není kalendářní měsíc. Neodvozuje next_due_at ani neplánuje běh.

<a id="symbol-78fbe695b6cdef88"></a>

## `DonationSettingsIn`

**ID:** `SYMBOL-78fbe695b6cdef88` · `backend/schemas/donation.py:122–134` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class DonationSettingsIn(BaseModel):
```

**Účel:** Přijme kategorie, interval a oddělené volby dobrovolného kontaktu/domácnosti.

**Vstupy:** Povinné categories; interval_days:int default 1; contact_email:Optional[str] default None a max_length 320; dvě Optional bool default None.

**Výsledek:** Validovaný vstup PUT/settings, ne částečný kontakt-only PATCH.

**Postup:** Interval používá _over_interval, e-mail _over_email. Typy kategorií zpracuje Pydantic, klíče a jádro služba. None voleb ponechá předchozí hodnoty; false opt-in ve službě smaže adresu, empty email ji smaže i při true.

**Vedlejší účinky:** Žádný vlastní zápis.

**Chyby a meze:** Vynechaný i explicitně null e-mail se předají jako None a při opt-in true zachovají starou adresu. Categories je stále povinné a chybějící interval nově použije 1. Není strict ani extra-forbid override; výchozí 1 neznamená přepsání všech starších uživatelských intervalů.

**Návaznosti:** put_settings→uloz_nastaveni.

**Čas a souběh:** Samostatný požadavek bez revize. Kontakt/rodina ovlivní budoucí balíček; model nezmění staré exporty a nevytvoří přístup ke schránce.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `categories` · `categories: dict[str, bool]` | Povinná mapa str→bool; povinné jádro a platné klíče se ověřují až službou. |
| `interval_days` · `interval_days: int = 1` | Int default 1 s původním validátorem 1/7/30 celých dní. Explicitních 7 nebo 30 zůstává dovolených; vynechaný vstup použije 1 a nejde o vynucenou změnu všech existujících dárců. |
| `contact_email` · `contact_email: Optional[str] = Field(default=None, max_length=320)` | Změní dobrovolnou kontaktní adresu bez zaměnění chybějícího pole za nový text. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-dc1e25090e1292a6). |
| `contact_opt_in` · `contact_opt_in: Optional[bool] = None` | Výslovně změní zapnutí dobrovolného kontaktu. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-072da448c0c6fcf5). |
| `share_household` · `share_household: Optional[bool] = None` | Výslovně změní sdílení společného serverového označení. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-22d4ae0a3438bd43). |

<a id="symbol-a3899493ccb68342"></a>

## `DonationPreviewIn`

**ID:** `SYMBOL-a3899493ccb68342` · `backend/schemas/donation.py:137–141` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class DonationPreviewIn(BaseModel):
```

**Účel:** Přijme dočasný výběr pro náhled dat.

**Vstupy:** categories a interval_days jsou Optional s default None.

**Výsledek:** Validovaný vstup POST/preview.

**Postup:** Intervalový validator je deklarovaný, ale router do nahled předá pouze categories; interval v aktuálním handleru nemění vzorek.

**Vedlejší účinky:** Model neukládá nastavení a neuděluje souhlas.

**Chyby a meze:** Validně přijatý interval není důkaz jeho použití v náhledu. Rozlišení categories=None od {} řeší callee.

**Návaznosti:** post_preview a nahled.

**Čas a souběh:** Vzorek má vlastní sample_window_days; neodpovídá automaticky budoucímu intervalu balíčků.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `categories` · `categories: Optional[dict[str, bool]] = None` | Optional mapa str→bool default None; None dovolí callee vlastní volbu, {} je samostatný vstup k normalizaci. |
| `interval_days` · `interval_days: Optional[int] = None` | Optional int default None s validátorem 1/7/30. Aktuální router hodnotu do nahled nepředá, a proto jí nemění okno. |

<a id="symbol-e8beabbfeeaa29db"></a>

## `DonationPreviewOut`

**ID:** `SYMBOL-e8beabbfeeaa29db` · `backend/schemas/donation.py:144–149` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class DonationPreviewOut(BaseModel):
```

**Účel:** Vrátí čitelný vzorek včetně vyřazených oblastí.

**Vstupy:** counts:str→int,period:str→nullable text,removed:list[str],preview_text a sample_window_days default 1.

**Výsledek:** Pět polí odpovědi POST/preview.

**Postup:** Model nespouští čtení a nedopočítává počty; validuje předanou strukturu.

**Vedlejší účinky:** Nešifruje a nevytváří trvalý datový balíček.

**Chyby a meze:** removed je seznam textových tvrzení služby; univerzální anonymizaci či zákaz volného textu sám nedokládá. None v period neznamená začátek epochy.

**Návaznosti:** nahled sestavuje data, mobil ukazuje text a souhrn.

**Čas a souběh:** Jde o omezené časové okno vzorku, nikoli úplný budoucí export.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `counts` · `counts: dict[str, int]` | Povinná mapa str→int počtů omezeného vzorku. |
| `period` · `period: dict[str, Optional[str]]` | Povinná mapa str→Optional[str]; jednotlivý neznámý okraj zůstane None. |
| `removed` · `removed: list[str]` | Povinný seznam popisů odstraněných oblastí; obsah vytváří callee a nelze jej považovat za nezávislý důkaz anonymizace. |
| `preview_text` · `preview_text: str` | Povinný čitelný text ukázky pro rozhodnutí uživatele. |
| `sample_window_days` · `sample_window_days: int = 1` | Int default 1, délka vzorkovacího okna; není interval automatických balíčků. |

<a id="symbol-0e05ffd6d110eff4"></a>

## `DonationEnableIn`

**ID:** `SYMBOL-0e05ffd6d110eff4` · `backend/schemas/donation.py:152–158` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class DonationEnableIn(BaseModel):
```

**Účel:** Přijme potvrzení pro zapnutí darování.

**Vstupy:** Povinné categories, adult_and_own_data:bool a consent_version:str; interval_days:int má nyní default 1. Povolená množina zůstává 1/7/30.

**Výsledek:** Typově a intervalově validovaný vstup POST/enable.

**Postup:** _over_interval hlídá 1/7/30. Pravdivost potvrzení a platný souhlas prověřuje služba; text verze nemá zde minimální délku ani vlastní vztah ke granted.

**Vedlejší účinky:** Neuděluje souhlas přímo.

**Chyby a meze:** Boolean potvrzení není ověření identity nebo skutečného věku. Běžná BaseModel konverze se liší od přísného vstupního JSON kontraktu.

**Návaznosti:** post_enable→zapnout; mobil po předchozím grant.

**Čas a souběh:** Mobilní grant a enable nejsou společná transakce. Nový callee před commitem může jednorázově zmrazit demografická pásma; hlavní potvrzení zůstává prohlášením uživatele, ne nezávislým ověřením věku.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `categories` · `categories: dict[str, bool]` | Povinná mapa kategorií str→bool s další službovou normalizací. |
| `interval_days` · `interval_days: int = 1` | Int default 1 s původním validátorem 1/7/30 celých dní. Explicitních 7 nebo 30 zůstává dovolených; vynechaný vstup použije 1 a nejde o vynucenou změnu všech existujících dárců. |
| `adult_and_own_data` · `adult_and_own_data: bool` | Povinný bool uživatelského potvrzení. Pravdivost vynucuje služba, skutečný věk sama deklarace nezjišťuje. |
| `consent_version` · `consent_version: str` | Povinný str deklarované verze; bez zdejší minimální délky a bez samostatného ověření platného souhlasu. |

<a id="symbol-dda7d321dbb6416a"></a>

## `DonationEnableOut`

**ID:** `SYMBOL-dda7d321dbb6416a` · `backend/schemas/donation.py:161–167` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class DonationEnableOut(BaseModel):
```

**Účel:** Vrátí výsledek zapnutí a případně jednorázový odvolací kód.

**Vstupy:** Povinné enabled,donor_id,revocation_code_already_shown; code a next_due_at default None.

**Výsledek:** Pět polí zapnutí.

**Postup:** Model pouze nese data; jednorázovost vydání vynucuje identitní služba přes DB značku.

**Vedlejší účinky:** Bez zápisu do telefonního trezoru nebo automatického doručení výzkumníkovi.

**Chyby a meze:** None kód může souviset s dřívějším vydáním; není pokyn vytvořit jiný kód. Návrat neprokazuje bezpečné uložení klientem.

**Návaznosti:** zapnout, post_enable a mobilní průvodce.

**Čas a souběh:** Databázový krok nastává před telefonním uložením a zobrazením; next_due_at nezaručuje přesný čas buildu.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `enabled` · `enabled: bool` | Povinný bool výsledku zapnutí. |
| `donor_id` · `donor_id: str` | Povinný celý veřejný donor UUID text; odlišný od interního user_id. |
| `revocation_code` · `revocation_code: Optional[str] = None` | Optional str default None; citlivý jednorázově vydaný odvolací kód, který si musí bezpečně uchovat uživatel. |
| `revocation_code_already_shown` · `revocation_code_already_shown: bool` | Povinný bool vysvětlující předchozí vydání; nejde o potvrzení uložení v telefonu. |
| `next_due_at` · `next_due_at: Optional[datetime] = None` | Optional datetime default None plánovaného dalšího zpracování. |

<a id="symbol-3b4c50f8d8a6e3da"></a>

## `DonationRevokeIn`

**ID:** `SYMBOL-3b4c50f8d8a6e3da` · `backend/schemas/donation.py:170–171` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class DonationRevokeIn(BaseModel):
```

**Účel:** Vyžádá výslovné potvrzení odvolání darování.

**Vstupy:** Povinný confirm:bool bez výchozí hodnoty.

**Výsledek:** Validovaný vstup POST/revoke.

**Postup:** Model kontroluje bool; handler ještě odmítne nepravdivé potvrzení 422.

**Vedlejší účinky:** Žádné vlastní odvolání, mazání nebo odeslání.

**Chyby a meze:** Neobsahuje donor_id ani heslo; uživatele určuje auth dependency. Nejde o potvrzení příjemce, že vymazal své kopie.

**Návaznosti:** post_revoke→odvolat.

**Čas a souběh:** Jeden HTTP krok může mít následné souborové hranice; potvrzení samo je neřeší.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `confirm` · `confirm: bool` | Povinný bool bez defaultu. Nepravdivou hodnotu handler výslovně odmítne 422. |

<a id="symbol-02d17b45dab86256"></a>

## `DonationRevokeOut`

**ID:** `SYMBOL-02d17b45dab86256` · `backend/schemas/donation.py:174–181` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class DonationRevokeOut(BaseModel):
```

**Účel:** Oddělí odvolání účtu od vzniku odvolacího balíčku.

**Vstupy:** Povinné revoked,deleted_packages; nullable revocation_package,reason_code_if_null,donor_id,revocation_code.

**Výsledek:** Šest polí výsledku.

**Postup:** None odvolací balíček lze vysvětlit zvláštním důvodem; model ho sám nevytváří.

**Vedlejší účinky:** Žádné doručení souboru příjemcům.

**Chyby a meze:** revoked=True nezaručuje, že vznikl soubor nebo že jej výzkumník obdržel. deleted_packages není důkaz fyzického odstranění všech kopií.

**Návaznosti:** odvolat a mobilní dokončení odvolání.

**Čas a souběh:** Výmaz přijímací výzkumné DB je samostatný pozdější postup, není potvrzen HTTP odpovědí dárce.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `revoked` · `revoked: bool` | Povinný bool výsledku serverového odvolání, nikoli potvrzení příjemcova výmazu. |
| `deleted_packages` · `deleted_packages: int` | Povinný int počtu balíčků změněných podle služby; nepočítá všechny externí kopie. |
| `revocation_package` · `revocation_package: Optional[PackageOut] = None` | Optional PackageOut default None, metadata samostatného odvolacího souboru. |
| `reason_code_if_null` · `reason_code_if_null: Optional[str] = None` | Optional str default None důvodu, proč odvolací balíček nevznikl. |
| `donor_id` · `donor_id: Optional[str] = None` | Optional str default None veřejné identity dotčeného dárce. |
| `revocation_code` · `revocation_code: Optional[str] = None` | Optional str default None citlivého kódu pro následné ruční odvolání; odpověď sama jej nikam neodesílá. |

<a id="symbol-e5d0d88bab30e72d"></a>

## `_over_email`

**ID:** `SYMBOL-e5d0d88bab30e72d` · `backend/schemas/donation.py:111–119` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
def _over_email(v: Optional[str]) -> Optional[str]:
```

**Účel:** Normalizuje a základně ověří dobrovolný kontaktní e-mail pro nastavení darování.

**Vstupy:** Optional[str] po typové a délkové validaci contact_email; hranice je 254 znaků po strip a jednoduchý regex.

**Výsledek:** None beze změny; prázdný řetězec jako požadavek na vymazání; jinak oříznutá adresa, nebo ValueError.

**Postup:** None vrátí, poté strip; prázdno vrátí jako empty string; délku &gt;254 nebo nesplnění _EMAIL odmítne, ostatní text ponechá včetně velikosti písmen.

**Vedlejší účinky:** Žádné DB, e-mailové odeslání ani ověření vlastnictví adresy.

**Chyby a meze:** Regex není úplná RFC či deliverability kontrola. Field max_length 320 působí dříve; 254 znaků po strip není zárukou přijetí libovolně dlouhých okrajových mezer. Samostatné None při opt-in true nevymaže dřívější adresu.

**Návaznosti:** DonationSettingsIn._em přes field_validator(contact_email); put_settings následně volá uloz_nastaveni.

**Čas a souběh:** Synchronní před handlerem a commitem. Platnost adresy ani souhlas neudržuje v čase.

<a id="symbol-0e21631d82dabdc9"></a>

## `DonationSendOut`

**ID:** `SYMBOL-0e21631d82dabdc9` · `backend/schemas/donation.py:186–188` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class DonationSendOut(BaseModel):
```

**Účel:** Oznámí nové nebo již dříve evidované předání datového balíčku schránce.

**Vstupy:** Povinný status z sent/already_sent a volitelný datetime sent_at default None.

**Výsledek:** Dvě výstupní pole ručního send endpointu.

**Postup:** Literal omezí dva názvy úspěchu; nullable timestamp nese data ze služby bez vlastní kontroly cross-field vazby.

**Vedlejší účinky:** Samotný model neprovádí PUT ani neuklízí soubor.

**Chyby a meze:** Already_sent může být vráceno před novou kontrolou dostupnosti. Sent není potvrzení vyzvednutí výzkumem, úplného importu nebo výmazu všech lokálních bajtů.

**Návaznosti:** POST /packages/{package_id}/send a donation_schranka.odesli_balicek.

**Čas a souběh:** Sent_at se vztahuje k místní evidenci po odpovědi schránky; opakování může vrátit původní čas bez nového odeslání.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `status` · `status: Literal["sent", "already_sent"]` | Rozliší nové a dříve zaznamenané přijetí datového balíčku. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-5172113e8f489918). |
| `sent_at` · `sent_at: Optional[datetime] = None` | Čas místní evidence přijetí datového balíčku schránkou. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-5c8747adad3c3362). |

<a id="symbol-076dbed7e2120191"></a>

## `RevocationSentOut`

**ID:** `SYMBOL-076dbed7e2120191` · `backend/schemas/donation.py:191–193` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class RevocationSentOut(BaseModel):
```

**Účel:** Nese stav přijetí odvolací zprávy schránkou uvnitř souhrnu odvolání.

**Vstupy:** Status Literal sent/already_sent a sent_at Optional[datetime] default None.

**Výsledek:** Dvě pole pro neprázdnou DonationRevocationSendOut.revocation.

**Postup:** Validuje povolený stav a časový typ; sám neurčuje, zda jsou data dárce skutečně odstraněná.

**Vedlejší účinky:** Bez generování .gbrevoke, PUT nebo výmazu výzkumné DB.

**Chyby a meze:** Přijetí odvolání neprokazuje jeho přečtení a provedení výzkumníkem. Null timestamp je schématem přípustný; nejde o automatickou nulu.

**Návaznosti:** Schránková služba a DonationRevocationSendOut.revocation.

**Čas a souběh:** Already_sent označuje starší evidenci; výzkumné provedení má vlastní pozdější čas a důkaz.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `status` · `status: Literal["sent", "already_sent"]` | Rozliší nové a dříve zaznamenané přijetí odvolací zprávy. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-539d83f6d63f49b8). |
| `sent_at` · `sent_at: Optional[datetime] = None` | Čas místní evidence přijetí odvolací zprávy schránkou. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-b8242e0e0b952736). |

<a id="symbol-88ab8493873ed6a3"></a>

## `DonationRevocationSendOut`

**ID:** `SYMBOL-88ab8493873ed6a3` · `backend/schemas/donation.py:196–206` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class DonationRevocationSendOut(BaseModel):
```

**Účel:** Oddělí doručení odvolací zprávy od pokusů o odstranění dosud nevyzvednutých dat ve schránce.

**Vstupy:** Revocation nullable, reason_code_if_null nullable a tři int čítače drops_deleted/not_found/failed s default 0.

**Výsledek:** Pět polí odpovědi POST/revocation/send.

**Postup:** Neprázdná revocation validuje RevocationSentOut; každá mazací větev má vlastní čítač. Schéma nehlídá nezáporné gt/ge ani součet nebo vazbu důvodu na revocation.

**Vedlejší účinky:** Žádný vlastní výmaz, odvolání souhlasu nebo doručení; jen DTO výsledku služby.

**Chyby a meze:** Not_found neodliší vyzvednutí od dřívějšího smazání. Deleted není výmaz výzkumné DB. None revocation může doprovodit již provedené vzdálené mazání; výstup není vše-nebo-nic.

**Návaznosti:** Send_revocation→donation_schranka.odesli_odvolani; mobilní stav a případné opakování.

**Čas a souběh:** Čítače popisují pokusy tohoto volání, nikoli celoživotní statistiku. Upload zprávy může selhat po dřívějším dokončení mazání.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `revocation` · `revocation: Optional[RevocationSentOut] = None` | Oddělený výsledek doručení odvolací zprávy. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-07f8b355bbd73fdb). |
| `reason_code_if_null` · `reason_code_if_null: Optional[str] = None` | Vysvětlí, proč není výsledek odvolací zprávy dostupný. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-b963d4a57a3633b4). |
| `drops_deleted` · `drops_deleted: int = 0` | Počet datových objektů, u nichž schránka v tomto volání odpověděla 204. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-c6aed4be3d5e6de7). |
| `drops_not_found` · `drops_not_found: int = 0` | Počet objektů, které schránka při pokusu nenašla. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-185f9c314e74c381). |
| `drops_failed` · `drops_failed: int = 0` | Počet právě zkoušených vzdálených výmazů, které se nepodařily. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-136b047e2294eb60). |

<a id="symbol-654094b2db00e909"></a>

## `DonationDocumentOut`

**ID:** `SYMBOL-654094b2db00e909` · `backend/schemas/donation.py:209–212` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class DonationDocumentOut(BaseModel):
```

**Účel:** Přenese jeden titulovaný informační dokument pro darování.

**Vstupy:** Tři povinné texty id, title a body_markdown.

**Výsledek:** Jeden dokument s Markdown obsahem, nikoli vykreslená obrazovka či právní posudek.

**Postup:** BaseModel validuje textové typy; neprázdnost a jedinečnost ID napříč seznamem kontroluje dokumenty._nacti, ne tato třída.

**Vedlejší účinky:** Bez čtení souboru, souhlasu, renderování nebo sanitizace Markdownu.

**Chyby a meze:** Schéma samo nemá min_length. Název a obsah nejsou ověřením schválení; serverový přenos není důkaz bezpečného vykreslení na každém klientu.

**Návaznosti:** DonationDocumentsOut.documents a GET/documents přes službu dokumenty.

**Čas a souběh:** Jde o text platný pro daný načtený verzovaný soubor; model neuchovává jeho historii ani datum podpisu.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `id` · `id: str` | Stabilní identifikátor jednoho textového dokumentu. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-b1877e0c49402175). |
| `title` · `title: str` | Čitelný titulek konkrétního dokumentu. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-6138560560e45a0f). |
| `body_markdown` · `body_markdown: str` | Celé tělo dokumentu v Markdown podobě. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-e1ecf67b2b192377). |

<a id="symbol-d9f56965e08a0763"></a>

## `DonationDocumentsOut`

**ID:** `SYMBOL-d9f56965e08a0763` · `backend/schemas/donation.py:215–221` · SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
class DonationDocumentsOut(BaseModel):
```

**Účel:** Vrátí celou lokalizovanou sadu textů s výslovným návrhovým nebo nedostupným stavem.

**Vstupy:** Povinné status draft/approved/unavailable a lang; nullable version/reason a čerstvý seznam dokumentů z default_factory.

**Výsledek:** Pět polí pro přihlášenou mobilní stránku dokumentů.

**Postup:** Literal hlídá názvy stavu. Callee vybere cs/en/sk s fallbackem cs, kontroluje dokumenty a dodá skutečný vrácený jazyk; při chybě version None / documents []/documents_unavailable.

**Vedlejší účinky:** Model sám nečte soubor, neschvaluje text ani nezapíná darování.

**Chyby a meze:** Approved je hodnota zdrojového JSON, nikoli samostatný právní důkaz. Fallback může vrátit jiný jazyk. Prázdný seznam se s unavailable nesmí tvářit jako schválené prázdné dokumenty.

**Návaznosti:** GET /api/v1/donation/documents, dokumenty.dokumenty a mobilní darovani_dokumenty_page.

**Čas a souběh:** Dokumenty jsou čitelné při vypnutém darování, stále však pod auth. Verze textu není verze schématu 0106 nebo potvrzení jeho nasazení.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `status` · `status: Literal["draft", "approved", "unavailable"]` | Rozliší návrh textů, deklarované schválení a nedostupnost. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-b94b80c42c17ff8e). |
| `version` · `version: Optional[str] = None` | Verze skutečně načtené sady dokumentů. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-b5a58af8172d1288). |
| `lang` · `lang: str` | Jazyk sady, kterou server skutečně vrací. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-1f49195b8d9bdd2f). |
| `documents` · `documents: list[DonationDocumentOut] = Field(default_factory=list)` | Seznam konkrétních textů jedné sady. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-f45313e75452c0ed). |
| `reason_code` · `reason_code: Optional[str] = None` | Důvod nedostupnosti sady dokumentů. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-9fb2f9d3b47de0d8). |

## Konstanty, indexové a validační vazby

| Zdroj a vlastník | Jméno | Význam |
|---|---|---|
| `backend/schemas/donation.py:16 / module` | `POVOLENE_INTERVALY` | 1/7/30 celých dní; vlastní technické pravidlo, ne klinická mez. |
| `backend/schemas/donation.py:108 / module` | `_EMAIL` | Jednoduchý regex pro základní e-mailový tvar; neověřuje doručitelnost nebo vlastnictví. |
| `backend/schemas/donation.py:133 / DonationSettingsIn` | `_iv` | Připojí _over_interval pro 1/7/30 dní. Výchozí vynechaná hodnota se standardně nevaliduje; validate_default zde není nastavené. Default režim field_validator je after. |
| `backend/schemas/donation.py:134 / DonationSettingsIn` | `_em` | Připojí _over_email pro strip/prázdný text/regex/délku. Výchozí vynechaná hodnota se standardně nevaliduje; validate_default zde není nastavené. Default režim field_validator je after. |
| `backend/schemas/donation.py:141 / DonationPreviewIn` | `_iv` | Připojí _over_interval pro 1/7/30 dní. Výchozí vynechaná hodnota se standardně nevaliduje; validate_default zde není nastavené. Default režim field_validator je after. |
| `backend/schemas/donation.py:158 / DonationEnableIn` | `_iv` | Připojí _over_interval pro 1/7/30 dní. Výchozí vynechaná hodnota se standardně nevaliduje; validate_default zde není nastavené. Default režim field_validator je after. |
