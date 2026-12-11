# Mobilní formát katalogu: od JSONu k náhledu a výsledku

**Výpočtová identita:** `CALC-MOBILE-CATALOG-VALIDATION-WARNINGS` — Přijetí položky a seřazená upozornění na poměr živin, porci a energii.

[Technická příručka](README.md) · [Import pro uživatele](../uzivatel/import-katalogu.md) · [Úplná reference](../reference/mobile/katalog-format.md) · [Serverová pravidla](../reference/backend/katalog-format.md) · [Původ AI a potvrzení](zmeny-u5-katalog.md) · [Platnost vydání](../zmeny/vydani.md)

Modul meal_catalog_format.dart převádí soubor nebo text na katalogové položky. Nevolá AI ani server, nečte schránku, neotvírá výběr souboru a sám nic neukládá. Poskytuje pravidla pro importní obrazovku: přečtení JSONu, ověření obálky a řádků, rozpoznání duplicit, nezávazná upozornění, sestavení vybraného požadavku a vysvětlení výsledku.

Živiny se vždy vztahují k celé referenční porci portion × unit. Sacharidy, bílkoviny, tuky, vláknina a hmotnost porce jsou v gramech; energie v kcal. Null znamená neznámý údaj a nula deklarovanou nulu. Správný formát neprokazuje správnost nutričního obsahu.

## Celý průchod

Bajty → UTF-8 → vybraný úsek textu → jsonDecode → obálka → jednotlivé položky → náhled → vybrané řádky → samostatné API → souhrn nad původními indexy.

NacistJson odmítne více než 1 048 576 bajtů před dekódováním. NacistJsonText kontroluje tutéž mez v UTF-8 celého textu, včetně případných vysvětlujících vět. Samotný vytahnoutJsonZTextu velikost neomezuje.

Po kontrole velikosti nacistJsonText výchozím nastavením odmítne více než jeden uzavřený blok kódu. Potom se oříznou okraje a počáteční BOM. Z přípustného vstupu se vybere první nalezený trojitý blok bez ohledu na uvedený jazyk. Pokud obsah není JSON, jiný blok se už nezkouší. Bez bloku se text začínající objektovou nebo seznamovou závorkou ponechá celý; koncová věta pak způsobí chybu parsování. Jinak se vybere úsek od první otevírací po poslední odpovídající zavírací závorku. Tento výběr není parser zanoření; konečnou platnost určí jsonDecode.

Chyba celého souboru vyhodí ChybaSouboruKatalogu a náhled nevznikne. Neplatná jednotlivá položka naopak vytváří odmítnutý řádek a ostatní se dál posuzují.

## Obálka a povolená pole

Obálka dovoluje pouze format, version, exported_at a items. Format musí být přesně glucobite-meal-catalog, version číselně 1; hodnota 1.0 projde, text ani bool ne. Items je seznam nejvýše 500 položek; prázdný seznam je v této vrstvě platný. Exported_at je nepovinný text nejvýše 40 UTF-16 jednotek, nikoli ověřené datum.

Položka vyžaduje name, portion a unit. Volitelná pole jsou portion_grams, carbs_g, kcal, protein_g, fat_g a fiber_g. Pole source nepatří ani do položky, ani do obálky: původ AI posílá klient odděleně v parametru importního API.

Pořadí odmítání je určeno kódem: typ mapy → seřazené neznámé klíče → chybějící povinné hodnoty → název → typ jednotky → konečná čísla → číselné vztahy. Současně chybný řádek tak nevrací úplný seznam všech problémů, ale první zjištěnou chybu.

## Název a místní duplicity

Název musí být String. Ještě před sloučením mezer se kontrolují původní kódové body, takže například nový řádek v názvu je odmítnut. Platné dvojice UTF-16 se skládají, osamělé náhradní znaky se zachovají pro odmítnutí. Pevné rozsahy zakazují řídicí, soukromé a vyjmenované formátovací znaky. Nepřiřazené Unicode znaky Cn telefon dynamicky nerozpoznává.

Po sloučení mezer a trim musí zbýt 2–120 Unicode runes. Úhlové závorky, HTML entity a výslovný regulární vzor URL nejsou povoleny. Regulární vzor není univerzální rozpoznávač všech internetových adres. Kopírovaný prompt žádá názvy bez emoji, ale samotný validátor běžná emoji obecně neodmítá; testovací název s miskou rýže prošel.

