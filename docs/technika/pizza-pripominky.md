# Jak pizza připomínka uchovává plán a skládá jeho text

Vlastník oblasti: mobilní připomínky. Stav: zdrojově a nezávisle přezkoumáno 24.10.2026; aktuální pracovní kód, bez nového dokladu nasazení.

[Reference 75 definic](../reference/mobile/pizza-pripominky.md) · [Serverové číslo druhé dávky](../medicina/druha-davka.md) · [Mobilní model a API](pozdni-vzestup-mobilni-kontrakt.md) · [Společná fronta](fronta-planovanych-oznameni.md) · [Historie a klepnutí](historie-a-klepnuti.md)

`PizzaEffectReminderService` spravuje jeden lokální plán připomínky druhé dávky. Číslo přebírá ze serveru, při změně porce je nejprve odstraní a teprve poté se může na server znovu zeptat. `pizza_notification_text.dart` z předaných čísel a časů vytváří text. Samotný textový modul nevybírá skutečné dávky z databáze, neodesílá inzulinový zápis a nezobrazuje oznámení.

Oba celé zdroje byly 24. října 2026 přečteny včetně aktuálních volajících: 1309 a 320 řádků, celkem 75 definic. Nové individuální karty mají 4 třídy, 5 konstruktorů, 34 metod, 5 funkcí a 27 callbacků. Vlastní getter nebo enum zde není. Typedef `SecondDoseLookup` popisuje smlouvu callbacku pro serverový dotaz; inventář mu nevytváří další SYMBOL ID. Úzká syntax analýza uspěla bez diagnostiky. Žádné tělo aplikace, test, HTTP, SQL, prefs, OS notifikace, účet nebo zařízení se nově nevykonaly.

## Od přijatého návrhu k jedinému pending plánu

Karta výsledku `MealInsightCard` otevře potvrzovací dialog, pokud má výsledný model `detected=true`, nenull `suggestedDelayMin` a stále mounted kontext. Nenull `avgSecondDose` podmínkou není: plán může existovat bez čísla. Karta předá čas jídla, UUID místního záznamu, množství, název a identitu suggestion. `PizzaTextKontext.zInfo` navíc zachytí serverové vysvětlení, počet jídel, maximum/TDD příznaky a CGM/IOB ze stavu karty. Časy zachycení a zápisu jídla tento caller oba vytváří pomocí `DateTime.now()`, nejde o nové čtení perzistentního createdAt.

Dialog nejprve čte `pizza_effect_notifications` s výchozí hodnotou true. Spočítá termín a zkontroluje mounted. Po návratu true uloží plán; false, null nebo zavření nic neplánuje. Po čekání člověka už termín, mounted ani enabled znovu neověří. Číslo v dialogu formátuje při pouhé nenull hodnotě; samostatný textový formatter má níže přísnější pravidlo >0. Žádné tlačítko dialogu neukládá dávku inzulinu.

```mermaid
flowchart TD
    A["Přijatý výsledek karty"] --> B["Spočítat termín a potvrdit dialog"]
    B -->|Ano| C["Uložit pending stav a kontext"]
    C --> D["Nahradit frontové ID 30"]
    D --> E["Požadavek OS budíku + záložní fronta"]
    F["Změna porce stejného jídla před termínem"] --> G["Nejdřív plán bez starého čísla"]
    G --> H["Serverový lookup s timeoutem"]
    H --> I{"Povolené číslo a stále stejný plán?"}
    I -->|Ano| J["Nahradit plán serverovým číslem pro novou porci"]
    I -->|Ne| K["Ponechat plán bez čísla"]
```

Pending klíče `pizza_pending_*` a notifikační ID 30 jsou společné jednomu plánu. Nejde o seznam všech jídel. Nové enqueue stejného ID nahradí starý záměr a vytvoří nové histId. Ukládání mnoha klíčů a následný zápis fronty nejsou transakce; jejich částečný úspěch není záruka stejného stavu prefs, fronty a OS.

