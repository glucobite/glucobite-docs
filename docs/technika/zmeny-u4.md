# Jazyk, datum a ruční import katalogu

[Technická příručka](README.md) · [Reference helperů](../reference/mobile/u4-texty-a-import.md) · [Platnost vydání](../zmeny/vydani.md)

Kapitola propojuje jazykové texty, zobrazení data a ruční textový import. Platnost komponent určuje [evidence vydání](../zmeny/vydani.md); historická příprava jednotlivých sestavení není návodem pro současnou instalaci. Přesný rozsah kontroly konkrétního helperu je ve významové referenci.

## Jazyk a čas

Nové vykání zasahuje i texty mimo ARB: připomínky dávek a materiálu, stav LibreLinkUp, Garmin/Health Connect, profil, souhlasy, export, vysvětlení GMI a odhad náběhu IOB. Změna oslovení neprokazuje úplnou jazykovou lokalizaci: některé věty zůstávají natvrdo česky. Texty nízkých alarmů jsou samostatná cesta.

Připomínky dávek mění také `specVersion` na `u4-vykani-1`. Nejde jen o kosmetickou úpravu nově zobrazené věty: změna specifikace má při stávajícím plánovacím průchodu vynutit obnovení dříve naplánovaných připomínek se starým zněním. V dokumentačním ověření nebyly skutečné připomínky zrušeny ani naplánovány.

Datum ve Zdraví & wearables používá pro CS/SK „6. 9.“, pro EN „6/9“. Karta senzoru a detail Dexcomu používají obdobně celý rok a hodinu, například „6/9/2026 08:05“. Anglický tvar zde znamená den/měsíc/rok. Formátovací helper sám časové pásmo nepřevádí; Dexcom wrapper předá čas po `toLocal`, karta senzoru předává obdržený čas. Chybějící datum zdroje je pomlčka.

Karta ISF nově překládá názvy bloků a spolehlivost přes ARB. Serverové klíče `rano/odpoledne/vecer/noc` i pořadí čtyř bloků zůstávají. Neznámý blok se v helperu vrátí jako klíč, neznámá spolehlivost jako prázdný text. Karta pro každý známý blok vybírá první odpovídající řádek; chybějící výsledek má text nedostatku dat. Hodnota má stále dvě desetiny a jednotku mmol/L/U. Přeložení hlášky nevytváří novou kvalitu odhadu.

Pruh statistik nadále používá osobní cílové meze. Samostatná věta o podílu pod 3,9 mmol/l čte `tbr1Percent` a nově se překládá. Nesmí se zaměnit za segment pod osobním cílem. Číselná hodnota se stále formátuje s tečkou, i když český text prahu má čárku.

Tmavé téma nově nastavuje `onSurfaceVariant = DT.text2`. Vztah k tokenům byl ověřen čtením zdroje; toto ověření neprokazuje skutečný kontrast na displeji ani kompletní vizuální průchod. [Vzhled aplikace](vzhled-aplikace.md) vysvětluje další volby.

## Katalog připravený mimo aplikaci

Ruční [Import z AI](../uzivatel/import-katalogu.md) používá JSON získaný mimo aplikaci: člověk kopíruje zadání a vloží vybranou odpověď zpět. Samostatný [asistent katalogu v aplikaci](../uzivatel/asistent-katalogu.md) má vlastní přihlášení, odesílání a parser odpovědi. Tyto dvě cesty mají společnou validaci katalogových položek, ale odlišné pravidlo více bloků textu.

Kopírovaný prompt požaduje jeden blok JSON a označení neověřených odhadů koncovým „(odhad)“ v názvu. Lokální funkce rozpozná pouze tuto značku, ne skutečný původ čísel. Anglické „(estimate)“ se stejným významem nerozpozná. Označená nová položka je stále výchozím stavem vybraná a lze ji importovat; žluté upozornění samo zápis neblokuje. Značka je součást názvu uložené položky, a tedy i klíče pro porovnání duplicit. „Guláš“ a „Guláš (odhad)“ jsou pro tuto kontrolu dva různé názvy.

Čtení ručního vstupu má toto pořadí:

1. Zkontrolovat velikost celého textu v UTF-8, nejvýše 1 MiB.
2. Odmítnout více než jeden rozpoznaný uzavřený blok kódu chybou multiple_code_blocks.
3. Oříznout mezery a případný počáteční BOM.
4. Je-li nalezen jediný blok kódu, vybrat jeho obsah i při jiném jazykovém štítku než JSON.
5. Bez bloku ponechat text začínající `{` či `[` celý; jinak vybrat úsek od první otevírací po poslední odpovídající uzavírací závorku.
6. Dekódovat JSON a dále ověřit obálku a položky.

Textová záloha vlastního asistenta výslovně volá povolitViceBloku=true, takže ponechává první blok. Jeho neplatný obsah se neopravuje výběrem dalšího. [Přesné hranice pravidla](mobilni-katalog-format.md#vice-bloku-kodu).

Výběr úseku není parser zanoření a nepovažuje obsah řetězců za zvláštní případ. Více objektů nebo hranatá závorka ve vysvětlujícím textu mohou vést k odmítnutí. Nezdařené dekódování vrací `json_invalid`; aplikace neopravuje hodnoty ani nevykonává text. Neznámá pole, neplatné názvy a ostatní tvrdá validační pravidla trvají.

## Důkazy a návaznosti

[58 vlastních kontrol](../vyvoj/overeni-dokumentace.md#overeni-zmeny-u4) vykonalo původní vybrané datumové a textové funkce, kompletní modul katalogového formátu a modelů statistik. Lokalizační prostředí bylo nahrazeno dosazováním skutečných jednoduchých ARB šablon a síťová chyba pouze datovým objektem. Kontroly používají syntetické položky v paměti; nic se neimportovalo na účet. Úplný Flutter strom, generovaný lokalizační runtime, skutečná AI, síť, telefon ani klinická použitelnost tím ověřeny nejsou.
