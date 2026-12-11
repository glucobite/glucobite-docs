# Průvodce: volba CGM a první zobrazená hodnota

[Technická příručka](README.md) · [Reference 32 jednotek](../reference/mobile/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení a nositelnosti](pruvodce-senzory-a-nositelnosti.md) · [Uživatelský postup](../uzivatel/senzory-a-nositelnosti-v-pruvodci.md)

Výběr názvu senzoru, jeho připojení a zobrazení dostupného čísla jsou různé výsledky. Tato kapitola vlastní celý `CgmSourceStep` a `WizardCgmLiveValue` včetně jejich malých modelů a callbacků. Navazuje na přijatou dokumentaci připojovacích obálek, navigace a samotných služeb; tyto rozsáhlé implementace znovu neposuzuje. Jde o ruční zdrojový výklad, nikoli průchod telefonem nebo nezávislé potvrzení aktuálního fyziologického měření. Všechny příklady zůstávají **NOT_EXECUTED**.

## Kde se oba moduly používají

Router `/wizard` volí V2 přes `AppConfig.wizardV2Enabled`, jehož zdrojový buildový default je `true`. Přepínač `WIZARD_V2=false` má jinou, starší větev. Tím není doloženo nastavení žádného konkrétního nainstalovaného APK. V2 registr řadí výběr zdroje za uvítání a před připojení.

`CgmSourceStep` používá stabilní ID `cgm_source`. Dědí `optional=false` a `showFor=true`; starší komentář o volitelnosti není vlastní implementací těchto vlastností. Tělo kroku nevyžaduje úspěšné připojení. Navigační tlačítka a uložené pořadí mají [samostatnou referenci](../reference/mobile/pruvodce-navigace.md).

Karta `WizardCgmLiveValue` vzniká v Libre a Dexcom větvi připojovacího kroku. V obou případech stojí mimo souhlasovou bránu příslušného připojovacího ovládání. Současná Syai větev obsahuje `SyaiZapnutiKarta` a tuto kartu první hodnoty nevytváří. Volba `none` zobrazí informaci o pozdějším nastavení. Tato hranice se nemá rozšiřovat na tvrzení, že Syai data nemohou být v místní databázi nebo v přehledu.

## Volba mění nastavení, nikoli stav spojení

| Viditelná volba | Ukládaná hodnota | Co následuje v připojovacím kroku |
|---|---|---|
| FreeStyle Libre (APK 1.48.1+65 a starší: FreeStyle Libre 2 Plus) | `libre2` | Libre připojovací formulář a karta dostupné hodnoty |
| Dexcom | `dexcom` | Sdílená Dexcom dlaždice a karta dostupné hodnoty |
| Syai | `SyaiKlice.typSenzoruPruvodce`, aktuálně `syai` | Sdílená Syai zapínací karta |
| Zatím nemám / nastavím později | `none` | Informace o pozdějším nastavení |

Každé klepnutí předá hodnotu do `WizardCubit.setSensorType`. Setter nejprve emituje změněný stav, potom čeká na zápis přes `UserSettingsService.setSensorType` do secure storage. Karta jako `VoidCallback` tento vrácený `Future<void>` nečeká. Vlastní krok nemá catch, potvrzení dokončeného zápisu, návrat předchozí hodnoty ani blokování dalších klepnutí. Při chybě zápisu proto nelze ze samotného zvýraznění karty odvodit trvalé uložení. Jde o zdrojový kontrakt, nikoli pozorovanou závadu skutečného úložiště.

Volba sama nevolá cloudový login, nezapíná Syai přijímač a neověřuje oprávnění ani alarmy. U `none` také není automatický příkaz odpojit všechny už existující integrace nebo smazat historii. Neznámý `sensorType` nezvýrazní žádnou ze čtyř voleb; není automaticky přepsán na `none`.

