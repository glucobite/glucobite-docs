# Obrázkový podklad webu: `og-obrazek.py`

**Vlastník oblasti:** správce informačního webu / vývoj.  
**Stav ověření:** celý skript ručně přečten 6. listopadu 2026; source-only, `NOT_EXECUTED`. Pillow se neimportoval, fonty ani PNG soubory se neotevřely a obrázek se nevykreslil.

| Zdroj | SHA-256 celého přečteného souboru | Rozsah |
|---|---|---|
| `Web-GlucoBite/scripts/og-obrazek.py` | `a1e3f5ff749c5a190858e1e007d60ee960b54e9926599e8846112a459b06b589` | `1–63`, celý skript |

[Reference](../README.md) · [Provozní skripty webu](provozni-skripty.md)

Skript sestavuje pevný značkový obrázek o rozměrech **1200 × 630 pixelů** a tentýž obrázek předává k uložení do dvou webových adresářů jako `og.png`. Není to čtení glykémií, generátor osobního reportu ani spuštění webu. Texty jsou pevná grafická kopie značky, nikoli data skutečného účtu. Provozní dokumentace připomíná, že změna odkazu na `/og.png` sama neobnoví cache cizí služby; tento skript cache ani nasazení neřídí.

<a id="local-pymodule-web-glucobite-scripts-og-obrazek-py"></a>
## Modul a životní cyklus

**Existující klíč:** `LOCAL:PYMODULE:Web-GlucoBite/scripts/og-obrazek.py`. Jde o module-discovery položku, nikoli třetí funkci nebo nově vytvořené kanonické ID. Dvě vlastní funkce jsou `font` a `stred` s kartami níže.

Kód importuje `Image`, `ImageDraw`, `ImageFont` a `ImageFilter` z Pillow. Nemá `main` funkci ani podmínku `if __name__ == "__main__"`. Vytváření obrázku, kreslení, oba zápisy a závěrečný výpis jsou přímo na úrovni modulu. **Také běžný import tohoto skriptu by tedy provedl jeho top-level práci.** Není vhodný jako pasivní rozhraní pro zjišťování fontu nebo rozměrů. V tomto přezkumu se skript neimportoval.

Nemá argumenty příkazové řádky, načítání prostředí, síťový vstup nebo načítání pacientských dat. Rozměry, barvy, texty, fonty i cíle jsou pevně zapsané v souboru. Změna těchto vstupů znamená změnu zdroje, ne použití jiného parametru CLI.

## Vstupy a rozvržení

Fontový adresář je pevná standardní cesta Windows `C:\Windows\Fonts`. Skript používá `segoeuib.ttf` pro tučné části a `segoeui.ttf` pro podtitulek. **Náhradní font, hledání jiného adresáře ani `load_default` nejsou implementované.** Přítomnost souborů, verze Pillow nebo dostupnost konkrétních znaků nebyly při této dokumentaci kontrolované.

| Část | Zadané rozvržení |
|---|---|
| Plátno | `1200 × 630`, režim `RGB`, základ `(7, 33, 38)`. |
| Záře pozadí | Druhé stejné plátno, dvě elipsy přesahující okraje, barvy `(20, 87, 79)` a `(18, 63, 74)`, `GaussianBlur(140)`, následně `blend` s hodnotou `0.85`. |
| Značka | Tučný font velikosti `46`, `Gluco` bíle a `Bite` barvou `(78, 207, 193)`, společná vodorovná poloha podle součtu jejich šířek, `y=92`. |
| První řádek nadpisu | `Cukrovka`, tučný font `74`, vodorovně přes `stred`, `y=190`, bíle. |
| Druhý řádek nadpisu | `v souvislostech.`, stejný font `74`, textová maska v režimu `L`, `y=278`, barevný přechod. |
| Podtitulek | `Glykémie, jídlo, inzulin a jak spolu souvisí.`, běžný font `28`, `y=392`, barva `(198, 226, 223)`. |
| Štítek | `glucobite.app`, tučný font `34`, vodorovné odsazení `34` na každé straně, `y=462`, výška `66`, poloměr rohů `18`. |

Texty a doménový nápis jsou součástí statického vzhledu. Nejsou potvrzením zdravotního tvrzení, dostupnosti domény, návštěvy webu ani skutečného používání obrázku po nasazení.

Druhý řádek se nejprve vykreslí jako bílý text do černé masky. Pro každou z `1200` souřadnic `x` skript kreslí svislou čáru přechodu. Relativní pozici omezí na interval `0–1`; jmenovatel šířky chrání pomocí `max(1, x1-x0)`. Každý barevný kanál přechází od `(78, 207, 193)` k `(127, 216, 255)` a převádí se přes `int`. Přechod vloží přes textovou masku, poté znovu vytvoří kreslicí objekt `d` pro výsledný obrázek.

Nejde o obecný responzivní layout: není zde zalamování, zmenšování fontu, kontrola přesahu textu ani svislé centrování. Jde o pevné polohy pro tyto konkrétní texty a dostupný font. Skutečné pixely a čitelnost se při zdrojové četbě neposuzovaly.

## Výstupy, cesty a selhání

`KOREN` se odvodí dvěma voláními `dirname` nad absolutním `__file__`. Pro toto umístění tedy označuje adresář `Web-GlucoBite`, nikoli kořen celé aplikace. Aktuální pracovní adresář neurčuje výstupní cestu.

