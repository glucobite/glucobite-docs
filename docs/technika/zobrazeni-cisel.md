# Jak mobil zobrazuje čísla a desetinnou čárku

[Technická příručka](README.md) · [Úplná reference pomocníků](../reference/mobile/jednotky-a-desetinna-carka.md) · [Místní nastavení jednotek](mistni-nastaveni.md)

Sdílený modul `mmol_text.dart` vytváří text čísel pro obrazovku. Jazyk s kódem `en` ponechá desetinnou tečku; ostatní kódy použijí čárku. Změna oddělovače nemění uloženou glykémii, IOB ani vypočtenou dávku. Formátování čísel a převod jednotek mají samostatné úlohy: tento modul nikdy nedělí ani nenásobí faktorem 18.

## Z čísla na zobrazený text

`mmolText(v, jazyk, mista: 1)` nejprve použije `toStringAsFixed(mista)`, takže zobrazený text má určenou přesnost. Teprve potom zvolí tečku nebo čárku. Původní číslo zůstává beze změny; zobrazení může být zaokrouhlené. `mmolUi(context, v)` získá jazyk z `Localizations.maybeLocaleOf(context)?.languageCode` a použije stejnou funkci. Bez lokalizace předá `en`, tedy tečku.

| Volání | Zobrazený výsledek | Důvod |
|---|---|---|
| `mmolText(7.8, 'cs')` | `7,8` | Jazyk není přesně `en`. |
| `mmolText(7.8, 'en')` | `7.8` | Přesná shoda s `en`. |
| `mmolText(7.8, 'de')` | `7,8` | Implementace nemá seznam jen češtiny/slovenštiny. |
| `mmolText(7.8, 'en-US')` | `7,8` | Přímý textový helper nesjednocuje kódy; UI wrapper předává samotný `languageCode`. |
| `mmolText(7.8, 'cs', mista: 2)` | `7,80` | Dvě desetinná místa. |

Název `mmolUi` nehlídá jednotku. Karta dávky jej volá také pro IOB a dávku v U a pro ISF; jednotku doplní volající. `BigGlucoseReadout` používá číselný text, ale rozhodování o barvě a cílovém pásmu dál pracuje s původní hodnotou. Modul nemá vlastní kontrolu čerstvosti, konečnosti ani fyziologického rozsahu. Platnost `mista` a detaily záporné nuly nebo zvláštních čísel ponechává Dart `toStringAsFixed`.

## Úprava již hotové věty

`desetinnaCarkaVTextu(text, jazyk)` pro `en` vrátí původní text. Ostatním jazykům nahradí pouze shody `číslice.tečka.číslice`, vyjádřené regulárním výrazem `(\d)\.(\d)`. Vnořený callback zachová obě číslice a mezi ně vloží čárku. Čísla neparsuje, nezaokrouhluje a neověřuje jednotky. `desetinnaCarkaVTextuUi` vybírá jazyk z kontextu stejně jako číselný wrapper.

Příklad `korekce 2.2 − aktivní 1.5 = 0.7 U` se česky zobrazí jako `korekce 2,2 − aktivní 1,5 = 0,7 U`. Věta `strop 30 U. Konec.` se nezmění. Shody se nepřekrývají: text `1.2.3` se změní na `1,2.3`, takže helper může zasáhnout i text verze nebo jiný obsah, který není desetinným číslem. Volající jej proto používá jen na známý zobrazovaný text. Korekce jím obaluje hotové vysvětlení `korekceRozpadText`, aniž by měnila samotný výpočet.

<a id="davkove-karty-a-upozorneni"></a>
## Karty dávek, Korekce a upozornění na hypo

