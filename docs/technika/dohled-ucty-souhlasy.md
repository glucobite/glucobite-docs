# Vykreslení účtů, souhlasů a jejich historie

[Technická příručka](README.md) · [Návod správce](../dohled/ucty-a-souhlasy.md) · [Reference šablony](../reference/dohled/accounts-stranka.md) · [Souhlasy v telefonu](../uzivatel/souhlasy.md)

Stránka kombinuje aktuální souhrn účtů, znění souhlasů, kontrolu aktivních integrací bez dokladu, obnovu starších souhlasů a dva historické zdroje. Každá část má jiný význam. Šablona tyto údaje pouze vykresluje; neuděluje souhlas, nezastavuje úlohu a neprovádí právní hodnocení. [Platnost](../zmeny/vydani.md) rozlišuje ověřený zdroj od skutečné konfigurace konkrétní instalace.

## Účty, souhlasy a potlačení

Hlavní source_state patří odpovědi accounts. Počty a souhlasy se v běžné větvi zobrazí při pravdivých datech; state nemusí být přesněok. Proto čtěte i značku stale/unknown/conflict. Explicitní dataNone zobrazí náhradní panel, prázdný dict se nechová stejně.

Potlačenou větev spustí state=suppressed nebo důvod cohort_below_k. Pravdivý vnější reason obálky má přednost před vnitřním data.reason. Souhlasové počty se v potlačené větvi nevypíší, dostupné počty účtů však zůstanou. Panely katalogu znění, sběru a obnovy se vyhodnocují mimo tuto větev samostatně.

Karty účtů iterují dodané položky, známé total/active/inactive/admin přeloží, ostatní mají obecný název. Rozpis účelů přebírá granted/revoked, nulu zachová a explicitníNone ukáže jako pomlčku. Chybějící atribut není totéž coNone. Single_subject přidává do nápovědy upozornění, že souhrn za jednoho člověka může vyjadřovat jeho vlastní rozhodnutí. Nejde o automatické prokázání anonymity malé skupiny.

## Znění souhlasů

| Kontrolní podklad | Zobrazení |
|---|---|
| consent_texty chybí nebo uplny=None | Stav znění souhlasů neznáme;unknown |
| uplny je pravdivé | Každý účel má znění;ok |
| uplny je jinak nepravdivé | Účel bez znění souhlasu;conflict, seznam důvodů a případný počet účelů se zněním |

Šablona katalog sama neotevírá. Kladná větev používá pravdivost, nikoli kontrolu přesněbooleanTrue; syntetický řetězec false proto také projde. Běžný backend poskytuje boolean, ale formátovací vrstva není úplným typovým validátorem. Nečitelnost, chybějící položku, krátké tělo a zástupný text klasifikuje předchozí služba.

Zelená značka znamená převzatý výsledek implementované kontroly katalogu. Sama nedokládá právní vhodnost, správnost verze u konkrétního účtu ani skutečné přečtení textu. Návod k doplnění znění je pouze informace; tato stránka nemá editor ani tlačítko publikace či spuštění seed skriptu.

## Aktivní integrace bez doloženého souhlasu

Panel sber_bez_souhlasu se rozhoduje podle dvou oddělených hodnot: počet prokázaných případů a počet neznámých. Chybějící agregát nebo hlavní početNone znamenáunknown. Nula hlavního počtu a nevime odlišné od 0 znamená neúplnou kontrolu. Teprve 0/0 vede k zelenému textu. Ostatní hlavní hodnoty vedou do kritické větve.

Čtyři řádky ukazují hlavní počet, odvolané souhlasy, chybějící záznam a nezjištěné účty. Neznámé se nepřičítají k prokázaným případům; šablona tyto vztahy sama nepřepočítává. Kladné hlavní/odvolané/chybějící počty mají kritickou značku, nezjištěné kladné neboNone neznámou.

