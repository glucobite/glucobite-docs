# API kontroly po jídle

[API](../README.md) · [Výklad a předání telefonu](../../technika/alerty-server.md) · [Reference implementace](../../reference/backend/alerty-server.md) · [Kontrakt](../schema/PostMealAlert.md)

Tři operace zpřístupňují výsledek jednorázové serverové kontroly jídla. Vlastník: serverové notifikace. Aktuální implementace byla přezkoumána spolu s oběma monitory; celek má 91 izolovaných kontrol. API běželo přes FastAPI TestClient se syntetickou identitou a SQLite v paměti. Nejde o kontrolu skutečného přihlášení, PostgreSQL ani telefonu. Verzi určuje [evidence vydání](../../zmeny/vydani.md).

Všechny operace používají `get_current_user` a přistupují jen k řádkům tohoto účtu. Klient předává Bearer přístupový token. Router nemá další administrátorskou roli, servisní klíč ani vlastní bránu souhlasu. Společnou autentizaci vysvětluje [API rozcestník](../README.md). Níže uvedené chyby handleru nejsou úplným seznamem chyb autentizace a společných middleware. Žádná operace nečte tělo požadavku ani zde nezavádí vlastní cache.

<a id="api-5003b5e669d0d5d1"></a>
## GET `/api/v1/post-meal-alerts/pending`

**ID:** `API-5003b5e669d0d5d1`. Implementace `get_pending` v `backend/routers/post_meal_alerts.py`.

Vrací čekající nenulové výsledky kontroly, které klient dosud nevyřadil potvrzením `seen`. Mobilní služba pozadí používá limit 20 a po zpracování jednotlivého záznamu potvrzení odesílá. Samotné načtení frontu nemění.

| Vstup | Pravidlo |
|---|---|
| `limit` v query | Celé číslo 1–100 včetně; výchozí 20. Neplatný text i překročení mezí vede k 422. |

Výběr vyžaduje vlastníka, `deleted_at IS NULL`, `post_meal_notified=True` a nenulový `post_meal_alert_level`. Řadí podle času jídla sestupně. Nemá časovou expiraci ani kurzor; může vrátit i deset dní starý nepotvrzený řádek. Stejný čas nemá druhotný klíč řazení. Další požadavek bez potvrzení znovu vrátí stejné nejnovější položky.

Odpověď 200 je pole [PostMealAlert](../schema/PostMealAlert.md), také prázdné `[]`. Glykémie má jednotku mmol/l, čas je čas **jídla**, nikoli měření či provedení kontroly. Hodnota chybějícího uloženého CGM se zde převádí na `0.0`; API tak v tomto poli nerozlišuje chybějící údaj od skutečné nuly. Klient nemá nulu vydávat za doložené měření.

Součet navázaných dávek vybírá pouze vlastní `rapid` dávky, `is_deleted=False` a `is_prime IS FALSE`. NULL u prostřiku se nepřijímá. Sčítá množství v jednotkách inzulinu a výsledek zaokrouhlí na jedno desetinné místo; počet je počet vybraných řádků. Nejde o současný IOB. Bez dávek je součet `null` a počet 0. Výběr má vazbu přes ID jídla, ne přes časovou blízkost.

Syntetický požadavek: `GET https://api.example.invalid/api/v1/post-meal-alerts/pending?limit=20` s hlavičkou `Authorization: Bearer SYNTHETIC-NONFUNCTIONAL-TOKEN`.

```json
[
  {
    "meal_event_id": 101,
    "meal_name": "Syntetický oběd",
    "meal_timestamp": "2026-10-12T10:00:00Z",
    "alert_level": "high",
    "cgm_at_check": 10.0,
    "linked_dose_total_u": 3.4,
    "linked_dose_count": 2
  }
]
```

