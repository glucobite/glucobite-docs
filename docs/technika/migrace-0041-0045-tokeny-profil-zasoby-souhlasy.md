# Jak navazují migrace 0041–0045

[Reference deseti funkcí](../reference/backend/migrace-0041-0045-tokeny-profil-zasoby-souhlasy.md) obsahuje úplné sloupce, defaulty, constrainty, indexy a ruční příklady. Jde o serverové Alembic revize, nikoli migraci lokální mobilní databáze nebo návod ke spuštění.

## 0041 a 0042: zneplatnění přes odstranění řádků

První revize smaže všechny řádky `refresh_tokens` a `password_reset_tokens`. Druhá smaže všechny `oura_tokens`. Příkazy jsou bez `WHERE`, tedy bez uživatelského nebo formátového filtru. Nehashují ani nešifrují obsah a nedělají schema změny. Pro případ již hashovaných či šifrovaných řádků tu není výjimka.

Komentáře vysvětlují bezpečnostní záměr jiných runtime změn. Neprokazují okamžité odhlášení všech platných access relací, provedenou OAuth operaci nebo skutečné nasazení. Migrace 0042 sama nesahá do samostatných tabulek historických Oura měření. Opětovné přihlášení či propojení je jiný aplikační postup.

Oba směry dolů jsou `pass`. Smazané tokeny tím nelze obnovit. Transakční rollback případného neúspěšného běhu SQL je jiné téma a jeho skutečné nastavení nebylo ověřeno běžící DB.

## 0043: termín v profilu

Přidá se pouze `user_profiles.next_appointment_at` s `DateTime(timezone=True)` a `nullable=True`, bez defaultu a backfillu. Nevzniká konkrétní termín pro žádného uživatele ani plánování připomínky. Samostatné pole s názvem časové zóny se tu nepřidává. Při směru dolů sloupec i případné hodnoty zaniknou. Runtime práce s profilem má [vlastní kontext](../reference/backend/profil-a-mereni.md).

## 0044: základ zásob

Tabulka `user_supplies` má jedenáct sloupců a vazbu na uživatele s `ON DELETE CASCADE`. Index usnadňuje vyhledání podle uživatele, ale není mechanismus autorizace. Zdrojové defaulty jsou množství nula, práh dvě, automatické sledování true a časy `now()`. Tyto hodnoty samy nic nespočítají nebo nespustí.

Migrace nevytváří CHECK pro platný druh zásoby či nezáporné množství, unique pár uživatel/druh ani trigger průběžné aktualizace `updated_at`. Skutečná runtime validace a výpočty nejsou přezkoumány znovu. Směr dolů nejprve ruší index a potom celou tabulku, bez uchování jejího obsahu.

## 0045: globální katalog a per-user záznamy

`consent_versions` je globální katalog s unique trojicí účel/verze/locale. `user_consents` jsou per-user řádky s vazbou na uživatele. Jejich index uživatel/účel není unique a číselná `consent_version` nemá zdejší FK na globální tabulku. Enum statusů a časové invarianty nejsou vytvořené touto migrací.

Pět placeholder verzí se vkládá nepodmíněně; komentář „volitelný“ nepředstavuje skutečnou bránu. Každý účel dostane verzi 1 a české locale, aktivní příznak a hash z placeholder řetězce. Všechny sdílejí jeden explicitní UTC čas pořízený během `upgrade`. Nejsou to skutečná znění souhlasových textů a neuděluje se tím souhlas žádného uživatele.

Při návratu se zruší indexy uživatelské tabulky, tabulka samotná, globální index a globální tabulka. Smažou se i případné později přidané verze, ne pouze původních pět seedů. Není tu archiv nebo samostatný proces odvolání u jiných služeb.

## Zdrojové pořadí a hranice dokladu

`down_revision` tvoří úsek `0040 → 0041 → 0042 → 0043 → 0044 → 0045`. `branch_labels` a `depends_on` jsou `None`. Žádná z funkcí neobsahuje vlastní retry nebo catch, add/drop operace nemají `if_exists` či `if_not_exists` bránu. Z existence funkce nelze vyvodit, že revize právě běží nebo je bezpečné ji ručně zopakovat.

Všech deset příkladů je `NOT_EXECUTED`. SQL, databáze, migrace, aplikace, importy a testy nebyly spuštěny. Přijaté modely a runtime kontexty byly jen svázány aktuálním zdrojovým otiskem; jejich dřívější úspěšné kontroly se neopakovaly.
