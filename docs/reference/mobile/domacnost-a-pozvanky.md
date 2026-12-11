# Mobilní domácnost a pozvánky: úplná reference

[Reference](../README.md) · [Technický průchod](../../technika/mobilni-domacnost-a-pozvanky.md) · [Uživatelský postup](../../uzivatel/domacnost-a-pozvanky.md)

Reference popisuje všech 56 logických jednotek tří nových modulů: příchozího odkazu, API klienta s modely a stránky správy pozvánek v Účtu, včetně anonymních callbacků a builderů. Konstanty modulů a pole modelů nemají vlastní karty; jejich hodnoty a použití uvádějí karty funkcí, které s nimi pracují, a [technický průchod](../../technika/mobilni-domacnost-a-pozvanky.md). Úpravy starších částí routeru a registračního formuláře popisuje tentýž technický průchod v oddílu Router a registrační formulář.

## Příchozí odkaz

Zdroj: `mobile/lib/core/router/prichozi_odkaz.dart`.

<a id="symbol-f9188df1447e7cd5"></a>
### `cestaZOdkazuPozvanky`

`String? cestaZOdkazuPozvanky(Uri uri)` — řádky 33–60.

Přeloží vlastní URI pozvánky na interní registrační cestu.

- **Vstupy:** Uri se scheme, hostem a query.
- **Výstup:** Nullable cesta /register s nejvýše invite_code a server.
- **Postup:** Scheme a host porovná lowercase, query čte v try, hodnoty vezme přes vnořený helper a znovu sestaví Uri.
- **Účinky:** Neprovádí IO ani změnu serveru.
- **Chyby a meze:** Vadný query vrátí /register; jiné scheme/host null; neověřuje identitu aplikace ani platnost kódu.
- **Volající:** Cold-start helper a runtime observer.
- **Životnost:** Jednorázový překlad jednoho přijatého URI; serverová validace následuje později.

<a id="symbol-a3fef3737e2230bb"></a>
### `cestaZOdkazuPozvanky.vezmi`

`String? vezmi(String klic)` — řádky 42–48.

Vybere jeden povolený query parametr.

- **Vstupy:** Přesný klíč invite_code nebo server a již načtená mapa.
- **Výstup:** Trimovaný String nebo null.
- **Postup:** Čte přesný lowercase klíč, trimuje a odmítne prázdnou hodnotu či délku nad 256.
- **Účinky:** Jen lokální čtení mapy.
- **Chyby a meze:** Neprovádí URL-normalizaci serveru ani validační limit kódu 64; ty patří registraci.
- **Volající:** Volá jej cestaZOdkazuPozvanky dvakrát.
- **Životnost:** Životnost je omezena na jedno přeložení URI.

<a id="symbol-05e3ebce6a86191f"></a>
### `vyzvednoutPocatecniCestu`

`String? vyzvednoutPocatecniCestu()` — řádky 65–75.

Jednou zkusí převzít URI, se kterým proces aplikace startoval.

- **Vstupy:** defaultRouteName z platformDispatcher.
- **Výstup:** Nullable interní registrační cesta.
- **Postup:** Nejdřív nastaví globální příznak spotřebování, potom try-parse a deleguje překladači.
- **Účinky:** Čte platformní route a mění procesní bool.
- **Chyby a meze:** Jakákoli výjimka vrátí null; i nepozvánkový první pokus spotřebuje jedinou možnost.
- **Volající:** Top-level redirect AppRouteru.
- **Životnost:** Platí jednou za proces, dokud test helper příznak ručně neresetuje.

<a id="symbol-5e3f5e4cfa7aa0f8"></a>
### `resetPocatecniOdkazProTesty`

`void resetPocatecniOdkazProTesty()` — řádky 81–81.

Znovu povolí cold-start čtení pro izolované testy.

- **Vstupy:** Žádné argumenty.
- **Výstup:** void.
- **Postup:** Nastaví _pocatecniVyzvednuto na false.
- **Účinky:** Mění globální procesní stav.
- **Chyby a meze:** Produkční caller není doložen; opakované použití by porušilo jednorázovost.
- **Volající:** Statické testy deep linku.
- **Životnost:** Test-only životnost mezi test cases.

<a id="symbol-4567c750ffc10403"></a>
### `PrichoziOdkazObserver`

`class PrichoziOdkazObserver with WidgetsBindingObserver` — řádky 85–98.

Adaptuje runtime RouteInformation na interní navigaci pozvánky.

- **Vstupy:** Callback void Function(String cesta).
- **Výstup:** WidgetsBindingObserver instance.
- **Postup:** Uchová callback a implementuje didPushRouteInformation přes stejný překladač.
- **Účinky:** Po rozpoznání může spustit router navigation.
- **Chyby a meze:** Neváže se sám na lifecycle a neověřuje OS vlastníka scheme.
- **Volající:** main jej přidá před runApp.
- **Životnost:** Observer zůstává registrován po dobu procesu; removeObserver zde není.

<a id="symbol-49ce3a3a8c557465"></a>
### `PrichoziOdkazObserver.new`

