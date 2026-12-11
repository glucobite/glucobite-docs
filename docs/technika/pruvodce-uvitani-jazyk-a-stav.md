# Uvítání, jazyk a podklady checklistu průvodce

[Technická příručka](README.md) · [18 aktivních jednotek a historická identita](../reference/mobile/pruvodce-uvitani-jazyk-a-stav.md) · [Profil a kontrolní shrnutí](pruvodce-profil-a-shrnuti.md) · [Uvítací tělo a návrat účtu](../reference/mobile/stavove-texty-a-pruvodce.md) · [První spuštění pro uživatele](../uzivatel/prvni-spusteni.md)

Průvodce odděluje popis kroku, uživatelovu volbu a stav, který se podařilo zjistit. Uvítání je první krok, jazyk mění stávající nastavovací cesta a závěrečný checklist dostává snapshot několika třístavových údajů. Volba senzoru sama není připojení a nepřítomný varovný hint není potvrzení, že všechny podklady nebo alarmové cesty byly ověřené.

Tato kapitola propojuje vlastní definice `WelcomeStep`, jazykový widget, model `WizardSetupStatus` a tři malé pomocníky. [Tělo uvítání a návratový pruh](../reference/mobile/stavove-texty-a-pruvodce.md) a [načítání checklistu a zjišťování CGM](../reference/mobile/pruvodce-shrnuti.md) mají samostatné individuální reference. Jejich původní rozsah ověření se zde neopakuje.

## Popis prvního kroku

`WelcomeStep` dědí z `WizardStep`. Má bezparametrový const konstruktor, pevné ID `welcome` a metodu `title(BuildContext context)`. ID se nemění podle jazyka a je odlišné od lokalizovaného nadpisu i číselného pořadí stránky. Skutečný registr `buildWizardV2Steps` jej řadí jako první.

Krok nepřepisuje základní `optional=false` ani `showFor=true`. Je tedy součástí povinného bloku, ale jeho vlastní metadata nevyžadují zadat hodnotu, nezapisují dokončení a neprovádějí test oprávnění či alarmu. Navigaci a uložený postup vlastní controller a shell. Konkrétní `build` skládá jiné samostatně popsané části; popis třídy není novým načítáním profilu nebo přepisem jejich chování.

Nadpis získává z `AppLocalizations.of(context)!.wizardV2WelcomeTitle`. Je to metoda s contextem, nikoli bezparametrový getter. Český zdrojový text je „Vítejte v GlucoBite 👋“, anglický „Welcome to GlucoBite“ a slovenský „Vitajte v GlucoBite“. Bez dostupných lokalizací tato metoda nemá vlastní fallback a non-null assertion může selhat. Vytvoření const kroku samo jazyk nadpisu nezafixuje.

## Jazykový selektor a neznámá hodnota

Soukromý `_LanguagePicker` má neměnný const seznam recordů s kódem a popiskem v tomto pořadí:

| Kód | Popisek segmentu |
| --- | --- |
| `cs` | Čeština |
| `sk` | Slovenčina |
| `en` | English |

Jde o lokální seznam voleb, nikoli stahování nebo instalaci jazykového balíku. Popisky jsou záměrně v příslušném jazyce. Ostatní texty části používají lokalizované `wizardLanguageLabel` a `wizardV2LanguageHow` z contextu.

`build` přečte lokalizace a téma a vytvoří `BlocBuilder<WizardCubit, WizardState>`. Jeho `buildWhen` porovnává pouze předchozí a současné `language`. Builder získá cubit z contextu, vytvoří segmenty z recordů a sestaví jednoprvkovou selected množinu. Pokud kód přesně odpovídá některému z recordů, vybere jej; jinak zobrazí `cs`. Shoda je case-sensitive a bez trimování. Například `EN` není totéž co `en`.

Zobrazovací fallback sám neopravuje bloc state ani uloženou hodnotu. Neznámé `language=zz` může v selektoru ukazovat češtinu, aniž by se zapsalo cs. Jde o jinou věc než běžná uživatelova volba segmentu. Pole selected se při každé příslušné přestavbě odvozuje z předaného stavu; widget nedrží druhou kopii jazykového stavu.

`showSelectedIcon=false`, seznam se roztahuje na šířku a mezi popiskem/segmenty a vysvětlením jsou mezery 8 a 6. Jde o zdrojové prezentační hodnoty; rozložení, fonty ani kontrast nebyly touto dokumentací měřené. Chybějící `BlocProvider<WizardCubit>` nebo lokalizační context nemá vlastní chybový panel.

