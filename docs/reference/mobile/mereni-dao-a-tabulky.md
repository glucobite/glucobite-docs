# Místní měření — úplná reference DAO a tabulek

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/profil-a-mereni.md) · [Technické souvislosti](../../technika/profil-a-mereni.md)

Úplný zdrojový výklad uvedených modulů k 9. říjnu 2026. Tři DAO a tři tabulky byly přečteny celé. 188 kontrol vykonalo skutečné původní SQL přes Drift na databázi v paměti. Podrobný výklad: [místní ukládání](../../technika/mereni-mistni-ulozeni.md).

## `mobile/lib/data/local/dao/blood_pressure_dao.dart` — celý modul

<a id="symbol-ff0c7794aaa1ab00"></a>

### `BloodPressureDao`

Identita `SYMBOL-ff0c7794aaa1ab00`.

```dart
class BloodPressureDao
```

Zajišťuje místní zápisy, vyhledání a synchronizační stav historie krevního tlaku. Každá instance používá předané AppDatabase a vlastní tabulku.

**Účinky, chyby a čas:** DAO neposílá síťové požadavky a samo neověřuje klinické meze ani identitu aktivního uživatele. Pořadí a stav ovlivňují profil, historii a SyncService.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-3ce627c41f092b41"></a>

### `BloodPressureDao.new`

Identita `SYMBOL-3ce627c41f092b41`.

```dart
BloodPressureDao(super.db)
```

Připojí DAO krevního tlaku k předané databázi přes konstruktor DatabaseAccessor.

**Účinky, chyby a čas:** Nevytváří měření, nezahajuje synchronizaci ani sám nevybírá uživatele. V ověření dostal pouze paměťovou databázi.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-21dac6ff0b4a1e61"></a>

### `BloodPressureDao.getByTimeRange`

Identita `SYMBOL-21dac6ff0b4a1e61`.

```dart
Future<List<BloodPressureRow>> getByTimeRange({
    required DateTime from,
    required DateTime to,
    int limit = 500,
  })
```

Vrátí nejvýše limit místních záznamů krevního tlaku s časem timestamp mezi from a to včetně. Výchozí limit je 500 a pořadí sestupné podle času.

**Účinky, chyby a čas:** Vylučuje jen syncStatus deleted; jiné hodnoty stavu zůstávají. Nemá podmínku userId ani druhé třídění při shodném čase. Nulový limit vrátí prázdno. Chybu databáze předá.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Trendová stránka výsledek dále řadí vzestupně.

<a id="symbol-3e49e2b57079f0ef"></a>

### `BloodPressureDao.getByTimeRange.@where:1`

Identita `SYMBOL-3e49e2b57079f0ef`.

```dart
(t)
```

Sestavuje SQL podmínku: stav není deleted, timestamp ≥ from a timestamp ≤ to.

**Účinky, chyby a čas:** Obě časové hranice jsou zahrnuté; obrácený interval nemá shodu. Žádný převod časového pásma ani filtr vlastníka do výrazu nepřidává.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-e741f23cd979cafa"></a>

### `BloodPressureDao.getByTimeRange.@callback:1`

Identita `SYMBOL-e741f23cd979cafa`.

```dart
(t)
```

Určuje ORDER BY timestamp DESC pro historii krevního tlaku.

**Účinky, chyby a čas:** Neagreguje stejně datované body a neurčuje pořadí podle localId. Limit se uplatní v SQL.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-738e83e2fccbfdb2"></a>

### `BloodPressureDao.insertReading`

Identita `SYMBOL-738e83e2fccbfdb2`.

```dart
Future<int> insertReading(BloodPressureTableCompanion entry)
```

Vloží předaný BloodPressureTableCompanion do místní tabulky a vrátí localId.

**Účinky, chyby a čas:** Používá obyčejný INSERT, nikoli upsert; klíč opakování sám nevyhledává. Povinné SQL sloupce kontroluje Drift/SQLite, nikoli lékařský význam hodnot. Chybu předá.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-fc0acde71a431992"></a>

### `BloodPressureDao.updateByLocalId`

Identita `SYMBOL-fc0acde71a431992`.

```dart
Future<int> updateByLocalId(int localId, BloodPressureTableCompanion data)
```

Zapíše přítomná pole companionu do řádku určeného localId a vrátí počet změněných řádků.

**Účinky, chyby a čas:** Nevynucuje pending_update ani nový updatedAtLocal: ty musí dodat volající. Value(null) lokálně vymaže nullable poznámku, nepřítomné pole se nezapisuje. Neexistující localId vrátí 0.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. To se liší od serverového PATCH, který null poznámku přeskakuje.

<a id="symbol-1e73faf404a5142a"></a>

### `BloodPressureDao.updateByLocalId.@where:1`

Identita `SYMBOL-1e73faf404a5142a`.

```dart
(t)
```

Vybere pro částečný zápis právě localId předaný volajícím.

**Účinky, chyby a čas:** Bez dalšího omezení stavu, serverId nebo userId; může měnit i místně smazaný řádek.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-8d41f02145668250"></a>

### `BloodPressureDao.potvrditOdeslaniPokudNezmeneno`

Identita `SYMBOL-8d41f02145668250`.

```dart
/// ⭐ NEW-MOB-02 (sourozenec léčby hypa, rozhodnutí 28. 9.): potvrzení
  /// odeslání (ACK po POST / PATCH) jako compare-and-set — vzor M19
  /// `InsulinDoseDao.markSyncedIfUnchanged` a
  /// `RescueEventDao.potvrditOdeslaniPokudNezmeneno`.
  ///
  /// Dřív se po odpovědi BEZPODMÍNEČNĚ zapsalo `synced` ⇒ oprava nebo
  /// smazání uložené během letu požadavku se nikdy neodeslaly (smazaný
  /// záznam se v historii vrátil). Teď: [serverId] jen tam, kde je `NULL`;
  /// `synced` jen při shodě stavu i obsahu se [snimek]; jinak čekající
  /// založení/úprava ⇒ `pending_update`, `deleted` zůstává (příště DELETE).
  /// ⛔ Neporovnává se `updatedAtLocal`. Vrací `true` = potvrzeno `synced`.
  Future<bool> potvrditOdeslaniPokudNezmeneno(
    BloodPressureRow snimek, {
    int? serverId,
  })
```

Potvrdí odpověď serveru pouze tehdy, pokud aktuální řádek stále odpovídá odeslanému snímku. Vrací true při změně na synced, jinak false.

**Účinky, chyby a čas:** V transakci případně doplní dosud null serverId. Pak porovná obsah a stav; při neshodě převede pending/pending_update s již známým serverId na pending_update. Deleted zachová. Pozdější ACK tak nezruší mezitím uloženou opravu nebo smazání.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Nejde o test skutečně běžících síťových požadavků.

<a id="symbol-b4210dfc7fdfe3a5"></a>

### `BloodPressureDao.potvrditOdeslaniPokudNezmeneno.@transaction:1`

Identita `SYMBOL-b4210dfc7fdfe3a5`.

```dart
()
```

Sdružuje propojení serverového ID, podmíněné potvrzení a případné ponechání čekající opravy do jedné lokální transakce.

**Účinky, chyby a čas:** ServerId doplňuje před porovnáním, ale existující nepřepíše. První úspěšný UPDATE vrací true; jinak provede ochranný UPDATE stavu a vrátí false. Chyba SQL se šíří a transakci řeší Drift.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-766b0f54089304f3"></a>

### `BloodPressureDao.potvrditOdeslaniPokudNezmeneno.@transaction:1.@where:1`

Identita `SYMBOL-766b0f54089304f3`.

```dart
(t)
```

Pro propojení odpovědi vybere localId snímku pouze se serverId IS NULL.

**Účinky, chyby a čas:** Přijaté ID nepřepíše jiné dříve připojené ID a neobnoví fyzicky odstraněný řádek.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-f089bdb12adc8942"></a>

### `BloodPressureDao.potvrditOdeslaniPokudNezmeneno.@transaction:1.@where:2`

Identita `SYMBOL-f089bdb12adc8942`.

```dart
(t)
```

Pro potvrzení synced používá přesný výraz _stejnyObsah aktuální tabulky a odeslaného snímku.

**Účinky, chyby a čas:** Samotná shoda localId nestačí. Neshodná poznámka, měření nebo stav nechá ACK nepotvrzené.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-16fbe3678a572281"></a>

### `BloodPressureDao.potvrditOdeslaniPokudNezmeneno.@transaction:1.@where:3`

Identita `SYMBOL-16fbe3678a572281`.

```dart
(t)
```

Po neúspěšném potvrzení vybere localId s nenulovým serverId a stavem pending nebo pending_update.

