# Údaje o dárci a účely souhlasu: úplná reference

[Technický výklad](../../technika/darovani-udaje-o-darci.md) · [Výroba balíčku](../../technika/darovani-dat-balicky.md) · [Souhlasové brány](../../technika/souhlasy.md)

Sedmnáct vlastních deklarací pěti celých zdrojů: jedenáct nově popsaných a šest se zachovanou dřívější identitou. Konstanty lehkého modulu formátu mají vlastní pole, nejsou funkcemi. Každá deklarace má osm významových částí. Popis dokládá zdrojovou větev; sám nepotvrzuje její nasazení, platnost právního textu nebo provedení exportu.

<a id="symbol-051db5f024197a73"></a>

## `ma_souhlas_darovani`

**ID:** SYMBOL-051db5f024197a73. **Zdroj:** `backend/services/donation/souhlas.py:22–29`.

```python
async def ma_souhlas_darovani(db: AsyncSession, user_id: int) -> bool:
```

**Účel:** Ověří samostatný účel darování dat bez spoléhání na obecnou HTTP bránu.

**Vstupy:** AsyncSession a ID vlastníka; pevný účel data_donation.

**Výstup:** Bool účinného souhlasu; při zachycené chybě False.

**Postup a větve:** Vytvoří ConsentService nad předanou session a zavolá has_consent. Ten vyžaduje granted a posoudí případné pozastavení po lhůtě. Vnitřní je_zastaveny však některé své chyby zachytí jako nezastaveno; při existujícím granted pak has_consent může vrátit True.

**Vedlejší účinky:** Čte souhlas přes službu; při chybě loguje user_id a název typu výjimky.

**Chyby a meze:** Běžná Exception propagovaná do zdejšího try vede přes varování k False. Neznamená to, že každá interní chyba obnovovacího dotazu vede k False: je_zastaveny má vlastní větev nezastaveno. Samotný souhlas ještě nezapíná darování, neschvaluje konkrétní balíček ani nenahrazuje další podmínky.

**Volající a souvislosti:** Zapnutí, stavba a odeslání datového balíčku; darovací služby a jejich technický tok.

**Čas a souběh:** Asynchronní kontrola pro konkrétní pokus; výsledek není zámek a nezaručuje nezměněný stav po dalším await.

<a id="symbol-6dde4ea1af1319f9"></a>

## `ma_souhlas_cyklu`

**ID:** SYMBOL-6dde4ea1af1319f9. **Zdroj:** `backend/services/donation/souhlas.py:32–40`.

```python
async def ma_souhlas_cyklu(db: AsyncSession, user_id: int) -> bool:
```

**Účel:** Odděleně ověří souhlas pro darování údajů o cyklu a těhotenství.

**Vstupy:** AsyncSession a ID vlastníka; pevný účel data_donation_cycle.

**Výstup:** Bool; běžná chyba skutečně propagovaná z has_consent se v této bráně považuje za chybějící souhlas.

**Postup a větve:** Stejný postup jako obecná darovací brána, ale s vlastním účelem. Neodvozuje svolení z data_donation nebo ze zapnuté kategorie cycle.

**Vedlejší účinky:** Čtení přes ConsentService; při chybě typový log s user_id.

**Chyby a meze:** Sama nemění uloženou kategorii, neuděluje jiný souhlas a neprovede výmaz již předané kopie. Obecný consent_enforced její vlastní volání nevyřadí. Vnitřní obnovovací kontrola je_zastaveny může vlastní nejistotu převést na nezastaveno a u granted dovolit True; jde o jinou chybovou vrstvu než zdejší catch.

**Volající a souvislosti:** sluzba._postav a předběžný náhled dočasně vypnou cycle ve své kopii kategorií, pokud tato kontrola neprojde.

**Čas a souběh:** Kontrola při konkrétní stavbě či náhledu; zde není transakční zámek ani trvalé potvrzení pro všechny budoucí balíčky.

<a id="symbol-1f02bbd014fe148e"></a>

## `_cele_roky`

