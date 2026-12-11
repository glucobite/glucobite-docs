# Reference serverových testů jídla a přihlášení

[Reference](../README.md) · [Význam a rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md)

Význam všech vlastních definic čtyř testových modulů. Tato reference je statický přezkum testů a jejich pomocných objektů; nepřidává vykonané testové výsledky. Produkční chování má samostatné důkazy v kapitolách jídla a platnosti přihlášení.

## Modul `backend/tests/test_u8_kontrakt_jidla_jednim_tlacitkem_2026_10_16.py`

<a id="symbol-2f346a8076f9ad83"></a>
### `_cti`

**ID:** `SYMBOL-2f346a8076f9ad83` · **Umístění:** `backend/tests/test_u8_kontrakt_jidla_jednim_tlacitkem_2026_10_16.py:40`

```python
_cti(p: Path) -> str
```

Načte mobilní zdroj pro textovou kontrolu kontraktu.

**Vstupy, výsledek, účinky a meze:** Path p musí existovat, jinak pytest.fail. Vrací UTF-8 text, ostatní chyby čtení propouští. Neparsuje Dart; hledané řetězce mohou být citlivé na formátování.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-0d3a4a26e66d3f91"></a>
### `test_import_vraci_meal_id_a_mobil_ho_cte_2026_10_16`

**ID:** `SYMBOL-0d3a4a26e66d3f91` · **Umístění:** `backend/tests/test_u8_kontrakt_jidla_jednim_tlacitkem_2026_10_16.py:46`

```python
test_import_vraci_meal_id_a_mobil_ho_cte_2026_10_16()
```

Hlídá přenos ID z výsledku importu do mobilního modelu.

**Vstupy, výsledek, účinky a meze:** Ověří přítomnost meal_id v původním Pydantic modelu a model_dump se syntetickým ID812. V mobilním souboru hledá přesné čtení m[meal_id] a deklaraci nullable int mealId. Neprovádí import přes API ani vykonání parseru Dartu.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-73939f48d8cd2c10"></a>
### `test_jidlo_bez_katalogu_meal_name_override_min_2_znaky_2026_10_16`

**ID:** `SYMBOL-73939f48d8cd2c10` · **Umístění:** `backend/tests/test_u8_kontrakt_jidla_jednim_tlacitkem_2026_10_16.py:55`

```python
test_jidlo_bez_katalogu_meal_name_override_min_2_znaky_2026_10_16()
```

Porovná spodní mez názvu jídla a tvar synchronizace bez katalogu.

**Vstupy, výsledek, účinky a meze:** Z metadat pole MealEventCreate vybere min_length a požaduje 2. Regexem načte mobilní kNazevMin a požaduje alespoň tuto mez. Původní model přijme syntetické jídlo bez meal_id s názvem a 45g sacharidů; jednopísmenný název odmítne. Text sync musí obsahovat větev override bez serverového ID a záporné ID. To není úplný integrační průchod fronty.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-54901ef664d6d2b3"></a>
### `test_zapis_jidla_bez_katalogu_meal_id_0_a_ai_zaporne_id_2026_10_16`

**ID:** `SYMBOL-54901ef664d6d2b3` · **Umístění:** `backend/tests/test_u8_kontrakt_jidla_jednim_tlacitkem_2026_10_16.py:84`

```python
test_zapis_jidla_bez_katalogu_meal_id_0_a_ai_zaporne_id_2026_10_16()
```

Hlídá vybrané zdrojové vazby nového writeru.

**Vstupy, výsledek, účinky a meze:** Hledá doslovné mealId:lokalni??0, převod serverového ID na záporné, zdroj importu AI a předání nutritionCarbsG. Test neověřuje transakci ani správnost všech dosažitelných větví; jednotlivé změny formátování mohou vyžadovat aktualizaci těchto textových assertů.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

## Modul `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py`

<a id="symbol-73a7079b9ed4ad02"></a>
### `test_konfigurace_30_dni_strop_365_2026_10_16`

**ID:** `SYMBOL-73a7079b9ed4ad02` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:62`

```python
test_konfigurace_30_dni_strop_365_2026_10_16()
```

Požaduje aktuální výchozí konfiguraci prodlužování.

**Vstupy, výsledek, účinky a meze:** Porovná importované settings s30 a365. Čte skutečný singleton konfigurace testového procesu, takže prostředí může výsledek změnit. Neověřuje nasazené nastavení serveru.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-68ca8f9f7d8fae14"></a>
### `test_obnova_posune_platnost_na_ted_plus_30_dni_2026_10_16`

**ID:** `SYMBOL-68ca8f9f7d8fae14` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:67`

```python
test_obnova_posune_platnost_na_ted_plus_30_dni_2026_10_16()
```

Ověří běžný posun čisté funkce.

**Vstupy, výsledek, účinky a meze:** Pevné časy LOGIN/TED, obnovení dvě hodiny před TED. Vyžaduje přesně now+30d při vzdáleném ročním stropu. Žádná databáze ani cookie.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-eaa2622392c58371"></a>
### `test_strop_365_dni_od_prihlaseni_2026_10_16`

