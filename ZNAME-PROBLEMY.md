# Známé problémy GlucoBite

[Rozcestník](docs/README.md) · [Dokumentované verze a platnost](docs/zmeny/vydani.md) · [Uživatelská příručka](docs/uzivatel/README.md) · [Provoz](docs/provoz/README.md)

GlucoBite je aplikace ve vývoji. Sestavujete si ji a používáte na vlastní odpovědnost. Na této stránce jsou věci, kterých jsme si všimli a které budeme v dalších verzích prověřovat a podle potřeby opravovat. Některé z nich možná vůbec nejsou chyba, jen chování, které stojí za to znát. Seznam průběžně procházíme a doplňujeme. Aplikace v běžném provozu funguje; když vám některý bod vadí, můžete ji používat jinak, nebo ji nepoužívat.

**Stav k 10. prosinci 2026: Sestava 1.0.0, první veřejná verze, vydaná 8. prosince 2026.** Body o mobilní aplikaci jsme 23. listopadu 2026 porovnali se zdrojovým kódem APK 1.48.1+65 (kód aplikace je v něm stejný jako v 1.48.0+64). 25. listopadu 2026 jsme prošli změny v APK 1.48.2+67 a 1.49.0+68, 1. prosince 2026 změny v APK 1.49.1+69 a 1.50.0+70 a 7. prosince 2026 změny v APK 1.51.0+71 (u majitele 3.–7. 12. 2026) a 1.52.0+72 (Sestava 1.0.0, u majitele od 7. 12. 2026). Opravy v nich se týkají alarmu nízké glykémie a připojení Dexcomu (body níže); ostatní body s „APK 1.48.1+65 a starší“ nebo „až 1.48.1+65“ tyto verze neopravují, takže platí i pro APK 1.48.2+67 až 1.52.0+72. 7. prosince 2026 jsme prošli také změny serveru 1.56.9 a 1.56.10 a dohledu 1.18.9 a 1.18.10, 8. prosince 2026 změny serveru 1.56.11 a dohledu 1.18.11 ze Sestavy 1.0.0 (server mění jen značku vydání, dohled jen matici verzí) 9. prosince 2026 seznam známých problémů z předávacího listu Sestavy a 10.–11. prosince 2026 nálezy nezávislých auditů Sestavy 1.0.0 o návrhu dávky a upozorněních (oddíl Návrhy a texty upozornění: na co si dát pozor). Platí pro tyto verze:

| Součást | Verze |
|---|---|
| Mobilní aplikace (Android) | APK **1.52.0+72** (u majitele od 7. 12. 2026), stejné jako v Sestavě 1.0.0. Předtím APK 1.51.0+71 (3.–7. 12. 2026). |
| Server (backend) | **1.56.11** ze Sestavy 1.0.0 (nasazen 8. 12. 2026); proti 1.56.10 (nasazen 7. 12. 2026) mění jen značku vydání pro kontrolu nové verze. Body o serveru platí i pro 1.56.4 až 1.56.11, pokud bod neuvádí jinak. |
| Dohledové centrum | **1.18.11** ze Sestavy 1.0.0 (nasazen 8. 12. 2026); proti 1.18.10 (nasazen 7. 12. 2026) mění jen matici verzí. Body o dohledu platí i pro 1.18.3 až 1.18.11, pokud bod neuvádí jinak. |
| Garmin widget / ciferník | **1.31.0** / **0.3.0** (na hodinkách u majitele od 18. 11. 2026; stejné verze jsou v Sestavě 1.0.0) |

Co znamená stav u bodu:

- **Prověřujeme**: bod víme, zatím jsme ho neopravili. Může se ukázat, že jde o záměrné chování.
- **Otevřené**: bod z nezávislé kontroly Sestavy 1.0.0 (oddíl Návrhy a texty upozornění); oprava v kódu zatím hotová není a bod platí pro aktuální verze.
- **Opraveno ve vydané verzi** (u bodu „Opraveno ve vydaném APK …“ nebo „Opraveno v Sestavě 1.0.0“): oprava je ve vydané nebo nasazené verzi uvedené u bodu. Bod platí jen pro starší verze, které má bod u „Týká se“. Kvůli takovému bodu další verzi nepotřebujete, stačí mít verzi s opravou.
- **Opraveno v kódu, čeká na vydání**: oprava je hotová ve zdrojovém kódu, ale v žádné vydané verzi ještě není. Dokud nevyjde verze s opravou, bod platí. Na této stránce teď žádný bod v tomto stavu není.
- **Opraveno v Sestavě 1.0.0** (patří mezi opravené ve vydané verzi): oprava je v první veřejné verzi (APK 1.52.0+72, server 1.56.11, dohled 1.18.11). Sestava vyšla 8. 12. 2026; APK 1.52.0+72 je u majitele od 7. 12. 2026, server 1.56.11 a dohled 1.18.11 jsou nasazené od 8. 12. 2026 (opravy serveru obsahoval už server 1.56.10, nasazený 7. 12. 2026). Dokud tuto verzi nemáte, bod platí.

Body o upozorněních a alarmech popisují jen to, co se děje. Nastavení a význam upozornění vysvětlují stránky [Nastavení oznámení](docs/uzivatel/nastaveni-oznameni.md) a [Upozornění](docs/uzivatel/upozorneni.md).

---

## Deník a ruční záznamy

### Vymazaný údaj v opravě léčby hypoglykémie se vrátí

- **Co se může stát:** V Deníku můžete v opravě léčby hypoglykémie vymazat množství, jednotku nebo poznámku. Aplikace to uloží, ale server prázdnou hodnotu nepřevezme a po další synchronizaci se původní údaj vrátí.
- **Týká se:** APK 1.48.1+65 a starší, server 1.56.4; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Když chcete údaj odstranit, záznam smažte a zadejte ho znovu bez něj.
- **Stav:** Prověřujeme.

### Množství léčby hypoglykémie nad 100 zůstane neodeslané

- **Co se může stát:** Aplikace v opravě léčby hypoglykémie přijme i množství nad 100 (například překlep). Server takové číslo odmítne, záznam zůstane jen v telefonu a při každé synchronizaci se ho aplikace znovu pokusí odeslat.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Opravte množství na skutečnou hodnotu (do 100). Synchronizace pak proběhne.
- **Stav:** Prověřujeme.

### Oprava záznamu může zaokrouhlit číslo

- **Co se může stát:** Při opravě HbA1c, váhy, dávky inzulinu nebo léčby hypoglykémie v Deníku se číslo předvyplní zaokrouhlené na jedno desetinné místo. Když změníte jen čas, typ nebo poznámku a uložíte, uloží se i zaokrouhlené číslo (například 2,24 → 2,2). Podobně laboratorní hodnoty se předvyplní na dvě desetinná místa a ruční ISF a ICR v Profilu i v kroku Profil průvodce na jedno desetinné místo a při uložení jiného pole se odešlou zpět.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Před uložením se podívejte na předvyplněné číslo. Pokud má původní hodnota víc desetinných míst, dopište ji celou. Profil popisuje stránka [Profil a měření](docs/uzivatel/profil-a-mereni.md).
- **Stav:** Prověřujeme.

### Nečitelně zapsané číslo nemusí vždy ukázat chybu

- **Co se může stát:** Některá pole na nečitelný zápis neupozorní:
  - Referenční mez laboratorní hodnoty zapsaná například jako „1,2,3“ nebo jen „,“ se uloží jako prázdná, bez hlášky.
  - Při opravě HbA1c nebo váhy v Deníku tlačítko Uložit při nečitelné hodnotě nebo hodnotě mimo povolený rozsah nic neudělá a chybu neukáže. Záznam zůstane beze změny.
  - Při opravě ruční glykémie v Deníku extrémně dlouhé číslo (stovky číslic) neukáže obvyklou chybu pole a nic se neuloží.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Čísla pište jednoduše, s nejvýš jednou desetinnou čárkou. Když se okno opravy po klepnutí na Uložit nezavře, zkontrolujte zapsané číslo. Po uložení se podívejte na záznam v Deníku.
- **Stav:** Prověřujeme.

### Dvojí klepnutí na Uložit může vytvořit dva záznamy

- **Co se může stát:** U ruční glykémie a u přidání HbA1c nebo váhy z grafu vývoje není tlačítko Uložit během ukládání zablokované. Rychlé dvojí klepnutí může vytvořit dva stejné záznamy.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Klepněte jednou a počkejte. Případný dvojitý záznam v Deníku smažte.
- **Stav:** Prověřujeme.

### Popisky času u dávek a jídel

