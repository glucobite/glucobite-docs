# Místní limit dotazů asistenta

**Výpočtová identita:** `CALC-AI-LOCAL-QUOTA` — Remaining local slots and wait duration, not provider quota.

[Technický rozcestník](README.md) · [Data asistenta](asistent-data-a-odpoved.md) · [Reference](../reference/mobile/asistent-format-limit.md) · [Vydání](../zmeny/vydani.md)

Místní limit chrání před nechtěným opakovaným voláním z telefonu. **Nevyjadřuje zbývající prostředky ani čas obnovy plánu ChatGPT.** Ten může požadavek odmítnout i při volné místní kvótě.

Aktuální zdroj U6 má **300 dotazů za klouzavých 24 hodin**. APK 1.28.0+38 (nainstalováno 13. 10. 2026 dopoledne) mělo limit 50; limit 300 přineslo APK 1.29.0+39 (sestaveno a nainstalováno 13. 10. 2026 večer) a má ho i dnes používané APK 1.46.2+62. Číslo 300 je projektová volba, nikoli medicínské pravidlo nebo limit převzatý od poskytovatele.

## Co se ukládá

Preference u5_asistent_dotazy_v1 obsahuje seznam časů v milisekundách od Unix epochy, převedených na desetinné řetězce. Neobsahuje text dotazu, token ani identifikátor ChatGPT účtu. Tento samotný klíč také jednotlivé účty nerozlišuje. Odhlášení či přepnutí jiného účtu může mít vlastní úklidová pravidla mimo tuto třídu.

Při čtení se neplatná čísla zahodí. Záporné hodnoty a duplicity parser ještě zachová; rozhodne až časový filtr. Jakákoli chyba získání nebo přečtení preferencí vrací prázdný seznam. V tomto stavu proto nelze z čísla zbývajících dotazů usuzovat na spolehlivě zachovanou historii.

## Přesné pravidlo

Pro aktuální čas T, délku okna W a maximum M se použijí uložené časy t splňující:

~~~text
T − W < t ≤ T
~~~

Čas přesně na spodní hranici už nepočítá. Čas v budoucnu se ignoruje, aby posunuté hodiny neblokovaly asistenta na dlouho. Duplicity se počítají samostatně a výsledek se vzestupně seřadí. Samotná kontrola seznam na disku nepřepisuje.

Zbývající počet je max(0, M−N), kde N je počet časů v okně. Pokud N<M, další dotaz může pokračovat. Pokud N≥M, zvolí se nejstarší z posledních M časů, tedy index N−M, a čekání je:

~~~text
čekání = max(1000 ms, vybraný_čas + W − znovu_načtený_aktuální_čas)
~~~

Jedna sekunda je dolní mez vráceného čekání, nikoli změna časového okna. Například při T=100 s, W=10 s, M=2 a časech 90,001; 92; 95; 99; 100 s je další pozice podle posledních dvou časů dostupná za 9 s. Pro čas přesně 90 s už okno skončilo.

Nastavitelné hodiny, maximum a délka okna slouží také ověření. Konstruktor jejich platnost nehlídá; pro M=0 může výpočet indexu skončit RangeError. Běžná konfigurace aplikace používá kladných 300.

## Kontrola versus započtení

Zkontrolovat pouze zjistí čekání a případně vyvolá chybu mistniLimit. Nerezervuje další dotaz. Zapocitat zařadí práci do vlastní asynchronní fronty: znovu ověří limit, načte účinné časy, připíše nový čas a uloží seznam. Každé volání má vlastní Future s výsledkem. Výjimka jednoho zápisu nepoškodí zbytek fronty.

Původní služba volá zapocitat před síťovým pokusem. Třída počítadla sama nevidí HTTP výsledek a neumí rozhodnout, zda už byl požadavek přijat poskytovatelem. [Revize síťového řízení](asistent-sluzba.md) doložila až pět HTTP pokusů na jeden započtený dotaz i zachovaný počet při chybě odeslání či zrušení.

## Meze spolehlivosti

Fronta chrání souběžná volání **jedné instance**. Dvě samostatné instance nad společným úložištěm mají vlastní fronty. Izolovaná kontrola s maximem 1 doložila, že obě mohou přečíst volné místo, obě skončit bez chyby a uložit dohromady jen jeden čas. Není tím doloženo, že běžné DI aplikace vytváří více takových instancí; doložena je hranice ochrany této třídy.

Zápis do SharedPreferences vrací booleanské potvrzení. AsistentLimitPrefs čeká na dokončení, ale **false ignoruje**. Pokud úložiště nezapíše a vrátí false, služba může dál vykazovat nevyčerpanou kvótu. Výjimku zápisu naopak propaguje. Čtení při chybě vrací prázdno, takže místní limit není autoritativní účtovací mechanismus.

## Doložené ověření

Kontroly původního kódu ověřily přesné časové hranice, budoucí časy, duplicity, nadměrný seznam, sériová volání, zotavení fronty po výjimce, false zápisu a dvě souběžné instance. Preference byly výslovně nahrazené RAM úložištěm. Neproběhla zkouška restartu telefonu, skutečného posunu systémových hodin ani živého limitu poskytovatele.

[Reference](../reference/mobile/asistent-format-limit.md) popisuje jednotlivé metody; průběh, otisky, původní první výsledek a konečných 158 kontrol celého pomocného ověření jsou v interní evidenci.
