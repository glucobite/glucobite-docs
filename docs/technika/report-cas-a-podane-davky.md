# Čas, formátování a skutečně podané dávky v reportu

[Životní cyklus reportu](reporty.md) · [Sestavení stránky](report-skladani.md) · [Reference helperů](../reference/backend/report-cas-a-podane-davky.md) · [Jazyk a čísla](jazyk-reportu.md) · [Návod čtení](../uzivatel/report-a-sdileni.md)

Datová část reportu používá vlastní malé helpery pro místní čas, začátek kalendářního období, číselné popisky a srovnání přijaté a skutečně podané dávky. Jejich smyslem je připravit jednoznačná data pro další vrstvy. Samotný formatter neověří účet, neprovede párování dávky s návrhem a nepřepočítá léčbu.

## Jeden reportový kontext, různé druhy času

`_report_tz_var` nese objekt časové zóny aktuálního výpočtu; jeho výchozí hodnota je Europe/Prague. `_report_locale_var` nese jazyk datových textů. Zde popsané helpery kontext čtou. Nezjišťují zónu z databáze a samy ji nenastavují ani neobnovují; to patří konkrétním vstupním cestám a cache.

`to_local` zachází s naivním datetime jako s UTC. Výslovně mu přidá UTC a potom převede okamžik do zóny reportu. Aware datetime převede přímo. `None` zachová jako `None`. To je jiný kontrakt než „naivní čas je místní čas pacienta“.

`fmt_time` vrátí hodiny a minuty; `fmt_datetime` přidá den a měsíc. Neobsahují rok, sekundy ani offset. Při podzimním opakování místní hodiny tak dva různé okamžiky mohou mít stejný popisek. Tyto texty nejsou náhradou původního ISO timestampu pro archiv nebo párování. Neznámý okamžik oba formattery vypíší pomlčkou.

`_report_tz` vrátí objekt zóny a `_report_tz_sql` její `key` pro SQL výrazy. Druhý helper proto očekává pojmenovanou zónu, nikoli libovolný pevný offset. `_local_today_report` čte současné hodiny právě v reportové zóně a vrací datum; používá se například pro věk, trvání DM1 a stáří laboratorního odběru. Nemá být zaměněn za datum procesu.

Veřejná čeština reportového odkazu je samostatné přístupové pravidlo. Vnitřní jazykový kontext a test anglického formatteru nedokládají zapnutí veřejné anglické zprávy. [Podmínky jazyka](jazyk-reportu.md).

## Kalendářní začátek a změna času

`prague_period_start` přes svůj název používá zónu předaného vstupu. Od lokálního konce odečte požadovaný počet kalendářních dní, nastaví lokální půlnoc a až potom převede výsledek do UTC. Hlavní volající předává aware datetime v zóně profilu. Helper sám neověřuje počet dní ani to, že vstup správně reprezentuje tuto zónu.

| Syntetický konec v Europe/Prague | Dní zpět | Začátek UTC | Délka do konce UTC |
|---|---:|---|---:|
| 1. 4. 2026 00:00 | 7 | 24. 3. 2026 23:00 UTC | 167 hodin |
| 28. 10. 2026 00:00 | 7 | 20. 10. 2026 22:00 UTC | 169 hodin |
| 16. 7. 2026 00:00 | 14 | 1. 7. 2026 22:00 UTC | 336 hodin |

Tabulka ukazuje výsledek původního helperu nad časovou databází ověřovacího prostředí. Odečíst vždy `days × 24 hodin` v UTC není stejná operace. U nepůlnočního vstupu helper navíc výsledek normalizuje na půlnoc; není obecným odečítáním libovolného časového intervalu.

Kalendářní okno HTML reportu a klouzavé CSV mají vlastní vstupní cesty. Tato malá funkce nedokládá, že všechny doplňkové analýzy používají stejnou horní mez. [Rozdílná okna a cache](reporty.md).

## Číselný text nemění původní hodnotu

| Helper | Výsledek | Hranice |
|---|---|---|
| `_fmt_units` | Jedno místo, potom odstraněné koncové nuly; 6 → 6, 4,5 → 4,5 v cs | Malé záporné číslo může být textová 0; jednotku U přidává okolní text |
| `_fmt_units_delta` | Výslovné `+`, `−` nebo `±0` po zaokrouhlení na jedno místo | Malý nenulový rozdíl může být ±0; nejde o hranici klinické významnosti |
| `_mmol_d85` | Vždy jedno místo: česky 4,0, anglicky 4.0 | Jednotku mmol/L přidává okolní text; nezkracuje desetinnou nulu |
| `_tr` | Delegace klíče a hodnot překladači aktuálního jazyka | Neověřuje odborný význam ani bezpečnost HTML |

