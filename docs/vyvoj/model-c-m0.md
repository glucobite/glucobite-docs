# Model C M0: dostatek dat pro výzkum rizika po dávce

[Vývoj](README.md) · [Kontrakt Modelu C](../medicina/model-c-kontrakt.md) · [B/L2 audit](model-b-l2-audit.md) · [Osobní export](osobni-vyzkumny-export.md) · [Reference osmi funkcí](../reference/backend/model-c-m0.md)

ID: `WORKFLOW-MODEL-C-M0`. Platnost podle [snímku V1](../zmeny/vydani.md). `backend/scripts/model_c_m0_data_audit.py` ověřuje, zda vývojová data obsahují dostatek dávek s hodnotitelným následným výskytem L2. Je to vstupní audit pro výzkum klasifikátoru, nikoli model rizika samotný. Nic netrénuje a neschvaluje dávku ani zapnutí funkce v aplikaci.

Model C používá dávku, příčinně dostupný IOB a třicetiminutový CGM kontext. Sacharidy nejsou povinným příznakem ani podmínkou způsobilosti C. Pozitivní label znamená pozorovanou souvislou epizodu pod 3,0 mmol/l trvající alespoň patnáct minut v definovaném budoucím okně. Úplná současná pravidla labelu jsou v [kontraktu C](../medicina/model-c-kontrakt.md). Z pouhé časové následnosti nelze vyvozovat, že dávka nízkou glukózu způsobila. Název „těžká hypo“ ve starém rendereru nepřidává žádné měření potřeby pomoci jiné osoby; audit má numerický L2 label.

## Vstupní soubory a návaznost na Model B

Hlavní příkaz nejprve požaduje platnou [hlavičku osobního exportu](osobni-vyzkumny-export.md), včetně souhlasu a otisků. Teprve poté čte předchozí B M0 split manifest. Osobní část dál používá adaptér Modelu B a offline katalog sacharidů pro převzetí jeho subjektu, identity zdroje a již stanovené časové hranice. To je technická závislost adaptéru; neznamená to, že nový C příklad musí mít vazbu na jídlo nebo známé sacharidy.

Veřejná část znovu používá scanner a audit [B/L2](model-b-l2-audit.md). Jeho současná sémantika zdrojů, deduplikace, výběr development osob a L2 štítky tedy přímo ovlivňují C M0. Příkaz dostává cesty k MetaboNet Parquetu, původnímu AZT tabulkovému zdroji i archivu. Archive SHA identifikuje deklarovaný archiv; hlavní C skript sám neprovádí nové porovnání každého přímého tabulkového vstupu s tímto archivem.

## Osobní hranice platí pro příznaky i výsledek

Převzatá sealed hranice se zachová i při menším aktuálním exportu; nová se zde nevolí. Chybný nebo dříve otevřený prior split odmítá společný B helper. C M0 navíc vyžaduje, aby text prvního holdout času zůstal shodný s předaným priorem.

Označme první holdout rozhodnutí H. Vývojový syrový konec je `raw_end = H − 30 minut`. Dávka musí ležet před raw_end a pro skutečné vyhodnocení platí ještě přísnější podmínka:

`čas dávky + 240 minut < raw_end`.

Rovnost neprojde. Je-li raw_end ve 16:30, dávka ve 12:30 se už nehodnotí; celé její okno končí právě na vyloučené hranici. To chrání budoucí label, nikoli pouze vstupní příznaky.

Po načtení adaptéru se pro vyhodnocení vytvoří kopie subjektu s CGM a inzulinem ostře před raw_end. Intervaly inzulinového pokrytí se ukončí nejpozději jednu mikrosekundu před ním; interval začínající až na hranici se odstraní. Výpočet labelu tak nedostane pozdější body. Toto oříznutí se děje nad již načtenými objekty: nelze je vydávat za záruku, že původní soubor nebyl adaptérem celý načten do paměti.

Audit vede zvlášť počet kandidátních dávek a počet těch, jejichž outcome se dotýká nebo přesahuje raw_end. Příklady odmítnuté touto hranicí vůbec neposílá do kontraktu; proto nejsou v jeho reason counters. Syntetická zkouška potvrdila přijetí dvou dřívějších dávek a vynechání dvou s rovností/přesahem, včetně skutečně oříznutých CGM a pokrytí.

## Jak vznikne C dávková akce

CSV dávky musí mít kladné množství a čas před raw_end. Vyřadí se prostřik, smazaný záznam, zdroj mock a inzulinový typ mimo rapid, short nebo prázdné pole. Vazba na jídlo není požadovaná. Časový parser očekává časové pásmo; prázdný či neplatný čas může vyvolat chybu ještě před uplatněním některých dalších filtrů.

Místní filtr množství nepřidává samostatnou kontrolu konečnosti. Číselně neplatný float může být započítán mezi kandidáty a rozhodující validace pak přísluší [C kontraktu](../medicina/model-c-kontrakt.md). Duplicity CSV se zde samostatně neslučují.

Action ID je dvacet hex znaků SHA nad verzí kontraktu, označením personal, původním ID, časem a množstvím. Není to důkaz anonymizace celého exportu. Dostupnost akce se nastaví na fyzický čas dávky. Jde o zpětnou rekonstrukci skutečně podané akce, nikoli tvrzení, že ji server právě tehdy přijal. Podtyp se převezme z řádku, při chybějící/nepravdivé hodnotě se použije Fiasp.

