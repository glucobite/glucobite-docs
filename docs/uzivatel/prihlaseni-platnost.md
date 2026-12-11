# Přihlášení brzy vyprší nebo bylo odmítnuto

[Uživatelská příručka](README.md) · [Přihlášení](prihlaseni.md) · [První spuštění](prvni-spusteni.md) · [Technické vysvětlení](../technika/platnost-prihlaseni-mobil.md)

Vlastník: mobil / přihlášení. Platnost: [přehled vydání](../zmeny/vydani.md). Postup odpovídá současnému kódu U9. Pravidla data a hlášení prošla izolovanými kontrolami; nový průchod skutečným telefonem a snímky obrazovky zatím nejsou doloženy touto dokumentací.

## Žluté upozornění na Přehledu

Telefon může na Přehledu v kartě glykémie ukázat žlutý pruh, že přihlášení k serveru brzy vyprší. Server musí poslat jeho konec platnosti a musí zbývat méně než 14 dní. Počet dní je orientačně zaokrouhlený; i uvnitř této hranice můžete vidět 14. Pokud telefon datum nezná, pruh neukáže. Jeho nepřítomnost tedy sama nepotvrzuje, že přihlášení funguje.

1. Klepněte na **Přihlásit se** v pruhu. Otevře se stránka **Znovu přihlásit k serveru**.
2. Zadejte údaje ke svému účtu GlucoBite. Pokud máte připravené biometrické přihlášení, můžete je zvolit.
3. Po úspěchu se aplikace vrátí na předchozí stránku, případně na Přehled.
4. Zkontrolujte stav připojení a čerstvost údajů. Samotné zmizení pruhu neznamená, že už doběhl nový sběr dat.

Nové přihlášení ke stejnému účtu samo nevyžaduje vymazat místní zdravotní data. Přihlášení k jinému účtu má pravidla [přepnutí účtu](ucet-a-data.md). Tlačítko Zpět z formuláře umožňuje návrat bez nového přihlášení.

Žlutý pruh není výsledek aktuálního spojení se serverem. Text „dnes“ může odpovídat také již minulému uloženému datu. Datum se znovu načítá zejména při návratu do aplikace a po přihlášení; obrazovka nemá vlastní nepřetržitý odpočet.

## Červené hlášení nebo oznámení o odhlášení

Červené hlášení, že aplikace není přihlášená k serveru nebo že nedokázala přečíst zabezpečené přihlášení, vede klepnutím přímo do přihlašovacího formuláře. Ostatní varování o senzoru mohou vést na stránku senzoru. Přihlášení k účtu GlucoBite a připojení k Dexcomu či Libre jsou dvě různé věci.

Když server při obnově v pozadí opakovaně odmítne přístup, aplikace se pokusí zobrazit oznámení „odhlášeno od serveru“ s upozorněním na alarmy na pozadí. Klepněte na ně a přihlaste se. Opožděné klepnutí po vyřešeném přihlášení už formulář nemusí otevřít.

Aplikace potlačuje opakované zobrazování stejné události. Pokud oznámení nebylo systémem zobrazeno, není zaručen další pokus v každém cyklu. Jeho nepřítomnost ani zmizení proto nenahrazují kontrolu stavu Přehledu a stáří dat.

## Když se obnovení nedaří

Nedostupná síť, serverová chyba nebo omezení počtu požadavků nejsou v pozadí samy označené za odmítnuté přihlášení. Skutečné odmítnutí obnovy se počítá odděleně a čítač se uklidí po úspěšné obnově nebo přihlášení. Oznámení tedy může přijít i po dvou odmítnutích, mezi nimiž nastal jiný druh chyby.

Při opakované chybě zkontrolujte připojení a použijte [postup přihlášení a obnovy hesla](prihlaseni.md). Po návratu sledujte, zda aplikace přijímá aktuální data; zachované připojení senzoru samo nepotvrzuje přístup k serveru GlucoBite.

## Když datum po přihlášení nesedí

Při přihlášení k jinému účtu může úklid původního účtu odstranit také nově přijaté datum platnosti. Telefon je pak nezná a žlutý pruh neukáže; některá další úspěšná obnova může údaj doplnit. Při souběhu starší obnovy s novým přihlášením může naopak zůstat datum ze starší odpovědi. Samotná tato odchylka neznamená, že nový přístupový token byl přepsán. Pro kontrolu sledujte stav připojení a stáří dat na Přehledu, nikoli pouze počet dní v pruhu.
