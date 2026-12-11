# LogoutRequest

[Odhlášení](../odhlaseni.md) · [Operace auth](../operace/auth.md)

Pydantic tělo pracovního zdroje U7, backend 1.39.0. Celé tělo lze vynechat.

| Pole | Typ | Povinnost a význam |
|---|---|---|
| refresh_token | string nebo null | Nepovinné, default null, maximálně 1024 znaků; použije se pouze bez neprázdné cookie stejného jména. |

Nevyplněné/null/prázdné pole nevyvolá službu odvolání. Mezery se neodstraňují. Neplatné tělo vrací 422 před handlerem, i při platné cookie. Schéma nemá vlastní zápis nebo síť. Vygenerovaný kontrakt byl převzat ze skutečného izolovaného routeru; nasazení samostatně.
