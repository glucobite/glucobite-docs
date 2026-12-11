# Provozní kontrola zdraví serveru

[Provozní příručka](README.md) · [Dohled](../dohled/README.md) · [Logy a sběr chyb](logy-a-sber-chyb.md) · [Reference funkcí](../reference/provoz/kontrola-zdravi.md) · [Doložené verze](../zmeny/vydani.md)

Skript scripts/health-check.ps1 je ručně spuštěný diagnostický přehled. Jedním SSH spojením získá vybrané údaje o hostiteli, kontejnerech, odpovědích služeb, logování, zálohách, souhlasech, noční testovací sadě, hlídání i datu certifikátu, revizi a přístupu ke GitHubu. Potom je místně převede na označené řádky. Nic nenasazuje ani automaticky neopravuje. Není to zkouška alarmů v telefonu, doručení upozornění nebo obnovitelnosti zálohy.

## Příprava a spuštění ve vlastní instalaci

Potřebujete PowerShell nejméně 5.1, dostupný SSH klient, oprávnění na cílovém hostiteli a odpovídající cesty i názvy služeb. Skript používá společné SSH helpery a místní backend/utils/log_noise_rules.json. Obsah pravidel není potřeba získávat z produkčních logů.

Přepínač Server mění cíl SSH. Od commitu `2de86dc6b` (19. 11. 2026) jde parametry nastavit i cestu repozitáře na hostiteli (Repo), složku se souborem compose relativně k ní (ComposeDir; soubor .env leží o úroveň výš), složku záloh relativně k Repo (ZalohyDir) a jména čtyř kontejnerů (KontejnerBackend, KontejnerDb, KontejnerNginx a KontejnerDohled). Výchozí hodnoty odpovídají serveru autora (pevná cesta ke složce GlucoBite, docker, backups/daily, glucobite, glucobite_db, glucobite_nginx a glucobite-admin-dashboard), takže bez parametrů se chování nemění. Hodnoty se vkládají do příkazů, které běží na serveru, proto skript přijme jen písmena, číslice a znaky _ . / - a jinak skončí s kódem 2. Loopback porty a host pro ověření certifikátu zůstávají ve zdroji pevně uvedené. Před prvním použitím tyto vazby zkontrolujte podle konfigurace vlastní instalace; kopírování autorova soukromého cíle není instalační postup.

Ze složky projektu má příkaz pro vlastní odpovídající instalaci tvar:

```powershell
.\scripts\health-check.ps1 -Server 'spravce@vlastni-server' -Kratce
```

Uvedený cíl je zástupný. Kratce potlačí detailní výpisy přes Say; nesnižuje počet sbíraných údajů. Bez něj jsou detaily viditelné. SSH příprava proběhne před připojením, vzdálený postup se pošle jako celek. Při neúspěšném spojení se vypíše rozpoznaný důvod nebo výslovně zkrácený výpis a skript skončí.

Veřejná instalace podle `deploy/README.md` má jiné cesty a jména kontejnerů. Nápověda skriptu pro ni uvádí tento tvar (cíl je opět zástupný):

```powershell
.\scripts\health-check.ps1 -Server 'spravce@vlastni-server' -Repo /opt/glucobite -ComposeDir deploy -ZalohyDir zalohy -KontejnerBackend glucobite-glucobite-1 -KontejnerDb glucobite-glucobite_db-1 -KontejnerNginx glucobite-nginx-1 -KontejnerDohled glucobite-dohled-1
```

Veřejný skript záloh `deploy/stehovani/zaloha.sh` ale ukládá jiný tvar (soubory `glucobite-*.dump` ve složce `zalohy`) než záloha serveru autora (`*.sql.gz` a značky `set_*.done`). Řádky „poslední dump DB“ a „poslední ÚPLNÁ sada“ proto na veřejné instalaci ukážou problém nebo nevime i u zdravé zálohy; zálohu tam ověřte sami výpisem složky záloh.