`BlocBuilder.buildWhen` při emisích cubitu porovnává jen `sensorType`. To není zákaz jiných Flutter přestaveb, například kvůli změně rodiče nebo lokalizačního obalu. Soukromá `_ChoiceCard` pouze čte `selected`: mění pozadí, ohraničení, ikonu a zaškrtnutí. Zůstává kliknutelná i při již vybrané hodnotě. `_SupplementNote` jen vykresluje lokalizované doplňkové upozornění; neprovádí kontrolu systému oznámení.

### Pořadové identity callbacků

Dřívější RAW záznam třetího `onTap` má historický výstupní AST údaj pro `none`. Jeho samotná stručná signatura význam volby neobsahuje. V současném zdroji je třetí callback Syai a čtvrtý `none`. Pořadové identifikátory proto nejsou neměnným jménem produktové volby. Nově doplněný čtvrtý RAW symbol neznamená, že teprve nyní vznikla možnost odložit připojení. Staré pozice a AST zůstávají historicky zachované, aktuální význam se dokládá současným tělem.

## Co karta nazývá první hodnotou

`WizardCgmSample` nese jen `double mmol` a `DateTime at`. Nepřebírá identitu zdroje, uživatele nebo serveru. Konstruktor má final pole, ale sám nevaliduje kladnost, konečnost ani čas.

`WizardCgmLiveValue` přijímá zobrazovací jednotku, volitelný vlastní `WizardCgmProbe` a interval; výchozí interval je 10 sekund. Typ probe je `Future<WizardCgmSample?> Function()`. Nenulový výsledek vlastní probe widget přijme bez použití výchozí filtrace níže. Chybějící probe teprve v `_tick` znamená `defaultWizardCgmProbe`.

State při vzniku spustí jeden nečekaný `_tick` a založí `Timer.periodic`. Tick při již uloženém vzorku skončí. Jinak čeká na probe, zachytí a zaloguje její chybu. Null výsledek nebo zaniklý State přeskočí. Nalezený vzorek uloží přes `setState` a zruší timer. Chyba probe sama časovač nezruší, takže se může zkusit další pokus.

To není průběžný graf ani samostatný příjem ze senzoru. Karta se nepřihlašuje, nevyžaduje nový síťový fetch a neodebírá glucose stream. Čte výsledek jiných již dostupných cest.

## Výchozí probe vybírá ze tří nabídek

| Pořadí | Odkud nabízí kandidáta | Co zde nepřibývá |
|---|---|---|
| 1 | `DexcomShareService.lastReading` z getIt | Vlastní login nebo obnovení polleru |
| 2 | `LibreLinkUpService.lastReading` z getIt | Nový síťový požadavek nebo historii |
| 3 | Await `GlucoseReadingDao.getLastReading()` | Převzetí celého DAO nebo filtr priority zdroje |

Každý blok má samostatný catch, proto nedostupná registrace či chyba jedné nabídky dovolí zkusit další. Funkce se nevrací při prvním neprázdném memory vzorku: může čekat na DAO i tehdy, když už cache poskytla použitelné číslo. Nemá vlastní timeout. Ve zdejším omezeném DAO dotazu je pouze `isDeleted=false`, řazení časem sestupně a `limit(1)`. Samotný dotaz nepřidává filtr aktuálního uživatele, serveru, vybraného senzoru, priority nebo vyloučení ručního zdroje. Nelze tím prohlásit skutečný přenos cizích dat; pouze tato vrstva takový původ sama nedokládá.

Model `GlucoseReading` má skutečnou definici ve `mock_cgm_service.dart`, ale používají jej i cloudové služby. Umístění typu samo neznamená, že karta spustila generátor testovacích dat. Z DB bere `value` v kanonických mmol/L a `timestamp`.

Probe jednou před nabídkami zachytí `cutoff = now - 30 minut`. Vnitřní `offer` odmítne null čas, null hodnotu, podmínku `value <= 0` a čas přísně před cutoff. Přesná rovnost časové meze projde. Z ostatních kandidátů vybírá přísně novější `at`; při shodě času zůstává dříve nabídnutý. Při úplné shodě všech tří tedy může rozhodovat pořadí Dexcom, Libre, DB, nikoli uživatelská priorita.

