# IOB: výpočet z dávek a přestavba časové osy

[Technická příručka](README.md) · [Rovnice a význam IOB](../medicina/iob.md) · [Parametry podle času](iob-parametry.md) · [API kontrakt](../api/operace/iob.md) · [Úplná reference služby](../reference/backend/iob-timeline.md)

Služba `iob_service.py` má dva odlišné výstupy. Čistá funkce vypočítá IOB v jednom zadaném okamžiku přímo z dávek. Databázová část stejnou funkci opakovaně použije a uloží pětiminutovou časovou osu pro grafy a další historické zpracování. Aktuální serverový výpočet pro kalkulačku má vlastní dotaz na dávky a nemusí čekat, až bude časová osa přestavěna.

IOB je modelové zbývající množství účinku v U. Připojená hodnota CGM slouží jako související údaj časové osy; není vstupem rovnice IOB. Tato kapitola popisuje aktivní službu ve [snímku V1](../zmeny/vydani.md), včetně aktuálních omezení. Samostatný [odhad náběhu nanečisto](iob-nabeh.md) je jiná funkce.

## Které dávky funkce započítá

Databázový přepočet vybírá dávky jednoho účtu, s `is_deleted=false` a `is_prime=false`, nejdříve od začátku období minus nejdelší DIA. Explicitní podmínka `false` zde není totožná s „není true“: případné databázové `NULL` touto cestou neprojde. Volající čisté funkce musí tyto filtry zajistit sám.

Čistá `calculate_iob_at_time` přijímá také běžné objekty se stejnými atributy; sama neprovádí databázový dotaz. Za rychlý považuje typ `None` a přesné názvy `rapid`, `novorapid`, `humalog`, `apidra`, `fiasp`, `lispro`, `aspart` po převodu na malá písmena. Prázdný text, text s okolními mezerami, `long`, `slow` a `mixed` neprojdou. Podtyp a typ jsou dvě různé věci: `insulin_type=rapid` s podtypem `lyumjev` se počítá, ale samotný text `insulin_type=lyumjev` v tomto seznamu není. Analýza náběhu má pro typy vlastní širší seznam.

Pro každou způsobilou dávku se hledá podtyp v tomto pořadí:

1. Neprázdný podtyp uložený přímo u dávky.
2. Hodnota mapy per pod přesně shodným jménem inzulinu.
3. První rozpoznaný podřetězec názvu inzulinu.
4. Starší přesné rozpoznání ořezaného názvu Fiasp.
5. Výchozí NovoRapid.

Pořadí podřetězců je `fiasp`, `novorapid`, `novomix`, `humalog`, `lispro`, `apidra`, `glulisine`, `lyumjev`. Názvy s více rozpoznatelnými částmi mohou proto vybrat dřívější položku; například text obsahující „Lyumjev lispro“ rozpozná `lispro` jako Humalog. Rozpoznání `novomix` v názvu neznamená, že typ `mixed` prošel filtrem rychlých dávek.

Neplatný, ale neprázdný explicitní podtyp zablokuje pozdější rozpoznání názvu. Až číselný výběr parametrů jej nahradí NovoRapidem. Uložené číselné parametry podtypu se vyberou pro **čas výsledku**, nikoli čas původní dávky. Objekt historie poskytne tabulku přes `k_casu(t)`; přímá mapa se použije beze změny a chybějící parametr znamená kompatibilní tabulku před B7. Neznámý podtyp se hledá ve výchozím NovoRapidu dodané tabulky, a chybí-li i ten, v kompatibilní globální tabulce.

Budoucí dávky se vynechají. Dávka v přesném okamžiku podání má zbývající podíl jedna; v přesném konci DIA už není aktivní. Počet aktivních dávek se zvyšuje za každou způsobilou dávku uvnitř tohoto intervalu, i kdyby její částka byla nula. Čistý helper nezakazuje zápornou částku a nevyřazuje příznaky smazání nebo prostřiku. Nejde o veřejný validátor vstupu; test syntetických neplatných objektů dokládá právě tuto hranici odpovědnosti.

## Rovnice a kompatibilní konfigurace

Aktivní větev používá [exponenciální rovnici](../medicina/iob.md). Historický identifikátor `biexponential` zůstává názvem konfigurace a funkce. `IOB_MODEL` se při načtení modulu ořízne a převede na malá písmena; prázdná hodnota znamená tuto výchozí větev. Neprázdná hodnota mimo `biexponential` a `linear` zastaví import chybou. `linear` používá podíl `1−stáří/DIA` mezi počátkem a koncem; vrchol do této větve nevstupuje.

