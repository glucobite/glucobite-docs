# Sestavení a životní cyklus reportu

[Migrační původ údaje o verzi potvrzujícího klienta 0088](migrace-puvodu-souhlasu-fotek-a-davek.md) doplňuje čas úkonu a zachovává neznalost minulých verzí; sloupec sám neověřuje instalaci nebo klientskou binárku.

[Technická příručka](README.md) · [Návod sdílení](../uzivatel/report-a-sdileni.md) · [API a význam odpovědí](../api/reporty.md) · [Statistiky](../medicina/statistiky.md)

Report spojuje údaje účtu do odvozené zprávy. Backend vlastní data, výpočty, tokeny a cache. Telefon žádá náhled a vydání odkazu; prohlížeč načítá samostatné HTML a knihovny grafů. Knihovny jsou místní, pokud existují vendor soubory; jednotlivá chybějící knihovna má záložní CDN cestu. Udělení odkazu nezavádí účet příjemce ani jeho trvalé oprávnění k pacientovi.

## Průchod od náhledu k odvolání

```mermaid
sequenceDiagram
  participant M as Telefon přihlášeného uživatele
  participant A as API backendu
  participant D as Databáze
  participant B as Prohlížeč držitele odkazu
  participant C as Šifrovaná cache
  M->>A: report-data, days
  A->>D: Data účtu a časová zóna
  A-->>M: Náhled a kvalita dat
  M->>A: generate + potvrzení + vynechané zdroje
  A->>D: Otisk tokenu, délka období, expirace
  A-->>M: URL a ID (nezahajuje doručení lékaři)
  M->>M: URL do bezpečného úložiště
  B->>A: GET report/token
  A->>D: Token platný a neodvolaný?
  alt Neplatný token
    A-->>B: 404
  else Platný token
    A->>C: Aktuální klíč cache
    alt Cache chybí
      A-->>B: 202, stránka čekání
      A->>D: Výpočty posledních uzavřených dnů
      A->>C: Šifrovaný výsledek
      B->>A: Stav a nové načtení
    end
    A-->>B: HTML s platností tohoto odkazu
  end
  M->>A: revoke podle ID vlastního tokenu
  A->>D: revoked_at a audit
  A->>C: Invalidace cache účtu
  A-->>M: Potvrzení odvolání
```

Diagram popisuje běžný prohlížeč s aktivní přípravou na pozadí. Klient žádající jiný formát nebo konfigurace s vypnutou přípravou může čekat na sestavení přímo v požadavku. Chyba náhledu nevytváří token. Ztráta odpovědi po vytvoření tokenu nevrací databázovou transakci zpět.

## Období, cache a snapshot jsou různé věci

`_export_period_bounds` přečte zónu profilu, určí místní dnešní půlnoc a převede hranice do UTC. Základní okno reportu používá začátek včetně a konec bez tohoto okamžiku. Ne všechny dílčí analýzy však tento konec používají stejně; například seznam denních údajů Oury může zahrnout dnešek. Kalendářní den při změně letního času nemusí mít 24 hodin. `ReportToken.period_days` uchovává délku, nikoli hranice: odkaz se může během platnosti přes půlnoc posunout.

Zobrazené počty nocí, jídel v přehledu zdrojů a dní wearables nově používají uzavřené dny. Zdrojové pole `days_closed_r19` doplňuje původní `days`, nenahrazuje je pro analýzu a klasifikaci přítomnosti zdroje. Zobrazený počet jídel má horní mez `< period_to`; dřívější `meal_cnt` pro některé ukazatele kvality zůstává. U Oury se počet zobrazených dní může lišit od počtu řádků její analýzy. Při nečitelném seznamu či chybě přepočtu některé větve zachovají původní počet; nelze proto bez podmínek slibovat sjednocení všech čísel v reportu.

