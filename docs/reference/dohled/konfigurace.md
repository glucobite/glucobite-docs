# Reference celé konfigurace dohledového centra

[Reference](../README.md) · [Všechna nastavení](../../instalace/konfigurace-dohledu.md) · [Relace](relace-a-konfigurace.md)

Reference rozlišuje jednotlivé konfigurační jednotky. Veřejný host a jeho továrna mají vymezené statické ověření; rozsah kontroly ostatních polí určují jejich vlastní karty. Původní AST s dataclass a devíti továrnami prošlo 59 kontrolami s výhradně paměťovými getenv a Path. Skutečné prostředí, tajné soubory, main, síť ani kontejner se nečetly nebo nespouštěly. Sedm starších identit a důkazy jsou zachované; anonymní továrny mají nyní identitu podle pole.

## Modul `admin-dashboard/app/config.py`

<a id="symbol-5be58c03d1875ce5"></a>
### `ZASTUPNA_ADRESA_SERVERU`

**ID:** `SYMBOL-5be58c03d1875ce5` · **Umístění:** `admin-dashboard/app/config.py:32–32`

```python
ZASTUPNA_ADRESA_SERVERU = "<adresa-serveru>"
```

**Účel:** Poskytne rozpoznatelný zástupný text místo domény původního provozovatele v důvodových popiscích TLS.

**Vstupy a předpoklady:** Žádné vstupy; pevný řetězec v modulu konfigurace.

**Výstup:** Doslovný text `<adresa-serveru>`. Není to funkční hostname ani skutečná adresa této instalace.

**Postup a pravidla:** Při chybějícím použitelném hostu potvrzenky a prázdném normalizovaném prostředí jej zvolí _host_certifikatu.

**Vedlejší účinky:** Samotná konstanta nic nečte ani nezapisuje.

**Chyby a meze:** Zástupný text není úspěšná konfigurace, DNS ani TLS důkaz. Jinja jej při zobrazení escapuje jako text.

**Volající a návaznosti:** _host_certifikatu a přes něj _cert_labelled; šablony Studie a Systém mají jiné vlastní fallback věty.

**Čas a souběh:** Pevná modulová hodnota bez cache nebo časové platnosti měření.

**Platnost:** aktuální statické čtení 30. 10. 2026; tato jednotka nebyla nově spuštěna. Kódový stav není důkaz nasazení ani dostupnosti adresy.

<a id="symbol-705caa1709bc1021"></a>
### `verejny_host_serveru`

**ID:** `SYMBOL-705caa1709bc1021` · **Umístění:** `admin-dashboard/app/config.py:35–42`

```python
verejny_host_serveru() -> str
```

**Účel:** Načte a lehce normalizuje veřejné jméno serveru pro návody dohledu.

**Vstupy a předpoklady:** DASHBOARD_PUBLIC_SERVER_HOST v prostředí procesu; absence nebo prázdný text. Nemá parametr a nečte skutečný dashboard.env soubor.

**Výstup:** String; prázdný znamená nenastaveno. Zachovává velikost písmen vlastního hostu, vnitřní cestu, port a jiné nezakázané znaky.

**Postup a pravidla:** Vezme getenv nebo prázdný text a stripne okolní whitespace. Postupně zkusí prefix https:// a pak http:// s porovnáním raw.lower(); nalezený úvod odstraní ze skutečného raw. Nakonec odstraní všechna okrajová lomítka přes strip("/"). Další trim ani URL parser nepoužije.

**Vedlejší účinky:** Čte prostředí, nic do něj neukládá a nedělá síťový dotaz.

**Chyby a meze:** Není DNS, URL, portový ani shellový validátor. Neodmítne vnitřní cestu či mezery vzniklé za odstraněným prefixem, nekanonizuje case hostu a nemá místní catch. Dva prefixy v pořadí https→http mohou odstranit oba; opačné pořadí se nepřezkouší.

