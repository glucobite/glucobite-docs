# Synchronizační API: změny, starší příjem a zpětné párování

[API](README.md) · [Mobilní synchronizace](../technika/synchronizace.md) · [Jak funguje feed změn](../technika/feed-zmen.md) · [Úplná reference 46 symbolů](../reference/backend/sync.md) · [Export kontraktů](operace/sync.md)

Synchronizace přenáší uložené záznamy mezi telefonem a serverem. Dnes je potřeba rozlišovat dvě věci: **telefon odesílá jednotlivé druhy záznamů jejich vlastními endpointy; pro příjem společné historie používá změnový feed V2**. Server zároveň zachovává starší hromadný příjem a starší časový seznam. Jejich úspěšná odpověď nemá všechny záruky současné cesty.

Kapitola popisuje kód ve [snímku V1](../zmeny/vydani.md), ověřený 7. října a po změně příjmu jídel znovu 9. října 2026. Neříká, že byla provedena nová obnova skutečného telefonu nebo nové nasazení serveru.

## Přehled čtyř operací

| Operace | Účel a oprávnění | Důležitý důsledek |
|---|---|---|
| `GET /api/v1/sync/pull/v2` | Přihlášený účet čte změny až sedmi druhů záznamů, včetně smazání. | Používá vlastní kurzor pro každý proud; limit platí pro každý zvlášť. |
| `POST /api/v1/sync/push/` | Přihlášený účet posílá starší hromadný balík jídel, glykémií a inzulinu. | Současný mobil tuto cestu běžně nepoužívá. Její validace, počty a potvrzení oprav se liší od přímých endpointů. |
| `GET /api/v1/sync/pull/` | Přihlášený účet čte starší agregovaný seznam tří hlavních domén. | `next_cursor` je vždy `null`; časové podmínky nejsou stejné ve všech doménách. |
| `POST /api/v1/sync/admin/link-doses` | Přihlášený správce zpětně páruje svoje dosud nepřiřazené dávky. | Není zde parametr pro výběr libovolného jiného uživatele. |

Identita pochází z autentizační závislosti, nikoli z těla požadavku. V tomto routeru není samostatná závislost souhlasu. To není obecné tvrzení o všech doménových endpointech nebo o právním účelu zpracování. Autentizaci a souhlasy vysvětluje [bezpečnost](../technika/bezpecnost.md).

## V2: jak začít a jak pokračovat

První požadavek neobsahuje `cursor`. Server vrátí stránku, `next_cursor` a `has_more`. Klient zpracuje všechny její proudy a až potom uloží neprůhledný řetězec `next_cursor`. Při `has_more=true` hned požádá o další stránku se získaným kurzorem. Při `false` skončí tento průchod; při příští synchronizaci použije poslední uložený kurzor pro nové změny.

`server_time` je čas vytvoření odpovědi. **Není pokračovacím bodem a nenahrazuje `next_cursor`.** Čas měření v jednotlivém řádku může být mnohem starší, protože právě přibyl opožděný offline záznam nebo byla opravena stará událost.

| Parametr | Platný vstup | Chování |
|---|---|---|
| `cursor` | Volitelný text předchozího kurzoru. | Vynechaný nebo prázdný znamená začátek všech proudů. Klient jej nemá rozebírat ani sestavovat sám. |
| `limit` | Celé číslo 1–2000, výchozí 500. | Nejvýše tolik položek **v každém** vyžádaném proudu. Sedm proudů při 500 může vrátit až 3500 řádků. |
| `streams` | Čárkou oddělené plné názvy doplňkových proudů. | Tři hlavní proudy zůstávají přítomné; neznámé názvy se ignorují. |

Povinné hlavní proudy jsou `meal_events`, `glucose_readings` a `insulin_doses`. Výslovně lze přidat `blood_pressure`, `hba1c_readings`, `weight_readings` a `rescue_events`. Mezery kolem názvu a opakovaný název nevadí. Velikost písmen se rozlišuje; `bp` a `hba1c` nejsou podporované zkratky.

