# Přístup a připravenost dohledu

[Provoz](README.md) · [Ovládání](../dohled/ovladani.md) · [Konfigurace](../instalace/konfigurace-dohledu.md) · [Technický průchod](../technika/dohled-web.md)

Vlastník: provoz dohledu. Platnost podle [matice vydání](../zmeny/vydani.md). Tato příručka pomáhá rozlišit odpovídající web, dostupná data a fungující upozornění. Jediný zelený technický stav tyto tři věci současně nepotvrzuje.

## Co kontrolní adresy skutečně říkají

| Kontrola | Výsledek | Co tím je doloženo |
|---|---|---|
| /health, klient existuje | HTTP 200, status ok | Proces odpověděl a má vytvořený objekt klienta. Backend se při této kontrole nekontaktuje. |
| /health, klient chybí | HTTP 200, status degraded | Web běží, ale nemá klienta. Samotný HTTP 200 není potvrzení připravenosti. |
| /ready, klient chybí | HTTP 503, status not_ready | Sestavení potřebného klienta se nezdařilo nebo chybí podklad. |
| /ready, klient existuje | HTTP 200, status ready | Klient je sestaven. Není to živá sonda backendu, přihlášení či databáze. |
| alerting off | Informační stav | Hlídač je vypnutý konfigurací a není zaznamenán jako spuštěná úloha. |
| alerting misconfigured | Informační stav | Hlídač má být zapnutý, ale není zaznamenán start jeho úlohy. /ready přesto může vracet 200. |
| alerting armed | Informační stav | Při startu vznikla úloha. Implementace nesleduje její dokončení; není tím potvrzen poslední úspěšný cyklus ani doručení. |

Obě kontrolní adresy jsou v aplikaci dostupné bez administrátorské relace. Celkovou dostupnost může dále omezit proxy. Chybějící klient obvykle souvisí s očekávaně nedostupným service-key; jiné chyby při konstrukci mohou zabránit startu celého webu a žádnou z těchto odpovědí nevytvořit.

## Postup při potížích s přihlášením

1. Otevřete čerstvý přihlašovací formulář na správné HTTPS adrese vlastní instance. Formulář a jeho cookie musí patřit ke stejné návštěvě; více otevřených formulářů může mít již odlišný CSRF token.
2. Při request_not_allowed ověřte zamýšlenou veřejnou adresu, Host/Origin a povolené hodnoty konfigurace. Opakované zadávání hesla tuto chybu neřeší.
3. Při csrf_invalid načtěte formulář znovu a ověřte, že prohlížeč pro danou instanci přijímá cookies. Aplikace používá Secure cookies; přístup přes nezabezpečenou adresu proto není rovnocenný.
4. Při obecném neúspěchu přihlášení rozlišujte dostupnost klienta, backendu a správnost administrátorského účtu. Web záměrně nezobrazuje všechny interní detaily chyby. HTTP 200 může obsahovat chybu formuláře.
5. Zpráva o vypršení může následovat po neúspěšné obnově tokenu i po explicitním odmítnutí oprávnění ze zdroje stránky. Přihlaste se znovu; opakující se stav vyžaduje prověření serverového přístupu a role.

Přihlášení může přesměrovat na přehled i tehdy, když sonda /overview skončila neautentizační chybou, například timeoutem. Dostupnost dat proto potvrďte podle skutečné stránky a jejích obálek. Nedostupný zdroj není číselná nula ani potvrzení zdraví systému.

## Jak ověřit stav upozornění

Na Systému rozlište nastavení kanálů a výsledek provozního ověření. Příznaky sekundárního kanálu a deadman pingu znamenají, že je vytvořený hlídač má nastavené. Neprokazují funkční externí URL, dostupný přijímač ani přijatou zprávu. False samo neurčuje, zda soubor nevznikl na hostu nebo se nedostal do kontejneru.

Stav armed není dostatečným důkazem živé smyčky: v izolovaném scénáři zůstal armed i po dokončení úlohy. Je proto třeba použít doložené výsledky cyklů a kontrolu skutečného doručení podle provozního postupu daného kanálu. Dokumentační běh žádnou skutečnou zprávu neodeslal ani nevydává dřívější důkaz doručení za nový.

Systém dále ukazuje potvrzenky záloh, certifikátu a úklidu. Tyto soubory se čtou samostatně od backendového API. Noční testová brána je samostatná karta; její zobrazení samo neznamená zahrnutí do poplachů hlídače. Čas zobrazení stránky není čas poslední úspěšné zálohy nebo testu.

## Odhlášení a řešení neúplného výsledku

Při běžném odhlášení se smaže místní relace dohledu i její cookie. Jde o ukončení přístupu tímto prohlížečem k tomuto procesu dohledu; backendový obnovovací token se tímto endpointem neodvolává. Po restartu dohledu zaniknou všechny relace uložené v jeho paměti.

Pokud POST odhlášení skončí nečekanou serverovou chybou, nelze z pouhého kliknutí usoudit, že destroy proběhlo. Kód provádí audit před odstraněním záznamu a neočekávaná výjimka jej může přerušit. Běžné nepotvrzení auditu vracející False odhlášení neblokuje. Tento rozdíl byl ověřen synteticky; není to zjištění konkrétního provozního incidentu.

## Ověření této kapitoly

Vazby na main byly prověřeny staticky a172 izolovanými kontrolami původních HTTP obsluh. Nebyl kontaktován skutečný backend, účet, webhook ani soukromá datová cesta. Kontrola konfigurace nasazené instance, proxy, certifikátu a příjmu zpráv zůstává samostatným provozním důkazem.

[Konkrétní nasazovací obal](nasazeni-dohledu.md) rozlišuje zastavující ready status a varování o alertingu/síti. Jeho HOTOVO samo neprokazuje doručení upozornění nebo průchod přes proxy.
