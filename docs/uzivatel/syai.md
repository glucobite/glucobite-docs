# Syai: zapnutí, poslední hodnota a diagnostika

[Uživatelská příručka](README.md) · [Technický popis](../technika/syai-obrazovka.md) · [Příjem a fronta](../technika/syai-prijem-a-fronta.md) · [Podpora serveru](../technika/syai-server-podpora.md) · [Doložená vydání](../zmeny/vydani.md)

Syai se připojuje přes aplikaci senzoru ve stejném telefonu. Tato kapitola popisuje zapnutí příjmu a význam údajů v detailu GlucoBite podle nynějšího zdroje.

Návod rozlišuje současný zdroj a doloženou instalaci. Doplnění diagnostiky zápisu do místní databáze obsahuje APK od **1.39.0+53** (sestavení **29. října 2026 v 15:06**). Podle `EVIDENCE-BUILDU-APK.md` a `CHANGELOG-APK.md` (čteno 11. listopadu 2026) bylo tehdy nejnovější vydané a u majitele nainstalované APK **1.44.0+58** (sestavení 6. listopadu v 07:23, instalace hlášená 6. listopadu v 08:11). APK **1.45.0+59** bylo postaveno 11. listopadu v 09:58, ale nenainstalováno. APK **1.46.0+60** se čtením z Health Connect bylo postaveno 11. listopadu ve 22:46 (z commitu `2aef011b2`) a tehdy čekalo na instalaci. Podle `CHANGELOG-APK.md` (čteno 12. listopadu 2026) je APK **1.46.0+60** od **12. listopadu dopoledne** u majitele nainstalované, přes 1.44.0+58 bez odinstalace. Podle `CHANGELOG-APK.md` čteného 17. listopadu 2026 ho 16. listopadu nahradilo APK **1.46.1+61** a 17. listopadu APK **1.46.2+62** (nainstalované 17. 11. 2026). Při hlášené kontrole 1.39.0+53 bylo Syai nezapnuté a pozdější hlášení tuto diagnostickou větev nedokládají, proto instalace sama neprokazuje její vykonání. [Evidence vydání](../zmeny/vydani.md) uvádí rozsah jednotlivých dokladů; na starší aplikaci nový řádek nemusí být dostupný.

## Otevření a předpoklady

Otevřete **Menu → Senzor** (obrazovka **Senzory (CGM)**) a klepněte na **Syai**. Podle zdroje to platí i pro starší APK 1.46.0+60; v Nastavení senzor není (dřívější znění této kapitoly uvádělo Nastavení). Stejná zapínací karta se používá i při prvním průvodci. Příjem je určený Androidu. Karta na jiné platformě zobrazí omezení a tlačítko zapnutí znepřístupní. Nápovědy v APK 1.46.0+60 (pruh, oznámení, průvodce) ještě radí „Nastavení → Senzory“; po úpravě z 13. 11. 2026 (commit `9b636bf08`) radí **Menu → Senzor**, tak je to i v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71).

GlucoBite zde nevyžaduje jméno a heslo účtu Syai. Hodnoty přebírá z aplikace Syai ve stejném telefonu; se senzorem přes Bluetooth komunikuje aplikace Syai. Karta žádá potvrdit, že senzory používáte, oficiální aplikaci máte nainstalovanou a spojení s ní funguje.

