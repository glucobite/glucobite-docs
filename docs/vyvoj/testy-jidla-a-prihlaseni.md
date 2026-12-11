# Co ověřují testy jídla a platnosti přihlášení

[Vývojářská příručka](README.md) · [Serverová reference testů](../reference/testy/backend-u8-u9.md) · [Jídlo](../technika/rychle-jidlo.md) · [Platnost přihlášení](../technika/platnost-prihlaseni-server.md)

Testové soubory U8/U9/U9-F1 z16.10. zachycují několik různých vrstev důkazu. Samotná přítomnost testu ani jeho název nejsou dokladem úspěšného provedení. Tato kapitola a reference popisují přesný smysl současného zdroje testů; nové spuštění těchto čtyř modulů zde není tvrzeno. Produkční funkce byly samostatně vykonány v dřívějších dokumentačních balících s explicitními syntetickými vstupy.

## Serverové vrstvy

| Modul | Co při svém spuštění kontroluje | Co tím sám neprokazuje |
|---|---|---|
| test_u8_kontrakt_jidla_jednim_tlacitkem_2026_10_16.py | Pydantic importní ID a jídlo bez katalogu; doslovné vazby na parser, writer a sync mobilu. | Skutečný import přes API, vykonání Dartu, databázovou frontu nebo obrazovku. |
| test_u9_klouzava_platnost_refresh_2026_10_16.py | Čistý výpočet, službu s falešnými repozitáři, vybrané odpovědi lokálního ASGI routeru a textové mobilní vazby. | Produkční DB souběh, rate limit, celou middleware sestavu nebo skutečný telefon. |
| test_u9_f1_refresh_best_effort_2026_10_16.py | Chybu commitu i rollbacku, původní datum, logové argumenty a transportní odpověď 200. | Skutečné zaplnění disku, SQLAlchemy MissingGreenlet, další použitelnost session nebo úplné logování. |
| test_u9_refresh_db_2026_10_16.py | Přetrvání platnosti a revokaci přes client/test_user/db z conftest. | Živou instalaci; vyžaduje vlastní izolovanou testovou DB a správný úklid fixtures. |

Textové asserty hledají přesné úryvky zdroje. Mohou zachytit chybějící napojení, ale i neškodné přeformátování může způsobit pád. Naopak pouhá přítomnost řetězce nedokazuje dosažitelnost nebo správné provedení větve.

## Náhrady a hranice jejich významu

Falešné repozitáře uchovávají jeden objekt tokenu a obvykle vracejí jediného aktivního uživatele. Neověřují izolaci různých účtů. Jedna náhrada filtruje čas/revokaci, jiná kontroluje jen řetězec tokenu; jejich záběr se nesmí zaměnit.

Test se dvěma asyncio.gather voláními používá metody bez skutečného IO čekání. Potvrzuje, že běžný tok nevyžaduje rotaci hodnoty tokenu, ale nevytváří realistický závod dvou databázových transakcí. Výsledky skutečné serializace vyžadují jinou zkoušku.

Otrávený ORM objekt po rollbacku vyhazuje AssertionError při čtení uložených testových hodnot. To dobře hlídá potřebu předem zachovat user_id a expiraci. Není to skutečný SQLAlchemy instance state ani doklad, že byl vyvolán MissingGreenlet. Falešný logger navíc pohltí jiné metody než info/warning, takže asserty hlídají pouze zachycené argumenty.

Lokální httpx ASGITransport přenáší požadavek přímo do testové aplikace bez síťového spojení. Service a rate-limit dependency jsou nahrazené. Cookie tvar, ISO datum a status odpovědi jsou proto jiná vrstva než skutečná TLS/proxy cesta.

## Historické komentáře a současné očekávání

Úvodní komentáře typu „dnes padá“ označují výchozí revizi před změnou. Nejsou aktuálním výsledkem a nesmějí se přenášet do návodu jako současná porucha.

