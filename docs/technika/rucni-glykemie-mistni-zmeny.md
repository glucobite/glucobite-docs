# Ruční glykémie: co mění místní DAO

[Technická příručka](README.md) · [Přesná rozhraní a 29 rolí](../reference/mobile/rucni-glykemie-dao-zmeny.md) · [Dosavadní úložiště a odmítnutí](glykemie-uloziste-a-odmitnuti.md)

Tato kapitola popisuje úzkou zdrojovou změnu z 5. listopadu 2026. DAO zpřístupňuje místní tabulku glykémií. Jeho změna sama neprokazuje doručení na server ani použití na telefonu. Při tomto posudku se neotevřela skutečná databáze a nic se neodeslalo.

## Který záznam lze místně upravit

Pomocná podmínka vyžaduje zdroj `manual`, `isCalibration=false` a `isDeleted=false`. Následné načtení přidá místní UUID a vezme nejvýše jeden výsledek. Samotná podmínka neomezuje serverové ID ani stav synchronizace. Metoda úpravy zapisuje zadanou hodnotu; tato vrstva nekontroluje její rozsah nebo klinickou vhodnost.

| Místní operace | Předchozí stav | Nový stav a změna |
| --- | --- | --- |
| Úprava hodnoty | `rejected` | `pending`, nová hodnota a místní čas |
| Úprava hodnoty | jiný stav | `pending_update`, nová hodnota a místní čas |
| Smazání | `rejected` | `synced`, `isDeleted=true` a místní čas |
| Smazání | jiný stav | `deleted`, `isDeleted=true` a místní čas |

Smazání zde znamená tombstone, tedy příznak na dosud uloženém řádku. Výsledek metod `upravitRucni` a `smazatRucni` je bool podle počtu dotčených řádků. Nenalezený upravitelný záznam vede k false. Běhové chyby se v těchto tělech nezachytávají.

## Čekající opravy a smazání

Dva samostatné gettery vybírají `manual/pending_update/isDeleted=false` nebo `manual/deleted/isDeleted=true`. Řadí pouze podle místního času změny vzestupně a mají výchozí limit 200. Shodné časy nemají další kritérium řazení. Tyto gettery nefiltrují kalibraci ani přítomnost serverového ID; nepřebírají automaticky všechny podmínky místní upravitelnosti.

## Potvrzení původního založení

`markSynced` nyní rozděluje zápis do dvou větví uvnitř transakce. U UUID se stavem mimo `pending_update/deleted` doplní serverové ID, nastaví `synced` a místní čas. U téhož UUID s některým z obou čekajících stavů doplní jen serverové ID. Tím nepřepíše čekající opravu nebo smazání do `synced`. Výsledkem je součet počtů dotčených řádků, ne důkaz přenosu. Jiné souběžné síťové operace nejsou touto místní transakcí automaticky vyřešeny.

## Jak se uzavírají čekající změny

- Potvrzení úpravy vyžaduje stejné UUID, `pending_update`, nesmazaný řádek a shodnou hodnotu s odeslanou kopií. Mění jen stav na `synced`. Neporovnává čas ani revizi; novější úprava na stejnou hodnotu není odlišena.
- Návrat na založení přepne odpovídající nesmazanou opravu z `pending_update` na `pending`. Nenuluje serverové ID a nepřepisuje čas.
- Potvrzení smazání přepne místní tombstone ze `deleted` na `synced`. Příznak smazání zůstává a řádek se fyzicky neodstraní.
- Přijetí serverového smazání používá pouze UUID a nastaví tombstone, `synced` a nový místní čas. Neobsahuje ochranu čekající opravy ani porovnání revize.
- Označení odmítnuté změny se týká jen `pending_update/deleted`; zapíše `rejected` a čas. Hodnota a příznak smazání zůstávají. Filtr neporovnává odeslanou hodnotu či revizi.

## Co tento posudek nepotvrzuje

Jde o čtení zdrojového textu a 29 neprovedených příkladů, nikoli test skutečné databáze nebo služby. Starých 55 významových záznamů se hromadně neobnovuje: dvě role mají úzký nový datovaný kontext a 27 rolí dostává první vlastní popis. Staré shodné oblasti jsou pouze hashově navázané. Samostatný transport v SyncService, dialogy, serverové odpovědi, autorizace a klinická správnost měření se zde neposuzují.

## Návaznost na přenos

Na tyto místní funkce navazuje [odesílání úprav a smazání v synchronizační službě](synchronizacni-sluzba.md#manual-glucose-transport-20261105). Odlišný výběr neodeslaných glykémií popisuje [samostatná reference](../reference/mobile/neodeslane-prenos.md#neodeslane-glykemie-delta-20261105). Jeho podmínka `serverId IS NULL` vyžaduje právě SQL `NULL`; číselná hodnota `0` ji nesplňuje. Dvě doložená místa volání `markSynced` předávají doslovné `serverId: 0`; nejde proto automaticky o kladné identifikační číslo doložené serverem.