**Účinky, chyby a čas:** Takový řádek přejde na pending_update. Řádek bez serverového ID, deleted, synced či jiné stavy tento opravný zápis nemění.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-2d9a529b1a1a3416"></a>

### `BloodPressureDao._stejnyObsah`

Identita `SYMBOL-2d9a529b1a1a3416`.

```dart
/// Řádek pořád nese TENTÝŽ stav a obsah jako odeslaný snímek (NEW-MOB-02).
  static Expression<bool> _stejnyObsah($BloodPressureTableTable t, BloodPressureRow s)
```

Sestavuje shodu localId, syncStatus, timestamp a polí systolic, diastolic, pulse, arm, position a note s odeslaným snímkem.

**Účinky, chyby a čas:** Jde o rovnost SQL hodnot, nikoli toleranci čísel. Nullable pole používají _shodne. updatedAtLocal, createdAtLocal, userId, serverId a idempotencyKey do porovnání nevstupují.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Test záměrně změnil metadata a potvrzení stále uspělo; skutečné oddělení účtů zajišťuje vyšší vrstva.

<a id="symbol-0f6b88494a005e46"></a>

### `BloodPressureDao._shodne`

Identita `SYMBOL-0f6b88494a005e46`.

```dart
static Expression<bool> _shodne<D extends Object>(
    Expression<D> sloupec,
    D? hodnota,
  )
```

Pro null hodnotu použije sloupec IS NULL, pro nenulovou hodnotu sloupec = hodnota.

**Účinky, chyby a čas:** Předejde tříhodnotové SQL nepravdě při porovnání null rovností. Používá se pro poznámku a volitelný puls, paži a polohu.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-0158f9439f79307f"></a>

### `BloodPressureDao.markDeleted`

Identita `SYMBOL-0158f9439f79307f`.

```dart
Future<int> markDeleted(int localId)
```

Označí řádek podle localId stavem deleted a nastaví updatedAtLocal na DateTime.now().

**Účinky, chyby a čas:** Řádek fyzicky zůstává k odeslání smazání; historie a getLatest jej odfiltrují. Neznámé localId vrátí 0, opakování na existujícím řádku opět zapíše stav a čas. Server se zde nevolá.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-f7bcde2aed9005b5"></a>

### `BloodPressureDao.markDeleted.@where:1`

Identita `SYMBOL-f7bcde2aed9005b5`.

```dart
(t)
```

Pro označení čekajícího smazání porovná localId s požadovaným identifikátorem.

**Účinky, chyby a čas:** Neomezuje původní stav; funguje i na již deleted řádku.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-333a073baa86f53d"></a>

### `BloodPressureDao.findByServerId`

Identita `SYMBOL-333a073baa86f53d`.

```dart
Future<BloodPressureRow?> findByServerId(int serverId)
```

Vyhledá nejvýše jeden místní bod podle serverId a vrátí row nebo null.

**Účinky, chyby a čas:** Zahrnuje i deleted. Neřadí a nerozlišuje uživatele; pokud jsou duplicity serverId, není slíben výběr konkrétního řádku.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-6748d55a996b4ee6"></a>

### `BloodPressureDao.findByServerId.@where:1`

Identita `SYMBOL-6748d55a996b4ee6`.

```dart
(t)
```

Filtruje serverId rovností s požadovaným číslem.

**Účinky, chyby a čas:** Sloupec je nullable; null řádky tomuto nenulovému ID neodpovídají. Stav deleted se nevylučuje.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-afe6e5c6abe7ab3a"></a>

### `BloodPressureDao.getPending`

Identita `SYMBOL-afe6e5c6abe7ab3a`.

```dart
Future<List<BloodPressureRow>> getPending()
```

Vrátí nejvýše 100 bodů krevního tlaku ve stavech pending, pending_update nebo deleted.

**Účinky, chyby a čas:** Dotaz nemá ORDER BY, filtr userId ani podmínku známého serverId. Jde o dávku pro synchronizaci, nikoli chronologickou historii nebo záruku kompletního vyprázdnění fronty.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-8c0ecaf2b0c56728"></a>

### `BloodPressureDao.getPending.@where:1`

Identita `SYMBOL-8c0ecaf2b0c56728`.

```dart
(t)
```

Sestaví členství syncStatus v trojici pending, pending_update, deleted.

**Účinky, chyby a čas:** Synced a libovolné jiné texty vyřadí; deleted bez serverId stále zařadí. Další zacházení určuje SyncService.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-9ce0c993f7ec6838"></a>

### `BloodPressureDao.hardDelete`

Identita `SYMBOL-9ce0c993f7ec6838`.

```dart
Future<int> hardDelete(int localId)
```

Fyzicky odstraní místní řádek podle localId a vrátí počet smazaných řádků.

**Účinky, chyby a čas:** Nevytváří tombstone ani požadavek na server. Opakované volání na již odstraněné ID vrátí 0. Použití vyžaduje správné okolní rozhodnutí synchronizace.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-bf1d38d46734a6b0"></a>

### `BloodPressureDao.hardDelete.@where:1`

Identita `SYMBOL-bf1d38d46734a6b0`.

```dart
(t)
```

Vybere řádek localId pro fyzické DELETE.

**Účinky, chyby a čas:** Původní stav ani přítomnost serverId jej nechrání.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-ed0a2eee99f4626e"></a>

### `BloodPressureDao.findByIdempotencyKey`

Identita `SYMBOL-ed0a2eee99f4626e`.

```dart
/// Najdi řádek dle idempotency_key (fallback, když serverId ještě není
  /// navázané — např. push proběhl, ale odpověď nedorazila).
  Future<BloodPressureRow?> findByIdempotencyKey(String key)
```

Vrátí nejvýše jeden bod podle klíče opakování, případně null. Pomáhá spárovat záznam, když se ztratila odpověď prvního POST.

**Účinky, chyby a čas:** Zahrnuje deleted; nemá pořadí ani kontrolu vlastníka. Tabulka sama unikátnost klíče nevynucuje, proto duplicity nemají definovaný výběr.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-37947ef9c766bcf1"></a>

### `BloodPressureDao.findByIdempotencyKey.@where:1`

Identita `SYMBOL-37947ef9c766bcf1`.

```dart
(t)
```

Porovná idempotencyKey s předaným textem.

**Účinky, chyby a čas:** Žádné trimování, generování UUID ani normalizace klíče; provádí pouze SQL rovnost.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-74e8aa177e67611f"></a>

### `BloodPressureDao.linkServerId`

Identita `SYMBOL-74e8aa177e67611f`.

```dart
/// Naváž serverId na existující lokální řádek. syncStatus NEMĚNÍ (pending
  /// edit/delete musí dál doputovat na server).
  Future<int> linkServerId({required int localId, required int serverId})
```

Zapíše serverId k danému localId bez změny syncStatus.

**Účinky, chyby a čas:** Na rozdíl od propojení uvnitř ACK nevyžaduje původní null a může existující serverId přepsat. Zachová místní editaci/smazání i updatedAtLocal.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-7b34c8a2a785ec7f"></a>

### `BloodPressureDao.linkServerId.@where:1`

Identita `SYMBOL-7b34c8a2a785ec7f`.

```dart
(t)
```

Vybere localId, ke kterému má být připojen serverový identifikátor.

**Účinky, chyby a čas:** Nekontroluje současné serverId ani syncStatus; tuto odpovědnost nese volající.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-c4873173a248a608"></a>

### `BloodPressureDao.hardDeleteByServerId`

Identita `SYMBOL-c4873173a248a608`.

```dart
Future<int> hardDeleteByServerId(int serverId)
```

Fyzicky odstraní všechny místní řádky se zadaným serverId a vrátí počet.

**Účinky, chyby a čas:** Používá se při uplatnění serverového smazání. Opakované uplatnění vrátí 0, duplicity stejného ID odstraní všechny. Místní čekající stav tuto operaci sám neblokuje.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-69cb7337434becb4"></a>

### `BloodPressureDao.hardDeleteByServerId.@where:1`

Identita `SYMBOL-69cb7337434becb4`.

```dart
(t)
```

Sestaví podmínku serverId = požadované ID pro DELETE.

**Účinky, chyby a čas:** Nemá LIMIT 1 ani filtr stavu, na rozdíl od vyhledávací metody může zasáhnout více duplicit.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-92d06578f7eb1010"></a>

### `BloodPressureDao.hardDeleteByIdempotencyKey`

Identita `SYMBOL-92d06578f7eb1010`.

```dart
Future<int> hardDeleteByIdempotencyKey(String key)
```

Fyzicky odstraní všechny body se stejným klíčem opakování a vrátí počet.

