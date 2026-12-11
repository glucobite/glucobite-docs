# Jak se orientovat v připravovaném webu 2

[Uživatelská příručka](README.md) · [Dosavadní informační web](informacni-web.md) · [Vydání a známé problémy](vydani-web2.md) · [Technické souvislosti](../technika/web2-navigace.md)

Web 2 je připravovaný informační web s náhledem za zámkem. Návod popisuje kód webu na revizi `8d61f7d` (25. 11. 2026), horní nabídku podle revize `acd4e90` z 1. 12. 2026, a je ověřený jen čtením kódu; skutečný průchod prohlížečem a telefonem čeká. Není to přihlášení ke zdravotnímu účtu v telefonu ani potvrzení, že se nová struktura již používá na veřejné doméně.

## Vyberte si svůj cíl

1. Na počítači otevřete příslušnou skupinu horní nabídky. Na menším displeji nejprve otevřete **Menu** a potom skupinu.
2. Vyberte stránku nebo pojmenovanou kapitolu podle následující tabulky.
3. Zkontrolujte titulek otevřené stránky. Odkaz z nabídky může vést přímo do její kapitoly.
4. Pro návrat na úvod použijte **Domů** nebo logo. Pro předchozí navštívenou stránku použijte obvyklý návrat prohlížeče.

| Nabídka | K čemu slouží |
|---|---|
| **O aplikaci** | Jak GlucoBite funguje, co všechno umí, podporovaná zařízení, kolik to stojí, na co se spolehnout, rodiče, lékaři a vysvětlení výpočtů |
| **Nový uživatel** | Mapa cesty, pět kroků zprovoznění, Nastavuji to někomu blízkému a slovníček |
| **Stávající uživatel** | Návod k aplikaci, vydání, známé problémy, kompatibilita, aktualizace, zálohy, každý den, řešení potíží, kontrola serveru, výpadek proudu a restart, údržba serveru a darování dat |
| **O projektu** | Příběh, vývoj, nápady, podcast, možnost pomoci projektu, licence, AI modely, vývojáři a dokumentace |
| **Pomoc** | Kde hledat pomoc: návody, časté otázky, hlášení chyby, komunita a kontakt |
| **Fórum** | Otázky a rady mezi uživateli |

Zvýraznění ukazuje skupinu otevřené stránky, nikoli dokončení předchozí práce. Cenu a čas najdete v O aplikaci pod **Kolik to stojí**; položka vede do kapitoly na stránce **Jak GlucoBite funguje a co obnáší**. Položky **Je váš server v pořádku?**, **Výpadek proudu a restart** a **Údržba serveru** najdete ve Stávající uživatel. **Řešení potíží** je jen tam; v Nový uživatel je místo něj **Nastavuji to někomu blízkému** pro toho, kdo GlucoBite zprovozňuje rodiči, partnerovi nebo babičce. Samostatná stránka Je to pro mě už není. Další cíle najdete také v patičce. Hledání má vlastní odkaz nebo okno podle typu stránky.

Výběr odkazu má menu zavřít. Kliknutí mimo nabídku a Escape mají zavřít otevřenou nabídku; Escape se pokusí vrátit zaměření na její nadpis. Při vypnutém skriptu lze použít nativní rozbalení přes nadpis. Skutečná klávesnice, dotyk a čtečka zatím čekají na průchod; návod tím neslibuje stejný fokus ve všech prohlížečích.

## Když začínáte

Na úvodu je část **Je to pro vás? Ve 30 vteřinách**: kdy se GlucoBite hodí, kdy zatím ne, kdy jen částečně a co to není. Pod ní zvolte **Hodí se mi: kde začít** (seznam, co si připravit, v Návodech), nebo **Podrobnější odpověď**. Ta vede na **Jak GlucoBite funguje a co obnáší** s kapitolami **Kolik to stojí a kolik času to zabere** a **Na co se můžete spolehnout a co zůstává na vás**, včetně výpadku serveru a internetu. Zda máte vhodná zařízení, ověříte na **Podporovaná zařízení**. [Dřívější rozhodovací stránka](../technika/web2-obsah037.md).

Návody zprovoznění mají pořadí **Vlastní server → Sestavení aplikace → První spuštění → Widget a ciferník na hodinky → Upozornění a zkouška**. Čísla se odvozují z dostupných kroků; v nabídce proto mohou být souvislá i při zobrazení jen části návodů. Horní ukazatel popisuje aktuální krok, spodní karta další cíl a návrat. Barva předchozího dílku nepotvrzuje vaši instalaci ani uložené splnění. Náhled ukazuje také návrhy; označení **Připravuji** či **Návrh** není hotový návod ke konkrétnímu vydání.

## Když už aplikaci používáte

Otevřete skupinu **Stávající uživatel** a v ní **Přehled** (`/pouzivam`) nebo přímo některou položku. Vyberte vydání, známé problémy, aktualizaci, obnovu či řešení potíží. Zobrazená ukázková verze není automaticky verze vašeho telefonu. Postup porovnejte s [doloženým vydáním](../zmeny/vydani.md).

Když potřebujete pomoc, zvolte **Pomoc**. Jestli naopak chcete pomoci projektu, otevřete **O projektu → Chcete pomoct?**. Samotné otevření kontaktního odkazu nebo GitHubu neodesílá hlášení.

## Jak číst dlouhou stránku

**V kostce** shrnuje obsah a může nabídnout kapitoly stejné stránky; dnes ji má stránka o hodinkách Garmin. U přehledu funkcí má každá oblast krátkou ukázku; podrobnosti i to, co aplikace neumí, jsou na stránce **Co všechno aplikace umí**. Rozbalovací otázky, například na Podporovaných zařízeních, otevřete jejich nadpisem. Rozbalení zůstává na stránce a nic nenastavuje v telefonu.

Přímá kotva v nabídce nemusí automaticky otevřít další vnořený detail; otevřete jej jeho nadpisem. U pojmu může být **?** s vysvětlením a odkazem do slovníčku. Zobrazení bubliny na konkrétním telefonu je součástí dosud neprovedeného průchodu.

GitHub není místo pro stažení hotové aplikace: je tam zdrojový kód (repozitáře `glucobite` a `glucobite-garmin`), ze kterého si aplikaci sestavíte sami. Licence uvádí stránka O projektu. Pokud cílový návod ještě není připravený, vraťte se do přehledu a použijte příručku skutečně doložené varianty.

Podrobné cesty: [funkce](web2-prehled-funkci.md), [požadavky a otázky](web2-zacinam-a-faq.md), [návody a hledání](web2-navody-a-hledani.md), [kontakt a stavové stránky](web2-kontakt-a-stavy.md), [úvod a odběr](web2-uvod-a-odber.md). [Přesný rozsah zdrojového ověření](../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).
