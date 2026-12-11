# Odkud pochází ukázkový katalog

[Reference SeedData](../reference/mobile/vychozi-ukazkovy-katalog.md) · [Repository a detail jídla](detail-jidla-repository-tok.md) · [Technická příručka](README.md)

Ukázkový katalog je statická sada ve zdroji. Čtení `SeedData` poskytne data; teprve výslovné volání jiného objektu by mohlo zapsat lokální katalog. To je důležité při vysvětlování prázdného katalogu po instalaci: samotná přítomnost těchto konstant není příslib automatického doplnění.

## Deklarace, konzument a start aplikace

1. `SeedData.categories` deklaruje šest map kategorií. `SeedData.meals` deklaruje deset map jídel. Obě pole mají typ `static const List<Map<String, Object>>` a nepotřebují instanci třídy.
2. Existující `MealRepositoryImpl.seedIfEmpty` je čte až při vlastním volání. Vyhodnotí kategorie v databázi a případné inserty řeší ve své transakci. Jeho podrobné podmínky, chyby a souběh zůstávají v [přijatém popisu repository](../reference/mobile/katalog-jidel-repository.md#symbol-d2542499c4a563a4).
3. `configureDependencies` vytvoří a registruje repository. Dřívější podmínka a `await mealRepo.seedIfEmpty()` na řádcích 118–120 jsou komentář. Registrace sama tento krok neprovádí.

Rozbor neprokazuje, co bylo v konkrétní již nainstalované databázi. Nepřevádí komentář o dřívějším chování na novou historickou událost ani na výsledek dnešní instalace. Jiné doložené výskyty v testovacích souborech nejsou produkční startup cestou; testy nebyly spuštěny ani nově kontrolovány.

## Co statická sada zaručuje a co řeší až okolí

Pole jsou konstantní data, nejsou cache serveru nebo profilu. Nemají účetní filtr, aktuální datum, lokalizační volbu, opakování požadavku, refresh, chybu připojení ani synchronizační stav. Konkrétní fixture názvy a hodnoty nejsou v této dokumentaci přenášeny.

Mapy kategorií poskytují klíče `name`, `nameNormalized`, `color`, `icon`, `sortOrder`. Mapy jídel poskytují `name`, `category`, `defaultPortionUnit`, `defaultPortionValue`. Konzument očekává konkrétní typy a váže kategorii podle názvu. To není cizí klíč ani normalizační algoritmus uvnitř `SeedData`. Zde také nevzniká lokální nebo serverové ID a nenastavují se časy vytvoření či změny.

Zdrojový `Object` není přísné DTO jednotlivé mapy. Samotná třída nevaliduje chybějící klíče, jednotky, porce, názvy nebo výživovou úplnost. Její obsah není léčebný postup ani ověřený nutriční katalog. Výjimky při převodu a pravidla zápisu patří konzumentovi. Soukromý prázdný `SeedData._()` pouze omezuje konstrukční API; není to spouštěcí hook, singleton ani příkaz k založení katalogu.

## Ruční scénáře a hranice ověření

- **SEED2-01 (`NOT_EXECUTED`):** Samotné přečtení obou statických polí má poskytnout zdrojové kolekce. Nevkládá řádky a neprokazuje šest či deset řádků v databázi.
- **SEED2-02 (`NOT_EXECUTED`):** Jiná Dart knihovna nemá veřejný vstup `SeedData._()`. Pro použití statických dat nepotřebuje instanci; konstruktor neprovádí inicializační tok.

Vlastní zdroj byl přečten jako úplná strukturální bezpečná podoba s vynechanými fixture řádky; konkrétní hodnoty nebyly nově schvalovány ani opisovány. Nebyla spuštěna aplikace, seedovací metoda, transakce, databáze ani test. Přijaté významy repository a jeho transakčního callbacku zůstávají samostatným převzatým kontextem bez nového data jejich kontroly.
