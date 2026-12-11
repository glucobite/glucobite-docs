# Pole a callbacky připojení v průvodci

[Technický výklad](../../technika/pruvodce-senzory-a-nositelnosti.md) · [CGM reference](pruvodce-pripojeni-cgm.md) · [Nositelnosti](pruvodce-nositelnosti.md)

Vlastník: mobilní průvodce. Ověřeno proti zdroji 25. 10. 2026, bez běhu aplikace. Následujících 36 vlastních fieldů jsou datové kontrakty; nepřičítají se k 94 funkcím a deklaracím. Čtyři hodnoty enum _StavSouhlasu jsou uvedeny v jeho symbolové kartě, nejsou další fieldy. Callbacky mají zároveň své jednotlivé symbolové karty.

## FIELD-WIZARD-80351cc31e10443c

`_DexcomConnect.unit` — `final String`, zdroj řádek 92.

- Výchozí stav: required ctor.
- Význam: Zobrazovací jednotka karty prvního měření.
- Zápis a životnost: Constructor ze state.glucoseUnit.
- Meze: Samotná obálka jednotku nevaliduje.

## FIELD-WIZARD-1c5df382d0aa17c4

`_LibreConnect.state` — `final WizardState`, zdroj řádek 126.

- Výchozí stav: required ctor.
- Význam: Snímek stavu cubitu pro formulář a stav připojení.
- Zápis a životnost: Constructor při builderu.
- Meze: Není zdroj průběžného přepisování TextEditingController.

## FIELD-WIZARD-ecf015c53b7e7c21

`_LibreConnectState._email` — `late final TextEditingController`, zdroj řádek 133.

- Výchozí stav: initState: widget.state.lluEmail.
- Význam: Lokální textové pole e-mailu.
- Zápis a životnost: initState vytvoří, UI upravuje text, dispose uvolní.
- Meze: Není didUpdateWidget synchronizace pozdějšího e-mailu.

## FIELD-WIZARD-17dd1fe62ee313dd

`_LibreConnectState._password` — `late final TextEditingController`, zdroj řádek 134.

- Výchozí stav: initState: prázdný controller.
- Význam: Lokální skryté heslo zadávané ve formuláři.
- Zápis a životnost: initState vytvoří, UI upravuje text, dispose uvolní.
- Meze: Vytvoření prázdného controlleru samo nenuluje cubit.lluPassword ani secure storage.

## FIELD-WIZARD-3c41c80097069409

`WizardIntegrationConsentGate.purpose` — `static const String`, zdroj řádek 297.

- Výchozí stav: third_party_integrations.
- Význam: Jediný účel požadovaný touto branou.
- Zápis a životnost: Konstanta.
- Meze: Není souhlas se všemi účely nebo každou integrační akcí mimo wizard.

## FIELD-WIZARD-392284bf7da5dc8c

`WizardIntegrationConsentGate.child` — `final Widget`, zdroj řádek 299.

- Výchozí stav: required ctor.
- Význam: Připojovací ovládání skryté během nabídky či chyby souhlasu.
- Zápis a životnost: Constructor.
- Meze: Karta měření je v obou větvích mimo child bránu.

## FIELD-WIZARD-4115fd6898c81e7b

`WizardIntegrationConsentGate.repository` — `final ConsentsRepository?`, zdroj řádek 302.

- Výchozí stav: null nebo explicitní testovací instance.
- Význam: Volitelná náhrada DI repository.
- Zápis a životnost: Constructor.
- Meze: State ji vybere jen v initState, pozdější změnu automaticky nepřebírá.

## FIELD-WIZARD-52524d9f2d293174

`_WizardIntegrationConsentGateState._repo` — `ConsentsRepository?`, zdroj řádek 313.

- Výchozí stav: null do initState.
- Význam: Vybrané rozhraní pro stav/text/grant.
- Zápis a životnost: initState: widget.repository před DI.
- Meze: Null obchází bránu a rovnou ukáže child.

## FIELD-WIZARD-4e0eb98c6b1bbfcc

`_WizardIntegrationConsentGateState._stav` — `_StavSouhlasu`, zdroj řádek 314.

- Výchozí stav: nacitam.
- Význam: Místní fáze UI.
- Zápis a životnost: _nacist, _udelit a retry.
- Meze: Není kompletní serverový ConsentState.

## FIELD-WIZARD-70569c1e61346fe4

`_WizardIntegrationConsentGateState._text` — `ConsentTextEntry?`, zdroj řádek 315.

