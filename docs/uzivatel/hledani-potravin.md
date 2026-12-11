# Hledání potravin podle názvu

[Uživatelská příručka](README.md) · [Potraviny a osobní katalog](potraviny-a-katalog.md) · [Karta potraviny](karta-potraviny.md)

Vlastník: mobil / potraviny. Postup vychází z aktuálního dokumentovaného kódu a oddělených izolovaných kontrol; skutečné ovládání na telefonu zde nebylo znovu provedeno. Platnost konkrétních sestavení určuje [evidence vydání](../zmeny/vydani.md). Starší backend nemusí posílat novější příznaky neúplného hledání.

Hledání podle názvu pomáhá najít výživové údaje veřejné potraviny. Spojuje kopie uložené v telefonu s výsledky serveru. Nalezením se ještě nezaznamená jídlo, nezmění osobní recept a nepodá inzulin. Další akci vybíráte až v kartě potraviny.

## Kudy se k hledání dostanete

V [rychlém přidání](rychle-pridani.md) zvolte **Hledat v DB**. Obrazovku lze otevřít také tlačítkem **Hledat v databázi potravin**, které nabízí prázdný osobní katalog nebo jeho prázdný výsledek po filtrování. Vyhledávací pole osobního katalogu samo filtruje vaše jídla; do veřejné databáze vede uvedené samostatné tlačítko.

Po otevření se zaměří pole **Hledat potravinu…**. Pokud telefon obsahuje uložené kopie, objeví se **Nedávné**. Jde nejvýše o deset naposledy uložených potravin, nikoli o deset naposledy snědených jídel. Pokud nic uložené není, objeví se úvodní nápověda.

## Vyhledejte a vyberte potravinu

1. Napište alespoň dva znaky názvu. Po přibližně půlsekundové pauze od poslední změny aplikace zahájí hledání. Průběh značí úzký vodorovný indikátor.
2. Zkontrolujte konkrétní výrobek, značku a zdroj. Řádek obsahuje název, ikonu zdroje, dostupné sacharidy v gramech na 100 g a písmeno A, B nebo C, případně jiný dodaný štítek. Sacharidy v seznamu jsou zaokrouhlené na jedno desetinné místo.
3. Klepněte na požadovanou položku. Výrobek s čárovým kódem se před otevřením karty podle možností znovu ověří. U potraviny bez kódu se karta otevře přímo.
4. V [kartě potraviny](karta-potraviny.md) ověřte zdroj, případné datum místní kopie a gramáž či porci. Teprve zde lze zvolit další akci, například zaznamenání jídla nebo uložení do katalogu.
5. Po dokončení karty se výsledek vrátí volající obrazovce. Pokud bylo jídlo zaznamenáno, navazující nabídku výpočtu dávky řídí rychlé přidání nebo katalog; samotný seznam ji nevytváří. [Záznam jídla a návrh](jidlo-a-navrh.md) popisuje další kroky.

Zavření karty bez výsledku ponechá hledání otevřené. Křížek v záhlaví vyprázdní text a výsledky. Šipka zpět opustí celou obrazovku.

## Co znamená zdroj a pořadí

Místní shody se řadí před nové serverové položky. Když je na obou místech stejná potravina, serverový údaj nahradí místní na jeho pozici. Výrobky se rozlišují kódem; u položky bez kódu se používá zdroj a název. Stejný název proto může být v seznamu vícekrát, například u různých balení nebo zdrojů.

Řádek **Zdroje:** na spodku obrazovky shrnuje použité cesty, například cache a zdroje hlášené serverem. Není přesnou zárukou původu každého viditelného řádku. Může obsahovat opakované označení nebo cache i tehdy, když místní hodnoty následně nahradil server.

Výsledky mohou zahrnovat výrobky Open Food Facts, obecné tabulkové potraviny BLS, položky základního katalogu a doplněk USDA podle konfigurace serveru. BLS bez značky se označuje **Obecná tabulka (BLS)**. [Datové zdroje a jejich meze](../technika/potraviny-server.md) vysvětlují jejich rozdíly. Úvodní nápověda aplikace zmiňuje pouze Open Food Facts a hodnoty z obalu; tento text nepokrývá všechny skutečné zdroje hledání.

