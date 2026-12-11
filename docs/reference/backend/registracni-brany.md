# Registrační brány: porovnání adresy a serverové zprávy

[Postup prvního správce](../../provoz/prvni-spravce-a-pozvanky.md#vyhrazeny-prvni-spravce) · [Skutečné texty telefonu](../../technika/registrace-reset-hlasky.md#r2-registracni-brany) · [API autentizace](../../api/autentizace.md) · [First-admin metoda](domacnost-pozvanky.md#symbol-08227180102a5112) · [Studijní metoda](autentizace.md#symbol-12dbda9af51a2129) · [Instalační kód](instalacni-kod.md)

Porovnávací helper omezuje první správcovskou registraci podle nastavené adresy. Dvě konstanty rozlišují neshodnou adresu od chybějícího studijního kódu. Dvě další konstanty (R3-8) vysvětlují chybějící, špatný nebo právě neplatný [instalační kód](instalacni-kod.md) prvního správce. Pevná serverová věta však není automaticky větou vykreslenou telefonem: klient má vlastní mapování stavů. Od N-7 skládá `register_first_admin` text odpovědi 403 přes `zprava_prvniho_spravce`: české konstanty jsou výchozí varianta, anglickou nebo slovenskou větu vybere `_jazyk_prvniho_spravce` podle `locale` v těle nebo podle hlavičky `Accept-Language`. Blob `auth_service.py` na HEAD je shodný s revizí `d240ba394` backendu 1.55.1, nasazeného 12. 11. 2026.

<a id="symbol-8f4757a21a67fd88"></a>
## `_stejny_email`

**ID:** `SYMBOL-8f4757a21a67fd88` · **Zdroj:** `backend/services/auth_service.py:142–143`.

```python
def _stejny_email(a: Optional[str], b: Optional[str]) -> bool:
```

**Účel:** Porovná dvě adresové hodnoty po stejné jednoduché normalizaci pro rezervaci prvního správce.

**Vstupy:** Dva Optional[str] argumenty a a b. None i prázdný string se ve výrazu nahrazují prázdným textem.

**Výsledek:** Bool rovnosti normalizovaných řetězců; i dvě prázdné hodnoty se samostatně vyhodnotí jako stejné.

**Postup:** Pro každou hodnotu (hodnota or "").strip().lower(), potom operátor ==. Neodstraňuje vnitřní mezery, plus aliasy ani tečky a neprovádí Unicode casefold.

**Účinky:** Bez databáze, konfigurace, logu, sítě a změny argumentů.

**Chyby a meze:** Neověřuje syntaxi ani vlastnictví e-mailu. Neobsahuje catch; pravdivý argument jiného než očekávaného řetězcového typu může selhat na strip. Prázdná rovnost helperu není povolením prázdného registračního e-mailu.

**Volající a návaznosti:** AuthService.register_first_admin jej vyvolá pouze při neprázdném FIRST_ADMIN_EMAIL po trimu, a to až po platném instalačním kódu a heslové policy; samotný registrační request má vlastní validaci.

**Čas a životní cyklus:** Čisté synchronní porovnání při konkrétním požadavku. Změna velikosti písmen či krajních bílých znaků shodu nezmění.



<a id="symbol-e2e384b037a742af"></a>
## `ZPRAVA_BEZ_KODU`

**ID:** `SYMBOL-e2e384b037a742af` · **Zdroj:** `backend/services/auth_service.py:37–39`.

```python
ZPRAVA_BEZ_KODU = "Na tomto serveru se bez pozvánky / kódu registrovat nejde."
```

**Účel:** Pojmenuje konkrétní důvod odmítnutí studijní registrace, když nebyl zadán žádný kód.

**Vstupy:** Pevná modulová deklarace, žádný parametr ani vložená uživatelská hodnota.

**Výsledek:** Český string: Na tomto serveru se bez pozvánky / kódu registrovat nejde.

**Postup:** Konstantní text připojí register_study jako HTTPException.detail po zjištění prázdného kódu, vlastním auditu a commitu.

**Účinky:** Deklarace sama pouze vytváří řetězec při importu; audit a HTTP odpověď vykonává volající.

**Chyby a meze:** Nejde o text neplatného, použitého či prošlého zadaného kódu. Není to záruka textu mobilní obrazovky: mobil může podle hintu domácnosti vybrat vlastní lokalizovanou zprávu.

**Volající a návaznosti:** AuthService.register_study missing-code větev; backend http_exception_handler zachová string v error a status_code=403.

**Čas a životní cyklus:** Použije se jen při dosažení studijní větve. First-admin a household registrace jí v routeru předcházejí.



<a id="symbol-b2c31d8fa0982e98"></a>
## `ZPRAVA_PRVNI_SPRAVCE_JINY_EMAIL`

**ID:** `SYMBOL-b2c31d8fa0982e98` · **Zdroj:** `backend/services/auth_service.py:41–47`.

```python
ZPRAVA_PRVNI_SPRAVCE_JINY_EMAIL = (
    "Tento server ještě nemá správce a první účet je vyhrazený pro e-mail, "
    "který nastavil provozovatel serveru. Zaregistrujte se tímto e-mailem, "
    "nebo provozovatele požádejte o pozvánku."
)
```

**Účel:** Vysvětlí odmítnutí prvního správcovského účtu kvůli jiné než vyhrazené adrese.

**Vstupy:** Tři sousední doslovné stringy v závorkách; nevkládají skutečnou hodnotu FIRST_ADMIN_EMAIL.

**Výsledek:** Jeden český řetězec, nikoli tuple nebo seznam zpráv. Obsah je doslovně uveden v deklaraci a API příručce.

**Postup:** Python spojí sousední literály. register_first_admin použije hodnotu jako HTTPException.detail pro 403 po auditu a commitu odmítnutí.

**Účinky:** Samotná konstanta nečte nastavení, nic neloguje a nezakládá účet ani pozvánku.

**Chyby a meze:** Pevná věta neprozrazuje nastavenou adresu; to není záruka redakce všech jiných logů či požadavků. Žádost o pozvánku není novým tlačítkem ani možností vydat pozvánku před vznikem správce. Mobil ji může nahradit vlastní větou.

**Volající a návaznosti:** AuthService.register_first_admin po platném instalačním kódu, heslové policy, neprázdné rezervaci a neúspěšném _stejny_email.

**Čas a životní cyklus:** Jde o důvod pro úplně prázdný server. Už naplněný server první-admin větev ukončí před touto kontrolou.



<a id="symbol-36a9e706805a88df"></a>
## `ZPRAVA_PRVNI_SPRAVCE_BEZ_KODU`

**ID:** `SYMBOL-36a9e706805a88df` · **Zdroj:** `backend/services/auth_service.py:49–56`.

```python
ZPRAVA_PRVNI_SPRAVCE_BEZ_KODU = (
    "Tento server ještě nemá správce. První účet založí jen ten, kdo do pole "
    "„Kód pozvánky“ zadá jednorázový instalační kód, který server vypsal při "
    "startu do svého logu (řádek seed.first_admin_setup_token). Pokud server "
    "nespravujete, požádejte provozovatele o pozvánku."
)
```

**Účel:** Vysvětlí, proč na prázdném serveru nevznikl první účet: chybí platný instalační kód.

**Vstupy:** Čtyři sousední doslovné stringy; nevkládají kód, e-mail ani jinou hodnotu požadavku.

**Výsledek:** Jeden český řetězec: „Tento server ještě nemá správce. První účet založí jen ten, kdo do pole „Kód pozvánky“ zadá jednorázový instalační kód, který server vypsal při startu do svého logu (řádek seed.first_admin_setup_token). Pokud server nespravujete, požádejte provozovatele o pozvánku.“

**Postup:** register_first_admin jej použije jako HTTPException.detail pro 403 s důvodem `setup_token_chybi` (prázdný kód) i `setup_token_neplatny` (neprázdný špatný kód), po auditu a commitu odmítnutí.

**Účinky:** Samotná konstanta nic nečte, neloguje ani nezakládá.

**Chyby a meze:** Věta neopakuje zadaný kód ani neříká, zda byl kód prázdný, nebo špatný. Platí jen pro vypnutou veřejnou i studijní registraci; jinak se žádost vyřídí běžnou cestou. Mobil ji v commitnutém zdroji při hlášené podpoře pozvánek nahrazuje vlastní větou.

**Volající a návaznosti:** AuthService.register_first_admin. HTTP handler ji předá v JSON poli `error` se `status_code: 403`. [Instalační kód](instalacni-kod.md).

**Čas a životní cyklus:** Jen na úplně prázdném serveru s aktivním instalačním kódem. R3-8: v nasazeném backendu od 1.53.0 (`d42c5659`, 1. 11. 2026), dnes 1.56.0 (`1dae80729`, nasazen 18. 11. 2026).



<a id="symbol-956905ca9f579c7e"></a>
## `ZPRAVA_PRVNI_SPRAVCE_KOD_NEPLATI`

**ID:** `SYMBOL-956905ca9f579c7e` · **Zdroj:** `backend/services/auth_service.py:57–61`.

```python
ZPRAVA_PRVNI_SPRAVCE_KOD_NEPLATI = (
    "Tento server ještě nemá správce a instalační kód teď neplatí. Provozovatel "
    "serveru získá nový kód restartem backendu — vypíše se do logu serveru."
)
```

**Účel:** Vysvětlí stav prázdného serveru, na kterém právě není aktivní žádný instalační kód.

**Vstupy:** Dva sousední doslovné stringy bez vložené hodnoty.

**Výsledek:** Jeden český řetězec: „Tento server ještě nemá správce a instalační kód teď neplatí. Provozovatel serveru získá nový kód restartem backendu — vypíše se do logu serveru.“

**Postup:** register_first_admin jej použije pro 403 s důvodem `setup_token_neni_aktivni`, když `over` selže a `je_aktivni` je false.

**Účinky:** Žádné samostatné.

**Chyby a meze:** Typicky nastane, když proces startoval s existujícími účty nebo už v něm vznikl správce a účty potom zmizely, takže server je prázdný bez kódu. Restart backendu na prázdném serveru s prázdným `ADMIN_PASSWORD` vytvoří nový kód; s nastaveným heslem by místo toho vznikl seed správce.

**Volající a návaznosti:** AuthService.register_first_admin. [Instalační kód](instalacni-kod.md).

**Čas a životní cyklus:** R3-8: v nasazeném backendu od 1.53.0 (`d42c5659`, 1. 11. 2026), dnes 1.56.0 (`1dae80729`, nasazen 18. 11. 2026); backend 1.52.0 tuto větu neměl.



<a id="symbol-25f4de9afd26c494"></a>
## `_jazyk_prvniho_spravce`

**ID:** `SYMBOL-25f4de9afd26c494` · **Zdroj:** `backend/services/auth_service.py:118–133`.

```python
def _jazyk_prvniho_spravce(req, request: Optional[Request]) -> str:
```

**Účel:** Určí jazyk vět o prvním správci (cs, en nebo sk) pro jednu registrační žádost.

**Vstupy:** req (registrační požadavek; čte se jen nepovinný atribut locale) a volitelný HTTP Request (čte se jen hlavička Accept-Language). Neprázdné locale má přednost, hlavička se použije jen bez něj.

**Výsledek:** Řetězec sk, en nebo cs. Bez locale i bez hlavičky vrátí cs; to je případ dnešní appky, která neposílá ani jedno.

**Postup:** Zdroj = getattr(req, "locale", None) or None, jinak hlavička accept-language; prázdný zdroj dá cs. Potom projde položky oddělené čárkou v pořadí zápisu: z každé vezme část před středníkem, podtržítko nahradí pomlčkou, převede na malá písmena a vezme jazyk před pomlčkou. Při sk hned vrátí sk, při cs nebo en smyčku ukončí, jiné jazyky přeskočí. Nakonec vrátí normalize_locale(zdroj) z utils/i18n: ten vybere podporovaný jazyk (cs, en) s nejvyšší vahou q, sk počítá jako cs a bez shody vrátí výchozí cs.

**Účinky:** Žádné. Neloguje, nemění požadavek; utils.i18n importuje až uvnitř funkce.

**Chyby a meze:** Slovenštinu pozná jen tehdy, když sk stojí v seznamu před první položkou cs nebo en; váhy q přitom nebere v úvahu. U hlavičky ve tvaru „en;q=0.1, sk“ smyčka skončí na en a normalize_locale podle vah vrátí cs, ne sk. Nepodporovaný jazyk (například de) skončí výchozím cs. Hodnota locale z těla přebije i platnou hlavičku. Vlastní výjimku nevyvolává; hodnotu locale převádí přes str.

**Volající a návaznosti:** Jen zprava_prvniho_spravce v témže modulu.

**Čas a životní cyklus:** Volá se při každém sestavení věty o prvním správci, tedy jen při odmítnutí registrace na prázdném serveru. N-7 (commit c297cf509, 3. 11. 2026). Blob souboru na HEAD je bajtově shodný s revizí d240ba394, ze které projekt 12. 11. 2026 nasadil backend 1.55.1. NOT_EXECUTED: popis vychází jen ze statického čtení zdroje.



<a id="symbol-2bb32d563d10324d"></a>
## `zprava_prvniho_spravce`

**ID:** `SYMBOL-2bb32d563d10324d` · **Zdroj:** `backend/services/auth_service.py:136–139`.

```python
def zprava_prvniho_spravce(klic: str, req=None,
                           request: Optional[Request] = None) -> str:
```

**Účel:** Vrátí větu o prvním správci pro daný důvod odmítnutí v jazyce žadatele.

**Vstupy:** klic: jiny_email, bez_kodu nebo kod_neplati. Volitelně req a HTTP Request, ze kterých se určí jazyk.

**Výsledek:** Řetězec ze slovníku _ZPRAVY_PRVNI_SPRAVCE[klic][jazyk]. České varianty jsou přímo konstanty ZPRAVA_PRVNI_SPRAVCE_JINY_EMAIL, ZPRAVA_PRVNI_SPRAVCE_BEZ_KODU a ZPRAVA_PRVNI_SPRAVCE_KOD_NEPLATI, anglické a slovenské věty jsou doslovné texty slovníku.

**Postup:** Jazyk určí _jazyk_prvniho_spravce(req, request); výsledek je dvojí indexace slovníku.

**Účinky:** Žádné.

**Chyby a meze:** Neznámý klíč by vyvolal KeyError; volající používá jen tři platné klíče. Jazyk je vždy cs, en nebo sk, takže druhý index existuje. Žádná z vět neopakuje instalační kód ani vyhrazenou adresu. Bez locale a bez hlavičky Accept-Language vrací českou konstantu beze změny.

**Volající a návaznosti:** AuthService.register_first_admin: větev bez platného instalačního kódu (klíč kod_neplati nebo bez_kodu) a větev s jinou než vyhrazenou adresou (jiny_email). Výsledek jde do HTTPException(403).detail.

**Čas a životní cyklus:** Volá se jen na úplně prázdném serveru při odmítnutí první registrace. N-7 (commit c297cf509, 3. 11. 2026). Blob souboru na HEAD je bajtově shodný s revizí d240ba394, ze které projekt 12. 11. 2026 nasadil backend 1.55.1. NOT_EXECUTED: popis vychází jen ze statického čtení zdroje.



