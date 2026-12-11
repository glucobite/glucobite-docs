# Aktivní inzulin v telefonu: výpočet, parametry a cache

**Výpočtová identita:** `CALC-IOB-MOBILE-PARAM-CACHE` — IOB U, načtenost tabulky a délka okna minut.

[Technická příručka](README.md) · [Návod nastavení](../uzivatel/nastaveni-iob.md) · [Matematická karta IOB](../medicina/iob.md) · [Serverové parametry](iob-parametry.md)

Telefon počítá IOB ze svých dávkových záznamů a z právě načtené tabulky parametrů. Služba parametrů zajišťuje přenos ze serveru a místní cache; kalkulátor vlastní neměnnou kopii tabulky a oznamuje její změnu. Samostatný klient náběhu pouze čte analytický výsledek nanečisto. Žádná z těchto mobilních tříd sama nepodává inzulin.

Platnost odpovídá [evidenci vydání](../zmeny/vydani.md). Pět popsaných modulů bylo celé vykonáno v izolovaném prostředí; telefon, Flutter render, skutečné HTTP a diskové úložiště nejsou tímto ověřeny. Reference pokrývá všech [29 symbolů výpočtu a parametrů](../reference/mobile/iob-vypocet-parametry.md) a [52 symbolů služby a klientů](../reference/mobile/iob-klienti-cache.md).

## Cesta dat a vlastnictví

```mermaid
flowchart TD
    A[Start aplikace] --> B[Cache parametrů a ID účtu]
    B --> C[IobParametryService]
    D[GET nebo PUT nastavení] --> C
    C --> E[IobCalculator: aktuální tabulka]
    C --> B
    F[DAO: nedávné nesmazané dávky] --> G[Výběr typu a podtypu]
    E --> G
    G --> H[Součet nezaokrouhlených příspěvků]
    H --> I[Dashboard, návrh a grafy]
    J[GET analýzy náběhu] --> K[Samostatná informační karta]
```

Diagram popisuje odpovědnosti, nikoli atomickou transakci mezi pamětí a cache. Zápis do cache následuje až po změně výpočetní paměti; meze při změně účtu jsou uvedeny níže.

Start v `main.dart` načítá cache před prvními výpočty a po přihlášení žádá obnovu. `MainScaffold` žádá obnovu při vzniku, následně v patnáctiminutovém časovači a při návratu do popředí; při zrušení obrazovky časovač ruší. Obnova nemusí pokaždé znamenat síťové volání. Kalkulátor neposílá žádné požadavky, nečte databázi ani SharedPreferences.

Dashboard reaguje na oznámení změny parametrů zrušením a vytvořením odběru dávek pro novou délku okna. Bolusový Cubit počítá vedle celkového místního IOB také příspěvek dosud nesynchronizovaných dávek. Výběr z DAO a stav synchronizace proto patří k významu výsledku stejně jako rovnice. Podrobnosti souběhu identity má [AccountScope](../reference/mobile/ucet-scope.md).

## Tabulka parametrů a validace

Tabulka obsahuje šest podtypů: `fiasp`, `novorapid`, `humalog`, `apidra`, `lyumjev` a `other`. DIA a vrchol jsou celé minuty. Projektové sady jsou následující; názvy vyjadřují předvolbu v GlucoBite, nikoli úplnou shodu s jinou aplikací.

| Podtyp | Loop: DIA / vrchol | Předvolba 5 h: DIA / vrchol | Migrační sada a nenahraný mobil |
|---|---:|---:|---:|
| Fiasp | 360 / 55 | 300 / 55 | 240 / 55 |
| NovoRapid | 360 / 75 | 300 / 75 | 300 / 75 |
| Humalog | 360 / 75 | 300 / 75 | 270 / 65 |
| Apidra | 360 / 75 | 300 / 75 | 255 / 60 |
| Lyumjev | 360 / 55 | 300 / 45 | 240 / 50 |
| Jiný rychlý | 360 / 75 | 300 / 75 | 300 / 75 |

