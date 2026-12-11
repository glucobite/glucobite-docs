# Čtení Přehledu a obnova jeho karet

[Uživatelská příručka](README.md) · [Uspořádání Přehledu](prehled.md) · [Senzory](senzory.md) · [Technické souvislosti](../technika/prehled-karty-a-obnova.md) · [Úplná reference](../reference/mobile/prehled-reference.md)

Přehled spojuje aktuální glykémii, průběhový graf, odhad aktivního inzulinu a další informace. Údaje přicházejí z různých míst: z místní historie, ze serveru i z evidence per a senzorů. Obnovená obrazovka proto nemusí obsahovat stejně čerstvé hodnoty ve všech kartách.

Návod popisuje současný zdroj mobilu, včetně obnovy karet po návratu z pozadí ve verzi **1.35.0+49**. Sestavení této verze je doložené v [evidenci vydání](../zmeny/vydani.md); instalace této nové APK na konkrétní telefon se z přítomnosti zdroje ani sestavení neodvozuje. Tato kapitola byla ověřena čtením implementace. Nový průchod na telefonu se neprovedl.

## Otevřít Přehled a zorientovat se

1. V přihlášené aplikaci s dokončeným úvodním nastavením otevřete dole **Přehled**. Pokud aplikace vyžaduje přihlášení nebo průvodce, dokončete příslušný [vstupní postup](prvni-spusteni.md).
2. V horní liště najdete profilový avatar, název Přehled a tlačítko **Upravit přehled**. Avatar otevře profil. Úpravy mění pořadí a viditelnost karet podle [samostatného návodu](prehled.md#upravit-přehled).
3. Pod hlavičkou vyberte **3 h, 12 h nebo 24 h**. Změní se časové okno grafu a místních statistik. Kratší historie se tím nedoplní o neexistující měření.
4. Projděte obsah posunutím dolů. Počet a pořadí karet závisí na nastavení, dostupných datech, připojených integracích a případných varováních. Nezobrazená karta nemusí znamenat nulu nebo bezchybný stav.

Při načítání se může ukázat ukazatel práce. Při chybě datového stavu se místo běžného obsahu zobrazí chybová zpráva. Když neexistuje žádná CGM historie ani aktuální hodnota, uvidíte **Žádná CGM data**, vysvětlení **Připojte CGM zdroj v Menu → Senzor** (starší APK 1.46.0+60 má **Připojte CGM zdroj v Nastavení**) a tlačítko **Nastavit LibreLinkUp**. Toto tlačítko otevře obecné Nastavení. Samo neprovede přihlášení ani připojení senzoru; pokračujte podle [návodu pro senzory](senzory.md). Projektový návod aplikace (kapitola 01) už uvádí nové znění „Připojte CGM zdroj v Menu → Senzor“. Snímky průvodce a Přehledu v kapitole 01 se 13. 11. 2026 pořídily ze zkušebního ladicího sestavení z kódu repozitáře (revize `9e87a7f90`), ne z tehdy nainstalovaného APK 1.46.0+60. Nainstalované APK 1.51.0+71 má totéž znění jako snímky; v telefonu se starším APK 1.46.0+60 uvidíte starší text **Připojte CGM zdroj v Nastavení**.

## Rozlišovat měření a synchronizaci

Časový ukazatel v horní části říká, kdy skončila poslední synchronizace. Klepnutím vyžádáte novou synchronizaci. Starší synchronizace se zvýrazní; částečný přenos má vlastní varovný vzhled. Když poslední čas zatím není známý, současný textový fallback není potvrzením čerstvého přenosu.

Zdroj a stáří u čísla glykémie se vztahují k samotnému měření. Nedávný přenos může obsahovat starou glykémii. Při starších datech se číslo utlumí a šipka trendu zmizí. Nad zobrazovací mezí se číslo nahradí panelem o chybějící aktuální glykémii. [Meze stáří](senzory.md) jsou vysvětlené zvlášť pro zobrazení a pro další použití dat.

Při souběhu čerstvých zdrojů můžete vidět více hodnot se jménem senzoru, stářím, šipkou a jednotkou mmol/L. Není to jejich průměr. Žlutý pruh neshody ukazuje obě odlišné hodnoty. Pruh o problému připojení senzoru nebo přihlášení může být viditelný i vedle čerstvého serverového údaje. Klepnutí vede na příslušné místo nápravy; po návratu aplikace požádá o kontrolu stavu. Podrobnosti řeší [připojení senzorů](senzory.md) a [platnost přihlášení](prihlaseni-platnost.md).

Pokud prioritní senzor přestane poskytovat použitelné údaje a aplikace použije druhý, Přehled tento přechod popíše. Priorita hlavního čísla sama neznamená, že místní graf a statistiky obsahují výhradně tuto rodinu senzoru. [Pravidla vstupů](../medicina/zobrazeni-prehledu.md) popisují jejich odlišný výběr.

## Odpovědět na otázku hlavního senzoru

1. Pokud se objeví otázka **který je pro vás hlavní**, porovnejte uvedené názvy s tím, který senzor chcete používat jako hlavní. Výzva pracuje se známými zdroji dodanými Přehledem.
2. Klepněte na tlačítko vybraného senzoru. Během ukládání jsou volby dočasně vypnuté. Volba se ukládá místně a aplikace se ji pokusí zrcadlit na server. Rodičovský Přehled si znovu načte preferenci.
3. Pokud nechcete vybírat právě nyní, zvolte **Později**. Otázka přejde na méně nápadný připomínací řádek; běžná doba odložení je 24 hodin. Klepnutí na připomínací řádek ji znovu otevře pro tuto obrazovku.
4. Změnu priority lze později řešit také v **Menu → Senzor**. Při výpadku sítě rozlišujte místní volbu a její čekající serverové odeslání podle [návodu priority](senzory.md).

Pokud uložení odkladu selže, může klid platit jen do nového načtení obrazovky. Výzva sama nepřestává hlídat glykémii: text a skutečnou alarmovou volbu určuje společné pravidlo senzorů. Graf má samostatně dokumentovaný výběr vstupů.

## Číst graf a statistiky

Graf ukazuje glykémii v mmol/L v pevném zvoleném časovém okně. Barvy křivky a pásma vycházejí z osobních mezí. Časové popisky zahrnují hodiny i minuty. Čáry dávek představují zaznamenaný inzulin; prostřik pera se v tomto grafu nekreslí. Zelené značky odpovídají jídlům.

Při zapnutém **Vyhlazovat CGM křivku** v Nastavení je průběh vizuálně uhlazený. Text pod grafem rozlišuje **Vyhlazeno** a **Surová data** a nabízí vysvětlení. Naměřené záznamy, velké číslo a vstupy dalších výpočtů se vykreslením nepřepisují. U 24hodinového okna může graf navíc vynechat část bodů. Spojnice přes mezeru nedokládá měření uvnitř této mezery; dotykové odečítání jednotlivých bodů je vypnuté.

**Čas v rozmezí** zobrazuje místní TIR/TBR/TAR a užší TITR; další dlaždice ukazují průměr, minimum a maximum. Nezaměňujte zdejší bodové podíly se serverovým časově váženým reportem. Barvy dlaždic Min a Max navíc používají pevné hranice aplikace, zatímco graf může mít osobní cíle. Přesné [zobrazovací odchylky](../medicina/prehled-vizualni-pravidla.md) a [výpočetní vstupy](../medicina/zobrazeni-prehledu.md) jsou popsané odděleně.

## Co znamenají další karty

| Karta nebo prvek | Význam a podmínky | Co můžete udělat |
|---|---|---|
| Aktivní inzulín (IOB) | Odhad aktivního rychlého inzulinu v U. Běžná hodnota je neutrální; vyšší větve mají varovné barvy. Text nenačtených parametrů a dávka bez známé velikosti jsou odlišná omezení. | **Korekce** otevře související pracovní postup. Při skrytém IOB je dostupná také pod hlavním **+**. Viz [IOB](nastaveni-iob.md) a [korekce](korekce.md). |
| Upozornění při korekci | Textová pravidla využívající čerstvou CGM, poslední jídlo, trend a IOB. Při skrytém IOB mohou zůstat pod CGM. | Zavření textu není záznam dávky ani vypnutí systémových alarmů. Použijte [návod korekce](korekce.md). |
| Náplně per | Evidovaný zbytek inzulinu ve sledovaných perech se známým množstvím. Proužek ubývá, číslo je pro přehled zaokrouhlené na celé U. | Porovnejte se skutečnou evidencí. Změny a doplnění náplně řeší [pera](inzulin-a-pera.md); karta sama nemá editační tlačítko. |
| Životnost senzoru | Doba podle zaznamenaného nasazení a nastavené životnosti. Neměří zbývající přesnost senzoru. Starý neměřící senzor může ustoupit jinému živému. | Klepněte na kartu nebo otevřete **Menu → Senzor** a zkontrolujte [výměnu](zivotnost-senzoru.md). |
| Docházející zásoby | Pouze položky, které server označil za nízké. Senzory ukazuje po kusech, inzulin může uvést přibližné celé dny. | Klepnutí otevře [Zásoby](zasoby.md). Náplň právě používaného pera a sklad jsou dvě evidence. |
| Garmin | Zvolené čtyři veličiny a jejich vlastní dostupnost/stáří. Volba nepoužívat může kartu skrýt; pozastavení mění dohled nad zdrojem. | Nastavení slotů a stavu zařízení popisuje [přehled zdraví](prehled-zdravi.md), [párování Garminu](garmin-parovani.md) a [uspořádání Přehledu](prehled.md). |
| Oura | Readiness, teplotní odchylka a dostupné datum. Odchylka není teplota změřená teploměrem. | Sledujte i datum. Poslední dostupný výsledek může zůstat při výpadku nebo odpovědi bez nového dostupného výsledku. Viz [Oura](oura.md). |
| Možná nemoc nebo zátěž | Text a stupeň ze serveru. Nový výsledek bez detekce banner odstraní; současný klient stejně zpracuje i odpověď, v níž údaj o detekci chybí. | Křížek jej zavře do zániku této instance obrazovky. Zavření nemění zdravotní data. |
| Ranní zátěž | Převzaté skóre a rizikový štítek s datem noci a případnými chybějícími složkami. Příliš starý či příliš neúplný výsledek se skryje. | Včerejší nebo neznámá noc je šedá. Výsledek je informační odhad aplikace. |
| Příští kontrola | Datum a čas z profilu, doprovodně dnes/zítra/počet dnů nebo již proběhlo. | Klepnutí otevře [profil](profil-a-mereni.md), kde lze termín upravit. V blízkosti změny času se řiďte i vypsaným datem. |
| Poslední záznamy | Až sedm samostatných jídel, dávek a léčeb hypa od nejnovějšího. Přiřazené dávky se mohou sečíst u jídla. | **Zobrazit** u skrytých prostřiků je odkryje do změny záložky. Úplnou historii a opravy otevřete v [Deníku](denik.md). |
| Byla to pizza dávka? | Otázka k již zapsané dávce, kterou server nabízí k označení. | Pokračujte podle [označení pizza dávky](pizza-oznaceni.md). |
| Dnešní připomínka zrušena | Informace o zapsané dávce a zrušení konkrétní dnešní připomínky. | Není to požadavek zapsat další dávku; další den tento řádek přestává platit. Viz [denní připomínka dávky](denni-pripominka-davky.md). |

Při nízké hodnotě může horní část nabídnout **Léčba hypo**. Klepnutí otevře dialog pro záznam skutečně přijaté léčby. U příliš starého měření karta neuvádí jeho číslo jako aktuální. Samostatná možnost záznamu zůstává pod **+**; podrobnosti jsou v [léčbě hypoglykémie](lecba-hypo.md).

Pruh o omezeném běhu aplikace se týká zastavených účelů zpracování. Jeho význam a možnosti nápravy jsou v [souhlasech](souhlasy.md). Nelze jej odstranit pouhým přesunutím karet.

## Návrat z pozadí a kontrola nových údajů

1. Jestli mezitím vznikla nová dávka, změnila se náplň nebo server získal nové údaje, vraťte aplikaci ze skutečného pozadí. Typickým případem je návrat z domovské obrazovky telefonu. Pouhé zavření systémového dialogu má pro tuto novou obnovu karet jiný význam.
2. Karty napojené na společnou obnovu dostanou signál, pokud uplynula společná brzda 60 sekund. Počítá se od zaznamenání počátečního načtení některé připojené karty nebo od posledního povoleného signálu. Nejde o samostatné stopky každé karty.
3. Vyčkejte na dokončení konkrétního načítání a zkontrolujte požadovaný údaj. Náplň pera může ukázat nový zbytek, zásoby nový seznam, řádek připomínky se může objevit nebo další den zmizet. Jednotlivé požadavky mohou skončit v jinou chvíli a používat další cache.
4. Ověřte také skutečný záznam v příslušné evidenci. Změna viditelnosti nebo barvy karty nepotvrzuje nový inzulinový zápis, přenos všech dat ani dokončení všech požadavků.

Tento mechanismus neobnovuje každou kartu časovačem každou minutu. Rychlý návrat může ponechat stejné údaje. Pokud načítání skončí výjimkou zachycenou přímo v kartě, mohou zůstat poslední údaje. Některá výchozí úložiště však chybu čtení převedou na prázdný výsledek: může pak zmizet náplň pera nebo evidovaná životnost senzoru, i když dříve byly vidět. Počáteční chyba také může zanechat kartu neviditelnou. Zmizení tedy samo nepotvrzuje prázdnou evidenci ani vyřešené varování. Tyto karty nemají jednotný společný ukazatel stáří ani potvrzení dokončení celé obnovy. Zvláštní omezení má upozornění na dávku bez známé velikosti: výchozí úložiště může chybu čtení převést na prázdný seznam, takže toto upozornění i související skrytá IOB karta mohou zmizet. Jejich zmizení samo nepotvrzuje, že byla dávka vyřešena.

Samotný Přehled navíc spouští další činnosti při každém návratu do popředí, například datovou obnovu bloc nebo sladění připomínek. Tvrzení, že nová společná obnova ignoruje pouhý dialog, se proto nevztahuje na úplně všechny činnosti aplikace.

## Skrytá karta se znovu objevila

V rozvržení lze skrýt přesouvatelné karty. Pokud karta náplně nebo senzoru obsahuje položku vyžadující pozornost, může se přesto zobrazit s poznámkou **Skrytá karta — ukazuje se kvůli varování**. Pak mohou být vidět i další položky stejné karty, které samy nevarují. Zásoby již samy obsahují jen nízké položky. U IOB se tato výjimka týká nevyřešené dávky bez známé velikosti.

Zobrazení výjimky nepřepisuje vaši volbu v editoru. Po zániku její podmínky může karta opět zmizet. Dole je při skrytých kartách odkaz **Skryté karty: … · Upravit**. Přesné nastavení popisuje [uspořádání Přehledu](prehled.md#upravit-přehled).

## Když údaj chybí nebo vypadá starý

| Projev | Co zkontrolovat | Další krok |
|---|---|---|
| Čerstvý sync, ale stará glykémie | Zdroj a čas přímo u CGM, případné připojovací varování. | Otevřete [senzory](senzory.md); stáří přenosu a měření mají odlišný význam. |
| Náplň se po okamžitém návratu nezměnila | Společná 60sekundová brzda a správný záznam dávky/náplně. | Zkontrolujte evidenci pera; po dostatečném odstupu může skutečný návrat vyžádat nové načtení. |
| Zásoby nebo Oura zůstávají stejné | Síť, přihlášení a datum/vlastní stav integrace. | Otevřete příslušnou správu nebo integraci. Zachované poslední údaje nejsou potvrzením úspěšné obnovy. |
| Nemocový banner zmizel | Nový výsledek bez detekce včetně chybějícího údaje v odpovědi, zavření křížkem nebo zánik podmínek zobrazení. | Porovnejte se skutečnými údaji; skrytí banneru není zdravotní závěr. |
| Karta chybí úplně | Prázdná data, skryté rozvržení, nepoužívaná integrace nebo počáteční chyba fetch. | Zkontrolujte editor a příslušnou evidenci; absence karty sama nedokládá nulu. |
| Ve feedu je méně nebo jinak uspořádaných dávek | Seskupení pod jídlem, prime preference a limit sedmi samostatných záznamů. | Otevřete Deník; feed není úplná historie. |
| Dny do kontroly nesouhlasí s očekáváním | Přesné datum a čas z profilu, případně změna letního času. | Ověřte termín v profilu a používejte vypsané datum; omezení odpočtu je popsané v [pravidlech](../medicina/prehled-vizualni-pravidla.md#termin-kontroly). |

Varování u dávky bez známé velikosti a jeho doplnění popisuje [správa inzulinových per](sprava-inzulinovych-per.md#varování-u-aktivního-inzulinu-a-návrhu). Vztah k otázkám nad dávkou a připomínkám vysvětluje [technický přehled dotazů a varování](../technika/prehled-dotazy-a-varovani.md); denní postup je v [připomínce dávky](denni-pripominka-davky.md).

**Návazná kontrola:** [technický tok a chyby načítání](../technika/prehled-karty-a-obnova.md), [význam barev a čísel](../medicina/prehled-vizualni-pravidla.md) a [úplné jednotlivé funkce](../reference/mobile/prehled-reference.md).
