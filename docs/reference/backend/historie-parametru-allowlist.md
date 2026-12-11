# Historie nastavení: povolené klíče a datové kontrakty

[Úplná reference](historie-parametru-profilu.md) · [Technické vysvětlení](../../technika/historie-parametru-profilu.md) · [Platnost vydání](../../zmeny/vydani.md)

Současný zdrojový model má 8 původních definic, 14 mapovaných sloupců a 2 deklarativní atributy tabulky. Nevznikla nová primární funkce. Filtr K-F9-2 je zdrojová úprava backendu 1.47.0; projektová evidence uvádí nasazení této verze 25. října 2026 v 15:44 a současný zdroj 1.52.0 filtr dál obsahuje. Žádný ORM, DB, test nebo migrace nebyly při dokumentování spuštěny.

## Co se změní pro uloženou historii

Explicitní sada 36 jmen omezuje výběr klíčů při novém budoucím historickém zápisu. Neodstraňuje dřívější řádky a nepřepisuje vlastní settings blob. `nightscout_url` ani libovolné nové jméno bez výslovného přidání do sady se nově nehistorizují. Hodnota povoleného klíče může být celá vnořená struktura; filtrované jméno není potvrzení nepřítomnosti citlivého obsahu jeho hodnoty. Profilová sada 11 polí je samostatná a pohlaví/těhotenství do ní nepatří.

## Přesná sada 36 klíčů

- `glucose_unit`
- `glucose_target_low`
- `glucose_target_high`
- `alarm_hypo_enabled`
- `alarm_hypo_threshold`
- `alarm_hyper_enabled`
- `alarm_hyper_threshold`
- `alarm_rapid_rise_enabled`
- `alarm_rapid_fall_enabled`
- `alarm_snooze_minutes`
- `alert_rising_threshold`
- `alert_falling_threshold`
- `notifications_enabled`
- `post_meal_check_enabled`
- `notif_low_enabled`
- `notif_high_enabled`
- `notif_rising_enabled`
- `notif_falling_enabled`
- `notif_rapid_rise_enabled`
- `notif_rapid_fall_enabled`
- `notif_signal_loss_enabled`
- `notif_low_threshold`
- `notif_high_threshold`
- `notif_rising_threshold`
- `notif_falling_threshold`
- `notif_rapid_rise_threshold`
- `notif_rapid_fall_threshold`
- `notif_signal_loss_minutes`
- `background_monitoring_enabled`
- `night_hypo_pattern_notifications`
- `hypo_prediction_notifications`
- `hypo_risk_notifications`
- `cgm_smoothing_enabled`
- `pen_type`
- `sensor_type`
- `connection_mode`

Povolená jména mají nejvýše 32 znaků. Všechna se vejdou do `field` String 64 bez ořezu; původní `str(k)[:64]` ale zůstává v helperu. Tato mez nesanitizuje hodnoty a nepřepisuje starší delší jména.

## Tři rozdílové větve

1. Nový objekt: projde seřazené přítomné povolené klíče, vytvoří zalozeni.
2. Změněný objekt bez načtené staré hodnoty: projde jen nové přítomné povolené klíče a starou hodnotu označí jako neznámou. Neodhadne odstraněné staré klíče, které nemá k dispozici.
3. Změněný objekt se známou starou hodnotou: průnik union starých/nových jmen se sadou, porovnání serializovaných hodnot i příznaku přítomnosti. Přidání explicitního null či odstranění povoleného klíče může vytvořit řádek se sloupci NULL; příznak přítomnosti se v řádku samostatně neukládá.

## Nezměněné deklarace polí

16 položek jsou doplňkové deklarace, nikoli 16 nových funkcí. Výrazy mapped_column popisují zdrojový model, nikoli čerstvý odečet DDL.

### `UserProfileHistory.__tablename__`

**Účel:** Jméno ORM tabulky user_profile_history.

**Typ a jednotka:** str názvu tabulky; nejde o sloupec řádku.

**Zdrojový výraz a default:** Třídní hodnota user_profile_history.

