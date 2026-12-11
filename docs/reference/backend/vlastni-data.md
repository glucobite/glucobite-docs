# Reference serveru: vlastní data a výmaz účtu

[Technická příručka](../../technika/vlastni-data.md) · [Výmaz a darování](../../technika/vymaz-uctu-a-darovani.md) · [API](../../api/vlastni-data.md) · [Uživatelský postup](../../uzivatel/ucet-a-data.md) · [Reference](../README.md)

Dva celé aktuální zdroje mají **49 vlastních definic** (39 služba a 10 router). Všech 48 dosavadních ID zůstává; jedinou novou definicí je `_stav_darovani_pred_vymazem`. Každá karta odděluje osm významových oblastí. Doplňkových 38 deklarací polí a konstant se nepočítá jako funkce. Aktuální změna byla ověřena čtením zdrojů a historie; aplikace, výmaz ani síťové požadavky nebyly spuštěny. [Platnost vydání](../../zmeny/vydani.md).


Starší odkazy na pomocníky zůstávají dosažitelné; aktuální jména a karty jsou níže.

## Modul `backend/services/data_subject_service.py`

Zdrojový SHA-256: `ef7d5cdaa13400bc92c146c9ea0ad8b1e2b0a1078c1f162b5dcd27e0868c5bb3`.

<a id="symbol-74691065dccf3bf2"></a>
### `OwnedTable`

**ID:** `SYMBOL-74691065dccf3bf2` · **Zdroj:** `backend/services/data_subject_service.py:158–166`.

```python
class OwnedTable:
```

**Účel:** Popisuje jednu výslovně registrovanou skupinu dat vlastněných uživatelem.

**Vstupy:** key, ORM model, scope, přepínače include_in_export a include_in_hard_delete; volitelná vysvětlující note.

**Výsledek:** Neměnný dataclass se šesti poli. Jeho vytvoření samo žádná data nečte.

**Postup:** Záznamy seznamu OWNED_TABLES určují pořadí a rozsah exportu a výmazu; scope rozlišuje přímé vlastnictví, položky jídel a události zásob.

**Vedlejší účinky:** Pouze drží metadata; dotazy a souborové operace provádějí až spotřebitelé registru.

**Chyby a meze:** Nový ORM model se nepřidá automaticky. frozen neověřuje správnost modelu, vazeb nebo hodnoty scope.

**Návaznosti:** _condition, export_all_zip, export_all_json, hard_delete a registry_summary.

**Čas a souběh:** Pořadí registru je podstatné pro mazání dětí před rodiči. Metadata sama nezaručují konzistentní snímek souběžně měněných dat.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-c793103e3256463f"></a>
### `_should_redact`

**ID:** `SYMBOL-c793103e3256463f` · **Zdroj:** `backend/services/data_subject_service.py:339–341`.

```python
def _should_redact(column_name: str) -> bool:
```

**Účel:** Určí podle názvu sloupce, zda má _serialize_row jeho nenulovou hodnotu nahradit značkou redakce; prázdný řetězec není totéž co None.

**Vstupy:** Název ORM sloupce jako řetězec a devět výrazů REDACT_PATTERNS.

**Výsledek:** Bool: zda některý výraz tvoří podřetězec názvu převedeného na malá písmena.

**Postup:** Použije lower a any nad vzory; neporovnává názvy jen úplnou shodou.

**Vedlejší účinky:** Žádné IO ani změna hodnoty; nahrazení provede _serialize_row.

**Chyby a meze:** Neprohledává vnořený JSON nebo text. Podřetězec může zachytit i nesouvisející název, zatímco jinak pojmenovaný citlivý obsah nemusí poznat.

**Návaznosti:** _serialize_row při průchodu skutečnými ORM sloupci.

**Čas a souběh:** Čistý synchronní predikát; nemá časové okno ani vlastní souběhový stav.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-53794575c65115d3"></a>
### `_json_default`

**ID:** `SYMBOL-53794575c65115d3` · **Zdroj:** `backend/services/data_subject_service.py:344–354`.

```python
def _json_default(value):
```

**Účel:** Doplní serializaci typů, které standardní JSON zapisovač neumí přímo.

**Vstupy:** Jedna hodnota předaná přes default v json.dumps.

**Výsledek:** ISO řetězec pro datum/čas, float pro Decimal, značka [binary] pro binární hodnotu, hodnota Enum nebo str pro jiný objekt.

**Postup:** V uvedeném pořadí kontroluje datetime/date, Decimal, bytes/bytearray/memoryview a Enum; nakonec použije str.

**Vedlejší účinky:** Žádné DB ani souborové IO; převádí jen vstup.

**Chyby a meze:** Float může ztratit přesnost Decimal. isoformat nepřevádí čas do UTC. Značka [binary] nepřenáší původní obsah; neobvyklé __str__ nebo převody mohou selhat.

**Návaznosti:** _write_table_entry, _write_table_rows a sestavování JSON částí exportu.

**Čas a souběh:** Determinismus závisí na reprezentaci dodaného objektu; neřeší časové pořadí řádků.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-44b4fa738f8d7f8d"></a>
### `_serialize_row`

**ID:** `SYMBOL-44b4fa738f8d7f8d` · **Zdroj:** `backend/services/data_subject_service.py:357–372`.

```python
def _serialize_row(obj) -> dict:
```

**Účel:** Převede jednu ORM instanci do exportovatelného slovníku se sloupcovou redakcí.

**Vstupy:** Objekt s SQLAlchemy mapováním a jeho aktuální sloupcové hodnoty.

**Výsledek:** Dict názvů a hodnot všech mapovaných sloupců; citlivá nenulová hodnota se změní na [redacted].

**Postup:** Projde obj.__table__.columns, pro každý col.name přečte getattr(obj, name); nenulovou hodnotu citlivého názvu nahradí [redacted], ostatní předá decrypt_json.

**Vedlejší účinky:** Čte atributy a používá dešifrovací helper. Neprochází ORM relationships a sama necommituje.

**Chyby a meze:** Redakce je podle názvu, nikoli obsahu. None zůstává None. Dešifrovací helper může ponechat původní nerozpoznanou obálku; toto není důkaz úspěšného dešifrování každého pole.

**Návaznosti:** DataSubjectService._stream_rows pro ZIP i JSON.

**Čas a souběh:** Zpracuje stav objektu při čtení; neposkytuje izolaci všech tabulek v čase.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-2601ad5dfc7a4fe4"></a>
### `_sha256`

**ID:** `SYMBOL-2601ad5dfc7a4fe4` · **Zdroj:** `backend/services/data_subject_service.py:375–378`.

```python
def _sha256(value: Optional[str]) -> Optional[str]:
```

**Účel:** Vytvoří jednosměrný otisk textového identifikátoru pro audit výmazu.

**Vstupy:** Volitelný řetězec emailu nebo uživatelského jména.

**Výsledek:** None pouze pro None; pro každý řetězec včetně prázdného vrátí hexadecimální SHA-256 jeho UTF-8 bajtů.

**Postup:** Nejprve testuje value is None; potom encode a hashlib.sha256. Prázdný řetězec má běžný neprázdný SHA-256 otisk.

**Vedlejší účinky:** Žádný zápis; otisk později ukládá audit.

**Chyby a meze:** Není to HMAC, náhodný darovací pseudonym ani záruka anonymity. Známé kandidáty lze znovu otisknout.

**Návaznosti:** hard_delete při tvorbě old_value auditu account.deleted.

**Čas a souběh:** Stejný text dává stejný otisk bez časové soli; prázdný text a None jsou odlišeny.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-55d13c423a1e547a"></a>
### `_condition`

**ID:** `SYMBOL-55d13c423a1e547a` · **Zdroj:** `backend/services/data_subject_service.py:381–389`.

```python
def _condition(entry: OwnedTable, uid: int):
```

**Účel:** Sestaví vlastnickou SQL podmínku pro jednu položku registru.

**Vstupy:** OwnedTable a interně zvolený uid; scope user_id, via_meals nebo via_supplies.

**Výsledek:** SQLAlchemy výraz vlastnické podmínky.

**Postup:** via_meals a via_supplies použijí poddotaz ID vlastních jídel nebo zásob. Všechny ostatní scope včetně běžného user_id spadnou do přímého model.user_id == uid.

**Vedlejší účinky:** Pouze vytváří výraz; SQL provede až caller.

**Chyby a meze:** Neověřuje přihlášení, nevaliduje seznam povolených scope a nepřidává filtr logického smazání. Neplatný model může při přístupu k atributu selhat; neznámý scope se automaticky neodmítne.

**Návaznosti:** _count, _stream_rows a hard_delete; společná hranice rozsahu čtení i mazání.

**Čas a souběh:** Podmínka se vyhodnotí při konkrétním SQL příkazu; oddělený COUNT a DELETE mohou vidět jiné stavy.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-9b9ec62df01ee062"></a>
### `_user_upload_dir`

**ID:** `SYMBOL-9b9ec62df01ee062` · **Zdroj:** `backend/services/data_subject_service.py:392–394`.

```python
def _user_upload_dir(uid: int) -> str:
```

**Účel:** Odvodí osobní adresář příloh pod nakonfigurovaným upload_dir.

**Vstupy:** uid převoditelné na int a konfigurace kořene uploadů.

**Výsledek:** Cesta os.path.join(upload_dir, str(int(uid))).

**Postup:** Převede identifikátor na celé číslo a spojí s kořenem.

**Vedlejší účinky:** Žádné IO; nic nevytváří ani nemaže.

**Chyby a meze:** Převod může selhat; nevyžaduje kladné ID, existenci účtu ani bezpečnost případných symbolických odkazů.

**Návaznosti:** Export příloh, přesun do koše, návrat a odložený úklid.

**Čas a souběh:** Cestu odvodí z hodnot právě při volání; neuzamyká její následné použití.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-c2dd765518b4fe70"></a>
### `_neovereno`

**ID:** `SYMBOL-c2dd765518b4fe70` · **Zdroj:** `backend/services/data_subject_service.py:404–412`.

```python
def _neovereno(d: str, cesta: str, chyba: BaseException) -> dict:
```

**Účel:** Vytvoří záznam o souboru nebo větvi, kterou export nedokázal ověřit.

**Vstupy:** Kořen d, problematická cesta a výjimka.

**Výsledek:** Dict s relativní cestou files/… a názvem typu chyby; při ValueError náhradní files/?.

**Postup:** Zkusí relpath a převod oddělovačů na /; neukládá text výjimky ani obsah souboru.

**Vedlejší účinky:** Žádné další IO; připraví metadata manifestu.

**Chyby a meze:** Není validátorem hranice adresáře: u vstupu mimo d může relpath obsahovat .. . Počet těchto záznamů není počet všech skrytých souborů.

**Návaznosti:** Přímo _projdi_soubory_uzivatele a jeho vnořený _onerror; oba souborové exportní helpery pak přebírají vytvořený seznam.

**Čas a souběh:** Popisuje konkrétní zachycené selhání, nikoli trvalou nepřístupnost souboru.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-037c895d8f7175d1"></a>
### `_projdi_soubory_uzivatele`

**ID:** `SYMBOL-037c895d8f7175d1` · **Zdroj:** `backend/services/data_subject_service.py:415–448`.

```python
def _projdi_soubory_uzivatele(uid: int) -> tuple[list[tuple[str, str]], list[dict]]:
```

**Účel:** Najde kandidáty osobních příloh a zvlášť popíše neověřitelné části.

**Vstupy:** uid a odvozený osobní adresář; pomocná kontrola cesty.

**Výsledek:** Dvojice seznamů (absolutní cesta, relativní jméno) a neověřitelných položek.

**Postup:** Rozliší chybějící a neověřitelný kořen; os.walk s onerror prochází větve, třídí jména souborů a statem přijme běžné soubory.

**Vedlejší účinky:** Čte souborový systém a metadata; neotevírá obsah příloh.

**Chyby a meze:** FileNotFoundError během průchodu přeskočí, ostatní OSError zaznamená. stat následuje souborový symlink; nejde o obecnou ochranu proti symlinkům. Jedna nečitelná větev může obsahovat více souborů.

**Návaznosti:** Obě exportní větve přes své souborové helpery; vnořený _onerror zachycuje chyby walk.

**Čas a souběh:** Seznam a pozdější otevření nejsou atomické. Soubory mohou mezi průchodem a čtením vzniknout, zmizet nebo změnit obsah.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-b5f9963bdd77a3d3"></a>
### `_projdi_soubory_uzivatele._onerror`

**ID:** `SYMBOL-b5f9963bdd77a3d3` · **Zdroj:** `backend/services/data_subject_service.py:431–432`.

```python
def _onerror(e: OSError) -> None:
```

**Účel:** Přidá chybu průchodu adresářem do seznamu neověřitelných položek.

**Vstupy:** OSError od os.walk a uzavřené proměnné kořene a seznamu neovereno.

**Výsledek:** None; seznam rozšíří o jeden záznam _neovereno.

**Postup:** Použije e.filename nebo kořen a doplní typ výjimky.

**Vedlejší účinky:** Mění pouze pracovní seznam v rámci konkrétního exportu.

**Chyby a meze:** Neobnovuje přístup ani nepočítá soubory uvnitř nečitelné větve. Selhání samotného sestavení záznamu není zvlášť zachyceno.

**Návaznosti:** Pouze os.walk uvnitř _projdi_soubory_uzivatele.

**Čas a souběh:** Closure existuje po dobu průchodu; nemá sdílený globální seznam mezi požadavky.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-7090b19e0c888fc8"></a>
### `_zaloguj_neovereno`

**ID:** `SYMBOL-7090b19e0c888fc8` · **Zdroj:** `backend/services/data_subject_service.py:451–457`.

```python
def _zaloguj_neovereno(uid: int, neovereno: list[dict], *, fmt: str) -> None:
```

**Účel:** Zviditelní neúplné ověření příloh v souhrnném provozním logu.

**Vstupy:** uid, seznam neovereno a klíčový formát fmt.

**Výsledek:** None; při neprázdném seznamu ERROR data.export_files_unverifiable.

**Postup:** Prázdný seznam přeskočí; jinak uvede user_id, formát, počet a typ první chyby.

**Vedlejší účinky:** Zapisuje log, nikoli auditní řádek nebo soubory.

**Chyby a meze:** Tento log neobsahuje seznam cest; jiné nižší logy cestu obsahovat mohou. Neprokazuje doručení alarmu a sám nechrání výjimku loggeru.

**Návaznosti:** export_all_zip a export_all_json po dokončení obsahu a před _log_export.

**Čas a souběh:** Proběhne až po sestavení; pozdní chyba logování není uvnitř exportního úklidového try.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-8a7f0d9b01abdfd0"></a>
<a id="symbol-6105e81b35229324"></a>
### `_list_user_files_s_neoverenymi`

**ID:** `SYMBOL-6105e81b35229324` · **Zdroj:** `backend/services/data_subject_service.py:460–472`.

```python
def _list_user_files_s_neoverenymi(uid: int) -> tuple[list[dict], list[dict]]:
```

**Účel:** Sestaví metadata příloh pro JSON export bez přiložení jejich obsahu.

**Vstupy:** uid a kandidáti z _projdi_soubory_uzivatele.

**Výsledek:** Dvojice seznamu {path, bytes} a neověřitelných položek.

**Postup:** Pro každý kandidát načte getsize a přidá files/`<rel>`; chybějící mezitím přeskočí a jiné OSError zaznamená.

**Vedlejší účinky:** Čte velikosti na disku; neotevírá ani nedešifruje obsah.

**Chyby a meze:** Bezchybná metadata neprokazují čitelnost nebo správné dešifrování přílohy. bytes je uložená velikost, ne nutně délka dešifrovaného obsahu.

**Návaznosti:** DataSubjectService.export_all_json a jeho manifest.

**Čas a souběh:** Výsledek se může rozcházet s pozdějším stavem souboru; žádný zámek na přílohách nevytváří.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-6ad3971fbf81d414"></a>
### `_trash_root`

**ID:** `SYMBOL-6ad3971fbf81d414` · **Zdroj:** `backend/services/data_subject_service.py:489–490`.

```python
def _trash_root() -> str:
```

**Účel:** Odvodí společný kořen koše smazaných účtů.

**Vstupy:** Nakonfigurovaný upload_dir.

**Výsledek:** Cesta os.path.join(upload_dir, .trash).

