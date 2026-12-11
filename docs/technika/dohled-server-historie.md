# Co znamenají historické body v dohledu

[Technika](README.md) · [Reference třinácti funkcí](../reference/dohled/server-historie.md) · [Grafy](dohled-grafy.md) · [Metriky Modelu A](../dohled/metriky-modelu.md) · [Účty a souhlasy](../dohled/ucty-a-souhlasy.md)

Historie v dohledu nevznikají jedním společným algoritmem. Některé znovu počítají metriky z pokusů, jiné rekonstruují denní součty nebo současnými příznaky odhadují minulý stav. Správce musí znát význam bodu dříve, než srovná dvě čáry. Vlastník kapitoly je vývoj backendu a dohledu; verze určuje [evidence vydání](../zmeny/vydani.md).

## Okno a značka bodu

Historické endpointy připouštějí 7, 30, 60 a 90 dní. U obou shadow historií je jediným bucketem day. Snapshot shadow má jiná okna: 24 hodin, 7 a 30 dní. Nepodporovaný parametr vrací unknown bez dat a bez dotazu.

| Řada | Vznik dne | Význam as_of bodu | Den bez dat |
|---|---|---|---|
| Jednouživatelský shadow | UTC datum decision_at | Začátek UTC dne | Vynechán |
| Agregovaný shadow | UTC datum decision_at | Konec UTC dne, nejvýše nyní | Vynechán |
| Ingest | SQL date_trunc nad časovým sloupcem | Začátek vrácené skupiny | Vynechán |
| Účty a souhlasy | Vygenerovaný kalendář UTC | Konec dne, nejvýše nyní | Bod se počítá vždy |

U shadow řádků se čas bez pásma považuje za UTC; ostatní se před seskupením do UTC převedou. Chybějící decision_at se vynechá. Naproti tomu ingest SQL neobsahuje explicitní timezone převod a běžné vytvoření engine v database.py neurčuje časové pásmo relace. Samotná následná UTC serializace proto nepotvrzuje, že denní skupiny vznikly v UTC. Skutečné nastavení DB nebylo při této dokumentaci dotazováno.

Stejný den může být ve dvou shadow grafech označen rozdílným datem: pokusy z 29. září mají v jednouživatelské řadě 29. září 00:00 UTC, v agregované 30. září 00:00 UTC. Protože klient používá datum bodu, nejde jen o neviditelný technický detail. Obě značky je třeba při porovnání správně přiřadit k období.

## Řádkové a bodové limity

Jednouživatelská shadow historie načte nejvýše 100 000 řádků, agregovaný snapshot i agregovaná historie nejvýše 200 000. Časový filtr má jen spodní mez, bez horního omezení na nyní a bez ORDER BY před řádkovým limitem. Odpověď neposílá samostatný příznak zkrácení. Při dosažení stropu proto není doloženo úplné okno.

Po seskupení se vybere nejvýše 180 dní v chronologickém pořadí, tedy nejstarších z vrácených skupin. Budoucí nesprávně datované řádky nejsou SQL horní mezí vyloučeny. V agregované historii se jejich konec dne omezí na nyní, takže více takových dnů může vytvořit shodné as_of. Toto bylo ověřeno synteticky, ne na skutečných záznamech.

Prázdná historie vrací ok a prázdný seznam. Prázdný agregovaný snapshot má odlišný stav not_instrumented/no_rows_in_window. Souhrnný stav obálky nelze bez kontroly jejího tvaru zaměnit za důkaz existence měření.

## Snapshot a denní distribuce nejsou stejný kontrakt

Oba výpočty rozdělují pokusy podle uživatele a používají stejné [základní metriky](dohled-shadow-priklady.md). Snapshot má MAE median/IQR/n_users, coverage pouze median/n_users a jediný p95 latence. Denní overall a rapid řezy mají u coverage navíc IQR a u latence p50, p95 a počet. Rozdílná pole nejsou automaticky chybějící měření; jde o dvě smlouvy.

Aktivní uživatel řezu znamená účet s alespoň jedním řádkem, nikoli nutně se způsobilou nebo spárovanou predikcí. Snapshot sčítá všechny pokusy a páry. Žádná z těchto funkcí nevydává offline M4 verdikt. V alternativní zapnuté privacy větvi mohou denní overall a rapid řezy být suppressed, ale jejich společná historická obálka zůstane ok.

