# Darování dat: pole schránky, kontaktu, domácnosti a pásem

[Modely](darovani-dat-modely.md) · [Schémata](darovani-dat-schemata.md) · [Současná technika](../../technika/darovani-dat-api-schranky.md)

Datový slovník těchto čtyř souborů má 159 polí. Tato stránka rozepisuje 40 nových doplňkových polí proti původnímu přijatému slovníku 119, každé s vlastní osmicí. Zbývající 119 smlouvy jsou ve slovnících tříd, s novým přesným defaultem u čtyř intervalových deklarací. Nejde o další primární funkce. Nová demografická pole jen uchovávají data vlastního výzkumného callee; nejsou klinický výpočet nebo externě schválená norma.

<a id="field-f9s-abb15210a0f9122b"></a>

## `DonationIdentity.age_band_at_start`

Zdroj `backend/models/donation.py:83–83`, SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
age_band_at_start: Mapped[Optional[str]] = mapped_column(String(8), nullable=True)
```

**Účel:** Uchová jednou vypočtené projektové pásmo věku pro konkrétní darovací identitu.

**Vstupy:** Mapped Optional[str], nullable SQL varchar 8, bez vlastního DB defaultu či enum CHECK.

**Výsledek:** Text pásma nebo None; není to datum narození, jeho rok nebo přesný věk.

**Postup:** Hodnotu při prvním zmrazení dodá subjekt.zmraz_pasma a uloží ji do identity. Samotné pole výpočet ani validaci pásma neprovádí.

**Vedlejší účinky:** Pouhá deklarace registruje sloupec; případný zápis a commit patří callee a jeho volajícímu.

**Chyby a meze:** None není nula let ani důkaz dospělosti. Může jít o starší nezmrazenou identitu nebo uloženou nepřítomnost s bands_missing.

**Návaznosti:** Nové zapnout, builder pro starší identitu, subjekt.pasma_identity a migrace 0106.

**Čas a souběh:** Reference je první dostupný UTC den CGM, jinak den zmrazení UTC. Nenull bands_frozen_at brání běžnému přepočtu po dalším narozeninovém pásmu; DB ale nemá immutable trigger.

<a id="field-f9s-3667af66df2b7c26"></a>

## `DonationIdentity.diabetes_duration_band_at_start`

Zdroj `backend/models/donation.py:84–85`, SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
diabetes_duration_band_at_start: Mapped[Optional[str]] = mapped_column(
        String(8), nullable=True)
```

**Účel:** Uchová jednorázové pásmo délky diabetu při referenčním začátku dat.

**Vstupy:** Mapped Optional[str], nullable varchar 8, hodnoty přicházejí z výpočtového callee.

**Výsledek:** Projektový textový interval nebo None, nikoli přesné datum diagnózy.

**Postup:** Subjekt.pasma_z_db načte potřebný profil a vypočte pásmo; zmraz_pasma ho přidělí při prázdném frozen timestampu.

**Vedlejší účinky:** Model sám profil nečte ani nevytváří klinickou diagnózu; ukládání provede služba.

**Chyby a meze:** Nenahrazuje neznámou diagnózu nulou. Typ String 8 nekontroluje slovník nebo správný vztah k věkovému pásmu; nejde o externí klinický standard.

**Návaznosti:** Zmraz_pasma, pasma_identity, export subject a migrace 0106; vlastní výpočty se zde nepopisují.

**Čas a souběh:** Také chybějící údaj může být jednou zmrazený s důvodem; pozdější úprava profilu sama neobnoví již zmrazený interval.

<a id="field-f9s-29c7b6ba1a901073"></a>

## `DonationIdentity.bands_missing`

Zdroj `backend/models/donation.py:86–86`, SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
bands_missing: Mapped[Optional[dict]] = mapped_column(JSONB, nullable=True)
```

**Účel:** Oddělí důvody chybějících pásem od známých textových pásem.

**Vstupy:** Mapped Optional[dict], nullable PostgreSQL JSONB, bez zdejšího schématu klíčů nebo DB defaultu.

**Výsledek:** Mapa projektových důvodů, prázdná mapa či None podle životního stavu; není naměřená nula.

**Postup:** Při zmrazení se uloží dict z výpočtové služby; pasma_identity čte dict(uložené nebo {}). Výstupní missing důvody se dále řeší v subject builderu.

**Vedlejší účinky:** Deklarace neověřuje JSON obsah, nečte profil a neloguje osobní datum.

**Chyby a meze:** JSONB nehlídá slovník důvodů ani jejich vazbu na nullable sloupce. None bez timestampu nemusí znamenat stejnou situaci jako známé prázdno po úspěšném zmrazení.

**Návaznosti:** Subjekt.spocti_pasma/zmraz_pasma/pasma_identity, stavba a migrace 0106.

**Čas a souběh:** Důvody se zmrazují spolu s pásmy; ani pozdější doplnění chybějícího profilu nemusí tuto mapu automaticky změnit.

<a id="field-f9s-b8601be59edaab26"></a>

## `DonationIdentity.bands_frozen_at`

Zdroj `backend/models/donation.py:87–88`, SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
bands_frozen_at: Mapped[Optional[datetime]] = mapped_column(
        DateTime(timezone=True), nullable=True)
```

**Účel:** Rozliší dosud neprovedené zmrazení od jednou zaznamenaných pásem a důvodů.

