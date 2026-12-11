# Datový kontrakt DataSourceOut

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Jeden zdroj tak, jak ho vidí mobil — registr + záměr + fakt + stav.

``intent`` / ``set_by`` / ``updated_at`` jsou ``None``, když se uživatel
k tomuhle zdroji nikdy nevyjádřil (řádek v ``user_data_sources`` neexistuje).
⛔ Server nedoplňuje ``use`` — „nic neřekl" a „řekl používám" jsou dva
různé stavy a pro studii/model má ten rozdíl význam.

``state`` ∈ ok · stale · never_arrived · pending · not_connected ·
not_used · paused · unknown (rozhodovací strom v routeru).

``hint`` = rada z registru (``reconnect_hint``) — ⭐ JEN když je co řešit
(``stale`` / ``never_arrived``), jinak ``None``. Rada u zdroje, který
funguje, je šum a vycvičí uživatele rady ignorovat.

🌐 ``hint_key`` — JAZYK RADY (2026-09-10, aditivní pole)
────────────────────────────────────────────────────────
``hint`` je věta natvrdo **česky** (registr ji nepřekládá — serverová
i18n vrstva umí jen cs/en a slovenštinu mobil do profilu posílá jako
``en``). Anglicky/slovensky mluvící uživatel tedy v „Co s tím?" viděl
češtinu. Řešení = **server posílá KLÍČ, mobil překládá**:

* ``hint_key`` = stabilní klíč téže rady z registru
  (``WearableSourceSpec.reconnect_hint_key``, např. ``oura_open_app``).
  Mobil má text v ``mobile/lib/l10n/app_{cs,en,sk}.arb`` pod
  ``dataSourceHint<CamelCase(hint_key)>`` a ⭐ **preferuje klíč**.
* ⭐ Kontrakt: ``hint_key`` je vyplněné **přesně tehdy**, když je vyplněné
  ``hint`` (tytéž stavy ``stale`` / ``never_arrived``); jinak obě ``None``.
  ⛔ Nikdy prázdný řetězec — „nepřišlo" a „přišlo prázdné" nesmí být
  dva stavy (registr ``hint_key_for`` to zaručuje).
* ⛔ ``hint`` se NEMĚNÍ a NEPŘEKLÁDÁ: starší APK (≤ 1.3.0+5) ho ukazuje
  doslova a dostane byte-identicky totéž co před touhle změnou. Novější
  APK ho použije jako fallback, když ``hint_key`` nezná (wearable přidaný
  do registru dřív, než ho appka umí přeložit) nebo když nepřišel
  (starší server).
* ⛔ Server podle jazyka NIC nerozhoduje — ``Accept-Language`` mobil
  neposílá a profil slovenštinu neumí; jediné místo, které jazyk
  uživatele opravdu zná, je mobil.

🪤 DVA ČASY, KTERÉ SE PLETOU — ``since`` ⛔ NENÍ ``last_data_at`` (W-4, 2026-09-09):

* ``since``        = **„od kdy to MÁM"** — kdy uživatel zdroj PŘIPOJIL
                     (vznik tokenu / spárování). Roste jen při novém
                     připojení. Správný pro ``pending`` („připojeno před
                     2 dny, čeká na první data") a ``never_arrived``.
* ``last_data_at`` = **„kdy to naposledy něco POSLALO"** — kdy naposledy
                     DORAZILA data z toho zdroje (kotva čerstvosti z
                     registru: HR vzorek / konec spánku / minutový vzorek
                     Garminu). Správný pro „data chodí (před 3 min)" u
                     ``ok`` / ``stale``.

Přesně tahle záměna se stala: mobil ukazoval ``since`` jako „data chodí
(před X)" a uživatel s 200 dní starým tokenem a čerstvými daty viděl
„před 200 dny". Server kotvu celou dobu znal a zahazoval ji.

``last_data_at`` je ``None``, když kotva není k dispozici: zdroj čerstvost
neměří (Health Connect), kotva selhala, nikdy nic nedorazilo, nebo se
pro tenhle stav nevykresluje (``not_connected``; u ``not_used`` /
``paused`` viz ``receiving_anyway`` níž). ⛔ NIKDY se nedopočítává
z ničeho jiného — ``null`` je pravdivější než odhad.

⭐ ``receiving_anyway`` — ROZPOR „řekl nepoužívám, ale data CHODÍ" (G1, 2026-09-09)
────────────────────────────────────────────────────────────────────────────
Zadání majitele doslova: *„chodí data z Garminu, ale máte vypnuté jejich
používání"*. Je to rozpor mezi tím, co uživatel ŘEKL (``intent``), a tím,
co se DĚJE (kotva čerstvosti). Pravidlo pozitivní detekce: pojistka hlídá
STAV („odpovídá si to?"), ⛔ ne příznak selhání — a mlčet o rozporu by byla
táž chyba jako dřív falešné poplachy, jen z druhé strany.

Přesná definice (router ``derive_receiving_anyway``)::

    receiving_anyway = intent ∈ ('dont_use', 'pause')
                       AND last_data_at is not None
                       AND last_data_at > updated_at      # 🪤 klíčová podmínka
                       AND data jsou ČERSTVÁ (⛔ ne stale podle registru)

⭐ Na co se mobil může spolehnout:

* ``receiving_anyway`` je ``False`` u KAŽDÉHO zdroje se ``state`` ∉
  {``not_used``, ``paused``} — u používaného zdroje rozpor nedává smysl.
* ``state`` je i při rozporu pořád PŘESNĚ ``not_used`` / ``paused``.
  ⛔ Žádný nový stav — je to doplňková informace k témuž stavu, ⛔ ne stav
  sám (jinak kombinatorický výbuch a rozbitá doktrína tří stavů).
* ``last_data_at`` u ``not_used`` / ``paused``:
    - ``receiving_anyway=True``  ⇒ VYPLNĚNO (mobil píše „naposledy před X"),
    - ``receiving_anyway=False`` ⇒ ``null`` (mobil ho tam nekreslí a nemá
      se čemu divit — v DB klidně leží data z doby PŘED volbou).
* Rozlišení textu ``pause`` („hodinky jsou zpátky, obnovit hlídání?") vs
  ``dont_use`` je NA MOBILU — server jen říká fakt.
* ⛔ Rozpor NEVRACÍ zdroj do coverage / source-freshness / reportu a
  ``watch`` se NEMĚNÍ. Je to informace pro uživatele v appce, ⛔ ne důvod
  začít zase hlídat.
* FAIL-SAFE: selhání výpočtu ⇒ ``False`` (falešné ticho < pád endpointu).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `key` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `label` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `intent` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `set_by` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `updated_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `connected` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `state` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `since` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `last_data_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `receiving_anyway` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `hint` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `hint_key` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Ověřený význam

Výstup obsahuje key,label,intent,set_by,updated_at,connected,state,since,last_data_at,receiving_anyway,hint,hint_key. Connected je trojstav a časy mohou býtNone; receiving_anyway defaultFalse. State je obecný str, nikoli uzavřený enum. Watch se neposílá samostatně. Párovost rady a jejího klíče zajišťuje builder, ne Pydantic validator.

[Úplný API kontrakt](../operace/data_sources.md) · [Stavová pravidla](../../technika/stavy-zdroju-api.md) · [Reference](../../reference/backend/stavy-zdroju-api.md).
