# Testy a pomocné prostředí připravovaného webu2

[Vývoj a ověřování](README.md) · [Reference](../reference/web/web2-testy.md) · [Worker](../technika/web2-worker.md) · [Sestavení](../technika/web2-sestaveni.md) · [Převzetí zdrojů](../technika/web2-vydani.md) · [Údržba dokumentace](udrzba-dokumentace.md)

Zmrazený inventář dokumentace popisuje devět testovacích souborů webu 2 s84pojmenovanými Node případy a jeden samostatný produkční obal Workeru. **Dokumentovaný stav:** na HEAD repozitáře webu `8d61f7d` (25. 11. 2026) má složka `web2/test` 22 testovacích souborů s 176 pojmenovanými případy a produkční obal; tabulka uvádí počty případů na HEAD, `bot.test.js` a `forum.test.js` (17 případů) popisuje [samostatná stránka](../reference/web/web2-pomocnik-a-testy-fora.md). Odstavce o uložených bězích níže jsou datovaná historie zmrazeného inventáře. Na revizi webu `9a19500` (2. 12. 2026) má složka 24 souborů se 195 případy: `kontrola-dist` 36, `nastaveni` 7 a `sestav` 7 případů, nově `hlasovani` (5, hlasování o nápadech) a `rychle` (8, pevné odpovědi bubliny, popsané na stránce pomocníka); ostatní počty v tabulce platí dál. Tyto testy slouží ke kontrole konkrétních pravidel a syntetických prostředí. Nejsou důkazem skutečného nasazení, fungujícího poskytovatele, prohlížečové přístupnosti ani odborné správnosti všech textů.

## Jak vybrat sadu

| Sada | Případů | Co kontroluje | Podstatná mez |
|---|---:|---|---|
| bez-inline | 5 | Přepis script/style, zachování JSON, nepřidání zbytečného CSSodkazu a světlý vzhled už v elementu html | Textový převod a mapy, nikoli browser/Astrohook |
| domeny | 7 | Export Workeru, aliasy, cache a hlavičky | Přímá funkce s paměťovým ASSETS, ne DNS/hosting |
| kontrola-dist | 35 | Vybraná publikační pravidla, stav, odkazy, kotvy, metadata, aktiva, sestavené soubory a stránky sestav | Malé syntetické soubory a regexy, ne úplný bezpečnostní/právní audit |
| nastaveni | 5 | Výběr konfigurace, shoda produkce a mapa obsahu | Čtení zdrojů a vybrané názvy polí, ne skutečné prostředí |
| odber | 18 | Validace, poskytovatelské kódy, limity a hlavičky odběru | Syntetický fetch, žádný skutečný e-mail |
| prevzeti | 8 | Povolené cesty, manifest, změny mezi ref a přesná pravidla převzetí | Dočasné umělé Gitrepo a cílový web; jeden případ jen čte repozitář aplikace a bez něj se přeskočí |
| vydani | 6 | Schéma 2 sestav, pořadí částí, zástupná data, chybějící údaje a výběr dat pro náhled a produkci | Zástupná a syntetická data; převzatá data a repozitář aplikace jen pokud existují |
| zamek | 18 | Podpis/payload, režimy, přístup a JWKScache | RAMklíče a nahrazená JWKSsíť, ne skutečný Access |
| zname-problemy | 2 | Tvar zástupných problémů a to, že se `zname-problemy.json` nepřebírá (zdrojem je dokumentace) | Nedokládá pravdivost vady ani runtimevalidaci obecných dat |
| bocni-menu | 7 | Boční menu podle části webu | Syntetické menu a text konfigurace, ne vykreslení Starlight |
| dokumentace | 9 | Převzetí sady dokumentace, adresy, přepis odkazů a HTML, vyřazení a registrace v kontrole výstupu | Dočasné repozitáře Gitu; dva případy čtou skutečný web 2 a jeho převzatá data |
| externi-odkazy | 3 | Odkazy mimo web v novém panelu | Syntetické HTML |
| pojmy | 4 | Slovník přirovnání a bublinky s pojmy | Syntetické HTML a slovník v repozitáři webu |
| rozsah | 1 | Odpověď s rozsahem bajtů pro video | Syntetická odpověď, ne skutečný Worker |
| sestav | 4 | Pojistka produkčního sestavení jen z větve `www` | Jeden případ spouští skript sestavení jako podproces |
| struktura-navodu | 3 | Rámeček, řádek Kde a karta pomocníka v návodech | Čtení textu návodů |
| struktura-webu | 9 | Struktura menu, pojmy, jména pomocníků a celistvost stylů | Čtení zdrojů jako textu, ne sestavený web |
| textovy-navod | 5 | Textová verze návodů pro pomocníka AI a zdroje bez symbolu přesýpacích hodin | Převod textu, ne obsah návodů |
| vsechny-funkce | 6 | Tvar a pravidla textu úplného seznamu funkcí | Data seznamu, ne kód aplikace |
| zname-problemy-vzhled | 4 | Přeskupení Známých problémů beze změny textu | Dva případy jen se skutečnou převzatou sadou |

