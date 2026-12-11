# Připojení CGM a záměry nositelností v průvodci V2

[Uživatelský postup](../uzivatel/senzory-a-nositelnosti-v-pruvodci.md) · [Navigační shell](pruvodce-navigace.md) · [CGM reference](../reference/mobile/pruvodce-pripojeni-cgm.md) · [Nositelnosti](../reference/mobile/pruvodce-nositelnosti.md) · [Pole a role](../reference/mobile/pruvodce-senzory-nositelnosti-pole.md) · [Přesná pravidla](pruvodce-senzory-nositelnosti-pravidla.md)

Vlastník: mobilní průvodce. Stav: popis celých dvou zdrojů a vybraných návazností ve snímku 25. 10. 2026; bez běhu aplikace, skutečné sítě, účtu či databáze. Samostatné přijaté popisy integrací se zde neopakují. [Platnost vydání](../zmeny/vydani.md) odlišuje zdroj, APK a skutečné nasazení.

## Místo v systému

Router pro `/wizard` vybírá V2 přes `AppConfig.wizardV2Enabled`; výchozí buildová hodnota je true, přepínač `WIZARD_V2=false` má starou samostatnou větev. To neověřuje přepínače libovolného nainstalovaného APK. `WizardV2Page` vytváří `WizardCubit`, stahuje dostupná nastavení a samostatným `WizardController` obnovuje navigační progres.

`buildWizardV2Steps` registruje `CgmConnectStep` hned po výběru zdroje. Jeho `optional` dědí false, ale nevytváří bránu úspěšného připojení: přes Další lze pokračovat bez souhlasu, přihlášení i první hodnoty. `WearablesStep` má optional=true a je později za termínem kontroly a před Shrnutím. Za Shrnutím ještě následuje závěrečný krok; Hotovo patří poslednímu kroku. Oba kroky dědí showFor=true. Health Connect se filtruje uvnitř nabídky podle Androidu, nikoli skrytím celého kroku.

Shell vytváří těla kroků v PageView bez uživatelského vodorovného posunu. Změna navigační pozice sama není důkazem zániku každého State. Vlastní síťový zápis nositelností není součástí čekané navigační transakce. [Navigační reference](../reference/mobile/pruvodce-navigace.md) popisuje uložené ID a obnovu odděleně.

## Rozdělení odpovědností

| Část | Vlastní | Deleguje a nepřebírá |
|---|---|---|
| CgmConnectStep | Výběr větve podle sensorType a reakci na čtyři pole stavu | Nastavení zdroje CgmSourceStep a perzistenci cubitu |
| Libre formulář | Dva controllery, text chyb a callback pro osobu | Login, credentials, generační kontroly a historii na WizardCubit/LibreLinkUpService |
| Dexcom obálka | Vložení sdílené dlaždice a karty první hodnoty | Dialog a autentizaci na DexcomConnectionTile a služby |
| Souhlasová brána | Místní čtyři fáze, nabídku serverového textu, grant | Serverové vyhodnocení souhlasů, odvolání, pozadí a alarmy |
| WearablesStepLogic | Nabídku, zachování pause a mapu změn | Síť, cache a navigaci |
| WearablesSaveSerializer | Jednu smyčku, opětovný diff a mez kol | Význam skutečného potvrzení na callback send |
| Wearables State | Předvyplnění, dotyky, odklad, GET/PUT a UI | Systémová oprávnění, vendor připojení a skutečné metriky |

## CGM: souhlas, připojení a hodnota

```mermaid
flowchart TD
    A[Zvolený sensorType] --> B{Větev}
    B -->|libre2| L[Libre formulář]
    B -->|dexcom| D[Sdílená Dexcom dlaždice]
    B -->|syai| Y[Sdílená Syai zapínací karta]
    B -->|jiný / none| N[Informace o pozdějším nastavení]
    L --> C{Souhlasová brána}
    D --> C
    C -->|čekání nebo chyba| H[Child skrytý; další krok povolen]
    C -->|neuděleno| T[Serverový text a výslovné kliknutí]
    T --> G[Grant přes repository]
    G -->|úspěch| P[Připojovací ovládání]
    C -->|granted nebo chybějící repository| P
    P --> S[Sdílená připojovací služba]
    A --> V[Samostatná karta dostupného měření]
```

