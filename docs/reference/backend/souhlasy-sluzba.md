# Serverová služba a repository souhlasů

[Reference](../README.md) · [Souhlasy](../../technika/souhlasy.md) · [Přesné serverové chování](../../technika/souhlasy-server.md) · [API](../../api/souhlasy.md)

Úplná významová reference uvedených modulů, dohromady 57 symbolů v šesti souborech. Ověřeno 96 izolovanými scénáři původních těl s výslovnými nosiči prostředí; přesné časové hranice s pevnými hodinami. HTTP/auth/SQL server se nespouštěl.

## Modul `backend/services/consent_service.py`

<a id="symbol-fa2bf5338bf6f743"></a>
### `OdvolaniVyzadujePotvrzeni`

**ID:** `SYMBOL-fa2bf5338bf6f743` · **Umístění:** `backend/services/consent_service.py:58`

```python
OdvolaniVyzadujePotvrzeni(Exception)
```

Výjimka pro nepotvrzený dopad odvolání na aktivní nebo neověřené integrace.

**Vstupy, výsledek, účinky a meze:** Nese mapu počtů; router ji převádí na 409 s jmenným jistým a nejistým dopadem. Není obecným odmítnutím všech odvolání.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-4a3a2e2c07c972ed"></a>
### `OdvolaniVyzadujePotvrzeni.__init__`

**ID:** `SYMBOL-4a3a2e2c07c972ed` · **Umístění:** `backend/services/consent_service.py:67`

```python
__init__(self, aktivni_integrace: dict[str, int]) -> None
```

Uloží předanou mapu aktivni_integrace a zprávu odvolani_vyzaduje_potvrzeni.

**Vstupy, výsledek, účinky a meze:** Mapu nekopíruje ani nevaliduje. Bez I/O; zpracovává ji popis_dopadu v routeru.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-f15307821b9f8c32"></a>
### `ConsentVerificationError`

**ID:** `SYMBOL-f15307821b9f8c32` · **Umístění:** `backend/services/consent_service.py:72`

```python
ConsentVerificationError(Exception)
```

Výjimka při explicitní neshodě verze nebo kontrolovaného otisku proti aktivní DB verzi.

**Vstupy, výsledek, účinky a meze:** Router vrací 409 consent_version_invalid. Výjimka sama nečte katalog, neopravuje klienta a neodvolává starší souhlas.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-09fb12ea8cd0b03b"></a>
### `SouhlasBezTextu`

**ID:** `SYMBOL-09fb12ea8cd0b03b` · **Umístění:** `backend/services/consent_service.py:77`

```python
SouhlasBezTextu(Exception)
```

Výjimka odmítající grant účelu, pro který katalog nepotvrdil použitelný text.

**Vstupy, výsledek, účinky a meze:** Revoke touto kontrolou neprochází, ale i revoke vyžaduje aktuálně platný účel enum. Historický komentář o report_sharing nesmí převážit dnešní is_valid_purpose.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-e804a497e2882bb4"></a>
### `SouhlasBezTextu.__init__`

**ID:** `SYMBOL-e804a497e2882bb4` · **Umístění:** `backend/services/consent_service.py:96`

```python
__init__(self, purpose: str, duvod: str) -> None
```

Uloží purpose a duvod, složí zprávu consent_text_missing:purpose:duvod.

**Vstupy, výsledek, účinky a meze:** Bez zápisu; router z těchto atributů vytvoří strukturovanou 409 odpověď.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-4940d242b7ec2259"></a>
### `ConsentService`

**ID:** `SYMBOL-4940d242b7ec2259` · **Umístění:** `backend/services/consent_service.py:103`

```python
ConsentService()
```

Koordinuje čtení stavu, udělení, odvolání, ověření aktivní verze a navazující účinky souhlasů.

**Vstupy, výsledek, účinky a meze:** Předaná session sdílí souhlas, audit a většinu DB účinků. Souborové odstraňování a postcommit deník mají odlišný životní cyklus. Záznam historie žije v auditu; živý řádek se mění.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-4d5aec1139fe6f6a"></a>
### `ConsentService.__init__`

**ID:** `SYMBOL-4d5aec1139fe6f6a` · **Umístění:** `backend/services/consent_service.py:104`

```python
__init__(self, db: AsyncSession) -> None
```

Uloží session a vytvoří ConsentRepository a AuditService nad toutéž session.

**Vstupy, výsledek, účinky a meze:** Bez SQL. V izolovaném ověření byl audit a vedlejší služby explicitní náhradou, repository a řídicí těla zůstala původní.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-47b8e7adebbd7ed0"></a>
### `ConsentService.get_status`

**ID:** `SYMBOL-47b8e7adebbd7ed0` · **Umístění:** `backend/services/consent_service.py:109`

```python
get_status(self, user_id: int) -> dict[str, dict]
```

