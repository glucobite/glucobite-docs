# FreeStyle Libre: detail, místní snímek a připojovací ovladače

[Uživatelský postup](../uzivatel/libre-pripojeni.md) · [Úplná reference stránky](../reference/mobile/libre-senzor-stranka.md) · [Telefonní služba LibreLinkUp](librelinkup-sluzba.md) · [Řídicí vrstva nastavení](nastaveni-stav.md)

Stránka propojuje dva odlišné pohledy: horní informační karty drží místní snímek měření a denních statistik, spodní připojovací sekce sleduje `SettingsCubit`. Nejde o jeden společný živý stav. Přihlášení, vybraný člověk, existence timeru, přijatá glykémie, místní uložení, serverová vazba a doručení alarmu mají různé podmínky úspěchu.

Popis vychází z aktuálních těl a skutečných návazností. Samotná aplikace, účet poskytovatele, HTTP, úložiště, databáze ani telefon v tomto dokumentačním bloku spuštěny nebyly.

## Vstup, vlastníci a životnost

V Menu vede **Senzor** na rozcestník **Senzory (CGM)** a jeho karta **FreeStyle Libre** na `/sensor-libre`. Router nejdříve prověřuje přihlášení GlucoBite a dokončení úvodního průvodce. Podrobnosti vytvoří vlastní `SettingsCubit` s pěti sdílenými závislostmi, zatímco instanci `LibreLinkUpService` získávají ze společné registrace. Zavření stránky službu samo neodhlašuje.

Provider začne `loadSettings` bez await na stránce. Horní `_SensorLibreViewState.initState` nezávisle zahájí `_loadData` a samostatný `_loadServerPatientStatus`. Tyto tři operace nemají společnou dokončovací bariéru. Pomalý serverový status tedy neblokuje místní karty, ale místní čtení může stále běžet odděleně od připojovací sekce.

Vytvořený `SettingsCubit` čte mnoho nastavení sekvenčně. Po dokončení vydá celý `SettingsState`; jeho nečistě načítací změna může přes `onChange` vyžádat samostatný debounced push nastavení, pokud je služba registrovaná. To není přihlášení LLU ani obnovení měření.

Stránka nemá vlastní odběr glucose streamu, časovač ani pozorovatele návratu aplikace. Změna služby nemusí překreslit horní karty. Překreslení samotného `BlocBuilder` ve spodní části neobnoví rodičovský snímek. Po návratu z této stránky rozcestník znovu načte své příznaky připojení; není to nový CGM fetch.

## Co dělá Obnovit data

Tlačítko **Obnovit data** i gesto stažení seznamu volají pouze `_loadData`:

1. Nastaví loading a nahradí celý seznam spinnerem.
2. Sekvenčně přečtou dolní a horní osobní cílovou mez.
3. Vezmou `sensorInfo` a `lastReading` z paměti sdílené LLU služby.
4. Pokusí se načíst místní běžící evidenci rodiny Libre. Chyba této jediné části se mění na `null`.
5. Načtou pozitivně rozpoznané živé rodiny senzorů pomocí společného helperu.
6. Zachytí nynější čas a místní půlnoc a z DAO získají nesmazané body včetně obou časových mezí.
7. Spočítají bodové statistiky a při stále připojeném widgetu uloží jedenáct datových položek a `loading=false`.

Metoda nevolá login, graph, historii LLU ani serverový patient status. Zobrazené změny mohou pocházet z práce, kterou dříve provedl jiný poller nebo synchronizace. Žádost o lokální obnovení není potvrzení nového měření u poskytovatele.

Celá metoda nemá vnější catch/finally. Chyba některého nezachyceného čtení může ponechat spinner bez zvláštního chybového panelu. Mounted kontrola chrání finální přístup k UI, nikoli shodu účtu nebo pořadí souběžných načtení. Neexistuje zde vlastní single-flight, cancellation, generační token ani compare-and-swap výsledku. Jednotlivé vstupy nejsou odebrány atomicky.

## Význam připojovacích stavů

