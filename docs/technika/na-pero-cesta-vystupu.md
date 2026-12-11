# Odkud pochází řádek Na pero

[Technická příručka](README.md) · [Čtení karty návrhu](../uzivatel/karta-navrhu.md) · [Samostatná korekce](../uzivatel/korekce.md) · [Vzorec převodu](../medicina/davka.md#převod-na-krok-pera)

Řádek **Na pero** převádí již hotový návrh na krok nastaveného pera. Hlavní číslo návrhu zůstává přesné. Serverové zaokrouhlení, přijetí návrhu a záznam skutečného podání jsou tři různé operace. Tato kapitola propojuje jejich konkrétní implementaci; pravidla zaokrouhlení popisuje existující `CALC-NA-PERO`.

## Celá cesta hodnoty

```mermaid
flowchart TD
  A[Nastavení per a poslední rychlé pero] --> B[Výběr kroku v telefonu]
  B --> C[Požadavek suggest nebo korekce]
  C --> D[Hotový serverový návrh]
  D --> E[na_pero_pro_navrh a na_pero]
  E --> F[Text a hodnoty v odpovědi]
  E --> G[Volitelné uložení hlavní hodnoty pro rozbory]
  F --> H[NaPeroPole a NaPero]
  H --> I[Podmínky vykreslení karty nebo korekce]
  I --> J[Řádek Na pero a případná poznámka]
  I --> K[Oddělená volba ručního zápisu z karty]
  K --> L[Potvrzení návrhu a otevření formuláře]
  L --> M[Uživatel zkontroluje a uloží skutečnou dávku]
```

| Krok | Konkrétní vlastník | Co předává dál |
|---|---|---|
| Volba pera | `BolusCalculatorCubit._krokVychozihoPera` a `krokVychozihoPera` | Krok v U, případně absenci po chybě |
| Přenos | `BolusCalculatorApiClient.suggest` / `korekce` | Nenull krok jako `pen_step_u` |
| Serverová odpověď | `routers/bolus_calculator.py` → `na_pero_pro_navrh` | Pole `na_pero` pro hlavní, historickou a gramovou větev |
| Vlastní pravidlo | `services/na_pero.py::na_pero` | Celek, krok, stav, číslo nebo null, směr, důvody a hotové texty |
| Mobilní převod | `NaPeroPole.fromJson`, `NaPero.fromJson` | Oddělené modely jednotlivých větví |
| Karta jídla | `MealInsightCard.radekNaPero` → `_naPeroRadek` | Text a poznámku pod odpovídajícím číslem |
| Korekce | `KorekcePage._Navrh.build` | Hlavní řádek při stavu `davka` a odpovídajícím čísle |
| Pomocný záznam | `pen_dose_u_k_ulozeni` a router | Jen hlavní `davka_u` do `bolus_suggestions.pen_dose_u`, pokud existuje číslo a návrh |
| Ruční evidence | `davkaKRucnimuZapisu` → `_prijmout` → `InsulinEntryPage` | Předvyplnění samostatného formuláře po úspěšném přijetí návrhu |

Koncové body jsou `/api/v1/bolus-calculator/suggest` a `/api/v1/bolus-calculator/korekce`. Router je skutečně připojen v serverovém `main.py`; samotná existence helperu tedy není jediným dokladem použití. [Mobilní kontrakt](kalkulacka-mobilni-kontrakt.md) a [řízení kalkulačky](kalkulacka-rizeni.md) vysvětlují ostatní vstupy a revalidaci.

## Odkud se bere krok

Telefon načte konfigurace per a požádá DAO o poslední rychlé sériové číslo. Helper vybírá pouze konfigurace s `insulinType == 'rapid'`: nejprve shodu sériového čísla, jinak první rychlé pero v seznamu, jinak 1 U. Getter `PenConfig.krokPeraU` přijme kladné konečné vlastní nastavení; bez něj použije 0,5 U pro model Echo Plus a 1 U pro ostatní modely. To je nastavení aplikace, nikoli nové zjištění fyzických vlastností konkrétního pera.

Při chybě čtení nebo chybějící registraci služby vrátí Cubit null a klient pole vynechá. API přijímá nenull krok pouze jako konečné číslo `0 < pen_step_u <= 5`. Samotný číselný helper má širší interní kontrakt a neplatný krok nahrazuje 1 U; přímé volání helperu a HTTP validace nejsou totožné vrstvy. Server pro tento převod nevybírá pero z `user_pen_configs`.

V aktuálním mobilním zdroji karta jídla i stránka Korekce nejprve čekají na `SyaiDoDb.predVstupemDavky` a teprve potom volají `loadSuggestion` nebo `loadKorekce`. Přenos se pokusí dostat frontu Syai do místní DB; výchozí limit je tři sekundy a chyba či timeout jsou fail-open, takže kalkulačka pokračuje s tím, co už v DB je. Tato nová předřazená cesta může aktualizovat vstupní glykémii, ale nemění výběr kroku pera ani pravidlo `na_pero`.

## Kdy server číslo vůbec připraví

Obal `na_pero_pro_navrh` při `eat_carbs_instead` nebo `iob_authority_uncertain` vrací celé pole jako null. U stropu aktivního inzulinu vynechá hlavní řádek; případné samostatné varianty může v odpovědi stále sestavit. IOB a ISF bere z hotového `breakdown`, nikoli z nového dotazu pro zaokrouhlení.

Samotné `na_pero` vrátí null pro neplatný či záporný celek. Rozlišuje stav `nula`, `mene_nez_krok` bez číselného `davka_u` a stav `davka`. Přesné prahy, pořadí větví a tolerance `1e-9` jsou ve [výpočtové kartě](../medicina/davka.md#převod-na-krok-pera) a [individuální referenci](../reference/backend/na-pero-helper.md). Chybějící údaj o riziku sám nevytvoří důvod zaokrouhlení dolů.

Router zpracuje chybu doplňkového převodu tak, že vrátí `na_pero=null`; nepřepisuje kvůli ní již hotový návrh. Text a případný důvod připraví serverový překlad, například **Na pero: … U** nebo **Méně než … U**. Telefon je nevypočítává znovu.

Je-li v hlavním řádku číselné `davka_u` a odpověď má `suggestion_id`, router se pokusí zapsat `pen_dose_u` jen do návrhu stejného uživatele. Selhání tohoto pomocného `UPDATE` zaloguje a vrátí zpět jeho transakci, ale hotovou odpověď dál vrátí; `pen_dose_u` tedy není podmínkou úspěchu endpointu.

## Kdy se řádek v telefonu ukáže

`NaPero.fromJson` vyžaduje číselné `celkem_u` a neprázdný text. Jiný kontejner či chybějící povinná hodnota znamenají chybějící řádek. Model `patriK` dále vyžaduje `abs(zobrazená_dávka − celkem_u) < 0,05 U` a `abs(celkem_u) >= 0,05 U`. Toto porovnání používá mobilní `double`; není novým klinickým zaokrouhlením.

Převod do mobilních modelů je ztrátový: `NaPeroPole` zachová `krok_u` jako `krokU`, ale nezachová `krok_z_pozadavku`; jednotlivý `NaPero` zachová celek, stav, dávku, směr a hotové texty, nikoli serverová pole `krok_u` a `duvody`. UI proto tyto zahozené hodnoty nemůže používat jako vlastní rozhodovací vstup.

Na kartě jídla se při dvou dostupných variantách vybere řádek příslušné záložky. Při jedné dostupné variantě karta preferuje hlavní řádek a až potom záložku. Chybějící řádek známé záložky sám model `proZalozku` nenahrazuje jinou větví. Karta také při `iobStrop.naStrope` potlačí řádek jako celek, i kdyby odpověď obsahovala vedlejší variantu.

Na stránce Korekce se používá pouze hlavní řádek, jen ve stavu `davka` a po kontrole `patriK`. Vykreslovací klíče jsou `bolus_na_pero` na kartě a `korekce_na_pero` na stránce korekce. Nejde o nově pořízené snímky produktu.

Obě plochy nyní vedle glykémie ukazují také její dohledaný zdroj a mohou zobrazit varování, že dávky v karanténě nemusí být zahrnuté v IOB. Jde o samostatné kontextové prvky: v posouzených tělech nemění `editedDose`, výběr větve ani podmínku `patriK`. Okolní číselné texty používají desetinnou tečku nebo čárku podle jazyka aplikace; hotový serverový text řádku **Na pero** se nadále zobrazuje přímo a telefon z něj nové číslo nepočítá.

Ruční změna hlavního čísla, která nesplní toleranci, řádek skryje. Stav `nula` serverového převodu ale není sám univerzálním zákazem zobrazení: původní kladný celek alespoň 0,05 U může mít převod na nulu a stále odpovídat podmínce `patriK`. Přesná či téměř přesná původní nula pod touto hranicí se neopakuje.

## Tři různá místa pro dávku

| Místo | Jaká hodnota do něj vstupuje | Co tím není doloženo |
|---|---|---|
| Upravitelná dávka v kartě | `suggestedDose` ze serveru, později volba uživatele nebo větve | Není automaticky nahrazena `davka_u` |
| Pomocné `pen_dose_u` na serveru | Pouze hlavní serverová číselná hodnota `na_pero.navrh.davka_u` | Neprokazuje vykreslení konkrétní záložky, nastavení pera ani podání |
| Ruční formulář otevřený z karty | Výsledek `davkaKRucnimuZapisu`, po úspěšném přijetí | Samotné předvyplnění nevytvoří inzulinovou dávku |

Přijetí na kartě stále posílá přesnou aktuální `editedDose`. Po úspěšné odpovědi se aplikace best-effort pokusí uložit lokální `pending_bolus_suggestion_id` a `pending_bolus_suggestion_ts`; chyba těchto preferencí neruší již přijatý serverový návrh. Teprve potom může otevřít existující formulář s `initialAmount`, který uživatel samostatně potvrdí nebo upraví.

Pro ruční formulář prochází helper hlavní, historický a gramový řádek v tomto pořadí a vybírá první, který odpovídá zobrazenému číslu. Má-li stav `davka` a nenull hodnotu alespoň 0,05 U, převezme ji. Odpovídající nečíselný či nulový stav nabídku potlačí. Pokud žádný odpovídající řádek neexistuje, může použít hlavní zobrazené číslo; u čísla pod 0,05 U nabídku nevydá. Neprovádí nové zaokrouhlení podle kroku.

Tento helper nevolá stejný výběr aktivní záložky jako renderer. U ručně sestavené rozporné odpovědi proto nelze jen z popisku záložky odvodit, který řádek bude pro formulář první. Při běžném čtení vždy zkontrolujte skutečně předvyplněné množství a čas. [Uživatelský postup](../uzivatel/karta-navrhu.md#zapsat-dávku-ručně-přímo-z-karty) popisuje potvrzení a následné uložení.

Na stránce Korekce je řádek `korekce_na_pero` pouze výstupem. `potvrditKorekci` potvrzuje aktuální `editedDose`, nikoli `na_pero.navrh.davka_u`; po úspěchu se best-effort ukládá místní `KorekceToken` s `suggestion_id` a časem ťuknutí pro následný sken. Když token uložit nelze, otevře se ruční fallback s přesnou `editedDose`. Akce **Zrušit** ve zprávě maže jen lokální párovací token, nikoli už přijatý serverový návrh.

## Ověření a odborné meze

Tato cesta byla ověřena statickým čtením konkrétních těl a návazností. Nevznikl nový aplikační test, HTTP průchod, dotaz do DB, produktový snímek ani klinická zkouška. Z původních deseti vybraných souborů zůstává šest byte-shodných s dříve zaznamenaným stavem; dvě backendové lokalizace změnily reportové texty mimo tuto cestu a dvě mobilní plochy přidaly právě popsaný Syai předkrok, zdroj glykémie, varování karantény a formátování. Čtyři nové přímé závislosti jsou připnuté k aktuálním zdrojům, nikoli prohlášené za součást dřívějšího APK base. Nejde o reprodukci buildu ani kontrolu telefonu; dostupnost posuzujte podle [matice vydání](../zmeny/vydani.md).

Kód dokládá implementaci podmínek `CGM < 6`, rychlosti `< −0,03`, `IOB × ISF > 3` a ostatních prahů; **tato vazba sama nedokládá jejich individuální klinickou vhodnost**. U `CALC-NA-PERO` je doloženým podkladem konkrétní zdrojový modul. Nový primární klinický zdroj ani odborné schválení těchto vlastních prahů tato kontrola nezískala. Komentář o schválení majitelem není nezávislé odborné posouzení. [Bibliografie](../medicina/zdroje.md) rozlišuje rozsah skutečně přečtených odborných pasáží.