1. Zkontrolujte cíl a připravenost vlastní instalace.
2. Spusťte kontrolu a dokončete případnou autentizaci SSH podle svého nastavení.
3. Čtěte jednotlivé řádky i souhrn. Samotný zelený dílčí řádek není výsledek všech oblastí.
4. U problému rozlište poruchu služby od neúplného měření a pokračujte odpovídající provozní kapitolou.
5. Po nápravě opakujte dotčenou kontrolu. Návrh opravného příkazu ve výpisu není dokladem, že jej skript provedl.

<a id="jak-cist-stav-a-navratovy-kod"></a>
## Jak číst stav a návratový kód

| Označení | Co znamená |
|---|---|
| OK | Konkrétní podmínka implementovaná pro daný řádek prošla. Rozsah důkazu uvádí tabulka níže. |
| !! | Nalezen problém podle pravidel skriptu. Při řádném dokončení vede k exit 1. |
| ?? | Výsledek se nepodařilo určit. Není ekvivalentem úspěchu, ale sám nemění závěrečný exit 0. |
| WARN | Provozní varování, zejména nedostupnost GitHubu. Zobrazí se odděleně a samo nemění exit kód. |

Příprava SSH a chyba spojení také končí kódem 1. Neošetřená chyba parsování může ukončit běh před souhrnem. Po řádném doběhu znamená exit 0 pouze absenci řádků problem; může současně obsahovat neznámé a varovné výsledky. Neexistuje automatický celkový výsledek „vše prokázaně funguje“.

## Sběr a interpretace jednotlivých oblastí

