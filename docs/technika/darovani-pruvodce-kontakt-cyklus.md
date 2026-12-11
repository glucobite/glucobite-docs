# Průvodce darováním, kontakt a samostatný souhlas cyklu

[Celý uživatelský průchod](../uzivatel/darovani-pruvodce.md) · [Mobilní darovací tok](darovani-dat-mobil.md) · [Serverové API](../api/darovani-dat.md)

Tato kapitola popisuje celé tři mobilní zdroje: `darovani_pruvodce_page.dart` (803 řádků), `widgets/kontakt_volby.dart` (94) a `souhlas_cyklus_page.dart` (80). Obsahují 89 současných definic, z toho 46 anonymních rolí, a samostatně 44 polí. Role jsou součástí 89, nikoli další funkce. Tři odstraněné původní callbacky zůstávají pouze v pracovní historii.

Jde o současný zdrojový kontrakt. Žádná aplikace, síťový požadavek, souhlas skutečného účtu, plugin úložiště ani test nebyly při tomto ověření spuštěny. Doklady sestavení či nasazení patří do [vydání](../zmeny/vydani.md); nelze jimi nahradit telefonní průchod nebo aktuální konfiguraci konkrétního serveru.

## Dosažení a závislosti

`_Obsah._otevritPruvodce` ve zdroji `darovani_page.dart` otevře přes `context.push<bool>` cestu `/donation/pruvodce`. Po návratu zavolá `cubit.nacti()` bez ohledu na vrácený bool. Router přiřazuje jméno `donation-pruvodce` a vytváří `const DarovaniPruvodcePage()`.

Widget dovoluje vložit čtyři závislosti. Bez nich State lazily použije `getIt<DonationApiClient>()`, `getIt<ConsentsRepository>()`, nový `OdvolaciKodUloziste` a výchozí sdílení podřízené karty. Konkrétní DI váže klienta darování i klienta souhlasů na stejné autentizované `apiClient.dio`.

`KontaktVolby` je společný StatelessWidget průvodce a editoru. Nemá vlastní HTTP ani vlastní stav serverových voleb. Jeho tři callbacky pouze předávají změny rodiči. `SouhlasCyklusPage` má vlastní State, ale jen pro místní checkbox a návratový výsledek. Otevření ani potvrzení této podstránky samo nepíše `grant`.

Úplné prototypy, jednotlivé významy a kontrakty polí jsou v [referenci průvodce](../reference/mobile/darovani-dat-pruvodce.md) a [referenci kontaktu a cyklu](../reference/mobile/darovani-kontakt-a-cyklus.md).

## Načtení a sedm kroků

`initState` spustí `_nactiStav` bez čekání. Metoda nejprve resetuje chybový důvod a nastaví loading. Po úspěšném GET uloží status, obnoví `vychoziVyber`, vynutí `cycle=false`, vybere interval a obnoví kontakt, adresu i domácnost. Při dostupných textech se nové načtení textů nevyžaduje; jinak `_nactiTexty()` začne bez čekání na jeho Future.

`_telo` dává přednost načítání a poté nedostupnosti. Při nulovém nebo nedostupném statusu zobrazí důvod. Opakování se objeví jen při `_chybaStavu!=null`. Samotný zákaz funkce bez selhání GET proto není stejná obrazovka jako chyba spojení.

| Index / lidské číslo | Obsah | Podmínka běžného pokračování a účinek |
|---|---|---|
| 0 / 1 | Účel, soukromí, názvy jídel, příjemce a otisky | Pokračovat mění místní krok. |
| 1 / 2 | Kategorie, kontakt a domácnost | Alespoň jedna true kategorie a `_emailOk`. |
| 2 / 3 | Informace o frekvenci | Bez voliče; pokračování nemění `_interval`. |
| 3 / 4 | Náhled, základní údaje, počty a ukázka | `_nahled!=null&&!_nahledNacita`. |
| 4 / 5 | Základní text, dokumenty a dva checkboxy | `_lzeZapnout`, potom posloupnost zápisů. |
| 5 / 6 | Odvolací kód nebo vysvětlení nepřítomnosti | Pokračovat skryje `_kod` a nastaví index 6. |
| 6 / 7 | Hotovo, termín a případné chyby | Zavřít nebo požádat o přípravu. |

