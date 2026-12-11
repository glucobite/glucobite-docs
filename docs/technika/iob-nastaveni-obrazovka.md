# Formulář parametrů IOB a karta náběhu

**Výpočtová identita:** `CALC-IOB-UI-PREVIEW` — Syntetické IOB4U za 120/180min; text rozdílů a dostupnost uložení.

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/nastaveni-iob.md) · [Mobilní jádro IOB](iob-mobil.md) · [Serverové parametry](iob-parametry.md)

Stránka `IobNastaveniPage` umožňuje změnit tabulku doby působení a vrcholu rychlého inzulinu. Čísla se trvale mění až přes serverový PUT. Vedle formuláře se zobrazuje samostatná informační karta analytiky nanečisto; tato karta parametry nikdy neukládá. Vstupní dlaždice je v Nastavení → Inzulín a pera → Aktivní inzulin (pokročilé).

Úplná [reference formuláře](../reference/mobile/iob-nastaveni-obrazovka.md) obsahuje 62 symbolů, [reference analytické karty](../reference/mobile/iob-nabeh-karta.md) dalších 5. Bylo provedeno 84 izolovaných kontrol původních vybraných metod. Vykreslení, gesta, skutečný Navigator a telefonní životní cyklus nejsou tímto potvrzené.

## Otevření a načítání

```mermaid
flowchart TD
    A[Otevření stránky] --> B[GET nastavení + předvýběr pera]
    A --> C[Samostatný GET analytiky náběhu]
    B --> D{Nastavení dostupné?}
    D -->|ne| E[Chyba a Zkusit znovu]
    D -->|ano| F[Uložená sada + kandidát editace]
    C --> G[Odhad, dosud nepočítáno nebo chyba]
    G --> F
    F --> H[Volba, podtyp, vlastní posuvníky]
    H --> I[Potvrzení změn a příkladu4U]
    I --> J[PUT serveru]
    J --> K[Odpověď, paměť služby a nové hodnoty]
    J --> L[Dialog odmítnutí nebo chyby]
```

Při prvním otevření se spustí současně serverové nastavení a zjištění prvního podporovaného podtypu ze seznamu per. Výsledek formuláře čeká na obě operace. Není to výběr posledně použitého pera. Produkční zjištění per má limit 10 sekund a při chybě ponechá počáteční NovoRapid; podtyp může uživatel přepnout ručně. Opakované **Zkusit znovu** už pera nenačítá.

GET parametrů používá službu s receive timeoutem 15 sekund. Pokud služba vrátí null, stránka zobrazí chybu a nepovolí editaci ani při použitelné cache kalkulátoru. Výpočetní cache neobsahuje úplná metadata odpovědi a není náhradou čerstvého načtení této stránky. Přítomnost cache a dostupnost formuláře jsou dva různé stavy.

Analytika se načítá odděleně, produkčně s receive timeoutem 10 sekund a celkovým čekáním nejvýše 12 sekund. Výjimka nebo `dostupne=false` se zobrazí jako chyba karty. Do dokončení není vlastní spinner karty; čekání se pozná jejím nezobrazením. Opakování GET nastavení analytiku neobnovuje. Je-li hlavní formulář v chybové větvi, karta v této větvi není vykreslena.

Testovací injekce mají jiný kontrakt než produkční obálky: injektovaný getter analytiky nemá zdejší vnější limit, injektovaný getter pera může vyhodit mimo catch. `_nacti` samo výjimku z `Future.wait` nezachytává. Izolovaná kontrola pro tento testovací vstup doložila ponechané načítání; není to doklad běžného pádu produkčního klienta per.

## Uložený stav a rozpracovaný návrh

Uložená odpověď má celou tabulku, verzi a metadata řádků. Editace drží samostatně podtyp, volbu a dva posuvníky. Po načtení má text „teď“ ukazovat hodnoty odpovědi; náhled a posuvníky odpovídají kandidátovi.

