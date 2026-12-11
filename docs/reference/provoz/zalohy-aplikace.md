# Reference aplikační zálohy

[Reference](../README.md) · [Zálohy](../../provoz/zalohy.md) · [Stavy jedné sady](../../provoz/aplikacni-zaloha.md)

Vlastník: provozní správce. Platnost podle [matice vydání](../../zmeny/vydani.md). Pět shellových funkcí a dvanáct hlavních logických úseků. [Rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-provozni-delta-20261023) zahrnuje celý původní skript na syntetických datech a nové větve metriky; skutečná záloha ani obnova neproběhly.

## Modul `scripts/backup.sh`

<a id="symbol-aa08e1163a5bc2a2"></a>
### `main.nastaveni`

**ID:** `SYMBOL-aa08e1163a5bc2a2` · **Umístění:** `scripts/backup.sh:11`

```bash
set -euo pipefail; BASE, DATE, DOW, DOM, LOG
```

Nastaví chybový režim, cíle a kalendářní razítko aplikační zálohy.

**Vstupy, výsledek, účinky a meze:** Implicitní vstupy jsou prostředí GB_BACKUP_BASE/GB_BACKUP_LOG a místní systémové hodiny. DATE má přesnost sekundy, DOW rozhodne neděli a DOM první den měsíce; časová zóna se zde nepřepíná na UTC. Bash -euo pipefail ukončuje nechráněné chyby a chyby uvnitř pipeline podle pravidel shellu. Hned potom `umask 077` (R9-2, od 10. 11. 2026) zajistí, že soubory zálohy vznikají jen pro vlastníka, ať má cron nebo nasazovací relace jakoukoli výchozí masku. Nemá vlastní zámek ani unikátní ID nezávislé na sekundě; testovat souběh tímto ověřením nelze.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-0714a21a0664ce33"></a>
### `log`

**ID:** `SYMBOL-0714a21a0664ce33` · **Umístění:** `scripts/backup.sh:32`

```bash
log() # $1: text
```

Zapíše poznámku o průběhu tak, aby samotné selhání logování nezastavilo zálohu.

**Vstupy, výsledek, účinky a meze:** Připojí místní datum/čas a první argument. Je-li LOG zapisovatelný, použije echo přes tee -a; při neúspěchu zopakuje výstup přes echo. Jinak tiskne pouze na stdout. Vždy return 0. Soubor sám nezakládá, další argumenty ignoruje. Volají všechny fáze; nepředstavuje trvalý důkaz, pokud log nelze zapsat.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-34335d7080a057c2"></a>
### `main.priprava_sady`

**ID:** `SYMBOL-34335d7080a057c2` · **Umístění:** `scripts/backup.sh:43`

```bash
mkdir daily weekly monthly; DBFILE UPFILE MRFILE LEDFILE NFFILE DONEFILE
```

Připraví adresáře a společná jména archivů jedné sady.

**Vstupy, výsledek, účinky a meze:** Při nezapisovatelném LOG vytiskne upozornění, pak mkdir -p ve třech větvích BASE. Jména pro DB, uploady, modely, deník a potravinovou metriku používají stejné DATE; .done je samostatný soubor. Chyba mkdir je nechráněná. Nastavení nešifruje archivy, nezálohuje klíče a neověřuje volné místo před dumpem.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-ea56960ca68fd49f"></a>
### `_uklid_part`

**ID:** `SYMBOL-ea56960ca68fd49f` · **Umístění:** `scripts/backup.sh:78`

```bash
_uklid_part()
```

Odstraní nedokončené soubory s razítkem právě končícího běhu.

**Vstupy, výsledek, účinky a meze:** Implicitně BASE a jména sady; rm -f vyjmenuje .part v daily/weekly/monthly a denní nedokončenou .done. Chyby potlačí přes ||true. Nesmaže hotové archivy ani starou potvrzenku, takže neúspěšný běh může zanechat hotový DB dump bez dokončené sady. Volá EXIT trap nebo složený trap po vytvoření kopie deníku.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-045264d7916c4d74"></a>
### `main.ukonceni_a_stare_casti`

**ID:** `SYMBOL-045264d7916c4d74` · **Umístění:** `scripts/backup.sh:87`

