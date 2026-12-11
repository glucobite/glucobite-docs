# Jak ověřit pravidelný úklid dat

[Provozní příručka](README.md) · [Pravidla uchování](../technika/uchovani-a-uklid.md) · [Systém v dohledu](../dohled/system.md) · [Koš po výmazu](vymaz-a-kos.md)

Úspěšné spuštění, odstranění konkrétních dat a aktualizace dokladu jsou tři odlišné výsledky. Tento postup pomáhá určit, který z nich je doložen. Vlastník: provozní správce. Vychází z aktuálního zdrojového spouštěče ve [snímku dokumentace](../zmeny/vydani.md); nová kontrola živého cronu ani skutečný úklid zde neproběhly.

## Co spouštěč provádí

`scripts/cleanup.sh` spouští proces Pythonu v kontejneru pojmenovaném `glucobite` a přímo volá `cleanup_all()`. Potřebuje Bash, dostupný Docker, přístup k tomuto kontejneru a funkční databázové závislosti aplikace. Neprochází přímý vstup `python cleanup_tasks.py`, takže sám v této cestě nevolá `wait_for_db` ani `setup_logging(debug=True)`.

Zdrojový komentář uvádí týdenní cron `0 4 * * 0`; přítomnost komentáře není důkaz jeho instalace. Na vlastní instanci ověřte skutečný plánovač, účet spouštění, pracovní cestu, časové pásmo a přístup k Dockeru. Dohledová stránka /system úklid nespouští. Celý úklid nemá přepínač „nanečisto“; ruční spuštění může okamžitě mazat způsobilé řádky. Samostatný audit objemu glykémií je čtecí funkce popsaná v technické kapitole.

| Soubor | Výchozí zdrojová cesta | Účel |
|---|---|---|
| Log | `/var/log/glucobite-cleanup.log` | Průběžný stdout/stderr a zprávy spouštěče. |
| Potvrzenka | `/cesta/ke/glucobite/data/cleanup_status.json` | UTC `finished_at` po nulovém kódu procesu. |
| Deník posledního selhání/zotavení | `/cesta/ke/glucobite/data/cleanup_failures.json` | `failed_at` nebo `ok_at`, `consecutive`, `last_error`, `script`. |

Cesty popisují výchozí skript; `/cesta/ke/glucobite` zastupuje pevnou složku GlucoBite na serveru autora. Nejsou tvrzením, že jsou na jiné instalaci dostupné. Kód dovoluje nahradit je `GB_CLEANUP_LOG`, `GB_CLEANUP_STATUS` a `GB_CLEANUP_FAILURES`; komentář je určuje pro izolované testování. Dokumentační test využil vlastní cesty pod pracovní dokumentací a vždy nahrazený Docker.

## Jak číst úspěch a chybu

1. Čtěte poslední potvrzenku a oddělený deník. Novější `failed_at` nezaměňujte za čerstvý úspěch. `consecutive` počítá po sobě jdoucí neúspěšné procesy, nikoli počet chybných dílčích tabulek.
2. Porovnejte čas se skutečným rozvrhem. Výchozí práh dohledu je 180 hodin, tedy týden a 12 hodin. Výpadek zápisu dokladu může vytvořit starý či chybějící stav i po provedené práci.
3. V logu rozlište chybu kontejneru či procesu, chybu konkrétní retenční úlohy, chybu auditu růstu a chybu dočištění účtu. Závěrečné `cleanup.all_done` nepokrývá všechny potlačené výjimky.
4. Při dočišťování účtu posuďte `cleanup.erasure_trash_failed`, `cleanup.erasure_artifacts_failed` a výsledky [úklidu koše](vymaz-a-kos.md). Nulový počet smazaných položek sám neprokazuje prázdné úložiště.
5. Při přerušení některého z prvních sedmi kroků počítejte s částečně provedeným během. Již commitnuté odstranění se nevrací; další kroky se nemusely vůbec spustit.

Spouštěč čte `PIPESTATUS[0]`, tedy kód skutečného `docker exec`, a nikoli stav zápisu pomocí `tee`. Při nenulovém kódu uchová starou potvrzenku, zkusí zvýšit deník selhání a vrátí stejný kód. Při nule může resetovat již existující deník a zapsat potvrzenku. Zachycená chyba uvnitř Pythonu, která proces nezastaví, tímto mechanismem jako selhání procesu rozpoznána není.

## Chybí log nebo potvrzenka

Log i potvrzenka se zapisují jen tehdy, když cílový soubor už pro test `-w` vyhovuje. Chybějící soubor se automaticky nezaloží jen proto, že jeho rodič je zapisovatelný. Správce má na konkrétní instalaci ověřit existenci, vlastníka, oprávnění a předání do kontejneru dohledu. Kopírování původního soukromého jména účtu z komentářů není přenositelný postup.

Deník selhání má jiné pravidlo: při neexistujícím souboru může vzniknout, pokud je rodič zapisovatelný. Po čistě úspěšném běhu se však nový deník nezakládá. Při úspěchu se přepíše pouze již existující. Selhání zápisu logu, deníku či potvrzenky se hlásí do výstupu a nemá samo změnit kód úspěšné práce na neúspěch.

Pokud nefunguje zápis do logu, výstup pokračuje na stdout. Doručení e-mailem závisí na skutečném cron/mail nastavení; samotný skript SMTP neposílá a doručení negarantuje. Při chybě zápisu potvrzenky proto hledejte výstup v kanálu, který daný plánovač opravdu uchovává.

Deník je přepisovaný souhrn: úspěch nahradí `failed_at` údajem `ok_at` a vynuluje čítač. Zápisy nemají atomickou výměnu ani zámek. Souběžné spuštění může vést ke konfliktu čítače či dokladů. Čteč může při rozpracovaném zápisu zachytit neúplný JSON a vyhodnotit jej jako neznámý stav.

## Rozsah ověření

28 Bash kontrol ověřilo nulový i nenulový kód, dvě navazující chyby a zotavení, selhání tee, chybějící soubory i adresáře, neplatný deník, neúspěšný zápis potvrzenky a escapování textu. Běžela nezměněná kopie spouštěče nad syntetickými soubory; Docker byl vždy náhrada vracející určený kód. Git Bash na Windows není ověření linuxových UID, cronu, mailu ani nasazeného kontejneru.

105 kontrol Pythonu doplňuje přesné hranice, skutečné predikáty nad paměťovým SQL a větve selhání. PostgreSQL funkce pásma a fyzické velikosti byly čteny a jejich parametry přezkoumány, nikoli spuštěny na živé DB. [Reference](../reference/backend/uklid-dat.md) poskytuje dohledatelnost každé vlastní funkce.

[Proaktivní monitor](../technika/alerty-server.md) ukládá text zprávy také do plaintext extra.message. Odmazání title/body při úklidu tedy neznamená odstranění každého textu v řádku; toto JSON pole má odlišný osud a výchozí časové mazání celých řádků je hodnotou nula vypnuté.

Souhrn cleanup.erasure_leftovers ve zdroji U7 přenáší také kos_neoveren: při hodnotě 1 nelze koš považovat za ověřeně prázdný. Chybějící nebo null údaj se nenahrazuje nulou. [Výklad jednotlivých čítačů](vymaz-a-kos.md) a [dostupnost vydání](../zmeny/vydani.md).
