# Dohledové centrum

[Hlavní rozcestník](../README.md) · [Uživatelská příručka telefonu](../uzivatel/README.md) · [Technická příručka](../technika/README.md)

Dohled je samostatná webová aplikace pro správce GlucoBite. Ukazuje provozní stav serveru, tok dat, stav aplikací pacientů, modelů, účtů, souhlasů, studie a chyb. Není to rodinný přístup k deníku ani náhrada alarmů telefonu. Přístup vyžaduje administrátorský účet a dostupnost správně nastavené instance dohledu.

Začněte [přihlášením, ovládáním a významem stavů](ovladani.md). Devět ploch hlavní navigace má vlastní příručku:

| Stránka | Co v ní zjistíte |
|---|---|
| [Přehled](prehled.md) | Stav základních služeb, účty, modely a stínové výpočty. |
| [Pacienti](pacienti.md) | Příchod CGM, hlášení telefonu, noční mezery, oprávnění, zdroje a verze. |
| [Systém](system.md) | Tok dat, provozní hlídač, zálohy, certifikát, úklid a testové potvrzenky. |
| [Modely](modely.md) | Vývojové brány, původ evidence a běh Modelu A. |
| [Chyby appky](chyby.md) | Chybové události a stav obou kanálů sběru. |
| [Potraviny](potraviny.md) | Nenalezené kódy a dotazy, četnost a nedostupné odpovědi OFF. |
| [Účty a souhlasy](ucty-a-souhlasy.md) | Rozhodnutí uživatelů, úplnost textů a čekající obnovení. |
| [Studie](studie.md) | Metadata pozvánek a tempo registrací. |
| [Provenance](provenance.md) | Původ, verze a rozhodný čas odpovědi. |

Výpočty MAE, dostupnosti, pokrytí intervalu a agregace vysvětluje samostatná [karta modelových metrik](metriky-modelu.md). Tyto návody popisují stránky; úplná technická reference včetně provozního hlídače se zpracovává samostatně.

Doložené rozhraní slouží převážně ke čtení. Nemá obecný editor pacientských dat, tlačítko zapnutí výzkumného modelu ani potvrzení odborné vhodnosti jeho výsledků. Přihlášení, odhlášení a audit přístupů vytvářejí provozní zápisy. Kopírování příkazu jej nespouští; stažení CSV a PNG vytváří soubor v prohlížeči.

Ověření této části zatím vychází z registrace stránek, šablon, klienta a backendových bran. Skutečná instance nebyla při dokumentování otevřena a její účty ani pacientská data nebyly čteny. [Platnost podkladů](../zmeny/vydani.md).

Technické souvislosti a přesné meze kontroly odpovědí vysvětluje [API klient dohledu](../technika/dohled-api-klient.md).

Celý [webový průchod](../technika/dohled-web.md) propojuje přihlášení a všech devět stránek. Pro správce je připravena [diagnostika přístupu a připravenosti](../provoz/dohled-pristup-a-pripravenost.md), která rozlišuje odpovídající web, dostupný backend a doručená upozornění.

- [Katalog provozních upozornění](upozorneni.md) — všech 17 statických skupin, pacienti, APK a společné změny chyb.
