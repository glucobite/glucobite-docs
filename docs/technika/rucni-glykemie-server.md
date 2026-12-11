# Ruční glykémie na serveru: oprava a soft delete

[Technická příručka](README.md) · [Jednotlivé deklarace](../reference/backend/rucni-glykemie-uprava-smazani.md) · [API glykémie](../api/glucose.md)

Ruční měření se nejprve založí běžným příjmem glykémie se zdrojem `manual`. Následující dvě operace upravují tento existující záznam podle jeho stabilního `idempotency_key` v rámci přihlášeného účtu. Opětovné odeslání běžné dávky se stejným klíčem je jiný mechanismus: rozpoznává duplicitu a nenahrazuje tuto opravu. V příslušné větvi duplicitního příjmu se původní hodnota ani čas nepřepisují; může se pouze doplnit dosud chybějící příznak kvality, je-li pro příjem určen.

## Cesta požadavku

Router má prefix `/glucose` a aplikace ho připojuje pod `/api/v1`. Úplné nové cesty proto jsou:

| Operace | Cesta | Úspěšná odpověď |
|---|---|---|
| PATCH | `/api/v1/glucose/readings/manual/{klic}` | 200 a `GlucoseReadingRead` |
| DELETE | `/api/v1/glucose/readings/manual/{klic}` | 204 bez JSON těla |

Tyto cesty nemají deklarované koncové lomítko. `klic` je povinný řetězec délky 1–36; samotný parametr nevyžaduje UUID pattern. Handlery používají `current_user.id` ze závislosti přihlášení, nikoli účet z JSON. Repository omezuje vyhledání účtem i přesným klíčem a zahrnuje smazané řádky. Cizí a neznámý klíč proto služba nerozlišuje samostatnou veřejnou odpovědí.

U řádku zařazeného do běžné mobilní dávky vkládá přijatá [serializační smlouva](../reference/mobile/synchronizacni-sluzba.md#symbol-8c06ece3cb6f3133) hodnotu `localUuid` do pole `idempotency_key`. Transport následné opravy nebo smazání odvozuje komponentu cesty `manual/` ze stejného `localUuid`; server hledá klíč v rámci přihlášeného účtu. Jde o zdrojovou návaznost doloženou přijatými smlouvami a shodnými úseky jejich současných zdrojů. Nezaručuje, že konkrétní místní řádek již existuje na daném serveru a účtu nebo že byl jeho přenos dokončen. Žádný síťový požadavek zde proveden nebyl.

## Co může PATCH změnit

Tělo `ManualGlucoseUpdate` obsahuje `value` a `timestamp`. Hodnota se posílá v mmol/L; software přijímá konečná čísla od 0,5 do 40,0 včetně. Jde o vstupní validační rozsah, nikoli doporučený cíl glykémie. Čas používá typ `AwareDatetime` a existující validátor budoucího času s mezí 15 minut vůči serverovým hodinám.

Obě pole mají výchozí `None`, ale model vyžaduje alespoň jedno pole odlišné od `None`. Explicitní `value: null` odmítá before validator. Kontrola přítomnosti neposuzuje, zda se dodané číslo skutečně liší od dosavadní hodnoty. Časové `None` se službě předává jako pokyn nepřepisovat čas, pokud současně existuje platná změna hodnoty. Tato třída nemá vlastní `model_config`; opírá se o společný `FiniteFloatModel` a obvyklý životní cyklus validace polí a modelu.

Syntetické tělo `{ "value": 6.2 }` popisuje opravu samotné hodnoty. Tělo `{}` má podle modelového after pravidla chybět alespoň jedno měněné pole. `{ "value": null }` narazí na vlastní before pravidlo. Příklady nejsou odeslané požadavky a jejich stav je **NOT_EXECUTED**.

## Výběr záznamu a odpovědi

Po lookup následuje nejprve přesné porovnání `source` s řetězcem `manual`, potom teprve stav `is_deleted`. Pořadí je důležité: smazané automatické měření stále spadá do větve jiného zdroje.

| Stav služby | PATCH | DELETE |
|---|---|---|
| Klíč v účtu nenalezen | 404, `reading_not_found` | 404, `reading_not_found` |
| Zdroj není přesně `manual` | 403, `not_manual` | 403, `not_manual` |
| Ruční řádek již má tombstone | 409, `reading_deleted` | 204, `uz_smazano` se nevrací v těle |
| Provedená změna | 200, model záznamu | 204 bez těla |

Tabulka zachycuje současné stavové řetězce služby. Handler PATCH po třech známých chybách každý jiný status předává do `model_validate(r)`. DELETE po dvou známých chybách vrací 204 pro každý jiný status. Není zde univerzální kontrola neznámých stavů ani obecný catch. Chyby framework validace, závislostí nebo databáze se nemusí objevit v této tabulce.

## Zápis, audit a selhání

Úprava nejprve sestaví starou mapu hodnoty a času, přiřadí pole odlišná od `None` a sestaví novou mapu. Následuje `await audit.log` pro `glucose.manual_updated`, `await db.commit()`, `await db.refresh(r)`, strukturovaný info log a návrat `ok`. Metoda služby sama znovu nevaliduje rozsah ani přítomnost změny; přímý programový caller musí rozlišit její smlouvu od vstupního HTTP modelu.

Soft delete nepoužívá fyzický SQL DELETE. Nastaví `is_deleted=True`, předá starou mapu hodnoty/času a novou mapu tombstone auditu `glucose.manual_deleted`, commitne a zaloguje výsledek. Na rozdíl od úpravy zde není `db.refresh`. Již smazaný ruční řádek vrátí `uz_smazano` před novým auditním zápisem a vlastním commitem.

Auditní kontext obsahuje IP získanou existujícím `_client_ip` a nejvýše prvních 500 znaků user-agent. Auditní old/new mapy obsahují hodnotu a čas měření. Tato popsaná datová cesta nepředstavuje potvrzení anonymizace, doručení nebo provozního nastavení logů. V dokumentační práci nebyla otevřena žádná skutečná hlavička, auditní záznam ani zdravotní data.

Existující audit helper deleguje vytvoření a flush bez svého commitu. Ruční metody nemají vlastní obecný catch, rollback, retry ani lock. Selhání auditu či commitu se nezmění na běžný stav `nenalezeno`. Refresh nebo log mohou selhat až po commitu; neúspěšná odpověď proto sama nepotvrzuje, že se zápis neuložil. Nebyl spuštěn skutečný souběžný DB průchod a z názvu HTTP metody se nevyvozuje univerzální idempotence.

## Hranice vůči ostatní aplikaci

V přečtených nových tělech není volání dodatečného přepočtu jídel či dřívějších návrhů. Jde o pozorování tohoto omezeného zdrojového rozsahu, nikoli o přezkum všech DB hooků a návazností systému. Samotný úspěch serveru také neprokazuje, kdy změnu převezme telefon, zda se shoduje lokální revize nebo jak se obnoví selhaný přenos. Tyto části mají samostatné DAO a synchronizační smlouvy.

Výklad je statický podle deklarací; nové handlery, model, audit ani DB nebyly vykonány. Registrace trasy dokládá zdrojové připojení rozhraní, nikoli běžící server, nasazení nebo klinické schválení.