- Výchozí stav: null.
- Význam: Serverový text pro nabízený účel.
- Zápis a životnost: Úspěšná textová větev _nacist.
- Meze: Přijímá se neprázdné body; hash/verze mohou chybět.

## FIELD-WIZARD-040c28ecaf336c2c

`_WizardIntegrationConsentGateState._verze` — `String?`, zdroj řádek 316.

- Výchozí stav: null.
- Význam: Verze účelu ze serverového textu jako String.
- Zápis a životnost: _nacist přes verzeUcelu()?.toString().
- Meze: Null při grant vede na kConsentVersion, nikoli nutně nejnovější serverovou verzi.

## FIELD-WIZARD-adc6b96d35183ef6

`_WizardIntegrationConsentGateState._textLocale` — `String`, zdroj řádek 317.

- Výchozí stav: cs.
- Význam: Skutečný jazyk vráceného textu pro grant.
- Zápis a životnost: _nacist z texty.locale.
- Meze: Může se lišit od požadovaného jazyka.

## FIELD-WIZARD-484aad37cde2a1f1

`_WizardIntegrationConsentGateState._locale` — `String`, zdroj řádek 318.

- Výchozí stav: cs.
- Význam: Jazyk požadavku na text.
- Zápis a životnost: První didChangeDependencies.
- Meze: Další změna locale už se sama nepřečte.

## FIELD-WIZARD-47f2c3d2288647f5

`_WizardIntegrationConsentGateState._nacteno` — `bool`, zdroj řádek 319.

- Výchozí stav: false.
- Význam: Pojistka jednoho počátečního spuštění.
- Zápis a životnost: didChangeDependencies nastaví true.
- Meze: Není pojistka pořadí požadavků nebo generace účtu.

## FIELD-WIZARD-445dfc2e1b37a2b7

`_WizardIntegrationConsentGateState._busy` — `bool`, zdroj řádek 320.

- Výchozí stav: false.
- Význam: Právě probíhá grant; vypíná checkbox.
- Zápis a životnost: _udelit true a finally mounted false.
- Meze: Nezamyká navigaci a neplatí pro samotné GET.

## FIELD-WIZARD-62b32acd952c8920

`WearableSourceRow.key` — `final String`, zdroj řádek 109.

- Výchozí stav: required ctor.
- Význam: Identita zdroje pro payload a výběr.
- Zápis a životnost: Constructor.
- Meze: Není label, device ID ani důkaz připojení.

## FIELD-WIZARD-1c3fe55bb4458f34

`WearableSourceRow.label` — `final String`, zdroj řádek 110.

- Výchozí stav: required ctor.
- Význam: Popisek řádku ze serveru nebo zálohy.
- Zápis a životnost: Constructor.
- Meze: Serverový label se v tomto kroku nepřekládá.

## FIELD-WIZARD-7ff058117e7b3abb

`WearablesSaveSerializer.computeChanges` — `final Map<String,String> Function()`, zdroj řádek 245.

- Výchozí stav: required ctor.
- Význam: Aktuální diff před každým kolem.
- Zápis a životnost: Constructor; State předává _pendingChanges.
- Meze: Musí respektovat mapový kontrakt, nevynucuje čistotu obecného callbacku.

## FIELD-WIZARD-45f88b74b2d0f2eb

`WearablesSaveSerializer.send` — `final Future<bool> Function(Map<String,String>)`, zdroj řádek 249.

- Výchozí stav: required ctor.
- Význam: Odešle jedno kolo a vrátí místní výsledek.
- Zápis a životnost: Constructor; State předává _put.
- Meze: True v _put nevyžaduje neprázdné úplné body odpovědi.

## FIELD-WIZARD-42a66233cb9a6cca

`WearablesSaveSerializer.maxRounds` — `final int`, zdroj řádek 251.

- Výchozí stav: 5.
- Význam: Horní mez kol jednoho run.
- Zápis a životnost: Constructor.
- Meze: Není validován kladný rozsah; <=0 nic neodešle.

## FIELD-WIZARD-2535bd3772760db6

`WearablesSaveSerializer._running` — `bool`, zdroj řádek 253.

- Výchozí stav: false.
- Význam: Brání dvěma současným smyčkám téže instance.
- Zápis a životnost: run před try a finally.
- Meze: Další run při true nečeká na původní Future.

## FIELD-WIZARD-18b909a45dfa01f8

`_WearablesStepBodyState._path` — `static const String`, zdroj řádek 293.