Příklad `high` při zobrazené hodnotě 10,0 může vzniknout klasifikací nezaokrouhleného 10,004 před uložením. Nelze zpětně rekonstruovat rozhodnutí porovnáním už zaokrouhlené odpovědi s prahem. Operace pouze čte; opakování nevytváří další alarm. Souběžné `seen` může změnit další výsledek.

<a id="api-c0fa5bdbde9067b8"></a>
## POST `/api/v1/post-meal-alerts/{meal_event_id}/seen`

**ID:** `API-c0fa5bdbde9067b8`. Implementace `mark_seen` ve stejném routeru.

Vymaže `post_meal_alert_level` vlastního jídla a změnu potvrdí samostatným commitem. Ostatní pole včetně `post_meal_notified` a uloženého CGM ponechá beze změny. Úspěch je 204 bez těla, nikoli JSON potvrzení.

| Vstup nebo stav | Výsledek |
|---|---|
| ID v cestě | Celé číslo; handler nemá vlastní kladnou mez. Nečíselný vstup 422. |
| Cizí či neexistující ID | 404 s `detail: meal_event_not_found`. |
| Vlastní dříve potvrzené ID | Znovu 204; opakování vymaže již prázdné pole. |
| Vlastní smazané jídlo | Také 204; dotaz smazání nefiltruje. |
| Vlastní dosud nezkontrolované jídlo | Také 204; původní `post_meal_notified=False` zůstane False. Pozdější monitor jej může zkontrolovat. |

Operace nezaznamenává čas přečtení, neověřuje zobrazení Androidem a nevyžaduje předchozí načtení pending. U obvykle zkontrolovaného jídla zůstává příznak True; právě ten brání novému serverovému hodnocení. Není správné tvrdit, že handler vždy příznak True nastavuje.

Syntetický požadavek `POST https://api.example.invalid/api/v1/post-meal-alerts/101/seen` používá stejnou hlavičku, bez těla. Opakování je z hlediska výsledného vymazaného pole idempotentní. Router nepřidává zámek mezi monitorem a předčasným potvrzením; konkrétní souběžný pořádek nebyl v paměťové sadě testován. Chyba commitu se nepromění v úspěšné 204.

<a id="api-7db6885ed64a576a"></a>
## GET `/api/v1/post-meal-alerts/status`

**ID:** `API-7db6885ed64a576a`. Implementace `debug_status`.

Diagnostický přehled vlastních nesmazaných jídel od `now - hours`. Název debug nezavádí zvláštní roli; stačí běžný přihlášený účet. Mobilní předávací průchod používá pending, nikoli tuto operaci.

`hours` je celé číslo 1–72 včetně, výchozí 12; neplatný vstup vrací 422. Dolní hranice je včetně, horní hranice proti budoucnosti není stanovena. Řazení je sestupné podle času jídla a limit pevně 50. Není kurzor ani údaj, kolik dalších položek bylo vynecháno. Vrací i dosud nezkontrolovaná jídla a normální výsledky s nulovým alert levelem.

Odpověď 200 je pole objektů; každý obsahuje `meal_event_id`, `meal_name`, `timestamp` jako ISO čas jídla, `notified`, `alert_level` a `cgm_at_check`. Poslední dvě pole mohou být `null`; na rozdíl od pending zde chybějící CGM zůstává chybějící. Hodnota `notified=True` znamená provedenou kontrolu, nikoli doručenou zprávu. Prázdné pole je platný výsledek, nezpůsobuje zápis.

```json
[{"meal_event_id": 102, "meal_name": "Syntetická svačina", "timestamp": "2026-10-12T14:00:00+00:00", "notified": false, "alert_level": null, "cgm_at_check": null}]
```

V ověření byly zahrnuty hranice limitů, výběr vlastníka, stará pending položka, filtrování a součet dávek, potvrzení smazaného/nezkontrolovaného jídla, opakování potvrzení i diagnostický limit 50. Omezení serverového výběru CGM a navazující místní deduplikaci vysvětluje [technická kapitola](../../technika/alerty-server.md).
