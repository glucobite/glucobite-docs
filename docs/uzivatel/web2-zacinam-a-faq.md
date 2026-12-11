# Požadavky, vysvětlení systému a otázky připravovaného webu 2

[Uživatelská příručka](README.md) · [Orientace](web2-pruvodce.md) · [Technický kontext](../technika/web2-pruvodni.md) · [Provozní příručka](../provoz/README.md) · [Doložená vydání](../zmeny/vydani.md)

**Dokumentovaný stav:** kód repozitáře webu na revizi `8d61f7d` (25. 11. 2026), popsaný čtením zdroje (dávka U-27a). Web se nesestavoval a nasazení se neověřovalo.

Zdroje webu 2 soustředí krátké rozhodnutí do úvodu (**Je to pro vás? Ve 30 vteřinách**), cenu, čas, důvěru a vysvětlení systému do **Jak GlucoBite funguje a co obnáší** (`/co-to-je`), zařízení do **Podporovaná zařízení** a otázky do **Kde hledat pomoc**. Samostatná stránka Je to pro mě je od 19. 11. 2026 zrušená. Jde o připravované stránky, které ještě nedokládají úplnou veřejnou instalaci nebo čtenářské převzetí návodů.

## Když potřebujete vědět, co je nutné

Na úvodu najděte **Je to pro vás? Ve 30 vteřinách**. Sloupec **Hodí se vám, když…** uvádí diabetes 1. typu s pery nebo 2. typu léčený inzulinem, telefon s Androidem, počítač s Windows na sestavení aplikace, senzor Dexcom, FreeStyle Libre nebo Syai a vlastní server; volitelně chytré pero NovoPen 6 nebo NovoPen Echo Plus a hodinky Garmin. Sloupec **Zatím se nehodí, když…** uvádí iPhone a část **Hodí se jen částečně, když…** inzulinovou pumpu, diabetes 2. typu bez inzulinu a chybějící CGM senzor. Značky jsou redakční údaj, nikoli zkouška vašeho telefonu nebo serveru.

Podrobnosti najdete na **Podporovaná zařízení** po skupinách telefon, senzory, inzulin a pera, hodinky, server a počítač na sestavení. Pod skupinou otevřete otázku, například **Máte jiný senzor?**, **Jiné pero nebo pumpa?**, **Jiné hodinky, prsten nebo náramek?** nebo **Proč ne na iPhone?**. Vlastní server vysvětlují rozbalení **Vlastní server: co vás čeká** a **Zní to složitě?** v kapitole ceny na `/co-to-je`. Zmínka NAS/Raspberry Pi, cena nebo čas práce nejsou zkouška podpory ani nabídka konkrétní služby. Pro doloženou variantu čtěte [provozní příručku](../provoz/README.md).

## Jak číst cestu a rozhodnutí

V kapitole **Kolik to stojí a kolik času to zabere** ukazují milníky **Start: tady jste → Server → Aplikace → Propojení a zkouška → Cíl: běží** pořadí témat. Pod nimi jsou ceny a orientační časy: server 4–8 hodin, sestavení aplikace 3–6 hodin, propojení asi hodinu a zkouška upozornění přes den a jednu noc. Web kroky neprovede ani nepozná jejich splnění. U konkrétního návodu kontrolujte verzi a doklad výsledku; časy jsou orientační odhad, ne změřený údaj pro vaši instalaci.

V kapitole **Na co se můžete spolehnout a co zůstává na vás** jsou sloupce **GlucoBite je a není** a **Vy zajistíte** a blok **Co se stane, když vypadne server nebo internet**. Odkazy webu na kapitolu ceny (`#naklady`) vedou na tuto stránku a odkaz na výpadek (`#vypadek`) je na ní samé; kotva `#cesta` zůstává, ale na revizi `0930da5` na ni žádný odkaz webu nevede (na `8d61f7d` ji měla nabídka Nový uživatel); starou adresu `/je-to-pro-vas` zdroj webu na jinou stránku nepřesměrovává. Texty nenahrazují [nastavení a ověření upozornění](upozorneni.md), konkrétní [senzorový postup](senzory.md) nebo popis skutečné synchronizace aplikace.

Stránka končí kapitolou **Kam dál?** s odkazy na návody, pomoc, podporovaná zařízení, výpočty a slovníček. Novinky e-mailem najdete na konci úvodu. Pokud následující návod uvádí Připravuji nebo zatím žádné vydání, není tím hotový instalační postup. [Význam návodových označení](web2-navody-a-hledani.md).

## Když chcete pochopit datovou cestu

**Jak GlucoBite funguje a co obnáší** začíná kapitolou **Jak to funguje: kudy tečou data** se senzorem a oficiální aplikací výrobce, vlastním serverem, telefonem a volitelnými hodinkami. U Dexcomu a FreeStyle Libre jdou hodnoty přes oficiální aplikaci do cloudu výrobce; server je odtud čte nepřetržitě a telefon je čte i sám. Syai zapisuje hodnoty do Health Connect v telefonu a server je dostane od telefonu. Pro stáří a chybějící hodnoty navazuje [příručka senzorů](senzory.md).

Jídelní část rozlišuje odhad, lidskou kontrolu a výpočet návrhu. Samotný web jídlo nebo dávku nezapíše. Skutečný postup má [Jídlo s AI](jidlo-s-ai.md), [kontrola odhadu](kontrola-odhadu-ai.md) a [jídlo a návrh](jidlo-a-navrh.md).

## Když hledáte krátkou odpověď

Na stránce **Kde hledat pomoc** je v části **Časté otázky: než začnete** pět otázek; úvod otázky nemá. Otevřete otázku, přečtěte odpověď a případně přejděte na odkazovanou stránku. Další krátké odpovědi mají **Časté otázky začátečníka** v Návodech. Není to formulář podpory a nic se tím neodesílá. Pro nenalezený problém pokračujte na **Něco nefunguje? Jak nahlásit chybu** na stejné stránce.

Zdroj a izolované výběry byly ověřené v přezkumu 0.35.0, stav na revizi `8d61f7d` jen čtením zdroje; skutečné rozbalování v prohlížeči, telefon a úplná instalace provedené nejsou. [Přesný rozsah](../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).
