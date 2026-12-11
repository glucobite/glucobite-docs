# Denní připomínka dávky: plán, obsah a rozhodnutí o zrušení

[Uživatelský postup](../uzivatel/denni-pripominka-davky.md) · [Reference 21 definic](../reference/mobile/denni-pripominka-plan.md) · [Doručení smyčkou](cgm-pripominky-a-kontroly.md) · [Společný plánovač](presne-budiky.md) · [Historie a klepnutí](historie-a-klepnuti.md) · [Platnost](../zmeny/vydani.md)

Denní připomínka vychází z uloženého plánu člověka. Neodvozuje dávku z CGM ani IOB. Počet jednotek v jejím textu je uložené nastavení, nikoli právě vypočtené doporučení. Služba InsulinDoseReminderService připravuje místní termíny, sestavuje text, udržuje budíky a propojuje jejich zrušení s uloženými dávkami. Smyčka na pozadí je samostatná záložní doručovací cesta.

Tato kapitola dokončuje 21 z 50 definic služby: čisté plánování, text, snapshot zrušení, jeho validaci a rozpoznání dávky. Dalších 29 stavových definic a explicitní recordtyp vysvětluje [navazující kapitola](denni-pripominka-stav.md), která rozlišuje 45 nových stavových scénářů od zdrojově prověřených nativních cest. Nových 64 případů vykonalo přesně vybraná původní těla s RAM preferencemi a nosičem specifikace; časové konstrukce jsou skutečný Dart DateTime v místním pásmu Praha.

<a id="plan"></a>
## Jak vznikají termíny

**Výpočtová identita:** `CALC-DOSE-REMINDER-LOCAL-PLAN` — Kalendářní termíny, odložení a vícečetná série.

NextFireAt vrací první položku nextFireAts s count = 1. NextFireAts při count<=0 nebo chybějícím/false enabled vrací prázdný seznam. Z předvoleb čte hodinu/minutu s výchozí 8:00. Nečte vzdálený server ani sám nic neplánuje do Androidu.

Pokud snoozeUntilMs leží přísně v budoucnosti proti now, přidá se jako první. Následně se určí začátek pravidelných denních časů:

| Podmínka | Začátek pravidelné části |
|---|---|
| Now je přísně před dnešním časem, dnešek není označený lastFired a nemá platné zrušení | Dnes |
| Přesná rovnost času, pozdější now, již označený nebo zrušený dnešek | Zítra |

Další body vytváří místní `DateTime(rok,měsíc,den+offset,hodina,minuta)`, až seznam dosáhne count. Nepřičítá opakovaně 24 hodin. V testovaném pásmu Praha proto 8:00 zůstalo 8:00 i při jarním 23 hodinovém a podzimním 25 hodinovém rozdílu mezi dvěma termíny. Ověření se týká této hodiny a tohoto pásma; neřeší všechna pásma nebo politiku neexistujícího a opakovaného času 02:30.

Helper syrové hour/minute neomezuje; neplatné hodnoty přenechá normalizaci DateTime. Uživatelský výběr času je samostatná validnější vstupní cesta. DayKey zapisuje kalendářní pole jako 2026-1-2, bez úvodních nul. Sám nepřevádí UTC na místní čas.

### Odložení nezaručuje seřazenou vícečetnou sérii

Následující skutečně vykonané příklady mají now 23.10.2026 v 07:00, plán 08:00 a count = 3:

| Odložení | Výsledný seznam |
|---|---|
| Žádné | Dnes 08:00, zítra 08:00, pozítří 08:00 |
| Dnes 09:00 | Dnes 09:00, dnes 08:00, zítra 08:00 |
| Dnes 08:00, count = 2 | Dnes 08:00, dnes 08:00 |
| Zítra 10:00 | Zítra 10:00, dnes 08:00, zítra 08:00 |

Příčina je pořadí „přidej snooze, potom pravidelné termíny“ bez řazení, filtrování vůči prvnímu bodu nebo deduplikace. Čtené ensureAlarmArmed přiřazuje prvnímu bodu primární ID 4500 a ostatním následná ID. To je nesrovnalost plánovacího seznamu; tyto testy neprokazují skutečné doručení dřívějšího či duplicitního upozornění Androidem. Záložní smyčka naopak při uloženém odložení upřednostní jeho termín, jak uvádí [její samostatný výklad](cgm-pripominky-a-kontroly.md).

