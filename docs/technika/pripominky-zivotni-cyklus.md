# Jak se plánují připomínky kontroly, tlaku, per a konce senzoru

[Reference 36 definic](../reference/mobile/pripominky-zivotni-cyklus.md) · [Společná fronta](fronta-planovanych-oznameni.md) · [Přesné budíky](presne-budiky.md) · [Historie a klepnutí](historie-a-klepnuti.md) · [Úklid účtu](uklid-uctu.md)

Čtyři malé služby doplňují společnou notifikační infrastrukturu vlastními vstupy a pravidly. Kontrola u lékaře, krevní tlak a konec senzoru vytvářejí budoucí položky ve frontě. Náplň a jehla pera při splnění podmínek volají okamžité `gateway.show`. Společný popis oznámení nemá akční tlačítka. Výměnu senzoru, náplně nebo jehly musí zapsat odpovídající část aplikace.

Popsán je aktuální zdroj ke 24. říjnu 2026: čtyři soubory, celkem 1006 řádků a 36 vlastních definic. Všechny byly přečteny a dostaly samostatnou osmipolovou kartu. Úzký analyzer zpracoval jejich syntaxi bez diagnostiky. Existující společné služby a jejich dosavadní důkazy se znovu nepřičítají. Tento blok nevykonal aplikaci, test, úložiště, SQL, síť, systémové oprávnění, notifikaci ani telefon. Vlastník oblasti: mobilní připomínky a životní cyklus; dokumentovaný stav je aktuální pracovní kód, nikoli nově doložené nasazení.

## Plán, zobrazení a skutečné doručení

| Služba | Zdroj rozhodnutí | Notifikační cesta | Znovuvyvolání |
|---|---|---|---|
| Kontrola u lékaře | Lokální mirror nextAppointmentAt a jazyk | Fronta ID 50/51, 14 a 2 pevné dny před termínem | Startup, profil, wizard termínu, úvodní refresh Přehledu. |
| Krevní tlak | Enabled, poslední místní měření, kotva zapnutí, interval a hodina/minuta | Fronta ID 42, jeden budoucí termín | Nastavení a startup/foreground reconcile. |
| Náplň pera | Aktualizované zbývající U, tracking, práh, snooze a 12h cooldown | Okamžité show, ID 4000+hash modulo 1000 | Po vyřízení místního odečtu, změně pera a při startup/foreground kontrole. |
| Jehla | Tracking, počet vpichů, limit, snooze a 24h cooldown | Okamžité show, ID 5000+hash modulo 1000 | Stejní věcní volající, samostatné startup posouzení. |
| Senzory | Celý seznam neukončených session, začátek a délka | Fronta, až šest slotů se dvěma předstihy | Vědomá změna session a nenulová obnova ze serveru. |

Fronta nejprve uloží záměr a požádá o jednorázový přesný budík. Produkční gateway převede okamžik přes UTC a žádá `exactAllowWhileIdle`; chybu plánování vrátí jako false. Položka může zůstat pro záložní smyčku. Ani true nepotvrzuje skutečně slyšené nebo přečtené oznámení. Rušení produkčního pluginu zase chybu potlačuje a návrat void není nativní doručenka.

Tyto čtyři helpery samy nevyvolávají žádost o oprávnění k notifikacím nebo přesným budíkům. Nevkládají vlastní `enabledPrefKey`, `lateBody` ani `alarmBody`. Nemají společnou kontrolu globálního zapnutí všech oznámení. BP má vlastní přepínač, pero vlastní tracking a zbývající dvě služby vycházejí z termínu či session. Systémová oprávnění, kanál a dosažitelnost záložní smyčky se posuzují ve společné infrastruktuře a okolních volajících. Návrat plánovací metody je sám nepotvrzuje.

<a id="termin-kontroly"></a>

**Technická karta `CALC-APPOINTMENT-REMINDER-ELIGIBILITY`: Časová způsobilost dvou připomínek kontroly.** Čísla a prahy popisují vlastní nastavení softwaru. Nejsou nově ověřenou vhodnou frekvencí vyšetření, doporučením k použití jehly ani zárukou dostupné zásoby.
## Termín kontroly u lékaře

