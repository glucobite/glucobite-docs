# Dexcom Share přímo v telefonu na pozadí

[Technická příručka](README.md) · [Reference a úzká delta přihlašování](../reference/mobile/dexcom-prime-pozadi.md) · [Popředí](dexcom-share-mobilni-tok.md) · [Používání Dexcomu](../uzivatel/dexcom.md)

Telefon může číst Share přímo také z cyklu na pozadí. Potřebuje internet k Dexcomu, použitelné místní údaje a povolení existujících bran cyklu. Výpadek vlastního backendu proto nemusí odebrat přímý zdroj měření; pro Dexcom je to ověřeno automatickými testy; na fyzickém telefonu se zastaveným serverem nevyzkoušeno. Nejde o čtení fyzického senzoru bez internetu ani o záruku běhu Androidu a doručení alarmu.

## Zapojení a dostupnost

Statický DexcomPozadiKlient nepoužívá GetIt, Dio ani Drift. BackgroundCgmService jej přímo volá; foreground DexcomShareService je oddělený DI singleton s DAO a callbacky trezoru. Sdílejí odklad v prefs, ne paměťovou session. FGS a WorkManager mají vlastní statiky.

Trezor se v cyklu načte líně nejvýše jednou. dexcom_connected musí být přesně true, jméno a heslo nenull a neprázdné; whitespace se zde netrimuje. Chybějící region znamená ous. Chyba trezoru vrací null a loguje pouze typ výjimky. Klient do trezoru nezapisuje. Produkční caller při null zkusí jiné cesty; nevrací do diagnostiky samotný konstantní objekt bezUdaju.

Bez backend tokenu platí R1 brána: známá adresa dovolí pokračovat při poruše úložiště nebo síťové chybě obnovy s existujícím zrcadlem refresh tokenu. Odmítnutá obnova, chybějící refresh token nebo změna účtu nejsou automatickým povolením. Při chybějící adrese se vyžaduje nezměněný účet a místní zdroj; tím mohou nově být i použitelné údaje Share. Údaje Dexcomu samy všechny brány neobcházejí.

| Cesta cyklu | Přímý Dexcom a záloha |
|---|---|
| Bez LLU tokenu a patientId | Nejdříve Dexcom do hlavní řady. Při selhání server jen s backend tokenem; případně pokračují Syai data. K úspěšnému Dexcomu lze podle preference doplnit serverová data pro alarm. |
| Přímé LLU selže | Nejprve dosavadní serverový fallback; pokud nedodá, přímý Dexcom. Bez výsledku pokračují jen jiné dostupné body. |
| LLU uspěje a potřebuje druhý senzor | Přímý Dexcom do alarmExtra, potom případně server. Selhání doplnění neodstraní dostupná LLU data. |

V těchto vzájemně se vylučujících větvích je přímá closure volána nejvýše jednou za obvyklý průchod. Lease i prefs jsou best effort; nejsou atomickým limitem všech izolátů a foreground polleru.

## Session a přihlášení

Přesné us vybírá HTTPS host share2.dexcom.com, jp share.dexcom.jp, ostatní hodnoty shareous1.dexcom.com. Region se netrimuje ani nepřevádí na malá písmena. Vlastní serverová adresa GlucoBite neurčuje libovolný host Share.

Klíč session tvoří region a jméno s oddělovačem `|`, nikoli heslo. Změna samotného hesla při stejném jménu a regionu cache sama nesmaže, přestože komentář nacti zmiňuje i tuto změnu. Vzdálená session může být odmítnuta později. Není to doklad konkrétního incidentu.

Jméno ve tvaru Account ID přeskočí AuthenticatePublisherAccount; jinak se accountId nejprve získá tímto POSTem. Následuje LoginPublisherAccountById s heslem a veřejným applicationId. Prázdný nebo nulový identifikátor je odmítnut. _unquote pouze trimuje a odstraní jedny obalové uvozovky; neprovádí úplné JSON string dekódování ani validaci formátu neprázdné session. Neprázdnost a nulový identifikátor následně kontroluje _prihlasit.

