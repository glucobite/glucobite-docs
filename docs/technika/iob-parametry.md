# IOB: uložení parametrů a jejich časová platnost

[Migrační původ parametrů 0101](migrace-parametru-a-odhadu-iob-0101-0102.md) odděluje vytvoření schématu, zachovávající seed a následnou časovou volbu služby.

[Technická příručka](README.md) · [Ovládání nastavení](../uzivatel/nastaveni-iob.md) · [Rovnice IOB](../medicina/iob.md) · [Datový slovník](data/parametry.md) · [Všechny funkce](../reference/backend/iob-parametry.md)

`backend/services/iob_parametry.py` spravuje konkrétní nastavení každého účtu a předává výpočtům tabulku DIA a vrcholu pro požadovaný čas. Nemění vzorec zbývajícího účinku inzulinu. Jeho účelem je, aby nový účet dostal projektovou předvolbu a dřívější účet zachoval doložené nastavení; pozdější osobní změna má vlastní okamžik účinnosti.

Aktuální stav odpovídá [snímku V1](../zmeny/vydani.md). Migrace 0101 vytvořila šablony a historii účtů, následná oprava doplnila mimo jiné odmítnutí duplicitního podtypu v jednom požadavku. Historie rozhodnutí je vedena mimo čistopis. Správa parametrů správcem je podporována argumentem služby a popisem zdroje, ale v přečteném routeru není samostatný administrační endpoint; tato možnost se proto nepředkládá jako hotové ovládání v dohledu.

## Šablona, skutečné nastavení a předvolby

`iob_parameter_sets` obsahuje verze šablon. Helper vybere nejvyšší číslo verze, její nalezené podtypy doplní nad základní tabulku v1 a vrátí výsledek. Prázdná tabulka znamená konstantu v1. Pole `valid_from` zde není filtrem budoucího nabytí účinnosti; výběr rozhoduje podle čísla verze. Chybějící podtyp vyšší verze se doplní z v1, nikoli z předchozí databázové verze.

`user_iob_settings` uchovává vlastní řádky účtu. Obě registrační cesty v `AuthService` kopírují šest hodnot nejnovější šablony v téže transakci jako vznik účtu. Zdroj je `vychozi_vN`. Kopírovací helper pouze přidává řádky, neprovádí commit a není samostatně idempotentní; volající jej používá při založení účtu.

Aktuální v1 a samostatná předvolba 5 h převzatá z jiného open-source systému pro řízení pumpy vypadají takto. Jde o implementované projektové sady, nikoli osobní léčebné doporučení.

| Podtyp | v1 / Loop: DIA / vrchol v min | Předvolba 5 h: DIA / vrchol v min |
|---|---:|---:|
| Fiasp | 360 / 55 | 300 / 55 |
| Lyumjev | 360 / 55 | 300 / 45 |
| NovoRapid, Humalog, Apidra, other | 360 / 75 | 300 / 75 |

Původní kompatibilní tabulka je samostatně uvedena v [matematice IOB](../medicina/iob.md). Migrace ji zapisovala existujícím účtům jako `source=migrace`. Nová šablona automaticky nepřepisuje vlastní aktivní řádky účtů.

Název předvolby v odpovědi se odvozuje z hodnot: zdroj migrace má přednost a zobrazí `prevzato`; jinak přesná shoda s v1 znamená `loop`, shoda s předvolbou 5 h hodnotu této předvolby (výčet je v [API IOB](../api/iob.md)), ostatní `vlastni`. Uživatelské ruční zadání stejné dvojice proto může mít popisek `loop`, aniž by ztratilo původ změny `uzivatel`.

## Výběr podle času

Každý odpojený `Radek` obsahuje podtyp, DIA, vrchol, zdroj, začátek platnosti, odvolání, ID a poznámku. `EfektivniIobParametry` řadí historii podtypu podle začátku platnosti a ID; chybějící začátek je nejstarší. Naivní datetime opatří UTC, již zónovaný ponechá v jeho pásmu. Hodnoty převádí na celá čísla, ale konstruktor je znovu nevaliduje proti povoleným mezím.

