# Co se přepočítá po změně dávky, jídla nebo záchrany

[Technická příručka](README.md) · [Časová osa IOB](iob-timeline.md) · [API IOB](../api/iob.md) · [Reference všech funkcí](../reference/backend/invalidace.md)

Uložení zdrojového záznamu a obnova jeho odvozených výsledků nejsou jedna operace. Po potvrzené změně dávky, jídla nebo záchranných sacharidů GlucoBite spouští navazující práci: obnovuje IOB, vyhodnocení jídla, rozpoznání chybějícího bolusu a odhady ISF. Služba `recalc_invalidation.py` určuje pořadí a rozsah této práce, její slučování a reakci na chyby. Samotné medicínské výpočty předává příslušným službám.

Jde o aktivní mechanismus ve [snímku V1](../zmeny/vydani.md). Běžné chyby navazujících výpočtů se zaznamenávají a nemají vracet již uloženou zdrojovou změnu zpět. To ale není záruka okamžitého obnovení každého odvozeného údaje. Dokud příslušná práce nedoběhne, část přehledů může ještě obsahovat předchozí výsledek.

## Mapa změn a následků

| Událost | Co navazující služba zpracuje |
|---|---|
| Nové dávky po synchronizaci | Přírůstkový IOB přepočet podle nových časů a potom obnova již existujících jídelních protokolů v dotčeném okolí. |
| Oprava či smazání dávky | IOB od dřívějšího starého/nového času s předstihem, obnova protokolů po IOB, plný přepočet jídel a ISF. |
| Pouhá změna vazby dávky na jídlo | Přepočet jídel a ISF; součet IOB se samotnou vazbou nemění. Volající zvlášť obnovuje protokoly dotčených jídel. |
| Nové nebo duplikované jídlo s předaným časem | Pouze dotčené dokončené UTC dny jídelního vyhodnocení a omezené okno ISF. |
| Oprava či smazání jídla bez omezených časů | Plný jídelní a ISF přepočet. IOB součet se nemění. |
| Zápis, oprava nebo smazání záchrany | Obnova existujících protokolů zasažených jídel a omezené okno ISF kolem starého i nového času. |

Při opravě dávky se předávají starý i nový čas. Pro začátek okna se vezme jejich minimum minus kompatibilní maximální DIA: helper používá maximum globální tabulky a `DIA_MINUTES`. Samotný výpočet časové osy si pak načítá osobní parametry a vlastní dávkový lookback. Předstih invalidace proto není důkazem, že se všechny parametry účtu stále rovnají globální tabulce.

## IOB: jedna probíhající práce a sloučené požadavky

IOB má v paměti procesu množinu právě počítaných účtů a mapu čekajících požadavků. Synchronní vložení bez `await` nepřenechá v rozhodném místě řízení jiné korutině ve stejném event loopu. Brána `run_iob_recalc` při obsazeném účtu vrátí `queued` a zapamatuje rozsah. Při volném účtu provede výpočet a potom zpracovává čekající práci.

Přírůstková okna se sjednocují nejčasnějším začátkem. Naivní čas se chápe jako UTC; začátek se omezuje mezi nynější čas a 90 dní zpět, nezadaný znamená 24 hodin zpět. Plný požadavek uchovává vlastní příznak a začátek; plný běh bez začátku má přednost před později omezeným plným během. Pokud čeká zároveň plný a přírůstkový rozsah a přírůstkový začíná dřív, plný se rozšíří. Samostatná horní hranice čekajícího okna se neukládá.

Každý výpočet otevírá novou databázovou session, načítá mapu per a deleguje na `recalculate_iob_since_new_doses`, `recalculate_iob_full` nebo `recalculate_iob_timeline`. Chyba importu, session či samotné operace v tomto obalu vrátí false a zapíše log. Ostatní čekající práce může pokračovat, ale souhrnný stav zůstane `error`, pokud některé provedené kolo selhalo.

Po první práci se provede nejvýše deset čekajících kol. Při trvalém přísunu požadavků může část zůstat v mapě pro další vstup. Pokud všechna provedená kola uspěla, brána přesto vrátí `done` a pouze zaloguje zbytek. **`done` tedy neznamená ve všech situacích prázdnou frontu.** Odebraný požadavek, jehož výpočet selže, se automaticky nevrací k okamžitému opakování.

Zámek účtu se v `finally` uvolní i při zrušení. Zrušení běhu při vypínání se předává dál; nepovažuje se za úspěšný výpočet. Tato IOB ochrana žije v jednom procesu a není PostgreSQL advisory lockem. Pro více procesů ji nelze vydávat za společný zámek.

## Protokoly jídel po přepočtu IOB

Protokol mohl být obnoven už v požadavku ukládajícím dávku, tedy před přepočtem IOB na pozadí. Proto se po IOB provádí ještě jedna obnova. Dostává časy dávek, prázdnou sadu výslovných jídel a `jen_existujici=true`: cílem je opravit existující protokoly v okolí, nikoli zakládat nové jen kvůli této úloze.

Pokud byl IOB požadavek pouze zařazen, obnova kontroluje obsazenost účtu po 0,5 sekundě, nejvýše 300 sekund. Po uplynutí této doby pokračuje **i tehdy, když IOB stále běží**. Čekání tedy nezaručuje, že následný protokol vždy čte již dokončenou novou osu. Obnova se volá také po návratovém stavu `error`; její obal nevyžaduje předchozí úspěch jako podmínku.

Běžnou chybu této druhé obnovy obal zaznamená. Později ji může napravit další přestavba nebo kontrolní úloha; v aktuálním mechanismu se nevytváří samostatný trvalý dluh s potvrzením dokončení.

