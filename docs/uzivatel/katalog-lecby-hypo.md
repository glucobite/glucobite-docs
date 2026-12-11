# Připravit a upravit vlastní položky pro léčbu hypo

[Uživatelská příručka](README.md) · [Zaznamenat léčbu](lecba-hypo.md) · [Sacharidy a jejich původ](../medicina/zachranne-sacharidy.md)

Katalog určuje, jaké prostředky vám aplikace nabídne při záznamu léčby. Položka obsahuje název, popis jednotky a případně gramy sacharidů na tuto jednotku. Založení položky ani její výběr ještě nevytváří záznam o provedené léčbě.

Platnost: současný dokumentovaný zdroj mobilu z 24. 10. 2026. Postup vychází z implementace a českých textů. Na skutečném telefonu se v dokumentačním běhu neprováděl. Množství v katalogu popisuje produkt; nejde o individuální léčebný plán.

## Odkud začít a co se načítá

Otevřete **Menu → Čím léčím hypoglykémii**. Stránka nejprve načítá místní seznam a návrhy, poté se pokusí o jejich aktualizaci. Po počátečním zobrazení se nabídka může ještě změnit. Prázdný seznam nebo nedostupná nabídka samy nerozlišují prázdný účet od chyby načtení.

**Moje položky** a **Návrhy k přidání** mají odlišný význam. Návrh není automaticky součástí vašeho katalogu. Chcete-li jej přijmout, otevřete ho, zkontrolujte editor a potvrďte uložení.

## Založit vlastní položku krok za krokem

1. Otevřete **Přidat vlastní položku**. Stejný plný editor se otevře také při přijetí návrhu nebo úpravě vlastní položky.
2. Vyplňte **Název**. Je povinný; prázdný název po odstranění okolních mezer brání dokončení editoru. Textové pole dovoluje nejvýše 80 znaků.
3. Do pole **Název jednoho kusu** napište jednotku: například tableta, kostka nebo 100 ml. Pole dovoluje nejvýše 20 znaků. Ponecháte-li ho prázdné, aplikace uloží `ks`.
4. Do pole **Sacharidů na jeden kus (g)** zadejte sacharidy na jednu jednotku, pokud je znáte. Můžete použít desetinnou čárku nebo tečku. Jednotka musí odpovídat zadaným gramům: hodnota pro 100 ml není totéž jako hodnota pro celou láhev.
5. Vyberte **Typ cukru**: **Hroznový cukr (glukóza)**, **Obyčejný cukr (sacharóza)**, **Směs (med, džus)** nebo **Jiné**. Toto označení není potvrzení správnosti gramáže.
6. Nastavte **Gramáž ověřena na obalu** podle skutečného původu svého údaje. Přepínač je evidenční značka; aplikace obal sama nečte a neprovádí nezávislé měření.
7. Chcete-li položku předvybírat při záznamu léčby, označte **Výchozí — nabídne se první**. V plném editoru tím stránka odznačí ostatní položky jako výchozí.
8. Klepněte na **Uložit** a zkontrolujte položku v seznamu. Pro kontrolu zachování ji později znovu otevřete. Zavřený editor a změněná karta nejsou samy potvrzením přijetí na serveru.

**Zrušit** zavře editor bez nové změny seznamu touto cestou. Po potvrzeném uložení není společné **Zpět** pro vrácení změny: otevřete položku znovu a opravte ji nebo použijte potvrzované smazání.

## Co znamená chybějící a neplatná gramáž