Všechny přijaté kandidátní časy se předají jako kontext dalších dávek. Samotný `evaluate_dose_action` zkontroluje vstupy, dostupnost CGM/IOB, průběh outcome a label. Další dávka může být označena jako rušivý faktor; její přítomnost se neukrývá do příznaku známého před aktuální akcí.

## Osobní souhrny a volitelný kontext

Report odděluje hodnotitelné pozitivní a negativní příklady, jejich poměr, důvody nepřijetí a příklady s další dávkou. Při nulovém počtu pozitivních je poměr negativních k pozitivním None; při nulovém počtu všech hodnotitelných je `positive_rate_pct` implementačně 0. Taková nula neznamená prokázané nulové riziko.

Pozitivní příklady se rozdělí podle CGM v čase dávky do pásem `<3,9`, `3,9 až <5,5`, `5,5 až <10` a `≥10 mmol/l`. To umožňuje rozlišit kontext dávky od pozdějšího labelu. Samotné rozdělení není úprava o všechny klinické okolnosti.

Efektivní počet oken se počítá chamtivě: časy se seřadí, přijme se první a další nejdříve přesně za 240 minut. Dvě okna dotýkající se hranou se tedy pro tento součet počítají samostatně. Nejde o počet všech kandidátů ani o propojené komponenty podle některých jiných B helperů.

Volitelný wearable adaptér načte dostupné kontextové tabulky. Pro každou hodnotitelnou akci se vyhodnotí devatenáct příznaků pouze podle jejich dostupnosti v čase rozhodnutí a osobního pásma. Report uvádí počet akcí s libovolným kontextem a počty podle příznaků. Chybějící kontext akci neodmítá. Přítomný vadný kontextový soubor ovšem může zastavit jeho parser; „volitelný“ neznamená bezpodmínečné ignorování chybných dat.

Samostatný osobní B/L2 audit doplní počty potvrzených unikátních a dávkově relevantních nízkých epizod. Tyto počty nejsou totéž jako počet C pozitivních příkladů: více dávek může sdílet jednu pozorovanou nízkou epizodu a oba audity mají odlišný účel.

## Veřejná brána po studiích

Každá studie se hodnotí samostatně. Všech šest podmínek musí projít:

| Podmínka | Minimum / požadavek |
|---|---|
| sémantika inzulinového zdroje | `source_specific_s2_eligible=True` |
| development osoby | 20 |
| unikátní relevantní S2 L2 | 100 |
| pozitivní čisté C příklady | 100 |
| negativní čisté C příklady | 500 |
| efektivní nezávislá 240min okna | 500 |

Rovnosti procházejí. Pokud položka source-specific eligibility ve vstupním souhrnu chybí, `_study_gate` předpokládá True; správný nadřazený audit tedy musí explicitně označit problematický zdroj. V současné společné sémantice je MetaboNet IOBP2 pro tento audit vyloučen kvůli směšování bazálu a bolusu. Nelze to zobecnit na všechny pozdější normalizované studie či experimenty se stejným názvem.

Celkový `GO_MODEL_C_M1` vyžaduje alespoň dvě procházející položky studií; jinak vrací `NO_GO_MODEL_C_M1`. Počty různých studií se nesčítají do jedné podpůrné tabulky. Jde o bránu množství/sémantiky dat, nikoli prokázanou přesnost modelu.

Audit také uvádí nalezené přesné shody dnů mezi studiemi a zakazuje slepé poolování. Samotná globální go podmínka ale **nevyhodnocuje jejich populační disjunktnost**: pouze spočítá procházející názvy. Nalezená shoda není další veto této brány. Slovo „independent“ v reportovém názvu proto nesmí sloužit jako samostatný důkaz, že žádní lidé či jejich záznamy nejsou sdíleni mezi těmito studiemi.

## Výstupy, časová platnost a ověření

Vzniknou čtyři soubory: auditní JSON, čitelný Markdown, nový C M0 split manifest s převzatou osobní/AZT a určenou MetaboNet rolí a manifest s hashi vstupů i prvních tří artefaktů. Každý soubor má ověřovaný atomický zápis, sada není transakce. JSON bezpečně převádí datové typy přes společný helper. Markdown renderer nevrací koncový LF, na rozdíl od některých ostatních reportů; hlavní příkaz jej zde dodatečně nevyžaduje.

`RUN_DATE` je pevně 20. července 2026. Současný výklad zahrnuje pozdější RS13 ochranu celého výsledkového okna a O147 hlavičku osobního exportu. Příručka proto nepřebírá původní mírnější omezení pouze podle času dávky. Hlavní funkce neotevírá C modelový registr a netrénuje; i GO ponechává serving false. Technicky dokončený negativní audit má návratový kód 0.

Dokumentační ověření provedlo **32 úspěšných kontrol**, včetně původní osobní orchestrace se skutečným C kontraktem, původním helperem zachování hranice a původním parserem volitelného kontextu. Osobní adaptér dodal výslovně vymyšlený objekt a dávkové CSV byly nově vytvořené v pracovní složce. Nebyl použit skutečný export, veřejná kohorta, plný main ani renderer. Tyto důkazy ověřují konkrétní pravidla a hrany, nikoli klinický výsledek.
