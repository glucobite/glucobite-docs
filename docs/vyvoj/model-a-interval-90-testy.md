# Co dokládají regresní testy 90% intervalu Modelu A

[Vývoj](README.md) · [Obecné testování](testovani.md) · [Tok intervalu](../technika/model-a-interval-90.md) · [Reference všech 35 symbolů](../reference/backend/model-a-interval-90-testy.md)

Vlastník: vývoj Modelu A a testů backendu. Platnost: [dokumentované vydání](../zmeny/vydani.md). Soubor test_u7_9_interval_90_2026_10_15.py pokrývá přenos nominálního 90% intervalu od modelového balíku do stínového řádku a následného CSV hodnocení. Obsahuje jedenáct samostatných pytest testových funkcí a jejich pomocné symboly; dvanáctý test (export a hodnocení M4) je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Tento přehled vychází z úplného čtení zdroje; není záznamem nového spuštění této sady.

## Testované souvislosti

| Skupina | Vstup a očekávání | Co důkaz nezahrnuje |
|---|---|---|
| Rekalibrační profil | Konstantní bodový a kvantilové modely; přenos 80/90% mezí a shodné původní predict. | Skutečné váhy, trénování, generalizaci nebo nezávislou správnost kalibrace. |
| Samotný konformní posun | Bod 5,7; 80% meze 4,3−0,4 a 6,9+0,4 mmol/l; 90% meze chybějí. | Dodatečně odhadnutou devadesátku, která zde nemá podklad. |
| Serving | Platné vnoření se přenese; užší, chybějící nebo nekonečné 90% meze se zahodí při zachování platného jádra. | Klinickou vhodnost předpovědi nebo skutečné doručení. |
| Starší prediktor | Prediktor jen s původní trojicí zůstává použitelný. | Dostupnost 90% hodnot u každé historické implementace. |
| Šířková brána | 80% interval široký 4 mmol/l projde i při 90% šířce 9; 80% šířka 6 už překročí limit 5. | Odborné zdůvodnění samotné meze 5 mmol/l. |
| Shadow normalizace | Názvy odpovědi se mapují do ModelInferResult, vnoření se kontroluje, původních osm argumentů konstruktoru zůstává platných. | Databázový commit. |
| Příprava shadow řádku | Jeden syntetický trigger vytvoří řádek s oběma 90% poli; ORM deklaruje nullable. | Skutečný INSERT, omezení PostgreSQL a souběh transakcí. |
| Migrace | Revize 0103 po 0102, dvě pojmenovaná nullable pole a nepřítomnost vyjmenovaných nechtěných operací ve zdroji. | Provedení upgrade/downgrade nebo obecný formální důkaz libovolného migračního grafu. |
| Export a M4 | Ve veřejném souboru není; test je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. | Bootstrap, klinickou výkonnost a naplnění všech podmínek M4. |

Ve skupině serving se několik neplatných dvojic zkouší smyčkou uvnitř jedné testové funkce. Počet dvanáct funkcí proto není počet všech jednotlivých assertů ani větví.

## Pomocné modely a data

Konstantní model vrací předanou hodnotu bez ohledu na vstup. Syntetický vektor příznaků má délku současného FEATURE_NAMES, zadanou kotvu na indexu 0 a sklon na indexu 7, ostatní hodnoty nula. To umožní kontrolovat přenos a rozhraní bez načítání skutečných vah.

Serving vstup tvoří pravidelná CGM historie po pěti minutách. Rozhodný čas je 60 minut od začátku, seznam obsahuje i pozdější řádek v 65. minutě. Původní datový kontrakt má tedy stále rozhodovat kauzálně. Výsledek fake prediktoru je však konstantní, takže tato sada sama neprokazuje všechny větve kauzálního sestavování příznaků.

Shadow test nahradí loader zdrojů, watermarky, triggery, raw historii, model, insert a log. Zachycený řádek v lokální mapě je důkazem připravených polí, nikoli úspěšného uložení. Testové čtení deklarace nullable není totéž jako kontrola schématu běžící databáze.

## Nezávislost očekávání

Test profilu si očekávané intervaly vypočte stejnou produkční funkcí fixed_bounds_from_recalibration_profile, kterou používá ověřovaný tok. Taková kontrola dobře odhalí špatné předání nebo výběr intervalů, ale společná chyba uvnitř kalibrační funkce by mohla zůstat skrytá. Výraz „nezávislý výpočet“ v komentáři proto v této dokumentaci znamená pouze oddělené volání, nikoli nezávislý matematický důkaz.

Příklad CSV má přímo spočitatelný jmenovatel: dva prázdné páry se nezapočtou jako nuly. Deset známých párů, osm pokrytých, dává 8/10 = 80 %. Hodnoticí volání má bootstrap_replicates=0, takže nevytváří důkaz o nejistotě nebo stabilitě výsledku. Nominální 90% interval může mít v konkrétním syntetickém vzorku empirické pokrytí 80 %; samotný název úrovně neurčuje naměřenou četnost.

## Zdrojové kontroly a běh

Pomocník exportních sloupců je přizpůsoben konkrétnímu SQL: vyřízne část COPY/SELECT, zjednoduší poddotaz a rozdělí položky. Není obecným SQL parserem. Migrační test rovněž hledá konkrétní texty a jméno následníka; formátování a jiná ekvivalentní syntaxe mohou vyžadovat jeho údržbu.

Soubor uvádí běh bez hlavního conftest a poskytuje prázdnou setup_schema fixture. To samo nenahrazuje kontrolu všech aplikačních importů a zapisovacích cest. Případné reprodukční spuštění patří do odděleného testového prostředí podle [obecného postupu](testovani.md), se syntetickými daty a určeným dočasným adresářem.

Dokumentace už má samostatných 72 vykonaných izolovaných kontrol vlastní implementace této změny. Jejich rozsah uvádí [technická kapitola](../technika/model-a-interval-90.md). Tento nově dokončený statický popis testového souboru je nezapočítává znovu a nepřebírá tvrzení o předchozím běhu z docstringu jako nový vlastní výsledek. Zkouška skutečných modelových vah, databáze a odborné převzetí mají oddělený stav.