Používá se Pythonové číselné zaokrouhlení a reprezentace float. Formattery nejsou validátorem fyziologického rozmezí nebo konečnosti. Chybný typ může selhat; například `_fmt_units` vyžaduje řetězcovou locale a neumí výslovné `None`. Naproti tomu `_mmol_d85` má v kontextu nepravdivého jazyka fallback na češtinu. Tyto kontrakty se nesjednocují pouhou podobností názvů.

## Navrženo, přijato a skutečně podáno

Souhrn `_bolus_observed_summary` rozlišuje dvě zásadně jiné odchylky:

- **Override** je přijatá dávka minus původně navržená dávka. Vzniká v okolním sestavení statistik.
- **Pozorovaný rozdíl** je skutečně podaná dávka minus přijatá dávka. Počítá ho tento helper.

Pokud kalkulačka navrhla 5 U, uživatel přijal 6 U a záznam podání ukazuje 8 U, jsou to override +1 U a pozorovaný rozdíl +2 U. Nelze je zaměnit za stejnou nepřesnost výpočtu. Souhrn také neprokazuje, proč se dávky lišily.

Přijatý návrh je v tomto helperu řádek se známým `actual_dose`. Známá nula je přijatá hodnota. Řádek bez přijaté dávky se vynechá i vedle vyplněného `observed_dose`. Mezi přijatými potřebuje doložený `observed_dose`; neznámé podání se započte jako chybějící, nikoli jako nula nebo shoda.

| Pole výsledku | Co přesně shrnuje |
|---|---|
| `observed_count` | Počet přijatých řádků se známým podáním |
| `observed_missing_count` | Počet přijatých řádků bez známého podání |
| `observed_differs_count` | Kolik jednotlivě zaokrouhlených rozdílů je nenulových |
| `avg_observed_delta` | Průměr všech jednotlivě zaokrouhlených rozdílů, opět zaokrouhlený na jedno místo; bez pozorování `None` |
| `observed_items` | Nejvýše 20 nejnovějších řádků s oběma dávkami, rozdílem a textem |

Počty a průměr nejsou omezené na dvacet zobrazených položek. Například 22 způsobilých řádků může dát počet 22 a seznam délky 20. Seznam se řadí podle **času vytvoření návrhu**, nikoli automaticky podle času skutečného podání; známé časy mají přednost před neznámými a při shodě zůstává pořadí vstupu.

Zaokrouhlení probíhá před počtem odlišných i před průměrem. Rozdíl 0,04 U tedy může být uložený jako zobrazená 0,0 a nezvýší počet odlišných v tomto souhrnu. Ani taková shoda není dokladem stejného původního nezkráceného čísla nebo klinické bezpečnosti dávky.

Jednotlivá položka nese ISO čas vytvoření návrhu nebo `None`, dvě dávky v U, rozdíl a překládaný text. Původní řádky se nemění a není zde databázový dotaz ani párování s perem. Tato odpovědnost zůstává předchozí vrstvě. Smíšené naivní a aware časy mohou při řazení vyvolat chybu; helper je sám nenormalizuje.

## Ponechané pole TDD na kilogram

Jádro může stále naplnit `advanced.user_profile.tdd_per_kg_interp` přes helper `tdd_kg_interp`. Má staré větvení pod 0,5, do 0,7 včetně a nad 0,7 U/kg/den. Aktuální HTML renderer toto pole nečte a používá jiný, samostatně doložený popis. Starý normativní komentář a jeho textové klíče se proto nepřebírají jako nynější návod k posouzení dávky nebo její úpravě.

Tato reference ponechanou funkci eviduje kvůli datovému kontraktu. Ověření jejího výběru klíčů není novým klinickým schválením těchto mezí. Viditelnost a interpretaci konkrétního výstupu vždy určuje také poslední čtená šablona.

## Ověření a otevřený rozsah

Čtrnáct vlastních definic (třináct helperů a jeden řadicí callback) má samostatný význam. Prošlo **49 izolovaných případů** původních těl funkcí nad syntetickými vstupy: převody a opakovaná hodina, kalendářní začátky, rozdílné délky dní, formátování, neznámá/nulová dávka, pořadí a limit seznamu, průměr po zaokrouhlení a vymezené chybné vstupy.

Aplikační modul se neimportoval. Překladač měl výslovný syntetický nosič a hodiny byly pro zkoušku dne zmrazené v paměti. Proto se netvrdí nové vykonání katalogových medicínských textů, databáze, celých endpointů, cache, souběžných požadavků nebo úplného reportu. Původní testovací soubory byly podpůrně přečtené, nikoli spuštěné jako celé testové moduly. [Důkazy a meze](../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).
