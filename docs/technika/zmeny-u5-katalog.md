# Původ katalogové položky: import, návrh AI a potvrzení člověkem

[Technická příručka](README.md) · [API katalogu](../api/katalog-a-kategorie.md) · [Formát a schémata](../reference/backend/katalog-format.md) · [Importní služba](../reference/backend/katalog-import.md) · [Handlery](../reference/backend/katalog-routery.md) · [Platnost vydání](../zmeny/vydani.md)

Backend 1.38.0 rozšiřuje katalog o evidenci původu položek navržených AI a jejich potvrzení člověkem. Projektová evidence dokládá nasazení 12. října 2026 a majitel následně hlásí průchod uložením a potvrzením v APK 1.28.0+38. [Platnost vydání](../zmeny/vydani.md) rozlišuje tyto záznamy od izolovaných kontrol níže a od pokračující technické revize mobilního asistenta.

## K čemu původ slouží

Položka katalogu obsahuje referenční porci a nutriční údaje. Pole `source` uchovává značku, odkud položka vznikla nebo jak ji klient označil. Samo neověřuje správnost sacharidů či jiných živin, neobsahuje bibliografický zdroj a nedokládá odborné posouzení. Tato změna nepřidává nový vzorec dávky ani síťové volání poskytovatele AI do importní cesty.

Serverové schéma běžného `POST /api/v1/meals/` stále nepovoluje hodnotu `ai`. Nová hodnota se zapisuje přes přísný import. Dosavadní ruční přenos JSONu podle [uživatelského návodu](../uzivatel/import-katalogu.md) a rozpoznávání slova „(odhad)“ v názvu jsou jiné mechanismy. Značka v názvu není totéž jako databázové pole `source`.

## Založení přes import

`POST /api/v1/meals/import` má nový query parametr `source` s hodnotami `import` nebo `ai`; výchozí hodnota je `import`. Tělo zůstává obálkou formátu v1. Pole `source` přidané přímo do obálky odmítne kontrola neznámých polí. Neplatná hodnota query se odmítá strukturální validací; přímé volání služby má navíc vlastní `ValueError` ještě před přístupem k repository.

| Situace | Výsledek pro původ |
|---|---|
| Nová přijatá položka, parametr vynechán | `import`. |
| Nová přijatá položka se `source=ai` | `ai`. |
| Existující duplicita přeskočena | Původ zůstává beze změny. |
| Duplicita s doplněním prázdných hodnot | Doplní se povolené hodnoty, původ existující položky se zachová. |
| `dry_run=true` | Vyhodnocení bez založení, změny původu, auditu a commitu. |

Validace názvů, porcí, konečných čísel, vztahů maker, osobního limitu a duplicit se používá i pro původ AI. Zvolený původ přibyl do souhrnného auditu `meal.imported` a dokončovacího logu. K dílčím chybám, savepointům a finálnímu commitu platí dosavadní [průchod importem](katalog-a-kategorie.md).

## Výslovné potvrzení

`PUT /api/v1/meals/{meal_id}` nově přijímá `source: "manual"`. Jiné neprázdné hodnoty, včetně `ai` a `import`, jeho vstupní model nepřijme. Vynechání pole nebo `null` znamená původ nepřipravovat ke změně.

Před běžnou úpravou router vyhledá položku s odpovídajícím ID a vlastníkem, včetně neaktivních. Jen jestli má původ `ai`, změní v session původ na `manual` a připraví audit `meal.ai_confirmed` se starou a novou hodnotou. U jiného původu, cizího či chybějícího záznamu tato příprava nic nemění. Další běžná úprava stále ověřuje své podmínky: neaktivní položku bez výslovné obnovy odmítne, chybějící či cizí vrátí jako nenalezenou.

Příklad platného těla pro vlastní AI položku:

```json
{"source": "manual"}
```

