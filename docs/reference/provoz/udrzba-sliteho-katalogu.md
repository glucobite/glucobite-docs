# Označení slitého OFF katalogu k novému stažení

[Reference](../README.md) · [Základní import veřejných potravin](../backend/seed-potravin.md) · [Služby katalogu](../backend/katalog-sluzby.md)

**Vlastník oblasti:** vývoj / provozní údržba veřejného katalogu.

Skript `backend/scripts/katalog_slite_stale.py` vybírá konkrétní skupinu záznamů veřejných potravin a nabízí přehled, zálohu nebo označení k novému stažení. Vlastní zápis vyprázdní `last_fetched_at` a nastaví `updated_at`; sám položky neslučuje, nestahuje obsah ani neupravuje názvy nebo sacharidové údaje. Název „slité“ zde odpovídá níže uvedenému výběrovému predikátu, nikoli nově ověřené historii každého produktu.

Popsán je celý současný soubor o 125 řádcích k 6. listopadu 2026. SHA-256 je `2275f9b937a5fbe1e8e1efbca181f75cba0d37c67d050e835ea0ce7cafca550e`. Zahrnuto je pět vlastních funkcí a modulový kontext. Skript, SQL, databáze ani jeho závislosti nebyly spuštěny. Skutečné produkty, katalogy, zálohy, prostředí a provozní cesty nebyly otevřeny.

## Režimy a rozhraní

| Volba CLI | Režim předaný do `proved` | Vlastní účinky při neprázdném výběru |
|---|---|---|
| Bez obou příznaků | `nanecisto` | Výběr a textový přehled; žádná vlastní záloha, UPDATE ani commit. |
| `--zaloha` | `zaloha` | Uložení JSON zálohy vybraných celých řádků; bez vlastního UPDATE a commit. |
| `--ostre` | `ostre` | Nejdřív JSON záloha, potom UPDATE a commit. |
| Oba příznaky | `ostre` | Zápisový příznak má přednost; parser je nezakazuje jako vzájemně výlučné. |

`--zaloha-dir` předává cestu jako text. Pevný výchozí adresář zůstává neprůhledný a zde se neopisuje. Vlastní CLI nemá výběr uživatele, limit počtu řádků ani zvláštní potvrzovací krok. Tato reference není návodem provést údržbu nad skutečnými daty.

Prázdný seznam kandidátů vrací výsledek bez zálohy, UPDATE nebo commitu ve všech režimech. Samotné slovo „záloha“ tedy neznamená, že soubor vždy vznikne. Náhled je bez vlastního DML; při předání cizí session do `proved` z toho nelze odvozovat její autoflush, oprávnění nebo další účinky.

<a id="symbol-c2cc29e4072af9b3"></a>
## Uložení zálohy: `_zapis_zalohu`

**Identita:** `SYMBOL-c2cc29e4072af9b3`. Současné i původně uložené umístění: řádky 51–57. `zaloha_dir` nemá anotaci, `obsah` má anotaci `dict`, deklarovaný návrat je `str`.

Nepravdivou hodnotu `zaloha_dir`, včetně `None` či prázdného textu, nahradí konstantou výchozího adresáře. Vytvoří `Path` a adresář včetně rodičů; existující adresář je povolený. Jméno souboru skládá z prefixu zálohy, pevného označení skriptu a časového razítka získaného v UTC. Časový formát obsahuje datum, čas, mikrosekundy a označení `Z`; přípona je `.json`.

Obsah serializuje pomocí JSON s `ensure_ascii=False`, odsazením jednoho znaku, `default=str` a zápisem v UTF-8. Vrací text cesty, nikoli ověření obnovitelnosti nebo načtený soubor. Převod nestandardních hodnot na text není obecně typově vratná serializace.

**Chyby a účinky:** Vytvoření adresáře, serializace nebo zápis mohou selhat; vlastní catch není. Není zde dočasný soubor, výlučné vytvoření, atomická výměna ani ověření zpětným načtením. Po chybě může zůstat adresář nebo částečný soubor. Obnovovací funkce v tomto modulu není.

**Volající:** `proved`, pouze pro neprázdné režimy `zaloha` a `ostre`. Konkrétní záloha nebyla vytvořena ani čtena.

<a id="symbol-3fa331139c0a045a"></a>
## Výběr a případné označení: `proved`

