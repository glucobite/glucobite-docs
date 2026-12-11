# LibreLinkUp: normalizace hodnoty a výklad času

[Technická příručka](README.md) · [Devět úplných kontraktů](../reference/mobile/libre-linkup-hodnota-a-cas.md) · [Serverový příjem Libre](../medicina/prijem-libre.md) · [Pásmo telefonu a profilu](casove-pasmo-telefon-profil.md)

## Odpovědnost a skutečné vazby

`libre_link_up_glucose_parser.dart` je synchronní společná vrstva pro přijatou provider mapu a textový čas. Neobsahuje GetIt, Dio, Drift, přihlašování, načtení profilu nebo práci s účtem. Není to samostatné stahování CGM ani konečné rozhodnutí, zda bod použít pro zobrazení či alarm.

Foreground `LibreLinkUpService._parseGlucoseMeasurement` volá hodnotový parser, odmítne null, samostatně načte trend a timestamp a nepřijme čas po `DateTime.now()`. Případná nepoužitelná generace účtu se kontroluje až v calleru před emisí čtení. Jeho vlastní try/catch může převést parserovou výjimku na log a null; tím se ale samotný hodnotový helper nestává funkcí, která nikdy nevyhodí chybu.

Historická cesta doplňuje chybějící `GlucoseUnits` z širší odpovědi a volá stejný parser. Má vlastní výběr času, kontrolu existence, account guard a ukládání. Background cesta rovněž doplňuje jednotku, používá společný časový delegate a má vlastní future guard. Tyto omezené výřezy nejsou nový úplný přezkum LLU synchronizace, alarmové cesty, cache nebo celé databázové identity.

<a id="mobilni-hodnota"></a>
## Jednotka a hodnota: přesná mobilní smlouva

Společný faktor a serverové souvislosti popisuje `CALC-LIBRE-SERVER-PARSER`; mobilní rozdíl je jeho úzce oddělený kontrakt. Nevzniká nová klinická konstanta ani kopie místního zaokrouhleného převodu Nastavení.

| Vstup | Autorita výsledku | Nezbytná předchozí podmínka |
|---|---|---|
| `GlucoseUnits=0` a konečné číselné `ValueInMgPerDl` | Raw mg/dL; mmol/L vznikne dělením `18.0` | `Value` se přesto musí nejprve načíst jako nenulové `num` |
| `GlucoseUnits=0` a sekundární raw není konečné číslo | `Value`; mg/dL vznikne násobením `18.0` | `Value` projde nullable číselným castem |
| `GlucoseUnits=1` | Povinné `ValueInMgPerDl`; mmol/L dělením `18.0` | Matching raw je nenulové `num`; `Value` se nečte |
| Jiný kód, chybějící nebo nečíselná jednotka | Žádný DTO výsledek | Metoda vrací null v příslušné větvi |

Číselný kód musí být integrální: převod `toInt` a zpětné double porovnání odmítne například `0.5`. Textový kód nebo boolean není přijímané `num`. Vlastní finite guard ale není před `toInt`, takže nelze slibovat stejnou null větev pro libovolný nefinite číselný kód.

Matching hodnota se získává výrazem `as num?`. Chybějící/null vstup je jiný případ než přítomný řetězec nebo boolean: typová chyba nemusí skončit návratem null. Metoda kolem toho nemá try/catch. Ve větvi jednotky 0 naproti tomu druhotné raw testuje pomocí `is num` a `isFinite`; nevyhovující sekundární raw dovolí fallback na `Value`. To je výslovný rozdíl proti serverovému výběru vadného raw, popsaný v navazující kartě.

Přednost raw není kontrolou shody dvou nezávislých měření. Při syntetické dvojici `Value=7` a raw `90` použije parser raw a výsledný poměr `90/18`, bez porovnání se sedmi. Číselné Value zůstává povinné, ale při finite raw není rozhodující pro výslednou hodnotu. Při jeho chybění se platné raw samotné nepřijme.

Obě výsledná čísla musí být konečná a výsledné mmol/L musí ležet mezi `0.5` a `40.0` včetně. Nula tedy není výchozí zástupce neznámého výsledku. Parser nezaokrouhluje a nezná timestamp, trend, účet nebo stáří. Jeho enum označuje deklarovanou vstupní jednotku i tehdy, když výsledná mmol/L odvodil z raw mg/dL.

DTO samo má pouze tři final pole a const constructor s povinnými argumenty. Přímé hypotetické vytvoření DTO obchází vstupní pravidla parseru; typ double sám nezaručuje konečnost nebo poměr. Dokumentační příklad takové konstrukce netvrdí, že ji používá běžný caller.

<a id="mobilni-cas"></a>
## Absolutní čas a naivní wall-clock

