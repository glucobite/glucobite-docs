# Export datového dossieru — vývojářská reference

[Reference](../README.md) · [Aplikační záloha](zalohy-aplikace.md)

**Vlastník oblasti:** vývoj backendu a provozní exporty. **Dokumentovaný stav:** 6. listopadu 2026. **Ověření:** celý současný zdroj přečten ručně, `SOURCE_ONLY / NOT_EXECUTED`. Skript, Docker, SQL, export, archivace ani přenos nebyly spuštěny; skutečná data, prostředí a výstupní soubory nebyly otevřeny.

`scripts/export_dossier.sh` je Bash skript, který by při spuštění sestavil textový přehled, jedenáct CSV souborů a ZIP z vybraných databázových řádků. Tato stránka popisuje jeho vlastní tok a omezení, nikoli hotový dossier, úspěšný export, anonymizaci nebo medicínskou správnost vypočtených souhrnů. Není to postup k jeho spuštění nad skutečnými daty.

| Současný zdroj | Rozsah | SHA-256 |
|---|---|---|
| `scripts/export_dossier.sh` | 74 řádků, 5 581 bajtů | `5036009abe543da2a7c85e6710e8b6294b2bda0cb4a02ba9a04f47316b1a5e5e` |

Dvě existující evidenční identity označují `DB` a `dump`, ne dva testy. Starší inventární rozsahy 10–16 a 11–75 nejsou současnými hranicemi funkcí: nyní je `DB` na řádku 10 a `dump` na řádcích 11–16. Celosouborový otisk se proti starému popisovači změnil; původní zachycení jednotlivých těl a signatur se zde neobnovuje. Hlavní tok je popsán jako kontext souboru, bez vymýšlení další kanonické identity.

## Vstupy a životní cyklus

Příprava 6–9 nastaví `set -uo pipefail`, vlastní výběr `UID_`, cestu `OUT` a zavolá `mkdir -p`. Hodnota `UID_` je doslovné nastavení ve zdroji, nikoli přijatý argument příkazové řádky či zde čtený účet. Do dokumentace se neopisuje. `OUT` vzniká z pevné šablony s `date +%Y%m%d_%H%M`; provozní cesta zůstává neprůhledná. Přítomné proměnné stejného jména skript těmito přiřazeními předefinuje. Nemá vlastní parser přepínačů, nápovědu, režim dry-run ani větev apply.

Čas názvu výstupu pochází z procesu. Denní SQL souhrny mají samostatně uvedenou zónu `Europe/Prague`, zatímco relativní výběr CGM používá databázové `now()`. Skript nezavádí společný okamžik snímku, časovou zónu všech závislostí ani transakci kolem celého exportu.

Vlastní hlavní tok leží přímo na úrovni souboru. Načtení pomocí `source` by proto nebylo pouhou registrací funkcí: provedlo by také hlavní příkazy a změnilo proměnné, funkce a nastavení volajícího shellu. Způsob skutečného provozního volání není tímto čtením doložen. Nebyly čteny implementace Dockeru, PostgreSQL klienta ani dalších externích příkazů, jejich konfigurace, kontejnery nebo skutečné připojení.

<a id="symbol-039e947a438fd5c4"></a>
## `DB` — obal klienta PostgreSQL

**ID:** `SYMBOL-039e947a438fd5c4` · **Současné umístění:** 10 · **Ruční rozhraní:** `DB [argumenty pro psql…]`.

Zavolá `docker exec` pro pevně určený kontejner a uvnitř `psql` s vlastními volbami `-U` a `-d`. Doslovné cílové identity jsou neprůhledné. Všechny své argumenty předá přes uvozované `"$@"`; nevytváří z nich další shellový příkaz ani je sám nevaliduje. Hlavní tok a `dump` používají volbu `-c` s textem SQL.