`PrichoziOdkazObserver(this.otevri)` — řádky 86–86.

Vytvoří observer s konkrétní navigační funkcí.

- **Vstupy:** Callback otevri.
- **Výstup:** Nový observer.
- **Postup:** Přiřadí callback do final fieldu.
- **Účinky:** Uchová referenci na callback.
- **Chyby a meze:** Neověřuje, zda callback smí navigovat v daném auth stavu.
- **Volající:** main předává AppRouter.router.go; test předává vlastní callback.
- **Životnost:** Callback platí po celou životnost observeru.

<a id="symbol-ae751df71888399f"></a>
### `PrichoziOdkazObserver.didPushRouteInformation`

`Future<bool> didPushRouteInformation(RouteInformation routeInformation)` — řádky 92–97.

Obslouží pozvánkový odkaz přijatý za běhu.

- **Vstupy:** RouteInformation.uri.
- **Výstup:** Future true pro rozpoznaný odkaz, false pro ostatní.
- **Postup:** Přeloží URI; null nechá dalším observerům, jinak zavolá otevri a vrátí true.
- **Účinky:** Může změnit aktuální route.
- **Chyby a meze:** Výjimku callbacku nechytá; rozpoznaný host bez parametrů stále otevře /register.
- **Volající:** Flutter WidgetsBinding po push route information.
- **Životnost:** Jedna událost runtime odkazu.

## API klient a modely

Zdroj: `mobile/lib/data/remote/household_invites_api_client.dart`.

<a id="symbol-d616b6d053f05469"></a>
### `StavPozvanky`

`enum StavPozvanky` — řádky 20–36.

Pojmenuje čtyři známé serverové stavy a bezpečný neznámý stav.

- **Vstupy:** active, used, expired, revoked nebo jiná hodnota.
- **Výstup:** Enum pro UI.
- **Postup:** Deklarace zachová neznámou hodnotu jako neznamy místo domněnky.
- **Účinky:** Bez IO.
- **Chyby a meze:** Enum sám nenese timestamp ani oprávnění ke zrušení.
- **Volající:** PolozkaPozvanky.zJson a přepínače stránky.
- **Životnost:** Stav je snímek jedné odpovědi seznamu.

<a id="symbol-130d03165c8fb2eb"></a>
### `StavPozvanky.zJson`

`static StavPozvanky zJson(Object? v)` — řádky 29–35.

Převede serverový status na lokální enum.

- **Vstupy:** Libovolný JSON scalar/object.
- **Výstup:** StavPozvanky.
- **Postup:** Čtyři přesné anglické řetězce mapuje na známé větve, vše ostatní na neznamy.
- **Účinky:** Čistá funkce.
- **Chyby a meze:** Case varianty a budoucí hodnoty jsou neznámé, ne chyba.
- **Volající:** PolozkaPozvanky.zJson.
- **Životnost:** Každé parsování položky seznamu.

<a id="symbol-804e69027cdad066"></a>
### `_cas`

`DateTime? _cas(Object? v)` — řádky 38–38.

Best-effort převede JSON čas.

- **Vstupy:** Object? z response.
- **Výstup:** DateTime? z DateTime.tryParse.
- **Postup:** Jen String zkusí parse, jiný typ/null vrací null.
- **Účinky:** Čistá funkce.
- **Chyby a meze:** Nevalidní String se nerozliší od chybějícího času; timezone převod dělá UI později.
- **Volající:** Oba response modely.
- **Životnost:** Každé nullable datum jedné odpovědi.

<a id="symbol-cab6a0b26ef0c6ca"></a>
### `NovaPozvanka`

`class NovaPozvanka` — řádky 42–68.

Nese jednorázovou create odpověď včetně plaintext kódu a odkazu.

- **Vstupy:** id, code, invite_link, note, expires_at.
- **Výstup:** Immutable model nové pozvánky.
- **Postup:** Sdružuje povinné ID/kód/odkaz a nullable metadata; toString rediguje obsah.
- **Účinky:** Drží citlivý kód v paměti objektu.
- **Chyby a meze:** Immutable anotace nezabrání kopii do schránky/share ani jinému zalogování fieldu.
- **Volající:** Create API a jednorázový dialog.
- **Životnost:** Od create response do uzavření dialogu; list jej znovu nevytvoří.

<a id="symbol-60bb5564ce78b3d9"></a>
### `NovaPozvanka.new`

`const NovaPozvanka({required int id, required String kod, required String odkaz, String? poznamka, DateTime? platiDo})` — řádky 43–49.

Sestaví immutable create model.

- **Vstupy:** Povinné int id, String kod/odkaz, volitelná poznámka a expiry.
- **Výstup:** NovaPozvanka.
- **Postup:** Přímé přiřazení final fieldů.
- **Účinky:** Uchová plaintext kód a odkaz.
- **Chyby a meze:** Neprovádí validaci formátu ani trim.
- **Volající:** zJson a testové fake API.
- **Životnost:** Paměťová životnost vlastníka modelu.

<a id="symbol-3f5b8cf742542ef1"></a>
### `NovaPozvanka.zJson`

