# Návody, karty a hledání v připravovaném webu2

[Uživatelská příručka](README.md) · [Orientace ve webu2](web2-pruvodce.md) · [Doložené verze](../zmeny/vydani.md) · [Technický kontext](../technika/web2-starlight.md)

Tato kapitola popisuje zdroj připravovaného webu2, jeho návodové stránky a hledací prvky. Není potvrzením kompletního veřejného návodu či uskutečněného odborného převzetí. Při přezkumu z 23. 10. 2026 měla kolekce 13 prázdných koster a jeden návrh úvodu pro vývojáře. Podle kódu webu na revizi `9a19500` (2. 12. 2026) má 66 stránek ve stavu návrh (59 návodů, šest stránek Jak aplikace počítá a úvod pro vývojáře) a žádnou prázdnou kostru. Skutečné podrobné návody této dokumentace mají vlastní kapitoly a stav ověření.

## Jak poznat připravovaný nebo návrhový text

Blok **Připravuji** znamená, že na daném místě je zatím kostra. Může ukazovat účel a štítky podmínek budoucího zveřejnění. Není to hotový postup, který byste měli provádět podle prázdné stránky.

Blok **Návrh textu pro den spuštění** web od 18. 11. 2026 nezobrazuje (komponenta je odebraná). Zdrojový kód je veřejný na GitHubu. Pro skutečnou dostupnost vydání používejte doložené vydání a konkrétní provozní informace.

## Platí pro verze a Zkontrolováno

Návody a karty mají rámeček s verzí a údajem o kontrole. Při chybějící hodnotě ukáže **zatím žádné vydání** a **zatím ne**. Takový text není potvrzeným datem odborné kontroly. I předaný datumový text vyžaduje odpovídající doklad: samotné políčko jej technicky neověřuje.

U výpočetní karty je navíc bezpečnostní blok vkládaný společnou šablonou. Odděluje vysvětlení výpočtu od použití výsledku; sám není důkazem schválení výpočtu nebo textu. Pro význam pravidla, vstupy, chybějící údaje a limity patří do příslušné karty úplný výklad.

## Jak nahlásit chybu v návodu

Odkaz **Nahlásit chybu v návodu** připraví e-mail s označením dané cesty v předmětu. Samotné kliknutí zprávu neodešle. Před odesláním zkontrolujte text a neuvádějte soukromé zdravotní údaje. Tento odkaz není opravou obsahu ani potvrzením, že se chyba již vyřešila.

## Jak vytisknout návod

Návod vytisknete běžným tiskem prohlížeče. Podle kódu webu na revizi `acd4e90` (1. 12. 2026) styl pro tisk vynechá ovládání webu: lištu, boční menu, kapitoly, tlačítka kopírování a bublinu pomocníka. Bloky kódu tiskne tmavě na bílém. Bloky kódu, obrázky a řádky tabulek se podle možností prohlížeče nedělí mezi strany. Návod **Nastavuji GlucoBite někomu blízkému** má u kartičky k vytištění vlastní tlačítko, které vytiskne jen tuto kartičku. Tisk se při dokumentování nezkoušel.

## Jak používat hledání

Na vlastních stránkách vede **Hledat** na samostatnou hledací stránku. V části Starlight může společná lišta obsahovat přímo jeho hledací prvek. Samostatná stránka je připravená pro Pagefind UI s českou výzvou **Hledat na webu GlucoBite** a zprávou pro dotaz bez výsledku. Podle kódu webu na revizi `acd4e90` (1. 12. 2026) ukáže stránka nad výsledky řádek **Doporučené návody:**, když dotaz obsahuje běžné slovo, například alarm, záloha, heslo nebo telefon. Řádek má nejvýš tři odkazy na návody, například **Upozornění a zkouška** nebo **Zálohy a obnova**. Počet výsledků píše ve tvaru **Výsledky pro „…“: 2**.

Hledání potřebuje JavaScript a dostupná místní hledací aktiva vytvořená při sestavení. Pokud je JavaScript vypnutý, stránka to sdělí. Pokud se knihovna Pagefind UI nenačte při zapnutém JavaScriptu, vlastní obsluha nemá náhradní chybový panel a kontejner může zůstat prázdný. Samotná přítomnost hledací stránky neznamená hotový nebo aktuální index.

Výsledek hledání není potvrzením platnosti nalezené verze či odborného data; po otevření zkontrolujte stav a úplný kontext stránky. Aktuální výsledky konkrétních dotazů během dokumentování neprošly skutečným prohlížečovým průchodem.

Na stránkách je i bublina **Zeptejte se** s pomocníkem webu. Podle kódu má odpovídat jen z textů webu a na časté otázky má připravené odpovědi z návodů, které zobrazí s poznámkou **Připravená odpověď z návodů.** Podle kódu webu na revizi `9a19500` jich má víc, například k podporovaným hodinkám Garmin, velikosti a délce zálohy, verzi aplikace, staršímu počítači jako serveru, spotřebě elektřiny a k tomu, zda musí server běžet pořád. Na krátkou doplňující otázku, například „a musí být pořád zapnutý?“, hledá odpověď ve stejném tématu jako u vaší předchozí otázky. Podle svých pokynů nemá sdílet interní nastavení ani radit k dávkování a léčbě; na takové otázky má připravenou odpověď, která odkazuje na lékaře. Rozhovor se nikam neukládá a zmizí se zavřením stránky. Pomocník se při dokumentování nezkoušel.

Text vychází ze zdroje a izolovaných kontrol vlastních funkcí. Skutečné rozbalovací okno Starlight Search, index, čtečka a zařízení nebyly v této sadě vykonané. [Rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).
