# Starší průvodce a společná datová vrstva V1/V2

[Technická příručka](README.md) · [Uživatelský postup V1](../uzivatel/prvni-spusteni-v1.md) · [Navigace V2](pruvodce-navigace.md) · [Stránka — 84 identit](../reference/mobile/pruvodce-starsi-stranka.md) · [Cubit — 25 identit](../reference/mobile/pruvodce-sdileny-cubit.md) · [Pole a callbacky](../reference/mobile/pruvodce-v1-pole-a-callbacky.md)

Modul spojuje dvě odlišné odpovědnosti: alternativní šestikrokovou stránku `WizardPage` a `WizardCubit`, jehož datové metody používá také aktivní výchozí V2. Počet 109 zachovaných inventárních identit zahrnuje 18 třídních deklarací, 16 konstruktorů, 43 metod, 31 literálních callbacků a jednu lokální přímo volanou funkci. Třídy, 31 sekundárních polí/konstant, typedef a překryvné role nejsou další nové vykonatelné funkce. Každá z 109 identit má samostatnou referenční kartu.

## Produktový stav a dosažitelnost

Router `/wizard` vybírá `AppConfig.wizardV2Enabled`; `bool.fromEnvironment('WIZARD_V2', defaultValue: true)` znamená výchozí V2 v kódu. Hodnotu konkrétního sestavení nebo instalaci V1 tento default nedokládá. Otevření průvodce navíc ovlivňuje přihlášení a místní completed flag. Opakované spuštění z Nastavení odstraní completed a uložený postup V2, nikoli všechny osobní volby.

| Část | Současná vazba |
|---|---|
| `WizardPage`, její šest stran, `v1NextStep`, `v1PreviousStep`, `v1SkipWizard` | Alternativní V1, jen při příslušném přepnutí sestavení |
| `v1GoToStep` | Definované omezené API 0–5; při cíleném hledání nebyl nalezen aktivní externí produkční caller |
| `restoreFromServerThenLoad`, `restoreRecommendedTargets` | Konkrétní současné callery ve V2; samotná V1 factory tyto cesty nepoužívá |
| Načítání, settery, LLU a `completeWizard` | Sdílené s V2; jejich účinky se nesmějí označit za plošně neaktivní legacy kód |
| Dva callbacky zakázaných senzorů | Literální no-op těla; současné V1 dlaždice je při `enabled=false` nevážou na klepnutí |

V1 používá `WizardState.totalSteps=6`; starší komentář o sedmi krocích není platným pořadím UI. V2 má vlastní `WizardController`, seznam a ukládání pozice, nikoli navigaci `v1*`.

## Vytvoření a načítání

`BlocProvider.create` V1 získá čtyři služby z registrace, provede detekci jazyka z vnějšího kontextu a zahájí `loadExisting` bez čekání. Callback vrací Cubit, nikoli Future. Provider vytvářenou instanci později uzavírá; uzavření nezruší automaticky již rozběhnuté operace. V2 factory používá navíc obnovu ze serveru a volitelnou synchronizaci konfigurace per.

`restoreFromServerThenLoad` má oddělené pokusy obnovy aplikačních voleb a konfigurace per, potom načítání. Obnova aplikačních voleb v režimu `onlyMissing` připouští také seedované placeholdery. Obnova per s `force` obchází interval mezi pokusy, ne kontrolu již přítomných hodnot. Nelze ji vydávat za plošné přepsání všech voleb serverem.

`loadExisting` postupně čte místní nastavení. Následně se pokusí načíst profil; dvojici číselných mezí s `high > low` uloží jako canonical mmol/L, i když místní meze už existovaly. Profilový try/catch pokrývá také jeho převody a zápisy, ale není obecným catch všech předchozích getterů nebo následujícího emitu. Cíle převede pro display jednotku, trendové prahy ponechá canonical. E-mail LLU může načíst, heslo ne; stav přihlášení čte ze služby.

Načítání a průběžná editace nemají společný revizní token. Pozdější emit může přepsat novější změnu ve formuláři. `UserSettingsService._safeRead` navíc může chybu čtení převést na null a následný getter použije default; default není důkaz, že klíč nikdy neexistoval.

## Jednotky, výchozí hodnoty a validace