```bash
trap EXIT; trap INT TERM HUP; find -mmin +360
```

Zapojí úklid při ukončení a odstraní staré pozůstatky nedopsaných souborů.

**Vstupy, výsledek, účinky a meze:** EXIT volá _uklid_part; INT/TERM/HUP provedou exit 1. SIGKILL ani výpadek napájení obsluhu nespustí. Před dumpem find prohledá jen první úroveň tří větví, soubory *.part a stáří -mmin +360, poté maže. Selhání této údržby se ignoruje. Nemá vlastnictví běhu uvnitř starého jména ani zámek; časová podmínka není doklad, že jiný běh už nepracuje.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-6a8e9480b1c64567"></a>
### `_kopie_part`

**ID:** `SYMBOL-6a8e9480b1c64567` · **Umístění:** `scripts/backup.sh:98`

```bash
_kopie_part() # $1: source, $2: destination
```

Zkopíruje hotový archiv do týdenní či měsíční větve přes dočasné jméno.

**Vstupy, výsledek, účinky a meze:** cp zdroj do cíl.part a následně mv -f do cíle. V normálním volání pod set-e neúspěch zastaví skript; žádná vlastní validace kopie, checksum nebo retry. Soubory již byly prověřeny při denní tvorbě. Používá větev kalendářních kopií, po které teprve vzniká heartbeat.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-b8f00eb67d74c258"></a>
### `_sonda_kontejneru`

**ID:** `SYMBOL-b8f00eb67d74c258` · **Umístění:** `scripts/backup.sh:122`

<a id="symbol-2f44b2b328c5be67"></a>
**Inventární identita:** `SYMBOL-2f44b2b328c5be67` označuje tutéž funkci `_sonda_kontejneru` (ř. 122–133). Zmrazený lexikální inventář ji vedl jako `_kopie_part._sonda_kontejneru` s rozsahem 122–129; předpona je jméno dřívější funkce téhož skriptu (lexikální artefakt inventáře), nikoli obalující funkce. Na HEAD je funkce definovaná na nejvyšší úrovni skriptu a její význam popisuje tato karta.

```bash
_sonda_kontejneru() # $1: -f|-d, $2: container path, $3: label, $4?: divne_jen_varovani
```

Rozliší existenci volitelného souboru či adresáře od chyby přístupu ke kontejneru.

**Vstupy, výsledek, účinky a meze:** docker exec spustí sh: nejprve vyžaduje /app/data jako adresář, potom požadovaný typ označí ANO, existující jiný typ DIVNE, jinak NE. Funkce přijme návrat 0 a přesné ANO/NE. Při volitelném čtvrtém argumentu divne_jen_varovani přijme také přesné DIVNE a vrátí ho v globální SONDA; tuto možnost používá pouze metrika potravin. Bez argumentu je DIVNE fatální, stejně jako nenulový návrat, prázdno a nečekaný výstup i u metriky. Ostatní kombinace loguje a exit 1. Volají modely, deník i metrika potravin. Absence je odlišná od neznámého stavu; chyba sondy metriky je také fatální.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-bcc3d3c51046dcb6"></a>
### `main.dump_databaze`

**ID:** `SYMBOL-bcc3d3c51046dcb6` · **Umístění:** `scripts/backup.sh:136`

```bash
docker exec pg_dump | gzip > DBFILE.part; integrity; mv
```

Vytvoří a prověří komprimovaný logický dump databáze.

**Vstupy, výsledek, účinky a meze:** Pevné kontejnery/jméno DB a role glucobite; žádný klientský účet z aplikace. Pipefail vyžaduje úspěch pg_dump i gzip. Následuje gzip -t, velikost komprimovaného souboru >=1000B a hledání dokončovacího textu v posledních 4096 rozbalených bajtech. Používá grep -c, aby předčasný konec nevyvolal SIGPIPE. Přejmenuje až po kontrolách, jinak exit 1. Validace neprovádí SQL restore ani porovnání všech záznamů.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-2e05a0970bfefb12"></a>
### `main.uploady`

**ID:** `SYMBOL-2e05a0970bfefb12` · **Umístění:** `scripts/backup.sh:160`

```bash
docker exec tar -czf - -C /app/data uploads
```