**Povinnost a None:** Atribut mapování, nikoli nullable SQL sloupec.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** ORM při sestavení deklarativního mapování.

**Zápis:** Pouze třídní deklarace při importu modulu; _radek ani backfill tento atribut nezapisují.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.__table_args__`

**Účel:** Neunikátní index user_id/entity/field/changed_at.

**Typ a jednotka:** tuple s objektem Index; ne fyzikální hodnota ani sloupec řádku.

**Zdrojový výraz a default:** Jeden deklarovaný neunikátní index ix_user_profile_history_user_field_time.

**Povinnost a None:** Atribut mapování, nikoli nullable SQL sloupec.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** SQLAlchemy mapovací metadata a případné samostatné DDL zpracování; tato deklarace sama DDL neprovádí.

**Zápis:** Pouze třídní deklarace Index při importu; _radek ani backfill nemění __table_args__.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.id`

**Účel:** Identita historického řádku; není globální časové pořadí.

**Typ a jednotka:** int v SQL BigInteger; identifikátor bez fyzikální jednotky.

**Zdrojový výraz a default:** Deklarovaný autoincrement primární klíč; _radek hodnotu nepředává.

**Povinnost a None:** Primární klíč v DB není nullable; nový ORM objekt může před vygenerováním ID dosud nemít číselnou hodnotu.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** ORM identita a parametry_v_case při druhotném řazení za changed_at.

**Zápis:** DB při vložení generuje ID podle deklarovaného autoincrement; _radek ani INSERT backfill 0104 id nepředávají.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.user_id`

**Účel:** Vlastník s FK users a ON DELETE CASCADE.

**Typ a jednotka:** int v SQL Integer; identifikátor vlastníka bez fyzikální jednotky.

**Zdrojový výraz a default:** Bez sloupcového defaultu; _radek jej přebírá z argumentu user_id.

**Povinnost a None:** DB nullable=False; konstrukce Python objektu sama není provedením FK/NOT NULL kontroly.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** parametry_v_case filtruje vlastníka; ORM a vlastnický registr jej používají při výběru či výmazu.

**Zápis:** _radek přiřadí argument user_id; backfill 0104 převezme p.user_id nebo s.user_id.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.entity`

**Účel:** user_profiles nebo user_app_settings podle calleru.

**Typ a jednotka:** str v SQL String(32); nejvýše 32 znaků podle deklarace.

**Zdrojový výraz a default:** Bez sloupcového defaultu; dodává _radek nebo backfill.

**Povinnost a None:** DB nullable=False; nejedná se o Python required parametr modelu.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** parametry_v_case i intervaly_z_radku vybírají ENTITY_PROFILE; mapování a výběr rozlišují druh řádku.

**Zápis:** _radek předá ENTITY_PROFILE nebo ENTITY_APP_SETTINGS od rozdílového helperu; backfill používá stejné literály.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.field`

**Účel:** Jméno historizovaného pole; aktuální povolená jména nastavení jsou kratší než limit.

**Typ a jednotka:** str v SQL String(64); název pole, nikoli hodnota jeho jednotky.

**Zdrojový výraz a default:** Bez sloupcového defaultu.

**Povinnost a None:** DB nullable=False; délku či nepřítomnost hodnoty nevynucuje _radek vlastním validátorem.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** intervaly_z_radku testuje profilový seznam a tímto jménem klíčuje stav; ORM ukládá název.

**Zápis:** _radek převezme profilové jméno nebo str(k)[:64] z helperu nastavení; backfill má vlastní CAST/LEFT do 64 znaků.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.old_value`

**Účel:** Dříve známá JSON hodnota, nebo SQL NULL; neznalost může objasnit reason.

**Typ a jednotka:** JSONB s Optional[Any]; jednotku a význam hodnoty určuje entity/field.

**Zdrojový výraz a default:** Žádný sloupcový default; _radek předává json_hodnota(old).