Chybí horní odmítnutí času v budoucnosti a explicitní kontrola konečnosti hodnoty. `NaN` se nepřeklasifikuje podmínkou `value <= 0`; stejně tak kladné nekonečno není touto podmínkou odmítnuté. Jsou to syntetické okrajové případy, nikoli zaznamenaná pacientská data nebo klinicky přijatelná měření. Ani úspěšný výběr se neztotožňuje s obecným selektorem aktuální glykémie ostatních obrazovek.

Po await DAO se časová mez nepřepočítává a po zobrazení není opakované stárnutí podmínkou této karty. `defaultWizardCgmProbe` se navíc používá jako fallback v `zjistiPripojeniCgm`, když připojení vybraného senzoru nebylo potvrzené. To může platit i pro Syai volbu; nejde o tvrzení, že Syai větev obsahuje samotný live widget.

## Překryté dotazy a zánik widgetu

`_tick` nemá příznak již běžící práce, generační token ani timeout. Pokud probe trvá déle než interval, další tick může začít, dokud `_sample` při vstupu zůstává null. Po await se nová kontrola `_sample` nedělá. Dva rozběhnuté tick tak mohou postupně přiřadit dva různé vzorky, i když první z nich už zastavil timer. Samotné zrušení timeru neanuluje dříve vzniklé Future.

`dispose` ruší časovač, nikoli probíhající probe nebo DAO dotaz. Mounted guard brání pozdějšímu `setState` zaniklého State. Není zde vlastní reakce `didUpdateWidget`: změna jednotky, probe nebo účtového kontextu ve stejném State sama nevymaže uložený vzorek a nezahájí nový periodický cyklus. Správnost účtového obsahu dodaného službami/DAO je další odpovědnost; tato dvě UI těla ji nenahrazují.

**Příklad — NOT_EXECUTED:** dva tick začnou před prvním výsledkem. Druhý dokončí dříve a uloží vzorek. První potom doběhne s jiným časem a může ho přepsat. Zdroj neporovnává čas výsledku při samotném State commitu; porovnání uvnitř jednoho probe neřeší závod mezi dvěma probe.

## Číslo, jednotka a místní čas

Při null sample karta zobrazuje spinner a text **Čekáme na první hodnotu ze senzoru…**. Poznámka o obvyklých pěti minutách je lokalizovaný text, nikoli limit nebo zaručená dodací lhůta.

Při přesné jednotce `mg/dL` se používá již přijatý společný převod a celé číslo. V ostatních případech se formátuje přes `mmolUi`, obvykle s jednou desetinnou číslicí a oddělovačem podle jazyka. Text jednotky se však do titulku předává původní; neznámý řetězec není v tomto widgetu normalizovaný. Detail převodové konstanty a lokalizace je pouze odkazovaný datový kontrakt, nikoli nový přezkum všech číselných helperů.

Čas je `sample.at.toLocal()` ve formátu `HH:mm`, bez data, sekund, zóny a odpočtu stáří. **Vidíme vás** ani zvýrazněná karta nejsou kontrolou správné osoby, čerstvého fyziologického stavu, funkčního cloudového připojení nebo doručení alarmu. Pro průběžné použití slouží přehled a detail konkrétního zdroje.

## Ověření a návaznosti

[Reference 32 jednotek](../reference/mobile/pruvodce-cgm-volba-a-prvni-hodnota.md) obsahuje plné signatury, rozvinuté typy field-formals, konkrétní větve a nevykonaný příklad každé jednotky. Šest tříd má vlastní seskupené deklarace; typedef a konstanta zůstávají pod skutečnými vlastníky, nevytvářejí se z nich fiktivní callable.

Základem je ruční čtení dvou celých vlastních souborů a přesně omezených caller/DI/persistence/read kontraktů. Staré AST údaje jsou zachované jako historie, nikoli regenerované současným parserem. Neběžel widget, aplikace, Flutter analyzér, test, databáze, telefon nebo síťové připojení. Přijaté navigační, připojovací, cloudové, Syai a DAO algoritmy se nepřehrávaly.
