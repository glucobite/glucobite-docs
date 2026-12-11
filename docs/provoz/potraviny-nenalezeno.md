# Nenalezené potraviny: co provozní měření skutečně počítá

[Provoz](README.md) · [API přehledu](../api/potraviny-nenalezeno.md) · [Reference 19 částí](../reference/backend/potraviny-nenalezeno.md) · [Skenování](../uzivatel/skenovani-potravin.md)

Tato metrika pomáhá zjistit, jaké kódy a texty lidé hledají bez použitelného výsledku. Má podpořit rozhodování o katalogu a zdrojích potravin. Není seznamem jídel, vyhodnocením výživy ani důkazem, že daný výrobek v externí databázi neexistuje.

Vlastník: backend / provoz. Zdrojové větve včetně U7 byly ověřeny 15.10.2026 v112 kontrolách původního Pythonu a provozního handleru. Použily se pouze syntetické soubory pod dokumentací. Nasazení backendu 1.39.0 je samostatný stav v [evidenci verzí](../zmeny/vydani.md).

## Dva druhy požadavků

**Sken** pracuje s čárovým kódem. Po dokončení serverového lookup router předá službě kód a stav cache, off, nenalezeno nebo off_neodpovedel. Při vyčerpání vlastního produktového limiteru U7 odpoví 503 a do metriky nezapíše ani pokus.

**Hledání** pracuje s textovým dotazem. Router zapíše počet výsledků až po případném doplnění USDA. Nula znamená prázdný seznam skutečně předávaný klientovi. Stav odpovědi OFF pochází z hlavní hledací služby.

Záznam není veden po uživateli. Opakovaný požadavek se počítá znovu; není zde identifikátor jedinečného pokusu, deduplikace podle osoby ani omezení na jednu událost za den.

| Situace | Celkem | Nenalezená položka | OFF neodpověděl |
|---|---:|---:|---:|
| Sken z cache nebo nalezený u OFF | +1 | ne | ne |
| Sken, OFF odpověděl nenalezením | +1 | +1 při platném kódu | ne |
| Sken, chyba/timeout externího OFF | +1 | +1 při platném kódu | +1 |
| Sken, vlastní limiter je plný | beze změny | ne | ne |
| Hledání s alespoň jedním výsledkem | +1 | ne | ne |
| Hledání bez výsledku, alespoň jedno hledání OFF odpovědělo | +1 | +1 při přijatém textu | ne |
| Hledání bez výsledku, OFF chyba/nevolán/limit | +1 | +1 při přijatém textu | +1 |

Limit textového hledání se tedy počítá, zatímco vlastní limit skenu U7 nikoli. Podíly obou druhů nejsou měřením téže události se stejnou definicí jmenovatele.

Neplatný kód nebo filtrovaný text obvykle zvýší celkem, ale nemá vlastní řádek v seznamu. Výjimka před vstupem do čítače může přeskočit i jmenovatel. Obálky zaznamenání zachytí Exception, aby samotná metrika běžně nezastavila odpověď potravin.

## Jak číst přehled

| Pole | Význam |
|---|---|
| od | UTC den založení/načtený počátek evidence; není čas posledního úspěšného zápisu |
| celkem.sken / celkem.hledani | Souhrnný počet započtených požadavků daného druhu |
| nenalezeno_unikatnich | Počet právě uchovaných různých kódů/dotazů |
| nenalezeno_vyskytu | Součet pocet u právě uchovaných položek |
| sken / hledani | Nejčastější uchované položky, omezené parametrem top |
| strop_polozek | Maximální počet uchovaných klíčů na druh,2000 |
| poznamka | Textová vysvětlivka; není samostatná kontrola kvality dat |

Každý řádek obsahuje ean nebo dotaz, pocet, off_neodpovedel, prvni, posledni a dopočtené pocet_off_odpovedel. Poslední hodnota je rozdíl pocet−off_neodpovedel **uvnitř nenalezené podmnožiny**. Nejde o počet nalezených potravin.

Pořadí je četnost sestupně, poslední den od nejnovějšího a pak klíč vzestupně. První a poslední výskyt mají pouze UTC datum. Dva požadavky kolem místní půlnoci mohou patřit stejnému UTC dni.

Parametr top omezuje jen délku dvou seznamů. Souhrnné počty nadále pokrývají všechny uchované položky, ne pouze zobrazený výřez. Žádné z těchto polí není automaticky počet lidí nebo jedinečných výrobků: například odlišné texty pro jeden výrobek jsou různé klíče.

## Strop a vyřazování mění význam součtů

Při 2000 položkách daného druhu se před vložením nového klíče odstraní nejméně četná položka. Při shodě četnosti se vybere nejstarší poslední den, při další shodě lexikograficky první klíč.

Celkem se nezmenší, ale výskyty odstraněné položky ze součtu nenalezeno_vyskytu zmizí. Nový pozdější výskyt téhož klíče začíná znovu od jedné. Součet uchovaných nenalezených výskytů dělený celkem proto nemusí vyjadřovat úplný historický podíl neúspěchů.

Příklad s umělým stropem 2: čaj dvakrát, káva jednou, poté mléko jednou. Po vyřazení kávy je celkem 4, ale součet uchovaných výskytů 3. Zobrazení top 1 ukáže jen čaj s počtem 2; souhrn uchovaných výskytů zůstane 3.

## Které klíče se uchovají