**ID:** `SYMBOL-eaa2622392c58371` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:79`

```python
test_strop_365_dni_od_prihlaseni_2026_10_16()
```

Ověří omezení nového prodloužení blízko roční hranice.

**Vstupy, výsledek, účinky a meze:** Token vytvořený před 350d, současná platnost 5d; výsledek má být created+365d. Netestuje již existující platnost za stropem; ta se podle pravidla nezkracování zachovává.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-44fef561e70dac22"></a>
### `test_obnova_nikdy_nezkrati_platnost_2026_10_16`

**ID:** `SYMBOL-44fef561e70dac22` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:91`

```python
test_obnova_nikdy_nezkrati_platnost_2026_10_16()
```

Ověří zachování delší již uložené platnosti.

**Vstupy, výsledek, účinky a meze:** Současných 40d při novém intervalu 30d musí zůstat 40d. Dokládá max se současnou platností, nikoli obecné prosazení ročního maxima.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-605462f7d2883a49"></a>
### `test_naivni_cas_z_db_se_bere_jako_utc_2026_10_16`

**ID:** `SYMBOL-605462f7d2883a49` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:99`

```python
test_naivni_cas_z_db_se_bere_jako_utc_2026_10_16()
```

Ověří normalizaci času bez pásma v čisté funkci.

**Vstupy, výsledek, účinky a meze:** Předá naive soucasna/vytvoren a aware TED. Požaduje aware now+30d. Netestuje převody libovolného lokálního pásma nebo letní čas.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-686c76e1c802bcad"></a>
### `_Db`

**ID:** `SYMBOL-686c76e1c802bcad` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:115`

```python
_Db()
```

Nahradí databázovou session prostým počítadlem.

**Vstupy, výsledek, účinky a meze:** Má commity a asynchronní commit/flush; neprovádí SQL, rollback, zámky ani expiraci ORM atributů.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-ace5d993f8b022e0"></a>
### `_Db.__init__`

**ID:** `SYMBOL-ace5d993f8b022e0` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:116`

```python
__init__(self)
```

Zahájí počítání commitů pro jeden test.

**Vstupy, výsledek, účinky a meze:** Nastaví commity=0; žádné spojení ani data.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-5ca8f6a55ca64b6e"></a>
### `_Db.commit`

**ID:** `SYMBOL-5ca8f6a55ca64b6e` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:119`

```python
commit(self)
```

Zaznamená žádost služby o uložení.

**Vstupy, výsledek, účinky a meze:** Zvýší commity o1 a vrátí None bez skutečného commitu. Asynchronní metoda nečeká na žádné IO.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-4fd5c202afea1666"></a>
### `_Db.flush`

**ID:** `SYMBOL-4fd5c202afea1666` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:122`

```python
flush(self)
```

Poskytne prázdnou kompatibilní metodu session.

**Vstupy, výsledek, účinky a meze:** Bez účinků a validace. Nemůže prokázat chování flush skutečné DB.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-a5120d78e66471be"></a>
### `_TokenRepo`

**ID:** `SYMBOL-a5120d78e66471be` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:126`

```python
_TokenRepo()
```

Zastoupí repozitář jediným syntetickým tokenem.

**Vstupy, výsledek, účinky a meze:** Drží rt a počet pokusů create; validitu napodobuje explicitním porovnáním hodnoty, revokace a aktuálního času. Není původní SQL repository.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-472dae64ae6bd59f"></a>
### `_TokenRepo.__init__`

**ID:** `SYMBOL-472dae64ae6bd59f` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:129`

```python
__init__(self, rt)
```

Připojí testovaný token a vynuluje počet vytvoření.

**Vstupy, výsledek, účinky a meze:** rt může být None; hodnota se ukládá přímo bez kopie nebo hashování.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-5e2f9296601d3eff"></a>
### `_TokenRepo.get_valid`

**ID:** `SYMBOL-5e2f9296601d3eff` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:133`

```python
get_valid(self, token)
```

Napodobí přijetí či odmítnutí testového refresh tokenu.

**Vstupy, výsledek, účinky a meze:** Vrací None pro chybějící rt, odlišnou hodnotu, revokaci nebo expires_at<=datetime.now(UTC). Jinak vrátí stejný objekt. Naivní datum zde není normalizováno a jeho porovnání může selhat.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-75cd6600692a1e00"></a>
### `_TokenRepo.create`

**ID:** `SYMBOL-75cd6600692a1e00` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:141`

```python
create(self, **kw)
```

Zachytí nežádoucí pokus služby o rotaci vytvořením tokenu.

**Vstupy, výsledek, účinky a meze:** Libovolné keyword argumenty přijme, zvýší vytvoreno, nový token nevytvoří ani nevrací. Testy požadují nulu.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-a2599b9578590183"></a>
### `_UserRepo`

**ID:** `SYMBOL-a2599b9578590183` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:145`

```python
_UserRepo()
```

Poskytne vždy dostupného aktivního uživatele.

**Vstupy, výsledek, účinky a meze:** Minimální falešný repozitář bez stavu; netestuje chybějící nebo neaktivní účet.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-5335cf26b94c7fe7"></a>
### `_UserRepo.get_by_id`

