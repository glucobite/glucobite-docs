# Jak LLU tlačítka volí přihlášení a odhlášení

Dvě obsluhy tlačítek uzavírají zdejší UI vstup k již popsanému přihlášení a odhlášení LibreLinkUp. [Reference](../reference/mobile/debug-llu-prihlasovaci-tlacitka.md) popisuje každý callback zvlášť; [přijatý LLU průchod](../reference/mobile/debug-librelinkup-a-zivotnost.md) zůstává zdrojem pro vlastní službu, kontrolery, ukládání a asynchronní chyby. Tento malý balík algoritmy neopakuje.

## Kdy lze vyvolat login

Pokud `_lluService?.isLoggedIn == true`, tlačítko dostane null `onPressed`. Každý jiný výsledek včetně null služby zvolí closure `() => _lluLogin()`. Vlastní closure nepřebírá email ani heslo jako argument, nezavádí další validaci a znovu nekontroluje příznak. Název „Login & Connect“ označuje vstup do helperu, nikoli potvrzený výsledek spojení.

Popisek v přihlášené větvi čte `_lluStatus`, jinak ukazuje „Login & Connect“. Samotný příznak pro dostupnost tlačítka neprokazuje příjem nového měření nebo dokončené vyhledání spojení. Při probíhajícím volání nevzniká v této closure samostatný busy stav; jeho skutečný průběh je v přijaté metodě.

## Kdy se zobrazí logout

Odhlášení se vykreslí pouze při `_lluService?.isLoggedIn == true`. Closure pak bez explicitních argumentů zavolá `_lluLogout()`. Vlastní řádek nemaže storage, textová pole, log ani instanci služby a nevystavuje bool potvrzení. Konkrétní uklízení a jeho chyby mají samostatný kontrakt. Když se callback už vyvolá, žádnou novou UI podmínku uvnitř netestuje.

## Typy a životnost

Jistý cílový callback je `void Function()` a obě volané metody deklarují `Future<void>`. Tyto dvě věci se nezaměňují za analyzérem zjištěný typ neanotované expression closure. UI target sám nepotvrzuje, že čeká na celou operaci. Žádná vlastní closure není `async`, nemá `await`, `catch`, timeout, cancellation, `mounted` kontrolu nebo generační zámek. To nepopírá jednotlivé kontroly uvnitř dříve přijatých metod.

Obě tlačítka patří do stejné `_loaded` větve obrazovky, ale celý State/build není tímto nově přijat. Dva konkrétní příklady jsou NOT_EXECUTED. Skutečné přihlášení, odhlášení ani zápis do úložiště se při tomto zdrojovém posouzení neověřovaly; skutečné přihlašovací údaje se nečetly. Nový CALC, API ani UID adjacency identita nevzniká.
