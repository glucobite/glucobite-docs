# Jak stránka Studie skládá pozvánky a nábor

[Technická příručka](README.md) · [Návod Studie](../dohled/studie.md) · [Reference jedenácti jednotek](../reference/dohled/study-stranka.md) · [API klient](dohled-api-klient.md)

Stránka Studie čte dva oddělené zdroje: metadata pozvánek a souhrn účtů založených přes studijní pozvánku. GET /study přidává náborový cíl z konfigurace. Šablona nevydává kódy, nepracuje přímo s databází a neměří klinický výsledek. [Platnost](../zmeny/vydani.md) se vztahuje ke konkrétnímu zdrojovému snímku.

## Pozvánky a jejich stavy

Zdroj study_invites má vlastní stavový řádek s čerstvostí a rozhodným časem. Tabulka i čtyři početní karty se ukážou pouze při state=ok a pravdivých datech. Stale s vyplněným seznamem tyto prvky nevykreslí; není tím prokázán nulový počet pozvánek. Explicitně chybějící data využijí společný náhradní panel.

Každý řádek tabulky vypíše poznámku, stav a tři časy. Prázdná poznámka je Bez štítku; neznámý stav je Neznámý. Chybějící expirace je Bez expirace, chybějící použití pomlčka. Převod na pražský čas provádí teprve dashboard.js. Řádky neobsahují plaintext ani hash kódu a nemají ovládání pro vydání, obnovení nebo odvolání.

Prázdný seznam má stav not_started a text Zatím nebyl vydán žádný kód. Počty issued,used,unused,expired se přebírají ze souhrnu, nepřepočítávají z tabulky. Jejich kontrola je odpovědností předchozí služby a specializovaného klienta.

## Účty a nezávislost souhrnu

Zdroj study_summary se vyhodnocuje samostatně. Úspěšný souhrn lze zobrazit i při výpadku pozvánek a tabulku pozvánek i při nedostupném souhrnu. Na rozdíl od pozvánek nemá souhrn v této šabloně samostatný source_state, takže se u něj přímo nevypíše jeho vlastní as_of/freshness.

| Vstup souhrnu | Vykreslení |
|---|---|
| state=ok a pravdivá data | Počty účtů, cíl a graf, případně prázdná timeline |
| state=unknown | Analýza studie je dočasně nedostupná; bez čísel a grafu |
| Ostatní neúspěšná větev | Pokročilá analýza čeká na read-only agregát, stav not_instrumented |

Poslední větev zahrnuje i stale,suppressed,error a ok s prázdnými daty. Hláška proto není spolehlivým rozlišením nedokončené implementace od zastarání či jiné chyby. Také věta tohoto panelu o živém přehledu kódů nezjišťuje stav zdroje pozvánek. Pro diagnostiku zachovejte oddělení zdrojů a ověřte konkrétní odpověď přes provozní evidenci; samotný text nestačí.

Počty total,active,inactive jsou dodané agregáty. Aktivní tento týden zůstává při active_last_7d=None pomlčkou a nesmí se zaměnit s active. Šablona nedoplňuje chybějící definici aktivity ani neodvozuje identitu účastníků.

## Náborový cíl a timeline

**CALC-DASHBOARD-STUDY-PROGRESS.** Počet joined je accounts.total nebo 0. Procentní text je 100×joined/study_target, zaokrouhlený round(0) a převedený na celé číslo. Grafický progress používá nejvýše study_target. Při 18 účtech a cíli 15 tedy text ukáže 120 %, zatímco pruh je plný. U půlení round může použít zaokrouhlení k sudému: syntetické 1/40 dalo 2 %, ne3 %. Jde o počet registrací vůči nastavenému cíli, ne počet kompletních datových sad.

Šablona má ochranu proti dělení falsy cílem, ale neprovádí úplnou validaci typů/kladnosti. Běžný cíl stanovuje [konfigurace dohledu](../instalace/konfigurace-dohledu.md); syntetický nulový cíl v renderovací kontrole není doporučená konfigurace.

Neprázdná registrations_series se přes tojson předá do study-recruitment-data a vytvoří se canvas. Prázdná řada má text Timeline zatím nemá body a stav not_started. Vlastní [grafový skript](dohled-grafy.md) vytvoří denní sloupce a kumulativní čáru; nedopočítává nuly ani nepřenáší poslední kumulaci přes chybějící den.

## Textový návod vydání pozvánky

Rozbalovací Jak vydat nový zvací kód zůstává dostupné i při chybě zdrojů. Obsahuje dva příkazy jako escapovaný text, tlačítka pouze kopírují jejich textContent. Žádný formulář ani JavaScript stránky operaci vydání neprovede.

Původní šablona má v příkladech pevnou adresu autorovy instance, zástupné přihlašovací údaje/TOKEN a příklad platnosti 30 dní. Pro jiné nasazení nejde o hotový přenositelný příkaz. Při vlastní správě se používá vlastní adresa a oprávnění podle [návodu Studie](../dohled/studie.md); při dokumentování nebyl žádný příkaz spuštěn ani kód vydán.

## Ověření

Spolu s Modely a Provenance prošla původní šablona 95 kontrolami Jinja. Ověřeny jsou jednotlivé stavové větve, nezávislost pozvánek a souhrnu, prázdné seznamy, escapování poznámky, časové fallbacky, zaokrouhlení a omezení grafického pruhu. Některé obálky byly záměrně v rozporu s běžným API kontraktem, aby bylo doloženo, co kontroluje samotná šablona.

Výsledek není skutečný průchod prohlížečem, kontrola produkčních dat ani důkaz úspěšného náboru. Původní pevná adresa z HTML zůstává pouze v soukromé pracovní evidenci; publikační návody ji nepřebírají.
