# Rychlost glykémie pro predikci a trendová upozornění

[Technická příručka](README.md) · [Přesný výpočet a příklady](../medicina/cgm-rychlost.md) · [Reference funkcí](../reference/mobile/cgm-rychlost.md) · [Alarmové prahy a opakování](alarmy-prah-a-opakovani.md) · [Výběr CGM](../medicina/cgm-a-cas.md)

GlucoBite počítá rychlost změny jako historický rozdíl glykémií za čas. Čistá funkce trendRateMmolPerMin je společným základem; alarmový obal trendRateForAlarm přidává starší pojistku, když společný výpočet nemá výsledek. Tyto funkce neřídí běh služby, nestahují hodnoty a samy nic neoznamují. Jejich popis není převzetím celého BackgroundCgmService ani důkazem klinické účinnosti upozornění.

## Kdo řadu připraví a kdo výsledek použije

Pozadí nejprve zvolí alarmové cíle přes selectAlarmSeries. Pro každý cílový senzor zvlášť připraví nejvýše 40 bodů od nejnovějšího a volá trendRateForAlarm; výsledek přidá do checkGlucoseAlarm spolu s hodnotou, časem měření a sourceId. Časové brány, preference a vlastní stav upozornění jsou odpovědností těchto okolních vrstev.

Popředí Libre i Dexcom používá společnou ForegroundCgmAlarm arbitráž. Její trendFromSeries vezme řadu vlastního senzoru počínající bodem nejvýše anchor a předá seznamy témuž obalu. DashboardBloc.rychlostProUpozorneniKorekce samostatně vyřadí kalibrace, vybere rodinu zvoleného senzoru, sestupně seřadí a omezí 40 bodů; sdílí čistý výpočet, nevolá tím alarmovou cestu.

Predikční část pozadí používá fresh/prediction series a přímo trendRateMmolPerMin. Když dostane null, daný průchod nemá rychlost pro další predikční výpočet. Další podmínky sestavování upozornění a textu vlastní [HypoPredictionAlert](../medicina/alarmy.md); jejich společný číselný vstup neznamená totožnost všech větví.

```mermaid
flowchart TD
    S[Vybraná a časově připravená série jednoho senzoru] --> T[Společný historický výpočet rychlosti]
    T --> P[Predikční větev: známé číslo nebo null]
    T --> A[Alarmový obal]
    A --> K{Společný výsledek je null?}
    K -->|ne| V[Vrátit původní číslo včetně nuly]
    K -->|ano| D[První dvojice a celé minuty]
    D --> U[Číslo nebo null]
    V --> H[Další prahové a stavové podmínky volajícího]
    U --> H
```

## Hustota a okna

Název výrobce funkce nedostává. Hustotu určuje medián nejvýše pěti kladných sousedních mezer. Nulové/záporné mezery se do tohoto odhadu nepřidají, ale samotná řada se nevyčistí ani nepřerovná. Počítají se celé sekundy;90,999s se pro tuto volbu chová jako 90s. U sudého počtu jde o horní prostřední prvek seřazených mezer, nikoli průměr dvou prostředních.

Hustá řada používá skupiny po třech. Nejnovější jsou indexy 0–2; starší kandidát začíná nejdříve indexem 3 a posouvá se po jednom bodu. Rozhoduje odstup průměrných časů, nikoli jen počet bodů nebo vzdálenost prvního a posledního bodu celé řady. Pro 60s rozteč první použitelné okno porovná 0–2 proti 5–7. Řídká řada má skupinu po jednom a může vystačit se dvěma body5minut od sebe.

## Co přesně znamená pojistka

Alarmový obal preferuje nenull společný výsledek. Nula proto není důvod použít první dvojici. Pojistka nastupuje až při null, potřebuje dvě hodnoty/dva časy a interval v celých minutách přísně mezi0a30. Při 90s a rozdílu−0,3mmol/l vrací−0,3mmol/l/min; společný fyzikální podíl přes 1,5min by byl−0,2. Jde o doložené zachované chování, ne nový přepočet.

Pojistka pomáhá získat číslo při krátké nebo jinak nedostatečné řadě. Nezaručuje stejnou množinu vydaných alarmů jako starý výpočet: pokud společné vyhlazení vrátí číslo, právě ono vstoupí do dalšího prahového pravidla. Samotné vrácení rychlosti navíc nepřekoná kontroly stáří, novějšího času, povolení, priority, cooldownu nebo systémového doručení.

## Kontrakt a meze

Obě funkce jsou synchronní a nepřepisují vstupní pole. Očekávají správně připravenou řadu. Společná kontroluje stejné délky a minimální počet; alarmový fallback při null už rovnost celých délek nevyžaduje. Ani jedna nečte současné hodiny nebo sourceId. Příslušnost k senzoru, čerstvost, absolutně budoucí čas a rozsah/finiteness musí zajistit producent. Syntetická neplatná hodnota se tu může stát NaN/Infinity; výsledek helperu sám není obecný validátor příchozího CGM.

[Zobrazovaná šipka přehledu](../medicina/zobrazeni-prehledu.md#sipka-prehledu) má samostatný výpočet. Sdílení některých dat nebo slova trend není doklad totožné matematiky těchto výstupů.

## Ověření

Čtyři původní definice a pět přesných konstant byly vyříznuté podle zachované inventury a spuštěné ve skutečném samostatném Dart VM.43/43nových případů prošlo: délky/pořadí, hustota a horní medián, odstupy těžišť, první vhodné okno, nulové a neplatné hodnoty, nezaokrouhlený výsledek a minutová pojistka. Časy/hodnoty byly výhradně syntetické; žádný Flutter/plugin, síť, původní soubor testů, telefon nebo zdravotní data se nepoužily. [Přesné důkazy](../vyvoj/overeni-dokumentace.md#overeni-cgm-trend-rychlost-20261023).
