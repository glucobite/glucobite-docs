# Jak se kreslí vývoj HbA1c a váhy

[Medicínská a matematická příručka](README.md) · [Návod](../uzivatel/profil-a-mereni.md#hba1c--váha--vývoj) · [Úplná mobilní reference](../reference/mobile/trendy-hba1c-vahy.md)

Karta CALC-HEALTH-TREND-CHART. Vlastník: mobilní zdravotní záznamy. Stav k 9. říjnu 2026: úplná četba stránky a vymezené izolované ověření. Jde o popis grafu uložených bodů, nikoli klinicky validovaný model vývoje.

## Výběr vstupů

Dva místní dotazy vybírají nejvýše 500 nesmazaných bodů na typ v období od půlnoci stejného dne a měsíce předchozího roku do okamžiku načítání. Původní _load tyto argumenty opravdu posílá; jednotlivé SQL účinky patří samostatně DAO. Vrácenou sadu seřadí vzestupně. HbA1c používá procenta a váha kilogramy. Prázdná sada dostane hlášku, nikoli bod s nulou.

## Časová osa a čísla

Pro každý bod je x = celé uplynulé 24hodinové dny od prvního bodu, nikoli přesný počet desetinných dnů nebo kalendářní den. Bod vzdálený o 23 hodin má x=0; o 25 hodin x=1; o 49 hodin x=2. Dva záznamy mohou stát na stejném X, aniž by se v databázi sloučily. Změna místního času může ovlivnit souvislost mezi uplynulými hodinami a kalendářními dny.

Y je původní číslo. Dolní a horní zobrazená mez vzniknou jako minimum−pad a maximum+pad, kde pad = 15 % rozpětí, omezené zdola 0,5 a shora 1e9. Okraj tedy není referenční ani léčebné pásmo. U jediného HbA1c 6 % budou osové meze 5,5 a 6,5 %. Prázdný seznam nelze tomuto výpočtu předat; obrazovka ho předem oddělí.

Maximální X je poslední x; pokud je nula, použije se 1. Interval značek je maxX/4 omezený na 1 až 1e9. Popisek X přičte zaokrouhlený počet dnů k prvnímu bodu a zobrazí den a měsíc. Y i tooltip používají jedno desetinné místo, tooltip navíc jednotku. Toto zaokrouhlení pouze kreslí číslo a nevytváří nový zápis.

## Čára a interpretace

Nad dvěma body se zapne vyhlazená křivka a ochrana proti přestřelení. Značky jednotlivých bodů se ukazují při nejvýše 24 bodech; při 25 a více se skryjí. Výplň pod čárou je grafický prvek. Mezilehlá čára neznamená nové odběry, vážení, odhad průběžného HbA1c ani prokázanou biologickou trajektorii.

Červená řada označuje HbA1c, šedomodrá váhu. Nejsou to barvy individuálního rizika nebo dosažení léčebného cíle. Nevyvozujte proto z červené čáry samotné zdravotní varování.

## Modelové kontroly a omezení

[36 kontrol](../vyvoj/overeni-dokumentace.md#overeni-trendy-mobil) zahrnuje aritmetiku jednoho bodu, ztrátu subdenního rozlišení, meze Y, křivku od tří bodů, značky při 24/25 a prázdný vstup. Číselná očekávání používají přesné syntetické případy; nezkouší vědeckou aproximaci dat.

Původní načítání a uložení byly vykonány s náhradními DAO, kontextem, účtem a navigací. FlSpot je nosič dvou čísel; celý fl_chart ani vykreslení ve Flutteru se nespouštěly. Ověření tak potvrzuje přípravu dat a podmínky, nikoli výsledný obraz na zařízení. Pro klinickou interpretaci čáry není v této kartě doložen externí validační zdroj ani odborné převzetí.

## Rozdíl proti souhrnu v Kartě pacienta

Zdejší graf čte místní profilovou časovou řadu. [Nový čtecí souhrn HbA1c](../technika/hba1c-souhrn.md) v Kartě pacienta navíc vybírá z laboratorní evidence, a to podle místního dne. Není to změna tohoto grafu, průměrování dvou měření nebo konverze mezi % a mmol/mol. Laboratorní záznam se tím sám neobjeví v profilové řadě.
