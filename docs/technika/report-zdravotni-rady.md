# Tlak, HbA1c, váha a BMI za období reportu

[Reporty](reporty.md) · [Laboratorní přehled a GMI](report-laboratorni-souhrny.md) · [Klasifikace tlaku](../medicina/klasifikace-tlaku.md) · [Reference šesti definic](../reference/backend/report-zdravi-laboratore.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-zdravi-laboratore-20261023)

Tato část zprávy shrnuje ručně zaznamenaná měření za vybrané období. Počet měření je počet uložených řádků; neprokazuje pravidelnost měření, správnou techniku ani klinickou reprezentativnost. Směr seznamu není hodnocením vhodnosti léčby.

## Společný výběr dat

`health_period_selects` sestaví čtení tlaku, HbA1c a váhy pro účet, nesmazané řádky a **[period_from,period_to)**. Začátek patří dovnitř, konec ne. Tlak filtruje timestamp, zbývající dvě řady measured_at. Výsledky mají vzestupné pořadí pro graf. Helper jen sestaví SQL, sám jej neprovede.

Tyto periodové řady jsou odlišné od [nejnovějších laboratorních hodnot](report-laboratorni-souhrny.md), které nejsou omezené stejným reportovým oknem. Absence HbA1c měření v krátkém období proto neznamená, že v jiné části zprávy nesmí existovat starší poslední laboratorní HbA1c.

Hlavní builder vytváří tyto souhrny v rozšířené větvi s více než deseti CGM body za období. Samostatné přímé helpery nejsou tímto CGM minimem omezené. Také samotný graf potřebuje dostupné uložené zdravotní řádky; chybějící řada se vrací jako None, nikoli jako řada nul.

## CALC-REPORT-BP-SUMMARY — krevní tlak

`blood_pressure_summary` očekává vzestupné měření. Neprovádí vlastní dotaz, filtr účtu ani řazení. Bez řádků vrací None. Systolický i diastolický průměr je prostý průměr všech hodnot, zaokrouhlený na celé mmHg. Tep se průměruje jen z truthy hodnot a může zůstat neznámý. Minimum a maximum se uvádí pouze pro systolu. Není to časově vážený průměr ani průměr denních průměrů.

Od čtyř měření vznikne trend:

1. Seznam se rozdělí podle **počtu řádků** na `n//2` a zbytek. U pěti měření se tedy porovnávají dvě proti třem.
2. Spočítají se průměry systoly obou polovin.
3. Druhá minus první **nad 5 mmHg** dává rising; opačný rozdíl nad 5 falling. Jinak stable.
4. Zvláštní trend_delta_systolic je tentýž rozdíl zaokrouhlený na jednu desetinu.

Rozhoduje raw rozdíl, nikoli zobrazená delta. Přesně 5,0 mmHg není rising. Rozdíl 5,01 už rising je, ale po zaokrouhlení ukáže 5,0. Pod čtyřmi řádky helper vrací kompatibilní stable a delta=None; **současné HTML to překládá jako „nelze určit (méně než 4 měření)“**. Takový malý vzorek není dokladem stability zdravotního stavu.

Strojová classification vychází ze zaokrouhlených průměrů:

| Podmínka v pořadí vyhodnocení | Datový kód |
|---|---|
| Systola≥140 nebo diastola≥90 | stage2 |
| Jinak systola≥130 nebo diastola≥80 | stage1 |
| Jinak systola≥120 | elevated |
| Jinak | normal |

Každé jednotlivé měření má vlastní datovou kategorii. Aktuální HTML souhrn toto pole classification nečte a prezentuje průměr neutrálně; cílová čára v grafu je samostatná [prezentační pravidla reportu](reporty.md), nikoli toto zařazení. Tabulka HTML obrací již vzestupnou řadu jen pro zobrazení posledních nejvýše 20 měření. Základní datový seznam pro graf zůstává vzestupný.

Tato tabulka popisuje implementaci. Podklady a omezení [klasifikace tlaku](../medicina/klasifikace-tlaku.md) se nesmějí zaměnit se závěrem, že samotný souhrn stanovuje diagnózu.

## CALC-REPORT-MANUAL-HEALTH-TRENDS — HbA1c, váha a BMI

HbA1c i váha vracejí count, latest jako poslední řádek, minimum, maximum, původní data pro graf a trend. Žádný vlastní průměr celé řady se do těchto souhrnů nevkládá. Vstupní pořadí dodává společný SQL helper.

Vnořený `_trend321` má jiné pravidlo než tlak: pod čtyřmi hodnotami vrátí stable; od čtyř rozdělí seznam na první `n//2` a zbytek. Rozdíl průměrů druhé a první poloviny **nad 0,0001** znamená rising, opačný rozdíl nad 0,0001 falling, jinak stable. Jde o technickou toleranci, nikoli test statistické významnosti. Chybí časové váhy a velikost časových rozestupů neovlivňuje váhu měření.

BMI se dopočítává jen při kladné profilové výšce:

`BMI jednotlivého měření = round(hmotnost_kg / (výška_cm /100)^2,1)`.

Pro všechna měření se použije **stejná současná výška profilu**, ne historická výška v den měření. Trend BMI používá už tato zaokrouhlená BMI, zatímco trend váhy původní hmotnosti. Při výšce 200 cm a váze 80 kg vznikne 20,0; při 86 kg 21,5. Bez použitelné výšky zůstane váha dostupná, ale bmi_trend=None. Tato aritmetika není interpretací vhodnosti tělesné hmotnosti pro konkrétního člověka.

Všechny tři řady mají společný try blok. Selhání například druhého váhového dotazu nastaví na None i dříve načtený HbA1c souhrn a zapíše degraded section hba1c_weight. Jde o konkrétní současný rozsah fallbacku, ne o záruku, že při dílčí chybě zůstanou všechny ostatní zdravotní řady viditelné.

## Ověření

51 společných syntetických kontrol zahrnuje tlakové prahy, rounding před souhrnnou classification, chybějící tep, obě velikosti polovin, raw trend proti zobrazené deltě, epsilon trendů, BMI a společný fallback zdravotních řad. Ostatní kontroly patří [laboratorním souhrnům](report-laboratorni-souhrny.md).

Původní helpery a celý vymezený zdravotní try blok se skutečně vykonaly. SQL se sestavilo a kompilovalo pro PostgreSQL s modelovými sloupcovými nosiči; odpovědi byly výslovné paměťové seznamy, které neprovádějí vlastní WHERE či ORDER BY. Degraded zápis byl výslovný paměťový nosič. HTML spotřebitelé se pro tuto kapitolu přečetli, nově se nevykreslovali. Neproběhl celý core, skutečná DB, API, účet, telefon, síť, nasazení ani klinické převzetí.