Konstanty načítané z `IOB_DIA` a `IOB_PEAK` jsou ve službě zachované, ale současný agregátor bere čísla z tabulky podtypů/osobního objektu, nikoli z těchto dvou konstant. Samotná změna těchto proměnných proto v této funkci nepřepne individuální DIA/vrchol. Text, který nejde převést na celé číslo, přitom může selhat již při importu. Dokumentace tím nedoporučuje měnit konfiguraci běžící instance.

Agregátor nejprve sečte nezaokrouhlené příspěvky všech dávek a výsledek zaokrouhlí na tři desetinná místa. Parametry nevaliduje znovu. Například přesná polovina DIA jako vrchol způsobí dělení nulou; běžná zapisovací cesta takové nastavení odmítá před uložením.

`insulin_acted_in_window` používá stejný agregátor na obou koncích okna, ale pro oba zafixuje jednu tabulku platnou na začátku. Přičte dávky podané v `(start, end]` a odečte koncové IOB. Sama navíc vyřadí prostřiky. Výsledek zaokrouhlí na tři místa a omezí zdola nulou. Podrobnosti využití při odhadu ISF jsou v [matematické příručce](../medicina/iob.md).

## Jeden databázový přepočet

`recalculate_iob_timeline` standardně vytvoří posledních 24 hodin do současnosti. Výslovný konec v budoucnosti zkrátí na aktuální čas. Při chybějícím objektu parametrů si načte historii účtu a použije její nejdelší DIA, včetně starších odvolaných řádků, pro předchozí dávkové okno.

Časové body začínají **přesně na dodaném začátku** a postupují po pěti minutách, dokud nepřekročí konec. Tento nejnižší helper nezaokrouhluje začátek na celé násobky pěti minut. Začátek 12:02:17 proto vytvoří i 12:07:17 a 12:12:17. Zaokrouhlení provádějí až některé nadřazené cesty.

Služba v jedné session načte dávky a CGM, smaže existující body daného uživatele v uzavřeném přepočítávaném okně, vytvoří všechny nové body a commitne. Každý bod obsahuje čas, IOB, počet aktivních dávek, volitelné CGM a text důvodu přepočtu. Chybějící dávky vytvoří nulovou osu; nejsou důvodem ponechat v okně předchozí nenulové výsledky. Obrácené časové meze zde nemají vlastní výjimku: prázdná smyčka může skončit nulovým počtem a commitem.

Po každých 200 vytvořených bodech služba uvolní řízení pomocí `asyncio.sleep(0)`. Párování CGM postupuje jedním ukazatelem, avšak výpočet IOB pro každý bod stále prochází dávky. Všechny výsledné body se před vložením drží v seznamu. Optimalizace CGM tedy není důkazem konstantní paměti nebo levného libovolně dlouhého přepočtu.

Tabulka sama nemá unikátní omezení dvojice uživatel/čas. Serializaci přepočtů zajišťuje společná vstupní brána v `recalc_invalidation`, která je používána routerem a háčky po změně dat. Její zámek a čekající požadavky jsou v paměti jednoho procesu; samotná služba `recalculate_iob_timeline` si zámek nebere. Přímé souběžné volání či více procesů proto nelze pokládat za chráněné stejnou databázovou garancí.

## Co přesně se připojuje jako CGM

CGM dotaz vybírá všechny záznamy účtu v časovém okně a řadí je podle timestampu. V této službě **nefiltruje** smazání, kalibrace, `mock`, příznak kvality ani rodinu zdroje. Připojené CGM tedy nemá stejná pravidla jako očištěný vstup modelu A nebo vybraný zdroj hlavního přehledu.

Pro každý bod se hledá nejbližší hodnota do vzdálenosti 7,5 minuty včetně; při obyčejné rovnosti vzdáleností zůstává dřívější řádek. Není-li vybraná hodnota dostatečně blízko, uloží se `NULL`. Dotaz nemá rozšíření ±7,5 minuty za okraje požadovaného období, takže hraniční bod nemůže využít blízké CGM těsně mimo období.

Aktuální algoritmus má omezení při dvou sousedních CGM záznamech se shodným timestampem. Posune ukazatel jen tehdy, když je další záznam přísně blíž. Druhý záznam stejného času tuto podmínku nikdy nesplní a ukazatel může zůstat před pozdějšími daty. Syntetický příklad se dvěma body v čase 12:00 a dalšími v 12:05 a 12:10 proto připojil starou hodnotu a nakonec `NULL`, i když novější body existovaly. Výběr prvního záznamu mezi stejnými časy navíc nemá vlastní druhotné řazení. Toto omezení se týká připojeného CGM; nemění samotný součet IOB z dávek.

## Plný přepočet, nové dávky a kotva

