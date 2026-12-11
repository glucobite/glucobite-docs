# Jak dohled čte provozní potvrzenky

**Výpočtové identity:** `CALC-DASHBOARD-RECEIPTS` — Stav potvrzenek a deníku selhání; `CALC-DASHBOARD-CERTIFICATE` — Klasifikace platnosti a extrapolace TLS dokladu; `CALC-DASHBOARD-TEST-GATE` — Stav dokladu celé backendové sady.

[Technika](README.md) · [Reference 19 symbolů](../reference/dohled/provozni-potvrzenky.md) · [Systém](../dohled/system.md) · [Zálohy](../provoz/zalohy.md) · [Obnova](../provoz/obnova.md) · [Testování](../vyvoj/testovani.md)

Potvrzenka je soubor, který zapisující skript zanechá po dokončení práce. Dohled z něj čte čas, vybrané počty a příznaky. Neotevírá tím záložní archiv, nespouští úklid a nenavazuje nové TLS spojení. Vlastník kapitoly je provozní dohled a správce záloh; [vydání](../zmeny/vydani.md) vymezuje platnost kódu. Přesné cesty pocházejí z konfigurace vlastní instance a musejí odpovídat souborům předaným do kontejneru.

## Pět dokladů a samostatná testovací brána

| Doklad | Práh stáří | Dodatečná podmínka nebo převod |
|---|---:|---|
| Aplikační záloha | 36 hodin | Přítomné nekladné db_bytes/uploads_bytes jsou chyba. |
| Kopie na NAS | 52 hodin | Stejná velikostní kontrola; prosté stale se převádí na unknown, mechanismus zůstává push. |
| Celý server | 52 hodin | encrypted musí být přesně true; přítomné nekladné docker_root_bytes jsou chyba. |
| TLS kontrola | 48 hodin | Dny do expirace, vydavatel a verify_ok; varovná hranice méně než 21 dní. |
| Úklid | 180 hodin | Bez archivních velikostí; zvláštní text doloženého selhání. |
| Celá backendová sada | 26 hodin | Samostatný čteč: režim plna, zelena=true a nejméně 100 prošlých testů. |

Prvních pět tvoří společný snapshot ve vypsaném pořadí. Testovací brána je čtena zvlášť a přidání její karty samo nevytváří webhook. Stejný snapshot prvních pěti používá stránka Systém i hlídač; rozhodnutí, zda konkrétní stav vyvolá upozornění, má [vlastní pravidla](../provoz/hlidac-dohledu.md).

## Co potvrzenka musí obsahovat

Obecný čteč vyžaduje čitelný UTF-8 JSON objekt s parsovatelným finished_at. Chybějící soubor vede na not_mounted, nečitelný na unreadable a neplatný obsah nebo čas na unparseable. Prázdný soubor je v této obecné cestě také unparseable. Naivní čas se považuje za UTC; vědomé pásmo se při porovnání zachová.

Číselná pole mají užší typ než libovolný JSON: textové číslo a boolean se převádějí na None. Float se v obecném čteči zkrátí na celé číslo směrem k nule. Pole navíc přenáší jen jednoduché bool, string a číslo; seznamy a objekty zůstávají None. Výsledek si zachová informace i při starém dokladu, aby správce viděl poslední známou sadu.

Název required_positive není úplným požadavkem na přítomnost pole. Kontrola odmítne pouze **známou nekladnou** hodnotu. Pokud velikost chybí nebo byla kvůli typu převedena na None, může doklad projít jako fresh. Syntetický soubor obsahující jen správný finished_at proto dostal ok/fresh i při výchozí kontrole DB a uploadů. Zelený čteč není úplná validace formátu ani důkaz existence neprázdných archivů.

Vlastní require_true je přísné `is True`. Chybějící encrypted, False, číslo 1 nebo text true podmínku nesplní. Ostatní booleany či texty přenášené jako extras se samy automaticky nepovažují za ověření.

## Pořadí časových a obsahových pravidel

