# Garmin: starší tokenová obrazovka a čtyři sloty

[Reference všech 35 jednotek](../reference/mobile/garmin-token-ui-a-sloty.md) · [Technická příručka](README.md) · [Telefonní tokenová služba](garmin-token-telefon.md) · [Datové modely a stáří](garmin-hc-modely.md)

Tato kapitola spojuje dvě prezentační vrstvy: zachovanou kompatibilní obrazovku pro telefonní kopii tokenu a Garmin kartu na Přehledu. První umí požádat službu o vydání tokenu; druhá jen vykresluje již dodaný datový model. Ani barva, text ani úspěšné kopírování samy neověřují spojení s hodinkami. Výklad odpovídá zdrojům přečteným 5. listopadu 2026; účet, token, síť ani zařízení se při této práci nepoužily.

## Kam vede běžná navigace

Současné připojení začíná ve Zdraví odkazem na `/garmin-pair` a [opsáním kódu z hodinek](../uzivatel/garmin-parovani.md). Router stále obsahuje `/garmin-ciq` s `GarminCIQSettingsPage`, ale běžná položka starého tokenového postupu byla z menu odstraněna. Existence route nedokládá, že ji uživatel najde pod aktuálním názvem v Nastavení nebo že ji lze použít s libovolným buildem widgetu.

Zachovaná stránka doslova obsahuje pokyny k vložení tokenu do zdrojového souboru widgetu, kompilaci a nahrání do hodinek. To jsou popsané texty starší kompatibility, nikoli nový doporučený postup. Stejně tak pevná věta „365 dní“ v dialogu nečte konkrétní serverové `exp`. Rozdíl mezi vydáním, místní kopií, obnovou a současným párováním je rozveden ve [službě tokenu](garmin-token-telefon.md).

## Načtení telefonní kopie

State si při konstrukci vezme `GarminTokenService` ze singletonu GetIt. Jeho skutečná registrace používá sdílený API klient v `injection.dart`. Chybějící registrace není zobrazený stav „žádný token“: může zabránit už vytvoření State.

`initState` spustí `_loadState` bez čekání. Načítání nemá vlastní spinner nebo chybu v UI, takže první build s výchozími null poli může nejprve ukázat šedý stav bez tokenu. `_loadState` sekvenčně čte token, datum a dny; služba při výpočtu dnů čte datum znovu. Až po všech čekáních při mounted převezme výsledky do State. Jde o tři samostatná čtení, nikoli atomický snapshot nebo nový síťový test platnosti.

Služba může vrátit null při absenci i zachycené storage chybě. Lokální stav se dále neobnovuje posluchačem úložiště nebo vlastním časovačem. Externí automatická obnova se tedy nemusí sama promítnout do již otevřené stránky. Překryv více načítání nemá vlastní pořadovou ochranu.

| Lokální vstup, v uvedeném pořadí | Stav v obrazovce |
| --- | --- |
| `_token == null` | šedý text bez tokenu |
| token není null, známé `_daysLeft <= 0` | červený text o expiraci |
| token není null, známé `_daysLeft <= 30` | oranžové upozornění |
| zbývající případy | zelený text; patří sem i neznámé dny |

Zelené „Platny jeste null dni“ je skutečná mez implementace, nikoli potvrzení platnosti. Také červená může nastat ještě během posledního kladného zbytku dne, protože služba používá celé dny. Toto pravidlo již má identitu `CALC-GARMIN-LEGACY-PHONE-EXPIRY`; nevzniká jeho nový výpočet. Serverová autorizace tokenu je samostatná otázka.

## Generování, dialog a schránka

`_generate` nejprve nastaví `_isGenerating=true`. Build tím zakáže tlačítko a zobrazí spinner. Metoda sama ale nemá vstupní early-return guard, společný zámek služby nebo identifikátor účtu/požadavku.

Po `generateNewToken()` při nenull výsledku a mounted čeká na `_loadState`, potom otevírá dialog s původním vráceným argumentem tokenu. Při null a mounted ukáže chybový snackbar. Vždy ve finally při mounted resetuje busy příznak. Nemá vlastní catch: výjimka z navazujícího načtení nebo zobrazení se nemění v chybový snackbar této null větve. Po awaited `_loadState` už není druhý mounted test, takže zánik stránky v mezidobí nevylučuje následný pokus o použití jejího contextu. Jde o podmíněnou zdrojovou mez, nikoli zde pozorovaný incident.

Null výsledek služby také neprokazuje, že nic nevzniklo na serveru nebo že neproběhl první místní zápis; služba má vlastní již popsané dílčí účinky. Úspěch UI neověřuje hodinky ani automaticky nepřenáší nový údaj do nich.

