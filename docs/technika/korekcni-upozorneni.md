# Serverová upozornění při korekci

[Mobilní časová osa, poznámka k parametrům a lokální producent upozornění](iob-casova-osa-a-upozorneni.md) mají vlastní smlouvy a skutečné callery. Následující historický zdrojový přezkum serverového modulu se tím neobnovuje.

Modul `backend/services/upozorneni_korekce.py` obsahuje šest vlastních funkcí. Po hlavním výpočtu přidává do odpovědi informativní pole `upozorneni_korekce`; sám nemění dávku, cílovou glykémii ani IOB. Aktivní jsou dvě route `/api/v1/bolus-calculator/suggest` a `/api/v1/bolus-calculator/korekce`. Obě předávají `current_trend_rate` z požadavku a hotový `breakdown.iob_total`, nikoli nově počítaný trend nebo klientský IOB jako přímý vstup upozornění.

Základní brána potřebuje konečné `int/float` CGM a target, s výslovným odmítnutím `bool`, a vyžaduje CGM přísně nad target. Potom se skládají N2, N1 a N3 v tomto pořadí: rychlost < −0,03 mmol/l/min; poslední jídlo před 30 až 180 minutami včetně; aktivní inzulin >=0,5 U. Chybějící hodnota potlačí danou větev. Upozornění samotné neověřuje stav návrhu, čerstvost CGM, kladnou korekci ani mobilní vypínač. Tyto podmínky nelze odvodit jen z toho, že je pole vrácené.

N3 obsahuje IOB pro text zaokrouhlený výrazem `floor(iob*10+0.5)/10`. Je to samostatné zobrazovací zaokrouhlení pro používanou kladnou větev, ne krok pera, nová dávka ani přepis IOB v breakdown. Samostatný helper nevaliduje své vstupy a vzorec nepředstavuje obecné zaokrouhlení záporných vazeb od nuly. Text N3 dostává IOB jako hotový řetězec s tečkou; v současném kódu repozitáře (N10, [evidence vydání](../zmeny/vydani.md#run5-nenasazeno)) proto zůstává „1.5 U“ i v češtině, ačkoli ostatní korekční texty už mají desetinnou čárku. Jde o nesoulad zápisu, číslo `iob_u` je správné. Listopadová [chronologie provozu](../zmeny/vydani.md#run6-nasazeni) rozlišuje backend 1.53.0/1.54.0 a majitelem hlášené instalace APK; tyto doklady neobnovují zdrojový přezkum této kapitoly a nepotvrzují otestování každé větve N10.

Wrapper při chybějícím target (`is None`) vrátí prázdno před dotazem. Pro každý jiný target nejprve čte serverové poslední jídlo a až potom provede `float(target)` a čisté podmínky. Tedy i hodnoty, které později neprojdou CGM/finite bránou, mohou předtím vyvolat DB čtení. IOB se nepřetypuje. Výběr jídla omezuje uživatele, `deleted_at IS NULL` a `timestamp<=now`, řadí sestupně a bere jeden čas. Pravdivý `vyloucit_klic` doplní nerovnost idempotency key. `/suggest` předá lokální UUID právě počítaného jídla; `/korekce` tento argument vynechá. Dotaz sám nemá spodní věkovou mez ani zápis/commit/rollback.

Obě route pořídí aware UTC `generated_at` před hlavním výpočtem a stejný čas předají upozornění po jeho dokončení. Čistá funkce nečte vlastní hodiny a odečítá datetime přímo. Nevynucuje UTC, kompatibilitu naive/aware ani obecnou normalizaci různých zón. V N1 zůstane výstupní ISO původního datetime; pouze textové HH:mm používá `astimezone(tz)`. Chybějící nebo neplatné timezone name přes `safe_zoneinfo` padá na Europe/Prague. Jazyk řeší překladová vrstva, která podporuje cs/en a fallback cs.

Pomocníky neobklopuje vlastní catch. Typové, DB, časové, číselné nebo překladové výjimky mohou propagovat do route. Ty zalogují chybu a nastaví `[]`; v této konkrétní catch větvi není rollback sdílené session. To není prokázání, že libovolná DB chyba je plně napravena pro další práci route. `s_texty` navíc neodmítá neznámý kód: zachová jeho `kod`, ale použije text N2; současný čistý producent vytváří pouze tři známé kódy.


[Mobilní box a skrytí rad](../reference/mobile/korekcni-upozorneni-box.md) mají samostatná pravidla. Serverové pole samo nepotvrzuje viditelný text; mobilní přepínač, zavíratelnost a paměť skrytí rozhodují v klientovi.

## Stav ověření

[Individuální reference](../reference/backend/korekcni-upozorneni.md). Celý vlastní zdroj a všechny jeho individuální významy prošly zdrojovým čtením a jeho nezávislou kontrolou 24.10.2026. Jde o zdrojový rozbor; v tomto bloku se nespouštěla aplikace, konfigurace, DB/SQL, HTTP ani testy. Dřívější výsledky zůstaly zachované. Skutečné nasazení, telefonní průchod a klinické schválení se tím nedokládají.

<a id="calc-correction-information-warnings"></a>
## Pravidlo informativních položek

**ID `CALC-CORRECTION-INFORMATION-WARNINGS`.** CGM a cíl v mmol/l, rychlost v mmol/l/min, IOB v U, explicitní nyní a poslední serverové jídlo; locale a pásmo pro text.

CGM a target musí být konečné int/float mimo bool a CGM>target. Pak nezávisle N2 při rychlosti<−0.03, N1 při věku jídla 30–180min včetně, N3 při IOB>=0.5U. Pořadí N2,N1,N3; textový IOB=floor(iob*10+0.5)/10.

Rovnost rychlosti−0.03 není N2; rovnost 30/180min patří doN1; rovnost 0.5U patří doN3. Chybějící údaj není nula. Statické odvození, ne nový test.

Výstup nemění dávku, IOB ani cíl; sám netestuje stav návrhu, čerstvost nebo kladnou korekci a UI vypínač. Nenull target vyvolá DB read před konečnou číselnou bránou. Přímá datetime aritmetika se sama nenormalizuje na UTC. Jde o source-only implementační kontrakt, nikoli důkaz klinické účinnosti nebo nově vykonané shody s mobilním dvojčetem.

[Odborný kontext N1–N3](../medicina/ranni-zatez-nemoc-upozorneni.md) nevaliduje přesné místní triggery ani texty. Technicky neblokující výstup může obsahovat behaviorální pokyn; čas jídla nepotvrzuje podání bolusu a IOB zůstává modelový odhad.
