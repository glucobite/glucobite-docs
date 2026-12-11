# Výběr hlavního návrhu k jídlu a stav bez čísla

[Medicínská příručka](README.md) · [Všechny složky dávky](davka.md) · [Technický průchod](../technika/bolus-navrh-jidla.md) · [Postup v aplikaci](../uzivatel/jidlo-a-navrh.md)

ID: CALC-DAVKA. Účel: z dostupných historických a sacharidových podkladů zvolit hlavní výsledek nebo konkrétní stav nedostupnosti. Vlastník: dávkovací služby. Implementace: `backend/services/bolus_calculator_service.py:suggest_dose`; na vstupu router suggest, na výstupu mobilní kalkulačka a karta návrhu. Platnost: [snímek V1](../zmeny/vydani.md). Karta popisuje rozhodování programu; klinická vhodnost jeho místních prahů nebyla tímto ověřením schválena.

## Vstupy, jednotky a původ

Historie je seznam nejnovějších způsobilých protokolů stejného jídla a účtu; n je počet po filtrech a omezení na 30. Průměr prvních přiřazených dávek v U se normalizuje na katalogovou porci. Poměr dnešního množství vůči této porci je bezrozměrný. Sacharidy C v g znamenají celou aktuální porci; ICR má jednotku g/U. CGM a cíl jsou v mmol/l, ISF v mmol/l/U, celkový IOB v U a trendová rychlost v mmol/l/min. Nejde o zaměnitelné jednotky.

Původ a filtrování historie popisuje [technický průchod](../technika/bolus-navrh-jidla.md), porce [samostatná karta](porce-a-historie-davky.md), výběr ISF/ICR/TDD [karta parametrů](isf.md). Pro hlavní výpočet je důležité, že jediná úspěšná historická dávka nestačí k předvolbě MIDI, ale za určitých podmínek může dát dostupný vedlejší návrh.

## Výpočty před volbou

```text
historický základ = round(průměr normalizovaných prvních dávek × poměr porce, 1)
sacharidový základ = round(C / ICR, 1)
společné složky = korekční složka − round(celkový IOB, 1) + trendová úprava
MIDI před omezením = round(historický základ + společné složky, 1)
ICR před omezením = round(sacharidový základ + společné složky, 1)
```

Každá dostupná větev potom projde [vlastním seznamem omezení](davka.md). Průměr pro informaci se zaokrouhluje na dvě desetinná místa, dávkové složky a finální návrhy na jedno. Python používá standardní float round; kontrolní nosič při porovnání čísel normalizuje na deset desetinných míst, samotný algoritmus nemění. Rozdělený IOB a nový medián historie jsou informační/nanečisto; aktivní odečet nadále používá celý IOB.

G12 může skončit ještě před ICR: mez odvozená z alespoň tří původních platných dávek je `3 × maximum + 2 U`. Překročení historickým jídelním základem ukončí celý návrh, i když by sacharidy samy umožnily gramovou větev. Nejde o oříznutí na mez a rovnost neblokuje.

## Matice hlavního výsledku

V tabulce „záporná“ znamená potřebu po příslušných omezeních a rozlišení G2. Pokud G2 převádí výsledek na zvláštní nulu na stropu, nepoužije se běžná větev záporného přebytku.

| Podklady a stav | Co skutečně nastane |
|---|---|
| n≥3, MIDI záporná | Okamžitá výzva k sacharidům; ICR se ještě nevypočítá |
| n<3, MIDI záporná, sacharidy zadány | Záporná MIDI se odloží; její informační číslo je 0 a původní potřeba je v zaporna_potreba_u |
| Odložená MIDI, dostupná nezáporná ICR | Hlavní ICR, záporná MIDI zůstává informací |
| Odložená MIDI, ICR chybí | Pozdní výzva k sacharidům z MIDI |
| ICR záporná, MIDI chybí nebo n<3 | Výzva k sacharidům z ICR, i kdyby řídká MIDI byla kladná |
| ICR záporná, MIDI existuje a n≥3 | Vedlejší ICR se změní na 0, hlavní zůstane MIDI |
| Dostupná MIDI, n≥3, bez dřívějšího návratu | Hlavní MIDI |
| n<3 a dostupná ICR | Hlavní ICR, MIDI případně informativní |
| MIDI existuje a ICR chybí | Hlavní MIDI; při absenci sacharidů však řídkou historii již dříve zastavila G7 |
| Ani jedna větev není dostupná | Bez čísla, s důvodem a missing_inputs; pozdní větev může mít uložené ID |

Výzva k sacharidům vrací eat_carbs_instead=true a recommended_carbs_g, ale současný společný serverový helper v této odpovědi **nevrací primary_source, midi_suggestion ani icr_suggestion**. Vnitřní původ je doložen volanou větví a komponentami, nikoli povinným existujícím klíčem odpovědi. Výpočet gramů a noční výběr ISF mají [vlastní kartu](vyzva-k-sacharidum.md).

## Nula, nedostupnost a jistota

