# Obrazové scénáře: nesoulad ručního ISF

[Návod](../uzivatel/isf-nesouhlas.md) · [Reference](../reference/mobile/isf-nesouhlas-dialog.md)

Pro tuto kapitolu dosud nebyly pořízené snímky ani provedený průchod na telefonu. Následující seznam je plán ověření na oddělené syntetické instalaci; nepoužívat skutečné zdravotní údaje ani přístupové údaje. Každý snímek má mít uvedené skutečně použité sestavení a jazyk. Samotný snímek dialogu nepotvrzuje výsledek serverového zápisu.

| Scénář | Co má být čitelné | Co doložit zvlášť |
|---|---|---|
| Dialog nad hotovým návrhem | Nadpis **Ruční ISF × z historie**, celý popis a všechny tři volby | Vstupní serverový příznak, stejná dvojice, žádný probíhající potvrzovací krok. |
| Dialog nad výzvou k sacharidům | Zachovaný kontext karty a stejná nabídka voleb | Odlišit stav EatCarbs od běžného Ready; nevykládat jako novou indikaci dávky. |
| Smazat ruční | Úspěchová zpráva a následný stav profilu | Výsledek PUT a ruční pole, nikoli pouze zavření dialogu. |
| Upravit a návrat | Otevřený profil, návrat ke kartě | Rozlišit uložení od návratu bez změny a podmíněné vyžádání nového návrhu. |
| Nechat | Úspěchová zpráva | Uložená preference dvojice a samostatně další serverový příznak. |
| Zavření a opakování | Zavření bez volby a další obnovení karty | Paměťové potlačení bez serverového zápisu; opětovné otevření jiné dvojice. |
| Chyba ukládací části | Celá chybová zpráva | Skutečný stav profilu po chybě a možnost dalšího vyhodnocení; neslibovat automatický okamžitý dialog. |
| Angličtina | Anglické ovládání a celý skutečný obsah | Serverový nebo český náhradní odstavec může zůstat nepřeložený. |

Žádná položka tohoto plánu není důkazem pořízeného obrazu, nasazení příslušné verze ani klinického schválení.
