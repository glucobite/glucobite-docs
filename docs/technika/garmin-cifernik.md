# GlucoBite Face: přijatý rámec, stáří a vykreslení

[Uživatelský postup](../uzivatel/garmin-cifernik.md) · [64 definic](../reference/garmin/face.md) · [Sestavení](../instalace/garmin-cifernik.md) · [G1](garmin-complications-g1.md) · [Serverová řada a delta](garmin-cifernik-server.md)

Samostatná aplikace Face má šest zdrojových modulů a vlastní identitu watchface. Platí to pro verzi 0.2.1, kterou majitel hlásil na vívoactive 6 od 26. 10. 2026, i pro novější verzi 0.3.0, kterou projekt sestavil 17. 11. 2026 a majitel 18. 11. 2026 nahrál na tytéž hodinky; kód Face nemění. Manifest vyžaduje API 5.0, ComplicationSubscriber a SensorHistory, bez Communications/Background. Data bere přes soukromou komplikaci GB DATA publikovanou widgetem, nikoli přes sdílené Application.Storage nebo přímé API. Stejný podpis je podmínkou viditelnosti; jeho skutečné použití se v tomto běhu nezjišťovalo čtením klíčů. [Časová osa vydání](../zmeny/vydani.md) odděluje zdroj, artefakt a majitelovo hlášení instalace.

| Vlastník | Odpovědnost a návaznost |
|---|---|
| GlucoBiteFaceApp | Vytvoří hlavní view a systémové menu s delegátem. |
| FaceData | Najde komplikaci, čte poslední String, rozděluje G1 a udržuje RAM stav. |
| GlucoBiteFaceView | Při onUpdate přečte data a vykreslí plnou/C 3 variantu se současným časem. |
| FaceSettings | Čtyři vlastní storage klíče a cyklické volby menu. |
| FaceFields | Nativní hodnoty hodinek do volitelných polí; null znamená neznámé. |
| FaceDraw | Geometrie, fonty, vlastní čárka, šipka, ikony a barvy. |

```mermaid
flowchart LR
    S[Serverový current] --> W[Cache widgetu]
    W --> P[Background publikátor GB DATA]
    P --> D[FaceData: rámec G1]
    D --> V[FaceView: stáří a obraz]
    T[Čas hodinek] --> V
    N[Nativní údaje hodinek] --> F[FaceFields]
    F --> V
    M[FaceSettings] --> V
```

## Odběr a opakované čtení

`find` hledá první komplikaci přesným longLabel `GB DATA`. Uloží její ID, registruje callback a přihlásí aktualizace. `onCompl` pouze požádá o překreslení; vlastní `refresh` čte hodnotu znovu při každém onUpdate, takže není odkázaný jen na změnový callback. Frekvenci onUpdate tím ale vlastní kód negarantuje.

Omezení zotavení je konkrétní: `_id` se ukládá **před** registrací/odběrem. Výjimka v těchto dalších krocích jej nevrátí na null a návratová hodnota odběru se nekontroluje. Další find s nenulovým ID blok nepokusí znovu; obdobně chyba čtení nevyvolá automatické nové vyhledání. Statická reference proto neslibuje úplné zotavení po změně či odebrání komplikace. Nejde o nově reprodukovanou poruchu platformy.

## Rozpoznání rámce není úplná validace

Parser přijme `G1;X` jako odpárování; běžný rámec potřebuje nejméně 13 polí. Čtrnácté koncové pole čte jako bolusAt, bez něj nastaví null; další přebytečná pole ignoruje. Čísla v desetinách nepřevádí mezi jednotkami, prázdný řetězec je null a CSV zachovává i prázdné koncové pozice. Na konci běžného parseru vznikne ST_OK, i když některá čísla zůstávají neznámá. Není zde whitelist jednotky/trendu, délka 36, kladnost kroku, rozmezí epochových časů nebo fyziologická kontrola.

Změněný `_raw` se uloží ještě před parse. Při výjimce během převodu není zajištěné atomické nahrazení všech polí a identický text se znovu neparsuje. Při rozpoznaném špatném prefixu/X se změní stav, ale předchozí čísla zůstávají v RAM; view je za ne-OK branou nevydává za aktuální. Chování nativního toNumber pro každý chybný text se zde nevykonávalo.

## Dva různé časové údaje

<a id="stari"></a>
**CALC-GARMIN-FACE-AGE**: pro měření `age=max(0,now−measured)`, pro IOB `age=max(0,now−fetched)`. Chybějící čas je null. `level`: null→2; `age<=900`→0; `age<=3600`→1; jinak 2. Rovnosti 900/3600 jsou součástí nižšího stupně. Budoucí čas vlastní helper ořízne na stáří nula. View aplikuje hodnotu zvlášť na obě datové větve.

Čerstvé hlavní číslo používá osobní cílovou barvu, stale šedou; po 60 min číslo schová, ale starší křivka v platném časovém okně může zůstat tlumená. Šipka a delta vyžadují level 0 i přítomnou glykémii. IOB v plném view nezávisle používá čas stažení a po 60 min text neaktualni. Neodvozuje se od stáří dávky a nepřepočítává se lokální model úbytku inzulinu.

<a id="barvy"></a>
**CALC-GARMIN-FACE-RANGE**: chybějící glykémie tlumeně; `g<low` červeně; jinak `g>high` žlutě; ostatní zeleně. Rovnost s mezí je uvnitř. Bez meze není odpovídající větev a neexistuje zvláštní upozornění na chybějící cíl. Jde o zobrazení předaných preferencí, nikoli nový pevný hypo/hyper alarm.

