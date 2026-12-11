# Přihlásit se a projít prvním nastavením

[Uživatelská příručka](README.md) · [Účet a data](ucet-a-data.md) · [Upozornění](upozorneni.md)

První nastavení připraví telefon pro váš účet, zdroj glykémie a způsob používání. Dokončený průvodce není potvrzením, že všechny volitelné služby fungují. Průvodce umožňuje část kroků přeskočit; chybějící připojení a oprávnění je třeba rozlišit od úspěšného nastavení.

## Přihlášení a vytvoření účtu

1. Na obrazovce **Přihlášení** vyplňte **E-mail** a **Heslo** a zvolte **Přihlásit se**. Pro první přihlášení musí být dostupný server dané sestavy.
2. Je-li v sestavě nabídnuto **Nemáte účet? Zaregistrujte se**, otevřete **Vytvořit účet**. Vyplňte e-mail, heslo a jeho potvrzení. **Zvací kód (studie)** vyplňte pouze tehdy, pokud vám byl přidělen pro daný režim.
3. Po přijetí registrace se přihlaste. Odpověď registrace je záměrně stejná pro nový i obsazený e-mail; zpráva „Účet je připravený“ nepotvrzuje založení dalšího účtu se stejnou adresou.
4. Pokud server registraci nepovoluje, mobilní formulář ji sám nemůže zpřístupnit. Server může používat zvláštní studijní režim se zvacím kódem.

Server přijímá hesla délky 8–128 znaků a odmítá také seznam velmi běžných hesel. Kontrola formuláře „alespoň 8 znaků“ je jen část serverové kontroly. Chybu nezaměňujte s úspěšným uložením.

Automatické přihlášení se pokouší obnovit nedávnou relaci. Přechodná chyba sítě má jiný význam než prokazatelné odmítnutí přihlášení. Zpráva **Automatické přihlášení se teď nepovedlo** umožňuje **Zkusit znovu**; uloženou relaci neoznačuje automaticky za zrušenou. Zpráva **Byli jste odhlášeni** upozorňuje také na zastavené vyhodnocování alarmů a vyžaduje nové přihlášení.

Pokud se po přihlášení objeví chyba místního ukládání nebo načítání účtu, ověřte po dalším úspěšném vstupu správnou identitu, historii a stav senzoru. Některé kroky mohou proběhnout před pozdější chybou; obecná hláška proto neznamená, že se místně nic nezměnilo. [Technický popis přihlášení](../technika/prihlaseni-mobilu.md) rozlišuje tyto situace a jejich ověření.

## Zapomenuté heslo

1. Na přihlášení vyberte **Zapomněli jste heslo?**.
2. Zadejte e-mail a stiskněte **Odeslat**. Obecná odpověď chrání informaci, zda účet existuje; sama neprokazuje doručení zprávy.
3. Otevřete přijatý odkaz na telefonu s příslušnou aplikací. Formulář **Obnovit heslo** vyžaduje nové heslo a shodné potvrzení.
4. Po zprávě o úspěšné změně se přihlaste novým heslem.