**Účinky, chyby a čas:** Umožňuje uplatnit smazání i před známým serverId. Opakování je idempotentní na úrovni výsledného stavu; neodesílá nic na server.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-98d2eb66205845d6"></a>

### `BloodPressureDao.hardDeleteByIdempotencyKey.@where:1`

Identita `SYMBOL-98d2eb66205845d6`.

```dart
(t)
```

Vybere pro DELETE všechny shody idempotencyKey.

**Účinky, chyby a čas:** Nevybírá jen první řádek a nešetří pending stav. Test dvou duplicit smazal oba.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-aff34b7184c2bf36"></a>

### `BloodPressureDao.getLatest`

Identita `SYMBOL-aff34b7184c2bf36`.

```dart
/// Get latest reading (for notification text).
  Future<BloodPressureRow?> getLatest()
```

Vrátí nejnovější nesmazaný místní bod krevního tlaku podle timestamp, případně null.

**Účinky, chyby a čas:** Vylučuje jen deleted, řadí sestupně a omezuje na 1. Při shodném čase není druhé kritérium. HbA1c/váha naplňují profil, tlak může dodat poslední hodnotu pro další zobrazení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-6e97da2c7e2a4c35"></a>

### `BloodPressureDao.getLatest.@where:1`

Identita `SYMBOL-6e97da2c7e2a4c35`.

```dart
(t)
```

Vyřadí syncStatus deleted z výběru posledního bodu.

**Účinky, chyby a čas:** Pending i pending_update zůstávají: profil může ukázat dosud neodeslanou místní hodnotu.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-5061bd06749de5cf"></a>

### `BloodPressureDao.getLatest.@callback:1`

Identita `SYMBOL-5061bd06749de5cf`.

```dart
(t)
```

Určí sestupné pořadí timestamp před LIMIT 1.

**Účinky, chyby a čas:** Čas místní editace updatedAtLocal ani serverId neurčuje nejnovější měření.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

## `mobile/lib/data/local/dao/hba1c_dao.dart` — celý modul

<a id="symbol-7bd401382b110fc0"></a>

### `Hba1cDao`

Identita `SYMBOL-7bd401382b110fc0`.

```dart
class Hba1cDao
```

Zajišťuje místní zápisy, vyhledání a synchronizační stav historie HbA1c. Každá instance používá předané AppDatabase a vlastní tabulku.

**Účinky, chyby a čas:** DAO neposílá síťové požadavky a samo neověřuje klinické meze ani identitu aktivního uživatele. Pořadí a stav ovlivňují profil, historii a SyncService.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-993bbe4cb1c6ca5c"></a>

### `Hba1cDao.new`

Identita `SYMBOL-993bbe4cb1c6ca5c`.

```dart
Hba1cDao(super.db)
```

Připojí DAO HbA1c k předané databázi přes konstruktor DatabaseAccessor.

**Účinky, chyby a čas:** Nevytváří měření, nezahajuje synchronizaci ani sám nevybírá uživatele. V ověření dostal pouze paměťovou databázi.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-0e7e72d347698000"></a>

### `Hba1cDao.getByTimeRange`

Identita `SYMBOL-0e7e72d347698000`.

```dart
Future<List<Hba1cRow>> getByTimeRange({
    required DateTime from,
    required DateTime to,
    int limit = 500,
  })
```

Vrátí nejvýše limit místních záznamů HbA1c s časem measuredAt mezi from a to včetně. Výchozí limit je 500 a pořadí sestupné podle času.

**Účinky, chyby a čas:** Vylučuje jen syncStatus deleted; jiné hodnoty stavu zůstávají. Nemá podmínku userId ani druhé třídění při shodném čase. Nulový limit vrátí prázdno. Chybu databáze předá.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Trendová stránka výsledek dále řadí vzestupně.

<a id="symbol-28eefa336e02a11f"></a>

### `Hba1cDao.getByTimeRange.@where:1`

Identita `SYMBOL-28eefa336e02a11f`.

```dart
(t)
```

Sestavuje SQL podmínku: stav není deleted, measuredAt ≥ from a measuredAt ≤ to.

**Účinky, chyby a čas:** Obě časové hranice jsou zahrnuté; obrácený interval nemá shodu. Žádný převod časového pásma ani filtr vlastníka do výrazu nepřidává.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-d17d53ae71eec4a1"></a>

### `Hba1cDao.getByTimeRange.@callback:1`

Identita `SYMBOL-d17d53ae71eec4a1`.

```dart
(t)
```

Určuje ORDER BY measuredAt DESC pro historii HbA1c.

**Účinky, chyby a čas:** Neagreguje stejně datované body a neurčuje pořadí podle localId. Limit se uplatní v SQL.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-02593540d35d3f8c"></a>

### `Hba1cDao.insertReading`

Identita `SYMBOL-02593540d35d3f8c`.

```dart
Future<int> insertReading(Hba1cTableCompanion entry)
```

Vloží předaný Hba1cTableCompanion do místní tabulky a vrátí localId.

**Účinky, chyby a čas:** Používá obyčejný INSERT, nikoli upsert; klíč opakování sám nevyhledává. Povinné SQL sloupce kontroluje Drift/SQLite, nikoli lékařský význam hodnot. Chybu předá.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-63e4fcf872df21f8"></a>

### `Hba1cDao.updateByLocalId`

Identita `SYMBOL-63e4fcf872df21f8`.

```dart
Future<int> updateByLocalId(int localId, Hba1cTableCompanion data)
```

Zapíše přítomná pole companionu do řádku určeného localId a vrátí počet změněných řádků.

**Účinky, chyby a čas:** Nevynucuje pending_update ani nový updatedAtLocal: ty musí dodat volající. Value(null) lokálně vymaže nullable poznámku, nepřítomné pole se nezapisuje. Neexistující localId vrátí 0.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. To se liší od serverového PATCH, který null poznámku přeskakuje.

<a id="symbol-c79ab4b3b91a840c"></a>

### `Hba1cDao.updateByLocalId.@where:1`

Identita `SYMBOL-c79ab4b3b91a840c`.

```dart
(t)
```

Vybere pro částečný zápis právě localId předaný volajícím.

**Účinky, chyby a čas:** Bez dalšího omezení stavu, serverId nebo userId; může měnit i místně smazaný řádek.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-c62ac7f56f65122a"></a>

### `Hba1cDao.potvrditOdeslaniPokudNezmeneno`

Identita `SYMBOL-c62ac7f56f65122a`.

```dart
/// ⭐ NEW-MOB-02 (sourozenec léčby hypa, rozhodnutí 28. 9.): potvrzení
  /// odeslání (ACK po POST / PATCH) jako compare-and-set — vzor M19
  /// `InsulinDoseDao.markSyncedIfUnchanged` a
  /// `RescueEventDao.potvrditOdeslaniPokudNezmeneno`.
  ///
  /// Dřív se po odpovědi BEZPODMÍNEČNĚ zapsalo `synced` ⇒ oprava nebo
  /// smazání uložené během letu požadavku se nikdy neodeslaly (smazaný
  /// záznam se v historii vrátil). Teď: [serverId] jen tam, kde je `NULL`;
  /// `synced` jen při shodě stavu i obsahu se [snimek]; jinak čekající
  /// založení/úprava ⇒ `pending_update`, `deleted` zůstává (příště DELETE).
  /// ⛔ Neporovnává se `updatedAtLocal`. Vrací `true` = potvrzeno `synced`.
  Future<bool> potvrditOdeslaniPokudNezmeneno(
    Hba1cRow snimek, {
    int? serverId,
  })
```

Potvrdí odpověď serveru pouze tehdy, pokud aktuální řádek stále odpovídá odeslanému snímku. Vrací true při změně na synced, jinak false.

**Účinky, chyby a čas:** V transakci případně doplní dosud null serverId. Pak porovná obsah a stav; při neshodě převede pending/pending_update s již známým serverId na pending_update. Deleted zachová. Pozdější ACK tak nezruší mezitím uloženou opravu nebo smazání.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Nejde o test skutečně běžících síťových požadavků.

<a id="symbol-b504de82851311a7"></a>

### `Hba1cDao.potvrditOdeslaniPokudNezmeneno.@transaction:1`

Identita `SYMBOL-b504de82851311a7`.

```dart
()
```

Sdružuje propojení serverového ID, podmíněné potvrzení a případné ponechání čekající opravy do jedné lokální transakce.

**Účinky, chyby a čas:** ServerId doplňuje před porovnáním, ale existující nepřepíše. První úspěšný UPDATE vrací true; jinak provede ochranný UPDATE stavu a vrátí false. Chyba SQL se šíří a transakci řeší Drift.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-ca6becfa68d0e085"></a>

