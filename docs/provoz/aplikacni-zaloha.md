# Jak vzniká aplikační záloha a co znamená její výsledek

[Zálohy](zalohy.md) · [Obnova](obnova.md) · [Reference skriptu](../reference/provoz/zalohy-aplikace.md)

Vlastník: provozní správce. Platnost podle [matice vydání](../zmeny/vydani.md). Výklad vychází ze současného scripts/backup.sh včetně pravidla U15 pro provozní metriku. Dostupnost této změny na serveru je samostatná otázka nasazení. Kontroly běžely pouze nad syntetickými soubory, bez skutečné databáze, příloh a NAS.

## Účel a předpoklady

Skript vytváří místní aplikační sadu pro pozdější obnovu. Potřebuje Bash, běžné GNU nástroje, Docker, přístup do databázového i aplikačního kontejneru a zapisovatelný cíl. Jména kontejnerů, databáze a role jsou pevná. Tři proměnné prostředí mění cílové cesty, nikoli celou instalaci.

V hlavičce je uveden příklad cronu na 03:00; jeho přítomnost v souboru nepotvrzuje registraci ani úspěšné spouštění na konkrétním hostu. Skript neověřuje oprávnění uživatele GlucoBite, používá práva operačního systému a Dockeru. Vlastní zámek proti souběhu nemá. Dva běhy mohou mít odlišná, nebo při stejné sekundě i shodná jména sady.

## Pořadí kroků

```mermaid
flowchart TD
  P[Příprava cílů a úklidu] --> D[DB dump a kontrola]
  D --> U[Uploady a kontrola]
  U --> M[Modelový registr podle sondy]
  M --> L[Kopie deníku odvolání]
  L --> F[Metrika nenalezených potravin]
  F --> S[Značka dokončené denní sady]
  S --> K[Týdenní a měsíční kopie]
  K --> R[Rotace po jednotlivých vzorech]
  R --> H[Pokus o zápis potvrzenky pro dohled]
```

DB a uploady jsou povinné. U modelů, deníku a metriky se musí nejprve zjistit, zda existují. Výsledek sondy NE je legitimní nepřítomnost. Neúspěšný příkaz nebo neočekávaný výstup znamená neznámý stav a ukončení. Jiný typ objektu zastaví sadu u modelů a deníku. Pouze u metriky nenalezených potravin se tento konkrétní výsledek přeskočí s varováním. Přítomnost samotného datového adresáře kontejneru je také podmínkou sondy.

Jednotlivé archivy vznikají postupně za běhu aplikace. Stejné razítko proto neznamená společný atomický okamžik databáze, fotek a deníků. Komprese také není šifrování. Šifrovací klíče a konfigurace vyžadují vlastní chráněnou a obnovitelnou evidenci, jak vysvětluje [obnova](obnova.md).

## Ochrana před nedopsaným souborem

Archivy se zapisují do .part. DB musí projít úspěšným pg_dump, gzip, kontrolou komprimované velikosti alespoň 1 000 B a dokončovacího textu v posledních 4 096 rozbalených bajtech. Teprve pak dostane finální jméno. U tar archivů se ověřuje úspěch taru a integrita gzip, nikoli obnova aplikace.

EXIT trap maže vyjmenované .part aktuálního razítka, nikoli hotové archivy. Selhání uploadů tak může ponechat hotový DB dump bez .done. Takový soubor nesmí být zaměněn za kompletní sadu.

INT, TERM a HUP přecházejí na exit 1, který vyvolá úklid. Výpadek napájení a SIGKILL tento mechanismus neumožní. Další běh zkusí odstranit *.part v první úrovni tří větví pomocí podmínky find -mmin +360. Tento úklid je založen na stáří, nikoli na ověření vlastnictví aktivního procesu.

## Deník odvolání souhlasu

Živý deník se nejprve čte do dočasné kopie pod denní větví. Tar pak balí kopii. Pokud neprázdná kopie nekončí novým řádkem, skript její poslední řádek odstraní. Neprovádí přitom validaci JSON každého záznamu. Právě nedokončené odvolání v této sadě nemusí být přítomno.

Deník se nesmí při obnově bezmyšlenkovitě přepsat starší kopií: novější odvolání mají význam i po návratu staré databáze. Příslušný postup je v [obnově](obnova.md). Existence tohoto archivu není důkazem, že byla pozdější odvolání už přehrána.

## Nenalezené potraviny

U7 přidává food_not_found_<razítko>.json.gz. Vstupem je aktuální soubor food_not_found.json na disku kontejneru. Skript nepožádá backend o vyprázdnění paměťových počítadel, a proto nemusí obsahovat poslední události, které dosud nebyly uloženy. Význam této metriky popisuje [serverové hledání](../technika/potraviny-server.md).

