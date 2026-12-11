# Prohlížení informačního webu a odběr novinek

[Uživatelská příručka](README.md) · [Přehled systému](../README.md) · [Technické souvislosti](../technika/informacni-web.md)

Informační web představuje GlucoBite zájemcům. Lze na něm číst o aplikaci, zvětšit ukázky, rozbalit vysvětlení a požádat o novinky e-mailem. Web nevytváří účet v mobilní aplikaci, nezobrazuje osobní zdravotní přehled přihlášeného návštěvníka a nepodává návrh jeho dávky.

Tento návod odpovídá současným zdrojům samostatného webu v dokumentovaném [snímku](../zmeny/vydani.md). Kód má odběr zapnutý; skutečná dostupnost formuláře závisí také na sestavení, serverové konfiguraci a službách Cloudflare/Brevo. Nebyl proveden nový živý odběr ani ověření doručení.

## Jak najít požadovanou informaci

Na úvodní stránce vede horní lišta do oddílů **S čím funguje**, **Příběh**, **Co umí**, **Jak vzniká**, **Na rovinu**, **Otázky** a tlačítkem **Chci novinky** k formuláři. Při šířce okna do 1080 obrazových bodů zůstává v liště pouze tlačítko novinek; další části jsou dostupné tlačítkem **Obsah** vpravo dole. Otevřete je a vyberte oddíl. Nabídka se s JavaScriptem zavře po výběru, kliknutí mimo nebo klávese Escape; Escape vrací zaměření na Obsah. Bez skriptu ji můžete otevřít a zavřít samotným tlačítkem. Logo vrací na úvod.

| Část stránky | K čemu slouží |
|---|---|
| S čím GlucoBite funguje a pro koho je | Odděluje základní požadavky od volitelných propojení. Podrobnosti ke skutečným integracím jsou v příslušných návodech této dokumentace. |
| Podcast | Tlačítka Poslechnout díl a Video na YouTube otevřou cílovou službu v nové kartě. Přehrávání probíhá tam; tato stránka nemá vlastní přehrávač. |
| Od jídla k návrhu dávky | Vysvětlení vstupů, potvrzení člověkem a následného návrhu. Pro ovládání aplikace použijte podrobné návody. |
| Co je nového | Datované zprávy a rozbalovací měsíční historie. Nejde o živý stav vašeho telefonu. |
| Co aplikace umí už dnes | Tři velké karty a další oblasti vysvětlují schopnosti aplikace. Po prvních čtyřech menších kartách lze rozbalit dalších devět. |
| Ukázky z aplikace | Zvětšitelné obrázky konkrétních obrazovek; nejde o interaktivní aplikaci ani vaše aktuální výsledky. |
| Jak GlucoBite vyvíjím a kontroluji | Popis práce na projektu a pevně zapsaná čísla s uvedeným datem. Počty se při načtení stránky nepřepočítávají. Na malém displeji se otevírají rozbalovacím prvkem. |
| Co funguje a na čem pracuji | Odlišuje současné použití, připravovanou otevřenou verzi a modely. Možné další směry mají vlastní sekci Nápady. Zájem o budoucí funkci není potvrzeným termínem jejího vydání. |
| Nápady na rozšíření do budoucna | Přehled možných dalších směrů, bez termínů a záruky dostupnosti. V nabídce Obsah je položka Nápady do budoucna. Tlačítko Napsat nápad otevře vaši poštovní aplikaci s předmětem; nic samo neodešle. |
| Chcete pomoct? | Kontaktní odkaz otevře váš poštovní program s předvyplněným předmětem. Samotné klepnutí nic neodešle. |
| Na co se lidé ptají | Jednotlivé odpovědi otevřete klepnutím na otázku; opětovným klepnutím je zavřete. |
| Ochrana osobních údajů | Samostatná stránka k webu a novinkám, dostupná z formuláře a patičky. |

Karta **Jídlo s AI** má štítek **Novinka · testovací režim**. Tlačítko **Jak to funguje?** otevírá vysvětlující dialog; web tím asistenta nespustí, nepřihlašuje návštěvníka do ChatGPT a neodesílá jeho dotaz ani fotografii. Dialog se zavírá stejně jako ostatní vysvětlení.

Podrobný skutečný postup popisuje [Jídlo s AI](jidlo-s-ai.md) a [kontrola odhadu](kontrola-odhadu-ai.md). Uložení do katalogu je volitelné, nabídka dávky závisí na dalších kontrolách a místní limit se počítá za klouzavých 24 hodin. Platnost konkrétní instalace uvádí [matice vydání](../zmeny/vydani.md).

Pro popis hodinek rozbalte **Zobrazit dalších 9 oblastí** a najděte kartu **Mini-aplikace a ciferník pro Garmin** se štítkem **Nově ciferník**. Ciferník je zde představený jako doplněk mini-aplikace, který zatím používá autor. Není to alarm a upozornění zůstávají v telefonu. Text není odkazem na veřejný instalační balíček; vlastní instalaci vysvětluje [samostatný postup ciferníku](../instalace/garmin-cifernik.md).

Podpůrná vysvětlení se otevírají pro jiný senzor, jiné pero/pumpu, další nositelná zařízení, vlastní server a iPhone. Vysvětlení budoucí možnosti není potvrzením již hotové podpory. Pro aktuální platformu a integraci použijte [senzory](senzory.md), [pera](inzulin-a-pera.md), [hodinky](garmin-widget.md) a [provozní příručku](../provoz/README.md).

## Jak otevřít a zavřít ukázku

