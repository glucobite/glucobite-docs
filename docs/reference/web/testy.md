# Testy webu: scénáře a vlastní pomocníky

[Reference](../README.md) · [API odběru](../../api/web-odber.md)

Oba původní soubory obsahují 25 testovacích případů a21 vlastních pomocníků. Původní sada prošla 25/25 dne 13.října2026 s dodatečně zakázanou reálnou sítí. Jeden test může obsahovat více assertions; nepřičítají se zvlášť. Žádný skutečný e-mail nebo Cloudflare nebyly použity.

## `Web-GlucoBite/test/odber.test.js` — celý modul

<a id="symbol-304549137445d612"></a>
### `pozadavek`

Identita `SYMBOL-304549137445d612`; zdroj `Web-GlucoBite/test/odber.test.js:25`.

```javascript
(telo, { origin = ORIGIN, typ = "application/json", surove = null } = {}) =>
```

Vytvoří syntetický POST Request pro /api/odber s volitelným Origin, typem a doslovným tělem. Při surove=null JSON serializuje předané tělo; prázdný doslovný řetězec zachová. Síť nevolá.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-3211ac357e456f25"></a>
### `falesnaSit`

Identita `SYMBOL-3211ac357e456f25`; zdroj `Web-GlucoBite/test/odber.test.js:33`.

```javascript
({ turnstile = { success: true, hostname: "glucobite.app", action: "odber_novinek" }, brevo = () => new Response(null, { status: 201 }) } = {}) =>
```

Vytvoří nové pole zaznamenaných volání a fetchFn s nastavitelnými odpověďmi Turnstile a Brevo. Výchozí ověření uspěje a Brevo vrací 201; stav neuniká mezi samostatnými konstrukcemi.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-ff7cced8d833f6d7"></a>
### `falesnaSit.callback#1`

Identita `SYMBOL-ff7cced8d833f6d7`; zdroj `Web-GlucoBite/test/odber.test.js:33`.

```javascript
() =>
```

Výchozí poskytovatel vrátí prázdnou Response 201 pro úspěšné předání Brevo. Neodesílá skutečný e-mail.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-2fe21e044ed7b472"></a>
### `falesnaSit.fetchFn`

Identita `SYMBOL-2fe21e044ed7b472`; zdroj `Web-GlucoBite/test/odber.test.js:35`.

```javascript
async (url, volby) =>
```

Zaznamená URL a volby. URL obsahující turnstile dostane syntetický JSON 200, ostatní zavolají dodaný brevo callback. Výjimka callbacku propaguje původní obsluze.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-3fd6798ec2a6d8e6"></a>
### `test::odber_platna_zadost_preda_Brevo_DOI_s_pevnou_konfiguraci_2026_10_04`

Identita `SYMBOL-3fd6798ec2a6d8e6`; zdroj `Web-GlucoBite/test/odber.test.js:43`.

```javascript
async () =>
```

202 a přesná normalizovaná adresa, pevný endpoint, klíč, seznam 7, šablona 3, redirect a verze souhlasu; dvě zaznamenaná externí volání.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-7854b039e389381d"></a>
### `test::odber_odpoved_ma_bezpecnostni_hlavicky_a_no_store_2026_10_04`

Identita `SYMBOL-7854b039e389381d`; zdroj `Web-GlucoBite/test/odber.test.js:62`.

```javascript
async () =>
```

Odpověď má no-store, noindex, nosniff a frame-ancestors none.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-16d91af0cec840e5"></a>
### `test::odber_vypnuty_vypinacem_nic_nevola_2026_10_04`

Identita `SYMBOL-16d91af0cec840e5`; zdroj `Web-GlucoBite/test/odber.test.js:71`.

```javascript
async () =>
```

undefined, false, TRUE a1 jako hodnoty přepínače vracejí 503 vypnuto a žádné externí volání.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-3a4d778fb973920c"></a>
### `test::odber_odmitne_pred_volanim_site_cizi_origin_typ_pole_navic_bez_souhlasu_2026_10_04`

Identita `SYMBOL-3a4d778fb973920c`; zdroj `Web-GlucoBite/test/odber.test.js:81`.

```javascript
async () =>
```

Deset neplatných variant Origin/typu/klíče/souhlasu/adresy/tokenu/JSON skončí očekávanými 403/415/400 před sítí.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-6e717f9ca150979a"></a>
### `test::odber_limit_skutecne_prectenych_bajtu_i_bez_Content_Length_2026_10_04`

