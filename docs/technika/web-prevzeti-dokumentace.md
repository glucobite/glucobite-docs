# Jak nový web přebírá dokumentaci z vydání

[Technická příručka](README.md) · [Reference](../reference/web/prevzeti-dokumentace.md) · [Stav veřejného vydání](../zmeny/priprava-verejneho-vydani.md)

Webový projekt `web2` má vlastní skript pro převzetí údajů o vydáních a matice hodinek z repozitáře aplikace a celé dokumentace z `github-export` (sada `dokumentace`). Kopíruje vybranou revizi do webu a eviduje otisky. Kód GlucoBite je v repozitářích na GitHubu a převzatá dokumentace je na webu; převzetí je dál oddělené od nasazení. Tato dokumentační zakázka nic do webového repozitáře nepřevzala.

**Dokumentovaný stav:** kód repozitáře webu na revizi `8d61f7d` (25. 11. 2026) pro mapování a sady; ostatní oddíly popisují přezkum z 22.–23. 10. 2026.

## Kdo vlastní který obsah

Zdrojový obsah má připravit a schválit aplikace. Webový skript jej jen vybírá a kopíruje. Rozpracované `docs/dokumentace-v1/obsah/` ani pracovní evidence nejsou přímo vstupem; sada `dokumentace` čte jen exportovaný `github-export`.

| Sada a zdroj | Cíl ve `web2` |
|---|---|
| `prevzeti.json`: `releases.json` v určené revizi aplikace | `src/data/releases.json` |
| `prevzeti.json`: `compatibility.json` | `src/data/compatibility.json` |
| `prevzeti.json`: `docs/matice-hodinek-garmin.json` | `src/data/hodinky-garmin.json` |
| `prevzeti-dokumentace.json`: `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `LICENSE-DOCS.md`, `SECURITY.md`, `ZNAME-PROBLEMY.md` z `github-export` | stejné názvy ve složce `dokumentace/` |
| `prevzeti-dokumentace.json`: složka `docs/` z `github-export` | `dokumentace/docs/` |

Dřívější `docs-public/navody/`, `docs-public/karty/` a `zname-problemy.json` jsou z mapování pryč; návody a snímky aplikace vyrábějí zatím jiné skripty webu.

Konfigurace `prevzeti.json` obsahuje mapování `povolene` a seznam `zakazane`. Části cesty se porovnávají se zakázaným názvem přesnou shodou nebo sufixem, s rozlišením velikosti písmen. Například přípona `.key` se tím vyloučí, ale obsah libovolného povoleného Markdownu se na osobní údaje neprohledává. Není zde omezení pouze na příponu `.md` ani kontrola schématu všech převzatých JSONů. Publikační výběr a kontrola soukromí musejí předcházet převzetí.

## Průchod `prevzit`

```mermaid
flowchart TD
    A[Argument revize a konfigurace webu] --> B[Git ověří commit]
    B --> C[Načíst starý manifest]
    C --> D[Odstranit dříve vyjmenované kopie]
    D --> E[Vybrat povolené cesty z commitu]
    E --> F[Vyřadit zakázané názvy a podezřelé nové cíle]
    F --> G[Zapsat nové bajty a vypočítat SHA]
    G --> H{Vznikl alespoň jeden soubor?}
    H -->|ne| I[Chyba, staré kopie už mohou chybět]
    H -->|ano| J[Zapsat prevzato.json]