Požadavek dnešního telefonu má limit 500 a všechny čtyři doplňkové názvy. Starší klient může žádat jen hlavní tři. Server v takovém případě doplňkové domény vůbec nečte a neposune jejich pozice. Po aktualizaci aplikace proto nově podporovaná doména začne od své vlastní dosavadní pozice, případně od začátku.

## V2: obsah odpovědi a smazané záznamy

Všechny proudy mají ID řádku a čas poslední změny. Přesný seznam polí je v [exportu schémat](../reference/backend/sync.md); význam jednotlivých entit doplňují jejich doménové příručky.

| Proud | Čas zdravotní události | Signál smazání | Co klient potřebuje navíc |
|---|---|---|---|
| Jídla | `timestamp` | `deleted_at` není `null` | Název, porce, jednotka, katalogová vazba a případný snímek výživy. |
| Glykémie | `timestamp` | `is_deleted=true` | Hodnota, zdroj, klíč, senzor a kalibrační metadata. Výstup neobsahuje `quality_flag`. |
| Inzulin | `timestamp` | `is_deleted=true` | Množství, typ/subtype, prostřik, klíč a vazby na jídlo/návrh. |
| Tlak | `timestamp` | `is_deleted=true` | Systola, diastola, volitelný puls, paže/poloha/poznámka a klíč. |
| HbA1c a hmotnost | `measured_at` | `is_deleted=true` | Hodnota a klíč; význam jednotky určuje konkrétní doména. |
| Léčba hypo | `timestamp` | `is_deleted=true` | Původní počet/popisek, případná gramáž a její původ, katalogový klíč, vazba na hypo a nullable idempotentní klíč. |

Smazaný řádek ve feedu je **oznámení smazání**, často nazývané tombstone. Není to pokyn zobrazit jej znovu v deníku. Bez jeho přenosu by druhý telefon ponechal svou starou místní kopii aktivní.

`carbs_grams=null` u léčby hypo znamená neznámou gramáž. Původní počet kusů nebo objem není automaticky totéž co gramy sacharidů. Současný výstup rescue již může nést `idempotency_key`; starší komentář schématu, že jej rescue nemá, je historický.

Feed je přenos **aktuálního stavu změněných řádků**, nikoli úplný audit každé mezilehlé editace. Pokud se jeden řádek několikrát změní před stažením, klient může získat až jeho poslední podobu. Historii všech akcí nelze odvodit z počtu stažených položek.

## V2: chyby a omezení

Neplatný limit odmítá HTTP validace; při přímém volání služby jej odmítne `ValueError`. Běžný nečitelný kurzor, nepodporovaná verze, čas bez pásma nebo chybná číselná hlava vedou přes `ValueError` na HTTP 400.

Současný kód ale nemá úplnou kontrolu struktury rozbaleného JSON. JSON seznam místo objektu vyvolá `AttributeError`; prázdná nebo jednopolová pozice může vyvolat `IndexError`. Tyto výjimky router na 400 nepřevádí a může vzniknout serverová chyba. Bylo to prokázáno přímým vykonáním původního dekodéru a handleru; skutečný HTTP server se v této zkoušce nespouštěl.

Kurzor není podepsaný ani svázaný s konkrétním uživatelem. Izolaci dat zajišťuje účetní filtr v každém SQL dotazu. Cizí nebo ručně pozměněný kurzor proto není oprávněním číst cizí data, může ale nesprávně posunout vlastní čtení. Telefon má uchovávat právě řetězec získaný pro svůj účet.

Databázové chyby a chyby serializace jednotlivých vrácených řádků nejsou obecně převedeny na prázdnou úspěšnou stránku. HTTP 200 tedy vzniká až po sestavení a validaci celé odpovědi. Ochranu proti pozdě dokončeným zápisům a její provozní předpoklady vysvětluje [transakční hranice feedu](../technika/feed-zmen.md).

