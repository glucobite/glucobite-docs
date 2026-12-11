# Připojit LibreLinkUp a porozumět detailu Libre

[Senzory a zdroje](senzory.md) · [Životnost a výměna senzoru](zivotnost-senzoru.md) · [Upozornění](upozorneni.md)

Detail **FreeStyle Libre** slouží k připojení účtu LibreLinkUp, výběru sledovaného člověka, zobrazení posledního dostupného měření a orientačních údajů. Přihlášení je jiný úkon než zaznamenání nového senzoru a jeho životnosti.

Postup je zkontrolovaný podle současného kódu Android aplikace. Nový průchod na telefonu, skutečné připojení účtu a snímky zde provedené nejsou. [Platnost dokumentovaného vydání](../zmeny/vydani.md) se eviduje samostatně.

## Než začnete

Přihlaste se do správného účtu GlucoBite a dokončete úvodní průvodce. Připravte přihlašovací e-mail a heslo **pro LibreLinkUp**; nejsou to automaticky přihlašovací údaje GlucoBite. Připojení potřebuje internet. Pokud účet LibreLinkUp nabízí více lidí, před potvrzením zkontrolujte, koho má aplikace sledovat.

Připravte se ověřit také čas skutečného měření. Samotné **Připojeno**, aktivní stahování nebo absence chyby nepotvrzují novou glykémii. Telefonní cesta a serverová záloha jsou oddělené a mohou mít odlišný výsledek.

## Otevření detailu

1. V **Menu** v části **Zdraví** otevřete **Senzor**.
2. Na stránce **Senzory (CGM)** v části **CGM senzory** klepněte na **FreeStyle Libre**.
3. Vyčkejte na místní načtení. Horní karty a spodní připojovací sekce se načítají odděleně. Pokud přetrvává kolečko, vraťte se a detail otevřete znovu; při opakované chybě použijte [diagnostiku](diagnostika.md).
4. Ve spodní části vyhledejte **CGM připojení** a **LibreLinkUp přihlášení**.

Řádek **Režim připojení** s vysvětlením **Libre přes LibreLinkUp (potřebuje internet)** je pouze informace. Na této stránce nepřepíná Bluetooth, NFC nebo přímé čtení senzoru.

## Přihlášení

1. Pokud se zobrazuje **Nepřipojeno**, vyplňte **Email** a **Heslo**. Formulář začíná prázdný a sám do polí nepřenáší uložené údaje.
2. Zkontrolujte e-mail. Aplikace před odesláním odmítne prázdnou hodnotu, mezery, chybějící nebo opakovaný zavináč a zjevně chybnou doménu. **Zadejte platný e-mail.** je kontrola tvaru, nikoli důkaz, že účet existuje.
3. Zadejte heslo přesně. Aplikace jej zde nezkracuje o mezery a nemá samostatnou kontrolu neprázdnosti pole.
4. Stiskněte **Přihlásit** jednou a vyčkejte. Během kolečka už údaje neměňte; vypnuté tlačítko neznamená uzamčení všech polí.
5. Nabídne-li aplikace volbu člověka, dokončete následující oddíl. Jinak zkontrolujte výsledný stav připojení a potom nové měření a jeho čas.

Při připojení může aplikace zároveň začít telefonní stahování, požádat o historii a připravovat serverovou zálohu. Tyto kroky nejsou jedno společné potvrzení. Nápis **Připojeno** u účtu má e-mail částečně zakrytý; nejde o ověření správného člověka ani o úplnou anonymizaci všech údajů v detailu.

