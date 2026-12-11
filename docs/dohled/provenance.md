# Provenance: původ a čas odpovědi

[Dohled](README.md) · [Ovládání a stáří údajů](ovladani.md) · [Přehled](prehled.md)

**GUIDE-DOHLED-PROVENANCE.** Položka **Provenance** zpřístupňuje metadata odpovědi přehledu. Pomáhá zjistit, zda se díváte na živý výstup, artefakt či jiný zdroj a ke kterému času se vztahuje. Není to historie změn jednotlivého pacientského záznamu ani audit všech stránek.

1. Otevřete **Provenance**.
2. Zkontrolujte stav načtení a verzi rozhraní.
3. Porovnejte čas vytvoření, rozhodný čas a čas načtení. Samotný nový čas načtení nezaručuje čerstvá zdrojová data.
4. Při nesouladu otevřete odpovídající stránku a její vlastní zdrojový panel; Provenance načítá pouze přehled.

| Pole | Co znamená |
|---|---|
| `schema_version` | Verze obálky interního rozhraní; klient vyžaduje `admin-dashboard-api-v1`. |
| `source_kind` | Deklarovaný původ: provozní měření, artefakt, dokument, smíšený zdroj nebo nedoložené měření. |
| `generated_at` | Kdy byla vytvořena odpověď. |
| `as_of` | K jakému času se odpověď vztahuje. Klient z něj také odvozuje stáří. |
| `freshness` | Stav čerstvosti, například fresh, aging, stale nebo unknown. |
| Načteno | Čas, kdy dohled přijal a připravil data pro stránku. |

Stránka uvádí pořadí podkladů od provozního měření přes kód a ověřený artefakt po datovaný dokument. Toto pořadí nezaručuje, že každý konkrétní údaj byl nezávisle ověřen. Například obálka s aktuálním `as_of` může uvnitř obsahovat starý čas posledního úspěchu plánované úlohy.

Při neplatné smlouvě odpovědi klient vytvoří náhradní obálku neznámého stavu a bez dat, přičemž její časové značky mohou být aktuální. Aktuální datum tak není důkazem úspěšného získání hodnot. Při stáří přes patnáct minut nebo neplatném rozhodném čase běžný klient označuje odpověď jako starou; skrytý stav `suppressed` zachovává.

Není co ukládat ani vracet. Úspěchem je dohledat původ a rozhodný čas konkrétního výstupu. Pokud původ nelze určit, zachovejte označení neznámého stavu a pokračujte kontrolou klienta a backendu.

**Kontrola:** `provenance.html`, route `/provenance`, `DashboardApiClient._validate_envelope/_is_stale/_unknown_envelope`; čtení 7. 10. 2026, bez návštěvy provozní instance.

Původní vykreslení potvrdilo, že šest metadat zůstává i při neznámém zdroji bez dat. [Technický výklad](../technika/dohled-modely-a-puvod.md) a [reference šablony](../reference/dohled/provenance-stranka.md) oddělují toto diagnostické zobrazení od důkazu úspěšného načtení.