Načte vlastní řádky, nejvyšší aktivní verze napříč jazyky a jedním čtením český přehled textů. Vrátí šest kanonických účelů; bez řádku revoked s nulovými časy/verzí, needs_reconsent=False a skutečnou dostupností textu.

**Vstupy, výsledek, účinky a meze:** Pro existující granted řádek s textem označí obnovení při neznámé nebo nižší udělené verzi než globální maximum účelu. Poté doplní potřebu obnovení sběru integrací. Nezastavuje zpracování. Duplicitní řádky skládá z neřazeného listu, locale dostupnosti zde není per-user. Chyby běžných dotazů se šíří, doplňková větev je zachytává.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-4f546fba455c4822"></a>
### `ConsentService._doplnit_obnoveni_sberu`

**ID:** `SYMBOL-4f546fba455c4822` · **Umístění:** `backend/services/consent_service.py:170`

```python
_doplnit_obnoveni_sberu(self, user_id: int, out: dict[str, dict], texty: dict) -> None
```

U integrací doplní needs_reconsent, pouze pokud již nesvítí, existuje použitelný text a potreba_obnovit vrátí přesně True.

**Vstupy, výsledek, účinky a meze:** Mutuje předanou mapu výsledku a loguje, ne DB. None i False nevyvolají uživatelskou výzvu; výjimku závislosti zachytí a varuje. Provozní nejistota má samostatný přehled. Tato větev se může týkat i chybějícího/odvolaného souhlasu.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-e65ab562339f691a"></a>
### `ConsentService.has_consent`

**ID:** `SYMBOL-e65ab562339f691a` · **Umístění:** `backend/services/consent_service.py:241`

```python
has_consent(self, user_id: int, purpose: str) -> bool
```

Načte nejvyšší ID vlastního řádku; bez granted vrátí False. Jinak zjišťuje je_zastaveny a při zastavení také False, jinak True.

**Vstupy, výsledek, účinky a meze:** Samo zde nevolá is_valid_purpose ani kontrolu přítomnosti textu. Výsledek není prosté porovnání uloženého statusu. Chyba repository se šíří, chybové fallbacky lhůty určuje reconsent_stav. Žádný zápis.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-805b9bf851ec8e09"></a>
### `ConsentService._active_version`

**ID:** `SYMBOL-805b9bf851ec8e09` · **Umístění:** `backend/services/consent_service.py:280`

```python
_active_version(self, purpose: str, locale: Optional[str]) -> Optional[ConsentVersion]
```

Načte aktivní DB verze účelu seřazené číslem sestupně. Vybere první s přesně požadovaným jazykem (None/prázdno→cs), jinak první cs, jinak první řádek vůbec.

**Vstupy, výsledek, účinky a meze:** Preferovaný jazyk může vybrat nižší verzi než jiný jazyk. Jazyk neořezává, na rozdíl od pouzity_locale. Bez řádků None; bez commitu. Používá grant a samostatné needs_reconsent, nikoli globální max přehledu.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-8ae6e4055a6d782a"></a>
### `ConsentService._active_versions_by_purpose`

**ID:** `SYMBOL-8ae6e4055a6d782a` · **Umístění:** `backend/services/consent_service.py:305`

```python
_active_versions_by_purpose(self) -> dict[str, int]
```

Skupinovým SELECT vrátí maximum aktivní ConsentVersion.version pro každý účel napříč jazyky.

**Vstupy, výsledek, účinky a meze:** Bez jazyka, datumu a ověření JSON textu. Prázdná DB dává prázdnou mapu. Používá get_status; chyba se šíří.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-77990a1414713c40"></a>
### `ConsentService.needs_reconsent`

**ID:** `SYMBOL-77990a1414713c40` · **Umístění:** `backend/services/consent_service.py:316`

```python
needs_reconsent(self, user_id: int, purpose: str) -> bool
```

Pro integrace deleguje get_status. Pro ostatní vezme nejvyšší ID vlastního granted řádku, ověří text v shown_locale nebo locale nebo cs a najde aktivní DB verzi preferující tento jazyk.

**Vstupy, výsledek, účinky a meze:** Vrátí True, je-li udělená verze None nebo nižší než vybraná; jinak False. Při různě číslovaných jazykových revizích může být odpověď odlišná od get_status, který bere globální maximum. Bez zápisu a bez přímého zastavení zpracování.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-6dfb5cf9fdeeb3f3"></a>
### `ConsentService.grant`

**ID:** `SYMBOL-6dfb5cf9fdeeb3f3` · **Umístění:** `backend/services/consent_service.py:348`

```python
grant(self, user_id: int, purpose: str, version: Optional[int]=None, locale: Optional[str]=None, source: Optional[str]=None, text_hash: Optional[str]=None) -> UserConsent
```

