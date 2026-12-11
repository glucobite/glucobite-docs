# Jak serverový report formátuje desetinná čísla

[Reporty](reporty.md) · [Vývojářská reference](../reference/backend/report-format-cisel.md) · [Skládání HTML](report-skladani.md) · [Uživatelské čtení reportu](../uzivatel/report-a-sdileni.md)

Serverový report převádí vybraná připravená čísla na český nebo anglický zobrazovací text. Vedle serverových interpolací existuje lokální formátovací role v interaktivních denních kartách. Nejde o změnu hodnoty, výpočtu, jednotky nebo klinického pravidla; platnost konkrétního sestavení a nasazení je oddělená v evidenci vydání.

## Tok hodnoty do textu

```mermaid
flowchart LR
  P[Producent v export_report.py] --> V[Číselná hodnota nebo připravený text]
  V --> R[_build_html]
  R --> F{Druh původního formátu}
  F -->|pevný počet míst| A[_cislo_cz_d73]
  F -->|pevný počet + znaménko| B[_cislo_cz_znam_be4]
  F -->|původně holé str(v)| C[_cislo_cz_raw_be4]
  F -->|hotový datový text| D[_text_cz_be4]
  A --> L[_carka_d89 podle ContextVar]
  B --> L
  C --> H[Viditelný HTML text]
  D --> H
  L --> H
```

`_s_jazykem_cisel_d89` nastaví kontext podle `locale` na dobu rendereru a stav vždy obnoví. Český kontext používá čárku, jiný tečku. Veřejná reportová cesta v současném zdroji stále vynucuje češtinu; anglická větev je implementovaná a staticky/testově sledovaná, ale tato kapitola ji nevydává za veřejně dostupnou funkci.

