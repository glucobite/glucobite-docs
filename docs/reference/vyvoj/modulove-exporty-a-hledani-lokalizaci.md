# Modulové exporty a nástroj pro hledání lokalizací

**Vlastník oblasti:** vývoj dohledu, backendu a mobilních lokalizací.  
**Stav ověření:** ruční četba celých tří uvedených současných modulů z 6. listopadu 2026; source-only, `NOT_EXECUTED`. Žádný import, CLI, ARB/JSON soubor, databáze nebo síť se neprovedly ani neotevřely.

[Reference](../README.md) · [Příručka dohledu](../../dohled/README.md) · [Jazyk reportu](../../technika/jazyk-reportu.md) · [Vývoj](../../vyvoj/README.md)

Reference sdružuje tři zbývající katalogové modulové hranice. První dvě vymezují importní a exportní rozhraní, třetí má vlastní vyhledávací algoritmus na úrovni modulu. Každá karta má samostatný kontrakt. Ve zdrojích není žádná vlastní definice funkce či třídy; to však u `l10n_find.py` neznamená nepřítomnost vlastního kódu. Reexportované objekty nejsou nově definované funkce nebo osobně přezkoumané modely.

| Zdroj | Současný rozsah | SHA-256 |
|---|---|---|
| `admin-dashboard/app/mock_data.py` | `1–16`, `474` bajtů | `2592b6bc15dcfa346201501822f8f83e5362839fc6cea1c30401892f167146a3` |
| `backend/models/__init__.py` | `1–164`, `9223` bajtů | `a30b99a642fe19ebcc9e7d9891e29e883939fcf791888c56b015998751838753` |
| `mobile/tool/l10n_find.py` | `1–34`, `1356` bajtů | `2b2c11d359cd60bd5149904e8d2e00934a928e14225baaf230f7c3269e3480ed` |

Docstringy a komentáře zůstaly neprůhledné. Odkryté řetězce jsou pouze jednotlivé softwarové názvy exportů, cesty prostředků, přepínač, schématové klíče a formát výpisu. Nečetly se hodnoty skutečných překladů, účtů, prostředí nebo tajemství ani implementace importovaných objektů.

<a id="local-pymodule-admin-dashboard-app-mock-data-py"></a>
## `admin-dashboard/app/mock_data.py`

**Existující klíč:** `LOCAL:PYMODULE:admin-dashboard/app/mock_data.py`. **Původní ukazatel:** `pracovni/registry/moduly-python.json` → `/7`.

**Účel a rozhraní.** Vlastní aktivní obsah importuje `DashboardApiClient` z `app.api_client` a uvádí jediný exportní název `DashboardApiClient` v `__all__`. Volající tak může použít tento importní bod. Soubor nedefinuje vlastní mock klient, generátor dat, funkci, třídu nebo instanci klienta; text docstringu a komentářů se nepoužil jako důkaz jiného chování.

**Vstupy a výstup.** Vstupem importní vazby je objekt zpřístupněný modulem `app.api_client`. Výstupem tohoto souboru je navázané jméno a seznam veřejných exportů. Rozhraní metod, konstruktor, návratové typy a případné datové či síťové operace importovaného klienta zůstávají mimo tuto kartu.

**Účinky, chyby a životní cyklus.** Import je na úrovni modulu; při případném načtení tedy může dojít k inicializaci nečteného importovaného modulu. V tomto vlastním těle není volání klienta, datový generátor, cache, úklid ani obsluha výjimky. Chyby importu nebo jiných účinků importované implementace zde nejsou zachycené. Žádný import nebo klient se při dokumentaci nevykonal.

<a id="local-pymodule-backend-models-init-py"></a>
## `backend/models/__init__.py`

**Existující klíč:** `LOCAL:PYMODULE:backend/models/__init__.py`. **Původní ukazatel:** `pracovni/registry/moduly-python.json` → `/208`.

**Účel a rozhraní.** Jde o společný importní bod balíčku `models`: přímo importuje uvedené objekty ze sousedních modulů a na konci přiřadí `__all__`. Vlastní definice modelu, funkce, konstruktorové tělo ani volání modelu zde nejsou. Následující seznam je přesné deklarované exportní rozhraní, nikoli klinický nebo datový význam jednotlivých modelů:

- `Base`, `User`, `RefreshToken`, `MealCategory`, `Meal`, `MealAlias`, `MealEvent`, `AuditLog`, `GlucoseReading`, `InsulinDose`.
- `PasswordResetToken`, `GarminConnection`, `GarminDailyData`, `HealthConnectDaily`, `HealthConnectHRReading`, `GarminRealtimeReading`, `IOBTimeline`, `MealResponse`, `MissedBolusEvent`, `ISFEstimate`.
- `ReportSnapshot`, `ReportToken`, `RescueEvent`, `UserRescueItem`, `UserProfile`, `InsulinPenSubtype`, `Hba1cReading`, `WeightReading`, `UserSupply`, `ConsentVersion`.
- `UserConsent`, `LabResult`, `MedicalDocument`, `TrainingSuppression`, `DatasetArtifact`, `OuraToken`, `OuraHeartrate`, `OuraDailyReadiness`, `OuraDailySleep`, `StudyInvite`.
- `HouseholdInvite`, `UserPenConfig`, `NotificationLog`, `GarminCiqAggState`, `SensorSession`, `AppEventLog`, `AppErrorLog`, `OAuthState`, `DeviceToken`, `GarminPairCode`.
- `GarminCiqSample`, `GarminActivity`, `DeviceMonitorHeartbeat`, `UserDataSource`, `SupplyOperationReceipt`, `BloodPressureReading`, `BolusSuggestion`, `DexcomConnection`, `LibreConnection`, `MealProtocol`.
- `ModelAShadowPrediction`, `PublicFood`, `UserAppSettings`, `IobParameterSet`, `UserIobSetting`, `IobNabehOdhad`, `UserProfileHistory`, `DonationIdentity`, `DonationSettings`, `DonationPackage`.

Každé z těchto `70` jmen má v přečteném vlastním souboru odpovídající explicitní importní vazbu. Například `Base` přichází z `models.base`, `StudyInvite` z `models.study_invite`, tři IOB názvy z `models.iob_parametry` a tři `Donation…` názvy z `models.donation`. Samotné importované implementace, schémata, tabulky, klinické parametry nebo právní význam souhlasů se nečetly. Názvy jsou zde pouze softwarové identifikátory rozhraní.

**Vstupy a výstup.** Soubor nepřijímá CLI argumenty. Vyžaduje dostupnost modulů a jmen uvedených v importech; poskytuje navázaná jména balíčku a seznam `__all__`. Nedefinuje vlastní validační nebo transformační algoritmus nad instancemi. Exportní seznam neprokazuje, které objekty skutečně používá běžící aplikace.

**Účinky a chyby.** Importy jsou přímé, sekvenční a leží před přiřazením `__all__`; nejde o líné načítání. Při chybě může načítání skončit ještě před dokončením seznamu a některé předchozí importované moduly už mohou být inicializované. Soubor nemá lokální `try/except`, fallback, zámek, rollback nebo úklid. Vlastní text nevolá DB ani nekonstruuje modely; inicializační účinky importovaných modulů se tímto omezeným čtením neschvalují.

**Platnost.** Současný soubor má `164` řádků a otisk `a30b99…`. Starší uložený deskriptor `/files/468` uváděl `150` řádků, `8599` bajtů a `c0c895…`; není bajtově shodným podkladem této karty. Přečten byl celý současný modul. Tento nový kontrakt importní hranice nepřipíná nový hash na staré významové karty modelů a neuzavírá jejich transitive review.

<a id="local-pymodule-mobile-tool-l10n-find-py"></a>
## `mobile/tool/l10n_find.py`

**Existující klíč:** `LOCAL:PYMODULE:mobile/tool/l10n_find.py`. **Původní ukazatel:** `pracovni/registry/moduly-python.json` → `/964`.

### Účel a spuštění

Nástroj hledá v českých lokalizačních textech a při shodě vypíše klíč, zdroj a českou i anglickou položku. Má vlastní top-level algoritmus, i když nemá definované funkce. Nemá ochranu `if __name__ == "__main__"`: při případném importu by také zpracoval `sys.argv`, otevřel zdrojové soubory a provedl výpisy. Tato dokumentace nic z toho neprovedla.

Ze `sys.argv` vynechá jméno programu. Pouze první argument `-s` zapne substring režim a odstraní se ze zbývajících argumentů. Zbytek spojí jednou mezerou do `q`; ostatní argumenty, včetně `-s` na pozdější pozici, jsou součástí dotazu. Není zde samostatný parser, nápověda nebo kontrola neprázdného dotazu.