Zabalí povinné přílohy uložené mimo databázi.

**Vstupy, výsledek, účinky a meze:** Tar stream z běžícího aplikačního kontejneru uloží do UPFILE.part, ověří gzip a přejmenuje. Jakýkoli neúspěšný tar či gzip zastaví sadu. Čte živé soubory po DB dumpu; není společný transakční okamžik. Fotografie/šifrované bloby jsou soubory, klíče tento krok nepřidává.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-da210222f63cc37a"></a>
### `main.modelovy_registr`

**ID:** `SYMBOL-da210222f63cc37a` · **Umístění:** `scripts/backup.sh:178`

```bash
_sonda_kontejneru -d model-registry; tar
```

Přidá artefakty modelů, pokud je jejich adresář skutečně přítomen.

**Vstupy, výsledek, účinky a meze:** Sonda NE znamená legitimní přeskočení a log; ANO spustí tar, gzip -t a přejmenování. Chyba sondy, taru nebo gzip zastaví celou denní sadu. Obsah může být mimo Git/image, proto je samostatný. Tento krok neověřuje platnost modelových manifestů ani použitelnost modelu po obnově.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-78361f464ff6d1df"></a>
### `_uklid_ledtmp`

**ID:** `SYMBOL-78361f464ff6d1df` · **Umístění:** `scripts/backup.sh:226`

<a id="symbol-32b53e3f9548d345"></a>
**Inventární identita:** `SYMBOL-32b53e3f9548d345` označuje tutéž funkci `_uklid_ledtmp` (ř. 226). Zmrazený lexikální inventář ji vedl jako `_kopie_part._uklid_ledtmp` s rozsahem 226–362; předpona je jméno dřívější funkce téhož skriptu (lexikální artefakt inventáře), nikoli obalující funkce. Na HEAD je funkce definovaná uvnitř větve `if` nejvyšší úrovně (ř. 224–248), nikoli uvnitř funkce, a její význam popisuje tato karta.

```bash
_uklid_ledtmp()
```

Uklidí dočasný adresář s kopií deníku odvolání.

**Vstupy, výsledek, účinky a meze:** Funkce vzniká až ve větvi existujícího deníku. Rekurzivně odstraní globální LEDTMP vytvořené mktemp pod daily; chyby potlačí. Volá se po úspěšném zabalení i z upraveného EXIT trapu spolu s _uklid_part. Netýká se živého kontejnerového deníku. V testovacím nosiči každý cíl kontroloval samostatný souborový adaptér.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-0a0ca590815a0d96"></a>
### `main.denik_odvolani`

**ID:** `SYMBOL-0a0ca590815a0d96` · **Umístění:** `scripts/backup.sh:223`

```bash
probe ledger; copy; trim incomplete line; tar
```

Zálohuje kopii deníku odvolání souhlasů odděleně od uploadů.

**Vstupy, výsledek, účinky a meze:** Při ANO vytvoří unikátní dočasný adresář pod daily, přepojí EXIT trap a docker cat zkopíruje živý jsonl. Neprázdný soubor bez koncového LF zkrátí o poslední řádek pomocí sed. Poté balí místní kopii do tar.gz, ověří gzip a přejmenuje. NE je přeskočení, neúspěšná sonda/kopie/tar/gzip ukončuje sadu. JSON jednotlivých řádků neparsuje. Zachovaný prefix neobsahuje právě nedopsanou událost; obnova musí chránit pozdější odvolání.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-269082e9331f6fc0"></a>
### `main.nenalezene_potraviny`

**ID:** `SYMBOL-269082e9331f6fc0` · **Umístění:** `scripts/backup.sh:264`

```bash
probe food_not_found.json; docker cat | gzip; gzip -t
```

Přidá uložený agregát nenalezených potravin k denní záloze.

