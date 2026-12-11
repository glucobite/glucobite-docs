# Reference funkcí textového modulu

Čtyři původní ID jsou zachována; runtime/SQL případů 0, callback rolí 0. Přesné bajtové rozsahy a SHA jsou v `presne-definice.json`.

## _odstran_ridici

`_odstran_ridici(text: str) -> str` — `SYMBOL-8a8bdcf7651be4b3`, řádky 17–19.

**Účel:** Odstraní přesně určené ASCII řídicí znaky z mezivýsledku sanitizace, aby odstranění neviditelného znaku později neodhalilo další začátek tagu.

**Vstupy:** text:str, bez převodu None/čísel na text. Vzor je U+0000–0008,U+000B,U+000C,U+000E–001F,U+007F. Tab U+0009 a LF/CR U+000A/U+000D nezahrnuje.

**Výstup:** Nový str po re.sub; může být prázdný. Nezkracuje délku na databázový limit, neřeší HTML entity ani obecnou množinu Unicode control/format znaků.

**Postup:** Předkompilovaný _RIDICI_ZNAKY nahradí každý výskyt prázdným řetězcem. Žádné trimování; jeho veřejný caller sanitize_text ořezává až později.

**Vedlejší účinky:** Žádné I/O, DB, logování, čas nebo změna argumentu. Čte modulový regex.

**Chyby:** Bez zachycení chyb. Nekompatibilní typ včetně None vede na TypeError knihovního regexu; anotace není runtime převod.

**Volající:** sanitize_text jej volá před smyčkou; _jedno_kolo po Bleach a html.unescape. Aktivní přímé externí volání v prohledaných produkčních modulech nenalezeno.

**Čas a souběh:** Synchronní čistý průchod regexem, bez await/lock/cache nebo kalendářní sémantiky. Doba závisí na velikosti textu.

## _jedno_kolo

`_jedno_kolo(text: str) -> str` — `SYMBOL-ab529c46d85ae6c1`, řádky 22–29.

**Účel:** Provede jednu vrstvu očištění HTML a dekódování entit pro opakovanou sanitizaci; jde o mezikrok, nikoli samostatně bezpečný výstup pro HTML.

**Vstupy:** text:str. Bleach dostává tags=[] a strip=True; ostatní volby jsou výchozí, včetně strip_comments=True v deklarované verzi 6.4.0.

**Výstup:** str: Bleach výsledek převedený html.unescape na Unicode a poté zbavený vybraných ASCII řídicích znaků. Dekódování může odhalit další tagovou podobu pro následující kolo.

**Postup:** Vnořená volání jsou v pořadí bleach.clean→html.unescape→_odstran_ridici. HTML5 pravidla referencí zahrnují i neplatné reference; nejde o ruční rekurzivní dekodér všech vrstev.

**Vedlejší účinky:** Žádný vlastní vnější zápis; vytvoří mezilehlé řetězce a použije knihovní HTML parser. Nezapisuje DB ani žádný sdílený Cleaner objekt v tomto modulu.

**Chyby:** Bez try/except. Chyby knihoven se propagují; Bleach dokumentuje TypeError pro netextový vstup. Není zde HTTP překlad chyby ani validační odpověď.

**Volající:** Jen sanitize_text ve smyčce do 10 kol. Veřejné služby používají vrchní sanitize_text, nikoli tento helper.

**Čas a souběh:** Synchronní výpočet bez hodin nebo await. Jeden průchod neznamená pevný bod; lokální mezivýsledek nesdílí stav s jiným voláním.

## sanitize_text

`sanitize_text(text: str) -> str` — `SYMBOL-2c723fe488232363`, řádky 32–67.

**Účel:** Připraví čistý text pro uložení a běžné zobrazení tím, že opakovaně odstraní HTML značky, dekóduje entity, odstraní vybrané řídicí znaky a zneškodní zbylé ASCII tagové začátky. Výstup není univerzální HTML/atributový escaper.

**Vstupy:** text:str bez None fallbacku, bez délkového limitu či jazykové validace. Konstanty:_MAX_VRSTEV_ENTIT=10 a regex<(?=[A-Za-z/!?]). Uvozovky, ampersandy a samostatné< mohou zůstat běžnými znaky.

