# Pseudonymizace, JSON, náhled a šifrovaný archiv: úplná reference

[Technický tok](../../technika/darovani-dat-balicky.md) · [Datový formát](../../technika/darovani-dat-format.md) · [Provoz](../../provoz/darovani-dat-exporter.md) · [API](../../api/darovani-dat.md)

Tato část má 58 vlastních zdrojových definic. Každá má samostatně popsaných osm významových oblastí. Generované dataclass metody a doplňková pole nejsou nové ručně napsané funkce. Jde o čtení zdrojového stavu 25. října 2026, nikoli provedení exportu, databáze, šifrování nebo přístupu k účtu. Všechny definice patří do společné funkce darování dat; kritéria a nevykonané příklady jsou vedené v pracovní evidenci.

## Modul `pseudonym`

[`PCas`](#symbol-242e291b6bf08555) · [`PUdalost`](#symbol-4c41722bff11a4a5) · [`PDenni`](#symbol-313604b92ce6172d) · [`PProfil`](#symbol-f2eca0064e5167eb) · [`PNahrobek`](#symbol-56dd4cdbfdcc2290) · [`PseudoModel`](#symbol-30e67f6bbcfa09af) · [`_utc`](#symbol-d2d00eb402033aa9) · [`offset_min`](#symbol-43083435a6296eb2) · [`posun_okamzik`](#symbol-a1979f341284b5aa) · [`epoch_ms`](#symbol-bf853c7cea6ad919) · [`iso_s_offsetem`](#symbol-11ff627db377e410) · [`posun_den`](#symbol-ade5a86f4959cacf) · [`zona_v_case`](#symbol-38e7a8511159f320) · [`pcas`](#symbol-4120282a9759416d) · [`_odkazy`](#symbol-1dd9e71f12cafa6b) · [`_udalost`](#symbol-61cac8cc7b3f1e6f) · [`_denni`](#symbol-25283910bee2eacc) · [`_profil`](#symbol-804ea81aaaeb097f) · [`pseudonymizuj`](#symbol-de0dceb20a4b9fc6) · [`pseudonymizuj.lambda#1`](#symbol-cdbe5638779e63cd) · [`pseudonymizuj.lambda#2`](#symbol-58573f666dfbab67) · [`pseudonymizuj.lambda#3`](#symbol-8ef1c8aff7f218e5)

<a id="symbol-242e291b6bf08555"></a>

### `PCas`

**ID:** `SYMBOL-242e291b6bf08555` · **Zdroj:** `backend/services/donation/pseudonym.py:36–39`.

```python
class PCas:
```

**Účel:** Spojuje tři výstupní reprezentace posunutého okamžiku.

**Vstupy:** Epoch ms, ISO str s pevným původním offsetem a offset v minutách.

**Výstup:** Mutable dataclass ms/iso/offset.

**Postup a větve:** Uchová konzistentní trojici vytvořenou pcas.

**Vedlejší účinky:** Jen paměť, žádné nastavení hodin.

**Chyby a meze:** Constructor sám nekontroluje, že ms a iso označují stejný okamžik. Neobsahuje IANA název.

**Volající a souvislosti:** pcas; PUdalost, PProfil a Nightscout serializer.

**Čas a souběh:** Původní UTC offset se vztahuje ke skutečné události, nikoli k místním pravidlům posunutého kalendářního data.

<a id="symbol-4c41722bff11a4a5"></a>

### `PUdalost`

**ID:** `SYMBOL-4c41722bff11a4a5` · **Zdroj:** `backend/services/donation/pseudonym.py:43–50`.

```python
class PUdalost:
```

**Účel:** Uchovává událost po změně ID a času.

**Vstupy:** Druh, tabulka, UID, PCas, hodnoty/chybi a nullable konec_ms.

**Výstup:** Mutable dataclass pseudonymní události.

**Postup a větve:** Propojí časový obal a mapy z _udalost; zdrojový řádkový ID zde nemá samostatné pole.

**Vedlejší účinky:** Paměťové držení vybraných hodnot včetně případného názvu jídla.

**Chyby a meze:** Pseudonymní struktura není automaticky anonymní nebo bez veškerého volného textu.

**Volající a souvislosti:** _udalost; na_nightscout, _pokryti a výpočet období.

**Čas a souběh:** Uložený čas je posunutý; délka aktivity má zvláštní konec v epoch ms.

<a id="symbol-313604b92ce6172d"></a>

### `PDenni`

**ID:** `SYMBOL-313604b92ce6172d` · **Zdroj:** `backend/services/donation/pseudonym.py:54–60`.

```python
class PDenni:
```

**Účel:** Uchovává denní souhrn s posunutým datem a pseudonymním ID.

**Vstupy:** Zdroj, tabulka, uid, ISO date den, hodnoty a mapu nullable ISO okamžiků.

**Výstup:** Mutable dataclass; casy má default_factory.

**Postup a větve:** Drží výstup _denni, který posouvá date a skutečné okamžiky odlišnými helpery.

**Vedlejší účinky:** Pouze paměť; předané hodnoty nejsou automaticky hlubokou kopií.

**Chyby a meze:** Denní data mohou existovat i při period_from/to None, pokud nejsou bodové události.

**Volající a souvislosti:** _denni; nightscout._denni_dok a wearable soubory.

**Čas a souběh:** Neobsahuje původní kalendářní datum jako zvláštní výstupní pole.

<a id="symbol-f2eca0064e5167eb"></a>

### `PProfil`

**ID:** `SYMBOL-f2eca0064e5167eb` · **Zdroj:** `backend/services/donation/pseudonym.py:64–71`.

```python
class PProfil:
```

**Účel:** Uchovává historický profil s pseudonymní hranicí intervalu.

**Vstupy:** UID, nullable PCas start, hodnoty, iob_settings, nullable shifted known_valid_since/reason a chybi.

**Výstup:** Mutable dataclass pseudonymního profilu.

**Postup a větve:** Uchová výsledek _profil; neposkytuje vlastní léčebný výpočet.

**Vedlejší účinky:** Paměťové hodnoty pro následný serializer.

**Chyby a meze:** None hranice zůstává neznámá; nečiní minulost přesnou pouhou přítomností known_valid_since.

**Volající a souvislosti:** _profil; nightscout._profil_dok.

**Čas a souběh:** Pořadí intervalů zachovává caller, třída sama neřadí.

<a id="symbol-56dd4cdbfdcc2290"></a>

### `PNahrobek`

**ID:** `SYMBOL-56dd4cdbfdcc2290` · **Zdroj:** `backend/services/donation/pseudonym.py:75–78`.

```python
class PNahrobek:
```

**Účel:** Drží pseudonymní adresu soft-delete řádku a volitelný posunutý čas.

**Vstupy:** Tabulka, HMAC uid a nullable epoch ms.

**Výstup:** Mutable dataclass pro deleted.json.

**Postup a větve:** Přijme již přepsaný ID a čas bez dalšího hledání odpovídající události.

**Vedlejší účinky:** Sama nic nemaže ani nekomunikuje s importérem.

**Chyby a meze:** Shoda UID tombstone/událost není v této třídě ověřena; sensor start/stop mají jiné zprávy pro HMAC.

**Volající a souvislosti:** pseudonymizuj; na_nightscout vytváří deleted.json.

**Čas a souběh:** Čas smazání může zůstat None a není nahrazen aktuálním serverovým časem.

<a id="symbol-30e67f6bbcfa09af"></a>

### `PseudoModel`

**ID:** `SYMBOL-30e67f6bbcfa09af` · **Zdroj:** `backend/services/donation/pseudonym.py:82–92`.

```python
class PseudoModel:
```

**Účel:** Spojuje pseudonymní události, denní souhrny, profily a tombstones pro serializaci.

**Vstupy:** Kategorie, čtyři listy, posunuté tz_history_known_since, nullable period_from/to a nově nullable subjekt.

**Výstup:** Mutable dataclass bez přímé historie IANA zón nebo původních row ID.

**Postup a větve:** Uchová uspořádané výstupy pseudonymizuj. Subjekt je samostatná mapa, kterou samotný dataclass nefiltruje, nevaliduje nebo časově neposouvá.

**Vedlejší účinky:** Jen paměť, žádný ZIP, crypto, DB nebo síť.

**Chyby a meze:** Nezaručuje anonymitu; hodnoty v povolených polích mohou být citlivé. Perioda představuje bodové události, nikoli všechny soubory.

**Volající a souvislosti:** pseudonymizuj; na_nightscout, postav_meta a _pokryti.

**Čas a souběh:** Mezivrstva jednoho pokusu před vznikem finálních souborových bytes.

<a id="symbol-d2d00eb402033aa9"></a>

### `_utc`

**ID:** `SYMBOL-d2d00eb402033aa9` · **Zdroj:** `backend/services/donation/pseudonym.py:95–99`.

```python
def _utc(t: datetime) -> datetime:
```

**Účel:** Normalizuje datetime na UTC podle databázové konvence.

**Vstupy:** Datetime; naivní vstup znamená UTC, nikoli lokální čas serveru.

**Výstup:** Aware UTC datetime.

**Postup a větve:** Naivnímu přiřadí timezone.utc bez posunu; aware převede astimezone(UTC).

**Vedlejší účinky:** Žádná změna vstupního datetime nebo systémových hodin.

**Chyby a meze:** Neparsuje řetězce a neřeší chybné typy; naivní skutečně místní vstup by byl vyložen jinak, což není zde detekované.

**Volající a souvislosti:** Všechny časové helpery pseudonymizace a výběr zóny.

**Čas a souběh:** Základ pro přesný posun dnů a epoch převody; žádný dotaz na nynější čas.

<a id="symbol-43083435a6296eb2"></a>

### `offset_min`

**ID:** `SYMBOL-43083435a6296eb2` · **Zdroj:** `backend/services/donation/pseudonym.py:102–105`.

```python
def offset_min(zona: ZoneInfo, t: datetime) -> int:
```

**Účel:** Zjistí původní UTC offset uživatelovy zóny v okamžiku události.

**Vstupy:** ZoneInfo a skutečný datetime t.

**Výstup:** Celé minuty utcoffset; fallback nula při None/zero.

**Postup a větve:** _utc(t), převod do zona, utcoffset, total_seconds//60 a int.

**Vedlejší účinky:** Čte pravidla předané zóny v paměti/runtime timezone databázi; žádná DB nebo HTTP.

**Chyby a meze:** Není offset na posunutém datu. Neověřuje historickou správnost uživatelovy zóny; nevalidní typ propaguje.

**Volající a souvislosti:** pcas.

**Čas a souběh:** Používá skutečné t a proto zachovává jeho DST stav.

<a id="symbol-a1979f341284b5aa"></a>

### `posun_okamzik`

**ID:** `SYMBOL-a1979f341284b5aa` · **Zdroj:** `backend/services/donation/pseudonym.py:108–109`.

```python
def posun_okamzik(t: datetime, shift_days: int) -> datetime:
```

**Účel:** Přičte pevný počet celých UTC dnů ke skutečnému okamžiku.

**Vstupy:** Datetime t a shift_days, běžně záporný násobek 7 identity.

**Výstup:** Aware UTC datetime t + timedelta(days=shift_days).

**Postup a větve:** Normalizuje _utc, potom pevný timedelta; nepřepočítává místní kalendářní dny.

**Vedlejší účinky:** Bez zápisu a bez změny vstupu.

**Chyby a meze:** Samostatně nekontroluje rozsah posunu ani násobek 7; extrémní hodnoty mohou vyhodit datumový overflow.

**Volající a souvislosti:** pcas a konec aktivity/tombstones v pseudonymizaci.

**Čas a souběh:** Pevných 86400 sekund na den, nezávisle na letním čase.

<a id="symbol-bf853c7cea6ad919"></a>

### `epoch_ms`

**ID:** `SYMBOL-bf853c7cea6ad919` · **Zdroj:** `backend/services/donation/pseudonym.py:112–113`.

```python
def epoch_ms(t: datetime) -> int:
```

**Účel:** Převede UTC okamžik na celočíselné milisekundy od epochy.

**Vstupy:** Datetime; naivní konvence _utc.

**Výstup:** Integer floor podílu rozdílu vůči 1970-01-01 UTC jednou milisekundou.

**Postup a větve:** Timedelta celočíselné // timedelta(milliseconds=1).

**Vedlejší účinky:** Pouze aritmetika; nevytváří nový skutečný timestamp.

**Chyby a meze:** Ztrácí submilisekundový zbytek podlahovým dělením, včetně záporných časů; není zaokrouhlení k nejbližší ms.

**Volající a souvislosti:** pcas, konec aktivity a tombstones.

**Čas a souběh:** Rozlišení výsledného formátu je 1 ms, ne plná přesnost původní DB.

<a id="symbol-11ff627db377e410"></a>

### `iso_s_offsetem`

**ID:** `SYMBOL-11ff627db377e410` · **Zdroj:** `backend/services/donation/pseudonym.py:116–118`.

```python
def iso_s_offsetem(t_posunuty: datetime, offset: int) -> str:
```

**Účel:** Vyjádří posunutý okamžik s výslovným pevným offsetem původní události.

**Vstupy:** Posunutý datetime a offset v minutách.

**Výstup:** ISO8601 s milisekundami a numerickým offsetem.

**Postup a větve:** _utc, astimezone(timezone(timedelta(minutes=offset))), isoformat milliseconds.

**Vedlejší účinky:** Nový řetězec bez IANA názvu.

**Chyby a meze:** Offset není znovu odvozen z pravidel IANA na posunutém datu; neplatný offset nebo datum propaguje chybu.

**Volající a souvislosti:** pcas a pseudonymizuj pro UTC hranice období.

**Čas a souběh:** Zachová původní místní hodinu při stejném offsetu, ne historickou platnost IANA zóny na novém datu.

<a id="symbol-ade5a86f4959cacf"></a>

### `posun_den`

**ID:** `SYMBOL-ade5a86f4959cacf` · **Zdroj:** `backend/services/donation/pseudonym.py:121–122`.

```python
def posun_den(d: date, shift_days: int) -> str:
```

**Účel:** Přesune datum denního souhrnu o počet kalendářních dnů identity.

**Vstupy:** Date d a shift_days.

**Výstup:** ISO date řetězec bez hodin nebo pásma.

**Postup a větve:** Date + timedelta(days=shift_days), potom isoformat.

**Vedlejší účinky:** Jen aritmetika bez mutace.

**Chyby a meze:** Neřeší DST protože vstup nemá čas; extrémní datum/posun může selhat.

**Volající a souvislosti:** _denni.

**Čas a souběh:** Týdenní násobek posunu zachová den v týdnu v kalendáři.

<a id="symbol-38e7a8511159f320"></a>

### `zona_v_case`

**ID:** `SYMBOL-38e7a8511159f320` · **Zdroj:** `backend/services/donation/pseudonym.py:125–133`.

```python
def zona_v_case(zony: list, t: datetime) -> ZoneInfo:
```

**Účel:** Vybere nejnovější známou zónu platnou nejpozději v původním okamžiku.

**Vstupy:** Seřazené dvojice (hranice v UTC nebo None, IANA zóna nebo None) a skutečné t.

**Výstup:** ZoneInfo přes safe_zoneinfo; běžný fallback je Europe/Prague.

**Postup a větve:** Postupně přebírá zóny s None nebo od<=t, při první budoucí hranici končí; safe_zoneinfo ověří jméno.

**Vedlejší účinky:** Žádné DB; může se opřít o runtime pravidla zón.

**Chyby a meze:** Předpokládá seřazení. Prázdná/neplatná/neznámá historie se nevyhodí, ale spadne na fallback, ne na prokázanou uživatelovu zónu.

**Volající a souvislosti:** pcas.

**Čas a souběh:** Vyhledává podle skutečného času, nikoli posunutého t.

<a id="symbol-4120282a9759416d"></a>

### `pcas`

**ID:** `SYMBOL-4120282a9759416d` · **Zdroj:** `backend/services/donation/pseudonym.py:136–139`.

```python
def pcas(t: datetime, shift_days: int, zony: list) -> PCas:
```

**Účel:** Sestaví konzistentní posunuté ms/ISO s offsetem původní události.

**Vstupy:** Skutečný t, shift_days a historie zón.

**Výstup:** PCas(ms, iso, offset).

**Postup a větve:** Vybere původní zónu, vypočte její offset na t; posune UTC okamžik, vytvoří epoch ms a ISO se zachovaným offsetem.

**Vedlejší účinky:** Paměťový časový obal; bez změny zóny nebo DB.

**Chyby a meze:** Dědí chyby datetime helperů a nejistotu historie. Zachování hodin a weekday neznamená anonymitu; posloupnost offsetů může odhalit posun.

**Volající a souvislosti:** _udalost, _denni pro vnitřní časy, _profil a tz_history_known_since.

**Čas a souběh:** Původní DST offset se znovu použije na posunutém kalendářním datu.

<a id="symbol-1dd9e71f12cafa6b"></a>

### `_odkazy`

**ID:** `SYMBOL-1dd9e71f12cafa6b` · **Zdroj:** `backend/services/donation/pseudonym.py:142–151`.

```python
def _odkazy(t: Tajemstvi, hodnoty: dict) -> dict:
```

**Účel:** Nahradí dva známé cizí row ID pseudonymními odkazy.

**Vstupy:** Tajemstvi a mapa hodnot; ODKAZY meal_event_id/bolus_suggestion_id.

**Výstup:** Nový dict s linked_meal_uid/linked_suggestion_uid namísto původních klíčů.

**Postup a větve:** Známý klíč s nenull hodnotou HMACuje podle cílové tabulky; null známý klíč vynechá; ostatní hodnoty přímo kopíruje.

**Vedlejší účinky:** Jen mělká kopie mapy, bez SQL lookup nebo validačního spojení.

**Chyby a meze:** Neověřuje, že odkazovaný řádek je exportovaný. Neznámé jiné ID klíče by se zde nesanitizovaly; běžný vstup omezuje allowlista a převod.

**Volající a souvislosti:** _udalost.

**Čas a souběh:** Stejný tajný klíč umožňuje stabilní vazby mezi balíčky stejné identity.

<a id="symbol-61cac8cc7b3f1e6f"></a>

### `_udalost`

**ID:** `SYMBOL-61cac8cc7b3f1e6f` · **Zdroj:** `backend/services/donation/pseudonym.py:154–161`.

```python
def _udalost(u: Udalost, t: Tajemstvi, zony) -> PUdalost:
```

**Účel:** Převede jednu skutečnou událost na pseudonymní záznam.

**Vstupy:** Udalost, Tajemstvi a historie zón.

**Výstup:** PUdalost se stabilním UID, posunutým PCas a nullable konec_ms.

**Postup a větve:** HMAC table/zdroj_id, pcas pro začátek, _odkazy pro hodnoty, kopie chybi, samostatný posun konce.

**Vedlejší účinky:** Alokuje nový obal a mapy; nedělá nový klinický výpočet.

**Chyby a meze:** Hodnoty nepřefiltruje podle kategorií ani typu; vstupní allowlist je odpovědnost čtení. Chyba chybějícího času se neopravuje.

**Volající a souvislosti:** pseudonymizuj přes generátor všech model.udalosti.

**Čas a souběh:** Délka aktivity může zůstat původní uložená hodnota; zde se nepřepočítává z rozdílu časů.

<a id="symbol-25283910bee2eacc"></a>

### `_denni`

**ID:** `SYMBOL-25283910bee2eacc` · **Zdroj:** `backend/services/donation/pseudonym.py:164–169`.

```python
def _denni(d: DenniZaznam, t: Tajemstvi, zony) -> PDenni:
```

**Účel:** Pseudonymizuje denní souhrn a jeho vnitřní okamžiky.

**Vstupy:** DenniZaznam, Tajemstvi a historie zón.

**Výstup:** PDenni s UID, posunutým den a mapou časových ISO hodnot.

**Postup a větve:** Pro každý nenull vnitřní datetime pcas.iso; null zachová; date posun_den a kopie hodnot.

**Vedlejší účinky:** Nový paměťový záznam; bez DB nebo souboru.

**Chyby a meze:** Denní hodnoty se nepřepočítávají; date nemá automatické odvození od shifted bedtime a může být samostatnou historickou definicí zdroje.

**Volající a souvislosti:** pseudonymizuj pro model.denni.

**Čas a souběh:** Používá týž shift jako všechny ostatní záznamy identity.

<a id="symbol-804ea81aaaeb097f"></a>

### `_profil`

**ID:** `SYMBOL-804ea81aaaeb097f` · **Zdroj:** `backend/services/donation/pseudonym.py:172–180`.

```python
def _profil(p: IntervalProfilu, t: Tajemstvi, zony) -> PProfil:
```

**Účel:** Pseudonymizuje interval uložených profilových parametrů.

**Vstupy:** IntervalProfilu, Tajemstvi a historie zón.

**Výstup:** PProfil s UID pro profile_interval:klic a posunutými známými hranicemi.

**Postup a větve:** HMAC klíče intervalu; nullable start/known_valid_since převádí pcas; kopie hodnot, jednotlivých iob dict a chybi; reason ponechá.

**Vedlejší účinky:** Alokace kopií, žádné IOB/ISF výpočty nebo DB.

**Chyby a meze:** Hodnoty dále nesanitizuje ani nedoplňuje chybějící minulost. Mělké kopie nejsou izolace libovolných vnořených objektů.

**Volající a souvislosti:** pseudonymizuj pro model.profily.

**Čas a souběh:** Neznámý start zůstává None; čas známé platnosti se neposouvá na dnešní čas.

<a id="symbol-de0dceb20a4b9fc6"></a>

### `pseudonymizuj`

**ID:** `SYMBOL-de0dceb20a4b9fc6` · **Zdroj:** `backend/services/donation/pseudonym.py:183–208`.

```python
def pseudonymizuj(model: ExportniModel, t: Tajemstvi) -> PseudoModel:
```

**Účel:** Převede celý vybraný skutečný model na stabilně uspořádaný pseudonymní model.

**Vstupy:** ExportniModel a Tajemstvi; prázdnou historii zón nahrazuje [(None, None)].

**Výstup:** PseudoModel s kategoriemi, uspořádanými událostmi, denními daty, profily, náhrobky, posunutým obdobím a nově mělkou kopií subjektu.

**Postup a větve:** Použije stávající UID a časové helpery; řadí události podle ms/tabulka/uid, denní podle den/tabulka/uid a náhrobky podle tabulka/uid. Profily zachová v dodaném pořadí. Perioda je z bodových událostí; subjekt přenese přes dict nebo None.

**Vedlejší účinky:** Nové vnější kolekce bez I/O. Subject kopíruje jen mělce; jeho vnořené seznamy a mapy nejsou nově hluboce anonymizovány.

**Chyby a meze:** Perioda může být None i při existujících denních/profilových datech. Neodstraňuje citlivý obsah povolených polí a neověřuje shodu tombstone UID se všemi exportními druhy.

**Volající a souvislosti:** sluzba.sestav_soubory a standalone nahled.

**Čas a souběh:** Determinismus pro stejný model/tajemství a timezone pravidla; identita a skutečná zóna určují výsledek, ne čas vytvoření balíčku.

<a id="symbol-cdbe5638779e63cd"></a>

### `pseudonymizuj.lambda#1`

**ID:** `SYMBOL-cdbe5638779e63cd` · **Zdroj:** `backend/services/donation/pseudonym.py:187–187`.

```python
lambda x: (x.cas.ms, x.tabulka, x.uid)
```

**Účel:** Určuje stabilní pořadí pseudonymních bodových událostí.

**Vstupy:** PUdalost x.

**Výstup:** Tuple x.cas.ms, x.tabulka, x.uid.

**Postup a větve:** Řadicí klíč v sorted po převodu událostí.

**Vedlejší účinky:** Bez mutace; pouze čtení tří polí.

**Chyby a meze:** Neprovádí deduplikaci ani validaci UID či času.

**Volající a souvislosti:** sorted v pseudonymizuj pro udalosti; role donation.events.sort.

**Čas a souběh:** Při shodném čase rozhodne tabulka a pak UID, nikoli skutečné pořadí zápisu DB.

<a id="symbol-58573f666dfbab67"></a>

### `pseudonymizuj.lambda#2`

**ID:** `SYMBOL-58573f666dfbab67` · **Zdroj:** `backend/services/donation/pseudonym.py:193–193`.

```python
lambda x: (x.den, x.tabulka, x.uid)
```

**Účel:** Určuje stabilní pořadí denních pseudonymních souhrnů.

**Vstupy:** PDenni x.

**Výstup:** Tuple x.den, x.tabulka, x.uid.

**Postup a větve:** Lexikografický klíč ISO date, tabulky a UID.

**Vedlejší účinky:** Bez I/O nebo změny záznamu.

**Chyby a meze:** Neověřuje, že den odpovídá hodinovým časům uvnitř souhrnu.

**Volající a souvislosti:** sorted v pseudonymizuj pro denni; role donation.daily.sort.

**Čas a souběh:** Den je již posunutý stejným tajemstvím identity.

<a id="symbol-8ef1c8aff7f218e5"></a>

### `pseudonymizuj.lambda#3`

**ID:** `SYMBOL-8ef1c8aff7f218e5` · **Zdroj:** `backend/services/donation/pseudonym.py:200–200`.

```python
lambda x: (x.tabulka, x.uid)
```

**Účel:** Ustálí pořadí pseudonymních náhrobků.

**Vstupy:** PNahrobek x.

**Výstup:** Tuple x.tabulka, x.uid.

**Postup a větve:** Řazení podle tabulky a UID bez ohledu na deleted timestamp.

**Vedlejší účinky:** Jen čtení polí.

**Chyby a meze:** Neslučuje opakované tombstones a neopravuje UID mismatch start/stop senzorů.

**Volající a souvislosti:** sorted v pseudonymizuj pro nahrobky; role donation.deleted.sort.

**Čas a souběh:** Stabilní pořadí není chronologické pořadí výmazu ani potvrzení aplikace u příjemce.

### Datová pole a konstanty modulu

| Vlastník | Pole | Typ nebo výchozí deklarace | Význam |
|---|---|---|---|
| `<module>` | `EPOCHA` | `datetime(1970, 1, 1, tzinfo=timezone.utc)` | UTC počátek Unix epochy pro převod posunutého okamžiku na milisekundy. |
| `PCas` | `ms` | `int` | Posunutý UTC okamžik jako Unix milisekundy. |
| `PCas` | `iso` | `str` | Posunutý okamžik vyjádřený pevným offsetem původní události. |
| `PCas` | `offset` | `int` | Původní místní UTC offset v minutách. |
| `PUdalost` | `druh` | `str` | Přenesený typ události. |
| `PUdalost` | `tabulka` | `str` | Jmenný prostor, zůstává jako metadata zdroje. |
| `PUdalost` | `uid` | `str` | 128bitový zkrácený HMAC, nikoli původní interní ID. |
| `PUdalost` | `cas` | `PCas` | Posunutý PCas počátku. |
| `PUdalost` | `hodnoty` | `dict[str, Any]` | Kopie vybraných hodnot s převedenými vazbami. |
| `PUdalost` | `chybi` | `dict[str, str]` | Kopie důvodů chybějících údajů. |
| `PUdalost` | `konec_ms` | `Optional[int]` | Volitelný posunutý UTC konec aktivity. |
| `PDenni` | `zdroj` | `str` | Typ denního zdroje. |
| `PDenni` | `tabulka` | `str` | Jmenný prostor původního souhrnu. |
| `PDenni` | `uid` | `str` | Pseudonymní HMAC UID souhrnu. |
| `PDenni` | `den` | `str` | Zdrojové denní datum posunuté o celé týdny. |
| `PDenni` | `hodnoty` | `dict[str, Any]` | Přenesené povolené souhrnné hodnoty. |
| `PDenni` | `casy` | `dict[str, Optional[str]]` | Doplňkové posunuté ISO časy, s None při chybějícím čase. |
| `PProfil` | `uid` | `str` | HMAC UID z přesného jmenného prostoru profile_interval a časového klíče; vstup určuje pseudonym._profil. |
| `PProfil` | `start` | `Optional[PCas]` | Posunutý PCas nebo None pro neznámý počátek. |
| `PProfil` | `hodnoty` | `dict[str, Any]` | Přenesené známé profilové hodnoty, nejsou novým léčebným návrhem. |
| `PProfil` | `iob_settings` | `list[dict]` | Přenesená nastavení DIA/peak. |
| `PProfil` | `known_valid_since` | `Optional[str]` | Posunutý ISO důkaz známého stavu. |
| `PProfil` | `reason` | `Optional[str]` | Přenesený důvod neznámé minulosti. |
| `PProfil` | `chybi` | `dict[str, str]` | Mapa důvodů neznámých profilových údajů. |
| `PNahrobek` | `tabulka` | `str` | Jmenný prostor zmazané události. |
| `PNahrobek` | `uid` | `str` | HMAC právě předaného zdrojového ID; neexpanduje senzorové suffixy. |
| `PNahrobek` | `ms` | `Optional[int]` | Posunutý čas smazání, nebo None. |
| `PseudoModel` | `kategorie` | `dict[str, bool]` | Kopie kategorií balíčku. |
| `PseudoModel` | `udalosti` | `list[PUdalost]` | Pseudonymní události seřazené čas/tabulka/UID. |
| `PseudoModel` | `denni` | `list[PDenni]` | Posunuté denní souhrny seřazené den/tabulka/UID. |
| `PseudoModel` | `profily` | `list[PProfil]` | Pseudonymní profilové intervaly v přeneseném pořadí. |
| `PseudoModel` | `nahrobky` | `list[PNahrobek]` | Náhrobky seřazené tabulka/UID. |
| `PseudoModel` | `tz_history_known_since` | `Optional[str]` | Posunutý čas znalosti první zóny. |
| `PseudoModel` | `period_from` | `Optional[str]` | Minimum posunutých bodových časů v ISO nebo None. |
| `PseudoModel` | `period_to` | `Optional[str]` | Maximum posunutých bodových časů v ISO nebo None. |
| `PseudoModel` | `subjekt` | `Optional[dict]` | Nullable mělká kopie subjektu. Jeho pásma a textové kódy se znovu neposouvají ani nepřepočítávají; vnořené struktury nejsou deep-copy. |

## Modul `nightscout`

[`_cislo`](#symbol-d182e742f42e0378) · [`_trida`](#symbol-884301d95bd01ff5) · [`_zaklad`](#symbol-571ee80a7fd19e44) · [`_missing`](#symbol-0f4d4eb6d6bd8a0f) · [`_nastav`](#symbol-b73ad956f2a211c8) · [`_entry`](#symbol-f3e897f608b6ac5c) · [`_insulin`](#symbol-e79852c7e5926ab5) · [`_jidlo`](#symbol-5d6d2962fb70d7fc) · [`_zachrana`](#symbol-7b22177c67f414ad) · [`_senzor`](#symbol-04ebff283e43ab07) · [`vysledek_navrhu`](#symbol-5c59ce25a1e93662) · [`_navrh`](#symbol-0b069aece179a64d) · [`_iob`](#symbol-43c7263fee638c8d) · [`_upozorneni`](#symbol-0eb6fe671ba5d571) · [`_denni_dok`](#symbol-e0e9701b14c64e09) · [`_profil_dok`](#symbol-bbf32c2a555c311b) · [`_profil_dok.slot`](#symbol-fba1d2932ceb8bf3) · [`soubory_kategorii`](#symbol-d4d5a23d41dc28d5) · [`na_nightscout`](#symbol-d1b2f9300c5db70c) · [`pocet_zaznamu`](#symbol-455ce9eeba2f9c6a)

<a id="symbol-d182e742f42e0378"></a>

### `_cislo`

**ID:** `SYMBOL-d182e742f42e0378` · **Zdroj:** `backend/services/donation/nightscout.py:56–60`.

```python
def _cislo(v: Any) -> Any:
```

**Účel:** Převede uložený Decimal na JSON-kompatibilní float.

**Vstupy:** Libovolná hodnota v; běžně číslo nebo None.

**Výstup:** Float pro Decimal, ostatní hodnoty nezměněné.

**Postup a větve:** isinstance Decimal→float(v); jinak return v.

**Vedlejší účinky:** Žádný zápis, jen případná numerická konverze.

**Chyby a meze:** Obecný převod Decimal→binaryfloat není matematicky bezeztrátový navzdory docstringu; není finite, bool nebo typová validace.

**Volající a souvislosti:** _nastav a většina Nightscout numerických mapperů.

**Čas a souběh:** Synchronní při serializaci; nedělá nové klinické přepočty.

<a id="symbol-884301d95bd01ff5"></a>

### `_trida`

**ID:** `SYMBOL-884301d95bd01ff5` · **Zdroj:** `backend/services/donation/nightscout.py:63–67`.

```python
def _trida(zdroj: Any) -> str:
```

**Účel:** Převede zdrojový tag na omezenou exportní třídu device.

**Vstupy:** Libovolný zdroj; nenulový neprázdný str projde slug cestou.

**Výstup:** glucobite nebo glucobite:slug s nejvýše 32 znaky slugu.

**Postup a větve:** Trim+lower, regex znaky mimo ASCII a nepovolené znaky nahradí _, ořízne _, zkrátí na 32 znaků; prázdno→APP.

**Vedlejší účinky:** Pouze text v paměti, žádné fyzické device ID.

**Chyby a meze:** Nejde o transliteraci ani důkaz, že libovolný source řetězec neobsahuje citlivou informaci; sloupcová allowlista neověřuje význam hodnoty.

**Volající a souvislosti:** _entry, _insulin a _jidlo.

**Čas a souběh:** Deterministický popisek zdroje, nikoli ověření aktuálního zařízení.

<a id="symbol-571ee80a7fd19e44"></a>

### `_zaklad`

**ID:** `SYMBOL-571ee80a7fd19e44` · **Zdroj:** `backend/services/donation/nightscout.py:70–77`.

```python
def _zaklad(u: PUdalost, *, pole_casu: str='dateString') -> dict:
```

**Účel:** Vytvoří společnou hlavičku jedné pseudonymní bodové události.

**Vstupy:** PUdalost a keyword pole_casu default dateString.

**Výstup:** Dict identifier/date/dynamické časové pole/utcOffset/app.

**Postup a větve:** Přenese UID, epochms a ISO z PCas; prefix APP glucobite.

**Vedlejší účinky:** Nový dict bez I/O.

**Chyby a meze:** Neověřuje shodu ms a ISO ani přípustnost alternativního názvu časového pole; běžné callery dávají dateString nebo created_at.

**Volající a souvislosti:** _entry, _insulin, _jidlo, _zachrana, _senzor a _navrh.

**Čas a souběh:** Používá již posunutý čas; nepřidává skutečný čas vytvoření souboru.

<a id="symbol-0f4d4eb6d6bd8a0f"></a>

### `_missing`

**ID:** `SYMBOL-0f4d4eb6d6bd8a0f` · **Zdroj:** `backend/services/donation/nightscout.py:80–83`.

```python
def _missing(doc: dict, chybi: dict) -> dict:
```

**Účel:** Připojí uspořádanou mapu důvodů chybějících údajů.

**Vstupy:** Výstupní dict a mapa chybi.

**Výstup:** Tentýž doc, případně doplněný gb_missing.

**Postup a větve:** Při neprázdném chybi vloží dict sorted položek; jinak doc ponechá.

**Vedlejší účinky:** Mutuje předaný doc v paměti.

**Chyby a meze:** Sama neodstraňuje None nebo nedoplňuje důvody chybějících polí; blanket příslib vynechání všech null neplatí pro ostatní mappery.

**Volající a souvislosti:** Nightscout mappery s vlastní mapou missing.

**Čas a souběh:** Synchronní závěrečný krok dokumentu.

<a id="symbol-b73ad956f2a211c8"></a>

### `_nastav`

**ID:** `SYMBOL-b73ad956f2a211c8` · **Zdroj:** `backend/services/donation/nightscout.py:86–92`.

```python
def _nastav(doc: dict, chybi: dict, klic: str, hodnota: Any, duvod: str) -> None:
```

**Účel:** Odliší chybějící None od uložené nenulové či nulové hodnoty.

**Vstupy:** Doc, chybi, výstupní klíč, hodnota a důvod absence.

**Výstup:** None; změněný doc nebo chybi.

**Postup a větve:** _cislo; při None chybi.setdefault, jinak doc[klic]=hodnota.

**Vedlejší účinky:** Mutuje dvě předané mapy bez DB.

**Chyby a meze:** Nula a False se neoznačí jako chybějící. Neověřuje medicínský rozsah, finite ani všechny JSON typy; původní důvod se nepřepíše.

**Volající a souvislosti:** Přímo _insulin, _jidlo a _zachrana. Profilové sloty volají _cislo přímo a _nastav nepoužívají.

**Čas a souběh:** Synchronní při sestavení dokumentu; nejde o výpočet náhradní hodnoty.

<a id="symbol-f3e897f608b6ac5c"></a>

### `_entry`

**ID:** `SYMBOL-f3e897f608b6ac5c` · **Zdroj:** `backend/services/donation/nightscout.py:94–104`.

```python
def _entry(u: PUdalost) -> dict:
```

**Účel:** Připraví jeden CGM bod v podobě Nightscout s původní mmol hodnotou.

**Vstupy:** PUdalost glucose s value, quality_flag a source.

**Výstup:** Dict type=sgv, device, gb_mmol, integer sgv a případné gb_missing.

**Postup a větve:** Základ; source slug; gb_mmol přes _cislo; sgv=floor(mmol*18.0+0.5); quality ponechá i None; direction označí neukládané.

**Vedlejší účinky:** Nový dokument v paměti, žádná změna původní glykémie nebo alarmu.

**Chyby a meze:** None/nenumerický/NaN/inf mohou při aritmetice selhat; zde nejsou fyziologické bounds. Původní reader hodnotu None zahazuje. Konverzní mg/dL je odvozené zaokrouhlené pole.

**Volající a souvislosti:** na_nightscout při zapnuté glucose kategorii.

**Čas a souběh:** Zachovává posunutý timestamp; nevytváří trend nebo čerstvostní rozhodnutí.

<a id="symbol-e79852c7e5926ab5"></a>

### `_insulin`

**ID:** `SYMBOL-e79852c7e5926ab5` · **Zdroj:** `backend/services/donation/nightscout.py:108–133`.

```python
def _insulin(u: PUdalost) -> dict:
```

**Účel:** Mapuje uloženou dávku do Nightscout treatment bez nového výpočtu dávky.

**Vstupy:** PUdalost insulin s amount, typem, podtypem, source, linkedUID a volitelným edited.

**Výstup:** Treatment created_at s insulin a rozšířeními gb_kind/class/subtype/entry/link/pizza/edited.

**Postup a větve:** Long typ má prioritu; jinak linked meal→MealBolus, ostatní → CorrectionBolus. _nastav rozliší missing amount; entry je jeden ze 3 známých zdrojů nebo other.

**Vedlejší účinky:** Nový paměťový dict; žádný zápis dávky nebo přepočet IOB.

**Chyby a meze:** Typ long rozhoduje pouze text exportu; optional pole mohou být explicitně None. Class řetězec ořízne na 50 znaků; existence linkedUID nedokládá export cíle.

**Volající a souvislosti:** na_nightscout pro zapnuté insulin.

**Čas a souběh:** Exportuje historický záznam a jeho uložené edited z porovnání updated/created, nikoli klinické doporučení.

<a id="symbol-5d6d2962fb70d7fc"></a>

### `_jidlo`

**ID:** `SYMBOL-5d6d2962fb70d7fc` · **Zdroj:** `backend/services/donation/nightscout.py:136–159`.

```python
def _jidlo(u: PUdalost, kategorie: dict) -> dict:
```

**Účel:** Vytvoří jídelní treatment a respektuje samostatné přepínače sacharidů a maker.

**Vstupy:** PUdalost meal a mapa kategorií.

**Výstup:** CarbCorrection s gb_kind=meal, sacharidy/názvem podle carbs a makry podle macros.

**Postup a větve:** Carbs větev přidá carbs, zdroj, estimated/category; pravdivý food_name převede str[:255], jinak při existujícím klíči missing. Macros _nastav fat/protein/fiber/kcal.

**Vedlejší účinky:** Nový dokument; jídlo ani makra se nedopočítávají.

**Chyby a meze:** Názvy jídel jsou skutečně exportovaný potenciálně citlivý volný obsah; poznámky/fotky jsou mimo sloupcový výběr čtečky. Pole nelze popsat jako anonymní.

**Volající a souvislosti:** na_nightscout pro zapnuté carbs nebo macros; jádro běžně vždy drží carbs.

**Čas a souběh:** Uložený snapshot názvu patří době jídla; není čten z dnešního katalogu.

<a id="symbol-7b22177c67f414ad"></a>

### `_zachrana`

**ID:** `SYMBOL-7b22177c67f414ad` · **Zdroj:** `backend/services/donation/nightscout.py:162–174`.

```python
def _zachrana(u: PUdalost) -> dict:
```

**Účel:** Mapuje uložené záchranné sacharidy do treatment.

**Vstupy:** PUdalost rescue s carbs_grams, carbs_source, carb_type, unit_type, amount.

**Výstup:** CarbCorrection gb_kind=rescue, carbsy přes _nastav a doplňková pole.

**Postup a větve:** Přenese uložené gramy a zdroj, None carbsy označí důvodem; amount pouze převede _cislo.

**Vedlejší účinky:** Nový dict, bez doporučení nebo potvrzení skutečného příjmu.

**Chyby a meze:** Nedopočítává gramy z jednotek/amount; některá rozšíření mohou zůstat None bez vlastního missing záznamu.

**Volající a souvislosti:** na_nightscout pro rescue.

**Čas a souběh:** Čas je původní záznam příjmu po jednotném posunu, nikoli čas exportu.

<a id="symbol-04ebff283e43ab07"></a>

### `_senzor`

**ID:** `SYMBOL-04ebff283e43ab07` · **Zdroj:** `backend/services/donation/nightscout.py:177–184`.

```python
def _senzor(u: PUdalost) -> dict:
```

**Účel:** Mapuje zaznamenaný start nebo konec senzoru do treatment.

**Vstupy:** PUdalost druhu sensor_start nebo sensor_stop, sensor_type a expected_duration_days.

**Výstup:** SensorStart nebo SensorStop s gb_kind=sensor a dvěma evidenčními rozšířeními.

**Postup a větve:** Podle druhu vybere eventType; ponechá PCas/UID, typ a očekávané dny.

**Vedlejší účinky:** Nevytváří fyzickou aktivaci, měření nebo prodloužení senzoru.

**Chyby a meze:** Nevaliduje délku ani model. EventUID start/stop používá reader suffix, který se liší od současného tombstone původním ID.

**Volající a souvislosti:** na_nightscout pro zapnuté sensors.

**Čas a souběh:** Začátek a konec jedné relace jsou dvě samostatné exportní události.

<a id="symbol-5c59ce25a1e93662"></a>

### `vysledek_navrhu`

**ID:** `SYMBOL-5c59ce25a1e93662` · **Zdroj:** `backend/services/donation/nightscout.py:193–200`.

```python
def vysledek_navrhu(h: dict) -> str:
```

**Účel:** Odvodí omezený textový výsledek návrhu pouze z uložených polí.

**Vstupy:** Suggested_dose, actual_dose a override_amount z mapy h.

**Výstup:** changed při přítomném override; unknown při chybějícím suggested/actual; jinak accepted nebochanged.

**Postup a větve:** Nejprve override is not None; pak missing; pak abs(float(actual)-float(suggested))<0.05.

**Vedlejší účinky:** Žádná DB, žádná změna dávky nebo logu rozhodnutí.

**Chyby a meze:** Observed_dose se zde nepoužívá; declined se nehádá. Přítomný override 0 je changed. Float konverze může selhat; mez 0.05 je vlastní exportní pravidlo.

**Volající a souvislosti:** _navrh pro gb_outcome.

**Čas a souběh:** Historická klasifikace není současný léčebný návrh ani záruka skutečného podání.

<a id="symbol-0b069aece179a64d"></a>

### `_navrh`

**ID:** `SYMBOL-0b069aece179a64d` · **Zdroj:** `backend/services/donation/nightscout.py:203–216`.

```python
def _navrh(u: PUdalost) -> dict:
```

**Účel:** Přenese uložený bolusový návrh a jeho exportní klasifikaci.

**Vstupy:** PUdalost suggestion a sada 16 BOLUSCALC polí.

**Výstup:** BolusWizard treatment s boluscalc, gb_outcome a missing calc_version.

**Postup a větve:** Všechna známá pole vloží přes _cislo včetně None; boluscalc.units=mmol, outcome přes vysledek_navrhu; gb_calc_version=None a důvod neukládáno.

**Vedlejší účinky:** Nový exportní dokument; dávku ani IOB/trend znovu nepočítá.

**Chyby a meze:** Boluscalc obsahuje i explicitní null, takže obecná formulace o vynechání každého missing pole není přesná. Neurčuje klinickou správnost uloženého návrhu.

**Volající a souvislosti:** na_nightscout pro volitelné bolus_suggestions.

**Čas a souběh:** Používá snapshot návrhu vytvořený aplikací v minulosti.

<a id="symbol-43c7263fee638c8d"></a>

### `_iob`

**ID:** `SYMBOL-43c7263fee638c8d` · **Zdroj:** `backend/services/donation/nightscout.py:219–232`.

```python
def _iob(u: PUdalost) -> dict:
```

**Účel:** Exportuje uložený vzorek aktivního inzulinu bez nového modelování.

**Vstupy:** PUdalost iob s iob_value a calculation_basis.

**Výstup:** Devicestatus dict s iob.timestamp a volitelným iob.iob, gb_basis a missing.

**Postup a větve:** Přenese čas do created_at/date/iob.timestamp; None u iob zaznamená neuloženo, jinak _cislo.

**Vedlejší účinky:** Jen paměťový výstup; výpočet inzulinové křivky se nespouští.

**Chyby a meze:** Chybějící IOB není nulový IOB; basis může být None. Neověřuje aktuálnost nebo vhodnost pro dávku.

**Volající a souvislosti:** na_nightscout pro volitelné iob.

**Čas a souběh:** Snapshot timestamp je posunutý čas uloženého vzorku.

<a id="symbol-0eb6fe671ba5d571"></a>

### `_upozorneni`

**ID:** `SYMBOL-0eb6fe671ba5d571` · **Zdroj:** `backend/services/donation/nightscout.py:235–249`.

```python
def _upozorneni(u: PUdalost) -> dict:
```

**Účel:** Převádí uložené typy a výsledky upozornění bez textu notifikace.

**Vstupy:** PUdalost alert nebo missed_bolus a omezená numerická/stavová pole.

**Výstup:** Dict identifier/date/dateString/utcOffset s typem, outcome, gb_source a rozšířeními.

**Postup a větve:** Alert type str[:40] nebo unknown; missed_bolus pevný typ, nullable outcome, severity/rise/confirmed a případný linked meal UID.

**Vedlejší účinky:** Nevyvolává alarm ani neposílá notifikaci.

**Chyby a meze:** Nedokládá doručení nebo uživatelovu reakci; confirmed je jen uložené pole. Některé hodnoty zůstanou None.

**Volající a souvislosti:** na_nightscout pro alerts.

**Čas a souběh:** Historický záznam po posunu času, ne živé vyhodnocení glykémie.

<a id="symbol-e0e9701b14c64e09"></a>

### `_denni_dok`

**ID:** `SYMBOL-e0e9701b14c64e09` · **Zdroj:** `backend/services/donation/nightscout.py:252–256`.

```python
def _denni_dok(p) -> dict:
```

**Účel:** Zabalí pseudonymní denní souhrn do plochého JSON dokumentu.

**Vstupy:** PDenni s uid, den, hodnoty, casy.

**Výstup:** Dict identifier/date plus číselné hodnoty a vnitřní ISO časy.

**Postup a větve:** Základ; update hodnot přes _cislo; update časové mapy.

**Vedlejší účinky:** Nový dict bez přepočtu denního souhrnu.

**Chyby a meze:** Předpokládá bezpečné nepřekrývající se klíče z vlastních readerů; obecné vstupní mapy by mohly přepsat základ.

**Volající a souvislosti:** Garmin/Oura/HealthConnect větve na_nightscout.

**Čas a souběh:** Date je posunutý kalendářní den; vnitřní časy již převedl pseudonym._denni.

<a id="symbol-bbf32c2a555c311b"></a>

### `_profil_dok`

**ID:** `SYMBOL-bbf32c2a555c311b` · **Zdroj:** `backend/services/donation/nightscout.py:259–313`.

```python
def _profil_dok(p) -> dict:
```

**Účel:** Převede historický profil do omezené Nightscout store struktury.

**Vstupy:** PProfil hodnoty a uložená iob_settings jednotlivých podtypů.

**Výstup:** Profile dokument s defaultProfile=gb, store.gb, hranici a rozšířeními včetně missing.

**Postup a větve:** ICR/ruční ISF/cíle jako slot 00:00. Ze všech non-None/nonlong podtypů použije DIAh jen při jediné odlišné dia_min; round(minutes/60,4). Basal[], timezone=None; zachová jednotlivá IOB nastavení.

**Vedlejší účinky:** Jen export v paměti; ISF, ICR, DIA ani bazál se léčebně neodhadují.

**Chyby a meze:** Není úplný profil z pumpy. Rozdílné DIA→None s důvodem; target_postmeal=None nevyplní střed, jen důvod. Explicitnínull existují. Zaokrouhlená DIA je další odvozené pole vedle sgv.

**Volající a souvislosti:** na_nightscout při profile.

**Čas a souběh:** Hranice profilu je posunutá; start=None a reason/known_valid_since zachovávají neznámou minulost.

<a id="symbol-fba1d2932ceb8bf3"></a>

### `_profil_dok.slot`

**ID:** `SYMBOL-fba1d2932ceb8bf3` · **Zdroj:** `backend/services/donation/nightscout.py:263–264`.

```python
def slot(v):
```

**Účel:** Vytvoří jediný celodenní Nightscout slot pro uloženou hodnotu.

**Vstupy:** Libovolná v; běžně ICR, ruční ISF nebo cílová mez.

**Výstup:** List s time=00:00, timeAsSeconds=0, value nebo prázdný list při None.

**Postup a větve:** Podmínka v is not None a _cislo; žádná interpolace rozvrhu.

**Vedlejší účinky:** Alokuje list/dict v paměti.

**Chyby a meze:** Nula je platná přenesená hodnota, ne missing. Celodenní slot není důkaz skutečného léčebného rozvrhu.

**Volající a souvislosti:** Vnořený helper pouze _profil_dok.

**Čas a souběh:** Použije hodnotu tohoto historického intervalu pro celý jeho exportní profil.

<a id="symbol-d4d5a23d41dc28d5"></a>

### `soubory_kategorii`

**ID:** `SYMBOL-d4d5a23d41dc28d5` · **Zdroj:** `backend/services/donation/nightscout.py:316–317`.

```python
def soubory_kategorii(kategorie: dict[str, bool]) -> list[str]:
```

**Účel:** Určí, které datové JSON soubory mají vzniknout.

**Vstupy:** Mapa kategorií a modulová SOUBORY_KATEGORII.

**Výstup:** Seznam z deseti katalogových výstupních názvů, pro které je zapnutá alespoň jedna příslušná kategorie; subject je svázán s profile a body s body.

**Postup a větve:** Zařadí soubor, pokud je truthy alespoň jedna jeho navázaná kategorie.

**Vedlejší účinky:** Žádný soubor nezapisuje.

**Chyby a meze:** Seznam neurčuje kompletní obsah ZIP. Na_nightscout ještě podmiňuje subjekt nenull hodnotou a samostatně vždy přidává deleted.json; metadata a manifest vznikají v jiné vrstvě.

**Volající a souvislosti:** na_nightscout.

**Čas a souběh:** Synchronní rozhodnutí pro snapshot kategorií tohoto balíčku.

<a id="symbol-d1b2f9300c5db70c"></a>

### `na_nightscout`

**ID:** `SYMBOL-d1b2f9300c5db70c` · **Zdroj:** `backend/services/donation/nightscout.py:320–391`.

```python
def na_nightscout(pm: PseudoModel) -> dict[str, Any]:
```

**Účel:** Sestaví všechny povolené datové objekty z pseudonymního modelu.

**Vstupy:** PseudoModel s kategoriemi, událostmi, denními daty, profily, náhrobky a nově nullable subjekt.

**Výstup:** Dict názvů JSON souborů→objekty; deleted.json vždy.

**Postup a větve:** Podle mapy výstupů skládá dosavadní entries/treatments/profile/devicestatus/alerts a wearable sekce. Subject vloží jen při povoleném souboru a nenull mapě. Body obsahuje dva seznamy weight a hba1c s pseudonymními časy, kg a percent. Deleted vždy předá UID, tabulku a nullable čas.

**Vedlejší účinky:** Nové listy/dict; žádný síťový upload, DB nebo zápis souboru.

**Chyby a meze:** Předpokládá správný model; nevolá schema validátor. Subject nefiltruje znovu, proto odpovídá za něj předchozí projekce. Počet jeho smíšeného objektu je v pomocníkovi None, nikoli automaticky jedna.

**Volající a souvislosti:** sluzba.sestav_soubory a standalone nahled.

**Čas a souběh:** Zachovává pořadí událostí/modelových listů; není algoritmus deduplikace u příjemce.

<a id="symbol-455ce9eeba2f9c6a"></a>

### `pocet_zaznamu`

**ID:** `SYMBOL-455ce9eeba2f9c6a` · **Zdroj:** `backend/services/donation/nightscout.py:394–399`.

```python
def pocet_zaznamu(obj: Any) -> Optional[int]:
```

**Účel:** Spočítá dokumenty v podporovaných exportních tvarech.

**Vstupy:** Libovolný obj: list nebo dict jehož všechny values jsou listy.

**Výstup:** Len listu, součet délek listových sekcí, jinak None; prázdný dict vrací 0.

**Postup a větve:** Dvě typové větve a all(list).

**Vedlejší účinky:** Pouze čtení kolekcí.

**Chyby a meze:** Neznámý tvar není automaticky nula; někteří volající ale None převádějí přes or 0. Nejde o počet fyzických měření nebo pokrytý čas.

**Volající a souvislosti:** popis_souboru, sestav_soubory a standalone nahled.

**Čas a souběh:** Synchronní počítání výsledných dokumentů, nikoli SQL řádků.

### Datová pole a konstanty modulu

| Vlastník | Pole | Typ nebo výchozí deklarace | Význam |
|---|---|---|---|
| `<module>` | `MMOL_NA_MGDL` | importovaný alias `MGDL_PER_MMOL` = `18.0` | Společný backendový faktor pro odvozené celé sgv; původní mmol se předává samostatně. |
| `<module>` | `APP` | `"glucobite"` | Stabilní značka glucobite pro původ výstupního dokumentu, nikoli fyzické ID zařízení. |
| `<module>` | `SOUBORY_KATEGORII` | `dict[str, tuple[str, ...]]` | Přiřazuje deset pojmenovaných JSON výstupů kategoriím, nově subject→profile a body→body. Některé výstupy patří k povinnému jádru. Deleted.json vzniká zvlášť vždy; meta/preview/manifest jinou vrstvou. |
| `<module>` | `_ENTRY` | `{"manual", "nfc_pen", "accepted_suggestion"}` | Tři známé zdroje dávky manual, nfc_pen a accepted_suggestion; ostatní klasifikace other. |
| `<module>` | `_SLUG` | `re.compile(r"[^a-z0-9_]+")` | Regex povolující ASCII a-z, 0-9 a underscore ve třídě zdroje; nenahrazuje hodnotový privacy audit. |
| `<module>` | `BOLUSCALC` | `("suggested_dose", "actual_dose", "observed_dose", "override_amount",` | Explicitní jména uložených vstupů/rozkladů bolusového návrhu předávaných do rozšíření; bez nového výpočtu dávky. |

## Modul `manifest`

[`json_bajty`](#symbol-e11d92d736be60a8) · [`sha256_hex`](#symbol-70ec617f31d59c83) · [`schema_sha256`](#symbol-bdb198e40b3aef60) · [`postav_meta`](#symbol-2c8ebc3100b15381) · [`_meta`](#symbol-7e550557635952bd) · [`popis_souboru`](#symbol-9ad98768464a4535) · [`postav_manifest`](#symbol-1547a6e447a1ac44) · [`_manifest`](#symbol-581ad2bb168e7add)

<a id="symbol-e11d92d736be60a8"></a>

### `json_bajty`

**ID:** `SYMBOL-e11d92d736be60a8` · **Zdroj:** `backend/services/donation/manifest.py:39–42`.

```python
def json_bajty(obj: Any) -> bytes:
```

**Účel:** Serializuje JSON do ustálených UTF-8 bytes.

**Vstupy:** JSON serializovatelný objekt.

**Výstup:** UTF-8 bez ASCII escaping s jedním závěrečným LF.

**Postup a větve:** json.dumps sort_keys, compact separators, ensure_ascii=False, allow_nan=False; připojí newline.

**Vedlejší účinky:** Alokuje celý text a bytes v paměti.

**Chyby a meze:** NaN/inf a nepodporované typy selžou; není automatické Decimal/dataclass/date řešení mimo přípravu mapperů.

**Volající a souvislosti:** sestav_soubory, _soubory_odvolani a nahled.

**Čas a souběh:** Stejné hodnoty dávají stejné řazení v podporovaném runtime; šifrovaný výstup sám deterministický netvrdí.

<a id="symbol-70ec617f31d59c83"></a>

### `sha256_hex`

**ID:** `SYMBOL-70ec617f31d59c83` · **Zdroj:** `backend/services/donation/manifest.py:45–46`.

```python
def sha256_hex(b: bytes) -> str:
```

**Účel:** Vypočte hex otisk přesných bytes.

**Vstupy:** Bytes b.

**Výstup:** 64 hex SHA256.

**Postup a větve:** hashlib.sha256(b).hexdigest.

**Vedlejší účinky:** Pouze paměťová hash operace.

**Chyby a meze:** Otisk není podpis odesílatele ani nezávislé potvrzení soukromí či správnosti obsahu.

**Volající a souvislosti:** Schemahash, popis souborů, preview/manifest souhrn.

**Čas a souběh:** Každá změna bytes včetně newline ovlivňuje vstup otisku.

<a id="symbol-bdb198e40b3aef60"></a>

### `schema_sha256`

**ID:** `SYMBOL-bdb198e40b3aef60` · **Zdroj:** `backend/services/donation/manifest.py:49–52`.

```python
def schema_sha256(adresar: Path=KONTRAKTY_V1) -> str:
```

**Účel:** Odvodí společný fingerprint aktuálních kontraktových schema souborů.

**Vstupy:** Path adresáře, default contracts/donation/v1.

**Výstup:** SHA256 řetězce seřazených řádků name +space+filehash+LF.

**Postup a větve:** Glob pouze *.schema.json v jedné úrovni; readbytes každého; seřadí celé řádky; SHA spojených UTF-8.

**Vedlejší účinky:** Čte veřejné kontraktové soubory na disku.

**Chyby a meze:** Neprovádí JSON Schema validaci ani nekontroluje, že adresář obsahuje očekávaný počet souborů; chybějící adresář může dát hash prázdného vstupu.

**Volající a souvislosti:** postav_manifest.

**Čas a souběh:** Fingerprint je ze souborů v okamžiku stavby; bez zamknutí souběžné změny kontraktů.

<a id="symbol-2c8ebc3100b15381"></a>

### `postav_meta`

**ID:** `SYMBOL-2c8ebc3100b15381` · **Zdroj:** `backend/services/donation/manifest.py:55–62`.

```python
def postav_meta(*, pm, model, backend_version: Optional[str], coverage: dict, contact_email: Optional[str]=None) -> dict:
```

**Účel:** Sestaví metadata jednotek, výběru a známých mezer exportu.

**Vstupy:** Keyword-only pseudonymní model, původní ExportniModel, nullable backend_version, coverage a volitelný contact_email.

**Výstup:** Meta mapa základních verzí, jednotek, důvodů a potvrzovací stopy; navíc contact.email pouze při truthy předaném kontaktu.

**Postup a větve:** Základ deleguje novému _meta; při truthy contact_email přidá mapu contact s email. Jinak klíč chybí, nepřidává se null.

**Vedlejší účinky:** Jen nový dict; nečte DB a negeneruje nový consent.

**Chyby a meze:** Sama neověří opt-in, syntaxi nebo doručitelnost adresy. Běžný _postav vybírá kontakt podle contact_opt_in; přímý helper považuje za autoritu argument. Metadata nejsou certifikát anonymity.

**Volající a souvislosti:** sestav_soubory pro meta.json.

**Čas a souběh:** Neobsahuje skutečný čas vytvoření; tz_history_known_since je již posunutá.

<a id="symbol-7e550557635952bd"></a>

### `_meta`

**ID:** `SYMBOL-7e550557635952bd` · **Zdroj:** `backend/services/donation/manifest.py:64–91`.

```python
def _meta(*, pm, model, backend_version: Optional[str], coverage: dict) -> dict:
```

**Účel:** Sestaví základní meta.json bez dobrovolného kontaktu.

**Vstupy:** Keyword-only pseudonymní model pm, původní model, nullable backend_version a mapa coverage.

**Výstup:** Nová mapa verzí, jednotek, pokrytí, kategorií, původních důvodů a potvrzovací stopy obecného darovacího souhlasu.

**Postup a větve:** Zkopíruje mapy, doplní důvody chybějícího mobile_version nebo consent_text_sha256 a vyplní pevné deklarace formátu, posunu, soft-delete pokrytí a názvů jídel.

**Vedlejší účinky:** Jen vytvoření paměťových map. Nečte DB, aktuální souhlas nebo souborový systém.

**Chyby a meze:** Nenahrazuje validaci zdravotních hodnot nebo právní posouzení potvrzovací stopy. Jednotková mapa a faktor jsou projektový kontrakt, nikoli kontrola každé datové buňky.

**Volající a souvislosti:** Nový wrapper postav_meta, který samostatně přidává truthy contact_email.

**Čas a souběh:** Bere předané hodnoty a module-level verze; metadata sama neprokazují okamžik vytvoření nebo nasazení komponenty.

<a id="symbol-9ad98768464a4535"></a>

### `popis_souboru`

**ID:** `SYMBOL-9ad98768464a4535` · **Zdroj:** `backend/services/donation/manifest.py:95–100`.

```python
def popis_souboru(soubory: dict[str, bytes], objekty: dict[str, Any]) -> list[dict]:
```

**Účel:** Vytvoří seznam cest, hashů, velikostí a počtů obsahu před manifestem.

**Vstupy:** Mapa názvů→bytes a mapa názvů→JSON objekt.

**Výstup:** Seřazený list path/sha256/bytes/records.

**Postup a větve:** Pro každé sorted souborové bytes délka/hash; records jen je-li objekt v mapě, jinak None.

**Vedlejší účinky:** Pouze čte paměť; žádný filesystem.

**Chyby a meze:** Manifest obvykle ještě ve vstupu není a nehashuje sám sebe. Preview.txt má records=None, meta může mít None kvůli netypickému tvaru.

**Volající a souvislosti:** sestav_soubory a _soubory_odvolani.

**Čas a souběh:** Hashuje přesné již vzniklé bytes, nikoli později znovu serializovaný obsah.

<a id="symbol-1547a6e447a1ac44"></a>

### `postav_manifest`

**ID:** `SYMBOL-1547a6e447a1ac44` · **Zdroj:** `backend/services/donation/manifest.py:103–118`.

```python
def postav_manifest(*, kind: str, donation_id: str, donor_id: str, package_seq: int, period: dict, kategorie: dict[str, bool], counts: dict[str, int], files: list[dict], preview_sha256: Optional[str], withdrawal_proof: str, recipients: list[dict], backend_version: Optional[str], household_id: Optional[str]=None) -> dict:
```

**Účel:** Sestaví obálku datového či odvolacího balíčku v1.

**Vstupy:** Kind, UUID, sekvence, posunuté období, kategorie, počty, soubory, preview hash, odvolací důkaz, příjemci, backend_version a nový nullable household_id.

**Výstup:** Manifest glucobite-donation základních verzí a vazeb; při truthy argumentu také household_id.

**Postup a větve:** Základ včetně schema hashe deleguje novému _manifest. Pouze při truthy household_id připojí tento klíč; jinak chybí.

**Vedlejší účinky:** Čte schema soubory přes helper; nešifruje a nepodepisuje.

**Chyby a meze:** Sama nekontroluje share_household ani skutečné rodinné členství. Neověřuje UUID, monotonicitu sekvence, předané file hash nebo právní oprávnění; schema hash není výsledek validace.

**Volající a souvislosti:** sestav_soubory pro data a _soubory_odvolani pro revocation.

**Čas a souběh:** Sekvence patří identitě; žádný skutečný timestamp vytvoření do této obálky nepřidává.

<a id="symbol-581ad2bb168e7add"></a>

### `_manifest`

**ID:** `SYMBOL-581ad2bb168e7add` · **Zdroj:** `backend/services/donation/manifest.py:121–148`.

```python
def _manifest(*, kind: str, donation_id: str, donor_id: str, package_seq: int, period: dict, kategorie: dict[str, bool], counts: dict[str, int], files: list[dict], preview_sha256: Optional[str], withdrawal_proof: str, recipients: list[dict], backend_version: Optional[str]) -> dict:
```

**Účel:** Sestaví základní manifest bez volitelného společného označení serveru.

**Vstupy:** Keyword-only druh, ID dárce a balíčku, sekvence, období, kategorie, počty, popisy souborů, důkazy, příjemci a verze.

**Výstup:** Mapa glucobite-donation s formátovým hash, předanými vazbami a deklaracemi časového posunu.

**Postup a větve:** Spočte schema_sha256 z aktuálních projektových souborů, převede sekvenci na int a sestaví řazené kategorie/počty. Gb_meal_names platí jen pro data, i když globální konstanta je True.

**Vedlejší účinky:** Vedle paměťové kompozice čte schema soubory přes schema_sha256. Nemá vlastní DB, HTTP nebo zápis souborů.

**Chyby a meze:** I/O a konverzní chyby bez vlastního catch. Samotný výstup není validací úplného balíčku; předané files/period/recipients nejsou hluboce kopírované nebo nezávisle ověřené.

**Volající a souvislosti:** Wrapper postav_manifest pro data i odvolací soubory; household_id připojuje až obalový helper.

**Čas a souběh:** Výsledek závisí také na právě čteném schema adresáři a importovaných verzích, nikoli jen na argumentech. Commit a šifrování řeší caller.

### Datová pole a konstanty modulu

| Vlastník | Pole | Typ nebo výchozí deklarace | Význam |
|---|---|---|---|
| `<module>` | `KONTRAKTY_V1` | `Path(__file__).resolve().parents[2] / "contracts" / "donation" / "v1"` | Zdrojová složka JSON schémat v1, používaná k fingerprintu souborů, nikoli runtime validaci dokumentů. |
| `<module>` | `JEDNOTKY` | `Strukturovaný katalog; celá deklarace v připnutém zdroji` | Popisky jednotek v meta.json. Samy nevalidují nebo nepřevádějí buňky; nová body struktura nese jednoznačná jména kg/percent v samostatném souboru. |

## Modul `nahled`

[`_ukazky`](#symbol-3c5cd8209bdc4ca3) · [`postav_nahled`](#symbol-24dcbb83aae0555f)

<a id="symbol-3c5cd8209bdc4ca3"></a>

### `_ukazky`

**ID:** `SYMBOL-3c5cd8209bdc4ca3` · **Zdroj:** `backend/services/donation/nahled.py:34–41`.

```python
def _ukazky(obj) -> list[tuple[str, list]]:
```

**Účel:** Vybere první dokumenty pro čitelný náhled jednotlivých JSON tvarů.

**Vstupy:** Libovolný parsovaný JSON objekt.

**Výstup:** List dvojic názvu sekce a seznamu dokumentů.

**Postup a větve:** List[:5]; dict se všemi hodnotami typu list→seřazené sekce a každá[:5]; ostatní objekt jako jeden dokument.

**Vedlejší účinky:** Vytváří výřezy/listy v paměti.

**Chyby a meze:** Limit 5 je na dokumenty, ne jejich vnořenou velikost nebo počet polí. Prázdný dict má všechny True a nulové sekce.

**Volající a souvislosti:** postav_nahled.

**Čas a souběh:** Zachovává původní pořadí dokumentů uvnitř souboru nebo sekce.

<a id="symbol-24dcbb83aae0555f"></a>

### `postav_nahled`

**ID:** `SYMBOL-24dcbb83aae0555f` · **Zdroj:** `backend/services/donation/nahled.py:44–80`.

```python
def postav_nahled(soubory: dict[str, bytes], *, counts: dict[str, int], kategorie: dict[str, bool], period_from: Optional[str], period_to: Optional[str], kind: str='data') -> str:
```

**Účel:** Vytvoří text z přesných hotových bytes vybraných JSON souborů.

**Vstupy:** Soubory bytes, předané counts, kategorie, nullable posunuté období a kind má výchozí data.

**Výstup:** UTF-8-kompatibilní str zakončený newline s počty, warningem, hashy a ukázkami.

**Postup a větve:** Vytvoří hlavičky, pevné ODSTRANENO, větu o názvech jídel i subjektových pásmech a upozornění na posun. Hashuje všechny předané byty; JSON dekóduje a vypíše podle _ukazky. Smíšený subjektový objekt se zobrazuje celý jako jeden dokument.

**Vedlejší účinky:** Drží text a parsované JSON v paměti; nevytváří ZIP ani disk.

**Chyby a meze:** Pevné tvrzení nikdy e-mail/volný text je širší než skutečný přenos názvů jídel a dobrovolného contact.email v hotovém balíčku. Nezávisle parsované byty tento kontakt mohou obsahovat. Decode/JSON/serializační chyby propagují; counts přebírá od calleru.

**Volající a souvislosti:** sestav_soubory pro přiložené preview; standalone nahled má jiný samplemodel a dočasné tajemství.

**Čas a souběh:** Preview skutečného balíčku je z jeho datových bytes; samostatný předběžný náhled není závazný hash budoucího balíčku.

### Datová pole a konstanty modulu

| Vlastník | Pole | Typ nebo výchozí deklarace | Význam |
|---|---|---|---|
| `<module>` | `POCET_UKAZEK` | `5` | Nejvýše pět položek každého vzorkovaného seznamu/sekce; nejedná se o horní počet bajtů náhledu. |
| `<module>` | `ODSTRANENO` | `Strukturovaný katalog; celá deklarace v připnutém zdroji` | Pevný seznam deklarovaných odstranění. Věta nikdy email/volný text je širší než skutečný export názvů jídel a dobrovolného contact.email; parser náhledu tento rozpor neodstraňuje. |
| `<module>` | `VETA_R1` | `Strukturovaný katalog; celá deklarace v připnutém zdroji` | Upozornění, že pseudonymizace není anonymita a posun kalendáře nezaručuje skrytí skutečného data. |

## Modul `balicek`

[`SifrovaniNedostupne`](#symbol-e07460a2943a5d26) · [`PrijemciNeplatni`](#symbol-aa54217cd144a5c5) · [`zip_deterministicky`](#symbol-003c1471a7eaa4db) · [`zasifruj`](#symbol-afabcae016e724ce) · [`sestav_balicek`](#symbol-80117f5fed123e66) · [`rozbalena_velikost`](#symbol-4a60a9e4aaa43805)

<a id="symbol-e07460a2943a5d26"></a>
### `SifrovaniNedostupne`

**ID:** `SYMBOL-e07460a2943a5d26` · **Zdroj:** `backend/services/donation/balicek.py:15` · **Konec těla:** 16

**Pravidla:** [CALC-DONATION-ARCHIVE](../../technika/darovani-dat-format.md#calc-donation-archive)

```python
class SifrovaniNedostupne(Exception):
```

**Účel:** Odlišuje nedostupný import šifrovací knihovny od neplatného seznamu příjemců.

**Vstupy a předpoklady:** Zpráva zděděného Exception; wrapper předává název typu původní importní výjimky.

**Výstup:** Vlastní typ výjimky, bez dalšího vlastního stavu.

**Postup a větve:** Prázdná podtřída Exception slouží jako rozlišovací značka.

**Vedlejší účinky:** Samotné vytvoření výjimky nešifruje ani nezapisuje.

**Chyby a meze:** Zasifruj zachytí importní chybu včetně jiných výjimek importu a přeloží ji; chyby samotného encrypt sem nepřekládá.

**Volající a návaznosti:** balicek.zasifruj ji vyhazuje; sluzba._postav ji překládá na encryption_unavailable.

**Čas a souběh:** Synchronní chybový přenos z pracovního vlákna přes await to_thread.

<a id="symbol-aa54217cd144a5c5"></a>
### `PrijemciNeplatni`

**ID:** `SYMBOL-aa54217cd144a5c5` · **Zdroj:** `backend/services/donation/balicek.py:19` · **Konec těla:** 20

**Pravidla:** [CALC-DONATION-ARCHIVE](../../technika/darovani-dat-format.md#calc-donation-archive)

```python
class PrijemciNeplatni(Exception):
```

**Účel:** Označuje chybějící nebo neparsovatelný příjemcův veřejný klíč.

**Vstupy a předpoklady:** Zpráva Exception: zadny_prijemce nebo název typu chyby parseru Recipient.

**Výstup:** Rozlišitelná výjimka pro recipients_invalid.

**Postup a větve:** Dědí z Exception bez vlastního konstruktoru nebo validace.

**Vedlejší účinky:** Neprovádí síť, disk nebo změnu konfigurace.

**Chyby a meze:** Nezachycuje obecné selhání již zahájeného pyrage.encrypt.

**Volající a návaznosti:** balicek.zasifruj; sluzba._postav; odvolat má širší obecný catch.

**Čas a souběh:** Synchronní přenos; existence tohoto typu není ověření skutečných klíčů.

<a id="symbol-003c1471a7eaa4db"></a>
### `zip_deterministicky`

**ID:** `SYMBOL-003c1471a7eaa4db` · **Zdroj:** `backend/services/donation/balicek.py:23` · **Konec těla:** 35

**Pravidla:** [CALC-DONATION-ARCHIVE](../../technika/darovani-dat-format.md#calc-donation-archive)

```python
def zip_deterministicky(soubory: dict[str, bytes]) -> bytes:
```

**Účel:** Sestaví ZIP s ustáleným pořadím a metadaty ze vstupních souborů.

**Vstupy a předpoklady:** Mapa plochý název → bytes; typy jsou anotace, nikoli úplná runtime kontrola.

**Výstup:** Celé ZIP bytes v paměti.

**Postup a větve:** Seřadí názvy; odmítne prázdno, slash, backslash a jakýkoli podřetězec dvou teček; nastaví 1980-01-01, DEFLATE, externí0644 a create_system0.

**Vedlejší účinky:** Alokuje BytesIO, komprimuje a po uzavření archivu vrátí obsah; žádný soubor na disku.

**Chyby a meze:** ValueError při nepovoleném názvu; chybný typ, paměť nebo ZIP/zlib chyba propagují. Determinismus předpokládá stejné prostředí komprese.

**Volající a návaznosti:** sestav_balicek; čtecí testy formátu a výzkumný importní kontext.

**Čas a souběh:** Synchronní CPU/paměťová operace; běžná produkční orchestrace ji posouvá do to_thread.

<a id="symbol-afabcae016e724ce"></a>
### `zasifruj`

**ID:** `SYMBOL-afabcae016e724ce` · **Zdroj:** `backend/services/donation/balicek.py:38` · **Konec těla:** 51

**Pravidla:** [CALC-DONATION-ARCHIVE](../../technika/darovani-dat-format.md#calc-donation-archive)

```python
def zasifruj(data: bytes, recipients: list[str]) -> bytes:
```

**Účel:** Předá celý ZIP knihovně pyrage pro šifrování ke všem uvedeným X25519 příjemcům.

**Vstupy a předpoklady:** Bytes a seznam textových veřejných age příjemců; nejde o tajné identity příjemců.

**Výstup:** Binární age bytes.

**Postup a větve:** Neprázdný seznam; líný import pyrage/x25519; parsování všech Recipient.from_str; pyrage.encrypt(data, rec).

**Vedlejší účinky:** V paměti vzniká šifrovaný výstup; aplikace zde nic neposílá na síť a neukládá na disk.

**Chyby a meze:** Prázdný seznam→PrijemciNeplatni; import→SifrovaniNedostupne; parser kteréhokoli klíče→PrijemciNeplatni. Vlastní encrypt chyby propagují.

**Volající a návaznosti:** sestav_balicek; _postav mapuje dva speciální typy, odvolat má obecnou chybovou větev.

**Čas a souběh:** Synchronní knihovní práce v pracovním vlákně. Výstup šifrování není označen jako deterministický ZIP ani jako podpis odesílatele.

<a id="symbol-80117f5fed123e66"></a>
### `sestav_balicek`

**ID:** `SYMBOL-80117f5fed123e66` · **Zdroj:** `backend/services/donation/balicek.py:54` · **Konec těla:** 56

**Pravidla:** [CALC-DONATION-ARCHIVE](../../technika/darovani-dat-format.md#calc-donation-archive)

```python
def sestav_balicek(soubory: dict[str, bytes], recipients: list[str]) -> bytes:
```

**Účel:** Spojí sestavení ZIP a jeho následné šifrování.

**Vstupy a předpoklady:** Mapa názvů a bytes plus seznam veřejných příjemců.

**Výstup:** Šifrované bytes určené pro .gbdonation nebo .gbrevoke.

**Postup a větve:** Nejprve zip_deterministicky(soubory), pak zasifruj(zip, recipients).

**Vedlejší účinky:** Drží celý archiv i ciphertext v paměti; sama žádný disk ani HTTP.

**Chyby a meze:** Propaguje chybu obou kroků; přípona se vybírá až ve službě, nikoli zde.

**Volající a návaznosti:** Přímo sluzba._postav pro datový balíček a sluzba.vyrob_odvolaci_balicek pro odvolací archiv. Odvolat a sender odesli_odvolani sdílený revokační helper používají nepřímo.

**Čas a souběh:** Synchronní delegace volaná přes asyncio.to_thread; zrušení čekající coroutine není cancellation této knihovní práce.

<a id="symbol-4a60a9e4aaa43805"></a>
### `rozbalena_velikost`

**ID:** `SYMBOL-4a60a9e4aaa43805` · **Zdroj:** `backend/services/donation/balicek.py:59` · **Konec těla:** 60

**Pravidla:** [CALC-DONATION-ARCHIVE](../../technika/darovani-dat-format.md#calc-donation-archive)

```python
def rozbalena_velikost(soubory: dict[str, bytes]) -> int:
```

**Účel:** Sečte délky předkompresních datových souborů pro limit balíčku.

**Vstupy a předpoklady:** Mapa názvů → bytes, již včetně manifestu a preview při běžném volání.

**Výstup:** Počet bajtů součtem len hodnot; prázdná mapa dává 0.

**Postup a větve:** Součet přes všechny hodnoty, bez čtení ZIP nebo dekomprese.

**Vedlejší účinky:** Žádná síť, disk nebo mutace vstupu.

**Chyby a meze:** Není kontrola paměťové režie, ZIP hlaviček nebo velikosti plaintext preview uloženého zvlášť; chybné hodnoty mohou vyhodit TypeError.

**Volající a návaznosti:** sluzba._postav před šifrováním a při uložení uncompressed_bytes.

**Čas a souběh:** Synchronní kontrola až po vytvoření všech souborových bytes; nepředchází alokaci modelu.

### Datová pole a konstanty modulu

| Vlastník | Pole | Typ / výchozí deklarace | Význam |
|---|---|---|---|
| `<module>` | `ZIP_CAS` | `(1980, 1, 1, 0, 0, 0)` | Pevné ZIP datum 1980-01-01 00:00:00 pro reprodukovatelnost metadat; není čas události. |

## Modul `__init__`

Lehký modul obsahuje dvě samostatné verze a žádnou vlastní funkci. Jeho aktuální podrobný kontext doplňuje [projekce údajů o dárci](../../technika/darovani-udaje-o-darci.md).

### Datová pole a konstanty modulu

| Vlastník | Pole | Aktuální hodnota | Význam |
|---|---|---|---|
| `<module>` | `FORMAT_VERSION` | `1.1.0` | Verze datového formátu se subject/body a volitelnými metadaty. Samotná konstanta nedokládá nasazení nebo úplnou kontrolu celého toku. |
| `<module>` | `EXPORTER_VERSION` | `1.0.0` | Samostatná verze implementace exporteru; nemusí se rovnat formátu nebo backendové verzi. |

## Důkazní vrstva a další ověření

Přesné source SHA a UTF-8 byte rozsahy každé definice jsou součástí pracovního manifestu; zde se neprezentují jako nový runtime důkaz. Ručně odvozené příklady nebyly vykonány. Pro propojení s produktem platí společný technický tok, pro stav sestavení a nasazení [evidence vydání](../../zmeny/vydani.md).
