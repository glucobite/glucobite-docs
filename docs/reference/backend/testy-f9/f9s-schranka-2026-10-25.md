# Schránka, profil a účet: testové kontrakty F9s

Tato reference popisuje celý zdroj `backend/tests/test_f9s_schranka_2026_10_25.py` ve stavu `aae0f183f`, SHA-256 `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`. Commit `700456a50` (19. 11. 2026) v něm nahradil smyšlené e-mailové adresy v testu validace kontaktu adresami na vyhrazené doméně `example.com`; tvrzení testu se nezměnila a ostatní rozsahy jsou shodné se stavem `4d7f4258e`. Proti prvnímu popsanému snímku (`2a4273ac…`) se do snímku `9cf223e7…` změnila čtyři těla: `_zapni` od RUN9 nastavuje vymyšleného příjemce jen v paměti testu, test odvolání ho před odvoláním zase odebere, manifest balíčku má formát 1.2.0 a dokumenty návrhu verzi 0.2.0 se správcem z konfigurace. RUN10 (`f3c66a4dc`, 13. 11. 2026) pak změnil dvě dokumentová těla: dokumenty k darování mají verzi 0.3.0-2026-11-13 a oba testy vyžadují, že text označení NÁVRH ani DRAFT neobsahuje. Commit `4d7f4258e` (RUN10, 13. 11. 2026, souhlas bez NÁVRH) změnil tělo testu verzí souhlasu: účel `data_donation` má verzi 7 a `data_donation_cycle` vlastní verzi 6. Backend 1.55.1 (`d240ba394`, nasazen 12. 11. 2026) obsahoval starší snímek `9cf223e7…`. Obě změny RUN10 jsou předky revize `30149fb0c` backendu 1.55.2, nasazeného 16. 11. 2026, a jsou i v revizi `1dae80729` backendu 1.56.0, nasazeného 18. 11. 2026. Ostatní rozsahy jsou textově shodné, nanejvýš posunuté (od RUN10 o jeden až tři řádky). Commit `7507213ed` (backend 1.56.7) změnil ve třech dokumentových testech jen očekávaný stav z `draft` na `approved`; počet řádků ani polohy se nezměnily. Obsahuje 103 syntaktických jednotek, z toho 60 test_ definic. **Všechny jsou NEPROVEDENÉ**. Paměťová schránka, testový klient a syntetické soubory nejsou skutečným doručením.

[Rozcestník](README.md) · [Výklad pro vývojáře](../../../vyvoj/testy-f9-schranka-profil-ucet.md)

## Přehled definic

