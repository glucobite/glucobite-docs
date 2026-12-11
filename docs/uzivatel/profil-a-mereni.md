# Pacientský profil, cíle a další měření

[Rozcestník](../README.md) · [První spuštění](prvni-spusteni.md) · [Deník](denik.md) · [Korekce](korekce.md) · [Význam statistik](../medicina/statistiky.md)

**Menu → Pacientský profil** obsahuje zdravotní a výpočtové údaje. **Můj profil** spravuje identitu účtu a heslo; není to stejná stránka. Zdravotní profil potřebuje nejprve úspěšné načtení ze serveru. Při hlášce **Nepodařilo se načíst profil** použijte **Zkusit znovu**. Dokud profil není načten, uložení je blokované, aby prázdný formulář nepřepsal existující údaje.

Stejný pacientský profil otevře i avatar Přehledu nebo karta termínu kontroly. Celý průchod včetně nepovinných nových voleb a opětovného ověření uloženého stavu uvádí [Profil, pohlaví a těhotenství](profil-pohlavi-a-tehotenstvi.md).

Dobrovolné pohlaví a stav těhotenství patří k osobním údajům profilu. Jejich uložení samo nezapíná darování dat a není zdravotním doporučením. Případné předání výzkumníkovi se řídí samostatnou [volbou darování](darovani-dat.md); stav těhotenství má ještě vlastní podmínku souhlasu. Dostupnost ovládání závisí na konkrétní sestavě aplikace a serveru uvedené v [matici vydání](../zmeny/vydani.md).

## Základní údaje a laboratorní HbA1c

| Pole | Jednotka a ovládání |
|---|---|
| Váha | kg, formulář přijímá 20–300; při změně může vzniknout také datovaný bod historie váhy. |
| Výška | cm, 50–250. |
| Datum narození | Výběr data; slouží jako údaj profilu. |
| Datum diagnózy DM1 | Samostatné datum, nezaměňovat s datem narození. |
| HbA1c | **%**, 3–20; laboratorní výsledek, ne GMI vypočtené z CGM. |
| Datum odběru HbA1c | Datum vztahující se k zadanému laboratornímu výsledku. |

U čísel používejte jednotku uvedenou přímo u pole. HbA1c v mmol/mol nelze beze změny vložit do pole v procentech. Prázdné nepovinné antropometrické pole se při této implementaci zpravidla do aktualizace neodesílá; vymazání textu proto nemusí smazat dříve uložený údaj. ISF a ICR mají odlišné chování uvedené níže.

