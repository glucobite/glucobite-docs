# Katalog provozních upozornění správce

[Dohled](README.md) · [Systém](system.md) · [Provozní postup](../provoz/hlidac-dohledu.md) · [Přesná pravidla hlídače](../technika/dohled-hlidac.md)

Vlastník: provoz dohledu. Platnost podle [vydání](../zmeny/vydani.md). Zprávy tohoto katalogu jsou určeny správci instalace. Informují o provozním pozorování a mají odkaz na odpovídající stránku. Nejde o nové zdravotní měření ani potvrzení, že pacient slyšel alarm.

## Společný význam zpráv

critical označuje nově pozorovaný problém, reminder připomínku trvajícího problému a recovery jeho ukončení podle dostupného podkladu. Slovo „kritický“ zde popisuje technický stav zvolené komponenty. Očekávané chybějící podklady často ponechají minulý stav; nepřítomnost nové zprávy není důkazem zotavení.

Texty zpráv a webhooků správci vykají (úprava `0651afc50`, 11. 11. 2026). Místo „mrkni na dohled“ končí „podívejte se do dohledu“ a pokyny zní například „Ověřte to HNED“, „Řešte to HNED“ nebo „pošlete mu APK“. Logika, klíče, stavy, prahy ani pravidla odesílání se nezměnily. Zprávy, které už leží v historii kanálu, mohou ještě tykat.

První zdravé pozorování je bez zprávy. Opakování standardně nastává po3h od úspěšného odeslání, s výjimkami souhlasů a APK. Pokud neuspěje žádný kanál, další cyklus zkouší znovu. Ticho při vypnutém hlídači, chybné konfiguraci, výpadku kanálu a zdravém systému může vypadat stejně; rozhoduje [ověření provozu](../provoz/hlidac-dohledu.md).

## Sedmnáct statických skupin

| Komponenta | Podklad a význam | Kam vede zpráva |
|---|---|---|
| backend | Kritický stav některé zdrojové obálky nebo vyjmenovaná chyba nedostupnosti. Samotné odmítnutí role má vlastní skupinu. | [Systém](system.md) |
| database | Známý textový stav databáze není v množině zdravých. | [Systém](system.md) |
| migrations | Stav migrací není prokázaně zdravý; recovery text má aktuálně popsanou vadu níže. | [Systém](system.md) |
| scheduler | Stav plánovaných úloh není v povolené zdravé množině. | [Systém](system.md) |
| watcher_auth | Nejméně dva cykly explicitního odmítnutí přihlášení či administrátorské role hlídače. | [Systém](system.md) |
| storage | Známý stav úložiště není zdravý; samotný helper netestuje každý soubor. | [Systém](system.md) |
| backup | Hlavní denní záloha: backendový indikátor nebo použitelný lokální doklad. Chybějící důkaz se v textu rozlišuje od doloženého selhání. | [Systém](system.md) |
| backup_nas | Druhá kopie záloh: chybný status, případně explicitně zastaralá unknown potvrzenka. Jedno selhání po úspěchu může být odloženo. | [Systém](system.md) |
| server_backup | Záloha konfigurace a volumes serveru, včetně zvláštního důvodu nešifrovaného archivu. | [Systém](system.md) |
| cert | Stav certifikátového dokladu: blížící se konec, dopočet ze starého dokladu, vydavatel, ověření či vypršení. | [Systém](system.md) |
| cleanup | Doložený problém úklidu nebo neznámý výsledek podle použitelného statusu. | [Systém](system.md) |
| model_a_runtime | Runtime Modelu A je v kritické množině stavů. Unknown sám není v této množině. | [Modely](modely.md) |
| model_a_rollback | Známý rollback stav se liší od clear, tedy i text unknown. | [Modely](modely.md) |
| shadow_pairing | Nulové párování při existujících pokusech nebo aktivovaný detektor nízkého podílu způsobilých párů. | [Přehled](prehled.md) |
| ingest_pipeline | Chybějící tok očekávaných zdrojů podle CGM skupiny, výjimek a dostupných sond. Zpráva může vyjmenovat zdroje a Garmin metriky. | [Systém](system.md) |
| error_telemetry | Známý stav serverového kanálu chyb není alive ani disabled. | [Chyby appky](chyby.md) |
| consent_collection | Kladný provozní indikátor účtů bez doloženého souhlasu. Ukončení vyžaduje i výslovně nulovou neznámou část. Bez časových připomínek. | [Účty a souhlasy](ucty-a-souhlasy.md) |

## Dynamické skupiny

**patient:\<pseudonym>** vychází z použitelné pacientské obálky a kritického stavu konkrétního řádku. Zpráva obsahuje nejvýše tři přeložené důvody a počet dalších. Text zotavení mluví o sledování, nikoli o uzdravení člověka. Při zmizení řádku se minulý stav ponechá; samotné zmizení není zpráva o nápravě. Podrobnosti má [Pacienti](pacienti.md).

**apk_outdated:\<pseudonym>** používá samostatné rozhodnutí o potřebě aktualizace. Starší plně kompatibilní verze sama nemusí znamenat požadavek nové APK. Unknown neposílá ani poplach, ani zotavení. Zpráva rozliší známou závadu a informaci o nastaveném odkazu distribuce. Časové připomínky se neposílají; [verzová pravidla](../technika/dohled-verze.md).

**app_errors** je jedna společná zpráva o nových nebo prudce rostoucích druzích chyb. Po úvodním učícím cyklu se kandidáti sbírají do paměťové fronty, odesílají nejvýše tři názvy s počtem dalších a se stářím posledního výskytu. Nejde o jednu zprávu za každou událost. Chyby mají šestihodinovou brzdu na klíč a třicetiminutový odstup společných zpráv; [technické podmínky](../technika/dohled-hlidac.md).

## Jak číst konkrétní zprávu

1. Přečtěte komponentu a typ zprávy. Čas at je čas jejího sestavení v pásmu Prahy, nikoli nutně čas prvního vzniku problému.
2. Otevřete uvedenou stránku a zkontrolujte podklad, jeho stáří a konkrétní důvod. Obnovení stránky samo nevytvoří nový senzorový vzorek či zálohu.
3. U záloh rozlišujte „selhalo“, „prázdný archiv“ a „nevíme“. Potvrzenka je vlastní záznam o práci a může mít samostatnou chybu zápisu.
4. U certifikátu rozlišujte aktuální doklad od dopočtu. Výrazný text o dopadu na hodinky není nově provedený test každého zařízení.
5. Zotavení ověřte podle aktuálního stavu. Některé skupiny mají známou vadu slovního převodu; viz níže.

U migrations a storage se obecný text zotavení nepřevede správně a může stále znít jako chyba. Také watcher_auth může zotavit po timeout obálce, i když současně vznikne problém backendu. Tyto omezené větve jsou doložené syntetickým testem a vysvětlené v [technické kapitole](../technika/dohled-hlidac.md). Žádná z nich nepředstavuje zjištěný incident konkrétního účtu v této dokumentační práci.

## Důkaz a hranice

Katalog pokrývá všechny aktuální statické definice a dynamické rodiny. Ověření 178 syntetických kontrol zahrnuje rozhodovací a doručovací větve, ne skutečnou síťovou zprávu. Doručení na nakonfigurovanou adresu, zobrazení příjemci a ověření provozního postupu musí mít samostatný datovaný doklad.