`static NovaPozvanka zJson(Map<String, dynamic> j)` — řádky 57–63.

Naparsuje create response.

- **Vstupy:** Mapa JSON.
- **Výstup:** NovaPozvanka.
- **Postup:** id vyžaduje num, code String, invite_link při null nahradí prázdným, datum parsuje best-effort.
- **Účinky:** Vytvoří objekt s plaintext kódem.
- **Chyby a meze:** Chybějící/špatný id nebo code vyhodí type error; neověřuje URL odkazu.
- **Volající:** HouseholdInvitesApi.vytvor.
- **Životnost:** Jedno zpracování POST odpovědi.

<a id="symbol-66dbf0e4571ca278"></a>
### `NovaPozvanka.toString`

`String toString()` — řádky 67–67.

Omezí náhodné vypsání create modelu.

- **Vstupy:** Instance s ID a citlivými fieldy.
- **Výstup:** Text pouze NovaPozvanka(id: …).
- **Postup:** Záměrně neinterpoluje code, link ani note.
- **Účinky:** Vytvoří redigovaný String.
- **Chyby a meze:** Nechrání přímé vypsání jednotlivých fieldů nebo HTTP logování.
- **Volající:** Debug interpolace a statický test.
- **Životnost:** Platí jen pro implicitní toString této třídy.

<a id="symbol-4377ab145cf1e28e"></a>
### `PolozkaPozvanky`

`class PolozkaPozvanky` — řádky 72–100.

Nese necitlivý řádek seznamu bez plaintext kódu.

- **Vstupy:** ID, stav, poznámka a čtyři časy.
- **Výstup:** Immutable list model.
- **Postup:** Odděluje list response od jednorázového NovaPozvanka.
- **Účinky:** Drží poznámku a serverová metadata v paměti.
- **Chyby a meze:** Pojmenování bez kódu je vlastnost kontraktu, nikoli obecný filtr libovolné serverové odpovědi.
- **Volající:** Seznam API a stránka správce.
- **Životnost:** Snímek posledního úspěšného GET.

<a id="symbol-958b2523b8618447"></a>
### `PolozkaPozvanky.new`

`const PolozkaPozvanky({required int id, required StavPozvanky stav, String? poznamka, DateTime? platiDo, DateTime? vytvoreno, DateTime? pouzito, DateTime? zruseno})` — řádky 73–81.

Sestaví řádek seznamu.

- **Vstupy:** Povinné ID/stav a nullable metadata.
- **Výstup:** PolozkaPozvanky.
- **Postup:** Přímé přiřazení final fieldů.
- **Účinky:** Bez IO.
- **Chyby a meze:** Neověřuje konzistenci stavu s used/revoked timestampy.
- **Volající:** zJson a test fake.
- **Životnost:** Životnost seznamu stránky.

<a id="symbol-12d11d826d6c0e39"></a>
### `PolozkaPozvanky.zJson`

`static PolozkaPozvanky zJson(Map<String, dynamic> j)` — řádky 91–99.

Naparsuje jednu mapovou položku seznamu.

- **Vstupy:** Mapa JSON z GET.
- **Výstup:** PolozkaPozvanky.
- **Postup:** id tvrdě převede z num, status mapuje s unknown fallbackem, data přes _cas.
- **Účinky:** Vytvoří list model.
- **Chyby a meze:** Vadný id vyhodí; vadné časy se tiše stanou null.
- **Volající:** HouseholdInvitesApi.seznam.
- **Životnost:** Každý mapový prvek response.

<a id="symbol-55c183eb14cd5a20"></a>
### `HouseholdInvitesApi`

`class HouseholdInvitesApi` — řádky 103–132.

Zapouzdří tři autentizované requesty pozvánek.

- **Vstupy:** Injected Dio účtu.
- **Výstup:** Klient create/list/revoke.
- **Postup:** Používá společnou API path a response modely.
- **Účinky:** Provádí HTTP přes callerem dodané Dio.
- **Chyby a meze:** Sám nevyhodnocuje roli, retry, timeout ani token; Dio chyby propaguje.
- **Volající:** Stránka správce přes AccountApiClient.dio.
- **Životnost:** Jedna instance stránky nebo injected test fake wrapper.

<a id="symbol-21f5157f1cc6d80e"></a>
### `HouseholdInvitesApi.new`

`HouseholdInvitesApi({required Dio dio})` — řádky 104–104.

Naváže klienta na konkrétní Dio.

- **Vstupy:** Povinné Dio.
- **Výstup:** HouseholdInvitesApi.
- **Postup:** Přiřadí final dio.
- **Účinky:** Uchová síťového klienta.
- **Chyby a meze:** Neověřuje jeho base URL, interceptory ani JWT.
- **Volající:** PozvankyDomacnostiPage state.
- **Životnost:** Po životnost API instance.

<a id="symbol-1003eab235eac286"></a>
### `HouseholdInvitesApi.vytvor`

`Future<NovaPozvanka> vytvor({String? poznamka})` — řádky 108–117.

Vytvoří serverovou pozvánku.

