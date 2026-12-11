# Jak funguje provozní hlídač dohledu

[Technika](README.md) · [Katalog upozornění](../dohled/upozorneni.md) · [Provozní návod](../provoz/hlidac-dohledu.md) · [Reference 48 symbolů](../reference/dohled/hlidac.md)

Vlastník: vývoj a provoz dohledu. Platnost podle [evidence vydání](../zmeny/vydani.md). HAAlertWatcher je součást samostatného dohledu. Čte provozní podklady a oznamuje jejich změny správci. Není to zvukový alarm pacienta, serverový návrh dávky ani náhrada aplikace senzoru. Jedna instance drží stav v paměti a její restart začíná nové pozorování.

## Vznik a pořadí jednoho cyklu

Hlídač vytvoří hlavní web podle [konfigurace](../instalace/konfigurace-dohledu.md) a spustí jej v lifespan. Konstruktor ověřuje jen základní tvar HTTP(S) adres kanálů. Nezkouší dostupnost příjemce. Standardní interval je 300s a připomínka 3h. Smyčka čeká interval až po skončení práce, takže skutečná perioda je délka cyklu plus čekání.

1. Při chybějících credentials se vlastní účet hlídače přihlásí k backendu. Poté následuje devět sekvenčních čtení: přehled,systém,modely,čerstvost ingestů,stav Modelu A,stín Modelu A za 7d,chyby za 7d,specializovaný pacientský přehled a účty/souhlasy. Celý tento blok běží mimo hlavní asynchronní smyčku přes to_thread.
2. evaluate_sources nejprve vloží pacientské stavy a potom infrastrukturní komponenty. Hlídač doplní paměť párování stínu, nové dynamické texty pacientů, očekávané zdroje, souhlasy a APK.
3. Vyhodnotí odmítnutí přístupu a případnou podmínku deadman pingu. Se získanými zdroji připraví také změny chyb, ale jejich společnou zprávu zatím neodesílá.
4. I při očekávaném selhání backendového čtení načte lokální potvrzenky záloh,certifikátu a úklidu. Nezávislost podkladu umožňuje oznámit problém zálohy i při nedostupném backendu.
5. Postupně řeší pozorované komponenty, změny a připomínky. Nakonec odešle nejvýše jednu společnou zprávu o čekajících druzích chyb.

Vložení do mapy určuje pořadí odesílání: pacientské komponenty předcházejí základní infrastruktuře a lokální potvrzenky přicházejí později. Nejde o paralelní prioritní frontu: pomalé předchozí čtení nebo odesílání může další kroky zdržet.

## Stav, přechod a připomínka

Každá komponenta má poslední bool v _critical. Chybějící klíč v novém observed neznamená False: starý stav se ponechá a žádné zotavení se neodvozuje. Tak se například při zmizení pacienta z použitelného řezu neposílá zpráva, že jeho sledování zase funguje.

| Předchozí a nový stav | Chování |
|---|---|
| Dosud neznámý → zdravý | Zapamatuje stav bez zprávy. |
| Dosud neznámý nebo zdravý → problém | Pokus o critical zprávu. |
| Problém → zdravý | Pokus o recovery zprávu. |
| Problém → stejný problém | Připomínka až po nastaveném intervalu a jen u povolených komponent. |
| Chybějící pozorování | Ponechá minulý stav; samo nic neposílá. |

Při neúspěchu všech kanálů vrátí předchozí stav přechodu nebo jej odstraní, pokud ještě neexistoval. Čas připomínky také posune až po úspěchu. Následující cyklus tak může zkusit znovu první zprávu, připomínku i zotavení. Restart však tuto paměť ztratí, takže může vzniknout nové první oznámení dříve známého problému.

consent_collection a klíče apk_outdated: nemají pravidelné připomínky. Jejich první oznámení a zotavení zůstávají aktivní. Připomínka s textem „déle než 3h“ používá nastavený interval, nikoli přesně vypočtené trvání celého incidentu.

## Co znamená doručeno

