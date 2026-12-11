# Export reportu — zobrazení, rozhodnutí a platnost

[Medicínská a matematická příručka](README.md) · [Uživatelský postup](../uzivatel/report-a-sdileni.md) · [Exportní obrazovka](../reference/mobile/export-obrazovka.md) · [Vydané odkazy](../reference/mobile/vydane-odkazy.md) · [Nepoužívané zdroje](../reference/mobile/report-nepouzivane-zdroje.md)

Karty popisují současné vlastní rozhodovací a zobrazovací větve telefonu, přečtené 24. října 2026. Barva úplnosti, číslo průběhu a potvrzení jednotlivého kroku nejsou klinickým hodnocením reportu. V tomto bloku se neprováděl Flutter průchod, skutečný síťový požadavek, vydání veřejného odkazu, export souboru nebo sdílení příjemci. Dřívější izolované kontroly příslušných služeb zůstávají ve svém původním rozsahu a nejsou přičítány jako nové telefonní testy.

## Přehled

| Karta | Co vysvětluje |
|---|---|
| [Náhled](#calc-export-preview-state) | Barva 70 %, zaokrouhlení a nulové dny. |
| [Animovaný průběh](#calc-export-pseudoprogress) | Procenta od časovače a rozdíl skutečné odpovědi. |
| [Stav odkazu](#calc-export-link-state) | Zbývající čas, dostupné akce a význam potvrzení. |
| [Volba zdrojů](#calc-export-unused-sources-decision) | Zahrnout, vynechat nebo zrušit jen tento export. |

<a id="calc-export-preview-state"></a>
## CALC-EXPORT-PREVIEW-STATE — barva a chybějící dny

**Účel a implementace:** `_ExportPageState.build`, stav `_previewRequested/_loading/_error/_preview` a datová odpověď ReportData. Vstupy: skutečný `completenessPct`, `validDays`, `periodDays` a seznam upozornění. Výstup: náhled, barva ikony, upozornění nebo chyba.

Otevření stránky samo nespouští náhled. Zvolený rozsah je 14, 30 nebo 90 dní; výchozí 14. Změna rozsahu dosavadní náhled zahodí a připraví nové explicitní načtení. Stavový výběr rozlišuje ještě nevyžádaný náhled, načítání, chybu a dostupný náhled.

Zelená ikona má podmínku **raw completenessPct >= 70**; jinak je oranžová. Vypsané procento se formátuje bez desetinných míst. Zdrojový hraniční příklad: raw 69,6 by se vypsalo jako 70 %, ale ikona zůstává oranžová; raw 70 má zelenou ikonu. Barva se nepočítá z již zaokrouhleného textu.

`validDays == 0` přidá zvláštní varovnou kartu. Vygenerovat report však tato podmínka sama nezablokuje: tlačítko je v dostupném náhledu i po nulovém počtu dnů. Nula zde označuje pole dostupnosti dat, nikoli naměřenou nulovou glykémii. Výpis dalších CGM ukazatelů a upozornění je třeba číst v tomto kontextu.

**Zdroj a odůvodnění:** vlastní UI práh a formátování; výpočet podkladové úplnosti je samostatné [reportové pravidlo](../technika/report-souhrnne-ukazatele.md). Klinické odůvodnění zelené hranice 70 % pro GlucoBite nebylo doloženo. Zelená barva nepotvrzuje úplnou historii jídel a dávek nebo klinickou správnost zprávy.

**Ověření:** současné podmínky a volající jsou přezkoumané podle kódu. Uvedené hraniční příklady jsou nevykonaný zdrojový rozbor, nikoli nové widgetové nebo klinické případy.

<a id="calc-export-pseudoprogress"></a>
## CALC-EXPORT-PSEUDOPROGRESS — procenta řízená časovačem

**Účel a implementace:** `_PreviewLoadingWidgetState` a `_ReportProgressWidgetState`. Vstupem je počet skutečně vykonaných timer callbacků, nikoli počet zpracovaných dat nebo serverová fáze. Výstupem je UI procento a slovní popisek.

| Větev | Časovač a přírůstek | Horní mez | Slovní fáze |
|---|---|---|---|
| Náhled | Každých deklarovaných 400 ms přičíst 0,02. | 0,95 | Šest předem připravených popisků. |
| Vytváření | Každých deklarovaných 500 ms přičíst 0,015. | 0,95 | Sedm předem připravených popisků. |

V obou případech začíná p=0 a každý přijatý callback používá `p = clamp(p + přírůstek, 0, 0.95)` v Double aritmetice. Text procent je `(p*100).toInt()`. Index popisku je `floor(p*početFází)`, oříznutý do rozsahu seznamu. Nejde o zpětnou vazbu skutečného serverového výpočtu.

Zdrojový příklad prvního callbacku dává u náhledu 2 % a u vytváření 1 % kvůli převodu 1,5 na celé číslo. Tyto dva lokální ukazatele nedosáhnou samy 100 %; při dokončení požadavku se mění obsluhovaný stav. Timer může být plánován se zpožděním a postup navíc závisí na připojeném widgetu. Z deklarované periody nelze odvozovat garantovanou dobu úkonu.

Příprava údajů o období a nepoužívaných zdrojích má zvláštní `_preparingExport`, který není totéž jako spuštěné generování. Text „Generování HTML reportu“ v časové animaci neprokazuje, že tato serverová fáze už probíhá. Skutečný veřejný HTML report může při pozdějším otevření mít vlastní čekací mechanismus.

**Zdroj a odůvodnění:** vlastní prezentační animace, bez klinického významu. **Ověření:** zdrojový přezkum timerů, zaokrouhlení a výběru fáze; žádný nový timer/widget/zařízení test ani ověřená latence serveru.

<a id="calc-export-link-state"></a>
## CALC-EXPORT-LINK-STATE — stav, čas a potvrzení odvolání

**Účel a implementace:** `VydanyOdkaz.jdeSdilet`, `jdeZneplatnit`, `zbyva`, `VydaneOdkazyPage._karta/_zneplatni/_nacti` a exportní `_popisPlatnosti`. Vstupem jsou serverový stav, datum expirace, místně dostupné URL, hodiny telefonu a odpovědi požadavků.

| Akce nebo údaj | Současné pravidlo telefonu |
|---|---|
| Sdílet v seznamu | URL není null a serverový stav je aktivní. |
| Zneplatnit | Stav je aktivní nebo neznámý. Chybějící URL tomu samo nebrání. |
| Vypršel nebo zneplatněn | Tyto dvě akce se podle uvedených getterů nenabízejí. |
| Zbývající čas | Expirace minus DateTime.now; záporný rozdíl se nahradí nulovou dobou. |
| Chybějící expirace | Neznámý zbývající čas; nedosadí se pevná doba platnosti. |
| Potvrzení odvolání | Teprve true z dialogu spustí POST; Zpět, zavření či Nechat platný ne. |

Stav v kartě je údaj z posledního načtení, zbývající čas se odvozuje také z hodin telefonu. Telefon nepřeklasifikuje serverový aktivní stav jen podle tohoto lokálního odpočtu. Záporná doba oříznutá na nulu tudíž sama není novou serverovou odpovědí o platnosti.

Nabídka právě vytvořeného reportu používá jiný formátovací helper: při datu v minulosti napíše „Odkaz už vypršel“, při chybějícím nebo nečitelném datu omezenou neznámou platnost. Jde o výpočet podle hodin telefonu, ne nové ověření tokenu. Obě zobrazení volí dny při alespoň 48 zbývajících hodinách, hodiny od jedné hodiny a jinak minuty. Hranice 48 hodin zde určuje jednotku popisku; sama nenastavuje dobu platnosti odkazu na serveru.

Po úspěšném POST se aplikace pokusí znovu načíst seznam. `_nacti` si chybu zachytává do svého UI stavu, takže volající může následně ukázat „Odkaz byl zneplatněn.“ vedle chyby obnovení. Opačně ztráta odpovědi po přijetí serverem může vést k náhradnímu textu tvrdícímu „platí dál“. Tento text sám nedokládá serverový stav; pro rozhodnutí je třeba nové úspěšné načtení. Jde o již evidované omezení, ne o nově pozorovaný síťový incident.

Také nulový počet otevření nebo prázdný seznam mohou vzniknout při chybějících či vadných metadatech, která repository převádí na nulu nebo prázdné pole. Nesmějí se automaticky vykládat jako nezávisle potvrzená nulová historie. Počet evidovaných vydání HTML odpovědi navíc nepočítá unikátní osoby ani nepotvrzuje přečtení lékařem.

**Zdroj a odůvodnění:** vlastní model a UI, bez nového právního nebo klinického závěru. **Ověření:** aktuální zdroj znovu přečtený; dřívější RAM důkazy chybových větví nebyly přehrány a nejsou vydávány za skutečné odvolání serverového tokenu.

<a id="calc-export-unused-sources-decision"></a>
## CALC-EXPORT-UNUSED-SOURCES-DECISION — jednorázová volba vstupů

**Účel a implementace:** `fetchUnusedSourcesWithDataFailOpen`, parser seznamu, `shouldAskAboutUnusedSources`, dialog, `buildGenerateBodyForDecision` a `_generateReport`. Vstupem je seznam dotčených zdrojů a výslovné rozhodnutí. Výstupem je pokračování, zastavení nebo tělo jednoho požadavku.

| Stav nebo volba | Následek |
|---|---|
| Přípravný seznam prázdný | Dialog se neukáže, pokračuje výchozí zahrnutí. |
| Chyba přípravy či parsování zachycená ve fetch helperu | Prázdný seznam, tedy stejné pokračování; absence dialogu není potvrzená absence těchto dat. |
| Zahrnout | Zachovat data; `exclude_sources` se nepřidá. |
| Vynechat | Poslat všechny klíče položek seznamu v `exclude_sources`. Nevybírá se zvlášť každý řádek. |
| Systémové Zpět bez volby | null se přeloží na cancelled; současný caller generování ukončí před POST. |
| Klepnutí mimo tento dialog | `barrierDismissible=false`, samo dialog nezavře. |

Přípravný dotaz má receive timeout i vnější Future timeout se stejnou výchozí hodnotou šest sekund. To není nastavení celého reportového výpočtu. Každý zobrazený zdroj má serverový popisek a počet dnů s daty. Pole intent se ve vlastním dialogu nevypisuje.

Povinné pole těla `sharing_acknowledged` pochází z předchozího potvrzení konkrétního veřejného odkazu. Neprázdná známá verze aplikace může přidat `sharing_ack_client`; při neznámé se nevymýšlí náhrada. Helper sestavení těla sám neblokuje cancelled, chová se pak jako větev bez vynechání. Zastavení při cancelled je proto důležitou samostatnou větví skutečného calleru.

**Příklady podle kódu:** pro seznam klíčů oura a garmin posílá Vynechat oba klíče, Zahrnout žádné exclude pole. Zrušení neodešle generate. Chyba dotazu se od těchto vědomých voleb liší: bez doplňující otázky pokračuje zahrnutí. Volba nemění trvalý záměr, připojení, historii ani jiný reportový odkaz.

**Zdroj a odůvodnění:** vlastní pravidlo výběru dat pro jeden export. Nejde o klinickou klasifikaci hodnot ani úplné posouzení ochrany údajů. **Ověření:** zdrojový přezkum aktuálního helperu, dialogu a calleru; žádný nový síťový požadavek, veřejný token, skutečné potvrzení nebo klinický test.