- **Vstupy:** Nullable poznámka.
- **Výstup:** Future NovaPozvanka.
- **Postup:** Poznámku trimuje, prázdnou vynechá, POSTne mapu a parsuje create response.
- **Účinky:** Síťový POST; server může zapsat pozvánku.
- **Chyby a meze:** Chyby Dio a shape/type se propagují; klient neřeší limit souběžně.
- **Volající:** _vytvor na stránce.
- **Životnost:** Jeden create pokus; plaintext response pokračuje do dialogu.

<a id="symbol-20921b82dceeba79"></a>
### `HouseholdInvitesApi.seznam`

`Future<List<PolozkaPozvanky>> seznam()` — řádky 119–127.

Načte seznam vydaných pozvánek.

- **Vstupy:** Bez argumentů.
- **Výstup:** Future list položek.
- **Postup:** GET; jiný top-level typ vrátí empty, ne-mapové prvky přeskočí, mapové parsuje.
- **Účinky:** Síťový GET.
- **Chyby a meze:** Malformed mapa může vyhodit; non-list se tváří jako prázdný seznam.
- **Volající:** _nacti na stránce.
- **Životnost:** Každý init/refresh/post-action reload.

<a id="symbol-bd0b932c79cdbfe7"></a>
### `HouseholdInvitesApi.zrus`

`Future<void> zrus(int id)` — řádky 129–131.

Požádá server o zrušení ID.

- **Vstupy:** int id.
- **Výstup:** Future void po úspěchu.
- **Postup:** DELETE na path/id bez lokálního přepsání stavu.
- **Účinky:** Síťový DELETE; server mění řádek.
- **Chyby a meze:** 404/409/403 i jiné chyby propaguje stránce.
- **Volající:** _zrus na stránce.
- **Životnost:** Jeden potvrzený revoke pokus.

## Účtová položka a správa pozvánek

Zdroj: `mobile/lib/presentation/pages/account/pozvanky_domacnosti_page.dart`.

<a id="symbol-4be380c64340524e"></a>
### `StavPozvanekUctu`

`enum StavPozvanekUctu` — řádky 35–48.

Pojmenuje dostupnost účtové položky.

- **Vstupy:** Dostupné, ne-správce, server neumí, neznámé moduly.
- **Výstup:** Enum pro účetní UI.
- **Postup:** Deklarace odděluje schopnost serveru a zjištěnou roli.
- **Účinky:** Bez IO.
- **Chyby a meze:** Dostupné při neznámé roli není potvrzení admin oprávnění.
- **Volající:** stavPozvanekUctu a account tile.
- **Životnost:** Přepočítává se při změně module notifieru/build.

<a id="symbol-75ea91cd2a0f7f35"></a>
### `stavPozvanekUctu`

`StavPozvanekUctu stavPozvanekUctu({required VersionInfoModuly moduly, required bool? jeSpravce})` — řádky 52–60.

Vybere účtový stav z module hintu a nullable is_admin.

- **Vstupy:** VersionInfoModuly a bool? role.
- **Výstup:** StavPozvanekUctu.
- **Postup:** Neznámý modul má přednost, false modul znamená serverNeumi, explicitní false role nejsteSpravce, jinak dostupne.
- **Účinky:** Čistá funkce.
- **Chyby a meze:** Null role záměrně pustí položku a spoléhá na serverové 403.
- **Volající:** ValueListenableBuilder a statické testy.
- **Životnost:** Každé překreslení účtové položky.

<a id="symbol-38af01aea8c3b659"></a>
### `casPozvanky`

`String casPozvanky(DateTime? cas, AppLocalizations l10n)` — řádky 64–73.

Vytvoří krátký lidský čas.

- **Vstupy:** Nullable DateTime a lokalizace.
- **Výstup:** Lokalizovaný String.
- **Postup:** Null vrátí text neznámo; jinak toLocal, HH:mm a en month/day/year, ostatní day.month.year.
- **Účinky:** Čte lokální timezone procesu.
- **Chyby a meze:** Není obecné intl locale formátování; budoucí locale dostanou ne-en větev.
- **Volající:** Stavové texty a dialog expiry.
- **Životnost:** Formátuje jeden čas aktuálního snímku.

<a id="symbol-4cdb81153edd2bb2"></a>
### `textChybyPozvanek`

`String textChybyPozvanek(Object e, AppLocalizations l10n, {required String obecna})` — řádky 76–90.

Přeloží vybrané Dio statusy bez syrového těla.

- **Vstupy:** Exception, l10n a obecná věta.
- **Výstup:** Bezpečný lidský text.
- **Postup:** Dio 403 mapuje na jen správce, 404 na server neumí, ostatní na předaný fallback.
- **Účinky:** Bez IO.
- **Chyby a meze:** Nerozlišuje další serverové důvody ani 409; ty řeší callery create/revoke.
- **Volající:** _nacti, _vytvor a _zrus.
- **Životnost:** Jedna zachycená chyba UI operace.

<a id="symbol-c552aca036d546d1"></a>
### `PozvankyDomacnostiPolozka`

