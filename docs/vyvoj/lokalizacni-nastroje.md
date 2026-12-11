# Údržba lokalizace vlastními nástroji

[Vývoj](README.md) · [Původ textů a verzí](lokalizace-a-verzove-konstanty.md) · [Reference přidávání](../reference/mobile/lokalizacni-nastroje-add.md) · [Reference checkeru](../reference/mobile/lokalizacni-nastroje-check.md) · [Reference generátoru](../reference/mobile/lokalizacni-nastroje-gen.md)

Tři Python nástroje v `mobile/tool` pomáhají udržovat překlady a jejich Dart rozhraní. Nejsou běhovou funkcí aplikace. Změna textu v ARB sama nezmění již sestavené nebo nainstalované APK. Tato kapitola popisuje současný zdroj všech tří helperů, nikoli nově provedené generování či kompilaci.

Textové zdroje jsou `mobile/lib/l10n/app_cs.arb`, `app_en.arb` a `app_sk.arb`. Angličtina určuje množinu i pořadí klíčů a parametrů generátoru. Z nich vzniká abstraktní `app_localizations.dart` a tři jazykové implementace. Konfigurace `mobile/l10n.yaml` určuje stejnou složku, šablonu `app_en.arb`, výstup a třídu `AppLocalizations`. Python helper má tyto volby také vlastními konstantami; nečte automaticky celý konfigurační soubor Flutteru.

## Který nástroj zvolit

| Úkol | Nástroj a režim | Co skutečně ověří nebo změní |
|---|---|---|
| Posoudit dávku nových klíčů | `l10n_add.py --validate cesta.json` | Načte dávku i současné tři ARB a zkontroluje vlastní pravidla; nic nezapíše a nespustí generátor. |
| Přidat nové klíče | `l10n_add.py cesta.json` | Po logické validaci zapisuje jednotlivé ARB a potom spustí Python generátor. Není obecný přepisovač stávajících překladů. |
| Ověřit textovou shodu generovaných souborů | `l10n_gen.py --check` | V paměti sestaví očekávané čtyři soubory a porovná je se současnými texty. Bez zápisu. |
| Přegenerovat vlastní podporovanou podmnožinu | `l10n_gen.py` | Připraví čtyři obsahy a postupně přepíše ty, které se liší. |
| Hledat nesoulad ARB a pravděpodobného použití | `l10n_check.py` | Zkontroluje ARB, spustí generátor v `--check` a provede regexové odhady v `lib/` a `test/`. |
| Zahrnout rozpracované známé názvy | `l10n_check.py --with-batches` | Do známých signatur přidá dosud chybějící klíče dávek. Generátor přesto kontroluje současné ARB, nikoli sloučený budoucí stav. |

Uvedené příkazy jsou popisem určeným vývojáři. V tomto dokumentačním běhu nebyl žádný z nich vykonán. Cesty k ARB jsou odvozené od umístění helperu; cesty dávek určuje volající. Přepínače se hledají jako přesné členy argumentů, nejde o plnohodnotný parser příkazové řádky.

## Formát dávky a příprava změny

Dávka je JSON seznam objektů. Každá položka nese `key`, tři neprázdné texty `cs`, `en`, `sk` a volitelnou mapu `placeholders`. Typ placeholderu je text `String` nebo `int`. Následuje čistě syntetická neprovedená ukázka:

```json
[
  {
    "key": "sampleGreeting",
    "cs": "Ahoj {name}",
    "en": "Hello {name}",
    "sk": "Ahoj {name}",
    "placeholders": {"name": "String"}
  }
]
```

Nový klíč má projít regexem `^[a-z][A-Za-z0-9]*$`; toto pravidlo samo není úplnou validací identifikátoru Dartu. Helper samostatně neověřuje jména placeholderů jako jazykové identifikátory. Místo automatického opakování všech historických dávek vyberte dávku skutečně odpovídající zamýšlené změně. [Historie textů](lokalizace-a-verzove-konstanty.md) například rozlišuje starší U8 a pozdější U9F1, které mají odlišné znění stejného klíče.

V `l10n_add` se všechny položky nejprve načtou a logicky zkontrolují. Shromážděné chyby zastaví běžné zápisy. Opakovaný klíč v dávkách je chybou i tehdy, pokud mají položky stejné texty. Prázdný či neřetězcový překlad je chyba. Použité názvy placeholderů se odhadují regexem; nerozpoznaný název bez metadat se hlásí ve všech jazycích, metadata nepoužitá ve zprávě se výslovně odmítají jen u češtiny.

Při již existujícím klíči se rozhoduje podle jeho přítomnosti v anglickém ARB a shody všech tří textů. Při stejné trojici se položka přeskočí; existující metadata se s dávkou neporovnají. Při jiném textu helper selže a stávající překlad tímto mechanismem neopraví. Stejné texty proto neznamenají shodný datový kontrakt parametrů.

