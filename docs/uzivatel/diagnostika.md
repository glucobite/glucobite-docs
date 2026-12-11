# Diagnostika a předání podkladů k chybě

[Nastavení](nastaveni.md) · [Upozornění](upozorneni.md) · [Synchronizace](../technika/synchronizace.md) · [Uživatelská příručka](README.md)

Otevřete **Nastavení → Podpora → Diagnostika / Export logů**. Obrazovka ukazuje posledních nejvýše 500 řádků zachycených v tomto běhu aplikace. **Obnovit** načte současný stav; nejde o opravu chyby ani restart synchronizace.

Tato položka podpory je dostupná běžnou cestou po přihlášení a dokončení průvodce. Nevyžaduje sedm klepnutí na verzi ani otevření vývojářské stránky. Přesná dostupnost je ověřená podle aktuální navigace; telefonní průchod konkrétním APK zatím nebyl proveden.

Vývojářská stránka `/debug` je samostatná cesta pouze v debug sestavení. Její tlačítko **Export debug log** připravuje surový souhrn stavu a logů, který nepoužívá zdejší společné maskování a může nést identifikační nebo zdravotní položky. Samotné otevření systémového sdílení nepotvrzuje doručení. [Rozdíl obou cest a přesné meze](../technika/debug-pocty-sync-export.md) pomáhají předejít záměně; pro běžnou podporu použijte postup na této stránce.

## Jak připravit podklady

1. Poznamenejte si, co jste chtěli udělat, přibližný čas a co aplikace skutečně ukázala. Rozlišujte například „nepřišla nová glykémie“ a „při nové glykémii nepřišlo upozornění“.
2. Po problému otevřete diagnostiku. **Kopírovat** vloží kompletní textový souhrn do schránky. **Exportovat diagnostiku** vytvoří dočasný textový soubor a otevře systémové sdílení.
3. Před předáním obsah prohlédněte. Automatické maskování rozpoznává řadu citlivých vzorů, ale není zárukou odstranění každého volného textu, identifikátoru nebo tajného odkazu. Nepřidávejte hesla ani veřejný reportový token do popisu chyby.
   Konkrétní BLE řádek nyní maskuje MAC na poslední bajt a přihlašovací řádek už nevypisuje celé tělo chyby 422, ale tyto úzké opravy nejsou univerzální anonymizace: ladicí NFC stránka může dál držet a zobrazit UID a okolní exception logy mají vlastní obsah. [Přesné meze](mobilni-ochrany-r1-md.md#soukromi-ladicich-udaju-senzoru).
4. Ve sdílecím dialogu vyberte zamýšleného příjemce nebo úložiště. Zrušení dialogu soubor nikomu neodešle; vytvořená dočasná kopie může v telefonu zůstat.

Načítání/export se vzájemně blokují, aby nevznikalo více souběžných operací. Chyba kopírování či exportu se zobrazí v krátkém oznámení; lze zkusit druhou cestu. Prázdný výpis není důkaz, že se problém nestal — paměťový log může začínat až po restartu nebo může být starší část odsunuta novějšími řádky.

<a id="nahlasit-problem"></a>
## Nahlásit problém

**Dostupnost:** v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) (u majitele od 7. 12. 2026); kontrola této položky na telefonu podle projektu ještě čeká. V předchozím APK 1.44.0+58 tato položka není.

Otevřete **Nastavení → Podpora → Nahlásit problém**. Aplikace připraví technický balíček a ukáže ho celý v náhledu. Sama nic neodešle a nenaváže žádné spojení se servery projektu.

