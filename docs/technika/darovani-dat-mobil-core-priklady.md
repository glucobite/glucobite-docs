# Darování dat: 55 neprovedených příkladů mobilního core kontraktu

[Souvislý technický výklad](darovani-dat-mobil-core.md) · [Původ a ověření](../vyvoj/overeni-dokumentace.md)

Všechny příklady jsou syntetická očekávání odvozená ze zdrojů, nikoli vykonaný test nebo telefonní průchod. Navazují na 42 dřívějších predikcí a přidávají 13 nových. Tři změněná očekávání jsou přesně oddělená v interní evidenci dokumentace. Odkazy PROOF označují omezené zdrojové podklady; skutečná dostupnost patří do matice vydání.

## MANUAL-F9-CORE3-001: Nepodporované kontaktní volby

**Vstup/podmínka:** Settings JSON bez contact_opt_in a share_household.

**Očekávaný zdrojový výsledek:** Obě pole jsou null; mobilní capability getter je odlišuje od známé false volby.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SETTINGS.

## MANUAL-F9-CORE3-002: Kompatibilní kořenové hodnoty

**Vstup/podmínka:** Settings bez nových klíčů, kořen statusu contact_opt_in=false.

**Očekávaný zdrojový výsledek:** DonationStatus.settings.contactOptIn se doplní na false, nikoli null.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-STATUS.

## MANUAL-F9-CORE3-003: Přednost vnořeného false

**Vstup/podmínka:** Settings contact_opt_in=false, v kořeni true.

**Očekávaný zdrojový výsledek:** Čitelné settings false je nenull a má přednost před kořenem.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-STATUS.

## MANUAL-F9-CORE3-004: Nečitelná vnořená hodnota

**Vstup/podmínka:** Settings contact_opt_in="false", v kořeni true.

**Očekávaný zdrojový výsledek:** Přísný _bool z textu dá null; kompatibilní kořenový bool true se může doplnit.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-STATUS.

## MANUAL-F9-CORE3-005: Null kopie e-mail nevymaže

**Vstup/podmínka:** DonationSettings s contactEmail="test@example.invalid"; sVolbami(contactEmail:null).

**Očekávaný zdrojový výsledek:** Kopie ponechá původní adresu; nejde o explicitní clear.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SETTINGS.

## MANUAL-F9-CORE3-006: False kopie je skutečná náhrada

**Vstup/podmínka:** Původní shareHousehold=true; sVolbami(shareHousehold:false).

**Očekávaný zdrojový výsledek:** False se zachová, protože ?? kontroluje null. Žádný serverový zápis nevznikne.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SETTINGS.

## MANUAL-F9-CORE3-007: Trim a formát kontaktu

**Vstup/podmínka:** jePlatnyEmail pro text " test@example.invalid ".

**Očekávaný zdrojový výsledek:** Po trim odpovídá jednoduchému regexu; true nedokládá vlastnictví ani doručení.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-EMAIL.

## MANUAL-F9-CORE3-008: Neúplná adresa

**Vstup/podmínka:** jePlatnyEmail pro "test@".

**Očekávaný zdrojový výsledek:** Regex nevyhoví; vrátí false bez kontaktování serveru.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-EMAIL.

## MANUAL-F9-CORE3-009: Regex není úplná standardová kontrola

**Vstup/podmínka:** Text "a..b@example.invalid".

**Očekávaný zdrojový výsledek:** RegExp v místní části opakované tečky nezakazuje; nelze jeho true popisovat jako úplné ověření adresy.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-EMAIL.

## MANUAL-F9-CORE3-010: Chybějící čas odeslání

**Vstup/podmínka:** Package bez sent_at.

**Očekávaný zdrojový výsledek:** sentAt=null; jeOdeslan je přesto true při přesném status sent, jinak false. Chybějící čas sám nerozliší nepodporovaný údaj od nevyplněného.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-PACKAGE.

## MANUAL-F9-CORE3-011: Budoucí čas je stále nenull

**Vstup/podmínka:** Přímý Package se syntetickým budoucím DateTime v sentAt.

