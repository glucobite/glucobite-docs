# Jak se obnovuje historie jídel po změně záznamu

[Technická příručka](README.md) · [Invalidace výpočtů](prepocty-po-zmenach.md) · [Ruční API operace](../api/prestavba-jidel.md) · [Reference všech funkcí](../reference/backend/prestavba-jidel.md)

Protokol jídla je odvozený záznam: spojuje kontext před jídlem, související akce a vyhodnocení následné glykémie. Když později dorazí dávka z pera nebo se opraví čas jídla, původní protokol může mít neaktuální vstupy. Přestavba vybere dotčená jídla, znovu sestaví jejich protokoly a podle jejich stáří obnoví hodnocení. Nemění tím původní množství podaného inzulinu.

Je třeba rozlišovat tři děje. **Uložení záznamu** zapíše dávku či jídlo. **Přestavba** znovu sestaví vstupy protokolu. **Přehodnocení** posoudí protokol podle společných pravidel. Ruční přehodnocení samo vstupy znovu nesestavuje; pro doplnění chybějící dávky do historie je podstatná přestavba.

## Co přestavbu spouští

| Změna | Dotčená jídla téhož účtu |
|---|---|
| Nová nebo opravená dávka, smazání, změna vazby, prostřiku či odpovědi k druhé dávce | Okna od všech předaných časů dávky: 240 minut zpět a dopředu nejméně 90 minut, dále podle nejdelší osobní doby účinku; navíc výslovně předaná stará/nová vazba |
| Úprava nebo smazání jídla | Živá jídla do čtyř hodin na obě strany od starého i nového času a explicitně předané jídlo |
| Založení nebo duplikace jídla | Nové jídlo a ostatní sousedé v rozmezí ±4 hodin |
| Záznam nebo změna léčby hypoglykémie | Jídla od času záchrany minus 240 minut do plus 90 minut |
| Týdenní úloha | Nesmazaná jídla aktivních účtů od nynějška minus 14 dní; další průchod řeší protokoly smazaných jídel |
| Administrátorský backfill | Vlastní účet přihlášeného administrátora a zadaných 1–365 dní |

Obě časové meze se započítávají. Opakovaně nalezená ID se sloučí, cizí účty a smazaná jídla se z běžné přestavby vyřadí. U dávky se kontroluje i pozdější jídlo, protože dávka může změnit aktivní inzulin před tímto jídlem. Výběrové okno proto není omezeno jen na bolus viditelný v časové blízkosti jídla.

Osobní doba účinku se načítá přes `max_dia_uzivatele`. Její délku ještě omezuje zdola serverové `DIA_MINUTES`; výsledná dopředná mez je maximum této délky a 90 minut. Samotný pomocník má i variantu bez osobního parametru, která použije maximum konfigurace a statické tabulky. Aktivní dávková cesta ale osobní parametr předává. Záchrana tuto dobu účinku nepoužívá, protože nepředstavuje dodání inzulinu.

Příklad: pokud příslušné výsledné IOB okno trvá 420 minut, oprava dávky ve 12:00 vybere jídla od 08:00 do 19:00 včetně. Jde o syntetický příklad výběru; neurčuje vhodnou dobu účinku konkrétního člověka. Explicitní vazba může do výběru přidat i jídlo mimo toto okno.

## Vazba na ukládání a souběh

Post-commit funkce se volají až po potvrzení původního zápisu. Základní jádro pro každé jídlo postupuje takto:

1. Ověří, že jídlo patří účtu a není smazané.
2. Při zapnutém resetu získá zámek sestavení a přes ORM vymaže staré hodnocení.
3. Zavolá společný `build_protocol`, který sestaví nové vstupy a sám provádí commit.
4. Znovu načte protokoly jídla. Pokud je dovoleno hodnocení a jejich `created_at` je striktně starší než čtyři hodiny, zavolá společný hodnotitel.
5. Uloží druhou fázi a zvýší počet dokončených přestaveb.

