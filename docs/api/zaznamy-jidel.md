# Záznamy snědených jídel a denní výživa

[API](README.md) · [Deník](../uzivatel/denik.md) · [Katalog](katalog-a-kategorie.md) · [Výživa a historie](../technika/vyziva-a-zaznamy.md)

Záznam snědeného jídla uchovává čas, množství a historický snímek. Katalogová předloha může později změnit název, výživu nebo aktivitu, ale běžné čtení záznamu jeho snímky nepřepočítává. Všech deset zde popsaných operací používá přihlášeného vlastníka. Zápis přes hlavní POST má navíc registrovanou bránu souhlasu CARE_ANALYTICS; její skutečné vynucování závisí na [konfiguraci souhlasů](../technika/souhlasy.md).

## Platné vstupy a opakování

Pro čas posílejte ISO datum s výslovnou zónou nebo UTC Z. Současné schéma dovoluje nejvýše pět minut dopředu a 3660 dní dozadu. Zastaralé sedmidenní texty u registrace rozhraní nejsou současnou validační mezí. Při změně je before validátor odlišný: čas bez zóny nejprve vyloží podle místní zóny serverového procesu a některé jiné typy mohou vyvolat AttributeError. Pro přenos mezi zařízeními se na tuto konverzi nespoléhá.

Porce je 0,01–2000 a jednotka text 1–50 znaků. Klientský nutriční snímek obsahuje hodnoty za skutečně snědené množství. Jakmile je přítomno alespoň jedno z pěti nutričních polí, má přednost celý klientský snímek: nevyplněné ostatní hodnoty zůstávají neznámé. Null proto není automatický pokyn k doplnění z katalogu.

Založení se deduplikuje kombinací uživatele a idempotency_key. Stejný klíč neaktualizuje porci, čas ani výživu již existující události. Repository ale při kolizi vrací také dříve smazaný řádek a služba následně pokračuje auditem, párováním a návaznou prací. Idempotence zde znamená ochranu proti druhému řádku, nikoli úplnou absenci všech opakovaných účinků. Volání duplicate naopak vytvoří pokaždé nový klíč a událost.

## Telefonní návaznosti

Synchronizace nového jídla používá POST a zachovává jeho klíč. Záznam se serverovým ID posílá přes PUT; současný payload této úpravy obsahuje porci, neprázdnou jednotku, UTC čas a případnou poznámku. Nutriční snímek pro tuto větev dopočítává pravidlo serverové úpravy. Čekající smazání má vlastní větev a 404 chápe jako již chybějící záznam.

Historie se stahuje po 100 položkách. Její hlubší stažení používá 180 dní, běžná návaznost 48hodinový překryv od posledního plného úspěchu; to je klientské okno, nikoli maximální stáří přípustného serverového záznamu. Deník navíc hledá serverově po oříznutí alespoň dvou znaků, s odkladem 400 ms a limitem 100. Odpověď neukládá po změně účtu nebo zavření stránky.

Fotografii události může telefon načíst do místní cache; již uložený soubor znovu nestahuje. Fotografie katalogového jídla a historické události jsou různé entity. Denní výživu načítá MealCatalogApiClient podle kalendářního data a odpověď uvádí skutečně použitou časovou zónu.

## Operace

<a id="api-411b93ae0fb98e7b"></a>
### POST /api/v1/meal-events/

Předá validovaný MealEventCreate a identitu vlastníka službě, výsledek převede na MealEventRead; deklarovaný úspěch je 201.

Tato cesta má navíc závislost souhlasu CARE_ANALYTICS, jejíž vynucování závisí na globální konfiguraci. Starý popis o HA/Influx a sedmi dnech neodpovídá současnému tělu služby a schématu.

Rozlišovat opakování stejného klíče a skutečně novou událost; HTTP 201 se používá i při návratu existujícího řádku.

