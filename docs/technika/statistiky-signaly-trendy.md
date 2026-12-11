# Podklady upozornění, čerstvost zdrojů a trend reportů

**Výpočtové identity:** `CALC-SOURCE-FRESHNESS-API` — Čerstvost registrovaného wearable zdroje; `CALC-METRIC-TREND-API` — Čtení metrik reportových snímků.

[Technika](README.md) · [API statistiky](../api/operace/statistics.md) · [Reference funkcí](../reference/backend/statistiky-signaly-trendy.md) · [Skóre a noční vzorec](../medicina/rizikove-skore-a-nocni-vzorec.md)

**TECH-STATISTICS-SIGNALS-TRENDS.** Tyto čtyři čtecí operace sdílejí statistický router a přihlášený účet, ale mají různé účely. Skóre rizika a historický noční vzorec slouží jako podklady dalších upozornění. Čerstvost wearable zdrojů říká, zda přicházejí očekávaná data. Trend metrik čte dříve uložené reporty. Žádná z těchto odpovědí sama neprokazuje doručení oznámení ani neprovádí zápis dávky.

| GET pod `/api/v1/statistics` | Účel | Čas odpovědi |
|---|---|---|
| `/hypo-risk` | Vlastní bodové skóre CGM, IOB a Garmin vstupů. | UTC timestamp výpočtu; cgm_age_min samostatně stáří měření. |
| `/night-hypo-pattern` | Počet minulých večerů s časovou shodou dávky a nízkého bodu. | Místní timestamp výpočtu s offsetem profilu. |
| `/source-freshness` | Stáří kotev sledovaných a připojených zdrojů. | server_time a samostatné last_ts jednotlivých zdrojů. |
| `/metric-trend` | Řada metrik ze stejně dlouhých reportových snímků. | Datum každého snímku, bez nového výpočtu hodnoty. |

První tři cesty nemají parametry období. Čtvrtá přijímá metric, months a period_days. Společná autentizační závislost určuje účet, nikoli uživatelem zvolený cizí identifikátor. Chyby SQL a nechráněných závislostí se neproměňují v běžnou prázdnou odpověď. V této sadě bylo vykonáno 126 izolovaných kontrol; přístup přes skutečný HTTP server se neprováděl.

## Skóre a noční vzorec: co přebírá klient

GET hypo-risk deleguje na calculate_risk_score; totéž jádro může volat [serverový monitor](prepocty-monitory.md). Telefon se řídí svým nastavením a časovým omezením opakování. Skóre 0/low může vzniknout při absenci všech vstupů. Vedle čísla proto mají význam volitelné vstupní hodnoty a stáří CGM. Odpověď nemá samostatný příznak dostatečného pokrytí.

Noční vzorec vrací should_alert až při nejméně dvou odpovídajících dnech. Jeho jednotkou je den s alespoň jednou dvojicí, ne počet nízkých měření nebo samostatných epizod. Matematická karta uvádí [přesné filtry, prahy a příklady](../medicina/rizikove-skore-a-nocni-vzorec.md). Mobilní denní omezení a skutečné doručení jsou další části řetězce, popsané v [alarmech](../medicina/alarmy.md).

## Čerstvost začíná v registru zdrojů

Zdroje, intervaly a způsob hledání posledního času vlastní wearable_source_registry. Handler si je znovu nevypisuje. Pro každý zdroj získá informaci, zda jej uživatel má připojený a zda jej chce sledovat. Následuje toto pořadí:

1. Zdroj bez FreshnessSpec se přeskočí. Takto se chová Health Connect v této cestě.
2. Pokud is_watched vrátí false, zdroj se přeskočí ještě před čtením časové kotvy.
3. U sledovaného zdroje se načte kotva a její původ. Naivní čas se označí UTC.
4. Až potom se hodnotí is_configured. Explicitně odpojený zdroj se nevrátí ani s historií. Explicitně připojený může být vrácen bez historie. Při neznámém připojení rozhoduje existence kotvy.
5. Z časového rozdílu se určí stav a případná akce.

Chybějící ownership záznam neznamená automaticky vypnuté sledování. Sdílené is_watched považuje pouze watch přesně False za vypnutí. Nastavení „nepoužívám“ a „teď nehlídat“ tak může zabránit této konkrétní výstraze, aniž by se smazala historie. Podrobnosti vlastní [registr a priorita wearables](priorita-wearables.md).

Odpojený, ale sledovaný zdroj může mít přečtenou kotvu před svým vynecháním. Handler nemá izolovaný catch nebo savepoint pro každou kotvu; selhání jedné může ukončit celou odpověď. Není zde ani samostatná podmínka souhlasu převzatá z pacientského dohledu. Chování jiného čtenáře nelze tomuto endpointu připsat jen proto, že používá stejný registr.

## Stáří, stav a akční nápověda

Stáří je `(now − last) / 60 sekund`. Zastarání vyžaduje **přísně více** než interval_min×stale_factor. Současné nastavení registru dává Garminu 30×3=90 minut a Ouře1440×2=2880 minut, tedy 48 hodin. Přesně na mezi zdroj ještě není stale. Pole expected_interval_min obsahuje samotný interval, nikoli součin; klient z něj nesmí bez dalšího odvodit finální práh.

| Situace vráceného zdroje | state | ever | stale |
|---|---|---|---|
| Kotva existuje a mez není překročena | ok | true | false |
| Kotva existuje a mez je překročena | stale | true | true |
| Připojení existuje, kotva chybí | never_arrived | false | false |

