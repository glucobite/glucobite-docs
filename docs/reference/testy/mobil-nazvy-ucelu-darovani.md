# Testy mobilu: lidské názvy účelů darování

**Vlastník oblasti:** vývoj / testy mobilních souhlasů: názvy účelů na obrazovkách a v notifikacích.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** HEAD `7b0b6e029` (17. 11. 2026); soubor testu naposledy změnil commit `44c147b23` (zalomení jednoho `expect`, aserce beze změny). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/consents/nazvy_ucelu_darovani_2026_11_16_test.dart` | `002e64927c6449723e79e8210c8b288266849df3e20ddbe23bacbf6c9b0bd9b0` | 17 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Mapa názvů účelů](../mobile/darovani-dat-vazby.md#field-5b658f979b9f01b8) · [Modely souhlasů](../mobile/souhlasy-data.md)

Modul přidal commit `69f326815` (16. 11. 2026). Po instalaci APK 1.46.1+61 ukazovala obrazovka „Souhlasy se změnily“ v seznamu lhůt technické klíče `data_donation` a `data_donation_cycle`. Opravu (dva nové řádky mapy `kNazvyUcelu`) obsahuje APK 1.46.2+62 (revize `7b0b6e029`), nainstalované u majitele 17. 11. 2026; starší APK 1.46.1+61 (revize `e0aa438f1`) ji nemá. Test je testový kód repozitáře a součástí APK není. Test čte jen konstantu v paměti; obrazovku, server ani telefon nepoužívá. Výpočet dávky, IOB ani alarmů se netýká.

V souboru jsou 2 evidované identity: 1 terminální test case a 1 registrační kořen.

## Modul 1: `nazvy_ucelu_darovani_2026_11_16_test.dart`

**Zdroj:** `mobile/test/presentation/consents/nazvy_ucelu_darovani_2026_11_16_test.dart`

Jediný případ ověřuje mapu [`kNazvyUcelu`](../mobile/darovani-dat-vazby.md#field-5b658f979b9f01b8) z `mobile/lib/data/models/consent_info.dart`. Hlavička souboru (ř. 1) uvádí důvod: obrazovka „Souhlasy se změnily“ ukazovala technické klíče darování.

### Dohledatelné test cases

<a id="symbol-f0b6b57a9658dfcc"></a>
#### 1.1 Účely darování mají lidský název a žádný název nemá podtržítko

**ID:** `SYMBOL-f0b6b57a9658dfcc` · **Volání `test`:** ř. 7 · **Callback:** `7–16` · **Původní název:** `darování má lidský název (žádný technický klíč)_2026_11_16`

**Příprava:** Žádná; čte se konstanta `kNazvyUcelu`.

**Požadovaný assert contract:** `kNazvyUcelu['data_donation']` je „Darování dat pro výzkum“, `kNazvyUcelu['data_donation_cycle']` je „Darování údajů o cyklu a těhotenství“ a žádná hodnota mapy neobsahuje znak `_`.

**Meze:** Kontrola podtržítka zachytí jen název, který by vypadal jako technický klíč; chybějící účel v mapě nepozná. Obrazovku souhlasů ani notifikace test nevykresluje. Vazba: případ ověřuje texty názvů účelů; nejde o výpočet dávky ani alarmů.

### Vlastní pomocné definice a registrace

<a id="symbol-c097baa67c9ca17e"></a>
#### `main`

**ID:** `SYMBOL-c097baa67c9ca17e` · **Umístění:** `6–17` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 1 případ; volajícím je testovací framework.

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Rozsahy řádků platí pro HEAD `7b0b6e029`. Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť ani server.
