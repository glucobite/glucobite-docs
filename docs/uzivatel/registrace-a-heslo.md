# Vytvoření účtu a obnovení hesla

[Uživatelská příručka](README.md) · [Přihlášení](prihlaseni.md) · [Domácnost a pozvánky](domacnost-a-pozvanky.md) · [První nastavení](prvni-spusteni.md) · [Technické podrobnosti](../technika/registrace-reset-hlasky.md)

Registrace, přihlášení a obnovení hesla jsou tři různé úkony. Potvrzení registrace ani změna hesla vás samo nepřihlásí.

## Vytvořit účet

Na přihlášení zvolte **Nemáte účet? Zaregistrujte se**, pokud aplikace odkaz nabízí. Otevře se obrazovka **Vytvořit účet**. Odkaz se ukáže jen při zapnuté sestavovací volbě a když server obecnou registraci výslovně nezakázal, nebo když server hlásí podporu pozvánek domácnosti. Samotná viditelnost odkazu nic negarantuje: konečné rozhodnutí dělá server.

Na úplně novém prázdném serveru může server přijmout první správcovský účet. Backend se změnou R3-8 k tomu vyžaduje jednorázový instalační kód z logu provozovatele. Změna patří do run5, jehož backend 1.53.0 byl nasazen 1. listopadu 2026; backend 1.55.1 byl nasazen 12. listopadu 2026, od 8. prosince 2026 (07:19) je nasazen backend 1.56.11 ze Sestavy 1.0.0 (předtím od 7. prosince 2026 ve 20:41 backend 1.56.10, od 3. prosince 2026 ve 13:15 backend 1.56.9, od 2. prosince 2026 v 11:35 backend 1.56.8, od 2. prosince 2026 v 07:35 backend 1.56.7, od 25. listopadu 2026 ve 22:36 backend 1.56.6, od 24. listopadu 2026 ve 12:04 backend 1.56.5, od 20. listopadu 2026 ve 20:54 backend 1.56.4, od 19:48 téhož dne backend 1.56.3, od 19. listopadu 2026 backend 1.56.1 a od 18. listopadu 2026 backend 1.56.0). [Doložená vydání](../zmeny/vydani.md#run5-nenasazeno) uvádějí také instalaci APK 1.42.0+56 dne 1. listopadu, 1.43.0+57 dne 4. listopadu, 1.46.0+60 dne 12. listopadu, 1.46.2+62 dne 17. listopadu, 1.48.2+67 dne 25. listopadu, 1.49.0+68 dne 26. listopadu ráno, 1.49.1+69 dne 26. listopadu večer, 1.50.0+70 dne 1. prosince 2026, 1.51.0+71 dne 3. prosince 2026 a nyní používaného 1.52.0+72 dne 7. prosince 2026 ([doklady instalace a nasazení 1.55.1](../zmeny/vydani.md#nasazeni-syai-hc-20261112)). Samotná instalace nedokládá průchod první registrací.

Nápověda pole se liší podle verze aplikace. Starší APK 1.41.0+55 uvádí, že první účet bez kódu se stane správcem; novější zdrojový stav žádá instalační kód z logu serveru. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) nápověda pole začíná větou **Nepovinné. Sem patří i instalační kód prvního správce: na úplně novém serveru ho první účet opíše ze záznamu (logu) serveru a stane se správcem.** Starší backend 1.52.0 jej ještě nevytvářel. Rozhoduje proto skutečná verze vašeho serveru a aplikace. U nového serveru se proto řiďte pokyny provozovatele a nezadávejte kód, který od něj nemáte. [Postup pro provozovatele](../provoz/prvni-spravce-a-pozvanky.md#instalacni-kod). Platný jednorázový kód domácnosti funguje nezávisle na nastavení veřejné a studijní registrace. Když je veřejná registrace zapnutá, může server přijmout také další běžný účet bez household kódu; studijní režim a jeho vlastní zvací kód se vyhodnocují až potom. Před veřejnou registrací tedy mají prioritu jen first-admin a platná household pozvánka. Věta „veřejná registrace je vypnutá“ sama neznamená, že platná household pozvánka nebo first-admin registrace musí selhat.

Na úplně novém serveru může provozovatel vyhradit konkrétní adresu pro první správcovský účet. Nestačí pak zvolit libovolný e-mail: musí odpovídat jeho nastavení. Starší aplikace 1.41.0+55 v této situaci ukáže obecnou větu, že bez pozvánky registrovat nejde nebo že kód pozvánky neplatí; samotná hláška pak nerozliší chybějící kód od jiné vyhrazené adresy. Novější zdrojové chování ([doložená vydání](../zmeny/vydani.md#run5-nenasazeno)) místo toho ukáže vysvětlení serveru, že server ještě nemá správce a první účet je vyhrazený pro jiný e-mail. Ověřte zamýšlený postup u provozovatele; nezadávejte náhodné kódy. [Podrobnosti pro prvního správce](../provoz/prvni-spravce-a-pozvanky.md#vyhrazeny-prvni-spravce) rozlišují nastavení serveru od textu telefonu. Nejde o nový přihlašovací či ověřovací krok a potvrzení registrace vás samo nepřihlásí. Doložené hlášení instalace nové aplikace samo neověřuje tuto konkrétní chybovou větev.

Připravte si e-mailovou adresu, heslo a případný přidělený kód podle podmínek výše. Na obrazovce **Vytvořit účet** postupujte takto:

1. Do pole **E-mail** zadejte svou adresu.
2. Do pole **Heslo** napište heslo s alespoň 8 znaky. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) to pod polem připomíná nápověda **Aspoň 8 znaků. Běžná hesla (např. 12345678 nebo heslo123) server odmítne.** Přijetí místní kontrolou ještě nepotvrzuje úspěšnou registraci na serveru.
3. Do pole **Potvrzení hesla** napište úplně stejné heslo.
4. Do pole **Kód pozvánky (od správce serveru)**, případně **Zvací kód (studie)**, vložte pouze přijatý kód. Okrajové uvozovky a bílé znaky aplikace odstraňuje. Text typu „kód:“ neodstraňuje; nekopírujte celou okolní zprávu. Pole je v telefonu technicky nepovinné, ale konkrétní server ho může vyžadovat.
5. Stiskněte jednou **Vytvořit účet** a počkejte. Tlačítko během požadavku ukazuje průběh a nelze je znovu stisknout. Neodesílejte pole kódu opakovaně z klávesnice.
6. Při potvrzení **Účet je připravený** si přečtěte i vysvětlení **Pokud je e-mail nový, účet byl vytvořen. Teď se prosím přihlaste.** Samotné potvrzení nerozlišuje nový a již známý e-mail. Pokračujte na **Přihlásit se**. E-mail se může jednorázově předvyplnit, heslo zadejte pro přihlášení.

Při **Toto pole je povinné** doplňte označený e-mail nebo heslo. Při **Zadejte platný e-mail.** opravte adresu, při **Heslo musí mít alespoň 8 znaků.** prodlužte heslo a při **Hesla se neshodují** opravte jeho potvrzení. Potom znovu zvolte **Vytvořit účet**.

Při zprávě **Registraci se nepodařilo dokončit. Zkuste to prosím znovu.** zkontrolujte připojení a zkuste to znovu. Když server vůbec neodpoví (vypnutá VPN, výpadek sítě, vypršený čas spojení), ukáže nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71) místo ní větu **Server neodpovídá. Zkontrolujte připojení k internetu a VPN (např. Tailscale) a zkuste to znovu. Heslo je nejspíš v pořádku.** Pokud jiná zpráva žádá nový kód nebo vyčkání, řiďte se jejím pokynem. Samotné skončení čekání nepotvrzuje úspěch.

Chyba pozvánky může znamenat překlep, vypršení sedmidenní platnosti, předchozí použití nebo zrušení. Požádejte správce o novou pozvánku. Bez kódu může server s household režimem registraci odmítnout. Starší server bez této podpory dál používá původní obecné/studijní věty.

Celý odkaz pozvánky může otevřít aplikaci a předvyplnit kód. Pokud uvádí jiný server, aplikace jej nepřepne sama: ukáže nabídku, vyžádá potvrzení a při přihlášeném účtu přepnutí nenabídne. Podrobnosti jsou v [návodu domácnosti](domacnost-a-pozvanky.md).

Rada o délce kódu se může objevit u validační odpovědi, která pouze odkazuje na pole `invite_code`; sama přesný serverový důvod neprokazuje. Nejprve ověřte, že jste vložili samotný přidělený kód.

## Vyžádat odkaz

1. Na přihlašovací stránce zvolte **Zapomněli jste heslo?**. Otevře se dialog **Obnovit heslo**.
2. Do pole **E-mail** napište adresu svého účtu. Pole je nové a prázdné; nepřebírá rozepsanou adresu z přihlášení.
3. Klepněte na **Odeslat**. Dialog se zavře. Pokud jste nechali pole prázdné nebo napsali jen mezery, žádost se nepošle; otevřete dialog znovu a adresu doplňte.
4. Chcete-li dialog opustit bez žádosti, zvolte **Zrušit**. Zrušením tohoto dialogu se žádost neposílá.

Obecná hláška **Pokud e-mail existuje, byl odeslán odkaz pro obnovení.** se v telefonu může ukázat i při zachycené chybě odesílání. Nepotvrzuje tedy přijetí žádosti serverem ani doručení do schránky. Zkontrolujte zadanou adresu a připojení; serverové limity opakování a platnost odkazu popisuje [první spuštění](prvni-spusteni.md#zapomenuté-heslo).

## Kód od správce serveru

Když server nemá nastavený e-mail, žádost výše nic nepošle. Správce vašeho serveru vám pak může vydat jednorázový odkaz nebo kód pro obnovu hesla. Platí obvykle 60 minut (správce může zvolit 5 až 120 minut) a jen jednou. Nové heslo si nastavíte sami, správce ho nezná. Odkaz neposílejte dál. [Postup pro správce](../provoz/obnova-hesla-spravcem.md). Serverová část je i v nasazeném backendu 1.56.11 (nasazen 8. 12. 2026, Sestava 1.0.0).

## Nastavit nové heslo z odkazu

Potřebujete obdržený odkaz a připojení k serveru. Otevřete odkaz v prostředí, které ho předá aplikaci. Pokračujte, až uvidíte obrazovku **Obnovit heslo**. Údaj potřebný k obnovení hesla se převezme z odkazu; do formuláře jej nekopírujete.

1. Do pole **Nové heslo** napište heslo s alespoň 8 znaky.
2. Do pole **Potvrdit heslo** napište úplně stejné heslo.
3. Stiskněte jednou **Nastavit heslo** a počkejte. Během požadavku tlačítko ukazuje průběh a nelze je znovu stisknout.
4. Pokud se u pole **Nové heslo** objeví **Toto pole je povinné**, doplňte nové heslo. Při **Heslo musí mít alespoň 8 znaků.** jej prodlužte. Při **Hesla se neshodují** opravte potvrzení tak, aby se obě hesla přesně shodovala. Potom znovu stiskněte **Nastavit heslo**.
5. Úspěch poznáte podle zprávy **Heslo bylo úspěšně změněno. Můžete se přihlásit.** Zvolte **Přihlásit se** a přihlaste se novým heslem.

Pokud aplikace oznámí neplatný odkaz nebo vypršení jeho platnosti a vyzve k novému odkazu, vyžádejte jej postupem výše, nebo požádejte správce serveru o nový kód. Při zprávě **Heslo se nepodařilo změnit. Zkuste to prosím znovu.** zkontrolujte připojení a zkuste odeslání znovu. Obecné selhání nevykládejte jako potvrzenou změnu hesla.

Změna ani obnova hesla neodpojí spárované hodinky Garmin. Pokud heslo měníte proto, že ho mohl znát někdo další, odpojte potom v aplikaci na stránce **Připojit hodinky** v části **Spárovaná zařízení** všechna zařízení, která nepoznáváte ([známý problém V19](../zmeny/zname-problemy.md#spárované-hodinky-zůstanou-připojené-i-po-změně-hesla)).

<a id="mam-kod"></a>
## Zadat kód ručně („Mám kód“)

Tato možnost **není v předchozím APK 1.44.0+58**. Je v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) (u majitele od 7. 12. 2026); kontrola této možnosti na telefonu podle projektu ještě čeká. Ve starším APK otevřete přijatý odkaz.

1. Na přihlašovací stránce zvolte **Zapomněli jste heslo?** a v dialogu **Obnovit heslo** klepněte na **Mám kód**. E-mail se tím neposílá.
2. Na obrazovce **Obnovit heslo** vložte do pole **Kód pro obnovu hesla** kód ze schránky. Můžete vložit i celý odkaz; aplikace z něj vezme jen kód a odstraní mezery.
3. Vyplňte **Nové heslo** a **Potvrdit heslo** stejně jako u odkazu a stiskněte **Nastavit heslo**.
4. Při **Platnost kódu vypršela.** nebo **Kód je neplatný nebo už byl použit.** si vyžádejte nový kód e-mailem nebo u správce.

Prázdné pole kódu ohlásí **Toto pole je povinné**. Kód sám aplikace nekontroluje; platnost posoudí až server.

Některé podrobnější serverové zprávy resetovací formulář nepřebírá a ukáže obecné selhání. Zachovávejte proto rozdíl mezi potvrzeným úspěchem a pouhým ukončením čekání.

Výklad vychází z aktuálního kódu a statického čtení commitovaných testových assertions. Oddíly o kódu od správce a o „Mám kód“ vycházejí ze zdroje `c23642ff8` (11. 11. 2026); na telefonu ani serveru se nezkoušely. Registrace skutečného účtu, doručení e-mailu a otevření platného odkazu na telefonu v rámci tohoto dokumentování neproběhly.
