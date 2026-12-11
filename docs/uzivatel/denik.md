# Deník a opravy záznamů

[Rozcestník](../README.md) · [Zapsat jídlo](jidlo-a-navrh.md) · [Zapsat inzulin](inzulin-a-pera.md) · [Synchronizace](../technika/synchronizace.md)

Dolní záložka **Deník** otevírá **Historii záznamů**. Zobrazuje události jídla, inzulin, léčbu hypo, krevní tlak, HbA1c a váhu seřazené od nejnovějších. Zahrnuje také [ruční glykémii](rucni-glykemie-v-deniku.md). Tato stránka není úplným seznamem jednotlivých měření CGM; glykémii sledujte v přehledu a grafech. Katalogový recept a konkrétní událost „toto jídlo jsem snědl“ jsou rozdílné záznamy.

**Stav kontroly:** celý návod ověřen proti kódu a českým textům k 22. říjnu 2026; úplný průchod na telefonu čeká. [Platnost vydání](../zmeny/vydani.md). Než začnete opravovat, zkontrolujte přihlášený účet a datum záznamu. Místní zápis lze provést i bez sítě, serverové potvrzení vyžaduje pozdější úspěšnou synchronizaci.

## Období, filtry a hledání

1. Otevřete dolní záložku **Deník**. Nad seznamem se zobrazí **Historie záznamů**.
2. Vyberte období a ponechte zapnuté požadované typy událostí. Lištami můžete posouvat vodorovně.
3. Pokud chcete hledat název jídla nebo typ inzulinu, zadejte jej do **Hledat...**. Křížek v poli hledání zruší.
4. Zkontrolujte datum konkrétního řádku. Dlouhý stisk otevře opravu podle druhu události; obyčejné klepnutí na jídlo otevírá jeho detail.

Použijte **Dnes**, **3 dny**, **7 dní**, **14 dní**, **30 dní** nebo **Vlastní**. Dnes začíná místní půlnocí. Vícedenní předvolba v této stránce začíná aktuálním časem posunutým o daný počet dní a končí koncem dneška; nemusí tedy představovat přesně celé kalendářní dny. Vlastní rozsah zahrnuje celé vybrané dny včetně koncového.

Přepínače typů umožní například ponechat jen inzulin nebo jen jídla. **Poznámka** je filtr záznamů s poznámkou, nikoli nový druh události. Skrytí prostřiků je samostatná volba zobrazení; záznamy tím nezmizí z databáze. Zobrazené prostřiky nesou označení **prostřik** nebo **prostřik (automaticky)**.

Do **Hledat...** zadejte název jídla nebo typ/podtyp inzulinu. Aktuální místní hledání pro jídla porovnává název, pro inzulin typ a podtyp; nejde o všeobecné hledání ve všech poznámkách, váhách či laboratorních hodnotách. Záznam léčby hypo se v této jednoduché větvi hledá pomocí výrazů `rescue` nebo `lecba`.

Při neprázdném hledání se místní časový rozsah rozšíří a pro alespoň dva znaky se po krátké prodlevě zkusí doplnit jídla ze serveru. Serverové hledání vrací nejvýše 100 položek na žádost. Místní načtení jídel má limit 500, při hledání 5 000. Počet **Nalezeno** proto není zárukou úplného počtu záznamů na serveru. Křížek v hledání obnoví předchozí rozsah nebo aktuální předvolbu. Pokud chcete během hledání vybrat nové období, nejprve hledání vymažte a teprve potom období nastavte. Jinak se po jeho ukončení může vrátit původní vlastní rozsah.

## Opravit jídlo

**Podržením hlavního řádku jídla** otevřete **Upravit jídlo**. Běžné klepnutí otevírá [Výskyt jídla](vyskyt-jidla.md) s časovou osou a grafem. Můžete změnit čas a **Porci**. Pole přijímá kladné desetinné číslo s místním desetinným oddělovačem. Budoucí čas kontroluje uložení. Změna porce této události nemění automaticky základní recept v katalogu.

1. Pokud je **Uložit** neaktivní nebo u **Porce** vidíte chybu, opravte hodnotu na kladné číslo. Pole přijímá desetinnou čárku i tečku. Při zprávě **Čas jídla nemůže být v budoucnosti** opravte čas.
2. Stiskněte **Uložit** jednou a počkejte. Tlačítko se během ukládání kvůli čekání nevypíná. Jestli editor zůstane otevřený, samotný stisk nepovažujte za potvrzené dokončení a neopakujte ho bez kontroly stavu.
3. Po zavření editoru ověřte porci a čas v řádku Deníku. Zavření nepotvrzuje serverové přijetí.

