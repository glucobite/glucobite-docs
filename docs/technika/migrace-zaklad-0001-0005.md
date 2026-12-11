# První migrace serveru: účty, jídla, měření a Garmin

[Technická příručka](README.md) · [Start serveru](start-serveru.md) · [Deset funkcí](../reference/backend/migrace-zaklad-0001-0005.md) · [Pole a omezení](../reference/backend/migrace-zaklad-schema-0001-0005.md) · [Dnešní datový slovník](data/README.md)

Migrace je verzovaný krok změny databázového schématu. Těchto pět souborů je počátkem současného migračního řetězce; jejich těla zůstávají v kódu pro sestavení schématu od začátku a pro výslovný návrat. Nejsou seznamem všech dnešních tabulek ani pokynem přepsat běžící databázi původní podobou z března 2026. Aktuální modely, další revize a datový slovník mají vlastní návazné kapitoly.

## Co jednotlivé revize zajišťují

| Revize a předchůdce | Změna při postupu | Výslovný návrat |
|---|---|---|
| 0001, kořen | Sedm tabulek: účty, refresh tokeny, kategorie, předlohy a aliasy jídel, události jídla a audit | Odstraní všech sedm tabulek v obráceném pořadí FK závislostí |
| 0002 po 0001 | Glykémie a inzulinové dávky | Odstraní nejprve dávky a poté glykémie |
| 0003 po 0002 | Tokeny obnovy hesla a tokenový index | Odstraní explicitní index a tabulku |
| 0004 po 0003 | Připojení Garmin Connect a nullable souhrnné metriky, nejvýše jeden řádek na účet | Odstraní jedinečný index účtu a tabulku |
| 0005 po 0004 | Nullable čas `rate_limited_until` v připojení Garmin | Odstraní tento sloupec a jeho hodnoty |

Je zde deset vlastních funkcí `upgrade`/`downgrade`, žádný explicitní parametr a žádný vlastní callback. Samostatný katalog obsahuje 134 deklarací sloupců, 26 explicitních indexů včetně jednoho unique, 9 CHECK, 12 FK, 9 jedinečných omezení a 11 primárních klíčů. Serverový default je výslovně uveden u 33 sloupců. Pole ani omezení nepřičítáme k počtu funkcí.

## Kudy se skutečně spouští změna schématu

```mermaid
flowchart TD
  A[Start serveru] --> B[Konfigurace Alembicu a configure_logger=false]
  B --> C[Blokující PostgreSQL advisory session lock 4205 / 0]
  C --> D[Executor: command.upgrade na head]
  D --> E[env.py: migrační kontext a vnější transakce]
  E --> F[Alembic vybere dosud neaplikované revize]
  F --> G[upgrade jednotlivých revizí]
  G --> H[Následný seed je samostatný krok pod stejným startup zámkem]
```

Aktuální start nepřivolává všechna těla bez rozlišení při každém běhu. Volá Alembic `upgrade(head)` v pracovním executoru; `env.py` používá vlastní asynchronní loop. Výběr potřebných revizí patří Alembicu a jeho evidenci. Jednotlivé funkce 0001–0005 nemají vlastní `IF NOT EXISTS`, vlastní transakční řízení ani opravu cizího schématu. Přímé zopakování `create_table` není totéž jako opakovaný správný start na již dosaženém head.

Blokující zámek žije na samostatném PostgreSQL spojení a přežije jeho commit. `finally` se pokouší o unlock a commit. Koordinuje startovací cestu, která jej skutečně používá; žádný z pěti souborů tento zámek sám nezískává. Z toho nelze odvodit stejnou ochranu libovolného ručního CLI nebo souběžného downgrade. [Životní cyklus serveru](start-serveru.md) vysvětluje širší spuštění a poruchy.

`configure_logger=false` u aktuálního startupu brání přenastavení loggerů přes Alembic konfiguraci; `env.py` tento atribut respektuje. Migrační funkce samy nedokládají dostupnost následných schedulerů nebo příjem čerstvých měření. Provozní kontrola revize je také odlišná: `_alembic_script_heads` čte uzly na disku a provozní kontrola porovnává s `alembic_version`. Žádné takové DB čtení se při přípravě této dokumentace neprovedlo.

## Datové vztahy a vlastnictví

Účet je přímo nadřazen refresh tokenům, kategoriím, předlohám, jídelním událostem, glykémiím, dávkám, reset tokenům a připojení Garmin. Jejich uvedené FK mají `ON DELETE CASCADE`. Auditní `user_id` má naproti tomu `SET NULL`; také kategoriový odkaz předlohy a odkaz události na předlohu mají `SET NULL`. Aliasy jsou podřízené předloze s `CASCADE`.

To je kontrakt fyzického referenčního zásahu v těchto revizích. Není to celý dnešní proces výmazu účtu, retenční politika ani důkaz filtru měkce smazaných záznamů. `is_deleted` a `deleted_at` pouze ukládají příznak; který dotaz jej uplatní, určuje aktuální čtenář. Textové snapshoty názvu/kategorie jsou samostatné od FK a jejich aktualizace nepřichází automaticky se změnou předlohy.

