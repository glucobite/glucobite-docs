# Brána kompatibility APK

Úplný source-only popis vlastních definic. Brána nebyla spuštěna, aplikace ani její konfigurace nebyly importovány. Původní raw identity a signatury zůstávají zachované.

Zdroj `scripts/check-kompatibilita-apk.py`, 9 vlastních definic.

[Společné kontrakty a meze](../../technika/verzovaci-brany.md).

## `bez_diakritiky`

Identita `SYMBOL-f6fd14a5523b9fbe`. Rozsah 118–121.

**Účel.** Normalizuje text pro české placeholder a nic prefix heuristiky.

**Vstupy a jednotky.** s:str.

**Výsledek.** Lowercase řetězec po Unicode NFKD a odstranění combining znaků.

**Postup.** Generator přes normalize NFKD, vyřadí unicodedata.combining,join a lower.

**Vedlejší účinky.** Pouze paměť.

**Chyby a meze.** Není obecné překladové/jazykové porozumění ani zachování původní typografie; typehints nejsou runtimeguard.

**Volající.** je_zastupny a rika_nic.

**Čas a souběh.** Deterministická transformace.

## `je_zastupny`

Identita `SYMBOL-38615071719d1884`. Rozsah 124–139.

**Účel.** Vrátí vysvětlení nepřijatelného zástupného popisu podle přesných textových pravidel.

**Vstupy a jednotky.** text:object; ZASTUPNA_SLOVA a MIN_DELKA_POPISU20.

**Výsledek.** Důvod:str nebo None, je-li formálně přijatelný.

**Postup.** Nonstr→nenítext; stripprázdno; normalizace; bezASCIIa-z0-9→jenznaky; první wholeword todo,tbd,fixme,doplnit,dopln,doplnim,xxx→důvod; původní strip délka&lt;20→krátké; jinakNone.

**Vedlejší účinky.** Žádné I/O.

**Chyby a meze.** Neprokazuje konkrétnost či pravdivost tvrzení. Neasciový text bez normalizovatelných ASCII písmen může odmítnout. Délka je počet znaků původního strip textu, nikoli bajtů. Výslovné nic v OK větvi se v main řeší zvlášť.

**Volající.** main pro note a nepovinný/povinný prestava_fungovat předchozí verze.

**Čas a souběh.** Synchronní pořadí pravidel určuje vrácený první důvod.

## `rika_nic`

Identita `SYMBOL-baf251ba1c4b7721`. Rozsah 142–145.

**Účel.** Rozpozná podporovaný začátek věty, kterým je deklarováno nic nepřestává fungovat.

**Vstupy a jednotky.** text:str.

**Výsledek.** bool.

**Postup.** Strip a bez_diakritiky; regex ^nic s volitelným neprestava fungovat a následným koncem nebo určeným interpunkčním oddělovačem.

**Vedlejší účinky.** Pouze text.

**Chyby a meze.** Nekontroluje zbytek za oddělovačem; nic,ale… stále může splnit prefix. Nejde o sémantické posouzení celé poznámky.

**Volající.** main: rozpor knownissue/olderok proti nic a OK přípustná explicitní nic hodnota.

**Čas a souběh.** Synchronní, bez porovnání s aplikací.

## `semver_tuple`

Identita `SYMBOL-0c5534c9fa8378aa`. Rozsah 148–152.

**Účel.** Převede číselné části jádra verze na tříprvkový číselný klíč pro pořadí.

**Vstupy a jednotky.** core:str, v běžném main předem omezené SEMVER_CORE_RE.

**Výsledek.** tuple[int,int,int].

**Postup.** Split tečkou→int, doplní nuly do 3, vezme první 3 části.

**Vedlejší účinky.** Paměťové pole.

**Chyby a meze.** Vlastní validaci či catch nemá; nečíselné části mohou vyhodit ValueError. Více částí by ořízl, ale main je regexem nepřipouští. Různá řetězcová jádra mohou mít stejný číselný klíč. Klíč matice se suffixem sice může projít SEMVER_CORE_RE v nacti_matici, ale tento helper nad ním zkusí int celé dílčí části včetně suffixu a může vyhodit nezachycený ValueError. Běžný argv suffix je před voláním oddělen, proto nejde o totožnou větev.

**Volající.** main: max klíč matice, filtrace nižších a max předchozí.

**Čas a souběh.** Deterministický klíč; není úplný SemVer včetně prerelease pořadí.

## `Neumim`

Identita `SYMBOL-7cc95126aaef58eb`. Rozsah 155–156.

**Účel.** Pojmenuje omezení vlastního statického vyhodnocovače matice.

**Vstupy a jednotky.** Zpráva předaná zděděné Exception.

**Výsledek.** Výjimka typu Neumim.

**Postup.** Třída pouze zdědí Exception; neobsahuje vlastní konstruktor ani metody.

**Vedlejší účinky.** Při raise přeruší vyhodnocení do catch v nacti_matici.

**Chyby a meze.** Nekryje automaticky všechny možné Python výjimky. Neznamená klinickou nebo runtime chybu aplikace.

**Volající.** _vyhodnot raise; nacti_matici except.

**Čas a souběh.** Synchronní tok výjimky, bez uložené fronty.

## `_vyhodnot`

Identita `SYMBOL-adb64915155d284e`. Rozsah 159–191.

**Účel.** Omezeně přečte povolené AST hodnoty bez spuštění versions.py.

**Vstupy a jednotky.** node:ast.AST a mapa konstanty.

