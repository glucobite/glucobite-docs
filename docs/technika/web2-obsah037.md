# Web 2: aktuální úvod, rozhodovací stránka a společné styly

[Čtenářský postup](../uzivatel/web2-pruvodce.md) · [Úvod](web2-uvod.md) · [Požadavky](web2-pruvodni.md) · [Komunikace a data](web2-komunikace.md) · [Styly](web2-styly.md) · [Doložené vydání](../zmeny/vydani.md)

Tato kapitola popisuje pracovní návrh obsahu označený v projektovém changelogu jako **0.35.1, 0.36.0 a 0.37.0** z 23. října 2026. Nejde o potvrzení veřejného vydání aplikace ani nově pozorované přepnutí webové domény. Záznamy říkají „jen náhled“; zdroj, redakční souhlas, projektové hlášení náhledu a vlastní průchod prohlížečem jsou různé důkazy.

**Stav na revizi webu `8d61f7d` (25. 11. 2026):** kapitola je historický popis návrhu z 23. 10. 2026. Rozhodovací stránka `/je-to-pro-me` dostala 18. 11. 2026 adresu `/je-to-pro-vas` (commit `5c05caa`) a 19. 11. 2026 byla zrušená (commit `a85bfd9`). Cena a čas (`#cesta`, `#naklady`) a důvěra s výpadky (`#verit`, `#odpovednost`, `#alarmy`, `#vypadek`) jsou na `/co-to-je`, krátké rozhodnutí je na úvodu v části **Je to pro vás? Ve 30 vteřinách** (`#je-to-pro-vas`) a zařízení na `/podporovana-zarizeni`. Komponenty CoNeni a SCimFunguje jsou odebrané a VaseData žádná stránka nevkládá. Současný úvod popisuje [Úvod, galerie a odběr](web2-uvod.md).

Změnilo se šest souborů: dva malé vysvětlující bloky, autorův příběh, úvod, rozhodovací stránka a global.css. Jejich přesné předchozí zdroje byly dohledané podle otisků karet a porovnané se zachycenými novými soubory. Nezměnilo se přihlášení, Worker, katalog menu nebo skutečný výpočet zdravotních hodnot.

```mermaid
flowchart LR
    H["Úvod /"] --> L["Místní odpověď #je-to-pro-me"]
    L --> D["Podrobně /je-to-pro-me"]
    D --> C["Cesta a cena"]
    D --> R["Odpovědnost mimo details"]
    D --> A["Alarmy a výpadky"]
    D --> S["Vaše data"]
    D --> N["Návody nebo novinky"]
```

## Cesta čtenáře

V návrhu 0.37 mířilo hlavní tlačítko **Je to pro mě?** na úvodu na vlastní fragment stejné stránky. Čtenář nejprve dostal stručnou odpověď. Odkaz na podrobnosti a dveře **Jsem nový** vedly na samostatné `/je-to-pro-me`, dveře **GlucoBite už používám** na `/pouzivam`. Obě dveře byly přímo pod milníky ve stejné kapitole cesty/ceny. Na revizi `8d61f7d` tyto dveře na úvodu nejsou; část Je to pro vás? končí tlačítky **Hodí se mi: kde začít** (`/navody#co-pripravit`) a **Podrobnější odpověď** (`/co-to-je`).

Krátký autorův příběh má figuru a textový sloupec s nadpisem, třemi větami a odkazem na úplný příběh. Citáty nemají klouzavé „víc než půl roku“. Zdroje dál používají volitelnou fotografii nebo iniciály, ale v tomto přezkumu se žádný obrázek, fotografie nebo import.meta.glob nevykonal. Osobní zkušenost není klinickým důkazem účinnosti aplikace.

## Rozhodovací stránka a zachované odkazy

VKostce tehdy odkazovala na šest kapitol: požadavky, cestu/cenu, vlastní server, důvěru, stav a závěrečné rozhodnutí. Kapitola **Cesta a cena** spojuje milníky a doplňující náklady či čas. **Za co odpovídáte vy?** je běžná Sekce mimo nativní details. Čtyři otázky k hardwaru a otázka ke složitosti zůstávají rozbalovací.

| Původní cíl odkazu | Podoba v návrhu 0.37 |
|---|---|
| `#naklady` | Span uvnitř společné Sekce `#cesta`. |
| `#vypadek` | Span uvnitř Sekce `#alarmy` nazvané Alarmy a výpadky. |
| `#sdileni-dat` | Span před VaseData; už nejde o samostatné rozbalení s duplicitním textem. |