Toto tělo je platné i bez změny čísel. Server tedy důvěřuje výslovnému signálu klienta; nekontroluje, zda člověk provedl porovnání hodnot. Jde o evidenci potvrzení, nikoli automatickou kontrolu nutriční nebo klinické správnosti. Příprava neprovádí vlastní commit; ukládání sdílí commit `MealService.update`. Skutečný SQL rollback a souběžné potvrzování dvou požadavků při tvorbě dokumentace vykonány nebyly.

## Přenos, kompatibilita a ztráta značky

`MealRead` vrací source jako text, ale exportní soubor v1 jej neobsahuje. Export a opětovný standardní import proto nejsou úplným přenosem původu AI. Doplnění staré duplicity se řídí jejím dosavadním původem, nikoli původem právě importovaného souboru.

Starší handler parametr `source` nedeklaruje a starší model úpravy jej neobsahuje. Nový klient proto nesmí považovat pouhé HTTP 200 za důkaz podpory AI původu; musí posoudit skutečně vrácený stav a nasazenou verzi. Hlášený průchod aktuálním APK a jeho otevřené body shrnuje [evidence vydání](../zmeny/vydani.md); vlastní pravidla mobilního asistenta se posuzují samostatně.

## Ověření a časová platnost

Rozdíl tří modulů byl porovnán s dřívější revizí a s aktuálními otisky. Bylo sladěno 34 dřívějších karet a přibyla karta `_potvrdit_ai_puvod`. Původní schémata, importní logika a vybrané původní handlery prošly 41 izolovanými kontrolami se syntetickými daty a výslovnými paměťovými náhradami repository, session a auditu. Ověřeny jsou také zachování původu duplicit, odmítnutí neplatných hodnot, vlastnictví, pořadí přípravy a chyby navazující úpravy.

Kontrola query používala skutečnou anotaci handleru, nikoli celý HTTP server. Nebyla použita skutečná databáze, účet, AI služba ani telefon. Původní běh zachytil soubory ještě jako pracovní změnu; následný commit obsahuje stejné ověřené bajty. Datum 12. října v komentáři zdroje nenahrazuje doložené datum commitu 11. října.


## Mobilní náhled a fronta potvrzení

[Úplný mobilní formát](mobilni-katalog-format.md) rozlišuje běžný import a zdrojAi. Asistentovy existující duplicity nelze doplnit pomocí fill_empty; nové položky dostanou zdroj_ai. Zdroj importu se do JSON obálky nevkládá.

ZaraditUpravuJidlaKatalogu nejprve v transakčním callbacku vyhledá staré potvrzení update_ai_potvrzeno pro stejné místní ID, potom smaže původní meal i meal_rozdil a vloží jednu novou operaci. Novější běžná úprava proto neztratí dříve čekající potvrzení. Příznak se zachová i ze staré trvale odmítnuté položky, protože dotaz nefiltruje počet pokusů.

UpravaJidlaKataloguPayload pošle source:manual právě při potvrzeniAi. Normální úprava source vynechá. Makra posílá včetně explicitních null, pokud nejsou mimo rozsah; sacharidy mají vlastní jednodušší kontrolu. [Šest samostatných karet](../reference/mobile/katalog-potvrzeni-sync.md) popisuje vstupy, chyby i vynechávání polí.

Přečtená navazující _pushUpravyJidelKatalogu odvozuje potvrzení z operace fronty a považuje HTTP 200/201/204 za úspěšnou odpověď. Kontrola neodeslanaPoleKatalogu porovnává vybrané nutriční hodnoty a kategorii, ale neporovnává source. Úspěch na starší nekompatibilní serverové verzi proto sám nedokládá převedení původu na manual. Celý tento síťový průchod nebyl novými 16 kontrolami vykonán; kontrolovaly tři původní helpery s výslovnými paměťovými náhradami, nikoli skutečný Drift rollback nebo HTTP.

[Místní potvrzení v telefonu](potvrzeni-ai-hodnot.md) doplňuje přesné podmínky odstranění štítku a doloženou mezeru mezi uložením položky a zařazením do fronty.
