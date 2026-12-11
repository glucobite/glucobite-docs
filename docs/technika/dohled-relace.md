# Relace a přístupové údaje dohledu

[Technická příručka](README.md) · [Návod přihlášení](../dohled/ovladani.md) · [Konfigurace](../instalace/konfigurace-dohledu.md) · [Reference funkcí](../reference/dohled/relace-a-konfigurace.md)

Dohled má vlastní prohlížečovou relaci. Ta spojuje náhodný identifikátor v cookie s přístupovými údaji backendu uloženými v paměti webového procesu. Není totožná s přihlášením mobilu ani s backendovým refresh tokenem. Následující popis vychází z aktuálního zdrojového snímku; stav vydání uvádí [matice](../zmeny/vydani.md).

## Tři oddělené hodnoty

| Hodnota | Kde je a k čemu slouží |
|---|---|
| Identifikátor relace dohledu | Náhodný klíč v prohlížečové cookie; umožňuje dohledat serverový SessionRecord. Není to access JWT backendu. |
| BackendCredentials | Přístupový token a obnovovací cookie v procesu dohledu. API klient je používá při čtení, auditu a obnově. |
| CSRF token | Náhodná hodnota navázaná na formulář/relaci. Kontrola shody omezuje přijímání neodpovídajících formulářů, ale sama nenahrazuje kontrolu adresy a oprávnění. |

SessionRecord obsahuje ještě created_at, touched_at a validated_at. První čas určuje absolutní stáří relace, druhý poslední přístup přes úložiště a třetí čas založení nebo poslední výměny přístupového tokenu. Časy jsou v UTC. Nejsou zaměnitelné se stářím dat v kartách dohledu.

## Od přihlášení k ukončení

```mermaid
flowchart TD
    A[Přihlášení přes API klienta] --> B[Nový klíč, CSRF a SessionRecord]
    B --> C[Kontrolní dotaz administrátorského zdroje]
    C --> D[Při přijatém průchodu cookie prohlížeče]
    D --> E[Další chráněný požadavek]
    E --> F{Relace existuje a nevypršela?}
    F -->|ne| G[Návrat k přihlášení]
    F -->|ano| H[Zapsat touched_at]
    H --> I{Od validated_at alespoň 45 minut?}
    I -->|ano| J[Obnova přes backend]
    I -->|ne| K[Načtení zdrojů stránky]
    J -->|úspěch| K
    J -->|očekávaná chyba| L[Zrušení místní relace]
    K -->|unauthenticated / admin_required| L
    L --> G
```

Schéma zjednodušuje výchozí konfiguraci. Web nejprve kontroluje adresu a formulářový CSRF. Po přihlášení vytvoří relaci a zkusí overview; odmítne ji při kódu unauthenticated nebo admin_required. Jiná nedostupnost tohoto kontrolního zdroje není v této větvi samostatně považována za odmítnutí role. API klient vrací chyby jako obálky, takže samotná existence prohlížečové cookie neprokazuje dostupnost všech administrátorských zdrojů. Detaily přenosu uvádí [API klient](dohled-api-klient.md).

Úložiště je obyčejný slovník uvnitř jednoho procesu. Restart jej ztratí; více procesů bez sdíleného úložiště nemá automaticky stejné relace. Veřejný návod proto neslibuje zachování přihlášení při restartu nebo libovolné horizontální škálování.

## Expirace a aktivita

Výchozí nečinnost je 900 sekund, absolutní mez 28800 sekund. Kontrola get odmítne relaci, když nyní minus příslušný čas limit **přesáhne**. Přesně 900 sekund od dotyku nebo přesně 28800 sekund od vytvoření ještě projde; o mikrosekundu nad absolutním limitem již ne. Každé úspěšné get posune touched_at, včetně pokusu o odhlášení před jeho další validací. Automatické načítání stránky tedy může prodlužovat aktivitu, nikoli absolutní dobu.