`_jdiNa(int)` nemá vlastní validaci indexu; běžní volající používají 0–6. Vstup do indexu 3 vždy spustí nový náhled, vstup do 4 zkusí texty při nedostupném modelu. Ostatní indexy ve switchi obsahu i tlačítek spadají do výchozí větve Hotovo.

## Interval: tři odlišné vrstvy

Používá se již existující technická identita `CALC-DONATION-MOBILE-SELECTION`; nejde o nový klinický výpočet.

| Vrstva | Přesný současný kontrakt |
|---|---|
| Inicializace State | `_interval=kDonationDefaultInterval`, tedy 1 před načtením (do 5. 11. 2026 to bylo 7). Během úvodního loading není běžná lišta dostupná. |
| Po GET v průvodci | Platné uložené 1, 7 nebo 30 se zachová. Null nebo nepodporovaná hodnota přejde na `kDonationWizardInterval=1`. |
| Mobilní getter modelu | `DonationStatus.vychoziInterval` nahrazuje null/neplatnou hodnotu konstantou `kDonationDefaultInterval`, od RUN8 B8-M (5. 11. 2026) číslem 1, dřív 7. Průvodce jej už nepoužívá; editor ano. |
| Nový serverový záznam | `_nastaveni_nebo_nove` zakládá 1; `nastaveni_out(None)` vrací také 1. Existující nastavení vrací uloženou hodnotu. |
| ORM a databázová deklarace | `DonationSettings.interval_days` má modelový `default=1` a od migrace 0109 (RUN8 B8, 5. 11. 2026) také `server_default="1"`; dřív `"7"` z migrace 0105. To je zdrojová deklarace; podle migrace se stávající řádky nemění a neprokazuje odečet skutečné DB. |
| Zobrazení průvodce | `_krokInterval` pouze vypíše `f9IntervalDenneInfo`. Nenastavuje pole a nenabízí ChoiceChip. |
| Editor | Nadále zobrazuje 1/7/30 a může uložit jiný interval. Jeho výklad je samostatný. |

Předpokládat vždy parametr 1 podle textu by bylo chybné například při uložených 7 dnech: GET ponechá 7, náhled i enable odešlou 7 a informační věta zůstane denní. Tento rozdíl je staticky odvozený kontrakt, nikoli zde pozorovaný plánovací incident.

Průvodce posílá `intervalDays` i do `preview`. Současný serverový `post_preview` ovšem volá `sluzba.nahled(db,user_id,body.categories)` bez této hodnoty. Obsah ukázky proto nelze vydávat za přímé zobrazení zvoleného intervalového okna. Vlastní vzorkování a překryvy popisuje [serverová příprava](darovani-dat-balicky.md).

## Samostatný cyklický souhlas

`_textCyklu` čte položku `data_donation_cycle` z načtených textů. `_katalog` zahrne `cycle` pouze při nenulovém textu tohoto účelu. Neověřuje v této zobrazovací bráně verzi. Ostatní kategorie ponechá v serverovém pořadí.

`_zmenKategorii('cycle',true)` otevře `MaterialPageRoute<bool>` se `SouhlasCyklusPage(text:_textCyklu)`. Vrácené `true` a `mounted` nastaví `_cyklusSouhlas=true` a příslušný výběr true. Vypnutí cycle nastaví potvrzení false. U ostatních klíčů pouze přepíše mapu.

Samostatná stránka ukáže předaný nadpis a tělo, checkbox a dvě akce. Null text má vysvětlení a zakázané potvrzení. Tlačítko Zpět vrací false; systémové Zpět může vrátit null. Kladné potvrzení vrací true pouze při existujícím textu a `_chk=true`. Stránka nemá vlastní fetch, retry, úložiště ani grant.

Závěrečné `_zapnout` znovu čte cyklický text a jeho verzi. Je-li cycle vybraný a místní potvrzení i text/verze přítomné, zavolá druhý `ConsentsRepository.grant` s účelem, verzí, skutečným locale modelu a případným hash. Jinak pro enable vytvoří kopii mapy s cycle=false.

Případný pozdější PUT kontaktu/domácnosti používá původní `_vyber`, nikoli lokálně očištěnou mapu enable. Samotná tato odlišnost nedokládá vývoz dat bez souhlasu: serverový `ma_souhlas_cyklu` nezávisle používá `ConsentService.has_consent` a výjimku převádí na false. Před skutečným čtením i náhledem služba při chybějícím souhlasu vynutí cycle=false. Podrobnosti serverové brány a exportu vlastní serverová kapitola; mobilní potvrzení je s ní pouze propojené.

