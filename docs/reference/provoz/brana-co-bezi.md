# Tabulková brána CO BĚŽÍ

Úplný source-only popis vlastních definic. Brána nebyla spuštěna, aplikace ani její konfigurace nebyly importovány. Původní raw identity a signatury zůstávají zachované.

Zdroj `scripts/check-co-bezi.py`, 20 vlastních definic. Rozsahy karet uvádějí stav na HEAD `e629a258b` (18. 11. 2026, 636 řádků); skript je jen v repozitáři a není součástí nasazeného backendu ani APK.

[Společné kontrakty a meze](../../technika/verzovaci-brany.md).

## `_ocisti_bunku`

Identita `SYMBOL-55976bf03374cd04`. Rozsah 180–181.

**Účel.** Odstraní jednoduché zvýraznění z jedné tabulkové buňky.

**Vstupy a jednotky.** bunka:str; žádná jednotka, skutečná type kontrola není.

**Výsledek.** String po odstranění všech ** a backticků a strip.

**Postup.** Dva replace a strip; nepoužívá Markdown parser.

**Vedlejší účinky.** Jen nový řetězec v paměti.

**Chyby a meze.** Nemaže přeškrtnutí, HTML ani escapované pipes; pro jiný typ může vyhodit nezachycenou chybu.

**Volající.** najdi_radek,precti_evidenci,_sloupce,_tvrzeni a první vrstva main.

**Čas a souběh.** Synchronní deterministická textová transformace.

## `najdi_tabulku`

Identita `SYMBOL-353b0b4b3c5feeac`. Rozsah 184–211.

**Účel.** Najde první podporovaný nadpis CO BĚŽÍ/CO JE V REPU a první navazující pipe tabulku.

**Vstupy a jednotky.** text:str, NADPIS_RE s datem YYYY-MM-DD.

**Výsledek.** (datum:str|None, tabulka:list[list[str]]); None znamená chybějící nadpis, prázdný seznam chybějící tabulku.

**Postup.** Splitlines; první regex match na strip řádku určí datum. Za ním hledá řádky začínající |, rozděluje prostým pipe split, vynechá řádku tvořenou pouze oddělovači. Po začátku tabulky zastaví první nepipe řádek; před ní další ## sekce. Vrátí hned první nalezenou sekci.

**Vedlejší účinky.** Paměťové seznamy.

**Chyby a meze.** Datum je pouze regex token, ne validovaný kalendář. Pipe uvnitř buňky neumí escapovat; hlavičku a stejné počty sloupců nevaliduje. Pozdější správnou tabulku po první vadné sekci už nehledá.

**Volající.** main první načtení vybraného BACKLOG textu.

**Čas a souběh.** Pořadí textu, bez hodin, sítě a jiného snapshotu.

## `najdi_radek`

Identita `SYMBOL-a43c8ce8840bb09e`. Rozsah 214–220.

**Účel.** Vybere první tabulkovou řádku podle začátku vyčištěné první buňky.

**Vstupy a jednotky.** tabulka:list[list[str]], prefix:str.

**Výsledek.** Původní seznam buněk nebo None.

**Postup.** Přeskakuje prázdné seznamy; _ocisti_bunku první buňky, lowercase a startswith prefix.lower.

**Vedlejší účinky.** Žádná změna původních buněk.

**Chyby a meze.** Nejde o přesnou rovnost názvu a neodstraňuje ~~; první prefix match může zakrýt pozdější řádku.

**Volající.** main pro zdroje; over_evidenci pro Testy a součásti.

**Čas a souběh.** Pořadí řádků textu, bez třídění.

## `precti_zdroj`

Identita `SYMBOL-3d7318034a790e7f`. Rozsah 223–233.

**Účel.** Načte textový zdroj verze vybrané součásti z repo cesty.

**Vstupy a jednotky.** repo:Path a klic přesně z ZDROJE; čtyři bezpečné kódové/manifestové cesty a regexy.

**Výsledek.** (strip verze,relativní cesta) nebo (None,popis).

**Postup.** Vybere cestu/regex z mapy, read_text UTF8, OSError přeloží na None, regex search první shody nebo None; vrátí group1.strip.

