# Asistent katalogu: požadavek, fotografie a výsledek

**Výpočtová identita:** `CALC-AI-PREVIEW-COUNT` — First50 original items, total count and provisional valid count.

[Technický rozcestník](README.md) · [Přihlášení ChatGPT](chatgpt-prihlaseni.md) · [Místní limit](asistent-mistni-limit.md) · [Reference](../reference/mobile/asistent-format-limit.md) · [Vydání](../zmeny/vydani.md)

Asistent pomáhá sestavit výživové položky pro katalog. Jeho výstup je návrh k prohlédnutí; nevkládá jídlo do Deníku, nezapisuje dávku inzulinu a sám neukládá katalog. Požadavek vytváří samostatný klient, odpověď převádí na stejný formát, který používá [import katalogu](mobilni-katalog-format.md). Až další náhled a potvrzení člověkem navazují na uložení a označení [původu AI](potvrzeni-ai-hodnot.md).

Platnost zdrojů a skutečně doložených sestavení určuje [evidence vydání](../zmeny/vydani.md). Tento technický výklad popisuje současný dokumentovaný zdroj; izolované zpracování syntetické odpovědi neprokazuje skutečný přenos fotografie, chování modelu, telefonní průchod ani dostupnost služby konkrétnímu účtu.

## Jak data postupují

~~~mermaid
flowchart LR
  A[Text a volitelná fotka] --> B[Sestavení dotazu a historie]
  B --> C[Samostatný klient asistenta]
  C --> D[SSE události]
  D --> E[Text nebo návrh položek]
  E --> F[Validace formátu v1]
  F --> G[Náhled importu]
  G --> H[Potvrzení člověkem a import]
~~~

Sedm pomocných modulů této kapitoly má **95 významových karet a 196 izolovaných kontrol aktuálního kódu**. Síťové řízení, opakování a UI jsou další vrstvy; jejich úplné ověření se tím neprohlašuje za hotové. Formát katalogu a sanitizace SIWC jsou v kontrolách skutečné původní závislosti, systémový výběr obrázku a preference jsou výslovné náhrady v paměti.

## Co obsahuje požadavek

Do těla patří ID modelu, store=false, stream=true, české instrukce a pole input. Z historie se bere posledních **šest jednotlivých zpráv**, nikoli šest dvojic otázek a odpovědí, a za ně se přidá aktuální uživatelský vstup. Pořadí rolí se nepřestavuje a každá předchozí zpráva zůstává textem.

Bez fotografie je nový obsah řetězec. S fotografií se skládá z input_text a input_image s adresou data: následovanou rozpoznaným obrazovým MIME a Base64 . Fotografie se nepřidává do starších textových zpráv. Vlastní sestavovač těla nepřidává údaje o glykémii, dávkách, IOB, alarmových stavech ani celých katalogových záznamech. V režimu **Jídlo s AI** však nově přidává explicitně předané názvy katalogových jídel; [samostatný výklad](asistent-shoda-jidla.md) popisuje rozsah a ověření shody. **Text, který člověk sám napíše, obsah fotografie a případná vložená metadata se ovšem automaticky neanonymizují.**

Tělo obsahuje volitelný nástroj web_search a namespace glucobite s funkcí navrhni_polozky. Funkce má strict=true a schéma výživových položek. Jde o požadavek aplikace na tvar odpovědi; správnost výživových čísel a skutečnou dostupnost nástroje u poskytovatele tím nelze zaručit. Store=false je předaný parametr, nikoli samostatný důkaz úplného životního cyklu dat na straně poskytovatele.

Sestavovač neprovádí obecnou sanitizaci libovolného JSON, nekrátí vlastní text a nevaliduje bajty obrázku. Kontrola délky a přílohy patří nadřazené službě. Výchozí text či fotografický úvod se přidávají až po kontrole délky napsaného textu.

## Instrukce a schéma

Instrukce žádají údaje **na porci**, krátké doptání, pokud není znám výrobek nebo velikost porce, a předání návrhu jako strukturované funkce. Omezují téma na jídlo a výživové údaje a zakazují zdravotní rady. Pro etiketu žádají přesný přepis a doptání na nečitelné číslo; pro talíř odhad a příponu názvu „ (odhad)“. To jsou pokyny modelu, nikoli deterministická záruka jejich dodržení.

Pravidla položek se vyjmou z ručního katalogového promptu mezi značkami KAŽDÁ POLOŽKA a UKÁZKA:. První limit 500 položek se změní na 50. Kdyby značky chyběly, helper vrátí celý původní prompt; nepovažuje jeho změnu za chybu a náhradu limitu v této větvi neprovede.

