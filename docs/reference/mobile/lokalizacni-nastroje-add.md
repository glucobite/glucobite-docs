# Přidání překladových dávek

[Reference](../README.md) · [Vývojový postup](../../vyvoj/lokalizacni-nastroje.md) · [Původ textů a verzí](../../vyvoj/lokalizace-a-verzove-konstanty.md)

Celý zdroj `mobile/tool/l10n_add.py` je přečtený. Tato reference popisuje jednu vlastní funkci main. V tomto souboru nejsou pojmenované vnořené funkce. Používá původní inventurní identity; nástroje ani aplikace nebyly při dokumentaci spuštěny. Přesná deklarace níže je oddělena od vysvětlení a obsahuje jen hlavičku funkce.

<a id="symbol-b7c9571827721001"></a>
## `main`

**ID:** `SYMBOL-b7c9571827721001` · **Zdroj:** `mobile/tool/l10n_add.py:30–106`

```python
def main(paths):
```

**Účel:** Připraví dávku nových překladových klíčů pro tři jazyky a mimo validační režim přepíše ARB a vyvolá generátor.

**Vstupy a typy:** paths: seznam cest a případné --validate. Každý JSON má být seznam objektů s key, cs, en, sk a volitelnou mapou placeholders: jméno → String/int. Čte současné tři ARB.

**Výstup:** V --validate vypíše počty a vrátí None; při shromážděných chybách ukončí proces kódem 1. Běžná cesta po zápisech vrátí až po úspěchu subprocess generátoru.

**Postup:** Odebere všechny přesné --validate, spojí položky v pořadí cest, načte ARB do OrderedDict. Kontroluje opakovaný klíč dávky, regex klíče, typy placeholderů, neprázdné tři texty a regexem rozpoznané placeholdery. Nepoužité metadata odmítá pouze u cs. Klíč přítomný v en přeskočí jen při shodě tří textů, jeho metadata neporovnává. Po celé této kontrole buď končí bez zápisu, nebo po jazycích připojí text a metadata, ověří výsledný JSON a zapíše; nakonec spustí l10n_gen.py stejným Pythonem.

**Souborové a jiné účinky:** Čte dávky a tři ARB; běžná cesta přepisuje cs, en, sk s LF a poté může přes generátor přepsat čtyři Dart soubory. I bez nových klíčů může upravit koncové mezery/nový řádek a spustit generátor.

**Chyby a meze:** Nevaliduje obecný tvar seznamu/objektu, typ key ani jména placeholderů samostatně: mohou nastat KeyError/TypeError/AttributeError. JSON/IO/assert chyby a selhání subprocess nemají vlastní catch. Shoda textů neověří metadata; kolize existujícího cs/sk textu či @key při chybějícím en klíči může vytvořit duplicitní JSON položky. Validní JSON neznamená bez duplicit.

**Volající a návaznosti:** Vlastní __main__ předává sys.argv[1:]; zdrojová nápověda a vývojář jej mohou spouštět ručně. Žádné ověřené přímé volání z běhové aplikace.

**Čas a souběh:** Celá logická validace položek předchází běžným zápisům, ale serializace a zápisy každého ARB i pozdější subprocess nejsou transakce. Pozdější selhání nechá dřívější změny; žádný zámek proti souběžné úpravě souborů.

## Související vlastní nástroje

[Přidávání](lokalizacni-nastroje-add.md) · [Checker](lokalizacni-nastroje-check.md) · [Generátor](lokalizacni-nastroje-gen.md)

## Modulové hodnoty a regexové vazby

Tyto položky jsou související data, nikoli další raw funkce.

| Položka | Přesná deklarace | Význam |
|---|---|---|
| `HERE` | `HERE = os.path.dirname(os.path.abspath(__file__))` | Absolutní složka tohoto helperu, základ odvozených cest. |
| `L10N` | `L10N = os.path.normpath(os.path.join(HERE, '..', 'lib', 'l10n'))` | Sousední mobile/lib/l10n; není přebírána z libovolného cwd. |
| `LOCALES` | `LOCALES = ['cs', 'en', 'sk']` | Pořadí cs, en, sk určuje také pořadí zápisů. |
| `KEY_RE` | `KEY_RE = re.compile(r'^[a-z][A-Za-z0-9]*$')` | Regex pro nové textové klíče; nepředstavuje obecnou validaci Dartu. |
| `PH_RE` | `PH_RE = re.compile(r'\{\s*([A-Za-z_][A-Za-z0-9_]*)\s*[,}]')` | Regexový odhad jména za { před čárkou či }; není plný parser zprávy. |
