# Datové zdroje vydání, kompatibility a známých problémů webu2

[Technická příručka](README.md) · [Worker webu2](web2-worker.md) · [Čtení vydání](../uzivatel/vydani-web2.md) · [Reference](../reference/web/web2-vydani.md)

Web2 odděluje vlastní prezentační šablony od dokumentace a metadat získávaných z aplikace. Převzetí má vybrat veřejné soubory z konkrétního Git commitu a uložit jejich otisky do webového repozitáře. Nedochází k živému čtení pacientské databáze ani automatickému převzetí celé pracovní dokumentace.

V současném snímku chybí docs-public, releases.json, compatibility.json a zname-problemy.json v kořeni aplikace i prevzato.json ve web2. Jsou připravené importovací nástroje, pravidla, datové moduly a stránky se zástupnými údaji. Na revizi webu `9a19500` stránky zástupné údaje neukazují; bez převzaté sestavy píšou, že zatím žádná nevyšla. Tento popis neoznačuje syntetické příklady za vydané verze nebo za skutečné vady pacientské instalace. Existující dokumentace v docs/dokumentace-v1/obsah není automaticky zveřejněný vstup pro tento importer.

## Cesta od zdroje k výsledné stránce

```mermaid
flowchart TD
  S[Veřejně vybrané soubory aplikace] --> G[Git ref vyřešený na commit]
  G --> P[Pravidla povolených zdrojů]
  P --> C[Kopie bajtů a SHA-256]
  C --> M[Lokální prevzato.json]
  C --> N[Návody a karty pro Starlight]
  C --> D[Datové JSON ve web2]
  D --> V[Datové moduly vydání a problémů]
  V --> H[Statické stránky při sestavení]
  M --> T[Samostatná kontrola lokálních hashů]
```

Pravidla jsou v web2/prevzeti.json. Zdrojové adresáře docs-public/navody a docs-public/karty se mapují na Starlight návody a výpočetní karty; tři jednotlivé JSON se mapují do src/data. Zakázané části zdrojových cest se přeskočí. Není to kontrola všech tajných údajů uvnitř povoleného Markdownu, práv k médiím nebo odborné správnosti.

Skript zapisuje přesné bajty z Git show. Nepřidává hlavičku GENEROVÁNO, nemění relativní odkazy a nedoplňuje odborné datum kontroly či verze do frontmatteru. Tyto údaje proto musí správně připravit vybraný zdroj. SHA-256 potvrzuje shodu bajtů s lokálním manifestem; sám nepotvrzuje podpis, původ, odborné schválení ani bezpečnost obsahu.

## Návaznost na převzetí souborů

Importer má vlastní [úplný výklad a11 definic](web-prevzeti-dokumentace.md). Ref nemusí být tag, podpis se neověřuje, staré výstupy se odstraňují před novými a lokální kontrola manifestu není obecná publikační záruka. Interní provozní postup převzetí, který tato dokumentace nepopisuje, rozlišuje tyto účinky a obnovu. Současný build přímo overPrevzeti nevolá; npm run build ani samo nespouští npm test. Níže pokračuje navazující zpracování dat a jejich zobrazení.

## Vydání a kompatibilita při sestavení

Modul vydani.ts eager globem hledá releases.json a compatibility.json. Pouze pokud jsou přítomné obě pravdivé hodnoty, vybere je jako nezástupná data. Při absenci kterékoliv používá celou zástupnou sadu. Převzatý release objekt musí mít vydani a kompatibilita odpovídající strukturu; TypeScript přetypování není runtime validátor. Pravdivý neúplný objekt může způsobit chybu při zpracování.

Na revizi webu `9a19500` (1. 12. 2026) se bez převzaté sestavy zástupná sada nepoužije, dokud je zapnutý přepínač `NAVRH_NA_WWW` ve `src/zverejneni.mjs`. Výběr vrátí prázdný stav: `POSLEDNI` i `KOMPATIBILITA` jsou `null` a stránky Vydání, Co s čím funguje a Používám ukazují společný text `TEXT_BEZ_SESTAVY`, že zatím nevyšla žádná sestava. Stránky jednotlivých sestav nevzniknou. Stejný stav platí v produkci, kde dřív sestavení bez skutečných sestav skončilo chybou.