Nový context se uloží, nový plán bez context jej obvykle vymaže, aby nepřevzal CGM jiného jídla. Řízené přeplánování téhož jídla může context zachovat přes `keepKontext` nebo `keepMealLink`. Nullable dose a source maže staré klíče. **Nullable suggestionId má jiné chování:** zapisuje se jen při nenull a při novém null se starý klíč neodstraní. Samotný `getPendingSuggestionId` neověřuje fireAt ani UUID a nereloaduje prefs, proto není samostatným důkazem vazby nynějšího plánu.

**Technická karta `CALC-PIZZA-PLAN-TIME`.** Pozdější z času jídla+delay a now+1min; snooze now+15min má vlastní caller meze. Jednotky, pořadí a meze chybějících dat popisuje následující výklad. Jde o vlastní kontrakt aplikace, bez nového klinického schválení. Zdrojově odvozený příklad: Při jídle 10:00,delay 60min a now 11:00 vychází nejbližší cíl 11:01. Rovnost obou kandidátů nic neposune. Chybějící mealTime použije now;delay se zde nevaliduje. Tyto příklady zde nebyly vykonány; nezávislé ověření rozhodovacích větví čeká.

<a id="planovany-cas"></a>
## Kotva času a mez jedné minuty

Čistý `computeFireAt` pracuje s minutami:

```text
kotva = mealTime, jinak now
původní_termín = kotva + delayMin minut
nejbližší_cíl = now + 1 minuta
výsledek = pozdější z obou okamžiků
```

Rovnost s nejbližším cílem nechá původní termín. Funkce nevaliduje delay nebo budoucí jídlo; záporný interval může být pouze oříznut nejmenším náskokem. Sčítá Duration minut, nikoli kalendářní dny. Je to vlastní plánovací pravidlo mobilu, odlišné od serverového odhadu zpoždění.

V dialogu se `overdue` porovnává také s `now+1min`. Věta „interval už uplynul“ proto může být zvolená i pro původní termín ležící v příští minutě. Slovní „hned“ znamená vypočtený nejbližší cíl; neprokazuje nativní doručení. Čekání v otevřeném dialogu navíc může tento dříve spočtený cíl předběhnout. Produkční scheduler může nebudoucí termín odmítnout, zatímco frontový záměr má vlastní další životní cyklus.

`Snooze` posouvá existující pending stav o 15 minut od nynějšího volání a zachovává původní delay od jídla i meal link. Vyžaduje existenci fireAt, nikoli nenull číslo. Sama enabled znovu nekontroluje. Nové notifikace nemají snooze akční tlačítko; nalezený přímý invocation caller je zdrojový test, který zde neběžel.

**Technická karta `CALC-PIZZA-TEXT-GATES`.** Přijetí CGM ve stáří[-1,+15]min včetně,low<4.5mmol/l,x>0,zbyva=max(0,x-y) pouze při y>0,retrolog>30min a obvyklýčas<=reference;maximum/TDD flags se jen přenášejí. Jednotky, pořadí a meze chybějících dat popisuje následující výklad. Jde o vlastní kontrakt aplikace, bez nového klinického schválení. Zdrojově odvozený příklad: Přijatá 4.5mmol/l nevytvoří low větu,4.4 ji vytvoří. Čas přesně 1min v budoucnu i15min starý projde. Chybějící čas/hodnota nedává aktuální CGM; skutečný textyZPrefs další dávky nedodává a nechává y=0. Tyto příklady zde nebyly vykonány; nezávislé ověření rozhodovacích větví čeká.

<a id="textove-hranice"></a>
## Vlastní pravidla textu a jejich skutečný podklad

Níže jsou zdrojové podmínky této implementace. Nejde o převzaté odborné mezní hodnoty nebo klinické schválení. Každá má v pracovní evidenci původní přesný výřez s řádky a SHA; důkaz je statické čtení, žádný nový vykonaný medicínský scénář.