**ID:** `SYMBOL-5335cf26b94c7fe7` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:146`

```python
get_by_id(self, _id)
```

Vrátí syntetického uživatele ID1.

**Vstupy, výsledek, účinky a meze:** Vstup _id ignoruje, vrací SimpleNamespace(id=1,is_active=True). Tento helper nemůže prokázat izolaci různých účtů.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-91f69c4c80da92b4"></a>
### `_sluzba`

**ID:** `SYMBOL-91f69c4c80da92b4` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:150`

```python
_sluzba(rt)
```

Sestaví původní AuthService s náhradními repozitáři.

**Vstupy, výsledek, účinky a meze:** Vstup rt, vytvoří _Db a AuthService(db), potom přepíše token_repo a user_repo. Vrátí dvojici service/db; původní konstruktor se při běžném testu vykoná.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-45cc9f848cf8c246"></a>
### `_token`

**ID:** `SYMBOL-45cc9f848cf8c246` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:158`

```python
_token(*, vytvoren_pred_dny=30, vyprsi_za=timedelta(hours=1), revokovan=False)
```

Vytvoří stav tokenu relativně k reálnému času testu.

**Vstupy, výsledek, účinky a meze:** Keyword vytvoren_pred_dny=30, vyprsi_za=1h, revokovan=False. Vrací SimpleNamespace se syntetickou hodnotou, user_id1 a UTC created/expires. Je volán i v parametrizačním dekorátoru při importu souboru; dlouhé čekání před testem může změnit časovou vzdálenost.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-9c1d20607b571266"></a>
### `test_refresh_posune_expires_at_a_ulozi_2026_10_16`

**ID:** `SYMBOL-9c1d20607b571266` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:170`

```python
test_refresh_posune_expires_at_a_ulozi_2026_10_16()
```

Ověří úspěšné prodloužení služby bez rotace.

**Vstupy, výsledek, účinky a meze:** S _sluzba/_token očekává neprázdný access, shodu vrácené a uložené platnosti, alespoň now+30d s5s tolerancí, jeden commit, stejnou hodnotu tokenu a žádné create. Používá falešné repozitáře.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-4fcbe7101173bc6d"></a>
### `test_refresh_u_stropu_neposune_dal_2026_10_16`

**ID:** `SYMBOL-4fcbe7101173bc6d` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:184`

```python
test_refresh_u_stropu_neposune_dal_2026_10_16()
```

Ověří zachování již delší platnosti na roční hranici.

**Vstupy, výsledek, účinky a meze:** Token vytvořený před 365d má ještě 3h platnosti. Nový strop vychází dříve; očekává původní expires_at a žádný commit. Tento test sám ukazuje výjimku z doslovného tvrzení nikdy za 365d.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-ff15414e96d248a8"></a>
### `test_prosly_revokovany_neznamy_401_beze_zmeny_2026_10_16`

**ID:** `SYMBOL-ff15414e96d248a8` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:204`

```python
test_prosly_revokovany_neznamy_401_beze_zmeny_2026_10_16(rt)
```

Ověří tři odmítnuté stavy tokenu.

**Vstupy, výsledek, účinky a meze:** Parametr rt je prošlý, revokovaný nebo None. refresh musí vyhodit HTTPException 401, bez commitu a při existujícím rt bez změny expires_at. Platnost napodobuje _TokenRepo, nikoli skutečná DB.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-b95c08cddb0c10b4"></a>
### `test_dva_soubezne_refreshe_tehoz_tokenu_oba_projdou_2026_10_16`

**ID:** `SYMBOL-b95c08cddb0c10b4` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:216`

```python
test_dva_soubezne_refreshe_tehoz_tokenu_oba_projdou_2026_10_16()
```

Ověří dvě volání obnovy nad sdíleným falešným stavem.

**Vstupy, výsledek, účinky a meze:** asyncio.gather spustí dva refresh stejné služby/tokenu, oba výsledky musí mít access; třetí refresh také projde. Falešné async metody nemají IO čekání, takže tento test není důkaz skutečného souběhu dvou DB transakcí nebo izolátů telefonu.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-dff321765c68e908"></a>
### `_FalesnaSluzba`

**ID:** `SYMBOL-dff321765c68e908` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:231`

```python
_FalesnaSluzba()
```

Nahradí autentizační službu pro transportní smlouvu routeru.

**Vstupy, výsledek, účinky a meze:** Vrací pevné syntetické tokeny a vlastní vyprsi; neověřuje heslo, databázi ani podepisování JWT.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-5027443504173642"></a>
### `_FalesnaSluzba.__init__`

**ID:** `SYMBOL-5027443504173642` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:232`

```python
__init__(self)
```

Zvolí platnost testového přihlášení.

**Vstupy, výsledek, účinky a meze:** Nastaví vyprsi=aktuální UTC+30d. Očekávání cookie používá toleranci vůči běhu testu.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-25af0dfa269a8f30"></a>
### `_FalesnaSluzba.login`

**ID:** `SYMBOL-25af0dfa269a8f30` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:235`

```python
login(self, credentials, request=None)
```

Vrátí předem daný úspěch přihlášení.

