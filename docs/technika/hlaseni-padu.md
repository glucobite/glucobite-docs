# Hlášení pádů: okamžitý přenos a pokus o e-mail

[Technická příručka](README.md) · [Diagnostické cesty](diagnostika-mobil.md) · [Návod](../uzivatel/diagnostika.md) · [API](../api/operace/crash_report.md) · [Mobilní reference](../reference/mobile/hlaseni-padu.md) · [Serverová reference](../reference/backend/hlaseni-padu.md)

CrashReporter je samostatná automatická cesta pro vybrané chyby Flutteru a globální zóny. Při místně povoleném crash_reports sestaví hlášení a zkusí je rovnou odeslat; uživatel nemusí znovu potvrzovat každý pád. Server se pokusí předat text správci e-mailem. Ruční export diagnostiky a dávkové app-errors používají jiné cesty.

Vlastník: mobilní a serverová podpora. Starší počty referencí a izolovaných kontrol popisují původní vydání, nikoli nový běh. Delta 5. 11. 2026 dočetla pouze změněný serverový handler a dvě logovací/redakční role; šest přijatých serverových těl má přesnou shodu přijatých zdrojových úseků. SMTP, HTTP ani databáze se nově nespouštěly. [Vydání](../zmeny/vydani.md) se posuzuje odděleně od zdrojové přítomnosti.

## Místní rozhodnutí a okamžitý pokus

Místní nastavení přijímá pouze přesnou značku serverového souhlasu,původní obecné true nestačí. Chyba čtení znamená nepovoleno. Na rozdíl od cache ErrorTelemetry zde není 45denní TTL. Po načtení souhlasů jej repository zrcadlí přes updateConsent; při odvolání se samostatně pokusí smazat čekající crash frontu.

Pokud zápis nastavení selže,odstranění fronty se přesto zkusí. Tím ale nemusí zaniknout staré kladné povolení pro budoucí hlášení. Návrat této best effort metody není důkazem změny každé místní vrstvy. Serverový stav je nutné odlišovat od cache telefonu.

Payload obsahuje verzi sestavení,platformu,text verze OS,chybu,stack a extra. Extra nese zdroj,UTC čas,případný kontext a UUID pseudonym uložený v preferencích. Pseudonym umožňuje spojit opakované zprávy; při chybě jeho získání je anon. Tato metoda sama nevytváří izolaci podle účtu. Čísla délkových limitů jsou v [kontraktu](../api/schema/CrashReportRequest.md).

Zpráva používá HTTP timeout 10s. Je-li dostupný neprázdný přístupový token,přidá Authorization. Chyba secure storage nebo absence tokenu nezabrání anonymnímu požadavku. Každé 2xx se považuje za dokončeno a zapíše místní last_crash_sent_at; obsah message se nekontroluje. Ostatní kódy včetně 403 a síťová chyba znamenají neúspěch a při _report zařazení do fronty.

## Fronta a opakování

FIFO v preferencích drží posledních 20 zpráv. Není zde deduplikace,exponenciální backoff ani serverový idempotency_key. Ztracená HTTP odpověď po přijetí tak může vést k opakovanému hlášení. Při startu aplikace se zkusí flushQueue.

Flush ověřuje místní souhlas před načtením i před každou zprávou; nepovolení smaže frontu. Poškozený JSON se vyřadí. Po úspěchu se z aktuální fronty odstraní první přesně shodný raw řádek,zachovají se mezitím přidané položky. Neúspěšný send zastaví další průchod. Instanční zámek brání dvěma flush stejné instance,nepředstavuje atomický zámek všech isolátů.

## Co dělá server

POST crash-report má volitelnou autentizaci a rate-limit dependency. Pokud identita existuje a souhlasové vynucování je zapnuté,kontroluje crash_reports. Chybějící souhlas vrací 2xx s textem suppressed a nevolá poštu. Při anonymním požadavku nebo vypnutém vynucování tuto účtovou kontrolu neprovádí. Dokumentační zkouška vykonala tělo handleru; skutečné autentizační a rate-limit dependency tím netestovala.