**Postup:** Připojí pevné jméno .trash ke kořeni.

**Vedlejší účinky:** Žádné IO ani vytvoření adresáře.

**Chyby a meze:** Neověřuje dostupnost, oprávnění nebo skutečný diskový cíl.

**Návaznosti:** _presun_do_kose, _zapis_znacku_odlozeno a uklid_kose.

**Čas a souběh:** Pouze výpočet cesty; nechrání před její souběžnou změnou.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-b211f93647a968be"></a>
### `_stav_cesty_s_chybou`

**ID:** `SYMBOL-b211f93647a968be` · **Zdroj:** `backend/services/data_subject_service.py:505–522`.

```python
def _stav_cesty_s_chybou(
    cesta: str, *, adresar: bool, user_id: Optional[int] = None,
) -> tuple[StavCesty, Optional[OSError]]:
```

**Účel:** Odliší potvrzeně přítomnou, chybějící a neověřitelnou cestu.

**Vstupy:** cesta, přepínač adresar a volitelné user_id pouze pro diagnostiku.

**Výsledek:** Tuple (ano|ne|nevim, původní OSError nebo None).

**Postup:** Pro adresář používá stat a ověření typu; jinak lstat. FileNotFoundError/NotADirectoryError značí ne, jiná OSError nevim a ERROR.

**Vedlejší účinky:** Čte metadata a při neověřitelnosti zapisuje log.

**Chyby a meze:** Přítomný neadresář při adresar=True dá ne. lstat může potvrdit samotný symlink; nejde o kontrolu vlastnictví ani záruku pozdějšího přístupu.

**Návaznosti:** _projdi_soubory_uzivatele, _stav_cesty a _presun_do_kose.

**Čas a souběh:** Výsledek platí pro okamžik kontroly; následný rename nebo delete má vlastní chybové chování.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-e32a09aebebe4420"></a>
### `_stav_cesty`

**ID:** `SYMBOL-e32a09aebebe4420` · **Zdroj:** `backend/services/data_subject_service.py:525–532`.

```python
def _stav_cesty(
    cesta: str, *, adresar: bool, user_id: Optional[int] = None,
) -> StavCesty:
```

**Účel:** Zjednoduší kontrolu cesty na trojstav bez vracení výjimky.

**Vstupy:** Stejná cesta, adresar a diagnostické user_id jako u _stav_cesty_s_chybou.

**Výsledek:** Řetězec ano, ne nebo nevim.

**Postup:** Deleguje společný helper a vrátí první položku.

**Vedlejší účinky:** Zachovává jeho čtení metadat a případné logování.

**Chyby a meze:** nevim znamená neověřeno a nesmí se interpretovat jako potvrzené odstranění.

**Návaznosti:** _smaz_strom a uklid_kose; průchod příloh používá přímo podrobnější _stav_cesty_s_chybou.

**Čas a souběh:** Kontrola nevytváří rezervaci cesty ani souborový zámek.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-1a77ce5e3b3b685b"></a>
### `_presun_do_kose`

**ID:** `SYMBOL-1a77ce5e3b3b685b` · **Zdroj:** `backend/services/data_subject_service.py:535–552`.

```python
def _presun_do_kose(uid: int) -> Optional[str]:
```

**Účel:** Odloží osobní uploads před SQL výmazem tak, aby je šlo při neúspěchu zkusit vrátit.

**Vstupy:** uid, osobní cesta a společný kořen koše.

**Výsledek:** Nová cesta v koši, nebo None pro potvrzeně chybějící adresář.

**Postup:** Ověří adresář, vytvoří kořen koše a přejmenuje na `<uid>`-`<UTC čas s mikrosekundami>`. Při nevim vyhodí původní OS chybu.

**Vedlejší účinky:** Vytváří adresář a provádí rename; obsah v této fázi nemaže.

**Chyby a meze:** OSError se šíří; hard_delete následně může volit mazání původního místa až po commitu. Rename přes jiné disky nemusí být možný.

**Návaznosti:** hard_delete před SQL delete a případný druhý pokus při odloženém úklidu.

**Čas a souběh:** Čas v názvu určuje stáří pro pozdější úklid. Kontrola existence a přesun nejsou chráněné společným zámkem.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-3b70a0141a632642"></a>
### `_vrat_z_kose`

**ID:** `SYMBOL-3b70a0141a632642` · **Zdroj:** `backend/services/data_subject_service.py:555–567`.

```python
def _vrat_z_kose(uid: int, cesta: str) -> None:
```

**Účel:** Pokusí se vrátit odložené uploads při chybě SQL výmazu.

**Vstupy:** uid a cesta přesunutého adresáře.

**Výsledek:** None; úspěch není předán samostatným potvrzujícím bool.

**Postup:** Pokud exists původní cesty hlásí přítomnost, odmítne přepsání; jinak provede rename zpět.

**Vedlejší účinky:** Přejmenovává adresář a při OSError zapisuje account.delete_files_restore_failed.

**Chyby a meze:** Zachycená OS chyba se nešíří. Při existující původní cestě nebo neúspěšném návratu mohou data zůstat v koši; automatický úklid položky živého účtu chrání.

**Návaznosti:** hard_delete v except BaseException před pokusem o db.rollback.

**Čas a souběh:** Předběžná exists a rename nejsou atomická ochrana proti souběžnému vzniku cíle; nejde o záruku úspěšného obnovení.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-9f825d2c7ff4a5eb"></a>
### `_smaz_strom`

**ID:** `SYMBOL-9f825d2c7ff4a5eb` · **Zdroj:** `backend/services/data_subject_service.py:570–622`.

```python
def _smaz_strom(koren: str) -> tuple[int, int]:
```

**Účel:** Odstraní dosažitelné soubory a vyjádří doložený a nedokončený úklid.

**Vstupy:** Kořen složky; trojstavová kontrola existence.

**Výsledek:** (smazano, zbylo), kde zbylo může být pouze spodní mez neověřitelných položek.

**Postup:** Chybějící/neadresářový kořen vrací 0,0; neověřitelný 0,1. Walk zdola maže soubory, zkusí rmdir a zkontroluje zbytek kořene.

**Vedlejší účinky:** Provádí os.remove/rmdir a diagnostiku, bez SQL.

**Chyby a meze:** FileNotFoundError se nepočítá jako nové smazání. Jiné OS chyby a chyby walk zvyšují pending; jednotlivé neúspěšné rmdir nepočítá samostatně. Není globálním skenerem kopií.

**Návaznosti:** Postcommit uploads, _smaz_odchozi_darovani a uklid_kose.

**Čas a souběh:** Soubory mohou při průchodu mizet nebo vznikat. Funkce nemá transakční rollback ani vlastní plánovač opakování.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-4ddd12745d1a163f"></a>
### `_smaz_odchozi_darovani`

**ID:** `SYMBOL-4ddd12745d1a163f` · **Zdroj:** `backend/services/data_subject_service.py:625–638`.

```python
def _smaz_odchozi_darovani(uid: int) -> tuple[int, int]:
```

**Účel:** Pokusí se po odstranění účtu uklidit jeho místní darovací odchozí složku.

**Vstupy:** uid a helper donation.odchozi.slozka_uzivatele.

**Výsledek:** (smazano, zbylo), při zachycené běžné chybě 0,1.

**Postup:** Lokálně importuje odvození cesty, zavolá _smaz_strom a nenulový zbytek samostatně zaloguje.

**Vedlejší účinky:** Maže místní soubory a loguje; neprovádí HTTP DELETE přijímací schránky ani SQL commit.

**Chyby a meze:** Catch chrání odvození a běžné selhání úklidu, nikoli BaseException nebo libovolné selhání loggeru. Pending 1 není přesný počet souborů. Router darovací souborové počty dál nepředává.

**Návaznosti:** hard_delete až po svém úspěšném SQL commitu; návaznost na FIND-D3-792 zůstává platná.

**Čas a souběh:** Tento úklid je mimo SQL rollback a nemá vlastní trvalou frontu opakování.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-5e0f7979c786edbc"></a>
### `_stav_darovani_pred_vymazem`

**ID:** `SYMBOL-5e0f7979c786edbc` · **Zdroj:** `backend/services/data_subject_service.py:669–698`.

```python
async def _stav_darovani_pred_vymazem(db: AsyncSession, uid: int) -> dict:
```

**Účel:** Zachytí místní stav darování před výmazem jako doplňující informaci, která záměrně neblokuje odstranění účtu.

**Vstupy:** AsyncSession a interní uid; DonationIdentity a DonationPackage s konstantami active, data a sent.

**Výsledek:** had_donation, donation_revoked a donation_sent_not_revoked. Bez identit False/None/0; při běžné chybě všechny tři None.

**Postup:** V begin_nested SAVEPOINT načte všechny identity uživatele, vybere aktivní a spočítá jen datové balíčky se status=sent navázané na ně. U existujících identit je revoked rovno nepřítomnosti aktivních.

**Vedlejší účinky:** Provádí SQL čtení a SAVEPOINT; begin_nested může flushnout čekající změny session. Při výjimce loguje account.donation_state_unknown.

**Chyby a meze:** Neověřuje obsah vzdálené schránky ani výmaz z importů. revoked=True neprokazuje úspěšný HTTP DELETE. Čítač neobsahuje jiné stavy ani balíčky již odvolaných identit; logger sám není chráněn dalším try. Zachycení chyby neobnovuje už porušenou vnější transakci; flush před SAVEPOINT může selhat mimo jeho ochranu.

**Návaznosti:** hard_delete před COUNT, auditem a mazáním; tři hodnoty pak převezme delete_my_account. Mobil nabízí vlastní samostatný krok před DELETE.

**Čas a souběh:** Jde o místní snímek před výmazem, nikoli atomický souhlasový zámek nebo síťové odvolání. Souběžné odeslání či odvolání může mezitím změnit stav.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-a1a753c28b3bd86a"></a>
### `_rozeber_polozku_kose`

**ID:** `SYMBOL-a1a753c28b3bd86a` · **Zdroj:** `backend/services/data_subject_service.py:701–709`.

```python
def _rozeber_polozku_kose(nazev: str) -> Optional[tuple[int, datetime]]:
```

**Účel:** Rozpozná podporované jméno koše nebo odložené značky a získá vlastníka s časem.

**Vstupy:** Samotný název položky a dvě předkompilované regulární šablony.

**Výsledek:** Tuple uid a datetime označeného UTC, jinak None.

**Postup:** Zkusí podobu `<číslo>`-`<razítko>` nebo stejnou s .odlozeno; strptime převede čas a replace přidá UTC.

**Vedlejší účinky:** Žádné IO ani čtení mtime.

**Chyby a meze:** Nerozpoznaný tvar a neplatné datum vrátí None. Číslo ve jméně není důkaz neexistence účtu; ten ověřuje až úklid v DB.

**Návaznosti:** uklid_kose při sestavování kandidátů.

**Čas a souběh:** Stáří vychází z času v názvu, nikoli poslední úpravy adresáře. Funkce sama s aktuálním časem neporovnává.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-adec13bd73b46ef9"></a>
### `_zapis_znacku_odlozeno`

**ID:** `SYMBOL-adec13bd73b46ef9` · **Zdroj:** `backend/services/data_subject_service.py:712–723`.

```python
def _zapis_znacku_odlozeno(uid: int) -> Optional[str]:
```

**Účel:** Vytvoří trvalou značku k pozdějšímu dočištění souborů mimo koš.

**Vstupy:** uid, kořen koše a aktuální UTC čas.

**Výsledek:** Cesta prázdné značky .odlozeno, nebo None při OSError.

**Postup:** Vytvoří kořen a otevře novou značku režimem x; jméno obsahuje uid a mikrosekundové razítko.

**Vedlejší účinky:** Vytváří adresář nebo prázdný soubor, bez obsahu pacienta.

**Chyby a meze:** Catch pokrývá OSError, nikoli každý chybný typ nebo konfiguraci. None znamená, že caller musí hlásit nenaplánovaný úklid.

**Návaznosti:** hard_delete při selhání přesunu i postcommit úklidu; uklid_kose značku později zpracuje.

**Čas a souběh:** Výhradní vytvoření brání tichému přepsání stejnojmenné značky. Mazání původních souborů odkládá nejméně do stáří určeného úklidem.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-96d50bb60005b013"></a>
### `uklid_kose`

**ID:** `SYMBOL-96d50bb60005b013` · **Zdroj:** `backend/services/data_subject_service.py:726–834`.

```python
async def uklid_kose(
    db: AsyncSession, *, min_stari: timedelta = KOS_MIN_STARI, ted: Optional[datetime] = None,
) -> dict:
```

**Účel:** Dočistí rozpoznané staré soubory účtů, které v DB již nejsou.

**Vstupy:** AsyncSession, min_stari výchozí 24 hodin a volitelné ted; kořen .trash.

**Výsledek:** Osm čítačů: smazano, zbylo, ponechano_zivy_ucet, ponechano_cerstve, ponechano_nerozpoznane, znacky_vyrizeno, znacky_ponechano a kos_neoveren.

**Postup:** Ověří a setřídí koš, rozebere názvy a jedním SELECT zjistí živá ID. Mladé, živé a neznámé položky ponechá; ostatní maže. Značku odstraní až po potvrzené nepřítomnosti původní složky.

**Vedlejší účinky:** Čte DB a maže soubory/značky; loguje neověřitelnost a zbytky. Necommituje SQL.

**Chyby a meze:** Chyba dotazu na živé účty propadne před mazáním. Neověřitelný koš vrací kos_neoveren=1. Obecné číselné složky uploadů bez značky neprohledává; nejde o úplný úklid všech diskových kopií.

**Návaznosti:** Plánovaný cleanup_all; pomocníci _rozeber_polozku_kose, _stav_cesty a _smaz_strom.

**Čas a souběh:** Rovnost min_stari již dovoluje úklid. Test živosti a následné mazání nejsou atomické s obnovou DB nebo jinou souborovou operací.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-9a29688e8ad8a79c"></a>
### `DataSubjectService`

**ID:** `SYMBOL-9a29688e8ad8a79c` · **Zdroj:** `backend/services/data_subject_service.py:840–1437`.

```python
class DataSubjectService:
```

**Účel:** Koordinuje osobní export, deaktivaci a výmaz účtu nad výslovným registrem vlastnictví.

**Vstupy:** Requestová AsyncSession; audit, refresh relace a modely. Přihlášení, potvrzení a heslo vynucuje router.

**Výsledek:** Výsledky metod pro export, deaktivaci nebo výmaz; samotné vytvoření služby žádnou takovou operaci neprovede.

**Postup:** OWNED_TABLES obsahuje 62 položek: 56 exportovaných a 61 explicitně mazaných. Audity se exportují a přes registr se nemažou; výjimkou je krok 5c `hard_delete`, který se smazáním účtu maže auditní záznamy ruční glykémie tohoto účtu (akce `glucose.manual_updated` a `glucose.manual_deleted`, `AUDIT_AKCE_MAZANE_SE_SMAZANIM_UCTU`, R8-D2, 6. 11. 2026); darovací identita a pět bezpečnostních skupin se neexportují.

**Vedlejší účinky:** Jednotlivé metody provádějí SQL, souborové operace a audit; darovací odchozí soubory mají vlastní postcommit úklid.

**Chyby a meze:** Registr není automatický seznam všech ORM modelů ani důkaz odstranění záloh, vzdálených výzkumných kopií či auditní identifikovatelnosti. Nové darovací příznaky jsou místní informace.

**Návaznosti:** Data-subject router a osobní API; F9 darování a tréninkové potlačení jsou různé návaznosti.

**Čas a souběh:** SQL, uploads, tréninkové artefakty, odchozí darovací složka a vnější deník mají různé transakční hranice; nelze je shrnout jediným atomickým výmazem.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-64ab404e05c2f9b7"></a>
### `DataSubjectService.__init__`

**ID:** `SYMBOL-64ab404e05c2f9b7` · **Zdroj:** `backend/services/data_subject_service.py:844–847`.

```python
def __init__(self, db: AsyncSession) -> None:
```

**Účel:** Připojí ke stejné session auditní službu a správu obnovovacích relací.

**Vstupy:** AsyncSession předaná routerovou dependency.

**Výsledek:** Inicializovaná instance s db, audit a token_repo.

**Postup:** Uloží session a vytvoří AuditService a RefreshTokenRepository nad ní.

**Vedlejší účinky:** Vytvoří pomocné objekty, bez vlastního dotazu nebo commitu.