| Pole položky | Požadované schéma | Význam |
|---|---|---|
| name | string | Název jídla či výrobku. |
| portion | number | Počet jednotek porce. |
| unit | g, ml, ks nebo porce | Jednotka hodnoty portion. |
| portion_grams | number nebo null | Hmotnost popsané porce v gramech, pokud je známá. |
| carbs_g, protein_g, fat_g, fiber_g | number nebo null | Příslušná živina v gramech na uvedenou porci. |
| kcal | number nebo null | Energie na uvedenou porci v kilokaloriích. |

Všech devět klíčů je ve schématu povinných; neznámá hodnota má null. Obálka funkce vyžaduje polozky a poznamka; režim s neprázdnými katalogovými názvy navíc vyžaduje nullable shoda_s_katalogem. Další klíče zakazuje. Schéma **neobsahuje početní strop pole, délku názvu ani číselné meze**. Následující [katalogový validátor](mobilni-katalog-format.md) proto zůstává nutný: kontroluje typy, jednotky, rozmezí, poměry maker, názvy a duplicity.

## Fotografie a skutečná hranice „jen v paměti“

Příloha nese záměr **Etiketa z obalu** nebo **Jídlo na talíři**. Pokud člověk nic nenapíše, aplikace doplní český dotaz podle záměru. Pokud napíše text, přidá krátké uvození. Pro další konverzaci existuje textový zástupce „(fotka obalu)“ či „(fotka jídla)“, doplněný původním napsaným textem.

Příprava rozpoznává JPEG, PNG, WebP a GIF podle krátké signatury. Tyto formáty do **1 500 000 bajtů** může ponechat beze změny. HEIF/HEIC, rozpoznaná rodina AVIF, BMP, neznámý formát, obrázek označený jako animovaný nebo nadlimitní příloha se zkoušejí převést do PNG. Převod vždy vychází z původních bajtů a zkouší delší stranu postupně **1280, 1024, 800 a 640 px**; skončí při prvním přijatelném výsledku.

Rozpoznání není plné dekódování: například první čtyři bajty PNG nebo tři bajty JPEG stačí k určení MIME. U GIF se animace odhaduje hledáním NETSCAPE2.0, u WebP příznakem animace ve VP8X na očekávaném místě. Tyto heuristiky nedokládají úplnou kontrolu všech animovaných souborů. HEIF se určuje z hlavní značky ftyp, ne ze všech kompatibilních značek kontejneru.

Převodník používá první dekódovaný snímek, nepřevádí celou animaci. Menší rozměry nezvětšuje. Pokud první pokus nelze přečíst, příprava skončí jako fotkaFormat a další velikosti už nezkouší. Pokud předchozí pokus dal čitelný, ale velký obrázek a pozdější selže, důvod je fotkaVelka. Po čtyřech nadlimitních výsledcích je rovněž fotkaVelka. Skutečná podpora jednotlivých vstupních formátů závisí na dekodéru daného zařízení; požadavek „libovolný obrázek“ tím není potvrzený pro každý Android.

Těsně před odesláním služba znovu kontroluje rozpoznané MIME a velikost, sama však neprovádí převod. Neznámé MIME má přednost před chybou velikosti. Přesná mez 1 500 000 bajtů je přípustná. Před dekódováním se zde nezavádí vlastní strop původního počtu pixelů nebo délky vstupního souboru.

Výběr předává knihovně požadavek na maximální šířku a výšku **1280 px** a kvalitu **85**. Nejde o dodatečné měření výsledného obrázku v této vrstvě. Zrušení vrací null, chyba výběru nebo čtení se šíří do UI. Funkce pak pouze přečte vrácené XFile do bajtů.

**Tvrzení „fotka se nikam neukládá“ je pro celý řetězec příliš silné.** Nainstalovaný image_picker 1.2.2 a Android implementace 0.8.13+19 používají dočasné soubory, například pro fotoaparát a zmenšení. Aktuální GlucoBite po úspěšném přečtení vráceného XFile čeká na pokus o smazání právě této cesty, pouze pokud lexikálně leží uvnitř getTemporaryDirectory aplikace. Jde o úklid po zápisu, nikoli záruku, že diskový zápis nevznikl.

