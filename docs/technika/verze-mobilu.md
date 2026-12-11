# Verze telefonu, nabídka aktualizace a blokující brána

[Technická příručka](README.md) · [Návod](../uzivatel/aktualizace.md) · [Úplná reference brány](../reference/mobile/verze-a-aktualizace.md) · [Síťová vrstva](sitova-vrstva.md)

Aplikace vede tři samostatné výstupy kontroly verze. Novější dostupná verze může být jen informací; minimální podporovaná verze a HTTP 426 mohou aktivovat odlišnou blokující obrazovku. Neblokující nabídka neodstraňuje blokující větev z dnešního kódu.

## Zapojení

Po úspěšném configureDependencies načítá main.dart přes PackageInfo verzi a build nainstalovaného balíčku. Po runApp bez čekání spustí checkAtStartup. Při známé verzi následuje veřejný GET `/api/v1/version-info` samostatným klientem s 6s connect/receive timeouty. Chybu zachytí. V této službě není periodický timer ani instalace APK.

AuthInterceptor přidává známou currentVersion do X-App-Version. Odpověď 426 předá markRequiredFrom426 ještě před logikou 401 a generace účtu. Výstup je celoprocesový a není vázán na konkrétního uživatele.

| Výstup | Podmínka | Spotřebitel |
|---|---|---|
| newerAvailable | Známá neprázdná místní verze je nižší než neprázdné latest_version | NewerVersionTile v Nastavení |
| updateOffer | Stejná podmínka; přidává filtrovaný update_url nebo null | NewerVersionNotice a tlačítko řádku |
| updateRequired | Verze pod neprázdným min_supported_version, nebo 426 | GlucoBiteApp nahradí router ForceUpdatePage |

Neblokující větev se vyhodnotí před časným návratem pro prázdné minimum. Nabídka nejnovější verze proto funguje i při prázdném minimu.

## Přesné porovnání

Parser vezme část před + a -, rozdělí tečkami a z prvních tří složek odstraní vše kromě číslic. Chybějící/neparsovatelná část je nula, další části ignoruje. Porovná trojici lexikograficky; nejde o striktní SemVer validátor.

| Vstup nebo dvojice | Výsledek |
|---|---|
| 1.2.3+5 a 1.2.3 | Stejné jádro |
| 1.2.3-dev a 1.2.3 | Stejné jádro |
| 1.2 | Trojice 1,2,0 |
| v1.x2.003.extra+8 | Trojice 1,2,3 |
| nonsense proti 1.0.0 | 0,0,0 je nižší; true |
| Neznámá verze při běžném startu | Po neúspěšném načtení se dotaz nespustí |
| Přímé applyVersionInfo s prázdnou místní verzí a minimem 1 | Minimální větev může nastavit blokaci |

Komentář „chyba parsování neblokuje“ nevystihuje nečíselný text: parser jej obvykle změní na nuly bez výjimky. Provozní konfigurace musí používat zamýšlené číselné verze; libovolný chybný text nelze vydávat za bezpečně ignorovaný.

## Paměťový stav a chyby

checkAtStartup zachytí chybu transportu i vyhodnocení. Nevytvoří blokaci jen kvůli timeoutu, ale **nevyčistí dříve nastavený stav**. Ani úspěšná odpověď s prázdným nebo splněným minimem nevymaže updateRequired. V modulu není reset povinné výzvy; nový proces začíná třemi null notifiery.

Chybný typ latest_version vymaže updateOffer, ale může ponechat staré newerAvailable; řádek Nastavení pak může dál ukazovat dřívější číslo bez odkazu. Chyba přetypování polí minimální větve se při přímém volání šíří, při startu je zachycena. U markRequiredFrom426 chybu nenulových neřetězcových polí interceptor samostatně nezachycuje.

## Odkazy a zobrazení

U neblokující nabídky projde jen neprázdný text s URI scheme HTTP/HTTPS a hostitelem. Není zde seznam důvěryhodných hostitelů, test dostupnosti, podpisu ani integrity balíčku. Chybějící či nepřijatelný odkaz vytvoří nabídku bez tlačítka.

Blokující AppUpdateInfo stejný filtr nepoužívá. ForceUpdatePage ukáže tlačítko při neprázdném odkazu po trim; zkusí Uri.tryParse a launchUrl v externí aplikaci. Scheme na HTTP/HTTPS neomezuje. Zachycená chyba ani false z launcheru nemají uživatelské potvrzení neúspěchu.

GlucoBiteApp při updateRequired vykreslí místo routeru MaterialApp s ForceUpdatePage. PopScope(canPop:false) nepovolí běžné zavření Zpět. Samotný kód této větve nezastavuje službu na pozadí; dostupnost alarmů na zařízení se však nesmí odvozovat jen z nepřítomnosti takového volání.

