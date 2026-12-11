# Přidat položky do katalogu s pomocí ChatGPT

[Uživatelská příručka](README.md) · [Katalog jídel](potraviny-a-katalog.md) · [Připojení ChatGPT](pripojeni-chatgpt.md) · [Import a kontrola položek](import-katalogu.md) · [Platnost vydání](../zmeny/vydani.md)

Asistent pomáhá připravit názvy, porce a výživové hodnoty jídel. Může se doptat nebo nabídnout položky v náhledu importu. **Do katalogu je uložíte až po vlastní kontrole a potvrzení.** Rozhovor sám nezapisuje snědené jídlo a nevytváří dávku inzulinu.

Textové přihlášení a průchod asistentem jsou doložené pro **APK 1.28.0+38**. Fotografie, místní limit 300 dotazů za 24 hodin a popsané úpravy navigace patří do **1.29.0+39**, jehož sestavení je doložené 13.10.21:09; novější instalace zatím výslovně doložená není. Fotografický postup použijte až ve verzi, která příslušné ovládání obsahuje.

## Otevření a textový dotaz

1. Otevřete **Katalog jídel** a klepněte na **🤖 Zeptat se ChatGPT**.
2. Pokud stránka žádá přihlášení, použijte **Přihlásit v Nastavení** a dokončete [připojení ChatGPT](pripojeni-chatgpt.md). Přihlášení bez potřebného oprávnění nestačí.
3. Do pole **Co chcete přidat do katalogu?** napište konkrétní potravinu a porci. Například „rýže vařená, porce 150 g“ je jednoznačnější než samotné „rýže“.
4. Klepněte na **Odeslat**. Pole se vyprázdní a váš dotaz se objeví v rozhovoru.
5. Vyčkejte na odpověď. Asistent může položit doplňující otázku; odpovězte v témže poli. Průběžný text se ještě nemusí rovnat konečnému výsledku.
6. Pokud vznikne návrh položek, aplikace otevře **náhled importu**. Pokud přijde jen text, zůstane v rozhovoru.

