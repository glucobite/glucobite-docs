# Záloha a obnova nastavení telefonu

[Technická příručka](README.md) · [Návod obnovy](../uzivatel/obnova-nastaveni.md) · [API zálohy](../api/app-settings.md) · [Mobilní symboly](../reference/mobile/obnova-nastaveni.md) · [Serverové symboly](../reference/backend/app-settings.md) · [Priority zdrojů](priority-zdroju.md)

Nastavení telefonu má několik vlastníků. Tento modul uchovává na serveru jeden objekt vybraných preferencí účtu a dovede z něj vrátit omezenou podmnožinu. Neobnovuje celou instalaci, přihlášení, databázi, systémová oprávnění ani všechno, co odeslal. Zdravotní profil, priority zdrojů a konfigurace per mají další vlastní rozhraní. Úspěch tohoto modulu proto nelze vykládat jako úspěšné přenesení celého telefonu.

## Cesta od změny po zálohu

`AppSettingsSyncService` dostává autentizovaný Dio a `UserSettingsService`. Místní číselné prahy upozornění jsou v SharedPreferences, část dalších preferencí v zabezpečeném úložišti. `SettingsCubit.onChange` vyvolává `pushDebounced`: dvě sekundy po poslední změně proběhne vynucený push. Ruší se pouze čekající timer, nikoli požadavek, který už běží.

Běžný `SyncService` na konci datové synchronizace nejprve volá `pullIfNeverRestored`, potom `push`. Volání je po dalších částech synchronizace, nejde o nezávislý patnáctiminutový budík. Chyba dřívější části, chybějící synchronizace nebo pozastavený telefon může další pokus oddálit. Přímý `pull` používá také průvodce a tlačítko stavového banneru.

```mermaid
sequenceDiagram
    participant UI as Telefon: průvodce / nastavení
    participant S as AppSettingsSyncService
    participant L as Místní preference a trezor
    participant API as API přihlášeného účtu
    participant DB as PostgreSQL
    UI->>S: pull nebo periodický pullIfNeverRestored
    S->>L: značka pokusu + zachycení účtu
    S->>API: GET /api/v1/app-settings
    API->>DB: řádek podle current_user.id
    alt řádek neexistuje nebo objekt prázdný
        API-->>S: 404 nebo prázdná záloha
        S->>L: platný prázdný výsledek, uvolnění zálohy
    else záloha obsahuje hodnoty
        API-->>S: settings + updated_at
        S->>L: vybrané chybějící / zástupné položky
        S->>L: úspěch, nebo neúplná obnova
    end
    UI->>S: změna / běžný push
    S->>API: případné čekající profilové volby
    alt obnova nemá OK a existují zástupky / přepnutí účtu
        S-->>UI: odložení celé zálohy nastavení
    else záloha povolena
        S->>L: sestavení současné širší mapy
        S->>API: PUT settings, nahrazení celého objektu
        API->>DB: upsert a commit
    end
```

Generace účtu chrání výsledek stažení po změně přihlášení. Diagram zjednodušuje jednotlivé zápisy: nejsou společnou transakcí. Fyzický HTTP požadavek se při změně účtu neruší a již zahájený zápis nelze touto kontrolou vzít zpět.

<a id="co-se-zalohuje-a-co-se-touto-sluzbou-obnovuje"></a>

## Co se zálohuje a co se touto službou obnovuje

Mapa obsahuje 45 kořenových položek, pokud se podaří načíst i souhrn per. Při chybě této nepovinné části vynechá `pen_count` a `pens`. Sloupec obnova označuje pouze tento `pull`; nepopírá jiné, samostatně popsané cesty profilu nebo per.

