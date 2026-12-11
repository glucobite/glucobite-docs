# Sacharidy při záznamu léčby hypo

[Matematická příručka](README.md) · [Uživatelský zápis](../uzivatel/lecba-hypo.md) · [Korekce](korekce.md)

**ID:** `CALC-RESCUE-CARBS`. Výpočet zde určuje obsah evidovaného záznamu. Nepočítá individuálně potřebné množství sacharidů pro léčbu. Typ cukru, počet jednotek, gramy a původ gramáže jsou samostatná data.

## Přednost údajů

Serverová `_resolve_carbs` volí v tomto pořadí:

1. Přímo předané `carbs_grams`, včetně 0, zaokrouhlí na desetinu a označí **declared**.
2. Jinak použije gramáž osobní katalogové položky × počet jednotek. Ověřená gramáž dává **declared**, neověřená **catalog**.
3. Bez použitelné položky zkusí kompatibilní jednotku `kostky` nebo `lzicky`, obě s faktorem **5,0 g na jednotku**, a označí **estimated**.
4. Pokud není možný žádný přepočet, ponechá množství i jeho původ prázdné.

Označení `declared` zde vyjadřuje způsob zadání, nikoli laboratorní analýzu složení. `is_estimate` označuje jako odhad každý původ jiný než `declared`, tedy i chybějící původ. Žádný obecný zdravotnický standard nedokládá, že každá kostka či lžička obsahuje právě 5 g sacharidů; zde je to explicitně kompatibilní projektová aproximace.

Telefon u vlastní položky počítá `round(gramy_na_jednotku × počet, 1)`. Pro synchronizaci však posílá přímé `carbs_grams` pouze při původu `declared`; katalogový odhad přenáší přes `item_key` a počet, aby se na serveru nevydával za uživatelem ověřené gramy. Pro původní kompatibilní volby telefon gramy neodhadne; server dopočte až svou větev.