**Výsledek.** Konstantní objekt nebo Neumim pro rozpoznanou nepodporovanou konstrukci.

**Postup.** Constant vrátí; Name hledá v konstantách; Add dovolí jen dva stringy; JoinedStr skládá konstanty a str rekurzivně vyhodnoceného FormattedValue; Dict rekurzivně vytvoří mapu,rozbalení**odmítne;Tuple/List převede naseznam;jinakraiseNeumim.

**Vedlejší účinky.** Pouze nové paměťové hodnoty, žádný import/exec/eval zdrojové aplikace.

**Chyby a meze.** Není úplný Python interpreter. U FormattedValue ignoruje conversion a format_spec; neslibuje ekvivalenci např. !r nebo :04d. Nehashovatelný dict key či jiné podkladové chyby mohou vyhodit jiný typ, který nacti_matici nezachytí.

**Volající.** nacti_matici a vlastní rekurze.

**Čas a souběh.** Synchronní rekurze bez vlastního depth/resource limitu či snapshotu jiných souborů.

## `nacti_matici`

Identita `SYMBOL-c601d89eaf97776c`. Rozsah 194–229.

**Účel.** Přečte z textu versions.py poslední podporované přiřazení APP_COMPATIBILITY a literálové konstanty.

**Vstupy a jednotky.** cesta:Path; MATICE string a SEMVER_CORE_RE.

**Výsledek.** (neprázdná matice:dict,prázdný popis) nebo (None,popis) pro zachycené chyby.

**Postup.** Read UTF8 s OSError catch, ast.parse s SyntaxError catch. Z top-level Assign s jediným Name target nebo AnnAssign sbírá Constant přiřazení a poslední AST hodnotu matice. Vyhodnotí _vyhodnot s Neumim catch. Požaduje neprázdný dict,str klíče splňující regex 1–3číselnýchčástí s volitelným suffixem a dict hodnoty.

**Vedlejší účinky.** Čtení souboru a paměťový AST, bez importu webu/markupsafe.

**Chyby a meze.** Nekontroluje všechny field hodnoty ani aktuální řádek předem. Konstanty se sbírají z celého modulu včetně pozdějších literálů a nesimulují runtime pořadí/neliterálové přepsání. UnicodeDecodeError/TypeError apod. nemusí skončit jako None. Prefix/suffix regex není plná SemVer validace.

**Volající.** main před posouzením stavěné/předchozí verze.

**Čas a souběh.** Jednorázový textový snapshot tohoto souboru; nikoli živá matice běžícího dohledu.

## `precti_verzi_z_pubspec`

Identita `SYMBOL-314e56df82b0008d`. Rozsah 232–240.

**Účel.** Přečte přesnou textovou verzi x.y.z+N z pubspec.

**Vstupy a jednotky.** cesta:Path, PUBSPEC_RE.

**Výsledek.** (jádro+build,prázdný důvod) nebo (None,důvod).

**Postup.** Read UTF8, OSError catch; první multiline řádek version: s3číselnýmičástmi+build a koncem řádku; spojí group1+group2.

**Vedlejší účinky.** Čtení bezpečného YAML textu, bez YAML/app importu.

**Chyby a meze.** Regex není YAML parser; nečte alternativní quoting/indentaci mimo vzor. UnicodeDecodeError nezachytí. Není extrakce verze z APK.

**Volající.** main pokud není truthy --verze.

**Čas a souběh.** Sekvenční oddělené čtení od versions.py.

## `main`

Identita `SYMBOL-c62b62a5e0123c6f`. Rozsah 243–351.

**Účel.** Ověří přítomnost stavěné verze a formální popis dopadu pro jednu nejvyšší nižší verzi.

**Vstupy a jednotky.** argv|None; --repo,--verze,--versions; pubspec a versions text.

**Výsledek.** 0 formální shoda;1 chybějící/rozporná deklarace;2 zachycená nemožnost vyhodnocení; argparse může samostatně ukončit 2. Markery @@STAVENA@@,případně@@PREDCHOZI@@ a@@CHYBI@@.

**Postup.** Z argumentu nebo pubspec načte verzi, regexem vezme core, načte matici. Přesnou string přítomnost core pouze zaškrtne. Nejvyšší číselně nižší klíč kontroluje: older_ok/known_issue vyžaduje nepodvržené note, případné prestava_fungovat nesmí být nic ani placeholder; OK vyžaduje explicitní nic, jiný verdict je chyba. Bez nižší verze se tento blok vynechá. Chyby nasbírá, vypíše markery a vrátí 1, jinak 0.

**Vedlejší účinky.** Read-only textová čtení a stdout; __main__ nastaví stdout UTF8 errorsreplace, poté sys.exit(main()).

**Chyby a meze.** SEMVER_CORE_RE připouští 1–3části po1–4číslicích a +/-suffix, nikoli jenx.y.z+N; string membership zachovává zápis, numerické pořadí jej sjednocuje jenprosort. Aktuálnímu řádku nevaliduje verdict/note. Kontroluje jen jednu předchozí verzi, nikoli skutečnou funkčnost staré APK či pravdivost dopadu. Ne všechny podkladové výjimky mapuje na 2.

**Volající.** __main__; skutečný APK wrapper G4c bez BezKompatibility. Samotné CLI žádný bypass přepínač nemá.

**Čas a souběh.** Sekvenční stdlib CLI, bez sítě,zápisu,Git nebo app importu. V tomto scope se brána ani její helperové příklady nevykonaly.
