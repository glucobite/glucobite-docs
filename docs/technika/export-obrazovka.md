# Obrazovka reportu: od náhledu ke sdílení

[Technická dokumentace](README.md) · [Postup pro uživatele](../uzivatel/report-a-sdileni.md) · [Reference 62 definic](../reference/mobile/export-obrazovka.md) · [Server reportů](reporty.md)

Obrazovka **Export pro lékaře** připravuje náhled, vyžádá vydání veřejného odkazu a nabídne jeho otevření či sdílení. Výpočty reportu provádí server. Samostatné CSV exporty používají přihlášené API a jiné časové okno než HTML. Stránka je dostupná na trase `/export`; seznam **Vydané odkazy** zůstává přístupný i bez úspěšného náhledu.

Tato kapitola popisuje celý `mobile/lib/presentation/pages/export/export_page.dart` ze zdrojového snímku 18. října 2026, mobil 1.32.0+46. Jde o doložený zdrojový stav, nikoli tvrzení o novém nasazení. Poslední doloženou instalaci uvádí [evidence vydání](../zmeny/vydani.md). Staticky jsou přezkoumány všechny definice; 39 nových kontrol vykonalo vybraná původní těla nad výslovnými náhradami závislostí v paměti. Flutter, skutečný server, trezor ani systémové sdílení při nich neběžely.

## Stav stránky a náhled

Výchozí rozsah je 14 dní. Otevření stránky nic nepočítá. Uživatel může vybrat 14, 30 nebo 90 dní a teprve tlačítkem **Načíst náhled** spustí požadavek. Změna rozsahu vymaže model náhledu, příznak předchozího požadavku a chybový text. Výběr je zakázán, když je aktivní načítání, generování nebo přípravný dotaz.

| Stav | Co obrazovka ukazuje | Co ho mění |
|---|---|---|
| Před prvním načtením | Výběr dnů a tlačítko náhledu | Výslovný stisk načtení |
| Načítání | Časovou animaci do 95 % | Odpověď nebo chyba `report-data` |
| Chyba náhledu | Text chyby a **Zkusit znovu** | Další načtení nebo změna rozsahu |
| Náhled | Úplnost, CGM souhrn, upozornění a generování | Změna rozsahu nebo další úkon |
| Přípravný dotaz | Zakázané generování, bez procent výpočtu | Dokončení pomocného dotazu |
| Vydávání odkazu | Druhou časovou animaci do 95 % | Zpracování odpovědi `generate` |

`_loadPreview` nastaví `loading=true`, smaže chybu a označí, že o náhled už bylo požádáno. Volá `GET /api/v1/export/report-data?days=…` s `receiveTimeout` 300 sekund. To je nastavení přijímacího timeoutu tohoto požadavku, nikoli záruka délky celé operace od klepnutí. Model `ReportData.fromJson` vytvoří až při stále připojené stránce. Výjimku převede na text; zde nepoužívá srozumitelnější převodník serverových chyb z generování.

Opakovaný pokus sám starý objekt náhledu nemaže. Při chybě ho však překryje chybová větev. Metoda neobsahuje pořadové číslo požadavku: dvě přímá souběžná zavolání v izolované zkoušce dovolila starší odpovědi přepsat novější. Běžné ovládání během načítání tlačítko skrývá a rozsah blokuje; tato zkouška proto není důkazem konkrétního dvojkliku na telefonu.

## Jak se zobrazují čísla

Obrazovka metriky nepřepočítává. Úplnost převezme z `quality.completenessPct`, text zaokrouhlí na celé procento a barvu zvolí podle nezaokrouhlené hodnoty: od 70 % zelená, jinak oranžová. Vedle toho uvádí počet použitelných dnů vůči dnům období. V současném kódu repozitáře (N18, `1d4fc0e26`, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../zmeny/vydani.md)) jsou oba údaje rozdělené a vysvětlené. „Kompletnost druhů dat: N %“ je podíl splněných podmínek [CALC-REPORT-COMPLETENESS](report-souhrnne-ukazatele.md): pokrytí CGM alespoň 70 %, rychlý inzulin, dost jídelních záznamů, aktivní inzulin a u uživatele Garminu jeho data; nejde o podíl dnů. „Dny s daty: X z Y“ je `validDays` (dny s glykémiemi) z `periodDays`. Vysvětlující věta aplikace uvádí jen glykémie, inzulín, jídla a aktivní inzulín, bez prahů a bez Garminu (FIND-D3-890). Vydané APK 1.41.0+55 píše „Kompletnost: N%“ a „X/Y dní s daty“, takže „100 %“ vedle „13/14“ mohlo vypadat jako rozpor. TIR a CV mají jednu desetinnou číslici a procento, GMI je přímo převedené na text s procentem; průměr má jednu desetinnou číslici, ale v této malé buňce není dopsaná jednotka.

Při `validDays == 0` přibude lokalizované upozornění. **Generování tím není zablokované.** Serverová upozornění se vypisují v samostatných kartách. Zelená úplnost proto není potvrzením použitelnosti všech částí zprávy, úplnosti jídel nebo klinické správnosti. Význam samotných metrik vysvětluje [medicínská část](../medicina/README.md).