V současném kódu repozitáře (N5, [nevydáno](../zmeny/vydani.md#run5-nenasazeno)) může dialog kompatibilní volbu po obnově katalogu ještě před záznamem nahradit vlastní položkou ([podmínky](../technika/dialog-lecby-hypo.md#n5-obnova-katalogu)). Pravidla gramáže se tím nemění; o původu gramů rozhoduje položka vybraná v okamžiku uložení.

## Příklady a meze

| Syntetický vstup | Výsledek | Původ |
|---|---|---|
| Ověřená položka 4 g/tableta, 3 tablety | 12,0 g | `declared` |
| Neověřená položka 4 g/tableta, 3 tablety | 12,0 g | `catalog` |
| Přímo 0 g | 0,0 g | `declared` |
| Bez gramáže a bez známé jednotky | žádné číselné gramy | žádný |
| Starší `kostky`, počet 3 | 15,0 g | `estimated` |

Přímé množství má přednost před katalogovým přepočtem. Pokud klient pošle 12 g a současně počet odpovídající jiné gramáži katalogu, server zvolí 12 g; nejde o zprůměrování. Po aktualizaci katalogu mohou různé cesty vytvářet odlišné historické snímky, a proto musí report respektovat uložené gramy a jejich původ.

Dialog omezuje počet na kladnou hodnotu nejvýše 100, přímé nebo dopočtené gramy nejvýše 999. Přímé 0 je povoleno, prázdno zůstává neznámé. Serverové schéma má vlastní kontroly konečných hodnot a rozsahu; čisté násobicí helpery samy nejsou validátory všech cizích vstupů.

Časové pravidlo mobilního dialogu přiřadí hodinu dnešku, pokud neleží více než dvě minuty po aktuálních hodinách, jinak včerejšku. Server dostává okamžik převedený do UTC. Pro výklad následné reakce je tento čas podstatný; čas zápisu do databáze ho nenahrazuje.

Datové značky glukóza/sacharóza/směs/jiné samy v tomto převodu nemění počet gramů. Tvrzení o klinicky rychlejším účinku konkrétního výrobku nelze odvodit z funkce `normalize_carb_type`. Uživatelský návod proto nevydává edukační zkratku v UI za individuální léčebné doporučení.

Doklad: `backend/services/rescue_carbs.py`, `_resolve_carbs` v routeru, `RescueItem.gramsFor/sourceFor` a `SyncService._rescueCarbsPayload` ve [snímku](../zmeny/vydani.md). Syntetické příklady ověřují jednotky a původ, ne klinický výsledek léčby.

## Meze serverového přepočtu a následné úpravy

Přímé gramy server omezuje na 0–999, počet na 0–100 a katalogovou gramáž na >0 až 500 g na jednotku. Součin těchto dvou posledních hodnot nemá v routeru dodatečný limit: 500 ×100 vrací 50000 g. To přesahuje nejen limit přímého vstupu, ale i rozsah sloupce NUMERIC(5,1). Výpočet a model byly ověřeny; skutečný zápis PostgreSQL spuštěn nebyl, SQLite rozsah tohoto typu nevynucuje. Rozhraní tedy nemá ve všech cestách tutéž horní mez.

Legacy odhad používá původní argument jednotky. Katalogová položka bez gramáže s popiskem kostky sama neaktivuje odhad, pokud klient tento popisek také neposlal jako jednotku. Jednotka určená z katalogového fallbacku není pro tuto větev totéž jako vstupní jednotka.

Při PATCH spustí nový přepočet non-null počet, položka, typ cukru nebo přímé gramy. Stará přímo deklarovaná gramáž se automaticky nepřenáší: 17 g a následná úprava počtu na 3 při katalogu 4 g/kus může skončit jako 12 g z katalogu. Neúspěšný přepočet naopak staré gramy zachová. Samotná poznámka, čas či popisek je nemění. Změna položky bez nové jednotky může zachovat starý popisek. [Technická příručka](../technika/lecba-hypo-server.md) vysvětluje souvislosti a [API](../api/operace/rescue.md) přesná pole.

Příznak paired vychází pouze z vlastní CGM hodnoty <3,9 mmol/l v intervalu −3 h až +30 min, s oběma hranicemi včetně. Není ID klinicky ověřené epizody. Po posunu času události se tento příznak v routeru nepočítá znovu. Tyto informace popisují evidenci a meze algoritmu, ne potvrzený léčebný účinek.

Výpočet gramáže výzvy v kalkulačce je samostatný algoritmus: [Gramáž ve výzvě k sacharidům](vyzva-k-sacharidum.md). Výzva sama nezapisuje tento záznam skutečné léčby.


## Navazující reportové agregace

[Čtyři reportové karty rescue](../technika/report-rescue.md) zachovávají rozlišení gramů, kusů a původu. Samostatný souhrn má širší fallback než doména: při chybějících gramech násobí 5 jakékoli známé amount, kdežto doménová a párovací cesta jen známé legacy jednotky. Neznámý popisek proto může mít různé gramové údaje; souhrn jej přiznává jako odhad.

Graf zotavení kromě gramů stále vyžaduje raw kusový amount a gramový záznam bez něj vypadne. U hypo tabulky textový počet používá jednu významovou číslici a může 1,5 změnit na 2. Tyto doložené rozdíly se týkají výběru či popisku, nikoli doporučení množství. Přímka a skupinové průměry nemají optimum a neprokazují účinnost léčby.

## Odborný kontext a meze převodu

**CLAIM-RESCUE-CONTEXT-NOT-CONVERSION.** Pro odborný kontext používáme [aktualizovaný konsenzus ADA/EASD 2026](zdroje.md#source-ada-easd-2026-adults) a [ADA 2026, doporučení 6.15](zdroje.md#l4-20). Jde o kontext léčby, nikoli validaci tohoto evidenčního algoritmu. Záznam typu cukru neposuzuje vhodnost konkrétního výrobku ani individuálně potřebné množství. Převod 5 g u kompatibilních jednotek a [dvouhodinové informační okno](lecba-hypo-ukladani.md#calc-rescue-recent-notice) zůstávají vlastními pravidly aplikace. Odborné posouzení těchto pravidel není dokončené.

[Backend a mobilní převod gramáže](../reference/backend/rescue-gramaz-helpery.md),[ostatní backend helpery](../reference/backend/rescue-carbs-kontrakty.md) a [RescueItem](../reference/mobile/rescue-item.md) mají individuální zdrojové karty. Nullable vstup callera a fallback nejsou tvrzením o skutečně přijatých gramech.
