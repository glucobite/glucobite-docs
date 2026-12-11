# Plná testovací brána, noční běh a nasazení

[Provoz](README.md) · [Zdraví serveru](zdravi-serveru.md) · [Reference](../reference/provoz/plna-brana.md) · [Vývoj](../vyvoj/README.md)

Vlastník: vývoj / provoz. Platnost dle [matice vydání](../zmeny/vydani.md), včetně zdrojové změny U7 společného zámku. Zdejší 72 kontroly ověřují rozhodování původních skriptů nad syntetickými výsledky. Nejsou novým spuštěním celé backendové testovací sady ani dokladem nasazení.

## Poslední projektové výsledky

Novější projektové záznamy uvádějí G5 i u dalších nasazení: 1.54.2 (6. 11., **7 748 prošlo / 0 padlo / 9 přeskočeno** podle changelogu) a 1.55.0 (**7 795 prošlo / 10 přeskočeno / 0 padlo** podle BACKLOGu); evidenční řádky samy uvádějí jen „sada zelena“. U backendu 1.55.1 zastavila G5 dne 12. 11. 2026 první pokus z `069fd592f` v 06:27: podle changelogu bylo **7 z 7 805** testů červených. Testy výchozího stavu darování (F9, F9S, RUN9) četly skutečné `DONATION_*` z prostředí serverového kontejneru, kde je od 11. 11. darování zapnuté; brána totiž sadu spouští uvnitř tohoto kontejneru. Oprava byla jen v testech: od commitu `a31ea5159` odstraňuje `backend/tests/conftest.py` všechny `DONATION_*` z prostředí sady a hlídá to [nový test](../reference/backend/testy-f9/g5-izolace-darovani-2026-11-12.md). Otisk zdroje se tím změnil z `71E389C3` na `491D8F7F`. Druhý pokus z `d240ba394` prošel (evidenční řádek nasazení má čas 07:31): **7 797 prošlo / 0 padlo / 10 přeskočeno** podle changelogu; evidenční řádek uvádí „sada zelena“. Níže popsaný případ run6 zůstává datovaný: celá G5 pro revizi `860ed516`, backend **1.54.0 ze 4. listopadu**: **7 624 prošlo / 0 selhalo / 9 přeskočeno**, **741 sekund**. Nový kontejner se spustil, ale pozdější kontrola logu ukončila nasazovací skript **exit 1 kvůli Tracebacku**; G5 tedy byla zelená, celý původní deploy skript úspěšně neskončil. Projekt následně doložil A3b se schématem 0107 (head), A4 s kontrolou zdraví 29 OK a ruční řádek evidence. [Časová osa](../zmeny/vydani.md#run6-nasazeni) zachovává přesné pořadí a omezení. Jde o převzatý projektový výsledek, nikoli nový běh dokumentátora.

Předchozí produkční run5 na `d42c5659` (backend 1.53.0, 1. listopadu) má **7 498 / 0 / 9** za 732 s; dva dřívější pokusy 31. října zastavila G5 **7 497 / 1 / 9** před novou zálohou a buildem. Starší 1.52.0 má **7 431 / 0 / 9**. Celé sady Zkušebny jsou jiné izolované běhy, i při shodných počtech; předpověď, dílčí sada nebo pracovní kopie nenahrazuje G5 konkrétní nasazované revize. [Historie 30. října](../zmeny/vydani.md#run3-prerusene-nasazeni) a [run5](../zmeny/vydani.md#run5-nenasazeno) zůstávají odlišené. Dočasné omezení času kvůli starší fixture skončilo její opravou; nevytváří se nové časové pravidlo.

## Účel a tři vrstvy

Plná brána docker/run-full-gate.sh připraví prostředí, provede sběr všech testů v tests a poté spustí celou sadu. Noční obal scripts/nightly-full-gate.sh zajišťuje opakování, časový limit celku, log a deník selhání. Nasazovací PowerShell bránu volá jako jednu ze svých podmínek a podle výsledku pokračuje nebo končí.

K2 brána je jiný vstupní skript s vybranými testy. Sdílená přípravná knihovna z ní nedělá důkaz plné sady. Stejně tak úspěšný sběr testů nepotvrzuje jejich výsledky a stará zelená potvrzenka nepotvrzuje nový běh.

```mermaid
flowchart TD
  N[Noční obal] --> L[Zámek sdíleného běhu]
  D[Nasazení nebo ruční spuštění] --> G[Plná brána]
  L --> G
  G --> Z{Zámek dostupný?}
  Z -->|Obsazený| X[Konec bez testů]
  Z -->|Získaný nebo nelze použít| C{Použitelná potvrzenka?}
  C -->|Ano a bez vynucení| K[Převzatý zelený výsledek]
  C -->|Ne| P[Příprava prostředí]
  P --> S[Sběr a kontrola počtu]
  S --> T[Celá sada, pokud není jen sběr]
  T --> V[Návratový kód, výpis a potvrzenka]
```

## Co skutečný běh mění

Společná příprava pracuje uvnitř serverového prostředí: může založit testovací DB, doinstalovat vývojové balíčky do aplikačního kontejneru a přepsat jeho dočasnou kopii repozitáře. Kopíruje Git HEAD přes git archive, nikoli neuložené změny. Vzorek souborů porovnává pomocí hashů a kontroluje očekávanou strukturu kopie. Po ověření kopie porovná přímé běhové požadavky a případné nesplněné řádky doplní do její dočasné složky; následná kontrola musí vrátit prázdný seznam. [Podrobný kontrakt](../technika/brana-behovych-zavislosti.md) odlišuje tento krok od systémové instalace vývojových balíků. Starší zelená potvrzenka může skončit před celou přípravou, proto tato kontrola neproběhne při každém volání plné brány.

Před testy se kontrolují pojistky proti odchozí poště a přesměrování uploadů. Proměnné darování `DONATION_*` brána sama neodstraňuje; od 12. 11. 2026 to dělá až `backend/tests/conftest.py` při načtení sady. Spouštěcí prostředí směruje testovací databázovou adresu na testovací DB, nastavuje dočasné úložiště a prázdné poštovní proměnné. Tyto mechanismy nejsou důvodem spouštět bránu v rámci čtenářské kontroly dokumentace: samotná příprava má vedlejší účinky. Zde byla nahrazena výslovným nosičem, který jen zaznamenával pořadí volání.

Zdrojová přípravná knihovna kontroluje konkrétní texty a vzorek souborů. Není obecným důkazem nepřítomnosti všech možných vedlejších účinků budoucích testů. Stav skutečného ověření celého backendu a jeho prostředí patří do evidence daného vydání.

## Přepínače plné brány

Příklady pro správce ve vlastním připraveném serverovém repozitáři:

```text
bash docker/run-full-gate.sh
bash docker/run-full-gate.sh --jen-sber
bash docker/run-full-gate.sh --znovu
```

Bez voleb běží plná větev, pokud ji nezastoupí uložený výsledek. --jen-sber provede přípravu a sběr, ale nepouští těla testů a nepřepisuje potvrzenku. --znovu vynechá použití staré zelené potvrzenky. Neznámý argument končí kódem 2. Obě známé volby lze současně předat; režim stále zůstává jen sběr, takže nejde o vynucený plný test.

## Zámek proti souběhu

Plná brána i noční obal zkoušejí stejné jméno full-gate.lock v GB_LOCK_DIR, ve výchozím stavu v /run/glucobite. Pokud zde soubor nejde založit, použijí dočasný adresář a jméno obsahující UID. Při dostupném flock berou neblokující zámek přes deskriptor 9. Na uvolnění nečekají.

Noční obal zámek drží před spuštěním dítěte. Plná brána ověřuje, zda zděděný deskriptor 9 ukazuje na stejný soubor přes /proc/self/fd/9 a test -ef; pokud ano, znovu jej neotevře. To má zabránit kolizi s vlastním rodičem. Pokud totožnost neplatí, otevře svůj deskriptor a zkusí flock.

Obsazený zámek znamená u plné brány exit 4 a značku @@SADA@@ZAMEK. Noční obal při své vlastní kolizi končí 3 a nemění deník selhání, protože jiný běh už může pracovat. Pokud ale až dítě vrátí 4, obal ho zařadí mezi ostatní chyby a zaznamená selhání obalu s výsledným kódem 2.

Chybějící flock nebo nezapisovatelný zámek vyvolají pouze upozornění a běh pokračuje bez ochrany. Zámek tedy není nepodmíněnou zárukou jediného procesu. Rozdílné GB_LOCK_DIR či fallbacky pro různé UID mohou také znamenat odlišná zamykací místa. Ochrana se vztahuje jen na cesty, které používají shodný dostupný zámek.

Zámek se v plné bráně zkouší ještě před kontrolou zelené potvrzenky. I běh, který by jinak využil potvrzenku, proto při kolizi skončí 4. Doba držení je dána otevřeným deskriptorem; skripty nepoužívají smazání souboru jako vlastní odemknutí.

## Kdy se použije stará potvrzenka

Soubor data/test_gate_status.json může zastoupit nový plný běh, pokud není --znovu a text obsahuje aktuální celý commit HEAD, zelena: true a rezim: plna v očekávaném formátu. Kontrola nemá časovou expiraci a neparsuje JSON: jde o tři samostatná grep hledání. Proto i nekorektní JSON se všemi hledanými fragmenty může projít.

Naopak jinak formátovaný platný JSON nemusí odpovídat doslovným mezerám očekávaným grepem a spustí nové testy. Červená potvrzenka se nepoužije pro přeskočení. Noční obal standardně předává --znovu právě proto, že chce nový výsledek i při stejném commitu.

Převzatý výsledek je doložen pro uložený commit a dřívější běh. Neobsahuje nové ověření aktuálního času, závislostí, nastavení hostu ani pracovních změn mimo HEAD. Formulace „sada právě prošla“ by při této větvi nebyla přesná.

## Sběr, běh a rozhodnutí

Sběr volá pytest nad celým tests s --collect-only. Jeho nenulový kód, nerozpoznaný nebo nižší počet než 100, nebo rozpoznané chyby sběru ukončí bránu 2. Práh 100 zachycuje kolaps sběru; nepotvrzuje, že odpovídá úplnému inventáři testů daného vydání. Čísla se získávají z textového výstupu pytestu.

Plný běh používá limit 300 sekund na jednotlivý test s metodou thread, výpis 15 nejpomalejších testů a krátké chyby. Výstup prochází přes tee do dočasného logu. O zelené rozhoduje výhradně návratový kód pytest procesu, uložený z PIPESTATUS[0].

Počty prošlých, selhaných, chyb a přeskočených se znovu parsují z textu. Když pytest vrátí 0, ale souhrn má nerozpoznaný formát, může vzniknout zelená potvrzenka s nulovými počty. Doložené rozhodnutí a použitelnost doprovodných statistik je proto třeba číst odděleně.

| Výsledek plné brány | Význam | Předání nasazovacímu bloku G5 |
|---|---|---|
| 0 | Zelený běh nebo použitá zelená potvrzenka; také úspěšný samostatný sběr | Pokračuje, pokud šlo o standardní plné volání z deploy |
| 1 | Neúspěšný běh pytest | Konec vzdáleného bloku 91 |
| 4 | Obsazený zámek, nic se nespustilo | Konec 95 a zpráva o zámku |
| Ostatní nenulový | Příprava, sběr nebo jiná chyba; například pytest 2 | Konec 93 |

Plná brána při normálně dokončené testovací fázi vrací skutečný kód pytest. Zjednodušená trojice 0/1/2 v komentáři proto není úplný seznam možných návratů. Samotný deploy G5 volá bez --jen-sber a bez --znovu a odpojuje standardní vstup dítěte, aby dítě nespotřebovalo další část přenášeného skriptu.

## Potvrzenka a log plné brány

Po testovací fázi se skládá JSON s časem, commitem, režimem, verdiktem, návratovým kódem, počty, počtem sesbíraných testů, trváním a seznamem červených položek. Zapisuje se přímo do souboru, pokud je zapisovatelný nebo jej lze založit v zapisovatelném rodiči. Nezapisovatelná cesta se ohlásí, ale sama nemění verdikt sady.

Seznam neúspěšných testů se skládá ručně bez escapování uvozovek a zpětných lomítek. Parametrizovaný název obsahující uvozovky proto může způsobit neplatný JSON. Sada zůstává červená, ale dohled nemusí potvrzenku zpracovat. Kontrola její existence není kontrolou platnosti.

Po zeleném výsledku se dočasný výstupní log maže. Po červeném zůstává, skript se pokusí nastavit práva 600 a vypíše cestu. Dočasný adresář není dlouhodobým archivem. Příprava a sběr mají své chybové větve před zápisem nové potvrzenky, takže v těchto případech může zůstat starší soubor.

## Noční obal: návrat testu versus chyba spuštění

Výchozí časový limit celku je 5 400 sekund. Je-li dostupný timeout, obal přidává po limitu ukončení a po dalších 60 sekundách vynucené zabití. Pokud nástroj chybí, spouští příkaz bez tohoto vnějšího omezení. Samotná časová hranice pytest je jiná vrstva.

Návrat 0 i 1 noční obal považuje za dokončený výsledek testovací brány a vynuluje consecutive v test_gate_failures.json. Pro 1 tedy nejde o zelené testy, ale o očekávaný červený výsledek. Návrat 124 překládá na chybu časového limitu; ostatní nenulové kódy kromě 1 na chybu přípravy/běhu. Tyto případy zvyšují consecutive a obal vrací 2. Chybějící repo nebo skript mohou skončit už vstupní chybou 3.

Deník obsahuje buď failed_at, nebo ok_at, počet consecutive, poslední chybu a jméno skriptu. Důvod se zbaví řídicích znaků a escapují se uvozovky/lomítka. Zápis je přímý, nikoli atomický. Selhání zápisu deníku je pouze zalogováno.

Samostatnou slabinou je přesměrování celého běhu do logu. Pokud log nejde otevřít, dítě se vůbec nespustí, ale shell může vrátit 1. Současná větev jej pak označí jako červenou sadu a vynuluje deník selhání. Izolovaný příklad s chybějícím rodičem logu toto chování doložil. Při takovém výsledku je potřeba číst konkrétní chybu otevření logu a doložit, zda testovací proces skutečně začal.

Po kódu 0 nebo 1 se kontroluje stáří existující potvrzenky. Pokud je vyšší než trvání běhu plus 120 sekund, vznikne varování, že se nepřepsala. Varování však návratový kód nemění a obsah JSON se touto kontrolou neověřuje.

## Provozní nastavení a kontrola výsledku

| Nastavení | Kdo je používá | Význam |
|---|---|---|
| GB_LOCK_DIR, TMPDIR | Brána i noční obal | Místo zámku a fallback |
| GB_REPO | Noční obal | Kořen cílového repozitáře |
| GB_FULL_GATE_LOG | Noční obal | Výstup dítěte a průběžné zprávy |
| GB_FULL_GATE_FAILURES | Noční obal | Deník selhání spuštění |
| GB_FULL_GATE_TIMEOUT | Noční obal | Vnější limit v sekundách, výchozí 5400 |
| GB_FULL_GATE_CMD | Noční obal | Náhradní příkaz pro testovací prostředí; mění skutečně spouštěný proces |

Pro kontrolu výsledku použijte společně aktuální výstup, commit a čas potvrzenky, její platnost, deník selhání a log. Při obsazeném zámku není řešením vyvozovat nový úspěch z dřívějšího souboru. Při chybě přípravy nejprve určete konkrétní neúspěšný krok; takový stav ještě není nález v testované aplikaci.

Přepínač deploy -BezTestu existuje jako samostatná výjimková cesta a vypíše označení přeskočených testů. Jeho použití neprokazuje zelenou sadu. Zde nebyl použit a žádné nasazení neproběhlo.

## Rozsah nového ověření

Kontroly spouštěly původní plný a noční shellový tok a přesnou vloženou shellovou podmínku G5. Výstup pytest, Git HEAD a přípravu infrastruktury nahrazovala syntetická data. Kolize flock byla simulována návratovým kódem; nevzniká tím důkaz skutečného linuxového zamykání nebo dědění deskriptoru mezi procesy. Skutečný timeout byl vyzkoušen jen na krátkém neškodném čekání.

Nebyly spuštěny produkční kontejnery, testovací databáze na serveru, instalace knihoven, plná sada, PowerShell deploy ani cron. Všechny výsledky a pomocné soubory zůstaly v dokumentační složce. Referenční karty uvádějí přesně ty části, které byly popsány; [samostatná aktuální reference nasazení a SSH](../reference/provoz/deploy-ssh.md) nyní doplňuje význam ostatních funkcí, callbacků i řídicích částí. Jejich přezkum není skutečné nasazení.

[Společná příprava bran](../technika/priprava-bran.md) má vlastní kontrolu osmi helperů. Mapování obsazeného zámku G5 na 95 odpovídá dokumentované pracovní změně K-U7-2; není samo dokladem nasazení.

[Celý postup nasazení backendu](nasazeni-backendu.md) vysvětluje úvodní G3 i samostatnou kontrolu po commitu. Červená G5 zastaví nový build/start, ale před ní již mohl proběhnout pull a příprava testovacích souborů; netvrdí tedy nedotčený celý server.
