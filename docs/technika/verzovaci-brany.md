# Verzovací brány sestavení a nasazení

Dvě místní CLI kontroly porovnávají zapsané verze a deklarovaný dopad změn. Jejich výsledek není živé ověření serveru, telefonu, hodinek ani klinické správnosti. Tato kapitola vznikla čtením kódu; žádná brána, aplikace, test, build nebo deploy nebyl při dokumentování spuštěn.

Úplné jednotlivé popisy jsou v [referenci tabulkové brány](../reference/provoz/brana-co-bezi.md) a [referenci kompatibility APK](../reference/provoz/brana-kompatibility-apk.md). Návazný [sestavovací obal klientů](klientske-sestavovaci-skripty.md) určuje, kdy se tyto kontroly skutečně požadují.

## Rozsah a identita

`check-co-bezi.py` má na HEAD `e629a258b` (18. 11. 2026) 636 řádků a 20 vlastních definic. `check-kompatibilita-apk.py` má 359 řádků, devět definic.

Původních 29 raw identit, jmen, signatur i rozsahů zůstává zachováno. Nový úzký AST potvrzuje jejich skutečné deklarace; neobsahuje žádnou anonymní lambda definici. `main` v každém souboru je skutečný řídicí vstup, volaný blokem `__main__`; nezavádí se další umělá module-entry identita. Přesné offsety rozlišují AST sloupce v UTF8 bajtech, absolutní bajty souboru, Unicode codepointy a UTF16. V češtině a emoji se tyto jednotky obecně nerovnají.

Oba soubory používají standardní knihovnu. Čtou texty a tisknou stav; neprovádějí vlastní Git mutace, HTTP, SQL nebo import webové aplikace. Jde o smlouvu jejich zdroje, nikoli výsledek nového CLI běhu.

## CO BĚŽÍ: vstupy a první vrstva

Výchozí vstup je `docs/BACKLOG.md` v kořeni odvozeném z umístění skriptu. `--repo` mění kořen všech repo zdrojů, `--backlog` jen konkrétní tabulkový soubor. `--jen` přijímá čárkami oddělené `backend,dohled,apk,widget`; výchozí jsou všechny čtyři.

Z nadpisu s podporovaným textem CO BĚŽÍ nebo CO JE V REPU se vytáhne datum ve tvaru `YYYY-MM-DD`. Není to test kalendářní platnosti. Vybere se první odpovídající sekce a první tabulka za ní. Řádky se dělí prostým znakem `|`; podporovaný oddělovač se vynechá a tabulka končí prvním nepipe řádkem po začátku. Escapované pipes nebo libovolná struktura Markdownu se obecně neparsují.

| Součást | Textový zdroj verze | Kde první vrstva hledá verzi v tabulce |
|---|---|---|
| Backend | `backend/build_info.py`, `BACKEND_VERSION` | Druhá buňka řádku s prefixem Backend |
| Dohled | `admin-dashboard/app/versions.py`, `DASHBOARD_VERSION` | Druhá buňka řádku s prefixem Dohled |
| APK | `mobile/pubspec.yaml`, `version: x.y.z+N` | Celý řádek s prefixem APK |
| Widget | `manifest.xml`, atribut version uvnitř iq:application | Druhá buňka řádku s prefixem Widget |

Řádka se hledá podle prefixu vyčištěné první buňky, ne podle přesné rovnosti názvu. První match vyhrává. Očištění odstraní `**`, backticky a vnější mezery. Hranice verze odmítají sousední číslici, tečku či plus; nejsou obecným jazykovým tokenizérem.

U APK tedy může první vrstva najít současnou verzi také v poznámce o postaveném souboru, zatímco jiná část řádku popisuje starší instalaci. Takové čtení je záměrně odlišné od pozdějšího sloupce Nasazeno. Samotná shoda neříká, že právě tuto APK má telefon.

Přeškrtnuté úseky `~~…~~` odstraňuje až helper tvrzení používaný druhou vrstvou. První vrstva používá jednodušší očištění a takový text z něj nevyřazuje. Obecnou větu z úvodního komentáře o ignorování přeškrtnutí proto nelze vztáhnout bez omezení na obě vrstvy.

## CO BĚŽÍ: druhá vrstva a evidence

Druhá vrstva vyžaduje hlavičku s rozpoznaným sloupcem **Nasazeno**. Sloupec **Čím ověřeno** je volitelný. Evidence jednotlivých součástí se čte jako datované pipe řádky v pořadí souboru; nic ji netřídí podle času. „Poslední řádek“ proto znamená poslední rozpoznaný řádek tohoto textu.