- **Co se může stát:** Ve výběru jídla k dávce znamená popisek „+30min od dávky“ jídlo snědené 30 minut **před** dávkou, ne po ní. Popisek „podobné dávky stejného pera do minuty“ se ukazuje u dávek vzdálených až 90 sekund. V Deníku se text „pre-bolus“ může objevit i u dávky jiného než rychlého inzulinu. Jde jen o text, uložená čísla a vazby se tím nemění.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Řiďte se časem jídla, který je v popisku uvedený.
- **Stav:** Prověřujeme.

### Hledání v Deníku a vlastní období

- **Co se může stát:** Když během hledání v Deníku zvolíte vlastní období a pak hledání zavřete, Deník se může vrátit k období zvolenému před hledáním. Žádné záznamy se neztrácejí.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Nejdřív hledání zrušte, potom zvolte období. Viz [Deník](docs/uzivatel/denik.md).
- **Stav:** Prověřujeme.

## Průvodce, nastavení a účet

### Průvodce po přihlášení ukáže výchozí trendové prahy

- **Co se může stát:** Když se po přihlášení (například po přeinstalaci nebo přepnutí účtu) znovu otevře průvodce, pruh říká, že hodnoty jsou předvyplněné ze serveru. Ze serveru se ale předvyplní jen cílové rozmezí. Prahy „Glykémie nad prahem a stoupá“ a „Glykémie pod prahem a klesá“ ukážou výchozí hodnoty a po dokončení průvodce se uloží ty.
- **Týká se:** APK 1.46.2+62 až 1.48.1+65; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Po dokončení průvodce zkontrolujte cílové rozmezí v Menu → Pacientský profil a hodnoty v Menu → Upozornění („Glykémie nad prahem a stoupá“ a „Glykémie pod prahem a klesá“). Viz [První spuštění](docs/uzivatel/prvni-spusteni.md) a [Nastavení oznámení](docs/uzivatel/nastaveni-oznameni.md).
- **Stav:** Prověřujeme.

### Nápovědy radí cestu přes „Nastavení“, která v aplikaci není

- **Co se může stát:** Texty průvodce odkazují na „Nastavení → Profil“, „Nastavení → Zásoby“ a „Nastavení → Čím léčím hypoglykémii“. Průvodce, pruh na Přehledu, některá oznámení a karta Syai radí „Nastavení → Senzory“. Tyto položky jsou v Menu, senzory v Menu → Senzor.
- **Týká se:** APK 1.46.0+60 a starší.
- **Jak obejít:** Hledejte je v Menu. Viz [Senzory](docs/uzivatel/senzory.md).
- **Stav:** Opraveno ve vydaném APK 1.46.1+61.

### Řádek „Čím léčím hypoglykémii“ může ukázat „nevyplněno“

- **Co se může stát:** Shrnutí v průvodci čte jen to, co má telefon uložené. Pokud se katalog léčby hypoglykémie do telefonu ještě nenačetl, řádek ukáže „nevyplněno“, i když ho na serveru máte.
- **Týká se:** APK 1.46.2+62 až 1.48.1+65; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Otevřete katalog léčby hypoglykémie, aby se načetl ze serveru. Viz [Katalog léčby hypoglykémie](docs/uzivatel/katalog-lecby-hypo.md).
- **Stav:** Prověřujeme.

### Po změně hesla nemusí fungovat přihlášení otiskem prstu

- **Co se může stát:** Změna hesla v aplikaci neaktualizuje heslo uložené pro přihlášení otiskem prstu nebo obličejem. Další takové přihlášení může selhat.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Po změně hesla se jednou přihlaste ručně novým heslem; aplikace si ho uloží.
- **Stav:** Prověřujeme.

### Upozornění na změnu časového pásma

- **Co se může stát:** Aplikace porovnává posun nového pásma jen v několika okamžicích roku. Při přesunu mezi pásmy, která mají stejný zimní i letní posun, ale jiné datum přechodu na letní čas, proto upozornění na změnu pásma nevznikne. Nové pásmo se do profilu na serveru přesto uloží. Čekající upozornění se navíc může na sdíleném telefonu ukázat i po přepnutí na jiný účet.
- **Týká se:** APK 1.46.2+62 až 1.48.1+65; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Při cestování zkontrolujte pásmo podle stránky [Změna časového pásma](docs/uzivatel/zmena-casoveho-pasma.md). Upozornění, které se ukáže po přepnutí účtu, se týká předchozího účtu.
- **Stav:** Prověřujeme.

## Návrhy a texty upozornění: na co si dát pozor

Tyto body vzešly z nezávislé kontroly Sestavy 1.0.0 (10. 12. 2026). Týkají se návrhů dávky a textů některých upozornění. Oprava v kódu zatím hotová není, proto platí pro APK 1.52.0+72 a server 1.56.11.

Žádný návrh ani upozornění GlucoBite není pokyn k léčbě. Řiďte se plánem, který máte od svého lékaře. Stejné body ukazuje web GlucoBite na stránce Známé problémy (karty V1 až V20).

### Návrh rychlého inzulinu i bez předepsaných dávek k jídlu

- **Co se může stát:** Aplikace počítá celkovou denní dávku ze všech zapsaných inzulinů, tedy i z bazálního. Po několika dnech zápisů (stačí pět uzavřených dnů) z ní odvodí poměr pro sacharidy a po zápisu jídla může nabídnout číselný návrh rychlého inzulinu, i když v historii žádnou dávku k jídlu nemáte. Příklad z kontroly: 20 U bazálního inzulinu denně a jídlo 50 g vedou k návrhu 2 U.
- **Týká se:** Kdo si v aplikaci zapisuje jen bazální (dlouhodobý) inzulin, například při diabetu 2. typu, a nemá od lékaře předepsaný rychlý inzulin k jídlu. Verze: APK 1.52.0+72, server 1.56.11.
- **Jak obejít:** Řiďte se plánem od lékaře. Pokud vám lékař rychlý inzulin k jídlu nepředepsal, návrh dávky nepoužívejte a nabídku zavřete. Jídlo zůstane zapsané i bez dávky.
- **Stav:** Otevřené (V1).

### Volba „Z historie“ může započítat korekci dvakrát

- **Co se může stát:** Volba „Z historie“ vychází z dávek, které jste si k témuž jídlu dali dřív. Pokud tehdejší dávka obsahovala i korekci vysoké glykémie, aplikace ji vezme celou jako dávku na jídlo a přičte k ní dnešní korekci. Návrh pak může vyjít vyšší než výpočet z gramů. Příklad z kontroly: dřívější dávky 5 U (z toho 1 U korekce), dnes 40 g a glykémie 10 mmol/l: „Z historie“ 7 U, „Z gramů“ 6 U.
- **Týká se:** Kdo u návrhu dávky k jídlu používá volbu „Z historie“ (aplikace ji nabídne, když stejnou porci máte v historii aspoň třikrát i s dávkou) a má zrovna glykémii nad cílem. Verze: APK 1.52.0+72, server 1.56.11.
- **Jak obejít:** Řiďte se plánem od lékaře. Při volbě „Z historie“ zkontrolujte (například v Deníku), zda dřívější dávky k tomuto jídlu neobsahovaly korekci. Pokud ano, porovnejte návrh s volbou „Z gramů“.
- **Stav:** Otevřené (V2).

### Odhad citlivosti může nahradit faktor od lékaře

- **Co se může stát:** Pro danou denní dobu může aplikace místo vaší ruční hodnoty použít vlastní odhad citlivosti. Dialog, který na velký rozdíl mezi odhadem a ruční hodnotou upozorňuje, se v tomto případě neukáže. Příklad z kontroly: ruční ISF 3, odhad 1,5, glykémie 12 mmol/l a cíl 6 mmol/l: návrh korekce 4 U místo 2 U.
- **Týká se:** Kdo má v Profilu ručně zadaný faktor citlivosti na inzulin (ISF) a v některé denní době zapsal aspoň pět korekcí, ze kterých aplikace citlivost odhadne. Verze: APK 1.52.0+72, server 1.56.11.
- **Jak obejít:** Řiďte se plánem od lékaře. Na kartě návrhu zkontrolujte, jaký faktor citlivosti byl použit. Když se liší od hodnoty od lékaře, návrh nepoužívejte.
- **Stav:** Otevřené (V3).

### Pevný čas podání „10 min před jídlem“ i při nízké glykémii

- **Co se může stát:** Karta návrhu ukazuje řádek „Aplikujte 10 min před jídlem“. Číslo 10 je pevné: nezohledňuje druh inzulinu ani to, že je glykémie nízko nebo klesá. Při glykémii pod 4,5 mmol/l aplikace návrh zmenší, řádek s časem ale zůstane. Při glykémii pod 3,9 mmol/l návrh dávky nedá vůbec.
- **Týká se:** Kdo dostane kladný návrh dávky k jídlu. Verze: APK 1.52.0+72, server 1.56.11.
- **Jak obejít:** Řiďte se plánem od lékaře. Kdy si inzulin podat, určuje váš plán, ne tento řádek. Při nízké nebo klesající glykémii ho nepoužívejte vůbec.
- **Stav:** Otevřené (V4).

