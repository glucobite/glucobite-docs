# Jak GlucoBite zařazuje krevní tlak

[Medicínská a matematická příručka](README.md) · [Zápis tlaku](../uzivatel/profil-a-mereni.md#zapsat-krevní-tlak) · [API](../api/profil-a-mereni.md) · [Reference](../reference/backend/profil-a-mereni.md)

Karta CALC-BP-CLASSIFICATION. Vlastník: zdravotní záznamy; odborný posuzovatel dosud nepřevzal. Stav: původní serverová funkce přečtena a vykonána na modelových dvojicích 9. října 2026. [Platnost vydání](../zmeny/vydani.md).

## Implementované pravidlo

Vstup jsou dvě celá čísla v mmHg. _classify vyhodnotí následující řádky v tomto pořadí a po prvním splnění skončí. Samotná klasifikace neověřuje měřicí přístroj, podmínky měření ani dlouhodobý průměr.

| Pořadí | Podmínka | Serverový výstup |
|---|---|---|
| 1 | systolický ≥140 **nebo** diastolický ≥90 | hypertension2 |
| 2 | systolický ≥130 **nebo** diastolický ≥80 | hypertension1 |
| 3 | systolický ≥120 | elevated |
| 4 | žádná předchozí | normal |

Tím se například 119/90 zařadí do nejvyšší větve, přestože systolická složka je nízká. Výstup se při sestavení odpovědi znovu dopočítá. Není uloženou diagnózou ani příkazem změnit léčbu. Aplikace tímto pomocníkem nerozlišuje další samostatnou krizovou kategorii, podmínky těhotenství, děti ani individuální léčebný plán; nesmí se z něho vyvozovat, že stejné slovní označení znamená stejnou naléhavost všech hodnot.

## Validace a chybějící údaje

API vyžaduje systolický 80–250 a diastolický 40–150, navíc diastolický < systolický. To jsou vlastní meze zápisu. Funkce _classify je sama nehlídá; stojí až za vstupní validací. Při PATCH se nejdříve složí dvojice z nových a zachovaných čísel, ověří a teprve pak změní řádek. Chybějící povinná složka nového záznamu nedává kategorii normal, nýbrž neplatný vstup. Puls nemění zařazení. Mobilní odznak kontroluje pouze dvojici tlaků, proto může zůstat viditelný i při chybně zadaném pulsu; celkové uložení ho přesto odmítne.

## Modelové příklady a důkaz

| Dvojice | Očekávání podle pořadí pravidel | Stav |
|---|---|---|
| 119/79 | normal | Prošlo |
| 120/79 a 129/79 | elevated | Obě prošly |
| 130/79 a 119/80 | hypertension1 | Obě prošly |
| 139/89 | hypertension1 | Prošlo |
| 140/79 a 119/90 | hypertension2 | Obě prošly |
| Nový záznam 100/100 | Odmítnout vstup | Prošlo |
| Oprava 130/80 pouze na diastolický 135 | Odmítnout bez změny poznámky a tlaku | Prošlo |

Přesná shoda kategorií bez numerické tolerance; celočíselné vstupy nejsou zaokrouhlovány uvnitř klasifikátoru. [Výsledek](../vyvoj/overeni-dokumentace.md#overeni-profil-mereni) rozlišuje vykonání klasifikátoru a schémat od izolovaných ORM/handlerů. Přímé serverové zkoušky neprokazují zobrazení barev na telefonu ani klinickou výkonnost. Původní mobilní _classification, _classColor a _classLabel nově prošly osmi stejnými hraničními dvojicemi; validátor navíc ověřil neplatné vstupy. [54 mobilních kontrol](../vyvoj/overeni-dokumentace.md#overeni-tlak-mobil) má výslovné nosiče barev a symbolické překlady, nikoli skutečný Flutter widget či ověření kontrastu.

## Co podporují externí zdroje

Číselné větve odpovídají americkému členění pro dospělé, které zveřejňuje AHA v přehledu doporučení z roku 2025, bod 4. Shoda s tímto členěním je zde porovnání zdroje s kódem, nikoli důkaz původu implementace či validace jednotlivého měření GlucoBite. [AHA 2025 — Top Things to Know](https://professional.heart.org/en/science-news/2025-high-blood-pressure-guideline/top-things-to-know).

Evropské ESC 2024 používá odlišné členění: zvýšený tlak v ordinaci zahrnuje systolický 120–139 nebo diastolický 70–89 mmHg; hypertenzi ponechává od 140/90. Nelze proto přejmenovat výstup GlucoBite na evropskou kategorii bez vysvětlení rozdílu. Ověřena relevantní pasáž primárního článku a bod 4 oficiálních klíčových sdělení; plné posouzení doporučení není dokončeno. [ESC — článek](https://academic.oup.com/eurheartj/article/45/38/3912/7741010?login=false), [ESC — klíčová sdělení](https://www.escardio.org/static-file/Escardio/Guidelines/Products/Essential%20Messages/2024%20EM/Essential%20Messages_2024%20HTN.pdf).

Aktivní bibliografie reportu obsahuje také LX5-02, materiál ADA 2026 pro léčbu potvrzené hypertenze u lidí s diabetem. Přečtený text pojednává o léčebných cílech a intervencích; sám nedokládá čtyři kategorie konkrétního jednorázového záznamu v aplikaci. [ADA — Treating Hypertension in People with Diabetes](https://professional.diabetes.org/sites/dpro/files/2026-04/treatinghypertension_hcp-march2026.pdf).

## Aktualizace zdrojů a otevřené odborné otázky

Ověřeno 9. října 2026. U AHA byla nalezena oprava z 11. listopadu 2025, DOI 10.1161/CIR.0000000000001396, PMID 41212942. Dostupný indexovaný text vydavatele uvádí opravy tabulky novinek a informací o léčbě rezistentní hypertenze, nikoli zde porovnávaných čtyř mezí. Přímé otevření PDF původního dlouhého doporučení i opravy selhalo; karty proto rozlišují přečtený oficiální přehled a indexované znění opravy. [Záznam opravy](https://pubmed.ncbi.nlm.nih.gov/41212942/), [vydavatel opravy](https://www.ahajournals.org/doi/pdf/10.1161/CIR.0000000000001396).

Pro ESC jsou k 29. říjnu 2026 obsahově doloženy dvě navázané opravy. [Únorová oprava ehaf031](https://academic.oup.com/eurheartj/article/46/14/1300/8006480) mění řádek léčiva v tabulce S13 suplementu; pro tento přehled je dostupný indexovaný primární text, přímé otevření selhalo. [Oprava ehaf659](https://academic.oup.com/eurheartj/article/46/45/4949/8251519), zveřejněná online 11. září 2025 v prosincovém čísle, opravuje počet rizikových faktorů v části suplementu o preeklampsii; primární HTML bylo přímo přečteno. Tyto dvě uvedené změny nezasahují zde srovnávané meze klasifikace tlaku měřeného v ordinaci. Závěr neznamená úplné posouzení doporučení ani vyloučení dalších aktualizací. [Oficiální vydání ESC](https://www.escardio.org/guidelines/clinical-practice-guidelines/all-esc-practice-guidelines/elevated-blood-pressure-and-hypertension/).

Odborně zbývá posoudit vhodnost názvů a barev pro zamýšlené použití, odlišení měření doma od ordinace, vysvětlení chybějící krizové větve a soulad celého návodu s aktuálními doporučeními. Technická shoda podmínek není odborné schválení.

[Reportový kontext léčebného cíle](report-klinicke-popisky.md) je oddělen od této klasifikace záznamu. Věta a neutrální čáry se u pediatrie potlačují; neznamenají automatickou diagnózu.


## Souhrn v lékařském reportu

[Reportová karta tlaku](../technika/report-zdravotni-rady.md) vysvětluje použití této klasifikace na již zaokrouhlené průměry i na jednotlivé řádky. Současné HTML classification souhrnu nečte. Jeho trend porovnává poloviny systolických měření s ostrým prahem nad 5 mmHg; nejde o samostatnou diagnózu.
