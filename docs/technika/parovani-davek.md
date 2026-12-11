# Přiřazení dávky k jídlu a k návrhu

[Technická příručka](README.md) · [IOB a dávky](iob-timeline.md) · [Přepočty po změnách](prepocty-po-zmenach.md) · [API kalkulačky](../api/kalkulacka.md) · [Úplná reference](../reference/backend/parovani-davek.md)

Jedna zaznamenaná dávka může mít dvě různé vazby. `meal_event_id` říká, ke kterému jídlu patří; `bolus_suggestion_id` říká, ke kterému návrhu kalkulačky byla přiřazena. Nejsou zaměnitelné. Vazba na jídlo se využívá při rozlišení inzulinu přiřazeného jídlu od volného IOB a při vyhodnocení jídel. Vazba na návrh slouží k následnému porovnání doporučení a skutečně zaznamenané dávky, včetně výzkumných datových kontraktů.

Sdílená služba `dose_enrichment.py` tyto vazby doplňuje při příjmu dat z mobilní synchronizace i z přímého dávkového zápisu. Sama dávku nevytváří a většinou neprovádí commit. Volající zapisuje dávku a izoluje chyby doplnění vazeb tak, aby neúspěšné přiřazení nezahodilo přijatou dávku. Tato kapitola popisuje aktivní implementaci ve [snímku V1](../zmeny/vydani.md), nikoli původní návrh budoucí funkce.

## Podtyp a výslovně dodaný návrh

Podtyp uložený u nové dávky se vezme z neprázdné hodnoty klienta, jinak z mapy podle přesného jména pera. Nenajde-li se ani tam, zůstane `None` a pozdější výpočet IOB má vlastní rozpoznání názvu a fallback. Tento zapisovací helper nepřevádí velikost písmen ani sám nevaliduje množinu podtypů.

Při výslovně dodaném `bolus_suggestion_id` resolver ověří existenci návrhu a shodu uživatele. Cizí nebo neexistující ID nahradí `None`. Samotný resolver nekontroluje časové okno, přijatý stav, shodu částky ani to, zda návrh již používá jiná dávka. Tyto podmínky se nesmějí automaticky připsat explicitní vazbě jen proto, že je používá oddělené automatické přiřazování.

## Sacharidový snímek při vazbě na jídlo

`set_dose_meal_link` nastaví jídlo a na dávku uloží snímek katalogových sacharidů:

```text
sacharidy snímku = katalogové sacharidy × zadaná porce / výchozí porce katalogu
```

Katalog, sacharidy a obě velikosti porce musejí být dostupné a kladné; jednotka zadané porce se musí přesně rovnat katalogové jednotce. `estimated_carbs` události jídla se zde nepoužívá. Při nesplnění podmínek je hodnota snímku `None`, vazba na jídlo však vznikne a čas snímku se uloží i tak. Čas je **okamžik navázání na serveru**, nikoli automaticky čas dávky nebo jídla.

Snímek chrání uloženou hodnotu proti pozdější změně katalogu či jídla. Samotný vznik snímku ale nedokazuje, že právě tato hodnota byla známa už při dřívějším podání dávky. To je zvlášť důležité u pozdě synchronizované dávky a pro časovou dostupnost výzkumných vstupů. Při opětovném navázání helper snímek vytvoří znovu podle tehdejšího katalogu.

Odpojení jídla vynuluje vazbu, hodnotu i čas snímku a nevyžaduje čtení katalogu. Helper nedělá vlastní commit, flush ani ověření, že předaná dávka a jídlo patří stejnému účtu; odpovídající objekty musí získat volající podle oprávnění a správného účtu.

Číselný helper má omezenou obranu proti neplatným interním objektům: dvě chybějící jednotky se rovnají a `NaN` není výslovně odmítnut. Běžné vstupní modely mají další kontroly; čistá funkce sama není univerzálním validátorem katalogu.

## Dávka hledá jídlo

Automatické párování začíná jen u dávky bez vazby na jídlo, s přesným typem `rapid` a bez prostřiku. Není to širší rozpoznání rychlých názvů používané samotným IOB. Helper sám zde neodmítá příznak smazané dávky; volající jej používá pro odpovídající přijaté dávky.

V aktivní první fázi hledá nesmazaná jídla stejného účtu od 30 minut před časem dávky do 30 minut po něm, hranice včetně. Rozhoduje čas podání dávky, nikoli čas pozdějšího skenu pera. Kandidáty seřadí podle absolutní časové vzdálenosti. Při stejné vzdálenosti zachová pořadí vstupu, pro které dotaz nemá další stabilní klíč.

Pro každého kandidáta se pokusí získat neblokující transakční advisory lock jídla. Nedostupný kandidát přeskočí a může zkusit další jídlo. Pod získaným zámkem spočítá jiné navázané, nesmazané, neprostřikové dávky přesného typu `rapid`. Pokud žádná není, nastaví vazbu i sacharidový snímek, provede flush a vrátí true. Jinak pokračuje dalšími kandidáty. Bez vhodného jídla dávka zůstane volná.

V kódu je i kompatibilní druhá fáze `enable_followup=true`. Vyhledává již obsazené jídlo 30–180 minut před dávkou, obě hranice včetně, a dovolí další vazbu. Ve čtených běžných voláních je výchozí false a vyhledání runtime zdrojů nenašlo explicitní zapnutí. Nelze ji proto popsat jako běžně aktivní automatické přiřazování druhé pizza dávky. Ruční vazba a další označení dávky mají vlastní cesty.

## Jídlo hledá dávku