Uživatelský validátor přijímá DIA 240–540 po 15 minutách; vrchol po 5 minutách, pro Fiasp/Lyumjev 35–100, pro ostatní 50–120. Dále vyžaduje `peak*2 <= DIA-10`. U platného nastavení s DIA pod 300 vzniká varování. Neznámý podtyp je chyba a další pravidla se již nevyhodnocují. Chyby blokují uložení, varování nikoli.

Matematická použitelnost je slabší podmínka: všech šest řádků, kladná DIA i vrchol a `peak*2 < DIA`. Může tedy přijmout hodnoty mimo UI rozsah nebo krok. Tuto kontrolu používá načtení tabulky a kalkulátor, nesmí nahrazovat validaci formuláře. Parser tabulky přijímá celá čísla i celočíselné hodnoty typu double, ale ne zlomky. Neplatné NaN odmítne; nekonečno může vyvolat chybu převodu na celé číslo. Serializace sama není validátor.

Porovnání tabulek kontroluje pouze šest známých podtypů a hodnoty DIA/vrcholu. Dodatečné klíče neovlivňují rovnost, přesto je serializace může zachovat. Rovnost dvou tabulek s prázdnými řádky proto sama nepotvrzuje jejich použitelnost.

## Výběr dávek a numerický výsledek

`calculateIobPresne` přijme dávky, čas vyhodnocení, případně explicitní tabulku a přiřazení názvů per k podtypům. Bez explicitní tabulky vždy používá současnou aktivní tabulku; dokud nebyla načtena, použije migrační sadu. Příznak „parametry načteny“ toto náhradní počítání odlišuje.

1. Vynechá prostřiky, známé jiné než rychlé typy a budoucí dávky podle vypočteného stáří.
2. Určí podtyp: uložený podtyp dávky, přiřazení pera, rozpoznání názvu, kompatibilní Fiasp, výchozí NovoRapid. Neznámý explicitní podtyp už nezkouší znovu podle názvu; skončí u výchozího řádku. Prázdná hodnota nalezená v mapě per také blokuje další rozpoznání názvu.
3. Pro každou dávku vezme DIA/vrchol vybraného podtypu, spočítá zbývající podíl a násobí jej množstvím U. Na konci DIA je příspěvek nula.
4. Sečte nezaokrouhlené příspěvky. `calculateIob` zaokrouhlí až konečný součet na jedno desetinné místo. Serverové tři desetinné pozice nejsou chyba samy o sobě.

Typ se převádí na malá písmena, ale neořezává. `null` znamená v čisté funkci předpoklad rychlého inzulinu. Řetězec `lyumjev` je podporovaný podtyp, avšak není položkou samostatné množiny rychlých *typů*; správné rozlišení typu a podtypu musí zajistit volající. Kalkulátor sám nefiltruje smazání, uživatele ani stav synchronizace a neodmítá záporné množství. Současný DAO vyřazuje smazané dávky a omezuje dolní hranici času; uživatelská izolace je odpovědností životního cyklu místní databáze. Z obecné funkce nelze vyvozovat úplnost nebo vlastnictví dodaného seznamu.

Stáří se odvozuje z celých milisekund. Dávka o méně než jednu milisekundu v budoucnosti se může po zkrácení časového rozdílu chovat jako právě podaná. Tento okraj přesnosti není důkaz klinické relevance. Samostatné volání frakce s neplatným vrcholem v polovině DIA může vrátit NaN; veřejný výpočetní helper nevaliduje libovolné explicitně podstrčené parametry za volajícího.

Okno načítání dávek je nejméně 300 minut a jinak maximum DIA tabulky. Aktivní tabulka je při nastavení zkopírována a znepřístupněna změnám včetně vnitřních řádků. Stejné hodnoty a verze nezpůsobí oznámení; změna verze při stejných hodnotách ano. Reset oznamuje změnu pouze při přechodu z načteného stavu.

