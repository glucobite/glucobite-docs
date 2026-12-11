# Jak server převádí hodnotu a čas Libre

[Samostatný mobilní převod hodnoty a času](../technika/libre-linkup-hodnota-a-cas.md) rozlišuje společnou konstantu od mobilních vstupních, fallback a časových pravidel.

[Medicínská a matematická příručka](README.md) · [Serverový průchod](../technika/libre-server.md) · [Čas a kvalita CGM](cgm-a-cas.md)

**CALC-LIBRE-SERVER-PARSER.** Programové převody před uložením: _parse_glucose_value, _parse_abbott_timestamp_utc, _append_item a _graph_to_items. Rozsah 0,5–40 mmol/l a časové tolerance jsou meze implementace, nikoli zde doložené klinické doporučení či potvrzení přesnosti senzoru. Číslo přijatelné pro parser není samo podkladem k léčebnému rozhodnutí.

## Jednotky a zaokrouhlení

GlucoseUnits=0 vyžaduje číselné Value v mmol/l. Pokud měření zároveň obsahuje číselné ValueInMgPerDl, backend odvodí výsledné mmol/l přednostně z tohoto raw údaje. GlucoseUnits=1 vyžaduje ValueInMgPerDl. Převod v obou větvích je **mmol/l = mg/dl ÷ 18,0**. Chybějící jednotka historického bodu se převezme z aktuálního; bez ní se bod přeskočí. Textové číslo a boolean nejsou přijímané číselné hodnoty.

Rozsah výsledku zahrnuje 0,5 i 40,0 mmol/l. Syntetických 180 mg/dl dává 10 mmol/l, 0,49 mmol/l se odmítne. Do položky jde mmol/l zaokrouhlené na dvě desetinná místa a raw mg/dl na celé číslo přes Python round. Přesná polovina používá zaokrouhlení k sudému číslu; binární reprezentace může ovlivnit zdánlivou desetinnou polovinu.

Při jednotce 0 bez číselného raw mg/dL zůstává autoritou Value a raw se dopočítá jako mmol/l × 18,0. S číselným raw se původní Value pro výslednou hodnotu nepoužije: dvojice Value=3,996 a raw=72 dává 4 mmol/l. Dvojice Value=5 a raw=1 dává přibližně 0,0556 mmol/l, a proto neprojde rozsahem. Přítomnost raw není nezávislé potvrzení přesnosti senzoru. Povinné Value musí být číselné i v této větvi.

NaN/Infinity v mmol/l neprojde rozsahem. NaN/Infinity v kódu GlucoseUnits však selže při int ještě před chráněnou konstrukcí položky a může přerušit celý sync. Číselné NaN/Infinity v raw mg/dL u jednotky 0 backend upřednostní a potom odmítne přes rozsah výsledku. Mobilní parser v tomto konkrétním případě ke konečnému raw nepřistoupí a použije Value; přes shodný faktor tedy nejde o totožný kontrakt vadných vstupů. Jde o omezení, nikoli doporučený vstup.

## UTC, pásmo a letní čas

ISO s offsetem se převede na UTC. Čas bez offsetu a místní formát M/d/yyyy h:mm:ss AM/PM se vyloží v zóně profilu GlucoBite; fallback je settings.tz, nakonec Europe/Prague. Skutečná zóna účtu poskytovatele se nezjišťuje. Shoda epoch s telefonní cestou proto vyžaduje i odpovídající použitou zónu.

V Praze je 18. října 2026 10:00 lokálně 08:00 UTC. Parser neodmítá neexistující/dvojznačný čas při změně letního času: 29. března 2026 02:30 vyloží jako 01:30 UTC a 25. října 2026 02:30 jako 00:30 UTC s fold=0. Bez offsetu nelze zjistit, kterou opakovanou místní půlhodinu poskytovatel zamýšlel.

Americký formát dělí doslovnou mezerou. Dvě mezery mohou parsování znemožnit; neznámý suffix nechá hodinu jako 24hodinovou. Není to přísný validátor jediného formátu.

## Výběr a duplicity

Poller odmítá čas více než pět minut napřed, rovnost přijme. Vlastní dolní mez stáří tu není. Společné schéma navíc vynucuje aware čas a obecnou patnáctiminutovou toleranci; pravidlo polleru je užší.

Aktuální bod se zpracuje první, potom historie v přijatém pořadí. Klíč je libre_api_ a celé UTC epoch sekundy. Stejný klíč ponechá první bod, takže aktuální hodnota má přednost před historickou kopií. Tato vrstva nepřidává do klíče osobu ani senzor; oddělení účtů a kolize uložených dat řeší společný příjem.

Po deduplikaci se vrací prvních 1440 položek bez časového řazení. Neznamená to zaručeně nejnovějších 1440 bodů nebo plných 24 hodin. Prázdný/nepoužitelný graf nevytváří nulu jako glykémii; vytvoří prázdný seznam. Přesto může obnovit last_sync.

## Ověření a interpretace

Historické dokumentační ověření se 144 izolovanými kontrolami pokrývalo tehdejší hranice, převody, půlnoc/poledne, zóny, DST, duplicity a limit. Nový faktor 18,0 a přednost raw mg/dL byly 29. 10. zkontrolovány čtením aktuálního kódu a nezávislou aritmetikou, bez nového spuštění parseru; starý scénář zachování rozporné raw dvojice již není platným očekáváním. Očekávání vycházejí ze syntetických vstupů; float příklad používá toleranci devíti desetinných míst. Klinická použitelnost, přesnost skutečného senzoru a celý mobilní řetězec se netestovaly. Tato karta vysvětluje kód, nepřisuzuje mu odborné schválení.
