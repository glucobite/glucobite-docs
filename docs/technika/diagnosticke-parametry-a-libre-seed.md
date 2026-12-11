# Jak pomocné skripty načítají diagnostické parametry a Libre vstupy

Osm položek níže patří do zdrojů pomocných nástrojů. Neprokazují hodnoty skutečného prostředí, přístup k účtu ani nastavení mobilu. Zde je jejich návaznost; samostatné karty jednotlivých čteček tato dokumentace nemá.

[Technická příručka](README.md)

## Tři odlišné vrstvy konfigurace

| Vrstva | Co je zde doloženo | Co z toho neplyne |
|---|---|---|
| Diagnostický Python skript | Čtení prostředí a jeho použití ve vybraných source čtečkách. | Skutečný běh, obsah CSV či DB nebo nastavení živého alarmu. |
| Mobilní zdrojový build default | Existující samostatná [dokumentace AppConfig a PrefKeys](../reference/mobile/konfigurace-a-klice-predvoleb.md). | Stejná hodnota v libovolném instalovaném APK. |
| Uložené nastavení a přihlašovací údaje | Tato kapitola je nečte; seeding vstup je pouze argument zdrojového skriptu. | Obsah aktuálních předvoleb nebo úspěšné přihlášení ke skutečnému účtu. |

Přijetí verze APK nebo backendu je jiný druh důkazu. Přítomnost environmentálního názvu či deklarace defaultu nepřidává potvrzení konkrétního sestavení, telefonní větve nebo doručené události. Skupinová dokumentace mobilních přepínačů a dřívější úzké posouzení čtyř MOCK/SEED položek se tímto textem znovu nepřejímají.

## Přehled osmi čteček

| Vlastník | Položka | Převod a default | Kdy se čte |
|---|---|---|---|
| `simulace_rychlosti_libre.py` | `SIM_SOURCE` | Řetězec, default `libre_api`. | Při vyhodnocení modulu do `ZDROJ`. |
| `simulace_rychlosti_libre.py` | `SIM_MAX_MEZERA_MIN` | `float` z defaultního řetězce `7`, minuty. | Při vyhodnocení modulu. |
| `simulace_trendovych_alarmu.py` | `SIM_SOURCE` | Řetězec, default `libre_api`. | Při vyhodnocení modulu do `ZDROJ`. |
| `simulace_trendovych_alarmu.py` | `SIM_WINDOW` | `int` z defaultního řetězce `40`, počet bodů. | Při vyhodnocení modulu do `OKNO_BODU`. |
| `simulace_trendovych_alarmu.py` | `SIM_MAX_MEZERA_MIN` | `float` z defaultního řetězce `7`, minuty. | Při vyhodnocení modulu. |
| `simulace_trendovych_alarmu.py` | `SIM_CSV` | `str` nebo `None`, bez cesty jako defaultu. | V `async main`. |
| `seed_libre_connection.py` | `LIBRE_EMAIL` | Default vstupu `--email`, při chybějícím prostředí `None`. | Při sestavení parseru v `main`. |
| `seed_libre_connection.py` | `LIBRE_PASSWORD` | Default vstupu `--password`, při chybějícím prostředí `None`. | Při sestavení parseru v `main`. |

Pět globálních čteček se vyhodnotí při načtení příslušného modulu. To není doporučení skript importovat: imports a ostatní top-level kód této dokumentace nebyly spuštěny. Proměnná již uložená v Python modulu se sama nezmění následnou úpravou prostředí. Tři zbývající čtečky proběhnou uvnitř svých `main`; ani tam neexistuje vlastní atomický snímek obou přihlašovacích položek či reaktivní sledování prostředí.

## Chybějící, prázdná a neplatná hodnota

`os.environ.get(key, default)` použije default při chybějícím klíči. Nastavený prázdný řetězec se sám nenahrazuje defaultem. Proto prázdný `SIM_SOURCE` zůstává řetězcovým selektorem, zatímco prázdný číselný parametr může selhat již při `float` nebo `int` převodu. Načítací deklarace nemají vlastní `catch`, clamp, kontrolu kladnosti či konečnosti. Neplatný číselný vstup se neprezentuje jako automatický návrat k 7 nebo 40.

`SIM_WINDOW` je počet bodů, ne časový interval v minutách. Jeho hodnota se váže jako default parametru `okno=OKNO_BODU` v `simuluj` při definici této funkce. Pozdější změna prostředí nepřepíše již svázaný default; přímé předání argumentu je jiný vstup. Tento vztah není plným výkladem těla simulátoru.