| Oblast | Získaný podklad a pravidlo | Co tím není prokázáno |
|---|---|---|
| Stroj | uptime, kořenový disk, paměť a značka požadovaného restartu. Zaplnění od 80 % je problém, od 90 % má naléhavější text. | Stav všech připojených disků a souborových systémů; údaj o load se označí ok bez zátěžového prahu. |
| Kontejnery | docker ps a první řádek pro každý ze čtyř očekávaných názvů (od commitu `2de86dc6b` z parametrů, výchozí jména serveru autora). Absence, Restarting a unhealthy jsou problém. | Funkčnost celé aplikace, databázová integrita a úspěšný pracovní cyklus. |
| Živost backendu | Loopback /api/health/live s timeoutem 10 s. Pouze textový kód 200 je ok, ostatní jsou problém. | Vzdálená dostupnost přes reverzní proxy a zdravotní funkce telefonu. |
| Souhrn backendu | /api/health, textový status ok/degraded. Nečitelný stav znamená nevime. | Obecná validita JSON nebo nezávislá kontrola každé závislosti. |
| Počet logů | Řádky za posledních 24 h, omezené posledními 4000. Pod 50 je problém, nula má zvláštní hlášku. | Úplný objem všech logů a prokázaná příčina jejich absence. |
| Formát a chyby logů | Posledních 2000 řádků za 24 h: prefix WARNI a traceback/critical. Známé výjimky se vylučují a vykazují zvlášť. | Úplné pokrytí všech událostí za 24 h; tiché selhání příkazu může ovlivnit počty. |
| Dohled | /ready a textové stavy ready a alerting. armed znamená sestaveného hlídače; off/misconfigured jsou problém. | Doručení poplachu k adresátovi. |
| Dohled vidí backend | Pole backend_auth z téže odpovědi /ready (kontrola od 17. 11. 2026, commit `271200e28`). ok znamená, že servisní klíč platí. unauthenticated je problém: backend hlídači vrací 401/403, protože klíč v .env a v souboru klíče dohledu se liší; rada odkazuje na doctor a dohled-klic --prepsat. unreachable (kontrola od commitu `2de86dc6b`) je také problém: backend v posledním cyklu hlídače neodpověděl (výpadek nebo restart); rada odkazuje na řádky backendu a kontejnerů. Jiná hodnota znamená, že hlídač ještě neproběhl nebo je vypnutý (nevime); chybějící pole znamená starší dohled (nevime). | Platnost klíče mimo poslední cyklus hlídače. Hodnota armed sama nedokládá, že hlídač data vidí. |
| Síť dohledu | Text docker inspect musí obsahovat glucobite. | Přesná identita požadované sítě, překlad DNS nebo průchod proxy; kontrola používá podřetězec. |
| Tři potvrzenky záloh | Stáří z mtime souboru: DB má práh 36 h, NAS a server 52 h. Problém až při překročení, rovnost projde. Rozpoznaný neúspěšný obsah přidá další problém. | Skutečná obnova dat. Čte se jen začátek 400 bajtů a hledané vzory, nikoli plné schéma potvrzenky. |
| Poslední dump | Nejnovější soubor *.sql.gz ve složce záloh (parametr ZalohyDir) podle času změny. | Úplnost archivu; samotná existence dumpu nestačí pro obnovu. |
| Úplná záložní sada | Poslední set_*.done podle jména, čas ze značky a seznam členů. Nad 36 celých hodin je problém; chybějící či nečitelná značka je nevime. | Ověření obsahu každého archivu, kontrolních součtů nebo správnosti všech názvů. |
| Deník odvolání | Zjištění existence souboru v běžícím kontejneru a hledání názvu v poslední úplné sadě. | Stejná verze nebo neporušený obsah deníku. Neběžící kontejner se rozlišuje od neexistujícího deníku. |
| Texty souhlasů | Spuštění kontrolního skriptu v kontejneru; jeho exit 0 = shoda, 1 = problém, jiné = nevime. | Provedení nabízené opravy. Seed příkaz je jen vypsaný návrh. |
| Noční testovací sada | mtime a prvních 600 bajtů test_gate_status.json. Rozpoznaná červená je problém bez ohledu na stáří; zelená do 26 celých hodin včetně je ok, starší varování; chybějící či nečitelná informace je nevime. | Nové spuštění testů, úplný JSON, všechny názvy chyb nebo úspěch dnešního běhu. |
| Hlídání certifikátu | mtime cert_status.json, bez jeho obsahu. Do 30 celých hodin včetně je ok a Hlida=true; jinak nevime/false. | Skutečný běh cronu, platnost certifikátu, připravenost alertingu nebo doručení poplachu. |
| Certifikát | openssl získá datum notAfter pro pevně určený host; záporný počet dní nebo méně než 14 je problém. | Důvěryhodnost celé cesty z hodinek a všech alternativních hostů. Čas se v místním vyhodnocení převádí bez výslovného přiřazení UTC. |
| Revize | První git log na serveru a místním počítači; stejné zkrácené SHA = shoda, rozdíl = nevime. | Čistota pracovního stromu, obsah image ani to, že právě tato revize běží v procesu. |
| GitHub | Omezené ls-remote na main, návratový kód a prvních osm znaků hashe. | Úspěšný budoucí pull, existence ostatních větví a funkčnost alarmů. |

Značky @@KLIC@@ oddělují části jediného SSH výstupu. Get-Sekce vybírá první shodu, ořízne mezery a končí před další značkou. Sběr není atomický snímek: služby se mohou během příkazů změnit. Vzdálený shell pokračuje po některých chybách a stderr mnoha příkazů se potlačuje, proto úspěšné SSH samo nedokládá všechny měřené oblasti.

<a id="nocni-sada-a-hlidani-certifikatu"></a>
## Noční sada a hlídání certifikátu

Tyto řádky odpovídají na dvě různé otázky: jak dopadla poslední celá backendová sada a zda má přehled čerstvý záznam o měření certifikátu. Kontrola sama testy nespouští a žádný e-mail neposílá. Stav noční sady se při řádném dokončení započítá stejně jako ostatní nálezy: červená je problem, stará zelená varovani a chybějící potvrzenka nevime.

Vzdálený sběr u obou souborů počítá stáří z času změny souboru a rozdílu serverových hodin děleného3600 celočíselně. Proto údaj 26h může znamenat i26h59min; přechod do varování nastane až po získání 27 celých hodin. Obdobně hranice hlídání certifikátu 30h připouští údaj30h59min. Záporné celé stáří místní parser odmítá, změna hodin však není samostatně zjišťovaná porucha.

