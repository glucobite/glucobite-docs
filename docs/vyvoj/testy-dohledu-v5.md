# Testy záloh, stavů a certifikátů dohledu V5

[Vývoj](README.md) · [Reference 76 definic](../reference/testy/dohled-v5.md) · [Provozní potvrzenky](../technika/dohled-provozni-potvrzenky.md) · [Pravidla hlídače](../technika/dohled-hlidac.md)

Vlastník: vývoj a provoz dohledu. Stav: celý testový soubor přezkoumán proti současnému zdroji z18. října 2026; původní scénáře nebyly při tvorbě dokumentace spuštěny. Název V5 a historické komentáře popisují vznik regresních kontrol. Rozhodující je jejich dnešní tělo a konkrétní očekávání, nikoli komentář „dnes spadne“.

## Novější neúspěch a poslední dobrý výsledek jsou dvě informace

Sada zapisuje syntetickou potvrzenku NAS kopie a deník selhání. U čerstvé dobré kopie požaduje viditelný error/failing, pokud je selhání novější, ale zachová údaj o stáří poslední dobré kopie. Selhání starší než úspěch nesmí stav přebarvit. Bez času selhání nelze doložit pořadí; jeden případ požaduje ponechání ok.

Rozlišení obrazovky a odesílané události je záměrné: první čerstvé selhání se má zobrazit, ale dva připravené cykly ještě neodesílají NAS událost. Druhé selhání po sobě už má vytvořit critical. Jiný scénář s jediným selháním a60h starou potvrzenkou má critical také; případ bez deníku ve stejném stáří říká NEVÍME místo doloženého SELHALA. Přestože názvy zmiňují 52h, přesnou hranici 52h tyto dva scénáře nezkoušejí.

Při obnovení úspěchu test sám přepíše oba doklady: novou potvrzenku a nulový deník. Poté požaduje recovery. Samostatný HTML případ vytvoří testovou aplikaci s FakeApiClient, přihlásí syntetickou identitu přes CSRF a hledá text posledního neúspěchu na /system. Neověřuje skutečnou kopii, NAS, barvu prohlížeče nebo obnovitelnost dat.

## Co se stane s nedoručenou připomínkou

Řízený odesílač se přepíná pomocí ha[bezi]. U staré kopie nejprve projde critical, připomínka po3h1min selže a za dalších 5min má další ručně vyvolaný cyklus doručit reminder. Druhý test přímo vloží soukromou položku do fronty souhrnu chyb; selhání ji musí zachovat, úspěch ji odstraní. Tím se kontroluje obsah fronty a zachycený payload, nikoli skutečné doručení webhooku nebo plánovač.

## Testovací brána nepřebarví nedokončený pokus na úspěch

Modelová potvrzenka obsahuje mimo jiné 2987 úspěchů a43 přeskočení. Tato čísla jsou součást fixture a **nepřičítají se k výsledkům dokumentačního ověření**. Potvrzenka z doby před 24,5h a novější timeout mají dát failing se zachovanou informací o posledním dokončeném běhu. Starší chyba proti novému úspěchu má zůstat fresh. Novější nedokončený pokus přebije i starší červený výsledek, aniž by jeho existenci text ztratil.

## Chybějící hodnota, nula a neaktivní karta

Čtyři scénáře JavaScriptu rozlišují dvě sedmidenní okna. Chybějící MAE ve druhém okně nesmí vypadat jako zlepšení o100 %, chybějící počet párů nesmí znamenat zastavení párování, skutečná nula ho naopak může označit jako chybu. Dva úplné intervaly MAE2,0 a1,5 mají ukázat −25,0 % a třídu zlepšení. Nejde o medicínské vyhodnocení modelu.

Node nosič čte původní dashboard.js a vykonává ho ve VM nad malou náhradou DOM. Vložené pomocné funkce tvoří jeden společně dokumentovaný testový celek:

| Callback nebo objekt | Přesné chování náhrady |
|---|---|
| mk(text) | Vytvoří objekt pouze s textContent |
| platform.replaceChildren | Uchová pouze textContent předaných dětí |
| Mapování deltaItems | Připraví target s výchozím textem a seznamem tříd; classList.add do něj přidává řetězec |
| closest/querySelector položky | Vrátí vždy připravený dataset deltaDays a tentýž target; neprohledává strom |
| Mapování badges/getAttribute | Připraví dvě třídy a text Stav podle vstupního stavu |
| getElementById/querySelectorAll | Podporuje jen předem určené ID a selektory; ostatní vracejí null nebo prázdný seznam |
| createElement | Vytvoří pouze prázdné textContent |
| Časovače, storage, reload | Nečinné funkce; getItem vrací null, nic se neukládá ani neobnovuje |
| Výstup | Zapíše JSON s platform className/dětskými texty a delta texty/třídami |

Nejde o plný browser, CSS nebo skutečný časovač. Tři scénáře plánovaných karet navíc čtou HTML přes přesný nadpis a regex. Kontrolují počet stavů, jejich přítomnost v množině varování a agregaci. Funkční trénování modelů nebo připravenost platformy tím nejsou doloženy.

## Neznámé souhlasy nezakládají zotavení

Importované testové helpery připravují souhrny počtů. Přechod ze tří prokázaných problémů na nulu s dalšími čtyřmi neznámými nesmí vytvořit recovery. Ta se očekává až při nule problémů i neznámých. Jeden doložený problém zůstává critical i vedle neznámých účtů. HTML scénáře rozlišují kladný nadpis a text Ověření souhlasů není úplné. Jde o chování nad modelovým souhrnem, nikoli přezkum právního základu skutečného sběru.

## Potvrzenka certifikátu a původní TLS scénáře

Čisté statusové testy zapisují vlastní JSON. Prázdný, null nebo chybějící issuer má vést k unknown/no_issuer, verify_ok false k error/verify_failed a chybějící verify_ok k unknown/no_verify. Při days_left10 má expiring_soon přednost i před neznámým ověřením. Úplná kladná fixture má ok. Tyto stavy nejsou důkazem aktuálního certifikátu autora projektu.

Část sady, která spouštěla provozní skripty serveru, je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód; veřejný soubor ji nemá a dokumentace ji nepopisuje.

## Aktuální význam starého testu verzí

Část V3-18 dnes požaduje known_issue u vybraných APK1.7.0,1.12.1 a1.14.0, přestože test stále nese jméno „ostatní verze se nemění“. Čtyři vybrané widgety zůstávají older_ok. Starší název ani komentář nepřepisují aktuální [matici verzí](../reference/dohled/matice-verzi.md). Poslední kontrola souboru spouští samostatný Python skript kompatibility a očekává pouze návratový kód 0; zde nebyl spuštěn.

[Významová reference](../reference/testy/dohled-v5.md) obsahuje všech 76 Python definic, včetně vnořených callbacků. Vložený JavaScript nosič je výslovně seskupen výše. Dříve vykonané aplikační kontroly mají vlastní [evidenci](overeni-dokumentace.md); čtení této sady k nim nepřidává další úspěšné testy.