**Volající a návaznosti:** Default factory DashboardSettings.public_server_host a záložní větev _host_certifikatu. Přímý argument DashboardSettings factory úplně obejde.

**Čas a souběh:** Při každém volání čte aktuální prostředí procesu. Nastavení vytvořené přes dataclass si výsledek ponechá; TLS helper jej může při svém dalším volání načíst znovu.

**Platnost:** aktuální statické čtení 30. 10. 2026; tato jednotka nebyla nově spuštěna. Kódový stav není důkaz nasazení ani dostupnosti adresy.

<a id="symbol-8d6bbbeae50933cb"></a>
### `_env_text`

**ID:** `SYMBOL-8d6bbbeae50933cb` · **Umístění:** `admin-dashboard/app/config.py:45`

```python
_env_text(name: str, default: str) -> str
```

Přečte neprázdnou textovou konfiguraci z prostředí nebo použije výchozí hodnotu.

**Vstupy, výsledek, účinky a meze:** Parametry name a default jsou řetězce. Nepřítomný nebo po strip prázdný údaj vrátí jako default, jiný ořízne. Neověřuje URL, absolutní cestu, hostname ani schéma. Čte prostředí při každém volání; hotové DashboardSettings tím nepřepisuje.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-bc57e70e0d85cf87"></a>
### `_env_tuple`

**ID:** `SYMBOL-bc57e70e0d85cf87` · **Umístění:** `admin-dashboard/app/config.py:53`

```python
_env_tuple(name: str, default: tuple[str, ...]) -> tuple[str, ...]
```

Převede čárkami oddělenou konfiguraci na neprázdný seznam hodnot.

**Vstupy, výsledek, účinky a meze:** Při absenci vrátí default tuple. Jinak rozdělí podle čárek, ořízne a vynechá prázdné položky; prázdný výsledek opět nahradí default. Zachová pořadí, duplicity i velikost písmen. Prázdný text tedy allowlist nevypne a nezaloží prázdný seznam. Používají dvě továrny allowed_hosts a allowed_origins.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-2c68fdf6f7e5cfee"></a>
### `_env_secret_dir`

**ID:** `SYMBOL-2c68fdf6f7e5cfee` · **Umístění:** `admin-dashboard/app/config.py:63`

```python
_env_secret_dir() -> Path
```

Určí adresář tajných podkladů z textové konfigurace.

**Vstupy, výsledek, účinky a meze:** Vrací Path z DASHBOARD_SECRET_DIR s výchozí cestou vlastní instalace. Volá _env_text, nečte obsah tajného souboru a neověřuje existenci nebo práva adresáře. Při importu výsledkem vzniká modulová SECRET_DIR; pozdější změna prostředí ji sama nepřepočítá.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-a781b6816a3cdd8e"></a>
### `SecretUnavailable`

**ID:** `SYMBOL-a781b6816a3cdd8e` · **Umístění:** `admin-dashboard/app/config.py:70`

```python
SecretUnavailable(Exception)
```

Pojmenovává očekávanou nedostupnost nebo nepovolený název tajného podkladu.

**Vstupy, výsledek, účinky a meze:** Vlastní prázdná podtřída Exception, bez dalšího stavu nebo I/O. Read_runtime_secret ji vyvolá s obecným kódem. Továrny klienta a hlídače v main zachytávají tento typ; není to univerzální zachycení všech výjimek čtení.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-5b6c379d1c88e198"></a>
### `read_runtime_secret`

**ID:** `SYMBOL-5b6c379d1c88e198` · **Umístění:** `admin-dashboard/app/config.py:89`

```python
read_runtime_secret(name: str) -> str
```

Načte jeden ze šesti povolených tajných podkladů z aktuálního modulového adresáře.

