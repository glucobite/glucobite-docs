# Dexcom: časování serverového sběru podle posledních čtení

[Senzory pro uživatele](../uzivatel/senzory.md) · [Společné plánované úlohy](sber-planovane-ulohy.md) · [Nové helpery a časové testy](../reference/backend/dexcom-zarovnani.md) · [Tři původní vstupy](../reference/backend/sber-planovane-ulohy.md) · [Verze](../zmeny/vydani.md)

Serverový Dexcom sběr je samostatná záložní cesta. Backend 1.45.0 po dokončení průchodu nově odhaduje, kdy požádat o další průchod, místo vždy stejné 300 s prodlevy. Datovaný projektový doklad uvádí nasazení 23. října 2026 v 20:37; porovnání nasazeného souboru potvrdilo přesnou shodu se zde ověřeným modulem. Výpočet mění serverové plánování, sám nemění plánovač hodinek nebo telefonu. Skutečné zkrácení zpoždění na zápěstí nebylo tímto ověřením změřeno.

Jeden **tick** znamená průchod serverové úlohy. Během něj se účty zpracují postupně. Po práci následuje požadované čekání; skutečná doba mezi začátky proto obsahuje také trvání služeb, databáze a plánování procesu.

<a id="casovani"></a>
## Výpočet požadované prodlevy

**Pravidlo CALC-DEXCOM-ALIGNED-NEXT-TICK** je vlastní projektový odhad. Konstanty jsou 300 s základního intervalu,45 s rezervy na dostupnost další hodnoty,60 s nejkratšího opakování a 900 s nejstaršího způsobilého čtení. Nejde o uživatelské nastavení nebo ověřenou garanci výrobce.

Pro každý nejnovější čas T se vypočítá age=now−T. Naivní T se chápe jako UTC. Budoucí age<0 a stáří přísně nad 900 s se vynechají; přesná rovnost 900 s ještě platí. Kandidátní čekání je int(345−age), nejméně 60 s. Ze všech kandidátů se vezme minimum s počátečními 300 s a výsledek zůstane v 60..300 s. Bez kandidáta se vrací 300 s. Referenční UTC čas se ve smyčce získá až po návratu pomocného dotazu.

| Vstupní stáří | Požadované čekání |
|---|---:|
| Právě nové čtení,0 s | 300 s; odhad 345 s omezuje horní mez. |
| 45,25 s | 299 s po převodu int. |
| 120 s | 225 s. |
| 240 s | 105 s. |
| 284 s /284,5 s | 61 s /60 s. |
| Přesně 900 s | 60 s. |
| 900,000001 s | 300 s, kandidát už je starší než mez. |
| Jen budoucí čas nebo prázdný seznam | 300 s. |

Převod int zkracuje kladné zlomky sekundy. Výpočet proto není přesný budík na příchod dat a nezaručuje, že poskytovatel při dalším dotazu skutečně vrátí novou hodnotu. Seznam více uživatelů vytváří **jedinou společnou prodlevu**; stáří 30 a 240 s dává 105 s. Není zde další samostatná 300 s brána každého účtu přes _last_run: tato mapa se v modulu pouze zapisuje.

<a id="dotaz"></a>
## Které časy vstupují do výpočtu

Pomocný SQL dotaz bere MAX(timestamp) zvlášť za každého uživatele. Vyžaduje aktivní Dexcom připojení, source přesně dexcom_share a nesmazané měření. Nevrací glykémii, přihlašovací údaje ani ID účtu, pouze seznam časů. Neurčuje pořadí výsledku; minimum dalšího helperu jej nepotřebuje.

Dotaz nemá filtr User.is_active, vlastní časovou horní mez ani zvláštní kontrolu kalibrace/kvality. Tím se liší od výběru účtů pro samotný sběr. GROUP MAX také neposkytne starší náhradní bod: pokud je maximum v budoucnosti, čistý helper celý tento kandidát přeskočí, přestože v tabulce existuje starší platný bod. Syntetický SQL/časový scénář tento konkrétní výsledek reprodukoval; nejde o doklad skutečně uloženého budoucího měření.

<a id="smycka"></a>
## Pořadí hlavního průchodu a náhradní chování