Přepočet uzavřených dní zdrojů volá jejich existující počítadlo s koncem `period_to − 1 mikrosekunda`, aby date-based tabulky nepřidaly dnešek. Přidává pole a mění shrnující větu; `days` i `state` zůstávají zachovány. Vynechaný zdroj se znovu nedotazuje. Kód do backendu 1.56.2 používal schéma cache `gb024-v25`, které odlišuje také nové jednotky a formulace R2; po commitu `98361b77b` (20. 11. 2026) je to `gb024-v26`, aby stará cache neukazovala texty bez diakritiky. Platnost současných reportových zdrojů a poslední doložené nasazení rozlišují [cache reportu](report-cache.md), [jazyk reportu](jazyk-reportu.md) a [evidence vydání](../zmeny/vydani.md). Samotná shoda staršího rendererového těla neprokazuje shodu všech nynějších přístupových a jazykových větví s tímto starším během. České tisíce ve vybraných výstupech používají mezeru a anglické čárku; jde o formátování, nikoliv změnu číselné hodnoty.

`build_report_data_cached` poskytuje společnou datovou část pro telefon i HTML. O klíči rozhodují uživatel, počet dnů, druh artefaktu, časové okno, jazyk, verze reportu, verze schématu cache, revize dat a vynechané zdroje. Cache proto nesmí zaměnit různé uživatele, jazyky či vynechání. Vstupy pro revizi mají vlastní horizont; změny mimo něj nemusí způsobit okamžitou invalidaci. Časová platnost cache je 15 minut.

HTML je ukládáno bez konkrétní expirace odkazu; `_materialize_report_artifact` doplní zástupná místa pro daný token až při odpovědi. Několik odkazů téhož účtu se shodným klíčem tedy může používat jeden artefakt. Přímý přístup k cache nenahrazuje ověření tokenu.

Disková cache přijímá nejvýše 16 MiB nešifrovaného obsahu a 24 MiB šifrovaného souboru. Zápis probíhá přes dočasný soubor ve stejném adresáři, flush, fsync a atomické nahrazení. Čtení odmítá nešifrované, prázdné, přerostlé či prošlé soubory; poškození vede k sestavení znovu, ne k vydání nečitelných dat. Datová cache některé chyby záměrně pouze zaloguje a pokračuje výpočtem.

`ReportSnapshot` je další entita: šifrovaný výběr metrik pro historii zpráv. Při alespoň dvou CGM čteních se zpracované metriky uloží pod kombinací uživatel / místní den sestavení / délka období. Další sestavení téže kombinace ji aktualizuje. Není to archiv celého HTML ani původního souboru příjemce. Pro trend v reportu se načítá nejvýše 12 snapshotů stejné délky období. Selhání uložení snapshotu označí degradaci a report může pokračovat.

## Přístupové údaje a soukromí

Vytvoření používá `secrets.token_urlsafe(32)`; databáze nových odkazů uchovává SHA-256 tokenu. Plná URL se vrací při vytvoření. Seznam tokenů ji nevrací, proto ji telefon ukládá zvlášť do bezpečného úložiště pod `report_odkazy_v1`. Selhání tohoto místního zápisu nezruší serverový token. Uživatel může ztracenou URL odvolat podle číselného ID.

`_validate_token` vyžaduje shodu otisku, `expires_at > now` a prázdné `revoked_at`. Nerozlišuje příjemci neexistující, odvolaný a prošlý token. Staré pole `token` v modelu není alternativní autentizací této cesty. HTML, stav i PDF instrukce vyžadují platný token; statické knihovny grafů mají samostatnou cestu s omezením povolených souborů.

`_record_access` zapisuje čas, počet přístupů a audit `report.viewed` včetně omezeného user-agentu. Je voláno po sestavení i před případnou odpovědí 304. Čekací stránka a stavové dotazy počet nezvyšují. Audit při chybě provede rollback a vydání HTML pokračuje; počet není spolehlivý důkaz doručení konkrétní osobě. Inkrement probíhá přes načtený objekt, nikoli atomický databázový čítač, takže souběžné přístupy mohou kolidovat.

