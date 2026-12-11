# Inzulinové API: příjem, opravy, smazání a vazby

[API](README.md) · [Inzulin a pera](../uzivatel/inzulin-a-pera.md) · [Deník](../uzivatel/denik.md) · [IOB](../medicina/iob.md) · [31 významových karet](../reference/backend/insulin.md) · [Export kontraktů](operace/insulin.md)

Tyto operace spravují **záznamy o inzulinu**. Nejsou rozhraním pro fyzické podání inzulinu. Správně zapsaný čas, množství, typ a prostřik určují vstupy dalších výpočtů. Uložení záznamu, potvrzení opravy a dokončení následného přepočtu jsou odlišné události.

Kapitola vychází ze současného [snímku V1](../zmeny/vydani.md) a z kontroly 7. října 2026. Všechny uvedené množstevní meze jsou pravidla softwarového vstupu, nikoli doporučené léčebné dávky.

## Osm operací

| Operace pod `/api/v1/insulin` | Význam |
|---|---|
| `POST /doses/` | Příjem až 500 nových dávek nebo explicitních oprav; vrací HTTP 201 i při dílčím odmítnutí. |
| `GET /doses/` | Časový seznam nesmazaných dávek přihlášeného účtu. |
| `PATCH /doses/{dose_id}` | Přímá částečná oprava konkrétní vlastní dávky. |
| `DELETE /doses/{dose_id}` | Označení vlastní dávky jako smazané, odpověď 204. |
| `PATCH /doses/{dose_id}/link` | Ruční přiřazení k vlastnímu jídlu nebo odpojení. |
| `GET /pizza-dotazy` | Aktuální otevřené otázky „Byla to pizza dávka?“. |
| `GET /doses/{dose_id}/pizza-label` | Uložená odpověď a případný aktuálně způsobilý dotaz. |
| `PATCH /doses/{dose_id}/pizza-label` | Uložení, změna nebo zrušení této odpovědi. |

Každá cesta používá identitu přihlášeného účtu. Hromadný POST má navíc deklarovanou podmíněnou kontrolu souhlasu `care_analytics`; její skutečné vynucování závisí na [nastavení souhlasů](../technika/souhlasy.md). Čtecí a jednotlivé mutační cesty nemají v tomto routeru tutéž zvláštní závislost. Vlastní `user_id` nelze určit tělem požadavku.

## Nová dávka a opakované odeslání

POST přijímá objekt s polem `doses` o 1–500 položkách. Vnější tvar a počet validuje HTTP vrstva. Jednotlivé položky se validují samostatně, takže například chybná druhá dávka nemusí zabránit přijetí první a třetí. Index odmítnutí odkazuje vždy do původního odeslaného seznamu.

| Pole položky | Současná smlouva |
|---|---|
| `amount` | Konečné číslo 0,1–300 U včetně. |
| `insulin_type` | `rapid`, `long`, `slow` nebo `mixed`; `slow` je podporovaná kompatibilní hodnota. |
| `insulin_name` | Neprázdný text, nejvýše 100 znaků. |
| `timestamp` | Čas s časovým pásmem; nejvýše dvě minuty v budoucnosti vůči serveru. V tomto modelu není dolní mez stáří. |
| `source` | Neprázdný text do 50 znaků; tento inzulinový model nemá stejný uzavřený seznam zdrojů jako glykémie. |
| `idempotency_key` | Text 1–36 znaků, jedinečný v rámci účtu. Stejný klíč označuje stejnou dávku i při opakování. |
| `pen_serial`, `note`, `insulin_subtype` | Volitelné údaje s mezemi 100, 1000 a 50 znaků. Subtype při novém zápisu může doplnit server podle pera a názvu. |
| `is_prime` | Příznak prostřiku, výchozí `false`. |
| `bolus_suggestion_id` | Volitelný odkaz na vlastní existující návrh; vlastnictví ověřuje služba. |
| `update_existing` | Výslovný záměr opravit klinický obsah existujícího klíče, výchozí `false`. |

Při prvním přijetí server založí dávku. Vložení provádí v savepointu a pokus o automatické párování izoluje zvlášť, aby obyčejná chyba párování nezahodila celý nový záznam. Pro rychlou dávku zkusí přiřazení k jídlu a případně k návrhu podle [pravidel párování](../technika/parovani-davek.md). Výsledek nepotvrzuje pacientovi skutečné podání; je to zpracování dodaného záznamu.

