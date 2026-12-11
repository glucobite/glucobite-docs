# API aktivního inzulinu: přepočet, nastavení a odhad

[API rozcestník](README.md) · [Strojový kontrakt šesti operací](operace/iob.md) · [Časová osa](../technika/iob-timeline.md) · [Osobní parametry](../technika/iob-parametry.md) · [Reference routeru](../reference/backend/iob-api.md)

Všech šest operací má prefix `/api/v1/iob` a závisí na přihlášeném uživateli. Cílové ID účtu se bere z ověřené identity, nikoli z těla požadavku. API rozlišuje uloženou časovou osu, současné parametry a samostatný odhad náběhu. Jeden výstup automaticky nenahrazuje ostatní.

| Operace | Co dělá a kdy odpoví |
|---|---|
| `POST /recalculate` | Přijme přírůstkový přepočet či časové okno; hned vrátí HTTP 202. |
| `POST /recalculate-full` | Přijme plný přepočet, rovněž HTTP 202. |
| `GET /timeline` | Vrátí již uložené body v časovém rozsahu. |
| `GET /nastaveni` | Načte efektivní nastavení, zdroje, předvolby, meze a historii účtu. |
| `PUT /nastaveni` | Validuje a uloží parametry, audit a případný požadavek přepočtu; vrátí znovu načtený popis. |
| `GET /nabeh-nanecisto` | Vrátí dostupné poslední odhady náběhu bez změny parametrů. |

Produktový stav a uzávěrku vymezuje [snímek V1](../zmeny/vydani.md). Schéma popisuje strukturu požadavku; další pravidla v této kapitole pocházejí z vykonávaných handlerů a jejich služeb.

## Přijetí a zařazení přepočtu

Přírůstkový požadavek dovoluje `from_timestamp`, `to_timestamp` a nejvýše 500 položek `new_dose_timestamps`. Všechny jsou volitelné. Neprázdný seznam nových časů má přednost: úloha použije režim `new_doses` a explicitní okno už neurčuje její rozsah. Prázdný seznam se chová jako nezadaný seznam.

Bez nových časů se použije režim `window`, standardně posledních 24 hodin do současnosti. Explicitní starý začátek schéma omezí na 90 dní zpět a zaloguje omezení. Plná varianta přijímá pouze volitelný začátek, který při výslovném zadání obdobně omezí na 400 dní. Chybějící začátek plného přepočtu zůstává `None`; navazující služba hledá nejstarší dávku bez obecného 400denního stropu. Přesné chování kotvy a zaokrouhlení popisuje [služba časové osy](../technika/iob-timeline.md).

Naivní `from_timestamp` se opatří UTC. Validátor začátku nemá horní omezení na současnost. `to_timestamp` nemá stejný normalizační validátor: ISO datum bez pásma může projít schématem jako naivní čas a následná služba selže při porovnání s časem UTC. Pro interoperabilní požadavky používejte timestamp s `Z` nebo explicitním offsetem; tím je čas jednoznačný. Schéma také samo neověřuje pořadí obou mezí.

Syntetický příklad těla přírůstkové operace:

```json
{
  "from_timestamp": "2026-01-01T10:00:00Z",
  "to_timestamp": "2026-01-01T12:00:00Z"
}
```

Když přepočet účtu neběží, handler přidá `BackgroundTasks` úlohu a vrátí `status=started`. Je-li účet ve společné množině právě počítaných účtů, synchronně připojí požadavek do čekajícího souhrnu a vrátí `status=queued`. Na této druhé cestě nevytváří další background úlohu; čekající práci převezme běžící přepočet.

Čekající požadavky se slučují podle nejčasnějšího začátku. U seznamu nových dávek se použije minimum normalizovaných časů. Plný požadavek si nese příznak plného běhu a případný začátek; `None` znamená od nejstarší dávky. Samostatný konec `to_timestamp` se do čekajícího souhrnu nepřenáší, takže čekající přepočet nemusí skončit na stejné explicitní horní hranici jako okamžitě spuštěný požadavek.

`started` ani `queued` nepotvrzují výsledek výpočtu. Úloha na pozadí předává práci společné bráně `run_iob_recalc`, která si otevře vlastní session a interně rozlišuje `done`, `error` a `queued`. Tyto pozdější výsledky se nevracejí zpětně do již odeslané HTTP 202. V tomto routeru není samostatné sledování ID úlohy ani endpoint dokončení.

## Čtení časové osy

Parametr `hours` je celé číslo od 1 do 168, výchozí 24. Odpověď tvoří časově vzestupný seznam bodů s `timestamp`, `iob_value`, volitelným `cgm_value` a `active_doses`. Model odpovědi umí číst atributy ORM objektů. Odpověď neobsahuje důvod přepočtu ani `created_at` uloženého řádku.

Dotaz vybírá uživatele a `timestamp >= now−hours`. Nepřidává horní mez, stránkování, odstraňování duplicit ani vlastní kontrolu aktuálnosti výpočtu. Prázdný seznam proto znamená, že nejsou uloženy vybrané body, nikoli modelový důkaz nulového inzulinu. Čtení samo nevyvolá přepočet. Pravidla a omezení připojeného CGM jsou jiná než v hlavním CGM datovém toku.

## Čtení a změna osobních parametrů