Definice tohoto backendového agregátu porovnává aktivní integraci a doklad, nikoli nový úspěšně přenesený vzorek. Proto nadpis Sbíráme není samostatným měřením skutečného přenosu. Ani věta o poplachu není potvrzením odeslání; to provádí [serverový hlídač](dohled-hlidac.md) s vlastními podmínkami a stavem. Chování souhlasových bran a uživatelských rozhodnutí popisuje [příručka souhlasů](../uzivatel/souhlasy.md).

## Obnova staršího znění

Bez reconsent agregátu se ukáže neznámý stav. Jinak panel převezme lhutu_dnu, zastavuje_po_lhute, ceka, po_lhute a nejdele_ceka_dnu. Neurčuje vlastní default lhůty a nevypočítává stáří. Aktuální výchozí hodnota backendové konfigurace je 10 dní; skutečný panel ukazuje hodnotu oznámenou instancí. Starší komentář v šabloně o nestanoveném výchozím stavu proto není platným instalačním pokynem.

LhůtaNone se vykreslí jako nestanovená, po_lhuteNone jako nelze určit. Kladný počet po lhůtě má critical. Čekající početNone máunknown, nejstarší stáříNone pomlčku. Přesný výběr účtů a striktní překročení lhůty vznikají na serveru a jsou vysvětleny v [praktickém návodu](../dohled/ucty-a-souhlasy.md).

Přepínač zastavování má tři textové varianty:None→nevíme, false→NE a true→ANO. U pravdivé varianty ale šablona předává stav warn. Tento klíč nezná překlad status_badge, příslušné CSS ani warningStates browserové policy. Původní vykreslení proto vytvořilo odznak warn s ikonou otazníku; sám nevyvolá žlutý horní pruh. Ostatní signály na stránce mohou stav pruhu změnit nezávisle. Důkaz neříká, že je přepínač zapnutý v produkci, ani že úlohy skutečně zastavily.

Textové nápovědy o zastavitelných účelech a důvodech nejsou samostatným důkazem současného běhu všech úloh. Právní rozhodnutí se nedovozuje ze zelené ani červené barvy; dokumentace zde popisuje software a odkazuje na konkrétní implementaci.

## Historie a trend

Historie a srovnávací řada jsou dvě další odpovědi. Historický panel zobrazuje 7/30/90d. Suppressed nebo reason=cohort_below_k má vlastní potlačené sdělení. Graf vznikne jen při ok a neprázdné řadě. Unknown nebo dataNone ukáže chybu načtení; ostatní stavy, včetně stale s platnou řadou, skončí textem Zatím málo historických dat. Ten proto nemusí znamenat nedostatek bodů.

Srovnávací JSON se vloží jen při ok a neprázdné řadě. Panel Trend účtů zůstává vždy. Pro 7 a30 dní předá příslušnou délku; pro 90 dní 0, takže [browserový skript](dohled-prohlizec.md) srovnání nepočítá. Náhradní text je nedostatek předchozího okna. Používá se poslední konečná hodnota v obou oknech, nikoli průměr dnů.

Samotné historické body jsou rekonstrukcí backendu, ne automaticky uloženým úplným auditem tehdejšího stavu. [Návod](../dohled/ucty-a-souhlasy.md) vysvětluje dnešní příznaky účtů, udělení/odvolání a rozdíl počtu souhlasů od počtu lidí. Místní [grafový export](dohled-grafy.md) tuto definici nezmění.

## Ověření a omezení

Původní accounts_consents.html s base/macros prošla 94 kontrolami Jinja. Ověřeny všechny větve katalogu/sběru/obnovy, potlačení, historie, trendové parametry a escapování. Šestnáct logických jednotek pokrývá celou šablonu. Aktuální main používá standardní Undefined; komentář o StrictUndefined se nepřebírá.

Patologické typy a záporné počty byly výslovně syntetické a nepotvrzují skutečný incident. Testování nečetlo ani neměnilo souhlasy, účty, produkční nastavení nebo osobní údaje. Právní posouzení, skutečné browserové vykreslení a provozní chování přepínače nejsou tímto během doloženy.
