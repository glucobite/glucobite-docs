# Health Connect: synchronizace na popředí

Tato služba řídí **pokusy o přenos**, nikoli udělování oprávnění, skutečné měření nebo doručení každého bodu do databáze. Úplných 545 řádků obsahuje 23 individuálně popsaných definic. [Referenční karta](../reference/mobile/health-connect-popredi.md) rozlišuje každou metodu, enum, getter i oba callbacky. Čtecí část má samostatný popis v [Health Connect službě](health-connect-sluzba.md); pravidla výběru vzorků v [mobilní deduplikaci](health-connect-deduplikace.md).

## Skutečné spuštění a životní cyklus

`injection.dart:581–589` registruje singleton s `fetchDay: healthConnectService.fetchDayData`. Denní a bodový uploader jsou lambda funkce nad stejnou čtecí službou a `apiClient.dio`. Tři typedefy vyjadřují nullable denní model a dva bool výsledky; samy se nevykonávají ani nevydávají serverové potvrzenky jednotlivých bodů.

DashboardPage volá `onForeground` při studeném `initState` a při `resumed`. Při `paused` a při likvidaci obrazovky volá `onBackground`. Ostatní lifecycle hodnoty tato větev neobsluhuje. První pokus se spouští ihned bez čekání; `_timer ??=` dovolí jediný periodický timer dané instance. Opakované `onForeground` vždy zkusí další okamžitý pokus, ale nepřidá timer. Periodický callback ignoruje Timer argument i výsledek synchronizace.

`onBackground` timer zruší a nastaví jeho odkaz na null. **Neruší již spuštěnou Future**: čtení, POST či historická smyčka mohou doběhnout i po odchodu obrazovky na pozadí. `isPolling` znamená pouze nenull odkaz na timer; false není důkazem dokončené synchronizace. `dispose` je jen delegace na `onBackground`, nezakazuje další použití instance. Produkční DashboardPage volá přímo `onBackground`; samostatná getIt dispose callback registrace v uvedené injekci není.

Služba sama nezjišťuje platformu nebo skutečný foreground stav. Ochrany čtecí služby jsou další vrstvou a jejich chybové a fallback chování je popsáno samostatně. Dostupnost a chyby nativního čtení závisejí na samostatné čtecí službě; tato řídicí vrstva sama nepotvrzuje platformové oprávnění ani bezchybnost telefonu.

## Nastavení a čtyři uložené klíče

| Parametr | Default | Skutečný účel |
| --- | --- | --- |
| `todayInterval` | 20 minut | Brzda podle posledního true denního uploadu dneška a následného pokusu o zápis razítka. |
| `pollInterval` | 10 minut | Perioda dalšího pokusu; ne každého HC čtení nebo HTTP requestu. |
| `backfillInterval` | 6 hodin | Brzda od začátku posledního historického pokusu včetně jeho případného selhání. |
| `maxBackfillDays` | 7 | Defaultní počet uzavřených kalendářních dnů nejstaršího okna. |
| `hrBatchSize` | 2000 bodů | Dělení každé předané HR řady; serverový strop je samostatný kontrakt. |
| `prazdnyDenPokusu` | 3 pokusy | Společný práh počtu prázdných a částečně neúspěšných čtení jednoho dne. |

Pouze kladnost `hrBatchSize` hlídá assert konstruktoru. Není zde vynucení maximální dávky 2000 ani validace ostatních intervalů a okna. Produkční registrace používá defaulty. Neplatnou vlastní konfiguraci nelze vydávat za bezpečnou variantu služby; vypnutý assert ani soukromá smyčka ji neopraví.

| Konstanta | Statické jméno klíče | Obsah a zápis |
| --- | --- | --- |
| `hcForegroundLastSyncAt` | `hc_fg_last_sync_at` | Epoch ms ze začátku `_run`, zapisované po true uploadu dneška. |
| `hcLastBackfillAt` | `hc_last_backfill_at` | Epoch ms zapisované před čtením historie. |
| `hcBackfilledThroughDay` | `hc_backfilled_through_day` | Text posledního dne, přes který směl marker postoupit; příští průchod začíná týmž dnem včetně. |
| `hcEmptyDayAttempts` | `hc_backfill_empty_day_attempts` | JSON mapa textový den → int; dnes zahrnuje prázdná i částečně neúspěšná čtení. |

