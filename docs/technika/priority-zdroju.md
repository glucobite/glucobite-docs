# Priority zdrojů: místní volba, profil a souběh

[Technická příručka](README.md) · [Návod denních priorit](../uzivatel/zdravi-a-zdroje.md) · [Senzory](../uzivatel/senzory.md) · [Pravidlo CGM](../medicina/volba-cgm.md) · [Platnost](../zmeny/vydani.md)

Telefon používá dvě různé preference. Priorita CGM rozhoduje o aktuálním senzoru a o výběru vstupů pro alarmy. Priorita denních wearable metrik určuje pořadí zdrojů pro přehledy; hodnoty vybírá serverový [resolver denních údajů](wearable-zdroje.md). Ani jedna preference není připojením nebo souhlasem s hlídáním zdroje.

## Odpovědnosti a rozhraní

| Část | Co vlastní a komu slouží |
|---|---|
| CgmSourcePreference | Dvojice mode/preferredId, místní zápis a JSON pro profil. |
| CgmSourceSelector | Čistý výběr kandidátů a oddělených řad; nic neodesílá a neukládá. |
| CgmSourceRegistry | Identity Libre/Dexcom/Syai, přesné aliasy záznamů a rozdílné predikáty místní živosti. |
| CgmPriorityServerSync | Čekající volba CGM a dorovnání profilu. |
| WearablePriorityServerSync | Množina čekajících klíčů denních rodin a jejich částečný PUT. |
| DataSourcePrioritySection | Optimistická volba, místní/serverové načtení, karty osmi rodin. |
| AppSettingsSyncService.push | Dopošle preference při synchronizaci také mimo obrazovku. |

Úplná reference: [CGM](../reference/mobile/priority-cgm.md), [synchronizace a identita](../reference/mobile/priority-sync-a-identita.md), [katalog](../reference/mobile/priority-katalog.md), [obrazovka](../reference/mobile/priority-ui.md). Profil přijímá částečný objekt data_source_preferences; server slučuje vnější klíče, nikoli libovolně vnořené objekty. [Kontrakt profilu](profil-a-mereni.md).

## Uložení a pojmy

| Klíč / tvar | Význam |
|---|---|
| cgm_priority_mode | latest nebo prefer. |
| cgm_preferred_source | libre_linkup, dexcom_share nebo syai; při latest se odstraňuje. |
| cgm_priority_pending_push_v1 | JSON s pref a user pro dosud nepotvrzenou místní volbu. |
| cgm_priority_prompt_snooze_until | Konec odkladu otázky v epochových milisekundách. |
| health_data_source_ + rodina | auto, oura_ring, garmin_ciq nebo health_connect. |
| health_data_source_pending_push_v1 | JSON s user a seřazenou množinou serverových keys bez prefixu. |

Kanonické ID denní odpovědi oura/garmin se liší od ukládacích aliasů oura_ring/garmin_ciq. Backend rozumí oběma, ale mobilní převod uložené preference přijímá jen aliasy. Přesný řetězec oura nebo garmin v profilu tato obrazovka vyhodnotí jako Automaticky. Je to vlastnost parseru, nikoli důkaz, že ji současná vlastní UI běžně zapisuje.

JSON parser CGM otrimuje preferred; místní load nikoli. Poškozená či neznámá volba se při načtení mění na latest. Konstruktor registr nevaliduje. Rovnost srovnává syrová pole: latest s nadbytečným ID nemusí být roven defaults, přestože oba serializují stejný JSON.

## Změna CGM a potvrzení

~~~mermaid
sequenceDiagram
    participant UI as Volba v telefonu
    participant P as Místní preferences
    participant S as Synchronizátor
    participant API as Profil na serveru
    UI->>S: nová priorita
    S->>P: marker pref a aktuální user
    S->>P: mode, potom preferred nebo odstranění
    S->>API: PUT data_source_preferences.cgm
    alt PUT selže
        S-->>UI: false, místní volba čeká
    else PUT dokončen
        S->>P: porovnat aktuální a odeslanou volbu
        alt jsou stejné
            S->>P: odstranit marker
        else místní volba se změnila
            S->>P: označit aktuální volbu pro další odeslání
        end
        S-->>UI: true
    end
~~~

Marker se zapisuje před dvoukrokovým uložením preference. Načítání profilu tak při běžném souběhu vidí, že místní volba má přednost. Pokud starší PUT dokončí až po novějším, potvrzovací metoda znovu označí současnou místní volbu. Další pokus opraví server poslední místní hodnotou. True ze saveAndPush znamená přijatý PUT, nikoli bezvýhradně prázdnou frontu.

Hydrate nejprve načte místní hodnotu. Je-li marker platný pro účet, nečte serverový profil a pokusí se poslat současnou místní hodnotu. Jinak odstraní cizí/poškozený marker, zachytí generaci účtu a stáhne profil. Před uložením kontroluje generaci a pending. Po dvou await zápisech kontroluje pending znovu a případnou novou volbu obnoví z marker.pref. Kontrolované proložení změny při GET i během save zachovalo novou místní volbu.

