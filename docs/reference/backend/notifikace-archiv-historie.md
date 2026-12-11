# Reference serverového archivu upozornění

Vlastník oblasti: backend a upozornění. Zdrojový přezkum aktuálního pracovního kódu 24. 10. 2026. Devět původních ID včetně schémat a privátních helperů. [Technické návaznosti](../../technika/notifikace-archiv-historie.md) · [API](../../api/operace/notifications.md). Nové runtime/SQL případy: žádné. Byte offsety jsou UTF-8 nad původním textem, koncový offset je výlučný.

<a id="SYMBOL-aecbd31669bd8941"></a>
## `NotificationLogIn`

ID `SYMBOL-aecbd31669bd8941`, druh `class`. Zdroj `backend/routers/notifications.py:43–57`, SHA256 `2b85f732fd37b885a20c8d75add066ed58c24e8d257cdd86cdf6349edd37c806`, byte rozsah `[1750,2545)`.

```python
class NotificationLogIn(FiniteFloatModel):
```

**Účel.** Vymezuje klientský záznam notifikace pro archiv a pozdější vyhodnocení; nevyžaduje důkaz doručení.

**Vstupy a předpoklady.** Povinný type:str bez min/max Field; fired_at optional plain str; nullable cgm_value/trend/predicted_value/threshold float a extra dict[str,Any]. Volitelný title max 4000, body max 8000, channel_id max 60, client_notification_id a idempotency_key max 64, is_actionable bool.

**Výstup a návrat.** Pydantic vstupní model pro POST /notifications/log.

**Postup a pravidla.** Dědí FiniteFloatModel s allow_inf_nan=False pro deklarovaná float pole. Nemá vlastní validátory rozsahu glykémie, typu notifikace, ISO času nebo vazby client ID na skutečnou lokální notifikaci. Extra je obecný slovník Any, nikoli ověřené schéma metrik nebo textu.

**Vedlejší účinky.** Validace v paměti; nešifruje ani neukládá.

**Chyby a null.** Typové/délkové/finite validační chyby odmítnou request před route. Prázdný type není min_length omezen. Z finite základny nelze tvrdit validaci významu nebo veškerých vnořených Any hodnot.

**Skuteční volající.** log_notification jako body. Čtené mobilní background a post-meal callery posílají type/metriky/extra bez title/body/idempotency_key.

**Čas a souběh.** Fired_at je deklarovaný řetězec bez timezone/freshness validace; skutečný parsing a fallback řeší route.

**Závislosti.** FiniteFloatModel;Pydantic Field;log_notification.

Event role: žádná; důkaz je statický, tato funkce/model nebyly spuštěny.

<a id="SYMBOL-fedbb91f112aa492"></a>
## `NotificationLogOut`

ID `SYMBOL-fedbb91f112aa492`, druh `class`. Zdroj `backend/routers/notifications.py:60–68`, SHA256 `2b85f732fd37b885a20c8d75add066ed58c24e8d257cdd86cdf6349edd37c806`, byte rozsah `[2548,2816)`.

```python
class NotificationLogOut(BaseModel):
```

**Účel.** Vymezuje základní výstup archivu používaný pro vyhodnocení.

**Vstupy a předpoklady.** Povinné id:int,type:str,fired_at:str; nullable cgm_value,trend,predicted_value,threshold a outcome.

**Výstup a návrat.** Pydantic základní model; samotné GET /log vrací list těchto položek.

**Postup a pravidla.** Deklaruje pole bez vlastní transformační funkce, outcome enumu nebo numerických mezí. Text a provozní metadata sem nepatří, jsou v potomku HistoryItem.

**Vedlejší účinky.** Pouze serializace modelu v paměti.

**Chyby a null.** Obecné modelové chyby; není zde FiniteFloatModel ani vlastní output finite guard. Fired_at text není datetime validátor.

**Skuteční volající.** list_notifications vytváří model a NotificationHistoryItem z něj dědí.

**Čas a souběh.** ISO řetězec sestaví caller z uloženého fired_at; pole neprokazuje čas skutečného doručení nebo přečtení.

**Závislosti.** Pydantic BaseModel;list_notifications;NotificationHistoryItem.

Event role: žádná; důkaz je statický, tato funkce/model nebyly spuštěny.

<a id="SYMBOL-8830e1e0dee0838d"></a>
## `NotificationHistoryItem`

ID `SYMBOL-8830e1e0dee0838d`, druh `class`. Zdroj `backend/routers/notifications.py:71–81`, SHA256 `2b85f732fd37b885a20c8d75add066ed58c24e8d257cdd86cdf6349edd37c806`, byte rozsah `[2819,3266)`.

```python
class NotificationHistoryItem(NotificationLogOut):
```

**Účel.** Rozšiřuje základní archivní položku o čitelný text a provozní metadata.

