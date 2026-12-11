# Medicínská a matematická příručka

[Rozcestník](../README.md) · [Slovník](../zacatek/slovnik.md) · [Bibliografie a meze důkazů](zdroje.md)

Tyto kapitoly vysvětlují, jak aplikace vytváří čísla a stavové závěry. Matematická shoda, technická správnost přenosu a klinická vhodnost jsou samostatné otázky. Popsaná heuristika zůstává heuristikou, i když její implementace projde syntetickou kontrolou.

| Výstup | Karta |
|---|---|
| Rozpad první dávky, nový základ a B+ nanečisto | [Historická dávka](rozpad-historicke-davky.md) |
| Druhý vzestup, historická druhá dávka a ruční deklarace | [Druhá dávka](druha-davka.md) |
| Úspěch, pokrytí a skóre jednoho jídla | [Hodnocení jídla](hodnoceni-jidla.md) |
| Rozdíl dvou souběžných CGM zdrojů | [Porovnání v reportu](porovnani-cgm.md) |
| Nutriční prior a průzkumné varianty B | [Tuky a bílkoviny](model-b-makroziviny.md), [bezpečnostní audit a okna](model-b-explorace.md) |
| Čas dávky a alternativní virtuální pokusy | [Timing](model-b-timing.md), [dávkový simulátor](model-b-simulator.md) |
| Výzkumné příznaky hodinek a spánku | [Volitelný kontext modelu B](model-b-kontext.md) |
| Příznaky, učení a hodnocení rizika hypoglykémie | [Rizikový model C](model-c-riziko.md) |
| Dávka a cílová hypoglykémie v příštích čtyřech hodinách | [Datový kontrakt modelu C](model-c-kontrakt.md) |
| Měřitelnost účinku pozorované dávky u jídla | [Datový kontrakt modelu B](model-b-kontrakt.md) |
| Vzorky, baseline, dělení dat a výzkumné brány | [Výzkum modelu A](model-a-vyzkum.md) |
| Kvantily, kalibrační skóre, ocasy a adaptace | [Kalibrace modelu A](model-a-kalibrace.md) |
| Párová chyba, intervaly a skutečný význam M4 | [Hodnocení modelu A](model-a-hodnoceni.md) |
| Výzkumný odhad CGM za 30 minut, vstupy a interval | [Model A](model-a.md) |
| Citlivost na inzulin, ICR a náhradní pravidla | [ISF, ICR a TDD](isf.md) |
| Aktivní inzulin a jeho časový průběh | [IOB](iob.md) |
| Návrh k jídlu a množství na pero | [Dávka](davka.md) |
| Korekce bez jídla | [Korekce](korekce.md) |
| Upozornění na glykémii a výpadky | [Alarmová pravidla](alarmy.md) |
| Platnost hodnoty, jednotky a čas | [CGM a čas](cgm-a-cas.md) |
| TIR, variabilita, GMI, AGP a souhrny | [Statistiky](statistiky.md) |
| Bodové statistiky telefonu, trend, vyhlazení a barvy | [Zobrazení přehledu](zobrazeni-prehledu.md) |
| Hypo/hyper epizody | [Epizody](epizody.md) |
| Zapsané množství a původ záchranných sacharidů | [Záchranné sacharidy](zachranne-sacharidy.md) |

Úplný registr výpočtů, interpretací reportu a odborných tvrzení se dále zpracovává. Bibliografie rozlišuje skutečně ověřené konkrétní pasáže od pouhé evidence citace. Klinická revize GlucoBite nebyla tímto dokumentačním během provedena. [Platnost podkladů](../zmeny/vydani.md).

[Statistiky katalogu](statistiky-katalogu.md): protokoly, jmenovatel úspěšnosti, průměr MIDI a hranice jeho výkladu.


[Nutriční snímky](vyziva-snimky.md): přepočty porcí, neznámé hodnoty a součty za kalendářní den.


[Laboratorní meze a jednotky](laboratorni-meze.md): přesná výchozí data katalogu, červené označení a změny jednotek.

- [Klasifikace tlaku](klasifikace-tlaku.md) — implementované meze, modelové příklady a rozdíl AHA/ESC/ADA.

- [Grafy HbA1c a váhy](trendy-hba1c-vahy.md) — výběr bodů, denní osa, okraj, barvy a rozdíl čáry proti měření.

- [Mobilní výběr CGM a neshoda senzorů](volba-cgm.md) — přesné hranice, více zdrojů, rozdíly serveru a meze odůvodnění.

- [Klasifikace prostřiku](prostriky.md) — přesné pravidlo, syntetické příklady, vliv na IOB a meze důkazu.

- [Zpětné výsledky upozornění a dávky](zpetne-vysledky.md) — hit/miss/na, pokrytí, zdroje, rescue a bodový čtyřhodinový výsledek.

- [Regenerace a proaktivní signály](proaktivni-signaly.md) — šest karet: recovery, noční body, kroky, týdenní HRV/CV, pokrytí a rizikové hodiny.

- [Kvalita dat hodinek a prstenu](kvalita-dat-wearables.md) — individuální maximum, chybějící dny, jednotky, zálohy a omezení procent.

- [Retrospektivní graf výskytu](graf-vyskytu.md) — současné parametry, měřítka, časové tolerance a meze zobrazení.

- [Bodové rizikové skóre a historický noční vzorec](rizikove-skore-a-nocni-vzorec.md) — přesné váhy, prahy, období a meze interpretace.