VYDANI zachovává pořadí vstupního pole a POSLEDNI je jeho první položka. Modul jej netřídí podle datumu či semver. StavVerze hledá přesný text verze ve vybrané skupině aplikace/widget a neznámému vrací nevime, prázdné minimum serveru a vysvětlení. Nevybírá nejbližší známou verzi a nic nevypíná.

| Struktura vydání | Význam |
|---|---|
| verze, datum | Identita vydání a redakčně určené datum. Samy neprokazují nasazení. |
| casti | Mapa verzí serveru, aplikace a widgetu. |
| stitky | meni-vypocty, meni-alarmy, bezpecnostni; šablona je převede na lidské štítky. |
| shrnuti, zmeny | Stručný výklad a seznam změn. |
| zname_problemy | Textový seznam vztahující se k tomuto vydání; samostatný přehled má vlastní dataset. |
| poradi_aktualizace | Pole kroků, které detail pouze vypíše. |
| migrace | Datové pole návrhu; současný detail vydání ho nevypisuje jako samostatnou migrační instrukci. |

Kompatibilita obsahuje lidské texty stavů a mapy konkrétních verzí pro aplikaci a widget. Řádek má server_min, stav a omezeni. Tabulka převádí přítomné mapy na řádky; neznámé verze do ní sama nedoplňuje. Neznámý kód stavu dostane lidský fallback nevime. Prázdné minimum ukáže otazník, prázdné omezení pomlčku. Zobrazení nic neporovnává s právě nainstalovaným telefonem.

## Známé problémy a pořadí

Zname-problemy.ts nezávisle hledá vlastní zname-problemy.json. Jeho přítomnost vypne zástupné označení bez validace interního zastupne pole. Jinak používá syntetický dataset. Vstupní problemy musí být pole požadovaných objektů; obecný runtime validátor zde není.

Otevřené znamená stav jiný než přesné opraveno, tedy zahrnuje otevreny i obchazka. Oblasti upozorneni a vypocty mají společnou nejvyšší prioritu, potom data, hodinky a ostatni. U stejné priority se řadí sestupně text aktualizovano; očekává se jednotný ISO formát. Opravené mají oddělené pole řazené pouze podle data.

DULEZITE zvýrazní upozornění či výpočty. Otevřená karta ukazuje komu problém vadí, co se děje a případnou obcházku. Číslo GitHub hlášení se přidává, pokud není null; šablona sama neověřuje kladnost nebo dostupnost cíle. Opravené karty stručně uvádějí verzi opravy. Žádný známý otevřený problém při prázdném seznamu je tvrzení datasetu, nikoli provedený audit nepřítomnosti vad.

Původní formátové testy nyní čtou pevné zástupné JSON soubory. Nevalidují automaticky libovolný právě importovaný releases/compatibility/zname-problemy. Odborné posouzení textů ani pravdivost známých omezení nelze odvodit ze shody JSON schématu.

## Co je doložené

Sedm nových zdrojů má 20 významových karet: dva datové moduly, čtyři stránky a komponenta štítků. Importer má samostatných 11již dříve popsaných definic; jejich identity a32starších RAM kontrol zůstaly zachované. Prošlo 9 původních testů s výslovně omezenými dočasnými cestami a16 doplňkových kontrol importeru/dat. Pět původních testových těl bylo porovnáno jako AST beze změny; obal doplnil bezpečnou kontrolu cílů mazání a Git repozitářů uvnitř dokumentace. Šablonové callbacky mají kontrolu zdroje, ne provedený Astro render. [Přesný rozsah](../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).


[Výstupní kontrola webu2](web2-sestaveni.md) rozpoznává zástupné atributy a vymezené publikační vzory. Nevaliduje obecně JSON vydání ani podpis jeho zdrojového manifestu.
