# KontaktResponse

[API kontaktu](../kontakt.md) · [Schémata](README.md)

Aktuální Pydantic model má tři nepovinná nullable textová pole s výchozím `null`. `email` nemá formát `EmailStr`. Následuje ručně přepsaný tvar modelu podle zdroje; nejde o nově importem celé aplikace vygenerovaný OpenAPI export.

```json
{
  "properties": {
    "email": {
      "anyOf": [{"type": "string"}, {"type": "null"}],
      "default": null,
      "title": "Email"
    },
    "reason": {
      "anyOf": [{"type": "string"}, {"type": "null"}],
      "default": null,
      "title": "Reason"
    },
    "message": {
      "anyOf": [{"type": "string"}, {"type": "null"}],
      "default": null,
      "title": "Message"
    }
  },
  "title": "KontaktResponse",
  "type": "object"
}
```

Současný handler používá `reason: "not_configured"` a `message: "Správce serveru nenastavil kontakt."`, když `support_contact_email` po oříznutí chybí. Se skutečným kontaktem jsou obě vysvětlující pole běžně `null`.