FlushPending nic neposílá bez platného markeru. Platný marker vyvolá PUT současné místní hodnoty, nikoli slepé přehrání marker.pref. Změna volby v průběhu požadavku proto může ponechat čekající práci. Identita se porovnává podle uloženého ID; dva neznámé identifikátory null jsou pro parser shodné. Samotný marker není důkaz přihlášení.

## Denní rodiny a obrazovka

Katalog nabízí osm rodin. Spánek, klidový tep, pohyb a průměrné SpO₂ mají více zdrojů. HRV, stres, Body Battery a dechová frekvence mají jediný zdroj a zobrazují vysvětlení. Výběr se neomezuje podle aktuálně připojených zařízení. Jednotlivá metrika může mít méně poskytovatelů než její rodina.

Apply nejprve změní mapu UI, sestaví payload rodiny a jejích zrcadel, označí klíče jako čekající, zapíše místní hodnotu a zavolá push. U pohybu se navíc zapisuje health_data_source_calories. Automaticky má explicitní řetězec auto; neznamená smazat serverový klíč.

Hydrate zobrazí místní hodnoty, zkusí flush čekajících klíčů a načte profil. Vyňaté jsou klíče čekající po flush i vzniklé během GET. Před každým zápisem rodiny se pending kontroluje znovu. Neznámý řetězec se může do preferences uložit, ale UI jej přeloží na Automaticky. Při serverové chybě ponechá místní stav a označí načítání za dokončené.

Když ready=false a zároveň chybí místní volba, build ukáže malé načítání. Při existující místní volbě může karty zobrazit už během serverového požadavku. Řádky neobsahují vlastní stav ukládání, tlačítko Uložit ani vrácení volby při chybě sítě. To je jiné chování než změna Používám/Nepoužívám v rozcestníku.

## Opakování při synchronizaci

AppSettingsSyncService.push nejprve respektuje svůj časový throttle. Potom načte preferences, zpracuje čekající postprandiální práh a priority profilu. Teprve následně kontroluje pojistku obnovy zálohy pro blob app-settings. Pojistka tedy sama neblokuje odeslání vědomé priority. Nenutí však metodu překročit úvodní throttle ani zajistit dostupnost sítě. Nadřazený push zachytává chyby; plný plánovač synchronizace má vlastní životní cyklus.

Wearable push po úspěchu porovná místní hodnotu s payload u všech čekajících klíčů. Novější odlišnou ponechá. U klíče bez místní hodnoty může shoda null s chybějícím payload odstranit marker, přestože tento klíč v PUT nebyl. Flush s úplně chybějícími hodnotami odstraňuje marker bez sítě. Nejde o trvalý seznam událostí se zaručeným doručením každé mezilehlé změny.

## Meze chyb a identity

Některé komentáře slibují, že metody nikdy nehází; implementace to nepokrývá v celém rozsahu. CGM saveAndPush může selhat při úvodním místním zápisu nebo při ACK, hydrate při čtení/odstranění markeru před try. Wearable flushPending nemá celkový catch. Úvodní čtení preferences v UI může skončit dříve, než ready dostane true. Selhání místního uložení po optimistické změně může nechat novou značku na obrazovce bez uložené hodnoty. Doloženo řízenými výjimkami (FIND-D3-210).

Kontrola generace účtu chrání odpověď před zahájením zápisu. Po prvním await uvnitř zápisu CGM ani mezi zápisy denních rodin se znovu neověřuje. Syntetická změna generace právě v této mezeře dovolila pokračovat v zápisu starší odpovědi (FIND-D3-211). Nejde o doložený únik skutečného účtu v telefonu: dopad závisí také na nadřazeném zrušení stránky a čištění účtu. Samostatné metody tuto záruku nemají.

Bool false ze zápisu preferences se běžně nevyhodnocuje. Dokončený Future ani vybraná ikona proto nejsou univerzálním dokladem fyzického uložení po restartu. Testovací nosič mění paměť před await; neimituje disk a proces po pádu.

## Připojený zdroj a čerstvá hodnota

Liveness Libre ověřuje neprázdný token, neprázdné ID člověka a nepřítomnost příznaku llu_patient_missing. Dexcom deleguje na isDexcomConnected, jehož současný výsledek vychází z místního uloženého řetězce true. Tyto dvě kontroly samy neměří stáří hodnot ani neověřují platnost přihlášení u poskytovatele. Syai je třetí položka a navíc vyžaduje stav pripojeno z SyaiNastaveni.jeZivy: zapnutí a kladné uložené razítko poslední hodnoty se stářím nejvýše 15min. Výjimky jednotlivých callbacků dávají false. Žádný callback neprovádí síťový dotaz.

<a id="katalog-rodina-zivost"></a>
## Katalog, rodina a použitelnost jsou různé údaje