## Kontakt, e-mail a domácnost

`_ukazKontakt` a `_ukazDomacnost` testují odlišnost příslušného pole settings od null. Známé false je tedy podporovaná vypnutá volba; null vede ke skrytí. To není kontrola konkrétní verze backendu ani příkaz něco smazat.

`KontaktVolby.build` bez obou podpor vrátí `SizedBox.shrink`. Kontakt tvoří přepínač s varováním; při jeho zapnutí se zobrazí `TextFormField` s `initialValue`, e-mailovou klávesnicí a vypnutými návrhy/opravami. Prázdná nebo nesprávně zapsaná adresa má chybový text. Pole nepoužívá rodičovský controller, takže jeho initialValue není obecná smlouva průběžného přepsání živého FormField State při každé změně konfigurace.

`povoleno=false` předá přepínačům `onChanged=null` a poli `enabled=false`. Průvodce nechává výchozí true; editor může použít vlastní busy. Jde o ovladatelnost UI, nikoli serverovou autorizaci.

Místní e-mailová brána je přesně:

```text
kontakt_effective = _kontakt && _ukazKontakt
emailOk = !kontakt_effective || jePlatnyEmail(_email)
jePlatnyEmail(s) = /^[^@\s]+@[^@\s]+\.[^@\s]{2,}$/.hasMatch(s.trim())
```

Neověřuje existenci adresy. Místní helper nemá délkový limit serveru. Server ořízne text, připustí prázdný řetězec pro smazání, jinak vyžaduje délku nejvýše 254 a vlastní regex s alespoň jedním znakem za poslední tečkou. Proto například velmi dlouhá syntakticky správná adresa může projít lokální branou a skončit chybou PUT. Nejde o skutečně odeslanou adresu v tomto běhu.

Klient při `contactOptIn=true` pošle oříznutý e-mail, při false pošle null. Je-li bool null, nové pole vynechá. Serverové `uloz_nastaveni` vykládá None jako zachování, explicitní false jako vypnutí kontaktu a vymazání e-mailu; share_household None také zachovává.

## Pořadí zapnutí a částečné výsledky

```mermaid
sequenceDiagram
    participant U as Člověk
    participant W as Průvodce
    participant C as Souhlasy
    participant D as Darovací API
    participant S as Úložiště telefonu
    U->>W: Obě potvrzení a Zapnout
    W->>C: grant data_donation
    opt Cyklus vybraný a místně potvrzený
        W->>C: grant data_donation_cycle
    end
    W->>D: enable s kategoriemi a intervalem
    D-->>W: Výsledek a případný kód
    W->>S: Automatický pokus uložit kód
    opt Efektivní kontakt nebo domácnost true
        W->>D: putSettings s volbami
    end
    W-->>U: Kód; pak Hotovo a případná chyba voleb
```

Základní `_lzeZapnout` vyžaduje oba checkboxy, text i verzi, !busy a available. E-mail, alespoň jedna kategorie a model náhledu jsou brány předchozích navigačních kroků. Getter je znovu nevyhodnocuje.

`ConsentsRepository.grant` pro darovací účely nezrcadlí diagnostickou/crash cache; tyto místní zrcadlové účinky patří jiným purpose. `ConsentsApiClient.grant` posílá verzi a jen neprázdné volitelné locale/hash. Starší text bez hash proto neznamená, že klient vynutil jeho odeslání. Text a účelová verze mohou použít modelový fallback.

| Místo selhání | Co mohlo zůstat provedeno | Co uvidí člověk |
|---|---|---|
| Základní grant | Výsledek může být při ztracené odpovědi nejistý. | Chyba zapnutí. |
| Grant cyklu | Základní souhlas již mohl být uložen. | Chyba zapnutí. |
| Enable | Oba předchozí grant mohly uspět. | Chyba zapnutí; opakování není rollback. |
| Automatické uložení kódu | Enable již odpovědělo. | Karta kódu ukáže úspěch či neúspěch. |
| Optional PUT | Darování i kódový pokus již proběhly. | Samostatná chyba až na Hotovo. |
| Odchod před závěrečným mounted | Již zahájené operace nejsou tímto testem zrušeny. | Zaniklý State neobdrží závěrečný rebuild. |

### Vypnutí obou starších voleb

