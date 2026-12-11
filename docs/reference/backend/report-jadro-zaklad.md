# Reference společného jádra reportu a CONGA callbacku

[Reference](../README.md) · [Tok reportu](../../technika/report-jadro-tok.md) · [Souhrnné ukazatele](../../technika/report-souhrnne-ukazatele.md)

Společné jádro je popsáno jako úplný tok s vlastními vstupy, čtením, podmínkami a chybami. Běhový důkaz je omezen na přesně vybrané původní bloky; celé jádro nebylo spuštěno. Samostatný bezargumentový callback skládá trojici CONGA.

## Modul `backend/routers/export_report.py`

<a id="symbol-33b55bdd7b504fcb"></a>
### `_jmeno_pacienta_reportu`

**ID:** `SYMBOL-33b55bdd7b504fcb` · **Umístění:** `backend/routers/export_report.py:8003`–`8021`

```python
_jmeno_pacienta_reportu(profil, email) -> str
```

Určí jméno pacienta v hlavičce reportu (změna N6, současný kód repozitáře, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)).

**Vstupy, výsledek, účinky a meze:** `profil` je profil uživatele nebo None, `email` řetězec nebo None. Z profilu vezme `first_name` a `last_name`, každé ořízne a prázdné vynechá; zbylé části spojí mezerou, diakritiku a velikost písmen nechá. Stačí jedno z nich. Bez jména vrátí dosavadní tvar: část e-mailu před `@`, tečky nahradí mezerami a použije `.title()` (`jan.novak85@…` → `Jan Novak85`). Bez e-mailu vrátí `Pacient`. Nic neescapuje a nic nezapisuje; HTML escapování dělá renderer. Profilové API ukládá prázdné jméno jako null, takže řádek s mezerami vzniká jen mimo API.

