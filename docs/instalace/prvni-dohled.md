# Připravit samostatné dohledové centrum

[Instalace](README.md) · [První server](prvni-server.md) · [Konfigurace dohledu](konfigurace-dohledu.md) · [Aktualizace dohledu](../provoz/nasazeni-dohledu.md) · [Přístup a připravenost](../provoz/dohled-pristup-a-pripravenost.md)

## Doporučená cesta: profil `dohled` ve vzoru `deploy/`

Na serveru nainstalovaném podle `deploy/README.md` zapnete dohled podle souboru `deploy/README-dohled.md` v repozitáři [glucobite/glucobite](https://github.com/glucobite/glucobite). Ve zkratce, z kořene repozitáře:

1. `python3 deploy/glucobite.py dohled-klic` zapíše klíč dohledu (`ADMIN_DASHBOARD_SERVICE_KEY` z `.env`) do `deploy/dohled-secrets/service-key` s vlastníkem `10001` a právy `640`. Když to nejde, vypíše POZOR a dva příkazy k ručnímu spuštění.
2. `docker compose -f deploy/docker-compose.yml --env-file .env --profile dohled up -d --build` sestaví a spustí službu `dohled`.
3. `curl -s http://127.0.0.1:8876/ready` na serveru vrátí `{"status":"ready",…}`; pole `backend_auth` říká, zda hlídač upozornění vidí server.
4. Z vlastního počítače se připojíte tunelem `ssh -L 8876:127.0.0.1:8876 <uživatel>@<server>`, v prohlížeči otevřete `http://localhost:8876` a přihlásíte se účtem správce.

Dohled poslouchá jen na `127.0.0.1` serveru a do internetu nepatří. Volitelné nastavení (`GB_DOHLED_*`) a upozornění přes webhook popisuje tentýž soubor. Skripty `admin-dashboard/deploy-dashboard.ps1` a `admin-dashboard/deploy/redeploy.sh`, o kterých mluví zbytek stránky, patří k sestavě autora a ve veřejném repozitáři nejsou.

Dohled je samostatná FastAPI/Jinja aplikace a kontejner. Backendový docker-compose ji nespouští. Zdrojový postup byl přezkoumán 24. října 2026; nová instalace, prohlížeč, webhook ani server nebyly použity. Dřívější doklad nasazení 1.17.3 se vztahuje k původní sestavě.

## Připravit přístup a role

1. Nejprve zprovozněte a ověřte vlastní backend. Určete jeho **interní** adresu pro kontejner dohledu a **veřejný** HTTPS origin pro prohlížeč. Zapište síť Dockeru, vlastní doménu/port a povolené LAN/VPN rozsahy. Otevřený port 9443 není sám omezení přístupu.
2. Připravte oddělený backendový `ADMIN_DASHBOARD_SERVICE_KEY` a stejnou hodnotu bezpečně dostupnou dohledu jako soubor service-key. Jde o jiný rozsah než STATUS_API_KEY a jiný údaj než uživatelské heslo. Nesmí být v prohlížeči ani veřejném příkladu.
3. Připravte skutečný administrátorský účet backendu a role pro dohled. Soubory admin-username/admin-password slouží provoznímu hlídači; automaticky nepřihlašují návštěvníka prohlížeče. Vlastní účet a začlenění mezi servisní účty ověřte podle konfigurace, ne podle jména v příkladu.
4. Rozhodněte o oznamovacích cestách a jejich příjemcích. ha-webhook-url, volitelná sekundární URL a deadman URL jsou přístupové údaje. Před jejich aktivací ověřte zamýšlené cíle a oddělení zkoušky od skutečných příjemců. Při vědomě vypnutém alertingu nebude dohled tímto hlídačem doručovat upozornění; zobrazená data mohou být dostupná dál.
5. Vlastní tajné soubory vytvoří správce mimo veřejný repozitář se správnými právy pro běhové UID/GID. Jejich obsah se nevkládá do příkazové historie ani dokumentace. Kontejner dostává pouze potřebné soubory jako read-only mount. API klient si již načtený service-key drží; výměna souboru nemusí změnit existujícího klienta bez nového procesu. Pro veřejné rozložení `deploy/` popisuje `deploy/README-dohled.md` na HEAD `f9b3b0dcc` výměnu hesla nebo webhooku hlídače (starý soubor smazat, zapsat nový, vrátit vlastníka `10001` a práva `640`, restartovat dohled) a výměnu `service-key` změnou `ADMIN_DASHBOARD_SERVICE_KEY` v `.env`, příkazem `python3 deploy/glucobite.py dohled-klic --prepsat` a novým `up -d`; bez `PATIENT_OPS_PSEUDONYM_SALT` v `.env` se tím změní štítky pacientů `P-…`. E-mail hlídače v `PATIENT_OPS_SERVICE_ACCOUNTS` ho vyřadí ze sledovaných pacientů.

## Co je dnes ve skriptu pevné

| Vrstva | Současná implementace a potřebná vlastní kontrola |
|---|---|
| Dockerfile | Python 3.12-slim, přímé runtime piny FastAPI 0.110.0/Jinja2 3.1.6/Uvicorn 0.27.1, port 8876, jeden worker, --no-access-log. Seznam není úplný hashes lock všech transitivních balíčků. |
| redeploy.sh | Počítá svůj repo root; vytváří glucobite-admin-dashboard. Vezme síť nginx kontejneru obsahující glucobite, jinak docker_glucobite_net. |
| Tajné soubory | Zdroj je v HOME uživatele spouštějícího skript, cíl mountů je pevná cesta uvnitř kontejneru. Záměna uživatele za root změní HOME a tím hledanou sadu. |
| Adresy | App umí DASHBOARD_BACKEND_ORIGIN, DASHBOARD_ALLOWED_HOSTS, DASHBOARD_ALLOWED_ORIGINS, DASHBOARD_PUBLIC_URL a DASHBOARD_SECRET_DIR. **redeploy.sh tyto adresní proměnné nepředává.** Pouhé exportování na hostiteli je nepřenese do docker run. |
| Proxy | nginx.conf má samostatný 9443 server, projektovou adresu, TLS soubory, přesné LAN/VPN allowlisty a upstream kontejneru. Hlavičky Host/Origin musí souhlasit s app konfigurací. |
| Deklarace | Skript předává privacy_review_confirmed=true a popis lan_vpn. Tato deklarace nevytváří firewall ani nezajišťuje posouzení soukromí vlastní instance. |

Pro novou infrastrukturu proto nejprve připravte přezkoumanou vlastní konfiguraci spuštění, která konzistentně předá adresy, cíle mountů, síť, TLS a pravdivé deklarace. Není doloženo, že samotný současný wrapper tuto přípravu automaticky provede. Vlastní varianta musí zachovat potřebné omezení portu na loopback, read-only běh, dočasný /tmp, drop capabilities, no-new-privileges a požadovaná oprávnění. Dockerfile standardně používá UID 10001; redeploy jej přepíše aktuálním hostitelským UID/GID. Ověřte proto skutečný zvolený uživatelský model a čitelnost mountů.

<a id="doložená-cesta-pro-již-připravenou-sestavu"></a>
## Historický postup sestavy autora

Skripty `admin-dashboard/deploy-dashboard.ps1` a `admin-dashboard/deploy/redeploy.sh` ve veřejném repozitáři nejsou; oddíl zachycuje postup autorovy sestavy. Novou instalaci veďte podle `deploy/README-dohled.md` (oddíl výše). Následující příkaz je vhodný **až po splnění výše uvedených podmínek konkrétní sestavy**. Na Windows z kořene vlastní kopie:

```powershell
.\admin-dashboard\deploy-dashboard.ps1 -Server 'spravce@server.example.invalid'
```

Adresa je nefunkční zástupný příklad. Parametr Server mění SSH cíl, ale pevnou vzdálenou cestu ke složce GlucoBite na serveru autora tím nepřepíše. Wrapper nepushuje místní kód. Vyžaduje odpovídající commit na serveru, provádí git pull a před nasazením zkouší backend /api/health/live. Nováčkovský postup nepoužívá Force k obejití nejasného stavu.

Na Linuxovém serveru v kořeni připravené vlastní kopie je příslušným vstupem:

```bash
bash admin-dashboard/deploy/redeploy.sh
```

Použijte jednu vybranou cestu. redeploy nejprve ověří tabulku verzí a existenci tří povinných tajných souborů. Sestaví obraz, zastaví a odstraní starý kontejner a spustí nový. Readiness opakuje nejvýše dvacetkrát, potom skončí chybou; starý kontejner již může být odstraněný. Automatický návrat starého obrazu implementovaný není. Při explicitně zapnutém alertingu chybějící ha-webhook-url zastaví přípravu; při zapnutí pouhým defaultem může jen varovat a pokračovat. Úspěšné připravení proto není potvrzení doručování.

Status soubory záloh se mountují jednotlivě a jen pokud existují. Nově vzniklý soubor na hostu nemusí být v již vytvořeném kontejneru vidět. Některé chybějící deníky selhání se skript pokusí založit se stavem nevíme. Prázdná nová potvrzenka není úspěšná záloha. Předání udržuje samostatný [postup záloh](../provoz/zalohy.md).

## Ověřit čtyři různé výsledky

1. **Proces a klient:** /ready musí odpovědět ready. Dokládá sestavený API klient, nikoli nové přihlášení ani úspěšný dotaz backendu. Stav armed může přetrvat i po ukončení úlohy; není to důkaz živého posledního cyklu.
2. **Proxy a přístup:** na vlastní skutečné HTTPS adrese z povolené sítě otevřete nový přihlašovací formulář, ověřte certifikát a přihlaste správného administrátora. Samostatně ověřte odmítnutí nepovolené sítě, Host/Origin a chování Secure cookies. Nepoužívejte vypnutí TLS kontroly jako potvrzení správného certifikátu.
3. **Čerstvá data:** na Systému porovnejte backend_version, verzi dohledu, schéma, čas obálek a skutečné zdroje. Projděte relevantní stránky včetně prázdného/chybového stavu. Odpověď HTTP 200 nebo přesměrování z loginu může doprovázet nedostupná data. „Neznámá verze“ v matici není sama zjištěná porucha widgetu.
4. **Doručení:** pokud je má provoz používat, proveďte řízené ověření kanálu a doložte skutečně přijatou zprávu nebo externí pozorování deadman. V tomto zdrojovém přezkumu žádná zpráva odeslána nebyla. Dohled běžící na stejném stroji jako backend nezajišťuje vlastní poplach po úplném výpadku tohoto stroje.

Po restartu dohledu zanikají jeho relace v paměti a prohlížeče se musí znovu přihlásit. Soubory service-key a admin-* nejsou záloha těchto relací. Při request_not_allowed řešte adresy/hlavičky, při csrf_invalid nový formulář a cookie, při 502 síť/DNS/upstream a stav kontejneru. Pouze prokazatelná příčina určuje opravu; opakování hesla nevyřeší síť.

U selhaného nasazení zaznamenejte dosažený krok, image tag/digest, commit a skutečný stav nového i původního kontejneru. Případné znovuspuštění ověřeného starého obrazu potřebuje stejnou zkontrolovanou konfiguraci a následnou přejímku; wrapper jej automaticky neprovádí. Backend může zůstat funkční při výpadku dohledu, ale správci chybí čerstvé pozorování touto cestou.

Zdrojové kotvy: admin-dashboard/Dockerfile, deploy-dashboard.ps1, deploy/redeploy.sh, app/config.py, verzové konstanty a nginx/nginx.conf. Podrobná [konfigurace](konfigurace-dohledu.md) a [readiness](../provoz/dohled-pristup-a-pripravenost.md) mají již přijaté samostatné kontroly; nejsou tímto textem přičtené jako nové aplikační případy.