**Očekávaný zdrojový výsledek:** jeOdeslan=true, protože getter neověřuje stáří ani budoucnost.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-PACKAGE.

## MANUAL-F9-CORE3-012: Nečitelný čas odeslání

**Vstup/podmínka:** Package JSON sent_at="není datum".

**Očekávaný zdrojový výsledek:** DateTime.tryParse dá null; jeOdeslan pak závisí na status==sent. Neexistuje samostatný důvod neplatného timestampu.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-PACKAGE.

## MANUAL-F9-CORE3-013: Zapnuto bez známé schránky

**Vstup/podmínka:** Status available=true, enabled=true, dropboxConfigured=null.

**Očekávaný zdrojový výsledek:** odesilaAutomaticky=false; null se ve výrazu nahradí false.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-STATUS.

## MANUAL-F9-CORE3-014: Indikátor nečte souhlas

**Vstup/podmínka:** Status available=true, enabled=true, dropboxConfigured=true, consentGranted=false.

**Očekávaný zdrojový výsledek:** odesilaAutomaticky je true; není to doklad, že server smí nebo skutečně bude posílat.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-STATUS.

## MANUAL-F9-CORE3-015: Pauza potlačí indikátor

**Vstup/podmínka:** Status available=true, enabled=false, dropboxConfigured=true.

**Očekávaný zdrojový výsledek:** odesilaAutomaticky=false bez síťového dotazu.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-STATUS.

## MANUAL-F9-CORE3-016: Identita při nedostupnosti

**Vstup/podmínka:** Status available=false, enabled=false, identityExists=true.

**Očekávaný zdrojový výsledek:** maDarovani=true, protože tento getter available nečte.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-STATUS.

## MANUAL-F9-CORE3-017: Žádná známka darování

**Vstup/podmínka:** Status enabled=false, identityExists=null, consentGranted=false.

**Očekávaný zdrojový výsledek:** maDarovani=false; následný caller ještě může hledat neodeslanou revokaci.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-STATUS.

## MANUAL-F9-CORE3-018: Prázdná send odpověď

**Vstup/podmínka:** DonationSendResult.fromJson nad prázdnou mapou.

**Očekávaný zdrojový výsledek:** Vznikne model s oběma poli null a uzDrive=false; factory chybu nevyhodí.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SEND-MODEL.

## MANUAL-F9-CORE3-019: Idempotentní send status

**Vstup/podmínka:** Send JSON status="already_sent".

**Očekávaný zdrojový výsledek:** uzDrive=true; nejde o nově prokázané odeslání.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SEND-MODEL.

## MANUAL-F9-CORE3-020: Neznámý send status

**Vstup/podmínka:** Send JSON status="unexpected".

**Očekávaný zdrojový výsledek:** uzDrive=false. Textový caller používá standardní větu, takže samotné false není validace status sent.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SEND-MODEL.

## MANUAL-F9-CORE3-021: Dokumenty bez stavu

**Vstup/podmínka:** Prázdná dokumentová obálka.

**Očekávaný zdrojový výsledek:** Je to prázdný seznam a jeNavrh=true; absence pole nevytvoří approved.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-DOCUMENTS.

## MANUAL-F9-CORE3-022: Přesné approved

**Vstup/podmínka:** Dokumentová obálka se status="approved".

**Očekávaný zdrojový výsledek:** jeNavrh=false podle řetězce. Nezávislá právní kontrola se tím nevykonala.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-DOCUMENTS.

## MANUAL-F9-CORE3-023: Jiná velikost písmen

**Vstup/podmínka:** Status dokumentů "Approved".

**Očekávaný zdrojový výsledek:** jeNavrh=true, protože porovnání je přesné.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-DOCUMENTS.

## MANUAL-F9-CORE3-024: Vadný typ těla dokumentu

**Vstup/podmínka:** Položka id="test", body_markdown=17.

**Očekávaný zdrojový výsledek:** Factory uloží prázdný text těla; nevyhodí zvláštní chybu chybějícího dokumentu.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-DOCUMENTS.

