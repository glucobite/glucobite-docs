# Jak se přijatá korekce přiřadí dávce z pera

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/korekce.md) · [Úplná mobilní reference](../reference/mobile/korekce.md) · [Příjem inzulinu](../api/insulin.md)

Vlastník: mobilní korekce a import pera. Platnost: současný zdrojový [snímek](../zmeny/vydani.md), včetně změny U2-4. Změna je zahrnuta v APK 1.25.1+35, jehož instalace je doložena 8. října; samostatné ověření všech korekčních větví na telefonu z tohoto záznamu neplyne. Ověření: celé dva moduly přečteny, 65 izolovaných kontrol původních pomocníků; widget, skutečné preference, NFC, HTTP a klinické použití tím ověřeny nejsou.

Přijetí návrhu, záznam skutečně podané dávky a jejich přiřazení jsou tři odlišné události. Tento mechanismus propojuje již přijatou korekci s novým záznamem z pera. Nemění dávkový vzorec a neovládá podání inzulinu.

## Přijetí návrhu a čekající token

`potvrditKorekci` zachytí čas stisku před čekáním na `confirmDose`. Po úspěšné revalidaci a přijetí kontroluje, že Cubit a stránka stále platí. Má-li odpověď ID, načte preference a uloží čtyři údaje:

| Klíč | Význam |
|---|---|
| `pending_bolus_suggestion_id` | ID přijatého návrhu; společný klíč s návrhem jídla. |
| `pending_bolus_suggestion_ts` | Čas stisku v milisekundách od epochy. |
| `pending_bolus_suggestion_druh` | Hodnota `korekce`. |
| `pending_bolus_suggestion_druh_id` | ID návrhu, pro který platí tato značka druhu. |

Zápis probíhá v pořadí druh → ID druhu → čas → společné ID. Předčasné přerušení před posledním krokem tak nepřejmenuje původní token jídla na novou korekci. Nejde o transakci čtyř klíčů. Výjimka vede k `zapamatovano=false`; jednotlivé návratové hodnoty `bool` z ukládacích metod se nekontrolují. Hláška proto sama není ověřením trvalého uložení na zařízení.

Při úspěchu stránka provede `pop` a přes předem získaný messenger zobrazí osmivteřinové **Zapamatováno** s akcí **Zrušit**. Pokud zápis vyhodnotí jako neúspěšný nebo chybí ID, přesměruje na ruční záznam `insulin-entry`. Když mezitím přestala platit stránka, pomocník vrátí `null`; dřívější serverové přijetí tím neodvolá. Pokud stránka přestane platit až při ukládání, již vykonaný zápis také nevrací zpět.

`KorekceToken.nacti` vyžaduje shodné ID a ID druhu, rozpoznaný druh a kladný čas. Nesprávný typ údaje zachytí, zaloguje a vrátí `null`. Nezavádí vlastní limit stáří: pozdní sken má stále možnost nalézt dávku, která byla podána včas. Nový návrh jídla přepíše společné ID, a pokud se liší od ID druhu, stará značka už nevytváří korekční token.

## Výběr dávky

Označme čas stisku `t`. Kandidát musí splnit všechny podmínky:

1. Byl **nově vložen právě tímto skenem**, nikoli pouze znovu nalezen jako duplicita.
2. Má typ `rapid` a množství větší než nula.
3. Jeho čas z pera leží v uzavřeném intervalu **[t − 2 minuty; t + 10 minut]**.
4. Jeho idempotentní klíč není mezi novými záznamy, které právě označilo pravidlo prostřiku.

Z kandidátů se vybere nejstarší čas, i kdyby pořadí skenu bylo opačné. Helper neporovnává množství s přijatým návrhem a neobsahuje druhý řadicí klíč pro shodné časy. Nepřidává vlastní filtr konkrétního pera; pracuje s dávkami předanými aktuálním importem.

Rezerva dvou minut, desetiminutové okno a výběr prvního záznamu jsou pravidla GlucoBite pro přiřazení. Nejsou odvozena z inzulinové farmakokinetiky ani důkazem, že vybraná dávka byla skutečně korekcí. Neoznačený prostřik zůstává kandidátem; zvláště při vypnutém automatickém pravidle jej tento mechanismus sám nepozná.

