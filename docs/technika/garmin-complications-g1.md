# Garmin: veřejné GB IOB a soukromý rámec GB DATA

[Widget](garmin-widget.md) · [Uložená cache](garmin-current-cache.md) · [Vývoj ciferníku](../vyvoj/garmin-cifernik-experiment.md) · [Reference 8 symbolů](../reference/garmin/complications.md)

Komplikace (*complication*) je údaj publikovaný aplikací Connect IQ pro ciferník. Samotná existence položky ještě nezaručuje, že ji konkrétní ciferník nabízí a vykresluje. GlucoBite má veřejné ID 0 **GB IOB** a ve zdroji 1.29.0 nové soukromé ID 1 **GB DATA**. Odběratelem soukromých dat je nyní samostatný [GlucoBite Face 0.2.1](garmin-cifernik.md), jehož nový build a starší majitelovo hlášení instalace mají odlišné doklady; rozsah vlastního přezkumu a doloženého provozu zůstává oddělený.

## Kdo smí číst a kdy se publikuje

Manifest deklaruje ComplicationPublisher; odběratelský experiment ComplicationSubscriber. Podle Garminu jsou soukromé komplikace viditelné aplikacím se stejným vývojářským klíčem a číselná ID mají zůstat stabilní. To vysvětluje závislost budoucího ciferníku na podpisu widgetu; zde nebyl čten ani použit žádný skutečný klíč. [Primární dokumentace Garmin](https://developer.garmin.com/connect-iq/articles/core-topics/Complications.html).

Běžný zdroj volá publikaci z `GlucoBiteBackground` po přiloženém current v odpovědi batch nebo po samostatné odpovědi current. Bez tokenu volá `unknown`. Úspěch HTTP 200/204 sám není potvrzením každého zápisu cache. `publish(now)` nejprve čte `K_FETCHED` a při běžném průchodu vyžaduje Number rovný předanému `now`.

Aktuální 1.30.1 zachovává kontrolu času, veřejné IOB, smazání příznaku unknown i následné `_data(now)` v jednom try. Nerovný čas zastaví celou publikaci. Výjimka v dřívějším kroku zabrání i pokusu o soukromý rámec; nejde o transakci dvou komplikací. `_data` navíc chrání vlastní sestavení textu, ale samostatně časovou bránu nevlastní. Popis odpovídá konkrétnímu pořadí zdroje, nikoli tvrzení o nativním úspěchu.

`updateComplication` neposkytuje potvrzenku doručení. V `_send` a `_sendData` nepřítomný modul znamená tichý návrat; jinak chyba dojde do nadřazeného catch. Aktualizuje se jen `value`, nikoli registrace příjemce nebo jeho způsob vykreslení. API a návratové hodnoty uvádí [referenční dokumentace Garmin](https://developer.garmin.com/connect-iq/api-docs/Toybox/Complications.html).

## GB IOB: čitelný text, ne průběžný výpočet

ID 0 obdrží například `1,5 14:05`. IOB typu Float se formátuje na jedno desetinné místo s čárkou, jiné typy znamenají `--`. Hodina a minuta jsou aktuální systémové hodiny v okamžiku publikace, nikoli formátování argumentu `now`. Po výpadku zůstává starý text, pokud jej příjemce sám nezmění; bez absolutního data proto text sám neposkytuje úplný výpočet stáří přes více dnů. Widget má pro stáří vlastní [zobrazení a omezení](../uzivatel/garmin-widget.md).

Bez tokenu se zkusí odeslat samotné `--` a GB DATA `G1;X`. Lokální příznak `cx_unk` omezuje opakování; pozdější úspěšný první blok `publish` jej zkusí odstranit. Zápis příznaku nedokazuje, že příjemce data získal. Neznámá hodnota není nula U.

<a id="format-g1"></a>
## Přesný současný formát G1

**Pravidlo `CALC-GARMIN-G1-SCALING`** je transportní kódování. Rámec má čtrnáct polí oddělených středníkem v tomto pořadí:

```text
G1;unit;glucose;trend;measured;fetched;IOB;low;high;delta;start;step;values;bolusAt
```

| Pole (index od 0) | Význam ve skutečném zdroji |
|---|---|
| 0 `G1` | Značka formátu; zvláštní kratší `G1;X` znamená stav bez tokenu. |
| 1 `unit` | Původní řetězec, běžně `mmol/L` nebo `mg/dL`. |
| 2 `glucose` | Glykémie v uvedené jednotce ×10, zaokrouhlená na celé číslo. |
| 3 `trend` | Původní plný text serveru, např. `rising`. |
| 4 `measured` | Epochové sekundy `now − measured_ago_s`; neznámé stáří → prázdno. |
| 5 `fetched` | Epochové sekundy argumentu `now`, čas odpovědi. |
| 6 `IOB` | Jednotky inzulinu U ×10. |
| 7/8 `low`/`high` | Osobní meze ve stejné jednotce jako glykémie ×10. |
| 9 `delta` | Převzatý rozdíl glykémie ×10; lokálně se nepočítá. Serverová příprava používá bod přibližně před 5 minutami s tolerancí ±2 min; [přesná pravidla](garmin-cifernik-server.md#delta). |
| 10 `start` | Epochové sekundy prvního předaného bodu po ořezu. |
| 11 `step` | Krok řady v sekundách. |
| 12 `values` | Nejvýše posledních 36 bodů ×10, oddělených čárkou; chybějící bod je prázdná položka. |
| 13 `bolusAt` | Uložená absolutní epocha posledního bolusu v sekundách, bez škálování ×10; neznámé prázdné. |

Zdroj již používá pole delta a plné texty jednotky a trendu. Starší návrhové zkratky `mmol`/`mgdl` a `r`/`R` ani návrh bez delty se nesmějí použít jako aktuální dekodér. Serverový zdroj již má `series` a `delta`, ale jejich výpočet řídí výchozí zapnutý GARMIN_CIFERNIK_DATA. [Serverový kontrakt](garmin-cifernik-server.md) rozlišuje tento kód od doloženého zapnutí/nasazení. Přijímač widgetu a nový serverový helper samy nepotvrzují živý graf na hotovém ciferníku.

Prázdné číselné pole vyjadřuje neznámý údaj. `_x10` přijímá Number/Float; násobí 10, podle znaménka přičte/odečte 0,5 a převede směrem k nule. Pro jiné typy vrací prázdno. Číselné pole v mg/dL používá stejný faktor deseti, tedy odvozený příklad 123 mg/dl → `1230`, nikoli `123`. Jde o škálování v jednotce, ne převod mmol/l na mg/dl. Přesné desetinné poloviny závisí na 32 bitové aritmetice Float; vlastní runtime zkouška zaokrouhlení a přetečení zde neproběhla.

Syntetická ilustrace schématu, nikoli zachycená skutečná odpověď nebo provedený test:

```text
G1;mmol/L;74;rising;1760000000;1760000120;18;39;100;3;1759999520;300;70,,74;1759992000
```

Znamená 7,4 mmol/l, měření o 120 s starší než odpověď, IOB 1,8 U, meze 3,9/10 mmol/l a převzatou deltu 0,3 mmol/l. Tři uvedené grafové pozice jsou 7,0 / neznámá / 7,4 mmol/l. Poslední grafový čas se v této ilustraci nemusí rovnat hlavnímu měření; kód shodu nekontroluje. Ve formátu není unikání středníků či normalizace libovolného textu, validace fyziologického rozsahu ani podpis rámce.

Pokud začátek nebo krok nemá Number či hodnoty nejsou Array, grafová trojice je prázdná. Nulový či záporný krok se vlastním kontrolním predikátem neodmítá. Ořez a posunutí začátku rozebírá [společná cache](garmin-current-cache.md#orez-rady). Rámec nenese příznak serverového `stale`; Face jej proto neposuzuje jako serverový boolean: při každém vykreslení používá absolutní measured/fetched a vlastní [hranice stáří](garmin-cifernik.md#stari). Prázdné hodnoty nenahrazuje nulou.

## Co je skutečně ověřeno

Dokumentátor přečetl celý publikátor, jeho volání, XML deklarace a serverový kontrakt. Nespustil SDK, simulátor ani hodinky. Projektový záznam z 23. 10. hlásí testovací měření paměti a čtení 168 znakového rámce ciferníkem se stejným testovacím klíčem. Tyto údaje jsou převzaté důkazy konkrétního experimentu, ne zde naměřená obecná maximální délka nebo provozní zkouška soukromé komplikace na zápěstí. [Podrobnosti experimentu](../vyvoj/garmin-cifernik-experiment.md).

Vlastník: Garmin publikátor. Zdroj 1.30.0 přezkoumán 23. 10. 2026; dostupnost pro uživatele podle [vydání](../zmeny/vydani.md). [Osm karet publikátoru](../reference/garmin/complications.md) a [konfigurace oprávnění](../reference/garmin/konfigurace-cifernik.md).

Sedm přesných původních Python testů nyní prošlo nad zmrazenými zdroji 1.29.1 a příslušnými XML/asset soubory. [Jejich skutečný rozsah](../reference/vyvoj/widget-staticke-pojistky.md) je statická struktura, nikoli vykonané Monkey C nebo měření spotřeby. Změna násobení 10.0→10 v _x10 je popsána podle zdroje; shoda nativní aritmetiky pro extrémy nebyla nově provedena.

[Koncové pole bolusu a zpětná kompatibilita](garmin-bolus-hodinky.md#ramec) vysvětlují čtení třinácti i čtrnácti polí. Starší sedmipřípadový Python zdrojový důkaz níže se vztahuje k tehdejší 1.29.1; nad novým zdrojem se neopakoval. Nové změny jsou přezkoumané čtením a lexikálním porovnáním.
