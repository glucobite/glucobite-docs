# Slovník

[Rozcestník](../README.md) · [Seznámení](prehled.md)

| Pojem | Význam v této dokumentaci |
|---|---|
| CGM | Průběžné měření glykémie senzorem; záznam obsahuje hodnotu, jednotku, zdroj a čas měření. Čas přijetí na server může být pozdější. |
| mmol/L; mg/dL | Dvě jednotky glykémie. Před porovnáním musí být hodnoty ve stejné jednotce. Interní převody a jejich konstanty popisuje matematická karta. |
| U | Jednotka dávky inzulinu. Není totožná s gramem sacharidů. |
| IOB, aktivní inzulin | Modelový odhad zbývajícího účinku evidovaných rychlých dávek v jednotkách U. [Pravidla IOB](../medicina/iob.md). |
| DIA | Doba účinku modelu inzulinu v minutách. Je to parametr výpočtu, nikoli změřený konec účinku konkrétní dávky. |
| Peak | Čas vrcholu modelové aktivity inzulinu v minutách. Společně s DIA určuje tvar křivky. |
| Bazál | Bazální inzulin či bazální složka režimu; běžný výpočet rychlého IOB z těchto dávek nevychází. |
| Bolus | Dávka k jídlu nebo korekci; musí být odlišena navržená, potvrzená a skutečně zaznamenaná dávka. |
| Prostřik | Množství z pera označené jako příprava pera, nikoli podání do těla. Při správném označení se nemá započítat mezi podané dávky. |
| TDD | Celková denní dávka inzulinu. Odhad z historie má vlastní minimální počet dnů a pravidla zahrnutí. |
| ICR | Poměr gramů sacharidů na 1 U inzulinu. Například 12 g/U je jednotka parametru, ne doporučená hodnota pro čtenáře. |
| ISF | Citlivost na inzulin v mmol/L na 1 U. Používá se k přepočtu rozdílu glykémie na korekční dávku. |
| Korekční cíl | Hodnota, vůči které se počítá korekce. Není totéž co celý cílový interval statistiky. |
| MIDI | Historická větev návrhu dávky podle záznamů podobného/opakovaného jídla. Dostupnost závisí na způsobilé historii. |
| Na pero | Samostatně odvozená dávka přizpůsobená kroku pera. Není obecné matematické zaokrouhlení bez podmínek. |
| Rescue | Záznam skutečně přijatých záchranných sacharidů. Samotná výzva či odhad gramů ještě takovým záznamem není. |
| Pizza efekt | Označení pozdní reakce po jídle; detekce, připomínka a případný návrh mají vlastní heuristiky. |
| Katalogové jídlo | Opakovatelná definice jídla. Událost jídla přidává konkrétní čas a snědené množství. |
| Porce | Násobek stanoveného základu jídla. Pro gramy sacharidů je nutné znát, k jakému základu se nutriční údaj vztahuje. |
| TIR / TBR / TAR | Podíl času v pásmu / pod pásmem / nad pásmem. Vždy je potřeba znát hranice pásma, vážení a pokrytí. |
| TITR | Podíl času v užším pásmu; konkrétní hranice uvádí karta statistik. |
| GMI | Odhad odvozený z průměrné CGM glykémie. Není laboratorně změřené HbA1c. |
| HbA1c | Laboratorní glykovaný hemoglobin. Může být uložen v jiné jednotce než procentní GMI. |
| SD / CV | Směrodatná odchylka a variační koeficient; popisují rozptýlení hodnot při daném zpracování dat. |
| AGP | Souhrnný denní profil s percentily, nikoli průběh jednoho skutečného dne. |
| GRI / LBGI / HBGI / ADRR | Různé odvozené ukazatele glykemického rizika. Nesdílejí stejný vzorec ani stupnici. |
| Pokrytí | Část zvoleného období, pro kterou jsou dostupná použitelná měření podle konkrétního algoritmu. |
| Trend | Rychlost nebo směr změny. Šipka ze zdroje a číselná rychlost spočítaná aplikací nemusí být stejným údajem. |
| Čerstvost | Přijatelný věk údaje pro konkrétní účel. Limit pro graf, alarm, návrh a hodinky se může lišit. |
| Backfill | Pozdější doplnění starších dat. Zlepšuje historii, ale neznamená včasné doručení alarmu. |
| Synchronizace | Přenos změn mezi telefonem a serverem; lokální úspěch a potvrzení serverem jsou různé stavy. |
| Tombstone | Záznam označující zrušení/smazání položky, který dovolí změnu přenést na dalšího klienta. |
| Cache | Dočasně uchovaný výsledek. Bez kontroly jeho stáří není důkazem aktuálního stavu. |
| Snapshot reportu | Zachycený obsah reportu k okamžiku vytvoření; nemusí se měnit s pozdějšími záznamy. |
| Bearer token | Přístupový údaj předkládaný držitelem. Platný token může opravňovat k přístupu bez dalšího přihlašovacího formuláře. |
| Refresh token | Údaj pro obnovení přihlašovací relace; jeho životní cyklus je oddělen od krátkodobého access tokenu. |
| Nanečisto, shadow | Výpočet uložený pro porovnání nebo výzkum, který v dané větvi neurčuje výsledek nabídnutý uživateli. |
| Heuristika | Projektové rozhodovací pravidlo, například pevný práh; samo o sobě nemá statut klinicky validovaného modelu. |
| Ověřeno proti kódu | Text porovnán s implementací. Neznamená průchod na telefonu, nezávislé klinické posouzení ani prokázané nasazení. |