Neblokující proužek nechává obsah aplikace vykreslený, má zavření a případně Stáhnout. Ukládá poslední odmítnutou verzi a čas do prefs. Stejná verze se při dalším vyhodnocení smí připomenout po 24 h, jiná ihned. Budoucí čas zavření připomenutí odkládá. Timer pro automatické znovuzobrazení přesně za 24 h zde není.

Stáhnout nejdříve proužek schová a pokusí se uložit odklad, potom otevírá odkaz. Selhání otevření proužek nevrací; řádek Nastavení zůstává nezávislý. Chyba čtení prefs proužek skryje. Chyba uložení znamená, že zachování zavření po dalším spuštění není zaručené.

<a id="nova-verze-serveru"></a>
## Nová verze serveru (P3)

Repozitář `c23642ff8`, přeskočené APK 1.45.0+59 a vydaná APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) mají čtvrtý výstup, `serverRelease`. Předchozí APK 1.44.0+58 ho nemá. Proužek potřebuje backend s endpointem `GET /api/v1/app/server-update`, tedy backend 1.55.0 nebo novější (nasazený je od 18. 11. 2026 1.56.0); starší server odpoví 404 a telefon mlčí.

1. Ve smyčce po startu, která čeká nejvýš 15 × 1 s na přihlášení, volá `main.dart` `checkServerRelease` s přihlášeným klientem. Telefon se ptá jen vlastního serveru, na GitHub nechodí. Přihlášení později v témž běhu dotaz nespustí (FIND-D3-988).
2. Server odpoví stejně každému přihlášenému uživateli domácnosti, nejen správci. Kontrolu na GitHubu spouští líně, nejvýš jednou za 24 h; první odpověď po startu serveru proto bývá `unknown` a proužek se může ukázat až při dalším startu aplikace.
3. `applyServerUpdate` vytvoří nabídku jen při `newer_available == true` a neprázdném tagu do 40 znaků. Odkaz na poznámky přijme jen s předponou `https://github.com/`.
4. `NewerVersionNotice` přidá pod obsah druhý řádek „Vyšla nová verze serveru GlucoBite X. Aktualizaci dělá správce serveru.“, případně s tlačítkem **Co je nového**. Nic neblokuje, není to dialog ani notifikace a alarmy nemění.
5. Zavření uloží tag do `SharedPreferences` (klíč `server_release_notice_dismissed`) natrvalo pro daný tag, bez 24h odkladu řádku APK. Klíč je společný pro zařízení, ne pro účet. Další tag se ukáže znovu.

V backendu 1.55.0 až 1.55.3 (1.55.3 z revize `035b7b1a9` byl nasazený od 17. do 18. 11. 2026) je `RELEASE_TAG` prázdný; prázdný zůstává i v backendu 1.56.0, nasazeném 18. 11. 2026 z revize `1dae80729`. Zveřejněný tag ve tvaru vlaku se proto nedá porovnat se semverem backendu a proužek se neukáže; stejně tak při nedostupném nebo neexistujícím veřejném repozitáři. Po commitu `cc3e111d3` (20. 11. 2026) kontrola rozumí i tagu vydání sestavy `sestava-X.Y.Z`; porovná ho jen s vlastním `RELEASE_TAG` téhož tvaru, proti semveru backendu dá také „nelze porovnat“. Prázdný `RELEASE_TAG` měl i backend 1.56.10 (nasazen 7. 12. 2026); nasazený backend 1.56.11 ze Sestavy 1.0.0 (zavedený revizí `66bfa8860`, nasazený 8. 12. 2026 z revize `209cd19a9`) má `RELEASE_TAG = "sestava-1.0.0"`, takže s tagem posledního vydání ve tvaru `sestava-X.Y.Z` se porovnat dá. Kontrolu vypíná `UPDATE_CHECK_ENABLED=false` ([konfigurace](../instalace/konfigurace-backendu.md#cfg-be-update-check-enabled)). [Reference služby](../reference/backend/obnova-hesla-a-verze-serveru.md#kontrola-nove-verze-serveru).

## Ověření

Brána byla vykonána v původním Dartu v rámci 87 kontrol síťové vrstvy: parser, URL, přechody notifierů, chyby a parametry dotazu. GlucoBiteApp, ForceUpdatePage a oba prvky nabídky byly pro výklad přečteny; při tvorbě dokumentace nebyly vykresleny na Androidu. Jejich [úplná symbolová reference](../reference/mobile/aktualizace-obrazovky.md) a [59 izolovaných kontrol vybraných UI metod](prihlaseni-a-aktualizace-ui.md) doplňují samostatné navazující ověření. Skutečný render tím potvrzen není.

Číslo serverem nabízené verze není důkaz sestavení ani instalace APK. Poslední doložené kroky jsou v [evidenci vydání](../zmeny/vydani.md).
