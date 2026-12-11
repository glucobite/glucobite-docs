# Pacienti: fungování telefonu a příchod dat

[Dohled](README.md) · [Upozornění telefonu](../uzivatel/upozorneni.md) · [Zdroje zdraví](../uzivatel/zdravi-a-zdroje.md) · [Ovládání](ovladani.md)

**GUIDE-DOHLED-PACIENTI.** Stránka **Pacienti** ukazuje provozní stav jednotlivých aktivních účtů pod pseudonymem. Nezobrazuje hodnoty glykémie ani dávky. Slouží správci k rozpoznání výpadku přenosu, mlčícího telefonu či nevhodného oznámeného nastavení. Samotný zelený stav nepotvrzuje, že konkrétní alarm skutečně zazněl a člověk jej slyšel.

## Začátek a postup

1. Otevřete **Pacienti**. Vyžaduje se administrátorská relace, zapnutý `PATIENT_OPS_ENABLED` a platná smlouva odpovědi `patient-ops-v1`.
2. V tabulce **Jak dopadla noc** vyhledejte nejzávažnější stav. Řádky jsou seřazeny podle závažnosti, potom podle pseudonymu.
3. Rozlišujte **Poslední CGM** a **Telefon se ozval**. Serverový poller může přijímat CGM, i když telefon nepracuje; přihlášení telefonu zase nezaručuje čerstvé CGM.
4. V odpovídajícím detailu přečtěte konkrétní důvody, provozní karty, oprávnění a zdroje. Samotný souhrnný odznak nestačí k určení příčiny.
5. Při problému oprávnění nebo sledování postupujte na telefonu podle [návodu upozornění](../uzivatel/upozorneni.md). Při problému zdroje podle příslušné integrační příručky. Tato stránka nemá vzdálený přepínač telefonu.
6. Po nápravě vyčkejte na nové hlášení nebo vzorek a obnovte stránku. Čerstvý čas nového podkladu je potřebný k posouzení změny; starý záznam neaktualizuje pouhé otevření dohledu.

## Kdo se zobrazuje

Server čte nejvýše prvních 60 aktivních účtů podle interního pořadí, vyřadí servisní a ponechá nejvýše 50 pacientských účtů. Nejde o stránkovatelný seznam celé libovolně velké instalace. Pokud servisních účtů zabere více než rezervovaných deset míst, nemusí výběr naplnit všech 50 pacientů.

Servisní je účet s označením původu `service`, `service_account` nebo `dashboard`, případně účet v nakonfigurovaném seznamu servisních e-mailů. Role správce sama o sobě účet nevylučuje. Do finální odpovědi e-mail ani interní ID nevstupují.

Pseudonym `P-xxxxxx` vzniká z HMAC identifikátoru účtu a klíče. Změna příslušného klíče může změnit štítky. Je to krátký stabilní pseudonym, nikoliv právně doložená anonymizace ani absolutně jedinečný identifikátor bez možnosti kolize. Do přehledu patří provozní časy, počty, verze a příznaky. Klient u stavů ok, degraded a not_instrumented odmítá neznámé vrchní položky, neplatný štítek, více než 50 pacientů a desetinná čísla. Zastaralá obálka tuto obsahovou kontrolu přeskočí a šablona ji sama obecně nevyloučí ze zobrazení. Klientské síto proto nelze pokládat za úplnou ochranu každé odpovědi. Podrobnosti a syntetický důkaz popisuje [komunikace dohledu](../technika/dohled-api-klient.md). Podle štítku `P-…` z této stránky pracují dva skripty správce ve složce `deploy/spravce/`, které se posílají do kontejneru backendu (příkaz ke spuštění na serveru je v hlavičce souboru): `deploy/spravce/pacient_pocty_jen_cteni.py` jen čte (interní ID, aktivitu, časy posledního záznamu glykémie, heartbeatu a tokenu, souhlas s darováním a počty balíčků; `--seznam` vypíše jen štítky, ID a aktivitu) a `deploy/spravce/ucet_znovu_aktivovat.py` znovu zpřístupní deaktivovaný účet; ostrý běh zapíše do auditu záznam `account.reactivated`. Výstup podle zdroje neobsahuje e-mail, jméno ani hodnoty; dokumentace skripty nespouštěla.

## Stavy a jejich prahy

