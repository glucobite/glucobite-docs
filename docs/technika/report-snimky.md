# Jak se porovnávají uložené reporty

[Technická příručka](README.md) · [Životní cyklus reportu](reporty.md) · [Prahy a barvy](../medicina/report-prahy.md) · [Reference](../reference/backend/report-prahy.md)

**Karta CALC-REPORT-SNIMKY.** Aktivní tabulka historických metrik a kompatibilita dřívějších snapshotů. Vlastník: serverové reporty. Ověřeno proti [současnému snímku](../zmeny/vydani.md) 18. října 2026. Platnost se týká popsaného kódu a izolovaných syntetických průchodů, nikoli nezávislého klinického posouzení.

Uložený snímek, v kódu `ReportSnapshot`, obsahuje výběr čísel z reportu. Není archivem všech měření ani celého HTML. Tabulka proto ukazuje, jaké metriky byly k dispozici při jednotlivých sestaveních. Změna čísla mezi řádky sama neříká, proč se změnilo, ani zda je změna klinicky významná.

## Odkud řádky přicházejí

Příprava reportu načte nejvýše 12 snapshotů stejného účtu a stejné délky období, obrátí sestupný výběr do chronologického pořadí a předá jej `_build_snapshot_trend_section`. Výběr nemá další filtr jazyka nebo vynechaných zdrojů. Tyto okolnosti tak může být nutné při výkladu rozdílu zohlednit. [Dotaz a jeho meze](report-priprava.md).

Renderer sám už neřadí, nefiltruje uživatele ani neomezuje počet řádků. Při méně než dvou řádcích vrátí prázdnou sekci. Pro každý další řádek se porovnává pouze bezprostřední předchůdce; chybějící metriku nevyhledává v ještě starším snímku.

`metrics` prochází `decrypt_json`. Nová šifrovaná obálka se dešifruje, starší slovník zůstává čitelný bez přepsání ORM objektu. Pokud původní dešifrování selže, vrací obálku a zaznamená chybu; chybějící metrické klíče pak v tabulce nejsou čísla. Tento renderer sám nevytváří zvláštní uživatelské oznámení „nepodařilo se dešifrovat“. Neplatný pravdivý skalár místo slovníku může naopak způsobit výjimku. Izolovaný test použil skutečné původní šifrovací funkce s novým klíčem pouze v paměti.

## První brána: shodná známá metodika

Přednost má celočíselné pole `metodika`, kromě booleanu. Chybí-li takový údaj, funguje kompatibilní určení podle `generated_at`:

| Datum staršího snímku bez platného pole metodika | Interpretace pro srovnání |
|---|---|
| Před 2. říjnem 2026 | Metodika 1, podíly z počtu čtení |
| 2. října 2026 | Neznámá, protože samotný den neodliší okamžik změny |
| Po 2. říjnu 2026 | Metodika 2, podíly z času se senzorem |
| Datum chybí nebo není rozpoznatelné | Neznámá |

Čas s časovým pásmem se pro toto rozhodnutí převádí do Europe/Prague. Naivní datetime se bere podle svého data; samotná hodnota date se přijímá přímo. Datum zobrazené v tabulce se však formátuje ze vstupního `generated_at` bez dalšího převodu v tomto rendereru. Zobrazení data a metodický převod jsou dvě různé operace.

Přesné explicitní číslo má přednost před datem; helper neomezuje jeho hodnotu jen na 1 a 2. Dva snímky se srovnávají, pokud mají **stejnou a známou** metodiku. Dvě neznámé metodiky se za shodu nepovažují. První řádek nemá šipku; při jiné metodice se u známé současné metriky zobrazí „— (jiná metodika)“.

Tato brána platí pro standardní TIR, osobní TIR, GMI, CV a GRI. TDD ji nepoužívá, protože změna metodiky procent nebyla změnou výpočtu TDD. Jde o programové pravidlo kompatibility, nikoli o statistický test srovnatelnosti všech okolností obou období.

## Druhá brána: osobní cíl

Osobní TIR potřebuje navíc uložené číselné `target_low` a `target_high` u obou snímků. Každá dvojice mezí se porovnává s tolerancí: rozdíl alespoň 0,05 mmol/L znamená „— (jiný cíl)“. Chybějící mez nebo hodnota TIR vede k pomlčce bez delty. Metodická brána má přednost před vysvětlením změny cíle.

Osobní TIR se barvou nehodnotí. Standardní TIR používá stále stejné meze, takže změna osobního cíle sama jeho šipku neblokuje. Pokud starší snímek nemá standardní TIR, nebere se za náhradu osobní číslo; buňka říká „nelze hodnotit“. Boolean se za číselný TIR nebo mez nepřijímá.

## Co přesně znamená šipka

Pro srovnatelnou dvojici je `delta = současná hodnota − předchozí hodnota`. Absolutní rozdíl **menší** než práh dává vodorovnou šedou šipku bez delty. Na hranici nebo nad ní se zobrazí směr a rozdíl na jedno desetinné místo.