Klíč duplicity sloučí mezery a převede na malá písmena. Diakritika se zachovává a neprovádí se NFC složení. Ryze a Rýže jsou různé klíče; vizuálně stejný složený a rozložený Unicode zápis může telefon považovat za různý. Server proto zůstává rozhodující kontrolou.

## Tvrdé číselné kontroly

JSON číslo musí být num převoditelné na konečný double. Text „12“, bool, NaN a nekonečno jsou odmítnuty. Níže uvedené hranice jsou včetně, kromě kladnosti hmotnosti.

| Vstup | Rozsah |
|---|---|
| Unit po trim/lowercase | g, ml, ks, porce |
| Portion v příslušné jednotce | 0,01 až 2 000 |
| Portion_grams | Více než 0 až 5 000 g |
| Každá makroživina | 0 až 2 000 g |
| Energie | 0 až 5 000 kcal |

U jednotky g se zadané portion_grams musí shodovat s portion v toleranci max(0,05 × portion, 0,01 g). Rozdíl přesně na hranici se přijme.

Kontrolní hmotnost G má přednostně hodnotu portion_grams. Bez ní je u g rovna portion a u ml rovna 1,5 × portion. U ks/porce bez hmotnosti není G známá. Při známém G se každé ze čtyř maker porovná samostatně s G. Potom se součet sacharidů, bílkovin a tuků porovná s 1,05 × G. **Vláknina se do tohoto tvrdého součtu nepřičítá.** Překročení odmítne položku; rovnost projde.

Příklad: 100 g porce se 60 g sacharidů a 45 g bílkovin je přesně na součtové mezi a projde; při 46 g bílkovin už ne. Každá samostatná živina nad 100 g by byla odmítnuta dříve.

Pomocník zkontrolovatHodnoty předpokládá konečná čísla z _cislo. Přímé volání s NaN v portion tímto pomocníkem může projít. Ve standardní cestě overitPolozku je NaN odmítnuto předem. Přímé konstruktory PolozkaKatalogu rovněž neprovádějí validaci.

## Žlutá upozornění

Upozornění vrací seznam kódů a sama nemění výběr nové položky. Vykonávají se v tomto pořadí:

1. Odhad_ai pro koncovou značku „(odhad)“, bez ohledu na velikost písmen a mezery v závorce. Žádná kontrola skutečného původu tím neprobíhá.
2. Makra_nad_gramy, pokud součet všech čtyř maker překročí měkkou kontrolní hmotnost. Zde je bez zadaných gramů u ml použit přímo objem × 1,0; tvrdá kontrola výše používá × 1,5.
3. Jen pokud nepřekročil součet, sacharidy_skoro_cela_porce při sacharidech přísně nad 90 % této hmotnosti.
4. Kcal_nesedi, pokud jsou známy kcal, sacharidy, bílkoviny a tuky a odchylka překročí toleranci.
5. Ks_bez_gramu pro ks/porce bez hmotnosti.
6. Chybi_sacharidy pro null sacharidy.

Kontrolní energie E = 4 × sacharidy + 4 × bílkoviny + 9 × tuky + 2 × vláknina. Chybějící vláknina se jen v tomto pomocném porovnání bere jako nula. Tolerance je max(0,25 × E, 20 kcal); rovnost upozornění nespustí. Například E = 100 kcal a uvedených 125 kcal je hranice bez varování; hodnota nad 125 varování spustí.

Jde o pravidla konzistence této aplikace. Faktor hustoty, tolerance, součty ani energetické upozornění samy neověřují konkrétní jídlo, jeho etiketu nebo klinickou použitelnost. Technická shoda s implementací je doložena; nezávislé odborné zdůvodnění všech zvolených mezí zůstává samostatnou oblastí revize.

## Náhled a změna při původu AI

SestavitNahled používá první zápis existujícího názvu pro každý klíč. Neplatný řádek se označí odmítnutě a název nerezervuje. U platného řádku platí pořadí: dřívější platná položka téhož souboru → nesynchronizovaný název → existující položka katalogu.

Duplicita v souboru odkazuje na první platný řádek číslem od jedné. Název se rezervuje už před kontrolou nesynchronizované či existující položky; druhý výskyt proto může mít duplicate_in_file, zatímco první byl odmítnut jako duplicate_unsynced nebo duplicate_existing.