Odznaky **Funguje**, **Vidět, neřešit hned**, **Alarmy NEFUNGUJÍ**, **Nevíme** a **Ještě nezačal** odpovídají stavům `ok`, `degraded`, `critical`, `unknown`, `not_started`. Ostrý text kritického odznaku je názvem v rozhraní; backend jej odvozuje z provozních signálů a časových pravidel. Především chybějící CGM na serveru samo o sobě nedokládá zvukový výsledek alarmu na telefonu.

| Signál | Výchozí pravidlo |
|---|---|
| Nikdy nebylo CGM ani hlášení telefonu | `not_started`; noční pokrytí a mezera zůstávají neznámé. |
| CGM nikdy nepřišlo, telefon už se ozval | Kritické při potvrzeném zapnutém monitoringu, jinak zhoršené. |
| Stáří posledního CGM | Od 30 minut zhoršené; od 3 hodin v noci nebo 6 hodin ve dne kritické. Rovnost prahu již spouští stav. |
| Velká mezera hodnocené noci | Od 3 hodin zhoršený stav, i když už nyní CGM teče. |
| Telefon se nikdy neozval, ale CGM existuje | Zhoršený stav, údaje telefonu neznámé. |
| Stáří hlášení telefonu | Od 90 minut zhoršené, od 3 hodin kritické. Existující hlášení bez použitelného času je kritické. |
| Sledování vypnuto, oznámení zakázána, nízký alarm vypnutý nebo chyba přihlašovacího tokenu | Kritické při výslovně doloženém příznaku. |
| Zakázané přesné budíky, optimalizovaná baterie, neaktivní obejití Nerušit nebo neběžící služba na popředí | Zhoršené. Ne každá tato jednotlivá okolnost prokazuje, že už došlo k vynechání alarmu. |
| Monitoring nebo schopnost obejít Nerušit nejsou oznámeny | Neznámý dílčí stav. |
| Pojistka watchdog se spustila v posledních 24 hodinách | Zhoršené, včetně přesné hranice 24 hodin. |
| Monitoring potvrzeně běží, ale chybí čas nasazení watchdogu | Zhoršené. Samostatná kontrola, zda uložený čas nasazení už uplynul, v této větvi není. |
| Oprávnění Health Connect chybí | Zhoršené jen tehdy, když se Health Connect u člověka očekává. Netýká se přímo CGM alarmu. |

Při více důvodech rozhoduje nejvyšší závažnost: critical, degraded, unknown, not_started, ok. Chybějící hodnoty se ne vždy promítnou do celkového stavu stejným způsobem: například neznámé oprávnění oznámení má v detailu otazník, ale kritickou větev aktivuje až výslovné `False`. Zelený odznak proto neznamená úplně vyplněné všechny příznaky.

Prahy jsou konfigurovatelné. Uvedené hodnoty jsou výchozí stav kódu, nikoliv odečtené nastavení skutečného serveru. Kritická kategorie může vstupovat do správních upozornění hlídače; doručení závisí na jeho konfiguraci a běhu, není zaručeno vykreslením červeného řádku.

## Noční okno, mezera a pokrytí

Výchozí noc je 22:00–08:00 v časovém pásmu profilu. Chybějící či neplatné pásmo se nahrazuje Prahou. Před 08:00 se vyhodnocuje právě probíhající část noci od předchozího večera do současnosti. Od 08:00 se ukazuje předchozí ukončená noc. **I mezi 22:00 a půlnocí funkce nočního souhrnu stále používá minulou ukončenou noc**; současně už pro stáří nynějšího CGM platí noční kritický práh. Tento rozdíl je ověřen syntetickým příkladem.

Zdrojová data jsou nesmazané senzorové řádky bez kalibrací a ručních měření, s časem nejpozději nyní. Výběr nerozlišuje právě zvolenou rodinu senzoru v telefonu. Více souběžných zdrojů může dodat více časových bodů.

Největší mezera je maximum mezi začátkem okna a prvním měřením, sousedními měřeními a posledním měřením a koncem okna. Bez měření je mezerou celé okno. Hranice okna se počítají včetně. Noc při přechodu letního času má skutečnou délku 9 nebo 11 hodin místo 10.