U `SIM_MAX_MEZERA_MIN` přečtené návaznosti použijí globální hodnotu jen při `max_mezera_min is None`. Explicitně předaná nula není `None` a tuto náhradu nespustí. Rozsah dalšího algoritmu, jeho prahování a klinická použitelnost nejsou schválené tím, že čtečka převede text na `float`. Žádné z těchto nastavení se nedokládá jako nová aktuální mez mobilních alarmů nebo kvality měření.

## Zdroj řady a volba CSV proti DB

Oba skripty používají `ZDROJ` jako přesný textový selektor. V omezeně přečtených DB loaderech je podmínka `GlucoseReading.source == zdroj` společně s `GlucoseReading.is_deleted == False`, následovaná řazením podle `timestamp`. Dotaz v těchto výřezech neobsahuje filtr konkrétního uživatele. `SIM_SOURCE` tedy sám nevybírá účet a nelze jej vydávat za souhlas ke čtení dat či automatické přepínání prioritního senzoru.

Tyto loadery mají ve zdroji jako první příkaz otevřené transakce `SET TRANSACTION READ ONLY` a na konci `rollback`. To popisuje zdrojový záměr; tato práce neověřila živé DB připojení, oprávnění ani chování konkrétní transakce. Žádný skutečný řádek glukózy se nečetl.

Trendové `main` přečte `SIM_CSV` a větví podle pravdivosti řetězce: neprázdná hodnota jde do `_nacti_csv`, jinak se čeká na `_nacti_db`. Prázdný řetězec i `None` volí DB větev; samotné mezery jsou neprázdné. Příslušná čtečka CSV soubor otevírá a převádí hodnoty, ale nic z toho se zde neprovedlo. Nastavená cesta nevytváří export ani soubor a main nemá v této větvi vlastní převod chybného CSV na automatický DB fallback. CSV loader také používá stejné `ZDROJ` pro výběr řádků. Cesta ani skutečný CSV obsah nebyly otevřeny nebo kopírovány do dokumentace.

## Libre prostředí je pouze výchozí vstup argumentů

`main` seed skriptu přečte `LIBRE_EMAIL` a `LIBRE_PASSWORD` do defaultů `--email` a `--password`. Explicitní argument příkazové řádky nahradí příslušný default. Není deklarovaný další pevný přihlašovací fallback v samotném volání `os.environ.get`; při chybějícím klíči jde o `None`. Skutečné hodnoty prostředí, přihlašovací údaje ani šifrovací klíč se nečetly. Chráněné zdrojové řádky jsou v referenci popsány symbolickou strukturou, ne kopií credentials nebo uživatelského defaultu.

Po `parse_args` následuje `if not args.email or not args.password`. Falsy chybějící či prázdný vstup tedy zastaví přípravu přes `argparse.error` před `_run`. Brána sama nemá `strip` ani validaci formátu: whitespace-only řetězec je pravdivý, nikoli ověřená adresa nebo platné heslo. Předání obou řetězců do dalšího helperu není doklad úspěšného přihlášení nebo uložení do účtu.

## Proč režim bez zápisu není režim bez I/O

Z nutného kontextu `_run` plyne toto pořadí: nejprve se kontroluje přítomnost požadované šifrovací konfigurace, pak se otevírá DB session a může se provést `_verify`. Parser má výchozí `verify=True`; `--no-verify` jej přepíná na false. Až po této části se testuje `if not apply` a provede návrat. `--apply` používá `store_true`, tedy bez explicitní volby je false, ale jeho absence sama neprokazuje, že nemohlo dojít k síti nebo DB I/O.

Ve větvi s apply následují volání šifrovacího helperu, dohledání existujícího záznamu, aktualizace či vložení `LibreConnection` a commit. Tento popis ukazuje meze účinků konfiguračních vstupů. Nepřejímá kryptografický algoritmus, právo k účtu, bezpečnost persistence ani plný individuální význam těchto sousedních funkcí. Nic se nespustilo a žádná skutečná účetní data se nečetla.

## Rozsah důkazů

Osm konfiguračních identit má vlastní zdrojový kontrakt a ruční neprovedený scénář. Nejde o osm nových funkcí, doplnění SEM všech sousedních RAW nebo důkaz úplnosti skriptů. Dřívější hlavičkové příklady a soukromé literály nejsou autoritou pro aktuální runtime chování; v čistopisu se neobnovují. Nevzniká nový klinický výpočet ani schválení experimentálních diagnostických výsledků. Všechny příklady zůstávají **NOT_EXECUTED**.
