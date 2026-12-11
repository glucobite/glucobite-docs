# Obnova hesla správcem a kontrola nové verze serveru: reference

[Reference](../README.md) · [Provoz: obnova hesla](../../provoz/obnova-hesla-spravcem.md) · [Technika: verze telefonu](../../technika/verze-mobilu.md) · [Dohled: Systém](../../dohled/system.md) · [Pomocník `deploy/glucobite.py`](../provoz/deploy-glucobite.md)

Stránka popisuje tři nové backendové moduly z repozitáře `c23642ff8`. Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění. Popis vznikl statickým čtením zdroje. Skript, endpoint ani dotaz na GitHub se nespouštěly; server a jeho `.env` se nečetly.

## Modul `backend/scripts/reset_heslo.py`

Samostatný skript (commit `66685f65e`, výchozí platnost upravena v `0cc18ceba`) vydá na serveru bez SMTP jednorázový kód obnovy. Využívá stávající `PasswordResetToken` a stávající `POST /api/v1/auth/reset-password`. Do databáze ukládá jen otisk kódu; kód vypíše pouze na terminál správce. Návratové kódy: 0 = vydáno, 2 = špatný vstup nebo účet neexistuje, 3 = deaktivovaný účet.

<a id="symbol-27e4b1bf164c46ec"></a>
### `ResetHeslaChyba`

**ID:** `SYMBOL-27e4b1bf164c46ec` · **Umístění:** `backend/scripts/reset_heslo.py:46`

```python
ResetHeslaChyba(Exception)
```

Očekávaný stav obnovy hesla správcem s návratovým kódem pro shell.

**Vstupy, výsledek, účinky a meze:** Vstupy: Text zprávy a celé číslo kódu. Výsledek: Výjimka s atributem kod. Postup: Podtřída Exception; __init__ uloží kód. Účinky: Žádné. Chyby a meze: Nese jen kódy 2 (špatný vstup / účet neexistuje) a 3 (deaktivovaný účet), které skript sám vyhazuje. Volající: over_platnost, vydej_kod; zachytávají ji _main_async a main. Životnost: Vzniká a zaniká v jednom běhu skriptu.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Obnova hesla správcem](../../provoz/obnova-hesla-spravcem.md), [reset hesla v API](../../api/operace/password_reset.md).

<a id="symbol-4f254e74097fcbb1"></a>
### `ResetHeslaChyba.__init__`

**ID:** `SYMBOL-4f254e74097fcbb1` · **Umístění:** `backend/scripts/reset_heslo.py:49`

```python
__init__(self, zprava: str, kod: int) -> None
```

Uloží zprávu a kód chyby.

**Vstupy, výsledek, účinky a meze:** Vstupy: zprava: str, kod: int. Výsledek: None. Postup: super().__init__(zprava); self.kod = kod. Účinky: Žádné. Chyby a meze: Neověřuje rozsah kódu. Volající: Konstrukce ResetHeslaChyba. Životnost: Bez stavu mimo instanci.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Obnova hesla správcem](../../provoz/obnova-hesla-spravcem.md), [reset hesla v API](../../api/operace/password_reset.md).

<a id="symbol-fb9eebc82df75692"></a>
### `VydanyKod`

**ID:** `SYMBOL-fb9eebc82df75692` · **Umístění:** `backend/scripts/reset_heslo.py:55`

```python
VydanyKod
```

Neměnný výsledek vydání kódu pro výpis správci.

**Vstupy, výsledek, účinky a meze:** Vstupy: user_id, email, kod (otevřený jednorázový kód), plati_do, zneplatneno_predchozich. Výsledek: Frozen dataclass. Postup: Jen datový nosič. Účinky: Žádné; komentář zdroje zakazuje kód logovat. Chyby a meze: Drží otevřený kód v paměti procesu do konce běhu. Volající: Vrací ji vydej_kod, čte text_pro_spravce a _main_async. Životnost: Existuje jen během jednoho spuštění skriptu.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Obnova hesla správcem](../../provoz/obnova-hesla-spravcem.md), [reset hesla v API](../../api/operace/password_reset.md).