Jde o názvy z kódu; skutečné preference nebyly čteny. Po třech neúplných pokusech může marker den přejít; nejde o záruku úplného měření. Všechny čtyři klíče jsou v osobním úklidu `AccountSwitchCleanup` a jeho removal smyčce. Foreground služba sama nemá owner/epoch kontrolu mezi await kroky, transakci nebo přerušení staré Future. Vymazání klíčů tedy není samo o sobě důkazem, že dříve rozběhnutý pokus už nemůže zapisovat. Tento podmíněný závěr nepopisuje pozorovaný incident mezi účty.

## Dnešek je brána pro celou práci

`maybeSync` nejdříve zkontroluje a nastaví `_running`; kontrola nastane před prvním await. Druhý pokus stejné instance vrátí `alreadyRunning`, a to i s `force:true`. Jiné instance, jiné isolaty nebo přímý uploader jiné obrazovky tímto příznakem nejsou zamčeny. Vnější catch převádí zachycené chyby na `noData`; finally `_running` uvolní. Žádný vlastní timeout nebo cancellation token zde není.

`_run` získá SharedPreferences a zachytí jeden `now=_clock()`. Pokud dnešní brzda není splatná, vrátí se bez HC čtení a **bez samostatného pokusu o splatnou historii**. Při splatnosti zavolá fetch dnešní lokální půlnoci. Null model znamená `noData`; v současném kódu repozitáře také nenull model bez jediného údaje ([prázdný dnešek](#prazdny-dnesek)). False denního uploaderu znamená `uploadFailed`. Ve všech těchto případech se dnešní razítko neposouvá a historie nezačne.

Ve vydaném APK 1.41.0+55 se nenull dnešní model posílá i se všemi měřeními null, s prázdnou timeline nebo s připojenými selhanými skupinami; predicate `hcDayHasAnyMeasurement` se tam používá až v historii. Od commitu `1d4fc0e26`, tedy poprvé ve vydaném APK 1.42.0+56, i ve vydaném APK 1.44.0+58, ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v současném kódu repozitáře, se dnešek posílá jen s aspoň jedním údajem; částečně selhaný dnešek s údajem odejde dál. Produkční dnešní fetch může při svých fallback větvích vrátit cache; foreground služba nerozlišuje původ ani neověřuje `data.date` proti požadovanému dni. JSON cache neobnoví HR timeline a readFailed vrátí s výchozí prázdnou sadou; nejde o potvrzení úplného nového čtení. Nenull dnešní model tedy neprokazuje nové kompletní HC čtení.

Po true denního uploadu se uloží `hcForegroundLastSyncAt` z původního snímku now, nikoli z času dokončení přenosu. Bool výsledku preference zápisu se nepoužije. Následuje HR a historie. Chyba až v těchto pozdějších krocích může vést k `noData`, přestože denní POST předtím uspěl. HTTP adaptér vrací true po dokončeném Dio post, ne po rozboru `saved/skipped` jednotlivých bodů. Chyba přenosu může nastat i po serverovém commitu; ze samotného false nelze dokázat nulový zápis.

| Výsledek `maybeSync` | Co z něj lze vyčíst |
| --- | --- |
| `alreadyRunning` | Stejná instance už držela běžící pokus. |
| `throttled` | Dnešní brzda ještě nepustila práci; historie se nezkusila. |
| `noData` | Null fetch, nedostupné preferences, zachycená chyba nebo v současném kódu repozitáře dnešek bez jediného údaje; nezaručuje absenci dřívějšího uploadu v témže pokusu. |
| `uploadFailed` | Dnešní denní uploader výslovně vrátil false. |
| `synced` | Dnešní uploader vrátil true a řídicí tok normálně doběhl; HR nebo historie nemusely uspět celé. |

<a id="prazdny-dnesek"></a>
### Dnešek bez jediného údaje (N19)

Současný kód repozitáře (commit `1d4fc0e2`, [nevydáno](../zmeny/vydani.md#run5-nenasazeno)) před dnešním uploadem volá `hcDayHasAnyMeasurement`. Typický případ je telefon bez oprávnění Health Connectu: každá čtená skupina selže a model má samá null. Takový dnešek se neodešle, `_run` vrátí `noData` a nezapíše `hcForegroundLastSyncAt`. Nula kroků je údaj a den s ní odejde; chybějící hodnota se nikdy neposílá jako nula.

Neposunutá brzda znamená, že se dnešek čte znovu při každém návratu do popředí a při každém tiku časovače (10 min), dokud nepřinese údaj. Doplňování historie začíná až po úspěšném dnešku, takže se v tu dobu nezkusí ani doplnění starších dnů, například pozdě zapsaného spánku včerejška. Dřív server dostával prázdný řádek a report pak u účtu bez povoleného Health Connectu nabízel „1 den s daty“; [serverová část N19](health-connect-ingest-cas.md#prazdny-den) prázdný požadavek také neukládá.

Za údaj se počítá i neprázdná řada tepu. Denní souhrn ji nenese, takže den jen s řadou tepu odešle souhrn se samými null a server s N19 odpoví `empty`; řada tepu jde zvlášť. Přímé odeslání z obrazovky Garmin/Zdraví má stejnou kontrolu v [`syncDailyToServer`](../reference/mobile/health-connect-sluzba.md#symbol-418996acd7eb7772). Vydané APK 1.41.0+55 kontrolu nemá: prázdný dnešek odešle, po úspěchu zapíše razítko a pokračuje řadou tepu a historií.

## Sériové HR dávky

`_uploadHrPaged` vrací true pro prázdnou řadu bez HTTP. Neprázdnou řadu rozdělí na sousední `sublist` po nejvýše nastavené velikosti a každou awaituje před další. Při první false nebo výjimce uploaderu vrátí false a zbytek nepřenese. Po true všech dávek vrátí true. Netřídí body, neodstraňuje duplicity, nevaliduje tep a neukládá samostatný HR kurzor.

`_run` i `_doplnDny` false HR ignorují. Souhrnový marker se kvůli takovému neúspěchu nezadržuje. Při dalším pokusu o stejný den se posílá celá řada znovu, včetně dříve úspěšných dávek; u staršího dne, přes který marker postoupil, další automatický pokus nemusí nastat. Podřízený server má vlastní dedup a `ON CONFLICT DO NOTHING`, ale tento klient nezpracovává počty uložených a přeskočených bodů. Navíc try/catch obaluje jen volání uploaderu: `sublist` je mimo něj, takže neplatná konfigurace nebo vnější změna seznamu během await může vyhodit až do `maybeSync`.

Default 2000 odpovídá `HRBatchCreate.points` s `max_length=2000`. To je aplikační vstupní hranice, nikoli klinický práh. HR uploader pro payload `date` používá vlastní dnešní `DateTime.now`, i když dostal historické body. Bodové `timestamp` se serializují do UTC a backend podle těchto timestamp ukládá; jeho `save_hr_batch` pole payload date ke dni uložení nepoužívá. Mobilní přesná deduplikace, stránkování a serverový algoritmus jsou tři různé kroky.

## Historické okno a postup markeru

Po splatnosti `_maybeBackfill` zapíše `hcLastBackfillAt` ještě před zjištěním, zda se některý den podaří načíst. `force` obchází obě intervalové brzdy, ale nemaže počítadla, marker ani instanční `_running`. Ve skutečných produkčních callerech nebylo nalezeno přímé `force:true`.

Defaultní okno vede od lokální půlnoci sedm dní zpět po včerejšek včetně. Včerejšek vzniká normalizací dnešní půlnoci minus 12 hodin; nejstarší den obdobně z minus sedm × 24 hodin plus 12 hodin. Další den je normalizace dosavadního dne plus 36 hodin. Tato kombinace obchází běžný 23/25hodinový den. `_dayOf` rekonstruuje lokální datum z číselných složek bez převodu UTC vstupu do místní zóny; nejde o serverové pásmo uživatelského profilu.

Chybějící či neparsovatelný marker spustí nejstarší den. Starší marker se posune na hranici okna; novější marker se vezme včetně. Budoucí marker se na včerejšek shora neomezuje a může znamenat prázdnou smyčku. Návrat přes poslední marker dovoluje aktualizovat již odeslaný den. Serverové COALESCE zachová staré pole při novém null; nové nenull pole je může přepsat, nulové není null. Idempotentní identita řádku proto není důkaz neměnného obsahu nebo správnější novější hodnoty.

| Čtení historického dne | Upload a další dny | Počet a marker |
| --- | --- | --- |
| `data == null` | Smyčka ihned končí. | Počet pro tento den se nezvýší. |
| Nenull model bez jediného uznaného údaje | Denní ani HR upload se nevolá; pozdější dny pokračují. | Společný počet neúplných čtení +1; do třetího pokusu marker drží. |
| Alespoň jeden údaj, některá `hcReadFailures` | Pošle se denní souhrn, při true se zkusí HR; pozdější dny pokračují. | Stejný společný počet +1 a stejný práh jako u prázdného dne. |
| Alespoň jeden údaj, prázdná failure sada | Při true denního uploadu se zkusí HR a pokračuje se. | Počet pro den se odstraní; marker může postoupit, není-li držen starším dnem. |
| Denní uploader vrátí false | Smyčka ihned končí před HR a před změnou počtu daného dne. | Nezvyšuje neúplný counter; dřívější změny mapy se v finally zkusí uložit. |

Za údaj se považuje libovolná nenull hodnota devíti uvedených metrik nebo neprázdná HR timeline. **Nula kroků je údaj.** Pouhé `dataSources`, datum nebo Garmin-only `bodyBatteryHigh/bodyBatteryLow/avgStress` nejsou pro tento predicate údajem. Nejde o shodný predicate jako užší modelový getter `hasAnyData`.

`markerHeld` po prvním dosud nevyčerpaném neúplném dni zůstává true do konce běhu. Novější úplné dny se odešlou a jejich počty se odstraní, ale marker se přes ně nezapíše. Ve třetím či dalším neúplném pokusu smí marker přes den přejít jen tehdy, pokud jej ještě nedržel dřívější den. Prázdná a částečně selhaná čtení sdílejí tentýž počet, takže například dvě prázdná a jedno částečné dávají tři. Null celého modelu a false denního uploadu se do této trojice nepočítají.

Tři pokusy jsou vlastní pravidlo postupu aplikace, nikoli důkaz skutečné absence měření. Při prvním pokusu v t0 a běžné šestihodinové kadenci může třetí nastat v t0+12h. Force může tuto dobu zkrátit a neotevření aplikace či jiné brzdy prodloužit. Pozdější data po opuštění starého dne nemusí automaticky přijít; příliš staré dny také vypadnou ze sedmidenního okna.

## Počítadla, chyby a omezení důkazu

Loader přijme jen JSON Map se String klíči a int hodnotami a zahodí klíče lexikálně menší než `_isoDay(earliest)`. Není to validace datumu: budoucí či jinak zapsané klíče, záporné počty a velké počty loader dalšími pravidly nevylučuje. Nesprávný kořen či chyba vrátí prázdnou nebo dosud nasbíranou mapu. Tím se mohou dříve započtené pokusy ztratit.

`_ulozPrazdnePokusy` běží z finally, takže se pokusí uložit i změny před null/false nebo výjimkou. Prázdnou mapu odstraní, jinou JSON zapíše. Zachytí chyby a ignoruje bool výsledky. Zápis markeru a mapy není transakce; návrat void nepotvrzuje, že oba údaje souhlasí na disku. `_maybeBackfill` ani `_doplnDny` nemají celý catch navzdory svým komentářům. Výjimku zachytí až veřejný `maybeSync`.

Selhané skupiny jsou polem `HealthConnectData.readFailed`; sdílený `HcReadGroup` je deklarovaný v modelovém souboru a foreground modul jej re-exportuje. `hcWithReadFailures` deleguje `withReadFailed` a vždy vrací nový model, i při prázdné sadě. Nová sada nahradí předchozí; původní model se nemění. `hcReadFailures` přímo vrací pole předaného modelu. Přímý konstruktor sadu neobaluje, zatímco kopírovací helper používá const prázdno nebo Set.unmodifiable. JSON/cache sadu neuchová a prázdný výsledek sám neprokazuje kompletní čtení. Rozhodnutí markeru se opírá o skutečně vrácený model, nikoli o jeho dřívější identitu.

Tato synchronizační služba je přezkoumaná podle zdroje. Ručně odvozené příklady níže nebyly vykonány. Samostatných [37 izolovaných případů deduplikace](health-connect-overeni-dedup.md) ověřuje čistý pomocník; nevykonává zdejší plánování, preference, telefon, účet ani síťové požadavky.

<a id="calc-hc-foreground-progress"></a>
## Kadence a postup historického HC přenosu — karta pravidla

**CALC-HC-FOREGROUND-PROGRESS.** Vstupem jsou místní dny, nastavené intervaly, poslední časová razítka, denní model s metrikami a selhanými skupinami a bool výsledky obou přenosů. Výstupem je stav pokusu a případný postup markeru, podle přesných tabulek této kapitoly. Výchozí 20min/10min/6h/7dní/3pokusy jsou projektové podmínky. Ruční příklady jsou odvozené ze zdroje, celá služba při tomto ověření neběžela.