### `Hba1cDao.potvrditOdeslaniPokudNezmeneno.@transaction:1.@where:1`

Identita `SYMBOL-ca6becfa68d0e085`.

```dart
(t)
```

Pro propojení odpovědi vybere localId snímku pouze se serverId IS NULL.

**Účinky, chyby a čas:** Přijaté ID nepřepíše jiné dříve připojené ID a neobnoví fyzicky odstraněný řádek.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-8eeae15e5cbb64da"></a>

### `Hba1cDao.potvrditOdeslaniPokudNezmeneno.@transaction:1.@where:2`

Identita `SYMBOL-8eeae15e5cbb64da`.

```dart
(t)
```

Pro potvrzení synced používá přesný výraz _stejnyObsah aktuální tabulky a odeslaného snímku.

**Účinky, chyby a čas:** Samotná shoda localId nestačí. Neshodná poznámka, měření nebo stav nechá ACK nepotvrzené.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-d61fdfce8802758e"></a>

### `Hba1cDao.potvrditOdeslaniPokudNezmeneno.@transaction:1.@where:3`

Identita `SYMBOL-d61fdfce8802758e`.

```dart
(t)
```

Po neúspěšném potvrzení vybere localId s nenulovým serverId a stavem pending nebo pending_update.

**Účinky, chyby a čas:** Takový řádek přejde na pending_update. Řádek bez serverového ID, deleted, synced či jiné stavy tento opravný zápis nemění.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-59beaeb29bedb595"></a>

### `Hba1cDao._stejnyObsah`

Identita `SYMBOL-59beaeb29bedb595`.

```dart
/// Řádek pořád nese TENTÝŽ stav a obsah jako odeslaný snímek (NEW-MOB-02).
  static Expression<bool> _stejnyObsah($Hba1cTableTable t, Hba1cRow s)
```

Sestavuje shodu localId, syncStatus, measuredAt a polí value a note s odeslaným snímkem.

**Účinky, chyby a čas:** Jde o rovnost SQL hodnot, nikoli toleranci čísel. Nullable pole používají _shodne. updatedAtLocal, createdAtLocal, userId, serverId a idempotencyKey do porovnání nevstupují.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Test záměrně změnil metadata a potvrzení stále uspělo; skutečné oddělení účtů zajišťuje vyšší vrstva.

<a id="symbol-a7d8f725a66b4513"></a>

### `Hba1cDao._shodne`

Identita `SYMBOL-a7d8f725a66b4513`.

```dart
static Expression<bool> _shodne<D extends Object>(
    Expression<D> sloupec,
    D? hodnota,
  )
```

Pro null hodnotu použije sloupec IS NULL, pro nenulovou hodnotu sloupec = hodnota.

**Účinky, chyby a čas:** Předejde tříhodnotové SQL nepravdě při porovnání null rovností. Používá se pro poznámku.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-7b5e6351ee27a12a"></a>

### `Hba1cDao.markDeleted`

Identita `SYMBOL-7b5e6351ee27a12a`.

```dart
Future<int> markDeleted(int localId)
```

Označí řádek podle localId stavem deleted a nastaví updatedAtLocal na DateTime.now().

**Účinky, chyby a čas:** Řádek fyzicky zůstává k odeslání smazání; historie a getLatest jej odfiltrují. Neznámé localId vrátí 0, opakování na existujícím řádku opět zapíše stav a čas. Server se zde nevolá.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-51f8e7bb0ddd1a8b"></a>

### `Hba1cDao.markDeleted.@where:1`

Identita `SYMBOL-51f8e7bb0ddd1a8b`.

```dart
(t)
```

Pro označení čekajícího smazání porovná localId s požadovaným identifikátorem.

**Účinky, chyby a čas:** Neomezuje původní stav; funguje i na již deleted řádku.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-a99813eedb26659e"></a>

### `Hba1cDao.findByServerId`

Identita `SYMBOL-a99813eedb26659e`.

```dart
Future<Hba1cRow?> findByServerId(int serverId)
```

Vyhledá nejvýše jeden místní bod podle serverId a vrátí row nebo null.

**Účinky, chyby a čas:** Zahrnuje i deleted. Neřadí a nerozlišuje uživatele; pokud jsou duplicity serverId, není slíben výběr konkrétního řádku.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-79806b4f738e54d0"></a>

### `Hba1cDao.findByServerId.@where:1`

Identita `SYMBOL-79806b4f738e54d0`.

```dart
(t)
```

Filtruje serverId rovností s požadovaným číslem.

**Účinky, chyby a čas:** Sloupec je nullable; null řádky tomuto nenulovému ID neodpovídají. Stav deleted se nevylučuje.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-0477cc9d784e2f47"></a>

### `Hba1cDao.getPending`

Identita `SYMBOL-0477cc9d784e2f47`.

```dart
Future<List<Hba1cRow>> getPending()
```

Vrátí nejvýše 100 bodů HbA1c ve stavech pending, pending_update nebo deleted.

**Účinky, chyby a čas:** Dotaz nemá ORDER BY, filtr userId ani podmínku známého serverId. Jde o dávku pro synchronizaci, nikoli chronologickou historii nebo záruku kompletního vyprázdnění fronty.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-38fd5a5521739f5f"></a>

### `Hba1cDao.getPending.@where:1`

Identita `SYMBOL-38fd5a5521739f5f`.

```dart
(t)
```

Sestaví členství syncStatus v trojici pending, pending_update, deleted.

**Účinky, chyby a čas:** Synced a libovolné jiné texty vyřadí; deleted bez serverId stále zařadí. Další zacházení určuje SyncService.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-881346cf7ac1a2ab"></a>

### `Hba1cDao.hardDelete`

Identita `SYMBOL-881346cf7ac1a2ab`.

```dart
Future<int> hardDelete(int localId)
```

Fyzicky odstraní místní řádek podle localId a vrátí počet smazaných řádků.

**Účinky, chyby a čas:** Nevytváří tombstone ani požadavek na server. Opakované volání na již odstraněné ID vrátí 0. Použití vyžaduje správné okolní rozhodnutí synchronizace.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-1021f18de07f174a"></a>

### `Hba1cDao.hardDelete.@where:1`

Identita `SYMBOL-1021f18de07f174a`.

```dart
(t)
```

Vybere řádek localId pro fyzické DELETE.

**Účinky, chyby a čas:** Původní stav ani přítomnost serverId jej nechrání.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-018acadb8947a492"></a>

### `Hba1cDao.findByIdempotencyKey`

Identita `SYMBOL-018acadb8947a492`.

```dart
Future<Hba1cRow?> findByIdempotencyKey(String key)
```

Vrátí nejvýše jeden bod podle klíče opakování, případně null. Pomáhá spárovat záznam, když se ztratila odpověď prvního POST.

**Účinky, chyby a čas:** Zahrnuje deleted; nemá pořadí ani kontrolu vlastníka. Tabulka sama unikátnost klíče nevynucuje, proto duplicity nemají definovaný výběr.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-5b58a6480508afe3"></a>

### `Hba1cDao.findByIdempotencyKey.@where:1`

Identita `SYMBOL-5b58a6480508afe3`.

```dart
(t)
```

Porovná idempotencyKey s předaným textem.

**Účinky, chyby a čas:** Žádné trimování, generování UUID ani normalizace klíče; provádí pouze SQL rovnost.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-4c9c33ad0427dbee"></a>

### `Hba1cDao.linkServerId`

Identita `SYMBOL-4c9c33ad0427dbee`.

```dart
Future<int> linkServerId({required int localId, required int serverId})
```

Zapíše serverId k danému localId bez změny syncStatus.

**Účinky, chyby a čas:** Na rozdíl od propojení uvnitř ACK nevyžaduje původní null a může existující serverId přepsat. Zachová místní editaci/smazání i updatedAtLocal.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-b928217ecebf101f"></a>

### `Hba1cDao.linkServerId.@where:1`

Identita `SYMBOL-b928217ecebf101f`.

```dart
(t)
```

Vybere localId, ke kterému má být připojen serverový identifikátor.

**Účinky, chyby a čas:** Nekontroluje současné serverId ani syncStatus; tuto odpovědnost nese volající.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-3c071e067312be28"></a>

### `Hba1cDao.hardDeleteByServerId`

Identita `SYMBOL-3c071e067312be28`.

```dart
Future<int> hardDeleteByServerId(int serverId)
```

Fyzicky odstraní všechny místní řádky se zadaným serverId a vrátí počet.

**Účinky, chyby a čas:** Používá se při uplatnění serverového smazání. Opakované uplatnění vrátí 0, duplicity stejného ID odstraní všechny. Místní čekající stav tuto operaci sám neblokuje.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-c0dcaaa0e231be05"></a>