Nemá explicitní `return`: jeho stav je stav posledního příkazu Docker/klienta. Nemá obnovu spojení, opakování nebo vlastní ošetření chyby. Při skutečném volání by spouštěl externí proces a předával mu databázový příkaz. Čtení zdroje neověřilo dostupnost kontejneru, oprávnění, klientskou konfiguraci, skutečné prostředí ani bezpečnost předaného SQL. Do tohoto rozsahu nepatří transitive přezkum klienta či serveru.

<a id="symbol-fabf576c49258a01"></a>
## `dump` — jeden CSV výstup

**ID:** `SYMBOL-fabf576c49258a01` · **Současné umístění:** 11–16 · **Ruční rozhraní:** `dump název_souboru select_text`.

První poziční argument určuje jméno pod `OUT`, druhý tělo výběru. Pomocník tiskne jméno, přes `DB -c` vloží výběr do `COPY (…) TO STDOUT WITH CSV HEADER` a standardní výstup přesměruje do souboru. Standardní chyby připojuje do `OUT/_errors.log`. Ověření názvu souboru, parametrické vázání SQL nebo redakci výsledných sloupců sám neprovádí.

Přesměrování vytváří či zkracuje cílový soubor ještě před úspěchem databázového příkazu. Po úspěšném stavu tohoto příkazu vypíše `wc -l` minus jeden řádek hlavičky. Jde o počet fyzických textových řádků; CSV s vloženými novými řádky nemusí mít stejný počet záznamů. Nejde o nezávislou kontrolu úplnosti exportu.

Při neúspěchu vypíše varování. Úspěšný `echo` ve větvi varování může zakrýt původní neúspěšný stav: helper nemá souhrnný seznam chyb ani závazný neúspěšný návrat. Chybějící první nebo druhý argument může při `nounset` přerušit shell dříve než vlastní varování. Další možné chyby zahrnují přesměrování, čtení souboru, aritmetiku a stdout. Jejich chování není obecně zachyceno. Volá jej jedenáct míst hlavního toku níže; žádné volání zde nebylo provedeno.

## Přesné části hlavního toku

| Úplný rozsah | Výstup a programový rozsah |
|---|---|
| 6–9 | Nastavení shellu, pevného výběru a časově pojmenovaného výstupu; vytvoření nebo opětovné použití adresáře. |
| 19–30 | `00_prehled.txt`: počty a nejstarší/nejnovější datum deseti tabulek přes `UNION ALL`, omezené `user_id`. Přehled neaplikuje jednotný filtr smazání. Chyby připojuje do stejného `_errors.log`. |
| 33–43 | `cgm_daily.csv`: denní seskupení v `Europe/Prague`, počty, průměr, minimum, maximum, odchylka a pojmenované ukazatele CV/GMI/TIR/TBR/TAR. Filtruje výběr a `is_deleted=false`. Číselné koeficienty, meze a zaokrouhlení zde nejsou nově medicínsky či numericky vyhodnoceny. |
| 46–53 | `insulin_daily.csv`: denní součty a počty. Rozlišuje `is_prime`, softwarové štítky `rapid`, `long` a `slow`, a přítomnost vazby `meal_event_id`. Platí výběr a `is_deleted=false`; nejde o doporučení dávky ani ověření jednotek skutečných dat. |
| 56–63 | Osm níže vyjmenovaných CSV s `SELECT *`, filtrem `user_id` a řazením podle času/data. Nemají zde filtr `is_deleted=false`. |
| 66–67 | `cgm_sample_raw_14d.csv`: sloupce `timestamp`, `value`, `source`, vlastní výběr, `is_deleted=false` a dolní hranice `now() - interval '14 days'`, řazení podle času. Explicitní horní hranice ani filtr zdroje nejsou uvedeny. |
| 70–74 | `zip -rq` vytvoří nebo aktualizuje `OUT.zip` z adresáře `OUT`; poté se vypíše cesta, velikost a textová rada pro přenos. Příkaz přenosu se pouze tiskne, neprovádí. |