## Co se stane po volbě jazyka

Cílové Flutter rozhraní je `void Function(Set<String>)`. Zdrojový arrow callback vezme `selected.first` a deleguje `WizardCubit.setLanguage`. Setter vrací `Future<void>`, ale tato UI vazba jeho dokončení nečeká. Tento popis neprohlašuje přesný typ arrow výrazu odvozený analyzérem; odlišuje cílový callback a delegovanou asynchronní práci.

Skutečné pořadí ve vymezených návaznostech je:

1. Cubit emituje nový `state.language` do paměti.
2. Zavolá `AppSettingsNotifier.setLocale` a čeká na jeho Future.
3. Notifier přiřadí nové `Locale` do svého pole.
4. Počká na `UserSettingsService.setLanguage`, které zapisuje jazyk do místního úložiště.
5. Teprve po úspěšném návratu zápisu zavolá `notifyListeners`; `GlucoBiteApp` jeho locale předává běžnému i force-update `MaterialApp`.

Vybraný segment tedy nemusí čekat na dokončení perzistence. Při pozdější chybě zápisu tato malá UI vazba neposkytuje catch, busy stav, rollback ani potvrzení úspěchu; z uvedeného kódu neplyne automatický návrat obou již změněných RAM hodnot. Notifikace aplikace není v setteru před čekáním na zápis. Není zde vlastní serializace více rychlých voleb.

Běžný `SegmentedButton` má `multiSelectionEnabled=false` a `emptySelectionAllowed=false`, a tyto defaulty nejsou přepsané. U normálního ovládání se proto nevyžaduje prázdná množina. Přímé syntetické zavolání callbacku s prázdnou množinou by ale selhalo na `first`; callback sám tuto situaci neošetřuje a nevaliduje ani další ručně podstrčený kód. Nejde o doložený incident při klepnutí na telefonu.

## Snapshot nastavení, ne vlastní sonda

`WizardSetupStatus` má šest final polí. Anotace immutable a const konstruktor neprovádějí žádný dotaz nebo oprávnění; pouze přijmou hotové údaje:

| Pole | Typ | Konstruktorový vstup |
| --- | --- | --- |
| `sensorType` | `String` | Povinně předaný. |
| `cgmConnected` | `bool?` | Povinně předaný, může být explicitně null. |
| `notificationsGranted` | `bool?` | Povinně předaný, může být explicitně null. |
| `batteryExempt` | `bool?` | Povinně předaný, může být explicitně null. |
| `icrSet` | `bool?` | Nepovinný, výchozí null. |
| `dndBypassActive` | `bool?` | Nepovinný, výchozí null. |

Required named parametr může být nullable: znamená povinnost argument uvést, ne kladný nebo známý stav. Konstruktor neověřuje vzájemný soulad polí a nemá vlastní datum zjištění, listener, cache nebo generation guard. Snapshot se neobnovuje sám.

Související top-level typedef `WizardSetupStatusLoader` má kontrakt `Future<WizardSetupStatus> Function(String sensorType)`. Je to pojmenovaný typ funkce, nikoli další vykonaná funkce nebo člen datové třídy. Konkrétní loader i jeho vyvolání vlastní [samostatná cesta shrnutí](pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status).

## Volba CGM a informační hint

`cgmChosen` provádí jen přesné porovnání sensorType s `libre2`, `dexcom` nebo `syai`. Nečte službu a netestuje hodnotu, přihlášení nebo alarmy. None, prázdný nebo jiný kód vrací false; podporovaný typ může vrátit true při neznámém či záporném connection flagu.

`hasWarnings` skládá explicitní false. Pro CGM potřebuje zároveň `cgmChosen=true` a `cgmConnected=false`. Notifikace, baterie, ICR a DND přidají problém při false bez ohledu na volbu senzoru. Null samo warning nevytváří. Například none + false CGM + ostatní null nevyvolá souhrnný hint; přidané notificationsGranted=false jej vyvolá. Všechny flagy null mohou také dát false, takže to není synonymum „všechno ověřeno a funkční“.

Odpovídající technická vazba už existuje jako **`CALC-WIZARD-PS-STATUS`** v [kartě třístavového checklistu](pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status). Nevzniká nové duplicitní pravidlo ani navigační gate. Samotný hint může být potlačený neznámými podklady; vlastní kroky a controller mají jiné podmínky pokračování.