**Vstupy:** Mapped Optional[datetime], nullable DateTime(timezone=True), bez server_default a onupdate.

**Výsledek:** UTC timestamp prvního službového zmrazení nebo None.

**Postup:** Zmraz_pasma při nenull hodnotě rovnou vrátí uloženou identitu. Jinak uloží obě pásma, missing mapu a datetime.now(timezone.utc); commit provede volající.

**Vedlejší účinky:** Pole samo nevytvoří událost; přidělení a commit mohou předcházet stavbě, síti i schránkovému sent_at.

**Chyby a meze:** Čas zmrazení není první čas CGM, datum diagnózy, čas souhlasu ani důkaz odeslání. Nemá vlastní DB neměnnost nebo ochranu dvou souběžných prvních zápisů.

**Návaznosti:** Zapnout a builder při None, preview jen při již nenull čte uložená pásma. Migrace0106 ho přidává bez backfillu.

**Čas a souběh:** Neznámá pásma s uloženým důvodem také mohou mít nenull timestamp. Po downgrade tato informace zaniká; další výpočet by mohl mít jinou referenci.

<a id="field-f9s-c024ed07fb70565f"></a>

## `DonationSettings.contact_email`

Zdroj `backend/models/donation.py:118–118`, SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
contact_email: Mapped[Optional[str]] = mapped_column(String(254), nullable=True)
```

**Účel:** Uložená dobrovolná kontaktní adresa dárce.

**Vstupy:** Mapped[Optional[str]]; přesná deklarace/default: contact_email: Mapped[Optional[str]] = mapped_column(String(254), nullable=True)

**Výsledek:** Hodnota DonationSettings.contact_email v příslušném modelu; Uložená dobrovolná kontaktní adresa dárce.

**Postup:** Nullable SQL varchar 254; validátor schématu řeší strip/regex, služba při false opt-in maže adresu.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** DB šířka není ověření doručitelnosti. Adresa identifikuje člověka a nemá být vydávána za anonymní údaj.

**Návaznosti:** PUT/settings, stav a sestavení meta.json.contact.email jen při opt-in.

**Čas a souběh:** Commit nastavení nepřepisuje dřívější balíčky. Smazání aktuální adresy neodstraní dříve předané kopie.

<a id="field-f9s-7a46d71569b31129"></a>

## `DonationSettings.contact_opt_in`

Zdroj `backend/models/donation.py:119–119`, SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
contact_opt_in: Mapped[bool] = mapped_column(Boolean, nullable=False, server_default="false")
```

**Účel:** Oddělená výslovná volba připojit kontakt k budoucím balíčkům.

**Vstupy:** Mapped[bool]; přesná deklarace/default: contact_opt_in: Mapped[bool] = mapped_column(Boolean, nullable=False, server_default="false")

**Výsledek:** Hodnota DonationSettings.contact_opt_in v příslušném modelu; Oddělená výslovná volba připojit kontakt k budoucím balíčkům.

**Postup:** Nenull SQL bool, server_default false; služba mění jen při předaném nenull bool.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Není totožná s hlavním souhlasem data_donation. True bez uloženého e-mailu nevytvoří contact v exportu.

**Návaznosti:** Uloz_nastaveni, nastaveni_out a builder před načtením modelu.

**Čas a souběh:** False v dalším uložení vymaže současnou adresu; nevysílá odvolání starých výzkumných dat.

<a id="field-f9s-5e10d15a272e788b"></a>

## `DonationSettings.share_household`

Zdroj `backend/models/donation.py:121–121`, SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
share_household: Mapped[bool] = mapped_column(Boolean, nullable=False, server_default="false")
```

**Účel:** Dobrovolně připojí společné serverové označení domácnosti.

**Vstupy:** Mapped[bool]; přesná deklarace/default: share_household: Mapped[bool] = mapped_column(Boolean, nullable=False, server_default="false")

**Výsledek:** Hodnota DonationSettings.share_household v příslušném modelu; Dobrovolně připojí společné serverové označení domácnosti.

**Postup:** Nenull SQL bool s DB false; při true builder požádá o společný DonationServer.id=1.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Neprokazuje příbuzenství a není náhodné nové číslo každého dárce. Může propojit balíčky všech opt-in dárců na serveru.

**Návaznosti:** PUT/settings a builder→household_id→manifest.

**Čas a souběh:** Změna ovlivní další balíček; již doručený manifest zůstává se starou volbou.

<a id="field-f9s-1617eb5eeb7ceee9"></a>

## `DonationServer.id`

Zdroj `backend/models/donation.py:133–133`, SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
id: Mapped[int] = mapped_column(Integer, primary_key=True)
```

**Účel:** Primární klíč pomocného serverového řádku.

**Vstupy:** Mapped[int]; přesná deklarace/default: id: Mapped[int] = mapped_column(Integer, primary_key=True)

**Výsledek:** Hodnota DonationServer.id v příslušném modelu; Primární klíč pomocného serverového řádku.

**Postup:** Integer primary_key; služba výslovně pracuje s hodnotou 1.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Chybí CHECK id=1; samotné PK nevylučuje více řádků s jinými ID.

**Návaznosti:** Household_id callee a migrace 0106.

**Čas a souběh:** Závod v PostgreSQL řeší insert-on-conflict služby, nikoli automatický singleton tohoto pole.

<a id="field-f9s-cf95469a5a1b0b61"></a>

