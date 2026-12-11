# Moje data a účet: mobilní průchod

[Technická příručka](README.md) · [Uživatelský návod](../uzivatel/ucet-a-data.md) · [Klient](../reference/mobile/moje-data-klient.md) · [Celá obrazovka](../reference/mobile/moje-data-obrazovka.md) · [Úklid účtu](uklid-uctu.md)

MyDataPage na routě `/my-data` je dostupná přes **Menu → Nastavení → Moje data a účet**. Nabízí dva formáty osobního exportu, vratnou deaktivaci a nevratný výmaz. Nejde o katalogový import/export ani o vznik reportového odkazu. Všechny tři operace používají aktuální autentizaci sdíleného Dio; stránka nedostává `user_id` jako volný parametr.

Současný zdroj stránky má všech 60 zachovaných definic a nový pomocný předkrok odvolání dalších 21. Jejich individuální významy byly znovu posouzeny staticky; 11 definic účtového klienta zůstává samostatnou převzatou referencí. Starší izolované RAM kontroly zůstávají historickým důkazem původních SHA a nebyly přehrány pro nový předkrok. Žádný skutečný účet nebyl deaktivován nebo smazán. [Přesná současná návaznost](odvolani-pred-vymazem.md) · [Vydání](../zmeny/vydani.md).

## Export od klepnutí po soubor

1. ZIP nebo JSON předá `_export(format)`. Synchronně nastavený `_exporting` odmítne druhý export a v build znepřístupní oba exportní řádky.
2. Stránka otevře dialog **Sestavuji export na serveru…**. `barrierDismissible=false` a `PopScope(canPop:false)` blokují běžné zavření; vlastní tlačítko Storno zde není.
3. Klient provede `GET /api/v1/data/export?format=zip|json`. Přepisuje receive/send timeout na 5 minut, connect timeout ponechává společné vrstvě. Formát lokálně nevaliduje. Serverový export vzniká před odesláním odpovědi; během sestavování mohou chybět přenesené bajty i celková velikost.
4. Callback ukazuje přijaté bajty dělené 1024², na jednu desetinu, v textu označené MB. Total>0 přidá celkovou velikost, ostatní hodnoty ukážou jen přijaté množství. Text mění ValueNotifier; nemusí se překreslovat celá stránka.
5. `ResponseType.bytes` shromáždí celý soubor v paměti telefonu. Null tělo se změní na prázdný soubor; klient neověří MIME, strukturu ZIP ani neprázdnost. Proudové odesílání serveru proto neznamená omezenou paměť mobilu na jeden blok.
6. Stránka zkusí uklidit staré exporty s hodinovou lhůtou, vytvoří `<temp>/exports` a zapíše bajty s `flush:true`. Úklid se řídí [samostatnými pravidly souborů](uklid-uctu.md), nikoli všeobecným smazáním dočasné složky.
7. Teprve po zápisu kontroluje `mounted`, zavře průběhový dialog a otevře `Share.shareXFiles`. Po návratu zobrazí **Export hotový** a velikost. Nevyhodnocuje, zda uživatel v systémovém sdílení skutečně vybral trvalý cíl.

Dočasný soubor po běžném úspěchu zůstává ve složce exportů do následného úklidu. Kopie vytvořená uživatelem mimo tuto složku nemá stejný životní cyklus. Export nenabízí automatickou obnovu celého účtu a nemá zde párovou funkci import-all.

### Název souboru a velikost

Klient hledá v Content-Disposition malé `filename=`, vezme část do uvozovky/středníku, trimuje a nahradí znaky mimo ASCII písmena/čísla/podtržítko, tečku a pomlčku podtržítkem. `filename*=` a velké `FILENAME` nerozpozná. Bez použitelného výsledku složí `glucobite_data_<místní datum>.<format>` z hodin telefonu; nejde o datum obsažených dat.

