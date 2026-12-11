# Čtení uložených aplikačních chyb — reference

[Reference](../README.md) · [Serverový sběrač chyb](../backend/serverovy-sber-chyb.md) · [Logování a redakce](../backend/logovani-a-redakce.md)

**Vlastník oblasti:** vývoj backendu a diagnostiky chyb. **Dokumentovaný stav:** 6. listopadu 2026. **Ověření:** celé současné zdrojové tělo přečteno ručně, `SOURCE_ONLY / NOT_EXECUTED`. Skript, importy, SQL, databáze ani dešifrování nebyly spuštěny; skutečné uložené chyby, logy, klíče a prostředí nebyly otevřeny.

`scripts/diagnostika/precti_zapsanou_chybu.py` je asynchronní čtečka vybraných záznamů z tabulky `app_error_log`. Obsahuje dvě vlastní funkce: funkci pro zkrácení textu a asynchronní hlavní funkci. Dotazy, zobrazení metadat a omezené vynechání klíče jsou popsány jako programové chování, nikoli výsledek čtení skutečných chyb nebo potvrzení úplné anonymizace.

| Současný zdroj | Rozsah | SHA-256 |
|---|---|---|
| `scripts/diagnostika/precti_zapsanou_chybu.py` | 126 řádků, 4 972 bajtů | `0031b127b8df40ecc2fbe7e140f7b9d35aa4d4402b72f533b274cd663d6dfd4d` |

Tři existující evidenční klíče znamenají dvě funkce a LOCAL kontext modulu, ne tři testy. Starý celosouborový popisovač se od současného liší. Shodný počet řádků a stejné číselné meze funkcí nedokládají shodné původní tělo nebo novou platnost starého významového důkazu. Žádný nový kanonický identifikátor ani alias se nevytváří.

<a id="local-pymodule-scripts-diagnostika-precti-zapsanou-chybu-py"></a>
## Modul, vstupy a životní cyklus

**Kontext:** `LOCAL:PYMODULE:scripts/diagnostika/precti_zapsanou_chybu.py` · **Rozsah:** 1–126.

Na úrovni modulu jsou importy standardních `asyncio` a `json`, tuple `ZAMLCENE_KLICE`, dva SQL texty a deklarace funkcí. Vlastní databázový a kryptografický import je až uvnitř `main`. Vytvoření coroutine samotným voláním `main()` její tělo neprovede. Pod podmínkou `__name__ == "__main__"` teprve `asyncio.run(main())` zahájí jeho vykonání. Zde se nic z toho nespouštělo.

Vlastní soubor nemá parser argumentů příkazové řádky ani přepínače pro účet, databázovou cestu či výstup. Konkrétní připojení a kryptografické prostředí deleguje importovaným částem, jejichž těla a nastavení zůstávají mimo tento rozsah. Program sám neotvírá místní soubor s logem ani nezapisuje soubor s výsledkem; zamýšleným výstupem je stdout. To není záruka absence vedlejších účinků v importovaných implementacích.

<a id="symbol-60c2f084c54b5508"></a>
## `_zkrat` — text a následné zkrácení

**ID:** `SYMBOL-60c2f084c54b5508` · **Umístění:** 70–74 · **Ruční rozhraní:** `_zkrat(hodnota: object, strop: int = 700) -> str`.

Řetězec použije přímo. Jinou hodnotu nejprve celou serializuje přes `json.dumps(..., ensure_ascii=False)`. Pokud je délka výsledného textu nejvýše `strop`, vrátí celý text; jinak vrátí prefix `text[:strop]` a pevný marker ` ...(zkraceno)`.

Limit se týká délky Python řetězce, nikoli počtu bajtů, grafických znaků nebo paměti při serializaci. Marker má čtrnáct znaků a připojuje se navíc: `strop` není maximální délkou celého vráceného textu. Nejprve proběhne serializace, teprve potom zkrácení. Zkrácený JSON proto nemusí být platným JSON dokumentem. Řetězcový vstup se neescapuje, takže může obsahovat i nové řádky.

Funkce nemá vlastní kontrolu limitu ani zachytávání chyb. Neplatný typ limitu, neserializovatelná hodnota nebo cyklus v datech mohou vyvolat výjimku; nulový či záporný limit se samostatně neodmítá. Výsledkem při úspěchu je `str`, bez I/O a bez redakce citlivých údajů.

Volá ji `main`: pro detail jiného typu než slovník použije výchozích 700 znaků; pro slovníkový klíč `message` předá 200 a pro ostatní nevynechané klíče 900. Tyto limity jsou softwarová pravidla výpisu, nikoli bezpečnostní nebo klinické limity.

<a id="symbol-2adca5fd85935de1"></a>
## `main` — načtení a výpis vybraných chyb

**ID:** `SYMBOL-2adca5fd85935de1` · **Umístění:** 77–122 · **Ruční rozhraní:** asynchronní `main() -> None`, bez explicitních argumentů.

