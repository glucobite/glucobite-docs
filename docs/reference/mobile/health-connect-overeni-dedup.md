# Reference 37 izolovaných případů HC dedup

[Význam a meze ověření](../../technika/health-connect-overeni-dedup.md). Tabulka uvádí zaznamenané očekávání a výsledek; mez každého případu zůstává součástí výkladu. Čísla 1 a1.0 jsou při porovnání číselně rovna, původní uložené JSON hodnoty se zachovaly.

## HCDEDUP-001 — Prázdný součet

Vstup: Prázdný seznam pro součet.

Odvození: Žádný vzorek nevstoupí do smyčky; total zůstane 0 a round vrací 0.

```json
{
  "expected": 0,
  "actual": 0
}
```

Meze: Prázdný výsledek neposuzuje dostupnost systémových dat.

## HCDEDUP-002 — Oddělené intervaly

Vstup: A:[0,10) value 500; A:[10,20) value 300, časy v ms od base.

Odvození: Dotyk hranic nemá kladný průnik. Oba desetims úseky jsou celé nepokryté, tedy 500+300=800.

```json
{
  "expected": 800,
  "actual": 800
}
```

Meze: Jde o dvě hodnoty stejného vstupního zdroje, ne obecné sloučení poskytovatelů.

## HCDEDUP-003 — Plný překryv a jméno

Vstup: B:[0,10)700 a A:[0,10)100, obě steps.

Odvození: Suma délky i počet jsou stejné; jméno A řadí jeho 100 před B. B má nulu nepokrytých ms, celkem 100.

```json
{
  "expected": 100,
  "actual": 100
}
```

Meze: Neprokazuje fyzickou shodu aktivit; je to vlastní pravidlo překryvu.

## HCDEDUP-004 — Poloviční překryv

Vstup: B:[5,15)300 a A:[0,10)100.

Odvození: Při remíze jde A před B. A zabere 10ms a přidá 100; B má 5/10 volných, tedy 150. Celkem 250.

```json
{
  "expected": 250,
  "actual": 250
}
```

Meze: Poměr hodnoty podle času je předpoklad helperu, ne validace skutečného rozložení pohybu.

## HCDEDUP-005 — Delší zdroj

Vstup: A:[0,10)100 proti B:[0,20)800.

Odvození: B má 20ms součtové délky oproti A10ms, je první a pokryje celý A interval. Celkem 800.

```json
{
  "expected": 800,
  "actual": 800
}
```

Meze: Priorita vychází z délek vstupních řádků.

## HCDEDUP-006 — Priorita není sjednocení

Vstup: B:[0,15)900; A dvakrát:[0,10)100.

Odvození: A pro prioritu sčítá 10+10=20ms, i když union je 10ms. První A přidá 100, druhý 0; B přidá 900×5/15=300. Celkem 400.

```json
{
  "expected": 400,
  "actual": 400
}
```

Meze: Případ výslovně rozlišuje součtovou délku od délky sjednoceného pokrytí.

## HCDEDUP-007 — Počet rozhoduje remízu

Vstup: A:[0,10)100; Z:[0,5)60 a Z:[5,10)60.

Odvození: Celkové délky jsou obě 10ms; počet 2 u Z předčí počet 1 u A. Z přidá 60+60, A je celý pokrytý, celkem 120.

```json
{
  "expected": 120,
  "actual": 120
}
```

Meze: Ověřuje druhý stupeň priority při shodné délce.

## HCDEDUP-008 — Jméno rozhoduje remízu

Vstup: Z:[0,10)999 a A:[0,10)100.

Odvození: Při shodě délky a počtu se rozhodne lexikálním jménem A před Z. Celkově 100.

```json
{
  "expected": 100,
  "actual": 100
}
```

Meze: Nejde o externí preference uživatele ani seznam zdravotně lepších přístrojů.

## HCDEDUP-009 — Pořadí uvnitř zdroje

Vstup: Jeden zdroj A, vstup [5,15)200 před [0,10)100.

Odvození: Časové řazení začne 0ms. Přispěje 100 a z pozdějšího intervalu půlka 200, tedy 200 celkem.

```json
{
  "expected": 200,
  "actual": 200
}
```

Meze: Dokládá změnu pořadí pro různé začátky stejného zdroje.

## HCDEDUP-010 — Shodný začátek a různý konec

Vstup: Jeden zdroj A: [0,20)40 a [0,10)100.

Odvození: Po remíze source/from jde nižší to první. Kratší úsek přidá 100 a delší jeho zbývající polovinu 40/2=20;120.