Pro výpočet v čase `t` platí následující pořadí:

1. Vybere se poslední řádek, jehož začátek je nejvýše `t` a odvolání je prázdné nebo přísně za `t`.
2. Pokud `t` leží před všemi známými začátky, použije se nejstarší řádek i zpětně. To zachovává migrovanou minulost.
3. Pokud už dřívější řádky existují, ale všechny relevantní byly odvolány bez náhrady, použije se náhradní tabulka.
4. Chybí-li podtyp úplně, použije se náhradní tabulka; pro neznámý podtyp helper spadá na její NovoRapid.

Při změně přesně v `t` má nový řádek `created_at=t` a starý `revoked_at=t`. Starý už v tomto okamžiku neplatí, nový ano. Výsledek těsně před hranicí si zachová původní hodnoty.

`aktualni()` používá zvláštní režim bez konkrétního času: vezme poslední neodvolaný řádek, neporovnává jeho začátek s hodinami serveru. Běžná zapisovací cesta tvoří řádky s aktuálním časem. Pokud má každý podtyp nejvýše jeden neodvolaný řádek, objekt si tabulku připraví jednou a používá ji i pro dřívější časy. Vrácená tabulka je interní mapa; konzumenti ji mají používat jako vstup, ne ji měnit.

Maximální DIA se bere ze všech historických řádků i současné tabulky. I dříve odvolaná DIA 540 minut může držet dávkové vyhledávací okno na 540 minutách, přestože dnešní sada má 360. Tím se při historickém přepočtu neztratí dříve relevantní dávky.

## Chybějící nastavení a přesný fallback

Služba načte všechny řádky jednoho uživatele. Nejnovější databázovou šablonu dotazuje navíc jen tehdy, když alespoň jeden ze šesti podtypů nemá **žádný historický řádek**. Účet bez jakékoli historie dostane `bez_nastaveni=true`, verzi `sablona-vN` a varování do logu. Částečně chybějící podtypy mají jiné varování; existující historie se doplní náhradní sadou.

Pokud všech šest podtypů nějakou historii má, ale všechny řádky určitého podtypu jsou odvolány, tento požadavek na nejnovější šablonu nevznikne. Náhradní tabulkou objektu zůstává konstanta v1. Takový účet má stále `bez_nastaveni=false`. Syntetická zkouška s vyšší databázovou šablonou to potvrdila. Tuto krajní situaci nelze ztotožnit s účtem zcela bez řádků; běžná změna parametru vždy vkládá náhradu.

Cache verze pro účet s historií má tvar `nejvyšší_id–počet_řádků–počet_odvolaných`. Nový nebo odvolaný řádek ji změní. Není to obsahový hash všech hodnot a nebyla navržena jako detekce ruční změny sloupců na stejném ID mimo standardní službu.

## Validace a uložení

Povolených je šest podtypů: `fiasp`, `novorapid`, `humalog`, `apidra`, `lyumjev`, `other`. DIA musí být 240–540 minut po 15. Vrchol Fiasp/Lyumjev musí být 35–100, ostatní 50–120, po pěti minutách. Současně platí `peak <= DIA/2 − 5`. Platná DIA pod 300 minut vrací varování `dia_pod_5h`, ale uložit jde. Při chybách mezí se varování nepřidává. Neznámý podtyp se odmítne okamžitě.

Služba nejdříve zvaliduje celý požadavek. Teprve pak kontroluje opakovaný podtyp a vrací `duplicitni_subtyp`. Při jakékoli takové chybě se nezačne měnit historie. `NeplatneParametry` nese všechny čtveřice kód/podtyp/DIA/vrchol; router je převádí na HTTP 422 s českým nebo anglickým textem. Slovenština zde používá české hlášky. Neznámý kód se jako text vrátí beze změny.