Odvolání kontroluje vlastníka tokenu, při prvním odvolání zapíše `report.revoked` a invaliduje cache uživatele. Opakování je idempotentní z hlediska `revoked_at`. Ověření po výpočtu rozhoduje o zápisu cache, ale současná běhová cesta neodmítá už sestavenou odpověď na základě tohoto druhého výsledku. Nelze proto slibovat přerušení odpovědi, která token ověřila před odvoláním. Již vydané kopie zůstávají mimo kontrolu serveru.

## Fronta a příprava na pozadí

`services.report_jobs` omezuje drahé sestavování v rámci jednoho procesu. Výchozí konfigurace připouští jeden běžící výpočet a dvě čekající žádosti s čekáním do 20 sekund. Nejde o distribuovanou frontu napříč více procesy. Příprava veřejných reportů má navíc nejvýše čtyři běžící přípravné úlohy; shodné cache klíče jsou slučovány. Při přetížení proběhnou celkem nejvýše tři pokusy s odstupem tří sekund. Timeout nebo selhání se předává čekací stránce.

Fáze `data → agp → history → render → store` jsou skutečné milníky. Procento je odhad kombinující minimální procento fáze a délku dřívějších výpočtů stejného období; nejvýše 97 %. Odhad délky je exponenciální průměr s váhou nového běhu 0,35 a po restartu procesu se ztrácí. Fáze nikdy nejde zpět. Při cizím běžícím reportu se nezveřejňuje jeho délka období ani časové detaily.

CPU práce se předává vláknu s kopiemi kontextových proměnných. Přerušení čekajícího HTTP požadavku samo nezastaví běžící vlákno. Semafor proto zůstává obsazený do jeho skutečného dokončení. Tento rozdíl brání tomu, aby opakované timeouty spustily více těžkých výpočtů, než dovoluje limit. Podrobnosti jednotlivých symbolů: [fronta reportů](../reference/backend/report-jobs.md).

## Hranice výstupů

HTTP cache hlavička vyžaduje opětovné ověření (`private, no-cache, max-age=0, must-revalidate`); ETag závisí na vydaném HTML. To není technická záruka, že příjemce neuloží kopii. Tisk do PDF probíhá u příjemce. CSV používá jiné časové okno a filtr vstupů než report, viz [API](../api/reporty.md).

Report může obsahovat částečné výsledky při selhání nepovinných sekcí; rozhodující jsou hlášení kvality a konkrétní podmínky jednotlivých výpočtů. Technicky úspěšné HTTP 200 samo nepotvrzuje dostatečná data ke každému závěru.

**ID:** T-REPORT-01. **Vlastník:** backend / reporty. **Stav:** tok, tokeny, cache a veřejné odpovědi mají izolované provedení původního kódu včetně lokálního ASGI a stejného cache klíče ve dvou korutinách. Celý provozní serverový/prohlížečový průchod s medicínským rendererem dosud neproveden. **Vydání:** [evidence](../zmeny/vydani.md). **Podklady:** `backend/routers/export_report.py`, `backend/routers/report_html.py`, `backend/services/report_jobs.py`, `backend/models/report_token.py`, `backend/models/report_snapshot.py`, mobilní exportní stránky a repository.

Samostatná [karta porovnání CGM](../medicina/porovnani-cgm.md) popisuje oba dotazy, šestihodinovou bránu, limit 30 dní, párování a všechny souhrny. Výsledek je v `advanced.cgm_source_comparison`; chyba této sekce se eviduje jako omezení reportu.

Samostatná [kapitola aktivity a glykémie](aktivita-glykemie.md) propojuje načítání dat, osobní dolní mez, chybové stavy, přesná okna a omezení souhrnů. Původní služba a izolovaný HTML blok mají 135 syntetických kontrol.

[Podrobná cache reportu](report-cache.md) má 72 kontrol původních funkcí a SQL. Upřesňuje přesnou hranici 900s, rozdíl odmítnutí a smazání poškozeného souboru, legacy úklid a mez agregovaného otisku při budoucím max(updated_at). Bez skutečného reportu nebo provozního úložiště.

[Podrobný přístup k reportu](report-vstupy.md) doplňuje přesnou expiraci, jazyk profilu, převody místních dnů, audit i před odpovědí 304 a skutečnou místní/CDN větev knihoven grafů.