| Otázka | Která část odpovídá | Přesný význam pro Syai |
|---|---|---|
| Umí telefon tento zdroj pojmenovat a nabídnout v prioritě? | CgmSourceRegistry.catalog, byId, forSourceValue | ID syai, popisek Syai, přesná hodnota řádku syai_app. Samotné členství nepotvrzuje jediný přijatý bod. |
| Do jaké rodiny patří název při přípravě dat Model A? | backendový _source_family po normalizaci v prepare_readings | Prefix syai se převádí na rodinu syai. To je širší pravidlo než mobilní přesný katalog a než ingest whitelist. |
| Je zdroj podle místního stavu právě živý? | Callbacky _sources a liveSourceLabels | Syai používá zapnutí a čas uložený v prefs; Libre a Dexcom mají odlišné predikáty připojení. |
| Je konkrétní bod vhodný pro selector, alarm nebo label? | Následné příslušné filtry a caller | Rozpoznání jména nestačí. Každý tok uplatňuje vlastní čas, kalibraci a další pravidla; registry jej neprovádějí za ně. |

Mobilní mapování je přesné, bez trim/lower a bez prefixů: forSourceValue(syai_app) vrátí Syai, ale forSourceValue(syai), forSourceValue(SYAI_APP) a neznámý syai_* název vrátí null. byId(syai) naopak descriptor najde. Backendový helper přímo normalizaci nedělá; jeho skutečný caller prepare_readings ji provede předem. Tedy vstup „ SYAI_APP “ může po tomto calleru získat rodinu syai, aniž by stejný syrový text byl mobilním aliasem. Společná rodina nepřejmenuje původní source a nesloučí session dvou různých názvů zdroje.

Katalog vytváří položky volby priority bez ohledu na připojení; allLabels vrací všechny názvy bez spuštění kontrol. liveSourceLabels vyčká tři callbacky postupně. Jednotlivé časy a stav nejsou jeden atomický snímek. Jeho výsledek není potvrzení uploadu ani důkaz, že pozadí skutečně zpracovalo alarm. Dashboard zrcadlí prázdnost výsledku pro vlastní upozornění; R-1 hystereze a MD-1 mají samostatné již dokumentované pravidlo.

Časová mez Syai je jednostranná: implementace vyhodnotStavSyai testuje stari <=15min, bez dolní meze stáří. Kladné budoucí razítko proto může tímto konkrétním predikátem projít i při posunu větším než 15min; komentář o malé odchylce není další podmínka. Nejde o ověření skutečné nové hodnoty ani jejího původu. [Přesný stavový helper](../reference/mobile/syai-nastaveni.md) má vlastní přijatý přezkum; zde jej nepovyšujeme na nový runtime důkaz.

[Nový Syai callback](../reference/mobile/priority-sync-a-identita.md#symbol-f33f00bb370e5118) a [Model A rozpoznání rodiny](../reference/backend/model-a.md#symbol-7aaf39fd987a23f0) popisují konkrétní větve. Podpora Syai nezapíná Model A, neprokazuje modelové váhy, reálná data, senzorovou aktivaci ani klinickou vhodnost.

Alias juggluco_bridge je v registru kvůli historickým datům a zároveň označen pro neodesílání. Selector sám jej nadále mapuje na Libre. Neověřuje, zda jde skutečně o starý bod; komentář o nulovém dopadu historie na alarmy nesmí být čten jako samostatný filtr aliasu.

## Důkaz kontroly

Historická reference sedmi modulů měla 147 významových karet. Úzké doplnění z 29. 10. 2026 přidává individuální kartu třetího Syai callbacku a aktualizuje katalog a jeho sestavení pouze staticky; původní výsledky se na nový callback nepřenášejí. Dokumentační ověření ([Původ a rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-priority-zdroju)) obsahuje původní jádro, identity, formattery a synchronizaci; metody UI jsou v explicitním náhradním State/GetIt. [122 kontrol](../vyvoj/overeni-dokumentace.md#overeni-priority-zdroju) pokrylo časové hranice, řady, převody, offline, pořadí potvrzení, souběhy a výjimky. Vykreslení Flutteru, skutečné úložiště, přepnutí účtu na telefonu, síť a doručení alarmu provedeny nebyly.

## Indikace čekání v sekci CGM

[Celá sekce CGM](../reference/mobile/priority-cgm-obrazovka.md) má vlastní ready a příznak čekání. Na rozdíl od denních priorit chytá celý proces načítání a po chybě ukončí spinner. Dokud však serverový Future neskončí, ready zůstává false, přestože místní preference už je ve stavu. Při neukončeném požadavku není v této metodě vlastní timeout.

Apply nastaví prioritu optimisticky. Chybu místního úložiště potlačí bez vrácení značky nebo vysvětlení; nové otevření načte skutečnost. Po úspěšném PUT nastavuje čekání podle !odeslano, nikoli podle markeru. Opožděné potvrzení starší volby může znovu založit marker aktuální volby, ale UI text skryje (FIND-D3-213). Není to důkaz ztráty preference; následné hydrate marker znovu zobrazí nebo dopošle. 13 kontrol ověřilo přesně tyto metody v nosiči, nikoli widget či telefon.

Serverové denní hodnoty používají [samostatný resolver wearables](priorita-wearables.md). Ten čte ploché rodiny profilových preferencí a vrací první použitelný zdroj pro konkrétní den. Nezaměňovat s prioritou okamžitého CGM. Nula kroků, fáze spánku a provenance mají přesná pravidla na odkazované kartě.
