# Instalační kód prvního správce — reference funkcí

[Reference](../README.md) · [Provozní postup prvního správce](../../provoz/prvni-spravce-a-pozvanky.md#instalacni-kod) · [First-admin metoda](domacnost-pozvanky.md#symbol-08227180102a5112) · [Serverové zprávy registrace](registracni-brany.md) · [Start a seed](zivotni-cyklus.md#symbol-f28ce95d8011f7c4) · [API registrace](../../api/operace/auth.md#api-d814a93629a4afd0)

Jednorázový instalační kód (v kódu „setup token“) chrání vznik prvního správce na úplně prázdném serveru. Bez něj by se správcem stal kdokoli, kdo se na nový server zaregistruje jako první; `FIRST_ADMIN_EMAIL` pouze omezuje adresu a není tajemstvím. Kód vzniká při startu backendu, vypíše se jedinkrát do logu serveru a první účet vznikne jen tehdy, když ho žadatel zadá do pole `invite_code` (v telefonu **Kód pozvánky**).

**Platnost:** popisuje současný kód v repozitáři (větev run5, revize `b8523e44`, změna R3-8). Změna z commitu `d16c3fc7` je součástí backendu **1.53.0**, který byl podle evidence nasazení nasazen 1. 11. 2026 v 08:13 (revize `d42c5659`); dřívější nasazený backend **1.52.0** (`9c64f610`) ji neobsahoval. Obsahuje ji i backend **1.55.0** (`ca77f873d`, 10. 11. 20:21 a znovu 11. 11. 06:37), **1.55.1** (`d240ba394`, nasazen 12. 11. 2026 07:31) a **1.56.0** (`1dae80729`, nasazen 18. 11. 2026 09:33). Soubor `backend/services/setup_token_service.py` se od `b8523e44` do HEAD `069fd592f`, do `4d4e063ba` ani do `1dae80729` nezměnil. [Doložená vydání](../../zmeny/vydani.md#run5-nenasazeno).

## Životní cyklus kódu

Kód existuje jen v paměti běžícího procesu backendu, a to pouze jako otisk. Plaintext dostane jediný řádek logu a nikam se neukládá.

| Událost | Stav v procesu | Platí kód? |
|---|---|---|
| Start backendu, tabulka `users` je prázdná a `ADMIN_PASSWORD` je prázdné | nový otisk (`vytvor`) a jeden řádek logu `seed.first_admin_setup_token` | ano, poslední vypsaný |
| Start backendu, v `users` už je účet, nebo je `ADMIN_PASSWORD` nastavené | žádný otisk | kód nevzniká |
| Registrace bez kódu nebo se špatným kódem, veřejná i studijní registrace vypnuté | beze změny | ano, dál |
| Registrace bez platného kódu při zapnutém `ENABLE_REGISTRATION` | beze změny, ale vznikne běžný účet a server přestane být prázdný | formálně ano, prakticky ne — první správce už touto cestou nevznikne |
| Správný kód, ale heslo neprojde pravidly (422) nebo e-mail neodpovídá `FIRST_ADMIN_EMAIL` (403) | beze změny | ano, dál |
| Úspěšné založení správce | otisk zrušen (`zanikni`) až po commitu | ne |
| Restart backendu na stále prázdném serveru | nový otisk; starý neplatí | jen nově vypsaný |
| Účty za běhu smazané, server je znovu prázdný | žádný otisk | ne — server odpoví, že kód teď neplatí; nový vznikne restartem |

Neúspěšný pokus kód nespálí. Kód nelze odvolat ručně ani zjistit přes API; zneplatní ho vznik správce nebo restart backendu.

## Modul `backend/services/setup_token_service.py`

Modul nemá třídu ani databázovou tabulku. Sdílí abecedu, normalizaci a otisk s [pozvánkami domácnosti](domacnost-pozvanky.md#symbol-4f46eafb71a9effb): 16 znaků z abecedy bez `0/O/1/I/L` (31 znaků, přibližně 79 bitů náhody), zobrazených jako `XXXX-XXXX-XXXX-XXXX`. Otisk je deterministický SHA-256 normalizovaného kódu se serverovým pepperem `jwt_secret_key`.

Stav je globální proměnná jednoho procesu. Backend běží s `uvicorn --workers 1` (`docker/Dockerfile`). Při více procesech by každý proces při startu na prázdném serveru vypsal vlastní kód a registraci by přijal jen ten proces, jehož kód žadatel zadal; ostatní by odmítly. Chyba tedy vede k odmítnutí, nikdy k udělení role bez kódu.

<a id="symbol-f51286c2b3c7e3f5"></a>
### `_otisk`

**ID:** `SYMBOL-f51286c2b3c7e3f5` · **Zdroj:** `backend/services/setup_token_service.py:32`.

```python
_otisk: Optional[str] = None
```

**Účel:** Drží otisk jediného aktivního instalačního kódu tohoto procesu.

**Vstupy:** Nastavují ho pouze `vytvor` (nový otisk) a `zanikni` (None).

**Výsledek:** `None` znamená „žádný platný kód“; jinak 64 hex znaků otisku.

**Postup:** Deklarace na úrovni modulu; při importu má hodnotu `None`.

**Účinky:** Žádné samostatné; stav se ztrácí s koncem procesu.

**Chyby a meze:** Není persistovaný ani sdílený mezi procesy či instancemi. Restart vždy začíná bez kódu, dokud jej startup nevytvoří.

**Volající a návaznosti:** Čtou ho `je_aktivni` a `over`.

<a id="symbol-7acbf7f951584694"></a>
### `vytvor`

**ID:** `SYMBOL-7acbf7f951584694` · **Zdroj:** `backend/services/setup_token_service.py:35–40`.

```python
def vytvor() -> str:
```

**Účel:** Vytvoří nový instalační kód a nahradí jím případný předchozí.

**Vstupy:** Žádné parametry; implicitně kryptografický zdroj náhody a `jwt_secret_key` přes `otisk_kodu`.

**Výsledek:** Plaintext kód ve tvaru `XXXX-XXXX-XXXX-XXXX`. Je určen pouze pro jeden řádek logu.

**Postup:** `vygeneruj_kod()`, uložení `otisk_kodu(kod)` do `_otisk`, návrat plaintextu.

**Účinky:** Přepíše `_otisk`; starý kód tím přestane platit. Nic neloguje ani neukládá do DB.

**Chyby a meze:** Nekontroluje prázdnost serveru ani `ADMIN_PASSWORD`; tyto podmínky hlídá volající. Volání mimo start backendu by vytvořilo kód, který zná jen daný proces.

**Volající a návaznosti:** Jediný produkční volající je [`vypis_instalacni_kod`](#symbol-f98217f6154b0886).

<a id="symbol-86170ca24af89795"></a>
### `je_aktivni`

**ID:** `SYMBOL-86170ca24af89795` · **Zdroj:** `backend/services/setup_token_service.py:43–44`.

```python
def je_aktivni() -> bool:
```

**Účel:** Řekne, zda proces drží nějaký platný instalační kód.

**Vstupy:** Žádné; čte `_otisk`.

**Výsledek:** True, pokud otisk existuje.

**Postup:** `_otisk is not None`.

**Účinky:** Žádné.

**Chyby a meze:** Neříká, zda je server prázdný.

**Volající a návaznosti:** `AuthService.register_first_admin` jím po neúspěšném `over` odliší důvod `setup_token_neni_aktivni` (zpráva „kód teď neplatí“) od chybějícího či špatného kódu.

<a id="symbol-cf0a5696462199de"></a>
### `over`

**ID:** `SYMBOL-cf0a5696462199de` · **Zdroj:** `backend/services/setup_token_service.py:47–52`.

```python
def over(kod: Optional[str]) -> bool:
```

**Účel:** Ověří zadaný text proti aktivnímu instalačnímu kódu.

**Vstupy:** `kod` je surová hodnota `invite_code` z registrace, může být `None`. Velikost písmen, mezery a pomlčky nevadí, protože se před otiskem normalizuje.

**Výsledek:** True jen při aktivním kódu a shodě otisku; jinak False.

**Postup:** Načte `_otisk` do lokální proměnné. Při `None` nebo při prázdné normalizované hodnotě vrátí False. Jinak porovná uložený otisk s `otisk_kodu(kod)` přes `hmac.compare_digest`.

**Účinky:** Žádné; kód nespálí a nic neloguje.

**Chyby a meze:** Neplatný pokus nemá vlastní počítadlo. Proti hádání chrání délka kódu a registrační limit 5 požadavků za minutu na IP. Normalizace převádí na velká písmena i Unicode alfanumerické znaky; shoda ale stále vyžaduje znalost správného kódu.

**Volající a návaznosti:** `AuthService.register_first_admin` jako první kontrolu na prázdném serveru, ještě před pravidly hesla.

<a id="symbol-c2ca85006c95e2da"></a>
### `zanikni`

**ID:** `SYMBOL-c2ca85006c95e2da` · **Zdroj:** `backend/services/setup_token_service.py:55–58`.

```python
def zanikni() -> None:
```

**Účel:** Trvale zneplatní kód v tomto procesu.

**Vstupy:** Žádné.

**Výsledek:** None; `_otisk` je potom `None`.

**Postup:** Nastaví globální `_otisk = None`.

**Účinky:** Další `over` vrátí False a `je_aktivni` False.

**Chyby a meze:** Nová hodnota vznikne jen dalším `vytvor`, tedy restartem backendu na prázdném serveru.

**Volající a návaznosti:** `AuthService.register_first_admin` po úspěšném commitu správce. Projektové testy jej volají pro úklid stavu.

## Výpis kódu při startu

<a id="symbol-f98217f6154b0886"></a>
### `vypis_instalacni_kod`

**ID:** `SYMBOL-f98217f6154b0886` · **Zdroj:** `backend/seed.py:57–79`.

```python
def vypis_instalacni_kod() -> None:
```

**Účel:** Na prázdném serveru bez seed správce vytvoří instalační kód a jedenkrát jej oznámí provozovateli v logu.

**Vstupy:** Žádné parametry. Volá se jen tehdy, když [`run_seed_if_empty`](zivotni-cyklus.md#symbol-f28ce95d8011f7c4) nenašel žádného uživatele a `admin_seed_vypnut()` je pravdivé.

**Výsledek:** None.

**Postup:** Líně importuje `setup_token_service`, zavolá `vytvor()` a zapíše `logger.warning` s událostí `seed.first_admin_setup_token`, polem `setup_kod` s plaintext kódem a polem `vysvetleni` s návodem v ASCII češtině.

**Účinky:** Nový otisk v paměti procesu a jeden řádek logu. V produkčním logování jde o JSON řádek na standardním výstupu kontejneru. Řádek nemá chybový příznak, takže jej serverová telemetrie chyb do `app_error_log` nepřebírá. Do HTTP odpovědí ani do souboru se kód nezapisuje.

**Chyby a meze:** Kód je vidět každému, kdo smí číst logy kontejneru. Řádek zůstává v logu i po použití, ale tehdy už neplatí. Po restartu v logu mohou zůstat i starší řádky z předchozích startů; platí jen ten poslední. Ruční `python seed.py` volá přímo `_seed`, ne tuto funkci, a kód nevypisuje.

**Volající a návaznosti:** `run_seed_if_empty` ve startu backendu pod migračním zámkem, po uzavření seed relace.

**Čas a životní cyklus:** Jednou za start procesu na prázdném serveru s prázdným `ADMIN_PASSWORD`.

## Bezpečnost a doporučení pro správce

- S kódem zacházejte jako s heslem, dokud nevznikne správce. Nevkládejte řádek logu do chatu, tiketu ani e-mailu.
- Server do internetu pouštějte až po založení správce. Kód brání převzetí role, ale neřeší jiné riziko otevřeného nového serveru.
- `ENABLE_REGISTRATION` i `STUDY_MODE` nechte vypnuté, dokud správce nevznikne. Ve studijním režimu se žádost bez platného kódu předá studijní registraci a server místo vysvětlení o instalačním kódu odpoví větou o zvacím kódu. Při zapnuté veřejné registraci se požadavek bez kódu nebo se špatným kódem vyřídí jako běžná registrace. Vznikne běžný účet, server přestane být prázdný a cesta k prvnímu správci se tím uzavře.
- `FIRST_ADMIN_EMAIL` doplňuje kód: když je nastavené, musí sedět kód i adresa.
- Zneplatnění: vytvořením správce, nebo restartem backendu, po kterém platí jen nově vypsaný kód.

## Příklady (NOT_EXECUTED)

Ruční odvození ze zdroje, nebylo spuštěno. Kód `ABCD-EFGH-JKMN-PQRS` je vymyšlený.

| Aktivní kód | Vstup `over(kod)` | Očekávaný výsledek |
|---|---|---|
| `ABCD-EFGH-JKMN-PQRS` | `"abcd efgh jkmn pqrs"` | True — malá písmena a mezery normalizace odstraní |
| `ABCD-EFGH-JKMN-PQRS` | `"ABCDEFGHJKMNPQRS"` | True — pomlčky nejsou podmínkou |
| `ABCD-EFGH-JKMN-PQRS` | `"ABCD-EFGH-JKMN-PQRT"` | False |
| `ABCD-EFGH-JKMN-PQRS` | `None`, `""` nebo `"----"` | False — po normalizaci prázdné |
| žádný (`_otisk` je None) | jakýkoli text | False |

## Omezení důkazu

Popis vychází ze statického čtení celého modulu a volajících na revizi `b8523e44`; zdrojové otisky a rozsahy jsou v pracovní evidenci. Aplikace, testy, databáze, HTTP ani skutečný start nebyly spuštěny. Projekt k R3-8 uvádí vlastní testy (14 jednotkových a 5 databázových) a běh celé sady ve Zkušebně; jde o převzaté projektové tvrzení, ne o běh dokumentátora.
