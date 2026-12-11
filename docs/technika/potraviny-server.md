# Veřejné potraviny na serveru: hledání, zdroje a cache

[Technika](README.md) · [API hledání a detailu](../api/potraviny-hledani.md) · [API skenu](../api/potraviny-sken.md) · [Reference funkcí](../reference/backend/potraviny-hledani.md) · [Mobilní kontrakt](potraviny-mobilni-kontrakt.md)

Veřejný katalog public_foods je společný zdroj produktů a obecných potravin. Server jej používá při hledání podle názvu i při skenu kódu. Vedle předem importovaných položek v něm uchovává výsledky externích databází. Osobní předloha jídla, konkrétní snědené jídlo a místní záloha telefonu jsou jiné objekty; nalezení veřejné položky je samo nevytváří.

Vlastník: backend / potraviny. Výklad odpovídá zdroji backendu 1.39.0 včetně U7-1b. Provozní dostupnost určuje [evidence vydání](../zmeny/vydani.md). Služba má 143 izolovaných kontrol původních těl; její SQL se kompilovalo, ale v databázi se nevykonalo. Dalších 37 kontrol ověřuje zbývající routery,32 obsluhu skenu a112 provozní agregaci; jde o oddělené běhy.

## Tři různé významy „uloženo“

| Místo | K čemu slouží | Důležitá hranice |
|---|---|---|
| Serverová tabulka public_foods | Společné položky a cache externích výsledků | Datové zdroje, platnost pro sken a pravidla aktualizace určuje tato služba. |
| Cache veřejných potravin v telefonu | Záložní karta bez nového serverového výsledku | Datum a rozsah polí vysvětluje [skener](skener-potravin.md); není kopií všech serverových metadat. |
| Osobní katalog a jídelní událost | Vlastní předloha a konkrétní záznam jídla | Vznikají až navazující akcí člověka; samotné hledání je nepotvrzuje. |

Návrat potraviny z HTTP není obecnou zárukou, že došlo k úspěšnému commitu cache. Zejména textové hledání může vrátit již sestavené výsledky i po zachycené chybě ukládání.

## Hledání podle názvu: pořadí zdrojů

1. Služba ořízne dotaz. Prázdný nebo kratší než dva znaky vrátí prázdný výsledek bez DB a externího volání.
2. Načte nejvýše min(limit,15) místních položek. Řádky převede přes food_to_dict a založí množinu jejich deduplikačních klíčů.
3. Pokud zbývá místo do limit, pokusí se rezervovat slot pro české hledání OFF. Jeho dotaz používá cc=cz a lc=cs.
4. Po úspěšné české odpovědi může následovat jediné celosvětové hledání bez cc. Musí zbývat místo, celkový počet výsledků musí být menší než min(5,limit) a limiter musí ponechat rezervu.
5. Služba vrátí results, total a sources společně s interním stavem OFF.
6. HTTP router při total<3 zkusí ještě USDA, pokud je klíč nakonfigurován. Provozní metriku zapíše až podle finálního seznamu po tomto doplnění.

~~~mermaid
flowchart TD
  Q[Textový dotaz] --> L[Místní public_foods, nejvýše15]
  L --> R{Zbývá místo?}
  R -->|ano a dovolí limit| C[OFF Česko]
  C --> W{Česká odpověď OK, málo výsledků, rezerva?}
  W -->|ano| G[OFF svět]
  R -->|ne| S[Souhrn služby]
  W -->|ne| S
  G --> S
  S --> U{total menší než3?}
  U -->|ano| D[Doplněk USDA]
  U -->|ne| M[Metrika finálního seznamu]
  D --> M
~~~

„Místní“ v tomto pořadí znamená databázi serveru, nikoli telefon. Také serverová cache může obsahovat záznam se zdrojem off či usda; pole sources=["cache"] označuje cestu získání v tomto požadavku, zatímco source uvnitř položky označuje její datový původ.

## Místní shoda a relevance

Místní SQL přijme kteroukoli z těchto shod: původní ILIKE v name/name_cs/brand, normalizovaný LIKE v obou názvech, všechna významná slova víceslovného dotazu v zobrazovaném názvu nebo BLS synonymum převedené na source_id.

