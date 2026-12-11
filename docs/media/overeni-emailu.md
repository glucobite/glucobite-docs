# Plán snímků: ověření e-mailu

[Návod](../uzivatel/domacnost-a-pozvanky.md#overeni-emailu) · [Technický kontrakt](../technika/overeni-emailu-a-vymaz-pozvanek.md)

Stav: pouze scénáře odvozené ze zdroje, žádný nový snímek programu ani vizuální kontrola. Identita `MEDIA-HOUSEHOLD-EMAIL-VERIFICATION`, návaznost `UI-HOUSEHOLD-EMAIL-VERIFICATION`.

| Scénář | Co má budoucí snímek doložit | Hranice |
|---|---|---|
| Úspěch HTML 200 | Nadpis GlucoBite a český i anglický text o úspěchu/zavření okna | Neprokazuje SMTP doručení, přihlášení nebo souhlas |
| Chyba HTML 400 | Neplatný/prošlý odkaz a česká žádost správci o nový | Žádné doložené tlačítko opětovného odeslání |
| Omezení HTTP 429 | Odpověď sdíleného limiteru mimo pevnou HTML šablonu | Přesný vykreslený vzhled nebyl ověřen |

Použít pouze výslovně povolený syntetický účet a neveřejný token. Skutečnou adresu, token ani URL prohlížeče nelze ponechat v publikovaném médiu. Tento plán není povolením provést nebo zveřejnit snímkování.
