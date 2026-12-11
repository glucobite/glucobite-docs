# Průchody systémem

[Technická příručka](README.md) · [Architektura](architektura.md) · [Reference](../reference/README.md)

Vlastník: správci backendu a mobilu. Vydání: [snímek V1](../zmeny/vydani.md). Stav: propojení dosud prověřených implementovaných cest; nejde o novou zkoušku celého řetězce na telefonu.

## Jídlo, návrh a skutečná dávka

Uživatel vybere jídlo a porci, telefon připraví záznam a odešle příslušný požadavek. Server odvodí výsledek ze vstupních dat a dostupných osobních parametrů; podmínky omezení nebo odmítnutí jsou součástí výsledku. Přijetí návrhu je samostatná událost. Dávka zadaná ručně nebo načtená z pera vzniká vlastní cestou a může se s jídlem/návrhem spojovat dodatečně.

Proto údaj „doporučeno“, „potvrzeno“ a „pozorovaná dávka“ není jedna zaměnitelná hodnota. [Uživatelský průchod](../uzivatel/jidlo-a-navrh.md) vysvětluje ovládání; [karta dávky](../medicina/davka.md) pořadí pravidel; [IOB](../medicina/iob.md) zbývající účinek a [NFC pera](nfc-pera.md) rozlišení dávky a prostřiku.

## Zápis na telefonu a serverový stav

Místní uložení mění lokální databázi a stav synchronizace. Síťová služba odesílá čekající operace, server uplatní autorizaci, validaci a pravidla konkrétní entity. Změnový feed vrací serverové záznamy podle vlastního pořadí změn. Pozdější editace a smazání mají vlastní synchronizační význam.

Čerstvě vykreslený lokální řádek proto nemusí dokazovat dokončený přenos. Datum události a pořadí jejího zápisu jsou dvě různé věci. [Synchronizace a konflikty](synchronizace.md) popisuje fronty a kurzory; [obnova](../provoz/obnova.md) důsledky staré zálohy pro uložené pořadí.

## Zdravotní zdroj a zobrazený souhrn

Připojení zdroje řeší přístup k účtu nebo oprávnění zařízení. Příjemce ukládá vzorky nebo denní záznamy se zdrojem a časem. Následující výběr může spojovat více měření, u jednotlivých denních metrik zvolit jiný původ a někdy čekat na úplnější den. Statistiky a report pak používají vlastní okno, filtr a minimum dat.

Úspěšné připojení není důkazem nového vzorku. Poslední přijatý řádek není vždy poslední skutečně měřený okamžik. Podrobnosti spojují [nositelnosti](wearable-zdroje.md), [zdravotní zdroje na telefonu](../uzivatel/zdravi-a-zdroje.md), [statistiky](../medicina/statistiky.md) a [čas a pokrytí](../medicina/cgm-a-cas.md).

## Sdílení reportu

Uživatel vybere rozsah a potvrdí sdílení. Server vydá odkaz s vlastní platností a omezeními. Otevření ověřuje token, jeho stav a další brány; sestavení využívá frontu a cache. Report není živou kopií právě viditelné obrazovky telefonu. Odvolání odkazu je další serverová změna.

Postup: [Report a sdílení](../uzivatel/report-a-sdileni.md). Moduly: [Reporty](reporty.md). Funkce: [Report jobs](../reference/backend/report-jobs.md). Při posuzování stejného čísla sledujte časové okno, zdroje a datum vytvoření podkladu.

## Provozní problém a dohled

Telefon hlásí heartbeat a oprávnění. Server k němu připojí časy přijatých zdrojů. Interní API ověří servisní klíč a správní účet a vrátí omezený provozní řez. Samostatný web dohledu doplní obálku, čas a příznaky kompatibility. Automatický hlídač a doručovací kanál jsou další části řetězce.

Zelená karta ani existence heartbeat nepotvrzuje slyšitelný alarm. [Pacientský dohled](../dohled/pacienti.md), [interní API](../api/dohled.md) a [reference vyhodnocení](../reference/backend/dohled-pacientu.md) ukazují, jak se ze vstupů skládá výstup a co zůstává neznámé.

## Souhlas a obnovená data

Přijetí či odvolání souhlasu mění záznamy a brány konkrétních účelů. Odpojení zdroje, potlačení tréninku a odstranění účtu mají odlišné účinky. Deník odvolání uchovává události mimo DB, aby bylo možné po obnově staré zálohy znovu respektovat pozdější rozhodnutí.

Vazby: [Souhlasové brány](souhlasy.md), [účty a souhlasy v dohledu](../dohled/ucty-a-souhlasy.md), [obnova](../provoz/obnova.md). Přehrání deníku není obecná rekonstrukce všech historických údajů ani automatické zopakování fyzického smazání účtu.