Barvy písmenných štítků jsou A zelená, B modrá a C šedá. Neznámý štítek je oranžový. Štítek popisuje klasifikaci přijatých dat; neznamená, že GlucoBite nezávisle ověřil složení konkrétní porce. Hodnota na 100 g není množství sacharidů ve vaší právě zvolené porci.

## Bez spojení a při chybě

| Co vidíte | Co to znamená a jak pokračovat |
|---|---|
| Bez spojení — ukazuji jen hodnoty uložené v telefonu. | Pro tento dotaz se použily místní kopie. Jejich datum se přenáší do karty. Telefon nemusí obsahovat hledaný výrobek. |
| Server nedostupný — ukazuji jen hodnoty uložené v telefonu (…) | Síťový klient ohlásil chybu. Seznam vznikl z místního hledání; údaj v závorkách je druh technické chyby. |
| Příliš mnoho hledání najednou — zkuste to za minutu. | Server pro tento požadavek nepovolil další externí hledání. Vyčkejte a zadejte dotaz znovu. Viditelné místní nebo jiné dílčí výsledky zůstávají použitelné jako podklady k následné kontrole; seznam může být neúplný. |
| Databáze potravin je teď nedostupná — zkuste to za chvíli | Backend přiznal nedostupný zdroj hledání. S prázdným seznamem nejde o potvrzení nenalezeného výrobku; vyčkejte a zkuste dotaz znovu. Jsou-li položky viditelné, seznam může být neúplný. |
| Žádné výsledky pro zadaný dotaz | Zvolená cesta nevrátila položky. Zkuste konkrétnější nebo kratší název; při výpadku vyčkejte na spojení. Tato zpráva nedokazuje, že potravina neexistuje. |
| Výrobek s kódem teď nejde ověřit | Server a telefon neposkytly použitelný údaj podle kódu, případně byl původní výsledek označen k novému ověření. Aplikace může otevření odmítnout; zkuste později [skenování](skenovani-potravin.md). |
| Chyba a zároveň starý seznam | Při jiném selhání, například ukládání do telefonu, může zůstat předchozí seznam. Nespoléhejte na to, že odpovídá právě napsanému dotazu. Hledání opusťte a otevřete znovu. |

Při klepnutí na výrobek může dočasná nedostupnost služby vést k otevření použitelné místní kopie. Pokud žádná kopie podle kódu není a původní položka není označena k novému ověření, současný kód může otevřít i původní výsledek hledání. To není nové ověření složení na serveru. Textové hledání má vlastní zprávu o nedostupné databázi z odpovědi backendu; její podmínky se liší od odmítnutí skenu kódu.

## Současná omezení ovládání

Při rychlém střídání dotazů může pomalejší stará odpověď přepsat novou, včetně vysvětlení nedostupnosti. Vymazání pole křížkem nezruší již čekající hledání. Při nesouladu názvu dotazu a seznamu obrazovku znovu otevřete a zadejte dotaz znovu. Indikátor načítání se při souběhu může vypnout před dokončením všech požadavků. Zkrácení dotazu pod dva znaky může ponechat předchozí zprávu o nedostupnosti.

Na položku klepněte jednou a vyčkejte. Obsluha nemá ochranu proti několika současným otevřením. Také položka bez kódu, kterou server označil k novému ověření, může v současné implementaci otevřít kartu přímo; samotné otevření karty proto nepovažujte za důkaz provedené kontroly.

Příčiny, přesné podmínky a rozsah ověření jsou v [technickém průchodu](../technika/hledani-potravin-mobil.md). Tato omezení byla zdokumentována; aplikace se v rámci tvorby příručky nemění.

Sekce Nedávné může ukázat stejnou bezkódovou potravinu opakovaně: každé uložení z hledání může vytvořit další místní kopii. Vlastní textové výsledky shodné položky slučují. Tato cache se při běžném přepnutí účtu zachovává; není osobním deníkem jídel. [Podrobnosti místního úložiště](../technika/cache-potravin.md).

Podrobnosti o [původu potravin BLS](../technika/bls-katalog.md) vysvětlují obecné hodnoty, nejisté překlady a rozdíl mezi A/B a nezávislým ověřením konkrétního výrobku.
