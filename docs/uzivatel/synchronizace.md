# Když záznam čeká na odeslání

[Uživatelská příručka](README.md) · [Deník](denik.md) · [Účet a data](ucet-a-data.md) · [Jak funguje fronta](../technika/fronta-a-opakovani.md)

Telefon může uložit jídlo nebo dávku místně ještě před odesláním na server. **Uloženo**, **odesláno** a **přiřazeno k jídlu** proto nemusí nastat současně. Při čekání nejprve ověřte, že záznam v telefonu existuje a má správný čas i obsah. Stejnou dávku nebo jídlo nezakládejte znovu jen kvůli zpožděné synchronizaci.

Platnost: současný mobilní zdroj podle [evidence vydání](../zmeny/vydani.md). Vlastník: mobilní synchronizace. Návod vychází z implementace panelu a fronty; přesný rozsah izolovaných kontrol a jejich hranice popisuje [ověření dokumentace](../vyvoj/overeni-dokumentace.md). Skutečný průchod na telefonu a síťový přenos zde nebyly provedeny.

## Co říká horní ukazatel

| Podoba | Význam |
|---|---|
| Rotující synchronizační ikona | Právě běží cyklus. V této větvi hlavního ukazatele se varovná ikona dočasně nevykresluje. |
| Odznak s počtem čekajících | Místní fronta má aktivní položky. Počet vychází z omezeného seznamu, běžně nejvýše 50; není úplným počtem všech dat telefonu. |
| Čas poslední synchronizace | Poslední dokončený cyklus. Mohl být částečný; čas sám nepotvrzuje úplné odeslání. |
| Varovná ikona s vykřičníkem | Některé položky vyžadují pozornost. Klepnutím otevřete podrobnosti. |

V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) klepnutí na odznak synchronizace vpravo nahoře na Přehledu synchronizaci nespustí, ale otevře panel **Synchronizace**. Ten ukáže **Poslední synchronizace: …** a větu **✓ Vše odesláno — v telefonu nic nečeká.**, nebo větu s počty čekajících záznamů, například **Čeká na odeslání: 2 jídla, 1 dávka. Nic se nemaže, aplikace to zkouší dál.** Když aplikace nezjistí, co čeká, napíše **Nepodařilo se zjistit, co čeká na odeslání. Zkuste odeslat znovu.** Tlačítko **Zkusit odeslat znovu** v tomto panelu spustí běžnou synchronizaci (během ní ukazuje **Odesílám…**); panel nic nemaže. **Zkusit odeslat znovu** uvnitř panelu pozornosti je samostatná akce se stejným názvem, která navíc obnovuje způsobilé dříve odmítnuté položky fronty.

## Otevřít a vyřešit „Vyžaduje pozornost“

1. Klepněte na varovnou ikonu v horním ukazateli.
2. Přečtěte souhrnnou kategorii a konkrétní důvod. Panel uvádí i čas záznamu a u jídla jeho název, pokud je dohledá. Vypíše nejvýše pět podrobností a počet dalších.
3. Použijte nabízený vstup do katalogu nebo historie. U jídla/dávky ověřte správný záznam podle času; u přiřazení zkontrolujte také cílové jídlo.
4. Opravte skutečnou chybu záznamu, pokud existuje. U odmítnutého založení jídla jeho nové uložení v Deníku vrátí odpovídající položku do fronty.
5. Pokud je další pokus vhodný, v panelu zvolte **Zkusit odeslat znovu** a přečtěte závěrečnou hlášku. Potom znovu ověřte stav záznamu a ikony.

Podrobné řádky pocházejí z jedné místní fronty. Souhrnné počty odmítnutých glykémií a dávek mají také vlastní zdroje; nemusí pro ně vzniknout samostatný detail v seznamu pěti položek. Chybějící podrobnost proto není důkaz, že daný odmítnutý záznam zmizel.

## Důvody čekání a další krok

| Vysvětlení panelu | Co zkontrolovat |
|---|---|
| Server jídlo nepřijal | Otevřete dané jídlo v Deníku, ověřte údaje a uložte opravu. Přiřazení dávky čeká na jeho úspěšné odeslání. |
| Jídlo nebo dávka ještě neodešly | Zachovejte záznam a připojení; nejprve musí odejít obě strany vazby. Nový pokus může pomoci po obnovení spojení. |
| Server dávku nepřijal | Otevřete dávku v Deníku a posuďte správnost záznamu. Samotné opakování nezmění neplatný obsah. |
| Telefon nezná číslo dávky na serveru | Aplikace má vlastní dohledání podle identifikátoru. Probíhá s časovým omezením; nejde automaticky o ztracenou dávku. |
| Server dávku jako aktivní záznam nemá | Místní dávka zůstává, aplikace ji touto větví sama nenaváže. Panel doporučuje předat problém správci. Nepřepisujte svou historii podle domněnky. |
| Cílové jídlo bylo smazáno v telefonu | V Deníku otevřete dávku a zvolte správné existující jídlo, pokud k němu skutečně patří. |
| Výpadek spojení nebo serveru | Jde o přechodnou překážku. Záznamy mohou čekat s prodlužující se pauzou mezi pokusy. |
| Server záznam odmítl, například chyba 422 | Kód je informace o odmítnutí, nikoli diagnóza konkrétního chybného pole. Kontrolujte příslušný záznam a jeho vysvětlení. |
| Důvod nevíme | Aplikace příčinu nezaznamenala nebo ji neumí přeložit. Nezaměňujte tento stav za úspěch nebo nulový počet. |

