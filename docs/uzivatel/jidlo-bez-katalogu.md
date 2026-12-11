# Jídlo bez katalogu: zadat sacharidy ručně

[Uživatelská příručka](README.md) · [Jídlo a návrh](jidlo-a-navrh.md) · [Karta návrhu](karta-navrhu.md) · [Deník](denik.md) · [Platnost vydání](../zmeny/vydani.md)

Tuto cestu použijte, když znáte sacharidy celého snědeného jídla a nepotřebujete nejprve vybírat katalogovou předlohu. Najdete ji přes **+ → Jídlo bez katalogu**. Z obrazovky Jídlo s AI se sem dostanete také volbou **Zadat sacharidy ručně**, včetně stavu bez připojeného ChatGPT.

## Vyplnění a uložení

1. Do **Sacharidy celkem (g)** napište množství za všechno, co právě zapisujete. Přijímá se čárka i tečka, například `32,5`. Číslo musí být větší než 0 a nejvýše 500g; jde o mez formuláře, nikoli doporučené množství jídla.
2. Volitelně doplňte název. Prázdný se uloží například jako **Jídlo 18:40** podle času jídla. Vlastní název musí projít kontrolou katalogového názvu, mimo jiné mít 2–120 znaků a neobsahovat odkazy či znaky `<` a `>`.
3. Porci a jednotku použijte jako popis snědeného množství. Prázdná porce znamená 1; povolené číslo je 0,01–2000 a jednotky jsou g, ml, ks nebo porce. **Zadané sacharidy se počtem porcí znovu nenásobí.** Dvě porce se zadanými celkovými40g znamenají 40g za obě porce.
4. Zkontrolujte čas a případně doplňte poznámku. Při otevření ze samostatné nabídky se čas zachytí při otevření formuláře. Při přechodu z Jídla s AI se přenáší čas začátku tohoto postupu.
5. Chcete-li stejnou předlohu používat příště, zaškrtněte **Uložit do katalogu na příště**. V ručním formuláři je tato volba předem vypnutá. Katalogová položka bude obsahovat zadané sacharidy právě na zde uvedenou porci.
6. Klepněte na **Uložit a spočítat dávku**. Nejprve se uloží záznam jídla. Potom aplikace posoudí, zda může nabídnout kartu návrhu.

Čas, jednotku a ostatní údaje dokončete před klepnutím na uložení. Současný formulář část polí během zápisu stále dovoluje upravovat. Změna času nebo jednotky v této chvíli se může projevit na následující kartě, zatímco uložené jídlo již obsahuje původní hodnoty. Po úspěchu zůstává ukládací tlačítko blokované a stránka se vrací zpět; opětovné klepnutí nemá vytvořit další záznam.

## Co uvidíte po uložení

| Výsledek | Význam a další krok |
|---|---|
| Otevře se karta návrhu | Jídlo už je zaznamenané. Zkontrolujte podklady a pokračujte podle [návodu ke kartě](karta-navrhu.md). Otevření karty samo nezapisuje podání inzulinu. |
| Aplikace vysvětlí, že není spojení | Jídlo se uložilo místně a čeká na synchronizaci. Návrh vyžadující server se v tomto kroku nenabídne. |
| Aplikace uvede, že jde o zpětný záznam | Jídlo je uložené, ale časová brána nabídku dávky nepovolila. Přesnou implementaci hranice popisuje [technická kapitola](../technika/rychle-jidlo-obrazovky.md). |
| „Jídlo je uložené i v katalogu.“ | Vznikla také předloha. Jde o oddělenou informaci od záznamu snědení a synchronizace. |
| Objeví se chyba ukládání | Podívejte se nejprve do Deníku a při zvolené katalogové volbě také do katalogu. Chyba může přijít po dokončení některého zápisu; opakování bez kontroly může vytvořit duplicitu. |

Zrušení navazující karty dávky nemaže jídlo. Zavření dosud nepotvrzeného formuláře žádné nové jídlo nevytváří. Odchod během rozběhnutého zápisu jej však touto stránkou neruší; výsledek ověřte v Deníku.

## Oprava vstupu

Prázdné sacharidy mají vlastní výzvu k doplnění. Nula, záporné číslo, smíchaná čárka s tečkou, jednotka napsaná do čísla nebo neúplný zápis jako `12,` nejsou platné. Číslo porce také nesmí být nulové či mimo meze. Opravte označené pole a uložte znovu. Neplatný formulář v tomto kroku nic nezapisuje.

Poznámka se při uložení zbaví okrajových mezer a prázdná se nepřenáší jako obsah. Tato cesta nevyžaduje AI odpověď ani připojení ChatGPT. Katalogová předloha a místní výskyt mají vlastní průběh, který vysvětluje [synchronizace](synchronizace.md).

## Rozsah ověření

Postup vychází ze současného kódu a 77 izolovaných kontrol společného dokumentačního ověření ručního formuláře, kontroly odhadu a předání kartě. Přesné snímky obrazovek a nový průchod na skutečném telefonu zatím nejsou převzaté. Doložená sestavená verze a poslední instalace jsou oddělené v [přehledu vydání](../zmeny/vydani.md).
