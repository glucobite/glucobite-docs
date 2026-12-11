# Příprava veřejného vydání a předání dokumentace

[Rozcestník](../README.md) · [Platnost verzí](vydani.md) · [Vývoj](../vyvoj/README.md) · [Instalace](../instalace/README.md)

**Stav k 10. prosinci 2026:** zdrojový kód GlucoBite je ve dvou repozitářích na GitHubu: mobilní aplikace, server a dohledové centrum v repozitáři [glucobite/glucobite](https://github.com/glucobite/glucobite) pod licencí GNU AGPL-3.0-or-later, widget a ciferník pro hodinky Garmin v repozitáři [glucobite/glucobite-garmin](https://github.com/glucobite/glucobite-garmin) pod licencí GNU GPL-3.0-or-later. Tato technická dokumentace je pod licencí CC BY-SA 4.0 ([Práva a licence](../vyvoj/prava-a-licence.md)). Sestava 1.0.0 vyšla 8. prosince 2026 ([evidence vydání](vydani.md)); otevření repozitářů veřejnosti je samostatná událost a repozitáře jsou veřejné až od svého otevření. Stránka vznikla 22. října 2026 jako popis přípravy zveřejnění; oddíly níže zachovávají tehdejší plán jako datovanou historii a u každého uvádějí, co platí dnes. Aktuální verze součástí a meze jejich ověření jsou v [evidenci vydání](vydani.md). Zveřejnění kódu samo nedokládá klinické ověření aplikace, odborné schválení výpočtů ani dokončení této dokumentace.

## Co mělo vzniknout a co platí dnes

**Plán z 22. října 2026:** soukromý zdrojový repozitář má zůstat místem vývoje. Veřejné vydání má vznikat strojovým výběrem povolených cest s novou veřejnou historií; změny od přispěvatelů se mají vracet kontrolovaným importem. Monorepozitář hlavního systému, oddělený Garmin widget a samostatný web byly rozhodnutou organizační strukturou. Příprava zahrnovala návrh seznamu povolených souborů, ochrany citlivých oblastí, pravidel přispívání, bezpečnostních a podpůrných textů a návrhovou volbu licencí.

**Dnes:** veřejné repozitáře kódu vznikají exportem z vývojového repozitáře. Do každého jdou jen soubory, které pustí jeho seznam povolených cest v `tools/export/`, a výsledek prověří kontrola exportu; podrobnosti jsou v [referenci veřejného exportu](../reference/provoz/verejny-export-run9.md). Licence jsou určené: kód aplikace, serveru a dohledového centra GNU AGPL-3.0-or-later, widget a ciferník GNU GPL-3.0-or-later, návody a snímky v repozitáři kódu CC BY-SA 4.0 a popisy API (`backend/contracts/`) CC0 1.0 podle souboru `LICENSE-PLAN.md` repozitáře kódu, tato technická dokumentace CC BY-SA 4.0. Příspěvky do kódu se řídí souborem `CONTRIBUTING.md` repozitáře kódu. Veřejné repozitáře obsahují jen zdrojový kód; sestavené soubory aplikace ani hodinek se nezveřejňují a sestavují se podle návodů. Nejde o právní posouzení.

**Plán z 22. října 2026 k platformám:** ven je plánovaný Android. Složky dalších Flutter platforem samy nezakládají podporu iOS, macOS, Windows ani Linux klienta. Veřejný build má dostat vlastní odvozenou identitu a nastavitelnou adresu vlastního serveru. Přesná normalizace identity a její realizace zůstávaly úkolem implementace. Dnešní odvození ID aplikace z podpisového klíče popisuje [samostatná reference](../reference/mobile/id-aplikace-a-otisk.md).

## Alarmy: dnešní závislost a rozhodnuté pořadí

GlucoBite je doplňková aplikace. Současné závislosti konkrétního zdroje a přihlášení vysvětlují [upozornění](../uzivatel/upozorneni.md) a [výpadky](../provoz/vypadky.md). Samotné rozhodnutí o budoucí úpravě tyto závislosti neodstraňuje.

Rozhodnutí z 22. října je historickým plánem opravy brány serverového přihlášení v cyklu CGM a pravdivého popisu jejích omezení pro první veřejné vydání. Tehdejší údaje o APK 1.41.0+55 a pouze postaveném 1.42.0+56 již nejsou posledním doloženým stavem. Upřesnění k 5. listopadu 2026: přijatá chronologie run5/run6 uvádí majitelem hlášenou instalaci APK **1.42.0+56 dne 1. listopadu v 08:35** a sestavení **1.43.0+57 dne 3. listopadu ve 22:43**, po němž majitel hlásí instalaci **4. listopadu v 07:16**. Run6 podle projektových dokladů rozšiřuje telefonní alarmovou cestu o přímé čtení Dexcomu na pozadí; tuto část proto již nelze souhrnně označovat jen za budoucí plán. Samostatný zdrojový přezkum částí přihlášení a odkladu Dexcomu však není důkazem vydání APK, úplného průchodu alarmovou cestou ani funkčnosti všech podmínek na telefonu. Novější číslo ve zdrojové deklaraci nebo písemný plán samo nedokládá sestavení, nasazení či instalaci. Tyto události nejsou totéž co vydání Sestavy 1.0.0 ani otevření repozitářů veřejnosti. [Aktuální vydání a meze ověření](vydani.md) rozlišují zdrojové deklarace, sestavení, nasazení a hlášenou instalaci.

## Vlastní server a zkoušky

**Plán z 22. října 2026:** existoval návrh nové složky `deploy/` a tenkého vstupu v bashi s obsluhou v Pythonu uvnitř kontejneru. Návrh popisoval instalaci, diagnostiku, klíče, zálohy, aktualizace a obnovu. Pro první verzi instalátoru majitel tehdy nepožadoval automatický návrat na starší verzi; náprava měla být další opravné vydání a zachování zálohy před aktualizací bylo doporučením k potvrzení při realizaci.

**Dnes:** složka `deploy/` s pomocníkem `glucobite.py` je součástí veřejného kódu. Jeho příkazy včetně zálohy a aktualizace popisuje [reference pomocníka](../reference/provoz/deploy-glucobite.md), instalaci [první server](../instalace/prvni-server.md) a existující skripty [provozní příručka](../provoz/README.md). Ze starého řádku roadmapy „aktualizace s návratem“ ani z tohoto historického odstavce se současné chování příkazů neodvozuje.

**Historický plán z 22. října 2026:** cílové zkoušky měly postupně pokrýt WSL na PC, NAS Synology DS224+, domácí Linux a VPS a Raspberry Pi zůstávalo možností k ověření. Novější projektové záznamy samostatně popisují [pokus na Pi 3 B+ ze 4. listopadu](../instalace/raspberry-pi-a-usb-zalohy.md) a [pokus na Synology DS224+ z 5. listopadu](../instalace/synology-nas-zkouska.md). Mají vymezené prostředí a syntetická data; nejsou novým úplným ověřením všech instalačních větví. Starý plán sám nedokládá výsledky WSL, domácího Linuxu, VPS, staršího Androidu, hodinek přes Tailscale nebo obnovy na jiném stroji.

## Jak se obsah dostane na nový web

**Plán z 22. října 2026:** veřejný výběr dokumentace měl přejít do `docs-public/` a web jej měl převzít z konkrétního určeného vydání.

**Dnes:** dokumentace vzniká v `docs/dokumentace-v1/obsah/`. Publikační export dokumentace z ní vybírá stránky pro GitHub a web je přebírá z konkrétního commitu exportu jako sadu „dokumentace“ (`prevzeti-dokumentace.json` webu); na webu jsou v sekci Dokumentace. Pracovní evidence, zadání, skutečná zdravotní data a soukromé podklady se do výběru neberou. Zveřejnění medicínských karet a textů návrhu dávky má vlastní obsahové a odborné podmínky.

Webový projekt již obsahuje `prevzeti.json` a `scripts/prevzit-dokumentaci.mjs`. Zdroj skriptu čte určenou Git revizi, vybírá povolené cesty a zapisuje kopie s manifestem SHA-256 do webového projektu. Kontrolní manifest může zjistit pozdější změnu souborů. V této implementaci nejde o kryptografický podpis ani ověření podepsaného tagu. Provedená dokumentační práce skript nad žádným skutečným repozitářem nespustila.

Data sestav web přebírá podle `prevzeti.json` z repozitáře aplikace: `releases.json` a `compatibility.json` (schéma 2) a matici hodinek `docs/matice-hodinek-garmin.json`. Známé problémy bere z `ZNAME-PROBLEMY.md` dokumentace, ne ze samostatného souboru aplikace. Testy webu tato pravidla popisuje [reference testovacích pomocníků webu 2](../reference/web/web2-testy.md). Zástupná data náhledu nejsou skutečnou sestavou, přijetím dokumentace ani důkazem vyřešení známého problému. Převzetí celého nového webu a jeho kontroly pokračují v technické referenci.

Nový web používá Astro se Starlightem pro návody. Místní náhled dokumentace je vlastní kontrolní pomůcka, ne webové nasazení.

## Jaký důkaz chybí k označení hotovo

Vydání Sestavy 1.0.0 ani otevření repozitářů neoznačuje dokumentaci V 1 za hotovou. Pro takové označení je dál potřeba úplná závěrečná kontrola dokumentace, kontrola soukromí publikačního výběru, převzetí příslušných návodů a doložené instalační zkoušky. Souhlas s možností budoucího zveřejnění vybraných modelových vah není odbornou validací modelů ani povolením kopírovat pacientská data do dokumentace.

Časovou autoritou historických částí této stránky jsou tematická rozhodnutí majitele z 20.–22. října a tehdejší zdroj skriptu převzetí; dnešní stav licencí vychází z licenčních souborů repozitářů kódu a z rozhodnutí majitele z 25. listopadu 2026. Obecná nezměněná věta ve starší části roadmapy je nenahrazuje. Přesné pasáže, otisky a případné další rozpory zůstávají v oddělené pracovní časové ose.

[Přesný mechanismus převzetí](../technika/web-prevzeti-dokumentace.md) nyní popisují celých 11 definic a meze kontrolního manifestu.