Korekce používá pomocník `_u(context, x)`, který deleguje `mmolUi`. Číselný text pro glykémii, cíl, dávku a potvrzovací tlačítko proto sleduje jazyk obrazovky. Pevný text překládá příslušný volající; tento pomocník žádný výpočet ani jednotku nemění. [Individuální reference](../reference/mobile/korekce.md#symbol-dcffc3379fc56f94).

Na kartě jídla vybírá `_jazyk(context)` stejný `languageCode` nebo náhradní `en`. Předává ho popisku korekce, historické informaci, pizza řádku, číslům ve změnovém boxu, pojistkám a rovnici. Přímá volání pomocníků s nepředaným `jazyk` používají výchozí `en`; samotná funkce nepředpokládá češtinu. U `_formatDelta` je jazyk povinný. Česká slova ve větách zůstávají česká i při tečce.

Řádek rozpisu a člen rovnice mají různý postup. `textHodnotyRadkuRozpisu` nejprve vytvoří strojový text s tečkou pomocí `toStringAsFixed(1)` a použije `double.parse` pouze pro rozhodnutí, zda zaokrouhlený výsledek je nula. Až potom vrátí lokalizovaný text; nulový řádek nemá znaménko. `_formatDelta` znaménko vybírá z původního čísla a zaokrouhlenou nulu sám nesjednocuje. Mez zahrnutí některých kroků do rovnice je ve volajícím `abs(hodnota)>0,049`, takže může projít i hodnota, která se na jedno místo zobrazí jako znaménková nula. [Přesná mez a její omezení](karta-navrhu.md#male-kroky-rozpisu).

| Přímé volání / vstup | Ručně odvozený zobrazený text | Co dokládá |
|---|---|---|
| `korekceRadekText(8, 5.8, jazyk: 'cs')` | `Korekce (8,0 → korekční cíl 5,8)` | Jedno místo a čárka; cíl se zde neurčuje. |
| Totéž bez `jazyk` | `Korekce (8.0 → korekční cíl 5.8)` | Výchozí parametr je `en`. |
| Cíl `null`, jazyk `cs` | `Korekce (8,0 → korekční cíl ?)` | Neznámý cíl se nezamění za nulu. |
| `textHodnotyRadkuRozpisu(-0.03, jazyk: 'cs')` | `0,0` | Nula po zaokrouhlení bez znaménka; původní hodnota zůstává −0,03. |
| `textHodnotyRadkuRozpisu(1.2, jazyk: 'cs')` | `+1,2` | Znaménko nenulového kladného řádku. |
| `_formatDelta(0.0491, 'cs')` | `+0,0` | Helper nenormalizuje znaménkovou nulu; jde o přímý vnitřní vstup. |
| `textPojistkyRadek` s `skrytCisla=true` | Pouze důvod | Skrytí čísel má přednost před formátováním známých konců. |
| `_doseChangedBox` bez jednoho číselného konce | Bez číselného řádku from→to | Nepřítomnost čísla není jeho nulová hodnota. |

Změnový box přebírá `dl.message` beze změny. Lokalizace jeho čísel nepřekládá zprávu serveru. Vedlejší varování TDD40 sice neposílá jazyk, ale vytváří vstup pouze s `warned`, `severity` a `message`, bez obou číselných konců; tato konkrétní cesta proto sama nedokládá viditelnou tečku v číselném řádku. [Úplné karty jednotlivých pomocníků](../reference/mobile/karta-navrhu.md).

Text `HypoPredictionAlert` má jiný pevný kontrakt: `_f` volá `alarmMmol` s jedním místem a čárkou, `_f2` tvoří dvě místa a nahradí tečku čárkou. Oba fungují bez jazyka obrazovky. Builder je používá pro předpověď, aktuální glykémii, případné IOB, rychlost poklesu a mez vysvětlení. Výběr zobrazeného čísla či gramáže je samostatná logika builderu; formátování ji nepřepočítává. [Datový obal, konstruktor, builder a oba formattery](../reference/mobile/predikce-hypo-renderer.md).

Tabulka uvádí odvozená očekávání z aktuálního zdrojového textu, žádné nové spuštění Dart/Flutter nebo průchod telefonem. Nemění platnost starších dokladů: ty ověřují jen tehdejší zaznamenaná těla. Číselné texty nejsou vstupem formuláře, API ani podkladem pro další dávkový výpočet.

## Hranice použití a ověření

Výstup patří do zobrazovacího widgetu. Nesmí se použít jako mezikrok pro `double.parse` ani pro hodnotu posílanou na server: čárka není strojový číselný kontrakt. Výběr jazyka navíc nepřekládá pevná slova ve větě.

V současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../zmeny/vydani.md)) se čárka podle jazyka zobrazuje na většině obrazovek s čísly; [přehled míst](../reference/mobile/jednotky-a-desetinna-carka.md#mista-n10) je v referenci. Čárkou se předvyplňují i editovatelná pole: Profil a krok Profil nového průvodce (váha, výška, HbA1c, ISF, ICR) a od úpravy `0e3e13f3d` také opravy v Deníku (HbA1c, váha, dávka, množství léčby hypo), laboratoř, porce v katalogu jídel a gramáž léčby hypo ([seznam polí a jejich čtení](../reference/mobile/jednotky-a-desetinna-carka.md#mista-n10)). Hodnota se tím nemění, protože každé čtení těchto polí přijímá čárku i tečku. Zaokrouhlení předvyplněného čísla (například ručního ISF a ICR na jedno místo) je starší chování, které N10 nemění. Množství v úpravě léčby hypo dřív čárku tiše zahodilo; úprava `0e3e13f3d` to opravuje; oprava je ve vydaném APK 1.44.0+58, ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v repozitáři, vadu má jen starší vydané APK 1.41.0+55. Komentář v hlavičce modulu předvyplnění formuláře dál zakazuje; nové místo by bez převodu čárky hodnotu nepřečetlo.

Oba malé moduly byly přečteny celé, volající místa jen ve vymezených částech. Uvedené příklady jsou ručně odvozená očekávání, nikoli nový běh Dart kódu. Staticky přečtené testové příklady neprokazují průchod skutečnou obrazovkou. Sestavenou, nasazenou a instalovanou variantu rozlišuje [evidence vydání](../zmeny/vydani.md).