**ID:** SYMBOL-1f02bbd014fe148e. **Zdroj:** `backend/services/donation/subjekt.py:44–45`.

```python
def _cele_roky(od: date, do: date) -> int:
```

**Účel:** Spočítá dokončené celé roky mezi dvěma kalendářními daty.

**Vstupy:** Datum od a referenční datum do; anotace date nenahrazuje validaci libovolného přímého volajícího.

**Výstup:** Int, který může být při přímém obráceném pořadí také záporný.

**Postup a větve:** Rozdíl roků zmenší o jednu, jestliže dvojice měsíc/den reference předchází dvojici měsíc/den začátku.

**Vedlejší účinky:** Čistá synchronní operace bez DB, hodin nebo změny argumentů.

**Chyby a meze:** Sama neodmítne budoucí začátek. Narozeniny 29. února v nepřestupném roce podle tohoto porovnání dosáhnou výročí až 1. března.

**Volající a souvislosti:** pasmo_veku a pasmo_delky předem řeší chybějící nebo budoucí datum.

**Čas a souběh:** Výsledek se vztahuje k předané referenci, nikoli k automaticky dosazenému dnešnímu dni.

<a id="symbol-7fda0f96a5b77f86"></a>

## `pasmo_veku`

**ID:** SYMBOL-7fda0f96a5b77f86. **Zdroj:** `backend/services/donation/subjekt.py:48–65`.

```python
def pasmo_veku(narozeni: Optional[date], k_datu: date) -> tuple[Optional[str], Optional[str]]:
```

**Účel:** Převede datum narození na věkové pásmo k referenčnímu dni.

**Vstupy:** Nullable datum narození a referenční date k_datu.

**Výstup:** Dvojice nullable pásma a nullable důvodu chybění.

**Postup a větve:** None a narození po referenci mají různé důvody. Dále použije celé roky: pod 18, zvlášť 18–24, pětileté skupiny 25–69 a 70+.

**Vedlejší účinky:** Čistá operace; neposílá datum narození a nic nezapisuje.

**Chyby a meze:** Pásmo není posouzení plnoletosti nynějšího dárce. Starší data mohou začínat před jeho osmnáctinami; klinická vhodnost skupin není tímto kódem doložena.

**Volající a souvislosti:** spocti_pasma a následné zmrazení údajů identity.

**Čas a souběh:** Přesná reference pochází z calleru; samotný helper neví, zda už bylo pásmo uložené nebo zmrazené.

<a id="symbol-ed8ee2fb3109991d"></a>

## `pasmo_delky`

**ID:** SYMBOL-ed8ee2fb3109991d. **Zdroj:** `backend/services/donation/subjekt.py:68–85`.

```python
def pasmo_delky(diagnoza: Optional[date], k_datu: date) -> tuple[Optional[str], Optional[str]]:
```

**Účel:** Zařadí délku diabetu do projektového pásma k referenčnímu dni.

**Vstupy:** Nullable datum diagnózy a referenční date.

**Výstup:** Dvojice nullable pásma a konkrétního důvodu chybění.

**Postup a větve:** Chybějící nebo budoucí diagnózu odmítne důvodem. Celé roky seskupí do <1, 1–4, 5–9, 10–19, 20–29 a 30+.

**Vedlejší účinky:** Bez zápisu, změny profilu nebo přenosu přesného data diagnózy.

**Chyby a meze:** Jde o technické seskupení, nikoli klinické stadium. Datum přesně v den reference dá skupinu <1.

**Volající a souvislosti:** spocti_pasma a datové pásmo identity dárce.

**Čas a souběh:** Používá stejný referenční den jako věk; nepočítá dnešní délku automaticky.

<a id="symbol-eff2a5e38bf72dcb"></a>

## `vyska_po_5_cm`

**ID:** SYMBOL-eff2a5e38bf72dcb. **Zdroj:** `backend/services/donation/subjekt.py:88–98`.

```python
def vyska_po_5_cm(vyska: Optional[float]) -> Optional[int]:
```

**Účel:** Omezí přesnost výšky na násobek pěti centimetrů.

