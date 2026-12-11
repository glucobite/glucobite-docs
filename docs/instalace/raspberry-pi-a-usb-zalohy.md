# Raspberry Pi a USB zálohy: doložený rozsah zkoušky

[Instalace](README.md) · [První server](prvni-server.md) · [Zálohy](../provoz/zalohy.md) · [Obnova](../provoz/obnova.md) · [Souvislý obnovovací průchod](../provoz/backup-obnova-pruchod.md)

Projektové návody popisují zkoušku z **4. listopadu 2026 na skutečném Raspberry Pi 3 Model B+ s 1 GB RAM**. Použily zkušební účet, vymyšlená data a oddělenou sestavu. Následující výsledky jsou převzaté z tohoto projektového záznamu; tento dokument nepředstavuje další spuštění ani nezávislý výkonnostní test. Pozdější projektový záznam z 24. 11. 2026 popisuje druhou zkoušku na Raspberry Pi 3 Model B+ s vymyšlenými daty, tentokrát s Tailscale až k telefonu: instalaci backendu 1.56.2 a aktualizaci `python3 deploy/glucobite.py update --verze sestava-1.56.5` (sedm kroků, podle záznamu 3 min 48 s). `doctor` po aktualizaci upozornil na starý obraz nginx ve vlastní kopii compose. Po zkoušce přibylo v repozitáři, že `update` na konci spustí `doctor` sám a u terminálu nabídne opravu obrazu nginx. Ani tento záznam není dlouhodobou zkouškou.

Pro nového čtenáře jsou podstatné tři hranice: krátký úspěšný běh nezaručuje dlouhodobý provoz, připojený soubor nenahrazuje zkoušku skutečné USB flashky a čitelný seznam databázového archivu ještě není obnovená aplikace.

## Zkušební sestava a výsledek

Sestava měla Raspberry Pi OS Lite **64bit** (Debian 13), microSD 32 GB a Wi-Fi. Návod uvádí Docker 29.9, Compose v5.7, backend 1.54.0 a schéma `0107`. Použit byl vlastní zkušební certifikát pro smyšlenou doménu. Nešlo o ověření veřejně důvěryhodného certifikátu v telefonu. Pro teplotní řadu uvádí záznam 1 hodinu 45 minut; teplota a paměť se vzorkovaly po 10 sekundách. Záznamy proto nezaručují zachycení každé kratší špičky.

| Projektově popsaný krok | Výsledek konkrétní zkoušky | Co z něj nelze zobecnit |
|---|---|---|
| První sestavení backendu přímo na Pi | Asi 22 minut, bez hlášeného pádu kvůli paměti | Doba jiného sestavení, větší databáze nebo rezerva pro další programy |
| Zátěž syntetickými daty | 4 032 měření za 14 dní; HTML zpráva asi 117 kB za 1,6 s; medián 50 dotazů 122 ms | Kapacita více uživatelů, každého reportu nebo dlouhodobý výkon |
| Start a kontrola | Zapsány úspěšné health/version kontroly, schéma `0107` a vytvoření prvního správce | Úplné ověření všech integrací, doručování, telefonu nebo hodinek |
| Řízený restart | Po `sudo reboot` se kontejnery spustily; HTTP odpověď asi za 2,5 minuty | Přežití náhlého výpadku elektřiny, poškození karty či zotavení databáze po něm |
| Aktualizace A i B | Popsané zachování účtu a syntetických dat | Obecná bezpečnost migrací či návratu ze všech novějších verzí |

Novější zdrojové znění označuje Pi 3 B+ jako **„levný start, bez rezervy“**. Vztahuje se ke stejné zkoušce ze 4. listopadu 2026; nejde o další test nebo garanci pro stálý provoz. Jeho návrh Pi 4/5 se 4 GB a SSD pro delší provoz je doporučením v návodu; skutečné Pi 4/5 tímto pokusem odzkoušené nebyly. Spotřeba elektřiny při zkoušce měřena nebyla. Údaje o cenách ani roční spotřebě se zde z cizích odhadů nepřebírají.

## Paměť: stejné číslo nemusí znamenat stejné měření