**Chyby a meze:** Nenahrazuje ověření přihlášení ani řízení životnosti session; případná chyba konstruktorů se šíří.

**Návaznosti:** _service a všechny instanční metody DataSubjectService.

**Čas a souběh:** Session je navázána na konkrétní požadavek; konstruktor nevytváří zámek společný s jinými požadavky.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-1551f4d413eea0ee"></a>
### `DataSubjectService._count`

**ID:** `SYMBOL-1551f4d413eea0ee` · **Zdroj:** `backend/services/data_subject_service.py:850–854`.

```python
async def _count(self, entry: OwnedTable, uid: int) -> int:
```

**Účel:** Spočítá aktuálně vlastněné řádky jedné registrované tabulky.

**Vstupy:** OwnedTable a uid, společná session.

**Výsledek:** Celé číslo získané ze scalar_one.

**Postup:** SELECT count z modelu s podmínkou _condition; výsledek převede int.

**Vedlejší účinky:** Provádí jeden SQL dotaz, bez samostatného commitu.

**Chyby a meze:** SQL a chyby registru propadají. Zahrnuje logicky smazané řádky a nepočítá všechny budoucí kaskády.

**Návaznosti:** hard_delete pro přehled počtů před odstraněním.

**Čas a souběh:** COUNT předchází DELETE, takže jde o předběžný počet, nikoli rowcount skutečného příkazu nebo záruku stavu při souběžném zápisu.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-a543dcef277b2428"></a>
### `DataSubjectService._stream_rows`

**ID:** `SYMBOL-a543dcef277b2428` · **Zdroj:** `backend/services/data_subject_service.py:856–864`.

```python
async def _stream_rows(self, entry: OwnedTable, uid: int) -> AsyncIterator[dict]:
```

**Účel:** Postupně čte vlastněné ORM objekty a převádí je pro export.

**Vstupy:** OwnedTable, uid a requestová DB session.

**Výsledek:** Asynchronní iterátor serializovaných dict řádků.

**Postup:** SELECT s _condition a yield_per=1000 předá stream_scalars; každý objekt zpracuje _serialize_row.

**Vedlejší účinky:** Čte DB; životnost proudu patří exportující metodě.

**Chyby a meze:** Neobsahuje ORDER BY, časový cutoff ani filtr tombstonů. SQL/dešifrovací/serializační chyba přeruší čtení; yield_per není absolutní limit paměti celého exportu.

**Návaznosti:** _write_table_entry a _write_table_rows.

**Čas a souběh:** Pořadí vracené DB není smluvené. Samostatné tabulky ani přílohy tím nezískají společný neměnný snímek.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-6716ecd55bf0af77"></a>
### `DataSubjectService._account_dict`

**ID:** `SYMBOL-6716ecd55bf0af77` · **Zdroj:** `backend/services/data_subject_service.py:867–877`.

```python
def _account_dict(user: User) -> dict:
```

**Účel:** Vybere účtové údaje, které se mají objevit v osobním exportu.

**Vstupy:** Aktuální User instance.

**Výsledek:** Dict id, email, username, is_active, is_admin, created_at a updated_at.

**Postup:** Přímo vyčte sedm jmenovaných atributů; čas převede až JSON serializace.

**Vedlejší účinky:** Pouze čtení objektu.

**Chyby a meze:** Osobní export záměrně obsahuje email a jméno; není pseudonymním výzkumným balíčkem. Hash hesla, email_verified ani created_via do tohoto výběru nepatří.

**Návaznosti:** export_all_zip a export_all_json pro sekci account.

**Čas a souběh:** Zachycuje atributy přečtené v průběhu sestavování, bez zvláštního opětovného načtení nebo souběhového zámku.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-67aa229c7f1f0d06"></a>
### `DataSubjectService._manifest`

**ID:** `SYMBOL-67aa229c7f1f0d06` · **Zdroj:** `backend/services/data_subject_service.py:879–920`.

```python
def _manifest(
        self, user: User, *, fmt: str, counts: dict, files: list[dict],
        files_unverifiable: Optional[list[dict]] = None,
    ) -> dict:
```

**Účel:** Popíše rozsah a souborové ověření dokončeného osobního exportu.

**Vstupy:** User, fmt, počty tabulek, metadata příloh a volitelný seznam neověřitelných položek.

**Výsledek:** Manifest se schema_version=1, časem UTC, vlastníkem, rozsahem tabulek, total_rows, files, files_unverifiable a files_complete.

**Postup:** Rozsah a výjimky vezme z OWNED_TABLES; files_complete odpovídá pouze prázdnosti seznamu neověřitelných položek. Při chybách doplní vysvětlující notes.

**Vedlejší účinky:** Sestaví dict a mělkou kopii neověřitelných položek, bez nového IO.

**Chyby a meze:** Pevné APP_VERSION=1.0.0 je zde starší exportní metadata, nikoli aktuální verze backendu. files_complete samo neověřuje dešifrování, doručení ani nezahrnuté datové zdroje; úvodní slovo Kompletní v notes tuto mez nemění.

**Návaznosti:** export_all_zip a export_all_json; uživatel podle manifestu rozpoznává částečný rozsah.

**Čas a souběh:** generated_at je čas tvorby manifestu, nikoli jednotný cutoff všech dat a souborů.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-d20b2121761d7da7"></a>
### `DataSubjectService.export_all_zip`

**ID:** `SYMBOL-d20b2121761d7da7` · **Zdroj:** `backend/services/data_subject_service.py:923–984`.

```python
async def export_all_zip(
        self, user: User, *, ip: Optional[str] = None, ua: Optional[str] = None
    ) -> tuple[str, str, dict]:
```

**Účel:** Sestaví osobní ZIP s účtem, tabulkami, dostupnými přílohami a manifestem.

**Vstupy:** User a volitelné auditní ip/ua; registry a upload adresář.

**Výsledek:** Tuple dočasné cesty, názvu s uid/UTC dnem a souhrnu counts/files/files_unverifiable.

**Postup:** Vytvoří temp delete=False, zapíše account, každou exportovanou tabulku, přílohy a manifest poslední. Potom zaloguje neověřené položky a provede audit s commitem.

**Vedlejší účinky:** Čte DB a přílohy, zapisuje ZIP a audit. Binární soubory se jednotlivě načtou celé do paměti.

**Chyby a meze:** Běžná Exception uvnitř sestavení zkusí temp odstranit a šíří se. Následný log/audit/commit už leží mimo tento cleanup try a jeho chyba může hotový temp ponechat. Neověřitelné přílohy dovolují částečný export.

**Návaznosti:** export_my_data pro format=zip; _write_table_entry, _add_user_files_s_neoverenymi a _manifest.

**Čas a souběh:** Dokončení sestavení a auditu předchází HTTP FileResponse. Není tím prokázáno, že klient soubor skutečně dostal, ani atomický souběhový snímek všech vstupů.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-d5302325f78641ac"></a>
### `DataSubjectService._write_table_entry`

**ID:** `SYMBOL-d5302325f78641ac` · **Zdroj:** `backend/services/data_subject_service.py:986–999`.

```python
async def _write_table_entry(self, zf: zipfile.ZipFile, entry: OwnedTable, uid: int) -> int:
```

**Účel:** Zapíše jednu registrovanou tabulku jako JSON pole uvnitř ZIPu.

**Vstupy:** Otevřený ZipFile, OwnedTable a uid.

**Výsledek:** Počet skutečně zapsaných řádků.

**Postup:** Otevře tables/`<key>`.json, napíše závorky a průběžně oddělené UTF-8 řádky z _stream_rows pomocí json.dumps s _json_default.

**Vedlejší účinky:** Zapisuje do callerem vlastněného ZIPu a čte DB přes iterátor.

**Chyby a meze:** Chyby serializace nebo ZIP zápisu přeruší celkový export. Necommituje a neprovádí samostatný rollback souboru.

**Návaznosti:** export_all_zip; _stream_rows a _json_default.

**Čas a souběh:** Řádky nehromadí do seznamu a nepřidává vlastní stabilní řazení.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-eb2f04995c388cc7"></a>
<a id="symbol-e4ff0e1a60453825"></a>
### `DataSubjectService._add_user_files_s_neoverenymi`

**ID:** `SYMBOL-e4ff0e1a60453825` · **Zdroj:** `backend/services/data_subject_service.py:1001–1026`.

```python
def _add_user_files_s_neoverenymi(
        self, zf: zipfile.ZipFile, uid: int,
    ) -> tuple[list[dict], list[dict]]:
```

**Účel:** Vloží dosažitelné osobní přílohy do ZIPu a popíše ty neověřitelné.

**Vstupy:** Otevřený ZipFile, uid a kandidáti společného průchodu uploadů.

**Výsledek:** Dvojice metadat vložených souborů a seznamu neověřitelných položek.

**Postup:** Každý kandidát otevře a přečte celý. Chybějící přeskočí, jinou čtecí OSError zaznamená; čitelný obsah předá decrypt_bytes a zapíše pod files/`<rel>`.

**Vedlejší účinky:** Čte celý jednotlivý soubor, dešifruje přes helper a zapisuje ZIP; bytes je délka skutečně vloženého obsahu.

**Chyby a meze:** Dešifrování a zápis ZIPu jsou mimo catch pro read. decrypt_bytes může v některých chybových větvích ponechat původní bajty; samotná přítomnost v ZIPu neprokazuje správné dešifrování.

**Návaznosti:** export_all_zip; odlišná JSON větev pouze vypisuje metadata.

**Čas a souběh:** Mezi průchodem a open může soubor zmizet či změnit obsah. Proudové čtení tabulek zde neznamená proudové čtení každé přílohy.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-34c1316fcd46aca8"></a>
### `DataSubjectService.export_all_json`

**ID:** `SYMBOL-34c1316fcd46aca8` · **Zdroj:** `backend/services/data_subject_service.py:1029–1105`.

```python
async def export_all_json(
        self, user: User, *, ip: Optional[str] = None, ua: Optional[str] = None
    ) -> tuple[str, str, dict]:
```

**Účel:** Sestaví jediný osobní JSON dokument s účtem, tabulkami a metadaty příloh.

**Vstupy:** User a volitelné ip/ua; registry tabulek a osobní upload cesta.

**Výsledek:** Tuple temp cesty, názvu a souhrnu se stejnými klíči jako ZIP.

**Postup:** Píše account, tabulky po řádcích, metadata příloh a manifest; potom provozní log neověření a audit s commitem.

**Vedlejší účinky:** Vytváří dočasný soubor, čte DB a velikosti příloh a zapisuje audit. Binární přílohy nevkládá.

**Chyby a meze:** Běžná chyba sestavení zkusí temp uklidit; následné logování a audit leží mimo tento try. Bezchybná metadata neprokazují možnost obsah otevřít či dešifrovat.

**Návaznosti:** export_my_data pro format=json; _write_table_rows, _list_user_files_s_neoverenymi a _manifest.

**Čas a souběh:** JSON je hotový před FileResponse. Jednotlivé tabulky a soubory mohou reprezentovat různé okamžiky; router zvláštní summary uživateli nepředává.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-d542021d91e30e89"></a>
### `DataSubjectService._write_table_rows`

**ID:** `SYMBOL-d542021d91e30e89` · **Zdroj:** `backend/services/data_subject_service.py:1107–1120`.

```python
async def _write_table_rows(self, fp, entry: OwnedTable, uid: int) -> int:
```

**Účel:** Zapíše tabulkové řádky jako JSON pole do otevřeného binárního proudu.

**Vstupy:** fp, OwnedTable a uid.

**Výsledek:** Počet zapsaných řádků včetně nuly pro prázdnou tabulku.

**Postup:** Zapíše [, postupně JSON s čárkami od druhého řádku a nakonec ]; používá UTF-8 a _json_default.

**Vedlejší účinky:** Čte DB přes _stream_rows a zapisuje callerův soubor.

**Chyby a meze:** Chybu IO nebo serializace nechá callerovi; soubor sama nezavírá ani samostatně nemaže.

**Návaznosti:** export_all_json; stejné sloupcové redakce jako ZIP větev.

**Čas a souběh:** Neshromažďuje celou tabulku, ale nemění neurčené pořadí ani izolaci zdrojového SELECT.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-02bf30f230c8265c"></a>
### `DataSubjectService._log_export`

**ID:** `SYMBOL-02bf30f230c8265c` · **Zdroj:** `backend/services/data_subject_service.py:1122–1141`.

```python
async def _log_export(self, uid: int, *, fmt: str, counts: dict, files: int,
                          ip: Optional[str], ua: Optional[str],
                          files_unverifiable: int = 0) -> None:
```

**Účel:** Zaznamená rozsah sestaveného osobního exportu do auditu a provede commit.

**Vstupy:** uid, fmt, counts, počet file metadat, ip/ua a files_unverifiable výchozí nula.

**Výsledek:** None; audit data.export a INFO data.export po commitu.

**Postup:** Do auditu předá počty, total_rows a počet neověřených položek bez jejich cest; await db.commit předchází INFO.

**Vedlejší účinky:** Přidává auditní řádek a commituje session.

**Chyby a meze:** Chyba auditu/commitu/logu se šíří. Audit neprokazuje doručení klientovi; nově přidaný auditní řádek není garantovaně součástí již sestaveného exportu.

**Návaznosti:** Oba exporty až po sestavení souboru.

**Čas a souběh:** Jde o následnou stopu sestavení; není součástí cleanup try pro tvorbu temp a nefixuje minulý stav dat.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-49c42918ed9dc504"></a>
### `DataSubjectService.deactivate`

**ID:** `SYMBOL-49c42918ed9dc504` · **Zdroj:** `backend/services/data_subject_service.py:1144–1170`.

```python
async def deactivate(
        self, user: User, *, ip: Optional[str] = None, ua: Optional[str] = None
    ) -> None:
```

**Účel:** Označí účet jako neaktivní a odvolá jeho obnovovací relace.

**Vstupy:** Přihlášený User, volitelné ip/ua a session.

**Výsledek:** None po úspěšném commitu.

**Postup:** UPDATE users.is_active=False podle id, revoke_all_for_user, audit account.deactivated a jeden commit.

**Vedlejší účinky:** Mění DB a obnovovací relace, zapisuje audit. Osobní data a připojení nevymazává.

**Chyby a meze:** Auditní old_value používá pevné True, ne skutečně přečtený předchozí stav. Nemá vlastní rollback catch a neposkytuje samoobslužný postup reaktivace.

**Návaznosti:** deactivate_my_account; další použití účtu omezuje společná autentizace a odběratelé aktivního stavu.

**Čas a souběh:** Deaktivace není výmaz ani odvolání darování. Sběrače a již běžící operace mají své vlastní kontroly aktivního účtu.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-9584e7da2917fc09"></a>
### `DataSubjectService.require_password_reauth`

**ID:** `SYMBOL-9584e7da2917fc09` · **Zdroj:** `backend/services/data_subject_service.py:1173–1217`.

```python
async def require_password_reauth(
        self,
        user: User,
        password: Optional[str],
        *,
        ip: Optional[str] = None,
        ua: Optional[str] = None,
    ) -> None:
```

**Účel:** Znovu ověří současné heslo před nevratným výmazem.

**Vstupy:** User, volitelné password a auditní ip/ua.

**Výsledek:** None při shodě; při odmítnutí HTTP 401 INVALID_CREDENTIALS.

**Postup:** None/prázdné heslo neověřuje; jiné předá verify_password_async. Neúspěch zapíše account.delete_denied s reauth_failed, commitne audit a vyhodí HTTPException.

**Vedlejší účinky:** Provádí asynchronní ověření hashe; jen při odmítnutí zapisuje audit a commit. Heslo do auditu nepředává.

**Chyby a meze:** Chyba ověřovače nebo auditu může propadnout jinak než běžná 401. Schéma requestu zvlášť odmítá chybějící a prázdné heslo dříve.

**Návaznosti:** delete_my_account po kontrole confirm a před hard_delete.

**Čas a souběh:** Samostatné úspěšné ověření nedrží účet uzamčený až do konce výmazu; zajišťuje pouze tento krok konkrétního požadavku.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-2f1dfe9a63b5a7ca"></a>
### `DataSubjectService.hard_delete`

**ID:** `SYMBOL-2f1dfe9a63b5a7ca` · **Zdroj:** `backend/services/data_subject_service.py:1220–1437`.