Pokrytí je `100 × počet řádků v okně / floor(délka_okna_v_sekundách / 300)`, se jmenovatelem nejméně jedna, omezené shora na 100 a zaokrouhlené na celé procento. Nejde o časově vážené pokrytí. Duplicity a častější vzorkování nejsou v této funkci odstraněny: i sto dvacet shodných časů na začátku desetihodinové noci může vytvořit 100 % a současně desetihodinovou mezeru. Čtěte obě metriky spolu.

## Podrobné karty a oprávnění

**Tečou data?** ukazuje čas posledního senzorového řádku na serveru a hlášený zdroj. **Běží monitoring?** ukazuje poslední přijaté hlášení, potvrzení zapnutí a stav služby. Při více zařízeních účtu se bere poslední hlášení podle serverového času příjmu.

**Pojistka mrtvého muže** zobrazuje uložený čas nasazení, poslední spuštění a počet spuštění. Relativní údaj vychází z času odpovědi, není živou komunikací s Androidem. Bez hlášení telefonu zůstává neznámý. Nasazený systémový budík je stále na telefonu; dohled není druhou cestou zdravotního alarmu pacientovi.

V **Zazvoní alarm vůbec?** jsou samostatně oznámení, omezení baterie, přesné budíky, obejití Nerušit, nízký alarm a Health Connect. Zelená, záporná a neznámá hodnota se rozlišují. Oprávnění Health Connectu říká, zda aplikace smí číst tato data; nemá se zaměňovat za povolení oznámení.

## Očekávané zdroje

Sekce **Které zdroje se mají hlásit** se zobrazuje jen při doloženém souhlasu `third_party_integrations`. Nezjištěný souhlas i jeho absence mají vlastní stav. Výčet zdrojů samostatně nevstupuje do celkového stavu pacienta; výjimkou návaznosti je odvození, zda má smysl kontrolovat oprávnění Health Connectu.

Očekávání zdroje vychází z připojení, párování, hlášení telefonu a explicitního záměru uživatele. Záměr má přednost. Bez pozitivního potvrzení mohou očekávání doložit data v posledních 30 dnech; starší data bez potvrzeného připojení vedou k „nečeká se“. Neznámý druhý CGM může být označen za neočekávaný, pokud se používá druhá rodina.

Očekávaný zdroj bez kotvy nalezené jeho sondou je **no_data**; nejde o důkaz absence veškeré historie. Zdroj se známou kotvou je starý při stáří **větším než** 30 minut pro CGM, 3 hodiny pro Garmin a 72 hodin pro Oura či Health Connect. Rovnost se zde ještě neoznačí jako stale. Stáří se nejprve zkrátí na celé sekundy; zlomky se odříznou. Jde o jiná pravidla než tříhodinový noční kritický stav pacienta.

Kotva zpravidla znamená čas dat. U Oury se případná náhrada časem vložení přiznává. Garmin vyhodnocuje jednotlivé metriky a může přepsat základní tříhodinovou klasifikaci: SpO₂ má vlastní denní práh 72 hodin, ostatní zde sledované položky průběžný práh 3 hodiny. Při zhoršení volí nejstarší kotvu mezi metrikami nejhorší závažnosti; pokud jsou všechny v pořádku, zvolí nejnovější známou. Zkrácená nápověda „vždy nejstarší metrika“ proto není přesným popisem všech větví. Neznámá metrika znamená nedohledaná v rozsahu sondy, což se odlišuje od známé kotvy za prahem. Mírně zhoršená Garmin metrika se v tomto souhrnném řádku ještě skládá do ok.

## Verze a kompatibilita

**Verze appky** přichází z hlášení telefonu. **Kompatibilita** vyhledá jeden řádek pevné matice známých verzí; neznámá verze není automaticky podporovaná ani rozbitá. **Nová APK?** je jiné rozhodnutí: hlášené číslo se porovná s nejnovějším, které oznámil backend. V detailu konkrétního člověka otevřete oddíl **Verze → Co má nainstalované**, přečtěte hlášené číslo, kompatibilitu a nejnovější oznámené APK vedle sebe. Při „nevíme“ zkontrolujte, který údaj chybí; závěr nedoplňujte jen z čísla ve zdrojích dohledu.

