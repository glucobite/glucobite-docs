# Průvodce V2: profil, ukládání a kontrolní shrnutí

[Uvítání, jazyk a producenti stavových podkladů](pruvodce-uvitani-jazyk-a-stav.md) doplňují zdejší checklist a jeho datový model. Původní profilová brána, navigace a ověření shrnutí zůstávají samostatným rozsahem.

[Uživatelský postup](../uzivatel/profil-a-shrnuti-v-pruvodci.md) · [Navigace průvodce](pruvodce-navigace.md) · [Profil — reference](../reference/mobile/pruvodce-profil.md) · [Shrnutí — reference](../reference/mobile/pruvodce-shrnuti.md) · [Pole a role](../reference/mobile/pruvodce-profil-shrnuti-pole.md)

**Časový kontext (5. listopadu 2026):** [Přijatá evidence vydání](../zmeny/vydani.md#run5-nenasazeno) dokládá backend 1.53.0 a majitelem hlášenou instalaci APK 1.42.0+56 z 1. listopadu; od 4. listopadu backend 1.54.0 a hlášenou instalaci APK 1.43.0+57. Případné zmínky o APK 1.41.0+55 a backendu 1.52.0 označují starší srovnávací stavy. Datum a rozsah původního zdrojového přezkumu zůstávají zachované. Doklad instalace nepotvrzuje všechny popsané větve, zařízení ani nasazení pozdějšího pracovního stromu run7.

Vlastník: mobilní první nastavení. Platnost: [jediná matice vydání](../zmeny/vydani.md). Dva celé primární soubory mají 109 individuálních jednotek, 33 deklarovaných polí a 39 callback rolí. Původní úspěšná AST a všech 109 ID jsou zachované. Jde o statický výklad bez spuštění Flutteru, formuláře, preferences, účtu, DB nebo serverových požadavků. Počty platí pro dokumentovaný stav před run5; popsaný kód run5 (`1d4fc0e26`, mimo starší APK 1.41.0+55) přidává ve Shrnutí 15 jednotek, 4 pole a 6 callbacků, v profilu jednu jednotku a nový soubor `shrnuti_dalsi_udaje.dart` s 12 jednotkami.

## Dosažitelnost a odpovědnost

Router `/wizard` vybírá `WizardV2Page` při `AppConfig.wizardV2Enabled`; deklarovaný výchozí build příznak `WIZARD_V2` je true. Autentizovaný účet s nedokončeným místním `wizard_completed` je směrován do průvodce. Dostupnost konkrétní instalace zůstává samostatnou položkou matice vydání.

V registru je `profile` po `rescue` a před `pen`; `summary` po `wearables` a před `whats_next`. Oba přidělené kroky jsou optional. **Shrnutí není poslední krok** a jeho komentář o `isLast` nesmí určovat dnešní návod. Dokončení, defaultní notifikační zápisy a přechod na Dashboard vlastní shell/Cubit, nikoli tyto dva kroky.

| Vrstva | Co vlastní | Co neprokazuje |
|---|---|---|
| `WizardController` | Pořadí, stabilní ID postupu, aktuální krok a registry gate callbacků. | Trvalé uložení profilových polí. |
| `_ProfileStepBodyState` | Šest controllerů, datum, ICR/ISF rozhodnutí, debounce a lokální revize. | Klinickou vhodnost čísel nebo serverové přijetí pouhým průchodem gate. |
| `ProfileRepository` → `ProfileApiClient` | GET a dílčí PUT `/api/v1/profile` přes společné autentizované Dio. | Offline frontu nebo transakci s lokálními rozhodnutími. |
| `_SummaryChecklistState` | Poslední výsledek svého loaderu a opravné navigační callbacky. | Vždy nové měření při návratu na krok. |
| `_DiagnosticsOptInCardState` | Optimistické UI jednoho nepovinného souhlasu. | Společné dokončení průvodce, právní revizi textu nebo úplnou kontrolu telemetrie. |

## Tok profilových dat

```mermaid
sequenceDiagram
    participant U as Profilový formulář
    participant P as Lokální preference
    participant R as ProfileRepository
    participant B as Serverový profil
    U->>P: načti volby ISF/ICR a ack
    U->>R: GET profil
    R->>B: GET /api/v1/profile
    B-->>U: profil nebo null
    Note over U: known=true; případný prefill
    U->>U: editace → dirty, rev++, debounce 1200 ms
    alt klinické rozhodnutí a profil stále neznámý
        U->>R: opakovaný GET + pozdní merge
    end
    U->>R: PUT vybraných polí
    R->>B: validace celého vstupu → dílčí update → commit
    alt požadavek uspěl a rev se nezměnila
        B-->>U: úspěch
        U->>U: saved nebo partial
    else nová rev po úspěšném starším PUT
        U->>R: nový aktuální payload
    else chyba PUT
        U->>U: failed, dirty zůstává
    end
```

Serverový profil není `WizardState`. Prefs `wizard_profile_isf_choice`, `wizard_profile_icr_choice` a `wizard_profile_icr_ack` nesou lokální rozhodnutí, ne ruční číslo nebo serverový audit potvrzení. Samotný GET null je úspěšně známý prázdný profil. `_profileLoaded=true` se nastaví před naplněním a před pozdním merge; následná chyba castu tedy může zanechat known flag i neúplné předvyplnění.

První `_load` čeká na preference a pak GET. Nemá revizní ochranu proti člověkem rozpracovanému formuláři a předvyplnění může texty přepsat. ISF/ICR převede na jednu desetinu. V popsaném kódu run5 (`1d4fc0e26`) píše toto číslo `_predvyplnCislo` podle jazyka s čárkou (cs, sk) nebo tečkou (en); `_platnaHodnota` i ICR brána čárku převádějí, takže odeslané číslo i zaokrouhlení zůstávají stejné jako ve starším APK 1.41.0+55. Pozdní `_mergeLateProfile` je jiný: vlastní kladné finite číslo ve volbě fromDoctor zachová, jinak serverové `num` převezme a přepne fromDoctor. Tím může přehodnotit i notNow; neznámou uloženou ruční hodnotu nejprve ukáže. Samotný merge nezvýší `_rev` a nezapíše novou volbu do prefs.

Programové přiřazení controller.text zde nenahrazuje uživatelský `onChanged→_touch`. Tento rozdíl odpovídá [oficiální smlouvě onChanged](https://api.flutter.dev/flutter/widgets/EditableText/onChanged.html). Později změna jiného pole však může znovu odeslat obě předvyplněná klinická čísla. Jde o stejný související problém přesnosti jako u samostatné profilové obrazovky; starší důkaz a tento source-only kontext se nesmějí zaměnit.

<a id="calc-wizard-profile-decision"></a>

## Technická karta: rozhodnutí ICR a podoba payloadu

**ID:** `CALC-WIZARD-PS-DECISION`. **Zařazení:** technický kontrakt, nikoli klinické pravidlo.

| Lokální stav | Dopředná ICR gate | Klinický klíč při známém profilu |
|---|---|---|
| undecided nebo neznámé jméno volby | Vyžaduje vybrat možnost. | Vynechán. |
| fromDoctor, text kladné finite číslo | Pustí; serverové meze nezkoumá. | Číslo bez dodatečného zaokrouhlení `_putValue`. |
| fromDoctor, prázdno, nečíselný text, ≤0 nebo nefinite | Žádá číslo. | Vynechán, nikoli `null`. |
| notNow, ack=false | Žádá potvrdit následek. | Pokud nastane zápis, `null`; `_putValue` sám ack nečte. |
| notNow, ack=true | Pustí. | `null`, tedy vyčištění ruční hodnoty serveru. |

Gate čte živé ICR pole a volbu v okamžiku shell akce. Nekontroluje síť, úspěch PUT, ISF, hmotnost nebo datum. Žádost **Další** i **Dokončit teď** v shellu gate použije; **Zpět** a přímé controller skoky mají vlastní cestu. Fail-open znamená, že neexistující/nemounted tělo, chybějící lokalizace nebo nefunkční callback nesmějí uvěznit navigaci. U dřívějšího optional kroku lze skončit před návštěvou profilu.

`_pendingFields` má sedm případných serverových klíčů:

| Klíč | Mobilní payload | Serverový vstup |
|---|---|---|
| `first_name`, `last_name` | Trim neprázdný text; prázdný klíč se vynechá. | Nullable text, max. 100; server by blank normalizoval na null, ale tento krok blank neposílá. |
| `weight_kg` | Jakékoli nenull `double.tryParse` po náhradě čárky. | Finite číslo 20–300 včetně. |
| `height_cm` | Stejný slabší parse. | Finite číslo 50–250 včetně. |
| `diabetes_onset_date` | Nenull datum převedené na datumovou část ISO. | Datum před serverovým date.today. |
| `isf_manual` | Jen při známém profilu a podle tabulky volby. | Nullable finite 0,5–10 mmol/L/U. |
| `icr` | Jen při známém profilu a podle tabulky volby. | Nullable finite 0,1–50 g/U. |

Nativní číselná klávesnice nepředstavuje validátor. [`double.tryParse`](https://api.dart.dev/dart-core/double/tryParse.html) umí vedle běžných literálů i exponenciální a nefinite tvary; proto není pouhá ne-null hodnota totéž co finite kontrola. U váhy/výšky může problém vzniknout již při JSON serializaci nebo později být odmítnut serverem. Netvrdíme, že každý takový payload skutečně dojde jako HTTP požadavek.

Datumový picker dovoluje od 1950 do dneška včetně. Serverové pravidlo je přísnější vůči dnešku a nemá stejnou dolní mez 1950. Flutter požaduje, aby nenull initialDate leželo uvnitř rozmezí, a zrušení vrací null. [Oficiální showDatePicker](https://api.flutter.dev/flutter/material/showDatePicker.html). Tato implementace nepřidává vyčištění data ani mounted guard po await dialogu.

Uvedená pravidla jsou syntaktické, UI a API hranice. Nejsou odborným stanovením hmotnosti, výšky nebo dávkovacích parametrů jednotlivce. Klinickou interpretaci a pořadí ručního/odhadovaného zdroje přebírá [existující karta ICR/ISF](../medicina/isf.md); průvodce žádný nový odhad nevytváří.

<a id="calc-wizard-profile-save-revision"></a>

## Technická karta: revize, uložení a částečný stav

**ID:** `CALC-WIZARD-PS-SAVE-REVISION`. **Zařazení:** technický kontrakt, nikoli klinické pravidlo.

`_touch` nastaví dirty, zvýší rev a nahradí timer 1200 ms. `_persist` nejprve timer zruší a skončí při inFlight nebo čistém stavu. Pod lokálním latchem může zkusit opakovaný GET, potom zachytí rev/payload a označí saving. Úspěšný PUT starší rev vede k novému kolu; úspěch aktuální rev s clinicalSkipped vede k partial a zachová dirty; jinak dirty=false a saved. Chyba PUT nastaví failed a zachová dirty. Finally inFlight=false.

Tento zámek neobsahuje celou aplikaci. `dispose` při dirty a registrované repository odešle přímý PUT `_pendingFields()` mimo `_persist` a bez reload. Může souběžně existovat starší běžný PUT, poslední dispose PUT a jeho pozdější odpověď; tento krok neověřuje pořadí commitů serveru. Žádná z cest není trvalou offline frontou. Paused/detached vyvolávají unawaited `_persist`; ostatní lifecycle stavy zde vlastní akci nemají. Mounted guard hlídá některá UI přiřazení, nikoli zastavení již odeslaných požadavků.

Saved není čtení zpět. Navíc `_touch` okamžitě nenuluje save state, takže starší **Uloženo** může do dalšího pokusu zůstat zobrazené. Partial znamená vynechání obou klinických klíčů kvůli neznámému profilu, nikoli důkaz, že byla současně odeslána jména a váha. Případný PUT `{}` může stále projít serverovým upsertem a aktualizovat čas profilu.

Na serveru se přijímá celé `ProfileUpdateRequest` před handlerem. `model_dump(exclude_unset=True)` zachová rozdíl vynechaného klíče a explicitního null; pro daného autentizovaného uživatele následuje přiřazení, commit, refresh a odpověď. Vlastní historie parametrů je samostatná [navazující vrstva](historie-parametru-profilu.md); zde se nevykazuje jako nová implementace. Chyba kolem doručení odpovědi nemusí znamenat, že commit nenastal.

Rozhodovací prefs nemají account namespace. V doloženém explicitním/prefixovém cleanup seznamu nejsou tři `wizard_profile_*` klíče a nepoužívá se plošný clear. Je proto nutné odlišovat přenos lokální volby/ack od přenosu samotného serverového čísla. Případný pozdní prefill/PUT také nemá vlastní account generation. Zde jde o zdrojově podmíněné hranice, nikoli prokázaný incident s konkrétními účty.

<a id="calc-wizard-summary-status"></a>

## Technická karta: co kontrolní seznam opravdu říká

**ID:** `CALC-WIZARD-PS-STATUS`. **Zařazení:** technický kontrakt, nikoli klinické pravidlo.

Checklist načítá stav při init a při změně sensorType. Neobnovuje se sám po každém návratu, změně loaderu stejného typu, změně ICR, notifikačního oprávnění nebo přepnutí aplikace. Loader může mít systémové vedlejší účinky včetně DND refresh; UI jej nemůže vydávat za čisté přečtení `WizardState`.

Produkční loader zvlášť posuzuje zvolený zdroj, dostupné connection příznaky, alternativní CGM sondu, notifikace, baterii, kladné ruční ICR ze serveru a DND. Dexcom připojení může být true již podle trvalého connection flagu, který přežije vypršení session; teprve jinak může přijít sonda hodnoty. Kladný stav tedy není vždy nový čerstvý vzorek. `_icrPresent` nepoužívá odhad 500/TDD a testuje jen num>0, nikoli celé klinické API meze. Za zvolený CGM se počítá Libre 2, Dexcom i Syai (od vlny S1, také ve starším APK 1.41.0+55; checklist pak píše „Syai“). V popsaném kódu run5 je zjištění senzoru samostatná funkce `zjistiPripojeniCgm`, kterou se stejným výsledkem používá i krok Co teď?.

| Stav `ok` | Ikona/textová role | Opravná akce | Dopad na celkový hint |
|---|---|---|---|
| true | Fajfka, kladný popisek. | Pro tuto položku skrytá. | Nevytváří warning. |
| false | Vykřičník, záporný popisek. | Nabídnuta. | Vytvoří warning. |
| null | Otazník, stav nezjištěn. | Může být nabídnuta také. | Sama warning nevytvoří. |

Bez zvoleného CGM je samostatný neutrální řádek s akcí na `cgm_source`. Ostatní cíle jsou `cgm_connect`, dvakrát `battery`, `dnd` a `profile`. Řádky nevolají `indexOfId` a `_goTo` ignoruje false z `goToId`; nedostupný krok proto může znamenat neúčinné tlačítko. Checklist není gate.

Při první chybě load zůstane `_status=null` a průběhový proužek; při další chybě může zůstat starý status. Starý a nový požadavek nemají generační pořadí a pozdní odpověď může přepsat novější výsledek. Tyto limity jsou výslovné; nelze je shrnout jako „shrnutí vždy dokládá skutečnou aktuální funkčnost“.

<a id="calc-wizard-summary-extra"></a>

## Technická karta: další vyplněné kroky ve Shrnutí

V popsaném kódu run5 (`1d4fc0e26`, [run5: doložené nasazení](../zmeny/vydani.md#run5-nenasazeno)) Shrnutí pod přehledem nastavení ukazuje pět dalších řádků; starší APK 1.41.0+55 je nemá. Loader `nactiDalsiUdajeShrnuti` je čte postupně a každý zvlášť, chyba jednoho neovlivní ostatní.

| Řádek | Zdroj | Nevyplněno | Nezjištěno |
|---|---|---|---|
| Citlivost na inzulín (ISF) | GET profilu, `isf_manual` | chybí, 0 nebo záporné | chyba dotazu, chybí repository |
| Čím léčím hypoglykémii | místní cache katalogu léčby | prázdná cache | chybí služba |
| Zásoby | GET seznamu zásob | 0 položek | chyba dotazu, chybí repository |
| Příští kontrola u lékaře | místní zabezpečené úložiště | nic uloženo | chybí služba |
| Hodinky / prsten | místní cache záměrů zdrojů | žádný záměr „používám“ | cache záměrů neexistuje |

Texty „nevyplněno“ a „nezjištěno (zkuste později v Nastavení)“ drží pravidlo, že chybějící hodnota není nula a nezjištěná není nevyplněná. ISF se ukazuje v mmol/L na 1 U, při jednotce mg/dL převedené ×18 bez desetin; je to jen zobrazení, ukládaná hodnota i vstup výpočtu dávky zůstávají v mmol/L/U. Termín má pevný tvar „d. m. rrrr“ i v angličtině a slovenštině. Řádky se načtou jednou při otevření kroku. Dokud loader nedoběhne, ani když celý selže, se neukážou a nemají text „načítám“. Nemají akci **Dodělat** a nic nezapisují. Katalog léčby hypoglykémie se čte jen z místní cache, kterou služba při cizím vlastníkovi sama vyprázdní; prázdná nebo dosud nenačtená cache proto vypadá jako „nevyplněno“. Dotazy nemají vlastní timeout.

<a id="calc-wizard-summary-format"></a>

## Technická karta: zobrazení cíle, trendu a pera

**ID:** `CALC-WIZARD-PS-FORMAT`. **Zařazení:** technický kontrakt, nikoli klinické pravidlo.

Cílové hodnoty se formátují přímo ze `WizardState` s nula místy pro přesné `mg/dL` a jinak jedním. Trendové prahy jsou kanonické mmol/L: pro mg/dL se zobrazí `round(mmol×18)` a pro mmol/L jedno desetinné místo. Suffix je ze state.glucoseUnit. Není zde převod rychlosti/min ani nová validace rozmezí či konečnosti. Samotné zobrazení nic nezapisuje. V kódu repozitáře (`1d4fc0e26`) se cíl a trendové prahy v mmol/L píší s desetinnou čárkou v češtině a slovenštině (`mmolUi`); mění se text, ne hodnoty ani zaokrouhlení. Stejně jen popisky mění kroky Cílové rozmezí a Trendové prahy: posuvníky dál ukládají `double.parse(x.toStringAsFixed(1))` s tečkou.

Pero rozlišuje `novopen6` → NovoPen 6 a `novopen_echo_plus` → NovoPen Echo Plus; vše jiné → lokalizované ruční zadávání. Známý label není sonda NFC, importu nebo množství inzulinu. Navazující funkce pera má vlastní referenci, nikoli nové algoritmy této karty.

Synteticky práh 6,5 mmol/L zobrazí 117 mg/dL a práh 4,5 zobrazí 81 mg/dL; cíl 3,8–7,8 ve state s jednotkou mmol/L zůstane 3,8–7,8, zatímco cíl již uložený v mg/dL se zde znovu nenásobí 18. Jde pouze o zdrojově odvozené neprovedené příklady formátování, nikoli osobní cíle.

<a id="calc-wizard-diagnostics-version"></a>

## Technická karta: dobrovolná diagnostika a verze účelu

**ID:** `CALC-WIZARD-PS-CONSENT-VERSION`. **Zařazení:** technický kontrakt, nikoli klinické pravidlo.

Karta mění jen `analytics_diagnostics`. Při chybějícím ConsentsRepository se skryje. Počáteční `_granted=false` může jednorázový GET mapy změnit na již dříve udělené true; toto čtení nezamyká přepínač a může závodit s optimistickým toggle. Busy omezuje další toggle, nikoli původní load nebo dokončení průvodce.

Při zapnutí se před prvním await zachytí languageCode (fallback cs), pak GET texts vybere verzi účelu → globální verzi → konstantu 5.0. POST grant neobsahuje text_hash a krátké hardcoded české UI neukazuje celé serverové znění. Při vypnutí se volá repository revoke. Následné zrcadlení cache a purge mají vlastní best-effort pravidla. Změna serverové verze mezi GET a grant může požadavek odmítnout; fallback není potvrzení právní vhodnosti nebo shody textu.

Při chybě se místní přepínač vrátí na previous a objeví se český snackbar, finally uvolní busy jen při mounted. To není serverový rollback ani důkaz odstranění všech již poslaných dat. Přesnou povahu telemetrie a rozdíl proti opětovnému potvrzení pokrývají [technické souhlasy](souhlasy-obrazovky.md) a [uživatelské souhlasy](../uzivatel/souhlasy.md). Souhlas neblokuje navigaci a není propojen s model_training, crash_reports nebo darem výzkumných dat.

## Ověření a hranice

Pět technických karet popisuje vlastní stavové a zobrazovací kontrakty; nejsou to další klinické algoritmy. Číselné parametry ICR/ISF, jejich odhady, zdroje a meze odborné použitelnosti se pouze propojují s existujícími kartami. Scénáře pokrývají rozhodovací větve, zpožděné odpovědi, chybu, chybějící zdroj, explicitní null a rozdílné jednotky; **jsou neprovedené**. Nové vyzkoušení telefonu, skutečné žádosti, prefs, sítě, souhlasu a odborná revize se netvrdí.
