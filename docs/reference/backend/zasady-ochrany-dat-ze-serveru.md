# Zásady ochrany osobních údajů ze serveru: endpoint, služba a texty

[Reference](../README.md) · [Mobilní klient a dialog zásad](../mobile/zasady-ochrany-dat.md) · [Testy endpointu](../testy/backend-zasady-ze-serveru-a-oura-oauth-limity.md) · [Kontakt a veřejné adresy](kontakt-a-adresy.md)

Od commitu `ff281cb91` (17. 11. 2026) poskytuje zásady ochrany osobních údajů sám server. Veřejný endpoint `GET /api/v1/app/privacy` vrací texty v češtině, angličtině nebo slovenštině a kontakt na správce, kterým je provozovatel serveru. Dřív byl text zásad pevně v aplikaci; pro cizí server by takový text neplatil. Endpoint nepotřebuje přihlášení ani databázi, aby šly zásady přečíst ještě před registrací.

**Platnost:** Kód repozitáře od `ff281cb91` (17. 11. 2026); patří k verzi backendu 1.56.0, kterou projekt nasadil 18. 11. 2026 v 09:33 z revize `1dae80729`. Dřívější backend 1.55.3 (`035b7b1a9`) soubor ani endpoint neměl. Mobilní aplikace od APK 1.47.0+63 u serveru bez endpointu ukáže, že server zásady neposkytuje, a nabídne krátký obecný text.

Stránka popisuje 8 definic dvou modulů a tři soubory textů. Zdroje byly přečteny celé na HEAD `828e9871a` přes git bez importu, parseru a spuštění; `app_privacy.py` a tři soubory textů znovu v revizi `e1cd233a8` (19. 11. 2026). **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení.

## Jak odpověď vzniká

1. Router přijme nepovinný parametr `lang` (nejvýš 16 znaků) a zavolá službu `zasady`.
2. Služba převede jazyk na `cs`, `en` nebo `sk` (`cs-CZ` → `cs`, `SK` → `sk`, `en_US` → `en`, jiný nebo chybějící → `cs`).
3. Načte soubor textů požadovaného jazyka; když chybí nebo je vadný, zkusí češtinu.
4. K textům přidá jméno a e-mail správce z konfigurace serveru (`DONATION_CONTROLLER_NAME`, `DONATION_CONTROLLER_EMAIL`; stejné jako u darování dat). Nevyplněná hodnota je `null`. Podle popisu modulu (od commitu `2de86dc6b`) aplikace v tom případě oddíl se správcem jen vynechá; obecně správce pokrývá věta prvního oddílu zásad, že jméno a kontakt jsou uvedené, pokud je provozovatel v nastavení serveru vyplnil.
5. Když nejde načíst ani česká verze, router vrátí stav 503 s důvodem `privacy_unavailable`; výjimka ven neprojde a stav 500 nevznikne.

Tvar úspěšné odpovědi:

```json
{"version": "1.0.1", "lang": "cs", "updated": "2026-11-19", "title": "…", "sections": [{"heading": "…", "body": "…"}], "controller_name": null, "controller_email": null}
```

## Soubor `backend/routers/app_privacy.py`

Soubor má 66 řádků (SHA-256 obsahu v LF `71fb6d93b003654f14c302c8afeccc2f31c886b3d1f331de1d73419cd474af1c`) a přidal ho commit `ff281cb91` (17. 11. 2026). Commit `2de86dc6b` (19. 11. 2026) změnil jen jeho docstring (ukázka odpovědi s verzí `1.0.1` a datem `2026-11-19`, věta o nevyplněném správci); definice se posunuly o jeden řádek. Modul definuje `router = APIRouter(prefix="/app", tags=["app"])`, konstantu `ZPRAVA_NEDOSTUPNE` s českou větou pro odpověď 503 a tři jednotky níže. Router připojuje `backend/main.py` (import a `include_router(app_privacy_router, prefix="/api/v1")`, obojí od `ff281cb91`).

**Platnost:** Kód repozitáře od `ff281cb91` (17. 11. 2026); patří k verzi backendu 1.56.0, kterou projekt nasadil 18. 11. 2026 v 09:33 z revize `1dae80729`. Dřívější backend 1.55.3 (`035b7b1a9`) soubor ani endpoint neměl.

<a id="symbol-0d3319be43766a37"></a>
### `PrivacySectionOut`

**ID:** `SYMBOL-0d3319be43766a37` · **Druh:** třída · **Zdroj:** `backend/routers/app_privacy.py:34–36`

```python
class PrivacySectionOut(BaseModel):
```

**Účel:** Výstupní model jednoho oddílu zásad ochrany osobních údajů v odpovědi endpointu.

**Vstupy:** Pole `heading: str` a `body: str`.

