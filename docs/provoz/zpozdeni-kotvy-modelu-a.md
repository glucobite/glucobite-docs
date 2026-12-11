# Jak číst zpoždění kotvy Modelu A

[Provoz](README.md) · [Technický Model A](../technika/model-a.md) · [Hodnocení modelu](../medicina/model-a-hodnoceni.md) · [Reference šesti SQL částí](../reference/backend/o146-diagnostika.md)

Diagnostika O146 zjišťuje rozdíl mezi časem měření použitého jako kotva a zaznamenanou dostupností tohoto měření na serveru. Pomáhá posoudit, zda výzkumný výsledek správně zachycuje opožděná data. Nemění výběr měření, predikci, dávku ani alarm a sama nepřepočítává hodnocení modelu.

Vlastník: provoz a výzkum. Stav: čtecí SQL je ověřené proti kódu; novější hlavní zápis O146 v BACKLOG ze 15.10. již dokládá **hlášení majitele o provedeném měření a rozhodnutí A**. Dokumentační běh měření nezopakoval a nečetl jednotlivé záznamy z DB. [Platnost vydání](../zmeny/vydani.md).

## Poslední doložené měření a platné rozhodnutí

Hlavní zápis O146, doplněný 15.10. v commitu f57185aa, uvádí následující výsledky čtecího SQL spuštěného majitelem. Jde o převzatý agregovaný záznam, nikoli o nové měření při tvorbě dokumentace. [Původ a rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-o146-prevzate-mereni).

| Údaj | Převzatá hodnota |
|---|---|
| Období kotev | 27.9.–15.10.2026 |
| Řádky s kotvou zahrnuté do měření | 5 062 |
| Zaznamenaný zdroj | Jen dexcom_share |
| Medián zpoždění | 2,5 min |
| P90 / P99 | 4,5 / 5,1 min |
| Maximum | 37 min |
| Podíl nad 5 / nad 15 / nad 60 min | 2,8 % / 0,1 % / 0 % |
| Řádky bez kotvy | 37 506; zdroj je označuje jako legacy před B2 |

**Platné rozhodnutí majitele je varianta A:** ponechat čas měření a u výsledků Modelu A uvádět, že data přicházejí přibližně o2,5 minuty později. Po přidání Libre nebo delším offline stavu telefonu se má měření zopakovat. Tyto výsledky nelze přenášet na jiný zdroj či jiný způsob přenosu bez nových podkladů.

Dřívější varianta C znamenala sběr bez rozhodnutí a poznámka ze 14.10. uváděla překročený termín. Obě jsou překonané novým datovaným hlavním zápisem. Jejich ponechané kopie jinde v BACKLOG nejsou současným stavem tohoto bodu.

Podíl 2,5/30 činí přibližně 8,3 % třicetiminutového horizontu. **Není to změřené procento zkreslení chyby modelu, jeho zlepšení ani spolehlivosti.** K takovému závěru by bylo třeba samostatné párové vyhodnocení. Zvolená varianta A sama neuděluje M4 PASS a nepovoluje zobrazení predikcí člověku.

Převzatý záznam neobsahuje celý původní výstup psql, přesný čas běhu ani všechna nastavení session. Počty nadále interpretujeme podle skutečných filtrů SQL níže. Nejde o počet unikátních měření ani osob.

## Čtyři různé časy

Anchor_timestamp je čas vybraného měření. Anchor_available_at se při zápisu doplní jako maximum anchor_timestamp a created_at odpovídajícího řádku glucose_readings. Pokud dostupnost nelze dohledat, zůstane null. Nejde o created_at samotné predikce.

Decision_at je čas rozhodovacího bodu modelu, nikoli automaticky okamžik příchodu kotvy. Latency_ms měří délku inferenčního pokusu. Diagnostika počítá pouze rozdíl dostupnost minus měření v minutách. Maximum použité zapisovatelem omezí záporný rozdíl na nulu; dotazy samotné případné nestandardní záporné údaje neodfiltrují.

Informace o dostupnosti se v této cestě ukládá pro audit. Samotná existence sloupce neznamená, že model při výběru všech vstupů používá pouze skutečně dostupná data. Přesná cesta je popsána v [Modelu A](../technika/model-a.md).

## Co zahrnuje pět souhrnů

| Souhrn | Výběr a výsledek |
|---|---|
| 1: počet a období | Nenulový důvod volby i oba časy; počet a první/poslední den měření |
| 2: zpoždění | Stejný výběr; medián, p90, p99 a maximum v minutách |
| 3: překročení prahů | Stejný výběr; počet a procento řádků s d > 5, d > 15 a d > 60 minut |
| 4: zdroj kotvy | Stejný výběr podle anchor_source; počet, medián, p90 a procento nad 15 minut |
| 5: bez času kotvy | Anchor_timestamp je null; počet podle anchor_decision |