**Vstupy a předpoklady.** Zděděná pole NotificationLogOut; optional title/body/channel_id/client_notification_id/is_actionable/extra/evaluated_at/created_at.

**Výstup a návrat.** Pydantic položka v NotificationHistoryPage.items.

**Postup a pravidla.** Pouze deklarace nullable polí. Dešifrování provádí notification_history před konstrukcí, nikoli model. evaluated_at a created_at jsou plain str bez vlastních časových validátorů.

**Vedlejší účinky.** Objekt odpovědi v paměti; neposílá systémovou notifikaci.

**Chyby a null.** Null title/body je platný a může znamenat chybějící vstup, selhání encryption, scrub retence nebo legacy stav. Decrypt helper může při chybě vrátit původní ciphertext, model to nerozliší od textu.

**Skuteční volající.** notification_history sestavuje z DB řádků; nenalezen aktivní mobilní HTTP caller GET history v prohledaném vlastním kódu.

**Čas a souběh.** Created_at je serverová kotva příjmu, fired_at může pocházet z klienta, evaluated_at je čas pozdějšího vyhodnocení; žádné z těchto polí není ACK.

**Závislosti.** NotificationLogOut;BaseModel;notification_history;utils.field_crypto.decrypt_str.

Event role: žádná; důkaz je statický, tato funkce/model nebyly spuštěny.

<a id="SYMBOL-22c9de9490bfedf9"></a>
## `NotificationHistoryPage`

ID `SYMBOL-22c9de9490bfedf9`, druh `class`. Zdroj `backend/routers/notifications.py:84–89`, SHA256 `2b85f732fd37b885a20c8d75add066ed58c24e8d257cdd86cdf6349edd37c806`, byte rozsah `[3269,3416)`.

```python
class NotificationHistoryPage(BaseModel):
```

**Účel.** Vymezuje stránku historie s celkovým počtem a informací o dalším offsetu.

**Vstupy a předpoklady.** items List[NotificationHistoryItem],total,limit,offset int a has_more bool, vše povinné.

**Výstup a návrat.** Pydantic obálka GET /notifications/history.

**Postup a pravidla.** Sama nic nepočítá; endpoint předá items a has_more=(offset+len(items))<total. Nemá cursor nebo zámek snapshotu.

**Vedlejší účinky.** Pouze model v paměti.

**Chyby a null.** Obecná validace typů; model neověřuje vzájemnou konzistenci total/limit/items. Prázdná stránka je přípustná.

**Skuteční volající.** notification_history jako explicitní konstruktor i response_model.

**Čas a souběh.** Count a page vznikají ze dvou dotazů, takže pod souběžnými změnami nemusí tvořit stejný snapshot. Offset není potvrzení zpracovaných nebo přečtených notifikací.

**Závislosti.** BaseModel;NotificationHistoryItem;notification_history.

Event role: žádná; důkaz je statický, tato funkce/model nebyly spuštěny.

<a id="SYMBOL-5b1fada9e916bebd"></a>
## `_clip`

ID `SYMBOL-5b1fada9e916bebd`, druh `function`. Zdroj `backend/routers/notifications.py:92–99`, SHA256 `2b85f732fd37b885a20c8d75add066ed58c24e8d257cdd86cdf6349edd37c806`, byte rozsah `[3419,3682)`.

```python
def _clip(value: Optional[str]) -> Optional[str]:
```

**Účel.** Normalizuje volitelný archivovaný text a omezí délku před encryption.

**Vstupy a předpoklady.** Optional[str] value;MAX_TEXT_CHARS=2000.

**Výstup a návrat.** None pro None/prázdný po trim, jinak první 2000 znaků stripnutého textu.

**Postup a pravidla.** None vrátí, jinak strip; prázdný→None, neprázdný→slice[:2000]. Tím je uložená mez přísnější než raw request title 4000/body 8000.

**Vedlejší účinky.** Jen řetězec v paměti; žádný zápis/log.

**Chyby a null.** Vlastní přímý nesprávný typ může selhat na strip nebo slicing. HTTP validace typu je před callerem. Nevrací indikátor truncation.

**Skuteční volající.** log_notification pro title a body před _encrypt_text.

**Čas a souběh.** Bez času; nepřepisuje starší existující idempotentní záznam, protože duplicate větev skončí dříve.

**Závislosti.** MAX_TEXT_CHARS;str.strip/slice.

Event role: žádná; důkaz je statický, tato funkce/model nebyly spuštěny.

<a id="SYMBOL-e8508f27baa6147c"></a>
## `_encrypt_text`

ID `SYMBOL-e8508f27baa6147c`, druh `function`. Zdroj `backend/routers/notifications.py:102–118`, SHA256 `2b85f732fd37b885a20c8d75add066ed58c24e8d257cdd86cdf6349edd37c806`, byte rozsah `[3685,4514)`.

