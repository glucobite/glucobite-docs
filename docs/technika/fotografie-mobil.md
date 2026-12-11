# Fotografie v telefonu: uložení, fronty a cache

[Technická příručka](README.md) · [Návod fotografií](../uzivatel/fotografie.md) · [Serverové soubory](soubory-a-fotografie.md) · [Synchronizace](synchronizace.md) · [Reference](../reference/mobile/fotografie.md)

Fotografie katalogové předlohy a fotografie konkrétní konzumace mají vlastní identity i přenos. Obrázek viditelný v telefonu nemusí být nahraný na serveru. Obrázek historického jídla může být samostatná fotografie události, nebo současná katalogová fotografie použitá jako náhrada.

## Která služba co vlastní

| Služba | Identita | Úložiště a odpovědnost |
|---|---|---|
| FoodPhotoService | Místní meals.id. | Soubor food_photos/food_ID_čas.přípona a preference food_photo_ID; výběr, kopie, lookup a úklid místní předlohy. |
| MealCatalogPhotoSyncService | Místní meals.id, pro HTTP přeložené na serverId. | Fronta meal_catalog_photo_queue_v1 s uploads, deletes a backfill_done; upload/delete katalogu a doplnění chybějící místní fotografie. |
| MealPhotoUploadService | Místní UUID konzumace, pro HTTP její serverId. | Mapa meal_event_pending_photo_v1: UUID → cesta k souboru určenému pro událost. |
| MealEventPhotoService | Serverové ID konzumace. | Soubor meal_event_photos/event_ID.webp a preference meal_event_photo_ID; stažená cache pro historický detail. |

Adresáře leží v aplikačním documents prostoru. Vlastní služby soubory ani jejich preference aplikačně nešifrují. To je jiná vrstva než [šifrované serverové úložiště](soubory-a-fotografie.md); přístupová práva a šifrování samotného telefonu jsou věcí platformy. Tyto klíče a fronty nejsou sloupce Drift ani položky běžné DB sync_queue.

## Výběr a místní výměna

FoodDetailPage po volbě fotoaparátu či galerie volá pickAndSave. ImagePicker dostane požadavek na maximální šířku/výšku 1 280 a kvalitu 85. Samotná služba neprovádí dekódování, zmenšování nebo vlastní převod. Při zrušení výběru vrátí null a starý obrázek ponechá.

Po úspěšném výběru připraví adresář, odvodí nové jméno z místního ID, času v milisekundách a přípony vybrané cesty, smaže předchozí mapovaný soubor a potom zkopíruje nový. Teprve po kopii zapíše preferenci. UI následně registruje odesílací záměr a při stále připojené stránce aktualizuje obrázek. Ukládání obrázku není transakcí s názvem a výživou předlohy.

Smazání předchozího obrázku tedy předchází potvrzení nové kopie. Chyba copy/write může nechat staré mapování bez souboru. Chyba pluginu, preferencí nebo kopie se šíří; komentář služby o návratu null při každé chybě není přesný. Formulář výběru tuto chybu zachytává a zobrazí hlášku. False vrácené setString se však nevyhodnotí: metoda může vrátit novou cestu, zatímco pozdější lookup používá starou preferenci.

SaveDownloaded používá stejnou posloupnost s příponou webp a writeAsBytes(flush:true). Sám neověřuje velikost, neprázdnost ani dekódovatelnost bajtů. Potvrzení existence souboru proto není potvrzením platného obrázku. Čas v milisekundách omezuje opakované používání staré cesty, ale není samostatnou zárukou unikátního jména při souběhu.

Kopie nepřepisuje metadata obsahu vlastním sanitizérem a neodstraňuje dočasný originál vrácený pickerem. To se liší od pokusu o úklid fotografie v [asistentovi](asistent-data-a-odpoved.md). Server po přijetí provádí vlastní konverzi do WebP; místní kopie tím zpětně upravená není.

## Tok katalogové fotografie

