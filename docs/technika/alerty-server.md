# Serverové podklady oznámení po jídle a proaktivních signálů

[Technická příručka](README.md) · [Upozornění uživatele](../uzivatel/upozorneni.md) · [API kontroly po jídle](../api/operace/post_meal_alerts.md) · [Reference](../reference/backend/alerty-server.md) · [Mobilní alarmy](../medicina/alarmy.md)

Kontrola po jídle připravuje výsledek v události jídla, který si mobil může vyzvednout. Proaktivní monitor zapisuje vybrané signály do historie oznámení. Oba jsou serverovými podklady; jejich úspěšný zápis sám neznamená zobrazení nebo slyšitelnost upozornění v telefonu.

Vlastník: serverové úlohy a mobilní zobrazení oznámení. Tato kapitola pokrývá `post_meal_monitor.py`, `proactive_alerts_monitor.py` a router `post_meal_alerts.py` ve [snímku dokumentace](../zmeny/vydani.md). 91 izolovaných kontrol provedlo původní těla, skutečné SQL v paměti, aktualizace, vkládání i ASGI požadavky. Modely byly minimální testovací struktury, autentizace a odborné proaktivní signály náhrady. Není to zkouška živé DB, výpočtu všech signálů ani telefonu.

## Kontrola po jídle: kdy je událost způsobilá

**Karta pravidla CALC-POSTMEAL-SERVER-CHECK.** Úloha vybírá aktivní účty. Pro jeden účet hledá nesmazané události, které dosud mají `post_meal_notified=False` a čas jídla mezi nyní−150 minutami a nyní−90 minutami, **včetně obou hranic**. Nečeká vždy přesně dvě hodiny od jídla. Mezi dokončenými dávkami čeká 15 minut; efektivní interval zahrnuje i dobu práce.

Bez dostupné glykémie nechá příznaky beze změny. Totéž udělá, pokud nejnovější vybrané měření je více než 20 minut staré. Přesně 20 minut projde. Při dalším tiku se může pokus opakovat, ale událost mezitím může zestárnout mimo 150minutové okno a tato úloha ji už nevyhodnotí. Dlouhý výpadek tedy není automaticky doplněn zpětnou kontrolou všech jídel.

### Výběr glykémie má konkrétní omezení

Dotaz `_get_latest_cgm` filtruje pouze vlastníka, řadí `timestamp` sestupně a vezme jeden řádek. **Nefiltruje zdroj, smazání, kalibraci, kvalitu ani prioritu senzoru.** Nekontroluje horní hranici času. Budoucí měření projde následnou kontrolou stáří, protože jeho věk je záporný.

Paměťové SQL ověřilo, že novější vlastní řádek současně označený jako mock, kalibrace, smazaný a nekvalitní může určovat výsledek. To je důkaz chování dotazu na syntetických datech, nikoli zjištění takového stavu konkrétního pacienta. Nesmí se zde slibovat stejný výběr vstupu jako u statistických funkcí s [CGM kontraktem](../medicina/cgm-a-cas.md).

Všechna vybraná jídla jednoho účtu dostanou stejnou aktuálně vybranou glykémii. Nehledá se zvlášť hodnota přesně dvě hodiny po každém jídle, časově vážený průměr ani pozdější vývoj. Při shodném nejnovějším čase není určen druhý řadicí klíč.

### Rozhodnutí a zaokrouhlení

Osobní horní práh pochází z `UserProfile.post_meal_threshold`. Chybějící profil, null nebo neproveditelný převod na float používá **10 mmol/L**. Helper sám neposuzuje konečnost, rozsah ani pořadí mezí. Další omezení mohou být ve vrstvě úpravy profilu; existence tohoto fallbacku je nenahrazuje.

| Pořadí | Podmínka nad surovým číslem v mmol/L | Výsledek |
|---:|---|---|
| 1 | CGM > osobní horní práh | `high` |
| 2 | Jinak CGM < 3,9 | `hypo` |
| 3 | Jinak CGM < 4,5 | `low` |
| 4 | Ostatní | null, tedy bez alertu |

