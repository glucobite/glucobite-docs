# Katalog: schémata, typy a validační funkce

[Reference](../README.md) · [Import a export](../../uzivatel/import-katalogu.md) · [Katalog](../../uzivatel/potraviny-a-katalog.md)

Vlastník: backendový katalog. Zdrojový základ z 9. října 2026 doplněný o U5-1 z 11. října; pozdější nasazení backendu (poslední doložené je 1.56.4, revize `54018eb58`, 20. 11. 2026) tato reference znovu nepřezkoumala, takže neříká, jak se moduly od tohoto základu změnily. Všechny vlastní symboly uvedených modulů byly přečteny. Níže je významová reference; hranice vykonaného ověření jsou vedeny odděleně, žádný skutečný import do účtu zde neproběhl.

## backend/schemas/meal_catalog.py

<a id="symbol-5cf40e43cdda4d82"></a>
### ItemError

Identita `SYMBOL-5cf40e43cdda4d82`.

```python
ItemError()
```

Dataclass chyby položky: code, message a volitelné field. Import jej převádí na řádek rejected se zachovaným indexem.

**Účinky a omezení:** Sám nevaliduje ani nevyvolává HTTP chybu. Rozlišuje chybu položky od chyby celé obálky.

**Návaznosti:** Vzniká v clean_name, _number, check_values a validate_item.

<a id="symbol-752b77a1b7dc173f"></a>
### CatalogItem

Identita `SYMBOL-752b77a1b7dc173f`.

```python
CatalogItem()
```

Dataclass přijaté položky: name, portion, unit a nullable portion_grams/carbs_g/kcal/protein_g/fat_g/fiber_g. extra dostává samostatný prázdný slovník.

**Účinky a omezení:** Přímý konstruktor neprovádí validaci; označení zvalidovaná je smlouvou volajícího. None zůstává neznámo.

**Návaznosti:** Vytváří validate_item, čte import a doplňování duplicit.

<a id="symbol-6841990c04aadc5c"></a>
### ImportFormatError

Identita `SYMBOL-6841990c04aadc5c`.

```python
ImportFormatError(ValueError)
```

Výjimka ValueError pro chybu celého katalogového souboru; nese stabilní code a message.

**Účinky a omezení:** Zastaví import před položkami; router ji převádí na 422. Žádná databázová akce.

**Návaznosti:** Používá validate_envelope.

<a id="symbol-3b8c6440d0743bad"></a>
### ImportFormatError.__init__

Identita `SYMBOL-3b8c6440d0743bad`.

```python
__init__(self, code: str, message: str) -> None
```

Uloží code a message a předá text základní výjimce.

**Účinky a omezení:** HTTP stav vytváří až router, nikoli tento konstruktor.

**Návaznosti:** Zachovává strojový důvod i čitelnou zprávu.

<a id="symbol-e2bc606f0a231650"></a>
### clean_name

Identita `SYMBOL-e2bc606f0a231650`.

```python
clean_name(raw: Any) -> tuple[Optional[str], Optional[ItemError]]
```

Vyžaduje text, normalizuje NFC, odmítne Unicode kategorie Cc/Cf/Cs/Co/Cn, potom sloučí mezery a ořízne okraje. Vyžaduje 2–120 znaků; zakazuje < >, HTML entity a vyjmenované URL/doménové vzory.

**Účinky a omezení:** Vrací dvojici jméno/chyba. Tab a nový řádek odmítne jako Cc ještě před slučováním mezer. URL vzor není úplný seznam všech domén.

**Návaznosti:** Přísná pravidla importu; sanitize_text má odlišný účel.

<a id="symbol-e755caedfa9c3784"></a>
### name_key

Identita `SYMBOL-e755caedfa9c3784`.

```python
name_key(name: str) -> str
```

Sjednotí NFC, opakované mezery, okraje a casefold; zachová diakritiku.

**Účinky a omezení:** Bez mutace a bez validace zakázaných znaků. Kuře a Kure jsou různé klíče, PEČIVO a pečivo stejné.

**Návaznosti:** Duplicitní jména v importu; vyhledávací normalize_text naopak diakritiku odstraňuje.

