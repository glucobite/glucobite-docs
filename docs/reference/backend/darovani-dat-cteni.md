# Čtení darovaných dat a paměťové modely: úplná reference

[Technický tok](../../technika/darovani-dat-balicky.md) · [Datový formát](../../technika/darovani-dat-format.md) · [Provoz](../../provoz/darovani-dat-exporter.md) · [API](../../api/darovani-dat.md)

Tato část má 23 vlastních zdrojových definic. Každá má samostatně popsaných osm významových oblastí. Generované dataclass metody a doplňková pole nejsou nové ručně napsané funkce. Jde o čtení zdrojového stavu 25. října 2026, nikoli provedení exportu, databáze, šifrování nebo přístupu k účtu. Všechny definice patří do společné funkce darování dat; kritéria a nevykonané příklady jsou vedené v pracovní evidenci.

## Modul `cteni`

[`_modely`](#symbol-47b5782486c1ae99) · [`povolene_sloupce`](#symbol-3ec924974a06fedc) · [`_dt`](#symbol-3f9352e44a4fec3e) · [`_drop`](#symbol-fdd8fb42c0e9f860) · [`radek_sekvencni`](#symbol-af66568fefb97d71) · [`_jen_povolene`](#symbol-0dae35eae3afb8d2) · [`radek_okenkovy`](#symbol-47cc489d5b70b746) · [`_sekvencni`](#symbol-d27fd51a858441f4) · [`_okenkovy`](#symbol-e80743bc8a9fe074) · [`_profil`](#symbol-cb096251fc52d909) · [`_iob_v_case`](#symbol-f946fdf366127d0c) · [`intervaly_profilu`](#symbol-223afeecc1f0259d) · [`intervaly_profilu.lambda#1`](#symbol-140a91803e5c6f26) · [`_zony`](#symbol-f253088c1ad5534b) · [`_meta`](#symbol-00b82558df9233ac) · [`_subjekt`](#symbol-91716cf1b7a2e5b8) · [`_subjekt.lambda#1`](#symbol-ab181c91d8067e0b) · [`nacti_model`](#symbol-ea6ee10df979616f)

<a id="symbol-47b5782486c1ae99"></a>

### `_modely`

**ID:** `SYMBOL-47b5782486c1ae99` · **Zdroj:** `backend/services/donation/cteni.py:37–67`.

```python
def _modely() -> dict[str, Any]:
```

**Účel:** Zpřístupní jmenné mapování osmnácti podporovaných zdrojových tabulek na ORM třídy, včetně váhy a HbA1c.

**Vstupy:** Pevné lokální importy modelů, bez vstupního názvu modulu.

**Výstup:** Dict názvů tabulek a modelových tříd.

**Postup a větve:** Při volání importuje jednotlivé modely a sestaví pevnou mapu; profil a pomocná metadata čtou jiné funkce.

**Vedlejší účinky:** Skutečný běh může importovat modely; dokumentační kontrola je neimportuje.

**Chyby a meze:** Importní chyby propagují. Nejde o dynamické otevření libovolné tabulky ani automatický objev nových dat.

**Volající a souvislosti:** Přímo cteni._sekvencni a _okenkovy a také sluzba._ma_data a sluzba.nahled; jednotliví volající používají své pevné seznamy tabulek.

**Čas a souběh:** Mapování se vytváří při volání, bez DB dotazu nebo zámku.

<a id="symbol-3ec924974a06fedc"></a>

### `povolene_sloupce`

**ID:** `SYMBOL-3ec924974a06fedc` · **Zdroj:** `backend/services/donation/cteni.py:97–111`.

```python
def povolene_sloupce(tabulka: str, kategorie: dict[str, bool]) -> list[str]:
```

**Účel:** Vybere explicitní sloupce pro zapnuté datové kategorie jedné tabulky.

**Vstupy:** Název tabulky a normalizovaná mapa kategorií.

**Výstup:** Uspořádaný seznam jedinečných jmen; při nepoužité tabulce prázdný.

**Postup a větve:** Projít katalog v jeho pořadí; jen truthy zapnuté kategorie; sjednotit jejich sloupce. U meal_events s výběrem přidat technické id, timestamp, deleted_at, source, change_txid, change_seq.

**Vedlejší účinky:** Nový seznam v paměti; SQL ani původní kategorie nemění.

**Chyby a meze:** Nevaliduje neznámé kategorie; neznámá tabulka dá prázdný seznam. Technické sloupce nejsou samy automaticky veřejným výstupem.

**Volající a souvislosti:** nacti_model před oběma typy čtení.

**Čas a souběh:** Deterministický výběr nad aktuálním katalogem, nikoli zachycení změny souhlasu během čtení.

<a id="symbol-3f9352e44a4fec3e"></a>

### `_dt`

**ID:** `SYMBOL-3f9352e44a4fec3e` · **Zdroj:** `backend/services/donation/cteni.py:114–119`.

```python
def _dt(v) -> Optional[datetime]:
```

**Účel:** Sjednotí dostupný čas na datetime s pásmem bez posunu okamžiku.

**Vstupy:** None, ISO řetězec nebo očekávaný datetime.

**Výstup:** None nebo datetime; naivnímu času přiřadí UTC.

**Postup a větve:** Řetězec zpracuje datetime.fromisoformat; pokud chybí tzinfo, replace UTC, jinak ponechá objekt.

**Vedlejší účinky:** Pouze lokální převod, žádný odečet hodin.

**Chyby a meze:** Vadný ISO formát nebo nepodporovaný typ propaguje chybu; naivní čas je předpokládán UTC, ne odhadnuté místní pásmo.

**Volající a souvislosti:** Řádkové mappery, kurzory, historie profilu, IOB a zón.

**Čas a souběh:** Nevytváří nový časový posun pseudonymu a nedoplňuje skutečnou přesnost původního času.

<a id="symbol-fdd8fb42c0e9f860"></a>

### `_drop`

**ID:** `SYMBOL-fdd8fb42c0e9f860` · **Zdroj:** `backend/services/donation/cteni.py:122–123`.

```python
def _drop(model: M.ExportniModel, duvod: str) -> None:
```

**Účel:** Zvýší počet zdrojových řádků vynechaných z uvedeného důvodu.

**Vstupy:** ExportniModel a textový kód důvodu.

**Výstup:** None; změněný model.dropped.

**Postup a větve:** Dosavadní počet pro důvod nebo nulu zvýší o jedna.

**Vedlejší účinky:** Mutuje souhrnnou mapu v paměti.

**Chyby a meze:** Neukládá konkrétní vynechaný řádek a důvod sám nevaliduje.

**Volající a souvislosti:** radek_sekvencni a radek_okenkovy při bez_casu a dalších filtrech.

**Čas a souběh:** Počítá během jednoho sestavení; není kumulativní monitor databáze.

<a id="symbol-af66568fefb97d71"></a>

### `radek_sekvencni`

**ID:** `SYMBOL-af66568fefb97d71` · **Zdroj:** `backend/services/donation/cteni.py:128–175`.

```python
def radek_sekvencni(tabulka: str, r: dict, model: M.ExportniModel) -> None:
```

**Účel:** Převede jeden povolený sekvenční řádek na bodovou událost nebo náhrobek.

**Vstupy:** Jméno jedné ze čtyř sekvenčních tabulek, její vybrané hodnoty a cílový model.

**Výstup:** None; doplněné udalosti, nahrobky nebo dropped.

**Postup a větve:** Nejprve soft delete vytvoří náhrobek. Potom mock vynechá, chybějící timestamp vynechá; CGM calibration a null value vynechá, dávku prime vynechá. Glukózu, dávku, jídlo a rescue mapuje s explicitními poli; jídlo zahrnuje uložený název a podle voleb makra. Dávka dostane edited při updated_at > created_at.

**Vedlejší účinky:** Mění pouze paměťový model, nikoli zdrojové klinické záznamy.

**Chyby a meze:** Povinné chybějící klíče nebo vadné časy mohou vyhodit chybu. Názvy jídel nejsou z exportu obecně odstraněny. Smazaný mock může projít náhrobkovou větví, protože je první.

**Volající a souvislosti:** _sekvencni pro glucose_readings, insulin_doses, meal_events a rescue_events.

**Čas a souběh:** Kurzor se odvozuje z přečtených řádků i tehdy, když mapper data vynechá; actual edited neprokazuje autora změny.

<a id="symbol-0dae35eae3afb8d2"></a>

### `_jen_povolene`

**ID:** `SYMBOL-0dae35eae3afb8d2` · **Zdroj:** `backend/services/donation/cteni.py:178–181`.

```python
def _jen_povolene(tabulka: str, r: dict) -> dict:
```

**Účel:** Omezí předaný řádek na katalogové sloupce dané tabulky.

**Vstupy:** Název tabulky a mapový řádek.

**Výstup:** Nový dict jen s povolenými klíči.

**Postup a větve:** Sjednotí sloupce všech kategorií katalogu pro tabulku a filtruje vstup.

**Vedlejší účinky:** Paměťová kopie, žádné SQL nebo mazání původních dat.

**Chyby a meze:** Tento druhý guard používá celý katalog, nikoli pouze uživatelem zapnutou podmnožinu; konkrétní SQL výběr musí předtím provést povolene_sloupce. Hodnotový obsah neanonymizuje.

**Volající a souvislosti:** radek_okenkovy. Sekvenční mapper sám tento helper nevolá; jeho projekci sloupců zajišťuje předcházející SQL výběr.

**Čas a souběh:** Synchronní ochrana klíčů jednoho již načteného řádku.

<a id="symbol-47cc489d5b70b746"></a>

### `radek_okenkovy`

**ID:** `SYMBOL-47cc489d5b70b746` · **Zdroj:** `backend/services/donation/cteni.py:184–249`.

```python
def radek_okenkovy(tabulka: str, r: dict, model: M.ExportniModel) -> None:
```

**Účel:** Převede povolený řádek pomalejší tabulky na události nebo denní souhrn.

**Vstupy:** Jedna ze čtrnácti okenních tabulek, povolený řádek a ExportniModel.

**Výstup:** None; doplněné udalosti, denni, nahrobky nebo počty vynechání.

**Postup a větve:** Nejprve katalogový guard. Senzor vytvoří start/stop se suffixem nebo náhrobek původního ID. Dále mapuje návrhy, IOB, upozornění, aktivity, tepy a denní zdroje. Nové body větve při smazání vytvoří náhrobek, jinak vyžadují čas a hodnotu; váhu převádějí na celé kg, HbA1c ponechají v uložených procentech.

**Vedlejší účinky:** Pouze paměťové seznamy, žádný výpočet dávky nebo synchronizace se službou výrobce.

**Chyby a meze:** Většina větví předpokládá povinné časové klíče; návrh i body mají vlastní důvod chybění. Váhový float/round/int nemá vlastní catch libovolných přímých vstupů. UID senzorového náhrobku se liší od start/stop, zatímco body používá stejný namespace tabulka:id.

**Volající a souvislosti:** _okenkovy pro podporované tabulky.

**Čas a souběh:** Zachovává uložené časy před pseudonymizací; nevyhodnocuje aktuální čerstvost, alarm nebo úspěch upozornění znovu.

<a id="symbol-d27fd51a858441f4"></a>

### `_sekvencni`

**ID:** `SYMBOL-d27fd51a858441f4` · **Zdroj:** `backend/services/donation/cteni.py:254–280`.

```python
async def _sekvencni(db, tabulka, user_id, sloupce, kurzor, model, watermark, limit, jen_od: Optional[datetime]=None) -> dict:
```

**Účel:** Načte přírůstky jedné tabulky podle změnového klíče.

**Vstupy:** AsyncSession, vlastní user_id, allowlist sloupců, uložený kurzor, model, watermark, početní limit a volitelný jen_od.

**Výstup:** Dict txid/seq posledního přečteného řádku nebo původních hranic.

**Postup a větve:** SELECT vlastního uživatele, případný timestamp >= jen_od, _keyset_after a watermark gate; řadit change_txid/change_seq, dávka min(5000, zbytek limitu). Každý řádek mapovat a klíč posunout podle posledního zdrojového řádku.

**Vedlejší účinky:** Provádí SQL SELECT a mění model; nový kurzor necommitne.

**Chyby a meze:** DB/typové chyby propagují. Chybějící watermark u sdíleného helperu může uvolnit gate; náhledové časové omezení neplatí pro plný export. Limit je pro tuto tabulku, ne celkový balíček.

**Volající a souvislosti:** nacti_model pro čtyři sekvenční tabulky; pomocné keyset funkce má jiný modul.

**Čas a souběh:** Stejný watermark pro sestavení, posun i přes vyfiltrované řádky; uložení celého nového kurzoru až v úspěšné orchestraci.

<a id="symbol-e80743bc8a9fe074"></a>

### `_okenkovy`

**ID:** `SYMBOL-e80743bc8a9fe074` · **Zdroj:** `backend/services/donation/cteni.py:283–318`.

```python
async def _okenkovy(db, tabulka, user_id, sloupce, kurzor, model, ted, limit) -> dict:
```

**Účel:** Načte jednu tabulku pomocí časového okna a překryvu.

**Vstupy:** AsyncSession, user_id, sloupce, kurzor do, cílový model, ted a limit řádků tabulky.

**Výstup:** Dict do v ISO formátu nebo None u prázdného zdroje.

**Postup a větve:** První začátek je MIN časového sloupce, další předchozí do minus 7 dnů. Konec je min(ted, od+365 dnů), WHERE od <= čas < do, pořadí čas/id. V jednom volání keyset čas/id, po něm uložen pouze čas. Při len(rows)<5000 zruší posledni a použije celé do.

**Vedlejší účinky:** SELECT a paměťový model, bez uložení kurzoru.

**Chyby a meze:** Na hustém překryvu a dělitelném limitu může opakovat stejné staré řádky. U limitů 7500/3750 plná kratší poslední dávka splní len<5000 a může posunout do přes nepřečtený zbytek okna. Jde o zdrojově podmíněný nález, ne nový DB experiment.

**Volající a souvislosti:** nacti_model pro čtrnáct okenních tabulek včetně weight_readings a hba1c_readings; starší limitové omezení kurzoru platí také pro ně.

**Čas a souběh:** Čas a id stabilizují jen právě toto volání; id se do kurzoru nepřenáší. Překryv není obecná záruka úplnosti nebo dopředného postupu.

<a id="symbol-cb096251fc52d909"></a>

### `_profil`

**ID:** `SYMBOL-cb096251fc52d909` · **Zdroj:** `backend/services/donation/cteni.py:321–344`.

```python
async def _profil(db, user_id, model) -> None:
```

**Účel:** Načte historii profilu a IOB parametrů pro profilovou část exportu.

**Vstupy:** AsyncSession, user_id a ExportniModel.

**Výstup:** None; model.profily nebo meta_chybi.

**Postup a větve:** parametry_v_case; SELECT explicitní subtype/DIA/peak/source/created/revoked IOB v pořadí created/id. Bez historie číst povolené aktuální profilové sloupce; bez profilu uvést profil_nevyplnen, jinak fallback start=None s důvodem historie_nezaznamenana. Delegovat intervaly_profilu.

**Vedlejší účinky:** SQL SELECT, změna paměťových seznamů a chybějících metadat.

**Chyby a meze:** SQL/konverzní chyby propagují. Aktuální fallback neprokazuje historickou platnost; app settings historie se touto větví celá neexportuje.

**Volající a souvislosti:** nacti_model při kategorii profile.

**Čas a souběh:** IOB časová historie je samostatný zdroj; nejde o zpětný dopočet dávky nebo parametru ze zdravotních dat.

<a id="symbol-f946fdf366127d0c"></a>

### `_iob_v_case`

**ID:** `SYMBOL-f946fdf366127d0c` · **Zdroj:** `backend/services/donation/cteni.py:347–360`.

```python
def _iob_v_case(iob: list[dict], t: Optional[datetime]) -> list[dict]:
```

**Účel:** Vybere uložené IOB parametry podle požadované hranice.

**Vstupy:** Seřazené mapové řádky IOB a datetime nebo None.

**Výstup:** Seznam subtype/dia_min/peak_min/source, seřazený podle podtypu.

**Postup a větve:** Při t=None první známý řádek každého subtype bez filtru revoked; jinak created <= t a revoked > t nebo None, pozdější platný řádek subtype přepíše.

**Vedlejší účinky:** Pouze nová mapa a seznam, původní IOB nemění.

**Chyby a meze:** Neověřuje úplnost ani matematický rozsah DIA/peak. Pro neurčený začátek může vybrat nejstarší řádek z pozdější doby či již odvolaný; toto je vlastní fallback pravidlo, nikoli doložená minulost.

**Volající a souvislosti:** intervaly_profilu.

**Čas a souběh:** Hranice odvolání je exkluzivní; None používá jiný postup než časový interval.

<a id="symbol-223afeecc1f0259d"></a>

### `intervaly_profilu`

**ID:** `SYMBOL-223afeecc1f0259d` · **Zdroj:** `backend/services/donation/cteni.py:363–398`.

```python
def intervaly_profilu(intervaly: list, iob: list[dict]) -> list[M.IntervalProfilu]:
```

**Účel:** Sloučí hranice profilové historie s uloženými změnami DIA/peak.

**Vstupy:** Profilové IntervalParametru a seřazená IOB historie.

**Výstup:** List exportních IntervalProfilu s hodnotami, IOB a důvody mezer.

**Postup a větve:** Body tvoří starty profilů a created/revoked IOB mimo source=migrace. None první, pak čas. Udržovat aktuální profil; opakovaný klic přepíše pouze hodnoty posledního výstupu. Nové body odstraní timezone/data_source_preferences, doplní IOB a neznámá pole; neurčený start ponechá reason/known.

**Vedlejší účinky:** Paměťový stav a seznam, bez SQL nebo klinického výpočtu.

**Chyby a meze:** Opakovaný klíč nepřepočítá ostatní metadata již přidaného výstupu. Chybějící znalost nesmí být vydávána za úplnou historii; výstup neukládá konec intervalu.

**Volající a souvislosti:** _profil; pořadí používá vlastní lambda callback.

**Čas a souběh:** Stabilní sort: profilové body byly přidány před IOB body; stejné timestampy mohou sloučit různé změny podle doslovného pořadí.

<a id="symbol-140a91803e5c6f26"></a>

### `intervaly_profilu.lambda#1`

**ID:** `SYMBOL-140a91803e5c6f26` · **Zdroj:** `backend/services/donation/cteni.py:372–372`.

```python
lambda x: (x[0] is not None, x[0] or datetime.min.replace(tzinfo=timezone.utc))
```

**Účel:** Určí pořadí časových bodů s neurčeným začátkem před konkrétními časy.

**Vstupy:** Dvojice x=(datetime nebo None, profil nebo None).

**Výstup:** Tuple bool a datetime pro sort key.

**Postup a větve:** x[0] is not None a x[0] nebo datetime.min s UTC.

**Vedlejší účinky:** Žádné I/O; callback sám nemění seznam.

**Chyby a meze:** Očekává porovnatelná aware datetime; netřídí hodnoty klinicky a neodvozuje neurčený čas.

**Volající a souvislosti:** body.sort v intervaly_profilu; samostatná stabilní role callbacku.

**Čas a souběh:** None první, stejné klíče zachovají stabilní pořadí původního listu.

<a id="symbol-f253088c1ad5534b"></a>

### `_zony`

**ID:** `SYMBOL-f253088c1ad5534b` · **Zdroj:** `backend/services/donation/cteni.py:401–425`.

```python
async def _zony(db, user_id, model) -> None:
```

**Účel:** Načte známé změny časového pásma pro následný posun časů.

**Vstupy:** AsyncSession, user_id a ExportniModel.

**Výstup:** None; model.zony a případně tz_history_known_since/meta_chybi.

**Postup a větve:** SELECT timezone new_value/change_kind/changed_at v pořadí čas/id. První známou zónu použít i zpětně jako (None, zóna), zaznamenat její čas znalosti. Další body čas/zóna. Bez historie číst aktuální UserProfile.timezone a uvést mezeru historie.

**Vedlejší účinky:** SQL SELECT a paměťový model.

**Chyby a meze:** Neověřuje IANA hodnoty zde; pozdější safe_zoneinfo má fallback. change_kind se načte, ale toto pravidlo podle něj nevětví. První zóna zpětně je odhad exportního pravidla, ne doložená historická skutečnost.

**Volající a souvislosti:** nacti_model vždy, také při omezených kategoriích.

**Čas a souběh:** Používá changed_at, nikoli valid_from/known_valid_since profilu; skutečná přesnost starého pásma může být neznámá.

<a id="symbol-00b82558df9233ac"></a>

### `_meta`

**ID:** `SYMBOL-00b82558df9233ac` · **Zdroj:** `backend/services/donation/cteni.py:428–446`.

```python
async def _meta(db, user_id, model) -> None:
```

**Účel:** Připojí dostupnou verzi mobilu a identitu textu souhlasu.

**Vstupy:** AsyncSession, user_id a ExportniModel.

**Výstup:** None; mobile_version, consent_version a consent_text_sha256 podle dostupnosti.

**Postup a větve:** Poslední heartbeat podle received_at sestupně; consent pro data_donation, poté text_hash stejné verze a locale nebo cs.

**Vedlejší účinky:** Pouze SELECT a zápis do modelu.

**Chyby a meze:** Předpokládá dostupné modely a DB; chyby propagují. Potvrzovací stopa vybírá pouze obecný účel data_donation a jeho locale/verzi, nikoli samostatnou verzi data_donation_cycle. Chybějící odpovídající jazykový hash zůstane None.

**Volající a souvislosti:** nacti_model vždy.

**Čas a souběh:** Heartbeat čas je jen výběrový klíč; do tohoto metadatového pole se kopíruje verze, nikoli nový odečet telefonu.

<a id="symbol-91716cf1b7a2e5b8"></a>

### `_subjekt`

**ID:** `SYMBOL-91716cf1b7a2e5b8` · **Zdroj:** `backend/services/donation/cteni.py:449–481`.

```python
async def _subjekt(db, user_id, model, pasma: Optional[dict], cyklus_bez_souhlasu: bool) -> None:
```

**Účel:** Naplní základní údaje o dárci v paměťovém exportním modelu.

**Vstupy:** DB session, user_id, model s účinnými kategoriemi, nullable předaná pásma a příznak chybějícího zvláštního souhlasu.

**Výstup:** None; při úspěchu přiřadí model.subjekt vytvořený projekčním helperem.

**Postup a větve:** Bez předaných pásem je dopočítá. Načte sex/výšku/těhotenství, historické typy inzulinů/senzorů/zdrojů; seznamy seřadí a předá postav_subjekt včetně kategorií a existence profilu.

**Vedlejší účinky:** Několik SELECT a změna paměťového modelu. Žádný vlastní commit nebo vytvoření souboru.

**Chyby a meze:** Nemá vlastní catch. Profilové tři sloupce čte při profile i tehdy, když jsou body/cycle vypnuté; omezení platí až pro výstup. Seznamy nejsou omezené stejným časovým oknem jako události.

**Volající a souvislosti:** nacti_model při zapnuté povinné kategorii profile; pasma_z_db a postav_subjekt vlastní samostatný subjektový modul.

**Čas a souběh:** Předaná zmrazená mapa se nepřepočítá ani při None hodnotách. Výška a seznamy jsou načtené pro konkrétní sestavení; nevzniká tím zmrazení všech vlastností.

<a id="symbol-ab181c91d8067e0b"></a>

### `_subjekt.lambda#1`

**ID:** `SYMBOL-ab181c91d8067e0b` · **Zdroj:** `backend/services/donation/cteni.py:476–476`.

```python
lambda x: (str(x['type']), str(x['subtype']))
```

**Účel:** Vytvoří jednoznačný řadicí klíč z typu a podtypu inzulinu.

**Vstupy:** Mapa x s klíči type a subtype z již filtrovaného generátoru.

**Výstup:** Dvojice String hodnot v pořadí type, subtype.

**Postup a větve:** Obě hodnoty převede přes str; None se proto může stát řetězcem None. Sorted klíč použije pro lexikografické pořadí.

**Vedlejší účinky:** Bez DB nebo změny vstupní mapy; samotný callback nevytváří exportní záznam.

**Chyby a meze:** Při přímé chybějící položce by vznikla KeyError. Není klinickou normalizací názvů inzulinů nebo validací seznamu.

**Volající a souvislosti:** sorted v _subjekt po SQL distinct a vynechání dvojic, kde nejsou pravdivé ani typ ani podtyp.

**Čas a souběh:** Callback je jedna samostatná nová raw identita uvnitř nového scope _subjekt; neposouvá dřívější callback intervaly_profilu.

<a id="symbol-ea6ee10df979616f"></a>

### `nacti_model`

**ID:** `SYMBOL-ea6ee10df979616f` · **Zdroj:** `backend/services/donation/cteni.py:484–515`.

```python
async def nacti_model(db: AsyncSession, user_id: int, kategorie: dict[str, bool], kurzor: dict, *, ted: Optional[datetime]=None, limit_radku: int=LIMIT_RADKU, jen_od: Optional[datetime]=None, pasma: Optional[dict]=None, cyklus_bez_souhlasu: bool=False) -> tuple[M.ExportniModel, dict]:
```

**Účel:** Koordinuje sloupcově omezené čtení jednoho exportního snímku.

**Vstupy:** AsyncSession, user_id, kategorie, starý kurzor; keyword ted, limit_radku, jen_od a nově nullable pasma/cyklus_bez_souhlasu.

**Výstup:** Tuple ExportniModel a nový nezapsaný kurzor.

**Postup a větve:** Vytvoří model a kopii kurzoru, jednou načte watermark. Projde zapnuté čtyři sekvenční a čtrnáct okenních zdrojů. Při profile načte intervaly i subjekt; zóny a metadata vždy. Perioda je min/max bodových událostí včetně body, nikoli všech souborů.

**Vedlejší účinky:** Mnoho SELECT, model v paměti; žádný commit, změna zdrojových dat ani trvalý kurzor.

**Chyby a meze:** Filtry a časové meze se liší podle zdroje. Subjektové seznamy mají vlastní širší výběr a přímý profilový SELECT. Perioda neobsahuje denní data, profil, subjekt nebo náhrobky. Per-table limit sám neohraničí celkovou paměť nebo velikost JSON.

**Volající a souvislosti:** _cti_read_only pro balíček a sluzba.nahled pro samostatný náhled.

**Čas a souběh:** Caller spravuje transakční snapshot a uloží kurzor teprve po vytvoření balíčku; jediný watermark není sám zárukou serializace všech zdrojů.

### Datová pole a konstanty modulu

| Vlastník | Pole | Typ nebo výchozí deklarace | Význam |
|---|---|---|---|
| `<module>` | `DAVKA` | `5000` | Horní požadovaná SQL dávka 5000 řádků. Okenní konec omylem porovnává s touto konstantou i při kratším požadavku. |
| `<module>` | `LIMIT_RADKU` | `120_000` | Výchozí 120000 řádků na jednu zdrojovou tabulku a pokus, nikoli pro celý balíček. |
| `<module>` | `PREKRYV` | `timedelta(days=7)` | Sedmidenní zpětný překryv okenních kurzorů; sám nezaručuje pokrytí ani postup. |
| `<module>` | `MAX_OBDOBI` | `timedelta(days=365)` | Nejvýše 365 dnů jednoho okenního průchodu, nejde o obecný kalendářní rok. |
| `<module>` | `SEKVENCNI` | `dict[str, tuple[str, ...]]` | Čtyři zdroje změnového feedu: glukóza, dávky, jídla a rescue; jídlo sdílí carbs/macros. |
| `<module>` | `OKENKOVE` | `dict[str, tuple[str, str]]` | Čtrnáct zdrojů s kategorií a konkrétním časovým sloupcem, nyní také weight_readings/hba1c_readings podle updated_at. Exportovaný čas body a tombstonu je measured_at, nikoli nutně čas okna. |

## Modul `model`

[`Udalost`](#symbol-10d2f78edbc17b2e) · [`DenniZaznam`](#symbol-53a5a6947518c47a) · [`IntervalProfilu`](#symbol-5521f9d920bd8786) · [`Nahrobek`](#symbol-d449404f1a408dd4) · [`ExportniModel`](#symbol-79729d8750dd38e0)

<a id="symbol-10d2f78edbc17b2e"></a>

### `Udalost`

**ID:** `SYMBOL-10d2f78edbc17b2e` · **Zdroj:** `backend/services/donation/model.py:39–47`.

```python
class Udalost:
```

**Účel:** Uchovává jednu vybranou událost ještě se skutečným časem a zdrojovou identitou.

**Vstupy:** Druh, tabulka, zdroj_id, t_utc, volitelné hodnoty/chybi a t_konec_utc.

**Výstup:** Mutable dataclass; omitted dict pole mají oddělené default_factory.

**Postup a větve:** Je mezimodelem mezi DB převodem a _udalost pseudonymizací; vlastní výpočet neprovádí.

**Vedlejší účinky:** Pouze paměťové reference a nové výchozí dict; nevytváří DB záznam.

**Chyby a meze:** Anotace datetime není runtime validace; hodnoty neznamenají schválenou klinickou použitelnost. Předané mapy se automaticky nekopírují.

**Volající a souvislosti:** radek_sekvencni a radek_okenkovy; pseudonym._udalost.

**Čas a souběh:** Skutečné t_utc zůstává jen uvnitř exportéru do vytvoření pseudonymního modelu.

<a id="symbol-53a5a6947518c47a"></a>

### `DenniZaznam`

**ID:** `SYMBOL-53a5a6947518c47a` · **Zdroj:** `backend/services/donation/model.py:51–58`.

```python
class DenniZaznam:
```

**Účel:** Drží jeden denní souhrn wearables před posunem kalendáře.

**Vstupy:** Zdroj, tabulka, zdroj_id, date den, hodnoty a mapu skutečných datetime uvnitř záznamu.

**Výstup:** Mutable dataclass s oddělenými default mapami.

**Postup a větve:** Rozlišuje den bez hodin od okamžiků jako Oura bedtime; oba druhy přesune až pseudonym._denni.

**Vedlejší účinky:** Paměť bez SQL nebo zápisu souboru.

**Chyby a meze:** Neověřuje kalendář, jednotky denních hodnot ani dostupnost zdroje; ty mají vycházet z konkrétní allowlisty.

**Volající a souvislosti:** cteni.radek_okenkovy pro Garmin/Oura/HealthConnect; pseudonym._denni.

**Čas a souběh:** Denní date a časové okamžiky nemají stejnou převodní cestu.

<a id="symbol-5521f9d920bd8786"></a>

### `IntervalProfilu`

**ID:** `SYMBOL-5521f9d920bd8786` · **Zdroj:** `backend/services/donation/model.py:62–69`.

```python
class IntervalProfilu:
```

**Účel:** Vyjadřuje uložené parametry platné v intervalu bez nového odhadu léčby.

**Vstupy:** Stabilní klic, nullable start_utc, hodnoty, list iob_settings, known_valid_since, reason a chybi.

**Výstup:** Mutable záznam profilu před pseudonymizací.

**Postup a větve:** Uchová hranici platnosti, známé hodnoty a explicitní neznámou historii; odvozený IOB nebo ISF nedopočítává.

**Vedlejší účinky:** Jen paměť; omitted mapy/list mají vlastní factory.

**Chyby a meze:** Start None není nula nebo datum registrace. Constructor nepotvrdí úplnost historie ani nezabrání vložení nevhodných klíčů.

**Volající a souvislosti:** cteni.intervaly_profilu; pseudonym._profil.

**Čas a souběh:** Hodnoty jsou historický snapshot; actual known_valid_since a interval start se posouvají zvlášť.

<a id="symbol-d449404f1a408dd4"></a>

### `Nahrobek`

**ID:** `SYMBOL-d449404f1a408dd4` · **Zdroj:** `backend/services/donation/model.py:73–76`.

```python
class Nahrobek:
```

**Účel:** Předává zjištěný soft-delete pro pozdější pseudonymní výmazový záznam.

**Vstupy:** Tabulka, původní zdroj_id a volitelný skutečný čas smazání.

**Výstup:** Mutable dataclass bez vlastních metod.

**Postup a větve:** Uchová identitu řádku i při chybějícím čase.

**Vedlejší účinky:** Neprovádí fyzické smazání dat příjemce nebo dárce.

**Chyby a meze:** U sensor_sessions se původní id liší od ID:start/ID:stop používaného pro živé události; párování musí být prověřeno.

**Volající a souvislosti:** cteni.radek_sekvencni a radek_okenkovy; pseudonymizuj a deleted.json.

**Čas a souběh:** Řádkové soft-delete pokrytí není evidence všech historických fyzických výmazů.

<a id="symbol-79729d8750dd38e0"></a>

### `ExportniModel`

**ID:** `SYMBOL-79729d8750dd38e0` · **Zdroj:** `backend/services/donation/model.py:80–98`.

```python
class ExportniModel:
```

**Účel:** Spojuje celý skutečný zdrojový výběr jednoho exportního pokusu.

**Vstupy:** Kategorie, listy událostí/denních/profilů/náhrobků, historie zón, důvody, verze, potvrzovací hash, nově nullable subjekt a skutečné období.

**Výstup:** Mutable dataclass s oddělenými výchozími kolekcemi.

**Postup a větve:** Uchovává mezivýsledky nacti_model včetně subject projekce. Skutečná historie zón slouží pseudonymizaci a není přímým výstupem ZIP; subjekt má již omezené hodnoty a vlastní důvody.

**Vedlejší účinky:** Paměťové držení skutečných časů a interních ID; sama nečte ani nemění DB.

**Chyby a meze:** Nenahrazuje allowlist validaci. Period_from/to se v běžném calleru odvodí pouze z událostí, ne ze všech denních/profilových záznamů.

**Volající a souvislosti:** cteni.nacti_model, pseudonym.pseudonymizuj, sluzba.sestav_soubory a metadata.

**Čas a souběh:** Žije po dobu pokusu a případného opakování s menším limitem; nejde o perzistentní cache.

### Datová pole a konstanty modulu

| Vlastník | Pole | Typ nebo výchozí deklarace | Význam |
|---|---|---|---|
| `<module>` | `D_GLUKOZA` | `"glucose"` | Strojový druh glukózy pro dispatch výstupních mapperů. |
| `<module>` | `D_INZULIN` | `"insulin"` | Strojový druh dávky inzulinu pro dispatch výstupních mapperů. |
| `<module>` | `D_JIDLO` | `"meal"` | Strojový druh jídla pro dispatch výstupních mapperů. |
| `<module>` | `D_ZACHRANA` | `"rescue"` | Strojový druh záchranných sacharidů pro dispatch výstupních mapperů. |
| `<module>` | `D_SENZOR_START` | `"sensor_start"` | Strojový druh startu senzoru pro dispatch výstupních mapperů. |
| `<module>` | `D_SENZOR_STOP` | `"sensor_stop"` | Strojový druh ukončení senzoru pro dispatch výstupních mapperů. |
| `<module>` | `D_NAVRH` | `"suggestion"` | Strojový druh uloženého bolusového návrhu pro dispatch výstupních mapperů. |
| `<module>` | `D_IOB` | `"iob"` | Strojový druh uložené IOB časové řady pro dispatch výstupních mapperů. |
| `<module>` | `D_UPOZORNENI` | `"alert"` | Strojový druh záznamu upozornění pro dispatch výstupních mapperů. |
| `<module>` | `D_ZMESKANY_BOLUS` | `"missed_bolus"` | Strojový druh záznamu možného zmeškaného bolusu pro dispatch výstupních mapperů. |
| `<module>` | `D_AKTIVITA` | `"garmin_activity"` | Strojový druh aktivity Garmin pro dispatch výstupních mapperů. |
| `<module>` | `D_TEP_OURA` | `"oura_hr"` | Strojový druh tepu Oura pro dispatch výstupních mapperů. |
| `<module>` | `D_TEP_HC` | `"hc_hr"` | Strojový druh tepu Health Connect pro dispatch výstupních mapperů. |
| `<module>` | `ODKAZY` | `dict[str, tuple[str, str]]` | Dvě vazby meal_event_id a bolus_suggestion_id na jmenné tabulky a linked UID klíče; UID bez nového DB vyhledání. |
| `Udalost` | `druh` | `str` | Typ bodové události z vlastního katalogu D_*. |
| `Udalost` | `tabulka` | `str` | Jmenný prostor původní tabulky pro UID. |
| `Udalost` | `zdroj_id` | `Any` | Interní ID jen v čtecím modelu; u start/stop senzoru doplněný suffix. |
| `Udalost` | `t_utc` | `datetime` | Původní okamžik před posunem. |
| `Udalost` | `hodnoty` | `dict[str, Any]` | Vybrané uložené hodnoty události, vlastní mapa. |
| `Udalost` | `chybi` | `dict[str, str]` | Důvody známých mezer polí, vlastní mapa. |
| `Udalost` | `t_konec_utc` | `Optional[datetime]` | Volitelný původní konec aktivity. |
| `DenniZaznam` | `zdroj` | `str` | Třída denního zdroje Garmin/Oura/HC. |
| `DenniZaznam` | `tabulka` | `str` | Jmenný prostor zdrojové tabulky. |
| `DenniZaznam` | `zdroj_id` | `Any` | Interní ID pro HMAC pouze v čtecím modelu. |
| `DenniZaznam` | `den` | `date` | Původní zdrojové datum denního souhrnu. |
| `DenniZaznam` | `hodnoty` | `dict[str, Any]` | Povolené souhrnné hodnoty, vlastní mapa. |
| `DenniZaznam` | `casy` | `dict[str, Optional[datetime]]` | Původní doplňkové časy, například začátek/konec spánku. |
| `IntervalProfilu` | `klic` | `str` | Stabilní vstup UID profilu: ISO hranice nebo pred_zaznamem. |
| `IntervalProfilu` | `start_utc` | `Optional[datetime]` | Známý původní start nebo None; None není náhradní odhad. |
| `IntervalProfilu` | `hodnoty` | `dict[str, Any]` | Známé profilové hodnoty bez timezone/preferences. |
| `IntervalProfilu` | `iob_settings` | `list[dict]` | Uložené DIA/peak podtypů z příslušného výběrového pravidla. |
| `IntervalProfilu` | `known_valid_since` | `Optional[datetime]` | Důkaz známého stavu neurčeného počátku, nikoli přesný start. |
| `IntervalProfilu` | `reason` | `Optional[str]` | Vysvětlení neurčené minulosti. |
| `IntervalProfilu` | `chybi` | `dict[str, str]` | Mapa dosud neznámých profilových polí. |
| `Nahrobek` | `tabulka` | `str` | Jmenný prostor vymazané události. |
| `Nahrobek` | `zdroj_id` | `Any` | Původní ID vymazaného řádku; u senzoru nemá :start/:stop suffix. |
| `Nahrobek` | `t_utc` | `Optional[datetime]` | Volitelný původní čas smazání. |
| `ExportniModel` | `kategorie` | `dict[str, bool]` | Kopie aktuálně zvolených kategorií. |
| `ExportniModel` | `udalosti` | `list[Udalost]` | Původní bodové události před pseudonymizací. |
| `ExportniModel` | `denni` | `list[DenniZaznam]` | Původní denní souhrny. |
| `ExportniModel` | `profily` | `list[IntervalProfilu]` | Známé profilové intervaly a IOB. |
| `ExportniModel` | `nahrobky` | `list[Nahrobek]` | Původní identifikátory smazaných řádků pro výmazový výstup. |
| `ExportniModel` | `zony` | `list[tuple[Optional[datetime], Optional[str]]]` | Původní historie pásma (hranice, hodnota); první známá může platit zpětně jako pravidlo. |
| `ExportniModel` | `tz_history_known_since` | `Optional[datetime]` | Čas znalosti první historické zóny. |
| `ExportniModel` | `dropped` | `dict[str, int]` | Počty skutečně vynechaných řádků podle důvodů. |
| `ExportniModel` | `meta_chybi` | `dict[str, str]` | Důvody chybějící historie/profilu/metadat. |
| `ExportniModel` | `mobile_version` | `Optional[str]` | Verze z posledního serverově přijatého heartbeat, ne nový test instalace. |
| `ExportniModel` | `consent_version` | `Optional[int]` | Uložená číselná verze účelu data_donation. |
| `ExportniModel` | `consent_text_sha256` | `Optional[str]` | Hash konkrétní uložené verze/locale textu, může chybět. |
| `ExportniModel` | `period_from_utc` | `Optional[datetime]` | Minimum původních bodových časů, ignoruje ostatní typy záznamů. |
| `ExportniModel` | `period_to_utc` | `Optional[datetime]` | Maximum původních bodových časů, nikoli konec všech souhrnů. |
| `<module>` | `D_VAHA` | `"weight"  # F9-M (kategorie body)` | Druh interní události weight. Čtecí vrstva vytváří celé kg, mapování jej po časové/UID pseudonymizaci vloží do body.json. |
| `<module>` | `D_HBA1C` | `"hba1c"  # F9-M (kategorie body)` | Druh interní události hba1c; hodnota je uložené procento a nepřepočítává se na IFCC touto vrstvou. |
| `ExportniModel` | `subjekt` | `Optional[dict]` | Nullable obsah subject.json po vstupní projekci. Dataclass sám nevyhodnocuje souhlasy nebo anonymitu a nemá novou ručně napsanou metodu. |

## Důkazní vrstva a další ověření

Přesné source SHA a UTF-8 byte rozsahy každé definice jsou součástí pracovního manifestu; zde se neprezentují jako nový runtime důkaz. Ručně odvozené příklady nebyly vykonány. Pro propojení s produktem platí společný technický tok, pro stav sestavení a nasazení [evidence vydání](../../zmeny/vydani.md).
