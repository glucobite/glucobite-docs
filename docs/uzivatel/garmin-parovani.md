# Připojit hodinky Garmin

[Zdraví a zdroje](zdravi-a-zdroje.md) · [Health Connect](health-connect.md) · [Widget v hodinkách](garmin-widget.md) · [Telefonní párování podrobně](../technika/garmin-parovani-mobil.md)

Tento postup propojí widget GlucoBite s vaším účtem. Nejde o přihlášení ke Garmin Connectu a není to udělení oprávnění Health Connectu. Widget musí být předem nahraný do podporovaného modelu hodinek. Doložená distribuční cesta používá ruční nahrání z počítače; veřejná dostupnost v obchodě Connect IQ není v dokumentovaném vydání doložená. [Příprava a ruční nahrání widgetu](../instalace/garmin-widget.md) mají samostatný postup; telefonní APK je neprovádí.

## Než začnete

Potřebujete svůj přihlášený účet GlucoBite v telefonu, připojení k serveru a podporované hodinky s již nahraným widgetem. Samotná telefonní stránka widget neinstaluje. Zkontrolujte v telefonu správný účet; párování dokončujte v jednom účtu. Pokud účet během postupu změníte, začněte znovu s novým kódem z vlastních hodinek.

Na stránce **Připojit hodinky** jsou tři části: **Jak hodinky připojit**, **Kód z hodinek** a **Spárovaná zařízení**. Tato stránka kód přijímá. Nevydává nový kód, nemá vlastní odpočet a neobnovuje seznam zařízení pravidelně. Nový kód i jeho zbývající čas sledujte na hodinkách.

## Párování kódem z hodinek

1. Otevřete GlucoBite na vlastních hodinkách. Nepřipojený widget zobrazí osmiznakový kód platný pět minut. Kód nikomu nepřeposílejte a nepoužívejte kód zaslaný jiným člověkem.
2. V telefonu otevřete **Menu → Zdraví & wearables → Připojit hodinky Garmin**. Zkontrolujte, že jste přihlášení ke správnému účtu.
3. Do části **Kód z hodinek** opište všech osm znaků. Pole převede písmena na velká a doplní pomlčku jako `XXXX-XXXX`. Lze zadat i text bez pomlčky. Znaky 0, O, 1, I a L pole vypustí, nepřevádí je na jiná písmena. Zkontrolujte výsledek podle displeje; tlačítko **Spárovat** se povolí až po osmi přijatých znacích.
4. Zvolte **Spárovat**. Během hledání se pole a párovací tlačítko zamknou a tlačítko ukáže **Páruji…**. Úspěšné hledání ještě hodinky nepřipojí: otevře dialog **Spárovat hodinky?**.
5. V dialogu zkontrolujte **Model** a souvislost s vlastními hodinkami. Známý model má běžný název, jiný může mít technické označení. Když hodinky model neuvedly, zobrazí se výslovné upozornění. Pokračujte pouze u kódu, který právě vidíte na displeji vlastních hodinek; samotný název modelu není důkaz jejich vlastnictví. Potvrzením povolujete přístup k údajům o glykémii a inzulinu.
6. Chcete-li pokračovat, zvolte v dialogu znovu **Spárovat**. Chcete-li rozhodnutí odmítnout, zvolte **Zrušit**. Zrušení neposílá potvrzení serveru, ponechá opsaný text a ukáže zprávu o zrušení. Není to odvolání případného staršího přístupu týchž hodinek. Po dlouhém čekání v dialogu už kód nemusí platit.
7. Po přijatém potvrzení telefon vymaže pole a ukáže **Potvrzeno**, případně i model hodinek. To je výsledek telefonního kroku. Hodinky si teprve samostatně vyzvednou přístup a musí na jejich první stránce proběhnout **Potvrď účet**: aktivujte výběr, zkontrolujte maskovaný účet a potvrďte, že jde o vás. Dokud tuto místní kontrolu nedokončíte, čekající přístup se nepoužije k zobrazení ani odesílání zdravotních údajů.
8. Zkontrolujte displej hodinek a podle potřeby v telefonu použijte **Obnovit** v části **Spárovaná zařízení**. Telefon načte seznam jednou hned po svém potvrzení; v tu chvíli může být ještě prázdný. Další automatické čekání seznam nepřenačte. Záznam v seznamu dokládá evidovaný přístup, nikoli sám o sobě dokončené místní potvrzení účtu či nový přenos měření.

