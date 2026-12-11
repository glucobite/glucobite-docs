# Texty darování a správce z konfigurace (F0): testy

Skupina F běhu F0 (3. 11. 2026) přesunula jméno a kontakt správce darovaných dat z textů dokumentů do konfigurace serveru. Dodávané texty dokumentů k darování (`backend/contracts/donation/texts/` pro `cs`, `en` a `sk`) nesou jen zástupné značky. Služba `backend/services/donation/dokumenty.py` do nich při čtení dosadí hodnoty `DONATION_CONTROLLER_NAME` a `DONATION_CONTROLLER_EMAIL`, nebo větu „nenastaveno“. Tato stránka popisuje šest definic testového modulu, který to hlídá.

[Rozcestník této reference](README.md) · [Vývojová příručka](../../../vyvoj/testy-darovani-a-historie.md) · [Schránka, profil a účet](f9s-schranka-2026-10-25.md)

## Původ a způsob čtení

Celý zdroj `backend/tests/test_f0_darovani_navrh_spravce_z_konfigurace_2026_11_03.py` byl přečten ve stavu HEAD `d11b6634b`, SHA-256 (po převodu konců řádků na LF) `ca2cecd9dbebf8f4628dee3d5fda43eb07624832800c5fef08a296937f4a492a`, 101 řádků. Soubor přibyl commitem `3c63b15df` (3. 11. 2026), který je předkem revize `d240ba394`. Z ní projekt podle evidence 12. 11. 2026 nasadil backend 1.55.1. Commit `f3c66a4dc` (RUN10, 13. 11. 2026) změnil řádky 52–60; tato podoba je předkem revize `30149fb0c` backendu 1.55.2, nasazeného 16. 11. 2026, a je i v revizi `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026. Commit `59f6a6623` (13. 11. 2026) změnil konec testu `test_f_config_a_env_example_2026_11_03` (ř. 101–103); na HEAD `2e686dc1d` má soubor 103 řádků a SHA-256 (po převodu konců řádků na LF) `58cf2ed801727a4a4a682fb3246372579910e312c8bdfecabf5a98d224c4fc7a`. I tato změna je v backendu 1.55.2 (od 16. 11. 2026) a 1.56.0 (od 18. 11. 2026). Commit `0373c3a8d` (13. 11. 2026) změnil v testu `test_f_config_a_env_example_2026_11_03` jen ř. 102; na HEAD `0373c3a8d` má soubor dál 103 řádků a SHA-256 (po převodu konců řádků na LF) `a4a834caac2da830de2f49c687e0f0fb4d13aa15cda59a3da9149b6a441d4e87`. I tato změna je v backendu 1.55.2 (od 16. 11. 2026) a 1.56.0 (od 18. 11. 2026). Commit `d8e0e579f` (16. 11. 2026) přepsal konec testu `test_f_config_a_env_example_2026_11_03` (ř. 103–105); na HEAD `43f1128c8` má soubor 105 řádků a SHA-256 (po převodu konců řádků na LF) `fa8da8ad592225bb13b5af9f97ddf8e520a553395227898a4d16504593f98819`. Commit `d8e0e579f` je předkem revize `30149fb0c` backendu 1.55.2 (16. 11. 2026) i revize `1dae80729` backendu 1.56.0 (18. 11. 2026). Commit `7507213ed` (1. 12. 2026, backend 1.56.7, nasazen 2. 12. 2026) nahradil v testu `test_f_soubory_bez_jmena_a_emailu_majitele_2026_11_03` řádek 51 dvěma řádky (komentář a aserce stavu `approved`); soubor má na této revizi 106 řádků a zbytek těla tohoto testu i všechny další definice jsou o řádek níž, než uvádí tato stránka. Rozsahy určilo ruční čtení řádků bez parseru aplikace. **Žádný zde popsaný test ani aplikační import nebyl vykonán.**

Ve zdroji je šest vlastních definic: fixture `bez_spravce` a pět test_ funkcí. Parametrizace dává dohromady devět případů (3 + 3 + 1 + 1 + 1). Modul importuje `json`, `Path`, `pytest`, službu `services.donation.dokumenty` jako `D` a testového pomocníka `tests._otisky_majitele` jako `om`.

## Co se změnilo v RUN10

Před RUN10 test vyžadoval, aby každý dokument začínal označením `OZNACENI[lang]`. Od commitu `f3c66a4dc` naopak hlídá, že toto označení, slova `NÁVRH` a `DRAFT`, zástupné texty typu „[doplní se]“, zmínky o advokátovi a ikona otazníku v názvu ani textu dokumentu nejsou. Pole `status` dodávaných textů tehdy zůstalo `draft` a test to vyžadoval. Commit `7507213ed` (backend 1.56.7) texty přepnul na `approved` a v testu nahradil aserci `data["status"] == "draft"` komentářem o potvrzení právních textů majitelem a asercí `data["status"] == "approved"`.

Docstring modulu (ř. 1–15) a konstanta `OZNACENI` tuto změnu nezachycují. Docstring dál popisuje texty jako zřetelně označený návrh a `OZNACENI` nese původní řetězce označení, které se teď hledají jako nepřítomné. Jde o zastaralý komentář ve zdroji, ne o změnu chování (FIND-D3-2456).

## Deklarace modulu

- `BACKEND` (ř. 26): kořen `backend/` odvozený od umístění testového souboru.
- `TEXTY` (ř. 27): složka `contracts/donation/texts` pod `BACKEND`.
- `OZNACENI` (ř. 28–32): slovník tří řetězců dřívějšího označení textů pro `cs`, `sk` a `en`. Od RUN10 slouží jen k ověření, že označení v textech není.

Tyto tři deklarace nemají samostatnou identitu v registru. Jsou popsané zde jako seskupené konstanty modulu a nepočítají se mezi definice.

## Pomocník otisků majitele

`tests._otisky_majitele` rozseká text na slova a jejich části, každou část osolí a otiskne a porovná s uloženými otisky údajů majitele. Hodnoty samotné v testech nejsou. Bez soli otisků (veřejná kopie repozitáře bez složky `docs/`) vrací `najdi` prázdnou množinu, takže hledání údajů majitele nic nehlídá. V soukromém repozitáři bez soli pomocník vyhodí `AssertionError`, aby se pojistka tiše nevypnula.

## Přehled definic

- [bez_spravce](#symbol-3572e23d0bfcf86d) — Připraví nastavení bez správce darovaných dat: jméno i kontakt správce jsou prázdné.
- [test_f_soubory_bez_jmena_a_emailu_majitele_2026_11_03](#symbol-6b35635ecf9919fd) — Hlídá, že dodávané texty dokumentů k darování neobsahují údaje majitele ani označení rozpracovaného textu a že správce je v nich jen zástupnou značkou.
- [test_f_bez_konfigurace_text_rekne_nenastaveno_2026_11_03](#symbol-7834ed4b75b1e049) — Hlídá, že bez nastaveného správce služba dosadí do textů větu „nenastaveno“ a nenechá v nich zástupnou značku.
- [test_f_s_konfiguraci_dosadi_spravce_2026_11_03](#symbol-8b52f29b47182d95) — Hlídá, že nastavené jméno a kontakt správce se dosadí do textů všech tří jazyků.
- [test_f_souhlas_v6_zustava_beze_zmeny_2026_11_03](#symbol-39132c4946447dcf) — Hlídá, že texty dokumentů k darování nejsou svázané se souhlasovým registrem `consent_texts.json` a že souhlas `data_donation` v registru zůstává.
- [test_f_config_a_env_example_2026_11_03](#symbol-48ee3f28b6bc6927) — Hlídá, že konfigurace má pole pro správce darovaných dat s prázdnou výchozí hodnotou a že je uvádí vzor `.env.example`.

## Jednotlivé definice

<a id="symbol-3572e23d0bfcf86d"></a>
<a id="symbol-symbol-3572e23d0bfcf86d"></a>

### bez_spravce

`SYMBOL-3572e23d0bfcf86d` · zdrojové řádky 36–41 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def bez_spravce(monkeypatch):
```