## Jídla a ISF: společný pracovník nad databázovým zámkem

Jídla a ISF mají oddělené mapy čekající práce a oddělené množiny pracovníků. Ve frontě jídel se sjednocují UTC dny; plný požadavek omezené dny přebije a odstraní jejich seznam. Ve frontě ISF se rozšiřuje začátek na nejdřívější a konec na nejpozdější. Pokud chybí kterákoli mez, znamená požadavek plný rozsah, který má nad pozdějšími omezenými okny přednost.

Pracovník používá PostgreSQL advisory lock podle účtu a třídy: 4201 pro jídla, 4202 pro ISF. Pomocník zámku drží samostatné databázové spojení; session-level lock přetrvá commity uvnitř výpočtu. Tím koordinuje i přepočet spuštěný plánovačem nebo jinou cestou. In-memory fronta přesto zůstává pouze v příslušném procesu.

Když zámek není dostupný, pracovník čeká po dvou sekundách, v součtu nejvýše 600 sekund. Do té doby ponechává požadavek ve frontě. Po vyčerpání čekání vrátí `left`. Po získání zámku požadavek nejdříve vyjme a až potom vykoná. Chybu vykonání zaznamená, označí `error` a může pokračovat dalším požadavkem; vyjmutý neúspěšný požadavek už v mapě nezůstává.

Také zde je limit deseti provedených kol. Po jeho dosažení se případný zbytek zaloguje, ale běžný stav může zůstat `done`. `left` je konkrétně větev vyčerpaného čekání na zámek, nikoli obecné označení každé neprázdné fronty. Získání/uvolnění locku a vyjmutí požadavku leží mimo vnitřní záchyt chyby samotného výpočtu; případné výjimky těchto částí mají řešit vyšší obaly.

## Omezené přepočty po novém jídle

Čas nového jídla `M` určuje dotčené UTC dny přes interval `M−4 h` až `M+4 h`. Půlnoční okraj se zahrnuje, dny se sjednocují. Jídelní výpočty zpracovávají nejvýše včerejší UTC den. Pokud jsou všechny dotčené dny až dnešní nebo budoucí, tento hook jídelní AUC přeskočí. Při směsi staršího a dnešního dne předá celou množinu; vlastní služba pozdější dny odfiltruje.

ISF okno korekcí se vytvoří od nejdřívějšího předaného jídla minus tři hodiny do nejpozdějšího plus pět hodin. Širší pravý okraj odpovídá současnému pravidlu předchozího jídla s pizza efektem. Neznamená, že by tato služba sama určovala nové medicínské prahy; bere konstanty služby ISF.

Při skutečném omezeném ISF výpočtu se konec ještě zkrátí na `now−3 h`, aby doběhlo vyhodnocovací CGM okno. Je-li začátek až za touto hranicí, požadavek se spotřebuje bez spuštění výpočtu. Pozdější doplnění zralých korekcí očekává pravidelná kontrola, nikoli časovač ponechaný v této frontě. Bez platných časů jídel zůstává plný jídelní i ISF přepočet.

## Změny záchrany

Hook dostává starý a nový čas záchrany a vynechá prázdné hodnoty. Bez času skončí. Nejprve vyhledá dotčená jídla, omezí je na ta, která už mají protokol daného účtu, a obnoví je. Chyba této části nezastaví následující pokus o ISF.

ISF se přepočítává pro korekce od nejdřívější záchrany minus tři hodiny do nejpozdější plus tři hodiny, opět s následným omezením na dokončená měřicí okna. Zápis či plánování této obnovy nemění alarmovou cestu. Routerový obal zachytává také chybu samotného naplánování; potvrzená záchrana zůstává uložená.

## Restart, kontrolní běh a diagnostika

Žádná ze tří front není trvalou databázovou tabulkou. Restart odstraní čekající rozsahy v paměti. Pravidelný monitor navazuje jídelní a ISF výpočty a pro IOB volá kontrolu **posledních 24 hodin**. Tato kontrola nedokládá automatickou obnovu libovolně staré změny, jejíž širší přepočet se ztratil při restartu.

Monitor vyhodnocuje interní IOB stav `error` jako selhání; ostatní stavy mohou být evidovány jako zpracovaný požadavek. Proto je při diagnostice potřeba porovnat zdrojový záznam, skutečné řádky odvozených dat a log konkrétního výpočtu. Pouhá úspěšná odpověď na editaci nebo text o naplánování neposkytují stejný důkaz.

## Provedené ověření

67 kontrol provedlo původní stavové funkce a obaly nad vymyšlenými vstupy. Čas, spánek, advisory lock, session, navazující služby i plánování úloh byly výslovné náhrady. Čekání 300/600 sekund bylo simulováno bez skutečného čekání. Vnořené volání během označeného běhu ověřilo slučování, chyby, zrušení a limity kol; nejde o zkoušku skutečných paralelních procesů. Databázová část obnovy záchrany byla přečtena, nikoli vykonána. Produkční záznamy ani připojení k PostgreSQL se nepoužily.

[Přiřazování dávky k jídlu a návrhu](parovani-davek.md) vysvětluje, které vazby se po označení nebo odznačení prostřiku obnovují ještě před těmito přepočty.

## Přestavba jídelních protokolů

[Samostatná kapitola](prestavba-historie-jidel.md) rozepisuje výběr podle osobní DIA, sousedy ±4 h, reset před commitem builderu, mez 30 jídel pro pozadí a týdenní okno 14 dní. Obsahuje i současné rozdíly čítačů a chybových větví.
