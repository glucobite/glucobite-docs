# Reference omezení jazyka veřejného reportu

[Reference](../README.md) · [Přístup a jazyk](../../technika/report-vstupy.md) · [Uživatelský postup](../../uzivatel/report-a-sdileni.md)

Dvě nové funkce U15 řídí veřejný report, stav přípravy a návod k tisku. Aktuální výstup je český. Anglické katalogy jsou přítomné ve zdroji, jejich dostupnost tím není potvrzená. Přezkum 20. října zahrnuje 43 izolovaných kontrol jazykových helperů a původních těl veřejných handlerů; token, profilový dotaz, cache, renderer a provozní služby mají výslovné paměťové náhrady.

## Modul `backend/routers/report_html.py`

<a id="symbol-aae500f8b15b3601"></a>
### `_jazyk_reportu`

**ID:** `SYMBOL-aae500f8b15b3601` · **Umístění:** `backend/routers/report_html.py:315–320`

```python
_jazyk_reportu(locale: str | None) -> str
```

Vrací jazykový identifikátor pro předběžné zpracování tří vymezených vstupů v modulu `report_html.py`. Tento popis neobnovuje celé PDF cesty, `export_report.py` ani skutečně nasazený report.

**Vstup a výsledek:** Argument `locale` je povinný, jeho hodnota může být `None`. Ve čteném zdroji je `REPORT_EN_POVOLENO = False`; funkce proto při běžném návratu okamžitě vrací `"cs"` a hodnotu vstupu nenormalizuje. Příznak je konstantou zdroje, nikoli volbou telefonu, hlavičkou nebo proměnnou prostředí. Hypotetická pravdivá větev deleguje na `normalize_locale(locale)`; vymezený kontext tohoto callee pracuje s `cs`/`en`, regionálními tagy a výchozí hodnotou `"cs"`. Není tím potvrzená dostupnost anglického reportu.

**Chyby a účinky:** Tělo nemá vlastní `raise` ani `try`/`except`. Neprovádí token-validation, DB, síť, render ani zápis. Při neaktivní anglické větvi se normalizér vůbec nevolá; při hypotetickém povolení se jeho případné chyby neodchytávají. Funkce sama proto není obecnou zárukou náhradní hodnoty při libovolné chybě.

**Volající a ověření:** V tomto vymezeném čtení ji volá `_jazyk_pred_overenim`. Dne 6. 11. 2026 byla obě malá těla pouze staticky přečtena a případy ručně odvozeny (`NOT_EXECUTED`). Izolované RAM kontroly z 20. října zůstávají datovaným historickým důkazem své tehdejší revize; neopakovaly se a nejsou novým vykonáním aktuálního zdroje.

**Souvislosti:** [Omezení jazyka a návaznosti](../../technika/report-vstupy.md), [obecné překlady](../../technika/jazyk-reportu.md), [tři veřejné operace](../../api/operace/report_html.md).

<a id="symbol-c9f20bdd6a88a1a5"></a>
### `_jazyk_pred_overenim`

**ID:** `SYMBOL-c9f20bdd6a88a1a5` · **Umístění:** `backend/routers/report_html.py:323–325`

```python
_jazyk_pred_overenim(request: Request) -> str
```

Určí jazyk pro tři přečtené vstupní ostrůvky tohoto modulu před jejich místním voláním token-validation. Název ani jazykový výsledek nejsou bezpečnostním ověřením odkazu.

**Vstup, pořadí a výsledek:** Povinný `request` má anotaci `Request` z FastAPI. Nejprve se vyhodnotí `resolve_locale(request=request)` a teprve jeho výsledek se předá do `_jazyk_reportu`. Profil ani explicitní locale se tomuto resolveru nepředávají; v této vazbě čte `request.headers` a klíč `accept-language`, jinak používá výchozí `"cs"`. Při normálním průchodu aktuální zdrojová brána výsledek změní na `"cs"` i pro anglickou hlavičku.

**Chyby a účinky:** Hlavička a resolver se vyhodnocují i při `REPORT_EN_POVOLENO = False`. Pokud toto dřívější čtení nebo jeho callee vyvolá výjimku, tělo ji neodchytí a nevrátí místo ní automaticky češtinu. Funkce sama nic nezapisuje, neověřuje token, nečte profil z DB ani nevykresluje report.

**Vymezení volajících a ověření:** Přečtené jsou pouze ostrůvky u `get_html_report_status:1829`, `get_html_report:1884` a zdejšího `get_pdf_report:1993`; helper v nich stojí před místním `try` a následným `_validate_token`. Implementace ověřovače, ostatní části těchto handlerů, jiné PDF/export cesty, frameworkové závislosti a nasazení se tím nepřezkoumávají. Revize 6. 11. 2026 je pouze statická (`NOT_EXECUTED`); starší izolovaná zkouška s běžným Starlette `Request` zůstává historická a nebyla obnovena.

**Souvislosti:** [Omezení jazyka a návaznosti](../../technika/report-vstupy.md), [obecné překlady](../../technika/jazyk-reportu.md), [tři veřejné operace](../../api/operace/report_html.md).


