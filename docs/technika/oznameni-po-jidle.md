# Od kontroly jídla k oznámení v telefonu

[Technická příručka](README.md) · [Uživatelský návod](../uzivatel/upozorneni.md) · [Serverové pravidlo](alerty-server.md) · [Reference mobilních funkcí](../reference/mobile/oznameni-po-jidle.md) · [Testy D1](../reference/mobile/oznameni-po-jidle-testy.md)

Server může k jídlu připravit upozornění. Telefon si je vyzvedne, rozhodne o opakování a opoždění, požádá Android o zobrazení a zapíše vlastní historii. Každý z těchto kroků má jiný význam: **vyhodnocené jídlo, rezervovaný pokus, uložená historie a serverové potvrzení nejsou důkazem skutečného doručení člověku**.

Tato kapitola popisuje pracovní zdrojový snímek včetně změny D1. Jeho vztah k sestavené a nasazené verzi určuje [evidence vydání](../zmeny/vydani.md). Samotná změna kanálu nedokládá aktualizaci již nainstalovaného telefonu.

## Cesta a vlastnictví stavu

```mermaid
sequenceDiagram
    participant S as Server: kontrola jídla
    participant P as Telefon: popředí nebo pozadí
    participant K as Místní předvolby
    participant A as Plugin oznámení
    participant H as Místní historie
    S->>S: Uloží výsledek kontroly
    P->>S: GET pending, nejvýše 20 položek
    S-->>P: ID jídla, úroveň, CGM a čas jídla
    P->>K: Obnoví předvolby a zkusí rezervovat ID
    alt ID ještě není rezervované
        P->>P: Určí opoždění a kanál
        P->>A: show, ID = 1000 + ID jídla
        A-->>P: Návrat nebo chyba pluginu
        P->>H: Zapíše historii po úspěšném návratu show
    else ID už je rezervované
        P->>P: Přeskočí zobrazení
    end
    P->>S: POST seen i po přeskočení rezervovaného ID
```

Diagram ukazuje běžný průchod. Pokud `show` nebo zápis historie vyhodí chybu, provádění k `seen` v daném průchodu nedojde. Příští průchod ale může už rezervované ID přeskočit a potvrdit serveru. Síťová chyba samotného `seen` se podle cesty zaznamená nebo potlačí; nezruší místní rezervaci.

`NotificationService` vzniká při sestavení závislostí, inicializuje plugin a kanály a je registrován jako singleton. `PostMealCheckService` dostane tento objekt, nastavení a API klienta. Doložený volající `drainPendingAlerts` je konec synchronizace v `SyncService`; komentář o obnovení aplikace sám nedokládá samostatný přímý callback. Pozadí má vlastní větev v `BackgroundCgmService._bgSyncCGM` a vlastní instanci pluginu. Obě cesty používají stejný výběr kanálu a klíče deduplikace.

## Jak se vybírá kanál

`PostMealKanal` obsahuje neměnná data: ID, název, popis, důležitost, prioritu a požadavek na vibrace při zobrazení. Funkce `postMealKanal` porovnává přesný řetězec; nerozhoduje podle nové hodnoty CGM a nenormalizuje velikost písmen.

| Úroveň z API | ID a název kanálu | Důležitost / priorita požadovaná aplikací | Vibrace v požadavku show |
|---|---|---|---|
| `hypo` | `post_meal_hypo` — Po jídle — hypoglykémie | high / high | Ano |
| `low` | `post_meal_low` — Po jídle — blíží se hypo | default / default | Ne |
| `high` a jiná hodnota | `post_meal_high` — Po jídle — vysoká glykémie | default / default | Ne |
| Opožděný záznam | `post_meal_late` — Po jídle — opožděné záznamy | low / low | Ne; výslovně i bez zvuku |

Prázdné a chybějící úrovně odfiltrují oba načítající průchody. Samotný helper by však i prázdný řetězec nebo `HYPO` přiřadil k `high`. Texty popisů kanálů obsahují pevné hodnoty 3,9, 4,5 a 10 mmol/L a údaj „2h“. Tyto popisy neprovádějí výpočet; skutečná serverová klasifikace může používat osobní horní práh a [okno 90–150 minut](alerty-server.md).