[Samostatný krok termínu v průvodci](pruvodce-termin-kontroly.md) má nyní výklad vlastních 21 definic. Rozlišuje předvyplnění, fallback, optimistické zobrazení a pořadí ukládání; odkaz neobnovuje přezkum celé služby.

`AppointmentReminderService` čte pouze lokální mirror, nepřistupuje sama k serverovému profilu. `UserSettingsService.getNextAppointmentAt` z uloženého epochového času vytváří lokální DateTime. Profil zapisuje mirror před přeplánováním ve větvi spuštěné bez čekání; wizard na zápis i přeplánování čeká a při prázdném mirroru umí zvlášť doplnit serverový termín. Neúspěšný serverový refresh proto není automaticky totožný s chybějícím lokálním termínem.

Služba odečítá `Duration(days:14)` a `Duration(days:2)`, tedy pevné bloky 24 hodin. Přes změnu letního času nemusí jít o stejnou místní hodinu příslušného kalendářního dne. Každý práh zařadí pouze při `fireAt.isAfter(now)`. Rovnost i minulost vedou ke cancel daného ID; null termín ruší oba plány. Cancel může odstranit i právě viditelné oznámení. Nejde o opakování další lékařské kontroly.

Jazyk z nastavení musí být přesně cs, en nebo sk, jinak se použije cs. Například aktuální české texty jsou „Kontrola u lékaře“, „Za 14 dní máte objednanou kontrolu u lékaře.“ a „Za 2 dny máte objednanou kontrolu u lékaře.“ Kanál je `appointment_reminder`, požadovaná důležitost default a vibrace false. Nezadává se vlastní směrovací payload; fronta doplní histId pro dostupný text historie.

Na rozdíl od BP nevolá isQueuedFor. Opakované budoucí přeplánování stejného termínu znovu nahradí položku, vytvoří nové histId záměru a resetuje jeho fired marker. Plugin předaný konstruktoru se používá pro cancel, nikoli pro enqueue. Dva plány se mění sekvenčně bez transakce a bez catch celého těla, takže chyba prvního může druhý ponechat ve starém stavu.

<a id="tlak"></a>

**Technická karta `CALC-BP-REMINDER-ANCHOR-TIME`: Kotva a místní termín připomínky měření tlaku.** Čísla a prahy popisují vlastní nastavení softwaru. Nejsou nově ověřenou vhodnou frekvencí vyšetření, doporučením k použití jehly ani zárukou dostupné zásoby.
## Tlak: pevná kotva a nejbližší budoucí hodina

`BpReminderService.checkAndReschedule` má výchozí enabled=false. Při vypnutí odstraní kotvu zapnutí a zruší ID 42. Při zapnutí založí chybějící kotvu právě jednou. Poslední měření načte předaným loaderem nebo přes `BloodPressureDao.getLatest`: nesmazaný syncStatus, timestamp sestupně, limit 1. Tento dotaz sám nepřidává účetní nebo časové omezení. Chybu loaderu bere jako neznámé měření, nikoli jako nové měření v čase now.

Čistý `nextFireAt` volí kotvu v pořadí poslední měření, čas zapnutí, nynější čas. Sestaví lokální datum kotvy plus počet kalendářních dnů a nastavenou hodinu/minutu. Pokud termín už není přísně v budoucnu, zkusí dnešní budoucí hodinu, jinak zítřejší. Rovnost s now už se přeskočí. Nevaliduje interval ani časové komponenty; jejich přetečení normalizuje DateTime. Výchozí nastavení je 14 dnů a 08:00, obrazovka nabízí 7/14/30 a skutečně ukládá i minutu z time pickeru.

| Příklad zdrojového pravidla | Výsledek vyplývající z větve |
|---|---|
| Kotva neexistuje, služba se opakovaně otevírá | Použije jednou uložený enabledAt, termín se při každém otevření znovu neodsunuje o celý interval. |
| Intervalový termín už minul, dnes je 07:00 a nastaveno 08:30 | Dnešní 08:30. |
| Dnes je přesně 08:30 a intervalový termín už není budoucí | Zítřejší 08:30. |
| DAO měření nelze načíst | Použije kotvu zapnutí; nevytvoří falešné měření. |