Identita `SYMBOL-6e717f9ca150979a`; zdroj `Web-GlucoBite/test/odber.test.js:103`.

```javascript
async () =>
```

Stream bez Content-Length překračující MAX_TELO skončí 413 bez externího volání.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-f9822abba8e9961f"></a>
### `test::odber_limit_skutecne_prectenych_bajtu_i_bez_Content_Length_2026_10_04.start`

Identita `SYMBOL-f9822abba8e9961f`; zdroj `Web-GlucoBite/test/odber.test.js:107`.

```javascript
start(ovladac)
```

Naplní syntetický ReadableStream jedním UTF-8 blokem nad limit a uzavře jej. Ověřuje skutečné bajty bez Content-Length, nikoli síťový server.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-c9a0c1c63b30fb16"></a>
### `test::odber_past_na_roboty_vrati_stejny_uspech_a_nic_nevola_2026_10_04`

Identita `SYMBOL-c9a0c1c63b30fb16`; zdroj `Web-GlucoBite/test/odber.test.js:121`.

```javascript
async () =>
```

Vyplněné web vrátí 202 a {ok:true}, žádná síť.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-e3d63ad54ea31c63"></a>
### `test::odber_turnstile_neuspech_nebo_cizi_hostname_ci_akce_nevola_Brevo_2026_10_04`

Identita `SYMBOL-e3d63ad54ea31c63`; zdroj `Web-GlucoBite/test/odber.test.js:129`.

```javascript
async () =>
```

success=false, cizí hostname a jiná action vedou na 400 overeni a pouze jedno ověřovací volání.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-59f893a92a2abbe7"></a>
### `test::odber_chybejici_konfigurace_je_fail_closed_2026_10_04`

Identita `SYMBOL-59f893a92a2abbe7`; zdroj `Web-GlucoBite/test/odber.test.js:144`.

```javascript
async () =>
```

Chybějící secret/key/ID, nečíselné ID, nulová šablona a neznámý režim vracejí 503 bez sítě.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-08d5aab27fded2f2"></a>
### `test::odber_simulace_overi_Turnstile_ale_Brevo_nevola_2026_10_04`

Identita `SYMBOL-08d5aab27fded2f2`; zdroj `Web-GlucoBite/test/odber.test.js:161`.

```javascript
async () =>
```

Simulace bez Brevo klíče po ověření vrátí 202, zaznamená jen Turnstile.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-15fff8eb5398cb09"></a>
### `test::odber_duplicitni_kontakt_vrati_stejnou_odpoved_jako_novy_2026_10_04`

Identita `SYMBOL-15fff8eb5398cb09`; zdroj `Web-GlucoBite/test/odber.test.js:170`.

```javascript
async () =>
```

Provider duplicate_parameter má stejný 202 JSON jako běžné přijetí.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-38da90970f63498c"></a>
### `test::odber_duplicitni_kontakt_vrati_stejnou_odpoved_jako_novy_2026_10_04.brevo`

Identita `SYMBOL-38da90970f63498c`; zdroj `Web-GlucoBite/test/odber.test.js:172`.

```javascript
() =>
```

Vrátí 400 duplicate_parameter, aby test ověřil jednotnou 202 odpověď bez prozrazení existujícího kontaktu.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-3ac35b23f483bbfd"></a>
### `test::odber_chyba_Brevo_nebo_vypadek_site_netvrdi_uspech_a_neopakuje_2026_10_04`

Identita `SYMBOL-3ac35b23f483bbfd`; zdroj `Web-GlucoBite/test/odber.test.js:179`.

```javascript
async () =>
```

Provider 401 a500 znamenají 502 doruceni; včetně ověření přesně dvě volání, bez retry.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-42e79d28d36e6844"></a>
### `test::odber_chyba_Brevo_nebo_vypadek_site_netvrdi_uspech_a_neopakuje_2026_10_04.callback#1`

Identita `SYMBOL-42e79d28d36e6844`; zdroj `Web-GlucoBite/test/odber.test.js:181`.

```javascript
() =>
```

Vrátí 401 unauthorized jako první běžné odmítnutí poskytovatele; očekává se 502 a jediný provider pokus.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-1622c86466fdac9d"></a>
### `test::odber_chyba_Brevo_nebo_vypadek_site_netvrdi_uspech_a_neopakuje_2026_10_04.callback#2`