Neposílejte glykémie, dávky, přístupové údaje ani jiné informace, které pro popis jídla nejsou potřeba. Aplikace nepřipojuje vaši zdravotní databázi k dotazu automaticky, ale obsah, který sami napíšete nebo vyfotíte, se skutečně odesílá poskytovateli. V pokračujícím rozhovoru jde s každým dalším dotazem i předchozí text rozhovoru, vaše dřívější dotazy i odpovědi asistenta, nejvýš šest předchozích zpráv. Poučení v aplikaci to zatím neuvádí ([známý problém V16](../zmeny/zname-problemy.md#poučení-o-asistentovi-ai-nezmiňuje-odesílání-předchozího-rozhovoru)).

Pole má omezenou délku. Pokud aplikace oznámí příliš dlouhý dotaz, zkraťte jej. Předchozí úspěšné zprávy z této obrazovky pomáhají doplnit souvislosti; aplikace do dalšího dotazu vybírá posledních šest jednotlivých zpráv, ne libovolně dlouhý rozhovor.

## Přiložit obal nebo jídlo

Tento postup platí pro fotografickou funkci verze 1.29:

1. Klepněte na **Přiložit fotku**.
2. Vyberte **Fotoaparát** nebo **Galerie**. Pokud systém žádá oprávnění, jeho odmítnutí může zabránit načtení.
3. Vyberte snímek samotného jídla nebo obalu. Pro etiketu zachyťte čitelně tabulku a údaj, k jakému množství se hodnoty vztahují.
4. Zkontrolujte zobrazenou miniaturu a zvolte **🏷️ Etiketa z obalu** nebo **🍝 Jídlo na talíři**.
5. Podle potřeby doplňte text, například název výrobku nebo skutečnou velikost porce. S fotografií je text nepovinný.
6. Po dokončení přípravy znovu ověřte přílohu a klepněte na **Odeslat**.

Aplikace přijímá podporované obrázky a u dalších formátů či velkého souboru zkouší převod a zmenšení. Po přípravě smí snímek mít nejvýše **1 500 000 bajtů**. Čitelnost a dostupnost konkrétního dekodéru závisí na souboru a zařízení; ne každý obrázek musí projít. Záměr talíře vede asistenta k odhadu a případnému doptání na velikost porce; výsledek je stále návrh ke kontrole.

Po odeslání je v bublině jen štítek fotografie. Do pozdější textové historie jde její zástupný popis. Pokud stejný neúspěšný dotaz zopakujete, fotografie se může odeslat znovu.

Zrušení výběru ponechá dřívější snímek. Také chyba načtení nového snímku může ponechat starý. **Před odesláním se proto vždy podívejte, co je skutečně přiložené.** Během převodu může pozdní výsledek obnovit právě odebranou přílohu; pokud ji nechcete poslat, po dokončení ji zkontrolujte a znovu odeberte.

Text rozhraní o neukládání snímku nelze považovat za záruku, že v telefonu nevznikla dočasná kopie. Výběr fotoaparátem či galerií může používat cache. Aktuální implementace se po úspěšném čtení pokusí smazat vrácený soubor v dočasné složce aplikace; při chybě čtení, nevyhovující cestě či neúspěchu úklidu může kopie zůstat. Přímé odeslání některých podporovaných souborů také nemusí odstranit vložená metadata. Podrobnosti a meze ověření jsou v [technickém popisu fotografií](../technika/asistent-data-a-odpoved.md).

## Zkontrolovat návrh a uložit vybrané položky

1. V náhledu porovnejte název, jednotku, velikost porce a živiny se svým podkladem.
2. Nezaměňujte „na 100 g“ s hodnotami pro celou porci. Zkontrolujte, zda navržená porce odpovídá tomu, k čemu se vztahují sacharidy, energie a ostatní živiny.
3. Přečtěte upozornění a důvody neplatných nebo duplicitních položek. Počet na tlačítku **Zkontrolovat položky** neznamená, že všechny lze uložit.
4. Vyberte vhodné položky a potvrďte import podle [návodu importu katalogu](import-katalogu.md).
5. Po návratu do katalogu ověřte uložené výsledky. Založení položky samo nezaznamenává, že jste ji snědli.

Pokud je navržených položek více, asistent předá k náhledu nejvýše prvních 50 a upozorní na omezení. Poznámka modelu nebo nalezený odkaz nejsou nezávislým potvrzením správnosti výživových čísel.

Náhled můžete zavřít a vrátit se k rozhovoru. Tlačítkem u odpovědi jej lze otevřít znovu; samotné opakované otevření ještě není další uložení. Položky převzaté od asistenta mají označení **AI odhad**. Jeho význam a samostatné potvrzení již uložených hodnot vysvětluje [katalog](potraviny-a-katalog.md).

## Chyba, zastavení a opakování

| Co se stalo | Další postup |
|---|---|
| Odpověď ještě běží | Vyčkejte, nebo použijte **Zastavit**. |
| Síť nebo odpověď selhala | Přečtěte důvod. Pokud poslední chyba nabízí **Zkusit znovu**, opakuje se stejný dotaz včetně jeho fotografie. |
| Přihlášení již neplatí | Přejděte do správy ChatGPT a obnovte připojení. Při změně účtu dodržte postup níže. |
| Chybí oprávnění nebo nárok | Zkontrolujte připojený účet a možnosti jeho plánu. Opakované dotazování oprávnění neudělí. |
| Došel limit plánu | Otevřete **Spravovat využití**. Ruční opakování v aplikaci samo neposkytne další kvótu u poskytovatele. |
| Došel místní limit aplikace | Vyčkejte podle místní informace. Po uplynutí doby asistenta zavřete a znovu otevřete, pokud tlačítko zůstává nedostupné. |
| Fotografie nejde načíst nebo připravit | Zkontrolujte aktuální přílohu, zkuste jiný snímek či běžný podporovaný formát, případně pokračujte textem. |
| Zobrazil se návrh, ale náhled se neotevřel | Pokud odpověď zůstala v rozhovoru, zkuste její tlačítko **Zkontrolovat položky**. |
| Chyba uvádí technický kód nebo kód požadavku | Tyto údaje mohou pomoci správci s dohledáním problému; neposílejte mu kvůli tomu své přihlašovací údaje. |

Zastavení nebo odchod požádá o zrušení dotazu. Neznamená to vrácení místního počtu ani potvrzení, že poskytovatel dosud nic nepřijal. Při chybě zůstává fotografie posledního dotazu v paměti pro opakování; odebrání nové přílohy tento starší snímek nevymaže.

Místní čítač a limit plánu ChatGPT jsou různé věci. Čas na stránce není živý odpočet a neudává, kdy se obnoví kvóta poskytovatele. [Přesný význam místního počtu](../technika/asistent-mistni-limit.md).

## Změna účtu a konec rozhovoru

Chcete-li přejít k jinému ChatGPT účtu, nejprve opusťte samotnou obrazovku asistenta, potom změňte připojení v Nastavení a otevřete nový rozhovor. Pouhý návrat z přihlašovací podstránky do stejného rozhovoru zachovává staré zprávy a kontext, který by se mohl připojit k dalšímu dotazu pod novým účtem.

Nově otevřená stránka začíná prázdnou konverzací. Rozhovor se touto obrazovkou neukládá jako historie chatů k pozdějšímu obnovení. Již potvrzené položky katalogu jsou samostatná data a zavření rozhovoru je nemaže.

Popis vychází z celého aktuálního modulu a izolovaných řídicích kontrol. Vizuální průchod fotografiemi, nativním převodem a importem na novém APK zatím v této dokumentaci doložený není.

Samostatný režim **Jídlo s AI** z nabídky plus používá asistenta pro záznam snědeného jídla a může k dotazu připojit názvy jídel z katalogu. Tato kapitola popisuje vstup z katalogu a přípravu jeho předloh; předání názvů v režimu jídla vysvětluje [technický popis](../technika/asistent-shoda-jidla.md).

Podrobný postup pro zápis snědeného jídla přes stejný rozhovor najdete v návodu [Jídlo s AI](jidlo-s-ai.md). Liší se nabídkou katalogové shody a kontrolou celkových sacharidů před zápisem.