`class PozvankyDomacnostiPolozka extends StatelessWidget` — řádky 94–131.

Zobrazí účtovou položku nebo vysvětlení nedostupnosti.

- **Vstupy:** Nullable role a živý module notifier.
- **Výstup:** Stateless widget.
- **Postup:** Deleguje stav čisté funkci a dostupnou větev routuje na správu.
- **Účinky:** Sleduje ValueNotifier a může navigovat.
- **Chyby a meze:** Skrytí není auth brána; přímou route chrání až přihlášení/server.
- **Volající:** AccountPage.build.
- **Životnost:** Žije v účtové stránce a reaguje na moduly.

<a id="symbol-32821e8b0d9b2f60"></a>
### `PozvankyDomacnostiPolozka.new`

`const PozvankyDomacnostiPolozka({super.key, required bool? jeSpravce})` — řádky 95–95.

Vytvoří účtovou položku s rolí.

- **Vstupy:** Widget key a bool? jeSpravce.
- **Výstup:** Widget instance.
- **Postup:** Uloží nullable roli.
- **Účinky:** Bez IO.
- **Chyby a meze:** Null role není totéž jako admin true.
- **Volající:** AccountPage.
- **Životnost:** Jedno sestavení účtové sekce.

<a id="symbol-1270a5103fbd3fb5"></a>
### `PozvankyDomacnostiPolozka.build`

`Widget build(BuildContext context)` — řádky 100–130.

Sestaví listener module hintu.

- **Vstupy:** BuildContext.
- **Výstup:** ValueListenableBuilder widget.
- **Postup:** Načte l10n a předá vykreslení vnořenému builderu.
- **Účinky:** Přihlásí widget k notifieru ServerConfig.moduly.
- **Chyby a meze:** Nečte /auth/me; používá hodnotu dodanou rodičem.
- **Volající:** AccountPage Flutter build.
- **Životnost:** Při každém buildu a změně notifieru.

<a id="symbol-955118b46ef99858"></a>
### `PozvankyDomacnostiPolozka.build.@builder:1`

`(BuildContext context, VersionInfoModuly moduly, Widget? child)` — řádky 104–129.

Rozhodne mezi route tile a vysvětlujícím tilem.

- **Vstupy:** Context, VersionInfoModuly, ignorovaný child.
- **Výstup:** ListTile.
- **Postup:** Volá stavPozvanekUctu; dostupné přidá onTap push, ostatní mapuje na tři texty.
- **Účinky:** Může navigovat na /household-invites.
- **Chyby a meze:** Neznámá role může ukázat route; endpoint může vrátit 403.
- **Volající:** ValueListenableBuilder.
- **Životnost:** Každá hodnota module notifieru.

<a id="symbol-e190b878af26a0a6"></a>
### `PozvankyDomacnostiPage`

`class PozvankyDomacnostiPage extends StatefulWidget` — řádky 134–145.

Definuje správcovskou stránku a injectable hranice.

- **Vstupy:** Volitelný API klient a share callback.
- **Výstup:** Stateful widget.
- **Postup:** Přenese produkční nebo testové závislosti do state.
- **Účinky:** Může držet callback mimo widget tree.
- **Chyby a meze:** Injected API není samo oprávněné; server rozhoduje.
- **Volající:** AppRouter household route a statické widget testy.
- **Životnost:** Jedna otevřená stránka.

<a id="symbol-c3f5d65c528f6ac2"></a>
### `PozvankyDomacnostiPage.new`

`const PozvankyDomacnostiPage({super.key, HouseholdInvitesApi? api, Future<void> Function(String text, String predmet)? sdilejText})` — řádky 135–135.

Sestaví stránku se závislostmi.

- **Vstupy:** Key, nullable API, nullable sdilejText.
- **Výstup:** PozvankyDomacnostiPage.
- **Postup:** Přímé final přiřazení.
- **Účinky:** Bez okamžitého IO.
- **Chyby a meze:** Produkce při null později použije AccountApiClient Dio a Share.share.
- **Volající:** AppRouter nebo test harness.
- **Životnost:** Do vytvoření state.

<a id="symbol-1974217872de5a41"></a>
### `PozvankyDomacnostiPage.createState`

`State<PozvankyDomacnostiPage> createState()` — řádky 144–144.

Vytvoří state správy pozvánek.

- **Vstupy:** Žádné runtime argumenty.
- **Výstup:** Nový _PozvankyDomacnostiPageState.
- **Postup:** Vrátí novou instanci state.
- **Účinky:** Inicializace později spustí GET.
- **Chyby a meze:** Bez samostatného error handlingu.
- **Volající:** Flutter framework.
- **Životnost:** Jednou pro mounted widget lifecycle.

<a id="symbol-c50322804c16e3f7"></a>
### `_PozvankyDomacnostiPageState`

`class _PozvankyDomacnostiPageState extends State<PozvankyDomacnostiPage>` — řádky 147–397.

Drží seznam, chybu a busy stavy správy.

