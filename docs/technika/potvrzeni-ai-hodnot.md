# Potvrzení výživových hodnot od AI v telefonu

**Výpočtová identita:** `CALC-MOBILE-AI-ORIGIN-CHANGE` — Rozhodnutí zda změna živin/porce potvrzuje původ AI.

[Technická příručka](README.md) · [Katalog pro uživatele](../uzivatel/potraviny-a-katalog.md) · [Pět funkcí modulu](../reference/mobile/puvod-ai-jidla.md) · [Fronta a serverové potvrzení](zmeny-u5-katalog.md) · [Platnost](../zmeny/vydani.md)

Původ ai znamená, že položka katalogu vznikla cestou označenou jako návrh AI. Telefon její štítek odstraní při výslovném potvrzení uložených hodnot nebo při uložení skutečné změny výživy či porce. Nejde o nové vyhodnocení nutriční správnosti ani o výpočet dávky.

## Rozhodnutí o změně původu

JeZdrojAi porovnává přesný text ai. MeniVyzivuJidla pracuje s přítomností jednotlivých polí Drift Value. Vynechané pole není změna; explicitní null mění dosud známé číslo na neznámé. Stejná null se za změnu nepovažuje.

| Pole | Pravidlo pro změnu |
|---|---|
| Sacharidy, kcal, bílkoviny, tuky, vláknina, hmotnost | Přítomné pole; při null nerovnost, jinak absolutní rozdíl > 10⁻⁹ |
| Velikost referenční porce | Přítomné pole a absolutní rozdíl > 10⁻⁹ |
| Jednotka porce | Přítomné pole a odlišný text po trim |
| Název, kategorie, oblíbené | Samy potvrzení výživy nespouštějí |

Jednotka se nepřevádí na malá písmena: g a G se zde liší. Číselná tolerance je implementační porovnání, nikoli odhad nejistoty živin. Helper nevynucuje konečná čísla nebo povolené rozsahy; předpokládá kontrolu vstupu výše. Přímá změna čísla na NaN může z porovnání vrátit false.

## Uložení úpravy

UlozitUpravuJidlaKatalogu přečte původní jídlo. Jen kombinace existující položky, původu ai a změny výživy vytvoří potvrzeniAi=true. Tehdy copyWith přidá source manual do navržených změn. Jiné úpravy se předávají beze změny.

Po místním updateMealById následuje samostatné zařazení do fronty. Metoda nekontroluje počet aktualizovaných řádků. I při chybějícím původním jídle zkusí update a vytvoření běžné operace. Výjimky čtení, zápisu nebo fronty se šíří k volajícímu; žádný vlastní síťový požadavek se zde nespouští.

Fronta má [vlastní transakční callback](zmeny-u5-katalog.md), který zachovává již čekající potvrzení při novější editaci. Tento callback však nezačíná před místním zápisem jídla; nečiní z obou fází jednu transakci.

## Výslovné potvrzení

PotvrditHodnotyAi nejprve vyhledá jídlo podle ID. Pokud chybí nebo už není ai, vrací false a nic nepíše. Jinak aktualizuje pouze source manual a updatedAtLocal, zařadí operaci s potvrzeniAi=true a vrátí true.

Žádné číslo živin se touto cestou nepřepočítává. Potvrzení je zaznamenaný úmysl člověka; metoda nečte etiketu ani neověřuje, jak kontrola proběhla.

Přečtená obsluha FoodDetailPage nabízí tlačítko Potvrdit hodnoty v pruhu původu AI. Při neuložených změnách je tlačítko vypnuté a zobrazí důvod. Dialog vyžaduje volbu Ano, zkontrolováno. Zrušení nebo odpojená stránka před zápisem nic neprovede.

Po true obsluha případně zahájí dostupný SyncService.sync bez čekání na výsledek, zobrazí Hodnoty potvrzeny a znovu načte detail. Hláška proto potvrzuje místní krok, nikoli dokončený serverový přenos. Tento callback nemá vlastní catch kolem potvrditHodnotyAi; chybu pomocníka sám nepřekládá na chybový dialog.

## Dílčí selhání mezi telefonem a frontou

Původní modul v izolovaném nosiči prokázal tento sled:

1. Položka má source ai a uložených 28 g sacharidů.
2. Místní update úspěšně nastaví source manual; sacharidy zůstanou 28 g.
3. Zařazení do fronty vyhodí výjimku.
4. Funkce skončí chybou, ale místní původ zůstává manual a potvrzovací operace nevznikla.
5. Opakované potvrditHodnotyAi nyní vrátí false, protože jídlo už není ai. Samo ztracenou operaci neobnoví. Ani pozdější běžná úprava už z původu manual nový potvrzovací příznak neodvodí.

Tato mez je evidována jako nález. Není to důkaz jejího výskytu na skutečném telefonu. Přímé SQL obnovení stavu nebo úprava aplikace nebyly v dokumentační práci provedeny.

## Ověření

Celý modul má pět karet a 35 izolovaných kontrol původních funkcí. Hodiny při potvrzení jsou nahrazené pevným okamžikem; Value, model, companion, DAO a fronta mají výslovné paměťové nosiče. První běh odhalil chybný generický typ testovacího Value, nikoli chybu aplikace; nosič byl opraven, původní výstup uchován a započten je až úspěšný běh.

Prověřena je přesná značka původu, všech osm výživových změn, přítomnost/null/nula, tolerance, neplatný vstup, pořadí zápisů a dílčí chyby. Skutečný Drift, databáze, synchronizace, UI a celý přechod mezi účty mají samostatný rozsah. Čtení potvrzovací části FoodDetailPage není úplnou referencí této obrazovky.