Při běžném horním prahu 10 je přesně 10 bez `high`, přesně 3,9 spadá do `low` a přesně 4,5 je bez alertu. Jde o implementovanou klasifikaci programu, nikoli individuální doporučení k léčbě. Prahy 3,9 a 4,5 v této funkci nejsou načítány z mobilního osobního nastavení nízkého alarmu.

Klasifikace nastává **před uložením zaokrouhlené hodnoty**. Syntetická hodnota 10,004 při prahu 10 vytváří `high`, ale do `post_meal_cgm_at_check` se uloží 10,00. Zobrazená zaokrouhlená rovnost proto nemusí znamenat, že bylo použito `>=`. Neplatný příliš nízký high by vzhledem k pořadí mohl překrýt nízké větve; jde o mez odolnosti helperu, nikoli o tvrzení, že takové nastavení dovoluje běžné UI.

### „Notified“ je serverově zkontrolováno

Po kontrole se uloží `post_meal_notified=True`, výsledek `high/hypo/low/null` a glykémie zaokrouhlená na dvě desetinná místa. To platí **i při běžné hodnotě bez alertu**. Takový řádek se při pozdějším růstu glykémie znovu nevyhodnotí. Jeden commit potvrdí všechny v tomto průchodu upravené události účtu.

Příznak zde označuje dokončenou serverovou kontrolu, nikoli prokázané oznámení Androidu. Upozornění čeká na klienta pouze tehdy, když je příznak true a level nenulový. Výjimka uživatelské obálky se v dávce zapíše a ostatní účty pokračují; scheduler přesto může ukázat úspěch s nulovým nebo částečným počtem jídel.

## Vyzvednutí a potvrzení mobilu

```mermaid
sequenceDiagram
    participant M as Serverový monitor
    participant D as Událost jídla
    participant A as API
    participant P as Mobil
    participant N as Android oznámení
    M->>D: notified=true, level, zaokrouhlená CGM
    P->>A: GET pending
    A->>D: vlastní nesmazané s level
    A-->>P: jídlo, čas jídla, CGM, připojené dávky
    P->>P: místní deduplikace a posouzení stáří
    P->>N: pokus o zobrazení nebo tichý starý záznam
    P->>A: POST seen, také při dedup přeskočení
    A->>D: level=null
```

[Pending API](../api/operace/post_meal_alerts.md) nemá limit stáří alertu. Po delší době bez mobilu se proto může vrátit i starý řádek. Vrací čas jídla, **nikoli čas skutečné serverové kontroly**. Mobil odvozuje opoždění vlastní konzervativní hranicí a starý záznam zobrazuje tiše; přesné pravidlo popisuje [karta alarmů](../medicina/alarmy.md).

Přečtená větev mobilního pozadí respektuje místní `post_meal_check_enabled`, vyzvedává nejvýše 20 alertů, obnoví preference a použije společnou deduplikaci podle ID jídla. Deduplikační rezervace vzniká před zobrazením. Pokus o seen nastává také při přeskočení již rezervovaného alertu; jeho síťová chyba se potlačí. Samotný ACK tedy neprokazuje, že člověk upozornění viděl nebo slyšel.

Serverové seen pouze vymaže level a ponechá původní notified i CGM. Opakované seen vlastní události je úspěšné. Nemá však podmínku „už zkontrolováno“: u dosud nezkontrolovaného vlastního řádku nastaví pouze level na null a budoucí serverový průchod zůstává možný. Přesná oprávnění a chyby jsou v [API referenci](../api/operace/post_meal_alerts.md).

## Proaktivní monitor: tři časová okna

**Karta pravidla CALC-PROACTIVE-SCHEDULE-WINDOWS.** Monitor jednou za průchod načte pásmo uživatele a zavolá `compute_proactive_signals`. Sám nepočítá odborné skóre; pouze vybírá tři výsledky a rozhoduje, zda je podle času a dřívějšího zápisu uloží. Mezi dokončenými průchody čeká hodinu. Výběr zahrnuje jen aktivní účty.

