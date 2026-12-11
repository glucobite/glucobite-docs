# Profil, HbA1c, váha a krevní tlak — API

[API](README.md) · [Návod](../uzivatel/profil-a-mereni.md) · [Datové vazby](../technika/profil-a-mereni.md) · [Reference všech 43 symbolů](../reference/backend/profil-a-mereni.md)

Vlastník: backend a mobil. Stav: smlouva a ruční četba původního zdroje, 115 izolovaných kontrol k 9. říjnu 2026; [vydání](../zmeny/vydani.md). Kontroly vykonaly původní handlery a SQL na vymyšlené databázi v paměti; nezahrnují HTTP, autentizaci, reálné souhlasy ani PostgreSQL.

## Pole částečné aktualizace profilu

PUT přijímá jen zaslaná pole. Nezaslané pole zachová; explicitní null běžné pole vyčistí. Výjimky uvnitř mapy preferencí jsou popsány níže. GET bez existujícího profilu vrátí null. V odpovědi navíc přichází user_id a updated_at.

| Pole | Význam a serverové omezení |
|---|---|
| weight_kg / height_cm | Váha 20–300 kg; výška 50–250 cm. |
| birth_date / diabetes_onset_date / lab_hba1c_date | Datum narození, diagnózy a odběru, přísně před dneškem serveru. Vzájemnou chronologii API neověřuje. |
| target_low / target_high | Osobní pásmo 2–5 a 5,5–20 mmol/l. Mobilní posuvníky mají užší meze. |
| target_postmeal | Historický název pole pro **korekční cíl**, 3,5–15 mmol/l. Server nepožaduje, aby ležel uvnitř osobního pásma. |
| icr / isf_manual | Ruční ICR 0,1–50 g/U; ISF 0,5–10 mmol/l/U. Null odstraňuje ruční údaj. |
| lab_hba1c | Profilová kopie HbA1c 3–20 %, nikoli mmol/mol a nikoli GMI. |
| eating_window_start / eating_window_end | Každá hodina samostatně 0–24, včetně desetinných hodnot; žádná společná kontrola délky či pořadí. |
| post_meal_threshold | Práh monitoru po jídle 5–15 mmol/l, odlišný od korekčního cíle. |
| next_appointment_at | ISO čas s offsetem nebo Z; null smaže termín. Toto pole nemá validátor výhradně minulého ani budoucího data. |
| timezone | IANA název nejvýše 64 znaků; krajní mezery pryč, prázdný na null, neplatná zóna odmítnuta. |
| locale | Nejvýše 10 znaků; zjednodušení na cs/en, nepodporovaný jazyk na null. |
| first_name / last_name / address | Oříznutý text nejvýše 100/100/255 znaků; prázdný na null. |
| carbs_max_g | Celé číslo 50–2000 g, ochrana vstupu jídla. |
| data_source_preferences | Sdílená mapa preferencí; mělké spojení místo nahrazení celé mapy. |
| sex | Přesně female / male / other / undisclosed nebo null; bez automatického oříznutí či změny velikosti písmen. |
| pregnancy_status | Přesně pregnant / not_pregnant / undisclosed nebo null; bez společné podmínky s pohlavím. |

Nový ORM profil má deklarované výchozí target_low=3,9, target_high=10, post_meal_threshold=10 a carbs_max_g=500. To není pravidlo pro každý existující null: fallbacky stanovují konzumenti. Samotná odpověď chybějící hodnoty nedopočítává. Rozsahy jsou technická validace aplikace, nikoli individualizované doporučení.

## Dobrovolné údaje a současná platnost

Existující profil vrací sex a pregnancy_status také při hodnotě null. Chybějící celý profil zůstává odpovědí null. Vynechané pole v PUT původní hodnotu zachová; výslovné null se přiřadí jako vyčištění. Řetězec undisclosed je samostatná vědomě zvolená hodnota, ne jiný zápis null. Žádný vlastní cross-field validátor neodmítá kombinaci pohlaví a těhotenství. Neznámý starší řetězec může výstupní Optional[str] přečíst, ale vstupní Literal jej při novém zápisu nepřijme.

