# Co funguje při výpadku

[Provoz](README.md) · [Senzory](../uzivatel/senzory.md) · [Upozornění](../uzivatel/upozorneni.md) · [Diagnostika](../uzivatel/diagnostika.md)

Vlastník: správci mobilu a provozu. Vydání: [snímek V1](../zmeny/vydani.md). Stav: souhrn podmínek doložených implementací; skutečné odpojení sítí, telefon a hodinky zatím nebyly v tomto běhu vyzkoušeny. Matice je zároveň seznamem situací pro přejímací testy.

„Uloženo“, „odesláno“, „přijato serverem“ a „zobrazeno jinde“ označují různé kroky. Stejně tak běžící služba, poslední úspěšný cyklus a čas posledního měření nejsou jedna informace. Při problému nejprve zjistěte, který krok přestal fungovat, a zaznamenejte jeho čas.

## Sítě a server

| Výpadek | Co může zůstat dostupné | Co přestane nebo se omezí | Fronta a zotavení |
|---|---|---|---|
| Internet telefonu | Již uložený místní deník a lokální formuláře; místní čtení NFC při splněných předpokladech | Nová data ze síťových Libre/Dexcom účtů, serverové požadavky, nová serverová doporučení a sdílení | Některé události zůstávají čekat v místní databázi/frontě. Po spojení ověřte úplný výsledek synchronizace; samotný nový pokus nestačí. |
| Cloud zvoleného senzoru | Starší naměřená data a jiné dostupné zdroje; backend může dál obsluhovat deník | Nová data tohoto senzoru v telefonu i serveru, pokud obě cesty používají stejný cloud | Obnovené přihlášení není novým měřením. Ověřte čas vzorku; zpětné doplnění má limity konkrétního poskytovatele, úplné zaplnění mezery není zaručeno. |
| Vlastní backend | Místní deník a případná přímá telefonní cesta ke cloudu senzoru | Synchronizace, serverové návrhy/reporty, přístup dohledu k API; serverové doplnění zdrojů | Události mohou čekat. Po obnově porovnejte lokální a serverový stav, chyby fronty a poslední úplný úspěch. Přímý CGM přenos stále vyžaduje vlastní fungující relaci a pozadí. Že u Dexcomu přímá cesta přijímá měření i bez serveru, je ověřeno automatickými testy; na fyzickém telefonu se zastaveným serverem nevyzkoušeno. Skutečné doručení alarmu nízké glykémie při zastaveném serveru ověřené není u žádného senzoru. |
| Databáze | Již načtené klientské informace; jednotlivé procesy mohou technicky běžet | Většina účtovaných serverových čtení a zápisů; při startu server čeká a nakonec může selhat | Liveness vrací 503. Po opravě spojení ověřte startup, migrace, úlohy a konkrétní zápis; odpověď proxy sama nestačí. |
| Zapisovatelné úložiště serveru | Část DB a CGM cest podle konkrétní služby | Uploady, lékařské dokumenty a ukládání souborové cache mohou selhávat | Readiness/ops ukáže storage error, zatímco liveness může být ok. Opravte příčinu a zopakujte konkrétní upload; neodvozujte uložení souboru jen z existence jeho DB záznamu. |
| Přístupový/obnovovací token GlucoBite | Již místně uložený obsah podle stavu relace | Autorizované serverové cesty, pokud obnova tokenu neuspěje | Zkontrolujte účet a přihlášení. Odhlášení či přepnutí účtu čistí místní stav, proto neslouží jako první univerzální oprava čekající fronty. |
| Token či heslo integrace | Data dříve uložená z daného zdroje | Nové stahování konkrétní cestou; telefonní a serverová relace mohou selhat odděleně | Obnovte správné připojení a ověřte identitu sledovaného člověka i nově přijatý čas. Chyba odpojení serveru neznamená, že server už zdroj nepoužívá. |

Místní dostupnost nevytváří obecnou offline verzi všech funkcí. Některá zobrazení kombinují lokální a serverové podklady, takže mohou ukazovat starší souhrn vedle nového místního řádku. Konkrétní známé rozdíly vysvětlují [synchronizace](../technika/synchronizace.md) a [statistiky](../uzivatel/statistiky.md).

## Telefon, oprávnění a hodinky

