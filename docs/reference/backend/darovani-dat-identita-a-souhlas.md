# Identita, souhlas, příjemci a výběr darovaných dat: úplná reference

[Technický tok](../../technika/darovani-dat-balicky.md) · [Datový formát](../../technika/darovani-dat-format.md) · [Provoz](../../provoz/darovani-dat-exporter.md) · [API](../../api/darovani-dat.md)

Tato část má 31 vlastních zdrojových definic. Každá má samostatně popsaných osm významových oblastí. Generované dataclass metody a doplňková pole nejsou nové ručně napsané funkce. Jde o čtení zdrojového stavu 25. října 2026, nikoli provedení exportu, databáze, šifrování nebo přístupu k účtu. Všechny definice patří do společné funkce darování dat; kritéria a nevykonané příklady jsou vedené v pracovní evidenci.

## Modul `identita`

[`Tajemstvi`](#symbol-30499a8e475a8e2f) · [`TajemstviNecitelne`](#symbol-86ca1a35f9ec591a) · [`vygeneruj_posun`](#symbol-92327297fe4221a7) · [`vygeneruj_odvolaci_kod`](#symbol-bede7cb60f29bfd8) · [`dukaz_odvolani`](#symbol-40ff483fb462d8f7) · [`event_uid`](#symbol-bf5088bb47fe1a0d) · [`nove_tajemstvi`](#symbol-d6cb82fe9032e717) · [`zasifruj`](#symbol-076daa85a9d8c4a2) · [`rozsifruj`](#symbol-2ab117ccdb47860d) · [`aktivni_identita`](#symbol-5b9e0ddc1aabdef5) · [`zaloz_identitu`](#symbol-63815a7f30f15e67) · [`odvolej`](#symbol-ccd88c3334053d57)

<a id="symbol-30499a8e475a8e2f"></a>
### `Tajemstvi`

**ID:** `SYMBOL-30499a8e475a8e2f` · **Zdroj:** `backend/services/donation/identita.py:30` · **Konec těla:** 33

**Pravidla:** [CALC-DONATION-IDENTITY](../../technika/darovani-dat-format.md#calc-donation-identity)

```python
class Tajemstvi:
```

**Účel:** Drží soukromé hodnoty jedné identity dárce odděleně od veřejného donor_id.

**Vstupy a předpoklady:** hmac_key bytes, shift_days int a revocation_code str; dataclass constructor sám typy nevaliduje.

**Výstup:** Frozen dataclass se třemi poli.

**Postup a větve:** Generovaný konstruktor uchová předané hodnoty; používané hodnoty generuje nove_tajemstvi nebo kontroluje rozsifruj.

**Vedlejší účinky:** V paměti existuje tajný HMAC klíč a odvolací kód; třída sama nezapisuje.

**Chyby a meze:** Frozen obal není kryptografická ochrana paměti a neprokazuje správné uložení serverového klíče.

**Volající a návaznosti:** nove_tajemstvi, rozsifruj, pseudonymizace, sestav_soubory a odvolání.

**Čas a souběh:** Hodnoty musí zůstat stejné po životnost identity; nové zapnutí po odvolání zakládá jinou identitu.

<a id="symbol-86ca1a35f9ec591a"></a>
### `TajemstviNecitelne`

**ID:** `SYMBOL-86ca1a35f9ec591a` · **Zdroj:** `backend/services/donation/identita.py:36` · **Konec těla:** 37

**Pravidla:** [CALC-DONATION-IDENTITY](../../technika/darovani-dat-format.md#calc-donation-identity)

```python
class TajemstviNecitelne(Exception):
```

**Účel:** Zabrání tichému nahrazení nečitelného tajemství novým klíčem.

**Vstupy a předpoklady:** Textový kód decrypt_failed, missing_keys nebo invalid_values.

**Výstup:** Vlastní typ Exception.

**Postup a větve:** Pouhá podtřída pro explicitní odmítnutí struktury.

**Vedlejší účinky:** Sama nic negeneruje ani nemění databázi.

**Chyby a meze:** Neznamená, že každý vstup byl skutečně šifrovaný; validní legacy plaintext struktura může po decrypt_json projít validací.

**Volající a návaznosti:** rozsifruj; zapnout, _postav a odvolat řeší tento typ rozdílně.

**Čas a souběh:** Synchronní chyba před následnou exportní transformací.

<a id="symbol-92327297fe4221a7"></a>
### `vygeneruj_posun`

**ID:** `SYMBOL-92327297fe4221a7` · **Zdroj:** `backend/services/donation/identita.py:40` · **Konec těla:** 42

**Pravidla:** [CALC-DONATION-IDENTITY](../../technika/darovani-dat-format.md#calc-donation-identity)

```python
def vygeneruj_posun() -> int:
```

**Účel:** Vybere záporný počet celých týdnů pro kalendář identity.

**Vstupy a předpoklady:** Systémový zdroj secrets.randbelow; nemá argument.

**Výstup:** Celé dny -7*k pro k52 až 520 včetně, tedy -364 až-3640.

**Postup a větve:** randbelow469 přičte 52 a násobí-7.

**Vedlejší účinky:** Spotřebuje náhodnost; žádná síť nebo DB.

**Chyby a meze:** Zdrojem kódu je rozsah týdnů, nikoli přesný počet kalendářních roků nebo důkaz anonymity.

**Volající a návaznosti:** nove_tajemstvi; samostatně čtené pseudonymizační testy.

**Čas a souběh:** Jednorázově pro novou identitu; nedělá se znovu pro každý balíček stejné identity.

<a id="symbol-bede7cb60f29bfd8"></a>
### `vygeneruj_odvolaci_kod`

**ID:** `SYMBOL-bede7cb60f29bfd8` · **Zdroj:** `backend/services/donation/identita.py:45` · **Konec těla:** 48

**Pravidla:** [CALC-DONATION-IDENTITY](../../technika/darovani-dat-format.md#calc-donation-identity)

```python
def vygeneruj_odvolaci_kod() -> str:
```

**Účel:** Vytvoří náhodný textový kód pro pozdější odvolání u příjemce.

**Vstupy a předpoklady:** 20 náhodných bajtů ze secrets.token_bytes.

**Výstup:** 32 base32 znaků v 8 skupinách po 4, spojených sedmi pomlčkami.

**Postup a větve:** Base32 encode ASCII, odstranění paddingu=, rozdělení po 4.

**Vedlejší účinky:** V paměti vznikne tajný kód; tato funkce jej nikam neukládá ani nevypisuje.

**Chyby a meze:** Nemá vlastní catch náhodnostních nebo kódovacích chyb; kód je citlivý údaj, nikoli veřejný identifikátor.

**Volající a návaznosti:** nove_tajemstvi; později enable/odvolání vrací kód podle svého stavu.

**Čas a souběh:** Pouze tvorba nové identity; ztracené doručení jednorázového enable výsledku se zde neřeší.

<a id="symbol-40ff483fb462d8f7"></a>
### `dukaz_odvolani`

**ID:** `SYMBOL-40ff483fb462d8f7` · **Zdroj:** `backend/services/donation/identita.py:51` · **Konec těla:** 53

**Pravidla:** [CALC-DONATION-IDENTITY](../../technika/darovani-dat-format.md#calc-donation-identity)

```python
def dukaz_odvolani(code: str) -> str:
```

**Účel:** Odvodí veřejný porovnávací otisk z přesného odvolacího kódu.

**Vstupy a předpoklady:** Code str; mezery, velikost písmen a pomlčky se zde nijak neupravují.

**Výstup:** sha256: následované 64 hex znaky.

**Postup a větve:** SHA256 UTF-8 řetězce gb-revoke-v1: + code.

**Vedlejší účinky:** Žádný zápis nebo síť; alokace nového řetězce.

**Chyby a meze:** Není ověření oprávnění nebo existence identity; nesprávný typ může vyhodit chybu.

**Volající a návaznosti:** zaloz_identitu pro revocation_code_hash; sestav_soubory a _soubory_odvolani pro withdrawal_proof.

**Čas a souběh:** Stabilní pouze pro stejný přesný kód a prefix; žádná časová složka.

<a id="symbol-bf5088bb47fe1a0d"></a>
### `event_uid`

**ID:** `SYMBOL-bf5088bb47fe1a0d` · **Zdroj:** `backend/services/donation/identita.py:56` · **Konec těla:** 59

**Pravidla:** [CALC-DONATION-IDENTITY](../../technika/darovani-dat-format.md#calc-donation-identity)

```python
def event_uid(hmac_key: bytes, tabulka: str, zdroj_id) -> str:
```

**Účel:** Převede tabulku a zdrojový řádek na stabilní pseudonymní identifikátor v rámci tajného klíče.

**Vstupy a předpoklady:** Bytes HMAC klíče, text tabulky a zdroj_id serializovaný f-stringem.

**Výstup:** Prvních 32 hex znaků HMAC-SHA256, tedy 128bitový výřez.

**Postup a větve:** Zpráva je tabulka:id v UTF-8; HMAC SHA256; hexdigest[:32].

**Vedlejší účinky:** Pouze paměť; neukládá zdrojové ID do výsledného řetězce.

**Chyby a meze:** Nevynucuje délku klíče nebo oddělení vstupů; neposkytuje matematickou bezkoliznost ani anonymitu. Běžné tabulky a ID vybírají vlastní callery.

**Volající a návaznosti:** pseudonym._udalost/_denni/_profil/_odkazy a tombstones v pseudonymizuj.

**Čas a souběh:** Stejný klíč+tabulka+ID dává stejné UID mezi balíčky; nový klíč naruší tuto identitu.

<a id="symbol-d6cb82fe9032e717"></a>
### `nove_tajemstvi`

**ID:** `SYMBOL-d6cb82fe9032e717` · **Zdroj:** `backend/services/donation/identita.py:62` · **Konec těla:** 63

**Pravidla:** [CALC-DONATION-IDENTITY](../../technika/darovani-dat-format.md#calc-donation-identity)

```python
def nove_tajemstvi() -> Tajemstvi:
```

**Účel:** Sestaví všechny tři náhodné soukromé hodnoty nové identity.

**Vstupy a předpoklady:** Systémová náhodnost; bez argumentů.

**Výstup:** Tajemstvi s 32 B klíčem, záporným týdenním posunem a odvolacím kódem.

**Postup a větve:** Token_bytes32, vygeneruj_posun, vygeneruj_odvolaci_kod; potom konstrukce dataclass.

**Vedlejší účinky:** Jen nová citlivá paměť; žádný DB commit.

**Chyby a meze:** Chyba některého generátoru propaguje; použití pro standalonepreview úmyslně vytváří jinou dočasnou identitu než skutečný dárce.

**Volající a návaznosti:** zaloz_identitu a sluzba.nahled.

**Čas a souběh:** Identita dárce jednou; preview při každém náhledu nové tajemství bez persistence.

<a id="symbol-076daa85a9d8c4a2"></a>
### `zasifruj`

**ID:** `SYMBOL-076daa85a9d8c4a2` · **Zdroj:** `backend/services/donation/identita.py:66` · **Konec těla:** 71

**Pravidla:** [CALC-DONATION-IDENTITY](../../technika/darovani-dat-format.md#calc-donation-identity)

```python
def zasifruj(t: Tajemstvi) -> dict:
```

**Účel:** Zabalí tajemství identity do aplikačního šifrovaného JSON pro databázi.

**Vstupy a předpoklady:** Tajemstvi; vnější field_crypto bere serverový obalový klíč z nastavení.

**Výstup:** Výsledek encrypt_json obsahující šifrovanou JSON obálku.

**Postup a větve:** Klíč převede base64, shift na int a code nechá textem; deleguje encrypt_json.

**Vedlejší účinky:** Provádí šifrování v paměti; sama necommitne žádný řádek.

**Chyby a meze:** FieldCryptoError nebo serializační chyby propagují. Nezaměňuje se obalový serverový klíč s per-identitním HMAC klíčem.

**Volající a návaznosti:** zaloz_identitu při vytvoření DonationIdentity.secret_enc.

**Čas a souběh:** Nový zápis; automatická migrace/rotace obalového klíče v tomto modulu není.

<a id="symbol-2ab117ccdb47860d"></a>
### `rozsifruj`

**ID:** `SYMBOL-2ab117ccdb47860d` · **Zdroj:** `backend/services/donation/identita.py:74` · **Konec těla:** 88

**Pravidla:** [CALC-DONATION-IDENTITY](../../technika/darovani-dat-format.md#calc-donation-identity)

```python
def rozsifruj(enc) -> Tajemstvi:
```

**Účel:** Přečte a přísně zkontroluje strukturu tajemství bez náhradního generování.

**Vstupy a předpoklady:** Enc libovolné hodnoty předané decrypt_json.

**Výstup:** Tajemstvi při platné struktuře; jinak TajemstviNecitelne.

**Postup a větve:** Odmítne nedict nebo _enc; dekóduje validní base64; vyžaduje klíč 32 B, shift int nebool záporný násobek 7 a code str.

**Vedlejší účinky:** Čte obalový klíč přes helper; žádná změna identity nebo DB.

**Chyby a meze:** Rozlišuje decrypt_failed/missing_keys/invalid_values. Nekontroluje generovaný rozsah 52..520 týdnů ani tvar či neprázdnost code; validní plaintext dict může projít.

**Volající a návaznosti:** zapnout při dosud nezobrazeném kódu, _postav a odvolat.

**Čas a souběh:** Synchronní před použitím pro UID; chyba nesmí sama vytvořit nový HMAC klíč.

<a id="symbol-5b9e0ddc1aabdef5"></a>
### `aktivni_identita`

**ID:** `SYMBOL-5b9e0ddc1aabdef5` · **Zdroj:** `backend/services/donation/identita.py:91` · **Konec těla:** 98

**Pravidla:** [CALC-DONATION-IDENTITY](../../technika/darovani-dat-format.md#calc-donation-identity)

```python
async def aktivni_identita(db: AsyncSession, user_id: int) -> Optional[DonationIdentity]:
```

**Účel:** Najde aktivní identitu konkrétního uživatele.

**Vstupy a předpoklady:** AsyncSession a user_id; aktivní stav z modelové konstanty.

**Výstup:** DonationIdentity nebo None.

**Postup a větve:** SELECT filtrován user_id a state=active; scalar_one_or_none.

**Vedlejší účinky:** Pouze čtení DB; bez commit nebo row lock.

**Chyby a meze:** DB chyba nebo více aktivních řádků propaguje; běžnou kardinalitu chrání modelový částečný unique index.

**Volající a návaznosti:** stav, zapnout, zaloz_balicek a odvolat.

**Čas a souběh:** Async čtení se samo neserializuje s paralelním zapnutím či odvoláním.

<a id="symbol-63815a7f30f15e67"></a>
### `zaloz_identitu`

**ID:** `SYMBOL-63815a7f30f15e67` · **Zdroj:** `backend/services/donation/identita.py:101` · **Konec těla:** 114

**Pravidla:** [CALC-DONATION-IDENTITY](../../technika/darovani-dat-format.md#calc-donation-identity)

```python
async def zaloz_identitu(db: AsyncSession, user_id: int) -> tuple[DonationIdentity, Tajemstvi]:
```

**Účel:** Založí novou databázovou identitu s nezávislým donor UUID.

**Vstupy a předpoklady:** AsyncSession a user_id; náhodnost a aplikační field crypto.

**Výstup:** Dvojice DonationIdentity a její Tajemstvi.

**Postup a větve:** Nové tajemství; UUID4; encryptedsecret a hashcode; active a package_seq0; db.add a flush.

**Vedlejší účinky:** Přidá a flushne řádek; commit zůstává callerovi.

**Chyby a meze:** Kryptografické, DB nebo unique-index chyby propagují; bez samostatného zotavení a bez opětovného generování pro již existující identitu.

**Volající a návaznosti:** sluzba.zapnout pouze při nenalezené aktivní identitě.

**Čas a souběh:** Flush není dokončený commit; souběžné enable chrání až databázový invariant, nikoli tento helper.

<a id="symbol-ccd88c3334053d57"></a>
### `odvolej`

**ID:** `SYMBOL-ccd88c3334053d57` · **Zdroj:** `backend/services/donation/identita.py:117` · **Konec těla:** 119

**Pravidla:** [CALC-DONATION-IDENTITY](../../technika/darovani-dat-format.md#calc-donation-identity)

```python
def odvolej(ident: DonationIdentity) -> None:
```

**Účel:** Označí předanou identitu za odvolanou a zaznamená skutečný UTC čas.

**Vstupy a předpoklady:** ORM DonationIdentity.

**Výstup:** None; změněný objekt v aktuální session.

**Postup a větve:** Nastaví state=revoked a revoked_at=datetime.now(timezone.utc).

**Vedlejší účinky:** Mutace ORM instance bez commit, bez mazání tajemství nebo souboru.

**Chyby a meze:** Neověřuje vlastnictví, souhlas ani stav příjemce; tyto kroky vlastní sluzba.odvolat.

**Volající a návaznosti:** sluzba.odvolat před flush a tvorbou odvolacího balíčku.

**Čas a souběh:** Synchronní dílčí krok větší transakce; nemá zámek běžícího builderu.

### Datová pole a konstanty modulu

| Vlastník | Pole | Typ / výchozí deklarace | Význam |
|---|---|---|---|
| `<module>` | `ODVOLANI_PREFIX` | `'gb-revoke-v1:'` | Přesný doménový prefix gb-revoke-v1: před odvolacím kódem pro SHA-256 důkaz. |
| `Tajemstvi` | `hmac_key` | `bytes` | Tajný náhodný klíč 32 bajtů pro stabilní HMAC UID jedné darovací identity; nepatří do balíčku. |
| `Tajemstvi` | `shift_days` | `int` | Záporný posun v celých týdnech; generátor -364 až -3640 dnů, čtečka ověřuje jen záporný násobek sedmi. |
| `Tajemstvi` | `revocation_code` | `str` | Samostatný odvolací kód; nový generátor 160 bitů v base32 po skupinách. Nikdy jej neodvozovat z donor UUID. |

## Modul `konfigurace`

[`Prijemce`](#symbol-8c63ac83b4684a49) · [`Dostupnost`](#symbol-904d52069d33a61a) · [`otisk`](#symbol-bebe7c198448a92d) · [`otisk_kratky`](#symbol-cdc648549173ac62) · [`sifrovani_dostupne`](#symbol-4afbaa3b03fda95d) · [`_platny_age`](#symbol-9178a4858c9a5973) · [`_z_env`](#symbol-399ecb97b0f5e642) · [`nacti_prijemce`](#symbol-5798d1ebe7eb60dc) · [`dostupnost_serveru`](#symbol-e1e1e88368c2847e) · [`prijemci_pro_odvolani`](#symbol-a737ea80ce7e7639) · [`adresa_schranky`](#symbol-78125c4a14d7a3cf) · [`schranka_nastavena`](#symbol-e025a36959853b4e)

<a id="symbol-8c63ac83b4684a49"></a>

### `Prijemce`

**ID:** `SYMBOL-8c63ac83b4684a49` · **Zdroj:** `backend/services/donation/konfigurace.py:52–55`.

```python
class Prijemce:
```

**Účel:** Spojuje popisek veřejného příjemce, jeho age klíč a vypočtený otisk.

**Vstupy:** Label, recipient a fingerprint jako tři textová pole.

**Výstup:** Frozen dataclass; konstruktor sám neparsuje klíč.

**Postup a větve:** Uchová trojici dodanou nacti_prijemce nebo jiným callerem.

**Vedlejší účinky:** Žádné I/O při samotné konstrukci.

**Chyby a meze:** Frozen není hluboká kryptografická validace; přesnost fingerprintu zajišťuje loader.

**Volající a souvislosti:** nacti_prijemce; dostupnost, sestav_soubory a odvolací cesta příjemce spotřebují.

**Čas a souběh:** Paměťový snapshot příjemců; builder jej v závěru znovu nenačítá.

<a id="symbol-904d52069d33a61a"></a>

### `Dostupnost`

**ID:** `SYMBOL-904d52069d33a61a` · **Zdroj:** `backend/services/donation/konfigurace.py:59–63`.

```python
class Dostupnost:
```

**Účel:** Předá oddělený serverový availability stav a seznam příjemců.

**Vstupy:** Available bool, reason_code a volitelný list recipients/env override flag.

**Výstup:** Mutable dataclass; nový prázdný list z default_factory.

**Postup a větve:** Uchová výsledek dostupnost_serveru.

**Vedlejší účinky:** Samotný obal nemá DB nebo síť.

**Chyby a meze:** Available je serverová konfigurace, nikoli souhlas, zapnutí konkrétního uživatele nebo úspěšné šifrování skutečného balíčku.

**Volající a souvislosti:** dostupnost_serveru; stav, zapnout, _postav a routerový kontext.

**Čas a souběh:** Snapshot v okamžiku kontroly; není vazba na pozdější změnu nastavení nebo klíčů.

<a id="symbol-bebe7c198448a92d"></a>

### `otisk`

**ID:** `SYMBOL-bebe7c198448a92d` · **Zdroj:** `backend/services/donation/konfigurace.py:66–68`.

```python
def otisk(recipient: str) -> str:
```

**Účel:** Vypočítá dlouhý otisk textového veřejného age příjemce.

**Vstupy:** Recipient str; nejprve trim.

**Výstup:** sha256: +64 hex SHA256 řetězce.

**Postup a větve:** Strip, encode UTF-8, SHA256 hexdigest.

**Vedlejší účinky:** Jen nový řetězec v paměti.

**Chyby a meze:** Otisk není podpis nebo ověření vlastníka veřejného klíče; prázdný řetězec se zde sám neodmítá.

**Volající a souvislosti:** nacti_prijemce pro env i souborovou větev.

**Čas a souběh:** Deterministické pro stejný trimovaný text; bez náhodnosti.

<a id="symbol-cdc648549173ac62"></a>

### `otisk_kratky`

**ID:** `SYMBOL-cdc648549173ac62` · **Zdroj:** `backend/services/donation/konfigurace.py:71–74`.

```python
def otisk_kratky(fingerprint: str) -> str:
```

**Účel:** Zkrátí fingerprint na čitelný popisek pro UI.

**Vstupy:** String fingerprint včetně případného prefixu odděleného dvojtečkou.

**Výstup:** Prvních 16 znaků části za první dvojtečkou, případně celého vstupu bez dvojtečky, po 4 s mezerami.

**Postup a větve:** Split na první dvojtečce, slice 16 a join bloků.

**Vedlejší účinky:** Pouze formátování.

**Chyby a meze:** Neověřuje hex formát nebo délku; zkrácení není plný otisk a samo neautentizuje příjemce.

**Volající a souvislosti:** sluzba.stav při stavovém seznamu příjemců.

**Čas a souběh:** Synchronní; vychází z posledního serverového snapshotu.

<a id="symbol-4afbaa3b03fda95d"></a>

### `sifrovani_dostupne`

**ID:** `SYMBOL-4afbaa3b03fda95d` · **Zdroj:** `backend/services/donation/konfigurace.py:77–84`.

```python
def sifrovani_dostupne() -> bool:
```

**Účel:** Zkontroluje, zda lze naimportovat pyrage.

**Vstupy:** Prostředí závislostí; bez argumentů.

**Výstup:** True při úspěšném importu, jinak False.

**Postup a větve:** Líný import v try; catch Exception vrací False.

**Vedlejší účinky:** Při skutečném aplikačním volání importuje knihovnu; tento dokumentační běh ji nespouští.

**Chyby a meze:** Import není zkušební šifrování ani kontrola platnosti příjemců; BaseException se nezachycuje.

**Volající a souvislosti:** dostupnost_serveru a prijemci_pro_odvolani.

**Čas a souběh:** Synchronní import; není potvrzení nového balíčku nebo instalované verze proti requirements.

<a id="symbol-9178a4858c9a5973"></a>

### `_platny_age`

**ID:** `SYMBOL-9178a4858c9a5973` · **Zdroj:** `backend/services/donation/konfigurace.py:87–100`.

```python
def _platny_age(recipient: str) -> bool:
```

**Účel:** Prověří syntax veřejného X25519 age příjemce nebo použije omezený fallback.

**Vstupy:** Libovolný recipient; běžně str z loaderu.

**Výstup:** Bool lokální platnosti.

**Postup a větve:** Vyžaduje str a prefix age1; parser Recipient.from_str. Při ImportError jen délka>=59, při jiné výjimce False.

**Vedlejší účinky:** Může líně importovat pyrage; žádné síťové ověření vlastníka.

**Chyby a meze:** Hrubý fallback není plná validace klíče; dostupnost následně odmítne chybějící šifrování. Prefix nebo délka nepotvrzují identitu příjemce.

**Volající a souvislosti:** nacti_prijemce v obou větvích.

**Čas a souběh:** Synchronní; pro každý aktivní klíč samostatně.

<a id="symbol-399ecb97b0f5e642"></a>

### `_z_env`

**ID:** `SYMBOL-399ecb97b0f5e642` · **Zdroj:** `backend/services/donation/konfigurace.py:103–111`.

```python
def _z_env(raw: str) -> list[tuple[str, str]]:
```

**Účel:** Rozdělí náhradní text seznamu příjemců na dvojice.

**Vstupy:** Raw řetězec s oddělovačem středník a první rovnítko.

**Výstup:** List dvojic trimovaný label/recipient.

**Postup a větve:** Přeskočí prázdné kusy; partition=; zachová i neúplnou dvojici pro další validaci.

**Vedlejší účinky:** Jen parsování vstupu v paměti; tento běh skutečný env nečte.

**Chyby a meze:** Sama klíč ani label nevaliduje a duplicity neodstraní.

**Volající a souvislosti:** nacti_prijemce při neprázdném donation_recipients.

**Čas a souběh:** Deterministický parser; pořadí vstupních kusů zůstává.

<a id="symbol-5798d1ebe7eb60dc"></a>

### `nacti_prijemce`

**ID:** `SYMBOL-5798d1ebe7eb60dc` · **Zdroj:** `backend/services/donation/konfigurace.py:114–154`.

```python
def nacti_prijemce() -> tuple[list[Prijemce], str, bool]:
```

**Účel:** Načte a ověří celý seznam aktuálních veřejných příjemců.

**Vstupy:** Zdrojové settings: env override nebo JSON cesta/default; při skutečném běhu souborové bytes.

**Výstup:** (List Prijemce, reason_code, overridden_by_env).

**Postup a větve:** Neprázdný override zcela nahradí soubor; jinak vyžaduje dict format_version 1, přeskočí inactive a revokované otisky, ověří klíč/label/volitelný plný fingerprint; label ořízne na 64 znaků.

**Vedlejší účinky:** Čte veřejný recipient soubor nebo nastavení a loguje override či typ chyby; nic neodesílá.

**Chyby a meze:** Jediný neplatný aktivní záznam odmítne celý seznam. Env větev nepoužívá file revoked list; nejsou deduplikace, podpis loaderu ani nezávislé ověření držitele. Broad catch vrací recipients_invalid.

**Volající a souvislosti:** dostupnost_serveru a prijemci_pro_odvolani.

**Čas a souběh:** Synchronní snapshot; skutečné soukromé env ani klíčové soubory v tomto běhu otevřeny nebyly.

<a id="symbol-e1e1e88368c2847e"></a>

### `dostupnost_serveru`

**ID:** `SYMBOL-e1e1e88368c2847e` · **Zdroj:** `backend/services/donation/konfigurace.py:157–170`.

```python
def dostupnost_serveru() -> Dostupnost:
```

**Účel:** Určí serverovou připravenost bez přístupu k databázi uživatele.

**Vstupy:** donation_enabled, seznam příjemců a importovatelnost pyrage.

**Výstup:** Dostupnost s available/reason/recipients/env flag.

**Postup a větve:** Nejprve načte příjemce i při vypnutém flagu; výsledná priorita je server_disabled, chyba příjemců, encryption_unavailable, jinak ok.

**Vedlejší účinky:** Může číst recipient soubor a importovat knihovnu; žádná DB nebo HTTP.

**Chyby a meze:** Vnější Exception→nevime. Výchozí False v config není odečet skutečného serveru; available nevyjadřuje souhlas nebo enabled uživatele.

**Volající a souvislosti:** stav, zapnout, _postav a router při ruční stavbě.

**Čas a souběh:** Jednorázová kontrola; bez atomické vazby na dlouhou stavbu balíčku.

<a id="symbol-a737ea80ce7e7639"></a>

### `prijemci_pro_odvolani`

**ID:** `SYMBOL-a737ea80ce7e7639` · **Zdroj:** `backend/services/donation/konfigurace.py:173–180`.

```python
def prijemci_pro_odvolani() -> tuple[list[Prijemce], Optional[str]]:
```

**Účel:** Připraví příjemce odvolací zprávy i při vypnuté exportní funkci.

**Vstupy:** Stejný loader příjemců a dostupnost šifrování.

**Výstup:** (Prijemci, None) nebo ([], reason).

**Postup a větve:** Neověřuje donation_enabled; chyba loaderu má přednost, pak kontrola importu.

**Vedlejší účinky:** Stejné možné souborové čtení/import jako availability.

**Chyby a meze:** Žádní/neplatní příjemci nebo chybějící crypto zabrání .gbrevoke; služba může místo souboru vrátit donor_id/kód.

**Volající a souvislosti:** Přímo sluzba.vyrob_odvolaci_balicek; nepřímo sluzba.odvolat a odesli_odvolani ze služby schránky.

**Čas a souběh:** Synchronní snapshot před tvorbou odvolacího archivu.

<a id="symbol-78125c4a14d7a3cf"></a>

### `adresa_schranky`

**ID:** `SYMBOL-78125c4a14d7a3cf` · **Zdroj:** `backend/services/donation/konfigurace.py:190–212`.

```python
def adresa_schranky() -> Optional[str]:
```

**Účel:** Rozhodne, zda je nastavena syntakticky přijatelná základní adresa schránky.

**Vstupy:** Zdrojová konfigurační hodnota settings.donation_dropbox_url; žádná skutečná env hodnota se kvůli dokumentaci nečte.

**Výstup:** Oříznutý řetězec bez koncových lomítek, nebo None.

**Postup a větve:** Strip a urlsplit; odmítne prázdný vstup, neprázdné userinfo/query/fragment a chybějící hostname. Povolí https nebo http jen pro tři jmenované loopback hostnames.

**Vedlejší účinky:** Pouze čtení konfiguračního atributu a lokální parsing; žádný HTTP, DNS nebo log celé adresy.

**Chyby a meze:** Exception uvnitř try mapuje na None. Nepotvrdí dosažitelnost, root-only cestu nebo úplnou přijatelnost portu pro HTTPX; nepředstavuje síťový test.

**Volající a souvislosti:** schranka_nastavena a sender _nahraj/_smaz_ve_schrance; serverová dostupnost exportu má další samostatné podmínky.

**Čas a souběh:** Synchronní vyhodnocení při každém volání, bez sdíleného cache nebo transakčního snapshotu konfigurace.

<a id="symbol-e025a36959853b4e"></a>

### `schranka_nastavena`

**ID:** `SYMBOL-e025a36959853b4e` · **Zdroj:** `backend/services/donation/konfigurace.py:215–216`.

```python
def schranka_nastavena() -> bool:
```

**Účel:** Vrátí bool příznak přijatelně nastavené adresy schránky.

**Vstupy:** Bez argumentů; aktuální výsledek adresa_schranky.

**Výstup:** True právě pro nenull výsledek adresního helperu.

**Postup a větve:** Jediné porovnání adresa_schranky() is not None.

**Vedlejší účinky:** Bez sítě, DB a změny konfigurační hodnoty.

**Chyby a meze:** True není důkaz spojení, souhlasu, zapnutí darování nebo skutečného přijetí souboru.

**Volající a souvislosti:** Stav API, monitor a preflight datového odeslání nebo ručního odvolání.

**Čas a souběh:** Nepamatuje předchozí úspěšný přenos; může se znovu vyhodnotit v pozdější vrstvě.

### Datová pole a konstanty modulu

| Vlastník | Pole | Typ nebo výchozí deklarace | Význam |
|---|---|---|---|
| `<module>` | `logger` | `get_logger(__name__)` | Modulový strukturovaný logger; popsané služby uvádějí typ chyby a provozní ID, nikoli tajný obsah. |
| `<module>` | `R_OK` | `"ok"` | Kód 'ok': Podmínky příslušné operace splněny. |
| `<module>` | `R_SERVER_DISABLED` | `"server_disabled"` | Kód 'server_disabled': Procesní příznak darování je vypnutý. |
| `<module>` | `R_NO_RECIPIENTS` | `"no_recipients"` | Kód 'no_recipients': Není vybrán žádný veřejný příjemce. |
| `<module>` | `R_RECIPIENTS_INVALID` | `"recipients_invalid"` | Kód 'recipients_invalid': Chybný seznam nebo age příjemce. |
| `<module>` | `R_ENCRYPTION_UNAVAILABLE` | `"encryption_unavailable"` | Kód 'encryption_unavailable': Nedostupné podporované šifrovací API. |
| `<module>` | `R_CONSENT_MISSING` | `"consent_missing"` | Kód 'consent_missing': Chybí platný nebo nepřerušený souhlas. |
| `<module>` | `R_USER_DISABLED` | `"user_disabled"` | Kód 'user_disabled': Příprava je u uživatele pozastavena. |
| `<module>` | `R_REVOKED` | `"revoked"` | Kód 'revoked': Identita či darování je odvolané. |
| `<module>` | `R_IDENTITY_SECRET_UNREADABLE` | `"identity_secret_unreadable"` | Kód 'identity_secret_unreadable': Uložené tajemství nelze bezpečně přečíst; nevytváří se náhradní. |
| `<module>` | `R_DISK_LOW` | `"disk_low"` | Kód 'disk_low': Nedostatek místa či globální kapacity podle konkrétního checku. |
| `<module>` | `R_OUTBOX_UNWRITABLE` | `"outbox_unwritable"` | Kód 'outbox_unwritable': Obecná chyba outbox zápisu; u odvolání může pokrývat širší chybu. |
| `<module>` | `R_BUILDING` | `"building"` | Kód 'building': Poslední vybraný balíček se připravuje. |
| `<module>` | `R_TIMEOUT` | `"timeout"` | Kód 'timeout': Vypršel timeout řízeného builderu. |
| `<module>` | `R_TOO_LARGE` | `"too_large"` | Kód 'too_large': Žádný ze šesti pokusů nesplnil velikostní strop. |
| `<module>` | `R_ROTACE` | `"rotace"` | Kód 'rotace': Místní soubor byl odstraněn rotací. |
| `<module>` | `R_NEVIME` | `"nevime"` | Kód 'nevime': Operace nedokázala spolehlivě určit či zapsat běžný výsledek. |
| `<module>` | `REASON_CODES` | `tuple[str, ...]` | Katalog sdílených reason kódů; lokální no_identity je navíc ve sluzba. |
| `<module>` | `VYCHOZI_SOUBOR_PRIJEMCU` | `Strukturovaný katalog; celá deklarace v připnutém zdroji` | Projektový contracts/donation/recipients.json. Obsah veřejných příjemců může být překryt env nastavením; skutečné env nebylo čteno. |
| `Prijemce` | `label` | `str` | Veřejný popisek příjemce pro UI/manifest. |
| `Prijemce` | `recipient` | `str` | Veřejný age X25519 řetězec; žádný privátní klíč. |
| `Prijemce` | `fingerprint` | `str` | SHA-256 normalizovaného veřejného řetězce; označení příjemce, nikoli ověření jeho totožnosti. |
| `Dostupnost` | `available` | `bool` | Výsledek dostupnosti serverové konfigurace, nikoli souhlas nebo enabled uživatele. |
| `Dostupnost` | `reason_code` | `str` | První důvod podle pořadí kontrol příznaku/příjemců/šifrování. |
| `Dostupnost` | `recipients` | `list[Prijemce]` | Vybraní validovaní veřejní příjemci; vlastní prázdný list default. |
| `Dostupnost` | `recipients_overridden_by_env` | `bool` | Značka výběru env větve, nikoli zveřejnění obsahu skutečného prostředí. |
| `<module>` | `_SMYCKA` | `("127.0.0.1", "localhost", "::1")` | Přesný seznam 127.0.0.1,localhost,::1 pro výjimku schématu http. Nejde o síťovou dostupnost nebo obecné povolení privátních rozsahů. |

## Modul `souhlas`

[`ma_souhlas_darovani`](#symbol-051db5f024197a73)

<a id="symbol-051db5f024197a73"></a>

### `ma_souhlas_darovani`

Úplný aktuální osmipolový popis se zachovaným ID je v [referenci údajů a účelů](darovani-udaje-a-ucely.md#symbol-051db5f024197a73).

### Datová pole a konstanty modulu

| Vlastník | Pole | Typ / výchozí deklarace | Význam |
|---|---|---|---|
| `<module>` | `logger` | `get_logger(__name__)` | Modulový strukturovaný logger; popsané služby uvádějí typ chyby a provozní ID, nikoli tajný obsah. |
| `<module>` | `DATA_DONATION_PURPOSE` | `str` | Přesný účel souhlasu data_donation převzatý z ConsentPurpose. |

## Modul `kategorie`

[`Kategorie`](#symbol-0d72ee6651431eb0) · [`_tabulky_v_kategoriich`](#symbol-e515c13a98ad9140) · [`vychozi_kategorie`](#symbol-945f3a86a09359dc) · [`JadroNelzeVypnout`](#symbol-94b5e7850406fc65) · [`normalizuj_kategorie`](#symbol-39330dc3e9130cc6) · [`kod_kategorie_jidla`](#symbol-5ab57dfa71d92ce1)

<a id="symbol-0d72ee6651431eb0"></a>

### `Kategorie`

**ID:** `SYMBOL-0d72ee6651431eb0` · **Zdroj:** `backend/services/donation/kategorie.py:22–29`.

```python
class Kategorie:
```

**Účel:** Definuje jednu kategorii exportu, její volitelnost a přesný výběr sloupců.

**Vstupy:** Key, výchozí bool, riziko low/medium/high, výstupní soubor, tabulka→tuple sloupců a popis.

**Výstup:** Frozen dataclass; sloupce mají nový default dict při vynechání.

**Postup a větve:** Uchová konfiguraci; globální KATEGORIE nyní obsahuje patnáct záznamů. Body a cycle mají další výstupní podmínky, nikoli nové generované ručně napsané metody.

**Vedlejší účinky:** Konstrukce sama nečte DB; vložená mapa zůstává mutable i ve frozen obalu.

**Chyby a meze:** Typy, rizikové štítky ani obsah mapy constructor nekontroluje; to neprokazuje bezpečnost dat.

**Volající a souvislosti:** KATEGORIE; povolene_sloupce, katalog statusu, normalizace a tvorba souborů.

**Čas a souběh:** Modulové definice žijí po dobu procesu; změna kódu tabulek mění příští exportní čtení.

<a id="symbol-e515c13a98ad9140"></a>

### `_tabulky_v_kategoriich`

**ID:** `SYMBOL-e515c13a98ad9140` · **Zdroj:** `backend/services/donation/kategorie.py:202–207`.

```python
def _tabulky_v_kategoriich() -> dict[str, str]:
```

**Účel:** Sestaví technický index známých tabulek podle kategorií.

**Vstupy:** Globální KATEGORIE v deklarovaném pořadí.

**Výstup:** Dict tabulka→první kategorie, která tabulku uvádí.

**Postup a větve:** Projde všechny k.sloupce a setdefault uloží první key; meal_events tak zastupuje carbs, ne obě kategorie.

**Vedlejší účinky:** Pouze nový paměťový slovník.

**Chyby a meze:** Index není sloupcová allowlista ani důkaz skutečného zvoleného exportu; duplicitní tabulka se záměrně nepřepisuje.

**Volající a souvislosti:** Modulové sestavení ROZHODNUTO pro test úplnosti OWNED_TABLES.

**Čas a souběh:** Synchronní při importním sestavení konstant; aplikace v tomto běhu importována nebyla.

<a id="symbol-945f3a86a09359dc"></a>

### `vychozi_kategorie`

**ID:** `SYMBOL-945f3a86a09359dc` · **Zdroj:** `backend/services/donation/kategorie.py:217–218`.

```python
def vychozi_kategorie() -> dict[str, bool]:
```

**Účel:** Vrátí čerstvou mapu předvoleb všech exportních kategorií.

**Vstupy:** Globální katalog patnácti kategorií.

**Výstup:** Nová mapa se šesti True a devíti False; dobrovolné body a cycle jsou výchozím stavem vypnuté.

**Postup a větve:** Mapuje key na Kategorie.vychozi; nastavení nenahrazuje udělení souhlasu.

**Vedlejší účinky:** Alokace nové mapy, bez perzistence.

**Chyby a meze:** Předvolba kategorií neznamená, že server nebo uživatel darování zapnul.

**Volající a souvislosti:** normalizuj_kategorie; nové DonationSettings; stavový fallback.

**Čas a souběh:** Synchronní; caller může vrácený dict měnit bez změny bool předvoleb v katalogu.

<a id="symbol-94b5e7850406fc65"></a>

### `JadroNelzeVypnout`

**ID:** `SYMBOL-94b5e7850406fc65` · **Zdroj:** `backend/services/donation/kategorie.py:221–222`.

```python
class JadroNelzeVypnout(ValueError):
```

**Účel:** Rozlišuje odmítnutý pokus vypnout povinnou kategorii.

**Vstupy:** Text ValueError s klíčem dotčené kategorie.

**Výstup:** Vlastní typ výjimky dědící ValueError.

**Postup a větve:** Prázdná podtřída, zachytávaná samostatně routerem.

**Vedlejší účinky:** Sama nemění uživatelské nastavení.

**Chyby a meze:** Nejde o dobrovolné vypnutí celého darování; to řeší jiná službová akce.

**Volající a souvislosti:** normalizuj_kategorie při prisne=True; root router mapuje na HTTP 422.

**Čas a souběh:** Vzniká před přiřazením neplatné kategorie nebo commitem service nastavení.

<a id="symbol-39330dc3e9130cc6"></a>

### `normalizuj_kategorie`

**ID:** `SYMBOL-39330dc3e9130cc6` · **Zdroj:** `backend/services/donation/kategorie.py:225–237`.

```python
def normalizuj_kategorie(vstup: dict | None, *, prisne: bool=True) -> dict[str, bool]:
```

**Účel:** Doplní předvolby a vynutí zapnuté jádro kategorií.

**Vstupy:** Dict nebo None a keyword prisne=True; skutečné API navíc typuje hodnoty jako bool.

**Výstup:** Úplná nová mapa patnácti bool voleb; skutečnou zvláštní souhlasovou bránu cycle následně vyhodnocuje caller.

**Postup a větve:** Začne předvolbami; neznámý klíč ValueError; falsy jádro vyhodí JadroNelzeVypnout nebo jej tolerantně ponechá True; ostatní hodnoty převede bool.

**Vedlejší účinky:** Bez DB; vstupní slovník nemění.

**Chyby a meze:** Sama neověřuje skutečný bool typ: neprázdný řetězec je truthy. Nedict vstup může selhat na items. Vypnutí celé funkce není nastavení False pro jádro.

**Volající a souvislosti:** uloz_nastaveni, zapnout, nastaveni_out, _postav a nahled; root router používá též samostatně.

**Čas a souběh:** Synchronní; tolerantní čtení starších settings odfiltruje neznámé klíče v callerech.

<a id="symbol-5ab57dfa71d92ce1"></a>

### `kod_kategorie_jidla`

**ID:** `SYMBOL-5ab57dfa71d92ce1` · **Zdroj:** `backend/services/donation/kategorie.py:252–257`.

```python
def kod_kategorie_jidla(nazev) -> str:
```

**Účel:** Převádí známý základní název jídelní kategorie na omezený kód.

**Vstupy:** Libovolný nazev; pouze str může odpovídat mapě.

**Výstup:** breakfast/lunch/dinner/snack/drink/quick_carbs nebo other.

**Postup a větve:** Strip+lower, Unicode NFKD, odstranění combining znaků, zjednodušení whitespace a lookup šesti základních názvů.

**Vedlejší účinky:** Jen nový řetězec; vlastní text kategorie nevkládá do výstupu.

**Chyby a meze:** Není to odstranění názvu samotného jídla; ten se čte a exportuje zvlášť. Podobný neznámý název se nehádá.

**Volající a souvislosti:** cteni.radek_sekvencni pro category_snapshot jídel.

**Čas a souběh:** Synchronní normalizace každého jídelního řádku.

### Datová pole a konstanty modulu

| Vlastník | Pole | Typ nebo výchozí deklarace | Význam |
|---|---|---|---|
| `Kategorie` | `key` | `str` | Stabilní strojový název kategorie. |
| `Kategorie` | `vychozi` | `bool` | Výchozí zapnutí; jádro se navíc uzamyká normalizací. |
| `Kategorie` | `riziko` | `str` | Vlastní projektový štítek low/medium/high bez nezávislého hodnocení. |
| `Kategorie` | `vystup` | `str` | Jméno hlavního výstupního JSON, více kategorií může sdílet soubor. |
| `Kategorie` | `sloupce` | `dict[str, tuple[str, ...]]` | Mapování tabulky na explicitní SQL projekci; vlastní default_factory mapy. |
| `Kategorie` | `popis` | `str` | Uživatelský vysvětlující popis, výchozí prázdný text. |
| `<module>` | `KATEGORIE` | `dict[str, Kategorie]` | Katalog patnácti kategorií se šesti jádrovými a devíti volitelnými, výchozími volbami, vlastními rizikovými štítky, výstupy a SQL sloupci. Nové body/cycle mají samostatné podmínky. Štítky nejsou externí klinické nebo právní posouzení. |
| `<module>` | `JADRO` | `tuple[str, ...]` | Šest neodstranitelných kategorií glucose, insulin, carbs, rescue, profile a sensors. |
| `<module>` | `NAZVY_JIDEL_OBSAZENY` | `True` | True označuje dnešní rozhodnutí zahrnout uložené názvy jídel jako součást jádra. |
| `<module>` | `NIKDY_NEEXPORTOVAT` | `dict[str, str]` | Explicitní katalog vyloučených tabulek; weight_readings a hba1c_readings už patří do body. Donation_server se neexportuje jako tabulka, jeho náhodné označení může přidat samostatný opt-in caller. Katalog není hodnotová anonymizace všech jiných polí. |
| `<module>` | `ROZHODNUTO` | `dict[str, str]` | Sjednocení vyloučených tabulek a tabulek katalogu pro kontrolu rozhodnutí; zahrnuje nové body zdroje a donation_server. Nejde o automatické povolení nové tabulky bez vědomého zařazení. |
| `<module>` | `_KATEGORIE_JIDEL` | `Strukturovaný katalog; celá deklarace v připnutém zdroji` | Šest standardních kategorií jídla převedených na stabilní kódy; jiné vlastní názvy skončí other. |
| `<module>` | `SUBJEKT_SLOUPCE` | `dict[str, tuple[str, ...]]` | Deklarovaný katalog doplňkových vstupů subjektu. Aktuální _subjekt používá konkrétní přímé SELECT včetně height/pregnancy; výstupní kategorické brány nejsou zárukou, že se tyto sloupce z DB nečetly. |

<a id="vyloucene-tabulky"></a>

### Výslovně vyloučené tabulky

Značky z textů kódu jsou v citacích vynechané.

| Tabulka | Zdrojový důvod a rozsah |
|---|---|
| `meal_aliases` | volný text (aliasy názvů jídel) |
| `meals` | katalog jídel; název jídla jde přes meal_events.meal_name_snapshot (varianta C) |
| `meal_categories` | vlastní názvy kategorií = volný text (jídla nesou jen výchozí kód kategorie) |
| `meal_responses` | odvozený výpočet odezvy na jídlo; v1 ne |
| `meal_protocols` | odvozená historie protokolů (mohou nést názvy); v1 ne |
| `isf_korekce` | odvozený výpočet ISF (dávkou se nesmí nic přepočítávat); v1 ne |
| `isf_estimates` | odvozený odhad ISF; v1 ne (export nastavení jde přes profile) |
| `iob_nabeh_odhady` | nanečisto odhad náběhu; v1 ne |
| `user_rescue_items` | katalog s vlastními názvy = volný text |
| `blood_pressure_readings` | kategorie body (Q2: v1 ne) |
| `medical_documents` | lékařské dokumenty (soubory, jména) |
| `lab_results` | laboratorní výsledky (v1 ne) |
| `insulin_pen_subtypes` | konfigurace pera (sériová čísla) |
| `user_pen_configs` | konfigurace pera (sériová čísla) |
| `user_app_settings` | UX nastavení appky (volné JSON); v1 ne |
| `user_data_sources` | volba zdrojů; ⛔ zdravotní data |
| `supply_operation_receipts` | zásoby; ⛔ zdravotní data |
| `user_supplies` | zásoby; ⛔ zdravotní data |
| `app_event_log` | chování appky (může nést volný text) |
| `app_error_log` | diagnostika (vlastní souhlas analytics_diagnostics) |
| `model_a_shadow_predictions` | výstupy modelu, ne data dárce |
| `report_snapshots` | odvozené reporty |
| `report_tokens` | tokeny (bearer PHI) |
| `user_consents` | souhlasy (do balíčku jde jen consent_receipt) |
| `dexcom_connections` | přihlašovací údaje |
| `garmin_connections` | přihlašovací údaje |
| `libre_connections` | přihlašovací údaje |
| `garmin_realtime_readings` | syrové vzorky (objem) v1 ne — denní souhrny stačí |
| `garmin_ciq_samples` | syrové vzorky widgetu s device_id v1 ne |
| `garmin_ciq_agg_state` | technický stav agregace |
| `device_monitor_heartbeats` | provozní tep (device_id); jen app_version do meta.json |
| `oura_tokens` | tokeny |
| `refresh_tokens` | tokeny |
| `password_reset_tokens` | tokeny |
| `device_tokens` | tokeny |
| `garmin_pair_codes` | tajemství |
| `oauth_states` | tajemství |
| `audit_logs` | auditní stopa (IP, user-agent) |
| `donation_identity` | tajné HMAC klíč a posun (do balíčku jen donor_id) |
| `donation_settings` | nastavení darování (do balíčku jen seznam kategorií) |
| `donation_packages` | log balíčků na serveru dárce |
| `donation_server` | náhodné household_id serveru (do balíčku jen při share_household) |

Váha a HbA1c nyní patří do volitelné kategorie body. Katalog rozhodnutí není hodnotová anonymizace každého jiného povoleného pole; název jídla a opt-in kontakt mají vlastní výklad v technickém toku.

## Důkazní vrstva a další ověření

Přesné source SHA a UTF-8 byte rozsahy každé definice jsou součástí pracovního manifestu; zde se neprezentují jako nový runtime důkaz. Ručně odvozené příklady nebyly vykonány. Pro propojení s produktem platí společný technický tok, pro stav sestavení a nasazení [evidence vydání](../../zmeny/vydani.md).