- **Vstupy:** Widget dependencies, controller, API a set ID.
- **Výstup:** State pro create/list/revoke UI.
- **Postup:** Lazy API vezme injected klienta nebo AccountApiClient.dio.
- **Účinky:** Udržuje paměťový stav a spouští síťové operace.
- **Chyby a meze:** Nemá persistentní cache a nepřerušuje pending request při dispose.
- **Volající:** Flutter stránka.
- **Životnost:** Od initState do dispose.

<a id="symbol-73d03cffc5aad091"></a>
### `_PozvankyDomacnostiPageState.initState`

`void initState()` — řádky 159–162.

Spustí první načtení.

- **Vstupy:** Widget state.
- **Výstup:** void.
- **Postup:** Po super.initState zavolá _nacti bez await.
- **Účinky:** Zahájí síťový GET.
- **Chyby a meze:** Chybu zpracuje _nacti; metoda nečeká na dokončení.
- **Volající:** Flutter mount.
- **Životnost:** Jednou při vytvoření state.

<a id="symbol-6aa284e1c5a8c583"></a>
### `_PozvankyDomacnostiPageState.dispose`

`void dispose()` — řádky 165–168.

Uvolní controller poznámky.

- **Vstupy:** Aktuální state.
- **Výstup:** void.
- **Postup:** Dispose controller a super.
- **Účinky:** Uvolní lokální textový zdroj.
- **Chyby a meze:** Nerušší rozběhnuté futures; mounted guards chrání většinu UI změn.
- **Volající:** Flutter unmount.
- **Životnost:** Jednou na konci state.

<a id="symbol-acf1fb3bb7df44a4"></a>
### `_PozvankyDomacnostiPageState._snack`

`void _snack(String text)` — řádky 170–173.

Zobrazí krátkou zprávu, pokud messenger existuje.

- **Vstupy:** Lidský String.
- **Výstup:** void.
- **Postup:** Použije maybeOf a SnackBar.
- **Účinky:** Mění UI overlay.
- **Chyby a meze:** Při chybějícím messengeru tiše nic; nečeká na zobrazení.
- **Volající:** Create/revoke a dialog má vlastní variantu.
- **Životnost:** Jedna zpráva operace.

<a id="symbol-78e54eebc06bfb90"></a>
### `_PozvankyDomacnostiPageState._nacti`

`Future<void> _nacti()` — řádky 175–195.

Obnoví list a jeho chybový stav.

- **Vstupy:** Aktuální API a mounted state.
- **Výstup:** Future void.
- **Postup:** Nastaví loading/error, čeká seznam, při mounted uloží list; catch přeloží chybu.
- **Účinky:** Síťový GET a setState.
- **Chyby a meze:** Při unmount skončí; non-list API se může tvářit jako empty.
- **Volající:** init, refresh a reload po create/revoke.
- **Životnost:** Jeden načítací cyklus.

<a id="symbol-3303aaf1946f09e5"></a>
### `_PozvankyDomacnostiPageState._vytvor`

`Future<void> _vytvor()` — řádky 197–228.

Vytvoří pozvánku a ukáže jednorázový dialog.

- **Vstupy:** Text poznámky, API a l10n.
- **Výstup:** Future void.
- **Postup:** Nastaví busy, zachytí 409/obecné chyby, po úspěchu vyčistí pole, await dialog a reload.
- **Účinky:** POST, setState, dialog, případné clipboard/share přes dialog a následný GET.
- **Chyby a meze:** Po unmount skončí; barrier nejde zavřít tapem ven; create response drží plaintext do zavření.
- **Volající:** Create button.
- **Životnost:** Jeden create-dialog-reload tok.

<a id="symbol-f59e50081057812f"></a>
### `_PozvankyDomacnostiPageState._vytvor.@builder:1`

`(BuildContext context)` — řádky 222–225.

Vytvoří obsah nedismissible create dialogu.

- **Vstupy:** Dialog context implicitně ignorován, NovaPozvanka a injected share.
- **Výstup:** _NovaPozvankaDialog.
- **Postup:** Předá novou pozvánku a callback.
- **Účinky:** Vytvoří widget držící plaintext.
- **Chyby a meze:** Neprovádí novou redakci ani kopii serverového listu.
- **Volající:** showDialog v _vytvor.
- **Životnost:** Po dobu otevření dialogu.

<a id="symbol-263e2e9f0b8f40d6"></a>
### `_PozvankyDomacnostiPageState._zrus`

`Future<void> _zrus(PolozkaPozvanky p)` — řádky 230–274.

Potvrdí a provede zrušení aktivní pozvánky.

- **Vstupy:** PolozkaPozvanky.
- **Výstup:** Future void.
- **Postup:** Sestaví popis, await confirm; po ano přidá ID do busy setu, DELETE, mapuje 409/404/ostatní, odebere busy a reloaduje.
- **Účinky:** Dialog, síťový DELETE, snack a GET.
- **Chyby a meze:** Při unmount může busy set zůstat jen v zaniklém state; server rozhoduje o used/idempotenci.
- **Volající:** Revoke tlačítko aktivního řádku.
- **Životnost:** Jeden confirm-revoke-reload tok.

