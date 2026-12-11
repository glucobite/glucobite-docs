# Přestavba celé historie jídel

[Provozní příručka](README.md) · [Běžná automatická přestavba](../technika/prestavba-historie-jidel.md) · [Ruční API](../api/prestavba-jidel.md) · [Úplná reference skriptu](../reference/backend/skript-prestavby.md)

Tento postup slouží správci pro jednorázové znovusestavení celé historie jídel. Skript `backend/scripts/prestavba_historie_jidel.py` nemá časový strop 365 dní administrátorského endpointu ani čtrnáctidenní okno týdenní úlohy. Jeho výchozí režim změny protokolů vrátí. Volba zálohy ale i v tomto režimu vytváří tabulkovou kopii, která po úspěšném dokončení zůstává.

Skript přepočítává odvozené protokoly a může sloučit duplicity i přepojit vazby návrhů. Nejde o pouhý report bez databázové práce. Nanečisto provádí mutace uvnitř vracené transakční větve a může po dobu práce držet zámky. V rámci této dokumentace nebyl na aplikační databázi spuštěn; postup je doložen čtením kódu a izolovanými kontrolami jeho větvení.

## Rozsah a předpoklady

Použijte dokumentovanou verzi backendu s odpovídajícím migračním stavem a PostgreSQL. Skript načítá běžnou serverovou databázovou konfiguraci a používá funkce specifické pro PostgreSQL: `DISTINCT ON`, `bool_or`, JSONB, `to_regclass`, pole a savepointy. Nejde o přenositelný opravný nástroj pro telefonní SQLite.

Výchozí seznam účtů tvoří ti, kteří mají alespoň jedno nesmazané jídlo. Skript nefiltruje jejich `is_active`. Opakovatelným `--uzivatel` lze rozsah určit ručně; opakované stejné číslo se skutečně zpracuje opakovaně. Přepínač omezuje vlastní přestavbu, nikoli velikost celotabulkové zálohy.

Před ostrou opravou musí správce znát rozsah změn a mít obnovitelnou [zálohu souvisejících dat](zalohy.md). Interní `--zaloha` kopíruje jen `meal_protocols`; automaticky nezálohuje všechny související tabulky, soubory a pozdější odvolání. Provozní postup [obnovy](obnova.md) má širší rozsah.

## Přepínače a jejich skutečné účinky

| Varianta | Přestavba protokolů | Trvalá tabulková kopie po úspěšném dokončení |
|---|---|---|
| Bez přepínačů nebo `--nanecisto` | Provede se uvnitř savepointu a vrátí se | Ne |
| `--zaloha` | Provede se a vrátí se | Ano, kopie celé `meal_protocols` |
| `--zaloha --ostre` | Změny se mohou uložit | Ano |
| `--ostre` bez `--zaloha` | Běh se odmítne, návratový kód 2 | Ne |
| `--ostre --nanecisto` | Běh se odmítne, návratový kód 2 | Ne |

Záložní tabulka má tvar `meal_protocols_zaloha_RRRRMMDD_HHMMSS`, čas je UTC. Při kolizi se hledá další jméno s příponou `_2`, `_3` atd. Kopie vzniká před vnitřním savepointem, ale stále uvnitř vnější transakce. Pokud celý běh skončí propagovanou výjimkou, vnější rollback vrátí i právě vytvořenou zálohu. Zpráva o jejím vytvoření tedy sama ještě nedokládá trvale dokončenou zálohu.

## Průchod správce

1. Určete, které účty a problém opravujete. Rozlišujte opožděné dávky, chybějící protokoly, duplicity a pouhou potřebu nového vyhodnocení. Pro užší zásah zvažte rozsah existujících [ručních API operací](../api/prestavba-jidel.md).
2. V provozním okně spusťte nejprve variantu nanečisto. Zdroj uvádí serverový vstup `python -m scripts.prestavba_historie_jidel`; případný obal kontejneru odpovídá konkrétnímu nasazení. Volitelný výběr účtů předejte jako `--uzivatel ID`.
3. Uchovejte celý výpis a zkontrolujte souhrny C-1, C-2, N1, duplicity a porovnání detekce. Nepovažujte návratový kód nula za potvrzení nulových dílčích chyb.
4. Vyřešte všechny nevysvětlené změny a připravte obnovu vazeb. Ostrou variantu `--zaloha --ostre` provádějte až nad konkrétně zkontrolovaným rozsahem. Skript totiž sám nezastaví zápis při všech varovných stavech popsaných níže.
5. Po ostrém zásahu znovu proveďte kontrolní nanečisto nad stejným rozsahem a ověřte uložené protokoly, vazby návrhů a historii v aplikaci. Změny času či nově doručená data mohou výstup mezi běhy ovlivnit; nevyvozujte shodu pouze z deklarované idempotence v komentáři.
6. Pokud se mění rozpoznání opožděného vzestupu, navazující výpis upozorňuje na přepočet ISF. Tento skript jej sám nespouští. Další přepočet má vlastní [cestu invalidace](../technika/prepocty-po-zmenach.md).

Příkazový vstup zde popisuje existující provozní nástroj. Není dokladem, že byl v dokumentačním běhu použit na serveru.

## Co znamenají souhrny

**C-1** počítá vlastní nesmazaná jídla. Samostatně sleduje přiřazenou nesmazanou rychlou dávku bez prostřiku a obsah akcí protokolu. Rozlišuje chybějící protokol, chybějící vlastní dávku v historii, jen cizí/volnou dávku, žádnou dávku, čekající hodnocení, úspěchy, chybějící IOB skupinu a více protokolů jednoho jídla. Více protokolů agreguje pomocí `bool_or`; před sloučením tak různé pravdivé příznaky mohou pocházet z různých řádků.