**Vedlejší účinky.** Čtení kódového souboru, žádný import aplikace.

**Chyby a meze.** Neznámý klíč vyhodí KeyError před try; UnicodeDecodeError není zachycen jako OSError. Není čtení verze běžícího serveru či telefonu.

**Volající.** main vrstva 1 pro každou vybranou součást.

**Čas a souběh.** Sekvenční samostatná čtení; neatomický vztah k tabulce a evidencím.

## `obsahuje_token`

Identita `SYMBOL-ac35f429a1bad42e`. Rozsah 236–238.

**Účel.** Hledá doslovnou verzi s hranicemi, které vylučují sousední číslici, tečku a plus.

**Vstupy a jednotky.** kde:str,verze:str; re.escape chrání doslovný vzor.

**Výsledek.** bool přítomnosti shody.

**Postup.** Regex negative lookbehind/lookahead [digits . +] kolem escapované verze.

**Vedlejší účinky.** Pouze regex search.

**Chyby a meze.** Hranice neodmítají sousední písmena či pomlčky a vstupní verzi samy nevalidují. Neodstraňuje ~~; v první vrstvě lze tedy hledat i v přeškrtnutém textu.

**Volající.** main první vrstva, u APK v celém řádku.

**Čas a souběh.** Synchronní; shoda textu není doklad nasazení.

## `_bez_preskrtnuteho`

Identita `SYMBOL-e610fbddabe7052b`. Rozsah 294–296.

**Účel.** Vyřadí regexem označené přeškrtnuté úseky z textových tvrzení druhé vrstvy.

**Vstupy a jednotky.** text:str a PRESKRTNUTE_RE=~~.*?~~ s DOTALL.

**Výsledek.** Text s každým zachyceným úsekem nahrazeným jednou mezerou.

**Postup.** Nongreedy regex sub přes případné newline.

**Vedlejší účinky.** Jen nový text.

**Chyby a meze.** Není Markdown parser; může vyřadit i syntaxi uvnitř kódu. Tento helper se nepoužívá k odstranění přeškrtnutí v první vrstvě main.

**Volající.** _tvrzeni a kontrola instalačního markeru v APK hlavičce.

**Čas a souběh.** Deterministicky v rámci dodaného textu.

## `_tvrzeni`

Identita `SYMBOL-549147f9eb1de1da`. Rozsah 299–301.

**Účel.** Převede druhovrstvou buňku na kontrolované tvrzení.

**Vstupy a jednotky.** bunka:str.

**Výsledek.** String bez rozpoznaného přeškrtnutí, **,backticků a vnějších mezer.

**Postup.** _bez_preskrtnuteho → _ocisti_bunku.

**Vedlejší účinky.** Žádný zápis.

**Chyby a meze.** Nedělá obecné jazykové ani Markdown vyhodnocení. Pravidla se liší od samotného _ocisti_bunku v první vrstvě.

**Volající.** over_evidenci pro Nasazeno,Čím ověřeno a celý řádek Testy.

**Čas a souběh.** Synchronní lokální transformace.

## `_cislo_bez_mezer`

Identita `SYMBOL-bef408d888d32766`. Rozsah 304–306.

**Účel.** Odstraní podporované tisícové mezery uvnitř textových čísel.

**Vstupy a jednotky.** text:str; ASCII space, narrow NBSP U+202F a NBSP U+00A0.

**Výsledek.** String po regex odstranění mezery mezi číslicí a přesně třícifernou skupinou končící na word boundary.

**Postup.** re.sub s lookbehind číslice a lookahead tři číslice+hranice.

**Vedlejší účinky.** Žádný I/O.

**Chyby a meze.** Není numerický parser, neřeší všechny whitespace či desetinné formáty. Nepotvrzuje skutečný počet testů.

**Volající.** _obsahuje_cislo a textové zprávy over_evidenci.

**Čas a souběh.** Synchronní textová normalizace.

## `_obsahuje_cislo`

Identita `SYMBOL-24925485971f62b0`. Rozsah 309–311.

**Účel.** Zjistí, zda text nese normalizované číslo bez sousední číslice, tečky či čárky.