Nejprve se ověří čitelnost a čas. Více než hodina do budoucnosti znamená clock_skew. Přesná hodina je ještě tolerovaná a může mít záporné stáří. Pak následují povinné true příznaky, známé nekladné velikosti a až následně stáří a deník. Nezašifrovaný doklad proto neskryje důvod stale; budoucí neplatný čas ale zastaví vyhodnocení ještě před šifrováním.

Stáří je pro rozhodnutí původní rozdíl v hodinách. Přesná hodnota prahu je stále čerstvá, chyba vzniká až při `age > threshold`. Zobrazené age_hours se zaokrouhlí na dvě desetinná místa, takže stejný zaokrouhlený údaj může být těsně na různých stranách hranice. Obecný clock_skew vrací age_hours=None; samostatná testová brána záporné stáří ponechává.

Ne všechny typové chyby jsou zachyceny. NaN nebo Infinity při celočíselném převodu obecného čteče mohou vyhodit ValueError/OverflowError. Textové extra pole použité jako povinná velikost může selhat při porovnání a explicitní naivní now při odečtu vědomého času. Běžní producenti takové hodnoty nevytvářejí v ověřovaném kontraktu; dokumentace je přesto nepřekládá na příslib, že libovolný poškozený soubor vždy skončí jen unknown.

## Deník selhání a pořadí událostí

Deník obsahuje consecutive, last_error a failed_at. Chybějící nebo nerozpoznaný deník vrací neznámý počet, nikoli nulu. Při čerstvé potvrzence se dokládá novější chyba pouze tehdy, když je počet alespoň jedna a parsovatelný failed_at je přísně pozdější než finished_at. Stejný nebo starší čas výsledek nezhorší. Novější chyba nastaví failing, ale zachová údaje o posledním dokončeném úspěchu.

Nad starým dokladem se používá slabší podmínka: samotný kladný počet v deníku stačí pro failing, bez srovnání časů. Nevymazaný starší deník proto může znovu ovlivnit zestárlou potvrzenku. Čteč neurčuje stáří deníku jako samostatnou veličinu. U obecného backup čteče se navíc deník vůbec nedostane ke slovu, když chybí nebo je neplatná samotná potvrzenka. Samostatná testová brána v takové situaci deník použije.

Příslušné skripty mají při úspěchu nulovat deník. Zda k tomu skutečně došlo, je otázka konkrétního provozního dokladu a logu; tvorba dokumentace je nečetla. Neznámý nebo starý doklad sám neprokazuje, že práce neproběhla, protože zápis potvrzenky má vlastní chybovou cestu.

## NAS a záloha celého serveru

NAS čteč dělá kopii výsledku, původní mapu nemění. Při původním unknown je mechanismus neznámý, jinak push. Pouze error/stale přeznačí na unknown; doložené failing nebo jiná obsahová chyba zůstávají. Velikosti, cíl a původní cesta zůstávají dostupné i u starého dokladu. Nula nově kopírovaných souborů může být správná, pokud již existující kopie producent ověřil a přeskočil.

Záloha serveru vyžaduje encrypted=true a kontroluje přítomnou velikost docker_root_bytes. Pole verified pouze přenáší. **Text čerstvé karty přesto tvrdí rozšifrování a rozbalení bez ohledu na hodnotu verified.** Podporovaný producent zapisuje verified podle zvoleného režimu full nebo quick. Quick rozšifruje nejvýše začátek do 1 MiB a ověří gzip značku; full projde celý dešifrovaný stream a seznam taru. Čteč oběma může dát stejný silný text. Ani full samo není zkouškou obnovené aplikace.

Při kontrole proto použijte skutečné pole režimu, důkaz běhu producenta a [postup záloh](../provoz/zalohy.md), ne pouze zelenou větu. Režim local je také předáván jako údaj; zelená neznamená, že archiv leží na odděleném NAS. Chybějící velikost nebo syntetické verified=False nejsou tímto readerem úplně odmítnuty.

## TLS: stáří kontroly není platnost certifikátu

Čteč certifikátu žádný server nekontaktuje. Použije obecný doklad a jeho days_left, issuer a verify_ok. U čerstvé kontroly explicitní verify_ok=False vede na verify_failed. Neprázdný vydavatel musí bez ohledu na velikost písmen obsahovat nastavený text Let's Encrypt; jiná autorita vede na wrong_issuer. Toto je pravidlo dané instalace, nikoli tvrzení, že jiné veřejné autority nefungují. Chybějící vydavatel nebo explicitní potvrzení ověření vedou na unknown.