Diagram shrnuje vztahy: karta měření existuje v Libre a Dexcom větvi mimo jejich souhlasovou bránu; u none se nevytváří. Souhlasový stav sám nezastavuje běžící připojení mimo své child.

V běžném `injection.dart` je `ConsentsRepository` registrováno nad stejným autentizovaným Dio jako API klient. Explicitně předané repository má přednost. Pokud není ani jedno, brána propustí child přímo. Jde o konkrétní kompatibilní větev, nikoli důkaz souhlasu. Repository a locale se vyberou jednou za život State.

`_nacist` nejprve volá `getGrantedMap`. To z plného stavu vybírá pouze granted. True odemkne child bez čtení nového textu a bez vlastního posouzení needsReconsent či verze. Jinak se načte text účelu `third_party_integrations`; chybějící nebo prázdné body vede do chyby. Výzva používá serverový title/body, verzi účelu jako nullable String a skutečné vrácené locale.

Checkbox není předzaškrtnutý a kliknutí ihned provádí `_udelit`. Nevyžaduje technicky předchozí rozbalení textu. Grant předává `_verze ?? kConsentVersion`, actual text locale a nullable textHash. Neprázdné body není důkaz neprázdného hash nebo konkrétní poslední verze. Žádný z těchto zdrojových faktů sám neprokazuje právní dostatečnost souhlasu. Odvolání není funkcí této karty.

`_udelit` nastaví busy a čeká na repository. Mounted chrání úspěšný commit i finally UI, ale catch použije dříve zachycený ScaffoldMessenger bez stejné podmínky. `_nacist` nemá vlastní epoch účtu či požadavku; brána se sama nepřenačítá na změnu locale nebo repository. Jsou to meze konkrétního lokálního State, nikoli tvrzení o incidentu skutečného účtu.

## Libre formulář a sdílené služby

E-mail controller vzniká z tehdejšího `widget.state.lluEmail`, heslo controller je prázdný. Bez didUpdateWidget se pozdější e-mail ze stavu nepřepíše do stejného controlleru. `onChanged` mění RAM cubitu; `buildWhen` sleduje sensorType, glucoseUnit, lluStatus a lluError, nikoli samotné credentials. Po novém vzniku formuláře prázdný password controller sám nemaže password stále držené cubitem.

Tlačítko je vypnuté pouze při `loggingIn`; textová pole zůstávají dostupná. `WizardCubit.lluLogin` zachytí e-mail/heslo na začátku pokusu. Prázdné řetězce odmítá přes isEmpty, nepřidává obecné trim pravidlo. Výběr osoby používá společný dialog Libre; zaniklý context vrací null. Cubit rozlišuje zrušení, další potřebu volby a změnu účtu. U běžného výsledku může uložit e-mail i heslo také před zobrazením chyby neúspěšného připojení. Při úspěchu nejprve emituje loggedIn a potom čeká na historii. Některé úložné či následné výjimky nejsou obalené jedním outer catch.

Zpráva o připojení proto není potvrzení dokončení všech zápisů, historie a serverové větve. Detaily regionu, sledované osoby, přístupových údajů, stahování, předávání bodů a serverové zálohy mají jediný výklad v [LibreLinkUp](librelinkup-sluzba.md). Konkrétní uživatelský postup je v [Libre připojení](../uzivatel/libre-pripojeni.md). Dexcom používá stejnou dlaždici jako samostatný detail; [návod](../uzivatel/dexcom.md) a [technická reference](dexcom-senzor-a-pripojeni.md) zůstávají autoritou jejího chování.

