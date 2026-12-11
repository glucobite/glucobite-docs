# Provoz a diagnostika hlídače dohledu

[Provoz](README.md) · [Připravenost webu](dohled-pristup-a-pripravenost.md) · [Katalog upozornění](../dohled/upozorneni.md) · [Konfigurace](../instalace/konfigurace-dohledu.md) · [Technický popis](../technika/dohled-hlidac.md)

Vlastník: správce instalace. Platnost podle [vydání](../zmeny/vydani.md). Cílem je doložit, že dohled čte zamýšlené podklady a jeho oznámení dorazí správci. Odpovídající web, nastavená adresa a přijatá zpráva jsou tři samostatné výsledky.

## Co musí být připravené

Hlídač vyžaduje sestaveného API klienta se servisním klíčem, vlastní backendový účet s potřebným administrátorským přístupem, zapnuté alerting a hlavní webhook. Sekundární webhook a deadman ping jsou volitelné. Jejich skutečné hodnoty spravujte podle vlastní instalace; dokumentace uvádí [povolené názvy tajných podkladů](../instalace/konfigurace-dohledu.md), nikoli obsah.

Továrna webu při chybějícím povinném podkladu nebo zachycené ValueError hlídače nevytvoří. Nečekané typy výjimek mohou zabránit sestavení aplikace: například nekonečný interval připomínky se sice může načíst z konfigurace, ale konstrukce timedelta vyvolá OverflowError. Zadávejte konečný smysluplný interval a po změně posuďte skutečný start.

Provozní stav se drží v paměti. Restart dohledu ztratí poslední stavy, časy zpráv, seznam očekávaných zdrojů i frontu chyb. Zároveň zaniknou prohlížečové relace stejného procesu. Restart tedy může vyvolat nové první zprávy a není neutrálním potvrzením, že se problém vyřešil.

## Ověření po zprovoznění

1. Na Systému zkontrolujte stav hlídače a přítomnost zamýšlených volitelných kanálů. armed potvrzuje založení úlohy, nikoli průběžně úspěšné cykly nebo doručení.
2. Ověřte, že se načítají skutečně potřebné stránky a že stáří jejich zdrojů odpovídá očekávání. /ready neprovádí živou kontrolu backendu a samo tuto podmínku nenahradí.
3. Porovnejte aktuální provozní log s časem kontroly. Hledejte opakované chyby čtení, cyklu, webhooku či deadman pingu; samotná absence chyb není nezávislý doklad přijetí.
4. Zkoušku doručení proveďte v dohodnutém testovacím prostředí se syntetickým podkladem a zamýšleným příjemcem. Zaznamenejte komponentu, vznik, doručení a zotavení. Aktuální web neposkytuje obecné tlačítko pro simulaci všech těchto stavů.
5. U každého kanálu odděleně zaznamenejte, co skutečně přijal. Úspěch jednoho kanálu stačí hlídači pro posun stavu; neověřuje tím ostatní kanály.
6. U externího deadman dohledu doložte očekávanou periodu a jeho vlastní reakci na nepřítomnost pingů. Toto nastavení nevzniká samotným vyplněním URL v GlucoBite.

V dokumentačním běhu proběhla pouze izolovaná syntetická zkouška, žádný skutečný příjemce nebyl kontaktován. Stav po nasazení musí vycházet z vlastního datovaného výsledku konkrétní instance.

## Diagnostika podle pozorování

| Pozorování | Co ověřit a jak jej číst |
|---|---|
| off | Nastavení alertingu a to, zda byl hlídač vůbec vytvořen. |
| misconfigured | Povinné podklady, sestavení klienta a platný tvar URL. Stav neuvádí konkrétní tajnou hodnotu. |
| armed, ale nepřicházejí zprávy | Poslední dokončený cyklus, aktuální podklady, prahy a kanály. Armed neměří pokračující běh úlohy. |
| alert_watcher.read_failed | Očekávaná chyba při čtení či vyhodnocení hlavních zdrojů. Lokální potvrzenky mohou být dál vyhodnoceny. |
| alert_watcher.cycle_failed | Neočekávaná chyba přerušeného cyklu. Smyčka se pokusí pokračovat, ale aktuální pozorování nemuselo doběhnout. |
| alert_watcher.webhook_failed | Selhal daný pokus. Druhý kanál se může přesto zkusit; při neúspěchu obou se stav zkouší znovu. |
| alert_watcher.deadman_ping_failed | Pokus o ping selhal; není tím automaticky zrušen ostatní běh. |
| Opakované watcher_auth | Oprávnění vlastního účtu hlídače a servisní přístup. Nejde o prohlížečovou relaci přihlášeného správce. |
| Po restartu znovu stejný problém | Paměť stavů začala znovu; první kritické pozorování může znovu poslat zprávu. |
| Souhrn chyb se opozdil | Úvodní baseline, práh nárůstu, šestihodinová brzda klíče, třicetiminutová společná brzda a dostupnost kanálů. |
| U souhlasů nebo APK nepřichází připomínka | Tyto dvě rodiny jsou z připomínek výslovně vyňaté. První oznámení a zotavení zůstávají. |

Logy záměrně nezapisují podrobnosti cizí výjimky, které mohou obsahovat URL nebo credentials. Při vlastním předávání diagnostiky používejte omezený výřez a syntetické hodnoty; skutečné tajné údaje nejsou potřeba k vysvětlení významu stavu.

## Rozlišování výpadku a zotavení

Chybějící pozorování se obvykle nevyhodnocuje jako zdraví. Pacient, který z použitelného řezu zmizí, proto nemusí mít nový stav a jeho předchozí problém zůstane v paměti. Naopak explicitní odpojení ingest zdroje může ukončit sledování; zpráva má říkat, že zdroj už nikdo nepoužívá a data nepřitekla.

U ztráty přihlášení existuje rozdíl mezi vyhozenou výjimkou a vrácenou timeout obálkou. Druhá varianta může resetovat watcher_auth a současně aktivovat backend problém. Obě zprávy je třeba číst společně. U migrací a úložiště může recovery nést stále původní chybovou větu kvůli omezenému převodu textu; ověřte aktuální podklad na Systému.

Zotavení zálohy podle čerstvé potvrzenky není zkouška obnovy. Certifikátový odznak není kontrola každého fyzického zařízení. Hodnocení toku CGM není doklad, že záložní senzor patří témuž pacientovi. Tyto rozdíly vysvětlují příslušné [systémové panely](../dohled/system.md).

## Co uchovat jako provozní důkaz

Ke kontrole poznamenejte verzi dohledu a backendu, datum, prostředí, konkrétní syntetickou komponentu, očekávaný přechod, výsledek každého kanálu a zotavení. Oddělte HTTP přijetí od skutečného zobrazení zprávy. U pingu uchovejte i výsledek externí služby při jeho chybění; samotný zápis „URL nastavena“ není doklad této reakce.

Tato dokumentace má 178 izolovaných kontrol původního hlídače včetně retry a uchování neodeslaných chyb. Nevydává tento výsledek za produkční test. Zdrojové vady jsou evidované a aplikace zůstala beze změny.
