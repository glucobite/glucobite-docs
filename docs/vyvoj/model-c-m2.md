# Model C M2: uzamčená testovací skupina a ochrana historického protokolu

[Vývoj](README.md) · [M1-v2](model-c-m1-v2.md) · [Verze cíle](../medicina/model-c-kontrakt.md#verze-labelu-a-chráněná-historická-hodnocení) · [Úplná reference M2](../reference/backend/model-c-m2.md)

**Současný hlavní běh M2 se při dnešní verzi labelu zastaví před čtením výzkumných vstupů.** Historický zmrazený protokol patří starší definici cíle. Ochrana `require_historical_label_lineage` brání tomu, aby nové vyhodnocení potichu převzalo autoritu starého potvrzovacího testu. To platí i pro režim `--preflight-only`. Nejde o pokyn upravit verzi nebo odstranit pojistku; nový protokol vyžaduje vlastní předem přezkoumaný původ.

Tato kapitola popisuje aktuální ochranu a celé zachované provedení skriptu `model_c_m2_sealed_holdout.py`, potřebné pro porozumění jeho souborům, pomocným funkcím a existujícím důkazům. Popis vnitřního postupu neznamená, že je dnes povolen nový běh. Platnost kódu určuje [snímek](../zmeny/vydani.md); časová historie patří do pracovní evidence.

## Účel fáze

M1-v2 vybírá a prověřuje postup na vývojových osobách. M2 je konstrukčně určená pro jednorázové potvrzení na dosud uzamčených osobách ze stejných čtyř studií DCLP3, DCLP5, Flair a Loop. Nevybírá podle testovacího výsledku příznaky, model, kalibraci ani rozhodovací hranici. Výstupem je souvislá pravděpodobnost, nikoli nově optimalizovaný práh pro klinický alarm.

Každá studie má vlastní model a výsledky. Primární je logistická regrese s 51 příznaky; LightGBM je doplňkové srovnání. Ani kladný M2 výsledek neaktivuje produkční model. Kód označuje výstup jako offline důkaz, `clinical_evidence=false` a `serving_approved=false`; nezapisuje balík vah do registru.

## Pořadí ochranných kontrol

Hlavní funkce nejprve vyžaduje právě jeden ze dvou režimů: předběžnou kontrolu nebo výslovně označené první a jediné otevření. Volba obou i absence obou vyvolají chybu. Potom odmítne jakýkoli existující soubor ze šesti výstupních cest a existující adresář predikčních dat, i kdyby byl prázdný. Následuje kontrola historické verze labelu. V dnešním stavu se postup zastaví zde.

Další zachované kontroly, které jsou za touto závorou, ověřují:

1. Celý obsahový otisk zmrazené specifikace M2, katalog 51 příznaků, C logistiky, výslovně vyjmenované parametry LightGBM, počet a seed bootstrapu, počet nutných studií a příznak předchozího zmrazení.
2. Přesné otisky sedmi původních vstupů: M0 splitu a reportu, M1-v2 specifikace, reportu, splitu a manifestu a zdrojové tabulky MetaboNet.
3. Označení dosud neotevřených výsledků v M0 splitu, M1-v2 reportu a M1-v2 manifestu.
4. Výslovný stav `GO_MODEL_C_M2` ve vstupním reportu M1-v2.
5. Oddělení vývojových a uzamčených osob každé studie.

Tyto pevné otisky vážou skript na konkrétní původní protokol. Není to obecný příkaz, kterému lze bez nového posouzení předat libovolnou novější tabulku. Samostatné ověření souboru specifikace může stále projít, přestože hlavní funkce následný běh nedovolí: kontrola historického labelu je záměrně v `main`, nikoli v pomocníku pro hash specifikace.

Verifier nekontroluje proti runtime všechny možné konstanty. Například sdílené kalibrační meze nebo zlomek finální kalibrace nejsou samostatně porovnány, i když jsou ve zmrazeném JSON uvedeny. Předotevírací manifest má navíc otisky implementace, ale jejich zapsání samo není důkazem totožnosti každé konstanty se specifikací. Současná ochrana labelu tím není oslabena: hlavní běh je zastaven ještě dříve.

## Finální učení pouze na vývojových osobách

Zachovaná příprava načítá M1-v2 vývojovou matici a odmítá uzamčené osoby v jejích příkladech. `_fit_final_models` navíc vyžaduje, aby množina `summary_subjects` přesně odpovídala zmrazeným vývojovým ID. To je přísnější kontrola než samotný zásah [cache v M1-v2](model-c-m1-v2.md#soubory-a-hranice-ověření).

Finální kalibrační osoby se řadí podle SHA kombinace protokolu, studie a ID, bez použití výsledků. Počet je menší z hodnot `max(2, ceil(0,20 × N))` a `max(1, N−2)`. Pro běžných 20 osob jde o 4 osoby pro kalibraci a 16 pro fit. Pro velmi malé vstupy tato přesná funkce nemusí zachovat deklarované minimum dvou kalibračních osob; další kontrola pak odmítne neplatnou nebo nehodnotitelnou roli. Funkce sama také neodstraní duplicitní ID ze seznamu.

Fit a kalibrace musejí být neprázdné, oddělené a obsahovat obě třídy. Předzpracování, logistika, LightGBM, rizika pravidla a base-rate vzniknou z určených vývojových rolí. Testovací skupina se v této funkci nepoužívá. Výsledný split ukládá seznamy rolí, jejich otisky, počty příkladů a pozitivních labelů a logický otisk naučeného stavu.

Logický otisk zahrnuje mediány imputace, parametry standardizace, koeficienty/intercept a třídy logistiky, obě Plattovy kalibrace, textový stav stromů, rizika pravidla a base-rate. Jde o identitu použitého naučeného stavu, nikoli o export provozuschopného produkčního balíku.

## Předotevírací manifest a nevratná hranice

Po přípravě všech čtyř studií se sestaví manifest obsahující původní vstupní otisky, otisky implementace, vývojových matic, naučených modelů a seznamů všech rolí. Obsahuje také zamýšlené podmínky hodnocení a údaj, že dosud nebyly otevřeny výsledky.

Zachovaná větev předběžné kontroly by po úspěšné přípravě pouze vypsala `PREOPEN_PASS` a otisk kandidáta manifestu; tento manifest neukládá. Příprava vývojové cache však může zapisovat, takže tento režim obecně neznamená čistě čtecí operaci. V současném kódu jej před přípravou zastaví již uvedená kontrola labelu.

Větev otevření nejprve atomicky uloží předotevírací manifest. Poté vytvoří deník otevření pomocí `O_EXCL`: existující cílový soubor odmítne, nový zapíše, provede `fsync` a porovná znovu načtené bajty. Deník před skenováním obsahuje `OPEN_IN_PROGRESS` a jeden pokus. Teprve poté vznikne nový adresář predikčních dat a začne čtení uzamčených skupin.

Pojistka existujících výstupů a výhradního vytvoření deníku chrání zvolené místní cesty. Nejde o centrální registr všech otevření dat na jiném počítači nebo s jinými názvy. Neúplný deník či předotevírací manifest po chybě se proto nepovažuje za běžnou cache k automatickému smazání. Skript nemá větev, která by po částečném otevření bez dalšího obnovila skenování a vydávala jej za první pokus.

## Predikční data po jediném čtení

Každá studie se v zachované hlavní smyčce skenuje právě jednou. Kontroluje se nepřítomnost fit i kalibračních osob mezi testovacími příklady. Pomocník vyžaduje přesnou shodu načteného souhrnného seznamu s uzamčenými ID a to, aby všechny příkladové osoby patřily do tohoto seznamu. Predikce musejí být konečné.

Vzniklý soubor obsahuje label, osobu, čas, následnou péči, čtyři vektory pravděpodobností a souhrnné počty. Neobsahuje vstupní matici 51 příznaků ani naučené modely. Pravděpodobnosti jsou `float64`, následné jednotky `float32`, ID `U64`, label a příznak dávky `uint8`, časy a počty `int64`. Klíč zahrnuje protokol, specifikaci, studii, zdrojový otisk, uspořádaný seznam uzamčených ID, modelový otisk a verzi labelu.

Tyto soubory nejsou anonymní veřejné artefakty: obsahují výzkumná ID a výsledky. V dokumentačním ověření byly vytvářeny pouze nové vymyšlené objekty. Skutečné uložené predikční soubory se kvůli této dokumentaci neotevíraly.

Ověření opakovatelnosti provede dvakrát analýzu stejných polí v paměti a porovná kanonické JSON bajty výsledků. Nejde o dva nezávislé tréninky nebo dvojí čtení skutečných testovacích dat. Pole v paměti nejsou technicky označena jako nezapisovatelná; hlavní postup s nimi zachází beze změn a výsledné otisky to evidují.

## Rozhodovací podmínky

Pokud chybějí příklady nebo jedna z tříd, studie dostane `NOT_EVALUABLE_ONE_CLASS` a všech šest kontrol je neúspěšných. U hodnotitelné studie musí současně projít:

- přítomnost obou tříd;
- ostře kladná dolní mez 95% rozdílu osobního makro AUPRC logistiky proti base-rate;
- totéž proti klinickému pravidlu;
- absolutní bias nejvýše 1 procentní bod;
- ECE nejvýše 1,5 procentního bodu;
- Brierovo skóre logistiky nejvýše base-rate.

Chybějící celé srovnání vede k neúspěšné podmínce. Existující srovnání s nečíselnou nebo chybějící položkou `ci95_low` však může vyvolat chybu. Sekundární LightGBM se porovnává, ale nevstupuje do přijetí. Vyřazení oken s následnými nejméně 2 U přepočítá metriky stávajících predikcí jako citlivostní rozbor; bránu nemění.

Celkový GO do M3 vyžaduje dvě úspěšné studie ze čtyř. Tabulka obvykle odlišuje načtené a hodnotitelné osoby. Ve větvi jediné třídy ale položka `holdout_subject_count` počítá osoby z příkladů, zatímco hodnotitelná větev počítá osoby ze souhrnu scanneru. Při osobách bez okna proto stejný název sloupce není mezi těmito dvěma větvemi přímo srovnatelný.

## Dokončení a ověření

Po shodném dvojím vyhodnocení hlavní postup sestaví JSON a Markdown výsledků, split a manifest. Každý soubor se zapíše samostatně atomicky. Nakonec se deník přepíše na `OPENED_ONCE_COMPLETE` s otisky výsledků a verdiktem. Celá sada není jedna transakce: chyba mezi zápisy může zanechat částečné výstupy. Proces vrací 0 i při řádně dokončeném NO-GO.

Datum ve skriptu je konstanta. Tvrzení rendereru o jediném otevření a shodném dvojím vyhodnocení odpovídají zamýšlenému hlavnímu postupu, ale samostatné vykreslení libovolného slovníku je nedokazuje. Při posuzování uloženého výsledku se čte také manifest, deník a konkrétní verze implementace.

Dokumentační ověření prošlo 58 kontrolami. Současná hlavní funkce byla spuštěna jen po skutečné odmítnutí historické verze, bez otevření vstupů. Samostatně proběhl původní finální fit s instalovanými knihovnami na vymyšlených osobách, příprava a dvojí vyhodnocení syntetických predikcí, kontrola deníku a obě větve rendereru. Historický label nebyl přepínán a skutečný potvrzovací běh nebyl opakován.

Návazný [historický protokol M3](model-c-m3.md) používá předem uložené predikce M2 pro kalibraci a vrstvy následné péče. Vlastní hlavní běh M3 má rovněž ochranu proti jiné verzi labelu.
