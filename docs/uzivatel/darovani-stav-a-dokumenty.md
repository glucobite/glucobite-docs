# Stav darování, balíčky a dokumenty

[Celý průvodce darováním](darovani-dat.md) · [Souhlasy](souhlasy.md) · [Účet a data](ucet-a-data.md) · [Dostupnost vydání](../zmeny/vydani.md) · [Technický popis](../technika/darovani-dat-obrazovky-a-dokumenty.md)

Tento návod vede stavovou stránkou a prohlížením dokumentů v aktuálně doložených zdrojích. Zapnutí se souhlasy má vlastní [návod darování](darovani-dat.md). Dostupnost konkrétního sestavení a serveru uvádí matice vydání; samotná přítomnost obrazovky v kódu neprokazuje její instalaci ve vašem telefonu.

## Otevření a první načtení

V **Menu** v části **Záznamy & data** otevřete **Darovat data pro výzkum**. Stejná položka je i v **Nastavení** v části **Soukromí** a na stejné místo vede darovací položka v **Souhlasech**. Řádek v Menu přibyl úpravou z 13. 11. 2026, kterou obsahuje i nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71); starší sestavení aplikace, včetně APK 1.46.0+60, ho ještě nemají. Přehled má nadpis **Darování dat**. Nejprve načte stav, potom seznam balíčků a informaci, zda je v telefonu uložený odvolací kód.

Při prvním načítání vidíte indikátor. Při chybě čtěte vysvětlení a použijte **Zkusit znovu**. Horní **Obnovit** načte údaje znovu; v běžném obsahu lze také táhnout seznam dolů. Během další obnovy může zůstat zobrazen předchozí obsah. Požadavky se neslučují do jednoho společného snímku, proto pro vyhodnocení změny počkejte na dokončení obnovy.

Prázdné **Připravené balíčky** nejsou vždy důkazem, že na serveru žádný balíček není: při selhání samotného seznamu může stránka přesto ukázat úspěšně načtený stav a prázdný seznam. Obnovte stránku; při opakované nejasnosti potřebuje stav prověřit správce serveru.

## Jak číst hlavní kartu

**Darování teď není k dispozici** má přednost i před uloženým zapnutím. Přečtěte řádek **Proč**; může jít například o vypnutí na serveru, příjemce, šifrování nebo spojení. Nedostupnost není automaticky vaše rozhodnutí pozastavit nebo odvolat darování. U neznámého důvodu se může ukázat i jeho kód.

Když darování na serveru není zapnuté, zní řádek **Proč** v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71): „Darování dat na tomto serveru není zapnuté. Zapíná ho provozovatel serveru; dokud ho nezapne, nic se nepřijímá ani neodesílá.“ Předchozí APK 1.44.0+58 ukazuje ještě starší text o čekání na právní posouzení. Když je darování zapnuté, ale serveru chybí platný klíč příjemce nebo šifrování, ukáže se jiný důvod; server pak vaše data neodešle.

**Darování je zapnuté** znamená uložený zapnutý stav, **Darování je vypnuté** uložené vypnutí. **Zapnout darování** otevře samostatný průvodce. Během probíhající změnové akce jsou příslušná tlačítka zneaktivněná; horní Obnovit a Dokumenty zůstávají vlastními akcemi.

Na kartě můžete vidět poslední balíček a přibližný termín dalšího. Chybějící termín je výslovně neznámý. Datum ukazuje místní kalendář telefonu a nezahrnuje čas. **Období (posunuté)** na balíčku patří k pseudonymizovaným datům a není původním datem zdravotní události.

Text o automatickém odesílání se zobrazí podle příznaků vrácených serverem. **Poslední odeslání** je další údaj, nikoli potvrzení, že příjemce balíček otevřel nebo zařadil do výzkumu. Nenastavená nebo neznámá schránka má jiné vysvětlení; některé pomocné texty se ukazují jen při splnění dalších podmínek. Samotný popisek „1× denně“ není měřením skutečného běhu serveru.

U zapnutého kontaktu se ukáže uložený e-mail, u zapnuté domácnosti její označení. Jde o volitelné doplňující údaje. **Pseudonymizované neznamená anonymní**: připojená adresa i souvislosti zdravotních dat mohou člověka určit. Názvy jídel zůstávají součástí základního darovacího rozsahu podle hlavního návodu.

Pokud je nabídnuto **Zobrazit odvolací kód**, otevře se čtení zabezpečeného úložiště telefonu. Kód lze v dialogu označit jako text. Chyba čtení se zobrazí větou; předchozí informace, že kód v telefonu byl, nezaručuje úspěch tohoto pozdějšího čtení. Dialog zavřete tlačítkem **Zavřít**.

