# Ruční ISF a hodnota z historie

[Uživatelská příručka](README.md) · [Karta návrhu](karta-navrhu.md) · [Profil a měření](profil-a-mereni.md)

ISF vyjadřuje citlivost na inzulin; jeho význam a způsob výběru vysvětluje [samostatná kapitola](../medicina/isf.md). Dialog **Ruční ISF × z historie** upozorňuje na rozpor ručně uloženého údaje a výpočtu z historie, který oznámil server. Telefon zde znovu nepočítá procentní práh ani vhodnou dávku. Volbou upravujete profil nebo zapamatování upozornění.

## Kdy se nabídka objeví

Dialog se může otevřít nad hotovým návrhem na kartě jídla, včetně stavu s výzvou k přijetí sacharidů. Potřebuje příslušný údaj z odpovědi serveru a zapnutý příznak zobrazení. Při právě probíhajícím potvrzování hotového návrhu karta nový údaj hlídači nepředává. Již naplánované zobrazení tímto pravidlem samo zrušené není.

Nadpis a ovládací tlačítka se řídí jazykem aplikace. Vysvětlující odstavec může pocházet přímo ze serveru; když chybí, model skládá český náhradní text s oběma hodnotami a případným počtem korekcí. I v anglickém rozhraní proto nemusí být tento odstavec anglicky.

## Co udělají jednotlivé volby

| Volba | Účinek | Co kontrolovat |
|---|---|---|
| **Smazat ruční** | Odešle vymazání ručního ISF z profilu. Výpočet z historie ani záznamy tímto příkazem nemaže. | Po úspěchu se zobrazí **Ruční ISF smazán.** Zkontrolujte skutečný stav profilu a podklady dalšího návrhu. |
| **Upravit** | Zavře dialog a otevře pacientský profil nad kartou. | Hodnotu změňte a uložte podle [návodu profilu](profil-a-mereni.md). Návrat ze stránky sám neznamená, že jste změnu uložili. |
| **Nechat** | Odešle do profilu zapamatování právě porovnávané dvojice; ruční ISF tímto příkazem nemaže. | Po úspěchu se zobrazí **Dobře, ruční ISF nechávám.** Nejde o potvrzení klinické správnosti hodnoty ani vypnutí všech budoucích upozornění. |

Po návratu z **Upravit** karta požádá o nový návrh ze svého posledního požadavku, i když jste v profilu nic nezměnili. Bez předchozího požadavku, po uzavření stavové části nebo během potvrzování tuto obnovu neprovede. Uložení voleb **Smazat ruční** a **Nechat** tento konkrétní hlídač automatickým načtením nového návrhu nenásleduje. Samotný text úspěchu proto neznamená, že zobrazený návrh už používá čerstvě načtený profil.

## Zavření a opakování

Zavřením bez výběru se touto cestou žádná změna profilu neodešle. Stejná dvojice však může zůstat pro tento běh aplikace potlačená stejně jako po zvolení akce: telefon ji označí už před plánovaným otevřením dialogu. Označení tedy není záznamem potvrzené uživatelovy volby.

Paměťové potlačení porovnává dvě hodnoty zobrazené interním formátem na dvě desetinná místa. Drobně odlišné hodnoty mohou sdílet stejný klíč. Registr není trvale uložený ani oddělený podle účtu; nevyvozujte z chybějícího dialogu, že server preference uložil nebo že byl rozpor vyřešen. Serverové zapamatování volby **Nechat** a místní potlačení jsou dvě odlišné vrstvy; [serverová pravidla](../medicina/isf.md) určují, kdy může další odpověď znovu požadovat upozornění.

## Když se volba neuloží

Zachycená chyba ukládací části ukáže **Volbu se nepodařilo uložit — zeptám se znovu příště.** Hlídač odstraní místní označení této dvojice. Dialog se tím neotevře okamžitě; potřebuje další vyhodnocení karty a odpovídající serverový příznak. Po chybě zkontrolujte profil před opakováním: stejná chybová větev zahrnuje také zobrazení úspěchové zprávy, takže chyba sama spolehlivě nerozlišuje neodeslaný požadavek, neznámý výsledek a uloženou změnu s následným problémem zobrazení.

Tento postup popisuje implementované ovládání. Telefonní průchod a snímky pro tento dialog dosud nejsou doložené; [připravené obrazové scénáře](../media/isf-nesouhlas.md) neobsahují hotové snímky. [Individuální reference](../reference/mobile/isf-nesouhlas-dialog.md) uvádí ukládání, životní cyklus a souběh přesněji.
