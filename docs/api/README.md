# API GlucoBite

[Hlavní rozcestník](../README.md) · [Technická příručka](../technika/README.md) · [Datové kontrakty](schema/README.md)

Běžné mobilní API má prefix `/api/v1`. Reporty, provozní rozhraní a interní dohled mají i jiné cesty; rozhodující je vždy úplná dvojice metoda + cesta uvedená níže. Autentizace uživatele, správce, servisní identity, zařízení a držitele reportového tokenu nejsou zaměnitelné.

[Kalkulačka: významový průchod návrhem a potvrzením](kalkulacka.md) vysvětluje časovou platnost, kontrolu nových vstupů a rozdíl mezi přijetím návrhu a podáním.

[Interní dohled: význam všech 17 operací](dohled.md) doplňuje dvojí přístupovou kontrolu, výpočty agregací, limity, stavy a audit. [Reportové operace](reporty.md) vysvětlují vydání a odvolání odkazů, náhled, HTML a CSV.

[Autentizace: všech 13 operací přihlášení, resetu, pozvánek a zařízení](autentizace.md) propojuje tokeny, cookie, podmínky přístupu a transakce.

## Skupiny operací

| Skupina | Registrovaných metod | Reference |
|---|---|---|
| admin_dashboard | 17 | [Operace](operace/admin_dashboard.md) |
| alerts | 1 | [Operace](operace/alerts.md) |
| app_errors | 4 | [Operace](operace/app_errors.md) |
| app_events | 2 | [Operace](operace/app_events.md) |
| app_settings | 2 | [Operace](operace/app_settings.md) |
| auth | 11 | [Operace](operace/auth.md) |
| household | 3 | [Význam operací a registrace](domacnost.md) |
| blood_pressure | 4 | [Operace](operace/blood_pressure.md) |
| bolus_calculator | 7 | [Operace](operace/bolus_calculator.md) |
| consents | 4 | [Operace](operace/consents.md) |
| crash_report | 1 | [Operace](operace/crash_report.md) |
| data_sources | 2 | [Operace](operace/data_sources.md) |
| data_subject | 3 | [Operace](operace/data_subject.md) |
| dexcom | 3 | [Operace](operace/dexcom.md) |
| export | 1 | [Operace](operace/export.md) |
| export_report | 9 | [Operace](operace/export_report.md) |
| foods | 5 | [Operace](operace/foods.md) |
| garmin | 10 | [Operace](operace/garmin.md) |
| garmin_ciq | 12 | [Operace](operace/garmin_ciq.md) |
| glucose | 2 | [Operace](operace/glucose.md) |
| health_connect | 5 | [Operace](operace/health_connect.md) |
| health_readings | 8 | [Operace](operace/health_readings.md) |
| insulin | 8 | [Operace](operace/insulin.md) |
| iob | 6 | [Operace](operace/iob.md) |
| labs | 9 | [Operace](operace/labs.md) |
| libre | 3 | [Operace](operace/libre.md) |
| meal_categories | 4 | [Operace](operace/meal_categories.md) |
| meal_events | 9 | [Operace](operace/meal_events.md) |
| meal_events_since | 1 | [Operace](operace/meal_events_since.md) |
| meals | 16 | [Operace](operace/meals.md) |
| model_shadow | 1 | [Operace](operace/model_shadow.md) |
| monitor_heartbeat | 1 | [Operace](operace/monitor_heartbeat.md) |
| notifications | 3 | [Operace](operace/notifications.md) |
| oura | 11 | [Operace](operace/oura.md) |
| password_reset | 2 | [Operace](operace/password_reset.md) |
| pen_configs | 3 | [Operace](operace/pen_configs.md) |
| pens | 3 | [Operace](operace/pens.md) |
| post_meal_alerts | 3 | [Operace](operace/post_meal_alerts.md) |
| profile | 2 | [Operace](operace/profile.md) |
| provozni | 12 | [Operace](operace/provozni.md) |
| report_html | 4 | [Operace](operace/report_html.md) |
| rescue | 7 | [Operace](operace/rescue.md) |
| sensor_sessions | 4 | [Operace](operace/sensor_sessions.md) |
| statistics | 17 | [Operace](operace/statistics.md) |
| supplies | 6 | [Operace](operace/supplies.md) |
| sync | 4 | [Operace](operace/sync.md) |
| version_info | 1 | [Operace](operace/version_info.md) |
| wearables | 1 | [Operace](operace/wearables.md) |