V předchozím APK 1.44.0+58 uvádí integrovaný návod GlucoBite v aplikaci Syai cestu **Profil → Syai Health Ecosystem**, dále tlačítko **Connect Now with …** (připojení k jinému open-source systému pro řízení pumpy) a po příslušném souhlasu zapnutí **Enable share data with …** (sdílení dat s tímto systémem). Uvádí také výjimku z optimalizace baterie pro obě aplikace. Uvedené názvy jsou součástí českého návodu GlucoBite. Funkčnost postupu v externí aplikaci a nastavení konkrétního telefonu vyžaduje samostatné ověření. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) je návod jiný, viz [Čtení z Health Connect](#health-connect).

<a id="health-connect"></a>
<a id="čtení-z-health-connect-připravená-verze-zatím-nevydaná"></a>

## Čtení z Health Connect

> Tento oddíl platí pro nainstalované APK **1.52.0+72**, stejně jako pro předchozí **1.51.0+71**. Ve starším APK **1.44.0+58** přebírá GlucoBite hodnoty Syai jen přímým sdílením z aplikace Syai podle návodu výše.

**Proč:** Podle projektového zápisu z 11. 11. 2026 posílá aplikace Syai přímé sdílení jen do jiného open-source systému pro řízení pumpy, takže k GlucoBite nedorazí. Zápis z 12. 11. 2026 v `STAV-VYDANI-VEN-2026-11-05.md` uvádí pro týž stav jinou příčinu: Syai 2026 podle něj posílá data jen do Health Connect. Podle obou zápisů cesta přes přímé sdílení k GlucoBite nevede. APK 1.46.0+60 proto čte hodnoty, které Syai zapisuje do Health Connect. Podle textu aplikace je zapisuje se zpožděním asi 2–5 minut.

**Postup** (podle textu na kartě; průchod na telefonu majitele 12. 11. 2026 popisuje odstavec za seznamem):

1. V aplikaci Syai otevřete **Profil → Ekosystém Syai Health → Health Connect**, připojte ji a povolte zápis glukózy.
2. V GlucoBite zapněte Syai a na kartě klepněte na **Povolit čtení z Health Connect**. Systém se zeptá na čtení glukózy a na čtení na pozadí. Nainstalované APK 1.51.0+71 (úprava z 13. 11. 2026, commit `9b636bf08`) tlačítko ukáže stejně, dokud chybí čtení glukózy. Když už je čtení glukózy povolené a Health Connect ve vašem telefonu čtení na pozadí neumí, tlačítko neukáže a karta místo toho poradí Health Connect aktualizovat (viz tabulka níže).
3. První hodnota by podle karty měla přijít do 5 minut. V předchozím APK 1.44.0+58 tento postup ani tlačítko nejsou.

**Ověřeno na telefonu majitele 12. 11. 2026** (projektový zápis v `CHANGELOG-APK.md` podle screenshotů majitele a časů na serveru, bez hodnot glykémie): Po instalaci bylo Syai v GlucoBite vypnuté, ačkoli čtení z Health Connect bylo povolené, a aplikace proto správně nic nepřebírala. Po **Zapnout Syai** se dohnalo 50 minut zpět a Přehled ukázal obě čidla jako aktivní (Dexcom jako prioritní). Se zamčeným telefonem (asi 11:45–12:06) přicházely hodnoty na server po 5 minutách bez mezer, asi 1 minutu po měření. Kontrola po 24 hodinách, která má ukázat limity čtení Health Connect, je naplánovaná na 13. 11. **Ověřeno vlastníkem dne 12. 11. 2026** podle pozdějšího zápisu `STAV-VYDANI-VEN-2026-11-05.md` (commit `536bec2fa` z 12. 11. 2026, SHA-256 souboru `35d2c9ba5306…`): hodnoty Syai se v aplikaci načítají a zobrazují a karta Syai s posledním čtením z Health Connect je v pořádku. Týž zápis uvádí, že zkušební notifikace alarmu (PS-5) přišla; to není zkouška skutečného alarmu nízké glykémie z hodnot Syai. Platí to pro jeden telefon majitele s APK 1.46.0+60, ne pro každý telefon nebo verzi aplikace Syai. Po úpravě z 13. 11. 2026 (commit `9b636bf08`), kterou má i nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71), je čtení šetrnější: když Syai delší dobu nic nezapíše, aplikace se Health Connect ptá jen každé 3 minuty místo každé minuty, a čekání na každé volání je omezené na 30 sekund. Kontrola po 24 hodinách se proto týká APK 1.46.0+60.

**Co ukazuje karta Syai v části Health Connect:**

| Text na kartě | Co znamená |
|---|---|
| „Čtení z Health Connect je povolené ✅“ | Health Connect je k dispozici a obě oprávnění jsou udělená. Neznamená to, že hodnoty právě chodí. |
| „Chybí oprávnění ke čtení glukózy z Health Connect…“ | Oprávnění ke glukóze chybí. Stejný text se ukáže i tehdy, když stav oprávnění nejde zjistit. |
| „Chybí oprávnění ke čtení na pozadí…“ | Hodnoty mohou přicházet jen s otevřenou aplikací a se zavřenou aplikací z nich alarmy nepoběží. |
| „Health Connect v tomto telefonu čtení na pozadí neumí…“ (úprava z 13. 11. 2026, commit `9b636bf08`) | Health Connect ve vašem telefonu je starší a čtení na pozadí neumí. Hodnoty Syai přijdou jen s otevřenou aplikací a se zavřenou aplikací z nich alarmy nepoběží. Aktualizujte Health Connect v Obchodě Play a vraťte se na kartu. Tlačítko Povolit se v tomto případě neukáže. |
| „Health Connect v tomto telefonu není k dispozici…“ | Hodnoty Syai touto cestou nepřijdou. |
| „Stav Health Connect se nepodařilo zjistit.“ | Aplikace stav nezjistila; nejde o potvrzení, že je vše v pořádku. |
| „Poslední čtení z Health Connect: HH:MM“ | Čas posledního **pokusu** o čtení, i neúspěšného. Není to čas poslední hodnoty glykémie. |
| „Poslední čtení z Health Connect selhalo (…). Zkusí se znovu za 5 minut.“ | Čtení skončilo chybou; v závorce je jen technický druh chyby. |