- [Tříhodinová odezva jídla a AUC](auc-odezva-jidla.md) — odlišná baseline a pokrytí oproti jídelnímu protokolu.

- [Glykémie kolem aktivity](aktivita-glykemie.md) — časová okna, vlastní pravidlo dvou bodů, noční příznak a součty.

- [Sacharidy rychlého jídla](sacharidy-rychleho-jidla.md) — přepočet porce, zaokrouhlení položek, součet a neznámé hodnoty.

- [Výdrž skladových zásob](vydrz-zasob.md) — kusy, IU, typové průměry, zaokrouhlení, nízký stav a neznámé hodnoty.

- [Převod hodnot a času Libre](prijem-libre.md) — jednotky, meze, DST, pořadí a duplicity.

- [Převod porce a kontrola proti historii](porce-a-historie-davky.md) — reference množství, normalizace a G12.

- [Gramáž ve výzvě k sacharidům](vyzva-k-sacharidum.md) — oddělení nulových stavů, noční přepočet, meze a původ heuristik.

- [Výběr hlavního návrhu k jídlu](vyber-navrhu-jidla.md) — předvolba od tří podání, matice záporných větví a numerické příklady.

- [Prahy a barvy reportu](report-prahy.md) — osobní/standardní TIR, CV, TBR/TAR, heatmapy a přesný vztah k odborným zdrojům.

- [Klinické vysvětlivky reportu](report-klinicke-popisky.md) — HbA1c, tlak, BMI, spánek, PPG a inzulin, včetně podmínek zobrazení a mezí zdrojů.

- [Souvislosti v reportu](report-souvislosti.md) — známé a neznámé dávky, korelační intervaly, počty párů a dvě měřítka vzestupu po hypoglykémii.

- [Semafory částí dne a malá mapa reportu](report-semafory.md) — časové váhy, početní podíly, dostupnost a přesný význam barev.

- [AGP od měření po miniaturu](../technika/report-grafy.md) — časové percentily a konkrétní omezení spojných čar i souhrnných popisků.

- [BVI, MIDI a výběr složek Wellness v reportu](../technika/report-souhrnne-panely.md) — přesná vlastní pravidla agregace, syntetické mezikroky a omezení interpretace.

- [Pravidlo podobnosti ruční dávky a pera](dvoji-zapis-davky.md).

- [Deník: dvojice pera, časování a barvy](denik-zvyrazneni.md).

- [Import paměti pera a význam duplicity](import-pameti-pera.md).

- [Oura: jednotky, neznámo a stáří noci](oura-hodnoty-a-stari.md).

- [Mezilehlá CGM pásma v API](mezilehla-cgm-pasma.md) — přesné intervaly, kumulativní podíly, zaokrouhlení a null při osobním horním cíli nad 13,9.


[Dvě výpočtové karty Wellness](wellness.md): vlastní experimentální souhrn a denní metoda, přesná matematika a dostupnost, modelové příklady a meze.


[Historická rychlost CGM](cgm-rychlost.md): dva přesné výpočtové kontrakty, těžiště skupin, chybějící výsledek a celočíselná minutová pojistka.

Provozní pravidla [denní připomínky a ztráty signálu](../technika/cgm-pripominky-a-kontroly.md) vysvětlují termíny a pokusy o doručení. Nejsou výpočtem dávky ani potvrzením léčebného výkonu.

[Mobilní brány navazujících upozornění](../technika/cgm-navazujici-upozorneni.md) odlišují serverový výpočet, dostupnou řadu, interval dotazu a skutečný pokus o zobrazení.

- [Dekódování záznamů a konec čtení pera](pero-nativni-dekodovani.md) — platnost množství, jednotky, rekonstruovaný čas, watermark a protokolové stavy.

- [Android a laboratorní raw NFC](libre-laboratorni-pravidla.md) — deset technických a výpočetních karet, vlastní koeficienty a přesné meze důkazů.

- [Export a vydané odkazy](export-stavy-a-volby.md) — barva úplnosti,procenta průběhu,stavy akcí a jednorázová volba zdrojů.

- [Deník: období, načítání a import](denik-rozsahy-a-nacitani.md) — technické hranice viditelného seznamu.

- [Technické podmínky výběru jídelních událostí](../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection) — limity a rozdíl viditelnosti od identity; nejde o klinické prahy.

- [Léčba hypo: technický výběr, potvrzení a informační okno](lecba-hypo-ukladani.md) — stavová pravidla oddělená od klinických prahů.

[Odborné podklady ranního skóre, signálu nemoci a korekčních upozornění](ranni-zatez-nemoc-upozorneni.md) a [úplná matice 28 tvrzení](ranni-zatez-nemoc-tvrzeni.md): vlastní pravidla, populační meze a chybějící přímá validace.

[Mobilní nula kroků](../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero) a [sjednocení spánku](../technika/health-connect-sluzba.md#calc-hc-mobile-sleep-union): vlastní agregační pravidla a jejich meze.

[Volba sledovaného člověka LLU](../technika/librelinkup-sluzba.md#calc-llu-patient-choice): vlastní softwarové pořadí výběru, jeho hranice a vazby na příjem glykémie.

[Zobrazení zůstatku a potvrzení pera](../technika/inzulinova-pera-stranka.md#calc-pen-inventory-display): vlastní orientační pravidla nad evidencí, oddělená od skutečné dávky.

[Neklinické kontroly výzkumných dat](vyzkum-kontrolni-pravidla.md): vlastní plausibility meze, slučování a výběrový manifest; žádné léčebné doporučení.
