# Místní CI informačního webu

[Reference](../README.md) · [Platnost vydání](../../zmeny/vydani.md)

Vlastník oblasti: správce webu. Tato kapitola popisuje aktuální zdroj obalu PowerShell a shellového postupu. Archivace, Docker, npm, testy, sestavení ani nasazení při této revizi neběžely.

## Dva samostatné vstupy

PowerShell obal `scripts/ci-lokalne.ps1` se používá z kořene projektu informačního webu. Bez přepínače `-Pracovni` zabalí požadovaný Git ref, výchozí `HEAD`, pomocí `git archive`. S `-Pracovni` sestaví seznam sledovaných a nových neignorovaných souborů, ponechá existující soubory a zabalí jejich současný obsah. Tato druhá cesta není atomický Git snímek ani publikační kontrola obsahu.

Obal vytváří `.ci/commit.tar` a datovaný log v `.ci/`. Výchozí obraz je textový tag `node:24.15.0-bookworm`, nikoli neměnný digest. Před spuštěním ověřuje dostupnost Docker serveru. Kontejner má pevné jméno `glucobite-web-ci`, používá uživatele node a po doběhnutí se odstraní. Archiv i současný shellový skript jsou připojené pouze pro čtení; pracovní kopie a závislosti vznikají uvnitř kontejneru. Pevné jméno kontejneru a společný `commit.tar` nemají vlastní zámek pro dva souběžné běhy.

**Testovaný archiv a použitý CI skript mohou pocházet z různých revizí.** Obal vždy připojí shellový skript ze své současné složky, i když archivuje starší commit. Při vyhodnocení výsledku proto musí být doložený ref nebo pracovní výběr, skutečný shellový skript a obraz. Pouhé označení HEAD tyto tři identity nenahrazuje.

## Co provádí shell v kontejneru

