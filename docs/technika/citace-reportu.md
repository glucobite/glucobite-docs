# Číslování citací v reportu

Modul tvoří interní citační značky, čísluje je a sestavuje HTML oddíl zdrojů. Má tři top-level funkce a jeden vlastní nested callback, dohromady čtyři individuální [referenční kontrakty](../reference/backend/citace-reportu.md). Registr obsahuje 34 citačních textů. Je to statický aplikační obsah; tento dokument neověřuje bibliografickou správnost, dostupnost URL, soukromý audit ani klinickou relevanci citovaných tvrzení.

`cit(*klice)` ověří neprázdný vstup a membership každého klíče, pak vrátí Unicode marker se středníky. Neznámý klíč vyvolá KeyError, žádný klíč ValueError. Čísla ještě nevznikají. Aktivní report tuto funkci používá i pro module-level textové konstanty, takže validace není obecně odložená pouze do renderování.

`ocisluj` vytvoří nový seznam pořadí a mapu čísel a prochází hotový string regexem. První výskyt klíče dostane další číslo, opakovaný klíč stejné číslo. V jednom markeru callback čísla deduplikuje a seřadí vzestupně; globální pořadí bibliografie zůstává podle prvního objevení klíče. `_sup` jen zabalí dodaná čísla do horního indexu. Callback má vlastní stálou roli `report.sources.replaceCitationMarker`, nikoli novou identitu při každém dokumentu.

Nejde o HTML parser. Marker se může shodovat i v komentáři nebo atributu; chybně tvarovaný marker mimo regex zůstane textem. Přímý raw marker neprojde membership kontrolou `cit`: neznámý či prázdný klíč rozpoznaný regexem může dostat lokální číslo a selhat až při načítání bibliografického textu. Není zde catch ani automatická oprava neznámých zdrojů.

Bibliografický text se escapuje přes `html.escape(...,quote=False)`, čímž se zpracují ampersand/angle znaky v textu. Nadpis, úvod a původní markup se nevkládají přes tento escape. Funkce je celkový textový formatter, nikoli univerzální HTML sanitizer; čísla v aktivní cestě vznikají interně a texty nadpisu/úvodu dodává renderer. DOI/URL jsou v registrním textu, helper z nich sám nevytváří klikací anchor.

Oddíl nahradí jen první `⟦ZDROJE⟧`, všechny další značky oddílu odstraní. Bez rozpoznaných citací nevznikne žádný oddíl. Pokud section marker chybí úplně, horní indexy a seznam pořadí vzniknout mohou, ale bibliografie se do dokumentu sama nepřipojí. Aktivní renderer marker má před disclaimerem. Po číslování zavolá až `localize_report_html`; český nadpis a úvod mají cs/en katalogové protějšky, registrní citační texty jsou sdílené. V tomto scopu se neprovádí překladová ani vykreslovací zkouška celého reportu.

Číslování začíná pro každý dokument znovu,bez sdíleného globálního čítače. Registr je běžný proměnlivý slovník,formatter jej nepřevádí na neměnný snímek. Funkce nečte DB,síť,log nebo hodiny.

## Stav ověření

Celý vlastní zdroj a všechny čtyři individuální významy prošly zdrojovým čtením a jeho nezávislou kontrolou 24.10.2026. Nevykonávala se aplikace,HTML renderer,DB/SQL,HTTP nebo testy. Citované publikace,jejich bibliografická správnost a klinická relevance nebyly tímto přezkumem formatteru ověřeny. Samotné číslo citace neprokazuje,že článek podporuje konkrétní metriku nebo tvrzení.
