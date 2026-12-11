# Místní grafové prostředky reportu: příprava a ověření pinů

**Vlastník oblasti:** backend / správce sestavení reportu.  
**Stav ověření:** celý skript ručně přečten 6. listopadu 2026; source-only, `NOT_EXECUTED`. Shellový skript, síť, stahování ani kontrola skutečných JS souborů se neprovedly.

| Zdroj | SHA-256 celého přečteného souboru | Rozsah |
|---|---|---|
| `backend/scripts/vendor_report_assets.sh` | `82a1d87fed4b6571963307fbaf69ae215fa45c121eef045484129572e18bf1b8` | `1–67`, celý skript |

[Reference](../README.md) · [První server](../../instalace/prvni-server.md) · [Reportové API](../../api/operace/report_html.md) · [Grafy reportu](../backend/report-grafy.md)

Skript připravuje dvě pevně pojmenované JavaScriptové knihovny pro místní reportové prostředky v `backend/static/vendor`. Pokud existující neprázdný soubor odpovídá zadanému SHA-256, ponechá ho a přeskočí stahování. Jinak se pokusí získat náhradu z deklarovaného CDN URL, zkontrolovat ji a přesunout na cílové jméno. Instalační návod už obsahuje toto použití; zde je vlastní kontrakt modulu a jeho jediného pojmenovaného helperu.

**URL a otisky níže jsou deklarace přečtené z kódu.** Tato četba nepotvrzuje, že dnešní balíky skutečně přišly z těchto URL, jsou shodné s oficiálními distribučními artefakty nebo byly publikovány reportovým serverem. Ani dřívější shoda místního manifestu nenahrazuje samostatně doložené porovnání původu.

## Modul, prostředí a konfigurace

Jde o Bash kód: používá pole, `BASH_SOURCE`, parametrické expanze a `set -euo pipefail`. Vyžaduje odpovídající shell a programy volané ve zdroji: `dirname`, `pwd`, `mkdir`, `sha256sum`, `cut`, `curl`, `head`, `grep`, `rm`, `mv`, `openssl` a `wc`. Jejich instalace nebo konkrétní verze nebyly zjišťované. Nejsou zde parametry CLI pro výběr assetu, cíle, pinu, proxy nebo verze.

Konfigurace, vytvoření adresáře, smyčka i zprávy jsou přímo v těle skriptu; samostatný `main` nebo ochrana pro pasivní načtení zde nejsou. Při načtení přes `source` by se provedl stejný top-level kód včetně změny shellových voleb a případného `exit`; tento způsob se zde neprováděl.

`REPO` se vypočítá přechodem o dvě úrovně nad adresář `BASH_SOURCE[0]` a vypsáním `pwd` v příkazové substituci. Pro toto umístění je `DEST` cesta `backend/static/vendor` v kořeni aplikace. Hlavní pracovní adresář se příkazem `cd` této substituce nepřepíná; výstupní cíle jsou odvozené od skriptu. Před jakoukoli kontrolou assetů proběhne `mkdir -p` cílového adresáře, takže ani varianta s oběma shodnými soubory není čistě čtecím kontrolním příkazem.

Seznam `names` obsahuje dvě pevné položky ve tvaru `jméno|URL`. Smyčka vezme jméno před první svislou čárou a URL za poslední. Tvar položky samostatně nevaliduje. Pole v tomto snímku má správně uvedené dvě položky; nejde o rozhraní pro libovolný seznam předaný uživatelem.

### Chart.js

- Cílové jméno: `chart.umd.js`.
- Verze uvedená v URL: `4.4.0`.
- Deklarované URL: `https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.js`.
- Očekávaný SHA-256: `321e3a3fa98da4aaa957d10be57cbb514de0989eed8f9d726b5d05902cd01904`.

### Plugin anotací

- Cílové jméno: `chartjs-plugin-annotation.min.js`.
- Verze uvedená v URL: `3.0.1`.
- Deklarované URL: `https://cdn.jsdelivr.net/npm/chartjs-plugin-annotation@3.0.1/dist/chartjs-plugin-annotation.min.js`.
- Očekávaný SHA-256: `f010c3c42842c98381f34ffa5613a99abeea2391080f20cfcf1b1678f3c555fa`.

Jde o dvě JS knihovny, nikoli reporty nebo data účtu. Tyto řetězce se nepřenášejí na jinou knihovnu nebo jiné webové nasazení. Kód neověřuje licenci, podpis vydavatele nebo správnost JavaScriptového programu.

## Průchod pro jeden asset