## Validace není společná transakce

<a id="calc-l10n-batch-write"></a>

Po logické validaci následuje samostatná fáze po jazycích v pořadí cs, en, sk. Helper textově odebere poslední `}`, připojí nové položky a případná `@key` metadata, ověří vzniklý JSON a přepíše daný soubor s LF. Až po třetím zápisu spustí `l10n_gen.py` stejným interpretem Pythonu.

Selhání zápisu druhého jazyka nebo následného generátoru nevrátí první zápis. Ani zjištění všech vstupních chyb předem nepokrývá pozdější chyby disku, serializace a podprocesu. Bez nových klíčů se běžná cesta přesto může dotknout koncového formátování ARB a vyvolat generátor. Není zde souborový zámek ani ochrana před úpravou stejného ARB jiným procesem.

Generátor se liší v jednom konkrétním bodě: všechny čtyři výsledné obsahy připraví v paměti před prvním cílovým zápisem. Následné čtení a přepis souborů ale opět probíhá jednotlivě bez společného rollbacku. Každý cíl nejprve otevírá ke čtení, takže chybějící soubor není automaticky nově vytvořenou výchozí šablonou.

Při skutečné vývojové změně posuzujte rozdíly všech dotčených souborů a při částečném selhání nejprve určete, co se už změnilo. Samotné opakování helperu neprokazuje obnovení původního stavu ani bezpečný přenos starých metadat. Dokumentace aplikaci ani soubory za vývojáře nepřepisuje.

## Kolize textů, metadat a JSON klíčů