Při skutečném vykonání coroutine lokálně importuje `sqlalchemy.text` jako `sql`, `database.AsyncSessionLocal` a `utils.field_crypto.decrypt_json`. Jejich implementace nebyly čteny ani spouštěny. Následuje `async with AsyncSessionLocal() as db` a dva postupně očekávané dotazy, nikoli souběžné úlohy.

| Dotaz | Přesný vlastní výběr a odběr výsledku |
|---|---|
| `DOTAZ` · 49–57 | Tabulka `app_error_log`, čas `occurred_at > now() - interval '48 hours'`, `error_kind NOT LIKE 'SyncDuplicate%'`, pořadí `occurred_at DESC`, limit 30. Výsledek se odebírá přes `.mappings().all()`. |
| `DOTAZ_ZAMLCENE` · 62–67 | Stejná tabulka a 48hodinová podmínka, tentokrát `error_kind LIKE 'SyncDuplicate%'`; `count(*)` jako `kolik` a součet `occurrence_count` s nulovou náhradou jako `vyskytu`. Odběr je `.mappings().one()`. |

Vzorek `SyncDuplicate%` je konkrétní softwarový filtr nad druhem chyby. Počet řádků a součet výskytů jsou dvě různé veličiny. Výběr není souhrnem celé historie ani všech druhů chyb; vlastní SQL nemá explicitní uživatelský filtr. Pokud by druh chyby měl hodnotu SQL `NULL`, nelze jej bez dalšího počítat do jedné z těchto větví `LIKE`/`NOT LIKE`. Existenci takových dat ani schéma nulovatelnosti tento rozsah neověřuje.

Oba výsledky se načtou uvnitř databázového kontextu. Ten se opustí před prvním tiskem a před voláním dešifrování. Správu transakce a uvolnění zdrojů deleguje kontextovému správci; soubor nemá vlastní explicitní `close`, `commit` nebo `rollback`. Nelze z něj samotného odvodit společný atomický snímek obou výběrů nebo zaručené chování cizí implementace při chybě.

### Rozhodování nad načteným výsledkem

1. Vytiskne `kolik` a `vyskytu` z druhého dotazu. Ten se tedy provede i tehdy, když první seznam nemá žádné řádky.
2. Při prázdném prvním seznamu vypíše zprávu a vrátí `None`. Znamená to prázdný konkrétní výběr, nikoli důkaz absence všech uložených chyb.
3. U každého vybraného řádku nejprve vytiskne metadata: `id`, `occurred_at`, `created_at`, `app_version`, `source`, `severity`, `error_kind`, `error_code`, `http_status`, `endpoint`, `screen` a `occurrence_count`. Časy přebírá z mapy výsledku, bez vlastní převodní funkce časové zóny.
4. Až potom předá pole `detail` do `decrypt_json`. Výsledek `None` vede ke zprávě a pokračování dalším řádkem. Nejde o obecné zachycení výjimky z dešifrování.
5. Detail jiného typu než slovník vypíše přes `_zkrat` s výchozím limitem a pokračuje dalším řádkem.
6. U slovníku seřadí klíče. Přesný klíč nejvyšší úrovně `stack` pouze označí jako vynechaný; ostatní hodnoty zkrátí s limitem pro `message` nebo ostatní klíče a vytiskne.

Vynechání `stack` se nevztahuje na vnořené stejnojmenné klíče, neslovníkový detail ani ostatní metadata a hodnoty. Zkrácení nemění jejich citlivost. Výpis proto není úplnou anonymizací či obecnou kontrolou soukromí. Skutečný detail nebyl pro vznik reference otevřen ani dešifrován.

### Návrat, chyby a účinky

Při dokončení funkce vrací implicitně `None`, stejně jako při prázdném výběru. Nemá vlastní číselnou politiku exit stavů; případné chování procesu řídí `asyncio.run` a propagované výjimky. Není zde obecný `try/except`: selhání importu, session, dotazu, odběru jedné mapy, dešifrování, řazení klíčů, serializace nebo stdout může ukončit tok. Například navzájem neporovnatelné typy slovníkových klíčů mohou selhat už při `sorted(detail.keys())`.

Účinky vlastního řízení jsou zamýšlená čtení databázových záznamů, předání detailu externímu dešifrování a tisk. Vlastní SQL jsou výběry; nejde o ověření chování serveru nebo oprávnění na skutečném připojení. Volající je pouze uvedená větev hlavního modulu v tomto souboru; skutečné provozní používání tím doloženo není.

## Ručně odvozené větve — NOT_EXECUTED

Ruční očekávání zahrnují krátký a dlouhý řetězec, serializovatelný a neserializovatelný objekt, prázdný výběr po obou dotazech, detail `None`, neslovníkový detail, vynechání `stack`, různé limity a propagaci chyb. Ani jedna větev zde nebyla vykonána. Doložen je celý současný zdroj a oba vlastní kontrakty, bez skutečného SQL, logů, importů, kryptografického běhu, nových ID nebo obnovení historických významových kontrol.
