# Výmaz účtu: soubory v koši a odložené dočištění

[Provozní příručka](README.md) · [Serverový průchod](../technika/vlastni-data.md) · [API](../api/vlastni-data.md) · [Obnova](obnova.md)

Tento postup vysvětluje, jak posoudit nedokončený souborový úklid po výmazu účtu. V dokumentační práci nebyl spuštěn nad skutečným úložištěm. Provozovatel musí rozlišit databázový výsledek, osobní uploads, výzkumné artefakty, zálohy a exporty uložené mimo systém.

## Co znamená koš

Osobní soubory jsou pod `<upload_dir>/<uid>`. Před databázovým DELETE se adresář může přesunout do `<upload_dir>/.trash/<uid>-<UTC čas s mikrosekundami>`. Rename je vratný přesun; soubory se mají fyzicky odstraňovat až po potvrzení databázové části. Při chybě DELETE/commitu se služba pokusí o návrat, ale nepřepíše novou existující původní složku.

Položka koše tedy nemusí znamenat úspěšně smazaný účet. Může jít o soubory účtu, jehož výmaz selhal a návrat složky také. Právě proto automatický úklid kontroluje živost účtu v databázi a neposuzuje pouze název či stáří.

Pokud původní přesun selhal a po commitu se nedaří soubory smazat ani přesunout podruhé, vzniká prázdná značka `<uid>-<UTCčas>.odlozeno`. Ta říká, že dočištění má zkontrolovat původní osobní adresář. Pokud nejde uložit ani značka, stav `unscheduled` se hlásí v logu; samotný týdenní průchod koše tyto nezaznamenané adresáře automaticky neobjeví.

## Rozhodování úklidové funkce

`uklid_kose` standardně vyžaduje stáří alespoň **24 hodin**, odvozené z UTC razítka názvu. Rovnost 24 hodin už podmínku splní; mtime adresáře nepoužívá. Neznámé jméno ponechá a eviduje. Pak jedním dotazem zjistí existující účty. Chyba tohoto dotazu propadne před jakýmkoli mazáním.

Ponechává čerstvé položky a položky živých účtů. U položky smazaného účtu mimo ochrannou lhůtu zkusí souborový úklid; u .odlozeno značky se zaměří na původní adresář a značku odstraní až po prokázané nepřítomnosti původní cesty. Neověřitelný stav se nepovažuje za úspěch.

Funkce není obecné hledání a mazání všech osiřelých číselných složek. Neznámé adresáře mimo koš automaticky nezpracovává. Kontrola živosti není zamčená proti souběžné obnově databáze; obnovu a takový úklid je nutné provozně koordinovat podle skutečného nasazení.

| Výstup | Význam |
|---|---|
| smazano | Potvrzeně odstraněné soubory při tomto průchodu. |
| zbylo | Neodstraněné soubory či neověřené položky; může být jen spodní mez. |
| ponechano_zivy_ucet | Koš patří ID, které v DB existuje; automaticky se nemaže ani nevrací. |
| ponechano_cerstve | Položka nesplnila minimální stáří. |
| ponechano_nerozpoznane | Jméno nešlo bezpečně interpretovat. |
| znacky_vyrizeno | Odložená značka odstraněna nebo již nebyla přítomná po potvrzeném dočištění. |
| znacky_ponechano | Původní cesta stále existuje/nevíme, nebo nešlo odstranit značku. |
| kos_neoveren | 1 znamená, že kořen koše nešlo ověřit nebo vypsat; nelze tvrdit prázdný koš. |

`_smaz_strom` maže soubory po jednom zdola. Již chybějící soubor nepřičítá k nově smazaným. Chyba odstranění přidá pending; nečitelná větev také přidá nejméně jednu neověřenou položku. Ponechaný či neověřitelný kořen zajistí pending alespoň jedna. Nejde o přesný inventární součet obsahu adresáře, do kterého systém nevidí.

`cleanup_erasure_leftovers` volá zvlášť úklid koše a opakovaný výmaz tréninkových artefaktů, každý ve vlastní session a try bloku; druhá větev také commitne. Obecný souhrnný log této obálky ve zdroji U7 vypisuje smazano/zbylo/kos_neoveren/purged/failed, nikoli všech osm čítačů koše. Dostupnost nového pole na serveru určuje [evidence vydání](../zmeny/vydani.md). Null kos_neoveren není totéž jako potvrzená nula. Volá jej `cleanup_all`; zdrojová konfigurace uvádí týdenní úklid. Nové ověření skutečného plánovače této instance nebylo provedeno.

