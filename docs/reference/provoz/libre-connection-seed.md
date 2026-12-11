# LibreConnection: pomocný seed a ověření výběru pacienta

**Vlastník oblasti:** backend / provozní integrace Libre. **Stav ověření:** pouze četba zdroje, `NOT_EXECUTED`; dokumentovaný zdrojový stav k 6. listopadu 2026.

Skript `backend/scripts/seed_libre_connection.py` propojuje přípravu vstupů, volitelné ověření přes poller a podmíněné vložení nebo aktualizaci `LibreConnection`. Tato reference vysvětluje řídicí tok zdroje; není pokynem skript spustit ani dokladem přihlášení, šifrování či uloženého spojení.

**Zdrojová hranice:** úplná prostá četba 213 řádků, SHA-256 `c6035ad6d6b68c42fa318ae2eab52e2403e0de5b8b279134df05c8b5251a5d4f`, dne 6. 11. 2026. Komentáře, docstringy a soukromé hodnoty zůstaly neprůhledné. Implementace importovaných modelů, databáze, nastavení, polleru a klienta nebyly součástí této četby.

Dvě vstupní čtečky a čtečka hesla patří k diagnostickým nástrojům a samostatnou kartu v této dokumentaci nemají. Jejich přehled je v [technické kapitole](../../technika/diagnosticke-parametry-a-libre-seed.md). Zde se tyto CFG položky nepřepisují. [Serverová reference Libre](../backend/libre-server.md) je navazující kontext, nikoli nově schválená implementace importovaných volání.

<a id="local-pymodule-backend-scripts-seed-libre-connection-py"></a>

## Modul a životní cyklus

**Identita:** `LOCAL:PYMODULE:backend/scripts/seed_libre_connection.py`, původ `moduly-python.json#/414`. Jde o existující lokální discovery klíč, nikoli nový kanonický symbol. Rozsah současného modulu je 1–213.

Top-level část importuje závislosti a přes `pkgutil.iter_modules(_models_pkg.__path__)` postupně importuje nalezené moduly balíku `models`. Tento registrační průchod proběhne před definicemi a před voláním `main`. Import souboru tedy není bez vedlejších účinků; ani žádost o nápovědu neobchází importy. Jejich skutečné účinky nebyly posouzeny. Vlastní vstupní bod se volá pouze pod podmínkou `__name__ == "__main__"` na řádcích 212–213.

Modul sám neurčuje záruky klienta, šifry nebo databázové transakce. Nastavení a importy mohou selhat ještě před parserem. Vlastní kód nepřidává celomodulový záchyt těchto chyb, zámek ani opakování operace.

### Režimy a účinky

| Větev | Co deklaruje vlastní řídicí tok |
|---|---|
| Chybí pravdivý šifrovací klíč | Úvodní výpis a návrat před otevřením session. Hodnota klíče zde není uvedena ani čtena. |
| `verify=True` | Uvnitř session sestaví poller a volá `_verify`. To deklaruje klientská volání i bez `--apply`. |
| `verify=False` | Ověření přeskočí; ponechá dodaný region a identifikátor. Nejde o doklad platnosti údajů. |
| `apply=False` | Po případném ověření vypíše diagnostiku a vrátí se bez vlastní větve upsert/commit. Není to záruka absence síťových volání či práce session. |
| `apply=True` | Po předchozích branách šifruje vstupy přes poller, načte existující spojení a provede větev aktualizace nebo vložení, poté čeká na commit. |

<a id="symbol-f9e8abc45141b5b1"></a>

## `PatientChoiceNeeded`

**Umístění / identita:** řádky 70–79, `SYMBOL-f9e8abc45141b5b1`. Vlastní výjimka dědí z `Exception`; nepřidává metody kromě konstruktoru níže. Nese důvod a přehled možností pro větev výběru pacienta. Vytváří ji `_choose_connection`, zachytává ji `_run` při ověření.

Přehled může obsahovat citlivé informace. Reference neuvádí jeho hodnoty ani skutečný výpis. Třída sama obsah nevaliduje, nesanitizuje a nevytváří kopii seznamu. Nemá vlastní souborové, síťové ani databázové účinky.

<a id="symbol-8d7bf60124975510"></a>

### `PatientChoiceNeeded.__init__`