## `DonationServer.household_id`

Zdroj `backend/models/donation.py:134–134`, SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
household_id: Mapped[str] = mapped_column(String(32), nullable=False)
```

**Účel:** Společný náhodný identifikátor serveru pro opt-in propojení.

**Vstupy:** Mapped[str]; přesná deklarace/default: household_id: Mapped[str] = mapped_column(String(32), nullable=False)

**Výsledek:** Hodnota DonationServer.household_id v příslušném modelu; Společný náhodný identifikátor serveru pro opt-in propojení.

**Postup:** Nenull varchar 32; služba vloží secrets.token_hex(16).

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Model nehlídá hex regex ani unikátnost hodnoty. Není to údaj z IP/hostname ani nezávisle ověřená rodina.

**Návaznosti:** Household_id a manifest.json.household_id.

**Čas a souběh:** Po vytvoření se obvykle znovu používá; drop/recreate může změnit návaznost budoucích balíčků.

<a id="field-f9s-5121da3bbb9cf63b"></a>

## `DonationServer.created_at`

Zdroj `backend/models/donation.py:135–137`, SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), nullable=False
    )
```

**Účel:** DB čas vytvoření řádku společného identifikátoru.

**Vstupy:** Mapped[datetime]; přesná deklarace/default: created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), nullable=False
    )

**Výsledek:** Hodnota DonationServer.created_at v příslušném modelu; DB čas vytvoření řádku společného identifikátoru.

**Postup:** Nenull DateTime(timezone=True), server_default func.now při INSERT.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Není datum vzniku rodiny, souhlasu ani prvního předání dat výzkumu.

**Návaznosti:** SQLAlchemy INSERT pomocné tabulky; migrace 0106 deklaruje stejný default.

**Čas a souběh:** Nevytváří onupdate; pouhé čtení id=1 jej neposouvá.

<a id="field-f9s-81da3589222b364e"></a>

## `DonationPackage.sent_at`

Zdroj `backend/models/donation.py:186–186`, SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
sent_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True)
```

**Účel:** Místní čas zaznamenaného přijetí balíčku schránkou.

**Vstupy:** Mapped[Optional[datetime]]; přesná deklarace/default: sent_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True)

**Výsledek:** Hodnota DonationPackage.sent_at v příslušném modelu; Místní čas zaznamenaného přijetí balíčku schránkou.

**Postup:** Nullable DateTime s pásmem; send služba jej nastaví po úspěchu PUT/existujícího objektu a commitne.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Nedokládá pozdější vyzvednutí, import ani klinickou či výzkumnou použitelnost. Ztracená odpověď může nechat null i po vzdáleném příjmu.

**Návaznosti:** Balicek_out, stav MAX datových balíčků a datový/odvolací schránkový send.

**Čas a souběh:** Je oddělený od ready_at/downloaded_at/deleted_at; při already_sent se vrací dříve uložený čas.

<a id="field-f9s-1bfb374e56d226fc"></a>

## `DonationPackage.send_error`

Zdroj `backend/models/donation.py:188–188`, SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
send_error: Mapped[Optional[str]] = mapped_column(String(48), nullable=True)
```

**Účel:** Poslední uložený důvod neúspěšného schránkového odeslání.

**Vstupy:** Mapped[Optional[str]]; přesná deklarace/default: send_error: Mapped[Optional[str]] = mapped_column(String(48), nullable=True)

**Výsledek:** Hodnota DonationPackage.send_error v příslušném modelu; Poslední uložený důvod neúspěšného schránkového odeslání.

**Postup:** Nullable varchar 48; služba zapisuje oříznutý reason nebo reason:kód, při úspěchu nastaví None.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Neobsahuje URL, obsah nebo tajný token. None není důkaz, že schránka byla kontaktovaná; některé předběžné gate chyby se do pole neukládají.

**Návaznosti:** Zapis_chybu, balicek_out a výběr automaticky opakovatelných chyb.

**Čas a souběh:** Jde o poslední evidenci, nikoli úplný audit všech pokusů. Zápis chyby má vlastní rollback/commit a může sám selhat.

<a id="field-f9s-3c6417ec0c2b746a"></a>

## `DonationSettingsOut.contact_email`

Zdroj `backend/schemas/donation.py:39–39`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
contact_email: Optional[str] = None
```

**Účel:** Vrací vlastnímu přihlášenému dárci současnou uloženou adresu.

**Vstupy:** Optional[str]; přesná deklarace/default: contact_email: Optional[str] = None

**Výsledek:** Hodnota DonationSettingsOut.contact_email v příslušném modelu; Vrací vlastnímu přihlášenému dárci současnou uloženou adresu.

**Postup:** Optional[str] s default None; nastaveni_out čte hodnotu, bez vstupní e-mailové validace.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** None není prázdný řetězec. Tento výstup sám nezaručí vazbu opt-in=false→None při libovolně poškozené DB.

**Návaznosti:** GET/status.settings a odpověď PUT/settings.

**Čas a souběh:** Je to snímek po konkrétním čtení; nevrací seznam adres již zkopírovaných do starších balíčků.

<a id="field-f9s-ab3dd8fe14811e48"></a>

## `DonationSettingsOut.contact_opt_in`

Zdroj `backend/schemas/donation.py:40–40`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
contact_opt_in: bool = False
```

**Účel:** Ukazuje uloženou volbu kontaktu.