## Vytvoření a čtení balíčku

Při zapnutém a dostupném darování zvolte **Vytvořit balíček teď**. Zpráva **Balíček se připravuje** potvrzuje přijetí požadavku, nikoli hotový soubor nebo odeslání. Vyčkejte a použijte **Obnovit**. Obrazovka sama nepřidává průběžné sledování každého právě vznikajícího souboru.

Každá karta rozlišuje **Balíček dat** a **Odvolací zpráva**. Ukáže stav a dostupná metadata: vytvoření, posunuté období, velikost, stažení nebo odeslání. Chybějící údaj se nedoplňuje nulou nebo vymyšleným datem. Stav **Připravuje se**, **Připraven ke sdílení**, **Odesláno do schránky**, **Nepovedl se** a smazané stavy mají odlišný význam.

**Náhled** otevře text již připraveného datového balíčku. U odvolací zprávy se nenabízí. Náhled můžete číst a označit; zavřete jej tlačítkem Zavřít. Při chybě dialog místo obsahu ukáže důvod. Náhled není samotný šifrovaný soubor.

## Stáhnout, sdílet nebo odeslat teď

**Stáhnout a sdílet** nejprve stáhne soubor do dočasných exportů telefonu a pak otevře systémové sdílení. V něm vybíráte cílovou aplikaci a příjemce sami. Návrat ze sdílení není potvrzením, že výzkumník data obdržel. Stažený soubor může zůstat do pozdějšího úklidu a jeho kopie v jiné aplikaci má samostatnou životnost.

U připraveného dosud neodeslaného balíčku může nastavená schránka nabídnout **Odeslat teď**. Datový balíček vyžaduje potvrzení **Odeslat** v dialogu; **Zrušit** jej neodešle. Po dokončení se přehled obnoví i při neúspěšném pokusu. Běžné vysvětlení rozlišuje nové a dřívější odeslání. Odeslání do schránky je jiné než převzetí nebo import u výzkumného příjemce.

Současná obrazovka může nabídnout Stáhnout a sdílet nebo Náhled i u stavu **Odesláno do schránky**. Současný server však tyto soubory zpřístupňuje pouze ve stavu Připraven ke sdílení a po odeslání zkouší své místní podklady uklidit. Taková nabídnutá akce proto může skončit chybou, že balíček už není k dispozici. Není to automaticky zpráva, že předchozí odeslání selhalo. Nevytvářejte z této jedné chyby závěr o přijetí dat u výzkumníka.

Pokud odeslání selže, přečtěte důvod, například nedostupnou schránku, odmítnutí nebo velikost. Pozdější nový pokus je samostatná akce. U připraveného souboru může být dostupné také ruční sdílení. Chyba po částečně dokončené akci sama nevrací předchozí serverové účinky.

## Smazání jednoho balíčku

Na kartě zvolte **Smazat** a potvrďte dialog; Zrušit ponechá běžný stav. Tato akce se týká serverového záznamu a jeho místních podkladů podle jeho stavu. Nemaže vaše zdravotní události z aplikace, již stažené soubory telefonu ani kopie, které má jiná aplikace nebo příjemce. Smazání odeslané karty není odvoláním darování ani příkazem odstranit přijatou schránkovou kopii.

## Pauza a změna nastavení

Přepínač **Darování běží** je zobrazen při zapnutí. Jeho vypnutí požádá o pauzu a obnoví stav. Souhlas a připravené balíčky mají další samostatnou životnost; pauzu nezaměňujte s Odvolat darování. Návrat přes Zapnout darování vede opět příslušným průvodcem.

**Změnit kategorie a interval** otevře editor nad posledním načteným nastavením. Volby měňte až do **Uložit**; pouhý návrat Zpět neprovádí tento ukládací požadavek. Editor musí mít alespoň jednu zapnutou položku. Povinné jádro řídí společný kategoriální přepínač; volitelné položky vycházejí z dřívějšího výběru.

Kontakt a domácnost se nabídnou, jen pokud jejich nastavení server uvedl rozpoznatelně. Při zapnutém viditelném kontaktu je pro Uložit nutný místně vyhovující e-mail; tato kontrola nepotvrzuje jeho vlastnictví ani doručitelnost. Server může požadavek ověřit ještě jinak. Vypnuté volby jsou skutečná uložitelná hodnota, nikoli totéž co chybějící podpora.

Kategorie cyklu je v tomto editoru nabídnutá podle toho, zda byla ve výchozím serverovém snímku již zapnutá. Pokud nebyla, editor ji nepřidává jako novou volbu se souhlasem. Byla-li nabídnutá, její místní přepínání se řídí tímto původním snímkem. Nové udělení zvláštního souhlasu má vlastní průchod v průvodci.

