# Diagnostika HTTP chyb a očekávané konflikty

[Technická příručka](README.md) · [Síťová vrstva](sitova-vrstva.md) · [Úplná reference](../reference/mobile/http-telemetrie.md) · [Uživatelská diagnostika](../uzivatel/diagnostika.md)

ErrorTelemetryInterceptor připravuje chyby sdíleného ApiClient pro místní diagnostickou frontu. Neprovádí vlastní síťové odeslání a neurčuje, zda operace aplikace uspěla. Původní DioException předává dál; jiné klienty bez tohoto interceptoru automaticky nepokrývá.

## Výběr chyb

Vynechá cestu, která **obsahuje** konstantu app-errors, crash-report nebo auth/refresh. Je to podřetězec, nikoli přesná normalizovaná cesta. Dále vynechá všechny 401 a 426, i když přihlášení nebylo úspěšně obnoveno. Nepřítomnost takového záznamu neprokazuje bezchybnou relaci.

Ostatní chyby dostanou kind `DioException.<typ>.<status>`, bez odpovědi jen `DioException.<typ>`. Předává metodu, cestu, stav, zprávu, stack a výřez těla. Skutečný ErrorTelemetry.recordHttpError bez přebití odvozuje severity error pro status ≥500, jinak warning, a code `http_<status>`. Souhlas a dávkové odeslání řeší navazující vrstvy.

## Očekávané 409

| Operace | Vyhodnocení |
|---|---|
| POST /api/v1/meals/ | kind SyncDuplicate.409, code sync_duplicate, severity warning |
| Souhlasy včetně podcest | Běžná chyba, výslovně vyloučená |
| Bolus calculator včetně podcest | Běžná chyba, výslovně vyloučená |
| Meal events, Garmin connect, meal categories a ostatní | Běžná chyba |
| PUT/GET stejné cesty meals | Běžná chyba; povolen je jen POST |

Pravidlo vyžaduje metodu a cestu, nikoli samotný kód. Normalizace odstraní query/fragment, z absolutní URL vezme cestu, převede malá písmena, doplní počáteční a odstraní koncová lomítka kromě kořene. Metodu ořízne a převede na velká písmena. Neznámé údaje nejsou očekávanou duplicitou.

Očekávaný konflikt se **nezahazuje**; má vlastní kategorii. Klasifikace nekontroluje tělo odpovědi ani idempotency key a nepotvrzuje úspěch synchronizace. Historický seznam serverových cest v komentáři nenahrazuje [aktuální API referenci](../api/README.md).

## Výřez odpovědi před další redakcí

| Tvar | Předávaný obsah |
|---|---|
| null | Žádný |
| Text | Nejvýše prvních 600 jednotek délky Dart String |
| detail jako seznam validačních chyb | Pouze loc:type z mapových položek; input/msg/ctx se nepřebírají |
| Textový detail/message/error | První nenulová hodnota v tomto pořadí |
| Taková hláška jako mapa | Jen klíče |
| Jiná nenulová hláška | Název typu |
| Mapa bez hlášky | Jen klíče těla |
| Jiné tělo | Jen název typu |

Syntetická značka vložená do input/msg/ctx validačního seznamu nebyla ve výřezu přítomná. Hodnoty loc/type se však skládají do textu a libovolná textová odpověď se pouze ořízne. Toto není samostatný anonymizátor. Následuje ErrorTelemetry._buildEntry se sanitizeForTelemetry pro zprávu, stack, výřez i kontext. Zachycení chyby samo neprokazuje úplnou anonymizaci celé cesty.

_clip nepřidává výpustku a nepočítá grafémové znaky. Chyba při tvorbě výřezu vrátí null.

## Časování a ověření

onError synchronně zachytí chybu _maybeRecord a předá původní výjimku. Future zápisu je unawaited, takže na uložení nečeká. Skutečný ErrorTelemetry.record má vlastní asynchronní catch; ochrana se nesmí připsat libovolné cizí implementaci Future.

Nosič ověřil předání chyby i při synchronním selhání záznamníku a nedokončeném uložení. Skutečná fronta, redakce, souhlas, síťové odeslání a serverový log při tvorbě dokumentace vykonány nebyly. Klasifikátor i interceptor mají úplné karty; výsledky jsou součástí 87/87 kontrol síťové vrstvy.
