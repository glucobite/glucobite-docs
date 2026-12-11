# Historie oznámení a předání klepnutí

[Uživatelský postup](../uzivatel/upozorneni.md#historie-a-klepnutí-na-oznámení) · [Reference centra](../reference/mobile/historie-a-klepnuti.md) · [Plánovač](presne-budiky.md) · [Úklid účtu](uklid-uctu.md) · [Platnost vydání](../zmeny/vydani.md)

NotificationCenter propojuje tři různé věci: požadovaný rozbalitelný text v liště Androidu, místní archiv textů a předání klepnutí do aplikace. Samo nerozhoduje o glykémii ani nezobrazuje systémové oznámení. Pravidlo vyhodnotí příslušná služba, její gateway zavolá show či schedule a teprve záznam record doplní historii. Nalezený řádek proto nepotvrzuje zvuk, přečtení ani podání inzulinu. Zvláštní typ db_quarantine_expired dokonce zaznamenává úklid záložní kopie databáze bez zobrazeného oznámení.

Přezkum z 23. října 2026 doplňuje 25 zbývajících významových karet; tři již dříve popsané definice směrování zůstávají v původní referenci. Celek má 28 dohledatelných definic. Nových 77 kontrol vykonalo celý původní modul s výslovnými RAM náhradami vnějších služeb, ne skutečný Android. Identifikátory zdrojů a důkazy jsou ve společné interní evidenci.

## Od zobrazení po přečtení

```mermaid
flowchart TD
  R[Pravidlo upozornění] --> I[newId a payloadFor]
  I --> S[Gateway: show nebo naplánování]
  S --> H[record: místní historie]
  S --> T[Uživatel klepne na oznámení]
  T --> P[Handler: markPendingOpen]
  C[Spuštění klepnutím: captureLaunchDetails] --> P
  P --> K[Poslední čekající klepnutí v preferencích]
  K --> U[MainScaffold: consumePendingTap]
  U --> D{Platný text nebo cíl?}
  D -->|Cíl| N[Otevření příslušné stránky]
  D -->|Jen text| V[Dialog historie]
  D -->|Chybí nebo chyba| X[Bez dialogu a bez navigace]
```

Šipka ze show do record je smlouva volajícího, nikoli atomická transakce. Některé časované cesty zapisují historii až při dorovnávání doručení. Centrum nedokáže z pořadí vlastních volání odvodit, zda Android obsah opravdu ukázal. [Denní doručení](cgm-pripominky-a-kontroly.md) a [kontrola po jídle](oznameni-po-jidle.md) vysvětlují konkrétní pořadí těchto cest.

<a id="historie"></a>
## Místní archiv, identita a délka textu

**Výpočtová identita:** `CALC-NOTIF-HISTORY-STORE` — Místní JSON archiv, textový ořez a chyby čtení.

Historie je JSON seznam v SharedPreferences pod notif_history_v1. Není to Drift tabulka ani serverový notification_log. Každý řádek má krátké klíče:

| Klíč | Význam a typ |
|---|---|
| i | String identity historie; ne ID účtu |
| t | Epochové milisekundy času zápisu podle hodin telefonu |
| y | Logický typ nebo ID kanálu jako String |
| h / b | Titulek a tělo jako String |
| p | Volitelný raw payload jako String; při null se pole vynechá |

newId skládá epochové mikrosekundy a per-isolate čítač modulo 65536. Je synchronní a nepotřebuje úložiště, aby mohl být použit ještě před show. Není to globální registr unikátnosti: jiné isolaty mají vlastní čítače a čas telefonu se může změnit. payloadFor vytvoří novou JSON mapu, zachová ostatní pole a přepíše histId. Tím se žádná historie ještě nezapisuje.

_recordInner získá preference, reloadne je, načte mapy a vloží nový řádek na začátek. Přesáhne-li seznam 80 řádků, odstraní zbytek. Neřadí podle timestampu a neodstraňuje shodná ID. Z tohoto pořadí vzniká běžné zobrazení „nejnovější první“; samotný load přijatý seznam znovu netřídí ani nezkracuje.

Titulek i tělo ukládané přes record mají mez 1000 UTF-16 jednotek. Při překročení se uloží prvních 1000 a výpustka, tedy délka 1001. Může se rozdělit doplňkový Unicode znak nebo složený znak; nejde o1000 celých lidských znaků. Raw payload se neomezuje. bigText původní titulek/tělo nezkracuje, takže systémové oznámení může obsahovat delší text než místní historie. „Plný text“ v názvu funkce proto znamená dostupný uložený text, nikoli neomezený archiv původního obsahu.

fromJson odmítne řádek vrácením null jen při chybějícím nebo nesprávně typovaném i/t. Čas typu num převede toInt. Volitelné y/h/b používají String? a při null prázdný řetězec; p používá String?. Chybný typ těchto polí vyhodí. Load má jeden společný catch a při takové chybě vrátí prázdný seznam včetně skrytí ostatních platných řádků. Úložiště se tím nemaže. Nový record staré mapy nevaliduje, a proto sám chybný řádek nemusí opravit.

<a id="zapis-a-soubeh"></a>
## Zápis, timeout, výmaz a souběh

Record obalí celé _recordInner původním 3s Future.timeout a pohltí výjimku. Volající dostane Future\<void>, nikoli doručenku či bool trvalého uložení. Návratové false ze setString se neověřuje. Syntetická kontrola používá oddělenou cache a vybraný neúspěšný perzistentní výsledek; neodvozuje z toho chování konkrétní poruchy úložiště Androidu.

Timeout ukončuje čekání wrapperu, neruší rozpracovaný Future. V kontrolovaném případu původní 3s skutečně uplynuly při zadrženém získání preferencí. Následoval clear a teprve potom dokončení původního získání preferencí; dřívější record následně zapsal řádek. Samotné vyprázdnění historie proto není zrušením již běžících nebo budoucích zápisů.

Clear odstraňuje pouze notif_history_v1. Nemaže pending klíče, systémovou lištu, měření, dávky nebo serverové logy. Chyby pohltí a bool výmazu neověřuje. Historická stránka po potvrzení zavolá clear a znovu load; nulový seznam může současně znamenat chybu čtení, proto není univerzálním potvrzením fyzického výmazu.

Reload před read-modify-write není zámek. Tři samostatné původní zápisy s nezávislými RAM cache nad společným řízeným úložištěm mohly přečíst stejný základ a poslední zápis ponechal jen jeden ze tří nových řádků. To ukazuje, že komentář o možné ztrátě jednoho řádku není obecný horní limit ztráty. Nejde o měření četnosti závodů skutečných isolatů.

<a id="cekajici-klepnuti"></a>
## Jeden čekající slot a jeho spotřebování

**Výpočtová identita:** `CALC-NOTIF-TAP-STATE` — Čekající klepnutí, pořadí odstranění a desetiminutová platnost.

| Klíč | Obsah |
|---|---|
| notif_pending_open_id | histId; při routě bez historie prázdný String |
| notif_pending_open_payload | Raw payload, pouze pokud je známý navigační cíl |
| notif_pending_open_ts | Epochové milisekundy přijetí klepnutí |

MarkPendingOpen přijímá již získané prefs. Zapíše jen klepnutí s neprázdným histId nebo rozpoznanou routou. Zápisy ID, payloadu a času probíhají postupně bez transakce; po jejich dokončení zvýší per-isolate pendingOpenSignal. Při výjimce může zůstat částečný stav. Ignorované false může naopak dovolit signál i bez zvoleného trvalého zápisu. Nové klepnutí přepisuje jediné místo, není to fronta všech klepnutí.

ConsumePendingTap postupuje v tomto pořadí:

1. Získá a reloadne prefs, přečte ID a payload. Pokud jsou oba null/prázdné, vrátí null; samotný zbylý timestamp v této větvi neodstraňuje.
2. Přečte čas, při chybějícím použije 0. Odstraní ID, čas i payload. Návratové bool neověřuje.
3. Odmítne ts <= 0 nebo stáří přísně nad 10 minut. Přesně 10 minut ještě přijme; kladný budoucí čas nemá samostatnou odmítací větev.
4. Při neprázdném ID zavolá load a hledá první shodný řádek. HistId se nikde neověřuje jako globálně unikátní.
5. Zvolí raw payload pomocí `pendingPayload ?? entry.payload`, načte současnou volbu Po aplikaci a zkusí cíl. Teprve při chybějícím cíli použije kompatibilní typ pizza_effect_reminder.
6. Pokud chybí řádek i cíl, vrátí null. Jinak vrátí PendingNotifTap s volitelným řádkem, cílem a penId ze stejného zvoleného payloadu.

Prázdný, ale nenull pending payload zastaví fallback na historický payload. Záznam i cíl mohou být nezávisle null. Celý průchod má catch na null, ale odstraněné pending údaje se neobnovují při chybě load, parsování nebo pozdějšího UI. Neúspěšný bool odstranění může po dalším reload naopak dovolit opakované vyzvednutí. Nejde o atomické „právě jednou“ předání.

Starší consumePending vrací jen entry z téhož průchodu. Spotřebuje proto také routu bez historie, i když vrátí null. Současný MainScaffold používá širší consumePendingTap.

<a id="cile-a-start"></a>
## Cíle, běžící aplikace a nový start

**Výpočtové identity:** `CALC-NOTIF-TAP-ROUTE` — Cíl podle payloadu, současné NFC volby a starší pizza větve; `CALC-NOTIF-LAUNCH-ONCE` — Jednorázové převzetí spouštěcího oznámení.

| kind nebo kompatibilní větev | Výsledek směrování |
|---|---|
| insulin_dose | Zápis dávky; při současném doseAfter=nfc nabídka NFC skenu |
| insulin_low / insulin_needle | Společná stránka per |
| pizza_effect | Zápis dávky bez předvyplnění čísla a bez vlivu NFC volby |
| prihlaseni | Přihlášení; UI ještě ověří, že odhlášení stále trvá |
| Typ historie pizza_effect_reminder bez rozpoznané routy | Zápis dávky jako podpora dřívějšího buildu |
| Ostatní | Dostupný historický text; bez nalezeného řádku žádný detail |

_field a histIdFromPayload přijímají jen textové hodnoty; číslo se na String nepřevádí. PenId se přenáší v PendingNotifTap, ale současná navigace MainScaffold jej nepoužívá pro automatické otevření konkrétního pera. Otevření stránky nic nezapisuje za člověka. Obsluha historických akčních tlačítek v NotificationService má vlastní pravidla a není celá vykonaná tímto testem centra.

MainScaffold naslouchá pendingOpenSignal v popředí a při návratu aplikace do popředí volá vyzvednutí. Po prvním snímku nového shellu zavolá captureLaunchDetails a potom stejný průchod. Souběžné vyvolání na tomto State omezuje _notifBusy; po vyzvednutí se ještě ověřuje mounted. Ztracený State však spotřebované klepnutí nevrací. Tyto UI vazby byly přečtené ve zdroji, bez nového Flutter renderu.

CaptureLaunchDetails nastaví per-isolate _launchDetailsChecked před dotazem pluginu. Při null, neoznámeném startu nebo chybě proto znovu nezkouší dotaz až do nového isolatu/procesu. Syntetický test doložil, že změna RAM pluginu na úspěch po prvním selhání už druhé volání nespustí. Není to zjištěný výpadek konkrétního telefonu.

LabelForType používá pevné české štítky. Stejný historický typ se může lišit od systémového kanálu skutečného show; například stará kontrola po jídle může používat jiný tichý kanál. Z historického štítku nelze rekonstruovat aktuální nastavení zvuku Androidu.

<a id="ucet"></a>
## Hranice účtu

Řádky centra ani pending slot neobsahují vlastníka nebo generaci účtu. Centrum samo nepřijímá přihlašovací kontext. Současný AccountSwitchCleanup neuvádí žádný ze čtyř výše uvedených klíčů ani odpovídající prefix; volání NotificationCenter.clear je ve zdroji mobilu doložené pouze z potvrzení výmazu historie. Plošné prefs.clear v běhové aplikaci nebylo nalezeno. Z tohoto úklidu proto nelze vyvozovat odstranění textů nebo pending klepnutí předchozího člověka.

Jde o zdrojově doloženou chybějící vazbu, nikoli o nově vykonaný průchod skutečné změny účtu. Při sdílení telefonu se místní historie nesmí automaticky považovat za výhradní historii nynějšího účtu. [Podrobný úklid účtu](uklid-uctu.md) má samostatné důkazy a limity. Aplikace v rámci dokumentování nebyla měněna.

## Důkazy a jejich meze

77/77 nových případů vykonalo původní celý modul. Pokryly JSON a typy,80řádkový limit, duplicitní ID, hranici ořezu a UTF-16, původní 3s timeout a pozdější dokončení, oddělené cache, partial/false zápisy,10min TTL včetně rovnosti a budoucího času, směrování, kompatibilní obal, všechny štítky a jednorázový launch dotaz. Řízený now dovolil přesné časové příklady; epochové konstruktory delegovaly do Dart core. Náhrady prefs, pluginu, notifieru a stylu jsou výslovné součásti důkazu.

Tři starší karty tapTargetFor, _field a NotifTapTarget se nepočítají znovu. Starší podpůrné běhy newId/bigText/payloadFor/record zůstávají původními výsledky a nepřičítají se podruhé; nové případy mají jiné samostatné scénáře celého modulu. Třídy jako odpovědnosti a prázdný soukromý konstruktor jsou označené jako zdrojový rozbor, nikoli vykonané nativní úlohy.

Nebyl použit skutečný účet, preference, síť, OS notifikace, zvuk, telefon nebo zdravotní data. Samostatné UI, skutečný cold start, více isolatů a klinické použití nejsou touto kapitolou převzaté. Výsledek slouží k přesnému výkladu současného kódu.
