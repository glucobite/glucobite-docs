# Import a export katalogu

[Katalog](potraviny-a-katalog.md) · [Rozcestník](../README.md) · [Účet a export osobních dat](ucet-a-data.md)

**Katalog jídel → nabídka → Import z AI** načítá soubor katalogu vytvořený mimo aplikaci. Aplikace sama touto funkcí neposílá seznam jídel externí AI. Nabízí prompt ke zkopírování a vzorový soubor, aby výsledek měl očekávaný formát. Obsah živin je stále potřeba zkontrolovat: importované sacharidy se mohou později použít při návrhu dávky.

**Platnost:** tento návod popisuje poslední ověřený zdroj včetně ručního importu a přímého náhledu asistenta. Sestavení, nasazení a zprávy o používání rozlišuje [přehled vydání](../zmeny/vydani.md). Samotná existence novějšího kódu nedokládá jeho instalaci.

## Postup

1. Zkopírujte prompt nebo sdílejte vzor. Připravte katalog v podporovaném JSON formátu.
2. Použijte **Vybrat soubor (.json)** nebo **Vložit ze schránky**. Pokud výběr souboru v dané sestavě nefunguje, vložení textu je druhá dostupná cesta.
3. Projděte **Náhled importu**. Ověřte název, velikost porce, jednotku a živiny vztahující se k této porci. Vyberte jen správné položky. Název končící „(odhad)“ vyvolá žluté upozornění; položka však zůstává vybraná. Pokud ji použít nechcete, výběr zrušte.
4. Klepněte jednou na **Importovat vybrané**; v náhledu přímého asistenta na **Uložit do katalogu**. Je potřeba internet. Server nejprve provede kontrolu bez zápisu. Pokud přijme jen část položek, aplikace ukáže důvody a vyžádá rozhodnutí o pokračování. Zrušení vás vrátí k výběru. Pokud nepřijme nic, ukáže rovnou souhrn bez importu.
5. Zkontrolujte souhrn vytvořených, doplněných, přeskočených a odmítnutých položek. Následně se spustí pokus o synchronizaci na pozadí. Po jejím dokončení zkontrolujte nová jídla v katalogu: ruční import nese původ „z importu“, návrh přímého asistenta původ AI.

Pouhé načtení souboru nic neimportuje. Fotografie nejsou součástí tohoto formátu. Import nevytváří události snědení, inzulinové dávky ani historii úspěšnosti.

## Co zkontrolovat v náhledu a souhrnu

Náhled ukazuje hodnoty na uvedenou porci, nikoli automaticky na 100 g. Chybějící sacharidy mají otazník; jiná neznámá makra se vynechají. Název a hodnoty v náhledu nelze přímo upravit: u ručního souboru se vraťte, opravte podklad a načtěte jej znovu; u asistenta se vraťte do konverzace.

Po spuštění načítání vyčkejte na jeho dokončení a ověřte, že vidíte zamýšlený dokument. Souběžné načítání více vstupů může skončit v jiném pořadí a zobrazit starší náhled. Důvod „soubor nejde přečíst“ může znamenat také právě probíhající systémový výběr; nejprve jej dokončete nebo zrušte.

Čtěte i jednotlivé řádky souhrnu. Hlavička nemá samostatný počet neznámých výsledků. Řádek **nevíme** proto vyžaduje kontrolu katalogu po synchronizaci, i když ostatní počty vypadají v pořádku. U „doplněno“ mohou být názvy polí technické: carbs_g jsou sacharidy, protein_g bílkoviny, fat_g tuky, fiber_g vláknina, kcal energie a portion_grams hmotnost porce.

**Hotovo** zavře souhrn a nečeká na stažení nových jídel do telefonu. Když je zatím nevidíte, zkontrolujte připojení a dokončení synchronizace. Společná hláška souhrnu může mluvit o značce „z importu“ i po přímém AI návrhu; příslušná jídla mají ve skutečnosti původ AI. Chyba následné synchronizace nemusí změnit už zobrazený úspěšný souhrn.

Pokud indikátor Kontroluji nebo Importuji zůstane po chybě a nejde se běžně vrátit, nesnažte se opakovaně odesílat stejný import. Po obnovení aplikace nejprve ověřte připojení, katalog a synchronizaci. Některé neočekávané chyby odpovědi nynější obrazovka nezpracuje vlastní hláškou. Ani návrat do náhledu po neplatné serverové odpovědi sám nezaručuje, že předchozí zápis nic nezměnil.

## Formát a význam prázdných hodnot

Soubor má nejvýše 1 MiB a 500 položek. Obálka obsahuje `format: "glucobite-meal-catalog"`, `version: 1` a seznam `items`; volitelně `exported_at`. Každá položka vyžaduje název `name`, velikost porce `portion` a jednotku `unit` z `g`, `ml`, `ks`, `porce`. Neznámá pole mohou způsobit odmítnutí. Nejspolehlivější vstup je samotný JSON nebo jediný blok kódu obsahující tento JSON. Komentáře dovnitř JSON nepatří.

```json
{
  "format": "glucobite-meal-catalog",
  "version": 1,
  "items": [
    {
      "name": "Ukázkové pečivo",
      "portion": 80,
      "unit": "g",
      "portion_grams": 80,
      "carbs_g": 40,
      "kcal": 210,
      "protein_g": 7,
      "fat_g": 2.5,
      "fiber_g": null
    }
  ]
}
```

Čísla musí být JSON čísla, tedy například `2.5`, nikoli text `"2,5"`. Ukázka je syntetická a není nutriční doporučení. `null` nebo vynechané volitelné pole označuje neznámou hodnotu; nula znamená deklarovanou nulu. Neznámou vlákninu proto nenahrazujte nulou jen kvůli validaci.