Reset nastaví `outcome_evaluated=False` a smaže `success`, skóre úspěšnosti, maximum a minimum CGM, čas maxima, TIR, AUC, příznaky TAR/TBR a záchrany. Netýká se automaticky každého sloupce protokolu: další vstupy a odvozená pole spravují builder a hodnotitel. Pro jedno jídlo může dotaz nalézt více protokolů; reset zpracuje všechny nalezené vlastní řádky. Sloupec `meal_event_id` sám nemá jedinečné omezení.

Reset před sestavením chrání před směsí nových vstupů a starého úspěchu. Jestliže builder nové vstupy uloží a následné hodnocení selže, rollback druhé fáze neobnoví starý úspěch: uložený protokol zůstane nevyhodnocený. Toto pořadí bylo ověřeno skutečnými transakcemi v izolované RAM databázi s náhradním builderem a hodnotitelem.

Výjimka jednoho jídla zvýší počet chyb, vyvolá pokus o rollback a zpracování dalších jídel pokračuje. Výběr vstupních ID leží mimo tuto ochranu. Post-commit veřejné wrappery chrání i tento výběr: běžnou výjimku zalogují, zkusí rollback a vrátí `None`. Předchozí uložení jídla či dávky tím nelze vrátit.

## Inline a zpracování na pozadí

Nejvýše 30 vybraných ID se zpracuje během volající operace. Při větším počtu se vytvoří úloha v paměti procesu, která otevře vlastní session. Volající dostane `None` a nedostává trvalé ID zakázky ani potvrzení jejího dokončení. Stejnou hodnotu může vrátit i wrapper po zachycené chybě; stav je nutné rozlišit podle logu a následného výsledku.

Současná implementace má konkrétní rozdíl mezi oběma větvemi: pomocník `_bezpecne` předá volby resetu a hodnocení jen inline. Úloha na pozadí vždy používá výchozí reset a hodnocení. Při velkém založení historie se tedy nepřenese záměr „nová jídla teď nevyhodnocovat“. Stále platí věková podmínka hodnotitele; samotný přesun na pozadí neznamená, že každé mladé jídlo okamžitě dostane výsledek.

`po_zalozeni_jidel` zpracuje zvlášť nová jídla a jejich ostatní sousedy. Novým předá volby bez resetu a hodnocení, sousedům běžné volby. Výsledky spojí pouze tehdy, když obě skupiny skončily inline. Při zpracování některé skupiny na pozadí není vrácený souhrn úplným součtem všech dotčených jídel.

Dodatečný přepočet IOB může žádat `jen_existujici=True`. V takovém případě se vyberou jen jídla s již existujícím protokolem, aby tato cesta běžně nezakládala druhý protokol souběžně s původním požadavkem. Jde o filtr existence, nikoli databázovou záruku jedinečnosti.

## Čekající a nehodnotitelné protokoly

Přímé hodnocení používá společný `vyhodnot_protokol`. Do souhrnu `vyhodnoceno` přičítá jen stavy úspěch a neúspěch. „Nelze posoudit“ má odlišný význam a není automaticky chybou přestavby. Přesně čtyři hodiny stáří ještě nesplňují zdejší podmínku `created_at < nyní − 4 h`.

Pokud není přímý hodnotitel dostupný nebo byl reset vypnut, může jádro spustit náhradní smyčku `evaluate_pending_outcomes`. Ta pokračuje pouze, pokud ubývá počet starých čekajících protokolů, nejvýše 100000 kol. Jakmile počet stagnuje nebo vzroste, skončí. Není to nekonečné opakování každé nehodnotitelné položky.

Samostatné ruční přehodnocení umí znovu posoudit buď všechny staré protokoly, nebo jen ty, které už byly vyhodnoceny a mají `success=NULL`. Druhou skupinu neposílá nejprve zpátky do fronty. Výsledek vždy určuje společná služba; přestavovací modul nevytváří vlastní medicínská kritéria.

## Smazaná jídla a význam čítačů