Popředí při inicializaci vytváří tři kanály přes `androidKanal`; obě cesty při zobrazení přebírají jejich ID, název, popis, důležitost, prioritu a `vibrace`. **Getter pro vytvoření kanálu však nepředává `enableVibration`.** V přečtené používané knihovně `flutter_local_notifications` 17.2.4 má tento parametr výchozí hodnotu true, stejně jako `playSound`. Vytvoření kanálu low/high tak žádá vibrace, zatímco jejich jednotlivé požadavky show je vypínají. Jde o doložený nesoulad parametrů, vedený k přezkoumání; skutečné vibrace po prvním vytvoření, aktualizaci a uživatelské změně kanálu nebyly na Androidu ověřeny. Dokumentace proto neslibuje tiché low/high ani automatickou opravu již existujících kanálů.

## Kdy je zpráva opožděná

**Pravidlo CALC-POSTMEAL-MOBILE-STALE:**

`opožděné = nyní > čas_jídla + 2 h 45 min + 30 min`.

Jde o hranici **3 hodin 15 minut od jídla**, s ostrým porovnáním. Přesně na hranici je zpráva ještě čerstvá; o milisekundu později už opožděná. API neposílá skutečný čas serverové kontroly, takže tento výpočet není změřeným zpožděním od kontroly. Chybějící nebo neparsovatelný čas se považuje za neznámé stáří a zprávu neztiší. Čas jídla v budoucnosti také nevyhoví podmínce opoždění.

Opožděný text říká, že jde jen o záznam a nikoli aktuální stav. Neobsahuje pokyn k záchranným sacharidům nebo korekci. Uvádí místní den a čas jídla, jméno jídla, kontrolní CGM a dostupnou související dávku. Označení dnes/včera/předevčírem vzniká z rozdílu místních půlnocí v celých 24hodinových úsecích; není zde zvláštní oprava přechodu letního času. Pozadí má při chybějícím CGM obecný opožděný text bez číselné hodnoty.

## Text, identita a historie se mezi cestami liší

| Vlastnost | Popředí | Pozadí, čerstvá zpráva |
|---|---|---|
| Tělo a titulek | Renderer podle přesné úrovně, kontrolní CGM a související dávky | Titulek vysoké glykémie při `level.toLowerCase().contains('high')`, jinak obecná kontrola; tělo jméno jídla a případně CGM |
| Payload | `kind: post_meal`, ID jídla a ID historie | `kind: info` a ID historie |
| Typ místní historie | Skutečný `post_meal_hypo/low/high` | Nadále `cgm_foreground` |
| Kanál zobrazení | Výběr `postMealKanal` | Tentýž výběr `postMealKanal` |

Opožděná větev má v obou cestách kanál a historii `post_meal_late` a payload `post_meal`. Typ `cgm_foreground` v historii čerstvé zprávy z pozadí proto sám nedokládá použití stejnojmenného systémového kanálu. Změna D1 sjednocuje kanály; nesjednocuje všechny texty, payloady ani typy historie.

Čerstvý renderer popředí důvěřuje úrovni ze serveru. Pro hypo vypíše text se záchrannými sacharidy, pro low sledování trendu a pro high či neznámou úroveň text o CGM nad 10 a zvážení korekce. Tady se **znovu neporovnává číslo CGM s prahem**. Uvedené věty jsou popisem textu aplikace, nikoli nezávislým léčebným doporučením této příručky. Nesoulad osobního prahu a pevného textu se nesmí vysvětlovat jako nové měření nebo nový výpočet dávky.

Časový údaj čerstvého high vychází z celých minut od jídla dělených 60; bez času používá 2,0 h. Pravidlo celého čísla od 10 hodin se v čerstvé zprávě neuplatní, protože zpráva starší než 3 h 15 min je už opožděná. CGM i dávku zaokrouhluje na jedno desetinné místo, chybějící dávku píše jako otazník. Pozadí čerstvou zprávu tímto rendererem nesestavuje; používá pevný titulek a tělo `TextyAlarmu.poJidleTelo`, které píše glykémii s čárkou.

<a id="cisla-v-textu"></a>
### Desetinná čárka v textu

| Část textu | Vydané APK 1.41.0+55 | Současný kód repozitáře |
|---|---|---|
| Čerstvá zpráva z popředí: CGM, dávka, hodiny | Tečka, například „CGM 3.1“, „Dali jste 6.5 U“, „2.5h“ | Čárka: „CGM 3,1“, „Dali jste 6,5 U“, „2,5h“ |
| Opožděný záznam s CGM, popředí i pozadí | CGM s čárkou, dávka s tečkou: „CGM 4,2 mmol/L (dávka 6.0 U)“ | Obojí s čárkou: „CGM 4,2 mmol/L (dávka 6,0 U)“ |
| Čerstvá zpráva z pozadí | Čárka z `TextyAlarmu.poJidleTelo` | Beze změny |

