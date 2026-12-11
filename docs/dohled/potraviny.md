# Potraviny: co lidé nenajdou

[Dohled](README.md) · [Ovládání](ovladani.md) · [Jak se počítají neúspěšné pokusy](../provoz/potraviny-nenalezeno.md) · [Interní API](../api/dohled.md)

**GUIDE-DOHLED-POTRAVINY.** Stránka **Potraviny** pomáhá správci zjistit, které čárové kódy a hledané výrazy zůstávají bez výsledku. Zobrazuje dva přehledy, které lze použít při kontrole potravinového katalogu. Sama potravinu nepřidá, nepřepočítá jídlo a neposílá upozornění.

Vlastník: provoz katalogu / dohled. Návod je ověřen proti registrační cestě, klientu a šabloně; backendový router a klient mají izolované syntetické kontroly. Původní šablona včetně společného základu byla vykreslena knihovnou Jinja 3.1.6 na syntetických datech, s kontrolou 36 případů vykreslení a vybraných webových funkcí. Průchod skutečnou přihlášenou instancí a snímky čekají. Funkce patří do zdrojového stavu dohledu 1.16.0 a backendu 1.39.0; nasazení posuzujte podle [matice vydání](../zmeny/vydani.md).

## Odkud začít

1. Přihlaste se do dohledového centra jako správce a v horní navigaci otevřete **Potraviny**.
2. U zdroje **Nenalezené potraviny** přečtěte stav a čas **platné k**. Zastaralý přehled může zůstat zobrazený; není tím potvrzen současný stav.
3. Prohlédněte zvlášť tabulky **EAN, které nikdo nenašel** a **Dotazy bez výsledku**. Stránka žádá nejvýše 20 položek každého druhu. Číslo top v nadpisu je skutečný počet přijatých řádků, takže může být nižší.
4. U četné položky srovnejte **Kolikrát** a **OFF neodpověděl** a teprve potom posuzujte, zda chybí záznam o potravině.
5. Odkaz na EAN otevře odpovídající adresu produktu na webu Open Food Facts v nové záložce. Odkaz sám nepotvrzuje, že produkt na tomto webu existuje. Případné doplnění na externím webu je samostatná činnost mimo GlucoBite.
6. Po změně podkladů použijte **Obnovit**. Zde se nic neukládá; návrat je přes hlavní navigaci. Úspěšné otevření znamená zobrazený přehled, nikoli opravený katalog.

## Význam údajů

| Údaj | Jak jej číst |
|---|---|
| Měří se od | Den počátku evidence v UTC; není čas posledního bezpečného uložení |
| Skenů / hledání celkem | Započtené požadavky; opakování se počítá znovu |
| Nenalezeno / bez výsledku nad tabulkami | Součet výskytů právě uchovaných nenalezených položek; není omezen jen na zobrazených top 20 |
| EAN | Kód, který se při přijatém pokusu nepodařilo vyřešit; nejde o jméno člověka |
| Dotaz | Normalizovaný text hledání; různé výrazy pro stejnou potravinu mohou mít vlastní řádek |
| Kolikrát | Počet započtených neúspěšných pokusů pro tento uchovaný klíč |
| OFF neodpověděl | Z této neúspěšné skupiny nebyla k dispozici použitelná odpověď Open Food Facts; důvod může být limit, timeout nebo jiná nedostupnost |
| První den / Poslední den | UTC den prvního a posledního uchovaného výskytu; nikoli přesný čas ani místní den konkrétního uživatele |

Pořadí přehledu dává četnost sestupně, pak novější poslední den a nakonec klíč. Stránka nemá vlastní výběr období, stránkování ani editor řádků. První tabulka může být prázdná a druhá obsahovat data.

**OFF neodpověděl není důkaz, že výrobek v databázi chybí.** Například deset neúspěšných skenů, z nichž devět nemělo odpověď OFF, dokládá především problém získat výsledek. Samotný vysoký podíl neurčí, zda šlo konkrétně o limit nebo výpadek. Výrazné závěry v nápovědě rozhraní čtěte v této mezi.

Počty nejsou počtem lidí a nepopisují jejich jídelníček. Evidence má omezený počet uchovaných klíčů. Vyřazené méně četné položky přestanou přispívat do součtu nenalezených výskytů, zatímco celkový počet požadavků se tím nesníží. Z těchto čísel proto nelze bez dalšího počítat úplnou historickou úspěšnost hledání. [Podrobné pravidlo počítání](../provoz/potraviny-nenalezeno.md) vysvětluje také rozdíl vlastního limitu skenu a textového hledání.

## Prázdný přehled, chyba a stará data

**Zatím nic** je prázdný seznam daného druhu v přijaté obálce. **Přehled se nenačetl** znamená chybějící data, nepovolený stav nebo odmítnutou odpověď; tabulka se tehdy nevykreslí. Nezaměňujte tuto chybu za nulový počet neúspěchů. Správce nejprve ověří stav zdroje, připojení a kompatibilitu dohledu s backendem.

Stránka připouští zobrazení dat ve stavu ok i stale. Starý přehled obnovte a znovu zkontrolujte jeho rozhodný čas. Podrobná klientská kontrola se u potravin uplatní i na stale, má však [přesně vymezený rozsah](../technika/dohled-api-klient.md), nikoli úplné schéma všech metadat.

Samotná zdrojová evidence může při chybě načtení souboru pokračovat prázdným či částečným stavem. Pokud tuto chybu uvnitř potlačí, nová obálka dohledu ji nezjistí a může být ok/fresh. **Ani prázdná tabulka s čerstvou obálkou proto sama nedokazuje, že dosud žádný požadavek neselhal.** Čas obálky je čas sestavení přehledu, ne potvrzení posledního zápisu měření na disk.

Při neautentizovaném či nepovoleném přístupu může web relaci zrušit a vrátit přihlášení. Přístup k této stránce vyžaduje správce i servisní klíč dohledu; nejde o přímý provozní endpoint s X-API-Key.

Chybějící souhrnné čítače nemusí být nahrazeny pomlčkou: při neúplných metadatech, která ještě projdou klientem, šablona nyní může ukázat prázdné místo. Nečtěte je jako nulu. Tento stav je doložen syntetickým vykreslením původní šablony.

## Soukromí a rozsah

Přehled cíleně neobsahuje ID účtu, IP ani přesný čas jednotlivého pokusu. Textový filtr však nerozpozná všechny osobní údaje; normalizovaný dotaz může být i nevhodně zadaný text. Prohlížejte jej jako provozní data s omezeným přístupem. Přítomnost klientského filtru není samostatným důkazem obecné anonymizace.

Zobrazení tabulek nevstupuje samo do potravinových poplachů. Nejedná se o medicínské hodnocení, doporučení jídla nebo potvrzení výživových hodnot. Případné změny záznamu jídla se provádějí v [telefonu](../uzivatel/potraviny-a-katalog.md), nikoli zde.

[Reference stránky](../reference/dohled/potraviny-stranka.md) propojuje jednotlivé podmínky s konkrétní implementací. Ověření HTML nezahrnuje spuštění JavaScriptu, vizuální čitelnost CSS nebo práci přihlášeného uživatele v prohlížeči.

## Potřebné snímky

Scénáře jsou připravené pro oddělenou syntetickou instalaci: dvě neprázdné tabulky včetně nedostupného OFF; jeden prázdný druh; chyba načtení bez tabulek; zastaralý přehled. U snímku se zaznamená skutečná verze, prohlížeč, téma a velikost textu. Žádný snímek této nové stránky se zatím nevydává za pořízený.