| Údaj v projektových návodech | Co se počítalo | Jak jej číst |
|---|---|---|
| Přibližně 0,55 GB na domácím serveru | Jen kontejnery GlucoBite z `docker stats`; backend asi 275 MiB, DB 204 MiB, nginx 20 MiB a volitelný dohled 47 MiB | Není zahrnut celý operační systém ani ostatní aplikace hostitele |
| Přibližně 0,54 GB z dostupných 0,9 GB na Pi, po 10 minutách v klidu | Celý systém s backendem, DB a nginx; v záznamu asi 0,36 GB volné paměti a 45 MB swapu | Jiný hostitel i způsob měření; číslo nelze přímo odečítat od kontejnerového součtu |
| Přibližně 0,5 GB a 0,1 GB ve swapu při dohledu a Tailscale | Další popsaný stav Pi, se zram | Nepřičítat mechanicky k předchozímu měření ani nevydávat za větší volnou kapacitu |

Na zkušebním Pi byl vypnutý paměťový cgroup a `docker stats` proto ukazoval `0B`. To neznamená nulovou spotřebu. Návod používá i pomocný součet procesů; u databáze uvádí PSS, které rozděluje sdílenou paměť mezi procesy. RSS a PSS ani tyto údaje s celosystémovým měřením neslučujte do jednoho přesného součtu.

**Zram** je komprimovaný odkládací prostor v RAM. Není to další fyzická paměť a v této sestavě neznamenal zapisování swapu na SD kartu. Úspěšný krátký běh s malými syntetickými daty neurčuje bezpečné minimum RAM pro jinou instalaci.

## Instalace, Tailscale a aktualizace jsou různé kroky

Při přípravě použijte konkrétní větev návodů. Nová zkouška vychází z konfigurace v `deploy/`, zatímco [stávající průchod prvním serverem](prvni-server.md) samostatně vysvětluje sestavu v `docker/`. Názvy služeb, uživatelů, portů a cesty těchto sestav nekombinujte naslepo. Veřejnou adresu klonování, certifikát ani vlastní přihlašovací údaje nevytváří samotný úspěch zkoušky.

### Než si vyberete postup pro vlastní Pi

Přijaté vyhodnocení Pi pokusu zatím jednoznačně neurčuje přesnou revizi zdrojů nebo obraz serveru, hlavní verzi PostgreSQL a odpovídající verzi aplikace v telefonu. Číslo backendu a číslo schématu uvedené výše tyto údaje nenahrazují. Před vlastní instalací si tuto trojici ověřte se správcem zvolené cesty a použijte k ní odpovídající návod; chybějící údaje nedoplňujte odhadem.

Údaj **PostgreSQL 15** v [Prvním serveru](prvni-server.md) patří jeho sestavě `docker/`. Není potvrzením verze databáze použité v Pi zkoušce větve `deploy/`. Zvolíte-li cestu `docker/`, držte se celého jejího postupu a vlastních kontrolních bodů; čistá instalace na jiné infrastruktuře je tam stále výslovně označená jako neprovedená.

Úspěšné sestavení a start zkušebního Pi zůstávají doloženými dílčími výsledky. Připojení odpovídající aplikace z telefonu včetně správného certifikátu a úplná obnova jsou další samostatné neověřené kroky. Samotné doplnění čísel verzí je neprovede.

Projektový návod `docs/self-host/NAVOD-RASPBERRY-TAILSCALE.md` vede přes výběr správného úložiště a 64bitového systému, vytvoření vlastního uživatele a SSH přístupu, instalaci Dockeru, přípravu vlastní konfigurace a první start. Výběr disku v Imageru nebo formátování flashky data na vybraném disku maže; ověřte jeho identitu před zápisem. Zkušební SD karta a Wi-Fi nejsou dokladem odolnosti této kombinace pro trvalý provoz.

Na Pi proběhla **jen instalace Tailscale až po přihlašovací odkaz**. Přihlášení bylo přerušeno a stav byl `Logged out`. Přihlášení do tailnetu, vydání certifikátu pomocí `tailscale cert`, připojení telefonu, hodinky a dlouhodobá obnova spojení zůstaly neověřené. Vlastní zkušební certifikát nenahrazuje tento chybějící řetězec.

Aktualizační návod rozlišuje:

- **A — sestavení na cílovém Pi:** záloha, uchování předchozího obrazu, nová revize zdrojů, sestavení a výměna kontejneru. Zkouška s mezipamětí uvádí asi 3 minuty 45 sekund sestavení, 40 sekund výměny a další zhruba minutu do odpovědi backendu.
- **B — vlastní sestavení na PC a přenos na Pi:** obraz musí být pro `linux/arm64` a odpovídat revizi nasazovacích souborů. Projekt uvádí obraz 214 MB, přenos přes Wi-Fi asi 40 sekund, načtení na SD 1,5–3,5 minuty a start bez sestavení. Emulované první sestavení na PC přitom trvalo asi 27,5 minuty; přenos sestavení šetří prostředky cílového serveru, nemusí šetřit čas.

Na Pi byla jako „nová verze“ použita zkušební **1.54.1 jen se změnou čísla verze, bez migrace schématu**. Úspěch A/B proto nepotvrzuje upgrade ani rollback libovolné migrace. Starší zkouška v izolovaném Docker prostředí s přechodem `0106 → 0107` je odlišný projektový pokus. Návrat obrazu sám nevrátí databázi; [obnovovací průchod](../provoz/backup-obnova-pruchod.md) má další podmínky.

<a id="usb-zaloha-co-je-navod-a-co-bylo-opravdu-vyzkouseno"></a>

## USB záloha: co je návod a co bylo opravdu vyzkoušeno

**Loop zařízení** je soubor, který Linux zpřístupní jako disk. Umožňuje zkoušet souborový systém a připojování, ale neprověří fyzickou flashku, USB konektor, odpojování pod zátěží nebo životnost média. Zkouška použila ext4 na `/dev/loop1`; skutečná flashka byla výslovně neověřená. Jméno `/dev/sda1` v návodu je příklad, nikoli spolehlivá identifikace libovolného připojeného disku.

Projektový návod `docs/self-host/NAVOD-ZALOHA-USB-A-SD.md` popisuje přípravu oddílu, připojení podle UUID do `/mnt/zaloha-usb` a volby `nofail,x-systemd.device-timeout=10s`. **UUID** identifikuje souborový systém nezávisle na pořadí připojených disků. **Nofail** má dovolit start systému i bez záložního média. V popsaném loop pokusu start bez média proběhl; není to nová zkouška na fyzické flashce.

Před plánováním zálohy správce ověří svůj skutečný mount, vlastníka, místo, názvy služeb a přístup uživatele k Dockeru. Vestavěný skript v návodu předpokládá `/opt/glucobite`, kořenový soukromý `.env`, služby `glucobite_db` a `glucobite` a adresář záloh `glucobite` na cílovém mountu.

### Přesný průběh skriptu z návodu

| Fáze | Výstup nebo podmínka | Při chybě a při opakování |
|---|---|---|
| Kontrola cíle | `mountpoint -q` musí potvrdit připojení | Bez mountu návrat 1 před vytvořením adresáře záloh. Nekontroluje se očekávané UUID, druh média ani nezávislost fyzického úložiště. |
| Databázový dump | `pg_dump -Fc` do `db-DATUM.dump.tmp` | `set -euo pipefail` má zastavit chybnou příkazovou cestu. Nedokončený DB soubor může zůstat; není slíben univerzální úklid při selhání. |
| Soupis dumpu | `pg_restore -l` a počet řádků výstupu větší než nula | Dokládá úspěšnou čtecí/listovací cestu podle skriptu, nikoli obnovu tabulek, hodnot a vazeb. Počet řádků výpisu není počet aplikačních záznamů. |
| Dokončení DB souboru | Přesun na `db-DATUM.dump` | Databázový archiv je dokončen dříve než souborová část. |
| Soubory aplikace | Tar adresáře `/app/data` přes běžící backendový kontejner do dočasného archivu | Řeší v návodu popsaná oprávnění. Při neúspěchu se dočasný tar odstraní a skript skončí; již dokončený DB dump zůstane. |
| Dokončení taru | Přesun na `data-DATUM.tgz` | Nejde o společnou transakci s databází ani o společný časový snímek. |
| Retence | Odstranění hotových `db-*.dump` a `data-*.tgz` podle `mtime +14` | Je to stáří souborů podle `find`, nikoli záruka přesně 14 úplných denních sad. Retence běží až po vytvoření obou částí. |
| Závěr | Úklid cílových `*.tmp`, `sync`, hlášení `OK` | Platí jen při dosažení této fáze. `OK` není důkaz úplné obnovitelnosti. |

