# Obrazovka připojení ChatGPT, uvítání a společné prvky

[Technický rozcestník](README.md) · [Přihlášení a odhlášení](chatgpt-prihlaseni.md) · [Služba asistenta](asistent-sluzba.md) · [Uživatelský postup](../uzivatel/pripojeni-chatgpt.md) · [Reference](../reference/mobile/chatgpt-ui.md) · [Vydání](../zmeny/vydani.md)

Tato kapitola popisuje celou sekci ChatGPT, její samostatnou stránku, uvítací dialog, logo a pomocník navigace nad spodní lištou. Jde o **43 významových karet tří celých modulů**. Vybrané původní řídicí funkce, geometrie a navigační předání mají **50 kontrol** s výslovnými náhradami Flutteru a služeb. [Celá obrazovka konverzace AsistentPage](asistent-obrazovka.md) je popsaná v navazující kapitole.

## Kde se používá stejná sekce

ChatGptSekce se vkládá do hlavního Nastavení. Asistent může otevřít také ChatGptNastaveniPage: titul Nastavení a tutéž sekci v samostatném seznamu. Nejde o druhou autentizační implementaci. Každé vložení má vlastní SiwcCubit, zatímco výchozí SiwcSluzba pochází ze sdílené registrace.

Při initState se zahájí nacist bez čekání. Při dispose se zavře Cubit, ale **výslovně se neruší běžící přihlášení ve službě**. Pro zrušení je určena konkrétní akce Zrušit přihlášení. Samotný návrat ze stránky proto není obecnou zárukou ukončení přihlašovacího pokusu.

## Stavy a ovládání

| Stav | Obsah sekce | Akce |
|---|---|---|
| Nepřihlášeno | Vysvětlení asistenta, odhadu a případný důvod | Continue with ChatGPT |
| Přihlašování | Spinner a čekání na prohlížeč | Zrušit přihlášení |
| Přihlášeno s oprávněním | E-mail nebo obecný text, volitelný plán, vysvětlení využití | Spravovat využití, Odhlásit |
| Přihlášeno bez oprávnění | Stejné údaje a důvod chybějícího čerpání | Nové přihlášení, správa využití, odhlášení |
| Chyba | Důvod a případný technický kód | Nové přihlášení; u jiného účtu také Zapomenout uložený účet |

E-mail a plán se zobrazují pouze při nenull/neprázdném textu; UI je netrimuje. Označení přihlášeno pochází ze stavového modelu a není samostatnou zkouškou živého spojení či platnosti tokenu.

Ve zdejší sekci není přepínač aktivace asistenta. Dostupnost určuje přihlášení a oprávnění. Zapomenout uložený účet se nabízí **jen při důvodu jinyUcet**, nikoli obecně u každého nepřihlášeného profilu. Callback jej předá Cubitu bez dalšího potvrzovacího dialogu této obrazovky.

## Uvítání: jednou podle uloženého příznaku

Po přechodu z SiwcPrihlasuje na SiwcPrihlaseno s povoleným asistentem listener zavolá ukazatUvitaniJednou. Pouhé startovní načtení již přihlášené sekce tento přechod nesplní. Při otevření asistenta je ještě další místo, které uvítání kontroluje.

Helper načte nastavení profilu. Pokud chybí, nejde přečíst, má uvitaniZobrazeno=true nebo již není připojený kontext, dialog neotevře. Globální _uvitaniBezi navíc zabrání dvěma souběžným dialogům, i kdyby přišly z různých kontextů. Samotný helper neověřuje scope nebo token; tuto podmínku má volající.

Dialog obsahuje vysvětlení, Spravovat využití a Rozumím. BarrierDismissible=false brání zavření klepnutím mimo; vlastní zákaz systémového návratu tu implementovaný není. Jakmile se Future dialogu dokončí, helper se pokusí uložit příznak. Výsledek true znamená, že dialog byl otevřen a dokončen, **nikoli že se příznak spolehlivě uložil**. Chyba zápisu se ignoruje, takže příště se může objevit znovu.

Pokud se během dialogu změní aktuální profil, zápis jde do nového profilu bez porovnání původního účtu. Kontrola s profily A a B doložila označení B jako seznámeného, přestože dialog začal pro A. Toto je další projev hranice identity popsané v [přihlašovací službě](chatgpt-prihlaseni.md). Skutečný účet se při kontrole nepoužil.

Chyba samotného otevření dialogu se šíří. Globální guard se v finally uvolní i v tomto případě.

## Odhlášení a význam hlášky

Metoda _odhlasit nejprve zachytí lokalizaci a případný ScaffoldMessenger, potom čeká na Cubit. Podle posledniOdhlaseni.odvolaniPotvrzeno zobrazí potvrzené odhlášení nebo text o nepotvrzeném odvolání. Pokud výsledek chybí, použije nepotvrzenou variantu. Před zobrazením již znovu nekontroluje mounted.

Nepotvrzený text v současném ARB začíná „Odhlášeno v telefonu…“. Dřívější [ověření SIWC](chatgpt-prihlaseni.md) však doložilo i chybu místního úložiště, při níž mohou tokeny zůstat. Dokumentace proto tuto větu nepovažuje za absolutní potvrzení místního výmazu. Rozhodující je následný stav profilu a samostatný výsledek odvolání.

Odhlášení v této sekci nemá další potvrzovací dialog ani vlastní čekací stav, který by tlačítko během operace deaktivoval. Výjimku z následného načtení Cubitu UI helper nezachytí a snackbar pak nemusí vzniknout. Skutečná odolnost Messengeru po odstranění stránky nebyla ověřena ve Flutteru; izolovaná kontrola pouze potvrzuje chybějící následnou kontrolu kontextu.

## Správa využití a chyby odkazů

Společný helper otevírá adresu použitou aplikací přes externí launcher nebo předanou náhradu. Vlastní nízká funkce vrací bool, ale vyšší otevritSpravovatVyuziti jej ignoruje a všechny výjimky potlačí. Při neúspěchu se tedy zde neobjeví vlastní vysvětlení. Neprovádí se kontrola, zda uživatel došel na cílovou stránku.

Texty důvodů SIWC mají úplný switch pro všech 20 kódů. Vysvětlení je stále text rozhraní, nikoli další ověření příčiny, stavu telefonu nebo poskytovatele.

## Logo a celoobrazovkové podstránky U6

Původní Dart cesta loga má 118příkazů a8kontur. Byla porovnána s oběma uloženými SVG; po převedení příkazu V na odpovídající L se souřadnice shodují s tolerancí 1e−9. Jde o kontrolu lokálních podkladů, nikoli posouzení aktuálních pravidel značky či práv k užití.

Painter používá jednotné měřítko **min(šířka,výška)/21** a doprostřed doplní posun. Na plátně42×21 je posun 10,5×0 a měřítko 1 v obou osách; na 21×42 je posun 0×10,5. Widget navíc obaluje vnitřní čtverec do Center s faktory 1. Tím kód řeší dřívější roztažení v dialogu. Zde nebyla pořizována rasterizace ani screenshot.

OtevritPresCelouObrazovku používá rootNavigator=true a zachovává návratový výsledek pop. Podstránka se má vykreslit nad shellovou lištou a centrálním tlačítkem. FabMimoKlavesnici vrací null při kladném spodním viewInset; při nule vrací původní FAB. Toto je konkrétní signál systémového překryvu, nikoli univerzální detektor každé klávesnice.

U6 opravy loga a navigace patří do připravovaného APK1.29.0+39. Jejich kontrola kódu a izolované předání navigace nenahrazují ověření celé obrazovky na telefonu.