Načítání používá `OrderedDict`. Opakované stejné jméno objektu se při tomto převodu sloučí; checker už nevidí původní počet výskytů. Jeho porovnání délky seznamu klíčů s množinou proto není důkazem nepřítomnosti duplicit v původním JSON. Obecné chování dekodéru a možnost vlastního `object_pairs_hook` popisuje [oficiální dokumentace Pythonu](https://docs.python.org/3.12/library/json.html#repeated-names-within-an-object); zdejší hook nevytváří kontrolu opakování.

Přidávač také neposuzuje všechny kolize před textovým připojením: když chybí textový klíč v en, ale zůstává v cs/sk nebo už existuje `@key`, může novou položku připojit pod již použitým jménem. Následné `json.loads(out)` takový soubor samo neodmítne jako neplatnou syntaxi. Jde o odvozenou možnost kódu, nikoli tvrzení, že současné skutečné ARB tuto vadu obsahují.

Metadata nejsou další překladový text. Placeholdery určují podpis metody a pořadí argumentů. Checker porovnává jejich JSON se seřazenými klíči, zatímco generátor přebírá pořadí z en. Shoda obsahu metadat mezi jazyky a zachování jejich původního pořadí tedy nejsou tatáž kontrola.

## Co hledá checker

<a id="calc-l10n-checker-heuristics"></a>

`l10n_check` nejprve vyžaduje všechny tři načtené ARB. Porovná textové klíče s en, placeholderová metadata a regexem rozpoznané použití parametrů. Pak spustí Python generátor s `--check`; nenulový exit převádí do chyby s připojeným stdout. stderr podprocesu do této zprávy nepřipojuje. Chyba jako useknutý parserový vstup proto nemusí dát stejně podrobné vysvětlení jako běžný rozdíl souborů.

V `lib/` a `test/` hledá Dart soubory. Souborové položky přímo ve složce `lib/l10n` přeskočí; prostý `continue` ale sám neodřízne případné vnořené podadresáře z `os.walk`. Přípona `.dart` se porovnává přesně.

Import se hledá regexem v původním textu, použití `AppLocalizations` a přístupy po zjednodušeném odstranění komentářů. Řetězce tento krok ponechává. Checker proto může vidět text připomínající kód uvnitř řetězce, nebo přijmout importový vzor napsaný v komentáři. Identifikace proměnných a přístupů pokrývá jen konkrétní vzory; není to typový strom Dartu.

U rozpoznaného známého klíče odliší getter bez závorek a metodu s parametry. Počet argumentů odhaduje závorkami a čárkami; generické úhlové závorky a všechny druhy řetězců neparsuje úplně. `inside_const` prochází text zpět, v konkrétních větvích se dívá jen 40 nebo 120 znaků nazpět. Pozitivní i negativní výsledek proto patří k omezené heuristice.

Osiřelé klíče odvozuje zvláštním druhým čtením z názvů za tečkou, ne jen ze skutečně typovaných lokalizačních přístupů. `TODO l10n` počítá doslovně v `lib/`. Obojí pouze vypíše a samo nepřidá chybu. `report` ukončí proces 1 jen při neprázdném `errors`; varování sama nestačí. Modulové seznamy se při novém vstupu do `main` automaticky nemažou.

## Podmnožina zpráv a plurálů

<a id="calc-l10n-message-parser"></a>

Vlastní parser rozpoznává obyčejný text, `{name}` a `{count, plural, ...}`. Výsledkem jsou uzly text, ph a plural; při generování se přidává interní plural_ref. Podporuje více vrchních plurálů a text kolem nich. Vnořený plural odmítá. Jiné řídicí konstrukce jako select nejsou implementované.

U parametrických zpráv smí metadata obsahovat pouze typ `String` nebo `int` a u každého placeholderu pouze klíč `type`. Formátování čísel či dat jako další vlastnost helper nepodporuje. Prostý text bez parametrů se generuje jako getter, text s metadaty jako metoda. Metoda může mít deklarovaný parametr, který konkrétní jazyková zpráva nevyužije; samotný generátor takové úplné srovnání neprovádí.

Parser přijme větve `zero`, `one`, `two`, `few`, `many`, `other` a přesné zápisy `=0`, `=1`, `=2`, které převede na stejnojmenné zero/one/two. Vstupní pořadí uloží, generátor jej při zápisu pojmenovaných argumentů obrací. Výběr textu se provede teprve ve vygenerovaném Dartu voláním `intl.Intl.pluralLogic` s `localeName`; Python helper tuto knihovnu nevolá.

Chybějící `other`, opakovaná větev ani kombinace `=1` a `one` nejsou v tomto parseru odmítnuté. Řídicí placeholder se později ověří jen na přítomnost v metadatech, nikoli samostatně na typ `int`. Přečtený veřejný zdroj závislosti intl 0.20.2 odpovídající pubspec.lock deklaruje `pluralLogic<T>(num howMany, {required T other, ...})`. Chybějící other a String místo num tedy nejsou splněním této cílové smlouvy. Výsledek nelze prohlásit za platný Dart jen proto, že Python doběhl. `--check` porovnává vlastní očekávaný text; není překladačem výstupu.

Apostrofové quoting a zvláštní význam `#` parser obecně nezpracovává; znaky skenuje vlastními pravidly. Při neúplném vstupu může místo popisného SystemExit vzniknout IndexError nebo assert. Označení ICU v komentáři proto znamená použitou tematickou podmnožinu, nikoli doloženou podporu celého standardu.

## Escapování, šířka a převzatá šablona

<a id="calc-l10n-format-width"></a>

`esc_plain` připravuje prostý text pro Dart řetězec a navíc escapuje dolar; `esc_doc` připravuje citovanou zprávu pro dokumentační komentář a dolar ponechá. Popis `description` se do komentáře vkládá jinou cestou přímo. Tyto pomocné funkce nepředstavují úplný parser všech vlastností cílového jazyka.

`WIDTH = 80` není všude měřen stejným způsobem. Podpisy metod i jednoduché gettery používají Python `len`; konkrétní řádky pluralových větví používají `dart_len`, tedy počet UTF-16 jednotek. Znak mimo BMP má v těchto veličinách odlišný počet. Velmi dlouhý jednotlivý parametr nemá obecnou záruku přísného dodržení šířky. Nástroj sám nevolá `dart format`.

Abstraktní hlavičku a patičku bere generátor ze současného `app_localizations.dart` podle přesných markerů `static const List<Locale> supportedLocales`, první další dokumentační řádky a `class _AppLocalizationsDelegate`. Chybějící marker vyvolá chybu. Nástroj tedy potřebuje existující odpovídající rámec; není úplně nezávislým vytvořením knihovny od nuly.

## Vztah k CI a skutečnému sestavení

Přečtená `.github/workflows/ci.yml` má mobilní kroky `flutter pub get`, `flutter analyze` a `flutter test`. U pub get poznamenává souvislost s `generate: true`, které je v současném pubspec skutečně deklarované. V tomto workflow není přímý příkaz pro vlastní Python helpery. Deklarace workflow není důkazem jeho aktuálního úspěšného běhu.

V testovém zdroji U15 je statické očekávání délky pluralových řádků a přítomnosti `dart_len`. Test sám výslovně nevolá Python generátor. Není proto důkazem vykonané shody všech větví formatteru, úplného ICU parseru ani kompilace libovolné nové dávky. Dříve přijaté kontroly konkrétních lokalizačních metod s intl zůstávají důkazy svých konkrétních snímků a nejsou novým testem těchto helperů.

## Platnost a ověření

Popis odpovídá zdrojovému snímku 25. října 2026. Celé tři helpery, jejich volající a potřebné kontrakty byly přezkoumány a nezávisle zkontrolovány. Nástroje ani generování, kompilace či modelové scénáře při tomto přezkumu nebyly spuštěny. Konkrétní stav aplikace popisuje [evidence vydání](../zmeny/vydani.md).
