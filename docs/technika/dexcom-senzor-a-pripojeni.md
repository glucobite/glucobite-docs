# Dexcom: detail, připojovací dialog a dva stavy spojení

[Rozcestník](../README.md) · [Uživatelský postup](../uzivatel/dexcom.md) · [Reference všech 68 položek](../reference/mobile/dexcom-senzor-a-pripojeni.md) · [Serverový poskytovatel](dexcom-share-provider.md) · [Společný CGM vstup](cgm-vstupni-obrazovky.md)

Dokument popisuje platný stav zdrojů ověřených 25. 10. 2026. `SensorDexcomPage` poskytuje detail zdroje, `DexcomConnectionTile` sdílí připojení s průvodcem a `DexcomShareService` spravuje vlastní síťový sběr. Změna jedné vrstvy se automaticky nepromítá do všech ostatních. Zdrojová přítomnost není potvrzení konkrétní instalace, dostupnosti cloudu ani zařízení.

## Zapojení a životní cyklus

Router vytvoří `SensorDexcomPage` pro `/sensor-dexcom`; `SensorHubPage` otevření awaituje a po návratu znovu načte příznaky zdrojů. Dexcom větev `CgmConnectStep` používá stejnou tile uvnitř `WizardIntegrationConsentGate`. Detail tuto okolní bránu sám nepřidává. Oba mají službu z DI, nikoli novou instanci pro každou obrazovku.

```mermaid
flowchart TD
  H[Senzory CGM] --> D[SensorDexcomPage]
  D --> L[Načtení místního snímku]
  L --> DB[Měření a cíle]
  L --> SS[Evidence relace senzoru]
  D --> T[DexcomConnectionTile]
  W[Průvodce a souhlas] --> T
  T --> C[Přihlašovací dialog]
  C --> S[DexcomShareService]
  T --> S
  S --> P[Telefonní cesta Share]
  S --> B[Serverové připojení GlucoBite]
```

`initState` detailu zahájí `_loadData` bez await. Metoda zapne loading, sekvenčně čte připojení, region, cíle, mini-historii a denní řádky. Volitelnou aktivní relaci rodiny `dexcom` načítá v samostatném catch; selhání této části vytvoří chybějící evidenci. Potom získá živé rodiny a jedním `setState` publikuje snímek, pokud je State mounted. Jiné chyby čtení nemají společný catch a mohou ponechat spinner. Během načítání podřízená tile není ve stromu; její nové připojení po načtení spustí vlastní stavový dotaz.

Mounted chrání zápis do zaniklého UI. Nezaručuje atomický snímek, stejný účet ani pořadí souběžných načtení. Detail nemá subscription na službu, vlastní obnovovací timer nebo callback změny od tile. Části proto mohou po připojení/odpojení nesouhlasit do dalšího načtení. Ani půlnoc sama nevyvolá nový výběr denních dat.

## Měření, čas a zobrazitelnost

Mini-historie pochází z `getRecentBySource('dexcom_share', limit: 12)`: nesmazané řádky přesného zdroje, nejnovější první. Není omezena na dnešek, stáří nebo konkrétní zaznamenanou relaci senzoru. Nejnovější DB řádek je vždy primární zdroj poslední hodnoty. `service.lastReading` je náhradou pouze při prázdné historii, ne při starším DB bodu. Z toho plyne i možnost rozdílu proti živé paměti služby.

Velké číslo podléhá společné `GlucoseDisplayGate`: chybějící čas odmítne, více než pět minut budoucnosti odmítne a stáří nejvýše 60 minut zahrne. Přijatý mírně budoucí čas tento detail vypisuje pomocí `_timeAgo` jako `<1 min`. Samostatný helper `GlucoseDisplayGate.age` sice umí omezit záporné stáří na nulu, ale aktuální karta pro tento text používá vlastní `_timeAgo`. Zamítnutí používá `CgmValueTooOldPanel(showAlarmsNote: false)` s časem a zdrojem. Historie a denní statistika touto bránou neprocházejí. Zobrazovací mez se nepřenáší jako pravidlo alarmů nebo dávkování.

