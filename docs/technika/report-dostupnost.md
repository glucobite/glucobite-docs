# Dostupnost zdrojů a kvalita dat v reportu

[Technická příručka](README.md) · [Reporty](reporty.md) · [Registr zařízení](registr-wearables.md) · [Kvalita dat hodinek](../medicina/kvalita-dat-wearables.md) · [Reference](../reference/backend/report-dostupnost.md)

Report potřebuje rozlišit zařízení bez dat, zařízení mimo používání, malý počet měření a zdroj záměrně vynechaný z jedné zprávy. Tyto situace vedou k jiným větám, barvám a dostupnosti sekcí. Číslo 0 ani prázdná část stránky je nemůže spolehlivě zastoupit.

Tato kapitola popisuje 14 vnořených pomocníků funkce _build_html, jejich vstupní smlouvu a ověřené volající části. Patří k aktuálnímu [snímku a vydání](../zmeny/vydani.md). Celý datový export a úplné sestavení HTML zůstávají širším samostatným průchodem.

## Odkud renderer získává přehled

advanced.wearable_sources je výstup centrálního registru. Jeho sources obsahují klíč zařízení, lidské označení, stav, počet dní, informaci o jednorázovém vynechání a případnou radu k obnovení přenosu. Přehled není totéž co preference pořadí zdrojů ani potvrzení platnosti přihlášení.

| Stav z registru | Význam pro tyto helpery |
|---|---|
| used | V období jsou zahrnutá data; konkrétní sekce si dále rozhoduje o jejich dostatku |
| connected_no_data | Zdroj se má sledovat, ale pro období nemá data |
| not_used | Zdroj se v tomto reportu nepoužije; důvod může zahrnovat i jednorázové vynechání |
| Přehled úplně chybí nebo je prázdný | Starší kompatibilní chování; helpery nepotlačí část jen proto, že přehled neznají |

Příznak excluded_by_patient odlišuje vynechání ze zprávy od skutečného nepoužívání zařízení. Původní build_overview u vynechaného zdroje zachová informaci connected, nastaví stav not_used, uvede počet vynechaných datových dní a nevytvoří radu k opětovnému připojení. Vynechání jedné zprávy tím neodpojuje skutečnou integraci.

**Prázdný přehled a přehled s prázdným seznamem nejsou stejné vstupy.** První je pro _has_wear kompatibilní neznalost a vrací True i pro dotazovaný neznámý klíč. Neprázdný slovník se sources=[] je známý prázdný seznam a takový dotaz vrátí False.

## Podmínky pro zařízení, metriky a rady

_has_wear považuje za dostupné used i connected_no_data. _has_any_wear vrátí True, pokud takto vyjde alespoň jeden předaný klíč; bez argumentů vrací False. Tyto funkce nezaručují dostupnost konkrétního měření.

_metric_has_source se ptá původního registru priorit, který zdroj umí požadovanou metriku. Oura sama například postačí pro spánek, ale ne pro kroky. Jde o seznam podporovaných zdrojů, nikoli výběr vítězného měření podle osobní priority. Bez přehledu zůstane kompatibilní True.

_wear_hint podle existence zařízení vybere dodanou větu nebo náhradní text. _wear_reconnect_hint projde zdroje a vrátí první neprázdnou radu shodného klíče. **Sám stav zdroje znovu nekontroluje.** Správný běžný producent dává radu jen stavu connected_no_data; nesoulad ve vstupním slovníku se tímto helperem neopraví.

Rady a názvy jsou interní HTML fragmenty. Helpery je neescapují a nejsou obecným bezpečným rozhraním pro vložení libovolného uživatelského HTML.

## Proč sekce nemá obsah

_absence_box předá klíče zdrojů původnímu absence_for. Jeho pořadí rozhodnutí je podstatné:

1. Chybějící přehled nebo žádný odpovídající řádek: žádný náhradní box.
2. Alespoň jeden zdroj used: žádný náhradní box; dostatek dat posuzuje sekce.
3. Alespoň jeden connected_no_data: oranžová informace o nedoručených datech, připojených zařízeních a případná rada.
4. Jinak alespoň jeden zdroj vynechaný pacientem: důvod vynechání.
5. Jinak: informace o nesbíraných datech.