**Vstupy:** Nullable hodnota převáděná přes float; výsledná jednotka cm.

**Výstup:** Nullable int, případně nezachycená chyba z pozdějšího zaokrouhlení.

**Postup a větve:** None vrátí None. Zachytí TypeError/ValueError při float převodu; NaN a nekladné hodnoty odmítne. Pak vrátí int(5 * round(v / 5)).

**Vedlejší účinky:** Čistý synchronní převod bez změny profilu.

**Chyby a meze:** Round používá při přesné polovině sudou možnost. Chybí vlastní horní mez a odmítnutí nekonečna; pozdější OverflowError není v tomto try. Malá kladná přímá hodnota může dát nulu.

**Volající a souvislosti:** postav_subjekt pouze při účinně zapnuté kategorii body; profilová API má své samostatné meze.

**Čas a souběh:** Výška se zde zpracovává při sestavení subjektu; na rozdíl od věkových pásem není touto funkcí trvale zmrazená.

<a id="symbol-fc82ae95dfd8e84e"></a>

## `spocti_pasma`

**ID:** SYMBOL-fc82ae95dfd8e84e. **Zdroj:** `backend/services/donation/subjekt.py:101–112`.

```python
def spocti_pasma(narozeni: Optional[date], diagnoza: Optional[date], zacatek_dat: date) -> dict:
```

**Účel:** Složí obě pásma a strukturované důvody chybějících údajů.

**Vstupy:** Nullable narození, nullable diagnóza a skutečné referenční datum předané callerem.

**Výstup:** Mapa age_band_at_start, diabetes_duration_band_at_start a bands_missing.

**Postup a větve:** Zavolá oba pásmové helpery. Do bands_missing vloží jen položky s neprázdným důvodem; hodnoty pásem zachová včetně None.

**Vedlejší účinky:** Čistá kompozice bez identity, databáze nebo commit.

**Chyby a meze:** Nevytváří chybějící data a nepřepíše jejich význam nulou. Úplnost a skutečnost vstupů sama neověřuje.

**Volající a souvislosti:** pasma_z_db; poté zmraz_pasma nebo čtecí cesta náhledu.

**Čas a souběh:** Vrací nový slovník pro jedno vyhodnocení; přetrvání rozhoduje až jiný caller.

<a id="symbol-4d093dee916347b2"></a>

## `_zacatek_dat`

**ID:** SYMBOL-4d093dee916347b2. **Zdroj:** `backend/services/donation/subjekt.py:115–127`.

```python
async def _zacatek_dat(db, user_id: int) -> date:
```

**Účel:** Vybere referenční UTC den z nejstarší nesmazané glykémie vlastníka.

**Vstupy:** DB session a user_id; GlucoseReading.timestamp a is_deleted.

**Výstup:** Date nejstaršího vybraného času, případně dnešní UTC date.

**Postup a větve:** SQL MIN nad timestamp při vlastníkovi a is_deleted=False. Při None použije UTC hodiny. Naivní timestamp označí UTC; jiný převede do UTC a vezme den.

**Vedlejší účinky:** Jeden DB dotaz; fallback závisí na okamžiku čtení.

**Chyby a meze:** Nehledá nejstarší ze všech typů zdravotních dat. Nemá vlastní filtr source=mock nebo kalibrací ani omezení budoucího času.

**Volající a souvislosti:** pasma_z_db; tento kontrakt zpřesňuje pevný výstupní štítek first_donation_data_start.

**Čas a souběh:** Při pozdějším zmrazení může být reference jiná než den prvního skutečně předaného balíčku.

<a id="symbol-2e9ce7d43bb8a9b8"></a>

## `pasma_z_db`

**ID:** SYMBOL-2e9ce7d43bb8a9b8. **Zdroj:** `backend/services/donation/subjekt.py:130–143`.

```python
async def pasma_z_db(db, user_id: int) -> dict:
```

**Účel:** Načte profilové vstupy a vypočte aktuální návrh pásem.

**Vstupy:** DB session a user_id; projekce pouze birth_date a diabetes_onset_date.