V detailu se čas měření pro mini-historii a datum životnosti převádí `toLocal`. `_timeAgo` používá rozdíl proti aktuálním hodinám, celé minuty/hodiny a i budoucí čas může označit jako `<1 min`. Není to validátor. Připojovací tile `_fmtTime` čte hodinu a minutu přímo, bez `toLocal`, data a pásma; serverový UTC čas proto může mít jinou hodinu než místní historie. `_lastSync` tile se bere z paměťového měření před čekáním na GET serveru. Horní popisek **Poslední stažení** používá `_lastTime`, tedy timestamp vybraného měření, nikoli dokončení požadavku.

## Denní statistika a šipka

Denní výběr má kalendářní začátek v místní půlnoci a konec `now` zachycený při načtení. DAO zahrnuje obě hranice, vyloučí smazané řádky a vrací vzestupný čas všech zdrojů; detail následně filtruje přesný `dexcom_share`. Není zde další výběr kalibračních, nefinitních nebo jinak kvalitativně označených bodů. Funkce sama neověřuje pořadí osobních cílů.

Pro N>0 platí průměr `sum(values)/N`, minimum, maximum a `100 * count(low <= value <= high)/N`. Jde o místní repliku bodové statistiky evidované pod `CALC-DASH-TIR`, s důležitými rozdíly proti společnému helperu: prázdný den dává null a skrytou kartu, ne nuly; průměr se interně nezaokrouhluje, pouze výpis tiskne jednu desetinu. Procento tiskne nula desetinných míst. Jmenovatel je počet přijatých bodů bez časových vah nebo korekce pokrytí. Není to časově vážená serverová statistika.

Barva posledního bodu a historie má striktní `< low` červenou, `> high` oranžovou a jinak zelenou. Rovnosti jsou v pásmu. Nefinitní vstupy se zde explicitně neodmítají; NaN může propadnout do zelené větve. Přezkum netvrdí, že takový vstup v provozu nastal. Barvení samo nespouští alarm.

Trend je volání existujícího `CALC-DASH-TREND`, nikoli centroidní alarmový trend. Detail obrátí mini-historii a předá časy/hodnoty helperu. Ten potřebuje alespoň tři body; bere poslední trojici v dodaném pořadí. Sklon mezi prvním a třetím bodem používá rozdíl celých sekund dělený 60. Nulový interval dává unknown; striktní prahy jsou `>0.17`, `>0.06`, `<-0.17`, `<-0.06`, jinak stable. Rovnost 0,17 je mírný růst, rovnost 0,06 stable. Helper nemá limit mezery nebo ověření shody fyzického senzoru. Šipka sama neprokazuje čerstvost ani budoucí vývoj. [Karta společných pravidel](../medicina/zobrazeni-prehledu.md) zachovává původní identitu výpočtů.

## Evidovaná životnost

`SensorSessionService.activeForFamily('dexcom')` nejprve vybírá uživatelem evidovanou relaci známé rodiny Dexcom. Pokud ji nenajde, může použít kompatibilní běžící záznam s neurčeným nebo neznámým typem. Tento fallback není ověřením fyzické identity senzoru. `liveSensorFamilies()` posuzuje dostupné kandidáty prostřednictvím společného selektoru a pravidla živosti, při chybě vrací prázdnou množinu. `TrackedSensorLifetime` deleguje `evaluate` a společný výpis životnosti. Detail nevymýšlí vlastní délku, expiraci nebo biologickou platnost. Tyto informace nenahrazují chybějící Share metadata. [Evidence životnosti](senzorove-relace-zivotnost.md) a [její průvodce](pruvodce-zivotnosti-senzoru.md) vysvětlují vznik a úpravu relace.

## Místní a serverový stav tile

`_loadStatus` čte místní connected/region, paměťový timestamp a potom nullable `fetchServerStatus`. Úspěch publikuje pět polí. Catch vypne pouze loading, ostatní zůstanou starší nebo výchozí. `server == null` spojuje nedostupnost, chybný formát odpovědi a chybějící serverovou cestu; neznamená známé false. Tato metoda zjišťuje stav GlucoBite serveru, ne nové měření u poskytovatele.

| Místní příznak | Stav serveru | Význam a nabídka |
|---|---|---|
| true | true | Připojená karta, informace o obou cestách, Odpojit. Nový bod tím není doložen. |
| true | false | Připojená karta, informace o telefonní cestě, Odpojit. |
| true | null | Připojená karta, server nezjištěn. |
| false | true | Připojit Dexcom a varovný box se Zastavit na serveru. |
| false | false | Nepřipojená karta, případná poslední akční zpráva. |
| false | null | Nepřipojená karta; nezjištěný server se nesmí vyložit jako ukončený. |