<a id="symbol-b36249008edc73dc"></a>
### `_registruj_modely`

**ID:** `SYMBOL-b36249008edc73dc` · **Umístění:** `backend/scripts/reset_heslo.py:63`

```python
_registruj_modely() -> None
```

Naimportuje všechny moduly models kvůli relacím SQLAlchemy v samostatném skriptu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Balíček models. Výsledek: None. Postup: pkgutil.iter_modules nad models.__path__ a importlib.import_module každého modulu. Účinky: Import modulů modelů. Chyby a meze: Chyba importu propaguje. Volající: _main_async před prací s databází. Životnost: Jednou za běh.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Obnova hesla správcem](../../provoz/obnova-hesla-spravcem.md), [reset hesla v API](../../api/operace/password_reset.md).

<a id="symbol-fc8df37a609b5cfc"></a>
### `over_platnost`

**ID:** `SYMBOL-fc8df37a609b5cfc` · **Umístění:** `backend/scripts/reset_heslo.py:71`

```python
over_platnost(minuty: int) -> int
```

Ověří, že platnost kódu leží v povoleném rozsahu.

**Vstupy, výsledek, účinky a meze:** Vstupy: minuty: int. Výsledek: Stejné číslo, je-li 5 až 120 včetně. Postup: Porovná s PLATNOST_MIN_MIN = 5 a PLATNOST_MAX_MIN = 120. Účinky: Žádné. Chyby a meze: Mimo rozsah vyhodí ResetHeslaChyba s kódem 2. Volající: main (před připojením k DB) a vydej_kod. Životnost: Čistá funkce.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Obnova hesla správcem](../../provoz/obnova-hesla-spravcem.md), [reset hesla v API](../../api/operace/password_reset.md).

<a id="symbol-7befb9282adc076d"></a>
### `vydej_kod`

**ID:** `SYMBOL-7befb9282adc076d` · **Umístění:** `backend/scripts/reset_heslo.py:78`

```python
vydej_kod(db, email: str, platnost_minut: int = PLATNOST_VYCHOZI_MIN,
```

Vystaví jednorázový kód obnovy hesla pro účet a zapíše audit bez kódu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Asynchronní DB session, e-mail, platnost v minutách (výchozí PLATNOST_VYCHOZI_MIN = 60), volitelný čas ted. Výsledek: VydanyKod. Postup: Ověří platnost; e-mail ořízne a vyžaduje @ a nejvýš 255 znaků. Hledá User podle lower(email). Žádný účet => kód 2; více účtů lišících se velikostí písmen => kód 2; neaktivní => kód 3 bez vydání. Všechny nepoužité PasswordResetToken účtu označí used=True a spočítá je. Vygeneruje PasswordResetToken.generate_token(), uloží jen hash_token(kód) s expires_at = ted + minuty a created_at = ted. Zapíše audit auth.password_reset_admin_code (entity user, new_value: zdroj spravce_na_serveru, platnost_minut, zneplatneno_predchozich) a commitne. Účinky: Zápis do password_reset_tokens a audit_logs, commit. Chyby a meze: Chyby DB propagují; očekávané stavy jsou ResetHeslaChyba. Zneplatnění starších kódů proběhne ve stejné transakci jako vydání nového. Volající: _main_async; projektové testy. Životnost: Kód platí do plati_do a jen jednou (reset-password nastaví used=True). Nové heslo nastavuje uživatel přes POST /api/v1/auth/reset-password.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Obnova hesla správcem](../../provoz/obnova-hesla-spravcem.md), [reset hesla v API](../../api/operace/password_reset.md).

<a id="symbol-373a9dffaafb8e31"></a>
### `text_pro_spravce`

**ID:** `SYMBOL-373a9dffaafb8e31` · **Umístění:** `backend/scripts/reset_heslo.py:129`

