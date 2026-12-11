# Model A: 90% interval, uložení a schéma 0103

**Výpočtová identita:** `CALC-MODEL-A-INTERVAL-90` — Dostupná dvojice 90% mezí a její jmenovatel v M4.

[Model A](model-a.md) · [Matematická karta](../medicina/model-a.md) · [M4 hodnocení](../medicina/model-a-hodnoceni.md) · [Reference funkcí](../reference/backend/model-a-interval-90.md)

Současný zdroj U7-9 umí vedle bodového odhadu a 80% intervalu předat a uložit také nominální 90% interval. Účelem je uchovat podklad pro následné hodnocení M4. Nezapíná se tím zobrazení predikce člověku, změna dávky nebo schválení modelu. [Matice vydání](../zmeny/vydani.md) odlišuje zdrojový stav od posledního doloženého nasazení.

## Odkud obě meze vznikají

Model dostane stejný vektor 18 příznaků jako dosud. Jednou vyhodnotí bodový model a kvantilové modely, přeuspořádá kvantily proti křížení a použije stávající kalibraci. Má-li rekalibrační profil, funkce kalibrace vrací intervaly 50/80/90 %. Nová metoda predict_with_interval_90 z téhož výsledku vybere 80% i 90% dvojici. Starší predict z této pětice vrátí pouze první tři hodnoty.

Má-li balík pouze konformní posun pro 80 %, počítá se dál dolní q0.10 minus posun a horní q0.90 plus posun; 90% meze jsou None. Nevznikají rozšířením podle odhadu ani zkopírováním 80% hodnot. Bez podporované kalibrace funkce vyvolá chybu. Označení 90 % je nominální úroveň konstrukce modelu, nikoli automaticky prokázané pokrytí konkrétní populace.

## Pořadí kontrol je rozhodující

1. Serving sestaví dostupné kauzální příznaky, nebo vrátí nedostupnost s důvodem.
2. Použije novou metodu, pokud ji prediktor má a je volatelná. Starý prediktor s trojicí zůstává použitelný, jeho 90% meze budou None.
3. Prověří konečnost bodu a 80% mezí, odmítne překřížení a rozšíří 80% interval právě tolik, aby obsahoval nezměněný bod.
4. Podle šířky tohoto výsledného **80% intervalu** rozhodne o abstenci. Výchozí limit zůstává 5 mmol/l; rovnost limitu je přijata.
5. Až u přijatého jádra zkontroluje doplňkovou dvojici: musí být konečná a platí `low90 ≤ low80` a `high80 ≤ high90`.

Neplatné běžné 90% hodnoty se zahodí společně; bod a přijaté 80% meze zůstanou. Devadesátka se dodatečně nerozšiřuje. Pokud se 80% interval v kroku 3 rozšířil o bod, který byl mimo původní pásmo, musí 90% meze obsahovat právě tento rozšířený interval. Samotná větší šířka 90% intervalu nepoužívá limit kroku 4.

Převod _valid_interval_90 zachytává TypeError a ValueError, nikoli všechny výjimky. U extrémně velkého int syntetická kontrola doložila OverflowError; zdrojový komentář „nikdy nevyhodí“ tedy není obecnou smlouvou. Výjimky prediktoru a chybná délka pětice také propagují ze serving služby do její vnější chybové hranice. Nejde o zjištěné selhání skutečného modelového balíku.

## Od odpovědi k databázi

```mermaid
flowchart LR
    A[Profil a modely] --> B[Bod, 80 % a dostupných 90 %]
    B --> C[Serving: kontrola jádra a vnoření]
    C --> D[PredictionResponse]
    D --> E[Shadow normalizace]
    E --> F[ModelInferResult]
    F --> G[Řádek pro každý spouštěcí zdroj]
    G --> H[Tabulka po migraci 0103]
    H --> I[Řádkový CSV export]
    I --> J[Hodnoticí program M4]
```

PredictionResponse používá názvy interval_90_low_mmol/high_mmol. ModelInferResult a databáze používají interval_90_low/high. Shadow normalizátor umí obě konvence po jednotlivých stranách. Nejdřív ověří stav, konečný bod a 80% interval včetně zahrnutí bodu; devadesátku přebírá pouze pro ok. Jeho pomocník má širší zachycení Exception, takže chybná doplňková property či převod skončí None/None. Nedostupný výsledek nemá žádné z pěti čísel.

