# API zásob: položky, odečet a doplnění

[API](../README.md) · [Uživatelský postup](../../uzivatel/zasoby.md) · [Výpočet a transakce](../../technika/zasoby.md) · [Reference funkcí](../../reference/backend/zasoby.md)

Všech šest operací používá get_current_user. Účet se určuje přihlášením, nikoli tělem požadavku. Konkrétní ID se vždy hledá společně s vlastníkem: cizí i chybějící položka vrací 404 s detail supply_not_found. Obecné chyby autentizace, limitů a infrastruktury se řídí společným API. Níže uvedené 422 vyplývá z deklarované validace; syntetický dokumentační běh vykonal modely a handlery, nikoli HTTP transport.

<a id="api-6483b0ee5b3b8a75"></a>
## GET /api/v1/supplies

**ID:** API-6483b0ee5b3b8a75. Handler list_supplies. Bez těla a bez stránkování vrací 200 a pole [SupplyResponse](../schema/SupplyResponse.md). Pořadí je kind a potom id; při současných hodnotách nejdříve insulin, potom sensor. Prázdný sklad je [].

Pokud seznam obsahuje inzulin, načte se jedním společným dotazem spotřeba a z ní stav všech inzulinových položek. U čistě senzorového seznamu druhý dotaz není. Odpověď s null ve výdrži znamená chybějící použitelnou spotřebu, nikoli nulovou zásobu. Operace nic neukládá.

<a id="api-c2cebf2911c3c76e"></a>
## POST /api/v1/supplies

**ID:** API-c2cebf2911c3c76e. Handler create_supply. Povinné JSON tělo [SupplyCreate](../schema/SupplyCreate.md); úspěch 201 a SupplyResponse, neplatný vstup 422.

    {"kind":"insulin","label":"Zásobní krátký inzulin","quantity":2,"units_per_item":300,"insulin_type":"rapid","low_threshold":14}

Příklad je syntetický. Quantity je počet skladových kusů, jednotky na kus musí odpovídat konkrétnímu výrobku. Neuvedený/null práh dostane u senzoru 2 kusy, u inzulinu 14 dní; auto_track True. Sensor ukládá insulin_type=null. Explicitní nulový práh nebo auto_track=false se zachovají.

Řádek se uloží před následným dopočtem spotřeby. Endpoint nepřijímá protokol Idempotency-Key: opakované založení vytvoří další řádek. Při neúspěšné odpovědi nejprve zkontrolujte seznam.

<a id="api-95b6c55abc8ff283"></a>
## PATCH /api/v1/supplies/{supply_id}

**ID:** API-95b6c55abc8ff283. Handler update_supply. Celočíselné path supply_id je ID vlastní zásoby; povinné JSON tělo [SupplyUpdate](../schema/SupplyUpdate.md). Úspěch 200 a SupplyResponse, vlastnictví 404, neplatný vstup 422.

    {"quantity":3.5,"label":null}

Tento příklad nastaví celkový počet na 3,5 a zruší štítek. Nejde o přírůstek. Vynechaná pole zůstanou původní. Kind není upravitelné pole; jako nadbytečný údaj se ignoruje. Prázdné {} přesto provede commit a změní updated_at.

Explicitní null pro quantity, low_threshold nebo auto_track sice přijme Pydantic model, ale databáze jej nepovoluje. Handler IntegrityError nezachytí; nejde o garantovanou validační odpověď 422. Tyto hodnoty posílejte platné nebo je vynechte. Sensor při PATCH nečistí insulin_type, přesto se výpočet řídí jeho kind.

Operace nemá účtenku ani stejný row-lock protokol jako odečet a doplnění. Změnu uloží před dopočtem odpovědi. Opakování stejné absolutní quantity opět nastaví tento počet; pokud mezitím proběhl jiný pohyb, může jej přepsat.

<a id="api-4530e717d69efbc0"></a>
## DELETE /api/v1/supplies/{supply_id}

**ID:** API-4530e717d69efbc0. Handler delete_supply. Celočíselné supply_id, bez těla. Úspěch 204 bez obsahu; vlastnictví/neexistence 404, neplatný path 422.

Smaže vlastní skladový řádek a přes FK cascade jeho účtenky. Nemění historické dávky inzulinu. Opakované smazání již neexistujícího ID vrací 404. Nejde o soft-delete ani archivaci položky.

<a id="api-d1977a15fa306d3d"></a>
## POST /api/v1/supplies/{supply_id}/consume

**ID:** API-d1977a15fa306d3d. Handler consume_supply. Celočíselné supply_id, bez těla; volitelná string hlavička Idempotency-Key. Odečte právě 1 skladový kus s dolní mezí 0. Úspěch 200 a SupplyResponse; 404 vlastnictví, 409 konflikt klíče, 422 neplatný deklarovaný vstup.

I když je quantity=0,5, výsledkem je 0; účtenka ale nese požadovaný odečet 1. Nezaznamenává se dávka inzulinu. Při platném již použitém klíči a stejné operaci se počet znovu nesnižuje.

<a id="api-b48ca93176f5f1bf"></a>
## POST /api/v1/supplies/{supply_id}/restock

**ID:** API-b48ca93176f5f1bf. Handler restock_supply. Celočíselné supply_id, volitelná Idempotency-Key a nepovinné tělo [SupplyRestock](../schema/SupplyRestock.md). Bez těla, s null nebo s {} se přidá 1. Například {"amount":2.5} přidá 2,5 kusu.

Amount musí být konečné kladné číslo nejvýše 10000; součet se ořízne na 10000. Úspěch 200 a SupplyResponse; 404 vlastnictví, 409 konflikt klíče, 422 neplatný vstup. Účtenka uchová požadované amount, i když strop skutečný přírůstek zmenšil.

## Společný protokol opakování consume/restock

1. Klient vytvoří klíč pro jeden zamýšlený pohyb a pošle jej v Idempotency-Key.
2. Server ořízne krajní mezery. Přijme 1–100 znaků; prázdný/delší klíč ignoruje. Nevrací kvůli tomu chybu a chová se jako bez ochrany.
3. Načte vlastní zásobu se zámkem FOR UPDATE, potom účtenku pro dvojici zásoba/klíč.
4. Shodná operace a amount v absolutní toleranci 1e-9 vrátí současný stav s idempotent_replay=true. Žádný další skladový pohyb neprovede.
5. Jiná operace nebo množství vrací 409 a detail idempotency_key_reused_for_different_operation.
6. Nový pohyb a účtenka se potvrdí společně. Při IntegrityError následuje rollback, nové načtení a stejné posouzení účtenky; pokud neexistuje, původní chyba se propustí.
7. Po ztrátě či chybě odpovědi klient zopakuje tutéž operaci se stejným klíčem. Nová samostatná akce má nový klíč.

Replay je aktuální řádek, který mezitím mohly změnit další operace, a nově vypočtený stav. Jeho quantity se tedy nemusí rovnat hodnotě bezprostředně po původním pohybu. Klíče nejsou globální přes celý účet. Smazáním zásoby zanikají její účtenky.

## Ověření a meze

109 kontrol původních definic ověřilo vstupy, výpočty, skutečné SQL dotazy nad syntetickou RAM SQLite, vlastnictví, ořez, účtenky a chybové větve. PostgreSQL SQL s FOR UPDATE je zkompilovaný doklad; skutečný souběžný serverový závod ani HTTP autentizace nebyly spuštěny. Následná chyba výpočtu odpovědi může nastat po commitu, což dokládá samostatný scénář. [Významy jednotlivých polí](../schema/SupplyResponse.md) rozlišují nulu a neznámou hodnotu.
