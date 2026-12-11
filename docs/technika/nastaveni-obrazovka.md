# Obrazovka Nastavení a systémové dialogy

Rozložení NS-1 níže je doložené aktuálním zdrojem. Původní počty symbolů a izolovaných kontrol vymezují starší datované přezkumy; nový helper nemá nový pixelový ani telefonní důkaz a ostatní části Nastavení se tím znovu nepřejímají.


[Technika](README.md) · [Nastavení pro uživatele](../uzivatel/nastaveni.md) · [Řídicí stav](nastaveni-stav.md) · [Nerušit](alarm-dnd.md)

**ID:** MOD-SETTINGS-UI. **Vlastník:** mobil. **Vydání:** [evidence](../zmeny/vydani.md). **Ověření:** Výchozí přezkum popsal 130 symbolů tří souborů a vybrané tehdejší metody a callbacky prošly 68 izolovanými kontrolami. Současná změna odhlášení má samostatné statické čtení 16 dotčených či nových jednotek; dřívější kontroly novou odesílací větev neověřují. Kompletní Flutter stromy byly čteny, nikoli vykresleny. Čas dvou helperů byl pro deterministické hranice nahrazen pevným časem fixture. Žádný skutečný účet, systémové nastavení, telefon ani oznámení se nepoužily.

## Od systému k jednotlivé volbě

SettingsPage vytváří přes BlocProvider nový SettingsCubit z pěti závislostí. Ihned zahájí loadSettings. _SettingsView sleduje SettingsState; do konce načítání zobrazuje jediný indikátor. V řídicím načítání není obecný chybový stav, takže chyba některé závislosti může ponechat načítání.

Následující tabulka vymezuje aktuální dosažitelný obsah. Starší veřejné metody Cubitu nejsou automaticky položkami stránky.

| Sekce | Prvky | Odpovědná cesta |
|---|---|---|
| Profil/vzhled | Jazyk, barevný akcent, editor přehledu | setLanguage; AccentColorTile; openDashboardLayoutEditor |
| Glykémie | Jednotka a vyhlazování grafu | setGlucoseUnit; setCgmSmoothingEnabled |
| Inzulin a pera | Viditelnost prostřiků, pokročilé IOB | samostatné dlaždice prostřiků a IOB |
| Aplikace na pozadí | Monitorování, oprávnění, zdravotní stav přenosu, Nerušit, test | vlastní lokální State a systémové služby |
| Soukromí | Biometrická preference, souhlasy, moje data | setter; /consents; /my-data |
| ChatGPT | Přihlášení a odhlášení asistenta katalogu | Samostatná ChatGptSekce mezi soukromím a O aplikaci |
| O aplikaci | Verze, aktualizace, kontakt, původ nutričních dat, metoda bolusu, zásady soukromí, délka grafu | AppBuildInfo; NewerVersionTile; KontaktTile; informační dialogy; setter |
| Podpora | Diagnostika, průvodce, odhlášení, patička | /diagnostics; resetWizard→/wizard; potvrzení→logout→/login |

V ne-loading větvi zůstává SafeArea; seznam nyní skládá NastaveniSeznam se spodním odsazením 96 + max(viewInsets.bottom, viewPadding.bottom, systemGestureInsets.bottom) z jeho vlastního MediaQuery kontextu. Pouze pro tento seznam kopíruje ScrollBehavior s overscroll:false. Společné výběrové spodní panely ale vlastní SafeArea ani rolování nepřidávají. Vizuální chování při zvětšeném písmu nebo klávesnici nebylo ověřeno.

Reference: [všech 108 symbolů stránky](../reference/mobile/nastaveni-obrazovka.md) a [přesných budíků a aktuálního potvrzení odhlášení](../reference/mobile/nastaveni-systemove-dialogy.md).

## Kontakt vlastní instance