## Období a potvrzení vydání odkazu

Před hlavním dialogem se aplikace ptá `GET /api/v1/export/period` s vybraným počtem dnů. Helper omezuje čekání na čtyři sekundy a při chybě vrátí `null`; podkladový požadavek výslovně neruší. Když obě serverové hranice projdou `DateTime.tryParse`, zobrazí je. Nehlídá pořadí hranic nebo shodu délky s počtem dnů. Dart parser může normalizovat přetečený den, což doložila zkouška s 30. únorem. Běžný serverový kontrakt poskytuje řádná data; mobilní helper sám není jeho přísným validátorem.

Při jediné nečitelné hranici se celé období dopočítá z kalendářního data telefonu: od dneška minus zvolený počet kalendářních dnů do včerejška. Připojí se vysvětlení, že jde o orientační údaj. Kalendářní konstrukce nepoužívá násobky 24 hodin a nevnáší tím posun přes změnu času.

Rady k peru a Garminu vycházejí z uloženého nastavení, konfigurací per a cache záměrů zdrojů. Bez pera se připomene kontrola ručních dávek. Garmin se připomíná pouze při záměru `use`. Při výjimce čtení zůstanou obě obecné rady. Nejde o ověření, že synchronizace skutečně proběhla. Přesné rozlišení `null` v helperu a jeho volajícím popisuje [reference](../reference/mobile/export-obrazovka.md#symbol-8811051224e22d39).

Dialog vždy připomíná jídla, ukazuje období a vysvětluje veřejný přístup bez přihlášení, omezenou platnost a možnost odvolání. Současný viditelný text **neslibuje pevně 48 hodin**; přesnou platnost má sdělit server po vytvoření. Starý komentář o 48 hodinách nepřepisuje dnešní widget. Tlačítko **Rozumím, vytvořit odkaz** vrací `true`; jen tento výsledek při stále připojené stránce vede k `_generateReport(acknowledged:true)`. Zrušení nebo zavření dialogu tuto větev nespustí.

## Příprava požadavku a odpověď serveru

Po potvrzení proběhne pomocný dotaz na data zdrojů označených jako nepoužívané. Prázdný seznam vede bez další otázky k zahrnutí. Jinak uživatel vybírá zahrnutí nebo vynechání; zavření bez volby vrátí `cancelled` a POST se nespustí. Výběr zdrojů platí jen pro tento export. Navazující `DeviceContext.resolve` dodá verzi aplikace; pokud není řetězcem, volající ji nepředá. Builder těla vždy dostane potvrzení úkonu a případnou volbu zdrojů.

`POST /api/v1/export/generate` dostane aktuální `days`, sestavené tělo a přijímací timeout 300 sekund. Po odpovědi stránka čte `report_url`, `pdf_url`, `expires_at` a `id`. URL si ukládá pouze tehdy, když je neprázdné a ID je typu `int`. Teprve potom při `mounted` otevře nabídku. Úspěch této metody tedy znamená získání odkazu; jeho HTML se může připravovat až při otevření.

| Situace | Skutečné současné chování |
|---|---|
| Pomocný dialog zrušen | Nevznikne POST pro vydání odkazu |
| Chyba při POST nebo zpracování odpovědi | Při připojené stránce se ukáže `describeApiError` s náhradním vysvětlením neúspěchu |
| Odpověď je mapa bez `report_url`, případně s prázdným URL | Žádná nabídka a žádná zvláštní chybová zpráva; animace skončí |
| `pdf_url` má neřetězcový typ | Přetypování vyvolá chybu, přestože PDF volba už v nabídce není |
| Odpověď dorazí po odchodu ze stránky | Při platném ID/URL se ještě zavolá zapamatování URL; nabídka se neotevře |

Vyvolání repository před `mounted` je doložené pořadím kódu a RAM zkouškou. Samotná tato zkouška nedokazuje zápis do skutečného trezoru, změnu účtu ani únik dat. Repository používá vlastní pravidla ukládání a potlačení chyb. Tato kapitola je nevydává za nově vykonaný kód; uživatelské souvislosti obsahuje [správa vydaných odkazů](../uzivatel/report-a-sdileni.md#vydané-odkazy).

## Mezery mezi asynchronními kroky

Příznak `preparingExport` kryje jednotlivý dotaz, nikoli celou přípravu. V prvním dialogovém toku se vypne před čtením nastavení. Při vlastním generování se vypne před případnou volbou zdrojů a před čekáním na `DeviceContext`. `generating` se zapne až bezprostředně před POST.

V izolované zkoušce byly při pozastaveném načítání zařízení oba příznaky vypnuté. Po řízené změně `days` ze 14 na 90 zůstal pomocný dotaz pro 14 dní, ale POST už požádal o 90 dní. Dvě přímá zavolání metody vytvořila dva POST. To dokládá chybějící vlastní zámek a snímek parametrů metody. Skutečná dostupnost konkrétního klepnutí během dialogu, délka této mezery a projevy na telefonu zde měřené nejsou. Vlastník mobilu má při případné opravě rozhodnout o pokrytí celého úkonu jedním stavem a neměnnými parametry; dokumentační práce aplikaci neupravuje.

## Platnost a nabídka sdílení

Text platnosti vzniká jednorázově při sestavení nabídky. Serverové datum se převádí do místního času telefonu a porovnává s jeho hodinami. Chybějící či nečitelné datum má vlastní vysvětlení. Záporný zbytek znamená vypršel; přesná nula ještě vypíše 0 minut. Od 48 celých hodin se zobrazují celé dny, od jedné hodiny celé hodiny, jinak celé minuty. Datum nemá rok. Nejde o živý odpočet ani nové serverové ověření tokenu.

Dolní nabídka používá `SafeArea`, spodní `viewInsets`, povolenou větší výšku a vlastní posouvání. Obsahuje otevření HTML v externím prohlížeči, systémové sdílení odkazu a dva CSV exporty. PDF volbu neobsahuje. **Sdílet odkaz** skutečně spouští systémové sdílení, i když jeho podtitul říká „Zkopírovat URL“; přímé volání schránky zde není.

Každá akce nejprve uzavře nabídku. Otevření prohlížeče ignoruje bool výsledek `launchUrl`. Volání prohlížeče a sdílení URL nemají vlastní catch; `_generateReport` na výsledek sheetu nečeká, a proto jeho catch tyto pozdější chyby nepokrývá. Konkrétní chování pluginů při chybě nebylo na zařízení vykonáno.

## CSV po dobu stahování

Callback sestaví URL s počtem dnů při klepnutí. `_downloadCsv` stáhne řetězec, vyhledá dočasný adresář, uloží jej jako `GlucoBite_CGM_N d.csv` nebo `GlucoBite_Insulin_N d.csv` a předá soubor systémovému sdílení. Null tělo odpovědi nahradí prázdným textem. Neobsahuje kontrolu hlavičky CSV, unikátní jméno pro každý pokus ani vlastní úklid souboru.

Název souboru čte aktuální počet dnů až po čekání. Při řízené změně rozsahu proto zkouška získala požadavek pro 14 dní a název pro 30 dní. Úspěšný tok také pokračoval přes náhrady zápisu a sdílení po zániku stránky. `mounted` chrání jen zobrazení chyby. Tato vlastnost je odlišná od zániku animace, který ruší pouze její časovač. Obsah a serverové období CSV vysvětluje [uživatelský postup](../uzivatel/report-a-sdileni.md#csv-a-ostatní-exporty).

## Co znamenají procenta a názvy fází

| Animace | Pravidlo | Přibližný první okamžik stropu |
|---|---|---|
| Náhled | Každých 400 ms přidá 0,02, nejvýše 0,95 | 48. tik, přibližně 19,2 s |
| Vydávání odkazu | Každých 500 ms přidá 0,015, nejvýše 0,95 | 64. tik, přibližně 32 s |

Obě animace vybírají fázi podle `floor(progress × počet fází)` a procento zkrátí na celé číslo. Náhled má šest názvů fází, generování sedm. Texty o CGM, inzulinu, jídlech či HTML jsou časová prezentace, nikoli zprávy o skutečně dokončených výpočtech. Časovač zůstává aktivní i na stropu a zruší se až v `dispose`. Zánik animace neruší API požadavek. Tento dlouhodobě doložený limit je veden pod FIND-D3-13; nové dokumentační ověření jej nezapočítává jako nový nález.

## Důkazy a hranice převzetí

Nových 39 kontrol pokrývá období, hraniční platnost, náhled, přípravu a zpracování odpovědi, souběžná přímá volání a pořadí CSV. Vykonaná těla zůstala původní s jedinou výslovnou úpravou: `_popisPlatnosti` dostal místo jednoho `DateTime.now()` řízené hodiny. Flutter stavová obálka, Dio, parser náhledu, pomocníci zdrojů, DeviceContext, repository, soubory a sdílení jsou náhrady v paměti. Čtyřsekundové čekání, vykreslení dialogů, skutečné přihlášení, přepnutí účtu a účinky pluginů nejsou tím doložené.

První průchod měl 38 z 39 úspěchů kvůli nesprávně typované prázdné mapě v testové odpovědi. Po opravě tří náhrad na `Map<String,dynamic>` prošlo 39 z 39 beze změny očekávání nebo aplikace. První výsledek zůstal uchovaný. Předchozí ověření helperů rad a českého plurálu se nezapočítává podruhé. Úplnou evidenci, omezení a další postup obsahuje [přehled ověření](../vyvoj/overeni-dokumentace.md); zdrojové karty mají konkrétní odkazy v [referenci](../reference/mobile/export-obrazovka.md).

Navazující části mají úplný výklad a referenci: [Vydané odkazy](vydane-odkazy.md), [volba nepoužívaných zdrojů](report-nepouzivane-zdroje.md) a [modely náhledu](report-nahled-modely.md). Jejich 50 kontrol vykonává původní helpery; nenahrazuje původní omezení dřívějšího nosiče ExportPage.