### `Hba1cDao.hardDeleteByServerId.@where:1`

Identita `SYMBOL-c0dcaaa0e231be05`.

```dart
(t)
```

Sestaví podmínku serverId = požadované ID pro DELETE.

**Účinky, chyby a čas:** Nemá LIMIT 1 ani filtr stavu, na rozdíl od vyhledávací metody může zasáhnout více duplicit.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-597f2cf9098f220f"></a>

### `Hba1cDao.hardDeleteByIdempotencyKey`

Identita `SYMBOL-597f2cf9098f220f`.

```dart
Future<int> hardDeleteByIdempotencyKey(String key)
```

Fyzicky odstraní všechny body se stejným klíčem opakování a vrátí počet.

**Účinky, chyby a čas:** Umožňuje uplatnit smazání i před známým serverId. Opakování je idempotentní na úrovni výsledného stavu; neodesílá nic na server.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-064d4bf81e4284db"></a>

### `Hba1cDao.hardDeleteByIdempotencyKey.@where:1`

Identita `SYMBOL-064d4bf81e4284db`.

```dart
(t)
```

Vybere pro DELETE všechny shody idempotencyKey.

**Účinky, chyby a čas:** Nevybírá jen první řádek a nešetří pending stav. Test dvou duplicit smazal oba.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-2d0be0c0b134bab0"></a>

### `Hba1cDao.getLatest`

Identita `SYMBOL-2d0be0c0b134bab0`.

```dart
/// Get latest reading (for profile initial value).
  Future<Hba1cRow?> getLatest()
```

Vrátí nejnovější nesmazaný místní bod HbA1c podle measuredAt, případně null.

**Účinky, chyby a čas:** Vylučuje jen deleted, řadí sestupně a omezuje na 1. Při shodném čase není druhé kritérium. HbA1c/váha naplňují profil, tlak může dodat poslední hodnotu pro další zobrazení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-03092d6267c62103"></a>

### `Hba1cDao.getLatest.@where:1`

Identita `SYMBOL-03092d6267c62103`.

```dart
(t)
```

Vyřadí syncStatus deleted z výběru posledního bodu.

**Účinky, chyby a čas:** Pending i pending_update zůstávají: profil může ukázat dosud neodeslanou místní hodnotu.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-6624056a6a81d000"></a>

### `Hba1cDao.getLatest.@callback:1`

Identita `SYMBOL-6624056a6a81d000`.

```dart
(t)
```

Určí sestupné pořadí measuredAt před LIMIT 1.

**Účinky, chyby a čas:** Čas místní editace updatedAtLocal ani serverId neurčuje nejnovější měření.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

## `mobile/lib/data/local/dao/weight_dao.dart` — celý modul

<a id="symbol-be00f0e65e82d1dc"></a>

### `WeightDao`

Identita `SYMBOL-be00f0e65e82d1dc`.

```dart
class WeightDao
```

Zajišťuje místní zápisy, vyhledání a synchronizační stav historie váhy. Každá instance používá předané AppDatabase a vlastní tabulku.

**Účinky, chyby a čas:** DAO neposílá síťové požadavky a samo neověřuje klinické meze ani identitu aktivního uživatele. Pořadí a stav ovlivňují profil, historii a SyncService.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-efeca7c4aa70c9a4"></a>

### `WeightDao.new`

Identita `SYMBOL-efeca7c4aa70c9a4`.

```dart
WeightDao(super.db)
```

Připojí DAO váhy k předané databázi přes konstruktor DatabaseAccessor.

**Účinky, chyby a čas:** Nevytváří měření, nezahajuje synchronizaci ani sám nevybírá uživatele. V ověření dostal pouze paměťovou databázi.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-c86a4bae88529ce4"></a>

### `WeightDao.getByTimeRange`

Identita `SYMBOL-c86a4bae88529ce4`.

```dart
Future<List<WeightRow>> getByTimeRange({
    required DateTime from,
    required DateTime to,
    int limit = 500,
  })
```

Vrátí nejvýše limit místních záznamů váhy s časem measuredAt mezi from a to včetně. Výchozí limit je 500 a pořadí sestupné podle času.

**Účinky, chyby a čas:** Vylučuje jen syncStatus deleted; jiné hodnoty stavu zůstávají. Nemá podmínku userId ani druhé třídění při shodném čase. Nulový limit vrátí prázdno. Chybu databáze předá.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Trendová stránka výsledek dále řadí vzestupně.

<a id="symbol-ca921c25432fbd02"></a>

### `WeightDao.getByTimeRange.@where:1`

Identita `SYMBOL-ca921c25432fbd02`.

```dart
(t)
```

Sestavuje SQL podmínku: stav není deleted, measuredAt ≥ from a measuredAt ≤ to.

**Účinky, chyby a čas:** Obě časové hranice jsou zahrnuté; obrácený interval nemá shodu. Žádný převod časového pásma ani filtr vlastníka do výrazu nepřidává.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-f27abd19fca4b896"></a>

### `WeightDao.getByTimeRange.@callback:1`

Identita `SYMBOL-f27abd19fca4b896`.

```dart
(t)
```

Určuje ORDER BY measuredAt DESC pro historii váhy.

**Účinky, chyby a čas:** Neagreguje stejně datované body a neurčuje pořadí podle localId. Limit se uplatní v SQL.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-f99e069cfc664a60"></a>

### `WeightDao.insertReading`

Identita `SYMBOL-f99e069cfc664a60`.

```dart
Future<int> insertReading(WeightTableCompanion entry)
```

Vloží předaný WeightTableCompanion do místní tabulky a vrátí localId.

**Účinky, chyby a čas:** Používá obyčejný INSERT, nikoli upsert; klíč opakování sám nevyhledává. Povinné SQL sloupce kontroluje Drift/SQLite, nikoli lékařský význam hodnot. Chybu předá.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-1479fe172b2997e5"></a>

### `WeightDao.updateByLocalId`

Identita `SYMBOL-1479fe172b2997e5`.

```dart
Future<int> updateByLocalId(int localId, WeightTableCompanion data)
```

Zapíše přítomná pole companionu do řádku určeného localId a vrátí počet změněných řádků.

**Účinky, chyby a čas:** Nevynucuje pending_update ani nový updatedAtLocal: ty musí dodat volající. Value(null) lokálně vymaže nullable poznámku, nepřítomné pole se nezapisuje. Neexistující localId vrátí 0.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. To se liší od serverového PATCH, který null poznámku přeskakuje.

<a id="symbol-bda62dedf64280a5"></a>

### `WeightDao.updateByLocalId.@where:1`

Identita `SYMBOL-bda62dedf64280a5`.

```dart
(t)
```

Vybere pro částečný zápis právě localId předaný volajícím.

**Účinky, chyby a čas:** Bez dalšího omezení stavu, serverId nebo userId; může měnit i místně smazaný řádek.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-2320f38c741c2a8f"></a>

### `WeightDao.potvrditOdeslaniPokudNezmeneno`

Identita `SYMBOL-2320f38c741c2a8f`.

```dart
/// ⭐ NEW-MOB-02 (sourozenec léčby hypa, rozhodnutí 28. 9.): potvrzení
  /// odeslání (ACK po POST / PATCH) jako compare-and-set — vzor M19
  /// `InsulinDoseDao.markSyncedIfUnchanged` a
  /// `RescueEventDao.potvrditOdeslaniPokudNezmeneno`.
  ///
  /// Dřív se po odpovědi BEZPODMÍNEČNĚ zapsalo `synced` ⇒ oprava nebo
  /// smazání uložené během letu požadavku se nikdy neodeslaly (smazaný
  /// záznam se v historii vrátil). Teď: [serverId] jen tam, kde je `NULL`;
  /// `synced` jen při shodě stavu i obsahu se [snimek]; jinak čekající
  /// založení/úprava ⇒ `pending_update`, `deleted` zůstává (příště DELETE).
  /// ⛔ Neporovnává se `updatedAtLocal`. Vrací `true` = potvrzeno `synced`.
  Future<bool> potvrditOdeslaniPokudNezmeneno(
    WeightRow snimek, {
    int? serverId,
  })
```

Potvrdí odpověď serveru pouze tehdy, pokud aktuální řádek stále odpovídá odeslanému snímku. Vrací true při změně na synced, jinak false.

**Účinky, chyby a čas:** V transakci případně doplní dosud null serverId. Pak porovná obsah a stav; při neshodě převede pending/pending_update s již známým serverId na pending_update. Deleted zachová. Pozdější ACK tak nezruší mezitím uloženou opravu nebo smazání.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Nejde o test skutečně běžících síťových požadavků.