Normalizace SQL používá pevné translate a lower. Pythonové složení dotazu používá NFKD, odstranění kombinujících znaků, malá písmena a sloučení mezer. Nejde o databázové rozšíření unaccent ani o libovolné jazykové hledání. Výraz % nebo _ se neescapuje a může mít význam SQL wildcard.

Pro víceslovnou větev se používají slova délky alespoň dva znaky. Zobrazovaný název pro tuto větev je coalesce(name_cs,name); přítomný prázdný český název se tím nenahradí původním názvem.

Pořadí je přesná normalizovaná shoda, začátek názvu, začátek slova po mezeře nebo závorce, synonymum a ostatní. Potom confidence vzestupně, kratší zobrazovaný název a původní name. Kód nemá další jednoznačný klíč pro úplnou shodu všech těchto hodnot.

Místní hledání nefiltruje podle stáří ani needs_refresh. Může nabídnout položku, která vyžaduje nové ověření. Mobilní výběr položky s kódem proto provádí další krok přes skenový endpoint; detail podleID sám tento refresh nedělá.

## Deduplikace a délka odpovědi

Klíč je přednostně neprázdný kód po trimu. Bez kódu je to zdroj a oříznutý název malými písmeny. Dva výrobky stejného názvu s různými kódy mají různé klíče. Deduplikace nezahrnuje obecnou shodu bez diakritiky.

Místní řádky se do seznamu přidají všechny; jejich případné duplicity se mezi sebou nevyřadí. Klíče brání přidání stejného produktu z následného OFF a zachovávají pořadí místní → české → světové výsledky.

Světový dotaz žádá zbývající kapacitu plus počet produktů české odpovědi, protože část může být duplicitní. Přidávací smyčka sama neukončuje práci na limitu. Na konci služba ořízne results[:limit], ale total nastaví podle počtu před oříznutím. Může tak například vrátit tři položky a total 4; tento údaj není doloženým celkovým počtem všech shod v OFF.

Doplněk USDA v routeru používá vlastní limit 5 a výsledný seznam znovu neořezává. Může překročit původní požadovaný limit. Porovnává jen lower(name) proti počátečním výsledkům a průběžně nedoplňuje množinu již přidaných jmen; duplicitní jména uvnitř samotného doplňku mohou projít. Zdroj usda se připíše i tehdy, když se všechny jeho položky vůči počátečním výsledkům odfiltrují.

## Externí požadavky a vlastní limity

Služba používá world.openfoodfacts.org. Sken volá /api/v2/product/{barcode}.json bez země; hledání /cgi/search.pl s lc=cs a případným cc=cz. Vyžaduje vybranou sadu polí. Jeden HTTP klient má timeout 10 sekund; textové hledání může mít několik navazujících externích volání, takže to není desetisekundová záruka celé operace.

Vlastní limiter textového hledání povolí deset požadavků v posledních 60 sekundách v jednom procesu. České i světové hledání sdílejí seznam časů. Světový doplněk navíc ponechává čtyři sloty pro první hledání ostatních požadavků; smí obsadit šestý aktuální slot, sedmý již ne.

Sken má samostatný limit dvanácti externích produktových volání za 60 sekund. Platný cache nález se vyřídí před limiterem a slot nespotřebuje. Každá rezervace se zapisuje před HTTP; neúspěch slot nevrací. Přesně 60 sekund starý záznam se vyřadí.

Limity používají procesní list a monotonic čas. Nesdílejí stav mezi pracovníky nebo instalacemi, nejsou to uživatelské kvóty a nečekají na uvolnění. Současný Dockerfile spouští jeden worker; změna počtu pracovníků vyžaduje posoudit tuto vazbu. Uvedená čísla popisují kód GlucoBite, nikoli nově ověřenou aktuální smluvní kvótu poskytovatele.

USDA používá api.nal.usda.gov/fdc/v1/foods/search, timeout 10 sekund a USDA_API_KEY z prostředí. Bez klíče se doplněk přeskočí. Tento modul pro USDA vlastní limiter neobsahuje.

## User-Agent

Platný OFF_USER_AGENT přebije celé skládání. Jinak vzniká GlucoBite/verze (OFF_CONTACT). Normalizace odstraní CR/LF/tab, převede rozložitelnou diakritiku a požaduje ASCII. Nepřevoditelné znaky, například emoji, způsobí odmítnutí nastavení.