Kontrola cesty provede absolute, normalize a isWithin. Odmítá kořen samotný, podobný sousední prefix a únik přes dvě tečky; neřeší skutečné umístění symbolických odkazů a nezjišťuje vlastníka. Mazání není rekurzivní a neprochází ostatní soubory cache. Chybu provideru nebo mazání pohltí a vrátí false; volající tento bool ignoruje a vrátí přečtené bajty. Výsledek true označuje dokončený deleter, i když soubor už předtím neexistoval.

Při chybě samotného čtení se úklid vůbec nespustí, protože není v finally. Při nekončícím provideru nebo mazání chybí vlastní timeout a výběr čeká. Smazání dočasné kopie neodstraňuje metadata z již přečtených bajtů a nemění obsah fotografie odeslaný v dotazu.

Původní helper cesty byl prověřen na skutečném balíku path v kontextu Windows i POSIX. Výchozí File.delete byl vykonán výhradně na syntetickém souboru uvnitř dokumentace; nativní cache telefonu, symlinky, skutečná fotografie a doba jejího uchování ověřeny nebyly.

Android zmenšení navíc kopíruje dostupná EXIF pole včetně GPS, údajů fotoaparátu a některých identifikačních údajů. U přímo přijatých JPEG a dalších podporovaných souborů tělo požadavku zakóduje celé vrácené bajty bez odstranění těchto metadat. Nová převodní větev vytváří PNG z dekódovaného snímku a vlastní kód do něj původní EXIF nekopíruje; skutečný obsah výstupu nativního kodéru nebyl v této dokumentační kontrole prohlížen. **Pokud je fotografie obsahuje, tato cesta je může zahrnout do odeslaného obrázku.** Není doloženo, že je obsahuje každá fotografie. Jde o staticky potvrzenou možnost v použité závislosti; konkrétní fotografie ani reálný účet se nezkoumaly.

Obrázek může obsahovat jiné údaje i přímo v pixelech. Instrukce „ignoruj lidi a doklady“ není odstranění těchto pixelů před odesláním. Před přiložením proto používejte pouze potřebný výřez jídla či etikety a přílohu posuzujte jako celek.

## Výběr modelu

Parser převezme seznam models, a jen pokud je null, zkusí data. Zahrne položky s visibility přesně list a neprázdným slug, případně id, do 100 UTF-16 jednotek. Pořadí a duplicity zachová, mezery neodstraňuje. Nesprávně typované, ale nenull models nevede k záložnímu data.

Výběr proběhne takto:

1. Použije uložený model, pokud v seznamu stále je.
2. Zkusí postupně gpt-5.4-mini, gpt-5.2-mini, gpt-5.1-mini a gpt-5-mini.
3. Vezme první název obsahující mini, který současně neobsahuje codex ani nano; tato část porovnává malá písmena.
4. Vezme první model v pořadí serveru. Prázdný seznam dává null.

Poslední pravidlo už výrazy codex nebo nano nevylučuje. Seznam preferencí je lokální pravidlo, není potvrzením skutečně nabízených modelů, obrazových schopností nebo nákladů konkrétního účtu. Uložení modelu a cache řeší samostatná služba.

## Čtení postupné odpovědi

SSE parser přijímá bajtové úseky, bezpečně skládá rozdělené UTF-8 znaky a rozděluje řádky. Více data řádků v jednom bloku spojí znakem nového řádku. Prázdný řádek blok ukončí. Komentáře, id, retry a neznámá pole ignoruje. Po dvojtečce odstraní nejvýše jednu mezeru.

Trimovaný datový blok [DONE] se nevydá jako událost. Poslední neukončený blok se zahodí. Neplatné UTF-8 je chyba streamu. Parser sám nemá limit velikosti, znovupřipojení ani logiku úspěšného dokončení.

Stav odpovědi zpracovává JSON type, a pokud není řetězcem, použije event ze SSE. Textové delty a delty odmítnutí přidává do stejného textu; callback dostává vždy celý dosavadní obsah. U volání funkcí drží delty a úplné argumenty, přičemž úplné argumenty mají přednost. Identita volání se může spojit přes item_id nebo output_index. Delta jen s dosud neznámým indexem se zahodí; delta s novým ID může počkat na pozdější pojmenování funkce.

| Událost | Význam ve stavovém parseru |
|---|---|
| response.completed | Doplní záložní obsah a nastaví hotovo. |
| response.incomplete | Nastaví nedokonceno a převezme vyčištěný důvod. |
| response.failed / error | Nastaví selhalo a kód, případně unknown_error. |
| Konec přenosu bez terminální události | Stav zůstává probiha; služba jej vyhodnotí jako přerušení. |

