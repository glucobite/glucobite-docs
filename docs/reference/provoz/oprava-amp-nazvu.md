# Oprava HTML entit v textových názvech a popiscích

Skript `backend/scripts/oprava_amp_nazvu.py` hledá textová pole odpovídající vzoru HTML entity, připraví změny přes importovanou sanitizaci a umožňuje náhled, zálohu nebo zápis. Název skriptu neomezuje rozsah pouze na názvy: pevný seznam zahrnuje i poznámky, jednotky a snapshoty. Tato reference popisuje zdrojový tok, nikoli doporučení skript spustit nebo doklad provedené opravy.

**Oblast odpovědnosti:** backend a provozní údržba textových údajů; osobní garant zde není určen. **Dokumentovaný stav:** úplná prostá četba současného souboru dne 6. 11. 2026, 188 řádků, SHA-256 `53094c113a22ee7d2840c0a0efbf838235d367d30ff74e0dafcb4fc9e4346846`. **Stav ověření:** source-only, ručně odvozené větve `NOT_EXECUTED`; bez databázového, souborového nebo aplikačního běhu. Komentáře, docstringy a skutečné hodnoty zůstaly skryté.

<a id="local-pymodule-backend-scripts-oprava-amp-nazvu-py"></a>

## Modul, rozsah a režimy

**Identita:** `LOCAL:PYMODULE:backend/scripts/oprava_amp_nazvu.py`, původ `moduly-python.json#/404`, rozsah 1–188. LOCAL označuje existující discovery záznam, nikoli nově vytvořený kanonický symbol.

Modul importuje knihovny a `normalize_text` / `sanitize_text`, definuje pevný seznam `SLOUPCE`, vzor `_ENTITA_RE` a sedm funkcí. Databázový session factory importuje až `_run`; ostatní importované implementace ani jejich účinky nebyly čteny. Podmínka `__name__ == "__main__"` na řádcích 187–188 volá `main`. Import souboru tedy nevolá vlastní hlavní tok, ale není tím doložena bezúčinkovost závislostí.

Přípustné režimy jsou `nanecisto`, `zaloha` a `ostre`. Náhled stále deklaruje databázové dotazy. Režim zálohy navíc zapisuje úplné dotčené řádky do JSON. Ostrá větev provádí zálohu před aktualizacemi a čeká na commit. Žádný režim zde nebyl spuštěn; výchozí adresář záloh se neuvádí.

### Pevný seznam textových polí

`SLOUPCE` má deklarovaný typ `list[tuple[str, str, str | None, int]]`: tabulka, textové pole, volitelný normalizovaný sloupec a maximální délka.

Čísla v posledním sloupci jsou softwarové limity délky řetězce použité při krácení; nejsou klinickými hodnotami ani popisem skutečných záznamů.

| Tabulka | Textové pole | Volitelný normalizovaný sloupec | Maximální délka |
|---|---|---|---:|
| `meals` | `name` | `name_normalized` | 255 |
| `meals` | `default_portion_unit` | — | 50 |
| `meals` | `notes` | — | 1000 |
| `meals` | `category_snapshot` | — | 100 |
| `meal_aliases` | `alias` | `alias_normalized` | 255 |
| `meal_categories` | `name` | `name_normalized` | 100 |
| `meal_events` | `meal_name_snapshot` | — | 255 |
| `meal_events` | `category_snapshot` | — | 100 |
| `meal_events` | `portion_unit` | — | 50 |
| `meal_events` | `note` | — | 1000 |
| `user_rescue_items` | `name` | — | 80 |
| `user_rescue_items` | `unit_label` | — | 20 |
| `user_rescue_items` | `note` | — | 200 |
| `rescue_events` | `unit_type` | — | 20 |
| `rescue_events` | `note` | — | 200 |

Vzor vybírá ampersand, číselnou desetinnou nebo hexadecimální podobu či pojmenovanou alfanumerickou entitu a závěrečný středník. Shoda vzoru není zárukou, že sanitizace text skutečně změní nebo že umí všechny druhy dekódování. Implementace obou textových helperů není součástí této reference.

<a id="symbol-3d28c6d63e139695"></a>

## `_zapis_zalohu`

**Umístění / identita:** řádky 65–71, `SYMBOL-3d28c6d63e139695`. Rozhraní: `_zapis_zalohu(zaloha_dir, obsah: dict) -> str`.

Použije pravdivý dodaný adresář, jinak interní výchozí adresář. Přes `Path.mkdir(parents=True, exist_ok=True)` připraví cestu. Jméno JSON souboru odvodí z aktuálního UTC časového razítka včetně mikrosekund. Přes `write_text` zapíše `json.dumps` s `ensure_ascii=False`, `indent=1`, `default=str` a kódováním `utf-8`; vrátí cestu jako `str`.

