# Inicializátor jazykového balíčku backendu

**Vlastník oblasti:** backend / vývoj reportového jazyka.  
**Stav ověření:** celý současný dvouřádkový modul ručně přečten 6. listopadu 2026; source-only, `NOT_EXECUTED`. Docstring zůstal neprůhledný a žádný modul se neimportoval.

[Reference](../README.md) · [Jazyk reportu](../../technika/jazyk-reportu.md) · [Reference jazykových helperů](jazyk-reportu.md)

<a id="local-pymodule-backend-locales-init-py"></a>
## `backend/locales/__init__.py`

**Existující klíč:** `LOCAL:PYMODULE:backend/locales/__init__.py`. **Původní modulový ukazatel:** `pracovni/registry/moduly-python.json` → `/97`. Jde o katalogovou identitu modulu, nikoli nové kanonické ID nebo funkci.

| Zdrojový snímek | Hodnota |
|---|---|
| Úplný rozsah | `1–2`, celý soubor |
| Velikost | `58` bajtů |
| SHA-256 | `01673bae1ea5cf49241e1e4bdd1ca7b7c4ad919cfc26558fb6cba4bd39020365` |
| Vlastní callable | `0` |

**Účel a rozhraní současného obsahu.** Inicializační soubor vymezuje evidovanou hranici balíčku `backend/locales`. V tomto snímku obsahuje pouze jediný modulový docstring na prvním řádku a prázdný druhý řádek. Není to nulový soubor. Vlastní obsah přidává jen modulový popisek; nemá explicitní import, exportní přiřazení, funkci, třídu ani volání. Text popisku nebyl potřebný k tomuto výkladu a necituje se.

**Vstupy a výstup.** Modul nemá vlastní parametry nebo volatelné rozhraní a nevrací doménový výsledek. Nevytváří překladový slovník ani sám nepředává jazykovou volbu. Docstring je popisná metadata modulu; není konfigurační čtečkou nebo potvrzením obsahu ostatních katalogů.

**Účinky a chyby.** Vlastní tělo neobsahuje příkaz čtení souboru, sítě, prostředí, zápisu stavu nebo volání importované knihovny. Nemá vlastní chybovou větev, catch, cache či úklid. To se vztahuje pouze k tomuto souboru; obecný mechanismus importu, nadřazený balíček nebo externí importovací hooky nebyly přezkoumány ani vykonány.

**Životní cyklus a návaznosti.** Docstring leží na úrovni modulu. Tento inicializátor ve vlastním zdroji nenačítá `cs.py`, `en.py` ani jiné členy adresáře. Které vnější části balíček importují a jak skutečně vybírají jazyk reportu, tento omezený řez nezjišťoval. Odkazy výše slouží jako kontext jazykové komponenty; nepředstavují nové přijetí jejích helperů, katalogových hodnot nebo runtime chování.

**Příklady a ověření.** Test vlastního callable rozhraní je `NOT_APPLICABLE`, protože žádný vlastní callable není. Nebyl proveden import, test, parser/AST ani čtení jiného zdroje, datového JSON nebo konfigurace. Tato reference neprokazuje, že se libovolný import celé aplikace provede bez účinků či chyb, ani že je veřejný report v konkrétním jazyce dostupný.

## Identita a platnost

Výběr vycházel z pěti přesných zbývajících neprázdných modulových položek původního C1 seznamu: tento modul měl nejmenší uloženou velikost. Současná vlastní četba znovu doložila `58` bajtů, dva řádky a výše uvedený otisk; účel se neodvozoval z názvu souboru nebo adresáře. Celý současný soubor odpovídá uloženému deskriptoru stejné cesty `/files/357` v místním manifestu. Ten má datum zachycení 23. října 2026 a název snímku `SNAPSHOT-2026-10-24-REMAINING-DELTA-REVIEWED`; jde o dva různé časové údaje.

Zachovává se existující `LOCAL` klíč a původní pointer. Nevzniká alias, nové kanonické ID, nová funkce ani čtenářské schválení ostatních modulů. Případná přesná historická vazba prvního RAW capture na souborový otisk se tím nedoplňuje. Nová dokumentace platí pouze pro vlastní přečtený dvouřádkový inicializátor a uvedený zdrojový snímek.