Před novým loginem se volá nepovinný smiPrihlasit; produkční caller jím kontroluje účet/server. Cachovaná session nemusí touto login větví projít. Pozdější A3 proto znovu kontroluje účet před navazujícím alarmem a následnými zápisy. Diagnostický stav přímého čtení a případné _bgRecordFailure se však zapisují již v nactiDexcomPrimo před touto finální kontrolou; nejde o bránu před každým zápisem prefs. Chyběl-li klíč účtu už na začátku, dosavadní kompatibilní porovnání změnu tímto způsobem nepoznává.

<a id="odklad-prihlaseni"></a>
## Odklad přihlášení a opakování

**CALC-DEXCOM-BACKGROUND-RETRY-DELAY.** Po 1., 2., 3. a dalších odmítnutích je délka 5, 10, 20 a nejvýše 30 minut. Počet nejvýše nula dává nulu. Běží při `at ≤ nyní < at + délka(počet)`; přesná rovnost konce už dovolí login. Budoucí uložený at se dočasně ignoruje, nesmaže se. Čísla jsou vlastní implementované výchozí hodnoty, nikoli zde doložené individuálně schválené číslo nebo doporučení výrobce.

<a id="dexcom-429-odklad"></a>

### Rozlišení příliš častého přihlašování (5. listopadu 2026)