| Pole odesílané zálohy | Obsah | Obnova tímto pull |
|---|---|---|
| `language`, `theme_mode` | Jazyk a motiv z místních getterů | Ne |
| `glucose_unit` | Preference jednotky glykémie | Ano, raw text trezoru |
| `default_chart_range_hours` | Výchozí délka grafu v hodinách | Ne |
| `cgm_smoothing_enabled` | Vyhlazení zobrazení CGM | Ne |
| `glucose_target_low`, `glucose_target_high` | Místní cílové rozmezí glykémie | Ne |
| `alarm_hypo_enabled`, `alarm_hyper_enabled` | Zrcadlené přepínače alarmů z getterů | Ne |
| `alarm_hypo_threshold`, `alarm_hyper_threshold` | Zrcadlené glykemické prahy | Ne |
| `alarm_rapid_rise_enabled`, `alarm_rapid_fall_enabled` | Zrcadlené přepínače rychlé změny | Ne |
| `alarm_snooze_minutes` | Pevná hodnota 15 (`kAlarmSnoozeMinutesServer`); nastavení v telefonu už není | Ne |
| `alert_rising_threshold`, `alert_falling_threshold` | Zrcadlené absolutní prahy vzestupu/poklesu | Ne |
| `notifications_enabled`, `post_meal_check_enabled` | Globální přepínače oznámení a kontroly po jídle | Ne |
| `crash_reporting_enabled`, `biometric_auth_enabled` | Místní preference diagnostiky a biometrie | Ne |
| `pen_type`, `sensor_type` | Typ pera a senzoru | Ano, raw text trezoru |
| `connection_mode` | Místní režim připojení | Ne |
| `dexcom_connected`, `dexcom_region` | Místní příznak připojení a region | Ne; bez přihlašovacích údajů |
| `notif_low_enabled`, `notif_high_enabled`, `notif_rising_enabled`, `notif_falling_enabled`, `notif_rapid_rise_enabled`, `notif_rapid_fall_enabled`, `notif_signal_loss_enabled` | Sedm kanonických přepínačů glykemických upozornění | Ano, pouze JSON bool |
| `notif_low_threshold`, `notif_high_threshold`, `notif_rising_threshold`, `notif_falling_threshold` | Čtyři kanonické absolutní prahy v mmol/l | Ano, číslo → double |
| `notif_rapid_rise_threshold`, `notif_rapid_fall_threshold` | Dvě meze rychlosti v mmol/l/min | Ano, číslo → double |
| `notif_signal_loss_minutes` | Délka čekání na chybějící signál v minutách | Ano, číslo → celé číslo |
| `background_monitoring_enabled` | Hodnota brány `bgcgm_enabled`, při chybění false | Ne; není důkaz živosti procesu |
| `night_hypo_pattern_notifications`, `hypo_prediction_notifications`, `hypo_risk_notifications` | Tři přepínače chytrých upozornění, při chybění true | Ne |
| `pen_count`, `pens` | Počet per a jejich stručný seznam | Ne; detailní synchronizace per je samostatná |

Každá položka `pens` má `pen_id`, `name`, `insulin_type`, nullable `insulin_subtype`, `cartridge_tracking`, `needle_tracking`. Není to kopie celého stavu náplně ani historie dávek. Název pera je uživatelský text; zákaz přenosu tokenů neznamená, že celý objekt lze pokládat za anonymní.

Kanonické `notif_*` prahy a jejich zrcadla `alarm_*` mají v mapě samostatná pole. Pro tuto obnovu rozhodují `notif_*`; stejnojmennou zkratkou „alarmy“ nelze oba mechanismy zaměnit. Chybějící kanonické přepínače se při sestavení zálohy doplní jako true. Výchozí prahy mapy jsou 3,9 / 10,0 / 6,5 / 4,5 mmol/l, rychlé změny 0,2 mmol/l/min a ztráta signálu 15 minut. Jde o implementované výchozí hodnoty, nikoli o jejich individuální vhodnost; výklad upozornění má [uživatelská kapitola](../uzivatel/upozorneni.md).

Pole `rapid_rise_rate`, `slow_rise_rate` a `juggluco_bridge_enabled` se nyní neposílají. Nejsou alternativou k současným kanonickým prahům. Hesla, tokeny, klíče senzoru a adresy s možným přístupovým údajem tato mapa nevytváří.

## Pravidla přijetí serverové odpovědi

Výchozí `onlyMissing=true` zapisuje pouze chybějící hodnotu. Pro SharedPreferences se jako chybějící počítá i existující hodnota označená výchozí zástupkou. Průvodce tak smí předběžně zapsat default, aniž by zabránil pozdějšímu obnovení osobního prahu. Vědomou volbu uživatele označuje `markUserSet`: zapíše čas změny a vyjme konkrétní klíč ze zástupek.

