# Domácnost a pozvánky

[Uživatelská příručka](README.md) · [Vytvoření účtu](registrace-a-heslo.md) · [Technický průchod](../technika/mobilni-domacnost-a-pozvanky.md)

Pozvánka umožní dalšímu člověku založit na stejném GlucoBite serveru vlastní účet. Každý používá vlastní e-mail a heslo a pracuje se svými vlastními daty. Současná funkce není rodinný dohled: sama nezpřístupňuje glykémie, dávky, alarmy ani jiné zdravotní údaje jiného účtu.

## Než začnete

Potřebujete server, který hlásí podporu pozvánek domácnosti, a účet správce serveru. Běžný člen pozvánky nevytváří. Pokud aplikace podporu serveru nezná, zobrazí vysvětlení a je vhodné zkusit účet později znovu načíst. Samotné číslo mobilní aplikace nestačí; podporu musí mít také server.

## Vytvořit pozvánku

1. Přihlaste se účtem správce a otevřete **Účet**.
2. V části **Domácnost** zvolte **Pozvat člena domácnosti**. Pokud vidíte větu, že pozvánky vytváří jen správce, použijte správný správcovský účet. Pokud server funkci neumí, je potřeba odpovídající serverová verze a její skutečné nasazení.
3. Volitelně napište poznámku pro vlastní orientaci, například jméno. Pole má nejvýše 120 znaků; není to oprávnění ani identita účtu.
4. Stiskněte **Vytvořit pozvánku**. Server může odmítnout další pozvánku po dosažení dvaceti aktivních pozvánek.
5. Aplikace ukáže kód a případně celý odkaz pouze v právě otevřeném okně. Než je zavřete, kód opište, zkopírujte nebo sdílejte zamýšlenému člověku. Schránka a systémové sdílení předávají obsah mimo vlastní stránku aplikace; zvolte důvěryhodný kanál.
6. Teprve potom okno zavřete. Seznam následně ukáže poznámku a stav, nikoli znovu celý kód.

Pozvánka je jednorázová a současný serverový kontrakt ji nechává platit sedm dní. Použitý, prošlý nebo zrušený kód nelze znovu použít.

## Přijmout pozvánku ručně

1. Na přihlašovací obrazovce zvolte **Vytvořit účet**. Server s modulem pozvánek může tuto volbu nabídnout i tehdy, když obecná veřejná registrace není zapnutá.
2. Vyplňte vlastní e-mail, heslo a potvrzení hesla.
3. Do pole **Kód pozvánky (od správce serveru)** vložte přijatý kód. Aplikace odstraní mezery a krajní uvozovky; kód delší než 64 znaků neodešle.
4. Odešlete formulář. Úspěšná odpověď vás automaticky nepřihlásí; přejděte na přihlášení a použijte nový účet.

Když server napíše, že kód neplatí, může být překlepnutý, prošlý, už použitý nebo zrušený. Správce musí vytvořit nový. Při příliš mnoha pokusech chvíli počkejte. Aplikace záměrně nezobrazuje syrovou serverovou odpověď s vloženým kódem.

<a id="overeni-emailu"></a>
## Potvrdit vlastní e-mail

Účet založený pozvánkou domácnosti začíná jako e-mailově neověřený. Pokud server umí odesílat poštu a má veřejnou adresu, po registraci naplánuje zprávu „GlucoBite — ověření e-mailu / e-mail verification“. Otevřete odkaz pouze pro účet, který jste sami zakládali. Při úspěchu se v prohlížeči objeví „Hotovo — e-mail je ověřený. Okno můžete zavřít.“ a anglická věta; okno lze zavřít. Odkaz vás automaticky nepřihlásí, přihlaste se v aplikaci obvyklým způsobem.

Neplatný nebo prošlý odkaz ukáže žádost správci o nový. Není zde doložené nové tlačítko pro opětovné odeslání a opakování registrace se stejnou adresou novou zprávu neposílá. Při příliš mnoha pokusech může přijít 429; limit je společný s resetem hesla. Odkaz platí sedm dní od vytvoření a je citlivý, nesdílejte jej. Bez pošty nebo veřejné adresy zpráva nepřijde, účet tím ale automaticky nezanikne. Serverové přihlášení se nezamítá jen kvůli neověřenému e-mailu. Stejná registrační 202 také nemusí znamenat vytvoření nového účtu, pokud už adresa existovala.

[Jak server ověřuje odkaz](../technika/overeni-emailu-a-vymaz-pozvanek.md) · [Dostupnost podle vydání](../zmeny/vydani.md) · [Plán médií](../media/overeni-emailu.md).

## Otevřít celý odkaz

Odkaz má tvar `glucobite://register?...`. Android jej může předat aplikaci, která otevře registraci a předvyplní kód. Vlastní schéma není ověřený webový App Link, proto před odesláním vždy zkontrolujte, že jste v očekávané aplikaci a na očekávaném serveru.

Pokud odkaz uvádí jiný server, aplikace jej sama nepřepne. Ukáže současný a cílový server:

- při přihlášeném účtu změnu nenabídne; nejprve se bezpečně odhlaste;
- při odhlášeném stavu vyžádá potvrzení, ověří GlucoBite server a použije existující ochranu neodeslaných místních dat;
- při neplatné adrese server ignoruje, ale platný kód může zůstat předvyplněný;
- dokud přepnutí nepotvrdíte a neuspěje, registrace míří na nyní nastavený server.

## Zkontrolovat nebo zrušit pozvánku

Na stránce jsou stavy **Čeká na použití**, **Použitá**, **Prošlá**, **Zrušená** a bezpečný stav **Stav nevíme** pro novější serverovou hodnotu. Rušit lze jen aktivní pozvánku. Aplikace nejprve zobrazí potvrzení; po potvrzení server může oznámit, že už byla použita nebo už neexistuje. Zrušení nejde vrátit, lze pouze vydat novou pozvánku.

Tažením seznamu dolů jej znovu načtete. Selhání načtení, vytvoření nebo zrušení nemaže existující účty a samo nesdílí žádná zdravotní data.

## Co tato funkce nedělá

- neslučuje účty a nepřenáší hesla;
- nedává správci automatický přístup k datům člena;
- nevytváří pečovatelský dashboard ani rodinné alarmy;
- nezaručuje, co se stane s kódem po zkopírování do systémové schránky nebo po odeslání jiné aplikaci;
- nedokládá, že aktuální zdroj je v nainstalované APK nebo na provozním serveru.

Zdroj byl staticky zkontrolován 29. října 2026. Telefonní průchod, síť, server ani skutečný účet při dokumentaci použity nebyly.