Skript používá `set -eu` a dvě pevné pracovní složky `/home/node/work` a `/home/node/work/web2`. Vypíná vyjmenovanou telemetrii a nastavuje CI. Každou instalaci závislostí nyní volá přes `npx -y npm@10.9.2 ci`. Audit, testy a sestavení ale dále volají běžné `npm` prostředí, takže tím není připnutý každý npm příkaz. Přesný požadavek balíčku a případné získání do cache vysvětluje [dokumentace npm exec](https://docs.npmjs.com/cli/v10/commands/npm-exec/). Samotné číslo v komentáři neprokazuje aktuální verzi poskytovatele Cloudflare nebo funkční reprodukci jeho sestavení.

Hlavní web postupně instaluje závislosti, provede audit s mezí high, testy, sestavení s vypnutým formulářem, sestavení se zapnutým formulářem a veřejným testovacím klíčem Turnstile a nakonec Wrangler dry-run. Web2 má instalaci, stejný audit, testy, běžné sestavení, dvě očekávaně neúspěšné produkční kontroly a dry-run. Žádný z těchto příkazů zde nebyl spuštěn.

Obě očekávaně neúspěšné kontroly přijímají libovolný nenulový návrat: nekontrolují, že příčinou bylo právě neschválení obsahu. Neočekávaný úspěch ukončí shell s chybou. Úspěšný konec celé posloupnosti vypíše souhrnný text; sám neověřuje doručený web, formulář ani produkční nasazení.

Na revizi webu `9a19500` (změna z 1. 12. 2026) má web2 jen jednu očekávaně neúspěšnou kontrolu: produkční kontrola-dist nad výstupem náhledu. Po dry-runu následuje produkční sestavení `npm run build:produkce`, které musí projít; podle komentáře pojistka nevyplněného ID databáze fóra tady jen varuje. Skript se nespouštěl.

Obal uloží výstup kontejneru do logu, pokusí se odstranit archiv a podle výsledného kódu vypíše souhrn. Chybové stavy neznámého ref, archivace nebo nedostupného Dockeru používají kód 2, neúspěšný CI běh kód 1 a úspěšná větev kód 0. Nejde o zde ověřený běh na čisté sestavě.

## Konfigurace závislostí

Oba samostatné projekty mají nyní `overrides` s klíčem `undici@7.29.1` a hodnotou `7.30.1`. Klíč zúžený verzí je součástí [pravidel npm overrides](https://docs.npmjs.com/cli/v10/configuring-npm/package-json/#overrides). Není to plošný požadavek všech hlavních verzí undici. Locky mají 318 a412záznamů včetně kořenů; v posouzené další změně zůstávají názvy, verze, resolved a integrity balíčků stejné, mění se metadata dev a libc. Zdrojová shoda není instalace, audit bezpečnosti ani potvrzení stejného dist.

## Jednotlivé vlastní definice

<a id="symbol-04efef38bf31c1dd"></a>
### krok

`SYMBOL-04efef38bf31c1dd` · Web-GlucoBite/scripts/ci-lokalne.sh · skutečná deklarace ř. 8

```sh
krok()
```

**Účel:** Oddělí názvem další krok místního webového CI ve výpisu.

**Vstupy:** První poziční argument shellové funkce $1 jako název; další argumenty funkce nepoužije.

**Výsledek:** Textový oddělovač na stdout; návratový status přebírá od printf.

**Postup:** Jediné printf vypíše nový řádek, pevné oddělovací znaky a první argument přes formát %s.

**Účinky:** Pouze standardní výstup; samo nespouští npm, síť, Docker ani test.

**Chyby a meze:** Shell používá set -eu; nepředaný $1 proto může selhat. Chybu zápisu stdout zpracuje shell podle svých pravidel, nikoli vlastní catch.

**Vazby:** Hlavní tělo ci-lokalne.sh před každým install/audit/test/build/dry-run krokem obou projektů.

**Čas a souběh:** Synchronní; nemá hodiny, stav, cache ani account hranici. Následný název kroku není jeho úspěšný výsledek.


<a id="symbol-c281822fdcda8306"></a>
### Konec

`SYMBOL-c281822fdcda8306` · Web-GlucoBite/scripts/ci-lokalne.ps1 · skutečná deklarace ř. 33

```powershell
function Konec([string]$text, [int]$kod)
```

**Účel:** Vypíše souhrn místního CI a ukončí celý PowerShell postup požadovaným kódem.

**Vstupy:** text je stavová věta, kod celočíselný exit status; Ref a log čte z okolního scope skriptu.

**Výsledek:** Ohraničený souhrn na hostitelskou konzoli a exit kod; nejde o návrat samotné funkce.

**Postup:** Postupně vypíše rámeček, označení skriptu a ref, předaný text a cestu logu, potom exit.

**Účinky:** Píše do konzole a ukončuje hostitelský skript; sám log nevytváří ani neprovádí Docker/Git.

**Chyby a meze:** Vstup se nevaliduje jako důkaz úspěchu. Volá se i při chybném ref/tar/Docker nebo výsledku kontejneru; časná větev může ukazovat cestu logu, který ještě nevznikl.

**Vazby:** Archivace pracovní kopie či commitu, kontrola Dockeru a závěrečné vyhodnocení docker run v témže skriptu.

**Čas a souběh:** Synchronní; používá dříve sestavené jméno logu a aktuální hodnotu Ref. Neověřuje souběh jiného běhu ani produkční nasazení.


<a id="symbol-6364782f62685cd9"></a>
### entry.@Where-Object:1

`SYMBOL-6364782f62685cd9` · Web-GlucoBite/scripts/ci-lokalne.ps1 · skutečná deklarace ř. 51

```powershell
{ Test-Path -LiteralPath $_ -PathType Leaf }
```

**Účel:** Ponechá v seznamu pracovní archivace jen názvy, které právě označují existující soubor.

**Vstupy:** $_ je každá cesta z git ls-files --cached --others --exclude-standard v aktuálním webovém kořeni.

**Výsledek:** Bool z Test-Path -LiteralPath $_ -PathType Leaf; Where-Object propustí pravdivé položky.

**Postup:** Pro každou položku ověří její doslovnou cestu a typ Leaf. Nečte ani neanalyzuje obsah.

**Účinky:** Jen čtení existence/typu cesty; okolní větev potom vytváří seznam a tar.

**Chyby a meze:** Není to kontrola tajemství, licencí, obsahu ani symlinkového cíle. Již sledované soubory mohou být v seznamu i tehdy, když by je nové ignore pravidlo jinak skrylo.

**Vazby:** Pouze větev Pracovni v ci-lokalne.ps1 před WriteAllLines a tar -T; běžná větev git archive tento callback nepoužívá.

**Čas a souběh:** Posuzuje existenci v okamžiku každého volání; pozdější tar není součástí stejného atomického snapshotu.
