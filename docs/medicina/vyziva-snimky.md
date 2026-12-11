# Nutriční snímek a součet za den

**Výpočtové identity:** `CALC-NUTRITION-SNAPSHOT` — Pět živin za snědenou porci; `CALC-NUTRITION-DAY` — Součty známých živin a úplnost za kalendářní den.

[Matematická příručka](README.md) · [Statistiky pro uživatele](../uzivatel/statistiky.md) · [Technické souvislosti](../technika/vyziva-a-zaznamy.md) · [Zdrojové funkce](../reference/backend/vyziva-snimky.md)

Nutriční snímek zaznamenává sacharidy, energii, bílkoviny, tuky a vlákninu za skutečně snědené množství. Sacharidy a další hmotnostní živiny se ukládají v gramech, energie v kcal. Je to historický podklad pro přehled výživy; tento modul nepřidává člen do navrhované inzulinové dávky.

## Přepočet předlohy na snědené množství

Pro shodnou jednotku platí poměr f = snědené množství / výchozí katalogové množství. Každá známá živina ve snímku je katalogová hodnota × f, zaokrouhlená na tři desetinná místa. Není-li známá původní živina, zůstává neznámá i ve výsledku. Server vyžaduje obě množství konečná a kladná. Mobilní helper nekonečno porce samostatně neodmítá; jeho přesné meze jsou uvedeny níže. Jednotky se porovnávají bez okolních mezer a bez ohledu na velikost písmen.

Příklad: předloha 100 g má 40 g sacharidů, 200 kcal, 10 g bílkovin, neznámý tuk a 0 g vlákniny. Pro 150 g je snímek 60 g sacharidů, 300 kcal, 15 g bílkovin, neznámý tuk a 0 g vlákniny. Pro jeden kus se tento přepočet nepoužije, protože jednotky se liší. Helper neodvozuje převod kusů z portion_grams.

Pokud klient pošle alespoň jednu nutriční hodnotu, použije se celý jeho snímek za snědenou porci. Chybějící ostatní hodnoty se nedoplní z katalogu. Výslovné null je vědomě neznámá hodnota; nula je známá nula. Zdroj client a čas snímku mohou existovat i při všech neznámých hodnotách.

## Oprava minulého záznamu

Při změně množství se stejnou jednotkou se platný uložený snímek násobí poměrem nové porce / původní porce, opět se zaokrouhlením na tři desetinná místa. Zdroj a původní čas se nemění. Současná opravená předloha nemá přednost před tímto historickým snímkem.

Jiná jednotka nebo chybějící starý snímek vyžaduje nový dopočet z aktuální aktivní předlohy. Pokud jej nelze provést, aplikace uloží neznámé hodnoty. Opakování jídla přes serverovou operaci duplicate kopíruje původní snímek a jeho čas do nové události.

## Souhrn jednotlivé živiny

Ze všech událostí vybraného dne se pro každou živinu samostatně sečtou konečné nezáporné hodnoty. Záporné, neplatné nebo chybějící hodnoty se považují za neznámé. Součet známé části se zaokrouhlí na jedno desetinné místo.

| Stav vstupu pro jednu živinu | Součet | Známé / neznámé | Úplnost |
|---|---|---|---|
| 10 g a 20 g | 30,0 g | 2 / 0 | ano |
| 10 g a neznámá hodnota | 10,0 g | 1 / 1 | ne |
| 0 g a neznámá hodnota | 0,0 g | 1 / 1 | ne |
| Dvě neznámé hodnoty | null | 0 / 2 | ne |
| Žádné zapsané jídlo | null | 0 / 0 | ano |

Poslední případ je důležitý pro výklad: příznak úplnosti prázdného seznamu neznamená prokázaný nulový příjem za den. Popisuje pouze to, že v prázdném seznamu nejsou žádná jídla s chybějícím údajem. Stejně tak neúplný součet je součtem známých položek, nikoli odhadem celé skutečné konzumace.

fully_known_count počítá jen události se všemi pěti známými živinami. Serverové celkové is_complete je pravdivé pouze tehdy, mají-li všechny živiny nulový počet neznámých příspěvků. Jedna živina může být úplná a jiná ne.

## Co přesně znamená den

GET /statistics/nutrition/day používá kalendářní datum a zónu pacienta. Začátek zahrne, konec na půlnoci dalšího dne už nezahrne. Přechod na letní čas tedy nepřidá nebo nevynechá jídlo jen kvůli použití pevného 24hodinového okna. Odpověď obsahuje zónu, kterou server skutečně použil. Smazané a cizí události jsou vyloučeny SQL dotazem.

## Meze a ověření

Validace snímku stanoví vlastní technické stropy 20000 g na jednotlivou hmotnostní živinu a 100000 kcal. Nejde o doporučenou spotřebu ani kontrolu pravdivosti údajů. Tento výpočet sám neporovnává součet maker s hmotností a neověřuje energetickou konzistenci.

Dne 9. října 2026 prošlo 56 kontrol původních schémat, nutričních funkcí, rozhodování při opravě a dotazu denního souhrnu. Obsahovaly i 23hodinový a 25hodinový den v Europe/Prague, přesné časové hranice a odlišení nuly od neznámé hodnoty. Použita byla vymyšlená data a minimální SQLite tabulka; nešlo o skutečný HTTP požadavek, telefon ani odborné posouzení výživy.


## Mobilní větev a shoda výsledků

[Mobilní výživové jádro](../technika/vyziva-mobilni-jadro.md) má samostatně doložených 45 symbolů. Jeho denní součet musí dostat záznamy již vybrané podle účtu a dne; sám filtruje pouze smazané. Místní hranice dne používají kalendářní půlnoci, takže se rovněž přizpůsobí změně času.

Mobilní model přijatého souhrnu odvozuje úplnost z fully_known_count == meal_count. Serverové is_complete, datum a pásmo z odpovědi nepřebírá. Chybějící jednotlivá mapa živiny se může změnit na null s počty 0/0, takže samotné parsování nezaručuje vnitřní konzistenci souhrnu.

Zaokrouhlení obou jazyků není zcela stejné. Ověřený přepočet 1,2345 při poměru 1 dal v Dart 1,235 a v Python 1,234; denní součet 0,25 dal 0,3 a 0,2. Mobilní normalizace odmítne číselný text „10“, zatímco serverový helper jej přečte. Mobilní přímý helper také neodmítá nekonečnou porci stejným způsobem jako server. Běžné formuláře mají další validaci a tyto přímé syntetické vstupy nedokládají průchod obrazovkou.

Mobilní jádro a klient potravin prošly společně 93 izolovanými kontrolami; dalších šest původních Python kontrol doložilo právě rozdíly obou stran. Nejde o opakované přičtení dřívějších 56 serverových kontrol ani o odborné posouzení výživy.

[Volba zdroje denní karty](../technika/karta-vyzivy-dne.md) má vlastní meze úplnosti: místní limit 500, volbu podle chybějícího ID a čekající opravy. Úplnost živin zahrnutých jídel není potvrzení úplnosti všech událostí dne.