**CALC-LLU-MOBILE-WALLCLOCK** popisuje technické rozpoznání formátu, cache lokace a fallback. Není statistickou časovou vahou, potvrzením profilové zóny ani klinickou heuristikou.

První pokus je `DateTime.tryParse(ts)`. Pokud vrátí objekt s `isUtc=true`, helper jej vrátí přímo: další `zoneName` na něj neaplikuje. Tato větev zachovává jeho již rozpoznaný okamžik a subsekundovou přesnost. Při naivním ISO s `isUtc=false` vezme kalendářní složky a předá je do `_fromWallClock`. Předává jen celé sekundy, žádné milisekundy nebo mikrosekundy. Výsledek tedy nelze bez rozlišení větví popsat jako bitově nezměněný původní timestamp.

Pokud ISO neuspěje, manuální větev rozdělí řetězec přesně podle jedné mezery. Vyžaduje aspoň dvě části, datum se třemi slash tokeny a čas se třemi colon tokeny. Třetí část je volitelná AM/PM po uppercase; další části se nevalidují. Hodina pod 12 se pro PM zvýší o 12, 12 AM se změní na nulu. Neznámý suffix nechá původní hodinu. Dvojité nebo okrajové mezery a chybějící sekundy mohou vytvořit nepoužitelný tvar. Není to jediný přísný locale formát.

Kalendářní složky se parsují jako int a předají konstruktorům. Vlastní zdroj nevynucuje přísné rozsahy všech složek ani explicitně nerozhoduje, kterou opakovanou místní hodinu při DST použít. Výsledek závisí také na datumových konstruktorech a timezone datech; v tomto přezkumu se neprováděla jejich nová nezávislá zkouška. Nelze z toho automaticky odvodit shodnou epochu se serverovým Python parserem v každém gap/fold případě.

## Pozitivní i negativní cache zóny

`_location` přijímá nullable jméno IANA. Null nebo prázdný řetězec vrátí null bez změny dosavadní cache. Whitespace se netrimuje. U neprázdného jména porovnává přesně celý řetězec; při valid cache a shodě vrací dřívější lokaci nebo negativní null.

Při novém klíči v try zkontroluje, zda je databáze lokací prázdná. Jen tehdy volá inicializaci tz dat. Potom hledá lokaci. Neúspěch inicializace či lookupu uloží jako null a nastaví valid cache stejně jako úspěch. Opakované neznámé stejné jméno tak nespustí automatický retry při každém bodu. Cache má jednu položku, není podle účtu a nemá čas expirace. Statická pole patří aktuálnímu isolate; nejsou společným stavem popředí a background isolate.

Známá lokace vede k `tz.TZDateTime` a převodu jeho epochy na obyčejný `DateTime.fromMillisecondsSinceEpoch` bez UTC flagu. Okamžik tím není totéž co zachovaná IANA lokace objektu: výstup se prezentuje v lokální zóně zařízení. Při null lokaci nebo chybě chráněné zoned konstrukce se používá obyčejný `DateTime(year,...,second)` zařízení. Null větev i samotný fallback constructor nemají další vlastní catch obal.

## Kdo dodává pásmo a kdo kontroluje čas

Foreground delegate předává `_canonicalTz`. Jeho refresh čte `PrefKeys.cgmLibreTimezone` a neprázdný text si uchová; prázdný úspěšný výsledek znamená null. Při chybě čtení se ovšem předchozí hodnota ponechá. Samotný refresh v tomto omezeném výřezu nezískává nové serverové potvrzení ani nezjišťuje skutečnou zónu účtu Abbott. Původní vysvětlující komentář nenahrazuje dnešní obsah této proměnné.

Background caller získává stejný preference klíč a předává jej do statického delegate. Tyto callery potom samostatně odmítají nerozpoznaný nebo budoucí čas. Společný parser neporovnává s aktuálními hodinami, nefiltruje historii podle stáří a nevytváří idempotency key. Vazbu času na uložený záznam zajišťují další vrstvy.

## Chyba, neznámý stav a ověření

Manuální datumová větev zachytává své výjimky a může vrátit null. ISO větev je před tímto try; zoned helper má vlastní omezený catch a `_location` další. Tyto konkrétní hranice se nemají shrnout slibem, že celý modul nikdy nevyhodí chybu. Totéž platí pro hodnotové casty a převod jednotkového kódu.

Devět konkrétních unit příkladů a deset hraničních scénářů je uložených jako **NOT_EXECUTED**. Čísla jsou syntetické ilustrace pravidel, ne pacientská data nebo instrukce k dávce. Příjem skutečného provider payloadu, DST epochy, timezone knihovna, parser aplikace, SDK test, síť i zařízení se nespouštěly. Celé cloudové služby, alarmy a serverový parser mají své samostatné přijaté podklady.
