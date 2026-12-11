# Celá karta návrhu dávky k jídlu

**Výpočtová identita:** `CALC-MEAL-CARD-DISPLAY-EQUATION` — Text zobrazovaného rozpisu a přiřazení pojistek k záložce.

[Technika](README.md) · [Uživatelský průchod](../uzivatel/karta-navrhu.md) · [Řízení kalkulačky](kalkulacka-rizeni.md) · [Datový kontrakt](kalkulacka-mobilni-kontrakt.md) · [Reference](../reference/mobile/karta-navrhu.md)

MealInsightCard je dolní karta otevřená pro konkrétní jídlo. Zobrazuje serverový návrh nebo důvod, proč číslo nemůže nabídnout. Výpočet spouští přes BolusCalculatorCubit. Potvrzení předá přijetí serveru, uloží pomocnou místní vazbu a zavolá rodiče; skutečná injekce se zaznamenává samostatně.

Celý současný soubor má 157 popsaných symbolů; předání do ručního formuláře popisuje [samostatná reference](../reference/mobile/rucni-zapis-davky.md). Karty předvýběru jsou v [předání a označení AI](../reference/mobile/u8-predvyber-a-karta.md), další části v této referenci a [ovládání rozpisu](../reference/mobile/rozpis-davky.md). Nových 83 kontrol vykonalo vybrané původní helpery, rovnici v minimálním stromu, stav záložky, historii a potvrzovací vazbu. Celý Flutter strom, navigace a fyzický telefon byly kontrolovány pouze ze zdroje. Platnost vydání stanoví [samostatná matice](../zmeny/vydani.md).

## Otevření, identita a rozměry

show vytváří nový BolusCalculatorCubit z API a dvou místních DAO. Hned zavolá loadSuggestion s mealId, portions, volitelnými sacharidy a UUID již zapsaného jídla. Kartu vloží do BlocProvider, který spravuje životnost Cubitu.

| Parametr | Odpovědnost |
|---|---|
| mealId | Serverové ID pro kalkulačku |
| localMealId | Místní ID pro vyhledání výskytů |
| mealName | Název hlavičky a názvové shody historie |
| portions, portionUnit | Zadané množství a jeho popisek |
| mealTime | Čas jídla pro navazující připomínku |
| mealEventLocalUuid | Vyloučení právě zapsaného výskytu, USDA a vazba připomínky |
| vcetneVlakniny | Výslovné upozornění na USDA sacharidy |
| onConfirm(double) | Předání zvoleného čísla rodiči; některé beznávrhové akce předávají 0 |
| onCancel | Oznámení zrušení rodiči |

otevritList používá showModalBottomSheet s isScrollControlled=true, isDismissible=true a enableDrag=false. Obsah má SafeArea bez horního okraje, posuvník, nejvýše 92%výšky a spodní odsazení podle klávesnice. PopScope zakáže běžné opuštění při Ready.potvrzuji. Přesné chování všech způsobů zavření nebylo ověřeno renderem.

## Stavový rozcestník

| Stav Cubitu | Hlavní obsah a akce |
|---|---|
| Initial / Loading | Název, porce, spinner |
| Ready | Historie, měření/IOB, dávka, vysvětlení, přijmout/zrušit |
| EatCarbs | Gramy a důvod, „Jíst bez inzulínu“, zrušit |
| GlukometrKonflikt | Obě hodnoty/časy, glukometr nebo CGM, zrušit nebo záznam bez dávky |
| StaleCgm | Poslední známá hodnota/stáří, IOB, vysvětlení čerstvosti, inline historie |
| IobUnsynced | Nesladěné dávky/IOB a důvod, inline historie |
| NoData | Zpráva, co doplnit, důvody historie, inline historie |
| Error | Chyba, zrušit nebo „Uložit jídlo i tak“ |

Ready a EatCarbs obaluje hlídač rozporu ISF. U Ready při potvrzování nedostane nový rozpor; po úpravě profilu volá prepocitat. Profilová změna proto navazuje na nový jídelní výpočet, nikoli na místní přepis serverového čísla.

Zvláštní fallback Ready bez suggestedDose i bez obou map zobrazí pouze vysvětlení a Zavřít. Není totožný s NoData, jehož akce může předat rodiči onConfirm(0).

