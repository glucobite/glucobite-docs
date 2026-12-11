# Ruční přestavba a přehodnocení jídel

[API](README.md) · [Průběh přestavby](../technika/prestavba-historie-jidel.md) · [Exportovaný kontrakt](operace/bolus_calculator.md)

Tyto dvě operace opravují odvozenou historii přihlášeného účtu. **Přestavba** znovu načte a sestaví vstupy protokolu; **přehodnocení** znovu posoudí jeho existující vstupy. Nejsou zaměnitelné při řešení pozdě doručené dávky.

## `POST /api/v1/bolus-calculator/backfill`

Operace vyžaduje administrátora a pracuje s jeho vlastním `current_user.id`. Nemá parametr pro libovolného cílového pacienta. Query parametr `days` má výchozí hodnotu 90 a meze 1–365. Vybere interval od nynějška minus daný počet dní bez horní meze, provede společnou přestavbu a zvláštní zneplatnění protokolů smazaných jídel.

| Pole odpovědi | Význam |
|---|---|
| `status` | Řetězec `completed`, i když dílčí souhrn obsahuje chyby |
| `protocols_created` | Zachovaný název pro `prestaveno`; zahrnuje i obnovu již existujících protokolů |
| `outcomes_evaluated` | Souhrnný počet započtených hodnocení |
| `errors` | Počet chyb běžné přestavby a náhradního hodnocení |

Příklad syntetické odpovědi s dílčí chybou:

```json
{"status":"completed","protocols_created":1,"outcomes_evaluated":0,"errors":1}
```

Klient má kontrolovat `errors` a uložený výsledek, ne pouze slovo `completed`. Samostatný počet zneplatnění smazaných jídel se v této odpovědi nevrací. Chyba výběru nebo jiná nechráněná výjimka může operaci přerušit po již dokončené části práce; nejde o jedinou transakci celého období.

## `POST /api/v1/bolus-calculator/reevaluate-protocols`

Vyžaduje přihlášeného uživatele. Nevyžaduje administrátora a vybírá jen jeho vlastní protokoly. Query parametry `reset_null` a `reset_all` určují režim:

| `reset_all` | `reset_null` | Režim | Výběr pro přímé přehodnocení |
|---|---|---|---|
| false | true, výchozí | `null_only` | Starší než čtyři hodiny, již vyhodnocené, `success=NULL` |
| true | libovolně | `smart_all` | Všechny protokoly starší než čtyři hodiny, nejprve reset výsledkových polí |
| false | false | `pending_only` | Přímé přehodnocení se vynechá |

Ve všech třech režimech nakonec proběhne ještě jedno volání společného `evaluate_pending_outcomes` pro čekající protokoly. Operace tedy neroztočí neomezenou smyčku celé fronty. „Starší“ se zde měří podle `created_at` protokolu, přesná rovnost čtyř hodin nestačí.

| Pole odpovědi | Význam |
|---|---|
| `reset` | Čítač resetů v přímém přehodnocení; v režimu `null_only` bývá nula |
| `recalculated` | Čítač návratů přímého hodnotitele, bez nového sestavení vstupů |
| `reevaluated` | Počet z jednorázového zpracování čekajících plus úspěchy/neúspěchy přímého průchodu |
| `nelze_posoudit` | Počet tohoto stavu z přímého průchodu |
| `mode` | Jeden ze tří výše uvedených režimů |

Příklad: jeden původně nehodnotitelný protokol lze nyní posoudit a jeden čekající protokol uspěje v následném průchodu. Odpověď může být:

```json
{"reset":0,"recalculated":1,"reevaluated":2,"nelze_posoudit":0,"mode":"null_only"}
```

Každý přímý protokol má vlastní commit. Chyba jednoho se zaloguje a další se zpracovávají dál. Čítače se však zvyšují před commitem, takže při jeho selhání mohou zahrnout neuložený výsledek. Vnitřní počet `chyba` se samostatně v odpovědi endpointu nevrací. Na konci je navíc commit mimo ochranu jednotlivých protokolů; jeho chyba může vystoupat k volajícímu.

## Klienti, oprávnění a ověření

V prohledaném mobilním zdroji nebyl nalezen přímý klient podle názvu `reevaluate-protocols`. Tyto endpointy proto nejsou v uživatelské příručce prezentovány jako doložené tlačítko telefonu. Automatické reakce na změny používají přímo společnou službu přes serverové hooky, nikoli tato ruční HTTP volání.

Původní těla obou handlerů byla vykonána nad syntetickými závislostmi společně s testy přestavby. Deklarace oprávnění a query mezí byla přečtena a je v exportovaném kontraktu; skutečná autentizace ani HTTP integrační průchod se při tvorbě dokumentace nespouštěly. Podrobné chybové a transakční souvislosti uvádí [technická kapitola](../technika/prestavba-historie-jidel.md).

[Navazující 107 kontrol routeru](../technika/bolus-router.md) doplnilo původní ASGI cestu, meze days a skutečnou require_admin nad syntetickou rolí. JWT, skutečný účet a provozní přestavba nebyly provedeny; dřívější důkazy služby se tím nepřepisují.