**Vstupy, výsledek, účinky a meze:** Name musí přesně patřit do _SECRET_NAMES, jinak secret_not_allowlisted před čtením cesty. SECRET_DIR/name čte jako UTF-8 a strip. OSError nebo prázdný obsah vrátí jako SecretUnavailable(secret_unavailable) bez původní příčiny; UnicodeDecodeError zůstává nezachycená. Vrací text bez cache a nic nezapisuje. Neověřuje vlastníka, práva, symlinky ani velikost; skutečné soubory nebyly v dokumentačním běhu čteny.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-135483fcc0d8cc1e"></a>
### `_env_bool`

**ID:** `SYMBOL-135483fcc0d8cc1e` · **Umístění:** `admin-dashboard/app/config.py:102`

```python
_env_bool(name: str, default: bool=False) -> bool
```

Převede textový přepínač prostředí s výslovným výchozím stavem.

**Vstupy, výsledek, účinky a meze:** Absence vrátí default, jinak trim/lower a přesná množina 1,true,yes,on znamená True. Každý jiný text včetně prázdného a překlepu je False bez varování. Továrna alertingu má default=True, potvrzení soukromí False. Neprovádí vlastní ověření provozního tvrzení.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-e1322b2c3557d07c"></a>
### `_env_interval`

**ID:** `SYMBOL-e1322b2c3557d07c` · **Umístění:** `admin-dashboard/app/config.py:107`

```python
_env_interval() -> int
```

Načte počet sekund mezi pokusy hlídače s dolní mezí třicet.

**Vstupy, výsledek, účinky a meze:** ALERTING_INTERVAL_SECONDS při absenci vychází z textu 300. Vrací max(30,int(value)); ValueError včetně prázdného nebo desetinného textu vrací 300. Záporné číslo dá 30, horní mez zde není. Přímý parametr DashboardSettings továrnu obejde. Samotné načtení nespouští hlídač.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-53758644497c6caf"></a>
### `_env_reminder_hours`

**ID:** `SYMBOL-53758644497c6caf` · **Umístění:** `admin-dashboard/app/config.py:114`

```python
_env_reminder_hours() -> float
```

Načte počet hodin mezi opakovanými upozorněními hlídače.

**Vstupy, výsledek, účinky a meze:** Absence ALERTING_REMINDER_HOURS dává 3.0, prázdný text 0.0, jinak max(0.0,float(value)), ValueError 3.0. Záporná hodnota se omezí na nulu; NaN zde vyjde 0.0 a kladné nekonečno zůstane. Význam nuly a opakování vlastní hlídač, nejde o automatický důkaz doručení.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-331d1dff45768866"></a>
### `DashboardSettings`

**ID:** `SYMBOL-331d1dff45768866` · **Umístění:** `admin-dashboard/app/config.py:133`

```python
DashboardSettings()
```

Sdružuje konfiguraci webu, relace, datových zdrojů a provozního hlídače.

**Vstupy, výsledek, účinky a meze:** Dataclass používá továrny čtoucí prostředí při vytvoření instance a pevné výchozí hodnoty. Samostatně doplněné pole `public_server_host` používá `verejny_host_serveru`; přímo předaný argument tuto továrnu obejde. Konstruktorový argument má přednost před továrnou a neprochází její normalizací; anotace ani frozen nevalidují typ, URL nebo rozsah. Create_app si drží zvolenou instanci. Tajný adresář je oddělená modulová konstanta, nikoli pole objektu. Úplné jednotky, defaults a spotřebitele obsahuje konfigurační kapitola.

**Současný kód** (HEAD `b035f4456`; `nas_copy_card` je nasazené od dohledu 1.17.16 z 11. 11. 2026, `server_project_dir`, `server_ops_user` a `server_ops_context()` nejpozději od dohledu 1.17.15 z 6. 11. 2026; vše bylo i v dohledu 1.17.17, nasazeném 12. 11. 2026 (`d240ba394`)): Pole `nas_copy_card` čte `DASHBOARD_NAS_COPY_CARD` přes `_env_bool` (výchozí `False`; pravda jen pro `1`, `true`, `yes`, `on`). Pole `server_project_dir` čte `DASHBOARD_SERVER_PROJECT_DIR` (výchozí `/opt/glucobite`, koncové lomítko se odřízne) a `server_ops_user` čte `DASHBOARD_SERVER_OPS_USER` (výchozí doslova `$USER`); prázdná nebo jen mezerová hodnota znamená výchozí. Metoda `server_ops_context()` vrací `project_dir`, `data_dir` (`project_dir` + `/data`) a `ops_user` pro návody stránky Systém. Výchozí hodnoty modulových konstant jsou neutrální (`localhost`, `/run/secrets/glucobite-dashboard`); konkrétní server je dodává v `dashboard.env`. Pole mění jen zobrazení stránek, ne čtení potvrzenek ani poplachy.