Přesná podmínka optional zápisu je `_ukazKontakt&&_kontakt || _ukazDomacnost&&_domacnost`. Při false/false se PUT vůbec nevolá. Serverové `zapnout` mění enable, kategorie, interval a identitu, ale kontakt ani domácnost nepřepisuje. Pokud tedy GET přinesl true/true a člověk obě místní volby vypne, výsledné serverové hodnoty mohou zůstat true/true bez `_chybaVoleb`.

Jde o místní kandidát `FINDING-DONATION-WIZARD-OPTIONAL-OFF`, se staticky doloženou podmíněnou stopou. Není to pozorovaný únik ani provedená oprava. Editor `_ZmenaNastaveniPage._ulozit` oproti tomu známé false předá přes Cubit až do PUT. Příručka proto doporučuje editor a kontrolu uloženého výsledku. Téma se neduplikuje s obecnou identitou částečného enable `FIND-D3-797`.

## Kód, návrat a příprava

Po enable se automatické `uloz` provede ještě před posledním mounted testem. `_kodUlozen` zachytí první výsledek. Podřízená karta má vlastní `_ulozeno`; ruční retry rodiči nový úspěch nevrací. Zpět proto může varovat podle starého false. Pokračovat z kódu naproti tomu bez této kontroly nastaví `_kod=null` a `_krok=6`.

`_vysledek` drží původní `DonationEnableResult` a jeho `revocationCode` tímto přiřazením nezmizí. Nejde o nulování paměti. Zabezpečená kopie a serverová kopie jsou další odlišné vrstvy. Již známé meze kódu používají `FIND-D3-798`, nevzniká druhá identita.

Od indexu 5 je `PopScope.canPop=false`. Callback při didPop=true nic nedělá; jinak se při kroku 5, kódu a prvním neúspěchu ukládání ptá. Po potvrzení a mounted skryje _kod a popne s bool podle existence výsledku. Navigator je zachycen před await dialogu. Odchod neprovádí revoke.

`_vytvoritHned` po přijaté odpovědi `buildPackage()` zobrazí Snackbar a zavře s true. Nečte následný stav jobu ani výsledek odeslání. Přijetí žádosti, vznik připraveného balíčku, přijetí do schránky a vyzvednutí příjemcem jsou různé události.

## Souběh a účet

Načítání stavu, textů ani náhledu nemá pořadové číslo nebo CancelToken. Odpovědi se mohou dokončit v jiném pořadí; poslední callback může zveřejnit starší výběr nebo model. Kontroly mounted zabraňují některým zápisům do zaniklého State, nikoli už provedeným serverovým či platformním účinkům.

Sdílený AuthInterceptor zachycuje generaci tokenu a má odlišnou ochranu pro explicitně označené požadavky `gb_generace`. Zdejší DonationApiClient takovou původní generaci celé průvodcovské operace neoznačuje. To není tvrzení, že veškerá autentizační ochrana chybí: existující ochranu tokenu a 401 je nutné zachovat ve výkladu. Místní meze více await jsou rozšířením `FIND-D3-799`.

Cleanup má mezi klíči `donation_revocation_code`; samotná přítomnost v seznamu není potvrzení fyzického smazání ani záruka proti pozdnímu zápisu z dříve běžícího enable. Před přepnutím účtu nechte akci dokončit a ověřte výsledný stav.

## Rozsah technických pravidel a ověření

Výběr a interval rozšiřují `CALC-DONATION-MOBILE-SELECTION`, podmínky dostupnosti `CALC-DONATION-MOBILE-ERROR-AND-GATES`. E-mailový regex patří modelovému helperu; tato kapitola popisuje jeho konkrétní použití bez druhého počítání algoritmu. Žádný zdejší výpočet neurčuje inzulinovou dávku a není novým klinickým pravidlem.

Celý statický metadata test obsahuje scénáře nové hodnoty 1, zachování uložených 7, skrytého voliče, nepodporovaného cyklu a jeho samostatného potvrzení. Byl pouze přečten. Samostatně jsou v pracovních podkladech uložené ručně odvozené nevykonané scénáře včetně false/false, selhaného PUT a opožděných odpovědí. Úspěšné staré parsery ani testy se neopakovaly.

[Uživatelský průchod](../uzivatel/darovani-pruvodce.md) · [Úplná reference průvodce](../reference/mobile/darovani-dat-pruvodce.md) · [Úplná reference nových widgetů](../reference/mobile/darovani-kontakt-a-cyklus.md)