**Účel:** Připraví nastavení bez správce darovaných dat: jméno i kontakt správce jsou prázdné.

**Vstupy a předpoklady:** Vestavěná fixture `monkeypatch`; uvnitř importuje `settings` z `config`. Dekorátor `pytest.fixture` (rozsah jednoho testu).

**Výstup:** Dvojice `(monkeypatch, settings)`, kterou test použije k dalším úpravám nastavení.

**Postup a rozhodování:** Přes `monkeypatch.setattr` nastaví `settings.donation_controller_name` a `settings.donation_controller_email` na prázdný řetězec a obě hodnoty vrátí.

**Vedlejší účinky:** Dočasná změna sdíleného objektu `settings` v procesu; pytest ji po testu vrátí.

**Chyby a meze:** Mění jen dvě pole. Ostatní nastavení ani případný soubor `.env` neovlivní.

**Volající a návaznosti:** test_f_bez_konfigurace_text_rekne_nenastaveno_2026_11_03 a test_f_s_konfiguraci_dosadi_spravce_2026_11_03.

**Životní cyklus:** Nová instance pro každý případ testu. NOT_EXECUTED. Platí společný přijatý kontext testování; commit 3c63b15df (3. 11. 2026) je předkem backendu 1.55.1 (d240ba394, nasazen 12. 11. 2026); změna RUN10 f3c66a4dc (13. 11. 2026) je předkem backendu 1.55.2 (30149fb0c, nasazen 16. 11. 2026). Obě jsou i v revizi 1dae80729 backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 36–41 (spojených znakem LF, bez dekorátorů): `16ff51d70e559ebef02b610aa01e77853268bc5152ee215c9f2457094d381987`.

