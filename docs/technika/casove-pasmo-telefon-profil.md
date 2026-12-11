# Časové pásmo telefonu, profilu a čtení Libre

[Technická příručka](README.md) · [Všech 39 jednotek služby a dialog](../reference/mobile/synchronizace-casoveho-pasma.md) · [Hlavní rámec aplikace](hlavni-ramec-a-akce.md) · [Profil](../uzivatel/karta-pacienta.md) · [Návod: změna pásma](../uzivatel/zmena-casoveho-pasma.md)

**Časový kontext (5. listopadu 2026):** [Přijatá evidence vydání](../zmeny/vydani.md#run5-nenasazeno) dokládá backend 1.53.0 a majitelem hlášenou instalaci APK 1.42.0+56 z 1. listopadu; od 4. listopadu backend 1.54.0 a hlášenou instalaci APK 1.43.0+57. Případné zmínky o APK 1.41.0+55 a backendu 1.52.0 označují starší srovnávací stavy. Datum a rozsah původního zdrojového přezkumu zůstávají zachované. Doklad instalace nepotvrzuje všechny popsané větve, zařízení ani nasazení pozdějšího pracovního stromu run7.

Telefon potřebuje časové pásmo pro místní plánování připomínek. Server má samostatnou hodnotu v profilu účtu. Služba `TimezoneSyncService` místní zónu určuje z pásma hlášeného Androidem, jinak odhadem z offsetů systému, a při vhodné příležitosti ji posílá do profilu. Další zrcadlo slouží k převodu naivního času Abbott/Libre. Tyto tři hodnoty nemusejí být po každém pokusu shodné. Když se pásmo telefonu liší od pásma naposledy potvrzeného serverem, aplikace o tom uživatele [informuje dialogem](#upozorneni-na-zmenu-pasma); žádný poměr ani nastavení dávky přitom nemění.

**Platnost a kontrola:** implementace startu a návratu přihlášeného hlavního rámce v revizi zdroje `1d4fc0e2` (31. října 2026). Upozornění na změnu pásma (od `7542ac8a`), pásmo z Androidu s radou k restartu (od `1d4fc0e2`) a tiché převzetí pásma se stejným posunem (od `1e4d0536`) jsou popsané pro přezkoumaný kód run5; starší APK 1.41.0+55 je nemá. Verzi 1.42.0+56 má podle evidence druhé sestavení z 31. října ve 20:52 z revize `d196d863`, která tyto commity obsahuje; přijatá listopadová chronologie doplňuje majitelem hlášenou instalaci tohoto sestavení 1. listopadu v 08:35. Celý zdroj, historie a konkrétní knihovní kontrakty byly při tomto přezkumu přečtené; příklady jsou ručně odvozené, `NOT_EXECUTED`. Zde neproběhla změna systémových hodin, let do jiného pásma, přihlášení, HTTP ani skutečný průchod telefonem. Stav sestavení a nasazení je v [evidenci vydání](../zmeny/vydani.md#run5-nenasazeno).

## Čtyři různé informace

| Hodnota | Vlastník a význam | Co nepotvrzuje |
|---|---|---|
| `detectedTimeZone` / `_detected` | Paměť služby: poslední detekce, včetně neúspěšného `null`. | Aktuální odpověď serveru. |
| `tz.local` | Globální stav knihovny v daném isolátu, používaný místním časováním. | Profil serveru ani obsah jiného isolátu. |
| `profile_timezone_synced` | SharedPreferences: poslední název, který přesně odpovídal vrácenému názvu z PUT. | Že stejnou hodnotu má právě aktuální účet na serveru. |
| `cgm_libre_tz` | SharedPreferences: zrcadlo pro naivní Abbott timestampy; čtou jej popřední i pozadní cesty Libre. | Úspěšnou detekci zařízení, příjem nových dat nebo jejich správnost. |

Prázdná detekce neposílá do serveru ani `null`, ani náhradní Prahu. Serverový profil se tímto pokusem nemění. Jeho vlastní fallback se musí posoudit u konkrétního spotřebitele; z výsledku `detectionFailed` nelze vyčíst aktuální uložené pásmo.

## Kdy služba pracuje

Při `main()` proběhne synchronní `initAtStartup()` před částmi plánujícími notifikace. Detektor nastavuje místní knihovní stav, do profilu ještě neposílá; pásmo z Androidu v tu chvíli ještě není načtené, takže rozhoduje jen otisk offsetů. Pozdější startovní microtask čeká na přítomnost auth tokenu; při jejím nalezení spustí `syncAtStartup()` bez společného čekání s dalšími obnovami. Tato metoda se nejprve zeptá Androidu na pásmo; při úspěchu detekci zopakuje (nový neúspěch nepřepíše starší výsledek), jinak použije uloženou detekci.

`MainScaffold.didChangeAppLifecycleState` volá při `resumed` bez čekání `syncOnResume()` a hned potom nabídne případné nepotvrzené upozornění. Služba se při každém návratu zeptá Androidu na pásmo, kontrolu časově omezí (kromě změny id z Androidu) a při dovoleném pokusu znovu detekuje. Samotných pět minut není plánovaný budík: po uplynutí musí přijít další volání. Tato služba nemá periodický timer ani vlastní síťový retry.

```mermaid
sequenceDiagram
  participant OS as Telefon a lifecycle
  participant TZ as TimezoneSyncService
  participant P as Místní preference
  participant API as Profil účtu na serveru
  OS->>TZ: start: initAtStartup()
  TZ->>TZ: detekce a místní tz.local
  OS->>TZ: nalezený token nebo resumed
  TZ->>TZ: při resumed nejprve časová brzda a nová detekce
  TZ->>P: přečti poslední potvrzený název
  TZ->>P: neprázdnou cache zrcadli do cgm_libre_tz
  alt cache se rovná návrhu
    TZ-->>OS: unchanged bez nové odpovědi serveru
  else odlišná cache
    alt stejný posun teď, 15. 1. a 15. 7.
      TZ->>P: smaž čekající upozornění
    else jiný posun nebo neznámé pásmo
      TZ->>P: neprázdnou cache zapiš jako čekající upozornění odkud → kam
      TZ-->>OS: signál dialogu změny pásma
    end
    TZ->>API: PUT timezone jen při auth callback true
    API-->>TZ: mapa s timezone nebo chyba
    TZ->>P: neprázdnou vrácenou hodnotu zrcadli
    alt přesná shoda odpovědi s návrhem
      TZ->>P: zapiš potvrzovací cache
      TZ-->>OS: sent
    else jiné nebo chybějící potvrzení
      TZ-->>OS: notConfirmed
    end
  end
```

Chybějící detekce skončí ještě před čtením preferencí. Odlišná cache při záporném auth výsledku skončí bez PUT. Zachycená výjimka vrací `failed`; předchozí dokončené účinky se společnou transakcí nevracejí.

<a id="otisk-offsetu"></a>
## Otisk offsetů

**CALC-TIMEZONE-OFFSET-FINGERPRINT.** Detektor inicializuje zabalenou databázi a vybere tři sondy: dodané `now` nebo aktuální čas a místní 15. leden a 15. červenec ve 12 hodin téhož roku. Z každé vezme její vlastní `timeZoneOffset`. U kandidáta vytvoří `TZDateTime` se stejným rokem, měsícem, dnem a hodinou a porovná offsety v pořadí. Minuty a sekundy do kandidáta nepřenáší.

Není-li přijato [pásmo z Androidu](#pasmo-z-androidu), zkouší se jako první `Europe/Prague`, potom `Europe/Bratislava`, potom pořadí zón v databázi. První úplná shoda vyhraje. Nejde o GPS ani jednoznačné určení místa. Stejný otisk tří sond neprokazuje totožná pravidla v celé historii. Injektovaný UTC čas má pro svou sondu nulový offset, zatímco lednová a červencová `DateTime` vznikají jako místní.

<a id="pasmo-z-androidu"></a>
**Pásmo z Androidu.** Před otiskem se detektor podívá na poslední pásmo hlášené Androidem (kanál `com.glucobite/util`, metoda `timeZoneId`, hodnoty `TimeZone.getDefault()` a jeho aktuální posun). Id přijme, když je v databázi knihovny a sedí buď otisk všech tří sond, nebo jeho posun v daném okamžiku s posunem hlášeným Androidem. Druhá podmínka platí i tehdy, když aplikace po změně pásma za běhu ještě drží starý posun procesu. Neznámé id, iOS, test nebo starší sestavení vedou na otisk. Následkem je skutečný název pásma (America/New_York místo první zóny se stejnými pravidly), ale také to, že telefon nastavený například na Europe/Bratislava se už nehlásí jako Europe/Prague. Stejně tak se nově rozliší cesta mezi zeměmi se stejnými pravidly (například Europe/Prague → Europe/Vienna). Od revize `1e4d0536` takovou změnu jen názvu služba dialogem neohlašuje (viz [upozornění](#upozorneni-na-zmenu-pasma)); nový název ale do profilu odešle. Komentář v hlavičce zdroje, podle něhož se sousední zóny detekují jako Praha, tak platí už jen pro detekci otiskem.

`setLocal=true` výslovně nastaví nalezenou zónu; bez shody nastaví UTC a vrátí `null`. Parametr `false` vynechá tato výslovná nastavení, ale knihovní inicializace sama nastavuje `tz.local` na UTC. Nelze jej proto popsat jako záruku zachování dřívější místní zóny. V revizi `1d4fc0e2` databázi inicializovaly při každém volání také `posunPasemMinut` a `pasmaSeStejnymPosunem`, takže po načtení uloženého upozornění nebo po `_sync` s odlišným názvem pásma zůstalo `tz.local` UTC až do další detekce. Od K-R5V-1 (revize `5b19dbe7`, 3. 11. 2026; ve vydaném APK 1.44.0+58 i v APK 1.46.0+60) volají detektor i obě funkce `zajistiDatabaziPasem`, který databázi načte jen při prvním použití v procesu; na UTC přepne `tz.local` jen toto první načtení, další volání ho nemění. V přečteném kódu aplikace se `tz.local` používá jen v diagnostických testech připomínky dávky, kde se plánovaný okamžik nemění; alarmy CGM tento stav nepoužívají. Jde o zdrojově odvozený nález FIND-D3-935 (mechanismus nezávisle potvrdil i peer), nic se nespouštělo. Vnější výjimka vrátí `null` bez záruky provedení závěrečného výslovného fallbacku.

<a id="brzda-navratu"></a>
## Brzda návratu

**CALC-TIMEZONE-RESUME-THROTTLE.** Výchozí interval je pět minut, konstruktorem jej lze nahradit bez validace kladnosti. Pokud existuje `last` a `now.difference(last) < interval`, výsledek je `throttled`; neproběhne ani detekce. Přesná rovnost intervalu už další kontrolu dovoluje.

Před brzdou se služba zeptá Androidu na pásmo. Liší-li se jeho id od id při minulé kontrole, brzda se přeskočí, protože jde o skutečnou změnu pásma za běhu. Čas kontroly se uloží až po tomto dotazu, ale před detekcí. Dva téměř současné návraty tak mohou brzdou projít oba. Neúspěšný pokus čas nemaže. Vrácení systémových hodin může způsobit záporný rozdíl, který také splní brzdu. Startovní detekce tento čas nevyplňuje, proto první návrat není sám o sobě omezen časem startu. Startovní `_sync` se s návratovou cestou přesto může překrýt; nejde o vzájemný zámek všech synchronizací.

<a id="potvrzeni-profilu"></a>
## Potvrzení profilu

**CALC-TIMEZONE-PROFILE-CONFIRMATION.** `_sync` nejdříve odmítne `null` nebo prázdný název. Potom přečte `profile_timezone_synced`. Neprázdnou hodnotu zrcadlí do `cgm_libre_tz` ještě před auth kontrolou. Je-li cache přesně rovna návrhu, vrátí `unchanged` bez auth a HTTP.

U odlišné hodnoty zkontroluje auth callback; produkční implementace ověřuje přítomnost tokenu, nikoli jeho nové serverové přijetí. PUT posílá pouze mapu `timezone`. Každou neprázdnou vrácenou `timezone` zrcadlí do Libre, i když je od návrhu odlišná. Jen přesná shoda uloží také potvrzovací cache a vede na `sent`. Jiná, prázdná nebo chybějící hodnota vrací `notConfirmed`; chybný typ či jiná zachycená výjimka vede na `failed`. Samotné čtení tokenu může přes AuthStorage také migrovat stará zrcadla nebo při prokázané poruše trezoru jmenovitě uklidit auth klíče; nejde proto o obecně bezúčinkovou kontrolu.

Zápisy preferencí vracejí `Future<bool>`, ale tato služba jejich bool výsledek nečte. `sent` tedy popisuje větev programu po přesné odpovědi a dokončení awaitů bez výjimky; nedokládá fyzicky trvalý zápis. `failed` může nastat i po úspěšném serverovém PUT a částečném místním zápisu.

<a id="upozorneni-na-zmenu-pasma"></a>
## Upozornění na změnu pásma

**CALC-TIMEZONE-CHANGE-NOTICE.** Technické rozhodovací pravidlo upozornění, ne klinický algoritmus.

**Kdy vzniká.** `_sync` po zrcadlení cache porovná detekované pásmo s pásmem naposledy potvrzeným serverem. Při rozdílu a neprázdné cache nejprve porovná posun obou pásem od UTC ve třech okamžicích: teď a 15. ledna a 15. července ve 12:00 UTC téhož roku (`pasmaSeStejnymPosunem`). Liší-li se aspoň v jednom, zapíše čekající upozornění `tz_zmena_cekajici_z` → `tz_zmena_cekajici_na` a nastaví statický signál `cekajiciZmena`; totéž platí pro neznámý název nebo chybu výpočtu. Shodují-li se ve všech třech (například Europe/Prague → Europe/Bratislava nebo Europe/Vienna), upozornění nezaloží a případné čekající zruší (`_zrusCekajici`). PUT nového názvu proběhne v obou větvích. Shoda tří okamžiků neprokazuje shodná pravidla: pásma, která přecházejí na letní čas v jiný den, mohou projít potichu (FIND-D3-934; nezávislý peer ověřil proti pravidlům IANA mimo aplikaci, například Bukurešť × Jeruzalém). Děje se to před kontrolou přihlášení a před PUT, tedy i offline nebo při nepřevzetí serverem. Úplně první synchronizace bez cache upozornění nezakládá. Změna letního času název pásma nemění, a proto upozornění nevyvolá.

**Potlačení a zrušení.** Je-li cílové pásmo rovno pásmu naposledy potvrzenému tlačítkem **Rozumím** (`tz_zmena_potvrzeno_na`) a nic nečeká, upozornění se nezaloží. Porovnává se jen cíl: kdo potvrdil Praha → New York, ale server změnu nikdy nepřevzal, se vrátil a znovu přiletěl do New Yorku, upozornění podruhé nedostane. Stejná čekající změna se nezapisuje znovu. Vrátí-li se telefon do potvrzeného pásma dřív, než server změnu převzal, čekající upozornění se smaže; otevřený dialog se tím nezavře. Smaže se i tehdy, když má nově detekované pásmo stejný posun jako pásmo potvrzené serverem, a při načtení po spuštění, když mají uložená pásma odkud a kam stejný posun k datu načtení. Ani tehdy se otevřený dialog nezavře a jeho **Rozumím** nic neuloží.

**Zobrazení.** Hlavní rámec poslouchá signál, po prvním snímku načte čekající upozornění z preferencí a při každém návratu do popředí je nabídne znovu. Současně je otevřený nejvýš jeden dialog. Dialog uvádí oba IANA názvy, posun místních hodin spočítaný pro okamžik načtení, větu o dni a denních úsecích podle místního času a tučnou větu, že ICR, ISF a další poměry nemusí po přeletu sedět a upravuje je člověk sám. Hlásí-li Android jiný posun, než jaký používá aplikace, připojí radu k novému spuštění; alarmy glykémie tím nejsou dotčené.

**Potvrzení.** Jen tlačítko **Rozumím** zapíše `tz_zmena_potvrzeno_na` a smaže čekající klíče. Zpět nebo klepnutí mimo dialog nepotvrzuje. Potvrzuje se cíl, který je v signálu v okamžiku klepnutí; nová změna během otevřeného dialogu se tak může potvrdit bez vlastního zobrazení. Do profilu jde dál jen `timezone`; poměry, nastavení dávky ani alarmy služba ani dialog nemění.

**Dopad na server.** Teprve převzaté pásmo profilu mění den pacienta na serveru: denní úsek ISF, dělení dnů TDD ([modelové příklady](../medicina/isf.md#tdd-dny-v-pasmu-pacienta)), report, statistiky a denní přehled dat z náramků. Věta dialogu „od teď“ proto předbíhá stav serveru, dokud PUT neuspěje.

## Výsledné stavy

| Stav | Význam |
|---|---|
| `sent` | Přesná rovnost vrácené timezone a návrhu; neověřuje bool persistence. |
| `unchanged` | Rovnost místní cache před auth/requestem. |
| `throttled` | Návrat před uplynutím intervalu, bez detekce. |
| `detectionFailed` | Null/empty název, server tím nebyl změněn. |
| `notAuthenticated` | Odlišná cache, auth callback vrátí false. |
| `notConfirmed` | PUT odpověď nemá přesně navrženou timezone. |
| `failed` | Zachycená výjimka; předchozí účinky mohou zůstat. |

<a id="ucet-a-casove-meze"></a>
## Účet a časové meze

Potvrzovací klíč ani klíče upozornění (`tz_zmena_cekajici_z`, `tz_zmena_cekajici_na`, `tz_zmena_potvrzeno_na`) nemají ID účtu a služba nepoužívá generační pojistku; čekající upozornění jednoho účtu se proto může ukázat po přihlášení jiného. Přečtený úklid účtu maže `cgm_libre_tz`; literal `profile_timezone_synced` v jeho seznamech a prefixech není. Pokud stará cache zůstane a rovná se detekci zařízení, další pokus ji může opět zrcadlit a skončit jako `unchanged` bez ověření profilu nového účtu. Pokud má tento profil jiné pásmo, samotný výsledek služby nedokládá shodu. Jde o podmíněnou zdrojovou posloupnost k nezávislé kontrole, nikoli zde pozorovaný incident.

Ani rozběhnutý PUT nemá v této službě kontrolu změny účtu před následným místním zápisem. `overrideInstance(null)` vymění budoucí lazy instanci, ale neruší Futures starého objektu. [Životní cyklus účtu](uklid-uctu.md) je proto samostatná souvislost, ne záruka poskytovaná tímto helperem.

Přečtené cesty Libre používají `cgm_libre_tz` pro naivní nástěnný čas. ISO vstup s offsetem nebo Z je absolutní okamžik a nepřelokalizuje se stejným způsobem. Chybějící či nerozpoznaná zóna má vlastní fallback parseru. Nejde o změnu glykémie ani převod mmol/l; jde o přiřazení absolutního času, které souvisí s identitou a deduplikací záznamu.

## Příklady a zdroje

[Úplná reference](../reference/mobile/synchronizace-casoveho-pasma.md#priklady) obsahuje 26 ručně odvozených neprovedených scénářů synchronizace a 23 scénářů upozornění `TZU-…`. Zahrnují hranici pěti minut, vrácení hodin, neověřený token, jinou odpověď serveru, neúspěšný zápis preferencí, souběh, přelet a návrat, letní čas, zavření bez potvrzení, opakované zobrazení, pásmo z Androidu a tiché převzetí pásma se stejným posunem. Přítomný testový zdroj se zde nespouštěl a jeho existence se nepřičítá k úspěšným běhům.

<a id="source-local-timezone-0-9-4"></a>
**SOURCE-LOCAL-TIMEZONE-0-9-4:** připnutá lokální knihovna `timezone` 0.9.4, konkrétní `initializeTimeZones`, celý `env.dart` a licence. `initializeDatabase` po naplnění nastavuje `_local = _UTC`; `setLocalLocation` mění tentýž globální odkaz. Přečtené licenční podmínky požadují zachovat oznámení a podmínky při redistribuci; právní stav celého projektu se tím neschvaluje. Nebyl přečten celý balík ani úplná databáze zón.

**SOURCE-LOCAL-PREFERENCES-2-5-5:** již existující primární kontrakt SharedPreferences 2.5.5. Getter čte procesovou cache a setter ji mění před platformní operací, jejíž bool návrat může program ignorovat. Tento technický zdroj nepodporuje klinické tvrzení. [Bibliografie a rozsah důkazů](../medicina/zdroje.md).