**Výstup:** Pydantic model pro serializaci JSON.

**Postup:** Deklarace dvou povinných textových polí bez vlastní validace délky nebo obsahu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Prázdnost textu model sám nekontroluje; neprázdné nadpisy a texty zajišťuje už načítání v `services/privacy_policy.py`.

**Volající a návaznosti:** Pole `sections` modelu `PrivacyPolicyOut`.

**Čas a životní cyklus:** Bez stavu; vzniká při každé odpovědi.

<a id="symbol-96e206e3852d5765"></a>
### `PrivacyPolicyOut`

**ID:** `SYMBOL-96e206e3852d5765` · **Druh:** třída · **Zdroj:** `backend/routers/app_privacy.py:39–46`

```python
class PrivacyPolicyOut(BaseModel):
```

**Účel:** Výstupní model celé odpovědi `GET /api/v1/app/privacy`: zásady v jednom jazyce a kontakt na správce.

**Vstupy:** Pole `version`, `lang`, `updated`, `title`, `sections` (seznam `PrivacySectionOut`) a nepovinná `controller_name` a `controller_email` s výchozí hodnotou `None`.

**Výstup:** Pydantic model; v JSON se nepovinná pole bez hodnoty posílají jako `null`.

**Postup:** Deklarace polí; router ho plní slovníkem ze služby (`PrivacyPolicyOut(**data)`).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Formát data `updated` ani verze model neověřuje; přebírá je z textového souboru.

**Volající a návaznosti:** Endpoint `app_privacy` (`response_model` i návratová hodnota); mobilní klient čte stejné klíče.

**Čas a životní cyklus:** Bez stavu.

<a id="symbol-a67149b0431354c0"></a>
### `app_privacy`

**ID:** `SYMBOL-a67149b0431354c0` · **Druh:** funkce · **Zdroj:** `backend/routers/app_privacy.py:55–66`

```python
async def app_privacy( lang: Optional[str] = Query(default=None, max_length=16, description="cs | en | sk (jiný / chybí ⇒ cs)"), ):
```

**Účel:** Veřejný endpoint `GET /api/v1/app/privacy`, který vrací zásady ochrany osobních údajů provozovatele serveru v požadovaném jazyce. Funguje bez přihlášení, aby šly zásady přečíst ještě před registrací.

**Vstupy:** Dotazový parametr `lang` (nepovinný, nejvýš 16 znaků; očekává se `cs`, `en` nebo `sk`). Dekorátor `@router.get("/privacy", response_model=PrivacyPolicyOut, …)` na routeru s prefixem `/app`; v `backend/main.py` je router připojený s prefixem `/api/v1`.

**Výstup:** Při úspěchu `PrivacyPolicyOut` se stavovým kódem 200. Když nejde načíst ani česká verze textů, `JSONResponse` se stavem 503 a tělem s klíči `reason` (`privacy_unavailable`) a `message` (česká věta, že se zásady nepodařilo načíst a ať to uživatel zkusí později).

**Postup:** Zavolá `privacy_policy.zasady(lang)`. Výsledek `None` převede na odpověď 503, jinak slovník předá do modelu `PrivacyPolicyOut`.

**Vedlejší účinky:** Čte soubory textů přes službu; databázi ani síť nepoužívá a nic nezapisuje.

**Chyby a meze:** Neznámý nebo chybějící jazyk vede na češtinu (rozhoduje služba). Parametr delší než 16 znaků odmítne FastAPI validací (422) dřív, než se endpoint zavolá. Endpoint nemá omezení počtu požadavků ani závislost na přihlášení.

**Volající a návaznosti:** Mobilní klient `ZasadyOchranyDatApiClient.nacti` v aplikaci; testy `test_app_privacy_zasady_ze_serveru_2026_11_17.py`.

**Čas a životní cyklus:** Asynchronní handler bez vlastního stavu; každý požadavek čte soubory znovu (bez mezipaměti).


## Soubor `backend/services/privacy_policy.py`

Soubor má 104 řádků (SHA-256 obsahu v LF `c83c093d5663547dab05ef81a35a8866d6bd67503d35fe8684ecd1b9f41a850b`) a přidal ho commit `ff281cb91` (17. 11. 2026). Modul má konstanty `JAZYKY` (`cs`, `en`, `sk`), `VYCHOZI_JAZYK` (`cs`), `R_PRIVACY_UNAVAILABLE` (`privacy_unavailable`) a `SLOZKA_TEXTU` (složka `contracts/privacy/texts` vedle balíku `backend`) a logger modulu. Databázi ani HTTP klienta nepoužívá.