<a id="symbol-d14498fc32ec59ff"></a>
### _number

Identita `SYMBOL-d14498fc32ec59ff`.

```python
_number(raw: Any, fld: str) -> tuple[Optional[float], Optional[ItemError]]
```

None ponechá neznámé. Jinak přijme pouze int/float mimo bool, převede na float a vyžaduje konečnost.

**Účinky a omezení:** Text, boolean, NaN/Infinity a přetečení velkého celého čísla vrací number_invalid. Nula není prázdná.

**Návaznosti:** validate_item před vzájemnou kontrolou hodnot.

<a id="symbol-8dc1551d873e70ef"></a>
### check_values

Identita `SYMBOL-8dc1551d873e70ef`.

```python
check_values(*, portion: float, unit: str, portion_grams: Optional[float], carbs_g: Optional[float], kcal: Optional[float], protein_g: Optional[float], fat_g: Optional[float], fiber_g: Optional[float]) -> Optional[ItemError]
```

Kontroluje v pořadí unit, porci 0,01–2000, kladné gramy do 5000, makra 0–2000 a kcal 0–5000. U jednotky g vyžaduje shodu portion_grams s porcí v toleranci max(0,01;5%).

**Účinky a omezení:** Gramy bere z portion_grams, jinak g=porce, ml=1,5×porce, jinak neznámo. Každé makro≤gramy; carbs+protein+fat≤1,05×gramy. Vláknina je zkontrolována jednotlivě, do součtu nevstupuje. Vrací první chybu nebo None.

**Návaznosti:** Vlastní vstupní meze a heuristiky, nikoli potvrzení správnosti výživových údajů. Předpokládá již číselné vstupy.

<a id="symbol-748135b05f68f4dc"></a>
### validate_item

Identita `SYMBOL-748135b05f68f4dc`.

```python
validate_item(raw: Any) -> tuple[Optional[CatalogItem], Optional[ItemError]]
```

Vyžaduje objekt se známými poli a přítomnými name/portion/unit; vyčistí název, normalizuje textovou jednotku, ověří všechna čísla a check_values.

**Účinky a omezení:** První chyba zastaví pouze položku. Neznámé názvy polí ve zprávě zkracuje na 40 znaků, vypíše nejvýše 5. Nepřítomné/null volitelné hodnoty jsou None.

**Návaznosti:** Vrací CatalogItem; limit uživatele a duplicity řeší další vrstva.

<a id="symbol-215a5475874f38cb"></a>
### validate_envelope

Identita `SYMBOL-215a5475874f38cb`.

```python
validate_envelope(doc: Any) -> list
```

Ověří objekt s format/version/exported_at/items, přesný format a verzi rovnou 1 mimo bool. exported_at je None nebo text do 40 znaků; items seznam do 500.

**Účinky a omezení:** Prázdný seznam dovolí;1.0 v Python porovnání projde, textové 1 ne. Datum neparsuje. Při chybě vyvolá ImportFormatError, jinak vrátí syrový seznam.

**Návaznosti:** Bajtový limit a UTF-8/JSON kontroluje router; položky se validují později.

<a id="symbol-3bc91515db3211e1"></a>
### MealCatalogItemV1

Identita `SYMBOL-3bc91515db3211e1`.

```python
MealCatalogItemV1(BaseModel)
```

Pydantic tvar výstupní položky s name/portion/unit a volitelnými živinami/hmotností.

**Účinky a omezení:** Nemá přísné importní meze ani clean_name; samotná konstrukce není důkaz přijatelnosti importem.

**Návaznosti:** Výstup exportu/OpenAPI, přísná cesta používá validate_item.

<a id="symbol-9e15be09c9a9cb4f"></a>
### MealCatalogFileV1

Identita `SYMBOL-9e15be09c9a9cb4f`.

```python
MealCatalogFileV1(BaseModel)
```

Výstupní obálka s výchozím format/version, volitelným časem a povinnými items.

**Účinky a omezení:** Nevynucuje limit 500 ani 1MiB a není náhradou validate_envelope.

**Návaznosti:** Response model exportu; import publikuje jeho schéma, ale validuje ručně.