**Povinnost a None:** Nullable; none_as_null=True mapuje předané Python None na SQL NULL. Samo neodliší neznalost od známé null hodnoty.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** ORM a serializace historického řádku; intervaly_z_radku old_value pro skládání profilového stavu nečte.

**Zápis:** _radek serializuje argument old; backfill 0104 v obou INSERT větvích předává SQL NULL.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.new_value`

**Účel:** Nově pozorovaná JSON hodnota; není nová kalkulace terapeutického doporučení.

**Typ a jednotka:** JSONB s Optional[Any]; obsah může být skalár nebo vnořená kolekce.

**Zdrojový výraz a default:** Žádný sloupcový default; _radek předává json_hodnota(new).

**Povinnost a None:** Nullable; none_as_null=True pro Python None. Typový či klinický souhlas hodnoty se tím nezaručuje.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** intervaly_z_radku přebírá new_value do stavu profilových polí; ORM také serializuje celý řádek.

**Zápis:** _radek serializuje argument new; backfill 0104 čte profil přes to_jsonb nebo hodnotu top-level JSON klíče.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.change_kind`

**Účel:** zalozeni/zmena/stav_pri_zavedeni podle původu.

**Typ a jednotka:** str v SQL String(24); označení změny bez fyzikální jednotky.

**Zdrojový výraz a default:** Bez sloupcového defaultu; druh dodává volající.

**Povinnost a None:** DB nullable=False; SQL enum ani CHECK povolených slov zde není deklarován.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** intervaly_z_radku rozlišuje KIND_STAV_PRI_ZAVEDENI; ORM a historie uchovávají další druhy změn.

**Zápis:** Rozdílové helpery předají _radek zalozeni nebo zmena; backfill 0104 zapisuje stav_pri_zavedeni.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.source`

**Účel:** Kontrolovaný štítek ZDROJE, jinak jine.

**Typ a jednotka:** str v SQL String(32); štítek původu bez fyzikální jednotky.

**Zdrojový výraz a default:** Bez sloupcového defaultu; _radek má pravidlo pro neznámý vstup, nikoli default sloupce.

**Povinnost a None:** DB nullable=False; seznam ZDROJE kontroluje _radek, nikoli samostatný SQL enum.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** ORM a serializace historických řádků; intervaly_z_radku zdroj při skládání intervalů nečte.

**Zápis:** _radek zachová zdroj ze ZDROJE, jinak uloží jine; backfill 0104 zapisuje migrace_0104.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.changed_by_user_id`

**Účel:** Aktér, nullable FK users se SET NULL; _radek pro actor=None použije vlastníka.

**Typ a jednotka:** Optional[int] v SQL Integer; odkaz na aktéra bez fyzikální jednotky.

**Zdrojový výraz a default:** Bez sloupcového defaultu; actor=None nahrazuje _radek vlastníkem.

**Povinnost a None:** Nullable FK users s ondelete=SET NULL; přítomnost čísla není samostatný důkaz identity jednajícího.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** ORM, FK a serializace historického řádku; čtečka intervalů toto pole nepoužívá.

**Zápis:** _radek použije actor nebo user_id; backfill 0104 zapisuje NULL, pozdější odstranění aktéra může uplatnit FK SET NULL.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.changed_at`

**Účel:** Čas detekce; _radek předává společný UTC ted, jinak deklarovaný server default.

**Typ a jednotka:** datetime v DateTime(timezone=True); časová značka, nikoli délka intervalu.

**Zdrojový výraz a default:** Deklarovaný server_default=func.now(); _radek jej obvykle překryje předaným ted.

**Povinnost a None:** DB nullable=False.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** parametry_v_case řadí podle času; intervaly_z_radku seskupuje sousední stejné časy a používá jej jako náhradní začátek běžné změny.

**Zápis:** _zachyt jednou odečte UTC ted a _radek jej předá; backfill 0104 používá now(); při jiném vynechání hodnoty je deklarován DB default.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.valid_from`

**Účel:** Při běžném _radek tentýž ted; historický backfill může mít neurčený začátek.