To znamená, že used má přednost i před jiným chybějícím nebo vynechaným zdrojem. Při souběhu connected_no_data a vynechaného zdroje je hlavním důvodem chybění dat z připojeného zdroje. Nejde o prohlášení, že všechny zdroje sekce mají stejný stav.

_absent_section připojí nadpis a volitelný dodatečný obsah, jen pokud _absence_box něco vrátí. Když náhradní důvod chybí, vrátí prázdný text. To nezaručuje, že se následně objeví plná sekce: například nedostatek nocí může zablokovat její běžnou větev.

Tyto helpery obsluhují náhradní obsah Oury, dechu a saturace, unikátních analýz, spánku, Body Battery a kroků. Přesné seznamy použitých zdrojů jsou argumenty jednotlivých volání; samotná existence podpory metriky v registru neznamená, že ji každé volání zahrne.

### Aktuální omezení při jednorázovém vynechání

Datový registr umí čtvrtý důvod „Na přání pacienta vynecháno z této zprávy“. Současný _absence_box však zvlášť větví pouze no_data; ostatní důvody vykreslí stejným šedým obalem. U vynechaného zdroje proto správný nadpis o vynechání doplní větou, že pacient zařízení nepoužívá.

Rozpor byl reprodukován přes **původní build_overview, absence_for, _absence_box, _absent_section a skutečný výraz náhradní sekce Oury**. Syntetický zdroj zůstal connected=True a měl 10 dní dat, přesto se ve fragmentu objevilo obojí. Jde o nález FIND-D3-611. Aplikace nebyla při dokumentování změněna.

Při čtení takové zprávy rozlišujte výslovné vynechání od závěru o vlastnictví zařízení. Tabulka zdrojů má pro vynechání vlastní větev. Jiná, již dříve evidovaná nepřesnost obecné souhrnné věty při prázdném seznamu used je samostatný FIND-D3-346; nejde o totožnou funkci.

## Označení zdroje a malého počtu údajů

advanced.data_sources_used je samostatná mapa jednotlivých metrik. Políčko available se interpretuje takto:

| Hodnota available | Tabulka zdrojů | Samostatný popisek zdroje |
|---|---|---|
| None nebo chybějící | Řádek se vynechá | Prázdný text |
| False | Oranžová informace „data chybí“ | Prázdný text |
| True | Zdroj a počet s jednotkou | Šedý popisek se zdrojem a počtem |

Pole days neznamená ve všech řádcích kalendářní dny. unit="x" označuje počet měření, například krevního tlaku. unit="noci" používá noční počty; _src_label u nich volá společné skloňování pro jednu, dvě až čtyři a ostatní hodnoty. Jiná jednotka má v tomto popisku text „dny“.

_src_txt pro dech/saturaci sestaví více zdrojů seřazených podle klíče, jejich názvy získá z registru a připojí počty dní. Neznámý klíč zachová jako název. Tyto počty nesčítá ani neurčuje, zda jde o vzájemně odlišné dny.

_low_data_warn ukáže oranžovou poznámku pouze při pravdivém available a **0 < days < min_d**. Výchozí minimum je 3; volající pro spánek používá 5, pro stres, Body Battery a kroky výchozí 3. Nula poznámku tohoto helperu nezapne — má ji vysvětlit jiná větev dostupnosti. Helper popisuje počet jako dny bez ohledu na předanou jednotku; pro význam noci je rozhodující příslušný řádek a sekce.

Malá barevná tečka _dsu_dot_color má jiné pravidlo: dostupný řádek je zelený od počtu 5, jinak oranžový; nedostupný řádek je také oranžový. Nejde o společný práh se zmíněnou poznámkou 3/5. Pět zde čte stejné pole days, takže u tlaku se týká pěti měření. None se k této funkci v běžném řádkovém průchodu vůbec nedostane.

## CALC-REPORT-DOSTUPNOST: barvy kvality a výběr odznaků

_dq_badge dostává hotové procento a text názvu. Procento znovu nepočítá:

| Hodnota před formátováním | Textová barva | Pozadí a symbol |
|---|---|---|
| Alespoň 80 % | Zelená #28a745 | Světle zelená, zaškrtnutí |
| Alespoň 50 %, méně než 80 % | Tmavá žlutohnědá #856404 | Světle žlutá, upozornění |
| Méně než 50 % | Červená #dc3545 | Světle červená, křížek |