Při `predvolba=vychozi` služba ignoruje číselné hodnoty položek a načte pro vyjmenované podtypy nejnovější šablonu. Ostatní předvolby sama nerozepisuje. Router pro pevné předvolby Loop a 5 h doplňuje pouze chybějící DIA/vrchol; výslovně poslané hodnoty mají přednost a stále musejí projít validací. Prázdný seznam u těchto předvoleb nebo `vychozi` router rozvine na všech šest podtypů; prázdné `vlastni` odmítne.

Pro každý měněný podtyp se porovná poslední aktivní řádek. Jsou-li čísla stejná, nevytváří se nový řádek, neodvolává starý a nemění se ani jeho zdroj nebo poznámka. Varování k platným číslům se však vrátit může. Při rozdílu se odvolají všechny nalezené aktivní řádky podtypu a vytvoří se jeden nový se stejným časem hranice. Načtení a změna nejsou chráněny zvláštním řádkovým zámkem v této službě.

Při skutečné změně se vytváří audit `iob.nastaveni.zmena` s aktérem, cílovým uživatelem, hodnotami před/po, předvolbou a poznámkou. Commit provádí volající. Router po commitu naplánuje přepočet od přibližně devíti hodin před změnou do současnosti; jednotlivé historické body nadále vybírají vlastní časově platnou sadu. Potom znovu načte aktuální nastavení a vrátí počet změněných podtypů a případná varování.

## Odpověď pro mobil a text v reportu

`GET /api/v1/iob/nastaveni` vrací úplnou tabulku šesti podtypů, podrobné položky se zdrojem a začátkem platnosti, cache verzi, maximální DIA, obě konstantní předvolby, číslo náhradní šablony, validační meze a posledních **50 řádků historie napříč podtypy**. Omezení se vztahuje k odpovědi; pro samotný časový výběr služba načetla celou historii.

`radek_reportu` vytváří text o **aktuálních** parametrech vybraného podtypu, s popisem výchozí/migrované/uživatelské/správcovské změny a případným datem. Nepřijímá čas reportovaného historického měření, proto se takový popisek nesmí zaměnit za sadu použitou pro každý starý bod grafu. Neznámý podtyp se v tomto textu nahradí NovoRapidem. Český i anglický formát čísel hodin používá při desetinném výsledku čárku podle současné implementace.

## Rozsah provedeného ověření

65 dokumentačních kontrol použilo původní validační a časové funkce, skutečné SQLAlchemy modely a původní databázové dotazy nad samostatnou SQLite databází pouze v paměti. Asynchronní session byla obalena synchronní izolovanou session a auditní repository bylo výslovně nahrazeno záznamníkem. Ověřeny byly dvě oddělené identity účtů, šablony, změny a odvolání, číselné hranice, chyby bez zápisu, auditní payload a API popis. Nešlo o produkční databázi, PostgreSQL transakční souběh, HTTP průchod nebo nové ověření na telefonu.

Samostatný [odhad náběhu nanečisto](iob-nabeh.md) čte současnou sadu a ukládá vlastní výsledek. Jeho hypotetický návrh nevolá uložení parametrů a nemění historii účtu.

[Přestavba časové osy](iob-timeline.md) vysvětluje výběr dávkového okna, kotvu a důvod, proč přijatý požadavek na přepočet ještě není potvrzeným dokončením.

[API IOB](../api/iob.md) doplňuje přesné strukturální meze požadavku a převod chyb, pořadí commitu a plánování přepočtu.

Mobilní protějšek a odlišný výběr parametrů historických grafů popisuje [Aktivní inzulin v telefonu](iob-mobil.md).


## Reportový limit párování

[Večerní párování dávky a hypo](report-vecerni-parovani.md) čte skutečné parametry platné v čase dávky, ale při jejich nedostupnosti má výslovný fallback na šablonu v1 a označený původ. Tento reportový None kontrakt není obecný starší None kontrakt čisté IOB služby. Limit je DIA pro časové přiřazení, ne nový výpočet IOB ani důkaz příčiny.
