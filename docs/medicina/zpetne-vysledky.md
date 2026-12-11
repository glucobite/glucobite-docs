# Zpětné výsledky upozornění a dávky

[Medicínská příručka](README.md) · [Alarmy](alarmy.md) · [Dávka](davka.md) · [Provoz a uložení](../technika/zpetne-vysledky.md) · [Reference](../reference/backend/zpetne-vysledky.md)

Tyto výpočty se vracejí k již uložené události. U upozornění zjišťují, zda další senzorová data splnila jeho číselné pravidlo. U navázané dávky shrnují čtyřhodinový průběh glykémie. Výsledky samy nemění dávku, nevyvolávají nové pacientské upozornění a nedokazují jeho skutečné doručení.

Vlastník: serverová analytika. Produktový stav: aktivní úlohy registrované při startu serveru. Dokumentace vychází z [evidence snímku](../zmeny/vydani.md); dvě původní implementace byly ověřeny 130 izolovanými kontrolami včetně skutečných SQL dotazů nad syntetickou databází v paměti. Ověření je softwarové a matematické. Klinická validace těchto konkrétních klasifikátorů, oken a způsobu interpretace není doložena.

## CALC-NOTIFICATION-OUTCOME — naplnění číselného pravidla upozornění

### Vstupní událost a čas

Úloha `notification_outcome_monitor` vybírá vlastní řádky `notification_log`, jejichž outcome je NULL a čas `fired_at` leží od nyní minus 14 dní do nyní minus 90 minut, obě hranice včetně. Věk je tedy odvozen od zaznamenaného času vyvolání. Není měřen od doloženého přečtení uživatelem.

Hodnotí okno **[fired_at, fired_at + 60 minut]**, obě hranice včetně. CGM musí patřit témuž účtu, mít `is_deleted=False`, `is_calibration=False`, zdroj jiný než přesný řetězec manual a čas nejvýše nyní. Dotaz nefiltruje quality_flag, nepoužívá fyziologický rozsah a nemá whitelist podporovaných senzorů. Neznámý neprázdný zdroj zůstane samostatným zdrojem; testový mock označený invalid mohl dodat hit. Toto není záruka důvěryhodnosti libovolného uloženého řádku.

Sloupce vstupu obsahují typ upozornění, glykémii při něm `cgm_value`, případnou predikci `predicted_value`, případný práh `threshold` a JSON `extra`. Glykémie, predikce, práh i tolerance jsou v mmol/l. Časové údaje porovnává implementace jako vzájemně kompatibilní datetime se zónou. Neobsahuje obecnou opravu neplatného typu, nečíselné či nefinite hodnoty.

### Výběr jednoho zdroje

1. Zdroj manual a prázdné označení se vynechají. Známé aliasy převede registr zdrojů; například libre_api patří k libre_linkup. Při selhání mapování se použije původní text zdroje.
2. Čtení se seskupí podle výsledného ID a uvnitř se seřadí časově. Neprobíhá zde deduplikace stejného času, interpolace ani časové vážení.
3. Je-li nastaven preferovaný zdroj a má v okně alespoň jeden bod, vybere se. I jediný bod může mít přednost před hustou řadou druhého senzoru. Nejde o stejný patnáctiminutový přechod na záložní senzor jako při výběru aktuální hodnoty.
4. Jinak vyhraje nejvyšší počet čtení; při shodě lexikograficky nejnižší ID. Nevybírá se nejnižší glykémie ani nejnovější zdroj.

Preference se načítá jednou za účet z profilu přes společný parser. Chyba dotazu či parseru znamená chybějící preferenci. Samotný parser a skutečný registr aliasů mají vlastní [výklad CGM](cgm-a-cas.md); zde byly jejich odpovědi v běhovém ověření explicitně nahrazeny, zatímco seskupení a rozhodování monitoru běžely původním kódem.

### Pokrytí a rozpor

Pro klasifikační zdroj se seřadí časy uvnitř okna a přidají obě hrany. Největší rozdíl sousedních časů v minutách se **zaokrouhlí na jedno desetinné místo**. Pokrytí je přijatelné, pokud existuje alespoň jeden bod a tento zaokrouhlený rozdíl je nejvýše 15 minut. Prázdné hodinové okno má mezeru 60 minut. Hodnota 15,04 min se tedy změní na 15,0 a projde; nejde o přesné porovnání nezaokrouhlených sekund s 900 s.