**Umístění / identita:** řádky 76–79, `SYMBOL-8d7bf60124975510`. Ručně popsané rozhraní: `__init__(self, reason: str, patients: list[dict])`, implicitní návrat `None`.

Konstruktor předá `reason` předkovi a uloží jej do `self.reason`; `self.patients` odkazuje na původní předaný seznam. Pozdější změna téhož seznamu se tedy neodděluje kopií. Další převod, kontrola typů nebo vlastní záchyt chyb zde nejsou. Volajícím jsou dvě chybové větve `_choose_connection`.

<a id="symbol-3a6f7db4b2f7bbd7"></a>

## `_choose_connection`

**Umístění / identita:** řádky 82–100, `SYMBOL-3a6f7db4b2f7bbd7`. Rozhraní: `_choose_connection(raw_connections: object, patient_id: str | None) -> dict`.

Nejprve zavolá importované `_as_connection_list`, ponechá jen položky typu `dict` a přes `_patients_summary` vytvoří přehled. Tyto importované implementace nebyly čteny. Přehled se sestaví i před výběrem explicitně požadovaného pacienta.

- Je-li `patient_id is not None`, převede požadavek přes `str` a vrátí první slovník, pro který `_patient_id_of(c)` odpovídá tomuto řetězci. Prázdný řetězec není totéž co `None`. Bez shody vyvolá `PatientChoiceNeeded` s důvodem `patient_not_found` a přehledem.
- Bez explicitního ID kontroluje počet položek přehledu, nikoli přímo počet slovníků spojení. Při `len(patients) > 1` vyvolá důvod `multiple_patients`.
- Jinak vrátí první slovník spojení; při prázdném seznamu vrátí `{}`. Samotný tento návrat nezaručuje použitelné ID nebo aktivní senzor.

Funkce sama nic neukládá a nepřihlašuje se. Nemění vybraný slovník; vrací existující objekt, nikoli jeho kopii. Chyby normalizace, tvorby přehledu či extrakce ID nechává propagovat. Volá ji `_verify`.

<a id="symbol-37fcd59213b0f8e8"></a>

## `_verify`

**Umístění / identita:** řádky 103–114, `SYMBOL-37fcd59213b0f8e8`. Rozhraní: `async _verify(poller: LibreLinkUpPoller, email: str, password: str, region: str, patient_id: str | None = None)`. Návrat není anotovaný; vlastní kód vrací čtveřici vybraného ID, aktivity, informace a hostitele session. Přesné typy výsledků importovaných metod zde nejsou nově doloženy.

V kontextu `httpx.AsyncClient(timeout=_HTTP_TIMEOUT)` nejprve čeká na `poller._login`, potom na `poller._get_connections`. Klientský kontext ukončí **před** lokálním výběrem spojení. Následují `_choose_connection`, `_patient_id_of` a `poller._sensor_active` s právě získaným časem UTC. Nakonec přečte `sess.host` a sestaví návratovou čtveřici.

Metoda nevkládá vlastní databázový záznam. Nezachytává chyby přihlášení, načtení, uzavření klienta, výběru ani interpretace výsledku; předává je volajícímu `_run`. Deklarace volání není dokladem skutečného připojení, platných údajů či korektní interpretace senzoru.

<a id="symbol-800a9b16127ff949"></a>

## `_run`

**Umístění / identita:** řádky 117–185, `SYMBOL-800a9b16127ff949`. Rozhraní: `async _run(user_id: int, email: str, password: str, region: str, apply: bool, verify: bool, patient_id: str | None = None) -> None`.

Po úvodní diagnostice přečte `settings.cred_encryption_key`. Falsy výsledek vede k diagnostice a návratu. Jinak vstoupí do jedné `AsyncSessionLocal()` a vytvoří `LibreLinkUpPoller(db, key)`. Vlastní kód neověřuje existenci uživatele, kladnost ID, formát adresy ani povolené regiony; skutečné hodnoty vstupů a nastavení zde nejsou zpřístupněny.

Je-li požadováno ověření, čeká na `_verify` v samostatném `try`. U `PatientChoiceNeeded` rozliší důvod `patient_not_found` od ostatních, vypíše příslušnou diagnostiku a položky přehledu, potom se vrátí. Ostatní `Exception` z tohoto bloku také převede na diagnostiku a návrat. Tento záchyt nezahrnuje všechny ostatní části `_run`.