Skript předá stejný objekt obrázku postupně těmto dvěma relativním cílům:

1. `public/og.png` pod `Web-GlucoBite`;
2. `web2/public/og.png` pod `Web-GlucoBite`.

Volá `img.save` s `optimize=True`. Formát nezadává samostatným argumentem; cílová jména mají příponu `.png`. Adresáře předem nevytváří, neověřuje existenci cíle a nepřipravuje zálohu nebo dočasný soubor. Zápis není chráněný před přepsáním existujícího výstupu.

Oba cíle nejsou jedna atomická operace. Pokud první zápis uspěje a druhý selže, první může zůstat změněný; není zde rollback. Vlastní `try/except` není kolem importu, načtení fontů, kreslení ani ukládání. Selhání před prvním `save` neprovede žádný výstupní `save`; selhání uprostřed zápisu může zanechat neúplný soubor. Konkrétní typy chyb nečtených knihoven tato reference nezaručuje.

Text `OK` se vypíše až po návratu obou `save`. Není to ověření obsahu PNG, shody obou souborových otisků, přenosu do buildu nebo publikace. Skript nemá vlastní kontrolu výsledných souborů, souběžný zámek ani explicitní úklid nebo `close` obrázků. Zdrojový přezkum žádný takový zápis neprovedl.

<a id="symbol-ed48c3c9e7e32d04"></a>
## `font`

**ID:** `SYMBOL-ed48c3c9e7e32d04` · **Umístění:** `Web-GlucoBite/scripts/og-obrazek.py`, řádek `6`.

**Rozhraní a vstupy.** `font(jmeno, vel)` přijímá jméno fontového souboru a velikost předanou Pillow. Vlastní zdroj neuvádí anotace ani neprovádí kontrolu typu, rozsahu velikosti nebo existence souboru. Používá globální adresář `F`.

**Výsledek a postup.** Sestaví Windows cestu z `F`, oddělovače a `jmeno` a vrátí výsledek `ImageFont.truetype`. Přesnou interní třídu a validaci importovaného fontového rozhraní tato reference nepřebírá.

**Účinky, chyby a životní cyklus.** Deleguje načtení fontu knihovně; nemá cache, fallback ani catch. Každé ze čtyř top-level volání načítá požadovaný font pro značku, nadpis, podtitulek nebo štítek. Chyba přeruší pokračování skriptu; font se nenahrazuje náhradním písmem. Aktuální soubor fontu ani jeho binární obsah se zde nečetly.

<a id="symbol-1b014573b46699e9"></a>
## `stred`

**ID:** `SYMBOL-1b014573b46699e9` · **Umístění:** `Web-GlucoBite/scripts/og-obrazek.py`, řádky `18–21`.

**Rozhraní a vstupy.** `stred(text, f, y, barva)` používá text, fontový objekt, souřadnici `y` a barvu předanou do `fill`. Kreslí přes aktuální globální `d` a používá globální šířku `W`. Žádný vstup místně nevaliduje.

**Výsledek a postup.** Získá šířku `w` přes `d.textlength`, předá text do `d.text` na vodorovnou pozici `(W-w)/2` a zadanou `y`, poté vrátí totéž `w`. Nekreslí na samostatný nový obrázek. Pozice `y` se nemění na svislý střed.

**Účinky, chyby a návaznosti.** Mění aktuální kreslicí plátno. Volá se pro první řádek nadpisu a podtitulek; obě volání návratovou šířku ignorují. `d` je mezi těmito voláními znovu přiřazen po vložení přechodu, takže helper používá aktuální globální objekt, nikoli uzavřenou původní instanci. Neobaluje chyby měření nebo kreslení a nemá vlastní úklid či ochranu proti souběhu. Text širší než `W` nemá místní korekci polohy nebo fontu.

**Ruční příklad — `NOT_EXECUTED`.** Pokud by `textlength` pro zadaný text a font vrátilo šířku `w`, helper by předal vodorovnou pozici `(1200-w)/2` a vrátil `w`. Konkrétní šířka se zde neurčuje: vyžadovala by skutečný font a vykreslovací prostředí, které tato práce neotevírala.

## Zachování identit a meze důkazu

Obě původní ID mají v bezpečném inventáři stejný soubor, druh, kvalifikovaný název a číselné hranice jako přečtené úplné definice. Celý současný soubor se navíc shoduje s uloženým deskriptorem téhož souboru: `a1e3f5…`, `2812` bajtů a `63` řádků. Deskriptor má `captured_at` z 23. října 2026 a název snímku `SNAPSHOT-2026-10-24-REMAINING-DELTA-REVIEWED`; název snímku neposouvá datum měření. Četba zahrnula i všechny top-level callery obou helperů. Nejde o přiřazení jen podle jména a žádný nový canonical alias nevzniká.

Tato vazba nedokládá zvlášť přesný okamžik prvního historického vytvoření RAW inventáře, vytvoření dřívějších PNG nebo jejich použití ve veřejném webu. Neproběhl import, Pillow, čtení fontů či obrázků, render, pixelové srovnání, build, síť ani nasazení. Vlastní helpery jsou zde popsané jednotlivě; neskrývají se pod výjimku generovaného nebo převzatého kódu.