```python
text_pro_spravce(v: VydanyKod, public_base_url: str = "") -> str
```

Sestaví text pro terminál správce, jediné místo, kde se kód objeví.

**Vstupy, výsledek, účinky a meze:** Vstupy: VydanyKod a volitelný PUBLIC_BASE_URL. Výsledek: Víceřádkový řetězec. Postup: Účet, čas platnosti v UTC, případný počet zneplatněných kódů; s PUBLIC_BASE_URL odkaz \<základ>/reset-password?token=\<kód>, vždy odkaz glucobite://reset-password?token=\<kód>; poučení o odhlášení všech zařízení a o tom, že kód není v logu ani v DB (jen otisk). Účinky: Žádné. Chyby a meze: Neověřuje tvar PUBLIC_BASE_URL; jen odstraní koncové lomítko. Volající: _main_async. Životnost: Text obsahuje tajný kód; skript ho jen vypíše na stdout.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Obnova hesla správcem](../../provoz/obnova-hesla-spravcem.md), [reset hesla v API](../../api/operace/password_reset.md).

<a id="symbol-28906552ad502f03"></a>
### `_main_async`

**ID:** `SYMBOL-28906552ad502f03` · **Umístění:** `backend/scripts/reset_heslo.py:159`

```python
_main_async(email: str, platnost_minut: int) -> int
```

Provede vydání kódu nad skutečnou databází a vypíše výsledek.

**Vstupy, výsledek, účinky a meze:** Vstupy: E-mail a platnost. Výsledek: Návratový kód 0, 2 nebo 3. Postup: Registruje modely, počká na DB (wait_for_db), otevře AsyncSessionLocal, zavolá vydej_kod; ResetHeslaChyba vypíše jako STOP a vrátí její kód. Při úspěchu zapíše log password_reset.admin_code_issued jen s user_id, maskovaným e-mailem a platností, pak vytiskne text_pro_spravce. Účinky: Zápisy vydej_kod, jeden informační log, výpis na stdout. Chyby a meze: Jiné výjimky propagují. Volající: main přes asyncio.run. Životnost: Jeden běh na jedno spuštění.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Obnova hesla správcem](../../provoz/obnova-hesla-spravcem.md), [reset hesla v API](../../api/operace/password_reset.md).

<a id="symbol-e4ac889f0ba34e2f"></a>
### `main`

**ID:** `SYMBOL-e4ac889f0ba34e2f` · **Umístění:** `backend/scripts/reset_heslo.py:180`

```python
main(argv: list[str] | None = None) -> int
```

Vstupní bod CLI reset_heslo.

**Vstupy, výsledek, účinky a meze:** Vstupy: argv: e-mail a volitelné --platnost-minut (výchozí 60). Výsledek: Návratový kód. Postup: argparse; nejdřív over_platnost (STOP a kód 2 bez DB), pak asyncio.run(_main_async). Účinky: Viz _main_async. Chyby a meze: Špatné argumenty ukončí argparse vlastním kódem. Volající: sys.exit(main()) při spuštění skriptu; obal deploy/glucobite.py reset-heslo spouští python scripts/reset_heslo.py v kontejneru glucobite. Životnost: Krátce běžící proces.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Obnova hesla správcem](../../provoz/obnova-hesla-spravcem.md), [reset hesla v API](../../api/operace/password_reset.md).

<a id="kontrola-nove-verze-serveru"></a>
## Modul `backend/services/update_check_service.py`

