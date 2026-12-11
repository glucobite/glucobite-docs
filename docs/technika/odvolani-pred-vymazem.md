# Odvolání darování před výmazem účtu

[Postup pro uživatele](../uzivatel/smazani-uctu-a-darovani.md) · [MyData](moje-data-mobil.md) · [Serverové vlastní údaje](vlastni-data.md) · [Přijímací schránka](darovani-prijimaci-schranka.md)

Rozsah přezkumu z 25. 10. 2026 (revize `7b3792015`) tvořily `my_data_page.dart` (tehdy 644 řádků, 60 zachovaných definic) a `odvolani_pred_vymazem.dart` (tehdy 314 řádků, 21 nových definic). Na HEAD `d11b6634b` mají soubory 841 a 309 řádků. `odvolani_pred_vymazem.dart` přišel v RUN10 (`e430febf5`, 13. 11. 2026) jen o poznámku o návrhu textu v nabídkovém dialogu, žádná definice neubyla. `my_data_page.dart` od přezkumu měnilo několik pozdějších vydání a jeho počet definic se k HEAD znovu nepočítal. Celkem 81 individuálních osmipolových karet, 15 doplňkových deklarací a čtyři enum hodnoty. Z 81 definic je 28 anonymních rolí, které se nepřičítají znovu. Oba celé zdroje, jejich volající a šest celých tematických diffů byly přečteny před sepsáním nového významu.

Toto je statický zdrojový kontrakt. Žádný test, aplikace, účet, skutečný soubor, síť, databáze, plugin nebo telefonní výmaz nebyl spuštěn. Historických 77 izolovaných RAM kontrol původního klienta a 13 vybraných metod na starém MyData SHA zůstává v pracovní historii; neoznačuje nový F9 předkrok jako vykonaný.

## Dosažení a účetní pořadí

Nastavení otevírá `/my-data`, router `my-data` vytváří `const MyDataPage()`. Výmaz zůstává akcí `_MyDataPageState._deleteAccount`. Nový krok 0 se provede jen při `getIt.isRegistered<DonationApiClient>()`; klient se přitom předává pomocné funkci. Výjimka znamená lokálně `pokracovat=true`, zatímco false nebo !mounted ukončí metodu.

Po tomto předkroku teprve následují původní varování, dialog slova a hesla a skutečný `DataSubjectApiClient.deleteAccount`. Zrušení těchto pozdějších potvrzení tedy nemusí vrátit již provedené darovací revoke nebo vnější odeslání.

Klient DELETE posílá `confirm:true` a nezměněné heslo. Kontrolní slovo `SMAZAT` serveru neposílá. Router nejprve kontroluje potvrzení a potom serverový step-up; přímý klient tedy nepovažuje znalost slova za autorizaci.

## Zjištění: co nabídka skutečně pozná

`zjistitOdvolaniPredVymazem` provede `getStatus().timeout(limit)`. `dropboxConfigured??false` určí nabídku schránky. `maDarovani` je modelová disjunkce enabled, identityExists a consentGranted; available do této disjunkce nevstupuje. Dřívější darování tak může vyvolat nabídku i při unavailable.

Pokud tato disjunkce neplatí, následuje samostatné `listPackages().timeout(limit)`. První balíček s `kind=='revocation'`, `status=='ready'`, `sentAt==null` a `downloadedAt==null` se nabídne jako již připravený. Jinak funkce vrátí null. Nejde o úplné ověření historického doručení: server zapisuje downloaded_at před Response a místní zápis či share mohou selhat až následně.

Limit má výchozích 5 sekund **pro každé z těchto dvou čtení zvlášť**. Není celkovým limitem celého toku a neobaluje revoke, send, obnovení Cubitu ani share. Klient odeslání má vlastní 90sekundové send/receive nastavení, stažení tříminutové receive; jejich další závislosti a lokální kroky nepokrývá discovery timeout. Samotný Future.timeout neprokazuje anulování základního HTTP požadavku.

Výjimky zjišťovací funkce se šíří do nabídkové funkce, která je loguje pouze typem a vrací true. Null nebo zaniklý context také vrací true. MyData má svou kontrolu mounted a pokračuje jen do dalších vlastních potvrzení; není tím automaticky proveden DELETE.

## Smyčka rozhodnutí a místní cache

Nabídková funkce vytvoří vlastní `DarovaniCubit` a `_Prubeh`. Jejich konstrukce leží před try smyčky; případnou chybu této fáze zachytí až vnější MyData._deleteAccount, nikoli vnitřní catch nabídkové smyčky. Dialog ukáže schránkovou akci jen při známé podpoře; sdílení, pokračování bez a Zpět jsou dostupné samostatně. Její běžné uzavření bez enum hodnoty vrací null, které switch převádí na false stejně jako Zpět. Komentář „false jen vědomé Zpět“ je tedy užší než skutečný zdroj.