Odkaz používá jednorázový token s hodinovou platností. Neplatný, použitý nebo expirovaný token vyžaduje nový požadavek. Server omezuje opakované žádosti; během pěti minut může další žádost úmyslně přeskočit. Pokud e-mail nepřijde, je nutné rozlišit poštovní doručení a konfiguraci serveru. Změna hesla resetem odvolává obnovovací tokeny. Dokončený reset není reaktivací deaktivovaného účtu. Server bez e-mailu: kód nebo odkaz vydá správce serveru ([obnova hesla](registrace-a-heslo.md#mam-kod)).

## Pořadí současného průvodce

Aktivní výchozí větev je průvodce V2. Počet kroků závisí na platformě a dostupnosti služby katalogu záchranných sacharidů. Pro sestavení se starší alternativou použijte [samostatný šestikrokový postup V1](prvni-spusteni-v1.md); jeho uspořádání nepřenášejte do tohoto postupu.

| Pořadí | Krok a účel | Co je potřeba zkontrolovat |
|---|---|---|
| 1 | Uvítání a výběr jazyka | Zvolený jazyk a vysvětlení možností aplikace |
| 2 | **Odkud berete glykémii?** | Libre přes LibreLinkUp, Dexcom Share, Syai nebo odložení nastavení; volba ještě není připojení |
| 3 | Připojení zdroje a případná první zobrazená hodnota | Postup vybrané integrace, potřebné přihlášení či zapnutí sdílení a skutečný čas dostupného údaje |
| 4 | Oznámení a baterie na Androidu | Stav oprávnění a omezení na pozadí; systémové obrazovky se liší podle zařízení |
| 5 | Nerušit na Androidu | Souhlas s příslušným systémovým přístupem a stav kanálu nízké glykémie. Zelený stav neověřuje, že alarm v noci zazní ([známý problém V20](../zmeny/zname-problemy.md#průvodce-slibuje-že-vás-noční-alarm-vzbudí)). |
| 6 | Cílové rozmezí a jednotky | Smysluplné jednotky a vlastní cíle; ukládání na server používá mmol/L |
| 7 | Trendové prahy | Rozdíl prahu hodnoty a rychlosti změny |
| 8 | Životnost senzoru | Údaje senzorové relace a připomínky podle používaného senzoru |
| 9 | Záchranné sacharidy | Dostupný katalog a jeho položky; krok může být skryt bez služby katalogu |
| 10 | **Váš profil** | Jméno, hmotnost, výška, diagnóza, rozhodnutí o ICR a ISF |
| 11 | Pero | Přiřazený typ inzulinu a konfigurace pera |
| 12 | Zásoby | Evidence zásob a související připomínky |
| 13 | [Termín kontroly](#termin-kontroly-v-pruvodci) | Volitelné datum; zobrazení a připomenutí nejsou potvrzením synchronizace |
| 14 | Nositelnosti | Volby Garmin/Oura/Health Connect a jejich samostatná oprávnění |
| 15 | **Shrnutí** | Kontrolní seznam skutečně zjištěných stavů; tlačítko **Dodělat** vede k příslušné části |
| 16 | Co dál | Základní orientace po dokončení; **Hotovo** otevře přehled |

**Další** a **Zpět** mění krok, postup se ukládá pod jeho stabilním označením. Od první volitelné části se nabízí **Dokončit teď**. Dokončení stále kontroluje případnou bránu právě otevřeného kroku. Systémové Zpět uvnitř průvodce vrací krok; na prvním kroku vysvětlí, že se z průvodce odchází jeho dokončením.

<a id="navrat-uctu-n17"></a>

## Účet, který už byl nastavený

V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) uvítání pozná účet, který už má na serveru vyplněný profil: cílové rozmezí a aspoň ICR, ISF nebo jméno. Ukáže pak pruh **Tento účet už je nastavený — hodnoty jsou předvyplněné ze serveru. Na tomto telefonu stačí projít povinné kroky (senzor, upozornění, Nerušit, cílové rozmezí) a pak klepnout na „Dokončit teď“.** Typicky se objeví po přepnutí účtu nebo nové instalaci.

1. Projděte povinné kroky až po cílové rozmezí. Senzor, upozornění, běh na pozadí a Nerušit patří tomuto telefonu, ne účtu.
2. Zkontrolujte předvyplněné cílové rozmezí.
3. Klepněte na **Dokončit teď**, nebo pokračujte dalšími kroky.
4. Po dokončení zkontrolujte trendové prahy v **Menu → Upozornění** u položek **Glykémie nad prahem a stoupá** a **Glykémie pod prahem a klesá**; stránka Nastavení je nemá. Průvodce je bere z telefonu, ne ze serveru: po přepnutí účtu v telefonu nejsou (a na novém telefonu obvykle také ne), krok Trendové prahy proto ukáže výchozí 6,5 a 4,5 mmol/L a dokončení průvodce je uloží do nastavení upozornění i tehdy, když se ze serveru předtím obnovila jiná hodnota.

Pruh nic nepřeskakuje ani neukládá a bez připojení se neukáže. Kroky upozornění a Nerušit jsou jen na Androidu. [Technický výklad](../technika/pruvodce-a-stavove-texty.md#navrat-uctu-n17).

<a id="cile-prahy-pruvodce"></a>

## Cílové rozmezí, jednotka a trendové prahy

V kroku **Cílové rozmezí glykémie** nejprve zkontrolujte jednotku **mmol/L** nebo **mg/dL** a potom oba cíle. Změna jednotky převede jejich zobrazení; nejde o záměrnou změnu osobního cíle. Telefon hodnoty průběžně ukládá v kanonických mmol/L. **Obnovit doporučené** nastaví programovou dvojici 3,9/10,0 mmol/L, tedy 70/180 mg/dL. Název tlačítka nenahrazuje vaše individuálně určené cíle a nemění trendové prahy.

Následující **Prahy trendu** jsou volitelné. Oba posuvníky určují hodnotu glykémie při stoupání nebo klesání; neurčují rychlost změny v mmol/L/min. Zobrazují se ve zvolené jednotce, ale interně se ukládají v mmol/L. Změna trendového posuvníku se může promítnout do nastavení již během průvodce. Samotný posuvník zde nezapíná přepínač upozornění.

Při dokončení průvodce se z aktuálního cílového rozmezí uloží také prahy nízké a vysoké glykémie. Dokončení uloží i aktuální trendové prahy a zapne příslušné typy upozornění, i když jste volitelný trendový krok dál neupravovali. Po opakovaném průchodu proto zkontrolujte skutečné osobní cíle a nastavení upozornění. Rychlostní prahy mají samostatné nastavení.

Číslo vedle posuvníku může při neobvyklé předvyplněné hodnotě zůstat mimo rozsah jeho jezdce. Pouhé otevření kroku tuto hodnotu neopraví. Změna na obrazovce také sama nepotvrzuje úspěšný zápis do telefonu nebo na server. Při nejistém výsledku po dokončení zkontrolujte hodnoty v **Menu → Pacientský profil** (cílové rozmezí) a v **Menu → Upozornění** (prahy upozornění včetně **Glykémie nad prahem a stoupá** a **Glykémie pod prahem a klesá**). Obě místa má nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71); stránka Nastavení tyto hodnoty nemá. Návrat **Zpět** průběžné změny nevrací. [Podrobné souvislosti](../technika/pruvodce-cile-a-trendove-prahy.md) vysvětlují také předvyplnění a částečný zápis.

## Připojení senzoru a volba hodinek

Krok **Připojení senzoru** má [podrobný postup pro souhlas, LibreLinkUp, Dexcom a první hodnotu](senzory-a-nositelnosti-v-pruvodci.md). Připojení se provádí přímo v průvodci; bez jeho dokončení můžete pokračovat. První zobrazené měření může pocházet z jiné již dostupné cesty a karta se po přijetí prvního vzorku přestane pravidelně obnovovat. Vždy kontrolujte čas a skutečný zdroj mimo průvodce.

Pozdější **Máte hodinky nebo prsten?** zapisuje průběžně záměr používaných zdrojů, nikoli jejich připojení nebo oprávnění. Nedotčená prázdná nabídka znamená jiné rozhodnutí než **Nic z toho**. **Přeskočit** ruší čekající odklad, ale nevrací dřívější serverové změny ani nezastaví již probíhající ukládání. **Další**, **Zpět** a **Dokončit teď** nepotvrzují všechny zápisy; po nejistém výsledku ověřte volby v **Menu → Zdraví & wearables**. [Vysvětlení všech stavů a chyb](senzory-a-nositelnosti-v-pruvodci.md#máte-hodinky-nebo-prsten).

## Rozhodnutí o ICR a ISF

Profil má oddělené stavy nerozhodnuto, **Hodnotu od lékaře mám — zadám ji** a **Teď ji nemám po ruce**. V otevřeném kroku ICR dopředná navigace vyžaduje kladné konečné číslo, nebo vědomé odložení se zaškrtnutým potvrzením následku. ISF nemá stejnou bránu. Jde o rozhodnutí formuláře; **Další** samo nepotvrzuje serverové uložení a nezkoumá všechny serverové meze.

ICR se zadává v gramech sacharidů na jednotku inzulinu. Ruční ISF má jednotku mmol/L/U také tehdy, když jinde zobrazujete glykémii v mg/dL. Používejte vlastní určenou hodnotu; příklady dokumentace a obecný text nápovědy nejsou osobní nastavení léčby. Podmínky pozdějšího ručního, historického nebo odhadovaného podkladu má [karta dávky](../medicina/davka.md).

Ukládání probíhá samostatně, po klidu v editaci. **Uloženo**, chyba a částečný výsledek mají rozdílný význam. Text **Jméno a váha uloženy, ICR/ISF zatím NE** znamená zápis s vynechanými klinickými poli; není inventářem skutečně vyplněných údajů. Obnovte spojení a použijte **Zkusit znovu**, pak zkontrolujte viditelnou volbu i uložený profil. Zpět průběžné zápisy nevrací a dokončení na potvrzený zápis všech údajů nečeká.

[Úplný postup profilu a Shrnutí](profil-a-shrnuti-v-pruvodci.md) vysvětluje každé pole, jednotku, serverové meze, datum, potvrzení bez ICR, průběžné ukládání, opravy **Dodělat** i dobrovolnou diagnostiku. Shrnutí je před krokem **Co teď?**. Jeho kontrolní seznam nemusí být po návratu čerstvě přepočtený; kladný stav připojení sám není zkouškou čerstvého měření nebo doručení alarmu.

## Kontrola po dokončení

Na přehledu ověřte zdroj a čas měření. Cílové rozmezí glykémie najdete v **Menu → Pacientský profil**. Prahy upozornění najdete v **Menu → Upozornění**, například u položek **Alarm nízké glykémie** a **Alarm vysoké glykémie**; posuvník prahu se u nich ukáže, jen když je dané upozornění zapnuté. V profilu ověřte i ostatní skutečně uložené hodnoty a u per typ inzulinu. Otestujte upozornění. Průvodce lze později znovu otevřít volbou **Spustit průvodce nastavením** v Nastavení. Údaje z průvodce jinak upravíte na jejich obrazovkách v **Menu**: **Pacientský profil** (mimo jiné ICR, ISF a termín kontroly), **Senzor**, **Inzulínová pera**, **Zásoby** a **Čím léčím hypoglykémii**. V Nastavení zůstávají mimo jiné jazyk aplikace, jednotka glykémie, souhlasy a Moje data a účet. Nápovědy průvodce ve starším APK 1.46.0+60 na několika místech radí „v Nastavení“, případně „Nastavení → Profil“, „Nastavení → Zásoby“ nebo „Nastavení → Čím léčím hypoglykémii“. Oddíl **Profil** v Nastavení ale obsahuje jazyk, vzhled a úpravu přehledu, ne zdravotní profil, a zásoby ani léčba hypoglykémie v Nastavení nejsou. Pro uvedené obrazovky směruje nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71, úprava z 13. 11. 2026) tyto nápovědy do Menu. Snímky průvodce v projektovém návodu aplikace (kapitola 01) už ukazují nápovědy s cestou přes Menu: 13. 11. 2026 se pořídily ze zkušebního ladicího sestavení 1.46.0+60-dev z kódu repozitáře (revize `9e87a7f90`), ne z tehdy nainstalovaného APK 1.46.0+60. Nainstalované APK 1.51.0+71 má nápovědy se stejnou cestou jako snímky; ve starším APK 1.46.0+60 zní nápověda jinak než na snímku. Přeskočený krok není automaticky dokončenou integrací.

**Implementace:** `AppRouter`, `AuthRepositoryImpl`, `LoginPage`, `RegisterPage`, `ResetPasswordPage`, `buildWizardV2Steps`, `WizardController`, `WizardCubit.completeWizard`, `vyhodnotIcrBranu`, backend `auth`, `password_reset`, `password_policy`. **Stav:** ověřeno proti kódu a českým textům; UI průchod čeká.

Podrobné stavy formuláře, čekání, ověření zařízení a význam chyb popisuje [přihlašovací obrazovka](prihlaseni.md). Zpráva po žádosti o reset hesla se v telefonu zobrazuje i při zachycené síťové chybě; nepotvrzuje doručení.

[Podrobný registrační a resetovací postup](registrace-a-heslo.md) vysvětluje zvací kód, stejné potvrzení pro známý e-mail a obecné chyby obnovy.

## Rady v posledním kroku podle vaší volby

Současný průvodce v závěrečném kroku vysvětluje ruční glykémii, pokud jste zvolili bez senzoru, a ruční dávky, pokud jste zvolili bez pera. Obojí zadáváte přes **+**. Pero můžete přidat později v **Menu → Inzulínová pera**. Starší APK 1.46.0+60 v této radě ještě píše, že pero přidáte „v Nastavení“, kde správa per není; nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71, úprava z 13. 11. 2026) uvádí Menu → Inzulínová pera. Tyto texty shrnují volbu průvodce; nezaručují funkční připojení ostatních zvolených zařízení. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) krok navíc zjistí, zda je zvolený senzor připojený; když ne, napíše **Senzor zatím není připojený, glykémie se proto na přehledu neobjeví. Připojte ho v Menu → Senzor.** Pokud to zjistit nejde, zůstane původní text. Dokončete přes **Hotovo** a zkontrolujte skutečný stav na Přehledu. [Technický význam](../technika/pruvodce-a-stavove-texty.md#poslední-krok-průvodce).


## Když se postup neobnoví nebo dokončení skončí chybou

Průvodce ukládá pozici pod označením kroku. Pokud dřívější označení již nezná, může se vrátit na začátek; to samo neznamená, že vymazal dříve zadané hodnoty. Počet viditelných kroků se může lišit podle platformy a dostupných služeb.

Na konci zvolte jednou **Hotovo**, nebo nabízené **Dokončit teď**, a počkejte na otevření Přehledu. Tlačítka nemají samostatný ukazatel ukládání a během dokončování se kvůli ukládání nevypínají; další klepnutí není potvrzením předchozího výsledku. Pokud zůstanete v průvodci, samotný stisk nepovažujte za potvrzené dokončení. Po dalším otevření aplikace se řiďte skutečně zobrazenou stránkou. Jestli už vidíte Přehled a potřebujete průvodce znovu projít, otevřete v Nastavení **Spustit průvodce nastavením**. Po jeho otevření zkontrolujte zobrazený krok.

Chyba ukládání nemusí vrátit všechny předchozí změny. Také po otevření Přehledu proto zkontrolujte konkrétní cíle, alarmy a připojení. Dokončení průvodce samo nepotvrzuje serverové přijetí všech údajů. Text „Co teď?“ v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) zohlední vedle zvoleného používání senzoru a pera i zjištěné připojení senzoru; ani tak není kontrolou čerstvých dat nebo alarmu. Starší APK 1.41.0+55 vycházelo jen ze zvoleného používání senzoru a pera.

<a id="termin-kontroly-v-pruvodci"></a>
## Termín kontroly v průvodci

Krok **Kontrola u lékaře** je nepovinný. Termín později doplníte nebo změníte v **Menu → Pacientský profil**. Nápověda kroku ve starším APK 1.46.0+60 odkazuje jen obecně do Nastavení; nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71, úprava z 13. 11. 2026) uvádí Menu → Pacientský profil. Po načtení ukáže uložené datum, nebo **Termín nenastaven**. Zvolte **Vybrat termín** či **Změnit termín** a vyberte datum. Zavření výběru bez data nic nemění. Tlačítko **Zrušit termín** naopak bez další otázky zahájí odstranění dřívějšího termínu.

Datum se na kartě změní hned, ještě před dokončením ukládání. Telefon potom zkusí místní zápis, přeplánování připomínek a změnu serverového profilu. Zobrazení ani zavření výběru nepotvrzují serverovou synchronizaci. Při chybě může část změny zůstat; po neúspěšném odstranění na serveru se při pozdějším načtení může starý termín vrátit.

Text o připomenutí 14 a 2 dny předem nepotvrzuje skutečné doručení oznámení. U blízkého termínu mohou být některé předstihy minulostí. Datum nevytváří rezervaci v ordinaci. [Podrobný tok a chyby](../technika/pruvodce-termin-kontroly.md) rozlišuje tyto situace.

[Technický výklad obnovy a dokončení](../technika/pruvodce-navigace.md) popisuje přesné větve a jejich meze. Zvětšené písmo a skutečný průchod celým telefonem jsou samostatné scénáře, které nebyly tímto zdrojovým přezkumem provedené.

Nepovinný krok **Zásoby** má [vlastní postup naskladnění](naskladneni-v-pruvodci.md), včetně senzorů, náhradních náplní, výsledků a chyb. **Další** a **Dokončit teď** nenahrazují potvrzení rozepsaného formuláře.

Nepovinný krok **Životnost senzoru** má [podrobný postup](zivotnost-senzoru.md): **Zaznamenat senzor** ukládá samostatnou evidenci; **Další** a **Dokončit teď** ji za vás nepotvrzují. Tento krok neodečítá zásoby.
