# Zaznamenat léčbu hypoglykémie

[Rozcestník](../README.md) · [Upozornění](upozorneni.md) · [Deník](denik.md) · [Sacharidy a jejich původ](../medicina/zachranne-sacharidy.md)

Dialog **Léčba hypoglykémie** slouží k evidenci toho, co jste provedli. Otevřete jej přes **+ → Léčba hypo** nebo odpovídající nabídku v aplikaci. Může v titulku ukázat předanou glykémii; samotný titul nezaručuje, že hodnota zůstala aktuální. Zápis nedoručí sacharidy a není potvrzením, že už nízká glykémie odezněla.

## Připravit vlastní položky

V **Menu → Čím léčím hypoglykémii** otevřete **Přidat vlastní položku** nebo jeden z **Návrhů k přidání**. Vyplňte název, pojmenování jednotky a sacharidy na jednu jednotku. Jednotkou může být tableta, kostka, bonbon nebo například **100 ml**; důležité je, co přesně znamená násobení počtem kusů.

**Typ cukru** rozlišuje glukózu, sacharózu, směs a jiné. **Gramáž ověřena na obalu** označuje původ údaje. **Výchozí — nabídne se první** určuje předvybranou položku dialogu; není to doporučení množství.

Při chybějící gramáži lze položku uchovat, ale objeví se **Doplňte gramáž** a aplikace nemá známý přepočet na sacharidy. U neověřené gramáže se ukazuje **Ověřte na obalu**. Návrhy položek mohou obsahovat pouze název nebo orientační hodnotu, proto z jejich existence nevyvozujte ověřené složení konkrétního výrobku.

**Smazat položku** se potvrzuje dialogem. Dřívější události zůstávají se svými uloženými údaji; odstranění katalogové položky samo nemaže historii léčby. Změny katalogu se uchovávají místně a služba se pokouší o jejich přenos na server. Neodeslaná změna se nemá přepsat právě staženou starší verzí.

## Záznam krok za krokem

1. Otevřete **+ → Léčba hypo** nebo odpovídající tlačítko Přehledu. Předaná glykémie v titulku není novým měřením.
2. Zkontrolujte položku katalogu a **Čas**. Hodina více než dvě minuty po současném čase se vztáhne ke včerejšímu kalendářnímu dni; rovnost dvou minut zůstává dnes.
3. Chcete-li přidat poznámku, napište ji před uložením. Pole má nejvýše 200 znaků; okolní mezery se při zápisu odstraní.
4. Pro počet kusů vyberte rychlé **1, 2, 3, 4**, které ukládají ihned, nebo **Jiný počet** a následně **Uložit**. Rychlá čísla jsou ovladače záznamu, nikoli doporučené množství.
5. Pro přímé gramy rozbalte **Mimořádně jiná léčba**, vyplňte údaje a klepněte na **Uložit**. **Zaznamenat bez množství** je samostatná cesta s neznámým množstvím.
6. Po zavření nebo hlášce zkontrolujte událost v [Deníku](denik.md). Chybové hlášení po místním vložení už dokončený zápis samo nevrací zpět; případnou opravu proveďte u existujícího záznamu.

