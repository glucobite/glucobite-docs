# Proaktivní signály od serveru k telefonu

[Technická příručka](README.md) · [Pravidla výpočtu](../medicina/proaktivni-signaly.md) · [API](../api/operace/alerts.md) · [Serverový monitor](alerty-server.md) · [Reference](../reference/backend/proaktivni-signaly.md)

Služba `proactive_alerts_service` pouze čte a počítá šest skupin údajů. `GET /api/v1/alerts/proactive` je počítá na vyžádání a přidá nedávné záznamy monitoru. Hodinový monitor naproti tomu podle časových oken vytváří řádky notification_log. Tyto tři odpovědnosti je nutné odlišit: aktuální skóre, uložená událost a zobrazená zpráva nejsou stejná věc.

Vlastník: serverová analytika a mobilní upozornění. Serverový modul a router mají 31 významových karet a 93 izolovaných kontrol. Mobilní místa použití byla pro tuto kapitolu přečtena staticky; sada neprokazuje zobrazení na konkrétním zařízení. [Evidence vydání](../zmeny/vydani.md) vymezuje platnost.

## Volání a selhání

Agregátor nejprve vyřeší pásmo účtu, není-li předáno. Poté postupně volá recovery, noční skóre, aktivitu, týdenní souběh, pokrytí a rizikové hodiny. Recovery předá nočnímu skóre, aby je znovu nepočítalo. Všechny funkce mají stejné user_id a pásmo. Uvnitř dílčích funkcí se některé denní řady načtou opakovaně; nejde o jediný atomický snímek všech vstupů.

Agregátor nemá samostatné zachytávání chyb jednotlivých skupin. Selhání jedné může ukončit celou odpověď, i když jiné části šlo spočítat. API to samo nepřekládá na částečnou odpověď s null. Při izolovaném ASGI ověření vedla vyvolaná chyba signálu k HTTP 500. Naopak platné dostupnostní stavy jako recovery available=False zůstávají normální odpovědí 200.

```mermaid
flowchart LR
    D[CGM, dávky, denní wearables] --> S[Služba šesti signálů]
    S --> A[API: aktuální signály]
    S --> M[Hodinový monitor]
    M --> N[Uložené proaktivní záznamy]
    N --> A
    A --> F[Popředí: recovery banner]
    A --> B[Pozadí: zprávy a cache hodin]
    B --> H[Další časné upozornění při klesání]
```

Ověřená [matematická karta](../medicina/proaktivni-signaly.md) rozlišuje local-date okna, UTC klouzavé intervaly, TDD a bodové CGM agregace. Jejich směšování nelze skrýt společným titulkem dnešní stav.

## Popředí: informace v kalkulačce

`ProactiveAlertsApiClient` používá autentizované Dio. Metoda getRecoveryStatus načítá celý endpoint a z něj pouze recovery_status. `AsyncTtlCache` má klíč proactive:recovery, TTL90sekund a společné zpracování souběžných požadavků. Receive timeout je 6sekund. Z těchto hodnot nelze bez posouzení všech dalších síťových timeoutů odvozovat absolutní šestisekundovou dobu celého požadavku.

RecoveryStatus převádí číselná pole a má výchozí status normal, available=False. Jeho isLow vyžaduje dostupnost i low. Tato mobilní třída nepřebírá as_of/stale, takže samotný banner uživateli den podkladů neukáže. Cubit chybu načítání zachytí a ponechá recoveryLow=False. Volání je awaitované; ačkoli příznak nemění již vypočtenou dávku, nelze z komentáře non-blocking dovozovat nulový vliv načítání na dokončení této větve UI.

V `meal_insight_card` se banner zobrazí jen při recoveryLow a pokud jej uživatel nezavřel. Tlačítko zavření mění prezentační stav, nikoli dávku nebo HRV historii. Používá aktuální lokalizovaný text recoveryLowBanner; staré komentáře v cubitu s radou k opatrnější korekci nepopisují současné znění widgetu. Odborný význam je v [kartě regenerace](../medicina/proaktivni-signaly.md).

## Pozadí: proaktivní zprávy a kontinuita zdrojů