Při opakování existujícího klíče bez `update_existing` se množství, typ a čas nevracejí k údajům opakovaného skenu pera. Příznak prostřiku se ale porovnává a může změnit i při takovém replayi. Neposlaný/null návrh zachovává dosavadní vazbu; poslaný neplatný cizí návrh se vyhodnotí jako `None` a může dosavadní vazbu odstranit.

Vyhledání klíče zahrnuje i smazané dávky. Obyčejný replay je znovu nezaloží ani neoživí, přesto může u takového řádku aktualizovat prostřik či vazbu. Výslovná oprava smazané dávky je odmítnuta jako `dose_deleted`.

## Explicitní oprava dávkovým příjmem

Když položka obsahuje `update_existing=true`, současná služba u existujícího klíče přepíše `amount`, `insulin_type` a `timestamp`, pokud se liší. Samostatně řeší `is_prime` a vazbu návrhu. Tato cesta **nepřepisuje automaticky poznámku, jméno, sériové číslo nebo subtype** jen proto, že jsou poslány v témže modelu.

Oprava množství má zachovaný strop 100 U. Pokud existující dávka má 150 U, lze opravit její čas se stále stejnými 150 U. Pokus změnit její množství na jinou hodnotu nad 100 U se odmítne. Model vstupu přitom stále připouští nové dávky do 300 U; jde o rozdíl založení a editace.

Pokud klíč ještě neexistuje, položka se založí jako nová i při `update_existing=true`. Příznak není důkaz, že už na serveru příslušný řádek existoval.

| Pole odpovědi POST | Jak jej číst |
|---|---|
| `accepted_count` | Nově vytvořené dávky. |
| `duplicate_count` | Existující klíče, včetně těch, u nichž byla úspěšně provedena explicitní oprava. |
| `rejected_items` | Odmítnutí s původním indexem a důvodem; některá navíc mají strojový kód a příznak trvalosti. |
| `rejected_invalid_count` | Podmnožina odmítnutí odpovídající validačním kódům; nepřičítá se znovu k celému seznamu odmítnutí. |
| `mutation_ack_version=1` | Verze smlouvy, na kterou čeká mobilní potvrzení oprav. Samotné číslo bez kontroly odmítnutí a bilance není potvrzením každé položky. |

Nová data se auditují a hlavní commit proběhne při nových nebo změněných dávkách. Aktualizace existující dávky může mít `accepted_count=0` a `duplicate_count=1`, a přesto být skutečně uložena. Starší [hromadný sync push](sync.md) se stejným vstupním polem `update_existing` takovou opravu množství neprovádí; klient nesmí tyto dvě cesty zaměnit.

## Odmítnutí a chybové hranice

Validační chyby se vracejí jako `out_of_range`, `future_timestamp` nebo `invalid_item` a nesou `permanent`. Blízká budoucnost nad dvouminutovou přijímací mez může být přechodná; více než 24 hodin v budoucnosti vůči serverovým hodinám se v klasifikátoru považuje za trvalé odmítnutí. Při více chybách může jiná trvalá chyba rozhodnout o celé položce. Přesnou společnou klasifikaci vysvětluje [příjem glykémie](glucose.md), který používá stejný pomocný modul, ale jinou přijímací časovou mez.

`dose_deleted` a `edited_amount_exceeds_100_units` jsou starší věcná odmítnutí s indexem a textovým důvodem. Obecná zachycená chyba uložení může mít jen `reason` bez strojového kódu. Finální selhání auditu nebo hlavního commitu není dílčí odmítnutí: může zneplatnit celou odpověď.

U nových vložení se savepoint skutečně používá. **Opravy existujících řádků ale nemají vlastní savepoint kolem všech změn a navazujícího helperu.** Dokumentační zkouška vyvolala chybu při odpojování prostřiku až po změně množství a příznaku. Položka se dostala do odmítnutí, ale následující platná položka způsobila commit i těchto rozpracovaných změn. Je to doložené omezení současné implementace, nikoli slíbená atomická rollback ochrana každé opravy.

### Syntetický příklad dílčího přijetí

Při testovacím serverovém čase `2026-10-07T12:00:00Z` a dosud neexistujících klíčích lze rozdíl vidět na této vymyšlené dvojici:

```json
{
  "doses": [
    {
      "amount": 2,
      "insulin_type": "rapid",
      "insulin_name": "synthetic",
      "timestamp": "2026-10-07T12:00:00Z",
      "source": "manual",
      "idempotency_key": "i"
    },
    {
      "amount": 400,
      "insulin_type": "rapid",
      "insulin_name": "synthetic",
      "timestamp": "2026-10-07T12:00:00Z",
      "source": "manual",
      "idempotency_key": "bad"
    }
  ]
}
```