Po úspěšném ověření použije jako region pravdivý vrácený hostitel, jinak původní region. Vypíše výsledek výběru a aktivity. Neaktivita vede k další diagnostice, **nebrání** následující větvi uložení. Bez ověření zůstanou region i ID od volajícího. Při `apply=False` se nyní vrátí.

### Aktualizace a vložení

Při `apply=True` volá postupně `poller._encrypt(email)`, `poller._encrypt(password)` a čeká na `poller._get_connection(user_id)`.

- Pravdivý existující objekt: nahradí `enc_email`, `enc_password` a `region`. `patient_id` nahradí jen tehdy, je-li nové ID pravdivé; `None` ani prázdný řetězec zde staré ID nemažou. Nastaví `is_active=True` a aktuální `updated_at` v UTC. Označení akce je `UPDATE`.
- Jinak: přidá `LibreConnection` s uživatelem, oběma vrácenými šifrovanými vstupy, regionem, dodaným `patient_id` a `is_active=True`. Při vložení se `patient_id` předá i při `None` nebo jiné falsy hodnotě. Označení akce je `INSERT`.

Potom čeká na `db.commit()` a teprve po jeho úspěšném návratu vypíše závěrečnou diagnostiku. Ta sama není nezávislým dokladem uloženého spojení. Chyby šifrování, vyhledání, změn objektu, přidání, commitu nebo výpisu mimo ověřovací blok nejsou zde zachyceny. Není tu explicitní rollback, vlastní retry ani zámek; ukončení session a transakční záruky závisí na nepřečtené implementaci kontextu. Úspěšný commit a následné selhání výpisu se v pořadí kódu navzájem nevylučují.

Volajícím je `main`. `apply=False` není bezpodmínečný čistě lokální náhled: session a případné ověřovací volání vznikají před touto branou. Ani deaktivované ověření neslibuje správnost následné persistence či šifry.

<a id="symbol-ae1e2ce4105df208"></a>

## `main`

**Umístění / identita:** řádky 188–209, `SYMBOL-ae1e2ce4105df208`. Rozhraní: `main() -> None`; procesní argumenty předává do `argparse`, poté volá `asyncio.run`.

| Volba | Vlastní zpracování |
|---|---|
| `--email`, `--password` | Defaulty jsou ze dvou existujících čteček prostředí. Hodnoty se zde nečtou a nepředkládají jako příklad. |
| `--user` | Převod `int`; zdrojový číselný default zůstává neprůhledný. |
| `--region` | Řetězec; zdrojový default zůstává neprůhledný. |
| `--apply` | `store_true`; bez volby není zapnuta vlastní větev zápisu. |
| `--no-verify` | `dest="verify"`, `store_false`; společný default parseru nastavuje `verify=True`. |
| `--patient-id` | `dest="patient_id"`, default `None`. |

Po `parse_args()` odmítne chybějící nebo falsy email či heslo přes `ap.error`. Nekontroluje zde jejich formát ani neprovádí `strip`; whitespace-only vstup vlastní branou projde. Chyby konverze, nápovědu a ukončení parseru deleguje na `argparse`. Pak předá `_run` uživatele, email, heslo, region a oba příznaky v deklarovaném pořadí, doplněné o ID pacienta. Další chyby `asyncio.run` nebo nezachycené chyby korutiny nemají v `main` vlastní handler.

## Ručně odvozené příklady — NOT_EXECUTED

Bez explicitního ID může více položek přehledu vyvolat výběrovou chybu ještě před větví zápisu. U existujícího spojení falsy nové ID nezmění původní vazbu; při vložení se stejný vstup předá konstruktoru. Neaktivní výsledek ověření sám nezastaví `apply=True`. Tyto příklady vysvětlují větve zdroje, nebyly provedeny nad klientem, účtem, klíčem ani databází.

Starý celosouborový descriptor má stejný fyzický hash jako tato četba. To samo neobnovuje historické per-ID signatury, AST, komentáře nebo runtime výsledky. Reference zachovává existující identity a nevytváří kanonický alias ani automatický zápočet pokrytí.
