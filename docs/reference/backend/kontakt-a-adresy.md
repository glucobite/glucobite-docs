# Reference kontaktu a veřejného základu reportu

[Reference](../README.md) · [Technický tok](../../technika/kontakt-a-provozni-nastaveni.md) · [API kontaktu](../../api/kontakt.md)

Stránka popisuje celý aktuální kontaktní router a jediný ohraničený helper veřejné adresy reportu. Jde o statické čtení současného zdroje; neproběhlo HTTP, přihlášení, export ani otevření skutečné konfigurace.

## Modul `backend/routers/app_kontakt.py`

<a id="symbol-47ddba148c7eaa5f"></a>
### `KontaktResponse`

**ID:** `SYMBOL-47ddba148c7eaa5f` · **Zdroj:** `backend/routers/app_kontakt.py`, řádky 37–40.

```python
KontaktResponse(BaseModel)
```

**Účel:** Popisuje autentizovanou odpověď s provozním kontaktem nebo vysvětlením jeho absence.

**Vstupy:** Volitelná pole email, reason a message, všechna typu str nebo null.

**Výsledek:** Serializovatelný model odpovědi kontakt endpointu.

**Postup:** Pouze datový model; běžná serializace zahrne i nepoužitá volitelná pole jako null, pokud response model nevylučuje None.

**Vedlejší účinky:** Nemá vlastní vedlejší účinky.

**Chyby a meze:** Typ Optional[str] neověřuje, že neprázdná hodnota email je syntakticky platná e-mailová adresa.

**Volající a návaznosti:** Vytváří jej app_kontakt.

**Životní cyklus:** Veřejné schéma GET /api/v1/app/kontakt; reason/message jsou aditivní nullable pole run2.

<a id="symbol-ea9d5c1dbbe7e60f"></a>
### `kontakt_z_konfigurace`

**ID:** `SYMBOL-ea9d5c1dbbe7e60f` · **Zdroj:** `backend/routers/app_kontakt.py`, řádky 43–46.

```python
kontakt_z_konfigurace() -> Optional[str]
```

**Účel:** Vrátí provozní kontakt pouze z explicitní konfigurace serveru.

**Vstupy:** settings.support_contact_email; None se převádí na prázdný text a okolní mezery se oříznou.

**Výsledek:** Oříznutý neprázdný řetězec nebo None.

**Postup:** Použije výraz (value or '').strip() or None.

**Vedlejší účinky:** Nemá; nečte osobní hard-coded záložní adresu.

**Chyby a meze:** Neověřuje syntaxi e-mailu. Libovolný neprázdný oříznutý text je vrácen jako kontakt.

**Volající a návaznosti:** Volá jej app_kontakt.

**Životní cyklus:** Hodnotu dodává centrální Settings; výchozí konfigurace je prázdná.

<a id="symbol-c296282867bec0f6"></a>
### `app_kontakt`

**ID:** `SYMBOL-c296282867bec0f6` · **Zdroj:** `backend/routers/app_kontakt.py`, řádky 51–57.

```python
app_kontakt(_user = Depends(get_current_user)) -> KontaktResponse
```

**Účel:** Zpřístupní přihlášenému klientovi provozní kontakt nastavený správcem.

**Vstupy:** Povinná dependency get_current_user předaná do parametru _user a konfigurace support_contact_email.

**Výsledek:** Při kontaktu model s email; bez kontaktu email null, reason 'not_configured' a message 'Správce serveru nenastavil kontakt.'.

**Postup:** Načte oříznutý kontakt helperem a vybere jednu ze dvou explicitních odpovědí.

**Vedlejší účinky:** Nic nezapisuje; current_user je zde autentizační brána, nikoli zdroj personalizované hodnoty.

**Chyby a meze:** Bez platné autentizace se handler nespustí. Přítomný neprázdný kontakt nebyl syntakticky validován jako e-mail.

