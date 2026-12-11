# Účet, vlastní data a změna telefonu

[Uživatelská příručka](README.md) · [První spuštění](prvni-spusteni.md) · [Zabezpečení a soukromí](../technika/bezpecnost.md)

Účet identifikuje vlastníka dat na serveru. Telefon navíc uchovává místní databázi, nastavení, přístupové údaje a dočasné soubory. Odhlášení, přepnutí účtu, deaktivace a smazání jsou různé operace s různým dopadem.

## Upravit identitu a heslo

Obrazovka **Účet a identita** obsahuje jméno, příjmení, adresu a přihlašovací údaje. Identitu ukládá tlačítko **Uložit účet**; úspěch potvrzuje zpráva **Účet uložen**. E-mail zde není automaticky přepsatelný jen proto, že se zobrazuje.

Pokud se dříve vyplněná identita neočekávaně ukáže prázdná, zatím ji neukládejte. Může jít o chybu načtení; vraťte se a otevřete stránku znovu po ověření připojení. Uložení prázdných polí je požadavek na jejich vyčištění. E-mail je pouze pro čtení; **Nedostupné** znamená, že ho stránka nemá načtený.

Pro **Změna hesla** zadejte současné heslo, nové heslo a jeho opakování. Nové musí být odlišné a projít serverovou politikou. **Zrušit** dialog opustí bez požadavku na změnu. Při chybě nerozlišujte platnost hesla podle toho, že dialog zmizel; rozhoduje potvrzení serveru. Zapomenuté heslo má [samostatný postup](prvni-spusteni.md).

Po potvrzené změně hesla může být později potřeba nové přihlášení, protože server odvolává obnovovací relace. Údaje uložené pro přihlášení s ověřením zařízení se tímto dialogem neaktualizují. Pokud takový pokus neprojde, přihlaste se formulářem novým heslem. Přepínač viditelnosti v dialogu mění zobrazení všech tří polí současně.

Načítání, potvrzení a omezení chybových zpráv podrobně vysvětluje [technický průchod identity a hesla](../technika/ucet-identita-heslo.md).

<a id="poslat-overeni-znovu"></a>
## Znovu získat ověřovací e-mail

1. Přihlaste se do svého účtu. Otevřete **Menu** a klepněte na kartu svého jména nahoře; otevře se **Účet a identita**.
2. Pokud server výslovně vrátil neověřenou adresu, pod e-mailem uvidíte **E-mail zatím není ověřený** a **Poslat ověřovací e-mail znovu**. Chybějící položka sama ověření nepotvrzuje: starší server nebo neúspěšné načtení nemusí stav znát.
3. Stiskněte tlačítko jednou a počkejte. Během požadavku je deaktivované a ukazuje průběh. Běžné používání není podmíněné ověřením adresy.
4. Po zelené větě zkontrolujte schránku i spam. Server potvrdil naplánování úlohy, nikoli doručení. Vytvořený odkaz platí sedm dní a jeho otevření vás automaticky nepřihlásí. Otevřete odkaz ze zprávy a na zobrazené stránce stiskněte **Potvrdit / Confirm**. Samotné otevření odkazu ještě neověří dosud neověřený účet. Pokud jste účet nezakládali, stránku zavřete.
5. Při větě **E-mail je už ověřený** výzva zmizí a objeví se potvrzení. Po dokončeném potvrzení tlačítkem v prohlížeči může být potřeba stránku Účet znovu otevřít a načíst stav.

Při limitu vyčkejte podle hlášky. Limit je sdílený s žádostí o reset hesla a dalšími těmito žádostmi ze stejné adresy připojení. Chybějící poštu nebo veřejnou adresu řeší provozovatel serveru. Starší server nemusí funkci umět. Při vypršeném přihlášení se přihlaste znovu. Při neznámém výsledku či výpadku spojení zkontrolujte také schránku: chybějící odpověď sama nevylučuje, že server žádost přijal. Neopakujte ji rychle za sebou. Opuštění stránky ji samo nezruší.