Druhá cesta vede přes překladový katalog a čárku zapíše už producent. Texty dat reportu, například popisy vzorců teplotní mapy, souvislostí nebo malých korekcí, skládá `export_report.py` přes `_tr` z klíčů `report.*`. Předpona `report.` patří (změna NAL-4, `c297cf509`) do [`DESETINNA_CARKA_PREFIXY`](../reference/backend/jazyk-reportu.md#symbol-5c6b82ec0178b978). Český [`Translator.__call__`](../reference/backend/jazyk-reportu.md#symbol-339d972b3862e474) proto obalí každou číselnou hodnotu, použije specifikaci šablony, například `{avg:.1f}` nebo `{r:.2f}`, a ve výsledku zamění tečku čárkou. Jazyk zde určuje překladač podle `_report_locale_var`, nikoli kontext rendereru; anglický překladač ponechá tečku. Hodnota předaná už jako hotový řetězec se nepřevádí. Meze pásma dodává do těchto textů `_mmol_d85`, který oddělovač podle jazyka zapíše sám. Číselná pole téže položky, například `avg_cgm`, zůstávají čísly.

## Proč není jeden univerzální helper

Původní šablona používala několik druhů interpolace. Pevný formát jako `.1f` nebo `+.2f` současně určuje zaokrouhlení a počet nul. Holé `{v}` naopak zachovává již připravený text hodnoty. Kdyby se všechny cesty nahradily jediným pevným formátem, změnilo by se zaokrouhlení nebo počet míst. Proto run2b rozlišuje:

- pevné číslo bez znaménka;
- pevné číslo se znaménkem;
- surovou jednotlivou hodnotu bez nového zaokrouhlení;
- hotový interní text, v němž se mění jen vyhovující desetinné podřetězce.

Toto rozdělení je důležité například pro AGP medián/IQR, TDD rozdíl, korelační interval, nadir, BMI nebo řetězec několika dávek. Jednotku vždy doplňuje caller; helper ji neodvozuje.

## České a anglické zobrazení

| Situace | Český kontext | Anglický kontext | Poznámka |
|---|---|---|---|
| pevně jedno místo, hodnota 7.85 | `7,8` | `7.8` | stejné zaokrouhlení jako dřívější `.1f` |
| znaménko, dvě místa, hodnota -0.456 | `-0,46` | `-0.46` | znaménko i počet míst zůstávají |
| surový float 7.7 | `7,7` | `7.7` | bez nového zaokrouhlení |
| surové celé číslo 7 | `7` | `7` | bez desetinného oddělovače |
| text `2.5 + 1.0 U` | `2,5 + 1,0 U` | beze změny | slova a jednotka se nepřekládají |

Formát procent, mmol/L, U, U/den, °C nebo koeficientu neurčuje sám helper. Znaménko může být pouze matematickým směrem; není automaticky hodnocením zlepšení. Stejně tak čárka neříká nic o kvalitě nebo úplnosti vstupních dat.

## Viditelný text versus strojová čísla

Zobrazovací text a strojová čísla se rozlišují i uvnitř JavaScriptu. Lokalizují se konkrétní textové callery; číselná data, CSS šířky a SVG/JavaScriptové souřadnice si ponechávají tečku. Text tooltipu nebo popisku osy je jiná vrstva než jeho datová hodnota. Přesná omezení testového textového filtru jsou uvedená níže.

`_text_cz_be4` navíc není globální filtr celého HTML. Používá se jen na vymezené interní popisy. Plošné nahrazení každého `číslice.tečka.číslice` by mohlo poškodit verzi, identifikátor nebo strojový fragment.

## Chybějící a zvláštní hodnoty

Nové helpery neustanovují jednotnou politiku pro `None`, `NaN` nebo nekonečno:

- pevné helpery volají `float` a neplatný typ může vyvolat výjimku;
- surový helper převádí přes `str`, takže `None`, `nan` nebo `inf` může zůstat textem;
- textový helper jiný než řetězcový vstup vrací beze změny;
- některé konkrétní sekce reportu provádějí vlastní kontrolu a zobrazí pomlčku nebo sekci skryjí.

Bez kontroly konkrétního calleru proto nelze tvrdit, že každý neplatný údaj skončí stejnou náhradou. Formátovací změna není validátorem dat.

## Skutečně změněné oblasti

<a id="soucasne-oblasti-formatovani"></a>

Formátování je poslední krok nad již připravenou hodnotou. Tabulka vymezuje skutečné callery; neprohlašuje všechny grafy nebo libovolný text reportu za převedené.

| Oblast | Způsob zobrazení a hranice |
|---|---|
| Tooltip hodinové teplotní mapy | Průměr přes `_cislo_cz_raw_be4`; nemění dostupnost buňky, počet měření nebo barevné brány. |
| Jazyková definice denní role `nc` | Česká větev mění první tečku, ostatní větev ponechá `String(v)`. Null a undefined jsou prázdný text. |
| Interaktivní denní profily | `nc` pro TIR, průměr, související bolus, anotaci dávky a osy CGM/IOB. CSS šířka a datové souřadnice zůstávají čísly. |
| Tooltip účinku léčby hypo | Gramy si ponechají dosavadní formát `g`, pak projdou raw helperem; nadir také. U exponentového řetězce se uplatní meze raw helperu. |
| Noční detail bolusu a hypa | Mění se jen text částky bolusu, nikoli časy, párování, limit nebo tvrzení o příčině. |
| Tooltip denního TIR čtverečku | Procento v `title` používá raw helper; barva, práh a priorita zůstávají stejné. |

Lokální role je úplně vysvětlena v [samostatném referenčním oddílu](../reference/backend/report-format-cisel.md#denni-karty-nc). Společný Chart.js skript se při `for_pdf=True` nevloží; to samo nevytváří PDF ani neprokazuje, že jsou odstraněné všechny ostatní skripty. Tento doplněk znovu nepřebírá celé dlouhé tělo rendereru nebo všechny datové producenty.


V těchto šesti změněných oblastech jsou změněny formátovací callery a lokální serializace textové funkce, nikoli dávkové vzorce nebo klinické prahy. Toto vymezení není novým přezkumem všech původních větví `_build_html` ani všech producentů v `export_report.py`.

Mezi backendem 1.52.0 a backendem 1.55.1 (nasazen 12. listopadu 2026) přibyl v rendereru jediný nový formátovací caller. Box korelace stravovacího okna (čas posledního jídla a noční glykémie) (RUN8 B4, `774dc9433`) doplní za souvislost `r` také 95% interval. Oba konce mají znaménko a dvě desetinná místa (`+.2f`), projdou `_carka_d89` a odděluje je středník, takže čárka zůstává jednoznačná. Pevná věta pro nejistý interval obsahuje „0,3“ přímo v textu; anglický katalog ji nahrazuje tvarem s tečkou. Šest oblastí v tabulce ani pomocné funkce se v tomto období nezměnily.

## Důkazní hranice a vydání

<a id="co-doklada-kontrola-cisel"></a>

Testy českého reportu kontrolují text po `_txt`: odstraní skripty a styly, tagy včetně atributů nahradí mezerou, rozbalí entity a sjednotí mezery. Český další filtr navíc odřízne literaturu a povolí vyjmenované tečkové tvary. Atributy `title` nejsou součástí takto získaného textu. Text uvnitř SVG prvku `<title>` se po odstranění značek může zachovat; to samo neověřuje zobrazení nápovědy v prohlížeči. Denní karty vzniklé až po vykonání JavaScriptu tento filtr nezachytí.

Anglická kontrola kromě existence tečky hledá i nepovolenou čárku mezi číslicemi. Tříčíselná skupina za čárkou je heuristicky povolená jako oddělovač tisíců; není to obecný parser čísel a nerozliší každý význam řetězce. Pomocník `_zbytky_en` vrací výřezy kolem nalezených shod, nikoli nové reportové hodnoty. Nové testové funkce vybírají nastavení a bohaté syntetické vstupy, zvlášť je popsána kontrola samotného vzoru. Žádný z těchto testů v tomto dokumentačním průchodu neběžel.

Čtyři nově doplněné testové jednotky jsou záměrně vysvětlené jako jedna reportová ověřovací skupina; nejsou produkčními funkcemi ani čtyřmi novými vlastnostmi aplikace.

| Testová jednotka | Vstup, postup a výsledek podle zdroje |
|---|---|
| `_zbytky_en(text: str)` | Najde shody EN čárkového vzoru a vrátí výřezy kolem nich; neprovádí render ani neopravuje text. |
| `test_anglicky_report_bez_desetinne_carky_2026_10_29(nastaveni)` | Parametrizuje existující nastavení, získá EN HTML přes fixture a ověří prázdný seznam shod po `_txt`. |
| `test_bohaty_anglicky_report_bez_desetinne_carky_2026_10_29(lo, hi)` | Použije bohatou syntetickou fixture pro dvě dvojice mezí a stejný textový filtr; neposuzuje graf po běhu JS. |
| `test_carka_en_vzor_tisice_ok_desetinna_chyba_2026_10_29()` | Zdroj očekává povolené tisícové skupiny a nalezené příklady `3,9` a `12,50`; není výsledkem zde vykonaného testu. |

Modelové příklady jsou pouze odvozené ze zdroje: `nc(null)` vrací prázdný text, česká role z `4.2` vytvoří `4,2`, nečeská `4.2`; celé číslo nedostane automaticky koncovou nulu. Osy nejprve používají původní `toFixed(1)`. Prázdný text není nula a zvláštní hodnoty nejsou tímto helperem klinicky posouzené. Zdrojově odvozené chování není screenshot nebo důkaz vykonání.

Projektové běhy, sestavení, instalace a nasazení mají vlastní časové a komponentní meze v [evidenci vydání](../zmeny/vydani.md). Starší úspěšné kontroly se zde neopakují ani nepočítají znovu jako důkaz současného rendereru.


Převod českého reportu na desetinnou čárku přišel s backendem **1.50.0** (nasazen 29. října 2026 v 15:21) a jeho rozšíření na další místa reportu, mimo jiné bolus, tooltip a denní karty, s **1.51.0** (nasazen 30. října ve 12:39). Backend **1.52.0** (30. října ve 20:35) kód reportu proti 1.51.0 neměnil. Run5 byl poprvé nasazen s backendem **1.53.0** (1. listopadu v 08:13) a jeho změny reportu převod desetinných čísel nemění. Backend **1.55.1** byl nasazen 12. listopadu 2026 v 07:31 (revize `d240ba394`; `docs/changelog/EVIDENCE-NASAZENI-SERVER.md`, řádek 96). Naposledy je doložen backend **1.56.0** od 18. listopadu 2026 v 09:33 (revize `1dae80729`, řádek 99); proti 1.55.1 se v něm změnily `report_html.py`, `export_report.py`, `cs.py` a `en.py` a tato stránka je znovu nepřezkoumala. Převod čísel se mezi 1.52.0 a 1.55.1 změnil dvakrát: backend 1.54.0 (změna NAL-4, `c297cf509`, nasazená 4. listopadu 2026) přidal čárku do českých textů `report.*` a backend 1.54.2 (6. listopadu) interval souvislosti stravovacího okna; obojí popisují oddíly výše. Pět reportových zdrojů (`report_html.py`, `export_report.py`, `i18n.py`, `cs.py` a `en.py`) se mezi 1.54.2 a 1.55.1 nezměnilo a na revizi `472c9978d` jsou shodné s `d240ba394`. Celá stránka je proti nim přezkoumaná ze zdroje. Nasazení není nový render reportu ani ověření všech jeho větví; současný výklad formátování má vlastní statické důkazy. [Evidence vydání](../zmeny/vydani.md) uvádí jednotlivá nasazení a jejich testové brány.