GET deleguje na službu efektivních parametrů. Ta čte historii, případně šablonu, a vrací šest podtypů, jejich zdroj, časovou platnost, verzi cache, maximální DIA, předvolby a posledních 50 historických řádků. Účet nemění. Úplnou interpretaci fallbacků popisuje [nastavení IOB](../technika/iob-parametry.md).

PUT přijímá `polozky`, `predvolba` a volitelnou `poznamka`:

| Pole | Strukturální meze a další význam |
|---|---|
| `polozky` | Nejvýše 12 položek, výchozí prázdný seznam. Platných podtypů je šest; duplicitu následně odmítne služba. |
| `insulin_subtype` | Text délky 1–50, handler jej ořízne a převede na malá písmena. |
| `dia_min`, `peak_min` | Volitelné celé hodnoty 0–10 000 ve schématu; skutečné povolené rozsahy a kroky jsou podstatně užší a ověřuje je služba. |
| `predvolba` | `loop`, `aaps`, `vlastni` nebo `vychozi`, standardně `vlastni`. |
| `poznamka` | Nejvýše 500 znaků. Předá se do služby změny a její auditní evidence. |

Rozšíření předvoleb má přesně určené pořadí. Prázdné `loop` nebo `aaps` znamená všech šest podtypů; u uvedených položek se z příslušné konstantní sady doplní pouze chybějící čísla. Výslovně poslaná čísla mají přednost. Požadavek `aaps` s vlastní DIA tedy nemusí uložit přesně číselnou sadu této předvolby (5 h) a po uložení může být označen jako vlastní nastavení.

Prázdné `vychozi` se rozvine na šest podtypů s chybějícími čísly. Služba si pro ně načte nejnovější databázovou šablonu. Prázdné `vlastni` vrací 422 s kódem `iob_parametry_neplatne` a prázdným seznamem jednotlivých chyb. Normalizovaný prázdný nebo neznámý podtyp odmítne až služba; samotná strukturální délka pole není ověřením jeho významu.

Syntetický požadavek na jednu vlastní položku má například tento tvar; čísla ilustrují kontrakt a nejsou osobním doporučením:

```json
{
  "predvolba": "vlastni",
  "polozky": [
    {"insulin_subtype": "novorapid", "dia_min": 360, "peak_min": 75}
  ],
  "poznamka": "Syntetický příklad kontraktu"
}
```

Služba dostane cílové i aktérské ID z přihlášeného uživatele a zdroj `uzivatel`. Při `NeplatneParametry` handler provede rollback a vrátí HTTP 422 se společným kódem, první lidskou zprávou a úplným seznamem chyb s podtypem. Jiné databázové výjimky touto specializovanou větví nejsou převedeny na stejnou validační odpověď.

Jazyk handler zjistí z profilu přes společný resolver, potom z hlavičky `Accept-Language` a nakonec z českého výchozího nastavení. Resolver podporuje cs/en; helper textu IOB samostatně umí české znění také pro locale začínající sk. Texty chyb nejsou stabilní identifikátor pro rozhodování klienta; tím je kód chyby.

Po úspěšné službě následuje commit, i když se číselné hodnoty nezměnily. Jen skutečná změna naplánuje přepočet přibližně posledních devíti hodin. Nakonec handler znovu načte nastavení a přidá `varovani` a počet `zmeneno`. Varování může být vráceno i bez nového řádku historie. Potvrzený commit nastavení a pozdější výsledek přepočtu jsou dvě různé události.

## Odhad náběhu nanečisto

GET načte nejvýše 60 nejnovějších odhadů přihlášeného uživatele a až z nich vybere první záznam každého podtypu. Řadí sestupně podle `created_at` a ID. Limit se tedy vztahuje na společný seznam před seskupením, nikoli na 60 záznamů každého podtypu.

Úspěšná odpověď má `faze=nanecisto`, `dostupne=true` a pole `odhady`, které smí být prázdné. Chyba databázového dotazu vyvolá rollback, log typu výjimky a dostupnost false s prázdným polem. Tato informační operace proto při takové chybě nevrací běžnou chybu 500; klient musí číst `dostupne`. Zachycení obaluje databázový dotaz, nikoli libovolnou případnou pozdější chybu serializace neplatného řádku.

Výsledek popisuje okamžik tehdejšího výpočtu. Neobnovuje číselné nastavení vůči dnešní historii a nikdy nevolá PUT parametrů. Podrobný [výklad analýzy](../technika/iob-nabeh.md) a [mobilní karta](../uzivatel/nastaveni-iob.md) vysvětlují chybějící data, interval i hypotetický návrh.

## Ověření kontraktu

66 dokumentačních kontrol vykonalo původní Pydantic modely a původní těla handlerů přímým voláním. Ověřily rozsahy, normalizaci, pořadí předvoleb, chyby, plánování, pořadí commit/rollback a výběr odhadů z dodaných řádků. Registrace HTTP, autentizace, locale, databázová session, služby a fronta byly výslovně nahrazeny záznamníky. SQL výrazy byly sestaveny, neprovedeny. Samostatně byl vykonán původní začátek časové služby, který pro přijatý naivní konec prokázal `TypeError` ještě před DB dotazem. To není nový HTTP integrační test ani produkční přepočet.

[Společná služba následných přepočtů](../technika/prepocty-po-zmenach.md) vysvětluje interní stavy včetně situace, kdy `done` po limitu kol ještě neznamená prázdnou frontu.
