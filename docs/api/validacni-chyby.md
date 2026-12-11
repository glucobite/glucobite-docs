# Validační chyby: zpráva pro člověka a pole pro klienta

[API](README.md) · [Reference pomocníků](../reference/backend/validacni-hlasky.md) · [Start serveru](../technika/start-serveru.md) · [Diagnostika](../uzivatel/diagnostika.md)

Chyba požadovaného pole, typu nebo meze může vzniknout ještě před spuštěním konkrétního endpointu. Společný handler RequestValidationError proto vrací HTTP 422 s vysvětlením a strojovými položkami. Pomocný modul validation_messages je čistá formátovací vrstva: vstup neopravuje, nerozhoduje o povolení dávky a není dalším validačním schématem.

## Co odpověď obsahuje

| Pole | Význam |
|---|---|
| error | Společný kód AppError.VALIDATION_ERROR. |
| message | Jedna hlavní lidská zpráva; při více chybách doplněn jejich počet. |
| detail | Seznam původních chyb po odstranění ctx a převodu input do JSON přijatelného tvaru. |
| field | Cesta k hlavnímu chybnému poli nebo null. |
| constraint | Pydantic chybový kód hlavní chyby nebo null. |
| value | Přijatá hodnota hlavní chyby, případně textová reprezentace nebo null. |
| limit | Vybraná mez z původního kontextu nebo null. |

Toto popisuje společný validační handler, ne každý možný HTTP 422. Endpoint může vrátit svou vlastní HTTPException s jinou doménovou strukturou. Klient má použít dostupná strojová pole, nikoli odvozovat podmínku parsováním české věty. Neúspěšný požadavek není potvrzení dokončení zamýšlené operace.

Handler zpracovává původní exc.errors() dvěma cestami. Detail odstraní ctx, který může obsahovat neserializovatelnou výjimku. Lidský popis naopak čte původní ctx, aby neztratil meze. Proto limit může být uveden nahoře, i když žádné ctx vdetail není.

## Výběr hlavní chyby

Pokud seznam obsahuje chybu s vlastním textem, má přednost před dřívější běžnou chybou meze. Prakticky se za vlastní považuje každý kód, který překladač nezná, s msg typu string. Nejde tedy jen o jistě rozpoznané doménové validátory. Když taková položka není, hlavní je první chyba v pořadí.

U vlastní věty se odstraní prefix Value error, nebo Assertion failed, a sjednotí bílé znaky. Anglický text se automaticky nepřeloží. Prázdný string se také může stát hlavní zprávou; při více chybách pak zůstane pouze dovětek o jejich počtu. Prázdný celý seznam má samostatnou obecnou českou odpověď.

Celý detail se kvůli výběru hlavní chyby nepřeskupuje. Souhrnné field se proto nemusí vztahovat k první položce detail. Klient, který chce zvýraznit všechna chybná pole, musí zpracovat seznam samostatně.

## Překládané kódy a opravný pokyn

Vestavěný překladač umí absenci údaje, číselné meze a násobky, konečnost, číselné typy, integer, boolean, některé textové formáty a délky, datum/čas/zónu, enum/literal, zakázané pole a tvar těla. Neobsahuje všechny myslitelné kódy Pydantic. Například neznámý kód může převzít původní anglickou msg; není doložené, že každá validační chyba bude vždy česky.

Známý kód vede na sestavení popisku pole, problému, opravného pokynu a společného dovětku. Ploché mapy mají názvy zejména pro porci, glykémii, IOB, sacharidy a dávku. Neznámé pole dostane obecný popisek a pokyn zkontrolovat hodnotu.

Cesta pole zachovává i vnoření a index, například items.0.portions. Taková cesta nenajde plochý klíč portions a nedostane jeho zvláštní vysvětlení jednotky porce. Prvky body/query/path/header se z cesty odstraňují, a to podle hodnoty na libovolném místě.

Mez se vybírá z ctx v pevném pořadí: ge,gt,le,lt,min_length,max_length,multiple_of,max_digits,decimal_places; potom obecný limit. Neodvozuje se znovu ze schématu. Chybějící nebo nesprávně dodaný kontext proto nelze považovat za spolehlivou cestu ke skutečnému nastavení meze.

