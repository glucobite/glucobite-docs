# Záloha objektu nastavení aplikace

[API reference](README.md) · [Exportovaný kontrakt](operace/app_settings.md) · [Technické souvislosti](../technika/obnova-nastaveni.md) · [Serverové symboly](../reference/backend/app-settings.md) · [Autentizace](autentizace.md)

Obě operace používají úplnou cestu **`/api/v1/app-settings` bez koncového lomítka** a běžný přístupový bearer token. Identitu odvozuje `get_current_user`; v těle není oprávnění vybrat jiný účet. Router nemá zvláštní správní roli ani další závislost na souhlasu. Obecná autentizační a provozní omezení se uplatňují mimo vlastní handler.

## PUT `/api/v1/app-settings`

**ID:** `API-ed16bbef4d5f97a5`. Tělo obsahuje povinné `settings` jako JSON objekt. Server tento objekt uloží pro přihlášený účet, **celý nahradí**, neslučuje jednotlivé položky. První zápis vytvoří řádek; existující zachová jeho identitu a přiřadí nové settings.

```json
{
  "settings": {
    "notif_low_enabled": true,
    "notif_low_threshold": 3.9,
    "glucose_unit": "mmol/L"
  }
}
```

To je pouze syntetický příklad tvaru. Jeho odeslání by nahradilo zálohu právě těmito třemi položkami a odstranilo ostatní dříve uložené klíče. Nejde o částečnou změnu ani doporučení uvedeného prahu.

`{settings:{}}` je platný požadavek na prázdnou zálohu. Chybějící settings, null nebo hodnota jiného kořenového typu podléhá chybě vstupní validace 422. Uvnitř slovníku schema neurčuje povolené názvy, rozsahy prahů, povinné vnořené položky, maximální počet klíčů ani typ každé preference. Vnořené null a chybějící pole tedy nejsou dvě rovnocenné operace PATCH: ukládá se dodaný objekt. Ani boolean či číslo v neočekávaném vnořeném poli zde nedostane medicínskou validaci. Globální limity HTTP jsou samostatná provozní vrstva.

Odpověď 200 má `settings` a `updated_at` s časovou zónou. Repository provede flush a refresh, handler commit a další refresh. Po chybě flush/commitu/refresh se nevrací zvláštní úspěšná obálka; výjimka se šíří do běžného zpracování chyb serveru. Klient nemá vyvozovat úspěch z pouhého zahájení požadavku.

Opakování stejného objektu zachová jeho obsah, ale endpoint nemá idempotency key ani smluvně neměnný čas odpovědi. Neexistuje ETag, podmínka očekávané verze či merge konfliktu mezi dvěma telefony. Při souběžném prvním vložení unikátní index na user_id brání dvěma řádkům; repository nemá vlastní obsluhu závodu s následným retry. Reálný souběh PostgreSQL zde nebyl spuštěn.

## GET `/api/v1/app-settings`

**ID:** `API-e3c96b937bc4d2a3`. Bez parametrů, stránkování a filtrů vrátí celý uložený objekt s `updated_at`. Neprovádí zápis ani živé srovnání s telefonem.

Neexistující řádek znamená **404**, `detail: "app_settings_not_found"`. Existující řádek s prázdným objektem vrací 200 s prázdnými settings. Mobilní služba oba stavy vyhodnocuje jako platně prázdnou zálohu. Chyba přihlášení nebo serveru je od této 404 odlišná; údaje pro cizí účet tento handler nenabízí.

```json
{
  "settings": {},
  "updated_at": "2026-10-09T10:00:00Z"
}
```

Čas je syntetický. Skutečný `updated_at` značí serverový čas uloženého objektu, nikoli poslední úspěšnou obnovu telefonu. Odpověď nenese stav místního trezoru, počet obnovovaných klíčů ani informaci o živém senzoru.

## Úložiště a návaznosti

`user_app_settings` má jeden řádek na uživatele chráněný unikátním indexem. `settings` je nenulový JSONB, created/updated jsou časy s pásmem. Cizí klíč user_id deklaruje odstranění při smazání uživatele; skutečné vyšší operace výmazu mají vlastní [popis](../uzivatel/ucet-a-data.md). Tato API nenabízejí historii verzí, retenci starých blobů ani samostatné DELETE.

Server neaplikuje obsah přímo jako všechna nastavení klienta. Mobil sestavuje širší mapu, než jeho pull dovede obnovit; podrobná [tabulka přenosu](../technika/obnova-nastaveni.md#co-se-zalohuje-a-co-se-touto-sluzbou-obnovuje) uvádí každé současné pole. Zdravotní profil a priority zdrojů používají odlišný `/api/v1/profile`. Podobné názvy v nastaveních nejsou důkazem totožného vlastnictví nebo obnovy.

Registrace cest a export OpenAPI byly již kontrolovány v inventuře. Tento významový výklad vznikl úplným přečtením routeru, repository, schémat a souvisejícího modelu. Původní mobilní služba má 93 izolovaných kontrol; nejsou to HTTP, autentizační či databázové testy těchto handlerů.