| Výsledek nabídky | Skutečný tok |
|---|---|
| null nebo zpet | false, MyData končí před vlastním varováním. |
| bez | true, pokračování k vlastnímu varování bez této akce revoke. |
| schranka | `_odeslat`; true ukončí předkrok, false opakuje nabídku. |
| sdilet | `_sdilet`; true ukončí předkrok, false opakuje nabídku. |
| Výjimka ve smyčce | Log typu a true; úmyslně neblokuje účetní postup. |

`finally` spouští `cubit.close()` přes unawaited. Nečeká tím na ukončení všech dřívějších serverových nebo souborových účinků. Podpora schránky je zachycený počáteční bool, nikoli nový GET při každém opakování nabídky.

`_Prubeh.balicek` může přijít ze zjištění. `_zajistiBalicek` takovou nenulovou cache vrátí hned. Jinak při `odvolano==null` zavolá Cubit.odvolat; po známém úspěchu cacheuje výsledek a jeho revocationPackage. Chyba s null výsledkem vysvětlí problém a vrátí `(null,false)`, takže lze zvolit jinou cestu. Známé odvolání bez ready zprávy ukáže ruční údaje a vrátí `(null,true)`.

Tento record není dvojice `(úspěch,chyba)`. První hodnota je nullable soubor a druhá určuje, zda má volající při jeho absenci dovolit pokračování. Zobrazení ručních údajů nevyžaduje technické potvrzení jejich opsání nebo doručení. DonorId nebo kód mohou být null a zobrazují se jako ?.

## Odlišné důkazy odvolání

```mermaid
flowchart TD
    A[Záměr smazat účet] --> B[Zjistit darování a případně nabídnout odvolání]
    B --> C[Samostatný serverový revoke podle potřeby]
    C --> D[Revokační soubor nebo ruční údaje]
    D --> E[Předání do schránky nebo systémové share]
    B --> F[Pokračování bez této revokace]
    E --> G[Vlastní varování a heslové potvrzení výmazu]
    F --> G
    G --> H[DELETE účtu]
    H --> I[Pokusy o serverový a místní úklid]
    E -. Jiný provozní tok .-> J[Vyzvednutí a zpracování příjemcem]
```

`_odeslat` vyžaduje jeOk, nenulový výsledek a `r.odeslano`. Poslední getter ale znamená pouze `revocation!=null`; neověřuje status sent, podpis, obsah zprávy ani nulové drops_failed. Model vytvoří nenulovou revocation i z prázdné vnořené mapy. Současný správný server vrací svůj deklarovaný tvar; tolerantní klient nesmí být popsán jako úplný validátor všech variant odpovědi.

`odesli_odvolani` na serveru nejprve zkusí DELETE dříve odeslaných datových balíčků odvolaných identit ze schránky. Výsledky deleted/not_found/failed počítá odděleně a ne-failed balíčky přeznačí po commitu. Potom vrací dřívější revokační odeslání nebo provede revokační PUT a commit sent. Úspěšná revokační zpráva může mít kladné drops_failed. Vnější DELETE a PUT nejsou vráceny pouhým pozdějším rollback DB.

Pokud HTTP uspěje, ale revocation je null, předkrok to již nepovažuje za úspěšné odeslání. Zobrazí důvod a ruční údaje a vrátí se k nabídce. Toto je poslední doložená oprava novějšího zdroje; staré pouhé `v.jeOk` z historického diffu není aktivní smlouva.

`_sdilet` spoléhá na `cubit.stahnoutASdilet` a jeho jeOk. Systémové sdílení neposkytuje zde čtené potvrzení výzkumného příjemce. Serverový downloaded_at navíc může existovat už před doručením bajtů telefonu. Místní odvolání souhlasu, odstranění čekajícího souboru schránky, uložení zprávy do schránky a výzkumné odstranění dat proto zůstávají různé důkazy.

## Dodatečné await v Cubitu

`odvolat` po úspěšné API odpovědi zkusí smazat místní kód a zavolá nacti. `odeslatOdvolani` nacti provádí i po odmítnuté akci. `stahnoutASdilet` obnoví stav po známém úspěchu. Tyto dodatečné kroky jsou mimo samotnou `_akce` Future a její guard; mohou prodloužit tok nebo selhat po již provedeném vnějším účinku.

Například chyba následného nacti může propadnout do vnějšího catch nabídky a dovolit účetní pokračování, přestože odvolání již uspělo. `_Prubeh` se naplní teprve po návratu celé metody odvolat; při ztracené či chybové pozdější fázi nemusí mít známý výsledek předchozího serverového revoke. Nejde o zde pozorovaný incident.

## Účetní DELETE a následný úklid

Serverový router hlídá confirm a aktuální heslo. Služba maže registrované vlastněné řádky a účet v transakci, zatímco soubory i darovací outbox uklízí až po commitu. Nové had_donation, donation_revoked a donation_sent_not_revoked jsou stavové/diagnostické údaje, nikoli automaticky provedené darovací revoke nebo výzkumné odstranění. Jejich zjištění používá savepoint a při chybě může vrátit None.

