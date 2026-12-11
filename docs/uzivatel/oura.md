# Připojení a používání Oura Ring

[Zdraví a zdroje](zdravi-a-zdroje.md) · [Přehled](prehled.md) · [Účet a data](ucet-a-data.md) · [Jak to funguje](../technika/oura-pripojeni-a-klient.md)

Oura předává GlucoBite údaje o spánku, připravenosti, tepu a podle oprávnění také SpO₂. Nejprve musí údaje přejít z prstenu do cloudu Oura, potom je stáhne server GlucoBite a mobil načte jeho výsledky. Samotná přítomnost prstenu poblíž telefonu tuto cestu nezprovozní.

Návod platí pro současný Android a vlastní přihlášený účet podle [evidence vydání](../zmeny/vydani.md). Před připojením potřebujete dostupný backend, vlastní účet Oura, možnost otevřít externí prohlížeč a server s nastaveným Oura client ID i client secret. Podle režimu serveru je nutný také příslušný [souhlas s integracemi](souhlasy.md). Postup je ověřen proti kódu a skutečným textům; průchod na telefonu čeká.

## Připojit prsten

1. Otevřete **Menu → Zdraví & wearables** a rozbalte **Oura Ring**. Počkejte na načtení stavu.
2. Zvolte **Připojit Oura Ring**. Otevře se externí prohlížeč. Pokud se neotevře, aplikace uvede tuto konkrétní chybu; pokus můžete spustit znovu.
3. Přihlaste se v Oura a dokončete udělení přístupu. Povolení přístupu je samostatný krok od přihlášení do GlucoBite.
4. Po návratové stránce se vraťte do GlucoBite. Stránka sama aplikaci neotevře. Mobil začíná ověřovat stav už po úspěšném otevření přihlašovací adresy, takže běžné ověřovací okno může proběhnout ještě během pobytu v prohlížeči. Obvykle používá přibližně patnáctisekundové okno; pomalá odpověď může ověření prodloužit. Úspěšné první spojení potvrdí zprávou **Oura připojena ✅**. Při pozdějším návratu s varovnou poznámkou zkusí stav znovu; případně použijte **Obnovit stav**, pokud je nabídnuto.
5. Přečtěte stav karty a seznam oprávnění. Potom můžete použít **Synchronizovat** a zkontrolovat výsledek stahování.

**Připojení se zatím nepotvrdilo** není potvrzení selhání. Pokud jste autorizaci dokončili, použijte po chvíli **Obnovit stav**. Ověření mohlo skončit dříve než zápis na server. Nezakládejte kvůli této zprávě další účet. Při hlášení neplatného nebo prošlého přihlašovacího odkazu začněte připojení znovu v aplikaci; jednorázový odkaz platí přibližně deset minut a použitý pokus se neobnovuje. Záložní podepsaný odkaz lze po výpadku databáze ověřit i po restartu, ale to samo nepotvrzuje dokončené připojení.

Autorizaci můžete opustit a vrátit se do aplikace bez dokončení. V takovém případě nečekejte nové potvrzené propojení; obnovte stav, abyste odlišili původní připojení od nového pokusu.

## Přečíst stav a doplnit oprávnění

| Co vidíte | Co to znamená a co udělat |
|---|---|
| Načítání | Počkejte na odpověď. Samotný běžící ukazatel nepotvrzuje propojení. |
| Stav se nepodařilo zjistit | Poslední stav nebyl načten; dřívější badge může zůstat zobrazený a nemusí být aktuální. Je-li nabídnuto **Obnovit stav**, použijte je. Jinak můžete kartu sbalit a znovu rozbalit pro nové načtení. Samotné varování neprokazuje zrušení připojení. |
| Připojení nebo ruční synchronizace skončí chybou konfigurace | Server bez současně neprázdného Oura client ID a client secret odpovídá chybou 503 a vlastním `reason_code`. Současný mobil ale tato pole ve stavovém modelu nepřebírá a při vytváření přihlašovací URL zachytí obecnou síťovou výjimku; nelze proto slíbit přesnou větu „Oura není na tomto serveru nastavená“. Opakování konfiguraci nedoplní — obraťte se na správce vlastní instance. Stav a odpojení mohou zůstat dostupné. |
| Připojeno, seznam oprávnění je známý | Na serveru existuje nastavení integrace. Ověřte také výsledek synchronizace a datum údajů. |
| Rozsah oprávnění neznámý | Z této odpovědi nelze ověřit úplnost přístupu, například ke SpO₂. |
| Chybí SpO₂ | Ostatní kategorie mohou přicházet. Použijte **Znovu udělit oprávnění**, dokončete souhlas v Oura včetně SpO₂ a ověřte obnovený stav. |
| Připojení vypršelo | Použijte **Odpojit** a potom **Připojit znovu**, dokončete autorizaci a zkontrolujte stav. Obnovení obrazovky samo nevrátí zrušené oprávnění. |

Stav připojení, rozsah oprávnění a čerstvost dat jsou tři různé otázky. Připojeno samo nezaručuje, že poslední noc už dorazila. Změnu oprávnění dokončujte ve stejné kartě; potvrzení nového oprávnění nemusí mít stejnou krátkou zprávu jako první připojení.

## Ručně stáhnout data

1. Ve stejné připojené kartě zvolte **Synchronizovat**. Během požadavku je tlačítko stahování obsazené.
2. Přečtěte zprávu se stavem a počty pro spánek, připravenost, tep a SpO₂. Nehodnoťte výsledek jen podle barvy.
3. Při částečném výsledku přečtěte také vypsané kategorie chyb. Pokus lze zopakovat; pokud problém trvá nebo karta hlásí vypršení připojení, obnovte autorizaci podle předchozího oddílu.
4. V Přehledu zkontrolujte datum noci a dostupnost potřebné hodnoty. Samotná zpráva o stahování není důkazem, že se obnovilo každé zobrazení.