**Konvence:** `null` nebo pomlčka označuje chybějící/nedostupný údaj podle kontraktu; `0` je konkrétní hodnota. Časové údaje uvádějí časové pásmo tam, kde mění význam výsledku. Syntetické příklady používají nefunkční adresy a nemají být považovány za osobní léčebný postup.

<a id="migrace-a-databazove-pojmy"></a>

## Databázové pojmy při čtení migrací

Tyto pojmy pomáhají číst [výklad migrací serveru](../technika/migrace-zaklad-0001-0005.md) a [datový model aplikace](../technika/data/README.md).

| Pojem | Jak jej číst v migračních kapitolách |
|---|---|
| Migrace, revize | Očíslovaný krok změny databázového schématu, někdy i dosavadních dat. Číslo označuje místo v řetězci změn, ne potvrzení nasazení na konkrétním serveru. |
| `upgrade` / `downgrade` | Samostatně napsané kroky vpřed / zpět v řetězci revizí. Zpětný krok nemusí obnovit smazané hodnoty a není automatickou obnovou ze zálohy. |
| Schéma, DDL | Schéma popisuje uspořádání tabulek, sloupců a jejich omezení. DDL označuje příkazy měnící tuto strukturu; přepis či mazání uložených řádků je v kapitolách popsaný zvlášť. |
| Index | Databázová podpůrná struktura pro vyhledávání podle uvedených sloupců. Běžný index sám nepožaduje jedinečnost hodnot. |
| `UNIQUE`, unikátnost | Omezení opakování stejného klíče nebo kombinace sloupců. Záleží na přesných sloupcích a případné podmínce; zvláštní zacházení s `NULL` nelze odhadnout jen z názvu. |
| FK, cizí klíč | Vazba na odkazovaný záznam, například z `user_id` na účet. Sama neověřuje, že volající smí s tímto účtem pracovat. |
| SQL `NULL`, `nullable` | `NULL` označuje chybějící či nevyplněnou hodnotu; není to číslo `0`, `false` ani prázdný řetězec. `nullable` v tabulkách říká, zda ji deklarace připouští. |
| `CHECK` | Databázové omezení přípustných hodnot nebo jejich kombinací. Co přesně kontroluje, uvádí konkrétní kapitola; podobný název jiného sloupce nestačí. |
| Backfill v migraci | Jednorázové doplnění či přepočet již existujících řádků. Liší se od průběžného doplňování nových dat během používání aplikace. |