## Tři malé pomocné funkce

`_icrPresent` vyžaduje registrovaný `ProfileRepository`. Bez něj vyhodí `StateError`. Jinak počká na GET profilu, vezme `icr` a vrátí true pouze pro numerickou hodnotu větší než nula. Úspěšný null profil, chybějící položka nebo řetězec `"10"` dávají false. Selhání GET nebo mapování je jiná větev, kterou vnější `_probe` může převést na null.

Helper neparsuje číselný text, nedoplňuje odhad 500/TDD a neověřuje plné API nebo klinické meze. Kladné nekonečno také splní num a kladnost, takže true není důkaz konečnosti či vhodnosti hodnoty. Jde o informační přítomnost, nikoli potvrzovací bránu kroku profilu.

`_sourceConnected` vyhodnotí typ zdroje takto:

| Typ | Skutečná vlastní větev | Co kladný výsledek sám nedokládá |
| --- | --- | --- |
| `dexcom` | Přednost má trvalý connected příznak dostupného UserSettingsService; jinak dostupná DexcomShareService.isConnected. | Nový HTTP test session nebo čerstvé měření. |
| `libre2` | Registrovaný LibreLinkUpService a současně isLoggedIn i isConnected. | Nezávisle ověřenou aktuální odpověď služby nebo alarmovou cestu. |
| `syai` | SharedPreferences.getInstance, reload a SyaiNastaveni.jeZivy s DateTime.now. | Klinickou správnost hodnoty nebo celý telefonní alarmový průchod. |
| jiný kód | Normální false. | Nejde o výjimku nebo stejný výsledek jako null u nadřazené nepodporované volby. |

Dexcom Share a LLU vlastní gettery vycházejí ze stavových polí; persistent flag může přežít session. Syai `jeZivy` má vlastní pravidlo a může při vnitřní nejistotě vrátit false, zatímco chyba získání/reload prefs může propagovat. Po normálním false může nadřazená samostatně popsaná cesta ještě zkusit CGM sondu. Její fallback ani tělo loaderu se zde znovu nepřezkoumávají jako nové jednotky.

`_probe` přijme `Future<bool> Function()`, vyvolá ji uvnitř try a awaituje. Běžný true nebo false ponechá, zachycený throw zaloguje a převede na null. Nemá timeout, retry, cancel nebo vyhodnocení příčiny. Nezavršená Future zůstane čekat. Jestliže callee samo převede chybu na false, wrapper už takový původ nerozliší. Třístavový výsledek není automaticky univerzálním důkazem čerstvé funkčnosti.

## Historický inventární callback

Stará položka `loadWizardSetupStatus.@_probe:1` už nemá vlastní anonymní tělo pod tímto rodičem. Současný closure v `zjistiPripojeniCgm` má samostatnou [dříve popsanou identitu](../reference/mobile/pruvodce-shrnuti.md#symbol-745d46ddf0d3893a). Historický záznam je [výslovně dohledatelný](../reference/mobile/pruvodce-uvitani-jazyk-a-stav.md#symbol-45236255687af703); nevytváří další aktivní funkci, alias nebo duplicitní výklad. Nová reference proto obsahuje 18 aktivních jednotek a jednu oddělenou historickou poznámku, nikoli 19 aktuálních funkcí.

## Příklady a platnost výkladu

Každá [aktivní karta](../reference/mobile/pruvodce-uvitani-jazyk-a-stav.md) obsahuje konkrétní syntetický **NOT_EXECUTED** scénář: neznámý jazyk bez zápisu, změnu state oproti dokončené perzistenci, prázdný přímý callback, null/false snapshot nebo rozdíl úspěšné absence ICR a chyby sondy. Historická položka má zdrojový důkaz absence, ne runtime test.

Byly přečtené vlastní jednotky a omezené relevantní návaznosti. Neběžel Flutter, locale instalace, profilový HTTP požadavek, systémová sonda, DB nebo telefonní test. Samostatně popsané části zůstávají ve svém původním rozsahu ověření. Výklad je o současném kódu; [chronologie vydání](../zmeny/vydani.md) zvlášť odděluje backend, sestavení, hlášenou instalaci APK a skutečně doložené průchody. Žádná kladná ikonka, načtení profilu nebo instalace nepotvrzuje všechny větve nebo klinickou a alarmovou správnost.
