# Stav darování a dokumenty: 40 neprovedených příkladů

[Technika](darovani-dat-obrazovky-a-dokumenty.md) · [Uživatelský průchod](../uzivatel/darovani-stav-a-dokumenty.md)

Všechny příklady jsou syntetická očekávání odvozená z připnutého kódu. Žádný nebyl proveden v aplikaci, přes API nebo na telefonu. Důkaz je omezený zdrojový podklad, nikoli runtime výsledek.

## MANUAL-UI114-001: První načítání

**Vstup/podmínka:** nacitani a status=null.

**Očekávání podle zdroje:** Celostránkový spinner; toolbar dokumentů je už součástí Scaffold.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-STATE.

## MANUAL-UI114-002: Chyba se starým modelem

**Vstup/podmínka:** faze=chyba a nenull starý status.

**Očekávání podle zdroje:** Chybová stránka má přednost před starým obsahem.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-STATE.

## MANUAL-UI114-003: Obnova se starým modelem

**Vstup/podmínka:** nacitani a nenull status.

**Očekávání podle zdroje:** Zobrazí se _Obsah se starým snímkem, ne prvotní spinner.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-STATE.

## MANUAL-UI114-004: Nedostupnost a enabled

**Vstup/podmínka:** available=false, enabled=true.

**Očekávání podle zdroje:** Nadpis nedostupnosti má přednost; pauza/odvolání mají samostatné brány.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-HEADLINE.

## MANUAL-UI114-005: Modelový automatický popisek

**Vstup/podmínka:** odesilaAutomaticky=true, lastSentAt=null.

**Očekávání podle zdroje:** Auto text a Zatím nic neodesláno; nejde o ověření scheduleru.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-HEADLINE.

## MANUAL-UI114-006: Neznámá schránka bez ready

**Vstup/podmínka:** dropboxConfigured=null a žádný ready balíček.

**Očekávání podle zdroje:** Pomocná věta Server to neumí z této konkrétní podmínky nevznikne.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-HEADLINE.

## MANUAL-UI114-007: Karta bez ID

**Vstup/podmínka:** ready Package(id:null) a busy=false.

**Očekávání podle zdroje:** Nabídka tlačítek se vytvoří, chybějící ID odmítá až Cubit.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-CARD.

## MANUAL-UI114-008: Sent karta

**Vstup/podmínka:** Package status=sent, sentAt=null.

**Očekávání podle zdroje:** Share/náhled mohou být nabídnuty, datum odeslání nikoli; serverový ready-only kontrakt následně vrací 410.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-CARD.

## MANUAL-UI114-009: Failed karta

**Vstup/podmínka:** status=failed, busy=false.

**Očekávání podle zdroje:** Aktivní Wrap dovolí Smazat, ale jeKeStazeni je false.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-CARD.

## MANUAL-UI114-010: Ready revocation

**Vstup/podmínka:** kind=revocation,status=ready.

**Očekávání podle zdroje:** Share je nabízeno, datový Náhled nikoli.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-CARD.

## MANUAL-UI114-011: Zrušený datový send

**Vstup/podmínka:** Potvrzovací dialog vrátí false.

**Očekávání podle zdroje:** Nadřazená metoda se vrátí před send API.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-SEND.

## MANUAL-UI114-012: Potvrzený datový send

**Vstup/podmínka:** Dialog true, nenull package id.

**Očekávání podle zdroje:** Volá odeslatBalicek vybrané karty a datový text výsledku.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-SEND.

## MANUAL-UI114-013: Revokační karta

**Vstup/podmínka:** Ready revocation s nabídkou send.

**Očekávání podle zdroje:** Přeskočí druhé datové potvrzení a volá odeslatOdvolani bez vybraného package id.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-SEND.

## MANUAL-UI114-014: Zánik během send

**Vstup/podmínka:** Context zanikne během await _odeslat.