## Co vidí uživatel ve výsledku

Hlavička vypíše název a množství na jedno desetinné místo. Pokud je explicitní USDA flag nebo UUID v UsdaVlakninaRegistr, přidá výraznou poznámku o sacharidech včetně vlákniny. Registr uchovává posledních 50 označených UUID, opakované označení obnoví pořadí; neukládá se na disk a není oddělený podle účtu. Samotné upozornění číslo sacharidů nemění.

Je-li součástí odpovědi history, karta ukáže počet, známou úspěšnost nebo „nevyhodnoceno“, oddělený počet nehodnotitelných a případně průměrný vrchol/čas. Samostatné „Historické výskyty“ otevírají místní historii. Serverový souhrn protokolů a místní události jsou dva odlišné zdroje.

Glykémie ze senzoru má trendovou šipku. Ruční původ má výrazný box s časem a vysvětlením chybějícího trendu. Karta ukazuje současný IOB, případná upozornění na neznámé pero a nenačtené parametry IOB. Korekční upozornění se vkládá jen při kladné korekční složce; jeho vlastní komponenta řeší další podmínky zobrazení.

Příznak confidence je zobrazen jako „Spolehlivé“, „Orientační — ověřte“ nebo „Omezené“. Tyto popisky jsou interní označení aplikace; nejsou kalibrovanou pravděpodobností nebo odborným potvrzením dávky.

## Záložky a hlavní číslo

Přepínač „Z historie“ / „Z gramů“ vzniká pouze tehdy, když existují obě mapy návrhu. Aktivní záložka se určuje v pořadí:

1. Jediná dostupná větev.
2. Dřívější klepnutí uživatele v této kartě.
3. Platný primary_source od serveru.
4. Zpětně kompatibilní odhad podle nejbližšího čísla.

Při stejné číselné vzdálenosti starý odhad upřednostní historii. Lokální _VolbaZalozky uchovává skutečné klepnutí, takže shodná čísla obou větví volbu neztratí.

Klepnutí na záložku převezme její pole **dose**, nikoli top-level suggested_dose. Chybějící číslo ponechá původní editedDose. Během potvrzování callback nic neprovede. Záložka sama nevolá znovu server.

Velké číslo je editedDose na jedno místo. Informativní historie s malým počtem podání a záporná historická potřeba jsou samostatné popisky; záporný text není automatická výzva jíst sacharidy. Nanečisto počítaný historieNovyZaklad se na kartě neukazuje, i když je stále součástí odpovědi.

## Nula, strop a „Na pero“

Text „0 U — další inzulin není potřeba“ se ukáže při noMoreInsulinNeeded, abs(editedDose)<0,05 a současně nikoli na stropu IOB. Použije trimovaný serverový důvod nebo českou náhradu.

Nula z IOB stropu má jiný význam a jiný důvod. Box stropu patří primární větvi; u vedlejší větve může zůstat obecné upozornění na vysoký IOB, které se nesmí vydávat za její vlastní číselný zásah.

„Na pero“ používá připravený text serveru. Při obou větvích vybere odpovídající řádek, při jedné preferuje hlavní. NaPero.patriK musí odpovídat aktuálně zobrazené dávce; ruční změna může řádek skrýt. Při naStrope se potlačí. Zobrazené zaokrouhlení na pero samo nenahradí editedDose odesílané při potvrzení.

## Zásahy a odstranění duplicit

DoseLimitedInfo.changed rozhoduje podle severity, takže box může být přítomný i pro upozornění bez numerické změny. critical je červený strop, warning oranžové upozornění, ostatní závažnosti mají styl úpravy. Původní→konečné číslo se zobrazí pouze při známých koncích, změně>0,049U a pokud se nemá skrýt předG2.

Drobný seznam odstraňuje prázdné texty, přesnou shodu s dose_limited.message a při IOB boxu také jeho text a známé české/anglické prefixy kombinovaného IOB. Nejde o obecnou deduplikaci: jiné duplicity či okrajové mezery zůstávají. Shoda hlavní zprávy se odstraňuje i při severity=none; nekonzistentní odpověď tak může přijít o samostatný řádek. Současný serverový výskyt takové nekonzistence tato kapitola neprokazuje.

U vedlejší větve se samostatně převezme neprázdné tdd40_warning. Jeho hodnotu karta znovu nepočítá.

