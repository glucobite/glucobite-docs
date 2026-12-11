# Sestavení a import českého výběru BLS

[Provoz](README.md) · [Význam dat BLS](../technika/bls-katalog.md) · [Reference](../reference/backend/bls-katalog.md)

Vlastník: správce katalogu / backend. Platnost podle [matice vydání](../zmeny/vydani.md). Příkazy níže popisují nástroje aplikace; při tvorbě dokumentace nebyl proveden skutečný databázový import. Izolované ověření má 107 kontrol včetně chyb a opakování.

## Dvě oddělené operace

Sestavení výběru zapíše JSON na disk. Import z tohoto JSON vytvoří nebo aktualizuje řádky public_foods. Žádný z kroků sám nezajistí nasazení druhého, automatickou aktualizaci procesové cache ani aktualizaci již uložených osobních jídel.

Pro sestavení je potřebný originální XLSX BLS, český výběr a knihovna openpyxl v prostředí Pythonu. Pro skutečný import je potřebné backendové prostředí s SQLAlchemy a vlastní databázovou konfigurací. Importer nemá přihlášení uživatele nebo HTTP autorizaci; pracuje s oprávněním databázového spojení vytvořeného přes AsyncSessionLocal. Proto se nepouští jako součást běžného uživatelského hledání.

## Připravit český výběr

Textový výběr má sekce začínající @ a řádky oddělené svislítkem. Znak # označuje komentář pouze na úplném začátku řádku. Prázdné řádky se přeskakují. Před první položkou musí být neprázdná kategorie.

```text
# Pouze ukázka struktury, nikoli platný kód BLS
@Ukázková kategorie
KOD_Z_ORIGINALU|Český název|synonymum, další synonymum|OVERIT: význam překladu
```

Třetí a čtvrtá část jsou volitelné. Slovo OVERIT na začátku poznámky se odstraní; bez dvojtečky vznikne obecná poznámka „ověřit význam“. Jiná neprázdná poznámka také vede při sestavení ke stupni B. Prázdný obsah po OVERIT: naopak není pravdivou hodnotou pro tuto podmínku. Další části za čtvrtou se ignorují. Samotný textový parser nezaručuje neprázdný kód nebo název.

Pokud --preklad chybí, názvy, kategorie, synonyma a poznámky se vezmou z --vstup, ve výchozím stavu ze současného JSON. Výživová čísla se znovu čtou z dodaného XLSX. Výchozí hlavička generátoru je pevná pro BLS 4.0 a soubor z prosince 2025; samotné předání jiného vydání XLSX tyto údaje nezmění.

Příklad spuštění z adresáře backend na vlastních pracovních souborech:

```text
python -m scripts.bls_sestav_vyber --xlsx C:/pracovni-bls/BLS_4_0_Daten_2025_DE.xlsx --preklad C:/pracovni-bls/preklad.txt --vystup C:/pracovni-bls/vyber-k-revizi.json
```

Cesty jsou zástupné. Explicitní --vystup vytvoří soubor pro kontrolu; bez něj nástroj přímo přepisuje verzovaný aplikační JSON. Originální tabulku nástroj nestahuje. Zápis není atomický a nevytváří zálohu.

## Co sestavení ověřuje a co může ztratit

Čte se pouze první list a první řádek jako hlavička. Potřebných šest hodnotových sloupců se vybírá podle začátku názvu; sloupce Datenherkunft a Referenz se vynechávají. Chybějící sloupec ukončí práci chybou. Při více odpovídajících sloupcích vyhraje poslední. Kód potraviny je první sloupec, německý název druhý, anglický třetí. Dva řádky stejného kódu v XLSX se přepíší posledním.

Sešit se otevírá read_only=True, ale bez data_only=True. Buňka se vzorcem proto není automaticky jeho vypočtenou hodnotou; podle pravidla cislo skončí nenumerický obsah jako null. Nástroj nemá vlastní přepočet Excelu.

Sestav odmítne duplicitní vybrané kódy, opakovaný český název po lower a kód chybějící v XLSX. U názvů při této kontrole neprovádí trim ani odstranění diakritiky. Textový parser mezery ořezává, již existující JSON však může obsahovat odlišnosti, které tato kontrola nesjednotí.

Výsledný soubor obsahuje hlavičku a jednu položku na každém řádku. Před zápisem se ještě načte vytvořený text přes json.loads. Python tím však neodmítne své rozšíření NaN/Infinity; toto není úplná validace obecného JSON nebo rozsahů výživy. Současný verzovaný výběr byl samostatně prověřen jako konečná čísla/null, s 1 483 jedinečnými kódy i názvy po trim+lower.

## Zkontrolovat plán importu

Importer vždy čte cestu DATA_PATH ze služby bls_katalog; nemá argument pro libovolný vstupní soubor. Před skutečným importem tedy musí být zvolený zkontrolovaný JSON součástí backendového prostředí. Spuštění následujícího příkazu z backendu vytvoří souhrn bez změn dat:

```text
python -m scripts.import_bls --dry-run
```

Stejný režim je výchozí i bez argumentu. Souhrn obsahuje počet jedinečných identifikátorů v datech, nové, nezměněné, odlišné a přepsané položky, kódy převzaté jiným zdrojem a starší BLS řádky navíc v databázi. Výpis ukáže nejvýše 50 odlišných položek s názvy změněných polí; pro cizí a přebývající řádky tiskne pouze počet.