Také formulace „nikdy za 365 dní“ vyžaduje upřesnění. Současná funkce nezkracuje již uloženou delší platnost. Původní test na roční hranici výslovně očekává zachování dalších tří hodin a žádný commit. [Technický popis](../technika/platnost-prihlaseni-server.md) zachycuje toto skutečné pravidlo.

## Bezpečné prostředí pro budoucí vývojové spuštění

Testy deklarující „bez DB“ přesto některé moduly importují AuthService, konfiguraci či router. Použité os.environ.setdefault neodstraňuje předchozí hodnoty z prostředí. Nelze proto předpokládat izolaci jen podle komentáře. Pro reprodukci připravte samostatné testové prostředí a syntetickou konfiguraci; ověřte importy, fixtures, logování a výstupní cesty.

Databázové testy provádějí login, mění created_at/expires_at a commitují. Patří pouze do vlastní zahoditelné testové DB. V dokumentačním běhu s pravidlem read-only aplikace se tato sada nespouštěla. Neznamená to neúspěch testu: stav je nevykonáno v tomto ověření. Aktuální evidence vždy odděluje staticky přezkoumané definice, vykonané syntetické scénáře a doložený build či instalaci.

## Mobilní jádro jídla: hledání, výpočet, AI a zápis

[Reference pěti modulů](../reference/testy/mobil-jidlo-jadro.md) popisuje 82 vlastních definic a callbacků. Počet zdrojových uzlů není počet testových případů; například jeden callback lokalizace se registruje třikrát pro různé jazyky.

| Oblast | Co testy popisují | Podstatná mez |
|---|---|---|
| Hledání jídel | Diakritika, pořadí slov, česká koncovka, příloha versus celé jídlo, limity názvů a kontrola vrácené shody. | Několik konkrétních příkladů není obecný jazykový nebo výživový model; kolize po zkrácení názvu má samostatný nález. |
| Rychlé jídlo | Meze 0<g≤500, lineární přepočet porce, zaokrouhlení, neznámé sacharidy, zachování chybných řádků a složená předloha. | Textový formát 51,5 se testuje jako řetězec, nikoli skutečné vykreslení nebo předání kalkulačce. |
| Asistent | Schéma s názvy/bez názvů, syntetické SSE, oříznutá shoda, shoda bez položek. | Žádný model nebyl dotázán. Instrukce „nikdy jako pokyny“ není důkaz odolnosti proti injekci. |
| Vysvětlení předávaných dat | Fráze v cs/en/sk a absence vybraných hodnot dvou katalogových položek v JSON. | Nejde o filtr zdravotních údajů, které uživatel sám napíše, vyfotí nebo uloží do názvu. |
| Writer | Paměťová Drift DB, event a fronta bez katalogu, lokální manual předloha, záporné serverové ID a fallback importu. | Synchronizace a import jsou nahrazené callbacky; síť, účet, pull a telefonní SQLCipher se nezkoušejí. |

Test writeru používá NativeDatabase.memory v setup a db.close v teardown. Falešné odmítnutí s textem „Strop 50g“ je pouze syntetický důvod, nikoli doklad skutečného limitu aplikace. Importní callback může vrátit skipped_duplicate sID5, přesto očekávaný fallback event používá mealId0; tuto větev je nutné odlišit od úspěšného created s negativní vazbou.

V této dokumentační etapě byly tyto původní testové moduly úplně významově přečteny, nebyla spuštěna celá Flutter sada. Samostatné dřívější důkazy produkčního jádra, AI kontraktu a lokalizačních metod zůstávají vedené odděleně.

## Mobilní přihlášení: cookie, preference, upozornění a pruh

[Reference obou auth modulů](../reference/testy/mobil-prihlaseni.md) vysvětluje 70 definic a callbacků. Cookie sada používá skutečný paměťový CookieJar, mock secure storage a vlastní HttpClientAdapter. Ověřované příklady rozlišují prošlou cookie se stále platným zrcadlem, přednost existující cookie, místní odhlášení, středník v zrcadle a starší konstruktor bez zrcadla.