Ověří známý účel, zjistí skutečně zvolený jazyk, odmítne nepoužitelný katalogový text a vybere aktivní DB verzi. Pokud existuje, explicitní jiné číslo odmítne; hash porovnává jen tehdy, jsou-li klientský i DB hash nenulové. Uloží serverovou verzi, jinak ponechá klientovu hodnotu.

**Vstupy, výsledek, účinky a meze:** Vytvoří/změní vlastní řádek, granted, requested/shown locale, source, granted_at, updated_at; revoked_at vymaže. Flush, audit, u tréninku supersede, commit, u tréninku deník a nakonec refresh. Opakování obnoví čas/audit. Selhání po commitu může vyvolat chybu odpovědi už po uloženém rozhodnutí. Samotný grant neobnovuje vypnuté integrace ani fyzicky smazané kopie.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-996662485671ff69"></a>
### `ConsentService.revoke`

**ID:** `SYMBOL-996662485671ff69` · **Umístění:** `backend/services/consent_service.py:464`

```python
revoke(self, user_id: int, purpose: str, source: Optional[str]=None, *, potvrzen_dopad_na_alarmy: bool=False) -> UserConsent
```

Ověří známý účel. U integrací bez výslovného potvrzení zjistí počty a při libovolném v!=0 vyvolá OdvolaniVyzadujePotvrzeni před mutací. Potom vytvoří/změní vlastní revoked řádek, revoked_at/source/updated_at a audit.

**Vstupy, výsledek, účinky a meze:** Původní granted_at/verzi/jazyky ponechá. Trénink: suppress a purge; diagnostika: purge; integrace: disconnect. Následuje commit, u diagnostiky after_revoke_committed, pak deník pro každý účel a refresh. Při chybě postcommit diagnostiky se deník už nemusí vykonat. Opakování má nové auditní/časové účinky; odvolání historického neznámého účelu tato metoda odmítá. Výjimky účinků se řídí jejich vlastními hranicemi.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

## Modul `backend/repositories/consent_repo.py`

<a id="symbol-cae44bbb2effd909"></a>
### `ConsentRepository`

**ID:** `SYMBOL-cae44bbb2effd909` · **Umístění:** `backend/repositories/consent_repo.py:14`

```python
ConsentRepository()
```

Přístup k aktuálním řádkům UserConsent přes předanou session, vždy se zadaným vlastníkem.

**Vstupy, výsledek, účinky a meze:** Nedělá vlastní transakční hranici ani audit. Model má index dvojice user_id/purpose, ale v přečtené deklaraci není UNIQUE; služba proto nemůže obecně slibovat nepřítomnost souběžných duplicit.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-ffb6a9ad7a8754c0"></a>
### `ConsentRepository.__init__`

**ID:** `SYMBOL-ffb6a9ad7a8754c0` · **Umístění:** `backend/repositories/consent_repo.py:15`

```python
__init__(self, db: AsyncSession) -> None
```

Uloží předanou session do self.db.

**Vstupy, výsledek, účinky a meze:** Bez dotazu či commitu; používá ConsentService.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-7831e1939b6a56f5"></a>
### `ConsentRepository.list_by_user`

**ID:** `SYMBOL-7831e1939b6a56f5` · **Umístění:** `backend/repositories/consent_repo.py:18`

```python
list_by_user(self, user_id: int) -> list[UserConsent]
```

SELECT UserConsent pro přesné user_id vrátí jako list.

**Vstupy, výsledek, účinky a meze:** Neřadí, nededuplikuje ani nefiltruje status/známé účely. Chyba DB se šíří. get_status z výsledku sestavuje mapu, takže při duplicitě rozhodne poslední vrácený řádek bez zaručeného pořadí.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

<a id="symbol-40ffe4b5205a9a7b"></a>
### `ConsentRepository.get`

**ID:** `SYMBOL-40ffe4b5205a9a7b` · **Umístění:** `backend/repositories/consent_repo.py:25`

```python
get(self, user_id: int, purpose: str) -> Optional[UserConsent]
```

Vybere vlastní řádky konkrétního účelu, seřadí ID sestupně a vrátí první nebo None.

**Vstupy, výsledek, účinky a meze:** Bere nejvyšší ID, nikoli nejnovější updated_at. Bez zamykání, změny a commitu; rozlišuje se tak od neřazeného list_by_user. Volá grant, revoke, has_consent a samostatné needs_reconsent.

**Souvislosti:** [Serverové souhlasy](../../technika/souhlasy-server.md) popisují původ hodnot, porovnání verzí, skutečné účinky, souběh a druhy chyb. [API](../../api/souhlasy.md) propojuje klienty a [deník](../../technika/denik-odvolani.md) odděluje postcommit soubory. Vykonané kontroly mají explicitní databázové a vedlejší náhrady, nejde o ověření právní platnosti textů ani živé instance.