| Situace | Skutečné převzetí |
|---|---|
| Metadata řádku pevné předvolby Loop nebo 5 h | Volba se převezme podle metadat, i kdyby se čísla s předvolbou rozcházela. |
| Chybějící řádek metadat | Porovná se celá tabulka se sadou Loop a poté s předvolbou 5 h; jinak Vlastní. |
| Metadata `prevzato` | Volba Vlastní, se zvláštním popiskem převzetí. |
| Přepnutí podtypu | Okamžitě se načtou jeho uložená čísla; neuložený návrh předchozího podtypu se zahodí. |
| Přepnutí na Vlastní | Posuvníky se znovu nastaví podle uložené odpovědi, nikoli podle dříve rozpracovaných hodnot. |
| Předvolba Loop nebo 5 h | Kandidát je pevná tabulka pro všech šest podtypů. |
| Vlastní | Nová vnější mapa a nový vybraný řádek; ostatní řádky jsou převzaté z odpovědi. |

Běžné tlačítko Uložit se povolí jen při platném vybraném řádku, skutečné změně a neprobíhajícím ukládání. Číselný rozdíl tabulky znamená změnu; při stejných číslech ji může představovat také změna metadat na Loop nebo předvolbu 5 h. Pouhé označení Vlastní se stejnými čísly se neukládá. Obnovení výchozí sady je dostupné i bez číselné změny a nepotřebuje platnost rozpracovaného vlastního kandidáta.

Lokální validace kontroluje právě vybraný podtyp. Při ručně podstrčené nekonzistentní tabulce proto nemusí zachytit chybu jiného řádku; autoritativní kontrola odesílaných položek je na serveru. DIA slider zaokrouhluje na 15 minut, peak na 5 minut. Zkrácení DIA automaticky sníží vrchol, pokud přesáhne menší z limitu podtypu a DIA/2−5, zaokrouhlenou dolů na násobek 5. Posuvníky mají omezený rozsah; samotné metody změny nemají kompletní validaci rozsahu.

Při zobrazení se poloha posuvníku ořízne do jeho mezí, ale text zůstane skutečnou kandidátní hodnotou. Oříznutá poloha tedy nedokládá opravený vstup. Chyby jsou vypsané u formuláře, DIA pod 5 hodin dává samostatné varování a příklad se ukáže jen při platném vybraném řádku. Přesné meze a tabulky má [jádro IOB](iob-mobil.md).

## Potvrzení a odeslání

Dialog porovná před/po pro všech šest podtypů a vypíše změněné řádky. Pokud se mění pouze metadata, zobrazí aspoň vybraný řádek se stejnými čísly. Dále porovná modelovou dávku 4U po 120 a 180 minutách, spočtenou původním kalkulátorem pro vybraný podtyp. Jde o syntetický příklad, nikoli o aktuální pacientské IOB. Číslo se formátuje na dvě desetinná místa; přesné `en` má tečku, ostatní kódy čárku.

**Zrušit** nebo zavření bez výsledku vrací false. **Uložit změnu** vrací true, teprve potom vzniká požadavek:

| Operace | Položky PUT | `predvolba` |
|---|---|---|
| Vlastní | Jeden vybraný podtyp s DIA/peak | `vlastni` |
| Loop | Šest podtypů s explicitními čísly sady | `loop` |
| Předvolba 5 h | Šest podtypů s explicitními čísly sady | hodnota předvolby 5 h (výčet je v [API IOB](../api/iob.md)) |
| Vrátit výchozí | Šest podtypů bez DIA/peak; server dosadí šablonu | `vychozi` |

Formulář neposkytuje pole poznámky. Klient přesto posílá klíč `poznamka` s hodnotou null. Úspěšná odpověď se uloží do stavu formuláře a znovu se převezme vybraný řádek. Snackbar ukáže úspěch a případné zprávy serverových varování oddělené novými řádky. Úspěch serveru a použití v paměti se odlišují od neprokázaného zápisu místní cache.

Odmítnutí 422 se zobrazí s parsovanou serverovou zprávou. Dio bez odpovědi vede na text nedostupného serveru, Dio s jiným stavem na HTTP kód; ostatní výjimky na obecnou hlášku s jejich textem. Při čekání na zavření chybového dialogu zůstává ukládání aktivní; finally příznak vypne. Po zániku widgetu se odpověď, hláška ani finally do UI nezapíší, požadavek tím ale není zrušen.

### Doložené meze souběhu