### Stoupající glykémie přidá k návrhu 0,5 U i pod cílem

- **Co se může stát:** Při stoupajícím trendu přičte aplikace k návrhu pevných 0,5 U, i když je glykémie pod cílem. Nezkoumá, proč glykémie stoupá: po ošetřené hypoglykémii stoupá kvůli snědeným sacharidům a návrh tak může vyjít vyšší. Příklad z kontroly: jídlo 20 g, glykémie 5,0 mmol/l a cíl 6,0 mmol/l: při stoupání 2,0 U, při stabilní glykémii 1,5 U.
- **Týká se:** Kdo si nechá navrhnout dávku k jídlu, když glykémie stoupá a je přitom pod cílem, například krátce po ošetření hypoglykémie. Verze: APK 1.52.0+72, server 1.56.11.
- **Jak obejít:** Řiďte se plánem od lékaře. Po ošetřené hypoglykémii berte návrh dávky s rezervou a postupujte podle toho, co máte s lékařem domluvené pro jídlo po hypoglykémii.
- **Stav:** Otevřené (V5).

### Upozornění na předpověď nízké glykémie uvádí gramy sacharidů

- **Co se může stát:** Upozornění může obsahovat řádek „Doporučení: ~5g rychlých sacharidů“. Číslo vzniká jen z předpovědi trendu, ne z vaší osobní reakce na sacharidy. Prakticky vychází vždy 5 nebo 6 g, ať je situace jakákoli.
- **Týká se:** Kdo dostává upozornění, že glykémie klesá a předpověď na 30 minut vychází pod 3,9 mmol/l. Verze: APK 1.52.0+72.
- **Jak obejít:** Řiďte se plánem od lékaře. Gramy sacharidů z upozornění neberte jako pokyn. Upozornění berte jako varování, že glykémie klesá: změřte se a postupujte podle svého plánu pro hypoglykémii.
- **Stav:** Otevřené (V6).

### Rada „Zvažte snědení ~… g sacharidů“ u návrhu dávky

- **Co se může stát:** Místo dávky aplikace napíše, že aktivní inzulin převyšuje potřebu jídla, a přidá „Zvažte snědení ~… g sacharidů.“ Gramy počítá zjednodušeným převodem z faktoru citlivosti (bez něj 10 g na 1 U), ne podle vašeho sacharidového poměru ani vaší reakce na sacharidy. Příklad z kontroly: přebytek 1 U a ISF 2 vedou k radě 6 g.
- **Týká se:** Kdo si nechá spočítat návrh dávky ve chvíli, kdy aktivní inzulin (IOB) převyšuje to, co je potřeba na jídlo. Verze: APK 1.52.0+72, server 1.56.11.
- **Jak obejít:** Řiďte se plánem od lékaře. Gramy sacharidů z této rady neberte jako pokyn. Změřte se a postupujte podle svého plánu, při nízké nebo klesající glykémii podle plánu pro hypoglykémii.
- **Stav:** Otevřené (V7).

### Upozornění po jídle píše „stále nad 10“ i při nižší hodnotě

- **Co se může stát:** Několik hodin po jídle se aplikace podívá na glykémii. Je-li nad vaší hranicí, text upozornění vždy zní „CGM stále nad 10. Zvažte korekci.“, i když naměřená hodnota byla například 8,5 mmol/l. Skutečná hodnota je v titulku upozornění.
- **Týká se:** Kdo má pro kontrolu glykémie po jídle nastavenou vlastní hranici nižší než 10 mmol/l. Verze: APK 1.52.0+72, server 1.56.11.
- **Jak obejít:** Řiďte se plánem od lékaře. Rozhodující je hodnota v titulku upozornění, ne věta „nad 10“. Výzvu ke korekci neberte jako pokyn; o korekci rozhodujte podle svého plánu.
- **Stav:** Otevřené (V8).

### Stará nízká hodnota může vyvolat hlášení „Aktivní hypoglykémie“

- **Co se může stát:** Když server dostane glykémii pod 3,9 mmol/l, odpoví hlášením „Aktivní hypoglykémie“ s radou o rychlých sacharidech (~15 g) dřív, než ověří, jak je hodnota stará. Stejně odpoví i na hodnotu starou hodinu. Telefon počítá stáří v celých minutách, takže hodnota stará 15 minut a 30 sekund u něj ještě projde jako čerstvá, i když ji server za čerstvou nepovažuje.
- **Týká se:** Hlavně vlastní programy napojené přímo na rozhraní serveru GlucoBite. Aplikace v telefonu starou hodnotu obvykle zastaví sama; výjimkou je hodnota stará těsně přes 15 minut. Verze: APK 1.52.0+72, server 1.56.11.
- **Jak obejít:** Řiďte se plánem od lékaře. Když uvidíte hlášení o aktivní hypoglykémii, podívejte se, kdy byla glykémie naměřená. Není-li čerstvá, změřte se glukometrem a postupujte podle aktuální hodnoty a svého plánu pro hypoglykémii.
- **Stav:** Otevřené (V9).

### Se dvěma senzory a zvoleným hlavním senzorem nemusí přijít upozornění z druhého

- **Co se může stát:** Když je nastavený hlavní senzor a oba senzory posílají čerstvé hodnoty, upozornění GlucoBite na nízkou nebo vysokou glykémii se řídí hlavním senzorem. Je-li pod prahem jen druhý senzor, upozornění GlucoBite přijít nemusí. Bez zvoleného hlavního senzoru aplikace hlídá oba.
- **Týká se:** Kdo má připojené dva senzory (například Dexcom a Libre) a v aplikaci zvolil, který z nich je hlavní. Verze: APK 1.52.0+72.
- **Jak obejít:** Řiďte se plánem od lékaře. Při dvou senzorech hlídejte oba: nechte zapnuté alarmy v aplikacích obou výrobců a při rozdílných hodnotách se změřte glukometrem.
- **Stav:** Otevřené (V10).

### Upozornění na ztrátu signálu hlídá až po prvním měření

- **Co se může stát:** Upozornění na ztrátu signálu (ze senzoru nepřijde nová hodnota déle než nastavenou dobu) porovnává čas posledního měření. Dokud telefon nedostal ani jedno měření, nemá s čím porovnávat a upozornění nevznikne, ani když čekáte dlouho.
- **Týká se:** Nová instalace aplikace (i přeinstalace), dokud ze senzoru nepřišla první hodnota. Verze: APK 1.52.0+72.
- **Jak obejít:** Řiďte se plánem od lékaře. Po instalaci ověřte, že na Přehledu je čerstvá hodnota ze senzoru; teprve potom upozornění na ztrátu signálu hlídá. Dokud hodnota nepřišla, spoléhejte na aplikaci svého senzoru.
- **Stav:** Otevřené (V11).

### Večerní upozornění „Riziko noční hypo“ radí změnu léčby

- **Co se může stát:** Mezi 18. a 22. hodinou může přijít upozornění „Riziko noční hypo“ s větou „Zvažte nižší dávku nebo svačinu před spaním.“ Vychází jen z toho, co se stalo v minulých nocích. Aplikace neověřuje dnešní jídlo, pohyb ani příčinu dřívějších hypoglykémií.
- **Týká se:** Kdo za posledních 14 dní měl aspoň dvakrát hypoglykémii po večerním bolusu v podobnou dobu. Upozornění je zapnuté už ve výchozím nastavení. Verze: APK 1.52.0+72.
- **Jak obejít:** Řiďte se plánem od lékaře. Upozornění berte jako informaci o minulých nocích. Změnu večerní dávky nebo svačiny proberte s lékařem; samotné upozornění není důvod ji měnit.
- **Stav:** Otevřené (V12).

### Upozornění po jídle může vycházet ze starého měření nebo z jiného senzoru

- **Co se může stát:** Několik hodin po jídle může přijít upozornění „CGM stále nad 10. Zvažte korekci.“ Měření, ze kterého vzniklo, nemusí být aktuální: když se telefon delší dobu nepřipojil, může se upozornění zobrazit podle měření starého desítky minut až přibližně 2 hodiny. Server navíc může pro toto upozornění vybrat hodnotu z jiného než hlavního (prioritního) senzoru. Výběr měření nepoužívá příznak kvality, takže se upozornění může opřít i o měření, které aplikace označila za podezřelé nebo nespolehlivé. Když měření chybí, text upozornění ukáže „CGM 0,0“; nula tu znamená chybějící měření, ne naměřenou hodnotu.
- **Týká se:** Kdo má zapnutou kontrolu glykémie po jídle. Verze: APK 1.52.0+72, server 1.56.11.
- **Jak obejít:** Řiďte se plánem od lékaře. Než se podle výzvy zařídíte, ověřte aktuální hodnotu přímo na senzoru nebo v aplikaci senzoru. O korekci rozhodujte podle plánu od lékaře, ne podle tohoto upozornění.
- **Stav:** Otevřené (V13).