Kontrola nové verze serveru (commit `70cd8162e`). Nejvýš jednou za 24 h na proces čte veřejný seznam vydání GitHubu, výsledek drží jen v paměti procesu a nikdy kvůli němu nevyvolá poplach. Vypíná ji `UPDATE_CHECK_ENABLED=false`. V backendu 1.55.0 i v backendu 1.55.1 (nasazen 12. 11. 2026) je `build_info.RELEASE_TAG` prázdný. Porovnává se proto semver backendu a zveřejněný tag ve tvaru vlaku (`v2027.01.1`) dá „nelze porovnat“: dohled ukáže řádek s ikonou otazníku místo „vyšla verze X“ a telefon proužek nedostane. Zda veřejné repozitáře a vydání existují, tato dokumentace neověřovala; při 404 je stav `unavailable`. Docstring modulu od `b1fae5e01` (RUN10 B, ZK-4) jmenuje přihlášený endpoint správně jako `GET /api/v1/app/server-update` (dřív bez `/app`). Kód ani polohy funkcí se tím nezměnily. Commit `cc3e111d3` (20. 11. 2026, backend 1.56.3) přidal třetí schéma tagu: vydání sestavy `sestava-X.Y.Z` (konstanta `_SESTAVA_RE` a funkce `_rozloz`). Sestava se porovnává jen se sestavou, vlak s vlakem a semver se semverem; sestava proti prázdnému `RELEASE_TAG` dá také „nelze porovnat“.

<a id="symbol-b467ba6790567ef0"></a>
### `_repo`

**ID:** `SYMBOL-b467ba6790567ef0` · **Umístění:** `backend/services/update_check_service.py:73`

```python
_repo() -> str | None
```

Vrátí nastavené repozitář vydání, jen má-li tvar vlastník/repo.