První řádek splňuje rozsah, druhý jej překračuje. Ověřený přímý handler vrací jedno přijetí, žádnou duplicitu, jedno validační odmítnutí a `mutation_ack_version=1`. Odmítnutí se týká indexu 1 a kódu `out_of_range`, s trvalostí `true`; vadných 400 U se do databáze neuloží. Jde o test datové smlouvy na umělých údajích.

## Jak telefon pozná dokončenou opravu

Mobil odesílá čekající nové záznamy i opravy týmž přímým POST. Pro opravu použije stejný klíč a `update_existing=true`. Před odesláním si uchová snímek řádku a generaci účtu. Odpověď jinému již přepnutému účtu ignoruje.

Ověří, že všechny vrácené indexy jsou v rozsahu a že součet přijetí, duplicit a **unikátních odmítnutých indexů** odpovídá počtu odeslaných položek. Při nesouladu ponechá vše čekající. Opravu nepotvrdí bez očekávané verze potvrzení. Potvrzení dále porovnává se snímkem pomocí `markSyncedIfUnchanged`: nová editace provedená během síťového požadavku zůstane čekající.

Přechodné odmítnutí ponechá ve frontě. Trvalé odmítnutí označí a přestane je opakovat, ale hlásí je ve stavu synchronizace. `dose_deleted` zpracuje jako informaci, že server už řádek smazal. Čekající nebo odmítnutá dávka se proto nemá vykládat jako potvrzená shoda obou zařízení; místní historie a místní IOB mohou dočasně obsahovat jiný stav než server.

## Přímý PATCH a DELETE

PATCH přijímá pouze `amount`, `timestamp`, `insulin_subtype`, `insulin_type` a `is_prime`. Neposlané pole i explicitní `null` znamená ponechat původní hodnotu. Prázdný objekt tedy neopraví žádné pole, ale současný handler přesto provede commit a navazující invalidaci.

Množství má ve schématu PATCH rozsah `>0` až 100 U. Databázové omezení začíná na 0,1 U. Hodnota 0,05 tedy projde schématem a selže až při commitu databázového omezení. Tuto odchylku ověřil původní handler nad RAM modelem se stejnou mezí; příručka ji neskrývá pod obecným tvrzením „PATCH validuje správný rozsah“.

Obecný PATCH a DELETE hledají účet a ID, ale nevylučují už smazaný řádek. PATCH tak může změnit jeho pole bez obnovení `is_deleted`. Opakované DELETE znovu nastaví smazání a commitne. Cizí nebo neexistující ID vrací 404. Serverové smazání je měkké: záznam zůstává pro změnový feed, v běžném GET seznamu už není.

Při změně se zachytí starý čas. Přepočet pak zahrnuje staré i nové časové umístění dávky; jinak by staré působení mohlo zůstat v IOB historii. Změna prostřiku navíc odpojuje jídlo/návrh a zkouší nové přiřazení po odznačení. Pravidla spotřeby zásob jsou samostatná a s vyloučením prostřiku z IOB se nemají zaměnit.

Nové dávky mají plánování IOB chráněné vlastním catch. Závěrečné `create_task` při opravách a některých routerových mutacích takový obal nemá. **Samotná chyba naplánování může ukončit požadavek chybou až po úspěšném commitu.** Prokázáno řízeným selháním plánovače u opravy 2 → 8 U a u PATCH. Chyba běhu uvnitř již vytvořené úlohy je jiná situace, kterou řeší vlastní wrapper. Síťová/serverová chyba proto sama neprokazuje, že se dávka neuložila.

## Ruční přiřazení dávky k jídlu

`PATCH /doses/{dose_id}/link` přijímá `meal_event_id`. Číslo znamená přiřadit; `null` i prázdné tělo znamenají odpojit. Dávka i případné cílové jídlo musí být vlastní a nesmazané. Chybějící dávka dává `Dose not found`, nedostupné jídlo `meal_event_not_found`, obojí 404.

Společný helper nastaví FK a v okamžiku přiřazení uloží snímek určitelných katalogových sacharidů. Odpojení vyčistí vazbu i snímek. Nemění množství a čas inzulinu. Při skutečné změně vazby se obnovují příslušné jídelní výpočty a protokoly obou jídel, ale samotný součet IOB se kvůli vazbě znovu nepočítá.