Uložení těchto údajů neuděluje souhlas s darováním. Předání do subject.json má další vlastní pravidla; zvláštní cycle souhlas nechrání samotné osobní uložení v profilu. Aktuální rozšíření bylo přečteno 25. října 2026 bez nového HTTP/DB/test běhu. Původních 115 kontrol je historický doklad konkrétní starší implementace, nikoli zkouška nových polí. [Přesný tok, všechny meze a obnova po chybě](../technika/profil-demografie-a-validace.md).

## Preference zdrojů a zapamatování ISF

Nezaslané klíče mapy zůstávají. Zaslaný vnořený klíč se nahrazuje celý, nikoli rekurzivně. data_source_preferences=null vyčistí celou mapu. Klíč cgm projde normalizací priority CGM; neplatný vstup včetně null zachová původní volbu. Klíč isf_nesouhlas_nechat vyžaduje dvojici rucni/vypocteny v mezích 0,5–10, zaokrouhlí na dvě místa; null smaže tento klíč. Ostatní klíče se ukládají včetně null bez tohoto speciálního ověření.

## Společná pravidla datované historie

HbA1c a váha mají measured_at s pásmem, value v jednotce daného endpointu, note do 500 znaků a při vytvoření idempotency_key do 36 znaků. Hodnota HbA1c je 3–20 %, váha 20–300 kg. Klíč není ověřovaný UUID a prázdný řetězec schema dovolí. Každý účet má vlastní prostor klíčů.

Tlak má timestamp s pásmem, systolic 80–250 a diastolic 40–150 mmHg, puls volitelně 30–220/min. Tlak i puls jsou celá čísla; diastolický musí být nižší. Arm/position jsou volné řetězce do 10/20 znaků. Poznámka a klíč mají limity 500/36. Samotné API neomezuje kalendář na posledních 30 dní.

Opakovaný POST stejného klíče vrací dřívější řádek, ignoruje nové hodnoty a neobnoví ani smazaný řádek. Registrace má status 201; tvrzení historického komentáře o 200 se nepřebírá. Závod dvou prvních požadavků s týmž klíčem se v handleru samostatně nezachytává.

PATCH těchto tří historií na rozdíl od profilu přeskočí explicitní null. Poznámku lze vyčistit prázdným řetězcem. PATCH tlaku nemá arm/position a nulovým pulsem nelze odstranit dřívější puls. Zadanou výslednou dvojici tlaku ověří před jakoukoli změnou. Vyhledávání pro PATCH a DELETE zahrnuje tombstones; opravou se neobnoví.

GET přijímá from_date/to_date s hranicemi včetně a vrací nejvýše 1000 nejnovějších nesmazaných řádků. HbA1c/váha tuto vybranou sadu obrátí do vzestupného pořadí, tlak zůstane sestupně. Shodný čas nemá druhotné řazení. Limit není veřejný parametr a nejde o neomezenou obnovu všech dat. Chybějící pole není nula.

Všechny operace vyžadují přihlášení. HbA1c/váha mají navíc na POST/PATCH explicitní účel care_analytics podle současné konfigurace souhlasů; GET/DELETE tuto bránu nemají. Modul profilu a tlaku obdobnou explicitní bránu nepřidává. Starší komentář o trvale neblokujícím souhlasu neprokazuje současné nastavení.

## Jednotlivé operace

<a id="api-f13d36295183e8ba"></a>

### GET `/api/v1/profile`

Vyhledá jediný profil přihlášeného uživatele a vrátí jeho odpověď.

Null vrátí pouze tehdy, když pro vlastníka neexistuje řádek UserProfile. Registrace běžně řádek zakládá i bez osobních údajů; nevyplněná pole v existujícím profilu tedy vrátí jako jednotlivé null, nikoli jako chybějící celý profil. GET sám řádek nezakládá ani necommitne.

