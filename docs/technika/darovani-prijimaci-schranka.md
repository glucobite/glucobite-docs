# Přijímací schránka darovaných dat

Přijímací schránka je samostatný síťový program, který uloží dodaný soubor do objektového úložiště. Produkční modul `darovani-schranka/src/index.js` je určený pro Cloudflare Worker a používá R2 bucket předaný pod názvem `SCHRANKA`. Nejde o nový serverový účet dárce ani o výzkumný importer. [Dárce připraví balíček na svém serveru](darovani-dat-balicky.md), odesílatel jej vloží do schránky a oprávněný příjemce jej může stáhnout pro samostatné výzkumné zpracování.

Platnost: zdrojový snímek z 25. října 2026, verze odpovědi Workeru `0.1.0`. Přečtený README a tematický commit označují implementaci za nenasazenou; tento rozbor neprovedl ani neověřil cloudové nasazení. Skutečný backend, mobil a schránka mají oddělené vydávací doklady. Zdejší verze není potvrzením běžící veřejné adresy. [Provozní postup](../provoz/prijimaci-schranka.md) rozlišuje deklarovanou konfiguraci a její následné ověření.

## Co se kam ukládá

Schránka drží neprůhledné bajty a omezená metadata. Klient vybírá 32 malých hex znaků identifikátoru; příjemce k nim přidá namespace:

| Klíč | Obsah a účel | Kdo s ním pracuje |
|---|---|---|
| `d/<32hex>` | Datový balíček; metadata `delete_hash` a `kind=donation` | Odesílatel vloží, dárce se správným mazacím tokenem nebo admin smaže |
| `r/<32hex>` | Odvolací balíček; `kind=revocation`, případně prázdný `delete_hash` | Odesílatel vloží, admin stáhne a smaže; donor drop DELETE jej nepřijme |
| `q/YYYY-MM-DD` | Text přibližného počtu uploadů pro UTC den | Interní čtení/zápis kvóty; admin API jej nevystavuje |

Stejných 32 znaků pod `d/` a `r/` znamená dva různé objekty. U souboru je HTTP metadata content type `application/octet-stream`; u počítadla `text/plain`. Čas `uploaded` a velikost vrací poskytovatel úložiště jako metadata objektu. Schránka nevytváří vlastní databázi osob, nečte identitu dárce ze zašifrovaného obsahu a nepřiděluje uživatelské účty.

```mermaid
flowchart LR
  S[Server dárce] -->|PUT data nebo odvolání| W[Přijímací Worker]
  W -->|objekt a metadata| R[(R2 schránka)]
  P[Oprávněný příjemce] -->|admin GET| W
  W -->|bajty souboru| P
  P -->|samostatný import| I[Výzkumný importer]
  P -->|admin DELETE po ověření| W
```

Šipka úspěšného uploadu neznamená, že příjemce soubor stáhl, uložil, rozšifroval nebo importoval. Stejně tak vložení odvolacího souboru samo nevymaže již importovaná data. Tuto další fázi vlastní příjemce a jeho nástroje.

## Přesné pořadí uploadu

`handle` rozlišuje metodu a cestu a deleguje do `handleUpload`. Pro dar i odvolání jsou společné tyto kroky:

1. Identifikátor cesty musí být holých 32 malých hex znaků. Upload neprovádí URL percent decoding ani doplnění prefixu. Neplatný identifikátor znamená `400 bad_key`.
2. `Content-Length` je povinná. Přijímají se jen číslice po trim, bezpečné celé číslo a kladná délka do nastaveného limitu včetně rovnosti. Absence nebo chybný text má `411 missing_length`, příliš velká délka `413 too_large`, nula `400 not_age`.
3. Dar vyžaduje `X-GB-Delete-Hash`; u odvolání je hlavička nepovinná, ale uvedená hodnota se kontroluje. Trim a lowercase musí dát 64 hex znaků. Jinak nastává `400 bad_delete_hash`.
4. `head` prověří existenci výsledného klíče. Přítomný objekt vrátí `409 exists` před čtením body. Obsah ani shodu hashe s přítomným objektem tato větev neporovnává.
5. Při kladné kvótě se zachytí UTC den a přečte počítadlo. Hodnota nejméně rovná kvótě vrátí `429 quota_exceeded`.
6. `readBodyLimited` načte skutečné chunky do paměti. Překročení deklarace nebo limitu znamená `413`; kratší dokončený stream `411`. Nadlimitní čtení se pokusí zrušit a reader se následně uvolní.
7. `checkAgeHeader` provede projektový strukturální filtr. Neúspěch znamená `400 not_age`.
8. R2 `put` uloží objekt s metadaty. Teprve potom se zvýší denní počítadlo. Po dokončení obou kroků vrací Worker `201` s klíčem.

Výchozí limit je 26 214 400 bajtů, tedy 25 MiB. Konfigurace `MAX_BYTES=0` neznamená neomezené soubory; vrátí výchozí limit. Samotný upload drží celý deklarovaný soubor v paměti a nemá vlastní timeout. Skutečná platformní paměť, CPU a maximální velikost requestu musí být ověřeny odděleně pro zvolenou službu; zdrojové limity nejsou takovým měřením.