**Alarmy:** Hodnota ze Syai jde stejnou cestou jako u ostatních senzorů a platí pro ni stejná nastavení alarmů. Aplikace hlídá čas měření, ne čas načtení, takže starou hodnotu nevyhodnotí jako novou. Když hodnoty nepřicházejí, prahový alarm z nich nevznikne; upozorní vás upozornění **Ztráta signálu** (pokud ho máte zapnuté) a upozornění, že Syai neposílá data.

**Když hodnoty z Health Connect nechodí, zkontrolujte:** zapnuté Syai na kartě, oprávnění v části Health Connect, zápis glukózy v aplikaci Syai a výjimku z optimalizace baterie pro obě aplikace. Pokud zápis hodnoty do GlucoBite selže, karta to nehlásí; aplikace to sama zkusí znovu nejpozději asi za 5–6 minut.

## Zapnutí

1. Zaškrtněte potvrzení na kartě.
2. Stiskněte **Zapnout Syai**. Při chybějícím potvrzení se objeví výzva k zaškrtnutí; tlačítko samotné není předem vypnuté kvůli prázdnému checkboxu.
3. Počkejte na dokončení. Při práci je potvrzení a ovládání znepřístupněné.
4. Zkontrolujte stav a čerstvý čas skutečně přijaté hodnoty. Samotný stisk nebo přepnutí textu nepotvrzuje uložení měření na server.

Návod na kartě očekává první hodnotu přibližně do 5 minut. Stavový helper ale přechází z čekání na stav bez dat podle vlastní 15minutové hranice; pětiminutový text není garantovaná lhůta. Při chybě zapnutí se zobrazí důvod. Nastavení se zapisuje ve více krocích, takže chyba neprokazuje, že se nic nezměnilo. Po chybě znovu ověřte zobrazený stav a příchod hodnot.

## Pět stavů karty

| Text | Co označuje | Co ověřit |
|---|---|---|
| **Vypnuto** | Lokální příjem není podle předvoleb zapnutý. | Pro použití projděte potvrzení a zapnutí. |
| **Čekám na první hodnotu…** | Zapnuto, příslušný stav ještě spadá do čekacího okna. | Aplikaci Syai, spojení se senzorem a sdílení. |
| **Syai připojeno ✅** | Předvolby hlásí dostatečně čerstvý čas poslední hodnoty. | Také samotný údaj a čas; není to serverový handshake ani potvrzení původu. |
| **Zatím nepřišla žádná hodnota** | Po čekacím okně chybí použitelný záznam přijetí. | Kroky uvedené na kartě. |
| **Syai neposílá data (déle než 15 minut)** | Dříve přijatá hodnota je podle stavového helperu stará. | Aplikaci Syai, Bluetooth spojení, sdílení a podmínky běhu na pozadí. |

Stavová karta obnovuje předvolby přibližně každých 20 sekund. Čas přijetí, místní DB kopie, odeslání a serverová podpora jsou samostatné informace. Přítomný zelený text nepotvrzuje všechny tyto kroky.

## Poslední hodnota a otisk podpisu

Spodní část detailu nejprve ukazuje načítání. Potom rozliší nejnovější nesmazanou místní DB hodnotu zdroje Syai, novější čas hodnoty dosud jen ve frontě nebo stav bez hodnoty. Má-li předvolba novější čas než DB, stránka místo staré DB hodnoty vysvětlí čekání na přenos do historie a odkáže na otevření Přehledu. Při vypnutí příjmu může historická DB hodnota zůstat vidět.

Aktuální detail formátuje číslo na jedno desetinné místo s **tečkou** a pevnou jednotkou **mmol/L**. Na tomto konkrétním místě nepoužívá společný jazykový helper ani přepočet do zvolené jiné jednotky. Čas píše jako den, měsíc, hodiny a minuty bez roku a označení pásma.

