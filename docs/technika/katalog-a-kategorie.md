# Jak spolupracuje katalog, historie a synchronizace

[Technická příručka](README.md) · [Katalog pro uživatele](../uzivatel/potraviny-a-katalog.md) · [Rozhraní](../api/katalog-a-kategorie.md) · [Import](../uzivatel/import-katalogu.md)

Katalog představuje opakovaně použitelný předpis jídla. Uchovává referenční množství a jednotku, známé živiny, název, klíč, kategorii a další atributy. Záznam snědeného jídla zachycuje konkrétní událost v čase a vlastní snímek údajů. Protokol pak přidává odvozený kontext a hodnocení. Změna jednoho z těchto objektů se nesmí automaticky vykládat jako změna všech tří.

## Od požadavku k uloženému jídlu

Router vyhodnotí vstupní schéma a získá přihlášeného uživatele. Aplikační služba zkontroluje klíč a uživatelský strop sacharidů, vyřeší vlastnictví kategorie a očistí text. Repository provede SQL, ale sama nepotvrdí celou transakci. Při založení služba uloží jídlo, neprázdné očištěné aliasy a audit a teprve poté provede commit. Při chybě před tímto bodem není návrat z repository potvrzením úspěšné celé operace.

Interní klíč je unikátní pro uživatele i po smazání. Stejný klíč proto při novém založení vyvolá konflikt s identitou existujícího řádku a jeho aktivitou. Běžné čtení neaktivní jídlo nenajde. Výslovná úprava is_active=true použije čtení libovolného stavu a může je obnovit; při přechodu z neaktivity zapíše audit obnovy. Další zvláštní použití čtení neaktivního jídla má od U2-F1 zápis historie: záznam může odkazovat na vlastní mezitím smazanou položku, aniž ji obnoví v katalogu. Viz [příjem jídel](../reference/backend/prijem-jidel.md).

Jídlo může odkazovat jen na vlastní kategorii. Neexistující nebo cizí kategorie se při založení uloží jako chybějící. Při úpravě neplatné nenulové ID kategorii i její snímek vyprázdní. Výslovné category_id=null se v této službě přeskakuje, takže není stejným příkazem k vymazání. Vlastní neaktivní kategorie je při tomto čtení stále dohledatelná. Název kategorie se ukládá také do snímku pro zachování čitelnosti.

## Vynechané pole, neznámá hodnota a nula

Živiny se při úpravě řídí i seznamem skutečně přítomných polí. Vynechané pole zachová dosavadní hodnotu; výslovné null znamená neznámou hodnotu; číselná nula zůstává známou nulou. Týká se to sacharidů, energie, bílkovin, tuků, vlákniny a hmotnosti porce. U sacharidů se nenulová hodnota znovu porovná s osobním stropem. Při chybějícím profilu či limitu se používá 500 g. Jde o implementační mez produktu, nikoli výživové doporučení.

Tato sémantika neplatí plošně pro všechna pole. notes=null nic nezmění, zatímco prázdný řetězec může poznámku vyprázdnit. Klíč, původ a aliasy nejsou součástí běžného schématu úpravy. Katalogový JSON import má vlastní přísnější validaci a doplnění prázdných údajů; zejména neznamená hromadné nahrazení existujících jídel.

## Vyhledávání a výběry

Seznam aktivních jídel je stránkovaný, řazený podle názvu a může filtrovat kategorii a oblíbenost. Hodnota false ve filtru oblíbenosti je skutečný filtr, nikoli jeho absence. Služba omezuje velikost stránky nejvýše na 100; dolní meze parametrů hlídá router. Export používá jiné čtení všech aktivních jídel a řazení podle názvu a ID.

Hledání odstraňuje okolní mezery, vyžaduje alespoň dva znaky a normalizuje diakritiku. SQL nejprve vybírá shody názvu, potom aliasů, odstraní duplicitní ID a vrátí nejvýše 20 výsledků. Výrazy procento a podtržítko mají v použitém LIKE význam zástupných znaků; nejsou escapovány jako obyčejný text. Dotazy hledání nemají vlastní stabilní řazení.

