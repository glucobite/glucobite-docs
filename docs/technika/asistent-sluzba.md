# Služba asistenta: odesílání, opakování a zrušení

[Technický rozcestník](README.md) · [Data a fotografie](asistent-data-a-odpoved.md) · [Přihlášení](chatgpt-prihlaseni.md) · [Místní limit](asistent-mistni-limit.md) · [Reference služby](../reference/mobile/asistent-sluzba.md) · [Vydání](../zmeny/vydani.md)

AsistentKatalogu propojuje přihlášení ChatGPT, dostupné modely, místní limit a postupnou odpověď. Vrací text nebo validovaný návrh pro náhled importu. **Návrat odpovědi sám nic nevloží do katalogu.** Žádná část této služby nezapisuje dávku, IOB ani alarm.

Celý modul má **41 významových karet a 116 izolovaných kontrol**. V kontrolách běžel původní kód služby i datových pomocníků, skutečná knihovna http s MockClientem a syntetické odpovědi. Přihlášení SIWC představovala výslovná náhrada profilu v paměti. Neproběhl skutečný síťový, telefonní ani klinický průchod. [Samostatně ověřené SIWC](chatgpt-prihlaseni.md) se tím neprohlašuje za úplný společný provozní test.

## Aktuální transport a serverová hranice

Aktuální zdroj posílá z mobilu přímo `GET https://api.openai.com/v1/models` a `POST https://api.openai.com/v1/responses` přes vlastní klient package:http s bearer tokenem ze SIWC. Nepoužívá GlucoBite `ApiClient`, jeho základní URL ani backendový autentizační interceptor. Omezené hledání v současném backendu nenalezlo ChatGPT, OpenAI nebo SIWC router/službu; server rozpoznává až pozdější katalogový zápis s `source=ai`.

To je důležitá provozní a soukromá hranice: text nebo fotografie zadané asistentovi neopouštějí telefon přes vlastní backend GlucoBite, ale podle deklarovaného klienta směřují přímo k externí službě. Statická přítomnost endpointů neověřuje jejich aktuální dostupnost, oprávnění účtu ani skutečné odeslání z konkrétní instalace.

## Vlastnictví a oddělení služeb

Výchozí registrace v injection.dart vytváří jeden lazy singleton asistenta a předává mu singleton SiwcSluzba. Vytvoření služeb ještě nezačne síťovou práci. Asistent používá vlastní package:http klient; nepoužívá GlucoBite ApiClient ani jeho autentizační interceptor. Pro modely a odpovědi získává SIWC access token a přidává jej jako Bearer.

Třída nemá veřejné dispose ani vlastní close HTTP klienta. Uchovává příznak právě běžícího dotazu, příznak pozastavení po limitu plánu a cache modelů. Jeden dotaz této instance blokuje další uživatelský dotaz, avšak samostatná načítání modelů se tímto příznakem neřídí.

## Příprava a odeslání dotazu

1. Služba odmítne souběžný dotaz jako jinyDotazBezi a nastaví příznak běhu.
2. Ořízne krajní mezery textu a zkontroluje nejvýše 2000 UTF-16 jednotek. U fotografie ověří připravený formát a délku; bez fotografie odmítne prázdný text.
3. K fotografii doplní výchozí dotaz nebo úvod podle záměru. Převod U6-8 se děje předtím při přiložení, nikoli uvnitř služby.
4. Pokud trvá pauza po limitu plánu, skončí bez nového požadavku. Jinak provede nezapočítávající kontrolu místního limitu.
5. Získá token, zkontroluje zrušení a vybere model. Potom přečte aktuální nastavení hledání na webu.
6. Znovu zkontroluje zrušení a **jednou započte logický dotaz** do místního limitu.
7. Sestaví a odešle požadavek. Pokud pravidla dovolí automatické opakování, další pokus znovu sestaví tělo, ale místní počet už nezvýší.
8. Úspěšný dokončený stream převede na text či návrh, případně uloží dostupnost hledání na webu a teprve potom vrátí odpověď.
9. Příznak běhu vymaže v finally při úspěchu i chybě.

Limit se připisuje před HTTP. Chyba odeslání či pozdější zrušení proto může spotřebovat místní pozici, i když uživatel nedostal odpověď. Ověřený příklad: odesílací klient vyhodil chybu, výsledek byl sit a v místním počítadle zůstal jeden čas.

Fotografie se neposílá v běžné textové historii dalších tahů. **Při automatickém opakování téhož dotazu je však znovu součástí těla.** Také UI uchovává poslední neúspěšnou přílohu pro ruční „Zkusit znovu“ a po úspěchu ji uvolní z této proměnné. Označení „jen v jednom dotazu“ tedy nelze vykládat jako záruku právě jednoho síťového odeslání bajtů.