```mermaid
sequenceDiagram
  participant U as Detail jídla
  participant F as Místní soubory a preference
  participant Q as Katalogová fotofronta
  participant S as Synchronizace
  participant A as Server
  U->>F: Vybrat a uložit obrázek
  F-->>U: Cesta k místnímu souboru
  U->>Q: Upload místního ID a cesty
  S->>A: Založit/aktualizovat předlohu
  S->>Q: Zpracovat čekající fotografie
  Q->>A: POST fotografie pro serverové ID
  A-->>Q: Výsledek přenosu
  Q->>F: Uložit zbylé záměry
  S->>A: Přijmout katalog
  S->>Q: Doplnit chybějící fotografii
```

Registrace uploadu nahradí cestu u stejného místního ID a zruší jeho čekající delete. Registrace delete odstraní upload a zařadí ID k odstranění serverové fotografie. Ani registrace sama síť nevolá. Chyby ukládání záměru se pouze logují; UI nemá samostatné potvrzení jeho trvalého zápisu.

ProcessPending běží po odeslání katalogových předloh, aby mohl znát jejich serverId, a před příjmem katalogu. Nejdříve zpracuje mazání. Chybějící místní předlohu vyřadí, předlohu bez serverId ponechá čekat. Při mazání nekontroluje isActive. Upload vyřadí, pokud je předloha chybějící/neaktivní nebo cesta/soubor chybí; bez serverId čeká.

Při prvním běhu bez backfill_done projde již existující místní fotografie a zařadí je k odeslání. Přeskočí neaktivní předlohy a ID s již čekajícím uploadem či smazáním. Teprve dokončený průchod nastaví backfill_done. Chyba nechá doplnění způsobilé k dalšímu pokusu. Po dokončení příznaku nejde o opakované skenování každé pozdější místní fotografie; nové obrázky musí registrovat jejich zapisující cesta.

## Připojení obrázku ke konzumaci

Po úspěšném odeslání nově vytvářené konzumace SyncService vyhledá aktuální místní fotografii její katalogové předlohy. Pokud existuje, uloží do event fronty UUID konzumace a tuto cestu. Neprochází tím zpětně všechny události stažené z jiného zařízení.

Zachycená cesta není nová kopie souboru. Obrázek se vybírá až při dokončení push konzumace, nemusí odpovídat okamžiku jejího zápisu. Pokud uživatel obrázek před přenosem vymění, původní soubor se může smazat a event fronta později požadavek vyřadí jako neproveditelný. Zápis jídla přitom zůstává.

UploadPending dohledá událost podle UUID. Chybějící či smazanou událost vyřadí, null serverId ponechá čekat a chybějící soubor vyřadí. Existující soubor pošle jako multipart file na endpoint konzumace. Smazání katalogového obrázku samo nevolá odstranění všech dřívějších serverových fotografií událostí.

## Přesné výsledky HTTP a velikost

| Operace | Dokončeno | Ukončený záměr | Další pokus |
|---|---|---|---|
| Upload katalogu i události | HTTP 200 nebo 201. | Místní velikost nad 10 MiB; DioException s 404, 413 nebo 415. | Ostatní chyby a ostatní běžně vrácené statusy, včetně 204. |
| Smazání katalogové fotografie | HTTP 200 nebo 204. | DioException s 404. | Jiné odpovědi a chyby. |
| Stažení obou druhů fotografie | HTTP 200 a neprázdné bajty. | Nevytváří samostatný trvale odmítnutý záměr. | Chyba vrací null; další pokus záleží na dalším vyvolání z pull. |

10 MiB znamená 10 × 1 024 × 1 024 bajtů; přesná hranice je pro upload přípustná. V samotných download helperech není vlastní velikostní brána nebo dekodér. Serverové limity a podporované formáty popisuje [souborové úložiště](soubory-a-fotografie.md).

Rozlišení vyhozené DioException od běžně vráceného statusu je podstatné. Změna validateStatus by mohla například z původně ukončujícího 404 udělat retry. Přechodná chyba se zde neopakuje ve smyčce okamžitě: záměr čeká na další běh. Fotofronty nemají vlastní osmipokusový limit, backoff ani stejné ovládání jako [obecná DB fronta](fronta-a-opakovani.md).

## Co znamená cache

Lookup ověřuje pouze přítomnost mapované cesty a existenci souboru. Chybějící soubor dává null, ale stará preference se neuklidí. Přímé getPhotoPath může vyhodit chybu preferencí/souborového systému; nadřazené ensureCached ji zachytí. [Výskyt jídla](vyskyt-jidla.md) při výjimce event lookup nepokračuje katalogovou náhradou tak, jako při null.