```json
{
  "expected": 120,
  "actual": 120
}
```

Meze: Při plné remíze from/to tento případ nic neslibuje o hodnotě.

## HCDEDUP-011 — Bod a konečné zaokrouhlení

Vstup: Body B1,7 a A1,5 v témže from=to=0.

Odvození: Délky 0 a počty 1 dávají přednost A. První bod zabere [0,1)ms, B už nepřidá; round(1,5)=2.

```json
{
  "expected": 2,
  "actual": 2
}
```

Meze: Počítá 1ms coverage bod, nikoli okamžitý klíč dedupInstant.

## HCDEDUP-012 — Obrácený interval jako bod

Vstup: Jediný A má from 10ms,to 5ms,value 3.

Odvození: to<=from převede vzorek ve sumWithoutOverlap na bod [10,11)ms a přičte celou 3.

```json
{
  "expected": 3,
  "actual": 3
}
```

Meze: Nevyvrací neplatnost obráceného intervalu v jiném vstupním kontraktu; helper jej lokálně přijímá jako bod.

## HCDEDUP-013 — Bod uvnitř intervalu

Vstup: B bod5ms value 50; A:[0,10)100.

Odvození: A má delší pokrytí, obsadí [0,10). Jednomilisekundový bod na 5ms je celý pokrytý; součet 100.

```json
{
  "expected": 100,
  "actual": 100
}
```

Meze: Neověřuje systémové odmítnutí bodových dat.

## HCDEDUP-014 — Zaokrouhlení až po součtu

Vstup: Dva body A na 0ms a2ms, každý value 0,25.

Odvození: Dvě oddělené 1ms coverage přidají 0,25+0,25=0,5; zaokrouhluje se jednou na konci na 1.

```json
{
  "expected": 1,
  "actual": 1
}
```

Meze: Hodnoty 0,25 jsou přesné binární zlomky; nejde o obecnou numerickou analýzu všech desetin.

## HCDEDUP-015 — Záporná hodnota

Vstup: Jediný bod A má value−0,5.

Odvození: Hodnota není odfiltrována, total=−0,5 a celočíselné round s půlkou od nuly dává−1.

```json
{
  "expected": -1,
  "actual": -1
}
```

Meze: Jde o chování pomocníka, ne schválení záporného fyziologického měření.

## HCDEDUP-016 — NaN není validované číslo

Vstup: throwsRound obaluje součet jediného bodu s double.nan.

Odvození: NaN se dostane do total a nemá celočíselný round. Obal zachytí vyhození, výsledkem je true.

```json
{
  "expected": true,
  "actual": true
}
```

Meze: Obal zachytí libovolnou chybu; výsledek nezaznamenává přesný typ ani text výjimky.

## HCDEDUP-017 — Nekonečno není validované číslo

Vstup: throwsRound obaluje jediný bod s double.infinity.

Odvození: Nekonečno není validováno předem a round nelze vrátit jako konečný int; obal vrací true při vyhození.

```json
{
  "expected": true,
  "actual": true
}
```

Meze: Stejná mez: dokládá existenci vyhození, nikoli konkrétní exception typ nebo bezpečnost plné služby.

## HCDEDUP-018 — Prázdná a obrácená claim meze

Vstup: Jedna coverage postupně claim(0,0),claim(10,0),claim(0,1000).

Odvození: První dvě nekladné délky vracejí 0. Třetí validní interval ještě nemá kladné obsazení, proto 1000ms. Výsledek[0,0,1000].

```json
{
  "expected": [
    0,
    0,
    1000
  ],
  "actual": [
    0,
    0,
    1000
  ]
}
```

Meze: Souřadnice jsou čistá celá čísla; nevalidují reálná časová razítka.

## HCDEDUP-019 — Sjednocení a přemostění

Vstup: Coverage claims [0,5),[10,15),[4,11),[0,15).

Odvození: První dvě vrátí 5 a5. Třetí má délku 7 a dva překryvy po1ms, proto nových 5; po sloučení je [0,15) celé a poslední vrátí 0.

```json
{
  "expected": [
    5,
    5,
    5,
    0
  ],
  "actual": [
    5,
    5,
    5,
    0
  ]
}
```

Meze: Ukazuje přemostění mezery a zachování disjunktního uloženého pokrytí přes veřejný výsledek.

## HCDEDUP-020 — Záporné časové souřadnice

Vstup: Claims [−10,−5),[−5,0),[−10,0).