Identita `SYMBOL-1622c86466fdac9d`; zdroj `Web-GlucoBite/test/odber.test.js:182`.

```javascript
() =>
```

Vrátí prázdnou 500 odpověď jako druhý neúspěch; parsování selže, ale aplikace stále vrátí řízené 502 bez retry.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-91c1b26c4571ba82"></a>
### `test::odber_denni_limit_Brevo_vrati_vlastni_kod_jen_kdyz_je_potvrzeny_2026_10_06`

Identita `SYMBOL-91c1b26c4571ba82`; zdroj `Web-GlucoBite/test/odber.test.js:193`.

```javascript
async () =>
```

not_enough_credits při 400 i402 dává 503 limit_dne; invalid_parameter dává doruceni.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-db5fe5db268e2611"></a>
### `test::odber_denni_limit_Brevo_vrati_vlastni_kod_jen_kdyz_je_potvrzeny_2026_10_06.callback#1`

Identita `SYMBOL-db5fe5db268e2611`; zdroj `Web-GlucoBite/test/odber.test.js:196`.

```javascript
() =>
```

Vrátí 400 s not_enough_credits pro ověření 503 limit_dne podle kódu, nikoli pouze HTTP statusu.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-49f757ebb34858f6"></a>
### `test::odber_denni_limit_Brevo_vrati_vlastni_kod_jen_kdyz_je_potvrzeny_2026_10_06.callback#2`

Identita `SYMBOL-49f757ebb34858f6`; zdroj `Web-GlucoBite/test/odber.test.js:197`.

```javascript
() =>
```

Vrátí 402 s not_enough_credits; stejný provider kód má stejné řízené omezení jako u400.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-31db1425b13acc99"></a>
### `test::odber_denni_limit_Brevo_vrati_vlastni_kod_jen_kdyz_je_potvrzeny_2026_10_06.brevo`

Identita `SYMBOL-31db1425b13acc99`; zdroj `Web-GlucoBite/test/odber.test.js:206`.

```javascript
() =>
```

Vrátí 400 invalid_parameter jako negativní kontrolu: tento stav se nesmí pojmenovat vyčerpaným limitem.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-25dbac5a90a932b8"></a>
### `test::odber_jiny_402_od_Brevo_neni_vycerpany_limit_2026_10_06`

Identita `SYMBOL-25dbac5a90a932b8`; zdroj `Web-GlucoBite/test/odber.test.js:211`.

```javascript
async () =>
```

402 account_under_validation zůstává 502 doruceni.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-5295b27a4aafa2c7"></a>
### `test::odber_jiny_402_od_Brevo_neni_vycerpany_limit_2026_10_06.brevo`

Identita `SYMBOL-5295b27a4aafa2c7`; zdroj `Web-GlucoBite/test/odber.test.js:213`.

```javascript
() =>
```

Vrátí 402 account_under_validation. Test očekává obecné 502 doruceni, nikoli 503 limit_dne.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-e6d04bae5d1cd428"></a>
### `test::odber_timeout_nebo_vypadek_spojeni_je_nejisty_vysledek_a_neopakuje_2026_10_06`

Identita `SYMBOL-e6d04bae5d1cd428`; zdroj `Web-GlucoBite/test/odber.test.js:219`.

```javascript
async () =>
```

Error i AbortError z Brevo znamenají 504 nejiste a žádné opakování. Skutečný časovač tato zkouška neměří.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-fc545fbd33ad4ee4"></a>
### `test::odber_timeout_nebo_vypadek_spojeni_je_nejisty_vysledek_a_neopakuje_2026_10_06.callback#1`

Identita `SYMBOL-fc545fbd33ad4ee4`; zdroj `Web-GlucoBite/test/odber.test.js:221`.

```javascript
() =>
```

Vyvolá Error pro synteticky nedostupnou síť. Test ověřuje 504 nejiste a nepřítomnost opakování.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-3f93fda7d01b874d"></a>
### `test::odber_timeout_nebo_vypadek_spojeni_je_nejisty_vysledek_a_neopakuje_2026_10_06.callback#2`

Identita `SYMBOL-3f93fda7d01b874d`; zdroj `Web-GlucoBite/test/odber.test.js:222`.

```javascript
() =>
```

