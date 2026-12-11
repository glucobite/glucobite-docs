# Co skutečně ověřují starší testy matice verzí

[Vývoj](README.md) · [Významová reference](../reference/testy/starsi-matice.md) · [Pravidla verzí dohledu](../technika/dohled-verze.md) · [Aktuální matice](../reference/dohled/matice-verzi.md)

Vlastník: vývoj dohledu. Stav: přezkum současného zdroje z18. října 2026, bez spuštění původních pytest sad. Patnáct celých modulů obsahuje 88 vlastních definic včetně helperů a callbacků. Starší datum v názvu souboru označuje původ scénáře; podmínky testu se od té doby měnily. Dnešní podporu a omezení proto určují [aktuální pravidla](../technika/dohled-verze.md), nikoli samotný název testu.

## Historická čísla a skutečné asserty

Testy B6–B8, nočního auditu, korekčního UI a U2–U6-F2 chrání zachované řádky a poznámky o dřívějších vydáních. Název „APK je aktuální“ zpravidla znamená: dnešní zdrojová verze není nižší než tehdejší vydání, historický řádek existuje a sám proti sobě nevyžaduje aktualizaci. Některé testy ani nekontrolují řádkový verdikt. Jiné dnes výslovně připouštějí ok, older_ok i known_issue. Například `test_apk_1_23_0_zustava_ok_2026_10_02` požaduje právě tuto trojici, nikoli pouze ok.

Stejně tak „backend beze změny“ v několika testech znamená dolní mez čísla a zachování řádku ok. Neprovádí se porovnání zdrojových souborů. Přítomnost textů „BEZ migrace“, „alarmy fungují“, kontrastu nebo dávkových mezí v poznámce není vykonáním migrace, alarmu, měřením barev ani nezávislým ověřením výpočtu.

| Skupina | Co přezkoumané testy kontrolují | Hlavní omezení |
|---|---|---|
| B6 | Widget1.28.0 jako known_issue, doporučení 1.28.1, historické APK1.19/1.20 a backend 1.34.0 | Neověřuje paměť ani nasazení hodinek |
| B7 a B8 | Zachování poznámek 1.20–1.22, backend 1.34.1/1.35.0, zákaz několika doslovných starých pokynů | Jiné formulace doporučení nejsou jazykově vyhodnoceny |
| Noc 2./3. října a korekční UX | Metadata1.23.x/1.24.0, stropy uvedené textem, migrační a dry-run poznámky | Žádný výpočet, skript nebo mobilní render |
| U2, U2-F1, U3, U4 | Historické změny nabídek a textů,1.25.0–1.27.0, dolní meze dohledu/backendu | Výběr symbolů nemění současný verdikt známé závady |
| U5, U6 a U6-F2 | Historická metadata asistenta, fotek a textů karty 1.28.0–1.29.1 | Neprokazuje aktuální službu ChatGPT, přenos fotky ani kontrast UI |
| B7: nejnovější APK | Parser obálky, jeden HTML řádek a jeden řízený cyklus hlídače | Fixture/fake API; není živé sledování serveru ani doručení webhooku |
| Text známé závady | Rozdíl formulace known_issue a syntetického older_ok | Nevydaná testová 0.9.9, žádná reálná distribuce APK |

Podmínka, že poznámka obsahuje staré doporučení, nevylučuje přítomnost novějšího doporučení vedle něj. V aktuálním návodu se proto starý testový cíl nepřebírá jako doporučená instalace. Všechny konkrétní symboly mají vlastní kartu v [referenci](../reference/testy/starsi-matice.md).

## Stará platformní data nemusejí skrýt číslo APK

B7 test připravuje čtyři obálky se stavy ok, degraded, stale a unknown. Pokud obsahují platný backend.latest_app_version a nemají chybu přenosu, parser má číslo vrátit. Samostatné případy požadují None při error_code, chybějícím poli nebo pouhých mezerách. Jde o rozlišení souhrnného stavu platformy a přítomnosti konkrétního údaje.

UI případ používá testovacího administrátorského klienta a fake_api. Kontroluje status 200 a úsek vráceného HTML mezi dvěma textovými oddělovači. Test hlídače zachytává payloady do seznamu, má pevné hodiny a připravené odpovědi. Prokazoval by tak vyvolání určité větve v tomto nosiči, nikoli doručení na skutečné zařízení. Při tvorbě dokumentace nebyl ani tento původní test vykonán; jde o popis jeho obsahu.

## Proč je older_ok v testu syntetický

Aktuální matice nemá žádný reálný řádek older_ok. Fixture importovaná ze souboru `test_stara_apk_poplach_2026_09_24.py` proto dočasně přidává 0.9.9 pomocí monkeypatch. To umožňuje zachovat test větve „funguje jen s omezeními“, aniž by se změnila aplikační matice. Vedle toho se známá závada vybírá z reálné matice podle prvního odpovídajícího řádku.

Komentář, že všechny vydané APK pod 1.32.0 mají known_issue, je širší než skutečný slovník: pět starších řádků stále má ok. Toto omezení již popisuje [současná matice](../reference/dohled/matice-verzi.md). Synthetic older_ok řeší absenci tohoto konkrétního stavu; neprokazuje známou závadu každé historické APK.

## Co tato kapitola nepřidává

Nevznikl nový výsledek pytest, měření telefonu, aktualizace infrastruktury ani zpráva do HA. Zdrojové testy normálně importují aplikaci a některé i conftest; zde byly pouze čteny. Dvě navazující celé sady poplachů a starší APK jsou popsány v [samostatné kapitole](testy-poplachu-dohledu.md), včetně dříve jen importovaných helperů. Rozsáhlý modul dohled_v5 je nyní celý popsán v [kapitole V5](testy-dohledu-v5.md). [Evidence provedených kontrol](overeni-dokumentace.md) vede skutečné běhy odděleně.
