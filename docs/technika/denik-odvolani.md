# Odvolání tréninku, evidované kopie a deník obnovy

[Technická příručka](README.md) · [Souhlasy](souhlasy.md) · [Vlastní data](vlastni-data.md) · [Obnova](../provoz/obnova.md) · [Koš osobních souborů](../provoz/vymaz-a-kos.md)

Odvolání souhlasu s tréninkem potřebuje víc než změnu jednoho přepínače. Systém musí vyřadit subjekt z příštích datových sad, dohledat již vytvořené evidované kopie a po obnově staré databáze nezapomenout na novější rozhodnutí. GlucoBite k tomu používá tři odlišné evidence: souhlas účtu, tabulku potlačení tréninku a souborový deník odvolání. Následující výklad popisuje skutečné funkce; neprohlašuje úplné odstranění vlivu dat ze všech dříve naučených modelů.

## Co se ukládá a kdo to používá

| Evidence | Obsah a úloha | Životní cyklus |
|---|---|---|
| UserConsent | Stav konkrétního účelu, verze a časy rozhodnutí účtu. | Běžná databázová evidence; obnova starší DB může vrátit starší stav. |
| training_suppressions | Pseudonym, důvod, příznak superseded a čas jeho nahrazení. | Aktivní potlačení je druhá brána tvorby de-id datasetu. Výslovné nové udělení jej může označit jako nahrazené. |
| dataset_artifacts | ID exportu, cesta, seznam pseudonymů, počet a deleted_at. | Umožňuje dohledat soubory obsahující odvolaný subjekt; nejde o automatický soupis všech kopií. |
| erasure_ledger.jsonl | Verze záznamu, čas, pseudonym, důvod a účel. | Soubor mimo DB, vedle adresáře uploadů. Připisuje se po commitu a po obnově se výslovně přehrává. |

[Reference potlačení](../reference/backend/training-suppression.md), [deníku a pseudonymů](../reference/backend/denik-odvolani.md) a [provozních CLI](../reference/backend/denik-a-dataset-cli.md) popisují všech 24 vlastních symbolů těchto pěti modulů.

## Pseudonym není nový účet ani anonymizační záruka

`pseudonymous_subject_id` z textu `user:{id}` vypočte HMAC-SHA256 a ponechá prvních 16 hexadecimálních znaků s předponou `gb-`. Klíč bere z DATA_ENCRYPTION_KEY, při prázdné hodnotě z JWT_SECRET_KEY; samotný helper má ještě pevný fallback. Poslední možnost v helperu není důkazem, že ji dovolí validace skutečné konfigurace celé aplikace.

Stejné ID se stejným klíčem má stejný výsledek. Změna klíče změní propojení účtů s deníkem, potlačením i starými artefakty. Datum založení není součástí HMAC; přehrávač proto porovnává datum vytvoření účtu zvlášť. Pseudonymizace ponechává podmíněnou vazbu dat a sama nedokládá anonymitu nebo vyloučení kolizí. Dokumentační kontroly používaly výhradně syntetické klíče.

## Odvolání a nové udělení

Při odvolání `model_training` služba nejprve připraví odvolaný souhlas a audit. Potom vloží nebo znovu aktivuje potlačení a zkusí odstranit evidované soubory obsahující pseudonym. Databázový commit následuje až poté; záznam do souborového deníku až po něm.

Nové výslovné udělení tréninku označí existující potlačení jako `superseded=True` a uloží čas. Nemění zpět odstraněné soubory. Spolu s udělením se commitne a pak se do deníku připíše `consent_regranted`. Chybějící nebo už nahrazené potlačení helper ponechá beze změny. Opakované odvolání naproti tomu znovu připraví audit a aktualizuje důvod; „idempotentní“ zde neznamená bez dalších auditních záznamů.

[Výmaz účtu](vlastni-data.md) používá stejnou větev potlačení a artefaktů s důvodem `account_deleted`. Osobní uploads mají vlastní koš a odlišné transakční pořadí. Zde odstraňované výzkumné soubory se do tohoto koše neposouvají.