Odvození: Dva sousední úseky každý přidají 5ms, vytvoří celé [−10,0); třetí 0.

```json
{
  "expected": [
    5,
    5,
    0
  ],
  "actual": [
    5,
    5,
    0
  ]
}
```

Meze: Záporná souřadnice sama helperu nevadí; neověřuje platformovou podporu historických měření.

## HCDEDUP-021 — Zkrácení každého dílu na sekundy

Vstup: claimSeconds za 0–500ms,500–1000ms a znovu 0–1000ms.

Odvození: Každý první díl zabere 500ms, ale celočíselné dělení 1000 vrací 0s. Třetí už nemá nic volného, také 0.

```json
{
  "expected": [
    0,
    0,
    0
  ],
  "actual": [
    0,
    0,
    0
  ]
}
```

Meze: Nejde o součet nezkrácených sekund: zaokrouhluje se návrat každého jednotlivého claimSeconds.

## HCDEDUP-022 — Sekundy a zlomek

Vstup: claimSeconds pro 0–1500ms a1500–2000ms.

Odvození: První nepokrytých 1500ms dává 1s, druhých 500ms dává 0s: [1,0].

```json
{
  "expected": [
    1,
    0
  ],
  "actual": [
    1,
    0
  ]
}
```

Meze: Zbytek milisekund se v návratech nepřenáší mezi voláními.

## HCDEDUP-023 — Prázdná priorita

Vstup: Prázdné orderBySourcePriority a map(source).

Odvození: Kopie prázdného seznamu a následná mapa jsou prázdné; výstup[].

```json
{
  "expected": [],
  "actual": []
}
```

Meze: Případ neporovnává referenční identitu prázdné kopie.

## HCDEDUP-024 — Priorita podle délky

Vstup: A10ms a B20ms, vstup A před B.

Odvození: Součtová délka B20>A10 je první řadicí klíč; mapovaný výstup [B,A].

```json
{
  "expected": [
    "B",
    "A"
  ],
  "actual": [
    "B",
    "A"
  ]
}
```

Meze: Nekontroluje další tie-break stupně, které mají samostatné případy.

## HCDEDUP-025 — Kopie a zachování vstupu

Vstup: input=[b,a], oba 10ms, vrácený sort seznam.

Odvození: Booleovská podmínka vyžaduje jinou list identitu, oba původní vstupní objekty na původních pozicích a A jako první výstupní objekt. To odpovídá kopii seznamu a řazení jeho referencí.

```json
{
  "expected": true,
  "actual": true
}
```

Meze: Test výslovně nekontroluje identitu každého výstupního prvku ani hlubokou neměnnost tagů.

## HCDEDUP-026 — Různé metriky ve stejném čase

Vstup: Dva body stejného A/času, metric hr a spo2.

Odvození: Různé metriky tvoří různé seen klíče, oba se zachovají; délka 2.

```json
{
  "expected": 2,
  "actual": 2
}
```

Meze: Při shodném čase se netvrdí konkrétní pořadí těchto dvou položek.

## HCDEDUP-027 — Instant přesná duplicita

Vstup: Dva body A/B se stejnou steps metrikou a časem, hodnoty 100/200.

Odvození: Řazení dá A před B, první steps|čas se uloží, druhý ne. Výstup [počet 1,source A,value 100].

```json
{
  "expected": [
    1,
    "A",
    100
  ],
  "actual": [
    1,
    "A",
    100.0
  ]
}
```

Meze: Raw actual 100.0 a oracle 100 jsou číselně rovny; projekce nesmí skrýt původní JSON typ.

## HCDEDUP-028 — Mikrosekundové rozlišení

Vstup: Explicitní bod A v base+1us,value 2 s metric default prázdný; factory A v base,value 1 má metric steps.

Odvození: Oba klíče se liší metrikou i mikročasem, takže zůstávají dvě položky a řazení podle from dává [1,2]. Původní očekávání i výsledek jsou platné.

```json
{
  "expected": [
    1,
    2
  ],
  "actual": [
    1.0,
    2.0
  ]
}
```

Meze: Původní úspěch028 sám NEIZOLUJE mikrosekundové rozlišení stejné metriky. Tuto chybějící větev teprve samostatně pokrývá nový037;028 se neopakoval.

## HCDEDUP-029 — Stejný okamžik s offsetem

Vstup: Původně A:12:00+02 s metric default prázdný proti B:10:00Z metric steps; R2 explicitně steps u obou.

