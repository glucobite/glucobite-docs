# Sestavit a nahrát widget do Garminu

[Instalace](README.md) · [Párování](../uzivatel/garmin-parovani.md) · [Ovládání widgetu](../uzivatel/garmin-widget.md) · [Samostatný ciferník](garmin-cifernik.md) · [Evidence vydání](../zmeny/vydani.md)

Jde o ruční nahrání modelového PRG z Windows do hodinek. Současný build skript nevydává aplikaci do Connect IQ Store a telefonní APK widget neobsahuje ani jej nenainstaluje. Postup byl znovu staticky ověřen proti aktuálnímu sestavovacímu zdroji 29. října 2026; žádný nový překlad, sideload či párování při tomto přezkumu neproběhly.

## Předpoklady a správný soubor

| Potřeba | Co zkontrolovat |
|---|---|
| Zdroj | `garmin-widget/GlucoBiteWidget`, celý source/, resources/, manifest a monkey.jungle. Nadřazený starý source/ není aktuální projekt. |
| Windows nástroje | PowerShell, Connect IQ SDK s monkeyc.bat, odpovídající data cílového zařízení a Java vyžadovaná zvoleným SDK. Skript přidává JBR Android Studia, pokud jej najde. Neověřuje jeho verzi. |
| SDK | Verze SDK není ve skriptu uzamčená. Skript vybírá první nalezenou cestu k monkeyc.bat po sestupném textovém řazení, což nezaručuje nejnovější sémantickou verzi. Zapište skutečně vybranou cestu a verzi. |
| Hodinky | Přesný model (výchozí sadu ukazuje následující tabulka, další modely manifestu popisuje odstavec pod ní), odpovídající firmware a Connect IQ API nejméně 5.0. Deklarace manifestu není zkouška každého zařízení. |
| Podpis | Správný vlastní developer_key. Pro aktualizaci zachovejte identitu existujícího widgetu; GlucoBite Face musí být kvůli private GB DATA podepsaný stejným klíčem. |
| Přenos | USB datový kabel a dostupná složka GARMIN/APPS. Pro následnou síťovou práci fungující Garmin Connect a spojení telefonu/hodinek. |
| Server | Dosažitelný zamýšlený backend a použitelný účet. Widget má více adres pevně ve zdroji; není doloženo přepnutí jiné instance jedním uživatelským polem. |

| Parametr Model | Zařízení |
|---|---|
| `venusq2` | Venu Sq 2 |
| `fenix843mm` | fēnix 8 43 mm |
| `fenix847mm` | fēnix 8 47 mm |
| `fenix8solar47mm` | fēnix 8 Solar 47 mm |
| `fenix8solar51mm` | fēnix 8 Solar 51 mm |
| `fenix8pro47mm` | fēnix 8 Pro 47 mm |
| `vivoactive6` | vívoactive 6 |

Tabulka je výchozí sada skriptu `build-widget.ps1`: bez `-Model` a bez `-Vse` přeloží právě těchto sedm modelů. Commitovaný manifest widgetu 1.31.0 (HEAD `bee0ab97b`) vyjmenovává v `<iq:products>` 69 modelů a stejný seznam má manifest ciferníku 0.3.0. `-Model` přijme kterýkoli z nich a `-Vse` přeloží všechny. Veřejný skript `scripts/sestav-hodinky.ps1` přijme model, který je v obou manifestech a je stažený v SDK Manageru ([reference skriptu](../reference/garmin/sestav-hodinky.md)). Seznam s ID pro build vede projektová matice `docs/MATICE-HODINEK-GARMIN.md` (stav 27. 10. 2026; modely v ní prošly jen překladem a simulátorem SDK 9.2.0). Na fyzických hodinkách jsou doložené jen Venu Sq 2 (widget 1.30.0, ciferník 0.2.0) a vívoactive 6 (widget 1.30.1 a ciferník 0.2.1, od 18. 11. 2026 widget 1.31.0 a ciferník 0.3.0); doložená sestavení 1.30.1 a 1.31.0 (17. 11. 2026) pokrývají jen sedm modelů tabulky. Nevybírejte přibližně podobný přístroj a neměňte minApiLevel jen kvůli tomu, aby zmizela chyba. Podpora komplikací a omezení paměti závisejí i na zařízení a firmwaru.

