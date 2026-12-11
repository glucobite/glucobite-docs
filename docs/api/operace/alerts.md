# API proaktivních signálů

[API](../README.md) · [Pravidla](../../medicina/proaktivni-signaly.md) · [Předání telefonu](../../technika/proaktivni-signaly.md) · [Funkční reference](../../reference/backend/proaktivni-signaly.md)

<a id="api-bab73a3278e717b1"></a>
## GET `/api/v1/alerts/proactive`

**ID:** API-bab73a3278e717b1. Implementace get_proactive_alerts v backend/routers/alerts.py. Vlastník: serverová analytika. Registrovaná operace s get_current_user, Bearer tokenem a vlastní databázovou session; bez další administrátorské role či zde přidané brány souhlasu. Nevyžaduje query parametry, cestní ID ani tělo.

Operace počítá aktuálních šest skupin signálů pro přihlášený účet. Následně čte vlastní nedávné záznamy typů night_hypo_nudge, post_exercise_watch a weekly_recovery. Zprávy nejsou vytvářeny tímto GET. Jejich vznik řídí samostatný monitor a klient nemá touto operací možnost je potvrdit jako přečtené.

| Část odpovědi 200 | Význam a meze |
|---|---|
| active_alerts | Pole uložených událostí, sestupně podle fired_at. Týdenní typ od nyní−7dní, ostatní od nyní−24hodin, rovnosti včetně. Neexistuje horní časová mez, limit počtu ani kurzor; budoucí řádek může být vrácen. |
| recovery_status | Status, dostupnost, HRV a readiness s baseline, as_of a stale. Normal s available=False není doložené normální zdraví. |
| night_hypo_risk | Level, celé bodové score a lokalizované factors. Skóre není procentní pravděpodobnost. |
| post_exercise | Detected, kroky, baseline a případná note. Jde o heuristiku kroků, nikoli záznam sportu. |
| weekly_recovery_variability | Flag, CV v procentech, bezrozměrné HRV z a týdenní/baseline průměr HRV v ms. Chybějící výpočty null. |
| wearables_coverage | Seznam sledovaných připojených zdrojů, dostupných dat a stavu. Chybějící zdroj v seznamu není stejný jako 0% pokrytí. |
| risky_hours | Místní hodinová čísla, source default/personalized a počet nízkých CGM řádků total_lows. Nejde o počet epizod. |
| server_time | ISO UTC čas zachycený na začátku handleru, ještě před výpočty. Není časem nejnovějšího CGM ani dokončení celé odpovědi. |

Přesné významy všech vnořených polí, jednotky, round a null stavy popisuje [výpočtová kapitola](../../medicina/proaktivni-signaly.md). Strukturální kontrakt je [ProactiveAlertsResponse](../schema/ProactiveAlertsResponse.md). Pydantic modely používají pro stavové texty obyčejné string, nikoli enum zaručující jen známé hodnoty.

Každý active_alert má type, fired_at jako ISO řetězec, message a případné extra. Message se znovu přeloží podle aktuálního katalogu, nepřebírá se slepě ze starého extra.message. Accept-Language obsluhuje společný resolver cs/en s výchozí češtinou. Noční faktory jsou lokalizované, ale post_exercise.note zůstává českou kompatibilní konstantou. Extra se vrací původní a může obsahovat český uložený text i podklady skóre. Rozhraní nevymazává zprávu při změně aktuálního skóre na normal; rozhoduje stáří uložené události.

Syntetický požadavek:

```http
GET /api/v1/alerts/proactive HTTP/1.1
Host: api.example.invalid
Authorization: Bearer SYNTHETIC-NONFUNCTIONAL-TOKEN
Accept-Language: cs
```

Prázdné active_alerts a dostupnostní null jsou platné. Chyba některé výpočetní skupiny se tu nepřekládá na částečný úspěch; izolované vyvolání takové chyby v ASGI skončilo 500. Společná autentizace a middleware mají vlastní chybové stavy. Operace necommituje, nemá vlastní serverovou cache a opakování neodesílá další upozornění; může vrátit jiné signály podle nových vstupů a času.

Skuteční klienti jsou popřední ProactiveAlertsApiClient a předávací blok BackgroundCgmService. Popředí používá jen recovery s90sekundovou cache; pozadí ukládá rizikové hodiny a zobrazuje aktivní zprávy s místní deduplikací. Tyto klientské limity nemění smlouvu serveru.

Ověření: součást 93 kontrol původní služby a celého routeru. FastAPI TestClient a SQLite ověřily vlastníka, oba časové intervaly včetně rovností, budoucí řádek, řazení, opakování bez ACK, oddělení message/extra a chybovou odpověď. Skutečná autentizace, překladový resolver, telefon a PostgreSQL agregace nebyly touto sadou znovu spuštěny. Platnost vymezuje [evidence snímku](../../zmeny/vydani.md).