| Pravidlo | Přesná mez a jednotka | Účinek |
|---|---|---|
| Přijetí CGM do textu | Nenull hodnota i čas; čas nejvýše `ted+1min`; stáří `ted−casCgm <=15min`. | Uzavřené stáří od −1 do +15 minut. Kód tedy připustí jednu minutu budoucnosti, ačkoli komentář mluví o nepřijetí budoucnosti. |
| Výrazná low poznámka | Přijaté `g <4.5` mmol/l, přísně. | První řádek textu. Přesných 4.5 tuto větu nepřidá. |
| Zobrazení obvyklého čísla | `x != null && x >0`, U. | Obvyklá druhá dávka a případný počet podkladových jídel. Nenull nula tuto větev nesplní. |
| Zobrazený odečet | Jen při kladném x a `podanoPoPrvni >0`, U. | `max(0,x−y)` pouze v textu; neodečítá nic z uloženého plánu nebo DB. |
| Maximum a TDD | Kladná x, převzatý bool flag a nenull příslušné číslo. | Varovná věta. Formatter sám neporovnává x s maximem ani nepočítá 40 % TDD. |
| Zpětný zápis | `casZapisuJidla−casJidla >30min` a `obvyklyCas <=ted`. | Poslední vysvětlující řádek. Přesně 30 minut nestačí, rovnost obvyklého času s ted už ano. |

`pizzaNotifikace` nemá obecný finite nebo klinický rozsahový filtr. Přímý volající může dodat nekonzistentní flags nebo neplatné číselné hodnoty. Tento textový modul takové podklady nepřemění na ověřené měření. Výpočet serverového čísla, raw osobního maxima a zaokrouhlené 40% brány popisuje [samostatná serverová karta](../medicina/druha-davka.md); její matematika se zde znovu neprovádí.

Pořadí těla je pevné: případná low poznámka, obvyklé číslo nebo důvod jeho absence, případný odečet, maximum/TDD, CGM a IOB, retrolog. Přepínač `sCgmRadkem=false` potlačí řádek CGM/IOB, ale ne samostatné low varování, pokud byl předán způsobilý g. `zPlanovani` přepíná slovní čas; nevyvolá nový senzorový dotaz.

V reálném `textyZPrefs` je referencí uložený contextAt, jinak now. Předává `zPlanovani=true` a hodnoty z okamžiku naplánování. **Nepředává skutečný součet dalších dávek:** `podanoPoPrvni` zůstává výchozí nula. Možnost pure funkce zobrazit x−y proto není důkaz, že dnešní tato plánovací cesta při doručení skutečné nové dávky znovu odečítá. Zachycené CGM/IOB se při snooze nebo řízeném přeplánování samo neobnoví.

Typické nenull, ale nekladné číslo má v různých větvích rozdílný kontrakt: dialog i lateBody se řídí nenull, pure běžný formatter kladností. `textyZPrefs` přitom připravuje důvod absence jen pro null. Dokumentace tyto vrstvy neslučuje do jedné věty „číslo je vždy validované“.

<a id="aktualni-texty"></a>
## Aktuální jazyky

Pure modul má sady cs/en/sk. Přesné en nebo sk vybírá vlastní sadu; ostatní kódy včetně regionálních tagů přejdou na cs. Jednotky formátuje na jedno desetinné místo: pouze přesné en má tečku, jinak čárku. Počet jídel mění jednotné číslo jen pro n=1. Texty a jejich 24 samostatných callbacků jsou v referenci včetně přesných nevykonaných zdrojových těl.

| Sada | Titulek bez jména/času | Věta bez čísla | Označení snapshotu CGM |
|---|---|---|---|
| cs | Pizza dávka | Rozhodněte podle glykémie. | Při naplánování… |
| en | Pizza dose | Decide based on your glucose. | When scheduled… |
| sk | Pizza dávka | Rozhodnite podľa glykémie. | Pri naplánovaní… |