Nanečisto stále otevírá databázové spojení a čte katalog. Nejde o kontrolu bez databáze. Selhání spojení, nekonzistentní řádek nebo chybný vstup může zabránit vytvoření souhrnu.

## Zapsat vybrané změny

| Volba | Nový kód | Odlišný existující BLS řádek | Nezměněný řádek |
|---|---|---|---|
| Bez voleb / --dry-run | Pouze spočítá | Pouze vypíše | Spočítá |
| --apply | Vloží | Ponechá | Ponechá |
| --apply --prepsat-zmenene | Vloží | Přepíše spravovaná pole | Ponechá |

```text
python -m scripts.import_bls --apply
python -m scripts.import_bls --apply --prepsat-zmenene
```

Druhý příkaz je samostatná možnost pro vědomé převzetí nových dat i přes rozdíly. Není povinným dalším krokem po prvním. Přepsání může nahradit ruční úpravu a také změnit dříve známou hodnotu na null. Volba --prepsat-zmenene bez --apply je odmítnuta parserem. --dry-run a --apply nelze kombinovat.

Po úspěšném běhu zopakovaný režim nanečisto umožňuje porovnat souhrn s očekáváním. Počet vložených řádků sám nepotvrzuje správný překlad, výživové hodnoty ani funkční hledání na telefonu. Výsledek hledání navíc závisí na serverové cache a stavu klienta.

## Přesná pravidla databázové změny

Dotaz načte řádky, které mají source=bls nebo source_id začínající bls:. Může tedy číst i řádek jiného zdroje s převzatým BLS identifikátorem. Řádky jiného zdroje bez tohoto prefixu dotaz nezahrnuje.

Vstup se nejprve převede na mapu podle source_id. Duplicitní kód v ručně dodaném seznamu proto nepřivodí chybu, ale poslední výskyt vyhraje. Pokud databáze obsahuje stejný identifikátor pouze pod jiným source, importer jej ponechá a nic nového pod tímto kódem nevloží. Pokud zároveň existuje BLS řádek, použije první BLS shodu; cizí řádek zůstane zachován a kód není vykázán jako cizi_zdroj.

Při více BLS shodách se řeší pouze první, bez určeného ORDER BY. Import duplicity neslučuje a nemaže. Starší BLS identifikátory, které už nejsou ve výběru, pouze vykáže jako navic_v_db.

Porovnává se deset polí: name, name_cs, category, confidence a šest výživových hodnot. U čísel se za shodu považuje absolutní rozdíl menší než 0,000001; rovnost s touto mezí už je rozdíl. Nejde o relativní toleranci. Jinak se používá běžná rovnost v Pythonu.

Povolené přepsání nastaví všech deset polí včetně null, last_fetched_at a updated_at. Identitu, čárový kód, značku a porci nepřepisuje. Nový řádek dostane created_at, updated_at i last_fetched_at stejný čas UTC. U nezměněného řádku čas neposouvá; last_fetched_at zde označuje import, nikoli právě uskutečněné stažení z internetu.

Při --apply proběhne jeden commit na konci i tehdy, když nebyla vložena nebo změněna žádná položka. Funkce nemá vlastní rollback nebo uzamčení souběžných importů. Chybu propouští volajícímu; životnost session zajišťuje _run.

## Chyby a meze opakování

Existující BLS řádek s prázdným source_id se nezapojí do mapy shod. Pole je v modelu nullable. Pokud seznam přebývajících řádků obsahuje zároveň None a textový identifikátor, závěrečné sorted vyvolá TypeError. To se může stát i nanečisto. Při --apply už mohou být v session připravené změny, ale commit v této funkci dosud neproběhl. Opakování bez odstranění příčiny nepomůže.

Úspěšné opakování nad čistou konzistentní syntetickou databází zachovalo počet řádků i čas nezměněných položek. To neprokazuje odolnost proti dvěma současným importům v PostgreSQL nebo proti dříve vzniklým duplicitám. Importer nevytváří zálohu, historii předchozích hodnot ani automatický příkaz pro návrat. Obnova musí vycházet z platného [provozního postupu](README.md).

Procesové cache souboru a synonym mají životnost procesu a samostatné invalidace. Samotné přepsání JSON proto nemusí stačit pro běžící server. Jejich chování je popsáno v [technické části](../technika/bls-katalog.md); při dokumentačních kontrolách byly invalidovány jen izolované kopie v testovacím procesu.

## Stav dokladů

Historie projektu dokládá zařazení BLS do backendu 1.35.0 a ruční import 1 483 položek při vydání 1. října 2026. To není živé potvrzení dnešního obsahu databáze libovolné instalace. Pro vlastní instalaci jsou rozhodující její nasazené soubory a aktuální souhrn importera.

Zdejší kontrola spouštěla původní těla všech 18 funkcí v oddělených nosičích. Skutečné SQLAlchemy a SQLite pracovaly jen v paměti; openpyxl jen nad malými syntetickými sešity. Originální databázový konfigurační modul, produkční spojení a skutečný import nebyly spuštěny. Samostatně se strukturálně kontroloval veřejný dodávaný JSON. Odborná revize překladů a porovnání celého výběru proti originálnímu XLSX zůstávají nedoložené.