Pro `sensor_type`, `pen_type` a `glucose_unit` se čte raw hodnota bez defaultu. Null nebo prázdný text znamená chybění; již existující neprázdný text se při běžné obnově zachová. `onlyMissing=false` dovolí přepsat i existující hodnoty, ale běžné tlačítko „Zkusit teď“ tento režim nezapíná.

Služba přijme obal `{settings: {...}}` i starší plochý objekt. Null data, prázdný objekt a HTTP 404 považuje za platně prázdnou zálohu. Naproti tomu `{settings: null}` použije jako neprázdný plochý objekt; neobnoví z něj nic, ale může označit úspěch bez `serverEmpty`. Serverový `updated_at` nepoužívá k řešení konfliktu ani k porovnání stáří místní změny.

Helpery kontrolují jen hrubý typ. Číselný text, bool místo čísla a text místo bool se přeskočí. Záporné číselné prahy a vzájemně obrácené hranice tato služba neodmítá. Minuty z číselného vstupu převádí odříznutím desetinné části směrem k nule. Kontrola `num` sama neřeší NaN; jeho průchod byl ověřen přímo v testovací mapě, nikoli jako platný JSON přes skutečné HTTP.

Přeskočení nevhodného typu samo neznamená neúplnou obnovu. Pokud nejsou neúspěšné tři položky trezoru, může následovat OK a vymazání zástupek i při přeskočeném osobním prahu. Stejně tak číselné a boolean zápisy nezpracují návratový bool `false` z SharedPreferences: po dokončeném await zvýší počet použitých položek. Číslo vrácené z `pull` proto není potvrzení persistence a nula nemusí znamenat, že se nic nezměnilo; při pozdější výjimce zůstane dřívější dílčí zápis a metoda vrátí nulu.

## Neúplná obnova trezoru

Po textovém zápisu služba znovu přečte raw hodnotu. Výjimka setteru nebo prázdný výsledek znamenají neúspěch. Ověření neporovnává přesnou rovnost s požadovaným textem: jakýkoli neprázdný výsledek považuje za uloženou hodnotu.

1. Při prvním a druhém takovém pokusu uloží `restore_incomplete`, zvýší počítadlo neúplných obnov a ponechá dosažené zápisy prahů. Ochrana zálohy zůstane aktivní, pokud stále existuje zástupka či značka přepnutí účtu a chybí platný OK.
2. Při třetím pokusu zavolá `_markOk`, odblokuje zálohování a uloží mapu stále neobnovených textů ze serveru. Stav má OK, ale banner hlásí konkrétní neobnovené položky trezoru.
3. Následující push pro každou takovou položku použije zachovanou serverovou hodnotu, pokud raw hodnota telefonu stále chybí. Nová neprázdná místní volba má přednost.
4. Periodické `pullIfNeverRestored` se po OK dál nepokouší, ani když marker trezoru zůstal. Ruční „Zkusit teď“ volá přímý pull a při úspěchu zbývající marker odstraní.

Tři pokusy neznamenají pevný slib „za 45 minut“. První může proběhnout okamžitě, další až při vhodném synchronizačním cyklu; přímé ruční pokusy nemají patnáctiminutový odstup této brány. Počet sleduje neúplné obnovy, a obecná síťová chyba jej sama nevynuluje.

## Markery, čas a souběh

`readStatus` používá platný čas OK přednostně. Za kompatibilní platný účet považuje i stav, kdy chybí jedno z ID; při dvou známých různých ID čas OK ignoruje. Bez platného OK, ale se značkou pokusu vrací `problem`; bez obou vrací `unknown`. Marker pokusu tedy dočasně představuje „problem“ i během dosud nedokončeného prvního HTTP požadavku. Není to samostatný příznak probíhajícího stahování.

`_markFailure` nemaže starý OK. Po jedné úspěšné obnově a pozdějším ručním selhání může stav stále být OK s novým chybovým kódem; banner při OK bez zbývajícího trezoru zůstane skrytý. Nezobrazený banner tak není kontrolou aktuálního připojení ani posledního pokusu.