1. Helper `pinned_sha256` poskytne očekávaný otisk pro odvozené jméno.
2. Pokud je cílový soubor neprázdný, pin není prázdný a výstup `sha256sum` zkrácený přes `cut` mu odpovídá, skript vypíše zprávu a pokračuje dalším assetem. V této větvi nestahuje, neopakuje HTML heuristiku a nevypisuje nově spočtené SRI.
3. Jinak zavolá `curl -fsSL` s URL a cílem `<jméno>.tmp` ve stejném adresáři. Ve zdroji není timeout, retry, jedinečné dočasné jméno nebo souběžný zámek.
4. Neprázdnost staženého dočasného souboru je povinná. Poté `head -c 200` a case-insensitive `grep` hledají text `<!doctype html`. Pozitivní nález je odmítnut. Jde o konkrétní textovou heuristiku, ne parser HTML, MIME kontrolu nebo úplné rozpoznání chyby CDN.
5. Vypočítá SHA-256 dočasného souboru. Pokud pin není prázdný a neshoduje se, soubor odmítne.
6. Teprve po těchto větvích zavolá `mv` z dočasného na finální jméno. Žádný obsah JS se neparsuje ani nevykonává.
7. Z finálního souboru zkusí vytvořit diagnostické SRI SHA-384, vypíše velikost a pokračuje další položkou.

Kontrola neprázdnosti, HTML markeru a neshodného pinu má vlastní zprávu, `rm -f` dočasného souboru a zamýšlené `exit 1`. Nejde o jediný možný neúspěšný návrat celého skriptu: chyba některého nástroje nebo samotného mazání může kvůli shellovému režimu ukončit běh dříve s jiným nenulovým stavem. Podmínky `if` a explicitní `||` se chovají odlišně od nechráněného příkazu; `set -e` není náhradou úklidu nebo transakce.

### Prázdný pin není odmítací větev

Pro obě současná jména existuje neprázdný pin. Helper však pro jiné jméno vrací prázdný text. Pokud by se pole rozšířilo o neznámé jméno bez doplnění helperu, přeskočení existujícího souboru by neprošlo, ale závěrečná kontrola shody pinu by se vypnula. Zůstala by neprázdnost a textová HTML heuristika. Skript tedy nemá obecnou záruku „neznámý asset se odmítne“; případnou změnu seznamu a pinů je nutné posuzovat společně.

## Chyby, částečný zápis a úklid

Chyba `curl` není obalená vlastním catch nebo trapem. Může ukončit běh ještě před explicitní kontrolou a mazáním, takže `<jméno>.tmp` může zůstat. Původní finální soubor se v této větvi nepřejmenovává, protože `mv` leží až za kontrolami. Žádný automatický návrat předchozího souboru nebo následná oprava dočasného souboru zde není.

Dvě položky se zpracovávají postupně. První již může být přeskočená nebo nahrazená, když druhá selže; celá dvojice se nevrací zpět. Pevná jména `.tmp` navíc neposkytují oddělení dvou současných běhů. Skript nevytváří zálohu finálního cíle, manifest přijaté dvojice ani potvrzení jeho budoucí obnovitelnosti.

Diagnostika SRI je až **po `mv`**. Pipeline `openssl dgst` a `openssl base64` má větev `|| echo '?'`; pokud tato náhrada uspěje, neúspěch výpočtu SRI sám neukončí běh. Zápis `2>/dev/null` se vztahuje jen k druhému příkazu pipeline. Zachycený text může při selhání obsahovat i předchozí částečný stdout, takže nejde o validovaný SRI kontrakt. Skript jej pouze vypisuje a nikam ho nezapisuje jako závazný registr.

Závěrečné zprávy uvádějí místní `/report/_assets/` a další sestavovací krok. Jsou to pouze výpisy po průchodu smyčkou. Skript sám nespouští Compose, nečte `.env`, nesestavuje aplikaci, nestartuje server a neověřuje obsluhu HTTP. Přítomnost závěrečné zprávy není důkaz nasazení nebo dostupnosti reportu.

<a id="symbol-077b9a46410b6063"></a>
## `pinned_sha256`

**ID:** `SYMBOL-077b9a46410b6063` · **Aktuální úplná definice:** `backend/scripts/vendor_report_assets.sh:32–38` · **Vlastní volající:** řádek `43` ve smyčce modulu.

**Rozhraní a vstup.** Bash funkce čte první poziční argument `$1`, kterým současný caller předává jméno vybrané ze dvou pevných položek. Nemá vlastní kontrolu počtu argumentů. V aktivním režimu `set -u` není chybějící `$1` ošetřený prázdnou náhradou; další argumenty tělo nepoužívá.