## Zkrácená zpráva neznamená zkrácenou odpověď

Zobrazovací formát hodnoty rozlišuje null jako chybějící údaj, boolean jako ano/ne a čísla bez zbytečné desetinné nuly. Text pro tento výklad zkrátí na 80 znaků a přidá výpustku. Jednotky čísla z této vrstvy nevznikají automaticky; určuje je doména pole a popis endpointu.

Strojová value a detail.input nejsou omezeny stejnými 80 znaky. Jsonable ponechá běžné jednoduché hodnoty, NaN a nekonečno převede na text a ostatní objekty včetně slovníků a seznamů na celé str(objektu). Nejde o rekurzivní JSON zachování struktury ani o odstranění osobních údajů.

Pomocník describe_error pro chyby chybějícího pole či nesprávného tvaru těla potlačuje hlavní value, aby neopisoval celý požadavek. Vyšší handler ale tuto podmínku neuplatňuje na detail.input. V izolované kontrole syntetického vstupu {'synthetic_health':7} byla horní value=null, zatímco detail obsahoval text celého slovníku. Proto **nelze chybovou odpověď považovat za automaticky očištěný diagnostický výpis**. Předávání diagnostiky má vlastní pravidla popsaná v uživatelské příručce.

Číselné formátování se pokouší převést hodnotu na float. Velmi velký integer může vyvolat nezachycený OverflowError; syntetických 10**400 tuto větev doložilo. Jde o mez pomocné formátovací vrstvy, nikoli o běžně očekávanou zdravotní hodnotu. Typové omezení konkrétního endpointu a takový formátovací problém jsou různé části zpracování.

## Doménový text a jeho meze

Společný dovětek všech podporovaných vestavěných chyb říká, že se z čísel počítá dávka inzulínu. Handler jej může použít i mimo dávkovou kalkulačku, protože nerozlišuje endpoint podle tohoto účelu. Čtenář jej proto nemá vykládat jako důkaz, že každé odmítnuté pole skutečně vstupuje do návrhu dávky.

Některé opravné texty obsahují širší tvrzení o zdravotních hodnotách. Povolený interval vstupu je však softwarová mez konkrétního kontraktu. Sám o sobě nepotvrzuje poruchu senzoru ani nevylučuje skutečný zdravotní stav mimo tento interval. Dokumentace tyto věty neprezentuje jako odborně ověřené klinické závěry.

## Logování a ověření

Původní handler volá warning se zredigovanou cestou, verzí klienta, field, constraint, limit a počtem chyb. V tomto volání není raw value ani celé message. Skutečnou redakci cest, parsování verze a následnou telemetrickou infrastrukturu mají na starosti jiné moduly; jejich chování nelze odvodit pouze z této obálky.

86 kontrol vykonalo celý čistý modul, skutečné Pydantic chyby syntetického modelu a původní tělo společného handleru s místním JSONResponse. Main aplikace se neimportoval; logování, redakce cesty a verze klienta byly explicitní náhrady. Test nepoužil síť, skutečný účet, zdravotní data ani serverové logy. [Reference](../reference/backend/validacni-hlasky.md) zpřístupňuje všech 13 symbolů a jejich souvislosti.

## Současné opravné věty

Po přezkumu 22. října používají známé opravné pokyny vykání: například Zkontrolujte u jídla, Zadejte aktuální glykémii a Pošlete čas měření. Obecná náhradní zpráva je „Vstupní data nejsou validní. Zkontrolujte zadanou hodnotu a zkuste to znovu.“ Neznamená to jednotné vykání celého handleru: dovětek při více chybách stále obsahuje „najdeš je v poli detail“.

Všech 13 funkcí má proti přesně doložené staré revizi shodné AST. Celý soubor se liší jen přezkoumanými textovými konstantami. Dvanáct nových kontrol vykonalo současné opravné pokyny a jejich složení ve výsledné zprávě; původních 86 kontrol včetně Pydantic a vybraného společného handleru nebylo opakováno ani znovu započteno. Aktuální main handler zůstává v samostatné frontě změn. Tento dílčí přezkum nepotvrzuje novou HTTP cestu ani všechny změny backend/main.py.