### Odhad GMI se může ukázat i bez dostatku měření

- **Co se může stát:** V náhledu exportu a reportu se u prázdného nebo příliš krátkého období může zobrazit GMI „0,0 %“, nebo číslo spočítané z příliš malého počtu měření, i když odhad nemá dost dat.
- **Týká se:** Kdo si v aplikaci otevře náhled exportu nebo reportu za období s chybějícími nebo jen několika měřeními. Verze: APK 1.52.0+72, server 1.56.11.
- **Jak obejít:** GMI berte jen u období s dostatkem měření (podmínky popisuje [karta statistik](docs/medicina/statistiky.md#gmi-a-jeho-dostupnost)). Hodnota „0,0 %“ znamená, že chybějí data, ne výsledek. O léčbě rozhoduje lékař podle laboratorního HbA1c.
- **Stav:** Otevřené (V14).

### Zásady serveru mohou ukázat správce darovaných dat místo provozovatele serveru

- **Co se může stát:** Zásady ochrany údajů vašeho serveru i souhlas s darováním dat berou jméno a e-mail ze stejného nastavení (`DONATION_CONTROLLER_NAME` a `DONATION_CONTROLLER_EMAIL` v `.env`). Když výzkum spravuje jiná osoba než ten, kdo server provozuje, jedno z poučení ukáže nesprávnou osobu.
- **Týká se:** Kdo provozuje vlastní server a má tato dvě pole vyplněná; vzor `.env.example` je má vyplněná údaji správce darovaných dat projektu GlucoBite. Verze: server 1.56.11.
- **Jak obejít:** Když darování nepoužíváte, nechte obě pole prázdná. Když ho zapnete pro jiného správce výzkumu, řekněte lidem na svém serveru, že kontakt v zásadách patří správci výzkumu a že za server odpovídáte vy.
- **Stav:** Otevřené (V15).

### Poučení o asistentovi AI nezmiňuje odesílání předchozího rozhovoru

- **Co se může stát:** V nastavení a v uvítání asistenta stojí, že se do ChatGPT posílá jen text, který napíšete, a fotka, kterou přiložíte. V pokračujícím rozhovoru se ale k dalšímu dotazu přidá i několik předchozích zpráv včetně odpovědí asistenta, nejvýš šest.
- **Týká se:** Kdo používá asistenta AI s připojeným účtem ChatGPT. Verze: APK 1.52.0+72.
- **Jak obejít:** Do asistenta nepište zdravotní údaje ani jména. Pro nové téma začněte nový rozhovor.
- **Stav:** Otevřené (V16).

### Poučení o hlášení chyb přeceňuje odstranění zdravotních údajů

- **Co se může stát:** Zásady u automatického hlášení chyb uvádějí, že se zdravotní hodnoty z hlášení odstraňují. Filtr ale odstraňuje jen známé vzory; zdravotní údaj v libovolném volném textu (popis chyby, výpis chyby) odstranit nemusí.
- **Týká se:** Kdo má zapnuté automatické hlášení chyb nebo posílá hlášení ručně. Verze: APK 1.52.0+72, server 1.56.11.
- **Jak obejít:** Do popisu chyby nepište zdravotní údaje. Ruční hlášení (Nastavení → Podpora → Nahlásit problém) si před odesláním celé prohlédněte. Automatické hlášení chyb můžete vypnout v Souhlasech.
- **Stav:** Otevřené (V17).

### Alarm přes server může v jednom kole vynechat nízkou hodnotu

- **Co se může stát:** Když senzor není přihlášený přímo v telefonu a hodnoty chodí jen přes váš server, telefon v každém kole posoudí jen nejnovější měření. Má-li to měření čas o chvilku v budoucnosti (hodiny zdroje, serveru a telefonu se mírně rozcházejí), telefon ho odmítne a starší platnou nízkou hodnotu v tom kole nevyhodnotí. Obvykle ji zachytí další kolo, zhruba za 5 minut; upozornění se tak může zpozdit.
- **Týká se:** Kdo nemá senzor přihlášený přímo v telefonu a dostává hodnoty jen přes server. Verze: APK 1.52.0+72.
- **Jak obejít:** Přihlaste senzor přímo v telefonu (Menu → Senzor). Mějte v telefonu zapnutý automatický čas. Hlavní alarmy nechte zapnuté v oficiální aplikaci senzoru.
- **Stav:** Otevřené (V18).

### Spárované hodinky zůstanou připojené i po změně hesla

- **Co se může stát:** Změna i obnova hesla odhlásí aplikaci, ale přístup spárovaných hodinek Garmin (platí až 365 dní) zruší jen ruční odpojení. Kdo by znal vaše heslo a spároval si „hodinky“, mohl by přes ně dál číst aktuální glykémii, aktivní inzulin a statistiky.
- **Týká se:** Kdo používá hodinky Garmin nebo měnil heslo kvůli podezření, že ho zná někdo další. Verze: server 1.56.11.
- **Jak obejít:** Po změně hesla kvůli podezření na únik otevřete v aplikaci stránku **Připojit hodinky**, část **Spárovaná zařízení**, a odpojte všechna zařízení, která nepoznáváte. Případně odpojte všechna a hodinky spárujte znovu.
- **Stav:** Otevřené (V19).

### Průvodce slibuje, že vás noční alarm vzbudí

- **Co se může stát:** V průvodci a v jeho souhrnu stojí „Povoleno — nízká glykémie vás vzbudí i při zapnutém Nerušit“ a „noční alarm na nízkou glykémii vás probudí“. Zelená kontrolka ale ověřuje jen nastavení přístupu k režimu Nerušit a kanál upozornění, ne že alarm v noci opravdu zazní. To závisí i na běhu aplikace, dostupnosti měření a stavu telefonu.
- **Týká se:** Kdo prošel průvodcem prvního spuštění na Androidu. Verze: APK 1.52.0+72.
- **Jak obejít:** Po dokončení průvodce vyzkoušejte zvuk tlačítkem **Vyzkoušet alarm nízké glykémie**. Nechte aplikaci běžet na pozadí bez omezení baterie. Hlavní alarmy mějte zapnuté v oficiální aplikaci senzoru.
- **Stav:** Otevřené (V20).

## Upozornění a připomínky

### Upozornění po jídle je jen česky a chybějící hodnotu ukáže jako 0,0

- **Co se může stát:** Text upozornění po jídle je vždy česky, i když máte aplikaci v angličtině nebo slovenštině. Pokud v okamžiku kontroly chybí hodnota ze senzoru, text ukáže „CGM 0,0“ místo informace, že hodnota chybí. Podmínky a odeslání upozornění se tím nemění.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** „CGM 0,0“ v tomto upozornění čtěte jako „hodnota chyběla“. Viz [Upozornění](docs/uzivatel/upozorneni.md).
- **Stav:** Prověřujeme.

### Připomínka měření tlaku má část textů bez diakritiky

- **Co se může stát:** V nastavení připomínky tlaku jsou popisky „Interval:“, „7 dni“ a „Cas pripominky:“ bez diakritiky a nepřeložené. Po aktualizaci může jedno doručení ještě přijít se starým textem.
- **Týká se:** APK 1.46.2+62 a 1.47.0+63.
- **Jak obejít:** Nainstalujte APK 1.48.0+64 nebo novější; popisky jsou tam přeložené a s diakritikou. Po aktualizaci nic dalšího není potřeba, další připomínka už přijde s novým textem.
- **Stav:** Opraveno ve vydaném APK 1.48.0+64.

### „Vyzkoušet upozornění“ neověřuje alarm nízké glykémie

- **Co se může stát:** Tlačítko **Vyzkoušet upozornění** posílá zprávu jiným kanálem než alarm nízké glykémie. Jeho výsledek proto o doručení tohoto alarmu nic spolehlivě neříká, i když podtitulek tlačítka spojuje obojí.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Alarm nízké glykémie vyzkoušejte samostatnou položkou **Vyzkoušet alarm nízké glykémie** hned pod ní v Nastavení. Viz [Upozornění](docs/uzivatel/upozorneni.md) a [Nastavení oznámení](docs/uzivatel/nastaveni-oznameni.md).
- **Stav:** Prověřujeme.

### Alarm „hraje dokola“ může ztichnout dřív

- **Co se může stát:** Se zapnutým přepínačem **Alarm nízké glykémie hraje dokola** opakuje zvuk alarmu Android jako zvuk upozornění, a ten hraje v jednu chvíli jen jeden. Když během alarmu přijde jiné upozornění se zvukem, i z jiné aplikace, opakování skončí dřív než po 5 minutách. Upozornění alarmu zůstane v liště.
- **Týká se:** APK 1.49.0+68 a 1.49.1+69 (přepínač je ve výchozím stavu vypnutý).
- **Jak obejít:** Dokud je glykémie nízko, alarm se ozve znovu nejdříve zhruba po 15 minutách při dalším platném nízkém měření; když měření chybí nebo je staré, opakování se může zpozdit. Platí to stejně jako bez přepínače. Viz [Upozornění](docs/uzivatel/upozorneni.md#přepínač-nerušit-a-varování-o-kanálu).
- **Stav:** Opraveno ve vydaném APK 1.50.0+70 (u majitele od 1. 12. 2026). To hraje opakovaný zvuk samo jako budík a jiné upozornění ho nepřeruší, ve zkoušce ve Zkušebně ho jen asi na 2,4 sekundy ztlumilo. Na skutečném telefonu se nové chování zatím nezkoušelo. V režimu Nerušit ale dál hraje přes systém a jiné upozornění ho přerušit může. Ve vydaném APK 1.51.0+71 (u majitele 3.–7. 12. 2026) i v nainstalovaném 1.52.0+72 přicházejí doprovodná upozornění GlucoBite, například upozornění na klesající glykémii, během alarmu hrajícího dokola potichu a zůstávají v liště, takže alarm neztlumí; ve Zkušebně se to potvrdilo.

### Alarm nízké glykémie bez přepínače „hraje dokola“ mohl hrát déle než 5 minut

- **Co se může stát:** Se zapnutým **Hypo alarm přebije režim Nerušit** hraje alarm nízké glykémie zvukem budíku. Výchozí zvuk budíku se v telefonu může sám opakovat. Alarm proto mohl hrát déle než 5 minut i s vypnutým přepínačem **Alarm nízké glykémie hraje dokola**, dokud jste upozornění neotevřeli, neodsunuli nebo nestáhli lištu.
- **Týká se:** APK 1.50.0+70 a starší.
- **Jak obejít:** Upozornění otevřete nebo odsuňte, zvuk tím utichne. Viz [Upozornění](docs/uzivatel/upozorneni.md).
- **Stav:** Opraveno ve vydaném APK 1.51.0+71 (u majitele 3.–7. 12. 2026, oprava je i v nainstalovaném 1.52.0+72). Po 5 minutách aplikace upozornění zruší a hned ho ukáže znovu potichu; upozornění zůstane v liště s časem prvního zobrazení. Dokud je glykémie pod prahem, alarm se ozve znovu jako dřív. Ve Zkušebně alarm ztichl po 5 minutách s přepínačem přes Nerušit i bez něj.

### Alarm nízké glykémie se opakoval až asi po 20 minutách

- **Co se může stát:** Dokud je glykémie pod prahem, alarm nízké glykémie se má při dalším platném nízkém měření ozvat znovu nejdříve zhruba po 15 minutách od posledního. Aplikace glykémii kontroluje zhruba každých 5 minut. Když kontrola přišla o zlomek sekundy dřív než přesně za 15 minut, opakování se odložilo až na další kontrolu, tedy asi na 20 minut. Například po alarmu ve 22:00 přišlo opakování až ve 22:20.
- **Týká se:** APK 1.51.0+71 a starší.
- **Jak obejít:** Počítejte s tím, že opakování může přijít až asi po 20 minutách. GlucoBite nenahrazuje hlavní alarmy aplikace vašeho senzoru. Viz [Upozornění](docs/uzivatel/upozorneni.md).
- **Stav:** Opraveno v Sestavě 1.0.0 (APK 1.52.0+72, u majitele od 7. 12. 2026). Aplikace teď počítá s odchylkou 30 sekund, takže po alarmu ve 22:00 může opakování přijít ve 22:15, pokud v tu chvíli přijde platné nízké měření; když měření chybí nebo je staré, opakování se může zpozdit. Interval 15 minut, práh ani stáří měření se nemění. Ve Zkušebně přišlo opakování za 15 minut.

## Senzory, Health Connect a synchronizace

### Sledování glykémie na pozadí se po násilném ukončení nemusí samo obnovit

- **Co se může stát:** Když systém Android sledování glykémie na pozadí násilně ukončí, služba se sama znovu spustit nemusí. Na zastavený sběr dat upozorní upozornění **⚠️ Sledování glykémie na pozadí neběží**.
- **Týká se:** APK 1.52.0+72 a starší.
- **Jak obejít:** Postupujte podle upozornění: otevřete aplikaci, a pokud se to opakuje, zkontrolujte **Nastavení → Monitoring na pozadí** a vypnutí optimalizace baterie. Viz [Upozornění](docs/uzivatel/upozorneni.md).
- **Stav:** Prověřujeme.

### Syai přes Health Connect: čtení se může zastavit nebo číst příliš často

- **Co se může stát:** Čtení hodnot Syai z Health Connect nemá v této verzi časový limit. Kdyby Health Connect neodpověděl, čtení se zastaví až do restartu aplikace a karta Syai chybu neukáže. Aplikace navíc čte i v době, kdy Syai nové hodnoty nemá (například v noci každou minutu), a mohla by narazit na limit počtu čtení Health Connect.
- **Týká se:** APK 1.46.0+60.
- **Jak obejít:** Sledujte stáří poslední hodnoty na Přehledu. Když hodnoty Syai přestanou přicházet, aplikaci ukončete a spusťte znovu. Viz [Syai](docs/uzivatel/syai.md).
- **Stav:** Časový limit a méně časté čtení jsou od vydaného APK 1.46.1+61. Jestli méně časté čtení stačí, prověřujeme.

### Karta Syai: „Poslední čtení“ a „Chybí oprávnění“

- **Co se může stát:** „Poslední čtení z Health Connect“ ukazuje čas posledního **pokusu**, i neúspěšného. Hláška „Chybí oprávnění ke čtení glukózy“ se ukáže i tehdy, když aplikace stav oprávnění nedokázala zjistit. Když se nepodaří zapsat přečtené hodnoty, karta to nijak neukáže; hodnoty se pošlou znovu při dalším čtení.
- **Týká se:** APK 1.46.0+60 až 1.48.1+65. Pozdější úprava čtení z Health Connect (13. 11. 2026: jak často aplikace čte, časový limit čtení a věta karty, když Health Connect v telefonu čtení na pozadí neumí) tři popsané věci nezměnila.
- **Jak obejít:** Oprávnění zkontrolujte přímo v aplikaci Health Connect. Viz [Health Connect](docs/uzivatel/health-connect.md).
- **Stav:** Prověřujeme.

### Health Connect: starší dny se doplní až po prvním dnešním údaji

- **Co se může stát:** Dokud pro dnešek není v Health Connect žádný údaj, aplikace nedoplňuje starší dny (například pozdě zapsaný spánek ze včerejška) a dnešek čte znovu při každém otevření aplikace a zhruba každých 10 minut. Týká se to hlavně telefonů, kde má aplikace povolené jen některé údaje (například jen spánek).
- **Týká se:** APK 1.46.2+62 až 1.48.1+65; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Počkejte, až se objeví první dnešní údaj; starší dny se pak doplní. Viz [Health Connect](docs/uzivatel/health-connect.md).
- **Stav:** Prověřujeme.

### Přehled náramků může ukázat „Zatím žádná data“

- **Co se může stát:** Když je poslední den bez dat, sekce náramků může ukázat „Zatím žádná data z náramků“, i když starší dny data mají.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Starší data najdete v reportu a ve statistikách. Viz [Přehled zdraví](docs/uzivatel/prehled-zdravi.md).
- **Stav:** Prověřujeme.

### Poslední známá hodnota může ukázat jiný zdroj

- **Co se může stát:** Když po synchronizaci není v grafu žádné čerstvé měření, Přehled doplní poslední známou hodnotu bez ohledu na pořadí senzorů, které jste nastavili. Panel stáří tak může uvést například ruční zápis nebo jiný senzor.
- **Týká se:** APK 1.46.2+62 až 1.48.1+65; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Zdroj je u hodnoty uvedený; pořadí senzorů viz [Senzory](docs/uzivatel/senzory.md).
- **Stav:** Prověřujeme.

### Dexcom: hláška „žádná měření za poslední hodinu“

- **Co se může stát:** Hláška se ukáže i tehdy, když Dexcom data poslal, ale aplikace žádné z nich nemohla použít.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Zkontrolujte hodnoty v aplikaci Dexcom. Viz [Dexcom](docs/uzivatel/dexcom.md).
- **Stav:** Prověřujeme.

### Dexcom: bez internetu radil dialog změnit přihlašovací údaje

- **Co se může stát:** Když jste Dexcom připojovali v dialogu **Připojit Dexcom** bez internetu nebo server Dexcomu neodpověděl včas, dialog napsal „Přihlášení neprošlo.“ a radil zkontrolovat přihlašovací údaje, například přihlásit se pomocí Account ID. Jméno a heslo přitom mohly být správné.
- **Týká se:** APK 1.51.0+71 a starší.
- **Jak obejít:** Než začnete měnit jméno nebo heslo, zkontrolujte připojení k internetu a připojení zkuste znovu. Viz [Dexcom](docs/uzivatel/dexcom.md).
- **Stav:** Opraveno v Sestavě 1.0.0 (APK 1.52.0+72, u majitele od 7. 12. 2026). Bez internetu dialog napíše „Nepodařilo se spojit se serverem Dexcomu (zkontrolujte internet). Aplikace to za chvíli zkusí znovu.“ Když server Dexcomu neodpoví včas, napíše „Server Dexcomu neodpověděl včas. Aplikace to za chvíli zkusí znovu.“ Když server Dexcomu vrátí chybu, dialog dál radí zkontrolovat přihlašovací údaje.

### Dexcom: dialog doporučuje aspoň jednoho sledujícího

- **Co se může stát:** Dialog **Připojit Dexcom** píše „V Dexcom aplikaci musíte mít zapnuté sdílení (Share) a aspoň jednoho sledujícího — jinak se sdílení nespustí a není se kam připojit.“ Pro GlucoBite stačí zapnuté sdílení (Share); nikoho zvát nemusíte.
- **Týká se:** APK 1.52.0+72 a starší.
- **Jak obejít:** Zapněte v aplikaci Dexcom sdílení. Viz [Dexcom](docs/uzivatel/dexcom.md).
- **Stav:** Prověřujeme. Text zatím necháváme beze změny.

### Dexcom: rada k přihlášení je jen česky

- **Co se může stát:** Rada v dialogu **Připojit Dexcom** po neúspěšném přihlášení (například „Máte účet založený e-mailem nebo telefonem (běžné u G7)? …“ s postupem přes Account ID) je česky i v anglické a slovenské verzi aplikace.
- **Týká se:** APK 1.52.0+72 a starší.
- **Jak obejít:** Postup je stejný ve všech jazycích; viz [Dexcom](docs/uzivatel/dexcom.md).
- **Stav:** Prověřujeme.

### Libre: po novém připojení zůstanou údaje předchozího senzoru

- **Co se může stát:** Když Libre připojíte znovu nebo k jiné osobě, údaje o předchozím senzoru a poslední synchronizaci zůstanou zobrazené, dokud nepřijde nová synchronizace.
- **Týká se:** server 1.56.4 a starší.
- **Jak obejít:** Počkejte na první synchronizaci po připojení. Viz [Připojení Libre](docs/uzivatel/libre-pripojeni.md).
- **Stav:** Prověřujeme.

## Hodinky Garmin

### Diagnostika „Nic se neztratilo“

- **Co se může stát:** Stránka ztrát v diagnostice widgetu ukáže „Nic se neztratilo.“, když nemá záznam o žádné ztrátě. Některé chyby se ale nezapočítávají a některá počítadla se při zrušení párování mažou, takže hláška není úplný důkaz.
- **Týká se:** widget 1.31.0 a starší.
- **Jak obejít:** Při potížích porovnejte data v aplikaci. Viz [Diagnostika hodinek](docs/uzivatel/garmin-diagnostika.md).
- **Stav:** Prověřujeme.

### Starší obrazovka nastavení Garmin v aplikaci

- **Co se může stát:** Starší obrazovka pro nastavení Garmin v mobilní aplikaci a její oznámení obsahují pokyny k dřívějšímu způsobu propojení (úprava souboru widgetu), které pro současný widget neplatí.
- **Týká se:** APK 1.46.2+62 až 1.48.1+65; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Postupujte podle [Párování Garmin](docs/uzivatel/garmin-parovani.md).
- **Stav:** Prověřujeme.

## AI asistent, fotografie a potraviny

### Fotografie pro asistenta mohou obsahovat polohu

- **Co se může stát:** Fotografie, kterou pošlete AI asistentovi, se neodesílá očištěná o metadata. Pokud fotoaparát ukládá polohu, může snímek obsahovat GPS souřadnice a údaje o fotoaparátu.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Vypněte ve fotoaparátu ukládání polohy, nebo pošlete snímek obrazovky. Viz [Fotografie](docs/uzivatel/fotografie.md).
- **Stav:** Prověřujeme.

### Po změně účtu ChatGPT zůstane předchozí konverzace

- **Co se může stát:** Když se v otevřeném asistentovi přihlásíte k jinému účtu ChatGPT, předchozí konverzace zůstane a její obsah se může odeslat s dalším dotazem.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Před změnou účtu asistenta zavřete a otevřete znovu. Viz [Připojení ChatGPT](docs/uzivatel/pripojeni-chatgpt.md).
- **Stav:** Prověřujeme.

### Skener: 12místné kódy UPC

- **Co se může stát:** Od přechodu na nový skener (APK 1.42 a novější) se 12místné kódy UPC (hlavně americké výrobky) čtou jako 13místné s úvodní nulou. Výrobek uložený dřív se proto nemusí najít, nebo se najde jiný záznam. Kódy EAN se nemění.
- **Týká se:** APK 1.46.2+62 až 1.48.1+65; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Když výrobek nenajdete, vyhledejte ho podle názvu a sacharidy zkontrolujte podle obalu. Viz [Skenování potravin](docs/uzivatel/skenovani-potravin.md).
- **Stav:** Prověřujeme.

### Nápověda hledání zmiňuje jen Open Food Facts

- **Co se může stát:** Úvodní nápověda hledání potravin říká, že hodnoty pocházejí z obalu (Open Food Facts). Výsledky ale obsahují i jiné zdroje, například průměrné hodnoty z databáze BLS.
- **Týká se:** APK 1.48.1+65 a starší; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Zdroj je uvedený u potraviny. Viz [Hledání potravin](docs/uzivatel/hledani-potravin.md).
- **Stav:** Prověřujeme.

## Export, report a smazání účtu

### Export CSV a tabulkové programy

- **Co se může stát:** Export jídel do CSV zapisuje volný text (název jídla, poznámku) tak, jak je. Pokud text začíná znakem „=“, „+“, „-“ nebo „@“, tabulkový program ho může při otevření vyhodnotit jako vzorec.
- **Týká se:** server 1.56.4 a starší.
- **Jak obejít:** CSV otevírejte jako text, nebo při importu nastavte sloupce jako text. Viz [Účet a data](docs/uzivatel/ucet-a-data.md).
- **Stav:** Prověřujeme.

### Export dat může skončit „Export hotový“ bez některých příloh

- **Co se může stát:** Když se některou přílohu nepodaří přidat, export přesto doběhne s hláškou „Export hotový“. Informace o chybějících přílohách je jen v souboru manifestu uvnitř exportu.
- **Týká se:** APK 1.46.2+62 až 1.48.1+65, server 1.56.4; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Po exportu otevřete manifest a podívejte se, zda jsou všechny přílohy úplné.
- **Stav:** Prověřujeme.

### Hlášky po smazání účtu

- **Co se může stát:** Po smazání účtu aplikace hlásí smazání všech dat, ale nerozlišuje, že úklid souborů (příloh a darovacích souborů) na serveru může ještě probíhat. Při neznámé chybě může naopak napsat, že účet zůstal beze změny, i když to nemusí být jisté.
- **Týká se:** APK 1.46.2+62 až 1.48.1+65, server 1.56.4; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Když si nejste jistí výsledkem, zkuste se přihlásit nebo se obraťte na správce svého serveru (u serveru projektu na lukas@glucobite.app). Viz [Smazání účtu a darování](docs/uzivatel/smazani-uctu-a-darovani.md).
- **Stav:** Prověřujeme.

### Ověřovací e-mail: „poslali jsme“ znamená naplánováno

- **Co se může stát:** Hláška o odeslání ověřovacího e-mailu znamená, že server odeslání naplánoval, ne že e-mail dorazil. Hláška „neodešel“ zase může přijít i tehdy, když server požadavek přijal. Opakovaná žádost může poslat další e-mail.
- **Týká se:** APK 1.46.2+62 až 1.48.1+65, server 1.56.4; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** Počkejte několik minut a podívejte se i do nevyžádané pošty, než požádáte znovu. Viz [Registrace a heslo](docs/uzivatel/registrace-a-heslo.md).
- **Stav:** Prověřujeme.

### Report na telefonu je v úvodu širší než obrazovka

- **Co se může stát:** Sedm úvodních karet reportu se na úzkém telefonu nevejde; část je vpravo mimo obrazovku. Data se neztrácejí.
- **Týká se:** server 1.56.4 až 1.56.11.
- **Jak obejít:** Posuňte obsah zprávy do strany, otočte telefon nebo report otevřete na počítači. Viz [Report a sdílení](docs/uzivatel/report-a-sdileni.md).
- **Stav:** Prověřujeme. Se serverem 1.56.8 a novějším má stránka šířku displeje a do strany se posouvá jen obsah zprávy, takže tlačítko **Tisknout / Uložit PDF** zůstává na obrazovce; úvodní karty se do šířky telefonu dál nevejdou.

### PDF reportu z telefonu bylo bez grafů

- **Co se může stát:** Když jste report otevřeli v prohlížeči Chrome v telefonu s Androidem a uložili ho tlačítkem **Tisknout / Uložit PDF** jako PDF, byla v PDF místo grafů prázdná místa. Tlačítko navíc mohlo být vpravo mimo obrazovku a tisk lékařského souhrnu po sobě uklízel dřív, než tisk skončil.
- **Týká se:** server 1.56.7 a starší.
- **Jak obejít:** Se starším serverem uložte PDF z počítače. Po uložení vždy zkontrolujte, že PDF obsahuje grafy. Viz [Report a sdílení](docs/uzivatel/report-a-sdileni.md).
- **Stav:** Opraveno ve verzi nasazené se serverem 1.56.8 (2. 12. 2026). Na telefonu majitele s tímto serverem má PDF grafy i lékařský souhrn a tlačítko je vidět bez oddalování.

### PDF reportu z telefonu: užší graf AGP a rada „Ctrl+P“

- **Co se může stát:** V PDF uloženém z telefonu je graf AGP jen asi přes polovinu šířky stránky, ostatní grafy jsou širší. Na stránkách PDF mohou zůstat velká prázdná místa, když graf začíná až na další stránce. Pruh s platností odkazu v reportu radí i na telefonu „Pro trvalé uložení: Ctrl+P → Uložit jako PDF“, i když telefon klávesovou zkratku Ctrl+P nemá.
- **Týká se:** server 1.56.8 a 1.56.9 (užší graf AGP); radu „Ctrl+P“ a prázdná místa ukazují i starší servery.
- **Jak obejít:** Na telefonu použijte tlačítko **Tisknout / Uložit PDF** nebo tisk z menu prohlížeče. Když potřebujete graf AGP větší, uložte PDF z počítače.
- **Stav:** Opraveno v Sestavě 1.0.0 (server 1.56.10, nasazený 7. 12. 2026, a se stejným reportem server 1.56.11, nasazený 8. 12. 2026). Pruh s platností odkazu radí „Pro trvalé uložení: tlačítko Tisknout / Uložit PDF vpravo dole“. Dlouhé části reportu se při tisku mohou rozdělit mezi stránky a nadpis části přitom zůstane u svého obsahu. Graf AGP a další grafy přes celou šířku zprávy se v PDF z telefonu vytisknou přes celou šířku stránky; menší grafy v polovičním sloupci zůstávají jako dřív. Na telefonu majitele se 7. 12. 2026 s nasazeným serverem 1.56.10 grafy vytiskly přes šířku stránky.

### Lékařský souhrn radí „Ctrl+P“ a slibuje 2 strany A4

- **Co se může stát:** Hlavička lékařského souhrnu v reportu píše „Lékařský souhrn — 2 strany A4 | Pro tisk: Ctrl+P“, i když telefon klávesovou zkratku Ctrl+P nemá. Tlačítko **Zobrazit lékařský souhrn (2 strany A4)** slibuje dvě strany, na telefonu majitele nabídl tisk tři.
- **Týká se:** server 1.56.11 a starší.
- **Jak obejít:** Na telefonu použijte tlačítko **Tisknout lékařský souhrn** nebo **Tisknout / Uložit PDF**. Viz [Report a sdílení](docs/uzivatel/report-a-sdileni.md).
- **Stav:** Prověřujeme. Jde jen o text; obsah souhrnu je stejný.

### PDF reportu: nadpis grafu může zůstat sám na konci strany

- **Co se může stát:** V dlouhém PDF reportu mohou nadpisy „GMI trend (odh. HbA1c)“ a „CV trend (variabilita)“ zůstat samy na konci strany a jejich grafy začnou až na další. PDF uložené z telefonu má kolem 2,6 MB.
- **Týká se:** server 1.56.10 a 1.56.11.
- **Jak obejít:** Nic dělat nemusíte, údaje v PDF jsou úplné.
- **Stav:** Prověřujeme.

## Darování dat

### Aplikace může nabídnout stažení už odeslaného balíčku

- **Co se může stát:** U balíčku, který už byl odeslán, aplikace stále nabízí sdílení a náhled. Server ho ale po odeslání už nevydá a místní soubory jsou uklizené.
- **Týká se:** APK 1.46.0+60 a starší.
- **Jak obejít:** Odeslaný balíček už není potřeba stahovat. Viz [Darování dat](docs/uzivatel/darovani-dat.md).
- **Stav:** Opraveno ve vydaném APK 1.46.1+61.

### Nabídka darování na Přehledu může přetéct kartu glykémie

- **Co se může stát:** Ve verzi 1.46.1+61 je nabídka „Chcete pomoci výzkumu diabetu?“ uvnitř karty glykémie, která má pevnou výšku. Když se nabídka ukáže, karta přeteče. Podle projektového záznamu z 16. 11. 2026 tak může být uříznutá část grafu i tlačítka nabídky.
- **Týká se:** APK 1.46.1+61, jen když se nabídka ukáže (váš server darování nabízí, darování nemáte a od prvního otevření Přehledu uplynulo aspoň 24 hodin).
- **Jak obejít:** Nainstalujte APK 1.46.2+62. Do té doby otevřete darování přes Menu → Darovat data pro výzkum. Viz [Darování dat](docs/uzivatel/darovani-dat.md).
- **Stav:** Opraveno ve vydaném APK 1.46.2+62.

### Pro provozovatele: odvolání bez platného klíče příjemce

- **Co se může stát:** Bez platného veřejného klíče příjemce se zastaví automatické odesílání čekajících balíčků, včetně čekajících odvolání. Ruční odvolání funguje dál.
- **Týká se:** server 1.55.1.
- **Jak obejít:** Udržujte platný klíč příjemce; čekající odvolání lze odeslat ručně. Viz [Darování dat – exporter](docs/provoz/darovani-dat-exporter.md).
- **Stav:** Prověřujeme.

## Server, dohled a instalace

### `install` s neplatným otiskem APK skončil jako úspěch

- **Co se může stát:** Pomocník `deploy/glucobite.py install` s neplatným `--otisk-apk` (nebo s existujícím jiným `assetlinks.json`) vypsal STOP, ale skončil návratovým kódem 0. Soubor `.env` byl zapsaný, `assetlinks.json` ne.
- **Týká se:** veřejné rozložení `deploy/` ve verzi nasazené se serverem 1.55.1 a starší.
- **Jak obejít:** Po `install` si přečtěte celý výpis. Při STOP spusťte `python3 deploy/glucobite.py assetlinks <otisk>` znovu se správným otiskem. Viz [deploy/glucobite.py](docs/reference/provoz/deploy-glucobite.md).
- **Stav:** Opraveno ve verzi nasazené se serverem 1.55.2 (16. 11. 2026).

### Potvrzenka zálohy neříká, že se smazaly staré zálohy

- **Co se může stát:** Denní záloha zapíše potvrzenku, i když se nepodaří smazat starší archivy. Na disku jich pak může přibývat.
- **Týká se:** server 1.56.4 až 1.56.11 (skript zálohy).
- **Jak obejít:** Občas zkontrolujte počet archivů a volné místo na disku. Viz [Zálohy](docs/provoz/zalohy.md).
- **Stav:** Prověřujeme.

### Dohled: text „ověřeno rozšifrováním“ u zálohy serveru

- **Co se může stát:** Karta čerstvé zálohy celého serveru píše, že archiv byl ověřen rozšifrováním a rozbalením, i když proběhla jen rychlá kontrola začátku archivu.
- **Týká se:** dohled 1.18.3 až 1.18.11.
- **Jak obejít:** Řiďte se údajem o skutečně provedeném ověření v detailu zálohy. Viz [Systém v dohledu](docs/dohled/system.md).
- **Stav:** Prověřujeme.

### Dohled se nenačte s blokovaným úložištěm prohlížeče

- **Co se může stát:** Když prohlížeč stránce dohledu zakáže místní úložiště (localStorage), část stránky se nenačte, například trendy a horní pruh. Nejde o poruchu serveru.
- **Týká se:** dohled 1.18.3 až 1.18.11.
- **Jak obejít:** Povolte pro adresu dohledu ukládání dat stránky.
- **Stav:** Prověřujeme.

### Obnova nahraných souborů: pořadí kroků v `restore.sh`

- **Co se může stát:** Pokyny skriptu obnovy chtějí zastavený backend a hned potom příkaz do běžícího kontejneru backendu. V tomto pořadí příkaz selže.
- **Týká se:** server 1.56.4 až 1.56.11 (skript obnovy).
- **Jak obejít:** Postupujte podle stránky [Obnova](docs/provoz/obnova.md).
- **Stav:** Prověřujeme.

### Proužek o nové verzi serveru se ukáže se zpožděním

- **Co se může stát:** Aplikace se na novou verzi serveru ptá jen krátce po spuštění. Server navíc první odpověď po svém startu ještě nezná, takže proužek se může ukázat až při některém dalším spuštění aplikace.
- **Týká se:** APK 1.46.2+62 až 1.48.1+65, server 1.56.4; bod platí i pro APK 1.48.2+67 až aktuální 1.52.0+72.
- **Jak obejít:** O aktualizaci serveru se rozhodujte podle [Aktualizace](docs/uzivatel/aktualizace.md), ne jen podle proužku.
- **Stav:** Prověřujeme.

### Po změně hesla databáze může server odpovídat chybou 502

- **Co se může stát:** Vlastní kopie `deploy/nginx.conf` podle staršího vzoru zjistí adresu backendu jen při startu nginx. Když se kontejnery databáze a backendu vytvoří znovu (například po změně hesla databáze nebo po výpadku databáze), nginx dál posílá požadavky na starou adresu. Aplikace i prohlížeč pak dostanou chybu 502, i když backend běží.
- **Týká se:** kopie `deploy/nginx.conf` vytvořené podle vzoru `deploy/nginx.example.conf` před 26. 11. 2026.
- **Jak obejít:** Spusťte `python3 deploy/glucobite.py doctor --oprav`. Po potvrzení `a` kopii opraví (se zálohou a kontrolou `nginx -t`) a restartuje nginx. Do té doby po každém `up -d` restartujte nginx příkazem `docker compose -f deploy/docker-compose.yml --env-file .env restart nginx`. Viz [Instalace](docs/instalace/README.md).
- **Stav:** Opraveno ve verzi nasazené se serverem 1.56.7 (2. 12. 2026; v repozitáři 26. 11. 2026): vzor zjišťuje adresu průběžně, `doctor` starou kopii hlásí a `update` po spuštění nového backendu nginx sám restartuje, dokud je kopie stará. Opravu ověřil 1. 12. 2026 zkušební virtuální stroj. Na serveru projektu se konfigurace nginx vyměnila po nasazení 1.56.7. `deploy/` není součástí obrazu backendu, vlastní server opravu dostane aktualizací repozitáře.

### Druhý `update` bez nové verze mohl přepsat obraz pro návrat

- **Co se může stát:** Když jste `python3 deploy/glucobite.py update` spustili podruhé a nic nového se nestáhlo, pomocník přepsal schovaný obraz `pred-aktualizaci` obrazem současné verze. Návrat podle vypsaného postupu by pak vrátil tutéž verzi, ne verzi před aktualizací.
- **Týká se:** pomocník `deploy/glucobite.py` v repozitáři před 26. 11. 2026.
- **Jak obejít:** Před dalším `update` si ověřte, na které verzi server běží (`git describe --tags --always`); verzi před minulou aktualizací ukáže `git reflog`. Viz [Zálohy](docs/provoz/zalohy.md).
- **Stav:** Opraveno ve verzi nasazené se serverem 1.56.7 (2. 12. 2026). Oprava platí u aktualizace, kterou už řídí nový pomocník; první aktualizaci na tuto verzi ještě řídí ten starý.

### Dohled ukazuje u APK 1.50.0+70 kompatibilitu „nevíme“

- **Co se může stát:** Na stránce Pacienti dohledu je u telefonu s APK 1.50.0+70 kompatibilita „nevíme“. Dohled 1.18.6 tuto verzi ve své matici známých verzí nemá. Údaj jen říká, že matice verzi nezná; nic dalšího z něj neplyne.
- **Týká se:** dohled 1.18.6 a starší, když telefon hlásí APK 1.50.0+70.
- **Jak obejít:** Hlášenou verzi telefonu čtěte přímo v jejím řádku. Viz [Verze, kompatibilita a potřeba aktualizace](docs/technika/dohled-verze.md).
- **Stav:** Opraveno ve verzi nasazené s dohledem 1.18.7 (2. 12. 2026): jeho matice APK 1.50.0 zná, stejně jako matice dohledu 1.18.8 a dohledu 1.18.9 (nasazen 3. 12. 2026), která zná i APK 1.51.0. APK 1.52.0 zná matice dohledu 1.18.10 (nasazen 7. 12. 2026) i nasazeného dohledu 1.18.11 ze Sestavy 1.0.0 (od 8. 12. 2026).

### `doctor` u zastaveného backendu radil zkusit to za minutu

- **Co se může stát:** Když je kontejner backendu zastavený, `python3 deploy/glucobite.py doctor` vypíše řádek `CHYBA` s radou kontejnery spustit. U kontroly spojení backendu s databází pod ním ale ještě radil `rozbiha se? za minutu znovu`, i když se backend nerozbíhá, ale stojí.
- **Týká se:** pomocník `deploy/glucobite.py` v repozitáři před 1. 12. 2026.
- **Jak obejít:** Řiďte se řádkem `CHYBA`: spusťte kontejnery příkazem `docker compose -f deploy/docker-compose.yml --env-file .env up -d` a pak znovu `python3 deploy/glucobite.py doctor`.
- **Stav:** Opraveno ve verzi nasazené se serverem 1.56.7 (2. 12. 2026): rada teď zní `nejdriv spust backend podle radku CHYBA vyse, pak znovu: python3 deploy/glucobite.py doctor`.

### Obnova hesla správcem a e-mailový odkaz

- **Co se může stát:** Když uživatel do 5 minut po vydání kódu správcem požádá o odkaz e-mailem, e-mail nepřijde, protože platí kód od správce. Nový kód od správce naopak zruší dřív poslaný e-mailový odkaz.
- **Týká se:** server 1.56.4 až 1.56.11.
- **Jak obejít:** Používejte jen jednu cestu obnovy. Viz [Obnova hesla správcem](docs/provoz/obnova-hesla-spravcem.md).
- **Stav:** Prověřujeme (možná jde o záměr).

### Vlastní sestavení APK bez `GB_APPLICATION_ID`

- **Co se může stát:** Když stavíte APK sami s prázdným `GB_APPLICATION_ID` a změníte podpisový klíč, kontrola to nepozná. Android pak novou aplikaci nainstaluje vedle staré a obě mohou běžet současně.
- **Týká se:** vlastní sestavení APK 1.48.1+65 a starších (`mobile/build-apk.ps1`).
- **Jak obejít:** Používejte stále stejný podpisový klíč. Po instalaci zkontrolujte, že v telefonu není GlucoBite dvakrát, a starou aplikaci odinstalujte. Viz [Instalace na Android](docs/instalace/android.md).
- **Stav:** Prověřujeme.

### `sestav-apk.ps1`: hláška a cesta s diakritikou

- **Co se může stát:** Při neúspěšném sestavení skript odkazuje na oddíl „Časté chyby“, který se v návodu jmenuje „Pasti“. Při uživatelském profilu s diakritikou nebo mezerou skript kontroluje jen umístění PUB_CACHE; když je Android SDK v profilu, sestavení spadne až na konci.
- **Týká se:** `scripts/sestav-apk.ps1` v repozitáři (stav k 17. 11. 2026).
- **Jak obejít:** Android SDK i PUB_CACHE dejte do cesty bez diakritiky a mezer, jak říká návod sestavení APK.
- **Stav:** Prověřujeme.

### Android od roku 2027: instalace aplikací mimo obchod

- **Co se může stát:** Android může od roku 2027 kvůli ověřování vývojářů omezit instalaci aplikací mimo obchod, tedy i vlastního sestavení APK.
- **Týká se:** instalace APK na telefony s Androidem.
- **Jak obejít:** Zatím nic; postup instalace je v [Instalaci na Android](docs/instalace/android.md).
- **Stav:** Prověřujeme. Cestu zvolíme podle toho, jak Android pravidla zavede.

## Web a fórum

Pro web ani fórum teď žádný známý problém nevedeme.

---

Našli jste něco, co tu chybí? Napište na lukas@glucobite.app.