Chybějící kontakt se nenahradí vymyšlenou adresou: odešle se text contact not configured a jednorázové varování. Neplatné hodnoty se logují pouze názvem nastavení, nikoli samotným kontaktem. Jiné diagnostické větve služby mohou do logu zapisovat kód nebo dotaz; nejde o totéž jako omezená agregace nenalezených položek.

Helper neověřuje skutečnou e-mailovou syntaxi, nekolabuje všechny mezery a nefiltruje všechny řídicí ASCII znaky. Název „bezpečná hlavička“ proto nelze rozšířit na obecnou záruku přijatelnosti libovolného vstupu v celé transportní vrstvě.

## Sken a obnova serverové cache

Sken ořízne kód a hledá první řádek s přesnou shodou a last_fetched_at nejméně now−30dní. Hraniční datum je zahrnuté. Navíc musí projít _needs_refresh.

Needs_refresh je true u off/usda bez last_fetched_at nebo u off, kde jsou kód i source_id neprázdné a liší se. Jiné zdroje jej mají false. Funkce sama nekontroluje stáří; to je samostatná podmínka skenového SELECT. Textové hledání a detail proto mohou vrátit starší konzistentní položku s needs_refresh=false.

Při nepoužitelné cache se provede limiter a případné HTTP. Externí 200/404 se zkoumá podle JSON: status musí být roven 1 a product_name neprázdný. Anglický název bez product_name tuto podmínku nenahradí, ačkoli obecný převodník umí anglickou náhradu.

HTTP 404 bez použitelného JSON znamená nenalezeno; HTTP 200 s vadným tělem nebo bez status znamená off_neodpovedel. Jiný stav HTTP je off_neodpovedel. Nekonzistentní 404 s JSONstatus1 a názvem může projít jako nalezený produkt, protože rozhodování výslovně přijímá oba HTTP stavy.

Výjimky při fetch se mění na off_neodpovedel. Konverze produktu, upsert a commit však stojí až za tímto catch a jejich chyby mohou uniknout. Stará serverová cache se při výpadku jako záložní výsledek nevrací. Mobil může použít vlastní zálohu.

Převodník bere code přímo z odpovědi produktu jako barcode i source_id; v této funkci se neporovnává s požadovaným kódem. Důvěra v externí strukturu je další hranice kontraktu, nikoli ověřený důkaz shody libovolné odpovědi.

## Převod živin a původu

OFF převodník kopíruje živiny na 100g, český a základní název, značku, porci, zdroj a kategorii. Confidence B používá jen pro completeness>0,7, jinakC. Nejde o samostatné ověření etikety. Čísla nesanitizuje, neodvozuje energii a neodečítá vlákninu.

Porce je jednoduchá regex extrakce čísla předg. „1 bar (40g)“ dá 40, „2×20g“ dá 20, kg ani ml se nepřepočítávají. Záporné znaménko nebo jiná čísla v textu parser nemusí chápat podle lidského významu.

USDA vytváří mapu nutrientName→value. Pozdější stejné jméno živiny přepíše dřívější bez rozlišení jednotek. Používá konkrétní názvy sacharidů, tuku, bílkovin, energie, vlákniny a cukrů; chybějící položky zůstávají neznámé. Source je usda, source_id text fdcId a confidenceA podle kódu, nikoli nové validace konkrétního záznamu.

Výstup doplňuje carbs_include_fiber: usda true, bls false, ostatní null. Pro USDA připojí českou poznámku „Sacharidy včetně vlákniny (USDA) — ověřte na etiketě.“ Hodnotu sacharidů přitom nemění. Tento popis vysvětluje značení implementace; samostatné významy výživy jsou v [nutričním kontraktu](vyziva-mobilni-jadro.md).

## Aktualizace řádků a transakční hranice

Upsert nejprve hledá podle neprázdného barcode. Když nic nenajde, smí hledat podle name+source pouze mezi řádky bez barcode a se shodným source_id. Chybějící či prázdné source_id připouští NULL nebo prázdný string. Tím se omezuje přepis dvou různých produktů stejného názvu.