Zrcadlová funkce řeší situaci, kdy dávka dorazila dříve než jídlo. Jídlo musí mít uložené ID. Předběžně ověří, že už nemá vhodnou rychlou dávku, a načte volné, nesmazané, neprostřikové dávky daného účtu v ±30 minutách od času jídla. Vybere časově nejbližšího kandidáta.

Před zápisem získá tentýž zámek **tohoto jídla** a znovu ověří počet jeho navázaných dávek. Zaneprázdněný zámek nebo nově nalezená dávka znamená přeskočení. Jinak nastaví vazbu/snímek a flushne.

Zámek jídla neřeší samostatně soupeření dvou různých jídel o tutéž volnou dávku. Seznam kandidátů byl načten před získáním zámku a funkce pod zámkem nekontroluje znovu, zda vybraná dávka mezitím nezískala vazbu na jiné jídlo. V syntetické zkoušce změna vazby kandidáta mezi těmito kroky vedla k jejímu přepsání. To prokazuje chybějící kontrolu v této větvi, nikoli četnost či existenci takového souběhu v produkci.

## Automatické přiřazení k návrhu kalkulačky

Automatické doplnění návrhu nikdy záměrně nezačíná u dávky, která už `bolus_suggestion_id` má. Vyžaduje přesný typ `rapid` a neprostřikovou dávku. Kandidátní návrhy patří zadanému účtu, mají `suggested_dose > 0` a vznikly v uzavřeném intervalu ±90 minut od **času dávky**. Čas může ležet na obě strany dávky. Samotný dotaz nevyžaduje zvláštní stav přijetí návrhu.

Cílová částka má toto pořadí:

1. Je-li vyplněno `actual_dose`, použije se přímo.
2. Jinak se použije `suggested_dose` a přičte případné `override_amount`.
3. Bez kladného výsledku kandidát není způsobilý.

`override_amount` je rozdíl proti návrhu, nikoli samostatná dávka. Návrh 6 U s rozdílem +2 U má cíl 8 U; nulový rozdíl stále znamená 6 U. Výslovné `actual_dose=0` nemá fallback na kladný návrh, protože výsledek není kladný.

Kandidát musí splnit absolutní rozdíl částek nejvýše `max(1 U, 20 % cíle)`. Dále nesmí být navázán na jinou dávku. Kontrola obsazenosti návrhu zde počítá i jiné dávky bez filtrování smazání nebo prostřiku; je tedy jiná než kontrola obsazenosti jídla.

Způsobilé návrhy seřadí časová vzdálenost. Jestliže je rozdíl vzdáleností prvního a druhého nejvýše 15 minut, výsledek je nejednoznačný a vazba nevznikne. Nejde o podmínku „druhý návrh je do 15 minut od dávky“; rozhoduje rozdíl obou vzdáleností. Při jediném nebo dostatečně odděleném vítězi se zamkne návrh a zopakuje kontrola obsazenosti. Nedostupný zámek znamená konec bez zkoušení druhého vítěze. Úspěch nastaví ID, flushne a zaloguje částky a časovou vzdálenost.

Tato pravidla jsou heuristika přiřazení historických záznamů. Časová a množstevní shoda sama nedokládá skutečný záměr uživatele a nezaručuje bezchybnou vazbu. Funkce nevytváří nový dávkový návrh, nemění množství podaného inzulinu a není automatickým plošným zpětným dopárováním celé databáze.

## Označení a odznačení prostřiku

`odpoj_prostrik` odstraní vazbu dávky na jídlo včetně snímku a vynuluje návrh. Vrátí původní jídlo, aby volající mohl obnovit jeho odvozené údaje. Samotný helper nekontroluje `is_prime`; rozhodnutí o označení je odpovědností volajícího. Neprovádí commit a neřeší odečet zásoby pera.

Po změně příznaku může `znovu_naparovat_po_prostriku` zkusit tři skupiny obnovy:

- Uvolněná jídla vyhledá pro účet a zkusí zrcadlové přiřazení volné dávky.
- Pro uvolněný návrh vezme volné dávky v jeho ±90minutovém okně a postupně použije běžné automatické párování návrhů. To smí vybrat i jiný vhodný návrh; smyčka končí, když některá dávka získá právě původní uvolněný návrh.
- Odznačené, nesmazané dávky zkusí připojit k jídlu i návrhu, pokaždé jen při chybějící vazbě.

Opakovaná ID jídel a návrhů se zjednoduší na množinu, bez zaručeného pořadí. Každá skupina pokusu používá savepoint a chybu zaznamenává. Následující nezávislý pokus může pokračovat; commit zůstává volajícímu. Vrácený počet označuje nově vzniklé **vazby**, nikoli počet dávek: jedna odznačená dávka může přidat dvě.

## Ověření

67 kontrol vykonalo původní funkce s vlastními syntetickými objekty a výslovnými náhradami výsledků dotazů, zámků, katalogu, flush a savepointů. SQL výrazy vznikly nad minimálními testovacími modely; skutečná databáze ani lock se nepoužily. Kontroly zahrnují obě směrová přiřazení, přednost podtypu, snímek, částky, nejednoznačnost, prostřiky a pokračování po chybě. Změna kandidáta během získání zámku byla záměrná simulace, nikoli test reálných paralelních transakcí.

## Ruční serverová vazba

[Endpoint ruční vazby](../api/insulin.md) používá set_dose_meal_link po ověření vlastnictví, ale neprovádí stejné filtry jako automatické párování. Současný handler nevylučuje prostřik ani nevyžaduje rapid; konkrétní přiřazení prostřiku bylo synteticky vykonáno. Vlastní helper nastavuje vazbu a snímek, není sám klinickou vstupní bránou.
