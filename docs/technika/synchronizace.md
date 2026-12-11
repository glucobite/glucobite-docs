# Synchronizace a rozdíl mezi místním a serverovým stavem

[Rozcestník](../README.md) · [Deník](../uzivatel/denik.md) · [Účet](../uzivatel/ucet-a-data.md) · [API](../api/README.md)

Mobil má místní databázi a samostatnou frontu některých operací. Zápis dávky, jídla nebo jiné události může uspět bez sítě. Serverový identifikátor, synchronizační stav, idempotentní klíč a případný záměr ruční vazby mají odlišné úlohy. „Uloženo“ v místním formuláři proto není automaticky potvrzení serveru.

## Jeden běh služby

`SyncService.sync` odmítne paralelní běh výsledkem `skipped`; při místně známém offline stavu vrátí chybu `offline` bez odesílání. Přijatý běh zachytí generaci účtu, zaznamená čas pokusu a hlídá ji mezi kroky i kolem síťových požadavků. Změna účtu běh ruší, aby opoždělé odpovědi nepatřily dalšímu uživateli.

Pořadí má zajistit, že rodičovské záznamy existují před vazbami:

1. Obnova způsobilých dříve pozastavených operací; smazání, založení a opravy katalogových jídel, fotografie katalogu.
2. Smazání a vložení/opravy událostí jídla, jejich fotografie, odeslání glykémií a inzulinu.
3. Příjem změnového kanálu V2, událostí jídel, kategorií a katalogu, oprava místních katalogových vazeb, glykémie a inzulin.
4. Odeslání záměrů ručního přiřazení dávek k jídlům.
5. Léčba hypo, tlak, HbA1c a váha, události aplikace, doplňování mezer CGM.
6. Obnova/odeslání nastavení aplikace, per a senzorových relací; pokus o doručení čekajících kontrol po jídle.

Část kroků má izolované chyby a další kroky pokračují. Jiná chyba může ukončit celý běh. Součty `pushed` a `pulled` jsou počty zpracovaných položek daných kroků, nikoli zaručený počet unikátních medicínských událostí ani úplná transakční účetní bilance.

## Význam výsledku

| Údaj | Co dokládá |
|---|---|
| `lastSyncAttempt` | Byl zahájen pokus. |
| `lastSyncTime` / uložený čas dokončení | Běh došel k uzavření, může být částečný. |
| `lastFullSyncTime` | Vyhodnocené sledované domény prošly a nebyla zjištěna chybějící podpora V2. |
| `partial` | Některá sledovaná část selhala nebo chybí vyžadovaná schopnost; část dat už mohla projít. |
| `blockedCount` | Fronta obsahuje pozastavené/trvale odmítnuté položky podle pravidel fronty. |
| `serverSupportsChangeFeedV2=false` | Starší či nekompatibilní server; plný úspěch je výslovně zadržen. |

Některé doplňkové kroky nastavení zachycují chybu jen do logu a nejsou samy přičteny ke všem doménovým chybám. Ani `fullSuccess` proto nesmí být vykládáno jako důkaz shody každého preference, každého souboru a každé externí integrace. Rozsah výsledku je dán instrumentovanými kroky služby.

## Opravy inzulinu při souběžné editaci

`InsulinDoseDao.updateDoseFields` mění množství, typ, čas a příznak prostřiku a nastaví stav čekající opravy. Potvrzení odeslání používá `markSyncedIfUnchanged`: porovná obsah se snímkem skutečně odeslaného řádku. Pokud uživatel mezitím provedl další změnu, stará odpověď nesmí tuto novou opravu označit za synchronizovanou. Stejnou zásadu používá `markRejectedIfUnchanged` pro odmítnutí.

Smazání má vlastní čekající stav a dokončení. Dávka bez známého serverového identifikátoru může vyžadovat jeho dohledání; nevyřešené smazání není úspěšné smazání jen proto, že řádek přestal být vidět v běžném místním seznamu.

## Opravy události jídla

Místní uložení porce a času proběhne v databázové transakci s obnovou příslušné fronty. Je-li událost serveru známá, vytváří se oprava, jinak zůstane čekající vytvoření s novými hodnotami. PUT odesílá uložený snímek; potvrzení porovnává nesmazaný stav, synchronizační stav, porci, jednotku a čas.

Úspěšný HTTP 200/201/204 opravě dovolí potvrzení. HTTP 400/422 ji převede do trvale odmítnuté fronty. **Větev HTTP 404 má odlišné současné chování:** odstraní položku fronty a může místní stav změnit na `synced`, přestože serverový záznam nenalezla. V tomto konkrétním stavu tedy označení neprokazuje, že opravené jídlo na serveru existuje. Jde o evidovaný rozpor, ne obecnou vlastnost všech entit.

## Ruční vazba dávka–jídlo