Pokud cesta metriky existuje, ale není běžným souborem, sonda vrátí DIVNE a skript vypíše varování. Denní sada pokračuje bez jejího archivu a bez jejího řádku ve značce .done. Stejně se zapíše varování při chybě čtení nebo gzip této provozní metriky a denní sada může pokračovat bez ní. Toto pravidlo má dvě hranice: chyba zjišťovací sondy zastaví celý běh, stejně jako chyba přejmenování již vytvořené .part. Formulace „jakékoli selhání metriky nemá vliv na zálohu“ by neodpovídala kódu.

Kontrola gzip neověřuje platnost JSON. Izolovaný příklad ukázal, že text „not-json“ se úspěšně zabalí, uvede ve značce sady a běh dokončí. Kopie může být věrnou kopií disku, aniž je obsah použitelný jako měření.

Je-li archiv přítomen, účastní se i místních týdenních a měsíčních kopií a jejich retence. NAS kopie jej vybírá jako volitelnou část: přesné jméno musí být uvedeno ve vybrané denní .done a soubor musí existovat ve zdrojové složce. Bez řádku ve značce, v režimu bez značek nebo při chybějícím uvedeném souboru se metrika nekopíruje; poslední případ se hlásí varováním. Neúspěch samotného přenosu metriky je také varování, zatímco společná předběžná kapacitní kontrola může zastavit celý běh. [Pravidla kopie na NAS](zalohy.md#kopie-na-nas) zahrnují retenci i hranice ověření. Potvrzenka aplikační sady ani NAS kopie neobsahuje samostatnou velikost této metriky.

## Tři různé důkazy dokončení

| Doklad | Co přesně potvrzuje | Co z něj neplyne |
|---|---|---|
| Finální archiv bez .part | Daný krok prošel svými kontrolami | Dokončení ostatních částí |
| set_<razítko>.done | Denní fáze vytvořila povinné a vypsané volitelné archivy | Úspěch týdenní/měsíční kopie, retence, NAS nebo obnovy |
| backup_status.json s novým finished_at | Běh dospěl až k závěrečnému zápisu pro dohled | Platnost všech obsahů, kompletní retence ani úspěšný test obnovy |

Značka obsahuje pouze názvy a velikosti. Po jejím vzniku může selhat kalendářní kopie; denní značka zůstane, heartbeat se neposune. Opačně může být celá sada v pořádku a přesto chybět nový heartbeat, pokud cílový soubor neexistuje nebo nejde přepsat.

Potvrzenka se zapisuje přímo do existujícího souboru, bez atomického přejmenování. Obsahuje UTC čas dokončení a velikosti DB, uploadů a případného modelového registru. Neobsahuje velikost deníku ani metriky. Logování i selhání samotného zápisu potvrzenky dovolují pokračování.

## Retence a opakování

Daily ponechává 30 souborů každého vzoru, weekly a monthly po 12. Třídí podle času změny souboru, nikoli podle razítka v názvu. Vzory i denní dokončovací značky se zpracovávají odděleně; retence není kontrolou úplnosti historických sad.

Každá mazací pipeline potlačuje svůj neúspěch. V syntetickém příkladu neúspěšné odstranění ponechalo 32 DB archivů a skript přesto zapsal novou potvrzenku. Chybu retence proto nelze odhalovat jen podle stáří heartbeat. Předchozí komentář o potvrzení úspěchu všech kroků není doslovnou zárukou mazání.

Opakované spuštění vytváří další sadu podle aktuálního času; není idempotentní operací nad jedním neměnným jménem. Již vytvořené finální archivy se při chybě automaticky nevracejí zpět. Skript nemá automatickou opakovanou zkoušku po chybě ani měření obnovitelnosti.

## Co bylo skutečně ověřeno

Původní celý Bash skript prošel scénáři s úspěchem, nepřítomnými volitelnými částmi, malým či nedokončeným dumpem, neúspěšným čtením, neplatnou sondou, chybou přejmenování, kalendářními kopiemi, rotací a chybějícím logem/potvrzenkou. Kompresi, tar a textové operace prováděly skutečné nástroje Git Bash na Windows.

Docker byl nahrazen přesně vymezenými syntetickými proudy. Souborové operace pro kopírování, přesun, odstranění a úklid kontroloval adaptér omezující cíle na testovací podadresář dokumentace. Nešlo o skutečné pg_dump, linuxová oprávnění, cron, NAS, výpadek napájení nebo obnovení soukromé zálohy. Tyto výsledky dokládají větvení skriptu a obsah syntetické sady, nikoli hotovou provozní obnovu.


Nové větve byly ověřené sedmi izolovanými běhy celého skriptu: nesprávný typ metriky dokončil čtyři ostatní archivy, značku i potvrzenku; nesprávný typ modelů či deníku, chyba Dockeru, prázdná a neočekávaná sonda běh zastavily. [Přesný rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-provozni-delta-20261023).