Přehled zahrnuje `glucose_readings`, `insulin_doses`, `meal_events`, `garmin_daily_data`, `garmin_realtime_readings`, `oura_daily_sleep`, `oura_daily_readiness`, `health_connect_daily`, `hba1c_readings` a `weight_readings`. Neznamená to, že všech deset má vlastní úplný CSV export.

Osm samostatných tabulkových souborů je přesně `meal_events.csv`, `insulin_doses.csv`, `garmin_daily_data.csv`, `oura_daily_sleep.csv`, `oura_daily_readiness.csv`, `health_connect_daily.csv`, `hba1c.csv` a `weight.csv`. Použití `SELECT *` není příslib minimálních sloupců nebo anonymizace. Přehled, denní souhrny a tyto tabulkové výběry navíc nemají totožné filtry smazání; nelze je bez dalších předpokladů zaměnit za stejný soubor záznamů.

Vlastní SQL používá výběry a `COPY … TO STDOUT`, neobsahuje vlastní `INSERT`, `UPDATE` či `DELETE`. To není runtime ověření serverových účinků. `UID_` se vkládá do textu příkazů přímo; skript nedokládá validaci nebo parametrické vázání tohoto výběru. Skutečné SQL ani výsledky nebyly odeslány nebo otevřeny.

## Chyby, částečné výsledky a úklid

`set -u` a `pipefail` neznamenají `set -e`: skript volbu `-e` sám nenastavuje. Neúspěšný přehled, CSV export nebo ZIP proto nemusí zastavit další příkazy. Helper navíc mění viditelné chování některých chyb na výpis varování. Není zde celková transakce, atomické předání výstupů, součet úspěšných exportů ani explicitní závěrečný `exit` podle všech kroků. Pokud tok doběhne, rozhoduje stav posledního `echo`, nikoli souhrnná kontrola vytvořených souborů.

Adresář se nemaže a protokol chyb se připojuje. ZIP může aktualizovat existující archiv. Časová šablona rozlišuje jen do minut; při shodném názvu je možné opětovné použití starších výstupů a záznamů. Zdroj nemá `trap`, mazání dočasných souborů, obnovu předchozích souborů ani kontrolu čistého adresáře. Výsledkem selhání mohou být prázdné či částečné CSV vedle jiných hotových souborů, starší obsah nebo neúplný archiv. Závěrečný text „hotovo“ sám jejich existenci či úplnost neověřuje.

Velikost pro závěrečný tisk získává přes `du -h` a `cut -f1`; cesta je zobrazena s předponou pracovního adresáře. Selhání těchto pomocných příkazů není samostatnou kampaní validace archivu. Textová rada obsahující přenos není důkazem kopírování, zveřejnění ani přístupu k zařízení. Provozní identity, host a kořeny cest se do reference nepřebírají.

## Ručně odvozené příklady — NOT_EXECUTED

| Situace | Očekávání z čteného toku; nebylo provedeno |
|---|---|
| Jedno `COPY` selže | Cílový soubor už může být vytvořen nebo zkrácen, chyba se připojí do protokolu a helper se pokusí vytisknout varování. Další výstupy mohou pokračovat. |
| Dvě spuštění mají stejné `OUT` | `mkdir -p`, připojování chyb a aktualizace ZIP nezaručují čistou sadu nového běhu. Nejde o zde provedená spuštění. |
| CSV obsahuje víceřádkové pole | Fyzické řádky minus hlavička nejsou obecně totožné s počtem CSV záznamů. |
| Archivace selže, pozdější tisk uspěje | Závěrečná zpráva ani výsledný stav posledního tisku nemusí znamenat úspěšný archiv. |

Doložen je pouze úplný zdrojový kontrakt tohoto souboru. Neproběhl export, kontrola zdravotních vzorců, zkouška oprávnění, přezkum skutečného dossieru ani potvrzení provozního úspěchu. Aplikační záloha má vlastní účel a datovaný rozsah; tento export ji nenahrazuje.