Pod hodnotou je uložený otisk podpisu aplikace Syai. Bez první hodnoty stránka vysvětluje budoucí uložení otisku. Když už hodnota přišla a otisk chybí, vysvětlí neznámý otisk po přijetí. Zobrazený otisk a kontrola odesílatele mají svůj technický význam; nejde o potvrzení přesnosti měření.

Na rozdíl od stavové karty nemá rodič detailu vlastní periodickou obnovu. Jeho údaj a diagnostika se načtou při vstupu a po callbacku zapnutí/vypnutí. Pro nové načtení se vraťte a detail znovu otevřete. Chyby čtení mohou skončit pouze v diagnostickém logu, takže prázdný řádek sám neprokazuje, že v telefonu nejsou žádná data.

## Varování a diagnostické řádky

Varování o nejasném původu hodnot žádá prověřit aplikaci a sdílení; podle textu karty hodnoty nadále zůstávají použité pro zobrazení a alarmovou cestu. Je to samostatná kontrola, nikoli změna nastavení dávky nebo IOB.

Detail může navíc ukázat nadlimitní počet starých dílů fronty, neznámý stav fronty, odloženou záchrannou frontu dřívějšího účtu a jeden z důvodů čekajícího odesílání: server podporu neoznámil, odmítl zdroj jako neznámý nebo podporu nelze ověřit. Frontová diagnostika se čte i při vypnutém Syai; serverové stavové řádky se načítají jen při zapnutém příjmu. Nepřítomnost řádku není zkouškou úspěšné synchronizace.

U serverového problému zkontrolujte spojení a verzi/vlastní server podle samostatného technického průchodu. Odesílání má cache podpory a přesné podmínky potvrzení po položkách; věta o budoucím automatickém odeslání sama nepotvrzuje, že server přijal všechny body. Odložená data dřívějšího účtu se nepoužívají automaticky pod novým účtem; mají vlastní exportní a přenosový postup.

## Zápis do místní databáze

Pokud se zobrazí upozornění, že zápis Syai do místní databáze selhává, GlucoBite má uložený příznak dřívější chyby. Řádek ukáže první uložený čas problému a poslední diagnostický odhad počtu čekajících hodnot.

Počet není přesné počítadlo neúspěšných zápisů. Hodnota 0 může být pouze náhradní zobrazení, když druhý údaj chybí. Upozornění také nemusí zmizet při každém předčasně ukončeném pokusu; maže se při čistě dokončeném přenosu bez chyby zápisu.

Otevřete znovu Přehled nebo Syai detail a zkontrolujte, zda upozornění po dalším přenosu zmizí. Pokud zůstává, zachovejte frontu a neprovádějte kroky, které by mazaly data, dokud příčinu neprověříte.

Pokud je uložený čas této chyby, řádek se objeví před dalšími diagnostickými řádky. Čte se i při vypnutém Syai. Chybějící nebo nulový počet není důkaz, že všechny body byly uložené; při čtení obrazovky jde o poslední uložený diagnostický údaj. Znovuotevření detailu obnoví zobrazení, ale samo nepotvrzuje úspěšný zápis.

Upozornění samo nepotvrzuje ztrátu hodnot, doručení na server ani klinickou správnost glykémie. Nejde ani o potvrzení, že právě teď databáze stále selhává. Podrobné příčiny, hranici dávky a meze uložení předvoleb vysvětluje [příjem a fronta](../technika/syai-prijem-a-fronta.md).

## Vypnutí

Stiskněte **Vypnout Syai**. Další potvrzovací dialog v této kartě není. Tento přepínač je určený k vypnutí příjmu Syai a nemění nastavení ostatních CGM zdrojů. Historie a souborová fronta mají samostatná pravidla zachování a úklidu.

Při chybě vypnutí tato metoda jen zapisuje diagnostický log a znovu načte stav; nemá vlastní viditelné chybové hlášení jako zapnutí. Proto po dokončení zkontrolujte stav karty. Na stránce zůstává poznámka GlucoBite, že jde o doplněk a hlavní alarmy mají zajišťovat nastavení a aplikace příslušného senzoru.

## Hranice tohoto návodu

Postup vychází z nynějšího zdroje. Nebyl proveden průchod skutečnou aplikací Syai, telefonem, připojeným senzorem ani skutečným účtem. Doložené sestavení a instalace komponent nejsou shodné pojmy a mají vlastní evidenci vydání. [Reference 39 jednotek](../reference/mobile/syai-obrazovka.md) vysvětluje přesné podmínky jednotlivých stavů. Zobrazení alarmové poznámky je součást aplikace, nikoli nové odborné schválení v tomto dokumentačním běhu.
