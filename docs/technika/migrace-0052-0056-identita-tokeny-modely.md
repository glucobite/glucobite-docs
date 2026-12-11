# Jak navazují migrace 0052–0056

[Reference deseti funkcí](../reference/backend/migrace-0052-0056-identita-tokeny-modely.md) obsahuje přesné sloupce, defaulty, indexy a oba směry. Jde o serverový Alembic úsek `0051 → 0052 → 0053 → 0054 → 0055 → 0056`, nikoli návod k vykonání nad DB.

## Nullable profil a modelový snapshot

0052 přidá tři dobrovolná identitní pole a `carbs_max_g`. I tento číselný sloupec dovoluje `NULL`; serverový default 500 není clamp nebo SQL CHECK. Nevzniká nový validátor či klinické schválení limitu. Směr dolů odstraní všechny čtyři sloupce v opačném pořadí bez uchování hodnot.

0056 přidá pouze místa pro hodnotu sacharidů a její čas na dávce. Obě pole jsou nullable bez defaultů a historického backfillu. Z vytváření sloupců nelze odvodit, že každá runtime linkovací cesta hodnotu skutečně naplnila; [párovací služba](../reference/backend/parovani-davek.md) má vlastní kontrakt.

## Jednorázový převod tokenů

0053 nejprve přidá nullable digestový sloupec a neunikátní index. Přes `fetchall` vybírá všechny tokeny odlišné od SQL `NULL`, počítá po řádcích UTF-8 SHA256 digest a ukládá jej parametrizovaným UPDATE podle ID. Nefiltruje expiraci ani revokaci; prázdný řetězec odlišný od SQL `NULL` zůstává ve výběru a nemá vlastní catch nebo dávkování výsledků. Tento výpočet se pro dokumentaci neprováděl.

Teprve potom povolí `NULL` v původním sloupci a globálním UPDATE jej nastaví na `NULL` ve všech řádcích. Tabulkové řádky se přímo nemažou, ale plaintext zmizí. Při směru dolů zanikne digestový index a sloupec; nullable nastavení původního tokenu zůstane a plaintext se z žádné kopie neobnoví.

Záměr zachovat odkazy vyžaduje kompatibilní runtime validaci. Zdrojová migrace není provedený HTTP test nebo kryptografická bezpečnostní aprobace.

## Připojení Libre a shadow evidence

0054 vytváří prázdnou tabulku připojení s unique uživatelem a FK CASCADE. Textové sloupce se jménem `enc_*` samy nic nešifrují; příznak aktivace s defaultem true nic nepřihlašuje. Tělo nedokládá kontinuální poller nebo data bez mezer. Pevný hostový default je v této příručce pouze strukturálně popsán.

0055 vytváří prázdnou tabulku predikce a její skutečnosti. Unique dvojice uživatel/čas rozhodnutí není unique podle modelu a neposkytuje sama insertovou ON CONFLICT politiku. Partial index vybírá jen řádky s `actual_filled_at IS NULL`, bez závislosti na konkrétní hodnotě `actual_cgm`.

Komentářové omezení shadow provozu není SQL kontrola vlastníka ani garance správné predikce. Migrace nevytváří CHECK horizontu či intervalů, nevolá model a nezaplňuje hodnoty. Směry dolů ruší indexy a celé odpovídající tabulky bez archivace. Zrušení tabulky není explicitní logout nebo zastavení samostatné runtime úlohy.

## Zdrojový důkaz a skutečné nasazení

Nula výsledků z DB byla při tvorbě dokumentace načtena. Pevné zdrojové identifikátory se neopisují; úplná struktura sloupců a omezení je doložena bezpečnými podklady. Přijaté runtime modely nebyly znovu body-reviewovány.

Downgrade není automatický rollback neúspěšné transakce. Konkrétní atomicita, oprávnění a skutečné nasazení se řídí běhovým prostředím, které nebylo spuštěno. Všechny příklady jsou `NOT_EXECUTED`.