[Podrobný průchod přípravou](report-priprava.md) má 125 původních ASGI/asyncio/SQL kontrol a 31 kontrol původního polling JavaScriptu. Odděluje přípravnou kapacitu od render slotu, 202 od skutečně běžící práce, destruktivně čtené chyby, cache od oprávnění a původní handler od nahrazeného těžkého rendereru.

[Popisky a adaptéry rendereru](report-popisky.md) vysvětlují dolní mez délky epizody, zotaveni_min, přenos společného ISF bez přepočtu, laboratorní příznak a počet vynechaných jídel. Významy mají 101 izolovaných kontrol původních helperů.

[Výklad historických snímků](report-snimky.md) rozlišuje změnu metodiky, změnu osobního cíle a chybějící hodnotu. [Prahy a barvy reportu](../medicina/report-prahy.md) oddělují přesné programové podmínky od klinických zdrojů a doplňují shodu Python/JavaScript heatmapy.

[Klinické vysvětlivky](../medicina/report-klinicke-popisky.md) doplňují rozdíl textu, orientační čáry a kategorie; popisují také potlačení dospělých cílů u pediatrie a zaokrouhlení BMI před štítkem.

[Souvislosti a jejich zobrazení](../medicina/report-souvislosti.md) vysvětlují kontrakt známých/neznámých dávek, rozdíl korelačních cest a dva prahy reboundu. Ověření vykonalo původní helpery a vybrané volající podmínky; není úplným průchodem datového exportu.

[Dostupnost zdrojů](report-dostupnost.md) popisuje odlišné stavy absence, předané počty a barvy kvality dat. Zahrnuje současný textový rozpor při jednorázovém vynechání zdroje, který neopravuje samotná správná data z registru.

[Semafory a mapy](../medicina/report-semafory.md) vysvětlují cestu od časových vah a počtů CGM přes dostupnost k barvám a slovním závěrům, včetně odlišných osobních a standardních mezí.

[Grafy a jejich popisky](report-grafy.md) oddělují výpočet AGP, podmínky zobrazení a miniaturní SVG. Doložené omezení spojuje křivku přes některé chybějící sloty; číselný popisek Medián je ve skutečnosti průměrem zobrazených slotových mediánů.

[Tabulky příhod](report-tabulky-prihod.md) vysvětlují jednotlivé a souhrnné řádky: zobrazení délky bez pozorovaného konce, IOB na začátku a dvě hodiny před příhodou, mezinárodní versus osobní hyper epizody a záznam záchranných sacharidů.

[Souhrnné panely](report-souhrnne-panely.md) vysvětlují výběr jídel a upozornění, průměry MIDI a BVI, dostupnost složek Wellness i skutečný význam zobrazené použitelnosti ISF.

[Vykreslení a ovládání](report-vykresleni-a-ovladani.md) nyní dokládá celý původní renderer na syntetických datech a vybrané interakce ve skutečném prohlížeči. Tato izolovaná integrace nezastupuje provozní databázový průchod ani úplný přezkum všech medicínských větví.

Celý [mobilní tok reportu](export-obrazovka.md) popisuje explicitní náhled, potvrzení veřejného odkazu, práci s odpovědí, skutečnou platnost a samostatné CSV. Rozlišuje serverové výsledky od časových animací telefonu.


[Hlavní sestavení HTML](report-skladani.md) propojuje producenty, podmínky zobrazení a obě podoby zprávy. Dostupnost čísla v modelu a jeho skutečné vložení do stránky jsou odlišné kroky.

[Formátování čísel](report-format-cisel.md) odděluje hodnotu a zaokrouhlení od desetinného oddělovače, popisuje českou a technickou anglickou větev a vymezuje textové změny vůči SVG/JavaScriptovým číslům.


[Časové a dávkové helpery](report-cas-a-podane-davky.md) vysvětlují kalendářní aritmetiku, popisky a rozdíl skutečně podané proti přijaté dávce. Přesný limit 20 položek neomezuje souhrnné počty.