Existující soubor obě stahovací cesty považují za dostatečný. Neporovnávají čas, obsah, ETag ani novou verzi serverové fotografie. Pull volá stažení jen při neprázdném serverovém photo_path a živé entitě. Prázdné photo_path v této větvi samo neodstraňuje už existující místní cache. Katalog navíc vrací existující cestu ještě před kontrolou čekajícího smazání.

Prázdná cache se může po přihlášení znovu naplnit dostupnými serverovými obrázky. Přesný okamžik závisí na příjmu odpovídajících předloh/událostí a úspěchu jednotlivých stažení. Samotné otevření detailu výskytu nový download nespouští. Nový obrázek na jiném zařízení se proto nemusí automaticky promítnout do již existujícího místního souboru.

## Souběh, potvrzení a úklid účtu

Obě odesílací fronty pracují s kopií celého stavu načtenou na začátku. Registrace z UI a zpracování sync mohou probíhat souběžně. Starý běh při závěrečném save/remove může ztratit nový požadavek, který přibyl během HTTP. Izolované původní metody prokázaly ztrátu nové katalogové cesty i nově registrovaného UUID konzumace. Fronta není transakcí napříč preferencemi a serverem.

Vrácený počet je počet úspěšných HTTP uploadů. Chyba uložení výsledné fronty může ponechat již odeslaný obrázek k opakování. Naopak počet nula může znamenat prázdnou frontu, čekání na ID, chybu či odstranění neproveditelného záměru. Vnější SyncService označuje fotografickou doménu OK podle návratu služby; zachycený vnitřní problém nebo zbývající retry se nemusí do této doménové hlášky promítnout.

Při změně účtu/odhlášení AuthRepositoryImpl postupně volá clearAll event cache, katalogových souborů a katalogové fronty. Každé clearAll se snaží pokračovat i po chybě, nevrací potvrzení úplného úklidu. U souborových služeb jsou preference a složka dvě nezávislé fáze. Může zůstat obrázek bez mapování nebo mapování bez obrázku.

Klíč meal_event_pending_photo_v1 nemá v této úklidové cestě samostatné odstranění. Pozdější uploadPending umí vyřadit UUID chybějící v místní DB, což je jiný okamžik než odhlášení. Všechny čtyři služby postrádají vlastní generaci účtu nebo rušení rozběhlé operace. Řízený pozdní download/kopie znovu vytvořil mapování po clearAll a pozdní retry obnovil smazanou katalogovou frontu.

Jde o hranice jednotlivých služeb. Hlavní sync a autentizace mají další kontroly účtu; izolované ověření nepředstavuje skutečný přechod dvou účtů ani důkaz automatického přenosu fotografie jinému člověku. Přesto nelze samotný návrat clearAll vydávat za potvrzení, že všechny rozběhlé zápisy skončily.

## Ověření a návaznosti

Celé čtyři moduly mají 68 významových karet. Původní těla služeb prošla 160 izolovanými kontrolami s výslovnými paměťovými náhradami souborů, preferencí, pickeru, HTTP, multipartu a DAO. Nová kontrola po pauze potvrdila shodné SHA; úspěšný běh nebyl opakován jen kvůli obnovení práce.

Skutečný nativní výběr/zmenšení, dekódování, plugin preferencí, fyzické souborové operace fotografií, HTTP autentizace, Drift, telefon ani přepnutí účtu při tvorbě dokumentace neběžely. Původní testovací adaptér InMemoryMealCatalogPhotoFiles používá ve skutečné implementaci File, ale i toto IO bylo v nosiči výslovně nahrazeno pamětí. Celý výsledek není vydáván za integrační nebo klinické převzetí.

[Reference](../reference/mobile/fotografie.md) obsahuje také privátní helpery, parsery, callbacky a testovací adaptéry. Navazující UI má vlastní výklad v [detailu předlohy](detail-jidla.md), [katalogu](katalog-obrazovka.md) a [výskytu](vyskyt-jidla.md). Dostupnost určuje [matice vydání](../zmeny/vydani.md).