[Registrovaná pole a odpovědi](operace/meal_events.md#api-411b93ae0fb98e7b).

<a id="api-34a5fa0d0a500784"></a>
### GET /api/v1/meal-events/

Vrací stránku historie s celkovým počtem: page od 1, page_size 1–100 s výchozími 20, volitelné from/to s časovou zónou.

Časové hranice seznamu jsou v SQL včetně obou konců. Cizí a smazané řádky jsou vyloučeny.

PaginatedResponse.build vytváří obálku; mobil stahuje více stránek.

[Registrovaná pole a odpovědi](operace/meal_events.md#api-34a5fa0d0a500784).

<a id="api-4a29b2bfb536aa1b"></a>
### GET /api/v1/meal-events/search

Zpřístupňuje hledání názvu nebo poznámky historie, q alespoň dva znaky, limit 1–200 s výchozími 50.

Minimální délka je validována před strip ve službě. Vyhledávání respektuje diakritiku a nemá stránkovací kurzor. Statická cesta je registrována před /{event_id}.

Slouží i k nalezení starších jídel mimo stažené místní období Deníku.

[Registrovaná pole a odpovědi](operace/meal_events.md#api-4a29b2bfb536aa1b).

<a id="api-23b58d3228f3f5db"></a>
### GET /api/v1/meal-events/{event_id}

Vrátí detail vlastní nesmazané události.

Chybějící, cizí nebo smazaná událost končí 404. event_id je celé číslo bez samostatného gt=0 omezení v handleru.

Výstup zahrnuje historické snímky, nikoli nový název či výživu katalogu.

[Registrovaná pole a odpovědi](operace/meal_events.md#api-23b58d3228f3f5db).

<a id="api-377b1483c0c75904"></a>
### PUT /api/v1/meal-events/{event_id}

Předá dílčí změnu času, porce, poznámky či snímku službě a vrátí aktualizovaný výstup.

Nemá samostatnou sedmidenní kontrolu navzdory starému popisu. Vlastní práce může být commitnutá před chybou některé návaznosti či serializace.

Služba rozhoduje o změně nutričního snímku a přestaví protokoly.

[Registrovaná pole a odpovědi](operace/meal_events.md#api-377b1483c0c75904).

<a id="api-1d4c425aef7e75f5"></a>
### DELETE /api/v1/meal-events/{event_id}

Smaže vlastní událost logicky a vrátí 204 bez těla.

Není idempotentní z pohledu návratového kódu: další stejný požadavek vrátí 404. Provozní retence je oddělená od tohoto handleru; 90 dní v popisu není časovač spuštěný každým smazáním.

Mobilní odesílání smazání přijímá 404 jako již dokončený záměr.

[Registrovaná pole a odpovědi](operace/meal_events.md#api-1d4c425aef7e75f5).

<a id="api-8594e5e939dadf83"></a>
### POST /api/v1/meal-events/{event_id}/duplicate

Zopakuje vlastní existující událost v aktuálním čase a vrátí 201 s novou identitou.

Nemá vlastní vstupní tělo ani idempotency_key od klienta. Opakované volání tvoří další kopie. V tomto routeru má autentizaci, ale oproti create nemá samostatně deklarovanou závislost CARE_ANALYTICS.

Kopíruje historický nutriční snímek, nikoli fotografii; služba založí návazný protokol.

[Registrovaná pole a odpovědi](operace/meal_events.md#api-8594e5e939dadf83).

<a id="api-8356c4361bc54585"></a>
### POST /api/v1/meal-events/{event_id}/photo

Ověří přepínač i vlastnictví události, přečte nejvýše 10 MiB + 1 bajt a uloží obrázek přes storage_service ve vedlejším vlákně.

Příliš velký soubor je 413, prázdný nebo InvalidPhotoError 415, ostatní chyby samotného uložení 503. Na rozdíl od katalogového routeru tu není samostatná is_photo_image brána před storage. Zápis photo_path a serializace následují mimo tento try blok.

Název klientského souboru neurčuje cestu. Chyba databáze po úspěšném souborovém zápisu nevrátí atomicky obě části.

[Registrovaná pole a odpovědi](operace/meal_events.md#api-8356c4361bc54585).

<a id="api-3114f0cf55a60d05"></a>
### GET /api/v1/meal-events/{event_id}/photo

Po kontrole přepínače, vlastní nesmazané události, indikátoru a existence odvozeného souboru vrátí rozšifrované bajty jako image/webp.

Chybějící indikátor či soubor vrací 404. Cestu odvozuje z vlastníka a event_id, nepoužívá libovolnou klientskou cestu. Další chyby čtení/dešifrování zde nemají místní překlad na 503.

Tento router nemá DELETE fotografie; soubor patří konkrétní události, ne katalogu.

[Registrovaná pole a odpovědi](operace/meal_events.md#api-3114f0cf55a60d05).

<a id="api-3c49f2c89abd184a"></a>
### GET /api/v1/statistics/nutrition/day

Rozpozná datum, získá zónu pacienta a vytvoří obě místní půlnoci; převede je do UTC a vybere vlastní nesmazané události v intervalu od začátku včetně do dalšího dne výlučně.

Další kalendářní den může mít při změně času 23 nebo 25 hodin. Neplatné datum či přetečení krajního dne vrací 422. Výsledný souhrn vychází z uložených snímků, ne z dnešního katalogu.

Používá resolve_user_timezone a summarize_day. Tento popis pokrývá jen tuto část rozsáhlého statistics.py, nikoli jeho zbývající výpočty.

[Registrovaná pole a odpovědi](operace/statistics.md#api-3c49f2c89abd184a).

## Co potvrzuje úspěšné uložení

Vytvoření, úprava a smazání potvrzují základní změnu před některými přepočty. Změny již zapsané do DB se při následném neúspěchu přepočtu automaticky nevracejí. Naopak odstranění odvozených řádků při smazání události patří do stejné transakce jako její příznak smazání. Fotografie kombinuje souborové a databázové uložení bez společné atomické transakce.

Zdrojové reference: [schémata](../reference/backend/udalosti-jidel-format.md), [služba](../reference/backend/udalosti-jidel-sluzba.md), [SQL](../reference/backend/udalosti-jidel-sql.md), [handlery](../reference/backend/udalosti-jidel-api.md), [výživa](../reference/backend/vyziva-snimky.md). Přesný vykonaný rozsah a náhradní závislosti jsou v pracovních výsledcích.