| Tvrzení | Skutečná kontrola | Mez |
|---|---|---|
| Nasazeno | První verze v buňce se musí rovnat verzi poslední evidenční řádky. | Build evidence sama neprokazuje instalaci. |
| Otisky v Nasazeno | Každý uvedený 8/12/16hex token se porovná s tokeny téže poslední řádky. | Přítomnost hashe nebo commitu není povinná; neověřuje se binárka či Git objekt. |
| Backend schéma | Pokud buňka obsahuje podporovaný token schématu, hledá se jako samostatná pipe buňka poslední evidence. | Chybějící údaj se tímto pravidlem nevynucuje. |
| Čím ověřeno | Uvedené verze musí být známé v celé evidenci nebo se rovnat současné textové repo verzi; hex tokeny musí znát evidence. | Zbytek volného textu se výslovně přizná jako neověřitelný. |
| Testy backend/mobil | Číslo z hlavičky changelogu poslední evidované verze se hledá v tabulkovém řádku Testy. | Nesčítají se výsledky testovacího běhu a žádný test se nespouští. |
| Datum nadpisu | Řetězec data nesmí být lexikograficky starší než nejnovější datum z posledních řádek vybraných evidencí. | Nejde o dnešní hodiny, živé nasazení nebo kontrolu všech historických řádek. |

Jeden tabulkový údaj může nejprve přidat shodu verze a potom i rozpor hashe. Počet zelených hlášení tedy není počet nezávislých úspěšných testů.

APK instalační údaj je jen textový marker v hlavičce changelogu; brána výslovně přiznává, že jde o zapsané hlášení, nikoli měření telefonu. Od commitu `e629a258b` (18. 11. 2026, skript je jen v repozitáři) brána za marker považuje jen celé slovo „nainstalováno“ (velkými i malými písmeny, s „á“ i bez něj, ne „nenainstalováno“); samotná předpona, například „nainstalovat až po …“, instalaci nehlásí. U widgetu se přeložení od nahrání odděluje neověřitelným hlášením. Chybějící počet v changelogu nebo nedoložitelný počet testů dohledu se může rovněž přiznat jako neověřitelný.

## Tři výsledky a čtvrtá kategorie hlášení

`Vysledek` uchovává čtyři čítače: `rozchazi`, `nevime`, `neoveritelne`, `overeno`. Návrat main používá tuto prioritu:

```mermaid
flowchart TD
    A[Získané podklady a obě vrstvy] --> B{Existuje rozpor?}
    B -->|ano| C[exit 1]
    B -->|ne| E{Existuje NEVÍME?}
    E -->|ano| F[exit 2]
    E -->|ne| G[exit 0]
    H[NEUMÍM OVĚŘIT] --> I[Samostatné přiznané omezení]
    I -.-> A
```

Přiznaná neověřitelnost nemění uvedenou prioritu rozporu a chybějícího podkladu a neznamená potvrzení tvrzení. Mohou zůstat otevřená i při exit 0. Brána má takto definované meze a jejich přiznání není totéž jako chybějící povinný podklad **NEVÍME**.

Neznámý klíč ve `--jen` vrací 2. Prázdný výběr součástí se však výslovně neodmítá: `--jen ""` může nechat počet vybraných součástí nulový. Nadpis, tabulka a Nasazeno jsou stále vyžadovány, ale žádná součást se porovnávat nemusí. Běžní nalezení volající předávají konkrétní neprázdný výběr. Tato mez je odvozena z kódu; v dokumentaci nebyl takový CLI průchod vykonán.

Pomocníci zachytávají některé `OSError`, ale ne všechny chyby dekódování či neočekávané typy. Není doloženo, že každá mimořádná chyba musí skončit vysvětleným doménovým stavem 2. Samostatné chyby argumentů a `--help` řídí argparse.

## Kompatibilita APK: co se ověřuje

Druhá brána přijímá `--repo`, `--verze` a `--versions`. Bez výslovné verze hledá předepsaný řádek `version: x.y.z+N` v pubspec. Bez alternativní cesty čte `admin-dashboard/app/versions.py`.

Skript vezme jádro verze a požaduje jeho přesnou řetězcovou přítomnost jako klíče v `APP_COMPATIBILITY`. U této aktuální řádky samostatně nekontroluje všechny `verdict`/`note` hodnoty. Pak podle číselného pořadí vybere jediný nejvyšší klíč menší než stavěná verze. Jen tuto předchozí řádku posoudí podrobně. Není-li žádná nižší verze, druhý krok se přeskočí.

