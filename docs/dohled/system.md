# Systém: služby, tok dat a provozní doklady

[Dohled](README.md) · [Pacienti](pacienti.md) · [Chyby appky](chyby.md) · [Ovládání](ovladani.md)

**GUIDE-DOHLED-SYSTEM.** Stránka **Systém** spojuje kontrolu backendu s doklady o zálohách, certifikátu, úklidu a testech. Je určena správci přihlášenému do dohledu. Část podkladů přichází z API, část z předaných stavových souborů. Otevření stránky nespouští zálohu, migraci ani opravný skript.

## Doporučený průchod

1. Zkontrolujte stav a rozhodný čas odpovědi backendu. Při problému spojení oddělte výpadek backendu od chyby přihlášení do dohledu.
2. Prohlédněte databázi, migrace, plánované úlohy a úložiště.
3. Zkontrolujte **Tok dat ze zdrojů** a **Čerstvost ingestů**. Jsou to odlišné pohledy na příjem dat.
4. U konkrétního člověka pokračujte na **Pacienti**. Čerstvý platformní záznam nepotvrzuje funkční přenos u všech.
5. Přečtěte **Hlídač alertů** a stav každé provozní potvrzenky. Chybějící doklad není automaticky důkaz neprovedené práce.
6. Nakonec porovnejte verze a historii příjmů dat. Při nápravě používejte příručku pro svou instalaci; autorovy konkrétní cesty v nápovědě nejsou univerzální konfigurace.

## Služby a úspěšnost upozornění

Čtyři karty kontrolují dotaz do databáze, shodu migrací, registr plánovaných úloh a schopnost zapsat do datového adresáře. Zápisová sonda je skutečným drobným serverovým zápisem. Tvorba této dokumentace ji nespouštěla.

Zelené **Plánované úlohy** znamenají, že registry běhů nevykazují daný problém. Úloha, která vrátí chybový výsledek místo výjimky, může sama o sobě vypadat živě; proto se nezávisle sleduje příchod dat. Souhrnný stav backendového `/system` zahrnuje i zdroje dat, takže může být horší než čtyři základní karty.

**Úspěšnost upozornění** je dodatečné vyhodnocení označených upozornění, nikoliv měření jejich slyšitelnosti. Ukazuje trefné, plané a nevyhodnotitelné případy po jednotlivých úlohách. Procento je `100 × trefné / (trefné + plané)`, na jedno desetinné místo; nevyhodnotitelné případy se ze jmenovatele vynechávají. Bez rozhodnutého případu je procento neznámé. Například dvě trefy, jedna planá událost a pět nevyhodnotitelných dávají 66,7 %, nikoliv 25 %.

Součty pocházejí z paměti běžícího backendu od jeho startu a restartem začínají znovu. Starší server bez pole `outcome` vede k neznámému stavu. Samotný panel neovlivňuje doručování upozornění a nevyvolává správní poplach. Význam trefy závisí na pravidle příslušného typu upozornění; procento nelze použít jako klinickou validaci celého systému.

## Tok dat ze zdrojů

Panel sleduje Dexcom, Libre, Garmin, Oura a Health Connect. Základní kontrola čerstvosti používá následující pravidla:

| Zdroj | Ještě čerstvé do | Zhoršené nad | Staré nad | Časová kotva |
|---|---:|---:|---:|---|
| Dexcom, Libre | 15 min | 15 min | 30 min | Čas měření vybrané rodiny CGM. |
| Garmin, běžné průběžné metriky | 90 min | 90 min | 180 min | Časy jednotlivých známých metrik; řádek odráží nejhorší známý stav. |
| Garmin SpO₂ | 36 h | 36 h | 72 h | Samostatná denní metrika; nemá tříhodinový práh ostatních položek. |
| Oura, Health Connect | 36 h | 36 h | 72 h | V této platformní sondě čas vložení záznamu, nikoliv nutně den měření. |

Porovnání je přísné `>`: přesných 15 minut CGM je ještě fresh, přesných 30 minut je aging/degraded. Zpětné vložení starého spánku může obnovit platformní čerstvost Oury, ačkoliv nejde o nově naměřený spánek. Nezaměňujte ji s per-pacientskou kotvou na stránce Pacienti.

