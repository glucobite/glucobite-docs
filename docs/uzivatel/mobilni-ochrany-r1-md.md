# Mobilní ochrany R‑1 a MD‑2 až MD‑6

Tato stránka popisuje současný zdroj mobilní aplikace k 29. říjnu 2026. Jde o statickou kontrolu kódu a uložených testových důkazů. Telefon, notifikační plugin, databáze, přihlášení, senzor ani výpočet dávky při této kontrole neběžely.

<a id="upozorneni-na-prerusenou-cestu-cgm"></a>

## Upozornění na přerušenou cestu CGM

Informační upozornění s interním ID 41 hlásí problém na cestě k alarmům. Není to upozornění na konkrétní nízkou nebo vysokou glykémii.

- Když je jediným příznakem **žádný živý zdroj**, aplikace čeká, až tento příznak trvá alespoň deset minut. Kratší výpadek rozhodnutí o zobrazení nevyvolá.
- Reset zabezpečeného úložiště, selhání přihlášení Dexcomu nebo nedostupný serverový token do této desetiminutové vstupní prodlevy nespadají. Nadále se na ně vztahuje dvanáctihodinový odstup od předchozího oznámení.
- Když příznaky zmizí, dříve zobrazené ID 41 se ruší až po deseti souvislých minutách zdravého stavu. Návrat příznaku tuto dobu přeruší.
- Zrušení míří pouze na ID 41. Nemění hypo alarmy, trendové ani predikční upozornění a nemění prahy.

Rozhodnutí `zobrazit` znamená, že kód zavolá notifikační vrstvu. Samo o sobě nepotvrzuje, že operační systém upozornění skutečně doručil, ukázal nebo že je člověk přečetl. Stejně tak zrušení v kódu není klinickým potvrzením zdravého senzoru; vyjadřuje jen deset minut bez sledovaných příznaků.

<a id="soukromi-ladicich-udaju-senzoru"></a>

## Soukromí ladicích údajů senzoru

Ze zdrojového kódu byly odstraněny konkrétní identifikátory senzoru vlastníka. AES a A1 ladicí handshake nyní vyžadují UID získané předchozím NFC skenem; bez něj pokus skončí hláškou, že je potřeba sken. Ovladač si předané UID zkopíruje do paměti a teprve potom jej může použít pro výzkumný Feistel pokus.

MAC adresa předaná přímému BLE připojení se v jednom diagnostickém řádku mění na tvar `XX:XX:XX:XX:XX:EF`: zůstává jen poslední bajt. Neplatný tvar se vypíše jako `mac#?`, chybějící hodnota jako `mac#—`.

To není univerzální anonymizace všech ladicích ploch. UID načtené z NFC může současná ladicí obrazovka stále zobrazit a držet v paměti. Maska MAC také ponechává poslední bajt a nepředstavuje kryptografický pseudonym. Před sdílením diagnostiky proto vždy zkontrolujte její obsah.

## Přihlášení: log bez těla chyby 422

Při chybě přihlášení už příslušný diagnostický řádek nevypisuje celé tělo HTTP odpovědi. Zapisuje stavový kód a omezený strojový kód:

- seznam validačních chyb se redukuje na jejich pole `type`, například `validace:value_error`;
- krátký kód složený z malých písmen, číslic, tečky, podtržítka či pomlčky se může zachovat;
- jiný text se nahradí `detail_text`, nečitelný tvar `-`.

Oprava je úzká. Okolní diagnostika dál zapisuje typ transportní výjimky, její message, error a prvních pět řádků stack trace. Nelze ji vydávat za obecnou redakci všech možných citlivých údajů nebo všech přihlašovacích cest.

## Prahy rychlosti se zobrazují na dvě místa

Posuvníky rychlého vzestupu a sestupu zobrazují hodnotu v `mmol/L/min` na dvě desetinná místa, takže například krok `0,02` nezmizí za zaokrouhlením na jedno místo. Ostatní jednotky používají jedno místo a minutové volby celé číslo.

Změna je pouze ve formátování textu. Nemění uloženou hodnotu, rozsah posuvníku, krok, alarmový práh ani vyhodnocení glykémie.

## Pruh karantény po třech sekundách přizná neznámý stav

Je-li dostupná místní databáze a první načtení karantény nedoběhne do tří sekund, pruh na Přehledu ukáže stav **nevíme**. Pozdější úspěšný výsledek jej nahradí skutečným souhrnem; chyba čtení ponechá neznámý stav. Časovač se při zániku widgetu ruší.

Bez dostupné databáze se tento časovač nezaloží a výchozí prázdný pruh se nevykreslí. Ticho v této větvi proto není důkazem prázdné karantény. Třísekundová mez také neruší samotné čtení; pouze mění dočasné zobrazení.

## Volba CGM nebo glukometru obsahuje kontext IOB

Při konfliktu CGM a glukometru zůstává volba obou zdrojů i zákaz automatického průměrování. Nově se ve stejné kartě mohou zobrazit dvě již existující podmíněné výstrahy:

- dávka z pera neznámé velikosti může znamenat vyšší IOB;
- mladé dávky v karanténě nemusí být v IOB zahrnuté, případně stav nelze zjistit.

Widgety se samy skryjí, když pro varování nemají podklad. Jejich vložení nemění IOB, vypočtenou dávku, hodnotu CGM či glukometru ani rozhodnutí, který zdroj člověk vybere.

## Co tato změna nedokládá

Zdrojová změna nedokládá skutečné doručení upozornění, funkční NFC nebo BLE handshake, úplnou redakci diagnostiky, načtení skutečné karantény ani klinickou správnost alarmů či dávky. Přijaté výklady Syai V4, varování B‑3 a přesnější rozlišení „jiné hodnoty než Syai“ zůstávají samostatnými kontrakty a tato stránka je nepřepisuje.
