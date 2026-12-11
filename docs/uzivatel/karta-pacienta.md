# Karta pacienta: laboratorní hodnoty a dokumenty

Časové pásmo telefonu se zjišťuje při startu a znovu při dovoleném návratu do popředí. Pětiminutová brzda není automatický časovač; bez nové příležitosti nebo úspěšného potvrzení nemusí být profil serveru aktuální. [Jak se pásmo přenáší a jaké má meze](../technika/casove-pasmo-telefon-profil.md). V současném kódu repozitáře aplikace na změnu pásma upozorní dialogem; [co znamená](zmena-casoveho-pasma.md).

[Rozcestník](../README.md) · [Profil a tělesná měření](profil-a-mereni.md) · [Účet a souhlasy](ucet-a-data.md)

**Menu → Karta pacienta** má záložky **Hodnoty** a **Dokumenty**. Pracuje se serverem; při zapnutém serverovém vynucování vyžaduje souhlas se zpracováním laboratorních hodnot a dokumentů, viz [souhlasy](souhlasy.md). Tyto údaje nemají stejnou místní frontu jako záznam dávky. Bez dostupného serveru se zobrazí chyba načtení a **Zkusit znovu**; prázdný seznam po chybě není potvrzením, že na účtu žádné dokumenty nejsou.

## Přečíst nejnovější HbA1c

Na začátku záložky **Hodnoty** je karta **HbA1c — nejnovější hodnota**. Porovnává laboratorní záznamy Karty pacienta s posledním místním záznamem HbA1c v Pacientském profilu. Ukazuje hodnotu, její jednotku, místní datum a zdroj. Novější místní den vyhrává; při stejném dni má přednost Karta pacienta.

Jednotka se nepřepočítává. Laboratorní výsledek proto může být například v mmol/mol, profilový v %. Souhrn mezi nimi vybírá podle data, nikoli podle velikosti čísla. Opravu proveďte v uvedené zdrojové evidenci; samotná souhrnná karta nic nemění. Laboratorní evidence a profil tím zůstávají samostatné.

Pokud oba načtené zdroje nemají bod, karta to výslovně napíše. Když profil nejde načíst, ukáže vlastní vysvětlení a případnou dostupnou laboratorní hodnotu; pomlčka v tomto stavu není potvrzením prázdného profilu. Při celkové chybě prvního serverového načtení se nejprve zobrazí chyba stránky a **Zkusit znovu**, nikoli samostatný offline profilový souhrn. Profil může obsahovat i dosud neodeslaný místní bod. [Přesný výběr a jeho meze](../technika/hba1c-souhrn.md).

## Zadat nebo opravit laboratorní hodnotu

1. V záložce **Hodnoty** zvolte **Přidat hodnotu**.
2. Vyberte marker, vyplňte číselný výsledek a jednotku přesně podle zprávy. Aplikace předvyplní jednotku a referenční rozmezí ze svého katalogu.
3. Upravte dolní a horní referenční mez podle laboratoře, pokud se liší. Změna jednotky vymaže dříve předvyplněné meze, aby se nepoužily k jiné jednotce. Samotné číslo výsledku se změnou textu jednotky nepřepočítá.
4. Vyberte datum odběru, případně poznámku, a uložte. Formulář předává datum jako 12:00 UTC daného dne; nejde o doložený skutečný čas odběru.
5. Po návratu zkontrolujte obnovený seznam. Uložení vyžaduje úspěšnou serverovou odpověď; při přerušení spojení nejprve obnovte seznam, než záznam vytvoříte znovu.

Tužka u řádku otevře úpravu. **Při úpravě zkontrolujte znovu číslo i obě meze:** současný formulář je předvyplňuje nejvýše na dvě desetinná místa a při uložení je takto odešle, i když měníte pouze poznámku. Například uložené 6,1234 se předvyplní jako 6,12. Potřebujete-li zachovat více míst, doplňte je před uložením podle původního výsledku. Marker u již založené hodnoty ve formuláři změnit nelze; ostatní pole lze opravit. **Smazat** u řádku aktuálně posílá mazání přímo, bez dalšího potvrzovacího dialogu. Stejně se chová mazání dokumentu.

