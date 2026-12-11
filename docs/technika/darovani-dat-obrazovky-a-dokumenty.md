# Stavové obrazovky darování a dokumentový prohlížeč

[Uživatelský průchod](../uzivatel/darovani-stav-a-dokumenty.md) · [Celý mobilní tok](darovani-dat-mobil.md) · [Core modely a HTTP](darovani-dat-mobil-core.md) · [Stavová reference](../reference/mobile/darovani-dat-stranka.md) · [Textové komponenty](../reference/mobile/darovani-dat-komponenty.md) · [Dokumenty a renderer](../reference/mobile/darovani-dat-dokumenty.md) · [Matice vydání](../zmeny/vydani.md)

Celé čtyři zdroje mají 114 definic (76 zachovaných identit a 38 nových), 32 doplňkových polí (14 zachovaných a 18 nových) a 56 samostatně vysvětlených callback rolí. Počty funkcí nezahrnují pole podruhé. Aktuální zdroj je oddělen od nasazení, instalace APK, HTTP odpovědi a potvrzení převzetí. Příklady jsou pouze [neprovedená očekávání](darovani-dat-obrazovky-priklady.md).

## Hranice vrstev

GoRoute `/donation` vytváří DarovaniPage. BlocProvider.create spustí nacti bez await; BlocProvider zpřístupní Cubit podstromu _DarovaniView. Editor sdílí existující Cubit přes BlocProvider.value. Dokumenty se otevírají samostatným MaterialPageRoute s injektovaným api.getDocuments, bez nové GoRoute a bez vlastní obcházející autentizace.

UI pouze předává akce; skutečný HTTP, ukládání souboru, securestore a _akce guard patří do core kontraktu. Obrazovky neprovádějí klinický výpočet, nevytvářejí výzkumný model a nekontrolují kryptografické tvrzení dialogového textu. Pseudonymizace ani připojený kontakt nejsou zárukou anonymity.

## Stav, schopnosti a dostupnost tlačítek

Nedostupnost předchází enabled v nadpisu. První spinner vyžaduje nacitani a null status; opětovná obnova se starým statusem ponechá obsah. Chyba hlavního statusu ukáže chybovou stránku. Chyba seznamu v Cubitu naopak může zůstat skrytá za prázdným seznamem; původní FIND-D3-800 je stejná identita.

| Akce | Konkrétní podmínka UI |
|---|---|
| Dokumenty, horní Obnovit | Bez available/pracuje brány; chyby vlastního požadavku řeší jejich tok. |
| Zapnout | !enabled, available a !busy; navigace do průvodce. |
| Vytvořit teď | enabled, available a !busy; pouze požadavek stavby. |
| Změnit nastavení | enabled a !busy; starý snapshot statusu. |
| Pauza | enabled a !busy; nevyžaduje available, přepínač má literal true. |
| Odvolat | enabled nebo známá identita/souhlas, !busy; nevyžaduje available. |
| Zobrazit kód | kodVTelefonu; není bráněno busy a pozdější read může selhat. |

Pomocné schránkové texty nejsou úplný stavový automat: auto indikátor vyžaduje available&&enabled&&configured, známé false ukáže nenastavení a null ukáže neznámou podporu jen při některém ready balíčku. Nullable capability je jiná osa než explicitní false preference.

## Karta a mez sent → download

Wrap akcí existuje jen pro ready/sent/failed. Od commitu `f438c1f66` (13. 11. 2026; obsahují ho vydaná APK od 1.46.1+61, zdroj `e0aa438f1`) řídí share jeKeStazeni, které je true jen pro ready, a preview totéž bez revocation; send navíc potřebuje nakonfigurovanou schránku, ready a !jeOdeslan. Delete se u sent neukáže. Datová sent karta místo tlačítek přidá řádek f9BalicekOdeslanNaServeruNeni (balíček je ve schránce výzkumu a ze serveru se po odeslání smazal); odeslaná odvolací zpráva ho nemá a její Wrap zůstane bez tlačítek. Okraje období převádí `_datumObdobi` na místní datum bez času. Starší APK 1.46.0+60 (`2aef011b2`) má dřívější stav: jeKeStazeni povolí ready i sent a delete je dostupné i pro sent. Chybějící ID se odmítá až v Cubitu.

