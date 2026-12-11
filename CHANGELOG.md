# Přehled změn

GlucoBite je aplikace ve vývoji. Sestavujete si ji a používáte na vlastní odpovědnost.

## Sestava 1.0.0 – první veřejná verze

**Vydáno 8. prosince 2026.** Zdrojový kód: vydání `sestava-1.0.0` v repozitářích [glucobite/glucobite](https://github.com/glucobite/glucobite/releases/tag/sestava-1.0.0) a [glucobite/glucobite-garmin](https://github.com/glucobite/glucobite-garmin/releases/tag/sestava-1.0.0), bez příloh (sestavené soubory se nezveřejňují). Podrobný popis a návody: [www.glucobite.app](https://www.glucobite.app).

Sestava 1.0.0 je první veřejná verze GlucoBite. Je to sada verzí jednotlivých součástí, které k sobě patří a vydávají se společně; každá součást má dál vlastní číslování.

| Součást | Verze |
|---|---|
| Mobilní aplikace (Android) | 1.52.0+72 |
| Server (backend) | 1.56.11 |
| Dohledové centrum | 1.18.11 |
| Widget Garmin | 1.31.0 |
| Ciferník GlucoBite Face | 0.3.0 |

Podrobný popis najdete v [dokumentaci](docs/README.md), známá omezení v [ZNAME-PROBLEMY.md](ZNAME-PROBLEMY.md). Výpočty jako IOB nebo návrh dávky jsou odhady z vašich záznamů a nastavení, nikoli měření. GlucoBite nenahrazuje hlavní alarmy aplikace vašeho senzoru.

### Glykémie a senzory

- Glykémie z LibreLinkUp a Dexcom Share, ze senzoru Syai přes Health Connect a ruční zápis glykémie; pořadí zdrojů si nastavíte a u hodnoty vidíte její zdroj a stáří ([Senzory](docs/uzivatel/senzory.md)).
- Chyby připojení Dexcomu se ukazují srozumitelnou větou, při výpadku internetu aplikace napíše, že se nepodařilo spojit se serverem Dexcomu ([Dexcom](docs/uzivatel/dexcom.md)).
- Záznam výměny a životnosti senzoru a zásoby senzorů a inzulinu ([Životnost senzoru](docs/uzivatel/zivotnost-senzoru.md), [Zásoby](docs/uzivatel/zasoby.md)).
- Doplňkové údaje o spánku, pohybu a tepu z Health Connect, prstenu Oura a hodinek Garmin ([Zdraví a zdroje](docs/uzivatel/zdravi-a-zdroje.md)).

### Alarmy a upozornění

- Alarm nízké a vysoké glykémie, upozornění na rychlý vzestup a pokles, na glykémii nad prahem, která stoupá, a pod prahem, která klesá, a na ztrátu signálu. Prahy si nastavíte sami ([Upozornění](docs/uzivatel/upozorneni.md)).
- Alarm nízké glykémie se po 5 minutách ztiší a upozornění zůstane v liště. Dokud je glykémie pod prahem, ozve se znovu nejdříve zhruba po 15 minutách při dalším platném nízkém měření; když měření chybí nebo je staré, opakování se může zpozdit.
- Při výpadku vašeho serveru telefon dál přijímá měření z Libre a Syai (výpadková zkouška) a z Dexcomu (ověřeno automatickými testy, na fyzickém telefonu se zastaveným serverem nevyzkoušeno) a alarmy vyhodnocuje z nich. Skutečné doručení alarmu nízké glykémie při zastaveném serveru ověřené není. Neplatí to, když server přihlášení odmítne ([Výpadky](docs/provoz/vypadky.md), [Dexcom](docs/uzivatel/dexcom.md)).
- Volby **Hypo alarm přebije režim Nerušit** a **Alarm nízké glykémie hraje dokola**; tlačítko **Vyzkoušet alarm nízké glykémie** pošle zkoušku stejnou cestou jako skutečný alarm.
- Denní připomínka dávky, kontrola po jídle, připomínka měření tlaku a historie upozornění ([Nastavení oznámení](docs/uzivatel/nastaveni-oznameni.md)).

### Dávky a výpočty

- Zápis dávky ručně nebo načtení dávek z inzulinového pera přes NFC, správa per, náplní a jehel. Prostřik (test průtoku) můžete označit nebo ho nechat rozpoznat automaticky; nezapočítá se do odhadu IOB ani do statistik ([Inzulin a pera](docs/uzivatel/inzulin-a-pera.md)).
- Odhad aktivního inzulinu (IOB) z dávek a nastavení ([Nastavení IOB](docs/uzivatel/nastaveni-iob.md)).
- Návrh dávky k jídlu a ke korekci: výpočet podle vašich nastavení, o dávce rozhodujete vy podle plánu od lékaře. Přijetí návrhu zaznamená jen vaše rozhodnutí, skutečné podání inzulinu se zapisuje zvlášť ([Jídlo a návrh](docs/uzivatel/jidlo-a-navrh.md), [Korekce](docs/uzivatel/korekce.md)).
- Jídla z vlastního katalogu, hledání potravin podle názvu, skener čárových kódů a volitelně asistent po připojení vlastního účtu ChatGPT ([Potraviny a katalog](docs/uzivatel/potraviny-a-katalog.md), [Připojení ChatGPT](docs/uzivatel/pripojeni-chatgpt.md)).
- Deník všech záznamů s opravami a zápisem léčby hypoglykémie ([Deník](docs/uzivatel/denik.md)).
- Jak aplikace počítá, popisuje [medicínská a matematická příručka](docs/medicina/README.md).

### Statistiky a report

- Statistiky v telefonu: výživa, dávky inzulinu, průměr a kolísání glykémie, čas v rozmezí a GMI ([Statistiky](docs/uzivatel/statistiky.md)).
- Report pro lékaře za 14, 30 nebo 90 dní jako odkaz s omezenou platností, který můžete kdykoli zneplatnit, včetně lékařského souhrnu ([Report a sdílení](docs/uzivatel/report-a-sdileni.md)).
- Report uložíte do PDF tlačítkem **Tisknout / Uložit PDF** i z telefonu: s grafy a s grafem AGP přes celou šířku stránky.
- Export vlastních dat ([Účet a data](docs/uzivatel/ucet-a-data.md)).

### Hodinky Garmin

- Widget GlucoBite ukazuje glykémii s trendem, IOB a stáří údajů a posílá data z hodinek na váš server ([Widget](docs/uzivatel/garmin-widget.md), [Párování](docs/uzivatel/garmin-parovani.md)).
- Ciferník GlucoBite Face ukazuje čas, glykémii, graf, IOB a čas posledního bolusu; údaje přebírá z widgetu ([Ciferník](docs/uzivatel/garmin-cifernik.md)).
- Widget i ciferník sestavíte ze zdrojového kódu a nahrajete do hodinek ručně; nejsou v obchodě Connect IQ Store ([Instalace widgetu](docs/instalace/garmin-widget.md)).

### Vlastní server

- Server s databází PostgreSQL běží v Dockeru na vašem linuxovém serveru s vlastní doménou a certifikátem TLS ([Instalace](docs/instalace/README.md), [První server](docs/instalace/prvni-server.md)).
- Pomocník `deploy/glucobite.py` pro instalaci, aktualizaci a kontrolu serveru (`nainstaluj`, `update`, `doctor`), zálohy a obnova ([Zálohy](docs/provoz/zalohy.md), [Obnova](docs/provoz/obnova.md)).
- První správce se registruje s jednorázovým instalačním kódem z logu serveru; správce může uživateli obnovit heslo ([Registrace a heslo](docs/uzivatel/registrace-a-heslo.md), [Obnova hesla správcem](docs/provoz/obnova-hesla-spravcem.md)).
- Adresu serveru načte aplikace při přihlášení i z QR kódu ([Přihlášení](docs/uzivatel/prihlaseni.md)).
- Domácnost s pozvánkami: samostatné účty bez sdílení zdravotních dat ([Domácnost a pozvánky](docs/uzivatel/domacnost-a-pozvanky.md)).

### Dohledové centrum

- Samostatná webová aplikace pro správce: stav serveru, tok dat, stav aplikací pacientů a jejich verzí, zálohy a chyby. Není to rodinný přístup k deníku ani náhrada alarmů telefonu ([Dohledové centrum](docs/dohled/README.md)).

### Darování dat

- Dobrovolné darování pseudonymizovaných dat pro výzkum, pokud ho váš server nabízí: volba rozsahu, náhled, souhlas a odvolací kód; darování můžete pozastavit nebo odvolat. Odmítnutí nemění výpočet dávky ani upozornění na glykémii ([Darování dat](docs/uzivatel/darovani-dat.md)).

### Platforma

- Mobilní aplikace je pro Android. APK si sestavujete sami a podepisujete vlastním klíčem ([Instalace na Android](docs/instalace/android.md)).
