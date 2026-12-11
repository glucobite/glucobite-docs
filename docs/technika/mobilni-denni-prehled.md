# Jak mobil skládá denní přehled wearables

**Výpočtová identita:** `CALC-MOBILE-WEARABLE-DISPLAY` — Naměřeno/neměřeno, původ a spojení průměru SpO₂ s počtem.

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/prehled-zdravi.md) · [Datový model a klient](mobilni-denni-data.md) · [Serverový výběr](priorita-wearables.md) · [Reference](../reference/mobile/denni-prehled-wearables.md)

WearableDailySection je horní denní část stránky **Zdraví & Aktivita**. Přijímá jeden sjednocený výsledek serveru a připravuje řádky s původem. Živá karta Garminu a grafy historie mají na stejné stránce jiné datové cesty; denní tabulka není jejich náhradou.

Vlastník: mobilní zobrazení. Celý modul má 53 významových karet. View-model, datum, rozpis původu a původní načítací stav prošly 48 kontrolami s explicitními náhradami okolního Flutter stavu, klienta, lokalizace a cache záměrů. Samotný layout byl přečten, nebyl spuštěn ve Flutteru ani na telefonu. [Verze](../zmeny/vydani.md).

## Cesta dat a rozdělení odpovědností

1. GarminDashboardPage vloží WearableDailySection se standardním rozsahem 14 dnů a uchová jeho GlobalKey.
2. InitState sekce připojí listener záměrů. Nezávisle spustí jejich reload a načtení denních dat.
3. WearablesApiClient použije společnou cache nebo přečte [denní API](../api/operace/wearables.md).
4. WearableDailyView vybere poslední den odpovědi, vytvoří řádky a rozhodne, zda existuje alespoň jedna hodnota.
5. WearableDailyList vykreslí prázdný stav nebo skupiny. Klepnutí na naměřený řádek otevře detail ze stejné odpovědi.

Server vybírá hodnotu a zdroj; model parsuje typy; view-model rozhoduje o řádcích a jejich textu; widget určuje viditelnost. Záměr zdrojů v tomto obalu řídí pouze pozvánku k připojení. Denní hodnoty podle něj tento modul nefiltruje. Ostatní karty stránky mají vlastní pravidla.

## Výběr dne a rozhodnutí o každé metrice

Použije se response.latestDay. Po síťovém parseru jde o poslední den vzestupně seřazeného seznamu, i když obsahuje prázdnou mapu metrik. Vyhledávání posledního staršího dne s měřením zde není.

Pro známé metriky se prochází lokální katalog v jeho pevném pořadí:

| Podmínka | Výsledek |
|---|---|
| V posledním dni je hodnota | Měřený řádek, včetně skutečné nuly. Má formátovanou hodnotu a označení zdroje z místního katalogu. |
| Hodnota chybí a klíč je v missing | Samostatný řádek se vynechá; název patří do patičky Neměřeno. |
| Hodnota chybí, není v missing, ale existuje klíč v sources | Řádek neměřeno bez hodnoty a původu. Počet dnů se zde nezkoumá. |
| Nic z uvedeného | Metrika se neukáže. |

Přítomnost má přednost před missing. U rozporné syntetické odpovědi tak může současně vzniknout hodnota a její název v patičce. Převodník tato pole neslaďuje.

Neznámé metriky s hodnotou se zobrazí ve skupině Pohyb pod surovým klíčem. U neznámého zdroje zůstává surové ID. Tím se data novějšího serveru neztratí, ale telefon pro ně nezná vlastní jednotku ani popis.

Skupiny jsou seřazené Pohyb → Srdce a energie → Spánek → Dýchání a okysličení; prázdné skupiny se nevytvářejí. Známé názvy patičky mají pořadí katalogu, neznámé klíče následují v pořadí množiny missing.

## Nula, neměřeno a prázdná obrazovka

HasAnyData je pravda, jestliže alespoň jeden řádek má stav measured. Není odvozeno od kladnosti čísla: kroky 0 tvoří platný neprázdný přehled. Ani jediný den s prázdnou mapou však nestačí.

Pokud jsou všechny připravené řádky neměřené, WearableDailyList přejde do prázdného stavu. V této větvi skryje datum i tyto řádky a ukáže text **Zatím žádná data z náramků**. Ten se tedy může objevit i tehdy, když starší den odpovědi skutečná data obsahoval. Nejde o záruku „zdroj nikdy nic nedodal“.

Pozvánka k připojení závisí na showConnectInvite, které obal bere z wantsAnyWearable. Patička missing se může ukázat s pozvánkou i bez ní. Její text o hodnotách, které zařízení neposílají, vychází z absence ve vybraném okně; neprokazuje trvalou nepodporu veličiny konkrétním hardwarem.

## SpO₂ a počet měření

Počet se připojí jako poznámka k průměru jen tehdy, pokud průměr a počet existují a jejich řetězce source jsou stejné. Samostatný řádek počtu pak zmizí. Příklad: Garmin průměr 95 % a Garmin počet 3 vytvoří průměr s poznámkou Počet měření: 3.