Změnu přinesl commit `5ce11cc20` v současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../zmeny/vydani.md)). Renderer po stejném zaokrouhlení `toStringAsFixed` nahradí tečku čárkou. Text zůstává pevně česky, takže čárku vidí i uživatel s angličtinou nebo slovenštinou. Rozhodnutí o opoždění, výběr kanálu, ID oznámení, payload, rezervace `postmeal_notified_<ID_jídla>`, pořadí show a historie, log ani potvrzení `seen` se nemění; těla ostatních funkcí kontroly po jídle v obou cestách jsou bajtově shodná s vydaným APK. Náhrada znaku v řetězci nevyhazuje výjimku, a proto nepřidává možnost, že by po rezervaci zpráva nebyla zobrazena. Do místní historie se ukládá stejný text jako do oznámení. Projekt uvádí upravené očekávání v `notifikace_v1_2026_09_25_test.dart` a nový test [`run5_nal_n10_kolo3_2026_10_31_test.dart`](../reference/testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-91c0c5c63f8d0d4e) včetně hraničních vstupů; jde o tvrzení projektu, dokumentace testy nespouštěla.

## Deduplikace a opakování po chybě

**Pravidlo STATE-POSTMEAL-MOBILE-CLAIM:** před zobrazením se zapisuje čas v milisekundách pod `postmeal_notified_<ID_jídla>`. Platnost je 24 hodin. Pomocník nejprve odstraní klíče s tímto prefixem, jejichž stáří je přísně větší než 24 hodin. Následně existující vlastní klíč ve stáří nejvýše 24 hodin odmítne; rovnost ještě blokuje. Budoucí čas také blokuje. Ostatních klíčů se úklid nedotýká.

Klíč neobsahuje účet, úroveň ani generaci přihlášení. Tato vlastnost sama neurčuje, zda se mohou dvě skutečná serverová ID střetnout; identita události má vlastní serverový kontrakt. Pomocník neprovádí ověření účtu ani sám neobnovuje předvolby. Popředí volá reload před každým pokusem, pozadí jednou před dávkou položek.

Tři doložené meze:

1. **Rezervace není potvrzením zobrazení.** Když následný plugin vyhodí chybu, značka zůstane. Bez další změny může další pokus po dobu její platnosti přeskočit i nezobrazenou zprávu. Selže-li až historie, požadavek show už proběhl, ale funkce přesto nedojde k návratu true.
2. **Čtení a zápis netvoří atomický zámek.** V řízeném proložení dvou původních volání před dokončením zápisu obě vrátí true. Stejné číselné ID oznámení je další mechanismus proti dvěma dlaždicím; neprokazuje jediné zavolání pluginu, jediný zvuk nebo jediný záznam historie.
3. **Výsledek zápisu se neověřuje.** Pokud `setInt` vrátí false bez výjimky, helper přesto vrátí true. Selhání zápisu a úspěšná rezervace tedy mají pro volajícího stejný návrat.

První dvě meze byly reprodukovány nad původními těly s paměťovými závislostmi. Nejde o pozorovaný incident na telefonu ani o plnou reprodukci souběhu dvou izolátů a jejich cache.

## Načítání v popředí

`PostMealCheckService.drainPendingAlerts` odmítne již běžící průchod a další pokus dříve než za pět minut od poslední úspěšné odpovědi pending. Stav je pouze v instanci, restart jej obnoví. Dotaz na zapnutí kontroly proběhne před nastavením `_pollInFlight`; kolem tohoto čekání není druhé ověření zámku. Čtení zapnutí je také před blokem try/finally, takže jeho výjimku musí řešit volající.

Zapnutá cesta nejprve zkusí odeslat čekající osobní práh přes `/profile`. Chyba tohoto kroku se potlačí a pending pokračuje. Neexistuje zde vlastní timeout pěti minut: pět minut je omezení frekvence, zatímco síťový timeout přísluší API klientu. Po úspěšném pending se `_lastPoll` uloží ještě před zpracováním jednotlivých položek; i pozdější chyba položky tak může odložit další pokus.

Položka musí být mapou s celočíselným ID a neprázdnou řetězcovou úrovní. Nevhodný typ pole může vyhodit chybu a ukončit zbytek dávky. Chybějící CGM zde dostane 0,0 mmol/L, zatímco pozadí jej ponechává chybějící. Jde o již evidované omezení vstupu, nikoli důkaz naměřené nuly.