Server omezí šest textů a předá je bleach.clean. Aktuální větev bez nastaveného e-mailu nejprve volá původní poštovní helper, potom zapíše warning s verzí/platformou a vyčištěným error (limit 500, sloučené bílé znaky) a stack_trace (limit 2000), s argumentem telemetry=False. Následuje náhradní odpověď. První await a pozdější redakční/logger volání jsou mimo blok zachycení chyb nakonfigurovaného SMTP; jejich chyba může větev přerušit. S konfigurací se zachovává poštovní try/catch a received odpověď po jeho dokončení. Zdrojový log call není důkazem retence, směrování, úplné anonymizace nebo doručení.

Z toho plyne přesná interpretace: místní čas odeslání dokládá přijatou 2xx odpověď. **Nedokládá doručení e-mailu do schránky správce.** Stejnou 2xx může mít potlačené hlášení,nenastavená pošta i selhání SMTP. Doručený test by byl samostatným provozním důkazem a v dokumentační práci se neprováděl.

**Nová mez logového fallbacku:** Dva regexy zachycují jen popsané report/link a key-value tokenové tvary; navazuje již přijatý technický sanitizer. Jeho výjimka je mimo regex catch. Verze a platforma se v logovacím helperu samostatně neredigují. Formulace o vyčištěném logu proto není univerzální ochranou všech osobních údajů. Nové tři příklady jsou `NOT_EXECUTED`; starší mobilní testy níže se nepřehrály.

## Rozdíl v maskování

Mobilní CrashReporter používá vlastní regexy pro vybraná tajemství a e-maily. Nepoužívá společný redactTechnical s klinickými vzory a sériovými čísly. Syntetický text glucose=5.2;serial=ABCD1234 tímto filtrem prošel. Serverový bleach čistí HTML; stejná obyčejná slova a čísla neodstranil. Tento rozdíl je doložen původním kódem obou vrstev,nejen komentářem.

Proto se formulace „health data is stripped“ v deklarovaném API nesmí přebrat jako zaručené chování. Povolované automatické hlášení může obsahovat citlivý text,který se do chyby dostal a pravidlo jej nepozná. Dokumentace tuto mezeru popisuje; aplikace ani filtr nebyly upravené. Také společný technický filtr má meze rozpoznávaných vzorů a není univerzální anonymizací.

## Konfigurace pošty a testovací pojistka

Reset hesla i crash report používají stejnou rodinu `SMTP_*`, ale mají rozdílné povinné hodnoty a rozdílný význam úspěchu.

| Proměnná | Současné chování |
|---|---|
| `SMTP_HOST` | Bez výchozího hostu; při importu se ořízne a prázdný vypne reset i crash e-mail. |
| `SMTP_PORT` | Převod na `int` při importu, výchozí `465`; nečíselná hodnota vyhodí chybu už při importu modulu, ještě před endpointovým fallbackem. Oba helpery volají `use_tls=True`. |
| `SMTP_USER` / `SMTP_PASSWORD` | Povinné pro obě cesty a patří pouze do chráněné konfigurace. Modul je neořezává; whitespace-only řetězec proto projde bool bránou, ale není důkaz použitelných údajů. |
| `SMTP_FROM` | Volitelný odesílatel; při prázdnu se použije `SMTP_USER`. Není zde osobní hard-coded fallback. |
| `CRASH_REPORT_EMAIL_TO` | Povinný příjemce pouze pro crash report; při importu se ořízne. Prázdný znamená, že crash e-mail není nakonfigurovaný. |
| `PUBLIC_BASE_URL` | Reset jej používá jen pro webový odkaz. Bez něj zůstává `glucobite://` a ruční kód. |

`PYTEST_CURRENT_TEST` nebo `PYTEST_VERSION` potlačí crash SMTP v `smtp_configured`. Veřejný příznak `crash_report_email` ale volá `email_nastaven`, tedy konfigurační kontrolu bez tohoto guardu. Ani jeden predicate neprovádí síťovou kontrolu.

Server bez crash SMTP vrátí 200 s vysvětlením a helper zaloguje metadata. Tato větev nedokládá trvalý archiv celého payloadu, přestože zpráva používá slovo „logged“. S nakonfigurovaným SMTP handler rovněž vrací 200 po zachycené chybě. Text této chyby zapisuje jako nezredigovaný `str(exc)`, zatímco reset hesla před logováním používá `_bez_emailu`; oba kanály proto nemají stejnou ochranu diagnostického textu. HTTP 2xx proto dokládá dokončení best-effort serverové větve, nikoli doručení e-mailu.