**Vstupy a jednotky.** kde:str a cislo:str obvykle regexem extrahovaný neprázdný počet.

**Výsledek.** bool.

**Postup.** Normalizuje cislo a kde přes _cislo_bez_mezer; strip cíle, re.escape a hranice [digits . ,].

**Vedlejší účinky.** Jen řetězce/regex.

**Chyby a meze.** Nepřevádí na int a vstup prázdno sám neodmítá. Sousední plus/písmeno je jiné pravidlo než u obsahuje_token.

**Volající.** over_evidenci při porovnání backend/mobil počtu uvedeného v changelog hlavičce.

**Čas a souběh.** Počítá textovou shodu, nikoli testový běh.

## `precti_evidenci`

Identita `SYMBOL-0417c6b93dfa8489`. Rozsah 314–341.

**Účel.** Přečte rozpoznatelné datované pipe řádky jedné evidence ve fyzickém pořadí souboru.

**Vstupy a jednotky.** repo:Path,klic z EVIDENCE a VERZE_RE; datumtoken na začátku první buňky.

**Výsledek.** (seznam map kdy/datum/verze/bunky/cely,rel) nebo (None,důvod).

**Postup.** UTF8 read s OSError catch; pro pipe řádky vyčistí buňky, požaduje datum na začátku první; verzi hledá ve druhé buňce, může uložit prázdnou. cely zachová strip původní řádky. Bez položek vrátí None.

**Vedlejší účinky.** Pouze čtení Markdown evidence.

**Chyby a meze.** Nesortuje podle dat a nevaliduje datum ani úplnost schématu. Poslední znamená poslední rozpoznanou řádku, i s chybějící verzí. Neznámý klíč či Unicode chyba nejsou kompletně kryty.

**Volající.** over_evidenci; poslední řádek určuje Nasazeno a další hlavičku.

**Čas a souběh.** Textové pořadí, nikoli zjištění posledního skutečně provedeného nasazení.

## `hlavicka_changelogu`

Identita `SYMBOL-65a0b1868b439446`. Rozsah 344–355.

**Účel.** Vrátí text za první hlavičkou ## [přesná verze] podporovaného changelogu.

**Vstupy a jednotky.** repo,klic z CHANGELOGY backend/apk,verze:str.

**Výsledek.** (suffix hlavičky,rel) nebo (None,důvod).

**Postup.** Read UTF8 s OSError catch, po splitlines HLAVICKA_RE na strip řádku; exact stripped bracket content equality, vrátí group 2.

**Vedlejší účinky.** Čte pouze soubor.

**Chyby a meze.** Nečte celý blok release a nededukuje novější verzi. Marker/count musí být právě v hlavičce. Nepodporovaný klic vyhodí KeyError.

**Volající.** over_evidenci pro instalační marker APK a textové počty testů.

**Čas a souběh.** První shoda v pořadí, bez živého ověření.

## `Vysledek`

Identita `SYMBOL-27cf35393dfdd737`. Rozsah 358–381.

**Účel.** Drží čtyři oddělené metadatové čítače druhé vrstvy.

**Vstupy a jednotky.** Vlastní konstrukce bez parametrů; hlásicí metody popis/co.

**Výsledek.** Mutable instance s rozchazi,nevime,neoveritelne,overeno.

**Postup.** Konstruktor nastaví čtyři nuly; metody tisknou a přičítají příslušný čítač.

**Vedlejší účinky.** Konzole a instance v paměti.

**Chyby a meze.** Není sada appcases. Samotná třída nevolí exit; neoveritelne se nepřevádí na nevime.

**Volající.** main vytvoří a předá do over_evidenci, pak součty použije.

**Čas a souběh.** Bez zámku; běžný tok používá jednu synchronní instanci.

## `Vysledek.__init__`

Identita `SYMBOL-6d0b9ee43fa9f7df`. Rozsah 361–365.

**Účel.** Inicializuje nezávislé čítače výsledků.

**Vstupy a jednotky.** self nové instance.

**Výsledek.** None; čtyři celočíselné atributy 0.

