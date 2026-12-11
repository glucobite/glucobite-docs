# Odhlášení a zneplatnění obnovovací relace

[API](README.md) · [Přihlášení a hesla](autentizace.md) · [Přesná reference](../reference/backend/odhlaseni.md) · [Odhlášení v telefonu](../technika/prihlaseni-mobilu.md)

Vlastník: backend / přihlášení. Toto je kontrakt **ověřeného pracovního zdroje U7, backend 1.39.0**. Jeho nasazení zatím není doloženo zdejším ověřením; pro dostupnost na konkrétním serveru platí [evidence verzí](../zmeny/vydani.md). Kontrola 15.10. zahrnula111 izolovaných kontrol vybraných původních těl. Žádný skutečný účet ani DB se nepoužily.

## POST /api/v1/auth/logout

ID API-66ebac9459f05830. Operace odvolává jeden předložený obnovovací token. Neznamená odhlášení všech zařízení, odvolání již vydaného access JWT, smazání účtu ani dokončení místního úklidu telefonu.

| Vstup | Význam a podmínky |
|---|---|
| Cookie refresh_token | Nepovinný string. Neprázdná cookie má přednost před tělem; nemá zde samostatný Pydantic limit délky. |
| JSON refresh_token | Nepovinný string nebo null, nejvýše 1024 znaků. Celé tělo může chybět. Bez trimu; prázdný string je bez tokenu, mezery nejsou. |
| Authorization: Bearer | Nepovinný přístupový token. Použitelný přístup přidává kontrolu, že refresh patří stejnému uživateli. |
| Session / služba | Vlastní závislost pro práci s DB, nikoli podmínka platného Bearer před vstupem do handleru. |

Syntetické tělo pro klienta bez cookie jaru:

~~~json
{"refresh_token":"synteticky-obnovovaci-token"}
~~~

Mobilní AuthApi v aktuálně přečtené cestě posílá Bearer a používá cookie jar; nové tělo neposílá. ForceLogout při odmítnutí přihlášení serverové logout vůbec nevolá. To jsou odlišné klientské cesty.

## Jak se určí vlastník

1. Je-li přítomný Bearer, služba zkusí získat aktivního uživatele běžnou autentizací. Chybějící, nepoužitelný či expirovaný přístup ponechá identitu neznámou. Konkrétně handler zachytí všechny HTTPException a ValueError; jiné chyby propustí.
2. Vybere neprázdnou cookie, jinak hodnotu těla. Bez truthy tokenu přeskočí revokaci i audit.
3. Lookup hledá pouze otisk tokenu. Přijímá i záznam již odvolaný nebo prošlý; neprovádí nové přihlášení.
4. Zná-li uživatele z Bearer, porovná jej s vlastníkem nalezeného refresh. Cizí token ponechá beze změny a zapíše pouze varování.
5. Bez použitelného Bearer rozhoduje držení obnovovacího tokenu: nalezený token se odvolá a audit patří jeho vlastníkovi.
6. Po úspěšném návratu služby smaže cookie v odpovědi a vrátí 200 se zprávou „Odhlášení úspěšné“.

Držení obnovovacího tokenu je v této cestě dostatečné k jeho zneplatnění. Bez použitelného access tokenu server nemá další identitu, vůči níž by vlastnictví porovnal. Větu „nelze odhlásit nikoho jiného“ proto nelze vykládat jako ochranu odcizeného refresh před jeho odvoláním.

## Výsledné větve

| Identita z Bearer | Refresh v DB | Změna a audit |
|---|---|---|
| Známá | Vlastní, dosud neodvolaný | Nastaví revokaci, flush, audit identity, commit |
| Známá | Cizí | Bez revokace, auditu a commitu; varovný log |
| Neznámá | Nalezený, dosud neodvolaný | Revokace, flush, audit vlastníka, commit |
| Známá či neznámá | Odpovídající již odvolaný | Nový audit a commit; bez dalšího flush revokace |
| Známá | Token nenalezen | Audit známé identity a commit |
| Neznámá | Token nenalezen | Bez zápisu a commitu |
| Libovolná | Token nebyl předložen | Služba se přeskočí; bez tohoto auditu |

Běžné dokončení všech větví vrací 200 a maže cookie; odpověď úmyslně neprozrazuje, zda token existoval. Sama 200 proto neprokazuje, že byl odvolán nalezený řádek. Sekvenční opakování drží odvolaný stav, ale může vytvořit další audit. Není to idempotence všech vedlejších účinků.

Jiné aktivní refresh relace stejného účtu zůstávají. Vydané access JWT dále podléhají své expiraci a kontrole aktivního účtu; device JWT mají oddělenou evidenci. Lookup pro odhlášení není použitelný jako kontrola platnosti pro refresh.

## Chyby a transakce

Neplatné tělo, například číslo místo stringu nebo více než 1024 znaků, vede na 422 už před handlerem, i při platné cookie. Handler sám nepoužívá auth dependency, která by odmítla každý chybějící Bearer. OpenAPI přesto uvádí HTTPBearer v security; skutečná nepovinnost plyne z auto_error=False a provedeného ASGI průchodu.

Chyba DB při rozpoznání uživatele není automaticky neplatným přístupem. Běžné neošetřené výjimky z lookup, flush, audit nebo commit se propouštějí a vynechají následné delete_cookie. Služba nemá vlastní rollback; životní cyklus session řídí okolní vrstva. Změna v paměťovém objektu před neúspěšným commitem není důkaz perzistentní revokace.

Handler zachytává jakoukoli HTTPException při rozpoznání přístupu, tedy i hypotetickou 500 vyvolanou touto službou. Izolovaný test tuto hranici potvrdil; nejde o tvrzení, že dnešní běžná autentizace takovou 500 skutečně vytváří.

Operace nemá vlastní limiter nebo idempotency key. Není zde explicitní zámek řádku; skutečné souběžné transakce nebyly otestovány. Síťový výpadek po serverovém commitu může klientovi ponechat nejistý výsledek; místní logout může přesto pokračovat v úklidu.

## Rozsah ověření

Původní handler a jeho dekorátor běžely přes skutečné FastAPI a Pydantic v místním ASGI transportu bez sítě. Metoda služby, nový lookup i hash_token byly převzaty z původního AST; SQLAlchemy vytvořilo skutečný dotaz s jedinou podmínkou otisku. Dotaz se však v DB nevykonal. Identita z Bearer, tokenové řádky, audit a commit byly řízené paměťové náhrady.

Repozitář obsahuje také scénář login → prošlý access → logout → odmítnutý refresh s DB. Jeho existence ani výsledek výše uvedených 111 kontrol nedokládají, že tento databázový scénář proběhl.
