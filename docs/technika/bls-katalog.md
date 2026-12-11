# BLS: původ, význam a hledání potravin

**Výpočtová identita:** `CALC-BLS-NUTRIENTS-CONFIDENCE` — Šest živin na 100g, null versus 0 a vlastní confidenceA/B.

[Technika](README.md) · [Hledání potravin](../uzivatel/hledani-potravin.md) · [Import a aktualizace](../provoz/import-bls.md) · [Reference funkcí](../reference/backend/bls-katalog.md)

Vlastník: veřejný katalog / backend. Platnost podle [matice vydání](../zmeny/vydani.md). Popsán je současný verzovaný výběr a kód; jeho přítomnost na konkrétním serveru vyžaduje dokončený import. Ověření: 107 izolovaných kontrol, nikoli nové přeměření výživových hodnot.

## Proč je BLS v aplikaci

BLS doplňuje katalog o obecné potraviny a hotová jídla. Uživatel nejprve [vyhledá položku](../uzivatel/hledani-potravin.md), otevře [kartu potraviny](../uzivatel/karta-potraviny.md) a zadá svou gramáž. Samotný import nevytváří osobní záznam jídla ani dávku inzulínu. Vybrané živiny se však mohou přes následné zadání jídla stát vstupem běžného výpočtu; tvrzení „nijak nesouvisí s dávkou“ by proto bylo příliš široké.