Při průměru Oura a počtu Garmin zůstane počet samostatným řádkem se značkou Garmin; nepřipíše se k průměru Oury. U průměru se ukáže pevný text o nočním měření Oury. Pro ostatní zdroje bez vhodného počtu aplikace výslovně říká, že z kolika hodnot průměr vznikl, neví. V obou případech má poznámka barvu varování.

Shoda zdroje není kontrola kladného počtu. Přímý syntetický count=0 nebo -1 se při shodě také připojí a varovný příznak se nenastaví. Kontrola zjišťuje přesné chování programu; neprokazuje, že podobná kombinace má smysl jako fyziologický výsledek. Stejně tak vlastní text aplikace o způsobu měření Oury není odbornou validací senzoru.

## Datum a jazyk

FormatWearableDayLabel používá kalendářní rok, měsíc a den vstupu a současného času telefonu. Z těchto polí vytvoří UTC půlnoci, aby rozdíl dnů neovlivnilo 23hodinové jarní datum. Nejprve nepřevádí vstup do zóny profilu.

Nulový rozdíl znamená lokalizované dnes, rozdíl jedna včera. Ostatní data včetně budoucích mají pevný formát d. m. bez roku. Null je lokalizované neznámé datum. Datum je datem denního podkladu, nikoli časem právě úspěšného stažení.

Názvy skupin a metrik, jejich jednotky a poznámky SpO₂ pocházejí z českých textů katalogu nebo modulu. Část okolních popisků má lokalizaci, celý přehled však nelze označit za úplně přeložený. Rozpis dnů předává číselný počet do lokalizace s pluralizací; testovací náhrada prokázala předání parametrů, nikoli vizuální podobu všech jazyků.

## Detail původu

Jen měřené řádky mají akci klepnutí. Spodní panel zobrazí název, již formátovanou hodnotu, značku zdroje a případnou poznámku. Nepřidává další síťový dotaz.

Text Jak hodnota vzniká se ukáže při nenull aggregation; předaný text se nepřekládá ani nepřepočítává. Kdo ji dodal rozepisuje mapu sources v jejím pořadí. Čísla znamenají počty dnů v celém načteném okně, ve kterých zdroj poskytl vybranou hodnotu metriky. Nejde o počty fyziologických vzorků použitých pro aktuální průměr.

Panel vždy připomíná výběr jednoho zdroje za den a možnost změnit prioritu. Tato věta se vztahuje k jedné metrice, nikoli k zákazu mít spánek z Oury a kroky z Garminu. Layout používá SafeArea a sloupec bez vlastní rolovací vrstvy; čitelnost dlouhého textu a zvětšeného písma čeká na vizuální ověření.

## Načítání, chyba a souběh

| Stav | Zobrazení sekce |
|---|---|
| Loading a dosud žádná odpověď | Kolečko. |
| Failed a dosud žádná odpověď, loading skončilo | Chyba s doporučením ověřit připojení a znovu obnovit. |
| Existuje dřívější odpověď, nový požadavek běží | Dosavadní seznam. |
| Existuje dřívější odpověď, nový požadavek selhal | Dosavadní seznam bez samostatné chyby této sekce. |
| Úspěšná nová odpověď | Přepíše dosavadní odpověď a vymaže failed/loading. |

Load zachytává chyby, takže jeho Future samo volajícímu neoznámí selhání. Kontrola mounted chrání zápis po odstranění widgetu, požadavek ale neruší. Přímé vyvolání load na již odstraněném stavu dokonce stále zahájí dotaz a pouze nepřevezme výsledek.

Načítání nemá vlastní pořadové ID. Ověřený sled: starý dotaz začne, nucený nový dotaz začne a vrátí 20 kroků, starý se dokončí s 10 kroky — stav skončí s 10. Ochrana cache před přepsáním novější položky nechrání tuto samostatnou proměnnou response. Ani samostatná kontrola generace účtu zde není; úplná izolace závisí na životním cyklu stránky a společných službách.

Sekce také nemá didUpdateWidget, který by automaticky reagoval na změnu days. Příští výslovné load použije novou hodnotu, pouhá změna konfigurace widgetu nové načtení nespustí.

Rodič při tažení nejprve případně načte a dosynchronizuje denní Health Connect, potom zavolá load(force:true). Selhání dřívějšího kroku může zabránit tomuto volání. Celý rodičovský průchod, živá karta a grafy mají vlastní navazující dokumentaci; 48 kontrol této sekce je nepokrývá.

## Důkaz a navazující kontrola

Ověřeny jsou třídění a podmínky řádků, prázdný poslední den, nula, neznámá metrika, rozpor missing, SpO₂ se stejným i odlišným zdrojem, datum, argumenty klienta, uchování po chybě, pořadí odpovědí a ukončení listeneru. Renderer, skutečná síť, přepnutí fyzického účtu a odborné posouzení neproběhly.

Historie doložila opravu shodného zdroje SpO₂ a kalendářního rozdílu dnů v září a následné doplnění lokalizovaných popisků. V čistopisu výše platí současná implementace; starší varianty uchovává interní časová osa.