U některých běžných neúspěšných výsledků se formulář může jen vrátit bez samostatné zprávy s důvodem. Neberte zmizení kolečka nebo chybějící hlášku jako úspěch. Pokud stále vidíte **Nepřipojeno**, ověřte účet, údaje a síť a porovnejte výsledek podle [tabulky chyb](#když-se-připojení-nebo-obnova-nedaří).

Obecná zpráva **Připojení LibreLinkUp se nepovedlo — nic se nezměnilo, zkuste to znovu.** není záruka, že se před chybou neprovedl žádný dílčí krok. Než bez kontroly opakujete akci, ověřte skutečný stav účtu a měření. Po některých chybách si řídicí vrstva může přihlašovací údaje uchovat pro další start. Když LibreLinkUp přihlašování dočasně omezí (odpověď HTTP 429 nebo 430), ukáže nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71) v průvodci i na stránce Libre **LibreLinkUp dočasně omezil přihlašování (moc pokusů za krátkou dobu). Nic nezkoušejte znovu, počkejte asi 15–30 minut — appka to pak zkusí sama.** a ve stavu monitorování na pozadí v Nastavení **LibreLinkUp dočasně omezil přihlašování (moc pokusů) — appka to zkusí sama**.

## Vybrat správného člověka

1. V dialogu **Koho má GlucoBite sledovat?** přečtěte seznam a upozornění **Jeden účet LibreLinkUp = jeden člověk**.
2. Klepněte na správného člověka. Volba není předvyplněná a samotné klepnutí ještě připojení nepotvrzuje.
3. Ověřte označený řádek. Jména a iniciály jsou pomůcka k rozlišení nabídky, nikoli nezávislé ověření totožnosti.
4. Stiskněte **Sledovat**. Bez zvolené položky je tlačítko neaktivní.
5. Pokud se ukáže **Zvolený člověk v účtu není — vyberte znovu.**, zkontrolujte novou nabídku a volbu opakujte pouze pro správného člověka.

**Zrušit** výběr nepotvrdí a smaže právě odložené přihlašovací údaje z paměťové volby. Může se objevit **Nic se neuložilo — bez výběru člověka se účet nepřipojí.** Tato věta neznamená vrácení všech dřívějších účinků přihlášení: služba už mohla přijmout token a uložit jeho pomocná zrcadla. Ani dříve běžící stahování se čekáním na volbu obecně neruší.

Klepnutí mimo dialog jej nezavře. Chování systémového Zpět zde není doložené samostatným průchodem; pokud se dialog zavře bez potvrzení, nevyvozujte z toho, že bylo zvoleno první jméno. Prázdná nabídka člověka neumožňuje žádnou položku potvrdit.

U dříve připojeného účtu se může zobrazit **Tento účet LibreLinkUp sleduje víc lidí. Potvrďte, koho má GlucoBite sledovat.** Použijte skutečně nabídnuté **Vybrat člověka**. Bere poslední dostupný seznam; pokud následná volba selže, ověřte stav účtu a připojení znovu. Obecné serverové varování nemá automaticky toto tlačítko.

## Co znamenají stavové řádky a výstrahy

| Co vidíte | Význam a další kontrola |
|---|---|
| **Zdroj dat: Libre API** | V paměti telefonní služby je token. Neprokazuje novou hodnotu ani platnost účtu u poskytovatele. |
| **Status: Aktivní** | Je založený telefonní timer stahování. Zkontrolujte i čas glykémie. |
| **Status: Zastaveno** | Timer služby není přítomný. Rozpracovaná operace nebo serverová záloha tím nejsou obecně zrušené. |
| **Připojeno — …** u zakrytého e-mailu | Připojovací sekce používá svůj stav nastavení. Horní karty mohou ještě obsahovat starší místní snímek. |
| **Sledovaný člověk v účtu LibreLinkUp už není…** | Telefonní služba hlásí chybějící uloženou osobu. Ověřte správného člověka a použijte popsané odpojení a nové připojení. |
| **Serverová záloha: sledovaný člověk… už není…** | Server hlásil vlastní chybějící osobu. Není to totožný údaj jako místní stav telefonu. |
| **Serverová záloha: účet… sleduje víc lidí a není vybráno koho…** | Server požaduje vlastní konkrétní volbu. Postup odpojení a připojení se kontroluje samostatně. |
| Žádná serverová výstraha | Může jít také o neověřený stav, nedostupný server nebo nerozpoznanou odpověď. Není to potvrzení zálohy. |