**Souvislosti:** Jediný volající je [`_build_report_data_core`](#symbol-8b4082968ccb9e6f). Hodnota jde do `patient_name` odpovědi `/export/report-data` a do HTML zprávy pro lékaře ([vykreslení](../../technika/report-vykresleni-a-ovladani.md)), kterou lze z prohlížeče vytisknout do PDF. Náhled exportu v mobilu pole načte, ale nezobrazuje.

<a id="symbol-8b4082968ccb9e6f"></a>
### `_build_report_data_core`

**ID:** `SYMBOL-8b4082968ccb9e6f` · **Umístění:** `backend/routers/export_report.py:8025`

```python
_build_report_data_core(user, days: int, db: AsyncSession, *, request: Request | None=None, save_snapshot: bool=False, include_trend: bool=False, locale: str | None=None) -> ReportDataResponse
```

Sestaví společná strukturovaná data reportu pro navazující API a HTML cestu z profilových, senzorových, dávkových, jídelních a zdravotních dat jednoho účtu.

**Vstupy, výsledek, účinky a meze:** Async vstupy user s id/email, days, předaná AsyncSession a keyword request=None, save_snapshot=False, include_trend=False, locale=None. Autentizaci ponechává volajícímu. Čte profil, osobní pásmo/default3.9..10 mmol/L, preference/locale a reportovou zónu s bezpečnou Prahou; časové hranice tvoří uzavřené místní dny a CGM senzorové segmenty. Plní ReportDataResponse: period/time/name/cgm/insulin/quality/advanced. Jméno (`patient_name`) v současném kódu repozitáře (N6, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)) určuje [`_jmeno_pacienta_reportu`](#symbol-33b55bdd7b504fcb) z profilu; dřívější nasazený backend 1.52.0 ho vždy skládal z části e-mailu; N6 je i v backendu 1.55.1 (revize `d240ba394`, nasazen 12. 11. 2026). Výběr a úplnost vstupů jsou různé od výsledné dostupnosti sekcí. Základní CGM souhrny počítá jen při více než jednom bodu; pokrytí a počet bodů vyplní i jinak. Rozšířený blok používá více než 10CGM bodů, denní profily mají vlastní prázdné dny a dříve doložený přepis n před Wellness (FIND673). Inline TDD dělí dny se zaznamenanou TDD, quality používá 4/5faktorů a některé legacy počty nemají horní mez. Výslovné SQL a helpery mají rozdílná okna a denominátory, viz propojené karty. Vnořené callbacky jsou samostatné symboly. Synchronous CPU části se posílají přes _cpu, ale celá funkce není jeden atomický snapshot DB/času/profilu. Třikrát může při request.is_disconnected vyvolat CancelledError; requestNone kontroly vypne. Volitelné bloky mají různé catch/fallback/rollback, některé chyby jen logují bez degraded záznamu, jiné nezachycují. save_snapshotTrue explicitně volá ukládací helper a může zapsat/commitnout; výchozíFalse to nedělá. include_trendTrue přidává drahé trend/diff výpočty v rozšířené větvi. Cache a tokenová politika patří okolním obalům, tento symbol není jejich implementací. Celé původní tělo 7986..10605 přečteno, hashově svázáno s manifestem a historií. Ke změně N6 (současný kód repozitáře) bylo 31. října přečteno jen nové přiřazení jména (nyní řádky 8633–8637); zbytek těla se jen posunul (začátek 7990 → 8012 proti hranici a55; dřívější umístění 7986 pochází ze starší revize) a znovu přečten nebyl. V68 společných kontrolách se vykonaly pouze původní přesně vybrané headline/insulin/canonical/missed/quality/assistant/nutrition/profile bloky a CONGA callback s původními čistými závislostmi, RAM SQL nosiči a explicitními poskytovateli. Celé jádro, app importy/modely/DB/HTTP/cache/snapshot/trendy se tím nevydávají za spuštěné; tento symbol má významové čtení a úzký částečný runtime důkaz.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Pravidla varování kvality jsou ve vnitřní funkci `_varovani_kvality`. Pole pro mobil (`warnings`, `completeness`, `has_meal_data`) zůstávají; navíc vrací `report_meal_count_closed`, `report_completeness_pct` a `report_warnings` (jídla jen za uzavřené dny, R-2 c, 3. 11. 2026). Spánek, Oura a kroky v rozšířeném bloku končí včerejším dnem (R-2 a).

**Souvislosti:** [Tok a stav](../../technika/report-jadro-tok.md) · [Jmenovatele](../../technika/report-souhrnne-ukazatele.md) · [Asistent a výživa](../../technika/report-asistent-a-zdroje-vyzivy.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-jadro-zaklad-20261023).

<a id="symbol-ef74d5762622def9"></a>
### `_build_report_data_core.lambda#1`

**ID:** `SYMBOL-ef74d5762622def9` · **Umístění:** `backend/routers/export_report.py:8917`

```python
lambda
```

V jediném CPU callbacku zavolá CONGA pro horizonty1,2 a4hodiny nad stejnými CGM řádky a jedním předpočítaným seznamem časů.

**Vstupy, výsledek, účinky a meze:** Bezargumentový callback uzavírá cgm_rows a _conga_ts a vrací list tří výsledků _calc_conga(cgm_rows,_n,ts_list=_conga_ts) pro(1,2,4) ve stejném pořadí. Caller await _cpu rozbalí výsledky do _c1/_c2/_c4 a bere conga_value/n_pairs. Sám nefiltruje data, nepřepočítává časy, nepřerovnává výsledek a nezachycuje výjimky. Je v rozšířené větvi hlavního reportu, bez vlastního DB/IO/cache zápisu. Původní callback se vykonal s explicitním marker poskytovatelem _calc_conga: ověřeno pořadí všech tří horizontů i identita předaných řádků/časového seznamu. Vlastní již dříve přijatý CONGA algoritmus ani skutečné vykonání _cpu ve vlákně se zde znovu nepočítají. Stabilní kontext je společný CPU výpočet trojice CONGA v hlavním reportu.

**Souvislosti:** [Tok a stav](../../technika/report-jadro-tok.md) · [Jmenovatele](../../technika/report-souhrnne-ukazatele.md) · [Asistent a výživa](../../technika/report-asistent-a-zdroje-vyzivy.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-jadro-zaklad-20261023).

