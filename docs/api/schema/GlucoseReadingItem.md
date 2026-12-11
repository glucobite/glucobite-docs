# Datový kontrakt GlucoseReadingItem

[API](../README.md) · [Seznam datových kontraktů](README.md) · [Živý mobilní příjem glykémie](../glucose.md)

**Původ:** úplná ruční statická revalidace tohoto jediného modelu proti zdrojům ověřeným 29. října 2026. Nejde o nový úplný OpenAPI export. Platnost sestavené a nasazené varianty uvádí [evidence vydání](../../zmeny/vydani.md).

**Deklarovaný význam:** jedna přísně typovaná položka glykémie pro serverové ingest cesty a společný sync kontrakt. Živý telefonní POST používá kvůli odmítání po položkách odvozený model s volnějším polem `source`; rozdíl je popsán níže.

**Typ:** object, `FiniteFloatModel`

## Sedm polí přísného modelu

| Pole | Povinné | Typ a omezení ve zdroji | Význam a výchozí hodnota |
|---|---|---|---|
| `value` | ano | `float`; 0,5 až 40,0 včetně; zděděný zákaz `NaN`, `Infinity` a `-Infinity` | Hodnota glykémie v mmol/L; bez výchozí hodnoty. |
| `timestamp` | ano | `AwareDatetime`; musí obsahovat časové pásmo; nesmí být striktně více než 15 minut v budoucnosti vůči aktuálnímu UTC času serveru | Čas měření; bez výchozí hodnoty. Přesná rovnost s hranicí `now + 15 minut` není validátorem odmítnuta. |
| `source` | ano | přesně jedna z hodnot `libre_api`, `manual`, `libre2`, `libre3`, `dexcom_g7`, `mock`, `libre_ble`, `dexcom_share`, `syai_app` | Přísný identifikátor zdroje; bez výchozí hodnoty. Názvy se ve schématu nepřevádějí. |
| `sensor_serial` | ne | `string` délky nejvýše 100 nebo `null` | Sériové označení senzoru; výchozí `null`. |
| `raw_value` | ne | `integer` nebo `null`; model nepřidává číselnou mez | Původní celočíselná hodnota, pokud ji zdroj poskytuje; výchozí `null`. |
| `is_calibration` | ne | `boolean` | Příznak kalibračního záznamu; výchozí `false`. |
| `idempotency_key` | ano | `string` délky 1 až 36 | Stabilní klíč položky; bez výchozí hodnoty. |

`Optional` u `sensor_serial` a `raw_value` znamená zároveň nepovinné pole i možnost explicitního `null`, protože obě deklarace mají výchozí `None`. Ostatní čtyři povinná pole žádný default nemají. `is_calibration` je sedmé pole a jediné nepovinné nenulové pole s konkrétním defaultem.

## Zděděná konečnost a časový validátor

`GlucoseReadingItem` dědí z `FiniteFloatModel`. Jeho `model_config = ConfigDict(allow_inf_nan=False)` se vztahuje na vstupní model a brání nefinitním číselným hodnotám; u tohoto modelu je klinicky podstatné zejména pole `value`. Model není ve zdroji přepnutý do obecného striktního režimu, takže tato stránka z pouhého statického čtení neslibuje konkrétní chování všech převodů typů.

Privátní validátor `_timestamp_not_in_future` připojuje k poli `timestamp` funkci `validate_glucose_timestamp`. Funkce vrátí přijatý čas beze změny, pokud není větší než `datetime.now(timezone.utc) + 15 minut`. Při překročení vyhodí `CasZBudoucnostiError`, což je specializovaná validační chyba používaná pro kód odmítnutí `future_timestamp`. Dolní mez stáří tato funkce neurčuje.

## Přísný model versus živý telefonní POST

Přísný `GlucoseReadingItem` používají serverové cesty, které položku sestavují uvnitř serveru, například Libre LinkUp a Dexcom Share. Také `SyncPushRequest.glucose_readings` je seznam tohoto přísného modelu s maximem 1440 a výchozím prázdným seznamem. Tam neznámý `source` neodpovídá `Literal` kontraktu.

Živý router `POST /api/v1/glucose/readings/` přijímá jiný vnější model:

- `GlucoseReadingsBatchCreate.readings` je `list[Any]` s minimem 1 a maximem 1440;
- chybějící pole `readings`, prázdný seznam nebo více než 1440 prvků poruší vnější request kontrakt;
- router předá surové položky metodě `GlucoseService.prijmi_z_mobilu` spolu s identitou přihlášeného uživatele;
- služba každou položku samostatně ověří jako `GlucoseReadingIngestItem`;
- tento podtyp dědí všech šest ostatních polí a jejich pravidla, ale `source` přepisuje na obecný `string` délky 1–50;
- strukturálně platný, ale neznámý zdroj se následně porovná s `KNOWN_GLUCOSE_SOURCES` a odmítne se jen daná položka s kódem `unknown_source`;
- jiná neplatná položka může skončit v `rejected_items`, zatímco platné položky stejné dávky pokračují.

Tato dvouvrstvá konstrukce je záměrná: volný text v mobilním podtypu neznamená, že server neznámý zdroj uloží. Umožňuje pouze vrátit indexované odmítnutí jedné položky místo strukturálního odmítnutí celé dávky. Přesný výsledek, počítadla a pravidla opakování popisuje [živý API přehled](../glucose.md).

## Hranice platnosti

Stránka popisuje všech sedm deklarovaných polí tohoto modelu a jeho přímé vazby. Použitá metoda je ruční statické čtení jednoho modelu, nikoli export celého API. Ostatní modelové stránky mají vlastní provenienci; tato kontrola jejich aktuálnost nepotvrzuje.

Revalidace byla pouze statická. Neběžel import aplikace ani schémat, generování OpenAPI, parser/AST, test, runtime, databáze/SQL, HTTP, build, deploy nebo zařízení. Chování závislé na konkrétní verzi Pydanticu nad rámec explicitních deklarací se zde nově nedokazuje.