GET /api/v1/profile vyžaduje přihlášení. Samotný modul nepřidává consent gate ani AuditService; skutečné HTTP přihlášení nebylo v tomto ověření spuštěno.

<a id="api-c48586c1beda3b64"></a>

### PUT `/api/v1/profile`

Najde nebo založí profil přihlášeného uživatele a aplikuje pouze zaslaná pole. Název PUT zde znamená částečnou aktualizaci, ne nahrazení celého profilu.

Preference spojí zvlášť přes merge a flag_modified; ostatní pole přiřadí včetně null. Nastaví updated_at v UTC, commitne, obnoví objekt a vrátí stav. I prázdné tělo může založit řádek nebo posunout čas. Nemá podmínku verze ani řešení souběžného založení.

Přímo nevkládá datované body historie váhy/HbA1c. K9 before_flush může ve stejné transakci přidat historii svých jedenácti sledovaných profilových polí. Log obsahuje názvy běžných měněných polí; preference po vyjmutí do seznamu nevstoupí. Historické účinky původních těl byly ověřeny RAM databází; termín kontroly jen původním schématem kvůli časovým typům SQLite. Současná demografie a tento nezávislý přezkum jsou pouze zdrojové důkazy.

<a id="api-6a9967c6ba043657"></a>

### POST `/api/v1/blood-pressure/`

Hledá vlastní řádek se stejným klíčem opakování a existující vrátí beze změny; jinak založí měření, commitne a obnoví objekt.

Dedup zahrnuje i smazané řádky a neobnovuje je. Registrovaný POST má 201; opakování nemění v handleru status. Unikátní modelový klíč nemá vlastní obsluhu závodu souběžných požadavků. Log nového měření obsahuje obě čísla tlaku.

Na rozdíl od HbA1c/váhy nepřepisuje profil a nemá explicitní consent gate v tomto modulu. Přihlášení společné všem operacím zůstává.

<a id="api-b55bd8fdd540c869"></a>

### GET `/api/v1/blood-pressure/`

Vybere vlastní nesmazané tlaky s nepovinnými časovými hranicemi včetně.

Vrací nejnovějších nejvýše 1000 řádků časově sestupně, bez druhotného řazení a bez veřejného stránkování. To se liší od vzestupné odpovědi HbA1c/váhy.

Prázdný seznam neznamená nulový tlak. Časové filtry jsou obecné datetime; skutečný HTTP přenos neproveden.

<a id="api-c24fadc988e5bb1c"></a>

### PATCH `/api/v1/blood-pressure/{bp_id}`

Načte vlastní řádek včetně případného tombstone a složí výslednou dvojici tlaku ze změněných a původních hodnot.

Pokud diastolický není nižší, vrátí 422 ještě před změnou libovolného pole. Jinak přiřadí nenulová pole, updated_at UTC, commit a refresh. Null poznámku ani puls nevymaže; prázdná poznámka ano. Cizí či chybějící id je 404.

Oprava tombstone jej neobnoví. Test 130/80 + pouze dia=135 doložil odmítnutí bez změny poznámky.

<a id="api-a70412493cba6402"></a>

### DELETE `/api/v1/blood-pressure/{bp_id}`

Označí vlastní měření is_deleted=True a nastaví updated_at pro synchronizaci smazání.

Řádek fyzicky zůstává; opakované volání posune čas a commitne znovu. Cizí nebo neexistující id je 404. Route deklaruje 204 bez obsahu.

Neprovádí přepočet profilu. Direct-handler test nepokrývá skutečné HTTP ani přenos změnovým feedem; testovací přizpůsobení registrace 204 je evidováno.

<a id="api-050086cc0ed7ba7b"></a>

### POST `/api/v1/hba1c/`

Přijme nový záznam HbA1c v % pro přihlášeného uživatele a předá konkrétní model společnému _create.

