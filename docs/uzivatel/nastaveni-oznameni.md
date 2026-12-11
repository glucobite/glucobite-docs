# Změnit jednotlivé volby v Notifikacích

[Uživatelská příručka](README.md) · [Jak číst upozornění](upozorneni.md) · [Denní připomínka dávky](denni-pripominka-davky.md)

Stránka **Menu → Upozornění** nastavuje jednotlivé alarmy, informační texty a připomínky. Stav systémového povolení je samostatný řádek nahoře. Zapnutý přepínač konkrétního alarmu proto sám nepotvrzuje, že Android dovolí jeho zobrazení nebo zvuk.

Platnost: současný dokumentovaný zdroj mobilu z 24. 10. 2026. Postupy jsou zkontrolované proti implementaci a textům rozhraní; průchod na skutečném telefonu zatím nebyl proveden. Uváděné číselné rozsahy popisují dostupné ovladače aplikace.

## Otevření, načítání a ukládání

1. Otevřete **Menu → Upozornění**. Nahoře může být podle stavu obnovy nastavení zobrazen její banner; při známém dobrém stavu bez neobnovených položek nebo před prvním načtením zůstává skrytý. Dále najdete **Historii upozornění**, odkaz **Zdroje dat** a řádek systémového povolení.
2. Nechte stránku načíst uložené hodnoty. Zpočátku kreslí výchozí hodnoty bez společného ukazatele načítání; některé údaje se doplňují později. První zobrazené číslo proto nemusí být konečná uložená volba.
3. Změňte konkrétní přepínač nebo ovladač. Stránka nemá společné tlačítko **Uložit**. Většina prahů se zapisuje při pohybu posuvníku; hranice kontroly po jídle a jednotky denní připomínky až při jeho uvolnění.
4. Pro kontrolu stránku znovu otevřete a po načtení ověřte volbu. Změněný vzhled během zápisu není potvrzení dokončeného uložení, přenosu na server nebo doručení alarmu.

Pro návrat nastavte původní hodnotu. Tlačítko zpět nevrací již provedené změny. Pokud se hodnota po dalším otevření vrací, mohl selhat zápis nebo načtení; tato stránka u všech ovladačů nezobrazuje samostatnou chybu. [Obnova nastavení](obnova-nastaveni.md) vysvětluje samostatný stavový banner.

## Systémové povolení

| Zobrazený stav | Co udělat a co znamená |
|---|---|
| Probíhá zjišťování | Vyčkejte na dokončení dotazu. Nejde o výsledek povolení. |
| Povoleno systémem | Řádek nemá tlačítko pro další žádost. Tato informace neověřuje zvuk konkrétního kanálu, Nerušit ani přesné budíky. |
| Systém dovoluje další žádost | Klepněte na **Povolit**, dokončete systémový dialog a zkontrolujte nově načtený stav. |
| Je nutné změnit volbu v systému nebo se stav nepodařilo zjistit | Otevřete nabízené systémové nastavení. Po návratu do aplikace zkontrolujte řádek znovu. Samotné otevření nastavení ještě volbu nezmění. |

Návrat aplikace do popředí spustí nové zjištění. Během čekání může zůstat vidět předchozí výsledek. Kategorie „Povoleno systémem“ slučuje v současné implementaci i omezené systémové povolení; není potvrzením všech podmínek doručení. Přepínače níže jsou na tomto řádku nezávislé.

## CGM alarmy a prahy

Zapněte požadovaný řádek. Pod zapnutým alarmem se objeví jeho číselný ovladač; vypnutí jej skryje. Změna jednotlivého přepínače nevypíná ostatní alarmy.

| Řádek | Co vybíráte | Rozsah ovladače | Krok |
|---|---|---|---|
| Alarm nízké glykémie | Prahovou glykémii | 2,0–5,0 mmol/l | 0,1 mmol/l |
| Alarm vysoké glykémie | Prahovou glykémii | 7,0–15,0 mmol/l | 0,1 mmol/l |
| Glykémie nad prahem a stoupá | Glykémii používanou navazujícím pravidlem | 4,0–12,0 mmol/l | 0,5 mmol/l |
| Glykémie pod prahem a klesá | Glykémii používanou navazujícím pravidlem | 2,5–6,0 mmol/l | 0,1 mmol/l |
| Rychlý vzestup | Rychlost změny | 0,10–0,50 mmol/l/min | 0,05 mmol/l/min |
| Rychlý pokles | Rychlost změny | 0,02–0,20 mmol/l/min | 0,02 mmol/l/min |
| Ztráta signálu | Časovou mez bez dat | 5–60 minut | 5 minut |

Tyto ovladače výslovně používají mmol/l a mmol/l/min; obecná volba zobrazování v mg/dl je na této stránce nepřepíná. Prahové číslo není celý algoritmus alarmu. Význam čerstvosti, trendu, opakování a případného mlčení popisuje [příručka upozornění](upozorneni.md) a [pravidla alarmů](../medicina/alarmy.md).

