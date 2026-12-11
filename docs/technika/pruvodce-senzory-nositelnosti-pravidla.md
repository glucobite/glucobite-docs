# Přesná pravidla připojení a ukládání v průvodci

[Uživatelský postup](../uzivatel/senzory-a-nositelnosti-v-pruvodci.md) · [Technický tok](pruvodce-senzory-a-nositelnosti.md)

Vlastník: mobilní průvodce. Platnost: zdrojový snímek 25. 10. 2026. Jde o technická rozhodovací pravidla, nikoli nová klinická pravidla. Matematický, programový, uživatelský a klinický stav nejsou zaměňovány; aplikace zde nebyla spuštěna.

## CALC-WIZARD-CGM-CONSENT-STATE

**Místní brána souhlasu před připojením CGM.** Výstup: Dostupnost child a čtyři fáze UI.

**Vstupy:** Repository?, granted mapa, serverový text účelu, locale, nullable verze/hash, _busy a mounted.

**Postup:** repo null→child; granted true→udeleno; jinak text chybí/prázdné body→chyba, validní body→neudeleno; klik→grant s verzí/fallback, úspěch→udeleno, catch→snackbar.

**Parametry a pořadí:** purpose third_party_integrations; požadovaný jazyk context languageCode nebo cs; default textLocale cs; kConsentVersion pouze při null verzi.

**Meze a interpretace:** Nejde o nové serverové vyhodnocení potřebného reconsent, žádný revoke či účetní epoch. Není právní ani klinické posouzení.

**Implementace:** `SYMBOL-79b3c2f3c6305d73`, `SYMBOL-f77077e3360cec0b`, `SYMBOL-22b28bdcf9aee655`, `SYMBOL-692b0350a7f75137`, `SYMBOL-ec35b8f61410351f`, `SYMBOL-bb8f43043b8def19`, `SYMBOL-48c972fe99a4aece`, `SYMBOL-63676d5eef0fa07d`, `SYMBOL-277b00560434dc6e`, `SYMBOL-fc2ae5c9d748469e`.

**Důkaz:** PROOF-WIZARD-consent-state-text; celé odpovědné zdroje přečtené, bez vykonání. Vstupní čistění a fallbacky jsou vlastní pravidla aplikace. API zdroje vysvětlují lifecycle a nečekání, ne klinickou účinnost.

## CALC-WIZARD-WEARABLE-INTENT-DIFF

**Výběr cílového záměru a částečné mapy změn.** Výstup: `Map<String,String>` skutečně odlišných nabízených klíčů.

**Vstupy:** Rows, baseline nullable, checked, none, touched, baselineKnown a touchedKeys.

**Postup:** !touched→{}; unknown baseline&&!none→jen touchedKeys. none||!checked→dont_use; jinak baseline pause→pause, ostatní→use. Odeslat jen after!=before.

**Parametry a pořadí:** První duplicita v nabídce, poslední v baseline mapě; HC mimo Android není nabízen.

**Meze a interpretace:** Při známém celku může dotyk způsobit dont_use pro jiný nezaškrtnutý null. Pause se zachovává vůči současné baseline, nikoli navždy bez ohledu na již potvrzené odškrtnutí.

**Implementace:** `SYMBOL-09a26c2dc779955c`, `SYMBOL-69da4e92521b539a`, `SYMBOL-7ad0035cb6955325`, `SYMBOL-703f308d4b60b685`, `SYMBOL-731591abb1a53ca7`, `SYMBOL-875ecaa3e376a9a4`.

**Důkaz:** PROOF-WIZARD-intent-diff; celé odpovědné zdroje přečtené, bez vykonání. Vstupní čistění a fallbacky jsou vlastní pravidla aplikace. API zdroje vysvětlují lifecycle a nečekání, ne klinickou účinnost.

## CALC-WIZARD-WEARABLE-SAVE-ORDER

**Odklad, serializace a převzetí odpovědí nositelností.** Výstup: Nejvýše maxRounds postupných send (ve výchozí konfiguraci 5) a částečná aktualizace baseline/cache.

**Vstupy:** Aktuální diff callback, send callback, _running, maxRounds, 500ms Timer, _putSeq, cache/account generation a HTTP body.

**Postup:** Cancel předchozí timer → 500 ms → run. Running → návrat; jinak nejvýše maxRounds kol (výchozí 5): empty/same → stop; await send; false → stop; znovu diff; finally running=false. GET/PUT přijímají odpovědi jen přes vlastní konkrétní guardy, nikoli jednu transakci.