| Zobrazení nebo hodnota | Z čeho skutečně vzniká | Co samo nepotvrzuje |
|---|---|---|
| Zdroj dat: Libre API | `LibreLinkUpService.isLoggedIn`, tedy nenull token v paměti | Platnost tokenu, vybraného člověka ani čerstvé měření |
| Status: Aktivní | Nenull poll timer služby | Úspěšný současný cyklus nebo doručení bodu |
| Připojeno u maskovaného e-mailu | `SettingsState.lluLoggedIn` a uložený text e-mailu ve stavu cubitu | Atomickou shodu horních karet a služby |
| Serverové upozornění | Samostatný String `patient_status` | Úplný provozní stav serverové zálohy |
| Žádné serverové upozornění | Jiný řetězec, `null`, chyba nebo nepřítomný klient | Úspěšné serverové spojení |

`_loadServerPatientStatus` se z této stránky volá pouze při otevření. Jen přesná `patient_missing` a `patient_selection_required` vytvářejí dvě výstrahy. Neznámý řetězec či `null` se nezobrazují jako zelená potvrzenka. Pozdější připojení, odpojení ani Obnovit data tento uložený status znovu nečtou. Pro nový pokus o jeho načtení je nutná nová životnost stránky.

Horní karty čtou část stavů přímo ze služby při buildu, jiná čísla z místního snímku. Spodní sekce má vlastní emity cubitu. Mohou proto současně ukazovat údaje z různých okamžiků, aniž to dokládá skutečný incident konkrétního účtu.

## Aktuální číslo, barva a čas

Aktuální hodnota pochází z `lastReading` LLU služby, nikoli z posledního řádku databáze. Při `null` se karta vůbec nevloží. U přítomné hodnoty rozhodne [společná zobrazovací brána](../medicina/cgm-a-cas.md): timestamp musí existovat, stáří nesmí přesáhnout 60 minut a budoucnost nejvýše pět minut. Obě krajní tolerance se přijímají. Nepoužitelné stáří nahradí číslo panelem `CgmValueTooOldPanel`; v tomto detailu je vypnut jeho samostatný dodatek o alarmech.

Jde o zobrazení. Tato brána neřídí dnešní statistiky, ukládání, alarmy nebo dostupnost návrhu dávky. Aplikační časové meze zde nepředstavují nově doložené klinické doporučení.

Číslo se tiskne na jednu desetinu a vždy s textem `mmol/L`, bez přepnutí podle jednotkové preference tohoto widgetu. Barva je pevná: červená pod 3,9, oranžová nad 10,0 a jinak zelená, včetně obou hranic. Osobní cíle denní statistiky tyto dvě barvy nepřenastavují. Pomocník barvy sám netestuje konečnost vstupu.

`_timeAgo` používá celé minuty a hodiny skutečných hodin telefonu. Pod jednu minutu dává `<1 min`, pod hodinu počet minut a dále hodiny se zbytkem minut. Samostatně takto označí i budoucí čas; běžné zobrazení jej předem omezuje společnou bránou. Text i brána se přepočítají při buildu, nikoli automaticky každou minutu. Datum aktivace a konce se převádí do místního pásma telefonu a formátuje bez sekund a názvu pásma.

## Dnešní statistika je bodová a zahrnuje všechny zdroje

**Členská varianta stávajícího CALC-DASH-TIR.** Čtení `GlucoseReadingDao.getByTimeRange` filtruje `isDeleted=false` a čas, ale zde nemá filtr zdroje, user_id, kalibrace nebo kvality. Pod titulkem Libre tak může statistika zahrnout i jiné nesmazané místní zdroje.

Pro neprázdný seznam hodnot v mmol/l jsou vzorce:

- průměr = součet hodnot / počet řádků,
- minimum a maximum = postupná porovnávací redukce,
- TIR = 100 × počet hodnot splňujících dolní cíl ≤ hodnota ≤ horní cíl / počet řádků.

Jmenovatel je počet bodů, nikoli měřený čas. Neprovádí se převzorkování, doplnění mezer, odstraňování stejných časů z různých zdrojů ani časové vážení. Častější zdroj má vyšší váhu. Neexistuje vlastní finite filtr nebo kontrola pořadí cílových mezí; například NaN může poškodit součet a do pásma se nezapočte.

Při prázdné řadě zůstanou statistiky `null` a celá karta chybí. To se liší od společného helperu vracejícího nuly pro prázdnou řadu. Průměr a min/max se zaokrouhlí až při tisku na jednu desetinu, TIR na celé procento; samotný stránkový průměr není předem zaokrouhlený.