Naposledy použitá jídla vycházejí z nesmazaných záznamů za posledních 30 dní podle UTC a jejich času. Nejdříve se vybere nejvýše osm identit podle nejnovějšího použití a až vnější dotaz vyřadí neaktivní katalogová jídla. Výsledek proto může obsahovat méně než osm položek i tehdy, když by starší aktivní kandidáti ještě existovali.

## Kategorie a první stažení

Kategorie se řadí podle pořadí a názvu. Čtení aktivních kategorií může při prázdném výsledku vyvolat doplnění výchozích kategorií pro starý účet. Doplnění respektuje existenci neaktivních kategorií: uživatelem smazané kategorie se tím automaticky neobnovují. GET tedy v této konkrétní cestě může mít databázový účinek.

Nová kategorie s již používaným normalizovaným názvem vrátí konflikt. Pro neaktivní kolizi odpověď výslovně uvádí existující ID a cestu obnovy. Smazání kategorie neodstraní její jídla. Na rozdíl od smazání katalogového jídla je opakované smazání vlastní kategorie možné, protože služba ji čte i v neaktivním stavu. Úprava barvy, ikony a dalších volitelných atributů přeskakuje null.

## Telefon a server

Telefon rozlišuje místní a serverové identity. Při založení jídla odesílá serverové ID jeho kategorie; místně vzniklá kategorie bez serverového ID se neposílá jako libovolné číslo. Při úpravách starších dat může stejné číslo označovat místní či serverovou kategorii. Nejednoznačný případ se odloží místo odhadu.

Stažení prochází stránky po 100 položkách s ochrannou mezí 50 stránek. Místní změny a uživatelská rozhodnutí o rozdílech mají vlastní frontu. Přijetí požadavku HTTP samo nepotvrzuje, že server podporuje všechna odesílaná pole; klient porovnává odeslané a vrácené hodnoty a může neodeslanou změnu ponechat blokovanou. Podrobnosti popisuje [synchronizace](synchronizace.md).

Fotografie mají samostatnou frontu, místní soubory a serverové úložiště. Import katalogového JSON ani export je nepřenáší. Soubor a databázová cesta nejsou jednou atomickou transakcí. Deklarace druhého vzestupu se také ukládá zvlášť; její přehled v katalogu je zjednodušený a úplné smíření s měřením zajišťuje jiné čtení.

## Důkazy a rozsah

Přečteny byly všechny vlastní symboly schémat katalogu a kategorií, obou služeb, obou repositories, obou routerů a importní orchestrace: celkem 100 symbolů. Přesné karty jsou v [referenci](../reference/README.md). Jejich zdrojové otisky umožňují pozdější kontrolu změn. Izolované provedení konkrétních větví je evidováno zvlášť a nenahrazuje přihlášený HTTP průchod, PostgreSQL, telefon ani nasazení.

Dne 9. října 2026 prošlo 67 izolovaných kontrol původních SQL dotazů, služeb a těla statistik na vymyšlených tabulkách SQLite v paměti. Samostatných 118 kontrol pokrývá formát a importní pravidla. Nahrazeny byly okolní závislosti; PostgreSQL, autentizace, fotografie a skutečný telefon tím ověřeny nejsou.

Aktuální mobilní zdroj U4-K rozšířil čtení obalu odpovědi chatu a přidal upozornění podle značky „(odhad)“. Přesné pořadí výběru JSONu, význam upozornění a meze dokazování popisuje [doplněk U4](zmeny-u4.md). Serverový formát ani importní validační pravidla tato změna nemění.

## Serverové označení původu U5-1

[Samostatný výklad U5-1](zmeny-u5-katalog.md) popisuje query parametr import/ai, potvrzení ai→manual, audit a zachování původu duplicit. Jde o pozdější zdrojovou změnu; její nasazení ani přímý AI asistent v telefonu nejsou touto kapitolou doložené.

[Mobilní formát a náhled](mobilni-katalog-format.md) má úplnou referenci: lokální validaci, rozdíly proti serveru, samostatný režim původu AI a přepočet indexů výsledku.