[Příprava CGM proudu](report-cgm-vyber-a-pokryti.md) vysvětluje zdrojové segmenty a rozdíl počtů, časového pokrytí a dnů. Krátký koncový přechod senzoru a výběr zdroje před kvalitou mají reprodukované meze; shodný kvalitativní helper sám nezaručuje stejnou statistiku různých cest.


[Producenti proměnlivosti a bloků](report-numerika-a-bloky.md) rozlišují nulový MODD bez párů, známou nulu CONGA a dostupnost tabulky. Hypo bloky se po získání věku znovu vyhodnotí pro seniora; samotné první volání není finální klasifikací.


[Příprava epizod a souhrnů](report-epizody-zotaveni-frekvence.md) vysvětluje samostatné L2 události, rozdíl zotaveni_min a recovery_time_min, nepozorovaný konec, datová minima a zaokrouhlení frekvence. Větev SciPy zůstává jen zdrojově ověřená.


[Ranní a Oura producenti](report-oura-a-rano.md) odlišují následující a stejný den korelace, počet platných nocí od souvislého týdne, krajní CGM průměry od pokrytí okna a společnou událost od popisku prvního jídla.


[Skládání souhrnných karet a jejich podklad](report-vzorce-a-stres.md) odlišuje existenci čísla, vznik karty a zobrazený výřez. Stresová korelace načítá pouze od začátku období, bez horní meze zbytku reportu; její denní páry proto mohou mít jiný časový konec.


[Obě Wellness metody](report-wellness.md) používají jiné složky a váhy. Souhrn není průměrem denních čísel. Platná souhrnná nula se současnou podmínkou boxu skryje; denní datová brána má navíc popsanou odchylku na přechodu času.


[Spánkové souhrny a Body Battery](report-spanek-bb.md) odlišují datum probuzení, dvě korelační metody, volbu zdroje a jmenovatele. Aktuální korelace hlubokého spánku nepřebírá uživatelskou preferenci; chybějící REM/light se při známém deep může ve fázovém průměru proměnit na nulu.


[Denní kroky, dech, saturace a klidový tep](report-aktivita-dech-tep.md) mají odlišná data, brány a původ. [Pět hlavních datových tříd](report-datove-struktury.md) není potvrzením naměřeného stavu: default 0, neznámá hodnota a výsledek producenta se liší.


[Časové vzorce a denní skupiny](report-heatmap-aktivita.md) vysvětlují pevný práh 9 proti osobnímu TAR, neutrální současné popisky a různé jmenovatele. Aktivní den, hodnotitelný aktivní den a den s vysokým bodem jsou oddělené počty.


[Jídelní okna, noční souhrny a data stackingu](report-jidlo-noc-stacking.md) rozlišují tři noční intervaly, předané epizody, neznámý IOB a jmenovatel procent. Výřez dvaceti událostí má jiné omezení než celkové statistiky.


[Rescue data a graf zotavení](report-rescue.md) odlišují souhrn všech událostí, časové přiřazení k epizodám a výběr bodů grafu. Známé gramy bez počtu kusů současný graf vyřadí; popisek kusů a odhad neznámé jednotky mají doložené meze.


[Hyper epizody a rebound](report-tar-rebound.md) rozlišují časově potvrzenou hyper událost a pouhý vysoký bod v následném okně hypo. Odvozená kotva start+vážené trvání nemusí být potvrzené zotavení. Tolerance osobního prahu zase není zárukou shodných procent.


[Přiřazení souvislostí hyper](report-tar-souvislosti.md) používá nejbližší předchozí jídlo a první splněné pravidlo. Historický medián přepočítává dávku na 10 g a vylučuje posuzované jídlo. Kategorie popisují záznamy a neprokazují příčinu.


[Phantom kandidáti](report-phantom-jidla.md) jsou heuristika dávek bez odkazu na jídlo, nikoli potvrzené složení či jídlo. [ISF a denní AUC](report-isf-auc.md) ukazují rozdíl orientačního reportového čísla a hodnoty použitelné pro událost i místní datum součtu ploch.


