# Denní hodnoty wearables v mobilní datové vrstvě

[Technická příručka](README.md) · [Serverový výběr](priorita-wearables.md) · [API](../api/operace/wearables.md) · [Sdílená cache](mobilni-cache.md) · [Reference](../reference/mobile/denni-wearables.md)

Mobilní WearablesApiClient čte sjednocenou denní odpověď serveru. Telefon v této vrstvě nesčítá zařízení ani znovu nevybírá, kterému zdroji věřit. Přijaté hodnoty převádí na modely, které následně čte denní přehled.

Vlastník: mobilní data a zobrazení. Dva celé moduly mají 23 významových karet. Původní Dart těla spolu s dříve dokumentovanou AsyncTtlCache prošla 44 kontrolami. Dio, generace účtu a jediné čtení hodin cache měly výslovné náhrady. Nejde o síťový nebo Flutter průchod. [Verze a platnost](../zmeny/vydani.md).

## Co model přijme jako hodnotu

WearableValue obsahuje value,source,sourceLabel. Parser přijímá číslo nebo číselný řetězec; desetinnou čárku v řetězci nahradí tečkou. Výsledek musí být konečné číslo a source neprázdný řetězec. Bez zdroje se jednotlivá hodnota vynechá, aby se nezobrazovalo číslo nejasného původu.

Nula je platná. Parser přijímá i záporné konečné hodnoty a sám nezná fyziologické meze jednotlivých veličin. Zdroj neověřuje proti registru a netrimuje; neznámý neprázdný zdroj je platný a mezera samotná také splní tuto syntaktickou podmínku. SourceLabel se při chybění či prázdném řetězci nahradí source. Uživatelský odznak může později použít vlastní metrický katalog, takže uložený serverový label není automaticky výsledný text obrazovky.

Jednotka není součástí WearableValue. Určuje ji klíč metriky a [katalog serverových hodnot](priorita-wearables.md), navazující mobilní katalog přidává formát textu. ToString je pouze ladicí text value/source.

Přímé konstruktory neprovádějí parserovou validaci. Podmínky „konečná hodnota a neprázdný zdroj“ jsou podmínkami tryParse, nikoli neprůstřelnou vlastností každé možné ručně vytvořené instance.

## Datum a prázdný den

WearableDay.tryParse používá DateTime.tryParse nad řetězcovou podobou date. Neparsovatelný den vynechá. Nejde o striktní validaci kalendářního zápisu: kontrola původního Dartu například převedla 2026-02-31 na 2026-03-03.

Z mapy metrik přijímá pouze řetězcové klíče a úspěšně rozparsované hodnoty. Chybná jednotlivá metrika nezahodí zbytek dne. Platné datum s neplatnou nebo prázdnou mapou metrik však zůstává prázdným dnem.

Odpověď days seřadí vzestupně podle DateTime. Duplicitní data neslučuje. LatestDay znamená poslední položku seznamu, nikoli poslední den obsahující platnou měřenou hodnotu. IsEmpty se ptá pouze na prázdnost seznamu; seznam s jedním prázdným dnem je tedy neprázdný.

## Doprovodné informace a jejich meze

| Pole odpovědi | Zpracování telefonu |
|---|---|
| days | Platné denní objekty, seřazené vzestupně. |
| sources | Metrika→zdroj→číselný počet dnů; počty se převádějí toInt. |
| aggregation | Pouze dvojice řetězcový klíč a řetězcový popis. |
| missing | Neprázdné řetězce do množiny; duplicity zaniknou. |
| not_configured | Tento model pole neuchovává. |

Sources se nepočítá z přijatých days. Desetinný počet se odřízne na int, záporný počet se přijme, číselný řetězec se ignoruje. Přímý nefinite num může při toInt vyvolat chybu; takový vstup není běžná validní JSON reprezentace. Celý parser tedy nelze pokládat za bezvýjimečný pro libovolný objekt v paměti.

Missing se neporovnává se skutečnými hodnotami. Syntetická odpověď může obsahovat metriku zároveň mezi přítomnými hodnotami i missing a obě informace se uchovají. Úspěšná serverová implementace má vlastní pravidla sestavení; mobilní model z nich nevytváří dodatečný validační kontrakt.

## Síťový požadavek a minutová paměť

GetDaily má days=14 a force=False. Volá GET /api/v1/wearables/daily pouze s days. Nenastavuje vlastní timeout a nepředává filtr metrics; používá vlastnosti injektovaného Dio. Lokálně days neomezuje, takže rozsah mimo serverových 1–90 může odejít a být odmítnut serverem.

Klíč cache je wearables:daily:\<days>, TTL 60 sekund od startu požadavku. Přesně po 60 sekundách se opět načítá. Force invaliduje jen odpovídající rozsah; například obnovení sedmi dnů samo nevymaže uloženou čtrnáctidenní odpověď.

Cache je sdílená napříč instancemi klienta. Dvě různé instance Dio ve stejné generaci účtu mohou použít stejný výsledek bez druhého požadavku. Nová generace vyvolá nové čtení. To jsou pravidla [AsyncTtlCache](mobilni-cache.md); samotný tento klient nepřidává vlastní kontrolu generace po dokončení odpovědi.

Force neruší již rozběhnutý požadavek. Starý čekatel může dostat stará data i poté, co nové načtení vrátilo nová. V cache přitom zůstane novější záznam. Teprve navazující stav obrazovky rozhoduje, zda pozdě doručený starší výsledek použije.

Výsledek parseru nemá hluboce neměnné kolekce. Kontrola s vymazáním days v již vráceném objektu změnila i následující výsledek cache. Jde o vlastnost sdílené reference; tato kontrola nedokládá, že takovou mutaci provádí běžná obrazovka.

## Chyba a návaznost

Null tělo je převedeno na prázdnou odpověď. Chyba sítě, nesprávný typ těla nebo výjimka parseru se propaguje; chybný výsledek se neuchová jako úspěšný záznam a další pokus může opět načítat.

Klient je registrován při sestavení závislostí a používá jej WearableDailySection na přehledu dat. Zobrazení prázdna, posledního dne, označení neměřeno, detailu původu a souběhu obnovení patří této navazující vrstvě.44 kontrol této kapitoly potvrzuje datový model a klienta; samo o sobě nepotvrzuje finální obrazovku, její čerstvost ani fyzický průchod.

[Navazující denní zobrazení](mobilni-denni-prehled.md) má 53 karet a 48 samostatných kontrol. Popisuje přesnou volbu řádků, detail původu i to, kdy starší odpověď může přepsat novější.
