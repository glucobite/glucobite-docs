# Jak číst testy schránky, profilu a výmazu účtu

Tato příručka je pro vývojáře nebo správce, který potřebuje zjistit, co současný test skutečně kontroluje. Doplňuje [společnou příručku testování darování a historie](testy-darovani-a-historie.md). Všechna zde uvedená očekávání byla odvozena ze zdroje. **Aktuální testy nebyly provedeny.** Očekávaná odpověď není zaznamenaná skutečná odpověď serveru.

Změněný celek má pět souborů a 172 vlastních syntaktických jednotek: 104 testových funkcí a 68 pomocných funkcí, tříd, fixtures či callbacků. Zachovává 69 dřívějších identit a přidává 103 lokálně navržených identit. Sedm nezměněných souborů předchozího přijatého celku zůstává odděleně v [rozcestníku](../reference/backend/testy-f9/README.md). Parametrizace může vytvořit několik případů nebo žádný; počty definic nejsou počty zelených testů.

## Začněte otázkou, kterou potřebujete doložit

| Otázka | Vhodný zdroj a druh kontroly | Co ještě potřebuje samostatný důkaz |
|---|---|---|
| Je adresa přijímače syntakticky přijatelná? | F9s, parametrizace adresy HTTPS a HTTP smyčky. | Dostupnost, TLS, oprávnění a skutečný upload. |
| Jak se převádí chyba přijímače? | F9s, MockTransport a vybrané stavy nebo výjimky. | Chování reálného přijímače a jiné odpovědi. |
| Co se smaže po odeslání? | F9s, ruční send nad připraveným fake AGE balíčkem. | Platný ciphertext, skutečné vyzvednutí a výmaz importovaných dat. |
| Jak se propíše ICR nebo alarm do historie? | K9 a K-F9-2: přímý ORM hook; samostatně API/DB testy. | Skutečný commit a úplnost všech sledovaných polí. |
| Co je v body/subject? | F9s, syntetický model, jednotlivá očekávání a JSON schémata. | Správný SQL výběr všech zdrojů a přijetí importerem. |
| Jak se projeví cyklus a kontakt? | Přímé projekce, modelová validace, náhled nebo samostatný API scénář. | Výslovný souhlas ve všech cestách; každá kontrola má jinou hranici. |
| Je souhlas skutečně vynucen? | Testy fail-closed s náhradou služby; scanner jen hledá text. | Dosažitelnost všech produkčních větví a současný provozní stav. |
| Byl účet opravdu vymazán? | Přímý hard_delete scénář s fixture DB má konkrétní assertions. | Step-up endpoint, všechny soubory a vzdálené kopie výzkumníka. |

## Postup od názvu testu k jeho skutečnému významu