| Vrstva | Hodnota nebo pravidlo | Meze výkladu |
|---|---|---|
| `WizardState` při konstrukci | Číselné defaulty 3.8/7.8; oddělené statické mg/dL konstanty jsou 68/140 | Konstruktor low/high podle předané jednotky automaticky nepřepočítá; načtení a změna jednotky mají vlastní postup |
| `UserSettingsService` a obnova cílů | 3.9/10.0 mmol/L | Programová výchozí nastavení, nikoli individuální odborné určení |
| Canonical cíle | mmol/L; display mg/dL přes faktor 18 | `CALC-LOCAL-GLUCOSE-CONVERSION`: do mmol/L jedna desetinná pozice, do mg/dL celé číslo |
| Přímé settery cílů | Emit před čekaným zápisem; převod podle právě použité jednotky | Neprovádějí celkovou kontrolu konečnosti/pořadí low<high |
| V1 cílové posuvníky | Low 2–5 / 36–90, high 6–15 / 108–270 | Clamp thumb nevrací chybný stav do povoleného rozsahu |
| V1 trendové posuvníky | Čísla 4–12 a 2.5–6; krok 0.1 | Čísla zůstávají mmol/L i při textovém suffixu mg/dL |

`setGlucoseUnit` při stejné jednotce pouze uloží jednotku. Při změně odvodí canonical meze ze starého stavu, převede display, emitne nový stav a postupně zapíše jednotku a obě canonical meze. Není resetem na defaulty ani atomickou operací; série zaokrouhlení není bezeztrátová. Getterová heuristika cíle nad 20 má existující `CALC-LOCAL-TARGET-HEURISTIC`; neznamená nové fyziologické pravidlo.

Podmíněný nesoulad V1 trendového suffixu při mg/dL se týká této stránky a jejích přímých setterů. V2 `ThresholdsStep` provádí `toDisplay`/`toCanonical`, proto se na něj tvrzení nerozšiřuje. Jde o source-only podmínku, ne popis skutečného incidentu.

`_TargetRangePreview` vytváří jen ilustrační poměry barevných ploch: volí max podle jednotky, omezuje frakce a flex. Nečte CGM, čas ani pacientskou populaci a neměří TIR. Přesný postup má vlastní karta metody a technická heuristika; není klinickou metrikou.

## Volby a callbacky UI

`BlocConsumer.listenWhen` sleduje jen změnu `currentStep`; builder se může aktualizovat i pro jiné změny. `PageController` vzniká v `initState`, dispose jej uvolní. `_animateToPage` vrací void a ignoruje Future animace s parametrem 300 ms. Není bariérou uložení dat ani změřenou latencí zařízení.

Výběry jazyka, jednotky, pera a senzoru předávají hodnoty Cubitu; void UI callback obvykle zahájí asynchronní setter a na jeho Future nečeká. Chyba zápisu tedy není automaticky převedena na chybovou hlášku formuláře. `enabled` u `_PenOption` je pevné pole true, nikoli volitelný parametr konstruktoru. `_SensorOption` má naopak parametr `enabled=true` a u vypnuté dlaždice odpojí onTap. Zakázané body nejsou důkazem chybějící podpory stejného senzoru jinde.

Tři typy pera zapisují jen `pen_type`; nevytvářejí konfiguraci přiřazeného inzulinu. `setSensorType` zapisuje jen místní volbu, neodpojuje služby ani nemaže historii. Pevný šestikrokový seznam nevypouští LLU stránku po volbě none.

## Připojení LibreLinkUp

Pole mají vlastní controllery; e-mail se zkopíruje při prvním builderu, ne při každém pozdějším načtení. Heslo se nepředvyplňuje. `setLluEmail` a `setLluPassword` mění jen stav; samotné úpravy nemají persistentní zápis. V1 kontroluje `isEmpty`, ne trim či e-mailový pattern.

`lluLogin` emitne loading, zachytí vstupní credentials a generaci účtu a čeká na `connectWithResult`. Při potřebě osoby opakuje výběr přes callback. Dialog neumožňuje zavření klepnutím mimo něj; Cancel vrací null a Follow až vybrané ID. Null a nevyřešená volba končí před zápisy credentials v Cubitu. Služba mohla dříve vykonat vlastní účinky; nejde o transakční undo.

Při `accountChanged` nebo změně generace vrátí chybu; předběhnutý connect služby je rovněž mapován na accountChanged. Jen tato větev před emitem výslovně kontroluje `isClosed`. Nejde o univerzální generační guard před každým dalším zápisem. Běžná neúspěšná odpověď jiného druhu naopak nejprve vede k uložení e-mailu i hesla, pak k error stavu. Na úspěchu je loggedIn emitováno před čekáním na historii. Počet importovaných řádků se nevyhodnocuje a `serverError` z connect výsledku Cubit samostatně neukáže. Bez vnějšího catch/finally může pozdější chyba opustit Future po již viditelném úspěchu.

Samotná služba má svoje epochové a account guardy a polling; jejich úplné chování je popsáno v [referenci LibreLinkUp](librelinkup-sluzba.md). Zde byly pro návaznost přečteny vymezené rozsahy, nikoli znovu celý výklad služby. Caller guard nelze zaměnit za garanci, že nikdy nedojde k částečnému místnímu zápisu.

## Dokončení a částečné účinky