Při návratu true ze zobrazení se odešle log `post_meal_<level>` s časem nyní v UTC, CGM, případným pevným prahem 3,9/4,5/10 a údaji jídla. Tento pomocný práh pro high se nečte z osobního profilu. Opoždění se pro log znovu vyhodnotí v aktuálním čase a zapíše jako `extra.delivered_late`. Chyba logu nebrání pokusu o seen. Výjimka Dio při seen se zaznamená a pokračuje další položka; jiná výjimka dopadne do vnější obsluhy a zbytek dávky ukončí. Finally zruší `_pollInFlight`.

## Načítání na pozadí

Větev vyžaduje dostupný přístupový token serveru (`backendToken != null`) a zapnutý `post_meal_check_enabled` s výchozí hodnotou true; bez tokenu se v daném průchodu pending nenačte ani nepotvrdí. GET pending má limit 20 a timeout 10 sekund; zpracovává pouze odpověď 200 se seznamem. ID převádí z `num` na `int`, úroveň musí být neprázdný řetězec. Neznámé položky přeskočí, ale chyba typu uvnitř platné mapy může ukončit celý průchod.

Čerstvé zobrazení deleguje na `_showPostMealNotification`; opožděné sestaví samostatnou tichou větev. Po zobrazení se provozní log spouští bez čekání. U opožděné zprávy používá `extra.stale`, což není stejný klíč jako `delivered_late` v popředí. Pro interpretaci zpětných statistik je nutné ověřit i [příjem a vyhodnocení logu](../medicina/zpetne-vysledky.md). POST seen má timeout osm sekund; chyba se potlačí. Obecná vnější obsluha zachytí chybu celého post-meal průchodu.

## Další odpovědnosti NotificationService

Stejná služba inicializuje také kanály Glucose Alerts, Léčba hypoglykémie, Nemocenský režim, připomínky tlaku, náplně, jehly a dávky. Inicializace pouze připravuje plugin a kanály; neprovádí sama pravidelné plánování těchto připomínek ani nedokládá udělení oprávnění. Přesné funkce mají [vlastní karty](../reference/mobile/oznameni-po-jidle.md).

`checkGlucoseReading` je doložený vstup z `MockCgmDriver`: textové trendy převádí na 0,25 / 0,10 / 0 / −0,10 / −0,25 mmol/L/min a předává jedinému evaluátoru na pozadí. Neznámý trend předá jako null. Tato cesta nepředává čas ani identitu zdroje; nelze ji vydávat za ověření čerstvosti skutečného CGM.

Metody `showRescuePrompt` a `showSickDayAlert` mají místní paměťové omezení opakování 60 minut a 12 hodin. Značku nastaví po úspěšném show a před historií. V prohledaném vlastním mobilním kódu nebyl nalezen jejich volající; jejich existence není dokladem zapojení této konkrétní implementace. Živé alarmy a jiné cesty se vyhodnocují samostatně.

Oba top-level obslužné body klepnutí předávají payload a actionId do `handleNotificationTap`; nečekají na dokončení vráceného Future. Jádro přijme pouze JSON mapu, uloží čekající otevření do historie a poté případně řeší historické akční tlačítko. Chybné JSON ignoruje. Chyby zpracování starého tlačítka zachytí, ale zápis čekajícího otevření před tímto blokem může selhat mimo něj. Samo jádro nevytváří dávku, nemění náplň ani neotevírá obrazovku; předání UI a obsluha připomínky jsou samostatné odpovědnosti.

## Rozsah ověření

37 izolovaných kontrol vykonalo původní definice kanálů, renderer, rozhodnutí o opoždění, rezervaci, popřední show a nový helper show na pozadí. Preference, plugin a historie byly výslovné paměťové náhrady. Kontroly zachycují hranici 3 h 15 min, pořadí show/historie, odlišné typy historie, opakování a řízený souběh. Parametry knihovny pro vytvoření kanálu byly přečteny v používané verzi a odpovídající výchozí hodnoty byly použity v náhradě; samotná knihovna ani Android tím vykonány nebyly.

Celá služba načítání, inicializace, obsluhy klepnutí a původní čtyři testy D1 byly přezkoumány proti zdroji. Tato kapitola je nevykazuje jako nově spuštěnou Flutter sadu ani jako průchod skutečným zařízením. Osm již popsaných funkcí pozadí má oproti předešlému snímku shodné tokeny i metadata. Celá rozsáhlá služba pozadí zatím nemá dokončenou významovou referenci.