## Současné a historické IOB

Server vybírá pro bod v čase `t` parametry účinné v `t` a jeho historické dávkové okno zahrnuje relevantní historické DIA. Naproti tomu mobilní `meal_detail_page` a `meal_occurrence_view` volají kalkulátor pro jednotlivé historické body bez explicitní historické tabulky. Jejich body se proto počítají ze současné mobilní tabulky a okno dávek se řídí současnou nejdelší DIA.

Po změně parametrů tedy místní graf dřívějšího jídla nemusí odpovídat serverové časové ose pro stejné datum. Případné zkrácení současné DIA může změnit i počet načtených starších dávek. Číselná shoda modelu při stejných vstupech není důkaz stejného historického výběru parametrů. Jde o staticky doložené volání těchto dvou grafů, nikoli o nově provedený průchod jejich Flutter obrazovkami.

## Obnova, cache a chyby

| Událost | Skutečný postup |
|---|---|
| Načtení cache | Přečte JSON, porovná celočíselné `user_id` s aktivním ID, ověří verzi a tabulku. Cizí/neznámý účet vyvolá pokus o odstranění cache. Vadná struktura se nemusí odstranit. |
| Stáří cache | Samotné načtení nemá horní limit stáří. Vadné datum nebrání použití tabulky; `nactenoV` pak zůstane null. |
| Obnova podle potřeby | Čerstvé znamená načtené parametry a stáří **menší než hodina**. Přesně v jedné hodině se požaduje server. Budoucí čas v cache vychází jako čerstvý. |
| Návrat do popředí | Přímý pokus o GET nejdříve po minutě. Čas pokusu se uloží před síťovým výsledkem, takže i neúspěch další pokus tlumí. Tento čas se změnou účtu neresetuje. |
| GET | Běžná souběžná volání sdílejí jeden Future. Receive timeout je 15 sekund. Chyba sítě, parseru nebo použití se zachytí a vrátí null. |
| Náhradní cache po chybě | Obnovovací obálky zkusí cache, jen pokud nejsou žádné parametry načtené. Existující tabulka zůstává. |
| PUT | Chyba se předává obrazovce. Při současné generaci účtu se odpověď použije; odpověď z překonané generace se nepoužije do kalkulátoru, ale přesto se vrací volajícímu. |
| Použití odpovědi | Nejprve kalkulátor, poslední odpověď a čas v paměti; až potom zápis SharedPreferences. Bez známého ID se do cache nezapisuje. |
| Selhání persistence | Výjimka při zápisu cache se zachytí. Návratové false z `setString` se nekontroluje. Úspěšná paměť tedy neznamená potvrzený zápis na disk. |
| Úklid | Resetuje paměť, pokusí se odstranit klíč. Návratové false z `remove` se nekontroluje. `dispose` pouze odpojí posluchač účtu; rozběhnutý požadavek nezruší. |

Cache obsahuje verzi, ID uživatele, tabulku a čas načtení v UTC. Nenese úplné řádky nastavení s jejich metadata; načtení cache proto neplní vlastnost `posledni`, kterou má služba pro odpověď serveru. Samotná cache nenahrazuje serverové načtení editační obrazovky.

### Meze souběhu při změně účtu

Komentář služby slibuje, že se cache jiného účtu nikdy nepoužije. Kontrola ID a generace existuje, ale nepokrývá všechny mezery s `await`. Řízené syntetické scénáře doložily:

- Odpověď účtu A projde kontrolou generace a změní paměť. Během čekání na prefs se přepne účet na B a paměť se resetuje. Pokračující zápis pak přečte **nové** ID B a uloží pod ním starou tabulku A. Pozdější načtení tuto cache přijme.
- Načítání cache může zachytit ID A, během asynchronní mezery proběhne změna účtu a následné porovnání stále použije zachycené ID A. Načtení nemá vlastní kontrolu generace.
- Dokončení starého GET nastaví ukazatel běžícího požadavku na null, i když mezitím pro novou generaci běží další GET. Následující volání pak může založit třetí požadavek.