`_uloz` zachytí kandidátní tabulku před čekáním na dialog. Po potvrzení však znovu čte živou volbu, podtyp a u vlastní sady čísla posuvníků. Při řízené změně stavu během čekání proto může potvrdit 420/90, ale odeslat 450/100; u předvolby může poslat zachycená čísla předvolby 5 h se změněným označením Loop. Běžný modální dialog sice odděluje uživatelské ovládání, metoda sama ale nemá neměnný kompletní potvrzený požadavek. Kontrola dokládá přímé vyvolání původních metod v nosiči, nikoli běžné dosažení gestem na telefonu.

Příznak `_ukladam` se zapne až po potvrzení a metoda nekontroluje jeho hodnotu při vstupu. Dvě rozběhnutá potvrzení mohou proto založit dva PUT. Dokončení prvního vypne jediný bool, i když druhý ještě běží; poslední vrácená odpověď může přepsat formulář. Deaktivace tlačítka během síťového ukládání není úplná ochrana tohoto intervalu před ním.

Při změně účtu služba zabrání použití staré odpovědi PUT v kalkulátoru, ale odpověď dál vrací. Formulář kontroluje jen `mounted`. Pokud zůstane připojený, může starou odpověď zobrazit a ohlásit úspěch. Řízený scénář skončil formulářem se starou verzí a současně resetovaným kalkulátorem. Skutečná navigace při přepnutí účtu nebyla tímto nově vykonána; tvrzení o výskytu na konkrétním telefonu by vyžadovalo další důkaz.

## Informační karta náběhu

`textyNabehu` je čistá funkce bez závislosti na lokalizačním delegátu. Podporuje cs/sk/en, ostatní jazyky spadnou na češtinu. Aktuální zdroj používá vykání z U4; jeho doložená instalace je oddělená v [evidenci vydání](../zmeny/vydani.md).

| Vstup | Obsah mezi hlavičkou a patičkou |
|---|---|
| `chyba=true` | Nepodařilo se načíst, i kdyby byl zároveň předán odhad. |
| `odhad=null` bez chyby | Pro tento podtyp se zatím nepočítalo. |
| `malo_dat` | Počet korekcí a dnů proti minimům v odpovědi. |
| `nevim` | Výsledek se nedá spolehlivě určit. |
| Jiný stav bez fit | Nevím; chybějící výsledek se nepřevádí na nulu. |
| Stav s fit | Vrchol, oba konce 95%intervalu pokud jsou přítomné, a srovnávací vrchol uložený ve výsledku analýzy. |
| `navrh` a přítomný návrh | Hypotetická pozdější nabídka s textem limitu 10 minut za 4 týdny. |
| Ostatní stavy s fit | Text „Odhad nesvědčí pro změnu“. Platí i pro neznámý řetězec stavu; funkce výčet nevaliduje. |
| Ruční nastavení a větev s fit | Doplňující text o vlastnoručně nastavených hodnotách. Větve málo dat/nevím jej neukazují. |

Dostupné datum výpočtu se přidá před patičku; cs/sk den.měsíc.rok, en rok-měsíc-den. Klient datum již převedl na místní čas. Údaj „Appka teď počítá“ není živý odběr aktuálního nastavení: jde o hodnotu uloženou v odhadu. Po změně parametrů může být zastaralý. Samotná karta neobnovuje analytiku a neobsahuje žádné tlačítko pro aplikaci návrhu.

## Co bylo ověřeno

Vykonáno 19 původních řídicích metod/getterů stavu, čtyři původní pomocníci a textová funkce karty včetně vnořeného překladače; další callbacky se vykonají uvnitř vybraných metod. Matematické a klientské závislosti zůstaly původní. State, mounted, dialogy, lokalizační delegát, prefs a Dio mají výslovné paměťové náhrady. Potvrzovací a chybový dialog jsou pouze záznamové náhrady; skutečné buildery a úplné stromy byly přečteny staticky.

Konečný výsledek je 84/84. První 83/84 opomenul v očekávání PUT klíč poznamka:null; opraveno pouze očekávání a první výsledek zachován mimo kanonický součet. Nebyl spuštěn Flutter build, render, skutečná navigace, účetní přepnutí, HTTP ani klinické hodnocení.
