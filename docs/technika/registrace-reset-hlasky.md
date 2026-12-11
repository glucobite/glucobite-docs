# Registrace, reset hesla a význam chybových zpráv

[Technická příručka](README.md) · [Návod](../uzivatel/registrace-a-heslo.md) · [Domácnost](mobilni-domacnost-a-pozvanky.md) · [Reference formulářů](../reference/mobile/registrace-a-reset.md) · [Reference odhlášení a hlášek](../reference/mobile/odhlaseni-a-chybove-hlasky.md) · [Serverová autentizace](../api/autentizace.md) · [Obnova hesla správcem](../provoz/obnova-hesla-spravcem.md)

**Časový kontext (5. listopadu 2026):** [Přijatá evidence vydání](../zmeny/vydani.md#run5-nenasazeno) dokládá backend 1.53.0 a majitelem hlášenou instalaci APK 1.42.0+56 z 1. listopadu; od 4. listopadu backend 1.54.0 a hlášenou instalaci APK 1.43.0+57. Případné zmínky o APK 1.41.0+55 a backendu 1.52.0 označují starší srovnávací stavy. Datum a rozsah původního zdrojového přezkumu zůstávají zachované. Doklad instalace nepotvrzuje všechny popsané větve, zařízení ani nasazení pozdějšího pracovního stromu run7.

Registrace a reset hesla jsou veřejné routy mobilu. Top-level redirect `/register` povolí bez přihlášení a také ji neodklání přihlášenému účtu; ochrana změny serveru je zvláštní UI a serverový tok. Viditelnost registračního odkazu kombinuje buildovou volbu, tri-state modul `registration` a nový hint `household_invites`. Server zůstává autoritou pro first-admin, veřejnou/studijní/household větev, platnost pozvánky, pravidla hesla a reset token.

## Registrace

RegisterPage posílá přes AuthApi e-mail po trim, nezměněné heslo a vyčištěný zvací kód. AuthApi prázdný kód vynechá. Úspěch nastaví potvrzovací stav; nevytváří login session. Neenumerující odpověď proto sama není důkazem, že vznikl nový účet. LoginEmailPrefill uloží e-mail pro další přihlášení.

| Pole | Klientská kontrola | Co se tím neověřuje |
|---|---|---|
| E-mail | Neprázdné po trim, obsahuje @ i tečku | Úplný formát a dostupnost adresy |
| Heslo | Neprázdné, délka nejméně 8 jednotek String | Maximum, blocklist a serverová policy |
| Potvrzení | Přesná shoda s heslem | Potvrzení se na server neposílá |
| Kód | Po vyčištění nejvýše 64 jednotek String; prázdno dovoleno klientem | Režim serveru, existenci, platnost, jednorázovost nebo spotřebování |

Vyčištění odstraní bílé znaky kdekoli a opakované krajní uvozovky. Nemění vnitřní uvozovky ani předponu typu „kód:“.

`textChybyRegistrace` v popsaném kódu run5 vybírá: 404 podle household hintu jako „bez pozvánky“ nebo starou nedostupnost; 403 nejdřív propustí serverovou větu o prvním správci a teprve potom volí podle household hintu a kódu, ve starším APK 1.41.0+55 rovnou podle hintu a kódu ([podrobně níže](#r2-registracni-brany)), bez hintu serverovou větu; 422 invite field jako lokalizovanou radu o délce, jinak serverovou/slabé heslo; 429 jako limit; ostatní serverMessage/fallback. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) `_submit` před tímto výběrem zkontroluje `serverNeodpovedel`; když server vůbec neodpověděl, ukáže `loginServerNedostupny`. `_chybaZvacihoKodu` stále neověřuje přesný typ validace, pouze `field` nebo `loc`.

Buildový odkaz se zobrazí, pokud je flag true a `registration != false || household_invites == true`. Tím se pouze zpřístupní formulář. Server v `register` vyhodnocuje větve v pořadí: first-admin na prázdném serveru (v současném kódu repozitáře s instalačním kódem, dříve bez kódu), platná household pozvánka, `ENABLE_REGISTRATION`, `STUDY_MODE` a nakonec 403 pro zadaný neplatný kód nebo 404 bez kódu. Veřejná registrace tedy může přijmout běžný účet bez household kódu a studijní větev nemá před veřejným flagem prioritu. Skutečný server může registraci dál odmítnout.

Deep link `glucobite://register` předá kód a volitelný server. Server parametr se nikdy nepoužije automaticky. Registrační stránka rozlišuje neplatný/stejný/jiný origin, auth probe při chybě uzavírá fail-closed a přepnutí vyžaduje dialog. Produkční `zmenServer` ověřuje GlucoBite a neodeslaná data; zdejší count callback však při chybějící DI registraci AppDatabase vrací nulu. `_prepnoutServer` sám auth znovu nekontroluje, tlačítko vzniká jen pro explicitní odhlášení.

Loading vypíná registrační tlačítko a návratový odkaz, ale callback dokončení kódového pole volá `_submit` bez vlastní busy podmínky. Metoda nemá in-method guard ani timeout.

<a id="r2-registracni-brany"></a>
## Serverové důvody 403 a co skutečně ukáže telefon

Backend odlišuje několik situací. Prázdný server může odmítnout první správcovský účet kvůli nesouladu s `FIRST_ADMIN_EMAIL`. V současném kódu repozitáře (R3-8) jej odmítne také kvůli chybějícímu, špatnému nebo neaktivnímu instalačnímu kódu. Dosažená studijní větev zase při žádném nebo pouze whitespace kódu zapíše audit `auth.register_study_missing_invite`, commitne a vrátí 403 dříve než zavolá `get_usable`. Nejde o tvrzení, že uživatel zadal neplatný kód. Heslová policy se kontroluje před touto studijní větví a může skončit 422; first-admin a household větve mají v routeru před studií prioritu.

Pevné serverové věty jsou:

- `ZPRAVA_PRVNI_SPRAVCE_JINY_EMAIL`: „Tento server ještě nemá správce a první účet je vyhrazený pro e-mail, který nastavil provozovatel serveru. Zaregistrujte se tímto e-mailem, nebo provozovatele požádejte o pozvánku.“
- `ZPRAVA_BEZ_KODU`: „Na tomto serveru se bez pozvánky / kódu registrovat nejde.“
- `ZPRAVA_PRVNI_SPRAVCE_BEZ_KODU` (R3-8, chybějící i špatný instalační kód): „Tento server ještě nemá správce. První účet založí jen ten, kdo do pole „Kód pozvánky“ zadá jednorázový instalační kód, který server vypsal při startu do svého logu (řádek seed.first_admin_setup_token). Pokud server nespravujete, požádejte provozovatele o pozvánku.“
- `ZPRAVA_PRVNI_SPRAVCE_KOD_NEPLATI` (R3-8, prázdný server bez aktivního kódu): „Tento server ještě nemá správce a instalační kód teď neplatí. Provozovatel serveru získá nový kód restartem backendu — vypíše se do logu serveru.“

**Starší APK 1.41.0+55** (`e79978bc`, registrační obrazovka shodná s revizí `b8523e44`) tyto věty při kladném hintu domácnosti nezobrazí: se zadaným kódem ukáže `vr1ChybaKodNeplatny`, bez kódu `vr1ChybaBezKodu`. Totéž platí pro větu o vyhrazené adrese (`ZPRAVA_PRVNI_SPRAVCE_JINY_EMAIL`), kterou má i starší backend 1.52.0.

**Popsaný kód run5** (commit `1d4fc0e2`, [run5: doložené nasazení](../zmeny/vydani.md#run5-nenasazeno)) dává u 403 přednost serverové větě, která obsahuje „nemá správce“. Rozpoznává ji funkce [`jeVetaPrvnihoSpravce`](../reference/mobile/registrace-a-reset.md#symbol-9caadc7de3820c87); vyhovují jí všechny tři věty prvního správce výše. Taková věta se ukáže doslova a česky i v anglickém či slovenském telefonu, bez ohledu na hint a zadaný kód. Ostatní 403, například neplatná pozvánka domácnosti nebo chybějící studijní kód, dál dostanou při kladném hintu vlastní lokalizované věty, bez hintu serverovou větu. Shoda je textová: jiné znění serverové věty vrátí telefon k vlastní obecné větě.

Nápověda pole `vr1KodPozvankyHelper` (telefon ji ukáže jen u serveru, který hlásí podporu pozvánek domácnosti) se liší podle verze aplikace:

- **Starší APK 1.41.0+55** (`e79978bc`) v češtině, angličtině i slovenštině tvrdí, že na úplně novém serveru se první účet bez kódu stane správcem. To odpovídá staršímu backendu 1.52.0 bez instalačního kódu jen tehdy, když provozovatel nevyhradil adresu prvního správce (jinak se správcem stane jen vyhrazená adresa); serveru s R3-8 to neodpovídá.
- **Popsaný kód run5** (commit `1e4d0536`, APK 1.42.0+56, [run5: doložené nasazení](../zmeny/vydani.md#run5-nenasazeno)) ve všech třech jazycích říká, že první účet na úplně novém serveru sem zadá jednorázový instalační kód ze záznamu (logu) serveru a stane se správcem. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) nápověda ve všech třech jazycích začíná tím, že sem patří i instalační kód prvního správce, který první účet opíše ze záznamu (logu) serveru; smysl se nemění. To odpovídá backendu s R3-8 (run5, 1.53.0), pokud server kód při startu skutečně vypsal: tabulka účtů je prázdná a `ADMIN_PASSWORD` je prázdné.

Se starším backendem 1.52.0 nová nápověda nesedí, ačkoli matice kompatibility vede APK 1.42.0 s backendem 1.52.0 jako funkční kombinaci. Backend 1.52.0 instalační kód nevytváří, takže v logu žádný není. Správcem se tam stane první účet s prázdným polem kódu (při vyhrazené adrese jen účet s touto adresou). Vyplněné pole bere backend 1.52.0 jen jako pozvánku domácnosti: cestu prvního správce vůbec nezkusí a neexistující pozvánku odmítne, nebo při zapnuté veřejné registraci založí běžný účet a tím cestu k prvnímu správci uzavře. Ani nová nápověda neupozorňuje, že zapnutá veřejná registrace (`ENABLE_REGISTRATION`) založí i na prázdném serveru s R3-8 z žádosti bez platného instalačního kódu běžný účet ([provozní podmínky](../provoz/prvni-spravce-a-pozvanky.md#instalacni-kod)).

HTTP handler zachová takový string detail v JSON poli `error` a připojí `status_code: 403`. Zda serverovou větu mobil použije, závisí na verzi aplikace (tabulka níže). `_submit` předá do `textChybyRegistrace` skutečný HTTP stav, tělo, podmínku `ServerConfig.moduly.value.pozvankyDomacnosti == true` a neprázdnost **vyčištěného** kódu.

| Podmínka v mobilu pro 403 | Starší APK 1.41.0+55 | Popsaný kód run5 |
|---|---|---|
| Serverová věta obsahuje „nemá správce“ (věty prvního správce) | Rozhoduje hint a kód jako v dalších řádcích | Doslovná serverová věta bez ohledu na hint a kód |
| Hint domácnosti je přesně true a vyčištěný kód je prázdný | Vlastní lokalizovaná `vr1ChybaBezKodu`, pro všechny popsané serverové důvody stejná | `vr1ChybaBezKodu` jen pro ostatní 403, například chybějící studijní kód |
| Hint je přesně true a kód neprázdný | Vlastní lokalizovaná `vr1ChybaKodNeplatny`; helper serverový detail nezkoumá, rozhoduje předaná neprázdnost kódu | `vr1ChybaKodNeplatny` jen pro ostatní 403, například neplatnou pozvánku domácnosti |
| Hint je false nebo neznámý | `serverMessageFrom` vybere použitelnou serverovou větu; u zde popsaného JSON dostane český `error`, jinak `registerFailed`. Český detail se nepřekládá do jazyka telefonu. | Stejně |

Český text `vr1ChybaBezKodu` je **„Na tomto serveru se bez pozvánky registrovat nejde. Požádejte správce serveru o kód pozvánky a zadejte ho výše.“** Anglická varianta je **“You cannot register on this server without an invite. Ask the server administrator for an invite code and enter it above.”** Telefon vybírá odpovídající lokální jazykovou variantu.

Ve starším APK 1.41.0+55 obecná věta v telefonu proto sama nerozliší rezervovanou adresu ani instalační kód prvního správce od chybějícího studijního kódu (telefon s popsaným kódem run5 je odliší serverovou větou); stejnou lokalizovanou větu může zvolit i existující 404 větev s kladným hintem. Nevyvozujte z ní novou možnost vydat pozvánku před založením správce. Provozovatel prvního serveru musí rozlišit vlastní konfiguraci a stav účtů; pozvaný uživatel potřebuje kód určený pro svůj režim. [Postup prvního správce](../provoz/prvni-spravce-a-pozvanky.md#vyhrazeny-prvni-spravce) · [Serverové konstanty](../reference/backend/registracni-brany.md).

## Reset hesla

AppRouter předá token z query parametrů routy `/reset-password` do ResetPasswordPage. Konstruktor přijímá null a token předem neověřuje. Android manifest registruje obnovovací cestu odděleně od nového custom-scheme filtru pozvánky. Přijetí odkazu na zařízení nebylo touto sadou zkoušeno.

Odeslání nejprve validuje heslo a shodné potvrzení. Teprve pak chybějící/null token nastaví „neplatný odkaz“ bez HTTP. Token tvořený mezerou touto kontrolou projde a pošle se beze změny. POST jde přes ApiClient s token/new_password; klient sám neprovádí odvolání všech relací ani auto-login.

| Výsledek | Chování formuláře |
|---|---|
| Úspěšná odpověď | Success obrazovka s přechodem na login |
| Dio chyba a mapa obsahuje detail | Zobrazí detail.toString, i doslovný null |
| Dio chyba bez detail | Obecné resetPasswordFailed |
| Jiná výjimka | Propaguje; finally vypne loading, ale nenastaví obecnou hlášku |
| Dokončení po unmount | Success/error/loading se do stavu nezapíší |

Password validator vyžaduje jen minimálně 8 jednotek String. Serverová pravidla popisuje API; přijetí formulářem není přijetím serverem.

<a id="kod-od-spravce"></a>
## Kód od správce a ruční zadání kódu (B4, 11. 11. 2026)

**Server.** `backend/scripts/reset_heslo.py` (spouští `deploy/glucobite.py reset-heslo` v instalaci z `deploy/`) vydá běžný `PasswordResetToken`: v DB jen otisk, platnost výchozí 60 min (rozsah 5–120), starší nepoužité tokeny účtu zneplatní a zapíše audit `auth.password_reset_admin_code` bez kódu. Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37), v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31) v backendu 1.55.3 (`035b7b1a9`, nasazen 17. 11. 2026 ve 20:32) i v backendu 1.56.0 (`1dae80729`, nasazen 18. 11. 2026 v 9:33 podle projektové evidence); tyto verze ho nemění. [Provozní postup](../provoz/obnova-hesla-spravcem.md) · [reference skriptu](../reference/backend/obnova-hesla-a-verze-serveru.md) · [reference pomocníka `deploy/glucobite.py`](../reference/provoz/deploy-glucobite.md).

**Telefon.** Dialog Zapomenuté heslo má třetí tlačítko **Mám kód**. Vrací vnitřní značku `_kMamKod`, na kterou `_showForgotPassword` otevře `/reset-password` bez tokenu a nic neposílá. `ResetPasswordPage` bez tokenu (null nebo jen mezery, getter `_rucniKod`) ukáže pole kódu. `vytahniKodObnovy` z textu odstraní všechny bílé znaky a z celého odkazu vezme `token`. Validátor pole kódu běží před ostatními a prázdný výsledek ohlásí jako povinné pole.

| Odpověď na POST | Odkaz s tokenem | Ruční kód |
|---|---|---|
| 400 a detail obsahuje „has expired“ | resetPasswordCodeExpired | resetPasswordCodeExpired |
| Jiná 400 s detail | resetPasswordInvalidToken | resetPasswordCodeInvalid |
| Jiný stav s detail (např. 422 pravidla hesla) | text serveru | text serveru |
| Bez detail | resetPasswordFailed | resetPasswordFailed |

Tabulka platí pro repozitář `c23642ff8`, přeskočené APK 1.45.0+59 a vydaná APK od 1.46.0+60, včetně 1.46.2+62 nainstalovaného 17. 11. 2026. Předchozí APK 1.44.0+58 má jen chování popsané v oddílu Reset hesla výše (detail.toString, bez ručního pole). Ordinály callbacků se vložením posunuly (FIND-D3-986).

## Společný výběr serverové věty

`serverMessageFrom` podporuje holý řetězec, mapy i validační seznamy. Jeho pravidla nejsou telemetrická redakce. Preferuje použitelné `message`, `detail`, vnořené message/reason, první validační položku a nakonec lidské `error`; nenalezená hláška je null. Mapové věty nemají stejný 200znakový/HTML filtr jako holé tělo.

<a id="význam-souhlasů-má-přednost"></a>

<a id="příznak-vynuceného-odhlášení"></a>

## Význam souhlasů a vynucené odhlášení

`describeApiError` nadále dává přednost speciálním chybám souhlasů před obecnou serverovou či transportní větou. `VynuceneOdhlaseni` zapisuje čas a samostatně žádá notifikaci; dva try/catch dovolují druhý pokus i při selhání prvního. Tyto starší významy domácnostní delta nemění.

## Ověření

Původní historické syntetické kontroly registrace/resetu zůstávají důkazem tehdejších těl a nebyly přehrány. Nový soubor obsahuje dvacet statických testů household toku, ale v tomto přezkumu byl pouze přečten. Nebyl použit účet, token, e-mail, HTTP, Flutter render, Android odkaz, schránka ani share sheet. Výběr věty u 403 v revizi `1d4fc0e2` byl 31. října 2026 zkontrolován čtením zdroje; skupina testů R3-8 v [`run5_nal_texty_2026_10_31_test.dart`](../reference/testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-b9f533d310e5cce2) je projektový test commitu a byla pouze přečtena.
