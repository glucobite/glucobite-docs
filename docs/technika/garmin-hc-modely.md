# Mobilní modely Garminu, Health Connectu a stáří metrik

**Výpočtová identita:** `CALC-MOBILE-GARMIN-METRIC-AGE` — Stáří hlavičky, text zpožděné metriky a stáří dashboard slotu.

[Technická příručka](README.md) · [Uživatelský přehled](../uzivatel/prehled-zdravi.md) · [Denní odpověď](mobilni-denni-data.md) · [Reference](../reference/mobile/garmin-hc-modely.md) · [Garmin API](../api/operace/garmin_ciq.md)

Dva datové moduly rozlišují poslední zprávu Garminu, jednotlivé hodnoty s vlastním časem, historické body grafů a místní denní souhrn Health Connectu. Nejde o sjednocenou denní odpověď wearables; tu popisuje samostatná kapitola.

Vlastník: mobilní datová vrstva. Pro původní datové modely je zachováno 69 kontrol tehdejších Dart těl. Nový kopírovací helper a aktuální kontrakt readFailed mají samostatný statický zdrojový důkaz; sdílený HcReadGroup je doložen také v průchodu synchronizace. Odstraněny byly pouze import a anotace immutable; tři čtení aktuálních hodin měla řízenou náhradu. Skutečné zařízení, plugin Health Connect, HTTP přenos a klinické posouzení nejsou touto kontrolou doloženy. [Platnost](../zmeny/vydani.md).

## Čtyři různé podoby dat

| Model | Odkud a kam směřuje | Podstatný rozdíl |
|---|---|---|
| GarminCIQData | Odpověď posledního Garmin stavu do hlavního přehledu a Zdraví & Aktivita | Hlavičkový timestamp, čtyři kompatibilní metriky, jejich vlastní časy a nový dashboard blok. |
| GarminMetricValue | Jedna hodnota nového dashboard bloku nebo kompatibilní náhrada | Číslo, vlastní čas, serverové stáří, jednotka a druh. |
| GarminCIQReading | Historická odpověď do grafů Body Battery a stresu | Jediný čas bodu a čtyři nullable int; bez nového bloku a bez času každé metriky. |
| HealthConnectData a HRDataPoint | Místní denní souhrn a oddělená řada tepu | Souhrnný JSON neobsahuje řadu tepu; bod řady má samostatnou UTC serializaci. |

## Poslední Garmin zpráva a kompatibilita

Hlavičkový timestamp je povinný parsovatelný řetězec. Jeho absence, chybný typ či datum mohou shodit parsování celé zprávy. Není to totéž co receivedAt, který zachycuje čas přijetí odpovědi telefonem.

Staré čtyři hodnoty jsou heart_rate, body_battery, stress a steps. U každé se nejprve hledá mapa metrics.\<key>. Je-li mapa přítomná, číselné value se převede na int a vlastní timestamp se zkusí parsovat. Není-li mapa přítomná nebo jde o jiný typ, použije se plošný klíč a vlastní čas zůstane null.

**Přítomná poškozená mapa už návrat k plošnému klíči nevyvolá.** Příklad: plošný heart_rate=64, vnořená mapa value="80" a timestamp="bad" vrátí hodnotu null a čas null. Vnořené číselné value=80 s chybným časem naopak zůstane 80 bez času. Komentář o chování „jako by tam nebyl“ proto neznamená úplný fallback všech vad.

Num se převádí toInt, číselný řetězec se nepřevádí. Nula i záporné konečné číslo jsou přijaty. Přímé nefinite num může při toInt vyhodit chybu; nejde o běžnou validní JSON reprezentaci.

## Nový dashboard blok

HasDashboardMetrics je true právě pro mapu dashboard_metrics. I prázdná mapa znamená nový blok: parser vytvoří jedenáct známých položek jako chybějící a metoda metric už nepoužije stará plošná data. Ne-mapová hodnota znamená starou kompatibilní cestu. Neznámé klíče nového bloku se při parsování ignorují.