## Jak posoudit výsledek

1. Ověřte, zda byl databázový výmaz potvrzen, nebo skončil chybou. Obecná věta telefonu o nezměněném účtu nemusí při ztracené odpovědi odpovídat serverovému stavu.
2. U pending úklidu zkontrolujte odpovídající provozní událost a stav příslušné cesty. Nezaměňujte `PermissionError`/I/O chybu za chybějící soubor.
3. Událost `account.delete_files_restore_failed` se živým účtem vyžaduje posouzení konfliktu původní složky a koše. Automatické přepsání cíle tato implementace záměrně neprovádí.
4. Rozlište `account.files_cleanup_pending` od `account.files_cleanup_unscheduled`. Ve druhém případě nemusí existovat ani dohledatelná odložená značka.
5. Při opakovaném úklidu ověřujte konkrétní čítače včetně `kos_neoveren` a ponechaných značek; nulové `smazano` samo neříká, že je vše vyřešeno.
6. Výmaz a [obnovu ze zálohy](obnova.md) posuzujte společně s deníkem odvolání. Přehrání deníku blokuje obnovený smazaný účet a tréninkové použití podle svých pravidel; není automatickým zopakováním všech fyzických mazání.

Tento text neposkytuje univerzální příkaz k odstranění libovolné číselné složky. Relevantní cesty se vždy odvozují od konfigurace konkrétní instance a doložené události výmazu. Výpisy s cestami nebo identifikátory nepatří do veřejného návodu či veřejných logových ukázek.

## Další oddělené kopie

Výzkumné de-id artefakty řeší `training_suppression` a jeho registry; jejich fyzické mazání může začít už před commitem účtového výmazu. Osobní uploads mají výše popsaný koš. Deník odvolání vzniká po commitu mimo DB a selhání zápisu pouze loguje. Stažené uživatelské exporty a kopie předané dál server tímto úklidem neodvolá.

Dočasné serverové exporty mají vlastní riziko: při selhání auditu po sestavení souboru, přeskočení background úkolu při časném návratu/výjimce FileResponse nebo při selhání background unlink mohou zůstat v temp. Nejsou běžnými položkami účtového koše a `uklid_kose` je neodstraní. Ochrana a retenční režim temp se musí kontrolovat samostatně podle provozního prostředí.

## Stav ověření

Souborové větve byly vykonány pouze nad čerstvým syntetickým podstromem dokumentace: přesun/návrat, konflikt cíle, opakovaný výmaz, nedostupný kořen/větev, ochranná lhůta, živý účet, značka a chyba DB dotazu. Celé dokumentační ověření má 87 kontrol služby a API. Živá databáze, obnova instance, reálný plánovač a lidské provozní převzetí provedeny nebyly.

[Potlačení a deník](../technika/denik-odvolani.md) upřesňují, kdy se skutečně spustí opakovaný výmaz výzkumných souborů. Prázdné potlacit po přehrání deníku samo neprokazuje odstranění zbývajících kopií.

[Společný úklid](uklid-dat.md) může dosáhnout `cleanup.all_done`, i když oba helpery dočištění zachytily výjimku. U artefaktů mohou být čítače připravené už před neúspěšným commitem. Potvrzenka procesu proto nenahrazuje kontrolu konkrétního zbytku a souvisejících chyb.

## Darovací složka a stavové příznaky

Místní darovací outbox se maže samostatně po SQL commitu. Jeho donation_files_pending se nepromítá do veřejného files_cleanup_pending; nulový uploadový čítač neprokazuje dokončený darovací úklid. Tři nové odpovědní příznaky popisují místní stav před výmazem a nejsou souborovými čítači ani potvrzením vzdáleného DELETE. [Přesné hranice](../technika/vymaz-uctu-a-darovani.md) oddělují koš, outbox, odvolání F9, tréninkové artefakty a vnější deník. Žádná z těchto operací nebyla v tomto doplnění spuštěna.