**Očekávání podle zdroje:** Zdroj nemá explicitní mounted kontrolu před posledním messenger.showSnackBar; skutečný navigační dopad se tím netvrdí.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-SEND.

## MANUAL-UI114-015: Neznámý počet revoke

**Vstup/podmínka:** deletedPackages=null.

**Očekávání podle zdroje:** Výsledkový dialog použije větu bez počtu, ne nulu.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-REVOKE.

## MANUAL-UI114-016: Chybějící revokační soubor

**Vstup/podmínka:** revocationPackage=null, donorId/code=null.

**Očekávání podle zdroje:** Ruční větev zobrazí otázníky a dostupný důvod; údaje nevymyslí.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-REVOKE.

## MANUAL-UI114-017: Starý ready dialog po send

**Vstup/podmínka:** Původní dialog má ready balíček; send pak uspěje.

**Očekávání podle zdroje:** Stateless původní dialog nadále může nabídnout share, který již server odmítne.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-REVOKE.

## MANUAL-UI114-018: Chyba následného share

**Vstup/podmínka:** Ready dialog a share vrátí chybu.

**Očekávání podle zdroje:** Ukáže snackbar, automaticky nepřejde na ruční údaje.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-REVOKE.

## MANUAL-UI114-019: Nepodporovaný kontakt

**Vstup/podmínka:** contactOptIn=null ve vstupním statusu.

**Očekávání podle zdroje:** Kontakt capability=false, příslušná volba se skryje a parametr kontaktu se předá null.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-EDITOR.

## MANUAL-UI114-020: Neplatný viditelný kontakt

**Vstup/podmínka:** Známý kontakt=true, email nevyhoví lokálnímu helperu.

**Očekávání podle zdroje:** Uložit je zakázáno i při některé true kategorii.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-EDITOR.

## MANUAL-UI114-021: Známé false preference

**Vstup/podmínka:** Kontakt/domácnost mají capability a jsou vypnuté.

**Očekávání podle zdroje:** Editor tyto false předá, nejsou zaměněny za null capability.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-EDITOR.

## MANUAL-UI114-022: Chybějící interval

**Vstup/podmínka:** settings.intervalDays=null.

**Očekávání podle zdroje:** Modelový editor začíná 7; průvodcovská 1 není použita tímto getterem.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-EDITOR.

## MANUAL-UI114-023: Původně vypnutý cyklus

**Vstup/podmínka:** Katalog obsahuje cycle, původní uložená volba false.

**Očekávání podle zdroje:** Editor cycle z katalogu odfiltruje.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-EDITOR.

## MANUAL-UI114-024: Původně zapnutý cyklus

**Vstup/podmínka:** Uložená cycle=true; uživatel lokálně přepne false.

**Očekávání podle zdroje:** Katalog stále vychází z původního true a může zůstat dostupný k lokálnímu přepnutí zpět. Nový grant nevznikne.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-EDITOR.

## MANUAL-UI114-025: Odchod z editoru

**Vstup/podmínka:** Místní změny bez klepnutí Uložit, běžný návrat.

**Očekávání podle zdroje:** Tato save metoda není vyvolaná, místní rozpracování se jí neodešle.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-EDITOR.

## MANUAL-UI114-026: Úspěšný save

**Vstup/podmínka:** Cubit vrátí jeOk=true, mounted.

**Očekávání podle zdroje:** _ukladam=false, úspěšná zpráva a Navigator.pop editoru.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-EDITOR.

## MANUAL-UI114-027: Běžná chyba save

**Vstup/podmínka:** Cubit vrátí jeOk=false, mounted.

**Očekávání podle zdroje:** Indikátor se vypne, zobrazí důvod a editor zůstane.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-EDITOR.

## MANUAL-UI114-028: Dokumenty bez modelu

**Vstup/podmínka:** _dokumenty=null,_nacita=true.

**Očekávání podle zdroje:** Zobrazí se indikátor. Pruh NÁVRH od RUN10 (`e430febf5`) neexistuje; do RUN10 byl v tomto stavu zobrazen.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-DOC-BUILD.

