# Souhlasy, nové znění a omezení zpracování

[Nastavení](nastaveni.md) · [Účet a data](ucet-a-data.md) · [Sdílení reportu](report-a-sdileni.md) · [Technické brány](../technika/souhlasy.md)

Otevřete **Nastavení → Souhlasy a soukromí dat**. Stav se načítá ze serveru. Při chybě obnovte připojení a načtení; chybová odpověď sama nemusí prokázat, zda server rozhodnutí uložil, proto stav znovu načtěte. Souhlas, systémové oprávnění Androidu, připojení ke cloudové službě a preference „tento zdroj používám“ jsou čtyři odlišné věci.

## Osm účelů: šest přepínačů a dva odkazy

| Účel | K čemu se v systému používá |
|---|---|
| Analýza dat pro vaši péči | Zpracování zdravotních záznamů. Při zapnutém serverovém vynucování jsou tímto účelem chráněna mimo jiné rozhraní pro glykémii, inzulin, jídla a některá měření. Odvolání proto nelze chápat jen jako skrytí statistiky. |
| Trénink modelu (pseudonymizovaně) | Souhlas s použitím dat ve vývojové / trénovací větvi. Pseudonymizace není zárukou anonymity; systém používá identifikátory a evidenci vyřazení. Nezapíná automaticky nový model ve vašem dávkování. |
| Zpracování výsledků a dokumentů | Přístup ke zpracování laboratorních hodnot a příloh podle konfigurace serveru. Odvolání není automatickým smazáním těchto dokumentů. |
| Propojení s dalšími službami | Připojování a čtení vybraných externích zdrojů. Odvolání může zastavit sběr glykémie; níže je zvláštní potvrzovací postup i známé omezení. |
| Hlášení chyb a pádů | Povolení samostatného automatického hlášení vybraných pádů. Po chybě může aplikace zprávu odeslat bez dalšího ručního potvrzení. Tato cesta se liší od ručního exportu logů i od dávkové technické telemetrie; její maskování má [známé meze](diagnostika.md). |
| Automatické hlášení technických chyb | Samostatná volitelná telemetrie technických událostí. Při odvolání systém zastavuje tuto cestu a provádí odstranění / odpojení příslušných serverových diagnostických záznamů. Výchozí stav bez souhlasu je vypnuto. |
| Darování dat pro výzkum | Stav a odkaz do samostatného darování; na tomto seznamu nemá běžný přepínač. |
| Darování: těhotenství a cyklus | Vlastní stav souhlasu a odkaz do stejné stránky darování; pouhé otevření není grant ani revokace cyklového souhlasu. |

Server může mít zapnuté nebo vypnuté obecné vynucování souhlasů. Proto stejný přepínač nemusí ve dvou různých instalacích způsobit úplně stejný rozsah odmítnutých operací. Automatická diagnostika má vlastní kontrolu, která při chybě či chybějícím souhlasu nepovolí odesílání. [Technická matice](../technika/souhlasy.md) uvádí přesné rozdíly a současné mezery.

## Darování a zvláštní cyklový souhlas

Obě darovací karty otevřou stejnou stránku. Zvláštní souhlas cyklu se zapíná přes vlastní text v průvodci. Vypnutí již zapnuté kategorie v editoru pouze mění rozsah dalších balíčků, nikoli grantový záznam. Pro aktuálně udělený cyklový souhlas bez potřeby nového znění není v těchto doložených UI cestách samostatné odvolání jen tohoto grantu. Celkové odvolání darování je jiná operace. [Podrobný průchod](souhlasy-cyklus-a-darovani.md) vysvětluje volby, návrat, chyby a současnou hranici.

## Udělení a odvolání

Před zapnutím si přečtěte popis účelu. Běžný přepínač ukazuje krátké vysvětlení; automaticky před vámi neotevře celé serverové znění. Pokusí se zjistit jeho verzi a odešle rozhodnutí. Pokud čeká nové rozhodnutí, použijte **Zobrazit nové znění**: samostatná stránka ukáže celý dostupný text a dovolí rozhodnout o každém účelu. Při odmítnutí zastaralé verze obnovte stránku a znění znovu načtěte. Chybějící text ani pouhé zavření informačního dialogu neznamená udělení souhlasu.

U většiny účelů se při vypnutí nejprve zobrazí dopad s tlačítky **Nechat zapnuté** a **Přesto odvolat**. Zrušení ponechá předchozí stav. Během odesílání se daný přepínač zablokuje; při chybě aplikace obnoví dřívější zobrazení a ukáže hlášení. Po nejasném síťovém výpadku stav znovu načtěte, protože server mohl změnu přijmout ještě před ztrátou odpovědi.

U **Propojení s dalšími službami** se nejprve ověřuje dopad na serveru. Pokud jsou rozpoznány aktivní nebo nejisté integrace, objeví se **Odvoláním se zastaví sběr dat**, seznam zdrojů a upozornění na alarmy. **Odvolat a zastavit sběr** odešle druhý potvrzený požadavek. Při zrušení se odvolání neprovede. Pokud server nenajde žádnou takovou integraci, může odvolání proběhnout bez tohoto druhého dialogu.

**Jestliže přestane přicházet jediný zdroj glykémie, GlucoBite nemá čerstvá data pro vyhodnocení alarmu.** Obecná věta o zachování alarmů při obnově znění neplatí jako záruka pokračování sběru po výslovném odpojení zdroje. Před odvoláním zvažte jeho konkrétní dopad na používaný zdroj.