**Parametry a pořadí:** Odklad 500 ms, maxRounds 5 (není validace kladnosti), set_by wizard, path /api/v1/data-sources.

**Meze a interpretace:** Žádná trvalá fronta ani rollback. Pět kol nemusí vyčerpat pozdější kliknutí. Skip neruší již běžící run; cache await má pozdější kontrolní meze.

**Implementace:** `SYMBOL-1e6df4d987196946`, `SYMBOL-b5a08a931d61e251`, `SYMBOL-ce503a39a14adcdf`, `SYMBOL-714af036d829dd77`, `SYMBOL-bd235191030b2130`, `SYMBOL-d31c4ea6bdbaa2aa`, `SYMBOL-0c2a389911341487`, `SYMBOL-7fca0df445261e68`, `SYMBOL-5cd04e287bbd369c`, `SYMBOL-96a8c81fb27ba8e0`, `SYMBOL-f7462ea6d30122e0`.

**Důkaz:** PROOF-WIZARD-serializer; celé odpovědné zdroje přečtené, bez vykonání. Vstupní čistění a fallbacky jsou vlastní pravidla aplikace. API zdroje vysvětlují lifecycle a nečekání, ne klinickou účinnost.

## Příklady pro nezávislé ověření

Všechny následující příklady jsou **NEPROVEDENO**. Očekávání byla odvozena čtením pravidel, bez spuštění původního kódu, převzatého harnessu či náhradní reimplementace. Přesnost je shoda map, stavů a pořadí; 500 ms je nastavená doba timeru, nikoli garance nejzazšího dokončení requestu.

### EX-WIZARD-001: Větev Libre

**Vstup:** sensorType=libre2

**Očekávání:** Libre formulář pod souhlasovou bránou a samostatná karta hodnoty.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-002: Větev Dexcom

**Vstup:** sensorType=dexcom

**Očekávání:** Sdílená Dexcom dlaždice pod branou a samostatná karta hodnoty.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-003: Bez senzoru

**Vstup:** sensorType=none nebo neznámý text

**Očekávání:** Informační větev bez připojovacího ovládání a bez karty hodnoty.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-004: Filtr přepsání credentials

**Vstup:** Změní se pouze lluEmail nebo lluPassword

**Očekávání:** Tento buildWhen vrátí false; vlastní controller může už text mít z onChanged.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-005: Filtr jednotky

**Vstup:** Změní se jen glucoseUnit

**Očekávání:** BuildWhen vrátí true a karta dostane novou konfiguraci jednotky.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-006: Chybějící repository

**Vstup:** Explicitní repository=null a DI bez registrace

**Očekávání:** Child je přímo dostupné; nejde o doklad souhlasu.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-007: Souhlas již granted

**Vstup:** getGrantedMap third_party_integrations=true

**Očekávání:** Child se odemkne bez GET textu; needsReconsent se zde neposuzuje.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-008: Souhlas neudělen

**Vstup:** Granted=false, text s neprázdným body

**Očekávání:** Neudeleno, serverový title/body a checkbox false; login child není viditelné.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-009: Chybějící znění

**Vstup:** V mapě textů není účel nebo body obsahuje jen mezery

**Očekávání:** Chybová karta a Zkusit znovu; žádné nabídnuté udělení.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-010: Chyba načtení

**Vstup:** getGrantedMap nebo getTexts vyhodí výjimku

**Očekávání:** Debug log a při mounted fáze chyba.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-011: Chybějící verze a hash

**Vstup:** Neprázdné body, verze=null, textHash=null; kliknutí

**Očekávání:** Grant má kConsentVersion a null hash; nevydávat za potvrzený hash nejnovějšího znění.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-012: Kliknutí při busy

**Vstup:** První grant čeká; uživatel znovu klepne

**Očekávání:** Běžný checkbox handler není dostupný; přímé _udelit má další busy guard.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-013: Úspěšný grant

**Vstup:** Repository Future dokončena, State mounted

**Očekávání:** Fáze udeleno, child přístupné; finally busy=false.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-014: Grant chyba

**Vstup:** Repository vyhodí chybu po čekání

**Očekávání:** Snackbar z describeApiError; granted se nenastaví; při mounted finally busy=false.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-015: Locale změna

**Vstup:** Na témže State po prvním načtení změníme jazyk

**Očekávání:** DidChangeDependencies kvůli _nacteno automaticky nový text nenačte.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-016: Prázdné Libre vstupy

