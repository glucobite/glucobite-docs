# Číst plánovanou nebo opožděnou připomínku

[Upozornění a jejich kontrola](upozorneni.md) · [Historie oznámení](upozorneni.md#historie-a-klepnutí-na-oznámení) · [Denní dávka](denni-pripominka-davky.md) · [Jak funguje fronta](../technika/fronta-planovanych-oznameni.md)

Plánovaná připomínka vychází z dříve uloženého termínu a obsahu. Její příchod sám nepotvrzuje aktuální stav, přečtení jiného oznámení ani skutečně provedený úkon. Zvlášť u připomínky s číslem dávky rozlišujte uložený plán a nový výpočet. Tyto kroky jsou ověřené proti současnému kódu; nový průchod na telefonu čeká.

## Zjistit, čeho se připomínka týká

1. Přečtěte celý titulek a text, případně oznámení rozbalte. Zkontrolujte datum/čas uvedeného plánu, zejména pokud se telefon znovu připojil nebo restartoval.
2. Rozlište připomínku jídla/pizza, měření tlaku, kontroly u lékaře, konce senzoru, pera nebo souhlasu. Nejde o stejný typ jako aktuální hypo/hyper alarm.
3. Klepnutím otevřete dostupný cíl nebo plný text v aplikaci. Současná pizza připomínka vede k zápisu dávky, ale sama ji neuloží ani automaticky nepředvyplní její číslo. Staré oznámení může mít jiný dostupný průchod kvůli platnosti předání klepnutí.
4. Skutečný stav ověřte v odpovídající části aplikace: [deníku](denik.md), [senzorech](senzory.md), [perech](inzulin-a-pera.md) nebo [souhlasech](souhlasy.md). Řádek v historii oznámení není potvrzením vykonané akce.

## Když připomínka přijde pozdě

U pizza připomínky současný text odlišuje plán a opožděné doručení. Systémový budík může mít text s časem plánu už z doby naplánování, zatímco záložní smyčka volí zvláštní opožděný text při dosažení 15 min hranice. Obě podoby mohou popisovat tentýž starší plán.

1. Vyhledejte čas plánu a porovnejte jej se skutečným záznamem události. Opožděné oznámení nepovažujte za právě přepočtený návrh.
2. Zkontrolujte, zda už byl příslušný úkon provedený a zaznamenaný. Samotná notifikace nový záznam nevytváří.
3. Pokud klepnutí neotevře očekávané místo, otevřete potřebnou část aplikace běžnou navigací. Chybějící dialog není doklad, že v deníku nic není.
4. Při opakovaných potížích projděte [diagnostiku a systémová povolení](upozorneni.md#když-se-upozornění-neobjeví). Uveďte typ připomínky a časy plánu/příchodu; nevysvětlujte problém jen podle poslední barvy nebo existence historie.

Samotná fronta velmi staré položky automaticky neexpiruje. Nepředpokládejte, že po určitém počtu dní nemůže dorazit starší plán. Toto je popis chování aplikace, nikoli pokyn odkládat skutečný léčebný plán.

## Vypnout nebo změnit připomínku

Použijte nastavení příslušného druhu. U **Menu → Upozornění → Pizza efekt připomínky** vypnutí současně vyvolá zrušení čekajícího plánu a aplikace může ukázat čas rušené připomínky. To je jiný úkon než zavření jednotlivé dlaždice v liště telefonu. [Denní připomínka dávky](denni-pripominka-davky.md) má samostatné nastavení a vlastní sérii budíků.

Po změně zkontrolujte uložené nastavení a skutečný stav události. Zrušení plánu nemaže obecně celý archiv textů. Naopak odebrání položky fronty po doručení může záměrně ponechat oznámení na liště, aby šlo přečíst. Historie proto může obsahovat text dřívějšího plánu i po jeho změně.

Potřebné snímky jsou samostatné scény se syntetickými údaji: běžný a opožděný pizza text se stejným časem plánu; vypnutí čekající připomínky s potvrzujícím textem a samostatně její starší historie. Žádné skutečné zdravotní údaje nebo fotografie nebyly pro tento návod čtené.

[Přesná pravidla přeplánování](../technika/pripominky-zivotni-cyklus.md) rozlišují kontrolu,tlak a senzorové sloty. Plán není potvrzením doručení; stará neukončená senzorová evidence může ovlivnit výběr plánů.
