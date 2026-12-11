# Vyplnit profil a zkontrolovat shrnutí průvodce

[První spuštění](prvni-spusteni.md) · [Profil a měření](profil-a-mereni.md) · [Souhlasy](souhlasy.md) · [Jak to funguje](../technika/pruvodce-profil-a-shrnuti.md)

Tento postup popisuje kroky **Váš profil** a **Shrnutí** ve výchozím průvodci V2. Vlastník: mobilní první nastavení. Platnost: [matice vydání](../zmeny/vydani.md). Text je porovnán s celými aktuálními zdroji a českými popisky; nový průchod telefonem ani serverové ukládání při dokumentování neproběhly.

Profil připravuje osobní údaje a ruční parametry, které používají další části aplikace. Shrnutí ukazuje uložené volby a samostatně zjištěné stavy připojení a oprávnění. Dokončení průvodce, potvrzení lokální volby a úspěšné uložení profilu jsou tři různé věci.

## Odkud začít

Po prvním přihlášení vás nedokončené nastavení přivede do průvodce. Při opakovaném spuštění použijte **Nastavení → Spustit průvodce nastavením**. Počet kroků závisí na podporované platformě a dostupných službách. Krok **Váš profil** je za záchrannými sacharidy a před perem; **Shrnutí** je za nositelnostmi. Za Shrnutím je ještě **Co teď?**, kde je běžné závěrečné **Hotovo**.

Používejte údaje a ruční parametry určené pro vás. Pro uložení do profilu potřebujete přijaté přihlášení a dosažitelný server této sestavy. Samotné rozhodnutí „teď ICR nemám“ lze v otevřeném kroku potvrdit i bez sítě. To však není úspěšný zápis na server.

## Osobní údaje

1. Otevřete **Váš profil**. Pokud už serverový profil máte, nejprve zkontrolujte předvyplněné údaje. Mohou se objevit až po chvíli; stránka před psaním nečeká zvláštní blokující obrazovkou.
2. Podle potřeby upravte **Jméno**, **Příjmení**, **Váha (kg)** a **Výška (cm)**. Desetinné číslo lze zadat s čárkou i tečkou.
3. Pro datum vyberte **Datum diagnózy DM1**. V kalendáři zvolte správné datum a potvrďte je. Zrušení kalendáře dřívější hodnotu nemění.
4. Při pozdějším doplnění nebo změně již načtených údajů znovu ověřte, co nyní vidíte. Dodatečné první načtení může přepsat rozepsaná pole. Pak pokračujte k ICR a ISF.

| Pole | Význam | Současná kontrola při zápisu |
|---|---|---|
| Jméno a příjmení | Osobní identifikace v profilu; obrazovka uvádí použití v reportu. | Server přijímá nejvýše 100 znaků v každém poli. Prázdné pole tento krok při zápisu vynechá, takže pouhým smazáním textu dřívější serverové jméno nevyčistíte. |
| Váha | Hmotnost v kg. | Server přijímá 20–300 kg včetně. Číselná klávesnice ani viditelné číslo samy nepotvrzují přijetí. |
| Výška | Výška v cm. | Server přijímá 50–250 cm včetně. |
| Datum diagnózy DM1 | Kalendářní datum, nikoli okamžik v časovém pásmu. | Kalendář dovoluje rok 1950 až dnešek; server vyžaduje datum přísně před svým dnešním dnem. Dnešek proto může být v kalendáři zvolitelný a zápis přesto odmítnutý. |

Tyto meze jsou omezení vstupního rozhraní. Neurčují doporučenou hmotnost, výšku, vhodné parametry léčby ani správnost diagnózy. Neprůchodná hodnota se nemá nahrazovat číslem jen proto, aby formulář prošel; zkontrolujte jednotku a správný údaj. Prázdnou či nečitelnou váhu nebo výšku tento krok obvykle vynechá a tím dřívější serverovou hodnotu nevymaže. Datum zde nemá samostatnou volbu vyčištění.

## ICR: vlastní číslo nebo vědomé odložení

