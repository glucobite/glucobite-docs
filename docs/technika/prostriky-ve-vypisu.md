# Jak se dávky a prostřiky skládají do výpisu

[Technická příručka](README.md) · [Všech devět kontraktů](../reference/mobile/prostriky-ve-vypisu.md) · [Živá volba viditelnosti](vzhled-aplikace.md) · [Pravidlo klasifikace](../medicina/prostriky.md)

Záznam dávky a jeho řádek na obrazovce jsou dvě různé věci. Modul výpisu pracuje s již načteným seznamem: rozhodne o samostatném řádku, počtu skrytých prostřiků a součtu u jídla. Nemění databázi, příznak `isPrime`, IOB ani spotřebu náplně. Způsob klasifikace a následného použití dávky zůstává v [kartě prostřiků](../medicina/prostriky.md).

## Cesta od nastavení k řádku

1. DI načte a registruje `AppSettingsNotifier`. Pomocník vrátí jeho `ValueNotifier<bool>`; bez registrace vrátí společný fallback s počáteční `false`. Již držený fallback se dodatečnou registrací automaticky nevymění.
2. Přehled a Deník poslouchají notifier. S vlastní dočasnou volbou jej kombinují přes logické OR. Klepnutí na „zobrazit“ nastaví pouze tento dočasný stav rodiče. Při změně záložky jej rodič zruší; helper ani řádek to samy neprovádějí.
3. Vstup již určuje filtr a pořadí. Helper nesortuje, nepřidává starší data a nekontroluje účet, čas ani `isDeleted`. Přehled předává omezený načtený soubor, nikoli celou DB.
4. Výsledek dodá samostatné řádky a počet skrytých prostřiků. Šedý řádek se pro kladný počet skládá z lokalizace a akce. V Přehledu je pod seznamem, v Deníku před seznamem. Nejde o přímý setter persistentního nastavení.

<a id="calc-dose-feed-visible-rows"></a>

## Pravidlo samostatných řádků a stabilizace výřezu

ID: `CALC-DOSE-FEED-VISIBLE-ROWS`. Vlastní technické pravidlo ve `vyrezVypisu` a lokální `vyber`; žádná léčebná rovnice.

Nejprve se ze všech vstupních položek sestaví množina nenulových ve smyslu **ne-`null`** serverových ID jídel. Číselná nula zde není automaticky odmítnuta. Pak se prochází vstup v původním pořadí. Limit se porovnává s počtem již přidaných samostatných řádků před zpracováním další položky.

Je-li položka dávkou se serverovou vazbou na přítomné nevyloučené jídlo, může ji jídlo pohltit. U běžné dávky vždy; u prostřiku pouze při `vazanyProstrikPodJidlem: true`. Až druhá větev skrývá samostatný prostřik při vypnutém zobrazení a zvyšuje počet skrytých. Jiná položka se přidá jako samostatný řádek. Pohlcený prostřik už čítač skrytých nezvýší.

Na konci se porovnají ID pohlcujících a skutečně viditelných jídel. Pokud dávka zmizela pod jídlo, které kvůli limitu není ve výsledku, jeho ID se přidá do vyloučených a průchod se zopakuje. Dávka se pak může stát samostatným řádkem. Pro stabilní vstup a deterministické callbacky každé opakování přidá dosud nevyloučené ID a cyklus skončí. Callbacky se mohou volat vícekrát; chyby či změny vstupu se nijak nezachytávají.

| Symbolický vstup a volby | Ruční očekávání; nic nebylo spuštěno |
|---|---|
| Libovolný vstup, `limit: 0` nebo záporný limit | Prázdné řádky, počet skrytých 0. Předběžný sběr ID všech jídel přesto proběhne. |
| Prostřik P1, jiný řádek X, prostřik P2; `limit: 1`, zobrazení vypnuté | Výstup X, jeden skrytý. P2 po naplnění limitu již není zpracován. |
| Dávka k J, X, jídlo J; `limit: 1` | První průchod ukáže X a zjistí chybějící J; opakování vrátí samostatnou dávku. |
| Přiřazený prostřik a viditelné J, zobrazení vypnuté | Deník při výchozím `true` dávku pohltí pod J bez navýšení skrytých; Přehled s `false` prostřik skryje a započte. |
| Jídlo chybí kvůli hledání nebo nemá serverové ID | Nemůže touto vazbou pohltit dávku; samostatný prostřik ale dále podléhá vlastní volbě viditelnosti. |

Počet je tedy údaj o konečném procházeném prefixu. Není to celkový počet prostřiků účtu, dne či databáze. Pravidlo rovněž samo nefiltruje smazané dávky; tuto povinnost nelze přenášet ze součtu na výřez.

<a id="calc-meal-linked-dose-sum"></a>

## Pravidlo nullable součtu u jídla

ID: `CALC-MEAL-LINKED-DOSE-SUM`. Vlastní technický součet v `soucetDavekJidla`.

Chybějící ID jídla vrátí `null` ještě před iterací. Jinak se přičte `amount` každého předaného řádku, který má stejný `mealEventId`, není `isPrime` a není `isDeleted`. Samostatný čítač rozhoduje, zda byl vůbec nějaký řádek přičten.

| Předané symbolické řádky | Ruční výsledek |
|---|---|
| ID jídla `null` nebo žádný způsobilý řádek | `null`, tedy součet zde není k dispozici. |
| Dva způsobilé řádky +1 U a −1 U | Známá `0.0`; příklad rozlišuje větve a není pokynem k dávkování. |
| Jen prostřik či smazaná dávka | `null`. |
| Stejný způsobilý řádek předán dvakrát | Přičte se dvakrát, bez deduplikace. |
| Způsobilý řádek s nekonečnem či `NaN` | Helper nemá filtr konečnosti; nelze z něj odvozovat validaci dávky. |

Helper nefiltruje čas, účet, typ inzulinu ani kladnost množství. Jednotky nepřevádí a výsledek nezaokrouhluje. U Přehledu následuje již existující `dashboardMealRowMeta`, který pro `null` část s inzulinem vynechá a jinak deleguje zápis hodnoty U existujícímu formatteru. Jeho pravidla tím nejsou znovu přezkoušena ani nahrazena. Chybějící snapshot navázaných dávek caller převádí na prázdný seznam; výsledné `null` samo neprokazuje, že účet nemá dávky.

## Chyby, sdílení a meze

Výběr a součet jsou synchronní, bez vlastního I/O a bez `catch`. Selhání callbacku nebo iterátoru se propaguje. Výsledek má `final` pole, ale předaný `List<T>` není neměnný ani kopírovaný. Vrácený notifier je sdílený měnitelný objekt; helper nepřebírá jeho vlastnictví ani životnost.

`SkryteProstrikyRadek` pro počet nejvýše nula vrátí prázdný widget ještě před vyhledáním lokalizace. Pro kladný počet lokalizaci vyžaduje a použije přímý `VoidCallback`; bez vlastní kontroly dokončení, zápisu či opakovaného klepnutí. Minimální výška 48 logických pixelů je vlastnost sestaveného stromu, nikoli měření na telefonu.

Doloženo je aktuální tělo devíti jednotek a omezené návaznosti dne 5. listopadu 2026. Všech devět individuálních příkladů a dalších dvacet hraničních scénářů je ručních a **neprovedených**. Nebyla spuštěna aplikace, widget, syntetický výpočet, databáze ani zařízení; výklad není klinickým schválením.