`completeWizard` nejprve nastaví `saving=true`, poté vyčká na zápis `completed=true` a na `_saveDefaultNotifThresholds`. Až potom odvodí kanonické cíle, zahájí profilový PUT s catch a heartbeat bez čekání na jejich dokončení a emitne `saving=false`. Oba síťové Future nejsou bariérou návratu. Catch profilového PUT vrací prázdnou mapu, nikoli void. Dřívější completed flag po pozdější chybě nemusí být vrácen; tato již známá mez používá `FIND-D3-705` a jeho původní historické důkazy zůstávají platné pouze pro svůj tehdejší SHA.

Seeding vždy zapíná sedm jednotlivých typů alarmů. Rising/falling používají hodnoty stavu. Rapid-rise/fall threshold 0.2 mmol/L/min a delay 15 minut se doplňují jen při nepřítomnosti klíčů a označí jako seedované. Přítomná nula se od absence liší. Low/high se zapisují přes službu a její zrcadlení canonical cílů. Sekvence nemá společnou transakci a návratová `Future<bool>` potvrzení preferences se nevyhodnocují. Ladicí výpis hodnot z cache není test diskové persistence.

Hlavní přepínač notificationsEnabled, backgroundMonitoring a systémová oprávnění se tímto helperem nezapínají. Pozdější doručování závisí na dalších vrstvách. `v1SkipWizard` naproti tomu provede jen saving, completed a saving; nespouští seeding, profilový PUT ani heartbeat. Oba UI odchody potom zahájí sync bez čekání na jeho výsledek a při mounted přejdou na Dashboard. Error callback sync vrací `SyncResult`, nikoli `SyncOutcome`; běžný offline či částečný návrat není vyhozenou chybou.

`mounted` chrání navigaci po čekání, ne konzistenci všech zápisů. `Bloc.emit` po close může vyhodit a stejné stavy mohou být filtrovány knihovnou. V této vrstvě nejsou globální zámky nebo plošná idempotentní transakce nad volbami, profilem a synchronizací.

## Ověření a hranice důkazu

Dne 26. října 2026 byly přečteny oba celé zdroje, všech 27 tematických historických diffů a konkrétní registrační, datové a knihovní návaznosti. Existující úspěšná AST se stejnými SHA byla pouze převzata. Neproběhl nový parser, spuštění aplikace, login, zápis preferences, databáze, síťový průchod, test ani práce se zařízením.

Každá reference uvádí svůj přesný source SHA a rozsah. Rozhodovací a chybové scénáře jsou **NOT_EXECUTED**: zkontrolované očekávání podle kódu, nikoli nový běhový výsledek. Výchozí klinicky působící čísla a UI texty se zde neprohlašují za odborně schválené cíle. Chronologie změn a podrobné doklady zůstávají v pracovní evidenci; datum čtení neprokazuje instalaci konkrétního sestavení.

## Technická karta ilustračního náhledu

`CALC-WIZARD-V1-RANGE-PREVIEW` používá low, high a unit. Přesná hodnota unit=`mmol/L` zvolí maximum 15, jiná větev 270. Definuje a=clamp(low/max,0,1), b=clamp(high/max,0,1), c=clamp(b−a,0,1). Tři flex jsou postupně clamp(round(100a),1,99), clamp(round(100c),1,99) a clamp(round(100(1−b)),1,99). Minimum 1 znamená nenulový grafický díl také pro nulovou frakci; součet flex nemusí být 100. Výsledkem jsou relativní layout váhy, nikoli naměřená procenta, terapeutické cíle nebo TIR. Není zde vlastní finite/pořadí guard a špatný vstup není touto ilustrací odborně opraven. Zdroj: `wizard_page.dart:472–513`, přesný pin v referenci. Hraniční scénář náhledu je zdrojově odvozený a NOT_EXECUTED.

## Připnuté knihovní kontrakty

`SOURCE-LOCAL-PREFERENCES-2-5-5` je již existující primární knihovní zdroj, zde pouze znovu propojený: měnění cache před platformním zápisem a `Future<bool>` nejsou doklad diskové persistence. Nevzniká druhá identita stejné knihovny.

`SOURCE-LOCAL-BLOC-PROVIDER-8-1` pokrývá jen přečtené místní rozsahy bloc 8.1.4 `bloc_base.dart:87–113,165–175` a flutter_bloc 8.1.6 `bloc_provider.dart:33–46,118–134`. Týká se emit/close a create/lazy/dispose, ne celé knihovny nebo současné vzdálené verze. SDK `PageController.animateToPage` byl přečten samostatně ve vymezeném rozsahu `page_view.dart:188–220`; vrací Future a může před layoutem pouze uložit cílovou stránku. Žádný z těchto zdrojů neprokazuje nový runtime průchod.
