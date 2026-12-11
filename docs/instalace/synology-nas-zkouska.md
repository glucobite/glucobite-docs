# Synology NAS: doložený rozsah zkoušky DS224+

[Instalační příručka](README.md) · [První serverový start](prvni-server.md) · [Raspberry Pi a USB zálohy](raspberry-pi-a-usb-zalohy.md) · [Provoz](../provoz/README.md)

Projektový návod z **5. listopadu 2026** popisuje zkoušku na **testovacím Synology DS224+ se 2 GB RAM**. Jde o nově doložený projektový záznam se syntetickými účty a daty, nikoli o další zkoušku provedenou při psaní této dokumentace. Neprokazuje úplnou instalaci telefonu, widgetu, vzdáleného přístupu a obnovy ani podporu všech NAS.

## Prostředí a význam výsledku

Záznam uvádí Intel Celeron J4125, x86_64, DSM 7.4.1, Container Manager/Docker 24.0.2 a Compose v2.20.1. PC používalo Docker Desktop 29.9 na Windows 11. Backend byl označen 1.54.0 a migrace `0107 (head)`. To jsou údaje konkrétního pokusu; samotný tag nebo číslo schématu není úplný neměnný zdrojový či obrazový manifest.

Kontejnery, svazek a složka byly oddělené od ostatního provozu NAS. Použily se vymyšlené účty, měření a klíče a vlastní zkušební certifikát na portu 8443. Odpověď HTTPS se zkušebním certifikátem nenahrazuje ověření důvěryhodného certifikátu v telefonu. Obsah skutečných konfigurací, logů a snímků se pro tuto kapitolu neotevíral.

Projektový verdikt je **„2 GB: běží s omezeními a bez rezervy; doporučeno 4 GB a více“**. Podmínkou popsané doporučené cesty pro 2 GB je backend bez dohledového centra, obraz připravený na PC a limity paměti kontejnerů. Doporučení vyšší kapacity není výsledkem zkoušky NAS se 4 GB; ten zůstává v podkladu neověřený. Nejde ani o nákupní doporučení pro všechny modely, architektury a DSM verze.

## Dvě cesty sestavení

**Způsob B — obraz z PC.** Projekt popisuje sestavení obrazu pro odpovídající architekturu na PC, uložení a přenos archivu, kontrolu jeho otisku, načtení do Dockeru na NAS a start bez nového sestavení. Na DS224+ se přenášel soubor přibližně 209–218 MB; záznam uvádí přenos kolem dvou minut, načtení 29 sekund a první odpověď HTTP 200 za 46 sekund. Jsou to výsledky konkrétní domácí sítě a pokusu, nikoli provozní časová záruka.

**Způsob A — přímé sestavení na NAS.** Také proběhl, za 4 minuty 14 sekund, ale GlucoBite bylo během něj vypnuté a DSM reagovalo pomaleji. Tento výsledek nezaručuje bezpečné sestavování za běhu služeb na 2 GB NAS. Projekt proto pro tuto kapacitu doporučuje způsob B. Cesta pro NAS se 4 GB a více je v návodu popsaná, nikoli tímto pokusem prověřená.

Pro obě cesty musí souhlasit konkrétní revize kódu, architektura obrazu, konfigurace, porty a oprávnění. Přenos obrazu není přenos databáze a jeho načtení není úspěšné spuštění backendu. Zkouška této větve `deploy/` také nenahrazuje oddělený zdrojový průchod sestavou `docker/` v [prvním serverovém startu](prvni-server.md).

## Co projekt zaznamenal

| Oblast | Výsledek podle projektového záznamu | Meze |
| --- | --- | --- |
| Obraz z PC a start | kontrola archivu, načtení a start bez build; první HTTP 200 | nikoli důkaz adresy dostupné z telefonu nebo úplného provozu |
| Nastavení a práva | kontejner Pythonu, doplnění skupiny pro DSM ACL a zúžení práv konfigurace | neotevírali jsme skutečnou konfiguraci ani nezopakovali oprávnění na jiném NAS |
| Migrace a health | hlášené `0107 (head)`, `version-info`, database/storage ok | nejedná se o nové dotazy do DB ani nezávislé převzetí každé migrace |
| Syntetická zátěž | projekt uvádí **18/18 kroků**, správce, pozvánku, pacienta, 288 vymyšlených měření, statistiky a HTML report | není to 18 nových kontrol této dokumentace, běh skutečného senzoru nebo klinické ověření reportu |
| Restart kontejnerů | hlášená odpověď za 32 sekund a zachování 288 měření | restart kontejnerů není restart celého NAS ani výpadek napájení |
| Ruční záloha | `pg_dump`, výpis katalogu přes `pg_restore -l`, následný restart služeb | seznam obsahu dumpu není jeho načtení do čisté DB, shoda obnovených dat ani úplná obnova |
| Správa kontejnerů | obrazy a kontejnery z CLI viditelné v příslušných záložkách Container Manageru, Projekt prázdný | není doklad instalace přes grafické vytvoření projektu |

Jeden řádek o 18/18 pracovních krocích nepřebíjí samostatný seznam neověřených částí. Stejně tak zelený health, zachované syntetické měření nebo úspěšný restart nejsou obecná záruka alarmů, životnosti úložiště a nepřetržitého provozu.

## Paměť: čísla mají konkrétní rozsah

V klidu po deseti minutách uvádí projekt přibližně 225 MB pro backend, 54 MB pro databázi a 5 MB pro nginx, souhrnně přibližně 0,3 GB **bez dohledového centra**. To není celá spotřeba NAS: před pokusem byl už použit přibližně 1 GB swapu. S GlucoBite zůstávalo přibližně 0,45 GB volné paměti. Nejnižší volná paměť během zkoušky byla podle záznamu 0,41 GB a swap narostl přibližně o 0,17 GB.