V části O aplikaci leží mezi upozorněním na novější verzi a původem nutričních dat KontaktTile. Stránka sama neuchovává kontaktní adresu a neotevírá mailto vlastním callbackem. Komponenta čte kontakt přes sdílený ApiClient ze serveru, zobrazuje tři výsledné stavy a umožní klepnutí jen při použitelné adrese. Závislost na serveru, starší 404 a návrat z pošty popisuje [průchod kontaktu](kontakt-a-provozni-nastaveni.md); poštovní zprávu aplikace sama neodesílá.

## Výběrové panely a persistence

Jazyk nabízí cs/en/sk, jednotky mmol/L a mg/dL, graf 3/12/24hodin. Vybraný řádek ukazuje stav zachycený při otevření. I opětovné klepnutí na stejnou volbu spustí callback.

`_showPicker` zavolá asynchronní `onSelected` bez await a ihned provede Navigator.pop. Future vrácený panelem tedy dokládá jeho uzavření, nikoli potvrzené uložení. Chyba callbacku se v panelu nezachytí. Cubit navíc u řady voleb nejprve mění UI a teprve potom ukládá. Podrobnosti persistence patří do [místních nastavení](mistni-nastaveni.md).

Výběr jednotky zde žádná čísla nepřepočítává. Biometrický přepínač neprovádí ověření zařízení a nezískává nové přihlašovací údaje. Informační dialog bolusu pouze skládá čtyři lokalizované odstavce; algoritmus se jím nepřepíná. Zásady soukromí nejsou přijímání či odvolání souhlasů.

## Monitorování: přání, proces a nová data

Monitorovací dlaždice vlastní tři oddělené hodnoty:

- `enabled` je kanonická preference monitorovat.
- `running` je odpověď služby, zda běží její proces.
- `health` nese časové značky a poslední chybu.

Přepínač používá enabled. Vypnuto je šedé; zapnuto a běží zelené; zapnuto, ale služba neběží oranžové. UI může mít i enabled=false při stále running=true; přepínač zůstane vypnutý, zatímco část diagnostiky podle running ještě viditelná. Žádná barva služby nedokládá aktuální měření.

initState načte stav a založí 15sekundový Timer. _loadStatus postupně čeká na isRunning, isEnabled a getHealthSnapshot a teprve potom zapíše trojici do UI, pokud je mounted. Nemá generaci požadavku ani zámek, takže dvě překrývající se obnovy se mohou dokončit v opačném pořadí. Izolovaná zkouška prokázala přepsání novějšího running starší odpovědí.

Skutečné isEnabled zachytí chybu a vrací false. isRunning deleguje pluginu bez vlastního catch. getHealthSnapshot chrání reload, nikoli počáteční getInstance nebo všechny typové převody klíčů. Proto původní UI _loadStatus může selhat bez zobrazení vlastní chyby a ponechat starý stav. dispose zruší Timer; rozběhlé čtení doběhne, mounted zabrání jeho zápisu do zaniklého State.

Zapnutí čeká na startService, potom zjišťuje výjimku baterie. Při jejím neudělení nabídne vysvětlení a navigaci do systémového nastavení. Volba Později již spuštěnou službu nevypne. Vypnutí používá stopService(vypnulUzivatel:true). Potom se obnoví panel a vyvolá okamžitý provozní tep. Obsluha nemá vlastní zámek proti dvojímu přepnutí; chyba dřívějšího kroku přeskočí pozdější. Samotné sendHeartbeatNow své chyby zachytává.

## Časy a červené CGM

Karta **CALC-SETTINGS-CGM-FRESHNESS** používá výhradně čas nejnovějšího měření `lastReadingAt`. Červené označení vzniká, když `now-lastReadingAt > 20min`. Přesně 20min ještě červené není. Chybějící měření se vypíše vlastním textem a helper vrací false; budoucí datum rovněž není stale. Tato hranice je provozní zobrazení, nikoli stejné pravidlo jako nastavitelná ztráta signálu nebo výběr použitelného vstupu dávky.