Skript nemá vlastní zámek proti souběhu. Stejné datum znamená stejné názvy souborů; opakování téhož dne může nahradit předchozí obsah, souběžné běhy mohou kolidovat i v dočasných názvech. Naplánujte jediného vlastníka a nespoléhejte na dvě nezávislé úplné kopie jen proto, že skript běžel dvakrát.

Návod nabízí denní cron ve 3:30 pod uživatelem s přístupem k Dockeru. Přidání řádku není kontrolou existence stejné úlohy; při nastavování ověřte, že nevznikl duplicitní plán. Záznam výstupu do `zaloha-usb.log` je další soubor na hostiteli. Tvrzení „bez média nic nezapisovat na SD“ se vztahuje k nevytvoření samotných archivů do nepřipojené cílové složky, nikoli k nulovým zápisům systému nebo tohoto logu.

Dump a tar nejsou tímto skriptem šifrované. Mohou obsahovat citlivá data; přístup k médiu a další kopii musí odpovídat jejich významu. Kořenový `.env` se na tuto každodenní flashku podle návodu neukládá; potřebné šifrovací klíče musí mít samostatnou dostupnou offline zálohu. Samotná kopie dumpu bez správných klíčů neobnoví čitelnost původně šifrovaných údajů. Trvale připojené médium ve stejné místnosti navíc neřeší krádež či požár.

<a id="sd-karta-obnova-a-budouci-ssd"></a>

## SD karta, obnova a budoucí SSD

V konkrétním Raspberry Pi OS návod uvádí již zapnuté `noatime` a zram. Volba `journald Storage=volatile` přesouvá systémový deník do RAM a po restartu starší záznamy ztratí. Dockerový vzor omezuje logy na `10m × 3`; to nenahrazuje zálohu databáze. `log2ram` nebyl ve zkoušce ověřen.

Projekt popisuje vytvoření stěhovacího balíku na Pi pomocí `zabal.sh` přibližně za 80 sekund a krátké zastavení/spuštění backendu. To není dokončené přestěhování na SSD. Nová instalace na SSD, obnova datového taru, fyzická flashka, start výsledné SSD sestavy a její úplná přejímka zůstávají v tomto pokusu neověřené. Klonování celé karty také nebylo vyzkoušené.

Při přípravě skutečné obnovovací zkoušky uchovejte původní data i klíče a zvolte oddělený cíl. Požadujte obnovu DB **i** odpovídajících souborů, skutečné dekódování známé přílohy, kontrolu schématu, účtu, novějších odvolání a synchronizačních kurzorů. Teprve spuštění a konkrétní přejímací kroky mohou doložit funkční obnovenou sestavu. [Podrobný postup a jeho meze](../provoz/backup-obnova-pruchod.md) zůstávají oddělené od listování dumpu.

## Známé potíže a hranice podkladů

Projektový backlog přebírá z této zkoušky položky `K7-35` až `K7-40`: oprávnění servisního klíče dohledu, kontrolu zástupné domény i v komentáři, oprávnění taru, rozsah přibalení dohledu, pořadí Docker vrstev a vývoz obrázků. Jsou to projektově hlášené otevřené body, nikoli zde nově ověřené chyby všech instalací. Změna práv klíče v jednom pokusu nedokládá úspěšný dohled, síť a doručování v jiné sestavě.

V aktualizačním návodu zůstal také závěr starší zkoušky „neověřeno skutečné Raspberry Pi / přenos mezi stroji“. Čtěte jej v kontextu tehdejšího izolovaného Docker pokusu; novější konkrétní řádek o Pi 3 B+ výše má jiný rozsah. Označení restartu jako „simulace výpadku proudu“ nepřekonává výslovně neprovedené fyzické odpojení napájení.

Podklady: `docs/self-host/NAVOD-RASPBERRY-TAILSCALE.md` (zkouška a její meze), celý `NAVOD-ZALOHA-USB-A-SD.md`, vybrané části `NAVOD-DOCKER-OBECNE.md`, `NAVOD-SESTAVENI-NA-PC.md` a projektový backlog `HW-POKUSY`. Obrázky a jejich obsah nejsou součástí tohoto textového přezkumu ani se sem nepřebírají.