**Vstupy, výsledek, účinky a meze:** credentials a request ignoruje. Vrací trojici access/refresh/vyprsi pro skutečný handler; nezkouší správnost přihlašovacích údajů.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-913a66d445460b3e"></a>
### `_FalesnaSluzba.refresh`

**ID:** `SYMBOL-913a66d445460b3e` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:238`

```python
refresh(self, refresh_token)
```

Vrátí úspěch pouze pro jednu syntetickou hodnotu.

**Vstupy, výsledek, účinky a meze:** Při jiné hodnotě HTTPException 401 token_invalid, jinak access 2 a stejná vyprsi. Datum neprodlužuje; v routerových testech jde o formát odpovědi.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-9c7df5140686568e"></a>
### `_app`

**ID:** `SYMBOL-9c7df5140686568e` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:245`

```python
_app()
```

Sestaví lokální FastAPI aplikaci s původním auth routerem.

**Vstupy, výsledek, účinky a meze:** Fixture vytvoří službu, zahrne router pod/api/v1, přepíše service i oba rate-limit dependency a uloží službu v app.state. Nejde o celou produkční aplikaci se všemi middleware.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-03e9448254a24a41"></a>
### `_app.lambda#1`

**ID:** `SYMBOL-03e9448254a24a41` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:254`

```python
lambda
```

Předá routeru jednu falešnou službu.

**Vstupy, výsledek, účinky a meze:** Bez vstupů vrátí zachycenou sluzba. Dependency override brání běžnému vytvoření skutečné služby pro požadavek.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-0f1aa3b71a2d7349"></a>
### `_app.lambda#2`

**ID:** `SYMBOL-0f1aa3b71a2d7349` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:255`

```python
lambda
```

Vypne limitování loginu v izolované aplikaci.

**Vstupy, výsledek, účinky a meze:** Vrací None bez čekání, čítačů či kontroly klienta. Výsledek testů tedy neověřuje rate limit.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-e527f20037e9984e"></a>
### `_app.lambda#3`

**ID:** `SYMBOL-e527f20037e9984e` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:256`

```python
lambda
```

Vypne limitování obnovy v izolované aplikaci.

**Vstupy, výsledek, účinky a meze:** Vrací None; platí jen pro dependency override refresh_rate_limit.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-d1ca1a74e3cf6671"></a>
### `_klient`

**ID:** `SYMBOL-d1ca1a74e3cf6671` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:261`

```python
_klient(app)
```

Vytvoří httpx klienta směrovaného do aplikace v paměti.

**Vstupy, výsledek, účinky a meze:** app předá ASGITransport, základní URL je syntetické HTTPS. Klient se používá v async with; transport neotevírá síť. Neobsahuje skutečný TLS/reverzní proxy průchod.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-24cbcd9854c4456d"></a>
### `_max_age`

**ID:** `SYMBOL-24cbcd9854c4456d` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:267`

```python
_max_age(set_cookie: str) -> int
```

Vybere číselný Max-Age z cookie hlavičky.

**Vstupy, výsledek, účinky a meze:** Rozdělí Set-Cookie středníky, ořízne část, rozdělí první= a porovná klíč bez velikosti. První Max-Age převádí int; bez něj AssertionError, nečíselná hodnota ValueError. Není obecný cookie parser.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-b5927073870495b0"></a>
### `test_refresh_vraci_refresh_expires_at_a_obnovi_cookie_2026_10_16`

**ID:** `SYMBOL-b5927073870495b0` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:276`

```python
test_refresh_vraci_refresh_expires_at_a_obnovi_cookie_2026_10_16(_app)
```

Ověří úspěšnou transportní odpověď obnovy.

**Vstupy, výsledek, účinky a meze:** Přes lokální ASGI klient pošle syntetickou cookie, vyžaduje 200, access 2, ISO datum přesně služby s+00:00, stejnou hodnotu cookie,HttpOnly a Max-Age přibližně 30d s60s tolerancí. Služba i rate limit jsou nahrazené.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-ed4204ee883b47d4"></a>
### `test_login_vraci_refresh_expires_at_2026_10_16`

**ID:** `SYMBOL-ed4204ee883b47d4` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:293`

```python
test_login_vraci_refresh_expires_at_2026_10_16(_app)
```

Ověří přidané datum a platnost cookie po loginu.

**Vstupy, výsledek, účinky a meze:** Syntetické JSON údaje do lokálního routeru; očekává 200, přítomnost refresh_expires_at a Max-Age přibližně 30d. Neporovnává přesné datum těla ani skutečné ověření hesla.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-4e26c05f9347d88d"></a>
### `test_refresh_neplatny_401_bez_cookie_2026_10_16`

**ID:** `SYMBOL-4e26c05f9347d88d` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:305`

```python
test_refresh_neplatny_401_bez_cookie_2026_10_16(_app)
```

Ověří odmítnutí jiné hodnoty v routeru.

**Vstupy, výsledek, účinky a meze:** Pošle cizí syntetickou refresh cookie; falešná služba vyvolá 401. Očekává absenci Set-Cookie. Neprokazuje produkční invalidaci nebo smazání cookie prohlížeče.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-9854750c3c5bad3f"></a>
### `test_kontrakt_mobil_cte_refresh_expires_at_2026_10_16`