Rozpor se hledá mezi všemi dvojicemi zdrojů, také těmi, které nebyly vybrány ke klasifikaci. Pro každý bod prvního zdroje se najde nejbližší bod druhého vzdálený nejvýše 5 minut. Rozdíl glykémií **větší než 1,0 mmol/l** stačí k označení celého okna za rozporné. Přesně 1,0 není rozpor a přesně 5 minut do porovnání patří. Při stejné časové vzdálenosti rozhodne menší hodnota glykémie v porovnávané dvojici; neprověřují se automaticky všechny stejně blízké body. Nejde o výpočet přesnosti senzoru ani stejnou mez jako uživatelská hláška neshody.

### Základní klasifikace a pořadí větví

Klasifikátor pracuje s minimem `lo` a maximem `hi` nezaokrouhlených hodnot vybraného zdroje. Typ a `extra.alert_level` porovnává jako malá písmena pomocí podřetězců, nikoli uzavřeného enumu.

| Pořadí | Rozpoznaný vstup | Podmínka hit; jinak miss |
|---:|---|---|
| 1 | Typ obsahuje post_meal nebo postmeal a typ či extra určují high/hyper | `hi > threshold`; při chybějícím threshold se použije 10,0. High má v tomto post-meal bloku přednost před low. |
| 2 | Tentýž post-meal blok s low/hypo | `lo < threshold`; při chybějícím threshold se použije 3,9. |
| 3 | Typ obsahuje hypo/low **nebo** existuje predikce pod 4,0 | `lo < 3,9`, bez použití předaného threshold. |
| 4 | Typ obsahuje high/hyper | `hi > threshold`, výchozí 10,0. |
| 5 | Jiný typ, oba vstupy existují a predikce je menší než cgm_value | `lo <= predicted_value + 0,5`. |
| 6 | Jiný typ a predikce je větší než cgm_value | `hi >= predicted_value - 0,5`. |
| 7 | Obě vstupní hodnoty jsou přesně stejné | `abs(hi - lo) <= 0,5`. Nejde o vzdálenost řady od předpovězené hodnoty. |
| 8 | Nelze použít předchozí větev | na, tedy nezařaditelné. |

Pořadí je součást pravidla. Obyčejný typ high s predikcí 3,5 vstoupí do hypo větve. Post_meal_high s toutéž predikcí nejprve vstoupí do post-meal high větve. Přesné rovnosti 3,9 a 10,0 nepotvrzují přísné překročení, zatímco rovnost na toleranční hraně obecné predikce potvrzení umožní.

### Konečný výsledek

Základní klasifikace se ještě upraví v tomto pořadí:

1. Rozpor zdrojů ukončí vyhodnocení jako `na`, důvod rozpor, i kdyby klasifikační zdroj sám dal hit.
2. Pokud je v okně nesmazaný vlastní rescue záznam, směr upozornění je poklesový a základní výsledek není hit, výsledek je `na`, důvod zasah. Typ obsahující fall nebo low/hypo, obdobná úroveň v extra či klesající predikce může určit poklesový směr. Zásah s naměřeným hit jej nezruší.
3. Naměřený hit platí také z řídké řady. Výjimkou je obecná stabilní predikce, která pro hit vyžaduje pokrytí: jediný bod má nulový rozptyl a sám stabilitu okna nedokládá.
4. Miss se zapíše jen při přijatelném pokrytí.
5. Nezařaditelná základní klasifikace se ukončí jako `na` s důvodem nezarazeno.
6. Zbývající nedostatek dat zůstane NULL pro další pokus. Když upozornění dosáhne **13 dní** věku, ukončí se jako `na`, důvod malo_dat. Na přesné hranici 13 dní již tato větev platí.

Rescue dotaz při chybě vrátí prázdný seznam. Taková chyba tedy může zabránit rozpoznání zásahu; výsledný miss není zárukou, že uživatel nezaznamenal záchranný příjem. Ani přítomný rescue neprokazuje kauzálně, že právě on změnil glykémii. Uzavřené na se již automaticky nepřehodnocuje po pozdějším dosynchronizování. Pokud úloha několik dní neběžela a záznam překročil 14 dní, může zůstat NULL bez tohoto uzavření.

