# Průvodce, stavové texty a velikost písma

[Technika](README.md) · [První nastavení](../uzivatel/prvni-spusteni.md) · [Zdroj dat](../uzivatel/zdravi-a-zdroje.md) · [Reference](../reference/mobile/stavove-texty-a-pruvodce.md)

Volba uživatele, skutečné připojení a příchod dat jsou různé informace. Zdrojový mobil **1.32.0+46** je využívá k upřesnění několika textů. Tyto změny nejsou samy novým výpočtem dávky ani důkazem funkčnosti služby. Dostupnost v konkrétní instalaci stanoví [evidence vydání](../zmeny/vydani.md); nový telefonní průchod zde nebyl proveden.

## Kdy zdroj říká Nepřipojeno

V sekci Moje zdroje dat určuje stav server a mobil k němu přiřadí text, barvu a ikonu. Při stavu not_connected má věta o tom, že zdroj používáte, podklad jen tehdy, když záměr výslovně zní use.

| Záměr při not_connected | Viditelný význam | Styl |
|---|---|---|
| use | Používáte, ale není připojeno | Varovný |
| Nevybráno nebo neznámý kód | Nepřipojeno | Neutrální |
| dont_use nebo pause | Nepřipojeno | Neutrální |

V běžné odpovědi mají nepoužívané a pozastavené zdroje vlastní stavové větve; tabulka přesně vymezuje případ, kdy přesto přijde not_connected. Neznámý záměr parser převádí na null. Pomocník sám nezkoumá connected ani poslední data. Ikona odpojení je v obou textových variantách stejná. Stav ok nadále bere stáří posledních dat, nikoli datum připojení; změna neodstraňuje ostatní rozlišení v [pravidlech zdrojů](wearable-zdroje.md).

## Poslední krok průvodce

WhatsNextStep se řídí právě sledovaným WizardState. První řádek při přesné volbě senzoru none vysvětluje ruční glykémii přes plus a možnost připojení později. Třetí řádek při penType=none vysvětluje ruční evidenci dávek. Druhý řádek o jídle a čtvrtý o nastavení zůstávají společné. Od commitu `9e87a7f90` (13. 11. 2026; ve vydaných APK od 1.46.1+61, včetně 1.46.2+62 nainstalovaného 17. 11. 2026) třetí řádek bez pera (`u12WizardNextNoPen`) odkazuje na Menu → Inzulínová pera a čtvrtý (`wizardV2Next4`) na pozdější doladění „v Menu“; starší APK 1.46.0+60 má v obou „v Nastavení“. Stejným commitem se ve všech třech jazycích změnilo dalších 13 nápověd průvodce (uvítání, pero, profil, ICR a ISF bez hodnoty, termín, zásoby, katalog léčby hypoglykémie, shrnutí a předčasné dokončení). `wizardV2LanguageHow` zůstává „v Nastavení“, protože jazyk v Nastavení je.

Nejde o zkoušku integrace: výběr Dexcomu například sám nedokládá, že nyní přišla hodnota. Pokud není dostupný Cubit, build použije null a původní texty o senzoru a peru. Tento fallback není totéž jako uživatelova výslovná volba bez zařízení.

Krok má stabilní ID whats_next a optional=true. Nemá vlastní ukládání, dokončovací tlačítko ani síťový dotaz. Dokončení přes Hotovo vlastní obálka průvodce. Celých sedm definic tohoto kroku je popsaných v referenci.

<a id="co-ted-pripojeni-n15"></a>

### Současný kód repozitáře: nepřipojený senzor a návrat účtu