## MANUAL-F9-CORE3-025: Číselné ID dokumentu

**Vstup/podmínka:** Položka id=3 bez title.

**Očekávaný zdrojový výsledek:** _str převede id na "3" a titul použije stejný fallback. Jedinečnost se neověří.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-DOCUMENTS.

## MANUAL-F9-CORE3-026: Smíšený seznam dokumentů

**Vstup/podmínka:** Documents obsahuje jednu Map a jeden prostý text.

**Očekávaný zdrojový výsledek:** Zachová jen Map položku převedenou factory; text vynechá.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-DOCUMENTS.

## MANUAL-F9-CORE3-027: Kontakt vynechaný, e-mail přítomen

**Vstup/podmínka:** putSettings contactOptIn=null, contactEmail="test@example.invalid".

**Očekávaný zdrojový výsledek:** Kontaktní klíče se do těla nepřidají. Samotný nepovinný email parametr nestačí.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SETTINGS-PUT.

## MANUAL-F9-CORE3-028: Kontakt výslovně vypnutý

**Vstup/podmínka:** putSettings contactOptIn=false, contactEmail libovolný.

**Očekávaný zdrojový výsledek:** Tělo obsahuje contact_opt_in=false a contact_email=null; nejde o lokálně provedený fyzický výmaz.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SETTINGS-PUT.

## MANUAL-F9-CORE3-029: Zapnutý kontakt s trimem

**Vstup/podmínka:** putSettings contactOptIn=true, contactEmail=" test@example.invalid ".

**Očekávaný zdrojový výsledek:** Do těla se vloží oříznutá adresa. Klient neprovádí ověření jejího vlastnictví.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SETTINGS-PUT.

## MANUAL-F9-CORE3-030: Přímá metoda obchází e-mailovou UI gate

**Vstup/podmínka:** putSettings contactOptIn=true, contactEmail="špatný tvar".

**Očekávaný zdrojový výsledek:** Klient text trimuje, ale lokálně nevolá jePlatnyEmail. Případné odmítnutí je jiná vrstva.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SETTINGS-PUT.

## MANUAL-F9-CORE3-031: Známá false domácnost

**Vstup/podmínka:** putSettings shareHousehold=false.

**Očekávaný zdrojový výsledek:** Klíč share_household je přítomný s false; u null by chyběl.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SETTINGS-PUT.

## MANUAL-F9-CORE3-032: Send není celkový devadesátisekundový postup

**Vstup/podmínka:** sendPackage s libovolným nenull id.

**Očekávaný zdrojový výsledek:** Options nastaví sendTimeout=90 s a receiveTimeout=90 s; následné nacti není touto konstantou omezené.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SEND-DATA.

## MANUAL-F9-CORE3-033: Cubit odmítne chybějící ID

**Vstup/podmínka:** odeslatBalicek(Package(id:null)).

**Očekávaný zdrojový výsledek:** Okamžitá nevime; neposílá HTTP ani následný refresh z této větve.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SEND-CUBIT.

## MANUAL-F9-CORE3-034: Busy odmítnutí u send

**Vstup/podmínka:** state.pracuje=true při vstupu odeslatBalicek s ID.

**Očekávaný zdrojový výsledek:** _akce vrátí nevime bez send, metoda potom přesto zavolá nacti.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SEND-CUBIT.

## MANUAL-F9-CORE3-035: Send výjimka a obnova

**Vstup/podmínka:** Send vyhodí mapovatelnou Dio chybu, obnovení statusu se podaří.

**Očekávaný zdrojový výsledek:** Výsledek _akce nese důvod; pracuje se uvolní a nacti proběhne i po chybě.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SEND-CUBIT.

## MANUAL-F9-CORE3-036: Bezvýjimečná neúplná send odpověď

**Vstup/podmínka:** sendPackage klient vrátí DonationSendResult s null status; žádná výjimka.