## MANUAL-UI114-029: Approved model

**Vstup/podmínka:** Přijatý model má přesný status approved.

**Očekávání podle zdroje:** Od RUN10 (`e430febf5`) se obrazovka pro approved i draft chová stejně: pruh nemá a AppBar má lokalizovaný název bez NÁVRH („Dokumenty k darování“). Do RUN10 byl pruh skrytý a AppBar měl NÁVRH. Není to právní audit.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-DOC-BUILD.

## MANUAL-UI114-030: Neznámý dokumentový stav

**Vstup/podmínka:** Model status=null nebo Approved s velkým A.

**Očekávání podle zdroje:** jeNavrh zůstává true, obrazovka ho od RUN10 (`e430febf5`) nezobrazuje; do RUN10 byl výrazný pruh přítomen.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-DOC-BUILD.

## MANUAL-UI114-031: Nepodporovaná nová cesta

**Vstup/podmínka:** Načítací chyba má lokální kodDuvodu=server_unsupported.

**Očekávání podle zdroje:** Prohlížeč použije zvláštní větu a Retry; neměří verzi serveru.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-DOC-BUILD.

## MANUAL-UI114-032: Prázdné dokumenty

**Vstup/podmínka:** Nenull model s documents=[],bez loading/chyby.

**Očekávání podle zdroje:** Ukáže větu Server neposlal žádný dokument.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-DOC-BUILD.

## MANUAL-UI114-033: Pozdní jazyková odpověď

**Vstup/podmínka:** A začne, B začne, B uspěje a později uspěje A; mounted.

**Očekávání podle zdroje:** Model A přepíše B, protože není generation guard.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-DOC-REQUEST.

## MANUAL-UI114-034: Stejný code, jiná oblast

**Vstup/podmínka:** Locale mění oblast, languageCode zůstane stejný.

**Očekávání podle zdroje:** Podmínka didChangeDependencies nový dotaz z tohoto důvodu nevyvolá.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-DOC-REQUEST.

## MANUAL-UI114-035: Chyba a pozdější úspěch

**Vstup/podmínka:** Jeden pokus nastaví _chyba, jiný následně uspěje bez nového resetu.

**Očekávání podle zdroje:** Úspěšný setState error nemaže; obsah může zůstat blokovaný starou chybou.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-DOC-REQUEST.

## MANUAL-UI114-036: Staré approved během čekání

**Vstup/podmínka:** _dokumenty approved, změna jazyka nastaví loading=true.

**Očekávání podle zdroje:** Starý model zůstane v poli, během načítání i následné chyby se jeho obsah neukazuje. Do RUN10 (`e430febf5`) mohl starý approved model skrýt pruh.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-DOC-REQUEST.

## MANUAL-UI114-037: Šestý nadpis

**Vstup/podmínka:** Renderer dostane řádek ###### Název.

**Očekávání podle zdroje:** Nadpis se rozpozná a použije titleSmall stejně jako úrovně 3–5.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-MD-BLOCK.

## MANUAL-UI114-038: Sedmý nadpis

**Vstup/podmínka:** Renderer dostane ####### Název.

**Očekávání podle zdroje:** Nadpisový regex 1–6 bez následující mezery po šestém # nevyhoví; skončí jako prostý řádek.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-MD-BLOCK.

## MANUAL-UI114-039: Prázdná tabulková buňka

**Vstup/podmínka:** Text | A | | B |.

**Očekávání podle zdroje:** Prázdná buňka se vynechá, výsledný text buněk je A · B, nikoli zachovaná mřížka.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-MD-BLOCK.

## MANUAL-UI114-040: Inline značky

**Vstup/podmínka:** Řádek obsahuje backticky a neuzavřenou **.

**Očekávání podle zdroje:** Backticky zmizí a lichý úsek po split může zůstat tučný; neproběhne obecný Markdown parser.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-UI114-MD-INLINE.
