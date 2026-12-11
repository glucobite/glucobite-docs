# Denní připomínka: změny dávky, budíky a doručení

[Uživatelský postup](../uzivatel/denni-pripominka-davky.md) · [Plán, text a zrušovací podmínka](denni-pripominka-plan.md) · [Reference stavových cest](../reference/mobile/denni-pripominka-stav.md) · [Společný plánovač](presne-budiky.md) · [Záložní smyčka](cgm-pripominky-a-kontroly.md) · [Historie a klepnutí](historie-a-klepnuti.md)

InsulinDoseReminderService propojuje nastavení připomínky s budíky telefonu a se změnami místních záznamů inzulínu. Připomínka používá uložený plán; nevypočítává novou dávku podle CGM nebo IOB. Zrušení připomínky je stav aplikace, nikoli důkaz skutečného podání ani potvrzení, že Android odstranil všechna oznámení.

Zde je zbývajících 29 inventarizovaných definic služby a samostatná smlouva záznamu DavkaProPripominku. Spolu s předchozí referencí je dohledatelných všech 50 původních AST definic a tento výslovně doplněný typ. Nových 45 scénářů vykonalo vybraná původní stavová těla a jejich podpůrné helpery s výslovnými náhradami v paměti. Nejde o nativní plánování, skutečné preference, Drift SQL, telefon nebo klinické ověření.

## Kdo vlastní jednotlivé údaje

| Část | Odpovědnost |
|---|---|
| SharedPreferences | Nastavení plánu, snapshot dnešního zrušení, poslední označený den, odložení, jazyk a plánovací stopy. |
| InsulinDoseDao | Skutečné místní řádky dávek; zápis, oprava nebo tombstone musí předcházet přehodnocení připomínky. |
| InsulinDoseReminderService | Rozhodnutí o dnešním zrušení, sestavení série a propojení životního cyklu. |
| NotificationGateway | Požadavek na show/schedule/cancel a čtení pending ID. Produkční implementace má vlastní chybové fallbacky. |
| ExactAlarmScheduler | Primární čas, následná série a nárok na evidování konkrétního výskytu. |
| NotificationCenter | Textová historie a identita klepnutí; neověřuje, že člověk oznámení viděl. |

Instance je registrovaná v injection.dart. Instanční přenasazení používá gateway, diagnostika a samostatný časový test přímo plugin. Testovací podstrčení gateway proto samo nenahradí všechny cesty služby. Statické metody dostávají preference a gateway od volajícího, aby mohly fungovat také v background isolate.

<a id="zmena-davky"></a>
## Co se děje po uložení, opravě a smazání dávky

**CALC-DOSE-REMINDER-EDIT-STATE** je pravidlo místního stavu. Vstupy jsou současné preference, původní identita/čas/množství dávky, nové řádky po změně a čas vyhodnocení. Časy jsou místní DateTime a uložené epochové milisekundy, množství je v U. Výstupem je zachovaný, přenesený nebo odstraněný snapshot a případný pokus nasazení budíků. Není to algoritmus určení potřebného inzulínu.

```mermaid
flowchart TD
    A["Dávka skutečně zapsaná do místní DB"] --> B["poUlozeniDavkyBezpecne"]
    B --> C{"Vyhoví dnešnímu pravidlu a není už zrušeno?"}
    C -->|Ano| D["Snapshot zrušení; série od dalších termínů"]
    C -->|Ne| E["Bez nového zrušení"]
    F["Oprava nebo smazání DB dokončené"] --> G["Původní identita, čas a U; poZmeneDavky"]
    G --> H{"Stejná dávka, platný snapshot a čas ještě před připomínkou?"}
    H -->|Ne| E
    H -->|Ano| I["Načíst současné dnešní dávky"]
    I --> J{"První vyhovující řádek existuje?"}
    J -->|Ano| K["Přenést snapshot na tento řádek"]
    J -->|Ne| L["Odstranit snapshot; pokus obnovit dnešní plán"]
```

Ruční zápis spouští správu připomínky až po úspěšném uložení a může na ni nečekat. Sken pera prochází nově vložené dávky; synchronizace obdobně propojuje nové řádky a změny. Historie po opravě nebo smazání předá původní řádek, aby šlo rozpoznat právě dávku, která snapshot vytvořila. Bezpečné obaly zachytávají chybu připomínky, aby neselhal již provedený zápis dávky. Úspěch obalu proto není potvrzením změny budíku.

