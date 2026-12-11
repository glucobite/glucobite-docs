# Bolus: samostatná korekce a životní cyklus potvrzení

**Výpočtová identita:** `CALC-POTVRZENI` — Přijatý plán, replay nebo první pozorovaná dávka.

[Technická příručka](README.md) · [Matematika korekce](../medicina/korekce.md) · [Reference pěti definic](../reference/backend/bolus-potvrzeni-korekce.md) · [API operace](../api/operace/bolus_calculator.md)

ID: MOD-BOLUS-POTVRZENI-KOREKCE. Aktuální stav podle [snímku V1](../zmeny/vydani.md). Návrh, přijetí plánované dávky, skutečná injekce a pozdější pozorovaná dávka jsou čtyři různé skutečnosti. Tato kapitola propojuje jejich serverové zpracování a doložené meze. Původní těla služby prošla 86 izolovanými kontrolami; [rozsah důkazů](../vyvoj/overeni-dokumentace.md#overeni-bolus-potvrzeni-korekce) odděluje skutečně vykonané SQL/ORM od nosičů prostředí.

## Samostatná korekce: stavy v pořadí

`korekce_dose` začíná upozorněním a postupuje přes brány v pevném pořadí. Dřívější návrat znamená, že pozdější podmínky nemusely být vyhodnocené.

| Podmínka | `stav` | Číslo / ID / účinky |
|---|---|---|
| CGM<3,9 | `hypo` | Uloží návrh 0 U, `eat_carbs_instead=true`, údaj 15 g a vlastní ID; ještě neprověřuje stáří ani serverový IOB |
| Nedávný směsný inzulin | `smesny_inzulin` | Bez čísla a ID, confidence=low |
| Stará CGM | `nevim_cgm` | Bez čísla a ID, cgm_stale=true |
| Nejistá autorita IOB | `nevim_iob` | Bez čísla a ID, příznak chybějící evidence a diagnostické maximum IOB |
| Chybějící kladný ISF | `nevim_isf` | Bez čísla a ID, missing_inputs=[isf], evidence výběru |
| Neexistuje kladná potřeba | `nula` | Uloží 0 U, `no_more_insulin_needed=true`, bez výzvy k jídlu |
| Původně kladný výsledek skončil na nule kvůli G2 | `na_strope` | Uloží 0 U, blok iob_strop; no_more=false, eat_carbs=false |
| Zbývá kladná dávka | `davka` | Uloží číslo a komponenty, bez jídla |

Uložené návrhy mají druh=korekce a meal_id=null. Běžná nulová, kladná i stropová větev používá interní confidence=high; je to označení větve, nikoli kalibrovaná pravděpodobnost správné léčby. Chybějící TDD sám neblokuje kladný výsledek, pouze přidá upozornění a ponechá ostatní limity.

Před společnými ochranami se posuzuje nejen `korekce + odečet IOB + trend`, ale i potřeba bez trendu. Při CGM nejvýše na cíli nebo nekladné potřebě bez trendu nemůže samotné +0,5 z rising vyrobit kladnou korekci. Nulový výklad rozlišuje „pod cílem“, „pokles“ a „IOB pokrývá“. G5 o vysokém IOB zůstává dostupné i v nulové větvi. Jen kladná větev prochází [sdílenými guardy](bolus-omezeni-iob.md), bez jídelního relativního stropu.

**FIND-D3-601 — G10 a budoucí dávky:** dotaz na stacking hledá vlastní nesmazané neprostřikové dávky typu přesně rapid s časem nejméně now−60 min. Chybí horní podmínka timestamp≤now. Dvě syntetické dávky v now+4 min tedy aktivovaly G10, zatímco současný výpočet IOB je jako budoucí vyřadil. Jde o upozornění; samo tato dávková čísla nepřepočítává. Nález se nevydává za pozorování na skutečném účtu.

Korekční návrh nemá idempotentní klíč; opakované vytvoření přidá další BolusSuggestion. Služba dělá add→commit→refresh. Router potom přidává generated_at/expires_at, N1–N3 a převod Na pero. Tyto doplňky dávku nepřepočítávají. Platnost odpovědi se v routeru odvozuje od času před výpočtem; první potvrzení používá created_at uloženého návrhu. Nejsou to nutně totožná razítka při pomalém běhu.

## První potvrzení plánu

`confirm_suggestion` vyhledá návrh současně podle ID a účtu a požádá o `FOR UPDATE`. Původní SQL to dokládá, ale RAM SQLite test skutečné PostgreSQL zamykání nevykonává. Zámek návrhu není globálním zámkem všech dávek a měření.

1. Nenalezený návrh vrátí `status=not_found`. Handler confirm jej ponechá v odpovědi 200; nejedná se automaticky o404.
2. Pokud je actual_dose již vyplněné, včetně 0, přejde se rovnou do opakování popsaného níže. TTL ani nové vstupy se potom nekontrolují.
3. Nové přijetí musí být před created_at+5 min. Přesná rovnost je již expired. Interní naive created_at se vyloží jako UTC.
4. Povinná je současná glykémie, její čas a IOB. Chybějící kterékoli pole vrátí revalidation_required. HTTP schéma dovoluje pole vynechat kvůli druhému režimu pozorování, první přijetí je ale potřebuje.
5. Čas CGM musí být od now−15 min do now včetně. Číslo klienta se vůči původnímu návrhu smí lišit nejvýše 0,01 mmol/l; tento echo test je přísnější než následná kontrola novější serverové CGM.
6. Nesmí existovat vlastní dávka s updated_at>created_at a ≤now, která není smazaná ani prostřik a není navázaná na právě tento návrh. Tento dotaz neomezuje typ inzulinu ani čas samotného podání; rozhoduje čas změny záznamu.
7. Ze serverové CGM se vybere nejnovější nesmazaný nekalibrační bod po min(čas klienta, created_at) a nejvýše now, případně jen ze zdrojů určených profilem. Není-li bod, tento test nic neodmítne. Porovnává se pouze poslední bod, nikoli všechny mezilehlé hodnoty.
8. Nově vypočtený serverový IOB se smí od uloženého lišit nejvýše 0,3 U po round(abs(rozdíl),3). Serverová hodnota již přichází zaokrouhlená na setiny. Klientský přebytek nad serverem po round(rozdíl,3) nesmí být >0,5 U. Menší klientský IOB sám tuto druhou bránu nespouští.
9. Služba zapíše přijaté actual_dose a override_amount=round(actual−suggested,1), případně provede párování a commit.

Tato cesta znovu neaplikuje doporučovací capy na ručně přijatou hodnotu. API přijímá konečnou actual_dose v rozsahu 0–100 U; tento rozsah je validační kontrakt, ne doporučená léčba. Syntetické přijetí 80 k původnímu návrhu 1,5 uložilo 80 a rozdíl 78,5. Neznamená to, že původní algoritmus doporučil 80 nebo že se zaznamenala injekce.

**FIND-D3-602 — kvalita novější CGM:** uvedený dotaz nefiltruje quality_flag. Umělý označený bod10 proti původnímu 9 vedl k inputs_changed. Pokud byl poslední označený bod9 a před ním nový bod10, použil se jen poslední 9 a potvrzení prošlo. Tento důkaz popisuje výběr a filtr; neprokazuje skutečný výskyt takových dat ani klinický dopad. Pravidla priority zdrojů jsou jinou kontrolou než příznak kvality.

Všechny negativní validační výsledky vznikají před zápisem actual_dose. Router mapuje expired/inputs_changed/revalidation_required na 409. Chyby DB nejsou touto stavovou mapou zachycené.

## Opakování a později pozorovaná dávka

Již přijatý návrh vrátí confirmed, uložený override_amount a idempotent_replay=true. Nové actual_dose tím nepřepíše první plán. Platí to i po uplynutí TTL.

Pokud jsou **všechna tři** revalidační pole current_cgm, current_cgm_timestamp a current_iob None, služba považuje další požadavek za hlášení skutečně pozorované dávky. Prázdné observed_dose jednou doplní a commitne; další shodná nebo odlišná hodnota již první zápis nepřepíše. Rozdíl >1e−9 zaloguje jako konflikt. Vrací observed_dose a observed_recorded. Obsahuje-li opakování byť jediné revalidační pole, jde o prostý replay bez zápisu pozorování.

Toto rozlišení se nedělá samostatnou URL, nýbrž stavem návrhu a přítomností polí. Proto API text nesmí ztotožňovat každé actual_dose pouze s nově přijímaným plánem. Ani observed_dose samo nevytváří InsulinDose; jde o samostatnou informaci na návrhu.

## Párování existující dávky a následná přestavba

Volitelné meal_event_id se ověří proti účtu. Cizí nebo chybějící záznam se ignoruje a plán může být přijat i bez vazby. Pro platnou událost se hledá nejnovější vlastní, nezrušená, neprostřiková, nepřiřazená dávka typu přesně rapid v okně now−30 min až now+5 min včetně. Nevyžaduje se shoda množství s přijatou hodnotou a horní okno zahrnuje mírně budoucí čas. Vybranou dávku předá helperu set_dose_meal_link; novou injekci nevytvoří.

Přijetí a vazba se commitnou před následným prestav_po_zmene_davky. Současný přestavovací wrapper běžné výjimky zachytává, loguje a může vrátit None; potvrzení nečeká na důkaz úplného přestavění celé historie. Původní wrapper byl zvlášť vykonán s chybou načtení a dříve uložené přijetí zůstalo zachované.

Samostatná zkouška násilně vyhodila výjimku přímo z náhradního rebuild volání: potvrdila transakční hranici, protože commit již proběhl a opakované potvrzení přestavbu znovu nespustilo. **To není důkaz, že běžná chyba současného reálného wrapperu vyvolává HTTP chybu:** jeho ochrana byla ověřena zvlášť. Vnitřní přestavba a plné doplnění vazby mají [vlastní příručku](protokol-jidla.md) a při tvorbě dokumentace nebyly celé znovu vykonány.

## Odkrytí stropu je pouze analytický záznam

`zaznamenat_odkryti_stropu` ukládá první timestamp na vlastní návrh. Není to potvrzení plánu a nemění žádnou dávku. Aktuální služba nevyžaduje, aby návrh skutečně měl G2, byl neprošlý nebo konkrétního druhu. Sekvenční opakování zachová první čas. Bez row locku nebo podmíněného update nelze z tohoto testu dovodit záruku jediného prvního zápisu při souběhu. Router strop-odkryt mapuje nenalezení na 404; confirm se v tomto bodě chová jinak.

## Přehled posledních 20 protokolů

`get_meal_history` je čtecí přehled pro UI. Filtruje účet, jídlo a outcome_evaluated=True, řadí sestupně podle created_at a bere nejvýše 20. Neodstraňuje sdílené bolusy ani neúspěchy. Proto jeho počet není počet podání vhodných pro větev „Z historie“.

Procento úspěchu je round(100×počet úspěšných / počet se success≠None,1). Prázdný seznam vrací 0, seznam pouze neurčitých výsledků vrací null. total_protocols, successful_count, evaluated a nelze_posoudit se vztahují jen k vybraným 20 záznamům. Žádné stránkování ani načtení celé historie zde není.

Každá položka vrací protocol_id, datum vytvoření, denní dobu, výchozí CGM/IOB, součet všech bolus akcí, vrchol a čas vrcholu, TIR, success/score a shared_bolus. Součet amount je na desetinu; chybějící amount přispěje 0, ale výslovné null či poškozená položka může vyvolat chybu. Endpoint neověřuje samostatně existenci jídla; neexistující či cizí ID dá prázdný přehled.

## Časová platnost a důkazy

Oddělení observed_dose je doložené revizí `5f01a2c3` z 25. září. Samostatná korekce vznikla 2. října v `32c37349`; `d2cec8e9` téhož dne dokládá podmínku kladné potřeby bez trendu a `7a43ef31` výklad nulového výsledku při poklesu i G5 při nule. Parametry IOB v potvrzení jsou v `78bd6f74`. Aktuální příručka nevydává starší výklad za alternativní platné pravidlo.

Konečných 86 kontrol použilo původní definice a pět ORM modelů v RAM SQLite. První 80/81 odhalilo chybné očekávání u IOB 0,301, které server nejprve zaokrouhlí na 0,30; opraveno očekávání a doplněn odmítaný případ 0,31. Přibylo přijetí ručního override a tři kontroly skutečného přestavovacího wrapperu. Do součtu vstupuje jen konečný běh. PostgreSQL zamykání, síťové API, telefonní chování a odborné převzetí zůstávají neprovedené.

Navazující [celý router kalkulačky](bolus-router.md) ověřil mapování 409/404/200 přes původní handlery a reálné FastAPI v paměti. Identita, SQL výsledky a služby tohoto navazujícího ověření byly explicitní nosiče.
