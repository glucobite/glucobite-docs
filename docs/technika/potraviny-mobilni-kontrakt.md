# Mobilní kontrakt veřejných potravin

[Technika](README.md) · [Reference původních 16 symbolů](../reference/mobile/potraviny-klient.md) · [Výživové hodnoty](vyziva-mobilni-jadro.md) · [Rychlé přidání](rychle-pridani.md)

FoodApiClient zprostředkuje tři čtecí operace veřejné databáze. Je registrován se sdíleným Dio klientem; používají jej hledání a skener. Vlastní katalog a jídelní záznamy vznikají až v navazujícím průchodu. Serverové ID PublicFood není místní ID předlohy jídla.

## Požadavky a chyby

| Metoda | Cesta pod /api/v1/foods | Parametry a výsledek | Chyby |
|---|---|---|---|
| lookupBarcode | /barcode/{barcode} | Kód přímo v cestě; PublicFood nebo null | Pouze Dio 404 se mění na null |
| searchFoods | /search | q a limit, výchozí limit 20; FoodSearchResult | I 404 se propaguje jako chyba |
| getFoodDetail | /{id} | ID přímo v cestě; PublicFood | Chyby se propagují |

Hledání a čárový kód nastaví receiveTimeout na 15 sekund. Nejde o vlastní celkový limit celé operace. Detail vlastní timeout nenastavuje a dědí konfiguraci sdíleného klienta.

Tato vrstva neprovádí trim dotazu ani kódu, nekontroluje kladnost ID nebo rozsah limitu a v interpolaci kódu sama neprovádí URI kódování. Úspěšná odpověď musí obsahovat mapové tělo; null tělo selže. Přihlášení, opakování a offline cache zde nejsou implementovány a musí se posuzovat v okolní vrstvě.

## Veřejná potravina

Model nese původní a český název, značku, kód, serverové ID, zdroj a jeho ID, důvěru, kategorii, doporučenou gramáž a její popis. Výživové údaje na 100 g jsou sacharidy, tuk, bílkoviny, energie v kcal, vláknina a cukry. Každý může být neznámý.

Výchozí source je off, confidence C a needsRefresh false. Chybějící name při parsování dostane „?“. DisplayName používá nameCz ?? name nezávisle na jazyku rozhraní. Přítomný prázdný český název proto může vytvořit prázdný nadpis.

CarbsIncludeFiber má tři stavy: true, false a null. Null nedokazuje nezahrnutí vlákniny. CarbsNote je volitelný text serveru. NeedsRefresh je příznak žádosti o nové ověření; samotný tento model žádný další dotaz nevykonává a nevyřazuje hodnoty. Postup vyhledávání a cache musí příznak použít.

Hlavní textová a číselná pole mají přísné převody typu. Chybný typ může shodit parsování celé položky; čísla se pouze převádějí na double a neověřuje se jejich nezápornost nebo konečnost. Tolerantní jsou zde zejména dva nové příznaky: carbs_include_fiber přijme bool, jinak null; carbs_note přijme String, jinak null. Needs_refresh platí pouze při hodnotě == true.

## Přepočet na gramáž

CarbsForPortion a macrosForPortion počítají známou hodnotu na 100 g × zadané gramy / 100. Neznámá hodnota zůstane null. Helpery nezaokrouhlují, nehlídají kladnost porce ani konzistenci maker s hmotností.

Mapa maker obsahuje carbs, fat, protein, energy a fiber. Cukry se sice v PublicFood uchovávají, ale tato mapa je nevrací. Energie se nedopočítává ze sacharidů, tuku a bílkovin. Příklad: 20 g sacharidů na 100 g a porce 150 g znamenají 30 g sacharidů; chybějící energie zůstane neznámá.

Zobrazení maker a pozdější očištění do NutritionValues jsou samostatné kroky. Přímý výpočet PublicFood tedy nemá stejnou validaci jako [platneCislo](vyziva-mobilni-jadro.md).

## Výsledek hledání

FoodSearchResult nese results, total a sources. Chybějící seznamy jsou prázdné, chybějící total je 0. Total se neodvozuje z délky výsledků a nemusí jí být roven.

Každá položka results se musí převést na mapu a pak PublicFood. Poškozená položka se nepřeskočí a může odmítnout celou odpověď. Sources pouze volá toString i na null nebo číslo; nejde o ověřený výčet podporovaných poskytovatelů.

## Doložení

Původních 16 karet doplňují dva helpery 503 U7-1b popsané u [skeneru](skener-potravin.md); celkem 18 symbolů. Je součástí 93 kontrol s původním nutričním jádrem; ověřeny jsou parametry GET, rozdíl 404, null těla, typy, přepočty a metadata. Síťové odpovědi byly paměťové a řízené. To neprokazuje dostupnost cizí databáze, správnost etikety ani současnou odpověď nasazeného serveru.

Git dokládá původ veřejného klienta v dubnovém průchodu skeneru a vyhledávání a následné doplnění příznaků a výživy v září. Aktuální nasazení a instalaci určuje společná [matice vydání](../zmeny/vydani.md), nikoli samotná přítomnost klienta.

[Úplná karta potraviny](karta-potraviny.md) dokládá, jak se PublicFood přepočte, očistí, uloží a vrátí do živé obrazovky.

[Skener a lokální záloha](skener-potravin.md) doplňují kontrakt o nový helper 503 U7. Předchozích 16 funkcí klienta je k15.10. znovu porovnáno; starší ověření zůstává označeno původním zdrojem.

[Serverové vyhledávání](potraviny-server.md) vysvětluje, proč total nemusí odpovídat počtu výsledků a proč odpověď neprokazuje dokončené uložení.

## Důvod neúplného hledání

FoodSearchResult obsahuje nezávislé sourceUnavailable a nullable sourceUnavailableReason. První je true jen při JSON hodnotě true. Druhé přebírá reason jen při typu String a zachová jeho obsah včetně mezer či neznámé hodnoty. Konstruktor důvod výchozím nastavením ponechá null. Model z důvodu sám neodvozuje příznak; reason=off_rate_limited bez source_unavailable=true proto ještě neaktivuje odpovídající větev zobrazení. Mobilní konstanta kDuvodOmezovacHledani má přesně off_rate_limited. [Výběr textu a stav obrazovky](hledani-potravin-mobil.md).