Editor v tomto zdrojovém stavu nabízí **Denně**, **Týdně** a **Měsíčně**. Obecný text přehledu o denním odesílání a volba v editoru nejsou potvrzením konkrétního okamžiku práce serveru. Při Uložit se ovládání dočasně zneaktivní. Úspěch zobrazí **Nastavení darování je uložené** a vrátí přehled; při chybě zůstanete v editoru a uvidíte důvod. V případě nejasné odpovědi obnovte stav, protože část serverové změny mohla být dokončená.

## Odvolání a předání odvolací zprávy

**Odvolat darování** může zůstat dostupné také při nedostupném darování, pokud stav stále uvádí zapnutí, identitu nebo souhlas. Před potvrzením si ujasněte, kde máte svůj odvolací kód. Dialog **Odvolat darování?** odliší Zrušit a Odvolat. Potvrzení zahájí serverové odvolání; samotné otevření dialogu nic nemění.

Po úspěšném návratu se ukáže výsledek s počtem smazaných balíčků, pokud byl uveden. Neznámý počet není nula ani potvrzení výmazu všech kopií. Telefon se také pokusí odstranit místní kopii kódu. Výsledek revoke, místní úklid, předání zprávy a výzkumné zpracování nejsou jediná atomická akce.

Když server vrátil připravenou odvolací zprávu, můžete použít **Sdílet odvolací zprávu**. Při známé schránce navíc **Odeslat odvolání do schránky**. Tato navazující akce už neopakuje potvrzení samotného odvolání. Výsledková věta může uvést smazané, nenalezené a neúspěšné položky schránkového úklidu; chybějící dílčí počet je otazník. Nenalezeno samo neprokazuje, kdo balíček převzal.

Pokud připravená zpráva nevznikla, dialog nabídne ruční postup s označením dárce a kódem, pokud je server vrátil; jinak ukáže otazník. Při následné chybě sdílení či send se ruční údaje automaticky neodhalí. Dialog drží původní výsledek a po úspěšném send může další pokus sdílet tentýž soubor skončit nedostupností. Pro nový přehled dialog zavřete a obnovte stránku. Tento popis není potvrzením výmazu u výzkumníka ani právním posouzením přijatých dokumentů.

## Dokumenty k darování

V horní liště zvolte ikonu dokumentu s popisem **Dokumenty k darování**. Je dostupná také při vypnutém darování a při chybě hlavního přehledu. Obrazovka načítá dokumenty pro jazyk aplikace; nepotřebuje nejprve zapnout darování. Používá však stejný přihlášený serverový přístup.

Během načítání se ukazuje průběhová čára. Po úpravě z 13. 11. 2026 obrazovka nemá pruh „NÁVRH – čeká na schválení advokátem“, nadpis je jen **Dokumenty k darování** a verze se ukazuje jako **Verze dokumentů: …**. Starší sestavení, včetně APK 1.46.0+60, pruh a označení „(NÁVRH)“ ještě ukazují. Podle záznamu projektu dokumenty k darování schválil advokát (majitel 2. 12. 2026); server je vede ve stavu „schváleno“ (`approved`), texty i verze dokumentů zůstaly stejné a aplikace stav nezobrazuje. Zobrazení dokumentů nepotvrzuje, že jsou v aktuálním jazyce.

Při úspěchu vidíte uvedenou verzi a titulky dokumentů. Klepnutím titulek rozbalíte a čtete tělo; dalším klepnutím jej sbalíte. Nadpisy, odrážky a některé tučné úseky se formátují jednoduše. Tabulky se zobrazují jako textové řádky s oddělenými buňkami, bez přesného sloupcového rozložení. Odkazy se zde samy neotevírají a část značek se odstraňuje. Pokud záleží na přesném znění a formátování, porovnejte dostupný původní dokument od jeho správce.

Chyba nabídne **Zkusit znovu** a vysvětlení, případně větu o nepodporovaném serveru. Prázdná odpověď má vlastní sdělení. Při změně jazyka nebo překrytých pokusech může pozdní odpověď ukázat starší jazyk; tato verze požadavky neodděluje pořadovým číslem. Při nesouladu jazyk a obsah ověřte novým otevřením obrazovky. Návratem Zpět přejdete do původního místa; samotné čtení dokumentu neuděluje souhlas.

## Ukázky obrazovek

V tomto dokumentačním běhu nevznikly skutečné snímky obrazovek. Plány stavové karty, schránkového potvrzení, výsledku odvolání a dokumentových stavů jsou uložené v pracovní evidenci jako nepořízené. Zápis o plánu není vizuální ověření telefonu.