Na revizi `8d61f7d` jsou `#naklady` a `#vypadek` spany na `/co-to-je` (u sekce `#cesta` a v bloku `#alarmy`); `#sdileni-dat` už neexistuje. Odkaz na fragment sám neprovede nastavení aplikace nebo souhlas a neověří nasazení. Rozbor zdroje dokládá přítomnost těchto míst, nikoli nové měření scroll pozice nebo chování všech prohlížečů.

## Co říká text a co skutečně provádí kód

SCimFunguje měla v návrhu 0.37 stejné čtyři callbacky pro řady požadavků, filtr typu potřeby, skupiny a položky; změnil se okolní nadpisek. Na revizi `8d61f7d` je komponenta odebraná. Značky ano/částečně/ne jsou redakční data, ne živá kontrola telefonu a senzoru nebo důkaz klinické použitelnosti určité populaci.

VaseData měla tehdy jediného volajícího: tuto rozhodovací stránku. Na revizi `8d61f7d` ji nevkládá žádná stránka. Text o tom, že GlucoBite sám nic nikam neposílá, se přesunul z jejího dřívějšího rozbalení do panelu. Přesun nepřidal síťový handler nebo nový sběr. Neomezenou větu však nelze použít jako úplný datový kontrakt mobilu/serveru: běžná [synchronizace CGM](cgm-synchronizace-celek.md) má podle konfigurace automatický pull/push, ostatní integrace a diagnostika vlastní cesty. To samo neznamená skryté odesílání autorovi nebo únik třetí osobě. Příručky popisují konkrétní tok, příjemce, nastavení a souhlas; nerozšiřují reklamní zkratku na obecné tvrzení o všech síťových přenosech.

Obdobně návrhová zmínka o ceně, veřejném kódu, předplatném AI nebo budoucím sdílení není důkaz skutečné licence, nároku u poskytovatele nebo zavedené funkce. Ani šablona obsahující bezpečnostní větu není provedeným ověřením alarmové řady. Pro aplikaci platí tematické příručky a doložené podmínky dané funkce.

## Styly a jejich hranice

Global má 374 parsovaných pravidel a proti předchozímu snímku 30 změněných skupin selektorů. Všechny jsou přiřazené ke třem existujícím rodinám: 21 navigačních, 5 karet/rozbalení a 4 příběhu/čtenářských dveří. Dalších pět rodin má stejné vlastní deklarace; sdílená kaskáda však stále může ovlivnit výsledek.

- Položka horní navigace má deklarovanou výšku 40 px, padding 0 11 px a váhu 500. Aktivní stav používá barvu a spodní linku, bez nové tučné váhy.
- Šipka skupiny je nově tenká stříška kreslená dvěma hranami a transformací. Hledat má jemný rámeček a vlastní 14 px písmo.
- Společné tlačítko má min-height 46 px, border 1.5 px a vycentrování. To je pravidlo třídy, nikoli změřená výška všech tlačítek.
- Vnořená vysvětlení v gb-vic ruší další vnitřní odsazení a skrývají první přímé `h2`. Vnější otázka/summary zůstává součástí šablony.
- Krátký příběh už nevynucuje jednu kolonu. Text má 17 px písmo a max-width 60 ch; dveře v Sekci margin-top 22 px. Staré gb-vice a konkurenční přímé navigační selektory byly odstraněny.

Přesné CSS pravidlo není computed styl. Pořadí souborů, specificita, media, fonty a skutečná šířka mají vlastní vliv. Dřívější zdrojově doložené skrytí popisku hlavního telefonu při max 600 px zůstává; tato obsahová úprava jej neopravuje.

## Co bylo ověřeno

Nových **13/13** případů ověřuje sedm strukturálních kontraktů skutečného Astro AST a šest kontraktů skutečných PostCSS deklarací. Kontrolují místní CTA, dveře v kapitole, sloučenou cenu/aliasy, odpovědnost mimo details, alarmy, data, příběh a nové stylové hodnoty. Čtyři původní callbacky SCim jsou AST shodné; ostatní čtyři Astro soubory jsou logické šablonové jednotky bez vlastních funkcí.

Původních 69 případů webu 0.35 a projektová sada 84 testů se neopakovaly ani nepřičítají. Projektová hlášení o mobilní výšce nejsou vlastní nové měření. Neběžel Astro build, SSR, DOM, browser, CSS engine, obrázky, přístupnost, skutečný formulář, e-mail, poskytovatel nebo nasazení. Zdrojový kontrakt neověřuje medicínskou, právní nebo poskytovatelovu platnost textů.