Payload obsahuje úplné dotčené řádky, nikoli jen změněné textové sloupce. Může proto nést citlivé údaje. Žádný skutečný payload ani adresář nebyl čten. Funkce neprovádí vlastní redakci, výlučné vytvoření souboru, atomické nahrazení, následné načtení ani automatickou obnovu. Chyby cesty, vytváření adresáře, serializace a zápisu propagují; selhání zápisu může zanechat částečný soubor. Volá ji `proved` před větví aktualizací.

<a id="symbol-7207714d925a27e4"></a>

## `_ma_updated_at`

**Umístění / identita:** řádky 74–79, `SYMBOL-7207714d925a27e4`. Rozhraní: `async _ma_updated_at(session, tabulka: str) -> bool`.

Předá do `session.execute` dotaz nad `information_schema.columns`: aktuální schéma, parametrizovaný název tabulky a jméno sloupce `updated_at`. Po čekání vrátí `r.scalar() is not None`; jde o přítomnost výsledku, nikoli test pravdivosti skalární hodnoty. Dotaz schéma nemění a funkce nemá vlastní cache ani záchyt chyb. Volá ji ostrá větev `proved` pro množinu dotčených tabulek; databázové a výsledkové chyby se předávají volajícímu.

<a id="symbol-0d65f3b3f05715bf"></a>

## `_najdi`

**Umístění / identita:** řádky 82–102, `SYMBOL-0d65f3b3f05715bf`. Rozhraní: `async _najdi(session) -> list[dict]`.

Prochází `SLOUPCE` v pevném pořadí. Pro každý slot dotazuje `id` a textové pole pod aliasem `hodnota`, filtruje SQL operátorem `~` proti parametrizovanému vzoru a řadí podle `id`. Vlastní dotaz nemá další filtr uživatele, aktivity či smazání. Identifikátory tabulek a sloupců pocházejí z pevného seznamu, zatímco vzor je parametr; nejde o obecné rozhraní pro libovolné klientské SQL.

Na každou nalezenou hodnotu použije importované `sanitize_text` a výsledek zkrátí přes `[:max_len]`. Pokud se výsledek rovná původní hodnotě, položku vynechá. Jinak sestaví návrh s poli `tabulka`, `sloupec`, `id`, `stara`, `nova`, `norm_sloupec`, `nova_norm` a `preskocit`. Pro slot s normalizovaným sloupcem zavolá `normalize_text(nova)`; ostatním nastaví `nova_norm=None`. Prázdný výsledek po `strip` označí k přeskočení. Normalizace tedy může proběhnout i pro návrh následně označený jako prázdný.

Vrací seznam změn, sám nezapisuje zálohu, neaktualizuje řádky a neprovádí commit. Chyby dotazu, rozhraní řádku, sanitizace, krácení či normalizace nejsou zachyceny. Návrhy obsahují staré i nové texty a ID; nemají být zaměňovány za bezpečný anonymní souhrn. Volá ji `proved`.

<a id="symbol-496e51fb2155b6c5"></a>

## `proved`

**Umístění / identita:** řádky 105–153, `SYMBOL-496e51fb2155b6c5`. Rozhraní: `async proved(session, *, rezim: str = "nanecisto", zaloha_dir=None) -> dict`.

Nepřípustný režim vyvolá `ValueError` ještě před hledáním. Po `_najdi` sestaví slovník výsledku: `rezim`, počet `kandidatu`, počáteční `zmeneno=0`, předem označené `preskoceno`, `zaloha=None` a celý seznam `zmeny`. V režimu `nanecisto` nebo bez kandidátů tento slovník rovnou vrátí. Nulový počet kandidátů tedy nevyvolá zálohu ani v ostrém režimu.

### Záloha před zápisem

Pro každou dotčenou tabulku seřadí jedinečná ID kandidátů a načte úplné řádky v pořadí ID. Převádí je přes `dict(r._mapping)` a předá `_zapis_zalohu` spolu s označením skriptu. Záloha zahrnuje i řádky návrhů označených k přeskočení. Dotazy a převody mohou selhat; do té doby se vlastní aktualizace neprovedly. Režim `zaloha` po zápisu souboru vrátí výsledek bez vlastního commitu.

### Ostrá větev a kolize

Nejprve zjistí dostupnost `updated_at` pro dotčené tabulky. Poté pro každý návrh přeskočí pravdivé `preskocit`. Pro ostatní připraví změnu hlavního pole, případně normalizovaného pole a dostupného `updated_at=now()`.

