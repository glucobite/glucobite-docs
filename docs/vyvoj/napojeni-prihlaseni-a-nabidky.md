# Napojení přihlášení a nabídky plus na místní nastavení

[Vývojářská příručka](README.md) · [Platnost přihlášení](../technika/platnost-prihlaseni-mobil.md) · [Nabídka plus](../technika/nabidka-akci.md)

Tato stránka popisuje současných pět klíčů U9/U10 a konkrétní propojení AuthApi se zrcadlem refresh tokenu. Nejde o úplnou referenci všech preferencí nebo celého configureDependencies.

| Konstanta / uložený klíč | Hodnota a účel | Chybějící hodnota a úklid |
|---|---|---|
| serverPrihlaseniVyprsiAt / server_prihlaseni_vyprsi_at | ISO datum expirace z odpovědi serveru. Není to samotný token. Čte jej pruh a pomocná služba platnosti. | Neznámá platnost. Nový login bez data staré datum odstraní, běžný refresh bez data jej zachová. ClearAll se jej pokusí odstranit; patří také do osobního úklidu účtu. |
| bgObnovaOdmitnutaPocet / bg_obnova_odmitnuta_pocet | Počítadlo odmítnutých obnov na pozadí pro rozhodnutí o hlášení. | Při prvním čtení nula. Úspěšná obnova a vyřešené přihlášení jej mažou, stejně jako změna účtu. Přesné chování mezi chybami popisuje příručka platnosti. |
| vynuceneOdhlaseniNaPozadiAt / vynucene_odhlaseni_na_pozadi_at | Čas označení události v epoch milisekundách, proti opakovanému upozornění. | Absence znamená, že zde není zaznamenané hlášení. Příznak se ukládá před gateway.show, takže přítomnost nepotvrzuje doručenou notifikaci. Reset při úspěchu a změně účtu. |
| fabAkcePoradi / fab_akce_poradi_v1 | JSON v1 s order a hidden pro osobní nabídku plus na tomto telefonu. | Výchozí pořadí a nic skrytého. Uložení výchozího stavu klíč odstraní; změna účtu jej také maže. Hypo se ze skrytí odfiltruje. |
| fabAkceTipZobrazen / fab_akce_tip_zobrazen | Boolean, že jednorázový tip již byl spotřebován. | Tip může být nabídnut. Změna účtu volbu maže. Samotný zápis příznaku nedokládá, že uživatel tip skutečně viděl. |

Všech pět klíčů je v AccountSwitchCleanup.prefsOsobni. Nejsou to globální volby zařízení sdílené bez úklidu mezi uživateli. Token samotný se do těchto preferencí neukládá; bezpečné zrcadlo má samostatný AuthStorage.

## Který jar a které zrcadlo používá AuthApi

ConfigureDependencies vytváří authDio a přidává CookieManager nad apiClient.cookieJar. Téže instanci AuthApi předává tento jar a metodu authStorage.getBackgroundRefreshToken jako nactiZrcadloRefreshTokenu. Callback se pouze připojí; při registraci konstruktoru se nevolá.

Při chybějící refresh cookie tak AuthApi může požádat AuthStorage o zrcadlo. Existující platná cookie má přednost, zrcadlo před vložením do hlavičky prochází kontrolou hodnoty. Přesné větve, chyby a úklid popisuje [mobilní přihlášení](../technika/platnost-prihlaseni-mobil.md). Bez skutečného předání těchto závislostí by samotná nová metoda AuthApi nezajistila tuto obnovu.

Přezkum porovnal celou změnu obou souborů s předchozím přesným snímkem: pět přidaných konstant a jedinou změnu konstruktorového napojení. Původní bajty byly ověřeny včetně rozdílu LF/CRLF. Současné chování služeb má samostatné vykonané syntetické důkazy; celý startup configureDependencies, platformní storage ani instalace telefonu se v tomto kroku nespouštěly.