ICR v tomto poli znamená **gramy sacharidů na jednu jednotku inzulinu**. Nezadávejte sem počet jednotek na 10 g sacharidů. Předvyplněná čísla se mohou zobrazit pouze na jednu desetinu; před jinou změnou si ověřte i přesnost těchto ručních parametrů, protože tento krok je může znovu odeslat spolu s ostatními údaji. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) se předvyplněné číslo v češtině a slovenštině píše s desetinnou čárkou, například 12,5. Pole přijímá čárku i tečku a uložené číslo se tím nemění.

1. V části **ICR — poměr inzulín : sacharidy** vyberte jednu z možností.
2. Máte-li vlastní hodnotu, zvolte **Hodnotu od lékaře mám — zadám ji** a vyplňte **ICR ručně (g sacharidů na 1 j.)**. Zadejte své číslo, ne příklad z dokumentace nebo obecné rozmezí v nápovědě.
3. Pokud ji nyní nemáte, zvolte **Teď ji nemám po ruce**. Přečtěte si následek a zaškrtněte **Rozumím, že mi aplikace dávku na jídlo nespočítá.** Číslo pak nemusíte doplňovat.
4. Nechte proběhnout ukládání a zkontrolujte jeho výsledek podle další části. Teprve potom pokračujte.

Při volbě s číslem vyžaduje místní brána kladné konečné číslo. Server přijímá **0,1–50 g/U** včetně. Číslo mimo serverové meze proto může umožnit **Další**, ale přesto se neuložit. Požadavek kladnosti ani tyto meze nejsou klinickým doporučením pro vás.

**Teď ji nemám po ruce** není pouze skrytí pole: po úspěšném načtení profilu může tato vědomá volba odeslat prázdnou ruční hodnotu a dřívější ruční ICR na serveru vymazat. Když profil při prvním pokusu nebyl známý, pozdější nové načtení může nejprve převzít jeho stávající číslo a ukázat je místo volby bez hodnoty. Vždy zkontrolujte, která volba a jaké číslo jsou skutečně vidět.

Dokud v otevřeném profilu nevyberete možnost, **Další** nebo **Dokončit teď** vysvětlí, co u ICR chybí. Stejně tak vás upozorní na neplatné číslo nebo nezaškrtnuté potvrzení. **Zpět** zůstává navigací zpět. Průvodce lze ukončit i z dřívější volitelné části bez návštěvy profilu; tato brána tedy není potvrzením, že každý dokončený účet má ruční ICR.

## ISF

V části **ISF — citlivost na inzulín** použijte vlastní ruční hodnotu, nebo zvolte **Teď ji nemám po ruce**. Pole **ISF ručně (mmol/L na 1 j.)** používá **mmol/L na jednu jednotku inzulinu i tehdy, když jinde zobrazujete glykémii v mg/dL**. Hodnotu v mg/dL/U sem nepřepisujte jako stejné číslo.

Server přijímá **0,5–10 mmol/L/U** včetně. ISF nemá stejnou dopřednou bránu ani potvrzovací checkbox jako ICR. Vědomá volba bez ISF může vyčistit dříve uloženou ruční hodnotu. Rozepsané nebo neplatné číslo při volbě „mám“ se vynechá; nepovažujte možnost pokračovat za důkaz jeho uložení.

Odkazy **Co je ICR?** a **Co je ISF?** rozbalují nápovědu. Jejich obecné příklady a text o době potřebné k odhadu nejsou vaše nastavení léčby. Skutečný výběr ručního nebo odhadovaného podkladu má vlastní [kartu ICR a ISF](../medicina/isf.md). Současný fallback používá podmínky pěti evidovaných dnů v posledních čtrnácti dnech; samotný počet dnů není potvrzení úplné evidence nebo vhodnosti osobního odhadu. Tento krok žádnou náhradní hodnotu do pole sám nedosazuje.

## Jak poznat uložení

Změny se zkoušejí ukládat průběžně po **1,2 sekundy bez další editace**. Není zde samostatné **Uložit**. Síť může vyžadovat delší dobu. **Další**, **Zpět** a **Dokončit teď** nejsou potvrzením přijatého profilu.