**Výstup:** Mapa pásem a důvodů, bez trvalého zápisu.

**Postup a větve:** Načte první profilový řádek a vždy získá referenční den. Bez profilu vrátí obě None s profil_nevyplnen; jinak zavolá spocti_pasma.

**Vedlejší účinky:** Profilový SELECT a dotaz na nejstarší glykémii; nic necommitne.

**Chyby a meze:** Ani při chybějícím profilu nepřeskočí dotaz na referenci. DB chyby zde nemají vlastní catch.

**Volající a souvislosti:** zmraz_pasma a čtecí _subjekt při chybějící předané sadě; náhled může použít tento výsledek bez zmrazení.

**Čas a souběh:** Výsledek se může při dalším volání po změně profilu nebo dat lišit.

<a id="symbol-a0eb17ecd4fb3efc"></a>

## `zmraz_pasma`

**ID:** SYMBOL-a0eb17ecd4fb3efc. **Zdroj:** `backend/services/donation/subjekt.py:146–155`.

```python
async def zmraz_pasma(db, user_id: int, ident) -> dict:
```

**Účel:** Uloží první vyhodnocenou sadu pásem do předané identity.

**Vstupy:** DB session, user_id a objekt identity s atributy pásem a markerem bands_frozen_at.

**Výstup:** Mapa existujících nebo nově vypočtených pásem.

**Postup a větve:** Při nenull markeru jen vrátí pasma_identity. Jinak zavolá pasma_z_db, přiřadí obě hodnoty, důvody a nynější UTC marker.

**Vedlejší účinky:** Mění čtyři atributy ORM objektu v session. Commit výslovně ponechává calleru.

**Chyby a meze:** Zmrazí i chybějící údaje. Pozdější doplnění profilu tuto cestu samo neobnoví. Podmínka markeru není zámek nebo atomická compare-and-set operace.

**Volající a souvislosti:** sluzba.zapnout se zachycením chyby a následným commit; _postav pro starší dosud nezmrazenou identitu.

**Čas a souběh:** První úspěšně přetrvané zmrazení je společné dalším balíčkům identity. Změnu, rollback a případný souběh rozhoduje caller a DB.

<a id="symbol-01a08246f3a16613"></a>

## `pasma_identity`

**ID:** SYMBOL-01a08246f3a16613. **Zdroj:** `backend/services/donation/subjekt.py:158–161`.

```python
def pasma_identity(ident) -> dict:
```

**Účel:** Přečte pásma z identity bez dalšího výpočtu.

**Vstupy:** Objekt s age_band_at_start, diabetes_duration_band_at_start a bands_missing.

**Výstup:** Nová mapa se dvěma hodnotami a shallow kopií mapy důvodů.

**Postup a větve:** Převezme atributy; bands_missing nebo prázdnou náhradu převede přes dict.

**Vedlejší účinky:** Bez DB dotazu nebo změny markeru. Vnější mapa důvodů je nová, hluboká kopie se neprovádí.

**Chyby a meze:** Sama neověří bands_frozen_at, platnost pásma nebo shodu s aktuálním profilem.

**Volající a souvislosti:** zmraz_pasma při existujícím markeru; _postav a náhled při využití uložené identity.

**Čas a souběh:** Čte předaný paměťový stav ORM objektu, nikoli vynucené nové načtení DB.

<a id="symbol-07221ca67647e813"></a>

## `postav_subjekt`

**ID:** SYMBOL-07221ca67647e813. **Zdroj:** `backend/services/donation/subjekt.py:164–208`.

```python
def postav_subjekt(*, pasma: dict, sex: Optional[str], insulins: list[dict], sensor_types: list[str], cgm_sources: list[str], kategorie: dict[str, bool], height_cm: Optional[float], pregnancy_status: Optional[str], profil_existuje: bool, cyklus_bez_souhlasu: bool=False) -> dict:
```

**Účel:** Sestaví obsah subject.json z již vybraných hodnot a kategorií.

**Vstupy:** Keyword-only pásma, sex, seznamy inzulinů/senzorů/zdrojů, kategorie, výška, pregnancy_status a dva kontextové bool příznaky.