**Vstup:** Cubit email nebo password je prázdný String

**Očekávání:** Chybová věta o obou údajích; přihlašovací síť se z této větve nespustí.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-017: Zrušený výběr

**Vstup:** Více osob a chooser vrátí null

**Očekávání:** Cubit ukončí tuto volbu jako zrušenou; nevybere automaticky prvního.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-018: Zaniklý kontext volby

**Vstup:** choosePatient volán po unmounted kontextu

**Očekávání:** Vrátí null bez otevření dialogu.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-019: Běžné neúspěšné připojení

**Vstup:** connectWithResult vrátí ordinary neúspěch bez account-change/choice

**Očekávání:** Cubit může před chybovým stavem uložit email/password; chyba není rollback všech účinků.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-020: Historie po loginu

**Vstup:** Úspěch výsledku a pomalá historie

**Očekávání:** LoggedIn může být viditelný dříve než skončí fetchAndSaveHistory.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-021: Změna účtu

**Vstup:** Služba vrátí chybaZmenaUctu nebo generace není aktuální

**Očekávání:** Zobrazí účet se změnil; nepokládat za dokončené pod novým účtem.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-022: Rovnost stáří

**Vstup:** Teď 12:00, údaj 11:30 přesně a běžná kladná hodnota

**Očekávání:** Není před cutoff; může být nabídnut a zvolen.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-023: Starší než mez

**Vstup:** Teď 12:00, údaj 11:29:59

**Očekávání:** Výchozí probe ho odmítne.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-024: Budoucí čas

**Vstup:** Teď 12:00, údaj 13:00

**Očekávání:** Tato probe nemá horní future guard, takže může být nabídnut.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-025: Rovnost času zdrojů

**Vstup:** Dexcom a Libre mají stejně nový použitelný čas

**Očekávání:** Při průchodu Dexcom před Libre ponechá první Dexcom hodnotu.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-026: Nejnovější jiná větev

**Vstup:** Zvolen Libre, ale použitelný Dexcom bod je novější

**Očekávání:** Probe nefiltruje sensorType; může zobrazit Dexcom.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-027: První přijetí

**Vstup:** Karta dostane první sample

**Očekávání:** Uloží sample a zruší periodický timer; další samovolné stárnutí zobrazení jej nepřepočítá.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-028: Nedostupné závislosti

**Vstup:** Všechny tři zdroje chybí nebo selžou

**Očekávání:** Vrátí null a karta zůstane čekat; globální Další se tím neblokuje.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-029: Nečíselná konečnost

**Vstup:** Přímo nabídnutý double NaN nebo infinity s použitelným časem

**Očekávání:** Není explicitní isFinite; porovnání <=0 samo nelze vydávat za úplnou validaci fyziologické hodnoty.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-030: Serverový nový zdroj

**Vstup:** První neprázdný neznámý key future_source s label Nový

**Očekávání:** Řádek zůstane v pořadí a dostane obecnou ikonu.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-031: Dvojí klíč

**Vstup:** Serverové řádky garmin label A, garmin label B

**Očekávání:** Nabídka má první A; baseline mapování může mít intent posledního řádku.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-032: Health Connect mimo Android

**Vstup:** Server má HC, isAndroid=false

**Očekávání:** HC se do nabídky a pending keys nedostane; ostatní zdroje se zachovají.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-033: Prázdná nabídka

**Vstup:** Server sources prázdné nebo jen odfiltrované řádky

**Očekávání:** _adoptRows ponechá dosavadní fallback či dřívější nabídku.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-034: Bez dotyku

**Vstup:** touched=false, prázdné checkboxy a null baseline

**Očekávání:** Přesně {}: nepřekládá se na všechny dont_use.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-035: Neznámá baseline jen jeden dotyk

**Vstup:** keys Garmin/Oura, known=false, touchedKeys={garmin}, checked={garmin}

**Očekávání:** Odešle pouze garmin:use; nedotčená Oura se nepošle.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-036: Výslovné Nic z toho

**Vstup:** known=false, none=true, touched=true, baseline null u všech nabízených

**Očekávání:** Všechny aktuálně nabízené klíče míří na dont_use.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-037: Známá baseline a jiný null

**Vstup:** known=true, touched Garmin, Oura baseline=null a nezaškrtnutá

**Očekávání:** Oura se může objevit v diff jako dont_use, protože známý celek už nefiltruje touchedKeys.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-038: Pause ponecháno