<a id="symbol-651fdf4a10622d77"></a>
### MealImportItemResult

Identita `SYMBOL-651fdf4a10622d77`.

```python
MealImportItemResult(BaseModel)
```

Řádek původního nulového indexu se statusem, případným ID, jménem, důvodem, polem a filled_fields.

**Účinky a omezení:** Status je str; čtyři používané hodnoty určuje služba. created při dry_run nemá nové skutečné ID. filled_fields používá názvy formátu, například carbs_g.

**Návaznosti:** Náhled a dílčí výsledky importu.

<a id="symbol-96efd1332c78a270"></a>
### MealImportSummary

Identita `SYMBOL-96efd1332c78a270`.

```python
MealImportSummary(BaseModel)
```

Počty total/created/filled/skipped_duplicate/rejected.

**Účinky a omezení:** Model sám neověří rovnost součtů; služba je počítá z výsledků. dry_run jsou plánované počty.

**Návaznosti:** Souhrn odpovědi a při skutečné změně také audit meal.imported.

<a id="symbol-6ec4aca9b103d69b"></a>
### MealImportResponse

Identita `SYMBOL-6ec4aca9b103d69b`.

```python
MealImportResponse(BaseModel)
```

Obálka format/version, dry_run, summary a items.

**Účinky a omezení:** HTTP 200 může obsahovat kombinaci úspěchů a odmítnutí. Neznamená úspěch každé položky.

**Návaznosti:** Výstup POST/import pro náhled i skutečný zápis.

## backend/schemas/meal.py

<a id="symbol-1aaf7723355f1498"></a>
### MealCreate

Identita `SYMBOL-1aaf7723355f1498`.

```python
MealCreate(FiniteFloatModel)
```

Běžné založení: name 2–255, key2–100 podle[a-z0-9_], kladná category_id, jednotka 1–50, porce 0,01–2000, poznámka do 1000 a aliasy. Živiny jsou na výchozí porci;0 aNone mají odlišný význam.

**Účinky a omezení:** FiniteFloatModel odmítá nekonečna. Pydantic není strict a může převést číselný text/bool. Osobní strop ověřuje služba. source dovoluje manual/import/barcode/food_db neboNone.

**Návaznosti:** source=import zapíná další kontrolu názvu a vztahů hodnot; surový/import má odlišný vstupní validátor.

<a id="symbol-1cec26eb08dedaff"></a>
### MealCreate.no_whitespace_only

Identita `SYMBOL-1cec26eb08dedaff`.

```python
no_whitespace_only(cls, v: str) -> str
```

Před kontrolou name a default_portion_unit odmítne neprázdný text tvořený jen mezerami a jiný text ořízne.

**Účinky a omezení:** Prázdný text předá následné minimální délce. Netextový pravdivý vstup zde nemá vlastní bezpečný převod před voláním strip.

**Návaznosti:** Platí pro create; update tento validátor nemá.

<a id="symbol-ec9ef05a80023bfd"></a>
### MealCreate.import_rules

Identita `SYMBOL-ec9ef05a80023bfd`.

```python
import_rules(self) -> 'MealCreate'
```

Pro source odlišný od import vrátí model; jinak kontroluje clean_name a check_values nad již Pydanticem převedenými hodnotami.

**Účinky a omezení:** První chybu vyvolá jako ValueError s kódem. Vyčištěné jméno neuloží zpět a lower jednotku používá jen lokálně pro kontrolu. Původní JSON typ čísel už neověří.

**Návaznosti:** Chrání označené běžné POST; není totožný s přísným raw importem.

<a id="symbol-2cebfd3eceb6fc89"></a>
### MealUpdate

Identita `SYMBOL-2cebfd3eceb6fc89`.

```python
MealUpdate(FiniteFloatModel)
```

Volitelné jméno, kategorie, porce, poznámka, oblíbenost, aktivita a živiny. U5-1 přidává source: pouze přesné manual nebo null; vynechání má výchozí None. Key a aliasy model neupravuje.

