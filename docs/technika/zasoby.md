# Výpočty a opakování operací zásob

[Migrační původ účtenek 0092](migrace-korekce-idempotence-a-kotvy.md) rozlišuje vytvoření schématu, skutečný pohyb zásob a ztrátu replay důkazu při downgrade.

[Rozcestník](../README.md) · [Uživatelský návod](../uzivatel/zasoby.md) · [Náplně per](nfc-pera.md) · [API](../api/operace/supplies.md)

**ID:** `CALC-SUPPLY-DAYS`, `RULE-SUPPLY-IDEMPOTENCY`. Datová entita zásoby patří jednomu účtu. Router kontroluje vlastnictví při čtení a změně konkrétní položky; cizí nebo chybějící ID vrací 404. Zásoba je typu `sensor` nebo `insulin`.

## Výpočet

Pro senzor je `days_left = round(quantity × days_per_item, 1)`, při chybějící hodnotě se server vrací ke 14 dnům. Nízká zásoba je `quantity <= low_threshold`. Mobilní předvolby konkrétních modelů 15/10 dní jsou jiná vrstva než serverový obecný fallback.

Pro inzulin je `reserve_iu = round(quantity × units_per_item, 1)`, s náhradní hodnotou 300 U/kus. Pokud je kladný použitelný průměr, `days_left = round(reserve_iu / avg_daily, 1)` a nízký stav je `days_left <= low_threshold`. Při `quantity <= 0` je nízký stav pravdivý i bez průměru; jinak bez průměru zůstane počet dní prázdný.

Průměr zásob používá dávky uživatele od aktuálního UTC času minus 14 dní, nesmazané a neoznačené jako prostřik. Rozdělí je podle rychlého/bazálního typu a po místních dnech. Tato cesta nepředává uživatelské pásmo, takže helpery použijí **Europe/Prague**; čas bez pásma berou jako jeho přímé datum. Denní součty zaokrouhlí na desetinu a jejich průměr opět na desetinu. Dělí počtem **dní zastoupených ve vstupu**, nikoli vždy čtrnácti. Dotaz obsahuje dolní mez času, ne samostatnou horní mez `<= now`.

Například zásoba 2 × 300 U a doložené denní součty 20 a 40 U dává průměr 30 U za dva zastoupené dny a odhad 20 dní. Neznamená to, že během ostatních dvanácti dní skutečně nebyl podán inzulin; chybějící dny nepřidávají nulu do jmenovatele.

Místní projekce **náplně pera** má jiný algoritmus: z posledních 30 dní vezme statistické dávky přesně zvoleného typu, součet dělí celými dny od půlnoci první nalezené dávky do nynějška, s minimem jeden den. Doporučený práh náplně je zaokrouhlená trojnásobná denní spotřeba. Odhad dávek dělí dostupné jednotky průměrnou velikostí dávky. Tyto projekce nejsou ekvivalentem serverového `days_left` skladových zásob.

## Idempotence odečtu a doplnění

Odečet `/consume` ubere 1 kus s dolní mezí nula. `/restock` přičte kladné množství, výchozí 1 při nepředaném těle, s celkovou horní mezí 10 000. Operace přijímají hlavičku `Idempotency-Key`; prázdný či příliš dlouhý klíč normalizace ignoruje. Bez platného klíče ochrana opakování není zaručena.

Server uzamkne vlastněný řádek zásoby a vyhledá účtenku operace pro kombinaci zásoba–klíč. Shodná operace i množství (s tolerancí `1e-9`) vrátí současnou zásobu a `idempotent_replay=true`, aniž znovu přičítá či odečítá. Tentýž klíč s jinou operací nebo množstvím vrací 409. Novou změnu a účtenku zapisuje ve stejné transakci; kolizi jedinečnosti po souběhu řeší rollbackem a opětovným ověřením účtenky.

Při opakování se nevrací neměnná historická kopie stavu po původní operaci. Vrací se současný řádek, který mohl mezitím změnit jiný platný úkon. UI při retry zachová klíč a poté znovu načte seznam. Vytvoření a obecná PATCH oprava položky nejsou pokryty stejným protokolem účtenek.