- Výchozí stav: /api/v1/data-sources.
- Význam: Relativní endpoint GET a PUT záměrů.
- Zápis a životnost: Konstanta.
- Meze: Základ adresy, token a timeouty patří ApiClient.

## FIELD-WIZARD-e276be735af9d120

`_WearablesStepBodyState._rows` — `List<WearableSourceRow>`, zdroj řádek 297.

- Výchozí stav: fallbackRows(Platform.isAndroid).
- Význam: Současná nabídka klíčů a popisků.
- Zápis a životnost: _adoptRows při neprázdné platné nabídce.
- Meze: Prázdné či odfiltrované serverové rows ponechají starou nabídku.

## FIELD-WIZARD-43cccffac20f6afe

`_WearablesStepBodyState._baseline` — `Map<String,String?>`, zdroj řádek 303.

- Výchozí stav: const {}.
- Význam: Porovnávací záměry ze cache/GET a místního potvrzení PUT.
- Zápis a životnost: _prefill, GET commit a _put sloučení.
- Meze: Může obsahovat chybějící/null hodnoty; není garancí úplné či trvale zapsané serverové pravdy.

## FIELD-WIZARD-214b5a7aaffb6b17

`_WearablesStepBodyState._baselineKnown` — `bool`, zdroj řádek 307.

- Výchozí stav: false.
- Význam: Rozhoduje, zda lze po dotyku řešit všechny nabízené řádky.
- Zápis a životnost: Cache, neprázdný GET či neprázdné parsed confirmed PUT nastaví true.
- Meze: Je to příznak celku, nikoli úplnosti každého klíče; sám se později neresetuje false.

## FIELD-WIZARD-b9bd2767440d979a

`_WearablesStepBodyState._selected` — `final Set<String>`, zdroj řádek 310.

- Výchozí stav: {}.
- Význam: Zaškrtnuté konkrétní zdroje.
- Zápis a životnost: Prefill, _toggleSource, _toggleNone a _adoptRows.
- Meze: Use i pause jsou zaškrtnuté. Neobsahuje důkaz vendor spojení.

## FIELD-WIZARD-f56532d218186fb7

`_WearablesStepBodyState._touchedKeys` — `final Set<String>`, zdroj řádek 314.

- Výchozí stav: {}.
- Význam: Klíče, na které uživatel sám klepl.
- Zápis a životnost: _toggleSource.add.
- Meze: Nečistí se při návratu checkboxu ani změně katalogu, pending iteruje _rows.

## FIELD-WIZARD-53131b745a40bc9c

`_WearablesStepBodyState._none` — `bool`, zdroj řádek 316.

- Výchozí stav: false.
- Význam: Výslovná nebo původně odvozená volba Nic z toho.
- Zápis a životnost: _toggleNone, zaškrtnutí zdroje a nedotčené předvyplnění.
- Meze: False po odškrtnutí Nic z toho neobnoví dřívější výběr.

## FIELD-WIZARD-438762ffb1e768bf

`_WearablesStepBodyState._noneTouched` — `bool`, zdroj řádek 317.

- Výchozí stav: false.
- Význam: Uživatel manipuloval s Nic z toho.
- Zápis a životnost: _toggleNone vždy true.
- Meze: Zůstává true i po odškrtnutí; není přímo hodnotou výsledného záměru.

## FIELD-WIZARD-7c79e0141cec987b

`_WearablesStepBodyState._loading` — `bool`, zdroj řádek 318.

- Výchozí stav: true.
- Význam: Čeká se na místní pokus o cache.
- Zápis a životnost: _prefill nastaví false před GET.
- Meze: False neznamená dokončený serverový GET.

## FIELD-WIZARD-0facea7e954b1435

`_WearablesStepBodyState._saving` — `bool`, zdroj řádek 319.

- Výchozí stav: false.
- Význam: Právě zobrazené kolo PUT.
- Zápis a životnost: _put před síť true a finally false přes _safeSetState.
- Meze: Nezamyká checkboxy; mezi koly může krátce zhasnout.

## FIELD-WIZARD-47595e834578d912

`_WearablesStepBodyState._saveFailed` — `bool`, zdroj řádek 320.

- Výchozí stav: false.
- Význam: Zachycená chyba poslední běžné PUT větve.
- Zápis a životnost: _put catch true a běžná úspěšná větev false.
- Meze: Odmítnutí staré generace vrací false bez nové chybové hlášky.

## FIELD-WIZARD-bdb7f9ffc5ad018f

`_WearablesStepBodyState._putSeq` — `int`, zdroj řádek 328.