`_ago` vrací pomlčku pro null; budoucí čas a méně než 1min označí „právě teď“. Jinak používá celé minuty do 60, celé hodiny do 24 a celé dny. Zaokrouhluje tedy dolů přes Duration.inMinutes/inHours/inDays. Skrytí záporného stáří znamená, že špatně nastavené hodiny mohou vizuálně vypadat jako čerstvý výsledek.

Health panel se ukazuje pouze při running. Bez health nebo bez jakékoli časové aktivity zobrazí čekání na první data. Jinak oddělí poslední měření, tři cykly (FGS služba, WorkManager, popředí), poslední úspěšný push a aktuální chybu. Poslední HTTP úspěch není prezentován jako čas měření. hasActivity v datovém typu zkoumá časové značky; samotný errorCode bez nich nestačí a jeho text se může skrýt za čekáním.

| Kód | Význam popisku |
|---|---|
| no_llu_creds | Chybí přihlášení LLU |
| no_backend_token | Chybí serverový token |
| llu_relogin_failed | Přihlášení LLU selhalo |
| llu_no_data / no_readings | LLU nevrací data; text připomíná možné staré nastavení u člověka bez Libre |
| exception | Text „výpadek sítě“; samotný obecný kód neurčuje skutečnou příčinu |
| server_pull_exception | Server neodpovídá při získávání dat |
| server_no_readings | Server zatím nemá čerstvá data; přibližná poznámka o polleru |
| server_http_… / llu_http_… / push_http_… | Odmítnutí dotazu / LLU chyba / odmítnutí odeslání s nevalidovanou příponou |
| Jiný kód | Zobrazuje se beze změny |

## Oprávnění a neznámé stavy

| Prvek | Zobrazení při neznámém nebo nedostupném údaji |
|---|---|
| Oznámení | FutureBuilder používá ??false; při running ukáže stejné varování jako při zákazu |
| Baterie | FutureBuilder používá ??false; při running ukáže neudělenou výjimku |
| Přesné budíky | Catch uloží null a needsAttention(null)=false; řádek se skryje |
| Nerušit | Řádek má vlastní stav a zpracování popsané v [samostatné kapitole](alarm-dnd.md) |

Neznámý stav se tedy na této stránce zobrazuje různě. Ani červený počáteční řádek oznámení nemusí být konečným zjištěním, ani absence řádku přesných budíků neprokazuje udělení. UI pro baterii má text o spolehlivém sledování; samotné oprávnění nezaručuje úspěch všech datových cest.

ExactAlarmStatusRow je vložen i při neběžícím monitorování. Jeho observer obnovuje stav po návratu do popředí. Tlačítko nejprve request, potom cacheRuntimePermissions pro další tep a nové čtení status. Return value request se ignoruje. Chyba request nebrání aktualizaci cache a novému dotazu; cache helper má vlastní catch. Samotná tato cesta neodesílá okamžitý tep.

Oprávnění oznámení a tlačítko Opravit u baterie po await volají prázdné setState bez nové kontroly mounted. To je staticky doložená mez životního cyklu, nikoli zde provedená reprodukce pádu Flutteru.

## Testovací oznámení

Tlačítko zachytí ScaffoldMessenger, await sendTestNotification a ukáže hlášku o odeslání; výjimku zobrazí jako neúspěch. Služba vyvolá _showNotification na vysokém kanálu s typem test_notification. Obal nejprve await plugin.show a až potom await NotificationCenter.record.

Úspěch callbacku není potvrzení slyšení. Navíc chyba zápisu historie může nastat až po plugin.show: chybová hláška proto sama neprokazuje, že se oznámení vůbec nezobrazilo. Naopak nepřijetí testu vysokého kanálu samo neurčuje funkčnost samostatně nastaveného nízkého kanálu. Podtitulek UI „Když nedorazí, nedorazí ani alarm“ tento rozdíl zjednodušuje.