**Vstupy:** bool; přesná deklarace/default: contact_opt_in: bool = False

**Výsledek:** Hodnota DonationSettingsOut.contact_opt_in v příslušném modelu; Ukazuje uloženou volbu kontaktu.

**Postup:** Bool default False; služba používá bool uložené hodnoty nebo fallback false.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Výchozí hodnota DTO není důkaz aktuálního souhlasu ani ověřeného věku; nejde o hlavní data_donation consent.

**Návaznosti:** Status a PUT/settings pro nastavení formuláře.

**Čas a souběh:** Mění se samostatným uložením, nikoli přečtením dokumentů nebo samotným preview.

<a id="field-f9s-d4a0522da042dde8"></a>

## `DonationSettingsOut.share_household`

Zdroj `backend/schemas/donation.py:41–41`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
share_household: bool = False
```

**Účel:** Ukazuje uloženou volbu sdílení společného označení.

**Vstupy:** bool; přesná deklarace/default: share_household: bool = False

**Výsledek:** Hodnota DonationSettingsOut.share_household v příslušném modelu; Ukazuje uloženou volbu sdílení společného označení.

**Postup:** Bool default False a žádné samotné household_id v tomto DTO.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** True neprokazuje, že se podařilo pomocný řádek vytvořit a že export klíč skutečně obsahuje.

**Návaznosti:** Status a mobilní formulář kategorií/kontaktu.

**Čas a souběh:** Zobrazuje nastavení budoucí stavby, ne úplný obsah každého historického manifestu.

<a id="field-f9s-91fb92b661a49d29"></a>

## `PackageOut.sent_at`

Zdroj `backend/schemas/donation.py:75–75`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
sent_at: Optional[datetime] = None
```

**Účel:** Přenáší čas přijetí schránkou pro jeden balíček.

**Vstupy:** Optional[datetime]; přesná deklarace/default: sent_at: Optional[datetime] = None

**Výsledek:** Hodnota PackageOut.sent_at v příslušném modelu; Přenáší čas přijetí schránkou pro jeden balíček.

**Postup:** Optional[datetime] default None, hodnota pochází z balicek_out.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Není potvrzení přenosu příjemci výzkumu. Nullable údaj se nenahrazuje epochou nebo aktuálním časem.

**Návaznosti:** GET/packages, status.last_package a případný revocation_package.

**Čas a souběh:** Dává se vedle created/ready/downloaded; odlišné události nejsou zaměnitelné.

<a id="field-f9s-33333ae641565855"></a>

## `PackageOut.send_error`

Zdroj `backend/schemas/donation.py:76–76`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
send_error: Optional[str] = None
```

**Účel:** Přenáší uložený chybový kód odeslání pro srozumitelný klientský výklad.

**Vstupy:** Optional[str]; přesná deklarace/default: send_error: Optional[str] = None

**Výsledek:** Hodnota PackageOut.send_error v příslušném modelu; Přenáší uložený chybový kód odeslání pro srozumitelný klientský výklad.

**Postup:** Optional[str] default None; model jej sám nepřekládá do věty.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Volný str dovoluje i neznámý budoucí kód. Chybějící či neznámý kód se nemá tvářit jako úspěch.

**Návaznosti:** Balicek_out a mobilní důvodové texty.

**Čas a souběh:** Představuje poslední uloženou chybu, může být starší než právě běžící pokus.

<a id="field-f9s-b4f062fc2f13a19c"></a>

## `DonationStatus.dropbox_configured`

Zdroj `backend/schemas/donation.py:94–94`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
dropbox_configured: bool = False
```

**Účel:** Oddělí přijatelně nastavenou adresu schránky od ostatní dostupnosti.

**Vstupy:** bool; přesná deklarace/default: dropbox_configured: bool = False

**Výsledek:** Hodnota DonationStatus.dropbox_configured v příslušném modelu; Oddělí přijatelně nastavenou adresu schránky od ostatní dostupnosti.

**Postup:** Bool default False; K.schranka_nastavena kontroluje pouze URL.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** True není healthcheck, aktivní DNS/TLS ani potvrzené doručení. Skutečný env zde nebyl přečten.

**Návaznosti:** Sluzba.stav a mobilní zobrazení odesílacích akcí.

**Čas a souběh:** Platí pro snímek konfigurace při dotazu; pozdější send může selhat nebo mít jiné nastavení.

<a id="field-f9s-d1f5098b83958c49"></a>

## `DonationStatus.last_sent_at`

Zdroj `backend/schemas/donation.py:96–96`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
last_sent_at: Optional[datetime] = None
```

**Účel:** Ukáže poslední známý čas odeslání datového balíčku tohoto účtu.

**Vstupy:** Optional[datetime]; přesná deklarace/default: last_sent_at: Optional[datetime] = None

**Výsledek:** Hodnota DonationStatus.last_sent_at v příslušném modelu; Ukáže poslední známý čas odeslání datového balíčku tohoto účtu.

**Postup:** Optional datetime default None; callee provede MAX sent_at WHERE kind=data.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Nezahrnuje čas odvolací zprávy a neomezuje dotaz pouze na nyní sent stav. Null znamená žádnou známou evidenci či fallback, ne nulový počet dat.

**Návaznosti:** GET/status a mobilní karta stavu.

**Čas a souběh:** Starý timestamp může zůstat i po změně lokálního stavu balíčku na deleted_revoked.

<a id="field-f9s-7892f01de7291756"></a>

## `DonationStatus.next_send_after`

Zdroj `backend/schemas/donation.py:99–99`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
next_send_after: Optional[datetime] = None
```

