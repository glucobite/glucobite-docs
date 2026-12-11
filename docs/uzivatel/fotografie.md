# Fotografie jídel

[Katalog](katalog-jidel.md) · [Detail předlohy](detail-jidla.md) · [Výskyt jídla](vyskyt-jidla.md) · [Synchronizace](synchronizace.md)

Fotografie pomáhá poznat jídlo v katalogu a u jeho konzumací. Přidání obrázku v detailu katalogu samo neodhaduje sacharidy ani nezapisuje snědené jídlo. Fotografický dotaz do [asistenta katalogu](asistent-katalogu.md) je samostatný postup.

## Přidat nebo vyměnit obrázek

1. Otevřete **Menu → Katalog jídel** a klepněte na předlohu.
2. V detailu klepněte na fotografii nebo její zástupné místo.
3. Vyberte **Vyfotit** nebo **Z galerie** a dokončete systémový výběr. Případné oprávnění fotoaparátu řeší telefon.
4. Po návratu ověřte, že se v detailu ukázal správný obrázek. Výběr není součástí tlačítka pro uložení názvu a živin.
5. Ověřte [synchronizaci](synchronizace.md), pokud má být fotografie dostupná také na serveru a jiném zařízení.

Zrušení výběru ponechá předchozí obrázek. Aplikace systémovému výběru předává požadavek na rozměry do 1 280 × 1 280 pixelů a kvalitu 85; vlastní zpracování záleží na platformě. Místní obrázek se může zobrazit dříve, než je odeslaný.

Při výměně se starý místní soubor odstraňuje před dokončením nové kopie. Jestliže se objeví chyba, zkontrolujte detail: předchozí obrázek už nemusí být dostupný. V takovém případě lze po vyřešení příčiny znovu vybrat správnou fotografii. Zobrazení nového obrázku samo nepotvrzuje úspěšné uložení požadavku k přenosu.

## Co se odesílá

Fotografie katalogu čeká na serverový identifikátor předlohy. Až se předloha odešle, může následovat obrázek. Nedostupné připojení či dočasná chyba obvykle ponechá fotografický požadavek pro další synchronizaci. Serverová podpora je volitelná podle konfigurace.

Telefon před uploadem odmítne soubor větší než **10 MiB**. Server katalogové fotografie přijímá JPEG, PNG a WebP, kontroluje obsah a převádí obrázek na WebP s delší stranou nejvýše 1 024 pixelů. Příliš velký, nepodporovaný obrázek nebo neexistující cílové jídlo může ukončit konkrétní čekající přenos; samotná předloha se tím nemaže.

Při chybě není vhodné rychle střídat více obrázků: pozdější výměna může zasáhnout do souběžně zpracovávané fronty. Po dokončení pokusu znovu ověřte konkrétní fotografii, nikoli pouze souhrn synchronizace. Její obecné OK nemusí dokazovat přijetí každého obrázku.

## Fotografie u historického jídla

Při úspěšném odeslání nové konzumace může aplikace připojit právě dostupnou fotografii její katalogové předlohy. Samostatnou fotografii události potom ukládá server a telefon ji může stáhnout do cache. Pozdější výměna katalogové fotografie není příkazem přepsat všechny historické obrázky.

Fronta konzumace uchovává cestu k souboru, nikoli novou kopii obrázku. Pokud obrázek před dokončením přenosu vyměníte nebo odstraníte, čekající cesta může přestat existovat a přenos se ukončí. Fotografie proto není zaručený neměnný snímek podoby jídla v okamžiku zápisu.

[Detail výskytu](vyskyt-jidla.md) dává přednost již stažené fotografii konzumace. Když ji nenajde, může ukázat současnou fotografii katalogu. Vždy proto zkontrolujte také název, čas a porci. Stejný obrázek u různých výskytů neprokazuje, že byly samostatně vyfotografované.

## Když obrázek chybí nebo zůstává starý

Chybějící fotografie neznamená chybějící záznam jídla. Zkontrolujte správné přihlášení, samotnou předlohu či konzumaci a synchronizaci. Na novém telefonu se vracejí jen obrázky, které se skutečně dostaly na server a k nimž dorazily odpovídající záznamy.

Existující místní cache se nyní průběžně neporovnává s novější serverovou fotografií. Obrázek změněný jinde proto může zůstat starší, i když už přišla nová data předlohy. Pouhé nové otevření stránky není zárukou stažení nového obrázku. Rozdíl před nahlášením popište podle konkrétního jídla a zařízení; samotnou fotografii nepoužívejte jako jediný identifikátor.

## Odebrat fotografii

V nabídce fotografie zvolte **Odebrat foto**. Stejnou akci může spustit dlouhé podržení existující fotografie přímo v detailu, bez dalšího potvrzovacího dialogu. Místní fotografie se odstraní a aplikace se pokusí zařadit odstranění serverového obrázku katalogu.

Samotná předloha, její živiny a dřívější konzumace zůstávají. Toto není hromadné mazání fotografií všech historických událostí. Pokud registrace požadavku selže, zmizení z telefonu nemusí znamenat odstranění na serveru. Při místní chybě může navíc zůstat soubor nebo jeho staré mapování; ověřte výsledek v detailu.

## Změna telefonu nebo účtu

Při odhlášení či změně účtu se aplikace pokouší místní fotografie, cache a katalogové fotografické fronty uklidit. Tento úklid nemá samostatné uživatelské potvrzení všech dílčích kroků. Dosud neodeslaný obrázek se může ztratit. Před změnou telefonu proto ověřte, že potřebné fotografie skutečně dorazily na server.

Katalogový JSON fotografie neobsahuje. [Export osobních dat](ucet-a-data.md) má odlišný rozsah; samotný export seznamu předloh není zálohou všech médií.

Návod vychází z kódu, volajících obrazovek a 160 izolovaných kontrol fotografických služeb. Nový průchod skutečným telefonem, pickerem a přenosem fotografií nebyl dokumentátorem proveden. [Technické souvislosti](../technika/fotografie-mobil.md), [serverové úložiště](../technika/soubory-a-fotografie.md) a [platnost vydání](../zmeny/vydani.md) vymezují podrobnosti.