**Platnost:** Kód repozitáře od `ff281cb91` (17. 11. 2026); patří k verzi backendu 1.56.0, kterou projekt nasadil 18. 11. 2026 v 09:33 z revize `1dae80729`. Dřívější backend 1.55.3 (`035b7b1a9`) soubor ani endpoint neměl.

<a id="symbol-7810e4056453a0d4"></a>
### `normalizuj_jazyk`

**ID:** `SYMBOL-7810e4056453a0d4` · **Druh:** funkce · **Zdroj:** `backend/services/privacy_policy.py:38–41`

```python
def normalizuj_jazyk(lang: Optional[str]) -> str:
```

**Účel:** Převede libovolný údaj o jazyku na jeden z podporovaných kódů `cs`, `en`, `sk`.

**Vstupy:** `lang: Optional[str]`, například `cs-CZ`, `SK` nebo `en_US`.

**Výstup:** Řetězec `cs`, `en` nebo `sk`.

**Postup:** Prázdnou hodnotu nahradí prázdným řetězcem, ořízne mezery, převede na malá písmena, podtržítko nahradí pomlčkou a vezme část před první pomlčkou. Když výsledek není v `JAZYKY`, vrátí `VYCHOZI_JAZYK` (`cs`).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nevyhazuje výjimky; neznámý jazyk tiše nahradí češtinou.

**Volající a návaznosti:** `zasady`; testy fallbacku a normalizace jazyka.

**Čas a životní cyklus:** Čistá funkce.

<a id="symbol-e0222a986721c1fe"></a>
### `_neprazdny_text`

**ID:** `SYMBOL-e0222a986721c1fe` · **Druh:** funkce · **Zdroj:** `backend/services/privacy_policy.py:44–45`

```python
def _neprazdny_text(x: object) -> bool:
```

**Účel:** Pomocná kontrola, zda hodnota je neprázdný text.

**Vstupy:** `x: object`.

**Výstup:** `True`, když jde o `str` s alespoň jedním znakem mimo bílé znaky.

**Postup:** Kontrola typu a `strip()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_nacti`.

**Čas a životní cyklus:** Čistá funkce.

<a id="symbol-5aa0ef2c35ac073f"></a>
### `_nacti`

**ID:** `SYMBOL-5aa0ef2c35ac073f` · **Druh:** funkce · **Zdroj:** `backend/services/privacy_policy.py:48–71`

```python
def _nacti(cesta: Path) -> Optional[dict]:
```

**Účel:** Načte jeden soubor textů zásad a ověří jeho tvar.

**Vstupy:** `cesta: Path` k souboru `<jazyk>.json`.

**Výstup:** Slovník s klíči `version`, `updated`, `title` a `sections` (seznam slovníků `heading`, `body`), nebo `None`.

**Postup:** Přečte soubor jako UTF-8 a dekóduje JSON. Vyžaduje objekt, neprázdné textové `version`, `updated` a `title` a neprázdný seznam `sections`, ve kterém má každý prvek neprázdné `heading` i `body`. Jakákoli odchylka vrátí `None`. Ostatní klíče souboru (například interní poznámka `_poznamka`) do výsledku nepřenáší.

**Vedlejší účinky:** Při chybě čtení nebo dekódování zapíše do logu `privacy.texts_unreadable` jen název typu výjimky.

**Chyby a meze:** Všechny výjimky zachytí a vrátí `None`; ven nic nepropustí. Formát data ani čísla verze neověřuje.

**Volající a návaznosti:** `zasady`.

**Čas a životní cyklus:** Čte soubor při každém volání, bez mezipaměti.

<a id="symbol-8f75324e0626b3fd"></a>
### `spravce_z_konfigurace`

**ID:** `SYMBOL-8f75324e0626b3fd` · **Druh:** funkce · **Zdroj:** `backend/services/privacy_policy.py:74–80`

```python
def spravce_z_konfigurace() -> tuple[Optional[str], Optional[str]]:
```

**Účel:** Vrátí jméno a e-mail provozovatele serveru, který je správcem osobních údajů.

**Vstupy:** Bez parametrů; čte `settings.donation_controller_name` a `settings.donation_controller_email` (proměnné `DONATION_CONTROLLER_NAME` a `DONATION_CONTROLLER_EMAIL`, stejné jako u darování dat).

**Výstup:** Dvojice `(jméno, e-mail)`; prázdná hodnota nebo hodnota jen z mezer je `None`.

**Postup:** Import `settings` uvnitř funkce, `strip()` obou hodnot a převod prázdných řetězců na `None`.

**Vedlejší účinky:** Žádné; konfiguraci jen čte.

**Chyby a meze:** Platnost e-mailové adresy neověřuje. Nový konfigurační klíč nezavádí.

**Volající a návaznosti:** `zasady`; test správce z konfigurace.