<a id="symbol-a010635fe4e0cb30"></a>
### `_PozvankyDomacnostiPageState._zrus.@builder:1`

`(BuildContext ctx)` — řádky 237–254.

Sestaví potvrzovací dialog zrušení.

- **Vstupy:** Dialog context, l10n a popis poznámky.
- **Výstup:** AlertDialog.
- **Postup:** Přidá ponechat=false a potvrdit=true action.
- **Účinky:** Vytvoří modální UI.
- **Chyby a meze:** Samo nezruší pozvánku; výsledek teprve vyhodnotí _zrus.
- **Volající:** showDialog v _zrus.
- **Životnost:** Po dobu potvrzení.

<a id="symbol-b89a7bfa4f0ff32f"></a>
### `_PozvankyDomacnostiPageState._zrus.@onPressed:1`

`()` — řádky 242–242.

Vrátí zápornou odpověď potvrzení.

- **Vstupy:** Dialog Navigator.
- **Výstup:** void callback.
- **Postup:** Popne dialog s false.
- **Účinky:** Mění navigator dialogu.
- **Chyby a meze:** Neprovádí DELETE.
- **Volající:** Tlačítko Ponechat.
- **Životnost:** Jeden stisk.

<a id="symbol-2f10459b5c5b6c67"></a>
### `_PozvankyDomacnostiPageState._zrus.@onPressed:2`

`()` — řádky 250–250.

Vrátí kladnou odpověď potvrzení.

- **Vstupy:** Dialog Navigator.
- **Výstup:** void callback.
- **Postup:** Popne dialog s true.
- **Účinky:** Mění navigator dialogu.
- **Chyby a meze:** Stále samo neověřuje stav pozvánky; následuje DELETE.
- **Volající:** Tlačítko Zrušit pozvánku.
- **Životnost:** Jeden stisk.

<a id="symbol-dce180545f3e92a0"></a>
### `_PozvankyDomacnostiPageState._stavText`

`String _stavText(PolozkaPozvanky p, AppLocalizations l10n)` — řádky 276–283.

Převede stav a relevantní timestamp na lokalizovaný řádek.

- **Vstupy:** PolozkaPozvanky a l10n.
- **Výstup:** String.
- **Postup:** Switch vybere expiry/used/revoked čas nebo unknown text.
- **Účinky:** Čte lokální timezone přes casPozvanky.
- **Chyby a meze:** Inkonzistentní metadata neopravuje; null čas je neznámo.
- **Volající:** _seznamWidget.
- **Životnost:** Každé vykreslení řádku.

<a id="symbol-25bf8bc09f81a004"></a>
### `_PozvankyDomacnostiPageState._seznamWidget`

`Widget _seznamWidget(AppLocalizations l10n)` — řádky 285–348.

Sestaví loading, error, empty nebo list.

- **Vstupy:** L10n a aktuální state.
- **Výstup:** Widget.
- **Postup:** Priorita initial loading, chyba s retry, empty a seznam; revoke jen pro aktivní stav a disable podle busy setu.
- **Účinky:** Vytváří retry/revoke callbacky a čte state.
- **Chyby a meze:** Ponechá starý list skrytý při chybě; unknown stav nemá revoke tlačítko.
- **Volající:** build stránky.
- **Životnost:** Každé překreslení listové části.

<a id="symbol-500420bb7fa15aeb"></a>
### `_PozvankyDomacnostiPageState.build`

`Widget build(BuildContext context)` — řádky 351–396.

Sestaví celou správu s refresh a create formulářem.

- **Vstupy:** BuildContext a state.
- **Výstup:** Scaffold.
- **Postup:** Ukáže popis, maxLength120 poznámku, busy create a list widget.
- **Účinky:** Připojí pull-to-refresh a create action.
- **Chyby a meze:** MaxLength je UI limit; server je samostatná autorita.
- **Volající:** Flutter framework.
- **Životnost:** Každý rebuild state.

<a id="symbol-17c16f632857783d"></a>
### `_NovaPozvankaDialog`

`class _NovaPozvankaDialog extends StatelessWidget` — řádky 400–497.

Drží a zobrazí jednorázový plaintext kód/link.

- **Vstupy:** NovaPozvanka a nullable share callback.
- **Výstup:** Stateless AlertDialog widget.
- **Postup:** Skládá datum, selectable texty, copy/share a close.
- **Účinky:** Může předat obsah schránce nebo jiné aplikaci.
- **Chyby a meze:** Nemá vlastní persistence, ale nemůže garantovat zacházení platformy/cíle.
- **Volající:** _vytvor dialog builder.
- **Životnost:** Od create do zavření okna.

<a id="symbol-c0d691af7fbf6b83"></a>
### `_NovaPozvankaDialog.new`

`const _NovaPozvankaDialog({required NovaPozvanka pozvanka, Future<void> Function(String text, String predmet)? sdilejText})` — řádky 401–401.

Sestaví dialog pro jednu pozvánku.