**Očekávaný zdrojový výsledek:** DarovaniVysledek jeOk=true. Z tohoto úspěchu se nedá dovodit status sent nebo přijetí příjemcem.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SEND-MODEL, PROOF-F9-CORE3-ACTION, PROOF-F9-CORE3-RESULT-OK.

## MANUAL-F9-CORE3-037: Revocation send nebere vybrané ID

**Vstup/podmínka:** odeslatOdvolani z karty revocation balíčku.

**Očekávaný zdrojový výsledek:** Klient POSTuje vyhrazenou revocation/send cestu bez package id; revoke se zde nevolá.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SEND-REVOKE.

## MANUAL-F9-CORE3-038: Jazyk dokumentů se předá bez lokální validace

**Vstup/podmínka:** getDocuments("xy").

**Očekávaný zdrojový výsledek:** Klient odešle query lang=xy; tvrzení o serverovém fallbacku nelze dovodit z této metody.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-DOCUMENTS-GET.

## MANUAL-F9-CORE3-039: Nová cesta bez strojového kódu

**Vstup/podmínka:** statusCode=405, code=null, reasonCode=null, noveRozhrani=true.

**Očekávaný zdrojový výsledek:** kodDuvodu vrátí server_unsupported. To není skutečný odečet verze backendu.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-ERROR-PRIORITY.

## MANUAL-F9-CORE3-040: Nová cesta s rozpoznaným důvodem

**Vstup/podmínka:** statusCode=404, reasonCode="package_not_ready", noveRozhrani=true, proStav=false.

**Očekávaný zdrojový výsledek:** Předá package_not_ready, nová unsupported větev vyžaduje oba chybějící kódy.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-ERROR-PRIORITY.

## MANUAL-F9-CORE3-041: Status404 má první prioritu

**Vstup/podmínka:** statusCode=404, reasonCode nenull, proStav=true.

**Očekávaný zdrojový výsledek:** Vrátí server_unsupported ještě před reasonCode.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-ERROR-PRIORITY.

## MANUAL-F9-CORE3-042: Chyba obnovy nepopírá send výsledek

**Vstup/podmínka:** Send vrátí model bez výjimky; následné getStatus vyhodí běžnou chybu.

**Očekávaný zdrojový výsledek:** nacti zobrazí chybovou fázi a vrátí se; původní send výsledek zůstává samostatný. Chyba statusu není důkaz neodeslání.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-REFRESH, PROOF-F9-CORE3-SEND-CUBIT.

## MANUAL-F9-CORE3-043: Status sent bez data

**Vstup/podmínka:** Package se status=sent, sentAt=null.

**Očekávaný zdrojový výsledek:** jeOdeslan=true a jeKeStazeni=true, ale jePripraven=false. Karta datum bez sentAt nevypíše.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-PACKAGE-GETTERS, PROOF-F9-CORE3-PACKAGE-CARD.

## MANUAL-F9-CORE3-044: Datum při jiném stavu

**Vstup/podmínka:** Package status=failed, syntetický nenull sentAt.

**Očekávaný zdrojový výsledek:** jeOdeslan=true; jeKeStazeni=false a jePripraven=false. Gettery neověřují soubor.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-PACKAGE-GETTERS.

## MANUAL-F9-CORE3-045: Explicitní null brání flat fallback

**Vstup/podmínka:** Revocation JSON: revocation=null a kořenový status=sent.

**Očekávaný zdrojový výsledek:** revocation zůstane null a odeslano=false; přítomný klíč má přednost před plochým stavem.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-REVOCATION-DTO.

## MANUAL-F9-CORE3-046: Prázdná vnořená zpráva

**Vstup/podmínka:** Revocation JSON: revocation={}.

**Očekávaný zdrojový výsledek:** Vnořený DonationSendResult existuje s null údaji; odeslano=true. Není to ověření statusu nebo doručení.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-REVOCATION-DTO, PROOF-F9-CORE3-REVOCATION-GATE.

## MANUAL-F9-CORE3-047: Číselný plochý stav

**Vstup/podmínka:** Revocation JSON bez klíče revocation, status=7.