**Čas a životní cyklus:** Hodnoty čte při každém volání z načtené konfigurace procesu.

<a id="symbol-34f52cb9dcac8e24"></a>
### `zasady`

**ID:** `SYMBOL-34f52cb9dcac8e24` · **Druh:** funkce · **Zdroj:** `backend/services/privacy_policy.py:83–104`

```python
def zasady(lang: Optional[str], slozka: Optional[Path] = None) -> Optional[dict]:
```

**Účel:** Sestaví odpověď endpointu zásad: texty v požadovaném jazyce, jinak v češtině, a kontakt na správce.

**Vstupy:** `lang: Optional[str]` a nepovinná `slozka: Optional[Path]` (výchozí `SLOZKA_TEXTU` = `backend/contracts/privacy/texts`; testy předávají dočasnou složku).

**Výstup:** Slovník ve tvaru `PrivacyPolicyOut` (`version`, `lang` skutečně použitého jazyka, `updated`, `title`, `sections`, `controller_name`, `controller_email`), nebo `None`.

**Postup:** Normalizuje jazyk, načte správce z konfigurace a postupně zkusí kandidáty: požadovaný jazyk a potom češtinu (bez opakování, když je požadovaná čeština). Chybějící soubor přeskočí, vadný soubor (`_nacti` vrátí `None`) také. První úspěšně načtený soubor vrátí s jeho kódem jazyka. Když neprojde žádný, vrátí `None`.

**Vedlejší účinky:** Čte soubory textů a konfiguraci; nic nezapisuje.

**Chyby a meze:** Výjimku ven nepropustí; `None` znamená, že nejde načíst ani česká verze. Router z toho udělá odpověď 503.

**Volající a návaznosti:** Endpoint `app_privacy`; testy modulu.

**Čas a životní cyklus:** Bez mezipaměti; každé volání čte znovu.

## Soubory textů `backend/contracts/privacy/texts/`

Texty leží ve třech souborech JSON, které přidal týž commit `ff281cb91`. Každý má klíče `version` (`1.0.1`), `updated` (`2026-11-19`), `title` a `sections` (seznam oddílů s klíči `heading` a `body`) a navíc interní poznámku `_poznamka`, kterou služba do odpovědi nepřenáší. Poznámka uvádí, že správce se v textech neuvádí natvrdo (jde z konfigurace), že tvrzení textů autor ověřil proti kódu, že změna textu znamená zvýšit `version` a `updated` a že všechny tři jazyky musí mít stejný počet oddílů (hlídá to test). Soubory nemají vlastní identity symbolů; evidují se jako soubory manifestu, stejně jako texty darování dat. Commit `2de86dc6b` (19. 11. 2026) ve všech třech jazycích zpřesnil oddíl „Šifrování“ (verze 1.0.1, datum 2026-11-19): u technických záznamů aplikace se na serveru šifrovaně ukládá jen jejich volný text (obsah událostí, zprávy a výpisy chyb), kdežto druh chyby, obrazovka, verze a čas zůstávají čitelné; ostatní šifrovaně ukládaná data oddílu se nezměnila. Verze 1.0.0 v tomto bodě mezi šifrovaně ukládanými daty uváděla „technické záznamy událostí a chyb aplikace“ bez tohoto rozlišení. Ostatní oddíly se nezměnily.

| Soubor | Řádků | SHA-256 obsahu v LF | Název (`title`) | Oddílů |
|---|---|---|---|---|
| `cs.json` | 48 | `02fcae0652a4e5ba18d8c46ab031d25e5671ad985c2db53710d96991b28dcdb3` | Zásady ochrany osobních údajů | 10 |
| `en.json` | 48 | `018f320cb6bea31db9708bc204de970825546990ba8b580c5f46088291b22415` | Privacy policy | 10 |
| `sk.json` | 48 | `d364af0db054138ca3927bb70d8f80eca1486f6e47d06c8b1d3d6cfe8f1dc81a` | Zásady ochrany osobných údajov | 10 |

Česká verze má oddíly: „Kdo vaše data spravuje“; „Jaká data se zpracovávají“; „K čemu se data používají“; „Šifrování“; „Propojené služby a vyhledávání potravin“; „Sdílení reportu s lékařem“; „Dobrovolné souhlasy“; „Vaše práva“; „Co GlucoBite nedělá“; „Změny zásad“. Anglická a slovenská verze mají stejné pořadí oddílů v překladu. Texty jsou bez e-mailové a webové adresy.

**Platnost:** Kód repozitáře od `ff281cb91` (17. 11. 2026); patří k verzi backendu 1.56.0, kterou projekt nasadil 18. 11. 2026 v 09:33 z revize `1dae80729`. Dřívější backend 1.55.3 (`035b7b1a9`) soubor ani endpoint neměl.
