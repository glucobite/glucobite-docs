# Připravené snímky demografických voleb profilu

[Průchod](../uzivatel/profil-pohlavi-a-tehotenstvi.md) · [Technický tok](../technika/profil-mobil-demografie.md)

Tři následující podklady jsou připravené scénáře, dosud bez pořízených obrázků. Nepředstavují běh telefonu, vytvořený účet ani skutečná data.

| Kandidát | Příprava a krok | Očekávaný obsah |
|---|---|---|
| MEDIA-PROFILE-DEMOGRAPHY-EMPTY | V odděleném syntetickém prostředí zajistit mapu profilu s oběma klíči null. Otevřít Menu → Pacientský profil, v kroku 3 otevřít nabídku Pohlaví. | Odlišné Neuvedeno a Nechci uvést, viditelná nabídka těhotenství a vysvětlení účelu. |
| MEDIA-PROFILE-DEMOGRAPHY-MALE | Na syntetických datech mít rozepsané female/pregnant, potom v kroku 4 zvolit Muž. Před uložením dokumentovat i návrat na jinou volbu. | Skrytí těhotenství u Muž a možnost návratu předchozí místní volby po změně zpět. Obrázek sám nedokazuje payload null. |
| MEDIA-PROFILE-DEMOGRAPHY-UNKNOWN | Připravit kontrolovaný neznámý String v obou polích a skutečně podloženou odpověď serveru. V kroku 5 zaznamenat zobrazené Neuvedeno a případné odmítnutí následného save bez editace. | Neznámý display není automaticky vyčištěný serverový údaj. Příčinu chyby doplnit až podle konkrétního ověřeného výsledku. |

Před případným pořízením vyplnit skutečný build aplikace, serverový snímek, zařízení/OS, datum, jazyk, téma a velikost písma. Zkontrolovat obsah i metadata obrázku; nezahrnout identitu, skutečné zdravotní údaje, přihlašovací nebo darovací kódy a jiné notifikace. Popisek a alternativní text musí slovně říci, který stav a volbu ukazují. Uživatelům předkládat pouze skutečně pořízené a ověřené snímky.