**Typ a jednotka:** Optional[datetime] v DateTime(timezone=True); přiřazený počátek platnosti.

**Zdrojový výraz a default:** Bez sloupcového defaultu; _radek explicitně nastaví předaný ted.

**Povinnost a None:** Nullable; u backfillu může zůstat NULL při neznámém začátku.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** intervaly_z_radku z něj bere start, u běžné změny s fallbackem changed_at.

**Zápis:** _radek nastaví ted; backfill 0104 použije created_at jen při rovnosti created_at=updated_at, jinak NULL.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.known_valid_since`

**Účel:** Doložená časová mez počátečního stavu; _radek ji explicitně nenastavuje.

**Typ a jednotka:** Optional[datetime] v DateTime(timezone=True); mez známého počátečního stavu.

**Zdrojový výraz a default:** Bez sloupcového defaultu; běžný _radek tento argument vůbec nepředává.

**Povinnost a None:** Nullable; nezadané běžné řádky nemají nově zjištěnou časovou mez.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** intervaly_z_radku čte pole u KIND_STAV_PRI_ZAVEDENI a přenáší jej do IntervalParametru.

**Zápis:** Backfill0104 zapisuje updated_at zdrojového profilu/nastavení; _radek hodnotu explicitně nenastavuje.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.reason`

**Účel:** Důvod mezery historie nebo nenačtené staré hodnoty.

**Typ a jednotka:** Optional[str] v SQL String(64); textový kód důvodu bez fyzikální jednotky.

**Zdrojový výraz a default:** Parametr reason pomocníka _radek má default None; sloupec vlastní default nemá.

**Povinnost a None:** Nullable; samotný None nepotvrzuje úplnou znalost historie.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** intervaly_z_radku čte důvod u počátečního stavu a ponechá jej ve výsledku při neurčeném start; ORM uchovává i jiné důvody.

**Zápis:** _radek převezme argument reason; rozdílové helpery při neznámém old používají DUVOD_STARA_NENACTENA. Backfill má vlastní podmínku DUVOD_PRED_0104.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

### `UserProfileHistory.backend_version`

**Účel:** Zkrácená verze zdrojového procesu; není doklad současného nasazení.

**Typ a jednotka:** Optional[str] v SQL String(20); nejvýše 20 znaků zdrojové verze.

**Zdrojový výraz a default:** Bez sloupcového defaultu; _radek volá _verze_backendu, která může vrátit None.

**Povinnost a None:** Nullable.

**Platnost:** Přesný zdrojový výraz je rozhodující; žádná nová DB či DDL kontrola nebyla spuštěna.

**Čtenáři:** ORM a historická serializace řádku; intervaly_z_radku verzi nečte.

**Zápis:** _radek předá zkrácenou zdrojovou verzi procesu; backfill 0104 tento sloupec v INSERT výslovně neuvádí.

**Životní cyklus:** Žádná změna deklarace proti přijatému starému tělu třídy; nový filtr omezuje jen budoucí výběr klíčů nastavení.

## Sekundární výrazy a role

Šest uložených výrazů jsou rekurzivní dict/list projekce `json_hodnota`, dva generátory filtru v nových/nenačtených nastaveních a dva seznamy new/dirty objektů v `_zachyt`. Nezískávají nové primární ID. Existující role `_zachyt` zůstává `orm_before_flush_listener`; registrace při importu se kontroluje přes event.contains pro konkrétní funkční objekt. Nejde o obecnou záruku libovolného importlib.reload.

## Návaznosti

`models/__init__.py` importem registruje hook. Router app-settings nastaví štítek původu, repository upsert mění či zakládá celý blob a samo flushuje; commit dělá router. Profilové API má vlastní štítek a ORM změny profilu. Čtečka `profile_history.parametry_v_case` vybírá pouze entitu profilu; filtr nastavení proto nezačne exportovat celý cluster do F9 profilu. Registr vlastnických dat zahrnuje historickou tabulku do výběru/výmazu, bez nového provedeného výmazu v tomto přezkumu.