1. Není-li signál ukončení, zapíše se tick s nominálním interval_sec=300 a získává se zámek pro sběr.
2. Získaný zámek dovolí sync_all_dexcom. Ten vyžaduje klíč a aktivní připojení i účet; před pokusy volá pozorovatele souhlasu. Počet vrácený obálkou je počet vybraných účtů, i když jejich služba nic nepřijala.
3. Po uvolnění zámku se zapíše úspěch hlavního tiku, při jeho nezachycené běžné výjimce chyba. Obsazený zámek vede k success s processed=0.
4. Mimo zámek následuje pomocný dotaz a výpočet čekání. To platí i po chybě hlavního průchodu, obsazeném zámku nebo návratu 0 kvůli chybějícímu klíči.
5. Běžná chyba pomocné větve vypíše dexcom_sync.align_failed s typem chyby a použije 300 s. Nemění zpětně už zapsaný výsledek hlavního tiku.
6. Scheduler čeká přes přerušitelný scheduler_sleep. Nový tick po stop nezačne, ale stop vzniklý uvnitř právě běžící práce sám nepřeskočí její nový pomocný dotaz. Ten nemá v této funkci vlastní timeout.

Nominálních 300 s v registru úloh tedy není doklad, že poslední vypočtené čekání bylo 300 s. Stejně tak úspěch hlavního tiku nepotvrzuje úspěch časovacího dotazu nebo přijetí CGM hodnoty. Běžná chyba uživatelské služby se v _sync_user zachytí; i po ní se zapíše čas pokusu do _last_run. Samostatné měřidlo skutečného příjmu dat má jiné odpovědnosti než tento počet účtů.

<a id="neaktivni-ucet"></a>
## Podmíněný vliv neaktivního účtu na společné čekání

Původní SQL a celá smyčka byly složeny ve dvou kontrolovaných konfiguracích. Aktivní účet s právě čerstvým bodem sám požádal o 300 s čekání. Přidání neaktivního účtu s aktivním připojením a bodem starým 300 s změnilo společnou požadovanou prodlevu na 60 s. V obou konfiguracích se služba i souhlasový pozorovatel volaly jen pro první, aktivní účet.

To je konkrétní účinek rozdílných filtrů výběru a časování. Test neprováděl skutečný tok deaktivace účtu, neměřil provozní četnost dotazů nebo cloudovou zátěž a neprokazuje zdravotní újmu. Nález vede tuto podmíněnou konfiguraci odděleně; kód nebyl dokumentátorem měněn.

<a id="overeni"></a>
## Co bylo provedeno

Ověření zahrnuje 29 odlišných případů ve dvou výsledcích:8 přesných původních časových testů s helperem,7 dalších hranic původního výpočtu,4 případy původního SQL/složení a 9 průchodů celé původní smyčky; další 1 případ porovnal výše uvedené dvě konfigurace. Prvních 28 se pro rozšíření znovu nespouštělo a jejich souborový otisk zůstal shodný.

Použitý SQLAlchemy 2.0.28 skutečně vykonal dotazy v SQLite:memory s 10 výslovnými sloupci tří syntetických nosičů User/DexcomConnection/GlucoseReading. Nešlo o import aplikačních modelů, úplné produkční schéma, PostgreSQL nebo skutečné účty. Klíč, cloudová služba, souhlas, zámek, registr úloh, čas a čekání byly výslovné paměťové náhrady; žádný 60 s či 300 s skutečný spánek neproběhl. Běžela původní těla pěti funkcí a čtyři původní číselné deklarace. Anotace byly v ověřovacím překladu odložené, jejich runtime introspekce se netestovala.

Původní soubor W-CIF2 má 16 definic; zde je vysvětleno a použito 9 časových. Dalších 7 bolusových testových/fixture definic patří navazujícímu přezkumu a nejsou zde prohlášeny za provedené. Starší důkazy dvou nezměněných funkcí zůstaly zachované přes přesnou shodu AST. Účinky služeb, skutečná distribuce zámků, připojení Dexcomu, přenos telefonu/hodinek a klinická vhodnost se tím netestovaly.

[Vlastní provider a připojení Dexcom](dexcom-share-provider.md) doplňují přesný význam přijatých bodů, last_sync, typových chyb a odpojení. Zdejší dřívější ověření časování se novým pomocným funkcím nepřičítá.