Při podpoře serveru se v této stránce zobrazí také **Pohlaví** a **Těhotenství**. **Neuvedeno** a **Nechci uvést** mají odlišný význam. Jejich editace sama nezapíná darování; volba Muž skryje těhotenství. Podporuje-li server údaj těhotenství, tato mobilní cesta pro něj při uložení předá prázdnou hodnotu; jinak jej vynechá. [Přesný postup a první dosud prázdný profil](profil-pohlavi-a-tehotenstvi.md#1-otevření-a-první-načtení).

## Osobní pásmo a korekční cíl

Dolní mez osobního pásma se nastavuje od 3,5 do 5,0 mmol/l a horní od 7,0 do 15,0, po 0,1. Tlačítko **Reset ADA** nastaví 3,9–10,0. Jde o konkrétní funkci tlačítka; volba osobních cílů je individuální. Pásmo ovlivňuje osobní hodnocení a související zobrazení. Pevné standardní TIR, TBR pod 3,9 a pod 3,0 nebo TITR 3,9–7,8 zůstávají odlišnými měřítky.

**Korekční cíl** je hodnota, ke které kalkulačka počítá korekci po jídle i bez jídla. Posuvník leží mezi osobní dolní a horní mezí. Pokud není cíl samostatně nastavený, použije se střed osobního pásma. Změna horní meze pásma a změna korekčního cíle proto nemusí mít stejný účinek. Výpočet vysvětluje [korekční kapitola](../medicina/korekce.md).

Nastavení cílového pásma je oddělené od [prahů notifikací](upozorneni.md). Změna cíle sama není úplným přenastavením všech alarmů.

## ISF, ICR a ochrana vstupu jídla

**ISF — citlivost na inzulín (mmol/L/U)** říká, s jakou změnou glykémie na jednotku inzulinu výpočet pracuje. Ruční pole dovoluje 0,5–10,0. **ICR — poměr inzulín:sacharidy (g/U)** vyjadřuje gramy sacharidů na jednotku; pole dovoluje 0,1–50,0. Tyto meze jsou validátory aplikace, nikoli doporučené hodnoty konkrétnímu člověku.

**Před každým uložením profilu zkontrolujte ISF i ICR.** Současný formulář je po načtení zaokrouhlí na jedno desetinné místo a při uložení znovu odešle, i když jste měnili jiné pole. Například uložené ISF 2,34 se předvyplní jako 2,3 a ICR 9,26 jako 9,3. Potřebujete-li zachovat přesnější dříve určený údaj, před uložením jej do příslušného pole doplňte. Toto je popis chování formuláře, nikoli doporučení měnit léčebné parametry.

Prázdné ISF/ICR se odesílá jako `null`, tedy odstranění ručně zadané hodnoty ve prospěch dostupné automatické cesty. Automatická cesta nemusí mít dost podkladů a může skončit bez návrhu. Ruční ISF také není bezpodmínečná jediná hodnota všech výpočtů: odpověď kalkulačky vysvětluje skutečně zvolený zdroj a kvalitu odhadu. Krátkou nápovědu profilu čtěte spolu s podrobným [výběrem ISF](../medicina/isf.md).

**Max. sacharidy na jídlo (g)** je ochrana proti překlepu. Přijímá celé číslo 50–2 000; prázdné pole při uložení použije 500. Nejde o doporučený příjem sacharidů. Konkrétní formulář nebo API může mít další vlastní omezení; změnou tohoto pole se automaticky neodstraní všechny validační meze ostatních cest.

**Začátek / Konec** stravovacího okna se vybírá po celých hodinách 05:00–23:00, s výchozím 06:00–20:00. Používá se při vyhodnocení stravovacího okna v reportu. Neřídí zákaz zápisu jídla mimo okno ani čas automatického podání inzulinu. Začátek a konec zkontrolujte společně: současný server posuzuje každou hodinu samostatně a pořadí dvojice neověřuje.

## Termín kontroly a uložení

**Termín příští kontroly** nastavuje datum a čas; **Zrušit termín** ho odstraní. Zrušíte-li až výběr času po zvolení dne, uloží se v rozepsaném formuláři tento den v 9:00; termín proto před uložením zkontrolujte. Aplikace plánuje připomínky 14 a dva dny před termínem. Pokud by jejich čas už nastal, znovu je zpětně neplánuje. Doručení závisí na oprávněních a mechanismu [upozornění](upozorneni.md).

Tlačítko **Uložit profil** pošle profil na server a úspěch oznámí **Profil uložen**. Při odmítnutí či výpadku se zobrazí chyba. Operace má několik samostatných částí: cílové pásmo a termín se zapisují také místně a datované body váhy/HbA1c mohou vznikat souběžně. Serverová chyba proto neznamená, že se neprovedl žádný místní krok. Po chybě znovu načtěte profil a zkontrolujte také historii měření a termín.

Uložení stejné poslední váhy bez změny nový bod zpravidla nevytvoří. U HbA1c se porovnává hodnota i přesný čas měření; opakované uložení se změněným či nedoplněným časem může vytvořit další historický bod. Pro záměrný nový záznam použijte následující stránku s datem.

Pole váhy a HbA1c může po načtení přednostně doplnit poslední místní historický bod. Zdravotní údaje této cesty tedy existují také v telefonu; text obrazovky o ukládání pouze na serveru není úplným popisem. Serverový profil, místní historie a místní nastavení mají různé úlohy.

Tentýž panel uvádí i obecné nesdílení se třetími stranami. Při dobrovolném [darování dat](darovani-dat.md) však mohou vybrané profilové údaje vstoupit do výzkumného toku podle účinných souhlasů. Text profilu sám nevypíná již povolené darování a neprokazuje anonymitu nebo doručení balíčku. [Pohlaví, těhotenství a jejich brány](profil-pohlavi-a-tehotenstvi.md#6-co-souvisí-s-darováním-a-historií).

## HbA1c & váha — vývoj

Z pacientského profilu otevřete **HbA1c & váha — vývoj**. Dva grafy ukazují místní datované body za poslední rok, nejvýše 500 bodů na typ. **Přidat → HbA1c / Váha** otevře formulář s datem, časem a hodnotou ve správné jednotce. Datum lze vybrat od roku 2000 do dneška; zkontrolujte skutečný čas měření, zejména při zápisu dnešního dne.

**Uložit** zapíše bod do místní databáze a spustí synchronizaci na pozadí. Stiskněte jej jednou a vyčkejte: tento přidávací formulář nemá stejnou ochranu druhého stisku jako formulář tlaku. Opakované spuštění může založit dva body. Po nejistém výsledku nejprve zkontrolujte historii, než záznam odešlete znovu. Obnovení stránky načítá místní historii. **Zatím žádné hodnoty…** znamená, že daný výběr neobsahuje body; není to hodnota 0. Záznam starší než rok se do grafu nevejde, přesto může zůstat v historii.

Pokud první načítání selže, tato stránka nemá vlastní chybový panel a může zůstat ukazatel načítání. Opuštění a nové otevření spustí další načtení; samo neodstraňuje příčinu chyby místní historie.

Čára spojuje jednotlivé záznamy a u více bodů se kreslí vyhlazeně. Mezilehlé hodnoty nejsou další laboratorní odběry ani vážení. Časová osa používá celé uplynulé dny, takže blízká měření mohou ležet nad sebou. Červená barva jen odlišuje řadu HbA1c; sama o sobě výsledek nehodnotí. [Jak se graf kreslí](../medicina/trendy-hba1c-vahy.md). Opravy a smazání jednotlivých bodů najdete v [Deníku](denik.md#ostatní-události).

## Co se po opravě nebo smazání změní v profilu

Historie HbA1c a váhy na serveru průběžně doplňuje poslední hodnotu do profilu. Po smazání posledního bodu se může vrátit předchozí měření. Když žádné nezbývá, shodná profilová kopie se odstraní; odlišná ručně zadaná hodnota může zůstat. Po synchronizaci proto zkontrolujte historii i pacientský profil.

Doplnění staršího bodu také obnovuje poslední historickou hodnotu v profilu. Pokud jste mezitím změnili samotný profil ručně, tato hodnota může být nahrazena. Obecná laboratorní karta je samostatná: zápis HbA1c do ní automaticky nesjednotí tuto historii. [Jak to funguje](../technika/profil-a-mereni.md).

## Zapsat krevní tlak

Otevřete **+ → Tlak**. Vyplňte **Systolický (mmHg)** a **Diastolický (mmHg)** jako celá čísla. Nový zápis požaduje systolický 80–250, diastolický 40–150 a systolický vyšší než diastolický. Nepovinný **Puls (bpm)** přijímá 30–220 tepů/min a poznámka nejvýše 500 znaků. Vyberte datum a čas měření; kalendář nabízí posledních 30 dní.

Barevné označení formuláře je implementované třídění zadané dvojice. Od nejvyšší větve používá systolický ≥140 **nebo** diastolický ≥90, potom ≥130 **nebo** ≥80, potom systolický ≥120, jinak nejnižší kategorii. Jediný takto označený záznam sám nestanovuje diagnózu. Meze povoleného zápisu a meze barevného hodnocení jsou různé věci; hodnota může být uložitelná a současně patřit do červené kategorie.

**Uložit měření** při chybě vysvětlí konkrétní neplatné pole. Po místním úspěchu se zobrazí **Měření uloženo** a odesílání proběhne na pozadí. Pro jednu otevřenou stránku je zachován identifikátor proti opakovanému vložení a během ukládání nelze tlačítko znovu spustit. Pozdější oprava v Deníku má jiné, méně úplné místní kontroly než nový formulář; vždy ověřte hodnoty i stav jejich odeslání.

Při opravě zkontrolujte také poznámku a puls: jejich vymazání v místním formuláři nemusí současnou serverovou cestou odstranit starou hodnotu. Po synchronizaci ověřte výsledek.

Doklad: stránky profilu, tělesných trendů a tlaku, `ProfileCubit`, místní DAO a `AppointmentReminderService` ve [snímku](../zmeny/vydani.md). Čtení implementace nezastupuje osobní zdravotní doporučení ani nový test na zařízení.