**Výstup a postup.** Pro dvě přesná jména vypíše přes `echo` odpovídající SHA-256 uvedené výše. Pro jiné jméno vypíše prázdný řádek. Caller zachytí stdout do `want` příkazovou substitucí; nezíská strukturovaný objekt ani zvláštní chybu „pin nenalezen“. Funkce neprovádí žádné hashování, síť ani čtení souboru a nemá vlastní nenulovou návratovou větev pro neznámé jméno.

**Chyby, účinky a životní cyklus.** Jediným vlastním výstupním účinkem je stdout. Není zde cache, změna prostředí nebo úklid. Chyba shellové expanze či samotného `echo` není zachycená. Funkci definuje top-level skript před smyčkou; v tomto přezkumu se nevolala.

**Ruční příklad — `NOT_EXECUTED`.** Deklarovaná větev pro `chart.umd.js` požaduje vrácení zapsaného pinu začínajícího `321e3a3f…`; to není výsledek kontroly souboru. Pro jiné jméno větev deklaruje prázdný výstup, nikoli chybový stav nebo stažení.

<a id="symbol-65237196b66b8c25"></a>
## Soubor třetí strany `backend/static/vendor/chart.umd.js`

**ID:** `SYMBOL-65237196b66b8c25` · **Role:** identita souboru třetí strany, nikoli vlastní kód aplikace.

Zmrazený lexikální inventář vybral z tohoto minifikovaného souboru jediné jméno funkce `_t` se signaturou `function _t(t)`. Na HEAD je tato definice v souboru právě jednou (ř. 13). Identita se vede jen na úrovni souboru; kód knihovny se nerozebírá a jeho chování se nepopisuje.

| Údaj | Hodnota |
|---|---|
| Knihovna a verze | Chart.js `4.4.0` podle hlavičky souboru; licence MIT, (c) 2023 Chart.js Contributors |
| Deklarovaný původ | `https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.js` (skript výše a seznam `_CHART_LIBS` v `backend/routers/report_html.py`) |
| SHA-256 na HEAD | `321e3a3fa98da4aaa957d10be57cbb514de0989eed8f9d726b5d05902cd01904`, shodný s pinem skriptu výše |
| Velikost | `204948` bajtů, 14 řádků |
| Evidence licence | `backend/static/vendor/LICENSE-VENDOR.md` |
| Git | soubor je v repozitáři aplikace |

**Kdo ho načítá.** `backend/routers/report_html.py` ho vede v `_CHART_LIBS`. Když soubor v `backend/static/vendor` existuje, `_chart_lib_script_tags` vloží do HTML reportu skript s cestou `/report/_assets/chart.umd.js` a soubor vydá endpoint `/report/_assets/{filename}`, který přijme jen jména ze seznamu. Jinak report odkazuje na CDN URL. `missing_vendor_assets`, volané při startu backendu, chybějící soubor ohlásí.

**Meze.** Shoda SHA se zapsaným pinem nedokazuje shodu s oficiálním vydáním ani bezchybnost knihovny. Soubor se nespouštěl ani nerenderoval.

## Identita modulu a platnost zdrojového snímku

Soukromý katalog navazuje na jedinou existující symbolovou identitu. Samostatné kanonické ID shellového modulu v tomto vybraném inventáři nebylo; celý modul je popsaný jako rozsah konkrétního zdrojového souboru, nikoli jako nová funkce nebo vymyšlený `LOCAL` klíč.

Historický lexikální inventář u helperu uvádí `32–45`. Aktuální úplná definice končí na `38`; řádky `40–45` už patří smyčce a jejímu calleru. Původní metadata se nepřepisují. Současné ID se zachovává s přesným souborem, názvem, počátečním řádkem a vlastní četbou úplné definice i calleru. Celý přečtený soubor se shoduje s uloženým deskriptorem `82a1d87…`, `3244` bajtů a `67` řádků. Deskriptor má `captured_at` z 23. října 2026 a název snímku `SNAPSHOT-2026-10-24-REMAINING-DELTA-REVIEWED`; tyto dva údaje se nezaměňují.

Přesná samostatná vazba prvního historického per-ID RAW capture na tento souborový otisk není tímto podkladem doložená. Nejde o nový canonical alias, obnovu celé historické významové kontroly nebo schválení obsahu dnešních JS balíků. Kontrakt popisuje přečtený současný skript. Všechny příklady a větve zůstávají `NOT_EXECUTED`; neproběhl shell, `curl`, hashování assetů, síť, čtení binárních souborů ani render.