**Sync OK** znamená výsledek požadavku, nikoli nové měření ve všech kategoriích. **Sync přeskočen** neznamená nově stažená data. **Sync proběhl ČÁSTEČNĚ** neprokazuje úspěch kategorií uvedených mezi chybami. Nula zpracovaných řádků není nulová hodnota zdraví. Při chybě přístupu nebo spojení se zobrazuje samostatná zpráva; bez dostupného serveru nové údaje touto cestou nezískáte.

Ruční synchronizace znovu načte diagnostický stav připojení. Nezajišťuje sama okamžité překreslení všech odznaků Přehledu. Pokud stále čtete starou hodnotu, porovnejte její datum a vyčkejte na nové načtení; nevyvozujte nové měření jen z úspěšné zprávy.

Výsledek pod tlačítky zůstává jen v právě otevřeném obsahu karty. Sbalení položky nebo odchod ze stránky jej může odstranit; při novém rozbalení se načte stav znovu. Nejde o trvalý seznam všech synchronizací. Nové načtení stavu samo nestahuje další zdravotní data z Oury.

## Oura už má nová data, GlucoBite ještě ne

Nejprve ověřte, že údaje dorazily do účtu Oura, a potom použijte ruční postup výše. Současný pravidelný sběr GlucoBite má mezi pokusy přibližně třicetiminutové čekání; doba práce interval prodlužuje. Není to záruka přenosu do půl hodiny.

Při vytvoření Přehledu a návratu aplikace do popředí mobil navíc požádá o doplnění Oury. Opakované pokusy omezuje na deset minut. Server může odpovědět, že nedávno dokončil pokus, aniž by nyní stahoval. Má-li uložený token, ale chybí serverová konfigurace Oury, vrátí datový stav chyby `oura_not_configured` bez volání poskytovatele. Starší backend bez této trasy se přeskočí bez chybového dialogu. Po dokončeném nebo částečném stahování může tato cesta vyvolat nové načtení odznaku Oury, panelu nemoci a ranní zátěže; i jejich následné čtení může samostatně selhat.

Poslední spánek a připravenost v jednom souhrnu mohou pocházet ze dvou různých nocí. Datum souhrnu proto není potvrzením společného stáří každé hodnoty. Ranní zátěž rozlišuje dnešní, včerejší, starší a neznámou noc. Chybějící údaj nebo nedostupný výsledek se nesmí vykládat jako nula či normální nález. [Význam hodnot a stáří](../medicina/oura-hodnoty-a-stari.md) a [časování sběru](../technika/oura-synchronizace.md).

## Odpojit a ověřit výsledek

1. V kartě Oura zvolte **Odpojit**. V současné obsluze není samostatné potvrzení této akce.
2. Ověřte nově načtený stav při dalším otevření karty; pokud je nabídnuto **Obnovit stav**, použijte je. Chyba odpojení může zůstat bez zprávy, takže samotné klepnutí není spolehlivá kontrola úspěchu.
3. Chcete-li integraci obnovit, projděte nové připojení od začátku.

Odpojení integrace není výmaz již uložené zdravotní historie. Volba **Nepoužívám** v přehledu zdrojů mění hlídání a zobrazení, nikoli toto serverové připojení. Výmaz vlastních dat má [samostatný postup](ucet-a-data.md).

Skóre Oura zůstávají údaji poskytovatele. Známky nemoci a ranní zátěž přidává GlucoBite; úspěšný přenos sám nedokládá jejich klinickou vhodnost ani neurčuje změnu léčby. Pro denní souhrny se uplatňuje [priorita zdrojů](zdravi-a-zdroje.md).

**Kontrola návodu:** současný celý OuraConnectionTile má samostatně popsaných [38 jednotek, pole a parametry](../reference/mobile/oura-pripojovaci-dlazdice.md) a [přesný mobilní tok](../technika/oura-pripojeni-v-mobilu.md). Nové příklady jsou pouze ručně odvozené a neprovedené. Původních 111 izolovaných kontrol klienta/routeru zůstává historickým důkazem svého rozsahu; nebyly znovu spuštěny ani připsány widgetu. Skutečný OAuth a telefonní průchod čekají. Scénáře snímků zahrnují první připojení, neznámý stav, chybějící SpO₂, vypršení, částečný sync a odpojení. Vlastník: integrace Oura.


## Jak report používá noční údaje

Skóre spánku a jedna teplotní souvislost se párují s TIR následujícího dne, zatímco tep a HRV s TIR stejného dne. Trend HRV používá poslední platné hodnoty, nemusí proto znamenat úplný souvislý týden. Pro ranní okno se z uloženého konce spánku vybírá probuzení; bez něj má report časovou náhradu, ne domyšlený konec spánku. [Přesné párování a hranice](../technika/report-oura-a-rano.md).

[Jak server skutečně načítá jednotlivé kategorie](../technika/oura-provider-auth.md) vysvětluje také meze zprávy Sync OK. Například chybějící SpO₂ nebo neúplný tepový rozsah nemusí samy změnit souhrnný stav na částečný. Rozhoduje dostupný údaj a jeho datum, ne samotná zpráva o dokončení.

Ranní ukazatel 0–100 není procentní pravděpodobnost. Text Ranní predikce odpovídá současnému rozhraní, ale jeho predikční schopnost tím není prokázána. Signál možné nemoci je informativní; chybějící nebo negativní výsledek nemoc nevylučuje. [Podrobný výklad a odborné meze](../medicina/ranni-zatez-nemoc-upozorneni.md).


