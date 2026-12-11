# Hlavička osobního výzkumného exportu

[Vývoj](README.md) · [Osobní data B](model-b-data.md) · [Audit M0](model-b-m0.md) · [Reference](../reference/backend/model-b-m0.md)

ID: `SEC-RESEARCH-EXPORT-MANIFEST`. Celý modul `backend/services/research_export_manifest.py`, podle [snímku V1](../zmeny/vydani.md). Ručně vytvořená složka CSV je samostatná kopie dat. Nemůže automaticky převzít pozdější změnu souhlasu z databáze, pokud k ní výzkumný skript nemá přístup. Proto vstupní brána vyžaduje čas vytvoření exportu, záznam ověření souhlasu, zákaz použití potlačeného účtu a otisky všech CSV.

Modul pouze čte. Nepřistupuje do DB, souhlas neuděluje a nepotvrzuje jeho současný stav na serveru. Ověřuje úplnost a konzistenci předané hlavičky. Chybějící nebo neověřitelná podmínka vyvolá `ResearchExportManifestError`, potomka ValueError, s důvodem a odkazem na postup nového exportu. Oprava hlavičky bez nového ověření skutečného souhlasu by nebyla řešením popsaného problému.

## Požadovaná pole

Vedle CSV musí ležet `export_manifest.json`. Formát je JSON objekt v UTF-8 s možným BOM. Následující tabulka vysvětluje požadavky; neobsahuje skutečný souhlas a nelze ji použít jako potvrzení hotového exportu.

| Pole | Požadavek |
|---|---|
| manifest_version | Přesně `glucobite-research-export-manifest-v1`. |
| export_schema_version | Verze očekávaná volajícím adaptérem; výchozí `model-b-m0-export-v2`. Nestačí shoda názvů CSV. |
| created_at | ISO čas s pásmem. Stáří nejvýše 30 dní, nejvýše 10 min do budoucnosti kvůli odchylce hodin. |
| subjects | Neprázdný seznam jedinečných účtů. Výchozí profil očekává přesně množinu `{1}`, odpovídající ručnímu osobnímu exportu tohoto projektu. |
| subjects[].user_id | Kladné celé číslo, nikoli bool. |
| subjects[].consent_purpose | Přesně `model_training`. |
| subjects[].consent_status | Přesně `granted`. |
| subjects[].consent_checked_at | ISO čas s pásmem, vzdálený od created_at nejvýše 24 hodin v obou směrech. |
| subjects[].training_suppressed | Přesně JSON false. True, null, chybějící nebo jiný typ je odmítnut. |
| files | Neprázdná mapa jmen CSV na `sha256:` a 64 malých hexadecimálních znaků. Musí obsahovat všechny CSV ve složce a všechny uvedené soubory musí existovat. |

Výchozí `{1}` není odvozeno z obsahu CSV při každém běhu. Je to očekávaný profil konkrétního exportního postupu. Brána odmítne hlavičku k jinému účtu, ale sama neprochází obsah řádků a neověřuje, zda exportující člověk skutečně vybral správný účet. Programové volání může předat jinou expected_user_ids; současný M0 používá výchozí profil.

## Časové meze

Přesně 30 dní starý export ještě projde, starší o další okamžik už ne. Čas vytvoření o přesně 10 minut v budoucnosti se toleruje; 11 minut už ne. Souhlas ověřený přesně 24 hodin před nebo po created_at projde, vzdálenější ne. Kontrola tedy sama nevyžaduje `consent_checked_at ≤ created_at` ani `≤ okamžik běhu`; vyžaduje časovou blízkost k deklarovanému vytvoření.

Povolené stáří omezuje životnost ručního balíku, ale není důkazem, že mezitím nepřišlo odvolání souhlasu. Pole v JSON jsou deklarace exportního postupu; modul nemá elektronický podpis ani živé spojení se souhlasovou databází. Výzkumný proces musí zajistit pravdivost údajů při přípravě exportu.

Čas now lze předat pro reprodukovatelné ověření; jinak se vezme aktuální UTC. Parametr max_age může programový volající změnit, zatímco tolerance hodin a vazba kontroly souhlasu jsou konstanty modulu. Hlavička neobsahuje mechanismus automatického prodloužení platnosti.

## Vazba na všechny soubory

Jméno musí být prostý název bez `/` a `\` a s koncovkou `.csv`. Každý další CSV ve složce, který hlavička nezná, zastaví kontrolu. Stejně tak chybějící uvedený soubor, změna jediného bajtu nebo nesprávný tvar hashe. Otisk se čte po blocích 1 MiB. Soubory v podsložkách nejsou součástí tohoto seznamu.

Hlavička tak nemůže zůstat beze změny při přidání dalšího CSV nebo úpravě exportu. Naopak nemá za úkol potvrzovat podpis autora nebo pravdivost každého zdravotního řádku. Přítomnost CSV zjišťuje pomocná funkce `export_dir_has_data`; úplnost nutných tabulek poté kontroluje konkrétní adaptér.

Úspěšný výsledek je krátký souhrn: verze hlavičky, hash jejích původních bajtů, čas vytvoření v UTC, age.days, počet účtů/souborů a účel souhlasu. Nevrací jednotlivé identity. V tolerovaném budoucím čase může age.days být −1, protože jde o celočíselnou složku záporného timedelta, nikoli zaokrouhlení stáří k nule.

## Zapojení do M0 a řešení chyby

M0 nejprve zjistí, zda osobní složka obsahuje CSV. Pokud ano, ověří hlavičku ještě před otevřením tabulek adaptérem. Pokud ne, může pokračovat větví bez osobních dat; k tomu však stále potřebuje platnou návaznost rozdělení dat, jak popisuje [M0](model-b-m0.md). Úspěšný souhrn kontroly aktuální M0 neukládá do svého reportu; volání slouží jako vstupní podmínka.

Při odmítnutí je potřeba podle důvodu znovu připravit správný export, ověřit aktuální souhlas a potlačení účtu a spočítat otisky přesných souborů. Za dokumentačního běhu se skutečné osobní exporty ani souhlasy nevytvářely. Tato kapitola popisuje existující bránu, nezastupuje konkrétní oprávnění k pacientským datům.

## Ověření

Společné dokumentační ověření s M0 má 76 syntetických kontrol. Hlavička byla ověřena na novém malém CSV, s přesnými časovými hranami, jiným účtem, bool místo ID, odvolaným/neznámým souhlasem, potlačením, duplicitou, změněným otiskem a neúplným seznamem souborů. Nebyla čtena skutečná DB, osobní CSV ani smlouva. Úspěch potvrzuje chování vstupní kontroly, nikoli skutečný souhlas nějaké osoby.
