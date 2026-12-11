# Provozní příručka

[Synology NAS: rozsah zkoušky DS224+](../instalace/synology-nas-zkouska.md) — datovaný projektový pokus se syntetickými daty, dvě cesty sestavení a rozdíl mezi ruční zálohou, plánovanou úlohou a skutečnou obnovou.

[Raspberry Pi a USB zálohy](../instalace/raspberry-pi-a-usb-zalohy.md) — co projekt vyzkoušel na Pi 3 B+, co znamenají paměťová čísla a proč loop disk, restart a seznam dumpu nepředstavují fyzickou flashku, výpadek napájení a úplnou obnovu.

[Čtení výsledku Flutter testů v gb.ps1](../reference/provoz/gb-flutter-testy.md) rozlišuje 0/0, samé skipped, chybějící log a skutečný dokončený výsledek od backendové G5.

[Hlavní rozcestník](../README.md) · [Instalace](../instalace/README.md) · [Dohled](../dohled/README.md)

Provoz zahrnuje dostupnost serveru i schopnost prokázat přenos a obnovit data. Zelená jednotlivá kontrola má vždy konkrétní rozsah. Vlastník: provozní správce; dokumentované vydání a meze dosavadních zkoušek jsou v [evidenci vydání](../zmeny/vydani.md).

| Potřebuji | Postup |
|---|---|
| Doplnit pouze sedm polí rozpadu historické dávky | [Doplnění rozpadu](doplneni-rozpadu.md) |
| Znovu sestavit celou historii jídel | [Jednorázová přestavba](prestavba-historie-jidel.md) |
| Rozlišit běžící proces, funkční disk a úlohy | [Zdraví serveru](zdravi-serveru.md) |
| Rozlišit doplnění textů souhlasů a skutečné udělení souhlasu | [Kontrola katalogu při startu](souhlasy-pri-startu.md) |
| Porozumět startu a souběhu | [Start, migrace a ukončení](../technika/start-serveru.md) |
| Založit prvního správce a bezpečně vydat pozvánku | [První správce a pozvánky](prvni-spravce-a-pozvanky.md) |
| Vydat jednorázový kód pro zapomenuté heslo na serveru bez e-mailu | [Obnova hesla správcem](obnova-hesla-spravcem.md) |
| Určit, co je v sadě a co znamená potvrzenka | [Zálohy](zalohy.md) |
| Vrátit databázi, soubory a novější odvolání | [Obnova](obnova.md) |
| Rozlišit důsledky různých výpadků | [Matice výpadků](vypadky.md) |
| Posoudit chybějící telefonní hlášení | [Pacienti v dohledu](../dohled/pacienti.md) |

Čtení zdrojů a syntetická kontrola se vedou odděleně od zásahu do živého provozu. Zdejší dokumentační práce produkci nepoužila jako testovací prostředí. Obnova a čistá instalace zatím nemají nový úplný provozní důkaz.

[Souvislá příprava záloh a obnovovací zkoušky](backup-obnova-pruchod.md) propojuje předpoklady, tři odlišné skripty, servisní prostředí, nový cluster a přejímací protokol. [První server](../instalace/prvni-server.md) a [samostatný dohled](../instalace/prvni-dohled.md) předcházejí použití aktualizačních obalů.

- [Porovnání historie a B+ — dotazy 8/8b/10/10b](diagnostika-historie.md)

- [Výmaz účtu a dočištění koše](vymaz-a-kos.md) — pending, odložené značky, živý účet a neověřitelné cesty.

- [Logy a stav sběru chyb](logy-a-sber-chyb.md) — postup při prázdném dohledu, rozdíl logu a telemetrie, rotace a10přímo čtených proměnných.

- [Jak ověřit pravidelný úklid](uklid-dat.md) — plánovač, log, potvrzenka, deník selhání a meze souhrnného úspěchu.

- [Zpoždění kotvy Modelu A](zpozdeni-kotvy-modelu-a.md) — pět čtecích souhrnů O146, jejich jmenovatele a meze.

- [Nenalezené potraviny](potraviny-nenalezeno.md) — význam čítačů, filtrace, perzistence a omezení provozního přehledu.

- [Základní veřejný katalog potravin](zakladni-katalog-potravin.md) — pevná data, správní import, opakování a meze původu.

- [Sestavení a import BLS](import-bls.md) — český výběr, režim nanečisto, přepis a chyby.

- [Průběh a selhání aplikační zálohy](aplikacni-zaloha.md) — význam archivů, .done, potvrzenky a nové potravinové metriky.

- [Plná testovací brána a noční běh](plna-brana.md) — zámek, potvrzenky, sběr, výsledky a návaznost na nasazení.

- [Přístup a připravenost dohledu](dohled-pristup-a-pripravenost.md) — význam health/ready/armed a řešení potíží.

- [Provoz a diagnostika hlídače](hlidac-dohledu.md) — zprovoznění, oddělené ověření kanálů a význam logů.

- [Kontrola zdraví serveru](kontrola-zdravi.md) — příprava vlastního cíle, význam všech oblastí, GitHub, zálohy a meze výpisu.

- [Nasazení backendu z PowerShellu](nasazeni-backendu.md) — místní brány, Git, SSH, výjimka dokumentace, build, měření a konečný doklad.

- [Nasazení dohledu z PowerShellu](nasazeni-dohledu.md) — samostatný redeploy, brány, ready/armed/síť a význam konečného výpisu.

- [Připravovat darovací balíčky](darovani-dat-exporter.md): správce backendu, příjemci, outbox a otevřené hranice.
- [Provozovat přijímací schránku](prijimaci-schranka.md): oprávnění, ukládání, limity a oddělené správní operace.