<a id="symbol-2d70c72882f1086e"></a>

### `WeightDao.potvrditOdeslaniPokudNezmeneno.@transaction:1`

Identita `SYMBOL-2d70c72882f1086e`.

```dart
()
```

Sdružuje propojení serverového ID, podmíněné potvrzení a případné ponechání čekající opravy do jedné lokální transakce.

**Účinky, chyby a čas:** ServerId doplňuje před porovnáním, ale existující nepřepíše. První úspěšný UPDATE vrací true; jinak provede ochranný UPDATE stavu a vrátí false. Chyba SQL se šíří a transakci řeší Drift.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-9020f5e76afbb64a"></a>

### `WeightDao.potvrditOdeslaniPokudNezmeneno.@transaction:1.@where:1`

Identita `SYMBOL-9020f5e76afbb64a`.

```dart
(t)
```

Pro propojení odpovědi vybere localId snímku pouze se serverId IS NULL.

**Účinky, chyby a čas:** Přijaté ID nepřepíše jiné dříve připojené ID a neobnoví fyzicky odstraněný řádek.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-799175de5000eca7"></a>

### `WeightDao.potvrditOdeslaniPokudNezmeneno.@transaction:1.@where:2`

Identita `SYMBOL-799175de5000eca7`.

```dart
(t)
```

Pro potvrzení synced používá přesný výraz _stejnyObsah aktuální tabulky a odeslaného snímku.

**Účinky, chyby a čas:** Samotná shoda localId nestačí. Neshodná poznámka, měření nebo stav nechá ACK nepotvrzené.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-9d01fb57e7950b2e"></a>

### `WeightDao.potvrditOdeslaniPokudNezmeneno.@transaction:1.@where:3`

Identita `SYMBOL-9d01fb57e7950b2e`.

```dart
(t)
```

Po neúspěšném potvrzení vybere localId s nenulovým serverId a stavem pending nebo pending_update.

**Účinky, chyby a čas:** Takový řádek přejde na pending_update. Řádek bez serverového ID, deleted, synced či jiné stavy tento opravný zápis nemění.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-a6d96ab152e21b59"></a>

### `WeightDao._stejnyObsah`

Identita `SYMBOL-a6d96ab152e21b59`.

```dart
/// Řádek pořád nese TENTÝŽ stav a obsah jako odeslaný snímek (NEW-MOB-02).
  static Expression<bool> _stejnyObsah($WeightTableTable t, WeightRow s)
```

Sestavuje shodu localId, syncStatus, measuredAt a polí value a note s odeslaným snímkem.

**Účinky, chyby a čas:** Jde o rovnost SQL hodnot, nikoli toleranci čísel. Nullable pole používají _shodne. updatedAtLocal, createdAtLocal, userId, serverId a idempotencyKey do porovnání nevstupují.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Test záměrně změnil metadata a potvrzení stále uspělo; skutečné oddělení účtů zajišťuje vyšší vrstva.

<a id="symbol-a56925cc05c25fc1"></a>

### `WeightDao._shodne`

Identita `SYMBOL-a56925cc05c25fc1`.

```dart
static Expression<bool> _shodne<D extends Object>(
    Expression<D> sloupec,
    D? hodnota,
  )
```

Pro null hodnotu použije sloupec IS NULL, pro nenulovou hodnotu sloupec = hodnota.

**Účinky, chyby a čas:** Předejde tříhodnotové SQL nepravdě při porovnání null rovností. Používá se pro poznámku.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-69d00823a58a0c16"></a>

### `WeightDao.markDeleted`

Identita `SYMBOL-69d00823a58a0c16`.

```dart
Future<int> markDeleted(int localId)
```

Označí řádek podle localId stavem deleted a nastaví updatedAtLocal na DateTime.now().

**Účinky, chyby a čas:** Řádek fyzicky zůstává k odeslání smazání; historie a getLatest jej odfiltrují. Neznámé localId vrátí 0, opakování na existujícím řádku opět zapíše stav a čas. Server se zde nevolá.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-a1d5be8d9c5fdb88"></a>

### `WeightDao.markDeleted.@where:1`

Identita `SYMBOL-a1d5be8d9c5fdb88`.

```dart
(t)
```

Pro označení čekajícího smazání porovná localId s požadovaným identifikátorem.

**Účinky, chyby a čas:** Neomezuje původní stav; funguje i na již deleted řádku.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-49f0e8b63be1ad76"></a>

### `WeightDao.findByServerId`

Identita `SYMBOL-49f0e8b63be1ad76`.

```dart
Future<WeightRow?> findByServerId(int serverId)
```

Vyhledá nejvýše jeden místní bod podle serverId a vrátí row nebo null.

**Účinky, chyby a čas:** Zahrnuje i deleted. Neřadí a nerozlišuje uživatele; pokud jsou duplicity serverId, není slíben výběr konkrétního řádku.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-4b58cf17fbb137c2"></a>

### `WeightDao.findByServerId.@where:1`

Identita `SYMBOL-4b58cf17fbb137c2`.

```dart
(t)
```

Filtruje serverId rovností s požadovaným číslem.

**Účinky, chyby a čas:** Sloupec je nullable; null řádky tomuto nenulovému ID neodpovídají. Stav deleted se nevylučuje.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-4d831639c5852d20"></a>

### `WeightDao.getPending`

Identita `SYMBOL-4d831639c5852d20`.

```dart
Future<List<WeightRow>> getPending()
```

Vrátí nejvýše 100 bodů váhy ve stavech pending, pending_update nebo deleted.

**Účinky, chyby a čas:** Dotaz nemá ORDER BY, filtr userId ani podmínku známého serverId. Jde o dávku pro synchronizaci, nikoli chronologickou historii nebo záruku kompletního vyprázdnění fronty.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-56acda38fedf4e0d"></a>

### `WeightDao.getPending.@where:1`

Identita `SYMBOL-56acda38fedf4e0d`.

```dart
(t)
```

Sestaví členství syncStatus v trojici pending, pending_update, deleted.

**Účinky, chyby a čas:** Synced a libovolné jiné texty vyřadí; deleted bez serverId stále zařadí. Další zacházení určuje SyncService.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-4ad1283f8125595c"></a>

### `WeightDao.hardDelete`

Identita `SYMBOL-4ad1283f8125595c`.

```dart
Future<int> hardDelete(int localId)
```

Fyzicky odstraní místní řádek podle localId a vrátí počet smazaných řádků.

**Účinky, chyby a čas:** Nevytváří tombstone ani požadavek na server. Opakované volání na již odstraněné ID vrátí 0. Použití vyžaduje správné okolní rozhodnutí synchronizace.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-404ee16f735f25aa"></a>

### `WeightDao.hardDelete.@where:1`

Identita `SYMBOL-404ee16f735f25aa`.

```dart
(t)
```

Vybere řádek localId pro fyzické DELETE.

**Účinky, chyby a čas:** Původní stav ani přítomnost serverId jej nechrání.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-773e19dac9c9385b"></a>

### `WeightDao.findByIdempotencyKey`

Identita `SYMBOL-773e19dac9c9385b`.

```dart
Future<WeightRow?> findByIdempotencyKey(String key)
```

Vrátí nejvýše jeden bod podle klíče opakování, případně null. Pomáhá spárovat záznam, když se ztratila odpověď prvního POST.

**Účinky, chyby a čas:** Zahrnuje deleted; nemá pořadí ani kontrolu vlastníka. Tabulka sama unikátnost klíče nevynucuje, proto duplicity nemají definovaný výběr.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-d2c3d6d1735c2db0"></a>

### `WeightDao.findByIdempotencyKey.@where:1`

Identita `SYMBOL-d2c3d6d1735c2db0`.

```dart
(t)
```

Porovná idempotencyKey s předaným textem.

**Účinky, chyby a čas:** Žádné trimování, generování UUID ani normalizace klíče; provádí pouze SQL rovnost.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-fa65f77b8e8fc377"></a>

### `WeightDao.linkServerId`

Identita `SYMBOL-fa65f77b8e8fc377`.

```dart
Future<int> linkServerId({required int localId, required int serverId})
```

Zapíše serverId k danému localId bez změny syncStatus.

**Účinky, chyby a čas:** Na rozdíl od propojení uvnitř ACK nevyžaduje původní null a může existující serverId přepsat. Zachová místní editaci/smazání i updatedAtLocal.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-ae8cdafcde069a95"></a>

### `WeightDao.linkServerId.@where:1`

Identita `SYMBOL-ae8cdafcde069a95`.

```dart
(t)
```

Vybere localId, ke kterému má být připojen serverový identifikátor.