Název má po normalizaci 2–120 znaků a nesmí obsahovat HTML, adresy webů ani neviditelné řídicí znaky. Porce má rozsah 0,01–2 000, hmotnost porce nejvýše 5 000 g, jednotlivé živiny nejvýše 2 000 g a energie nejvýše 5 000 kcal. Další kontroly posuzují vzájemný vztah živin, hmotnosti a jednotky; server navíc uplatňuje osobní strop sacharidů. Přijetí syntakticky platného souboru není potvrzením správnosti jeho výživových údajů.

## Odhady a text z chatu

Kopírovaný prompt žádá jeden blok JSON a u odhadnutých živin koncovou značku „(odhad)“ v názvu. Aplikace pozná tuto značku, nikoli skutečnou správnost údajů. Chybějící upozornění proto neznamená, že živiny někdo ověřil. Značka se uloží spolu s názvem a může ovlivnit rozpoznání duplicit.

Vložte pouze odpověď s jedním blokem JSON nebo samotný objekt katalogu. Při více uzavřených blocích kódu ruční import odpoví **Vložte jen odpověď AI (bez celé konverzace).** V takovém případě vyberte a zkopírujte pouze správný katalog; z celé konverzace se automaticky nevybírá první návrh. Není-li text v bloku, přijímání vět okolo má omezení. Limit 1 MiB platí pro všechen vložený text, i pro vysvětlení okolo. Samostatný asistent uvnitř aplikace má vlastní zpracování odpovědi a náhled; neznamená to, že ruční vložení celé konverzace projde.

## Duplicity a doplnění

Stejný název v souboru nebo katalogu se porovnává po normalizaci mezer a velikosti písmen. V tomto ručním importu je existující položka výchozím nastavením přeskočená. Jejím výběrem lze doplnit pouze prázdná pole, pokud odpovídá porce; již vyplněné hodnoty se nepřepíší. Pokud stejné místní jídlo ještě není synchronizované, nejprve synchronizujte a import zopakujte. Automaticky nevytvářejte jiný pravopis jen proto, abyste tuto kontrolu obešli.

Po doplnění zkontrolujte také **celé výsledné složení položky**, včetně hodnot, které už v katalogu byly. Současný server ověřuje novou importovanou položku, ale po doplnění prázdných polí už znovu nekontroluje společný součet původních a nových živin. Úspěšné „doplněno“ proto samo nedokládá jejich vzájemnou konzistenci.

U návrhu ze samostatného asistenta se existující položky katalogu pouze přeskočí; nelze do nich tímto náhledem doplnit hodnoty od AI. Nové položky nesou označení původu AI a upozornění na kontrolu hodnot podle obalu nebo tabulek. Samotná značka „(odhad)“ v názvu není totéž co tento evidovaný původ.

Varování může upozornit na chybějící sacharidy, neznámou hmotnost kusové porce, téměř celou porci tvořenou sacharidy nebo energii neodpovídající makroživinám. Rozlišujte varování ke kontrole od tvrdého odmítnutí položky.

## Přerušené spojení

Pokud se přeruší spojení při samotném zápisu, aplikace může ukázat, že neví, zda import proběhl. Zkontrolujte katalog po synchronizaci. Opakovaný import využívá kontrolu duplicit; nelze z chybějící odpovědi vyvodit, že nic nebylo uloženo. Stav „nevíme — server k položce nic nevrátil“ není úspěch ani potvrzené odmítnutí.

Starý server může vrátit informaci, že import nepodporuje. V takovém případě je nutná kompatibilní verze backendu. Při omezení četnosti aplikace doporučuje zkusit znovu za deset minut.

## Export

**Exportovat katalog** získá katalog ze serveru a otevře systémové sdílení JSON souboru. Vyžaduje připojení. Před exportem proto dokončete synchronizaci místních změn. Vyčkejte na otevření systémového sdílení; export může pokračovat i po opuštění katalogu. V jedné relaci spouštějte vždy jeden export a před dalším dokončete práci se sdíleným souborem: exporty ze stejného dne používají stejné jméno.

Tento soubor je přenosný seznam jídel; nenahrazuje úplný export účtu, zálohu telefonu ani export reportu pro lékaře.

Export zachovává i starší názvy, jednotky nebo hodnoty, které dnešní přísný import může odmítnout. Rovněž nemá vlastní strop 500 položek či 1 MiB; velký export nemusí jít vložit jako jeden import. Kategorie, poznámky, aliasy, fotografie, interní identity a historie tímto formátem nepřenášíte. Před obnovou na jiné instalaci proto ověřte náhled a souhrn odmítnutí.

[Mobilní čtení, náhled a varování](../technika/mobilni-katalog-format.md) · [Serverová pravidla](../reference/backend/katalog-format.md) · [Import, duplicity a export v kódu](../reference/backend/katalog-import.md)

Vlastník: katalog a synchronizace. Ověřeno: celý mobilní importní stavový automat a Dart výběr jsou významově popsané; 95 izolovaných kontrol původních metod a závislostí s paměťovými náhradami. Serverové schéma a kontrakt jsou ověřeny samostatně. Skutečný import, export, schránka, sdílení a telefonní průchod nebyly provedeny. [Platnost](../zmeny/vydani.md). Implementace: `MealCatalogImportPage`, `meal_catalog_format.dart`, `schemas/meal_catalog.py`, `services/meal_catalog_io.py`.

[Technický průchod importu, chyb a systémového výběru](../technika/import-katalogu-obrazovka.md) vysvětluje vazbu náhledu, kontroly serveru, zápisu a následné synchronizace.

[Systémový výběr souboru](../technika/json-picker-android.md) má samostatný výklad a 81 izolovaných kontrol Kotlinu; telefonní průchod čeká.