| Cesta | Začátek a rozsah |
|---|---|
| Přímé okno | Dodaný začátek, standardně posledních 24 hodin. Samotná služba nemá globální dolní limit. |
| Plný přepočet | Dodaný začátek, nebo nejstarší nesmazaná neprostřiková dávka účtu nejvýše v současnosti. Začátek zaokrouhlí dolů na pět minut. |
| Po nových dávkách | Nejstarší nový čas po sjednocení naivního UTC, omezený mezi současnost a 90 dnů zpět. Hledá kotvu; bez ní začne 24 hodin před tímto časem, znovu omezí a zaokrouhlí dolů. |

Plná cesta při hledání nejstarší dávky neomezuje rychlý typ. Starý bazální záznam tak může určit rozsáhlé okno, i když se sám do hodnoty IOB nezapočítá. Bez dávky a bez výslovného začátku vrátí nulu, aniž by zavolala základní přepočet nebo smazala starou časovou osu.

API validuje výslovně dodaný začátek plného přepočtu proti 400 dnům, ale chybějící začátek zůstává `None`. Služba následně vybere skutečně nejstarší dávku bez 400denního omezení. **Číslo 400 proto není všeobecnou zárukou maximální délky plného přepočtu.** Tato větev byla ověřena se syntetickou starou dávkou a záznamníkem volání; rozsáhlá skutečná historie se nepřepočítávala.

Kotva znamená pět po sobě jdoucích existujících bodů na přesné pětiminutové mřížce před nejstarší novou dávkou. Hledá se zpětně nejvýše 72 hodin, po jednom SQL dotazu na každý čas. Při pěti shodách vrátí nejstarší čas této pětice. Chybějící bod počítadlo vynuluje. Kontroluje se pouze existence řádku, nikoli správnost jeho IOB, verze parametrů, zdroj dávek nebo CGM. Slovo „spolehlivá kotva“ v komentáři tak neznamená nové numerické ověření dřívějších výsledků.

Po omezení na 90 dnů ještě následuje zaokrouhlení dolů. Výsledný začátek tak může ležet necelých pět minut před přesnou hranicí 90 dnů. Budoucí nové dávky nastaví rozhodný čas na současnost; bez kotvy se zpracuje posledních 24 hodin. Prázdný seznam nových časů skončí bez přepočtu.

## Návaznosti a interpretace stavu

Kalkulačka počítá aktuální IOB přímo ze serverových dávek a osobní sady, výsledek pak vrací zaokrouhlený na dvě místa. Přehled dávek spojených s jídlem používá stejný agregátor nad vybranou podmnožinou. Při tvorbě jídelního protokolu je dostupný i přímý výpočet v čase jídla, který vynechá dávky přiřazené právě tomuto jídlu. Různé vstupní množiny proto mohou dát různá čísla, aniž by šlo o jinou rovnici.

API přepočtu odpovídá `202` se stavem `started` nebo `queued`. Přijetí požadavku nedokládá dokončení. Úloha na pozadí používá vlastní databázovou session; společná brána zaznamená chybu a vrací interní `error`. Požadavek přijatý během běhu se sloučí podle nejčasnějšího začátku a zpracuje později. Nejde o trvalou databázovou frontu a horní mez jednotlivého čekajícího okna se samostatně neuchovává.

`GET /api/v1/iob/timeline` čte uložené body za požadovaných 1–168 hodin, standardně 24. Sám nepřepočítává, nevrací verzi zdrojových dat ani stav čekající úlohy. Dotaz má dolní časovou mez, nikoli horní omezení současností. Prázdná odpověď znamená absenci vybraných uložených bodů, ne nezávislý důkaz nulového aktivního inzulinu.

## Rozsah ověření

61 kontrol vykonalo původní funkce a původní SQL nad samostatnou SQLite databází pouze v paměti. Pro vstupní dávky a CGM byly výslovně použity minimální testovací modely, pro výstup původní `IOBTimeline`; adaptér obnovoval UTC z SQLite časů. Ověřeny byly číselné a časové hranice, přednost podtypů, filtrování dávek, oddělení účtů, přestavba a commit, CGM duplicity a hranice oken. U plného a přírůstkového obalu nahradil vlastní tvorbu dlouhé osy záznamník parametrů volání. Skutečná produkční databáze, HTTP, procesové zámky a klinické údaje použity nebyly.

[Úplný průchod API IOB](../api/iob.md) popisuje přednost seznamu nových dávek, ztrátu explicitního konce při zařazení do čekajícího souhrnu a přesný rozdíl validace začátku/konce.

[Navazující přepočty po změnách](prepocty-po-zmenach.md) popisují úplný mechanismus společné fronty, limity kol a následnou obnovu protokolů jídel.

[Rozpoznání a ukládání vazeb dávky](parovani-davek.md) určuje podtyp a přiřazení jídlu. Výpočet celkového IOB a přiřazené podmnožiny mají společný vzorec, ale odlišné množiny vstupů.

Mobilní protějšek a odlišný výběr parametrů historických grafů popisuje [Aktivní inzulin v telefonu](iob-mobil.md).
