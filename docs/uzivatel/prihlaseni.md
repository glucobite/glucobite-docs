# Přihlášení, opakování a odemknutí zařízením

[Uživatelská příručka](README.md) · [První nastavení](prvni-spusteni.md) · [Účet a data](ucet-a-data.md) · [Aktualizace](aktualizace.md)

Přihlašovací obrazovka nejprve zkusí obnovit nedávnou relaci. Při úspěchu přejde do aplikace; další obrazovku může určit stav prvního nastavení či jiné brány. Při neúspěchu nabídne e-mail a heslo a podle uloženého stavu další možnosti.

## Ke kterému serveru se přihlašujete

Nad e-mailem a heslem je uveden **Server**. Pokud aplikace adresu nezná, musíte nejprve zadat kořenovou HTTPS adresu svého GlucoBite serveru, například `https://moje-domena.example`. Adresu můžete také načíst ikonou **Načíst QR kód** na konci pole **Server**; QR kód vám dá správce serveru. Aplikace naskenovanou adresu ukáže v dialogu **Použít tuto adresu serveru?** a po volbě **Použít** ji vyplní do pole. Uloží ji teprve volba **Ověřit a uložit** (text dialogu ji zkracuje na „Uložit“). V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) to připomíná i nápověda pod polem **Server**: **Napište adresu serveru a klepněte na „Ověřit a uložit“. Teprve potom se přihlaste nebo založte účet.** QR kód, který obsahuje víc než samotnou adresu (cestu, parametry nebo přihlašovací údaje), aplikace nepoužije. Adresa nesmí obsahovat další cestu, dotaz ani přihlašovací údaje; okrajové mezery a koncové lomítko aplikace při uložení odstraní.

Volba **Ověřit a uložit** nejprve zkontroluje, zda na adrese odpovídá GlucoBite. Rozlišuje neplatnou či nepovolenou adresu, nedostupný server a adresu, na které GlucoBite neběží. Samotné zobrazení „Server uložen“ nepotvrzuje přihlášení ani dokončenou synchronizaci.

V běžném vydání lze zvolit jen HTTPS server. Server se mění pouze na přihlašovací obrazovce, tedy po odhlášení; v Nastavení je adresa jen pro kontrolu. Po změně adresy se teprve přihlaste účtem, který patří na nový server.

Zadáte-li znovu tutéž adresu, aplikace úpravu ukončí beze změny ještě před novým ověřením. Tím se nepřepíná účet. Chcete-li na stejném serveru použít jiný účet, přihlaste se jeho údaji; případné neodeslané záznamy se řeší při tomto přihlášení.

### Když změnu zastaví neodeslané záznamy

Aplikace považuje účet za kombinaci serveru a serverového ID. Stejné číselné ID na jiném serveru proto není tentýž lokální účet. Samotná změna adresy místní data nemaže, ale přihlášení k jiné kombinaci je před uložením nového tokenu zastaveno, pokud telefon eviduje neodeslané zdravotní záznamy, čekající operace, fotografie nebo položky Syai.

Máte tyto možnosti:

1. **Vraťte se k původnímu serveru nebo účtu a data normálně odešlete.** To je nejjednodušší cesta, pokud je původní server dostupný.
2. **Uložit do souboru…** Do souboru se přenesou nové čekající zdravotní záznamy. Soubor obsahuje citlivé zdravotní údaje. Fotografie, neodeslané opravy či smazání starších záznamů a některé čekající operace se nepřenášejí. Teprve po úspěšném uložení, zpětném ověření souboru a vašem dalším potvrzení se záznamy v telefonu uvolní; pak je můžete přinést přes **Nastavení → Importovat neodeslané záznamy**.
3. **Odeslat až na nový server…** Tato možnost je jen pro jiný server. Při přihlášení jiného účtu na stejné adrese ji aplikace nenabídne; musíte data odeslat původním účtem, uložit a uvolnit přes soubor, nebo je vědomě zahodit. Při změně serveru se přenositelné záznamy odloží do místní karantény. Nic se samo neodešle a záznamy dočasně nejsou v grafu, IOB ani novém účtu. První účet přihlášený na cílovém serveru dostane otázku, zda mu data patří, a import vyžaduje náhled a potvrzení `MOJE`. Když přenos odmítnete nebo náhled nepotvrdíte, data zůstanou v karanténě, ale nabídka přenosu se už neopakuje; zbývá uložit je do souboru nebo je zahodit. Dialog před odložením uvede, které fotografie, opravy nebo jiné operace se nepřenesou a budou zahozeny.