Tyto nálezy nejsou tvrzením, že se problém projevil na skutečném telefonu. Popisují dosažitelné pořadí původních metod s řízenými paměťovými náhradami. V dokumentované implementaci nelze ochranu cache považovat za atomickou. Zdroj aplikace nebyl v rámci dokumentování změněn.

Skutečný `AccountSwitchCleanup` odstraňuje osobní klíč cache a resetuje kalkulátor přímo; tvrzení komentáře, že volá právě `IobParametryService.smazCache`, neodpovídá přečtenému volajícímu místu. Úplný průchod identity je v [úklidu účtu](uklid-uctu.md).

## Mobilní API kontrakt

`IobNastaveniApiClient` používá GET/PUT `/api/v1/iob/nastaveni`. PUT obsahuje seznam položek, předvolbu a klíč poznámky; bez poznámky se posílá explicitní null. Null číselné položky vynechává; obnovu předvolby vyhodnocuje server. Odpověď musí obsahovat použitelnou tabulku a verzi, ale jednotlivé doprovodné řádky mají tolerantnější parser: některá čísla zkracuje na celá a neprovádí validaci všech výčtů. Verze může přijít jako číslo a převést se na text. Nekorektní typ podtypu ve varování může vyvolat chybu.

HTTP 422 se převádí na `IobNastaveniOdmitnuto`. Parser preferuje slovník `error`, potom slovník `detail`, poté rozbalené tělo se seznamem chyb nebo zprávou. U ostatních tvarů použije `detail ?? error`; přítomné neřetězcové `detail` tak může zastínit použitelnou zprávu v `error`. Ostatní HTTP chyby i chyby dekódování úspěšné odpovědi se předávají dál. Věcný serverový kontrakt je v [parametrech IOB](iob-parametry.md).

`IobNabehApiClient` čte `/api/v1/iob/nabeh-nanecisto`. Odpověď odlišuje dostupnost analytiky od přítomnosti řádku daného podtypu. Parser toleruje neznámé stavy a nekontroluje uspořádání intervalu; chybějící minimum korekcí/dnů nahrazuje 15/10. Klient nesmí být považován za validátor statistického výsledku. Význam analýzy popisuje [náběh nanečisto](iob-nabeh.md).

## Důkaz a hranice ověření

Provedeno 139 kontrol původních pěti modulů s původním AccountScope jako již dříve popsanou závislostí. Použity paměťové náhrady prefs, Dio, notifieru a řádku dávky; bez skutečné identity, dat pacienta, HTTP nebo systému telefonu. Součástí je deset převzatých numerických případů projektu, samostatná integrace aktivity pro pět dvojic DIA/vrcholu a čtyři stáří dávky s tolerancí 1e−9 a řízené asynchronní mezery. Opakovaný běh po zpřesnění plánování nosiče se do součtu nezapočítává dvakrát.

Numerické kontroly dokazují shodu konkrétních výpočtů a větví. Nedokazují klinickou vhodnost tabulky, úplnost dat, doručení dávky ani bezchybný běh souběhu na zařízení. Úplné významové karty obsahují účel, signaturu, vstupy, výstupy a chyby každého vlastního symbolu.

Navazující [úplný průchod formulářem](iob-nastaveni-obrazovka.md) vysvětluje potvrzení, deaktivaci tlačítek, analytickou kartu a zpracování odpovědi v UI.

[Místní dotazy inzulinového DAO](inzulinove-davky-dao.md) vysvětlují časové okno a jeho obnovu, samostatnou nesynchronizovanou množinu a rozdíl mezi vydanými řádky a dávkami skutečně započítanými matematickým filtrem.