**Izolace prvního scénáře je omezená:** AuthInterceptor po úspěšném refresh vytváří nový retryDio. Ten nepřebírá falešný adapter testu a pokus o chráněný požadavek směřuje na syntetickou .invalid URL. Test zachytí DioException a jeho výsledek nepovažuje za podstatný. Tato sada proto nemá být označena za plně izolovanou jen podle přítomnosti _Server. Dokumentační běh ji nespouštěl; před budoucím vývojovým spuštěním bez sítě je nutné zachytit i tuto větev. Pevně prošlá cookie také předpokládá datum běhu po 16.9.2026.

Druhý modul používá mock preferences,pevný čas a notifikační gateway,která pouze shromažďuje specifikace. Show ignoruje ID,scheduleExact vždy vracíTrue a pendingAlarmIds je vždy prázdné. Výsledek tak dokládá očekávané volání a text,nikoli systémové doručení nebo přesné naplánování.

Widgetové případy staví jen žlutý pruh s minimálním GoRouterem. Cíl/relogin je obyčejný text PRIHLASENI,ne skutečný formulář. Pětidenní upozornění a klepnutí mají odlišný rozsah od přihlášení,obnovení účtu nebo celé stránky Přehledu.

Část napojení se kontroluje čtením zdroje a odstraněním komentářů přes regex. Tento helper nerozumí stringům Dartu a může odříznout// uvnitř URL; taková kontrola nenahrazuje parser nebo průchod skutečnou větví. Samostatné starší dokumentační scénáře produkčních funkcí zůstávají oddělené od tohoto významového přezkumu původních testů.

## Testy obrazovek jídla a nabídky plus

[Reference obou widgetových modulů](../reference/testy/mobil-jidlo-a-nabidka-widgety.md) zahrnuje 101 definic a callbacků. U8 kontroluje povinné potvrzení, úpravu porce, přesné předání sacharidů, čas začátku, ruční cestu, místní katalog a ověřenou shodu AI. U10 kontroluje pořadí, skrytí, ochranu hypo, úložiště, tip a interakce nabídky.

Writer ve widgetových testech jídla pouze zaznamená argumenty a vrátí přednastavené UUID. Otevření karty jen přidá vstup do seznamu. Asistent vrací předem danou odpověď, ignoruje fotografii, streaming a zrušení; limit dotazů vždy považuje za dostupný. Proto tyto případy ani při úspěšném provedení samy neprokazují databázový zápis, odpověď externí AI nebo výpočet dávky.

Zachytávač navigace vytvoří cílový widget, ale nevloží jej do stromu. Kontrola předvybraného QuickAddPage tak dokládá předané parametry; lifecycle a interakce cílové stránky jsou jiná zkouška. Značka „odhad AI, potvrzeno vámi“ se testuje zvlášť na kartě s paměťovou DB a mock API, bez provedení /suggest.

Případ neplatné položky očekává, že vedle chybného řádku zůstane viditelný součet validních položek. Neassertuje povolené potvrzení. Viditelných 23g proto nelze z tohoto testu přeložit jako „lze uložit“; [příručka formuláře](../technika/rychle-jidlo-obrazovky.md) vychází z vlastních bran skutečného kódu.

Nabídka plus používá syntetické dlaždice, jejichž akce jen zapisují ID. Test přesunu ovládá šipky; netestuje skutečné přetažení prstem. Ochrana hypo se týká viditelnosti dlaždice, nikoli dostupnosti či správnosti záchranného postupu. Omezení animací je simulované přes MediaQuery.

Obě sady používají omezené pump kroky. U opakované animace nebo spinneru by pumpAndSettle čekalo na stav, který běžně nenastane; pevný počet pump zase neprokazuje dokončení libovolné pomalé operace. Textové kontroly main_scaffold hledají přítomnost klíčů a cílů, nikoli skutečné otevření produkčních stránek. V této etapě byl zdroj sad přezkoumán, nebyl vykonán nový Flutter běh.