**Účinky, chyby a čas:** Nekontroluje současné serverId ani syncStatus; tuto odpovědnost nese volající.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-a10b567ab4edb331"></a>

### `WeightDao.hardDeleteByServerId`

Identita `SYMBOL-a10b567ab4edb331`.

```dart
Future<int> hardDeleteByServerId(int serverId)
```

Fyzicky odstraní všechny místní řádky se zadaným serverId a vrátí počet.

**Účinky, chyby a čas:** Používá se při uplatnění serverového smazání. Opakované uplatnění vrátí 0, duplicity stejného ID odstraní všechny. Místní čekající stav tuto operaci sám neblokuje.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-5de6b1703bb8e228"></a>

### `WeightDao.hardDeleteByServerId.@where:1`

Identita `SYMBOL-5de6b1703bb8e228`.

```dart
(t)
```

Sestaví podmínku serverId = požadované ID pro DELETE.

**Účinky, chyby a čas:** Nemá LIMIT 1 ani filtr stavu, na rozdíl od vyhledávací metody může zasáhnout více duplicit.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-19d4fc8680753cd5"></a>

### `WeightDao.hardDeleteByIdempotencyKey`

Identita `SYMBOL-19d4fc8680753cd5`.

```dart
Future<int> hardDeleteByIdempotencyKey(String key)
```

Fyzicky odstraní všechny body se stejným klíčem opakování a vrátí počet.

**Účinky, chyby a čas:** Umožňuje uplatnit smazání i před známým serverId. Opakování je idempotentní na úrovni výsledného stavu; neodesílá nic na server.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-2f6b1e7d279c8ff0"></a>

### `WeightDao.hardDeleteByIdempotencyKey.@where:1`

Identita `SYMBOL-2f6b1e7d279c8ff0`.

```dart
(t)
```

Vybere pro DELETE všechny shody idempotencyKey.

**Účinky, chyby a čas:** Nevybírá jen první řádek a nešetří pending stav. Test dvou duplicit smazal oba.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-ff6e03747920043d"></a>

### `WeightDao.getLatest`

Identita `SYMBOL-ff6e03747920043d`.

```dart
/// Get latest reading (for profile initial value).
  Future<WeightRow?> getLatest()
```

Vrátí nejnovější nesmazaný místní bod váhy podle measuredAt, případně null.

**Účinky, chyby a čas:** Vylučuje jen deleted, řadí sestupně a omezuje na 1. Při shodném čase není druhé kritérium. HbA1c/váha naplňují profil, tlak může dodat poslední hodnotu pro další zobrazení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-03541b4bb98ef5e1"></a>

### `WeightDao.getLatest.@where:1`

Identita `SYMBOL-03541b4bb98ef5e1`.

```dart
(t)
```

Vyřadí syncStatus deleted z výběru posledního bodu.

**Účinky, chyby a čas:** Pending i pending_update zůstávají: profil může ukázat dosud neodeslanou místní hodnotu.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-6fd183b4c55b3caa"></a>

### `WeightDao.getLatest.@callback:1`

Identita `SYMBOL-6fd183b4c55b3caa`.

```dart
(t)
```

Určí sestupné pořadí measuredAt před LIMIT 1.

**Účinky, chyby a čas:** Čas místní editace updatedAtLocal ani serverId neurčuje nejnovější měření.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

## `mobile/lib/data/local/tables/blood_pressure_table.dart` — celý modul

<a id="symbol-e0c5ef3e64565635"></a>

### `BloodPressureTable`

Identita `SYMBOL-e0c5ef3e64565635`.

```dart
class BloodPressureTable
```

Definuje místní tabulku historie krevního tlaku a pojmenování datové třídy BloodPressureRow.

**Účinky, chyby a čas:** Obsahuje oddělené localId/serverId, uživatele, čas, vlastní měření, poznámku, klíč opakování a stav synchronizace. Nemá isDeleted; deleted je stav čekajícího odeslání. Nejde o serverovou tabulku se stejným názvem.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-bc6ecb1ae76b2e3d"></a>

### `BloodPressureTable.tableName`

Identita `SYMBOL-bc6ecb1ae76b2e3d`.

```dart
@override
  String get tableName
```

Pevný SQL název blood_pressure_readings. Umožňuje DAO a migracím pracovat se stejnou tabulkou.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-eae32a5d59fc1ce3"></a>

### `BloodPressureTable.localId`

Identita `SYMBOL-eae32a5d59fc1ce3`.

```dart
IntColumn get localId
```

Celočíselný automaticky rostoucí primární klíč místního řádku. Není to ID backendu.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-c45d9b67a4caa3e6"></a>

### `BloodPressureTable.serverId`

Identita `SYMBOL-c45d9b67a4caa3e6`.

```dart
IntColumn get serverId
```

Volitelné celočíselné ID backendu. Před přijetím serverového potvrzení může být null; tabulka zde nemá jeho UNIQUE omezení.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-987b32f34304616f"></a>

### `BloodPressureTable.userId`

Identita `SYMBOL-987b32f34304616f`.

```dart
IntColumn get userId
```

Povinné celočíselné ID uživatele. Tyto DAO metody podle něj nefiltrují; není zde deklarovaný cizí klíč na místní tabulku účtů.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-22184ae9aa123b64"></a>

### `BloodPressureTable.timestamp`

Identita `SYMBOL-22184ae9aa123b64`.

```dart
DateTimeColumn get timestamp
```

Povinný čas měření tlaku; používá se pro interval, pořadí a kontrolu obsahu při ACK.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-8bfd1401f12aad6a"></a>

### `BloodPressureTable.systolic`

Identita `SYMBOL-8bfd1401f12aad6a`.

```dart
IntColumn get systolic
```

Povinný celočíselný systolický tlak v mmHg. Tato tabulka nemá CHECK rozsahu ani vztahu k diastolickému tlaku.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-9e9e3c45456d0daa"></a>

### `BloodPressureTable.diastolic`

Identita `SYMBOL-9e9e3c45456d0daa`.

```dart
IntColumn get diastolic
```

Povinný celočíselný diastolický tlak v mmHg. Párovou validaci zajišťují vyšší vrstvy, nikoli toto schéma.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-0bbe86e1308b3c8b"></a>

### `BloodPressureTable.pulse`

Identita `SYMBOL-0bbe86e1308b3c8b`.

```dart
IntColumn get pulse
```

Volitelný celočíselný puls za minutu; null znamená nezadaný údaj. Tabulka nemá medicínský rozsah.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-8515e9388a9420b0"></a>

### `BloodPressureTable.arm`

Identita `SYMBOL-8515e9388a9420b0`.

```dart
TextColumn get arm
```

Volitelný text označení paže; bez enumu nebo délkového omezení v tomto getteru.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-2f4d8f92261abe5d"></a>

### `BloodPressureTable.position`

Identita `SYMBOL-2f4d8f92261abe5d`.

```dart
TextColumn get position
```

Volitelný text polohy při měření; bez místního výčtu povolených hodnot.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-e95d7f9af70ac21a"></a>

### `BloodPressureTable.note`

Identita `SYMBOL-e95d7f9af70ac21a`.

```dart
TextColumn get note
```

Volitelná textová poznámka; schéma zde nestanovuje limit 500 znaků. Explicitní lokální Value(null) ji může vymazat.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-f68b40b15d52fd2f"></a>

### `BloodPressureTable.idempotencyKey`

Identita `SYMBOL-f68b40b15d52fd2f`.

```dart
TextColumn get idempotencyKey
```

Povinný textový klíč opakování. Getter nepřidává UNIQUE, generátor UUID, prázdnostní kontrolu ani délkový limit.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-fdbd34609ea2952d"></a>

### `BloodPressureTable.syncStatus`

Identita `SYMBOL-fdbd34609ea2952d`.

```dart
TextColumn get syncStatus
```

Povinný text stavu s výchozí hodnotou pending. Není omezen SQL enumem; význam pending/pending_update/deleted/synced dávají volající.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-41c5a7c1934eb4bd"></a>

### `BloodPressureTable.createdAtLocal`

Identita `SYMBOL-41c5a7c1934eb4bd`.

```dart
DateTimeColumn get createdAtLocal
```

Povinný místní čas založení. Nemá databázový default now; musí ho dodat volající.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-c20f826dde0b6b84"></a>

### `BloodPressureTable.updatedAtLocal`

Identita `SYMBOL-c20f826dde0b6b84`.

```dart
DateTimeColumn get updatedAtLocal
```

Povinný čas místní změny. Nemá automatický trigger; markDeleted ho mění, obyčejný update/link/ACK jej sám neobnovuje.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

## `mobile/lib/data/local/tables/hba1c_table.dart` — celý modul