_doc_dq_col používá stejné tři textové barvy pro stručnou lékařskou hlavičku. Jde o **vlastní barevné pásmo dostupnosti dat**, ne o klasifikaci glykémie, zdravotního stavu nebo dodržování léčby.

Barva se vybere před zobrazením celého procenta. Syntetických 49,9 % se proto může zobrazit jako 50 % v červené barvě. Helper procento neomezuje do intervalu 0–100 a nepřijímá None jako „neznámé“; platnost hodnoty musí zajistit předchozí datová vrstva.

Základní CGM, dny s dávkou z pera a jídla mají odznak bez této wearable brány. Kroky, spánek a stres se přidají jen při odpovídajícím zdroji. Odznak HR se v této konkrétní části vztahuje k Health Connect a je vázán na jeho přítomnost, přestože jiná tepová metrika může pocházet z Garminu či Oury.

Známý přehled bez vhodné wearable přidá neutrální vysvětlení, že se kroky, spánek, tep a stres nehodnotí. Starší data bez přehledu ponechají původní odznaky. Při interpretaci proto potřebujeme znát i původ reportového slovníku.

Tyto procentní odznaky jsou odlišné od [relativní kvality dat hodinek](../medicina/kvalita-dat-wearables.md), jejíž 100 % představuje vlastní nejlepší den zdroje. Stejná barva nebo stejné procento neznamenají stejný jmenovatel.

## Když nelze hodnotit glykemický blok

_blk_nodata_html vytvoří neutrální šedý důvod místo procenta v bloku dne:

| Důvod v payloadu | Vysvětlení |
|---|---|
| duvod_nodata="pokryti" a známé pokryti_pct | Kolik času senzor pokryl a požadavek alespoň 70 % |
| duvod_nodata="chybi_udaj" | Chybí potřebný údaj pod 3,0 nebo nad 13,9 mmol/L ve starším slovníku |
| Jiný nebo nedostatečný důvod | Počet měření n a starší minimum 12 měření |

Prahy se načítají z export_report, při selhání importu má renderer vlastní záložní 12 a 70,0. Tento helper podmínku dostatku dat nepočítá: **vysvětluje už předané rozhodnutí nodata**. Nepoužívá stejné minimum jako obecný odznak 50/80 %.

Pokrytí formátuje na celé procento, takže například 69,9 může být v textu 70. Skutečný důvod a předané nezaokrouhlené číslo se zaokrouhlením nemění. Celý box připomíná, že nula v nehodnotitelném bloku by neměla být čtena jako potvrzení příznivého průběhu.

## Ověření a návaznosti

**102/102 kontrol** vykonalo původní těla 14 helperů s výslovně dodaným okolním stavem. Součástí byly původní čisté funkce registru, jeho datové třídy a skutečné mapy priorit. Databázové modely a I/O callbacky ve specifikacích byly pouze nevolané nosiče identity; nepřipojovala se žádná databáze ani zařízení.

Vykonány byly také vybrané původní podmínky odznaků, smyčka tabulky zdrojů a náhradní výraz Oury. Byly ověřeny běžné stavy, jednorázové vynechání, neznámý přehled, malé počty, hranice barev a pořadí zaokrouhlení. Šest historických revizí odlišuje původní dvouvětvový renderer od pozdějšího doplnění důvodu vynechání do registru. [Podrobný rozsah](../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

Úplné HTML, finální překlad, prohlížeč zdravotního reportu a klinické převzetí zde vykonány nebyly. Funkce jsou mapovány na [registr zdrojů](registr-wearables.md), [výběr priorit](priorita-wearables.md) a [uživatelský postup tvorby zprávy](../uzivatel/report-a-sdileni.md).

## Dostupnost glykemických bloků

[Semafory a mapy](../medicina/report-semafory.md) dokládají vlastní vyhodnocení dostupnosti: semafory používají zaokrouhlené časové pokrytí nejméně 70 %, kompatibilní vstup bez pokrytí nejméně 12 čtení. Malá mapa má samostatné minimum 3 měření a používá jejich počty. Tyto podmínky nejsou zaměnitelné.
