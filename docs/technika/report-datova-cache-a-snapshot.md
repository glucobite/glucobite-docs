# Sdílená data reportu, obnovení kontextu a uložení snímku

[Životní cyklus](reporty.md) · [Společné jádro](report-jadro-tok.md) · [Disková cache a revize](report-cache.md) · [Porovnání snímků](report-snimky.md) · [Reference](../reference/backend/report-cache-snapshot.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-cache-snapshot-20261023)

Náhled v telefonu a HTML zpráva mohou použít stejnou základní datovou část. Sdílená cache zkracuje opakovanou práci, ale nepředává oprávnění k účtu nebo tokenu. Uložený denní snímek metrik je jiný objekt: slouží k porovnání zpráv a obsahuje jen výběr dostupných čísel. Není zálohou původních dat ani kopií HTML.

## Co musí obálka zachovat

`_core_cache_dump` vytvoří kompaktní JSON obálku verze 1. Uvnitř jsou data ReportDataResponse a kontext, s nímž vznikla: časová zóna, jazyk, primární CGM zdroj a senzorové segmenty. Každý segment uchovává začátek a konec v ISO formátu nebo None, zdroj, počet bodů a očekávanou denní kadenci. Zóna určuje denní hranice a segmenty zajišťují stejný výběr senzorových dat v navazujících výpočtech.

Samotný tento dump nešifruje a nepíše soubor. [Samostatná disková vrstva](report-cache.md) má šifrování, limity velikosti, expiraci a úklid. Obálka neobsahuje plný token ani hotové oprávnění konkrétního příjemce.

Obnova je záměrně rozdělena:

1. `_core_cache_parse` čistě načte JSON a ověří ReportDataResponse. Jiná verze vrátí None. Chybný JSON, chybějící data nebo neplatný datový objekt mohou vyvolat výjimku.
2. `_core_cache_apply_context` u volající korutiny nastaví zónu, jazyk, primární zdroj a rekonstruované segmenty.

Čisté parsování smí běžet ve vlákně. Nastavení contextvars ve vlákně by se samo nevrátilo čekající korutině; proto caller provede apply až po await. Synchronní `_core_cache_load` spojuje oba kroky a vrací DTO. Při jiné verzi neaplikuje žádný kontext. Chybný segment však může přerušit apply až po změně dřívějších polí; samotný setter nemá atomický návrat předchozího stavu.

## Od prvního čtení k jednomu výpočtu

`build_report_data_cached` nejprve normalizuje vynechané zdroje a rozhodne jazyk. Pak si od vrstvy report_html vyžádá revizi, klíč časového okna a klíč druhu data. Jazyk je vyřešen před klíčem, aby různé cesty se stejným výsledným jazykem mohly použít stejný artefakt. Vynechané zdroje se předají také do klíče a do builderu.

Při platném prvním čtení se data rozparsují v CPU části, kontext se obnoví u volajícího a výsledek se hned vrátí. Při chybě tohoto úvodního bloku se cache_key zruší a použije přímý builder. Nepoužitelná verze obálky je běžný miss; sama nemusí zrušit celý klíč.

Pro platný klíč bez výsledku se použije asyncio.Lock z procesové mapy. Po získání zámku proběhne **druhé čtení**: mezitím mohl výsledek vytvořit jiný čekatel. Teprve pokud stále není použitelný, vznikne základní výpočet. Dva souběžné požadavky na stejný klíč tak v ověřené paměťové zkoušce provedly jeden builder a jeden zápis. Dva různé klíče se tímto zámkem navzájem neblokují. Je to záruka konkrétního mechanismu uvnitř jednoho procesu; ne distribuovaný zámek mezi více serverovými procesy.

Builder dostane save_snapshot=False a include_trend=False. Základní datová cache tím nepřebírá denní ukládání a dlouhodobé trendy. Chyba samotného builderu se propaguje; nepředstavuje ji automaticky úspěšné prázdné DTO. Naproti tomu chyba následného zápisu cache ponechá vypočtený report návratovým výsledkem.

Před zápisem se `_ucet_existuje` dotáže na přítomnost řádku User. None znamená účet nenalezen, takže se cache nezapisuje. Helper zvlášť zachytává AttributeError a kompatibilně vrací True. Jiné chyby sám nezachytí; v této cestě je zachytí až okolní cache write try a výpočet se vrátí bez zápisu. Nejde o nové přihlášení ani uzamčení uživatele po dobu zápisu. Čas mezi touto kontrolou a uložením není atomická transakce výmazu účtu a souborové cache.

Při více než 256 položkách mapy se po úspěšné miss cestě odstraní ostatní nezamčené klíče. Okamžitý návrat z cache HIT tuto část neprojde. Tento úklid není TTL souboru; procesová mapa a diskový obsah jsou dvě vrstvy. Přesné možnosti agregované revize včetně jejího časového horizontu a doložené meze změnového otisku popisuje [cache reportu](report-cache.md). Komentář, že každá změna nutně způsobí miss, není obecnou zárukou všech časových a souběžných stavů.

## Co interní HTML cesta přidává vždy

`get_report_data_internal` vyhledá uživatele podle id a načte společná základní data přes cache. Nemá vlastní autentizaci; tu musí zajistit nadřazená oprávněná cesta. Request=None znamená, že sama nepoužívá kooperativní kontroly odpojení klienta společného jádra.

