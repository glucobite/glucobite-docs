# Záznamy jídel: vstupní a výstupní schémata

[Reference](../README.md) · [Deník](../../uzivatel/denik.md) · [Přestavba historie](../../technika/prestavba-historie-jidel.md)

Platnost jednotlivých modulů určuje dokumentovaný snímek a níže vymezený rozsah přezkumu. Celé uvedené moduly byly přečteny; výjimkou je rozsáhlý statistics.py, z něhož tato stránka pokrývá jen tři výslovně uvedené symboly nutričního dne. Popis aktuální implementace má přednost před zastaralými popisky API. Vykonaný rozsah je evidován odděleně od statického čtení.


**Platnost dotčených modulů:** `backend/schemas/meal_event.py` — přezkum celého souboru 22. října 2026. Aktuální výklad zachovává stejná pravidla; mění se pouze vymezené textové hlášky. Rozsah ostatních modulů na této stránce se tím nerozšiřuje. [Provedené kontroly a jejich meze](../../vyvoj/overeni-dokumentace.md#overeni-serverove-texty-20261022).

## backend/schemas/meal_event.py

<a id="symbol-adc7773a80539d68"></a>
### NutritionSnapshotIn

Identita `SYMBOL-adc7773a80539d68`.

```python
NutritionSnapshotIn(FiniteFloatModel)
```

Základní vstupní model pěti nepovinných nutričních hodnot za celou snědenou porci.

**Účinky a omezení:** Hmotnostní živiny mají rozsah 0–20000 g, energie 0–100000 kcal. Null je neznámá hodnota; FiniteFloatModel odmítá NaN/nekonečno. Neověřuje poměr maker k hmotnosti ani energetickou konzistenci.

**Návaznosti:** Dědí z něj založení a úprava události; rozlišení přítomných polí používá client_values_from.

<a id="symbol-2c1460f97c50da48"></a>
### MealEventCreate

Identita `SYMBOL-2c1460f97c50da48`.

```python
MealEventCreate(NutritionSnapshotIn)
```

Požadavek na zápis události: kladné volitelné meal_id nebo název 2–255 znaků, čas se zónou, porce 0,01–2000, jednotka 1–50 znaků, poznámka do 1000, zdroj do 50 znaků a idempotency_key.

**Účinky a omezení:** Zdroj je obecný text s výchozím web, nikoli enum. Klíč se při vynechání vytvoří; schéma samo nemá omezení jeho délky či tvaru, zatímco ORM ukládá String(36). Modelové délky textů nejsou plnou kontrolou obsahu po sanitizaci.

**Návaznosti:** Validátory převádějí čas na UTC a vyžadují identitu nebo název; služba následně ověří vlastnictví a název.

<a id="symbol-9ab6feb1f87e5f13"></a>
### MealEventCreate.lambda#1

Identita `SYMBOL-9ab6feb1f87e5f13`.

```python
lambda 
```

Vytvoří řetězcový UUID v4 pro vynechaný idempotency_key.

**Účinky a omezení:** Každé nové vyhodnocení výchozí hodnoty má vlastní klíč. Zopakování požadavku bez zachování klíče proto není deduplikace téhož požadavku.

**Návaznosti:** Volá jej Pydantic default_factory při vytvoření MealEventCreate.

<a id="symbol-9b909ff4eda592e7"></a>
### MealEventCreate.validate_timestamp

Identita `SYMBOL-9b909ff4eda592e7`.

```python
validate_timestamp(cls, v: datetime) -> datetime
```

Převede již validovaný čas se zónou na UTC a porovná ho s aktuálním UTC.

**Účinky a omezení:** Odmítá čas více než pět minut dopředu a více než 3660 dní dozadu. Horní a dolní hranice jsou inkluzivně přípustné při stejném okamžiku kontroly. Nejde o starý sedmidenní limit z popisu routeru.

**Návaznosti:** AwareDatetime běží před tímto validátorem a při založení odmítá čas bez zóny.

<a id="symbol-6a72cdc632c487c2"></a>
### MealEventCreate.meal_id_or_name

Identita `SYMBOL-6a72cdc632c487c2`.

```python
meal_id_or_name(self) -> 'MealEventCreate'
```

Po ověření polí vyžaduje alespoň meal_id nebo pravdivý meal_name_override.

**Účinky a omezení:** Nevynucuje, aby byl přítomen právě jeden z nich. Pokud jsou oba, služba má přednostně název katalogu. Text tvořený mezerami může splnit modelový test a následně se sanitizovat.

**Návaznosti:** Vlastnictví a výběr skutečného uloženého názvu řeší MealEventService.create.

**Současný text a význam:** Když chybí obě identity, původní modelový validátor vyvolá ValueError „Zadejte meal_id nebo meal_name_override“. Jedna platná identita stačí; schéma v této podmínce neověřuje existenci cizího klíče v databázi.

<a id="symbol-4b9905b8b9697921"></a>
### MealEventUpdate

Identita `SYMBOL-4b9905b8b9697921`.

```python
MealEventUpdate(NutritionSnapshotIn)
```

Dílčí změna času, porce, jednotky, poznámky a pěti živin.

**Účinky a omezení:** Nevyžaduje alespoň jednu změnu. Název, meal_id a zdroj události tudy změnit nelze. Null u běžných polí služba ignoruje; nutriční null může znamenat nahrazení celého snímku klientským.

**Návaznosti:** Čas má vlastní before validátor; jeho chování pro vstup bez zóny se liší od založení.

<a id="symbol-6370c02941e55327"></a>
### MealEventUpdate.validate_timestamp

Identita `SYMBOL-6370c02941e55327`.

```python
validate_timestamp(cls, v) -> Optional[datetime]
```

Před typovou kontrolou parsuje text pomocí datetime.fromisoformat a převádí vstup přes astimezone do UTC; None ponechá beze změny.

**Účinky a omezení:** Kontroluje pět minut budoucnosti a 3660 dní minulosti. Čas bez zóny však astimezone nejprve vyloží v místní zóně procesu, takže následný AwareDatetime již dostane čas se zónou. Tento rozdíl je třeba oddělit od smluvně očekávaného času se zónou.

**Návaznosti:** Změna uloženého času vyvolá přestavbu starého i nového okolí události.

<a id="symbol-92bcb9738f55c72e"></a>
### MealEventRead

Identita `SYMBOL-92bcb9738f55c72e`.

```python
MealEventRead(BaseModel)
```

Výstup čitelného historického snímku: identita, původní název/kategorie, klíč, čas, porce, poznámka, zdroj, fotoindikátor, pět živin, původ/čas výživy a auditní časy včetně smazání.

**Účinky a omezení:** Čte atributy ORM přes from_attributes. Nevrací samotný obrázek; photo_path je informace pro další požadavek. Všechny deklarované datové časy používají AwareDatetime.

**Návaznosti:** Používají jej seznam, detail, vytvoření, úprava, opakování i odpověď po uložení fotografie.