Vyvolá DOMException s názvem AbortError. Nenastavuje skutečný pětisekundový timer; testuje překlad již vzniklého přerušení.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-c61c7a013c1c5446"></a>
### `test::odber_limit_pozadavku_vrati_429_a_nic_nevola_2026_10_04`

Identita `SYMBOL-c61c7a013c1c5446`; zdroj `Web-GlucoBite/test/odber.test.js:233`.

```javascript
async () =>
```

Náhradní rate limit success=false zastaví request na 429 bez sítě.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-ee180b68cb6e28d6"></a>
### `test::odber_limit_pozadavku_vrati_429_a_nic_nevola_2026_10_04.limit`

Identita `SYMBOL-ee180b68cb6e28d6`; zdroj `Web-GlucoBite/test/odber.test.js:235`.

```javascript
async () => (
```

Asynchronně vrátí success=false místo distribuovaného rate limit bindingu. Test dokládá reakci na odmítnutí, nikoli přesnou distribuci limitu v Cloudflare.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-f55dc5573e565e53"></a>
### `test::odber_do_logu_nejde_email_ani_token_2026_10_04`

Identita `SYMBOL-f55dc5573e565e53`; zdroj `Web-GlucoBite/test/odber.test.js:241`.

```javascript
async () =>
```

Chybová větev loggeru neobsahuje syntetický e-mail, token ani oba tajné testovací klíče; logger je obnoven.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-b0a8830d2f1c3d2c"></a>
### `test::odber_do_logu_nejde_email_ani_token_2026_10_04.callback#1`

Identita `SYMBOL-b0a8830d2f1c3d2c`; zdroj `Web-GlucoBite/test/odber.test.js:244`.

```javascript
(...argy) =>
```

Zachytí argumenty console.log spojené mezerou do pole řádků. Původní logger se vrací ve finally nadřazeného testu.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-a36c8634555f924c"></a>
### `test::odber_do_logu_nejde_email_ani_token_2026_10_04.brevo`

Identita `SYMBOL-a36c8634555f924c`; zdroj `Web-GlucoBite/test/odber.test.js:246`.

```javascript
() =>
```

Vrátí prázdnou 500 odpověď, aby vznikla chybová logovací větev a bylo možné zkontrolovat absenci syntetických tajemství.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-2a66962433b286e4"></a>
### `test::normalizace_emailu_nemeni_tecky_ani_plus_2026_10_04`

Identita `SYMBOL-2a66962433b286e4`; zdroj `Web-GlucoBite/test/odber.test.js:253`.

```javascript
() =>
```

Trim/lowercase zachová tečky a plus; příliš krátká, chybná, řídicími znaky zasažená a neřetězcová hodnota vrátí null.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-8065bcc4c698644a"></a>
### `test::worker_neznama_API_cesta_vrati_404_JSON_a_ne_stranku_2026_10_04`

Identita `SYMBOL-8065bcc4c698644a`; zdroj `Web-GlucoBite/test/odber.test.js:261`.

```javascript
async () =>
```

Neznámé API je 404 JSON; GET odběru 405, ne statické HTML.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-63565c3020a9d5a0"></a>
### `test::worker_neznama_API_cesta_vrati_404_JSON_a_ne_stranku_2026_10_04.fetch`

Identita `SYMBOL-63565c3020a9d5a0`; zdroj `Web-GlucoBite/test/odber.test.js:262`.

```javascript
async () =>
```

Připraví hypotetickou statickou HTML 200 odpověď pro ASSETS. Správná testovaná API větev jej nepoužije; jeho přítomnost odhaluje záměnu API za aktiva.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

## `Web-GlucoBite/test/domeny.test.js` — celý modul

<a id="symbol-ce6b7c80939ab6c1"></a>
### `test::worker_vstupni_soubor_exportuje_jen_default_jinak_runtime_nenastartuje_2026_10_04`

Identita `SYMBOL-ce6b7c80939ab6c1`; zdroj `Web-GlucoBite/test/domeny.test.js:8`.

```javascript
() =>
```

Modul exportuje jen default a jeho fetch je funkce. Nejde o spuštění workerd v této zkoušce.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-20c39e8cdd032c44"></a>
### `fetch`

Identita `SYMBOL-20c39e8cdd032c44`; zdroj `Web-GlucoBite/test/domeny.test.js:14`.

```javascript
async (pozadavek) =>
```

