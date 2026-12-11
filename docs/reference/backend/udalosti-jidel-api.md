# Záznamy jídel: HTTP handlery

[Reference](../README.md) · [Deník](../../uzivatel/denik.md) · [Přestavba historie](../../technika/prestavba-historie-jidel.md)

Platnost jednotlivých modulů určuje dokumentovaný snímek a níže vymezený rozsah přezkumu. Celé uvedené moduly byly přečteny; výjimkou je rozsáhlý statistics.py, z něhož tato stránka pokrývá jen tři výslovně uvedené symboly nutričního dne. Popis aktuální implementace má přednost před zastaralými popisky API. Vykonaný rozsah je evidován odděleně od statického čtení.


**Platnost dotčených modulů:** `backend/routers/meal_events.py` — přezkum celého souboru 22. října 2026. Aktuální výklad zachovává stejná pravidla; mění se pouze vymezené textové hlášky. Rozsah ostatních modulů na této stránce se tím nerozšiřuje. [Provedené kontroly a jejich meze](../../vyvoj/overeni-dokumentace.md#overeni-serverove-texty-20261022).

## backend/routers/meal_events.py

<a id="symbol-16d49e5f1972f5f6"></a>
### _service

Identita `SYMBOL-16d49e5f1972f5f6`.

```python
_service(db: AsyncSession=Depends(get_db)) -> MealEventService
```

Z databázové závislosti sestaví MealEventService pro požadavek.

**Účinky a omezení:** Samo nepřihlašuje uživatele; ostatní závislosti jsou na jednotlivých handlerech.

**Návaznosti:** Sdílí requestovou session přes služby a repositories.

<a id="symbol-e73f8a0c5d6f8376"></a>
### create_meal_event

Identita `SYMBOL-e73f8a0c5d6f8376`.

```python
create_meal_event(data: MealEventCreate, current_user=Depends(get_current_user), service: MealEventService=Depends(_service)) -> MealEventRead
```

Předá validovaný MealEventCreate a identitu vlastníka službě, výsledek převede na MealEventRead; deklarovaný úspěch je 201.

**Účinky a omezení:** Tato cesta má navíc závislost souhlasu CARE_ANALYTICS, jejíž vynucování závisí na globální konfiguraci. Starý popis o HA/Influx a sedmi dnech neodpovídá současnému tělu služby a schématu.

**Návaznosti:** Rozlišovat opakování stejného klíče a skutečně novou událost; HTTP 201 se používá i při návratu existujícího řádku.

<a id="symbol-87d4f367b4947f55"></a>
### list_meal_events

Identita `SYMBOL-87d4f367b4947f55`.

```python
list_meal_events(page: int=Query(default=1, ge=1), page_size: int=Query(default=20, ge=1, le=100), from_dt: Optional[AwareDatetime]=Query(default=None, alias='from'), to_dt: Optional[AwareDatetime]=Query(default=None, alias='to'), current_user=Depends(get_current_user), service: MealEventService=Depends(_service)) -> PaginatedResponse[MealEventRead]
```

Vrací stránku historie s celkovým počtem: page od 1, page_size 1–100 s výchozími 20, volitelné from/to s časovou zónou.

**Účinky a omezení:** Časové hranice seznamu jsou v SQL včetně obou konců. Cizí a smazané řádky jsou vyloučeny.

**Návaznosti:** PaginatedResponse.build vytváří obálku; mobil stahuje více stránek.

<a id="symbol-043024394b05f875"></a>
### search_meal_events

Identita `SYMBOL-043024394b05f875`.

```python
search_meal_events(q: str=Query(min_length=2, description='Hledaný výraz (min 2 znaky)'), limit: int=Query(default=50, ge=1, le=200), current_user=Depends(get_current_user), service: MealEventService=Depends(_service)) -> list[MealEventRead]
```

Zpřístupňuje hledání názvu nebo poznámky historie, q alespoň dva znaky, limit 1–200 s výchozími 50.

**Účinky a omezení:** Minimální délka je validována před strip ve službě. Vyhledávání respektuje diakritiku a nemá stránkovací kurzor. Statická cesta je registrována před /{event_id}.

**Návaznosti:** Slouží i k nalezení starších jídel mimo stažené místní období Deníku.

<a id="symbol-ed29ce2431d827e0"></a>
### get_meal_event

Identita `SYMBOL-ed29ce2431d827e0`.

```python
get_meal_event(event_id: int, current_user=Depends(get_current_user), service: MealEventService=Depends(_service)) -> MealEventRead
```

Vrátí detail vlastní nesmazané události.

**Účinky a omezení:** Chybějící, cizí nebo smazaná událost končí 404. event_id je celé číslo bez samostatného gt=0 omezení v handleru.

**Návaznosti:** Výstup zahrnuje historické snímky, nikoli nový název či výživu katalogu.

<a id="symbol-ebe2df0afa3e04b9"></a>
### update_meal_event

Identita `SYMBOL-ebe2df0afa3e04b9`.

```python
update_meal_event(event_id: int, data: MealEventUpdate, current_user=Depends(get_current_user), service: MealEventService=Depends(_service)) -> MealEventRead
```

Předá dílčí změnu času, porce, poznámky či snímku službě a vrátí aktualizovaný výstup.

**Účinky a omezení:** Nemá samostatnou sedmidenní kontrolu navzdory starému popisu. Vlastní práce může být commitnutá před chybou některé návaznosti či serializace.

**Návaznosti:** Služba rozhoduje o změně nutričního snímku a přestaví protokoly.

<a id="symbol-edfbc5815a80142a"></a>
### delete_meal_event

Identita `SYMBOL-edfbc5815a80142a`.

```python
delete_meal_event(event_id: int, current_user=Depends(get_current_user), service: MealEventService=Depends(_service)) -> None
```

Smaže vlastní událost logicky a vrátí 204 bez těla.

**Účinky a omezení:** Není idempotentní z pohledu návratového kódu: další stejný požadavek vrátí 404. Provozní retence je oddělená od tohoto handleru; 90 dní v popisu není časovač spuštěný každým smazáním.

**Návaznosti:** Mobilní odesílání smazání přijímá 404 jako již dokončený záměr.

<a id="symbol-a5adb04b9f3c57e3"></a>
### duplicate_meal_event

Identita `SYMBOL-a5adb04b9f3c57e3`.

```python
duplicate_meal_event(event_id: int, current_user=Depends(get_current_user), service: MealEventService=Depends(_service)) -> MealEventRead
```

Zopakuje vlastní existující událost v aktuálním čase a vrátí 201 s novou identitou.

**Účinky a omezení:** Nemá vlastní vstupní tělo ani idempotency_key od klienta. Opakované volání tvoří další kopie. V tomto routeru má autentizaci, ale oproti create nemá samostatně deklarovanou závislost CARE_ANALYTICS.

**Návaznosti:** Kopíruje historický nutriční snímek, nikoli fotografii; služba založí návazný protokol.

<a id="symbol-4dfb343108e9c37e"></a>
### _require_photo_upload_enabled

Identita `SYMBOL-4dfb343108e9c37e`.

```python
_require_photo_upload_enabled() -> None
```

Při vypnutém enable_photo_upload vyvolá 503.

**Účinky a omezení:** Stejný přepínač brání nahrávání i čtení fotografie; nejde pouze o zákaz nových uploadů.

**Návaznosti:** Volán jako první krok obou fotografických handlerů.

<a id="symbol-3a2ed091a2785c6a"></a>
### upload_meal_photo

Identita `SYMBOL-3a2ed091a2785c6a`.

```python
upload_meal_photo(event_id: int, file: UploadFile=File(...), current_user=Depends(get_current_user), service: MealEventService=Depends(_service)) -> MealEventRead
```

Ověří přepínač i vlastnictví události, přečte nejvýše 10 MiB + 1 bajt a uloží obrázek přes storage_service ve vedlejším vlákně.

**Účinky a omezení:** Příliš velký soubor je 413, prázdný nebo InvalidPhotoError 415, ostatní chyby samotného uložení 503. Na rozdíl od katalogového routeru tu není samostatná is_photo_image brána před storage. Zápis photo_path a serializace následují mimo tento try blok.

**Návaznosti:** Název klientského souboru neurčuje cestu. Chyba databáze po úspěšném souborovém zápisu nevrátí atomicky obě části.

**Současný text a význam:** Obecná chyba samotného úložiště má stav 503 a text „Fotku se teď nepodařilo uložit, zkuste to později.“ InvalidPhotoError zůstává samostatnou chybou 415; změna textu nemění pořadí ověření vlastnictví ani zápis photo_path.

<a id="symbol-d78f3f3383704c50"></a>
### get_meal_photo

Identita `SYMBOL-d78f3f3383704c50`.

```python
get_meal_photo(event_id: int, current_user=Depends(get_current_user), service: MealEventService=Depends(_service)) -> Response
```

Po kontrole přepínače, vlastní nesmazané události, indikátoru a existence odvozeného souboru vrátí rozšifrované bajty jako image/webp.

**Účinky a omezení:** Chybějící indikátor či soubor vrací 404. Cestu odvozuje z vlastníka a event_id, nepoužívá libovolnou klientskou cestu. Další chyby čtení/dešifrování zde nemají místní překlad na 503.

**Návaznosti:** Tento router nemá DELETE fotografie; soubor patří konkrétní události, ne katalogu.