**Výstup:** Oříznutý str, případně prázdný. Obvyklý ustálený výsledek je plain text; při vyčerpání 10měnícíchkol proběhne konzervativní Bleach fallback, který může ponechat escapovanou podobu. Nenahrazuje html.escape při HTML výstupu.

**Postup:** Nejprve _odstran_ridici. Až 10krát _jedno_kolo; rovnost dalsi==cleaned přeruší smyčku. Pouze normální vyčerpání bez break spustí else:bleach.clean(tags=[],strip=True). Nakonec každý< následovaný ASCII písmenem,/! nebo? nahradí< +mezera a vrátí cleaned.strip().

**Vedlejší účinky:** Žádná DB, soubor, síť, log ani úprava původního argumentu. Callery ukládají návratovou hodnotu; tuto persistenci nelze připsat samotné funkci. Neřeší SQL/JSON/URL escaping.

**Chyby:** Nedělá typovou/obsahovou validaci s vlastními chybami a nic nezachytává. None nebo nekompatibilní typ může selhat už v regexu. Prázdný výsledek sám není odmítnut. Chyby externí knihovny se propagují.

**Volající:** MealService.create/update a aliasy;MealCategoryService.create/update;MealEventService.create/update/_nutrition_after_update;SyncService.push_meal_events;meal_catalog_io.import_catalog;rescue._clean_unit_type/sync_items/log_rescue/update_rescue. Přesná jména a rozsahy vcteni-a-vazby.json. Report._esc je navazující výstupní ochrana,nikoli caller tohoto helperu.

**Čas a souběh:** Synchronní bez await,časové zóny nebo sdílené cache. Strop počtu kol není vstupní velikostní ani časový limit. Docstring deklaruje idempotenci,ale tento source-only blok neprokazuje univerzální idempotenci patologické větve po stropu.

## normalize_text

`normalize_text(text: str) -> str` — `SYMBOL-fee7743cb628335e`, řádky 70–78.

**Účel:** Vytvoří ztrátovou ASCII podobu názvu nebo dotazu pro diakriticky a velikostně necitlivější hledání/klíče. Nesanitizuje HTML a nedělá obecnou transliteraci.

**Vstupy:** text:str, Unicode. Žádná kontrola neprázdnosti nebo minimální délky po převodu; používá NFD,nikoli kompatibilitní NFKD.

**Výstup:** ASCII str s malými písmeny a oříznutými okraji. Ne-ASCII části,které po kanonickém rozkladu nezůstanou ASCII,se zahodí; různá jména mohou kolidovat a neprázdný vstup může skončit prázdný. Vnitřní mezery a ASCII interpunkce nejsou slučovány/odstraňovány.

**Postup:** unicodedata.normalize(NFD,text)→encode(ascii,ignore)→decode(utf-8)→lower()→strip(). Není to casefold a nerozkládá kompatibilitní znaky jako NFKD; ne-ASCII znaky bez ASCII rozkladu nejsou nahrazeny domnělým přepisem.

**Vedlejší účinky:** Žádné vlastní I/O ani mutace. Callery ukládají výsledek do name_normalized/alias_normalized, používají pro hledání nebo zněj dodatečně vytvářejí klíč; neřeší jedinečnost samo.

**Chyby:** Bez catch a vlastní validace; neřetězec selže v unicodedata.normalize. ASCII encoding s ignore úmyslně zahazuje nepřevoditelné znaky; následný decodeUTF8 má v běžné cestě jen platné ASCII bajty.

**Volající:** MealService.search/create/update a aliasy;MealCategoryService.create/update;meal_catalog_io.key_from_name/import_catalog. Seed/servisní skripty jsou mimo aktivní rozsah a nejsou vykonány. MealService.search ověřuje délku před normalizací, nikoli po ní.

**Čas a souběh:** Synchronní bez stavu,časových vstupů nebo await. Determinismus se vztahuje na stejný vstup a stejnou implementaci Unicode; deklarovaná serverová řadaPython3.12 používá svou Unicode databázi,ne zdejšíASThost3.14.