```python
async def hard_delete(
        self, user: User, *, ip: Optional[str] = None, ua: Optional[str] = None
    ) -> dict:
```

**Účel:** Odstraní účet a registrované řádky a provede související potlačení tréninku a pokusy o diskový úklid.

**Vstupy:** Interní User a uid, volitelné ip/ua, 61 delete-enabled položek z 62členného registru; potvrzení a heslo kontroluje router.

**Výsledek:** Dict deleted, files_deleted, files_cleanup_pending, files_cleanup_scheduled, training_suppressed, artifacts_purged, donation_files_deleted/pending a tří místních darovacích příznaků.

**Postup:** Nejprve zjistí darovací stav, spočítá řádky a zapíše audit. Vytvoří tréninkový pseudonym, suppression a odstraní de-id artefakty, přesune uploads. Smaže registrované řádky, provede [úklid uchovaných pozvánek](overeni-emailu.md#symbol-65d91d0112524229), v kroku 5c smaže auditní záznamy ruční glykémie tohoto účtu (akce `glucose.manual_updated` a `glucose.manual_deleted`, `AUDIT_AKCE_MAZANE_SE_SMAZANIM_UCTU`, R8-D2, 6. 11. 2026), smaže User, commitne, uklidí uploads/outbox a zapíše vnější deník. Čtyři překrývající se počty aktualizací pozvánek se nepřidávají do deleted/total_rows.

**Vedlejší účinky:** Trvalé SQL i souborové operace, audit a logy. Tréninkový HMAC pseudonym je odlišný od náhodné F9 identity. Tato metoda nevolá souhlasovou službu pro odvolání F9 ani přijímací HTTP DELETE.

**Chyby a meze:** BaseException při SQL delete/commitu nejprve zkusí vrátit přesunuté uploads a potom rollback. Tréninkové artefaktové soubory se však mohou smazat už před commitem a rollback je nevrátí. Pozdní úklid, deník nebo logger už SQL výmaz neodvolají; bool zápisu deníku se nekontroluje.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Krok 5c běží ve stejné transakci po úklidu pozvánek a před `DELETE User`. Počet smazaných auditních řádků jde jen do logu `account.delete_manual_glucose_audit_removed`, ne do `deleted` ani `total_rows`. Ostatní audit (přihlášení, souhlasy, `account.deleted`) zůstává jako dřív s FK SET NULL.

**Návaznosti:** delete_my_account; _stav_darovani_pred_vymazem, suppression/purge, _smaz_strom a _smaz_odchozi_darovani. FIND-D3-792 nadále pokrývá neúplné předání služebních polí routerem.

**Čas a souběh:** SQL, přesun uploads, de-id soubory, outbox a deník nemají společnou transakci. Counts jsou předběžné a nezahrnují User ani všechny kaskády. Stav darování je snímek před výmazem a neprokazuje vzdálené odstranění.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-29b1ac9a5b1f0f55"></a>
### `registry_summary`

**ID:** `SYMBOL-29b1ac9a5b1f0f55` · **Zdroj:** `backend/services/data_subject_service.py:1443–1453`.

```python
def registry_summary() -> list[dict]:
```

**Účel:** Zpřístupní metadata vlastnického registru bez čtení uživatelských dat.

**Vstupy:** Aktuální seznam OWNED_TABLES a názvy ORM tabulek.

**Výsledek:** Seznam 62 dictů s key, table, scope, export a hard_delete.

**Postup:** Pro každou položku přímo převezme metadata; notes a skutečné počty řádků vynechá.

**Vedlejší účinky:** Žádné SQL ani souborové IO.

**Chyby a meze:** Model musí mít __tablename__. Přehled sám neprokazuje pokrytí všech datových kopií nebo úspěšné vykonání výmazu.

**Návaznosti:** Dokumentace, introspekce a kontroly registru; export/výmaz používají přímo OWNED_TABLES.

**Čas a souběh:** Popisuje importovanou konfiguraci registru v procesu, nikoli počet nebo aktuální stav pacientských dat.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

## Modul `backend/routers/data_subject.py`

Zdrojový SHA-256: `9bbdc740bce856755573a82338287123f64f13c5d01e8fe704f9bbdd58fb50ee`.

<a id="symbol-4187ba6156b386e5"></a>
### `DataExportFormat`

**ID:** `SYMBOL-4187ba6156b386e5` · **Zdroj:** `backend/routers/data_subject.py:48–53`.

```python
class DataExportFormat(str, Enum):
```

**Účel:** Vymezí formáty osobního exportu na úrovni HTTP query.

**Vstupy:** Řetězcová hodnota format; při vynechání router zvolí zip.

**Výsledek:** Člen řetězcového Enum zip nebo json.

**Postup:** Definuje dvě hodnoty; framework je použije při validaci query před exportní službou.

**Vedlejší účinky:** Samotná deklarace nemá IO a nevytváří soubor.

**Chyby a meze:** Nepodporovaný formát odmítne framework stavem 422. Enum nevolí klientské úložiště, rozsah tabulek ani úspěšné dešifrování příloh.

**Návaznosti:** export_my_data a jeho rozlišení ZIP/JSON.

**Čas a souběh:** Volba je platná pro konkrétní požadavek; žádný globální uživatelský formát neukládá.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-b5defa6a2dde7219"></a>
### `DeactivateResponse`

**ID:** `SYMBOL-b5defa6a2dde7219` · **Zdroj:** `backend/routers/data_subject.py:56–58`.

```python
class DeactivateResponse(BaseModel):
```

**Účel:** Popíše veřejné potvrzení serverové deaktivace účtu.

**Vstupy:** Povinné user_id a status s výchozím deactivated.

**Výsledek:** Pydantic odpověď se dvěma poli.

**Postup:** Model validuje a serializuje hodnoty předané handlerem po úspěchu služby.

**Vedlejší účinky:** Bez samostatného DB nebo souborového zápisu.

**Chyby a meze:** Neobsahuje stav lokálního telefonu, vymazání dat ani záruku dostupné reaktivace; status je běžný str, nikoli uzavřený Enum.

**Návaznosti:** deactivate_my_account po service.deactivate.

**Čas a souběh:** Potvrzení vzniká po await služby; nezastavuje samo dříve zahájené klientské operace.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-fb45556d873758c5"></a>
### `AccountDeleteRequest`

**ID:** `SYMBOL-fb45556d873758c5` · **Zdroj:** `backend/routers/data_subject.py:61–79`.

```python
class AccountDeleteRequest(BaseModel):
```

**Účel:** Vyžádá výslovné potvrzení a současné heslo k nevratnému výmazu.

**Vstupy:** confirm bool výchozí False a povinné password s min_length=1.

**Výsledek:** Validovaný request; chybějící nebo prázdné password framework odmítne stavem 422.

**Postup:** Pydantic ověří strukturu; handler potom samostatně zkontroluje confirm a služba heslo.

**Vedlejší účinky:** Model sám heslo neověřuje, nic nemaže a nepíše audit.

**Chyby a meze:** Whitespace heslo může projít strukturou, ale musí projít reautentizací. Slovo SMAZAT není serverové pole. Výchozí zacházení modelu s extra poli není další souhlasová brána.

**Návaznosti:** delete_my_account; mobilní potvrzovací dialog a následný DELETE.

**Čas a souběh:** Strukturální validace, kontrola confirm, reautentizace a výmaz jsou navazující různé kroky; model nepřidává souběhovou rezervaci účtu.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-5bd74416149be673"></a>
### `AccountDeleteResponse`

**ID:** `SYMBOL-5bd74416149be673` · **Zdroj:** `backend/routers/data_subject.py:82–98`.

```python
class AccountDeleteResponse(BaseModel):
```

**Účel:** Zveřejní vybrané výsledky SQL výmazu, úklidu uploadů a místního darovacího stavu.

**Vstupy:** status výchozí deleted, user_id, total_rows, files_deleted, deleted; pending výchozí 0 a tři volitelné darovací hodnoty výchozí None.

**Výsledek:** Devítipolová odpověď: původních šest polí a had_donation, donation_revoked, donation_sent_not_revoked.

**Postup:** Handler mapuje výsledek služby výslovně; model jej validuje a serializuje. Darovací None zachovává informaci o neznámém stavu.

**Vedlejší účinky:** Bez dalšího mazání nebo síťového odvolání.

**Chyby a meze:** Neobsahuje donation_files_deleted/pending, files_cleanup_scheduled ani tréninkové detaily. revoked=True neprokazuje vzdálený výmaz a čítač není počet všech výzkumných kopií. Mobilní AccountDeleteResult stále čte jen dva původní počty.

**Návaznosti:** delete_my_account; API vlastních dat a návaznost na samostatnou mobilní nabídku odvolání.

**Čas a souběh:** Tři darovací příznaky popisují snímek před výmazem; úspěšná odpověď může následovat po částečném souborovém úklidu.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-d3c791b21b77d345"></a>
### `_service`

**ID:** `SYMBOL-d3c791b21b77d345` · **Zdroj:** `backend/routers/data_subject.py:102–103`.

```python
def _service(db: AsyncSession = Depends(get_db)) -> DataSubjectService:
```

**Účel:** Vytvoří DataSubjectService pro session aktuálního HTTP požadavku.

**Vstupy:** db přes Depends(get_db).

**Výsledek:** DataSubjectService(db).

**Postup:** Předá dependency přímo konstruktoru služby.

**Vedlejší účinky:** Vytvoření pomocných objektů; sama neexportuje, necommituje ani nemaže.

**Chyby a meze:** Nepřihlašuje uživatele a neověřuje oprávnění; ty mají další dependencies handlerů.

**Návaznosti:** Všechny tři data-subject handlery.

**Čas a souběh:** Životnost session řídí get_db, nikoli tato krátká továrna.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-2554a57d66ce2a45"></a>
### `_client_context`

**ID:** `SYMBOL-2554a57d66ce2a45` · **Zdroj:** `backend/routers/data_subject.py:106–112`.

```python
def _client_context(request: Request) -> tuple[Optional[str], Optional[str]]:
```

**Účel:** Připraví auditní síťový kontext pro operace s vlastním účtem.

**Vstupy:** Request a jeho client/headers.

**Výsledek:** Dvojice IP z _client_ip a User-Agent omezeného na 500 znaků nebo None; _client_ip při chybějícím klientském kontextu vrací řetězec unknown.

**Postup:** IP deleguje společnému _client_ip a neprázdný User-Agent ořízne [:500].

**Vedlejší účinky:** Jen čte request; audit zapíše až služba.

**Chyby a meze:** X-Real-IP je důvěryhodné pouze při odpovídající proxy konfiguraci. Funkce sama neověřuje skutečný stav nasazené proxy a nevyhodnocuje identitu uživatele.

**Návaznosti:** export_my_data, deactivate_my_account a delete_my_account.

**Čas a souběh:** Vrací kontext tohoto požadavku; není to trvalá identifikace člověka nebo důkaz jeho přítomnosti.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-946e2f9ad6e5c7f1"></a>
### `_safe_unlink`

**ID:** `SYMBOL-946e2f9ad6e5c7f1` · **Zdroj:** `backend/routers/data_subject.py:115–120`.

```python
def _safe_unlink(path: str) -> None:
```

**Účel:** Pokusí se odstranit dočasný exportní soubor po dokončení práce FileResponse.

**Vstupy:** Cesta serverového temp souboru.

**Výsledek:** None; jakoukoli OSError změní na warning data.export.cleanup_failed.

**Postup:** Zavolá os.remove; OS výjimku včetně již chybějícího souboru zachytí.

**Vedlejší účinky:** Maže temp a při neúspěchu loguje; nemá trvalou frontu dalších pokusů.

**Chyby a meze:** Selhání loggeru není samostatně chráněné. BackgroundTask není potvrzení, že klient soubor úspěšně uložil nebo přečetl.

**Návaznosti:** export_my_data jako BackgroundTask FileResponse.

**Čas a souběh:** Cleanup je připojen až po úspěšném návratu exportní služby. Starlette 0.47.2 spouští background po běžném dokončení FileResponse, ale časné Range odpovědi 400/416 a výjimky před tímto bodem jej mohou minout; nejde o všeobecné finally.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-6f666322b11ceeb6"></a>
### `export_my_data`

**ID:** `SYMBOL-6f666322b11ceeb6` · **Zdroj:** `backend/routers/data_subject.py:140–177`.

```python
async def export_my_data(
    request: Request,
    fmt: DataExportFormat = Query(
        DataExportFormat.zip,
        alias="format",
        description="Formát exportu: 'zip' (vč. fotek) nebo 'json'.",
    ),
    current_user=Depends(get_current_user),
    service: DataSubjectService = Depends(_service),
):
```

**Účel:** Umožní přihlášenému člověku stáhnout osobní ZIP nebo JSON.

**Vstupy:** GET /api/v1/data/export, query format, get_current_user, _service a auditní kontext requestu.

**Výsledek:** FileResponse s filename a MIME application/zip nebo application/json.

**Postup:** Podle enum awaituje odpovídající export, služební summary nevyužije a připojí BackgroundTask(_safe_unlink, path).

**Vedlejší účinky:** Služba čte osobní data, tvoří temp a audit; odpověď poté čte vzniklý soubor.

**Chyby a meze:** Bez časového filtru, stránkování a heslového step-up. Chyba služby před vrácením neaktivuje response cleanup. Ani připojená BackgroundTask není zaručena při výjimce nebo časném Range návratu 400/416 ve Starlette 0.47.2. Částečné přílohy se oznamují v manifestu, nikoli zvláštním HTTP příznakem ze summary.

**Návaznosti:** Mobilní Moje data; DataExportFormat, export_all_zip/json a FileResponse.

**Čas a souběh:** Sestavení a audit předcházejí přenosu. Ani úspěšný handler neprokazuje převzetí klientem; jednotlivé vstupy nemusí mít stejný časový snímek.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-192260de5c0f7e4e"></a>
### `deactivate_my_account`

**ID:** `SYMBOL-192260de5c0f7e4e` · **Zdroj:** `backend/routers/data_subject.py:195–203`.

```python
async def deactivate_my_account(
    request: Request,
    current_user=Depends(get_current_user),
    service: DataSubjectService = Depends(_service),
) -> DeactivateResponse:
```

**Účel:** Deaktivuje účet právě přihlášeného uživatele.

**Vstupy:** POST /api/v1/account/deactivate, get_current_user, služba a auditní request; bez těla.

**Výsledek:** HTTP 200 DeactivateResponse s user_id po úspěchu služby.

**Postup:** Získá ip/ua, await service.deactivate a sestaví potvrzení.

**Vedlejší účinky:** Služba nastaví neaktivní účet, odvolá refresh relace a commitne audit; obsah dat ponechá.

**Chyby a meze:** Nemá confirm, zvláštní roli ani samostatné heslové ověření. Neprovádí výmaz, odvolání F9 nebo přímo místní logout.

**Návaznosti:** Mobilní účtové akce, DataSubjectService.deactivate a společná autentizace.

**Čas a souběh:** Odpověď přichází po commitu služby; další synchronizace a lokální úklid mají vlastní životní cyklus.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

<a id="symbol-14b7633c94541d91"></a>
### `delete_my_account`

**ID:** `SYMBOL-14b7633c94541d91` · **Zdroj:** `backend/routers/data_subject.py:227–262`.

```python
async def delete_my_account(
    body: AccountDeleteRequest,
    request: Request,
    _rl: None = Depends(account_delete_rate_limit),  # AUD8-025
    current_user=Depends(get_current_user),
    service: DataSubjectService = Depends(_service),
) -> AccountDeleteResponse:
```

**Účel:** Vynutí potvrzení a heslo před nevratným výmazem vlastního účtu a vrátí vybrané výsledky.

**Vstupy:** DELETE /api/v1/account, AccountDeleteRequest, přihlášený uživatel, IP limiter a služba.

**Výsledek:** HTTP 200 AccountDeleteResponse; false confirm dává 400 CONFIRMATION_REQUIRED, chybné heslo 401 a strukturální chyba requestu 422.

**Postup:** Nejdřív ověří confirm, získá auditní kontext, awaituje reautentizaci, uloží uid, awaituje hard_delete a explicitně převede counts, upload pending a tři darovací příznaky.

**Vedlejší účinky:** Přes službu provádí audit, SQL výmaz a diskový úklid. IP limiter má v produkčním výchozím režimu 5 pokusů za 60 sekund na proces a IP.

**Chyby a meze:** Služební chyby propadnou. Nová darovací pole neopravují vynechané donation_files_pending ani scheduling/training detaily; FIND-D3-792 trvá. Endpoint sám nevyžaduje dokončení mobilní nabídky odvolání.

**Návaznosti:** AccountDeleteRequest/Response, account_delete_rate_limit, get_current_user a DataSubjectService. Mobil nabízí odvolání odděleně před tímto požadavkem.

**Čas a souběh:** HTTP 200 nevznikne před návratem hard_delete, ale pozdní chyba může nastat po již provedeném commitu. Nový pokus po smazání může odmítnout autentizace; nejde o idempotentní potvrzení vzdáleného výmazu.

**Kontrola:** celý zdroj, doložená historie a nezávislé vstupní kontrakty; [neprovedené syntetické příklady](../../technika/vymaz-uctu-a-darovani.md#uctova-data-neprovedene-priklady) nebyly spuštěny. Starší vykonané důkazy mají vlastní otisk a rozsah.

## Doplňková pole, konstanty a typové deklarace

Nejde o další funkce. Deklarace uvádějí zdrojové defaulty; skutečné prostředí se nečetlo.

<a id="field-data-subject-f5cc3988024c6927"></a>
### `OwnedTable.key`

**Zdroj:** `backend/services/data_subject_service.py:161`.

**Účel:** Stabilní klíč skupiny dat v counts a názvu tabulkového exportu.

**Vstupy:** `Povinné key: str při konstrukci OwnedTable; bez defaultu.`

**Výsledek:** Řetězcový klíč tabulkové skupiny, například glucose_readings.

**Postup:** Pod tímto klíčem exporty a hard_delete ukládají counts; ZIP pojmenuje `tables/<key>.json`, JSON tabulkový objekt a manifest či registry_summary skupinu.

**Vedlejší účinky:** Samotné přiřazení drží uvedenou hodnotu; související SQL a souborové účinky provádějí až popsaní spotřebitelé.

**Chyby a meze:** Dataclass neověřuje jedinečnost klíče; kolize může přepsat položku counts. Nejde o SQL identifikátor dodaný HTTP klientem.

**Návaznosti:** export_all_zip/json, _write_table_entry, hard_delete, _manifest a registry_summary.

**Čas a souběh:** Zdrojově určené jméno je stejné napříč průchody; nesynchronizuje souběžné COUNT a export.

<a id="field-data-subject-e79eb146a9924793"></a>
### `OwnedTable.model`

**Zdroj:** `backend/services/data_subject_service.py:162`.

**Účel:** ORM třída pro SQL čtení a delete.

**Vstupy:** `Povinné model: type při konstrukci OwnedTable; bez defaultu.`

**Výsledek:** ORM třída použitá ve SELECT, COUNT a DELETE.

**Postup:** _condition vybírá vlastnický atribut modelu, _count a _stream_rows sestaví SQL; hard_delete maže model a registry_summary čte __tablename__.

**Vedlejší účinky:** Samotné přiřazení drží uvedenou hodnotu; související SQL a souborové účinky provádějí až popsaní spotřebitelé.

**Chyby a meze:** Typ type sám neověří přítomnost user_id/meal_id/supply_id nebo __tablename__; chybná třída může selhat při použití.

**Návaznosti:** _condition, _count, _stream_rows, hard_delete a registry_summary.

**Čas a souběh:** Reference na třídu se nepřepíná podle požadavku; SQL se provádí až později.

<a id="field-data-subject-26ed8f1e365837d1"></a>
### `OwnedTable.scope`

**Zdroj:** `backend/services/data_subject_service.py:163`.

**Účel:** Volba přímého nebo nepřímého vlastnictví; default user_id.

**Vstupy:** `scope: str = SCOPE_USER_ID, zdrojově user_id.`

**Výsledek:** Řetězec scope, standardně user_id, výslovně také via_meals a via_supplies.

**Postup:** _condition rozliší dvě nepřímé větve; každý jiný text spadne do model.user_id == uid. registry_summary scope vypíše.

**Vedlejší účinky:** Samotné přiřazení drží uvedenou hodnotu; související SQL a souborové účinky provádějí až popsaní spotřebitelé.

**Chyby a meze:** Scope není Enum a neznámá hodnota se neodmítá; správný model a vazbu musí zajistit registr.

**Návaznosti:** _condition a registry_summary.

**Čas a souběh:** Podmínka se uplatní při každém SQL příkazu zvlášť, bez zámku mezi COUNT a DELETE.

<a id="field-data-subject-457990c48592111c"></a>
### `OwnedTable.include_in_export`

**Zdroj:** `backend/services/data_subject_service.py:164`.

**Účel:** Přepínač zahrnutí do osobního exportu, default True.

**Vstupy:** `include_in_export: bool = True.`

**Výsledek:** Bool s defaultem True; šest položek registru má False.

**Postup:** export_all_zip/json přeskočí False; _manifest oddělí tables a tables_excluded a registry_summary zveřejní export.

**Vedlejší účinky:** Samotné přiřazení drží uvedenou hodnotu; související SQL a souborové účinky provádějí až popsaní spotřebitelé.

**Chyby a meze:** Neřídí účtovou sekci ani samostatné přílohy; samotné vyloučení z exportu nezakazuje SQL výmaz.

**Návaznosti:** export_all_zip, export_all_json, _manifest a registry_summary.

**Čas a souběh:** Nemění se v rámci požadavku; není to uživatelský darovací souhlas.

<a id="field-data-subject-23fd97dc91332521"></a>
### `OwnedTable.include_in_hard_delete`

**Zdroj:** `backend/services/data_subject_service.py:165`.

**Účel:** Přepínač explicitního SQL výmazu, default True.

**Vstupy:** `include_in_hard_delete: bool = True.`

**Výsledek:** Bool s defaultem True; audit_logs má False.

**Postup:** hard_delete tento přepínač čte při COUNT i DELETE; registry_summary jej uvede jako hard_delete.

**Vedlejší účinky:** Samotné přiřazení drží uvedenou hodnotu; související SQL a souborové účinky provádějí až popsaní spotřebitelé.

**Chyby a meze:** Řídí explicitní DELETE, nikoli všechny FK účinky; User se maže zvlášť a audit může zůstat identifikovatelný.

**Návaznosti:** hard_delete ve dvou průchodech a registry_summary.

**Čas a souběh:** Předběžný COUNT a pozdější DELETE nejsou jediný atomický čítač.

<a id="field-data-subject-1ad8edfd287125dd"></a>
### `OwnedTable.note`

**Zdroj:** `backend/services/data_subject_service.py:166`.

**Účel:** Vysvětlení rozsahu nebo záměrného vyloučení; default prázdný text.

**Vstupy:** `note: str = "".`

**Výsledek:** Vysvětlující řetězec; default je prázdný.

**Postup:** _manifest použije note pro tables_excluded; prázdný text nahradí větou vyloučeno z exportu.

**Vedlejší účinky:** Samotné přiřazení drží uvedenou hodnotu; související SQL a souborové účinky provádějí až popsaní spotřebitelé.

**Chyby a meze:** Poznámka sama žádnou tabulku nevylučuje a registry_summary ji nevrací.

**Návaznosti:** Pouze _manifest ve větvi tables_excluded.

**Čas a souběh:** Jde o zdrojová metadata bez časového okna.

<a id="field-data-subject-599ff4f27e365992"></a>
### `DataSubjectService.__init__.db`

**Zdroj:** `backend/services/data_subject_service.py:845`.

**Účel:** Requestová asynchronní DB session.

**Vstupy:** `Předaná db: AsyncSession.`

**Výsledek:** Tentýž objekt AsyncSession, který přijala dependency _service.

**Postup:** Konstruktor uloží db; metody používají jeho execute, stream_scalars, commit a rollback a předávají jej darovacímu helperu či suppression.

**Vedlejší účinky:** Konstruktor vytváří nebo drží pomocný objekt; tento krok sám neprovádí SQL ani commit.

**Chyby a meze:** Sdílení session nevytváří společnou atomickou transakci se soubory ani automatický rollback každé chyby.

**Návaznosti:** _count, _stream_rows, _log_export, deactivate, require_password_reauth a hard_delete.

**Čas a souběh:** Objekt patří ke konkrétní službě/requestu; neobsahuje zámek společný s jinými požadavky.

<a id="field-data-subject-0ae1e0ae8fe0ed47"></a>
### `DataSubjectService.__init__.audit`

**Zdroj:** `backend/services/data_subject_service.py:846`.

**Účel:** AuditService používající stejnou session.

**Vstupy:** `AuditService(db).`

**Výsledek:** Objekt AuditService vytvořený nad stejnou session.

**Postup:** _log_export, deactivate, odmítnutá reautentizace a hard_delete přidávají událost přes audit.log; commit provede jejich řídicí metoda.

**Vedlejší účinky:** Konstruktor vytváří nebo drží pomocný objekt; tento krok sám neprovádí SQL ani commit.

**Chyby a meze:** Auditní chyba se může šířit; exportní audit nastává až po vytvoření temp a jeho cleanup try.

**Návaznosti:** _log_export, deactivate, require_password_reauth při odmítnutí a hard_delete.

**Čas a souběh:** Objekt patří ke konkrétní službě/requestu; neobsahuje zámek společný s jinými požadavky.

<a id="field-data-subject-3c32c42733fd4bf2"></a>
### `DataSubjectService.__init__.token_repo`

**Zdroj:** `backend/services/data_subject_service.py:847`.

**Účel:** RefreshTokenRepository pro odvolání obnovovacích relací.

**Vstupy:** `RefreshTokenRepository(db).`

**Výsledek:** Objekt RefreshTokenRepository vytvořený nad stejnou session.

**Postup:** deactivate zavolá revoke_all_for_user; hard_delete tento objekt nepoužívá a refresh řádky maže přes registr.

**Vedlejší účinky:** Konstruktor vytváří nebo drží pomocný objekt; tento krok sám neprovádí SQL ani commit.

**Chyby a meze:** Odvolání refresh relací není fyzický výmaz účtu, F9 souhlasů nebo vzdálených kopií.

**Návaznosti:** Pouze deactivate přes revoke_all_for_user.

**Čas a souběh:** Objekt patří ke konkrétní službě/requestu; neobsahuje zámek společný s jinými požadavky.

<a id="field-data-subject-881109a4c0b3ac34"></a>
### `DataExportFormat.zip`

**Zdroj:** `backend/routers/data_subject.py:52`.

**Účel:** Osobní archiv včetně dostupných binárních příloh.

**Vstupy:** `Zdrojová hodnota zip; dotaz přijímá pouze zip nebo json.`

**Výsledek:** Člen DataExportFormat.zip s řetězcovou hodnotou zip.

**Postup:** Query při vynechání použije zip; export_my_data zvolí export_all_zip a application/zip.

**Vedlejší účinky:** Bez samostatného I/O; soubor vytváří až zvolená služba.

**Chyby a meze:** ZIP může obsahovat jen dostupné přílohy; úspěšný formát nezaručuje jejich úplnost nebo dešifrování.

**Návaznosti:** Validace query format a export_my_data.

**Čas a souběh:** Volba platí pro jediný požadavek; neukládá preferenci účtu.

<a id="field-data-subject-fbda4a749beb2775"></a>
### `DataExportFormat.json`

**Zdroj:** `backend/routers/data_subject.py:53`.

**Účel:** Jediný JSON pouze s metadaty příloh.

**Vstupy:** `Zdrojová hodnota json; dotaz přijímá pouze zip nebo json.`

**Výsledek:** Člen DataExportFormat.json s řetězcovou hodnotou json.

**Postup:** Při query format=json zvolí export_my_data export_all_json a application/json.

**Vedlejší účinky:** Bez samostatného I/O; soubor vytváří až zvolená služba.

**Chyby a meze:** JSON přílohy nepřikládá; metadata a files_complete nejsou zkouškou otevření jejich obsahu.

**Návaznosti:** Validace query format a export_my_data.

**Čas a souběh:** Volba platí pro jediný požadavek; neukládá preferenci účtu.

<a id="field-data-subject-eacc2a0e49c723d8"></a>
### `DeactivateResponse.status`

**Zdroj:** `backend/routers/data_subject.py:57`.

**Účel:** Výchozí deactivated; typ str.

**Vstupy:** `status: str = "deactivated".`

**Výsledek:** Řetězec deactivated v běžné odpovědi.

**Postup:** deactivate_my_account status nepředává, takže se použije default modelu.

**Vedlejší účinky:** Pouze sestavení odpovědi; žádný další SQL zápis.

**Chyby a meze:** Typ je str, nikoli Literal; slovo samo neprokazuje lokální odhlášení nebo samoobslužnou reaktivaci.

**Návaznosti:** Pydantic/FastAPI serializace odpovědi deaktivace.

**Čas a souběh:** Vzniká až po návratu služby s commitem.

<a id="field-data-subject-5544e0fdb9dd97ae"></a>
### `DeactivateResponse.user_id`

**Zdroj:** `backend/routers/data_subject.py:58`.

**Účel:** Povinné ID deaktivovaného účtu.

**Vstupy:** `user_id: int bez defaultu.`

**Výsledek:** Povinné celé číslo ID právě deaktivovaného účtu.

**Postup:** Handler do user_id předá current_user.id po návratu service.deactivate.

**Vedlejší účinky:** Pouze sestavení odpovědi.

**Chyby a meze:** Nejde o klientem volitelné cizí ID; samotná odpověď data účtu nevymaže.

**Návaznosti:** Pydantic/FastAPI serializace a příjemce odpovědi deaktivace.

**Čas a souběh:** Účet po deaktivaci zůstává v DB; pole vzniká po commitu služby.

<a id="field-data-subject-0459263a23e24c40"></a>
### `AccountDeleteRequest.confirm`

**Zdroj:** `backend/routers/data_subject.py:64`.

**Účel:** Výchozí False; handler musí vyžadovat True.

**Vstupy:** `confirm: bool, Field(default=False).`

**Výsledek:** Bool po modelové validaci; vynechání znamená False.

**Postup:** delete_my_account testuje not body.confirm a při False vyhodí 400 před heslovou reautentizací.

**Vedlejší účinky:** Model a test pole nic nemažou; True pouze umožní pokračovat k dalším kontrolám.

**Chyby a meze:** Není to ověření hesla ani potvrzení odvolání darování; strukturální chyba těla může skončit již 422.

**Návaznosti:** Přímo delete_my_account; require_password_reauth pole confirm nečte.

**Čas a souběh:** Kontrola předchází heslu a hard_delete, ale nevytváří souběhový zámek.

<a id="field-data-subject-85b529530263e6fb"></a>
### `AccountDeleteRequest.password`

**Zdroj:** `backend/routers/data_subject.py:72`.

**Účel:** Povinné současné heslo s min_length=1; do dokumentace nepatří skutečné heslo.

**Vstupy:** `password: str, Field(..., min_length=1).`

**Výsledek:** Povinný řetězec délky alespoň jednoho znaku.

**Postup:** Handler předá body.password do require_password_reauth; správnost rozhoduje verify_password_async vůči uloženému hashi.

**Vedlejší účinky:** Vlastní pole nic neověřuje; navazující odmítnutí zapíše audit a commit.

**Chyby a meze:** Chybějící/prázdný text odmítá model 422; samotné mezery strukturou projdou. Reauth může vrátit 401; skutečné heslo se do dokumentace ani auditu nekopíruje.

**Návaznosti:** delete_my_account a nepřímo require_password_reauth.

**Čas a souběh:** Heslo se ověřuje až po confirm a před hard_delete; úspěch není dlouhodobá rezervace účtu.

<a id="field-data-subject-0629916538f35590"></a>
### `AccountDeleteResponse.status`

**Zdroj:** `backend/routers/data_subject.py:83`.

**Účel:** Výchozí deleted; běžný str.

**Vstupy:** `status: str = "deleted".`

**Výsledek:** Řetězec deleted z výchozí hodnoty modelu.

**Postup:** Handler status nepředává; Pydantic použije zdrojový default.

**Vedlejší účinky:** Samotná validace a serializace pole neprovádí další mazání nebo síťový požadavek.

**Chyby a meze:** Typ str není Enum; slovo neprokazuje fyzický výmaz každé kopie nebo zbytku.

**Návaznosti:** Pydantic/FastAPI serializace a HTTP příjemce; mobilní AccountDeleteResult toto pole v současné výsledkové cestě nečte.

**Čas a souběh:** Výsledek vzniká po návratu služby; souborový úklid mohl být částečný a pozdní chyba mohla nastat po SQL commitu.

<a id="field-data-subject-db59cf795fe0aea3"></a>
### `AccountDeleteResponse.user_id`

**Zdroj:** `backend/routers/data_subject.py:84`.

**Účel:** Povinné ID zachycené před fyzickým smazáním.

**Vstupy:** `user_id: int.`

**Výsledek:** Povinné celé číslo dřívějšího vlastníka účtu.

**Postup:** Handler zachytí current_user.id ještě před await hard_delete a vloží jej do odpovědi.

**Vedlejší účinky:** Samotná validace a serializace pole neprovádí další mazání nebo síťový požadavek.

**Chyby a meze:** Po odpovědi už původní účet nemusí existovat; nejde o ID volené klientem.

**Návaznosti:** Pydantic/FastAPI serializace a HTTP příjemce; mobilní AccountDeleteResult toto pole v současné výsledkové cestě nečte.

**Čas a souběh:** Výsledek vzniká po návratu služby; souborový úklid mohl být částečný a pozdní chyba mohla nastat po SQL commitu.

<a id="field-data-subject-bac506d4e9dbd1d2"></a>
### `AccountDeleteResponse.total_rows`

**Zdroj:** `backend/routers/data_subject.py:85`.

**Účel:** Předběžný součet registrovaných counts; nezahrnuje User ani všechny kaskády.

**Vstupy:** `total_rows: int.`

**Výsledek:** Celé číslo sum(result["deleted"].values()).

**Postup:** Handler sečte předběžné COUNT všech delete-enabled skupin včetně nul.

**Vedlejší účinky:** Samotná validace a serializace pole neprovádí další mazání nebo síťový požadavek.

**Chyby a meze:** Neobsahuje User, všechny kaskády nebo skutečné DELETE rowcount; souběh může výsledky změnit.

**Návaznosti:** Pydantic/FastAPI serializace a HTTP příjemce; mobilní AccountDeleteResult toto pole čte.

**Čas a souběh:** Výsledek vzniká po návratu služby; souborový úklid mohl být částečný a pozdní chyba mohla nastat po SQL commitu.

<a id="field-data-subject-8e57011ed9bb788c"></a>
### `AccountDeleteResponse.files_deleted`

**Zdroj:** `backend/routers/data_subject.py:86`.

**Účel:** Doložený počet odstraněných osobních upload souborů.

**Vstupy:** `files_deleted: int.`

**Výsledek:** Celé číslo potvrzeně odstraněných osobních upload souborů.

**Postup:** Handler převezme result["files_deleted"], získané uploadovým _smaz_strom po commitu.

**Vedlejší účinky:** Samotná validace a serializace pole neprovádí další mazání nebo síťový požadavek.

**Chyby a meze:** Nepřičítá již chybějící soubor, darovací outbox, tréninkové artefakty nebo externí kopie.

**Návaznosti:** Pydantic/FastAPI serializace a HTTP příjemce; mobilní AccountDeleteResult toto pole čte.

**Čas a souběh:** Výsledek vzniká po návratu služby; souborový úklid mohl být částečný a pozdní chyba mohla nastat po SQL commitu.

<a id="field-data-subject-74675d4663d6417b"></a>
### `AccountDeleteResponse.deleted`

**Zdroj:** `backend/routers/data_subject.py:87`.

**Účel:** Dict předběžných počtů jednotlivých delete-enabled skupin.

**Vstupy:** `deleted: dict[str, int].`

**Výsledek:** Mapa str → int předběžných počtů registrovaných skupin.

**Postup:** Handler předá result["deleted"]; služba ji naplnila před explicitním mazáním.

**Vedlejší účinky:** Samotná validace a serializace pole neprovádí další mazání nebo síťový požadavek.

**Chyby a meze:** Název neznamená skutečné rowcount každého DELETE; nezahrnuje zvláštní User ani všechny FK změny.

**Návaznosti:** Pydantic/FastAPI serializace a HTTP příjemce; mobilní AccountDeleteResult toto pole v současné výsledkové cestě nečte.

**Čas a souběh:** Výsledek vzniká po návratu služby; souborový úklid mohl být částečný a pozdní chyba mohla nastat po SQL commitu.

<a id="field-data-subject-5f2d95ddf0a6da3d"></a>
### `AccountDeleteResponse.files_cleanup_pending`

**Zdroj:** `backend/routers/data_subject.py:91`.

**Účel:** Výchozí 0; nedokončené nebo neověřitelné uploads, někdy spodní mez.

**Vstupy:** `files_cleanup_pending: int = 0.`

**Výsledek:** Celé číslo pending osobních uploads; zdrojový default 0.

**Postup:** Handler použije int(result.get("files_cleanup_pending") or 0).

**Vedlejší účinky:** Samotná validace a serializace pole neprovádí další mazání nebo síťový požadavek.

**Chyby a meze:** Neověřitelná větev může zastupovat více souborů. Nezahrnuje donation_files_pending; nula není úplný fyzický výmaz.

**Návaznosti:** Pydantic/FastAPI serializace a HTTP příjemce; mobilní AccountDeleteResult toto pole v současné výsledkové cestě nečte.

**Čas a souběh:** Výsledek vzniká po návratu služby; souborový úklid mohl být částečný a pozdní chyba mohla nastat po SQL commitu.

<a id="field-data-subject-34b9af3f2b507b82"></a>
### `AccountDeleteResponse.had_donation`

**Zdroj:** `backend/routers/data_subject.py:95`.

**Účel:** Optional bool: žádná identita=False, existující=True, neověřeno=None.

**Vstupy:** `had_donation: Optional[bool] = None.`

**Výsledek:** True při alespoň jedné místní identitě, False při žádné, None při neověření.

**Postup:** Handler převezme result.get("had_donation") bez převodu None na False.

**Vedlejší účinky:** Samotná validace a serializace pole neprovádí další mazání nebo síťový požadavek.

**Chyby a meze:** Existence místní identity nevyhledává všechny historické importy ani stažené kopie.

**Návaznosti:** Pydantic/FastAPI serializace a HTTP příjemce; mobilní AccountDeleteResult toto pole v současné výsledkové cestě nečte.

**Čas a souběh:** Odpověď vzniká po návratu hard_delete; darovací trojice zachycuje dřívější místní stav před výmazem.

<a id="field-data-subject-83e5a9e51b755df5"></a>
### `AccountDeleteResponse.donation_revoked`

**Zdroj:** `backend/routers/data_subject.py:96`.

**Účel:** Optional bool: existující identity bez active=True; bez identity nebo neověřeno=None.

**Vstupy:** `donation_revoked: Optional[bool] = None.`

**Výsledek:** U existujících identit True bez aktivní identity, False s aktivní; bez identity nebo při neověření None.

**Postup:** Handler zachová result.get("donation_revoked"); helper testoval přesný stav active.

**Vedlejší účinky:** Samotná validace a serializace pole neprovádí další mazání nebo síťový požadavek.

**Chyby a meze:** True neprokazuje odvolání souhlasu službou, HTTP DELETE, přijetí zprávy ani výmaz výzkumného importu.

**Návaznosti:** Pydantic/FastAPI serializace a HTTP příjemce; mobilní AccountDeleteResult toto pole v současné výsledkové cestě nečte.

**Čas a souběh:** Odpověď vzniká po návratu hard_delete; darovací trojice zachycuje dřívější místní stav před výmazem.

<a id="field-data-subject-61049b7042257542"></a>
### `AccountDeleteResponse.donation_sent_not_revoked`

**Zdroj:** `backend/routers/data_subject.py:98`.

**Účel:** Optional int: jen data/sent balíčky aktivních identit; neověřeno=None.

**Vstupy:** `donation_sent_not_revoked: Optional[int] = None.`

**Výsledek:** Počet data/sent balíčků místních aktivních identit; bez aktivních 0, při neověření None.

**Postup:** Handler zachová result.get("donation_sent_not_revoked"); helper COUNT filtruje účet, active identity, kind=data a status=sent.

**Vedlejší účinky:** Samotná validace a serializace pole neprovádí další mazání nebo síťový požadavek.

**Chyby a meze:** Není to počet objektů z živé schránky, všech odeslání, downloaded_at nebo odvozených kopií; null není nula.

**Návaznosti:** Pydantic/FastAPI serializace a HTTP příjemce; mobilní AccountDeleteResult toto pole v současné výsledkové cestě nečte.

**Čas a souběh:** Odpověď vzniká po návratu hard_delete; darovací trojice zachycuje dřívější místní stav před výmazem.

<a id="field-data-subject-cde21b1bd986eae5"></a>
### `<module>.EXPORT_SCHEMA_VERSION`

**Zdroj:** `backend/services/data_subject_service.py:129`.

**Účel:** Verze schématu osobního exportu 1.

**Vstupy:** `EXPORT_SCHEMA_VERSION = 1.`

**Výsledek:** Celé číslo 1 v manifest.schema_version.

**Postup:** _manifest převezme pevnou verzi schématu.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Verze schématu není identita sestavy nebo nasazení.

**Návaznosti:** Pouze _manifest.

**Čas a souběh:** Zdrojová konstanta bez časového přepočtu.

<a id="field-data-subject-8a2e88fef2186c92"></a>
### `<module>.APP_VERSION`

**Zdroj:** `backend/services/data_subject_service.py:131`.

**Účel:** Pevné osobní exportní metadata 1.0.0, nikoli aktuální build backendu.

**Vstupy:** `APP_VERSION = "1.0.0".`

**Výsledek:** Řetězec 1.0.0 v manifest.app_version.

**Postup:** _manifest kopíruje zdejší pevnou hodnotu, nikoli build_info.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Tato historická exportní hodnota neudává dnešní backend, APK ani běžící instalaci.

**Návaznosti:** Pouze _manifest.

**Čas a souběh:** Nemění se podle dne nebo konkrétního exportu.

<a id="field-data-subject-a580a2ffdae9984b"></a>
### `<module>.STREAM_BATCH`

**Zdroj:** `backend/services/data_subject_service.py:133`.

**Účel:** DB stream dávka 1000; není celkový paměťový limit.

**Vstupy:** `STREAM_BATCH = 1000.`

**Výsledek:** Celé číslo 1000 pro execution_options(yield_per=...).

**Postup:** _stream_rows jej předá SQLAlchemy před stream_scalars.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Jde o dávkování ORM čtení, nikoli limit všech řádků, paměti ZIP příloh nebo délky HTTP.

**Návaznosti:** Pouze _stream_rows.

**Čas a souběh:** Řádky se zpracovávají postupně; nepřidává ORDER BY ani společný cutoff.

<a id="field-data-subject-3225cd46fa6fb71d"></a>
### `<module>.SCOPE_USER_ID`

**Zdroj:** `backend/services/data_subject_service.py:136`.

**Účel:** Přímé vlastnictví user_id.

**Vstupy:** `SCOPE_USER_ID = "user_id"          # WHERE model.user_id == uid.`

**Výsledek:** Řetězec user_id jako default OwnedTable.scope.

**Postup:** Default položek registru směřuje do fallback model.user_id == uid; _condition tuto konstantu samostatně neporovnává.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Fallback přijme i jiný neznámý scope; není to validovaný Enum.

**Návaznosti:** Deklarace defaultu OwnedTable.scope.

**Čas a souběh:** Vlastnictví se vyhodnotí až při příslušném SQL.

<a id="field-data-subject-05c3ae804c0c8860"></a>
### `<module>.SCOPE_VIA_MEALS`

**Zdroj:** `backend/services/data_subject_service.py:137`.

**Účel:** Nepřímé vlastnictví via_meals.

**Vstupy:** `SCOPE_VIA_MEALS = "via_meals"      # WHERE model.meal_id IN (SELECT id FROM meals WHERE user_id == uid).`

**Výsledek:** Řetězec via_meals pro meal_aliases.

**Postup:** _condition při shodě použije meal_id IN SELECT Meal.id WHERE Meal.user_id == uid.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Nepřidává filtr logického smazání; očekává model s meal_id.

**Návaznosti:** Položka meal_aliases a _condition.

**Čas a souběh:** Podmínka platí pro konkrétní SELECT/DELETE bez rezervace mezi příkazy.

<a id="field-data-subject-8a0650311d5d1749"></a>
### `<module>.SCOPE_VIA_SUPPLIES`

**Zdroj:** `backend/services/data_subject_service.py:139`.

**Účel:** Nepřímé vlastnictví via_supplies.

**Vstupy:** `SCOPE_VIA_SUPPLIES = "via_supplies"  # WHERE model.supply_id IN (SELECT id FROM user_supplies WHERE user_id == uid).`

**Výsledek:** Řetězec via_supplies pro supply_operation_receipts.

**Postup:** _condition při shodě použije supply_id IN SELECT UserSupply.id WHERE UserSupply.user_id == uid.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Nepřidává filtr logického smazání; očekává model s supply_id.

**Návaznosti:** Položka supply_operation_receipts a _condition.

**Čas a souběh:** Podmínka platí pro konkrétní SELECT/DELETE bez rezervace mezi příkazy.

<a id="field-data-subject-20c3860d2feee27b"></a>
### `<module>.REDACT_PATTERNS`

**Zdroj:** `backend/services/data_subject_service.py:144`.

**Účel:** Devět case-insensitive podřetězců názvů sloupců.

**Vstupy:** `REDACT_PATTERNS: tuple[str, ...] = (.`

**Výsledek:** Tuple devíti řetězcových vzorů a jeho seznamová kopie v manifestu.

**Postup:** _should_redact porovná podřetězce s column_name.lower(); _manifest zveřejní použité vzory.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Nejde o rekurzivní kontrolu obsahu nebo univerzální detektor tajemství. None se nenahrazuje, prázdný citlivý řetězec ano.

**Návaznosti:** _should_redact a _manifest.

**Čas a souběh:** Stejné vzory platí při serializaci každého řádku; žádné časové okno.

<a id="field-data-subject-e63fc4d22710f099"></a>
### `<module>.OWNED_TABLES`

**Zdroj:** `backend/services/data_subject_service.py:174`.

**Účel:** Ručně řazených 62 skupin, 56 exportovaných a 61 explicitně mazaných.

**Vstupy:** `OWNED_TABLES: list[OwnedTable] = [.`

**Výsledek:** Seznam 62 OwnedTable položek; 56 export a 61 explicitní delete.

**Postup:** Exporty čtou include_in_export, hard_delete include_in_hard_delete; manifest a registry_summary publikují zvolená metadata.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Seznam je ruční a mutovatelný; frozen položek nečiní list neměnným. Nezahrnuje zvláštní User, všechny zálohy nebo nepřímé kopie.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Položka `audit_logs` má dál `include_in_hard_delete=False`; poznámka a komentář nově uvádějí výjimku R8-D2: záznamy akcí `glucose.manual_updated` a `glucose.manual_deleted` maže `hard_delete` v kroku 5c přes `AUDIT_AKCE_MAZANE_SE_SMAZANIM_UCTU`. Počty 62/56/61 platí i na HEAD.

**Návaznosti:** export_all_zip/json, _manifest, hard_delete a registry_summary.

**Čas a souběh:** Pořadí dětí před rodiči má význam pro explicitní DELETE; nezajišťuje izolaci souběžných dat.

<a id="field-data-subject-1c26346b3b6b7a5e"></a>
### `<module>.TRASH_DIRNAME`

**Zdroj:** `backend/services/data_subject_service.py:486`.

**Účel:** Jméno .trash pod upload kořenem.

**Vstupy:** `TRASH_DIRNAME = ".trash".`

**Výsledek:** Řetězec .trash v cestě pod upload_dir.

**Postup:** _trash_root připojí pevné jméno koše.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Samotný řetězec neověřuje dostupnost, oprávnění ani skutečný diskový cíl.

**Návaznosti:** Pouze _trash_root.

**Čas a souběh:** Neobsahuje stáří nebo plánovač.

<a id="field-data-subject-109016f3dbf5ac37"></a>
### `<module>.StavCesty`

**Zdroj:** `backend/services/data_subject_service.py:502`.

**Účel:** Typový trojstav ano/ne/nevim.

**Vstupy:** `StavCesty = Literal["ano", "ne", "nevim"].`

**Výsledek:** Typový alias Literal[ano, ne, nevim].

**Postup:** Anotuje výstupy _stav_cesty_s_chybou a _stav_cesty; jejich těla určují skutečný stav.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Anotace sama nevykonává runtime validaci a nevim se nesmí převést na potvrzené ne.

**Návaznosti:** Návratové anotace obou stavových helperů.

**Čas a souběh:** Stav pochází z okamžitého stat/lstat a nezamyká následné použití cesty.

<a id="field-data-subject-b02bf9d60c0549a1"></a>
### `<module>.KOS_MIN_STARI`

**Zdroj:** `backend/services/data_subject_service.py:654`.

**Účel:** Výchozí minimální stáří koše 24 hodin.

**Vstupy:** `KOS_MIN_STARI = timedelta(hours=24).`

**Výsledek:** timedelta 24 hodin jako výchozí min_stari.

**Postup:** uklid_kose porovná ted - čas z názvu s min_stari; pouze menší stáří ponechá.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Caller může předat jiné min_stari; nejde o dobu od mtime ani důkaz spuštěného plánovače.

**Návaznosti:** Výchozí argument uklid_kose.

**Čas a souběh:** Přesná rovnost 24 hodin podmínku splňuje, živý účet se přesto ponechává.

<a id="field-data-subject-edeb87a8f8861373"></a>
### `<module>._KOS_POLOZKA`

**Zdroj:** `backend/services/data_subject_service.py:655`.

**Účel:** Regex podporovaného názvu koše s UTC časem.

**Vstupy:** `_KOS_POLOZKA = re.compile(r"^(\d+)-(\d{8}T\d{12})$").`

**Výsledek:** Předkompilovaný regex pro číselné uid a UTC razítko v názvu položky.

**Postup:** _rozeber_polozku_kose zkusí match a potom strptime data.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Shoda tvaru sama neověřuje platné datum ani nepřítomnost účtu v DB.

**Návaznosti:** Pouze _rozeber_polozku_kose.

**Čas a souběh:** Regex nečte mtime; čas z názvu interpretuje až helper jako UTC.

<a id="field-data-subject-233daac704c5551c"></a>
### `<module>.ODLOZENO_PRIPONA`

**Zdroj:** `backend/services/data_subject_service.py:665`.

**Účel:** Přípona .odlozeno pro trvalou značku.

**Vstupy:** `ODLOZENO_PRIPONA = ".odlozeno".`

**Výsledek:** Řetězec .odlozeno.

**Postup:** _zapis_znacku_odlozeno jej připojí ke jménu; uklid_kose podle endswith zvolí větev původního upload adresáře.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Značka se nemusí podařit vytvořit a nevytváří frontu pro darovací outbox nebo temp exporty.

**Návaznosti:** _zapis_znacku_odlozeno a uklid_kose.

**Čas a souběh:** Po zápisu se uplatní stejné minimální stáří a kontrola živosti jako u koše.

<a id="field-data-subject-fb8bcaf17359a275"></a>
### `<module>._KOS_ZNACKA`

**Zdroj:** `backend/services/data_subject_service.py:666`.

**Účel:** Regex podporovaného názvu odložené značky.

**Vstupy:** `_KOS_ZNACKA = re.compile(r"^(\d+)-(\d{8}T\d{12})\.odlozeno$").`

**Výsledek:** Předkompilovaný regex stejného razítka s příponou .odlozeno.

**Postup:** _rozeber_polozku_kose jej zkusí po neúspěchu _KOS_POLOZKA a převede datum.

**Vedlejší účinky:** Samotná deklarace nastaví metadata, typ nebo předkompilovaný vzor; neprovádí DB, síťové ani souborové operace.

**Chyby a meze:** Rozpoznané jméno není dokladem obsahu značky nebo úspěšného fyzického výmazu.

**Návaznosti:** Pouze _rozeber_polozku_kose.

**Čas a souběh:** Úklid později vyhodnotí UTC stáří z názvu, nikoli mtime značky.

## Testy opětovného ověření hesla a smazání účtu

<a id="account-delete-stepup-testy-modul"></a>
### Modul `test_account_delete_stepup_2026_07.py`

**Účel a místo v systému:** Soubor `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 1–176, popisuje zamýšlené chování opětovného ověření hesla před smazáním účtu. Odděluje dvě vrstvy: dva asynchronní testy volají importovanou službu s jednoduchými náhradami databáze a auditu; pět synchronních testů připravuje požadavky přes testovacího klienta a náhradní službu. Osmý test pouze prohlíží signatury exportu a deaktivace.

Tato část doplňuje [produkční ověření hesla](#symbol-9584e7da2917fc09), [mazání ve službě](#symbol-2f1dfe9a63b5a7ca) a [koncový bod smazání](#symbol-14b7633c94541d91). Jejich dřívější zdrojové hranice zůstávají vlastními doklady. Testovací náhrada neprokazuje skutečné odstranění souborů, databázových řádků ani výzkumných souhlasů. Souvislost s přímými testy služby vysvětluje také [přehled testů účtu F9](../../vyvoj/testy-f9-schranka-profil-ucet.md).

**Vstupy, struktura a výstup:** Modul importuje `pytest`, části FastAPI, `TestClient`, limiter, router vlastních dat, `DataSubjectService` a funkci hašování hesla. Těla těchto importovaných závislostí tento přezkum nečetl. Obsahuje čtyři třídy, devatenáct deklarací funkcí a metod a dvě anonymní funkce. Devatenáct deklarací tvoří jeden samostatný pomocník, dvě fixtures, osm testů a osm metod. Z osmi testů je šest synchronních a dva asynchronní. Spolu s kontextem souboru jde o 26 evidovaných kontextů, nikoli 26 testů nebo nových produkčních funkcí.

**Účinky a chyby:** Případný import vyhodnotí importy, dekorátory a globální testovací hodnotu hesla; samotná těla testů tím ještě neproběhnou. Chyba závislosti či dekorátoru může zabránit i sběru testů. Tento přezkum soubor neimportoval, testy nesbíral ani nespouštěl: veškeré popsané výsledky jsou záměry kontrol ve zdrojovém textu, `NOT_EXECUTED`.

**Hranice ověření:** Hodnoty hesel, identit, IP adres, hlaviček, diagnostických textů a čísel modelujících data zůstaly skryté. Zpřístupněny byly jen jednotlivě klasifikované softwarové značky, názvy polí, stavové kódy, počítadla volání a konečný počet opakování. Nejde o doklad bezpečnosti skutečného účtu, izolace databáze či úspěšného běhu aplikace.

**Čas, souběh a vyhodnocování:** Vlastní těla nezavádějí časový limit požadavku, opakování po chybě ani paralelní provádění. Dva testy používají asynchronní značku; její zapojení závisí na nepřečteném prostředí pytest. Běžné příkazy `assert` při optimalizaci Pythonu `-O` odpadají, ale požadavky, volání služby, introspekce a další výrazy umístěné mimo ně mohou dál proběhnout. Takový běh proto nemá stejnou důkazní hodnotu.

<a id="symbol-e0139e59c883e057"></a>
### `setup_schema` — Fixture s rozsahem relace

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 24–26; `()`.

**Vstupy, postup a výstup:** Přijímá řízení od pytest; dekorátor výslovně určuje `scope="session"`. Vlastní tělo pouze jednou předá řízení příkazem `yield` bez hodnoty a při běžném pokračování skončí. Předaná hodnota je `None`.

**Účinky a návaznosti:** Tělo nevytváří ani nemaže schéma, neprovádí SQL a neotevírá databázi. Dekorátor zde nemá argument `autouse`. Název fixture ani skrytý komentář neprokazují, zda přepisuje jinou fixture nebo zda se při sběru skutečně použije.

**Chyby, meze a čas:** Vlastní obnova po chybě ani blok `finally` zde nejsou. Rozvržení, ostatní fixtures a jejich chyby řídí nepřečtené prostředí pytest; samotná deklarace není dokladem bezpečného testovacího schématu.

<a id="symbol-79f15aef009df5b6"></a>
### `_User` — Jednoduchý objekt uživatele pro test

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 32–37; `class _User`.

**Vstupy, postup a výstup:** Třída nemá výslovně uvedenou produkční nadtřídu. Deklaruje konstruktor, který při vytvoření instance nastaví identifikační atributy a hašované heslo. Po úspěšném dokončení vznikne objekt s `id`, `email`, `username` a `hashed_password`.

**Účinky a návaznosti:** Samotná definice třídy nehašuje heslo ani neotevírá databázi. Instance používají oba asynchronní testy a první callback klientské fixture. Jde o podobu uživatele pro test, nikoli o validovaný produkční model účtu.

**Chyby, meze a čas:** Při selhání konstruktoru může být objekt nastaven jen částečně; volající nedostane úspěšně vytvořenou instanci. Vlastní třída chyby nezachytává a neslibuje politiku hesel ani izolaci importované funkce hašování.

<a id="symbol-307ae54da7807330"></a>
### `_User.__init__` — Naplnění testovacího uživatele

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 33–37; `(self)`.

**Vstupy, postup a výstup:** Vstupem je nová instance a globální testovací hodnota `PW`, jejíž obsah zde není uveden. Postupně nastaví `id`, `email` a `username` ze skrytých hodnot; poté nastaví `hashed_password` výsledkem `hash_password(PW)`. Výslovná návratová hodnota není, tedy `None`.

**Účinky a návaznosti:** Účinkem je zápis atributů a volání importované funkce hašování. Vlastní tělo neprovádí databázový zápis, přihlášení ani commit. Vyvolává se při každém přímém vytvoření `_User`.

**Chyby, meze a čas:** Chyba hašování nebo přiřazení se šíří ven; dřívější atributy se nevracejí zpět. Algoritmus hašování, jeho náklady a bezpečnost nebyly tímto čtením ověřeny. Časovou mez tělo nestanovuje.

<a id="symbol-abcba9f97307aba0"></a>
### `_FakeDb` — Náhrada počítající volání commit

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 40–45; `class _FakeDb`.

**Vstupy, postup a výstup:** Deklaruje konstruktor a asynchronní metodu `commit`. Instance uchovává jediné vlastní počítadlo `commits`; pomocník `_service_with_spy` ji připojí jako `svc.db`. Výstupem konstrukce je objekt s tímto omezeným rozhraním.

**Účinky a návaznosti:** Definice třídy sama neprovádí SQL ani transakci. Počet zaznamenaných volání umožňuje odmítacímu testu zkontrolovat očekávané rozhraní služby.

**Chyby, meze a čas:** Objekt není databázová relace a nepředstavuje trvalost či atomickou transakci. Chyby konstruktoru a metody se nezachytávají; žádný vlastní rollback ani souběžné řízení zde není.

<a id="symbol-22ba95954c6e851f"></a>
### `_FakeDb.__init__` — Vynulování počítadla

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 41–42; `(self)`.

**Vstupy, postup a výstup:** Nastaví `self.commits` na softwarovou počáteční hodnotu `0`; výstupem je změněná instance a implicitní návrat `None`. Další vstup nepotřebuje.

**Účinky a návaznosti:** Jde pouze o přiřazení atributu v paměti při konstrukci `_FakeDb`. Nula nepopisuje obsah databáze ani počet zdravotních záznamů.

**Chyby, meze a čas:** Případná chyba přiřazení se šíří ven. Tělo nemá obnovu, čekání ani synchronizaci; skutečná databázová infrastruktura se z něj nedá odvodit.

<a id="symbol-c2d1261fb1fb30bb"></a>
### `_FakeDb.commit` — Zaznamenání jednoho volání

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 44–45; `async (self)`.

**Vstupy, postup a výstup:** Při vykonání korutiny zvýší existující `self.commits` o `1` a implicitně vrátí `None`. Pouhé vytvoření korutiny ještě tento účinek neprovede.

**Účinky a návaznosti:** Změna proběhne jen v paměti; vlastní tělo neobsahuje `await`, SQL ani skutečný commit. Importovaná služba může tuto metodu použít přes náhradu `svc.db`, její tělo však tento přezkum znovu nečetl.

**Chyby, meze a čas:** Chybějící nebo nekompatibilní atribut a chyba přiřazení se šíří ven. Hodnota `1` je dokladem zamýšleného počtu volání náhrady, nikoli potvrzením databázové trvalosti. Vlastní časové řízení zde není.

<a id="symbol-bea9ea9943be7290"></a>
### `_SpyAudit` — Auditní pozorovatel v paměti

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 48–53; `class _SpyAudit`.

**Vstupy, postup a výstup:** Třída deklaruje konstruktor se seznamem `entries` a asynchronní metodu `log`. Pomocník služby ji dosadí jako `svc.audit`; odmítací test následně prohlíží uložené položky.

**Účinky a návaznosti:** Úspěšná konstrukce vrací pozorovatele, nikoli skutečný auditní backend. Samotná deklarace ani její vlastní metody nezapisují soubor, databázi či síťový audit.

**Chyby, meze a čas:** Výjimky při konstrukci a přidávání položek nejsou zachyceny. Seznam neprokazuje úplnost či trvalost produkčního auditu ani redakci všech citlivých údajů.

<a id="symbol-23cb334784d62562"></a>
### `_SpyAudit.__init__` — Nový seznam auditních položek

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 49–50; `(self)`.

**Vstupy, postup a výstup:** Pro každou novou instanci vytvoří prázdný seznam `entries`. Explicitně nic nevrací, tedy vrátí `None`; vstupem je pouze instance.

**Účinky a návaznosti:** Přiřazuje vlastní měnitelný seznam, nikoli sdílený globální logger. Po vytvoření jej používá `log` a oba testy opětovného ověření hesla.

**Chyby, meze a čas:** Při selhání přiřazení chyba pokračuje volajícímu. Není zde validace formátu záznamu, perzistence, časové razítko ani vlastní synchronizace.

<a id="symbol-d7eccae126e6ff95"></a>
### `_SpyAudit.log` — Uložení argumentů auditního volání

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 52–53; `async (self, **kw)`.

**Vstupy, postup a výstup:** Přijme slovník pojmenovaných argumentů `kw` a přidá jej do `entries`; implicitně vrátí `None`. Vlastní účinek nastane při vykonání korutiny.

**Účinky a návaznosti:** Neprovádí hlubokou kopii hodnot, formátování ani serializaci. Vnořené objekty tak zůstávají odkazovanými hodnotami. Odmítací test později čte seznam a jeho řetězcovou podobu.

**Chyby, meze a čas:** Chybějící seznam nebo selhání `append` se šíří ven. Tato metoda sama neprovádí redakci a neprokazuje bezpečnost skutečného auditního úložiště; vlastní I/O ani čekání v ní nejsou.

<a id="symbol-2aab9b1f99454128"></a>
### `_service_with_spy` — Sestavení služby pro dva přímé testy

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 57–61; `()`.

**Vstupy, postup a výstup:** Z importované třídy vytvoří objekt voláním `DataSubjectService.__new__(DataSubjectService)`, nastaví `db` na `_FakeDb` a `audit` na `_SpyAudit`, poté vrátí objekt služby. Výslovně nevolá `__init__`.

**Účinky a návaznosti:** Dva asynchronní testy tím získají službu se dvěma nahrazenými atributy. Vlastní kód vytváří a upravuje objekty v paměti; chování importovaného `__new__` ani ostatních metod nebylo znovu čteno.

**Chyby, meze a čas:** Selhání vytvoření nebo přiřazení zabrání návratu; objekt může být rozpracovaný. Obcházení explicitního konstruktoru neprokazuje úplnost všech potřebných atributů ani bezpečnost služby vůči skutečné databázi. Obnova zde není.

<a id="symbol-6d1d17c155f63653"></a>
### `test_reauth_accepts_correct_password` — Přijaté heslo bez odmítacího auditu

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 65–68; `async ()`.

**Vstupy, postup a výstup:** Sestaví službu pomocníkem, vytvoří `_User` a vyčká na `require_password_reauth(user, PW)`. Poté běžným `assert` vyžaduje prázdný auditní seznam. Při dokončení vrací implicitně `None`.

**Účinky a návaznosti:** Hašování a importované volání služby jsou mimo `assert`. Test nekontroluje návratovou hodnotu služby ani počet commitů. Jeho záměrem je tato konkrétní kombinace přijetí a nepřítomnosti auditu, nikoli úplné ověření autentizační politiky.

**Chyby, meze a čas:** Chyba konstrukce, služby nebo čtení atributu se šíří ven; neprázdný seznam vede při úspěšném vyhodnocení podmínky k chybě kontroly. Při `-O` zůstávají volání služby i hašování, kontrola seznamu zmizí. Skutečný běh je `NOT_EXECUTED`.

<a id="symbol-8e72d083b3f30562"></a>
### `test_reauth_rejects_and_audits` — Odmítnutí a omezená kontrola redakce

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 73–85; `async (bad)`.

**Vstupy, postup a výstup:** Parametr `bad` pochází ze dvou skrytých řetězcových variant a `None`. Uvnitř `pytest.raises(HTTPException)` vyčká na službu s uživatelem, parametrem a skrytými hodnotami IP a UA. Následně očekává status `401`, přesně seznam akcí `["account.delete_denied"]` a jeden zaznamenaný commit.

**Účinky a návaznosti:** Vytvoří `trail = str(audit.entries)` a vyžaduje, aby neobsahoval `PW`. Pokud je `bad` pravdivé, vyžaduje také nepřítomnost jeho hodnoty. To jsou omezené podřetězcové kontroly dvou hodnot; všechny argumenty auditu, obsah IP či UA ani obecnou redakci nekontroluje. Při nepravdivém `bad` druhá kontrola neproběhne.

**Chyby, meze a čas:** Neočekávaná či chybějící výjimka, jiný status, audit nebo počítadlo nesplní zamýšlené kontroly. Samotná konverze či přístup k atributu mohou selhat jinou chybou. Při `-O` zůstává kontext `raises`, volání a vytvoření `trail`, běžné asserty včetně výrazu seznamu akcí odpadají. Výsledek nebyl spuštěním ověřen.

<a id="symbol-c00ab23aad87ae69"></a>
### `_SpyService` — Náhrada služby pro požadavkové testy

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 89–102; `class _SpyService`.

**Vstupy, postup a výstup:** Konstruktor uloží příznak přijatelnosti hesla a dvě počítadla. Asynchronní metody nabízejí opětovné ověření hesla a smazání. `client_and_spy` vytvoří jednu instanci a druhý callback ji poskytne místo importované služby.

**Účinky a návaznosti:** Výstupem je pozorovatelná testovací náhrada. Definice třídy neprovádí skutečné přihlášení nebo smazání; její metody mění počítadla a vracejí připravená data.

**Chyby, meze a čas:** Náhrada obchází produkční kryptografii, audit, databázi a soubory. Podporuje pouze zde viditelné rozhraní, nikoli celou službu. Výjimky nemá čím zachytit či vrátit účinky zpět.

<a id="symbol-e247c08ff5f6d8c5"></a>
### `_SpyService.__init__` — Počáteční stav náhradní služby

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 90–93; `(self, password_ok=True)`.

**Vstupy, postup a výstup:** Přijme softwarový příznak `password_ok`, jehož výchozí hodnota je `True`, uloží jej a nastaví `reauth_calls` i `delete_calls` na `0`. Vrací implicitně `None`.

**Účinky a návaznosti:** Jde o tři atributy instance v paměti; neprobíhá přihlášení, vytvoření účtu ani databázová inicializace. Fixture používá konstruktor bez výslovného argumentu.

**Chyby, meze a čas:** Při selhání některého přiřazení dřívější atributy zůstávají nastavené. Vlastní obnova, časové řízení a souběžná ochrana nejsou přítomny.

<a id="symbol-5903d463eb60017f"></a>
### `_SpyService.require_password_reauth` — Rozhodnutí náhrady podle hesla

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 95–98; `async (self, _user, password, **_kw)`.

**Vstupy, postup a výstup:** Nejprve zvýší `reauth_calls` o `1`. Pokud je příznak `password_ok` nepravdivý nebo se předané heslo liší od skrytého `PW`, vyvolá `HTTPException` se statusem `401` a skrytým diagnostickým detailem. Jinak implicitně vrátí `None`.

**Účinky a návaznosti:** Argument uživatele a další pojmenované argumenty ignoruje. Čítač vzroste i na odmítací větvi. Vlastní tělo nehašuje heslo, nezjišťuje stav účtu, nezapisuje audit a neprovádí DB operaci.

**Chyby, meze a čas:** Chyby porovnání, pravdivostního vyhodnocení, atributů či konstrukce výjimky se šíří ven a počítadlo se nevrací zpět. Porovnání s testovacím literálem není dokladem produkční politiky hesel, kryptografie ani konstantního času.

<a id="symbol-4af0dd2edeb010d1"></a>
### `_SpyService.hard_delete` — Připravená odpověď bez mazání dat

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 100–102; `async (self, _user, **_kw)`.

**Vstupy, postup a výstup:** Zvýší `delete_calls` o `1` a vrátí nový vnořený slovník s klíči `deleted`, v něm `glucose_readings`, a `files_deleted`. Číselné hodnoty těchto připravených dat zůstávají skryté.

**Účinky a návaznosti:** Vstupního uživatele i další argumenty ignoruje. Vlastní účinek tvoří změna čítače a konstrukce slovníku; neodstraňuje databázové řádky, soubory, souhlasy ani výzkumná data.

**Chyby, meze a čas:** Chyba atributu nebo konstrukce výsledku se šíří ven, předchozí zvýšení počítadla se nevrací zpět. Výsledek používá importovaný router; převod na jeho odpověď tento testovací soubor sám neimplementuje.

<a id="symbol-96bc5cffdfd0cfec"></a>
### `client_and_spy` — Příprava klienta a náhrad služby

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 106–115; `()`.

**Vstupy, postup a výstup:** Nejprve vymaže importovaný globální kontejner `rl._buckets`. Vytvoří `_SpyService`, novou aplikaci `FastAPI`, připojí `ds.router` s prefixem `/api/v1` a nastaví dvě náhrady závislostí. Uvnitř kontextu `TestClient(app)` předá dvojici klient–pozorovatel. Používá ji pět synchronních požadavkových testů; test signatur ji nepřijímá.

**Účinky a návaznosti:** První callback poskytuje nového uživatele, druhý tutéž náhradní službu. Po běžném návratu z `yield` a úspěšném opuštění kontextu fixture znovu vymaže `_buckets`. Původní obsah kontejneru neukládá ani neobnovuje. Dekorátor nemá výslovný argument rozsahu; další chování prostředí pytest nebylo čteno.

**Chyby, meze a čas:** Nejde o obecně bezúčinkovou fixture: mění globální stav limiteru a kontext klienta může vykonat cizí inicializaci, požadavky i ukončení. Vlastní `finally` kolem závěrečného vymazání není. Selhání konstrukce, vstupu do kontextu, předání či odchodu z něj může závěrečné vymazání přeskočit. Dvě náhrady neprokazují izolaci všech závislostí, autentizace, DB nebo sítě.

<a id="symbol-a294247acbce605b"></a>
### `client_and_spy.lambda#1` — Náhrada závislosti aktuálního uživatele

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 111–111; `()`.

**Vstupy, postup a výstup:** Anonymní funkce uložená pod `app.dependency_overrides[ds.get_current_user]` při přímém zavolání vrátí novou instanci `_User`. Nepřijímá výslovné argumenty.

**Účinky a návaznosti:** Volání spustí vlastní konstruktor uživatele a tím importované hašování. Neprovádí skutečné ověření přihlášení. Používá se jen prostřednictvím mapy náhrad fixture.

**Chyby, meze a čas:** Chyba konstruktoru se šíří ven. Z tohoto callbacku nelze odvodit skutečný počet vyvolání nebo cachování závislosti v nepřečtené implementaci FastAPI; nová instance platí pro přímé vyvolání funkce.

<a id="symbol-33d17244cd97b119"></a>
### `client_and_spy.lambda#2` — Náhrada závislosti služby

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 112–112; `()`.

**Vstupy, postup a výstup:** Anonymní funkce uložená pod `app.dependency_overrides[ds._service]` uzavírá lokální `spy` a při zavolání vrátí odkaz na tutéž instanci. Nic nekopíruje a nemá výslovné argumenty.

**Účinky a návaznosti:** Vlastní tělo nemění počítadla, neprovádí požadavek ani DB operaci. Díky sdílenému odkazu může test číst počítadla stejné náhrady po požadavku.

**Chyby, meze a čas:** Dostupnost hodnoty závisí na dokončené konstrukci fixture. Uložení callbacku samo neprokazuje, že všechny větve importovaného routeru tuto závislost skutečně použijí; plán vyvolání a jeho případné chyby určuje cizí prostředí.

<a id="symbol-8aec43b74ef49837"></a>
### `test_delete_requires_password_field` — Chybějící pole hesla

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 118–122; `(client_and_spy)`.

**Vstupy, postup a výstup:** Z fixture získá klienta a pozorovatele. Odešle `DELETE /api/v1/account` s JSON objektem obsahujícím `confirm: True`, ale bez pole `password`. Očekává status `422` a současně oba čítače volání rovné `0`.

**Účinky a návaznosti:** Tím zamýšlí ověřit tuto konkrétní vstupní chybu a nepřivolání obou metod náhrady. Výsledkem funkce je při dokončení implicitní `None`, nikoli vrácená HTTP odpověď. Požadavek leží mimo `assert` a může vykonat importovaný router a další závislosti.

**Chyby, meze a čas:** Chyby klienta, atributů a čítačů se šíří ven. `r.text` je diagnostika neúspěšné první podmínky; také její vyhodnocení může selhat. Při `-O` požadavek zůstává, kontroly statusu i počítadel odpadají. Záměr není obecným důkazem validace nebo skutečné autentizace.

<a id="symbol-92460547df136f43"></a>
### `test_delete_rejects_wrong_password` — Nesprávné heslo bez volání mazání

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 125–130; `(client_and_spy)`.

**Vstupy, postup a výstup:** Odešle `DELETE /api/v1/account` s `confirm: True` a skrytou nesprávnou hodnotou `password`. Očekává status `401` a `delete_calls == 0`; při dokončení implicitně vrací `None`.

**Účinky a návaznosti:** Požadavek je mimo `assert`. Test výslovně nekontroluje `reauth_calls`. Samotný status proto neprokazuje, že ověření proběhlo právě jednou nebo že bylo přesnou příčinou odmítnutí.

**Chyby, meze a čas:** Chyba klienta, čtení statusu či počítadla se nezachytává. Při `-O` obě kontroly zmizí a požadavek může dál působit. Výklad se omezuje na tento případ a náhradní službu; skutečné heslo ani produkční pravidla tím nejsou ověřena.

<a id="symbol-f7657d739517a7b5"></a>
### `test_confirm_is_checked_before_password` — Potvrzení před voláním ověření

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 133–139; `(client_and_spy)`.

**Vstupy, postup a výstup:** Odešle tentýž požadavek s `confirm: False` a skrytou nesprávnou hodnotou hesla. Očekává status `400`, `reauth_calls == 0` a `delete_calls == 0`. Úspěšné dokončení funkce má implicitní hodnotu `None`.

**Účinky a návaznosti:** Kombinace statusu a nulových čítačů je zamýšleným konečným příkladem časného odmítnutí nepotvrzeného smazání. Nepředstavuje samostatně znovu přečtenou implementaci routeru ani obecný důkaz pořadí všech jeho větví.

**Chyby, meze a čas:** Požadavek může selhat ještě před kontrolami; chyby klienta a atributů se šíří ven. Při `-O` zůstane požadavek bez těchto assertů. Vlastní opakování, časové čekání či náprava v těle nejsou.

<a id="symbol-fd9dde00cc0878b6"></a>
### `test_delete_succeeds_with_correct_password` — Potvrzené smazání přes náhradní službu

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 142–149; `(client_and_spy)`.

**Vstupy, postup a výstup:** Odešle `DELETE /api/v1/account` s `confirm: True` a hodnotou `PW`. Očekává status `200`, mimo `assert` převede odpověď pomocí `r.json()`, porovná `user_id` a `total_rows` se skrytými testovacími hodnotami a vyžaduje oba čítače rovné `1`.

**Účinky a návaznosti:** Kontrola spojuje očekávanou odpověď a jedno volání každé metody náhrady. Nekontroluje všechna pole odpovědi, audit, SQL ani soubory. Metoda náhrady vrací připravený slovník, takže ani splnění těchto podmínek neznamená skutečné odstranění účtu.

**Chyby, meze a čas:** Chyba požadavku, diagnostiky `r.text`, převodu JSON, chybějícího klíče či čítače se šíří ven. Při `-O` zůstává požadavek i převod JSON, ale očekávaný status, pole a počítadla se nekontrolují. Výsledek tohoto testu zůstává `NOT_EXECUTED`.

<a id="symbol-6fed42352c738456"></a>
### `test_delete_is_rate_limited` — Výskyt omezení v konečné sérii požadavků

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 153–166; `(client_and_spy)`.

**Vstupy, postup a výstup:** Test má značku `rate_limit_on`. Postupně připraví sedm stejných požadavků `DELETE /api/v1/account` s potvrzením a skrytým nesprávným heslem, shromáždí jejich statusy a vyžaduje, aby seznam obsahoval `429`. Seznam statusů slouží také diagnostice neúspěšné podmínky.

**Účinky a návaznosti:** Kontrola nevyžaduje šest předchozích úspěchů, status `429` právě na sedmém místě, shodné ostatní statusy ani přesný produkční limit či časové okno. Zapojení značky a limiteru závisí na nepřečteném prostředí. Sedm je konečný rozsah testovací série, nikoli nové nastavení služby.

**Chyby, meze a čas:** Chyba dřívějšího požadavku zastaví vytváření seznamu; zbývající požadavky neproběhnou a funkce nevrátí částečný seznam. Vlastní timeout, spánek ani retry nejsou uvedeny. Při `-O` série až sedmi požadavků zůstává, kontrola přítomnosti `429` odpadá. Globální stav vymazává fixture pouze za dříve popsaných podmínek.

<a id="symbol-17936bbbfd50bf3b"></a>
### `test_export_and_deactivate_do_not_require_password` — Omezená kontrola signatur exportu a deaktivace

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_account_delete_stepup_2026_07.py`, ř. 169–176; `()`.

**Vstupy, postup a výstup:** Importuje `inspect` uvnitř těla, prohlédne `inspect.signature(ds.export_my_data).parameters` a stejným způsobem signaturu `ds.deactivate_my_account`. Vyžaduje nepřítomnost parametru `password` u exportu a nepřítomnost parametru `body` u deaktivace. Druhá kontrola tedy vylučuje jiný název než první.

**Účinky a návaznosti:** Nepřijímá klientskou fixture, neposílá HTTP a nevolá těla exportu či deaktivace. Vrací implicitně `None`. Jde o kontrolu viditelných parametrů objektů funkcí, nikoli o důkaz všech požadavků na heslo, autentizaci, hlavičky či vnořená pole závislostí. Produkční souvislosti mají vlastní [kartu exportu](#symbol-6f666322b11ceeb6) a [kartu deaktivace](#symbol-192260de5c0f7e4e).

**Chyby, meze a čas:** Import, chybějící atribut nebo introspekce mohou vyvolat chybu. Při `-O` obě přiřazení signatur zůstávají a asserty mizí. Název testu sám nerozšiřuje rozsah kontroly a žádný aktuální běh nebyl proveden.

### Jak číst souhrn výsledků těchto testů

Všech osm testů je zde vysvětleno ze zdrojového textu, nikoli doloženo novým protokolem úspěšného běhu. Záměr požadavkového testu, prohlídka signatur, počítadlo náhrady a skutečné produkční smazání jsou čtyři různé druhy tvrzení. Potřebují rozdílné důkazy; tento oddíl je neslučuje.

Běžný `assert` hlásí nesplněnou podmínku pouze tehdy, pokud se samotná podmínka a případná diagnostika vyhodnotí. Přístup k atributu, převod na řetězec nebo JSON, import a cizí volání mohou selhat jinou výjimkou. Přítomnost assertu v textu proto není zárukou konkrétního výlučného typu selhání.

Náhrady služby, auditu a databáze záměrně zpřístupňují omezená pozorování. Kontrolované volání neprokazuje trvalý zápis; chybějící podřetězec neprokazuje úplnou redakci; podpis funkce nevylučuje požadavek dalších závislostí. Globální limiter se ve fixture maže a jeho původní obsah se neobnovuje. Bez samostatně prověřeného prostředí nelze označit případný běh za izolovaný od skutečné databáze či jiné infrastruktury.