**Vstup:** baseline oura=pause, checked oura, none=false

**Očekávání:** Desired=pause; proti stejné baseline se Oura neposílá.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-039: Pause odškrtnuto

**Vstup:** baseline oura=pause, checked prázdné

**Očekávání:** Desired=dont_use; pokud touched a klíč povolen, diff obsahuje změnu.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-040: Rychlé vrácení pause

**Vstup:** Baseline stále pause, odškrtnutí ještě nebylo potvrzené a už znovu checked

**Očekávání:** Desired opět pause; může být prázdný diff proti původní baseline.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-041: Pozdější vrácení pause

**Vstup:** Odškrtnutí už potvrdilo baseline dont_use; nyní checked

**Očekávání:** Desired je use, nikoli původní pause.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-042: Vypnout Nic z toho

**Vstup:** None bylo true, selected vymazáno; potom none=false

**Očekávání:** Dřívější selected se neobnoví. Diff závisí na nynější baseline, dotycích a known.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-043: Bez skutečné změny

**Vstup:** Touched=true, cíl každého klíče se přesně rovná baseline

**Očekávání:** Prázdná mapa, tedy serializer nic neodesílá.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-044: Souběžný run

**Vstup:** První run čeká v send; druhé run je zavoláno

**Očekávání:** Druhý run vrátí bez další smyčky a bez join na první.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-045: Stejná mapa po potvrzení

**Vstup:** Send=true, nový computeChanges vrátí stejnou mapu

**Očekávání:** Stop před dalším send, i když změna zůstala rozpoznaná.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-046: Změna během PUT

**Vstup:** První send čeká a uživatel změní checkbox; baseline poté posunuta

**Očekávání:** Další kolo znovu vypočítá rozdíl z nynějšího State.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-047: Send vrátí false

**Vstup:** Jedno kolo vrátí false

**Očekávání:** Smyčka skončí; finally running=false; není automatický offline retry.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-048: Výjimka callbacku

**Vstup:** computeChanges nebo send vyhodí výjimku

**Očekávání:** Propadne ven, ale finally nastaví running=false.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-049: Limit kol

**Vstup:** Pět úspěšných různých neprázdných diff; šestý by také existoval

**Očekávání:** Jeden run po pátém send skončí; šestý čeká na další vyvolání.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-050: Nulová mez

**Vstup:** Injektováno maxRounds=0

**Očekávání:** Žádný send; finally running=false.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-051: Starý GET po PUT

**Vstup:** GET začal s seq 0, při odpovědi je seq 1

**Očekávání:** Převezme pouze rows; GET intenty/cache se přes tuto větev nepoužijí.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-052: GET pořadí během cache await

**Vstup:** GET projde kontrolou seq; během applyResponse začne PUT

**Očekávání:** Po cache await není opět testován seq; nelze slibovat atomické vyloučení pozdního GET baseline.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-053: PUT null body

**Vstup:** PUT Future uspěje a resp.data=null při stejné generaci

**Očekávání:** Baseline může doplnit odeslané changes a vrátit true bez úplného confirmed.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-054: Změna účtu před přijetím PUT

**Vstup:** Generation se změní před kontrolou po síti

**Očekávání:** False bez převzetí body/cache/baseline touto větví.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-055: Změna cache generace během await

**Vstup:** PUT prošel kontrolou, cache helper pak vrátí false po změně generace

**Očekávání:** Bool se ignoruje; následné baseline sloučení nemá nový guard. Není to doklad skutečného incidentu.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-056: Skip bez dotyku

**Vstup:** Žádná změna, žádný aktivní serializer

**Očekávání:** Cancel timer a přechod; tato akce žádný PUT nevytváří.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-057: Skip před timerem

**Vstup:** Volba provedena, 500ms timer stále aktivní, žádný run

**Očekávání:** Timer je cancel; dispose už tentýž timer jako aktivní neflushne.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-058: Skip při PUT

**Vstup:** První send už čeká, uživatel nyní zvolí Přeskočit

**Očekávání:** Běžící request ani serializer se neruší; mohou ještě dokončit další účinky.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.

### EX-WIZARD-059: Dispose s odkladem

**Vstup:** Skutečný zánik State a stále aktivní debounce

**Očekávání:** Disposed=true, timer cancel, unawaited save; UI změny se potlačí, síť není synchronně čekána.

**Stav:** NEPROVEDENO; přesná shoda uvedených stavů/map, bez tolerance na záměnu null, pause a dont_use.