Sonda vybírá maximum přes platformu. U CGM v této cestě nepoužívá úplně stejné filtry jako pacientský dohled, například samostatně nevylučuje smazané řádky a budoucí časy. Čísla různých panelů proto nemusí být totožná. U wearables doložený nulový počet připojených účtů vede k **nikdo ho nepoužívá**, i když v databázi zůstala stará historie.

Dexcom a Libre se pro správní poplach posuzují jako skupina. Když alespoň jedna známá rodina není stale/unknown, druhá se může zobrazit jako mlčící záloha bez samostatného poplachu. Za tekoucí se zde počítá i degraded; neznamená to přísně nejčerstvější kategorii. Druhý senzor, který nikdy nic nedodal, sám nedrží skupinu v poruše. Je to pravidlo platformního hlídače, nikoliv důkaz, že alternativní senzor patří témuž člověku.

Health Connect má v doložené politice výslovnou dočasnou výjimku z hlídání čerstvosti. Jeho řádek a stáří zůstávají viditelné, ale nevytvářejí tento poplach. Důvod v komentáři vznikl u dřívějšího vydání; příručka z něj neodvozuje aktuální stav telefonu. Platná větev kódu je existence výjimky, která se musí posoudit při údržbě nasazení.

Garmin má rozpis metrik a odmítnutých vzorků. Rozpis odděluje metriky, které zestárly, od těch, jejichž čas tato sonda nedohledala. Neznámý výsledek sám nedokazuje, že metrika v celé historii nikdy nepřišla: starší data zařízení bez dohledatelné identity mohou být mimo rozsah vyhledání. **Odmítnuto serverem** počítá důvody zahození od startu procesu, například neznámou metriku. Přijatá HTTP dávka neznamená, že se uložil každý vzorek. Pokud starší backend rozpis nebo čítač neposlal, panel přizná neznámý stav.

## Čerstvost ingestů: kolik účtů má data

Tento panel počítá připojené a čerstvé účty, procento čerstvých a medián stáří; nápověda doplňuje 90. percentil. U registrovaných wearables vychází připojení z evidence připojených účtů, takže do jmenovatele mohou vstoupit i lidé bez jediného měření. U zdrojů bez použitelného registru se připojení odvozuje z dostupných řádků v posledních 90 dnech.

Čerstvý účet má stáří přísně **menší než** nastavený práh: výchozí 30 minut pro CGM, 3 hodiny pro Garmin a 36 hodin pro denní zdroje. Rovnost už není čerstvá. Procento je `100 × čerství / připojení`, na jedno desetinné místo. Medián a p90 vycházejí jen z účtů s dostupným časem; připojený účet bez dat sníží procento, ale nemá nekonečné stáří přidané do mediánu.

Garmin zde pro každého uživatele používá nejstarší známou metriku a jediný nastavený práh, výchozí tři hodiny. I jednodenní známá SpO₂ tak může snížit procento čerstvých, zatímco v samostatném metrickém panelu se posuzuje podle denních prahů 36/72 hodin. U Oury a Health Connectu je i zde použita kotva vložení denního záznamu. `pipeline_state = ok` stačí jeden čerstvý účet; neznamená to 100% čerstvost. U jediného účtu se výslovně uvádí, že nejde o statistiku více osob. Selhání jednoho zdroje může být viditelné uvnitř jinak úspěšné obálky.

## Hlídač alertů

Hlavním kanálem je nakonfigurovaný webhook Home Assistantu. Panel rozlišuje **vypnuto vědomě**, **zapnuto, ale nefunguje konfigurace** a `armed`. Poslední z těchto stavů je odvozen z příznaku spuštěného hlídače; není potvrzením doručení poslední zprávy ani zkouškou telefonu příjemce.

Sekundární kanál a vnější deadman ping mají samostatnou informaci, zda jejich konfiguraci vidí tento kontejner. Přítomná konfigurace není důkaz úspěšného doručení. Tato provozní upozornění správce nejsou serverovou push službou zdravotních alarmů pacientovi. Podmínky změny stavu, připomínky a obnovení patří do samostatného provozního popisu hlídače.

## Doklady o zálohách a údržbě

Dohled čte JSON potvrzenky, které mají vznikat po dokončení práce. Neprochází zde přímo obsah všech archivů a nespouští obnovu. Rozlišujte poslední úspěch, stáří dokladu a případné novější zapsané selhání.