Přestavba časového okna má zvláštní průchod pro smazaná jídla, jejichž protokol stále obsahuje vazbu `meal_id` na katalog. Vybere vlastní účet na obou stranách spojení a zavolá builder jednou pro každé jídlo. Samotné zneplatnění provádí builder; tato vrstva je neimplementuje podruhé.

| Čítač | Co skutečně znamená |
|---|---|
| `jidel` | Počet vybraných živých ID, nikoli jen úspěšně dokončených |
| `prestaveno` | Počet položek, které dokončily běžnou přestavovací větev |
| `vyhodnoceno` | Započtené úspěchy/neúspěchy přímého hodnotitele nebo vrácené počty náhradní smyčky |
| `chyb` | Zachycené chyby běžné přestavby a jejího náhradního hodnocení |
| `zneplatneno` | Počet nevyhazujících volání builderu pro smazaná jídla; zahrnuje i návrat `None` |

Chyby zvláštního průchodu smazaných jídel se logují a rollbackují, ale nezvyšují `chyb` předchozího souhrnu. Ani nulové `chyb` proto samo nepotvrzuje bezchybný průchod každé větve.

V ručním přehodnocení se čítače resetů, výsledků a stavů zvyšují před commitem. Injektované selhání commitu potvrdilo, že výsledek může současně obsahovat započtený úspěch i `chyba`, přestože příslušný řádek zůstal po rollbacku původní. Tyto čítače popisují provedené kroky; pro kontrolu opravy je nutné ověřit i uložený stav.

## Týdenní pojistka a dohled

Monitor vybírá účty s `is_active=True`, nikoli účty podle posledního přihlášení. Pro každý postupně otevře session a zpracuje okno od nynějška minus 14 dní. Horní mez není zadána. Chyba jednoho účtu nezastaví ostatní, ale po průchodu se celý běh nahlásí jako chybný. Již dokončené commity tím zůstávají uložené; návratová nula v chybové větvi je nenuluje.

Po spuštění procesu se ihned zaznamená tick do dohledu, první práce čeká 15 minut. Po dokončení průchodu se čeká sedm dní. Nejde o pevný kalendářní den; délka práce posouvá další start a restart znovu zahajuje patnáctiminutové čekání.

Plánovač používá přiřazený scheduler zámek. Pokud jej drží jiná instance, daný průchod přeskočí. Když zámkový import nebo mapování chybí, kód má větev bez zámku. Dostupnost plánovače při startu celého serveru dále podléhá [životnímu cyklu aplikace](start-serveru.md).

Tato pojistka má jen čtrnáctidenní okno. Nedokončené zpracování mnohem staršího importu se jejím pouhým týdenním během nemusí napravit. Pro starší období slouží zvolená ruční přestavba; úplný skript není součástí automatického týdenního průchodu.

## Rozsah doložení

Přečteny byly oba celé moduly přestavby a monitoru, konkrétní API handlery a navazující volání. 105 syntetických kontrol vykonalo původní výběrové SQL, reset ORM, transakční pořadí a větvení plánovače. Klinický builder a hodnotitel, osobní DIA, PostgreSQL zámky, čekání a HTTP závislosti byly výslovně nahrazeny. Ověření se netýká skutečného souběhu produkce ani léčebné vhodnosti výsledků. Platnost zdrojů a časová osa jsou dohledatelné přes [snímek dokumentace](../zmeny/vydani.md).

## Úplný provozní skript

[Postup celé přestavby](../provoz/prestavba-historie-jidel.md) vysvětluje sloučení duplicit, zálohu, režim nanečisto a porovnání detekčních vrstev. Varovný text a dílčí chybový souhrn samy nezastaví ostrý zápis; provozní kapitola rozlišuje tyto stavy od propagované výjimky.

## Co se přestavuje

[Životní cyklus protokolu](protokol-jidla.md) rozepisuje vstupní kontext, akce, sdílení, rozpad dávky a hranice ukládání. Samostatná [výpočtová karta](../medicina/hodnoceni-jidla.md) uvádí datovou bránu a všechna pravidla výsledku.