Současný serverový router zpřístupňuje download i preview pouze při ready a jinak vrací 410 před čtením. Odeslání po serverovém commit značky sent zkouší uklidit podklady; návratové bool úklidu se neověřují. Mobilní sent nabídka a skutečná serverová dostupnost se proto rozcházejí i tehdy, když fyzické bajty zůstaly. Jde o jedinou společnou identitu **FINDING-DONATION-SENT-DOWNLOAD**, sdílenou s root20/core113 přezkumem. Od `f438c1f66` mobilní karta u sent download ani preview nenabízí, takže rozpor v repozitáři i ve vydaných APK od 1.46.1+61 mizí; ve starším APK 1.46.0+60 trvá.

Data před send vyžadují potvrzovací dialog; revocation z karty používá jiný endpoint bez ID a tento další dialog přeskočí. textOdeslani krom already_sent volí pozitivní větu také při neznámém stavu; revokační text bere nenull vnořený DTO. To je existující **FINDING-DONATION-MOBILE-SEND-RESPONSE**, nikoli nový nález UI. Odeslat nezaručuje import u příjemce.

## Odvolací dialog a editor

Rodič zachytí schránku před revoke a následnou obnovou. Výsledkový dialog zůstává Stateless nad původním DTO. Ready zpráva dovolí share a případně send; jinak se ukáže ruční donor/kód s ? náhradou. Error po této akci automaticky nepřepne na ruční údaje. Po send může původní ready snapshot stále nabízet share, který server odmítne. Tlačítka dialogu nemají vlastní busy rebuild; guard _akce odmítá souběh až v Cubitu.

Editor inicializuje late lokální hodnoty ze statusu, bez didUpdateWidget. Kontakt/domácnost jsou viditelné pouze při nenull capability, staré uložené true se zachová. Save vyžaduje aspoň jednu true kategorii a emailOk pro viditelný zapnutý kontakt. Helper pouze testuje formát; server může mít jinou validaci. Vstupní _ulozit nemá vlastní try/finally pro jiné než běžně obalené chyby.

Cycle katalog vychází z původního uloženého výběru: když byla cycle false nebo chyběla, zde se nenabídne. Byla-li původně true, místní vypnutí ji z katalogu okamžitě neodstraní; callback ji v tomtéž editoru může opět lokálně zapnout. Nový grant tím nevznikne. Čipy 1/7/30 zůstávají, obecný modelový fallback je 7 a nový průvodce má vlastní 1. Tyto vrstvy se nesmí sjednotit změnou popisku.

## Dokumentové pokusy a návrhový pruh

Nadpis zůstává kvůli stabilní kotvě. Od RUN10 (`e430febf5`, 13. 11. 2026) obrazovka dokumentů žádný návrhový pruh nemá. Oddíl popisuje souběh dokumentových pokusů; zánik dřívějšího pruhu vysvětluje odstavec pod diagramem.

```mermaid
flowchart TD
    A[První otevření nebo jiný languageCode] --> B[loading true, chyba null, starý model zůstává]
    B --> C[Zachytit jazyk a await nacti]
    C --> D{mounted}
    D -->|ne| E[bez publikace UI]
    D -->|ano a úspěch| F[model d, loading false]
    D -->|ano a chyba| G[mapovaná chyba, loading false]
    F --> H[build podle modelu i samostatné chyby]
    G --> H
```

Diagram není fronta: současně může běžet více takových cest. didChangeDependencies a Retry neawaitují _stahni a nemají generation guard. Pozdní starší model může přepsat novější jazyk. Úspěšná větev výslovně nemaže _chyba, takže chyba jiného pokusu může dál blokovat obsah. Mounted chrání po dispose, ne pořadí pokusů.