- Výchozí stav: 0.
- Význam: Pořadí zahájených pokusů PUT vůči úvodnímu GET.
- Zápis a životnost: Každé _put zvýší před kontrolou ApiClient.
- Meze: Není serverová revize; po cache await se jeho hodnota znovu netestuje.

## FIELD-WIZARD-87d86a628256af32

`_WearablesStepBodyState._debounce` — `Timer?`, zdroj řádek 331.

- Výchozí stav: null.
- Význam: Jednorázový 500ms odklad poslední série kliknutí.
- Zápis a životnost: _scheduleSave vytváří/ruší; _skip ruší; dispose ruší a null.
- Meze: Cancel nevrátí dřívější request a není persistentní fronta.

## FIELD-WIZARD-632e4b97ea5b5e18

`_WearablesStepBodyState._disposed` — `bool`, zdroj řádek 336.

- Výchozí stav: false.
- Význam: Brání UI callbackům při zániku State.
- Zápis a životnost: dispose nejprve true.
- Meze: Nezastaví síť ani mutace mimo _safeSetState.

## FIELD-WIZARD-e9e5b8ea82a68991

`_WearablesStepBodyState._saver` — `late final WearablesSaveSerializer`, zdroj řádek 518.

- Výchozí stav: computeChanges:_pendingChanges, send:_put.
- Význam: Jedna serializační smyčka pro State.
- Zápis a životnost: První použití lazy fieldu.
- Meze: Není globální zámek napříč obrazovkami nebo účty.

## Role 29 callbacků