## Jak se odstraňuje datasetová kopie

Výběr načte všechny artefakty s `deleted_at IS NULL` a potom v paměti vyhledá pseudonym v jejich seznamu. Obsahuje-li soubor více subjektů a alespoň jeden se má vyřadit, odstraňuje se celý soubor. Neprovádí se přepis jen vybraných řádků JSONu.

Úspěšné `os.remove`, již chybějící soubor nebo prázdná cesta se počítají jako splněný výmaz daného řádku. Jiná chyba souborového systému nechá `deleted_at` prázdné, aby šel pokus opakovat. Počet je počet potvrzených artefaktových řádků, nikoli počet nově smazaných souborů či bajtů. Stejná cesta ve více řádcích proto není zárukou stejného počtu různých souborů.

`purge_artifacts_for_subject` vrací pouze potvrzený počet; neúspěchy jsou v auditu a logu. `opakuj_nedokonceny_vymaz` vrací zvlášť `purged` a `failed`. Prázdný registr nebo nulové počty neprokazují neexistenci kopií mimo registr.

Souborové odstranění není součást SQL transakce. Vlastní izolované ověření potvrdilo, že po následné chybě auditu je syntetický soubor již pryč a commit neproběhl. Databázový rollback jej znovu nevytvoří. Opačná mez je při exportu: CLI nejprve zapíše JSON a teprve potom registruje artefakt a commitne; při chybě commitu může soubor zůstat mimo potvrzenou evidenci. Registr tedy potřebuje provozní kontrolu obou směrů.

## Zápis a čtení deníku

Zapisovač připraví jeden UTF-8 řádek JSON, otevře soubor v režimu append, jednou zavolá `os.write`, poté `fsync` a zavře descriptor. Režim oprávnění při vytvoření předává jako 0640; jeho skutečný účinek závisí na provozním OS a okolním nastavení. Není zde podpis záznamu ani samostatný souběhový zámek.

Chyby uvnitř souborového bloku loguje a vrací `False`. Volající zkoumaných cest tuto hodnotu nepoužívají pro vrácení již dokončené databázové operace. Konstrukce času a JSONu probíhá před chráněným blokem a nesprávný typ může vyvolat výjimku. Dále se nekontroluje počet bajtů vrácený `os.write`: simulovaný krátký zápis skončil `True`, ale čtečka jej označila jako vadný řádek. Selhání `fsync` naopak může vrátit `False`, přestože úplný řádek už v souboru existuje. Tyto skutečnosti jsou důvodem posuzovat vedle návratové hodnoty i auditní a souborovou evidenci.

Čtečka přeskočí prázdné řádky, každý neprázdný parsuje a vadné vrací čísly. Chybějící soubor dává prázdný výsledek; to samo nerozliší nepoužitý deník od ztraceného. Ověřuje parsovatelný čas, textový pseudonym a pravdivý důvod, ale nekontroluje verzi `v`, neprázdnost pseudonymu ani úplný enum důvodů a účelů. Čas bez pásma vykládá jako UTC. Události se řadí podle času a při rovnosti podle čísla řádku; pozdější čas má přednost i před fyzicky pozdějším řádkem ve sloučeném souboru.

## Přesný postup přehrání