**Volající a návaznosti:** GET /api/v1/app/kontakt registrovaný pod /api/v1; vyžaduje get_current_user.

**Životní cyklus:** Aktuální odpověď odráží běžící konfiguraci Settings; žádná osobní záloha ve zdroji není.

## Modul `backend/routers/export_report.py`

<a id="symbol-78967d1a544efa4c"></a>
### `_verejna_adresa_reportu`

**ID:** `SYMBOL-78967d1a544efa4c` · **Zdroj:** `backend/routers/export_report.py`, řádky 11667–11691.

```python
_verejna_adresa_reportu(request: Request | None) -> str
```

**Účel:** Určí veřejný základ odkazů na report s prioritou explicitní konfigurace.

**Vstupy:** request typu Request | None a settings.public_base_url.

**Výsledek:** Oříznutý nakonfigurovaný základ bez koncového lomítka; jinak základ requestu vynucený jednoduchou náhradou http za https; bez obou prázdný řetězec.

**Postup:** Nejprve ořízne konfigurační hodnotu a odstraní koncová lomítka. Není-li nastavena, bez requestu zaloguje varování a vrátí prázdný text. S requestem vezme str(request.base_url), odstraní koncové lomítko a provede řetězcovou náhradu http:// za https://.

**Vedlejší účinky:** V no-request fallbacku zapisuje varování.

**Chyby a meze:** Konfigurovaná hodnota není validována ani automaticky převedena na HTTPS. Prázdný výsledek může následně vytvořit relativní URL; nejde o pevnou veřejnou zálohu.

**Volající a návaznosti:** Používají jej exportní odpovědi při skládání odkazů na report.

**Životní cyklus:** Pomocný zdroj adresy; dostupnost cílové URL ani správnost proxy hlaviček sám neověřuje.

<a id="cfg-9533c39ec95bb1ce"></a>
**Místo čtení konfigurace `REPORT_DEBUG_LOGS`** (`CFG-9533c39ec95bb1ce`, `backend/routers/export_report.py:182–184`, `os.getenv`, výchozí `0`). Při importu routeru se hodnota ořízne a převede na malá písmena. Prázdný text, `0`, `false`, `no` a `off` přepínač `_REPORT_DEBUG_LOGS` vypnou, jakákoli jiná hodnota ho zapne. Přepínač řídí jen dva vývojové výpisy reportu na úrovni DEBUG: souhrn okna jídla `EATING_WINDOW_DEBUG` (ř. 5148) a časy prvních pěti jídel `MEAL_DEBUG` (ř. 8785). Výpočet ani obsah reportu nemění. Ve výchozím stavu se nic nevypisuje. Zapnutí může do provozního logu zapsat časy jídel (pokud logger úroveň DEBUG propouští), proto patří jen k vědomému ladění. Změna se projeví až po novém importu modulu.

## Konfigurační výchozí hodnoty

`support_contact_email` i `public_base_url` mají v deklarované konfiguraci prázdný výchozí text. Skutečný `.env` nebyl čten. Provozovatel proto musí obě hodnoty nastavit explicitně, pokud chce přenosný kontakt a absolutní odkazy také mimo živý HTTP request.


## Deklarace: `backend/routers/app_kontakt.py`

| Položka | Typ | Výchozí hodnota nebo vztah |
|---|---|---|
| `DUVOD_NENASTAVENO` | str | `not_configured` |
| `ZPRAVA_NENASTAVENO` | str | `Správce serveru nenastavil kontakt.` |
| `KontaktResponse.email` | Optional[str] | `None` |
| `KontaktResponse.reason` | Optional[str] | `None` |
| `KontaktResponse.message` | Optional[str] | `None` |


## Deklarace: `backend/config.py`

| Položka | Typ | Výchozí hodnota nebo vztah |
|---|---|---|
| `Settings.support_contact_email` | str | `` |
| `Settings.public_base_url` | str | `` |