Při vypršení si nechte na hodinkách zobrazit nový kód. Platnost se ověřuje znovu při potvrzení, takže úspěšné první nalezení ji neprodlužuje. Při příliš mnoha pokusech vyčkejte; opakované stisknutí limit neobejde. Odmítnete-li účet přímo na hodinkách, proveďte nové párování se správným účtem v telefonu. [Dokončení a odmítnutí v otevřeném widgetu](garmin-otevreny-widget.md).

Když hodinky s widgetem 1.30.1 místo kódu ukazují **Ziskavam kod...** a pod tím **Server zatim neumi parovani z hodinek.**, nejprve zkontrolujte adresu serveru zadanou při sestavení widgetu a to, že server běží. Widget tuto větu podle zdroje přiřazuje odpovědi HTTP 404 ([`_netText`](../reference/garmin/parovani-klient.md#symbol-5a4b493af19eafd8)); v projektové zkoušce ve virtuálním počítači 13. 11. 2026 se ale v simulátoru ukázala i s vymyšlenou, nedosažitelnou adresou serveru. Věta proto sama neprokazuje, že server párování nepodporuje. Widget 1.31.0, sestavený 17. 11. 2026 a od 18. 11. 2026 na hodinkách majitele, ukazuje při odpovědi 404 místo ní **Zkontroluj adresu serveru, nebo server neumi parovani.**

### Co znamená zpráva pod tlačítkem

| Co vidíte | Význam a další krok |
|---|---|
| **Kód má osm znaků. Opište ho prosím celý.** | Místní kontrola neodeslala neúplný kód. Doplňte jej podle hodinek. Běžné tlačítko je při neúplném vstupu zakázané; tato věta může vzniknout dokončením na klávesnici. |
| **Kód neplatí nebo vypršel. Nechte si na hodinkách zobrazit nový.** | Hledání neuspělo. Zkontrolujte vlastní aktuální kód a při neplatnosti použijte nový. Telefon nerozlišuje všechny serverové příčiny této odpovědi. |
| **Kód mezitím vypršel. Nechte si na hodinkách zobrazit nový.** | Takto telefon označuje několik odmítnutí potvrzení. Samotná věta není přesným důkazem, že jedinou příčinou byl čas; nový kód je správná cesta k dalšímu pokusu. |
| **Příliš mnoho pokusů, zkuste to za chvíli.** | Server omezil pokusy. Počkejte; stránka nemá přesný odpočet odblokování ani automatické opakování. |
| Chyba připojení nebo časového limitu | Zkontrolujte spojení. Pokud chyba nastala až po potvrzení, kontrolujte i stav hodinek a seznam: ztracená odpověď nemusí znamenat, že server změnu neprovedl. |
| Zpráva o zrušení | Toto nové potvrzení neodešlo. Pole zůstává vyplněné; nové párování lze zkusit znovu, dokud je kód platný. |
| **Potvrzeno** | Telefon přijal potvrzení serveru. Dále dokončete účet na hodinkách a ověřte jejich skutečný výsledek. |

Pouhá změna textu dosavadní zprávu automaticky neodstraní. Nový úplný pokus vymaže předchozí chybu, varování i úspěch. Párovací kód a přístupové údaje nedoplňujte do hlášení potíží ani skutečných snímků obrazovky. Technické rozlišení těchto kroků má [samostatná kapitola](../technika/garmin-parovani-mobil.md).

## Dokončení na hodinkách

Přístup vyzvednutý hodinkami ze serveru ještě čeká na vaše potvrzení účtu přímo v otevřeném widgetu. Místní čekání je omezené na 24 hodin od přijetí; po uplynutí této doby je potřeba nové párování. Nenechávejte poslední potvrzení na později a vždy zkontrolujte maskovaný účet. Samotný návrat na první stránku nedokládá, že se všechny kroky podařily: ověřte následný stav widgetu a zařízení v telefonu.

Odmítnutí čekajícího účtu zahodí nové potvrzení. Není to odvolání všech dřívějších přístupů hodinek na serveru. Potřebujete-li ukončit přístup konkrétního zařízení, použijte také seznam zařízení v telefonu. Změna ani obnova hesla přístup hodinek neruší; po podezření na únik hesla odpojte zařízení, která nepoznáváte ([známý problém V19](../zmeny/zname-problemy.md#spárované-hodinky-zůstanou-připojené-i-po-změně-hesla)). [Přesné rozlišení stavů a chyb](../technika/garmin-parovani-klient.md#cekani-a-aktivace).

## Kontrola a odpojení

V části **Spárovaná zařízení** se nejprve může zobrazit **Načítám zařízení…**. Po úspěšném načtení vidíte aktivní evidované přístupy s názvem a posledním známým kontaktem. Odvolané a podle dostupné expirace již neplatné řádky stránka skrývá. Bezchybová věta **Zatím nejsou spárované žádné hodinky.** popisuje tento seznam, nikoli všechny historické přístupy nebo stav každé starší kompatibilní sestavy.

**Naposledy se ozvalo…** je poslední uložený čas kontaktu, nikoli přesný čas každého požadavku. Server jeho přepis omezuje přibližně na hodinu a zápis se také nemusí podařit, takže starší text sám nedokazuje, že se hodinky od té doby neozvaly. Není to automaticky čas posledního měření CGM nebo důkaz nepřetržitého provozu pozadí. **Zatím se neozvalo** znamená chybějící čas v odpovědi, nikoli naměřenou nulu. Minuty, hodiny a dny jsou zkrácené celé intervaly. Bez dalšího překreslení se text sám neposouvá; pro aktuální kontrolu použijte **Obnovit**.

Pokud seznam nelze načíst, zobrazí se upozornění. Mohou vedle něj zůstat dříve načtené řádky, jejichž současnou platnost tato chyba neověřila. Chyba seznamu neznamená, že žádné zařízení není připojené. Použijte **Obnovit** po obnovení připojení a neopakujte zbytečně několik stejných akcí najednou.

1. U správného zařízení zvolte **Odpojit**. Otevře se dialog **Odpojit …?** s názvem zařízení.
2. Přečtěte si následek: serverový přístup hodinek se odvolá, dříve přijatá data zůstanou uložená. Nové použití vyžaduje nové párování. Odpojení není výmaz historie.
3. Chcete-li ponechat přístup, zvolte **Zrušit**; tento požadavek na odvolání se neodešle. Chcete-li jej ukončit, potvrďte **Odpojit**.
4. Po přijaté odpovědi se ukáže krátká zpráva a telefon znovu načte seznam. Zkontrolujte výsledek. Pokud obnova selže, starý řádek může stále zůstat viditelný vedle chyby; sám o sobě tím nedokazuje neprovedené odvolání.

Stav displeje hodinek se nemusí změnit okamžitě bez dalšího spojení; starý obraz z cache může zůstat viditelný. Pokud telefon zobrazí chybu odpojení, obnovte seznam: server už mohl odvolání přijmout a ztratila se pouze odpověď. Opakovaný požadavek na již odvolaný přístup nemusí dostat stejnou úspěšnou odpověď.

Telefonní aplikace může pracovat i bez Garminu. Odpojení hodinek není vypnutí alarmů telefonu. Provoz widgetu a alarmy v telefonu se [ověřují odděleně](upozorneni.md). [Technický význam kontaktu, seznamu a odvolání](../technika/garmin-parovani-mobil.md#last-contact).

## Starší kompatibilní obrazovka

V kódu zůstává samostatná obrazovka **Garmin Connect IQ** s telefonní kopií dlouhodobého přístupového tokenu. Běžná položka **Připojit hodinky Garmin** dnes otevírá párování kódem; kompatibilní obrazovka se v tomto menu nenabízí. Samostatná cesta k ní je zachovaná pro starší větev a podléhá přihlášení a dokončení úvodního průvodce. Následující obsluha platí, pokud již tuto kompatibilní obrazovku používáte v odpovídající starší sestavě. Pro připojení současného widgetu pokračujte podle hlavního postupu výše.

1. Na obrazovce **Garmin Connect IQ** nejprve přečtěte kartu **Stav tokenu**. Šedé **„Zadny token — vygeneruj novy“** znamená, že se telefonní kopii nepodařilo načíst; příčinou může být absence i chyba úložiště.
2. Potřebujete-li v této kompatibilní větvi nový token, použijte **Vygenerovat token**, případně **Vygenerovat novy token**. Je nutné platné přihlášení a připojení k serveru. Při textu **Generuji...** je tlačítko dočasně vypnuté. Nové vydání vytváří přístup pro účet, se kterým telefon požadavek odesílá.
3. Při úspěchu se objeví **Token vygenerovan** a skutečný přístupový řetězec. Ikona kopírování jej vloží do systémové schránky; hláška **Token zkopirovan!** potvrzuje vyvolání této akce. **Zavrit** zavře dialog. Kopírování je také dostupné v kartě přes **Kopirovat**; zkrácený náhled v kartě není zkrácením kopírovaného údaje.
4. Zkontrolujte stav a případné datum **Expiruje:**. Zelený, oranžový a červený text vycházejí z místního data telefonu. Samotné vytvoření ani zkopírování nepotvrzuje, že nový token používají hodinky. Na této obrazovce není tlačítko pro ověření přenosu, zpětvzetí vydání nebo odvolání všech dřívějších tokenů.

Oranžové **„Expiruje za … dni“** používá celé zbývající 24hodinové dny a práh 30. Červené **„Token EXPIROVAL!“** se může objevit již během posledního kladného zlomku dne. Pokud se zobrazí zelené **„Platny jeste null dni“**, expirace se nepodařila určit; zelená barva zde není spolehlivým potvrzením platnosti. Místní datum není kontrolou tokenu na serveru. Podrobné [pravidlo dnů a chybových stavů](../technika/garmin-token-telefon.md#místní-dny-a-meze-expirace) vysvětluje tyto rozdíly.

Při **Chyba generovani tokenu** se nepodařilo dokončit celou operaci v telefonu. Server už mohl token vydat nebo mohl být uložen jen jeden z místních údajů. Nejprve ověřte přihlášení a spojení; opakování může vydat další token a samo neodvolá předchozí. Chybějící datum nevyvolá automatickou obnovu. Pro opuštění obrazovky použijte běžný návrat; odchod z obrazovky není odvolání tokenu.

Denní údržba může při běhu telefonu a dostupném účtu zkusit obnovu, když zbývá nejvýše 30 celých dnů. Nejde o zaručený přesný termín. Oznámení o úspěchu neobsahuje samotný token a neaktualizuje token v hodinkách. Jeho text odkazující na **Nastavení → Garmin Connect IQ** popisuje starší navigaci. Staré pokyny obrazovky k vložení tokenu do `GlucoBiteWidgetApp.mc` se na současný widget nevztahují: aktuální zdroj tuto pevnou cestu výslovně zakazuje a používá párování kódem. Nevkládejte proto nový token podle této staré instrukce do současného zdrojového souboru.

Token je přístupový údaj. Nezveřejňujte jej ve snímcích, zprávách ani diagnostice. Odhlášení zkouší vymazat telefonní kopie; úspěch všech mazání ani serverové odvolání tím nejsou potvrzené. [Technický popis služby](../technika/garmin-token-telefon.md) a [reference metod](../reference/mobile/garmin-token-telefon.md) rozlišují místní kopii, serverové vydání a stav hodinek. Popsané ovládání bylo porovnáno s kódem; nový průchod na telefonu ani vydání tokenu nebyly provedeny.

Vlastník: Garmin a autentizace zařízení. Telefonní stránka byla 25. října 2026 celá ověřena proti kódu včetně všech 48 definic, stavových polí, současné navigace a souvisejících serverových kroků. Uživatelský průchod na skutečném telefonu a hodinkách v této kontrole proveden nebyl. [Technická reference](../reference/mobile/garmin-parovani-stranka.md) · [Přenos a odpovědní modely](../reference/mobile/garmin-parovani-api-klient.md) · [Platnost a dřívější oddělené důkazy](../zmeny/vydani.md).

## Když se dokončení nepodaří

Pokud telefon potvrdil párování, ale hodinky po chybě připojení nedostaly přístup, vyžádejte na hodinkách nový kód a postup zopakujte. Server kód při vyzvednutí jednorázově spotřebuje; opakované zadávání stejného kódu nemusí obnovit ztracenou odpověď. Při omezení počtu pokusů nejprve vyčkejte. [Technické vysvětlení jednotlivých kroků](../technika/garmin-parovani-server.md).

[Potvrzení a odpárování přímo v otevřeném widgetu](garmin-otevreny-widget.md) rozlišuje oba dialogy, čekající token, návrat na první stránku a skutečný výsledek. Starý text záložní cesty přes nastavení Garmin Connect v jednom hodinkovém panelu není aktuální implementovanou cestou.

Sekundový odpočet párování v hodinkách je [foreground ticker](../technika/garmin-zivotni-cyklus.md#pair-ticker). Neznamená nový HTTP požadavek každou sekundu. Čekající účet vyžaduje vaši odpověď; samotné další čekání ji nenahrazuje.

## Odpárování z hodinek

Potvrzené odpárování v otevřeném widgetu provede místní úklid a zkusí odeslat odvolání dřívějšího přístupu serveru. Síťový pokus může být vynechaný při jiném přenosu nebo může selhat. Místní návrat do nepřipojeného stavu proto sám nedokládá serverové odvolání. Zkontrolujte **Spárovaná zařízení** v telefonu a u příslušného zařízení použijte **Odpojit**, je-li stále uvedené. Diagnostický stav odesílání požadavku není potvrzením jeho úspěchu. [Podrobnosti odpojení](../technika/garmin-parovani-klient.md).