1. V [referenci F9s](../reference/backend/testy-f9/f9s-schranka-2026-10-25.md) vyhledejte konkrétní název. U starších čtyř modulů použijte [rozcestník](../reference/backend/testy-f9/README.md). Karta má zdrojové řádky, čistý prototyp, dekorátory, osm vysvětlených částí a oba otisky. Tím určíte, ke kterému přesnému zdroji se výklad vztahuje.
2. Přečtěte vstupy a přípravu. `monkeypatch` dočasně vymění atribut; `MockTransport` obslouží požadavek v paměti; `_SF` vrací stále stejnou fixture relaci. Žádný z těchto pojmů sám neznamená připojení ke skutečné schránce.
3. Rozlište volané tělo od názvu. Test `profil_put_get` v první funkci provádí jen PUT. Test s „balíčkem cyklu“ volá jen `nahled`. Test „pásma při zapnutí“ volá přímo `zmraz_pasma`. Tyto části mají smysl, ale nepotvrzují celý širší tok naznačený názvem.
4. Vyhledejte vlastní assertions a očekávané výjimky. Například kontrola existence klíče není kontrola jeho hodnoty; kontrola `None` je jiná než vynechaný klíč; `pytest.raises(Exception)` nerozlišuje konkrétní příčinu chyby.
5. Přečtěte meze a vedlejší účinky. Teprve společně ukazují, jak silné tvrzení lze z očekávaného úspěchu odvodit. Níže uvedené konkrétní meze jsou součástí aktuálního popisu, nikoli známé výsledky selhání.
6. Při budoucím oprávněném ověření použijte samostatně připravené postradatelné prostředí podle [společných předpokladů](testy-darovani-a-historie.md#nejdříve-rozumět-společnému-testovému-prostředí). Tato dokumentace nic takového nepřipravovala. Ani výběr `not db` nezaručuje bezpečný sběr modulů; importy a společné fixtures mají vlastní účinky.
7. Nový výsledek by musel uvést přesný SHA, prostředí, skutečně provedené případy, chyby a skip. Zdrojově přečtené očekávání ponechte jako NEPROVEDENO, dokud takový důkaz neexistuje. Při chybě nelze za úspěch prohlásit starší výsledek jiných bajtů.

## Co znamená falešná schránka

`_FalesnaSchranka` ukládá objekty do Python dict. PUT na datový nebo odvolací prefix uloží bajty a mazací hash; opakovaný klíč vrátí exists. DELETE porovná hash dodaného tokenu a odstraní položku nebo vrátí 404. Zaznamenané requesty slouží assertions. Nejde o skutečný Worker, R2, správní autentizaci, kvóty ani výzkumný importer.

Část scénářů zapisuje `AGE`, což je pouze vymyšlená hlavička s nulovými bajty. Příprava rovnou vloží DB řádek `ready`, uloží tyto bajty a náhled a přečte seznam balíčků. Obchází skutečný builder a zapnutí. Takový test může specifikovat přechod `ready` → `sent`, čas odeslání, opakování `already_sent`, chybový důvod nebo úklid outboxu. Nepotvrzuje dešifrovatelnost nebo doručení výzkumníkovi.

Samostatný scénář nazvaný „skutečný balíček“ by při vykonání skutečně vytvořil dočasnou pyrage identitu, použil builder a dešifroval jeho výstup. I on používá paměťový MockTransport. Zde se klíč negeneroval, šifrování nevolalo a nic neodesílalo. Testový klíč se nesmí zaměnit za provozní příjemcovský klíč.

`sent` znamená jinou hranici než `ready`, náhled nebo ruční download. Úklid místních souborů a potvrzení fake PUT neprokazují, že si obsah výzkumník vyzvedl. Neslibují ani opětovnou možnost ready-only stažení po odeslání. Produktový tok a jeho současné meze vysvětluje [technika darování](../technika/darovani-dat-backend.md).

## Verze souhlasu a tři různé intervaly

Testy katalogu od `4d7f4258e` (RUN10, 13. 11. 2026; nasazené 16. 11. 2026, je i v backendu 1.56.6 a v nasazeném backendu 1.56.11 z 8. 12. 2026) vyžadují vlastní `data_donation` verze 7 a vlastní `data_donation_cycle` verze 6. Backend 1.55.1 (nasazený 12. 11. 2026) měl katalog s verzí 6 u `data_donation`; `data_donation_cycle` tam vlastní verzi neměl a dědil globální 5. Starší konstantní `ENABLE` a několik příprav scénářů nadále explicitně používají souhlas 5 a interval 7. Není to důkaz, že server s aktivní verzí 6 (backend 1.55.1) nebo 7 (backendy nasazené od 16. 11. 2026, včetně backendu 1.56.11 nasazeného 8. 12. 2026) grant 5 přijme.

`ConsentService.grant` při existující aktivní verzi v DB porovnává klientovu verzi a může odlišnou odmítnout. Bez aktivní definice přijme klientovu hodnotu po kontrole dostupného textu. `has_consent` zase posuzuje granted a případné zastavení po lhůtě. Testové předpoklady musí tyto odlišné kontroly respektovat; samotný starý fixture literal je nesjednocuje.

Test denního defaultu porovnává tři Pydantic modely a očekává 1. Nevypovídá o starším DB `server_default=7`, explicitně uloženém intervalu 7 ani skutečné konfiguraci. Hodinový tik monitoru je ještě jiná veličina: vrací počet postavených balíčků, kdežto počet odeslaných pouze loguje. Náhrada senderu vracející 2 proto neprokazuje návrat tiku 2 ani každodenní doručení.

## Kontakt, domácnost a demografie

Přímý `_soubory(contact_email=..., household_id=...)` kontroluje tvar výsledných meta/manifest, ale obchází nastavení a souhlas uživatele. Modelová validace emailu kontroluje trim a několik nepřijatých hodnot, nikoli doručitelnost nebo vlastnictví adresy. Samostatný PUT test ověřuje zapnutí kontaktu, zachování při vynechání a odstranění při explicitním false. V tomtéž těle se však `share_household` na false nepřepíná. Nelze z něj odvodit správnost každé mobilní cesty nastavení.

Textová kontrola `secrets.token_hex(16)` a dva postupné návraty stejného household ID neprokazují chování při závodu současných relací ani obecnou nemožnost propojení domácnosti. Testové hodnoty nejsou skutečný kontakt osoby.

Pásma věku a délky diabetu i omezená přesnost výšky jsou výzkumná reprezentace. Testy používají konkrétní syntetické kalendáře a vstupy; nejde o klinický výpočet léčby. Pásma délky nejsou všude pětiletá. `spocti_pasma` v modelovém příkladu vrací věk `35-39` a délku `10-19` podle původního referenčního dne, nikoli podle posunutého kalendáře.

Subject projekce s přímo nastavenou kategorií `cycle` neprokazuje grant v DB. Samostatný fail-closed scénář kontroluje chybu náhradní služby a náhledový scénář porovnává chování bez a s grantem cyklu. Není to šifrovaný balíček. V profile API explicitní `pregnancy_status=null` u `male` neprokazuje, že server sám tutéž změnu provede při vynechaném klíči.

Test `body.json` a `subject.json` kontroluje konkrétní counts, manifest, tombstone a schémata. Není testem celého SQL výběru, pořadí `updated_at` proti `measured_at` ani všech druhů osobních údajů. Hledání známé poznámky nevylučuje identifikující název jídla nebo jiný nepokrytý údaj. Pseudonymizované údaje zůstávají odlišné od anonymních.

## Historie, migrace a výmaz

Přímý K9 hook nad Session bez enginu vytváří čekající history objekty. Příklady s URL a UX klíči kontrolují, že se do historie nedostanou, zatímco povolený alarm nebo jednotka ano. Kontrola názvů allowlistu pomocí zakázaných podřetězců není úplná analýza hodnot všech povolených polí.

Migrační scénáře buď čtou text, nebo by při běhu načetly modul přes loader. To není skutečný upgrade databáze. „Jediná hlava“ kontroluje konkrétní přímé dědice; shoda quoted názvů sloupců v 0105 + 0106 neprokazuje jejich typy, nullable, indexy nebo nasazené schéma. Backfill tělo vytváří jeden změněný profil, i když docstring mluví o dvou.

Náhrada, které selže `begin_nested`, specifikuje tři neznámé hodnoty stavu darování. Nevolá samotný výmaz účtu. Jiný scénář volá přímo `hard_delete` a kontroluje konkrétní počty a shrnutí darování. Nevykonává HTTP ověření hesla a potvrzení úkonu a neprokazuje smazání již importovaných dat výzkumníka. Úklid souborů, transakce a vzdálená revokace jsou samostatné hranice.

## Textové pojistky mají užší význam než běh služby

Souhlasový scanner hledá názvy včetně komentářů. Dnešních osm True položek dává prázdnou False parametrizaci a okamžitý návrat globálního zámku; tím se nezjišťuje dnešní hodnota prostředí. Skryté adresáře se filtrují jen na první úrovni.

Obdobně test zákazu `httpx` v exportéru není zákaz všech síťových knihoven. Kontrola AST logování vybírá přímá `logger.attr` volání a některé keyword argumenty; poziční argumenty, aliasy a jiné loggery může minout. Kontroly dvou přesných vět právního podkladu, dokumentů k darování a deklarované jazykové varianty nejsou právním schválením ani potvrzením zobrazení konkrétní osobě. Od RUN10 (13. 11. 2026) testy dokumentů hlídají opak dřívějšího stavu: testy F9s vyžadují verzi 0.3.0-2026-11-13 a text bez označení NÁVRH/DRAFT; test F0 (`test_f0_darovani_navrh_spravce_z_konfigurace_2026_11_03.py`, zatím bez vlastní karty) navíc v názvech i textech vylučuje zástupné „[doplní se]“, poznámky pro advokáta a ikonu otazníku. Testy F9s i F0 nejdřív vyžadovaly stav dodávaných textů `draft`; commit `7507213ed` (backend 1.56.7) texty přepnul na `approved` a ve všech čtyřech dotčených asercích (tři v F9s, jedna v F0) testy teď vyžadují `approved`.

## Jak poznat skutečný stav dokumentace

Referenční karta vždy označuje aktuální SHA a NEPROVEDENO. Historické tvrzení z commitu patří do pracovní časové osy. Přítomný zdroj, úspěšné sestavení, nasazení a instalace jsou různé události; jejich poslední doložený stav vede jediný [přehled vydání](../zmeny/vydani.md). Tato příručka nepřidává nový provozní důkaz.
