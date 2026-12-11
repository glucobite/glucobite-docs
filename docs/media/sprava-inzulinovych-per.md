# Obrazový plán správy inzulinových per

[Uživatelský postup](../uzivatel/sprava-inzulinovych-per.md) · [Technika](../technika/inzulinova-pera-stranka.md)

Následující scénáře jsou připravené k samostatnému ověření. Nejde o snímky aplikace ani vykonané průchody; soubory, sestava a zařízení zatím nejsou doložené. Použít jen oddělené syntetické prostředí, při pořízení ověřit obsah a metadata.

| Scénář | Co má být patrné | Popisek |
|---|---|---|
| MEDIA-PENS-LIST-EMPTY | Prázdný seznam s jediným Přidat pero | Konfigurace dosud není nastavena; tato akce otevře průvodce. |
| MEDIA-PENS-LIST-CONFIGURED | Dvě různé konfigurace se jménem,PenID,modelem a badge | Karta slouží úpravě,ne volbě aktivního pera. |
| MEDIA-PENS-REVIEW-UNKNOWN | Jednorázový přehled s typem a nenastavenou položkou | Sedí dialog zavře,typ neopraví. |
| MEDIA-PENS-EDIT-FIELDS | Rapid editor s názvem dávky,podtypem,modelem a krokem | Název mapování a fyzické PenID mají jiný význam. |
| MEDIA-PENS-EDIT-FAILED-MAP | Konfigurace uložená,pozdější hláška chyby mapování | Síťový typ není potvrzen jen změnou místního odznaku. |
| MEDIA-PENS-CARTRIDGE-DRAFT | Vnitřní objemový dialog a následný neuložený nový stav | VnitřníOK nestačí,je nutné hlavníOK pera. |
| MEDIA-PENS-STOCK-RETRY | Chyba odečtu a Zkusit znovu proti úspěšnému Odečteno ze zásob | Retry je táž skladová operace;nová výměna je jiná. |
| MEDIA-PENS-NEEDLE-LIMITS | Počet a limit na 1/30,vypnutá okrajová tlačítka | Rozsah je vlastní připomínkový ovladač,ne klinické schválení. |
| MEDIA-PENS-NEEDLE-DRAFT-CANCEL | Před/po výměně jehly s plánovanýmCancel a ověřením stavu | Upozornění může být zrušeno dříve než konfigurace uložená;obraz sám to nedokáže. |
| MEDIA-PENS-UNKNOWN-CARD | Neúplný záznam,jméno i serialfallback,obě akce | Neznámá velikost není 0U dávka. |
| MEDIA-PENS-UNKNOWN-FILL-DEFAULTS | Ruční formulář s původnímčasem a výchozímrapid/1U | Množství a typ se z neúplného záznamu nepřevzaly. |
| MEDIA-PENS-UNKNOWN-AFTER-FAILED-STATUS | Uložená dávka a stále otevřená položka při oddělené chyběstatusu | Před novým doplněním ověřte historii,nikoli opakování již zapsané dávky. |