Osobní meze dodává `UserSettingsService` s fallbackem 3,9 a 10,0 mmol/l. Getter může staré uložené číselné hodnoty nad 20 převést z mg/dl, aniž tím přepisuje úložiště. Žádný z těchto předvolených údajů zde není nově posouzen jako vhodný cíl pro konkrétního člověka. [Výklad bodových podílů](../medicina/zobrazeni-prehledu.md) odlišuje tento výstup od časově vážených serverových statistik.

| Ručně odvozený vstup | Výsledek této stránky |
|---|---|
| Dva body 4 a 12; osobní pásmo 4–8 | Průměr 8; min/max 4/12; TIR 50 % |
| Tři řádky ve stejný čas: 4, 4, 12; pásmo 4–8 | Průměr 6,666…; TIR 66,666… %; duplicitní čas sám řádky nesloučí |
| Jediný bod 9; osobní pásmo 4–8 | TIR 0 %, ale pevná barva aktuální hodnoty 9 by byla zelená |
| Žádný bod dneška | Karta statistik chybí; není to TIR 0 % |

Tabulka je odvozená ze zdroje a nebyla vykonána jako nový test.

## Životnost: nejdříve místní evidence, potom LLU fallback

`activeForFamily('libre')` nejdříve vybírá běžící známou rodinu Libre, potom neznámý nebo neurčený typ jako kompatibilní fallback. Není to detekce fyzické identity. Chyba čtení evidence vytvoří `null`, takže může zviditelnit LLU fallback. Společný `TrackedSensorLifetime` počítá čísla i formulaci podle `SensorSessionService` a pozitivně známých živých rodin.

Je-li místní evidence přítomná, očekávaný konec a hlavní odpočet pocházejí z ní. Aktivace hlášená LLU může zůstat vidět vedle nich. Tyto dva údaje nemusí mít stejný původ. Bez místní evidence a při dostupné aktivaci používá detail modelová LLU metadata: očekávaný konec a `remaining` podle společného katalogu 14/15 dní. Raw lifetime pole neposkytuje této stránce nový vlastní počet dní. [Evidence životnosti](senzorove-relace-sluzba.md) a [uživatelský postup výměny](../uzivatel/zivotnost-senzoru.md) mají samostatný výklad.

### Záložní proužek z celých hodin

<a id="calc-libre-fallback-lifetime-bar"></a>
**CALC-LIBRE-FALLBACK-LIFETIME-BAR** je vlastní softwarové pravidlo této stránky, doložené čtením kódu.

Vlastní `_RemainingBar` používá `remaining.inHours / 24 / totalDays` a omezí podíl na 0–1. Text je celé dny a zbytek celých hodin. Barva je zelená jen nad 30 %, oranžová nad 10 % a jinak červená. Přesně 30 % je oranžové a přesně 10 % červené. Není to stejná mapa stavů jako společný widget místní evidence a minuty se ztratí již před poměrem.

Při modelu 15 dní a 36 zbývajících hodinách je podíl 0,1 a barva červená; 108 hodin dává 0,3 a oranžovou. Při zbývajících 36 hodinách a 59 minutách se stále počítá 36 hodin. Jde o ruční odvození tohoto zobrazovacího kódu, nikoli nový runtime nebo potvrzení funkčnosti senzoru. Konstruktor nevynucuje kladný jmenovatel ani nezápornou dobu; běžný caller používá katalog a getter, které svůj vstup omezují.

## Přihlášení a syntaktická kontrola e-mailu

<a id="calc-libre-email-shape"></a>
**CALC-LIBRE-EMAIL-SHAPE** je vlastní softwarové pravidlo této stránky, doložené čtením kódu.

Spodní **Režim připojení** je pouze informační dlaždice bez `onTap`: **Libre přes LibreLinkUp (potřebuje internet)**. Nepřepíná uložený legacy `connectionMode`, Bluetooth ani NFC. Následuje **LibreLinkUp přihlášení**. Při nepřihlášeném stavu jsou nové controllery prázdné; uložený e-mail ani heslo se do nich automaticky nevyplňují.

