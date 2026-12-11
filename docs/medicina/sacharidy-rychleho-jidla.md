# Sacharidy rychlého jídla: porce, součet a předání

[Matematická a medicínská příručka](README.md) · [Tok jídla](../technika/rychle-jidlo.md) · [Reference](../reference/mobile/rychle-jidlo-jadro.md) · [Karta návrhu](../technika/karta-navrhu.md)

**ID:** `CALC-U8-MEAL-CARBS`. **Vlastník:** mobil / výživové vstupy. **Platnost:** U8 v současném [doloženém vydání](../zmeny/vydani.md). Toto pravidlo popisuje převod množství a softwarové brány. Není důkazem správnosti výživového odhadu AI ani klinického přínosu následného doporučení inzulinu.

## Vstupy a jejich původ

Ruční cesta přijímá číslo sacharidů v gramech za celé snědené jídlo. Číslo neodvozuje ze zadaného počtu porcí; porce popisuje, co člověk snědl. UI musí před zápisem ověřit čísla a jméno, protože samotný datový objekt ani writer nejsou validační brána.

AI cesta začíná položkami v katalogovém formátu v1. Každá má původní množství B, jednotku, název a případně sacharidy C, další makra a hmotnost. `overitPolozku` řeší tvar a katalogové číselné meze; řádek s chybou zůstává dostupný k vysvětlení. Kontrolní položka dále drží uživatelem zvolenou porci P ve stejné jednotce a příznak zahrnutí. Původní hodnoty se při úpravě porce nepřepisují.

## Přepočet jednotlivé položky

Pro validní původní B > 0:

\[
f=P/B,\qquad R(x)=\operatorname{round}(10x)/10,\qquad C_P=R(Cf).
\]

Stejný výpočet se používá zvlášť na kcal, bílkoviny, tuky, vlákninu a hmotnost. Neznámá vstupní hodnota zůstává null. Implementace má při nekladné původní porci fallback f=1; to je obranná větev, nikoli povolení používat nevalidní původní porci. Přímé vytvoření objektu může obejít validátor, proto se vstupní vrstvy nesmějí vynechat.

Po změně z 2 ks na 3 ks u položky s 20 g sacharidů se použije f=1,5 a výsledek 30g. Další změna porce se znovu počítá z původních 20g/2ks, nikoli z předchozí zaokrouhlené kopie.

`cisloSacharidu` vypíše jednu desetinu s českou čárkou a bez koncového „,0“. Samo ale vstupní double nezmění; například přímý vstup 12.34 zobrazí 12,3. Shoda čísla v UI a dále předaného čísla proto závisí také na tom, zda caller použil již zaokrouhlený výsledek. `cisloPorce` zobrazuje nejvýše dvě desetinná místa, rovněž bez změny zdrojové hodnoty.

## Součet a pořadí bran

1. Vyberou se jen zahrnuté položky.
2. Žádná zahrnutá položka vrací null a `zadnaPolozka`.
3. Pokud některá zahrnutá položka nemá známé sacharidy, vrací null a `neznamePolozky`. Neznámá vyřazená položka součet neblokuje.
4. Sečtou se již jednotlivě zaokrouhlené hodnoty a výsledek se znovu zaokrouhlí na desetinu.
5. Použitelný výsledek musí být konečný a splňovat **0 < g ≤ 500**. Jinak se vrátí vypočtené gramy spolu s `mimoRozsah`.

\[
C_{\mathrm{jidlo}}=R\left(\sum_{i\in\mathrm{zahrnute}}R(C_iP_i/B_i)\right).
\]

Součet tedy není obecně shodný s jediným zaokrouhlením až na konci. Dvě zahrnuté položky po 0,06g mají jednotlivě 0,1g a výsledkem je 0,2g; jediný součet nezaokrouhlených vstupů by dal 0,1g. Položka 0,04g se změní na nulu a sama neprojde kladnou mezí. Tyto příklady byly vykonány v původním Dartu.

Samostatný validátor `zkontrolovatSacharidy` nezaokrouhluje:0,001g je podle něj kladný platný vstup. Rozdíl proti součtu po zaokrouhlení je součástí kontraktu. Pětisetgramová hranice je softwarový limit mobilu, nikoli doporučená porce; server navíc uplatňuje profilový limit při výpočtu návrhu.

## Společná katalogová položka

Jedna zahrnutá položka zachová jméno, jednotku a skutečně zvolenou porci s přepočtenými makry. Více položek vytvoří jednu předlohu o množství 1 a jednotce `porce`; název spojí pomocí „ + “ a případně zkrátí na nejvýše 120 Unicode znaků s výpustkou.

Každé makro se sčítá samostatně a je známé pouze tehdy, když je známé u všech zahrnutých částí. Nesmí se dopočítat neznámá energie nebo bílkoviny jako nula. Například 30g sacharidů +5g dá 35g, ale známé 150kcal +neznámé kcal dává neznámou energii.

Kandidát projde katalogovými mezemi a kontrolou názvu. **Tato konstrukce nenahrazuje bránu sacharidů pro konkrétní jídlo:** katalogový kandidát může mít neznámé sacharidy, nebo například 600g, pokud vyhoví ostatním katalogovým mezím. Kontrola součtu pro nabídku dávky je samostatná. Neplatný kandidát znamená, že není co importovat do katalogu; UI má vlastní vysvětlení a rozhodnutí.

## Oddělené odborné a softwarové závěry

Podkladem pro tento popis jsou konkrétní funkce `rychle_jidlo.dart`, validátor katalogu a jejich volající. Lineární přepočet a zaokrouhlení lze kontrolovat aritmeticky, ale neověřují skutečné složení talíře, porci na fotografii ani správnost modelové odpovědi. Prefixová podobnost názvů rovněž nepředstavuje výživovou shodu.

Z120 izolovaných kontrol jádra se této kartě vztahují porce, nulové/neznámé hodnoty, individuální zaokrouhlení, hranice 500g a skládání katalogové předlohy. Nejde o klinickou validaci, test externího modelu ani potvrzení návrhu dávky. Vlastní následný výpočet popisují samostatné [karty algoritmů](README.md).

[Kontrola AI a ruční formulář](../technika/rychle-jidlo-obrazovky.md) doplňují způsob předání: AI posílá přesný zaokrouhlený potvrzený součet, ruční vstup se v této cestě nezaokrouhluje. Zobrazená porce AI může mít dvě desetinná místa, zatímco původní množství v modelu je přesnější.