**Účel:** Přenese plánovací splatnost při splněných odesílacích bránách.

**Vstupy:** Optional[datetime]; přesná deklarace/default: next_send_after: Optional[datetime] = None

**Výsledek:** Hodnota DonationStatus.next_send_after v příslušném modelu; Přenese plánovací splatnost při splněných odesílacích bránách.

**Postup:** Optional datetime default None; zdrojem je s.next_due_at při URL, dostupnosti, enabled a souhlasu.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Není přesný nejdřívější čas každého retry ani rezervace přenosu. Ready balíčky a odvolání mají samostatné výběry.

**Návaznosti:** Stav a mobilní orientace o dalším automatickém zpracování.

**Čas a souběh:** Výběr scheduleru, build, retry a síť mohou reálné předání posunout; None nevytváří povolení pro vynechání důvodu.

<a id="field-f9s-dc1e25090e1292a6"></a>

## `DonationSettingsIn.contact_email`

Zdroj `backend/schemas/donation.py:129–129`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
contact_email: Optional[str] = Field(default=None, max_length=320)
```

**Účel:** Změní dobrovolnou kontaktní adresu bez zaměnění chybějícího pole za nový text.

**Vstupy:** Optional[str]; přesná deklarace/default: contact_email: Optional[str] = Field(default=None, max_length=320)

**Výsledek:** Hodnota DonationSettingsIn.contact_email v příslušném modelu; Změní dobrovolnou kontaktní adresu bez zaměnění chybějícího pole za nový text.

**Postup:** Optional str default None, max_length 320 a after validator _over_email: strip, prázdno, max 254, jednoduchý regex.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** None při true opt-in ponechá starý e-mail; prázdný řetězec jej smaže. False opt-in jej smaže nezávisle, ale poslaný neplatný text může selhat při validaci už před handlerem.

**Návaznosti:** PUT/settings→uloz_nastaveni; role DonationSettingsIn._em.

**Čas a souběh:** Validace před request handlerem, změna až commit ve službě. Neověřuje doručitelnost a neprovede retroaktivní výmaz starých balíčků.

<a id="field-f9s-072da448c0c6fcf5"></a>

## `DonationSettingsIn.contact_opt_in`

Zdroj `backend/schemas/donation.py:130–130`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
contact_opt_in: Optional[bool] = None
```

**Účel:** Výslovně změní zapnutí dobrovolného kontaktu.

**Vstupy:** Optional[bool]; přesná deklarace/default: contact_opt_in: Optional[bool] = None

**Výsledek:** Hodnota DonationSettingsIn.contact_opt_in v příslušném modelu; Výslovně změní zapnutí dobrovolného kontaktu.

**Postup:** Optional bool default None; None ponechá předchozí hodnotu, false ji vypne a smaže uložený e-mail.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Není to hlavní darovací souhlas. Samotné true a žádná adresa nemusí do balíčku nic přidat; model nekontroluje cross-field úplnost.

**Návaznosti:** PUT/settings, průvodce až po enable a pozdější formulář.

**Čas a souběh:** Samostatný požadavek po enable může selhat; hlavní zapnutí tím není automaticky vráceno.

<a id="field-f9s-22d4ae0a3438bd43"></a>

## `DonationSettingsIn.share_household`

Zdroj `backend/schemas/donation.py:131–131`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
share_household: Optional[bool] = None
```

**Účel:** Výslovně změní sdílení společného serverového označení.

**Vstupy:** Optional[bool]; přesná deklarace/default: share_household: Optional[bool] = None

**Výsledek:** Hodnota DonationSettingsIn.share_household v příslušném modelu; Výslovně změní sdílení společného serverového označení.

**Postup:** Optional bool default None; false vypne, true zapne, None ponechá původní.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Nezadává přímo household_id. Typová konverze standardního BaseModel není strict JSON bool garance.

**Návaznosti:** PUT/settings a builder volající pomocnou serverovou identitu.

**Čas a souběh:** Výsledné nastavení se použije od dalšího sestavování, ne změnou již odeslaného objektu.

<a id="field-f9s-5172113e8f489918"></a>

## `DonationSendOut.status`

Zdroj `backend/schemas/donation.py:187–187`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
status: Literal["sent", "already_sent"]
```

**Účel:** Rozliší nové a dříve zaznamenané přijetí datového balíčku.

**Vstupy:** Literal['sent', 'already_sent']; přesná deklarace/default: status: Literal["sent", "already_sent"]

**Výsledek:** Hodnota DonationSendOut.status v příslušném modelu; Rozliší nové a dříve zaznamenané přijetí datového balíčku.

**Postup:** Povinný Literal sent/already_sent, bez defaultu.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Schéma nevynucuje nenull sent_at při sent a nepotvrzuje vyzvednutí či import.

**Návaznosti:** Schránkový callee odesli_balicek.

**Čas a souběh:** Already_sent může pouze vrátit starší uložený výsledek bez nového síťového PUT.

<a id="field-f9s-5c8747adad3c3362"></a>

## `DonationSendOut.sent_at`