**Výstup:** Mapa gb_subject_v1 s dostupnými hodnotami a seřazeným gb_missing.

**Postup a větve:** Pásma vloží, pokud nejsou None; sex a pregnancy_status omezí allowlisty. Pevně uvede therapy=mdi. Body řídí výšku, cycle těhotenství a důvod neodebíraných menstruačních dat. Chybějící položky mají konkrétní důvody.

**Vedlejší účinky:** Nová výstupní mapa a kopie důvodů; vstupní seznamy vloží odkazem bez dalšího třídění nebo kopírování.

**Chyby a meze:** Funkce sama nečte souhlas nebo identitu. Pevný frozen_at_enrollment=True neprokazuje DB zmrazení při náhledu. therapy_basis popisuje podporu aplikace, ne nezávisle ověřené vybavení člověka.

**Volající a souvislosti:** cteni._subjekt po samostatné SQL projekci a úpravě účinných kategorií; soubory a skutečné zabalení řeší další moduly.

**Čas a souběh:** Věková pásma přebírá, jiné vlastnosti čte caller pro konkrétní balíček. Není to trvalý snapshot všech demografických údajů.

<a id="symbol-4c03296a8e85d8c8"></a>

## `ConsentPurpose`

**ID:** SYMBOL-4c03296a8e85d8c8. **Zdroj:** `backend/models/consent_purpose.py:82–102`.

```python
class ConsentPurpose(str, Enum):
```

**Účel:** Definuje současná jména účelů souhlasu na jednom místě.

**Vstupy:** Osm deklarovaných String členů enum; str mixin a Enum.

**Výstup:** Typ enum a jeho členové v pořadí deklarace.

**Postup a větve:** Obsahuje původní účely, data_donation a samostatné data_donation_cycle. Report_sharing není členem; sdílení reportu má jiný mechanismus.

**Vedlejší účinky:** Vznik typu a členů při načtení modulu; sama třída neuděluje souhlas nebo katalogový text.

**Chyby a meze:** Přítomnost člena neprokazuje vynucení všech operací, právní schválení textu nebo dostupnost UI. Dlouhý starší komentář o neodesílání nepřebíjí novou odesílací službu.

**Volající a souvislosti:** CONSENT_PURPOSES/SET, validace a darovací brány; reconsent politika vychází ze stejného množinového kontraktu.

**Čas a souběh:** Pořadí je deklarativní; prehled politiky jej záměrně nahrazuje abecedním tříděním.

<a id="symbol-834a38acfd5a1936"></a>

## `is_valid_purpose`

**ID:** SYMBOL-834a38acfd5a1936. **Zdroj:** `backend/models/consent_purpose.py:117–119`.

```python
def is_valid_purpose(purpose: str) -> bool:
```

**Účel:** Rozhodne, zda text patří mezi povolená jména účelů.

**Vstupy:** purpose s anotací str a module-level CONSENT_PURPOSE_SET.

**Výstup:** Bool členství v množině.

**Postup a větve:** Jediný výraz purpose in CONSENT_PURPOSE_SET; nově zahrnuje data_donation_cycle.

**Vedlejší účinky:** Bez čtení katalogu, uživatele nebo databáze.

**Chyby a meze:** Neověřuje existenci textu ani platný udělený souhlas. Přímý nehashovatelný vstup může porušit předpoklad helperu.

**Volající a souvislosti:** Validace účelů ve službách souhlasů; přesná API validace má další vrstvy.

**Čas a souběh:** Synchronní rozhodnutí nad sadou vytvořenou při načtení modulu.

<a id="symbol-bffcb1f609d6c0a5"></a>

## `smi_se_zastavit`

**ID:** SYMBOL-bffcb1f609d6c0a5. **Zdroj:** `backend/services/reconsent_policy.py:99–105`.

```python
def smi_se_zastavit(purpose: str) -> bool:
```

**Účel:** Určí, zda politika dovoluje pozastavení daného účelu po lhůtě.

**Vstupy:** Text purpose a explicitní mapa ZASTAVITELNE_PO_LHUTE se šesti účely.