Čekající přiřazení dávky se začne nabízet v panelu, když je **starší než dvě hodiny**. Obrazovka obnovuje časovou hranici po patnácti minutách a při návratu aplikace do popředí; nejde o přesně načasované upozornění v okamžiku dvou hodin. Jiné dlouhodobě chybující položky mají vlastní sedmidenní pravidlo. Výslovně pozastavené položky se zobrazují i bez čekání na tyto meze.

## Co udělá „Zkusit odeslat znovu“

Akce vrátí způsobilé pozastavené položky místní fronty do aktivního stavu a odstraní jejich čekací pauzu. Jejich obsah přitom neopravuje. Rozdíly katalogu čekající na volbu mezi telefonem a serverem se takto neřeší; mají vlastní postup v [katalogu](potraviny-a-katalog.md).

Nejprve se zobrazí **Odesílám znovu…**, potom výsledek:

| Hláška | Jak ji číst |
|---|---|
| Synchronizace už běží | Další samostatný cyklus se nerozběhl. Počkejte na současný a znovu zkontrolujte ikonu. |
| Jsi offline. Vráceno do fronty: … | Obnovení položek už mohlo proběhnout; síťový přenos čeká na spojení. |
| Odesláno: … | Počet sledovaných obnovených položek a vazeb, které nejsou v následném načteném výřezu fronty. Není to součet všech přenesených glykémií, jídel a dávek. |
| Stále blokováno: … | Některé položky zůstaly pozastavené nebo byly znovu odmítnuty. Hláška uvádí první důvod, ne seznam všech důvodů. |
| Čeká: … | Některé aktivní vazby dávka–jídlo čekají dál. Mohou potřebovat nejprve odeslání rodičovského záznamu. |
| Nic dalšího nevisí | V tomto omezeném souhrnu nejsou blokované položky ani aktivní vazby. **Není to potvrzení, že je prázdná každá fronta a dokončena každá doména.** |
| Synchronizace se teď nepovedla | Cyklus skončil chybou. Část operací mohla uspět před ní; nejprve ověřte záznamy a potom opakujte přenos. |

Souhrn čte nejvýše 2 000 položek. U větší fronty může „Odesláno“ zahrnout i sledované ID, které pouze leží mimo tento výřez. Rozhodující je proto také konkrétní stav záznamu, nikoli samotná krátká hláška. Retry není příkaz k novému podání inzulinu ani k hromadnému smazání historie.

Počet odmítnutých dávek či glykémií mimo společnou frontu nemusí toto tlačítko vynulovat: jejich obsah a doménový stav se řeší příslušným editorem a synchronizační větví. Přehled těchto rozdílů najdete v [technické kapitole](../technika/fronta-a-opakovani.md).

Pokud katalog čeká na vaše rozhodnutí, otevřete [postup pro obnovení a rozdíly předloh](katalog-jidel.md). Volba Platí telefon zařadí úpravu k odeslání; potvrzení dialogu samo nedokládá shodu se serverem.

## Vzít odmítnutou glykémii na vědomí

Pokud server některou glykémii trvale odmítl, otevřete ikonu pozornosti v horní liště. U dosud nepotvrzených odmítnutých glykémií se zobrazí **Beru na vědomí**. Nejdříve zkontrolujte příslušný záznam; potom lze touto volbou skrýt upozornění pro právě uvedená odmítnutí.

Záznam zůstává v telefonu a na server se tím znovu neodešle. Potvrzení nemění hodnotu, datum ani důvod odmítnutí. Nové odmítnutí s novou identitou se může znovu ukázat. Ostatní nevyřízené položky a odmítnuté dávky volba neřeší, takže ikona může zůstat.

Potvrzení je místní pro tento účet a telefon. Při změně účtu se uklízí. Pokud se upozornění po opětovném otevření vrátí, může jít také o neuložené potvrzení; současná obrazovka nemá samostatnou uživatelskou zprávu pro každou chybu tohoto úložiště. Zmizení ikony není důkazem, že byla glykémie přijata serverem.

[Význam potvrzení a jeho omezení](../technika/glykemie-uloziste-a-odmitnuti.md).

## Zpráva o léčbě smazané na jiném zařízení

Historie může obsahovat „Záznam léčby hypa byl smazán jinde“. Znamená to, že tato synchronizační větev odstranila také místní kopii záznamu, který server už nemá. Zpráva vzniká jen při konfliktu, kdy telefon odesílal vlastní změnu toho záznamu a server ho mezitím smazal. Když smazání z jiného zařízení přijde běžnou synchronizací, záznam z telefonu zmizí bez této zprávy. Text může uvádět místní čas a známé gramy zaokrouhlené na celé číslo. Samotná zpráva neznamená nové podání léčby ani automatickou obnovu záznamu. Ověřte, zda odstranění odpovídá vaší skutečné historii. Zápis vysvětlení může selhat i po odstranění, takže nepřítomnost zprávy není důkazem, že řádek zůstal.

[Jak telefon potvrzuje různé druhy zápisů](../technika/synchronizacni-sluzba.md) vysvětluje také rozdíl mezi posledním pokusem,dokončením a plným úspěchem. Samotný čas dokončené synchronizace neprokazuje obsahovou shodu všech záznamů ani příchod čerstvé glykémie.
