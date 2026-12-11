# API per: záloha konfigurací a mapování podtypu

[API příručka](README.md) · [Uživatelská pera](../uzivatel/inzulin-a-pera.md) · [Mobilní obnova](../technika/pera-zaloha-a-barvy.md) · [Úplná reference 16 symbolů](../reference/backend/pera-konfigurace-a-podtypy.md)

Dvě trojice operací mají rozdílnou identitu i datový účinek. **Konfigurace** uchovává poslední nahlášený stav pera podle jeho `pen_id` pro obnovu telefonu. **Mapování podtypu** spojuje `insulin_name` s podtypem IOB. Uložení jedné tabulky automaticky nemění druhou. Žádná operace není příkazem k fyzickému podání inzulinu.

Všech šest cest používá `get_current_user` a identitu získanou společnou Bearer autentizací. ID vlastníka nelze zvolit tělem požadavku. Routery zde nemají vlastní další závislost souhlasu nebo správní role; společná autentizace a middleware zůstávají samostatnou vrstvou. Stav dostupnosti odpovídá [evidenci vydání](../zmeny/vydani.md).

## Přehled šesti operací

| Metoda a úplná cesta | Výsledek |
|---|---|
| `GET /api/v1/pens/configs` | 200, seznam vlastních nesmazaných konfigurací. |
| `PUT /api/v1/pens/configs` | 200, upsert uvedených konfigurací; chybějící pera nemaže. |
| `DELETE /api/v1/pens/configs/{pen_id}` | 204 bez těla, soft delete vlastní konfigurace. |
| `GET /api/v1/pens/subtypes` | 200, seznam vlastních názvových mapování. |
| `PUT /api/v1/pens/subtypes/{insulin_name}` | 200, jedno založené nebo upravené kanonické mapování. |
| `DELETE /api/v1/pens/subtypes/{insulin_name}` | 204 bez těla, fyzické odstranění mapování. |

Generované kontrakty jsou odděleně pro [konfigurace](operace/pen_configs.md) a [podtypy](operace/pens.md). Neplatný vstupní model dává 422. Chyby autentizace a jejich obálku řeší společná aplikace; zdejší izolované HTTP ověření používá syntetickou identitu místo skutečného tokenu.

## GET konfigurací

Čtení vybírá `user_pen_configs.user_id=current_user.id` a `is_deleted=false`, řadí podle `pen_id`. Neobsahuje stránkování ani vlastní horní limit počtu vrácených per. Prázdný seznam je platný výsledek 200, nikoli 404. Záznam odpovídá poslednímu nahlášení telefonu, ne novému měření stavu fyzické náplně.

Odpověď obsahuje níže uvedená konfigurační pole a `updated_at`. Neobsahuje interní databázové ID, ID účtu, model/modelRaw, tombstone ani historii dávek. Helper doplňuje u historicky prázdných hodnot název na prázdný text, typ na rapid, barvu na none, přepínače na false a počitadlo na 0. Čísla s null zůstávají neznámá, nejsou nahrazena 0U.

## PUT konfigurací: tělo a meze

Tělo je objekt s povinným `pens`, seznamem 0–50 položek. Vnější i jednotlivé modely se validují před vstupem endpointu. Jeden vadný řádek proto odmítne celý požadavek; tato cesta nepřijímá „dobrou část“ jako dávkový příjem inzulinu.