Z hotového DTO převezme hranice období, spočítá 12měsíční trend a porovnání předchozího období. Pro srovnání předá osobní cíle uložené v advanced.user_profile; při jejich absenci standardní 3,9..10,0. Tyto výsledky vkládá do advanced vráceného objektu. Potom se pokusí uložit denní snímek i při cache HIT.

Chyba trendu nebo předchozího porovnání zde nemá vlastní catch a může ukončit funkci před snímkem. Selhání ukládání snímku se zachytí, zapíše do quality.degraded_sections a provede se pokus o rollback; neúspěšný rollback se loguje. Hotová data se po tomto zachyceném selhání mohou vrátit. Nelze tyto odlišné situace shrnout pravidlem, že jakákoli chyba připojené historie vždy ponechá celý report použitelný.

## CALC-REPORT-SNAPSHOT-PAYLOAD — co se může uložit

`snapshot_metrics_payload` přebírá hotová čísla, znovu nepočítá CGM ani dávky. Vytvoří nový slovník s následujícími kandidáty:

| Skupina | Pole a jednotky |
|---|---|
| Pásma | Osobní tir_pct, standardní tir_std_pct, titr_pct, tbr1_pct, tbr2_pct, tar1_pct, tar2_pct v % času |
| Osobní cíl | target_low a target_high v mmol/L |
| Glykemické souhrny | gmi_pct v %, cv_pct v %, mean_glucose v mmol/L, gri a adrr v bodech indexu |
| Inzulin | tdd v U/den se záznamem, tdd_per_kg v U/kg/den |
| Pokrytí a metodika | sensor_active_pct v %, metodika=2 |

Hodnoty None se vynechají. Chybějící standardní TIR nebo mez cíle se nedoplňují osobním číslem ani nulou. ADRR 0 je v této cestě sentinel nespočteného výsledku a také se vynechá. TDD se uloží jen kladná, aby chybějící dávková data nevypadala jako skutečný pokles na 0. Ostatní známé nuly, například TBR 0%, se zachovají.

U GMI se navíc použije původní gs.gmi_stav(days_with_data). Při méně než 10 dnech s potřebným pokrytím se klíč gmi_pct vynechá. Při 10 dnech se zachová; neznámý počet None ponechává kompatibilní chování bez tohoto vyřazení. Nejde o doplnění chybějící informace nulou ani o novou klinickou validaci prahu. Přesnou dostupnost GMI a míru důkazu popisuje [stávající karta](../medicina/statistiky.md).

Například osobní TIR 75%, standardní 88%, cíle 4..9 mmol/L, TDD 40U a ADRR 0 vytvoří pole s oběma TIR a cíli, TDD 40 a bez adrr. Při 9 pokrytých dnech se vynechá také GMI, i kdyby základní DTO mělo nenulové gmi_percent. Renderer pak chybějící číslo zpracovává podle [pravidel historických snímků](report-snimky.md).

## Kdy a pod jakým klíčem se snímek zapíše

`_save_report_snapshot` skončí bez šifrování a zápisu při méně než dvou CGM čteních. Od dvou bodů vytvoří výběr metrik, předá jej encrypt_json a použije dnešní datum v reportové zóně. Jedinečnost je trojice účet / místní den sestavení / délka období. PostgreSQL ON CONFLICT nahradí metrics již existujícího řádku a následuje commit. Změna jazyka nebo vynechání zdrojů nejsou dalšími položkami tohoto unikátního klíče.

Dva reporty téhož účtu se stejnou délkou vytvořené ve stejném místním dni proto nepředstavují dva samostatné historické snímky. Pozdější zápis může původní metriky nahradit. Klíč popisuje den sestavení, nikoli poslední den uzavřeného analytického okna. Není zde minimální celkové pokrytí pro všechny ukládané metriky; dvě CGM čtení a zvláštní brána GMI jsou různé podmínky.

Samotný save helper vlastní catch ani rollback nemá. Ty musí zajistit jeho volající. Základní core jej spouští jen při explicitním save_snapshot=True; běžný interní obal řeší snímek samostatně po načtení dat a připojení trendů. Commit je skutečný vedlejší účinek aplikace, ale při dokumentační zkoušce byl pouze paměťovým čítačem nad syntetickým SQL příkazem.

## Co dokládá ověření

Prošlo 58 společných kontrol původních devíti definic. Byly provedeny Pydantic serializace/validace, původní contextvar settery, skutečné asyncio.to_thread a procesové zámky v syntetickém souběhu. SQL pro čtení a UPSERT se kompilovalo pro PostgreSQL; odpovědi a execute/commit/rollback byly výslovné paměťové náhrady. Šifrování mělo marker místo skutečného klíče. Dlouhé trendy, jádro, revize a disková cache byly v této zkoušce delegované cíle, jejichž dřívější důkazy se nepřičítají znovu.

Tento důkaz neprokazuje běh na skutečném účtu, aktuální obsah produkční cache, chování více procesů nebo klinickou vhodnost historického srovnání. [Přesný rozsah a výsledky](../vyvoj/overeni-dokumentace.md#overeni-report-cache-snapshot-20261023).


[Připojené historické výpočty](report-historicka-obdobi.md) mají nyní samostatný důkaz původních kalendářních oken, měsíčního producenta a předchozího období. Vrácená předchozí čísla jsou vstupy pro pozdější odečtení, nikoli hotové delty.
