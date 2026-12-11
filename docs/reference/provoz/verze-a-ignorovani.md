# Zdrojová metadata verze a pravidla nezařazování

[Reference](../README.md) · [Vydání](../../zmeny/vydani.md) · [Instalace](../../instalace/README.md) · [Nasazení backendu](../../provoz/nasazeni-backendu.md)

Dvě Python konstanty a jeden soubor pravidel Gitu jsou logické konfigurační jednotky. Nejsou funkcemi a jejich přítomnost neprokazuje běžící proces, vytvořený artefakt nebo odstranění soukromých dat z historie. Dřívější parsování Pythonu je historický podklad; současné konstanty byly ručně přečteny bez nového parsování nebo importu konfigurace. Ignore se čte jako uspořádaný soubor pravidel. Pro skutečné datované nasazení platí samostatná evidence. Úzká doplnění ze 17. listopadu 2026 (HEAD `828e9871a`), z 19. listopadu 2026 (revize `e1cd233a8`) a z 23. listopadu 2026 (revize `54018eb58`) aktualizují pouze dvě zdrojové deklarace. Konstanta `RELEASE_TAG` (prázdný řetězec, ř. 218) zatím nemá vlastní kartu. Jejich další spotřebitelé a soubor ignore zůstávají v původním datovaném přezkumu; nový import ani provozní kontrola neproběhly.

<a id="symbol-ae12f34d5dc7ec17"></a>

### `BACKEND_VERSION`

**ID:** `SYMBOL-ae12f34d5dc7ec17` · **Aktuální deklarace (23. 11. 2026):** `backend/build_info.py:137` · SHA-256 `0b0af0abcc6f7649f5a6a7f3113d91dfd5e33b913d7aec64b0ca57c2a548a664`. Otisk váže tento řádek, nikoli nový přezkum celého souboru.

```python
BACKEND_VERSION = "1.56.4"
```

**Účel:** Určuje zdrojové číslo verze backendu používané jeho spotřebiteli.

**Vstupy:** Pevný řetězcový literál 1.56.4 v build_info.py.

**Výsledek:** String 1.56.4; není to číslo databázové migrace ani verze APK.

**Postup:** Při inicializaci modulu přiřadí literál jménu BACKEND_VERSION. Samotná deklarace nic nezjišťuje ze serveru.

**Vedlejší účinky:** Bez vlastního DB, HTTP nebo logování; načtení hodnoty ostatními moduly je samostatná návaznost.

**Chyby a meze:** Přítomnost literálu v pracovní kopii neprokazuje běžící verzi a stejné číslo může nést více revizí zdroje. Veřejná metadata FastAPI mají záměrně historickou 1.0.0. Název lze v Pythonu technicky znovu přiřadit.

**Návaznosti:** main pro chráněný backend_version, dohledový backend service, HTML reporty, historie profilu a export darování. OFF User-Agent ji vloží jen pokud nastavení neposkytne celý vlastní OFF_USER_AGENT.

**Čas a souběh:** Načítá se při inicializaci/importu spotřebitelů, bez automatického obnovení běžícího procesu po editaci souboru. Nasazení se dokládá oddělenou datovanou evidencí.