Detail ukazuje i systém telefonu a poslední oznámenou chybu. Widget se skryje, pokud backend výslovně doložil, že účet Garmin nemá. Jinak se používá poslední hlášená verze z neodvolaného zařízení. Známý čas starší než 48 hodin vede k neznámému aktuálnímu stavu widgetu. Chybějící čas se nyní neposuzuje stejně jako starý: při platné známé verzi může projít matice kompatibility. Při nejistotě ověřte verzi přímo na zařízení. Aktuální matice zná widgety 1.31.0, 1.30.1 a 1.30.0 jako ok. Neznámá vyšší verze ani tak sama nedokazuje chybu hodinek. Doložené sestavení a konkrétní instalace zůstávají samostatné kroky.

## Když stránka nic neukáže

Vypnutý per-pacientský dohled, žádný vybraný účet, neznámá smlouva a odmítnutá odpověď jsou různé stavy. Kódy `patient_ops_identifier_leak` a `patient_ops_health_data_leak` znamenají odmítnutí klientskou kontrolou, nikoliv automaticky doložený incident v reálných datech. Zkontrolujte smlouvu a verze. Neměňte skutečné účty jen proto, aby stránka dostala zelenou.

**Důkaz:** `patients.html`; `patient_ops_service.py`, `patient_sources_service.py`, `DashboardApiClient.get_patient_ops`, `versions.py`. Čtení a izolované syntetické kontroly 7. 10. 2026. Část ze 95 kontrol dohledu ověřila prahy, noční okna, změnu času a rozdíl pokrytí/mezer; podrobné výsledky jsou v oddělené interní evidenci kontrol. Skutečný telefon, doručení alarmů ani produkční data nebyly použity.

Podrobné [vysvětlení verzí](../technika/dohled-verze.md) rozlišuje kompatibilitu a potřebu novější APK. Historické samostatné dokumentační ověření se 105 izolovanými kontrolami zůstává důkazem svých tehdejších vstupů; v nynější změně se neopakovalo. Aktuální zdrojová [matice](../reference/dohled/matice-verzi.md) má 145 řádků. Nová očekávání jsou odvozena z nezměněných funkcí a současných dat.

V tabulce se přesný začátek a konec nočního okna pod řádky vztahuje k **prvnímu pacientovi**; u jiného časového pásma jej nepřenášejte na ostatní. Pořadí i souhrnné počty dodává server. Relativní termín watchdogu se počítá vůči času odpovědi, nikoli živě vůči Androidu. Podrobné [vykreslení stránky](../technika/dohled-pacienti-stranka.md) je nově doloženo 116 kontrolami se syntetickými údaji a vysvětluje také rozdíl hlavních odznaků od příznaků zdrojů a oprávnění.

Obecná API obálka mapuje pacientský **critical** na **degraded**, ale původní critical zachovává uvnitř dat. Při čtení proto rozhoduje také konkrétní pacientský stav, nikoli jen souhrnný štítek odpovědi. [Serverový obal](../technika/dohled-server-historie.md) je doložen syntetickou kontrolou; nepředstavuje zkoušku doručení alarmu.

[Podklad Garmin metrik](../technika/garmin-dohledove-metriky.md) kombinuje novou a kompatibilní tabulku. Neznámý čas znamená nedohledáno v rozsahu sondy; sám není důkazem, že v celé historii žádný takový vzorek neexistuje.

[Úplný výklad očekávaných zdrojů](../technika/pacientske-zdroje.md) je nově doložen 211 izolovanými kontrolami. Vysvětluje, proč řádek Health Connectu může být not_expected při zakázaném oprávnění, ale nedávná data přesto způsobí upozornění na jeho ztrátu. Také odlišuje CGM inventář, který nefiltruje smazání a budoucí čas, od hlavního nočního souhrnu pacienta. Bez doloženého souhlasu se kotvy zdrojů nečtou ani neposílají.

Kompatibilita a sloupec nové APK používají odlišné podklady. Telefon 1.37.0 má v současné matici „starší vydání“, ale při backendem oznámené nejnovější 1.37.0 současně „má aktuální“. Při oznámené 1.38.0 už stejný telefon dostane „starší, potřebuje novou“. Změna textu není instalace: po ručním předání ověřte skutečnou instalaci a nové provozní hlášení telefonu; samotný tento panel zařízení neaktualizuje. Návrat na seznam nic nemění. [Pravidla](../technika/dohled-verze.md) a [evidence vydání](../zmeny/vydani.md) rozlišují oba výsledky i důkazy.