Dialog ukazuje celý argument jako `SelectableText`. Základní karta naopak zobrazuje nejvýše prvních 20 znaků s přidanými třemi tečkami; datum případně jako prvních deset znaků textového `DateTime`. Obě kopírovací tlačítka přesto předávají celý token. Dialogový callback používá zachycený argument, callback hlavní karty čte aktuální `_token!`.

Obě cesty volají `Clipboard.setData` bez await a ihned zobrazí snackbar. Text o zkopírování proto není potvrzení dokončeného systémového zápisu a už vůbec ne vložení údaje do hodinek. Dialogová route se zavírá přes vlastní context; zavření token nemaže ani neodvolává. Skutečné hodnoty tokenů nejsou součástí příkladů ani dokumentace.

Stránka rovněž slibuje automatickou obnovu 30 dní předem a notifikaci s novým tokenem. Přečtený caller údržby pouze podmíněně požádá o notifikaci s ID 10 a informačním textem; samotný token do jejího těla nevkládá. Běh údržby, doručení a úspěšná aktualizace hodinek jsou odlišné události. Jejich dříve přijatý úplný posudek se zde neopakuje.

## Odkud karta Přehledu dostává data a volby

Dashboard kartu vytvoří jen při nenull `garminCIQ` modelu. Nadřazený `WearableIntentGate` při `dontUse` vrátí prázdný widget, při `pause` předá `paused=true`; ostatní běžné případy kartu nechávají. Toto je prezentační záměr pro wearables, nikoli řízení CGM alarmů nebo IOB.

Čtyři klíče dostává z `DashboardLayoutStore.instance.garminSlots` přes `ValueListenableBuilder<List<String>>`. Dlouhý stisk otevírá editor Přehledu. Ten nabízí jedenáct známých metrik; pokud už nově vybraná metrika leží na jiné pozici, prohodí oba sloty. Volba se začne ukládat bez čekání v UI.

Store nejprve sanitizuje klíče, aktualizuje notifier a označí data jako načtená. Potom zkusí uložit JSON přes místní `UserSettingsService` pod klíčem `dashboard_garmin_slots_v1`. Chybu zachytí a zaloguje, takže volba může platit v paměti, i když zápis selhal. Samotná karta nic nepersistuje. Tato vazba není nový test úložiště, přepínání účtu nebo všech algoritmů editoru.

Karta sanitizuje dodaný seznam ještě jednou při buildu: výsledkem jsou čtyři známé klíče, neplatné/chybějící pozice mají své výchozí metriky. Sanitizer sám duplicity neodstraňuje; výměna v editoru je jiná vrstva. Default pořadí je tep, Body Battery, stres a kroky. Konstruktor původní seznam jen drží jako final referenci, bez hluboké kopie.

## Hodnoty, popisky a jednotky

`data.metric(key)` používá modelovou vrstvu, nikoli novou síťovou žádost. Při přítomném novém bloku má přednost jeho položka; starší odpověď bez bloku poskytuje jen čtyři historické metriky. Modelové parsování a výpočet stáří mají [vlastní výklad](garmin-hc-modely.md). Nula je známá hodnota, null je chybění.

| Metrika | Formát této karty |
| --- | --- |
| tep / klidový tep | zaokrouhlené celé číslo a `bpm` |
| Body Battery | zaokrouhlené celé číslo, bez `%`, symbol 💪 |
| stres | celé číslo a lokalizované pásmo: do 25 včetně klidný, do 50 nízký, do 75 střední, jinak vysoký |
| kroky / patra | celé číslo |
| kalorie | celé číslo a `kcal` |
| aktivní minuty | celé číslo a `min` |
| dech | celé nebo jedno desetinné místo a `/min` |
| SpO₂ | celé číslo a `%` |
| vzdálenost | pod 1000 hodnota zaokrouhlená v `m`; od 1000 hodnota/1000 vždy s jedním desetinným místem a `km` |
| neznámý klíč | běžný číselný formát bez nově odhadnuté jednotky |

Formatter volí jednotku podle klíče, ne podle libovolného pole `m.unit` ze serveru. Na kartě je tečka pro jazyk `en`, čárka pro ostatní; samostatný helper dovoluje předat jiný oddělovač. `oneDecimal` nejprve zkusí, zda původní číslo bylo celé; 12 proto může dát `12`, zatímco 12,04 dá po zaokrouhlení `12,0`. Pro vzdálenost 999,6 je možný text `1000 m`, zatímco přesně 1000 již použije větev `1,0 km`.