| Panel | Výchozí hranice stáří | Co sleduje |
|---|---:|---|
| Hlavní záloha | 36 h | Doklad o aplikační záloze, velikosti databázového dumpu a uploadů. |
| Kopie záloh na NAS (jen s `DASHBOARD_NAS_COPY_CARD=true`) | 52 h | Doklad serverem odeslané druhé kopie, velikosti, stáří zdrojové zálohy, cíl, typ připojení a počty kopírovaných/přeskočených souborů. Bez přepínače (výchozí `false`) ukáže dohled místo ní obecnou kartu **Denní záloha** jen s řádkem hlavní zálohy; podle komentáře zdroje se logika záloh, potvrzenek a poplachů nemění, jen zobrazení. Nasazovací `redeploy.sh` majitelovy instalace přepínač zapíná. |
| Záloha celého serveru | 52 h | Šifrování, způsob ověření archivu, velikosti konfigurace a volumes, počet volumes, varování tar, retenci a případnou kopii Home Assistantu. |
| TLS certifikát | 48 h pro doklad | Zbývající dny, konec platnosti, vydavatele a výsledek kontroly řetězce. Varovný práh je méně než 21 dní. |
| Úklid dat | 180 h | Čas posledního doloženého úklidu a novější zaznamenané neúspěchy. |
| Celá backendová sada | 26 h | Čas, commit, režim běhu, výsledek, počty testů, délku a pojmenované neúspěchy. |

Čas přes hodinu v budoucnosti je neplatný podklad; chybějící, nečitelný nebo neparsovatelný soubor je neznámý stav. Zelená zálohová potvrzenka sama neprokazuje obnovitelnost. Obecný čteč navíc při kontrole kladných velikostí odmítá přítomnou nulu, ale některé chybějící velikosti propustí; proto nesmí být používán jako úplný validátor zálohového formátu.

**Kopie na NAS.** Aktuální větev používá odesílání ze serveru (`push`). Nula nově kopírovaných souborů může být v pořádku, pokud byly existující kopie ověřeny a přeskočeny. Prosté zestárnutí potvrzenky bez nového doloženého selhání se u této karty převádí na **unknown**, protože práce mohla proběhnout bez aktualizace potvrzenky. Samostatný deník chyb může doložit selhání i po posledním čerstvém úspěchu. Při rozporu čtěte provozní log a ověřte předání souboru do kontejneru; samotný redeploy není univerzální náprava.

**Celý server.** Archiv konfigurace a volumes nenahrazuje databázový dump GlucoBite. Čerstvý popisek tvrdí rozšifrování a rozbalení i při režimu verified=quick. Proto přečtěte skutečný režim: quick kontroluje jen začátek archivu, full celý dešifrovaný stream a seznam taru. Čteč verified nepoužívá jako podmínku zelené. Ani full není zkouška kompletní obnovy stroje. Potřebné klíče musí být dostupné i při ztrátě původního serveru. Konkrétní seznam výluk je viditelný v kartě a musí být zohledněn v plánu obnovy.

**Certifikát.** Čteč očekává řetězec vydavatele obsahující Let's Encrypt a explicitní úspěch ověření. Je to pravidlo této instalace, nikoliv obecné tvrzení, že jiné veřejné autority nefungují. Při staré kontrole odečítá celé dny od původně hlášené zbývající platnosti. Počet dní však odvozuje z hodin už zaokrouhlených na dvě desetinná místa, takže těsně před celým dnem může odečíst o den více. Výsledek se výslovně označí jako dopočet; pokud klesne pod 21 dní, může vyvolat chybový stav i ze starého dokladu. Neověřuje tím, zda mezitím proběhla nová obnova certifikátu.