Úložiště nemá samostatný časovač či pravidelný průchod všemi záznamy. Expiraci zjišťuje až při get daného klíče. Dlouho nepoužitá položka může do té doby zůstat v paměti. Kontrola vypršení odstraní položku ze slovníku, ale nevyprázdní údaje v objektu, který si již drží jiný volající. Tato hranice je důležitá při hodnocení souběžných požadavků.

Čas pochází ze systémových UTC hodin, nikoli monotónního měřidla. Při posunu hodin může být rozdíl časů jiný, než odpovídá skutečně uplynulé době. Samostatná korekce hodin v tomto úložišti není.

## Obnova a souběh

Web při chráněném přístupu obnovuje přístupový token od stáří 2700 sekund včetně. API klient použije refresh cookie a vrátí nový access token. Úložiště vymění BackendCredentials, zachová refresh cookie a posune validated_at. Nezmění created_at ani touched_at; obnova sama tedy neodstraňuje osmihodinovou mez.

rotate_access_token neověřuje expiraci relace a samo nevolá backend. V běžné webové cestě mu předchází get. Pokud se použije přímo na již staré položce, může token vyměnit, ale následné get relaci podle původních časů odmítne. Zánik položky nebo prázdný nový token se vrátí jako None.

Lock chrání jednotlivé operace úložiště. Neobaluje síťový refresh ani celý požadavek stránky. Obnova je před paralelním načítáním zdrojů jedné stránky, avšak dvě současné návštěvy mohou obě dospět k rozhodnutí obnovit. Z tohoto modulu nelze vyvozovat jedinou obnovu pro všechny souběžné požadavky. Zátěžový ani víceprocesový test nebyl proveden.

Pole admin_revalidate_seconds je v konfiguraci deklarované, ale aktuální web je nepoužívá. Není tedy podkladem tvrzení, že dohled každých pět minut nezávisle znovu kontroluje roli. Oprávnění ověřují skutečné backendové požadavky a jejich výsledek následně zpracovává web.

## Co znamená odhlášení

Tlačítko Odhlásit vede na formulářovou cestu dohledu. Ta po kontrole a pokusu o audit volá destroy, odstraní cookie a vrátí přihlášení. destroy odstraní místní záznam a vyprázdní jeho BackendCredentials i v dosud sdíleném objektu. Nevolá backendový endpoint pro odvolání refresh tokenu. Zrušení prohlížečové relace tedy není totéž co [serverové odvolání tokenu](../api/odhlaseni.md).

Jestliže relace při logout již není nalezena, web pouze přesměruje na přihlášení; tato větev výslovně nemaže cookie. Samotný klíč bez serverového záznamu přístup neobnoví. Opakovaný destroy je neškodný. Zavření záložky nevolá destroy a stažené soubory se odhlášením neodstraní.

## Co bylo ověřeno

64 izolovaných kontrol společně pro security.py a config.py spustilo původní moduly s řízenými hodinami, prostředím a výhradně syntetickým adresářem tajných souborů. Ověřeny byly hrany expirace, změny tří časů, výměna a vyprázdnění credentials, rozdíl expirace/destroy, porovnání CSRF, převody konfigurace a chybové větve čtení souboru. Původní zámek i datové třídy byly skutečné.

Navazující průchod main v této kapitole byl porovnán staticky s kódem; toto porovnání samo neprokazuje celý HTTP životní cyklus, prohlížečové chování cookie, živou autorizaci, více procesů či serverovou revokaci. Žádné skutečné přihlášení nebo tajné údaje nebyly použity. Podrobná reference propojuje každou vlastní funkci s jejím významem.

Navazující [ověření hlavního webu](dohled-web.md) doplňuje původní modulové kontroly o172 izolovaných scénářů skutečných HTTP obsluh. Zahrnuje všech devět stránek, obnovu tokenu a odhlášení; backend i render stránek byly explicitní syntetické závislosti, nikoli skutečný provoz.