Odvození: Původní časy jsou jeden UTC okamžik, ale původní dva metrické klíče správně dávají 2, proto původní failed není chyba zdroje. R2 sjednotil pouze význam metriky vstupu; now oba steps|1792836000000000, source A vyhraje a délka 1 odpovídá stejnému původnímu oracle.

```json
{
  "expected": 1,
  "actual": 1
}
```

Meze: Přijmout pouze /cases/0 z vysledky029-r2.json. Původní /cases/28 s actual 2/okfalse uchovat a nepřijmout. R2 skutečné id zůstalo HCDEDUP-029 bez přejmenování.

## HCDEDUP-030 — Původní objekt a tag

Vstup: Jeden factory vzorek s tag=Object a reference sample.

Odvození: dedupInstant vrací původní SourceSample; booleovský test vyžaduje identical výstupního singletonu se sample a stejného tagu.

```json
{
  "expected": true,
  "actual": true
}
```

Meze: Nedokládá neměnnost objektu tag ani jeho persistence.

## HCDEDUP-031 — Úplná sort remíza neslibuje hodnotu

Vstup: Dva A vzorky se shodným from 0,to 10,metric steps a value 100/200.

Odvození: Comparator je při plné shodě 0 a seen klíč je společný. Přípustný je jeden z původních vzorků s100 nebo 200; test záměrně nevybírá konkrétní hodnotu.

```json
{
  "expected": true,
  "actual": true
}
```

Meze: Žádný zaručený value tie-break, stabilita sortu nebo invariance při permutaci plných remíz.

## HCDEDUP-032 — Součet nemá metrický klíč

Vstup: A:[0,10)100 steps a B:[0,10)200 calories.

Odvození: Součet nepoužívá metric v coverage. Lexikálně první A zabere celý interval, B nic nepřidá, celkem 100.

```json
{
  "expected": 100,
  "actual": 100
}
```

Meze: Caller musí metriky pro součet oddělit; tento případ je důkaz místního chování, ne správnosti sloučení nesouměřitelných veličin.

## HCDEDUP-033 — Polootevřený konec

Vstup: A:[0,10)100 a B bod na 10ms,value 5.

Odvození: Polootevřený interval končí před 10ms; bod [10,11) je nepokrytý, tedy 100+5=105.

```json
{
  "expected": 105,
  "actual": 105
}
```

Meze: Týká se milisekundového sum helperu, ne podmínky recent/freshness jiné vrstvy.

## HCDEDUP-034 — Absolutní čas přes změnu offsetu

Vstup: DateTime.parse 2026-10-25 01:30+02 až 02:30+01, claimSeconds.

Odvození: Pevné offsety odpovídají 23:30Z předchozího dne a01:30Z daného dne, rozdíl 7200s.

```json
{
  "expected": 7200,
  "actual": 7200
}
```

Meze: Neověřuje pravidla zóny Europe/Prague, zařízení, lokální DST přechod nebo kalendářní den; vstup obsahuje explicitní offsety.

## HCDEDUP-035 — Podmilisekundový interval

Vstup: SourceSample from=base,to=base+900us,value 100.

Odvození: Oba epochové konce mají stejnou celočíselnou ms souřadnici; sum větev to<=from považuje vzorek za bod a přidá celou 100.

```json
{
  "expected": 100,
  "actual": 100
}
```

Meze: Pro součet neplatí mikrosekundová intervalová přesnost; instant helper má jiný klíč.

## HCDEDUP-036 — Známá nula

Vstup: Jediný nenulově dlouhý vzorek A s value 0.

Odvození: Vzorek projde, ale jeho příspěvek je 0 a konečný součet 0.

```json
{
  "expected": 0,
  "actual": 0
}
```

Meze: Numerická 0 sama nerozliší přítomný nulový vzorek od prázdného seznamu; existence je doložena pouze vstupem.

## HCDEDUP-037 — Stejná metrika a zdroj, dva různé mikročasy v témže ms

Vstup: Nový 037: stejný source A/metric steps, dva nulově dlouhé body na UTC base a base+1us; hodnoty 1/2 pro pozorování pořadí, vstup obrácený.

Odvození: Key-identita se liší pouze UTC mikročasem; oba seen klíče musí zůstat. Chronologický výstup [1,2] souhlasí s původně uloženým novým oracle.

```json
{
  "expected": [
    1,
    2
  ],
  "actual": [
    1.0,
    2.0
  ]
}
```

Meze: Jeden nový případ, žádný replay028. Dvě různé payload hodnoty identifikují pořadí, nejsou částí seen klíče. Neověřuje nativní přesnost skutečného zařízení.