- Běžná přesná nula znamená no_more_insulin_needed=true; není výzvou k sacharidům.
- Nula dosažená kvůli G2 má iob_strop.na_strope=true, no_more_insulin_needed=false a bez výzvy k sacharidům.
- Nula ve výzvě je doplněna eat_carbs_instead=true; její důvod je záporná potřeba nebo samostatná hypo větev.
- None znamená neodvoditelný návrh. Pozdní větev jej může uložit jako databázovou 0, proto samotná uložená nula nestačí k rozpoznání klinického významu. Podrobně FIND-D3-603 v [technické kapitole](../technika/bolus-navrh-jidla.md).

Confidence high/medium/low se odvozuje od počtu n (alespoň 5 / alespoň 3 / méně) a snižuje se při stale nebo nejistém IOB. V běžné odpovědi se může vztahovat k dostupnosti historie i při hlavní ICR. Není to procentní odhad rizika nebo pravděpodobnost správného rozhodnutí.

## Nezávisle odvozené syntetické příklady

Společné předpoklady, pokud není uvedeno jinak: cíl i CGM 6 mmol/l, ISF 2 mmol/l/U, ICR 10 g/U, stabilní trend, porce 1, TDD 40 U a skutečný serverový IOB odpovídá uvedenému. Příklady nejsou osobní dávkovací pokyny.

| Příklad | Ruční odvození | Ověřený programový výsledek |
|---|---|---|
| Žádná historie, 50 g, IOB 0 | 50 / 10 = 5 U | Hlavní ICR 5,0; historický breakdown.meal_dose je 0 |
| Dvě podání po 4 U, 50 g | MIDI 4, ICR 5, n<3 | Hlavní ICR 5, MIDI informativní 4 |
| Tři podání po 4 U, 50 g | Stejná čísla, n=3 | Hlavní MIDI 4, ICR vedlejší 5 |
| Dvě podání po 2 U, IOB 5, 80 g | MIDI 2−5=−3, ICR 8−5=3 | Hlavní ICR 3, MIDI 0 s původní zápornou potřebou −3 |
| Tři podání po 2 U, IOB 5, 80 g | MIDI −3 a předvolba n≥3 | Výzva z MIDI; teoretická ICR 3 se v tomto průchodu vůbec nepočítá |
| Tři podání po 4 U, IOB 2, 10 g | MIDI 2, ICR 1−2=−1 | MIDI 2, vedlejší ICR 0, bez výzvy |
| Tatáž čísla, jen dvě podání | ICR má přednost před řídkou historií | Výzva z ICR, programový údaj 6 g |
| Tři podání po 4 U, dnešní poměr 4 | Základ 16 > G12 mez 14 | Celý návrh bez čísla, ICR nevoláno; poměr 3,5 se základem 14 ještě projde |
| Chybí historie i ICR, sacharidy 50 g | Není z čeho odvodit dávku | Odpověď None/none, missing_inputs icr+meal_history, uložená hodnota 0 |

**Jak číst poslední příklad:** Sacharidy jsou zde známým vstupem. `missing_inputs` pojmenovává chybějící `icr` a `meal_history`, nikoli chybějící gramy. Výsledek znamená **nedostupný návrh**; uložená databázová nula jej nemění na vypočtenou nulovou dávku. Další postup vysvětluje [karta doporučení v uživatelském návodu](../uzivatel/jidlo-a-navrh.md). Pokud aplikace nabídne zaznamenání jídla bez návrhu, jde o samostatný záznam jídla, který nezaznamenává skutečné podání inzulinu. Tento příklad neposkytuje množství k převzetí do záznamu dávky.

Další kontroly pokrývají čerstvost, nejisté IOB, fallback clusteru, deduplikaci události, 30 oproti 35 protokolům, TDD a absolutní strop, poškozené závislosti, opakování a commit/refresh. Nezávislé očekávání vychází z uvedené aritmetiky a pořadí bran, nikoli z následného přepsání čísel podle výstupu aplikace.

## Důkazy a meze použitelnosti

Předvolba od tří podání, hranice confidence, historie do 30 položek, G12 a pořadí záporných návratů jsou vlastní pravidla GlucoBite. Obecné publikace o bolusových kalkulátorech samy nedokládají klinickou správnost těchto konkrétních voleb. [Bibliografie](zdroje.md) rozlišuje externí tvrzení a místní heuristiky; tato karta nepřidává tvrzení o klinicky ověřené populaci.

Konečný běh má 98/98 kontrol původního těla služby, pomocníků a SQL/ORM v RAM SQLite. Výběr ISF/ICR/TDD a detekce pozdní odezvy byly explicitní nosiče. Dva dokončené předběžné běhy zachytily chybné fixture/identifikátory testu, jsou zachované a nepočítají se znovu. Telefonní průchod, PostgreSQL souběh a odborné posouzení nebyly provedeny. Historickou návaznost uvádí [technická kapitola](../technika/bolus-navrh-jidla.md).

## Rozlišení uložených a předaných gramů

Při nedostatku historie se dostupnost sacharidové větve posuzuje z `carbs_grams` požadavku. Kladné `catalog_carbs_grams` samy tuto větev nezpřístupní; vybírají vysvětlení, že gramy u předlohy jsou uložené, ale v návrhu chybějí. Nejde o převod porce, doplnění vstupu, nový vzorec ani doporučení změnit léčebný parametr. [Přesné větve a ověření](../technika/bolus-navrh-jidla.md#chybejici-sacharidy-a-vysvetleni).
