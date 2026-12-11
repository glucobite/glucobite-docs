# Jak číst přehled funkcí připravovaného webu2

[Uživatelská příručka](README.md) · [Orientace](web2-pruvodce.md) · [Technický kontext](../technika/web2-funkce.md) · [Doložená vydání](../zmeny/vydani.md)

**Dokumentovaný stav:** kód repozitáře webu na revizi `8d61f7d` (25. 11. 2026), popsaný čtením zdroje (dávka U-27a). Web se nesestavoval a nasazení se neověřovalo.

Na stránce **Jak GlucoBite funguje a co obnáší** (`/co-to-je`, v nabídce O aplikaci) najdete po vysvětlení systému a jídla část **Co umí**: osm oblastí, každá s ikonou a jednou ukázkovou větou. Úplný seznam funkcí je na samostatné stránce **Co všechno aplikace umí** (`/co-umi`). Jde o připravovaný redakční přehled; konkrétní podporu, verzi, nastavení a chyby určuje příručka skutečné aplikace.

## Jak otevřít podrobnosti

1. V části **Co umí** si přečtěte karty osmi oblastí, například **Jídlo** nebo **Upozornění**. Karty se nerozbalují.
2. Pro podrobnosti zvolte pod kartami **Všechny funkce →**. Stránka **Co všechno aplikace umí** má nahoře odkazy na oblasti a u každé oblasti i to, co aplikace neumí.
3. Podrobnosti senzorů, per, hodinek a dalších nositelných zařízení, serveru a iPhonu najdete na **Podporovaná zařízení** (`/podporovana-zarizeni`). Pod skupinou otevřete otázku, například **Máte jiný senzor?** nebo **Proč ne na iPhone?**. Samostatná stránka Je to pro mě už není.
4. Pro skutečný úkon pokračujte do příslušné příručky, například [senzory](senzory.md), [inzulin a pera](inzulin-a-pera.md), [jídlo a návrh](jidlo-a-navrh.md), [upozornění](upozorneni.md), [report](report-a-sdileni.md) nebo [obnova nastavení](obnova-nastaveni.md).

Oblasti jsou glykémie/senzory; inzulin/pera; jídlo; návrh dávky; upozornění; hodinky/nositelná zařízení; statistiky/zpráva pro lékaře; deník/zásoby/export. Každá karta má jen ukázku. Úplný seznam na `/co-umi` má jedenáct oblastí, navíc tělo, účet a server. Web otevřením stránky nenastaví zařízení ani neodešle údaje.

## Karty, odkazy a připravované obrázky

Karty oblastí i položky úplného seznamu jsou textové vysvětlení. Štítek není kontrola připojení, dostupného předplatného nebo odborného schválení. Vysvětlující odkaz vede na určenou kapitolu; přímý fragment není záruka otevření uzavřeného detailu ve všech prohlížečích.

Popis Jídla s AI na webu nepřihlašuje účet a neposílá fotografii. Skutečnou práci popisuje [asistent katalogu](asistent-katalogu.md), [Jídlo s AI](jidlo-s-ai.md) a [kontrola odhadu](kontrola-odhadu-ai.md). Kontaktní odkaz pouze připraví poštovního klienta.

Dřívější rámeček **Syntetický snímek připravuji** přehled na revizi `8d61f7d` nemá. Ze zmínky nového telefonu nelze vyvozovat úplný návrat všech místních dat; rozhoduje konkrétní postup obnovy.

Struktura z přezkumu 0.35.0 prošla zdrojovým a izolovaným ověřením; stav na revizi `8d61f7d` je popsaný jen čtením zdroje. Skutečné klikání, prohlížeč a telefon tím prověřené nejsou. [Rozsah kontrol](../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).
