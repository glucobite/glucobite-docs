# Studie: pozvánky a tempo registrací

[Dohled](README.md) · [Účet v telefonu](../uzivatel/ucet-a-data.md) · [Ovládání](ovladani.md)

**GUIDE-DOHLED-STUDIE.** Stránka **Studie** sleduje metadata jednorázových pozvánek a účty založené přes studijní pozvánku. Vyžaduje administrátorskou relaci. Přehled pozvánek navíc vyžaduje zapnutý studijní režim backendu. Stránka sama kód nevydává ani neobnovuje.

## Jak číst nábor

1. Otevřete **Studie** a rozlišujte oddíl pozvánek od souhrnu účtů. Používají různé endpointy a jeden může být dostupný bez druhého. Pozvánky mají vlastní stavový řádek; souhrn účtů zde samostatný rozhodný čas a čerstvost nevypisuje.
2. V tabulce **Přehled zvacích kódů** sledujte štítek, stav, čas vytvoření, expirace a použití.
3. Srovnejte vydané, použité, nepoužité a expirované pozvánky. Součet posledních tří stavů odpovídá počtu načtených pozvánek.
4. V **Studijních účtech** přečtěte celkový počet a stav účtů. Použitá pozvánka a právě aktivní účet nejsou stejná veličina.
5. V grafu sledujte denní registrace a kumulativní počet. Náborový cíl je konfigurační údaj; výchozí hodnota je 15.

## Pozvánky

**Použitý** kód má přednost před posouzením expirace. **Expirovaný** je dosud nepoužitý kód, jehož čas vypršení je menší nebo roven aktuálnímu UTC času. **Nepoužitý** je zbývající platný kód; chybějící čas expirace se ukazuje jako **Bez expirace**. Štítek je volitelná poznámka, nikoliv jméno pacienta. Do poznámek proto nepatří zdravotní údaje.

Backend vrací seznam od nejnovějšího vytvoření a dohledu nevydává vlastní kód ani jeho otisk. Klient taková pole výslovně odmítne, stejně jako neznámá pole, neplatné časy bez časového pásma nebo poznámku delší než 120 znaků. Klient přijme nejvýše 500 položek; větší seznam odmítne celý. Backendový seznam v této cestě nemá stránkování, takže problém nad limitem nelze řešit přepnutím stránky tabulky.

Prohlížení již vydaného kódu neumožňuje znovu získat jeho tajnou hodnotu. Rozbalený oddíl **Jak vydat nový zvací kód** ukazuje příklady příkazů pro správce. Tlačítko kopírování jen vloží text do schránky, nic nevydá. Vlastní vydání je samostatná administrátorská operace mimo dohled; používá se vlastní adresa serveru a platné oprávnění. Příklady z konkrétní autorovy instance nejsou univerzální instalační postup.

## Účty a graf

Souhrn vybírá účty s `created_via == study_invite`, nejvýše 200 000 řádků. **Aktivní** znamená nastavený příznak účtu; **Neaktivní** je rozdíl celkem minus aktivní. Pole **Aktivní za posledních 7 dní** se vrací jako neznámé, protože tento endpoint nemá zavedenou definici aktivity. Není správné nahradit je celkovým počtem aktivních účtů.

Registrace se seskupují podle UTC data vytvoření. Kumulativní řada zahrnuje celý dostupný průběh, ale odpověď uchovává nejvýše posledních 200 dní, v nichž nastala registrace. Dny bez registrace backend samostatně nevkládá. Klient kontroluje rostoucí data, neklesající kumulativní počty a shodu posledního kumulativního čísla s celkem. Nekonzistentní souhrn odmítne jako neznámý stav.

Průběh vůči náborovému cíli vychází z počtu registrovaných účtů, nikoliv z kompletnosti jejich dat. Grafický pruh se zastaví na plné šířce, i když zobrazené procento cíl překročí. Tato stránka neměří dokončení studie, kvalitu dat ani klinický výsledek.

Klient kontroluje početní strukturu souhrnu jen ve stavu ok. Zastaralá odpověď tímto podrobným validátorem neprojde a denní přírůstky se ani v ok neporovnávají s rozdílem kumulací. Čas, stav zdroje a vzájemné souvislosti proto čtěte společně; [technický výklad](../technika/dohled-api-klient.md) uvádí přesný rozsah kontroly. Poznámka u pozvánky je omezena délkou, ale automaticky se z ní neodstraňuje e-mail.

Při zastaralém souhrnu se může ukázat **Pokročilá analýza čeká na read-only agregát**. Stejná větev slouží i pro další neúspěšné stavy, takže tato věta sama nepotvrzuje chybějící implementaci. Stav `unknown` má naopak výslovnou hlášku **Analýza studie je dočasně nedostupná**. Podrobnosti vysvětluje [technický průchod Studie](../technika/dohled-studie.md).

## Adresa v textovém návodu

Návod k přihlášení a vydání kódu používá veřejné jméno API serveru z `DASHBOARD_PUBLIC_SERVER_HOST`. Když není nastavené, vypíše `https://ADRESA-SERVERU-NENASTAVENA`; tuto zástupnou adresu nejde považovat za funkční konfiguraci. Tlačítko kopíruje pouze zobrazený text, nic nespouští a samo nevydává kód. Zobrazená adresa ani HTML escapování neprokazují správný host nebo spojení. [Původ hodnoty a její meze](../instalace/konfigurace-dohledu.md#cfg-dash-39559aaa6b04) odlišují tento host od adresy samotného dohledu a od přístupových pravidel.

## Prázdno, chyba a návrat

„Zatím nebyl vydán žádný kód“ je doložený prázdný seznam. Chyba přihlášení, vypnutý studijní režim, neplatná smlouva odpovědi nebo výpadek serveru nejsou nulovým počtem pozvánek. Obnovte stránku a zkontrolujte stav zdroje. Počty účtů mohou zůstat čitelné, i když je seznam pozvánek nedostupný. Změny se zde neukládají; návrat probíhá hlavní navigací.

**Kontrola:** `study.html`, `DashboardApiClient.get_study_invites/get_study_summary`, `auth.list_study_invites`, `admin_dashboard_service.get_study_summary`; čtení 7. 10. 2026, bez vydání pozvánky nebo skutečného přihlášení.

Grafický skript mezi první a poslední vrácené datum vloží všechny dny, ale chybějící den ponechá v řadě prázdný. Sám do něj nedoplní nulu registrací ani nepřenese předchozí kumulaci. [Pravidla grafů](../technika/dohled-grafy.md) odlišují tuto mezeru od prokázaného nulového přírůstku.

Registrační graf případně ponechá posledních 200 registračních dnů, ale kumulace zahrnuje i dřívější načtené dny. Aktivita za posledních sedm dní je v serverovém souhrnu výslovně nedostupná; aktuální is_active ji nenahrazuje. [Původ studijních podkladů](../technika/dohled-server-souhlasy-studie.md) byl ověřen se syntetickými registracemi.
