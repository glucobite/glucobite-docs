# Převod obrázků serverových návodů webu2

[Technická příručka](README.md) · [Přesná reference a dvě odlišené jednotky](../reference/web/web2-obrazky-server.md) · [Sestavení webu2](web2-sestaveni.md)

Tato utilita zpracovává zdrojové názvy PNG pro serverové návody a vytváří WebP assety. Zvětšování, formát a kvalitu předává knihovně Sharp; nekontroluje, zda je obsah obrázku anonymizovaný nebo schválený. V této dokumentační práci se nečetl žádný obrázek, neprošel žádný převod ani skutečný adresář obrázků.

## Spuštění modulu a prostředí

Zdrojový komentář uvádí přímé spuštění Node souboru ze složky web2. Kód je ale ES modul s `top-level await` a nemá podmínku omezující účinky pouze na CLI: vyhodnocení může vyvolat i import. Neexistuje vlastní funkce main, kterou by bylo možné bezpečně jen získat bez vyhodnocení modulu.

Výstupní základ se odvozuje z umístění skriptu přes `import.meta.url` a parent directory; cíl je `web2/src/assets/navody/server`. Zdrojová cesta se čte jako `process.env.GB_OBRAZKY_SERVER` nebo pevný projektový default v kódu. Prázdný řetězec se bere jako nepřítomný, bílé znaky se neodstraňují a vlastní validace nebo realpath omezení chybí. Relativní uživatelská cesta nemá v tomto kódu vlastní přepočet na adresář skriptu. Skutečnou environment hodnotu dokumentace nečetla.

Při konkrétním čtení byl Sharp přítomen v lock/install metadatech jako 0.35.5, ačkoli nebyl přímou dependencies/devDependencies položkou package.json. Tato poznámka zachycuje pozorovaný zdrojový kontext; nevybírá novou doporučenou verzi a nezaručuje funkční nativní instalaci. Místní primární typy byly čtené jen pro konkrétní používaná rozhraní, žádný import nebo zpracování média se neprovedlo.

## Nejdřív cíl, potom výběr

První await vytvoří cílový adresář s `recursive: true`. Až potom se načtou jména ve zdrojové složce. Proto i případný prázdný nebo chybný vstup může následovat po pokusu vytvořit cíl. Není to režim bez zápisu nebo ověření všeho před prvním účinkem.

readdir je voláno bez options, takže doložený kontrakt vrací jména jako `string[]`. Skript nepožaduje recursive nebo withFileTypes a nepoužívá stat: označení jména samo neprokazuje běžný soubor nebo platný obrázek. Jediná skutečná vlastní funkce je anonymní predikát filter na řádku 20. Vybrané nové pole se pak řadí přes sort. Pokud nic nezůstalo, skript vypíše zdrojovou cestu v chybové zprávě a explicitně skončí 1.

## Co přesně přijímá filtr

První regex připouští prefixy `ST`, `MP`, `TS`, `RPI`, `ZAL`, `SY` s pomlčkou a `.png` před kotvou `$`, bez ohledu na velikost písmen. Druhý krok vyloučí prefix RPI-09- rovněž bez ohledu na velikost písmen. Je to výběr podle názvu, nikoli obecné posouzení bezpečnosti snímku.

Ručně přečtené příklady jsou NOT_EXECUTED: SY-model.PNG projde; RPI-09-model.png se vynechá; RPI-09.png blacklistu s další pomlčkou neodpovídá; SY-.png může projít, protože `.*` dovolí prázdnou část; přípona jpg nevyhovuje. Žádný z těchto příkladů nebyl použit pro souborový či knihovní test.

## Sekvenční pipeline a log

Pro každé vybrané jméno vznikne výstupní cesta s nahrazenou koncovou .png přes case-insensitive replace na .webp. Následuje sharp vstupní cesty, resize s `width: 1100` a `withoutEnlargement: true`, webp s `quality: 82` a await toFile. Další položku vlastní smyčka zadá až po dokončení předchozího await; neuzamyká přitom další proces nebo jiný skript používající stejný cíl.

Po dokončení položky log vypíše její zdrojové jméno, cestu relativní k web2, rozměry a `Math.round(info.size / 1024)` s textem kB. Jde o metadata vrácená knihovnou pro tuto položku. Není zde celkový manifest, checksum, důkaz vizuální kvality nebo konečný počet úspěšně schválených obrázků. Ze záznamu OK nelze odvodit práva, anonymizaci či nasazení webu.

## Chyby, dřívější výstupy a obsah médií

Skript nemá vlastní catch, retry, dry-run, transakci, rollback, file-existence guard ani závěrečný úklid. Pokud po hypoteticky dokončené první položce další převod selže, vlastní zdroj dřívější výstup neodstraní. Konkrétní failure exit kódy mimo explicitní prázdný výběr se nemapují v tomto těle. Deterministický výstupní název nenabízí vlastní verzování výsledků nebo zámek proti souběhu.

Vyloučení vstupu RPI-09 samo neodstraní stejnojmenný starší asset v cíli. Source komentář o zakrytí klíče a existující cesta souboru nejsou individuálním review jeho obsahu. Utilita neprovádí privacy/rights kontrolu ani aktivní anonymizaci. Obsah, skutečné adresáře obrázků a soukromé hodnoty prostředí se při tomto přezkumu neotevíraly; žádné nové médium se nepřebírá.

## Hranice dokumentace

Jedna funkční karta a jedna karta nevolatelného vstupu modulu mají vlastní ruční role. Nejsou dvěma funkcemi, názvy exportů ani výstupem AST. Osm datových deklarací je seskupeno pod vlastníkem modulu. Všechny příklady jsou source-only NOT_EXECUTED a knihovní deklarace nezakládají runtime nebo vizuální schválení konverze. Provozní přijetí předchozího NAS/Pi textového podkladu je samostatná evidence.