1. Přečtěte celý náhled. Balíček obsahuje čas vytvoření (UTC), verzi a sestavení aplikace, výrobce a model telefonu, verzi Androidu a nejvýše 40 posledních chybových řádků z paměťového logu. Verzi serveru aplikace nezná; správce ji najde v dohledu na stránce Systém.
2. Řádky prošly maskováním. Adresa vašeho serveru, odkazy, IP adresy, běžná jména počítačů a dlouhé tokeny se nahradí značkami (`<server>`, `<odkaz>`, `<ip>`, `<host>`, `<redacted>`). Řádek se zdravotní hodnotou (`<phi>`) se vynechá celý. Maskování se pokouší odstranit jen známé citlivé vzory; osobní či zdravotní údaje v balíčku zůstat mohou, proto je náhled povinný a před odesláním ho zkontrolujte celý ([známý problém V17](../zmeny/zname-problemy.md#poučení-o-hlášení-chyb-přeceňuje-odstranění-zdravotních-údajů)).
3. Zaškrtněte **Náhled je zkontrolovaný a nejsou v něm osobní ani zdravotní údaje**. Bez toho zůstanou tlačítka vypnutá.
4. Zvolte **Odeslat e-mailem**. Otevře se vaše poštovní aplikace s vyplněným předmětem, adresou projektu a balíčkem v textu. Nad balíček dopište, co se stalo a kdy, bez glykémií, dávek a jmen. Zprávu odešlete sami v poště. Když se pošta neotevře, aplikace ukáže adresu a nabídne systémové sdílení.
5. Nebo zvolte **Sdílet jinou aplikací** a vyberte aplikaci i příjemce sami.

Návrat z pošty nebo ze sdílení nepotvrzuje, že zpráva odešla. Balíček se nikam neukládá; při dalším otevření obrazovky se sestaví znovu. Postup je ověřený jen čtením zdroje, na telefonu zatím ne. [Reference modulů](../reference/mobile/diagnostika.md#nahlasit-problem).

<a id="stavy-ovladani"></a>
## Stavy ovládání a potvrzení

| Co právě vidíte | Co to znamená a jak pokračovat |
|---|---|
| „Zatím žádné zachycené logy.“ | Zobrazený seznam je prázdný. Samotná absence řádků nepopírá předchozí problém. |
| „Zobrazeno posledních … z … řádků.“ | Na stránce je nejvýše 500 posledních řádků; tlačítka připravují celý dostupný souhrn. Novější stav načtete přes Obnovit. |
| Tlačítka jsou vypnutá a u exportu je indikátor průběhu | Probíhá kopírování nebo export. Stejný indikátor se používá pro obě operace; nejde o potvrzené odesílání příjemci. |
| „Diagnostika zkopírována do schránky“ | Volání zápisu do schránky dokončilo. Před vložením a předáním zkontrolujte celý obsah. |
| „Kopírování selhalo: …“ nebo „Export selhal: …“ | Operace skončila chybou; po jejím doběhnutí se ovládání opět zpřístupní. Chybová zpráva může nést technický detail. |
| Otevřený systémový výběr sdílení | Byl připraven dočasný textový soubor. Samotné otevření ani návrat dialogu nedokládají jeho převzetí zamýšleným příjemcem. |

Na obrazovce není tlačítko pro výmaz celé historie. Běžné Zpět vás vrací do předchozí navigace; nemaže zachycené řádky ani samo neodvolává souhlas s další telemetrií. Čtyři plánované ilustrační scénáře pokrývají prázdný výpis, částečný souhrn, kopírování a zrušené systémové sdílení. Snímky ani skutečné ověření těchto kroků na telefonu zatím nejsou pořízené.

## Co souhrn obsahuje

| Oddíl | Význam |
|---|---|
| Čas, verze, platforma a sestavení | Rozlišení prostředí a přepočtu místního času proti UTC. |
| Stav synchronizace | Poslední úplný úspěch, poslední pokus, částečný výsledek a chyba. Pokus ani částečný přenos není úplným úspěchem. |
| Běh na pozadí | Čas skutečného CGM měření, čas služby, pojistky a popředí, poslední odeslání a chyby. Starší pole „success“ je čas cyklu, nikoli automaticky čerstvé měření. |
| Telemetrie chyb | Stav příslušného souhlasu, počet čekajících zpráv, poslední odeslání, chyby a zahození při přeplnění fronty. |
| Čtení pera | Dostupná historie diagnostiky NFC čtení; čítače pomáhají odlišit přečtení od uložení záznamů. |
| Logy | Zachycené technické řádky, při zobrazení a exportu maskované společným filtrem. |

Paměťový buffer drží nejvýše 2 000 řádků, jednotlivý vstupní řádek ořízne po 2 000 znacích. Export obsahuje celý dostupný buffer, nejen 500 zobrazených řádků. Obrazovka není úplným Android systémovým logem ani zálohou databáze. Ruční export diagnostiky a automatická telemetrie chyb mají rozdílnou cestu; samotné otevření této stránky není odesláním všeho správci.

## Co automatické maskování dělá

Rozpoznané tokeny, hesla, e-maily, klíče, některé zdravotní hodnoty a volné textové položky nahrazuje značkami jako `<redacted>` nebo `<phi>`. Rozpoznané sériové číslo pera/senzoru mění na krátký otisk `sn#…`, který umožňuje spojit technické události téhož identifikátoru bez jeho přímého vypsání. Nejde o úplnou anonymitu ani o nevratnost pro libovolně malý prostor známých identifikátorů.

Maskování se aplikuje při čtení výpisu a exportu, nikoli při každém prvotním zápisu do paměťového bufferu. Výpadek jednoho oddílu souhrnu se zaznamená jako nedostupnost tohoto oddílu; ostatní mohou zůstat použitelné. Ze souhrnu proto vždy uveďte, co se skutečně podařilo získat.

**ID:** U-DIAGNOSTICS-01. **Vlastník:** mobil / podpora. **Stav:** statická kontrola stránky, sběru a redakce; reálný export telefonu a přenos příjemci neproveden. **Vydání:** [evidence](../zmeny/vydani.md). **Podklady:** `DiagnosticsPage`, `DiagnosticsService`, `log_redaction.dart`; následná telemetrie se popisuje odděleně.

[HTTP diagnostika](../technika/http-telemetrie.md) vymezuje zaznamenané chyby a očekávané duplicity. Chybějící 401/426 v této telemetrii nedokládá bezchybnou relaci.

Podrobnosti o rozdílu mezi **smazáním historie** a **odvoláním dalšího sběru**, včetně odlišného zacházení se serverovými záznamy, vysvětluje [diagnostické úložiště a výmaz](../technika/diagnostika-vymaz.md). Úspěšné odstranění historie samo nepřepíná souhlas.

## Automatické hlášení a jeho omezení

Souhlas **Hlášení chyb a pádů** dovoluje samostatné automatické hlášení vybraných chyb. Aplikace jej může odeslat přímo při chybě bez dalšího dialogu. Při neúspěchu drží až 20 zpráv pro další pokus. To je jiná funkce než zdejší tlačítko Exportovat diagnostiku.

Tato crash cesta maskuje vybraná hesla,tokeny a e-maily,ale nepoužívá stejný filtr jako běžná technická telemetrie. Zdravotní údaj nebo identifikátor obsažený v textu chyby nemusí odstranit ani následný server. Poučení v zásadách slibuje odstranění zdravotních hodnot obecněji, než filtr umí ([známý problém V17](../zmeny/zname-problemy.md#poučení-o-hlášení-chyb-přeceňuje-odstranění-zdravotních-údajů)). Pokud tuto cestu nechcete povolit,spravujte její samostatný účel v [Souhlasech](souhlasy.md). Návod nepovažuje automatické hlášení za zaručeně anonymní zprávu.

**Automatické hlášení technických chyb** má vlastní souhlas a dávkovou frontu. Místní počet ukazuje čekající řádky,nikoli všechny opakované výskyty. Údaj „Poslední úspěšné odeslání“ může vzniknout také při vyřazení vadné dávky; sám nepotvrzuje přijetí každé chyby na serveru. Ani 2xx u hlášení pádu nepotvrzuje doručení e-mailu správci. Při řešení konkrétního problému proto uveďte také čas a viditelný výsledek a použijte ruční podklady podle postupu výše.

[Podrobný technický výklad](../technika/diagnostika-mobil.md) rozlišuje všechny tři cesty. Čtvrtou, ruční cestu **Nahlásit problém** popisuje [oddíl výše](#nahlasit-problem). Jejich řídicí logika byla ověřena izolovaně; skutečný telefonní export,schránka a doručení příjemci zatím ověřené nejsou.

Samotné otevření aplikace není kontrolou úplné přípravy pozadí. Při pochybnostech porovnejte čas posledního měření, časy cyklů a poslední chybu; [technický výklad spouštění](../technika/cgm-zivotni-cyklus.md) odlišuje připravenou konfiguraci, požadavek na službu a provedený sběr.