V předávacím bloku služby pozadí platí master nastavení proactive_alerts_enabled, výchozí True. Blok dělá pokus nejdříve 30 minut od posledního uloženého času pokusu. Tento čas zapíše **před** HTTP GET; selhání požadavku tedy nezpůsobí okamžitý další pokus při nejbližším CGM cyklu. Požadavek má timeout 10 sekund, používá Bearer token a v tomto volání nepřidává Accept-Language. Společný serverový výchozí jazyk je čeština.

Po odpovědi 200 uloží risky_hours jako čárkami oddělený seznam. Aktivní alerty deduplikuje klíčem type|fired_at v nastavení telefonu. Po zavolání zobrazení přidá klíč a seznam později ořízne na posledních 50. Pro tyto položky neposílá nový /notifications/log, protože serverový záznam již existuje. Nemá zde endpoint seen; původní řádek zůstává aktivní až do uplynutí API okna. Selhání zápisu seznamu či přerušení cyklu po pokusu o zobrazení může ovlivnit další opakování. Samotný návrat lokálního volání není důkazem, že člověk zprávu přečetl.

Jemné zprávy používají kanál proactive_gentle a ID odvozené z typu. Pro pokrytí hodinek klient vyžaduje needs_attention=True, respektuje místní záměr zdroj nehlídat a zavádí cooldown 24 hodin na zdroj. Hlášku „data chybí“ předává přes kanál informací o zdrojích s fallbackem na proactive_gentle. Potom ukládá čas a asynchronně loguje wearable_coverage_gap. Nejde o záruku automatické opravy integrace.

## Cache rizikových hodin a dodatečné upozornění

BG kontrola glykémie čte poslední uložený seznam hodin. V této větvi neověřuje stáří cache. Neúspěšné nové načtení samo seznam nevymaže; konkrétní chování při změně účtu patří do samostatně kontrolovaného úklidu účtu.

Další upozornění vyžaduje zapnutý master, známý trend **menší než−0,02 mmol/l/min**, místní hodinu zařízení v seznamu a glykémii v intervalu **(fallingThreshold, fallingThreshold+1,5]**. K tomu musí uplynout nejméně 30 minut od posledního F5 upozornění. Výchozí práh klesání má vlastní [alarmovou kartu](../medicina/alarmy.md). ID je 33, kanál proactive_hypo_window. Po pokusu o zobrazení se zapíše čas a loguje f5_risky_hour.

Tato větev nemění prahy běžných alarmů ani návrh dávky; přidává však další konkrétní upozornění. Proto nelze službu popsat tak, že její výstupy nemají žádnou vazbu na glykemické notifikace. Server určuje hodiny v pásmu profilu, mobil je porovnává s aktuálním pásmem zařízení. Shoda závisí na synchronizaci pásma a aktuálnosti seznamu, není vlastností samotného čísla hodiny.

## Uložený text a jazyk

API regeneruje message podle aktuálního překladového katalogu a jazyka požadavku. Původní český text v extra.message přitom vrací jako součást původního JSON. Jeden objekt tak může mít anglické message a české extra.message. Post-exercise note je česká konstanta i v anglické odpovědi; noční factors jazyk respektují. Tyto rozdíly jsou konkrétní vlastností současné kompatibility, nikoli tvrzením úplné lokalizace.

Obě serverové cesty jsou oddělené od skutečného doručení. Monitor dodává záznam, API jej zpřístupňuje a mobil teprve zkouší zobrazit. Pro zobrazení jsou dále podstatná oprávnění, běh služby, nastavení kanálu a omezení systému Android uvedená v [uživatelských upozorněních](../uzivatel/upozorneni.md).

Popřední klient a AsyncTtlCache mají také [samostatné ověření 48 kontrol v Dartu](mobilni-cache.md). Odděluje sdílení během TTL, chybnou odpověď, změnu generace a doběhnutí původního čekatele. Fyzický průchod BG nebo UI tím ověřen není.

Společné is_configured/is_watched, připojení a denní modely jsou nyní rozebrány v [registru wearables](registr-wearables.md). Přítomnost tokenu zde není totožná s úspěšnou autorizací sběru; pro Oura detekce nečte is_active a pro oba tokeny nezkoumá expiraci.