**ID:** `SYMBOL-9854750c3c5bad3f` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:320`

```python
test_kontrakt_mobil_cte_refresh_expires_at_2026_10_16()
```

Porovná aditivní pole serveru se zdrojovými body mobilu.

**Vstupy, výsledek, účinky a meze:** TokenResponse musí mít nové pole a starý tvar bez něj musí dát None. Čte tři Dart soubory: hledá data[refresh_expires_at],DateTime.tryParse, právě dvě volání ulozZOdpovedi v AuthApi a alespoň jedno na pozadí, plus access_token. Jde o textové vazby, nikoli provedení mobilních cest.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-cf1757d043d9eb94"></a>
### `test_kontrakt_mobil_cte_refresh_expires_at_2026_10_16.cti`

**ID:** `SYMBOL-cf1757d043d9eb94` · **Umístění:** `backend/tests/test_u9_klouzava_platnost_refresh_2026_10_16.py:327`

```python
cti(*cesta)
```

Načte mobilní soubor relativně k repozitáři.

**Vstupy, výsledek, účinky a meze:** Variadické části cesty spojí pod _MOBIL a přečte UTF-8. Chyba souboru test přeruší; helper nezapisuje a neparsuje Dart.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

## Modul `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py`

<a id="symbol-4612146fea540d0b"></a>
### `_ChybaZapisu`

**ID:** `SYMBOL-4612146fea540d0b` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:45`

```python
_ChybaZapisu(Exception)
```

Označí umělou chybu zápisu nebo rollbacku.

**Vstupy, výsledek, účinky a meze:** Prázdná podtřída Exception. Používá ji pouze falešná DB; nejde o skutečný SQLAlchemy nebo systémový typ poruchy.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-d5a1cb3189026ca2"></a>
### `_Stav`

**ID:** `SYMBOL-d5a1cb3189026ca2` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:49`

```python
_Stav()
```

Sdílí příznak rollbacku mezi objekty.

**Vstupy, výsledek, účinky a meze:** Class atribut rollbacknuto=False; při rollbacku se nastaví instance. Umožní následným čtením simulovat expiraci ORM atributů.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-f6861b4b1ad8a5db"></a>
### `_OtravenyOrm`

**ID:** `SYMBOL-f6861b4b1ad8a5db` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:53`

```python
_OtravenyOrm()
```

Napodobí objekt, jehož atributy po rollbacku nelze číst.

**Vstupy, výsledek, účinky a meze:** Hodnoty drží ve slovníku a stav zvlášť; není mapovaný ORM objekt ani skutečný MissingGreenlet. Čtení po rollbacku záměrně selže AssertionError.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-ccf4a97eb129c816"></a>
### `_OtravenyOrm.__init__`

**ID:** `SYMBOL-ccf4a97eb129c816` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:57`

```python
__init__(self, stav: _Stav, **hodnoty)
```

Uloží sdílený stav a počáteční hodnoty bez vlastního setteru.

**Vstupy, výsledek, účinky a meze:** Použije object.__setattr__ na _stav a kopii _hodnoty, aby inicializace nevyžadovala již existující slovník.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-21fed6d9edf3d3cb"></a>
### `_OtravenyOrm.__getattr__`

**ID:** `SYMBOL-21fed6d9edf3d3cb` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:61`

```python
__getattr__(self, jmeno)
```

Odmítne přístup k hodnotám po rollbacku.

**Vstupy, výsledek, účinky a meze:** Nejprve čte _stav přes object, pak při rollbacknuto vyhodí AssertionError s názvem požadovaného atributu. Jinak vrátí uloženou hodnotu nebo AttributeError. Podkladové skutečné atributy obcházejí __getattr__; nejde o univerzální blokování všech přístupů.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-c418995b04e5d472"></a>
### `_OtravenyOrm.__setattr__`

**ID:** `SYMBOL-c418995b04e5d472` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:70`

```python
__setattr__(self, jmeno, hodnota)
```

Zapíše testovou hodnotu do slovníku.

**Vstupy, výsledek, účinky a meze:** jmeno/hodnota uloží do _hodnoty; samotný rollback zápis nezakazuje. Tím simulace dovolí změnu expires_at před neúspěšným commitem.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-0b1ca4f7b5682012"></a>
### `_PadajiciDb`

**ID:** `SYMBOL-0b1ca4f7b5682012` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:74`

```python
_PadajiciDb()
```

Poskytne řízené selhání uložení a rollbacku.

**Vstupy, výsledek, účinky a meze:** Uchovává stav, dva přepínače a počty volání. Nepoužívá žádný databázový engine.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-5dd9d804fdb16129"></a>
### `_PadajiciDb.__init__`

**ID:** `SYMBOL-5dd9d804fdb16129` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:75`

```python
__init__(self, stav: _Stav, *, commit_vyhodi=True, rollback_vyhodi=False)
```

Nastaví scénář poruchy databáze.

**Vstupy, výsledek, účinky a meze:** stav plus commit_vyhodi=True a rollback_vyhodi=False; obě počítadla nula. Vstupy nejsou validované, jsou interní testové booleany.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-38d77b68d0677440"></a>
### `_PadajiciDb.commit`

**ID:** `SYMBOL-38d77b68d0677440` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:82`

