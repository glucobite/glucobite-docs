# Jak nové definice kontrolují text, video a prompt

[Technická příručka](README.md) · [Jednotlivé funkce a příklady](../reference/web/web2-nove-testove-registrace.md) · [Přijatý kontext testů](../vyvoj/testy-web2.md)

Rozsah zdrojového čtení z 5. 11. 2026 tvoří sedm registrací a čtrnáct vnitřních predikátů v `Web-GlucoBite/web2/test/kontrola-dist.test.js`. Sedm obsluh má tvar `async () =>`; žádný argument nepřebírají od vlastního testovacího kódu. Čtrnáct predikátů má parametr `c`, který představuje jeden diagnostický řetězec. Ručně vyložený kontrakt obsluh je `() => Promise<void>`, kontrakt predikátů `(c: string) => boolean`. JavaScript zde typy neanotuje; dokumentace nevydává ruční typový výklad za výstup analyzéru.

<a id="tok-syntetickych-vstupu"></a>

## Tok syntetických vstupů

Obsluhy používají již přijaté helpery `stranka` a `over`. První vloží dodané tělo do minimální HTML stránky s výchozími metadaty náhledu. Nejde o skutečné sestavení Astro stránky ani o sanitizaci neznámých uživatelských vstupů. Druhý helper by při skutečném běhu vytvořil syntetický strom v OS dočasné složce, předal cestu kontroloru a v `finally` požadoval úklid. Tyto závislosti zde slouží jako omezený kontext; jejich starý algoritmický posudek se neobnovuje a žádný helper ani kontrolor nebyl spuštěn.

Obsluhy vyčkávají na `over` a teprve potom vyhodnocují aserce. První čtyři obsluhy zkoušejí jednotlivé věty postupně; TXT, video a prompt skládají konkrétní související vstupy. Vlastní kód nemá catch, opakování, nový timeout nebo lock. Nesplněná aserce i odmítnutí čekaného volání může ukončit obsluhu chybou. Nelze z toho vyvozovat aktuální výsledek, pořadí celé sady ani zjištěné chování skutečného runneru.

`some` potřebuje alespoň jeden prvek splňující callback a při jeho nalezení může skončit. Obvykle jde o hledání přesného podřetězce pomocí `includes`; dvě TXT podmínky současně vyžadují `startsWith` cesty. U druhého TXT se neguje až vnější výsledek `some`, nikoli callback. Tyto definice zpravidla nepředepisují rovnost celého seznamu chyb. Kde stojí `deepEqual(chyby, [])`, je naopak požadována úplná prázdnost daného výsledku. Predikáty neověřují typ vstupu a samy nečtou soubory.

## Textová pravidla jsou zdrojovou specifikací

V okruhu pěti registrací na řádcích 105–176 tři samostatné odmítací případy požadují odmítání dodaných vět se zakázanou regulační formulací i v záporu či otázce, vět se zakázaným varovným slovem a tvrzení o formálním ověření, CE či schválení (přesné řetězce jsou ve zdroji testu). Jeden přípustný soubor vět odděluje technické certifikáty, odpovědnost za sestavení, záporné tvrzení o klinickém ověření a další uvedené technické texty. Každá věta se posuzuje v syntetické fixture s výchozími metadaty. Tyto příklady nevymezují celý jazykový prostor, odborné závěry ani skutečnou komunikaci projektu.

TXT případ dokládá požadavek zahrnout i dvě textové cesty. Kontroly prvního návodu používají prefix cesty společně s podřetězcem konkrétního hlášení. Kontrola druhého návodu vyžaduje nepřítomnost jakékoli diagnostiky s jeho prefixem. Proto jiné chyby mimo tento prefix mohou zůstat v seznamu, aniž by je tato trojice asercí odmítla.

Komentář nad registracemi označuje změnu jako pravidlo z 4. 11. 2026 a názvy testů obsahují datum. Jde o tvrzení ve zdroji. Samo nedokládá nový souhlas vlastníka, běh testů, nasazení ani odborné schválení. Historicky vynechaný opačný test se nestává aliasem nové obsluhy jen kvůli podobnému tématu.

## Video a kopírovatelný prompt

Přípustná video fixture obsahuje ovládání, `playsinline`, `preload="none"`, plakát a lokální videosoubor. Syntetický strom poskytuje i soubory plakátu a videa a obsluha očekává prázdný seznam. Druhá část očekává šest druhů podřetězců diagnostiky. Řádek s celou nepřípustnou fixture a řádek s přesným diagnostickým operandem obsahujícím URL se do dokumentace nekopírují. U druhého je doložena struktura `some`/`includes`, ale hodnota operandu zůstává nepřečtená. Nesmí se doplnit domněnkou o tom, kterou kategorii chyby přesně popisuje. Bez spuštění nelze potvrdit přehratelnost, síťovou dostupnost, autorská oprávnění ani skutečné zvukové chování.

Promptový případ nejprve vyžaduje prázdný seznam pro syntetický text uvnitř `.gb-kopirovatelny` s vnořenými `pre` a `code`. Poté požaduje diagnostiku tykání mimo blok a diagnostiku jiného zakázaného výrazu uvnitř něj. Výjimka tedy podle těchto asercí není všeobecné vypnutí textových pravidel v promptu. Nejde o přezkum skutečného promptu, předání modelu ani jeho odpovědi.

## Seskupení, časová platnost a rozsah

Všech 21 funkcí má vlastní kartu, podpis, vstupní a výstupní kontrakt i konkrétní neprovedený příklad v [referenci](../reference/web/web2-nove-testove-registrace.md). Zůstávají členy přijaté behaviorální skupiny `cases.output_checker`; skupina není další vykonatelná funkce. Nové ruční identity mají dohledatelný soubor, pojmenovanou registraci, fyzickou roli a aktuální regionový otisk. Původní AST inventář, jeho počty, původní mapování, data review a vykonané výsledky se tím nepřepočítávají.

Původní mapovací otisk, pozdější otisk kanonické karty a současný otisk souboru představují různé hranice. Novější otisk souboru neobnovuje význam všech jeho částí. Starší fragmentový případ na řádcích 311–320 už má vlastní RAW identitu a přijatý skupinový popis; tato dávka pro něj nevytváří další funkci ani neposuzuje znovu jeho tělo. Datum v názvu video případu a promptu se neproměňuje v doložené datum zavedení nebo běhu.

Všechny příklady této dávky mají stav **NOT_EXECUTED**. Není zde nový test PASS, výsledek úplné sady, render webu, nový produktový výpočet nebo klinická aprobace.