Tyto příklady jsou přímým výkladem podmínek, nikoli nově vykonanými testy. Výpočet neurčuje zdravotně vhodnou frekvenci měření.

`bodyFor` vztahuje text k plánovanému fireAt. Bez měření použije „Zatím nemáte žádné měření tlaku.“ Jinak odečte lokální půlnoci a krátí rozdíl `inDays`: `<=0` „dnes“, 1 „včera“, vyšší počet „před N dny“. Tak to platí ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v současném kódu repozitáře (N11, `1d4fc0e26`, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../zmeny/vydani.md)); starší APK 1.41.0+55 píše tytéž věty bez diakritiky („Zatim nemate…“, „vcera“, „pred N dny“). DST může změnit rozdíl sousedních půlnocí na 23/25 hodin; nejde o výpočet kalendářních pořadových čísel. Pozdější skutečné doručení tento předem sestavený text samo nepřepočte. Titulek je ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v současném kódu repozitáře „🩺 Čas změřit tlak“ a popis kanálu má diakritiku stejně jako jeho název; starší APK 1.41.0+55 má titulek „🩺 Cas zmerit tlak“ a popis kanálu bez diakritiky. Plán už zařazený se stejným ID a termínem se kvůli níže popsané idempotenci nepřepíše, takže po aktualizaci může jedno doručení ještě nést starý text.

Je-li v prefs frontě stejné ID a epochový termín, služba se vrátí bez nového enqueue. Tím zachová fired marker, ale nekontroluje shodu textu nebo skutečné nasazení OS budíku. Samostatné reconcile společné fronty má další odpovědnost. Chybu enqueue služba pohltí do logu; dřívější prefs operace, isQueuedFor a cancel nejsou pod stejným catch. Jednotlivé kroky nejsou atomický plánovací zámek.

<a id="pero"></a>

**Technická karta `CALC-PEN-STOCK-REMINDER-GATES`: Prahové,časové a textové podmínky připomínky náplně a jehly.** Čísla a prahy popisují vlastní nastavení softwaru. Nejsou nově ověřenou vhodnou frekvencí vyšetření, doporučením k použití jehly ani zárukou dostupné zásoby.
## Náplň a jehla: okamžité posouzení po věcné změně

Služba pera dostává již aktualizovaný PenConfig. NFC cesta vyhodnocuje připomínky až po vyřízení odečtu a dluhu náplně, ve vlastním try; chyba oznámení tak není důvodem vracet odečet. Ruční zadání a wizard pera mají odpovídající vyvolání. Editace pera pod prahem vyhodnotí nové upozornění, jinak použije reset; jehlu řeší samostatně. Výměnu věcně ukládá UI a cartridge služba, nikoli připomínka.

Náplň upozorní při zapnutém tracking, nenull remaining a remaining<=threshold. Chybějící práh má fallback 50 U. Jehla při needle tracking a count>=max, default limit 4. Obě větve dále odmítnou budoucí snooze a příliš čerstvý poslední notifikační čas: méně než 12 hodin pro náplň a 24 hodin pro jehlu. Rovnost s koncem těchto blokací už dovolí další pokus. Služba neposkytuje vlastní timer na přesné skončení cooldownu; potřebuje dalšího volajícího.

Aktuální náplňový titulek obsahuje jméno pera a „pomalý“ pouze pro type long, jinak „rychlý“. Zbývající U zaokrouhluje `toStringAsFixed(0)`. Je-li průměr jednotlivé dávky kladný, přidá `floor(remaining/avg)` jako přibližný počet dávek. Průměr pochází z místních statistik stejného typu za posledních 30 dnů. Není to počet dnů zásoby ani návrh velikosti dávky. Chyba průměru jen vynechá tuto část textu.

Náplň používá high a vibrace jako výchozí hodnoty NotificationSpec; jehla explicitně default a bez vibrací. Jehla má titulek „🪡 Zvažte výměnu jehly“ a tělo se jménem, počtem vpichů a limitem. Obě show větve vytvoří histId, předají `kind` a `penId`, potom best-effort zapíší historii a nakonec last-notif epoch ms. Historie může chybět i při zapsaném cooldownu, protože `NotificationCenter.record` vlastní chybu či timeout pohltí.

