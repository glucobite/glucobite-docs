# Navigace a dokončení průvodce V2

[Technická příručka](README.md) · [První spuštění](../uzivatel/prvni-spusteni.md) · [Všech 52 definic](../reference/mobile/pruvodce-navigace.md) · [Rady podle voleb](pruvodce-a-stavove-texty.md)

[Sdílený WizardCubit a alternativní V1](pruvodce-v1-a-sdilena-data.md) mají vlastní úplný výklad načítání, jednotek, LLU a pořadí zápisů; tato kapitola zachovává navigaci V2.

Průvodce má dvě oddělené odpovědnosti. `WizardCubit` a služby spravují data formulářů, obnovu a zápisy nastavení. `WizardController` řídí viditelné kroky, pozici a bránu aktuálního kroku. `WizardV2Page` a její stav pak promítají navigaci do obrazovky. Pohyb na další krok, dokončení místního nastavení, úspěch serverového zápisu a funkční připojení zařízení nejsou totožné události.

Výklad odpovídá zdrojům zkontrolovaným 24. října 2026. Oba navigační soubory mají 52 jednotlivě popsaných definic včetně osmi callbacků s pojmenovanou rolí. Kontrola syntaxe a čtení kódu zde nejsou vydávány za vykonaný Flutter průchod, zápis do skutečného úložiště nebo klinické převzetí.

## Vstup a skutečně zvolená větev

Globální router posílá nepřihlášeného uživatele na přihlášení. Po přihlášení rozlišuje dokončený a nedokončený průvodce; při nedokončeném nastavení přesměruje běžné aplikační stránky na `/wizard`. Opakované spuštění je dostupné z Nastavení podle [uživatelského postupu](../uzivatel/prvni-spusteni.md).

Na cestě `/wizard` rozhoduje `AppConfig.wizardV2Enabled`. Jeho `bool.fromEnvironment('WIZARD_V2', defaultValue: true)` má ve zdroji výchozí true, sestavení jej může změnit. Tato kapitola popisuje V2. Přítomnost alternativního `WizardPage` nepřenáší jeho starší uspořádání do V2 a samotný default nedokládá hodnotu v konkrétním nainstalovaném APK.

`WizardV2Page.build` připraví BlocProvider s factory datového cubitu. Factory zahájí detekci jazyka a obnovu dat ze serveru/nastavení; návrat cubitu sám nečeká na dokončení všech asynchronních operací. Obnova per je volitelně předána jen při registrované službě. To se liší od úložiště samotné navigační pozice.

## Pořadí, viditelnost a postup

[Samostatný kontrakt kroku a společné karty](pruvodce-karty-a-kontrakt.md) mají vlastní výklad 26 definic. Rozlišuje default optional/showFor, snapshot kontextu a zobrazení předaného oprávnění; tento odkaz neobnovuje celý přezkum controlleru ani shellu.

`buildWizardV2Steps` má jeden uspořádaný registr šestnácti potenciálních kroků. Každý se filtruje přes `showFor` s kontextem platformy a přítomnosti katalogové služby. Skutečný čítač proto používá délku viditelného seznamu. Jednotlivé formuláře a pořadí vysvětluje [první nastavení](../uzivatel/prvni-spusteni.md).

Controller dostane tento seznam a úložiště. Vstupní seznam drží referencí; getter `steps` vrací neměnný seznam pro čtenáře. Getter `current` používá přímé indexování. Čisté odvozené stavy se nesmějí vykládat jako validace všech vstupních invariantů: například `isFirst` kontroluje jen index 0 a `progress` je při neprázdném seznamu `(index+1)/počet`, nikoli procento úspěšně uložených formulářů.

PageView blokuje posun kroků gestem a každý krok má vlastní svislý scroll. Posun řídí controller; posluchač zahájí animaci stránky a obnoví ovládání. Deklarovaných 300 ms animace je parametr UI, ne potvrzená latence zařízení. Samotná struktura scrollu nedokládá čitelnost při zvětšeném písmu; takové scénáře čekají na skutečné zobrazení.

## Obnova podle stabilního ID

Ukládá se ID aktuálního kroku, ne nové pořadové číslo. `resolveSavedProgress` je čistý překlad a `restoreProgress` teprve provádí potřebné čtení a migrační zápis.

| Uložený vstup | Výsledek překladu |
|---|---|
| Prázdný seznam ID | Index 0, bez navrženého zápisu; běžné UI nemá tímto výsledkem zaručený existující krok. |
| null nebo prázdný text po trim | Začátek, bez zápisu. |
| Staré číslo v rozsahu | Stejný index v dnešním viditelném seznamu a jeho ID k okamžitému uložení. |
| Číslo mimo rozsah | Začátek a první platné ID k uložení. |
| Známé nečíselné ID | První odpovídající index, bez migrace. |
| Neznámé nečíselné ID | Začátek, bez okamžitého zápisu; další navigace může uložit platné ID. |

Příklad podle větví: pro `[welcome,target]` dává uložené `"1"` index 1 a `target` k zápisu, `"99"` index 0 a `welcome`, `"removed"` index 0 bez ID k zápisu. Tyto příklady jsou zdrojovým rozborem, nikoli novými vykonanými případy.