Název jídla se trimuje a při známém čase je v titulku HH:mm. Jazykový přepínač nevytváří úplnou lokalizaci celé služby: dialog, late/alarm text, některé důvody a prefix „Porce se změnila, přepočteno serverem na novou porci.“ jsou pevně české. Vložené `SecondDoseExplainer.sentence` je také samostatný český text.

Současné české a slovenské texty používají vykání. Přesné aktuální věty a callbacky obsahuje individuální reference.

**Technická karta `CALC-PIZZA-MEAL-IDENTITY`.** Záporná značka→kladné serverID;0→null;dva kladné výklady podle normalizovaného jména musí souhlasit na témž místním řádku. Jednotky, pořadí a meze chybějících dat popisuje následující výklad. Jde o vlastní kontrakt aplikace, bez nového klinického schválení. Zdrojově odvozený příklad: Značka−7 vrátí 7;0 vrátí null. Dva různé místní řádky stejného jména, které vyhoví oběma výkladům, vedou k null. Helper sám DAO nečte. Tyto příklady zde nebyly vykonány; nezávislé ověření rozhodovacích větví čeká.

**Technická karta `CALC-PIZZA-PORTION-REFRESH`.** Sticky změna porce nebo abs(stará-nová)>1e-6;napřed plán bez čísla,potom finite kladné scaled číslo pouze pro stále shodné UUID/porci/fireAt a nesplatný plán. Jednotky, pořadí a meze chybějících dat popisuje následující výklad. Jde o vlastní kontrakt aplikace, bez nového klinického schválení. Zdrojově odvozený příklad: Změna známé porce 3→4 nejprve odstraňuje staré číslo. Lookup timeout ponechá plán bez nového čísla. Neznámý basis nebo neshodné UUID odpověď nepřijme; pozdější prefs/enqueue chyby nejsou kryté lookup catch. Tyto příklady zde nebyly vykonány; nezávislé ověření rozhodovacích větví čeká.

<a id="uprava-porce"></a>
## Úprava jídla, identita a serverový refresh

Deník nejprve uloží místní úpravu jídla a její trvalý sync intent. Pak v samostatném try zjistí serverovou identitu a awaituje `onMealEventEdited`. Chybu připomínky zaloguje a pokračuje obnovou UI; původní změna jídla se kvůli ní nevrací. Samotná služba má více awaitů, takže „best effort“ je přesné umístění catch calleru, nikoli obecná bezvýjimečnost každého interního kroku.

`serverMealIdProZaznam` povolí zápornou značku jako kladné serverové ID; nula znamená žádné. U kladného čísla vyhodnotí lokální a serverový výklad přes trim/lowercase jména. Když vyhoví oba, musejí označovat stejné lokální ID; dvě různá jídla stejného jména vracejí null. Pomocník nečte DAO, dostává oba recordy z deníku. Shoda jména sama není důkaz globální jedinečnosti nebo účtové izolace.

Editace musí odpovídat uloženému UUID, mít fireAt přísně po now a uložený delay. **Splatnost není důkaz skutečného doručení:** guard ukončí úpravu také tehdy, když už čas přišel, ale uživatel nic neviděl. Změnu porce určí sticky flag nebo rozdíl známé staré a nové porce přísně větší než 1e-6; samotná chybějící stará porce ji neprokáže. Změna času se porovnává v epochových ms.

Při relevantní změně služba nejprve awaituje nový plán. Změněná porce má dose=null, aby staré číslo nezůstalo u nového vstupu. Teprve potom při kladném server mealId volá GET stejného jídla s query `portions`. Výchozí čtyři sekundy jsou Future.timeout nad lookupem a send/receiveTimeout v API; connectTimeout wrapper nemění. Timeout ukončuje čekání, sám HTTP fyzicky neruší.