Zdroj `backend/schemas/donation.py:188–188`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
sent_at: Optional[datetime] = None
```

**Účel:** Čas místní evidence přijetí datového balíčku schránkou.

**Vstupy:** Optional[datetime]; přesná deklarace/default: sent_at: Optional[datetime] = None

**Výsledek:** Hodnota DonationSendOut.sent_at v příslušném modelu; Čas místní evidence přijetí datového balíčku schránkou.

**Postup:** Optional datetime default None, bez samostatného výpočtu v modelu.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Null neznamená epochu ani důkaz neexistence vzdálené kopie. Nejde o čas výzkumného provedení.

**Návaznosti:** Příslušná sent nebo already_sent odpověď služby.

**Čas a souběh:** Při opakování může zůstat původní datum; nová kontrola modelu čas neposouvá.

<a id="field-f9s-539d83f6d63f49b8"></a>

## `RevocationSentOut.status`

Zdroj `backend/schemas/donation.py:192–192`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
status: Literal["sent", "already_sent"]
```

**Účel:** Rozliší nové a dříve zaznamenané přijetí odvolací zprávy.

**Vstupy:** Literal['sent', 'already_sent']; přesná deklarace/default: status: Literal["sent", "already_sent"]

**Výsledek:** Hodnota RevocationSentOut.status v příslušném modelu; Rozliší nové a dříve zaznamenané přijetí odvolací zprávy.

**Postup:** Povinný Literal sent/already_sent, bez defaultu.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Schéma nevynucuje nenull sent_at při sent a nepotvrzuje vyzvednutí či import.

**Návaznosti:** Schránkový callee odesli_odvolani.

**Čas a souběh:** Already_sent může pouze vrátit starší uložený výsledek bez nového síťového PUT.

<a id="field-f9s-b8242e0e0b952736"></a>

## `RevocationSentOut.sent_at`

Zdroj `backend/schemas/donation.py:193–193`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
sent_at: Optional[datetime] = None
```

**Účel:** Čas místní evidence přijetí odvolací zprávy schránkou.

**Vstupy:** Optional[datetime]; přesná deklarace/default: sent_at: Optional[datetime] = None

**Výsledek:** Hodnota RevocationSentOut.sent_at v příslušném modelu; Čas místní evidence přijetí odvolací zprávy schránkou.

**Postup:** Optional datetime default None, bez samostatného výpočtu v modelu.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Null neznamená epochu ani důkaz neexistence vzdálené kopie. Nejde o čas výzkumného provedení.

**Návaznosti:** Příslušná sent nebo already_sent odpověď služby.

**Čas a souběh:** Při opakování může zůstat původní datum; nová kontrola modelu čas neposouvá.

<a id="field-f9s-07f8b355bbd73fdb"></a>

## `DonationRevocationSendOut.revocation`

Zdroj `backend/schemas/donation.py:198–198`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
revocation: Optional[RevocationSentOut] = None
```

**Účel:** Oddělený výsledek doručení odvolací zprávy.

**Vstupy:** Optional[RevocationSentOut]; přesná deklarace/default: revocation: Optional[RevocationSentOut] = None

**Výsledek:** Hodnota DonationRevocationSendOut.revocation v příslušném modelu; Oddělený výsledek doručení odvolací zprávy.

**Postup:** Optional RevocationSentOut default None; neprázdný objekt nese vlastní stav a čas.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** None může doprovodit již dokončené mazání dat; nelze celou akci popsat jako neprovedenou.

**Návaznosti:** POST/revocation/send a mobilní vysvětlení výsledku.

**Čas a souběh:** Zpráva se odesílá po samostatných DELETE a commitech; nemá s nimi společný rollback.

<a id="field-f9s-b963d4a57a3633b4"></a>

## `DonationRevocationSendOut.reason_code_if_null`

Zdroj `backend/schemas/donation.py:199–199`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
reason_code_if_null: Optional[str] = None
```

**Účel:** Vysvětlí, proč není výsledek odvolací zprávy dostupný.

**Vstupy:** Optional[str]; přesná deklarace/default: reason_code_if_null: Optional[str] = None

**Výsledek:** Hodnota DonationRevocationSendOut.reason_code_if_null v příslušném modelu; Vysvětlí, proč není výsledek odvolací zprávy dostupný.

**Postup:** Optional str default None, např. no_identity, no_recipients nebo package_not_ready podle služby.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Model sám nehlídá vztah reason↔revocation a neuzavírá kódy Enumem. None není nezávislý důkaz doručení.

**Návaznosti:** Callee odvolacího send a mapování mobilních důvodů.

**Čas a souběh:** Důvod patří právě tomuto pokusu, nemusí platit po doplnění příjemců či obnovení připojení.

<a id="field-f9s-c6aed4be3d5e6de7"></a>

## `DonationRevocationSendOut.drops_deleted`

Zdroj `backend/schemas/donation.py:201–201`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
drops_deleted: int = 0
```

**Účel:** Počet datových objektů, u nichž schránka v tomto volání odpověděla 204.

**Vstupy:** int; přesná deklarace/default: drops_deleted: int = 0

**Výsledek:** Hodnota DonationRevocationSendOut.drops_deleted v příslušném modelu; Počet datových objektů, u nichž schránka v tomto volání odpověděla 204.

**Postup:** Int default 0; služba zvýší za výsledek deleted.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Není to počet všech vymazaných záznamů výzkumné DB ani právně potvrzené odstranění kopií. Schéma nemá ge 0.