Výroky UI o sběru 24/7 jsou vysvětlením zamýšlené architektury. Stavové pole není měření nepřerušeného provozu, úspěšného následného alarmu nebo čerstvosti každého bodu. Tile nemá vlastní časový limit platnosti serverového snímku ani průběžný odběr změn.

## Dialog a službová transakce

Formulář má dva controllery, region `ous`, skrytý pokročilý seznam a nullable chybu. Zkontroluje jen neprázdné trimované jméno a neprázdné původní heslo. Po `connect` vrátí true, nebo rozliší lokální callback předběhnutí / `lastError == account_changed`, obyčejné false a výjimku. Příznak předběhnutí patří konkrétnímu volání; pouze tvar UUID určuje variantu rady. Výběr regionu ani Account ID rada nejsou ověřením vendor účtu.

Služba má vlastní epochu a generaci účtu, login a navazující kontroly. Uložení přístupových údajů je best-effort; DI saver provádí dílčí zápisy sekvenčně. Poller začíná před dokončením serverového odeslání připojení. Serverový push může selhat bez propagace jako neúspěšný telefonní connect. True tedy není atomický commit secure úložiště, serverového spojení nebo nového CGM bodu. Tato služba je již samostatně dokumentovaná; zde se znovu neinventarizuje jejích 45 položek.

Dialog nemá vstupní `if (_loading)` guard; deaktivace se projeví při rebuild. Kliknutí mimo je blokováno `barrierDismissible: false`, systémové Zpět nemá vlastní `PopScope`. Dispose uvolňuje controllery, ale neprovádí cancellation ani disconnect služby. Výsledek true vyvolá pouze obnovení tile, bez obnovy celého detailu. Tyto hranice jsou důležité také při opuštění stránky nebo souběžné změně účtu.

## Odpojení a serverový úklid

`_disconnect` zapne flag, awaituje službové odpojení a pak zjišťuje server. Služba rotuje epochu, zastaví poller, vymaže paměť, pokusí se vyčistit uložené údaje a best-effort ukončit serverovou cestu. Konečné UI nastaví místní false i při nejistém serveru. Tento stav nepotvrzuje úspěch všech dílčích secure operací. Varování vznikne jen při čerstvém známém `server.connected=true`. `clearCredentials` používané při úklidu účtu má odlišný účel a samo neukončuje serverové spojení.

`_stopServerConnection` provádí serverový DELETE a následný GET; telefonní cestu sám nezastaví. Služba považuje úspěch DELETE i odpověď 404 za true. UI pak rozhoduje v pořadí: známé `fresh.connected=false` → zastaveno; jinak `ok=true` → ještě běží; jinak selhání. Druhá větev zahrnuje i `fresh=null` a může tvrdit potvrzený běh bez nové známé odpovědi. Jde o zdrojově doloženou podmínku k opravě textu/stavového rozlišení, nikoli zjištěný provozní incident.

Stavové a serverové akce tile nemají vlastní zachycenou generaci účtu nebo společný zámek. Mounted neruší již odeslaný požadavek. Stav přihlášeného účtu nelze vydávat za potvrzení úklidu serverové cesty předchozího účtu. Závěr o účtu a serveru musí vycházet z konkrétního výsledku příslušné vrstvy.

## Ověření a návaznosti

Všech 68 inventárních položek má individuální popis, přesný prototyp, rozsah a zdrojový SHA. Čtyřicet doplňkových polí a 28 stabilních rolí vysvětlují stav a callbacky. Časová osa rozlišuje původní jednoduchou kartu, pozdější plný detail, serverový stav, životnost, bránu stáří a opravy účtu; do této příručky je převzat pouze současný doložený stav.

Provedený důkaz je čtení implementace, uloženého AST a tematických Git diffů. Nevznikl nový běh parseru, test aplikace, HTTP požadavek, zápis databáze, skutečné přihlášení, průchod telefonu ani klinická revize. Přesnou implementaci uvádí [reference](../reference/mobile/dexcom-senzor-a-pripojeni.md), souvislosti serverového sběru [Dexcom Share provider](dexcom-share-provider.md) a [serverové časování](dexcom-zarovnani.md).