Ve starší verzi 1.41.0+55 je jedinou blokující kontrolou plného editoru neprázdný název: prázdné nebo neparsovatelné gramy, nula i záporné číslo se uloží jako **neznámá gramáž** bez samostatné chyby. V novějším zdrojovém chování ([doklady vydání](../zmeny/vydani.md#run5-nenasazeno)) znamená **prázdné** pole stále neznámou gramáž, ale nečitelné číslo, nula nebo záporné číslo zobrazí chybu pod polem a **Uložit** zůstane vypnuté. Čárka i tečka jsou v pořádku.

**Platnost vydání k 17. listopadu 2026:** majitel hlásí instalaci APK 1.42.0+56 dne 1. listopadu, 1.43.0+57 dne 4. listopadu, 1.46.0+60 dne 12. listopadu (přes 1.44.0+58; 1.45.0+59 se neinstalovalo, [doklady instalace](../zmeny/vydani.md#nasazeni-syai-hc-20261112)), 1.46.1+61 dne 16. listopadu a nyní používaného 1.46.2+62 dne 17. listopadu (pokaždé přes předchozí verzi, [doklady](../zmeny/vydani.md#vydani-darovani-20261117)). [Doklady run5/run6](../zmeny/vydani.md#run5-nenasazeno) rozlišují sestavení, nasazení serveru a instalaci. Tyto doklady nenahrazují původní zdrojový přezkum ani nový průchod tímto postupem na telefonu.

| Stav položky | Význam zobrazení |
|---|---|
| Doplňte gramáž | Položka nemá známý přepočet na sacharidy. Může přesto v katalogu zůstat. |
| Ověřte na obalu | Gramáž je známá, ale příznak ověření je vypnutý. |
| Známá gramáž s příznakem ověření | Aplikace eviduje tento původ údaje; není to nezávislé potvrzení složení výrobku. |
| Výchozí položka | Předvolba nabídky, nikoli doporučený počet jednotek. |

Server pro známou gramáž deklaruje nejvýše 500 g na jednotku a požaduje kladné konečné číslo. Tyto stejné kontroly nejsou úplně zopakované v obou místních editorech. Místně zobrazené číslo proto samo nedokládá jeho vzdálené přijetí. Přesný [technický rozdíl vstupů](../technika/nastaveni-katalogu-lecby.md) zůstává oddělený od klinického významu čísla.

## Upravit položku a zkontrolovat přesnost

Otevřete vlastní položku a změňte její údaje v plném editoru. Přejmenování zachová její identitu; nevytváří samo novou položku ani nepřepisuje dřívější události léčby.

Seznam zobrazuje celé gramy bez desetinného místa a ostatní hodnoty na jedno desetinné místo. Editor tento formát používá i pro předvyplnění. Například původních 4,25 g se může předvyplnit jako 4,3; následné uložení pracuje s tímto textem, i když ho ručně neupravíte. Chcete-li uchovat přesnější hodnotu, před potvrzením ji zkontrolujte a případně zadejte znovu.

V plném editoru lze měnit typ, gramáž, jednotku, název a výchozí/ověřovací příznaky. Poznámka katalogové položky zde nemá samostatné pole k úpravě. Je také jiným údajem než poznámka konkrétního záznamu léčby.

## Přijmout návrh

1. V **Návrzích k přidání** otevřete požadovaný prostředek. Zobrazí se editor; klepnutí na návrh ještě neukládá katalog.
2. Zkontrolujte název, jednotku, gramáž, typ a příznak ověření. Návrh může mít jen orientační nebo neznámou hodnotu.
3. Uložte editor a zkontrolujte položku mezi vlastními. Návrhy se vyřazují podle identity položky, nikoli pouze podle stejného názvu.

Stejnojmenné položky proto nejsou automaticky stejnou položkou. Samotné přijetí návrhu nezaznamenává, že jste prostředek použili.

## Rychlý editor v průvodci

Katalogový krok průvodce je nepovinný. Jeho zařazení závisí na dostupnosti příslušné součásti v aplikaci; prázdný katalog sám nebrání pokračování. Položky doplníte i později v **Menu → Čím léčím hypoglykémii**. Nápovědy kroku ve starším APK 1.46.0+60 uvádějí „Nastavení → Čím léčím hypoglykémii“ a při nenačtené nabídce obecně „v Nastavení“; nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71, úprava z 13. 11. 2026) v obou uvádí Menu → Čím léčím hypoglykémii. Průvodce má kratší editor:

| Vlastnost | Menu → Čím léčím hypoglykémii | Průvodce |
|---|---|---|
| Název, jednotka, gramy | Ano | Ano |
| Volba typu cukru | Ano | Ne; zachová se převzatý typ |
| Výchozí položka | Vlastní přepínač | Převzatá hodnota a normalizace katalogu |
| Gramáž ověřena | Vlastní přepínač | Každé potvrzení kladné gramáže nastaví příznak na ano |
| Mazání | Potvrzovaný příkaz | Nenabízí se |

Rychlý editor tedy může označit gramáž jako ověřenou i při potvrzení nezměněného předvyplněného návrhu. Neznamená to, že proběhlo nezávislé ověření. Potřebujete-li upravit tento příznak nebo typ, použijte plnou stránku v Menu.

Ve starší verzi 1.41.0+55 prázdné, neplatné, nulové nebo záporné gramy v rychlém editoru skutečně vymažou dosavadní gramáž na neznámou. V novějším zdrojovém chování to platí jen pro prázdné pole; nečitelné, nulové nebo záporné číslo uložení zastaví chybou pod polem a dosavadní gramáž zůstane. Stejná omezená přesnost předvyplnění platí i zde. **Uložit** nejprve změní místní seznam a spustí jeho uložení; nečeká na dokončení průvodce. Není to potvrzení přijetí na serveru. **Zrušit** zavře editor bez nové změny touto cestou.

## Smazat položku

1. Na plné stránce katalogu klepněte u položky na ikonu koše **Smazat položku**.
2. Zkontrolujte název v potvrzovacím dialogu a zvolte **Smazat položku**. **Zrušit** položku touto cestou neodstraní.
3. Ověřte její zmizení ze seznamu. Aplikace se samostatně pokusí předat odstranění serveru.

Mazání katalogu nemaže dřívější záznamy léčby a samo nemění jejich uložené údaje. Samotné vynechání položky při zápisu celé sady není stejná operace jako explicitní smazání. K opravě historické události použijte [Deník](denik.md).

## Co se ukládá a jak poznat problém

Stránky nejprve mění vlastní zobrazení a pak čekají na službu katalogu. Služba používá místní paměť, úložiště a vlastní pokusy o přenos; některé chyby řeší uvnitř. Stránka nemá společnou doručenku serveru, tlačítko opakování každé jednotlivé změny ani automatické vrácení všech změn po chybě.

| Pozorování | Co ověřit |
|---|---|
| Uložená položka má Doplňte gramáž | Zda gramové pole nebylo prázdné (ve starší verzi 1.41.0+55 také neplatné, nulové nebo záporné). |
| Po editaci se změnila poslední desetinná číslice | Editor znovu ukládá předvyplněný text s jedním desetinným místem. |
| Návrh stále nepatří mezi vlastní položky | Zda jste dokončili a potvrdili jeho editor; samotné otevření nestačí. |
| Po dalším otevření položka chybí nebo má jinou hodnotu | Zkontrolujte načtený seznam a dostupnost spojení; dřívější změna vzhledu nepotvrdila trvalé uložení ani přenos. |
| V průvodci nelze změnit typ či ověření | Otevřete plný editor v Menu; průvodce tyto ovladače nemá. |
| Zmizela položka, ale stará léčba zůstala | Katalog a historie jsou oddělené; toto je očekávané oddělení operací. |

Ve starší verzi 1.41.0+55 při vlastním záznamu léčby otevřený dialog pracuje s načtenou nabídkou; pozdější aktualizace katalogu se do něj sama nepromítne. Pro nové načtení jej znovu otevřete. Novější zdrojově popsaná verze ([doklady vydání](../zmeny/vydani.md#run5-nenasazeno)) po otevření dialogu katalog jednou obnoví a nabídku vymění, dokud jste v dialogu sami nic nevybrali; [podrobnosti](lecba-hypo.md#obnova-nabidky). [Technický katalog](../technika/katalog-lecby-hypo.md) popisuje konkrétní pravidla cache, přenosu a změny účtu.