| Symbol | Spouštěč | Úloha |
|---|---|---|
| [SYMBOL-619c1716d76b33c3](pruvodce-pripojeni-cgm.md#symbol-619c1716d76b33c3) | BlocBuilder v CgmConnectStep.build jej volá při změně stavu. | Rozhodne, zda změna bloc stavu přestaví tělo připojení. |
| [SYMBOL-5e33e7c8296efb6f](pruvodce-pripojeni-cgm.md#symbol-5e33e7c8296efb6f) | BlocBuilder přes CgmConnectStep.build; potomci používají souhlasovou bránu a sdílené integrace. | Vybere připojovací UI odpovídající aktuální volbě senzoru. |
| [SYMBOL-38823fe3f2f73b7e](pruvodce-pripojeni-cgm.md#symbol-38823fe3f2f73b7e) | FilledButton.onPressed, dostupné jen pokud nejde loggingIn. | Spustí Libre login s možností vybrat sledovanou osobu. |
| [SYMBOL-5581d6bbbaf82cce](pruvodce-pripojeni-cgm.md#symbol-5581d6bbbaf82cce) | WizardCubit.lluLogin přes choosePatient předané tlačítkem. | Předá nabídku osob ze sdíleného Libre účtu společnému dialogu. |
| [SYMBOL-d7db9daba87a3b83](pruvodce-pripojeni-cgm.md#symbol-d7db9daba87a3b83) | setState v _nacist při existujícím udělení. | Odemkne child na základě přijatého granted=true. |
| [SYMBOL-bf53b1a5326e7d7a](pruvodce-pripojeni-cgm.md#symbol-bf53b1a5326e7d7a) | setState ve validační větvi _nacist. | Zobrazí chybu při chybějícím či prázdném serverovém textu. |
| [SYMBOL-94a06c47ec656169](pruvodce-pripojeni-cgm.md#symbol-94a06c47ec656169) | setState úspěšné textové větve _nacist. | Uloží načtený text, jeho verzi a skutečný jazyk do nabídky souhlasu. |
| [SYMBOL-144b63a22e14ab79](pruvodce-pripojeni-cgm.md#symbol-144b63a22e14ab79) | Catch _nacist přes setState. | Přepne souhlasovou bránu do chyby po zachycené výjimce načítání. |
| [SYMBOL-3565b4faffda469d](pruvodce-pripojeni-cgm.md#symbol-3565b4faffda469d) | Počáteční setState v _udelit. | Označí začátek odesílání souhlasu. |
| [SYMBOL-0968825f840bfcd3](pruvodce-pripojeni-cgm.md#symbol-0968825f840bfcd3) | setState úspěšné větve _udelit. | Odemkne připojovací child po úspěšném návratu grant. |
| [SYMBOL-e3dc39488d58d9c1](pruvodce-pripojeni-cgm.md#symbol-e3dc39488d58d9c1) | finally _udelit přes setState. | Uvolní příznak odesílání po udělování souhlasu. |
| [SYMBOL-277b00560434dc6e](pruvodce-pripojeni-cgm.md#symbol-277b00560434dc6e) | TextButton Zkusit znovu v chybové kartě build. | Znovu zahájí načtení souhlasu po chybě. |
| [SYMBOL-02d7af68eaa873f8](pruvodce-pripojeni-cgm.md#symbol-02d7af68eaa873f8) | setState retry callbacku v build. | Vrátí chybovou kartu do stavu načítání před opakováním. |
| [SYMBOL-fc2ae5c9d748469e](pruvodce-pripojeni-cgm.md#symbol-fc2ae5c9d748469e) | CheckboxListTile Souhlasím s propojením se službami třetích stran. | Odešle výslovné rozhodnutí uživatele z checkboxu souhlasu. |
| [SYMBOL-1775b83952b00f72](pruvodce-nositelnosti.md#symbol-1775b83952b00f72) | _prefill po pokusu o cache, před await _fetchFromServer. | Ukončí indikaci místního předvyplňování. |
| [SYMBOL-e750595a274e41b7](pruvodce-nositelnosti.md#symbol-e750595a274e41b7) | Stale-GET větev _fetchFromServer. | Převezme pouze katalogové řádky ze zastaralého GET. |
| [SYMBOL-24a7798c02a03da1](pruvodce-nositelnosti.md#symbol-24a7798c02a03da1) | _safeSetState v běžné větvi _fetchFromServer. | Převezme načtené řádky a výchozí záměry do formuláře. |
| [SYMBOL-c1529d53bccf930b](pruvodce-nositelnosti.md#symbol-c1529d53bccf930b) | Set.removeWhere v _adoptRows. | Vyřadí z vybraných zdrojů klíč, který nová nabídka neobsahuje. |
| [SYMBOL-d4583b5a4a171269](pruvodce-nositelnosti.md#symbol-d4583b5a4a171269) | rows.any uvnitř removeWhere callbacku _adoptRows. | Rozpozná shodu konkrétního řádku s kontrolovaným klíčem. |
| [SYMBOL-09e14ca6de492294](pruvodce-nositelnosti.md#symbol-09e14ca6de492294) | _rows.every v _applyBaselineToSelection. | Ověří, že všechny nabízené zdroje mají výslovný dont_use. |
| [SYMBOL-3e5ad2a284a13ad2](pruvodce-nositelnosti.md#symbol-3e5ad2a284a13ad2) | setState _toggleSource. | Zapíše vlastní změnu konkrétního checkboxu do místního State. |
| [SYMBOL-e8a99f2fca3a2904](pruvodce-nositelnosti.md#symbol-e8a99f2fca3a2904) | setState _toggleNone. | Upraví místní příznaky po kliknutí na Nic z toho. |
| [SYMBOL-bf6eb98ecf87cf6f](pruvodce-nositelnosti.md#symbol-bf6eb98ecf87cf6f) | Timer vytvořený _scheduleSave. | Po uplynutí odkladu vyvolá přepočet a uložení změn. |
| [SYMBOL-c429a88789e3d429](pruvodce-nositelnosti.md#symbol-c429a88789e3d429) | keys argument _pendingChanges předaný changesToSend. | Vybere identitu zdroje z řádku pro výpočet změn. |
| [SYMBOL-827df10b6270f3dc](pruvodce-nositelnosti.md#symbol-827df10b6270f3dc) | _safeSetState na začátku _put. | Zobrazí začátek jednoho PUT nositelností. |
| [SYMBOL-afef3c97b2a7c1f9](pruvodce-nositelnosti.md#symbol-afef3c97b2a7c1f9) | _safeSetState úspěšné větve _put. | Odstraní chybovou hlášku po běžném dokončení PUT větve. |
| [SYMBOL-4bb6fd58a7a2aa57](pruvodce-nositelnosti.md#symbol-4bb6fd58a7a2aa57) | Catch _put přes _safeSetState. | Upozorní uživatele na zachycené selhání PUT. |
| [SYMBOL-82b4d3994994c91a](pruvodce-nositelnosti.md#symbol-82b4d3994994c91a) | finally _put přes _safeSetState. | Ukončí indikaci ukládání konkrétního PUT. |
| [SYMBOL-19e496dd4d7e9bfb](pruvodce-nositelnosti.md#symbol-19e496dd4d7e9bfb) | CheckboxListTile.onChanged pro každý _rows v build. | Předá změnu konkrétního serverového řádku místní logice. |