```python
def _encrypt_text(value: Optional[str]) -> Optional[str]:
```

**Účel.** Pokusí se zašifrovat neprázdný normalizovaný text a při vybraných chybách dovolí záznam bez textu.

**Vstupy a předpoklady.** Optional[str] value po _clip;utils.field_crypto.encrypt_str.

**Výstup a návrat.** Optional[str] ciphertext;None při None nebo zachyceném encryption selhání.

**Postup a pravidla.** None ihned vrátí. Jinak encrypt_str; FieldCryptoError/ValueError/TypeError zachytí, zaloguje jen typ v notifications.text_encrypt_failed a vrátí None. Nepřepne na plaintext uložení.

**Vedlejší účinky.** Fernet operace v paměti a error log při selhání; samo neprovádí DB commit.

**Chyby a null.** Jiné typy výjimek mohou propagovat. Chybějící/neplatný klíč je součástí zachycených větví, actual config/key nebyl čten. Selhání textu není automaticky selhání celého archivu.

**Skuteční volající.** log_notification samostatně pro title a body.

**Čas a souběh.** Žádný retry/backfill textu. Replay téhož idempotency_key vrací existující ID před encryption, takže chybějící text neopraví.

**Závislosti.** encrypt_str;FieldCryptoError;logger.error;_clip u callera.

Event role: žádná; důkaz je statický, tato funkce/model nebyly spuštěny.

<a id="SYMBOL-dec0ea68804d38da"></a>
## `log_notification`

ID `SYMBOL-dec0ea68804d38da`, druh `async-function`. Zdroj `backend/routers/notifications.py:122–189`, SHA256 `2b85f732fd37b885a20c8d75add066ed58c24e8d257cdd86cdf6349edd37c806`, byte rozsah `[4599,7241)`.

```python
async def log_notification(
    body: NotificationLogIn,
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
```

Dekorátory: `router.post("/log", status_code=201, summary="N5: zaloguj vyvolanou notifikaci")`.

**Účel.** Archivuje autentizované klientské tvrzení o notifikaci a deduplikuje volitelný klientský klíč.

**Vstupy a předpoklady.** NotificationLogIn body,current_user auth,AsyncSession db;identity je user+trimnutý idempotency_key nebo bez klíče.

**Výstup a návrat.** Dict id a duplicate bool, u nového i duplicate výsledku HTTP 201 podle dekorátoru. Nevrací potvrzení doručení nebo přečtení.

**Postup a pravidla.** Fired nastaví na now UTC; truthy fired_at parsuje fromisoformat, při ValueError/TypeError ponechá now. Idem strip/slice64/prázdnýNone. S klíčem nejdříve SELECT ID; existence ihned vrátí duplicate bez porovnání body. Jinak vytvoří row s type[:40], metrikami/extra beze změny, clipped encrypted title/body a metadata orNone, add/commit. IntegrityError rollback; pokud idem existuje znovu SELECTne ID a nalezený vrátí jako duplicate, jinak původní chybu vyhodí. Nový row refreshne a vrátí ID.

**Vedlejší účinky.** DB SELECT/insert/commit/refresh, při kolizi rollback+SELECT; encryption může logovat selhání. Extra a typované metriky zůstávají plaintext podle vlastní cesty, text fail-soft může být null.

**Chyby a null.** Invalid ISO se tiše nahradí serverovým now; validní naive nebo budoucí/velmi starý čas se tu nenormalizuje/nekontroluje. DB/refresh a nezachycené encryption chyby propagují. IntegrityError catch neověřuje název constraintu; duplicate je podmíněn následným nalezením stejného user+key.

**Skuteční volající.** POST /api/v1/notifications/log, registrovaný main.py. BackgroundCgmService._logNotification a PostMealCheckService posílají metriky; proactive monitor zapisuje model přímo a route nevolá.

**Čas a souběh.** Bez klíče nejsou stejné hodnoty deduplikovány. Stejný klíč s jiným body nic neaktualizuje. Commit předchází refresh; response chyba po commitu nemusí znamenat chybějící archiv. Přijatý log není OS zobrazení, provider pokus, doručení, kliknutí ani ACK.

**Závislosti.** NotificationLogIn/NotificationLog;_clip/_encrypt_text;SQLAlchemy select/IntegrityError;datetime.fromisoformat;get_current_user/get_db.

Event role: žádná; důkaz je statický, tato funkce/model nebyly spuštěny.

<a id="SYMBOL-ea88c028d7570e76"></a>
## `list_notifications`

ID `SYMBOL-ea88c028d7570e76`, druh `async-function`. Zdroj `backend/routers/notifications.py:197–217`, SHA256 `2b85f732fd37b885a20c8d75add066ed58c24e8d257cdd86cdf6349edd37c806`, byte rozsah `[7384,8077)`.