Klíč zůstává soukromý. Kontrola skriptu, že se neshoduje s nalezenou uniklou kopií, neprokazuje jeho shodu s dříve nainstalovanou aplikací ani použitelnost zálohy. Garmin vyžaduje podpis a pro aktualizace existující aplikace v obchodě stejnou identitu; viz [Getting Started](https://developer.garmin.com/connect-iq/connect-iq-basics/getting-started/). Soukromé komplikace jsou určeny aplikacím stejného developer key, viz [Complications](https://developer.garmin.com/connect-iq/articles/core-topics/Complications.html). Nezaměňujte developer_key s backendovým JWT nebo Fernet klíčem.

## Sestavení na počítači

Přejděte v PowerShellu do `garmin-widget` vlastní kopie zdrojů. Pro výchozí sadu sedmi modelů:

```powershell
.\build-widget.ps1
```

Pro jedno zařízení použijte skutečné ID, například:

```powershell
.\build-widget.ps1 -Model venusq2
.\build-widget.ps1 -Model vivoactive6
```

Předpoklady: nástroje a správný klíč existují, verze manifestu souhlasí s WIDGET_VERSION v GlucoBiteCurrent.mc a existuje changelog. Očekávání: pro každý požadovaný model úspěšný návrat překladače a odpovídající PRG v `GlucoBiteWidget/bin/GlucoBiteWidget-<model>.prg`, modelový výsledek a záznam v evidenci buildu.

Bez výběru `Model` se překládá nejprve `fenix847mm`. Když první překlad selže, další se nespustí. U pozdějšího modelu nebo výslovně vybraného jediného modelu může skript po chybě pokračovat přes modelovou smyčku a zapsat evidenci `NEUPLNE`, konečný souhrn však vypíše červenou chybu a vrátí `exit 1`; zelené `HOTOVO` ani instalační pokyny nevzniknou. Před každou kompilací se starý cílový PRG maže. Chyba smazání zastaví a návrat překladače 0 bez nového souboru se považuje za selhání, takže stará binárka nemá být vydávána za nový výsledek. Poznámka evidence může stále znít `vsech sest`, přestože je požadováno sedm modelů. Rozhoduje modelový seznam a dynamický poměr úspěchů, například doložených 7/7, nikoli tato zastaralá poznámka (FIND-D3-847).

Brána stejného čísla se aktivuje podle záznamu ANO v tabulce nasazení changelogu. Porovnává osmiznakový otisk manifestu/source/resources, nikoli kompletní SDK, podpis a všechny vstupy prostředí. `Force` může povolit chybějící nadpis aktuální verze v již existujícím changelogu. Chybějící soubor zastaví běh i s tímto přepínačem. `Preinstalace` je samostatná výjimka pro bránu již nasazené verze; tyto přepínače nejsou řešením nejasné identity vydání.

Skript odděluje varovnou textovou heuristiku G3b od blokující binární brány G6. G6 po změření všech úspěšně sestavených modelů zastaví před evidencí jak při součtu pozadí nad 30 500 B, tak při chybějící sekci, chybějícím souboru nebo chybě čtení. Nadlimitní seznam má při smíšeném stavu přednost; přesně 30 500 B projde. `Force` ani `Preinstalace` G6 neobcházejí. Jde o vybraná pole PRG, ne o měření skutečné špičky haldy ani test hodinek.

Po překladu skript odstraňuje JAVA_TOOL_OPTIONS v aktuálním okně; předchozí hodnotu nevrací. Evidence se opakuje nejvýše pětkrát, potom může pouze vypsat řádek k doplnění. Zkontrolujte skutečný model, verzi, velikost a SHA balíčku i zápis evidence. Celé soubory klíčů nebo jejich otisky nezveřejňujte.

**Veřejný postup bez skriptů autora.** Projektový návod `docs/navody/hodinky-sestaveni/NAVOD.md` (dnešní znění z commitu `2b3adff88` z 13. 11. 2026, SHA-256 `1e21049fd225…`; podle průchodu od nuly upravený v commitu `089c074ca`) popisuje jinou cestu než `build-widget.ps1`. V kořeni repozitáře se spouští `powershell -ExecutionPolicy Bypass -File .\scripts\sestav-hodinky.ps1`. Skript se podle návodu zeptá na adresu vlastního serveru a model, při prvním běhu vyrobí vlastní podpisový klíč a vlastní ID aplikací ve složce `%USERPROFILE%\.glucobite-hodinky`, přeloží kopii projektu (widget i ciferník stejným klíčem) a před nahráním kontroluje paměť pozadí s limitem 30 500 B. Kroky hlásí kódy `K1-NASTROJE` až `K8-HOTOVO` (funkce skriptu popisuje [jeho reference](../reference/garmin/sestav-hodinky.md)); nahrání kabelem, párování a výběr ciferníku (K9–K11) dělá člověk. Podle návodu tato cesta potřebuje:

- **Microsoft Visual C++ 2015–2022 Redistributable (x86)**; bez ní SDK Manager na čistých Windows skončí chybou `0xc000007b`;
- Garmin Connect IQ SDK Manager s přihlášeným Garmin účtem; výchozí volby průvodce stáhnou nejnovější SDK a data všech asi 180 modelů hodinek, celkem asi 1,8 GB, volba **Notify me when new device updates are available** nechá stáhnout jen vlastní hodinky;
- Javu 17 nebo novější (Java 21 z postupu APK stačí) a Git for Windows kvůli `openssl`;
- odhadem 20–40 minut na instalaci programů, sestavení do jedné minuty a asi 2 GB místa.

**Ověřeno v projektové zkoušce dne 13. 11. 2026.** Zpráva `docs/navody/apk-sestaveni/vm-zkousky/PRO-AGENTA-kompletni-pruchod-2026-11-13.md` (commit `1c15cd308`, SHA-256 `e89213d9f6fc…`) popisuje průchod od nuly, který provedl agent ve virtuálním počítači s čistými Windows 11 Home 26H2, ne vlastník ani cizí uživatel; Garmin účet v SDK Manageru přihlásil vlastník. Agent použil repozitář `glucobite` z přeneseného balíčku v revizi `d4ab4f08e` (repozitář `glucobite-garmin` tehdy ještě neexistoval; založen byl 9. 12. 2026), Javu 21 a Git z postupu APK, SDK 9.3.0, model `fenix9pro43mm` a vymyšlenou adresu serveru. Kroky K1–K8 prošly po doinstalování Visual C++ x86 a vznikl widget 1.31.0 a ciferník 0.3.0 pro tento jediný model; paměť pozadí byla 29 836 B z limitu 30 500 B. Model `fenix9pro43mm` není ve výchozí sadě `build-widget.ps1` v tabulce výše, ale patří mezi 69 modelů manifestu. Nahrání do skutečných hodinek, párování kódem a výběr ciferníku zkouška neprovedla; v simulátoru se ukázal jen nespárovaný přehled a začátek párování bez kódu. Uživatelský profil Windows s diakritikou nebo mezerou, ve kterém leží klíč i SDK, zkouška také nepokryla (FIND-D3-2601). Zkušební překlad ve virtuálním počítači není ostré sestavení ani vydání; verze vede [přehled vydání](../zmeny/vydani.md).

## Nahrání na hodinky

1. Před změnou si poznamenejte verzi na straně **16/19 Zařízení**, model, poslední známé spojení a stav fronty. Pokud je ve frontě neodeslaná práce, nejprve zjistěte její stav; odinstalování nebo odpárování není univerzální opravou aktualizace.
2. Připojte hodinky kabelem a otevřete jejich skutečné úložiště. Vyberte **úspěšně sestavený soubor přesně pro tento model**. Zkopírujte jej do `GARMIN/APPS` podle [oficiálního postupu sideload](https://developer.garmin.com/connect-iq/connect-iq-basics/your-first-app/). Nepřejmenovávejte cizí model na správný jen podle názvu.
3. Bezpečně odpojte zařízení a otevřete widget v seznamu hodinek/glancí. Na straně **Zařízení** ověřte verzi. Starý údaj je důvodem prověřit přenos, nikoli prohlásit update za hotový podle souboru na počítači.
4. Při první instalaci dokončete [párování kódem z hodinek](../uzivatel/garmin-parovani.md): kód → telefonní potvrzení → maskovaný účet potvrzený přímo v otevřeném widgetu. Aplikace v Garmin Connectu nemá dnešní formulář App Settings pro vkládání párovacího kódu. Aktivní starší připojení kvůli běžnému update předem nemažte.
5. Ověřte nový příjem i odesílání samostatně. Porovnejte čas měření CGM, stažení IOB, poslední dávku, frontu a čas potvrzeného přenosu. Nový čas spojení není nové měření. Na všech stránkách ověřte čitelnost a ovládání dotykem/tlačítky podle zařízení; nezaměňujte stránku **Zdraví** za zdravotní stav člověka.
6. Pokud instalujete Face, pokračujte jeho [samostatným postupem](garmin-cifernik.md). Widget, Face a backend mají oddělenou evidenci ve [společné matici](../zmeny/vydani.md); možnost pole na serveru ještě nedokládá skutečně zobrazený údaj na zápěstí.

## Selhání, zrušení a návrat

Před nahráním lze postup ukončit a dosavadní widget ponechat. Při chybě překladu neopouštějte ověřený balíček; při unknown product ověřte SDK a přesný model, nikoli náhradní produkt. Při nefunkčním spojení zkontrolujte Garmin Connect, Bluetooth, internet, účet a nová data podle [diagnostiky](../uzivatel/garmin-diagnostika.md). Změna JWT na serveru může vyžadovat nové párování; změna podpisu je jiný problém.

Skript nemá automatický rollback zařízení a nemaže či neobnovuje jeho Application.Storage. Zachování místních dat při přehrání stejné aplikace zde není pro všechny podporované modely ověřeno ani zaručeno. Odinstalace, změna app ID, odpárování a reset kurzorů mají jiné účinky; mohou ztratit místní token/frontu a nevrátí historii, kterou hodinky už neposkytují. Nezaměňujte je za bezpečný návrat verze.

Projektová textová evidence uvádí widget **1.30.1** dne 25. října ve **20:33** a Face **0.2.1** ve **20:34**, vždy **7/7 modelů** včetně `vivoactive6`. Majitel 26. října hlásí nahrání obou na nové vívoactive 6; dvě fotky dokládají přechod a obsah widgetu, nikoli samostatný obraz Face ani průchod všech modelů. Commitovaný zdroj 1.31.0/0.3.0 s 69 modely projekt 17. 11. 2026 ve 21:52 a 21:54 sestavil pro sedm modelů výchozí sady s vlastním ID aplikace; majitel ho podle changelogů 18. 11. 2026 ráno nahrál na své vívoactive 6, kde předtím byla dvojice 1.30.1/0.2.1. Dříve ho zkušebně přeložila projektová matice z 27. 10. 2026 (zkušební klíč, simulátor) a projektová zkouška ve virtuálním počítači pro jediný model `fenix9pro43mm`. [Společná matice vydání](../zmeny/vydani.md) odděluje tyto důkazy. Žádné nové PRG, klíče, SDK nebo zařízení se při dokumentování nečetly ani nespouštěly. Widget ani Face nenahrazují alarmový systém telefonu nebo senzoru.

Zdrojové kotvy: build-widget.ps1, manifest.xml, monkey.jungle, samostatný build-cifernik.ps1, skutečné adresy v GlucoBiteBackground/Fetcher/GlanceView/Pairing a již přezkoumané kapitoly párování a diagnostiky. Doložený skript sestavuje modelové PRG; návod z něj nedělá automatickou instalaci.

[Obrazový scénář tohoto postupu](../media/instalace-android-widget.md) je připravený; snímky podle něj nejsou pořízené.