**Postup.** Přiřadí rozchazi=nevime=neoveritelne=overeno=0 jednotlivými příkazy.

**Vedlejší účinky.** Mění self.

**Chyby a meze.** Nenačítá staré výsledky a neprokazuje žádnou kontrolu.

**Volající.** Vysledek() v main.

**Čas a souběh.** Jednou při konstrukci; bez sdíleného trvalého stavu.

## `Vysledek.ok`

Identita `SYMBOL-8864bf0d58280542`. Rozsah 367–369.

**Účel.** Vypíše doložitelnou shodu a zvýší overeno.

**Vstupy a jednotky.** self,popis:str,co:str.

**Výsledek.** None a konzolový řádek ✅.

**Postup.** Print s popis šířkou 18, pak overeno+=1.

**Vedlejší účinky.** stdout a čítač.

**Chyby a meze.** Vlastní pravdivost tvrzení neověřuje; chybu print nezachytí a přírůstek je až po něm.

**Volající.** over_evidenci při jednotlivých shodách.

**Čas a souběh.** Synchronní; čítač je počet hlášení, nikoli spuštěných testů.

## `Vysledek.cervena`

Identita `SYMBOL-ddfd2e30d2970edb`. Rozsah 371–373.

**Účel.** Vypíše rozpor a zvýší rozchazi.

**Vstupy a jednotky.** self,popis,co.

**Výsledek.** None a řádek 🔴.

**Postup.** Print, pak rozchazi+=1.

**Vedlejší účinky.** stdout a čítač.

**Chyby a meze.** Sama neukončuje proces. main později dává rozporům přednost před unknown.

**Volající.** over_evidenci při neshodě verzí,otisků,schématu,počtů nebo stáří nadpisu.

**Čas a souběh.** Sekvenční čítač bez deduplikace logicky souvisejících hlášení.

## `Vysledek.nevim`

Identita `SYMBOL-8858ae56bbbf3e16`. Rozsah 375–377.

**Účel.** Vypíše chybějící potřebný podklad a zvýší nevime.

**Vstupy a jednotky.** self,popis,co.

**Výsledek.** None a řádek NEVÍME.

**Postup.** Print, pak nevime+=1.

**Vedlejší účinky.** stdout a instance.

**Chyby a meze.** Není totožné s neumim. Exit2 použije main až když nejsou rozpory.

**Volající.** over_evidenci pro chybějící povinný sloupec/evidenci/řádek.

**Čas a souběh.** Synchronní bez samostatného exception handlingu.

## `Vysledek.neumim`

Identita `SYMBOL-23d6b2864fd7bdd3`. Rozsah 379–381.

**Účel.** Přizná kategorii, kterou tato brána neumí změřit, bez blokujícího unknown.

**Vstupy a jednotky.** self,popis,co.

**Výsledek.** None a NEUMÍM OVĚŘIT; neoveritelne+=1.

**Postup.** Print a následný přírůstek vlastního čítače.

**Vedlejší účinky.** stdout a paměť.

**Chyby a meze.** Přítomnost takového hlášení nezabraňuje exit 0, ale zelená takový claim nepotvrzuje.

**Volající.** over_evidenci pro instalaci bez markeru,hodinky,volný text a nedoložitelný počet.

**Čas a souběh.** Metadatová klasifikace, ne pokus o živý dotaz.

## `_sloupce`

Identita `SYMBOL-b3d5c7f0f3f60c48`. Rozsah 384–395.

**Účel.** Najde index povinného Nasazeno a volitelného Čím ověřeno podle první tabulkové řádky.

**Vstupy a jednotky.** tabulka seznam seznamů textu.

**Výsledek.** dict s případnými klíči nasazeno/overeno.

**Postup.** Bez tabulky prázdno; první řádku čistí a lower, prefix nasazeno nebo podporované české/ascii varianty čímověřeno uloží index.

**Vedlejší účinky.** Žádná změna tabulky.

**Chyby a meze.** Při více matches poslední index přepíše předchozí; netestuje kompletní hlavičku, počet sloupců ani pořadí.

**Volající.** over_evidenci na začátku.

**Čas a souběh.** Deterministický scan hlavičky.