Aplikace žádá místní změnu a zařazení odeslání. U dosud neodeslaného jídla se má později poslat nový záznam již s opravenými údaji; u známého serverového záznamu oprava. Následně se aplikace pokusí přizpůsobit připomínku opožděné reakce na jídlo. Její selhání nemusí zrušit předchozí uložení události.

**Smazat → Smazat jídlo? → Smazat** označí místní událost ke smazání a spustí následnou synchronizaci. Zruší se také odpovídající místní připomínka, pokud se tento krok podaří. Tím se nemaže celý recept v katalogu. Změna nebo odstranění události může po zpracování na serveru ovlivnit párování, statistiky a budoucí historické návrhy.

Kalendář při opravě jídel a inzulinu v této obrazovce nabízí posledních sedm dní. U záznamu staršího než toto okno není bezpečné předpokládat, že půjde datum změnit: počáteční datum může ležet mimo rozsah ovladače. Je to doložené omezení této obrazovky, nikoli zákaz uchovávat starší historii.

## Opravit inzulin a prostřik

V **Upravit inzulín** lze změnit čas, množství, typ a **Prostřik (test průtoku)** (tak se přepínač jmenuje v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71); starší APK psalo **Průtok pera (priming)**). Množství musí být konečné kladné číslo nejvýše 100 U. Na rozdíl od tlačítek nového zápisu jde o číselné pole, nikoli nutně násobek kroku pera. Časová kontrola této opravy toleruje nejvýše dvě minuty do budoucna; rozhraní přesto nabízí pouze datum nejvýše dneška.

Před stiskem **Uložit** znovu ověřte množství: formulář je předvyplňuje na jedno desetinné místo. Je-li původní údaj přesnější, samotné uložení jiné změny může převzít zaokrouhlené číslo.

Běžně vybíráte rychlý nebo pomalý typ. Starší záznam smíšeného typu či kompatibilního označení `slow` může zachovat svou původní volbu, aby jej pouhé otevření opravy nepřepsalo na jiný typ. Typ a podtyp nejsou zaměnitelné; tato oprava není úplným editorem všech vlastností inzulinu.