**Výstup:** Bool; neznámý účel dává False.

**Postup a větve:** Ověří členství v pozitivním seznamu. Nově zahrnuje cyklus jako oddělenou podmnožinu darování.

**Vedlejší účinky:** Bez DB, změny souhlasu nebo vypnutí zařízení.

**Chyby a meze:** Povolení v politice neznamená, že právě uplynula lhůta nebo že procesní přepínač skutečně zapíná zastavení.

**Volající a souvislosti:** Reconsent stav a prehled politiky; obecná has_consent posuzuje konkrétní účinný stav jinou funkcí.

**Čas a souběh:** Synchronní součást rozhodnutí; neznámý účel se automaticky nestává zastavitelným.

<a id="symbol-d301b5a50b97be41"></a>

## `duvod`

**ID:** SYMBOL-d301b5a50b97be41. **Zdroj:** `backend/services/reconsent_policy.py:108–114`.

```python
def duvod(purpose: str) -> str | None:
```

**Účel:** Vrátí vysvětlení pozastavitelnosti známého účelu.

**Vstupy:** Text purpose a dvě jmenovité mapy politiky.

**Výstup:** Řetězec důvodu, nebo None pro nezařazené jméno.

**Postup a větve:** Nejprve pozitivní mapa, potom NIKDY_NEZASTAVOVAT. Neshoda s oběma vrátí None.

**Vedlejší účinky:** Žádná mutace, DB nebo skutečné pozastavení.

**Chyby a meze:** Text odůvodnění není nezávislý důkaz bezpečnosti nebo právní stanovisko. Při hypotetickém překryvu má první mapa přednost.

**Volající a souvislosti:** prehled politiky pro dohled a související diagnostický výklad.

**Čas a souběh:** Používá právě načtené konstanty; nečte historické rozhodnutí uživatele.

<a id="symbol-7340cef02b488f9b"></a>

## `prehled`

**ID:** SYMBOL-7340cef02b488f9b. **Zdroj:** `backend/services/reconsent_policy.py:117–132`.

```python
def prehled() -> dict[str, dict[str, str | bool]]:
```

**Účel:** Sestaví vysvětlující mapu všech kanonických účelů pro dohled.

**Vstupy:** CONSENT_PURPOSE_SET a dva lokální helpery politiky.

**Výstup:** Nová mapa purpose → smi_se_zastavit a duvod pro osm účelů.

**Postup a větve:** Abecedně setřídí kanonickou sadu. Každému přiřadí bool a důvod, při neznámém odůvodnění explicitní náhradní větu.

**Vedlejší účinky:** Bez osobních údajů a databázového dotazu; nevytváří záznamy souhlasů.

**Chyby a meze:** Přehled je politika, nikoli seznam skutečně pozastavených uživatelů. Nový kanonický člen se objeví i bez rozhodnutí o povoleném zastavení.

**Volající a souvislosti:** Dohled a dokumentace souhlasové politiky; navazuje na společný enum.

**Čas a souběh:** Při každém volání skládá nový výstup; nenahrazuje runtime konfiguraci nebo datum aktivní verze textu.

## Konstanty, enum hodnoty a doplňková pole