**Vstupy, výsledek, účinky a meze:** Vstupy: settings.update_check_repo. Výsledek: Oříznutý řetězec, nebo None. Postup: Regex _REPO_RE a zákaz '..'. Účinky: Žádné. Chyby a meze: Neplatný tvar => None (refresh_now pak nastaví invalid_repo). Volající: refresh_now. Životnost: Čte aktuální Settings.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Nová verze serveru v telefonu](../../technika/verze-mobilu.md#nova-verze-serveru), [stránka Systém](../../dohled/system.md), [konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled).

<a id="symbol-21deaa1306e726d8"></a>
### `_rozloz`

**ID:** `SYMBOL-21deaa1306e726d8` · **Umístění:** `backend/services/update_check_service.py:78`

```python
_rozloz(tag: str | None) -> tuple[str, tuple[int, int, int]] | None
```

Rozloží tag vydání na schéma a trojici čísel.

**Vstupy, výsledek, účinky a meze:** Vstupy: tag: str nebo None. Výsledek: (schéma, (int, int, int)) nebo None; schéma je sestava, vlak nebo semver. Postup: Jiný typ než str => None. Po strip nejdřív regex _SESTAVA_RE ^sestava-(\d{1,4})\.(\d{1,4})\.(\d{1,6})$ => sestava. Jinak regex _TAG_RE ^v?(\d{1,4})\.(\d{1,4})\.(\d{1,6})$; trojice s prvním číslem aspoň 2000 je vlak (_je_vlak), jinak semver. Účinky: Žádné. Chyby a meze: Jiný tvar => None; tag sestavy s předponou v nebo s příponou neprojde. Volající: parse_tag, newer_available. Životnost: Čistá funkce; od backendu 1.56.3 (commit `cc3e111d3`, 20. 11. 2026).

**Dostupnost:** Je v backendu 1.56.3 (`121cc5435`, nasazen 20. 11. 2026 v 19:48) a v backendu 1.56.4 (`54018eb58`, nasazen 20. 11. 2026 ve 20:54), který ho nemění.

**Souvislosti:** [Nová verze serveru v telefonu](../../technika/verze-mobilu.md#nova-verze-serveru), [stránka Systém](../../dohled/system.md), [konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled).

<a id="symbol-b3a3db39533078dd"></a>
### `parse_tag`

**ID:** `SYMBOL-b3a3db39533078dd` · **Umístění:** `backend/services/update_check_service.py:98`

```python
parse_tag(tag: str | None) -> tuple[int, int, int] | None
```

Převede tag vydání na trojici čísel.

**Vstupy, výsledek, účinky a meze:** Vstupy: tag: str nebo None. Výsledek: (int, int, int) nebo None. Postup: Zavolá _rozloz a vrátí jen trojici; schéma zahodí. Od backendu 1.56.3 (commit `cc3e111d3`, 20. 11. 2026) proto přijme i tag sestavy sestava-X.Y.Z; dřív jen regex ^v?(\d{1,4})\.(\d{1,4})\.(\d{1,6})$ po strip. Účinky: Žádné. Chyby a meze: Jiný tvar (např. s příponou) => None. Schéma (sestava, vlak, semver) parse_tag nevrací; rozlišuje ho newer_available přes _rozloz. Volající: _fetch_latest; newer_available ji od backendu 1.56.3 nevolá, používá _rozloz. Životnost: Čistá funkce.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Nová verze serveru v telefonu](../../technika/verze-mobilu.md#nova-verze-serveru), [stránka Systém](../../dohled/system.md), [konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled).

<a id="symbol-5067c181433215a9"></a>
### `_je_vlak`

**ID:** `SYMBOL-5067c181433215a9` · **Umístění:** `backend/services/update_check_service.py:107`

```python
_je_vlak(v: tuple[int, int, int]) -> bool
```

Rozliší tag vlaku (rok.měsíc.n) od semveru.

**Vstupy, výsledek, účinky a meze:** Vstupy: Trojice čísel. Výsledek: True, je-li první číslo alespoň 2000. Postup: v[0] >= 2000. Účinky: Žádné. Chyby a meze: Heuristika podle prvního čísla. Volající: newer_available. Životnost: Čistá funkce.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Nová verze serveru v telefonu](../../technika/verze-mobilu.md#nova-verze-serveru), [stránka Systém](../../dohled/system.md), [konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled).

<a id="symbol-4786a8ebde903eb5"></a>
### `own_release`

**ID:** `SYMBOL-4786a8ebde903eb5` · **Umístění:** `backend/services/update_check_service.py:112`

```python
own_release() -> str
```

Určí, s čím se porovnává vlastní instalace.

**Vstupy, výsledek, účinky a meze:** Vstupy: build_info.RELEASE_TAG a BACKEND_VERSION. Výsledek: RELEASE_TAG po strip, prázdný => BACKEND_VERSION. Postup: RELEASE_TAG.strip() or BACKEND_VERSION. Účinky: Žádné. Chyby a meze: Při prázdném RELEASE_TAG se porovnává semver backendu. Volající: newer_available. Životnost: Hodnota je pevná pro sestavení; v 1.55.0 i v 1.55.1 (nasazen 12. 11. 2026) je RELEASE_TAG prázdný.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Nová verze serveru v telefonu](../../technika/verze-mobilu.md#nova-verze-serveru), [stránka Systém](../../dohled/system.md), [konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled).

<a id="symbol-f8ff623f671431ee"></a>
### `newer_available`

**ID:** `SYMBOL-f8ff623f671431ee` · **Umístění:** `backend/services/update_check_service.py:117`

```python
newer_available(latest: str | None, own: str | None = None) -> bool | None
```

Rozhodne, zda je zveřejněné vydání novější než vlastní.

**Vstupy, výsledek, účinky a meze:** Vstupy: latest a volitelné own (jinak own_release()). Výsledek: True, False, nebo None (nelze porovnat). Postup: Obě strany rozloží _rozloz na schéma a trojici; None, nebo různé schéma => None; jinak porovnání trojic. Od backendu 1.56.3 (commit `cc3e111d3`, 20. 11. 2026) rozlišuje tři schémata: sestava se porovnává jen se sestavou, vlak s vlakem a semver se semverem; dřív jen vlak proti semveru přes parse_tag a _je_vlak. Účinky: Žádné. Chyby a meze: Tag vlaku nebo sestavy proti prázdnému RELEASE_TAG (semver backendu) dává None, nikdy falešné True. Volající: get_state. Životnost: Čistá funkce.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Nová verze serveru v telefonu](../../technika/verze-mobilu.md#nova-verze-serveru), [stránka Systém](../../dohled/system.md), [konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled).

<a id="symbol-78c40955c5c24891"></a>
### `_fetch_latest`

**ID:** `SYMBOL-78c40955c5c24891` · **Umístění:** `backend/services/update_check_service.py:131`

```python
_fetch_latest(repo: str) -> tuple[str, str | None] | None
```

Provede jediný dotaz na veřejný seznam vydání GitHubu.

**Vstupy, výsledek, účinky a meze:** Vstupy: repo ve tvaru vlastník/repo. Výsledek: (tag, html_url nebo None), nebo None. Postup: httpx.AsyncClient s timeoutem 5 s bez přesměrování; GET `https://api.github.com/repos/<repo>/releases/latest` s hlavičkami User-Agent GlucoBite-update-check a Accept application/vnd.github+json. Jiný stav než 200, draft/prerelease, nečitelný tag => None. html_url se přijme jen s předponou `https://github.com/<repo>/`. Účinky: Odchozí HTTPS požadavek; informační log update_check.unavailable s HTTP stavem, důvodem nebo jménem typu výjimky. Chyby a meze: Nevyhazuje; každá výjimka => None. Volající: refresh_now. Životnost: Bez tokenu a bez údajů o instalaci.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Nová verze serveru v telefonu](../../technika/verze-mobilu.md#nova-verze-serveru), [stránka Systém](../../dohled/system.md), [konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled).

<a id="symbol-56e8139bca2aa73b"></a>
### `refresh_now`

**ID:** `SYMBOL-56e8139bca2aa73b` · **Umístění:** `backend/services/update_check_service.py:165`

```python
refresh_now() -> None
```

Provede kontrolu hned a uloží výsledek do paměti procesu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Konfigurace a modulový stav. Výsledek: None. Postup: Zapíše čas pokusu (_last_attempt, monotonic). Neplatné repo => status invalid_repo. Jinak _fetch_latest: None => unavailable, jinak ok s tagem a URL; checked_at = epochové sekundy (u invalid_repo se nemění). Účinky: Mění modulový _state. Chyby a meze: Chyby sítě převádí _fetch_latest na unavailable. Volající: maybe_refresh (úloha na pozadí); testy. Životnost: Stav se restartem procesu ztratí.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Nová verze serveru v telefonu](../../technika/verze-mobilu.md#nova-verze-serveru), [stránka Systém](../../dohled/system.md), [konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled).

<a id="symbol-8c69fda1bcf50a5a"></a>
### `maybe_refresh`

**ID:** `SYMBOL-8c69fda1bcf50a5a` · **Umístění:** `backend/services/update_check_service.py:182`

```python
maybe_refresh(*, i_v_testech: bool = False) -> None
```

Spustí kontrolu na pozadí, když je zapnutá a od minulého pokusu uplynulo 24 h.

**Vstupy, výsledek, účinky a meze:** Vstupy: update_check_enabled, environment, i_v_testech. Výsledek: None. Postup: Vypnuto => nic; ENVIRONMENT=test bez i_v_testech => nic; běžící úloha => nic; méně než INTERVAL (24 h) od posledního pokusu, i neúspěšného => nic; jinak create_task(refresh_now()) v běžící smyčce. Účinky: Může založit asyncio úlohu s odchozím požadavkem. Chyby a meze: Mimo event loop (RuntimeError) tiše nic. Volající: get_state(trigger=True). Životnost: Nejvýš jeden pokus za 24 h na proces.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Nová verze serveru v telefonu](../../technika/verze-mobilu.md#nova-verze-serveru), [stránka Systém](../../dohled/system.md), [konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled).

<a id="symbol-c10e6368bd9e915f"></a>
### `get_state`

**ID:** `SYMBOL-c10e6368bd9e915f` · **Umístění:** `backend/services/update_check_service.py:204`

```python
get_state(*, trigger: bool = True) -> dict[str, Any]
```

Vrátí stav kontroly pro dohled a mobil bez adres a údajů instalace.

**Vstupy, výsledek, účinky a meze:** Vstupy: trigger (výchozí True). Výsledek: Slovník enabled, status, latest_release, release_url, newer_available, checked_at. Postup: Vypnuto => enabled false, status disabled, ostatní null. Jinak volitelně maybe_refresh a vrátí uložený stav; latest_release a release_url jen při status ok, newer_available přes newer_available(). Účinky: Může spustit kontrolu na pozadí; sám na GitHub nečeká. Chyby a meze: První čtení po startu vrací status unknown, dokud úloha nedoběhne. Volající: routers.server_update.server_update a admin_dashboard_service._update_check_state. Životnost: Odráží paměť procesu.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Nová verze serveru v telefonu](../../technika/verze-mobilu.md#nova-verze-serveru), [stránka Systém](../../dohled/system.md), [konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled).

<a id="symbol-c75e399d37c4c58b"></a>
### `_reset_for_tests`

**ID:** `SYMBOL-c75e399d37c4c58b` · **Umístění:** `backend/services/update_check_service.py:228`

```python
_reset_for_tests() -> None
```

Vrátí modulový stav do výchozího tvaru.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: None. Postup: Nuluje _last_attempt, _task a _state. Účinky: Mění paměť modulu. Chyby a meze: Žádné. Volající: Testy. Životnost: Jen pro testy.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Nová verze serveru v telefonu](../../technika/verze-mobilu.md#nova-verze-serveru), [stránka Systém](../../dohled/system.md), [konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled).

## Modul `backend/routers/server_update.py`

Endpoint `GET /api/v1/app/server-update` je jen za přihlášením (`get_current_user`). Odpověď je stejná pro každého přihlášeného, tedy pro správce i ostatní uživatele domácnosti (strážní test `6dfedf4fc`). Veřejné `/api/v1/version-info` stav kontroly záměrně nevrací.

<a id="symbol-597dcdf8aea8dfed"></a>
### `ServerUpdateResponse`

**ID:** `SYMBOL-597dcdf8aea8dfed` · **Umístění:** `backend/routers/server_update.py:23`

```python
ServerUpdateResponse(BaseModel)
```

Odpověď endpointu GET /api/v1/app/server-update.

**Vstupy, výsledek, účinky a meze:** Vstupy: Pole enabled, status, latest_release, release_url, newer_available. Výsledek: Pydantic model. Postup: Deklarace polí; checked_at se do odpovědi nepřenáší. Účinky: Žádné. Chyby a meze: Žádné vlastní validace kromě typů. Volající: server_update. Životnost: Bez stavu.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Nová verze serveru v telefonu](../../technika/verze-mobilu.md#nova-verze-serveru), [stránka Systém](../../dohled/system.md), [konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled).

<a id="symbol-1673ac467670870e"></a>
### `server_update`

**ID:** `SYMBOL-1673ac467670870e` · **Umístění:** `backend/routers/server_update.py:33`

```python
server_update(_user=Depends(get_current_user)) -> ServerUpdateResponse
```

Řekne přihlášenému klientovi, zda vyšla nová verze serveru.

**Vstupy, výsledek, účinky a meze:** Vstupy: Dependency get_current_user (jen brána přihlášení). Výsledek: ServerUpdateResponse. Postup: update_check_service.get_state() a přenos pěti polí. Účinky: Může spustit kontrolu na pozadí (nejvýš 1× za 24 h). Chyby a meze: Bez platného přihlášení 401 před handlerem. Odpověď je stejná pro každého přihlášeného, správce i člena domácnosti. Volající: GET /api/v1/app/server-update (router prefix /app, zařazen pod /api/v1 v main.py); volá ho mobil po startu. Životnost: Hodnota z paměti procesu.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Nová verze serveru v telefonu](../../technika/verze-mobilu.md#nova-verze-serveru), [stránka Systém](../../dohled/system.md), [konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled).
