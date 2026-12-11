# Kontaktovat provozovatele vlastní instance

[Nastavení](nastaveni.md) · [Účet a data](ucet-a-data.md) · [Jak se kontakt načítá](../technika/kontakt-a-provozni-nastaveni.md)

Řádek Kontakt načítá adresu z vašeho serveru GlucoBite. Díky tomu může jiná instance uvádět svého provozovatele. Otevření poštovní aplikace ještě není odesláním zprávy; GlucoBite do odkazu nevkládá předmět, text ani vaše zdravotní záznamy.

**Předpoklady:** přihlášený účet, dostupný backend a poštovní aplikace pro otevření adresy. **Platnost:** současný Android podle [evidence vydání](../zmeny/vydani.md). Návod je ověřen proti kódu a textům; skutečný průchod telefonem čeká. Vlastník: mobilní Nastavení a konfigurace backendu.

## Otevřít adresu

1. Otevřete **Menu → Nastavení** a najděte **Kontakt**.
2. Počkejte na podtitul řádku. Během načítání podtitul chybí a řádek nelze použít. Je-li kontakt dostupný a projde základní kontrolou, zobrazí se adresa.
3. Klepněte na řádek s adresou. Má se otevřít poštovní aplikace s příjemcem.
4. Zprávu sestavte a případně odešlete až v poštovní aplikaci. Bez odeslání se můžete vrátit do GlucoBite.

Kontrolou úspěchu tohoto úkonu je otevřený poštovní koncept se správným příjemcem, nikoli doručení zprávy. Pokud se aplikace pro poštu neotevře, současná obsluha nenabízí vlastní chybovou zprávu k výsledku otevření. V tomto dokumentačním běhu se skutečný poštovní program neotevíral a žádná zpráva se neodesílala.

## Rozlišit nenastavený a nedostupný kontakt

| Stav v Nastavení | Co bezpečně znamená |
|---|---|
| Zobrazená adresa | Server vrátil neprázdný text a mobil jej považuje za použitelný kontakt. Nejde o záruku doručitelnosti. |
| **Kontakt není nastaven** | Současný backend může vrátit `reason: not_configured` a větu „Správce serveru nenastavil kontakt.“, ale současný mobil tato dvě pole nečte. Stav odvozuje z chybějícího či nepoužitelného `email` nebo z HTTP 404; jiné chyby patří do stavu „Kontakt teď nejde načíst (bez spojení se serverem)“. |
| **Kontakt teď nejde načíst (bez spojení se serverem)** | Požadavek nebo společná vrstva selhaly jinak; není tím potvrzeno, že konfigurace chybí. Dovětek v závorce aplikace ukáže u každé takové chyby, nejen při výpadku spojení. |
| Bez podtitulu | Načítání ještě nedalo výsledek. |

Pro nový pokus se vraťte z Nastavení a znovu je otevřete; dlaždice nemá vlastní pravidelný časovač ani tlačítko obnovy. Kontakt je údaj dané serverové instance. Adresu v mobilu neupravujete; provozovatel ji nastavuje přes `SUPPORT_CONTACT_EMAIL` a změna vyžaduje nové načtení serverového nastavení.

Klepnutí pouze požádá systém o otevření `mailto:`. Neodesílá zprávu automaticky a úspěšné otevření poštovní aplikace nebylo při této statické kontrole zdroje provozně zkoušeno.

## Co bylo ověřeno

Původní serverový helper a odpověď byly vykonané se syntetickou konfigurací. Mobilní sada vykonala celý klient, kontrolu adres a původní načtení i klepnutí s paměťovým okolím. Ověřeny nenastavený údaj, HTTP 404, jiné chyby, návrat po zániku widgetu i vytvoření mailto adresy. Neproběhl skutečný HTTP přenos, přihlášení, Flutter vykreslení nebo otevření poštovní aplikace. [Rozsah důkazů](../vyvoj/overeni-dokumentace.md#overeni-backend-kontakt-nastaveni).