1. Přejděte k oddílu **Jak GlucoBite vypadá** nebo k příkladům jídel nad ním.
2. Na telefonu posunujte pás ukázek do strany. Klepnutím na náhled se otevře větší obraz.
3. Dialog zavřete tlačítkem **Zavřít**, klepnutím na pozadí mimo obsah nebo klávesou Escape, pokud ji prohlížeč podporuje.
4. Klepnutí do samotného obrázku nebo vysvětlujícího textu dialog nezavírá.

Galerie ukáže jen ukázky, pro něž byly při sestavení nalezeny soubory. Část může chybět, aniž by šlo o poruchu vašeho připojení. Při nepodporovaném dialogu zvětšovací obsluha není připojena. Obrazovky s reálným příběhem autora nejsou syntetickými dávkovými příklady pro návštěvníka; tato dokumentace jejich zdravotní obsah nepřebírá.

## Jak požádat o novinky

Předpokladem je vlastní dostupná e-mailová schránka, internet a zapnutý JavaScript. Není nutný účet GlucoBite.

1. Zvolte **Chci novinky** nebo přejděte k **Dám vám vědět, až to bude**.
2. Do pole **E-mail** napište adresu, ke které máte přístup.
3. Přečtěte odkaz **Zásady ochrany osobních údajů** a příslušný text souhlasu. Chcete-li odběr, zaškrtněte souhlas.
4. Vyčkejte na ochranu proti robotům; podle jejího stavu může být potřeba interakce.
5. Zvolte **Chci dostávat novinky**. Během odesílání se tlačítko změní na **Odesílám…** a je dočasně zablokované.
6. Přečtěte výsledek. Úspěšná zpráva říká podmíněně, že pokud je potvrzení potřeba, přijde e-mail. Zkontrolujte také nevyžádanou poštu.
7. Při prvním přihlášení dokončete odběr potvrzovacím odkazem v doručeném e-mailu. Ověření tohoto kroku obstarává rozesílací služba.

Přijetí formuláře samo není důkazem doručení ani nového potvrzeného odběru. Stejnou zprávu může dostat již existující kontakt. Samotné ruční otevření stránky **Hotovo, díky!** také nepotvrdí adresu: stránka je statická, skutečnou akci provádí e-mailový odkaz u poskytovatele.

Formulář nežádá jméno ani zdravotní údaje. Pro účel novinek je neuvádějte do kontaktního e-mailu.

## Když přihlášení neproběhne

| Co vidíte | Význam a další krok |
|---|---|
| Výzvu ke kontrole e-mailu | Zkontrolujte adresu; prohlížeč a server ověřují její tvar, nikoli existenci schránky. |
| Výzvu k zaškrtnutí souhlasu | Odběr bez zaškrtnutí formulář neodešle. Pokud souhlas udělit nechcete, formulář opusťte. |
| Ověření proti robotům se nepovedlo | Vyčkejte na nové ověření a zkuste jej znovu. Po dokončeném pokusu se starý token zahodí. |
| Ochranu proti robotům se nepodařilo načíst | Obnovte stránku a zkontrolujte blokování jejího obsahu; případně použijte uvedený kontaktní odkaz. |
| Příliš mnoho pokusů | Vyčkejte podle zprávy. Současná konfigurace omezuje pokusy podle síťové adresy; sdílené připojení může sdílet i limit. |
| Nepodařilo se ověřit, jestli přihlášení prošlo | Požadavek mohl dorazit. Než jej zopakujete, vyčkejte několik minut a zkontrolujte schránku i spam. |
| Vyčerpaný limit rozesílací služby | Potvrzovací e-mail se nepodařilo odeslat; zkuste později nebo kontaktujte autora. Konkrétní datum obnovení kapacity z této odpovědi neplyne. |
| Odběr novinek spustím brzy | Formulář nebo serverová funkce jsou vypnuté. Použijte nabídnutý kontakt. |
| Tlačítko zůstává vypnuté | Počkejte na načtení; zkontrolujte JavaScript. Náhradní text vysvětluje závislost na skriptu a nabízí kontakt. |

Skript nepokouší odeslání automaticky znovu. Po dokončené chybě se tlačítko opět zpřístupní; nový pokus potřebuje nové ověření proti robotům.

## Odhlášení a návrat

Pro ukončení odběru použijte odhlašovací odkaz ve skutečně doručeném e-mailu. Po zpracování poskytovatelem může následovat stránka **Hotovo, jste odhlášeni**. Její přímé otevření adresou žádný kontakt neodhlásí. Odkaz **Zpět na úvod** pouze vrací na web.

Změna odběru novinek nemění účet, souhlasy ani data v mobilní aplikaci. Kontaktní a soukromou část webu je třeba posuzovat samostatně od [účtu v aplikaci](ucet-a-data.md).

## Co bylo ověřeno

Text a dosažitelnost prvků byly porovnány se zdroji stránky, komponent a skriptů. Nová nabídka má 23 izolovaných kontrol událostí a obsah 13 kontrol datových výrazů a vazeb. Aktuální původní sada 25 testů a 10 nových kontrol cache ověřily změněný Worker bez sítě. Dřívějších 54 izolovaných kontrol nadále dokládá uvedené vybrané serverové a klientské větve svého snímku. Odeslání skutečné zprávy, doručení, živé nastavení poskytovatelů ani úplný čtenářský průchod tohoto webu v prohlížeči nejsou tím doloženy.


Sekce budoucích nápadů a její odkaz byly porovnány se současným zdrojem. Ani rodičovská verze, iPhone či COB uvedené jako nápad nejsou tímto potvrzené jako dostupná funkce. [Ověření nové sekce](../vyvoj/overeni-dokumentace.md#overeni-web-tri-zmeny-20261023).