_deliver zkusí hlavní a případně sekundární kanál postupně. Selhání jednoho zachytí a pokusí se o druhý. Úspěch alespoň jednoho znamená True; úspěch všech kanálů není vyžadován. Pokud payload chybí, vrací True bez odeslání. Zápis stavu proto není univerzální externí doručenka.

Výchozí sender odešle JSON metodouPOST a přijme status 200–299. Tělo odpovědi nečte. To potvrzuje pouze HTTP přijetí v daném transportu, nikoli zobrazené upozornění, zvuk telefonu nebo přečtení člověkem. Vlastní sender musí dodržet očekávaný význam úspěšného návratu. Sekundární kanál je oddělený pokus, ale není spuštěný paralelně a jeho skutečná nezávislost závisí na provozní infrastruktuře.

Payload obsahuje severity,component,message,url a at. Čas at je Europe/Prague na celé sekundy; url vznikne spojením zadané adresy dohledu a cesty definice. Kontrola jednoduchého regexu URL nenahrazuje správu cíle, TLS ani funkčního příjemce.

## Přihlášení hlídače a deadman

Hlídač drží vlastní credentials odděleně od relace prohlížeče správce. Proaktivní obnova tokenu zde není; autentizační chyba některé obálky vymaže credentials a další cyklus se přihlásí znovu. Dva cykly explicitního unauthenticated/admin_required aktivují watcher_auth.

Je nutné rozlišit dvě podoby nedostupnosti. Vyhozená očekávaná výjimka bez explicitní auth chyby ponechá třetí stav nevíme a dřívější auth čítač. Vrácená obálka timeout však dává _auth_odmitnuto=False; počítadlo se vynuluje a watcher_auth může zotavit, současně vznikne problém backendu. Text „hlídač zase vidí data“ je proto v této větvi silnější než samotné pozorování. Izolovaný příklad tento rozdíl potvrdil.

Deadman je samostatný GET na externí službu a vzniká před odesíláním stavových zpráv. Podmínka vyžaduje dostupnou sadu zdrojů, neaktivní backend problém, žádnou explicitní auth chybu a dict obálky overview/patients bez pravdivého error_code. Helper nezkoumá jejich data nebo čerstvost: prázdné dicty v syntetickém vstupu podmínku splnily. Přesné limity klientského kontraktu se proto nesmějí zaměnit za úplnou kontrolu obsahu všech zdrojů.

Chyba pingu se loguje a neblokuje další cyklus. Externí služba musí mít vlastní konfiguraci očekávané periody a příjemce. Samotná přítomnost URL ani stav armed v hlavním webu tuto funkčnost nepotvrzují; [připravenost webu](../provoz/dohled-pristup-a-pripravenost.md) je jiné měření.

## Očekávané zdroje a párování stínu

Zdroj s číselným age_seconds nejvýše 30 dnů se přidá do paměťové množiny očekávaných zdrojů. Nestačí, aby později zestárl mimo okno: očekávání zůstane až do restartu nebo explicitního not_configured. To brání tomu, aby dlouhý výpadek sám zrušil sledování. Záporné stáří není odmítnuto. Při ukončení problému odpojením zdroje má zpráva explicitní text, že data nepřitekla.

Následují [společná pravidla](dohled-pravidla.md): CGM rodiny jako skupina, zvláštní výjimka Health Connect a poplachové stavy stale/unknown. U Garminu zpráva může vyjmenovat konkrétní stale metriky. Očekávanost může ovlivnit rozdíl mezi souhrnnou větou na obrazovce a aktivním upozorněním.

Párování stínu má dvě souběžné větve. Základní evaluator označí problém při existujících pokusech a nejvýše nule párů. Druhá větev čeká nejméně 30 způsobilých pokusů a sleduje poměr paired/eligible. Pod 0,35 zvýší čítač, od druhého nízkého pozorování aktivuje problém; od 0,55 včetně jej zruší. Mezilehlé pásmo zachovává stav i čítač. Při poklesu počtu způsobilých pod 30 se čítač a tento dílčí problém vynulují. Výsledek se ORuje se základní větví. Není to hodnocení přesnosti nebo klinické připravenosti modelu.

