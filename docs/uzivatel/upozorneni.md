# Nastavit a zkontrolovat upozornění

[Uživatelská příručka](README.md) · [Přesná pravidla](../medicina/alarmy.md) · [Výpadky](../provoz/vypadky.md)

GlucoBite může upozornit na glykémii, její změnu, chybějící data a některé další události. Aby upozornění dorazilo, musí být současně splněno pravidlo aplikace, dostupnost potřebných vstupů a povolení systému Android. **Testovací oznámení potvrzuje jen odeslání testu danou cestou. Neověřuje noční měření, všechny kanály ani budoucí chod na pozadí.**

## Zapnout a zkontrolovat cestu upozornění

1. V **Menu → Upozornění** zkontrolujte **Systémové povolení upozornění**. Stav „Zakázáno“ nebo „Stav se nepodařilo zjistit“ nepovažujte za připravené upozorňování. Podle nabídky použijte **Povolit** nebo **Otevřít nastavení**.
2. V části **Upozornění z CGM** zapněte požadované druhy a nastavte jejich hodnoty podle vlastního plánu péče. Změny se ukládají při ovládání prvku; pro tento seznam není potřeba hledat společné tlačítko Uložit.
3. V **Menu → Nastavení → Aplikace na pozadí** zkontrolujte **Monitorování na pozadí**. Vedle stavu služby čtěte **Poslední měření CGM**, časy cyklů a poslední chybu. „Běží, čekám na první data“ není doklad dostupného měření.
4. Použijte **Vyzkoušet upozornění**. Pokud se nic neukáže, zkontrolujte systémové povolení a kanál. Pokyny k baterii závisejí na výrobci telefonu; konkrétní model musí být ověřen skutečným průchodem. Aplikace má navíc [Vyzkoušet alarm nízké glykémie](#zkouska-nizkeho-alarmu).
5. Potřebujete-li upozornění na nízkou glykémii i v režimu Nerušit, otevřete **Hypo alarm přebije režim Nerušit** a podle dialogu povolte systémový přístup. Ověřte také zvuk a důležitost kanálu. Aplikace upozorňuje na nastavení kanálu, které nesplňuje její kontrolní pravidlo, ale sama jeho uživatelské nastavení nepřepisuje.

Povolení Nerušit se v nastavení týká cesty prahového alarmu nízké glykémie. Nepřenášejte toto očekávání automaticky na vysokou glykémii, připomínky, prediktivní varování nebo všechny kanály obsahující slovo „hypo“.

## Co jednotlivé položky znamenají

Uvedené výchozí hodnoty popisují software, nikoli doporučené nastavení pro každého člověka. Hodnota již uložená v telefonu má přednost před výchozí.

| Položka | Hodnota a rozsah ovládání | Kdy se uplatní |
|---|---|---|
| Alarm nízké glykémie | Výchozí práh 3,9 mmol/L; posuvník 2,0–5,0 po 0,1 | První použitelná hodnota na/pod prahem nebo přechod z hodnoty nad práh na/pod něj; při trvání nízkého stavu také opakování podle nového čerstvého měření nejdříve po 15 minutách |
| Alarm vysoké glykémie | Výchozí 10,0 mmol/L; 7,0–15,0 po 0,1 | První hodnota na/nad prahem nebo překročení zespodu |
| Glykémie nad prahem a stoupá | Výchozí 6,5 mmol/L; 4,0–12,0 po 0,5 | Hodnota je nad prahem a růst nepřesahuje práh rychlého vzestupu; má 30minutové omezení opakování |
| Glykémie pod prahem a klesá | Výchozí 4,5 mmol/L; 2,5–6,0 po 0,1 | Hodnota je pod prahem a pokles není rychlejší než práh rychlého poklesu |
| Rychlý vzestup | Výchozí 0,20 mmol/L/min; 0,10–0,50 po 0,05 | Číselný trend je větší než nastavená rychlost |
| Rychlý pokles | Výchozí 0,20 mmol/L/min; 0,02–0,20 po 0,02 | Pokles je rychlejší než záporná nastavená rychlost |
| Ztráta signálu | Výchozí 15 min; 5–60 po 5 min | Od posledního známého měření uplynulo více než nastavený počet celých minut |

Nízký prahový alarm se při trvání nízké hodnoty může zopakovat nejdříve po 15 minutách od posledního pokusu. Potřebuje další přijaté, dostatečně čerstvé měření; nejde o samostatný budík, který by stále opakoval starý bod. Když měření chybí nebo je staré, opakování se může zpozdit. Rovnost nastaveného nízkého prahu se počítá. Vysoký prahový alarm se pouze kvůli trvání vysoké hodnoty takto neopakuje. Služba kontroluje měření přibližně po 5 minutách. V APK 1.51.0+71 (u majitele 3.–7. 12. 2026) a starších se alarm zopakuje při první kontrole, od níž uplynulo aspoň 15 minut; když kontrola přijde o zlomek sekundy dřív, ozve se až při další, tedy asi po 20 minutách (zkouška ve Zkušebně 2. 12. 2026). Nainstalované APK 1.52.0+72 (u majitele od 7. 12. 2026) počítá s rezervou 30 sekund, takže se alarm v téže zkoušce zopakoval po 15 minutách (zkouška ve Zkušebně 7. 12. 2026). Práh, interval 15 minut ani stáří měření se tím nemění. Připomínka záznamu léčby při hodnotě pod 3,9 mmol/l zůstává samostatnou cestou s vlastním omezením.

V obrazovce jsou dále **Riziko hypoglykémie**, **Noční hypo vzorec**, **Pizza efekt připomínky**, **Prediktivní hypo varování**, kontrola po jídle, připomínka tlaku a denní připomínka dávky. **Upozornění při korekci** je pouze text v aplikaci a samo nevytváří oznámení ani nemění dávku.

Kontrola po jídle má lokálně zapamatovanou hranici a serverové nastavení. Pokud obrazovka hlásí „Uloženo v telefonu, server zatím nepotvrdil“, používá server do potvrzení předchozí hranici. Text některých prvků uvádí „2h“; přesný interval serverového vyhodnocení a pravidlo ztišení staré zprávy popisuje [karta upozornění](../medicina/alarmy.md). Nepovažujte tento štítek za záruku doručení v přesném čase.

## Historie a klepnutí na oznámení

**Menu → Historie upozornění**, případně odkaz z obrazovky Upozornění, nabízí místně uložené texty. Běžný zápis uchovává nejvýše 80 posledních záznamů. Dlouhý titulek a tělo se po přibližně tisíci znacích zkrátí výpustkou; přesná technická mez počítá jednotky UTF-16. Historie proto nemusí obsahovat celé původní oznámení. Není potvrzením, že jste slyšeli zvuk či zprávu četli. Smazání historie nemaže měření ani dávky; další běžící zápis ji může znovu doplnit.

Klepnutí na připomínku dávky otevírá zápis dávky, nebo NFC sken podle volby **Po aplikaci**. Připomínka náplně a jehly vede k peru. Pizza připomínka vede k zápisu dávky; číslo se tím automaticky neuloží ani nepředvyplní. Běžná informační oznámení otevírají dostupný plný text. Čekající předání klepnutí aplikaci má časovou platnost deset minut; stará dlaždice proto nemusí vyvolat stejný průchod jako čerstvá zpráva.

Historické tlačítko oznámení s textem „Uložit dávku“ není důkazem, že se dávka uložila. Současný obslužný kód starou akci rozpoznává a oznamuje neprovedení; skutečný záznam vždy ověřte v deníku.

Při chybě čtení může historie vypadat prázdná, přestože jsou texty stále v místním úložišti. Klepnutí, jehož text už v historii není, nemusí otevřít detail; známý navigační cíl může fungovat i bez textu. Oznámení o odhlášení vede k přihlášení, pokud odhlášení stále trvá. Žádná z těchto cest sama nezapisuje dávku.

Historie nemá vlastní identitu účtu a současný úklid při přepnutí účtu nedokládá odstranění jejích klíčů. Na sdíleném telefonu proto historický text sám neprokazuje, že se týká právě přihlášeného člověka. [Podrobné chování a meze](../technika/historie-a-klepnuti.md) vysvětlují také dobu platnosti, ztracené klepnutí a chyby uložení.

## Když se upozornění neobjeví

| Příznak | Co zkontrolovat | Další krok |
|---|---|---|
| Nedorazí ani test | Systémové povolení, příslušný kanál a jeho důležitost/zvuk; u zkoušky nízkého alarmu kanál nízké glykémie a přebití Nerušit | Otevřít systémové nastavení a znovu provést test |
| Služba „běží“, glykémie je stará | Čas měření, přihlášení ke zdroji, internet a relaci GlucoBite | Obnovit připojení; po otevření zkontrolovat nové měření |
| Okamžitý test dorazí, naplánovaný nikoli | Přesné alarmy, omezení baterie, běh aplikace na pozadí | Provést diagnostiku upozornění; ověřit na konkrétním zařízení |
| Upozornění je v historii, ale nezaznělo | Nerušit, hlasitost, kanál a nastavení systému | Rozlišit uložení historie od zvukového doručení |
| Nízký alarm se po 15 minutách neopakuje | Zapnutí druhu alarmu, nové měření a jeho stáří, poslední pokus, čas telefonu i systémový kanál | Samotné uplynutí intervalu nestačí; zkontrolovat cestu senzoru a upozornění podle vlastního plánu |
| Vysoký alarm při trvání vysoké hodnoty znovu nezazní | Vysoké prahové upozornění nemá novou 15minutovou opakovací větev | Rozlišit nové překročení, trendové upozornění a trvající hodnotu |
| Přijde stará kontrola po jídle | Čas jídla a čas kontrolního měření | Číst ji jako historický údaj; stará zpráva je v příslušné větvi ztišena |

Pojistka nečinnosti naplánuje oznámení přibližně 45 minut dopředu. K jejímu obnovení stačí neprázdná datová odpověď a zapnuté monitorování; tato podmínka sama neověří čerstvost každého měření. Pojistka závisí na možnosti naplánovat a doručit oznámení. Samotná její existence nedokládá nepřetržitou dostupnost systému. [Podrobný význam pojistky](../technika/monitor-watchdog.md).

Provozní upozornění (například na ztrátu signálu nebo zastavené sledování) nemají v aplikaci vlastní vypínač, ale závisí na zapnutém monitorování na pozadí. Když monitorování ručně vypnete, zruší se i tato pojistka a provozní upozornění nepřijdou. Když sledování zastaví něco jiného (například systém), aplikace pojistku záměrně ponechá.

**Implementace:** `NotificationsPage`, `SettingsPage`, `BackgroundCgmService`, `NotificationService`, `NotificationCenter`, `BackgroundMonitorWatchdog`, `AlarmDndService`, `PluginNotificationGateway`. **Kontrola:** proti kódu a českým textům snímku V1; skutečné průchody Androidu a snímky čekají na oddělené prostředí. Média: skupina `MEDIA-NOTIF` v plánu snímků.

## Informační kanál Zdroje dat

Zpráva o příjmu dat při pozastaveném nebo nepoužívaném zdroji je tichá provozní informace. [Návod zdrojů](zdravi-a-zdroje.md) vysvětluje význam volby a [technická kapitola](../technika/zdroje-upozorneni.md) noční odklad, epizody i limity evidence. Nastavení této volby není nastavením alarmů glykémie.

## Přepínač Nerušit a varování o kanálu

V **Nastavení → Aplikace na pozadí** zapněte **Hypo alarm přebije režim Nerušit**. Pokud chybí přístup, potvrďte otevření systémového nastavení, povolte přístup pro GlucoBite a vraťte se do aplikace. Návrat obnoví zjišťovaný stav. Odložení dialogu přístup neudělí; přepínač může zůstat zapnutý, ale požadovaná schopnost není tímto dokončená.

Červené varování rozlišuje vypnutá oznámení celé aplikace a nevyhovující kanál nízké glykémie. Tlačítko otevře příslušné systémové nastavení, pokud je na telefonu dostupné. Zkontrolujte povolení, zvuk a důležitost a vraťte se do aplikace. Vypnutí tohoto přepínače neodstraňuje kanál; mění volbu cesty nízkého alarmu.

V APK 1.49.1+69, které měl majitel od 26. 11. do 1. 12. 2026, je hned pod tímto přepínačem další přepínač **Alarm nízké glykémie hraje dokola**. Výchozí je vypnutý; vypnutý přepínač chování alarmu nemění. Popis v aplikaci zní: **Zvuk se opakuje, dokud upozornění neotevřete nebo neodsunete — nejdéle 5 minut, pak se ztiší a dokud je glykémie nízko, ozve se znovu za 15 minut. Hodí se, když alarm v noci slyší rodič v jiné místnosti. Výchozí: vypnuto.** Týká se jen prahového alarmu nízké glykémie a jeho zkoušky na kanálu, který přebíjí Nerušit; trendová upozornění, ostatní kanály, prahy a opakování po 15 minutách se nemění. Po pěti minutách aplikace upozornění zruší a hned ho zobrazí znovu potichu: zvuk i vibrace utichnou a upozornění zůstane v liště. Opakovaný zvuk ale přehrává Android jako zvuk upozornění a ten hraje v jednu chvíli jen jeden. Když během alarmu přijde jiné upozornění se zvukem, i z jiné aplikace, opakování skončí dřív ([Známé problémy](../zmeny/zname-problemy.md)). Když přepínač zapnete bez **Hypo alarm přebije režim Nerušit**, aplikace pod ním napíše **Hraje dokola jen se zapnutým přepínačem výš (alarm přes režim Nerušit).**

APK 1.50.0+70 (u majitele 1.–3. 12. 2026), APK 1.51.0+71 (u majitele 3.–7. 12. 2026) a nainstalované APK 1.52.0+72 (u majitele od 7. 12. 2026) mají stejný přepínač, opakovaný zvuk ale hrají samy: zvuk budíku z kanálu nízkého alarmu dokola a k tomu vibrace, upozornění v liště je pak tiché. Jiné upozornění ho proto nepřeruší; ve zkoušce ve Zkušebně ho upozornění se zvukem, i doprovodné upozornění GlucoBite, jen asi na 2,4 sekundy ztlumilo. V APK 1.51.0+71 a 1.52.0+72 přicházejí doprovodná upozornění GlucoBite (například trend „klesá“), dokud alarm hraje, potichu: v liště jsou dál a ve zkoušce ve Zkušebně alarm neztlumila. Když aplikace nezjistí, zda alarm hraje, zazní doprovodné upozornění jako dřív. Ztichne po 5 minutách, nebo dřív, když upozornění zmizí z lišty (otevřete ho nebo odsunete) nebo když otevřete aplikaci; v tom případě až poté, co hraje aspoň 5 sekund, aby ho nevypnula obrazovka, která se při upozornění sama rozsvítí přímo do aplikace. Podle zkoušky ve Zkušebně ho nad otevřenou aplikací ztiší i zavření stažené lišty; samotné stažení lišty ho nezastaví. Hraje i během telefonního hovoru. Když aplikace zvuk sama spustit nemůže (například při zapnutém režimu Nerušit nebo když má kanál nízkého alarmu vypnutý zvuk), zobrazí upozornění stejně jako APK 1.49.1+69. Popis u přepínače v APK 1.50.0+70 zní: **Zvuk budíku se opakuje, dokud upozornění neotevřete, neodsunete nebo neotevřete aplikaci — nejdéle 5 minut, pak ztichne a dokud je glykémie nízko, ozve se znovu za 15 minut. Hraje i během hovoru (mimo režim Nerušit). V režimu Nerušit hraje přes systém a jiné upozornění ho může přerušit. Hodí se, když alarm v noci slyší rodič v jiné místnosti. Výchozí: vypnuto.** V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) zní: **Zvuk budíku se opakuje, dokud upozornění neotevřete nebo neodsunete, nebo dokud nezačnete pracovat v aplikaci (ztiší ho i stažení lišty, když je aplikace otevřená) — nejdéle 5 minut, pak ztichne a dokud je glykémie nízko, ozve se znovu za 15 minut. Hraje i během hovoru (mimo režim Nerušit). V režimu Nerušit hraje přes systém a jiné upozornění ho může přerušit. Hodí se, když alarm v noci slyší rodič v jiné místnosti. Výchozí: vypnuto.** Text mluví o stažení lišty; podle zkoušky ve Zkušebně (1.50.0+70) zvuk ztiší až zavření stažené lišty nad otevřenou aplikací. Na telefonu majitele se toto chování po instalaci 1.50.0+70, 1.51.0+71 ani 1.52.0+72 zvlášť nezkoušelo; tlačítko hlasitosti na zamčeném telefonu, hraní během hovoru a kanál bez zvuku proto ověřené nejsou. Technické podrobnosti jsou v [popisu kanálu Nerušit](../technika/alarm-dnd.md#opakování-zvuku-nízkého-alarmu).

**Ztišení po 5 minutách i bez „hraje dokola“.** Výchozí zvuk budíku má v některých telefonech v souboru značku opakování, takže ve zkoušce ve Zkušebně hrál i obyčejný alarm nízké glykémie s vypnutým přepínačem přes 5 minut, dokud se nestáhla lišta. Nainstalované APK 1.51.0+71 proto i s vypnutým přepínačem prahový alarm nízké glykémie a jeho zkoušku po 5 minutách ztiší: upozornění zruší a hned ho zobrazí znovu potichu. V liště zůstane a ukazuje čas prvního zobrazení, ne čas ztišení. Trendová upozornění se to netýká; prahy ani opakování za 15 minut se nemění. Doklad je zkouška ve Zkušebně (2. 12. 2026); na telefonu majitele se to po instalaci zvlášť nezkoušelo.

**Označení „ztlumený“ je v nynější aplikaci širší než skutečné ticho:** kontrola varuje i při systémové důležitosti DEFAULT=3, kterou Android řadí mezi úrovně se zvukem. Berte varování jako pokyn zkontrolovat nastavení. Chybějící varování ani stav „aktivní“ nezaručují doručení. Přesné [pravidlo a podklad Androidu](../technika/alarm-dnd.md) vysvětlují rozdíl.

Při problému s uložením může přepnutí po opětovném otevření ukazovat předchozí hodnotu. Úspěšné **Vyzkoušet upozornění** jde jiným kanálem než nízký alarm a tento problém neověří. V repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026, je navíc [Vyzkoušet alarm nízké glykémie](#zkouska-nizkeho-alarmu), které jde kanálem nízkého alarmu; předchozí APK 1.44.0+58 ho nemá. Postup systémového povolení a skutečné doručení je stále nutné ověřit na konkrétním telefonu; zde byl ověřen kód a izolovaná pravidla.

<a id="zkouska-nizkeho-alarmu"></a>
<a id="zkouška-alarmu-nízké-glykémie-připravená-verze"></a>

## Zkouška alarmu nízké glykémie

> Tlačítko je v repozitáři a v APK **1.45.0+59**, **1.46.0+60** a novějších (u majitele dnes **1.52.0+72**). Majitel podle changelogu přeskočil rovnou na APK 1.46.0+60 (postaveno 11. 11. 2026 ve 22:46) a nainstaloval ho 12. 11. 2026 dopoledne; 1.45.0+59 se neinstalovalo. **Ověřeno vlastníkem dne 12. 11. 2026** podle pozdějšího zápisu `STAV-VYDANI-VEN-2026-11-05.md` (commit `536bec2fa`): na jeho telefonu s APK 1.46.0+60 zkušební notifikace (PS-5) přišla. Zkouška v režimu Nerušit a na jiných telefonech tím doložená není; projekt ji v `docs/BACKLOG.md` (commit `2430ebf00`) vede jako otevřenou. V předchozím APK **1.44.0+58** tlačítko není.

V **Nastavení** najdete hned pod **Vyzkoušet upozornění** položku **Vyzkoušet alarm nízké glykémie**. Po klepnutí aplikace pošle zkušební oznámení s titulkem „ZKOUŠKA — alarm nízké glykémie“ a textem „Toto je jen zkouška alarmu. Glykémie se neměřila.“

Zkouška jde stejným kanálem jako skutečný alarm nízké glykémie. Když máte zapnuté a povolené **Hypo alarm přebije režim Nerušit**, použije kanál, který Nerušit přebíjí; jinak běžný kanál nízké glykémie. Zvuk a vibrace tedy určuje nastavení tohoto kanálu v Androidu, stejně jako u skutečného alarmu.

Zkouška se nezapíše jako skutečný alarm. Na server se neodešle a nemění nastavení, prahy ani to, kdy přijde skutečný alarm. V **Historii upozornění** se objeví jako „Zkouška alarmu“. Má vlastní číslo oznámení, takže skutečný alarm nepřepíše.

Hláška „Zkušební alarm odeslán…“ znamená jen to, že aplikace oznámení předala systému. Rozhodující je, zda jste alarm opravdu slyšeli. Pokud ne, zkontrolujte povolení upozornění, přebití Nerušit, hlasitost budíku a nastavení kanálu nízké glykémie. Zkouška neověřuje měření senzoru ani běh aplikace na pozadí.

## Číst stav monitorování na pozadí

Přepínač **Monitorování na pozadí** odráží uložené zapnutí monitorování. Samotné zapnutí ještě nepotvrzuje běh služby nebo čerstvá data. Zelená ikona znamená, že je monitorování zapnuté a služba hlásí běh; oranžová upozorňuje, že je zapnuté, ale služba neběží. Postup nabídnutý tímto stavem je vypnout a znovu zapnout. Předpokladem je přihlášený účet a správně připojený zdroj.

Po zapnutí může přijít vysvětlení nastavení baterie. **Později** ponechá službu zapnutou bez udělení výjimky. **Otevřít nastavení** přejde do systému, kde zkontrolujte omezení aplikace, a pak se vraťte. Zelený text o vypnuté optimalizaci nepotvrzuje nepřetržitý provoz.

Pod stavem rozlišujte tyto údaje:

| Údaj | Co z něj poznáte |
|---|---|
| Čekání na první data | Panel ještě nemá evidovanou časovou aktivitu; dostupné měření tím není potvrzeno |
| Poslední měření CGM | Čas skutečného posledního bodu; nad 20min jej tento panel zvýrazní jako starý |
| Cykly služby, WorkManageru a popředí | Kdy se která cesta naposledy účastnila běhu; není to totéž jako nové měření |
| Poslední odeslání | Čas posledního evidovaného úspěšného push na server |
| Poslední chyba | Provozní kód s popisem a časem; obecný text „výpadek sítě“ nemusí přesně určit příčinu |

**Stav doloženého ověření:** starší podklad uváděl sestavení a majitelem hlášenou instalaci 1.34.0+48. Nynější [matice vydání](../zmeny/vydani.md) rozlišuje pozdější sestavení a instalace. Dokumentátor telefon neobsluhoval a konkrétní alarmové průchody tímto znovu nepřevzal. V řádku **Cyklus — služba: … · pojistka: … · appka: …** čtěte každou část zvlášť: čerstvá pojistka při chybějící/staré službě nepotvrzuje běh služby. [Význam stavů](../technika/stav-monitorovani-na-pozadi.md) odděluje uložené zapnutí, proces, cyklus, měření a doručení.

**Platnost vydání k 17. listopadu 2026:** majitel hlásí instalaci APK 1.42.0+56 dne 1. listopadu, 1.43.0+57 dne 4. listopadu, 1.46.0+60 dne 12. listopadu (přes 1.44.0+58; 1.45.0+59 se neinstalovalo, [doklady instalace](../zmeny/vydani.md#nasazeni-syai-hc-20261112)), 1.46.1+61 dne 16. listopadu a nyní používaného 1.46.2+62 dne 17. listopadu (pokaždé přes předchozí verzi, [doklady](../zmeny/vydani.md#vydani-darovani-20261117)). [Doklady run5/run6](../zmeny/vydani.md#run5-nenasazeno) rozlišují sestavení, nasazení serveru a instalaci. Tyto doklady nenahrazují původní zdrojový přezkum ani nový průchod tímto postupem na telefonu.

Panel se obnovuje přibližně každých 15sekund, pokud je otevřený. Tím se neslibuje nové měření každých 15sekund. Hranice 20min je pravidlo barvy tohoto panelu a nemění vámi nastavený alarm ztráty signálu. Při chybném čase telefonu mohou některé budoucí značky vypadat jako „právě teď“.

Červený řádek **Systém aplikaci odepřel přesné budíky** má tlačítko **Povolit**. Otevřete jím systémový průchod a po návratu zkontrolujte stav. Řádek může být přítomen i bez zapnutého monitorování, protože jde o samostatné oprávnění. Pokud systémový dotaz selže, řádek se také skryje; jeho nepřítomnost sama nezaručuje udělení.

U oznámení a baterie může naopak krátce při načítání nebo při nezjištěném výsledku svítit stejné varování jako při zákazu. Při nejistotě ověřte skutečnou volbu v systému. Text některých stavů v aplikaci slibuje více, než doloží jediné oprávnění; vždy ještě zkontrolujte čas dat.

Testovací hláška **Odesláno** znamená dokončené vyvolání testu. Při chybě se oznámení mohlo již zobrazit a selhat až navazující záznam historie. Rozhodující je proto pozorovaný výsledek a příslušný kanál, nikoli pouze text hlášky. [Technický výklad](../technika/nastaveni-obrazovka.md) odděluje jednotlivé kroky.

## Co znamená serverová kontrola po jídle

Server zkouší vyhodnotit jídlo ve stáří 90–150 minut. I normální výsledek uzavře jeho jednorázovou kontrolu; nejde o nepřetržité sledování každého jídla. Příznak provedené kontroly nedokládá, že telefon zprávu skutečně zobrazil. Telefon si čekající výsledek přebírá a řeší vlastní opakování i staré položky. Čas měření, ze kterého výsledek vznikl, ale telefon nedostává, a server může vybrat hodnotu i z jiného než hlavního senzoru nebo měření označené za podezřelé; proto může výzva po jídle vycházet ze starého měření ([známý problém V13](../zmeny/zname-problemy.md#upozornění-po-jídle-může-vycházet-ze-starého-měření-nebo-z-jiného-senzoru)). Než se podle ní zařídíte, ověřte aktuální hodnotu na senzoru. Přesné podmínky, omezení výběru glykémie a rozdíl mezi kontrolou, předáním a potvrzením popisuje [serverová cesta upozornění](../technika/alerty-server.md).

## Proaktivní informace

Aplikace může doplnit informaci o nižší regeneraci, vyšší aktivitě, souběhu HRV a kolísání nebo chybějících hodinkových datech. Tyto příznaky samy nemění navrženou dávku. Při rizikové hodině a klesající glykémii může vzniknout také další časné upozornění. Označení normálního skóre při chybějících datech není potvrzením nepřítomnosti rizika. [Význam jednotlivých signálů](../medicina/proaktivni-signaly.md) a [předání do telefonu](../technika/proaktivni-signaly.md) vysvětlují jejich dostupnost a omezení.

[Serverový podklad rizikového a nočního upozornění](../medicina/rizikove-skore-a-nocni-vzorec.md) je orientační pravidlo aplikace. Nízké skóre bez dostupných vstupů není potvrzení bezpečného stavu; počet nočních případů není stejný údaj jako počet hypo epizod v reportu.

## Kanály kontroly po jídle

V aktuálním zdrojovém snímku používá popředí i pozadí kanál **Po jídle — hypoglykémie**, **Po jídle — blíží se hypo** nebo **Po jídle — vysoká glykémie** podle výsledku serveru. Starý výsledek jde samostatným kanálem **Po jídle — opožděné záznamy** bez zvuku a vibrací v požadavku aplikace. Starý text výslovně uvádí, že nejde o aktuální stav.

Ve starším APK 1.41.0+55 mají čerstvá zpráva z otevřené aplikace i opožděný záznam dávku s desetinnou tečkou, například „Dali jste 6.5 U“; čerstvá zpráva z otevřené aplikace má s tečkou i glykémii. Čerstvá zpráva z pozadí používá čárku. V novějším zdrojovém chování ([doklady vydání](../zmeny/vydani.md#run5-nenasazeno)) mají čárku všechny tyto texty. Hodnota, čas a podmínky zprávy zůstávají stejné. Text je česky i při jiném jazyce aplikace. [Přehled rozdílů](../technika/oznameni-po-jidle.md#cisla-v-textu).

Zpráva z pozadí může mít obecnější titulek než zpráva z otevřené aplikace. Typ záznamu historie nemusí mít stejné jméno jako skutečný systémový kanál. Při kontrole zvuku proto otevřete nastavení příslušného kanálu v Androidu; samotný záznam historie ani běžný test nepotvrzuje jeho slyšitelnost.

Současné kanály jsou doložené zdrojem; jejich skutečné doručení na fyzickém telefonu nebylo dokumentátorem převzaté. U vibrací low/high navíc zůstává rozdíl mezi parametry vytvoření kanálu a zobrazení. [Jak kontrola funguje](../technika/oznameni-po-jidle.md) vysvětluje i případy, kdy opakování potlačí rezervovaný pokus po chybě. Tyto kroky byly ověřeny proti kódu a izolovaným příkladům; skutečný průchod nastavením Androidu čeká.

## Nové texty a opakování nízkého alarmu

Nízké prahové upozornění a jeho opakování používají stejný typ i zvolený kanál Nerušit. To samo nezaručuje zvuk: záleží také na systémovém povolení, zvuku kanálu a běhu příjmu měření. Historie ani čas posledního pokusu nepotvrzují, že jste alarm slyšeli.

V titulku či těle se glykémie a rychlost nyní píšou s desetinnou čárkou. U skóre rizika se při známém stáří nejméně 5 minut může objevit „data N min stará“. Pokud údaj o stáří není znám, dovětek chybí; jeho nepřítomnost tedy není potvrzení čerstvosti. Český název systémového kanálu rovněž neznamená obnovení zvuku po jeho uživatelském ztlumení.

Při souběhu cest ani po změně systémového času nelze z dokumentačních kontrol slíbit přesný počet skutečných zvuků. [Přesná pravidla, příklady a meze](../technika/alarmy-prah-a-opakovani.md) oddělují kontrolovaný programový průchod od skutečného telefonu.


[Jak vzniká číslo rychlosti](../medicina/cgm-rychlost.md) vysvětluje rozdíl poklesu, skutečné nuly a neznámého trendu. Samotné číslo neprokazuje, že upozornění prošlo všemi podmínkami a bylo doručené.


Informace „hlídám podle“ jiného senzoru popisuje přepnutí datového zdroje. Není potvrzením, že telefon právě doručí každé upozornění. [Výběr zdroje a stav informace](../technika/cgm-alarm-adaptery.md#informace-zaloha).


## Denní připomínka a upozornění na výpadek

Denní připomínka připomíná záznam podle uloženého plánu. Její zobrazení ani položka v historii nepotvrzují, že byl inzulin podán. Máte-li uložené odložení, aplikace nejprve čeká na tento termín a běžný denní čas mezitím znovu neposuzuje. Při otevření aplikace se časované připomínky dorovnávají samostatně i tehdy, když další úplná CGM synchronizace právě neproběhne.

U ztráty signálu jde o poslední uložený čas měření. Při výchozí mezi 15minut upozornění vyžaduje více než 15celých minut a další pokus omezuje 30minutový odstup. Není-li dosud uložený žádný čas měření, tato větev nic neoznámí. Ticho proto samo neznamená, že data přicházejí.

Systémové doručení může selhat i po zapsání místního času pokusu. Samotné markery, historie nebo serverový log proto nejsou potvrzením, že se oznámení ukázalo a bylo přečteno. Při nejasném stavu zkontrolujte [časy a chyby v diagnostice](diagnostika.md); [technický výklad](../technika/cgm-pripominky-a-kontroly.md) uvádí přesné podmínky a meze opakování.

Informační upozornění ID 41 na přerušenou cestu k alarmům používá u samotného stavu „žádný živý zdroj“ desetiminutové čekání před zobrazením a po návratu zdravého stavu deset minut před zrušením. Jiné sledované poruchy do vstupního čekání nespadají. [Podrobný uživatelský výklad](mobilni-ochrany-r1-md.md#upozorneni-na-prerusenou-cestu-cgm) vysvětluje, proč nejde o hypo ani predikční alarm a proč rozhodnutí kódu není důkaz doručení.

Časované připomínky používají společný [plánovač oznámení](../technika/presne-budiky.md). Záznam naplánovaného času nebo úspěšný návrat jeho zrušení není potvrzení, že jste upozornění viděli. Stav ověřujte také v aplikaci a systémovém nastavení oznámení.

[Samostatný postup denní připomínky](denni-pripominka-davky.md) vysvětluje přesné volby času, U, typu a pera. Popisek Uložit do DB neznamená automatický zápis dávky z oznámení.

[Plánované a opožděné připomínky](planovane-pripominky.md) odlišují starý plán, zobrazený text a skutečný záznam. Vybrané připomínky mají společnou frontu; denní dávková série a reaktivní CGM alarmy mají vlastní cesty.

Historie upozornění otevřená v telefonu čte místní záznamy. Popsaná mobilní cesta neobnovuje plný text této historie ze serverového archivu při změně telefonu. [Rozdíl místní historie, serverového záznamu a doručení](../technika/notifikace-archiv-historie.md) uvádí přesný doložený rozsah.

Pizza připomínka uchovává údaje z naplánování. Čas měření u CGM proto čtěte společně s textem; samotné doručení nepřidává nové měření. Po změně porce vede příslušná cesta nejprve k plánu bez původního čísla a teprve potom může přijmout nové serverové číslo. [Přesný životní cyklus a jeho meze](../technika/pizza-pripominky.md) vysvětluje také historii, vypnutí a klepnutí.

[Samostatný postup čtení a mazání historie](historie-oznameni.md) rozlišuje archivní detail,živé klepnutí,potvrzení smazání a chybu načtení.

[Úplný postup stránky Menu → Upozornění](nastaveni-oznameni.md) vysvětluje každý přepínač,posuvník,časovou volbu,systémové povolení a aktivní diagnostiku.
