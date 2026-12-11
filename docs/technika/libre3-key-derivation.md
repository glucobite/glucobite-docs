# Jak helper Libre3 odděluje deklarace, parser a placeholder

`Libre3KeyDerivation` je statický pomocník experimentálního BLE driveru. Obsahuje deklarace protokolu, parsování a formátování a jednu historickou HMAC kompozici. Žádné vlastní tělo tohoto souboru neprovede BLE/NFC spojení, ověření certifikátu, ECDH handshake nebo klinické vyhodnocení. [Sedm plných kontraktů](../reference/mobile/libre3-key-derivation.md) vysvětluje každý nový význam zvlášť.

## Co se přebírá a co je nové

Již přijatý [parseSensorUid](../reference/mobile/mobilni-ochrany-r1-md.md#symbol-fe21e9d1a3286783) zůstává beze změny. Otisk celého souboru je shodný s jeho dřívějším dokladem; jeho tělo ani předchozí QA se znovu nepřejímaly. Celkový počet nových významů je sedm, přírůstek významových zdrojových cest je nula.

Nativní [laboratorní pravidla](../medicina/libre-laboratorni-pravidla.md) popisují jiné Kotlin jednotky. Tato kapitola neprohlašuje nový přezkum jejich AES, ECDH či odvození session klíčů. Dlouhý úvodní komentář zdejšího Dart souboru je historická výzkumná informace, nikoli provedené ověření vendor protokolu.

## Volající a stav výsledku

Omezeně přečtený `Libre3BleDriver._tryDeriveKey` načte uložený UID a patch-info text a předá je dvěma parserům. Když některý vrátí null, do zdejší kompozice nevstoupí. Jinak zavolá `deriveKey` a výsledek uloží do `_derivedKey`. Formátovací helper používá v diagnostickém přehledu a debug logu. Konkrétní uložené hodnoty ani logy nebyly otevřeny.

Metodu označuje komentář za deprecated, ale samotná deklarace nemá blokaci volání a přijatý caller ji stále používá. Proto by nebylo správné ji popsat jako neexistující nebo nedosažitelnou. Naopak není správné přítomnost `_derivedKey` zaměnit za fungující bezpečnou session: `isPlaceholderKey()` vždy vrací true a přijatý `hasRealKey` používá jeho negaci.

<a id="calc-libre3-legacy-hmac-placeholder"></a>

## Pravidlo historické Dart HMAC kompozice

Karta `CALC-LIBRE3-LEGACY-HMAC-PLACEHOLDER` má čistě technický experimentální rozsah. Pro vstupy kratší než osm bajtů UID nebo šest bajtů patchInfo je výsledkem null. Jinak vlastní metoda sestaví:

```text
identity = UID[0:8] || PATCH[0:6]
digest = HMAC-SHA256(OPAQUE_FIXED_PLACEHOLDER_16_BYTES, identity)
result = copy(digest[0:16])
```

Přebytečné suffixy vstupů se nevyužijí. Přesné pevné placeholder bajty zůstávají chráněné a nebyly hodnoceny; z této dokumentace nelze odvozovat konkrétní testovací digest. Žádný digest ani klíč nebyl vypočítán. Jde o zdrojový popis volání knihovny a kompozice prefixů, nikoli bezpečnostní důkaz, návod pro reálnou autorizaci nebo nový klinický algoritmus. Metoda neobsahuje vlastní záchyt výjimek.

## Parser patch-info a formátování

`parsePatchInfo` odstraní dvojtečky a whitespace a vyžaduje nejméně dvanáct zbývajících znaků. Zpracuje pouze prvních šest dvojic; libovolný suffix po nich nezkoumá. To se liší od validace přesně dvanácti hex znaků v celém řetězci. Neplatné parsování převede přes `catch` na null.

Podle [oficiálního kontraktu int.parse](https://api.dart.dev/dart-core/int/parse.html) může dvouznakový vstup obsahovat znaménko. [Uint8List](https://api.dart.dev/dart-typed_data/Uint8List-class.html) při zápisu ponechá nízkých osm bitů. Z toho plyne, že vhodná znaménková dvojice nemusí být odmítnuta jako nehex text; parser sám nedoplňuje zvláštní kontrolu na dvě hex číslice. Jde o ruční očekávání z kódu a primární API dokumentace čtené 5. listopadu 2026, bez spuštění parseru či tvrzení o konkrétním SDK sestavení aplikace.

`keyToHex` převede každý bajt na dvě lowercase hex pozice a spojí je dvojtečkami mezi bajty. Pro `n > 0` bajtů má výstup `3n − 1` znaků. Sám neloguje, ale vrací čitelný úplný text vstupu, který může caller zobrazit. Není to maskování. Prázdný buffer dává prázdný text. Callback je synchronní; celý převod proběhne při spotřebě mapování přes `join`.

## Deklarace a hranice důkazů

Třída sdružuje 28 polí, nikoli 28 dalších funkcí. Konstanty deklarují UUID, příkazy a deskriptory; pole certifikátu je jeden `final Uint8List` se 162 literal prvky. `final` chrání odkaz na pole, nikoli obecně obsah seznamu. Žádný pevný UUID, certifikátový bajt, klíč ani vektor není součástí čistopisu. Počty a bezpečné struktury mají pracovní otisky. Komentář zmiňující dva certifikáty se nesmí vydávat za důkaz druhého pole nebo úspěšného ověření.

Všechny příklady jsou NOT_EXECUTED. Nebyla spuštěna aplikace, kryptografie, parser, test, zařízení, síť, DB ani Git. Pomocník nemá vlastní účet, generaci, timer nebo lifecycle úklid. Předávání dat a skutečná relace zůstávají odpovědností samostatně přijatých callerů.