Nebyl odeslán žádný skutečný test.68 izolovaných kontrol vykonalo pouze onTap s výslovným nosičem služby; pořadí show/record bylo ověřeno čtením navazující implementace.

## Potvrzení odhlášení a návrat do průvodce

Dialog odhlášení vrací `true` pouze přes **Odhlásit se**. **Zrušit** i neurčitý výsledek zavření vedou k `false`; Zrušit má autofocus. Rolovatelný obsah zachovává varování o upozorňování, pozadí, fotografiích, záznamech, CGM připojení, internetu a jiném účtu. Před otevřením wrapper zkusí načíst `AppDatabase.pocetNeodeslanych`; chyba tohoto dotazu vede k neznámému počtu. Získání DB z GetIt je před tímto try a není jím chráněné. Neznámý počet není potvrzená nula.

`LogoutConfirmDialog` je stavový widget. Počáteční počet se v `initState` převezme do `_pocet`; nejde o živý stream DB a není zde `didUpdateWidget`. Při známém blokujícím součtu zobrazí soupis a při dostupném callbacku také **Nejdřív odeslat**. Callback vzniká jen s DB a registrovaným SyncService. Při stisku nejprve čeká na `sync()`, pak znovu čte počet a vrací record `(pocet, chyba)`. Blokující součet zahrnuje zdravotní řádky, operace fronty, fotografie a Syai; telemetrie je zvlášť a neblokuje. Není to počet unikátních měření ani úplný audit všech příloh.

`_odeslat` před try získá lokalizaci a nastaví čekání; uvnitř try vyvolá callback. Úspěšný text vybírá podle `!pocet.blokuje`, i pokud návrat obsahuje nenull `chyba`. Při kladném součtu použije `chyba ?? popisCs()`; prázdný řetězec se nenahradí popisem. Při výjimce ukáže chybu a ponechá předchozí počet. Po dokončení zkontroluje mounted a teprve pak uloží výsledek. Po chybě následného počítání mohla synchronizace už provést dílčí zápisy.