**Zrušit** před zahájením uložení dialog opustí bez nového zápisu touto cestou. Ukládací tlačítka mají během zápisu omezení; změna jiného pole již předaný záznam zpětně neupraví. Ve starší verzi 1.41.0+55 se katalog v otevřeném dialogu sám nepřestaví podle pozdějšího obnovení nabídky; chcete-li načíst novou nabídku, dialog znovu otevřete. Novější zdrojově popsaná verze nabídku po otevření jednou sama obnoví, viz [níže](#obnova-nabidky).

**Platnost vydání k 17. listopadu 2026:** majitel hlásí instalaci APK 1.42.0+56 dne 1. listopadu, 1.43.0+57 dne 4. listopadu, 1.46.0+60 dne 12. listopadu (přes 1.44.0+58; 1.45.0+59 se neinstalovalo, [doklady instalace](../zmeny/vydani.md#nasazeni-syai-hc-20261112)), 1.46.1+61 dne 16. listopadu a nyní používaného 1.46.2+62 dne 17. listopadu (pokaždé přes předchozí verzi, [doklady](../zmeny/vydani.md#vydani-darovani-20261117)). [Doklady run5/run6](../zmeny/vydani.md#run5-nenasazeno) rozlišují sestavení, nasazení serveru a instalaci. Tyto doklady nenahrazují původní zdrojový přezkum ani nový průchod tímto postupem na telefonu.

[Úplný postup přípravy katalogu](katalog-lecby-hypo.md) rozlišuje plný editor a rychlý editor průvodce, předvyplnění gramáže a její ověřovací příznak.

## Zapsat počet, čas a poznámku

V dialogu léčby vyberte položku. Tlačítka **1, 2, 3, 4** představují počet jejích jednotek a **rovnou ukládají záznam**. Před jejich stiskem tedy ověřte položku a čas. **Jiný počet** dovoluje vlastní kladné desetinné množství, nejvýše 100 jednotek. Při známé gramáži nesmí celkový výsledek překročit 999 g. Tyto meze jsou technické validátory záznamu, nikoli doporučené dávky sacharidů.

Pole **Čas** vybírá hodinu a minutu. Pokud zvolený čas vychází více než dvě minuty do budoucnosti, dialog ho interpretuje jako **včera** a toto označení ukáže. Například při zápisu po půlnoci lze takto zaznamenat pozdní večerní událost. Ověřte zobrazený den; nejde o kalendář pro libovolně starou událost.

Poznámka je nepovinná. **Zrušit** dialog opustí bez nového záznamu. **Zaznamenat bez množství** uloží událost, aniž by jí přiřadil vymyšlené gramy. Chybějící množství se liší od výslovně zadaných 0 g.

## Mimořádně jiná léčba

Rozbalte **Mimořádně jiná léčba** pro přímý zápis **Sacharidů celkem (g)**, typu cukru a poznámky. Pole gramů může být prázdné, nebo obsahovat hodnotu 0–999 včetně nuly. Prázdné znamená neznámé množství; nula je výslovně zaznamenaná nulová hodnota. Nepřevádějte jeden stav na druhý jen kvůli vyplnění formuláře.

Pokud nemáte vlastní katalog, dialog nabízí kompatibilní jednotky **Kostky cukru** a **Lžičky (med/džem)**. Telefon jejich gramy sám nepovažuje za známé; serverová kompatibilní cesta může později dopočítat orientační množství označené jako odhad. Nejde o ověřené složení vaší kostky nebo lžičky.

<a id="obnova-nabidky"></a>

**Novější zdrojové chování** ([doklady vydání](../zmeny/vydani.md#run5-nenasazeno)): pokud telefon vaše položky ještě nezná, například hned po přihlášení nebo na novém telefonu, nabídne dialog nejprve obecné **Kostky cukru** a **Lžičky (med/džem)** s větou **Vaše položky se zatím nenačetly — nabízím obecné. Záznam funguje i tak.** Mezitím je zkusí načíst ze serveru. Jakmile dorazí, nabídka se jednou sama vymění za vaše položky a předvybere se vaše výchozí. Nestane se to, pokud jste už sami klepli na položku, na **Jiný počet** nebo na **Mimořádně jiná léčba**; pak zůstane, co vidíte. Psaní poznámky ani změna času výměnu nezastaví. Když je server nedostupný, zůstanou obecné položky i s větou a záznam funguje stejně. Rychlá tlačítka **1, 2, 3, 4** ukládají okamžitě, proto těsně před klepnutím zkontrolujte, která položka je vybraná. [Technický popis](../technika/dialog-lecby-hypo.md#n5-obnova-katalogu) uvádí přesné podmínky.

## Výsledek a souvislosti

**Léčba zaznamenána** vychází z dokončeného místního vložení a pokusu o synchronizaci podle evidovaného stavu sítě v telefonu. Tento stav není ověřením spojení se serverem ani potvrzením jeho přijetí. **Uloženo offline — odešle se po připojení** označuje místní záznam čekající na další přenos. Pozdější selhání serveru nemusí původní hlášku změnit. **Uložení selhalo** může nastat i po úspěšném místním zápisu, pokud selže navazující krok. Před opakováním proto zkontrolujte [Deník](denik.md), abyste zbytečně nevytvořili další událost.

Záznam se objeví v [Deníku](denik.md), kde lze upravit nebo smazat jeho údaje. Používá se také v reportu léčby hypo a může vyvolat upozornění u [korekce](korekce.md), že v posledních dvou hodinách proběhla léčba. Samotný zápis tuto korekci automaticky nepřepočítává podle zadaných sacharidů. Laboratorní ani klinické vyhodnocení úspěchu nenahrazuje hláška o uložení.

Doklad: `RescueDialog`, `RescueItemsPage`, `RescueCatalogService`, serverová pravidla `rescue_carbs` a synchronizační payload ve [snímku](../zmeny/vydani.md). Postup je dokumentací záznamové funkce; neformuluje individuální léčebný plán.

## Co znamenají pozdější změny záznamu

Katalog a staré záznamy jsou oddělené. Když přejmenujete nebo odstraníte vlastní prostředek, minulá léčba si ponechá uloženou gramáž a jednotku. Opožděná synchronizace ještě může použít původní vlastní položku.

Při úpravě množství nebo prostředku v konkrétním záznamu zkontrolujte také výsledné gramy a jednotku. Server může gramy znovu odvodit z katalogu; původní ručně zadané číslo není při každé změně automaticky zachováno. Pouhá změna poznámky gramy nepřepočítává. Podrobnosti pro klienty jsou v [API](../api/operace/rescue.md).

Značka spárování s nízkou glykémií se vyhodnocuje při prvním uložení na serveru podle tam dostupné nízké hodnoty glykémie v časovém okolí události. Po opravě času může zůstat z původního okamžiku. Berte ji jako evidenční pomůcku, nikoli potvrzení správnosti léčby. [Přehled vydání](../zmeny/vydani.md) rozlišuje současný zdroj od poslední doložené instalace telefonu.


Přesný [technický průchod dialogem](../technika/dialog-lecby-hypo.md) rozlišuje místní záznam, evidovaný stav sítě a samostatné potvrzení synchronizace. Počet bez známé gramáže se může uložit s identitou položky a neznámými gramy; samotné uložení jim nepřiřadí vymyšlené číslo.
