# Upozornění na změnu časového pásma

[Uživatelská příručka](README.md) · [Profil a měření](profil-a-mereni.md) · [Technický výklad](../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma) · [Reference](../reference/mobile/synchronizace-casoveho-pasma.md)

Když telefon přejde do jiného časového pásma, aplikace to oznámí dialogem **Změnilo se časové pásmo**. Dialog pouze informuje: řekne, odkud a kam se pásmo změnilo, o kolik hodin se posunul místní čas a že po přeletu nemusí sedět nastavené ICR, ISF ani další poměry. Aplikace sama žádný poměr ani nastavení dávky nemění; do profilu na serveru posílá jen název časového pásma.

**Platnost:** zdrojový popis vznikl pro run5: upozornění od revize `7542ac8a`, pásmo z Androidu a rada k restartu od `1d4fc0e2`, tiché převzetí pásma se stejným časem od `1e4d0536`. Historické APK 1.41.0+55 a backend 1.52.0 tuto funkci neobsahovaly. Run5 už má doložené nasazení backendu **1.53.0 dne 1. listopadu 2026 v 08:13** a majitelem hlášenou instalaci druhého APK **1.42.0+56 v 08:35**; dále backend **1.54.0** a APK **1.43.0+57**, hlášené jako instalované 4. listopadu v 07:16; potom backend **1.55.1** a APK **1.46.0+60**, obě z 12. listopadu 2026. Od 20. listopadu 2026 (20:54) je nasazen backend **1.56.4** (předtím od 19:48 téhož dne backend 1.56.3, od 19. listopadu 2026 backend 1.56.1 a od 18. listopadu 2026 backend 1.56.0) a v telefonu je APK **1.48.1+65** (nainstalováno 20. listopadu 2026 přes 1.48.0+64 se stejným kódem aplikace; 1.48.0+64 bylo nainstalováno 19. listopadu 2026 přes **1.47.0+63**, jehož instalace byla nahlášena téhož dne; předtím 1.46.2+62 od 17. listopadu 2026). [Přehled vydání](../zmeny/vydani.md#run5-nenasazeno) odděluje sestavení, nasazení a instalaci. Tato aktualizace platnosti neopakuje původní zdrojový přezkum ani nepředstavuje nový průchod dialogem na telefonu. Dialog se zobrazuje přihlášenému uživateli v hlavním rámci aplikace (spodní záložky). Přesné pásmo z Androidu a rada k restartu existují jen v sestavení pro Android.

## Kdy se upozornění objeví

Telefon si pamatuje pásmo, které naposledy potvrdil server. Upozornění vznikne, když se pásmo zjištěné v telefonu od tohoto potvrzeného pásma liší. Kontrola proběhne:

- při spuštění aplikace, jakmile je k dispozici přihlášení,
- při návratu aplikace do popředí, nejdříve pět minut po předchozí kontrole; pokud Android mezitím ohlásí jiné pásmo, pětiminutová brzda se přeskočí.

Upozornění se **neobjeví** při první synchronizaci nové instalace, při přechodu na letní nebo zimní čas (název pásma zůstává stejný), ani když jste stejnou změnu už potvrdili. Neobjeví se ani tehdy, když se změní jen název pásma a hodiny jdou pořád stejně, například `Europe/Bratislava` místo `Europe/Prague` nebo cesta z Prahy do Vídně. Aplikace to pozná tak, že porovná čas v obou pásmech teď, v polovině ledna a v polovině července. Vyjde-li pokaždé stejně, nové pásmo jen potichu pošle do profilu a případné starší čekající upozornění smaže. Výjimečně tak potichu projde i pásmo, které přechází na letní čas v jiný den; v těch několika dnech v roce se pak hodiny liší o hodinu. Čekající upozornění přežije zavření aplikace; zobrazí se po dalším otevření hlavního rámce. Najednou je otevřený nejvýš jeden dialog.

## Co dialog sděluje

| Řádek | Význam |
|---|---|
| Telefon je teď v časovém pásmu … (dřív …) | Nový a dosavadní název pásma ve tvaru IANA, například `America/New_York` a `Europe/Prague`. Názvy se nepřekládají na města. |
| Posun hodin: -6 h | Rozdíl místních hodin nového a dosavadního pásma v okamžiku zobrazení. Když posun nejde spočítat, řádek chybí. Pásma se stejným časem po celý rok se neohlásí vůbec. **0 h** se ukáže jen výjimečně: teď jdou hodiny v obou pásmech stejně, ale v jinou roční dobu ne (například Praha a Lagos v zimě; v létě má Praha o hodinu víc). |
| Aplikace od teď počítá den, noc a úseky dne … podle místního času | Den, noc a denní úseky (noc, ráno, odpoledne, večer) se určují podle pásma profilu. Server je začne používat až po převzetí nového pásma, viz [Když to nejde](#kdyz-to-nejde). |
| Po přeletu … ICR, ISF ani další poměry nemusí sedět … | Tučná věta: po cestě může tělo reagovat jinak. Úpravu musíte posoudit a případně provést sami, ideálně s lékařem. |
| Časy v aplikaci se novému pásmu přizpůsobí až po novém spuštění … | Jen v sestavení pro Android, když Android hlásí jiný posun, než jaký aplikace právě používá. Alarmy glykémie běží dál. |

Dialog má jediné tlačítko **Rozumím**. Volbu „nesouhlasím“ ani „připomenout později“ nenabízí.

## Postup

1. Po příletu otevřete aplikaci nebo se do ní vraťte. Dialog **Změnilo se časové pásmo** se objeví nad hlavní obrazovkou.
2. Zkontrolujte, zda nové pásmo odpovídá místu, kde jste. Sestavení bez hlášení pásma z Androidu (například iOS nebo starší revize) může u některých míst ukázat jiné město se stejným časem (například `America/Detroit` místo `America/New_York`); pro výpočty jde o stejné pásmo.
3. Je-li v dialogu věta o novém spuštění, aplikaci zavřete a znovu otevřete, aby se časy na obrazovkách srovnaly. Alarmy glykémie tím nevypínáte.
4. Klepněte na **Rozumím**. Dialog se zavře a stejná změna se už neukáže.
5. Podle své situace posuďte ICR a ISF. Aplikace je sama nemění; úpravu provedete v [profilu](profil-a-mereni.md), kde také najdete, jak se pole ukládají.

## Co se stane po volbě

| Akce | Výsledek |
|---|---|
| **Rozumím** | Upozornění se smaže a telefon si zapamatuje cílové pásmo jako potvrzené. Profil, poměry ani nastavení dávky se nemění. |
| Systémové **Zpět** nebo klepnutí mimo dialog | Nic se nepotvrdí. Dialog se nabídne znovu při dalším návratu do popředí nebo po novém spuštění. |
| Návrat do původního pásma dřív, než server změnu převzal | Čekající upozornění se smaže. Už otevřený dialog zůstane, dokud ho nezavřete. |
| Další cesta (například zpět domů) | Vznikne nové upozornění pro novou změnu, například s posunem **+6 h**. |

Potvrzení je jen místní záznam v telefonu. Neovlivňuje, zda a kdy server převezme nové pásmo; to se děje samostatně.

<a id="kdyz-to-nejde"></a>
## Když to nejde

| Co vidíte | Co zkontrolovat | Co udělat |
|---|---|---|
| Dialog se po přeletu neobjevil | Uplynulo od poslední kontroly pět minut? Jde o první spuštění nové instalace? Nepotvrdili jste stejné cílové pásmo už dříve? | Aplikaci přepněte do pozadí a po chvíli se vraťte, případně ji znovu spusťte. |
| Dialog se vrací při každém návratu | Zavřeli jste ho tlačítkem Zpět nebo klepnutím mimo? | Klepněte na **Rozumím**. |
| Časy na obrazovkách odpovídají starému pásmu | Je v dialogu věta o novém spuštění? | Aplikaci zavřete a znovu otevřete. |
| Jste offline, přihlášení vypršelo nebo server pásmo nepřevzal | Dialog se ukáže i tehdy, ale server dál počítá podle dosavadního pásma, dokud nové nepřevezme. | Připojte se, případně se znovu přihlaste; pásmo se odešle při dalším startu nebo dovoleném návratu do popředí. Dialog sám převzetí serverem nepotvrzuje. |
| Po přihlášení jiného účtu na stejném telefonu se ukáže upozornění | Upozornění a potvrzení nejsou vázané na účet. | Přečtěte, zda údaje odpovídají vaší situaci, a potvrďte. |
| Ukáže se změna s posunem 0 h | Hodiny jdou teď v obou pásmech stejně, ale v jinou roční dobu se rozejdou (například Praha a Lagos v zimě). Pásma se stejným časem po celý rok aplikace neohlašuje. | Potvrďte **Rozumím**. Teď se den, noc ani denní úseky neposunou; v jinou roční dobu se ale hodiny obou míst liší. |
| Změnil se jen název pásma a dialog nepřišel | V sestavení pro Android telefon hlásí přesný název pásma, takže se může objevit například `Europe/Bratislava` místo dříve uloženého `Europe/Prague` nebo `America/New_York` místo `America/Detroit`. Totéž platí pro cestu do země se stejným časem, například z Prahy do Vídně. | Nic dělat nemusíte. Hodiny jdou stejně, nové pásmo se potichu uloží do profilu a dřív čekající upozornění se smaže. |

## Jak to funguje

Pásmo telefonu se do profilu posílá samostatně; [technický výklad](../technika/casove-pasmo-telefon-profil.md) popisuje detekci, pětiminutovou brzdu a potvrzení serverem. Podle pásma profilu server vybírá [denní úsek ISF a dělí dny TDD](../medicina/isf.md#tdd-dny-v-pasmu-pacienta); po změně pásma se jinak rozdělí i starší dny v klouzavém okně. Denní přehled dat z náramků používá stejný den pacienta, viz [API denních dat wearables](../api/operace/wearables.md). Jednotlivé funkce a stavy uvádí [reference synchronizace pásma](../reference/mobile/synchronizace-casoveho-pasma.md).

Dokumentace není lékařské doporučení a nenavrhuje konkrétní úpravu poměrů. Kód dokládá, co aplikace dělá, nikoli medicínskou správnost.

**Stav kontroly:** popis vychází z ručního čtení zdroje revize `1d4fc0e2` a změny služby v revizi `1e4d0536` (31. října 2026). Aplikace, testy, telefon ani server se při dokumentování nespouštěly; [příklady](../reference/mobile/synchronizace-casoveho-pasma.md#priklady) jsou ručně odvozené. Projektový záznam uvádí průchod na emulátoru Zkušebny 31. října 2026; jde o zápis projektu, ne o ověření v této dokumentaci. Snímky zatím nejsou pořízené, [plán snímků](../media/zmena-casoveho-pasma.md) je samostatně.