Mobilní `AccountDeleteResult` nadále čte jen total_rows a files_deleted, null nahrazuje nulou. Nečte nové darovací indikátory ani files_cleanup_pending. Samostatné donation_files_deleted/pending služba vrací, ale router je do odpovědi nepřenáší; to je již existující FIND-D3-792. Běžný uploads pending není souhrn všech darovacích souborů.

Po odpovědi MyData zvlášť potlačí chybu purgeLocalAccountData, pak bez čekání znovu spustí úklid exportů. Purge má vlastní best-effort kroky včetně místní databáze, karantény, kurzorů a exportů, potom _forceCleanup. Zpráva po navigaci proto neprokazuje úspěch každého jednotlivého úklidu ani zeroizaci všech kopií hesla a kódu.

Obecná výmazová chyba může vzniknout i při parsování přijaté odpovědi nebo navigaci po serverovém commitu. Text „Účet zůstal beze změny“ není jeho ověření. Tyto meze jsou zachované identity FIND-D3-286/287, nikoli nové nálezy stejného problému.

## Ostatní části celého MyData zdroje

Exportní guard `_exporting` blokuje ZIP/JSON, nikoli samostatně deaktivaci a výmaz. Progress drží ValueNotifier; bajty dělí 1024², finální velikost používá B/kB/MB s vlastními hranicemi. Druhá sanitace názvu bere poslední cestový segment, nikoli plnou validaci všech platforem. Soubor vzniká před mounted kontrolou. Chyba share může vést k druhému Navigator.pop po zavřeném progress. Jde o zachované FIND-D3-288/289.

Deaktivace je oddělený POST, potom při mounted odhlášení (v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) `logout`, ve starších `forceLogout`) a navigace; pozdější lokální chyba nemění již provedený POST. Nemá vlastní busy guard stejně jako výmaz. Zachované identity jsou FIND-D3-290/291. Pasivní karanténa měří součet a při nekladném/nezjištěném výsledku se skrývá; tento prvek nerozhoduje o výmazu souborů.

`_canSubmit` trimuje a převádí opis na uppercase, heslo však pouze kontroluje na neprázdnost bez trim. Slovo je vždy SMAZAT, limit pole 20 znaků. Dispose controllerů není přepsání všech kopií String v paměti. Všech 60 metod, konstruktorů, tříd a callbacků je jednotlivě popsáno v [aktualizované referenci](../reference/mobile/moje-data-obrazovka.md).

## Meze souběhu a ověření

MyData ani pomocný tok nezachycují jedinou původní generaci účtu přes všechny await. Sdílenou tokenovou/401 ochranu tím nepopíráme; není ale transakcí revokace, souborového share, výmazu a úklidu. Místní mounted a close Cubitu neruší všechny vnější účinky. Nové návaznosti rozšiřují existující FIND-D3-799 a konkrétní částečné výsledky 797; zdrojové tvrzení není skutečně vyvolaný závod.

Před novým pasivním AST nebyla nalezena úspěšná úplná cache přesných dvou aktuálních SHA. Proběhlo jen jedno syntaxové parsování bez importu aplikace, nikoli typová kontrola. Historie a starší izolované důkazy se nepřehrávaly. Ruční očekávání z pracovních podkladů jsou označená jako nevykonaná.

## Tři technická pravidla

<a id="calc-mydata-confirm-word"></a>
### Kontrolní slovo a heslo

Existující implementace kontroluje `word.trim().toUpperCase()==SMAZAT` a `password.isNotEmpty`. Vstupem jsou dva texty, výstupem bool dostupnosti UI submit. ` smazat ` s neprázdným heslem může projít; prázdné heslo neprojde, samotná mezera v něm místně projde. Správnost hesla ověřuje až server. Jde o registraci již dříve popsaného pravidla, nikoli nový algoritmus léčby.

<a id="calc-mydata-display-safety"></a>
### Velikost a druhá ochrana jména

Existující helper dělí velikosti binárně: pod 1024 B, pod 1048576 celé kB, jinak MB na jednu desetinu. Příklad 1048575 bajtů se může zaokrouhlit na text 1024 kB. Samostatný jmenný helper vezme poslední segment podle obou lomítek a trimuje; prázdno, tečku a dvě tečky nahradí `glucobite-export`. Tyto transformace nejsou kontrola ZIP obsahu, úplnosti exportu ani obecná platformní validace názvu.

<a id="calc-donation-predelete-offer"></a>
### Výběr nabídky odvolání

Nové technické pravidlo čte nejprve stav: `maDarovani` má přednost a vrátí zjištění bez listu. Jinak prochází seznam v jeho vráceném pořadí a zvolí první revocation/ready s null sentAt i downloadedAt. Bez takového záznamu vrací null. Každé čtení má vlastní výchozí limit 5 sekund. Výstupem je nullable obálka, nikoli potvrzení příjemce nebo definitivní absence historického daru. Ručně odvozené případy nebyly vykonány.