Registrace POST nastavuje status 201 i pro vrácení dřívějšího idempotentního výsledku; starší komentář o 200 není deklarací současné route. Explicitní souhlasový zámek je care_analytics podle aktuální konfigurace.

Účinky, deduplikace a aktualizace profilu viz _create; v izolovaném testu je samotné vyhodnocení souhlasu nahrazené.

<a id="api-273c471a7aeb44e4"></a>

### GET `/api/v1/hba1c/`

Vrátí seznam HbA1c vlastního účtu, s volitelnými from_date a to_date, přes společný _list.

Ověřuje přihlášení; route nemá explicitní consent gate. Přijímá obecné datetime filtry, ne AwareDatetime, a nezveřejňuje změnu limitu 1000.

Odpověď je časově vzestupná po výběru nejnovějších bodů; nejsou v ní tombstones.

<a id="api-7b86017a22b35742"></a>

### PATCH `/api/v1/hba1c/{reading_id}`

Předá id vlastního bodu HbA1c a specializované schéma opravy společnému _update.

PATCH má explicitní zámek care_analytics; úspěch vrací upravený ReadingRead, cizí či neexistující id 404. Oprava hodnoty není vymazání.

Vazba na profil, prázdná poznámka a smazané řádky jsou popsány u společného handleru.

<a id="api-df38af169c17cf9e"></a>

### DELETE `/api/v1/hba1c/{reading_id}`

Smaže vlastní bod HbA1c prostřednictvím _delete; route deklaruje odpověď 204 bez obsahu.

Má přihlášení, nemá explicitní souhlasový zámek, aby cesta ven zůstala dostupná. Opakované smazání existujícího řádku je možné.

Handler ověřen přímo; při registraci v testu je výslovně vypnutá inference response_model pro 204 kvůli místní FastAPI. HTTP odpověď ani autentizace nejsou tímto během doloženy.

<a id="api-0d8c1aa25f0e2317"></a>

### POST `/api/v1/weight/`

Přijme nový záznam váhy v kg pro přihlášeného uživatele a předá konkrétní model společnému _create.

Registrace POST nastavuje status 201 i pro vrácení dřívějšího idempotentního výsledku; starší komentář o 200 není deklarací současné route. Explicitní souhlasový zámek je care_analytics podle aktuální konfigurace.

Účinky, deduplikace a aktualizace profilu viz _create; v izolovaném testu je samotné vyhodnocení souhlasu nahrazené.

<a id="api-678086b2fd888428"></a>

### GET `/api/v1/weight/`

Vrátí seznam váhy vlastního účtu, s volitelnými from_date a to_date, přes společný _list.

Ověřuje přihlášení; route nemá explicitní consent gate. Přijímá obecné datetime filtry, ne AwareDatetime, a nezveřejňuje změnu limitu 1000.

Odpověď je časově vzestupná po výběru nejnovějších bodů; nejsou v ní tombstones.

<a id="api-1829254c6a539542"></a>

### PATCH `/api/v1/weight/{reading_id}`

Předá id vlastního bodu váhy a specializované schéma opravy společnému _update.

PATCH má explicitní zámek care_analytics; úspěch vrací upravený ReadingRead, cizí či neexistující id 404. Oprava hodnoty není vymazání.

Vazba na profil, prázdná poznámka a smazané řádky jsou popsány u společného handleru.

<a id="api-c53c4a481e5c3478"></a>

### DELETE `/api/v1/weight/{reading_id}`

Smaže vlastní bod váhy prostřednictvím _delete; route deklaruje odpověď 204 bez obsahu.

Má přihlášení, nemá explicitní souhlasový zámek, aby cesta ven zůstala dostupná. Opakované smazání existujícího řádku je možné.

Handler ověřen přímo; při registraci v testu je výslovně vypnutá inference response_model pro 204 kvůli místní FastAPI. HTTP odpověď ani autentizace nejsou tímto během doloženy.