Tyto helpers samy nehlídají finite nebo fyziologický rozsah. Parser modelu část neplatných vstupů odmítá, přímá konstrukce DTO jej ale může obejít. Zaokrouhlení nefinite čísla může selhat. Prezentační pásmo stresu není klinická diagnóza a neřídí léčbu.

<a id="calc-garmin-slot-day-view"></a>

## Rozhodnutí jednoho slotu: chybění, den a zpoždění

Vlastní pravidlo `CALC-GARMIN-SLOT-DAY-VIEW` patří funkcím `garminSlotView` a `_sameDay`. Navazuje na existující `CALC-MOBILE-GARMIN-METRIC-AGE` pro stáří modelu a `CALC-DASH-COLOR` pro přijatou barvu. Tyto starší výpočty se zde nezavádějí pod novou identitou ani znovu netestují.

1. Pokud je hodnota null, hned vznikne `GarminSlotView(value: '—', missing: true)` bez poznámky.
2. Pro známou hodnotu se získá modelové stáří. Pokud `kind == day_total`, porovná se místní datum `(measuredAt ?? data.timestamp).toLocal()` s `now.toLocal()`. Při rozdílu se číslo schová: pomlčka, missing a poznámka včera nebo dostupné stáří. Podmínka je jiný den, nikoli pouze starší den; platí také pro budoucí odlišné datum.
3. U zbývajících hodnot je běžná lag poznámka jen při `!paused`, známém age, `kind != avg_7d` a rozdílu celých minut `age.inMinutes - headerMinutes >= 5`, kde `headerMinutes = (nowUTC - data.timestampUTC).inMinutes`.
4. Číslo se zformátuje, missing je false a případná poznámka doplní hodnotu. `_sameDay` pouze porovnává year/month/day; převod do místního času zajišťuje jeho caller.

Pořadí je podstatné: pause potlačí běžnou lag poznámku, ale ne předchozí maskování denního součtu z jiného dne. Včerejší kroky tak i při pause zůstanou pomlčkou s poznámkou včera. Sedmidenní průměr nemá tuto lag poznámku, ale není tím prokázaná čerstvost. Neznámý neprázdný druh přijatý modelem nedostává automaticky pravidlo denního součtu nebo sedmidenního průměru.

Ruční scénáře **NOT_EXECUTED**: známá nula zůstává nula; null okamžitě vyhraje nad jinými časovými informacemi; rozdíl pěti celých minut už přidá běžný lag, čtyři nikoli; při pause nebo avg_7d se tato poznámka přeskočí. Bez measuredAt rozhodne u day_total datum hlavičky, nikoli vymyšlené datum metriky. Jde o pravidlo zobrazení, nikoli o nové měření nebo klinickou aprobaci.

## Hlavička, barvy a životnost zobrazení

Build vyhodnotí `now` callback nebo `DateTime.now` jednou. UTC rozdíl vůči hlavičce převede na celé minuty. Červená stará hlavička vyžaduje `!paused && minutes > 15`; při 15 min 59 s je to stále 15, při 16 min už stale. Textové stáří se u budoucího času ořízne na nulu. Pod 60 minut helper vypíše minuty, pod 48 celými hodinami hodiny, pak celé dny. Nejde o kalendářní počet dnů.

Při pause hlavička říká „Hlídání pozastaveno“ a nedostane stale červenou. Číselné barvy hodnot však pause nevypíná. Text „hodinky neposlaly data“ a otázka, zda jsou na ruce, vycházejí jen ze stáří dodaného modelu; samy nezjišťují příčinu výpadku nebo nasazení hodinek.

Chybějící slot má šedou přednost před barevným skóre. Jinak se použije již přijatý `_valueColor`: [přesné prahy mají vlastní kartu](../reference/mobile/cgm-prehled-helpery.md) a [medicínské meze prezentace](../medicina/zobrazeni-prehledu.md). Červený tep v této kartě není nově spočtená tachykardie. Plocha a okraj se přizpůsobují zvolenému akcentu; pro copper platí vlastní tmavé konstanty, jinak `DT.surface` a `accentTint2`. Nové obecné posouzení tématu, kontrastu nebo zařízení zde neproběhlo.

`_GarminSlot` už jen vykresluje popisek, hodnotu v dodané barvě a nenull poznámku. Prázdná nenull poznámka stále vytvoří Text. Karta nemá vlastní timer, stream ani periodické stahování; čas se aktualizuje při dalším buildu vyvolaném okolím. Samotný běh hodin proto negarantuje průběžné překreslení nebo čerstvý síťový údaj.