Sken přijímá string po oříznutí mezer, délku 8/12/13/14 a správnou kontrolní číslici. Kontrola zkoumá číselnou strukturu, nikoli existenci výrobku či registraci GTIN. Přijme i samé nuly. Isdigit není omezeno na ASCII; převoditelné číslice Unicode projdou, některé jiné znaky mohou při int vyvolat zachycenou chybu.

Text hledání se převede do NFC, na malá písmena, sloučí whitespace a ořízne. Méně než dva znaky se odmítnou. Přítomnost @ nebo šesti a více číslic v řadě po odstranění mezer, teček, lomítek a pomlček odmítne celý text. Poté se klíč zkrátí na 60 znaků; dvě delší odlišná zadání mohou skončit pod stejným klíčem.

**Tento filtr není úplnou anonymizací.** Neuchovává se user_id ani IP a přesný čas se redukuje na den, ale samotný text může obsahovat jméno nebo jiný osobní údaj. Tvrzení komentářů „žádná osobní data“ je proto širší než skutečná záruka programu. Přehled se má vykládat jako omezený agregát textových dotazů, ne jako matematicky anonymní dataset. V dokumentačním ověření nebyl čten žádný skutečný dotaz.

## Uložení a obnova paměti

Soubor food_not_found.json leží v rodiči nakonfigurovaného upload_dir. Čtení je líné: první použití připraví prázdný stav, případně přidá očištěná data ze souboru. Další volání vracejí tutéž mapu v paměti. Změna souboru jiným procesem se sama znovu nenačte.

Požadavky nastavují příznak změny. Zápis se zkusí při zaznamenání události, nejvýše jednou za 60 sekund od posledního načtení či pokusu o zápis. Není doložen samostatný časovač ani volání nuceného zápisu při ukončení aplikace. Po poslední události se tedy uložený stav nemusí sám dorovnat.

Soubor nevzniká nutně při prvním nenalezeném skenu. I úspěšný požadavek mění jmenovatel; záleží na uplynutí intervalu a dalším volání zápisu. Před prvním úspěšným uložením může restart zahodit celý dosavadní paměťový sběr.

Zápis připraví JSON do food_not_found.json.tmp a nahradí cíl pomocí os.replace. Úspěch vymaže příznak změny. Selhání jej ponechá a posune čas dalšího pokusu; při selhání nahrazení může zůstat dočasný soubor. Není zde fsync ani zámek pro více procesů. Atomické nahrazení souboru není zárukou zachování posledních změn při výpadku napájení nebo souběhu pracovníků.

Funkce reset je testovací pomocník: zapomene paměť i neuložené změny, ale soubor nechá existovat. Nejde o veřejné tlačítko pro nulování provozní statistiky.

## Vadný soubor a význam prázdného přehledu

Načtení ponechá jen známá pole. Čítače převádí na int a omezuje neodpovězené do 0..pocet; textové dny pouze zkracuje na deset znaků, neověřuje kalendář. Verzi formátu uloženou v souboru samostatně nevaliduje. Klíče musí být již normalizované. Při dosažení stropu se přijmou první platné položky podle pořadí souboru, nikoli nejčetnější položky z celého souboru.

Široce zachycená chyba čtení či převodu vytvoří varování food_not_found.nacteni_selhalo a služba dál vrátí prázdný nebo částečně načtený stav. Ten zůstane v paměti do resetu či restartu. Přehled nevrací samostatný příznak této chyby.

**Prázdné tabulky a HTTP 200 proto samy nedokazují, že se dosud nic nehledalo.** Mohou odpovídat skutečné nule, chybějícímu souboru, neuloženému předchozímu sběru nebo chybě čtení. Nová obálka dohledu zachytává výjimky, které uniknou z přehledu; o chybě spolknuté uvnitř načítání se nedozví a podle současného kódu může vrátit ok/fresh.

## Přístupy a záloha

Přímá [provozní API cesta](../api/potraviny-nenalezeno.md) používá STATUS_API_KEY v hlavičce X-API-Key. Nová cesta administrace dohledu je jiná: vyžaduje service key i oprávnění správce a přidává obálku stavu. Toto rozdělení není důvodem považovat obsah textu za automaticky anonymní.

Záloha může zachytit jen stav, který již byl uložen na disk. Přidání souboru do zálohovacího skriptu U7 samo nevyvolává flush paměti. Pro úplnost kopie, její přenos na NAS a obnovu je nutné posuzovat také zálohovací postup;112 zdejších kontrol je neověřovalo.

## Doložení a hranice

[Původ a rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-potraviny-nenalezeno) dokládá původní AST funkcí, nastavení výhradně do dokumentační složky a řízené hodiny. JSON, souborové operace a výměna cíle proběhly na skutečných syntetických souborech; selhání replace bylo řízené. [112 výsledků](../vyvoj/overeni-dokumentace.md#overeni-potraviny-nenalezeno) zahrnuje počítání, filtry, interval, obnovu, chyby, strop i skutečný FastAPI handler bez síťového serveru.

Nebyla čtena provozní statistika, skutečný účet, DB ani tajné nastavení. Není ověřen pád procesu během zápisu, více pracovníků, fyzická ztráta disku, záloha/obnova či zobrazení dohledu v prohlížeči.

[Příručka stránky Potraviny v dohledu](../dohled/potraviny.md) popisuje dvě tabulky, jejich chybové stavy a použití výsledků. [Zálohování evidence](aplikacni-zaloha.md) je ověřeno samostatně; nepřinutí paměťový stav k zápisu.
