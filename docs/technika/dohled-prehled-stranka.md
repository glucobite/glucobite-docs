# Jak vzniká hlavní přehled dohledu

[Technická příručka](README.md) · [Návod správce](../dohled/prehled.md) · [Reference šablony](../reference/dohled/overview-stranka.md) · [Grafy](dohled-grafy.md)

Přehled spojuje infrastrukturu, účty, záznam rozhodnutí o soukromí, registry modelů, výpočty nanečisto a připravené karty personalizace. Části mají různý původ i stáří. Jedno obnovení stránky proto nepotvrzuje současnou platnost všech údajů. Vlastník: vývoj dohledu; [platnost vydání](../zmeny/vydani.md) odděluje zdrojový stav a nasazení.

## Datové odpovědi

| Odpověď | Použití |
|---|---|
| overview | Infrastruktura, účty, privacy a instrumentace |
| models | Stručné karty registru |
| shadow_aggregate, pevné 7d | Souhrn napříč uživateli a rapid podskupina |
| shadow_aggregate_history | Tři grafy overall/rapid pro zvolené okno |
| shadow_history | Dva grafy jednoho pozorovaného konta |
| shadow_comparison, pevné 60d | Podklady pro dvě sousední 7denní nebo 30denní okna |
| shadow, pevné 7d | Route načítá, současná šablona přímo nepoužívá |

Přepínač 7/30/90 dní mění historii, nikoli sedmidenní karty. Trend pro 90 dní není implementován: délka 0 jej přeskočí. Při poruše jednoho zdroje mohou ostatní části zůstat čitelné. Nezměněné HTML po změně sedmé odpovědi není měřením režie jejího načtení.

## Provoz a soukromí

Backend sestavuje celkový stav z databáze, migrací, plánovaných úloh a úložiště. API je v úspěšné odpovědi přímo ok; nápověda o /health nepopisuje tuto cestu. Backendová kontrola úložiště může provádět zkušební zápis, který při dokumentaci spuštěn nebyl. Šablona přijímá stav služby jako řetězec nebo mapping se state. Úspěšná smyčka úlohy nedokládá čerstvá data jednotlivé integrace.

Počty účtů nejsou počty dnešních přihlášení, aktivních senzorů ani shadow uživatelů. Privacy karty jsou uvnitř účtové sekce a bez pravdivých accounts nevzniknou. Režim k_suppression se zobrazuje z dat; samotné označení anonymizace nezaručuje nepřiřaditelnost údaje za jediného člověka.

Privacy.review required ukáže požadavek znovu zvážit rozhodnutí vždy, také při lokálně nenastaveném potvrzení. Backendový review_confirmed_for se pro zobrazení potvrzení použije jen při pravdivém DASHBOARD_PRIVACY_REVIEW_CONFIRMED. S oběma podklady jde o překročení potvrzeného rozsahu; s pouhým backendovým rozsahem o dalšího pacienta a nenastavenou konfiguraci; bez rozsahu zůstane starší znění o druhém člověku. Not_required s oběma podklady a více než jedním pacientem vytvoří tichou potvrzující poznámku. S pouhým backendovým potvrzením místo ní ukáže Potvrzení rozhodnutí o soukromí nenastaveno. Unknown nadále přizná nezjištěný počet.

Tento panel je **úmyslně oddělen od provozního pruhu**: nemá status-badge ani data-alert-state a backend jej nezahrnuje do overall. Červený požadavek na nové posouzení tak může být vedle zeleného technického provozu. Neznamená poruchu serveru ani odeslaný webhook; správce čte oba údaje. Šablona neprovádí právní posouzení a rozsah pro dva pacienty není obecný limit jiné instalace.

Datum potvrzení se pouze formátuje. Třídílný řetězec se převádí na den, měsíc a rok bez kalendářové validace; vadný syntetický vstup může ukázat den/měsíc 0. Zdroj dodává také počet a referenci; její zobrazení není nové schválení.

## Modely a metriky nanečisto

Modelové karty přebírají klíč, bránu, verdikt, deployment a serving_approved včetně False. Při neprázdných datech mohou být viditelné i se stale. Přítomnost modelu neznamená schválenou účast na návrhu dávky.

Shadow agregát má přísnější bránu: suppressed/cohort_below_k, potom no_rows_in_window, potom ok s daty. Důvod no_rows má přednost i před unknown. Stale s daty metriky skryje; zůstane stav zdroje a společné unavailable nepřidá další prázdný panel.

Počty a metriky jsou převzaté. MAE má mmol/L, pokrytí procenta, latence ms. Celková IQR se může zobrazit jako [1.0, 2.0], rapid IQR přes makro jako 1–1.5. Rozdílný formát není jiná jednotka ani výpočet. Single_subject přichází z backendu a mění popisky na hodnoty jednoho člověka. Rozbalení detailu opakuje celkovou MAE/IQR a přidá počet přispívajících uživatelů; nejde o nezávislé měření.

Rapid ok ukáže MAE, IQR, coverage, p50/p95 a definition_version. Následují suppressed, unknown, no_rows a fallback neotagovaných řádků. Unknown má přednost před no_rows; stale může skončit obecným textem o chybějících značkách. Šablona rapid flag nedopočítává. Statická zmínka o A-v2 experimentu není nová klinická validace; [katalog metrik](../dohled/metriky-modelu.md) uvádí výpočty a jejich meze.

## Historie a trend

Obě historie vytvoří graf jen při ok a neprázdné řadě. Explicitní None nebo unknown mají chybový text. Ostatní stavy včetně stale/suppressed s body používají Zatím žádné historické body nebo Zatím málo historických dat. Text proto **nedokládá, že je řada prázdná**; rozhoduje také stav odpovědi.

Agregovaná historie předává přes tojson celá data, historie jednoho konta a srovnání pouze series. Chybějící dny, jednotky, render a export řeší [charts.js](dohled-grafy.md). Canvas v HTML nedokládá načtenou grafickou knihovnu ani správné pixely.

Čtyři trendové karty zůstávají vždy. Dostupnost a pokrytí preferují vyšší hodnotu, MAE a latence nižší. Bez podkladů zůstane nedostatek předchozího okna. [Browserový výpočet](dohled-prohlizec.md) porovnává průměry dostupných konečných hodnot bez požadavku na všechny dny. Barva ani šipka nejsou klinické schválení.

## Klinické souhrny a připravené karty

Privacy.clinical_cards je jiný údaj než privacy.review. Suppressed v obálce, důvodu nebo poli vytvoří panel nevydaných dat. Explicitní None/unknown vytvoří Nevíme, kolik je účtů. Chybějící Jinja Undefined tímto testem neprojde a zvláštní panel nevznikne; obecná chyba zdroje může být vidět jinde.

Readiness, per_user_models a training_queue umí přijmout True nebo kladný počet. Číselný řetězec, nula, záporná či chybějící hodnota jsou neaktivní. Současné get_overview poskytuje všem třem False. Stav not_started sám nevytváří varování platformy; liší se od not_instrumented, tedy chybějícího měření. Žádná karta nezapíná model ani tréninkovou frontu.

## Ověření a meze

Původní overview s base/macros prošla 108 kontrolami syntetických odpovědí; 20 logických jednotek má významovou referenci. Prověřeny jsou větve, priority důvodů, chybějící hodnoty, grafy, okna, escapování a popisky jediné osoby.

Nebylo provedeno živé volání, čtení skutečných účtů, test úložiště, browserové pixely ani klinické/právní převzetí. Syntetické aktivní karty nepotvrzují dostupnou personalizaci. Časová osa a přesné otisky zdrojů jsou v pracovní evidenci.
