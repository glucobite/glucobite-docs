# Fronta plánovaných oznámení

[Postup pro čtenáře oznámení](../uzivatel/planovane-pripominky.md) · [Reference 25 definic](../reference/mobile/fronta-planovanych-oznameni.md) · [Společný plánovač](presne-budiky.md) · [Denní dávková série](denni-pripominka-stav.md) · [Historie a klepnutí](historie-a-klepnuti.md)

ScheduledNotificationQueue uchovává záměr „v tento čas připomenout tuto událost“. Současně požádá systém o budík. Pokud je později potřeba záložní doručení, prochází uložený seznam smyčka aplikace. Uložená položka, naplánovaný budík, text v historii a upozornění skutečně vnímané člověkem jsou čtyři různé stavy.

Tato fronta obsluhuje vybrané připomínky. Reaktivní alarmy glykémie a vlastní denní série inzulínu 4500 mají jinou cestu. Fronta sama nepočítá dávku, nerozhoduje o klinické aktuálnosti čísla a nenahrazuje pravidla volající služby.

## Které služby ji používají

| Služba | Vztah k frontě |
|---|---|
| Pizza efekt, ID 30 | Ukládá běžný text, text budíku s časem plánu, opožděnou variantu po 15 min a vazbu na preference zapnutí. Při vypnutí v obrazovce nastavení výslovně volá cancelReminder. |
| Připomínka tlaku, ID 42 | Před opakovaným zařazením kontroluje stejné ID a termín. Vypnutí řeší vlastní služba přes cancel. |
| Kontrola u lékaře, ID 50/51 | Zařadí budoucí termíny 14 a 2 dny před kontrolou; prošlé nebo chybějící cíle ruší. |
| Konec senzoru | Připomínky používají přidělená ID pro aktivní sloty. Obnova ruší celé vyhrazené sloty, aby nezůstala připomínka skončeného senzoru. |
| Obnovení souhlasů | Administrativní plán s omezeným počtem položek; po rozhodnutí se ruší. Není to zdravotní alarm. |
| Náplň a jehla pera | Nové běžné upozornění jde přímo přes gateway. Ve frontě mohou doběhnout starší odložené položky; reset pera je ruší přes frontu. |

Startup/foreground obnova v BackgroundCgmService nejprve načte preference, zpracuje denní připomínku, potom drain a až poté reconcileAlarms pro budoucí položky. Běžný background cyklus volá drain také před některými předčasnými návraty při získávání dat. Jednotlivé volající mají catch; chyba jedné větve není potvrzením úspěchu ostatních.

<a id="instance-a-zapis"></a>
## Zařazení, identita a zrušení

**CALC-SCHEDULED-QUEUE-INSTANCE** popisuje vlastní pravidlo identity záměru. ID je celé číslo notifikace, fireAt je uložený okamžik v epochových ms. Enqueue odstraní všechny položky stejného ID, přidá nový obsah a vytvoří nové histId. Identita pro pozdější spotřebování je užší dvojice `id@fireAt`; nové přeplánování stejného ID na jiný čas tak lze odlišit od starého výskytu.

Položka nese titulek, tělo, kanál, důležitost a vibrace. Volitelně má payload, alarmBody, enabledPref a opožděný text. Neukládá samostatného vlastníka účtu. Při přepnutí účtu se používá úklid známých rodin ID a předvoleb; samotný záznam fronty neprokazuje jeho účtovou příslušnost.

```mermaid
flowchart TD
    A["Volající: termín, obsah a ID"] --> B["Reload před zařazením"]
    B --> C["Nahradit stejné ID a uložit frontu"]
    C --> D["Odstranit fired a nárok starého záměru"]
    D --> E["Požadavek scheduleExact"]
    E --> F{"Gateway vrací true?"}
    F -->|Ano| G["Uložit armed čas"]
    F -->|Ne| H["Bez armed; položka zůstává pro smyčku"]
```

Zařazení nevyhodnocuje enabledPref ani klinickou platnost textu. Minulý čas samo neodmítá; produkční gateway může takové plánování odmítnout, ale fronta zůstane. Neúspěšný požadavek na budík tedy není automaticky ztracený záměr. Výjimka nebo neúspěšný zápis preferencí však má vlastní meze; nejde o databázovou transakci.

