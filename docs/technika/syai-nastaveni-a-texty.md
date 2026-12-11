# Syai v telefonu: zapnutí, živost, záchrana a textové stavy

[Technická příručka](README.md) · [Reference nastavení](../reference/mobile/syai-nastaveni.md) · [Reference textů](../reference/mobile/syai-texty.md)

Syai používá v telefonu souborovou bránu pro Android receiver a předvolby pro Dart část. Tato kapitola vysvětluje jejich pořadí při přepnutí, časové stavy, práci se záchrannou frontou a společné české zprávy. [Platnost a doložená vydání](../zmeny/vydani.md) se vedou odděleně; přítomnost implementace sama nepotvrzuje vykonání všech jejích větví na telefonu.

## Dvě zrcadla zapnutí

Dart používá preference `syai_enabled`, zatímco Android receiver kontroluje soubor `filesDir/syai/zapnuto`. `zapni` nejprve zapíše bool a čas zapnutí do preferencí, potom vytvoří složku a nakonec bránu. Operace není transakční: chyba adresáře nebo souboru může ponechat Dart stav zapnutý, ale receiver bez brány.

Procesová cache známé složky má produkční getter `slozkaZnama`. Nový setter `slozkaZnamaProTest` je označený `@visibleForTesting`, pouze přímo přepisuje cache a aktuálně jej volá jen statický test upozornění před smazáním účtu; nejde o produkční volbu cesty ani o ověření adresáře.

`vypni` nejprve zkusí bránu smazat a chybu typu `FileSystemException` potlačí. Potom nastaví preferenci na false a odstraní čas zapnutí. Selhání preference se propaguje. Pokud se bránu smazat nepodařilo, receiver ji může dál vidět a zapisovat, i když Dart už příjem považuje za vypnutý; jeho čtečky však při vypnutí frontu běžně nečtou.

## Stav a živost

`vyhodnotStavSyai` vrací pět stavů:

- vypnuto;
- čekání na první hodnotu nejvýše 15 minut od zapnutí;
- připojeno při poslední hodnotě staré nejvýše 15 minut;
- nic nepřišlo po delším čekání;
- mlčí, pokud dříve přišla relevantní hodnota, ale zestárla.

Rozdíl se počítá jako `ted.difference(timestamp)`. Jakýkoli timestamp v budoucnosti má záporné stáří a podmínku `<= 15 minut` splní; tato funkce sama neuplatňuje horní toleranci +15 minut. Stejně tak budoucí čas zapnutí prodlužuje stav čekání. Horní validační mez patří parseru fronty, ne tomuto stavovému helperu.

`stav` pouze načte preference a deleguje. `jeZivy` navíc zachytí libovolnou výjimku a vrátí false. Pozitivní živost proto znamená přesně stav `pripojeno`, nikoli důkaz, že receiver nebo alarm právě běží.

## Neodeslaná fronta a záchrana

`pocetNeodeslanychZFronty` čte nad vyšším z push a DB kurzoru a při výjimce vrací -1. Počítá jen platné filtrované položky vrácené frontou. Nerozpoznatelný řádek, hodnota mimo rozsah nebo měření striktně za hranicí ted+15 minut se do počtu nedostane; budoucí měření v této toleranci se počítat může. Výběr nad vyšším z kurzorů provozně hledá body, které nepřekročilo potvrzení ani jedné cesty; coarse serverový ack může být reziduální mezí, ale jeho implementace není vlastnictvím této kapitoly.

Je-li počet nenulový nebo neznámý, `zachranNeodeslanouFrontu` přejmenovává aktuální a nalezené otočené díly na `zachrana_<čas>_<jméno>`. Jednotlivý `FileSystemException` nastaví `ponechatFrontu=true`; jiné neočekávané chyby nejsou kolem celé metody obecně zachyceny. Při nulovém počtu se nepřejmenovává nic.

`nactiZachranu` je best-effort exportní čtení. Zpracovává lexikograficky seřazené názvy, ve společné mapě ponechá první položku daného sekundového idempotency key napříč celým průchodem, filtruje 0,5–40 mmol/L a výsledek řadí podle času měření. Výjimka přeskočí zbytek celého právě čteného souboru; metoda proto nedokládá úplnost záchrany.