Při čekání se zakáže jen odesílací tlačítko. Potvrzení i zrušení odhlášení zůstává aktivní; zavření neruší Future. Metoda nemá vnitřní busy guard, generaci, vlastní timeout ani cancel token. Běžně další stisk omezí UI, ale souběžná programová volání mohou přepsat lokální výsledek podle dokončení. Samotný dialog logout neprovádí; callback synchronizace ovšem může přenášet a zapisovat data. Podrobná [reference aktuálních jednotek](../reference/mobile/nastaveni-systemove-dialogy.md#symbol-4662da735ce33f29) zachovává ID přesunutého build a jeho rozhodovacích callbacků.

Volající po dialogu kontroluje mounted, čeká na Cubit.logout a znovu kontroluje mounted před /login. Dialog sám nemaže, neodhlašuje a nezastavuje služby. Repository zvyšuje generaci účtu, zastavuje sběrače, čistí auth storage/cookies/fotky a některé další cache; při dobrovolném odhlášení nespouští wipeAllHealthData. Podrobnosti i dílčí selhání popisuje [autentizace](prihlaseni-mobilu.md) a [úklid účtu](uklid-uctu.md).

Rerun průvodce await resetWizard a při mounted jde na /wizard bez dalšího potvrzení. Jde o značky průvodce, ne výmaz zdravotních záznamů. Obě navigační akce mají chyby ponechané volající vrstvě bez vlastního try/catch.

## Meze ověření a návaznosti

68 kontrol pokrylo překlad chyb, hranice stáří včetně přesně 20min, měření proti HTTP času, sekvenci a překryv načítání, zánik vybraných State, neznámé permission stavy, DND přepnutí, true/false/null potvrzení, čekání na odhlášení, předčasné zavření pickeru a testovací hlášky. Vývojová sedmiklepová akce byla vykonána jako callback; release podmínka kDebugMode pouze přečtena.

Nosiče permission statusů, navigation, messengeru a služeb nenahrazují skutečný Flutter ani pluginy. Chybové scénáře nosiče ukazují reakci dané UI metody; nejsou dokladem běžné četnosti poruch nebo všech vnitřních cest závislostí. [Uživatelský návod](../uzivatel/nastaveni.md) a [upozornění](../uzivatel/upozorneni.md) uvádějí konkrétní kroky bez vydávání izolovaného běhu za průchod telefonem.

U6 vkládá v části Inzulín a pera mezi prostřiky a IOB [volbu automatického rozpisu dávky](rozpis-davky.md). Její zobrazení bylo ověřeno ve zdroji; dostupnost v instalaci určuje evidence vydání.


[Přesný servisní kontrakt](cgm-monitoring-rizeni.md) doplňuje uložené zapnutí, bool výsledek nativního startu, nečekané ukončení a obnovovací vlajku. UI stav není důkaz nového CGM cyklu.


<a id="ns1-seznam-a-spodni-odsazeni"></a>
## NS-1: seznam a spodní odsazení

`NastaveniSeznam` je samostatný StatelessWidget v ne-loading větvi `_SettingsView` uvnitř `SafeArea`. Vyžaduje `List<Widget> children`, předává stejný seznam do `ListView` a nic v položkách nepřidává, neřadí ani neukládá. Klíč listu je `settings-list`. List nemá vlastní nově přidaný controller nebo ScrollPhysics; lokální `ScrollConfiguration` pouze kopíruje okolní behavior s `overscroll:false`. Vypnutí indikátoru se netýká automaticky Menu, dialogů nebo všech ostatních seznamů aplikace.

Statická `spodniOdsazeni(context)` čte tři spodní hodnoty: `viewInsets`, `viewPadding` a `systemGestureInsets`. Přes zachovaný M20 reducer vybere větší hodnotu a přičte sdílenou konstantu `kSpodniOdsazeniNadFab = 96`. Hodnoty všech tří okrajů nesčítá. `EdgeInsets.only` nastavuje pouze bottom. Není zde vlastní fallback pro chybějící MediaQuery ani validace čísel.

Příklady jsou odvozené ze zdroje, nebyly vykonány: při hodnotách 0/0/0 je výstup 96, při 20/34/12 je 130 a při 288/24/16 je 384. Jde o číslo předané layoutu, nikoli měření fyzické mezery. Helper čte kontext uvnitř SafeArea; dřívější inline výraz byl v nadřazeném builderu. Samotné nahrazení 16 konstantou 96 proto nedokládá zvětšení skutečné mezery přesně o 80 na každém telefonu.

M20 porovnání má původní identitu [SYMBOL-6e0217400d204ffd](../reference/mobile/nastaveni-obrazovka.md#symbol-6e0217400d204ffd). Jeho tělo se jen přesunulo: `a > b ? a : b`; při rovnosti vybere b. Změna přídavku je mimo tento callback. Nové helperové deklarace jsou individuálně popsané v [referenci](../reference/mobile/nastaveni-obrazovka.md#ns-1-samostatny-seznam-nastaveni).

Menu používá pouze tutéž základní konstantu 96 a přičte `MediaQuery.padding.bottom`; není obalené NastaveniSeznam a nepřebírá max tří hodnot ani jeho vypnutí overscroll indikátoru. [Horní ikona a návaznost Menu](menu-rozcestnik.md#ns1-horni-nastaveni-a-spodni-rezerva) vede na tutéž `/settings` stránku jako původní řádek. `loading` větev Nastavení nadále vrací svůj indikátor a helper nevytváří.

Motivaci opravy popisuje zdrojový komentář k hlášení o konci seznamu a plovoucím plus. Tento dodatek neprováděl reprodukci závady, měření překrytí FAB nebo ověření různých OS/písem. Tlačítka a persistence podřízených dlaždic jsou oddělené dříve popsané průchody. [Návod pro uživatele](../uzivatel/nastaveni.md#otevreni-a-rolovani-nastaveni).