Od RUN10 (`e430febf5`, 13. 11. 2026) build žádný pruh nemá: model dál nese `jeNavrh` ze serverového stavu, obrazovka ho ale nečte. Klíč `f9_dokumenty_navrh` ani text `f9DokumentyNavrhPruh` už v kódu aplikace nejsou (test darování je hlídá jen jako nepřítomné); `f9DokumentyTlacitko` („Dokumenty k darování“) i `f9DokumentyVerze` („Verze dokumentů: {verze}“) jsou bez označení návrhu. Do RUN10 se pruh počítal z `_dokumenty?.jeNavrh ?? true` nezávisle na loading/chybě a starý approved model ho mohl skrýt během dalšího neúspěšného načítání; tato mez s pruhem zanikla. Pořadí pokusů (pozdní model nebo chyba jiného jazyka) zůstává podmíněným source-only kandidátem **FINDING-DONATION-DOCUMENT-REQUEST-ORDER**, bez provedené reprodukce nebo právního závěru. Samotné zobrazení dokumentu schválení nedokládá; stav `approved`, který vrací nasazený backend 1.56.11 (8. 12. 2026) stejně jako dříve 1.56.9 a 1.56.10, obrazovka nečte. Podle záznamu projektu dokumenty k darování schválil advokát (majitel 2. 12. 2026).

Obsah se ukáže pouze !loading, bez chyby a s nenull modelem. Prázdný seznam má vlastní větu; nepodporovaný tvar mohl už model převést na []. Každý doc.id je součástí klíče ExpansionTile; jedinečnost klientská factory neověřuje.

<a id="calc-donation-document-markdown"></a>
## Vlastní pravidlo jednoduchého textového rendereru

**CALC-DONATION-DOCUMENT-MARKDOWN** je prezentační pravidlo, nikoli klinický algoritmus nebo ověření právního obsahu. Nejde o další novou kopii pravidla formátování data a velikosti; to nadále patří CALC-DONATION-MOBILE-FILE-AND-DISPLAY. Dostupnost akcí rozšiřuje existující CALC-DONATION-MOBILE-ERROR-AND-GATES.

Renderer zpracuje celý vstup do seznamu widgetů a Column. Po trimRight má pořadí: prázdno→mezera 6; nadpis 1–6 v prvním sloupci→tři styly; vodorovná čára; tabulka; citace; odrážka; číslovaný seznam; prostý řádek. Odsazení seznamů a citací je 8 logických bodů, spodní okraj každého textového řádku 4. Nadpisové úrovně 3–6 sdílejí titleSmall.

Tabulková větev vyžaduje počáteční pipe po levém trim. Oddělovač vynechá, ostatní řádky rozdělí na pipe, trimuje buňky, prázdné vynechá a spojí prostřední tečkou. Nezachová prázdnou pozici sloupce ani escaped pipe. Inline helper odstraní všechny backticky a střídá běžný/tučný styl podle split na **, včetně nevyváženého markeru. Odkazy, HTML a kódové bloky nemají obecnou interpretaci. Text se nepřekládá ani právně neposuzuje.

Není zde limit délky, lazy sliver pro každý řádek, parserový stav mezi řádky ani cache výsledku. Dokumentový body Markdown se v tomto widgetu nespouští jako program. Komentář „nic se nezahodí“ nelze doslova přenést do kontraktu: backticky, tabulkové oddělovače a prázdné buňky mizí. To je popsaná hranice implementovaného rendereru, nikoli důkaz ztráty skutečného dokumentu.

## Ověření a převzetí

Každá definice má vlastní osmibodový význam, čistou hlavičku, původní ID nebo lokální návrh a přesný source pin. Čtyři posuny callbacků zachovávají identitu podle stejného těla a události, nikoli podle pořadového čísla. Pole a 56 rolí jsou doplňkové kontrakty. Média zůstávají plánovaná. Nový pasivní syntax AST není Flutter build, typová analýza, API test nebo snímek telefonu. Časová osa je v pracovní evidenci, dostupnost v jediné matici vydání.