## Starší hromadný push: vstup

Tělo má tři pole: `meal_events`, `glucose_readings` a `insulin_doses`. Všechna jsou volitelná s výchozím prázdným seznamem. Limity jsou 500, 1440 a 500 položek. Prvky jsou v této starší cestě plně validovány před spuštěním handleru. **Jediný vadný prvek může odmítnout celý požadavek HTTP 422.** To je jiný kontrakt než dnešní [příjem glykémie](glucose.md) po jednotlivých položkách.

Glykémie přebírá model `GlucoseReadingItem`: konečné číslo 0,5–40 mmol/L, čas s pásmem nejvýše 15 minut v budoucnosti vůči serveru, známý zdroj a klíč. Inzulin přebírá `InsulinDoseItem`: 0,1–300 U, známý typ, jméno, zdroj, klíč a čas nejvýše dvě minuty v budoucnosti vůči serveru. Jde o popis současných technických limitů, nikoli o doporučené dávky.

Jídlo má vlastní `SyncPushMealEvent`, který není stejný jako interaktivní `MealEventCreate`. Vyžaduje čas s pásmem, klíč 1–36 znaků, porci 0,01–2000 a jednotku 1–50 znaků. Jméno, odkaz na katalog i poznámka mohou chybět. Zdejší model nemá pravidlo „jméno nebo katalogové ID“ ani pětiminutovou budoucí a desetiletou minulou mez interaktivního formuláře. Konečnost čísel a limity volitelného snímku výživy dědí ze společného základu.

## Starší push: co se skutečně ukládá

Služba postupuje po doménách jídlo → glykémie → inzulin. Nové zápisy izoluje pomocí vnořených transakcí neboli savepointů. Konkrétní lookups a opravy již existujícího inzulinu leží i mimo tento obal; z názvu „batch“ tedy nelze odvozovat obecné zachycení každé chyby po položkách.

U jídla nejprve ověří, že katalogový odkaz patří stejnému účtu; nalezne i vlastní neaktivní (smazanou) položku a její ID zachová. Katalog se tím neobnoví. Cizí nebo neexistující ID zahodí, ale záznam může přijmout s přepsaným jménem nebo `Unknown`. Přímé vytvoření jídelní události takové ID naopak odmítá 404; rozdíl vysvětluje [reference příjmu](../reference/backend/prijem-jidel.md). Vlastní katalogové jméno má přednost před textovým přepisem; při chybějícím jménu se použije `Unknown`. Jméno, jednotku a poznámku sanitizuje. Přidá snímek výživy od klienta, případně z vlastního katalogu, a zkusí přiřadit dávku, která přišla dříve než jídlo.

Repository deduplikuje jídlo klíčem. Souhrnná služba ale rozpoznává duplicitu podle rozdílného `source` vráceného řádku. **Opakování stejného klíče se stejným zdrojem se proto může započítat jako `accepted`, přestože nový řádek nevznikl.** Může znovu spustit audit a obnovu návazností. Datovou idempotenci nelze zaměnit za přesnost počítadla.

U glykémie existující klíč pouze zvýší `duplicates`; její hodnotu, čas nebo smazání replay neopraví. Nová položka se uloží bez senzorového `quality_flag` z interního guardu. Chyba zápisu se pouze zaloguje a není uvedena v `conflicts`.

U inzulinu se pro nový řádek odvodí subtype, ověří vlastnictví návrhu a zkusí párování podle [společných pravidel](../technika/parovani-davek.md). Prostřik se nemá započítat jako podaná léčebná dávka ani zůstat navázaný k jídlu/návrhu. Při změně příznaku se připraví odpojení nebo nové párování, přepočet IOB a přestavba historie jídel.