## První hodnota je samostatný kontext

Výchozí `defaultWizardCgmProbe` zkouší lastReading služby Dexcom, lastReading LibreLinkUp a poslední místní DB bod. Nabídne jen neprázdný čas/hodnotu, hodnotu neodmítnutou podmínkou `value <= 0` a čas, který není starší než `now - 30 min`. Vybere přísně novější čas; při rovnosti zůstává dříve nabídnutý vzorek, tedy pořadí Dexcom → Libre → DB slouží k rozlišení rovnosti. Nemá horní mez budoucího času, vlastní konečnost hodnoty ani filtr právě zvoleného sensorType. Nenahrazuje společné čerstvostní brány detailů senzoru.

Karta zkusí čtení při init a každých 10 sekund do prvního úspěchu; poté timer zastaví, ale již rozběhnuté probe nejsou zrušené a mohou ještě přepsat výsledek. Nejde o průběžný graf. Hodnota se pro mmol/L formátuje na jednu desetinu, pro přesné unit `mg/dL` na celé číslo přes společný převod. Čas je místní hodina/minuta. Dobu dodání „obvykle do pěti minut“ nelze z tohoto timeru odvodit jako záruku. Vlastní definice obou modulů nyní rozepisuje [volba CGM a první zobrazená hodnota](pruvodce-cgm-volba-a-prvni-hodnota.md); původních 94 jednotek této kapitoly se tím znovu neposuzuje.

## Nositelnosti: načtení a dotyky

```mermaid
sequenceDiagram
    participant U as Uživatel
    participant W as Wearables State
    participant C as Cache
    participant A as API data-sources
    W->>C: reload(force:true)
    C-->>W: místní záměry nebo neznámo
    W->>A: GET katalog + intenty
    U->>W: změna checkboxu
    W->>W: dotyk + 500ms odklad
    W->>W: serializer: nový diff
    W->>A: PUT pouze změněné key/intent/set_by
    A-->>W: odpověď; kontrola generací
    W->>C: applyResponse, pokud má body
    W->>W: baseline + další přepočet
```

Časové pořadí na diagramu je příklad, nikoli záznam skutečného běhu. GET může odpovědět před nebo po PUT; důležité jsou níže uvedené kontrolní body.

Fallback je Garmin/Oura a na Androidu Health Connect. Úspěšný neprázdný serverový katalog jej nahradí; prázdné/po filtraci prázdné řádky ponechají starou nabídku. V nabídce vyhrává první duplicitní klíč, baseline sestavená mapou může ponechat poslední. Neznámý neprázdný klíč se zachová s obecnou ikonou. Popisky serveru se v tomto kroku nepřekládají.

Místní cache se zkusí před GET. `_loading=false` znamená skončení pokusu o cache, nikoli dokončení serveru. Při známé cache se baselineKnown nastaví true; při neprázdných serverových sources rovněž. Tento příznak není per-key důkaz úplnosti. `use` i `pause` předvyplní zaškrtnutí; null zůstává nerozhodnuto. Vlastní dotčené řádky už předvyplnění nepřepisuje. Nic z toho se odvodí automaticky jen pro nedotčený formulář s neprázdnou nabídkou a samými dont_use.

Při !touched se nic neposílá. Při neznámé baseline se bez Nic z toho uvažují pouze touchedKeys. Při známé baseline může dotyk jednoho řádku vést i k odeslání dont_use pro jiný nezaškrtnutý null řádek. Nic z toho míří na dont_use všech aktuálně nabízených klíčů. Přesná pravidla zachování pause a porovnání jsou v [kartách](pruvodce-senzory-nositelnosti-pravidla.md).

## Nositelnosti: ukládání, chyby a souběh

