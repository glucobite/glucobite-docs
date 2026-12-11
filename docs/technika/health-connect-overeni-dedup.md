# Co potvrzuje ověření deduplikace Health Connectu

[Čtecí služba](health-connect-sluzba.md) · [Jednotlivých 37 případů](../reference/mobile/health-connect-overeni-dedup.md)

Dne 24. 10. 2026 bylo přijato 37 jedinečných izolovaných případů nad doslovnou kopií současného čistého pomocníka `health_connect_dedup.dart`. Očekávání byla ručně odvozena a uložena před příslušným během. Pomocník běžel se syntetickými vzorky mimo Flutter, knihovnu Health, telefon, úložiště, účty, DB a síť. Přesná verze tehdy použitého Dart executable nebyla ve vstupních artefaktech zaznamenána; zde se nedoplňuje podle novější instalace.

## Intervaly a součet

Případy rozlišují úplný a částečný překryv, dotyk polootevřených hranic, prioritu délky, počtu a názvu zdroje i časové řazení uvnitř zdroje. Prioritu určuje součet kladných délek původních řádků, včetně opakovaných, nikoli délka jejich sjednocení. Hodnota zbývajícího dílu se přepočítává úměrně jeho délce a součet se zaokrouhluje jednou na konci. Bod nebo interval, jehož oba konce spadnou do stejné milisekundy, se v tomto součtu může chovat jako bod s pokrytím jedné milisekundy.

Samostatné případy potvrzují přemostění mezer, záporné časové souřadnice a zkrácení každého jednotlivého `claimSeconds` na celé sekundy. Dva navazující příspěvky po 500 ms vrátí po jednom 0 s; další pokus o celý již pokrytý úsek vrátí znovu 0. Tyto výsledky samy neověřují celý spánkový parser. Intervalový součet nepoužívá metriku jako samostatnou dimenzi pokrytí; jeho volající musí metriky oddělit.

## Okamžiky a metriky

Instant výběr používá metriku a přesný UTC mikrosekundový čas začátku. Ověřené různé metriky stejného času zůstávají dvěma body. Dvě různé mikrosekundy téže metriky a zdroje zůstaly odlišné a byly vráceny chronologicky. Stejný okamžik zadaný různými offsety se při stejné metrice sjednotil.

Případ 028 mění současně metriku i čas; sám proto neizoluje mikrosekundové rozlišení. Tuto větev samostatně ověřuje nový 037 při stejné metrice a zdroji. Při úplné řadicí shodě dvou konfliktních hodnot není doplněno pravidlo vítězné hodnoty: případ 031 přijímá jednu z obou původních hodnot, bez slibu stability vůči změně pořadí.

## Co z výsledků neplyne

Záporná hodnota není před součtem odfiltrována. Případy NaN a nekonečna zachytily vyhození chyby, bez určení jejího typu. Případ s explicitními offsety při změně hodin potvrzuje absolutní rozdíl okamžiků; neověřuje pravidla systémové zóny telefonu. Číselná nula sama neodlišuje prázdný vstup od přítomného nulového záznamu.

Jde o vlastnosti pomocníka a vybraných větví. Nepotvrzují skutečnou fyziologickou duplicitu, oprávnění Health Connectu, úplnost čtení, plánování synchronizace, přijetí serverem ani klinickou validitu.