- **Vstupy:** Povinný model a nullable share callback.
- **Výstup:** Dialog widget.
- **Postup:** Přiřadí final fields.
- **Účinky:** Uchová odkazy na plaintext model/callback.
- **Chyby a meze:** Neprovádí redakci při konstrukci.
- **Volající:** _vytvor builder.
- **Životnost:** Do zániku dialog widgetu.

<a id="symbol-194d75cbf7e07cb1"></a>
### `_NovaPozvankaDialog.build`

`Widget build(BuildContext context)` — řádky 407–496.

Vykreslí kód, volitelný odkaz a akce.

- **Vstupy:** Context, model, l10n/theme.
- **Výstup:** AlertDialog.
- **Postup:** Datum formátuje, link skryje jen při empty, code vždy ukáže, přidá copy/share/close.
- **Účinky:** Vytvoří callbacky schopné předat citlivý text.
- **Chyby a meze:** Share tlačítko existuje i při prázdném odkazu; platformní chyby nejsou lokálně zachyceny.
- **Volající:** Flutter dialog.
- **Životnost:** Každý rebuild dialogu.

<a id="symbol-5792fb50a7f02deb"></a>
### `_NovaPozvankaDialog.build.snack`

`void snack(String t)` — řádky 411–412.

Oznámí dokončené kopírování.

- **Vstupy:** Text a dialog context.
- **Výstup:** void.
- **Postup:** maybeOf zobrazí SnackBar.
- **Účinky:** Mění UI overlay.
- **Chyby a meze:** Chybějící messenger tiše nic.
- **Volající:** kopiruj.
- **Životnost:** Po úspěšném Clipboard.setData.

<a id="symbol-c264f878a03f0881"></a>
### `_NovaPozvankaDialog.build.kopiruj`

`Future<void> kopiruj(String text)` — řádky 414–417.

Předá kód nebo odkaz systémové schránce.

- **Vstupy:** String z modelu.
- **Výstup:** Future void.
- **Postup:** Await Clipboard.setData a poté snack.
- **Účinky:** Citlivý text opouští vlastní paměť stránky do schránky.
- **Chyby a meze:** Bez catch; aplikace nekontroluje další životnost schránky.
- **Volající:** Dvě copy tlačítka.
- **Životnost:** Jeden uživatelský stisk.

<a id="symbol-3824a3eef464f749"></a>
### `_NovaPozvankaDialog.build.sdilej`

`Future<void> sdilej()` — řádky 419–427.

Sestaví lokalizovaný sdílecí text a předá jej callbacku/platformě.

- **Vstupy:** Kód, odkaz, datum a nullable injected callback.
- **Výstup:** Future void.
- **Postup:** Použije injected sdílení nebo Share.share se subjectem.
- **Účinky:** Předává plaintext jiné komponentě/aplikaci.
- **Chyby a meze:** Bez catch; při prázdném odkazu text stále obsahuje prázdné místo pro odkaz.
- **Volající:** Sdílet tlačítko.
- **Životnost:** Jeden share pokus.

<a id="symbol-f940b8fd6d1ca339"></a>
### `_NovaPozvankaDialog.build.@onPressed:1`

`()` — řádky 466–466.

Zkopíruje právě kód.

- **Vstupy:** pozvanka.kod.
- **Výstup:** Future z kopiruj.
- **Postup:** Closure předá code vnořenému helperu.
- **Účinky:** Zapíše plaintext do systémové schránky.
- **Chyby a meze:** Bez potvrzení a bez catch.
- **Volající:** Tlačítko Kopírovat kód.
- **Životnost:** Jeden stisk.

<a id="symbol-c7d46cf285ccaa97"></a>
### `_NovaPozvankaDialog.build.@onPressed:2`

`()` — řádky 473–473.

Zkopíruje neprázdný odkaz.

- **Vstupy:** pozvanka.odkaz.
- **Výstup:** Future z kopiruj.
- **Postup:** Closure existuje jen ve větvi non-empty a předá link.
- **Účinky:** Zapíše link s kódem do schránky.
- **Chyby a meze:** Bez potvrzení a bez catch.
- **Volající:** Tlačítko Kopírovat odkaz.
- **Životnost:** Jeden stisk.

<a id="symbol-ee18a81f677ca4bf"></a>
### `_NovaPozvankaDialog.build.@onPressed:3`

`()` — řádky 491–491.

Zavře jednorázový dialog.

- **Vstupy:** Navigator dialog context.
- **Výstup:** void.
- **Postup:** Popne aktuální dialog.
- **Účinky:** Zahodí UI referenci na create model a dovolí následný reload.
- **Chyby a meze:** Kód už list response nevrátí; uživatel jej může mít ve schránce/share.
- **Volající:** Tlačítko Zavřít — kód už se neukáže.
- **Životnost:** Ukončení dialogu.

## Společné hranice

Tři moduly nevytvářejí oprávnění ke čtení dat jiného účtu. Vlastní URI scheme není ověřený Android App Link. Plaintext kód se v listu nevrací a modelový `toString` jej vypouští, ale kopírování nebo sdílení jej záměrně předá platformě. Veškeré karty jsou statický source-only přezkum bez běhu aplikace, testu, sítě nebo zařízení.