Přijatá odpověď musí mít jeden ze dvou přesných scaled basis: `scaled_to_portion` nebo `scaled_above_usual_max`. Číslo musí být konečné a kladné. Po reloadu prefs dále musejí souhlasit UUID, porce s tolerancí 1e-6, přesná fireAt epoch a dosud nesplatný termín. Potom se uloží nové count/max/TDD údaje a náhradní číslo s portionRescaled=true; původní CGM/IOB snapshot zůstává.

Catch refresh helperu obaluje **lookup**, nikoli všechny pozdější prefs zápisy a enqueue. Ty mohou propadnout calleru. Kontroly a navazující awaity navíc nejsou jedna transakce; neprokazují ochranu proti každému možnému proložení dalšího plánu nebo změny účtu. V téže odpovědi se na mobilu nepřepočítává dávkový vzorec ani 40% hranice.

<a id="doruceni-a-uklid"></a>
## Budoucí plán, splatný fallback a zrušení

Frontové enqueue nese tři textové varianty: běžný snapshot, budíkový text s časem plánu a podmíněným upozorněním, opožděný text pro smyčku od přesných 15 minut. Tato patnáctiminutová mez je textový přepínač, nikoli expirace čísla. Velmi starý existující plán se za splněných dalších podmínek stále může pokusit zobrazit; kód z jeho stáří sám neodvozuje nové doporučení.

Startup se volá z `BackgroundCgmService.initialize` po společném reconcile. Nejprve reloadne prefs. Chybějící fireAt vrátí ještě před enabled kontrolou; vypnutý uložený plán zruší. Budoucí plán znovu enqueue. Komentář „idempotentní“ zde znamená nahrazení stejného ID, nikoli no-op bez nového histId, resetu fired a požadavku scheduleru.

Je-li now>=fireAt, přesný místní fired marker vede pouze k úklidu. Jinak helper požádá o okamžité show, s late textem od 15 minut. Tato fallback větev sama neprovádí nativní pending dotaz, grace ani claim stejného rozsahu jako celé drain. Úspěšně předcházející reconcile už může fired marker doplnit; samostatný helper přesto nelze vydávat za důkaz univerzální deduplikace obou cest. Dokončené show a text v historii nepotvrzují lidské přečtení nebo podání dávky.

Po show následuje best-effort `NotificationCenter.record` a `_clearPendingState`. Ten přes `forget` odstraní frontu a armed/claim evidenci, ponechá fired a nevolá plugin.cancel, aby právě ukázaná tile zůstala. Nevytváří sám nový fired marker. Explicitní `cancelReminder` naopak ruší i OS budík a zobrazené ID 30, potom maže vlastní pending klíče. Enabled flag a historie tím nezmizí.

Smazání jídla v deníku nejprve uloží tombstone a potom best-effort ruší odpovídající UUID. Vypnutí přepínače nejprve zapisuje false a pak volá `onNotificationsDisabled`, který vždy zruší plán a případně vrátí jeho bývalý čas pro SnackBar. Zjištění „už doručeno“ v tomto helperu je opět pouze přesný fired marker. Vrácený minulý termín bez markeru sám neprokazuje, že nativní oznámení nikdy nebylo ukázáno.

Klepnutí na pizza payload vede přes již existující `NotificationCenter` a `MainScaffold` na `/insulin-entry`, bez automatického zápisu a bez předvyplnění tohoto čísla z připomínky. Účetní úklid volá cancel zvlášť. Samotný pending stav nemá userId ani generaci relace.

## Časová platnost a druh důkazu

Stav kapitoly odpovídá zdrojovému snímku přezkoumanému 24. října 2026. Datum zdrojové změny není důkaz nasazení; doložené verze uvádí [matice vydání](../zmeny/vydani.md).

Starší ověření API/modelu, fronty, scheduleru a tapu zůstává ve vlastních kartách a nebylo přehráno. Tento blok přidává zdrojové významy, přesná aktuální callback těla a statické důkazy vlastních pravidel. Nevytváří nový aplikační test nebo klinickou validaci prahů.
