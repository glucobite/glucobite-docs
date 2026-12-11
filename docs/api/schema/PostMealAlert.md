# Datový kontrakt PostMealAlert

[API](../README.md) · [Kontrakty](README.md) · [Operace pending](../operace/post_meal_alerts.md#api-5003b5e669d0d5d1) · [Pravidlo kontroly](../../technika/alerty-server.md)

Objekt odpovědi serverové kontroly po jídle. Struktura pochází z OpenAPI snímku, význam polí byl doplněn čtením aktuálního handleru a izolovanými API kontrolami. Vlastník: serverové notifikace; verzi určuje [evidence vydání](../../zmeny/vydani.md).

| Pole | Povinné | Typ | Význam |
|---|---|---|---|
| `meal_event_id` | ano | integer | ID vlastní události jídla; používá se v potvrzení seen. |
| `meal_name` | ano | string | Uložený název v okamžiku události, nikoli živý název katalogu. |
| `meal_timestamp` | ano | string date-time | Čas jídla se zónou; není časem posledního CGM ani provedení kontroly. |
| `alert_level` | ano | string | Monitor vytváří high/hypo/low. Schéma samo nemá enum omezující jiné řetězce. |
| `cgm_at_check` | ano | number | CGM při kontrole v mmol/l, uložené po zaokrouhlení na dvě desetinná místa. Handler chybějící uloženou hodnotu převádí na 0.0; nula proto nedokládá skutečné měření. |
| `linked_dose_total_u` | ne | number nebo null | Součet navázaných vlastních nesmazaných rapid dávek s prostřikem přesně False, zaokrouhlený na 0.1U. Výchozí null; bez vybraných dávek null. Není IOB. |
| `linked_dose_count` | ne | integer, default 0 | Počet vybraných řádků dávek pro předchozí součet. |

Handler v běžné odpovědi vytváří všechna uvedená pole, i obě nepovinná. Povinnost ve schématu a přítomnost pole v konkrétní odpovědi jsou odlišné vlastnosti. Při klasifikaci se používá nezaokrouhlené CGM; proto může být high doprovázeno 10.0, jestliže původní hodnota byla 10.004 při prahu 10.0. Kontrakt neposkytuje použité osobní prahy, přesný čas kontroly ani doklad doručení.