**Návaznosti:** Výsledek _smaz_ve_schrance v odesli_odvolani.

**Čas a souběh:** Čítá tento průchod; již smazané objekty mohou při dalším pokusu spadat do not_found.

<a id="field-f9s-185f9c314e74c381"></a>

## `DonationRevocationSendOut.drops_not_found`

Zdroj `backend/schemas/donation.py:204–204`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
drops_not_found: int = 0
```

**Účel:** Počet objektů, které schránka při pokusu nenašla.

**Vstupy:** int; přesná deklarace/default: drops_not_found: int = 0

**Výsledek:** Hodnota DonationRevocationSendOut.drops_not_found v příslušném modelu; Počet objektů, které schránka při pokusu nenašla.

**Postup:** Int default 0; služba zvyšuje při DELETE 404 a lokálně je označí deleted_revoked.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Nedá se určit, zda objekt výzkumník vyzvedl, nebo byl smazán dříve. Schéma nemá samostatnou nezápornost.

**Návaznosti:** Odesli_odvolani a UI vysvětlení nutnosti odvolací zprávy.

**Čas a souběh:** Je to výsledek požadavku v daném okamžiku, nikoli historická událost výzkumného převzetí.

<a id="field-f9s-136b047e2294eb60"></a>

## `DonationRevocationSendOut.drops_failed`

Zdroj `backend/schemas/donation.py:206–206`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
drops_failed: int = 0
```

**Účel:** Počet právě zkoušených vzdálených výmazů, které se nepodařily.

**Vstupy:** int; přesná deklarace/default: drops_failed: int = 0

**Výsledek:** Hodnota DonationRevocationSendOut.drops_failed v příslušném modelu; Počet právě zkoušených vzdálených výmazů, které se nepodařily.

**Postup:** Int default 0; zahrne síť/odmítnutí a nečitelné tajemství pro odvození tokenu.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Není počet všech budoucích chyb ani záruka, že se každý problém automaticky opraví. Schéma nehlídá součet čítačů.

**Návaznosti:** Odvolací služba a následné opakování.

**Čas a souběh:** Neúspěšné řádky mohou zůstat sent pro další pokus; jiné výmazy už mohly být commitnuté.

<a id="field-f9s-b1877e0c49402175"></a>

## `DonationDocumentOut.id`

Zdroj `backend/schemas/donation.py:210–210`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
id: str
```

**Účel:** Stabilní identifikátor jednoho textového dokumentu.

**Vstupy:** str; přesná deklarace/default: id: str

**Výsledek:** Hodnota DonationDocumentOut.id v příslušném modelu; Stabilní identifikátor jednoho textového dokumentu.

**Postup:** Povinný str bez min_length v DTO; helper vyžaduje neprázdný text a jedinečnost v sadě.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Není ID souhlasu v DB ani důkaz podpisu. Samotný model neověří unikátnost celé sady.

**Návaznosti:** DocumentsOut.documents a mobilní výběr dokumentu.

**Čas a souběh:** Význam je v kombinaci s vrácenou verzí a jazykem, ne jen se samotným textovým ID.

<a id="field-f9s-6138560560e45a0f"></a>

## `DonationDocumentOut.title`

Zdroj `backend/schemas/donation.py:211–211`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
title: str
```

**Účel:** Čitelný titulek konkrétního dokumentu.

**Vstupy:** str; přesná deklarace/default: title: str

**Výsledek:** Hodnota DonationDocumentOut.title v příslušném modelu; Čitelný titulek konkrétního dokumentu.

**Postup:** Povinný str; neprázdnost ověří dokumentový helper.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Titulek neověřuje právní účinnost ani schválení obsahu.

**Návaznosti:** GET/documents a mobilní seznam/nadpis dokumentu.

**Čas a souběh:** Jde o text načtené lokalizované verze; jeho změna se projeví při dalším načtení.

<a id="field-f9s-e1ecf67b2b192377"></a>

## `DonationDocumentOut.body_markdown`

Zdroj `backend/schemas/donation.py:212–212`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
body_markdown: str
```

**Účel:** Celé tělo dokumentu v Markdown podobě.

**Vstupy:** str; přesná deklarace/default: body_markdown: str

**Výsledek:** Hodnota DonationDocumentOut.body_markdown v příslušném modelu; Celé tělo dokumentu v Markdown podobě.

**Postup:** Povinný str; helper vyžaduje alespoň neprázdný obsah po strip.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Tento DTO obsah nerediguje, nesanitizuje a nevykresluje. Přítomnost textu není uložený souhlas.

**Návaznosti:** Dokumentový JSON a mobilní prosty_markdown renderer, který vlastní mobilní větev.

**Čas a souběh:** Posuzuje se s verzí/jazykem, nikoli jako živá dohoda automaticky měněná tímto modelem.

<a id="field-f9s-b94b80c42c17ff8e"></a>

## `DonationDocumentsOut.status`

Zdroj `backend/schemas/donation.py:217–217`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
status: Literal["draft", "approved", "unavailable"]
```

**Účel:** Rozliší návrh textů, deklarované schválení a nedostupnost.

**Vstupy:** Literal['draft', 'approved', 'unavailable']; přesná deklarace/default: status: Literal["draft", "approved", "unavailable"]

**Výsledek:** Hodnota DonationDocumentsOut.status v příslušném modelu; Rozliší návrh textů, deklarované schválení a nedostupnost.