**Souvislosti:** [Pole a proměnné prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).


**Účinnost veřejného hostu:** hodnota pole se určí při konstrukci nastavení. Důvodový popisek TLS má samostatnou záložní větev čtoucí aktuální prostředí procesu. Ostatní pole mají vlastní vymezení kontroly.

<a id="symbol-7997cddcff7cd41b"></a>
### `DashboardSettings.backend_origin.default_factory`

**ID:** `SYMBOL-7997cddcff7cd41b` · **Umístění:** `admin-dashboard/app/config.py:136`

```python
lambda
```

Dodá výchozí adresu interního backendu při vzniku nastavení.

**Vstupy, výsledek, účinky a meze:** Bezargumentový callback pole backend_origin volá _env_text(DASHBOARD_BACKEND_ORIGIN, DEFAULT_BACKEND_ORIGIN). Neplatnou neprázdnou URL neodmítá. Jeho identita patří tomuto poli a nezávisí na pořadovém čísle lambda v souboru.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-624262c5d2161eb5"></a>
### `DashboardSettings.allowed_hosts.default_factory`

**ID:** `SYMBOL-624262c5d2161eb5` · **Umístění:** `admin-dashboard/app/config.py:160`

```python
lambda
```

Dodá seznam povolených hostů pro formulářové požadavky.

**Vstupy, výsledek, účinky a meze:** Bezargumentový callback pole allowed_hosts volá _env_tuple s DASHBOARD_ALLOWED_HOSTS a výchozími hosty. Nevynucuje malá písmena ani neodebírá port. Spotřebitel unsafe_request_allowed zpracovává Host samostatně; hodnoty musí odpovídat jeho očekávanému tvaru.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-e894290f7a57cf7e"></a>
### `DashboardSettings.allowed_origins.default_factory`

**ID:** `SYMBOL-e894290f7a57cf7e` · **Umístění:** `admin-dashboard/app/config.py:163`

```python
lambda
```

Dodá přesné povolené originy prohlížeče.

**Vstupy, výsledek, účinky a meze:** Bezargumentový callback pole allowed_origins čte DASHBOARD_ALLOWED_ORIGINS přes _env_tuple. Neprovádí kanonizaci schématu, portu nebo koncového lomítka. Spotřebitel používá přesnou shodu neprázdného Origin; nejde o nastavení CORS celého backendu.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-7d2ad5dfd95c5cea"></a>
### `DashboardSettings.alerting_enabled.default_factory`

**ID:** `SYMBOL-7d2ad5dfd95c5cea` · **Umístění:** `admin-dashboard/app/config.py:172`

```python
lambda
```

Dodá výchozí zapnutí hlídače při vzniku konfigurace.

**Vstupy, výsledek, účinky a meze:** Bezargumentový callback volá _env_bool(ALERTING_ENABLED, True). Vlastní argument konstruktoru má přednost. True pouze povoluje další sestavení hlídače, které potřebuje klienta a podklady; nic neodesílá. Zachovává historické ID dřívějšího DashboardSettings.lambda#1, nyní jde ve zdroji o čtvrtou lambdu.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-167ce287b9858e53"></a>
### `DashboardSettings.public_dashboard_url.default_factory`

**ID:** `SYMBOL-167ce287b9858e53` · **Umístění:** `admin-dashboard/app/config.py:178`