Nová pole ModelInferResult jsou přidaná na konec s defaultem None. Starý způsob konstrukce původních osmi položek tak zůstává platný. run_shadow_cycle obě hodnoty přidá do připraveného řádku vedle dosavadních tří. Zbytek sběru, sdílení jednoho výpočtu pro stejný čas a pozdější doplnění skutečnosti se podle úplného rozdílu této změny nemění. Starší obecný pomocný ShadowRecord nová pole vůbec nepřenáší; nelze předpokládat, že je obsahuje každá serializace predikce.

## Co mění migrace

Migrace 0103 navazuje na 0102 a přidává do model_a_shadow_predictions interval_90_low a interval_90_high. Obě pole mají typ Float, dovolují null a nemají default. Nepřidává index ani neprovádí backfill. Tabulka může nadále obsahovat starší řádky s prázdnou dvojicí. Samotné ORM nevynucuje matematické vnoření; tuto vlastnost zajišťuje popsaná cesta zápisu.

Upgrade před každým přidáním kontroluje existenci sloupce. Při existující tabulce opakování nic dalšího nepřidá. Neexistující tabulka ale není automaticky vytvořena: kontrola vrátí False a pokus o add_column selže. Downgrade odebírá existující sloupce v opačném pořadí a ztratil by jejich obsah. Dokumentace tento návrat nespouští a nepovažuje jej za bezztrátovou obnovu.

Aktuální SQL export oba sloupce přímo vybírá, proto vyžaduje odpovídající schéma 0103; proti předchozímu schématu chybějící sloupec způsobí chybu. Nový backendový zápis také předává obě pole. Přítomnost souboru migrace v repozitáři neprokazuje provedení migrace na serveru.

## Význam null a syntetické příklady

Null znamená, že pro daný uložený řádek není tato dvojice k dispozici. Příčinou může být vznik před migrací, model bez potřebného profilu, chybějící meze nebo odmítnuté vnoření. Samotná databázová hodnota null tyto příčiny zpětně nerozliší. Neznamená nulovou glykémii ani nulovou šířku.

| Vstup v mmol/l | Výsledek |
|---|---|
| Bod 6; 80 % [5,7]; 90 % [4,8] | Obě dvojice jsou přijaty. |
| Bod 6; 80 % [5,7]; 90 % [5.1,8] | Bod a 80 % zůstávají, 90 % je None/None. |
| Bod 9; původní 80 % [5,8]; 90 % [4,8.5] | 80 % se rozšíří na [5,9], pak 90 % neobsahuje celý výsledek a zahodí se. |
| Bod 6; 80 % [4,8]; 90 % [-10,20] | Strukturální kontroly přijmou výsledek; služba nemá fyziologický clamp a šířkový limit se vztahuje jen na 80 %. Tato umělá čísla nejsou doporučením použití. |
| 12 párů; u dvou 90 % chybí, z deseti známých osm obsahuje skutečnost | M4 počítá pokrytí 8/10 = 80 %, nikoli 8/12. |

Příklady byly skutečně ověřeny na syntetických vstupech. U původních prediktorových těl se porovnala stará a nová trojice pro konstantní modely a různé vstupní příznaky. Nejde o nezávislé měření klinické výkonnosti ani o spuštění skutečných vah.

## Stav důkazů

Vlastních 72 kontrol zahrnuje původní kalibrační/serving/shadow funkce, vytvoření řádku s explicitními náhradami databázových operací, skutečnou SQLAlchemy deklaraci ve vlastní prázdné metadata instanci, řízení migrace s náhradním inspectorem a operacemi a načtení výhradně syntetického CSV původním M4 programem. Exportní SQL bylo pouze přečteno. Žádná skutečná databáze, migrace, síť, pacientský CSV, trénované váhy ani deployment nebyly použity.

Nový audit jiného zpracovatele uvádí také experiment se skutečným modelovým balíkem a výsledky svých testovacích sad. Tyto údaje jsou vedené jako převzatá evidence a nepřičítají se k vlastním 72 kontrolám. Poslední doložený M4 report zůstává COLLECTING / NOT_EVALUATED / serving_approved=false. Aktuální hodnoticí program navíc sám nedává závěrečný PASS/FAIL; doplnění sloupců nemění starý výsledek ani automaticky neschvaluje model.

[Výklad regresní sady](../vyvoj/model-a-interval-90-testy.md) propojuje dvanáct testových funkcí s jejich vstupy a omezeními. Odděluje přenos přes společnou kalibrační funkci od nezávislého matematického očekávání a připravený shadow řádek od databázového commitu.