`jePlatnyLluEmail` nejdříve trimuje kopii. Odmítne prázdno a jakýkoli whitespace, vyžaduje právě jeden `@` s neprázdnou levou částí a doménu s tečkou, která není na začátku nebo konci. Vnitřní zdvojené tečky a další nezakázané znaky neřeší. Jde o vlastní filtr překlepů, nikoli ověření existence účtu nebo úplnou e-mailovou normu. Heslo se posílá přesně, bez trimování a bez místní kontroly neprázdnosti.

Po průchodu kontrolou se vymaže inline chyba a nastaví spinner. Tlačítko se při následujícím buildu deaktivuje, textová pole zůstávají aktivní. Metoda nemá vlastní vstupní busy guard. Try/catch zahrnuje pouze `cubit.lluLogin`; loguje typ výjimky, nikoli zde text hesla. Finally vrátí busy, pokud formulář stále existuje. Chooser běží až za tímto finally a mimo původní catch.

U úspěšného cubit emitu může rodič formulář odstranit dříve, než jeho Future skončí; mounted pak zastaví jen další práci tohoto UI. Již zahájené službové a úložné kroky se tím nerollbackují. Po chybě úložiště může být část připojení dokončená, i když result zůstane `null` a UI použije obecný text „nic se nezměnilo“.

Běžný nenull `loginFailed`, `error` nebo `noConnections` se v tomto formuláři nepřevádí na samostatné zobrazení `result.message` či `serverError`. Obecný chybový SnackBar patří pouze větvi `result == null`, zvláštní zpráva `accountChanged` se řeší v chooser helperu. Absence hlášky není důkaz úspěchu.

## Volba člověka a meze zrušení

[Samotné rozhodovací pravidlo](librelinkup-sluzba.md#calc-llu-patient-choice) zůstává společné; tento modul přidává dialog a jeho opakovací smyčku. Dialog nepředvoluje prvního člověka. Klepnutí na řádek pouze označí ID; **Sledovat** vrátí toto ID a teprve caller znovu připojuje. **Zrušit** vrací `null`. Klepnutí mimo je zakázané; bez dalšího důkazu nelze tvrdit, že je blokované i systémové Zpět.

Při `patientNotFound` se znovu ukáže i příslušné vysvětlení a další nabídka. Loop pokračuje, dokud výsledek vyžaduje volbu. Prázdná nabídka umožní zrušení; tlačítko Sledovat bez výběru není aktivní. Při potvrzení dřívějšího uloženého člověka se používají poslední options z cubitu, nikoli zvláštní předchozí obnovení seznamu.

Zrušení smaže `_pendingLlu` v cubitu a nepoužije jeho secure settery pro právě odložené údaje. Není to obecná garance „před volbou se nic nezapsalo“: předchozí login mohl změnit token, hlavičky a preference zrcadla. Ani existující starý poller se čekáním na volbu obecně nezastavuje. Po některých výsledcích, které už volbu nepotřebují, cubit e-mail a heslo uloží i při neúspěchu připojení pro příští start. Tyto konkrétní hranice popisuje [služba](librelinkup-sluzba.md).

## Odhlášení a opakování serverové části

**Odhlásit** nemá další potvrzovací dialog ani vlastní busy flag. `lluLogout` nejprve deleguje service disconnect, potom sekvenčně maže secure e-mail a heslo a emituje nepřipojený stav. Lokální stop/cleanup, serverový DELETE a oba secure deletes nejsou společná transakce.

Při false a dostupném messengeru se vloží desetisekundový SnackBar **Na serveru se nepodařilo odpojit** s **Zkusit znovu**. Jeho akce opakuje jen serverový disconnect a při dalším false znovu nabízí stejnou chybu; není tu automatický timer, backoff ani limit ručních opakování. Při true použije zprávu **Serverová záloha odpojena.** Helper může vrátit true také bez serverového klienta a bez HTTP; není to nezávislé měření budoucího stavu serveru.

UI helpery po await neověřují mounted zachyceného messengeru a nemají vlastní catch pro všechny závislé chyby. Selhání secure deletes může nastat po části lokálních či serverových účinků a varovnou false větev obejít. Zavření stránky samo již zahájené odpojení nestornuje. Běžné odhlášení účtu GlucoBite nebo jeho změna používají jiné úklidové cesty, které serverovou vazbu záměrně nemusí vypnout.