Když už kontrola účtu a databáze běží, ale počet nelze bezpečně přečíst, aplikace změnu raději zablokuje. Zobrazený počet proto může být zástupné upozornění na neznámou čekající operaci, nikoli přesný soupis. Vnitřní pojistka však má i kompatibilitní větve, ve kterých bez rozpoznatelné identity nebo potřebného lokálního kontextu kontrolu přeskočí. Nepřítomnost hlášky proto není samostatný důkaz, že synchronizace doběhla; po vstupu vždy zkontrolujte správný účet, historii a stav synchronizace.

Podrobnosti o adrese, změně serveru a hranicích přenosu vysvětluje [technická kapitola vlastního serveru](../technika/adresa-serveru-a-ladici-mobil.md).

## Běžné přihlášení

1. Vyplňte **E-mail** a **Heslo**.
2. Stiskněte **Přihlásit se** a počkejte na výsledek. Během čekání neodesílejte heslové pole opakovaně z klávesnice.
3. Po vstupu zkontrolujte správný účet, historii a stav používaného zdroje. Samotný přechod do aplikace nepotvrzuje dokončenou synchronizaci.

Okrajové mezery e-mailu se odstraní. Heslo se odesílá přesně tak, jak bylo vyplněno, včetně mezer. Prázdná povinná pole nepustí formulář dál; podrobnější platnost údajů posoudí server. Když server vůbec neodpoví (například je vypnutá VPN, vypadla síť nebo vypršel čas spojení), ukáže nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71) větu **Server neodpovídá. Zkontrolujte připojení k internetu a VPN (např. Tailscale) a zkuste to znovu. Heslo je nejspíš v pořádku.** Starší APK 1.48.1+65 v této situaci ukazovalo **Přihlášení se nezdařilo. Zkontrolujte údaje.**, i když server heslo vůbec neviděl. Když server odpoví, řídí se hláška jeho odpovědí. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) dostane deaktivovaný účet se správným heslem od serveru 1.56.6 (nasazený 25. 11. 2026) i od dnes nasazeného serveru 1.56.11 (8. 12. 2026, Sestava 1.0.0) větu **Účet je deaktivovaný (data zůstala). Znovu ho zpřístupní správce vašeho serveru — napište mu.** Se starším serverem zůstává obecná chybová věta.

Po úspěšném ručním přihlášení aplikace ukládá údaje také pro možnost pozdějšího přihlašování s ověřením zařízení. Pokud právě tento následný zápis selže, může se objevit chyba i po přijetí přihlášení serverem. Zobrazená chyba proto sama neznamená, že se v telefonu nic nezměnilo. Po následném vstupu ověřte účet a jeho data.

## „Automatické přihlášení se teď nepovedlo“

Varianta s větou **Automatické přihlášení se teď nepovedlo** znamená, že automatický pokus neuspěl, ale telefon dál eviduje místní přihlášení a nenačetl příznak vynuceného odhlášení. Často půjde o dočasnou nedostupnost připojení.

Použijte **Zkusit znovu**, až bude síť dostupná, nebo se přihlaste formulářem. Tlačítko při svém pokusu čeká a nelze ho znovu stisknout. Nezměněná uložená relace však sama nepotvrzuje aktuální platnost tokenu na serveru ani funkčnost sledování.

Automatický pokus přestane na této obrazovce čekat po 10 s. To nezruší již probíhající operaci na pozadí; její případný pozdější výsledek není nový vědomý stisk tlačítka.

**Vysvětlení obnovy i bez uloženého přihlášení:** může se ukázat také karta začínající **Přihlášení se teď nepodařilo obnovit**. Tato varianta doplňuje situaci, kdy telefon místní přihlášení nerozpoznal, ale poslední automatický pokus vypršel nebo repository zaznamenalo dočasné selhání obnovy. Známé vynucené odhlášení má vlastní kartu a toto vysvětlení potlačí.