Vzorkování paměti probíhalo po deseti sekundách. Hlídač měl zastavit zkoušku pod 150 MB volné paměti nebo při přírůstku swapu o 0,5 GB; podle záznamu nezasáhl. Tyto vzorky nezaručují zachycení každé kratší špičky. Pokus běžel s limity paměti kontejnerů a omezenou syntetickou sadou, takže čísla nelze vydávat za odhad maxima velkého reportu, více uživatelů nebo jiných běžících balíčků.

Projektový návod po této zkoušce opouští dřívější obecné „2 GB nestačí“. Přesnější je datované „konkrétní DS224+ běžel za uvedených podmínek, ale bez rezervy“. Zároveň zůstává doporučení 4 GB a více; nad tímto doporučením se zde neprovádí nový kapacitní test.

## Praktické rozdíly v návodu

Původní NAS návod vysvětluje odlišnosti DSM: přenos přes `scp -O` při vypnutém SFTP, Python v dočasném kontejneru kvůli staršímu systémovému Pythonu, skupinová oprávnění sdílené složky, port 8443 a samostatné omezení paměti. Zmínka o těchto krocích vysvětluje, proč obecný příkaz pro jiný Linuxový server nemusí stačit. Není to nově vykonaný postup v prostředí čtenáře. V repozitáři od 25. 11. 2026 pomocníci `install` a `nainstaluj` nepoužívají `str.removeprefix`, aby podle changelogu běžely i se starším Pythonem 3.8 systému DSM; `nainstaluj` adresu s portem (například 8443) odmítne a odkáže na ruční postup NAS. Na NAS to dokumentace nezkoušela.

Před vlastní realizací určete model/architekturu, verzi DSM a Container Manageru, volnou paměť, jedinou cílovou složku a ochranu ostatních dat. Vyberte cestu sestavení odpovídající kapacitě, zajistěte vlastní konfiguraci a záznam výsledku každého kroku. Původní příkazy a oprávnění vycházejí z projektového `docs/self-host/NAVOD-SYNOLOGY-NAS.md`; tato kapitola nepřenáší jeho skryté konfigurační řádky, skutečné adresy nebo přístupové údaje.

Neúspěšný přenos, chyba oprávnění, chybějící obraz a nedostatečná paměť jsou různé fáze; nenahrazujte je jedním tvrzením „NAS nefunguje“. Ukládejte netajnou verzi, fázi, očekávaný a skutečný výsledek. Nedoloženou obnovu nebo vzdálený přístup nelze uzavřít tím, že se podařilo sestavit obraz.

## Co zůstává otevřené

Projekt výslovně neověřil na tomto NAS Tailscale včetně TUN a certifikátu, telefon a widget, spuštění úloh z Plánovače úloh, Hyper Backup složky GlucoBite, restart celého NAS, dohledové centrum, ARM variantu ani model se 4 GB a více. Dialog Plánovače byl jen otevřen a zavřen; ruční příkaz v SSH není běh plánované úlohy. Úloha Hyper Backup pro tuto zkušební složku nevznikla. Nebyla doložena obnova dumpu do čisté databáze ani náhlý výpadek proudu.

Webový návod z 5. listopadu 2026 výslovně označuje za **neověřené na testovacím NAS** také stažení zdrojů pomocí Gitu či ZIPu v kroku 6 a aktualizaci na novější verzi v kroku 13. Doložená první instalace způsoby A i B a restart kontejnerů s daty proto nepotvrzují tyto přípravné a aktualizační cesty. Zmíněná [aktualizační zkouška na Pi](raspberry-pi-a-usb-zalohy.md) je jiný pokus s vlastními omezeními; nevztahuje se tím na NAS. Jde o převzaté upřesnění mezí zdrojového záznamu, nikoli o další běh testů.

Snímky jsou součástí původních podkladů, ale při tomto přezkumu se ověřily pouze jejich cesty a velikosti. **Obsah, soukromí a práva k 24 obrázkům nebyly posouzeny**, a proto se sem žádný nepřebírá. Tvrzení podkladu, že údaje rozmazal, není náhradou individuální kontroly snímků.

Samostatný nový audit „Den D“ hodnotí opravy jiné neveřejné pracovní větve. Jeho verdikt, počty testů a navazující prompt nejsou dokladem sloučení nebo nasazení těchto změn do současné sestavy. Tento NAS záznam rovněž neznamená zveřejněné vydání aplikace nebo schválenou exportní linku.

## Provenience a ruční rozlišení výsledků

Podklady mají stav k 5. listopadu 2026: `docs/self-host/NAVOD-SYNOLOGY-NAS.md`, zejména tabulka ověření a zkouška DS224+, návazné změněné části `NAVOD-SESTAVENI-NA-PC.md`, `NAVOD-DOCKER-OBECNE.md`, serverových přehledů a relevantní přírůstek projektového backlogu. Původní webový podklad předával zadání jiné session. Následná zdrojová změna webu z 5. listopadu 2026 už převzetí této NAS zkoušky do návodů dokládá; stále neprokazuje sestavení či nasazení webu, novou zkoušku NAS ani prověření snímků. Historické plánovací řádky čtěte podle novějšího konkrétního záznamu, ne jako jednotné aktuální popření zkoušky.

Ruční příklady jsou **NOT_EXECUTED**: úspěšné `pg_restore -l` bez obnovení DB ponechává obnovu otevřenou; úspěšný restart kontejnerů ponechává restart NAS otevřený; řádek 18/18 nepovyšuje výslovně neověřený telefon na ověřený. Původní testy, hardware, DB, příkazy a fotografie se v této dokumentační práci znovu neprováděly.