```python
commit(self)
```

Započte commit a volitelně vyhodí chybu.

**Vstupy, výsledek, účinky a meze:** Commity se zvýší před případnou _ChybaZapisu. Úspěšná větev jen vrátí None; nic fyzicky neukládá.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-84aa55d7706a9f01"></a>
### `_PadajiciDb.rollback`

**ID:** `SYMBOL-84aa55d7706a9f01` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:87`

```python
rollback(self)
```

Započte rollback a znepřístupní testové atributy.

**Vstupy, výsledek, účinky a meze:** Nejprve rollbacky+1 a stav.rollbacknuto=True, potom volitelná _ChybaZapisu. Atributy jsou tedy otrávené i když sám rollback skončí chybou.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-83adbc288268791d"></a>
### `_PadajiciDb.flush`

**ID:** `SYMBOL-83adbc288268791d` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:93`

```python
flush(self)
```

Poskytne prázdný kompatibilní flush.

**Vstupy, výsledek, účinky a meze:** Asynchronní no-op, bez validace nebo změny stavu.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-96a1af61817b5c74"></a>
### `_TokenRepo`

**ID:** `SYMBOL-96a1af61817b5c74` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:97`

```python
_TokenRepo()
```

Vrací jednu předanou náhradu tokenu.

**Vstupy, výsledek, účinky a meze:** Má rt; na rozdíl od druhého testového modulu zde nenapodobuje expiraci ani revokaci. Ověřuje pouze rovnost syntetického řetězce.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-a1ad3cb35304371c"></a>
### `_TokenRepo.__init__`

**ID:** `SYMBOL-a1ad3cb35304371c` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:98`

```python
__init__(self, rt)
```

Uloží tokenovou náhradu.

**Vstupy, výsledek, účinky a meze:** rt zachová přímo; nesnímkuje ani nekopíruje atributy.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-5f367520eee3f75d"></a>
### `_TokenRepo.get_valid`

**ID:** `SYMBOL-5f367520eee3f75d` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:101`

```python
get_valid(self, token)
```

Vrátí rt pouze pro známou syntetickou hodnotu.

**Vstupy, výsledek, účinky a meze:** Neznámý token vrací None. Tato implementace ignoruje expiraci a is_revoked, takže testy tohoto souboru samy nepokrývají tyto filtry.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-6da9b45c9c86b7f2"></a>
### `_UserRepo`

**ID:** `SYMBOL-6da9b45c9c86b7f2` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:107`

```python
_UserRepo()
```

Přenese již vytvořenou náhradu uživatele.

**Vstupy, výsledek, účinky a meze:** Jednoduchá schránka, bez skutečného hledání účtu.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-f465befef6373129"></a>
### `_UserRepo.__init__`

**ID:** `SYMBOL-f465befef6373129` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:108`

```python
__init__(self, user)
```

Uloží náhradu uživatele.

**Vstupy, výsledek, účinky a meze:** user se zachová přímo v atributu.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-c5394f40c3a068cc"></a>
### `_UserRepo.get_by_id`

**ID:** `SYMBOL-c5394f40c3a068cc` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:111`

```python
get_by_id(self, _id)
```

Vrátí uloženého uživatele bez posouzení ID.

**Vstupy, výsledek, účinky a meze:** _id ignoruje. Vlastnictví ani neexistující účet tento helper nepokrývá.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-af72c7fe0ffabe46"></a>
### `_sluzba`

**ID:** `SYMBOL-af72c7fe0ffabe46` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:115`

```python
_sluzba(*, commit_vyhodi=True, rollback_vyhodi=False)
```

Připraví službu a objekty pro zkoušku chyby po zápisu.

**Vstupy, výsledek, účinky a meze:** Vytvoří sdílený stav, UTC čas, původní expiraci+2h a created_at−30d; token i aktivní user jsou _OtravenyOrm. AuthService dostane falešnou DB a oba nahrazené repozitáře. Vrací službu,DB a samostatně uchované původní datum, které lze číst i po rollbacku.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-30aa678379e66800"></a>
### `_Log`

**ID:** `SYMBOL-30aa678379e66800` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:134`

```python
_Log()
```

Zachytí strukturované varování a běžné události.

**Vstupy, výsledek, účinky a meze:** Dva seznamy slouží assertům počtu, typu a nepřítomnosti hodnoty tokenu v argumentech. Nezastupuje skutečný backend logging pipeline.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-477f80275fd61ef2"></a>
### `_Log.__init__`

**ID:** `SYMBOL-477f80275fd61ef2` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:135`

```python
__init__(self)
```

Vytvoří prázdné seznamy událostí.

**Vstupy, výsledek, účinky a meze:** Varovani a info jsou nezávislé listy pro každý fixture.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-57ce52ecd2f7702f"></a>
### `_Log.warning`

**ID:** `SYMBOL-57ce52ecd2f7702f` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:139`

```python
warning(self, udalost, **kw)
```

Přidá varování s keyword údaji.

**Vstupy, výsledek, účinky a meze:** Uloží tuple udalost/kw; neformátuje ani neodesílá log.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-14646926660bdabe"></a>
### `_Log.info_`