Po poslední změně čeká Timer 500 ms. Serializer se pro jeden State nespustí podruhé současně; další run při běhu se nepřipojí k jeho Future a skončí hned. Každé kolo nově počítá diff. Ukončení nastává při prázdném diff, stejném diff jako po minulém úspěchu, false od send nebo vyčerpání maxRounds (ve výchozí konfiguraci 5). Výjimka callbacku propadne, ale finally vynuluje _running. Není to persistentní fronta a mez kol může ponechat další práci pro příští akci.

Payload jednoho PUT je `sources: [{key, intent, set_by: "wizard"}]`, pouze klíče daného diff. `_putSeq` se zvýší před požadavkem. Při odpovědi GET, který již předběhl PUT, se převezmou jen řádky, ne intenty a cache. Před běžným převzetím a po síti se používají generation účtu/cache. Kontroly neobklopují atomicky všechna await: po await cache helperu GET znovu netestuje _putSeq ani accountGen; PUT nevyhodnotí bool helperu a znovu netestuje generace před sloučením baseline. Podmíněná změna generace nebo nový PUT právě v tomto mezikroku proto nemá popisovat univerzálně chráněnou transakci. Nejde o prokázaný únik dat mezi účty; skutečná reprodukce nebyla provedena.

Běžná PUT větev sloučí baseline v pořadí stará → odeslané changes → rozpoznané confirmed. Může vrátit true i při null body či částečné odpovědi; odeslané hodnoty pak tvoří místní minimum. Cache parser přijímá seznam sources i plochou mapu, unknown intent mapuje na null. `applyResponse` chytá část chyby preference zápisu a může provést RAM apply i bez doloženého trvalého zápisu; bool není obecný důkaz persistence. Nevydávejte proto `_put == true` za úplnou shodu serveru, disku a všech obrazovek.

Při zachycené chybě se zobrazí obecné vysvětlení a výběr zůstane místní. Není rollback checkboxů jako ve správě Moje zdroje dat. Není automatický retry při obnovení internetu. Další klepnutí může znovu vyvolat diff; po nejistém výsledku je třeba skutečný stav zkontrolovat ve správě zdrojů.

## Přeskočení a zánik State

Přeskočit ruší debounce a volá controller.next, pokud controller existuje a nejde o poslední krok. Nevolá save, nemaže výběr ani nevrací serverový stav. Pokud se uživatel ničeho nedotkl a nic neběží, tato akce nový PUT nevytvoří. Pokud už PUT nebo serializer běží, jeho další účinky tím nejsou zrušeny. Pokud byl aktivní timer zrušen, dispose jej už jako aktivní neodešle.

Skutečný dispose označí `_disposed=true`, a pouze pokud ještě má aktivní debounce, zruší jej a spustí `_save` bez await. `_safeSetState` od tohoto bodu potlačuje UI callbacky, ale síť a mutace mimo tyto callbacky tím nezanikají. Dokončení shellu nečeká na serializer jako na transakční podmínku.

[Dart unawaited](https://api.dart.dev/dart-async/unawaited.html) vyjadřuje úmyslné nečekání a samo neřeší výjimku Future. [Timer.cancel](https://api.dart.dev/dart-async/Timer/cancel.html) zabraňuje vyvolání dosud čekajícího callbacku timerem. [Flutter setState](https://api.flutter.dev/flutter/widgets/State/setState.html) volá callback synchronně a po dispose se nemá používat. Tyto aktuální oficiální API kontrakty byly čteny 25. 10. 2026; nejsou důkazem lokálního běhu připnuté verze SDK.

## Co tato kontrola prokazuje

Máme popis 94 původních jednotek ze dvou nezměněných celých zdrojů, 36 field kontraktů a 29 rolí callbacků. Přijatá původní Dart AST byla znovu použita při stejných SHA; nový parser ani aplikační test neproběhl. Syntetické příklady uvádějí očekávání a potřebné kontrolní body, nejsou úspěšným testem nebo průchodem telefonem. Screenshoty, přístupnost na zařízení, skutečné vendor připojení, serverové ukládání a alarmy mají samostatný neprovedený stav.
