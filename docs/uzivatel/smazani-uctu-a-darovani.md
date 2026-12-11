# Smazání účtu a dříve darovaná data

[Účet a vlastní data](ucet-a-data.md) · [Darování pro výzkum](darovani-dat.md) · [Přesný technický tok](../technika/odvolani-pred-vymazem.md)

Smazání účtu GlucoBite a odvolání dat předaných výzkumnému příjemci jsou různé kroky. Současná stránka **Moje data a účet** před nevratným výmazem může nabídnout samostatné odvolání darování. Nabídka umožňuje odeslat odvolací zprávu do přijímací schránky nebo ji sdílet jako soubor. Samotný výmaz účtu neprokazuje odstranění kopií u příjemce.

Návod vychází ze současného kódu. Nebyl při něm smazán účet, udělen skutečný souhlas ani odeslána revokace. Dostupnost funkcí, vaši identitu a skutečné zpracování příjemcem určují odpovídající služby. Předvýmazová nabídka v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) poznámku o návrhu čekajícím na schválení nemá; starší sestavení, včetně APK 1.46.0+60, ji ještě ukazují.

## Nejdříve vlastní kopie a volba správné operace

Otevřete **Menu → Nastavení → Moje data a účet**. Chcete-li si ponechat historii, nejprve použijte **Stáhnout všechna moje data (ZIP)** nebo **Stáhnout jako JSON (bez fotek)** a ověřte trvale uloženou kopii. Zpráva Export hotový ani návrat ze sdílení nedokazují, že jste kopii skutečně uložili. [Celý postup exportu](ucet-a-data.md#stáhnout-kopii-dat).

Pokud potřebujete jen přerušení, přečtěte [dočasnou deaktivaci](ucet-a-data.md#dočasně-deaktivovat-účet). Zachovává serverová data a není totožná s nevratným výmazem. Možnost pozdějšího znovuzpřístupnění není příslib samoobslužného tlačítka v přihlášení.

## 1. Otevření nevratného výmazu

Zvolte **Nevratně smazat účet a všechna data**. Před vlastními potvrzeními aplikace zkusí zjistit, zda máte darování nebo čekající odvolací zprávu.

Nabídka se může zobrazit i při celkově nedostupném darování, pokud server zná dřívější zapnutí, identitu nebo souhlas. Při chybě sítě, neznámé starší serverové cestě nebo nezjištěném darování se naopak může rovnou otevřít běžné varování výmazu. **Nepřítomnost nabídky proto sama nepotvrzuje, že jste nikdy nic nedarovali nebo že už bylo vše odvoláno.**

Jestli jste data skutečně předávali a potřebujete jejich odvolání vyřešit před ztrátou účtu, běžné varování zatím zrušte a nejprve zkontrolujte stránku Darování, příslušné zprávy a uchovanou kopii kódu.

## 2. Jakou cestu odvolání vybrat

Dialog **Darovali jste data pro výzkum** vysvětlí rozdíl mezi účtem a předanými daty. Připomene také, že po výmazu ztratíte serverovou vazbu a kód; pro pozdější ruční odvolání je důležitá kopie uložená jinde.

| Volba | Co zahájí |
|---|---|
| **Odeslat odvolání do schránky** | Nabídne se při známé podpoře schránky; podle potřeby odvolá darování a požádá server o předání zprávy. |
| **Sdílet odvolací soubor** | Podle potřeby odvolá darování, stáhne připravenou zprávu a otevře systémové sdílení. |
| **Pokračovat bez odvolání** | Tento předkrok neprovede a přejde k dalším potvrzením výmazu. |
| **Zpět** | Zastaví nynější postup před dalším varováním. Také uzavření nabídky bez výběru může postup zrušit. |

Tímto dialogem se účet ještě nemaže. Odvolání a jeho předání však mohou být samostatně provedené už před následným rozhodnutím, zda účet skutečně smazat.

## 3. Odeslání odvolání do schránky

Po výběru schránky aplikace nejprve podle potřeby získá odvolací zprávu. Pokud už server nabízí vhodnou připravenou zprávu, použije ji bez dalšího odvolávání. Při známém úspěšném odvolání si výsledek v tomto průchodu pamatuje, aby jej po chybě odeslání běžně neprováděla znovu.

Úspěšný výsledek může zobrazit informaci o odeslání nebo dřívějším odeslání a počty datových balíčků odstraněných ze schránky, nenalezených a neúspěšně zpracovaných. Chybějící počet se ukazuje jako **?**, nikoli odhadovaná nula. Přečtěte celou zprávu: úspěšná odvolací zpráva může existovat současně s neúspěšným odstraněním některých balíčků.

**Přijetí zprávy do schránky neprokazuje její vyzvednutí, zpracování ani odstranění dat ve výzkumném systému.** Odstranění souboru čekajícího ve schránce je také jiná událost než odstranění dat, která si příjemce vyzvedl dříve.

Když odeslání skončí chybou nebo server vrátí výsledek bez odvolací zprávy, aplikace ukáže důvod a podle dostupnosti ruční údaje. Po zavření se může vrátit původní nabídka: lze zkusit jinou cestu, pokračovat bez nebo se vrátit. Ztracená odpověď může ponechat výsledek předchozího odvolání nejistý; opakování není automatické vrácení účinků.

## 4. Sdílení souboru nebo ruční cesta

Při souborové cestě zvolte v systémové nabídce vhodný způsob a správného příjemce `.gbrevoke`. Pouhé zavření nabídky sdílení nemusí znamenat skutečné odeslání. Telefon čte dokončení této operace, nikoli potvrzení příjemce. Již stažená dočasná kopie může po pozdějším selhání sdílení v telefonu zůstat.

Pokud zprávu nelze připravit, vysvětlení může zobrazit **označení dárce a odvolací kód** pro ruční předání. Než dialog zavřete, uchovejte si skutečně dostupné údaje a zajistěte jejich předání. **?** označuje chybějící údaj; nelze jej použít jako platný kód. Zavření tohoto vysvětlení samo neověřuje, že jste údaje opsali, uložili nebo doručili.

Následně se může otevřít vlastní varování výmazu. Pokud odvolání ještě potřebujete dokončit, můžete zde účetní postup stále zrušit. Již provedené odvolání se tím ale automaticky nevrací.

## 5. Potvrzení výmazu účtu

1. Přečtěte **Co se smazáním nenávratně ztratí**. Dialog vysvětluje dopad na historii, podklady a upozornění a připomíná export a deaktivaci.
2. **Zrušit** účetní výmaz neodešle. **Rozumím, pokračovat** otevře **Poslední krok**.
3. Opište **SMAZAT**, stejné kontrolní slovo i při jiném jazyku telefonu, a zadejte své současné heslo. Ikona oka mění pouze jeho viditelnost.
4. Teprve povolené **Nevratně smazat** odešle potvrzený požadavek. Správnost hesla ověří server; neprázdné pole ji samo nedokládá.

Odesílaný výmaz má neurčitý indikátor. Po přijaté odpovědi se telefon pokusí o místní úklid a přejde na přihlášení se zprávou počtů. Zobrazené počty nejsou potvrzení fyzického odstranění všech souborů, všech místních stop nebo kopií předaných jinam. Současná obrazovka nezobrazuje všechny serverové údaje o čekajícím úklidu a dřívějším darování.

## Když vznikne chyba nebo nejistý výsledek

- **Špatné heslo:** běžný serverový step-up může výmaz odmítnout. Samotná mobilní věta ovšem nerozlišuje všechny příčiny HTTP 401, například neplatnou relaci.
- **Příliš mnoho pokusů:** počkejte podle zobrazeného pokynu; opakovaným klepáním limit neobejdete.
- **Obecná chyba nebo výpadek spojení:** text „Účet zůstal beze změny“ není spolehlivý důkaz, že server nic neprovedl. Po obnovení spojení ověřte stav a při nejasnosti řešte výsledek s provozovatelem.
- **Zrušení po odvolání darování:** může ponechat účet existující a darování již odvolané. Jedná se o dvě nezávislá rozhodnutí, nikoli automatické obnovení starého darování.

Před výmazem nechte dokončit rozběhnutý export nebo darovací akci a nepřepínejte současně účet. Místní úklid neodstraní kopie uložené jinou aplikací ani informace u příjemce. Zacházení se serverovými zálohami a obnovou má vlastní [provozní postupy](../provoz/README.md).

[Účet a data](ucet-a-data.md) · [Darování](darovani-dat.md) · [Úplná reference obrazovky](../reference/mobile/moje-data-obrazovka.md) · [Reference předkroku](../reference/mobile/odvolani-pred-vymazem.md)
