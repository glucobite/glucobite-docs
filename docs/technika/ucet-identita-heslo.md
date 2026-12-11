# Účet a identita: načítání, zápis a změna hesla

[Technická příručka](README.md) · [Úplná reference](../reference/mobile/ucet-identita-heslo.md) · [Uživatelský postup](../uzivatel/ucet-a-data.md) · [Serverový profil](profil-a-mereni.md) · [Přihlášení](prihlaseni-mobilu.md)

AccountPage na routě `/account` je editor identity a vstup ke změně hesla. Klinické parametry jsou na jiné profilové obrazovce; export, deaktivace a výmaz účtu patří do Moje data a účet. Tato stránka neposkytuje změnu přihlašovacího e-mailu.

## Odkud se data berou

| Údaj / úkon | Mobilní volání | Význam |
|---|---|---|
| Jméno, příjmení, adresa | ProfileRepository → ProfileApiClient GET `/api/v1/profile` | Vlastní profil účtu |
| E-mail | AccountApiClient GET `/api/v1/auth/me` | Přihlašovací identita, pouze zobrazení |
| Zápis identity | PUT `/api/v1/profile` se třemi poli | Částečná serverová aktualizace, ale všechna tři identitní pole jsou poslána |
| Změna hesla | POST `/api/v1/auth/change-password` | Autentizovaný požadavek se současným a novým heslem |

AccountApiClient používá běžné autentizované Dio. getMe vrací mělkou kopii mapy; netypové tělo či neřetězcové klíče mohou vyhodit chybu. AccountPage z výsledku používá jen email a hodnotu převádí přes toString. Příznaky is_active/is_admin zde nemění rozhraní.

## Načítání a prázdná pole

_load spustí nejprve getProfile a až po něm getMe. Nenulový profil nastaví všechny tři kontroléry přes toString nebo prázdný text. Každé volání má vlastní catch; při chybě nevytvoří žádnou chybovou kartu. Závěrem vypne loading a zpřístupní formulář.

Na čerstvě vytvořené stránce proto může po chybě profilu zůstat prázdný formulář, i když server hodnoty má. E-mailový řádek se neskrývá: při null se ukáže **Nedostupné**. Komentář slibující skrytí řádku neodpovídá build.

Chyba načtení není odlišena od nevyplněné identity příznakem ve stavu. Následné Uložit odešle explicitní first_name/last_name/address, případně všechna prázdná. Serverový ProfileUpdateRequest.blank_to_none prázdno převádí na null a update_profile poslaná pole skutečně nastaví. Tato kombinace může při uložení nečekaně prázdného formuláře vyčistit dřívější hodnoty. Synteticky byl ověřen mobilní payload; serverový účinek zde vychází z přečteného validatoru a smyčky zápisu, nikoli z nového zásahu do skutečné databáze.

Opakované _load s null či chybou nemusí vyčistit již existující hodnoty kontrolérů. Úspěšná načtení a změna účtu také nejsou v této stránce svázány vlastním číslem generace; související ochrany širší aplikace popisuje [síťová vrstva](sitova-vrstva.md).

## Uložení identity

Pole jsou volitelná. Jméno a příjmení po trim dovolují nejvýše 100 jednotek délky Dart String, adresa 255; serverové modely mají vlastní omezení. Odeslání trimuje okraje, nevynucuje pravdivost jména ani existenci adresy.

_saveIdentity po validaci zapne saving, odešle tři hodnoty a při úspěchu zobrazí zelené **Účet uložen**. Při chybě zobrazí červenou zprávu s místním _friendlyError. Finally u mounted vypne saving. Tlačítko je během saving vypnuté, metoda ale nemá vlastní guard; dvě přímé invokace byly v nosiči vykonány souběžně. Běžné opakování skutečným UI tím prokázané není.

Není zde revision/ETag ani konflikt s tím, co mezitím uložila jiná obrazovka nebo zařízení. Poslané prázdno je vědomá hodnota pro vyčištění, nikoli „nechat nezměněné“.

## Změna hesla

Dialog má tři prázdná pole: současné, nové a potvrzení. Tečky v účtovém přehledu jsou pevný maskovací text, nikoli načtené heslo. Jediný přepínač viditelnosti mění maskování všech tří polí.

| Kontrola v telefonu | Meze |
|---|---|
| Současné heslo neprázdné | Správnost ověří server; bez trim |
| Nové nejméně 8 jednotek String | Maximum 128 a blocklist se zde neověřují |
| Nové různé od textu současného | Server odlišnost znovu ověří proti hashi |
| Potvrzení přesně shodné s novým | Do API se neposílá |

_submit před validací smaže starý error, potom odešle přesné current_password/new_password. Při úspěchu zachytí ScaffoldMessenger **před** Navigator.pop a pak oznámí **Heslo bylo změněno**. Při chybě nechá dialog otevřený, nastaví error a submitting=false. Při úspěchu busy neresetuje před zavřením; očekává zánik dialogu.

Tlačítka Zrušit a Změnit jsou během submitting vypnutá. Pole a přepínač viditelnosti se tímto kódem nevypínají. showDialog není doplněn vlastní blokací systémového návratu/bariéry; nelze tvrdit, že disabled Zrušit znemožní všechny cesty opuštění dialogu. Rozběhnutý požadavek není automaticky odvolán pouhým zánikem widgetu.

## Co po změně provede server a co telefon neprovádí

Server ověří současné heslo a odmítne stejné nové, zahashuje nové, zavolá revoke_all_for_user nad obnovovacími tokeny, vytvoří audit auth.password_changed a commitne. Router navíc aplikuje jednotnou heslovou politiku. Dříve vydaný přístupový token touto operací není okamžitě přepsán; odvolaná obnova může později vyžadovat nové přihlášení.

AccountApiClient ani dialog neukládají nové heslo do místního úložiště credentials, nemažou tokeny ani nevyvolají okamžitý logout. Údaje uložené pro ověření zařízení se touto cestou neaktualizují. Jejich obnovení provede úspěšné ruční přihlášení popsané v [LoginPage](prihlaseni-a-aktualizace-ui.md). Pokud již uložené údaje přestanou fungovat, nelze zaměňovat selhání dalšího přihlášení s neúspěchem předchozí potvrzené změny hesla.

## Chybové texty a soukromí

_friendlyError používá nenulový detail z mapy, nebo celé neprázdné textové tělo. Mapová message/error bez detail se zde ztratí za obecnou hláškou spojení, i když důvodem byla serverová validace. Ne-Dio výjimka se převede přímo na text. Společný serverMessageFrom tato obrazovka nepoužívá.

Poznámka o soukromí na obrazovce je UI sdělení, nikoli úplný popis všech cest dat. Identitu lze zahrnout do povolených výstupů či exportů; skutečné vlastnictví, přenosy a kopie řeší [bezpečnost](bezpecnost.md) a [účet a data](../uzivatel/ucet-a-data.md). Samotné vykreslení poznámky nedokazuje chování celé instalace.

## Ověření

41 karet dvou celých modulů; 26/26 kontrol původního klienta, vybraných metod stavu a šesti validátorů. Nosiče pouze zaznamenávají HTTP parametry, repository, zprávy a pořadí navigace; žádný profil, heslo, server či skutečný widget nezměnily. Backendové normalizace a odvolání relací byly pro tuto kapitolu přečteny jako navazující kontext. Vykreslení, tlačítka, systémové Zpět ani skutečné přihlášení po změně nebyly touto sadou ověřeny.