Druhá ochrana na stránce vezme poslední segment po `/` či `\`. Prázdný název, `.` a `..` nahradí `glucobite-export`. Příklad `../../doklad.zip` tak nelze použít k vytvoření nadřazené cesty tímto průchodem. Ochrana jména není kontrolou obsahu exportu.

Velikost menší než 1024 se píše v B, menší než 1024² v celých kB, jinak v MB s jednou desetinou. Dělitele jsou binární, textové jednotky takto zvolil kód. Například 1 048 575 bajtů vyjde jako 1024 kB; jde o zaokrouhlení textu, ne změnu obsahu souboru.

### Chyby exportu a zánik stránky

Před dokončením zápisu catch zavře progress a vypíše chybu; finally při `mounted` povolí další export. Jestli selže až systémové sdílení, progress už byl jednou zavřen a catch provede druhý `Navigator.pop`. Izolovaný průchod potvrzuje dva požadavky na pop; konkrétní obrazovka, kterou druhý pop na telefonu zavře, závisí na navigačním stromu a nebyla vykonána. Již stažený soubor touto chybou nezmizí.

Metoda nemá vlastní zrušení přenosu ani kontrolu generace účtu. Při zániku stránky kontroluje `mounted` až po zápisu. Ověřená mezera existuje i **po přijaté HTTP odpovědi**, během čekání na místní úklid: dřívější úklid při změně kontextu může skončit a pokračující export potom znovu vytvoří soubor. To není tvrzení, že síťový interceptor propustí každou starou odpověď; místní mezera vzniká až za ním. Při nepřipojeném widgetu se soubor nesdílí, ale již provedený zápis se nevrací.

## Deaktivace: server a telefon jsou dva kroky

Dialog připomíná zachování dat, zastavení přihlašování/synchronizace a serverových upozornění. **Zrušit** vrací false, zavření bez hodnoty také neprojde podmínkou true. **Deaktivovat** odešle `POST /api/v1/account/deactivate`, bez těla. Klient nevyhodnocuje response status pole; spoléhá na úspěšnou HTTP odpověď.

Serverová služba nastavuje neaktivní účet, odvolává refresh relace a zapisuje audit. Mobil po odpovědi kontroluje `mounted`, v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) zavolá běžné `AuthRepository.logout`, znovu zkontroluje `mounted` a přejde na `/login`. Dřívější APK volala `forceLogout`, po kterém přihlašovací obrazovka hlásila ztracené přihlášení; server tokeny už zrušil, takže podle komentáře v kódu odhlašovací volání selže a `logout` uklidí jen místně. Data na serveru nevrací zpět při selhání telefonu. Reaktivace je samostatná správní cesta (skript správce `deploy/spravce/ucet_znovu_aktivovat.py`); na této obrazovce není tlačítko reaktivovat.

Pokud selže až místní odhlášení, stejný catch vypíše **Deaktivace se nepodařila** jako při chybě POST. Tato věta sama nedokládá, že server zůstal aktivní. Jestli widget po POST zanikl, místní odhlášení se touto metodou vůbec neprovede. Metoda nemá busy guard; dva přímo vyvolané a potvrzené průchody mohou odeslat dva POST. Běžné překrytí UI dialogem nebylo nahrazeno tvrzením o reálném dvojklepnutí.

## Nevratný výmaz: přesné potvrzení

Před tímto vlastním varováním MyData při registrovaném DonationApiClient volá nabídku odvolání darování. Chyba dovolí postup k dalším potvrzením, false nebo !mounted skončí. Nabídka sama není účetní DELETE; její revoke/send/share může proběhnout před pozdějším zrušením výmazu. [Celý předkrok a jeho meze](odvolani-pred-vymazem.md).

Mezi odvoláním darování a hlavním varováním současná stránka zachytí názvy existujících Syai záchran a zavolá nabídku exportu karantény z jiného serveru a těchto záchran. Nejde o souhrn všech čekajících záznamů aktuálního účtu. Export karantény ji neuvolní; při chybě čtení tato nabídka dovolí pokračovat bez zvláštního neznámého stavu. [Aktuální celý tok smazání](smazani-uctu-dolozeny-stav.md) vymezuje také pozdější lokální purge a zachované položky.

Vlastní dialog **Co se smazáním nenávratně ztratí** popisuje alarmy, historii, podklady pro lékaře a naučené dávkování, doporučuje nejprve export a připomíná deaktivaci. Teprve **Rozumím, pokračovat** vede k dialogu **Poslední krok**.

Kontrolní slovo je ve všech jazycích `SMAZAT`. Není přeložitelný ARB text; překlad do věty vkládá placeholder. Přestože pokyn žádá velká písmena, getter ve skutečnosti vstup trimuje a převede na uppercase, takže přijme i ` smazat `. Pole omezuje délku na 20 znaků a vypíná opravy/návrhy klávesnice. Heslo musí být pouze neprázdné; místní kontrola přijme i mezery. Správnost ověřuje až server. Ikona oka mění viditelnost, nikoli hodnotu.

**Zrušit** vrací null a nic neodešle. Povolené **Nevratně smazat** vrací přesné heslo rodiči. Ten po kontrole neprázdnosti/mounted otevře průběh a odešle `DELETE /api/v1/account` s `confirm:true` a heslem. Textové slovo serveru neposílá. Router nejprve kontroluje confirm a potom heslo; smazání nevynucuje pouhá znalost slova v UI. [Exportovaný serverový kontrakt](../api/operace/data_subject.md) a [bezpečnostní souvislosti](bezpecnost.md) jsou samostatné vrstvy.

### Co telefon považuje za úspěch

Klient z odpovědi čte jen `total_rows` a `files_deleted`. Čísla převede na int, null na nulu; textové číslo vyhodí chybu a záporné číslo neodmítne. Pole `status`, detailní rozpis a `files_cleanup_pending` ignoruje. I prázdné/null tělo tedy může skončit úspěšnou zprávou s nulami, zatímco platná odpověď s čekajícím souborovým úklidem se od úplného úklidu neodliší.

Po vytvoření výsledku stránka zkusí `purgeLocalAccountData`. Chybu této fáze výslovně pohltí, aby nezpochybňovala již potvrzený serverový výmaz. Dále spustí `smazExporty()` bez čekání. Potom při `mounted` zavře progress, získá messenger, přejde na přihlášení a na osm sekund vypíše počty. Tato zpráva není potvrzením dokončení asynchronního místního souborového úklidu ani všech jednotlivých kroků purge.

Zanikne-li widget po odeslání, purge a úklid exportů se přesto zkusí; přeskočí se až navigace a zpráva. Tím se chování liší od deaktivace. Metoda nemá vlastní zámek ani ochranu generace účtu. Ověřen je souběh dvou přímých vyvolání s kladnými výsledky dialogů, nikoli průchod skutečnými gesty na telefonu.

### Jak číst chybu výmazu

| Chyba přijatá metodou | Zobrazená interpretace | Mez této interpretace |
|---|---|---|
| HTTP 401 | Špatné heslo, účet nebyl smazán. | Metoda nerozlišuje neplatnou relaci od odmítnutého hesla; společný interceptor může relaci řešit dříve. |
| HTTP 429 | Příliš mnoho pokusů, počkat minutu. | Obrazovka sama neřídí serverový limit. |
| HTTP 400 | Chybí potvrzení, účet nebyl smazán. | Mobil běžně posílá confirm=true; jiná příčina 400 se zde zvlášť nerozlišuje. |
| Jiná výjimka | Smazání se nepodařilo, účet zůstal beze změny. | Ztracená odpověď, chyba parsování nebo navigace po serverové odpovědi tuto záruku neposkytují. |

`_friendlyError` preferuje serverové `detail.toString()`, pak Dio message, pak obecnou chybu spojení. U jiných výjimek používá `toString()`. Neprovádí následné ověření existence účtu. Kontrola s vadným typem počtu v úspěšné odpovědi prokázala přeskočené purge a hlášku o nezměněném účtu; skutečný stav serveru v tomto syntetickém scénáři nelze odvodit z textu UI.

## Pasivní údaj o karanténě

`_KarantenaRadek` volá velikost místní databázové karantény přes FutureBuilder s initialData=0. Null nebo nekladná velikost nic nevykreslí; kladná přidá text o neotevřených datech a lhůtě 30 dní od odložení. Není zde tlačítko obnovit/smazat, seznam souborů ani rozhodování o klíči. Nový build znovu vytvoří Future. Velikost může být dílčí a nula může znamenat také nezjištěný obsah. Samotný UI text nepopisuje všechny podmínky: retenční služba zohledňuje také nejnovější mtime, výslovný výmaz věkový filtr přeskočí a příprava nové DB při už třech hlavních archivech může current nečitelný soubor odstranit. [Celý tok klíče, DB a karantény](mistni-db-klic-a-obnova.md) a [jednotlivé definice karantény](../reference/mobile/databazova-karantena.md) oddělují tyto větve od pravidel pasivního zobrazení.

## Platnost a ověření

Současné dva celé zdroje a jejich volající jsou posouzené staticky, včetně 81 definic, 15 deklarací a 28 anonymních rolí jako překryvu. Nové parsování syntaxe neprovedlo aplikaci ani testy. Žádný skutečný export, výmaz, účet, DB, systémové sdílení ani telefon nebyly použity. Datované důkazy vydání určují svoji vlastní platnost a nenahrazují tento uživatelský průchod.

Historické izolované výstupy původního SHA, včetně 77 konečných kontrol s výslovnými RAM náhradami, zůstávají v pracovních podkladech. Nejsou připsány novému F9 předkroku jako nový běh. [Rozsah současného ověření](odvolani-pred-vymazem.md#meze-souběhu-a-ověření).

[Úplný serverový výklad](vlastni-data.md) doplňuje registry tabulek, skutečnou hranici commitu a souborové dočištění; [API příručka](../api/vlastni-data.md) vysvětluje tři operace.
