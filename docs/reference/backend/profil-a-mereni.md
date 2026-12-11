# Profil, historie HbA1c a váhy a krevní tlak

[Reference](../README.md) · [Vydání a platnost](../../zmeny/vydani.md)

Základní výklad měřicích modulů navazuje na pracovní strom a izolované kontroly z 9. října 2026. Profilový router má samostatně přezkoumaný současný zdroj včetně demografie z 25. října; jeho jedenáct karet a související model byly nezávisle přečteny znovu 26. října bez spuštění aplikace. Každá karta zachovává původní identitu a přesný podpis. Provedené izolované kontroly a přesné náhrady závislostí uvádí [výsledek](../../vyvoj/overeni-dokumentace.md#overeni-profil-mereni). Toto ověření nezastupuje HTTP autorizaci, PostgreSQL, skutečný telefon ani nasazení.

## `backend/routers/profile.py` — celý modul

Současné profilové schéma přidává dobrovolné demografické položky. Každá z jedenácti definic níže má samostatných osm významových oblastí. [Celý tok a příklady](../../technika/profil-demografie-a-validace.md) vysvětlují uložení a výzkumné vazby; [83 doplňkových položek](profil-pole-a-validace.md) se nepočítá jako nové funkce.

<a id="symbol-39dc8470de522815"></a>

### `ProfileResponse`

**ID:** `SYMBOL-39dc8470de522815` · **Zdroj:** `backend/routers/profile.py:34–70`.

```python
class ProfileResponse(BaseModel):
```

**Účel:** Vyjádří uložený profil pro vlastníka v odpovědi API, včetně nových nullable sex a pregnancy_status.

**Vstupy:** Povinný user_id a 25 dalších pojmenovaných položek, které předává _to_response. Hodnoty jsou z ORM profilu, nikoli z deidentifikovaného subject.json.

**Výstup:** Pydantic model odpovědi; volitelné položky mají výchozí None, next_appointment_at vyžaduje čas s pásmem.

**Postup a větve:** Deklaruje typy bez vstupních ge/le a délkových mezí requestu. Nové demografické položky jsou Optional[str], ne Literal; mapper explicitně předává obě položky i při null.

**Vedlejší účinky:** Validace a serializace modelu mohou vzniknout v paměti; model sám neprovádí SQL, commit, posun času ani anonymizaci.

**Chyby a meze:** Odpověď nepotvrzuje, že starší přímo uložený řetězec patří do aktuální vstupní enum množiny. Neplatný datový typ nebo naivní appointment může selhat při sestavení odpovědi. Chybějící celý profil vrací GET jako null mimo tento model.

**Volající a souvislosti:** _to_response; response_model obou registrovaných profilových operací. Mobilní klient přebírá mapu, která má odlišná pravidla od výzkumného balíčku.

**Čas a souběh:** updated_at je samostatný uložený čas změny profilu. Výstup nepřidává historii pohlaví/těhotenství ani nezařazuje výsledky podle času měření.

**Pole a ověření:** [Přesná pole a validační rozdíly](profil-pole-a-validace.md). Současný stav je staticky přečtený; starší provedené kontroly mají vlastní původní SHA a rozsah. Nové demografické položky nebyly tímto během vykonány.

<a id="symbol-9cbe73b51b834950"></a>

### `ProfileUpdateRequest`

**ID:** `SYMBOL-9cbe73b51b834950` · **Zdroj:** `backend/routers/profile.py:73–163`.

```python
class ProfileUpdateRequest(FiniteFloatModel):
```

**Účel:** Vymezuje přípustný částečný zápis pacientského profilu a dobrovolných demografických údajů.

**Vstupy:** 24 nepovinných polí s default None; FiniteFloatModel nastavuje allow_inf_nan=False pro deklarované floaty, dále Field meze a čtyři vlastní field validátory. carbs_max_g je samostatný int, preference netypovaný dict. Přesné jednotky a typy jsou v tabulce polí.

**Výstup:** Validovaný model requestu. model_dump(exclude_unset=True) oddělí vynechaná pole od výslovně zaslaného null.

**Postup a větve:** Čísla ověřuje jednotlivými ge/le. Jméno/adresu čistí před typovou validací, historická data vyžadují minulost serverového dne, zónu ověřuje a jazyk normalizuje. Sex dovolí přesně female/male/other/undisclosed; pregnancy_status pregnant/not_pregnant/undisclosed, obojí také null.

**Vedlejší účinky:** Sestavení modelu nevytváří profil, nepřidává souhlas a neposílá údaje do výzkumu. Validace zóny může číst dostupnou systémovou databázi časových pásem.

**Chyby a meze:** Povolený číselný interval není léčebné doporučení. Nové enumy nemají trim ani změnu velikosti písmen. Není společná kontrola pohlaví a těhotenství, pořadí dat/stravovacího okna nebo korekčního cíle uvnitř osobního pásma. Volná mapa preferencí nemá úplné typované schéma všech vnořených hodnot.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Validátor `locale` volá sdílený `utils.i18n.jazyk_profilu`: kromě `cs` a `en` převede `sk` na `cs` (RUN8 B1, 5. 11. 2026); jiný jazyk dál vrací `None`.

**Volající a souvislosti:** FastAPI před update_profile; vlastní field validátory jsou překryvné callback role, ne další automaticky generované metody.

**Čas a souběh:** Minulost dat se porovnává s date.today() serveru při validaci, ne s pásmem zapsaným v témže requestu. Next appointment nespadá pod tuto podmínku a může být minulý i budoucí.

**Pole a ověření:** [Přesná pole a validační rozdíly](profil-pole-a-validace.md). Současný stav je staticky přečtený; starší provedené kontroly mají vlastní původní SHA a rozsah. Nové demografické položky nebyly tímto během vykonány.

<a id="symbol-5d2193b91e58723d"></a>

### `ProfileUpdateRequest.blank_to_none`

**ID:** `SYMBOL-5d2193b91e58723d` · **Zdroj:** `backend/routers/profile.py:116–123`.

```python
def blank_to_none(cls, v):
```

**Účel:** Normalizuje prázdný kontaktní text na skutečné odstranění hodnoty.

**Vstupy:** cls a v pro first_name, last_name a address; field_validator mode=before.

**Výstup:** None, oříznutý neprázdný string nebo původní jiný typ předaný další typové validaci.

**Postup a větve:** None vrátí hned; string strip a prázdný výsledek None, jinak return v. Délkové limity se uplatní až na normalizovanou položku.

**Vedlejší účinky:** Vytvoří nový oříznutý řetězec, bez DB, logu nebo změny samotného requestového vstupu.

**Chyby a meze:** Nesnaží se z libovolného objektu vyrobit text. Neověřuje obsah adresy nebo totožnost. Nepoužívá se na sex a pregnancy_status, takže jejich whitespace není tímto helperem povolen.

**Volající a souvislosti:** Pydantic validace tří uvedených polí ProfileUpdateRequest; jejich null pak update_profile běžně přiřadí.

**Čas a souběh:** Synchronní předvalidátor při každém zpracování přítomného pole; nevytváří časový nebo síťový stav.

**Pole a ověření:** [Přesná pole a validační rozdíly](profil-pole-a-validace.md). Současný stav je staticky přečtený; starší provedené kontroly mají vlastní původní SHA a rozsah. Nové demografické položky nebyly tímto během vykonány.

<a id="symbol-8bf9b681dca9e948"></a>

### `ProfileUpdateRequest.must_be_in_past`

**ID:** `SYMBOL-8bf9b681dca9e948` · **Zdroj:** `backend/routers/profile.py:127–132`.

```python
def must_be_in_past(cls, v):
```

**Účel:** Zamezí zápisu dnešního nebo budoucího historického profilového data.

**Vstupy:** cls a nullable v pro birth_date, diabetes_onset_date a lab_hba1c_date; mode=before.

**Výstup:** Původní v, pokud porovnání projde; při neplatné nebo příliš nové hodnotě výjimka.

**Postup a větve:** Nenull hodnotu použije jako date nebo date.fromisoformat(str(v)); d >= date.today() vyvolá ValueError s českou zprávou. Vrací původní hodnotu další validaci, nikoli pomocné d.

**Vedlejší účinky:** Čte aktuální serverové datum a vytváří dočasný date, bez zápisu do profilu.

**Chyby a meze:** Vadný formát nebo nepodporované přímé typy mohou selhat. Tvrzení o době serveru neprokazuje nastavení jeho zóny. Neověřuje vzájemné pořadí narození/diagnózy ani pravost odběru; nevztahuje se na appointment.

**Volající a souvislosti:** Pydantic předvalidace tří historických polí ProfileUpdateRequest.

**Čas a souběh:** Hranice je přísně před kalendářním dneškem serveru. Dnešek se odmítne i tehdy, když konkrétní odběr již nastal; není to obecné pravidlo samostatné měřicí historie.

**Pole a ověření:** [Přesná pole a validační rozdíly](profil-pole-a-validace.md). Současný stav je staticky přečtený; starší provedené kontroly mají vlastní původní SHA a rozsah. Nové demografické položky nebyly tímto během vykonány.

<a id="symbol-c461f93b426957b0"></a>

### `ProfileUpdateRequest.timezone_must_be_iana`

**ID:** `SYMBOL-c461f93b426957b0` · **Zdroj:** `backend/routers/profile.py:136–150`.

```python
def timezone_must_be_iana(cls, v):
```

**Účel:** Ověří jméno časového pásma uloženého v profilu.

**Vstupy:** cls a v po typové/délkové validaci timezone, nejvýše 64 znaků nebo None.

**Výstup:** None pro null či whitespace, jinak trimovaný platný název zóny.

**Postup a větve:** Null a prázdný strip vrátí None. ZoneInfo(v) musí uspět; chybu z tohoto try přeloží na ValueError s původní příčinou.

**Vedlejší účinky:** Lokální validace může použít dostupná pravidla ZoneInfo; nevolá externí server a nemění čas zařízení nebo historické záznamy.

**Chyby a meze:** Neprázdný název, který ZoneInfo nedokáže načíst, vyvolá ValueError. Vynechané pole, explicitní null a prázdný oříznutý text jsou povolené neuvedení, nikoli tímto validátorem odmítnutý zápis. Čtecí safe_zoneinfo fallback je jiná cesta; ani úspěch validace nepotvrzuje skutečné pobytové pásmo pacienta.

**Volající a souvislosti:** Pydantic následná field validace ProfileUpdateRequest.timezone; konzumenti uložené zóny mají vlastní časové postupy.

**Čas a souběh:** Použije verzi časových pravidel prostředí v okamžiku validace. Změna profilu sama nepřepisuje všechny již uložené timestamps.

**Pole a ověření:** [Přesná pole a validační rozdíly](profil-pole-a-validace.md). Současný stav je staticky přečtený; starší provedené kontroly mají vlastní původní SHA a rozsah. Nové demografické položky nebyly tímto během vykonány.

<a id="symbol-5e1c4e1341c679c4"></a>

### `ProfileUpdateRequest.locale_must_be_supported`

**ID:** `SYMBOL-5e1c4e1341c679c4` · **Zdroj:** `backend/routers/profile.py:154–163`.

```python
def locale_must_be_supported(cls, v):
```

**Účel:** Převede jazyk profilu na podporované základní cs/en nebo odstranění volby.

**Vstupy:** cls a nullable v po typové/délkové validaci locale, nejvýše 10 znaků.

**Výstup:** cs, en nebo None.

**Postup a větve:** Nenull str(v) ořízne, zmenší písmena, nahradí podtržítko pomlčkou a vezme první segment. Přes sdílený `jazyk_profilu` převede `sk` na `cs` (RUN8 B1, 5. 11. 2026); jen cs/en ponechá, jinou hodnotu vrátí jako None.

**Vedlejší účinky:** Pouze nový text v paměti; sama nepřekládá zprávy, nepřepíná mobilní UI a nezapisuje DB.

**Chyby a meze:** Nepodporovaný jazyk úmyslně nevyvolá vlastní 422, ale delší než deset znaků může odmítnout už Field. Serverový jazykový fallback používá jiný konzument; z null neplyne konkrétní jazyk každé odpovědi.

**Volající a souvislosti:** Pydantic field validace locale v ProfileUpdateRequest; následně update_profile a čtecí i18n vrstva.

**Čas a souběh:** Synchronní normalizace bez časové závislosti; přijetí regionální varianty neukládá její původní regionální podobu.

**Pole a ověření:** [Přesná pole a validační rozdíly](profil-pole-a-validace.md). Současný stav je staticky přečtený; starší provedené kontroly mají vlastní původní SHA a rozsah. Nové demografické položky nebyly tímto během vykonány.

<a id="symbol-979c8b4eff7f9260"></a>

### `_isf_nechat_payload`

**ID:** `SYMBOL-979c8b4eff7f9260` · **Zdroj:** `backend/routers/profile.py:172–190`.

```python
def _isf_nechat_payload(value):
```

**Účel:** Zkontroluje paměť uživatelovy volby ponechat ruční ISF při neshodě.

**Vstupy:** Libovolná value; běžně mapa rucni/vypocteny nebo None z data_source_preferences.

**Výstup:** (True, None) pro odstranění; (True, mapa dvou zaokrouhlených čísel) pro platnou dvojici; (False, None) pro neplatné údaje.

**Postup a větve:** None přijme. Vyžaduje dict a každý klíč převede float. Hodnota musí splnit 0.5 <= x <= 10.0; potom round(x, 2). Nadbytečné klíče do výsledku nevkládá.

**Vedlejší účinky:** Nová malá mapa, bez výpočtu ISF z dávek nebo záznamu klinického rozhodnutí.

**Chyby a meze:** Zachytává TypeError/ValueError konverze; přímý libovolný objekt může mít další chybu, která propaguje. NaN/Infinity mezí neprojdou. Numerické řetězce a bool mohou přes float projít; výsledek není striktní kontrola původního JSON typu.

**Volající a souvislosti:** _merge_data_source_preferences pro ISF_NECHAT_PREF_KEY. Klinický výběr ISF a vyhodnocení neshody mají vlastní existující dokumentaci.

**Čas a souběh:** Zaokrouhlení nastane před uložením zapamatované dvojice; nemá expiraci ani kontrolu, že aktuální ISF stále odpovídá původnímu dialogu.

**Pole a ověření:** [Přesná pole a validační rozdíly](profil-pole-a-validace.md). Současný stav je staticky přečtený; starší provedené kontroly mají vlastní původní SHA a rozsah. Nové demografické položky nebyly tímto během vykonány.

<a id="symbol-02011fb8fbea81bd"></a>

### `_merge_data_source_preferences`

**ID:** `SYMBOL-02011fb8fbea81bd` · **Zdroj:** `backend/routers/profile.py:193–225`.

```python
def _merge_data_source_preferences(existing, incoming) -> Optional[dict]:
```

**Účel:** Spojí nezávislé preference zdrojů bez nahrazení celé mapy při běžné dílčí změně.

**Vstupy:** Existing původní mapa nebo jiná hodnota; incoming očekávaný dict nebo None ze schématu requestu.

**Výstup:** None pro smazání celé mapy; jinak nová mělká mapa s přijatými změnami.

**Postup a větve:** Začne kopií existujícího dict nebo prázdnem. cgm deleguje normalizaci a neplatné nechá beze změny; ISF dvojici ověří, null klíč odstraní. Ostatní klíče přepíše doslovnou hodnotou včetně null. Vnořené objekty rekurzivně neslučuje.

**Vedlejší účinky:** Paměťová kopie a log omezeného repr odmítnutého payloadu. Sama nemá SQL, autentizaci nebo commit.

**Chyby a meze:** Invalidní cgm null neznamená odstranit podklíč. Neznámé ostatní klíče nejsou zde odmítané a hodnoty nemají úplnou obsahovou validaci. Přímý incoming bez items nebo helper/logger chyba může propagovat. Délka logu není hodnotová anonymizace.

**Volající a souvislosti:** update_profile při přítomném data_source_preferences; normalize_preference_payload a _isf_nechat_payload jsou konkrétní callee. CGM normalizer ověřuje preferred proti known_source_ids z registru known_guards, nikoli proti skutečně připojenému účtu nebo dostupnému měření.

**Čas a souběh:** Mělký merge neřeší souběžné přečtení a uložení různých requestů. Bez row locku může druhý commit vycházet ze starší kopie mapy.

**Pole a ověření:** [Přesná pole a validační rozdíly](profil-pole-a-validace.md). Současný stav je staticky přečtený; starší provedené kontroly mají vlastní původní SHA a rozsah. Nové demografické položky nebyly tímto během vykonány.

<a id="symbol-ef4e5cae4b2bbc94"></a>

### `_to_response`

**ID:** `SYMBOL-ef4e5cae4b2bbc94` · **Zdroj:** `backend/routers/profile.py:228–256`.

```python
def _to_response(profile: UserProfile) -> ProfileResponse:
```

**Účel:** Sestaví přesnou veřejnou projekci vlastníkova uloženého profilu.

**Vstupy:** Existující UserProfile se všemi požadovanými atributy včetně sex a pregnancy_status.

**Výstup:** ProfileResponse s 26 explicitně předanými položkami.

**Postup a větve:** Převezme jednotlivé atributy beze změny jednotek nebo klinických dopočtů; nově i dva demografické řetězce. Konstrukce odpovědi používá vlastní Pydantic výstupní typy.

**Vedlejší účinky:** Vytvoří nový model v paměti a čte ORM atributy. Nemá explicitní SQL, await, commit, změnu profilu, anonymizaci ani udělení souhlasu. V běžné cestě caller předává načtený objekt; chování případně expirovaných atributů záleží na ORM stavu a není obecně zaručeno jako bez DB účinků.

**Chyby a meze:** Chybějící atribut, neplatný typ či naivní appointment mohou způsobit chybu. Nepřítomný celý profil musí caller vyřešit předem. Odpověď s novými poli není důkaz migrace konkrétní DB.

**Volající a souvislosti:** get_profile a update_profile. Mobilní klient používá tuto odpověď, výzkumný subjekt vzniká jinou projekcí.

**Čas a souběh:** updated_at přebírá z uloženého profilu, nevytváří čas odpovědi. Po předchozím commitu může chyba mapperu nastat i při již uložené změně.

**Pole a ověření:** [Přesná pole a validační rozdíly](profil-pole-a-validace.md). Současný stav je staticky přečtený; starší provedené kontroly mají vlastní původní SHA a rozsah. Nové demografické položky nebyly tímto během vykonány.

<a id="symbol-d61107bbca8319ee"></a>

### `get_profile`

**ID:** `SYMBOL-d61107bbca8319ee` · **Zdroj:** `backend/routers/profile.py:260–269`.

```python
async def get_profile(
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
```

**Účel:** Vrátí současný pacientský profil přihlášeného vlastníka nebo null.

**Vstupy:** current_user z get_current_user a requestová AsyncSession z get_db; žádné user_id v klientském path/body.

**Výstup:** ProfileResponse přes _to_response nebo None při absenci řádku; registrovaný výstup je nullable.

**Postup a větve:** SELECT UserProfile filtrovaný current_user.id; scalar_one_or_none; pouze při nalezení volá mapper.

**Vedlejší účinky:** Provede čtecí SQL. Nezakládá profil, nevytváří souhlas ani vlastní commit.

**Chyby a meze:** Autentizaci řeší dependency, chybějící Bearer má vlastní 401. DB/kardinalitní nebo response chyba propaguje; zde není vlastní catch ani explicitní consent gate.

**Volající a souvislosti:** GET /api/v1/profile přes main.include_router prefix /api/v1; ProfileApiClient.getProfile a ProfileRepository.

**Čas a souběh:** Bodový současný stav bez aplikovaného řádkového zámku nebo důkazu úplné historie; null se odlišuje od profilu se všemi nepovinnými hodnotami null.

**Pole a ověření:** [Přesná pole a validační rozdíly](profil-pole-a-validace.md). Současný stav je staticky přečtený; starší provedené kontroly mají vlastní původní SHA a rozsah. Nové demografické položky nebyly tímto během vykonány.

<a id="symbol-ef62f4606fc91053"></a>

### `update_profile`

**ID:** `SYMBOL-ef62f4606fc91053` · **Zdroj:** `backend/routers/profile.py:273–314`.

```python
async def update_profile(
    body: ProfileUpdateRequest,
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
```

**Účel:** Částečně uloží vlastní pacientský profil, případně založí jeho první řádek.

**Vstupy:** Validovaný ProfileUpdateRequest, přihlášený current_user a requestová AsyncSession. Nové demografické enumy nebo null jsou běžná aktualizovatelná pole.

**Výstup:** ProfileResponse po commitu a refreshi; response obsahuje také sex a pregnancy_status.

**Postup a větve:** Nastaví db.info["profile_history_source"]="api_profile"; vybere nebo založí vlastní profil. model_dump(exclude_unset=True) zachová rozdíl nezasláno/null. Preference zvlášť merguje a flag_modified; ostatní atributy včetně null přiřadí, updated_at nastaví UTC, commit, refresh, log a mapper.

**Vedlejší účinky:** Zápis nebo založení profilu a commit; ORM listener může doplnit pouze svá sledovaná historická pole. Datované váhové/HbA1c body nevkládá a darovací souhlas neuděluje. Log vypisuje jména ostatních změněných polí; preference z update_data předtím vyjme.

**Chyby a meze:** Žádný zdejší optimistic version nebo row lock neřeší souběžné založení/změnu; unique konflikt či jiná DB chyba propaguje. Chyba refresh/log/response po commitu není důkaz neuložení. Obě nové demografické položky nejsou ve sledovaném seznamu historie 11 a mezi sebou se společně neověřují.

**Volající a souvislosti:** PUT /api/v1/profile přes main a ProfileApiClient.updateProfile. Profilový model, mapper a globální K9 listener jsou návazné části, mobilní stránka má navíc své místní kroky.

**Čas a souběh:** I prázdný request může založit profil a vždy nastaví nový updated_at. Session.info štítek přetrvá do konce této session. Nové výzkumné čtení může vzít právě uloženou hodnotu; dříve zmrazená pásma dárce a již připravené balíčky tento PUT nepřepisuje.

**Pole a ověření:** [Přesná pole a validační rozdíly](profil-pole-a-validace.md). Současný stav je staticky přečtený; starší provedené kontroly mají vlastní původní SHA a rozsah. Nové demografické položky nebyly tímto během vykonány.

## `backend/routers/health_readings.py` — celý modul

<a id="symbol-870a6b1524b47da9"></a>

### `ReadingCreate`

Identita `SYMBOL-870a6b1524b47da9`.

```python
ReadingCreate(FiniteFloatModel)
```

Společný požadavek nového datovaného měření: measured_at s časovým pásmem, konečné value, nepovinná poznámka a povinný klíč proti opakování.

**Účinky, chyby a čas:** Poznámka má nejvýše 500 znaků, klíč nejvýše 36; nemá minimum délky ani kontrolu UUID. Samotný rodič neurčuje fyziologický rozsah, stáří nebo budoucnost měření.

**Návaznosti a ověření:** Specializují Hba1cCreate a WeightCreate; neplést s nedatovaným profilem.

<a id="symbol-ca37e1627181b96a"></a>

### `ReadingUpdate`

Identita `SYMBOL-ca37e1627181b96a`.

```python
ReadingUpdate(FiniteFloatModel)
```

Společný dílčí požadavek opravy času, hodnoty nebo poznámky měření.

**Účinky, chyby a čas:** Pole jsou nepovinná a dovolí null; handler ale null přeskočí. Prázdná poznámka je odeslatelný řetězec a tím lze její obsah vyčistit. Klíč opakování se nemění.

**Návaznosti a ověření:** Číselné meze doplňují specializace; konečnost chrání FiniteFloatModel.

<a id="symbol-82db7376bd040ad2"></a>

### `Hba1cCreate`

Identita `SYMBOL-82db7376bd040ad2`.

```python
Hba1cCreate(ReadingCreate)
```

Nový historický HbA1c přijímá v procentech DCCT včetně hranic 3 a 20.

**Účinky, chyby a čas:** Dědí čas s pásmem, poznámku a klíč proti opakování. Číslo v mmol/mol se samo nepřevádí; například 51 je mimo rozsah.

**Návaznosti a ověření:** Meze odpovídají deklarovanému ORM constraintu; nejde o referenční laboratorní interval ani doporučený cíl.

<a id="symbol-0c0a10053b558946"></a>

### `Hba1cUpdate`

Identita `SYMBOL-0c0a10053b558946`.

```python
Hba1cUpdate(ReadingUpdate)
```

Při opravě HbA1c v procentech omezí přítomné číslo na 3–20.

**Účinky, chyby a čas:** Null přijme schéma, ale handler jej ignoruje. Chybná hodnota se odmítne před databázovou změnou.

**Návaznosti a ověření:** Používá update_hba1c; dědí pravidla poznámky a času.

<a id="symbol-106e3e76bf408642"></a>

### `WeightCreate`

Identita `SYMBOL-106e3e76bf408642`.

```python
WeightCreate(ReadingCreate)
```

Nová datovaná váha přijímá konečnou hodnotu 20–300 kg včetně hranic.

**Účinky, chyby a čas:** Čas a klíč proti opakování jsou povinné, údaj není přepočtem BMI. Rozsah odráží databázové omezení vstupu.

**Návaznosti a ověření:** Používá create_weight; shoda rozsahů a odmítnutí času bez pásma ověřeny.

<a id="symbol-691360c6c1f30456"></a>

### `WeightUpdate`

Identita `SYMBOL-691360c6c1f30456`.

```python
WeightUpdate(ReadingUpdate)
```

Dílčí oprava váhy chrání číselnou hodnotu rozsahem 20–300 kg.

**Účinky, chyby a čas:** Nevyplněné ani explicitně null pole samo neodstraní starou hodnotu; smazání má samostatnou operaci.

**Návaznosti a ověření:** Používá update_weight; sdílí změnu času a poznámky.

<a id="symbol-0020b98da0dd343d"></a>

### `ReadingRead`

Identita `SYMBOL-0020b98da0dd343d`.

```python
ReadingRead(BaseModel)
```

Odpověď obsahuje serverové id, čas measured_at jako řetězec ISO, hodnotu a poznámku.

**Účinky, chyby a čas:** Neobsahuje idempotency_key, is_deleted ani change_seq; není plným synchronizačním záznamem.

**Návaznosti a ověření:** Vrací ji POST, PATCH a seznam obou druhů měření.

<a id="symbol-89174e5394dd09ab"></a>

### `_to_read`

Identita `SYMBOL-89174e5394dd09ab`.

```python
_to_read(r) -> ReadingRead
```

Převede ORM měření na odpověď a čas serializuje přímo přes isoformat.

**Účinky, chyby a čas:** Nevynucuje novou jednotku ani časové pásmo a neoznačí smazaný řádek. Proto opakovaný POST může vrátit stejný tvar i u již smazaného záznamu.

**Návaznosti a ověření:** Společný pomocník pro HbA1c a váhu; původní funkce vykonána nad oběma modely.

<a id="symbol-8e474076cbb752f9"></a>

### `_profile_copy_matches`

Identita `SYMBOL-8e474076cbb752f9`.

```python
_profile_copy_matches(profile: UserProfile, deleted, kind: str) -> bool
```

Odhadne, zda profil obsahuje kopii právě mazaného bodu: u váhy porovná číslo, u HbA1c navíc možné kalendářní datum daného okamžiku.

**Účinky, chyby a čas:** Používá math.isclose s abs_tol=1e-6 a výchozím rel_tol=1e-9. U HbA1c naivní čas chápe jako UTC a připustí data od UTC−12 hodin do UTC+14 hodin včetně. Chybějící číslo nebo datum shodu vyloučí.

**Návaznosti a ověření:** Neukládá původ hodnoty: ručně zadané stejné číslo ve vhodný den může považovat za kopii. Heuristiku a její limity vysvětluje technická kapitola; větve ověřeny.

<a id="symbol-8f2bc5eed483fed0"></a>

### `_refresh_profile_cache`

Identita `SYMBOL-8f2bc5eed483fed0`.

```python
_refresh_profile_cache(db: AsyncSession, model, user_id: int, kind: str, deleted=None) -> None
```

Vybere nejnovější nesmazaný bod daného uživatele a druhu a přepíše jeho kopii v profilu; chybějící profil založí.

**Účinky, chyby a čas:** Výběr řadí jen measured_at sestupně bez druhého klíče. HbA1c kopíruje číslo i datum, váha číslo; updated_at nastaví UTC. Není-li žádný bod, maže jen při prvním smazání a shodě pomocníku; jinak profil nechá. Commit nechává volajícímu.

**Návaznosti a ověření:** Volá se po vložení, opravě i smazání. I vložení staršího bodu obnoví nejnovější historickou hodnotu přes odlišný ruční profilový údaj. Testy pokrývají fallback, zachování odlišné hodnoty i opakované smazání.

<a id="symbol-2a23f38356c98813"></a>

### `_create`

Identita `SYMBOL-2a23f38356c98813`.

```python
_create(model, kind: str, body: ReadingCreate, db: AsyncSession, user_id: int) -> ReadingRead
```

Pro kombinaci uživatel a idempotency_key nejprve hledá existující řádek. Při opakování vrací původní odpověď bez přepsání hodnoty a bez dalšího commitu.

**Účinky, chyby a čas:** Vyhledává i smazané řádky a neobnoví je. Nový bod přidá, flushne, aktualizuje profil, commitne a refreshne. Unikátnost modelu chrání dvojici, ale souběžná kolize nemá vlastní obsluhu chyby.

**Návaznosti a ověření:** Volají oba POST handlery. Úspěšný nový zápis loguje id i číselnou hodnotu; lokální log není zde nahrazen pacientským auditem.

<a id="symbol-a49847f95e3384ec"></a>

### `_list`

Identita `SYMBOL-a49847f95e3384ec`.

```python
_list(model, from_date, to_date, db: AsyncSession, user_id: int, limit: int=1000) -> list[ReadingRead]
```

Vybere nesmazaná měření přihlášeného uživatele v nepovinném časovém intervalu s oběma hranicemi včetně.

**Účinky, chyby a čas:** SQL vezme nejnovějších limit bodů sestupně, poté výsledek obrátí do vzestupného pořadí. Výchozí limit 1000 není v obalových HTTP operacích parametr. Stejné časy nemají druhotné řazení; prázdný výběr je prázdný seznam.

**Návaznosti a ověření:** Důležité pro obnovu historie do telefonu; neznamená načtení neomezené historie ani všech smazaných položek.

<a id="symbol-81017adf05978b76"></a>

### `_update`

Identita `SYMBOL-81017adf05978b76`.

```python
_update(model, kind: str, reading_id: int, body: ReadingUpdate, db: AsyncSession, user_id: int) -> ReadingRead
```

Vyhledá bod podle id a vlastníka a změní každé nenulové zaslané pole.

**Účinky, chyby a čas:** Cizí/chybějící id vede na 404. Vyhledávání zahrnuje tombstone: smazaný bod lze změnit, ale zůstane smazaný. Nastaví updated_at, flushne, obnoví profil z aktivní historie, commitne a vrátí odpověď. Null poznámku nemaže; prázdný řetězec ano.

**Návaznosti a ověření:** Oprava času může změnit, který bod je nejnovější. Izolovaně ověřena vazba na profil i neobnovení smazaného bodu.

<a id="symbol-050ddb99c4039bec"></a>

### `_delete`

Identita `SYMBOL-050ddb99c4039bec`.

```python
_delete(model, kind: str, reading_id: int, db: AsyncSession, user_id: int) -> None
```

Označí vlastní bod jako smazaný a posune updated_at pro přenos změny synchronizací.

**Účinky, chyby a čas:** Cizí/chybějící id je 404. Po flush obnoví profil; při opakovaném mazání nepředá bod jako kandidáta na vyčištění poslední kopie. Commit provede i opakovaně. Pokud zůstává jiná aktivní historie, její nejnovější hodnota se stále zkopíruje.

**Návaznosti a ověření:** Fyzický řádek zůstává. Skutečný přenos tombstone mezi zařízeními je jiná vrstva a tento test ho neověřuje.

<a id="symbol-3b1c71a8cab7e60d"></a>

### `create_hba1c`

Identita `SYMBOL-3b1c71a8cab7e60d`.

```python
create_hba1c(body: Hba1cCreate, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> ReadingRead
```

Přijme nový záznam HbA1c v % pro přihlášeného uživatele a předá konkrétní model společnému _create.

**Účinky, chyby a čas:** Registrace POST nastavuje status 201 i pro vrácení dřívějšího idempotentního výsledku; starší komentář o 200 není deklarací současné route. Explicitní souhlasový zámek je care_analytics podle aktuální konfigurace.

**Návaznosti a ověření:** Účinky, deduplikace a aktualizace profilu viz _create; v izolovaném testu je samotné vyhodnocení souhlasu nahrazené.

<a id="symbol-c6bc291830763b33"></a>

### `list_hba1c`

Identita `SYMBOL-c6bc291830763b33`.

```python
list_hba1c(from_date: Optional[datetime]=Query(None), to_date: Optional[datetime]=Query(None), db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> list[ReadingRead]
```

Vrátí seznam HbA1c vlastního účtu, s volitelnými from_date a to_date, přes společný _list.

**Účinky, chyby a čas:** Ověřuje přihlášení; route nemá explicitní consent gate. Přijímá obecné datetime filtry, ne AwareDatetime, a nezveřejňuje změnu limitu 1000.

**Návaznosti a ověření:** Odpověď je časově vzestupná po výběru nejnovějších bodů; nejsou v ní tombstones.

<a id="symbol-2329fa690b15533c"></a>

### `update_hba1c`

Identita `SYMBOL-2329fa690b15533c`.

```python
update_hba1c(reading_id: int, body: Hba1cUpdate, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> ReadingRead
```

Předá id vlastního bodu HbA1c a specializované schéma opravy společnému _update.

**Účinky, chyby a čas:** PATCH má explicitní zámek care_analytics; úspěch vrací upravený ReadingRead, cizí či neexistující id 404. Oprava hodnoty není vymazání.

**Návaznosti a ověření:** Vazba na profil, prázdná poznámka a smazané řádky jsou popsány u společného handleru.

<a id="symbol-100e31d34c844f42"></a>

### `delete_hba1c`

Identita `SYMBOL-100e31d34c844f42`.

```python
delete_hba1c(reading_id: int, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> None
```

Smaže vlastní bod HbA1c prostřednictvím _delete; route deklaruje odpověď 204 bez obsahu.

**Účinky, chyby a čas:** Má přihlášení, nemá explicitní souhlasový zámek, aby cesta ven zůstala dostupná. Opakované smazání existujícího řádku je možné.

**Návaznosti a ověření:** Handler ověřen přímo; při registraci v testu je výslovně vypnutá inference response_model pro 204 kvůli místní FastAPI. HTTP odpověď ani autentizace nejsou tímto během doloženy.

<a id="symbol-b8aa5118d096ec00"></a>

### `create_weight`

Identita `SYMBOL-b8aa5118d096ec00`.

```python
create_weight(body: WeightCreate, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> ReadingRead
```

Přijme nový záznam váhy v kg pro přihlášeného uživatele a předá konkrétní model společnému _create.

**Účinky, chyby a čas:** Registrace POST nastavuje status 201 i pro vrácení dřívějšího idempotentního výsledku; starší komentář o 200 není deklarací současné route. Explicitní souhlasový zámek je care_analytics podle aktuální konfigurace.

**Návaznosti a ověření:** Účinky, deduplikace a aktualizace profilu viz _create; v izolovaném testu je samotné vyhodnocení souhlasu nahrazené.

<a id="symbol-8d6c3cf4f3c7c65e"></a>

### `list_weight`

Identita `SYMBOL-8d6c3cf4f3c7c65e`.

```python
list_weight(from_date: Optional[datetime]=Query(None), to_date: Optional[datetime]=Query(None), db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> list[ReadingRead]
```

Vrátí seznam váhy vlastního účtu, s volitelnými from_date a to_date, přes společný _list.

**Účinky, chyby a čas:** Ověřuje přihlášení; route nemá explicitní consent gate. Přijímá obecné datetime filtry, ne AwareDatetime, a nezveřejňuje změnu limitu 1000.

**Návaznosti a ověření:** Odpověď je časově vzestupná po výběru nejnovějších bodů; nejsou v ní tombstones.

<a id="symbol-a0020881662b29b3"></a>

### `update_weight`

Identita `SYMBOL-a0020881662b29b3`.

```python
update_weight(reading_id: int, body: WeightUpdate, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> ReadingRead
```

Předá id vlastního bodu váhy a specializované schéma opravy společnému _update.

**Účinky, chyby a čas:** PATCH má explicitní zámek care_analytics; úspěch vrací upravený ReadingRead, cizí či neexistující id 404. Oprava hodnoty není vymazání.

**Návaznosti a ověření:** Vazba na profil, prázdná poznámka a smazané řádky jsou popsány u společného handleru.

<a id="symbol-51846a6940b1dc97"></a>

### `delete_weight`

Identita `SYMBOL-51846a6940b1dc97`.

```python
delete_weight(reading_id: int, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> None
```

Smaže vlastní bod váhy prostřednictvím _delete; route deklaruje odpověď 204 bez obsahu.

**Účinky, chyby a čas:** Má přihlášení, nemá explicitní souhlasový zámek, aby cesta ven zůstala dostupná. Opakované smazání existujícího řádku je možné.

**Návaznosti a ověření:** Handler ověřen přímo; při registraci v testu je výslovně vypnutá inference response_model pro 204 kvůli místní FastAPI. HTTP odpověď ani autentizace nejsou tímto během doloženy.

## `backend/routers/blood_pressure.py` — celý modul

<a id="symbol-382d2eb28430ab93"></a>

### `BPCreate`

Identita `SYMBOL-382d2eb28430ab93`.

```python
BPCreate(BaseModel)
```

Požadavek nového tlaku nese čas s pásmem, systolický tlak 80–250 mmHg, diastolický 40–150, nepovinný puls 30–220/min, stranu, polohu, poznámku a klíč opakování.

**Účinky, chyby a čas:** Tlak a puls jsou celočíselné vstupy. Délky arm/position/note/key jsou 10/20/500/36 znaků; strana a poloha nejsou enum. Klíč může být i prázdný. Dvojice tlaků má zvláštní validátor.

**Návaznosti a ověření:** Jde o rozsah zápisu, ne normální tlak. Čas nemá omezení na posledních 30 dní jako mobilní kalendář.

<a id="symbol-990cc3ebbe3af618"></a>

### `BPCreate.systolic_gt_diastolic`

Identita `SYMBOL-990cc3ebbe3af618`.

```python
systolic_gt_diastolic(cls, v, info)
```

Při validaci diastolického tlaku porovná již dostupný validovaný systolický tlak a vyžaduje diastolický přísně nižší.

**Účinky, chyby a čas:** Shodná nebo vyšší hodnota vyvolá validační chybu. Pokud systolický předchozí validací neprošel, chybí v info.data a jeho chybu řeší schéma.

**Návaznosti a ověření:** Oprava PATCH používá vlastní kontrolu výsledné dvojice, protože může poslat pouze jednu složku.

<a id="symbol-46369554d43c01ce"></a>

### `BPUpdate`

Identita `SYMBOL-46369554d43c01ce`.

```python
BPUpdate(BaseModel)
```

Požadavek opravy nabízí nepovinný čas, systolický a diastolický tlak, puls a poznámku se stejnými individuálními mezemi.

**Účinky, chyby a čas:** Arm, position a klíč opakování v tomto schématu nejsou. Null schema přijme, ale handler starou hodnotu ponechá. Samotná dvojice se kontroluje až spolu s uloženým řádkem.

**Návaznosti a ověření:** Používá update_bp; údaj puls nelze touto implementací smazat explicitním null.

<a id="symbol-1b44e5ce1d332e76"></a>

### `BPRead`

Identita `SYMBOL-1b44e5ce1d332e76`.

```python
BPRead(BaseModel)
```

Odpověď představuje id, čas ISO, dvojici tlaků, puls, stranu, polohu, poznámku a strojovou kategorii classification.

**Účinky, chyby a čas:** Kategorie není uloženým diagnostickým závěrem: při čtení se znovu vypočítá. Tombstone, klíč opakování a změnová sekvence zde chybí.

**Návaznosti a ověření:** Vytváří _to_read pro seznam, vložení i opravu.

<a id="symbol-caf91c036c5be20f"></a>

### `_classify`

Identita `SYMBOL-caf91c036c5be20f`.

```python
_classify(sys: int, dia: int) -> str
```

Zařadí dvojici tlaku od nejvyšší větve: systolický ≥140 nebo diastolický ≥90 → hypertension2; jinak ≥130 nebo ≥80 → hypertension1; jinak systolický ≥120 → elevated; jinak normal.

**Účinky, chyby a čas:** Vyšší složka rozhoduje pomocí nebo; pořadí větví je podstatné. Funkce nekontroluje rozsah ani vztah složek, jen vrací strojový řetězec.

**Návaznosti a ověření:** Samostatné jednorázové třídění není diagnóza. Všechny hrany větví ověřeny; externí klinická podpora se posuzuje odděleně v medicínské kartě.

<a id="symbol-4f4013cd739e55bb"></a>

### `_to_read`

Identita `SYMBOL-4f4013cd739e55bb`.

```python
_to_read(r: BloodPressureReading) -> BPRead
```

Kopíruje tlakovou řádku do BPRead, čas serializuje isoformat a kategorii doplní _classify.

**Účinky, chyby a čas:** Neprovádí převod mmHg, pulsu ani korekci času; smazaný řádek nijak neoznačí.

**Návaznosti a ověření:** Společné zobrazení odpovědi pro API; konkrétní mobilní barvu určuje další vrstva.

<a id="symbol-73ac55c4fb5cc187"></a>

### `create_bp`

Identita `SYMBOL-73ac55c4fb5cc187`.

```python
create_bp(body: BPCreate, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> BPRead
```

Hledá vlastní řádek se stejným klíčem opakování a existující vrátí beze změny; jinak založí měření, commitne a obnoví objekt.

**Účinky, chyby a čas:** Dedup zahrnuje i smazané řádky a neobnovuje je. Registrovaný POST má 201; opakování nemění v handleru status. Unikátní modelový klíč nemá vlastní obsluhu závodu souběžných požadavků. Log nového měření obsahuje obě čísla tlaku.

**Návaznosti a ověření:** Na rozdíl od HbA1c/váhy nepřepisuje profil a nemá explicitní consent gate v tomto modulu. Přihlášení společné všem operacím zůstává.

<a id="symbol-95908db4fffd46bc"></a>

### `list_bp`

Identita `SYMBOL-95908db4fffd46bc`.

```python
list_bp(from_date: Optional[datetime]=Query(None), to_date: Optional[datetime]=Query(None), db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> list[BPRead]
```

Vybere vlastní nesmazané tlaky s nepovinnými časovými hranicemi včetně.

**Účinky, chyby a čas:** Vrací nejnovějších nejvýše 1000 řádků časově sestupně, bez druhotného řazení a bez veřejného stránkování. To se liší od vzestupné odpovědi HbA1c/váhy.

**Návaznosti a ověření:** Prázdný seznam neznamená nulový tlak. Časové filtry jsou obecné datetime; skutečný HTTP přenos neproveden.

<a id="symbol-a16e1e01e9032481"></a>

### `update_bp`

Identita `SYMBOL-a16e1e01e9032481`.

```python
update_bp(bp_id: int, body: BPUpdate, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> BPRead
```

Načte vlastní řádek včetně případného tombstone a složí výslednou dvojici tlaku ze změněných a původních hodnot.

**Účinky, chyby a čas:** Pokud diastolický není nižší, vrátí 422 ještě před změnou libovolného pole. Jinak přiřadí nenulová pole, updated_at UTC, commit a refresh. Null poznámku ani puls nevymaže; prázdná poznámka ano. Cizí či chybějící id je 404.

**Návaznosti a ověření:** Oprava tombstone jej neobnoví. Test 130/80 + pouze dia=135 doložil odmítnutí bez změny poznámky.

<a id="symbol-c7c4b31ae392fed9"></a>

### `delete_bp`

Identita `SYMBOL-c7c4b31ae392fed9`.

```python
delete_bp(bp_id: int, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> None
```

Označí vlastní měření is_deleted=True a nastaví updated_at pro synchronizaci smazání.

**Účinky, chyby a čas:** Řádek fyzicky zůstává; opakované volání posune čas a commitne znovu. Cizí nebo neexistující id je 404. Route deklaruje 204 bez obsahu.

**Návaznosti a ověření:** Neprovádí přepočet profilu. Direct-handler test nepokrývá skutečné HTTP ani přenos změnovým feedem; testovací přizpůsobení registrace 204 je evidováno.

Aktuální zdrojové snímky přezkoumané 25. října 2026: `backend/routers/profile.py` SHA-256 `4dfa8df78637a4d55cf375527aaa42bfc54a7aad3baab6a2ebf3c2a44ce715d6`. Původní vykonané důkazy si zachovávají vlastní otisk a časový rozsah.