| Klíč | Jednotka modelu | Druh |
|---|---|---|
| heart_rate | bpm | sample |
| body_battery | score | sample |
| stress | score | sample |
| steps | steps | day_total |
| resting_heart_rate | bpm | avg_7d |
| calories | kcal | day_total |
| floors | floors | day_total |
| active_minutes | min | day_total |
| respiration | breaths/min | sample |
| spo2 | % | sample |
| distance | m | day_total |

Tyto řetězce popisují datový kontrakt a původ hodnoty. Sample není příslib nové hodnoty v každém okamžiku; day_total není minutový přírůstek. Avg_7d u klidového tepu se nesmí zaměnit s jedním okamžitým tepem. Body Battery a stres jsou skóre zdroje.

Starý server dovolí metodě metric převést pouze první čtyři historické hodnoty, se známou jednotkou/druhem a případným vlastním časem. Ostatní klíče vrátí missing. Neznámý klíč má při missing prázdnou jednotku a druh sample.

## Validace jedné nové metriky

GarminMetricValue.fromJson přijme nenull číslo jen při konečném num a parsovatelném measured_at. Chybná hodnota nebo čas vytvoří chybějící metriku; nula je platná. Neprázdné řetězce unit a kind se převezmou, i když nejsou v katalogu; při absenci/prázdnu nastoupí katalog.

Age_seconds je volitelné. Konečné num se převede na celé sekundy, záporné se ořízne na 0. Číselný řetězec, nefinite nebo chybějící údaj znamená null. **Hodnota s platným measured_at se může přijmout bez age_seconds.** Model tedy nevynucuje komentářový příslib, že všechny tři položky musí být současně vyplněné; pro tento případ existuje výpočet stáří z vlastního času.

IsMissing kontroluje jen value==null. Přímý konstruktor neprovádí uvedenou parserovou validaci a může vytvořit číslo bez času nebo záporné ageSeconds. Rovněž anotace immutable negarantuje hlubokou neměnnost map předaných jiným modelům.

## Jak vzniká stáří

Jsou zde tři odlišná pravidla:

1. **Hlavička poslední zprávy:** celé minuty mezi hodinami telefonu a timestamp po převodu do UTC. Stale je až při výsledku větším než 15. Při15min59s je tedy stále false, od 16min true. Budoucí timestamp může dát záporné minuty.
2. **Doplňkový text staré metriky:** nejprve se zkoumá zpoždění jejího vlastního času vůči hlavičce. Pod 5celých minut se text neukáže. Při větším zpoždění se vypočte stáří vůči telefonu: do 60min celé minuty, do 48h celé hodiny, potom celé dny. Chybějící čas nebo budoucí měření vůči now text skryje.
3. **Stáří nového slotu:** při serverovém age_seconds se přičte nezáporný čas uplynulý od receivedAt. Bez něj se použije now−measured_at v UTC, budoucí výsledek se ořízne na nulu. Bez hodnoty nebo bez obou zdrojů času je výsledek null.

Pro třetí pravidlo například serverové stáří 2s a5s od přijetí znamenají 7s. Pokud hodiny telefonu ukazují čas před receivedAt, přírůstek je 0, nikoli záporné číslo. Přímé záporné ageSeconds obejde parser a samotná metoda age jej znovu neopravuje.

Označení poslední synchronizace ve jménu getteru nemění použitý vstup: počítá se od timestamp zprávy, nikoli od přijetí HTTP odpovědi. Tato pravidla jsou aplikačními podmínkami zobrazení, nejsou potvrzením přesnosti měření nebo funkčnosti alarmů.

## Označení stresu a volba slotů

StressZone vrací pomlčku pro null, Klidný do 25 včetně, Nízký 26–50, Střední 51–75 a Vysoký od 76. Rozsah 0–100 nekontroluje; záporný vstup spadne do první skupiny. Barvy konkrétní karty popisuje [uživatelský přehled](../uzivatel/prehled-zdravi.md). Označení není klinickou diagnózou stresu.