ID je pro náplň `4000+(penId.hashCode%1000).abs()` a pro jehlu totéž s 5000. Nejde o jedinečné mapování všech per. Různá penId mohou mít stejný zbytek a stejné ID. Samotný obecný kontrakt hashCode v místním SDK navíc nepožaduje shodu mezi běhy programu; komentář „stabilní“ proto není důkaz perzistentní přidělené identity. Historické histId je jiný identifikátor než ID tile. Přímá připomínka dávky ID4500 leží také uvnitř pásma 4000–4999; nejde o globálně oddělené jmenné prostory. Konkrétní kolize s4500 tímto blokem nebyla vytvořena. Dřívější nález `FIND-D3-224` a jeho samostatný rozsah ověření zůstávají zachované.

Reset po změně náplně nebo jehly ruší přes společnou frontu i starší naplánované odložení, pak maže příslušné last-notif, snooze a legacy pending-action klíče. Nemění množství, počet vpichů ani historii. Nový marker nezapsané výměny tyto tři výmazy nezahrnují. Startup kontrola samotná při vypnutém tracking jen přeskočí; při nadprahovém stavu maže pouze snooze, nikoli existující tile a cooldown.

<a id="stara-tlacitka"></a>
## Stará tlačítka a následná navigace

Nové notifikace akční tlačítka nemají. Přesný starý actionId `cartridge_changed` nebo `needle_changed` zachytí globální handler podle payload kind. Zavolá `zaznamenatStareTlacitko`, který nejprve ukládá nový `*_nezapsana_vymena_` marker a zkusí okamžité vysvětlení „Výměna náplně/jehly se NEZAPSALA“. Nic na peru neprovede. Při true ze show marker odstraní; při false zůstane pro startup.

| Typ nalezeného klíče při úklidu | Pořadí a důsledek |
|---|---|
| Nový marker nezapsané výměny | Count zvýší hned; neprázdné pero zobrazí info; remove pouze při true. Při failure zůstane k dalšímu pokusu. |
| Starý `*_pending_action_` | Hodnotu přečte a klíč odstraní před show. Jen přesná hodnota changed zobrazí info; snooze a ostatní zahodí. Neúspěšné info tento starý příznak nevrátí. |

Vrácený count tedy není garantovaný počet úspěšně odstraněných příznaků. Nové epochové hodnoty se v tomto úklidu nepoužívají pro TTL. Jméno pera doplní lokální helper, který při duplicitě ID bere poslední shodu v seznamu. Info tile používají pevná ID 7011/7012, aby je běžné low/needle show hned nepřepsalo. Mezi více pery stejného typu ale jedno info ID zůstává sdílené.