První čtyři souhrny nevyžadují konkrétní text rozhodnutí ani úspěšnou predikci. Nemají datum od/do, filtr uživatele, model_id, contract_version nebo deduplikaci anchor_reading_id. Měří tedy **řádky predikcí v celé uchované tabulce**, nikoli automaticky všechny jedinečné CGM body. Dva spouštěče mohou použít stejnou kotvu a zvýšit její váhu. Rozsah dnešního zapisovatele sám není SQL filtr.

Pátý souhrn není úplný seznam vyřazených řádků: řádek s anchor_timestamp, ale bez anchor_available_at nebo anchor_decision, není ani v prvních čtyřech, ani v pátém. Součtem jeho počtu a prvního souhrnu proto nelze obecně určit velikost celé tabulky.

Null anchor_source dostane označení ?, zatímco prázdný text zůstane vlastní skupinou. Null anchor_decision v pátém souhrnu dostane popisek legacy row. Ten odpovídá konvenci starších řádků bez doplnění migrací, ale není samostatným důkazem původu libovolného řádku. Skupiny se řadí podle počtu sestupně; shodné počty nemají další pořadí.

## Percentily, hranice a chybějící data

Percentile_cont používá interpolaci mezi sousedními hodnotami; nejde jen o výběr jednoho řádku. Výsledky se převádějí na numeric a zaokrouhlují na jedno desetinné místo. Prázdný soubor má count=0, zatímco časy, percentily a procenta zůstanou null. Skupinové dotazy bez dat nevrátí žádnou skupinu. [PostgreSQL 15: agregace](https://www.postgresql.org/docs/15/functions-aggregate.html).

Prahy jsou striktní: přesně 15 minut nepatří do podílu nad 15 minut. Nejde o doporučené medicínské meze. Příklady níže jsou odvozená očekávání pro kontrolu interpretace, nikoli naměřená data nebo provedený SQL test.

Pro osm syntetických zpoždění **0, 5, 5, 15, 16, 60, 61, 120 minut** je medián 15,5 min. P90 leží 30 % mezi 61 a 120: 61 + 0,3 × 59 = 78,7 min. P99 je 61 + 0,93 × 59 = 115,87, po zaokrouhlení 115,9 min. Maximum je 120,0 min. Podíl nad 5 minut je 5/8 = 62,5 %, nad 15 minut 4/8 = 50,0 % a nad 60 minut 2/8 = 25,0 %.

Měření ve 12:00 s created_at 11:59 dostane zaznamenanou dostupnost 12:00 a zpoždění nula. Created_at 12:03 dává tři minuty. Neznámé created_at neposkytuje nulové zpoždění: dostupnost zůstane neznámá a řádek neprojde společným filtrem.

## Připravený postup pro správce

Tento postup je zkontrolovaný proti souboru, ale nebyl spuštěn. Potřebujete vlastní oprávněné připojení PostgreSQL přes psql, správné cílové prostředí a tabulku se sloupci migrace 0094. Skript sám nespouští migraci a jeho součástí není přihlašování.

1. Zvolte a zkontrolujte vlastní cílovou databázi; připravte připojení běžným provozním postupem. Přístupové údaje nepatří do sdíleného výstupu.
2. Z kořene zdrojů lze v připraveném prostředí psql načíst soubor příkazem uvedeným níže. Přepínač ON_ERROR_STOP je součást tohoto připraveného vyvolání, nikoli původního SQL.
3. Zkontrolujte dokončení všech pěti dotazů bez chyby a konečný ROLLBACK. Nadpis vypsaný echo ještě neznamená úspěch následujícího dotazu.
4. K výsledku uložte čas měření, revizi a otisk skriptu, verzi DB, časové pásmo session, izolaci a rozsah dat. První a poslední den jsou dny kotev v pásmu session, nikoli přesné UTC hranice.
5. Rozdíly souhrnů posuďte podle filtrů a možných souběžných změn. Nula řádků s dostupností neprokazuje nulové zpoždění.
6. Výsledek předejte k výzkumnému rozhodnutí o časovém základu. Samotný běh nic nezmění; případná jiná verze výpočtu potřebuje oddělené rozhodnutí a evidenci.

~~~text
psql -X -v ON_ERROR_STOP=1 -f scripts/diagnostika/o146-zpozdeni-kotvy-2026-10-15.sql
~~~

Skript obsahuje BEGIN TRANSACTION READ ONLY a končí ROLLBACK. Nemá vlastní timeout ani nastavení izolace. Při výchozím Read Committed může každý SELECT vidět nově potvrzené změny; READ ONLY samo nezaručuje stejný snímek pro všech pět souhrnů. Přesnou izolaci použitého spojení je proto nutné evidovat. [PostgreSQL 15: izolace transakcí](https://www.postgresql.org/docs/15/transaction-iso.html).

Výstup neobsahuje jednotlivé glykémie či ID účtů, ale ukazuje období, počty a zdroje. Nepotlačuje malé skupiny. Před sdílením proto patří do kontroly výstupu i jeho souvislosti s konkrétní instalací. Ukázka příkazu zde nepřebírá soukromou adresu nebo účet ze zdrojového komentáře.
