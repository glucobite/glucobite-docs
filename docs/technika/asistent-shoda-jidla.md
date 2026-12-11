# Jídlo s AI: předání názvů a ověření shody

[Technická příručka](README.md) · [Služba asistenta](asistent-sluzba.md) · [Formát odpovědi](asistent-data-a-odpoved.md) · [Hledání jídla](rychle-jidlo.md) · [Reference změn](../reference/mobile/asistent-shoda-jidla.md)

Vlastník: mobil / AI a jídlo. Platnost: U8 v aktuálním [doloženém stavu](../zmeny/vydani.md). Režim **Jídlo s AI** může s dotazem předat názvy katalogových jídel, aby nabídl použití již existující položky. Vstup z katalogu do běžného asistenta pro import tuto možnost sám nezapíná. Samotná služba stále pouze vrací odpověď; uložení jídla vyžaduje navazující obrazovku a potvrzení.

## Co přibývá do dotazu

Běžná cesta připraví nejvýše 200 očištěných názvů po 80 Unicode znacích; podrobnosti výběru, řazení a kolizí popisuje [hledání jídla](rychle-jidlo.md). Do seznamu se nedávají četnosti, místní ID, čas konzumace ani výživové hodnoty. Tyto údaje se mohou místně použít k výběru názvů, ale nejsou položkami seznamu odeslaného modelu.

Pokud je seznam neprázdný, sestavovač připojí k dosavadním instrukcím JSON pole názvů a požadavek na přesnou shodu. Prázdný seznam ponechá původní instrukce i schéma beze změny. Samostatná služba neprosazuje mez 200: je to standardní výběr volajícího, ne limit libovolného přímého použití její metody.

JSON escapování uvozovek a zpětných lomítek zachovává strukturu seznamu. Instrukce dále říká, že jména mají být údaje, nikoli pokyny. Ani jedno neprokazuje, jak se zachová skutečný model. Jméno obsahující osobní údaj se automaticky nepřepisuje a nelze mu přisoudit anonymitu jen proto, že je uloženo v katalogu.

Text uživatele, nejvýše šest posledních textových tahů a volitelná fotografie se přenášejí dosavadní cestou. Sestavovač automaticky nepřipojuje zdravotní databázi, glykémie, dávky ani IOB. Obsah, který je již v textu, názvu či fotografii, však tato vrstva významově nefiltruje.

## Jak vypadá shoda

V režimu neprázdných názvů se do schématu navrhni_polozky přidá povinné pole `shoda_s_katalogem`, jehož hodnota může být string nebo null. Není to enum skutečně odeslaných jmen. Ostatní požadavky na položky a poznámku zůstávají; jejich validace a limit 50 zobrazených položek mají vlastní následnou vrstvu.

Parser prochází strukturovaná volání v pořadí. Ze shod použije první neprázdný řetězec po odstranění okrajových mezer; číselné, seznamové a jiné hodnoty ignoruje. Pozdější jiný název již první shodu nepřepíše. Platná odpověď může obsahovat pouze shodu a prázdný seznam položek, bez textu. Pokud chybějí položky, text i shoda, jde o prázdný výsledek.

Záložní cesta, kdy model vrátí JSON v obyčejném textu, přenese výživový návrh, ale vrací shodu null. Samotný parser neověřuje, zda jméno vůbec bylo odesláno nebo existuje. To řeší až `overitShoduKatalogu` proti odeslaným názvům a současnému katalogu. Výsledkem stále není jistota shodného složení či porce; nalezené jídlo musí posoudit člověk.

## Opakování a životnost seznamu

Metoda `zeptatSeSNazvyKatalogu` vede data přes stejnou ochranu jednoho běhu, přihlášení, místní kvótu a stream jako ostatní dotazy. Názvy nenahrazují skutečný dotaz: bez fotografie musí text zůstat neprázdný. S fotografií lze použít dosavadní výchozí text podle záměru.

Při jednom logickém dotazu se katalogový seznam přenáší do všech pokusů: i po 401 s obnovou tokenu, při opakování 503 a při náhradě nepodporovaného webového hledání. Místní kvóta se připíše jednou, ačkoli HTTP pokusů může být více. Nový běžný dotaz seznam nepřebírá z předchozího volání. Kdy jej UI načte znovu a co nastane při chybě načtení, je samostatná odpovědnost obrazovky.

## Ověření a meze

47 izolovaných kontrol vykonalo současný původní sestavovač, parser a službu s instalovaným http MockClient a výslovnými náhradami přihlášení, kvóty a obrázku. Ověřily se struktura a escapování, prázdný seznam, samotná shoda, více volání, JSON záloha, opakování, fotografie a zrušení. První příprava nosiče neprošla kompilací kvůli zastaralým testovým náhradám; po jejich doplnění se aplikace neměnila a konečný výsledek je 47/47.

Tyto kontroly neodeslaly dotaz poskytovateli, nepoužily osobní katalog a nehodnotily skutečnou odpověď AI. Nepotvrzují správnost výživy, klinickou vhodnost, úplnou odolnost vůči vloženým pokynům ani funkční spolupráci s aktuální externí službou.

[Obrazovkové navázání](jidlo-s-ai.md) nyní popisuje skutečné načítání jmen, prázdný fallback, opakování, cache posledního seznamu i kontrolu starší bubliny.