Serverová výstraha se v této stránce načte samostatně při otevření. **Obnovit data** ji znovu nenačítá; může proto zůstat stará i po změně připojení. Vraťte se a detail znovu otevřete pro nový pokus o její načtení. Ani absence výstrahy po otevření sama nepotvrzuje provoz serverového sběru.

## Poslední měření a Obnovit data

Karta **Aktuální hodnota** ukazuje poslední dostupný LLU bod a jeho původní čas. Pokud žádná hodnota není, karta může úplně chybět. Jestli je čas neznámý, měření starší než 60 minut nebo více než pět minut v budoucnosti podle hodin telefonu, místo velkého čísla se ukáže panel vysvětlující nedostupnou aktuální hodnotu.

To jsou aplikační podmínky zobrazení, nikoli záruka použitelnosti pro dávku nebo alarmy. Návrh a upozornění mají vlastní [časová a kvalitativní pravidla](../medicina/cgm-a-cas.md). Údaj, který je ještě viditelný, nemusí být vstupem povoleným pro návrh dávky.

Číslo se v tomto detailu zobrazuje v **mmol/L** na jednu desetinu. Červená je pod 3,9, oranžová nad 10,0 a zelená včetně obou hranic. Tyto barvy se samy nepřizpůsobují osobním cílům statistiky níže. Nejsou individuálním zdravotním hodnocením.

**Obnovit data** nebo stažení seznamu znovu přečte místní údaje a paměť služby. Samo nestáhne nový graf LibreLinkUp, nespustí nový login ani neobnoví serverovou výstrahu. Během toho může seznam včetně přihlašovacích polí dočasně zmizet pod kolečkem. Počkejte na návrat a ověřte původní čas měření.

Stránka není automaticky obnovovaný monitor. Zobrazený relativní čas ani odpočet se nemusí měnit každou minutu bez dalšího překreslení. Pro porovnání s nynějším časem použijte skutečné razítko, případně detail obnovte. Stav **Připojeno** sám neznamená, že právě dorazil nový bod.

## Dnešní statistiky

V **Statistiky dnes** jsou průměr, **Min / Max** a **TIR**. Pro tento detail mají zvláštní rozsah: počítají se z nesmazaných místních záznamů od půlnoci telefonu do času posledního načtení a **nejsou omezené jen na zdroj Libre**. Mohou zahrnout také jiné zdroje v místní databázi.

TIR je podíl počtu bodů uvnitř načteného osobního pásma, včetně obou mezí. Není časově vážený. Zdroje s častějšími body mají vyšší zastoupení a mezery se nedoplňují. Při chybějících dnešních bodech karta chybí; neznamená to 0 % TIR nebo nulové riziko.

Osobní pásmo vypsané vedle procenta se může lišit od pevných barev posledního čísla. Například hodnota 9 mmol/L může být zelená, i když je nad osobním horním cílem 8 mmol/L. Barvu proto nevykládejte jako potvrzení splnění osobního cíle.