<a id="symbol-6b35635ecf9919fd"></a>
<a id="symbol-symbol-6b35635ecf9919fd"></a>

### test_f_soubory_bez_jmena_a_emailu_majitele_2026_11_03

`SYMBOL-6b35635ecf9919fd` · zdrojové řádky 45–62 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_f_soubory_bez_jmena_a_emailu_majitele_2026_11_03(lang):
```

**Účel:** Hlídá, že dodávané texty dokumentů k darování neobsahují údaje majitele ani označení rozpracovaného textu a že správce je v nich jen zástupnou značkou.

**Vstupy a předpoklady:** `lang` z parametrizace `cs`, `en`, `sk` (tři případy); čte `backend/contracts/donation/texts/<lang>.json` jako text UTF-8.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Nejdřív pomocník `om.najdi` hledá v celém textu souboru osolené otisky jména, příjmení, e-mailového jména a provozního uživatele majitele; nález musí být prázdný. Potom soubor rozparsuje a očekává `status == "approved"` (do commitu `7507213ed` `status == "draft"`). Od RUN10 u každého dokumentu kontroluje, že `body_markdown` neobsahuje řetězec `OZNACENI[lang]` a že `body_markdown` ani `title` neobsahují žádnou z deseti značek: `NÁVRH`, `DRAFT`, `(NÁVRH)`, `[doplní`, `[Doplní`, `[to be`, `[To be`, `advokát`, `Lawyer` a ikona otazníku. Nakonec spojený `body_markdown` všech dokumentů musí obsahovat zástupné značky `D.ZASTUPNE_SPRAVCE` a `D.ZASTUPNE_EMAIL`.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Hledání údajů majitele funguje jen v soukromém repozitáři se solí otisků. Ve veřejné kopii bez soli a bez složky `docs/` vrací `om.najdi` prázdnou množinu a tato část nic nehlídá; v soukromém repozitáři bez soli pomocník vyhodí AssertionError. Značky se hledají jako přesné podřetězce, takže malá písmena (například „návrh“ nebo „lawyer“) nezachytí. Na revizi `7507213ed` test vyžaduje `status` `approved` (předtím `draft`). Podle záznamu projektu dokumenty k darování schválil advokát (majitel 2. 12. 2026); test sám kontroluje jen hodnotu v souboru.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán. Hlídá texty, které čte `services/donation/dokumenty.py`.

**Životní cyklus:** Tři případy parametrizace. Aserce ř. 52–60 přidal RUN10 (f3c66a4dc). NOT_EXECUTED. Platí společný přijatý kontext testování; commit 3c63b15df (3. 11. 2026) je předkem backendu 1.55.1 (d240ba394, nasazen 12. 11. 2026); změna RUN10 f3c66a4dc (13. 11. 2026) je předkem backendu 1.55.2 (30149fb0c, nasazen 16. 11. 2026). Obě jsou i v revizi 1dae80729 backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 45–62 (spojených znakem LF, bez dekorátorů): `72e97a4c9ece9640e3ad66735467a6156361efd1e233a431c471dd2c84073484`.

<a id="symbol-7834ed4b75b1e049"></a>
<a id="symbol-symbol-7834ed4b75b1e049"></a>

### test_f_bez_konfigurace_text_rekne_nenastaveno_2026_11_03

`SYMBOL-7834ed4b75b1e049` · zdrojové řádky 66–72 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_f_bez_konfigurace_text_rekne_nenastaveno_2026_11_03(bez_spravce, lang):
```

**Účel:** Hlídá, že bez nastaveného správce služba dosadí do textů větu „nenastaveno“ a nenechá v nich zástupnou značku.

**Vstupy a předpoklady:** Fixture `bez_spravce` a `lang` z parametrizace `cs`, `en`, `sk` (tři případy).

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Zavolá `D.dokumenty(lang)` a spojí `body_markdown` všech dokumentů. Spojený text musí obsahovat obě části `D.NENASTAVENO[lang]` (jméno i kontakt) a nesmí obsahovat `D.ZASTUPNE_SPRAVCE` ani `D.ZASTUPNE_EMAIL`. Po odstranění dvojitých složených závorek v něm nesmí zůstat žádná „{“.

**Vedlejší účinky:** Čtení textů služby ze souborů; jinak žádné.

**Chyby a meze:** Nekontroluje počet ani umístění věty. Kdyby služba soubor jazyka nenašla nebo ho nepřečetla, použije český text a prázdný seznam dokumentů vrátí, až když nejde použít ani ten; v obou případech první očekávání selže.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán. Volá `services.donation.dokumenty.dokumenty`, která dosazuje přes `spravce_z_konfigurace`.

**Životní cyklus:** Tři případy parametrizace. NOT_EXECUTED. Platí společný přijatý kontext testování; commit 3c63b15df (3. 11. 2026) je předkem backendu 1.55.1 (d240ba394, nasazen 12. 11. 2026); změna RUN10 f3c66a4dc (13. 11. 2026) je předkem backendu 1.55.2 (30149fb0c, nasazen 16. 11. 2026). Obě jsou i v revizi 1dae80729 backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 66–72 (spojených znakem LF, bez dekorátorů): `68b99d8c2266532ae33016df6a3df48aa285ab96c28fe1dee8b7bf6495c0c3eb`.

<a id="symbol-8b52f29b47182d95"></a>
<a id="symbol-symbol-8b52f29b47182d95"></a>

### test_f_s_konfiguraci_dosadi_spravce_2026_11_03

`SYMBOL-8b52f29b47182d95` · zdrojové řádky 75–83 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_f_s_konfiguraci_dosadi_spravce_2026_11_03(bez_spravce):
```

**Účel:** Hlídá, že nastavené jméno a kontakt správce se dosadí do textů všech tří jazyků.

**Vstupy a předpoklady:** Fixture `bez_spravce`; test pak nastaví vymyšlené jméno a vymyšlený testovací e-mail (nejde o skutečné údaje).

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Přes `monkeypatch` nastaví `donation_controller_name` a `donation_controller_email`. Pro `cs`, `en` a `sk` zavolá `D.dokumenty` a ve spojeném `body_markdown` očekává aspoň čtyři výskyty jména i e-mailu a žádný výskyt věty `D.NENASTAVENO[lang][0]`.

**Vedlejší účinky:** Dočasná změna `settings`, kterou pytest po testu vrátí.

**Chyby a meze:** Mez „aspoň čtyři“ vychází z počtu zástupných značek v dodávaných textech (v textech dokumentů českého souboru je každá značka pětkrát, šestý výskyt je jen v poznámce `_poznamka` mimo dokumenty; ve slovenském souboru je značka e-mailu v dokumentech jen čtyřikrát, takže tam mez vychází přesně; statické počítání). Neověřuje, ve kterých dokumentech výskyty jsou.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Platí společný přijatý kontext testování; commit 3c63b15df (3. 11. 2026) je předkem backendu 1.55.1 (d240ba394, nasazen 12. 11. 2026); změna RUN10 f3c66a4dc (13. 11. 2026) je předkem backendu 1.55.2 (30149fb0c, nasazen 16. 11. 2026). Obě jsou i v revizi 1dae80729 backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 75–83 (spojených znakem LF, bez dekorátorů): `26254572bad8b2fcaad42f7e044d9c874bfb620d8004a74993e108e9959091d7`.

<a id="symbol-39132c4946447dcf"></a>
<a id="symbol-symbol-39132c4946447dcf"></a>

### test_f_souhlas_v6_zustava_beze_zmeny_2026_11_03

`SYMBOL-39132c4946447dcf` · zdrojové řádky 86–92 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_f_souhlas_v6_zustava_beze_zmeny_2026_11_03():
```

**Účel:** Hlídá, že texty dokumentů k darování nejsou svázané se souhlasovým registrem `consent_texts.json` a že souhlas `data_donation` v registru zůstává.

**Vstupy a předpoklady:** Bez parametrů; čte `backend/consent_texts.json` a zdroj `backend/services/donation/dokumenty.py`.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Rozparsuje `consent_texts.json` a očekává, že jeho JSON text obsahuje řetězec `data_donation`. Zdroj `dokumenty.py` nesmí obsahovat řetězec `consent_texts`.

**Vedlejší účinky:** Jen čtení dvou souborů.

**Chyby a meze:** Název a docstring mluví o souhlasu ve verzi 6, který zůstává „beze změny“. Tělo ale verzi ani znění nekontroluje. Na HEAD má `data_donation` v `consent_texts.json` verzi 7 (commit 4d7f4258e, RUN10) a test by změnu znění nezachytil (FIND-D3-2681).

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Platí společný přijatý kontext testování; commit 3c63b15df (3. 11. 2026) je předkem backendu 1.55.1 (d240ba394, nasazen 12. 11. 2026); změna RUN10 f3c66a4dc (13. 11. 2026) je předkem backendu 1.55.2 (30149fb0c, nasazen 16. 11. 2026). Obě jsou i v revizi 1dae80729 backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 86–92 (spojených znakem LF, bez dekorátorů): `8fc22e3f6aa911f369b42e217b7db1ba08c3fee77cac8c0763338e8b40dee91c`.

<a id="symbol-48ee3f28b6bc6927"></a>
<a id="symbol-symbol-48ee3f28b6bc6927"></a>

### test_f_config_a_env_example_2026_11_03

`SYMBOL-48ee3f28b6bc6927` · zdrojové řádky 95–105 · stav **NEPROVEDENO** · nová deterministická identita.

```python
def test_f_config_a_env_example_2026_11_03():
```

**Účel:** Hlídá, že konfigurace má pole pro správce darovaných dat s prázdnou výchozí hodnotou a že je uvádí vzor `.env.example`.

**Vstupy a předpoklady:** Bez parametrů; importuje třídu `Settings` z `config` a čte `.env.example` v kořeni repozitáře.

**Výstup:** Při splnění všech očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Výchozí hodnota `Settings.model_fields["donation_controller_name"]` i `["donation_controller_email"]` musí být prázdný řetězec. Od `0373c3a8d` (13. 11. 2026) musí `.env.example` obsahovat aktivní řádek `DONATION_CONTROLLER_NAME=` (test hledá text `\nDONATION_CONTROLLER_NAME=`, tedy řádek začínající tímto klíčem, který není prvním řádkem souboru); dřív vyžadoval zakomentovaný řádek `# DONATION_CONTROLLER_NAME=`. Od `59f6a6623` (13. 11. 2026) musí obsahovat také aktivní řádek `DONATION_CONTROLLER_EMAIL` s kontaktem projektu; dřív test vyžadoval zakomentovaný prázdný řádek. Od `d8e0e579f` (16. 11. 2026) se řádek neporovnává s konkrétní adresou: regulární výraz `(?m)^DONATION_CONTROLLER_EMAIL=[^@\s]+@glucobite\.app$` vyžaduje samostatný řádek s jednou adresou na doméně projektu. Podle komentáře testu nesmí adresa stát v testu doslova, protože by ji zachytila kontrola otisků údajů majitele. Adresa se zde neuvádí.

**Vedlejší účinky:** Jen čtení třídy a souboru.

**Chyby a meze:** Nekontroluje skutečný `.env` serveru ani hodnotu jména správce (projde i prázdný řádek `DONATION_CONTROLLER_NAME=`). Z adresy kontroluje jen tvar `<něco>@glucobite.app` bez mezer; konkrétní schránku nepozná. V kopii bez `.env.example` by selhal na chybějícím souboru.

**Volající a návaznosti:** Pytest podle názvu test_; zde nevykonán.

**Životní cyklus:** Jeden případ. NOT_EXECUTED. Platí společný přijatý kontext testování; commit 3c63b15df (3. 11. 2026) je předkem backendu 1.55.1 (d240ba394, nasazen 12. 11. 2026); změna RUN10 f3c66a4dc, změny konce testu 59f6a6623 a 0373c3a8d (13. 11. 2026) i změna d8e0e579f (16. 11. 2026) jsou předky backendu 1.55.2 (30149fb0c, nasazen 16. 11. 2026). Všechny jsou i v revizi 1dae80729 backendu 1.56.0, nasazeného 18. 11. 2026.

Otisk přesných řádků 95–105 (spojených znakem LF, bez dekorátorů): `7405233558f2fdb9e2b4da70bfbe27affbff3f96ad4f7cd48de968a3e51057f8`. Předchozí otisk řádků 95–103 ve stavu `0373c3a8d`: `310762582f58ad5590417e2bf0e78ec9f6862f2c1b705d44735a3f664faad935`; ve stavu `2e686dc1d`: `4c703e2608ee8bd293a0e28530e1395da290586cd7ee5d3bf6601265d30b0ca3`; řádků 95–101: `7c7d095e497e69b58d828e43aeb5185d292ed0b79ce2ede13b462c523546a8c9`.