| Co vidíte | Význam a další krok |
|---|---|
| Žádný ukazatel | Počáteční stav sám nepotvrzuje úspěšné načtení nebo uložení. |
| **Ukládám…** | Probíhá pokus o zápis. Vyčkejte na výsledek, pokud potřebujete ověřit tuto změnu. |
| **Uloženo** | Poslední dokončený průběžný zápis uspěl pro danou revizi. Po další editaci může starší text zůstat krátce zobrazený, než začne nový pokus. |
| **Nepodařilo se uložit. Zkontrolujte připojení.** | Pokus o zápis selhal. Zkontrolujte připojení i hodnoty, jednotky, délku jmen a datum; chybou může být také odmítnutý vstup. Pak použijte **Zkusit znovu**. |
| **Jméno a váha uloženy, ICR/ISF zatím NE — profil se nepodařilo načíst. Můžete pokračovat, ale ICR/ISF uložte znovu.** | Zápis proběhl s vynechanými klinickými poli. Text není inventářem skutečně vyplněných polí. Obnovte spojení a použijte **Zkusit znovu**; poté zkontrolujte případně nově převzaté číslo. |

Opakování zkusí odeslat aktuální hodnoty. Selhání není důkaz, že se na serveru nikdy nic nezměnilo; spojení se může přerušit i kolem odpovědi. Tento formulář nemá vlastní trvalou offline frontu ani volbu vrátit všechny průběžné změny. Po nejistém odchodu otevřete **Menu → Pacientský profil** a ověřte skutečně uložený stav. Tam také později doplníte ICR, ISF a další údaje, které jste v průvodci odložili. Nápovědy kroku **Váš profil** ve starším APK 1.46.0+60 uvádějí „Nastavení → Profil“; tento oddíl Nastavení ale obsahuje jazyk a vzhled, ne zdravotní profil. Nainstalované APK 1.51.0+71 (úprava z 13. 11. 2026) uvádí Menu → Pacientský profil.

## Co znamená Shrnutí

Oddíl **Co je hotové** zjišťuje tyto skupiny:

| Řádek | Jak ho číst | Kam vede **Dodělat** |
|---|---|---|
| Zdroj glykémie | Rozlišuje bez senzoru, zvolený zdroj a výsledek sondy připojení. „Připojeno, data chodí“ nemusí samo dokazovat právě čerstvé měření. | Volba zdroje nebo připojení CGM. |
| Upozornění | Poslední zjištěný stav oprávnění notifikací. | Krok oznámení a baterie. |
| Běh na pozadí | Poslední zjištěná výjimka z omezení baterie. | Krok oznámení a baterie. |
| Režim „Nerušit“ | Zjištěný stav příslušné alarmové cesty. Ani kladná věta o probuzení není zkouškou doručení alarmu ([známý problém V20](../zmeny/zname-problemy.md#průvodce-slibuje-že-vás-noční-alarm-vzbudí)). | Krok Nerušit. |
| ICR | Zda dotaz našel kladnou ruční hodnotu v serverovém profilu. Neověřuje právě rozepsané pole ani všechny možné pozdější odhady kalkulačky. | Váš profil. |

Značka s fajfkou znamená kladný výsledek daného dotazu, vykřičník záporný a otazník **Stav se nepodařilo zjistit**. Neznámý stav není zamítnutí ani potvrzení funkčnosti. **Dodělat** se může nabídnout také u neznámého stavu. Když cíl v dané platformě nebo sestavě neexistuje, tato akce nemusí nikam přejít.

Při prvním načítání vidíte postupový proužek. Checklist nemá vlastní tlačítko obnovy; při chybě může zůstat na načítání nebo zachovat dřívější výsledek. Samotný návrat z jiného kroku nemusí tentýž checklist automaticky znovu ověřit. Aktuální připojení, oprávnění a uložený profil proto kontrolujte také v jejich vlastních nastaveních.

Oddíl **Vaše nastavení** ukazuje cílové rozmezí, trendové prahy a pero podle místního stavu průvodce. Cíl a prahy se zobrazují ve zvolené jednotce glykémie; trendové prahy jsou **hodnoty glykémie**, nikoli rychlost za minutu. Nápis pera neprokazuje nový úspěšný NFC přenos. Tyto řádky samy hodnoty neupravují.

<a id="dalsi-kroky-n16"></a>

### Další vyplněné kroky (kód repozitáře)

V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) Shrnutí pod těmito řádky ukazuje i hodnoty z dalších kroků průvodce:

| Řádek | Co ukazuje |
|---|---|
| **Citlivost na inzulín (ISF)** | Ruční ISF ze serverového profilu v mmol/L na 1 U; při zobrazení v mg/dL přepočet na celé mg/dL. |
| **Čím léčím hypoglykémii** | Názvy položek z katalogu léčby uloženého v telefonu. |
| **Zásoby** | Počet položek v Zásobách, například „Položek: 3“. |
| **Příští kontrola u lékaře** | Datum uložené v telefonu ve tvaru den. měsíc. rok. |
| **Hodinky / prsten** | Zdroje, u kterých jste zvolili, že je používáte. Neznamená to připojení. |

**nevyplněno** znamená, že údaj chybí nebo je nulový. **nezjištěno (zkuste později v Nastavení)** znamená, že se ho nepodařilo zjistit, například bez připojení. Pokud jste katalog léčby vyplnili a vidíte „nevyplněno“, katalog se možná ještě nenačetl do telefonu; zkontrolujte ho v jeho nastavení. Řádky se objeví až po načtení a nedají se odtud upravit. Nic neukládají a nemění výpočet dávky.

## Dobrovolná diagnostika

Na Shrnutí může být karta **Pomoct s laděním aplikace**. Týká se automatické technické diagnostiky `analytics_diagnostics`, nikoli darování dat, tréninku modelu nebo samostatného účelu hlášení pádů. Výchozí místní stav je vypnutý; pokud jste tento účel již dříve povolili, načtení ho může ukázat jako zapnutý.

1. Přečtěte si popis karty. Pokud chcete změnu, přepněte ji a vyčkejte na výsledek; během požadavku nelze přepínat znovu.
2. Při chybě se přepínač v zobrazení vrátí a objeví se **Nastavení se nepodařilo uložit. Zkuste to později v Nastavení → Souhlasy a soukromí dat.**
3. Při nejistotě ověřte stav později v uvedeném nastavení. Přechod na jiný krok ani dokončení průvodce na tento požadavek nečeká.

Souhlas je dobrovolný a dokončení neblokuje. Karta používá krátký popisek, nezobrazuje celé serverové znění a nepředává jeho otisk; přesnou práci s verzí a rozdíl proti opětovnému potvrzení popisují [souhlasy](souhlasy.md). Karta i její chybový text mohou zůstat česky také při jiném jazyku aplikace. Technický popisek není nezávislé ověření všech telemetrických dat.

## Dokončení a návrat

Ze Shrnutí můžete pokračovat **Další** na **Co teď?** a potom **Hotovo**, nebo použít nabízené **Dokončit teď**. V současném kódu repozitáře **Co teď?** napíše, že senzor zatím není připojený, pokud zvolený senzor připojený není; připojit ho lze v **Menu → Senzor**. **Zpět** se vrací v průvodci; nic tím automaticky nevrací na serveru. Přes **Dodělat** se přesunete na opravný krok a odtud pokračujete běžnou navigací. Nápověda Shrnutí dodává, že body s vykřičníkem lze dodělat i později: starší APK 1.46.0+60 uvádí „v Nastavení“, nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71, úprava z 13. 11. 2026) „v Menu“. Stejně se změnila rada pod **Dokončit teď** o pozdějším doladění zbývajících kroků. Není zde samostatné „zpět na shrnutí“ potvrzující uložené opravy.

Po otevření Přehledu ověřte zdroj a čas glykémie, skutečně uložený profil, prahy a oprávnění. Zelené položky Shrnutí ani dokončený průvodce nenahrazují kontrolu těchto konkrétních cest. [Technika navigace a dokončení](../technika/pruvodce-navigace.md) vysvětluje i dílčí selhání po zápisu příznaku dokončení.

Připravené [obrazové scénáře](../media/pruvodce-profil-shrnuti.md) jsou určené pro oddělenou syntetickou instalaci; snímky nejsou pořízené. Návod je použitelný bez obrázků; žádný zdejší příklad není osobní dávkovací doporučení.