Finální obsah slouží jako záloha **pouze pokud v celé kategorii dosud nic nebylo**. Jakýkoli neprázdný text zabrání doplnění úplného finálního textu. Jakékoli neprázdné argumenty kteréhokoli volání zabrání doplnění finálních volání. Syntetická kontrola doložila, že částečné neplatné argumenty tak mohou zastínit platný finální JSON a způsobit neplatnyVystup. Částečný text může zůstat neúplný.

Stavový objekt sám další události po dokončení nezakazuje. Odběr uzavírá služba. Ani převodník zpracovatVystup neověřuje terminální stav; nadřazená vrstva jej musí volat až po úspěšném dokončení.

## Od odpovědi k náhledu

Přednost mají volání navrhni_polozky. Rozpoznání připouští také jména s příponou .navrhni_polozky a __navrhni_polozky, nikoli pouze namespace glucobite. Argumenty se čtou jako JSON, nikdy jako spustitelný kód.

Všechna volání se sloučí v pořadí. Chybné JSON nebo chybějící polozky/List v jediném volání odmítne celý výsledek. Poznámky se oříznou na okrajích, spojí mezerou a výsledná poznámka se omezí na 500 UTF-16 jednotek. Prázdný seznam s textem zůstane textovou odpovědí, bez textu vyvolá prazdnyVysledek.

Bez volání funkcí se zkouší JSON v textu. Rozpoznaná obálka katalogu v1 se nejprve ověří; alternativní objekt polozky se předá přímo. Nerozpoznaný nebo nečitelný JSON zůstane běžným textem. Tato záložní větev podporuje i model, který nedodržel požadavek na volání funkce.

Návrh se omezí na prvních **50 položek**. Ty se vloží do obálky formátu v1 a validují se příznakem zdrojAi=true, zatím bez skutečných existujících názvů uživatelova katalogu. Původní data se automaticky neopravují. Neplatné řádky zůstávají v návrhu, aby náhled mohl ukázat důvod; i návrh s nulou platných řádků se může vrátit.

Duplicity uvnitř odpovědi se v předběžné validaci odmítají. Duplicity vůči existujícímu katalogu lze zjistit až při náhledu se skutečnými názvy a na serveru. Počet platných tedy není příslib počtu později uložených položek.

Jednotlivé cesty mají odlišné pořadí mezí: 600 položek ve funkčních argumentech se ořízne na 50 před validací obálky. Stejných 600 v textové obálce v1 se odmítne na limitu formátu 500 ještě před ořezem. Objekt polozky v textu se chová jako funkční cesta. Tento rozdíl byl ověřen, nikoli dokumentací sjednocen.

## Ověření a další hranice

Kontroly zahrnují dělené UTF-8, neukončený stream, chyby a odmítnutí, pořadí argumentů, finální zálohu, modelový výběr, přenos historie, hranice fotografie a skutečný katalogový validátor. Fotografie byly syntetické bajtové seznamy. U nového převodu se výslovně nahradil dart:ui nosičem bufferu, kodéru a snímku; ověřilo se řízení rozměrů, pořadí pokusů, práce s pohledem na bajty, chyby a uvolňování. Skutečné dekódování či překódování obrazu, fotoaparát, obrázek uživatele, HTTP ani AI služba se nepoužily.

Přečtený zdroj pomocníků neprokazuje přesnost rozpoznávání jídla, odhadu porce nebo výživových hodnot. Lidská kontrola před importem zůstává součástí funkce. Podrobná síťová politika, účinnost zrušení a chování opakování vyžadují samostatnou revizi služby. Funkce na obrazovce se ověřují zvlášť proti jejímu kódu a skutečný telefonní průchod je další druh důkazu.

Samostatná [revize služby asistenta](asistent-sluzba.md) nyní doplnila celý modul a116kontrol. Upřesňuje opakované odeslání stejné fotografie, odlišné větve HTTP/SSE, časové meze a pozdní výsledek při změně účtu. Datové a nativní limity této kapitoly zůstávají platné.

## Výjimka pro více bloků v odpovědi

Textová záloha zpracovatVystup používá nacistJsonText(text, povolitViceBloku: true). Vybere se tak první uzavřený blok; nepátrá se po vhodnějším druhém návrhu. Neplatný JSON může zůstat obyčejným textem, ale rozpoznaná neplatná obálka katalogu nebo prázdný návrh má odpovídající chybu. Výjimka neobchází obálku, limity položek ani následný povinný náhled. Ruční text a soubor v importní obrazovce tuto výjimku nepoužívají. [Přesné rozdělení cest](mobilni-katalog-format.md#vice-bloku-kodu).