<a id="symbol-7cac551acf6cc01a"></a>

### `Hba1cTable`

Identita `SYMBOL-7cac551acf6cc01a`.

```dart
class Hba1cTable
```

Definuje místní tabulku historie HbA1c a pojmenování datové třídy Hba1cRow.

**Účinky, chyby a čas:** Obsahuje oddělené localId/serverId, uživatele, čas, vlastní měření, poznámku, klíč opakování a stav synchronizace. Nemá isDeleted; deleted je stav čekajícího odeslání. Nejde o serverovou tabulku se stejným názvem.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-ef4c9e57713de288"></a>

### `Hba1cTable.tableName`

Identita `SYMBOL-ef4c9e57713de288`.

```dart
@override
  String get tableName
```

Pevný SQL název hba1c_readings. Umožňuje DAO a migracím pracovat se stejnou tabulkou.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-77f7c8ffd33cf64c"></a>

### `Hba1cTable.localId`

Identita `SYMBOL-77f7c8ffd33cf64c`.

```dart
IntColumn get localId
```

Celočíselný automaticky rostoucí primární klíč místního řádku. Není to ID backendu.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-067bc7a0e28c7d4c"></a>

### `Hba1cTable.serverId`

Identita `SYMBOL-067bc7a0e28c7d4c`.

```dart
IntColumn get serverId
```

Volitelné celočíselné ID backendu. Před přijetím serverového potvrzení může být null; tabulka zde nemá jeho UNIQUE omezení.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-5507d7d4c7eb56de"></a>

### `Hba1cTable.userId`

Identita `SYMBOL-5507d7d4c7eb56de`.

```dart
IntColumn get userId
```

Povinné celočíselné ID uživatele. Tyto DAO metody podle něj nefiltrují; není zde deklarovaný cizí klíč na místní tabulku účtů.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-daf58cda5d4e25a7"></a>

### `Hba1cTable.measuredAt`

Identita `SYMBOL-daf58cda5d4e25a7`.

```dart
DateTimeColumn get measuredAt
```

Povinný čas měření HbA1c; používá se pro interval, pořadí a kontrolu obsahu při ACK.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-261238b521e19b8e"></a>

### `Hba1cTable.value`

Identita `SYMBOL-261238b521e19b8e`.

```dart
RealColumn get value
```

Povinné reálné číslo v jednotce % HbA1c. Komentář uvádí rozsah 3–20 %, ale SQL CHECK v getteru chybí.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-d62e2b591f115e2f"></a>

### `Hba1cTable.note`

Identita `SYMBOL-d62e2b591f115e2f`.

```dart
TextColumn get note
```

Volitelná textová poznámka; schéma zde nestanovuje limit 500 znaků. Explicitní lokální Value(null) ji může vymazat.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-ff68c58d092aec67"></a>

### `Hba1cTable.idempotencyKey`

Identita `SYMBOL-ff68c58d092aec67`.

```dart
TextColumn get idempotencyKey
```

Povinný textový klíč opakování. Getter nepřidává UNIQUE, generátor UUID, prázdnostní kontrolu ani délkový limit.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-f94c547c0ee87d27"></a>

### `Hba1cTable.syncStatus`

Identita `SYMBOL-f94c547c0ee87d27`.

```dart
TextColumn get syncStatus
```

Povinný text stavu s výchozí hodnotou pending. Není omezen SQL enumem; význam pending/pending_update/deleted/synced dávají volající.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-34678b05c07edd51"></a>

### `Hba1cTable.createdAtLocal`

Identita `SYMBOL-34678b05c07edd51`.

```dart
DateTimeColumn get createdAtLocal
```

Povinný místní čas založení. Nemá databázový default now; musí ho dodat volající.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-623deb7506ba7f42"></a>

### `Hba1cTable.updatedAtLocal`

Identita `SYMBOL-623deb7506ba7f42`.

```dart
DateTimeColumn get updatedAtLocal
```

Povinný čas místní změny. Nemá automatický trigger; markDeleted ho mění, obyčejný update/link/ACK jej sám neobnovuje.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

## `mobile/lib/data/local/tables/weight_table.dart` — celý modul

<a id="symbol-1c8496112b2168b6"></a>

### `WeightTable`

Identita `SYMBOL-1c8496112b2168b6`.

```dart
class WeightTable
```

Definuje místní tabulku historie váhy a pojmenování datové třídy WeightRow.

**Účinky, chyby a čas:** Obsahuje oddělené localId/serverId, uživatele, čas, vlastní měření, poznámku, klíč opakování a stav synchronizace. Nemá isDeleted; deleted je stav čekajícího odeslání. Nejde o serverovou tabulku se stejným názvem.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu.

<a id="symbol-ca697819c13972b1"></a>

### `WeightTable.tableName`

Identita `SYMBOL-ca697819c13972b1`.

```dart
@override
  String get tableName
```

Pevný SQL název weight_readings. Umožňuje DAO a migracím pracovat se stejnou tabulkou.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-9a1f100a5e8a00c8"></a>

### `WeightTable.localId`

Identita `SYMBOL-9a1f100a5e8a00c8`.

```dart
IntColumn get localId
```

Celočíselný automaticky rostoucí primární klíč místního řádku. Není to ID backendu.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-26825bb49214653d"></a>

### `WeightTable.serverId`

Identita `SYMBOL-26825bb49214653d`.

```dart
IntColumn get serverId
```

Volitelné celočíselné ID backendu. Před přijetím serverového potvrzení může být null; tabulka zde nemá jeho UNIQUE omezení.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-04acc1b0c5fdb607"></a>

### `WeightTable.userId`

Identita `SYMBOL-04acc1b0c5fdb607`.

```dart
IntColumn get userId
```

Povinné celočíselné ID uživatele. Tyto DAO metody podle něj nefiltrují; není zde deklarovaný cizí klíč na místní tabulku účtů.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-3b6ad59c7a7a1c1b"></a>

### `WeightTable.measuredAt`

Identita `SYMBOL-3b6ad59c7a7a1c1b`.

```dart
DateTimeColumn get measuredAt
```

Povinný čas měření váhy; používá se pro interval, pořadí a kontrolu obsahu při ACK.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-be537c1da12f9606"></a>

### `WeightTable.value`

Identita `SYMBOL-be537c1da12f9606`.

```dart
RealColumn get value
```

Povinné reálné číslo v jednotce kg. Komentář uvádí rozsah 20–300 kg, ale SQL CHECK v getteru chybí.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-5f3a8fcea6bf29b2"></a>

### `WeightTable.note`

Identita `SYMBOL-5f3a8fcea6bf29b2`.

```dart
TextColumn get note
```

Volitelná textová poznámka; schéma zde nestanovuje limit 500 znaků. Explicitní lokální Value(null) ji může vymazat.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-25c72b681d4ace66"></a>

### `WeightTable.idempotencyKey`

Identita `SYMBOL-25c72b681d4ace66`.

```dart
TextColumn get idempotencyKey
```

Povinný textový klíč opakování. Getter nepřidává UNIQUE, generátor UUID, prázdnostní kontrolu ani délkový limit.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-9bdf0c031bc4f689"></a>

### `WeightTable.syncStatus`

Identita `SYMBOL-9bdf0c031bc4f689`.

```dart
TextColumn get syncStatus
```

Povinný text stavu s výchozí hodnotou pending. Není omezen SQL enumem; význam pending/pending_update/deleted/synced dávají volající.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-9b5015015cf73f2e"></a>

### `WeightTable.createdAtLocal`

Identita `SYMBOL-9b5015015cf73f2e`.

```dart
DateTimeColumn get createdAtLocal
```

Povinný místní čas založení. Nemá databázový default now; musí ho dodat volající.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.

<a id="symbol-b67ef0e143066191"></a>

### `WeightTable.updatedAtLocal`

Identita `SYMBOL-b67ef0e143066191`.

```dart
DateTimeColumn get updatedAtLocal
```

Povinný čas místní změny. Nemá automatický trigger; markDeleted ho mění, obyčejný update/link/ACK jej sám neobnovuje.

**Účinky, chyby a čas:** Getter deklaruje sloupec/schéma pro Drift; sám nevkládá měření, neposílá data ani neprovádí klinickou validaci. Nullability, výchozí hodnoty a účinky viz technická kapitola místního uložení.

**Návaznosti a ověření:** Původní metoda a její SQL byly vykonány na Drift/SQLite v paměti v dokumentačním ověření se 188 kontrolami pro tři typy měření. Bez skutečného účtu, databáze aplikace, sítě nebo telefonu. Původní deklarace i generated mapování byly převzaty; migrace a šifrování aplikace se nespouštěly.