## Sbalení a přesný rozpis

Doložené sestavení APK1.29.0+39 obsahuje přepínač „Zobrazit výpočet“ / „Skrýt výpočet“. Výchozí místní volbu a životnost konkrétního rozbalení rozebírá [rozpis dávky](rozpis-davky.md). Sestavení není dokladem instalace a tato funkce nepatří do starší instalace 1.28.

Sbalení schová podrobné jídlo, úpravy a rovnici. Hlavní číslo, příslušná varování, „Na pero“, pojistky a kladný prebolus zůstávají. Navazující U6-F1 navíc ponechává dostupný popis ISF a týdenní změnu mimo schované podrobnosti. ISF se ukáže jen pokud popis skutečně existuje; „vždy vidět“ neznamená vytvoření chybějícího údaje.

Pro gramovou větev je základ rozpisu carbs_grams/icr při známých číslech a icr>0; jinak použije breakdown.mealDose nebo 0. Historická větev používá breakdown.mealDose nebo 0. Následují společné correction, trendAdjustment a iobAdjustment. Nápověda IOB dá přednost známému matched>0,1 před free>0,1.

Guardrails se přiřazují primární větvi. Musí mít oba konce a abs změny>0,049U; pořadí a neznámé nenulové události se zachovají. Vedlejší záložce se cizí zásahy nepřipisují.

Před odkrytím G2 jeho vlastní řádek ukáže jen konec „→Y U“. U předchozích kroků se schovají oba konce v nápovědě, ale jejich rozdíl zůstane viditelný. Po odkrytí se doplní číselné vysvětlení; editedDose zůstává stejné.

Rovnice pracuje se zobrazovanými zaokrouhlenými složkami. Základ i každý přidaný krok zaokrouhlí na 0,1U; korekci, trend a IOB zahrne při abs>0,049, guardrail delta vždy. Průběžně zaokrouhluje součet. Rozdíl vůči editedDose menší než 0,05U považuje za shodu.

Při neshodě ukáže vlastní součet a větu o platnosti doporučené dávky. Kód sám nedokazuje, že příčinou je pouze zaokrouhlení; může jít také o chybějící kroky vedlejší větve nebo změněné číslo. Technická dokumentace proto nepřebírá text UI jako důkaz příčiny.

Starý G6 má zachovaný popisek pro čtení historických dat a je označen jako zrušený. Jeho přítomnost v mapě popisků neznamená aktivní pravidlo nových výpočtů.

## Informativní bannery a pozdní vzestup

Ready může doplnit nedávnou léčbu hypoglykémie, recovery a nemoc. Dávku tyto bannery v této kartě nepřepočítávají. Zavření recovery banneru mění jen místní stav.

Pozdní vzestup se ukáže při detected=true. Text rozlišuje ruční zadání, společné zadání/měření a četnost; přidá známý čas, případnou druhou dávku a sdílené vysvětlení jejího původu. Druhá dávka se zde neodvozuje z ručního prohlášení.

Po úspěšném přijetí lze otevřít dialog připomínky, pokud je pozdní vzestup detected a má čas. Číslo druhé dávky není podmínkou. Předává se původní čas jídla, jeho UUID, porce, název a kontext měření/IOB. Datum zachycení a mealCreatedAt se v tomto místě vytvářejí při potvrzení; nejsou automaticky totožné s historickým časem jídla.

## Potvrzení a místní vazba

Nová akce **Zapsat dávku ručně** má [vlastní výklad předvyplnění a uložení](rucni-zapis-davky.md). Přijetí používá stejný helper, místní injekce ale vzniká až po Uložit v samostatném formuláři.

~~~mermaid
sequenceDiagram
  participant U as Uživatel
  participant K as Karta
  participant C as Cubit
  participant P as Místní preference
  participant R as Rodičovský průchod
  U->>K: Přijmout doporučení
  K->>C: confirmDose a revalidace
  C-->>K: Původní přijatý návrh nebo null
  K->>K: Kontrola Cubitu a route
  K->>P: pending ID
  K->>P: pending čas
  K->>K: Závěrečná kontrola
  K->>R: onConfirm se zachyceným editedDose
~~~