### Čas potvrzení a výstupní data

Pro hit se základní klasifikace spouští nad rostoucími prefixy řady. První prefix s hit určí index potvrzujícího bodu. `lead_min` je rozdíl jeho času a fired_at v minutách, zaokrouhlený na jedno desetinné místo. Jde o čas od uloženého vyvolání k prvnímu bodu splňujícímu pravidlo; není to nezávisle ověřený klinický předstih ani latence zobrazení telefonu. U stabilní predikce může vyjít první bod, přestože přijetí výsledku vyžadovalo pokrytí celého okna.

Do sloupce outcome se ukládá hit/miss/na a do evaluated_at čas právě provedeného průchodu. Doplňkové `extra.outcome_eval`, pokud je jeho evidence povolena, obsahuje:

| Pole | Význam |
|---|---|
| vysledek | hit/miss/unknown; sloupcové na se zde mapuje na unknown. |
| lead_min, zdroj | Čas potvrzení a původní označení potvrzujícího čtení; pro ne-hit null. |
| pocet_cteni, okno_min | Počet bodů klasifikačního zdroje a délka okna 60 minut. |
| kontrakt | Pravidla aktuálně vytvořeného záznamu: notif-outcome-v2-2026-09-25. |
| pokryti_ok, max_mezera_min | Výsledek brány pokrytí a zaokrouhlená největší mezera. |
| zdroj_klasifikace, pocet_zdroju, zdroje | Normalizované ID vybraného zdroje; počet zdrojů; pro každý min/max zaokrouhlené na dvě místa a počet bodů. |
| rozpor, zasah, duvod | Rozpor, přítomnost rescue v okně a konkrétní důvod neurčeného výsledku. |
| vysledek_zdroje | Základní výsledek vybraného zdroje před zohledněním rozporu, zásahu a pokrytí; může být null. |

Již existující výsledky se nepřepisují, takže v databázi mohou zůstávat dřívější verze kontraktu. Analýza kvality musí jejich pravidla rozlišit. Hodnota hit je shoda s implementovaným pravidlem, nikoli automatický doklad klinicky vhodného alarmu; miss není bez dalších údajů jistota zbytečného upozornění. Může se změnit chování člověka i další léčebné okolnosti.

## CALC-BOLUS-OUTCOME — čtyři hodiny od navázané dávky

### Který návrh a která dávka

`bolus_outcome_monitor` vyžaduje vlastní návrh s `suggested_dose > 0` a outcome NULL, spojený přes `bolus_suggestion_id` s vlastní nesmazanou dávkou, jejíž is_prime je přesně False. NULL u prostřiku se nepřijímá. Samotný návrh bez dávkového řádku se nehodnotí. Dotaz nemá další filtr na kladné skutečné množství nebo rapid typ; syntetická navázaná nulová bazální dávka prošla. Existence vazby tedy není samostatným důkazem skutečné aplikace inzulinu.

Rozhodný je čas dávky, nikoli created_at návrhu. Dávka musí být nejméně 4 hodiny a nejvýše 14 dní stará, obě hranice včetně. Z více navázaných dávek se bere nejstarší **způsobilá v tomto výběru**. Starší dávka mimo 14denní okno se nepovažuje za kotvu. Jakmile je ID návrhu označeno jako viděné, další dávka téhož návrhu se v tomto průchodu nezkouší ani tehdy, když první okno nemělo dost dat.

### Výběr CGM a brány

Okno je [čas vybrané dávky, +4 hodiny], obě hrany včetně. Dotaz vybírá vlastní CGM, vyřazuje manual, kalibrace a smazané řádky. Nevybírá však jeden prioritní zdroj: **všechny zbývající zdroje sloučí do jedné časově seřazené posloupnosti**. Nepřidává konflikt senzorů, deduplikaci stejného času, filtr quality_flag ani časové váhy. Shodný čas nemá sekundární pořadí; poslední bod tedy nemusí být při shodě času jednoznačný.

