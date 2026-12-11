# Obnova zapomenutého hesla správcem serveru

[Provozní příručka](README.md) · [Návod pro uživatele](../uzivatel/registrace-a-heslo.md) · [Technika resetu](../technika/registrace-reset-hlasky.md#kod-od-spravce) · [Reference skriptu](../reference/backend/obnova-hesla-a-verze-serveru.md)

Server bez nastaveného SMTP nepošle e-mail s odkazem pro obnovu hesla. Správce proto může na serveru vydat jednorázový kód sám. Heslo nezná a nenastavuje; nové heslo si zvolí uživatel v aplikaci.

## Stav vydání

- **Server:** skript `backend/scripts/reset_heslo.py` je v backendu 1.55.0 (`ca77f873d`; nasazení 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění. Backend 1.54.2 a starší skript nemají.
- **Telefon:** odkaz s kódem otevře obrazovku **Obnovit heslo** i v předchozím APK 1.44.0+58. Ruční zadání kódu (**Mám kód**) je v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) (u majitele od 7. 12. 2026); kontrola této funkce na telefonu podle projektu ještě čeká.
- Nic z tohoto postupu nebylo pro dokumentaci spuštěno; popis vychází ze zdroje `c23642ff8`.

## Postup

1. Na serveru spusťte skript s e-mailem účtu. V instalaci z `deploy/` (veřejné rozložení) je k tomu obal:

   ```bash
   python3 deploy/glucobite.py reset-heslo uzivatel@example.org
   ```

   Obal ověří tvar e-mailu, rozsah platnosti a přítomnost `.env`, `deploy/docker-compose.yml` a příkazu `docker`. Potom spustí v kontejneru `glucobite` příkaz `python scripts/reset_heslo.py <e-mail> --platnost-minut <n>` a výstup posílá přímo do terminálu. Obal a jeho kontroly popisuje [reference pomocníka vlastního serveru](../reference/provoz/deploy-glucobite.md). Jiná instalace spustí tentýž skript v kontejneru backendu vlastním způsobem; obraz kopíruje celý adresář `backend/`, takže skript leží v `/app/scripts/`.
2. Výchozí platnost je **60 minut** (R3). Volbou `--platnost-minut` lze nastavit 5 až 120 minut; jiná hodnota skončí `STOP` bez přístupu k databázi.
3. Terminál vypíše účet, konec platnosti v UTC a jeden nebo dva odkazy: `https://<PUBLIC_BASE_URL>/reset-password?token=<kód>`, pokud je `PUBLIC_BASE_URL` nastaveno, a vždy `glucobite://reset-password?token=<kód>`. Pošlete uživateli jeden z nich zprávou, kterou čte na telefonu s GlucoBite.
4. Uživatel otevře odkaz, zadá nové heslo dvakrát a zvolí **Nastavit heslo**. Server ověří sílu hesla, kód spotřebuje a odvolá všechna přihlášení účtu.

<a id="mam-kod"></a>
## Ruční zadání kódu („Mám kód“)

V repozitáři, v APK 1.45.0+59 a v APK 1.46.0+60 (u majitele nainstalovaném od 12. 11. 2026) má dialog **Obnovit heslo** tlačítko **Mám kód**. Otevře obrazovku obnovy s polem **Kód pro obnovu hesla**. Do pole lze vložit samotný kód i celý odkaz; aplikace odstraní mezery a z odkazu vezme jen hodnotu `token`. Předchozí APK 1.44.0+58 tlačítko nemá; uživatel v něm musí odkaz otevřít. Veřejný návod `docs/self-host/NAVOD-ZAPOMENUTE-HESLO.md` (stav k 9. 11. 2026) uvádí, že ruční zadání zatím nejde. To platí jen pro APK 1.44.0+58 a starší (FIND-D3-989).

## Co skript dělá a co ne

- Kód je jednorázový `PasswordResetToken`; v databázi je jen jeho otisk. Kód se neobjeví v logu ani v auditu.
- Nové vydání zneplatní všechny dosud nepoužité kódy téhož účtu, i odkaz z e-mailu.
- Účet, který neexistuje, nebo e-mail, který odpovídá více účtům lišícím se jen velikostí písmen, skončí kódem 2. Deaktivovaný účet skončí kódem 3 a kód se nevydá.
- Do auditu se zapíše akce `auth.password_reset_admin_code` s typem entity `user`, ID účtu, zdrojem `spravce_na_serveru`, platností a počtem zneplatněných kódů. Akce je v seznamu `AUDIT_ACTIONS` (commit `7ac043973`). Do logu jde jen `password_reset.admin_code_issued` s ID účtu, maskovaným e-mailem a platností.
- Audit se při smazání účtu nemaže, jako většina auditu (výjimku tvoří jen akce ruční glykémie): `user_id` se nastaví na NULL (FK `SET NULL`), ale `entity_id` s číslem bývalého účtu v záznamu zůstává.

<a id="souhra-s-e-mailem"></a>
## Souhra s e-mailovou obnovou

Kód od správce je běžný token obnovy s časem vytvoření v okamžiku vydání. Pokud uživatel do pěti minut po vydání požádá v aplikaci o e-mailový odkaz, server najde tento nepoužitý token, nový nevytvoří a e-mail nepošle; odpověď aplikace zůstane obecná (FIND-D3-990). Kód od správce tím ale dál platí.

## Bezpečnost

Kdo má odkaz, může si nastavit heslo k účtu. Odkaz neukládejte a neposílejte nikomu jinému než majiteli účtu. Výpis terminálu je jediné místo, kde se kód objeví. Když kód vyprší nebo se ztratí, spusťte příkaz znovu; předchozí kód tím přestane platit.

Nové heslo neodpojí spárované hodinky Garmin; jejich přístup platí dál. Obnovujete-li heslo kvůli podezření na únik, požádejte uživatele, aby v aplikaci na stránce **Připojit hodinky** v části **Spárovaná zařízení** odpojil všechna zařízení, která nepoznává ([známý problém V19](../zmeny/zname-problemy.md#spárované-hodinky-zůstanou-připojené-i-po-změně-hesla)).