## Zrcadlení upozornění

`SupplyMonitorService.saveMirror` uloží ID, druh, název, nízký stav a počet: senzorové kusy zaokrouhlí, inzulinové dny ořízne dolů. Kopie nenese samostatné stáří a přebírá vypočtený stav ze serveru. `checkAndNotify` používá příznak „již oznámeno“ na položku, záznam historie a kanál `supply_low`. Oznámení má ID `5200 + (supply_id % 100)`, takže různé položky s rozdílem ID 100 mohou sdílet systémové ID. Toto omezení není počítadlem zásob ani ztrátou databázového řádku.

Kontrola kódu a syntetických výpočtů nedokládá skutečný fyzický stav zásob. Zdrojový snímek a stav ověření jsou vedeny v [evidenci vydání](../zmeny/vydani.md).

## Vstupní smlouva a životní cyklus položky

Přesná pole a příklady jsou v [API zásob](../api/operace/supplies.md); každou definici vysvětluje [reference serveru](../reference/backend/zasoby.md). Vytvoření vždy přiřadí aktuální účet. Neuvedený nebo null práh se doplní podle druhu: senzor 2 kusy, inzulin 14 dní. Neuvedený/null auto_track se uloží jako True. Samotný serverový router podle tohoto příznaku dávky nepřevádí na automatické skladové pohyby.

PATCH rozlišuje nepřítomné pole a explicitní null. Nepřítomné ponechá, null skutečně zapisuje. U label, kapacit a typu může jít o zrušení hodnoty. U quantity, low_threshold a auto_track však null projde vstupním modelem a následně selže na databázovém NOT NULL. Klient má tyto tři hodnoty buď vynechat, nebo poslat platnou nenulovou hodnotu; false a číselná nula jsou od null odlišné. Prázdný PATCH přesto mění čas a provádí commit.

Kind není součástí úpravy a nadbytečné pole se ignoruje. Vytvoření senzoru zahodí insulin_type, ale PATCH jej na senzoru neočišťuje. Výpočet senzorové výdrže se stále řídí kind. Smazání odstraní řádek i účtenky přes FK cascade; nemaže záznamy dávek.

## Transakce, selhání odpovědi a souběh

Řádkový zámek je výslovně použit u consume/restock. Běžná PATCH oprava množství stejný protokol nepoužívá. Dokumentace proto nepřenáší tvrzení o serializaci skladových pohybů automaticky na všechny možné souběžné operace. Lokální syntetické SQLite ověření kontroluje vlastníky, dotazy a výsledky; skutečný souběh PostgreSQL neprokazuje.

Create, PATCH, consume a restock nejprve ukládají změnu a potom pro inzulin načítají spotřebu a sestavují odpověď. Při následném selhání tedy může klient obdržet chybu, přestože sklad už změněný je. U consume/restock pokračujte se stejným platným klíčem. U vytvoření nejprve ověřte seznam: bez protokolu účtenek může nové založení vytvořit duplicitu. Replay vrací současný stav a současně přepočtenou výdrž; sám není uloženou kopií původní odpovědi.

Klíč platí v rámci jedné zásoby. Po Trim má mít 1–100 znaků; delší se ignoruje místo odmítnutí. Účtenka zaznamenává požadovaný přírůstek/odečet, nikoli rozdíl po ořezu. Při zásobě 9999,5 a doplnění 5 se uloží 10000 a účtenka amount=5. Její množství proto nelze bez dalšího sečíst jako přesnou změnu skladu.

## Důkaz výpočtů a omezení

[Matematická karta výdrže](../medicina/vydrz-zasob.md) odděluje typy, jmenovatele průměrů, jednotky, pořadí zaokrouhlení a neznámé hodnoty. Serverové dokumentační ověření má 109 úspěšných syntetických kontrol původního kódu, včetně vlastníků, prázdného seznamu, mezí, klíčů, konfliktů, cizích ID, rollbacku a selhání po commitu. Neproběhl síťový endpoint, skutečné přihlášení, migrace, změna zásob uživatele ani nový telefonní průchod.
