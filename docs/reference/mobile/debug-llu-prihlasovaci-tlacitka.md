# Přihlašovací tlačítka LibreLinkUp v diagnostice

Tato reference popisuje pouze dvě malé obsluhy tlačítek. [Technický průchod](../../technika/debug-llu-prihlasovaci-tlacitka.md) vysvětluje podmínky jejich dostupnosti. Zdroj `mobile/lib/presentation/pages/debug/debug_page.dart` byl čten v přesných vlastních jednovýrazových řádcích dne 5. listopadu 2026. Žádné tlačítko, test, přihlášení nebo data se v této práci nespustily.

Jistý typ cílového UI callbacku je `void Function()`; skutečná neanotovaná arrow closure nebyla analyzérem měřena. Deklarovaný návrat helperu je uložen zvlášť. Podkladové metody mají stejný accepted source otisk jako nynější soubor a jejich algoritmy se nepřejímají znovu.

## Zachycený stav a kontext

| Pole | Typ a počátek | Místní role |
|---|---|---|
| `_lluService` | `LibreLinkUpService?`; `null implicit` | Její nullable isLoggedIn property rozhoduje o zobrazené UI větvi; není to nový přezkum služby. |

Tyto ovladače jsou součástí větve `_loaded`; toto vymezení neobnovuje celý State/build, načítání počtů ani routovací podmínky obrazovky.

<a id="symbol-197132e7c757fceb"></a>

## _DebugPageState.build.@callback:9 — Login & Connect

```dart
void Function()
```

**Typová hranice:** uveden je target; delegovaná metoda deklaruje `Future<void>`. Její [přijatý kontrakt](debug-librelinkup-a-zivotnost.md#symbol-04d82bb406edc9e0) je samostatný.

**Účel:** Předá klepnutí přijaté stránkové metodě přihlášení LibreLinkUp.

**Vstupy a zachycený stav:** Bez parametrů a bez explicitních argumentů helperu. Zachycuje receiver State; konfigurační nebo přihlašovací vstupy případně čte až delegovaná metoda.

**Výstup:** Jistý target je void Function(), volaný výraz má deklaraci `Future<void>`. Přesný inferovaný typ neanotované expression closure se netvrdí a UI target sám nezaručuje čekání na dokončení helperu.

**Průchod:** Jediný přímý výraz _lluLogin(). Closure není označená async a nepřidává await nebo další interpretaci výsledku. True _lluService?.isLoggedIn vybere null onPressed, ostatní výsledky včetně null zpřístupní login. Uvnitř vlastního těla se tato vnější podmínka znovu netestuje.

**Vedlejší účinky:** Přímým účinkem je vyvolání již přijaté metody. Vlastní řádek nemá samostatný zápis do State, preferences, DAO či logu; konkrétní účinky helperu mají oddělený kontrakt a nejsou zde znovu ověřeny.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo kontrola výsledku. Popisek tlačítka není důkaz provedeného testu, připojení nebo úspěšného výsledku. Není zde vlastní busy ani ověření emailu/hesla, pouze uvedený login příznak pro prezentaci.

**Čas, souběh a životnost:** Vlastní arrow vyhodnocuje volání bez async/await. Nenabízí nový timeout, cancellation, mounted guard, generační snapshot nebo zámek. Gate vzniká při sestavení ovladače a není atomickou kontrolou celé následné operace.

**Skutečné volání:** Callback v build diagnostické stránky, UI popisek Login & Connect, fyzický vlastní řádek 1880. Celý State/build není nově přijat; potřeba dalšího I/O či dialogu je výslovně oddělená do přijaté metody.

**Příklad DLLUB2-01 — NOT_EXECUTED:** Při null službě je login callback dostupný; true isLoggedIn jej vypne. Closure sama neověřuje přihlašovací údaje.

Doslovný vlastní řádek1878, včetně případného UI/ternárního kontextu:

```dart
                                  : () => _lluLogin(),
```

<a id="symbol-d15b79a2d104ea1e"></a>

## _DebugPageState.build.@onPressed:13 — Logout

```dart
void Function()
```

**Typová hranice:** uveden je target; delegovaná metoda deklaruje `Future<void>`. Její [přijatý kontrakt](debug-librelinkup-a-zivotnost.md#symbol-db0c3026c8482ac6) je samostatný.

**Účel:** Předá klepnutí přijaté stránkové metodě odhlášení LibreLinkUp.

**Vstupy a zachycený stav:** Bez parametrů a bez explicitních argumentů helperu. Zachycuje receiver State; konfigurační nebo přihlašovací vstupy případně čte až delegovaná metoda.

**Výstup:** Jistý target je void Function(), volaný výraz má deklaraci `Future<void>`. Přesný inferovaný typ neanotované expression closure se netvrdí a UI target sám nezaručuje čekání na dokončení helperu.

**Průchod:** Jediný přímý výraz _lluLogout(). Closure není označená async a nepřidává await nebo další interpretaci výsledku. Tlačítko se vykreslí pouze při _lluService?.isLoggedIn==true. Uvnitř vlastního těla se tato vnější podmínka znovu netestuje.

**Vedlejší účinky:** Přímým účinkem je vyvolání již přijaté metody. Vlastní řádek nemá samostatný zápis do State, preferences, DAO či logu; konkrétní účinky helperu mají oddělený kontrakt a nejsou zde znovu ověřeny.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo kontrola výsledku. Popisek tlačítka není důkaz provedeného testu, připojení nebo úspěšného výsledku.

**Čas, souběh a životnost:** Vlastní arrow vyhodnocuje volání bez async/await. Nenabízí nový timeout, cancellation, mounted guard, generační snapshot nebo zámek. Gate vzniká při sestavení ovladače a není atomickou kontrolou celé následné operace.

**Skutečné volání:** Callback v build diagnostické stránky, UI popisek Logout, fyzický vlastní řádek 1892. Celý State/build není nově přijat; potřeba dalšího I/O či dialogu je výslovně oddělená do přijaté metody.

**Příklad DLLUB2-02 — NOT_EXECUTED:** False nebo null isLoggedIn odhlášení nezobrazí; existující closure pouze zavolá metodu a sama nemaže controller ani storage.

Doslovný vlastní řádek1890, včetně případného UI/ternárního kontextu:

```dart
                              onPressed: () => _lluLogout(),
```