Panel se týká pouze adresy vašeho přihlášeného účtu; jiný e-mail, pozvánku ani heslo sem nezadáváte. [Technický tok](../technika/overeni-emailu-a-vymaz-pozvanek.md#poslat-overeni-znovu) vysvětluje rozdíl naplánování, SMTP a doručení. Postup je zatím ověřen proti zdrojům, skutečný průchod na telefonu ani doručení pošty zde neproběhly.

## Stáhnout kopii dat

1. Otevřete **Menu → Nastavení → Moje data a účet**.
2. Vyberte **Stáhnout všechna moje data (ZIP)**, chcete-li zahrnout i dostupné fotografie a nahrané dokumenty, nebo **Stáhnout jako JSON (bez fotek)** pro textové zpracování.
3. Nechte aplikaci otevřenou. Nejprve server sestavuje soubor, potom telefon zobrazuje průběh stahování. Dlouhá historie může vyžadovat delší čas.
4. V systémové nabídce sdílení soubor uložte na vlastní trvalé místo. Zpráva **Export hotový** neznamená, že dočasný soubor v telefonu je záloha na neurčito.
5. Ověřte, že soubor skutečně existuje a lze ho otevřít. ZIP obsahuje manifest, účet, tabulky a soubory; JSON binární přílohy neobsahuje.
6. Zkontrolujte manifest: v ZIPu soubor **manifest.json**, v JSONu položku **manifest**. Pokud je **files_complete: false**, některé přílohy či složky se nepodařilo přečíst nebo ověřit. Seznam je v **files_unverifiable**. Ponechte si dostupnou kopii, ale před spoléháním na její úplnost řešte chybu s provozovatelem a export poté zopakujte.

Export používá serverový registr vlastněných tabulek a skrývá tajné sloupce, například hash hesla a tokeny. Exportovaný zdravotní obsah je přesto citlivý. Výběr příjemce ve sdílení je rozhodnutí uživatele. Export není instalační záloha serveru ani automatický import na novou instanci.

Aplikace samostatně neupozorní na neúplné přílohy uvedené v manifestu. **Export hotový** proto nepotvrzuje úplnost. U JSONu ani files_complete: true neznamená přiložené či čitelné fotografie; tento formát obsahuje jen jejich metadata.

Po zavření systémové nabídky může zaznít **Export hotový**, i když jste nevybrali trvalé místo. Rozhoduje kontrola skutečně uložené kopie. Pokud selže až sdílení, může být stažení již dokončené; hláška o chybě sama neurčuje, která fáze selhala.

Mobil uklízí staré dočasné exporty v určené složce s hodinovou lhůtou a při změně účtu. Kopie uložená nebo odeslaná mimo tuto složku zůstává na zvoleném místě; pozdější odhlášení ji neodvolá.

## Odhlásit se a přepnout účet

Odhlášení použijte přes **Odhlásit se** a potvrzovací dialog. Přeruší přihlášené datové cesty a monitorování; před odhlášením počítejte s tím, že doplňková upozornění GlucoBite nemusejí pokračovat. Při návratu ke stejnému účtu aplikace může využít jeho místní historii.

V **Nastavení → Odhlásit se** se zobrazí **Opravdu se odhlásit?**. Přečtěte zvýrazněný dopad na upozorňování. **Zrušit** ponechá účet přihlášený; teprve další **Odhlásit se** spustí odhlášení. Po jeho dokončení se otevře přihlášení. Zavření dialogu bez kladného potvrzení odhlášení nespouští.

Při dobrovolném odhlášení zůstává místní zdravotní databáze pro návrat ke stejnému účtu, ale uklízí se místní katalogové fotografie. Již nahrané lze později získat ze serveru; fotografie pořízená offline, která se ještě nenahrála, se může ztratit spolu s její čekající frontou. Před odhlášením proto zkontrolujte synchronizaci. Uchování zdravotních záznamů není příslib uchování všech příloh.

Dialog také připomíná, že další přihlášení potřebuje internet a uložené připojení Libre/Dexcom se při běžném odhlášení nemaže stejnou cestou jako při změně účtu. Obnovení monitorování po přihlášení zkontrolujte přímo podle stavu a nových měření; samotné zavření přihlašovacího formuláře není potvrzením celé cesty.

**Nejdřív odeslat:** pokud dialog zjistí čekající záznamy, ukáže jejich soupis. Má-li k dispozici také synchronizační službu, nabídne **Nejdřív odeslat**. Klepněte na něj a počkejte na zprávu pod soupisem; během čekání se toto tlačítko dočasně vypne. Dialog se tím sám nezavře ani vás neodhlásí. Po úspěšné zprávě se rozhodněte, zda chcete pokračovat přes **Odhlásit se**, nebo zůstat přihlášení přes **Zrušit**.

Zpráva **Odesláno — nic dalšího nečeká ✅** znamená, že při následné místní kontrole nezůstala položka započítaná do tohoto blokujícího součtu. Soupis zahrnuje čekající zdravotní záznamy, operace fronty, fotografie jídel i katalogu a frontu Syai; stejné měření může být zastoupeno i operací fronty. Telemetrie se do tohoto součtu nepočítá. Zpráva nepotvrzuje úplnost všech souborů nebo novou serverovou zálohu. Při hlášení neúspěchu zkontrolujte připojení a server a zkuste odeslání znovu; část dat se už mezitím mohla přenést. Samotný text chyby neprokazuje, že příčinou je síť.

Pokud se počet nepodařilo načíst nebo databáze není dostupná, soupis se nemusí ukázat. Chybějící soupis proto neznamená potvrzenou nulu. Odhlášení není tímto počtem zablokované: **Odhlásit se** i **Zrušit** zůstávají dostupné také během odesílání. Zavření dialogu už zahájený přenos automaticky neruší. Chcete-li nejprve posoudit výsledek, nechte dialog otevřený a vyčkejte. Varování o možném úklidu neodeslaných fotografií při skutečném odhlášení stále platí; podrobnosti jsou v [technickém popisu potvrzení](../technika/nastaveni-obrazovka.md#potvrzení-odhlášení-a-návrat-do-průvodce).

Účet v telefonu určuje server spolu se serverovým ID. Stejné číslo na jiné adrese tedy není tentýž účet. Pokud známé přepnutí blokují neodeslané položky, aplikace při ručním přihlášení nový access token neuloží a nabídne [postup pro čekající data](prihlaseni.md#když-změnu-zastaví-neodeslané-záznamy). Samotné zmizení hlášky ale nepotvrzuje úplnost synchronizace; kontrola má také vymezené kompatibilitní větve. Při povoleném úspěšném přihlášení pod jiným známým účtem/serverem telefon zastaví staré sběrače, odpojí místní přístupové údaje CGM, vyčistí zdravotní databázi a synchronizační kurzory, fotografie, osobní nastavení a některé naplánované připomínky. Nový účet se musí znovu načíst a propojit se svými zdroji. Nastavení zařízení, například barva vzhledu a evidence šifrovacího klíče, má oddělený životní cyklus.

Před přepnutím zkontrolujte čekající synchronizaci. Lokálně neodeslaná změna není automaticky bezpečně uložená na serveru. Dokud se osobní hodnoty nového účtu neobnoví, nelze předpokládat původní prahy, parametry IOB ani připojení senzoru. Informaci o neúplné obnově neignorujte. [Postup obnovy nastavení](obnova-nastaveni.md) rozlišuje skutečně obnovované položky a zbývající volby telefonu.

Úklid je postupný a jednotlivé chyby nemusí zastavit přihlášení. Pokud po změně účtu zůstane cizí nastavení nebo připomínka, nepovažujte přechod za dokončený; zkontrolujte konkrétní hodnoty a použijte diagnostiku. Samotná obecná zpráva v logu není důkaz, že zmizely všechny místní položky. [Přesný rozsah a meze úklidu](../technika/uklid-uctu.md) odlišuje osobní nastavení od zachovaných údajů zařízení.

## Dočasně deaktivovat účet

1. V **Moje data a účet** zvolte **Dočasně deaktivovat účet**.
2. Přečtěte dopad v dialogu. **Zrušit** nic nemění; **Deaktivovat** odešle požadavek.
3. Po úspěchu aplikace odhlásí relaci. Server účet označí jako neaktivní a odvolá obnovovací tokeny; data ponechá.

Při chybě po potvrzení může být deaktivace na serveru dokončená, i když telefon oznámí selhání následného odhlášení. Nevyvozujte z této zprávy, že účet zůstal aktivní.

Deaktivovaný účet se nemůže běžně přihlásit ani synchronizovat. Vratnost znamená možnost znovuzpřístupnění účtu příslušnou správní cestou, nikoli zaručené samoobslužné tlačítko v přihlašovacím formuláři. Obnova hesla sama účet neaktivuje. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) dialog píše „VAŠE DATA ZŮSTANOU — znovu účet zpřístupní správce vašeho serveru.“ a „Pozor: přestanou chodit i upozornění, která počítá server (např. riziko hypoglykémie, noční vzorec).“ Po potvrzení se aplikace běžně odhlásí a přihlašovací obrazovka už neukazuje hlášku, že aplikace ztratila přihlášení. Pokus o přihlášení do deaktivovaného účtu se serverem 1.56.6 (nasazený 25. 11. 2026) i s dnes nasazeným serverem 1.56.11 (8. 12. 2026, Sestava 1.0.0) ukáže **Účet je deaktivovaný (data zůstala). Znovu ho zpřístupní správce vašeho serveru — napište mu.**

## Nevratně smazat účet

Po odvolání darování může následovat samostatná nabídka uložení karantény z jiného serveru a odložených záchran Syai. Není úplným souhrnem neodeslaných záznamů aktuálního účtu. Samostatný [postup smazání a jeho omezení](smazani-uctu-dolozeny-stav.md) vysvětluje pořadí, co export skutečně uchová a které místní položky mohou zůstat po serverovém úspěchu.

1. Potřebnou kopii dat si stáhněte **před** smazáním.
2. Vyberte **Nevratně smazat účet a všechna data**. Aplikace může nejprve nabídnout odvolání dříve darovaných dat: **Odeslat odvolání do schránky**, **Sdílet odvolací soubor**, **Pokračovat bez odvolání** nebo **Zpět**. Schránková akce se ukáže při známé podpoře. Podrobný postup a meze jsou v [samostatném návodu](smazani-uctu-a-darovani.md).
3. Nepřítomnost nabídky neprokazuje, že jste nikdy nic nedarovali; při chybě nebo starší serverové cestě výmazový postup pokračuje. Pokud revokaci potřebujete nejdřív vyřešit, další varování zatím zrušte.
4. Vlastní dialog výmazu popisuje ztrátu historie, reportových podkladů a upozornění. Teprve **Rozumím, pokračovat** otevře poslední potvrzení. Opište **SMAZAT**, stejné slovo i v ostatních jazycích, a zadejte současné heslo. Správnost hesla ověří server.
5. **Nevratně smazat** odešle potvrzený účetní požadavek. Nesprávné heslo, chybějící potvrzení nebo omezení četnosti pokusů vedou k odmítnutí. Zrušení tohoto pozdějšího kroku již provedené odvolání darování automaticky nevrací.

Server maže vlastněné záznamy v transakci a ruší vazby účtu. Auditní stopa s oddělenými identifikátory a evidence zákazu dalšího tréninkového použití mají vlastní retenční účel a nejsou prostě dalším zdravotním záznamem smazaného účtu. Soubory se dokončují po databázovém potvrzení; kontrakt umí vrátit `files_cleanup_pending`, pokud úklid není dokončen. Proto samotnou obecnou úspěšnou větu nevykládejte jako technický důkaz okamžitého fyzického odstranění všech kopií na všech úložištích.

Pokud se při výmazu přeruší spojení nebo nastane jiná obecná chyba, text **Účet zůstal beze změny** není spolehlivým potvrzením serverového stavu. Po obnovení spojení ověřte dostupnost účtu; nejasný výsledek může vyžadovat kontrolu provozovatelem. Současná mobilní zpráva také nezobrazuje samostatný údaj o čekajícím úklidu souborů, který server umí vrátit.

Tato operace neposkytuje tlačítko zpět. Dříve stažené exporty a kopie předané třetí osobě nejsou automaticky odvolány. Zacházení se zálohami a odvoláními při obnově je úkol provozovatele popsaný v [provozní příručce](../provoz/README.md), nikoli vlastnost, kterou lze doložit pouze textem mobilního dialogu.

## Nový telefon a ztracený klíč

Na novém telefonu nainstalujte odpovídající sestavu, přihlaste se ke stejnému serverovému účtu a ověřte obnovenou historii. Znovu projděte oprávnění Androidu a připojení externích služeb. Bezpečné úložiště je vázané na zařízení; běžný přenos telefonu nemá být považován za přenos všech přístupových a šifrovacích klíčů.

SQLCipher databáze potřebuje odpovídající klíč. Při nečitelném souboru může aplikace založit novou databázi a starý soubor odložit; nejde o úspěšné dešifrování nebo automatické vrácení původních záznamů. Při již uložených třech hlavních karanténách může současný nečitelný soubor místo dalšího odložení odstranit. Neodeslané místní záznamy se nemusí ze serveru obnovit. Samostatný retenční úklid obvykle vyžaduje alespoň 30 dní od odložení i poslední změny; výslovný místní výmaz účtu tento věkový filtr nepoužívá. V Moje data se ukazuje pouze dostupná kladná velikost, bez tlačítka pro vlastní obnovu nebo výmaz karantény. Skrytý údaj není důkazem nepřítomnosti souborů. Aktuálnost historie a parametrů ověřte dříve, než se spolehnete na odvozené hodnoty. [Přesný technický tok a meze obnovy](../technika/mistni-db-klic-a-obnova.md).

**Implementace:** `AuthRepositoryImpl`, `AccountScope`, `AccountSwitchCleanup`, `MyDataPage`, `DataSubjectApiClient`, `DataSubjectService` a registr `OWNED_TABLES`. **Kontrola:** úplný rozbor klienta a obrazovky, 77 izolovaných kontrol původního kódu s výslovnými náhradami okolí; export, deaktivace, výmaz ani změna účtu nebyly provedeny se skutečnými daty. [Technický průchod a meze](../technika/moje-data-mobil.md). Média: `MEDIA-ACCOUNT`.

Podrobný [rozsah serverového exportu a výmazu](../technika/vlastni-data.md) rozlišuje účtové záznamy, audit, soubory a dočištění. Identifikace verze v manifestu exportu není spolehlivou identifikací vydání aplikace.

## Darování dat a smazání účtu

Vlastní export nově zahrnuje historii změn parametrů a vybraná metadata darování; tajemství darovací identity zůstává mimo něj. Při smazání účtu se server snaží odstranit i místní darovací soubory. Úspěšná odpověď tuto část úklidu samostatně nepotvrzuje. Soubor, který jste již předali jinému člověku, se smazáním účtu z jeho úložiště automaticky neodstraní. [Přesný rozsah výmazu](../technika/vlastni-data.md#darovací-soubory-při-výmazu-účtu). Současný mobil před výmazem může nabídnout samostatné odvolání. Přijetí zprávy do schránky, dokončení systémového sdílení a skutečné odstranění ve výzkumu jsou různé výsledky. Před ztrátou účtu a kódu si potřebné předání vyřešte podle [podrobného postupu](smazani-uctu-a-darovani.md).