Před a po načtení prefs se kontroluje otevřený Cubit a platnost karty, ale mezi dvěma setInt žádná další kontrola není. Pár ID/čas se nezapisuje atomicky. Pokud route přestane platit během prvního zápisu, může proběhnout i druhý, i když helper nakonec vrátí null. Při chybě druhého zápisu zůstane jen nové ID. Bool false z prefs se ignoruje. FIND-D3-391.

Po serverovém úspěchu chyba prefs sama přijetí nezruší; helper ji zaloguje a vrátí accepted, pokud karta stále platí. Pomocná vazba proto není stejně silný důkaz jako odpověď serveru a může chybět.

Po návratu accepted společná _prijmout volá Navigator.pop a onConfirm se zachyceným editedDose. Při volbě Zapsat dávku ručně poté otevře předvyplněný formulář přes dříve zachycený navigátor; jinak zachová běžnou hlášku o přijetí. Nečeká na případnou asynchronní implementaci callbacku. Následné hlášky o přijetí či uložení proto nenahrazují kontrolu skutečného následného zápisu.

_kartaPlati používá mounted a ModalRoute.isActive. Podle místního kódu Flutteru může být route active i pod jinou stránkou; isCurrent je odlišná podmínka. Tlačítko historie nemá disable podle potvrzuji. Vzniká tedy staticky doložené riziko otevření historie během potvrzení a následného pop jiné horní route. Nebylo reprodukováno skutečným Flutter průchodem; FIND-D3-393 vede tento rozdíl důkazu výslovně.

## Historie přímo z karty

Místní historie hledá pouze v posledních 500 událostech telefonu. Společný helper vyřadí právě zapsané UUID a vrací nejprve shody identity, potom další shody názvu. Každá skupina je seřazená od nejnovější, celý výsledek není jeden společný chronologický seznam.

Inline sekce ukazuje první 3 řádky, ale počet uvádí ze všech nalezených shod. Carousel následně zobrazí nejvýše 5. Tlačítko „Zobrazit vše(N) s grafem“ při N>5 tento limit nemění; FIND-D3-390.

Obě historie drží Future vytvořené v initState a samy je po návratu z detailu nebo změně widgetu neobnoví. Vykreslení neřeší hasError: po dokončení použije data??[]. Chyba databáze tak může vypadat jako žádné výskyty nebo nedostupná historie. FIND-D3-392. Prázdná karta proto sama nedokládá absenci záznamů.

Štítek „podle názvu“ rozlišuje pomocnou shodu od identity. Může jít o jinou potravinu stejného jména. Graf jednoho řádku otevírá MealOccurrencePage; carousel používá MealOccurrenceView a vlastní stránkovací controller. Tyto návazné velké komponenty mají samostatný rozsah dokumentace.

## Bez čísla a návrat

„Jíst bez inzulínu“, „Zaznamenat jídlo bez dávky“ a obdobné beznávrhové akce zavřou kartu a volají onConfirm(0), bez serverového confirm. Nula v callbacku znamená variantu průchodu; není sama medicínským závěrem „další inzulin není potřeba“.

MissingInputsBox překládá známé potřeby ICR, ISF, sacharidů a historie do odrážek. Neznámé kódy nemají vlastní text. Odkaz do profilu existuje jen pro ICR/ISF, router se získá před zavřením karty a potom otevře /profile. Po návratu se nový návrh sám nevytvoří touto komponentou.

Pevné starší texty některých fallbacků zmiňují 3 úspěšné záznamy. Skutečná nabídka historie závisí na aktuálním serverovém výběru, použitelnosti a IOB skupině; autoritativní výklad obsahuje [historie a její důvody](historie-jidla-a-nabidka.md).

## Doložení

83 kontrol prvního skutečného běhu prošlo. Číselné a stavové helpery, lokální historie a posloupnost preference byly vykonány s výslovnými náhradami. Závislosti Cubitu/DTO jsou původní, ale jejich okolí je paměťové; celé dřívější testy se znovu nepočítají. Navigační riziko vychází z obou zdrojů aplikace a místního Flutter SDK, nikoli z telefonního testu.

Úplná reference obsahuje také vizuální větve a všechny vlastní callbacky. Jejich významová kontrola neznamená ověření pixelů, velikostí písma, klávesnice nebo chování skutečného zařízení.