U existujícího inzulinu tato cesta upravuje příznak prostřiku a určité vazby. Přestože sdílené vstupní schéma přijme `update_existing=true`, **zdejší `push_insulin` jím nepřepíše amount, typ ani čas**. Přímý mobilní endpoint má jiné potvrzení opravy. `updated` navíc počítá změnové větve: označení jedné dávky za prostřik a následné odpojení jej mohou zvýšit dvakrát.

Chyby nového inzulinového zápisu jsou podobně jako u glukózy jen v logu. `accepted + duplicates` tak nemusí odpovídat počtu vstupů a prázdné `conflicts` nedokazuje přijetí všeho. Konkrétní konflikt s klíčem a důvodem tato služba vrací hlavně u jídel.

## Starší push: commit a přepočty

Při alespoň jednom započteném `accepted` vznikne audit `sync.push`. Hlavní commit proběhne, pokud existuje accepted v libovolné doméně nebo `updated` u inzulinu. Čisté duplicitní glykémie či dávky bez změny vlastní commit nevyvolají. Selhání auditu nebo hlavního commitu se propouští do chyby požadavku.

Po úspěšném commitu služba:

1. Naplánuje přepočet IOB z časů nových nebo změněných dávek.
2. Zkusí opětovně napárovat uvolněné vazby a odznačené prostřiky; pokud něco změní, může provést další commit. Chybu zachytí a zkusí rollback této pozdější práce.
3. Založí či obnoví jídelní protokoly a spustí související přepočty výpočtů jídla a citlivosti.
4. Obnoví protokoly dotčené dávkami a změnou prostřiku a podle potřeby naplánuje další invalidaci.

Počáteční uložení a všechny pozdější výpočty netvoří jedinou transakci. Výpočet běžící na pozadí může doběhnout později. Podrobnosti front, chyb a časových oken má [invalidace výpočtů](../technika/prepocty-po-zmenach.md).

## Starší pull a správní párování

`GET /sync/pull/` přijímá volitelný `since` a limit 1–2000, výchozí 500. Jídla čte podle `updated_at > since`, vzestupně, a bez vyloučení smazaných. Glykémii a inzulin předá jejich historickým repository. Nejde tedy o jednotný výběr všech změn jedním společným časovým klíčem. Výstup vždy nese `next_cursor=null`. Pro úplnou obnovu a šíření smazání slouží V2.

`POST /sync/admin/link-doses` má limit 1–5000, výchozí 500. Vybere nejnovější nesmazané rapid dávky přihlášeného správce bez `meal_event_id`; pomocník sám posuzuje podmínky možného přiřazení. Po úspěšném navázání alespoň jedné dávky commitne. Vrací `examined`, `linked` a `no_match`. Pokud některý pokus skončil výjimkou, je jen zalogován; proto `linked + no_match` nemusí být `examined`. Neobsahuje obecné rozhraní pro opravování vazeb všech účtů.

## Doklady a rozsah ověření

Všech pět celých modulů má [46 významových karet](../reference/backend/sync.md). Dokumentační běh provedl 128 kontrol původních těl a modelů. Vlastní SQL výběr, klíče a filtrování běžely na vymyšlených řádcích v RAM SQLite. PostgreSQL watermark, push repository, savepointové obaly, audit, párování, plánování úloh a HTTP závislosti byly výslovné náhrady. Výsledky nedokládají integraci telefonu, souběžných PostgreSQL transakcí ani skutečné migrace.

Časová osa odlišuje zavedení sedmi proudů, přechod na transakční pozice, doplnění rescue klíče a pozdější výživový snímek. Příručka používá poslední současná těla a pole; historické popisky řazení a původních klientů nepřebírá jako dnešní stav.

Současný přímý mobilní příjem popisuje [inzulinové API](insulin.md), včetně výslovných oprav, verze jejich potvrzení a rozdílu vůči zachovanému bulk pushe.

Změnu lookupu U2-F1 následně pokrylo dalších 28 izolovaných serverových kontrol; součástí byl celý současný `push_meal_events`. Dřívější 128 kontrol zůstává dokladem svého uloženého snímku.