**ID:** `SYMBOL-14646926660bdabe` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:142`

```python
info_(self, udalost, **kw)
```

Přidá běžnou logovou událost.

**Vstupy, výsledek, účinky a meze:** Stejný tuple jako warning do seznamu info; podtržítko odlišuje metodu od atributu seznamu.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-dfb585ee61ff60f1"></a>
### `log`

**ID:** `SYMBOL-dfb585ee61ff60f1` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:147`

```python
log(monkeypatch)
```

Nahradí logger služby testovým zachytávačem.

**Vstupy, výsledek, účinky a meze:** Fixture obdrží monkeypatch, vytvoří _Log a lokální adapter _L, nastaví auth_service_mod.logger a vrátí záznam. Pytest monkeypatch obnoví změnu po testu. Nespouští produkční logovací konfiguraci.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-bc0f5435a4259d6e"></a>
### `log._L`

**ID:** `SYMBOL-bc0f5435a4259d6e` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:150`

```python
_L()
```

Přizpůsobí rozhraní loggeru zachytávači fixture.

**Vstupy, výsledek, účinky a meze:** Vnořená třída uzavírá zaznam; warning/info přeposílá a ostatní chybějící jména vrací jako no-op. Může tím skrýt neočekávaný jiný logový call.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-a0a7929c64438771"></a>
### `log._L.warning`

**ID:** `SYMBOL-a0a7929c64438771` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:151`

```python
warning(self, udalost, **kw)
```

Přepošle varování do zachyceného seznamu.

**Vstupy, výsledek, účinky a meze:** udalost a kw předá zaznam.warning, vrací None.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-2211557be749918b"></a>
### `log._L.info`

**ID:** `SYMBOL-2211557be749918b` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:154`

```python
info(self, udalost, **kw)
```

Přepošle běžnou událost do zachyceného seznamu.

**Vstupy, výsledek, účinky a meze:** udalost a kw předá zaznam.info_, vrací None.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-1b83956d684d0732"></a>
### `log._L.__getattr__`

**ID:** `SYMBOL-1b83956d684d0732` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:157`

```python
__getattr__(self, _jmeno)
```

Vytvoří nečinnou náhradu jiného logového rozhraní.

**Vstupy, výsledek, účinky a meze:** Chybějící jméno ignoruje a vrátí lambda přijímající libovolné argumenty. Nevyhodí AttributeError.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-027e82a9f4d41a23"></a>
### `log._L.__getattr__.lambda#1`

**ID:** `SYMBOL-027e82a9f4d41a23` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:158`

```python
lambda *a, **k
```

Pohltí volání neznámé logové metody.

**Vstupy, výsledek, účinky a meze:** *a/**k ignoruje, vrací None a neukládá událost. Testy tak kontrolují pouze explicitní warning/info.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-85e066b5f1d82f92"></a>
### `test_commit_vyhodi_vrati_token_a_puvodni_platnost_2026_10_16`

**ID:** `SYMBOL-85e066b5f1d82f92` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:169`

```python
test_commit_vyhodi_vrati_token_a_puvodni_platnost_2026_10_16(log)
```

Ověří obnovení access při neúspěšném prodloužení.

**Vstupy, výsledek, účinky a meze:** Vyžaduje neprázdný access, původní expiraci, jeden commit a rollback, právě warning auth.refresh_platnost_neposunuta s user_id1 a bez syntetické hodnoty tokenu. Běžný log musí uvést refresh_platnost_posunuta=False. Otrávené objekty hlídají pozdější čtení; nejde o skutečné SQLAlchemy lazy load.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-5141e492642ed834"></a>
### `test_i_rollback_vyhodi_zadna_vyjimka_ven_2026_10_16`

**ID:** `SYMBOL-5141e492642ed834` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:189`

```python
test_i_rollback_vyhodi_zadna_vyjimka_ven_2026_10_16(log)
```

Ověří pokračování i při selhání samotného rollbacku.

**Vstupy, výsledek, účinky a meze:** _sluzba s rollback_vyhodi=True; refresh musí vrátit access a původní platnost, rollback volán jednou. Nezkouší obnovu skutečné session pro další požadavek.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-1d6b164290aa4788"></a>
### `test_bezna_cesta_beze_zmeny_posune_a_commitne_2026_10_16`

**ID:** `SYMBOL-1d6b164290aa4788` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:197`

```python
test_bezna_cesta_beze_zmeny_posune_a_commitne_2026_10_16(log)
```

Ověří úspěšný průchod při vypnuté chybě commitu.

**Vstupy, výsledek, účinky a meze:** Nová expirace přesáhne původní o29d, commit 1/rollback0, žádné varování. Neověřuje přesný počet sekund nové platnosti.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-f7bb3e605da39044"></a>
### `test_neplatny_token_dal_401_2026_10_16`