| Pravidlo | Přesná podmínka |
|---|---|
| Throttle běžného push | Méně než 5 minut od posledního úspěšného PUT v této instanci; `force` jej obchází |
| Opakování pull | Blokováno při `0 < now−lastAttempt < 15 min`; přesně stejný čas a čas v budoucnosti neblokují |
| Vědomá změna | Blokuje periodické retry při `0 ≤ now−localChange < 1 min` |
| Po OK | Periodické retry bez dalšího GET, nejdříve rychlá cesta z cache |
| Single-flight | Druhý pull stejné generace vrátí 0; nová generace smí zahájit vlastní běh |
| Starý dokončený pull | Nemůže svým finally uvolnit single-flight novějšího běhu díky pořadovému číslu |

Před GET odpovědí a vybranými zápisy se kontroluje generace účtu. Kontrola před await však nechrání celý interval během zápisu. Ověřený syntetický scénář změny generace uvnitř čekajícího zápisu stále dokončí tento zápis, i když celý pull následně vrátí nulu. `_markOk` má kontrolu před celou sérií a znovu před smazáním `accountSwitchedAt`; mezi nimi může zapsat část markerů starého běhu. Skutečný přechod účtu s úklidem a platformním úložištěm tím nebyl simulován, takže nejde o doložený únik mezi reálnými účty.

Markery nemají společnou transakci. `_markOk` a `_markFailure` výjimky persistence jen logují. Například selhání zápisu času OK může ponechat stav `problem` bez konkrétního chybového kódu a současně vrátit kladný počet obnovených prahů. Extrémní uložený epochový čas může naopak způsobit výjimku `readStatus`; její zpracování závisí na volajícím.

## Odesílání profilu před blobem

`push` nejdřív kontroluje pětiminutový throttle, až pak zkouší čekající práh po jídle a priority CGM/wearables přes `/api/v1/profile`. Tyto vědomé volby lze odeslat i při zablokované záloze app-settings. Jsou to odlišné datové operace s vlastními markery a pravidly, popsané v [prioritách](priority-zdroju.md).

Pokud ale některá volaná část vyhodí výjimku až do vnějšího catch, zbytek push včetně blobu se neprovede. Zachycená chyba nevyzbrojí čas úspěšného push. Služba neposkytuje stavové UI pro každý PUT ani zámek souběžných push; při více instancích/telefonech server přijímá celé náhrady bez verze konfliktu.

## Stavový řádek pro člověka

`SettingsRestoreStatusBanner` načte markery při vytvoření. Při neúspěšném čtení nechá původní stav; dosud neznámý null nekreslí. Nemá průběžný listener na změny preferencí ani periodický reload. Po ručním pokusu znovu načte stav, další běžná obnova může vyžadovat znovuvytvoření banneru při návratu na stránku.

OK bez trezoru je skrytý. OK s neobnovenými položkami má oranžový text. `unknown` a `problem` jsou oranžové, nebo červené při konkrétní značce možných výchozích prahů. Řádek doplní technický kód a při více selháních i počet. Tlačítko při práci ukazuje „Zkouším…“ a nepovolí opakované klepnutí. Jde o text na stránce, nikoli systémový alarm.

## Důkaz a hranice

Celá služba (37 symbolů), banner (13) a tři serverové soubory (8) mají jednotlivé karty. Původní Dart služby prošel 93 izolovanými kontrolami: hranice časů, odlišné typy, ochrana zálohy, stav trezoru, generace účtu, pořadí značek, debounce i selhání persistence. Síť, preference, UserSettingsService a profilové flushe byly výslovné náhrady; obecné výchozí hodnoty getterů v nosiči jsou syntetické. Skutečné kanonické konstanty `PrefKeys` byly převzaty přímo. Server, banner, úložiště Androidu ani klinická vhodnost prahů při tvorbě dokumentace spuštěny či přijaty nebyly.

**ID modulu:** `MOD-APP-SETTINGS-RESTORE`. Aktuální implementaci a dostupnost komponent určuje [evidence vydání](../zmeny/vydani.md). Historické varianty a konkrétní otisky jsou v pracovní evidenci; tento text popisuje současný doložený kód.