## Škála a graf

<a id="format"></a>
**CALC-GARMIN-FACE-FORMAT**: glykémie, IOB, meze, delta a body řady jsou ve formátu G1 celé desetiny. `fmt10` rozliší jednotku pouze výskytem malého `mg`; pro mmol rozloží znaménko a desetiny s čárkou, pro mg dělí 10 na celé zobrazení. `fmtDec` vždy používá desetinu inzulinové jednotky. `fmtDelta` přidá plus pouze kladné hodnotě. Žádné z těchto helperů nepřepočítává CGM, trend, IOB nebo rozdíl mezi dvěma měřeními.

<a id="graf"></a>
**CALC-GARMIN-FACE-GRAPH**: okno W je 3600/10800 s, pravý okraj R=gx+gw−1, bod i má `t=start+i×step`, `x=R−(now−t)×gw/W`. Budoucí, null a levým okrajem vyloučené body přeruší návaznost. Svisle je interní rozsah 20..160, pro mg násobený 18; odpovídá 2..16 mmol/L nebo 36..288 mg/dL. Hodnota se na tuto osu ořízne a promítne lineárně; graf neautoranguje. Kreslí se spojnice sousedních platných bodů, bez doplňování nulových mezer.

Plná varianta navíc kreslí předané cílové pásmo, hodinovou mřížku, označení posledního platného bodu a čáru nyní. Šrafovaná poslední mezera používá stáří hlavního měření, nikoli detekci všech výpadků v CSV. Chybějící start/krok nevyrobí řadu; možnost 3 h nezmění serverový limit 200. Odvozené hraniční příklady v této kapitole jsou rozbor zdroje, nikoli vykonané Monkey C scénáře.

## Menu, nativní pole a C 3

`getSettingsView` vrací Menu 2/delegát; čtyři položky cyklí tři pole a délku grafu, výchozí tep/kroky/baterie/3 h. Get přijímá jen Number v rozsahu nabídky, jinak default; chybný uložený klíč sám neopravuje. Next polkne chybu zápisu a následný popisek znovu čte uložený stav. Volbu Prazdne view vynechá; chybějící nativní hodnotu zobrazí jako--. Přímé API v try není obecný důkaz odchytitelnosti všech native chyb.

C 3 vznikne jen při `_sleep && requiresBurnInProtection`. Face 0.2 zobrazuje větší čas/glykémii, čerstvou šipku, tenký graf, IOB, bolus a stáří; dál nemá deltu, datum nebo tři horní pole. Posun −3/0/+3 px v obou osách závisí na minutě modulo 3. [Přesné rozložení a společný řádek](garmin-bolus-hodinky.md#aod) rozlišují výběr fontu od záruky jeho vejití. Ochrana proti vypálení, nativní rozpočty a spotřeba nebyly nově provedené. View stále nemá delegát pro otevření widgetu dotykem na glykémii.

## Ověření a konkrétní meze

Dosavadní úplná reference zachovává všech **64 deklarací** šesti MC souborů Face. Verze 0.2.1 jejich kód nemění; doplňuje produkt vivoactive6 do manifestu a modelové tabulky sestavení. Ani verze 0.3.0 (sestavená 17. 11. 2026, u majitele od 18. 11. 2026) kód Face nemění: jeho manifest vyjmenovává 69 modelů (stejný seznam jako widget 1.31.0) a sedm modelů tabulky zůstává výchozí sadou `build-cifernik.ps1`; `-Model` přijme kterýkoli model manifestu a `-Vse` přeloží všechny. Zdrojový přezkum této delty nevykonal původní Python pojistky, Monkey C, SDK nebo hodinky. Projektová textová evidence uvádí widget **1.30.1** dne 25. října ve **20:33** a Face **0.2.1** ve **20:34**, vždy **7/7 modelů** včetně `vivoactive6`. To dokládá zaznamenané sestavení, nikoli nové nahrání do hodinek. Majitel 26. října hlásí instalaci widgetu 1.30.1 a Face 0.2.1 na vívoactive 6; samostatná fotografie Face v dokladu není. Starší dvojice 1.30.0 a 0.2.0 je hlášená na Venu Sq 2. [Společná matice vydání](../zmeny/vydani.md) odděluje tyto důkazy. Žádné nové PRG, klíče, SDK nebo zařízení se při dokumentování nečetly ani nespouštěly.

Nových 7/7 případů vykonalo přesná původní **Python tvrzení nad zdrojovým textem** widgetu 1.29.1 s původními helpery a zmrazenými soubory. Nevykonávaly Monkey C a netestovaly Face parser, numeriku, vykreslení, paměť, podpis, skutečný odběr nebo zařízení. Převzaté simulátorové údaje a projektové počty testů nejsou přičtené k těmto sedmi případům. Původní OOM testový soubor má 34 definic; tímto je popsáno/provedeno vybraných 7 testů a 6 helperů, zbylých 20 testů a helper _block_after čeká na samostatné převzetí.

[Předání a formátování bolusu](garmin-bolus-hodinky.md) doplňuje odlišný čas dávky, čerstvost odpovědi, čtrnácté pole G1 a podmíněnou mez mazání po 204. Tento přezkum nepřidává nový vykonaný Monkey C případ.
