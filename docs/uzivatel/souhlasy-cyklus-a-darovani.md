# Darování a zvláštní souhlas pro těhotenství a cyklus

Tento postup doplňuje [obecnou správu souhlasů](souhlasy.md) a [darování dat](darovani-dat.md). Popisuje současný zdroj aplikace. Nejde o záznam skutečně provedeného přihlášení, odvolání nebo odeslání.

## Otevření a načtení stavu

1. Otevřete **Nastavení → Souhlasy a soukromí dat**. Nejprve se ukáže načítání. Při chybě použijte **Zkusit znovu**; úspěšně načtený seznam lze obnovit tahem podle rozložení obrazovky.
2. V seznamu je šest běžných přepínačů a dvě samostatné karty: **Darování dat pro výzkum** a **Darování: těhotenství a cyklus**. Každá ukazuje vlastní stav **uděleno / neuděleno** ze serverového snapshotu.
3. Klepnutí na kteroukoli z těchto dvou karet otevře stejnou stránku darování. Samotné klepnutí nic neuděluje ani neodvolává. Po návratu se Souhlasy znovu načtou.

Stav souhlasu se liší od zapnutí darování, výběru kategorie, dostupnosti serveru a stavu konkrétního balíčku. Chybějící údaj může být na seznamu zobrazen jako neuděleno; samotné takové zobrazení není potvrzením proběhlého odvolání. Pokud se načtení nepodařilo, nejprve jej zopakujte.

## Zapnutí kategorie v průvodci

Údaje o těhotenství a menstruačním cyklu mají zvláštní souhlas. V [průvodci darováním](darovani-dat.md) jejich zapnutí otevírá vlastní obrazovku **Souhlas: těhotenství a menstruační cyklus**. Ta ukáže titul a celé dostupné znění ze serveru, vlastní zaškrtnutí a potvrzení **Souhlasím a zapnout**. **Zpět** vrátí odmítavý výsledek. Samotné otevření textu není souhlas.

Pokud text chybí, obrazovka to řekne a potvrzovací tlačítko nepovolí. Nevytvářejte si z neaktivního tlačítka domněnku, že souhlas již existuje. Dokončení příslušných kroků a skutečné uložení řídí celý průvodce; tato samostatná obrazovka pouze vrací potvrzení. V tomto dokumentačním běhu žádný grant nebyl proveden.

## Tři odlišné změny

| Co chcete změnit | Doložené ovládání | Co tím samo není provedeno |
|---|---|---|
| Nezařazovat cyklus do dalších balíčků | Na stránce darování **Změnit kategorie a interval**; již zapnutou kategorii cyklu lze vypnout a nastavení uložit. | Není to odvolání samostatného grantového záznamu `data_donation_cycle` ani odstranění již předaných dat. |
| Odvolat jen zvláštní souhlas cyklu | Nová karta v Souhlasech zatím pouze vede na obecnou stránku darování. Pro aktuálně udělený souhlas bez potřeby nového znění není v těchto doložených cestách samostatný ovladač této revokace. | Nelze slíbit, že kliknutí na tuto kartu nebo pouhé vypnutí kategorie samotný souhlas odvolá. |
| Odvolat celé darování | Použijte celkové odvolání na stránce darování podle [hlavního návodu](darovani-dat.md). | Nejde o granulární změnu pouze cyklu; zahrnuje jiné účinky na darování a identitu. |

Editor kategorii cyklu nabízí jen pokud už byla při otevření zapnutá. Nové zapnutí vyžaduje průvodce se zvláštním textem. Po uložení počkejte na zprávu **Nastavení darování je uložené.** a po návratu stav obnovte. Souhlasová karta může i po vypnutí kategorie nadále ukazovat uděleno, protože zobrazuje jiný serverový údaj.

Chybějící samostatná cesta k odvolání aktuálního cyklového grantu je [známé omezení doložených cest](../technika/souhlasy-cyklus-a-verze.md#hranice-samostatneho-odvolani-cyklu). Server má obecné rozhraní odvolání účelu; tento návod netvrdí, že rozhraní neexistuje. Neodvozuje ani chování jiného neuvedeného klienta.

## Nové znění a nejasný výsledek

Pokud server požaduje nové rozhodnutí, v Souhlasech použijte **Zobrazit nové znění** nebo **Potvrdit nové znění** na kartě pozastavení. Předaná stránka může nabídnout rozhodnutí o čekajícím účelu. Tato nabídka není obecný seznam všech právě udělených souhlasů; nelze ji zaručit pro aktuální cyklový grant bez potřeby obnovy.

Běžné přepínače mají okamžitou místní odezvu, během požadavku se daný účel zamkne a při chybě se zobrazení vrátí. Zrušené potvrzení není chyba. Po ztracené odpovědi přesto stav znovu načtěte: místní návrat není důkaz, že server nic neuložil. Stejný rozdíl platí mezi nabídkou sdílení souboru a skutečným předáním příjemci.

Údaje jsou pseudonymizované, nikoli automaticky anonymní. Souhlasy ani tento postup nenahrazují odbornou péči. Poslední doloženou dostupnost konkrétního vydání vede společný [přehled vydání](../zmeny/vydani.md); přítomný zdroj sám není doklad instalace do telefonu.