Existující řádek aktualizuje jen nenull příchozí hodnoty v povoleném seznamu polí. Nula a prázdný string jsou přijaté hodnoty, None starou hodnotu nesmaže. Výsledek proto může obsahovat starší živinu, kterou nová odpověď neposlala. Source existujícího řádku se nemění; chybějící barcode může být doplněn. Last_fetched_at a updated_at se přesto posunou na nynějšíUTC.

Nový řádek se přidá do session. Samotný helper nemá flush, commit, rollback ani zámek; neprokazuje souběžnou unikátnost operace. Transakci dokončuje jeho volající.

Sken provede commit a případnou chybu propustí. Hybridní hledání má naopak catch kolem přidávání a commitu: zaloguje chybu a může vrátit nasbírané výsledky. Při chybě druhého produktu může být první v odpovědi, ale bez sourceoff, protože označení zdroje se přidává až po dokončení smyčky.

USDA při výjimce vrací celý prázdný doplněk, i když už některé objekty přidalo do session. Vlastní rollback zde není. Skutečnou životnost a pozdější rollback session řídí okolní vrstva; paměťové ověření nepotvrzuje trvalý stav DB.

Externí výsledky hledání se do odpovědi přidávají jako převedené slovníky, nikoli jako serializace uloženého ORM řádku. Mohou proto postrádat serverovéid, zatímco místní výsledek jej má. Mobilní model s nullableid na tuto rozdílnost navazuje.

## Stav zdrojů není záruka úplnosti

Interní stav OFF je odpovedel, limit, chyba nebo nevolano. Odpovedel znamená alespoň jednu úspěšnou hledací odpověď, ne jistotu správnosti produktů či commitu. Česká 200 s chybějícím seznamem produktů se vyhodnotí jako prázdná úspěšná odpověď. Chyba světového doplňku nepřepíše již získaný stav odpovedel české části.

Sources=["off"] se může objevit i po české odpovědi, jejíž všechny produkty se odfiltrují jako duplicitní. Naopak částečně přidaný externí produkt při následné výjimce může být vrácen ještě bez připsání zdrojeoff. Seznam sources proto není samostatným transakčním auditem každé položky.

[Provozní metrika](../provoz/potraviny-nenalezeno.md) pracuje až s finálním seznamem a stavem OFF. Má vlastní strop, perzistenci a filtry; její čísla nelze bez dalšího zaměnit za celkovou dostupnost externích databází.

## Rozsah důkazu

[Původ a rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-potraviny-hledani-server) uvádí původní AST služby, skutečný ORM model, kompilaci SQLAlchemy a řízené náhrady DB, HTTP, nastavení a času. BLS normalizace a znakové konstanty byly převzaty z kódu; synonymní seznam byl umělý a skutečný datový katalog se nečetl.

[Výsledky](../vyvoj/overeni-dokumentace.md#overeni-potraviny-hledani-server) a [Rozsah kontroly dotazů](../vyvoj/overeni-dokumentace.md#overeni-potraviny-hledani-server) nepředstavují test PostgreSQL kolace, zámků, unikátních omezení ani skutečného commitu. Nebylo použito připojení OFF/USDA, tajný klíč, účet nebo provozní DB. Tato hranice je zvlášť důležitá při interpretaci částečných odpovědí a souběhu upsert.

[Základní seed katalog](../provoz/zakladni-katalog-potravin.md) má vlastní cestu zápisu. Aktuální pevné položky se ukládají jako manual/restaurant; nejde o stejný upsert jako OFF/USDA ani o automatické stahování aktuálních etiket.

[Samostatný výklad BLS](bls-katalog.md) rozebírá načítání synonym, definici živin, vlastní A/B a vazbu na ruční import. Přítomnost JSON sama nevytváří řádky veřejného katalogu.

## Stav nedostupnosti v odpovědi hledání

Současný router po doplnění USDA a metrice hledání přidá source_unavailable=true s reason=off_unavailable při off_stav=chyba nebo reason=off_rate_limited při off_stav=limit. Částečné výsledky a HTTP 200 zachová. Nevoláno kvůli dostatku místních výsledků a odpovedel mají původní tvar bez těchto klíčů. Úspěšné české hledání s neúspěšným světovým doplňkem zůstane odpovedel. [Výklad kontraktu](../api/potraviny-hledani.md#nedostupnost-zdroje-a-dilci-vysledek) obsahuje význam pro klienta; samotná chybějící značka není zárukou úplnosti.
