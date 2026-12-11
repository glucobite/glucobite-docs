# Darování dat: backend, API a datové hranice

[Technická příručka](README.md) · [Přesné API](../api/darovani-dat.md) · [Konfigurace](../instalace/konfigurace-backendu.md#cfg-be-donation-enabled) · [Doložená vydání](../zmeny/vydani.md)

Darování odděluje běžné vedení zdravotního účtu od přípravy výzkumného souboru. Server dárce vybere povolená vlastní data, sestaví balíček a připraví jej ke stažení. Novější serverová větev přidává samostatné automatické i ruční [předání přijímací schránce](darovani-dat-api-schranky.md). Následující popis rozlišuje dostupnost serveru, zapnutí vlastníka, platný souhlas, stav souboru a pozdější přenos nebo ruční sdílení.

Datovaný projektový záznam dokládá nasazení backendu **1.47.0** se schématem **0106** dne 25. října 2026 v **15:44**. APK **1.36.0+50** má doklad sestavení v **16:18** a majitelem hlášenou instalaci v **17:09**. Tento záznam nepotvrzuje zapnutí darování nebo úspěšné předání dat: stejný provozní zápis uvádí darování vypnuté a nenastavenou schránku. Skutečná konfigurace ani data účtu zde nebyly dotazovány. Podrobnosti a meze důkazů uvádí [matice vydání](../zmeny/vydani.md).

## Jak na sebe části navazují

1. Přihlášený klient zjistí stav serveru, příjemce a katalog kategorií. Dostupnost available není totéž co uživatelovo enabled.
2. Uživatel zvlášť udělí souhlas data_donation. Teprve potvrzení vlastních dat a plnoletosti, platný souhlas a další podmínky dovolí zapnutí. Neúspěšný následný krok sám neodvolá dřívější grant.
3. Nastavení určuje kategorie a interval. Jádro není možné vypnout. Výběr kategorií a skutečný výběr jednotlivých sloupců jsou dvě úrovně; podrobný obsah řeší [formát balíčku](darovani-dat-format.md).
4. Ruční nebo plánovaný požadavek založí záznam sestavení. HTTP 202 potvrzuje přijetí tohoto kroku, nikoli existenci hotových bajtů.
5. [Služba sestavení](darovani-dat-balicky.md) samostatně čte data, připravuje soubory a zaznamená hotový nebo chybový stav. Používá vlastní databázové relace.
6. Telefon získá náhled nebo stáhne soubor. Uložení do telefonu a ruční sdílení jsou další klientské kroky; serverová downloaded_at je nepotvrzuje.
7. Vypnutí zastaví budoucí plánovanou větev podle služby. Odvolání je zvláštní operace s odvolacím souborem. Příjemce musí soubor obdržet a provést svůj vlastní postup.

[Uživatelský průvodce](../uzivatel/darovani-dat.md), [mobilní návaznosti](darovani-dat-mobil.md) a [provoz exporteru](../provoz/darovani-dat-exporter.md) rozepisují příslušné role.

## Oddělené identity a uložený stav

~~~mermaid
erDiagram
    USERS ||--o{ DONATION_IDENTITY : vlastni
    USERS ||--o| DONATION_SETTINGS : nastavuje
    USERS ||--o{ DONATION_PACKAGES : vlastni
    DONATION_IDENTITY ||--o{ DONATION_PACKAGES : identifikuje
~~~

DonationIdentity má interní ID, vlastníka a oddělené donor UUID. Partial unique index dovoluje nejvýše jednu aktivní identitu na uživatele; starší odvolané identity mohou zůstat. Tajemství je v JSONB nosiči secret_enc a šifruje je služba. Samotný datový typ šifrování nezajistí. Vlastní export účtu tuto tabulku neexportuje, zatímco výmaz ji zahrnuje.

DonationSettings je jediný řádek pro vlastníka. Uchovává přepínač, kategorie, interval, interní kurzor a životní časy. Výstupní API kurzor nevrací. Sloupec updated_at má pouze výchozí čas vložení; model nemá onupdate, takže pozdější časovou aktualizaci musí provést používající kód.

DonationPackage spojuje vlastníka, identitu, donation UUID, druh a stav. Skutečné období zůstává v serverových sloupcích period_from_utc/period_to_utc. Pro telefon je určeno period_shifted. Datový model rozlišuje velikost zašifrované obálky, rozbalený obsah a různé otisky. Nezjištěná hodnota je nullable; nepřepisuje se automaticky nulou.

[Individuální reference modelů](../reference/backend/darovani-dat-modely.md) obsahuje současných 62 datových sloupců a související indexy; rozšíření kontaktu, domácnosti a schránky vysvětluje [nový serverový kontrakt](darovani-dat-api-schranky.md). SQL String pro stav/druh nemá zdejší CHECK enum a neexistuje zde unikátní index jediného building na uživatele. Kontrola v routeru není sama důkazem atomického vyloučení souběžných požadavků.

Balíček zde není označen za anonymní: obsahuje podrobné zdravotní řady a povinné jádro nyní zahrnuje také názvy jídel. Posunuté kalendářní období a oddělené donor UUID se musí hodnotit spolu se skutečným obsahem. [Allowlist a jeho meze](darovani-dat-format.md) uvádí přesnou skladbu.

## Vypnutý server a souhlas

Kódový default DONATION_ENABLED je false; skutečné soukromé prostředí nebylo čteno. Dále se kontrolují příjemci a šifrovací knihovna. Zjištění nedostupnosti není totéž jako neexistence darovací identity či starších balíčků.

Od RUN9 (backend 1.55.0) je odesílání do schránky fail-closed: bez platného veřejného klíče příjemce neodejde ani se zapnutým přepínačem žádný datový balíček ani nová odvolací zpráva; ruční odvolání smí dál mazat dřív odeslaná data ([podrobnosti](darovani-schrankou.md#fail-closed-bez-klice)). Výchozí registr příjemců má od fáze 2 (`376cadb03`) jednoho aktivního příjemce `hlavni`. Obojí je ve zdroji backendu 1.55.0 (`ca77f873d`) i backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026). Že je darování na produkčním serveru zapnuté, dokládají jen projektové texty (changelogy 1.55.0 a 1.55.1); `.env` nebyl čten.

Stav, seznam a vlastnické čtení nejsou v routeru plošně zakázané stejným přepínačem jako nové sestavení. Odvolací cesta rovněž nemá obecnou feature gate. To umožňuje potřebné pozdější úkony; nezaručuje jejich úspěch při poruše databáze, disku nebo chybějících příjemcích. Vlastní darovací kontrola souhlasu platí nezávisle na obecném consent_enforced.

## Interval a náhled

<a id="calc-donation-api-interval"></a>

### Povolené intervaly a skutečně používané hodnoty

Vstupní intervaly používají vlastní helper _over_interval a množinu 1, 7, 30 dní. SettingsIn a EnableIn mají typ int s default 1: vynechání použije výchozí hodnotu, explicitní null do jejich deklarovaného typu nepatří. PreviewIn dovoluje None. Helper zachová None, jinou hodnotu mimo množinu odmítne ValueError. Převod vstupního typu zajišťuje Pydantic před touto vrstvou.

Třicet dní zde znamená třicet dní; neodvozuje kalendářní měsíc. Validátor sám nenaplánuje další běh. Model PreviewIn interval deklaruje a validuje, ale současný router jej do nahled nepředá. Náhled proto tímto polem nezmění své vlastní vzorkovací okno. Tato skutečnost je součástí API kontraktu, nikoli nově vykonaný pokus. Identita pravidla: CALC-DONATION-API-INTERVAL.

## Plánovač a doba práce

Po registraci monitor zapíše úvodní tik a čeká 1 200 sekund. Potom opakuje průchod a po práci čeká 3 600 sekund. Nejde o přesně zarovnané hodinové sloty. Vypnutá větev může vykázat success s processed=0 bez otevření DB uvnitř monitoru; takový stav neprokazuje otestovaný export.

Zapnutá větev získává samostatný advisory zámek (4204, 13). Při obsazení práci přeskočí. Jeden tik načte nejvýše tři due uživatele, uzavře tuto čtecí relaci a následně jejich buildy awaituje postupně. Počet hotovo zahrnuje jen R_OK; úspěšně vykázaný tik může mít nulu hotových balíčků.

Builder má semafor v rámci procesu a smyčky a timeout uvnitř jeho získání. Čekání před semaforem je mimo timeout a zrušení čekání nezastaví již běžící práci vlákna. Z těchto čísel nelze odvodit celkový deadline tiku ani záruku nulového dopadu na ostatní procesy. [Přesné fáze sestavení](darovani-dat-balicky.md).

Úvodní record_tick stojí před try. Vypnuté record_success a případné chyby logování také nejsou všeobecně kryté příslibem nikdy nevyhodí z komentáře. Popis vychází z konkrétních větví, nikoli z tohoto obecného komentáře.

## Soubory, stažení a smazání

Náhled hotového balíčku vyžaduje vlastnictví a ready. Chybějící řádek či cizí vlastník vrací 404; nedostupný stav nebo soubor (410). Náhled se dekóduje jako UTF-8 a jeho handler neobsahuje vlastní catch pro chybu dekódování.

Download čte celé bajty, nastaví UTC downloaded_at, commitne a až potom vytvoří Response. Přerušený přenos tedy může nastat po zapsání značky. Tato značka nemá být prezentována jako potvrzení příjemce ani jako důkaz bezpečného uložení v telefonu.

DELETE vlastního balíčku odmítá building (409). Jinak nejprve volá odstranění dat a náhledu na disku, teprve potom mění ready na deleted a commitne. Ignoruje přitom návratové bool obou diskových smaz. HTTP 204 proto může nastat i po jejich zaznamenaném neúspěchu; nevypovídá o fyzickém odstranění všech souborů. Při následné chybě SQL mohlo již dojít k diskovému odstranění. Disk a DB zde netvoří společnou transakci.

[Výmaz celého účtu](vlastni-data.md#darovací-soubory-při-výmazu-účtu) má další samostatný postcommit úklid. Jeho nové darovací pending se do veřejné odpovědi nepřenáší. Odstranění místního souboru ani účtu samo neodvolává kopie u příjemce.

## Migrace a provozní interpretace

Revize 0105 navazuje na 0104. Vytváří identity, nastavení a balíčky bez doplňování starých řádků. Test existence tabulky není kontrola úplnosti její struktury. Indexy vznikají jen ve větvi vytváření tabulky; chybějící index existující tabulky se automaticky neopraví.

Downgrade odstraňuje balíčky, nastavení a identity v pořadí respektujícím FK. Maže jejich data a tajemství, ale neřeší soubory odchozí složky. Jeho výsledek není obnovou předchozí darovací identity. Předpokládá jména indexů bez samostatného testu jejich existence. Dokumentační práce migraci ani downgrade neprovedla.

[Reference monitoru a migrace](../reference/backend/darovani-dat-monitor-migrace.md) rozepisuje všech šest funkcí. [Historie parametrů](historie-parametru-profilu.md) popisuje samostatnou 0104 a její meze znalosti minulosti.

## Rozsah důkazů

Původní přijatý snímek pěti souborů měl 710 řádků a jedinou pasivní inventuru 37 jednotek s 119 datovými poli. Dnešní změna se samostatně přezkoumala nad čtyřmi celými soubory / 801 řádky: 45 jednotek, z nich 31 stejných identit a 14 nových návrhů; slovník těchto čtyř souborů má 159 datových polí. Původní úspěšná inventura ani její důkazy se nepřehrávaly. Nové pole, vazby a výrazy nejsou další primární funkce. [Přesný současný rozsah](darovani-dat-api-schranky.md#pokrytí-a-ověření).

Vznik původních souborů je doložen přípravným commitem 20939a757ad0 z 23. října. Novou schránkovou změnu dokládá commit a314d299 z 25. října ve 13:15:07 +01:00 a druhou vlnu profilu, pásem a intervalu commit 0d07488d ve 14:09:01 +01:00. Při nezávislém přezkumu se všechny čtyři primární soubory shodovaly s HEAD; komitovaný zdroj sám nepotvrzuje nasazení. Pozdější datované provozní doklady určují stav vydání. Nejde o vlastní nový start, HTTP průchod, SQL migraci, darování ani kryptografický či klinický test. Příklady v API jsou výslovně syntetické a neprovedené.
