# Termín kontroly u lékaře v průvodci V2

[První nastavení](../uzivatel/prvni-spusteni.md#termin-kontroly-v-pruvodci) · [Všech 21 definic](../reference/mobile/pruvodce-termin-kontroly.md) · [Navigace](pruvodce-navigace.md) · [Připomínky](pripominky-zivotni-cyklus.md#termin-kontroly) · [Profilový klient](../reference/mobile/profil-klient-a-stav.md)

Krok **Kontrola u lékaře** umožňuje zadat, změnit nebo zrušit datum. Je nepovinný a sám neregistruje bránu požadující termín. Nevytváří rezervaci v ordinaci ani neurčuje vhodný interval vyšetření.

## Umístění a stav

`AppointmentStep` má stabilní ID `appointment`. Registr V2 jej vloží po zásobách a před hodinkami/prstenem. Děděný `showFor` jej nefiltruje. Přihlášení, V1/V2, pohyb a dokončení vlastní [navigace](pruvodce-navigace.md); uložená pozice není uloženým termínem.

Tělo je samostatný `StatefulWidget`. Jeho State drží `_appt` typu `DateTime?` a `_loading` typu `bool`; nezapisuje je do vlastního `WizardCubit`. Načtení začne v `initState`. Přestavba UI jej sama neopakuje. Modul nemá stream, timer, obnovu při resume ani automatický retry.

## Předvyplnění

1. Načte místní mirror přes `UserSettingsService.getNextAppointmentAt`.
2. Jen při `null` zkusí serverový profil. Nenull místní datum má přednost, i když je serverové jiné; krok nekontroluje jeho stáří ani budoucnost.
3. Neprázdný serverový řetězec `next_appointment_at` zkusí parsovat a převést na místní čas. Nejprve přiřadí pracovní datum, pak zapíše mirror a požádá o přeplánování.
4. Při připojeném State ukáže výsledek a vypne načítání.

Chybu fallbacku jen vypíše do debug logu. Selže-li zápis mirroru či plánování až po parse, přiřazené datum se přesto může ukázat. Vnější chyba vypne loading bez uživatelské chybové věty. **Termín nenastaven** tak sám nepotvrzuje prázdný serverový profil. Chybný typ, neparsovatelné datum, nedostupná služba a neúspěšný GET nejsou stejný stav, i když UI je nerozliší.

## Volba a dva významy zrušení

**Vybrat termín** / **Změnit termín** otevře datumový picker. Dolní mez předaná dialogu je nynější datum. Horní je nynější okamžik plus `Duration(days: 365 * 3)`. Výchozí volba je uložený termín, jen pokud je po nynějším okamžiku; jinak nynější okamžik plus 90 dnů. Nad horní mezí se výchozí datum omezí. Pevný blok 1095 dnů není konstrukce téhož kalendářního dne přesně za tři roky. Samostatný výběr hodiny zde není.

Zrušení dialogu vrátí `null` a nic neukládá. Tlačítko **Zrušit termín** na kartě existujícího data naopak bez další otázky zavolá `_save(null)` a zahájí odstranění.

## Pořadí ukládání

```mermaid
sequenceDiagram
  participant U as Krok termínu
  participant L as Místní mirror
  participant N as Připomínky
  participant S as Serverový profil
  U->>U: ihned zobraz datum nebo null
  U->>L: await write nebo delete
  U->>N: await checkAndReschedule
  U--)S: PUT UTC ISO nebo null bez čekání
  Note over U,S: konec _save nepotvrzuje PUT
```

Metoda nejdřív optimisticky změní kartu, pak čeká na místní zápis a přeplánování. Až poté zahájí PUT `/api/v1/profile`: datum převede na UTC ISO, při zrušení pošle explicitní `null`. Serverovou Future neawaituje, profil nečte zpět a nevytváří offline frontu. Logovací `catchError` vrací prázdnou mapu, nikoli potvrzený profil.

Při chybě místního write karta může ukazovat nové datum. Při chybě plánování mirror může být změněný, ale PUT nezačne. Chyba PUT nevrací kartu ani mirror zpět a chybějící odpověď neprokazuje neprovedený commit. Pokud místní odstranění uspělo a serverová změna ne, příští null-mirror fallback může starý serverový termín obnovit.

## Připomínka a zobrazení

Datum má pevný tvar `den. měsíc. rok` bez času a změny pořadí podle jazyka. U nenull hodnoty je podtitulek **Připomeneme 14 a 2 dny předem**. Tento text nečte skutečnou frontu ani oprávnění.

Služba připomínek znovu čte mirror, odečítá pevné 24hodinové bloky a zařazuje jen okamžiky přísně v budoucnu. Při null ruší oba plány. Změny jsou sekvenční; návrat služby nedokládá doručení. [Stávající popis](pripominky-zivotni-cyklus.md#termin-kontroly) rozvádí její vlastní podmínky a důkazní hranici. Nový přezkum kroku jí nepřičítá nové testy.

## Souběh a odchod

Save nezapíná loading ani busy zámek. Po načtení se mohou dvě save překrýt a pořadí koncových místních, plánovacích a serverových účinků není zajištěné. Během prvního loading jsou tlačítka schovaná, proto z tohoto kódu neodvozujeme uživatelskou editaci během prefill.

`_pick` nemá mounted guard po dialogu a `_save` jej nemá před setState. Modul neruší běžící operace při odchodu. `_load` chrání koncové UI, ne všechny předchozí vedlejší účinky. Klíč `next_appointment_at_ms` je v seznamu úklidu účtu; krok však nemá vlastní account namespace nebo kontrolu generace pro již běžící fallback/save. Jde o podmíněnou zdrojovou mez, ne pozorovaný incident.

## Ověření

Celý vlastní soubor o 180 řádcích a 21 existujících identit byl doslovně posouzen 5. listopadu 2026. [Reference](../reference/mobile/pruvodce-termin-kontroly.md) má plné parametry, výstupy, chyby, volající, doslovné výřezy a 31 očekávání `NOT_EXECUTED`. DI, profil, mirror, cleanup a připomínky jsou omezený kontext. Neběžel analyzér, import aplikace, Flutter, úložiště, DB, HTTP, zařízení, sestavení či vykreslení aplikace ani klinické posouzení. [Evidence vydání](../zmeny/vydani.md) samostatně rozlišuje zdroj a instalaci.