Číslo rychlosti se zde zobrazuje na jedno desetinné místo, přestože se ukládají dvě. Například uložená hodnota 0,02 se může ukázat jako 0,0. Zobrazené 0,0 proto v tomto ovladači samo nedokládá uloženou nulu. Poloha posuvníku navíc může být omezena na jeho rozsah, zatímco text stále vychází z dříve načtené hodnoty. Podrobnosti zachycuje [technický výklad ovladačů](../technika/nastaveni-oznameni.md).

## Další informační a rizikové volby

| Přepínač | Účinek a souvislost |
|---|---|
| Riziko hypoglykémie | Ukládá volbu vícefaktorového upozorňování. Přepnutí samo nespouští výpočet ani neověřuje dostupnost jeho vstupů. [Rizikové skóre](../medicina/rizikove-skore-a-nocni-vzorec.md). |
| Noční hypo vzorec | Ukládá volbu upozorňování podle nočního vzorce. Popis historie na obrazovce není údaj o skutečně dostupné historii vašeho účtu. [Význam pravidla](../medicina/rizikove-skore-a-nocni-vzorec.md). |
| Pizza efekt připomínky | Zapnutí uloží povolení; samo nevytvoří nový plán. Vypnutí také zkouší zrušit již naplánovanou pizza připomínku a podle výsledku může zobrazit zprávu. [Plánované připomínky](planovane-pripominky.md). |
| Prediktivní hypo varování | Ukládá volbu prediktivního upozornění. Nápis o dalších 30 minutách není novým měřením ani potvrzením předpovědi. [Pravidla alarmů](../medicina/alarmy.md). |
| Upozornění při korekci | Ovládá vysvětlující text v aplikaci. Není to přepínač systémové notifikace. [Výklad dávky](../medicina/davka.md). |
| Kontrola CGM 2 h po jídle | Ukládá místní zapnutí kontroly a zpřístupní její hranici. Přepnutí samo neposílá tuto hranici na server ani přímo neruší všechny již čekající položky. [Serverová cesta](../technika/alerty-server.md). |

## Hranice kontroly po jídle

1. Zapněte **Kontrola CGM 2 h po jídle**.
2. V části **Hranice pro upozornění** nastavte hodnotu mezi 5,0 a 15,0 mmol/l po 0,5 mmol/l.
3. Posuvník uvolněte. Teprve tím se zahájí zápis hodnoty a pokus předat ji na server. Samotné tažení je jen náhled.
4. Pokud se objeví hláška, že server nepotvrdil uložení, považujte přenos za čekající. Další pokus může nastat při novém otevření stránky nebo navazujícím cyklu kontroly po jídle. Zobrazení místní hodnoty není serverový ACK.

Práh při otevření může pocházet z čekající místní volby, serveru, místní paměti nebo výchozí hodnoty. [Čekající práh kontroly po jídle](../technika/mistni-nastaveni.md) rozlišuje tyto zdroje. Dvouhodinový text na stránce neznamená přesně načasované nepřetržité sledování každého jídla; skutečná serverová kontrola má vlastní okno a podmínky. Text aplikace o „konzervativní“ a „standardní“ hodnotě je její vlastní popisek.

## Připomínka měření tlaku