Přihlašovací HTTP `429` nyní dostává samostatný kód `dexcom_429`, nikoli kód zámku. Čistá metoda [spustitOdklad](../reference/mobile/dexcom-prime-pozadi.md#symbol-26967a21e38f9f04) vrací true pro tento kód i pro původní odmítnutí a zámek. Přihlašovací větev proto dále zaznamenává počet a čas odkladu. Nový kód ale není součástí nezměněného getteru `odmitnuto`.

Je to změna spouštěcí podmínky a rozlišení výsledku, nikoli nový přezkum vzorce délky odkladu nebo jeho klinické či dodavatelské schválení. Ostatní textové signály klasifikátoru jsou původní datovaný kontext. HTTP `429` při samotném čtení nadále patří do původní cesty `dexcom_http_429`; její tělo se znovu neposuzuje.

Omezené aktuální čtení `zapisStavDexcomuPrimo` dokládá jen to, že větev zápisu `dexcomLoginFailedAt` je pod `v.odmitnuto`; nový kód `dexcom_429` do ní nevstoupí. Z toho nelze odvodit kontrolu všech alarmů, zastavování cyklu nebo odhlášení. Žádná skutečná session, preference, požadavek či zařízení se při tomto přezkumu nepoužily.

Jedno nacti dovolí nejvýše jeden login a dvě čtení. Login je jeden či dva HTTP POSTy. S cache se čte rovnou; po expired session lze zbývajícím loginem obnovit druhé čtení. Pokud právě provedený login ihned vyprší, další login rozpočet není. Jednotlivý HTTP await má limit 10 sekund; trezor, prefs a callback nemají tímto stanovenou celkovou mez. Odklad brání novému loginu, nikoli každému čtení cachované session.

Prefs klíče počtu a času epoch ms nemají identitu účtu nebo regionu. Read–modify–write není transakce; chyby zápisu/resetu se tlumí a mohou ponechat částečný stav. Chyba čtení dovolí login. Foreground auto re-login sdílený odklad čte po reload a má navíc svůj starší pětiminutový limit selhání. Po úspěšném loginu/connect resetuje sdílený stav operací unawaited; nejde o potvrzené okamžité dokončení ve všech izolátech.

<a id="normalizace-mereni"></a>
## Normalizace měření

**CALC-DEXCOM-BACKGROUND-READING-NORMALIZATION.** Query žádá 60 minut a maxCount 12; parser sám nezkracuje počet ani nestanoví nejstarší datum. Prázdné tělo vrátí [], neplatný JSON nebo jiný kořen než seznam null. Nevhodné položky se přeskočí.

1. Value musí být num. Nejprve se použije toInt, potom dělení společnou konstantou 18,0 mg/dL na 1 mmol/L.
2. Vyřadí se nekladné mg/dL; ponechá se výsledek v rozsahu 0,5 až 40,0 mmol/L včetně obou hranic. To není léčebné cílové pásmo.
3. WT se čte jako celočíselné ms nebo první podřetězec `Date((-?digits)`, bez požadavku na celý uzavřený vendor zápis. Milisekundy se celočíselně oříznou na sekundy a vrátí jako UTC ISO.
4. Bod ostře po nyní + 15 minut se vyřadí; rovnost parser pustí. Alarmová brána však nepustí žádný budoucí bod.
5. Mapa má sekundový klíč: poslední vstup ve stejné sekundě vyhraje. Výstup je sestupný, source=dexcom_share a idempotency_key=`dexcom_<sekundy>`.

Parser neprovádí další rounding na desetinu: 90,9 mg/dL se ořízne na 90 a dá 5,0 mmol/L. Přijaté celočíselné krajní hodnoty jsou 9 a 720 mg/dL. Catch obaluje jen JSON decode; příliš velký platný int WT může selhat při DateTime. Teprve celé nacti takovou výjimku mapuje podle typu. Samostatný parser nemá univerzální záruku návratu null.

## Alarmy, historie a diagnostika

Klient nemá DAO insert a neodesílá body backendu. Přímá hlavní řada má příznak, který přeskočí push, push heartbeat a mazání LLU zrcadla. Server může pro dohled/report číst Dexcom zvlášť. Přímý bod proto není potvrzení serverového zápisu ani doplnění místní historie.

acceptAlarmReading sdílí zdroj dexcom_share s foreground/server cestou a pustí jen přísně novější čas daného zdroje a žádnou budoucnost. Potom checkGlucoseAlarm odmítá bod s věkem v celých minutách nad nastaveným limitem ztráty signálu. Timestamp gate už před touto max-age kontrolou může zapsat. Preference zdroje a ostatní alarmové podmínky platí dál. Prefs nejsou atomický compare-and-set, takže nejde o důkaz právě jednoho zvuku ve všech soubězích.

Úspěšný fetch, doběhnutý cyklus, čas měření a push mají odlišné značky. Starý bod není nové měření. Tyto indikace nedokládají oprávnění Androidu, doručení, zvuk ani medicínskou platnost hodnoty.

| Kód | Význam a meze |
|---|---|
| dexcom_odmitnuto / dexcom_zamek | Rozpoznané odmítnutí nebo zámek loginu. Zapisuje se také první loginFailedAt, ne stále novější čas. |
| `dexcom_429` | Nově odlišené příliš časté přihlašování. Spouští odklad dalšího loginu, ale getter `odmitnuto` je pro něj false; není automaticky odmítnutím údajů. |
| dexcom_odklad / dexcom_ucet_zmenen | Konfigurační přeskočení loginu; čítač selhání se nezvyšuje, kód a čas se přesto uloží. |
| dexcom_sit | Timeout, IO nebo ClientException; není to automaticky špatné heslo. |
| dexcom_no_data | Žádný přijatý bod; samo neprokazuje výpadek fyzického senzoru. |
| dexcom_parse / dexcom_exception | Vadná odpověď nebo jiná typově klasifikovaná výjimka. |
| dexcom_relace / dexcom_http_N | Vyčerpaná obnova session nebo konkrétní neúspěšný HTTP status. |

_bgRecordFailure uloží kód a čas a může frontovat místní diagnostickou událost. Úspěšný serverový/LLU fallback kód přímého Dexcomu zachová přes clearError=false. Nový přímý úspěch odstraní loginFailedAt a pouze starý kód začínající dexcom_; nečistí libovolné jiné chyby. Zápisy jsou best effort, nikoli záruka evidence při poruše prefs.

Nastavení má pro kódy konkrétní popisky. Text „nemá za poslední hodinu žádné měření“ je však zjednodušení: parser mohl všechny položky vyřadit. Porovnávejte kód, čas měření a výsledek náhradní cesty. Všechny zdejší modelové příklady jsou ručně odvozené NOT_EXECUTED; při této revizi se nic nestahovalo, nepřihlašovalo ani nealarmovalo.