## `over_evidenci`

Identita `SYMBOL-492c37379d24da31`. Rozsah 398–524.

**Účel.** Porovná vybrané tabulkové claimy se zapsanou evidencí a hlavičkami, s oddělením neověřitelných kategorií.

**Vstupy a jednotky.** repo,tabulka,datum_nadpisu:str,vybrane:list[str],verze_v_repu:dict,Vysledek; mapy souborů/regexů.

**Výsledek.** None; výpis a změny čtyř čítačů.

**Postup.** Bez Nasazeno nevime a return. Pro vybrané klíče v PORADI načte evidenci, poslední řádku a množiny známých verzí/hex. Nasazeno vyžaduje první verzi rovnou poslední; uvedené hex a případné backend schéma kontroluje v poslední řádce. APK instalační marker jen přečte z hlavičky: od commitu `e629a258b` (18. 11. 2026) jím je jen celé slovo „nainstalováno“ (bez ohledu na velikost písmen, s „á“ i bez něj, ne po „ne“); dřív stačila předpona, takže i „nainstalovat až po …“ v hlavičce vydání se počítalo jako instalace. Čím ověřeno je volitelné: verze musí být v evidenci nebo aktuální zdrojové verzi,hex ve všech evidenčních řádkách. Testy porovnává s číslem v hlavičce poslední evidované verze. Lexikograficky porovná datum nadpisu s daty posledních řádek vybraných evidencí.

**Vedlejší účinky.** Více textových čtení a stdout, čítače.

**Chyby a meze.** Počty jsou metadata; neprovádí testy. Commit/SHA/schéma musí sedět jen pokud jsou uvedeny, jejich přítomnost nevyžaduje. Widget instalaci a zbytek volného textu přizná neověřitelnými. Nasazeno může přidat ok i další rozpor v téže buňce. Výjimky mimo pomocné catch mohou propadnout; nelze z toho odvodit úplný validator.

**Volající.** main po vrstvě 1.

**Čas a souběh.** Fyzicky poslední řádky, datum lexical YYYY-MM-DD, žádná sonda serveru/zařízení, neatomický pohled do více souborů.

## `main`

Identita `SYMBOL-a513ddc8cd2921e7`. Rozsah 527–628.

**Účel.** Řídí dvě vrstvy kontroly dokumentovaných verzí a zvolí návratový kód.

**Vstupy a jednotky.** argv:list[str]|None; --repo,--jen defaultbackend,dohled,apk,widget; --backlog; soubory v repo.

**Výsledek.** 0 při bezrozporných dostupných povinných podkladech;1 rozpory;2 unknown nebo argparse syntaktická chyba. __main__ předává return sys.exit.

**Postup.** Argparse, odvodí repo a backlog, rozseká/strip/lower --jen a neznámé odmítne 2. Načte nadpis/tabulku nebo 2. Vrstva 1 čte verze a hledá je ubackend/dohled/widget ve2.buňce,uAPK vcelémřádku. Vrstva 2 naplní Vysledek; sčítá rozchazi/nevime. Pokud rozpor vrátí 1, jinak unknown 2, jinak 0; neoveritelne jen shrne.

**Vedlejší účinky.** UTF8 čtení zdrojů/Markdownů a stdout. __main__ zkusí stdout UTF8 errorsreplace a zachytí AttributeError/ValueError.

**Chyby a meze.** --jen může být prázdné: vybraných součástí 0, neexistuje požadavek alespoň jedné; stále je potřeba tabulka a Nasazeno. Duplicitní výběry se díky průchodu PORADI neprovádějí víckrát. První vrstva neodstraňuje ~~. Neošetřené dekódování či jiné výjimky nemusejí odpovídat vysvětlenému stavu 2. Výsledek 0 neověřuje živé nasazení,instalaci ani úspěch testů.

**Volající.** __main__; skutečně scripts/deploy.sh,remote shell v deploy-backend.ps1,admin-dashboard/deploy/redeploy.sh,mobile/build-apk.ps1.

**Čas a souběh.** Sekvenční CLI bez sítě,zápisů,Git operací a celkového snapshotu; zde nebyla spuštěna.