Noční potvrzenku zapisuje docker/run-full-gate.sh a spouští ji scripts/nightly-full-gate.sh podle konfigurace cronu. Odebírá se prvních 600 bajtů a odstraní konce řádků. Get-StavNocniSady pak vybírá první řádek se svislítkem; vlevo je stáří, vpravo text. Rozpoznané `"zelena":false` má přednost a je problém i při staré potvrzence. Zelená platí jako ok jen do 26h včetně. Commit se zkracuje nejvýše na 8 znaků, text může doplnit počty prošlých, padlých a chybných případů. Chybějící pole znamená nevime; není důvod domýšlet úspěch.

Zpracování používá textové regulární výrazy bez ohledu na velikost písmen. Nevaliduje celý JSON ani vzájemnou konzistenci polí. I neúplný text s rozpoznaným prefixem může projít, zatímco potřebné pole mimo prvních 600 bajtů se neuvidí. Nepřiměřeně velké číselné stáří může selhat při převodu na int. Potvrzenka má být omezeným výstupem příslušného skriptu, nikoli libovolným vstupním dokumentem.

Hlídání certifikátu používá pouze stáří souboru, jeho JSON obsah se nepřenáší. Hlida=true znamená čerstvou stopu do 30h včetně. Neprokazuje, že z ní dohled opravdu četl, že je alerting armed nebo že někdo dostal upozornění. Přímé datum notAfter z openssl se posuzuje samostatně: méně než 14 zbývajících celých dní je problém i při čerstvé potvrzence. V takovém případě text doporučí ověřit /ready a /system. Pokud potvrzenka chybí či je stará, upozorní na neznámý stav hlídání. Vypršený certifikát zůstává problémem v obou případech.

Nápravný postup je ověřit skutečný výsledek a čas potvrzenky, konfiguraci spouštění, výstup příslušného jobu a stav dohledu. Pouhé obnovení mtime neprokazuje nové měření. [Reference obou parserů a callbacků](../reference/provoz/kontrola-zdravi.md).

## K-A3H-4: shoda PC a serveru podle plného hashe

V revizi `e1cd233a8` (commit `2de86dc6b`, 19. 11. 2026) má `scripts/health-check.ps1` 831 řádků a SHA-256 (po převodu konců řádků na LF) `262a8e0ff2a51d9c8f20335b4cf9734607740abc68137fb6656a663cdb1e23a9`. Vzdálený postup i místní část ponechávají krátký `git log --oneline -1` pro čitelný výpis, ale navíc čtou celý hash přes `git rev-parse HEAD`. Obě Git operace jsou čtecí.

Funkce `Get-ShodaCommitu` přijme jako platné jen přesně čtyřicet hex znaků po oříznutí a převodu na malá písmena. Dva shodné hashe znamenají `OK`. Neplatná hodnota i dva rozdílné platné hashe znamenají `?? / nevime`, nikoli `!!`; samy proto nemění závěrečný exit 0.

Srovnávací řádek se vytvoří jen tehdy, když jsou současně neprázdné také oba krátké výpisy. Chybí-li krátký serverový nebo místní commit, může srovnávací řádek úplně chybět. Shoda plných hashů navíc nedokládá čistý pracovní strom, vazbu checkoutu na běžící kontejner ani úspěšné nasazení. Při provozním rozhodnutí proto čtěte i okolní řádky, stav služeb a samostatnou deploy evidenci.

Tato změna byla nyní pouze staticky přečtena. Nebyl spuštěn Git, SSH, health-check ani nový test.

## Kontrola přístupu ke GitHubu

Vzdálený příkaz vypíná interaktivní prompt Gitu, má timeout 20 s, bere vstup z /dev/null a potlačuje stderr. Používá ls-remote na refs/heads/main, tedy nestahuje objekty ani nemění pracovní strom. Do výstupu předá RC a z prvního řádku odpovědi osm znaků; nevypisuje URL remote.