- **FORMAT_VERSION** — Formát nových datových balíčků 1.2.0 (B-7, 3. 11. 2026; dřív 1.1.0, podle komentáře ve zdroji žádný balíček 1.1.0 neodešel); nezávislý na čísle exporteru. Nová přítomnost subject/body potřebuje samostatně ověřenou návaznost všech čtecích a importních vrstev. Zdroj `backend/services/donation/__init__.py:14`; FIELD-SUBJECT-CONSENT-01.
- **EXPORTER_VERSION** — Verze exporteru 1.0.0; rovnost s formátem se nepředpokládá. Zdroj `backend/services/donation/__init__.py:15`; FIELD-SUBJECT-CONSENT-02.
- **logger** — Logger souhlasové brány; zachycená chyba uvádí user_id a název typu, nikoli záznam zdravotních dat. Zdroj `backend/services/donation/souhlas.py:15`; FIELD-SUBJECT-CONSENT-03.
- **DATA_DONATION_PURPOSE** — Obecný účel data_donation z kanonického enum, nezávislý na zapnutí darování. Zdroj `backend/services/donation/souhlas.py:17`; FIELD-SUBJECT-CONSENT-04.
- **DATA_DONATION_CYCLE_PURPOSE** — Samostatný účel data_donation_cycle. Platnost obecného souhlasu jej nenahrazuje. Zdroj `backend/services/donation/souhlas.py:19`; FIELD-SUBJECT-CONSENT-05.
- **POHLAVI** — Přesně female, male, other a undisclosed pro projekci sex; jiné hodnoty vynechá a vysvětlí důvodem. Zdroj `backend/services/donation/subjekt.py:19`; FIELD-SUBJECT-CONSENT-06.
- **TEHOTENSTVI** — Přesně pregnant, not_pregnant a undisclosed; výstup navíc podléhá účinné kategorii cycle. Zdroj `backend/services/donation/subjekt.py:20`; FIELD-SUBJECT-CONSENT-07.
- **PASMA_VEKU** — Deklarovaný katalog <18, 18–24, pětileté skupiny 25–69 a 70+. Helper je počítá vlastními větvemi, ne indexem této tuple. Zdroj `backend/services/donation/subjekt.py:22`; FIELD-SUBJECT-CONSENT-08.
- **PASMA_DELKY** — Katalog <1, 1–4, 5–9, 10–19, 20–29 a 30+ dokončených roků diabetu; nejde o klinická stadia. Zdroj `backend/services/donation/subjekt.py:24`; FIELD-SUBJECT-CONSENT-09.
- **R_NAROZENI_NEVYPLNENO** — datum_narozeni_nevyplneno: vstup narození je None. Zdroj `backend/services/donation/subjekt.py:27`; FIELD-SUBJECT-CONSENT-10.
- **R_NAROZENI_PO_ZACATKU** — datum_narozeni_po_zacatku_dat: narození následuje po referenčním dni. Zdroj `backend/services/donation/subjekt.py:28`; FIELD-SUBJECT-CONSENT-11.
- **R_DIAGNOZA_NEVYPLNENA** — datum_diagnozy_nevyplneno: vstup diagnózy je None. Zdroj `backend/services/donation/subjekt.py:29`; FIELD-SUBJECT-CONSENT-12.
- **R_DIAGNOZA_PO_ZACATKU** — diagnoza_po_zacatku_dat: diagnóza následuje po referenčním dni. Zdroj `backend/services/donation/subjekt.py:30`; FIELD-SUBJECT-CONSENT-13.
- **R_POHLAVI_NEVYPLNENO** — nevyplneno_uzivatelem: profil existuje, ale sex není v allowlistu. Zdroj `backend/services/donation/subjekt.py:31`; FIELD-SUBJECT-CONSENT-14.
- **R_BODY_VYPNUTA** — kategorie_body_vypnuta: výška se neposuzuje, protože účinná kategorie body je vypnutá. Zdroj `backend/services/donation/subjekt.py:32`; FIELD-SUBJECT-CONSENT-15.
- **R_CYCLE_VYPNUTA** — kategorie_cycle_vypnuta: údaj pregnancy_status se nezařadí při vypnuté cycle bez zvláštního příznaku chybějícího souhlasu. Zdroj `backend/services/donation/subjekt.py:33`; FIELD-SUBJECT-CONSENT-16.
- **R_VYSKA_NEVYPLNENA** — nevyplneno_uzivatelem: body je zapnuté, ale helper nepřijal výšku. Zdroj `backend/services/donation/subjekt.py:34`; FIELD-SUBJECT-CONSENT-17.
- **R_TEHOTENSTVI_NEVYPLNENO** — nevyplneno_uzivatelem: cycle je účinně zapnuté, ale pregnancy_status není v allowlistu. Zdroj `backend/services/donation/subjekt.py:35`; FIELD-SUBJECT-CONSENT-18.
- **R_CYCLE_DATA_NOT_COLLECTED** — cycle_data_not_collected: tato větev nemá menstruační data; při cycle se důvod výslovně uvádí. Zdroj `backend/services/donation/subjekt.py:38`; FIELD-SUBJECT-CONSENT-19.
- **R_PROFIL_NEVYPLNEN** — profil_nevyplnen: chybí profil nebo předané pásmo nemá jiný vlastní důvod. Zdroj `backend/services/donation/subjekt.py:39`; FIELD-SUBJECT-CONSENT-20.
- **R_CYCLE_CONSENT_MISSING** — cycle_consent_missing: caller dočasně vypnul cycle kvůli samostatné souhlasové bráně. Zdroj `backend/services/donation/subjekt.py:41`; FIELD-SUBJECT-CONSENT-21.
- **CARE_ANALYTICS** — Účel péče a analytiky; v politice není povolené zastavení po lhůtě. Zdroj `backend/models/consent_purpose.py:86`; FIELD-SUBJECT-CONSENT-22.
- **MODEL_TRAINING** — Samostatný účel tréninku modelu; přítomnost souhlasu nedokládá konkrétní použití dat. Zdroj `backend/models/consent_purpose.py:87`; FIELD-SUBJECT-CONSENT-23.
- **LABS_DOCS_PROCESSING** — Účel zpracování laboratorních dokumentů; vlastní operace mají další brány. Zdroj `backend/models/consent_purpose.py:88`; FIELD-SUBJECT-CONSENT-24.
- **THIRD_PARTY_INTEGRATIONS** — Účel integrací; explicitní odvolání se liší od nezastavování po lhůtě. Zdroj `backend/models/consent_purpose.py:89`; FIELD-SUBJECT-CONSENT-25.
- **CRASH_REPORTS** — Účel hlášení pádů, oddělený od automatické diagnostiky. Zdroj `backend/models/consent_purpose.py:90`; FIELD-SUBJECT-CONSENT-26.
- **ANALYTICS_DIAGNOSTICS** — Samostatný diagnostický účel; obecný souhlas s péčí jej nenahrazuje. Zdroj `backend/models/consent_purpose.py:94`; FIELD-SUBJECT-CONSENT-27.
- **DATA_DONATION** — Enum hodnota data_donation; obecná darovací brána používá právě tento řetězec. Zdroj `backend/models/consent_purpose.py:98`; FIELD-SUBJECT-CONSENT-28.
- **DATA_DONATION_CYCLE** — Nová enum hodnota data_donation_cycle pro citlivou podmnožinu darování. Zdroj `backend/models/consent_purpose.py:102`; FIELD-SUBJECT-CONSENT-29.
- **CONSENT_PURPOSES** — Tuple všech osmi enum hodnot v pořadí deklarace; sekundární generator není nová raw funkce. Zdroj `backend/models/consent_purpose.py:111`; FIELD-SUBJECT-CONSENT-30.
- **CONSENT_PURPOSE_SET** — Frozen množina týchž hodnot pro členství a validaci; třídění až v politickém přehledu. Zdroj `backend/models/consent_purpose.py:114`; FIELD-SUBJECT-CONSENT-31.
- **ZASTAVITELNE_PO_LHUTE** — Pozitivní mapa šesti účelů včetně obecného darování a cyklu. Nevypovídá o aktuálním přepínači instalace nebo skutečně uplynulé lhůtě. Zdroj `backend/services/reconsent_policy.py:54`; FIELD-SUBJECT-CONSENT-32.
- **NIKDY_NEZASTAVOVAT** — Jmenovitá mapa care_analytics a third_party_integrations s projektovým odůvodněním; explicitní odvolání není touto politikou zakázané. Zdroj `backend/services/reconsent_policy.py:86`; FIELD-SUBJECT-CONSENT-33.

## Generátor hodnot

`CONSENT_PURPOSES` používá jeden sekundární generator pro členy enum. Je popsán jako role deklarace, nikoli jako osmnáctá funkce. Původní raw identity ani počty aplikačních testů se tím nezvyšují.
