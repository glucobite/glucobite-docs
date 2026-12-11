# První správce a pozvánky: provozní postup

[První server](../instalace/prvni-server.md) · [Konfigurace backendu](../instalace/konfigurace-backendu.md) · [Technický průchod](../technika/domacnost-pozvanky-a-prvni-spravce.md) · [Instalační kód: reference](../reference/backend/instalacni-kod.md)

## Před spuštěním

Rozhodněte, jak vznikne první správce:

- nastavený silný `ADMIN_PASSWORD` znamená seed účtu z `ADMIN_EMAIL`, pokud je tabulka `users` prázdná,
- prázdný nebo whitespace `ADMIN_PASSWORD` seed vypne; správce vznikne až první úspěšnou registrací na úplně prázdném serveru. V současném kódu repozitáře (R3-8) k tomu registrace potřebuje [jednorázový instalační kód](#instalacni-kod) z logu serveru. Starší backend bez této změny, například historický 1.52.0, kód nevyžadoval; [novější nasazení](../zmeny/vydani.md) už zahrnuje run5 1.53.0 i všechna pozdější vydání až po backend 1.56.0 (nasazen 18. 11. 2026) z 18. listopadu 2026.

Prázdné heslo není od současného zdroje production validační chyba. Neprázdné slabé či známé výchozí heslo jí zůstává. `ADMIN_EMAIL` nemá účinek, když je seed vypnutý, a pozdější změna obou hodnot neopraví existující účet.

Před povolením první registrace ověřte zamýšlenou prázdnou databázi a volbu FIRST_ADMIN_EMAIL. Při neprázdné rezervaci musí první účet odpovídat této adrese. Rezervace ale není ověřením e-mailu ani tajemstvím. Tajemstvím je v současném kódu repozitáře jednorázový instalační kód; bez něj první správce nevznikne ani při prázdné rezervaci. Na starším backendu bez R3-8, například historickém 1.52.0, zůstává při prázdné rezervaci možnost, že roli správce získá první úspěšný žadatel. Po vzniku prvního účtu už tato větev neuděluje další správce; běžná registrace se řídí dalšími režimy.

<a id="vyhrazeny-prvni-spravce"></a>
## Vyhrazený e-mail prvního správce

Při prázdném `ADMIN_PASSWORD` se seed správce nezakládá. Provozovatel může v konfiguraci serveru nastavit `FIRST_ADMIN_EMAIL`, například synteticky `spravce@example.invalid`. První správcovská registrace na serveru bez jediného účtu potom přijme pouze adresu shodnou po odstranění krajních bílých znaků a převodu na malá písmena. V současném kódu repozitáře se adresa porovnává až po platném instalačním kódu a heslové policy. Pole je volitelné a má výchozí prázdný text. Prázdná nebo whitespace hodnota adresu neomezuje; startup na to při vynechání seedu upozorní logem `seed.first_admin_unprotected`, ale samotné varování registraci nezablokuje.

Rezervace je porovnání adresy, ne ověření vlastnictví schránky nebo další instalační tajemství. Účet vzniká s `email_verified=false`; tato první-správcovská metoda neprovádí automatické přihlášení. `ADMIN_EMAIL` zůstává jinou volbou pro seed s neprázdným `ADMIN_PASSWORD` a prázdné `FIRST_ADMIN_EMAIL` nedoplňuje. Jestliže již tabulka `users` obsahuje jakýkoli účet, první-správcovská metoda vrátí false ještě před touto rezervací: pozdější změna nastavení nikoho nepřejmenuje ani nepovýší na správce.

| Situace při první registraci (současný kód repozitáře) | Výsledek zdrojové větve |
|---|---|
| Server již obsahuje účet | První-admin metoda větev nevyřídí; router pokračuje pozvánkou domácnosti, veřejným/studijním režimem či odmítnutím. |
| Úplně prázdný server, chybí nebo nesedí instalační kód, veřejná i studijní registrace vypnuté | Audit odmítnutí, commit a HTTP 403; správce nevznikne a kód dál platí. |
| Úplně prázdný server, chybí nebo nesedí instalační kód, `ENABLE_REGISTRATION` nebo `STUDY_MODE` zapnuté | Žádost pokračuje běžnou cestou; může vzniknout běžný účet, nikdy správce. |
| Úplně prázdný server, kód platí, rezervace prázdná | Při splnění heslové policy vznikne první správce a kód zanikne. |
| Úplně prázdný server, kód platí, rezervace neprázdná a adresa shodná | Vytvoření správce, audit a commit; registrační odpověď 202 bez tokenu. |
| Úplně prázdný server, kód platí, rezervace neprázdná a adresa jiná | Audit odmítnutí, commit a HTTP 403; další registrační větev se už nezkouší a kód dál platí. |
| Kód platí, ale heslo neprojde policy | 422 přijde před porovnáním rezervované adresy; kód dál platí. Strukturu požadavku ověřuje framework ještě před vstupem do služby. |

Nový odmítací audit je `auth.register_first_admin_rejected`. Následující warning používá maskovaný **zadaný** e-mail a důvod `email_neni_FIRST_ADMIN_EMAIL`, u instalačního kódu `setup_token_chybi`, `setup_token_neplatny` nebo `setup_token_neni_aktivni`; samotný kód se neloguje; pevná odpověď nevypisuje nakonfigurovanou adresu. Nejde o záruku ochrany všech jiných logů. Commit se provede před 403 a při úspěchu ukončí transakční zámek. Chyba auditu nebo commitu není garantovanou 403; metoda nemá vlastní obecný catch ani rollback.

Serverové důvody a skutečný text telefonu se mohou lišit. [Převod chyb v mobilu](../technika/registrace-reset-hlasky.md#r2-registracni-brany) vysvětluje, proč může i tento nesoulad adresy skončit obecnou větou o pozvánce. Vyhrazení adresy na serveru samo nezapíná registrační odkaz v každém sestavení telefonu; formulář má vlastní podmínky dostupnosti. [Přesná konfigurace](../instalace/konfigurace-backendu.md#cfg-be-first-admin-email) · [Jednotlivé pomocné funkce a zprávy](../reference/backend/registracni-brany.md). Platnost nasazení sleduje [kanonická matice vydání](../zmeny/vydani.md), nikoli samotná přítomnost tohoto kódu.

<a id="instalacni-kod"></a>
## Instalační kód prvního správce

**K čemu slouží:** Prázdný server bez seed správce vypíše při startu do logu jednorázový kód. Jen kdo ho zná, založí prvního správce. Bez kódu se správcem nestane náhodný první návštěvník nového serveru.

**Platnost:** zdrojové chování změny R3-8 (revize `b8523e44`), zařazené do backendu 1.53.0. Run5 byl podle [evidence vydání](../zmeny/vydani.md#run5-nenasazeno) nasazen **1. listopadu 2026 v 08:13**; naposledy je doložen backend **1.56.0 od 18. listopadu 2026 09:33** (revize `1dae80729`, potomek `b8523e44`; `docs/changelog/EVIDENCE-NASAZENI-SERVER.md`, řádek 99). Starší 1.52.0 (`9c64f610`) kód nevyžadoval ani nevypisoval. Název historické kotvy „run5-nenasazeno“ zůstává kvůli odkazům a nepopisuje dnešní stav. Postup platí jen pro **úplně prázdný** server s prázdným `ADMIN_PASSWORD`; server s účty kód nevytváří. Provozní evidence novějšího vydání není dokladem provedené první registrace na prázdném serveru.

**Než začnete:**

- prázdná databáze, `ADMIN_PASSWORD` prázdné, volitelně nastavené `FIRST_ADMIN_EMAIL`,
- `ENABLE_REGISTRATION` i `STUDY_MODE` vypnuté, dokud nevznikne správce. Při zapnuté veřejné registraci může žádost bez platného kódu založit běžný účet (viz Když to nejde); při zapnutém studijním režimu server místo vysvětlení o instalačním kódu odpoví větou o chybějícím nebo neplatném zvacím kódu,
- přístup ke čtení logů kontejneru backendu,
- telefon s aplikací, která umí zadat adresu serveru, a server zatím dostupný jen z domácí sítě.

**Postup:**

1. Spusťte backend podle [prvního serveru](../instalace/prvni-server.md). Očekávání: start doběhne a v logu je jeden řádek s událostí `seed.first_admin_setup_token`.
2. Najděte kód v logu. V adresáři `docker` vlastní kopie:

   ```bash
   docker compose --env-file ../.env logs glucobite | grep setup_kod | tail -n 1
   ```

   Pro sestavu podle `deploy/README.md` použijte její soubor Compose. Pomocník `python3 deploy/glucobite.py nainstaluj` (v repozitáři od 25. 11. 2026) kód na konci vypíše sám; čte jen log od svého restartu backendu, protože po restartu platí jen nově vypsaný kód. Hledání podle `setup_kod` vybere jen řádek s kódem; text `setup_token` obsahují i vysvětlující řádky `seed.admin_skipped` a `seed.first_admin_unprotected`. Kód má tvar `XXXX-XXXX-XXXX-XXXX` v poli `setup_kod`. Platí jen **poslední** vypsaný kód; starší řádky z předchozích startů neplatí. Příkaz nebyl při tvorbě dokumentace spuštěn.
3. V aplikaci na přihlášení zadejte do pole **Server** adresu svého serveru a otevřete **Vytvořit účet**.
4. Vyplňte e-mail (při nastaveném `FIRST_ADMIN_EMAIL` přesně tuto adresu), heslo a jeho potvrzení. Do pole **Kód pozvánky (od správce serveru)** opište instalační kód. Velikost písmen, mezery a pomlčky nevadí.
5. Odešlete registraci. Očekávání: potvrzení „Účet je připravený“ bez automatického přihlášení.
6. Přihlaste se novým účtem. Teprve potom server pusťte do internetu a další členy domácnosti zvěte [pozvánkou](../uzivatel/domacnost-a-pozvanky.md).

**Jak ověřit úspěch:** přihlášení projde a účet má správcovské funkce, například seznam pozvánek. V logu je `auth.register_first_admin_success` s ID účtu. Kód od této chvíle neplatí ani po restartu, protože server už není prázdný.

**Když to nejde:**

| Co vidíte | Pravděpodobná příčina | Co udělat |
|---|---|---|
| V logu není řádek s `setup_kod` | V DB už je účet, nebo je nastavené `ADMIN_PASSWORD`; případně běží backend bez R3-8 | Ověřte prázdnost DB, `ADMIN_PASSWORD` a skutečně běžící verzi. Na serveru s účty se kód nevytváří. |
| Server odmítne registraci větou o instalačním kódu; starší APK 1.41.0+55 místo ní ukáže „Kód pozvánky neplatí…“ nebo „bez pozvánky registrovat nejde“ | Chybí kód, je překlepnutý, nebo byl backend mezitím restartován | Vezměte poslední řádek logu a zadejte kód znovu. Starší APK 1.41.0+55 serverovou větu nahrazuje vlastní obecnou větou; novější zdrojový stav ukáže přímo větu serveru. Samotná instalace novějšího APK nedokládá provedení této větve. |
| „Instalační kód teď neplatí“ | Server je prázdný, ale proces nemá aktivní kód; například účty zmizely za běhu | Restartujte backend a použijte nově vypsaný kód. |
| 403 o vyhrazeném e-mailu | Kód sedí, ale adresa se liší od `FIRST_ADMIN_EMAIL` | Použijte vyhrazenou adresu; kód dál platí. |
| 422 kvůli heslu | Heslo nesplňuje pravidla serveru | Zvolte silnější heslo; kód dál platí. |
| Vznikl běžný účet místo správce | Na prázdném serveru byla zapnutá veřejná registrace a žádost přišla bez platného kódu | Cesta k prvnímu správci je uzavřená, dokud v DB zůstává účet. Řešení vyžaduje vědomý zásah do dat; aplikace ani tato dokumentace k tomu postup nenabízí. |
| Registraci odmítne „Kód pozvánky neplatí…“ na serveru se správcem | Server už není prázdný; kód se bere jako pozvánka domácnosti | Instalační kód zde nemá význam; požádejte správce o pozvánku. |

**Bezpečnost:** S kódem zacházejte jako s heslem, dokud nevznikne správce. Neposílejte ho a nevkládejte řádek logu do chatu ani tiketu. Kód se neloguje při odmítnutí, nevrací se v HTTP odpovědi a nejde do telemetrie chyb. Je ale čitelný pro každého, kdo vidí logy kontejneru. Po vzniku správce je bezcenný. Ručně ho zneplatníte restartem backendu, po kterém platí jen nový kód. [Formát, životnost a funkce](../reference/backend/instalacni-kod.md).

**Telefon:** Nápověda pole registrace ve starším APK 1.41.0+55 uvádí, že první účet bez kódu se stane správcem, což pro server s R3-8 neplatí. Novější zdrojový stav (`1e4d0536`, větev APK 1.42.0+56; [doložená sestavení a instalace](../zmeny/vydani.md#run5-nenasazeno)) ji změnil: první účet zadá do pole jednorázový instalační kód z logu serveru. To odpovídá serveru s R3-8, oproti staršímu backendu 1.52.0, který kód nevytváří a správcem udělá první účet s prázdným polem kódu; vyplněné pole tam cestu prvního správce přeskočí. Nová nápověda nezmiňuje, že zapnutá veřejná registrace založí bez platného kódu běžný účet, proto platí předpoklad výše: `ENABLE_REGISTRATION` vypnuté, dokud správce nevznikne. Starší APK 1.41.0+55 na 403 při hlášené podpoře pozvánek ukáže vlastní obecnou větu místo serverového vysvětlení. Novější zdrojový stav (`1d4fc0e2`, [doložená sestavení a instalace](../zmeny/vydani.md#run5-nenasazeno)) ukáže větu serveru, která obsahuje „nemá správce“. [Texty telefonu](../technika/registrace-reset-hlasky.md#r2-registracni-brany). Podle evidence je v telefonu od 12. listopadu dopoledne APK **1.46.0+60** z revize `2aef011b2` (`docs/changelog/CHANGELOG-APK.md`, řádek 27), která je potomkem `1e4d0536` i `1d4fc0e2`. Předtím tam bylo APK **1.44.0+58**, majitelem hlášené jako instalované 6. listopadu v 08:11, z revize `d8a1bf1c4`, rovněž potomka obou změn. APK 1.45.0+59 se neinstalovalo. Samotné hlášení instalace není zkouškou těchto registračních hlášek.

**Stav kontroly:** proti zdroji na revizi `b8523e44`, výběr věty v telefonu také proti `1d4fc0e2`, nápověda pole proti `1e4d0536` (shodně na `d16c3fc7` i `cab5492b`) a vydanému APK `e79978bc`, registrace tehdy nasazeného backendu 1.52.0 proti `9c64f610`. Skutečný průchod na serveru ani v telefonu nebyl proveden. Aktualizace tohoto návodu z 5. listopadu pouze sjednocuje platnost vydání s již přijatou chronologií; neobnovuje tento starší rozbor celých funkcí a nevytváří nový provozní test.

## Startup a schéma

Startup po připojení k DB pod globálním PostgreSQL zámkem provede `alembic upgrade head` a teprve potom `run_seed_if_empty`. Pro household pozvánky musí skutečný DB head obsahovat 0107. Veřejný capability údaj `household_invites=true` je sestavený ze zdroje a sám neprokazuje, že migrace doběhla.

Existence tabulky není úplná kontrola jejího schématu: migrace 0107 při existující tabulce vrátí no-op. Při obnově či ruční opravě proto porovnejte také sloupce a unikátní index. Downgrade je datově destruktivní pro pozvánky.

## Bezpečné vydání pozvánky

Správce se přihlásí vlastním účtem a zavolá create endpoint. Plaintext kód a deep link se objeví pouze v odpovědi 201; bezpečně je předejte adresátovi a neukládejte do veřejných logů. Seznam později ukáže jen poznámku, stav a časy.

Pro registrační deep link PUBLIC_BASE_URL ovlivňuje parametr serveru; při prázdné hodnotě musí klient znát server jinak. Ověřovací zpráva zároveň potřebuje neprázdnou veřejnou základní adresu, jinak se neposílá. [SMTP podmínky a token](../technika/overeni-emailu-a-vymaz-pozvanek.md#kdy-se-zprava-skutecne-zkusi-poslat) rozlišují obě použití. Zdroj zde neověřuje HTTPS ani dosažitelnost URL.

## Kontrola a odvolání

Aktivní pozvánky mají sedmidenní TTL. Limit 20 je počítaný na autora a není tvrdě zajištěn při souběhu; automatizovaný klient proto nemá paralelně vydávat pozvánky až k hranici. Pokud create selže po vygenerování kódu, nepovažujte nevrácený kód za vydaný.

Odvolání před použitím je idempotentní. Po použití vrací 409, protože pozvánka už reprezentuje vzniklý účet. Odvolání ani expirace nemažou účet. Úprava role, deaktivace a výmaz člena nejsou součástí household routeru a musí se řídit vlastními procesy účtů a dat.

## Pozorování bez přehnaného závěru

Logy `household.invite_created`, `household.invite_revoked`, `auth.register_first_admin_success` a `auth.register_household_success` obsahují ID, nikoli plaintext kód. Jednotlivý log dokládá dosažení daného místa kódu; není sám náhradou kontroly commitu, schématu a výsledného účtu. Chybová session se v `get_db` uzavírá, ale zde není explicitní aplikační rollback handler, proto provozní dokumentace neslibuje vlastní obnovu každé dílčí DB chyby.

## Aktuální stav vydání

Tabulku pozvánek a schéma **0107 (head)** přinesl backend **1.50.0** dne 29. října; **1.51.0** přidal ověření e-mailu pozvaných, rezervaci `FIRST_ADMIN_EMAIL` a anonymizaci pozvánek po smazání účtu. Instalační kód R3-8 patří do run5 **1.53.0**, projektově doloženého od **1. listopadu 08:13**. K 4. listopadu byl posledním doloženým provozem backend **1.54.0 od 07:10**, stále 0107. Nasazovací skript po startu kontejneru skončil kódem 1 kvůli Tracebacku; následné samostatné A3b a A4 uvádějí 0107 (head) a 29 OK, serverový řádek byl zapsaný ručně s označením RUCNE. Tehdy nejnovější APK **1.43.0+57** majitel hlásil jako instalované v 07:16. Backend **1.54.2** (6. listopadu) přešel na schéma 0109, které tabulku pozvánek nemění. Backend **1.55.1** byl nasazen 12. listopadu 2026 v 07:31 (revize `d240ba394`, schéma 0109; `docs/changelog/EVIDENCE-NASAZENI-SERVER.md`, řádek 96) a dohled **1.17.17** v 07:32 (`docs/changelog/EVIDENCE-NASAZENI-DOHLED.md`, řádek 98). Naposledy je doložen backend **1.56.0** od 18. listopadu 2026 v 09:33 (revize `1dae80729`, schéma 0109; řádek 99) a dohled **1.18.0** od 09:39 (revize `d47ce4be4`; řádek 101). V telefonu bylo podle evidence od 12. listopadu dopoledne APK **1.46.0+60** (předtím **1.44.0+58**, instalace 6. listopadu v 08:11); APK 1.45.0+59 se neinstalovalo. Dnes je v telefonu APK **1.48.1+65** (nainstalováno 20. listopadu 2026 přes 1.48.0+64 se stejným kódem aplikace; 1.48.0+64 bylo nainstalováno 19. listopadu 2026 přes 1.47.0+63, jehož instalace byla nahlášena téhož dne; předtím 1.46.2+62 od 17. listopadu 2026). Tato projektová evidence nepotvrzuje úplný průchod první registrací, vytvořením nebo odvoláním pozvánky; dokumentátor nic z toho neprováděl. [Přehled vydání](../zmeny/vydani.md#run6-nasazeni) zachovává samostatné fáze i historické výsledky. Žádný z těchto provozních údajů nenahrazuje ověření konfigurace konkrétního nově instalovaného serveru.