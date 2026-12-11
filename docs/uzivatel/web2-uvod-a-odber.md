# Úvod, galerie a odběr novinek v připravovaném webu 2

[Uživatelská příručka](README.md) · [Orientace ve webu 2](web2-pruvodce.md) · [Technický kontext](../technika/web2-uvod.md) · [Kontakt a stavové stránky](web2-kontakt-a-stavy.md)

Úvod webu 2 vás vede k tomu, co GlucoBite umí, co potřebuje a kde pokračovat. Zdrojový kód GlucoBite je na GitHubu (repozitáře `glucobite` a `glucobite-garmin`). Informace o rodičovské verzi nebo novém vydání ověřujte podle skutečně doloženého stavu; rodičovská verze zatím neexistuje.

## Jak začít podle svého zájmu

Hlavní tlačítko **Více o aplikaci** otevře vysvětlení systému (`/co-to-je`), **Co všechno umí** úplný seznam funkcí (`/co-umi`) a třetí tlačítko video na úvodu. Blok **Je to pro vás? Ve 30 vteřinách** odpoví přímo na úvodu: kdy se aplikace hodí, kdy zatím ne a co to není. Šest karet vedle videa nemá každá vlastní odkaz; tlačítka pod nimi vedou na osm hlavních oblastí a na úplný seznam funkcí. Milníky ukazují cestu, ne uložené dokončení instalace.

V kapitole **Jak můžete mít GlucoBite i vy? Cesta a cena** jsou milníky se zaokrouhlenými náklady a tlačítka **Návody krok za krokem** a **Licence**. Samostatná stránka Je to pro mě už není; její obsah je na úvodu a na `/co-to-je`. Rodiče najdou samostatnou stránku `/pro-rodice`; rodičovská verze zůstává plán. Krátký příběh má vedle figury tři věty a tlačítko na celý příběh. Licence kódu je AGPL-3.0-or-later (hodinky GPL-3.0-or-later), jak ji uvádí stránka O projektu.

## Nápady do budoucna a hlasování

Na stránce **O projektu** v části **Nápady na rozšíření do budoucna** najdete, co by GlucoBite mohl jednou umět: tři hlavní nápady (GlucoBite Lite bez vlastního serveru, webové rozhraní na počítači a přesnější aktivní inzulin podle velikosti dávky) a sedmnáct menších. Jsou to nápady, ne sliby. Tabulka u GlucoBite Lite je označená jako návrh a nic z ní zatím neplatí.

U každého nápadu můžete kliknout na **👍 Chci to dřív**. Vybrat můžete až 3 nápady a dalším kliknutím výběr zrušíte. Hlas je podle stránky orientační zájem o pořadí, ne termín. Podle kódu webu se do databáze webu ukládá jen počet hlasů u každého nápadu, nic o vás: žádný účet ani cookie. Adresa IP slouží jen k omezení rychlého klikání a do databáze se nezapisuje. Váš výběr si pamatuje jen váš prohlížeč (místní úložiště). Když ho vymažete nebo přijdete z jiného prohlížeče, web vaše dřívější hlasy nepozná. Při rychlém klikání web napíše „Klikáte moc rychle. Zkuste to prosím za chvilku.“

Když místo tlačítek vidíte **Hlasování připravuji.**, hlasování se nenačetlo nebo na této adrese neběží. Co chcete nejdřív, můžete napsat na fórum do sekce **Nápady** nebo tlačítkem **Napsat nápad** e-mailem. Darování dat pro výzkum zůstává prioritou a nehlasuje se o něm. Popis odpovídá kódu webu z 1. 12. 2026; jestli hlasování na veřejném webu už běží, tato stránka neověřuje.

## Jak používat ukázky

Pokud jsou obrázky k dispozici, náhledové tlačítko je může otevřít ve větším nativním dialogu. Křížek jej zavře, stejně jako kliknutí do prázdné části dialogu. Klik na samotný obrázek jej podle vlastní obsluhy nezavírá. Chování klávesnice a fokusu zatím tímto přezkumem v prohlížeči prověřené není.

Šablona rozlišuje ilustraci a skutečný snímek popiskem. Současné styly jej však na hlavním úvodu při šířce do 600 px skrývají, takže v úzkém zobrazení nemusí být označení viditelné. Tento vztah byl ověřený ze zdroje, nikoli na skutečném telefonu. Skutečná fotografie nebo snímek není příslib stejného výsledku u vás. Galerie souvislostí ukazuje příklady, ne doporučení dávky. Tato dokumentace při kontrole neotevírala ani nepřebírala skutečné zdravotní snímky.

## Jak probíhá odběr

V náhledu nového webu je místo místního formuláře odkaz na odběr živého webu. V produkční větvi se formulář zobrazí jen při splněných sestavovacích přepínačích a přítomném veřejném klíči ochrany. Zobrazený formulář ještě neprokazuje, že je povolené také serverové přijímání.

1. Vyplňte e-mail a přečtěte podmínky a odkaz na webové soukromí.
2. Pro odběr je potřeba zaškrtnout souhlas a získat ověření ochrany proti robotům.
3. Po načtení vlastní obsluhy se zpřístupní tlačítko. Během odesílání ukazuje **Odesílám…**.
4. Po přijetí žádosti zkontrolujte schránku včetně nevyžádané pošty. Přijatá žádost sama není dokončené potvrzení adresy.

Formulář je určený jen pro e-mail k novinkám, nikoli pro zdravotní záznamy. Kontaktní odkaz otevře poštovního klienta; samotná stránka zprávu kontaktní osobě neodesílá.

## Co dělat podle výsledku

| Co se zobrazí | Další krok |
|---|---|
| Kontrola e-mailu | Opravte adresu; neplatné pole se zaostří. |
| Potřeba souhlasu | Přečtěte text a zaškrtněte jej jen pokud s odběrem souhlasíte. |
| Ověření se nepovedlo | Vyčkejte na nové ověření ochrany. |
| Ochranu se nepodařilo načíst | Obnovte stránku nebo prověřte blokování obsahu; případně použijte kontakt. |
| Příliš mnoho pokusů | Nepokračujte rychlým opakováním; text žádá pozdější pokus. |
| Vyčerpaný limit nebo odmítnuté doručení | Použijte konkrétní vysvětlení ve zprávě, případně kontakt. |
| Nelze ověřit, zda přihlášení prošlo | Nejprve za několik minut zkontrolujte schránku; okamžité opakování může vytvořit další pokus. |
| Odběr ještě není spuštěný | Použijte uvedený kontakt nebo se vraťte později. |

Skript po pokusu obnoví tlačítko a vyžádá nové ověření. Neodesílá žádost automaticky znovu. Časový limit prohlížeče neznamená jisté zrušení již přijaté žádosti. Pevná stránka **Potvrzeno** či **Odhlášeno** není samostatnou kontrolou vašeho stavu; [její význam](web2-kontakt-a-stavy.md) je vysvětlený odděleně.

Datové přepínače a výběr ukázek prošly izolovanými kontrolami. Shodné klientské skripty mají dřívější důkazy s náhradami prostředí, které se znovu nezapočítávají. Nový skutečný prohlížeč, čtečka a poskytovatel odběru se v této sadě neprověřovaly. [Aktuální změna úvodu](../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023) a [důkazy nezměněných skriptů](../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).
