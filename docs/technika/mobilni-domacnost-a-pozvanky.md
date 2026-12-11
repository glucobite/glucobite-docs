# Mobilní tok domácnosti a pozvánek

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/domacnost-a-pozvanky.md) · [Reference](../reference/mobile/domacnost-a-pozvanky.md) · [Registrace a chyby](registrace-reset-hlasky.md)

Současný mobil skládá tok z deep-link adaptéru, veřejné registrační routy, serverového module hintu, účtové role, tří API volání a stránky správce. Název domácnosti je organizační; čtený tok nepřidává cross-account čtení zdravotních dat.

## Příchozí URI

Android manifest registruje scheme `glucobite` a host `register`. `cestaZOdkazuPozvanky` porovnává scheme/host bez ohledu na velikost, ale názvy query parametrů čte přesně jako `invite_code` a `server`. Jednotlivé hodnoty trimuje, zahodí prázdné nebo delší než 256 znaků a sestaví interní `/register` pouze z povolených parametrů.

Za běhu `PrichoziOdkazObserver.didPushRouteInformation` zavolá `AppRouter.router.go` a vrátí `true`. Při studeném startu top-level redirect volá `vyzvednoutPocatecniCestu`; příznak spotřebování se nastaví před čtením a tato cesta se vrací nanejvýš jednou. Observer je registrován v `main` před `runApp` a zůstává po dobu procesu.

<a id="symbol-e9b379c68e41fcd4"></a>
### `main.@runZonedGuarded:1.@callback:1`

**ID:** `SYMBOL-e9b379c68e41fcd4` · **Umístění:** `mobile/lib/main.dart:305`

```dart
(String cesta)
```

Předá přeloženou runtime cestu observeru do routeru.

- **Vstupy:** Řetězec interní cesty, který předal `PrichoziOdkazObserver`.
- **Výstup:** `void`.
- **Postup:** Zavolá `AppRouter.router.go(cesta)`.
- **Účinky:** Změní aktuální navigaci aplikace.
- **Chyby a meze:** Neověřuje přihlášení, cílový server ani kód a nezachytává výjimku routeru; tyto hranice řeší navazující route a formulář.
- **Volající:** `PrichoziOdkazObserver` zaregistrovaný v `main`.
- **Životnost:** Callback zůstává součástí observeru po dobu procesu.


Vlastní URI scheme neověřuje webovou doménu ani identitu instalované aplikace. Ochrana stojí na následné serverové validaci a na tom, že `server=` pouze vytvoří nabídku.

## Router a registrační formulář

Top-level redirect povoluje `/register` bez přihlášení a také ji neodklání přihlášenému účtu. Builder předá oba query parametry do `RegisterPage`. Login ukáže registrační odkaz, když je zapnutý buildový flag a server buď výslovně nezakázal obecnou registraci, nebo výslovně hlásí `household_invites=true`.

`RegisterPage`:

- předvyplní vyčištěný kód v `initState` a při novém widgetu jej aktualizuje;
- rozlišuje chybějící/stejný, neplatný a jiný server;
- zjištění přihlášení při chybě uzavírá fail-closed jako „přihlášeno“;
- UI zobrazí tlačítko přepnutí jen při explicitním `false`, ale `_prepnoutServer` sám znovu auth nekontroluje;
- používá `zmenServer`, který kontroluje origin, release pravidla, version-info a počet neodeslaných dat. Zdejší callback při chybějící registraci `AppDatabase` vrací nulu, což je omezení DI/testového nebo neúplně inicializovaného prostředí;
- odesílá email po trim, heslo beze změny a kód po vyčištění. Prázdný kód `AuthApi` vynechá;
- po úspěchu uloží e-mail pro přihlášení, ale token nezíská a login session nevytvoří.