Jedinečnost `(user_id, idempotency_key)` brání stejné dvojici v jednotlivé tabulce, ale negeneruje HTTP odpověď při opakování a nedělá sama upsert. Ověření identity, aktuálního vlastníka a převodu vstupu patří službám. [API a synchronizace](../api/sync.md) a [datový slovník](data/README.md) popisují dnešní chování nad schématem.

## Jednotky, defaulty a meze interpretace

`glucose_readings.value` má výslovně jednotku mmol/L a původní CHECK 0,5–40,0. `insulin_doses.amount` je v U (IU) s původním CHECK 0,1–300. Jsou to databázové hranice, nikoli osobní cíle nebo návod k dávce. Porce používají vlastní textovou jednotku a CHECK 0,01–2000; nevzniká tím převod na sacharidy. Rozsahy dnešního API a následných revizí se musí posoudit samostatně.

`nullable` znamená možnost chybějící hodnoty. Chybějící Garmin metrika tedy není nula a absence `last_sync_at` není doklad úspěšného stažení. Migrační typ `Float` sám nedefinuje fyziologickou škálu, přesnost senzoru nebo časové okno. Tam, kde původní DDL jednotku neurčuje, to katalog výslovně přiznává a odkazuje na dnešní datové kontrakty; význam se nedoplňuje odhadem z čísla.

`server_default=now()` určuje výchozí vložení, nikoli automatický trigger každého UPDATE. Aktuální ORM může mít vlastní `onupdate`; to není vlastnost přidaná těmito migračními těly. Záznam výslovného serverového defaultu také nepopisuje všechny možnosti automatického generování primárního klíče konkrétního SQL dialektu. Časové sloupce používají `timezone=True`; migrační kód nevybírá pacientovu lokální zónu nebo den.

## Garmin: úložiště, šifrování a omezení požadavků

0004 vytváří připojení **Garmin Connect**, nikoli identitu spárovaného Connect IQ widgetu. Jedinečný index účtu dovoluje nejvýše jeden řádek spojení; neprokazuje úspěšné přihlášení nebo rodinné sdílení. Samotné vytvoření tabulky nekomunikuje s poskytovatelem.

`garmin_token_json` je v DDL typu Text. Tento typ sám nic nešifruje, ale neznamená plaintext dnešních dat: vymezené současné metody `_encrypt_token` a `connect` serializují JSON a ukládají výsledek Fernet šifrování. Při čtení se používá odpovídající decrypt; skutečný token, klíč a konfigurace instalace nebyly otevřeny. Celý provozní kontrakt má [datový kontrakt Garmin připojení](data/integrace.md).

0005 přidává jen časový deadline bez defaultu a bez vlastního naplnění. Současná `_set_rate_limit(user_id,hours=24)` nastaví UTC now plus zadané hodiny a commit, pokud našla řádek. Kontrola a status používají ostré `now < deadline`; při rovnosti už limit není aktivní. Getter nevykoná automatické vymazání prošlého deadline. `_clear_rate_limit` nastaví hodnotu None bez vlastního commitu a commit obstarává jeho caller. Migrace sama neukládá pravidlo 24 hodin, nečeká a neplánuje nový pokus.

## Návrat, porucha a skutečný stav ověření

`downgrade` odstraní uvedené tabulky nebo sloupec i s hodnotami. Není to obnova zálohy ani běžné tlačítko Odpojit, smazání jednoho záznamu nebo rollback uživatelské editace. Pozdější závislosti je třeba posoudit v pořadí celého řetězce; samotné obrácené pořadí uvnitř 0001 je nenahrazuje. [Obnova](../provoz/obnova.md) rozlišuje širší provozní postup a jeho důkazy.

Historické komentáře „no downgrade risk“ a „no data in production yet“ nejsou důkaz dnešní prázdnosti. Také tvrzení z hlavičky 0002, že všechny sloupce jsou nullable nebo mají default, neodpovídá katalogu povinných polí bez explicitního defaultu. Platný výklad výše vychází z těl a současných návazností, nikoli z těchto zjednodušených komentářů.

Při chybě nemá žádná z deseti funkcí vlastní catch, kompenzační kopii nebo retry. Další Python kroky se po výjimce neprovedou; skutečný rollback a zamykání jsou záležitostí vnějšího Alembic/PostgreSQL kontextu. Kód nebyl při psaní importován ani vykonán, nebyla otevřena DB, skutečný účet nebo zařízení. Celé primární zdroje byly zkontrolované 26. října 2026; pět creation diffů má těla přesně shodná s vlastními přečtenými zdroji. [34 syntetických očekávání](../reference/backend/migrace-zaklad-schema-0001-0005.md#migrace-zaklad-priklady) zůstává NOT_EXECUTED, nikoli novým testovacím výsledkem.