Po novém vyhovujícím záznamu poUlozeniDavky nejprve uloží snapshot a potom vynutí přenasazení. Pokud nedostane správný primární marker pro další termín, výslovně zruší 4500 jako pojistku. První platné zrušení dne se další novou dávkou nepřepisuje. [Podmínky typu, pera, dne a tříhodinového okna](denni-pripominka-plan.md#zruseni) jsou stejné jako v čistém predikátu.

Při opravě nebo smazání platí následující pořadí:

| Situace | Výsledek poZmeneDavky |
|---|---|
| Chybí platný snapshot nebo změněná dávka není jeho původcem. | nic; nové řádky se ani nenačtou. |
| Čas připomínky již nastal, včetně přesné rovnosti. | nic; dnešní stav se touto cestou nevrací. |
| Z nově načtených řádků první vyhovuje. | prevedeno; snapshot ukazuje tuto dávku, série se zde nepřenasazuje. |
| Žádný nový řádek nevyhovuje. | vraceno; snapshot se odstraní a následuje ensureAlarmArmed(force:true). |

Zápis preferencí, databázová změna a požadavek systému nejsou transakce. Chyba může přijít po uložení nebo odstranění snapshotu. Změnový ValueNotifier je signál hlavnímu rozhraní, nikoli potvrzení práce ostatních isolate.

### Co přehodnocení z místního řádku nepozná

DnesniDavkyZDao žádá úsek od dnešní půlnoci po následující půlnoc. Skutečný DAO má obě hranice inkluzivní, filtruje smazané řádky a řadí podle času sestupně. Následný predikát odmítne jiný kalendářní den, takže přesná další půlnoc sama dnešní zrušení nepřevezme. První vyhovující řádek je při tomto pořadí nejnovější z vyhovujících, ne nutně největší dávka.

DavkaProPripominku obsahuje pouze id, typ, pero, čas a jednotky. Nenese prostřik, vlastníka ani synchronizační stav. Tento DAO dotaz nefiltruje isPrime a převod ho nepřenáší. Změna dávky na prostřik proto sama neznamená, že se dnešní připomínka obnoví: stejný dosud vyhovující řádek může zrušení převzít znovu. Jeden z nových scénářů tuto vazbu ověřil s původním převodem a změnovým tělem nad syntetickým DAO poskytovatelem; neprovedl skutečný zápis do Drift. Komentář u editace o vrácení po prostřiku není spolehlivým popisem současné implementace.

<a id="serie"></a>
## Jak služba udržuje sérii budíků

**CALC-DOSE-REMINDER-ARM-SERIES** používá sedm termínů z nextFireAts. První patří primárnímu ID 4500, další mapuje podle epochových ms na 7001–7006. Vstupem je plán, původní série, primární marker, fingerprint obsahu a volitelně pending ID. Výstupem jsou požadavky gateway a aktualizované značky. Počet jednotek v textu je uložené nastavení v U; tento postup jej nevypočítává ani neschvaluje.

1. Služba zachytí současné ID účtu a vytvoří termíny. Prázdný plán zruší evidovanou sérii.
2. Porovná délku následné mapy, její časy/ID, fingerprint obsahu a přesný primární marker. Bez force při úplné shodě skončí. V této větvi se systému na existenci budíků vůbec neptá.
3. Pokud má přepsat jinou již splatnou primární stopu, nejdříve zavolá dorovnání doručení s nulovou tolerancí. Jinak by ztratila podklad pro rozpoznání dnešního výskytu.
4. Primární budík plánuje první. HistId uloží jen při kladném výsledku gateway; primární marker podle téhož výsledku nastaví nebo odstraní.
5. Při force přečte pending ID pro následnou sérii. Známý seznam musí obsahovat zachovávané ID; null je nejistota a dovolí zachovat jinak shodnou starou stopu. Bez force tento seznam nečte.
6. Zruší nepoužitelné staré výskyty, zachová shodné nebo naplánuje chybějící. Nová série obsahuje jen zachované a úspěšné položky. Zapíše ji i fingerprint.
7. Znovu zkusí načíst preference. Při jiném účtu nebo vypnutí zruší dávkové budíky včetně pevných ID.

Force vždy znovu požádá o primární budík; neznamená vždy nové naplánování všech šesti následných. Při známém pending je může zachovat, při chybějících je obnoví. Fingerprint se zapisuje i při částečném neúspěchu, ale chybějící primární marker nebo kratší série nedovolí další úplnou shodu. Nové scénáře ověřily obě dílčí chybové větve.

Závěrečný guard účtu neběží po časném návratu nebo po předchozí výjimce. Reload může selhat a použít cache. [Úklid při přepnutí účtu](uklid-uctu.md) navíc ruší pevná ID po odstranění předvoleb. Jsou to doplňující se ochrany, nikoli důkaz atomického přepnutí nebo formálního vyloučení každého souběhu. Test změnil RAM účet během požadavku a ověřil následný úklid, ne skutečné souběžné isolate.

[Plánovací nesrovnalost starého odložení](denni-pripominka-plan.md#plan) zůstává: seznam může obsahovat dřívější nebo shodný pravidelný čas. Mapa podle epochových ms navíc sloučí shodné klíče následných výskytů. Nepovažujte sedm položek vstupního seznamu automaticky za sedm různých časů a různě doručených upozornění.

<a id="dorovnani"></a>
## Jak se doplňuje evidence doručení

**CALC-DOSE-REMINDER-DELIVERY-RECONCILE** zpracovává známý primární čas a následnou sérii. Časy jsou epochové ms, tolerance je výchozích 180 000 ms. Kandidát je splatný při `nowMs >= timeMs + graceMs`, rovnost tedy projde. EnsureAlarmArmed používá před přepsáním primárního markeru výslovné grace 0.

Reconcile se při vypnutém plánu, prázdném splatném seznamu nebo nezjistitelném pending vrátí bez označení dne. Přítomné pending ID považuje za dosud nedoručené. Chybějící ID je provozní signál [společného plánovače](presne-budiky.md), ne vizuální doručenka, potvrzení zvuku nebo uživatelské reakce.

Splatné položky se zpracují od nejstarší. Již označený běžný den se jen vyškrtne z evidence. U ostatních se zkusí nárok na konkrétní čas; cizí nárok na stejný výskyt větev přenechá druhému běhu. Potom:

- Shodné snooze se odstraní, jinak se uloží den naplánovaného výskytu jako lastFiredDate.
- Historie dostane původní histId z payloadu, nebo nové ID, pokud stará stopa identitu nemá. Text sestaví současný buildSpec; není zaručenou kopií historicky naplánovaného textu.
- Výskyt se odstraní z plánovací evidence a v finally se uvolní nárok.

Návrat true znamená dokončenou evidenční větev. NotificationCenter.record zachytává chyby nebo timeout zápisu, takže true může být slučitelné s chybějícím řádkem historie. Naopak false neznamená obecně „žádný zápis“: již označený výskyt může být právě odstraněn. Záložní smyčka má vlastní logiku doručení; reconcile nevolá nové show a žádnou dávku nevkládá.

Primární kandidát a série se skládají do mapy podle času; položka série může přepsat stejný primární klíč. Tuto hranici dokládá nový syntetický scénář. Neprokazuje skutečnou kolizi oznámení na telefonu. Nároky nad SharedPreferences nejsou compare-and-set; [omezení souběhu](presne-budiky.md) platí i zde.

## Co zrušení opravdu uklízí

DisarmAll sekvenčně ruší 4500 a evidovaná následná ID, odstraní sérii, primární marker a fingerprint. Nemá vlastní catch; dřívější výjimka může další kroky přeskočit. Produkční gateway zase některé chyby cancel sama pohltí. Ani bezchybný návrat proto není kontrolním čtením skutečného systému.

ZrusVseVcetnePevnychId po zachyceném selhání disarmAll jednotlivě zkusí ještě osm pevných ID: 4500 a 7001–7007. Chyba jednoho nepřeskočí ostatní. Přetrvávající vadný marker tím nutně neopraví. UklidPoVypnuti tuto robustní cestu spustí jen při rozpoznané místní stopě; bez ní nedotazuje OS. Metoda cancel sama nepřepíná enabled na false, takže zapnutý plán se může později znovu nasadit.

Testovací 4502/4503 a informační 7010/7013 nejsou v pevném seznamu série. Zrušení denního plánu také nemaže deník ani celý archiv oznámení a není příkazem zrušit všechna upozornění aplikace.

<a id="start-a-stare-akce"></a>
## Start aplikace a kompatibilní stará oznámení

**CALC-DOSE-REMINDER-LEGACY-ACTIONS** je převodní pravidlo starých příznaků. Vstupem je uložený příznak/čas stisku, současný pravidelný plán a now; intervaly jsou v hodinách, uložené okamžiky v epochových ms. Výstupem je odstraněný příznak, nový odložený čas nebo informační oznámení. Tříhodinové okno je projektové rozhodnutí této kompatibilní cesty, nikoli obecné doporučení pro odkládání inzulínu.

CheckPendingOnStartup nejprve reloadne preference a porovná doručení, potom uklidí staré akční příznaky a nakonec zavolá checkAndReschedule. Ten při zapnutí zjistí dostupný jazyk cs/en/sk, znovu porovná doručení a vynutí údržbu série. Při vypnutí ruší plán a maže lastFiredDate. Návrat checkPendingOnStartup je vždy false; starý význam „čeká automatické uložení dávky“ už není aktivní.

Současná připomínka nevytváří nová akční tlačítka. Zachovaná kompatibilita zpracuje dřívější dlaždice takto:

| Podklad | Současné chování |
|---|---|
| Stisk starého dose_save. | Uloží stopu času a zkusí vysvětlit 7010, že se dávka neuložila. Při chybě show stopu ponechá pro další otevření. |
| Stisk starého dose_snooze. | Nastaví maximum dosavadního snooze a now+1h; samotný handler ještě budík nenasadí. |
| Starý bool pendingSave=true. | Příznak odstraní a vysvětlí neuložení. Nevytvoří dávku. |
| Starý bool pendingSnooze=true do 3 h od posledního pravidelného termínu včetně hranice. | Příznak odstraní a nastaví snooze na now+1h. Tato převodní cesta nepoužívá maximum s dosavadní hodnotou. |
| Stejný starý snooze po 3 h. | Příznak odstraní; jen vysvětlení 7013, bez nového odloženého termínu. |
| Jiný než přesný booltrue ve starém příznaku. | Příznak odstraní bez převodu či automatického zápisu. |

PosledniPlanovanyCas používá dnešní plánovaný čas, nebo stejný místní čas včera, pokud dnešní leží ještě v budoucnosti. Není to poslední skutečně doručený alarm. Informace 7013 může být zapsaná do historie i po zachycené chybě show; informace 7010 při chybě show vrací false bez zápisu historie. Tyto odlišné větve jsou v nových scénářích výslovně odlišené.

## Diagnostika má vlastní vedlejší účinky

Tlačítko **Diagnostika upozornění** může žádat systémová oprávnění, zobrazí okamžitý test4503 a požádá o test4502 za 60 s. Vypíše zjištěná oprávnění, pásmo, pending ID a místní marker. Nejde jen o přečtení nastavení. Nepoužívá běžnou gateway pro oba testy, nevytváří historii s payloadem připomínky a její text o odeslání nepotvrzuje skutečné zobrazení.

Při chybě se report může ukončit po části kroků; neprovedený druhý test nelze číst jako negativní výsledek celého telefonu. Z jediného nedoručeného testu také nelze určit konkrétní příčinu nebo výrobce systému. Samostatný scheduleTestInSeconds je ve zdroji, ale současné tlačítko volá plnou diagnostiku.

## Rozsah ověření

Nových 45/45 případů zahrnuje primární a následnou sérii, force/pending včetně nejistoty, změnu obsahu/času/účtu, dílčí neúspěch nasazení, pořadí evidence před přepsáním markeru, toleranci doručení, původní histId, nároky, zrušení a opravy dávek, původní DAO projekci a kompatibilní úklid. Původních 64 plánovacích případů se nepřehrálo ani znovu nepřičetlo; jejich helpery byly jen závislostmi nových scénářů.

Konstrukce instance, GetIt, bezpečné obaly, skutečný DAO dotaz, start aplikace a nativní diagnostika mají zdrojový přezkum. Nové testy neověřují fyzický telefon, systémová oprávnění, úspěch skutečného budíku ani klinickou vhodnost uloženého plánu. [Přesná evidence](../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024) odděluje tyto druhy důkazu.