```python
async def list_notifications(
    limit: int = Query(default=100, ge=1, le=500),
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
```

Dekorátory: `router.get(
    "/log",
    response_model=List[NotificationLogOut],
    summary="N5: poslední notifikace (pro zpětné vyhodnocení)",
)`.

**Účel.** Vrátí omezený základní archiv přihlášeného uživatele bez volného textu.

**Vstupy a předpoklady.** limit Query default 100, ge1, le500;current_user auth;db.

**Výstup a návrat.** List[NotificationLogOut], včetně prázdného seznamu.

**Postup a pravidla.** SELECT NotificationLog podle user_id, ORDER BY fired_at DESC, LIMIT. Pro každého sestaví ISO fired a základní metriky/outcome. Bez decrypt a bez filtru type/since.

**Vedlejší účinky.** Jedno DB čtení a modelové konverze.

**Chyby a null.** DB nebo konverzní/response chyby propagují. Limit/auth validation před route. Nevaliduje, zda uložený outcome odpovídá vyhodnocení nebo záznam doručení.

**Skuteční volající.** GET /api/v1/notifications/log; aktivní vlastní mobilní GET caller nebyl v prohledaném kódu nalezen.

**Čas a souběh.** Shodný fired_at zde nemá id tiebreaker. Čas může být klientský; nejnovější pořadí není pořadí serverových příjmů a endpoint nic neoznačuje jako přečtené.

**Závislosti.** NotificationLog;NotificationLogOut;select;get_current_user/get_db.

Event role: žádná; důkaz je statický, tato funkce/model nebyly spuštěny.

<a id="SYMBOL-b52ae5c4a5c3acf5"></a>
## `notification_history`

ID `SYMBOL-b52ae5c4a5c3acf5`, druh `async-function`. Zdroj `backend/routers/notifications.py:231–293`, SHA256 `2b85f732fd37b885a20c8d75add066ed58c24e8d257cdd86cdf6349edd37c806`, byte rozsah `[8524,10894)`.

```python
async def notification_history(
    limit: int = Query(default=50, ge=1, le=200),
    offset: int = Query(default=0, ge=0),
    since: Optional[str] = Query(
        default=None, description="ISO 8601 — jen notifikace s fired_at >= since"
    ),
    type: Optional[str] = Query(default=None, max_length=40),
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
) -> NotificationHistoryPage:
```

Dekorátory: `router.get(
    "/history",
    response_model=NotificationHistoryPage,
    summary="0063: stránkovaná historie notifikací (vč. textu)",
    description=(
        "Serverová archivace notifikací — obnovitelná na novém telefonu "
        "(lokální historie v SharedPreferences se nepřenáší). Vrací POUZE "
        "notifikace přihlášeného uživatele. Text je v DB šifrovaný a "
        "dešifruje se až tady."
    ),
)`.

**Účel.** Vrátí autentizovanou offset stránku archivu včetně dešifrovaného či legacy textu a metadat.

**Vstupy a předpoklady.** limit default 50/1–200;offset default 0/ge0;since optional ISO text;type optional str max 40;current_user auth;db.

**Výstup a návrat.** NotificationHistoryPage s items,total,limit,offset,has_more.

**Postup a pravidla.** Oba dotazy mají user filter. Truthy since zkusí fromisoformat; ValueError/TypeError ignoruje a časový filtr nepřidá. Truthy type porovná přesně bez trim/lower. Nejprve count, potom page fired DESC,id DESC LIMIT/OFFSET. Sestaví HistoryItem s decrypt_str(title/body), plaintext extra a ISO časovými poli; has_more=(offset+len(items))<total.

**Vedlejší účinky.** Dvě DB čtení, případná dešifrování a error log helperu; žádný zápis, ACK, smazání nebo skutečná notifikace.

**Chyby a null.** Invalid since rozšíří dotaz na historii bez časového filtru, nevrátí chybu. Validní naive since se nenormalizuje. Decrypt legacy vrací vstup, při zachycené token/key chybě také původní hodnotu; ostatní DB/modelové chyby mohou propagovat.

**Skuteční volající.** GET /api/v1/notifications/history; ve skutečně nalezeném mobilním UI je NotificationCenter lokální historie, aktivní vlastní HTTP caller tohoto endpointu nebyl nalezen.

**Čas a souběh.** Count/page nemají zde vlastní uzamčený snapshot; stabilní id tiebreaker nebrání offset posunům při souběžném insertu. Created_at, evaluated_at a fired_at mají rozdílný význam. Null text může být i retence, ne důkaz, že nikdy neexistoval.

**Závislosti.** NotificationLog;NotificationHistoryPage/Item;decrypt_str;SQLAlchemy count/select;datetime.fromisoformat;get_current_user/get_db.

Event role: žádná; důkaz je statický, tato funkce/model nebyly spuštěny.