**Identita:** `SYMBOL-3fa331139c0a045a`. Umístění: řádky 60–90. Jde o asynchronní funkci s neanotovanou `session`, klíčovým parametrem `rezim` typu `str` a defaultem `nanecisto`; neanotovaný `zaloha_dir` má default `None`. Deklarovaný návrat je `dict`. Samotné zavolání vytvoří korutinu, vlastní práce nastává při čekání na ni.

### Kandidáti a návrat

Povoleny jsou přesně režimy `nanecisto`, `zaloha` a `ostre`. Jiná hodnota vyvolá `ValueError` ještě před výběrovým dotazem.

Výběr čte celé řádky `public_foods`, omezuje je na softwarový zdroj `off`, vyžaduje `barcode IS NOT NULL`, `source_id IS NOT NULL`, jejich vzájemnou nerovnost a `last_fetched_at IS NOT NULL`. Řadí podle `id`. Neověřuje původ sloučení, platnost kódu ani správnost nutričního údaje. V tomto souboru není limit, stránkování, uživatelský filtr ani zámek řádků.

Celý výsledek materializuje a převádí z mapování řádků na slovníky. Vrácený slovník má pole:

| Pole | Význam |
|---|---|
| `rezim` | Vybraný režim. |
| `id` | Seznam ID vybraných kandidátů. |
| `kandidatu` | Délka tohoto seznamu. |
| `zmeneno` | Zpočátku nula; po úspěšném zápisovém toku `rowcount` s náhradou nepravdivého výsledku nulou. |
| `zaloha` | Zpočátku `None`, případně text cesty k uložené záloze. |
| `radky` | Pět údajů pro tisk: `id`, `barcode`, `source_id`, `name`, `carbs_per_100g`. |

Tyto sloupce jsou popisem softwarového schématu, nikoli přečtenými produktovými hodnotami. Návratový přehled má jen uvedených pět údajů řádku, zatímco záloha dostává všechny sloupce původního výběru spolu s označením skriptu.

### Pořadí účinků a selhání

`nanecisto` nebo prázdný seznam ID se vrátí okamžitě s počátečními počty. V jiném neprázdném režimu se nejprve uloží záloha. `zaloha` pak skončí. `ostre` provede UPDATE pro vybraná ID s podmínkou `last_fetched_at IS NOT NULL`: nastaví je na SQL `NULL` a `updated_at` na databázové `now()`. Potom čeká na `session.commit` a teprve po jeho úspěchu zapíše počet změn do návratu.

UPDATE znovu neověřuje původní `source`, kódy nebo jejich nerovnost. Nejde o kontrolu nezměněné verze celého řádku. Mezi výběrem, zálohou a změnou tedy není v tomto souboru doložen jediný atomický celek ani ochrana proti souběžné změně. Záloha zachycuje vybrané podklady, ne nutně stav těsně před UPDATE. Výpis vychází z původního seznamu a záznamy po zápisu znovu nenačítá.

`rowcount` může záviset na driveru. `None` nebo nula přejdou přes náhradu na nulu; jiný pravdivý výsledek, včetně případného záporného počtu, se neopravuje. Skript neověřuje, že počet změn odpovídá počtu kandidátů.

**Chyby:** Žádný vlastní catch nebo rollback není. Chyba zálohy zabrání následnému UPDATE, ale může zanechat soubor či adresář. Chyba UPDATE nebo commitu nastane až po uložení zálohy; soubor zůstává a modul sám obnovu neprovádí. Přesné chování transakce a úklidu dodané session nebylo v importované implementaci čteno. Záloha sama nezaručuje obnovu ani atomické vrácení změn.

**Volající:** `_run`. Jiná externí volání nebyla doložena; při použití vlastní session odpovídá transakční životní cyklus jejímu volajícímu.

<a id="symbol-139a952f1d30e41b"></a>
## Textový přehled: `_vypis`

**Identita:** `SYMBOL-139a952f1d30e41b`. Umístění: řádky 93–104. Vstup `v` má anotaci `dict`, deklarovaný návrat je `None` a funkce je synchronní.

Vypíše označení skriptu a režim, počet kandidátů a původní přehled jejich pěti údajů. ID má šířku šesti znaků pouze pro zarovnání; název se tiskne reprezentací. Pokud je uložena cesta zálohy, vypíše ji také. V režimu `ostre` tiskne počet označených položek, i když je seznam prázdný.