**Platnost a ověření:** Dne 23. listopadu 2026 byla v revizi `54018eb58` (soubor je do HEAD `aae0f183f` beze změny) bez importu nebo spuštění přečtena právě deklarace `BACKEND_VERSION = "1.56.4"`, kterou zavedl commit `f838dd1ad` (20. 11. 2026). Podle projektové evidence projekt backend 1.56.4 nasadil 20. 11. 2026 ve 20:54 z revize `54018eb58`. Předtím byl nasazený 1.56.3 z revize `121cc5435` (20. 11. 2026 v 19:48), kde je `BACKEND_VERSION = "1.56.3"` (verzi 1.56.2 z commitu `700456a50` projekt samostatně nenasadil), 1.56.1 z revize `e1cd233a8` (19. 11. 2026 ve 13:49), kde je `BACKEND_VERSION = "1.56.1"`, 1.56.0 z revize `1dae80729` (18. 11. 2026 v 09:33; prázdný commit, kód shodný s `828e9871a`), kde je `BACKEND_VERSION = "1.56.0"`, 1.55.3 z revize `035b7b1a9` (17. 11. 2026 ve 20:32), kde je `BACKEND_VERSION = "1.55.3"`, 1.55.2 z `30149fb0c` (16. 11. 2026) a 1.55.1 z `d240ba394` (12. 11. 2026). Hodnota není dokladem nasazení, vytvoření APK ani účinné konfigurace. Ostatní návaznosti této karty mají dřívější přezkum z 31. října; změna celého otisku je automaticky neobnovuje. [Doložená vydání](../../zmeny/vydani.md#nasazeni-run9-20261111) oddělují nynější zdrojové hodnoty a doložený provoz.

<a id="symbol-12fc5e23633add4e"></a>

### `LATEST_APP_VERSION`

**ID:** `SYMBOL-12fc5e23633add4e` · **Aktuální deklarace (23. 11. 2026):** `backend/build_info.py:206` · SHA-256 `0b0af0abcc6f7649f5a6a7f3113d91dfd5e33b913d7aec64b0ca57c2a548a664`. Otisk váže tento řádek, nikoli nový přezkum celého souboru.

```python
LATEST_APP_VERSION = "1.48.1"
```

**Účel:** Dodává výchozí nejnovější semver jádro APK pro serverové nastavení.

**Vstupy:** Pevný řetězec 1.48.1 bez build čísla.

**Výsledek:** String 1.48.1 převzatý jako výchozí hodnota Settings.latest_app_version.

**Postup:** Přiřadí literál; config jej importuje pod interním aliasem a použije jako default pole.

**Vedlejší účinky:** Sama deklarace nevytváří APK, neposílá aktualizaci a nenačítá skutečné prostředí.

**Chyby a meze:** Účinná konfigurace může default přepsat. Hodnota neověřuje sestavení konkrétního buildu, instalaci, dostupnost odkazu ani úspěšný přenos; nejnižší podporovaná verze je samostatné nastavení.

**Návaznosti:** backend/config.py latest_app_version a navazující verze pro mobil/dohled. Samostatný test porovnává první odpovídající nadpis APK changelogu bez části +build.

**Čas a souběh:** Default se vyhodnocuje při konstrukci nastavení; změna souboru neaktualizuje automaticky již žijící instanci nastavení.

**Platnost a ověření:** Dne 23. listopadu 2026 byla v revizi `54018eb58` (soubor je do HEAD `aae0f183f` beze změny) bez importu nebo spuštění přečtena právě deklarace `LATEST_APP_VERSION = "1.48.1"`, kterou zavedl commit `700456a50` (19. 11. 2026, backend 1.56.2, samostatně nenasazený). APK 1.48.1+65 projekt sestavil 20. 11. 2026 v 19:51 z revize `9b125e0a2` a podle changelogu je od 20. 11. 2026 nainstalované u majitele; kód aplikace má stejný jako APK 1.48.0+64. Backendy s touto hodnotou projekt nasadil 20. 11. 2026: 1.56.3 (revize `121cc5435`) v 19:48 a 1.56.4 (revize `54018eb58`) ve 20:54. Dřívější backend 1.56.1 (`e1cd233a8`, 19. 11. 2026) měl `LATEST_APP_VERSION = "1.48.0"`, což odpovídá APK 1.48.0+64, sestavenému 19. 11. 2026 ve 13:54 z revize `9d7fd1cac` a téhož dne kolem 14:00 nainstalovanému u majitele; dřívější backend 1.56.0 (`1dae80729`, 18. 11. 2026) měl `LATEST_APP_VERSION = "1.47.0"` a backend 1.55.3 (`035b7b1a9`, 17. 11. 2026) `"1.46.2"`; skutečně účinnou hodnotu prostředí dokumentace nečetla. APK 1.47.0+63, sestavené 17. 11. 2026 ve 22:44 z revize `527494428`, bylo podle changelogu nainstalované po nasazení backendu 1.56.0 (instalace nahlášena 19. 11. 2026); APK 1.46.2+62 je podle projektu postavené 17. 11. 2026 ve 21:06 a téhož dne nainstalované u majitele. Hodnota není dokladem nasazení, vytvoření APK ani účinné konfigurace. Ostatní návaznosti této karty mají dřívější přezkum z 31. října; změna celého otisku je automaticky neobnovuje. [Doložená vydání](../../zmeny/vydani.md#nasazeni-run9-20261111) oddělují nynější zdrojové hodnoty a doložený provoz.

<a id="symbol-712af8cc3f269842"></a>
### `configuration.ignore_rules`

**ID:** `SYMBOL-712af8cc3f269842` · **Umístění:** `.gitignore:1` (276 řádků na HEAD `43f1128c8`)

```text
.gitignore [ordered path rules, not callable function]
```

Vymezuje nezařazované lokální soubory a potřebné zdrojové výjimky.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Pravidla pokrývají konfiguraci a klíče, build/cache/venv, úložiště a exporty, záznamy, dočasné výstupy a vybrané pracovní stopy. Na konci jsou konkrétní výjimky pro zvukové assets potřebné APK. Face má vedle widgetu výslovné developer_key*/bin vzory. Web-GlucoBite je samostatný Git a v kořenovém repu vynechaný; dokumentace V1 se nevynechává celá, jen uvedené lokální cache/archivy. To je jiné pravidlo než úvodní výjimka nasazovací G3. Ignore sám neodstraní už sledovaný soubor nebo starou historii; vzory a pořadí mají přesná Git pravidla. Výzkumná komponenta přidává výjimku jen pro vzorovou .env.vyzkum.example a ignorování skutečné .env.vyzkum, adresářů data/klice/.venv a přípon agekey/gbdonation/gbrevoke. Tyto vzory samy nedokládají obsah souborů ani jejich absenci ve starém indexu nebo historii. Skutečné klíče ani soukromé záznamy se kvůli této kontrole nečetly.

**Druh ověření:** Celý vlastní soubor přečtený, přesná změna pravidel zachycená. Ignorování neovlivňuje již sledované soubory; význam pořadí, negace a adresářů stanoví [primární dokumentace Git gitignore](https://git-scm.com/docs/gitignore). Neproběhlo přidávání, odebírání nebo přepis historie.

**Platnost a ověření:** Dne 13. listopadu 2026 byl na HEAD `4d7f4258e` celý soubor porovnán s revizí přezkumu `c03573230`. Prvních 270 řádků je beze změny. Commit `3492354f3` (13. 11. 2026) připsal na konec komentář a pravidlo `docs/navody/snimky-z-telefonu-prichozi/`: fotky z telefonu majitele před kontrolou mohou obsahovat glykémie nebo osobní údaje, proto zůstávají jen v místní složce mimo Git. Pravidlo samo nedokládá, že taková složka existuje, ani že se podobný soubor nedostal do starší historie; obsah složky se nečetl. Commit `d36274da5` (13. 11. 2026) připsal na konec další komentář a pravidlo `/vyzkum-data/` (ř. 275–276 na HEAD `43f1128c8`, soubor má 276 řádků; prvních 273 je beze změny). Výzkumná data na počítači správce výzkumu (balíčky dárců, karanténa a výzkumná databáze) tak zůstávají jen místně mimo Git. Na tento řádek se odvolává strážce cest výzkumného importeru (`je_ve_vyzkum_data`): bez něj výjimku pro složku nepustí. Obsah složky se nečetl.

**Souvislosti:** [Reference](../README.md) · [Vydání](../../zmeny/vydani.md) · [Instalace](../../instalace/README.md) · [Nasazení backendu](../../provoz/nasazeni-backendu.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).