[Celý volající průchod rychlého přidání](rychle-pridani.md) dokládá zachycený snímek, společné UUID a ignorování jednotek v onConfirm při zápisu jídla.


## Tlačítko rozpisu a formát nuly

Současný zdroj používá obrysové tlačítko s barvou onPrimaryContainer. Čtyři typy číselných řádků — korekce, trend, IOB a rozdíl pojistky — používají textHodnotyRadkuRozpisu s jazykem obrazovky. Po zaokrouhlení na jedno místo vypíše nulu bez znaménka jako 0,0 pro český jazyk a 0.0 pro en; platí i pro−0.0 nebo−0.03. Strojový double.parse pro rozpoznání nuly proběhne před lokalizací a stále dostává text s tečkou. Nenulové řádky znaménko zachovají. Rovnice používá odlišný _formatDelta, který nulu sám nenormalizuje. Samotná čísla se nemění. [Jazyk, přímé výchozí volání a příklady](zobrazeni-cisel.md#davkove-karty-a-upozorneni).

Současné jazykové návaznosti byly zkontrolovány statickým čtením zdroje. Tato revize neprovedla nový běh Dart/Flutter ani ověření skutečného zobrazení, kontrastu či instalované varianty. Platnost vůči kódu, sestavení a instalaci rozlišuje [evidence vydání](../zmeny/vydani.md).

Sdílený [detail výskytu](vyskyt-jidla.md) má nyní úplný vlastní výklad 66symbolů a76izolovaných kontrol. Výběr historie zůstává oddělený od datového okna a zobrazení CGM/IOB jednoho záznamu.

<a id="male-kroky-rozpisu"></a>
## Malé kroky a rámeček současné karty

Rovnice přidá korekci, trend a IOB pouze při **abs(hodnota)>0,049 U**. Rovnost 0,049 i menší velikost se vynechá. Každý zahrnutý krok a průběžný součet se nadále zaokrouhlují na 0,1 U; hodnota finalDose přichází od volajícího a tato prezentační metoda ji nepřepisuje. Předané rozdíly pojistek přidává stále samostatně a v pořadí. Způsobilé události vybírá `_guardrailStepsFor` podle svých podmínek.

V rozbalených podrobnostech mají novou stejnou mez řádky korekce a trendu. **Řádek Aktivní inzulín zůstává přítomný i pro nulu**, jeho číselný text používá vlastní normalizaci nuly. Věta „Žádné úpravy potřeba“ vyžaduje, aby všechny tři velikosti byly≤0,049 U a seznam pojistek byl prázdný. Nelze tedy tvrdit, že nová mez odstraní každý nulový řádek celé karty.

Číselné členy v následující tabulce jsou zapsané pro přímý helper s jazykem en. V českém kontextu se mění oddělovač na čárku, nikoli výběr kroků, znaménko či hodnota součtu. Příklady nejsou novým během aktuálního Dart kódu.

| Přímý syntetický krok | Zahrnut v rovnici? | Výsledek od základu 3 U |
|---|---|---|
| +0,02 U nebo−0,03 U | Ne | Samotný základ 3,0 U |
| ±0,049 U | Ne | Samotný základ 3,0 U |
| ±0,0491 U | Ano | Textový člen±0.0 a součet 3,0 U |
| +0,05 U | Ano | Člen+0.1, součet 3,1 U |
| −0,05 U | Ano | Člen−0.1, součet 2,9 U |

Mez kódu není doslova 0,05. Přímá nezaokrouhlená hodnota mezi 0,049 a0,05 může v rovnici zanechat znaménkovou nulu, protože `_formatDelta` ji sám nenormalizuje. Tento okraj je reprodukován jen přímým syntetickým voláním; není dokladem, že jej současný server odesílá skutečnému telefonu. Příslib komentáře „nikde−0.0“ je v tomto širším vnitřním vstupním prostoru příliš silný (FIND-D3-640).

Tmavá plocha návrhu nadále používá primaryContainer, nově má obrys v primary o šířce 2 logických pixelů. Zaoblení 12 zůstalo. Jde o popis stylu ze zdroje; číselný kontrast uváděný komentářem nebyl touto kontrolou změřen. [Kontroly a meze](../vyvoj/overeni-dokumentace.md#overeni-karta-male-kroky-20261023).
