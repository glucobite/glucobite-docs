# Mobilní testy U12: vstupy služby, texty CGM a Oura

[Vývoj](README.md) · [Reference všech 76 definic](../reference/testy/mobil-u12-jadro.md) · [Serverové testy U12](testy-backendu-u12.md)

Čtyři původní testové moduly jsou zde úplně významově přezkoumány. Obsahují 76 definic včetně vlastních regexových kontrolorů, transportních náhrad, callbacků a registrace testů. Tato kapitola nepřidává vykonanou Flutter sadu ani telefonní zkoušku. Již provedené izolované kontroly původních aplikačních funkcí mají vlastní výsledky v tematických kapitolách.

## Co jednotlivé skupiny skutečně požadují

| Oblast | Očekávání v původních testech | Důležitá mez |
|---|---|---|
| Opožděná kontrola jídla | Večeře 19:00, zpráva ráno 7:00 je historická; zdroj obsahuje společné stáří a tichý kanál | Podřetězce nenahrazují zobrazení na Androidu; čtvrtý test už požaduje nové čerstvé kanály D1 |
| Nedávná CGM data | Přijetí 5/29min, odmítnutí null/nuly/31min/hodiny do budoucnosti | Nezahrnuje všechny přesné hraniční časy ani nepřípustné maximum překrývající platný druhý čas |
| Pruh a oznámení bez senzoru | Přesná informační/varovná slova a přednost chybějícího tokenu | Správný text neprokazuje povolení oznámení, běh služby nebo aktuální alarm |
| Oura klient | POST cesta, stav completed/partial,404→null a500→DioException | Dio používá připravený transport; skutečný server ani přihlášení neběží |
| Oura koordinátor | Brzda 10min, invalidace oura:latest, signál odznaku, potlačení chyb a nová generace účtu | Posluchač jen počítá signály; nejde o skutečné překreslení ani přepnutí účtu během nedokončeného požadavku |
| Vstupní body | Požadované pragmy u textově nalezených callbacků a tříd | Kontrolor používá regexy a odsazení, nikoli Dart AST nebo nativní spuštění |

## Jaké meze má kontrolor pragmy

Načítá vlastní Dart soubory lib s vynecháním části generovaných souborů. Hledá několik známých zápisů callbackových parametrů a Workmanager.initialize. Řádkový filtr komentářů nerozumí celé syntaxi řetězců a blokových komentářů. Deklaraci funkce hledá po řádcích a příslušnou třídu odhaduje z odsazení a nejbližší předchozí class hlavičky.

Pragmu uzná jako přesný zápis se single uvozovkami v souvislém bloku nad deklarací; prázdný řádek hledání ukončí. Kvalifikovaný callback se zkrátí na poslední jméno a zkontrolují se všechny stejnojmenné definice v načtených souborech. Tyto podmínky mohou vést k neúplnému hledání nebo nadbytečným chybám. Test proto slouží jako zdrojová pojistka konkrétních stylů zápisu. Výsledek skutečného vstupu služby má [oddělenou evidenci](../technika/stav-monitorovani-na-pozadi.md).

## Co znamenají náhrady Oury

Náhradní HttpClientAdapter zaznamená pouze metodu/cestu a vrátí připravené JSON se statusem; neřeší token, síť, timeout ani cancelFuture. Druhá náhrada klienta spotřebovává seznam výsledků, po konci opakuje poslední a při Exception ji vyhodí. Prázdný seznam nebo nevhodný typ sám vede k chybě pomocníka, ne k provoznímu výsledku Oury.

Čas brzdy a generace účtu jsou v příslušných testech řízené. Test přepnutí generace používá dva po sobě dokončené požadavky; ochrana před pozdě dokončenou odpovědí starého účtu má vlastní [ověření koordinátoru](../technika/oura-synchronizace.md). Cache test ověřuje jeden konkrétní klíč, nikoli každou kartu aplikace.

## Návaznosti

- [Pruh CGM a provozní oznámení](../technika/cgm-pruh-a-oznameni.md) vysvětluje současné časové hranice a nalezené meze textu.
- [Oznámení po jídle](../technika/oznameni-po-jidle.md) odděluje kanál, payload, historii a potvrzení serveru.
- [Oura synchronizace](../technika/oura-synchronizace.md) popisuje skutečné řízení cache, chyb a generace účtu.
- [Reference testů D1](../reference/mobile/oznameni-po-jidle-testy.md) pokrývá samostatnou sadu kanálů; není znovu započtena mezi těmito 76 definicemi.