[Souvislosti hypo](report-hypo-souvislosti.md) vybírají první kategorii z hlavního či legacy IOB, tepu, jídla a ISF. Dosud nezjištěné může doplnit M241; jeho high/medium názvy nejsou kalibrované pravděpodobnosti a jeho dávkové SQL má odlišný typový i časový kontrakt.


[Večerní vzorec](report-vecerni-parovani.md) páruje nejvýše jednou za místní den dávky a používá její historickou DIA. [Nalačno](report-nalacno.md) je výběr denních mediánů s globální volbou IOB režimu; chybějící blízký IOB nemá automatickou kontrolu nedávné dávky a text karty má doložené omezení.


[Korekce a jídelní souhrny](report-korekce-a-jidla.md) vysvětlují odlišné jmenovatele a meze: contribution je počet v top10, PPG přebírá tříhodinový peak a neznámý čas peaku může dostat nulu. [Časové CGM bloky](report-cgm-casove-bloky.md) používají váhy celého období a osobní versus fixní meze, nikoli epizodový počet.


[Tabulka zdrojů a její počty](report-zdroje-a-provenience.md) používá podle řádku ekvivalent dnů, noci nebo počet událostí. Počet u Body Battery přebírá stresové dny a není samostatným ověřením dnů Body Battery.


[Jak se při sestavování vynechají zdroje](report-vynechani-zdroju.md): filtr se připojuje na konkrétní ORM session a neprovádí výmaz dat. Přípravné počty vznikají před skrytím a kontext se obnovuje přes původní token i při chybě nebo cancellation.


[Denní profily](report-denni-profily.md) propojují křivku s mezerami, čisté denní metriky a IOB. FIND-D3-673 popisuje konkrétní současnou chybu návaznosti: poslední neprázdný den s jediným bodem může přepnout souhrnné Wellness ze standardního na osobní TIR.


[Periodové zdravotní řady](report-zdravotni-rady.md) mají polootevřené okno reportu. [Poslední laboratorní markery a HbA1c pro porovnání s GMI](report-laboratorni-souhrny.md) se vybírají napříč historií; data a pořadí zdrojů nelze zaměňovat s tímto periodovým filtrem.


[Kalendářní záznamy a průzkumné porovnání](report-zaznamy-a-porovnani-inzulinu.md) vysvětlují jiné jmenovatele než pouhý počet synchronizací. [Jednotlivé jídelní odezvy](report-jidla-a-parovani-davek.md) odlišují proximální číselné přiřazení od textu podle meal_event_id a šest košů reportu od statistického API.


[Jak vznikají společná data reportu](report-jadro-tok.md) spojuje profil, zónu, zdroje a jednotlivé sekce. [Souhrnné ukazatele](report-souhrnne-ukazatele.md) vysvětlují TDD, uložené události vynechání, úplnost a profilový kontext. [Asistent a katalogová výživa](report-asistent-a-zdroje-vyzivy.md) rozlišují návrhy, vyhodnotitelná jídla a dostupnost katalogových metadat.


[Datová cache a vznik snímku](report-datova-cache-a-snapshot.md) doplňují kompletní obnovu zóny a CGM segmentů, opakované čtení pod zámkem a odlišné chyby cache, jádra a připojených trendů. Ukládané metriky mají vlastní pravidlo dostupnosti GMI a vynechání sentinelů.


[Měsíční a předchozí období](report-historicka-obdobi.md) rozlišují pevný mezinárodní TIR měsíční řady od osobního cíle předchozího období. [AGP okna](report-agp-okna.md) popisují současné předání obou hranic do HTML a odlišnou klouzavou mobilní cestu.


[Podrobný producent odkazu](report-vydani-odkazu.md) doplňuje přesné pořadí před zápisem, kompatibilní chybějící doklad a chyby po commit. [CSV kontrakt](report-csv-presny-kontrakt.md) vysvětluje nepřítomnou horní mez, vlastní filtry a formát jednotlivých sloupců.