1. Načíst a seřadit deník; vedle platných událostí zachovat seznam vadných řádků.
2. Pro každý pseudonym zvolit poslední tréninkovou událost. Smazání účtu patří do této skupiny bez ohledu na purpose. Zvlášť uchovat smazání účtu a jiná odvolání.
3. Načíst účty a jejich datum založení, odvodit pseudonymy aktuálním klíčem a načíst tabulku potlačení.
4. Připravit nová potlačení. Pozdější regrant z deníku žádné nové potlačení nepřipraví, ale **již existující potlačení nezruší**. Aktivní tombstone se také nepřidává znovu. Pozdější `superseded_at` v DB má před starším odvoláním přednost; rovnost času tuto výjimku nesplňuje.
5. Pro doložená smazání připravit blokaci pouze dnes aktivního účtu. Účet vytvořený striktně po události se přeskočí a vypíše; rovnost nebo chybějící created_at stejnou ochranu neposkytuje.
6. V režimu nanečisto vrátit plán bez zápisu. V ostrém režimu vložit plánovaná potlačení; jen je-li tento plán neprázdný, spustit opakovaný výmaz artefaktů. U plánovaných aktivních účtů nastavit neaktivitu, odpojit vyjmenované integrace, odvolat refresh tokeny a auditovat, potom commitnout.

Jiná odvolání, například integrací nebo diagnostiky, se vypíší pro ruční kontrolu. Neznámý účet zůstává v tomto seznamu jako `user_id=null`. Přítomnost smazání účtu potlačí jeho položky v seznamu jiných odvolání; pozdější regrant tréninku sám neodvolává historický důvod k blokaci obnoveného účtu.

**Dvě meze dočištění:** pokud potlačení již platí, přehrání samo nemusí zopakovat výmaz zbývajícího souboru. Pokud je obnovený účet již neaktivní, jeho odpojovací a tokenová větev se znovu neprovede. Provozní kontrola proto musí zkoumat zbývající artefakty, připojení a tokeny samostatně. `disconnect_all_integrations` navíc pokrývá svůj konkrétní seznam čtyř integrací; jeho název neprokazuje odpojení všech technických cest, viz [souhlasy](souhlasy.md).

## CLI, zálohy a interpretace výsledku

Přehrávací CLI vyžaduje k `--ostre` příznak `--zaloha`. Samotná aplikační funkce tento příznak nemá; podmínka patří pouze vstupnímu skriptu. `--zaloha` vytvoří šest pomocných tabulkových kopií a samostatně je commitne ještě před přehráním. Kopie nepokrývají celý obsah všech účtů, refresh tokeny, audit ani odstranitelné datasetové soubory.

Kombinace `--zaloha` bez `--ostre` tedy **už zapisuje tabulky**, ačkoli koncový tisk skriptu tvrdí, že se nic nezapsalo. Obvyklý kontrolní průchod bez obou příznaků je jen čtecí. Chybějící deník vrací 2; vadné řádky a ruční úkoly mohou být ve výsledku s kódem 0. Dvě zálohy spuštěné v téže sekundě mohou kolidovat na názvech tabulek. Přesný servisní postup je v [obnově](../provoz/obnova.md).

Exportní CLI standardně pouze sestaví data a vypíše počty. `--apply` zapíše JSON, registr a commit; výchozí výstup je `deid_dataset.json`. Pole `row_count` registru dostává počet subjektů. Běžné otevření režimem `w` může přepsat stávající soubor; chybějící `--apply` není důkaz, že builder vůbec nečetl citlivá data. Dokumentační ověření skutečný datasetový builder nespouštělo.

## Časová platnost a důkazy

Potlačení a registr kopií vznikly v červenci 2026. Zářijová revize přidala souborový deník, přehrání po obnově a opravu označování výmazu jen při prokázaném odstranění souboru. Současný text vychází z těchto skutečných těl funkcí, nikoli z dřívějšího slibu atomického souborového výmazu.

Konečné dokumentační ověření má **87/87 izolovaných kontrol**, včetně původních CLI funkcí `_run` a `_zaloha`. První sada 75 kontrol je uchována a nezapočtena podruhé. Skutečně se četly, připisovaly a mazaly jen čerstvé syntetické soubory uvnitř dokumentace. HMAC, čas a JSON běžely původními funkcemi; databázové operace, audit, tokeny, integrace a datasetový builder měly výslovné náhrady. Neproběhla skutečná SQL transakce, souběžné připisování, spuštění CLI main nad prostředím aplikace, obnova serveru ani kontrola reálných souhlasů.