**Očekávaný zdrojový výsledek:** _str dá text 7, flat fallback vytvoří model a odeslano=true; žádná validace enumu.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-MODEL-PRIMITIVES, PROOF-F9-CORE3-REVOCATION-DTO.

## MANUAL-F9-CORE3-048: Všechny počty chybějí

**Vstup/podmínka:** Revocation JSON bez všech tří drops klíčů.

**Očekávaný zdrojový výsledek:** Počty jsou null a maPocty=false; nepředstírají nulu.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-REVOCATION-DTO.

## MANUAL-F9-CORE3-049: Skutečná nula a dva neznámé počty

**Vstup/podmínka:** Revocation JSON drops_deleted=0, další počty chybějí.

**Očekávaný zdrojový výsledek:** maPocty=true. Text uvede 0 a pro ostatní dva údaje otazníky.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-REVOCATION-DTO, PROOF-F9-CORE3-REVOCATION-TEXT.

## MANUAL-F9-CORE3-050: Ne-map revocation má přednost

**Vstup/podmínka:** Revocation JSON revocation=false, kořenový status=sent.

**Očekávaný zdrojový výsledek:** Přítomný ne-map klíč dává revocation=null; plochý status se ignoruje.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-REVOCATION-DTO.

## MANUAL-F9-CORE3-051: Dva různé intervalové fallbacky

**Vstup/podmínka:** settings.intervalDays=null v modelu a úspěšný GET v novém průvodci.

**Očekávaný zdrojový výsledek:** Modelový vychoziInterval a editor používají kDonationDefaultInterval, od 5. 11. 2026 jeden den (dřív 7); průvodce po GET používá kDonationWizardInterval = 1. Hodnoty se dnes shodují, konstanty zůstávají dvě. Dříve uložený platný 1/7/30 zachová.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SELECTION, PROOF-F9-CORE3-CYCLE-CALLER, PROOF-F9-CORE3-INTERVAL-EDITOR, PROOF-F9-CORE3-NEW-CONSTANTS.

## MANUAL-F9-CORE3-052: Modelový výběr není celý souhlas

**Vstup/podmínka:** Serverový katalog obsahuje cycle a modelová uložená volba je true.

**Očekávaný zdrojový výsledek:** Modelový vychoziVyber true zachová; průvodce jej při načtení resetuje a category závisí na textu samostatného účelu. Konstanta sama souhlas neudělí.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-SELECTION, PROOF-F9-CORE3-CYCLE-CALLER, PROOF-F9-CORE3-NEW-CONSTANTS.

## MANUAL-F9-CORE3-053: Záporný čitelný počet

**Vstup/podmínka:** Revocation JSON drops_failed=-1.

**Očekávaný zdrojový výsledek:** _int vrátí -1 a maPocty=true; model nevynutí nezápornost ani serverový význam čísla.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-MODEL-PRIMITIVES, PROOF-F9-CORE3-REVOCATION-DTO.

## MANUAL-F9-CORE3-054: HTTP návrat bez odvolací zprávy

**Vstup/podmínka:** Revocation send vrátí bez výjimky DTO s revocation=null.

**Očekávaný zdrojový výsledek:** _akce může vrátit jeOk=true, ale DTO.odeslano=false; předvýmazový caller úspěšné dokončení neohlásí jen podle jeOk.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-ACTION, PROOF-F9-CORE3-RESULT-OK, PROOF-F9-CORE3-REVOCATION-DTO, PROOF-F9-CORE3-REVOCATION-GATE.

## MANUAL-F9-CORE3-055: Konstanta účelu není souhlas

**Vstup/podmínka:** Pouze přečtení kDonationCycleConsentPurpose nebo kDonationCycleCategory.

**Očekávaný zdrojový výsledek:** Vznikne textový klíč, nikoli grant, zápis do serveru, právní schválení či zaručený sběr dat.

**Stav:** NEPROVEDENO. **Důkaz:** PROOF-F9-CORE3-NEW-CONSTANTS, PROOF-F9-CORE3-CYCLE-CALLER, PROOF-F9-CORE3-OPTIONS-PARTIAL.

