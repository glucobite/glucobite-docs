# Jídlo s AI: od popisu nebo fotografie k záznamu

[Uživatelská příručka](README.md) · [Kontrola odhadu](kontrola-odhadu-ai.md) · [Ruční zadání](jidlo-bez-katalogu.md) · [Připojení ChatGPT](pripojeni-chatgpt.md) · [Rychlé přidání](rychle-pridani.md)

Přes **+ → Jídlo s AI** můžete popsat jídlo nebo přiložit fotografii. Aplikace se nejprve pokusí využít váš katalog, případně nechá asistenta připravit odhad. **Nové jídlo z odhadu se zapíše až po kontrole a potvrzení sacharidů.** Připojení ChatGPT, dostupnost modelu a limity používání se řídí stejnými pravidly jako u [asistenta katalogu](asistent-katalogu.md).

## Zadání

1. Otevřete **Jídlo s AI**. Čas jídla se zachytí už nyní a přenáší se do dalších obrazovek.
2. Napište konkrétní popis a množství, například „vařená rýže 150g a zeleninová omáčka“. Můžete také přiložit fotografii a vybrat, zda jde o etiketu, nebo talíř. Fotografický postup a práci s přílohou popisuje [asistent katalogu](asistent-katalogu.md).
3. Klepněte na **Odeslat** jednou a vyčkejte na nabídku katalogu nebo odpověď. Během předběžného hledání ještě nemusí být odesílání zablokované; opakované klepnutí může otevřít více návazných kroků.

Režim k dotazu připojuje také vybrané **názvy jídel z katalogu**, standardně nejvýše 200. Nepřipojuje tím celé předlohy, jejich nutriční hodnoty ani místní počty konzumací. Odeslaný název může být zkrácený. Text, názvy a přiložená fotografie se významově neanonymizují; obsahují to, co do nich bylo vloženo.

## Nabídka před dotazem

U textového zadání bez fotografie aplikace nejprve vyhledá podobná jídla místně. Pokud je najde, ukáže **Máte v katalogu podobné jídlo**.

- **Použít „název“** otevře běžné rychlé přidání s předvybraným jídlem a původním časem. Tam zkontrolujete porci a můžete využít katalogové návaznosti. AI se v tomto pokusu neptá.
- **Ne, zeptat se AI** pokračuje odesláním popisu.
- Zavření nabídky ponechá rozepsaný text a dotaz neodešle.

Podobnost je hledání podle slov názvu, nikoli potvrzení stejného složení. U fotografie se tato předběžná nabídka přeskakuje; případná shoda může přijít až v odpovědi AI. Při selhání čtení katalogu se může pokračovat bez jeho nabídky.

## Nabídka po odpovědi

AI může kromě návrhu uvést název některého odeslaného jídla. Aplikace jej porovná s odeslaným seznamem a současným katalogem. Při shodě se objeví **AI to poznala jako jídlo z vašeho katalogu**.

**Použít z katalogu** otevře běžné rychlé přidání. Znovu zkontrolujte, že jde opravdu o stejné jídlo a porci. Shoda názvu sama neprokazuje stejné výživové hodnoty a u dlouhých podobných názvů nemusí položku rozlišit jednoznačně.

Pokud odpověď obsahuje také návrh položek, můžete vybrat **Zkontrolovat odhad AI** a přejít na [kontrolu sacharidů](kontrola-odhadu-ai.md). Není-li použitelná katalogová shoda, návrh jde na tuto kontrolu přímo. Pokud se asistent jen doptává, zůstává odpověď v rozhovoru a můžete zadání upřesnit.

Zavření dialogu shody vás ponechá v rozhovoru. U odpovědi s návrhem je tlačítko pro jeho opětovnou kontrolu. **Odpověď obsahující jen katalogovou shodu bez návrhu toto tlačítko nemá.** Po zavření její nabídky je nutné zadat nový dotaz, chcete-li nabídku získat znovu.

Starší odpověď nemusí nabídnout stejnou shodu po dalších dotazech: stránka používá naposledy načtený seznam jmen. V takovém případě ověřte jídlo běžným výběrem z katalogu nebo odešlete nový konkrétní dotaz. Katalog a původní odpověď se v rozhovoru neuchovávají jako neměnný společný snímek.

## Kontrola a dokončení

Na obrazovce kontroly projděte položky, upravte porce a zahrnutí, zkontrolujte čas i celkové sacharidy. Volba katalogové předlohy je zde předem zapnutá. Potvrďte až údaje, které odpovídají skutečnému jídlu; podrobný postup i chyby obsahuje [samostatný návod kontroly](kontrola-odhadu-ai.md).

Po úspěšném potvrzení se uloží výskyt jídla a podle podmínek nabídne karta dávky. Dokončení této kontrolní větve ukončí i vnější postup Jídlo s AI. Návrat z běžného výběru katalogového jídla však vnější rozhovor automaticky nezavírá. Zavření karty dávky nemaže záznam jídla.

## Když AI nelze použít

**Zadat sacharidy ručně** je dostupné v nepřihlášeném stavu, nahoře v rozhovoru a u chyby. Horní tlačítko se během běžícího dotazu vypíná. Přechod otevírá ruční formulář se stejným časem začátku postupu; při návratu se vracíte do dosavadního rozhovoru.

Při chybě čtení názvů může dotaz pokračovat bez katalogového seznamu. Při chybě AI se zobrazí vysvětlení a dostupná akce jako přihlášení, správa využití nebo opakování. Ruční **Zkusit znovu** znovu načte názvy, ale neopakuje předběžnou místní nabídku podobných jídel. Neúspěch či zrušení dotazu ještě neznamená, že se vrátila spotřebovaná kvóta.

## Platnost a ověření

Návod popisuje současný zdroj U8 a navazující vydání podle [evidence](../zmeny/vydani.md). Řízení navigace a rozhovoru prošlo 58 izolovanými kontrolami s náhradami prostředí; služba, výživové jádro a potvrzovací formuláře mají samostatné protokoly. Skutečný telefonní průchod, snímky aktuálních obrazovek a správnost odpovědi externího modelu tím nejsou ověřené.