## Modely a jejich cache

NacistModely nejprve přečte sub z profilu. Paměťová cache platí pro stejné sub a stáří **menší než 24 hodin**. Přesně na hranici se obnoví; záporné stáří po posunutí hodin zpět je podle současného porovnání stále platné. Cache obsahuje měnitelný seznam, který se vrací přímo.

Při použití cache se znovu neověřuje token ani zrušení. Proto může samotné nacistModely vrátit seznam i po odhlášení se zachovaným sub; nesmí se používat jako důkaz přihlášení. Hlavní dotaz má samostatnou kontrolu tokenu.

Bez cache se provede GET /v1/models. Po první 401 proběhne jedna vynucená obnova tokenu a druhý pokus. Další chyba se předá uživateli. HTTP 503 se v této cestě automaticky neopakuje. Nečitelné JSON a seznam bez použitelných modelů skončí jako bezModelu.

Čas cache se odečte před sítí, nikoli až při dokončení. Souběžné obnovy se neslučují: pomalejší starší požadavek může přepsat výsledek rychlejšího. Identita účtu se před zápisem cache znovu neporovnává.

Zvolený model se určí podle [pravidel priorit](asistent-data-a-odpoved.md). Při změně se uloží do SIWC profilu a dostupnost webu se nastaví na nevime. Stejná volba další zápis nevyvolá.

## Pravidla automatického opakování

| Odpověď na POST před úspěšným streamem | Následující chování |
|---|---|
| První HTTP 401 | Jednou vynutí obnovu SIWC tokenu a zopakuje. Druhá 401 už končí chybou přihlášení. |
| HTTP 400 s obrazovou zmínkou v kódu/parametru a přiloženou fotkou | FotkaNepodporovana, bez opakování této chyby. |
| HTTP 400 unsupported_capability s parametrem obsahujícím model | Vymaže uloženou volbu i cache modelů, vrátí modelNedostupny; nový výběr až při dalším dotazu. |
| HTTP 400 unsupported_capability s jiným parametrem, pokud byl web zapnutý | Uloží webSearch=ne a jednou zopakuje bez nástroje web_search. |
| Další neobrazová 400 u fotografie, pokud parametr neukazuje na model | Vrátí fotkaNepodporovana. Příčina je odhad klienta; nemusí být vadný samotný soubor. |
| HTTP 503 | Nejvýše dvě opakování po 2 a 8 sekundách; potom mapování chyby. |
| Ostatní chyby | Mapování důvodu bez automatického opakování. |

Příznaky obnovy tokenu, vypnutí webu a počítadlo 503 sdílejí jednu smyčku. Ověřená kombinace 503 → 401 → odmítnutí webu → 503 → úspěch vytvořila **pět POST požadavků a jeden místní záznam dotazu**. Fotografie zůstala ve všech pěti tělech. Webové vypnutí není založené na přesné identifikaci konkrétní funkce: jakýkoli unsupported parametr, který neukazuje na model a nevyvolal předchozí obrazovou větev, se může vyhodnotit jako odmítnutí hledání.

**Chyby uvnitř SSE nejsou stejná větev jako HTTP chyby před streamem.** Response.failed či error se převádí přímo na AsistentChyba. Proto například streamový subscription_sharing_usage_unavailable skončí jako nedostupne bez čekání 2 a 8 sekund. Stejně tak neprobíhá HTTP obnova jen na základě obecné streamové chyby přihlášení. Streamový limit plánu ale nastaví pauzu stejně jako odpovídající HTTP chyba.

## Dostupnost webu a úspěšný výsledek

Pokud požadavek s povoleným web_search uspěje a profil dosud neměl ano, služba zapíše webSearch=ano. Nevyžaduje, aby model nástroj skutečně použil. AsistentOdpoved proto rozlišuje:

- **webSearchPouzit:** ve streamu byl rozpoznán web_search_call.
- **webSearchNedostupny:** nástroj byl již dříve nebo během tohoto dotazu odmítnutý.
- **webSearch v profilu:** zapamatovaná dostupnost pro budoucí požadavky.

Ani použití hledání není potvrzení správnosti jednotlivých nutričních hodnot. Další krok zůstává kontrola návrhu.

Zápis nastavení předchází vrácení odpovědi. Pokud selže po platné odpovědi, volající dostane výjimku místo návrhu. Dotaz již mohl být odeslán i započten. Toto chování bylo ověřeno náhradou SIWC úložiště, která odmítla zápis; samotné nutriční položky služba neuložila.