**Postup:** Povinný Literal draft/approved/unavailable; helper přijímá první dva ze souboru a poslední vytváří při chybě.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Approved je hodnota JSON, nikoli samostatné právní nebo klinické posouzení. Unavailable se nesmí prezentovat jako platná prázdná sada.

**Návaznosti:** GET/documents a mobilní zobrazení označení návrhu.

**Čas a souběh:** Stav patří načtené verzi textu, ne celé verzi aplikace nebo nasazení schránky.

<a id="field-f9s-b5a58af8172d1288"></a>

## `DonationDocumentsOut.version`

Zdroj `backend/schemas/donation.py:218–218`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
version: Optional[str] = None
```

**Účel:** Verze skutečně načtené sady dokumentů.

**Vstupy:** Optional[str]; přesná deklarace/default: version: Optional[str] = None

**Výsledek:** Hodnota DonationDocumentsOut.version v příslušném modelu; Verze skutečně načtené sady dokumentů.

**Postup:** Optional str default None; helper u použitelného souboru vyžaduje neprázdný str.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Není číslo migrace, APK ani automaticky consent_version. None při unavailable není nula.

**Návaznosti:** Dokumentový helper a klientská hlavička sady.

**Čas a souběh:** Dává se vedle jazyka; staré přečtení této verze není nový doložený souhlas s pozdějším textem.

<a id="field-f9s-1f49195b8d9bdd2f"></a>

## `DonationDocumentsOut.lang`

Zdroj `backend/schemas/donation.py:219–219`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
lang: str
```

**Účel:** Jazyk sady, kterou server skutečně vrací.

**Vstupy:** str; přesná deklarace/default: lang: str

**Výsledek:** Hodnota DonationDocumentsOut.lang v příslušném modelu; Jazyk sady, kterou server skutečně vrací.

**Postup:** Povinný str; helper vybírá cs/en/sk a při chybě může vrátit fallback cs.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Nemusí být shodný s původním query lang nebo jazykem telefonu. DTO samo nemá Literal allowlist.

**Návaznosti:** GET/documents query→normalizuj_jazyk→dokumenty.

**Čas a souběh:** Při unavailable vrací normalizovaný požadovaný jazyk, i když se soubory nepodařilo načíst.

<a id="field-f9s-f45313e75452c0ed"></a>

## `DonationDocumentsOut.documents`

Zdroj `backend/schemas/donation.py:220–220`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
documents: list[DonationDocumentOut] = Field(default_factory=list)
```

**Účel:** Seznam konkrétních textů jedné sady.

**Vstupy:** list[DonationDocumentOut]; přesná deklarace/default: documents: list[DonationDocumentOut] = Field(default_factory=list)

**Výsledek:** Hodnota DonationDocumentsOut.documents v příslušném modelu; Seznam konkrétních textů jedné sady.

**Postup:** List DonationDocumentOut s default_factory=list, samostatný nový seznam každé instance.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** DTO dovoluje prázdný seznam; helper jej u draft/approved odmítne a vrací jej pro unavailable. Nejde o implicitně schválenou prázdnou sadu.

**Návaznosti:** Dokumentový helper a mobilní seznam/detail.

**Čas a souběh:** Položky pocházejí z jednoho načteného souboru; nejsou důkaz provedení navazujících právních kroků.

<a id="field-f9s-9fb2f9d3b47de0d8"></a>

## `DonationDocumentsOut.reason_code`

Zdroj `backend/schemas/donation.py:221–221`, SHA-256 `8c2794e32ab2446c3c34bae67495c4f2ce0ede8801f2f41b01e6986fb246ad93`.

```python
reason_code: Optional[str] = None
```

**Účel:** Důvod nedostupnosti sady dokumentů.

**Vstupy:** Optional[str]; přesná deklarace/default: reason_code: Optional[str] = None

**Výsledek:** Hodnota DonationDocumentsOut.reason_code v příslušném modelu; Důvod nedostupnosti sady dokumentů.

**Postup:** Optional str default None, helper při fallback selhání vrací documents_unavailable.

**Vedlejší účinky:** Samotná deklarace pole neprovádí DB zápis, síť, souhlas nebo výzkumný výmaz; změnu provádí uvedený callee.

**Chyby a meze:** Neznámý budoucí důvod nesmí být zaměněn za approved. Samotný model nehlídá vztah ke status.

**Návaznosti:** GET/documents a klientský prázdný/chybový stav.

**Čas a souběh:** Po úspěšném budoucím načtení se vrací None; není trvalou překážkou hlavní funkce.

## Validátory a doplňkové výrazy

Tři vazby `_iv` připojují původní intervalové pravidlo k SettingsIn, PreviewIn a EnableIn. Nová `_em` připojuje `_over_email` k contact_email. Není to další samostatná aplikací pojmenovaná funkce: jde o registraci existujícího callee. Výchozí vynechané hodnoty se bez validate_default standardně nevalidují. Přesné pořadí a chování je doložené [oficiální dokumentací Pydantic 2.6](https://pydantic.dev/docs/validation/2.6/concepts/validators/).

List comprehension ve výpisu převádí každý vlastní řádek přes balicek_out. Set comprehension v migračním `_columns` vybere jedinečná jména sloupců z introspekce. Oba výrazy jsou podrobně vysvětlené v rodičovských funkcích a nejsou přičítané jako nové raw jednotky.
