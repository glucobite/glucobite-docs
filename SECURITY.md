# Bezpečnost

GlucoBite pracuje se zdravotními údaji. Pokud najdete zranitelnost, nahlaste ji prosím **soukromě**, ne ve veřejném hlášení (issue) ani v diskusi.

## Jak nahlásit

- Na GitHubu v repozitáři kódu, záložka **Security → Report a vulnerability**:
  - mobilní aplikace, server, dohledové centrum a instalace serveru: <https://github.com/glucobite/glucobite/security/advisories/new>
  - widget a ciferník pro hodinky Garmin: <https://github.com/glucobite/glucobite-garmin/security/advisories/new>
- Když to nejde, pošlete hlášení e-mailem na [lukas@glucobite.app](mailto:lukas@glucobite.app).
- Nezakládejte veřejné issue ani příspěvek v Discussions.

## Co do hlášení patří

- které součásti se chyba týká (server, dohledové centrum, mobilní aplikace, hodinky) a v jaké verzi;
- jak chybu zopakovat;
- jaký může mít dopad.

Neposílejte skutečná zdravotní data, hesla, tokeny ani obsah souboru `.env`. Nezkoušejte chybu na cizích instalacích ani na datech jiných lidí.

## Co můžete čekat

GlucoBite je malý projekt jednoho autora ve vývoji. Pevnou lhůtu odpovědi neslibujeme, na hlášení odpovíme co nejdříve. Opravu vydáme v nové verzi a uvedeme ji v [přehledu změn](CHANGELOG.md). Podrobnosti o zranitelnosti zveřejníme až po vydání opravy, po domluvě s vámi.

## Podporované verze

Opravy vycházejí jen pro nejnovější verzi každé součásti. Každý provozovatel vlastního serveru odpovídá za jeho aktualizace, zálohy a zabezpečení.

Popis bezpečnostního návrhu najdete v dokumentaci: [Bezpečnost](docs/technika/bezpecnost.md).