Popis výše bez zjišťování připojení platil pro starší APK 1.41.0+55. Od změn [run5](../zmeny/vydani.md#run5-nenasazeno) (`1d4fc0e26`), tedy ve vydaných APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v současném kódu repozitáře, krok při otevření jednou zjistí připojení zvoleného senzoru stejnou funkcí `zjistiPripojeniCgm` jako checklist Shrnutí. Pro Dexcom, Libre 2 a Syai vrací připojeno, nepřipojeno nebo nevíme; pro volbu bez senzoru a jiné hodnoty nevíme. Jen výsledek nepřipojeno nahradí slib první glykémie „do pár minut“ větou, že senzor zatím není připojený a připojí se v **Menu → Senzor**. Nevíme a dosud nedokončené zjištění ponechají původní text; volba bez senzoru má přednost. Zjištění čte stav služeb a poslední hodnotu, nic neukládá a není zkouškou alarmu. Komentář třídy „nic nečte“ tím v APK 1.46.0+60 i v repozitáři přestal platit.

<a id="navrat-uctu-n17"></a>

Uvítání průvodce ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v současném kódu repozitáře jednou načte serverový profil (timeout 8 s). Má-li cílové rozmezí s horní mezí nad dolní a aspoň jedno z ICR, ISF nebo jména, ukáže pruh, že účet už je nastavený a na tomto telefonu stačí projít povinné kroky a pak **Dokončit teď**. Rozhodnutí ovlivní jen tento text: nic nepřeskakuje a nic neukládá. Server dává profilu výchozí cíl 3,9–10,0 mmol/L, proto o pruhu v praxi rozhoduje ICR, ISF nebo jméno; jméno vyplněné mimo průvodce stačí také. Povinný blok průvodce (po cílové rozmezí) se nemění. Věta pruhu o předvyplnění ze serveru platí pro cílové rozmezí a profil. Trendové prahy průvodce načítá z místního zabezpečeného úložiště (`alert_rising_threshold`, `alert_falling_threshold`), ne z profilu. [Úklid účtu](uklid-uctu.md) tyto klíče při přepnutí účtu maže a [obnova nastavení](obnova-nastaveni.md) je ze serveru nevrací; obnoví jen `notif_rising_threshold` a `notif_falling_threshold`. Krok Trendové prahy proto ukáže výchozí 6,5 a 4,5 mmol/L a `completeWizard` je při dokončení, také přes **Dokončit teď** (poprvé nabízené právě na kroku Trendové prahy), zapíše do `notif_rising_threshold` a `notif_falling_threshold` místo hodnoty obnovené ze serveru a trendová upozornění zapne. Tato cesta platí v APK 1.46.0+60 i v repozitáři a platila už ve starším APK 1.41.0+55, které pruh nemělo; pruh jen vede k rychlému dokončení. Po přepnutí účtu nebo nové instalaci proto trendové prahy zkontrolujte v **Menu → Upozornění** u položek **Glykémie nad prahem a stoupá** a **Glykémie pod prahem a klesá**; stránka Nastavení je nemá. Kroky upozornění a Nerušit, které pruh jmenuje, existují jen na Androidu.

## Rady před reportem

Před vytvořením odkazu dialog nejprve zjistí období ze serveru s popsanou náhradní variantou. Potom načte místní typ pera, konfigurace a uložené záměry zdrojů. Helper vybere radu k peru a Garminu:

- Pero se připomene, pokud zvolený typ není přesně none nebo je evidované alespoň jedno pero. Jinak se místo skenování ukáže **Zkontrolujte zapsané dávky**.
- Garmin se připomene jen při výslovném uloženém use. Samotná existence jiné nositelnosti tuto radu nezapíná.
- Pokud čtení podkladů vyhodí výjimku, ponechá volající obě původní rady. Chybějící uložený typ pera se však před helperem převádí na none; běžné null proto samo neznamená obě rady.

Jde jen o text přípravy. Neprovádí se sken ani synchronizace a žádná z těchto rad není dodatečnou blokací reportu. Dialog dál vysvětluje vznik odkazu přístupného bez přihlášení a možnost jeho zneplatnění. **Zrušit** vrací false, zavření mimo dialog null; jen výslovné true a mounted pokračuje k vytvoření odkazu.

Přípravný příznak _preparingExport se vypíná po dotazu na období, tedy ještě před novými asynchronními čteními nastavení a otevřením dialogu. Není to zámek celé přípravné metody. Zde je doloženo pořadí ve zdroji, nikoli skutečně reprodukované dvojí klepnutí. Úplná reference ExportPage je stále samostatná rozpracovaná oblast.

## Platnost odkazu a jazyk přehledu

Export používá české popisky **Export pro lékaře**, **Report vygenerován**, **Otevřít v prohlížeči**, **Sdílet odkaz** a **Export surových dat**. Oprava diakritiky sama nezavádí kompletní anglickou verzi této stránky.

Pro alespoň 48 zbývajících hodin bere popis platnosti celé dny: 1 den, 2–4 dny, ostatní dní. Helper zachovává původní číslo, tvar volí podle absolutní hodnoty. Tato větev nenastavuje délku platnosti, pouze formátuje rozdíl času telefonu a serverového expires_at. Přesnou expiraci nadále určuje server.

Nadpis hlavního přehledu nyní používá stejný lokalizační klíč jako spodní navigace: v angličtině **Overview**. Čip synchronizace používá pro minuty existující lokalizaci a pro hodiny/dny nové řetězce. Údaj pod jednu minutu zůstává pevné „< 1 min“. Chybějící čas se zobrazí jako lokalizovaných nula minut; není to důkaz právě úspěšné synchronizace. Hranice stáří čte celé inMinutes a varuje při hodnotě větší než 15, tedy až při 16 celých minutách. Čip popisuje poslední dokončení synchronizace, nikoli stáří samotné glykémie; příznak částečného dokončení má vlastní styl.

## Velké písmo v nabídce plus

MainScaffold otevírá nabídku s useSafeArea=true, aby její horní okraj respektoval systémový prostor. Běžné dvojice dlaždic se při MediaQuery.textScaler.scale(10)>=16 skládají svisle přes celou šířku, s mezerou 12 mezi nimi. Při lineární škále jde o160 % včetně. Při nelineární škále rozhoduje vzorek velikosti 10, nikoli univerzální procento pro všechny texty.

Jediná široká dlaždice používá vlastní dřívější větev. Menší písmo zachovává dva sloupce; lichá běžná položka má prázdné druhé místo. Identita, pořadí, viditelnost a akce se touto změnou nemění. Editor řazení má samostatný strom. Přítomnost těchto pravidel není důkazem, že každá velikost textu a zařízení už projdou vizuální kontrolou.

Na stránce per se samostatné tlačítko pod seznamem ukáže pouze při neprázdných penConfigs. Prázdný stav už nabízí vlastní Přidat pero, takže tam nevzniká druhá stejná akce. Obě varianty dál vedou k průvodci přidáním.

## Doložení

84 nových kontrol vykonalo původní větve výběru textů: záměr v cs/en/sk, čtyři kombinace průvodce a fallback, hranici škály,32 kombinací rad a český počet dní. Lokalizace čte hodnoty ARB přes výslovný nosič; neproběhly generované Flutter delegáty, render ani systémové škálování. Nová matice časů čipu a rady načítané ze skutečného úložiště jsou pouze zdrojově přezkoumané.

116 starších karet čtyř souborů má doložený přezkum:110 nezměněných tokenů/metadat a šest výslovně upravených významů. Nových 11 karet obsahuje celý poslední krok průvodce a vybrané pomocníky. Není tím dokončený celý Dashboard, ExportPage ani seznam per. Vlastník: mobilní průvodce a prezentační vrstva. [Podrobný rozsah kontrol](../vyvoj/overeni-dokumentace.md#overeni-u12-drobne-ui).
