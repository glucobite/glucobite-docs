# Vývoj Garmin ciferníku: sondy a samostatný projekt

[Současný návod Face](../uzivatel/garmin-cifernik.md) · [Všech 64 definic](../reference/garmin/face.md) · [Sestavení](../instalace/garmin-cifernik.md) · [Dokumentované vydání](../zmeny/vydani.md)

Aktuální zdroj je samostatný GlucoBite Face 0.2.0. Jeho šest MC souborů, konfigurace a sestavovací skript mají vlastní úplný významový přezkum. Tři starší pokusy pod pokus-cifernik-krok 0 byly 23. října 2026 odstraněny; jejich tehdejší zdroje,45 běhových deklarací a 8 konfigurací jsou výslovně archivované v interní časové ose, nikoli současným uživatelským návodem.

## Poslední doložené rozhodnutí

Face přijímá GB DATA od widgetu bez vlastní sítě a párování, nabízí 1 h/3 h graf a tři pole hodinek. Aktuální widget 1.30/Face 0.2 přidává bolus a větší úspornou plochu. Backend 1.45.0 má doložené nasazení 20:37, aktuální oba hodinkové artefakty doložené sestavení a samostatné hlášení majitelovy instalace večer 23. října na Venu Sq 2. Předání bolusu a nové AOD s živými daty zůstávají dle tohoto hlášení k ověření.

## Co jednotlivé sondy dělají

Sondy už nejsou součástí aktuálního stromu. Jejich výzkumné role a převzatá měření zůstávají dohledatelné v neveřejné historii; [staré veřejné kotvy](../reference/garmin/cifernik-sondy.md) vedou na vysvětlení vyřazení a současný Face. Při instalaci se používá samostatný projekt Face a jeho šest modelových souborů, nikoli manifesty sond.

## Diagnostika CUT není dekodér

Text CUT patřil odstraněnému experimentu s koncovkou textu, není stavem současného Face. Současné stavy chybějícího widgetu, odpárování, formátu a čekání mají [vlastní vysvětlení](../uzivatel/garmin-cifernik.md). Diagnostický text starého experimentu nemá sloužit k posouzení dnešního rámce.

## Paměť: převzatá měření a jejich rozsah

Projekt přebírá simulátorová měření a pro widget 1.29.1 hlásí testovací sestavení pozadí 29638 B proti 29612 B u 1.29.0, s projektovým limitem 30500 B. Nejde o nově změřený heap nebo 24 hodinovou stabilitu po serverovém zapnutí řady. Dokumentace SDK ani simulátor nespouštěla a cizí počty testů nepřičítá ke svým výsledkům.

Samostatná evidence Face uvádí sestavení 0.2.0 pro 6/6 modelů 23. října 20:48. Celé otisky šesti současných PRG odpovídají zaznamenaným 12 hexprefixům; šest widgetových PRG1.30 odpovídá vlastnímu řádku 20:46. Hlášení instalace je oddělené, bez fotografie. Identita souboru neprokazuje použitý podpis nebo vizuální kvalitu všech modelů.

## Co musí doplnit skutečné pokračování vývoje

Zůstávají skutečné průchody systémovým menu, změnou dat, odpojeným telefonem a nativním zotavením odběru, chování starých dat a AOD, vizuální ověření různých displejů a paměť při delším provozu se serverovou řadou. Statický přezkum již zachycuje mez uloženého ID před přihlášením odběru, neatomické parsování, pevnou osu grafu a meze sestavovacího skriptu. To jsou konkrétní hranice současného kódu, nikoli vykonané pokusy na zařízení.
