# Odborné podklady ranní zátěže, signálu nemoci a korekčních upozornění

[Medicínská příručka](README.md) · [Podrobná matice 28](ranni-zatez-nemoc-tvrzeni.md) · [Bibliografie](zdroje.md).

Stav k 24. 10. 2026: podklad k odbornému posouzení, bez klinického schválení. Toto není návod k léčbě. Popisujeme současné výpočty a meze jejich odborné opory; žádná níže uvedená hodnota není nově doporučená dávka nebo pravidlo péče.

## Co znamenají výsledky aplikace

MorningStrain je vlastní bezrozměrný součet GlucoBite. Rozsah 0–100 neznamená procentní pravděpodobnost horší glykémie. Současný mobil používá nadpis „Ranní predikce“ a označení rizika; to je popis současného rozhraní, ne závěr o ověřené predikční schopnosti. Backend navíc obsahuje protichůdné historické komentáře: úvod tvrdí pravděpodobnost, pozdější poznámka říká interní ukazatel, ne předpověď.

| Vlastní volba aplikace | Stav odborného podkladu v tomto auditu |
| --- | --- |
| Váhy teplota 30 / HRV 25 / spánek 25 / RHR 15 / readiness 5; pásma 25 / 50 / 75 | Přímá validace konkrétního součtu a mezí není doložena. |
| Teplota +1 °C, HRV −2 z, RHR +20 % jako normalizační konce komponent | Implementační konstanty; definice metrik je neověřují. |
| SickDay: teplota >0,3 / 0,5 / 0,8 °C, pokles HRV >10 / 15 / 20 %, vzestup RHR >10 % | Vlastní ostré prahy a jejich kombinace; názvy urgent/alert/warning nejsou klinická triáž. |
| N1: jídlo 30–180 min včetně; N2: trend <−0,03 mmol/l/min; N3: IOB ≥0,5 U | Obecný odborný kontext ano; přímé ověření těchto triggerů, jejich četnosti následků a textů není doloženo. |

Podmínky stáří, minimálního počtu řádků a neznámých složek řídí dostupnost výsledku. Neprokazují klinickou validitu dostupného skóre. Prázdné upozornění ani `detected=false` nemoc či riziko nevylučuje. Modelové IOB není přímé měření účinku inzulinu. N1 vychází z času záznamu jídla, aniž by podmínka sama ověřovala podání jeho bolusu.

## Co bylo skutečně zkoumáno

Oura popisuje HRV a noční kožní teplotu vůči osobnímu základu. Tyto definice nejsou validací místních skóre. Zachováváme existující autority a jejich omezení. [HRV](https://support.ouraring.com/hc/en-us/articles/360025441974-Heart-Rate-Variability), [Body Temperature](https://support.ouraring.com/hc/en-us/articles/360025587493-Body-Temperature), [API metrics](https://partnersupport.ouraring.com/hc/en-us/articles/28571089902227-Metrics-Available-via-the-Oura-API).

TemPredict zkoumal jiný retrospektivní model pro covid; jeho čas vůči diagnostickému testu není zaručený předstih před příznaky. Výsledky nelze připsat pravidlům GlucoBite. [Mason et al. 2022](https://www.nature.com/articles/s41598-022-07314-0). Starší práce ověřovala proveditelnost kontinuálního sledování teplotních anomálií, nikoli místní skóre či denní glykémii DM1. [Smarr et al. 2020](https://www.nature.com/articles/s41598-020-78355-6).

Experiment s omezením spánku u sedmi dospělých s DM1 není studií Oura Sleep Score ani procentního rizika dnešní glykémie. [Donga et al. 2010](https://pubmed.ncbi.nlm.nih.gov/20357381/). Novější analýza Oura rozlišovala samohlášenou diagnózu diabetu, bez glukózových dat a bez rozlišení DM1/DM2; nezkoumala zdejší predikční úlohu. [Viswanath et al. 2026](https://www.nature.com/articles/s43856-026-01501-0).

U korekcí existuje odborný kontext zbytkového působení inzulinu a trendu CGM. Zároveň záleží na modelu, parametrech a konkrétním použití. Posouzené práce nepotvrzují přesná místní čísla N1–N3 ani jejich klinický přínos. [Walsh et al. 2014, existující L2-23](https://pmc.ncbi.nlm.nih.gov/articles/PMC4454113/), [Aleppo et al. 2017](https://academic.oup.com/jes/article/1/12/1445/4642923).

## Co nesmí být převzato jako jistota

Zkratky „Grant et al. 2020“ pro teplotu/CRP a „Stone et al. 2021“ pro HRV 24–72 h se nepodařilo jednoznačně bibliograficky identifikovat. To není důkaz jejich neexistence; do doložení úplné citace a pasáže je nelze používat jako ověřenou autoritu.

Konsenzus pro dospělé DM1 podporuje individuální plán při nemoci a monitorování; současně popisuje DKA i při glykémii pod 11,1 mmol/l. Pevná věta aplikace „hlavně nad 11,1“ proto nesmí být vydávána za výhradní rozhodovací mez. [ADA/EASD 2026, oddíl 9](https://link.springer.com/article/10.1007/s00125-026-06833-z).

Pediatrické doporučení popisuje proměnlivou potřebu inzulinu a situační úpravy dávek. Čísla 20–50 % z těchto situací nelze přepsat na univerzální procentní zvýšení inzulinové rezistence při jakékoli nemoci. Dětskou populaci nelze bez dalšího zaměnit za všechny dospělé DM1. [ISPAD 2022, oddíly 3 / 4.5 / 7.2 / 9.1](https://www.ispad.org/static/6551d05a-156c-4772-a32a6d663fcfc2d4/2022CGCh13PediatricDiabetes-2.pdf).

Přesné pasáže, populace, metody a přístupové limity jsou v samostatných 11 záznamech odborných zdrojů a 28 řádcích matice tvrzení. Rešerše je cílená, nikoli systematický přehled. Klinická schválení ani skutečná data uživatelů nebyla předmětem ověření.


## Souvislosti s konkrétní implementací

[Ranní součet](../technika/ranni-zatez.md), [výběr signálu nemoci](../technika/ukazatele-mozne-nemoci.md) a [korekční upozornění](../technika/korekcni-upozorneni.md) mají vlastní přesné kontrakty. [Uživatelský průchod Oura](../uzivatel/oura.md) vysvětluje načtení a odpojení; připojení účtu neověřuje výpočet.

Tři samostatné odborné závěry jsou `CLAIM-MORNING-STRAIN-NOT-PROBABILITY`, `CLAIM-SICK-DAY-NOT-DIAGNOSTIC` a `CLAIM-CORRECTION-WARNING-EXACT-RULES-UNVALIDATED`. Existující `CLAIM-OURA-METRIC-DEFINITION-LIMITS` zůstává autoritou pro úzké definice metrik. Nový odborný audit nemění výpočty, jejich testy ani stav klinického schválení.