| Pole jedné položky | Vstup a výchozí hodnota |
|---|---|
| `pen_id` | Povinný řetězec 1–100 znaků. Bez trimu; mezery i lomítko přijme model. |
| `name` | Text do 100 znaků, výchozí prázdný. |
| `insulin_type` | Text do 20 znaků, výchozí rapid; trim a malá písmena, prázdný po trimu → rapid. Není omezen na výčet. |
| `color` | Text do 20 znaků, výchozí none; není ověřován formát barvy. Prázdný text uloží endpoint jako none. |
| `insulin_subtype` | Volitelný text do 50 znaků; trim/malá písmena, prázdný → null. Neznámý text povolen jako kopie pro obnovu. |
| `cartridge_full_u` | Null nebo konečné číslo 0–10000 U. |
| `cartridge_remaining_u` | Null nebo konečné číslo 0–10000 U; není kontrolováno, zda je nejvýše plný objem. |
| `low_threshold_u` | Null nebo konečné číslo 0–10000 U. |
| `cartridge_changed_at` | Volitelný datetime, default null; naivní čas se považuje za UTC. |
| `tracking_enabled` | Bool, default false; explicitní null není přípustný. |
| `needle_tracking_enabled` | Bool, default false. |
| `needle_injection_count` | Celé číslo 0–100000, default 0. |
| `needle_changed_at` | Volitelný datetime, default null; normalizace do UTC. |
| `needle_max_injections` | Null nebo celé číslo 1–1000. |
| `dose_step_u` | Null nebo konečné číslo >0 a ≤5 U. Schéma připustí například 0,25 U, i když současný ovladač běžně nabízí 0,5/1 U. |

Nefinitní čísla NaN a ±Infinity odmítá původní FiniteFloatModel. Tyto meze popisují software a zálohu; nejsou doporučením léčebné dávky nebo používání jehly. Pole bez výslovně uvedeného defaultu mají u nullable hodnot default null. Neznámá pole se podle současného Pydantic modelu ignorují, například `model` se nezálohuje jen proto, že jej klient pošle.

Časy s pásmem se převádějí do UTC; naivní čas dostane UTC bez změny hodin. Router neodvozuje časové pásmo uživatele a nekontroluje, zda výměna neleží v budoucnosti. Mobilní odesílatel má posílat explicitní čas UTC podle svého skutečného kontraktu.

## Zápis a opakování konfigurace

Klíč řádku je dvojice vlastník+`pen_id`. Endpoint načte vlastní existující řádky včetně smazaných. Každý uvedený řádek vytvoří nebo přepíše a nastaví `is_deleted=false`; uvedení dříve smazaného pera ho tedy obnoví.

**Uvedený řádek se chová jako úplná náhrada většiny polí, nikoli PATCH.** Když po plné konfiguraci odešlete jen její ID a nový název, přepínače se změní na false, objemy na null, počitadlo na 0 a typ na rapid. Výjimka je `dose_step_u`: nepřítomné pole zachová uložený krok kvůli starším klientům, ale explicitní null jej vymaže. Základní rozdíl platí pro přítomnost pole, ne pro to, zda má zrovna nenulovou číselnou hodnotu.

Pero, které v seznamu úplně chybí, zůstává na serveru. Prázdný seznam vrací 200 a `[]` bez commitu a nic nemaže. Opakovaný stejný PUT nevytvoří další řádek, může však změnit `updated_at`. Unikátní omezení databáze chrání vlastník+ID; router sám neobsluhuje závod dvou současných vložení tohoto klíče. PostgreSQL souběh nebyl v paměťovém ověření proveden.

Duplicitní ID v jednom seznamu nejsou odmítnuta. Obě položky míří na tentýž ORM objekt: poslední hodnoty zvítězí a odpověď může obsahovat dvakrát týž konečný stav. Po dokončení smyčky následuje commit celé sady a refresh dotčených řádků. Handler sám nespouští přepočet IOB ani nepřepisuje tabulku mapování podtypů.

Syntetický příklad úplnějšího záznamu:

```json
{
  "pens": [{
    "pen_id": "P-TEST",
    "name": "Ukázkové pero",
    "insulin_type": "rapid",
    "insulin_subtype": "fiasp",
    "color": "blue",
    "tracking_enabled": true,
    "cartridge_full_u": 300,
    "cartridge_remaining_u": 120,
    "low_threshold_u": 50,
    "needle_tracking_enabled": false,
    "needle_injection_count": 0,
    "dose_step_u": 1
  }]
}
```

## DELETE konfigurace