1. Zapněte **Připomínka měření TK**. Ve starší verzi 1.41.0+55 je přepínač bez diakritiky: **Pripominka mereni TK** ([doklady vydání](../zmeny/vydani.md#run5-nenasazeno)). **Platnost vydání k 17. listopadu 2026:** majitel hlásí instalaci APK 1.42.0+56 dne 1. listopadu, 1.43.0+57 dne 4. listopadu, 1.46.0+60 dne 12. listopadu (přes 1.44.0+58; 1.45.0+59 se neinstalovalo, [doklady instalace](../zmeny/vydani.md#nasazeni-syai-hc-20261112)), 1.46.1+61 dne 16. listopadu a nyní používaného 1.46.2+62 dne 17. listopadu (pokaždé přes předchozí verzi, [doklady](../zmeny/vydani.md#vydani-darovani-20261117)). [Doklady run5/run6](../zmeny/vydani.md#run5-nenasazeno) rozlišují sestavení, nasazení serveru a instalaci. Tyto doklady nenahrazují původní zdrojový přezkum ani nový průchod tímto postupem na telefonu.
2. V **Interval** vyberte **7 dní**, **14 dní** nebo **30 dní**.
3. Klepněte na zobrazený čas v **Čas připomínky**, vyberte hodinu a minutu a potvrďte systémový časový dialog. Zrušení dialogu bez potvrzení novou volbu nezapíše.
4. Zkontrolujte nový čas na stránce a později po jejím opětovném otevření. Změna intervalu, času i zapnutí spouští pokus přepočítat plán; zobrazený čas není důkaz přijetí plánu systémem.

Vypnutím přepínače se uplatní vypínací větev služby. Výpočet dalšího termínu, vztah k poslednímu měření a výpadky popisují [plánované připomínky](planovane-pripominky.md). Nejde o záznam nového měření tlaku.

## Denní připomínka dávky

Po zapnutí **Denní připomínka dávky** se objeví čas, **Dávka**, **Typ inzulínu**, **Pero**, **Po aplikaci** a **Diagnostika upozornění**.

| Volba | Co se skutečně mění |
|---|---|
| Čas připomínky | Potvrzená hodina a minuta se uloží a zavolá se přepočet plánu. |
| Dávka | 1–60 U po celých jednotkách. Zapisuje se až po uvolnění posuvníku a přepočítává plán. Jde o obsah připomínky. |
| Typ inzulínu | **Rychlý** nebo **Pomalý**; změna uloží typ a přepočítá plán. |
| Pero | **Bez pera** nebo načtené pero. Nabídka není filtrována podle právě vybraného typu inzulínu. Tato samotná změna plán okamžitě nepřepočítává. |
| Po aplikaci | **Uložit do DB** nebo **Načíst přes NFC** ukládá volbu navazujícího chování. Samotné přepnutí plán okamžitě nepřepočítá, neprovede NFC a nevloží dávku. |

Popisek **Uložit do DB** nevystihuje současnou notifikaci: její specifikace akční tlačítka nemá. Živé klepnutí otevírá příslušnou cestu záznamu nebo NFC podle aktuální obsluhy. Zobrazení připomínky ani její položka v historii nepotvrzují podání nebo uložení dávky. Úplný [postup denní připomínky](denni-pripominka-davky.md) vysvětluje rovněž odložení a rozdíl otevření formuláře od záznamu.

Při chybějícím dříve vybraném peru může pole ukazovat prázdnou volbu, aniž tím byla stará uložená identita automaticky odstraněna. Výslovná volba **Bez pera** ji z této větve odstraní. Ověření pera a případný záznam dávky mají samostatné postupy.

## Diagnostika upozornění

**Diagnostika upozornění** v zapnuté dávkové sekci provádí aktivní test: může otevřít žádosti o systémová oprávnění, zobrazit okamžité testovací oznámení a naplánovat další test přibližně za 60 sekund. Není to jen čtení uloženého stavu.

1. Klepněte jednou na **Diagnostika upozornění** a dokončete případné systémové dialogy.
2. Vyčkejte na výsledkový dialog. Jeho obsah lze posouvat; obsahuje text kontroly i nápovědu.
3. Porovnejte výsledek s tím, co se skutečně ukázalo v systému. Text o odeslání není potvrzením viditelného oznámení, zvuku nebo budoucího doručení běžných alarmů.
4. Klepněte na **Zavřít**. Zavře se pouze dialog; tato akce sama neruší naplánovaný test.

Pokud dialog obsahuje chybu, neposuzujte všechny kanály podle jediné hlášky. [Diagnostika](diagnostika.md) a [přesné budíky](../technika/presne-budiky.md) vysvětlují další rozlišení. Dokumentační běh tento test na zařízení nespouštěl.

## Historie, zdroje a řešení potíží

**Historie upozornění** otevírá místní archiv; jeho detail, smazání a chyby načtení mají [samostatný návod](historie-oznameni.md). **Zdroje dat** je navigační odkaz do zdravotního centra, není druhým přepínačem sledovaných zdrojů.

| Pozorování | Co zkontrolovat |
|---|---|
| Prahový posuvník chybí | Zda je zapnutý příslušný přepínač nad ním. |
| Rychlost ukazuje 0,0 | Přesnost zobrazení na této stránce je jedno desetinné místo; nejde automaticky o uloženou nulu. |
| Hodnota se krátce po otevření změní | Stránka načítá skupiny postupně a nemá společný ukazatel dokončení. |
| Hodnota se po návratu neudržela | Ověřte stav po načtení a případnou chybu obnovy. Přepínač nemá univerzální potvrzení zápisu. |
| Změna pera či Po aplikaci hned nezměnila oznámení | Tyto dva handlery pouze ukládají volbu; aktuální plán závisí na dalším skutečném přepočtu služby. |
| Povoleno systémem, ale alarm nepřišel | Ověřte čerstvost dat, pravidlo konkrétního alarmu, systémový kanál, přesné budíky a běh na pozadí. [Postup kontroly](upozorneni.md). |
| Po zavření diagnostiky se objevil test | Zavření výsledkového dialogu naplánovaný test samo neruší. |

[Přesný technický kontext](../technika/nastaveni-oznameni.md) propojuje každou volbu s jejím úložištěm a navazující službou. Stav zdrojové kontroly se tím nemění na převzetí telefonu nebo odborné schválení číselných hodnot.