Červený výsledek s varovnou ikonou znamená výhradně `hodnota < uložená dolní mez` nebo `hodnota > uložená horní mez`. Rovnost mezím není označená jako odchylka. Pokud meze chybějí, chybí také možnost tohoto porovnání. Barva sama neposuzuje diagnózu, věk, těhotenství, metodu laboratoře ani vhodnost jednotky. Výchozí meze katalogu proto nevydáváme za osobní léčebný cíl.

Tato evidence je samostatná od HbA1c a hmotnosti v pacientském profilu. Nevyvozujte, že přidání laboratorního HbA1c automaticky přepíše profil nebo všechny grafy, které čtou jinou evidenci.

## Nahrát zprávu

V záložce **Dokumenty** zvolte **Nahrát dokument**. Vyberte druh: laboratorní zpráva, propouštěcí zpráva, snímek/zobrazení nebo jiný dokument. Datum dokumentu je volitelné. **Vyfotit** otevře fotoaparát, **Z galerie** výběr obrázku. Zrušení výběru nic neodešle.

Po výběru aplikace zobrazuje nahrávání a následně obnoví seznam. Aktuální mobilní výběr používá nástroj pro obrázky s kvalitou 85 a maximální šířkou 2 200 pixelů. Přestože text obrazovky zmiňuje PDF, tato implementace neposkytuje obecný výběr souboru PDF. Server PDF přijímá, ale úspěšné nahrání PDF tímto mobilním výběrem není doložené. Pro úplnou dokumentaci zprávy proto ověřte, co váš výběr skutečně umožňuje; nepřejmenovávejte příponu obrázku na PDF.

Server dovoluje nejvýše 15 MiB a porovnává signaturu na začátku souboru, deklarovaný typ a příponu; neověřuje tím úplnou správnost celého dokumentu. Podporuje PDF, JPEG, PNG, WebP, HEIC/HEIF a TIFF. Prázdný soubor, nesoulad typu nebo nepodporovaný formát odmítne. Fotografie katalogového jídla patří do [jiné evidence](fotografie.md).

Nahrání zprávy v této cestě samo nevytvoří číselné laboratorní výsledky. Ty zadejte samostatně, pokud je chcete v záložce **Hodnoty**. Zde není doložené automatické rozpoznání a schválení obsahu lékařské zprávy.

## Otevřít, stáhnout, odstranit

**Otevřít / stáhnout** stáhne obsah a otevře systémové sdílení. Soubor je při této operaci dešifrován a v telefonu vzniká dočasná čitelná kopie. Předání další aplikaci či osobě je samostatná uživatelská akce. Smazání na serveru neodvolá již sdílenou kopii.

Server zpřístupňuje dokument jen vlastníkovi a zaznamenává čtení a změny do auditu. Na disku serveru je obsah šifrovaný; databáze uchovává metadata a odkaz. Ztráta šifrovacího klíče může zabránit obnově obsahu i při zachované databázi. Pokud server soubor nenajde, vrátí chybu; samotná karta metadat nezaručuje dostupnost obsahu.

Mazání dokumentu nejprve odstraňuje uložený soubor a potom metadata. Selhání souborové operace vrací chybu pro opakování. Při jiné chybě nebo přerušené odpovědi seznam obnovte a ověřte stav. Hodnoty a dokumenty v této části nemají uživatelské tlačítko pro obnovu ze smazaných položek.

Vlastník: zdravotní záznamy a správa dat. Ověřeno čtením `LabsPage`, `LabsRepository`, `routers/labs.py` a souvisejících modelů; průchod na telefonu ani přezkum referenčních mezí odborníkem zde neproveden. [Platnost](../zmeny/vydani.md).


Podrobnosti pro správu a vývoj: [životní cyklus výsledků a dokumentů](../technika/laboratore-a-dokumenty.md), [výchozí meze a jejich význam](../medicina/laboratorni-meze.md). Smazání laboratorní hodnoty ponechá připojené dokumenty a pouze zruší jejich odkaz na smazanou hodnotu.