`ulozitZamerVazby` atomicky odstraní starší místní záměr stejné dávky, vloží nový záměr s UUID cílového jídla nebo odpárováním a upraví místní vazbu, pokud zná serverové ID. Fronta proto umí čekat i na dosud neodeslané jídlo. Pro přiřazení se musí nejprve získat serverové ID obou stran.

Odesílání používá `PATCH /api/v1/insulin/doses/{id}/link` s `meal_event_id` nebo `null`. HTTP 200/204 uzavírá konkrétní položku fronty. `uzavritZamerVazby` nejdřív odstraní právě její ID; pokud už ji mezitím nahradila nová volba a staré ID neexistuje, stará odpověď novou vazbu nepřepíše.

HTTP 400/404/422 trvale odmítá tuto vazbu. Výpadek bez kódu, 5xx, 401, 408 a 429 je přechodný a používá jiný záznam pokusu; jiné odpovědi mohou spotřebovávat omezený počet pokusů. Lokálně smazané cílové jídlo záměr také zastaví. Čekání na serverové ID samo neznamená zamítnutí. Uživatel vidí čekající přiřazení, čekající odpárování nebo odmítnutou volbu.

## Dopady a způsob kontroly

Při dokumentování změny této služby je třeba sledovat příslušnou větev, DAO, payload a serverový endpoint společně. Obecný retry wrapper nevystihuje všechny domény: inzulin, vazby, jídla, fotografie a nastavení mají různé potvrzování a různé poruchové stavy. Klíčové scénáře jsou opakovaný požadavek, ztracená odpověď po zápisu, změna lokálního řádku během odesílání, změna účtu, trvalé odmítnutí a starší server bez V2.

Tato kapitola vychází z rozboru `SyncService`, `InsulinDoseDao` a editorů Deníku ve [snímku](../zmeny/vydani.md). Neoznačuje čtení kódu za provedenou obnovu telefonu ani za kompletní integrační test všech domén. Jednotlivé datové kontrakty jsou dohledatelné v [API](../api/README.md).

## Společný příjem historie a smazání

[Feed změn](feed-zmen.md) podrobně vysvětluje sedm proudů, ukládání kurzoru, přerušení, obnovu a současné výjimky při přeskočení vadné položky. [API synchronizace](../api/sync.md) odlišuje tuto cestu od zachovaného staršího hromadného pushe a časového pullu. Dnešní mobil zapisuje přímými doménovými endpointy.

## Fronta a výslovné opakování

[Podrobný průchod](fronta-a-opakovani.md) popisuje osmipokusový práh, backoff, dvouhodinové čekání vazby, nové důvody, dohledání chybějícího ID a akci Zkusit odeslat znovu. Rozlišuje současný souhrn od úplného potvrzení všech domén a uvádí limit 2 000 řádků. [Uživatelský návod](../uzivatel/synchronizace.md) vysvětluje jednotlivé hlášky a dostupné opravné kroky.

[Rozhodování o katalogu](katalog-rozhodnuti.md) rozlišuje čekárnu obnovení od fronty rozdílů a běžné fronty úprav. Popisuje dílčí úspěch obnovení, pět porovnávaných polí a skutečný význam volby telefonu/serveru.

[Fotografické domény](fotografie-mobil.md) používají zvláštní preferenční fronty. Vrácený počet udává HTTP úspěchy uploadu; nemusí potvrdit vyčištění fronty a doménové OK samo nezaručuje přenos všech fotografií.

## Hlášky o částečném odeslání a odstranění léčby

Při neshodě katalogových polí sestaví textNeodeslanePoleKatalogu výčet klíčů a vysvětlí „V telefonu zůstává vaše hodnota.“ Známé klíče mají lidské názvy; neznámý klíč zůstává doslova. Výsledný text je důvodem ve frontě, nikoli přepsáním místního údaje.

Po odesílání a mazání dávek se samostatně čte countNeodeslatelne. Nenulový počet přidá doménu insulin_neodeslano a odkaz v textu na historii. Obnovení spojení samo neopraví již trvale odmítnutý obsah. Když se počet nepodaří načíst, metoda pouze zapíše chybu do logu; nejde o doloženou nulu.

Při konfliktu odesílání místní změny u serverem smazané léčby hypoglykémie tato konkrétní dokončovací metoda nejprve odstraní místní řádek a případnou kopii se serverovým ID. Až potom zkusí vytvořit záznam v historii NotificationCenter typu rescue_sync. Známé gramy zaokrouhlí na celé, neznámé vynechá. Nevytváří zde nové upozornění přes nativní notifikační službu. Chybu historie toleruje a smazání nevrací; chyba předchozího DAO odstranění se naopak šíří. Proto chybějící položka historie sama nepotvrzuje, že odstranění neproběhlo. Běžně přijaté smazání (tombstone) z jiného zařízení tento záznam historie nevytváří. [Výklad všech čtyř definic](../reference/mobile/sync-hlasky-a-historie.md).