`smazZachranu` přijímá seznam zvenčí a kontroluje pouze prefix `zachrana_`, nikoli kanonický basename. Běžný caller předává názvy z vlastního výpisu, ale samotná veřejná metoda širší bezpečnostní invariant nevynucuje. Neexistující soubor se nepočítá jako chyba; chyby jednotlivých položek zvyšují návratový počet.

## Úklid účtu

`smazVse` sestaví množinu známých souborů, při `ponechatFrontu=true` přeskočí díly fronty a ostatní soubory maže. `FileSystemException` u mazání jen počítá. Následné `prefs.remove` však obecný catch nemá, ignoruje bool návrat a výjimka ukončí metodu před zbývajícími klíči i před zápisem hranice. Také počáteční await výpisu dílů není obalen vlastním catch této metody, byť dnešní `SyaiFronta.cislaDilu` interně chyby převádí na dosavadní seznam. Komentář „nehází“ tedy není obecný kontrakt.

`_zapisHraniciZbytku` je naopak celý v `try/catch`. Pokud díl zůstal, hledá nejvyšší čitelné `prijato`; při chybě čtení použije nejvýše současný čas a nastaví hranici i oba kurzory. Bez dílu hranici odstraní. Jakákoli chyba preference nebo jiné neočekávané selhání se potlačí, takže account cleanup pokračuje fail-open a hranice nemusí být uložena.

Volající `account_switch_cleanup` navíc obaluje záchranu i `smazVse` společným catch a po logu pokračuje. Jde o ochranné pokusy, ne atomickou transakci ani absolutní důkaz zachování každého bodu.

## České textové stavy

`jineHodnotyNezSyaiChodi` nahrazuje dřívější obecné třicetiminutové posouzení pro Syai pruh. Vyžaduje kladný poslední celkový čas; je-li kladný poslední Syai čas známý, musí být celkový čas ostře novější. Potom deleguje na `maNedavnaCgmData` s oknem `SyaiKlice.mlciPo`, tedy 15 minut. Sdílí jeho toleranci nejvýše pěti minut do budoucnosti. Chybějící nebo nekladný Syai čas dovolí kladný čerstvý celkový čas, takže výsledek je pouze časová heuristika pravděpodobně jiného zdroje, nikoli ověřená identita měření.

Dashboard helper volá ve dvou větvích: když nemá žádný živý zdroj a když Syai mlčí vedle jiného živého zdroje. Výsledek předává jako `jineHodnotyChodi` do `textSyaiNedodava`. Funkce sama nepřepíná zdroje, nemění alarmy a nic neukládá.

`textSyaiNedodava` vrací null pro vypnuto, připojeno a počáteční čekání. Pro `nicNeprislo` uvádí přesnou cestu ke sdílení; pro `mlci` říká, že data nejdou déle než 15 minut. Volba `jineHodnotyChodi=true` nahradí poplašný dovětek informací, že ostatní CGM hodnoty chodí a alarmy se počítají z nich.

`jeSyaiPruhInformativni` je přesná textová klasifikace: true jen při úplné rovnosti s varováním o odesílateli nebo při suffixu `kSyaiDovetekJineHodnotyChodi`. Přidaná interpunkce za suffixem výsledek změní. Funkce nehodnotí stav senzoru sama.

Čtyři konstanty jsou doslovné české řetězce používané i v background izolátu bez `BuildContext`. Nejde o úplnou lokalizaci Syai obrazovek; ty jsou mimo tyto moduly.

## Co nelze tvrdit

- že zapnutí nebo vypnutí bylo na zařízení dokončeno atomicky;
- že budoucí timestamp je ve stavovém helperu omezen na 15 minut;
- že časová heuristika dokazuje identitu jiného zdroje nebo konkrétní vykonaný alarm;
- že každá záchrana je úplně čitelná nebo že prefix sám bezpečně vymezuje cestu;
- že úklid preference či hranice vždy doběhl;
- že české konstanty představují všechny lokalizované texty Syai;
- že byly jednotlivé zde popsané větve v nainstalované APK funkčně vykonány; evidence instalace sama není branch-level test.

Při úspěšném výpisu záchranných souborů se názvy řadí; při výjimce mohou být vrácené už nasbírané názvy neúplné a ještě neseřazené. Počet v záchranném výsledku je původní kandidátní počet, ne ověřený počet skutečně přejmenovaných či exportovaných měření. Bool výsledky zápisů předvoleb zapnutí/vypnutí se nevyhodnocují.
