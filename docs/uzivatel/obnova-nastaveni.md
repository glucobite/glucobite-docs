# Obnova nastavení po instalaci a změně účtu

[Uživatelská příručka](README.md) · [Nastavení](nastaveni.md) · [První spuštění](prvni-spusteni.md) · [Účet a data](ucet-a-data.md) · [Upozornění](upozorneni.md) · [Technické podrobnosti](../technika/obnova-nastaveni.md)

Obnova ze serveru pomáhá vrátit vybrané prahy upozornění, typ senzoru, typ pera a jednotku glykémie. **Není to úplná kopie předchozího telefonu.** Připojení služeb, systémová oprávnění, další preference a zdravotní data mají své vlastní kroky. Uložené typy zařízení samy neznamenají připojený senzor nebo načtené pero.

## Postup

1. Přihlaste se ke správnému účtu a připojte telefon k internetu. V průvodci pokračujte podle [prvního spuštění](prvni-spusteni.md).
2. V **Nastavení** a v nastavení **Upozornění** si přečtěte případný řádek o obnově. Pokud píše, že nastavení nebylo ověřeno nebo se nepodařilo stáhnout, klepněte na **Zkusit teď**. Během pokusu ukazuje **Zkouším…**.
3. Po pokusu zkontrolujte skutečné hodnoty prahů a přepínačů. Zmizelý řádek sám nepotvrzuje, že se přenesly všechny preference, ani že je připojený senzor. Podívejte se také na jednotku glykémie a vybraný typ zařízení.
4. Další volby, například jazyk, motiv, délku grafu, vyhlazení a oprávnění Androidu, ověřte samostatně. Tato služba obnovy je ze své zálohy automaticky nevrací.
5. Připojení CGM ověřte v [Senzorech](senzory.md) podle skutečně nových dat; běh na pozadí a doručování v [Upozorněních](upozorneni.md). Samotný přepínač v obnoveném nastavení tuto kontrolu nenahrazuje.

Běžná obnova zachová hodnotu, kterou jste již vědomě nastavili na tomto telefonu. Ruční tlačítko není příkaz přepsat všechny místní volby serverovou verzí. Pokud se některý práh liší od vašeho zamýšleného nastavení, zkontrolujte příslušné pole přímo; nejde o doporučení měnit léčbu podle výchozích čísel aplikace.

## Jak číst výsledek

| Co vidíte | Co to znamená a co udělat |
|---|---|
| Nastavení zatím nebylo ověřeno proti serveru | Telefon nemá doloženou úspěšnou obnovu. Zkuste připojení a ruční pokus; nezaměňujte předvyplněná čísla za obnovené osobní hodnoty. |
| Nastavení se nepodařilo stáhnout ze serveru | Pokus nemá platný úspěch. Zkontrolujte přihlášení/připojení, potom **Zkusit teď**. Technický kód pomůže při diagnostice. |
| Prahy můžou být VÝCHOZÍ, ne vaše | Telefon má zástupné hodnoty nebo právě změnil účet. Než se budete spoléhat na upozornění, ověřte konkrétní nastavení. |
| Prahy jsou obnovené, ale typ senzoru / pera / jednotka se nepodařily uložit | Některá preference zabezpečeného úložiště stále chybí. Zkontrolujte jmenované položky v Nastavení a použijte ruční opakování. Po dosažení tohoto stavu už automatické opakování této služby nepokračuje. |
| Žádný řádek | Může jít o uložený dřívější úspěch, ale také o dosud nenačtený stav banneru. Není to souhrnný test instalace, aktuální sítě ani úplného přenosu nastavení. |

Červená zdůrazňuje konkrétní možnost výchozích prahů. Oranžová označuje neověřenou obnovu nebo zbývající problém trezoru. Řádek neblokuje aplikaci a není zvukovým alarmem.

## Kdy se pokus opakuje

Dokud není uložený úspěch, běžná synchronizace může opakovat stažení. Obvykle musí od posledního pokusu uplynout alespoň 15 minut a telefon nemá právě měnit nastavení. Není zaručený přesný čas dalšího pokusu: záleží také na běhu synchronizace a telefonu. **Zkusit teď** může spustit přímý pokus dříve.

Pokud server pro účet dosud žádná nastavení nemá, je to platný prázdný výsledek. Telefon potom může zálohovat vlastní hodnoty. Nejde o obnovení hodnot ze starého telefonu, který žádnou zálohu neodeslal.

Po pozdější chybě ručního pokusu může zůstat starší úspěch a řádek se nemusí ukázat. Pro nové posouzení otevřete stránku znovu a ověřte i konkrétní hodnoty. Jestli problém trvá, použijte [diagnostiku](diagnostika.md) a uveďte kód chyby a verzi aplikace; neposílejte přihlašovací údaje.

**ID:** `GUIDE-SETTINGS-RESTORE`. **Stav ověření:** postup odvozený z kompletní služby a banneru; chybové větve služby vykonány na syntetických datech. Průchod na čistě instalovaném telefonu a skutečné selhání jeho zabezpečeného úložiště zatím nejsou dokumentačně vyzkoušené. [Verze a dostupnost](../zmeny/vydani.md).

## Co ověřit u obnovených per

Pera mají samostatnou zálohu, která se načítá jen při prázdném místním seznamu. Po obnově zkontrolujte model a **Krok pera (pro „Na pero“)**: model se nepřenáší a automatická volba kroku se proto může změnit. Výslovně uložený krok se zachovává. Nastavení automatických prostřiků a jejich značky nejsou součástí této kopie. Přetrvávající vlastník předchozího účtu může za doložených podmínek blokovat zálohu nově přidaných per. Podrobnosti má [záloha konfigurace per](../technika/pera-zaloha-a-barvy.md).