V ostatních režimech s neprázdným výběrem tiskne pevné upozornění „Nic nezapsáno“ a odkaz na `--ostre`. V režimu `zaloha` tato věta nepopírá už vytvořený JSON soubor; žádný UPDATE proveden nebyl. Není to ověření skutečného databázového stavu nebo úspěšné obnovy.

Chybějící klíč výsledku, neslučitelný typ při formátování nebo chyba tisku nejsou zachyceny. Výstup může zůstat částečný. Protože `_run` tiskne až po návratu z `proved`, tisk může selhat i po dokončeném commitu; nevyvolá tím vlastní rollback. Skutečný výpis a jeho produktové hodnoty nebyly čteny.

<a id="symbol-87c8aa23b6e72b17"></a>
## Relace a výpis: `_run`

**Identita:** `SYMBOL-87c8aa23b6e72b17`. Umístění: řádky 107–111. `rezim` a `zaloha_dir` mají anotaci `str`, deklarovaný návrat je `None`; funkce je asynchronní.

Uvnitř funkce importuje `AsyncSessionLocal`, vstoupí do jednoho asynchronního kontextu relace a předá ji do `proved`. Na výsledek počká a potom jej předá do `_vypis`. Vlastní opakování, další commit, rollback nebo izolace tiskové chyby zde nejsou. Kontext je hranicí úklidu při odchodu, ale implementace session nebyla přečtena ani spuštěna.

<a id="symbol-ede12716c6dd6d57"></a>
## Parser a režim: `main`

**Identita:** `SYMBOL-ede12716c6dd6d57`. Umístění: řádky 114–121. Nemá formální argumenty a deklaruje návrat `None`; argumenty přebírá přes `argparse`.

Popis parseru odvozuje z první řádky modulového docstringu; jeho obsah zde nebyl použit jako důkaz chování. Přidá dva nezávislé příznaky `store_true`, `--zaloha` a `--ostre`, a textovou cestu `--zaloha-dir`. Po načtení argumentů zvolí přednostně `ostre`, jinak `zaloha`, jinak `nanecisto`, a spustí `_run` přes `asyncio.run`.

Neplatné argumenty a nápovědu řeší parser svým ukončením. Žádné vlastní mapování chyb na návratové kódy nebo ošetření již běžící událostní smyčky není. CLI nebyla spuštěna, ani pro získání nápovědy.

<a id="local-pymodule-backend-scripts-katalog-slite-stale-py"></a>
## Modulový kontext a důkazní meze

Původní lokální klíč `LOCAL:PYMODULE:backend/scripts/katalog_slite_stale.py` zůstává modulovým kontextem, nikoli novou kanonickou identitou nebo šestou funkcí. Pět helperů zachovává původní ID a historické pozice oddělené od současného čtení. Shodný historický a současný celý otisk není důkazem obnovení cizích významových kontrol nebo provozního běhu.

Na úrovni modulu jsou importy standardních knihoven a SQLAlchemy `text`, konstanty a vytvoření objektu výběrového SQL. Vlastní `main` je pod `__main__` na řádcích 124–125. Databázová session se importuje až v `_run`; z toho však nelze odvozovat bezúčinkovost všech dřívějších importů. Žádná importovaná implementace nebyla touto prací nově přečtena nebo vykonána.

## Ruční hranice — `NOT_EXECUTED`

| Situace | Očekávání z četby |
|---|---|
| Neznámý režim předaný přímo do `proved` | `ValueError` před dotazem. |
| Žádný kandidát v libovolném režimu | Žádná vlastní záloha, UPDATE nebo commit. |
| Pouze režim zálohy s kandidáty | JSON soubor vznikne, žádný vlastní UPDATE; pevná věta „Nic nezapsáno“ nesmí být čtena jako absence souboru. |
| Oba CLI příznaky | Přednost má `ostre`; nejedná se o vzájemně výlučné volby. |
| Selhání zálohy | UPDATE nenásleduje; mohou zůstat částečné souborové účinky. |
| Selhání UPDATE, commitu nebo následného tisku | Záloha sama neprokazuje návrat do původního stavu; přesné databázové účinky nejsou tímto čtením vykázány. |

Žádná skutečná záloha, katalog ani provozní údaj nebyly otevřeny. SQL dotaz, oprava, test ani skript nebyly provedeny. Příklady nejsou provozní, bezpečnostní nebo datové potvrzení a nedávají doporučení spustit skript nad skutečným katalogem.