| Situace | Běžný import | Návrh asistenta se zdrojAi |
|---|---|---|
| Nový platný název | Nova, vybraný | Nova, vybraný, navíc zdroj_ai |
| Existující synchronizovaný název | Duplicita, lze ručně vybrat fill_empty | Odmítnutý duplicate_existing, nelze vybrat |
| Existující nesynchronizovaný název | Odmítnutý duplicate_unsynced | Stejný výsledek |
| Opakování platného názvu v souboru | Odmítnutý duplicate_in_file | Stejný výsledek |

Původ AI a značka „(odhad)“ jsou nezávislé. Nová AI položka může mít obě upozornění. Odmítnutá duplicita se už do sestavování varování nedostane.

## Požadavek a souhrn

PozadavekImportu prochází pořadí náhledu a vybere jen přípustné řádky, jejichž index je v množině výběru a mají položku. Vytvoří novou obálku; seznam doplnit používá nové indexy, puvodniIndexy propojuje nový index s původním. Neplatný index ve výběru nemá účinek.

SouhrnImportu mapuje serverové výsledky zpět. Index mimo rozsah odeslaných položek přeskočí, při opakovaném indexu použije poslední odpověď. Každému původnímu řádku přiřadí serverový výsledek, jinak místní odmítnutí, unknown pro odeslaný řádek bez odpovědi, skipped_duplicate pro nevybranou duplicitu nebo not_selected pro jiný nevybraný řádek.

VysledekPolozky.zeServeru ponechá neznámý textový status. PoctySouhrnu však počítá pouze známé stavy; neznámý budoucí status proto může vypadnout z celkových čítačů. Totéž místo neprovádí validaci celého kontraktu a nenahrazuje ověření API.

## Ověření a hranice

Všech 52 vlastních symbolů modulu má významovou kartu. 98 izolovaných kontrol provedlo původní celý modul; odstraněn byl pouze Flutter import a anotace immutable. Případy zahrnují UTF-8, velikost, obálku, Unicode, čísla, mezní hodnoty, rozdíl tvrdých a měkkých pravidel, AI duplicity, mapování indexů a neúplné odpovědi.

Nešlo o skutečný výběr souboru, schránku, vykreslení, serverový import nebo posouzení hodnot jídel. Úplná serverová pravidla a aktuální evidence instalace mají samostatné odkazy v záhlaví.

[Asistent katalogu](asistent-data-a-odpoved.md) používá stejný validátor na maximálně 50 zobrazených návrzích. Předběžná kontrola ještě nezná existující katalog, proto počet platných není příslib počtu uložených položek.

[Obsluha importní obrazovky](import-katalogu-obrazovka.md) navazuje na tyto čisté helpery: výběr souboru, schránka, řízení obou serverových požadavků a význam výsledku.

Výsledek položky importu obsahuje také nullable serverové meal_id. Čte se pouze číselná hodnota přes toInt; kladnost pro vazbu kontroluje [writer rychlého jídla](rychle-jidlo.md). SouhrnImportu při přemapování na původní indexy toto nové pole nepřenáší; přímá AI cesta používá původní výsledek importu.


<a id="vice-bloku-kodu"></a>
## Ruční text a výstup asistenta

| Vstup | Více než jeden rozpoznaný uzavřený blok | Následná kontrola |
|---|---|---|
| Soubor přes nacistJson nebo ruční text přes nacistJsonText | Chyba multiple_code_blocks | Náhled nevznikne |
| Vlastní textová odpověď asistenta přes zpracovatVystup | Výslovný povolitViceBloku=true dovolí výběr prvního bloku | JSON, obálka a položky se stále ověřují |
| Přímý vytahnoutJsonZTextu | Vybere první blok bez této zábrany | Sám neověřuje JSON, velikost ani katalog |

Velikost větší než 1 MiB má přednost před chybou počtu bloků; na přesné mezi se pokračuje ke kontrole počtu. Počítají se pouze uzavřené bloky odpovídající společnému regulárnímu vzoru, včetně jiných jazykových štítků. Další neuzavřená značka ani bloky s vlnovkami se nepočítají. Pravidlo tudíž nerozpozná všechny možné podoby konverzace. Změna nezvyšuje nutriční důvěryhodnost a nevypíná validaci. [Význam nového helperu](../reference/mobile/katalog-format.md#symbol-a9de730078d81d20) · [Průchod asistenta](asistent-data-a-odpoved.md).