Místní Get-StavGithub přijme RC=0 společně s osmiznakovým hexadecimálním hashem jako ok. Timeout 124, jiná chyba, chybějící sekce i neplatný hash znamenají varovani. To může zabránit pozdějšímu nasazení přes Git, ale samo to není důkaz aktuální poruchy zdravotní aplikace. Kontrola neprovádí opravu klíče, přihlášení ani konfigurace remote.

Parser je jednoduchý: u opakovaných platných polí vítězí poslední, neplatný následující hash starší platný nesmaže. Příliš velké číslo RC může při převodu na int vyvolat chybu. Běžný omezený výstup příkazu takové hodnoty nevytváří; důležité je nepovažovat parser za obecný validátor libovolného vstupu.

## Známé výjimky logů

Get-JmenoviteVyjimky čte stejný lokální JSON jako backendový sběr. Před vložením vzorů do vzdáleného textu odmítá krátké prefixy, apostrof, nové řádky, ne-ASCII a duplicitní identifikátory. Každé pravidlo musí mít i logger: prázdný logger nebo logger s mezerou, apostrofem či uvozovkou odmítne celý seznam. Kontrola zdraví logger jen ověří, ve vzdáleném grepu ho nepoužívá. Vadný seznam se nezkrátí na validní část: nepoužije se žádná výjimka a výpis to označí problémem. Prázdné pole pravidel je přípustné.

Na serveru jde o pevné podřetězce řádků přes grep, zatímco backend posuzuje logger a prefix zprávy. Shodný soubor pravidel proto nezaručuje totožný počet vyřazených událostí. Podrobnosti vysvětlují [logy a sběr chyb](logy-a-sber-chyb.md).

## Omezení, která je nutné při čtení výpisu znát

Chybějící sekce stroje se u požadavku restartu vyhodnotí jako ok, protože není nalezen řetězec REBOOT. Obdobně chybějící či nečíselná sekce WARNI vede k ok formátu logů. Není to důkaz získaného negativního měření. Název sítě se kontroluje podřetězcem, takže i jiný název obsahující glucobite může projít. Izolované zkoušky tyto větve reprodukovaly.

Úplně chybějící sekce ZALOHY nevytvoří tři řádky nevime: cyklus nemá platné položky a přeskočí je. Proto ověřte, že ve výpisu skutečně existují všechny tři potvrzenky. Časová značka sady v budoucnosti může projít jako dostatečně čerstvá. Časy se opírají o různé hodiny a pásma; nelze je zaměnit za nezávislé ověření konzistence. Poškozené číselné stáří potvrzenky může vyvolat neošetřenou chybu.

Kontrola sady porovnává také nejnovější dump se značkou. Novější dump bez dokončené sady označuje problém. Pro obnovu je rozhodující dokončená sada a následný ověřený obnovovací postup, nikoli zelená existence libovolného *.sql.gz.

## Co bylo ověřeno při dokumentování

Původní funkce, společný parser a vymezená část místního vyhodnocení prošly 48 kontrolami s umělými textovými sekcemi, pevnými hodinami a soubory pravidel uvnitř pracovní složky dokumentace. Dalších devět původních testových případů zahrnulo tři statické kontroly a šest skutečně vykonaných PowerShell zkoušek parseru GitHubu. Žádný případ nebyl přeskočen pro chybějící PowerShell.

Nebylo spuštěno celé health-check, SSH, GitHub připojení, skutečné čtení produkčních logů či potvrzenek, databázová kontrola ani certifikát hostitele. Část sestavení vzdáleného příkazu a konečné procesní návratové kódy mají pouze kontrolu zdroje. Zjištěné meze tohoto dřívějšího běhu jsou v evidenci nálezů. Aktuální run2b změnil porovnání commitu; nové testové zdroje byly nyní jen staticky přečteny a nebyly spuštěny.


Nové dva parsery a přesný oddíl místního vyhodnocení noční sady/certifikátu byly ověřené na syntetických sekcích s pevnými hodinami. Celý rozdíl proti předchozímu převzatému zdroji má i tokenové porovnání. [Rozsah a meze nového ověření](../vyvoj/overeni-dokumentace.md#overeni-provozni-delta-20261023).