**Účinky a omezení:** Konečnost a číselné meze zůstávají; bez import_rules a trim validátoru. Samotný payload {"source":"manual"} je platný: model nevyžaduje změnu maker. Jiný původ včetně ai či import odmítá validace. is_active=true dovoluje obnovu vlastního neaktivního jídla.

**Návaznosti:** Router před běžnou úpravou potvrzuje pouze vlastní položku s původem ai. Null nebo vynechání zdroj nemění; nejde o klinické ověření nutričních hodnot. Podrobnosti v technice U5.

<a id="symbol-d69a73e15225e317"></a>
### SecondRiseDeclarationUpdate

Identita `SYMBOL-d69a73e15225e317`.

```python
SecondRiseDeclarationUpdate(BaseModel)
```

Deklarace true/false/None, volitelný delay_min20–300 a acknowledge_measurement s výchozí false.

**Účinky a omezení:** Neobsahuje jednotky dávky. None odvolává deklaraci; schéma samo nevyhodnocuje protokoly.

**Návaznosti:** PUT druhého vzestupu rozliší vlastní tvrzení, přijetí naměřeného času a potvrzení rozporu.

<a id="symbol-8d5a55c7bbdeb16d"></a>
### MealRead

Identita `SYMBOL-8d5a55c7bbdeb16d`.

```python
MealRead(BaseModel)
```

Výstup katalogu: identita, jméno/kategorie/snímek, porce, poznámka, nullable živiny/source/photo_path, oblíbenost/aktivita a aware časy.

**Účinky a omezení:** from_attributes čte ORM. photo_path není veřejná URL a nové None neznamená 0.

**Návaznosti:** Seznam/detail/zápis; obsah obrázku se získává samostatným oprávněným požadavkem.

## backend/schemas/meal_category.py

<a id="symbol-00d05ff30bcbd03a"></a>
### MealCategoryCreate

Identita `SYMBOL-00d05ff30bcbd03a`.

```python
MealCategoryCreate(BaseModel)
```

name 1–100, volitelná barva#RRGGBB a ikona do 50 znaků, nezáporné sort_order s výchozí 0.

**Účinky a omezení:** Neořezává mezery a nekontroluje prázdnost po sanitizaci. Unikátnost řeší služba.

**Návaznosti:** POST kategorií; barva je volba organizace, nikoli medicínský semafor.

<a id="symbol-5f2585ef1242db7f"></a>
### MealCategoryUpdate

Identita `SYMBOL-5f2585ef1242db7f`.

```python
MealCategoryUpdate(BaseModel)
```

Volitelné jméno, barva, ikona, pořadí a is_active.

**Účinky a omezení:** Služba bere jen nenulové hodnoty; explicitní null nevymaže barvu či ikonu. Prázdná ikona může projít, name má minimum 1.

**Návaznosti:** PUT vlastní kategorie včetně obnovy neaktivní.

<a id="symbol-103eed9da615ac3e"></a>
### MealCategoryRead

Identita `SYMBOL-103eed9da615ac3e`.

```python
MealCategoryRead(BaseModel)
```

ID, name/name_normalized, color/icon, sort_order, is_active a aware časy.

**Účinky a omezení:** from_attributes; izolaci účtu zajišťuje předchozí dotaz, nikoli výstupní model.

**Návaznosti:** Seznam/vytvoření/úprava; DELETE vrací 204 bez těla.


## Vykonané ověření

Společný běh schémat, importu a vybraných HTTP pomocníků dokončil 118/118kontrol. Původní těla pracovala se syntetickými položkami; repository, savepoint, audit a limit uživatele byly výslovné paměťové náhrady. Coroutine se dokončovaly přímo bez smyčky událostí, takže se neověřuje souběh. MealRead, MealCategoryUpdate/Read a MealCatalogItemV1/FileV1 byly načteny a staticky popsány, nikoli instančně otestovány. Žádný skutečný účet, databáze, síť, fotografie nebo zařízení nebyly použity.

## Doplnění U5-1

[Původ AI a potvrzení člověkem](../../technika/zmeny-u5-katalog.md): tři změněné moduly byly porovnány se starým snímkem a aktuálním commitem. Rozdíl má 41/41 izolovaných kontrol; starší výsledky výše zůstávají dokladem dřívějšího běhu.