Syntetický ASSETS.fetch vrátí HTML 200 s pathname požadavku a Content-Type text/html. Umožňuje odděleně prověřit obal hlaviček a přesměrování bez disku či sítě.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-9901e31bd4ec2376"></a>
### `test::chybova_odpoved_assetu_se_nesmi_ulozit_jako_immutable_2026_10_13`

Identita `SYMBOL-9901e31bd4ec2376`; zdroj `Web-GlucoBite/test/domeny.test.js:16`.

```javascript
async () =>
```

ASSETS 404 s původním immutable dostane no-store; ASSETS 200 si immutable zachová. Ověřuje původní Worker s náhradami obou odpovědí bez skutečného prohlížeče.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-3a8134915988c723"></a>
### `test::chybova_odpoved_assetu_se_nesmi_ulozit_jako_immutable_2026_10_13.fetch`

Identita `SYMBOL-3a8134915988c723`; zdroj `Web-GlucoBite/test/domeny.test.js:19`.

```javascript
async () =>
```

ASSETS_404.fetch vrátí syntetické HTML 404 s roční immutable cache. Je vstupem regresního testu, který očekává přepis na no-store.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-0103892e86ece59d"></a>
### `test::chybova_odpoved_assetu_se_nesmi_ulozit_jako_immutable_2026_10_13.fetch#2`

Identita `SYMBOL-0103892e86ece59d`; zdroj `Web-GlucoBite/test/domeny.test.js:25`.

```javascript
async () =>
```

ASSETS_OK.fetch vrátí syntetickou CSS 200 odpověď s immutable cache. Druhý stejně pojmenovaný callback v jednom testu má odlišenou stabilní pořadovou identitu; kontroluje zachování úspěšné cache.

**Účinky, chyby a čas:** Jen testovací prostředí, bez skutečné sítě nebo úložiště; výjimky zachytává nadřazený test.

**Návaznosti a ověření:** Používá příslušný pojmenovaný scénář; původní Node test runner.

<a id="symbol-7a984b76d8e88bb2"></a>
### `test::domeny_cz_a_www_presmeruji_301_na_glucobite_app_i_s_cestou_2026_10_04`

Identita `SYMBOL-7a984b76d8e88bb2`; zdroj `Web-GlucoBite/test/domeny.test.js:31`.

```javascript
async () =>
```

Tři alternativní hostitele přesměrují 301 se zachováním /soukromi?x=1.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-2767a26c72fd122d"></a>
### `test::domeny_hlavni_adresa_neni_presmerovana_a_ma_bezpecnostni_hlavicky_2026_10_04`

Identita `SYMBOL-2767a26c72fd122d`; zdroj `Web-GlucoBite/test/domeny.test.js:39`.

```javascript
async () =>
```

Hlavní doména vrací 200 s CSP, HSTS, nosniff a no-referrer; CSP neobsahuje unsafe-inline.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-980690daa715fb9a"></a>
### `test::domeny_stranka_potvrzeno_je_noindex_a_no_store_2026_10_04`

Identita `SYMBOL-980690daa715fb9a`; zdroj `Web-GlucoBite/test/domeny.test.js:49`.

```javascript
async () =>
```

Přesná /potvrzeno má noindex a no-store.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-fa3cbf740327d6d5"></a>
### `test::domeny_stranka_odhlaseno_je_noindex_a_no_store_2026_10_05`

Identita `SYMBOL-fa3cbf740327d6d5`; zdroj `Web-GlucoBite/test/domeny.test.js:55`.

```javascript
async () =>
```

Přesná /odhlaseno i .html varianta mají noindex a no-store.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.

<a id="symbol-242cd554e0d42270"></a>
### `test::domeny_presmerovani_plati_i_pro_API_aby_formular_nebezel_na_ciziho_hostitele_2026_10_04`

Identita `SYMBOL-242cd554e0d42270`; zdroj `Web-GlucoBite/test/domeny.test.js:63`.

```javascript
async () =>
```

POST odběru na .cz se přesměruje 301 před obsluhou API.

**Účinky, chyby a čas:** Node runner vyvolá testovací callback; chyba assertion způsobí neúspěch. Síť a ASSETS jsou výslovné náhrady.

**Návaznosti a ověření:** Původní sada z13.října prošla 25/25; podrobnosti a meze uvádí technická kapitola webu.