## Katalogy `cs.py` a `en.py`

Oddíly výše platí pro inicializátor. Následující dva oddíly popisují katalogy balíčku podle zdroje na HEAD `741875cd1`. Počty klíčů jsou ze statického rozboru literálů (přiřazení a volání `update` na nejvyšší úrovni); žádný modul se neimportoval a texty se necitují.

<a id="local-pymodule-backend-locales-cs-py"></a>
## `backend/locales/cs.py`

**Existující klíč:** `LOCAL:PYMODULE:backend/locales/cs.py`. **Původní modulový ukazatel:** `pracovni/registry/moduly-python.json` → `/98`. Jde o katalogovou identitu modulu, nikoli nové kanonické ID nebo funkci.

| Zdrojový snímek | Hodnota |
|---|---|
| Úplný rozsah | `1–3761`, celý soubor |
| Velikost | `306424` bajtů |
| SHA-256 | `4fa268c26f0ba5df8de2950d564f7dc10cae622e7e0132a342860ff3e1bb3e09` |
| Vlastní callable | `0` |

**Účel a obsah.** Český zdrojový katalog serverových textů. Na nejvyšší úrovni má jen modulový docstring, konstantu `MEDICAL_TEXT_VERSION` s hodnotou `2026-07-p05.v1` a dva slovníky. `MESSAGES` má 188 klíčů a `REPORT_TEXTS` 2792 klíčů; oba vznikají přiřazením a postupnými voláními `update`. Žádný klíč není v souboru dvakrát. Nemá import, funkci ani třídu.

**Kdo ho čte.** `backend/utils/i18n.py` importuje `cs` i `en` (ř. 19). `MESSAGES` je katalog překladače `Translator`; čeština je výchozí jazyk a záložní zdroj klíče, který v jiném jazyce chybí. `REPORT_TEXTS` je zdrojová strana náhrad v `localize_report_html`; český report se vrací beze změny. `MEDICAL_TEXT_VERSION` vrací `medical_text_version`. Docstring stanoví pravidlo: text, který klienti porovnávají nebo ukládají, se nesmí tiše přepsat.

**Meze.** Hodnoty textů se zde necitují ani nehodnotí; jazyk reportu vysvětluje [reference jazykových helperů](jazyk-reportu.md).

<a id="local-pymodule-backend-locales-en-py"></a>
## `backend/locales/en.py`

**Existující klíč:** `LOCAL:PYMODULE:backend/locales/en.py`. **Původní modulový ukazatel:** `pracovni/registry/moduly-python.json` → `/99`. Jde o katalogovou identitu modulu, nikoli nové kanonické ID nebo funkci.

| Zdrojový snímek | Hodnota |
|---|---|
| Úplný rozsah | `1–3575`, celý soubor |
| Velikost | `301980` bajtů |
| SHA-256 | `5486b6ff81b4b23cda7c65454d5a635fc4bc2f67f589981b3dc08a2b21a26e7d` |
| Vlastní callable | `0` |

**Účel a obsah.** Anglický katalog serverových textů. Na nejvyšší úrovni má jednořádkový docstring, stejnou konstantu `MEDICAL_TEXT_VERSION` (`2026-07-p05.v1`) a slovníky `MESSAGES` (188 klíčů) a `REPORT_TEXTS` (2792 klíčů), vzniklé stejně jako v `cs.py`. Množiny klíčů obou slovníků se s `cs.py` přesně shodují. Nemá import, funkci ani třídu.

**Kdo ho čte.** Tentýž import v `backend/utils/i18n.py`. Pro jazyk `en` vybírá `Translator` hodnoty z `en.MESSAGES`. `localize_report_html` nahrazuje v HTML reportu český fragment z `cs.REPORT_TEXTS` anglickým fragmentem se stejným klíčem. `medical_text_version` pro `en` vrací konstantu tohoto souboru.

**Meze.** Shoda klíčů neprokazuje úplnost ani správnost překladu a nic neříká o tom, kdy a komu se anglický report zobrazí.