Čas **skenu** neurčuje příslušnost dávky. I sken po dvou hodinách může vybrat novou dávku s časem `t + 5 minut`. Pokud žádný kandidát není, rozhoduje aktuální čas: přesně v `t + 10 minut` ještě čeká, až přísně později token odstraní a vrátí `oknoProslo`. Bez dalšího skenu se samotným uběhnutím deseti minut žádná hláška ani automatické smazání nespouští.

## Místní odkaz, synchronizace a skutečné množství

NFC průchod nejdříve načte korekční token, importuje dávky bez obecného jídelního ID a vyhodnotí prostřiky. Potom volá `priraditKorekciPoSkenu`, teprve následně sám spouští synchronizaci nových dávek. Obecné potvrzení součtu celého skenu pro tuto korekční větev přeskočí.

`InsulinDoseDao.nastavitNavrhNoveDavce` mění jen řádek se stejným idempotentním klíčem, který není smazaný, má stav `pending`, nemá `serverId` a ještě nemá `bolusSuggestionId`. Nastaví odkaz a místní čas změny. Podmínka je SQL `IS NULL`: číselná nula v `serverId` ji nesplňuje.

Po pokusu o zápis se token spotřebuje. Druhé potvrzení `/confirm` běží na pozadí s ID návrhu a množstvím **jediné vybrané dávky**, bez revalidačních polí pro přijetí návrhu. Například při vybraných 2 U a další dávce 3 U posílá 2 U, nikoli 5 U. Běžný přenos dávky a toto dodatečné potvrzení jsou oddělené cesty.

| Poruchový stav | Skutečné chování |
|---|---|
| DAO vyhodí výjimku | Helper ji předá volajícímu; token se v této cestě ještě nespotřeboval. NFC obsluha chybu zaloguje a pokračuje dalšími kroky importu. |
| DAO změní nula řádků | Pouze debug log; token se přesto smaže, potvrzení se zkusí odeslat a vrací se `prirazeno`. Hláška „přiřazena“ proto sama nepotvrzuje uložený odkaz. |
| Síťové potvrzení selže | Zachytí se i synchronní výjimka callbacku. Jen se zaloguje; token se neobnoví, tento helper nezaloží vlastní trvalou frontu a stav zůstane `prirazeno`. |
| Novější token přepsal společné ID | Rušení starého tokenu zachová nové ID a jeho čas, případně uklidí starou značku druhu. |

Pořadí „před syncem“ omezuje souběh v tomto jednom průchodu, ale nezamyká periodickou synchronizaci. Guard DAO může tedy správně odmítnout změnu řádku, který mezitím odešel; současná hláška tento rozdíl nevyjadřuje. Popsané chybové větve jsou doložené izolovanou kontrolou, nikoli tvrzením o konkrétní produkční události.

## Zrušení, účet a ruční zadání

**Zrušit** smaže místní čekání pro odpovídající ID, serverový přijatý návrh zůstává. Přepnutí účtu v `AccountSwitchCleanup` odstraňuje všechny čtyři společné klíče, tedy také případné čekání jídla předchozího účtu. Jednotlivá odstranění nejsou atomická a nejsou náhradou zámku proti veškerému souběhu.

Ruční záznam používá samostatnou zachovanou větev: čte společné ID/čas a hodnotí **30 minut podle okamžiku ukládání**, nikoli korekční okno času dávky z pera. Nezkoumá značku druhu. Po příliš pozdním ručním potvrzení odstraní společné ID/čas; tím může skončit i možnost následného pozdního skenu k této korekci. Přesný rozdíl je součást kompatibilního chování, nikoli další varianta desetiminutového pravidla.

## Důkazy a další kontrola

65 kontrol pokrylo hranice včetně mikrosekund, chybějící a špatně typované preference, pořadí zápisů a jejich přerušení, přepsání jídlem, zrušení, prostřik, nulové/záporné množství a NaN, pozdní sken, nulový či chybový zápis odkazu, obě podoby chyby potvrzení a zánik stránky. Paměťový adaptér výslovně nahrazuje SharedPreferences, DAO, Cubit a dávkové nosiče; nevydává se za test Android úložiště.

Telefonní přejímka potřebuje syntetickou korekci, následný sken s jedním prostřikem a dvěma dávkami, pozdní sken, zrušení a přepnutí účtu. Při úspěchu je nutné odděleně ověřit místní řádek, jeho serverový odkaz a přijaté skutečné množství, ne pouze text krátké hlášky.