| Předchozí verdikt | Formální požadavek |
|---|---|
| `older_ok` nebo `known_issue` | Note musí projít placeholder pravidly. Nepovinné prestava_fungovat nesmí současně prohlašovat nic ani být zástupné. |
| `ok` | Musí být přítomen klíč prestava_fungovat a jeho text musí splnit podporovaný prefix nic. |
| Jiná hodnota | Přidá se chyba požadovaného verdiktu. |

Placeholder pravidla pracují s typem string, neprázdnem, normalizovanými ASCII písmeny/čísly, přesně vyjmenovanými slovy TODO/TBD/FIXME/doplnit/dopln/doplnim/xxx a minimální délkou 20 znaků původního ořezaného textu. Neprovádějí odborné nebo jazykové posouzení skutečnosti. Prefix nic může být následován povoleným oddělovačem a dalším textem; celý význam zbytku věty se nevyhodnocuje.

Jádrový regex je širší než běžný popis x.y.z+N: přijímá jednu až tři číselné části po1–4 číslicích a volitelný plus/minus suffix. Číselný klíč doplňuje chybějící části nulami, zatímco přítomnost stavěné verze používá původní řetězec. Nejde o úplnou SemVer implementaci včetně pořadí prerelease hodnot. Povolený suffix přímo v klíči matice se navíc nepřevádí stejnou cestou jako suffix argumentu: číselné třídění může na takovém klíči vyhodit nezachycenou chybu převodu. Je to mez podporovaných vstupů, nikoli nově zjištěná chyba současné matice.

## Omezené čtení versions.py

`versions.py` se neimportuje. Brána jej přečte jako text a vytvoří Python AST. Z top-level podporovaných přiřazení sbírá literálové konstanty a poslední AST hodnotu matice. Vlastní vyhodnocovač dovoluje Constant, Name z mapy, sčítání dvou textů, vybrané f-string části, slovník a seznam/tuple převedený na seznam.

Tento postup je omezenou interpretací, ne celým Pythonem. U f-string `FormattedValue` čte pouze hodnotu; `conversion` a `format_spec` neaplikuje. Nezaručuje proto stejný výsledek například pro `!r` nebo `:04d`. Konstanty sesbírá z celého modulu a nesimuluje pořadí runtime přiřazení. Nepodporované rozpoznané uzly vyhodí vlastní `Neumim`, kterou čtení matice převádí na vysvětlené nevyhodnocení. Jiné podkladové výjimky, například nehashovatelný klíč, tímto catch obecně kryté nejsou.

Ani úspěšná formální kontrola neměří skutečný dopad backendu na starou APK, dostupnost funkcí, doručení alarmu nebo pravdivost dlouhé poznámky. Zelený stav je smlouvou metadat pro vydávajícího člověka.

Při výsledku 1 se vypisují jednotlivé `@@CHYBI@@`; při načtené matici také `@@STAVENA@@` a při nalezené předchozí verzi `@@PREDCHOZI@@`. Nula znamená přijetí formálních podkladů, jedna chybějící/rozporné deklarace, dvě zachycené nemožnosti vyhodnocení. Nenulové hodnoty musí konkrétní volající zpracovat podle své smlouvy.

## Skuteční volající a provozní meze

APK wrapper volá tabulkovou bránu s `--jen apk` a kompatibilitní bránu s `--verze` aktuálního FullVer. U tabulkové kontroly nenulový stav zastaví. Kompatibilitu může wrapper výslovně vynechat pomocí `-BezKompatibility` se zápisem do evidence; samotná kontrolní CLI tento přepínač nemá. `-Force` APK není touto výjimkou.

Backendový shell `scripts/deploy.sh` volá tabulkovou bránu po stažení změn s `--jen backend`; nenulový návrat zastaví další sestavování. Remote shell sestavený v `deploy-backend.ps1` volá stejný Python skript a při nenulovém stavu ukončuje tento úsek návratem 94. Dohledový `admin-dashboard/deploy/redeploy.sh` používá `--jen dohled` a rovněž zastaví při nenule. Jde o čtení skutečných volání, žádná z nasazovacích cest nebyla vykonána.

Po úpravě zdrojového čísla verze je třeba udržovat příslušné dokumentované podklady a konkrétní deklaraci dopadu. Tento text neuděluje souhlas k měnění nepravdivé evidence tak, aby pouze prošla kontrola. Neověřitelný údaj zůstává neověřeným i při úspěšném výsledku.