**C-2** počítá protokoly po katalogových jídlech, pokud jsou úspěšné, vyhodnocené, nemají `shared_bolus=True` a obsahují akci typu `bolus` s `linked_to='this_meal'`. Zároveň vyžaduje nesmazanou jídelní událost. Počítá řádky protokolů, takže před sloučením mohou duplicity počet navýšit. Přechod přes práh tří řádků v obou směrech vypíše jako změnu orientačního zdroje „historie/gramy“. Nejde o úplný důkaz dosažitelnosti konkrétního návrhu kalkulátoru se všemi jeho kontextovými filtry.

Seznam „nejvíc získají“ řadí podle absolutní změny, a zahrnuje tedy i největší poklesy. Výchozí délka je 15 jídel. Nezměněné počty se nevypisují.

**N1** porovnává nejnovější protokol každé jídelní události podle nejvyššího ID. Počítá změny IOB skupiny, sdílení a dvojice úspěch/vyhodnoceno jen pro ID existující před i po. Nové protokoly má zvlášť; zmizelé protokoly nemají vlastní čítač. Výchozí otisk se pořizuje až po sloučení duplicit, zatímco počáteční C-1 a C-2 ještě před ním.

## Porovnání rozpoznání opožděného vzestupu

Skript porovnává několik vrstev detektoru a výsledky ještě slaďuje s ruční deklarací jídla. Ruční `False` se také počítá jako vědomé ruční zadání. Číslo druhé dávky je zde převzatý průměr bez přepočtu na porci.

Označení režimu `produkce` je historický název ve skriptu: volí původní křivku a staré brány detekce. Skript nezjišťuje skutečnou právě nasazenou verzi. Režim `nove` používá dnešní výchozí detektor; mezivrstvy izolují změny označené O94, O102 a O103. Tyto názvy se zachovávají při vysvětlení existujícího výpisu, nejsou návodem přepnout běžnou aplikaci na historická pravidla.

Jídlo se ve výpisu změn objeví, pokud se změnila nabídka, čas nebo skutečně zobrazované číslo. Samotná změna četnosti bez změny této trojice se nevypíše. Při skryté nabídce je zobrazované číslo `None`, ale čas stále patří do porovnávacího klíče.

Změnu surové velikosti dávky helper považuje za vysvětlenou při přestavbě dat nebo při změně vrstvy O102 s jiným počtem vzorků. Ostatní změny označí jako chybu k prověření. Tato klasifikace vysvětluje rozdíl výstupů; nenahrazuje posouzení vhodnosti dávky.

## Duplicity, archiv a návrat

Pro každé jídlo s více protokoly se ponechá protokol s nejvyšším ID. Starší řádky se nejprve celé zapíší do `meal_protocols_duplicity_RRRRMMDD_HHMMSS` společně s cílovým ID `sloucen_do` a seznamem původně odkazujících `bolus_suggestions_ids`. Archiv vzniká až při první nalezené duplicitě a pak se v rámci běhu používá opakovaně.

Po archivaci se ověří, že počet zkopírovaných řádků odpovídá očekávání. Teprve potom se přepojí `bolus_suggestions.meal_protocol_id` a odstraní staré protokoly. Při nesouladu počtu se vyvolá výjimka před přepojením a mazáním. V režimu nanečisto se archiv i tyto změny vrátí; souhrn následně uvádí `archiv_duplicit=None`.

Návrat po ostrém sloučení není jen vložení starých protokolů. Je potřeba obnovit i vazby návrhů podle archivovaných ID, respektovat aktuální cizí klíče a změny po záloze. Zjednodušené SQL náčrtky v hlavičce zdrojového skriptu nejsou kompletním ověřeným obnovovacím postupem. Jejich doslovné přenesení do příručky by vynechalo související vazby.

## Co běh skutečně zastaví

Ostrou práci bez požadované zálohy skript odmítne. Propagovaná výjimka, například nesoulad archivního počtu, zavře session a vrátí aktivní savepoint; hlavní vstup vrátí vnější transakci. Změny, které zůstaly uvnitř tohoto transakčního obalu, se tím necommitnou.

**Dílčí počet `chyb` ani text „NESPOUŠTĚT ostře“ ale automatický zákaz zápisu netvoří.** Společná přestavba část chyb sama zachytí a vrátí v souhrnu. Skript je vypíše a může dokončit ostrý savepoint. Stejně postupuje po nevysvětlené změně čísla druhé dávky: vypíše varování, ale nevyvolá chybu a nezmění hodnotu `ostre`.

Proto tvrzení „jedna transakce“ neznamená „všechna jídla úspěšně opravena, jinak nic“. Transakce chrání proti propagovanému selhání; částečný úspěch, který společná služba vrátí jako řádný výsledek, se stále může uložit. Konkrétní obě větve byly vykonány na původním těle skriptu s paměťovými záznamníky.

## Ověření a známé hranice

Celý skript má významovou referenci všech 26 vlastních symbolů a 75 syntetických kontrol. Ty ověřily porovnávání, výstupní podmínky, parametry SQL, pořadí archivace, volby CLI a volání commit/rollback. Databázové odpovědi, engine, session, transakce i klinické služby byly náhradní. PostgreSQL příkazy ani skutečná přestavba/obnova provedeny nebyly. Produkční stav a nasazení se řídí společným [manifestem vydání](../zmeny/vydani.md).