```

Vstup nazvaný `tag` musí mít povolené znaky a musí se dát přes `git rev-parse --verify` převést na commit. Kód nevynucuje typ reference tag: platné jméno větve také přijme. Neověřuje podpis tagu. Po převodu používá konkrétní commit pro `ls-tree` a `show`, takže jednotlivé soubory nečte průběžně z měnícího se pracovního stromu.

Skript nejprve načte předchozí manifest a odstraní všechny jím vyjmenované kopie. Chybějící či nečitelný manifest se bere jako null a tento úklid se přeskočí. Starý nevyjmenovaný soubor se nedohledává procházením adresáře.

Nový cíl vzniká z mapování a relativní části zdrojové cesty. Obsahuje-li řetězec cíle `..`, převzetí vyhodí chybu. Tato kontrola patří **novým** cílům; staré mazací položky načtené z předchozího manifestu stejnou kontrolu kořene nemají. Předchozí manifest je tak důvěryhodný vstup s přímým vlivem na mazání. Izolovaná zkouška tuto vlastnost ověřila pouze nad RAM cestami; žádný skutečný soubor mimo dokumentaci nebyl odstraněn.

Nové soubory se zapisují postupně. Až po celém neprázdném výběru vznikne `prevzato.json` s názvem revize, commitem, datem převzetí v UTC a mapou cílových cest na SHA-256. Samotný zapisovač po uložení nečte každý soubor zpět. Chyba čtení zdroje, zápisu nebo prázdný výběr může nastat po odstranění starých kopií. Není zde příprava do dočasného stromu s atomickým přepnutím ani vlastní obnova původního stavu.

## Co znamená kontrolní manifest

`overPrevzeti` čte manifest webu, zkontroluje přítomnost označení revize a tvar commitu a potom porovná každý vyjmenovaný soubor s otiskem. Chybějící soubor i nečitelný soubor se hlásí jako chybějící; změněný obsah jako rozdíl proti tagu. Návrat je seznam chyb, nikoli přímo exit kód celého sestavení.

Chybějící nebo vadný manifest vrací prázdný seznam chyb. To umožňuje stav náhledu, který ještě nic nepřevzal, a odpovídá i projektovému testu. Samotný helper proto nevynucuje povinné převzetí produkční dokumentace. Prázdný syntakticky přijatelný manifest může rovněž projít.

Kontrola nečte Git, nedetekuje nevyjmenované soubory a neověřuje kryptografický podpis. Otisk dokládá shodu s uloženým manifestem, pokud je tento manifest důvěryhodný a nebyl změněn spolu s obsahem. Odborné schválení karty, platnost licence ani souhlas s veřejným zpřístupněním nejsou z hashové shody odvoditelné.

## Oddělená publikační brána

Převzetí bajtů je jedna část publikačního toku. Stav stránek, režim náhled/produkce, frontmatter Starlightu a kontrola výstupního webu mají vlastní logiku. Označení `hotovo`, datum odborné kontroly a mapování zdrojů se musejí přezkoumat obsahově; kopírovací skript je nenastavuje ani neposuzuje.

Mapování na revizi `8d61f7d` vychází z cest dnešního veřejného repozitáře aplikace a z `github-export`. Každé převzetí musí odpovídat schválené revizi zdroje a formátům jednotlivých dat. Zástupná data náhledu se nesmějí zaměnit za skutečné veřejné vydání.

## Ověření a rozsah

Celý zdroj skriptu byl přečten a přesným AST indexem bylo doplněno všech 11 vlastních definic včetně anonymních callbacků. Sada **32/32** vykonala původní modul v izolovaném JavaScript VM. Importy souborového systému a Git procesu byly nahrazené RAM nosiči; SHA-256, cesty a JSON běžely původními standardními nástroji.

Kontroly pokryly povolené/zakázané soubory, známý otisk, změněný a chybějící obsah, prázdný/vadný manifest, změnu revize, neexistující revizi, částečný neúspěch a důvěru ve staré mazací cesty. CLI parser a skutečné sestavení Astro se v této sadě nespouštěly. Nová kontrola neprováděla Git mutace, export reálného repozitáře, kopírování do webu, nasazení ani odborné převzetí veřejného textu.


[Navazující data a stránky vydání](../technika/web2-vydani.md) rozlišují zástupné a převzaté údaje. Doplňkové ověření 23. října zachovalo všech 11identit importeru a jeho 32RAM případů; nové nativní Git testy používaly pouze umělé repozitáře a vyřešené cíle uvnitř dokumentace. [Přesný nový rozsah](../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).
