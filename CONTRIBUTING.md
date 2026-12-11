# Přispívání do GlucoBite

Děkujeme za zájem. GlucoBite je aplikace ve vývoji. Sestavujete si ji a používáte na vlastní odpovědnost. Projekt vede jeden autor. Dokumentace a kód jsou v oddělených repozitářích a do každého se přispívá jinak.

## Tento repozitář dokumentace

Do repozitáře dokumentace se pull requesty ani hlášení (issues) nepřijímají. Chybu nebo nepřesnost v dokumentaci pošlete e-mailem na [lukas@glucobite.app](mailto:lukas@glucobite.app). Uveďte název stránky a co v ní nesedí. Opravu autor zapracuje sám.

## Kód aplikace, serveru a hodinek

Kód mobilní aplikace, serveru, dohledového centra a instalace serveru je v repozitáři [glucobite/glucobite](https://github.com/glucobite/glucobite), widget a ciferník pro hodinky Garmin v repozitáři [glucobite/glucobite-garmin](https://github.com/glucobite/glucobite-garmin). Závazná pravidla jsou v souboru [CONTRIBUTING.md repozitáře kódu](https://github.com/glucobite/glucobite/blob/main/CONTRIBUTING.md). Stručně:

- Otázky a nápady patří do [Discussions](https://github.com/glucobite/glucobite/discussions).
- Potvrzené chyby aplikace, serveru a dohledového centra hlaste v [Issues repozitáře glucobite](https://github.com/glucobite/glucobite/issues), chyby widgetu a ciferníku pro hodinky Garmin v [Issues repozitáře glucobite-garmin](https://github.com/glucobite/glucobite-garmin/issues). Oba repozitáře mají pro hlášení formuláře.
- Změnu pošlete jako pull request z vlastního forku proti větvi `main`.
- Každý commit musí mít podpis DCO (`git commit -s`).
- Oprava chyby má test, který bez opravy spadne a s opravou projde.
- Přijatou změnu správce převezme do projektu a do veřejného repozitáře se vrátí dalším exportem. Pull request se pak zavře se stavem „Closed“ a odkazem na export; autorství zůstává zachované (`Co-authored-by`).
- Změny výpočtů, alarmů a textů upozornění potřebují výslovný souhlas správce.

## Co nikam neposílejte

- Než chybu nahlásíte, podívejte se do [známých problémů](ZNAME-PROBLEMY.md).
- **Neposílejte skutečná zdravotní data**, snímky s vašimi hodnotami, přístupové údaje, tokeny ani obsah souboru `.env`. Pokud je potřebujete ukázat, nahraďte je vymyšlenými hodnotami.
- Zranitelnosti hlaste soukromě podle [SECURITY.md](SECURITY.md), nikdy ve veřejném hlášení.