Všechny vrácené řádky mají configured=true. Vynechání zdroje neznamená stejnou věc jako never_arrived. Last_ts je čas kotvy, anchor její původ: například skutečná data nebo vložení starších řádků. U Oury kompatibilní helper pouze deleguje na centrální definici, sám novou kotvu nevytváří.

Klasifikace proběhne před zaokrouhlením age_minutes na jedno desetinné místo. Stáří 90,001 minuty může mít ve výstupu 90,0 a přitom stale=true. Budoucí kotva vede k zápornému stáří a sama se neoznačí za stale. To je odlišné od stáří CGM v rizikovém skóre, které se omezuje nejméně na nulu.

Oura při stale nejprve dostane akci registru. Pokud sdílené needs_reconnect současně zjistí expires_at více než 6 hodin před now, handler akci přepíše na reconnect_oura. Přesně 6 hodin tuto podmínku nesplní. Jde o implementované pravidlo založené na datu expirace, nikoli přímé zjištění konkrétní příčiny poruchy u poskytovatele. Bez stale se tento hint nevrátí ani při staré expiraci. Handler token neobnovuje a sám připojení nemění.

## Trend je historie vytvořených reportů

Metric-trend nepočítá průběžně každý den nový souhrn CGM. Čte report_snapshots, které vznikají při tvorbě reportů. Řada proto může být řídká. Chybějící den se nedoplňuje nulou a chybějící metrika v existujícím snímku nevytvoří bod.

HTTP parametry: metric má výchozí tir a nejvýše 30 znaků; months výchozí 12, rozsah 1–36; period_days výchozí 14, rozsah 7–90. Názvy se ořežou a převedou na malá písmena. Neznámý název vyvolá 400 ještě před databázovým dotazem. Zadaný period_days musí přesně odpovídat období snímku;14denní a30denní výsledky se nesmíchají.

| Alias | Uložený klíč | Jednotka |
|---|---|---|
| tir, titr | tir_pct, titr_pct | % |
| tbr1, tbr2 | tbr1_pct, tbr2_pct | % |
| tar1, tar2 | tar1_pct, tar2_pct | % |
| gmi | gmi_pct | % GMI |
| cv | cv_pct | % |
| mean | mean_glucose | mmol/l |
| gri, adrr | gri, adrr | Hodnota příslušného indexu. |
| tdd | tdd | U za den podle reportového souhrnu. |
| tdd_kg | tdd_per_kg | U/kg za den podle reportového souhrnu. |
| sensor | sensor_active_pct | % odhadu aktivity senzoru. |

Přijímá se i přímý známý uložený klíč. Odpověď vrací právě tento normalizovaný klíč. Význam vzorce patří do [statistické matematické karty](../medicina/statistiky.md), nikoli do čtenáře snímků.

Dolní mez je místní datum nyní minus months×30 dní. Nejde o odečet kalendářních měsíců; změna pásma může změnit mez dne. Horní datum se neomezuje, takže syntetický budoucí snímek prošel. Řazení je vzestupné podle generated_at. Čtenář sám neprovádí deduplikaci; pravidla jedinečnosti patří k ukládání a databázi.

Každé metrics projde decrypt_json; toto ověření použilo výhradně syntetické plaintext náhrady. Chybějící nebo nepravdivá mapa se považuje za prázdnou. Přijímají se hodnoty Python int/float: True tak projde jako 1, text „70“ se přeskočí. Případné nekonečno přijme samotný odpovědní float model, jeho přímá JSON serializace je převedla na null. To je mez typové kontroly, nikoli tvrzení o výskytu v reálných snímcích. Chyba dešifrování se neskrývá jako prázdná řada.

## Metodika jednotlivého bodu a zlom řady

Metodika se určuje sdíleným reportovým helperem. Výslovný celočíselný klíč metodika má přednost; boolean se za tento klíč nepovažuje. Helper nepřipouští pouze 1 nebo 2, přijme i jiný integer, takže klient musí umět neznámou hodnotu.

Bez výslovného klíče platí pro datum snímku: před 2.10.2026 metoda 1 (procenta z počtu čtení), dne 2.10. neznámá, po tomto dni metoda 2 (procenta z času). Neznámý přechodový den odráží nemožnost z pouhého data rozlišit dobu před a po změně. Odpověď navíc uvádí zlom_metodiky=2026-10-02.

Historické snímky se při čtení nepřepočítávají. Čára mezi nimi sama není důkazem změny zdravotního stavu při shodné metodě. Klient má zachovat informaci o metodice a nemá přes zlom bez dalšího vyvozovat srovnatelný procentní trend. Aktuální [matice vydání](../zmeny/vydani.md) odděluje implementaci, nasazení a instalaci klienta.

## Ověření a úplnost routeru

126 kontrol ověřilo uvedené čtyři cesty, response modely a vybrané původní pomocníky. Registr zdrojů, jeho ownership lookup a kotvy byly explicitní náhrady; čtení uložených šifrovaných údajů se neprovádělo. SQLite v paměti nenahrazuje produkční PostgreSQL ani jeho úplné constraints. Nebyl proveden test doručení na telefon nebo odborné ověření bodových pravidel.

Celý statistics.py má nyní všech 48 inventarizovaných symbolů propojených s významovou referencí: [CGM a grafy](../reference/backend/statistiky-cgm-api.md), [jídelní statistiky](../reference/backend/statistiky-jidla-api.md), [ISF](../reference/backend/isf.md), [výživa](../reference/backend/vyziva-snimky.md) a [zdejší signály a trendy](../reference/backend/statistiky-signaly-trendy.md). Úplnost této reference neznamená dokončení celé dokumentace GlucoBite.