Běžné arming okno má sedm výskytů:4500 a 7001–7006. FollowUpNotifId vrací 7000+index bez vlastní kontroly rozsahu. Výslovný úklid vsechnaIdSerie vrací ještě rezervní 7007, tedy osm pevnýchID. Seznam pevnýchID ani místní marker nejsou potvrzením nativního zrušení či doručení.

<a id="obsah"></a>
## Obsah připomínky a porovnávací text

**Výpočtová identita:** `CALC-DOSE-REMINDER-CONTENT` — Text uloženého plánu a porovnávací řetězec obsahu.

BuildSpec čte počet U(default 10), typ(defaultlong) a uložený jazyk(defaultcs). Vrací NotificationSpec s kanálem insulin_dose_reminder a dodaným nullable payloadem. Samo nepřidává kind; to dělá konkrétní plánovací/doručovací volající. Specifikace nemá akční tlačítka. [Směrování klepnutí](historie-a-klepnuti.md#cile-a-start) vede do aplikace.

TextPripominky podporuje cs/en/sk. Jen přesné long použije označení pomalého inzulinu; ostatní typy použijí rychlý. Neznámý jazyk vede k češtině. Český příklad pro 7,5 U má titulek „Připomínka:7,5 U pomalého inzulinu“. Tělo vyzývá rozlišit již podanou dávku a její zápis; neobsahuje nově ověřený stav deníku. Text je připravený dopředu, takže nesmí být čten jako doklad nepodání.

FormatUnits zobrazuje celá čísla bez desetiny a jinak používá dvě desetinná místa s odstraněním koncových nul a desetinnou čárkou. Anglický text čárku zamění za tečku. Jde o formátování, nikoli úpravu uložené dávky nebo krok pera. Helper nevaliduje kladnost ani konečnost:64 případů doložilo také NaN/Infinity a syrovou hodnotu 0,001 U, která vede na text `0,` kvůli ponechanému oddělovači. Uživatelský posuvník této připomínky nabízí pouze celé 1–60 U; tyto mezní syrové vstupy nejsou prohlášením běžného UI průchodu.

ContentFingerprint je řetězec spojený svislými čarami: specVersion, jednotky, typ, pero, režim Po aplikaci, aktivní ID účtu a jazyk. Nejde o kryptografický hash ani přístupový údaj. Zachovává mezery a neescapuje oddělovače. Hodina/minuta v něm nejsou; plánovač porovnává také vypočtené termíny. Změna obsahu a změna času proto nejsou totožná kontrola.

Na obrazovce zůstává volba „Uložit do DB“ a vysvětlení o tlačítku, které prý rovnou zapisuje dávku. Tyto texty neodpovídají současné specifikaci a obsluze klepnutí: žádné takové nové akční tlačítko připomínka nevytváří. Platný návod popisuje otevření zápisu/NFC a následné vlastní uložení, jak dokládá současný kód.

<a id="zruseni"></a>
## Kdy záznam dávky smí zrušit dnešní připomínku

**Výpočtová identita:** `CALC-DOSE-REMINDER-CANCEL-PREDICATE` — Čisté pravidlo zrušení dnešní připomínky dávkou.

RusiDnesniPripominku je čisté rozhodnutí nad preferencemi a dodaným časem. Nevkládá dávku, nepřepisuje snapshot a nevolá cancel. V pořadí kontrol vyžaduje:

1. Zapnutou připomínku a přesnou shodu typu dávky s plánem.
2. Pro rapid nastavené pero; bez pera se rychlá připomínka neruší. Je-li pero nastavené u kteréhokoli typu, trimované ID dávky s ním musí souhlasit. Ruční dávka bez pera takovou připomínku nezruší.
3. Now přísně před dnešním plánovaným časem a dosud neoznačený lastFiredDate pro dnešek.
4. Cas dávky převedený na místní čas ve stejném kalendářním dni jako připomínka.
5. Čas dávky v uzavřeném okně `[čas připomínky−3h, čas připomínky]`.

Pro plán 08:00 a now 07:00 dávka 05:00 projde,04:59:59,999 neprojde. Samotný čas dávky 08:00 ještě patří do okna; jakmile však now dosáhne 08:00, zrušení už neprojde. U plánu 01:00 se dávka předchozího dne 23:00 odmítne navzdory dvouhodinovému odstupu, protože nesouhlasí kalendářní den.

Rozhodnutí neobsahuje velikost dávky, stav CGM, IOB, účet ani příznak prostřiku. Také nevyžaduje cas<=now; budoucí čas 07:30 při now 07:00 může uvnitř okna projít. Jde o přesnou mez tohoto helperu, nikoli o potvrzení, že stejný vstup přijme každá cesta zápisu dávky. Tříhodinové okno a rozlišení rapid jsou projektová pravidla; programový test nepotvrzuje jejich klinickou vhodnost pro konkrétního člověka.

<a id="snapshot"></a>
## Snapshot zrušení, jeho platnost a identita dávky

**Výpočtová identita:** `CALC-DOSE-REMINDER-CANCEL-SNAPSHOT` — Platnost snapshotu a shoda dávky při opravě.

ZruseniPripominky nese den, čas dávky, U, plánovanou hodinu/minutu, typ a nullable idDavky. Nenese pero, vlastníka účtu ani doručenku zrušení OS budíku. DoJson vrací JSON s epochovými ms; pásmo jako jméno se neukládá. ZJson vyžaduje povinná pole a číselné hodnoty převádí toInt/toDouble. Chyba povinného typu může vyhodit; jiné než textové nepovinné id se použije jako starší null identita.

DnesniZruseni obaluje načtení a dekódování snapshotu do catch na null. Potom ověří den, hodinu, minutu a typ proti současnému plánu. Čtení těchto pozdějších preferencí už není v témže catch. Hodnotu neodstraňuje a nekontroluje zapnutí, nové pero nebo nové U. Změna pera či jednotek proto sama již platný snapshot nezneplatní. DnesniZrusena jen převádí výsledek na boolean.

Při opravě/smazání dávky používá navazující stavová cesta jeDavkaZruseni:

| Dostupná identita | Přesná shoda |
|---|---|
| Obě idDavky nenull | Pouze rovnostID; odlišný čas/U výsledek nemění |
| Alespoň jedna identita null | Absolutní rozdíl času<1000 ms a rozdílU<0,005 |

Přesně 1 sekunda a přesně 0,005 U jsou odmítnuté. Toto není obecná deduplikace záznamů dávek. Následné [přenesení zrušení nebo obnovení plánu](denni-pripominka-stav.md#zmena-davky) provádí samostatná stavová cesta; čistá shoda zde sama žádnou akci neprovede.

Řádek přehledu používá dnesniZruseni a textZruseni. Podle přečteného widgetu načítá při svém vzniku a změnovém signálu; při aktualizaci widgetu s odstupem přes 30 s zkouší další načtení. Samotná změna hodin není samostatný timer tohoto řádku. Po půlnoci build snapshot předchozího dne skryje. Flutter zobrazení nebylo při tvorbě dokumentace vykonané.

PatriAktivnimuUctu je další čistý guard: enabled a rovnost nynějšího ID s dříve zachyceným ID. Obě null při zapnutí také vyhoví. Nemá vlastní reload nebo autentizaci, takže samostatný true výsledek nepotvrzuje aktuální relaci ani bezchybný souběh přepnutí účtu.

## Ověření a pokračování

64/64 nových případů původních 21 definic pokrylo plán, snooze včetně nespořádaných a duplicitních časů, konkrétní jarní/podzimní místní 8:00, texty, formátování, porovnávací řetězec, snapshot, hranice tříhodinového okna, pero/typ, budoucí čas dávky, identitu a guard účtu. Vnořený dayAt se vykonal uvnitř původního rodiče, nebyl vložen podruhé. Časové API nebylo nahrazené a síť se nepoužila.

[Stavový přezkum](denni-pripominka-stav.md) doplňuje všech zbývajících 29 definic a smlouvu DavkaProPripominku, s 45 novými izolovanými scénáři vybraných těl. Vybrané dřívější kontroly CGM používaly některé jejich funkce jako výslovné náhrady; tyto náhrady se nevydávají za vykonaná těla této služby. Neproběhlo nativní naplánování, alarm, telefon, skutečná dávka, změna účtu ani klinické převzetí. [Uživatelský návod](../uzivatel/denni-pripominka-davky.md) uvádí samostatně platný postup a omezení současné obrazovky.