I tato karta nabízí **Zkusit znovu**. Obnova může používat uloženou obnovovací cookie nebo její bezpečné zrcadlo, i když přístupový token právě není dostupný. Vyčkejte na pokus; při neúspěchu se můžete přihlásit formulářem níže. Opakovací tlačítko se během vlastního pokusu vypne. To není společný zámek všech způsobů přihlášení, proto současně nespouštějte více cest.

Text nové karty připomíná zachovaná data a pokračující místní hlídání. Karta však vzniká z příznaků a timeoutu, sama neměří běh monitoringu, nové hodnoty senzoru ani přesnou příčinu problému. Desetisekundový limit může skončit také během čekání na místní operaci. Po návratu do aplikace zkontrolujte používaný zdroj, čas nových měření a stav hlídání. Samotná přítomnost či nepřítomnost vysvětlení není potvrzením úplné obnovy.

## „Byli jste odhlášeni“

Tato karta vychází z uloženého příznaku vynuceného odhlášení. Upozorňuje, že aplikace ztratila přihlášení a že se od té doby nevyhodnocují alarmy, včetně nočního hypo. Nabízí se nové přihlášení, nikoli tlačítko opakování z dočasné karty.

Po úspěšném přihlášení ověřte zdroj, čerstvý čas dat a nastavení hlídání. Text karty není samostatným měřením běhu služby. Pokud se příznak nepodaří načíst, karta může chybět; nepřítomnost varování tedy sama nepotvrzuje funkční sledování.

## Přihlášení s ověřením zařízení

Pokud jste tuto možnost povolili a telefon má uložené přihlašovací údaje, může se objevit tlačítko biometrického přihlášení. Po neúspěšném automatickém pokusu může aplikace systémové ověření vyvolat sama.

Řiďte se systémovým dialogem telefonu. Současné provedení připouští i systémovou alternativu k biometrice podle zařízení. Po místním ověření aplikace stále provádí běžné serverové přihlášení uloženým e-mailem a heslem; potřebuje dostupný server. Nejde o druhý samostatný způsob serverového účtu.

Čekání na tento serverový krok má na obrazovce 15 s limit. Při timeoutu může původní pokus ještě dobíhat. Zrušené systémové ověření neznamená přihlášení; použijte případně ruční formulář. Dostupné tlačítko ještě nezaručuje, že systémové ověření na daném zařízení půjde použít.

## Zapomenuté heslo

Vyberte **Zapomněli jste heslo?**, vyplňte e-mail v novém dialogu a zvolte **Odeslat**. Dialog nepřebírá rozepsaný e-mail z hlavního formuláře.

Zpráva **„Pokud e-mail existuje, byl odeslán odkaz pro obnovení.“** se v současném telefonu ukazuje i při zachycené chybě odeslání. Nepotvrzuje tedy přijetí žádosti serverem ani doručení e-mailu. Pokud odkaz nepřijde, zkontrolujte adresu a připojení; opakování a platnost odkazu vysvětluje [postup obnovy hesla](prvni-spusteni.md#zapomenuté-heslo).

## Registrace a další stavové obrazovky

Je-li zobrazen odkaz na registraci, můžete otevřít její samostatný formulář. Odkaz vyžaduje povolení ve vydání aplikace a server ho může výslovně vypnout; starší server bez informace o modulech se však chová jako dosud, takže samotný odkaz není důkaz úspěšného dokončení registrace. Po dokončení registrace se může e-mail jednorázově předvyplnit; heslo vyplňte pro vlastní přihlášení. Registrace sama automaticky nepřihlásí účet.

Výzva k nové nebo povinné verzi má jiný význam než chyba hesla; viz [aktualizace](aktualizace.md). Obnova nastavení a první průvodce jsou další samostatné kroky.

Návod je ověřen proti celému zdroji LoginPage, českým textům a izolovaným scénářům původních metod. Nový průchod skutečným telefonem, biometrickým dialogem a skutečným účtem nebyl proveden.

[Registrace a obnovení hesla](registrace-a-heslo.md) mají vlastní popis polí, úspěchu a omezení chybových zpráv.

[Upozornění na konec přihlášení a odmítnutou obnovu](prihlaseni-platnost.md) vysvětluje žlutý pruh, červené hlášení, oznámení z pozadí a návrat z formuláře pro opětovné přihlášení.