## Souhlasy, APK a lokální potvrzenky

Souhlasová komponenta reaguje na provozní indikátor počtu účtů sbírajících bez doloženého souhlasu. Nulový počet ukončí problém jen při výslovném nulovém počtu nevime. Neznámý či zastaralý podklad nic nerozhodne. Hlídač sám sběr nezastavuje a jeho text není nové právní posouzení konkrétního člověka.

Aktualizace APK používá [verzová pravidla](dohled-verze.md) a nejnovější číslo z backendu. Neznámý verdikt nevytvoří poplach ani zotavení. Známé vady mají jiný text než běžné omezení; údaj o nastavené adrese distribuce není kontrola instalace.

Potvrzenky zpracovává _apply_backup_files synchronně. Běžně přijímáok/error, navíc unknown s reason=stale pouze pro NAS kopii. Jedno novější selhání po posledním úspěchu se může odložit, dokud nejsou dvě po sobě nebo poslední úspěch alespoň 52h starý. Pokud je hlavní backup již v mapě z backendu, lokální status jej kvůli setdefault nepřepíše; ostatní lokální komponenty přednost mají. Chybějící potvrzenka sama není důkazem, že práce určitě neproběhla.

## Nové a prudce rostoucí chyby

První použitelné čtení nastaví baseline. Nový klíč se považuje za kandidáta od jedné události. Existující potřebuje nárůst alespoň 25 a při předchozím kladném počtu současně alespoň trojnásobek. Každý klíč má šestihodinovou brzdu od posledního úspěšného oznámení, společné zprávy nejméně 30min odstup. Mezitím se kandidáti uchovají a doplní novějším časem výskytu.

Serverové klíče mají přednost před stejným vyčištěným klíčem globálního řezu, aby se jedna chyba nepočítala dvakrát. Klíč je omezen na vybrané ASCII znaky a48 znaků; to není obecná anonymizace ani záruka jedinečnosti. Číselné počty se převádějí int, včetně bool a desetinných čísel. Tato vrstva nenahrazuje plnou validaci odpovědi.

Zpráva uvádí nejvýše tři klíče a počet dalších, u každého důvod a stáří. Neznámý čas není označen „teď“; příliš vzdálená budoucnost také zůstává neznámá. Fronta se smaže a časy se zapíší až po úspěchu _deliver. Nedoručené položky zůstávají do dalšího cyklu, ale nejsou uložené na disk.

## Chyby, texty zotavení a důkaz

Zotavení s explicitní definicí použije tento text. Ostatní definice spoléhají na několik náhrad slov v původní zprávě. U migrations a storage se současné věty nezmění, takže mohou mít severity=recovery a současně stále znít jako chyba. Při interpretaci proto čtěte stav i text a ověřte aktuální stránku; dokumentace tuto vadu neopravuje v aplikaci.

run zachytí běžnou neočekávanou výjimku cyklu, zaloguje obecný kód a pokračuje po intervalu. Rušení úlohy se propaguje. Proces tak může běžet, a přesto opakovaně nedokončit pozorování. Chybí trvalé stavy, globální zámek souběžných cyklů a celkový timeout práce; běžný lifespan vytváří jednu úlohu.

178 izolovaných kontrol spustilo původní celý modul se syntetickými závislostmi. Ověřeny byly přechody, hranice, odklad, retry, lokální podklady při výpadku backendu a skutečná serializace transportu přes paměťovou náhradu urlopen. Žádná skutečná zpráva ani ping neodešly. Tento výsledek není doklad dostupnosti nasazených kanálů nebo zdravotní bezpečnosti systému.

Přesný rozsah původních regresních scénářů aktualizace APK, nedoručených událostí a oprávnění vysvětluje [reference testů poplachů](../vyvoj/testy-poplachu-dohledu.md); jde o samostatný přezkum testového zdroje.
