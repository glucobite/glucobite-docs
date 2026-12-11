# API — interní čtení Modelu A

[API rozcestník](../README.md) · [Technický tok](../../technika/model-a.md) · [Výpočet a jeho meze](../../medicina/model-a.md) · [Reference symbolů](../../reference/backend/model-a.md)

Vlastník: backend a dohled. Platnost: [snímek V1](../../zmeny/vydani.md). Celý handler byl významově přečten; skutečný HTTP/DB průchod v dokumentačním běhu neproběhl. Následující smlouva vychází z registrace i těla funkce, nikoli pouze z exportu OpenAPI.

<a id="api-471e4549c5f3d7b1"></a>

## GET `/api/model-shadow/recent`

ID: `API-471e4549c5f3d7b1`. Implementace: `backend/routers/model_shadow.py::recent_shadow`. Vrací jednotlivé interní shadow záznamy konfigurovaného účtu a jejich souhrn. Slouží provozní kontrole, není mobilní predikční funkcí ani automatickým lékařským reportem. Prefix `/api/v1` se zde nepoužívá.

### Přístup a parametry

| Pole | Typ a povinnost | Význam |
|---|---|---|
| `X-API-Key` | Hlavička string; pro úspěch nezbytná | Musí být neprázdný serverový `STATUS_API_KEY` i předaná hodnota, porovnání `secrets.compare_digest`. OpenAPI technicky uvádí nepovinnou hlavičku, protože její chybění převádí handler na 401. |
| `days` | Query integer, nepovinný, default 7, včetně 1–90 | Klouzavý interval od aktuálního UTC času minus tento počet dnů. Není to počet posledních uzavřených místních kalendářních dnů. |

Tělo požadavku se nepoužívá. Uživatelský JWT nebo role správce z jiného endpointu servisní klíč nenahrazuje. Vlastník cílového účtu není volitelný parametr; tělo nyní používá MODEL_SHADOW_USER_ID přes shadow_user_id(), default None. Po platném klíči při None vrátí 200 s rows=[], nulovými počty, dostupností/MAE null a summary.reason=shadow_user_not_configured ještě před vlastní DB session. To je konfigurace bez cíle, nikoli důkaz absence uložených dat. Doslovný popis dekorátoru nadále zmiňuje user_id=1; jde o neaktualizovanou anotaci, ne o současnou výchozí hodnotu. [Konfigurace cíle](../../instalace/konfigurace-backendu.md#cfg-be-model-shadow-user-id).

### Odpověď 200

Obálka obsahuje `summary` a `rows`. Řádky jsou sestupně podle `decision_at`, nejvýše 5 000. Neexistuje stránkovací cursor, offset ani celkový počet před omezením. Souhrn se počítá ze stejného omezeného výběru, takže při hustých datech nemusí zahrnovat celé požadované období.

| Pole `summary` | Typ / jednotka | Význam |
|---|---|---|
| `count` | integer | Počet vrácených řádků, 0–5 000. |
| `ok_count` | integer | Přesný stav `ok`. |
| `unavailable_count` | integer | `count − ok_count`, tedy i případný jiný neznámý stav. |
| `availability_pct` | number nebo null, % | `100 × ok_count / count`, round na 2 desetinná místa; bez řádků null. Nejde o způsobilý jmenovatel automatického zastavení modelu. |
| `paired_count` | integer | Řádky `ok`, kde jsou současně predikce i `actual_cgm`. |
| `mean_abs_error_mmol` | number nebo null, mmol/l | Průměr absolutních rozdílů na právě těchto párech, round na 3 místa; bez párů null. |
| `days` | integer | Převzatý požadavek, nikoli prokázaná délka pokrytí daty. |
| `reason` | string; pouze nenastavená větev | shadow_user_not_configured při chybějícím cíli. Konfigurovaný prázdný výběr tuto větev sám neznamená. |

| Pole každého `rows` | Typ / význam |
|---|---|
| `decision_at`, `target_at` | ISO string datumu s časem z uloženého řádku; rozhodnutí a cílový čas. Handler jejich rozdíl nepřepočítává. |
| `sensor_source` | String zdroje spouštěcího měření; nemusí být zdrojem skutečné kotvy. Kotvová pole tento endpoint nevrací. |
| `status`, `reason` | Stav a důvod uloženého výsledku; důvod může obsahovat doplněné tagy z vyhodnocování reality. |
| `predicted_value` | Number nebo null v mmol/l; číslo modelu, nikoli zaznamenané měření. |
| `interval_low`, `interval_high` | Number nebo null v mmol/l; uložené meze nominálního intervalu. |
| `actual_cgm` | Number nebo null v mmol/l; později vybrané skutečné CGM podle uložené kotvy. |
| `actual_filled_at` | ISO string nebo null; čas vyřízení, také terminálního vyřízení bez skutečné hodnoty. |
| `latency_ms` | Number nebo null v ms; čas modelového pokusu. |
| `model_id`, `contract_version` | String nebo null; identita modelu a kontraktu konkrétního řádku. |

Syntetický prázdný výsledek je platná odpověď:

```json
{
  "summary": {
    "count": 0,
    "ok_count": 0,
    "unavailable_count": 0,
    "availability_pct": null,
    "paired_count": 0,
    "mean_abs_error_mmol": null,
    "days": 7
  },
  "rows": []
}
```

Syntetická kontrola výkladu: ze čtyř vrácených řádků jsou tři `ok`, dva mají skutečnost s absolutními chybami 0,4 a 0,8 mmol/l. Dostupnost je 75 %, `paired_count=2`, MAE 0,6 mmol/l. Třetí `ok` bez reality patří do dostupnosti, nikoli do MAE. Tento příklad není výsledek produkčního modelu.

### Chyby, opakování a účinky

Chybějící, prázdný nebo neplatný servisní klíč i nenastavený serverový klíč vrací **401** s `detail: invalid_api_key`. Query mimo rozsah nebo neplatného typu vede přes FastAPI na **422** se [schématem validační chyby](../schema/HTTPValidationError.md). Prázdná DB není 404. Neošetřená chyba DB se nepřekládá na falešné prázdné pole.

Operace pouze čte ve vlastní session, neprovádí commit ani změnu modelu. Opakování nemá aplikační mutační účinek, ale jiný čas volání a mezitím doplněná realita mohou vrátit jiný souhrn. Handler nemá vlastní cache ani zvláštní limit četnosti; společné síťové či middleware vrstvy je nutné posuzovat samostatně. Nejde o atomický historický snapshot celého subsystému.

Odpověď obsahuje individuální zdravotní časovou řadu. Nepoužívá potlačení malých skupin z agregačního dohledu; sdílení servisního klíče tedy neposkytuje jen přístup k anonymním souhrnům. Hodnoty a tokeny nepatří do veřejných příkladů nebo nesanitizovaných logů.