## Ingest graf je rekonstrukce denních součtů

SQL vybere den, počet řádků a maximum času. Dexcom a Libre mají stejné živé allowlisty jako současná platformní sonda. Oura a Health Connect používají created_at denních řádků. Garmin historie používá garmin_realtime_readings, zatímco současný semafor má per-metrický výpočet a čte také jiné úložiště. Graf tak není přesným záznamem minulých barev Garminu.

Stáří historického bodu se počítá vůči konci daného dne nebo aktuálnímu času u dneška. Poslední řádek včera ve 23:00 má tedy stáří jednu hodinu vůči půlnoci, bez ohledu na to, kdy graf otevřete. As_of přesto ukazuje začátek dne. Každý vzniklý bod má state=ok a freshness=fresh; z tohoto příznaku nelze odvodit celodenní souvislé pokrytí. Práh čerstvosti se na bod znovu neaplikuje.

Den bez řádku je mezera, nikoli naměřená nula. Nedostupná celá sonda má points=None a state=unknown, úspěšná prázdná sonda points=[]. Celková obálka je ok i s jedním neúspěšným zdrojem. Grafický klient má tyto případy odlišit podle jednotlivých řad.

Dotaz na denní skupiny nemá SQL LIMIT; až vrácený seznam se omezí na 180 skupin. Kontrola a převod libovolného vadného bodu mohou zneplatnit celou řadu zdroje. Python try dovoluje pokračovat dalším callbackem, ale tato historická cesta nepoužívá `_probe` ani savepoint. Není tím doloženo, že se skutečná databázová transakce po SQL chybě sama zotaví. To zůstává odlišností proti izolovaným současným sondám a předmětem samostatné integrační kontroly.

## Historie účtů je aproximace

Načte se nejvýše 200 000 účtů a 500 000 souhlasových řádků, bez časového filtru a řazení. Pro každý den od počátku okna do dneška se spočítají řádky existující do referenčního času. Sedmidenní okno tak obsahuje 8 kalendářních bodů, devadesátidenní 91.

Total zahrnuje účty s created_at<=ref. Active přidá podmínku **dnešní** is_active a admin **dnešní** is_admin. Pokud byl účet později deaktivován, není v této rekonstrukci považován za aktivní ani ve starším bodu. Neexistuje zde samostatný časový záznam změn příznaků. Historická čára proto není důkazem počtu skutečně aktivních uživatelů v daný den.

Consents_granted je počet souhlasových řádků s granted_at<=ref a bez odvolání nebo s revoked_at>ref. Rovnost odvolání s referenčním časem již řádek vyloučí; rovnost udělení jej zahrne. Počítají se řádky všech typů a verzí, nikoli unikátní lidé s platným aktuálním souhlasem. Pro dnešní právní a produktový stav je nutná samostatná současná projekce souhlasů.

Naivní čas v načteném účtu či souhlasu tato funkce nenormalizuje a porovnání může selhat mimo SQL try. Skutečný typ DB sloupce a běžný driver mají dodávat sjednaný čas; syntetická odchylka není potvrzeným produkčním záznamem. Chyba úvodního počtu aktivních účtů dává state=unknown, ale freshness=fresh, zatímco chyba samotných historických dotazů dává také freshness=unknown.

## Pacientský stav uvnitř obecné obálky

Per-pacientský obal s vypnutým patient_ops_enabled vrací prázdný seznam s disabled=True a not_instrumented. Chybějící nastavení má default True, takže obal zavolá vlastní kolektor. Jeho chybu převede na unknown/data=None.

Po úspěchu převádí worst_state na obecnou obálku: pacientské ok a not_started→ok, unknown→unknown, degraded a critical→degraded. **Critical zůstává uvnitř dat.** Klient a šablona proto nesmějí jeho význam zahodit jen podle mírnějšího názvu obálky. Wrapper sám nepočítá noční stav ani neověřuje skutečné doručení alarmu.

## Ověření

Provedeno 63 kontrol původních funkcí, původní eligibility a statistických helperů se syntetickými vstupy. SQL byl pouze sestaven nad náhradními tabulkami; nebyla spuštěna databáze, skutečné date_trunc nebo transakční obnova. Zkoušky počtů, časových značek, prázdných větví a mapování stavů nejsou uživatelským průchodem, klinickým posouzením ani kontrolou produkčních dat.