Cancel odstraní položky daného ID, fired/armed/nárok a vždy požádá o zrušení budíku i případné dlaždice. Forget po doručení odstraní frontu a armed/nárok, ale ponechá fired a vůbec nevolá plugin, aby právě zobrazené oznámení nezavřel. Oba úkony pracují se všemi položkami ID, ne jen s jedním termínem. Historii oznámení tím obecně nemažou.

<a id="obnova-budiku"></a>
## Obnova budoucích budíků

**CALC-SCHEDULED-QUEUE-RECONCILE** používá uloženou položku, now v epochových ms, armed marker a skutečně vrácený seznam pending. Zpracuje jen platné položky s termínem přísně v budoucnosti. Čas rovný now už přenechává drain.

| Stav budoucí položky | Rozhodnutí |
|---|---|
| Je výslovně vypnutá přes bool preferenci. | Odstranit z fronty, odstranit armed a požádat o cancel. |
| Armed souhlasí, známý pending obsahuje ID a není potřeba migrace actions. | Zachovat bez nového schedule. |
| Pending je null, marker chybí nebo ID v pending není. | Zkusit schedule znovu. |
| Obsahuje nenull staré actions. | Odstranit je a přenasadit bez akčních tlačítek. |

Neznámý pending zde vede k novému pokusu. Je to jiné pravidlo než zachovávání shodných následných výskytů [v denní dávkové sérii](denni-pripominka-stav.md#serie), kde null dovoluje jejich zachování. Tyto dvě implementace se nesmějí sloučit do jedné obecné věty „při nejistotě se nic nemění“.

Chybějící histId obnova doplní. Pro systémový budík používá alarmBody, pokud je uložené, jinak běžné tělo. Návrat je počet kladných odpovědí schedule, nikoli počet budoucích doručení. Obnova sama nereloaduje vstupní preference a při zápisu migrovaného seznamu vychází z původně načtených map; omezení souběhu jsou níže.

<a id="doruceni"></a>
## Doručení smyčkou a evidence po budíku

**CALC-SCHEDULED-QUEUE-DRAIN** vyhodnocuje frontu v pořadí uložených map. Výstupem je požadavek show, pouze historie, ponechaná položka nebo její odstranění. Časy a markery jsou epochové ms; default tolerance armed budíku je 3 min. Pořadí je součástí chování:

1. Odstranit fired značky, jejichž uložený plánovaný čas je proti now starší než 7 d přísně. Přesná sedmidenní hranice zůstává. Tím se neexpirují samotné položky fronty.
2. Základně neplatné ID/kanál označit k odstranění. Budoucí položky ponechat bez dalších doručovacích kroků.
3. Splatnou výslovně vypnutou položku vyřadit a odstranit armed. Tato obecná větev sama nevolá gateway.cancel.
4. Přesný fired marker pro ID i termín vyřadí opakování stejné instance.
5. Armed položku před `fireAt+3min` ponechat. Na přesné hranici už pokračovat; bez armed žádná tato čekací doba není.
6. Je-li mezi zbývajícími alespoň jedna armed, jednou získat pending seznam. Pro každou položku se potom pokusit o nárok na ID a termín.
7. Armed a chybějící ID ve známém pending znamená cestu pouze do historie. Ostatní položky jdou na show; null pending samo doručení nepotvrzuje.
8. Zpracovat všechny show před všemi položkami pouze do historie. Nejde o celkové řazení podle času.

Pro záložní show armed položky se nejdříve volá cancel a odstraní armed marker. Teprve potom show. Pokud show vyhodí, fired nevznikne a položka zůstane pro další cyklus; odstraněný armed brání následné mylné interpretaci chybějícího budíku jako již doručeného.

Po úspěšném show, nebo při cestě pouze do historie, následuje fired marker, odstranění armed, vyřazení instance z fronty a nakonec historie. Nárok se v těchto dokončovacích větvích uvolňuje. Některé převody typů, příprava specifikace a úvodní zápisy jsou mimo vnitřní catch/finally, takže celé drain nelze označit za bezvýjimečné.

Fired vyjadřuje dokončenou místní větev. Historie může při zachycené chybě ukládání chybět. Při false výsledcích úložných zápisů může cache a trvalý podklad nesouhlasit; tyto bool výsledky se zde nevyhodnocují. Nový scénář s oběma neúspěšnými zápisy ukázal možné opakování po reloadu syntetické cache. Není to tvrzení o pozorovaném dvojím oznámení na telefonu.

Vypnutí přes enabledPref také není univerzální nativní odvolání. Budoucí položku ruší reconcile, splatná větev drain jen odstraní evidenci. Současná obrazovka vypnutí pizza připomínek proto navíc výslovně volá vlastní cancelReminder. Z obecné větve samotné neplyne, že toto konkrétní uživatelské vypnutí selhává.

<a id="opozdeny-text"></a>
## Běžný, budíkový a opožděný text

**CALC-SCHEDULED-QUEUE-LATE** mění text, nikoli velikost podkladové dávky nebo stav události. Vstupy jsou nowMs, fireAt, lateAfterMs a uložené texty. Všechny časové rozdíly jsou v ms. Pokud chybí práh nebo neprázdné lateBody, zůstává běžná specifikace. Jinak se přepíná při `nowMs−fireAt >= lateAfterMs`, tedy včetně rovnosti. Titulek se změní jen při dodaném lateTitle; kanál, důležitost, vibrace a payload zůstávají.

Systémový budík používá alarmBody už při plánování. Při pozdějším evidování jeho doručení se stejná budíková varianta zapíše do historie. Záložní smyčka naopak může použít lateBody podle aktuálního zpoždění. Tyto dvě varianty nemusí mít stejnou doslovnou podobu. Fronta sama nezaručí, že libovolný volající dodá text vhodný pro opožděný případ.

Současný pizza caller poskytuje obě varianty a 15 min práh. Plánovaný obsah se tím nestává čerstvým doporučením. Také velmi stará položka může zůstat k doručení: sedmidenní TTL patří značce opakování, nikoli automatickému výmazu fronty.

## Co přesně znamená čtení a sloučení preferencí

Použitá legacy třída SharedPreferences má vlastní paměťovou cache. Gettery ji čtou a reload ji znovu naplní z platformy. Settery mění cache ještě před výsledkem zápisu do podkladu. To je doložená smlouva lokálně rozlišené závislosti, nikoli nově vykonaný platformní test.

`_persistWithout` odstraní jen spotřebované dvojice ID a času z právě čtené cache. Pokud tato cache obsahuje nové přeplánování stejného ID na jiný termín, zachová ho. Nevolá však reload. Při jiné cache, která mezitím přidala položku do podkladu, může původní zápis tuto novou položku přepsat. Reconcile při migraci actions nebo doplnění histId také nakonec zapisuje dříve načtený seznam.

Nové scénáře ukázaly tento podmíněný průběh jak přímo v původním helperu, tak uvnitř původního drain při vložení během show a v migračním reconcile. Kontrolní případ s explicitním reloadem novou položku zachoval. Je to zdrojově podložený syntetický protipříklad záruky sloučení, nikoli záznam skutečného souběhu nebo ztráty zdravotního upozornění. Nároky na doručení jedné instance samy nechrání celý JSON seznam před přepisem.

`_read` navíc nevaliduje kompletní schéma map. Chybný JSON dá prázdný seznam, ale getter jiné než textové preference nebo nenumerické id může vyhodit. Chybějící fireAt má v drain fallback 0; obnova budoucích budíků takovou položku přeskočí. Proto se „prázdná fronta“, „neplatná položka“ a „záložní smyčka doběhla bez chyby“ nesmějí zaměnit.

## Rozsah ověření

35/35 nových scénářů použilo celý původní modul fronty a původní helpery ExactAlarmScheduler s RAM preferencemi, oddělenou cache/podkladem, gateway a historií. Všech 25 definic má individuální významový výklad. Dvacet definic se nově vykonalo; odpovědnost obou tříd, soukromý konstruktor fronty, wasFired a callback odstranění v cancel mají zdrojový důkaz. Cancel se v nové sadě vykonal pro chybějící položku, takže jeho callback nad neprázdným seznamem nebyl vyhodnocen.

Nepřehrály se starší kanonické sady. Nepoužil se skutečný Flutter, notifikační plugin, úložiště preferencí, telefon, OS budík, pacientská data ani klinický scénář. [Evidence](../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024) uvádí přesný nosič a omezení.