| Metrika | Práh pro směrovou šipku | Jednotka rozdílu |
|---|---|---|
| Standardní a osobní TIR | 0,5 | Procentního bodu |
| CV | 0,5 | Procentního bodu |
| GMI | 0,1 | Procentního bodu |
| GRI | 1 | Bodu skóre |
| TDD | 1 | U/den |

Všechny šipky této tabulky jsou **šedé, bez hodnocení zlepšení či zhoršení**. Obecný helper umí i hodnotící barvu, ale tato sekce jej tak nevolá. Prahy jsou vlastní zobrazovací pravidlo, nikoli minimální klinicky významná změna. Průměrná glykémie a aktivita senzoru zde šipku nemají.

Rozdíl TIR z 70 na 71 je +1 procentní bod, ne relativní růst o 1 %. Chybí-li jedna hodnota, helper nepočítá rozdíl proti nule. Známé číslo přitom může zůstat viditelné i bez šipky.

## Buňky, barvy a zaokrouhlení

Standardní TIR má zelenou od 70 %, jinak žlutou. CV má zelenou do 36 % včetně, jinak žlutou. Osobní TIR a GMI jsou bez tohoto hodnocení. Přesné prahy, zdroje a rozdíl nerovnosti pro TIR uvádí [společná karta](../medicina/report-prahy.md).

Průvodní věta samotné aplikace říká, že barvou hodnotí „jen mezinárodní TIR“, ale následující vysvětlení i kód zbarvují také CV. Aktuální dokumentace proto výslovně popisuje obě metriky. Textový rozpor je evidován jako FIND-D3-610; kód aplikace nebyl při dokumentování změněn.

Buňky formátují většinu hodnot na jedno desetinné místo, průměr na dvě a aktivitu senzoru na celé procento. Podle změny run2b projde každá číselná buňka `_carka_d89`, takže český report píše desetinnou čárku a anglická technická větev tečku. Obecný `_cell` přijme i boolean jako Python číslo, zatímco `_num` jej pro TIR a meze odmítne. Nejde tedy o úplnou validaci všech metrik. Chybný typ v odčítání může vyvolat výjimku; nečíselná samostatná buňka se obvykle zobrazí jako pomlčka.

## Příklady

| Dvojice snímků | Výsledek |
|---|---|
| Stejná metodika, standardní TIR 70 → 71 | Šedá ↑ +1,0; barva buněk se posuzuje samostatně |
| Stejná metodika, TIR 70 → 70,4 | Vodorovná šedá šipka; ne důkaz nulové změny |
| Osobní TIR 80 → 85, jiná horní mez | Obě hodnoty mohou být vidět, delta potlačena „jiný cíl“ |
| Metodika 1 → 2, známé GMI | GMI bez srovnávací delty, „jiná metodika“ |
| Stejná dvojice, TDD 30 → 31 | TDD stále může ukázat ↑ +1,0 U/den |
| Standardní TIR chybí | „Nelze hodnotit“, žádná záměna za osobní TIR |

## Formát rozdílu krevního tlaku

Samostatný `_bp_delta_txt` používá již určený trend systoly. Datová vrstva rozlišuje rising/falling podle nezaokrouhleného rozdílu většího než 5 mmHg. Pokud předaná delta zaokrouhlená na desetinu už vypadá jako 5,0, formatter napíše „+>5“ nebo „−>5“, aby údaj neodporoval podmínce trendu. Velikost 5,4 zůstane 5,4; celé číslo 10 se vypíše bez desetiny. Jazyk cs používá čárku, ostatní tečku.

Znaménko je převzato z příznaku trendu, ne z předané delty. Helper proto sám nedokazuje překročení prahu: i rozporné nulové číslo by při přímém volání dostalo text >5. Skutečný volající jej používá ve větvi rising/falling. Práh 5 mmHg je zde popsané pravidlo projektu, nikoli odborně ověřená minimální významná změna.

## Ověření

Společné dokumentační ověření má 166 kontrol původních funkcí: běžné a hraniční barvy, chybějící údaje, změnu cíle/metodiky, osobní a standardní TIR, neutrální šipky, sdílenou tabulku a věkové zařazení. Původní šifrování skutečně zpracovalo smyšlené snapshoty bez mutace vstupní obálky. Žádná reálná databáze, pacient, konfigurace ani celý HTML report nebyly použity. Náhradou byl pouze datový nosič řádku a značka citace. [Výsledek a omezení](../vyvoj/overeni-dokumentace.md#overeni-report-prahy).


## Jak se metriky vybírají před uložením

[Producent snímku](report-datova-cache-a-snapshot.md) ukládá vedle osobního TIR také známý standardní TIR, meze cíle a metodiku 2. None vynechá; ADRR0 je sentinel a nekladná TDD se nezapisuje, jiné známé nuly se zachovají. Při méně než deseti pokrytých dnech se GMI vynechá. Zápis používá účet, místní den sestavení a délku období; další zápis téže kombinace přepíše metrics. Výběr čísel při ukládání a zdejší brány srovnání jsou dvě navazující operace.