| Režim | Přesné pravidlo shody |
|---|---|
| Bez úvodního `-s` | Česká hodnota `v` se musí rovnat `q`; porovnání je case-sensitive a klíč se neprohledává. |
| S úvodním `-s` | `q.lower()` se hledá v `v.lower()` nebo v `k.lower()`; první pravdivá část druhou přeskočí. |

Nepoužívá se strip, Unicode normalizace, `casefold`, regulární výraz ani přibližné hledání. Bez argumentů je dotaz prázdný: exact režim pak vybere jen prázdné české řetězce. Samotné `-s` vytvoří také prázdný dotaz, který v substring režimu odpovídá všem řádkům s řetězcovou českou hodnotou. To jsou ruční zdrojové kontrakty, `NOT_EXECUTED`.

### Zdrojové cesty a tvar vstupu

`HERE` je adresář skriptu podle absolutního `__file__`. `L10N` vzniká normalizací `HERE/../lib/l10n`, tedy pro toto umístění `mobile/lib/l10n`. Nástroj nejprve načte `app_cs.arb` a `app_en.arb` jako UTF-8 JSON. Žádný skutečný ARB ani JSON se při této četbě neotevřel.

Z české mapy vytváří řádky pro klíče nezačínající `@`; k české hodnotě připojí `en.get(k)` a označení zdroje `ARB`. Metadata s prefixem `@` tak v této první větvi vynechá. Přítomnost českého klíče nevyžaduje nalezení anglického protějšku.

Poté zpracuje lexikograficky seřazené cesty `HERE/l10n_batches/*.json`, tedy dávky pod `mobile/tool/l10n_batches`. Od každé očekává iterovatelné položky s povinným klíčem `key` a volitelnými poli `cs` a `en`; zdroj označí basename dávkového souboru. U dávek není stejný filtr `@` ani deduplikace vůči ARB nebo jiným dávkám. Pořadí výsledných řádků sleduje nejprve iteraci české mapy a potom pořadí souborů a položek dávek.

### Výstup a chybové větve

Při závěrečné iteraci přeskočí řádky, kde česká hodnota není `str`. U shody vypíše tři řádky: klíč se zdrojem v hranatých závorkách, českou hodnotu a anglickou hodnotu. Formátování samo nevaliduje typ anglické položky. Žádné výsledky nebo skutečné překladové hodnoty tato reference nevytváří ani necituje.

Načtení základních ARB, jejich dekódování a použití `cs.items()` či `en.get()` nejsou v lokálním catch. Chybějící soubor, vadný JSON nebo nečekaný tvar základních dat může ukončit celý nástroj. Typy importovaných knihoven a všechny možné výjimky se tu nově necertifikují.

Každá dávka má samostatný `except Exception`, který zahrnuje otevření, JSON načtení, iteraci i sestavení řádku. Při selhání vypíše diagnostiku na běžný stdout a pokračuje další dávkou. Pokud před chybou už některé řádky přidal, zůstanou v seznamu; neprovádí rollback celé dávky.

Závěrečné vyhledávání a tisk už leží mimo tento catch. Neřetězcový klíč z vadné dávky může například selhat při `k.lower()`, pokud jej substring větev skutečně potřebuje. Typ klíče tedy není předem všeobecně validovaný. Nástroj nemá deduplikaci, cache, zápisy dat nebo vlastní síťové volání. Soubory otevírá bez `with` či explicitního `close`; vlastní úklid nemá. Při běžném dokončení nezadává explicitní návratový kód; při nulovém počtu shod nevytiskne výsledkové řádky, ale případné dávkové diagnostiky už mohly vzniknout.

## Společné meze a identity

Všechny tři existující `LOCAL:PYMODULE:` klíče zůstávají modulovými katalogovými položkami, ne novými kanonickými ID nebo vlastními importovanými třídami. Úplná současná četba se vztahuje pouze ke třem uvedeným zdrojům. Importní rozhraní nemají vlastní funkční těla; top-level CLI má popsaný vlastní algoritmus a jeho kontrakt zůstává `NOT_EXECUTED`.

Komentáře, docstringy a skutečné datové hodnoty nebyly potřebné k této dokumentaci a nearchivují se. Případná přesná historická vazba prvního RAW capture na souborový otisk není tímto krokem doplněná. Neproběhl import, test, AST/parser, načtení modelových nebo klientských implementací, DB, HTTP, skutečných dat, prostředí či konfigurace. Odkazy v úvodu jsou orientační kontext, nikoli přijetí významů importovaných objektů.