## Časy, přerušení a skutečný konec čekání

Výchozí limit 120 sekund se počítá **pro jeden POST pokus** od vytvoření jeho deadlinu. Čas odesílání a úspěšného SSE přenosu tento deadline sdílí. Při novém pokusu se založí nový deadline. Příprava profilu, výběr modelu, zápisy preferencí a čekání mezi pokusy nejsou zahrnuté do jednoho společného 120sekundového limitu uživatelského úkolu.

GET modelů má limit pro čekání na hlavičky, pak vlastní čtení těla do 10 sekund. Stejně se čte nesuccess tělo POST. Toto čtení se nepodřizuje zbývajícímu původnímu deadlinu. Krátký nastavený limit proto může být překročen úspěšným dočtením těla. Nestreamové tělo nemá v této metodě velikostní strop a neplatné UTF-8 se nahradí znakem náhrady.

ZruseniDotazu je jednorázový signál. Služba jej kontroluje na vybraných místech, předává jako abortTrigger HTTP požadavku, soutěží s ním při čekání na hlavičky a používá jej při čekání mezi opakováními i během SSE.

Čtení běžného těla modelů/chyby se zrušením přímo nesoutěží. Pokud doběhne úspěšně, může vrátit obsah a u modelů naplnit cache i po signálu zrušení. Pokud selže, teprve pak zrušení určí výsledný důvod.

**Timeout čekání na hlavičky sám nevyvolá abortTrigger.** Ukončení čekání jako casovyLimit proto není důkaz, že klient nebo poskytovatel přestal zpracovávat požadavek. Syntetický pomalý send se po vrácení timeoutu dál dokončil a token zrušení zůstal nedokončený. U SSE metoda požádá o zrušení subscription, ale na jeho dokončení nečeká.

Úspěchem je až stav hotovo po response.completed. Konec spojení bez něj je preruseno, response.incomplete má vlastní důvod. Průběžná textová bublina tedy sama nedokládá dokončení návrhu.

## Změna účtu během dotazu

Cache rozlišuje sub při zahájení načítání, ale celá služba nemá generační kontrolu přihlášeného účtu. Token již odeslaného požadavku může patřit původnímu účtu, zatímco pozdější zápis modelu či webSearch jde přes SIWC do právě aktuálního profilu.

Ověřený syntetický průchod změnil profil z A na B během odpovědi. Odpověď pro A byla přijata a následný zápis webSearch=ano upravil profil B. To nedokládá únik skutečných uživatelských dat ani automatický import; doložena je chybějící ochrana před pozdním výsledkem v této službě. UI, úklid účtu a životní cyklus přihlášení vyžadují společné posouzení.

Příznak pauzy po limitu poskytovatele také není veden podle účtu. Zůstane true i po změně profilu, dokud se nezavolá obnovitPoLimitu nebo nevznikne nová instance služby. Ruční opakování pouze odstraní tuto místní pauzu; skutečný limit poskytovatele neobnoví.

## Chyby a diagnostika

Kódy poskytovatele mají při mapování přednost před samotným HTTP statusem. Známé kódy rozlišují limit, nárok, dostupnost, model/funkci, neplatné přihlášení a konfiguraci. Bez známého kódu mají vlastní mapu 401, 403, 429 a 503. Neznámá streamová chyba nemá v uživatelském typu vymyšlený HTTP status.

Detail z kořenového pole detail se krátí na 300 UTF-16 jednotek a předává jen u obecného odmítnutí. Error.message se nepřebírá. Param delší než 200 jednotek se zahodí. Kód, model a requestId procházejí omezením SIWC logu; název události však zůstává důvěryhodným vstupem volajícího, nikoli automaticky anonymizovaným řetězcem.

Výjimky, které nejsou SiwcChyba či AsistentChyba na příslušném místě, se mohou šířit jako původní výjimka. Příkladem je zápis nastavení. Zobrazení obecné chybové bubliny potom řeší UI. Tato dokumentace nepřipisuje každé takové chybě neověřenou příčinu u poskytovatele.

Chování editoru, uchování snímku při chybě, předání historie a automatické otevření návrhu vysvětluje [celá obrazovka asistenta](asistent-obrazovka.md).

Režim Jídlo s AI používá navíc zeptatSeSNazvyKatalogu. [Předávání jmen a odpověď se shodou](asistent-shoda-jidla.md) doplňují dosavadní kontrakt; názvy se zachovávají při opakování téhož dotazu, ale nezůstávají automaticky pro další běžné volání.