```python
lambda
```

Dodá adresu dohledu použitou v provozním upozornění.

**Vstupy, výsledek, účinky a meze:** Bezargumentový callback čte DASHBOARD_PUBLIC_URL přes _env_text. Nemění bind adresu webu ani URL backendového klienta. Nevaliduje dostupnost a správnost odkazu.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-eff1e96a6c135719"></a>
### `DashboardSettings.privacy_review_confirmed.default_factory`

**ID:** `SYMBOL-eff1e96a6c135719` · **Umístění:** `admin-dashboard/app/config.py:188`

```python
lambda
```

Dodá výslovně nakonfigurované tvrzení o potvrzení soukromí.

**Vstupy, výsledek, účinky a meze:** Bezargumentový callback volá _env_bool(DASHBOARD_PRIVACY_REVIEW_CONFIRMED, False). Čistá nenastavená instance nic nepotvrzuje. Bool není odborné nebo právní posouzení ani ověření skutečného počtu pacientů; zobrazení dále kombinuje backendové údaje.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-f867e0b3970ed1d3"></a>
### `DashboardSettings.ip_allowlist.default_factory`

**ID:** `SYMBOL-f867e0b3970ed1d3` · **Umístění:** `admin-dashboard/app/config.py:194`

```python
lambda
```

Dodá popis vnějšího omezení IP pro zobrazení v dohledu.

**Vstupy, výsledek, účinky a meze:** Bezargumentový callback čte DASHBOARD_IP_ALLOWLIST s výchozím prázdným textem. Sám neinstaluje nginx pravidlo a neprovádí síťový test. Provoz_context následně převádí známý klíč lan_vpn na popisek, jiný neprázdný text zachová.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-25f2bc4ddc9a3f54"></a>
### `DashboardSettings.provoz_context`

**ID:** `SYMBOL-25f2bc4ddc9a3f54` · **Umístění:** `admin-dashboard/app/config.py:219`

```python
provoz_context(self) -> dict
```

Připraví dvě provozní deklarace pro šablony bez ověřování infrastruktury.

**Vstupy, výsledek, účinky a meze:** Ořízne self.ip_allowlist nebo prázdný text. Prázdný vrátí jako ip_allowlist_label=None, známý klíč po lower přes IP_ALLOWLIST_LABELS, jiný ponechá v původní velikosti písmen. Privacy_review_confirmed převede bool; při chybném přímém řetězci false by proto vzniklo True, protože konstruktor nevaliduje typ. Vrací dict, nic nezapisuje ani nekontaktuje síť. Main.context jej předá šablonám; není to kontrola skutečného IP filtru nebo odborného potvrzení.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

<a id="symbol-1fd2498038549744"></a>
### `DashboardSettings.server_ops_context`

**ID:** `SYMBOL-1fd2498038549744` · **Umístění:** `admin-dashboard/app/config.py:231`

```python
server_ops_context(self) -> dict
```

Připraví cestu projektu a provozního uživatele pro návody na stránce Systém (F0 skupina D, 3. 11. 2026).

**Vstupy, výsledek, účinky a meze:** Čte jen pole `server_project_dir` a `server_ops_user` instance. Vrací slovník s klíči `project_dir`, `data_dir` (`project_dir` + `/data`) a `ops_user`. Výchozí hodnoty polí jsou neutrální (`/opt/glucobite` a doslova `$USER`), skutečné hodnoty dodává prostředí dohledu. Nic nezapisuje, nekontroluje existenci cesty ani uživatele a nemění poplachy. Šablonový kontext v `admin-dashboard/app/main.py` výsledek předá pod klíčem `server_ops`.

**Souvislosti:** [30 polí a deset proměnných prostředí](../../instalace/konfigurace-dohledu.md) · [Přístup a připravenost](../../provoz/dohled-pristup-a-pripravenost.md) · [Relace a spotřebitelé](../../technika/dohled-relace.md).