Soubor produkce-worker není další testovací případ. Jeho fetch předá požadavek skutečné vlastní Workerimplementaci, ale nakonec přepíše env.REZIM na přesné produkce. Proto doménové a odběrové sady neprocházejí náhledovým zámkem. Zámkové testy importují Worker přímo a režim určují samy.

Package deklaruje Node>=22 a test příkaz `node --test "test/**/*.test.js"`. Zdejší nové nativní čtení konfigurace použilo Node24.15.0. Testovací příkaz není build ani deploy. Build a produkční wrapper mají [vlastní popis](../technika/web2-sestaveni.md). V dokumentačním běhu se celý příkaz znovu nespouštěl jako jeden společný průchod.

## Pomocníci a hranice vedlejších účinků

Doménový ASSETS.fetch vrací pouze syntetickou HTMLodpověď s pathname. Odběrový pozadavek vytváří Request v paměti; falesnaSit zapisuje URL/volby a rozlišuje je jednoduchým substringem turnstile. Každá jiná URL deleguje na náhradní brevo callback. Tento pomocník nic neposílá, ale také není obecným ověřením správnosti cílové domény či skutečného externího kontraktu.

Zámkový modul při importu vytváří dva RSAklíče v paměti a přepíše globalThis.fetch kontrolovanou JWKSodpovědí. Testy používají skutečnou podpisovou operaci, avšak syntetický účet/payload. Čas ted je Date.now v unixových sekundách, výchozí payload má exp o3600s později. BeforeEach vyprázdní importovanou cache a obnoví čítač/odpověď. Není to pasivní modul k importu do produkční aplikace a nevyprazdňuje skutečnou serverovou cache.

Konfigurační jsonc odstraní pouze celé řádky s úvodním // a pak použije JSON.parse. Není obecným JSONCparserem. Výběr klíčů obsahujících KEY/SECRET/TOKEN/PASSWORD v testu není úplnou kontrolou všech tajných hodnot. Podobně regex frontmatteru kontroluje formát stav/brana, nikoli právní schválení, odborné datum nebo úplnost návodu.

Výstupní pomocníci stranka/vystup/over tvoří malé HTML a souborové stromy. Vystup zapisuje do tmpdir, over ve finally rekurzivně uklízí vygenerovaný strom. Původní helper sám není obecně zabezpečený proti libovolným cestovým vstupům. V předchozím dokumentačním vykonání proto kopie omezovala TEMP/TMP a před úklidem kontrolovala skutečný cíl uvnitř dokumentace.

Importerový pripravit zapisuje umělé soubory a nativním Git vytváří nový testrepo/ref; git helper může podle argumentů měnit repo. Zdejší dřívější kopie držela všechny cesty uvnitř přidělené složky, izolovala konfiguraci, hooky/template a podpis. Původní testovací těla byla ASTshodná, vnější ochranné obaly byly zaznamenané. Takový běh není mutací skutečného projektového repozitáře nebo zveřejněním dokumentace.

## Jak číst výsledek

Každé původní Node test jméno se počítá jako jeden případ. Smyčka mnoha vstupů a několik assertů uvnitř téhož případu nejsou další případy. Datum na konci názvu je součást identity, nikoli datum posledního spuštění.

Předchozí uložené běhy obsahují 43Worker případů,26buildových,9importerových/formátových a5konfiguračních; těchto 83výsledků patří svým datovaným zdrojům a zde se nepřičítá podruhé. Změna 0.34.0 přidala jeden původní pojmenovaný test kontroloru a upravila jeden jeho starší vstup. Není tím doložený nový společný běh 84původních testů.

Nový zdrojový přezkum pokrývá změněné helpery i skupinu.17vlastních dodatečných fixture případů vykonalo přímo původní zkontroluj v bezpečně vymezené dokumentační složce a bez úklidu. Ověřují konkrétní pravidlo cizího fragmentu a jeho meze, nikoli běh původního nového Node test jména. Changelogový údaj 84/84 se nepřebírá jako nezávisle provedený dokumentační běh.

## Reference a odůvodněné seskupení

Soubory testů zmrazeného inventáře měly 165vlastních definic.23samostatných helperů/callbacků má jednotlivé karty.142case-scoped definic patří do 84pojmenovaných případů a je výslovně přiřazených devíti behaviorálním skupinám. Nová definice je nový kořenový test, počet 58vnitřních funkcí tím zůstává stejný. Seskupení neukrývá samostatně používané helpery.

Starý inventář a jeho výsledky zůstávají v interní historii. Aktuální AST členství zahrnuje nový test fragmentů a zachovává jediné přiřazení každého člena. [Katalog](../reference/web/web2-testy.md) uvádí jména zmrazeného inventáře i nové případy mimo něj (označené); žádný nový případ se do počtů zmrazeného inventáře nepřičítá jen z existence jeho zdroje.

Nový Astrobuild, plný výstup webu, prohlížeč, externí poskytovatel, síť, skutečný účet, mail, telefon, nasazení ani klinické/právní převzetí těmito testy potvrzené nejsou. [Aktuální evidence](overeni-dokumentace.md#overeni-web2-struktura-034-20261023).


Požadavky uloženého Astra: Node>=22.12.0 a npm>=9.6.5. Nové nasazení nebo plný CIběh těmito zdrojovými údaji není doložený.