**ID:** `SYMBOL-f7bb3e605da39044` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:206`

```python
test_neplatny_token_dal_401_2026_10_16(log)
```

Ověří, že fallback nezpřístupní neznámý token.

**Vstupy, výsledek, účinky a meze:** Jiný syntetický token musí skončit HTTPException 401 a bez commitu. Falešný repository zde odmítá jen hodnotu, ne jiné stavy.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-c762488a30ef4c0e"></a>
### `_max_age`

**ID:** `SYMBOL-c762488a30ef4c0e` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:218`

```python
_max_age(set_cookie: str) -> int
```

Vybere číselnou dobu cookie pro srovnání se starou platností.

**Vstupy, výsledek, účinky a meze:** První středníkem oddělené Max-Age bez ohledu na velikost písmen převede int. Chybějící pole AssertionError, nečíselné ValueError. Není to dekódování všech cookies.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-d3f6cce2cfa473e1"></a>
### `test_router_commit_vyhodi_200_cookie_podle_stare_platnosti_2026_10_16`

**ID:** `SYMBOL-d3f6cce2cfa473e1` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:227`

```python
test_router_commit_vyhodi_200_cookie_podle_stare_platnosti_2026_10_16(log)
```

Ověří transportní odpověď při chybě uložení platnosti.

**Vstupy, výsledek, účinky a meze:** V lokálním FastAPI routeru nahradí službu scénářem chybného commitu a vypne refresh limit. ASGI request s cookie musí dát 200,access,původní přesné datum a nezměněnou hodnotu cookie. Max-Age odpovídá původní zbývající 2h s60s tolerancí, rollback 1. Nejde o běžící server, skutečný disk nebo proxy.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-4e977b2cd02b67fe"></a>
### `test_router_commit_vyhodi_200_cookie_podle_stare_platnosti_2026_10_16.lambda#1`

**ID:** `SYMBOL-4e977b2cd02b67fe` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:236`

```python
lambda
```

Dodá routeru řízeně selhávající službu.

**Vstupy, výsledek, účinky a meze:** Bez parametrů vrací zachycenou s pro dependency override; nevytváří další instanci.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-3bfe72bf7710206d"></a>
### `test_router_commit_vyhodi_200_cookie_podle_stare_platnosti_2026_10_16.lambda#2`

**ID:** `SYMBOL-3bfe72bf7710206d` · **Umístění:** `backend/tests/test_u9_f1_refresh_best_effort_2026_10_16.py:237`

```python
lambda
```

Vypne limitování refresh v tomto transportním testu.

**Vstupy, výsledek, účinky a meze:** Vrací None, takže test neprokazuje chování rate limitu při selhání commitu.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

## Modul `backend/tests/test_u9_refresh_db_2026_10_16.py`

<a id="symbol-3c463abbb2f4a793"></a>
### `_login`

**ID:** `SYMBOL-3c463abbb2f4a793` · **Umístění:** `backend/tests/test_u9_refresh_db_2026_10_16.py:22`

```python
_login(client: AsyncClient)
```

Přihlásí syntetický účet prostřednictvím předané testové aplikace.

**Vstupy, výsledek, účinky a meze:** Přijímá AsyncClient fixture, POST login s testovými údaji, vyžaduje 200 a vrací celou odpověď. Nemá vlastní tvorbu/úklid účtu; ty závisejí na conftest. Nesmí se směrovat do skutečné uživatelské instalace.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-e53cd1953e1694cf"></a>
### `test_refresh_posune_expires_at_v_db_2026_10_16`

**ID:** `SYMBOL-e53cd1953e1694cf` · **Umístění:** `backend/tests/test_u9_refresh_db_2026_10_16.py:32`

```python
test_refresh_posune_expires_at_v_db_2026_10_16(client: AsyncClient, test_user: User, db)
```

Ověří přetrvání nové platnosti přes databázové fixtury.

**Vstupy, výsledek, účinky a meze:** Po loginu vezme první refresh řádek daného uživatele, nastaví created_at−29d a expires_at+1h a commituje. POST refresh musí dát 200; db.refresh načte uložený stav, případný naive čas se považuje zaUTC. Požaduje více než 29d a shodu JSON expirace; další refresh musí také projít. Výběr prvního řádku předpokládá vhodně izolovaná data. Tento dokumentační běh test s jeho DB fixtures nespouštěl.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

<a id="symbol-f4373ca9d99eb24d"></a>
### `test_odhlaseni_dal_revokuje_2026_10_16`

**ID:** `SYMBOL-f4373ca9d99eb24d` · **Umístění:** `backend/tests/test_u9_refresh_db_2026_10_16.py:63`

```python
test_odhlaseni_dal_revokuje_2026_10_16(client: AsyncClient, test_user: User)
```

Ověří odmítnutí původní refresh cookie po odhlášení.

**Vstupy, výsledek, účinky a meze:** Po loginu uchová access i refresh, zavolá logout s Bearer a vyžaduje 200. Znovu nastaví starou cookie a refresh musí dát 401. Funkce závisí na testových DB fixtures a skutečném auth toku jejich aplikace; při dokumentaci staticky přezkoumána, nevykonána proti DB.

**Souvislosti:** [Vrstvy testů a jejich meze](../../vyvoj/testy-jidla-a-prihlaseni.md), [server přihlášení](../../technika/platnost-prihlaseni-server.md), [rychlé jídlo](../../technika/rychle-jidlo.md).