Pokud známý počet dní klesne pod 21, může zhoršit chybějící dílčí ověření na expiring_soon. Verify_failed a wrong_issuer se však vracejí dříve. Přesně 21 dní ještě nepřekročí varovnou hranici. Nula nebo záporný počet skončí už v obecné kontrole jako empty_artifact; chybějící počet má no_days_left. Počet dní tedy není jediným vstupem rozhodnutí.

U stale dokladu se vydavatel a verify_ok znovu nehodnotí jako současný stav. Čteč odečte celé uplynulé dny od původního days_left a výsledek označí days_left_extrapolated. Bez překročení hranice zůstává unknown; pod 21 dní dostane expiring_soon_stale. Dopočet neví, zda mezitím proběhla nová obnova.

Současný dopočet používá age_hours už zaokrouhlené na dvě desetinná místa. S původní rezervou 23 dní a skutečným stářím 71,999 hodiny se uloží 72,00 hodiny, odečtou tři dny a vyjde 20, tedy varování. Nezávislé dělení původního stáří dává teprve dva celé dny a 21 zbývajících. Tato několikasekundová hraniční odchylka je popsána jako mez implementace; vzorec aplikace nebyl upraven.

## Úklid a testovací brána

Úklid používá stejný obecný časový postup, ale bez archivních velikostí a s týdenním prahem 180 hodin. Stará potvrzenka zůstává error, neznámá unknown. Doložené selhání má vlastní text. Doklad nedokazuje každý dílčí výmaz; [provozní kapitola](../provoz/uklid-dat.md) vysvětluje vnitřní zachycené chyby producenta.

Testovací brána má čas v poli kdy. Rozlišuje prázdný soubor jako empty. Při chybějícím, nečitelném, prázdném nebo neplatném dokladu může kladný deník změnit unknown na failing. To znamená, že noční obal nedošel k výsledku, nikoli že dokončená sada měla neúspěšné testy.

Po platném čase má přednost více než hodina do budoucnosti, poté novější doložené selhání a stáří. Starý zelený i červený běh je unknown/stale, pokud jej nepřebije deník. U čerstvého běhu se požaduje režim plna; jiný režim má přednost i před červeným flagem. Potom zelena=False znamená error/red, chybějící správný boolean unknown a True musí mít alespoň 100 prošlých testů.

Čteč důvěřuje explicitnímu zelena a nekontroluje, že padlo/chyb/cervene jsou v souladu nebo že se součty rovnají sesbirano. Syntetické zelena=True, proslo=100 a zároveň padlo=4 prošlo jako ok. Zelená karta tedy není nezávislý přepočet celého testového reportu. Commit se zobrazuje, ale neporovnává automaticky s nasazenou revizí. Seznam neúspěšných jmen obsahuje jen řetězce; limit vykreslených jmen řeší až šablona.

Programové přepsání min_passed ovlivní rozhodnutí. Text too_few však používá globální výchozí mez 100. Při min_passed=50 a proslo=49 tedy čteč správně odmítne výsledek podle meze 50, ale věta uvede 100. Běžná stránka používá výchozí mez; odchylka je významná při jiném volajícím nebo změně konfigurace kódu. Trvání se v textu zaokrouhluje na minuty a commit se zkrátí na osm znaků.

## Důkaz a hranice ověření

Původní dva čteče a čistá politika byly ověřeny ve 140 kontrolách. Všechny soubory, které čteče otevřely, byly vytvořené syntetické potvrzenky v dokumentační pracovní složce. Skutečné zálohy, logy, klíče, NAS, server, certifikát, cron ani testovací proces nebyly načítány nebo spouštěny. Ověření popisuje chování čtečů, nikoli zdraví produkce nebo obnovitelnost uložených dat.

Původní regresní scénáře potvrzenek, deníků selhání, testovací brány a certifikátů mají [samostatný výklad](../vyvoj/testy-dohledu-v5.md). Významové přečtení testového souboru je oddělené od jeho spuštění.