**Vstupy, výsledek, účinky a meze:** SONDA=NE přeskočí. DIVNE s povoleným čtvrtým argumentem vypíše varování o nesprávném typu cesty a pokračuje bez metriky; nevytvoří její archiv ani řádek .done. ANO čte diskový JSON z kontejneru, gzipuje do .part, testuje gzip a přejmenuje. Chyba cat/gzip v podmínce znamená odstranění .part, varování a pokračování. Chyba sondy nebo následného mv je naopak fatální. Nevaliduje JSON, nevyvolává flush paměťových počítadel služby. Aktuální kopie na NAS může tento archiv vybrat, pokud jej uvádí zvolená denní .done a zdrojový soubor existuje. Uvedený, ale chybějící soubor a neúspěch samotného přenosu jsou varováním; společný kapacitní preflight naopak může zastavit celý běh. Podrobnosti následné cesty jsou v [pravidlech kopie na NAS](../../provoz/zalohy.md#kopie-na-nas). Samotné vytvoření tohoto denního archivu neprokazuje jeho přenos. Jde o provozní metriku, nikoli DB dump.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-502e6c460a641265"></a>
### `main.znacka_uplne_sady`

**ID:** `SYMBOL-502e6c460a641265` · **Umístění:** `scripts/backup.sh:288`

```bash
printf artifact-name size > DONEFILE.part; mv
```

Označí dokončení denní sady seznamem skutečně vzniklých archivů.

**Vstupy, výsledek, účinky a meze:** Vypíše DB a uploady povinně, model/deník/metriku při existenci jejich finálního souboru. Každý řádek má jméno a velikost v bajtech; není zde SHA ani podpis. Zapíše .part a přejmenuje na .done před kalendářními kopiemi a rotací. Značka neprokazuje úspěch následných kroků ani obnovitelnost. Čte ji NAS výběr; nepředává všechny volitelné části automaticky.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-3971f9a7275e0c8e"></a>
### `main.tydenni_mesicni_kopie`

**ID:** `SYMBOL-3971f9a7275e0c8e` · **Umístění:** `scripts/backup.sh:299`

```bash
if DOW=7; if DOM=01; _kopie_part
```

Uloží vybranou denní sadu do dlouhodobějších kalendářních větví.

**Vstupy, výsledek, účinky a meze:** Neděle vytváří weekly, první den měsíce monthly; mohou nastat současně. DB a uploady kopíruje vždy, další tři archivy pokud existují. .done nekopíruje. Chyba cp/mv zastaví další postup, ale již hotová denní .done zůstává. Nejde o druhé nezávislé úložiště; obě větve leží pod BASE.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-c9afff13acff7353"></a>
### `main.rotace`

**ID:** `SYMBOL-c9afff13acff7353` · **Umístění:** `scripts/backup.sh:318`

```bash
ls -t pattern | tail -n +31/+13 | xargs -r rm -f || true
```

Omezuje počet souborů jednotlivých zálohových vzorů.

**Vstupy, výsledek, účinky a meze:** Daily ponechává nejnovějších 30 podle mtime, weekly/monthly12. Každý archivní vzor rotuje odděleně, denní .done také samostatně; tři kalendářní větve mohou mít odlišnou úplnost. Každá pipeline má ||true, a proto chybu ls/tail/xargs/rm nepředá jako selhání běhu. Doložené umělé selhání mazání ponechalo 32DBarchivů a přesto se zapsal heartbeat. Retenční limit není při chybě garantovaný.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).

<a id="symbol-ae738b6a35b89ac2"></a>
### `main.heartbeat`

**ID:** `SYMBOL-ae738b6a35b89ac2` · **Umístění:** `scripts/backup.sh:362`

```bash
if writable STATUS_FILE; printf finished_at and sizes
```

Zapíše potvrzení o dosažení konce zálohovacího postupu pro dohled.

**Vstupy, výsledek, účinky a meze:** Pouze existující zapisovatelný STATUS_FILE; default lze změnit GB_BACKUP_STATUS. Přímý printf přepíše JSON s finished_at UTC a db_bytes/uploads_bytes/model_registry_bytes; chybějící model má 0. Velikosti deníku ani metriky neobsahuje. Neatomický zápis může selhat, loguje a nezneplatňuje sadu. Neexistující soubor nevytvoří. Na konci log Hotovo; úspěch není restoretest ani důkaz splněné retence.

**Souvislosti:** [Rozsah záloh](../../provoz/zalohy.md), [průběh a selhání sady](../../provoz/aplikacni-zaloha.md), [obnova](../../provoz/obnova.md).