`NotificationCenter.tapTargetFor` mapuje kind insulin_low a insulin_needle na příslušný cíl per. `MainScaffold` pro oba otevře `/insulin-pens`; do route neposílá penId ani automaticky nepotvrdí výměnu. Čtená implementace předává čekající tap s desetiminutovým TTL a dostupným textem historie podle [původního samostatného pravidla](historie-a-klepnuti.md#cekajici-klepnuti). Senzor, tlak a kontrola nemají v tomto mapperu vlastní navigační cíl; jejich běžná cesta je dostupný detail historie. Ani klepnutí samo nevytváří zdravotní zápis.

<a id="senzory"></a>

**Technická karta `CALC-SENSOR-REMINDER-SLOTS`: Výběr šesti senzorových slotů a způsobilých budoucích plánů.** Čísla a prahy popisují vlastní nastavení softwaru. Nejsou nově ověřenou vhodnou frekvencí vyšetření, doporučením k použití jehly ani zárukou dostupné zásoby.
## Senzory: úplná sada, řazení a omezené sloty

`rescheduleAll` jako první awaituje `cancelAll`. Ruší přesně šest slotů a prahy [2,1]: dvojice 6102/6101, 6112/6111, …, 6152/6151. Nevolá cancel pro každé číslo širokého komentářového pásma 6100–6999. Nejvyšší dnes skutečně generované ID je 6152. Totéž rušení uzavře případné již zobrazené tile, proto nejde o neškodný periodický refresh.

Z předaného seznamu vybírá `isActive`, což znamená pouze endedAt==null. Pak řadí startedAt vzestupně a při rovnosti id. Připomínky dostane prvních šest. Expirace ani skutečná živost dat se před limitem nefiltruje; dlouho neukončené staré session mohou spotřebovat slot a odsunout novější. Zdroj tuto službu nepropojuje s rozhodováním o živém CGM zdroji.

Délku omezí společný clamp na 1–30 dnů, fallback 14. Konec převezme ze stejného evaluate jako karta: startedAt plus pevný Duration délky. Pro každý předstih přeskočí before>=days a termín, který už není přísně budoucí. Session délky jednoho dne proto nezíská ani jeden z dnešních předstihů; u dvoudenní se přeskočí práh 2. Předstihy se odečítají jako pevné 24h bloky. Změny časového pásma a DST se proto nedají popsat pouhým posunem kalendářního data.

ID `6100+10*slot+before` závisí na pořadí, nikoli na hash session. Přidání starší session může ostatní sloty posunout; předchozí celá sada se právě proto ruší. Ve více-senzorové variantě titulek obsahuje štítek typu, při jediné session zůstává obecné „Senzoru zbývá…“. Tělo má přesné datum a hodinu konce, text vybavení náhradním senzorem a payload kind=sensor_expiry,session_id. Format helper neprovádí vlastní toLocal/toUtc a není lokalizovaný.

Volající po změně session načte celý `getActive()` seznam. SyncService po nenulovém `pullIfEmpty` rovněž obnoví všechny aktivní. Kompatibilní `reschedule(session)` pouze předá jeden prvek nebo prázdný seznam; použití pro jeden senzor ze dvou by ostatní připomínky zrušilo. Celé rušení a nové enqueue nejsou transakce. Chyba může ponechat jen část nové sady a souběžné volání se může prokládat.

## Účet, souběh a platnost

Helpery nemají vlastní userId/generation guard. Stav je v lokálním nastavení nebo předaných snapshotových objektech. Úklid přepnutí účtu zvlášť odvozuje notifikační ID per, ruší 42/50/51 a senzorovou sadu. Samotné per-pen klíče nebo plán bez vlastníka nejsou důkaz účtové izolace. Podrobná evidence úklidu zůstává [v jeho vlastní kapitole](uklid-uctu.md).

Časové kontroly pera nejsou společný atomický nárok: dvě async vyhodnocení mohou načíst stejný last-notif před jeho zápisem. BP guard ověřuje jen cache fronty a senzorové cancel/enqueue není společně zamčené. Proudy nebo controllery tyto čtyři služby nevlastní; jejich životní cyklus určuje caller a sdílená infrastruktura.

Git dokládá zavedení připomínky termínu 10. července 2026. Změna 25. srpna přidala souběžné senzorové sloty; 30. srpna pouze rozšířila vysvětlující komentář živosti. Změna 26. září přidala BP kotvu a nové časové funkce, odstranila akční tlačítka pera a upravila kompatibilní příznaky. Dne 11. října se změnilo vykání info textu a 18. října název BP kanálu. Tyto konkrétní závěry vycházejí z diffů; datum commitu se neprohlašuje za datum nasazení. Současnou platnost doplňuje [matice vydání](../zmeny/vydani.md).

Nový blok je source-only. Starší vykonané kontroly fronty, scheduleru a centra se zachovávají v původních dokumentech, nepřehrály se a do nových počtů se nepřičítají. Čtyři technické identity níže vymezují vlastní časové a stavové podmínky. Jejich registrace nepřebírá staré testy jiných komponent jako své nové případy.


Primární kontrakt [Dart Duration](https://api.dart.dev/dart-core/Duration-class.html) vysvětluje pevnou délku dne a krácení inDays směrem k nule. [Obecný kontrakt hashCode](https://api.dart.dev/dart-core/Object/hashCode.html) připouští kolize a nevyžaduje shodu mezi spuštěními. To není tvrzení o konkrétní nezkoušené změně String hash mezi dvěma instalacemi.