Potřebuje alespoň šest bodů a největší zaokrouhlenou mezeru nejvýše 15 minut, včetně obou hran čtyřhodinového okna. Definice mezery je shodná s předchozí kartou. Šest bodů soustředěných na začátku nestačí. Dva senzory střídající se po 15 minutách mohou společně vytvořit přijatelné pokrytí, i když každý má vlastní mezery 30 minut. Jde o doložený rozdíl proti hodnocení upozornění, nikoli automatickou odbornou rovnocennost postupů.

Nedostatek dat ponechá outcome NULL. Další tick jej může doplnit, dokud existuje způsobilá dávka; po překročení okna nemá tato úloha samostatné ukončení na stav nevíme. Na konci jednoho uživatele se všechny vytvořené výsledky potvrdí jedním commitem.

### Výpočet a pořadí zaokrouhlení

Pro neprázdnou chronologickou posloupnost `v[0]…v[n−1]`:

```text
min_cgm = round(min(v), 2)
hypo = min_cgm < 3.9
end_cgm = round(v[n−1], 2)
start = suggestion.current_cgm, pokud není null; jinak v[0]
tir_pct = round(100 × count(3.9 <= v <= 10.0) / n, 1)
delta = round(end_cgm − start, 2)
n_readings = n
```

Minimální, koncová a rozdílová glykémie jsou v mmol/l, tir_pct je procento **počtu bodů**, nikoli časově vážený podíl čtyř hodin. Všechny body mají stejnou váhu; hustší zdroj tím může výsledek více ovlivnit. Hypo se určuje z již zaokrouhleného minima, zatímco body v tir_pct se třídí před zaokrouhlením. Delta používá již zaokrouhlený poslední bod. Tyto rozdíly jsou součástí dnešní implementace.

| Syntetický vstup | Výsledek a význam |
|---|---|
| 3,9; 10; 10,1; 3,8; 8; 9, počáteční reference 7 | Čtyři ze šesti bodů v rozmezí, tir_pct 66,7; min 3,8; hypo True; konec 9; delta +2. Jedná se o izolovaný výpočet, nikoli důkaz časového pokrytí. |
| 3,899; 6, reference chybí | min_cgm 3,90 a hypo False, ale první nezaokrouhlený bod není v TIR; tir_pct 50,0. Dva body by přes monitor neprošly branou počtu a pokrytí. |
| Poslední bod 6,004 a reference 6,006 | Konec se nejprve změní na 6,00, následná delta −0,01. Výsledek nemusí odpovídat zaokrouhlení syrového rozdílu. |
| Sedmnáct hodnot 6 každých 15 min od dávky do +4 h, reference 7 | Skutečný průchod paměťovým SQL: tir_pct 100,0, min/konec 6, hypo False, delta −1 a n_readings 17. |

Uložené current_cgm pochází z návrhu, nikoli z nového vyhledání glykémie přesně při dávce. Zpoždění mezi návrhem a dávkou může změnit význam delta. Výsledek neodděluje vliv jídla, aktivity, dalších dávek, rescue nebo senzorových odchylek. Není kauzálním odhadem účinnosti navržené dávky ani novým odhadem ICR/ISF. Samotný zápis outcome nedokládá zařazení do tréninku modelu.

## Důkazy, použitelnost a omezení

Obě karty popisují vlastní heuristiky implementace. Z kódu lze doložit přesné prahy, časová okna, pořadí větví a původ dat; nelze jím doložit validovanou populaci, klinickou spolehlivost nebo účinek na léčebné výsledky. Odborné zdroje k obecným CGM metrikám jsou v [bibliografii](zdroje.md); nenahrazují validaci těchto konkrétních monitorů.

Sada ověřila klasifikační rovnosti a precedenci, mezery včetně okrajů, prioritu a rozpor senzorů, zásah rescue, časové meze, SQL vlastnictví, opakování, zaokrouhlení, souhlasy, selhání commitu a plánování. Minimální SQLite schéma s explicitním UTC adaptérem nenahrazuje produkční migrace a PostgreSQL. Skutečný telefon, pacientské údaje ani trénování modelů nebyly použity. Transakční a provozní omezení rozebírá [navazující kapitola](../technika/zpetne-vysledky.md).