- [test_adresa_schranky_jen_https_nebo_smycka_2026_10_25](#symbol-1f983e2cd5013118) — Specifikuje přípustné syntaktické adresy přijímací schránky.
- [test_vychozi_schranka_nenastavena_2026_10_25](#symbol-978cc8ec7a70e3f3) — Specifikuje očekávanou nenastavenou výchozí schránku.
- [test_klic_a_token_deterministicke_a_nespojitelne_2026_10_25](#symbol-42a6a5231df95c1b) — Specifikuje deterministické odvození klíče objektu a mazacího tokenu na syntetických vstupech.
- [_mock](#symbol-697c5d49feb60948) — Připraví zachytávání HTTP požadavků přes náhradní transport.
- [_mock._h](#symbol-bdde764f8932489a) — Zaznamená každý požadavek náhradního transportu a předá jej handleru.
- [test_nahrani_201_a_409_exists_je_uspech_2026_10_25](#symbol-340504653a104e3a) — Specifikuje přijetí uploadu a opakovaného již existujícího objektu.
- [test_nahrani_201_a_409_exists_je_uspech_2026_10_25._h](#symbol-6d3027eb2dd47072) — Vrátí postupně připravené odpovědi pro dva uploady.
- [test_odmitnuti_schrankou_dropbox_rejected_2026_10_25](#symbol-c915cd68fc5ee13d) — Specifikuje převod vybraných odmítnutí schránky do OdeslaniChyba.
- [test_odmitnuti_schrankou_dropbox_rejected_2026_10_25.lambda#1](#symbol-ff264452ae349689) — Vytvoří parametrizovanou odmítavou odpověď pro jeden požadavek.
- [test_nedostupna_schranka_dropbox_unreachable_2026_10_25](#symbol-38542527d2887168) — Specifikuje převod vybrané chyby spojení na bezpečný důvod.
- [test_nedostupna_schranka_dropbox_unreachable_2026_10_25._h](#symbol-5a302ef865ad856d) — Simuluje selhání spojení při uploadu.
- [test_bez_adresy_nic_neodesle_2026_10_25](#symbol-8ba0de76a5955f25) — Specifikuje odmítnutí uploadu a delete bez nastavené adresy.
- [test_bez_adresy_nic_neodesle_2026_10_25.lambda#1](#symbol-9b465e64ad0fb364) — Zaznamená případný nežádoucí request a vrátí syntetickou odpověď 201.
- [test_smazani_ve_schrance_2026_10_25](#symbol-5b4ab328fcc02d05) — Specifikuje mapování čtyř odpovědí na výsledek odstranění objektu.
- [test_smazani_ve_schrance_2026_10_25.lambda#1](#symbol-8996d457ec3f0d08) — Vrátí parametrizovaný status pro mazání.
- [_Zakazana](#symbol-f8b4b5d988233ddf) — Představuje factory, kterou vypnutý automat nesmí zavolat.
- [_Zakazana.__call__](#symbol-e1d581ea546fa297) — Označí nežádoucí vytvoření relace syntetickou chybou.
- [test_automat_bez_flagu_ani_adresy_nedela_db_dotaz_2026_10_25](#symbol-80c6aa78f1f3424d) — Specifikuje časný návrat odesílacího automatu při vypnuté funkci či chybějící URL.
- [test_tik_bez_schranky_neposila_2026_10_25](#symbol-2085f78d4b32ec5b) — Specifikuje, že tik bez adresy nevolá odeslání.
- [test_tik_bez_schranky_neposila_2026_10_25._due](#symbol-20e1d6296f80137c) — Vrátí prázdný seznam uživatelů ke stavbě balíčku.
- [test_tik_bez_schranky_neposila_2026_10_25._nesmi](#symbol-4aaabcad2b3e35a1) — Označí nežádoucí zavolání odesílací fáze.
- [test_tik_bez_schranky_neposila_2026_10_25._SF](#symbol-f80466f017f33b63) — Předá tiku inertní asynchronní kontext místo DB factory.
- [test_tik_bez_schranky_neposila_2026_10_25._SF.__call__](#symbol-f3572e525f4ad75b) — Vrátí adaptér testového kontextu pro tik bez schránky.
- [test_tik_bez_schranky_neposila_2026_10_25._SF.__aenter__](#symbol-41f9a46539d9f8b1) — Vydá inertní objekt místo relace při tiku bez schránky.
- [test_tik_bez_schranky_neposila_2026_10_25._SF.__aexit__](#symbol-62baeb29ec1a0a3c) — Ponechá případnou chybu testového kontextu viditelnou.
- [test_tik_se_schrankou_posila_2026_10_25](#symbol-25090737a3dd9dc0) — Specifikuje předání stejné factory odesílací fázi tiku při nastavené adrese.
- [test_tik_se_schrankou_posila_2026_10_25._due](#symbol-d06114bddb34babc) — Vyřadí stavbu balíčků ze scénáře odesílacího tiku.
- [test_tik_se_schrankou_posila_2026_10_25._posli](#symbol-23d7de4950ccb83c) — Zaznamená předanou factory odesílání a vrátí syntetický počet.
- [test_tik_se_schrankou_posila_2026_10_25._SF](#symbol-8f5d156d4e127a5b) — Zpřístupní inertní context manager tiku se schránkou.
- [test_tik_se_schrankou_posila_2026_10_25._SF.__call__](#symbol-5664b68165834031) — Vrátí tentýž testový adaptér při volání factory.
- [test_tik_se_schrankou_posila_2026_10_25._SF.__aenter__](#symbol-830b23ff8322dc26) — Vydá nový inertní objekt v testu předání factory.
- [test_tik_se_schrankou_posila_2026_10_25._SF.__aexit__](#symbol-31f4c57122ec27e0) — Ukončí kontext tiku se schránkou bez potlačení chyby.
- [test_dokumenty_navrh_ve_trech_jazycich_2026_10_25](#symbol-39dd472c08dc3605) — Specifikuje dostupné dokumenty k darování ve třech jazycích bez označení NÁVRH/DRAFT; název testu zůstal z doby návrhu.
- [test_dokumenty_jazyk_chybi_cs_2026_10_25](#symbol-c23c0d86e1a00c08) — Specifikuje normalizaci vybraných jazykových voleb dokumentů.
- [test_dokumenty_vadny_soubor_dk11_2026_10_25](#symbol-dcc7a606fd7c5e46) — Specifikuje odmítnutí vadného lokálního dokumentového JSON.
- [test_schemata_aditivni_2026_10_25](#symbol-a1479c633258331f) — Specifikuje aditivní pole schémat schránky na modelové úrovni.
- [test_routy_schranky_existuji_2026_10_25](#symbol-70c754a927bf491a) — Specifikuje deklarované routy pro send, revocation/send a documents.
- [test_kody_odeslani_unikatni_a_bez_kolize_2026_10_25](#symbol-0dc0ebe273db1583) — Specifikuje jedinečnost odesílacích reason codes a oddělení od obecných K kódů.
- [test_http_klient_jen_v_modulu_schranky_2026_10_25](#symbol-786d3f92f0c8494a) — Specifikuje úzkou textovou hranici httpx v exportních modulech.
- [test_logy_schranky_bez_klicu_tokenu_a_donor_id_2026_10_25](#symbol-c5448ac9a4541cf9) — Specifikuje omezenou statickou pojistku proti citlivým jménům v logování schránky.
- [_perzistentni](#symbol-254ff3ee13d9fd89) — Připraví ORM objekt s původním stavem pro K-F9-2 bez SELECT.
- [_historie](#symbol-3c6b51a797cff38e) — Vybere nově čekající history objekty z paměťové relace.
- [test_k_f9_2_nightscout_url_do_historie_nejde_2026_10_25](#symbol-f4e9423d6dd99430) — Specifikuje, že URL/UX změny nepatří do K9 historie nastavení.
- [test_k_f9_2_zalozeni_a_prepis_bez_stare_jen_allowlist_2026_10_25](#symbol-2ee6d2d40621cb3f) — Specifikuje allowlist při založení nastavení a náhradě blobu bez starého stavu.
- [test_k_f9_1_chyba_zjisteni_darovani_vymaz_neblokuje_2026_10_25](#symbol-aa91fe9d8e595a19) — Specifikuje neznámý stav darování při chybě savepointu před výmazem.
- [test_k_f9_1_chyba_zjisteni_darovani_vymaz_neblokuje_2026_10_25._Boom](#symbol-d207f1fd98d7a1a9) — Představuje DB náhradu, která selže při vstupu do savepointu.
- [test_k_f9_1_chyba_zjisteni_darovani_vymaz_neblokuje_2026_10_25._Boom.begin_nested](#symbol-9fa27a92aef015d5) — Vyvolá chybu ještě před vytvořením vnořené transakce.
- [test_k_f9_1_odpoved_vymazu_aditivni_2026_10_25](#symbol-4bcfb5db179311ba) — Specifikuje část aditivních defaultů odpovědi výmazu účtu.
- [test_migrace_0106_retez_a_aditivni_2026_10_25](#symbol-96e9b1a0db664708) — Specifikuje lokální řetěz a vybrané textové vlastnosti migrace 0106.
- [_chyba](#symbol-e00ca2d7a0661a5d) — Vydá chybovou mapu z odpovědi API pro assertions.
- [_SF](#symbol-53c0ca40d30afc53) — Adaptuje jednu fixture DB relaci na callable async context manager.
- [_SF.__init__](#symbol-f3dce7e0169031ea) — Uloží předanou DB relaci do testového adaptéru.
- [_SF.__call__](#symbol-f61eea9302f1d525) — Vrátí existující testový session adaptér.
- [_SF.__aenter__](#symbol-060db65a7a088e76) — Předá uloženou fixture DB relaci do async with.
- [_SF.__aexit__](#symbol-0027649a1b72f9fa) — Ponechá výjimku asynchronního kontextu nepotlačenou.
- [_FalesnaSchranka](#symbol-85f72cb6705fdd3e) — Představuje přijímací schránku uloženou pouze v paměti testu.
- [_FalesnaSchranka.__init__](#symbol-215263cd4b668c42) — Připraví prázdnou paměť falešné schránky.
- [_FalesnaSchranka.__call__](#symbol-45625eebe9391f4b) — Obslouží jeden request paměťové falešné schránky.
- [_zapni](#symbol-2b3daeb01a72d9bb) — Přepne testové nastavení darování, připojí falešnou schránku a nastaví vymyšleného příjemce jen v paměti testu.
- [_priprav_balicek](#symbol-8f2a3e4f436b6fcb) — Připraví ready balíček přímým vložením a falešnými bajty.
- [test_status_bez_schranky_dropbox_configured_false_2026_10_25](#symbol-b9463fa08263300a) — Specifikuje stav schránky bez nastavené adresy přes testové API.
- [test_dokumenty_i_pri_vypnutem_darovani_2026_10_25](#symbol-ded426628d06fbcd) — Specifikuje dokumenty k darování i při vypnutém darování.
- [test_rucni_odeslani_a_opakovani_2026_10_25](#symbol-451cd9d5d2a9eeac) — Specifikuje ruční odeslání připraveného balíčku a jeho opakování.
- [test_odeslani_chyby_dk11_2026_10_25](#symbol-a9295f1a97cb3541) — Specifikuje několik bezpečně vracených chyb odeslání.
- [test_odeslani_chyby_dk11_2026_10_25._down](#symbol-b4629ff2324c078f) — Simuluje timeout spojení pro API chybu odeslání.
- [test_automat_odesle_po_souhlasu_2026_10_25](#symbol-bececabce1bfbeea) — Specifikuje automatické odeslání jednoho připraveného balíčku.
- [test_automat_bez_souhlasu_neodesle_2026_10_25](#symbol-61030d16d4b593b0) — Specifikuje neodeslání po odvolání základního souhlasu.
- [test_odvolani_do_schranky_smaze_odeslane_2026_10_25](#symbol-fcd0c6e508bc0607) — Specifikuje odeslání revokace a pokus o odstranění dříve odeslaného objektu.
- [test_k_f9_1_vymaz_uctu_hlasi_darovani_2026_10_25](#symbol-07731c33005d6e0a) — Specifikuje shrnutí darování při přímém hard_delete testového účtu.
- [_maly_model](#symbol-07f476e9dadc7b6b) — Sestaví malý syntetický model se třemi glykémiemi.
- [_soubory](#symbol-e6509c8835f6b9fa) — Sestaví testové soubory s přímými volitelnými kwargs.
- [test_bez_opt_in_v_balicku_zadny_email_ani_rodina_2026_10_25](#symbol-e39dec594db7de53) — Specifikuje absenci kontaktu a domácnosti bez přímého opt-in argumentu.
- [test_opt_in_kontakt_a_rodina_v_balicku_2026_10_25](#symbol-4d15d82d5c3d73ab) — Specifikuje tvar kontaktu a domácnosti při přímém předání builderu.
- [test_nastaveni_email_validace_a_none_beze_zmeny_2026_10_25](#symbol-c7696e130d20603f) — Specifikuje normalizaci a odmítání vybraných emailů v SettingsIn.
- [test_household_id_cisty_random_a_jednou_2026_10_25](#symbol-54cc12301efaf694) — Specifikuje textovou nezávislost generátoru household ID a délky sloupců.
- [test_nastaveni_kontakt_opt_in_a_vypnuti_smaze_2026_10_25](#symbol-d842f176136e0c60) — Specifikuje kontakt opt-in, zachování při vynechání a vymazání při false.
- [test_household_id_vznikne_jednou_2026_10_25](#symbol-015dac75de3fbea4) — Specifikuje stabilitu household ID při dvou postupných voláních.
- [test_skutecny_balicek_odeslan_a_jde_rozsifrovat_2026_10_25](#symbol-d2b6a5a664bc6a07) — Specifikuje stavbu a dešifrování syntetického balíčku přes skutečný builder a náhradní schránku.
- [test_pasmo_veku_po_5_letech_2026_10_25](#symbol-10203a03e62cb7be) — Specifikuje vybrané hranice pětiletého pásma věku.
- [test_pasmo_veku_a_delky_chybi_dk11_2026_10_25](#symbol-59add0492e3f341f) — Specifikuje důvody chybějícího či budoucího data pro pásma.
- [test_pasmo_delky_diabetu_2026_10_25](#symbol-da5c39cde3ce82ed) — Specifikuje vybraná pásma délky diabetu.
- [test_m1_vek_k_zacatku_dat_ne_z_posunuteho_kalendare_2026_10_25](#symbol-a8b87ee9090d89e0) — Specifikuje věk vůči původnímu referenčnímu okamžiku dat.
- [test_vyska_po_5_cm_2026_10_25](#symbol-1cab16333a2c206d) — Specifikuje zaokrouhlení vybraných výšek na pět centimetrů.
- [_subjekt](#symbol-8ec3d75a627df9a1) — Připraví syntetický subjekt s možností přepsat vstupy.
- [test_subjekt_jadro_bez_tela_a_cyklu_2026_10_25](#symbol-5b3bb5de3c631e8f) — Specifikuje povinné jádro subject bez volitelného těla a cyklu.
- [test_subjekt_telo_a_cyklus_se_souhlasem_2026_10_25](#symbol-9b92e07382a90698) — Specifikuje projekci těla a cyklu při přímo zapnutých kategoriích.
- [test_cyklus_bez_souhlasu_cycle_consent_missing_2026_10_25](#symbol-36cd1b8a6270609a) — Specifikuje reason cycle_consent_missing v přímé projekci.
- [test_subjekt_chybi_pohlavi_a_pasma_dk11_2026_10_25](#symbol-5586ed964e18162c) — Specifikuje neznámé pohlaví a pásma bez jejich nahrazení nulou.
- [test_subjekt_a_telo_v_balicku_odpovidaji_schematu_2026_10_25](#symbol-081249580106aa30) — Specifikuje syntetické body/subject soubory a jejich JSON schémata.
- [test_allowlist_f9m_bez_data_narozeni_2026_10_25](#symbol-0df9b312b376c879) — Specifikuje povolené F9-M položky bez přímých identifikačních názvů.
- [test_profil_api_pohlavi_a_tehotenstvi_aditivne_2026_10_25](#symbol-66e9a1c27b2b8e67) — Specifikuje přijetí a odmítání vybraných demografických modelových hodnot.
- [test_souhlas_cyklu_fail_closed_a_ucel_s_textem_2026_10_25](#symbol-663b1bef53072188) — Specifikuje fail-closed samostatného souhlasu cyklu a jeho deklaraci.
- [test_souhlas_cyklu_fail_closed_a_ucel_s_textem_2026_10_25._Rozbita](#symbol-287e3caca9723352) — Nahradí službu souhlasu cyklu vybranou chybovou variantou.
- [test_souhlas_cyklu_fail_closed_a_ucel_s_textem_2026_10_25._Rozbita.__init__](#symbol-1a3188f58611cd27) — Přijme ignorovanou relaci při konstrukci náhrady cyklu.
- [test_souhlas_cyklu_fail_closed_a_ucel_s_textem_2026_10_25._Rozbita.has_consent](#symbol-ee146448d657a8e2) — Vyvolá syntetickou chybu kontroly cyklu.
- [test_novy_text_souhlasu_jen_data_donation_verze_6_2026_10_25](#symbol-26d49e2af2918a61) — Specifikuje vlastní verzi 7 účelu data_donation, vlastní verzi 6 účelu data_donation_cycle a vnitřní shodu dalších verzí; název testu zůstal z verze 6.
- [test_vychozi_interval_1_den_2026_10_25](#symbol-d7e9e53237a52b15) — Specifikuje denní default ve třech Pydantic modelech nastavení.
- [test_texty_dokumentu_navrh_0_1_0_2026_10_25](#symbol-12cb89429af0c7bd) — Specifikuje dokumenty k darování verze 0.3.0-2026-11-13 bez označení NÁVRH/DRAFT a se správcem z konfigurace; název testu zůstal z verze 0.1.0.
- [test_pasma_zmrazena_pri_zapnuti_a_nemeni_se_2026_10_25](#symbol-a73568fa15077716) — Specifikuje neměnnost již zmrazeného věkového pásma identity.
- [test_profil_put_get_pohlavi_2026_10_25](#symbol-100e873186803727) — Specifikuje zachování a validaci demografických polí při několika PUT profilu.
- [test_balicek_s_cyklem_bez_souhlasu_bez_tehotenstvi_2026_10_25](#symbol-03255d384ca9f93d) — Specifikuje vliv samostatného souhlasu cyklu na náhled exportu.
- [test_profil_vraci_klice_sex_a_pregnancy_vzdy_a_prijme_null_2026_10_25](#symbol-4aab79e1d8916ca9) — Specifikuje vždy přítomné klíče demografie a explicitní null přes testové API.
- [test_texty_souhlasu_obsahuji_cyklus_ve_vsech_jazycich_2026_10_25](#symbol-28bda976ea0c262a) — Specifikuje dostupnost obou souhlasových účelů v odpovědi texts pro tři locale.

## Doplňkové deklarace a zápisy

### BACKEND

Řádky 32–32; `FIELD-TESTDELTA-53dd8c029b5088fd`. Typ: Path.

```python
BACKEND = Path(__file__).resolve().parents[1]
```

**Hodnota a platnost:** Kořen backendu pro nový modul F9s.

**Čtení a zápis:** Scénáře čtou zdroje, migrace a schémata podle konkrétních relativních cest.

**Meze:** Jde o kontext testů, ne obecný oprávněný přístup k datům.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

### URL

Řádky 33–33; `FIELD-TESTDELTA-cd06f81ede8d30c3`. Typ: str.

```python
URL = "http://127.0.0.1:8787"
```

**Hodnota a platnost:** Syntetická URL smyčky 127.0.0.1:8787.

**Čtení a zápis:** _mock a _zapni ji nastaví jen pro MockTransport.

**Meze:** Není doklad spuštěného lokálního serveru; žádný request neproběhl.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

### ENABLE

Řádky 421–422; `FIELD-TESTDELTA-f30ed5abc0fd51b2`. Typ: dict.

```python
ENABLE = {"categories": {}, "interval_days": 7, "adult_and_own_data": True,
          "consent_version": "5"}
```

**Hodnota a platnost:** Explicitní testové categories {}, interval 7, potvrzení dospělosti a consent_version5.

**Čtení a zápis:** Používá ji vybraný integrační scénář skutečného builderu.

**Meze:** Není aktuální default 1 nebo aktuální text 6. Starší verze 5 může při aktivní DB6 selhat.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

### self.db

Řádky 433–433; `FIELD-TESTDELTA-5ce3d854181f3420`. Typ: Předaná fixture relace.

```python
self.db = db
```

**Hodnota a platnost:** Odkaz db z konstruktoru _SF.

**Čtení a zápis:** __aenter__ vrací stejný objekt; __call__ neotevírá jinou relaci.

**Meze:** Adaptér necommituje, nerollbackuje a neuzavírá relaci.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

### self.objekty

Řádky 449–449; `FIELD-TESTDELTA-6be8a1d358fa8ae4`. Typ: dict[str,tuple[bytes,str|None]].

```python
self.objekty: dict[str, tuple[bytes, str | None]] = {}
```

**Hodnota a platnost:** Prázdná paměť objektů falešné schránky.

**Čtení a zápis:** __call__ zapisuje obsah+hash při PUT a odstraňuje při platném DELETE.

**Meze:** Není R2 persistencí, age validací nebo kvótou přijímače.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

### self.pozadavky

Řádky 450–450; `FIELD-TESTDELTA-e50e0f5104ac22ff`. Typ: list[httpx.Request].

```python
self.pozadavky: list[httpx.Request] = []
```

**Hodnota a platnost:** Prázdný seznam paměťových requestů.

**Čtení a zápis:** __call__ připojí každý request pro následné assertions.

**Meze:** Nejde o provozní log nebo seznam skutečného síťového provozu.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

### self.objekty[klic]

Řádky 460–460; `FIELD-TESTDELTA-6be8a1d358fa8ae4`. Typ: Zápis položky existujícího dict.

```python
self.objekty[klic] = (r.content, r.headers.get("x-gb-delete-hash"))
```

**Hodnota a platnost:** Do self.objekty[klic] se při PUT vloží r.content a x-gb-delete-hash.

**Čtení a zápis:** Writer je _FalesnaSchranka.__call__; čtou jej testy a DELETE větev téhož handleru.

**Meze:** Je to write-site k existujícímu poli objekty, nikoli nová deklarace nebo funkce.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

### AGE

Řádky 496–496; `FIELD-TESTDELTA-237a5e94ac172e95`. Typ: bytes.

```python
AGE = b"age-encryption.org/v1\n-> X25519 vymysleno\n--- vymysleno\n" + b"\x00" * 64
```

**Hodnota a platnost:** Falešná age podobná hlavička a 64 nulových bajtů.

**Čtení a zápis:** _priprav_balicek a revokace ji zapisují do testového outboxu.

**Meze:** Není platný ciphertext a úspěšné odeslání těchto bajtů neprokazuje dešifrovatelnost.

**Mutace:** Pouze popis zdroje. Případné mutace při běhu uvádějí konkrétní testové karty; nic nebylo vykonáno.

Doplňková deklarace nebo zápis; nepřičítá se jako funkce.

## Jednotlivé definice

<a id="symbol-1f983e2cd5013118"></a>
<a id="symbol-symbol-1f983e2cd5013118"></a>

### test_adresa_schranky_jen_https_nebo_smycka_2026_10_25

`SYMBOL-1f983e2cd5013118` · zdrojové řádky 47–51 · stav **NEPROVEDENO**.

```python
def test_adresa_schranky_jen_https_nebo_smycka_2026_10_25(monkeypatch, url, ok):
```

Dekorátory ve zdroji:

```python
@pytest.mark.parametrize('url, ok', [('', False), ('   ', False), ('https://schranka.example.org', True), ('https://schranka.example.org/', True), ('http://schranka.example.org', False), ('http://127.0.0.1:8787', True), ('http://localhost:8787', True), ('https://user:heslo@schranka.example.org', False), ('https://schranka.example.org/?token=x', False), ('ftp://schranka.example.org', False), ('nesmysl', False)])
```

**Účel:** Specifikuje přípustné syntaktické adresy přijímací schránky.

**Vstupy a předpoklady:** Přímé parametry: monkeypatch, url, ok. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pomocí monkeypatch nastaví donation_dropbox_url na parametr url a porovná bool z K.schranka_nastavena() s ok. Jen při ok ověří, že String z K.adresa_schranky() nekončí lomítkem.

**Vedlejší účinky:** Při případném vykonání: dočasná náhrada atributů konfigurace či služby. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** HTTPS a HTTP na povolené smyčce nejsou ověřená dostupnost serveru, správné TLS, oprávnění ani skutečné odeslání.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Parametrizace deklarovaná dekorátorem, nikoli samostatné nové funkce. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `08d9da4528b191d4ba387490f21a2cf4a4c033a7ebb1eb2384bfadb2886d5549`.

<a id="symbol-978cc8ec7a70e3f3"></a>
<a id="symbol-symbol-978cc8ec7a70e3f3"></a>

### test_vychozi_schranka_nenastavena_2026_10_25

`SYMBOL-978cc8ec7a70e3f3` · zdrojové řádky 54–58 · stav **NEPROVEDENO**.

```python
def test_vychozi_schranka_nenastavena_2026_10_25():
```

**Účel:** Specifikuje očekávanou nenastavenou výchozí schránku.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Na aktuální settings instanci očekává prázdnou URL, nenastavenou schránku a timeout/maximální velikost podle assertions.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nekonstruuje izolované Settings; odlišné skutečné prostředí může očekávání změnit. Dokumentace prostředí nenačítala.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `edc55de8ad0951c2bd950ebc277a2a685219e825244031fb8731673785b679c8`.

<a id="symbol-42a6a5231df95c1b"></a>
<a id="symbol-symbol-42a6a5231df95c1b"></a>

### test_klic_a_token_deterministicke_a_nespojitelne_2026_10_25

`SYMBOL-42a6a5231df95c1b` · zdrojové řádky 63–75 · stav **NEPROVEDENO**.

```python
def test_klic_a_token_deterministicke_a_nespojitelne_2026_10_25():
```

**Účel:** Specifikuje deterministické odvození klíče objektu a mazacího tokenu na syntetických vstupech.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Porovnává HMAC výsledky pro dvě pevná tajemství a dvě donation UUID, délky 32/64 hex, to, že klíč není podřetězcem tokenu a shodný otisk velkého/malého tokenu.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Zřetězené klic != k1d2 != k2d1 neporovnává všechny dvojice. Několik vzorků ani hex délka nejsou kryptografický důkaz nespojitelnosti.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `e5e11d841105bc5bc7767278b8a6208fd59a5e3fdbee4230d1ead519771308ce`.

<a id="symbol-697c5d49feb60948"></a>
<a id="symbol-symbol-697c5d49feb60948"></a>

### _mock

`SYMBOL-697c5d49feb60948` · zdrojové řádky 80–89 · stav **NEPROVEDENO**.

```python
def _mock(monkeypatch, handler):
```

**Účel:** Připraví zachytávání HTTP požadavků přes náhradní transport.

**Vstupy a předpoklady:** Přímé parametry: monkeypatch, handler. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: zachyceno.

**Postup a rozhodování:** Vytvoří list zachyceno a lokální adaptér _h, nastaví syntetickou URL a S._transport na httpx.MockTransport; vrátí zachyceno.

**Vedlejší účinky:** Při případném vykonání: dočasná náhrada atributů konfigurace či služby. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Přepisuje jen testový seam modulu. Jde o paměťový transport bez skutečné sítě a neověřuje R2.

**Volající a návaznosti:** V tomto modulu: test_nahrani_201_a_409_exists_je_uspech_2026_10_25, test_odmitnuti_schrankou_dropbox_rejected_2026_10_25, test_nedostupna_schranka_dropbox_unreachable_2026_10_25, test_smazani_ve_schrance_2026_10_25. Jde o testové vazby, nikoli produktové API.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `216cbea25ee797800ab4ecfe0c97e6ef8767ca34103e9b0c29b79c4e3a66b528`.

<a id="symbol-bdde764f8932489a"></a>
<a id="symbol-symbol-bdde764f8932489a"></a>

### _mock._h

`SYMBOL-bdde764f8932489a` · zdrojové řádky 83–85 · stav **NEPROVEDENO**.

```python
def _h(req: httpx.Request) -> httpx.Response:
```

**Účel:** Zaznamená každý požadavek náhradního transportu a předá jej handleru.

**Vstupy a předpoklady:** Přímé parametry: req: httpx.Request. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: handler(req).

**Postup a rozhodování:** Přidá request req do zachyceno a vrátí handler(req).

**Vedlejší účinky:** Při případném vykonání připojí předaný request do zachyceno a zavolá dodaný synchronní handler. Jeho další účinky nebo výjimky propagují; skutečná síť zde nevzniká.

**Chyby a meze:** Nevaliduje request ani odpověď. Výjimka dodaného handleru propaguje a synchronní callback není skutečný HTTP server.

**Volající a návaznosti:** Lexikální vlastník _mock; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `1ff8b12755eec6790a2bf40a032ddab9dd807bc88b9465aa1aa6a2d4318166bd`.

<a id="symbol-340504653a104e3a"></a>
<a id="symbol-symbol-340504653a104e3a"></a>

### test_nahrani_201_a_409_exists_je_uspech_2026_10_25

`SYMBOL-340504653a104e3a` · zdrojové řádky 93–108 · stav **NEPROVEDENO**.

```python
async def test_nahrani_201_a_409_exists_je_uspech_2026_10_25(monkeypatch):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Specifikuje přijetí uploadu a opakovaného již existujícího objektu.

**Vstupy a předpoklady:** Přímé parametry: monkeypatch. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Dva návraty 201 a 409 exists předá _nahraj. U prvního požadavku kontroluje PUT cestu, x-gb-delete-hash a hlavičky content-length/content-type; samostatně neporovnává req[0].content.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Druhý request nemá stejnou úplnou sadu assertions. Payload je jen falešná age obálka; úspěch náhrady neprokazuje platné šifrování nebo doručení.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `6a84b29e62414b982b2f08084a50f2181a8d8e436ec4b300401a5cc8115c0ebd`.

<a id="symbol-6d3027eb2dd47072"></a>
<a id="symbol-symbol-6d3027eb2dd47072"></a>

### test_nahrani_201_a_409_exists_je_uspech_2026_10_25._h

`SYMBOL-6d3027eb2dd47072` · zdrojové řádky 96–100 · stav **NEPROVEDENO**.

```python
def _h(r):
```

**Účel:** Vrátí postupně připravené odpovědi pro dva uploady.

**Vstupy a předpoklady:** Přímé parametry: r. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: httpx.Response(201, json={'key': 'd/' + 'a' * 32}); httpx.Response(409, json={'error': {'code': 'exists', 'message': 'x'}}).

**Postup a rozhodování:** Odebere next(stavy); pro 201 vrátí httpx.Response(201, json s key), jinak httpx.Response(409, json s error.code exists). Parametr r nevyužívá a konstruktoru Response nepředává request.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Při dalším volání by iterator skončil. Nemá persistenci, síť ani skutečnou kontrolu duplicitního objektu.

**Volající a návaznosti:** Lexikální vlastník test_nahrani_201_a_409_exists_je_uspech_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `f88030304f12da9ea8e41933eb490c8e3d0d4207f6d73124784832cf46dfce5d`.

<a id="symbol-c915cd68fc5ee13d"></a>
<a id="symbol-symbol-c915cd68fc5ee13d"></a>

### test_odmitnuti_schrankou_dropbox_rejected_2026_10_25

`SYMBOL-c915cd68fc5ee13d` · zdrojové řádky 119–126 · stav **NEPROVEDENO**.

```python
async def test_odmitnuti_schrankou_dropbox_rejected_2026_10_25(monkeypatch, stav, kod, zapis):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
@pytest.mark.parametrize('stav, kod, zapis', [(413, 'too_large', 'dropbox_rejected:too_large'), (400, 'not_age', 'dropbox_rejected:not_age'), (429, 'quota_exceeded', 'dropbox_rejected:quota_exceeded'), (409, 'neco_jineho', 'dropbox_rejected:neco_jineho'), (500, None, 'dropbox_rejected:server_error')])
```

**Účel:** Specifikuje převod vybraných odmítnutí schránky do OdeslaniChyba.

**Vstupy a předpoklady:** Přímé parametry: monkeypatch, stav, kod, zapis. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro parametr status/kód vrátí MockTransport odpověď, očekává status 502, reason dropbox_rejected, očekávaný zapisovaný kód a délku nejvýše 48.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Pokrývá uvedených pět kombinací, nikoli všechny kódy, malformované odpovědi nebo bezpečnost reálné schránky.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Parametrizace deklarovaná dekorátorem, nikoli samostatné nové funkce. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `a4abcd8d8fa3a9a9b97760c7e2b3883e2c4b19acb74159e1963d978562c0da92`.

<a id="symbol-ff264452ae349689"></a>
<a id="symbol-symbol-ff264452ae349689"></a>

### test_odmitnuti_schrankou_dropbox_rejected_2026_10_25.lambda#1

`SYMBOL-ff264452ae349689` · zdrojové řádky 120–121 · stav **NEPROVEDENO**.

```python
lambda r:
```

**Účel:** Vytvoří parametrizovanou odmítavou odpověď pro jeden požadavek.

**Vstupy a předpoklady:** Přímé parametry: r. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Nový objekt httpx.Response se zachyceným status kódem a podmíněným JSON tělem; lambda jeho hodnotu vrací přímo.

**Postup a rozhodování:** Vrátí httpx.Response(stav, json=error objekt), pokud kod platí jako True; jinak předá json=None. Zachytí stav a kod, přímý parametr r nepoužívá a request konstruktoru Response nepředává.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Odpověď je naprogramovaná náhrada; neposuzuje, zda ji skutečný přijímač vrací.

**Volající a návaznosti:** Lexikální vlastník test_odmitnuti_schrankou_dropbox_rejected_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `6e845d36ae85c790ef05bddd84ac334683d99dd044c208c593c618adb3f36c25`.

<a id="symbol-38542527d2887168"></a>
<a id="symbol-symbol-38542527d2887168"></a>

### test_nedostupna_schranka_dropbox_unreachable_2026_10_25

`SYMBOL-38542527d2887168` · zdrojové řádky 130–138 · stav **NEPROVEDENO**.

```python
async def test_nedostupna_schranka_dropbox_unreachable_2026_10_25(monkeypatch):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Specifikuje převod vybrané chyby spojení na bezpečný důvod.

**Vstupy a předpoklady:** Přímé parametry: monkeypatch. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Náhradní handler vyhodí ConnectError; _nahraj má vyhodit OdeslaniChyba 502/dropbox_unreachable a jeho message nemá obsahovat URL.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Není skutečný výpadek sítě a nepokrývá všechny transportní výjimky nebo všechny logové cesty.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `23e555b00352a6dfcee3c560a769bc631b5b9131bfed67fd2ad88ea08d63b926`.

<a id="symbol-5a302ef865ad856d"></a>
<a id="symbol-symbol-5a302ef865ad856d"></a>

### test_nedostupna_schranka_dropbox_unreachable_2026_10_25._h

`SYMBOL-5a302ef865ad856d` · zdrojové řádky 131–132 · stav **NEPROVEDENO**.

```python
def _h(r):
```

**Účel:** Simuluje selhání spojení při uploadu.

**Vstupy a předpoklady:** Přímé parametry: r. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Bez běžného návratu; zdroj vyvolává: httpx.ConnectError('spojení odmítnuto', request=r).

**Postup a rozhodování:** Bez další práce vyhodí httpx.ConnectError spojený s requestem.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Jde o záměrnou výjimku náhrady, nikoli test DNS/TLS/serveru.

**Volající a návaznosti:** Lexikální vlastník test_nedostupna_schranka_dropbox_unreachable_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `1d02ba33919065f2a24de9a7dd27c6e195f82f7b0f7e878334884a152f46f7fd`.

<a id="symbol-8ba0de76a5955f25"></a>
<a id="symbol-symbol-8ba0de76a5955f25"></a>

### test_bez_adresy_nic_neodesle_2026_10_25

`SYMBOL-8ba0de76a5955f25` · zdrojové řádky 142–151 · stav **NEPROVEDENO**.

```python
async def test_bez_adresy_nic_neodesle_2026_10_25(monkeypatch):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Specifikuje odmítnutí uploadu a delete bez nastavené adresy.

**Vstupy a předpoklady:** Přímé parametry: monkeypatch. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Nastaví prázdnou URL, zachytávací transport a očekává upload 409/dropbox_not_configured, výsledek delete failed a prázdný seznam požadavků.

**Vedlejší účinky:** Při případném vykonání: dočasná náhrada atributů konfigurace či služby. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Prokazoval by pouze nevolání tohoto náhradního transportu. Nejde o globální měření všech I/O operací aplikace.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `5b10a313f88482bfbbe57b4f3cacf84fd0b10d6e590fd4260ee2b6f043ed6cfc`.

<a id="symbol-9b465e64ad0fb364"></a>
<a id="symbol-symbol-9b465e64ad0fb364"></a>

### test_bez_adresy_nic_neodesle_2026_10_25.lambda#1

`SYMBOL-9b465e64ad0fb364` · zdrojové řádky 145–145 · stav **NEPROVEDENO**.

```python
lambda r:
```

**Účel:** Zaznamená případný nežádoucí request a vrátí syntetickou odpověď 201.

**Vstupy a předpoklady:** Přímé parametry: r. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Objekt httpx.Response se statusem 201, pokud by callback byl zavolán; nikoli návrat None z list.append.

**Postup a rozhodování:** Vyhodnotí zavolano.append(r), které vrátí None. Kvůli operátoru or pak vytvoří a vrátí httpx.Response(201). V zamýšlené větvi bez adresy se callback vůbec nemá zavolat.

**Vedlejší účinky:** Při případném zavolání připojí request r do zachyceného seznamu zavolano. Následně vytvoří pouze paměťovou HTTP odpověď; skutečné odeslání neprovádí.

**Chyby a meze:** Jde o platný návratový typ pro MockTransport. Callback neobsluhuje skutečný server ani úložiště; rodičovský test vyžaduje, aby seznam zavolano zůstal prázdný.

**Volající a návaznosti:** Lexikální vlastník test_bez_adresy_nic_neodesle_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `690e19a3173240471ed6f82ed0543cb0530d06a9a1f7247f18e4461553ac9c29`.

<a id="symbol-5b4ab328fcc02d05"></a>
<a id="symbol-symbol-5b4ab328fcc02d05"></a>

### test_smazani_ve_schrance_2026_10_25

`SYMBOL-5b4ab328fcc02d05` · zdrojové řádky 157–161 · stav **NEPROVEDENO**.

```python
async def test_smazani_ve_schrance_2026_10_25(monkeypatch, stav, vysledek):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
@pytest.mark.parametrize('stav, vysledek', [(204, 'deleted'), (404, 'not_found'), (500, 'failed'), (401, 'failed')])
```

**Účel:** Specifikuje mapování čtyř odpovědí na výsledek odstranění objektu.

**Vstupy a předpoklady:** Přímé parametry: monkeypatch, stav, vysledek. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro parametr status zavolá _smaz_ve_schrance, očekává deleted/not_found/failed a kontroluje DELETE cestu a token.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Simuluje 204/404/500/401, nikoli skutečné smazání v R2 nebo odstranění již importovaných dat.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Parametrizace deklarovaná dekorátorem, nikoli samostatné nové funkce. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `aa115ef3139ed12073d005cf42509f23aa058508eb491ea8053d437d5ebc3dbf`.

<a id="symbol-8996d457ec3f0d08"></a>
<a id="symbol-symbol-8996d457ec3f0d08"></a>

### test_smazani_ve_schrance_2026_10_25.lambda#1

`SYMBOL-8996d457ec3f0d08` · zdrojové řádky 158–158 · stav **NEPROVEDENO**.

```python
lambda r:
```

**Účel:** Vrátí parametrizovaný status pro mazání.

**Vstupy a předpoklady:** Přímé parametry: r. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Nový objekt httpx.Response s parametrizovaným statusem; callback sám žádný objekt neodstraňuje.

**Postup a rozhodování:** Vrátí nový httpx.Response(stav) ze zachyceného parametru stav. Parametr r ignoruje a konstruktoru Response jej nepředává.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Odpověď nepracuje se skutečným objektem, oprávněním ani mazacím tokenem na serveru.

**Volající a návaznosti:** Lexikální vlastník test_smazani_ve_schrance_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `15353b0db1c25ba8d37903fa5d48e9e8ac8668421d4a8677265f14df400a8c5e`.

<a id="symbol-f8b4b5d988233ddf"></a>
<a id="symbol-symbol-f8b4b5d988233ddf"></a>

### _Zakazana

`SYMBOL-f8b4b5d988233ddf` · zdrojové řádky 166–170 · stav **NEPROVEDENO**.

```python
class _Zakazana:
```

**Účel:** Představuje factory, kterou vypnutý automat nesmí zavolat.

**Vstupy a předpoklady:** Konstruktor: implicitní konstrukce bez vlastního __init__. Zachycené hodnoty a testové použití uvádí postup a jednotlivé metody.

**Výstup:** Nový testový typ; konstrukce vydá jeho instanci s chováním jednotlivých metod popsaným samostatně.

**Postup a rozhodování:** Definuje pouze __call__, který vyhodí AssertionError.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nekontroluje všechny možné DB vstupy procesu, jen použití této konkrétní předané factory.

**Volající a návaznosti:** V tomto modulu: test_automat_bez_flagu_ani_adresy_nedela_db_dotaz_2026_10_25. Jde o testové vazby, nikoli produktové API.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `42bf972de325dca03eaa2abba5c75ac671b92f156285464f0a43cfc1c9cb7b26`.

<a id="symbol-e1d581ea546fa297"></a>
<a id="symbol-symbol-e1d581ea546fa297"></a>

### _Zakazana.__call__

`SYMBOL-e1d581ea546fa297` · zdrojové řádky 169–170 · stav **NEPROVEDENO**.

```python
def __call__(self):
```

**Účel:** Označí nežádoucí vytvoření relace syntetickou chybou.

**Vstupy a předpoklady:** Přímé parametry: self. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Bez běžného návratu; zdroj vyvolává: AssertionError('⛔ DB dotaz při vypnutém darování / bez schránky').

**Postup a rozhodování:** Při každém zavolání vyhodí AssertionError s upozorněním na DB dotaz.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neprovádí dotaz a není DB interceptor; případná jiná factory nebo importní účinek zde není měřen.

**Volající a návaznosti:** Lexikální vlastník _Zakazana; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `ffef730d8f73f98a4e45f39bef5e16fb0bcc9d4478ae5849bb159613681a8bcd`.

<a id="symbol-80c6aa78f1f3424d"></a>
<a id="symbol-symbol-80c6aa78f1f3424d"></a>

### test_automat_bez_flagu_ani_adresy_nedela_db_dotaz_2026_10_25

`SYMBOL-80c6aa78f1f3424d` · zdrojové řádky 174–180 · stav **NEPROVEDENO**.

```python
async def test_automat_bez_flagu_ani_adresy_nedela_db_dotaz_2026_10_25(monkeypatch):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Specifikuje časný návrat odesílacího automatu při vypnuté funkci či chybějící URL.

**Vstupy a předpoklady:** Přímé parametry: monkeypatch. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Předá _Zakazana, nejprve vypne donation_enabled a potom zapne flag s prázdnou URL; obě volání mají vrátit 0.

**Vedlejší účinky:** Při případném vykonání: dočasná náhrada atributů konfigurace či služby. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Ověřovaná je tato factory a dvě větve. Test neslibuje nulové DB účinky sběru modulu nebo celého procesu.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `f6e6297ab7040eec0b63b68d860c13d486b453d6a969580fdc7d431581a97506`.

<a id="symbol-2085f78d4b32ec5b"></a>
<a id="symbol-symbol-2085f78d4b32ec5b"></a>

### test_tik_bez_schranky_neposila_2026_10_25

`SYMBOL-2085f78d4b32ec5b` · zdrojové řádky 184–210 · stav **NEPROVEDENO**.

```python
async def test_tik_bez_schranky_neposila_2026_10_25(monkeypatch):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Specifikuje, že tik bez adresy nevolá odeslání.

**Vstupy a předpoklady:** Přímé parametry: monkeypatch. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Nahradí due_uzivatele prázdným výsledkem a odesli_cekajici chybovou funkcí, předá falešnou _SF a očekává jeden_tik 0.

**Vedlejší účinky:** Při případném vykonání: dočasná náhrada atributů konfigurace či služby. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neověřuje plánovač, zámek, skutečný čas ani produktovou dostupnost serveru.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `056df8102e7d418c5fc055c5799845433d53e72279a84260a83885cfd26d751a`.

<a id="symbol-20e1d6296f80137c"></a>
<a id="symbol-symbol-20e1d6296f80137c"></a>

### test_tik_bez_schranky_neposila_2026_10_25._due

`SYMBOL-20e1d6296f80137c` · zdrojové řádky 190–191 · stav **NEPROVEDENO**.

```python
async def _due(db, limit):
```

**Účel:** Vrátí prázdný seznam uživatelů ke stavbě balíčku.

**Vstupy a předpoklady:** Přímé parametry: db, limit. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: [].

**Postup a rozhodování:** Asynchronně return [] bez použití předané relace a limitu.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Obchází skutečné SQL a nezkouší splatnost, pořadí či počty reálných účtů.

**Volající a návaznosti:** Lexikální vlastník test_tik_bez_schranky_neposila_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `3e5aad79ba7724d5a4e28766fd81b32a29cc1d0f0f219f716a4ba4a5dae2c17e`.

<a id="symbol-4aaabcad2b3e35a1"></a>
<a id="symbol-symbol-4aaabcad2b3e35a1"></a>

### test_tik_bez_schranky_neposila_2026_10_25._nesmi

`SYMBOL-4aaabcad2b3e35a1` · zdrojové řádky 193–194 · stav **NEPROVEDENO**.

```python
async def _nesmi(*_a, **_k):
```

**Účel:** Označí nežádoucí zavolání odesílací fáze.

**Vstupy a předpoklady:** Přímé parametry: *_a, **_k. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Bez běžného návratu; zdroj vyvolává: AssertionError('⛔ odesílání bez schránky').

**Postup a rozhodování:** Asynchronně vyhodí AssertionError místo odesli_cekajici.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neprokazuje absenci sítě mimo tuto nahraděnou funkci.

**Volající a návaznosti:** Lexikální vlastník test_tik_bez_schranky_neposila_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `9229d80932fb0af747caf60896e23301ab96f21c628a272e77b924a83f1b8ca9`.

<a id="symbol-f80466f017f33b63"></a>
<a id="symbol-symbol-f80466f017f33b63"></a>

### test_tik_bez_schranky_neposila_2026_10_25._SF

`SYMBOL-f80466f017f33b63` · zdrojové řádky 196–204 · stav **NEPROVEDENO**.

```python
class _SF:
```

**Účel:** Předá tiku inertní asynchronní kontext místo DB factory.

**Vstupy a předpoklady:** Konstruktor: implicitní konstrukce bez vlastního __init__. Zachycené hodnoty a testové použití uvádí postup a jednotlivé metody.

**Výstup:** Nový testový typ; konstrukce vydá jeho instanci s chováním jednotlivých metod popsaným samostatně.

**Postup a rozhodování:** __call__ vrací self, vstup vydá object a výstup vrací False.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nevytváří SQLAlchemy relaci a nevykonává commit/rollback; due funkce je v témže testu nahrazena.

**Volající a návaznosti:** Lexikální vlastník test_tik_bez_schranky_neposila_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `026280e56d18e7fdabb5ad882cdbc505449c57f0348bbb54ca5a79ebf7781207`.

<a id="symbol-f3572e525f4ad75b"></a>
<a id="symbol-symbol-f3572e525f4ad75b"></a>

### test_tik_bez_schranky_neposila_2026_10_25._SF.__call__

`SYMBOL-f3572e525f4ad75b` · zdrojové řádky 197–198 · stav **NEPROVEDENO**.

```python
def __call__(self):
```

**Účel:** Vrátí adaptér testového kontextu pro tik bez schránky.

**Vstupy a předpoklady:** Přímé parametry: self. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: self.

**Postup a rozhodování:** Pouhým return self umožní session_factory() v monitoru.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nevytváří nové spojení nebo nezávislou relaci.

**Volající a návaznosti:** Lexikální vlastník test_tik_bez_schranky_neposila_2026_10_25._SF; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `60ba5015b0b679e8a3306f0bf1a3502bb234b3130d707def4c71602f8f291dcf`.

<a id="symbol-41f9a46539d9f8b1"></a>
<a id="symbol-symbol-41f9a46539d9f8b1"></a>

### test_tik_bez_schranky_neposila_2026_10_25._SF.__aenter__

`SYMBOL-41f9a46539d9f8b1` · zdrojové řádky 200–201 · stav **NEPROVEDENO**.

```python
async def __aenter__(self):
```

**Účel:** Vydá inertní objekt místo relace při tiku bez schránky.

**Vstupy a předpoklady:** Přímé parametry: self. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: object().

**Postup a rozhodování:** Asynchronně return object().

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Objekt neposkytuje DB rozhraní; test je platný jen s náhradou due_uzivatele, která jej nepoužije.

**Volající a návaznosti:** Lexikální vlastník test_tik_bez_schranky_neposila_2026_10_25._SF; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `d5613f2318c9c1da59d36ee38de2269954218570adbdd8ef2e97ce1d4931a2a1`.

<a id="symbol-62baeb29ec1a0a3c"></a>
<a id="symbol-symbol-62baeb29ec1a0a3c"></a>

### test_tik_bez_schranky_neposila_2026_10_25._SF.__aexit__

`SYMBOL-62baeb29ec1a0a3c` · zdrojové řádky 203–204 · stav **NEPROVEDENO**.

```python
async def __aexit__(self, *a):
```

**Účel:** Ponechá případnou chybu testového kontextu viditelnou.

**Vstupy a předpoklady:** Přímé parametry: self, *a. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: False.

**Postup a rozhodování:** Asynchronně return False v __aexit__.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neprovádí uzavření, commit ani rollback. Tato metoda sama neověřuje úklid produkční relace.

**Volající a návaznosti:** Lexikální vlastník test_tik_bez_schranky_neposila_2026_10_25._SF; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `aeec1805c54513fbd3af3888048782af0556295c56fb03ac901a6836bf000018`.

<a id="symbol-25090737a3dd9dc0"></a>
<a id="symbol-symbol-25090737a3dd9dc0"></a>

### test_tik_se_schrankou_posila_2026_10_25

`SYMBOL-25090737a3dd9dc0` · zdrojové řádky 214–244 · stav **NEPROVEDENO**.

```python
async def test_tik_se_schrankou_posila_2026_10_25(monkeypatch):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Specifikuje předání stejné factory odesílací fázi tiku při nastavené adrese.

**Vstupy a předpoklady:** Přímé parametry: monkeypatch. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Nahradí due prázdným seznamem a sender funkcí vracející 2, zavolá tik a požaduje volano == [sf].

**Vedlejší účinky:** Při případném vykonání: dočasná náhrada atributů konfigurace či služby. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neassertuje návrat tiku jako 2; tik vrací postavené balíčky. Neprokazuje skutečné odeslání nebo denní frekvenci.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `bddcc5eb609fb691e895023df1efbffa1bc05d0fcb28c8d26c7316082dd7f3d7`.

<a id="symbol-d06114bddb34babc"></a>
<a id="symbol-symbol-d06114bddb34babc"></a>

### test_tik_se_schrankou_posila_2026_10_25._due

`SYMBOL-d06114bddb34babc` · zdrojové řádky 221–222 · stav **NEPROVEDENO**.

```python
async def _due(db, limit):
```

**Účel:** Vyřadí stavbu balíčků ze scénáře odesílacího tiku.

**Vstupy a předpoklady:** Přímé parametry: db, limit. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: [].

**Postup a rozhodování:** Asynchronně vrátí prázdný seznam due uživatelů.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nezjišťuje skutečnou DB splatnost ani chování stavitele.

**Volající a návaznosti:** Lexikální vlastník test_tik_se_schrankou_posila_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `3e5aad79ba7724d5a4e28766fd81b32a29cc1d0f0f219f716a4ba4a5dae2c17e`.

<a id="symbol-23d7de4950ccb83c"></a>
<a id="symbol-symbol-23d7de4950ccb83c"></a>

### test_tik_se_schrankou_posila_2026_10_25._posli

`SYMBOL-23d7de4950ccb83c` · zdrojové řádky 224–226 · stav **NEPROVEDENO**.

```python
async def _posli(sf, *a, **k):
```

**Účel:** Zaznamená předanou factory odesílání a vrátí syntetický počet.

**Vstupy a předpoklady:** Přímé parametry: sf, *a, **k. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: 2.

**Postup a rozhodování:** Připojí session_factory do volano a vrátí 2.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Dvojka není výsledek skutečných uploadů ani návrat jeden_tik.

**Volající a návaznosti:** Lexikální vlastník test_tik_se_schrankou_posila_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `0a62005279aeb48d77f82b4ed74c93c28c12921eb897cfc7dd5854922830f38b`.

<a id="symbol-8f5d156d4e127a5b"></a>
<a id="symbol-symbol-8f5d156d4e127a5b"></a>

### test_tik_se_schrankou_posila_2026_10_25._SF

`SYMBOL-8f5d156d4e127a5b` · zdrojové řádky 228–236 · stav **NEPROVEDENO**.

```python
class _SF:
```

**Účel:** Zpřístupní inertní context manager tiku se schránkou.

**Vstupy a předpoklady:** Konstruktor: implicitní konstrukce bez vlastního __init__. Zachycené hodnoty a testové použití uvádí postup a jednotlivé metody.

**Výstup:** Nový testový typ; konstrukce vydá jeho instanci s chováním jednotlivých metod popsaným samostatně.

**Postup a rozhodování:** __call__ vrací self, __aenter__ nový object a __aexit__ False.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nenahrazuje všechny vlastnosti produkční DB factory; náhradní due nesmí objekt použít.

**Volající a návaznosti:** Lexikální vlastník test_tik_se_schrankou_posila_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `026280e56d18e7fdabb5ad882cdbc505449c57f0348bbb54ca5a79ebf7781207`.

<a id="symbol-5664b68165834031"></a>
<a id="symbol-symbol-5664b68165834031"></a>

### test_tik_se_schrankou_posila_2026_10_25._SF.__call__

`SYMBOL-5664b68165834031` · zdrojové řádky 229–230 · stav **NEPROVEDENO**.

```python
def __call__(self):
```

**Účel:** Vrátí tentýž testový adaptér při volání factory.

**Vstupy a předpoklady:** Přímé parametry: self. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: self.

**Postup a rozhodování:** Return self bez vytvoření relace.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neexistuje samostatná transakce ani vlastní správa spojení.

**Volající a návaznosti:** Lexikální vlastník test_tik_se_schrankou_posila_2026_10_25._SF; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `60ba5015b0b679e8a3306f0bf1a3502bb234b3130d707def4c71602f8f291dcf`.

<a id="symbol-830b23ff8322dc26"></a>
<a id="symbol-symbol-830b23ff8322dc26"></a>

### test_tik_se_schrankou_posila_2026_10_25._SF.__aenter__

`SYMBOL-830b23ff8322dc26` · zdrojové řádky 232–233 · stav **NEPROVEDENO**.

```python
async def __aenter__(self):
```

**Účel:** Vydá nový inertní objekt v testu předání factory.

**Vstupy a předpoklady:** Přímé parametry: self. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: object().

**Postup a rozhodování:** Asynchronně return object().

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Není SQLAlchemy session; správnost DB práce se zde netestuje.

**Volající a návaznosti:** Lexikální vlastník test_tik_se_schrankou_posila_2026_10_25._SF; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `d5613f2318c9c1da59d36ee38de2269954218570adbdd8ef2e97ce1d4931a2a1`.

<a id="symbol-31f4c57122ec27e0"></a>
<a id="symbol-symbol-31f4c57122ec27e0"></a>

### test_tik_se_schrankou_posila_2026_10_25._SF.__aexit__

`SYMBOL-31f4c57122ec27e0` · zdrojové řádky 235–236 · stav **NEPROVEDENO**.

```python
async def __aexit__(self, *a):
```

**Účel:** Ukončí kontext tiku se schránkou bez potlačení chyby.

**Vstupy a předpoklady:** Přímé parametry: self, *a. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: False.

**Postup a rozhodování:** Asynchronně return False.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nevykonává commit, rollback ani close.

**Volající a návaznosti:** Lexikální vlastník test_tik_se_schrankou_posila_2026_10_25._SF; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `aeec1805c54513fbd3af3888048782af0556295c56fb03ac901a6836bf000018`.

<a id="symbol-39dd472c08dc3605"></a>
<a id="symbol-symbol-39dd472c08dc3605"></a>

### test_dokumenty_navrh_ve_trech_jazycich_2026_10_25

`SYMBOL-39dd472c08dc3605` · zdrojové řádky 249–258 · stav **NEPROVEDENO**.

```python
def test_dokumenty_navrh_ve_trech_jazycich_2026_10_25():
```

**Účel:** Specifikuje dostupné dokumenty k darování ve třech jazycích bez označení NÁVRH/DRAFT; název testu zůstal z doby návrhu.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Načte dokumenty pro cs/en/sk a vyžaduje stav approved (do commitu `7507213ed` draft), shodný jazyk bez reason_code, neprázdnou verzi a neprázdná id, title a body_markdown. Od RUN10 (13. 11. 2026) navíc vyžaduje, aby text prvního dokumentu neobsahoval NÁVRH (cs) ani DRAFT (en).

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nehodnotí právní schválení, věcnou přesnost překladu ani doklad, že text viděl konkrétní uživatel.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `7359e44e9109dd4a9327fb2edb75d88f6bdb1c58099173c57edccc7af65a2ace`.

<a id="symbol-c23c0d86e1a00c08"></a>
<a id="symbol-symbol-c23c0d86e1a00c08"></a>

### test_dokumenty_jazyk_chybi_cs_2026_10_25

`SYMBOL-c23c0d86e1a00c08` · zdrojové řádky 263–264 · stav **NEPROVEDENO**.

```python
def test_dokumenty_jazyk_chybi_cs_2026_10_25(lang, cekam):
```

Dekorátory ve zdroji:

```python
@pytest.mark.parametrize('lang, cekam', [(None, 'cs'), ('', 'cs'), ('de', 'cs'), ('EN', 'en'), ('sk-SK', 'sk'), ('cs_CZ', 'cs')])
```

**Účel:** Specifikuje normalizaci vybraných jazykových voleb dokumentů.

**Vstupy a předpoklady:** Přímé parametry: lang, cekam. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro parametr lang porovná vybraný jazyk s cekam, včetně fallbacku na cs.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Pokrývá pouze uvedené vstupy; samostatný katalog consent/texts může mít jiný fallback než dokumenty schránky.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Parametrizace deklarovaná dekorátorem, nikoli samostatné nové funkce. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `b71765b63afc933aee4244ca0e81f90fa18c48f282869351fa9a015719fc9c9b`.

<a id="symbol-dcc7a606fd7c5e46"></a>
<a id="symbol-symbol-dcc7a606fd7c5e46"></a>

### test_dokumenty_vadny_soubor_dk11_2026_10_25

`SYMBOL-dcc7a606fd7c5e46` · zdrojové řádky 267–279 · stav **NEPROVEDENO**.

```python
def test_dokumenty_vadny_soubor_dk11_2026_10_25(tmp_path):
```

**Účel:** Specifikuje odmítnutí vadného lokálního dokumentového JSON.

**Vstupy a předpoklady:** Přímé parametry: tmp_path. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Do tmp_path zapíše platný český draft a vadný en JSON. Pro en ověří fallback na český draft a pro chybějící sk český jazyk. Pak český soubor přepíše nepovoleným statusem hotovo a prázdnými dokumenty; očekává unavailable, prázdný seznam a R_DOCUMENTS_UNAVAILABLE.

**Vedlejší účinky:** Při případném vykonání: zápis syntetických dočasných souborů. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Při skutečném testu by zapisoval dočasné soubory. Není to úplný katalog I/O chyb a nic z těchto souborů nyní nevzniklo.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `1edd30456428153420e01eb987daacc766ae2ecf6b92d09fe682cc406015737f`.

<a id="symbol-a1479c633258331f"></a>
<a id="symbol-symbol-a1479c633258331f"></a>

### test_schemata_aditivni_2026_10_25

`SYMBOL-a1479c633258331f` · zdrojové řádky 284–299 · stav **NEPROVEDENO**.

```python
def test_schemata_aditivni_2026_10_25():
```

**Účel:** Specifikuje aditivní pole schémat schránky na modelové úrovni.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Ověří přítomnost tří polí dropbox_configured, last_sent_at a next_send_after v DonationStatus, ale default False kontroluje pouze u dropbox_configured. Dále vyžaduje dvě pole PackageOut, přijetí statusu sent, drops_failed default 0 a výchozí prázdné documents.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neověřuje publikované OpenAPI, běžící backend ani kompatibilitu všech klientů.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `169225c4fff2dd9231ca64f4acb5d07bf99a92cc8232eab27be6d633f5aaebbe`.

<a id="symbol-70c754a927bf491a"></a>
<a id="symbol-symbol-70c754a927bf491a"></a>

### test_routy_schranky_existuji_2026_10_25

`SYMBOL-70c754a927bf491a` · zdrojové řádky 302–308 · stav **NEPROVEDENO**.

```python
def test_routy_schranky_existuji_2026_10_25():
```

**Účel:** Specifikuje deklarované routy pro send, revocation/send a documents.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Z router.routes vytvoří množinu dvojic cesta/metoda a požaduje tři položky.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Přítomnost dekorátoru neprokazuje registraci v main, autorizaci ani skutečnou HTTP odpověď.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `c5e35444bac1d62129eec535d97de50e4e1fdcdfa62e433b0467325935c977b6`.

<a id="symbol-0dc0ebe273db1583"></a>
<a id="symbol-symbol-0dc0ebe273db1583"></a>

### test_kody_odeslani_unikatni_a_bez_kolize_2026_10_25

`SYMBOL-0dc0ebe273db1583` · zdrojové řádky 311–313 · stav **NEPROVEDENO**.

```python
def test_kody_odeslani_unikatni_a_bez_kolize_2026_10_25():
```

**Účel:** Specifikuje jedinečnost odesílacích reason codes a oddělení od obecných K kódů.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Porovná délku tuple se set a zkontroluje prázdný průnik se základními reason codes.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nezaručuje úplnost všech chybových kódů celého API nebo úplné mapování mobilních textů.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `2a90b0daf0020f474545aee2916855273c462e05c7929f4437be3969fe9be04c`.

<a id="symbol-786d3f92f0c8494a"></a>
<a id="symbol-symbol-786d3f92f0c8494a"></a>

### test_http_klient_jen_v_modulu_schranky_2026_10_25

`SYMBOL-786d3f92f0c8494a` · zdrojové řádky 318–324 · stav **NEPROVEDENO**.

```python
def test_http_klient_jen_v_modulu_schranky_2026_10_25():
```

**Účel:** Specifikuje úzkou textovou hranici httpx v exportních modulech.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Vyžaduje import httpx v modulu schránky a nepřítomnost substringu httpx ve všech Python zdrojích rekurzivně pod services/donation přes rglob("*.py").

**Vedlejší účinky:** Při případném vykonání: čtení zdrojových souborů. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Prohledává i komentáře, ne jiné síťové knihovny, dynamické importy nebo skutečný provoz. Název H4 není důkaz obecné absence sítě.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `31bb4477a8c7434a1fc95d87295ebafaad77eae6556f70cf9f10c77ffd255620`.

<a id="symbol-c5448ac9a4541cf9"></a>
<a id="symbol-symbol-c5448ac9a4541cf9"></a>

### test_logy_schranky_bez_klicu_tokenu_a_donor_id_2026_10_25

`SYMBOL-c5448ac9a4541cf9` · zdrojové řádky 327–338 · stav **NEPROVEDENO**.

```python
def test_logy_schranky_bez_klicu_tokenu_a_donor_id_2026_10_25():
```

**Účel:** Specifikuje omezenou statickou pojistku proti citlivým jménům v logování schránky.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Při případném běhu parsuje zdroj S přes AST, vybírá přímé logger.attr volání a zkoumá jména v keyword hodnotách a zakázané keyword názvy.

**Vedlejší účinky:** Při případném vykonání: čtení zdrojových souborů; při běhu vlastní statická analýza zdroje. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Ignoruje poziční argumenty, aliasy a jiné loggery. Neprokazuje bezpečnost všech runtime logů. Testový ast.parse se nyní nespouštěl.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `21cd011bef3c3d1b547ef0d72b9148403bde30dae73e13d88c0d4c3e12f904ff`.

<a id="symbol-254ff3ee13d9fd89"></a>
<a id="symbol-symbol-254ff3ee13d9fd89"></a>

### _perzistentni

`SYMBOL-254ff3ee13d9fd89` · zdrojové řádky 343–346 · stav **NEPROVEDENO**.

```python
def _perzistentni(obj, session: Session):
```

**Účel:** Připraví ORM objekt s původním stavem pro K-F9-2 bez SELECT.

**Vstupy a předpoklady:** Přímé parametry: obj, session: Session. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: obj.

**Postup a rozhodování:** make_transient_to_detached a session.add nastaví objekt do session, potom vrátí stejný obj.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Není to načtení skutečného řádku ani commit; chybné ORM předpoklady mohou vyvolat chybu.

**Volající a návaznosti:** V tomto modulu: test_k_f9_2_nightscout_url_do_historie_nejde_2026_10_25. Jde o testové vazby, nikoli produktové API.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `857af7d25946d0411dde073ea3b733e238e63933b1f25fc7bae7aa81c2061b8c`.

<a id="symbol-3c6b51a797cff38e"></a>
<a id="symbol-symbol-3c6b51a797cff38e"></a>

### _historie

`SYMBOL-3c6b51a797cff38e` · zdrojové řádky 349–350 · stav **NEPROVEDENO**.

```python
def _historie(session: Session) -> list:
```

**Účel:** Vybere nově čekající history objekty z paměťové relace.

**Vstupy a předpoklady:** Přímé parametry: session: Session. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: [o for o in session.new if isinstance(o, H.UserProfileHistory)].

**Postup a rozhodování:** Vrátí list objektů v session.new, které jsou H.UserProfileHistory.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nečte existující DB historii a po flush by nově uložené objekty v tomto seznamu nebyly.

**Volající a návaznosti:** V tomto modulu: test_k_f9_2_nightscout_url_do_historie_nejde_2026_10_25, test_k_f9_2_zalozeni_a_prepis_bez_stare_jen_allowlist_2026_10_25. Jde o testové vazby, nikoli produktové API.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `fdc4bed662cccc5e83c6997439caea87146040c8d5d5f078c2388ff781b064cf`.

<a id="symbol-f4e9423d6dd99430"></a>
<a id="symbol-symbol-f4e9423d6dd99430"></a>

### test_k_f9_2_nightscout_url_do_historie_nejde_2026_10_25

`SYMBOL-f4e9423d6dd99430` · zdrojové řádky 353–362 · stav **NEPROVEDENO**.

```python
def test_k_f9_2_nightscout_url_do_historie_nejde_2026_10_25():
```

**Účel:** Specifikuje, že URL/UX změny nepatří do K9 historie nastavení.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Změní nightscout_url, téma, pens a alarm_hypo; po přímém hooku vyžaduje jedinou historii alarm_hypo 3.9→3.5 a ponechání nového URL v původním objektu.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neprokazuje anonymitu libovolné hodnoty povolených polí ani bezpečnost všech app settings.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `adf9ab60c8a06a667b2f425fb1c5440b3d8b843380d984662c329f430aee1e3e`.

<a id="symbol-2ee6d2d40621cb3f"></a>
<a id="symbol-symbol-2ee6d2d40621cb3f"></a>

### test_k_f9_2_zalozeni_a_prepis_bez_stare_jen_allowlist_2026_10_25

`SYMBOL-2ee6d2d40621cb3f` · zdrojové řádky 365–373 · stav **NEPROVEDENO**.

```python
def test_k_f9_2_zalozeni_a_prepis_bez_stare_jen_allowlist_2026_10_25():
```

**Účel:** Specifikuje allowlist při založení nastavení a náhradě blobu bez starého stavu.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro nový objekt s URL/pens/glucose_unit vyžaduje jen glucose_unit a ověřuje, že jména allowlistu neobsahují URL/token/password/secret/key/name.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Heuristika názvů není důkaz, že všechny osobní údaje jsou vyloučeny. Žádný skutečný DB commit se zde nekoná.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `3fa6c2357e5e86984b92cdf8606fc505c14cfa31d7d3d746a089f42d90f4c9c1`.

<a id="symbol-aa91fe9d8e595a19"></a>
<a id="symbol-symbol-aa91fe9d8e595a19"></a>

### test_k_f9_1_chyba_zjisteni_darovani_vymaz_neblokuje_2026_10_25

`SYMBOL-aa91fe9d8e595a19` · zdrojové řádky 379–388 · stav **NEPROVEDENO**.

```python
async def test_k_f9_1_chyba_zjisteni_darovani_vymaz_neblokuje_2026_10_25():
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Specifikuje neznámý stav darování při chybě savepointu před výmazem.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Předá _Boom do _stav_darovani_pred_vymazem a očekává tři hodnoty None.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Samotný test nevolá hard_delete. Neprokazuje dokončený výmaz účtu ani chování dalších fází transakce.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `d4a02bd197535b8bb88ca4b100337238e944da3477707d7fabe1a780f25188f8`.

<a id="symbol-d207f1fd98d7a1a9"></a>
<a id="symbol-symbol-d207f1fd98d7a1a9"></a>

### test_k_f9_1_chyba_zjisteni_darovani_vymaz_neblokuje_2026_10_25._Boom

`SYMBOL-d207f1fd98d7a1a9` · zdrojové řádky 382–384 · stav **NEPROVEDENO**.

```python
class _Boom:
```

**Účel:** Představuje DB náhradu, která selže při vstupu do savepointu.

**Vstupy a předpoklady:** Konstruktor: implicitní konstrukce bez vlastního __init__. Zachycené hodnoty a testové použití uvádí postup a jednotlivé metody.

**Výstup:** Nový testový typ; konstrukce vydá jeho instanci s chováním jednotlivých metod popsaným samostatně.

**Postup a rozhodování:** Definuje begin_nested vyhazující RuntimeError.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nejde o skutečně poškozenou databázovou transakci; simuluje jediný bod selhání.

**Volající a návaznosti:** Lexikální vlastník test_k_f9_1_chyba_zjisteni_darovani_vymaz_neblokuje_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `cb1c881b0226ef5df1dae4262e13c65a97e3d1a4a832ad218c17d986a8498539`.

<a id="symbol-9fa27a92aef015d5"></a>
<a id="symbol-symbol-9fa27a92aef015d5"></a>

### test_k_f9_1_chyba_zjisteni_darovani_vymaz_neblokuje_2026_10_25._Boom.begin_nested

`SYMBOL-9fa27a92aef015d5` · zdrojové řádky 383–384 · stav **NEPROVEDENO**.

```python
def begin_nested(self):
```

**Účel:** Vyvolá chybu ještě před vytvořením vnořené transakce.

**Vstupy a předpoklady:** Přímé parametry: self. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Bez běžného návratu; zdroj vyvolává: RuntimeError('db pryč').

**Postup a rozhodování:** Bezpodmínečně raise RuntimeError při begin_nested().

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neprovádí savepoint, SQL ani rollback, a nezkouší chybu po úspěšném vstupu do context manageru.

**Volající a návaznosti:** Lexikální vlastník test_k_f9_1_chyba_zjisteni_darovani_vymaz_neblokuje_2026_10_25._Boom; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `47dc7f1d7f04fbb7d3e9a2bd5b735d6968bb710b02259a4cdea4f7652b0636d3`.

<a id="symbol-4bcfb5db179311ba"></a>
<a id="symbol-symbol-4bcfb5db179311ba"></a>

### test_k_f9_1_odpoved_vymazu_aditivni_2026_10_25

`SYMBOL-4bcfb5db179311ba` · zdrojové řádky 391–395 · stav **NEPROVEDENO**.

```python
def test_k_f9_1_odpoved_vymazu_aditivni_2026_10_25():
```

**Účel:** Specifikuje část aditivních defaultů odpovědi výmazu účtu.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Vytvoří AccountDeleteResponse a kontroluje had_donation a donation_sent_not_revoked jako None.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neassertuje donation_revoked v tomto těle a nevolá endpoint výmazu.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `566fd8669b8ffd253c3fb7573dda9a58ffa6306c165d9840ce7c4f4a709106e1`.

<a id="symbol-96e9b1a0db664708"></a>
<a id="symbol-symbol-96e9b1a0db664708"></a>

### test_migrace_0106_retez_a_aditivni_2026_10_25

`SYMBOL-96e9b1a0db664708` · zdrojové řádky 400–416 · stav **NEPROVEDENO**.

```python
def test_migrace_0106_retez_a_aditivni_2026_10_25():
```

**Účel:** Specifikuje lokální řetěz a vybrané textové vlastnosti migrace 0106.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Načte modul migrace přes exec_module, ověří revision 0106 a down_revision 0105 a textově jediného přímého dědice 0105. Hledá sent_at/send_error, zakazuje drop_key a import models; v modelu ověří nepřítomnost drop_key a nullable u sent_at. Délky sloupců zde neporovnává.

**Vedlejší účinky:** Při případném vykonání čte migrační zdroje a loaderem vykoná module-level importy a deklarace migrace. Upgrade ani downgrade nevolá; při dokumentování nic z toho neproběhlo.

**Chyby a meze:** Nevykonává upgrade/downgrade; substring názvů není kontrola aplikovaného DDL ani všech Alembic heads.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `a30812fcd2e4f234f6258ffa93a97b061d08ae20be1a4b6ef5579cb6df5a8c32`.

<a id="symbol-e00ca2d7a0661a5d"></a>
<a id="symbol-symbol-e00ca2d7a0661a5d"></a>

### _chyba

`SYMBOL-e00ca2d7a0661a5d` · zdrojové řádky 425–428 · stav **NEPROVEDENO**.

```python
def _chyba(r) -> dict:
```

**Účel:** Vydá chybovou mapu z odpovědi API pro assertions.

**Vstupy a předpoklady:** Přímé parametry: r. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: body['error'].

**Postup a rozhodování:** Zavolá r.json(), vezme klíč error, assertuje dict a vrátí jej.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neřeší chybný JSON ani chybějící error; výjimky/AssertionError propustí. Není obecný klientský normalizátor.

**Volající a návaznosti:** V tomto modulu: test_odeslani_chyby_dk11_2026_10_25, test_odvolani_do_schranky_smaze_odeslane_2026_10_25. Jde o testové vazby, nikoli produktové API.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `0ec640ae579cec7818d642b8a19684139315c2018230555e4f0b75ef2e505239`.

<a id="symbol-53c0ca40d30afc53"></a>
<a id="symbol-symbol-53c0ca40d30afc53"></a>

### _SF

`SYMBOL-53c0ca40d30afc53` · zdrojové řádky 431–442 · stav **NEPROVEDENO**.

```python
class _SF:
```

**Účel:** Adaptuje jednu fixture DB relaci na callable async context manager.

**Vstupy a předpoklady:** Konstruktor: def __init__(self, db):. Zachycené hodnoty a testové použití uvádí postup a jednotlivé metody.

**Výstup:** Nový testový typ; konstrukce vydá jeho instanci s chováním jednotlivých metod popsaným samostatně.

**Postup a rozhodování:** Uloží db, __call__ vrací self, __aenter__ stejnou db a __aexit__ False.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nevytváří samostatnou transakci, commit, rollback ani vlastní úklid relace.

**Volající a návaznosti:** V tomto modulu: test_automat_odesle_po_souhlasu_2026_10_25, test_automat_bez_souhlasu_neodesle_2026_10_25, test_household_id_vznikne_jednou_2026_10_25, test_skutecny_balicek_odeslan_a_jde_rozsifrovat_2026_10_25. Jde o testové vazby, nikoli produktové API.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `72a4230a0c2b3c82e7cf78b32ff2a932aaac225ebe67990962e54ee1034bae25`.

<a id="symbol-f3dce7e0169031ea"></a>
<a id="symbol-symbol-f3dce7e0169031ea"></a>

### _SF.__init__

`SYMBOL-f3dce7e0169031ea` · zdrojové řádky 432–433 · stav **NEPROVEDENO**.

```python
def __init__(self, db):
```

**Účel:** Uloží předanou DB relaci do testového adaptéru.

**Vstupy a předpoklady:** Přímé parametry: self, db. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Implicitní None, vlastní výstup tvoří změna testového stavu popsaná v postupu.

**Postup a rozhodování:** Při konstrukci přiřadí self.db = db.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neověřuje platnost či oddělení relace a neotevírá nové spojení.

**Volající a návaznosti:** Lexikální vlastník _SF; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `c4e78ab9a249e11852937dc594f7f135269e4fef25913746b6877a85e6f38a8f`.

<a id="symbol-f61eea9302f1d525"></a>
<a id="symbol-symbol-f61eea9302f1d525"></a>

### _SF.__call__

`SYMBOL-f61eea9302f1d525` · zdrojové řádky 435–436 · stav **NEPROVEDENO**.

```python
def __call__(self):
```

**Účel:** Vrátí existující testový session adaptér.

**Vstupy a předpoklady:** Přímé parametry: self. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: self.

**Postup a rozhodování:** Pouhým return self podporuje zápis session_factory().

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Každé volání sdílí stejnou relaci, nejde o chování nezávislé produkční factory.

**Volající a návaznosti:** Lexikální vlastník _SF; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `5fb507d2b0a05dae3565473e3da1cbc7b2ef337f0176044985fd0da921a03998`.

<a id="symbol-060db65a7a088e76"></a>
<a id="symbol-symbol-060db65a7a088e76"></a>

### _SF.__aenter__

`SYMBOL-060db65a7a088e76` · zdrojové řádky 438–439 · stav **NEPROVEDENO**.

```python
async def __aenter__(self):
```

**Účel:** Předá uloženou fixture DB relaci do async with.

**Vstupy a předpoklady:** Přímé parametry: self. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: self.db.

**Postup a rozhodování:** Asynchronně vrátí self.db.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Relaci nekonstruuje ani nezačíná samostatnou transakci.

**Volající a návaznosti:** Lexikální vlastník _SF; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `ba62d29679608ade2b4f2cd67821de805833d3729d90cfd73612b0aa5dbbf5c5`.

<a id="symbol-0027649a1b72f9fa"></a>
<a id="symbol-symbol-0027649a1b72f9fa"></a>

### _SF.__aexit__

`SYMBOL-0027649a1b72f9fa` · zdrojové řádky 441–442 · stav **NEPROVEDENO**.

```python
async def __aexit__(self, *a):
```

**Účel:** Ponechá výjimku asynchronního kontextu nepotlačenou.

**Vstupy a předpoklady:** Přímé parametry: self, *a. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: False.

**Postup a rozhodování:** Asynchronně vrátí False z __aexit__.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nemá vlastní commit, rollback nebo close; jejich provedení nelze z adaptéru odvozovat.

**Volající a návaznosti:** Lexikální vlastník _SF; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `99f86e957158416857bd188d1a4358f60018d4d05b0393b77ec6b99ed4a2f28b`.

<a id="symbol-85f72cb6705fdd3e"></a>
<a id="symbol-symbol-85f72cb6705fdd3e"></a>

### _FalesnaSchranka

`SYMBOL-85f72cb6705fdd3e` · zdrojové řádky 445–470 · stav **NEPROVEDENO**.

```python
class _FalesnaSchranka:
```

**Účel:** Představuje přijímací schránku uloženou pouze v paměti testu.

**Vstupy a předpoklady:** Konstruktor: def __init__(self):. Zachycené hodnoty a testové použití uvádí postup a jednotlivé metody.

**Výstup:** Nový testový typ; konstrukce vydá jeho instanci s chováním jednotlivých metod popsaným samostatně.

**Postup a rozhodování:** Uchovává dict objektů a list požadavků; handler podporuje dva PUT prefixy a ověřované DELETE.

**Vedlejší účinky:** Při případném vykonání: mutace paměti falešné schránky. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nemá skutečnou age validaci, příjmové kvóty, autentizaci správce, R2, GET ani výzkumný importer.

**Volající a návaznosti:** V tomto modulu: _zapni. Jde o testové vazby, nikoli produktové API.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `d511fd77db5934157a3cc45f6ebaa2fa6d06b4f65ac94b658a9d20c7304b7f7a`.

<a id="symbol-215263cd4b668c42"></a>
<a id="symbol-symbol-215263cd4b668c42"></a>

### _FalesnaSchranka.__init__

`SYMBOL-215263cd4b668c42` · zdrojové řádky 448–450 · stav **NEPROVEDENO**.

```python
def __init__(self):
```

**Účel:** Připraví prázdnou paměť falešné schránky.

**Vstupy a předpoklady:** Přímé parametry: self. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Implicitní None, vlastní výstup tvoří změna testového stavu popsaná v postupu.

**Postup a rozhodování:** Nastaví objekty na prázdný dict a pozadavky na prázdný list.

**Vedlejší účinky:** Při případném vykonání: mutace paměti falešné schránky. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Není to skutečné vytvoření bucketu nebo vyčištění externích objektů.

**Volající a návaznosti:** Lexikální vlastník _FalesnaSchranka; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `0a5dd19cdb3ffc3b33a98491260397c7fda3f59ccd0ddfcfd87f1c6550dec1e9`.

<a id="symbol-45625eebe9391f4b"></a>
<a id="symbol-symbol-45625eebe9391f4b"></a>

### _FalesnaSchranka.__call__

`SYMBOL-45625eebe9391f4b` · zdrojové řádky 452–470 · stav **NEPROVEDENO**.

```python
def __call__(self, r: httpx.Request) -> httpx.Response:
```

**Účel:** Obslouží jeden request paměťové falešné schránky.

**Vstupy a předpoklady:** Přímé parametry: self, r: httpx.Request. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: httpx.Response(409, json={'error': {'code': 'exists', 'message': 'x'}}); httpx.Response(201, json={'key': klic}); httpx.Response(404, json={'error': {'code': 'not_found', 'message': 'x'}}); httpx.Response(204); httpx.Response(404).

**Postup a rozhodování:** Zaznamená request; PUT d/r vytvoří bytes+mazací hash nebo exists 409, DELETE porovná hash tokenu a vrátí 204 či 404; ostatní 404.

**Vedlejší účinky:** Při případném vykonání: mutace paměti falešné schránky. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nevaliduje skutečný age obsah, všechny hlavičky, limity ani provozní oprávnění. Duplicita je jen podle klíče paměťového dict.

**Volající a návaznosti:** Lexikální vlastník _FalesnaSchranka; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `0c2023849d959a8cce7380a5b582a49e7dd54b3ea29ce38f9726801537ee31d9`.

<a id="symbol-2b3daeb01a72d9bb"></a>
<a id="symbol-symbol-2b3daeb01a72d9bb"></a>

### _zapni

`SYMBOL-2b3daeb01a72d9bb` · zdrojové řádky 473–493 · stav **NEPROVEDENO**.

```python
def _zapni(monkeypatch, tmp_path, *, schranka=True):
```

**Účel:** Přepne testové nastavení darování, připojí falešnou schránku a nastaví vymyšleného příjemce jen v paměti testu.

**Vstupy a předpoklady:** Přímé parametry: monkeypatch, tmp_path, *, schranka=True. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: (None, fs).

**Postup a rozhodování:** Zapne donation_enabled, nastaví cestu tmp outboxu a min_free_disk_bytes na 0. Vytvoří _FalesnaSchranka, vždy ji připojí jako MockTransport a podle schranka zvolí URL nebo prázdný řetězec. Od RUN9 (bez platného veřejného klíče příjemce se datový balíček do schránky neodešle) navíc vytvoří příjemce: je-li k dispozici pyrage, vygeneruje dočasnou X25519 identitu a vezme její veřejný klíč; jinak použije jen tvarově platný řetězec age1 + 58× q a K.sifrovani_dostupne nahradí funkcí vracející True. Výsledek zapíše do settings.donation_recipients jako `test=<klíč>`. Vrátí dvojici (None, fs).

**Vedlejší účinky:** Při případném vykonání pomocí monkeypatch dočasně přepíše atributy konfigurace včetně donation_recipients, _transport a ve větvi bez pyrage i K.sifrovani_dostupne. S pyrage vygeneruje v paměti dočasnou identitu. Nešifruje, nezapisuje outbox ani nevolá síť.

**Chyby a meze:** Vymyšlený příjemce není provozní příjemcovský klíč. Ve větvi bez pyrage je klíč jen tvar a náhrada sifrovani_dostupne obchází kontrolu dostupnosti šifrování; testy, které balíček vkládají přes _priprav_balicek, šifrování nevolají. Změny mají být vráceny monkeypatch fixture; zde se neprovedly.

**Volající a návaznosti:** V tomto modulu: test_rucni_odeslani_a_opakovani_2026_10_25, test_odeslani_chyby_dk11_2026_10_25, test_automat_odesle_po_souhlasu_2026_10_25, test_automat_bez_souhlasu_neodesle_2026_10_25, test_odvolani_do_schranky_smaze_odeslane_2026_10_25, test_k_f9_1_vymaz_uctu_hlasi_darovani_2026_10_25, test_nastaveni_kontakt_opt_in_a_vypnuti_smaze_2026_10_25, test_skutecny_balicek_odeslan_a_jde_rozsifrovat_2026_10_25. Jde o testové vazby, nikoli produktové API.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `62a34a8218a764d41221d4d837268a73f263b561ccfeccb04a08eba05a4eb6d5`.

<a id="symbol-8f2a3e4f436b6fcb"></a>
<a id="symbol-symbol-8f2a3e4f436b6fcb"></a>

### _priprav_balicek

`SYMBOL-8f2a3e4f436b6fcb` · zdrojové řádky 499–518 · stav **NEPROVEDENO**.

```python
async def _priprav_balicek(client, auth_headers, db, uid):
```

**Účel:** Připraví ready balíček přímým vložením a falešnými bajty.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers, db, uid. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: (await client.get('/api/v1/donation/packages', headers=auth_headers)).json()[0].

**Postup a rozhodování:** Udělí testový grant verze 5, vloží DonationSettings s intervalem 1, identitu a ready DonationPackage, commitne, zapíše falešné AGE/preview a získá první package přes client GET.

**Vedlejší účinky:** Při případném vykonání: práce s předanou testovou DB relací, případné zápisy/commity podle těla; požadavky do testového klienta aplikace; zápis syntetického outboxu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Obchází skutečný builder, šifrování i enable endpoint. Grant5 je závislý na testovém katalogu/DB; aktuální aktivní verze 6 jej může odmítnout.

**Volající a návaznosti:** V tomto modulu: test_rucni_odeslani_a_opakovani_2026_10_25, test_odeslani_chyby_dk11_2026_10_25, test_automat_odesle_po_souhlasu_2026_10_25, test_automat_bez_souhlasu_neodesle_2026_10_25, test_odvolani_do_schranky_smaze_odeslane_2026_10_25, test_k_f9_1_vymaz_uctu_hlasi_darovani_2026_10_25. Jde o testové vazby, nikoli produktové API.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `59254920c2f07c85158a39106401ab855edf85d8b7ec2e4966ae486d54fc1eb3`.

<a id="symbol-b9463fa08263300a"></a>
<a id="symbol-symbol-b9463fa08263300a"></a>

### test_status_bez_schranky_dropbox_configured_false_2026_10_25

`SYMBOL-b9463fa08263300a` · zdrojové řádky 523–528 · stav **NEPROVEDENO**.

```python
async def test_status_bez_schranky_dropbox_configured_false_2026_10_25(client, auth_headers):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje stav schránky bez nastavené adresy přes testové API.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Na očekávaném výchozím nastavení zavolá autorizovaný GET status a vyžaduje 200, dropbox_configuredFalse a související hodnoty.

**Vedlejší účinky:** Při případném vykonání: požadavky do testového klienta aplikace. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Závisí na testovém prostředí, nikoli izolovaném novém Settings. Není důkaz dnešní konfigurace nasazení.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `bf1654904250a33d1e861fecff1f60cce9866588804c138677bb74e2fdba7404`.

<a id="symbol-ded426628d06fbcd"></a>
<a id="symbol-symbol-ded426628d06fbcd"></a>

### test_dokumenty_i_pri_vypnutem_darovani_2026_10_25

`SYMBOL-ded426628d06fbcd` · zdrojové řádky 533–538 · stav **NEPROVEDENO**.

```python
async def test_dokumenty_i_pri_vypnutem_darovani_2026_10_25(client, auth_headers):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje dokumenty k darování i při vypnutém darování.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Očekává vypnutý flag; autorizovaný GET documents se sk vrátí dostupné dokumenty se stavem approved (do commitu `7507213ed` draft) a neautorizovaný požadavek 401.

**Vedlejší účinky:** Při případném vykonání: požadavky do testového klienta aplikace. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Není to právní revize, kontrola všech jazyků nebo skutečná registrace nasazené verze.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `e2672b7e326fd0606e3370e186b50d4966c8b7d2a0c4e0676981926f39ef2040`.

<a id="symbol-451cd9d5d2a9eeac"></a>
<a id="symbol-symbol-451cd9d5d2a9eeac"></a>

### test_rucni_odeslani_a_opakovani_2026_10_25

`SYMBOL-451cd9d5d2a9eeac` · zdrojové řádky 543–566 · stav **NEPROVEDENO**.

```python
async def test_rucni_odeslani_a_opakovani_2026_10_25(
        client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje ruční odeslání připraveného balíčku a jeho opakování.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers, db, test_user, monkeypatch, tmp_path. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Po přípravě fake AGE zavolá send, vyžaduje sent/time, jeden objekt schránky s klíčem/hashem a smazání lokálního AGE/preview; opakování already_sent, status a neznámý package 404.

**Vedlejší účinky:** Při případném vykonání nepřímo přes _priprav_balicek udělí testový grant, vloží a commitne DB položky a zapíše syntetický AGE i preview do tmp outboxu. Testové API a MockTransport pak mění stav balíčku, paměť schránky a uklízejí místní soubory. Zde nic nebylo provedeno.

**Chyby a meze:** Neprokazuje platnost ciphertext, skutečné HTTP/R2 doručení, pozdější vyzvednutí ani import u výzkumníka.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `ca46da176eb46168d8918fe37a1f28c03044ef88e6c9fc79fb309bc14bbb3069`.

<a id="symbol-a9295f1a97cb3541"></a>
<a id="symbol-symbol-a9295f1a97cb3541"></a>

### test_odeslani_chyby_dk11_2026_10_25

`SYMBOL-a9295f1a97cb3541` · zdrojové řádky 571–597 · stav **NEPROVEDENO**.

```python
async def test_odeslani_chyby_dk11_2026_10_25(
        client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje několik bezpečně vracených chyb odeslání.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers, db, test_user, monkeypatch, tmp_path. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Na připraveném balíčku střídá prázdnou URL, vypnutý flag, limit 10 a ConnectTimeout; kontroluje 409/409/413/502 a ponechání ready se send_error.

**Vedlejší účinky:** Při případném vykonání: dočasná náhrada atributů konfigurace či služby; požadavky do testového klienta aplikace. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Jde o čtyři syntetické větve. Neprokazuje úplné zotavení transakcí nebo všechny chyby reálného transportu.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `a126407dd6beb5705d795858214da8dde57da1cb35b455fe2d9d34b194b82988`.

<a id="symbol-b4629ff2324c078f"></a>
<a id="symbol-symbol-b4629ff2324c078f"></a>

### test_odeslani_chyby_dk11_2026_10_25._down

`SYMBOL-b4629ff2324c078f` · zdrojové řádky 590–591 · stav **NEPROVEDENO**.

```python
def _down(req):
```

**Účel:** Simuluje timeout spojení pro API chybu odeslání.

**Vstupy a předpoklady:** Přímé parametry: req. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Bez běžného návratu; zdroj vyvolává: httpx.ConnectTimeout('t', request=req).

**Postup a rozhodování:** Vyhodí httpx.ConnectTimeout spojený s předaným requestem.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nevytváří zpoždění ani skutečný timeout socketu; jde o injektovanou výjimku.

**Volající a návaznosti:** Lexikální vlastník test_odeslani_chyby_dk11_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `517145cbbaf2538040524f269ba9ea59cadb927330ed7b710f878ea5aa51d5ef`.

<a id="symbol-bececabce1bfbeea"></a>
<a id="symbol-symbol-bececabce1bfbeea"></a>

### test_automat_odesle_po_souhlasu_2026_10_25

`SYMBOL-bececabce1bfbeea` · zdrojové řádky 602–609 · stav **NEPROVEDENO**.

```python
async def test_automat_odesle_po_souhlasu_2026_10_25(
        client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje automatické odeslání jednoho připraveného balíčku.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers, db, test_user, monkeypatch, tmp_path. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Přes _SF nad fixture DB očekává odesli_cekajici1, následně 0 a jeden objekt paměťové schránky.

**Vedlejší účinky:** Při případném vykonání připraví DB řádky a syntetické outbox soubory přes _priprav_balicek, přepíše testovou konfiguraci a transport a přes _SF předá stejnou fixture relaci odesílací službě. Ta může commitovat stav a uklidit soubory; falešná schránka mění pouze paměť. Zde nic neběželo.

**Chyby a meze:** Neprokazuje denní časování ani vytvoření balíčku reálným builderem; používá fake AGE.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `23583e3e28033a3d2f2de875d5727a1aef71bf128a73367e3790cddc1fa5101d`.

<a id="symbol-61030d16d4b593b0"></a>
<a id="symbol-symbol-61030d16d4b593b0"></a>

### test_automat_bez_souhlasu_neodesle_2026_10_25

`SYMBOL-61030d16d4b593b0` · zdrojové řádky 614–624 · stav **NEPROVEDENO**.

```python
async def test_automat_bez_souhlasu_neodesle_2026_10_25(
        client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje neodeslání po odvolání základního souhlasu.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers, db, test_user, monkeypatch, tmp_path. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Připraví balíček, odvolá data_donation a očekává automat 0 a prázdnou paměťovou schránku.

**Vedlejší účinky:** Při případném vykonání: práce s předanou testovou DB relací, případné zápisy/commity podle těla. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nezkouší revokaci už importovaných dat, všechny re-consent stavy ani celý tok odvolání identity.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `21317a0402681fb7bb668f5fb43f68f7bfe9e46c717e182d428ae5f769013303`.

<a id="symbol-fcd0c6e508bc0607"></a>
<a id="symbol-symbol-fcd0c6e508bc0607"></a>

### test_odvolani_do_schranky_smaze_odeslane_2026_10_25

`SYMBOL-fcd0c6e508bc0607` · zdrojové řádky 629–670 · stav **NEPROVEDENO**.

```python
async def test_odvolani_do_schranky_smaze_odeslane_2026_10_25(
        client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje odeslání revokace a pokus o odstranění dříve odeslaného objektu.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers, db, test_user, monkeypatch, tmp_path. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Před odvoláním čeká 409 not_revoked a odešle připravený datový balíček (200). Potom odebere vymyšleného příjemce z _zapni: vyprázdní donation_recipients a donation_recipients_file nasměruje na tmp soubor s prázdným registrem (format_version 1, prázdné recipients i revoked). Odvolá identitu (200) a vypne flag. revocation/send bez příjemců má vrátit 200, revocation null s důvodem a smazat odeslaný objekt (drops_deleted 1, prázdná schránka). Pak ručně vloží ready odvolací balíček s falešnými bajty AGE a odešle jej do r/; opakování vrátí already_sent.

**Vedlejší účinky:** Při případném vykonání: dočasná náhrada atributů konfigurace či služby; zápis prázdného registru příjemců do tmp_path; práce s předanou testovou DB relací, případné zápisy/commity podle těla; požadavky do testového klienta aplikace; zápis syntetického outboxu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Revokační balíček zde připravuje přímo test a prázdný registr příjemců je jen testová náhrada v tmp_path. Neprokazuje skutečné dešifrování odvolání ani výmaz již importovaných dat u příjemce.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `ab19084a9bd7496f5ef1f355fb132720d7f86a6aff3d3ac38026012e3ba44bfd`.

<a id="symbol-07731c33005d6e0a"></a>
<a id="symbol-symbol-07731c33005d6e0a"></a>

### test_k_f9_1_vymaz_uctu_hlasi_darovani_2026_10_25

`SYMBOL-07731c33005d6e0a` · zdrojové řádky 675–690 · stav **NEPROVEDENO**.

```python
async def test_k_f9_1_vymaz_uctu_hlasi_darovani_2026_10_25(
        client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje shrnutí darování při přímém hard_delete testového účtu.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers, db, test_user, monkeypatch, tmp_path. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Po fake odeslání zavolá DataSubjectService.hard_delete a kontroluje had_donationTrue, revokedFalse, sent_not_revoked1 a počet odstraněných donation_identity1.

**Vedlejší účinky:** Při případném vykonání: práce s předanou testovou DB relací, případné zápisy/commity podle těla; požadavky do testového klienta aplikace. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nevolá HTTP step-up endpoint a neověřuje skutečný vzdálený výmaz nebo pozdější výzkumné zpracování.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `20bd0179c548ae750953b955fd795f8c33fbb61f822c3a3285763bf5c3102257`.

<a id="symbol-07f476e9dadc7b6b"></a>
<a id="symbol-symbol-07f476e9dadc7b6b"></a>

### _maly_model

`SYMBOL-07f476e9dadc7b6b` · zdrojové řádky 695–706 · stav **NEPROVEDENO**.

```python
def _maly_model():
```

**Účel:** Sestaví malý syntetický model se třemi glykémiemi.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: m.

**Postup a rozhodování:** Vytvoří ExportniModel s kategoriemi a zónou a vloží tři CGM řádky přes mapper.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nečte skutečný účet nebo DB a nezajišťuje pokrytí všech exportních proudů.

**Volající a návaznosti:** V tomto modulu: _soubory, test_subjekt_a_telo_v_balicku_odpovidaji_schematu_2026_10_25. Jde o testové vazby, nikoli produktové API.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `a9a97aef8b60c6a1ad5f97da433229e0412cc5731c273328342a8e85ae9b7418`.

<a id="symbol-e6509c8835f6b9fa"></a>
<a id="symbol-symbol-e6509c8835f6b9fa"></a>

### _soubory

`SYMBOL-e6509c8835f6b9fa` · zdrojové řádky 709–719 · stav **NEPROVEDENO**.

```python
def _soubory(**kw):
```

**Účel:** Sestaví testové soubory s přímými volitelnými kwargs.

**Vstupy a předpoklady:** Přímé parametry: **kw. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: ({n: json.loads(b) for n, b in soubory.items() if n.endswith('.json')}, soubory).

**Postup a rozhodování:** Z _maly_model, syntetického Tajemstvi a veřejného řetězce připraví sestav_soubory; vrátí dekódované JSON a původní soubory.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nešifruje. Syntetický age1 řetězec není důkaz platného klíče; přímé kwargs obcházejí aplikační gates.

**Volající a návaznosti:** V tomto modulu: test_bez_opt_in_v_balicku_zadny_email_ani_rodina_2026_10_25, test_opt_in_kontakt_a_rodina_v_balicku_2026_10_25. Jde o testové vazby, nikoli produktové API.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `a1504fda7f570fa51815a2160e7c43f8837a5667b5ac6bcc723b8600950263cc`.

<a id="symbol-e39dec594db7de53"></a>
<a id="symbol-symbol-e39dec594db7de53"></a>

### test_bez_opt_in_v_balicku_zadny_email_ani_rodina_2026_10_25

`SYMBOL-e39dec594db7de53` · zdrojové řádky 722–726 · stav **NEPROVEDENO**.

```python
def test_bez_opt_in_v_balicku_zadny_email_ani_rodina_2026_10_25():
```

**Účel:** Specifikuje absenci kontaktu a domácnosti bez přímého opt-in argumentu.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Na _soubory bez kwargs kontroluje meta.contact a household_id manifestu a nepřítomnost contact v meta bajtech.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neprohledává všechny soubory na každý osobní údaj a neověřuje uživatelský souhlas v DB.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `fc0142292a230fead2fea5f1248cb0b222559b481bbee8c1e19805b04e4b301f`.

<a id="symbol-4d15d82d5c3d73ab"></a>
<a id="symbol-symbol-4d15d82d5c3d73ab"></a>

### test_opt_in_kontakt_a_rodina_v_balicku_2026_10_25

`SYMBOL-4d15d82d5c3d73ab` · zdrojové řádky 729–739 · stav **NEPROVEDENO**.

```python
def test_opt_in_kontakt_a_rodina_v_balicku_2026_10_25():
```

**Účel:** Specifikuje tvar kontaktu a domácnosti při přímém předání builderu.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Předá syntetický email a household ID do _soubory, očekává hodnoty v meta/manifest a validuje příslušná schémata s nimi i bez nich.

**Vedlejší účinky:** Při případném vykonání: čtení zdrojových souborů. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neprokazuje, že byl udělen skutečný opt-in; callback se volá přímo s daty. Schémata nemusí ověřovat veškeré formáty.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `50890eba066e5fd7ccdea3a107f4dd1b1248a4baf079ac01220428cdd9ad0579`.

<a id="symbol-c7696e130d20603f"></a>
<a id="symbol-symbol-c7696e130d20603f"></a>

### test_nastaveni_email_validace_a_none_beze_zmeny_2026_10_25

`SYMBOL-c7696e130d20603f` · zdrojové řádky 742–755 · stav **NEPROVEDENO**.

```python
def test_nastaveni_email_validace_a_none_beze_zmeny_2026_10_25():
```

**Účel:** Specifikuje normalizaci a odmítání vybraných emailů v SettingsIn.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Kontroluje default None na vstupu a False na výstupu, trim, prázdný text a čtyři nepřijaté hodnoty s očekávanou výjimkou.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Tvrzení None beze změny zde není vykonaný DB update. Modelová validace neověřuje doručitelnost emailu ani vlastnictví adresy.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `b17bd1501f70aaace2b51b990d5df3345c03469570484874f92c727d53eac1bd`.

<a id="symbol-54cc12301efaf694"></a>
<a id="symbol-symbol-54cc12301efaf694"></a>

### test_household_id_cisty_random_a_jednou_2026_10_25

`SYMBOL-54cc12301efaf694` · zdrojové řádky 758–769 · stav **NEPROVEDENO**.

```python
def test_household_id_cisty_random_a_jednou_2026_10_25():
```

**Účel:** Specifikuje textovou nezávislost generátoru household ID a délky sloupců.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Ve vyříznuté funkci hledá secrets.token_hex(16), zakáže vybraná jména a kontroluje String32/String254 plus pole modelu.

**Vedlejší účinky:** Při případném vykonání: čtení zdrojových souborů. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Podřetězce neprokazují kvalitu náhody, souběžnou jedinečnost nebo nemožnost zpětného spojení domácnosti.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `17dd4320f13b1a52bf6c6d53be1296acf6571830b8e55be3873156a91a9729d8`.

<a id="symbol-d842f176136e0c60"></a>
<a id="symbol-symbol-d842f176136e0c60"></a>

### test_nastaveni_kontakt_opt_in_a_vypnuti_smaze_2026_10_25

`SYMBOL-d842f176136e0c60` · zdrojové řádky 774–799 · stav **NEPROVEDENO**.

```python
async def test_nastaveni_kontakt_opt_in_a_vypnuti_smaze_2026_10_25(client, auth_headers, db,
                                                                   test_user):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje kontakt opt-in, zachování při vynechání a vymazání při false.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers, db, test_user. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** PUT kontakt/domácnost true s emailem, další PUT bez voleb je zachová; GET stav je ukáže, PUT contact false smaže email/DB hodnotu a chybný email vrátí 422.

**Vedlejší účinky:** Při případném vykonání: práce s předanou testovou DB relací, případné zápisy/commity podle těla; požadavky do testového klienta aplikace. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Test samostatně nepřepne household false a nedokládá, že nový wizard vždy odesílá obě false. To je odlišný mobilní tok.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `213b2063e8b39d227b6a4b4eead87c3614762d50353e3df8c0c62deba61e0cf5`.

<a id="symbol-015dac75de3fbea4"></a>
<a id="symbol-symbol-015dac75de3fbea4"></a>

### test_household_id_vznikne_jednou_2026_10_25

`SYMBOL-015dac75de3fbea4` · zdrojové řádky 804–809 · stav **NEPROVEDENO**.

```python
async def test_household_id_vznikne_jednou_2026_10_25(db):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje stabilitu household ID při dvou postupných voláních.

**Vstupy a předpoklady:** Přímé parametry: db. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pomocník household_id se stejnou _SF nad DB dvakrát vrátí stejný 32hex řetězec.

**Vedlejší účinky:** Při případném vykonání předá tutéž fixture DB relaci dvěma voláním household_id. Pokud řádek donation_server s id=1 chybí, služba vygeneruje syntetický identifikátor, vloží jej a commitne; další čtení jej používá. Test není čistě paměťový a zde nebyl proveden.

**Chyby a meze:** Není to test souběžných požadavků, race condition nebo skutečných vztahů členů domácnosti.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `9961a57ce46d2e2bdc88a09812c70fe46f613e42772aa2eb1e9f28b5ada3651d`.

<a id="symbol-d2b6a5a664bc6a07"></a>
<a id="symbol-symbol-d2b6a5a664bc6a07"></a>

### test_skutecny_balicek_odeslan_a_jde_rozsifrovat_2026_10_25

`SYMBOL-d2b6a5a664bc6a07` · zdrojové řádky 814–854 · stav **NEPROVEDENO**.

```python
async def test_skutecny_balicek_odeslan_a_jde_rozsifrovat_2026_10_25(
        client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje stavbu a dešifrování syntetického balíčku přes skutečný builder a náhradní schránku.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers, db, test_user, monkeypatch, tmp_path. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Při případném běhu vytvoří dočasnou pyrage identitu, tři CGM a souhlas 5, zapne pomocí ENABLE, postaví balíček, automaticky odešle a dešifruje uložené paměťové bytes; ověří kontakt, household a status.

**Vedlejší účinky:** Při případném vykonání: dočasná náhrada atributů konfigurace či služby; práce s předanou testovou DB relací, případné zápisy/commity podle těla; požadavky do testového klienta aplikace; při běhu kryptografické operace s testovými klíči. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Kryptografie by proběhla pouze při spuštění. MockTransport stále neprokazuje skutečný Worker/R2. Grant5 může s aktivní verzí 6 selhat; nový běh nebyl proveden.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `4c9668c7a1d637f03a7f57c458d9ff45b0b2b111f2e9fea642bf509b2df7be70`.

<a id="symbol-10203a03e62cb7be"></a>
<a id="symbol-symbol-10203a03e62cb7be"></a>

### test_pasmo_veku_po_5_letech_2026_10_25

`SYMBOL-10203a03e62cb7be` · zdrojové řádky 874–875 · stav **NEPROVEDENO**.

```python
def test_pasmo_veku_po_5_letech_2026_10_25(narozeni, k, cekam):
```

Dekorátory ve zdroji:

```python
@pytest.mark.parametrize('narozeni, k, cekam', [(date(1990, 6, 15), date(2026, 6, 14), '35-39'), (date(1990, 6, 15), date(2026, 6, 15), '35-39'), (date(1986, 1, 1), date(2026, 1, 1), '40-44'), (date(2005, 1, 1), date(2026, 1, 1), '18-24'), (date(2001, 1, 2), date(2026, 1, 1), '18-24'), (date(2001, 1, 1), date(2026, 1, 1), '25-29'), (date(1950, 1, 1), date(2026, 1, 1), '70+'), (date(2010, 1, 1), date(2026, 1, 1), '<18')])
```

**Účel:** Specifikuje vybrané hranice pětiletého pásma věku.

**Vstupy a předpoklady:** Přímé parametry: narozeni, k, cekam. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro parametry narozeni, k a cekam zavolá pasmo_veku a porovná výsledek včetně hraničních narozenin a 70+.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Osm modelových případů není úplný důkaz věkové způsobilosti nebo klinické použitelnosti.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Parametrizace deklarovaná dekorátorem, nikoli samostatné nové funkce. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `326dd273bdb2f046835085c38d4ffbe534a31796a13a9d5862849b02c335f2d8`.

<a id="symbol-59add0492e3f341f"></a>
<a id="symbol-symbol-59add0492e3f341f"></a>

### test_pasmo_veku_a_delky_chybi_dk11_2026_10_25

`SYMBOL-59add0492e3f341f` · zdrojové řádky 878–882 · stav **NEPROVEDENO**.

```python
def test_pasmo_veku_a_delky_chybi_dk11_2026_10_25():
```

**Účel:** Specifikuje důvody chybějícího či budoucího data pro pásma.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pro None očekává chybějící pásmo a důvod; u budoucího narození/diagnózy ověřuje příslušné reason codes.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** U budoucích dat neassertuje všechny návratové složky. Neověřuje všechny kalendářní zvláštnosti.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `dd24afa26f488851a98478e72c383f523def149a2b56d6aeb39226406f104b18`.

<a id="symbol-da5c39cde3ce82ed"></a>
<a id="symbol-symbol-da5c39cde3ce82ed"></a>

### test_pasmo_delky_diabetu_2026_10_25

`SYMBOL-da5c39cde3ce82ed` · zdrojové řádky 890–891 · stav **NEPROVEDENO**.

```python
def test_pasmo_delky_diabetu_2026_10_25(dg, cekam):
```

Dekorátory ve zdroji:

```python
@pytest.mark.parametrize('dg, cekam', [(date(2025, 6, 1), '<1'), (date(2025, 1, 1), '1-4'), (date(2021, 1, 2), '1-4'), (date(2021, 1, 1), '5-9'), (date(2016, 1, 1), '10-19'), (date(2006, 1, 1), '20-29'), (date(1990, 1, 1), '30+')])
```

**Účel:** Specifikuje vybraná pásma délky diabetu.

**Vstupy a předpoklady:** Přímé parametry: dg, cekam. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Porovná pasmo_delky pro sedm uvedených dat diagnózy s očekávaným pásmem.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neprokazuje správnost data diagnózy skutečné osoby ani klinickou interpretaci doby trvání.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Parametrizace deklarovaná dekorátorem, nikoli samostatné nové funkce. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `d0e41f2fc2e331318a084ac8438788ae672dfdb49272af45e59bdef815b84a93`.

<a id="symbol-a8b87ee9090d89e0"></a>
<a id="symbol-symbol-a8b87ee9090d89e0"></a>

### test_m1_vek_k_zacatku_dat_ne_z_posunuteho_kalendare_2026_10_25

`SYMBOL-a8b87ee9090d89e0` · zdrojové řádky 894–899 · stav **NEPROVEDENO**.

```python
def test_m1_vek_k_zacatku_dat_ne_z_posunuteho_kalendare_2026_10_25():
```

**Účel:** Specifikuje věk vůči původnímu referenčnímu okamžiku dat.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Do spocti_pasma předá datum narození 1990-03-01, diagnózu 2010-05-01 a referenci 2026-04-01; očekává age 35-39, délku 10-19 a prázdné bands_missing.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neprovádí celý export nebo pseudonymizaci časů; kontroluje jedinou pomocnou funkci na syntetickém datu.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `7e12b51cbc64e0076e6cf80af8baafdca60afb83628af6f9610d989ff302aee2`.

<a id="symbol-1cab16333a2c206d"></a>
<a id="symbol-symbol-1cab16333a2c206d"></a>

### test_vyska_po_5_cm_2026_10_25

`SYMBOL-1cab16333a2c206d` · zdrojové řádky 904–905 · stav **NEPROVEDENO**.

```python
def test_vyska_po_5_cm_2026_10_25(v, cekam):
```

Dekorátory ve zdroji:

```python
@pytest.mark.parametrize('v, cekam', [(178.4, 180), (172.4, 170), (172.6, 175), (None, None), (float('nan'), None), (0, None)])
```

**Účel:** Specifikuje zaokrouhlení vybraných výšek na pět centimetrů.

**Vstupy a předpoklady:** Přímé parametry: v, cekam. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Parametr v porovná s cekam přes vyska_po_5, včetně None/NaN/0.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neobsahuje Infinity ani všechny mezní tie hodnoty. Jde o výzkumné omezení přesnosti, nikoli klinické zaokrouhlování léčby.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Parametrizace deklarovaná dekorátorem, nikoli samostatné nové funkce. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `c4bbc344bf3b9e060df6b396c3afb1ba17e9a9dd9b6a2291ab3e8f51dbc55d5a`.

<a id="symbol-8ec3d75a627df9a1"></a>
<a id="symbol-symbol-8ec3d75a627df9a1"></a>

### _subjekt

`SYMBOL-8ec3d75a627df9a1` · zdrojové řádky 908–915 · stav **NEPROVEDENO**.

```python
def _subjekt(**kw):
```

**Účel:** Připraví syntetický subjekt s možností přepsat vstupy.

**Vstupy a předpoklady:** Přímé parametry: **kw. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Návratové výrazy ze zdroje: SJ.postav_subjekt(**vychozi).

**Postup a rozhodování:** Nastaví lokální kategorie, pásma, pohlaví, výšku a těhotenství, kwargs přepíší výchozí argumenty a sestav_subjekt vytvoří výsledek.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nečte DB, nemá skutečný grant ani ověření věku; je to přímý datový helper.

**Volající a návaznosti:** V tomto modulu: test_subjekt_jadro_bez_tela_a_cyklu_2026_10_25, test_subjekt_telo_a_cyklus_se_souhlasem_2026_10_25, test_cyklus_bez_souhlasu_cycle_consent_missing_2026_10_25, test_subjekt_chybi_pohlavi_a_pasma_dk11_2026_10_25. Jde o testové vazby, nikoli produktové API.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `a2f2245ec93a5c5963f3289bd68580d7b77824436d41fd7c55430a3d18a042f2`.

<a id="symbol-5b3bb5de3c631e8f"></a>
<a id="symbol-symbol-5b3bb5de3c631e8f"></a>

### test_subjekt_jadro_bez_tela_a_cyklu_2026_10_25

`SYMBOL-5b3bb5de3c631e8f` · zdrojové řádky 918–925 · stav **NEPROVEDENO**.

```python
def test_subjekt_jadro_bez_tela_a_cyklu_2026_10_25():
```

**Účel:** Specifikuje povinné jádro subject bez volitelného těla a cyklu.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Z pomocníka kontroluje pohlaví, pásma, režim MDI, nepřítomnost výšky/těhotenství a odpovídající missing důvody; zakazuje přesné identifikační klíče.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Zákaz vybraných klíčů není všeobecný důkaz anonymizace nebo absence osobních údajů.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `a673c64f63f024ce49276474152e91c16f8a78badbfe4d850d89c05baf5ea88c`.

<a id="symbol-9b92e07382a90698"></a>
<a id="symbol-symbol-9b92e07382a90698"></a>

### test_subjekt_telo_a_cyklus_se_souhlasem_2026_10_25

`SYMBOL-9b92e07382a90698` · zdrojové řádky 928–931 · stav **NEPROVEDENO**.

```python
def test_subjekt_telo_a_cyklus_se_souhlasem_2026_10_25():
```

**Účel:** Specifikuje projekci těla a cyklu při přímo zapnutých kategoriích.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Pomocníku předá body/cycle true a očekává výšku 175, pregnant a chybějící menstruaci s důvodem.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Přes název testu neuděluje souhlas v DB; nastavuje jen argumenty kategorií a pomocníka. Nelze z něj prohlásit celý consent gate za ověřený.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `0d94831205e5504eb1126a67944a4757f1544db9955d524c2a672c5a1a6515ea`.

<a id="symbol-36cd1b8a6270609a"></a>
<a id="symbol-symbol-36cd1b8a6270609a"></a>

### test_cyklus_bez_souhlasu_cycle_consent_missing_2026_10_25

`SYMBOL-36cd1b8a6270609a` · zdrojové řádky 934–937 · stav **NEPROVEDENO**.

```python
def test_cyklus_bez_souhlasu_cycle_consent_missing_2026_10_25():
```

**Účel:** Specifikuje reason cycle_consent_missing v přímé projekci.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Předá cycle_souhlas_chybi True při nepřítomném cyklu a ověří důvod.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nevykonává kontrolu ConsentService, přepínač je dodaný testem.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `24c07059f5e973f50be3b6eb5dbd972aad54ee17acbf04d030b3dc7e956258aa`.

<a id="symbol-5586ed964e18162c"></a>
<a id="symbol-symbol-5586ed964e18162c"></a>

### test_subjekt_chybi_pohlavi_a_pasma_dk11_2026_10_25

`SYMBOL-5586ed964e18162c` · zdrojové řádky 940–946 · stav **NEPROVEDENO**.

```python
def test_subjekt_chybi_pohlavi_a_pasma_dk11_2026_10_25():
```

**Účel:** Specifikuje neznámé pohlaví a pásma bez jejich nahrazení nulou.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Předá pomocníku sex=None a prázdná pásma. Vyžaduje vynechaný klíč sex s gb_missing.sex=R_POHLAVI_NEVYPLNENO, důvod chybějícího věku a nepřítomnost obou klíčů pásem. Hodnotu sex="undisclosed" tento test neočekává.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neověřuje všechny legacy neznámé řetězce nebo validaci profile API.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `7d98f7cf6d93aa580641c1a75c42c3e50b295c639a6c57dabb04e76c93261f09`.

<a id="symbol-081249580106aa30"></a>
<a id="symbol-symbol-081249580106aa30"></a>

### test_subjekt_a_telo_v_balicku_odpovidaji_schematu_2026_10_25

`SYMBOL-081249580106aa30` · zdrojové řádky 949–986 · stav **NEPROVEDENO**.

```python
def test_subjekt_a_telo_v_balicku_odpovidaji_schematu_2026_10_25():
```

**Účel:** Specifikuje syntetické body/subject soubory a jejich JSON schémata.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Sestaví model s hmotností 71.6, HbA1c 6.8 a smazanou váhou, očekává zaokrouhlenou váhu 72, counts body 2, subject mimo counts, manifest format_version 1.2.0 (od B-7 run6 3. 11. 2026, dříve 1.1.0), manifest se subject.json a tombstone; validuje pět schémat.

**Vedlejší účinky:** Při případném vykonání: čtení zdrojových souborů. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Není to celý importer ani SQL výběr podle updated_at/measured_at. Konkrétní nepřítomná note není důkaz úplné anonymity.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `9c447fd2305fbb2320855b13abb1f00227e2b534f38550ff8415298a2dd95621`.

<a id="symbol-0df9b312b376c879"></a>
<a id="symbol-symbol-0df9b312b376c879"></a>

### test_allowlist_f9m_bez_data_narozeni_2026_10_25

`SYMBOL-0df9b312b376c879` · zdrojové řádky 989–1003 · stav **NEPROVEDENO**.

```python
def test_allowlist_f9m_bez_data_narozeni_2026_10_25():
```

**Účel:** Specifikuje povolené F9-M položky bez přímých identifikačních názvů.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Ověří výchozí False pro body/cycle mimo jádro, nepřítomnost vybraných osobních polí a podmnožinu očekávaných sloupců modelu identity.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Podmnožina a substringy neprokazují, že v žádném jiném poli není identifikující údaj; modelová metadata nejsou aplikované DB DDL.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `befe49f0aeec5079ee6a10ca821314bf29c56ddcd095503ecce1ac860d3d8e0e`.

<a id="symbol-66e9a1c27b2b8e67"></a>
<a id="symbol-symbol-66e9a1c27b2b8e67"></a>

### test_profil_api_pohlavi_a_tehotenstvi_aditivne_2026_10_25

`SYMBOL-66e9a1c27b2b8e67` · zdrojové řádky 1006–1018 · stav **NEPROVEDENO**.

```python
def test_profil_api_pohlavi_a_tehotenstvi_aditivne_2026_10_25():
```

**Účel:** Specifikuje přijetí a odmítání vybraných demografických modelových hodnot.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Vytvoří ProfileUpdate se sex undisclosed a pregnancy not_pregnant, odmítne dvě neplatné hodnoty, ověří exclude_unset a přítomnost dvou Response polí.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Není to HTTP test a neověřuje automatickou změnu těhotenství podle pohlaví ani zpětnou kompatibilitu všech klientů.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `46296bb7ebe7e9ec951ae6e09183e5bc0223f392a9260a2494223eb55c7eb57e`.

<a id="symbol-663b1bef53072188"></a>
<a id="symbol-symbol-663b1bef53072188"></a>

### test_souhlas_cyklu_fail_closed_a_ucel_s_textem_2026_10_25

`SYMBOL-663b1bef53072188` · zdrojové řádky 1022–1042 · stav **NEPROVEDENO**.

```python
async def test_souhlas_cyklu_fail_closed_a_ucel_s_textem_2026_10_25(monkeypatch):
```

Dekorátory ve zdroji:

```python
@pytest.mark.asyncio
```

**Účel:** Specifikuje fail-closed samostatného souhlasu cyklu a jeho deklaraci.

**Vstupy a předpoklady:** Přímé parametry: monkeypatch. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Nahradí ConsentService chybující _Rozbita, vypne obecné vynucování a očekává False; kontroluje účel, dostupný text a politiku smí se zastavit.

**Vedlejší účinky:** Při případném vykonání: dočasná náhrada atributů konfigurace či služby; čtení zdrojových souborů. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neobsahuje kladný DB grant cyklu nebo všechny re-consent chyby; nepřítomnost výjimky není právní schválení textu.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `ae27761213e69078381762342921b1dec67dbab7b3f41a5b2b8947720dbe2628`.

<a id="symbol-287e3caca9723352"></a>
<a id="symbol-symbol-287e3caca9723352"></a>

### test_souhlas_cyklu_fail_closed_a_ucel_s_textem_2026_10_25._Rozbita

`SYMBOL-287e3caca9723352` · zdrojové řádky 1031–1036 · stav **NEPROVEDENO**.

```python
class _Rozbita:
```

**Účel:** Nahradí službu souhlasu cyklu vybranou chybovou variantou.

**Vstupy a předpoklady:** Konstruktor: def __init__(self, _db):. Zachycené hodnoty a testové použití uvádí postup a jednotlivé metody.

**Výstup:** Nový testový typ; konstrukce vydá jeho instanci s chováním jednotlivých metod popsaným samostatně.

**Postup a rozhodování:** Prázdný konstruktor a has_consent s RuntimeError umožní testu zvolit chybovou větev.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Žádná skutečná DB porucha se nepřivodí; metoda simuluje jen tento bod selhání.

**Volající a návaznosti:** Lexikální vlastník test_souhlas_cyklu_fail_closed_a_ucel_s_textem_2026_10_25; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `63cc24e2f58b365af38760515b27505aaf35eb5354801d5ed18ddc5365c51997`.

<a id="symbol-1a3188f58611cd27"></a>
<a id="symbol-symbol-1a3188f58611cd27"></a>

### test_souhlas_cyklu_fail_closed_a_ucel_s_textem_2026_10_25._Rozbita.__init__

`SYMBOL-1a3188f58611cd27` · zdrojové řádky 1032–1033 · stav **NEPROVEDENO**.

```python
def __init__(self, _db):
```

**Účel:** Přijme ignorovanou relaci při konstrukci náhrady cyklu.

**Vstupy a předpoklady:** Přímé parametry: self, _db. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Implicitní None, vlastní výstup tvoří změna testového stavu popsaná v postupu.

**Postup a rozhodování:** Tělo je pass a argument _db se neukládá.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nemá validaci ani skutečné spojení; nejde o produkční konstruktor služby.

**Volající a návaznosti:** Lexikální vlastník test_souhlas_cyklu_fail_closed_a_ucel_s_textem_2026_10_25._Rozbita; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `b568337c3e28d08ba86af41700f98da91fa68be4162e39238ca2c40e6c7df05a`.

<a id="symbol-ee146448d657a8e2"></a>
<a id="symbol-symbol-ee146448d657a8e2"></a>

### test_souhlas_cyklu_fail_closed_a_ucel_s_textem_2026_10_25._Rozbita.has_consent

`SYMBOL-ee146448d657a8e2` · zdrojové řádky 1035–1036 · stav **NEPROVEDENO**.

```python
async def has_consent(self, *_a):
```

**Účel:** Vyvolá syntetickou chybu kontroly cyklu.

**Vstupy a předpoklady:** Přímé parametry: self, *_a. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Bez běžného návratu; zdroj vyvolává: RuntimeError('DB pryc').

**Postup a rozhodování:** Asynchronně raise RuntimeError místo čtení souhlasu.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Brána chybu má zachytit; nepokrývá všechny výjimky nebo kladný průchod.

**Volající a návaznosti:** Lexikální vlastník test_souhlas_cyklu_fail_closed_a_ucel_s_textem_2026_10_25._Rozbita; používá se pouze v tomto testovém rozsahu.

**Životní cyklus:** Platí pouze pro tento připnutý testový zdroj, nikoli produkční službu. Vzniká a používá se při případném běhu daného scénáře; neprovádělo se zde.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `7077cd9568a55c9e97c23f7577bb39e2d2bbaab836d0a814bb5f17b524c7f03f`.

<a id="symbol-26d49e2af2918a61"></a>
<a id="symbol-symbol-26d49e2af2918a61"></a>

### test_novy_text_souhlasu_jen_data_donation_verze_6_2026_10_25

`SYMBOL-26d49e2af2918a61` · zdrojové řádky 1045–1055 · stav **NEPROVEDENO**.

```python
def test_novy_text_souhlasu_jen_data_donation_verze_6_2026_10_25():
```

**Účel:** Specifikuje vlastní verzi 7 účelu data_donation, vlastní verzi 6 účelu data_donation_cycle a vnitřní shodu dalších verzí; název testu zůstal z verze 6.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Načte mapu verzí z consent_katalog.verze_ucelu_prehled, očekává data_donation=7 a data_donation_cycle=6 (od RUN10 13. 11. 2026, dřív 6 a 5). U ostatních účelů kromě těchto dvou porovná přímo číselnou hodnotu v mapě s verze_ucelu(u), nikoli vlastnost .verze objektu.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** U ostatních porovnává dva současné zdroje, nikoli historickou verzi; název „jen donation“ sám nedokazuje, že se jiný účel v čase nezměnil.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `afaf21c1b5aca4d26c8b6e12a14ffef398789ba6f2c944c9377c373d4f7d2eba`.

<a id="symbol-d7e9e53237a52b15"></a>
<a id="symbol-symbol-d7e9e53237a52b15"></a>

### test_vychozi_interval_1_den_2026_10_25

`SYMBOL-d7e9e53237a52b15` · zdrojové řádky 1058–1064 · stav **NEPROVEDENO**.

```python
def test_vychozi_interval_1_den_2026_10_25():
```

**Účel:** Specifikuje denní default ve třech Pydantic modelech nastavení.

**Vstupy a předpoklady:** Přímé parametry: bez parametrů; lokální typ. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** SettingsIn, EnableIn a SettingsOut mají interval_days1.

**Vedlejší účinky:** Při případném vykonání: paměťové objekty nebo vybrané volání podle postupu. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neprokazuje změnu DB server_default7, explicitních starších hodnot 7 nebo skutečného prostředí. Tyto vrstvy zůstávají rozlišené.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `647d5393b023f842dfa74e411a85bc8f5a664d4ab2ac598caeb9a87aaa8cc1cc`.

<a id="symbol-12cb89429af0c7bd"></a>
<a id="symbol-symbol-12cb89429af0c7bd"></a>

### test_texty_dokumentu_navrh_0_1_0_2026_10_25

`SYMBOL-12cb89429af0c7bd` · zdrojové řádky 1067–1082 · stav **NEPROVEDENO**.

```python
def test_texty_dokumentu_navrh_0_1_0_2026_10_25(monkeypatch):
```

**Účel:** Specifikuje dokumenty k darování verze 0.3.0-2026-11-13 bez označení NÁVRH/DRAFT a se správcem z konfigurace; název testu zůstal z verze 0.1.0.

**Vstupy a předpoklady:** Přímé parametry: monkeypatch. Kontakt správce je vymyšlená testová adresa v rezervované doméně `.test`, nastavená jen v paměti testu.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Nastaví settings.donation_controller_email na vymyšlenou adresu. V cs/en/sk kontroluje status approved (do commitu `7507213ed` draft), verzi 0.3.0-2026-11-13 a pořadí tří ID (souhlas, informace, odvolani). Spojený text dokumentů nesmí obsahovat NÁVRH (cs, sk) ani DRAFT (en) a musí obsahovat adresu správce z konfigurace, denní interval a 70+. Kontrola začátku ** od RUN10 (13. 11. 2026) odpadla.

**Vedlejší účinky:** Při případném vykonání dočasná náhrada donation_controller_email a paměťové objekty dokumentů. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Substringy nejsou právní revize, záruka plné shody překladu ani důkaz aktuální instalace. Hodnotu approved test na revizi `7507213ed` jen čte ze souboru; podle záznamu projektu dokumenty k darování schválil advokát (majitel 2. 12. 2026). Název testu uvádí 0_1_0 a komentář na začátku těla (ř. 1068–1069) dál zmiňuje verzi návrhu 0.2.0; aserce kontrolují verzi 0.3.0.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `97976aee69f1bce583400fa8ab9422ce5e0324db2e9856dd968741d62b0571b5`.

<a id="symbol-a73568fa15077716"></a>
<a id="symbol-symbol-a73568fa15077716"></a>

### test_pasma_zmrazena_pri_zapnuti_a_nemeni_se_2026_10_25

`SYMBOL-a73568fa15077716` · zdrojové řádky 1087–1105 · stav **NEPROVEDENO**.

```python
async def test_pasma_zmrazena_pri_zapnuti_a_nemeni_se_2026_10_25(db, test_user):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje neměnnost již zmrazeného věkového pásma identity.

**Vstupy a předpoklady:** Přímé parametry: db, test_user. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** V DB vytvoří identitu, přímo zavolá zmraz_pasma, změní datum narození a zavolá pomocníka znovu; age band má zůstat shodný.

**Vedlejší účinky:** Při případném vykonání: práce s předanou testovou DB relací, případné zápisy/commity podle těla. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Nevolá zapnout/enable a neassertuje všechny další zmrazené hodnoty. Název testu nesmí být vydáván za celý průchod zapnutím.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `21bd00619ca6d115bd4ce2586d5ae864146a7656ab2098e4d7c9dac28e396390`.

<a id="symbol-100e873186803727"></a>
<a id="symbol-symbol-100e873186803727"></a>

### test_profil_put_get_pohlavi_2026_10_25

`SYMBOL-100e873186803727` · zdrojové řádky 1110–1118 · stav **NEPROVEDENO**.

```python
async def test_profil_put_get_pohlavi_2026_10_25(client, auth_headers):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje zachování a validaci demografických polí při několika PUT profilu.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** PUT female/undisclosed vrátí 200 a pole, samostatný PUT icr je zachová, neplatné sex vrátí 422.

**Vedlejší účinky:** Při případném vykonání: požadavky do testového klienta aplikace. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** V tomto těle není GET, přestože je v názvu. Neřeší všechny kombinace null, omitted a serverových legacy řetězců.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `f02e52757e0ce0b4db20479a57396eea2fd5a19a2f6457ebe30e0aa66e95b009`.

<a id="symbol-03255d384ca9f93d"></a>
<a id="symbol-symbol-03255d384ca9f93d"></a>

### test_balicek_s_cyklem_bez_souhlasu_bez_tehotenstvi_2026_10_25

`SYMBOL-03255d384ca9f93d` · zdrojové řádky 1123–1142 · stav **NEPROVEDENO**.

```python
async def test_balicek_s_cyklem_bez_souhlasu_bez_tehotenstvi_2026_10_25(
        client, auth_headers, db, test_user, monkeypatch, tmp_path):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje vliv samostatného souhlasu cyklu na náhled exportu.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers, db, test_user, monkeypatch, tmp_path. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Udělí donation6, připraví profil a náhled s cycle, bez cyklu očekává nepřítomné těhotenství a důvod; po grant cyklu 5 očekává pregnancy v náhledu.

**Vedlejší účinky:** Při případném vykonání: práce s předanou testovou DB relací, případné zápisy/commity podle těla. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Volá sluzba.nahled, ne stavbu/šifrování/doručení balíčku. Neprokazuje celý exportní tok ani konkrétní provozní verzi.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `a91adf11c8041d76c69e98a79803f3e964d86787d9c51f2b5072225a6d22cdcd`.

<a id="symbol-4aab79e1d8916ca9"></a>
<a id="symbol-symbol-4aab79e1d8916ca9"></a>

### test_profil_vraci_klice_sex_a_pregnancy_vzdy_a_prijme_null_2026_10_25

`SYMBOL-4aab79e1d8916ca9` · zdrojové řádky 1149–1166 · stav **NEPROVEDENO**.

```python
async def test_profil_vraci_klice_sex_a_pregnancy_vzdy_a_prijme_null_2026_10_25(
        client, auth_headers):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje vždy přítomné klíče demografie a explicitní null přes testové API.

**Vstupy a předpoklady:** Přímé parametry: client, auth_headers. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** PUT icr založí profil s oběma klíči null, GET ověří přítomnost klíčů; PUT female/pregnant a pak male s pregnancy_statusNone musí vrátit očekávané hodnoty.

**Vedlejší účinky:** Při případném vykonání: požadavky do testového klienta aplikace. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** GET v testu kontroluje klíče, nikoli všechny hodnoty. Male maže těhotenství jen proto, že payload výslovně obsahuje null; není důkaz automatického serverového pravidla.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `279fdc2d179e4938e2cba2f7729b29542a23fe7b2379998e157bafde8bb9fb8a`.

<a id="symbol-28bda976ea0c262a"></a>
<a id="symbol-symbol-28bda976ea0c262a"></a>

### test_texty_souhlasu_obsahuji_cyklus_ve_vsech_jazycich_2026_10_25

`SYMBOL-28bda976ea0c262a` · zdrojové řádky 1171–1181 · stav **NEPROVEDENO**.

```python
async def test_texty_souhlasu_obsahuji_cyklus_ve_vsech_jazycich_2026_10_25(client):
```

Dekorátory ve zdroji:

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Specifikuje dostupnost obou souhlasových účelů v odpovědi texts pro tři locale.

**Vstupy a předpoklady:** Přímé parametry: client. Konkrétní syntetické hodnoty a náhrady stanovuje postup; u parametrizace platí přesný dekorátor níže.

**Výstup:** Při případném splnění očekávání návrat None; zde pouze zdrojová specifikace, výsledek NOT_EXECUTED.

**Postup a rozhodování:** Neautorizovaný GET consent/texts s cs/en/sk očekává 200, klíče donation/cycle a fallback_locale podle loc != cs.

**Vedlejší účinky:** Při případném vykonání: požadavky do testového klienta aplikace. Při dokumentování nebylo tělo spuštěno.

**Chyby a meze:** Neověřuje překlad celého textu; pro en/sk se očekává český fallback. Jde o jiný zdroj než vícejazyčné dokumenty schránky.

**Volající a návaznosti:** Pytest podle názvu test_ a uložených dekorátorů; zde nevykonán.

**Životní cyklus:** NOT_EXECUTED. Jedna test_ definice, ne doložený nový případ běhu. Importy, fixtures a prostředí nejsou izolovány pouhým markerem; platí společný přijatý kontext testování.

SHA-256 celého zdroje: `af8610db49f4c200516c38a971a51441b2b42944ef6672e14f422b5291f1e450`.
Otisk přesného segmentu: `1402f9e88412e2f1896956c0bff31d773cdfece59106e6d9623cc44df10220fc`.

