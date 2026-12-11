# Nasadit dohledové centrum z PowerShellu

[Provozní příručka](README.md) · [Backend](nasazeni-backendu.md) · [Přístup a připravenost](dohled-pristup-a-pripravenost.md) · [Reference obalu](../reference/provoz/nasazeni-dohledu.md) · [Doložené vydání](../zmeny/vydani.md)

Postup popisuje aktuální `admin-dashboard/deploy-dashboard.ps1`. Je ověřen proti zdroji a PowerShell AST; skutečné nasazení dohledu v dokumentační práci neproběhlo. Dohled má vlastní redeploy a samostatný kontejner, tento postup nepoužívá backendovou Compose službu pro vytvoření dohledu.

## Předpoklady a výchozí bod

Pracuje správce vlastní existující instance z kořene kopie projektu. Zdroj požaduje PowerShell alespoň 5.1, Git a SSH; nový parser běžel v PowerShellu 7, což není plná zkouška 5.1. Backend má být nasazený před dohledem. Verzi dohledu a očekávanou verzi backendu čte z versions.py, nadpis změny z changelogu. Očekávané číslo backendu se zde použije v pokynech pro člověka, jeho číselná shoda sama není prověřená branou live.

Cíl Server je parametr, cesta ke složce GlucoBite na serveru autora a kontejner `glucobite-admin-dashboard` jsou pevné ve zdroji. Potřebné nastavení a přístup musí již existovat na vlastní instanci. Skript je nevytváří z hodnot zadávaných dokumentátorovi; žádná skutečná tajná konfigurace se pro tento text nečetla.

Pro [první přípravu jiné instance](../instalace/prvni-dohled.md) je podstatné, že aplikace adresní proměnné prostředí podporuje, ale současný redeploy.sh je do docker run nepředává. Pouhé exportování DASHBOARD_BACKEND_ORIGIN, DASHBOARD_ALLOWED_HOSTS, DASHBOARD_ALLOWED_ORIGINS, DASHBOARD_PUBLIC_URL nebo DASHBOARD_SECRET_DIR na hostiteli proto tuto cestu automaticky nepřepne; vlastní spuštění musí sladit předané proměnné, cíle mountů a proxy.

Příklad s nefunkčním zástupným cílem, zde nevykonaný:

```powershell
.\admin-dashboard\deploy-dashboard.ps1 -Server 'spravce@server.example.invalid'
```

## Postup

1. Připravte a zkontrolujte vlastní změny, commit a push mimo tento obal. Obal Git push neprovádí. Stejné číslo zdroje/changelogu není dokladem běžícího dohledu.
2. Spusťte příkaz s vlastním cílem. Místní brána vyžaduje dostupné ssh, verzi/changelog a rozdělený pracovní strom. Evidence a dokumentace V1 pouze upozorní; ostatní kód bez Force zastaví. [Společný klasifikátor](../reference/provoz/deploy-ssh.md) má popsanou mez přejmenovaných cest.
3. Sledujte jediný SSH postup. Provede pull, porovná celé 40znakové hashe serverového a místního commitu a jedním pokusem změří backend live. Rozdíl commitů končí vzdáleným kódem 90; bez live 200 se standardně zastaví ještě před redeploy dohledu.
4. Vzdálený postup předá práci `admin-dashboard/deploy/redeploy.sh`, poté načte READY, síť a image. Od RUN9-UMASK nastaví obal před `git pull` `umask 022` a `redeploy.sh` před buildem zastaví (starý dohled běží dál), pokud soubory nebo složky v `admin-dashboard/app` nejsou čitelné pro ostatní; vypíše nejvýš 20 cest a příkazy opravy. Kontejneru majitelovy instalace navíc předává `DASHBOARD_NAS_COPY_CARD=true`. Případný nenulový výsledek se přeloží podle posledního kroku; už provedené změny automaticky nevrací.
5. Rozlište ready, alerting a síť. Pouhý status ready je podmínkou pokračování, nikoli potvrzením všech tří. Zkontrolujte také skutečné uložení dokladu.
6. Dokončete vypsané kontroly v prohlížeči: /system verze komponent, tok dat ze zdrojů a /patients. Zobrazení stránky není ověřením alarmu telefonu ani všech významů metrik; [příručka dohledu](../dohled/README.md) vysvětluje jejich rozsah.

## Ověření identity kódu

Ještě před SSH se načte celý místní hash commitu a musí odpovídat 40 hexadecimálním znakům. Pokud jej nelze získat v tomto tvaru, skript skončí i při `Force`. Po serverovém pull se bez `Force` porovnávají celé hashe; krátký hash zůstává pouze ve výpisu a evidenci. Různá délka zkráceného zápisu proto neblokuje shodný commit.

Nesoulad končí kódem 90 před redeploy dohledu. Serverový pull a příprava repozitáře už v té fázi mohly proběhnout. `Force` vzdálené porovnání přeskočí, protože předá prázdný očekávaný hash; další jeho účinky uvádí tabulka níže. Shodný commit sám neověřuje image ani běžící službu.

Změna porovnání byla 29. října 2026 zkontrolována staticky v aktuálním zdroji. Přítomný testový soubor se při tomto dokumentačním přezkumu nespouštěl.

## Přepínače

| Parametr | Konkrétní účinek |
|---|---|
| Server | Změní SSH cíl, nikoli pevnou cestu/název kontejneru. |
| Force | Obejde místní blokování kódu, očekávanou shodu commitu a podmínku backend live. Neprokazuje kompatibilitu nebo připravenost; ready status po redeploy se pořád vyžaduje. |
| AlertingOff | Před redeploy nastaví prefix ALERTING_ENABLED=false a poznamená vědomé vypnutí do evidence. |

Připojení používá společnou SSH vrstvu a ConnectTimeout 20; to je limit navázání spojení, nikoli pevný dvacetisekundový limit celého buildu. Klíče, hesla nebo hodnoty webhooku nejsou součástí příkladu. Chyba identity hostitele nebo oprávnění se nespravuje pouhým tvrzením, že deploy měl proběhnout.

## Jak poznat výsledek

| Zjištění | Chování obalu a význam |
|---|---|
| Chybí rozpoznaný status ready. | STOP. Nelze tvrdit připravenost. |
| Alerting armed. | Sestavený hlídač podle ready, ještě ne důkaz doručení ven. |
| Neočekávané off, misconfigured nebo nečitelný alerting. | Varování; obal může dál dokončit zeleným HOTOVO. |
| Text sítí obsahuje glucobite. | Kladná textová kontrola, nikoli důkaz přesné sítě nebo úspěšného přístupu přes proxy. |
| Síť nevyhoví textové kontrole. | Varování; loopback ready může přitom odpovědět a obal pokračuje. |
| Nepodaří se zapsat evidence. | Varování a řádek k ručnímu uchování, nikoli automatická chyba všech služeb. |

Tento obal nemá backendovou závěrečnou stupnici 0/1/2 z kombinace live/schéma/health/G7. Některá varování jsou tedy slučitelná s jeho normálním dokončením. Proto sledujte jednotlivé konkrétní výstupy a skutečné následné kontroly, ne jen poslední barvu.

Hlídač běžící na stejném stroji nemůže sám dokázat celou cestu upozornění při výpadku tohoto stroje. [Provoz hlídače](hlidac-dohledu.md) odděluje jednotlivé kanály a jejich důkazy. Žádná testovací zpráva, e-mail, webhook, změna nastavení, browser vlastního dohledu nebo server při tvorbě dokumentace použité nebyly.