SanitizeSlots vytvoří čtyři položky. Chybějící či neznámý klíč nahradí výchozím pro danou pozici: tep, Body Battery, stres, kroky. Pátý a další vstup ignoruje, duplicitní klíče dovoluje. Výsledek je neměnný seznam; samotná funkce nepersistuje nastavení.

## Historie Garminu

GarminCIQReading parsuje datum a převádí okamžik do místního času telefonu. Metriky používají striktní int přetypování; ani 64.0 se zde nepřevádí na 64 jako u poslední zprávy. Chybný bod může způsobit chybu mapování celé historie v rodičovské stránce.

Model body neřadí, nefiltruje čas ani neodstraňuje duplicity. To je významné pro graf, který používá jejich vstupní pořadí. Čas jednotlivé metriky nebo receivedAt tento model nemá.

## Health Connect: co JSON zachová

HealthConnectData vyžaduje datum. Z JSONu přijímá kroky, klidový i průměrný tep, SpO₂, kalorie, délku a fáze spánku a názvy zdrojových aplikací. Integer položky mají striktní typ, SpO₂ se převádí z num na double bez dodatečné kontroly konečnosti. Data_sources je cast\<String> pohled, takže chybný prvek může selhat teprve při pozdějším čtení seznamu.

HasAnyData se ptá pouze na nenull kroky, klidový tep, délku spánku, SpO₂ nebo kalorie. Skutečná nula stačí. Samotný průměrný tep, fáze spánku, řada tepu, seznam zdrojů nebo Garmin-specifická pole nestačí. Nelze tento getter používat jako obecnou otázku, zda objekt obsahuje libovolný údaj.

SleepFormatted je pomlčka pro null, jinak celé hodiny a minuty ze sekund. Zbytek sekund se nezobrazuje, záporné hodnoty se nevalidují. Tento pomocník nepoužívá lokalizaci.

Denní toJson neobsahuje hrTimeline, bodyBatteryHigh/bodyBatteryLow/avgStress ani readFailed; fromJson je také neobnovuje a readFailed ponechá jako výchozí prázdnou sadu. Selhané skupiny jsou nyní polem denního modelu. Přímý konstruktor výslovně předanou sadu neobaluje; withReadFailed naopak vždy vytvoří nový model a const prázdnou nebo neměnnou kopii nové sady. Ostatní hodnoty zachová, ale seznamy dataSources/hrTimeline předává jako stejné reference. hcWithReadFailures vrací tuto kopii a produkční parser její návrat používá. [Reference helperu](../reference/mobile/garmin-hc-modely.md#symbol-91642e61b6c14deb) odděluje mělkou kopii od JSON obnovy. Round trip proto není úplnou kopií objektu. Z toho samotného ještě neplyne chyba celého úložiště: je třeba posoudit samostatnou cestu řady a používající službu.

HRDataPoint.toJson naopak přenáší jediný bod tepu se source a explicitním UTC timestamp. Denní date používá vlastní toIso8601String bez převodu na UTC. Jedno je čas fyziologického bodu, druhé hlavičkové datum denního souhrnu; jejich serializace není zaměnitelná.

## Doložení

69 kontrol pokrývá typy, fallback, nulové/chybné metriky, prázdný nový blok, stáří a jeho hranice, sloty, historická data a serializaci Health Connectu. Opravu UTC bodu tepu dokládá červencová historie, zavedení vlastních časů zářijový commit a nový dashboard blok následná zářijová změna. Přesná časová osa je interní; žádný historický commit není sám důkazem nového nasazení.

Na modely navazuje [celá stránka Zdraví & Aktivita](garmin-prehled.md): pořadí načítání, souběh historie, podmínky viditelnosti a přesná pravidla grafů.
