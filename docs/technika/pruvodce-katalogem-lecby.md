# Katalog léčby hypoglykémie v průvodci

[Reference všech 43 deklarací](../reference/mobile/pruvodce-katalogem-lecby.md) · [Gramáž a její původ](../medicina/zachranne-sacharidy.md)

**Časový kontext (5. listopadu 2026):** [Přijatá evidence vydání](../zmeny/vydani.md#run5-nenasazeno) dokládá backend 1.53.0 a majitelem hlášenou instalaci APK 1.42.0+56 z 1. listopadu; od 4. listopadu backend 1.54.0 a hlášenou instalaci APK 1.43.0+57. Případné zmínky o APK 1.41.0+55 a backendu 1.52.0 označují starší srovnávací stavy. Datum a rozsah původního zdrojového přezkumu zůstávají zachované. Doklad instalace nepotvrzuje všechny popsané větve, zařízení ani nasazení pozdějšího pracovního stromu run7.

`RescueStep` je nepovinný krok s ID `rescue`. Skutečný registry `buildWizardV2Steps` jej vloží mezi sensor lifetime a profile a filtruje přes `showFor(ctx)`. Kontext sestavený při init shellu obsahuje `hasRescueCatalog` podle GetIt registrace. To je podmínka zařazení kroku, nikoli kontrola serveru nebo průběžný observer změn DI. Vlastní tělo má navíc optional lookup a umí skončit loading i bez služby.

## Nepovinnost a načtení

Getter optional vrací true. Controller vyhledává první optional krok a shell z něj odvozuje možnost dřívějšího dokončení; obě skutečné cesty dopředu respektují společnou bránu. Tento rescue modul však žádnou bránu neregistruje, nevyžaduje neprázdný katalog a sám nepodmiňuje pokračování známou gramáží. Navigační progres ukládá identitu kroku, nikoli seznam položek nebo důkaz dokončené editace.

Tělo zahájí `_load` přes unawaited. Nejprve přečte items a suggestions z cache a odblokuje UI, potom awaituje `refresh(force: true)`, jeho bool ignoruje a opět přečte cache. Vlastní catch chybí; komentář o všem fail-open se nepřebírá jako absolutní záruka všech chyb UI. Dvě čtení nejsou atomický snímek. Návrhy se filtrují pouze podle přesné shody klíče s vlastními položkami. Text o nedostupné nabídce se zobrazí při prázdných obou seznamech, takže sám neprokazuje konkrétní síťovou chybu.

Edukační how/warn karty vykreslují dodané lokalizační řetězce. Vlastní modul nevolá výpočet dávky ani COB a nevkládá záznam podané léčby. Z varovné věty se ale nestává nezávislý důkaz úplné izolace všech výpočtů v celé aplikaci nebo nové klinické schválení. To vyžaduje samostatné doložené vazby příslušných modulů.

## Návrhy, identita a výchozí položka

Přidání vlastní položky vytvoří `custom_<microsecondsSinceEpoch>`, prázdné jméno a default při prázdném katalogu. Tento časový formát není důkaz globální UUID jedinečnosti. Přijetí serverového návrhu zachová jeho klíč, typ a další metadata a pouze nastaví isDefault podle prázdnosti aktuálního seznamu. V obou případech se otevře stejný rychlý editor. Samotné klepnutí ještě nic nepřijímá a neověřuje.

Po nenull návratu editoru `_addOrEdit` z tehdejších items vytvoří next, nahradí první stejné itemKey nebo přidá. Na rozdíl od plné stránky nastavení zde nejsou vlastní smyčky odznačující jiné výchozí klíče; normalizaci deleguje katalogové službě. Ta zachovává první výchozí položku ve vstupním pořadí. Současný server při vadném vstupu s více výchozími klíči vybírá jinak; společný invariant nejvýše jednoho defaultu proto není důkaz totožného výběru. Jde o již popsaný kontext služby, ne nový duplicitní incident.

Vlastní tile ukazuje známou gramáž s varováním při false gramsVerified nebo unknown v chybové barvě. Check ikona sama neznamená ověření gramáže. Návrhový tile nemá stejné verified upozornění; zobrazuje pouze název, gramy nebo unknown a add ikonu. Typ, poznámku a výchozí příznak zde uživatel neupravuje. Delete tato obrazovka nenabízí.

## Přesná smlouva rychlého editoru

Editor předvyplní name a unit přímo, gramový text jen při hasGrams přes `_fmtGrams`. Formát má nula desetinných míst pro přesné celé číslo, jinak jedno místo. Tento text se následně znovu parsuje při Save, takže uložení bez ruční změny může převzít zkrácenou hodnotu. Funkce stejného názvu v nastavení má samostatnou původní identitu; shoda názvu nebo těla sama neslučuje deklarace do aliasu.

Jediná explicitně blokující chyba je prázdné otrimované jméno. TextField má maxLength 80 pro jméno a 20 pro jednotku, ale `_save` délky sám nekontroluje. Prázdná jednotka dostane `ks`. Ve starším APK 1.41.0+55 gramy procházejí `double.tryParse(trim.replaceAll(',', '.'))` a prázdné, neplatné, nulové i záporné gramy se přes `clearGrams: true` vymažou na null bez vlastní chybové zprávy. V popsaném kódu run5 (úprava `5ce11cc20`, [run5: doložené nasazení](../zmeny/vydani.md#run5-nenasazeno)) to platí jen pro prázdné pole; nečitelné, nulové nebo záporné číslo ukáže chybu z `chybaGramuLecbyHypo`, vypne Uložit a dosavadní gramáž zůstane ([reference](../reference/mobile/pruvodce-katalogem-lecby.md#symbol-ae1ad2ac6b4cbf7d)). Zachová se pouze nenull hodnota větší než nula. Předchozí hodnota se v takovém případě nezachová jen kvůli nullable parametru copyWith.

Rychlý editor nemá switch verified. Každý Save s kladnou parsovanou hodnotou nastaví `gramsVerified=true`, včetně nezměněného předvyplněného návrhu. Neznámá hodnota nastaví false. Typ, itemKey, isDefault, sortOrder a note se dědí z původní položky. Příznak tedy označuje výsledek konkrétní UI akce; není nezávislým měřením obalu ani důkazem klinické správnosti. Katalogová entita při pozdějším sourceFor rozlišuje declared/catalog právě podle tohoto příznaku. Tento krok sám ale žádné gramy léčby nebo sourceFor neukládá.

Stejně jako plný editor nemá rychlý Save explicitní finite kontrolu ani serverovou mez 500 g na jednotku. Kladných 501 místní rozsahový guard neblokuje, zatímco `RescueItemIn` deklaruje gt0/le500 a dědí `allow_inf_nan=False`. Je to staticky doložený rozdíl smluv, ne nově vykonaný Dart/Pydantic/HTTP případ. Zde se netestovala přijatelnost konkrétních nefinite textových literálů.

## Perzistence a souběh

První setState po návratu editoru zobrazí optimistický seznam před await optional save. Nemá postawait mounted guard, rollback ani busy serializaci. Při null službě může zůstat jen místní zobrazení. Po save následuje nový DI lookup, cache čtení a mounted rebuild. Vybrané guardy neznamenají, že všechny dřívější kroky mají ochranu životnosti; zánik State před prvním postawait setState je podmíněná mez, nikoli prokázaný produkční pád.

Callbacky přidání a editace používají unawaited a nepřidávají vlastní catch. Dokončený Future služby či zavřený editor není serverový ACK: služba některé chyby řeší uvnitř a má vlastní dirty/revizní/generační logiku. Vlastní krok neposkytuje trvalou transakci, diagnostiku sync stavu nebo atomickou vazbu na změnu účtu. Neznámá gramáž se neodhaduje a absence katalogové hodnoty se nesmí změnit na nulu.

## Stav ověření

Vlastník oblasti:mobil a evidence léčby. Celý vlastní modul a všechny jeho individuální významy prošly zdrojovým přezkumem a jeho nezávislou kontrolou 24.10.2026. Nevykonávala se aplikace,Flutter test,prefs,SQL,HTTP ani zařízení. Popis souběhu je podmíněný rozbor kódu,nikoli potvrzený provozní incident nebo klinické schválení.

[Společný kontrakt obou odlišných editorů](nastaveni-katalogu-lecby.md#calc-rescue-catalog-editors) zachovává jejich různé ověřovací a mazací chování.