Chybový výběr nově rozlišuje 403/404 podle module hintu, 422 podle pole `invite_code`, 429 a obecný fallback. Hint nepřepisuje serverovou autoritu; neznámý či nepřesný hint může změnit jen lidskou větu. V současném kódu repozitáře i ve vydaném APK 1.44.0+58 (od `1d4fc0e2`, tedy poprvé ve vydaném APK 1.42.0+56) má u 403 přednost serverová věta o prvním správci; starší APK 1.41.0+55 ji nahrazuje vlastní větou ([podrobnosti](registrace-reset-hlasky.md#r2-registracni-brany)).

## Role a viditelnost v Účtu

`AccountPage._load` čte `is_admin` z `/auth/me`. `stavPozvanekUctu` dává přednost neznámým modulům, potom chybějícímu modulu, explicitnímu ne-správci a teprve poté dostupnosti. `jeSpravce=null` je záměrně dostupné: uživatel uvidí položku a skutečný endpoint případně vrátí 403.

Přímá routa `/household-invites` je v autentizované části routeru, ale nemá lokální admin redirect. Role se vynucuje serverovou dependency. Mobilní skrytí/ukázání položky proto není bezpečnostní hranice.

## Klient a modely

`HouseholdInvitesApi` používá autentizované Dio účtu:

- `vytvor` trimuje poznámku a prázdnou vynechá; odpověď musí být mapa s číselným `id` a textovým `code`;
- `seznam` při jiném top-level typu vrátí prázdný seznam, ne-mapové položky přeskočí a mapuje `active/used/expired/revoked`; jiný stav zachová jako `neznamy`;
- `zrus` posílá DELETE na ID a chybu nechá stránce.

Create model obsahuje plaintext kód a odkaz, list model nikoli. `NovaPozvanka.toString` uvádí pouze ID. To omezuje náhodné zalogování modelu, není to univerzální redakce všech proměnných nebo platformních služeb.

## Stav stránky a platformní předání

Stránka načte seznam v `initState`, podporuje pull-to-refresh, create busy flag a per-ID revoke busy set. Create 409 překládá na limit, revoke 409 na už použitou pozvánku a 404 na chybějící pozvánku. Po úspěšném create se otevře nedismissible dialog a po jeho uzavření se seznam obnoví.

Dialog zobrazuje kód a případně link. Kopírování volá `Clipboard.setData`, sdílení injected callback nebo `Share.share`. Tyto operace mohou data předat operačnímu systému či jiné aplikaci a nemají vlastní catch. Po uzavření dialogu stránka plaintext nedrží v seznamu; server list jej také nevrací.

## Backendová hranice

Klient předpokládá tři endpointy `/api/v1/household/invites`. Serverová role, hash, jednorázovost, limit, transakce a migrace mají vlastní dokumentaci a převzetí. Mobilní zdroj pouze interpretuje stavy. Samotný společný server nebo role správce nedává pečovatelský přístup k datům jiného účtu; v tomto rozsahu takový endpoint ani caller není.

## Verze a ověření

Mobilní pozvánky přišly s APK **1.39.0+53** (sestavení 29. října 2026 v 15:06, majitelem hlášená instalace v 19:54) proti backendu 1.50.0 se schématem 0107. Majitel tehdy hlásil otevření prázdného seznamu pozvánek, bez vytvoření kódu; smazání účtu se nezkoušelo. K 30. říjnu byl posledním doloženým stavem backend **1.52.0** od 20:35, dohled **1.17.11** od 20:36 a APK **1.41.0+55** sestavené ve 20:20, které majitel hlásil jako nainstalované ve 20:40. Backend **1.55.1** a dohled **1.17.17** byly nasazeny 12. listopadu 2026 v 07:31 a 07:32, oba z revize `d240ba394` (schéma 0109; `docs/changelog/EVIDENCE-NASAZENI-SERVER.md`, řádek 96, `docs/changelog/EVIDENCE-NASAZENI-DOHLED.md`, řádek 98). Naposledy je doložen backend **1.56.0** od 18. listopadu 2026 v 09:33 (revize `1dae80729`, schéma 0109; řádek 99) a dohled **1.18.0** od 09:39 (revize `d47ce4be4`; řádek 101). V telefonu bylo podle evidence od 12. listopadu dopoledne APK **1.46.0+60** (předtím **1.44.0+58**, instalace 6. listopadu v 08:11); APK 1.45.0+59 se neinstalovalo. Dnes je v telefonu APK **1.48.1+65** (nainstalováno 20. listopadu 2026 přes 1.48.0+64 se stejným kódem aplikace; 1.48.0+64 bylo nainstalováno 19. listopadu 2026 přes 1.47.0+63, jehož instalace byla nahlášena téhož dne; předtím 1.46.2+62 od 17. listopadu 2026). Tři soubory mobilních pozvánek (`prichozi_odkaz.dart`, `household_invites_api_client.dart` a `pozvanky_domacnosti_page.dart`) se od 1.41.0+55 (`e79978bc`) do současného kódu nezměnily; serverový model a migrace 0107 také ne. Nejde o nový úplný průchod deep linku, registrace, schránky nebo share sheetu. Statických dvacet případů nebylo dokumentátorem spuštěno. [Evidence vydání](../zmeny/vydani.md) odlišuje jednotlivé události a jejich omezení.