| Situace | Viditelný důsledek a omezení | Kontrola a návrat |
|---|---|---|
| Vypnuté Bluetooth | Přeruší se spojení telefonu a hodinek nebo jiná cesta vyžadující Bluetooth. Aktivní Libre/Dexcom cloudové připojení GlucoBite tím samo nezíská přímou Bluetooth cestu k senzoru. NFC pera je jiná technologie. | Zapněte potřebné spojení a ověřte čas dat na obou stranách. Případný vliv na hlavní aplikaci fyzického senzoru závisí na jejím zapojení. |
| Zakázaná oznámení nebo umlčený kanál | Data se mohou dál ukládat bez očekávaného upozornění. Záznam v historii není důkaz zvuku. | Otevřete systémové povolení i konkrétní kanál a proveďte test. Samostatně ověřte nastavení Nerušit; jeho výjimka neplatí automaticky pro každý druh upozornění. |
| Odebraný přístup Health Connect | Vybrané metriky přestanou přicházet, jiné zdroje mohou dál fungovat. | Zkontrolujte konkrétní oprávnění a původ každé metriky. Po obnově ověřte nové datum, ne pouze přítomnost starší karty. |
| Omezení baterie, ukončení služby nebo vynucené zastavení aplikace | Omezí se sběr a vyhodnocení na pozadí; server může dál přijímat své zdroje a zobrazovat starý heartbeat. | Otevřete Aplikace na pozadí, časy měření/cyklů a poslední chybu. Obnovte potřebná povolení a zkoušku proveďte i po opuštění obrazovky. Watchdog s plánovaným oznámením není zárukou proti každému způsobu zastavení Androidem. |
| Nesprávný čas/pásmo telefonu nebo serveru | Stáří, denní přiřazení, expirace a pořadí mohou být zavádějící. Budoucí čas může některý výstup odmítnout a jiný oříznout na nulové stáří. | Porovnejte skutečný čas, čas měření a pásmo profilu. Neopravujte problém přepsáním historického měření na „teď“. Po úpravě ověřte více výstupů, mají odlišné časové brány. |
| Odpojené hodinky / nefunkční Garmin Connect | Widget může ukazovat uložený přehled; vlastní omezené fronty ještě mohou držet vzorky a aktivity. | Zkontrolujte stáří a spojení, poté skutečný úspěšný přenos. Fronta není nekonečná. Odmítnutý token zařízení vyžaduje jiný postup než dočasná síťová chyba. |
| NFC se nenačte | Nevznikne nový přenos historie pera; ostatní síťové funkce mohou být dostupné. | Zkontrolujte NFC, správné pero, sken a výsledek uložení. Přečtený počet záznamů není automaticky počet nových dávek. Viz [pera](../uzivatel/inzulin-a-pera.md). |

## Výpadek dohledu

Nedostupný web dohledu sám nevypíná telefon ani backend. Správce však nemá čerstvý pohled touto cestou a samostatný hlídač nebo jeho doručovací kanál mohou mít vlastní poruchu. Příznak „hlídač spuštěn“ a vyplněný komunikační kanál nepotvrzují doručení zprávy.

Po obnovení porovnejte čas aktualizace stránky, backendovou verzi, stáří obálek a jednotlivé zdroje. Neznámý stav vyjadřuje mezeru v informaci; není to potvrzené vypnutí ani potvrzené zdraví pacienta. Viz [společné ovládání dohledu](../dohled/ovladani.md) a [systém](../dohled/system.md).

## Ověřit zotavení po skutečných datech

Pro danou poruchu si poznamenejte poslední známé měření, čekající operace a stav před opravou. Po zásahu ověřte nový průchod téže cesty: nové měření s původním časem, nový syntetický zápis a jeho přijetí, nový heartbeat nebo konkrétní report podle problému. Neklikejte opakovaně na zápis zdravotní události jen kvůli opožděné odpovědi; nejprve ověřte, zda událost už vznikla.

Tato matice neobnovuje zmeškané alarmy a neslibuje zpětné doručení každého upozornění. Pravidla stáří, ztišení a opakování popisuje [příručka upozornění](../uzivatel/upozorneni.md). GlucoBite zde není náhradou hlavního alarmového systému senzoru.