Zapnutý **Prostřik (test průtoku)** vyřadí záznam z výběru dávek pro IOB a příslušné inzulinové statistiky. Vypnutí jej vrátí mezi dávky. Zobrazená výzva u dvojice podobných záznamů není důkazem prostřiku: rozhodněte podle skutečnosti. Detaily automatického pravidla jsou v [návodu k perům](inzulin-a-pera.md#automaticky-rozpoznat-prostřik).

Po uložení může být u dávky stav čekající opravy. **Server opravu odmítl – neodesláno** znamená, že místní a serverová verze dosud nejsou sladěné. Opravte údaj a zkuste odeslat znovu; nepokládejte místní změnu za potvrzení serveru. **Smazat inzulín?** vyžaduje potvrzení a zahájí oddělené odstranění při synchronizaci. Oprava či smazání vyvolá podmíněné [přehodnocení dnešní připomínky](denni-pripominka-davky.md#po-oprave-nebo-smazani); jiná vyhovující dávka ji může ponechat zrušenou a samotný prostřik ji nutně neobnoví. Neprovádí zpětně fyzickou změnu náplně pera.

U upozornění na podobné dávky stejného pera se může objevit text **do minuty**, skutečné okno této kontroly je ale **90 sekund**. Upozornění samo nepotvrzuje, že jeden záznam je prostřik. Odlišnou situaci ručního záznamu a pozdějšího čtení pera řeší [kontrola dvojího zápisu](dvoji-zapis-davky.md).

## Přiřadit dávku k jídlu

Nepřiřazená dávka může být označena **Volná dávka (korekce)**. Tato značka popisuje vazbu v datech, ne sama klinický účel podání. U dávky použijte **Přiřadit k jídlu**, u existující vazby **Upravit párování**. Nabídka umožňuje **Odpárovat od jídla** nebo **Přiřadit k jinému jídlu**.

Výběr nabízí místně dostupná jídla v okolí ±4 hodin od dávky. U každého je čas a časový rozdíl. Pokud seznam nic nenabídne, může jídlo chybět místně nebo ležet mimo okno; neznamená to automaticky, že žádné neexistuje na serveru.

Změna se nejprve uloží jako záměr. **Přiřazení k jídlu čeká na odeslání** či **Odpárování čeká na odeslání** vysvětluje, že server ještě nepotvrdil výsledek. Pokud nové jídlo nebo dávka nemají serverový identifikátor, vazba počká na jejich odeslání. Nová uživatelská volba nahradí starší čekající volbu téhož záznamu.

**Přiřazení se nepodařilo odeslat – zadejte ho znovu** vyžaduje nové rozhodnutí; trvale odmítnutá vazba se neopakuje donekonečna. Přechodný výpadek sítě naopak zachovává čekání. Vazba ovlivňuje další hodnocení jídla a dávky. Nemění sama množství inzulinu ani čas původního podání.

## Ostatní události

1. Podržte řádek tlaku, HbA1c nebo váhy. Otevře se **Upravit krevní tlak**, **Upravit HbA1c** nebo **Upravit váhu**.
2. Pro změnu dne a času klepněte na řádek s kalendářem a postupně vyberte datum a čas. Zrušení výběru ponechá předchozí údaj.
3. Opravte pole uvedená níže a stiskněte **Uložit**. Pokud se formulář nezavře, zkontrolujte jednotku a číselný rozsah; některé chyby nemají vlastní zprávu.
4. Po návratu ověřte hodnotu a datum v seznamu. Stav odeslání zkontrolujte v [synchronizaci](synchronizace.md).
5. Pro odstranění použijte **Smazat**, poté potvrďte **Smazat** v dialogu příslušného druhu události. **Zrušit** potvrzení ponechá záznam.


| Událost | Dostupná oprava v Deníku |
|---|---|
| Krevní tlak | Datum/čas, systolický a diastolický tlak, nepovinný puls; odstranění přes potvrzení. Zdejší editor kontroluje převod na celá čísla, nikoli všechny stejné meze jako nový zápis. |
| HbA1c | Datum/čas, hodnota **v %**, poznámka; editor přijímá 3,0–20,0. Číslo v mmol/mol je nutné zadat ve správné jednotkové cestě, nepřepsat jím pole %. |
| Váha | Datum/čas, kg a poznámka; editor přijímá 20–300 kg. |
| Ruční glykémie | Klepnutí i dlouhý stisk v současném zdrojovém toku otevřou nabídku úpravy hodnoty a potvrzeného smazání. Stav odeslání je místní informace; dokončení dialogu samo nepotvrzuje server. Filtr Poznámka ji vynechá. [Podrobný návod](rucni-glykemie-v-deniku.md). |
| Léčba hypo | Čas, jednotka/množství a poznámka; změna i smazání jsou samostatné synchronizované operace. Význam sacharidů a jednotek popisuje [léčba hypo](lecba-hypo.md). |

U tlaku, HbA1c a váhy uložení nejprve čeká na místní zápis se stavem čekajícím na vložení nebo opravu. U léčby hypo se panel zavírá už po předání požadavku, proto po něm vždy ověřte výsledek v seznamu. Ne každý editor ihned vyvolá samostatný síťový běh. Při pochybnostech zkontrolujte stav synchronizace a následné zobrazení po jejím dokončení.

U tlaku zkontrolujte systolickou i diastolickou hodnotu a puls zvlášť. Tento editor nehlídá všechny číselné meze; nečitelný puls se může změnit na prázdný údaj. HbA1c se zde upravuje v **procentech**, váha v **kg**. Barevné označení je pevné pravidlo aplikace; [přesné meze a význam](../medicina/denik-zvyrazneni.md) vysvětlují, co řádek skutečně hodnotí.

### Opravit léčbu hypo

Klepněte na řádek léčby hypo, nebo jej podržte a vyberte **Upravit**. Starší editor dovoluje změnit čas, jednotku, množství a poznámku, ale nabídka jednotek obsahuje jen neurčenou možnost, kostky a lžičky. Vlastní katalogová jednotka se do této nabídky nemusí vejít. Přímé pole pro gramy sacharidů zde není.

Ve starší verzi 1.41.0+55 tento editor u desetinného množství vyžaduje **tečku**: zápis `1,5` se může předat jako neznámé množství a neplatný text nevyvolá samostatnou chybu. Novější zdrojově popsaná verze ([doklady vydání](../zmeny/vydani.md#run5-nenasazeno)) přijme čárku i tečku; nečitelné číslo označí chybou pod polem a **Uložit** zůstane vypnuté, dokud ho neopravíte. Prázdné pole znamená neuvedené množství. Vymazané množství se ale na server nepřenese a po synchronizaci se může vrátit původní hodnota. Po **Uložit** zkontrolujte množství, jednotku i gramy na řádku; zavření panelu není potvrzení úspěšného zápisu. Pro smazání zvolte **Smazat → Smazat záznam? → Smazat**. Podrobné souvislosti má [léčba hypo](lecba-hypo.md).

**Platnost vydání k 17. listopadu 2026:** majitel hlásí instalaci APK 1.42.0+56 dne 1. listopadu, 1.43.0+57 dne 4. listopadu, 1.46.0+60 dne 12. listopadu (přes 1.44.0+58; 1.45.0+59 se neinstalovalo, [doklady instalace](../zmeny/vydani.md#nasazeni-syai-hc-20261112)), 1.46.1+61 dne 16. listopadu a nyní používaného 1.46.2+62 dne 17. listopadu (pokaždé přes předchozí verzi, [doklady](../zmeny/vydani.md#vydani-darovani-20261117)). [Doklady run5/run6](../zmeny/vydani.md#run5-nenasazeno) rozlišují sestavení, nasazení serveru a instalaci. Tyto doklady nenahrazují původní zdrojový přezkum ani nový průchod tímto postupem na telefonu.

## Když seznam nebo změna nevypadají správně

Nejdříve vymažte hledání, zkontrolujte období, filtry a skrytí prostřiků. Chybějící řádek v omezeném místním seznamu neprokazuje smazání na serveru. Stav prázdného deníku také nemá být používán jako důkaz, že načtení proběhlo bez chyby: některé chybové stavy datová vrstva uchová, zatímco tato obrazovka nezobrazuje samostatné chybové vysvětlení.

Po změně účtu staré hledání a jeho síťové odpovědi nesmějí sloužit jako podklad pro nový účet; načítání serverového hledání kontroluje generaci účtu. Pokud jste měnili účet během práce s formulářem, ověřte identitu i výsledek před dalším zápisem.

[Jak Deník skládá seznam a ukládá opravy](../technika/denik-zaznamy.md).

Doklad: `RecordHistoryPage`, `RecordHistoryCubit`, místní DAO a konkrétní synchronizační větve ve [snímku](../zmeny/vydani.md). Návod rozlišuje místní výsledek a potvrzení serveru; úplný interaktivní průchod na telefonu zde proveden nebyl.

## Odpověď „Pizza dávka?“

U rychlé dávky bez prostřiku může detail nabídnout [označení druhé dávky k jídlu](pizza-oznaceni.md). Tato volba se ukládá okamžitě na server, nezávisle na hlavním tlačítku Uložit. Neoznačeno bere odpověď zpět; nemění samotné množství ani čas inzulinu.

## Záznam čeká nebo ho server odmítl

V [panelu Vyžaduje pozornost](synchronizace.md) lze dohledat typ, čas a důvod čekání. Nové uložení opraveného jídla, jehož založení server dosud nezná, vrací odpovídající odmítnutou položku do fronty. Tlačítko Zkusit odeslat znovu obnovuje způsobilé položky fronty, ale neopravuje jejich obsah a neřeší samo každý stav odmítnuté glykémie či dávky.


Při opravě množství se stejnou jednotkou se historické živiny přepočítají poměrem porcí. Změna jednotky může vyžadovat nový dopočet; pokud pro něj chybí podklad, údaje zůstanou neznámé. Podrobnosti: [výživa a záznamy](../technika/vyziva-a-zaznamy.md).

[Kontrola možného dvojího zápisu ručně a z pera](dvoji-zapis-davky.md) vysvětluje podobnost záznamů, výslovné rozhodnutí a zachování nevyřešených dvojic.


Při rychlém přepínání filtrů se mohou překrýt načítání a dočasně se ukázat starší výsledek. Zkontrolujte zvolené období a obnovte seznam tažením. Tento stav sám neprokazuje změnu nebo smazání dat na serveru. [Podrobnosti načítání](../technika/denik-cubit.md).