Databázi Bundeslebensmittelschlüssel spravuje Max Rubner-Institut. Obsahuje průměrné údaje o potravinách z různých zdrojů, včetně analytických dat, literatury a výpočtů receptur. Národní databáze jako celek neznamená, že každé číslo vzniklo přímým měřením konkrétního výrobku. [Popis BLS od MRI](https://www.mri.bund.de/de/institute/ernaehrungsverhalten/forschungsbereiche/bundeslebensmittelschluessel-bls/).

Současný český soubor v GlucoBite má 1 483 položek: 944 se stupněm A a 539 se stupněm B. U 43 zůstává poznámka k ověření překladu či významu. Tyto počty byly znovu zjištěny přímo ze souboru; neznamenají nezávislou kontrolu všech překladů.

## Cesta od tabulky k telefonu

```mermaid
flowchart TD
  X[Originální XLSX BLS] --> G[Generátor českého výběru]
  T[Český překlad nebo existující JSON] --> G
  G --> J[Verzovaný JSON]
  J --> I[Ruční import správce]
  I --> D[Společný katalog public_foods]
  J --> S[Synonyma v paměti serveru]
  S --> H[Serverové hledání]
  D --> H
  H --> M[Výsledky v mobilu]
  M --> K[Karta potraviny a vlastní gramáž]
```

Generátor, importer a běhová služba mají různé odpovědnosti. Generátor vytvoří soubor; importer z něj zapisuje řádky databáze; běhová služba navíc poskytuje synonyma. Automatické stažení nového vydání BLS ani pravidelný import zde nejsou. Synonyma se neukládají do databázového sloupce. Soubor proto musí být součástí serverového prostředí i po prvním importu.

## Co se přenáší

| BLS | Klíč JSON | Pole veřejného katalogu | Jednotka |
|---|---|---|---|
| ENERCC | kcal | energy_kcal_per_100g | kcal/100 g |
| CHO | sacharidy | carbs_per_100g | g/100 g |
| SUGAR | cukry | sugar_per_100g | g/100 g |
| FIBT | vlaknina | fiber_per_100g | g/100 g |
| PROT625 | bilkoviny | protein_per_100g | g/100 g |
| FAT | tuky | fat_per_100g | g/100 g |

BLS vztahuje údaje ke 100 g jedlého podílu. CHO označuje využitelné sacharidy; vláknina má samostatnou složku FIBT. Původní tabulka také rozlišuje chybějící hodnotu, stopy a údaje pod mezí detekce či stanovitelnosti. Chybějící údaj nelze číst jako nulu. [Dokumentace BLS 4.0, s. 7–8, 17–18 a 22](https://blsdb.de/assets/uploads/BLS_4_0_Dokumentation_DE.pdf).

GlucoBite tato čísla přebírá, samo CHO nedopočítává. Server u zdroje bls přidává carbs_include_fiber=false. Jde o popis definice údaje, nikoli o pokyn znovu odečíst vlákninu. Podrobnosti odpovědi jsou v [serverovém hledání](potraviny-server.md).

Generátor numerické hodnoty zaokrouhluje na dvě desetinná místa pomocí Python round. Všechny nenumerické hodnoty včetně čísel uložených jako text mění na null. Tím zaniká rozdíl mezi neznámou hodnotou a různými značkami malého množství. Skutečná numerická nula zůstává nulou. Rozlišení null/nula musí zachovat i další komponenty.

Do JSON zůstává původní německý název, český název, kategorie, synonyma a poznámka overit. Import do public_foods však ukládá pouze český název do name i name_cs, kategorii, confidence, zdroj, jeho identifikátor a šest výživových hodnot. Německý název, synonyma ani konkrétní poznámku overit do řádku nepřenáší. Novým položkám nepřidává značku, čárový kód ani výchozí porci.

## Jak číst A a B

Generátor přiřadí B, jestliže kód začíná D, X nebo Y, nebo má položka neprázdnou poznámku overit. Ostatním přiřadí A. Toto je vlastní klasifikace GlucoBite. Nezkoumá původ každé živiny a nepřepočítává statistickou nejistotu.

Původní BLS má u jednotlivých živin vlastní údaje o původu a referenci. Generátor tyto sloupce výslovně vynechává. [Dokumentace BLS 4.0, s. 5 a 15–17](https://blsdb.de/assets/uploads/BLS_4_0_Dokumentation_DE.pdf). Z A tedy nelze vyvodit, že byla celá položka laboratorně ověřena, a z B nelze poznat, zda důvodem byla receptura nebo neověřený překlad. Konkrétní důvod zůstává v původním JSON.

Stupeň neověřuje shodu obecné receptury se skutečným jídlem uživatele. Zobrazení zdroje a výživy vysvětluje [karta potraviny](../uzivatel/karta-potraviny.md); její popisky nelze zaměnit za samostatný odborný posudek.

## Identita a hledání

Stabilní identifikátor má tvar bls:<kód>. Funkce source_id pouze připojí předponu, neověřuje formát kódu ani neodstraňuje mezery. Běžný generátor kontroluje duplicitní kódy a české názvy. Importer však opírá identitu o kód; přejmenování téhož kódu je změnou existující položky.

Pro hledání synonym slozit provede Unicode NFKD, odstraní kombinující znaky, zmenší písmena, sloučí bílé znaky a ořízne krajní mezery. Například „  KNEDLÍKY  “ se změní na „knedliky“. Německé ß se nepřepisuje na ss. SQL hledání názvů má vlastní překladovou tabulku znaků; nelze mu obecně připsat plnou Unicode normalizaci Pythonu.

Dotaz kratší než dva normalizované znaky vrací bez hledání prázdný seznam. Dva znaky musí odpovídat celému synonymu. Od tří znaků stačí podřetězec. Výsledkem jsou identifikátory v pořadí JSON, běžně nejvýše 200. Kontrola stropu je až po přidání: nulový nebo záporný strop vrátí první shodu. Duplicitní identifikátory se v této funkci neodstraňují.

Serverové hledání propojí tyto identifikátory s podmínkou source=bls. Samotný index synonym nevrací kompletní potravinu; chybějící import do databáze nenahradí. Řazení a spojení s dalšími zdroji je popsáno v [serverovém hledání](potraviny-server.md); mobil má ještě vlastní [slučování a cache](hledani-potravin-mobil.md).

## Načítání, cache a chyby

nacti i _index_synonym mají vlastní cache o jedné hodnotě. Načtený slovník je sdílený měnitelný objekt. Úprava souboru za běhu se automaticky neprojeví; vyprázdnění jedné cache nevyprázdní druhou. V modulovém API není automatické sledování souboru ani časová expirace.

nacti kontroluje pouze to, že JSON je objekt a polozky je seznam. Chybějící soubor vyvolá FileNotFoundError; chybný JSON svou parsovací výjimku. Při stavbě indexu se chyby tohoto načtení mění na prázdný index, který se také zapamatuje. Pozdější oprava souboru v témže procesu tedy sama neobnoví synonyma. Chyby při zpracování jednotlivých položek už mimo tento try blok mohou propagovat.

Převod položky do řádku není úplný validátor výživy: int/float převádí na float, jinak vrací None; Python bool je zde považován za číslo. Neodmítá NaN či nekonečno. Ověřený dodávaný výběr má ve všech šesti polích konečná čísla nebo null. Tato kontrola konkrétního souboru není zárukou pro libovolný ručně upravený vstup.

## Původ a hranice ověření

Atribuce výběru: Bundeslebensmittelschlüssel (BLS) 4.0, Max Rubner-Institut, CC BY 4.0 — upraveno, přeloženo. Vydavatel uvádí citaci Max Rubner-Institut (2025), Bundeslebensmittelschlüssel, Version 4.0, Karlsruhe, DOI 10.25826/Data20251217-134202-0. [Oficiální stažení a citace](https://blsdb.de/download).

Při dalším sdílení výběru zachovejte označení autora, licenci, odkaz a uvedení provedených změn. Tyto požadavky shrnuje [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Licence dat neurčuje licenci ostatního zdrojového kódu GlucoBite.

Kontrola dokumentace používala původní funkce a skutečný ORM nad SQLite v paměti, syntetické XLSX a texty a čtení veřejného verzovaného výběru. Neporovnávala všech 1 483 řádků s originálním XLSX, neposuzovala překlady odborníkem a nepotvrzuje klinickou vhodnost položky pro konkrétního člověka. [Provozní postup](../provoz/import-bls.md) odděluje tvorbu souboru od zápisu do databáze.