Překlad číselného historického formátu závisí na pořadí a platformním filtru, které měl původní seznam. Dnešní seznam neobsahuje obecnou historii všech jeho minulých variant. Také neexistuje souhrnná per-krok evidence, podle níž by šlo vždy vypočítat první nedokončený formulář. Neznámé ID se proto nepopisuje jako nalezený první nedokončený krok. Unikátnost a nečíselnost ID jsou důležité předpoklady registru; resolver je sám nevynucuje.

## Brána aktuálního kroku

Krok může pod svým ID registrovat callback vracející text důvodu nebo null. Shell jej čte až při konkrétní akci, takže rozhodnutí vychází z aktuálního stavu formuláře. Registrace sama nevyvolává notify během sestavování widgetu. Odregistrace ověřuje identitu funkce, aby starý State neodebral novější registraci stejného kroku.

Chybějící callback nebo callback vracející null propouští. Výjimka callbacku se v controlleru zaznamená a také vede na null. Jde o explicitní fail open chování, nikoli o nezávislé potvrzení platnosti všech údajů. Konkrétní profilová pravidla ICR/ISF patří svému formuláři; navigační vrstva je nevypočítává.

Při důvodu shell zobrazí floating snackbar a další krok neprovede. `_onPrimary` ověřuje bránu před pohybem. `_finish` ji ověřuje znovu, takže na poslední pozici může dojít ke dvěma voláním callbacku v rámci jedné cesty přes hlavní tlačítko. Brána proto nesmí být v dokumentaci popsána jako jednorázové automatické potvrzení.

## Další, Zpět a Dokončit teď

Časné dokončení je dostupné od prvního optional kroku dále; poslední krok místo něj používá Hotovo. Výpočet hranice neověřuje, zda za první optional není omylem další povinný krok. Správné uspořádání registru je samostatný invariant. Starší obecný komentář controlleru o výhradním dokončení posledním krokem neodpovídá současnému tělu `canFinishHere` a shellu.

`next`, `back` a `goTo` mění paměťový index před await zápisem ID. Notifikace následuje až po úspěšném zápisu. Chyba úložiště nemá místní rollback a může ponechat změněný index bez následného notify. Tato vrstva nemá společný mutex; await jednoho handleru nezaručuje serializaci dalšího klepnutí.

Systémové Zpět se mimo první krok převádí na `back`, na prvním ukáže vysvětlení. Neoznačuje průvodce za hotový. Zpětná navigace sama bránu dopředného pohybu nevyhodnocuje. `goToId` vrací false při chybějícím kroku; chyba jeho perzistence je naproti tomu propagovaná Future chyba, nikoli false. True potvrzuje obsloužený navigační cíl, ne opravenou integraci.

## Dokončení a částečný výsledek

Hotovo i Dokončit teď vedou na stejný `_finish`. Po úspěšné aktuální bráně awaituje `WizardCubit.completeWizard`; až po jeho návratu a kontrole mounted přechází na dashboard. Shell nemá samostatnou catch, rollback ani busy blokaci této operace.

Přečtené `completeWizard` nejprve označí isSaving a zapíše `wizard_completed=true`, teprve potom awaituje zápisy výchozích prahů. Odeslání cílového rozmezí na server má vlastní asynchronní chybovou větev a neblokuje běžné dokončení. Také požadavek na heartbeat není potvrzení jeho doručení.

Pokud pozdější místní await zápis selže, již uložený příznak se zde nevrací na false. Příští routerové rozhodnutí tak může číst dokončený průvodce, i když všechny navazující zápisy nedoběhly. Jde o doložené pořadí kódu a podmíněný scénář chyby úložiště; skutečná porucha telefonu ani její četnost tímto během potvrzené nejsou. Po chybě je potřeba ověřit konkrétní uložené hodnoty, ne odvozovat úplný úspěch jen z otevření Přehledu.

## Poslední krok a nepřipojené zdravotní zdroje

`WhatsNextStep` je prezentační poslední krok. Pro `sensorType=='none'` vysvětluje ruční glykémii, pro `penType=='none'` ruční dávky. Chybějící cubit používá původní obecné texty; z těchto vět proto nelze zpětně prokázat existenci zařízení nebo dokončené připojení. Vlastní zápis dokončení provádí až tlačítko shellu.

Příbuzný přehled `Moje zdroje dat` má samostatnou kartu a pravidla. Při známém `notConnected` ukazuje větu „Používáte, ale není připojeno“ pouze pro explicitní záměr `use`; jinak neutrální „Nepřipojeno“. Pro tento scénář se používá existující identita `UI-HEALTH-HUB-OVERVIEW`. Rozlišení záměru, připojení a dostupnosti dat popisuje [zdravotní rozcestník](../uzivatel/zdravi-a-zdroje.md).

Úplné vstupy, výsledky, chyby, vedlejší účinky, volající a časové vazby každé z 52 navigačních definic jsou ve [funkční referenci](../reference/mobile/pruvodce-navigace.md). Telefonní průchod, velké písmo, migrace skutečného úložiště a nativní oprávnění zatím nejsou tímto zdrojovým přezkumem převzaté.