ID v cestě má délku 1–100 znaků. Výběr znovu omezuje vlastníka; neexistující, cizí nebo již smazaný řádek vrací 204 bez dalšího commitu. Aktivní vlastní řádek dostane tombstone a nový `updated_at`. GET jej potom nevrací, ale pozdější PUT s týmž ID jej oživí. Historické dávky a samostatné názvové mapování se nemažou.

Mobilní klient ID kóduje jako URI segment. Samotné kódování však neřeší lomítko: tělo PUT může přijmout `A/B`, ale následné `DELETE .../A%2FB` se v původním FastAPI směrování rozpadne na další segment a vrátí 404. Doloženo HTTP průchodem uvnitř procesu; síťový proxy nebyl součástí testu. Současný kontrakt tak nepokrývá beze zbytku všechny identifikátory, které vstupní model konfigurace dovoluje.

## Mapování podtypu podle názvu

GET vrací všechny řádky `insulin_pen_subtypes` vlastníka, seřazené podle `insulin_name`, bez stránkování. Každý řádek má jen `insulin_name` a `insulin_subtype`. Nejvyšší prioritu při výpočtu může mít již zachycený podtyp samotné dávky; tato mapa je další vstup výběru, nikoli důvod přepsat historický záznam.

PUT dostává název v cestě do 200 znaků a tělo s povinným `insulin_subtype`. Podtyp se ořízne a převede na malá písmena. Podporované hodnoty jsou:

| Přijatý podtyp | Uložený kanonický podtyp |
|---|---|
| novorapid, aspart | novorapid |
| humalog, lispro | humalog |
| apidra, glulisine | apidra |
| fiasp | fiasp |
| lyumjev | lyumjev |
| other | other |

Název se neořezává ani nenormalizuje; syntetický název tvořený mezerami projde. Vloží nebo změní se řádek se stejným vlastníkem a přesně stejným názvem, provede commit/refresh a vrátí 200 s kanonickou dvojicí. Opakování je stabilní z hlediska identity, ne záruka neměnného času aktualizace. Změna nezakládá časovou historii křivky, nepřepisuje podtyp u existujících dávek a přímo neplánuje přepočet celé historie.

DELETE používá stejný vlastní název a fyzicky odstraní mapování, bez tombstonu. Commitne i při nepřítomném záznamu a vrátí 204. Následný výběr pro dávku bez vlastního podtypu může použít detekci názvu a další náhradní pravidla. Konfigurace pera a dávkové řádky zůstávají.

Také tato cesta má obyčejný jeden path segment: název s lomítkem nepomůže jen kódovat jako `%2F`, izolované původní směrování vrací 404. To je rozdíl mezi HTTP cestou a samotnou délkou String modelu.

## Identita při obnově a meze důkazu

Server rozlišuje ID `P` a ` P ` jako dva klíče; mobilní `fromWire` je ořízne na stejný text. Případná kolize při obnově proto není vyřešena jen serverovou unikátností původních řetězců. Doložena je serverová schopnost uložit oba klíče a ořezávání v původním mobilním parseru; kompletní telefonní průchod s duplicitními obnovenými ID proveden nebyl.

Pro oba routery bylo provedeno 76 kontrol: původní Pydantic schémata, skutečné ORM dotazy/zápisy nad SQLite v RAM a šest původních route registrací přes FastAPI TestClient. Uživatelská závislost je syntetická. Testuje se oddělení dat účtů podle SQL, nikoli skutečné ověření JWT. Dva původní ORM modely mají ověřený kaskádový cizí klíč na syntetickou tabulku users; nejde o běh celého mazání účtu.

Tři PostgreSQL bool defaulty byly v nosiči přizpůsobeny SQLite hodnotě 0; časy uložené v SQLite nemají stejné chování pásma jako PostgreSQL. Normalizace `_as_utc` byla ověřena samostatně. Nebyl spuštěn původní startup, produkční middleware, databáze na disku, vnější síť, skutečný účet ani mobilní klient proti živému serveru.
