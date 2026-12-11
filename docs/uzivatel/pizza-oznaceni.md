# Označit, zda šlo o druhou dávku k jídlu

[Inzulin a pera](inzulin-a-pera.md) · [Deník](denik.md) · [Přehled](prehled.md) · [Technický význam odpovědi](../api/insulin.md)

Karta **Byla to pizza dávka?** se ptá na význam dávky, kterou už máte zapsanou. Zobrazuje množství a čas dávky i jídlo, k němuž by mohla patřit. Neslouží k zadání nové dávky a nepotvrzuje podání inzulinu.

## Odpovědět na hlavním přehledu

Pokud server najde vhodnou nedávnou rychlou dávku, objeví se otázka na hlavním přehledu. Před odpovědí si přečtěte množství, čas dávky a uvedené jídlo. Potom vyberte:

| Volba | Co udělá |
|---|---|
| **Ano, pizza dávka** | Uloží k tomuto záznamu odpověď, že šlo o druhou dávku k jídlu. |
| **Ne, korekce** | Uloží odpověď, která tento záznam vyřadí z dávkového výběru druhých pizza dávek. Záznam samotného inzulinu zůstane. |
| **Teď ne** | Schová otázku a pokusí se zapamatovat její odložení v tomto telefonu. Na server neposílá odpověď. |

Při ukládání jsou tlačítka dočasně neaktivní. Úspěch potvrzuje **Uloženo. Odpověď jde změnit v detailu dávky.** Karta se zavře a může se načíst další dostupná otázka. Při chybě zůstane odpověď nepotvrzená a aplikace zobrazí **Nepovedlo se uložit — zkuste to později v detailu dávky.**

**Teď ne** není časovaná připomínka za několik minut. Karta se nyní skryje; telefon uchovává omezený seznam posledních 50 takto odložených serverových ID. Pokud se místní zapamatování nezdaří, otázka se může při dalším načtení objevit znovu. Odložení samo nevytvoří serverový štítek `ne`.

## Odpověď změnit nebo vzít zpět

V **Deníku** otevřete detail příslušné rychlé dávky, která není označená jako prostřik. Část **Pizza dávka?** nabízí **Ano, pizza dávka**, **Ne, korekce** a **Neoznačeno**. Poslední volba uloženou odpověď odstraní.

Tato volba se ukládá **ihned na server, nezávisle na hlavním tlačítku Uložit v editoru dávky**. Zavření editoru tedy samo nevrací již úspěšně změněnou odpověď. Chcete-li ji zrušit, použijte výslovně **Neoznačeno**.

Při změně se nejprve zvýrazní nová volba. Pokud uložení selže, zobrazení se vrátí k předchozí hodnotě a objeví se chybová hláška. Tato odpověď nemá v přečtené cestě stejnou místní offline frontu jako oprava množství nebo času dávky; potřebuje spojení se serverem.

## Proč se otázka nebo volba nezobrazuje

Otázka se týká neoznačené rychlé dávky z posledních šesti hodin, která může být další dávkou k jídlu po již existující první dávce. Samotné „více než půl hodiny po jídle“ nestačí. Prostřik, již označená nebo smazaná dávka a dávka patřící jinému jídlu mohou být vyřazeny. Podrobné serverové podmínky jsou v [API výkladu](../api/insulin.md).

Karta také může chybět při výpadku sítě, starším serveru, pomalé odpovědi nebo chybě čtení. Její nepřítomnost proto není důkaz, že server všechny dávky vyhodnotil a žádná nevyhovuje. Po dřívějším úspěšném načtení může při další chybě naopak zůstat starší otázka.

Ve zdroji z 25. 10. se otázka znovu načítá také po návratu aplikace z pozadí, pokud právě neukládáte odpověď. Obnova je společně omezená, proto každý rychlý návrat nemusí znamenat nový požadavek. Detailová volba v Deníku tuto vlastní obnovu nemá; po neúspěšném prvním načtení detail znovu otevřete. [Přesné chování karet](../technika/prehled-dotazy-a-varovani.md) rozlišuje obnovu, odložení a chybu.

U místní dávky bez kladného serverového ID detail zobrazí **Odpověď půjde nastavit po synchronizaci dávky.** Nejdříve dokončete běžnou synchronizaci. Pokud serverové ID existuje, ale načtení odpovědi selže, vlastní volba může zůstat skrytá. Znovu otevřete detail po obnovení spojení.

## Co odpověď ovlivňuje

Odpověď doplňuje podklady pro klasifikaci a souhrny druhých dávek k jídlu. Při změně server obnovuje související jídelní protokoly. **Nemění zapsané množství ani čas inzulinu a neodstraňuje dávku z IOB nebo denního součtu jen proto, že zvolíte Ne, korekce.** Označení prostřiku je jiné pole s jiným účinkem.

Neoznačená dávka zůstává bez lidské odpovědi a může dál splňovat automatická pravidla. **Neoznačeno** tedy neznamená totéž jako **Ne, korekce**. Funkce není odborným potvrzením příčiny pozdějšího vzestupu glykémie ani pokynem podat další inzulin.

Doklad: celé `PizzaDavkaDotazKarta`, `PizzaLabelVolba` a `PizzaLabelApiClient`, jejich vložení do přehledu a editoru, české texty a současné serverové operace ve [snímku V1](../zmeny/vydani.md). UI bylo ověřeno čtením kódu; nový průchod na telefonu se neprováděl.

Změna odpovědi může změnit odvozenou historii souvisejících jídel. [Technické vysvětlení přestavby](../technika/prestavba-historie-jidel.md) popisuje, proč se její výsledek může projevit později než samotné uložení odpovědi.

## Jak odpověď vstupuje do historie

[Výklad druhé dávky](../medicina/druha-davka.md) rozlišuje první bolus, další bolusy, potlačení rušivé křivky, četnost a ruční deklaraci katalogového jídla. Změna štítku jedné dávky a ruční zadání vlastnosti jídla jsou dva různé úkony.

Citované věty odpovídají APK 1.26.0, jehož instalace u majitele je doložena. Starší verze mohou mít jiné oslovení; [přehled vydání](../zmeny/vydani.md) odděluje tento doklad od nového telefonního průchodu dokumentátora.
