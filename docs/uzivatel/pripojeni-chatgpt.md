# Připojit nebo odpojit ChatGPT pro katalog jídel

[Uživatelská příručka](README.md) · [Nastavení](nastaveni.md) · [Katalog jídel](potraviny-a-katalog.md) · [Platnost vydání](../zmeny/vydani.md)

Připojení umožní asistentovi připravovat návrhy výživových položek do vašeho katalogu. Je oddělené od přihlášení do GlucoBite. Nezadává dávku, nezapíná alarmy a samo neuloží navržené jídlo.

Textové přihlášení a asistent byly doložené už v APK **1.28.0+38** a fotografické rozšíření od **1.29.0+39**. Poslední projektový zápis hlásí instalaci APK **1.41.0+55** u majitele **30. října 2026 ve 20:40**. Tato evidence sama nepotvrzuje nový průchod přihlášením ChatGPT nebo všemi větvemi asistenta. Aktuální zdroj nadále obsahuje jeho přihlášení a obrazovky; podrobnosti dostupnosti a rozsah dokladů shrnuje [evidence vydání](../zmeny/vydani.md). Dostupnost posuzujte podle skutečně instalované verze a oprávnění svého účtu.

Potřebujete připojení k internetu, dostupný prohlížeč a účet ChatGPT, kterému poskytovatel dovolí čerpání pro asistenta. Samotné přihlášení do GlucoBite toto oprávnění nezajišťuje. Aplikace zobrazuje, že asistent používá váš plán ChatGPT; konkrétní dostupnost a limit se mohou projevit až při přihlášení nebo dotazu.

## Přihlášení

1. Otevřete **Nastavení** a část **🤖 ChatGPT — asistent katalogu jídel**. Z asistenta vede na stejnou správu také tlačítko **Přihlásit v Nastavení**.
2. Klepněte na **Continue with ChatGPT**.
3. Dokončete přihlášení a nabídnuté povolení v prohlížeči. V aplikaci mezitím uvidíte čekání na přihlášení.
4. Po návratu zkontrolujte uvedený účet. Pokud není dostupný e-mail, aplikace ukáže obecné **Přihlášeno k ChatGPT**. Plán zobrazuje jen tehdy, pokud jej přihlášení poskytlo.
5. Při prvním připojení s potřebným oprávněním se může otevřít vysvětlení použití plánu. Přečtěte je a potvrďte **Rozumím**.
6. Vraťte se ke katalogu a asistentovi. Přijaté přihlášení ještě není potvrzením, že další dotaz projde limitem nebo že bude dostupný požadovaný model.

Pokud přihlášení nechcete dokončit, použijte **Zrušit přihlášení**. Pouhý návrat ze stránky není obecnou zárukou zrušení probíhajícího pokusu. Přihlašování má vlastní časový limit; po jeho vypršení aplikace vysvětlí důvod a můžete začít znovu.

Uvítání se může ukázat opakovaně, pokud se nepodařilo uložit informaci, že už bylo zobrazené. Neznamená to samo o sobě, že jste založili další účet nebo že se vložilo jídlo.

## Když jste přihlášeni, ale asistent není dostupný

Při chybějícím oprávnění sekce ukáže vysvětlení a znovu nabídne přihlašovací tlačítko. Samotný údaj o přihlášeném účtu není totéž jako povolené čerpání asistenta.

**Spravovat využití** se pokusí otevřít správu v externím prohlížeči. Pokud se nic neotevře, tato verze nemusí zobrazit další hlášku. Zkontrolujte dostupnost prohlížeče; opakované klepnutí samo nezvyšuje limit poskytovatele.

| Co vidíte | Význam a další krok |
|---|---|
| Čekám na přihlášení v prohlížeči… | Dokončete prohlížečový krok, nebo použijte Zrušit přihlášení. |
| Přihlášení neprošlo bezpečnostní kontrolou | Přihlášení nebylo přijato. Zkontrolujte datum a čas telefonu a opakujte podle hlášky. |
| Jiný účet než uložený | Pokud skutečně chcete přejít k jinému účtu, použijte zde nabídnuté Zapomenout uložený účet a potom nové přihlášení. |
| Nebylo povoleno čerpání plánu | Projděte znovu přihlášení a oprávnění. GlucoBite je nemůže udělit za poskytovatele. |
| Chyba nastavení aplikace a kód | Předejte správci zobrazený technický kód; opakované přihlašování nemusí odstranit konfigurační chybu. |
| Nedostupná služba nebo síť | Obnovte připojení a zkuste později; uložený návrh tím nevzniká. |

Zapomenout uložený účet je v této obrazovce nabídnuto při konfliktu identity, není to obecné tlačítko viditelné v každém stavu. Jde o místní profil propojení; nemaže samotný účet ChatGPT ani účet GlucoBite.

## Odhlášení

1. V části ChatGPT klepněte na **Odhlásit**.
2. Vyčkejte na výsledek a zkontrolujte, že sekce přešla do nepřihlášeného stavu.
3. Pokud se zobrazí informace o nepotvrzeném odvolání, posuzujte ji odděleně od skutečného místního stavu. Aplikace se mohla setkat také s chybou úložiště.
4. Pokud sekce stále ukazuje přihlášení nebo se znovu objeví po doběhnutí dřívějšího pokusu, nepovažujte odhlášení za dokončené.

Běžné odhlášení ponechává některé údaje o propojení pro další přihlášení. Odvolání přístupu u poskytovatele, smazání místního profilu a smazání účtu GlucoBite jsou různé operace. [Podrobný technický výklad](../technika/chatgpt-prihlaseni.md).

Příručka je zkontrolovaná proti aktuálnímu zdroji a izolovaným řídicím scénářům. Majitel dříve ohlásil úspěšný průchod přihlášením v1.28.0+38; nový telefonní průchod ani snímky zdejších obrazovek zatím nebyly pořízeny.

Po připojení pokračujte podle [návodu asistenta katalogu](asistent-katalogu.md). Před změnou ChatGPT účtu opusťte samotnou konverzační stránku a potom otevřete novou; návrat z přihlašovací podstránky zachovává historii původního rozhovoru.