Tento endpoint nemá stejná ochranná pravidla jako automatické párování: nekontroluje okno ±30 minut, typ `rapid` ani příznak prostřiku. Na původním handleru a helperu bylo možné přiřadit i dávku označenou jako prostřik. Jde o aktuální omezení serverové mutace. Vyloučení prostřiku z konkrétních výpočtů mají nadále zajistit jejich vlastní filtry; samotná existence vazby není důkaz léčebně způsobilé dávky.

## Historický seznam a dohledání smazání

GET má volitelný `since`, výchozí limit 500 a maximum 1440. Vybírá nesmazané dávky účtu s klinickým časem striktně větším než `since`, vzestupně. Prostřiky z tohoto seznamu nevylučuje. Vrací `next_cursor=null`; k úplnému přenosu oprav a smazání patří [V2 feed](sync.md).

Samotné pokračování posledním časem může přeskočit zbývající řádky se stejným timestampem. Mobilní dohledání ID pro smazání proto používá překryv: od nejstaršího hledaného místního času jde osm dní zpět, čte stránky po 1440 a pokračuje od nejvyššího vráceného času minus jedna mikrosekunda. Při stagnaci nebo po 50 stránkách označí neúplné dohledání. Neúplný výběr se nesmí zaměnit za důkaz, že dávka na serveru neexistuje.

Se známým serverovým ID telefon posílá DELETE; 200/204 i 404 znamenají dokončení místního smazání. Výpadek sítě nebo 5xx ponechá čekání. Pokud serverové ID nebylo nalezeno v úplném dočteném okně, není aktivní řádek v tomto okně k odstranění. Jestliže okno úplně projít nešlo, klient stav označí jako nedohledatelné smazání a dál jej zviditelňuje v diagnostice.

## Otázka „Byla to pizza dávka?“

Tyto tři operace doplňují vysvětlení **již zapsané** dávky. Odpověď `ano` ji označí jako druhou dávku k jídlu, `ne` ji vyřadí z dávkového výběru druhých pizza dávek a `null` odpověď odstraní. Samotná odpověď nemění množství inzulinu, IOB ani TDD. Není to příkaz k podání další dávky.

Server hledá nejvýše 20 nejnovějších neoznačených, nesmazaných rychlých dávek bez prostřiku z posledních šesti hodin. Pro každou hledá vlastní nesmazané jídlo 30 minut až šest hodin před dávkou, od nejnovějšího. Uvažovaná dávka nesmí být přiřazená k jinému jídlu. Sestaví související rychlé dávky v okně od 30 minut před jídlem do šesti hodin po něm a posoudí, zda už existovala první dávka.

První je nejdřívější způsobilý bolus v tomto okně, i kdyby přišel pozdě. Kandidát druhé dávky musí být jiná způsobilá dávka více než 30 minut po jídle. Odpověď `ne` druhé dávky vylučuje. Dotaz se zobrazuje jen bez dosavadní odpovědi a do šesti hodin od jídla. Při sestavení akcí se minutový odstup zaokrouhluje na celé minuty; například 30,4 minuty může po zaokrouhlení stále nevyhovět podmínce `>30`. Tato přesná hranice byla ověřena.

PATCH odpovědi vyžaduje klíč `pizza_label`; prázdné tělo ji potichu nevymaže. Oba detailové endpointy vyžadují vlastní nesmazanou dávku. Samotný zápis štítku nekontroluje rapid/ne-prime, přestože běžné mobilní UI nabízí volbu jen rychlé dávce bez prostřiku. Při změně odpovědi se obnoví příslušné jídelní protokoly; opakování stejné hodnoty je commitnuté, ale novou přestavbu nevyvolá.

Čtení běžné dávky ani obecný V2 feed hodnotu `pizza_label` ve svém Read modelu nevrací. Detail ji načítá samostatně. [Uživatelský návod](../uzivatel/pizza-oznaceni.md) vysvětluje tři volby, jejich okamžité uložení i stav bez sítě. Tato klasifikace také není totožná s nezměněnou pomocnou detekcí rušivé dávky z CGM křivky; jednotlivé výpočetní cesty mají vlastní výběr.

## Rozsah důkazu

Čtyři celé moduly mají [31 významových karet](../reference/backend/insulin.md). Dokumentační sada provedla 105 kontrol původních těl, SQL, savepointů a schémat na syntetických modelech v RAM SQLite. Vybrané skutečné linkovací a pizza helpery se rovněž vykonaly. Audit, automatické párování, konfigurace per, přestavby a plánování úloh byly explicitní náhrady. Mobilní push/delete cykly, klient odpovědí a celé příslušné UI byly přečteny, ale tato sada nevykonala telefonní ani HTTP autentizační test.