Současná odpojovací implementace rozpoznává cloudové záznamy Libre, Dexcom, Oura a starší Garmin Connect. Není doloženo, že tím zruší i dnešní token Garmin widgetu nebo vymaže přihlašovací údaje přímo v telefonu. **Odvolání tohoto souhlasu proto nepoužívejte jako jediný doklad, že všechna zařízení přestala data posílat.** Zkontrolujte stav konkrétní integrace a při požadovaném odpojení použijte také její vlastní funkci odpojení. Historická zdravotní data zůstávají; jejich výmaz je samostatná operace.

## Když se změní znění

Při potřebě nového rozhodnutí se může otevřít samostatná stránka se skutečným textem serveru, účelem, verzí a případným číslem dříve přijaté verze. Celý starý text se zde nezobrazuje. Každý účel vyřídíte zvlášť: **Souhlasím s novým zněním**, **Odvolat souhlas**, případně **Souhlasím / Nesouhlasím**, pokud ještě udělen nebyl. Po vyřízení všech položek se stránka uzavře. **Rozhodnu se později** stránku opustí bez udělení souhlasu.

Automatické výzvy se místně omezují na tři evidovaná nabídnutí pro účel a verzi s odstupem alespoň 20 hodin. Ruční **Zobrazit nové znění** v nastavení tyto limity i místní značku dřívějšího rozhodnutí obchází. Načtení textu může selhat a neznamená nové rozhodnutí. Server vrací jazyk skutečně použitého textu, který může být českým náhradním zněním, pokud požadovaný překlad chybí.

Pokud daná instalace zapíná lhůtu pro obnovu, stránka ukáže její délku a účely, které mohou být po ní pozastaveny. Výchozí konfigurace má délku 10 dní, ale **samotné automatické pozastavení je ve výchozím stavu vypnuté**; rozhodující je údaj konkrétního serveru. Lhůta se počítá od vzniku nového serverového znění, nikoli od vašeho prvního otevření. Údaj „zbývá 0 dní“ ještě nemusí znamenat pozastavení; jeho skutečný stav se zobrazuje zvlášť. Automatická lhůta se nevztahuje na vypnutí příjmu senzoru a základní péče. V aktuálním jmenném seznamu jsou trénink, laboratoř, oba druhy hlášení chyb, obecné darování a zvláštní darování údajů o těhotenství/cyklu. Mohou být po lhůtě pozastaveny, pokud je tato serverová funkce skutečně zapnutá. Pozastavení cyklového účelu není samo o sobě odvolání grantu; další nakládání s cyklovými údaji určuje příslušná darovací brána.

Při skutečně pozastavených účelech přehled zobrazí pruh **Aplikace neběží celá** a nastavení kartu **Něco jsme pozastavili**. Otevřete aktuální text a rozhodněte se. Obnovení potvrzením neznamená zpětné doručení dříve chybějícího měření ani automatické přihlášení již odpojené integrace.

Jednorázový dialog **Aplikace teď neběží celá** se nemusí znovu objevit po neúspěšném otevření. Také nepřítomnost pruhu sama nepotvrzuje, že kontrola serveru proběhla úspěšně. Stav můžete vždy zkusit znovu načíst v **Nastavení → Souhlasy a soukromí dat**. Po zapnutí přepínače obnovte stránku, pokud na ní zůstalo staré upozornění na nové znění nebo pozastavení.

## Připomínka v telefonu

Při zapnuté serverové lhůtě může aplikace naplánovat až tři administrativní připomínky. Jejich absence neznamená, že je všechno vyřízené: plán je společný a rozhodnutí o jedné položce může zrušit i ostatní naplánované připomínky. Ručně se ke stavu kdykoli vraťte přes **Souhlasy a soukromí dat**.

První připomínka může v současné implementaci uvést celkovou délku lhůty, i když již část uplynula. Například text může mluvit o deseti dnech, zatímco server hlásí zbývající tři. Řiďte se aktuálně načteným údajem na stránce souhlasů. Potvrzení souhlasu není potvrzením doručení oznámení ani funkčnosti alarmů; ty závisejí také na čerstvých datech, oprávněních a stavu telefonu.

[Technické podrobnosti mobilní vrstvy](../technika/souhlasy-mobil.md) vysvětlují omezení plánování, výpadky a rozdíl místního přepínače od serverového rozhodnutí.

## Co souhlasy nenahrazují

Vydání veřejného [reportového odkazu](report-a-sdileni.md) se potvrzuje při každém vytvoření; v současném seznamu není samostatný přepínač sdílení reportu. Již vydaný odkaz odvolejte ve **Vydaných odkazech**. Souhlas v GlucoBite také neuděluje systémová oprávnění Health Connectu, Bluetooth nebo notifikací a neprovádí souhlas na externí přihlašovací stránce Oura.

**ID:** U-CONSENTS-01. **Vlastník:** účet / souhlasy. **Stav:** statická kontrola UI, služeb a implementovaných bran; konkrétní nasazené příznaky nebyly čteny ze soukromé konfigurace a skutečné odvolání nebylo provedeno. **Vydání:** [evidence](../zmeny/vydani.md). **Implementace:** `ConsentsPage`, `ReconsentPage`, `ConsentsRepository`, `ConsentService`, `reconsent_policy`, `integrations_disconnect`.


[Podrobný serverový výklad](../technika/souhlasy-server.md) uvádí verze, náhradní jazyky a známé meze. Aktuální katalog je český; jiný jazyk aplikace nezaručuje přeložené znění souhlasu.

Doplňkové [události používání](../technika/udalosti-aplikace.md), například nabídnutí a potvrzení návrhu dávky, se liší od technických hlášení chyb. Mohou obsahovat zdravotní kontext a server je přijímá podle účelu care_analytics a doloženého režimu vynucování. Vypnutí nepovinné technické diagnostiky proto nelze vykládat jako vypnutí všech záznamů souvisejících s péčí.