| Typ | Podmínka signálu | Časové okno a omezení opakování |
|---|---|---|
| `night_hypo_nudge` | night_hypo_risk.level je `elevated`. | Místní hodina 20 až 23 včetně, tedy i 23:59. Tentýž typ nesmí být uložen od místních 18:00 daného dne. |
| `post_exercise_watch` | post_exercise.detected je pravdivé. | Místní hodina nejméně 17. Tentýž typ nesmí být uložen od místní půlnoci. |
| `weekly_recovery` | weekly_recovery_variability.flag je pravdivé. | Bez hodinové brány. Tentýž typ nesmí být uložen od nyní UTC minus sedm dní. |

Deduplikace je dotaz stejného vlastníka, typu a `fired_at >= kotva`. Přesná rovnost blokuje nový zápis, také přesně sedm dní starý týdenní alert. Nemá horní hranici; budoucí řádek by mohl blokovat také. Výraz „edge-trigger“ v názvech zde znamená toto časové omezení zápisu, ne obecný detektor přechodu signálu z false na true.

Místní půlnoc a 18:00 se odvozují v pásmu uživatele a pak převádějí na UTC. Při změně letního času nemusejí mít stejný posun. Kontrola pro Prahu 29. března 2026 dala půlnoc 28. března 23:00 UTC a večerní kotvu 29. března 16:00 UTC; 25. října 2026 půlnoc předchozí den 22:00 UTC a večer 17:00 UTC. Týdenní okno je naproti tomu sedm 24hodinových dnů od UTC nyní, nikoli místní kalendářní týden.

## Zápis, částečný úspěch a uchování textu

Upozornění se zapisují v pořadí noční, po cvičení, týdenní. Každé má vlastní okamžitý commit. Selže-li druhý zápis, první může zůstat uložený, ač uživatelská obálka nedoběhne a nevrátí jeho počet. Celý tik se pokusí o ostatní účty a při nejméně jednom selhání nakonec vyvolá `ProactiveTickError`. Počet v běžném souhrnu proto při takové chybě nemusí odpovídat všem novým řádkům.

Typ se ořízne na 40 znaků. Text se zde ukládá do **nešifrovaného `extra.message`**, ne do title/body. Přidávají se konkrétní podklady, například score/factors, steps_today nebo glucose_cv/hrv_z. Předaný klíč message v extra by původní text přepsal; běžná uvedená volání jej nepředávají.

Roční [úklid textu oznámení](uchovani-a-uklid.md) maže pouze title/body. Tento text v extra se jím proto neodstraní. Je nutné rozlišit úklid dvou sloupců od odstranění celého obsahu oznámení. Odstranění účtu a jiná pravidla mají vlastní rozsah.

Deduplikační SELECT a INSERT nemají v těchto helperech samostatnou atomickou unikátní operaci. Scheduler zámek omezuje souběžné pravidelné ticky; přímé další volání mimo něj nelze jen z helperu považovat za chráněné proti závodu.

## Meze ověření

Kontroly pokryly časové a číselné rovnosti, stejnou hodnotu pro více jídel, nezaokrouhlené rozhodnutí, chybějící a budoucí CGM, skutečné filtry API, dávkové součty, seen, částečný commit, místní okna i dvě změny letního času. Aplikační kód se nezměnil.

Výpočetní služba má samostatnou kartu a vlastní ověření; skutečné zobrazení na zařízení a klinická validace tím doloženy nejsou. Toto ověření plánovačů samo nepotvrzuje ani jedno.

Na uložená upozornění později navazuje [zpětné vyhodnocení](zpetne-vysledky.md), které počítá shodu s budoucími CGM daty. Jde o jinou úlohu než jednorázová serverová kontrola jídla nebo vytvoření proaktivního záznamu.

Výpočet podkladů monitoru nyní rozebírá samostatná [služba proaktivních signálů](proaktivni-signaly.md) a [šest matematických karet](../medicina/proaktivni-signaly.md). Ty mají vlastní 93 kontrol; původních 91 kontrol monitoru stále používalo náhradu této služby.

[Podrobná mobilní návaznost](oznameni-po-jidle.md) rozlišuje aktuální kanály D1, texty obou cest, pořadí show/historie, neatomickou rezervaci a potvrzení seen. Společný kanál neznamená společný typ historie ani potvrzené doručení.