**Jméno serveru u certifikátu.** Záhlaví nápovědy použije host z potvrzenky, potom volitelný host konfigurace a nakonec výslovné „adresa nenastavena“. Důvodová věta má vlastní znakový filtr hostu a může sáhnout po jiném fallbacku. Jméno tak samo nepotvrzuje platnost ani aktuálnost certifikátu; rozhodný je samostatný měřený doklad a jeho čas. [Přesné pořadí a konfigurace](../instalace/konfigurace-dohledu.md#cfg-dash-39559aaa6b04) vysvětlují rozdíl obou výpisů.

**Úklid.** Chybějící potvrzenka neznamená, že úklid určitě neproběhl; zápis dokladu má vlastní chybovou cestu. Přítomné novější selhání musí být posouzeno odděleně. Čerstvá potvrzenka naopak neprokazuje dokončení každého dočištění: Python některé chyby auditu a zbytků po výmazu zachytí, aniž proces skončí nenulou. Podrobný [provozní postup](../provoz/uklid-dat.md) propojuje doklady s jednotlivými úlohami. Retenční činnost se na této stránce nedá spustit ani vrátit.

**Testy.** Pro zelenou je nutný čerstvý doklad s režimem `plna`, explicitním `zelena = true` a nejméně 100 prošlými testy. Červený plný běh je chyba, chybějící či příliš malý počet a starý výsledek jsou neznámé. Novější zapsané selhání může přebít poslední čerstvý úspěch. Panel zobrazí nejvýše prvních 25 názvů neúspěšných testů a počet dalších. Commit porovnejte s nasazeným kódem: samotný tento čteč shodu automaticky neověřuje. Počet 100 je minimální kontrola věrohodnosti dokladu, nikoliv důkaz pokrytí všech funkcí.

## Verze a historie

V oddílu **Verze součástí** nejprve přečtěte oznámenou verzi backendu a vlastní číslo dohledu. Verdikt je lookup v ruční matici, nikoli nové ověření služby. Konstanta očekávaného backendu (v nasazeném dohledu 1.18.11 je to 1.56.11) neblokuje starší backend; chybějící číslo samo neříká, proč nedorazilo. Verze migrace není číslem vydání. Nejnovější APK z konstanty dohledu a údaj backendu používaný na Pacientech se mohou lišit: dohled 1.18.6 měl APK 1.49.1, backend 1.56.6 oznamoval 1.49.0. V nasazeném dohledu 1.18.11 i v kódovém defaultu nasazeného backendu 1.56.11 (oba ze Sestavy 1.0.0, od 8. 12. 2026) je to 1.52.0, tedy APK 1.52.0+72, které je u majitele od 7. 12. 2026; matice dohledu ho zná. Stejnou hodnotu měly dohled 1.18.10 a backend 1.56.10 (7.–8. 12. 2026). Předtím v dohledu 1.18.9 a backendu 1.56.9 (3.–7. 12. 2026) to bylo 1.51.0, tedy APK 1.51.0+71. Dřívější APK 1.50.0+70 matice dohledu 1.18.6 neznala, takže kompatibilita u něj byla na Pacientech „nevíme“; dohled 1.18.7 a novější ho znají. Při rozporu pokračujte na Pacienti a do [evidence vydání](../zmeny/vydani.md); návrat ze stránky žádnou komponentu nemění.

Pod verzí backendu je řádek **Nová verze serveru**. Server nejvýš jednou za 24 h přečte veřejný seznam vydání na GitHubu (proměnná `UPDATE_CHECK_ENABLED`). Možné stavy: vyšla verze X s odkazem na poznámky k vydání, běží nejnovější vydání, nejde porovnat, nelze ověřit (repozitář neexistuje nebo GitHub neodpověděl), ještě nezkontrolováno, vypnuto, neplatné `UPDATE_CHECK_REPO` a starší backend bez kontroly. Řádek nebarví stav platformy a „nelze ověřit“ není porucha. Řádek přibyl 11. 11. 2026 (`ca77f873d`) a má ho i nasazený dohled 1.18.11. Nasazený backend 1.56.11 ze Sestavy 1.0.0 (8. 12. 2026) má `RELEASE_TAG = "sestava-1.0.0"` a porovná ho s tagem posledního vydání na GitHubu. V backendu 1.56.10 a starším byl `RELEASE_TAG` prázdný, takže se řádek „vyšla verze X“ pro vydání ve tvaru vlaku neprojevil. [Výklad kontroly](../technika/verze-mobilu.md#nova-verze-serveru).

Systémová karta widgetu je obecnou informací. Přestože starší nápověda tvrdí, že server verzi widgetu nezná, per-pacientská cesta již čte hlášení z zařízení. Pro konkrétní hodinky proto pokračujte na Pacienti.

**Historie ingestů** má výběr 7/30/90 dní a ukazuje denní počty podle zdroje. CGM a Garmin se seskupují podle měření, denní zdroje podle vložení. Dotaz používá databázové denní členění; zobrazení předpokládá odpovídající UTC konfiguraci. Den bez řádku se nevydává za naměřenou nulu. U chyby jednoho zdroje se jeho historie nekreslí jako funkční. Graf objemu nepřepočítává počet různých osob ani neodstraňuje sám všechny souběžné zdroje.

**Kontrola:** kompletní šablona `system.html`; `get_system`, `_ingest_freshness`, `get_ingest_health`, `get_history_ingest`; `policy.py`, `backup_status.py`, `test_gate_status.py`, `versions.py` a stavové funkce dohledu. Čteče provozních dokladů znovu ověřeny 16. 10. 2026 ve 140 syntetických kontrolách, Garmin pomocné metriky v samostatných 82 kontrolách. Skutečné zálohy, soukromé stavové soubory a certifikát produkce nebyly čteny ani měněny.

Konkrétní [pravidla serverového sběru](../technika/sber-planovane-ulohy.md) rozlišují čerstvý tick od nových měření. Pozorovatel Libre je založen na statusu odpovědi, Oura na posunu času měření nebo kompatibilním počtu zápisů a Garmin na databázovém stáří vůči párování. Tyto tři ukazatele mají různá okna a odlišné chování po restartu.

Význam vlastní verze dohledu, očekávaného backendu a neznámého čísla rozebírá [verzová kapitola](../technika/dohled-verze.md). Hodnota v matici nenahrazuje doklad nasazení a chybějící pole samo neurčuje příčinu.

[Společná pravidla dohledu](../technika/dohled-pravidla.md) podrobně vysvětlují rozdíl mezi souhrnnou větou a skutečným odesláním, rozpis Garminu a podíl hit/(hit+miss). Samotná přítomnost rozpisu není důkaz kompletního měření a unknown výsledky se do jmenovatele podílu nezapočítávají.

Podmínky skutečných zpráv, opakování a zotavení doplňuje [katalog upozornění](upozorneni.md). [Provozní návod hlídače](../provoz/hlidac-dohledu.md) rozlišuje stav armed, poslední dokončený cyklus a doložené doručení.

U neúplné odpovědi může infrastrukturní karta vypsat **unknown**, ale odznak převzít jako **V pořádku** z celé odpovědi. Neznámý text proto nepovažujte za ověřenou komponentu jen podle barvy. Dále **Zatím žádná historie ingestů** může znamenat také zastaralou odpověď s existujícími body. [Technický průchod](../technika/dohled-system-stranka.md), doložený 126 syntetickými Jinja kontrolami, vysvětluje tyto hranice i rozdíl potvrzenky zálohy od zkoušky obnovy.

U Garminu může být čas posledního přítoku čerstvý a stav přesto zastaralý: čas patří nejnovější známé metrice, stav nejhorší známé metrice. U Oury a Health Connectu používá tento platformní panel čas vložení denního řádku. Přesné rozdíly vysvětluje [původ systémových podkladů](../technika/dohled-server-system.md).

Graf přítoku rekonstruuje denní počty a poslední čas. Nejde o záznam nepřetržité dostupnosti ani historii všech současných semaforů: Garmin graf používá realtime tabulku, zatímco aktuální stav vyhodnocuje jednotlivé metriky. [Výklad historických bodů](../technika/dohled-server-historie.md) rozlišuje prázdný den, nedostupnou řadu a časový podklad.

[Výklad čerstvosti připojených účtů](../technika/dohled-server-ingest-chyby.md) dokládá rozdíly jmenovatelů a případ, kdy známý nepoužívaný zdroj ponechá hlavní obálku ok vedle neznámých zdrojů. Hlavní stav nenahrazuje čtení jednotlivých řádků.

Odmítací čítač drží součty od startu procesu: dobrá další dávka sama nezruší dřívější rejecting. Informativní deduplikace aktivit se do ztrát nezapočítává. [Výklad Garmin metrik a čítače](../technika/garmin-dohledove-metriky.md) dokládá hranice i příklad, kdy poslední kroky nezakryjí starý tep.

[Přesná pravidla provozních dokladů](../technika/dohled-provozni-potvrzenky.md) vysvětlují i rozdíl deníku nad čerstvou a starou potvrzenkou, typové meze a to, že zelená testová karta neprovádí nezávislý součet výsledků.