Každý návrh vykonává uvnitř `session.begin_nested()`. Aktualizační podmínka vyžaduje shodné `id` a současnou hodnotu daného sloupce rovnou zachycené `stara`; hodnoty se předávají jako parametry. Pokud se mezitím stará hodnota změnila, dotaz může změnit nula řádků, aniž by vznikl záznam kolize. Vlastní kód po úspěšné větvi přičítá `res.rowcount or 0` do `zmeneno`, bez dalšího omezení nebo deduplikace. Více změněných sloupců jednoho řádku proto není automaticky počet jedinečných opravených záznamů.

`IntegrityError` z této vnitřní větve označí návrh jako přeskočený s názvem třídy původní chyby a připojí jej do `preskoceno`; pokračuje dalšími návrhy. Ostatní chyby propagují. Po dokončení smyčky čeká jednou na `session.commit()` a vrátí výsledek, i když byly všechny návrhy přeskočeny. Atomické a rollback záruky vnořeného kontextu a celé session jsou věcí nepřečtené implementace, ne novým výsledkem této četby.

Záloha zůstává vytvořena i při pozdější chybě aktualizace nebo commitu. Skript nemá automatickou obnovu ze zálohy, vlastní retry ani celkový explicitní rollback. Nejde o osvědčení bezpečnosti změn či správnosti importované textové normalizace. Volá jej `_run`.

<a id="symbol-c5080fe0bb2d8b6e"></a>

## `_vypis`

**Umístění / identita:** řádky 156–167, `SYMBOL-c5080fe0bb2d8b6e`. Rozhraní: `_vypis(v: dict) -> None`.

Tiskne souhrn, každý návrh včetně tabulky, sloupce, ID a starého i nového textu, označení přeskočení a případnou cestu zálohy. Další výpis závisí na režimu nebo přítomnosti kandidátů. Neprovádí vlastní redakci citlivých textů. Hodnoty skutečných výpisů zde nebyly čteny ani vytvořeny.

Nevrací datový výsledek, nemění databázi a nemá vlastní záchyt chyb klíčů, formátování nebo stdout. Volá ji `_run` až po návratu `proved`; výpis tedy může selhat i po úspěšném commitu. Text na konzoli není nezávislou kontrolou persistence.

<a id="symbol-c8a216e2bc742de1"></a>

## `_run`

**Umístění / identita:** řádky 170–174, `SYMBOL-c8a216e2bc742de1`. Rozhraní: `async _run(rezim: str, zaloha_dir: str) -> None`.

Uvnitř funkce importuje `AsyncSessionLocal`, otevře jediný asynchronní kontext session, čeká na `proved` a jeho výsledek předá `_vypis` ještě uvnitř téhož kontextu. Nepřidává vlastní commit, retry nebo handler. Chyby importu, otevření, provozu i ukončení session a výpisu se předávají volajícímu. Cleanup a rollback při selhání závisí na importované implementaci, která nebyla čtena.

<a id="symbol-a107696d031cafd2"></a>

## `main`

**Umístění / identita:** řádky 177–184, `SYMBOL-a107696d031cafd2`. Rozhraní: `main() -> None`, procesní argumenty přes `argparse`.

Parser odvozuje popis z první řádky docstringu; její obsah nebyl zpřístupněn. Volby `--zaloha` a `--ostre` používají `store_true`, `--zaloha-dir` předává cestu s neprůhledným interním defaultem. Přítomné `--ostre` má přednost i při současném `--zaloha`; bez ostré volby rozhoduje příznak zálohy, jinak je zvolen `nanecisto`. Funkce volá `asyncio.run(_run(rezim, a.zaloha_dir))`.

Nápovědu, chyby argumentů a ukončení deleguje parseru; pozdější chyby nemají vlastní záchyt. Ani režim náhledu není dokladem, že lze nástroj bez následků importovat nebo spustit proti libovolnému prostředí.

## Ručně odvozené větve — NOT_EXECUTED

Shoda entity, kterou sanitizace nezmění, nevytvoří návrh. Prázdný změněný text vytvoří přeskočený návrh; v zápisových režimech se jeho řádek může dostat do zálohy. Jedna kolize integrity neznamená přerušení všech dalších návrhů, jiné chyby ale nejsou tímto handlerem pokryty. Selhání výpisu po návratu `proved` nemůže být vydáváno za neprovedený commit. Tyto příklady nebyly provedeny nad soubory, skutečnými záznamy ani databází.

Současný fyzický hash odpovídá historickému descriptoru. Tato shoda sama neobnovuje staré per-ID signatury, AST, komentáře či runtime výsledky. Zachovány jsou existující identity; nevzniká nový alias, klinický výpočet ani automatický zápočet pokrytí.