## Jak používat kontrakt

`null`, nepřítomné pole a nula mají odlišný význam. Seznam vlastností požadavku popisuje strukturální validaci; osobní limity, čerstvost, souhlasy, vlastnictví záznamu a transakční podmínky se kontrolují také v implementaci. U odpovědi 200 proto vždy čtěte i stavová pole.

Pro vlastní klient použijte adresu své instance; bezpečné ukázky používají `https://example.invalid` a nefunkční tokeny. Nedoplňujte do veřejného příkladu skutečné tokenové reportové odkazy ani přístupové údaje.

**Stav:** registrace a OpenAPI byly skutečně exportovány v izolovaném prostředí bez spuštění startup úloh a připojení k databázi. Úplné významové posouzení každé operace a scénářové kontroly se vedou odděleně v pracovní evidenci. Popisy převzaté ze schématu jsou výslovně označené; historický komentář není automaticky autoritou proti tělu funkce.

[IOB: význam všech šesti operací](iob.md) vysvětluje přijímání přepočtu, čekající požadavky, validaci parametrů a samostatný odhad náběhu.

[Glykémie: příjem a čtení historie](glucose.md) vysvětluje obě operace, chyby po položkách, opakování, commit a omezení časového stránkování.

[Synchronizační API](sync.md) popisuje všechny čtyři operace, současný feed změn, starší bulk příjem a rozdíly potvrzení.

[Inzulinové API](insulin.md) vysvětluje všech osm operací: příjem, potvrzení oprav, smazání, vazby a pizza odpovědi.

[Ruční přestavba a přehodnocení jídel](prestavba-jidel.md) vysvětluje dva odlišné režimy opravy historie, oprávnění a omezení čítačů výsledku.

[Odběr novinek informačního webu](web-odber.md) je samostatné POST /api/odber mimo zdravotní backend.

[Katalog a kategorie](katalog-a-kategorie.md): význam všech 20 operací, vedlejší účinky a doložená volající místa.


[Záznamy jídel a denní výživa](zaznamy-jidel.md): současné časové meze, opakování, smazání a deset operací.


[Laboratorní výsledky a dokumenty](laboratore.md): význam všech devíti operací a jejich mobilní volání.

- [Profil, HbA1c, váha a krevní tlak](profil-a-mereni.md) — význam všech 14 operací, částečný zápis, opakování a vazba na profil.

- [Záloha objektu nastavení aplikace](app-settings.md)

- [Pera: záloha konfigurací a mapování podtypu](pera.md) — šest operací, validace, opakování a obnova.

- [Vlastní data: export, deaktivace a nevratný výmaz](vlastni-data.md) — význam všech tří operací.

- [Souhlasy: význam čtyř operací](souhlasy.md) — veřejné texty, vlastní stav, udělení a odvolání.

- [Odhlášení a obnovovací relace](odhlaseni.md) — přesný kontrakt U7, vlastnictví a meze odpovědi 200.

- [Provozní přehled nenalezených potravin](potraviny-nenalezeno.md) — stavový klíč a přesný tvar agregátu.

- [Skenování veřejné potraviny](potraviny-sken.md) — vlastní limit, nedostupnost externí služby a pořadí metriky.

- [Hledání, detail a seed veřejných potravin](potraviny-hledani.md) — přesné požadavky, výsledky a vedlejší účinky.

- [Validační chyby a tvar 422](validacni-chyby.md) — hlavní zpráva, více chyb, strojové hodnoty a meze potlačení vstupu.

[Podmíněná synchronizace Oury](oura-synchronizace.md) má samostatný významový výklad a je zahrnuta v souhrnném kontraktu. [Původ a rozsah kontraktu](puvod-kontraktu.md) vysvětluje 254 registrovaných metod, 246 operací OpenAPI a 230 schémat, včetně rozdílu úplného dřívějšího exportu a nynějších dvou izolovaných doplnění.

- [Kontakt provozovatele vlastní instance](kontakt.md).

[Darování dat](darovani-dat.md) popisuje všech čtrnáct operací. Tři z nich, [odeslání do schránky a dokumenty](../technika/darovani-dat-api-schranky.md), jsou v routeru i v nasazeném backendu od 25. 10. 2026. Samostatná [přijímací schránka](prijimaci-schranka.md) má jiné oprávnění a úložiště. Nové zdrojové kontrakty se nezaměňují za znovu generovaný nebo živě ověřený původní OpenAPI.