Průměr a min/max jsou vytištěné na jednu desetinu, procento na celé číslo. [Technický výklad bodových podílů](../technika/libre-senzor-stranka.md#dnešní-statistika-je-bodová-a-zahrnuje-všechny-zdroje) vysvětluje jmenovatel a odlišnost od reportových metrik.

## Životnost a očekávaný konec

Je-li zaznamenaná běžící evidence Libre, hlavní očekávaný konec a odpočet vycházejí z ní. Vedle toho může zůstat aktivace hlášená LibreLinkUp. Oba údaje mají jiný původ a nemusejí znamenat stejný fyzický senzor. U starších záznamů může rodinu nahradit i evidence s neurčeným typem.

Bez této evidence může stránka použít LLU metadata a aplikační katalogový odhad podle modelu. Záložní proužek ukazuje celé dny a hodiny. Zelená, oranžová a červená označují zbývající podíl aplikační životnosti; nepotvrzují reálnou funkčnost, přesnost ani fyzické prodloužení senzoru.

Tento detail nemá tlačítko pro změnu životnosti. Pro zaznamenání výměny nebo opravu použijte [samostatný návod životnosti senzoru](zivotnost-senzoru.md). Pouhé nové připojení LibreLinkUp automaticky nepotvrzuje výměnu.

## Odpojit LibreLinkUp

1. V části **LibreLinkUp přihlášení** ověřte správný účet a stiskněte **Odhlásit**. Tento úkon zde nemá ještě další potvrzovací dialog.
2. Vyčkejte a po návratu zkontrolujte připojovací sekci. Místní zastavení, vymazání údajů a serverové odpojení jsou oddělené kroky.
3. Zobrazí-li se **Na serveru se nepodařilo odpojit**, použijte její **Zkusit znovu**, až bude připojení k dispozici. Opakuje pouze serverové odpojení.
4. **Serverová záloha odpojena.** je výsledek této opakovací větve. Pokud se objeví další chyba, stejná možnost se může nabídnout znovu.
5. Pro nový účet nebo jiného člověka se následně připojte vědomě se správnými údaji a ověřte nové měření a jeho čas.

Zavření detailu není odpojení. Stejně tak obecné odhlášení účtu GlucoBite nebo jeho změna není tento výslovný pokyn vypnout serverovou vazbu. Jejich meze vysvětluje [účet a data](ucet-a-data.md).

Horní čísla a metadata mohou po odpojení ještě zobrazovat předchozí snímek nebo metadata uchovaná službou. Zkontrolujte připojovací stav a původní čas; ponechané číslo není důkaz nového sběru. Pokud některý dílčí krok selhal bez srozumitelné odezvy, nepovažujte zmizení formuláře či výstrahy za společné potvrzení všech vrstev.

## Když se připojení nebo obnova nedaří

| Pozorování | Co udělat a co tím ověřujete |
|---|---|
| E-mail hlásí chybu ještě před kolečkem | Opravte tvar e-mailu; změna textu starou inline chybu skryje, nová platnost se prověří při Přihlásit. |
| Kolečko zmizelo bez hlášky a dál je Nepřipojeno | Nevyvozujte úspěch. Ověřte údaje účtu, internet a stav poskytovatele; případná obecná chyba není na této stránce vždy vykreslená. |
| Neznáte správného člověka nebo nabídka je prázdná | Použijte Zrušit a ověřte sdílení v účtu LibreLinkUp. Nevybírejte jinou osobu jako náhradu jen proto, aby se dialog zavřel. |
| **Mezitím se změnil účet — připojte senzor znovu.** | Zkontrolujte aktuální účet GlucoBite a připojte správný zdroj znovu; nepřepínejte účet v průběhu volby. |
| Připojeno nebo Aktivní, ale měření je staré | Ověřte čas měření a stav u poskytovatele. Obnovit data čte místní snímek a nevyžádá nový cloudový graf. |
| Serverová výstraha zůstala po změně připojení | Zavřete a znovu otevřete detail pro nový pokus o status. Chybějící výstraha přesto není důkaz serverového úspěchu. |
| Statistiky neodpovídají samotnému Libre | Zkontrolujte další zdroje, bodový jmenovatel, místní den a osobní pásmo. Tento detail zdrojově nefiltruje denní statistiky. |
| Po obnovení přetrvává spinner | Vraťte se a detail znovu otevřete. Opakovanou chybu řešte diagnostikou; stránka nemá vlastní úplný panel chyb načtení. |
| Telefonní připojení funguje, serverová část ne | Rozlišujte obě cesty; neslibují si navzájem úspěch. [Serverový popis Libre](../technika/libre-server.md) vysvětluje jeho stav. |
| Data přicházejí, ale upozornění nepřišlo | Zkontrolujte [upozornění](upozorneni.md). Získání bodu, jeho uložení, vyhodnocení a doručení upozornění jsou samostatné výsledky. |

[Úplné technické souvislosti](../technika/libre-senzor-stranka.md) · [Reference všech vlastních definic stránky](../reference/mobile/libre-senzor-stranka.md). Připravené [obrazové scénáře](../media/libre-pripojeni.md) jsou určené pro pořízení v odděleném syntetickém prostředí; nejde o hotové snímky.