## Co kontrola age skutečně prokazuje

Filtr vyžaduje bajtový typ `Uint8Array`, přesné `age-encryption.org/v1` s LF, tisknutelné ASCII řádky hlavičky a alespoň jednu stanzu s prefixem `-> X25519 `. Zakončovací řádek začíná `--- `, musí mít alespoň jeden další znak a po jeho LF musí zbývat nejméně 32 bajtů. Hlavička se hledá nejvýše v prvních 16 384 bajtech.

To je užší kontrola než úplná specifikace age. Kód nevaliduje Base64 obsahu, úplný tvar argumentů, 43znakovou podobu MAC ani kryptografickou autenticitu a klíč příjemce. I zjevně nekryptografická syntetika může vyhovět těmto podmínkám. **Přijetí schránkou tedy není ověřením, že soubor příjemce rozšifruje.** Rozdíl proti úplnému formátu vyplývá ze srovnání s [primární specifikací age v1.1.0](https://c2sp.org/age@v1.1.0). Schránka sama žádný soukromý klíč nemá a dešifrování neprovádí.

Veřejná upload cesta neověřuje účet odesílatele. Mazací hash slouží následnému prokázání znalosti tokenu pro konkrétní uložený objekt; není podpisem těla nebo jeho integritním hashem. Náhodnost či serverové HMAC odvození identifikátoru se v přijímači neověřuje.

## Kvóta a částečné účinky

`DAILY_QUOTA` je výchozích 500 uploadů za UTC den, společně pro data i odvolání. Explicitní nula přeskočí čtení i zápis počítadla. Neplatný text se vrátí k 500. `q/<den>` se čte zvlášť a po úspěšném put se zvlášť zapisuje `current+1`; chybějící nebo neplatný obsah se interpretuje jako nula.

Mezi těmito operacemi není transakce. Dva requesty mohou přečíst stejné číslo a pozdější zápis jeden přírůstek ztratit. Z kódu nelze odvodit striktní limit, o kolik může při souběhu kvóta přetéct. Den se navíc vybírá před čtením body, takže upload dokončený po půlnoci zůstane započtený k dříve zachycenému dni. Smazání souboru počítadlo nesnižuje.

Existence se také kontroluje samostatným `head` před nepodmíněným `put`. Vstupní komentář předpokládá totožný obsah při souběhu stejného klíče, kód však totožnost neověřuje a nepředává atomickou podmínku `onlyIf`. Silná konzistence jednotlivých R2 operací z dvojice volání transakci neudělá. [Oficiální R2 model konzistence](https://developers.cloudflare.com/r2/reference/consistency/) a [Workers API](https://developers.cloudflare.com/r2/api/workers/workers-api-reference/) rozlišují tyto operace a podmíněné zápisy.

`put` může úspěšně skončit a následný zápis počítadla selhat. Vnější catch potom vrátí `500 internal`, přestože soubor už leží v bucketu. Opakování u stejného klíče může vrátit `409 exists`. Skutečný serverový odesílatel přijímá `201` i `409 exists` jako úspěch bez porovnání uloženého obsahu. Tato společná hranice je evidována jako podmíněný nález `FINDING-DONATION-DROPBOX-PARTIAL`; žádný skutečný incident nebo cloudový souběh zde nebyl proveden.

## Mazání a administrace

Donor `DELETE /v1/drop/{key}` dekóduje cestu a připustí holý hex, `d/hex` i zakódované lomítko. Chybějící objekt, chybný klíč a nesprávný token mají stejnou `404 not_found` odpověď. Token se trimuje a převádí na lowercase, musí mít 2 až 256 hex znaků. Kanonický otisk je SHA-256 UTF-8 textu; při sudé délce je podporována i kompatibilní varianta SHA-256 dekódovaných bajtů. Serverový běžný token má samostatné HMAC odvození a tuto širší syntaxi přijímače nepotřebuje.

Po ověření metadat z `head` se provede `delete` a vrátí `204`. Není zde atomické svázání ověřeného objektu s pozdějším smazáním. Sjednocená chybová odpověď neznamená změřenou shodnou dobu všech větví. Funkce `constantTimeEqual` nevrací při prvním rozdílu obsahu, ale samotný JS loop není důkazem časové konstantnosti celého HTTP průchodu.

Admin cesty používají společný `ADMIN_TOKEN`: kód vyžaduje řetězec nejméně 16 znaků, README doporučuje nejméně 32. Hlavička musí mít přesné schéma `Bearer`; prostředí se netrimuje. Bez platného admina je odpověď `401` před rozlišením podcesty a metody. Admin může listovat jen `d/` či `r/`, stáhnout konkrétní objekt a samostatně jej smazat. Seznam ukazuje jen key/size/uploaded a cursor, nikoli mazací hash.

Stažení nic automaticky nemaže. Samotná admin DELETE neověřuje, že příjemce předtím soubor bezpečně uložil nebo rozšifroval. Takové pořadí zajišťuje navazující klient `vyzkum/schranka/vyzvedni.py`: kontroluje klíč, velikost, lokální konflikt, zápis a opětovný hash; při požadavku mazání vyžaduje identitu a úspěšné rozšifrování. Jeho `smazano` zahrnuje i úspěšně přijatou odpověď `404`, takže čítač není důkazem, že právě tento pokus fyzicky odstranil existující objekt. Celý výzkumný import je další samostatná fáze.

## Deklarovaná konfigurace

Následující hodnoty patří veřejnému `wrangler.toml` a kódu, nikoli zjištěnému skutečnému prostředí. Admin secret je v souboru jen zmíněný komentářem.

| Klíč | Deklarace a typ | Účel a účinnost |
|---|---|---|
| `name` | "glucobite-darovani-schranka"; String | Jméno deklarované Worker komponenty. Uplatnění při případném nasazení; nic se zde nenasazuje. |
| `main` | "src/index.js"; Relativní cesta | Ukáže na produkční modul, který neimportuje falešný R2 helper. Určuje případný entrypoint bundleru/deploymentu; není spuštěným programem. |
| `compatibility_date` | "2025-10-01"; Datum YYYY-MM-DD | Vybere deklarovaný kompatibilitní rámec platformy. Skutečné platformní použití při nasazení se neověřovalo. |
| `workers_dev` | true; Bool | Deklaruje dostupnost workers.dev varianty při případném nasazení. Neprokazuje vznik URL nebo její zapnutí v konkrétním účtu. |
| `preview_urls` | false; Bool | Deklaruje vypnutí preview URL. Skutečné dashboard nastavení nebylo otevřeno. |
| `logpush` | false; Bool | Deklaruje vypnutí Logpush. Není důkazem skutečného poskytovatelova logování či všech síťových metadat. |
| `observability.enabled` | false; Bool | Deklaruje vypnutí Worker observability. Případný provoz musí být ověřen samostatně; test čte jen text. |
| `observability.logs.enabled` | false; Bool | Deklaruje vypnutí Worker logů. Samotný TOML neověřuje cloudovou účinnost ani změny mimo repo. |
| `observability.logs.invocation_logs` | false; Bool | Deklaruje vypnutí invocation logů. Neopravňuje tvrdit, že poskytovatel nevidí zdrojové síťové údaje. |
| `MAX_BYTES` | "26214400"; Text převedený na počet bajtů | Omezí jeden upload a zveřejní max_bytes v health. Čte se pro request; Worker payload drží celý v paměti. |
| `DAILY_QUOTA` | "500"; Text převedený na počet uploadů za UTC den | Zapne přibližné globální počítání darů i odvolání. Není atomické read-modify-write ani zaručená kapacita free tieru. |
| `r2_buckets.binding` | "SCHRANKA"; String názvu env bindingu | Předá bucket metodám používajícím env.SCHRANKA. Skutečné vytvoření a oprávnění bucketu nejsou provedené. |
| `r2_buckets.bucket_name` | "glucobite-darovani-schranka"; String | Deklaruje jméno bucketu pro binding. Nedokládá existenci bucketu, obsah ani nastavený lifecycle. |
| `r2_buckets.jurisdiction` | "eu"; String | Deklaruje požadovanou jurisdikci R2 vazby. Neověřuje skutečné vytvoření bucketu, TLS cestu nebo právní závěr o zpracování. |
| `ADMIN_TOKEN` | není aktivně vyplněn; secret; Secret řetězec | Ochrání společné admin list/get/delete. TOML jej pouze komentuje; žádná aktuální hodnota nebo provider secret se nečetly. |

Nastavení env a bindingů jsou konfigurační vstupy; chybějící bucket se v health neověřuje. Přibližná kvóta a size guard mají přesné větve výše. Pevné konstanty modulu jsou jednotlivě popsané v referenci.

## Soukromí a stav ověření

Zdroj Workeru nečte `request.cf` ani hlavičky IP a nevolá `console`. Neukládá cookie či CORS hlavičky. Veřejný TOML deklaruje vypnuté Logpush a observability. To se nesmí změnit na tvrzení, že poskytovatel nevidí síťové údaje nebo že skutečný cloudový účet nemá jiné logy. Pseudonymizace dat, příjemcův klíč a právní podklady patří do širšího [toku darování](../uzivatel/darovani-dat.md).

Popsáno je všech 30 jednotek Workeru, 13 jednotek testového úložiště a 67 jednotek testového souboru. [Worker reference](../reference/schranka/worker.md) a [testová reference](../reference/schranka/testy-a-falesne-r2.md) mají individuální karty. Pasivní AST nad třemi přesnými texty proběhlo jednou; žádný jejich import, test, HTTP, bucket, npm, Wrangler nebo deployment nebyl spuštěn. Syntetické příklady a plán snímků mají samostatně uvedený neprovedený stav.
